# Strategia di Upgradability — OnChain Asset Manager

## Principio guida

Ogni evoluzione futura del protocollo rientra in una di due categorie:

- **Upgrade di stato**: si aggiunge nuova configurazione o nuovi dati a strutture già esistenti nel contratto (nuove entry in un mapping, nuovi slot, nuovi parametri). Il bytecode non cambia, quindi non serve alcun pattern di upgradability — basta che il contratto sia stato progettato in modo sufficientemente generico da accettare quella configurazione aggiuntiva senza modifiche di logica.
- **Upgrade di logica**: si introduce un comportamento nuovo che il contratto deployato non è in grado di eseguire con il codice esistente. Qui serve un pattern di upgradability (proxy) perché il bytecode stesso deve cambiare.

La distinzione non è sempre ovvia a priori: un'aggiunta che sembra "solo dato" può nascondere la necessità di logica diversa se il nuovo caso d'uso non rientra nelle assunzioni fatte in fase di design. Per questo, dove il rischio di questa ambiguità è più alto (nuove obbligazioni), si introduce comunque un margine di flessibilità (vedi strategyPerSlot) anche restando nel perimetro "senza upgrade".

---

## Parte 1 — Upgrade senza pattern di upgradability

### 1.1 Aggiunta di un nuovo metodo di pagamento

**Meccanismo**: `TreasuryBondToken` mantiene un mapping che associa ogni indirizzo di token accettato a un flag di abilitazione. Questo mapping vive esclusivamente in `TreasuryBondToken`, non duplicato altrove: sia i depositi diretti degli utenti sia i depositi effettuati tramite Vault passano dallo stesso contratto per il check, eliminando il rischio che due copie dello stesso stato (una nel Router, una nel token) finiscano disallineate.

**Processo di aggiunta**:

1. L'owner di `TreasuryBondToken` fornisce il price feed corrispondente al nuovo asset al `ConversionOracle`.
2. L'owner abilita l'asset nel mapping di `TreasuryBondToken`.
3. Da quel momento gli utenti possono depositare con il nuovo asset; il contratto calcola le quote da assegnare usando il price feed appena collegato.

**Responsabilità e limiti**:

- L'accesso alla funzione di abilitazione è riservato all'owner di `TreasuryBondToken`; il codice non impone alcuna restrizione automatica sul tipo di token che può essere aggiunto (ad esempio non verifica a livello di codice comportamenti anomali come fee-on-transfer o rebasing). La responsabilità di verificare l'idoneità tecnica del token prima di abilitarlo ricade sull'owner, come parte del processo di due diligence che precede la chiamata on-chain.
- La normalizzazione dei decimali tra asset diversi (es. 6 decimali per alcune stablecoin, 18 per altre) è gestita internamente dal contratto al momento del calcolo delle quote.

**Punto aperto, volutamente rimandato**: la strategia di custodia degli asset ricevuti in deposito all'interno della Treasury (mantenimento dell'asset originale vs conversione immediata verso un asset di riferimento) resta da definire ed è per ora messa in standby. Questa decisione avrà un impatto diretto sul modo in cui il `RiskManager` calcola la liquidità disponibile, quando verrà affrontata.

---

### 1.2 Aggiunta di nuove obbligazioni (nuovi slot ERC-3525)

**Meccanismo**: ogni obbligazione è identificata da uno slot ERC-3525. Un mapping stringa → slot (ad esempio "US30Y" → id dello slot) permette di associare un identificativo leggibile a ciascun nuovo slot creato. La funzione di deposito del Router accetta come parametro lo slot da cui l'utente vuole acquistare, rendendo l'aggiunta di una nuova obbligazione un'operazione puramente additiva dal punto di vista del Router.

**Precondizione obbligatoria per la conferma dello slot**: prima che un nuovo slot possa essere confermato e reso disponibile ai depositi, deve essere verificato che:

- la relativa proof of reserves sia già disponibile on-chain sul `ReservesOracle`;
- il relativo oracle di yield per quella obbligazione sia già collegato e funzionante.

In altre parole, non è possibile aprire un nuovo slot se mancano i dati di riserve o di rendimento corrispondenti: l'aggiunta dello slot è condizionata all'esistenza pregressa dell'infrastruttura dati necessaria a supportarlo, non il contrario.

**Flessibilità futura — strategyPerSlot**: pur restando nel perimetro di un'aggiunta di stato, il protocollo prevede la possibilità che ogni slot possa fare riferimento a una configurazione o strategia dedicata, invece di assumere che tutte le obbligazioni condividano esattamente la stessa logica di calcolo. Questa possibilità viene predisposta architetturalmente fin da subito, anche se nella pratica potrebbe non essere mai utilizzata se tutte le obbligazioni future si comportano in modo omogeneo. Il vantaggio è di evitare che l'aggiunta di un'obbligazione futura con caratteristiche strutturalmente diverse (convenzioni di calcolo, meccanismi di redemption differenti) costringa a un upgrade di logica non pianificato.

---

## Parte 2 — Upgrade che richiedono un pattern di upgradability

Con l'adozione dell'adapter pattern per i Vault, l'unico componente del protocollo che resta vincolato a un vero e proprio pattern di upgrade del bytecode è il layer di compliance ERC-3643, delegato alla governance esterna di Tokeny.

### 2.1 Layer di compliance ERC-3643 (T-REX)

Il layer di compliance basato sullo standard ERC-3643 adotta un proprio meccanismo di upgradability nativo, ispirato allo standard UUPS (ERC-1822) ma con una variante: invece di salvare direttamente l'indirizzo dell'implementazione nello storage del proxy, ogni contratto del layer si appoggia a un'Implementation Authority condivisa. L'upgrade avviene interagendo con questa autorità, che aggiorna simultaneamente tutti i contratti proxy ad essa collegati — un comportamento funzionalmente simile a un Beacon Proxy, pur partendo da uno standard diverso.

**Decisione presa**: la governance degli upgrade di questo layer resta affidata all'Implementation Authority gestita da Tokeny, senza deployare un'Implementation Authority proprietaria. Questo significa che gli aggiornamenti del layer di compliance (Identity Registry, Compliance, Claim Topics Registry, ecc.) dipendono dalle tempistiche e dalle decisioni di Tokeny come mantainer dello standard, non dal `TokenGovernanceMultiSig` del progetto. È una scelta consapevole che riduce l'onere di manutenzione a carico del team, in cambio di una minore sovranità diretta su questa parte specifica dello stack.

---

### 1.3 Vault — modello operator + Vault Factory (Minimal Proxy EIP-1167)

Dopo aver valutato sia il Beacon Proxy sia un adapter pattern in stile Morpho, si è arrivati a un'architettura più semplice e più aderente al reale caso d'uso dei Vault: ogni Vault ha un ruolo `operator`, che è l'unico indirizzo autorizzato a comprare e vendere quote di `TreasuryBondToken` per conto del Vault. L'aspetto chiave è che questo indirizzo può essere indifferentemente un wallet controllato da una persona (EOA) o un contratto che implementa una strategia automatizzata — dal punto di vista del Vault non c'è differenza, entrambi sono semplicemente "l'indirizzo autorizzato a operare in questo momento".

**Vault a gestione attiva (operator = EOA)**

L'Asset Manager, tramite il proprio wallet, decide manualmente quando comprare o vendere quote, e può anche scegliere di non fare nulla e lasciare i fondi depositati in liquidità. Non è richiesta alcuna approvazione preventiva per questo tipo di operatività: la responsabilità delle decisioni resta interamente in capo all'Asset Manager, che agisce entro l'unico vincolo imposto dal Vault stesso — il livello minimo di liquidità da mantenere, deciso dall'Asset Manager al momento del deploy del proprio Vault e applicato automaticamente dal contratto prima di eseguire qualunque operazione di acquisto.

**Vault a gestione passiva (operator = Strategy Contract)**

In questo caso l'operator è un contratto che implementa una logica di allocazione automatizzata (ad esempio ribilanciamento tra scadenze diverse in base alla curva degli yield, o un piano di accumulo temporale). Poiché in questo scenario è codice, e non una persona, a operare con permessi delegati sul Vault, questo tipo di operator richiede una verifica preventiva: solo strategie approvate da uno `StrategyRegistry`, gestito dal `TokenGovernanceMultiSig` con timelock, possono essere impostate come operator di un Vault. Un wallet EOA non necessita invece di alcuna approvazione, proprio perché in quel caso la responsabilità delle decisioni resta umana e diretta.

Il vincolo di liquidità minima si applica in egual modo a entrambi i casi, ed è imposto dal core del Vault indipendentemente da chi o cosa ricopre il ruolo di operator — in questo modo, anche un comportamento inatteso di una strategia automatizzata non può mai portare il Vault sotto la soglia di liquidità impostata dall'Asset Manager.

L'Asset Manager può cambiare operator in qualsiasi momento (passare da gestione manuale ad automatizzata, cambiare strategia, o tornare a gestione manuale) con una singola chiamata, senza alcun redeploy o impatto sugli altri Vault.

**Deploy dei Vault — Vault Factory con Minimal Proxy (EIP-1167)**

Per il deploy dei singoli Vault si è scelto un pattern factory basato su cloni minimali (EIP-1167), e non un Beacon Proxy né un deploy completo e indipendente per ogni istanza come nel factory di Uniswap V2. La `VaultFactory` deploya, per ogni nuovo Vault, un piccolo contratto proxy che punta in modo fisso e immutabile a un'unica `VaultImplementation` condivisa, dove risiede la logica core (accounting, gestione dell'operator, controllo della liquidità minima). A differenza del Beacon Proxy, questo puntatore non può essere cambiato dopo il deploy: ogni Vault clonato è vincolato per sempre alla versione di `VaultImplementation` esistente al momento della sua creazione, che è esattamente il comportamento immutabile desiderato. Rispetto al deploy completo di un intero contratto per ogni Vault (come avviene per le coppie di Uniswap V2), il pattern a cloni riduce significativamente il costo di gas di ogni nuovo deploy, poiché la logica pesante resta in un unico contratto condiviso e ogni clone ne detiene solo un riferimento.

Deploy e inizializzazione di un nuovo Vault avvengono in un'unica transazione atomica eseguita dalla `VaultFactory`, eliminando la finestra temporale in cui un proxy deployato ma non ancora inizializzato potrebbe essere inizializzato da un soggetto terzo con parametri diversi da quelli previsti.

**Limite da tenere presente**: poiché tutti i Vault dipendono dallo stesso indirizzo di `VaultImplementation` per la propria logica, quel contratto non deve mai poter essere reso inutilizzabile o compromesso (ad esempio tramite un percorso di inizializzazione richiamabile da terzi), perché un problema lì si ripercuoterebbe su tutti i Vault esistenti contemporaneamente. Inoltre, poiché `VaultImplementation` è immutabile, un eventuale bug scoperto nella logica core non è correggibile in-place: richiederebbe una nuova versione dell'implementazione e la migrazione dei fondi da parte degli Asset Manager verso Vault deployati sulla nuova versione.

---

## Riepilogo

| Tipo di modifica                      | Categoria                                                            | Meccanismo                                                                                           | Governance                                                                                                 |
| ------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Nuovo metodo di pagamento             | Upgrade di stato                                                     | Mapping in TreasuryBondToken + feed su ConversionOracle                                              | Owner di TreasuryBondToken                                                                                 |
| Nuova obbligazione (nuovo slot)       | Upgrade di stato (con margine di flessibilità via strategyPerSlot)   | Mapping stringa → slot, condizionato a reserves/yield oracle già presenti                            | Owner, previa verifica on-chain dei dati richiesti                                                         |
| Interazione Vault ↔ TreasuryBondToken | Upgrade di stato (composizione, non bytecode)                        | Ruolo operator sostituibile (EOA per gestione manuale, Strategy Contract per gestione automatizzata) | Asset Manager (setOperator) + TokenGovernanceMultiSig via StrategyRegistry solo per operator automatizzati |
| Deploy di nuovi Vault                 | N/A — Vault Factory (Minimal Proxy EIP-1167), logica core immutabile | VaultFactory clona VaultImplementation, puntatore fisso non modificabile                             | VaultFactory (deploy + init atomico)                                                                       |
| Layer di compliance ERC-3643          | Upgrade di logica                                                    | Proxy stile UUPS + Implementation Authority condivisa                                                | Tokeny (Implementation Authority esterna)                                                                  |
