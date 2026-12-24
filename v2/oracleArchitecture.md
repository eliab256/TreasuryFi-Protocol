# Yield Oracle — Note di Design

Sintesi delle decisioni prese sull'architettura dell'oracolo yield (CRE → YieldsOracle → RiskManager) nel contesto del progetto di tokenizzazione bond (T-REX / ERC-3525 TreasuryBondToken).

---

## 1. Contesto architetturale generale

**Pattern di modularizzazione adottato**: composizione via contratti esterni per confini di responsabilità/rischio diversi, ereditarietà (mixin OZ) solo per logica strettamente accoppiata allo stesso storage/contratto.

Riferimenti di settore:

- **Aave V3**: `Pool`, `PoolConfigurator`, `AaveOracle`, `ACLManager` — contratti esterni separati dietro registry.
- **MakerDAO**: filosofia "unix-like", ogni modulo (Vat, Jug, Spotter, OSM) è un contratto a sé.
- **Yearn V3**: vault core + strategy esternalizzate via interfaccia.
- **Compound V3**: eccezione — monolitico per gas/security surface.

**Decisione presa**: `YieldsOracle` resta un contratto **separato** da `RiskManager`, non un modulo astratto ereditato.

**Motivazioni**:

- Governance disaccoppiata (chi autorizza update sull'oracolo ≠ chi autorizza le regole di risk management — coerente con `OracleGovernanceMultiSig` vs `TokenGovernanceMultiSig` già presenti nel diagramma).
- Swap/aggiornamento di una singola fonte dati senza toccare `RiskManager` (il contratto più sensibile, governa liquidazioni/limiti).
- Riuso: altri contratti (es. `Treasury`, `ConversionOracle`) potrebbero in futuro leggere yield data senza passare da `RiskManager`.
- Isolamento del rischio: un bug nell'aggregazione non deve poter corrompere lo state di `RiskManager`.
- Testabilità: `YieldsOracle` mockabile in isolamento.

---

## 2. Fonte dati e ruolo di CRE

**Cosa vive nel workflow CRE (offchain)**:

- Scelta dell'API/provider per fonte
- Parsing/normalizzazione della risposta
- Logica di aggregazione tra nodi del DON (consensus, es. mediana)
- Encoding del payload finale (`WriteReportFromEncodedArgs`)

**Cosa vive nel contratto consumer (onchain, fisso)**:

- Solo l'ABI di decoding attesa in `onReport()`

**Implicazione pratica**: cambiare provider/fonte = modificare **solo** il workflow (redeploy via `cre workflow deploy`), **senza toccare il contratto deployato**, a patto che il workflow continui a produrre lo stesso schema di report (`(bytes32 curveId, uint256 yield)` o simile). Cambiare la _struttura_ del payload (nuovi campi, tipi diversi) richiede invece una migrazione del contratto.

**Rischio associato**: chi ha permesso di deployare nuove versioni del workflow deve essere un ruolo fidato/multisig — un workflow aggiornato in modo malevolo può far scrivere dati falsi rispettando comunque l'ABI attesa e la firma OCR del DON (la firma garantisce _provenienza_ del report, non _correttezza_ del contenuto).

---

## 3. Deduplicazione della logica: minimal proxy (EIP-1167)

**Caso d'uso**: N feed (US/UK/Others yields, o N asset RWA) con la stessa logica di contratto ma fonte dati (workflow CRE) diversa per ciascuno.

**Decisione**: pattern Factory + minimal proxy (clone), analogo a `VaultBeacon`/`Vault1..N` già presente nel diagramma per i vault.

**Struttura**:

- `Implementation` (contratto logico, con `initializer` invece di `constructor` per lo state modificabile)
- `Factory` che deploya clone via `Clones.clone()` e mantiene un registry (`mapping(bytes32 feedId => address consumer)`), concettualmente simile al pattern `vault(asset)` di ERC-7575.

**Vantaggi**:

- Costo di deploy ~40k gas per clone vs ~500k-1M per deploy pieno.
- Consistenza di comportamento garantita (stesso bytecode via delegatecall).
- Registry pattern per discovery/enumerazione dei feed attivi.

**Trade-off**:

- Immutabilità: un bug nell'implementation richiede una nuova implementation + migrazione dei puntatori nel registry (nessun patch retroattivo sui clone esistenti, a meno di passare a beacon proxy — che però reintroduce una admin key di upgrade).
- `initialize()` deve avvenire nella stessa tx di `clone()` (dentro la Factory) per evitare front-running dell'inizializzazione.
- Un `immutable` come `forwarder` nell'implementation è condiviso da tutti i clone: valido solo se tutti i feed sono sulla stessa chain/DON; se in futuro si opera multi-chain, va spostato in `initialize()`.

---

## 4. Fan-out delle chiamate esterne: cache a scrittura, non a lettura

**Problema identificato**: nel disegno iniziale, `RiskManager → YieldsOracle → [USYields, UKYields, OthersYields]` comporta N chiamate esterne **ad ogni lettura** (quindi ad ogni operazione economica su `TreasuryBondToken`, potenzialmente molte volte al giorno), mentre i dati sottostanti cambiano molto meno frequentemente (aggiornati da CRE a cron, ogni 30s-qualche minuto).

**Decisione**: `YieldsOracle` funge da **cache aggregata**. Il fan-out (N scritture da fonti diverse) avviene al momento dell'**update** (via `onReport()`, chiamato dal Forwarder quando un workflow CRE scrive), non al momento della **read**. `RiskManager` fa un'unica chiamata esterna a `YieldsOracle`, che legge da storage locale — zero chiamate a cascata a runtime.

**Chiarimento importante**: una singola external call per tx (`RiskManager → YieldsOracle`) è normale e accettabile — è il costo minimo ineliminabile di un oracle esterno, coerente con quanto fanno anche Aave/Compound/Maker ad ogni operazione. Il problema non era "chiamata esterna sì/no" ma il fan-out **moltiplicato per il numero di curve/asset** ad ogni singola operazione.

**Analogia di settore**: MakerDAO OSM — delay esplicito tra valore "next" e "current", pattern di caching/staging concettualmente simile.

**Analogia con LlamaRisk su Aave Horizon (via CRE)**: aggregazione multi-fonte fatta offchain, scrittura di un valore già consolidato onchain — non fan-out a runtime sul contratto consumer.

---

## 5. Struttura dati per singolo yield point

**Design finale concordato**:

```solidity
struct YieldPoint {
    uint256 yield;
    uint256 timestampUpdate;
    bool valid;
}

mapping(bytes32 => YieldPoint) public curves;
```

### 5.1 Sanity check — solo alla scrittura (`onReport`)

Eseguito **una sola volta**, quando il dato arriva dal Forwarder/CRE:

- Range assoluto plausibile (`MIN_YIELD` / `MAX_YIELD`)
- Deviazione massima rispetto all'ultimo valore noto (`MAX_DEVIATION_BPS`)

Se il check fallisce, il dato viene marcato `valid = false` (comportamento fail-closed scelto: il nuovo tentativo, anche se anomalo, sovrascrive comunque lo storage).

### 5.2 Staleness check — solo alla lettura (`getYield`)

Eseguito **ad ogni lettura**, confrontando `timestampUpdate` con `block.timestamp` corrente e una soglia. _(Nota: la versione definitiva a doppia soglia — warning + hard stop — è definita nella sezione 6; qui sotto la versione semplificata a soglia singola discussa inizialmente.)_

```solidity
function getYield(bytes32 curveId) external view returns (uint256 yield, uint256 updatedAt) {
    YieldPoint memory p = curves[curveId];
    require(p.valid, "invalid yield data");
    require(block.timestamp - p.timestampUpdate <= MAX_STALENESS, "stale yield data");
    return (p.yield, p.timestampUpdate);
}
```

**Risultato**: `RiskManager` chiama solo `getYield()` e ottiene un revert automatico se il dato non è affidabile per qualsiasi motivo (sanità o staleness) — nessuna logica di validazione duplicata lato `RiskManager`.

### 5.3 Perché il sanity check va nel contratto e non nel workflow CRE

Scartata l'alternativa "il workflow decide di non scrivere se il dato è implausibile" come unico meccanismo: sposterebbe interamente la fiducia sul codice offchain del workflow, senza alcun controllo onchain indipendente. Un bug, un deploy errato, o una compromissione del workflow potrebbero far passare dati corrotti senza che nulla li fermi. Il sanity check onchain in `onReport()` garantisce **defense in depth**: il Forwarder verifica solo la _provenienza_ (firma/consenso del DON), non la _plausibilità del contenuto_ — quella responsabilità deve stare nel contratto.

### 5.4 Perché `err`/`valid` non può rappresentare un fallimento di fetch API

Se il workflow CRE fallisce nel fetch (API down, timeout), semplicemente **non arriva nessuna chiamata a `onReport()`** — non esiste un modo per il workflow di "scrivere un errore" onchain in quel caso. L'unico segnale osservabile onchain per un fallimento offchain è l'**assenza di aggiornamento**, rilevabile solo tramite lo staleness check (`timestampUpdate` che invecchia), non tramite un flag esplicito.

---

## 6. Soglie di staleness: warning + hard stop

**Contesto del protocollo**: nessuna leva finanziaria, nessuna liquidazione. Asset sottostanti (yield curve governative US/UK/Others) a bassa volatilità intrinseca e orizzonte lungo (bond detenuti, non trading a breve termine).

**Considerazioni che hanno guidato la scelta**:

- Un movimento giornaliero "normale" su rendimenti governativi è nell'ordine di 5-10 bps; in 48h di condizioni tranquille il movimento cumulato resta tipicamente entro poche decine di bps.
- Il mercato dei governativi è chiuso nei weekend — un feed aggiornato solo nei giorni di trading ha comunque "buchi" fisiologici di ~65h tra venerdì sera e lunedì mattina, non riconducibili a un malfunzionamento.
- Non essendoci leva/liquidazioni legate a questo dato, il costo di un dato leggermente stale è marginale rispetto al rischio operativo di bloccare depositi/redeem per un ritardo innocuo del workflow CRE.
- Serve comunque un limite oltre il quale il dato **non può** essere considerato affidabile in nessun caso, a prescindere dalla bassa volatilità del sottostante (guasto prolungato del workflow, API del provider morta, DON che smette di raggiungere consenso, ecc.).

**Decisione**: due soglie distinte invece di un singolo `MAX_STALENESS`.

```solidity
uint256 constant WARNING_STALENESS = 24 hours;  // soglia soft — dato ancora usabile, ma da monitorare
uint256 constant HARD_STALENESS     = 72 hours;  // soglia hard — dato non più utilizzabile, revert
```

```solidity
enum FeedStatus { FRESH, WARNING, STALE, NEVER_UPDATED }

function getCurveStatus(bytes32 curveId) public view returns (FeedStatus) {
    YieldPoint memory p = curves[curveId];
    if (p.timestampUpdate == 0) return FeedStatus.NEVER_UPDATED;

    uint256 age = block.timestamp - p.timestampUpdate;
    if (age > HARD_STALENESS) return FeedStatus.STALE;
    if (age > WARNING_STALENESS) return FeedStatus.WARNING;
    return FeedStatus.FRESH;
}

function getYield(bytes32 curveId) external view returns (uint256 yield, uint256 updatedAt, FeedStatus status) {
    YieldPoint memory p = curves[curveId];
    require(p.valid, "invalid yield data");

    status = getCurveStatus(curveId);
    require(status != FeedStatus.STALE && status != FeedStatus.NEVER_UPDATED, "stale yield data");

    // FRESH o WARNING: il dato viene restituito comunque, RiskManager/caller
    // riceve lo status e puo' decidere se agire diversamente in caso di WARNING
    // (es. emettere un evento, applicare un piccolo margine di sicurezza, ecc.)
    return (p.yield, p.timestampUpdate, status);
}
```

**Come vengono usate le due soglie**:

- **`WARNING_STALENESS` (24h)**: superata, il dato resta **valido e utilizzabile** dal contratto (nessun revert) — segnala solo che il workflow CRE non ha aggiornato nella finestra attesa. È pensata per triggerare un alert **operativo** (fuori dalla catena critica di validazione onchain — tipicamente via evento emesso a lettura, o via il monitoring nativo della CRE UI), dando al team il tempo di controllare perché l'update non è arrivato prima che si arrivi all'hard stop.
- **`HARD_STALENESS` (72h)**: superata, il dato è considerato definitivamente inaffidabile e la read reverta — protezione di ultima istanza contro un guasto prolungato del workflow/provider, indipendentemente da quanto lentamente si muova il sottostante.

**Perché non un singolo valore stretto (es. 4-6h) come in un price feed volatile**: bloccare aggressivamente il protocollo su un dato che si muove di pochi bps al giorno avrebbe causato più danno operativo (depositi/redeem bloccati inutilmente per ritardi innocui) che beneficio di sicurezza — coerente con l'assenza di leva/liquidazioni nel protocollo.

**Perché non un singolo valore largo (es. solo 72h, senza soglia soft)**: si perderebbe il segnale precoce — senza la soglia di warning, un guasto del workflow verrebbe rilevato solo al momento del revert (72h dopo), invece che 48h prima tramite l'evento di warning.

---

## 7. Punti ancora aperti / da decidere

- [ ] **Comportamento su `valid = false`**: attualmente il design scelto sovrascrive `yield`/`timestampUpdate` anche quando il sanity check fallisce (fail-closed stretto: un singolo update anomalo mette il feed offline finché non arriva un nuovo dato valido). Alternativa discussa ma non ancora decisa in via definitiva: mantenere l'ultimo valore _valido_ in storage e ignorare silenziosamente gli update anomali isolati, lasciando che sia lo staleness check a farli scadere naturalmente nel tempo (comportamento meno aggressivo, minor rischio di bloccare depositi/redeem legittimi per un blip innocuo di una singola fonte). **Da decidere in base alla risk tolerance del protocollo.**

- [ ] **Soglie hardcoded vs governabili**: `MIN_YIELD`, `MAX_YIELD`, `MAX_DEVIATION_BPS`, `WARNING_STALENESS`, `HARD_STALENESS` — se costanti, più sicure ma rigide (rischio in scenari di stress con yield fuori range storico); se settabili da `OracleGovernanceMultiSig`, più flessibili ma il multisig diventa superficie d'attacco (se compromesso potrebbe allargare le soglie per far passare dati manipolati). Valutare timelock sull'aggiornamento delle soglie, coerente con quanto già previsto per `VaultBeacon`.
- [ ] **Meccanismo di notifica per `FeedStatus.WARNING`**: la soglia soft (24h) è pensata per alimentare un alert operativo, ma non è ancora definito il canale — evento onchain monitorato da un keeper/servizio esterno, integrazione con il monitoring nativo della CRE UI, o entrambi.

- [ ] **Architettura clone vs mapping unico per le curve**: non ancora deciso definitivamente se mantenere `USYields`/`UKYields`/`OthersYields` come clone EIP-1167 separati (per governance granulare per-paese/giurisdizione) che poi scrivono nell'aggregatore, oppure un unico `YieldsOracle` con mapping `curveId → YieldPoint` senza contratti clone dedicati. La scelta dipende da quanto serve isolare la governance per singola curva (es. compliance diversa per giurisdizione) vs semplicità architetturale.

- [ ] **Multi-chain / Forwarder non condiviso**: se in futuro il protocollo opera su più chain con Forwarder CRE diversi, l'`immutable forwarder` nell'implementation del clone va ridisegnato (spostato in `initialize()`), non ancora affrontato nel design attuale.

- [ ] **Monitoring/alerting operativo**: lo staleness check onchain è una rete di sicurezza a runtime (blocca operazioni con dati vecchi), non un sistema di notifica. Il monitoring primario di un workflow CRE che smette di aggiornare va gestito lato CRE UI/alerting (non ancora specificato come si integra con l'operatività del team).

- [ ] **Deviazione tra fonti multiple per lo stesso dato**: se in futuro si decidesse di aggregare più fonti per la stessa curva (non solo più nodi del DON sulla stessa fonte, ma provider diversi — es. per ridurre il rischio di manipolazione di una singola fonte), la logica di aggregazione (mediana tra fonti) andrebbe aggiunta nel workflow CRE; non ancora implementata, oggi ogni curva ha una singola fonte dati per workflow.

- [ ] **Race condition su deposit/redeem con dati stale**: discusso in astratto (circuit breaker onchain lato vault se il prezzo/yield è stale al momento del deposito) ma non ancora specificato come si integra con `TreasuryBondToken`/`Router` nel flusso di acquisto.

- [ ] **Gas cost del sanity check a scrittura su alta frequenza di update**: se la frequenza di update CRE aumenta molto (es. per ridurre la finestra di staleness su asset volatili), il costo cumulativo dei sanity check a scrittura andrebbe rivalutato, non ancora quantificato.
