<a id="l40"></a>
# Lezione 40 · OSPFv2: punto-punto e broadcast

*Parte V · Trovare la strada*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 40.5. |
| **Ti serve** | Quaderno e Packet Tracer con il file salvato in L39, `L39_ospf_tre_router_fatto.pkt`. |
| **Prima di questa lezione** | [L39 OSPF: come i router si parlano](L39_ospf.md#l39) (Hello, vicini, router ID, configurazione e verifica). |
| **Esame CCNA v2.0** | 3.3.a (adiacenze), 3.3.b (punto-punto), 3.3.c (broadcast: scelta di DR e BDR), 3.3.d (router ID). |

**Alla fine di questa lezione saprai:**

1. distinguere i tipi di rete OSPF **broadcast** e **punto-punto** e configurare `ip ospf network point-to-point`;
2. spiegare perché esistono il **DR** e il **BDR** e prevedere chi viene eletto, sapendo che l'elezione **non è preemptive**;
3. elencare in ordine gli **stati** di un vicino, da Down a Full, e dire che cosa succede in ognuno;
4. controllare i **requisiti** perché due router diventino adiacenti;
5. riconoscere i due «blocchi» classici: **2-WAY** fra due DROTHER (normale) ed **EXSTART** per un **MTU** diverso (guasto).

---

<a id="l40_1"></a>
## 40.1 Il caso di oggi: i vicini «bloccati»

*Un caso indipendente, con nomi inventati.*

All'Istituto tecnico «Valle Alta», nel laboratorio di reti, la professoressa Bassi ha preparato un esercizio: quattro router, `RA`, `RB`, `RC` e `RD`, collegati con la porta G0/0/0 allo **stesso switch**, sulla rete `10.10.0.0/24` (indirizzi da `.1` a `.4`). Router ID `10.0.0.1`, `10.0.0.2`, `10.0.0.3`, `10.0.0.4`. Tutti con OSPF in area 0 e i valori predefiniti. Davide e Elena li configurano, li accendono tutti insieme e controllano.

Davide, su `RA`, è preoccupato:

```
RA# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.0.0.2          1   2WAY/DROTHER    00:00:31    10.10.0.2       GigabitEthernet0/0/0
10.0.0.3          1   FULL/BDR        00:00:35    10.10.0.3       GigabitEthernet0/0/0
10.0.0.4          1   FULL/DR         00:00:37    10.10.0.4       GigabitEthernet0/0/0
```

> «Con RC e RD siamo FULL, ma con RB siamo fermi in 2WAY. È rotto qualcosa?»

Elena, su `RB`, vede un'altra cosa:

```
RB# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.0.0.1          1   2WAY/DROTHER    00:00:38    10.10.0.1       GigabitEthernet0/0/0
10.0.0.3          1   EXSTART/BDR     00:00:33    10.10.0.3       GigabitEthernet0/0/0
10.0.0.4          1   EXSTART/DR      00:00:36    10.10.0.4       GigabitEthernet0/0/0
```

> «Io sono bloccata in EXSTART con due vicini su tre. Abbiamo fatto lo stesso errore?»

La professoressa sorride: «Uno dei due blocchi è un guasto, l'altro no. Alla fine della lezione me lo direte voi.»

E all'Officina Rossi? Dopo L39 OSPF funziona fra `R1-OFFICINA` e `R-CARROZZERIA`. Il tecnico, guardando l'output di R1, ti fa notare una parola: `FULL/BDR`. «Sul collegamento con la carrozzeria ci sono due router e basta. Che bisogno c'è di un BDR?» Anche questa domanda trova risposta oggi.

<a id="l40_p"></a>
### Prova a indovinare

<a id="p-l40-01"></a>
**Prova a indovinare · P-L40-01** · *previsione*

Su `RA`, il vicino `RB` è in `2WAY/DROTHER`, mentre il DR e il BDR sono in `FULL`. Che cosa ne pensi?

- **A.** È un guasto: tutti i vicini devono arrivare a FULL.
- **B.** RA e RB hanno timer Hello diversi.
- **C.** È normale: due router che non sono né DR né BDR si fermano in 2-WAY.
- **D.** RA e RB hanno lo stesso router ID.

<a id="p-l40-02"></a>
**Prova a indovinare · P-L40-02** · *previsione*

Il DR del segmento è `RD`. Davide vorrebbe che fosse `RA`, e su RA alza la priorità OSPF da 1 a 100. Che cosa succede?

- **A.** RA diventa DR subito, al primo Hello.
- **B.** Niente, finché il DR e il BDR attuali restano attivi.
- **C.** Si ripete subito l'elezione e cadono tutte le adiacenze.
- **D.** RA diventa subito BDR, al posto di RC.

Le risposte arriveranno nei paragrafi 40.4 e 40.5.

<a id="l40_r"></a>
### Cosa ti serve già sapere

<a id="r-l40-01"></a>
**Controllo lampo · R-L40-01**

Che cosa scrive un router nell'Hello, e quando due router diventano «vicini»?

<details>
<summary>Riscontro</summary>

Router ID, area, maschera, timer Hello e dead, e l'elenco dei vicini già sentiti (più priorità, DR e BDR, che vedrai oggi). Due router sono vicini quando ciascuno trova **il proprio router ID** nell'Hello dell'altro. Rileggi [39.3 in L39](L39_ospf.md#l39_3).

</details>

<a id="r-l40-02"></a>
**Controllo lampo · R-L40-02**

In che ordine IOS sceglie il router ID OSPF?

<details>
<summary>Riscontro</summary>

Comando `router-id`; poi l'indirizzo più alto fra le loopback attive; poi l'indirizzo più alto fra le altre interfacce attive. Rileggi [39.6 in L39](L39_ospf.md#l39_6).

</details>

<a id="r-l40-03"></a>
**Controllo lampo · R-L40-03**

Uno switch riceve su una porta un frame multicast diretto a `01:00:5e:00:00:05` (l'Hello OSPF per `224.0.0.5`). In mancanza di funzioni particolari, dove lo manda?

<details>
<summary>Riscontro</summary>

Come un broadcast: lo **inonda** su tutte le porte della VLAN tranne quella di ingresso. Per questo, su un segmento con uno switch, l'Hello di un router arriva a **tutti** gli altri router. Rileggi [11.4 in L11](L11_ethernet_frame_mac.md#l11_4) e [12.3 in L12](L12_switch.md#l12_3).

</details>

---

<a id="l40_2"></a>
## 40.2 Due tipi di rete

OSPF non tratta tutti i collegamenti allo stesso modo. Su ogni interfaccia c'è un **tipo di rete** (*network type*), che decide quanti vicini ci si aspettano e come ci si organizza con loro.

- **Broadcast.** Un segmento dove possono esserci **molti** router, che si raggiungono tutti con un solo messaggio multicast: è il caso tipico di più router collegati allo stesso switch Ethernet, come al Valle Alta. Su questo tipo di rete OSPF elegge un **DR** e un **BDR** (40.3). È il tipo **predefinito sulle interfacce Ethernet**, anche quando dall'altra parte c'è un solo router.
- **Punto-punto** (*point-to-point*). Un collegamento con **esattamente due** router, uno per lato. Niente elezione: i due diventano adiacenti e basta. È il tipo predefinito sulle vecchie interfacce seriali (con HDLC o PPP); su Ethernet lo imposti tu, su **entrambi** i capi, con `ip ospf network point-to-point` (40.8).

<a id="t-l40-01"></a>
**Tabella 40.1 · T-L40-01** · i due tipi di rete OSPF del CCNA

| | Broadcast | Punto-punto |
| --- | --- | --- |
| Predefinito su | Ethernet | seriali (HDLC, PPP) |
| Router sul segmento | da 2 a molti | esattamente 2 |
| DR e BDR | **sì**, eletti | **no** |
| Hello / dead predefiniti | 10 / 40 s | 10 / 40 s |
| Indirizzi degli Hello | `224.0.0.5` | `224.0.0.5` |
| In `show ip ospf neighbor` | `FULL/DR`, `FULL/BDR`, `FULL/DROTHER`, `2WAY/DROTHER` | `FULL/  -` |
| In `show ip ospf interface brief`, colonna State | `DR`, `BDR`, `DROTH` | `P2P` |

Esistono anche altri tipi, pensati per tecnologie WAN ormai rare (le reti **NBMA**, *Non-Broadcast Multi-Access*, come Frame Relay, con Hello ogni 30 secondi e dead a 120). All'esame basta sapere che esistono.

Ecco la risposta alla domanda del tecnico: il collegamento officina–carrozzeria è Ethernet, quindi per OSPF è **broadcast**, anche se i router sono due. Per questo c'è stata un'elezione, e R-CARROZZERIA è risultato BDR. Funziona, ma è lavoro inutile: in 40.8 lo sistemerai.

---

<a id="l40_3"></a>
## 40.3 Perché serve un DR

Immagina il segmento del Valle Alta senza nessun accorgimento: ogni router diventa adiacente con **ogni** altro e sincronizza con ciascuno il database. Con 4 router le adiacenze sono 6; con 10 router, 45. E quando un collegamento cambia, ogni router avvisa tutti gli altri, che a loro volta si confermano a vicenda: un'assemblea di condominio dove tutti parlano con tutti.

La soluzione di OSPF è quella dell'assemblea ben organizzata: si elegge un **amministratore**.

- Il **DR** (*Designated Router*, router designato) è il centro del segmento. Ogni router diventa adiacente (FULL) **con il DR**, gli manda le novità e le riceve da lui. Il DR scrive anche l'**LSA di tipo 2** (*Network LSA*) che descrive il segmento e i router collegati ([39.4](L39_ospf.md#l39_4)).
- Il **BDR** (*Backup Designated Router*) è il vice: anche lui diventa adiacente con tutti e tiene il database pronto, così se il DR cade subentra subito, senza ricominciare da capo.
- Tutti gli altri sono **DROTHER** («DR other», gli altri). Fra loro si conoscono (sono **vicini**, in 2-WAY) ma **non** diventano adiacenti.

Gli aggiornamenti usano due indirizzi multicast: i DROTHER mandano le novità a **`224.0.0.6`** (*AllDRouters*, «solo DR e BDR»); il DR le ridistribuisce a tutti con **`224.0.0.5`** (*AllSPFRouters*).

Con n router su un segmento, le adiacenze diventano 2 × (n − 2) + 1: ogni DROTHER con DR e BDR, più quella fra DR e BDR.

<a id="t-l40-02"></a>
**Tabella 40.2 · T-L40-02** · adiacenze su un segmento condiviso

| Router sul segmento | Tutti con tutti: n × (n − 1) ÷ 2 | Con DR e BDR: 2 × (n − 2) + 1 | Coppie di DROTHER in 2-WAY |
| --- | --- | --- | --- |
| 4 (Valle Alta) | 6 | 5 | 1 |
| 6 | 15 | 9 | 6 |
| 10 | 45 | 17 | 28 |

<a id="f-l40-01"></a>
**Figura 40.1**

![Confronto fra sei router su uno switch. Senza DR ci sono 15 adiacenze, una per ogni coppia. Con un DR e un BDR ogni router è adiacente solo con loro: 9 adiacenze; le coppie di router DROTHER restano vicine in 2-WAY, senza adiacenza.](../figure/L40/F-L40-01.svg)

Sei router su uno switch: senza DR ogni coppia sincronizza il database (15 adiacenze); con DR e BDR le adiacenze sono 9, e le coppie di DROTHER restano in 2-WAY.

<a id="q-l40-01"></a>
**Ferma e prova · Q-L40-01** · *scelta singola*

Su un segmento broadcast, a quale indirizzo un DROTHER manda un aggiornamento destinato al DR e al BDR?

- **A.** `224.0.0.6`
- **B.** `224.0.0.5`
- **C.** `255.255.255.255`
- **D.** All'indirizzo unicast del DR soltanto

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: `224.0.0.6`, *AllDRouters*, lo ascoltano solo DR e BDR.
- **B.** `224.0.0.5` è «tutti i router OSPF»: lo usano gli Hello e il DR quando ridistribuisce.
- **C.** OSPF non usa il broadcast IP.
- **D.** Il BDR deve ricevere gli stessi aggiornamenti per essere pronto a subentrare.

</details>

---

<a id="l40_4"></a>
## 40.4 L'elezione del DR e del BDR

L'elezione avviene su **ogni segmento broadcast**, separatamente: un router può essere DR su un'interfaccia e DROTHER su un'altra. Le regole:

1. Vince chi ha la **priorità OSPF** più alta sull'interfaccia. La priorità va da 0 a 255, **predefinita 1**, e si imposta con `ip ospf priority <valore>` nell'interfaccia.
2. A parità di priorità, vince il **router ID** più alto.
3. Un router con priorità **0** non può essere né DR né BDR: partecipa come DROTHER. Se **tutti** i router del segmento hanno priorità 0, nessuno diventa DR: restano tutti in 2-WAY e non si scambiano le route. È un errore di configurazione.
4. Il secondo classificato diventa **BDR**.

E la regola che sorprende tutti: **l'elezione non è preemptive.** Una volta eletti, DR e BDR restano tali finché sono attivi, anche se arriva un router con priorità o router ID più alti. Il nuovo arrivato diventa DROTHER e aspetta.

Ecco la risposta a **P-L40-02**: è la **B**. Alzare la priorità di RA a 100 **non cambia nulla** finché RD (DR) e RC (BDR) restano attivi: la priorità conta solo alla prossima elezione. Non succede niente «al primo Hello» (**A**), l'elezione non si ripete da sola e le adiacenze non cadono (**C**), e RA non scavalca neanche il BDR (**D**). Quando il DR cade, il BDR **diventa DR** e si elegge un **nuovo BDR**; se cade il BDR, si elegge solo un nuovo BDR. È in quel momento che la priorità 100 di RA conta.

Perché non preemptive? Perché ogni cambio di DR costringe tutti i router del segmento a rifare le adiacenze: meglio un DR «non ideale» ma stabile.

C'è anche un'attesa. Quando un'interfaccia OSPF si accende su un segmento broadcast, il router resta per un **wait time** pari al dead interval (**40 secondi**) nello stato **WAIT**, ascoltando gli Hello per scoprire se un DR c'è già. Se nessuno si fa vivo, alla fine si elegge da solo. Ecco perché in L39 il ruolo di DR dipendeva da **chi avevi configurato prima**: R1, rimasto solo per più di 40 secondi su ogni collegamento, si è eletto DR; R-CARROZZERIA e R3, arrivati dopo, hanno trovato il posto occupato e sono diventati BDR. Se invece accendi tutti i router insieme, vince il router ID più alto.

> **Errore tipico · «Il DR è il router con il router ID più alto».** È vero solo se tutti partono insieme e con la stessa priorità. Nella realtà conta anche **l'ordine di accensione**: il primo router attivo sul segmento, se resta solo per 40 secondi, diventa DR e ci resta. All'esame leggi bene se la domanda parla di un'elezione «da zero» o di un router che si aggiunge dopo.

<a id="es-l40-01"></a>
**Esempio svolto · ES-L40-01** · cinque router, tutti accesi insieme

Su uno switch ci sono cinque router, accesi nello stesso momento:

| Router | Priorità | Router ID |
| --- | --- | --- |
| R-NORD | 1 | `10.1.1.1` |
| R-SUD | 50 | `10.1.1.2` |
| R-EST | 50 | `10.1.1.9` |
| R-OVEST | 0 | `10.1.1.200` |
| R-CENTRO | 1 | `10.1.1.100` |

1. **Escludi** chi ha priorità 0: R-OVEST, anche se ha il router ID più alto, sarà DROTHER.
2. **Priorità più alta:** R-SUD e R-EST, a pari merito con 50.
3. **Spareggio con il router ID:** `10.1.1.9` è più alto di `10.1.1.2`. **DR = R-EST**.
4. **Il secondo:** R-SUD (priorità 50) batte R-CENTRO e R-NORD (priorità 1). **BDR = R-SUD**.
5. R-NORD, R-CENTRO e R-OVEST sono DROTHER: fra loro restano in 2-WAY (3 coppie).

**Il ragionamento in breve:** fuori i «0»; poi priorità; poi router ID; il primo DR, il secondo BDR. E solo se partono insieme.

<a id="cg-l40-01"></a>
**Caso guidato · CG-L40-01** · come far diventare DR il router RA

Al Valle Alta il DR è RD (`10.0.0.4`), il BDR è RC (`10.0.0.3`). Davide ha messo `ip ospf priority 100` su RA. Ora prova a «spostare» il DR. Completa.

1. Su RD scrive `clear ip ospf process` e conferma. RD perde le adiacenze. Il BDR, **____**, diventa DR. Si elegge un nuovo BDR fra RA (priorità 100), RB e RD (priorità 1): vince **____**.
2. Ora il DR è RC e il BDR è RA. Davide ripete `clear ip ospf process` su **____**.
3. Il BDR RA diventa **____**. Il nuovo BDR, fra RB, RC e RD, tutti con priorità 1, è **____**, perché ha il router ID più alto.

<details>
<summary>Riscontro</summary>

1. **RC** diventa DR; nuovo BDR **RA**, grazie alla priorità 100.
2. Su **RC**, il DR attuale.
3. RA diventa **DR**; il nuovo BDR è **RD** (`10.0.0.4`).

Morale: con un'elezione non preemptive, RA diventa DR solo dopo che sono caduti **tutti e due i router in carica**, il DR e il BDR. L'ordine non conta: qui Davide ha cominciato dal DR; cominciando dal BDR, RA diventerebbe subito BDR e poi, alla caduta del DR, DR. In una rete vera si sceglie la priorità **prima** di accendere i router, così l'elezione va bene da sola.

</details>

<a id="f-l40-02"></a>
**Figura 40.2**

![Quattro router su uno switch eleggono il DR e il BDR: con la stessa priorità vincono i router ID più alti, RD come DR e RC come BDR. Quando RA alza la priorità a 100 non cambia nulla; solo quando sono caduti sia il DR sia il BDR iniziali, RA sale fino a diventare DR.](../figure/L40/F-L40-02.svg)

L'elezione del DR e del BDR sul segmento del Valle Alta, e che cosa succede quando un router alza la propria priorità.

<a id="q-l40-02"></a>
**Ferma e prova · Q-L40-02** · *scelta singola*

Tre router su uno switch, accesi insieme, tutti con la priorità predefinita: R-A (router ID `192.168.1.1`), R-B (`10.255.0.1`), R-C (`172.31.0.1`). Chi diventa DR?

- **A.** R-A
- **B.** R-B
- **C.** R-C
- **D.** Nessuno: con priorità tutte uguali non c'è elezione.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: a parità di priorità vince il router ID più alto, e `192` è più di `172` e di `10`.
- **B.** Hai guardato il secondo ottetto: il confronto parte dal primo.
- **C.** `172.31.0.1` è il secondo classificato: è il BDR.
- **D.** L'elezione c'è sempre su un segmento broadcast; la parità si scioglie con il router ID.

</details>

---

<a id="l40_5"></a>
## 40.5 Gli stati di un vicino

Fra il primo Hello e lo stato FULL, due router attraversano una serie di **stati**. Conoscerli serve soprattutto quando qualcosa si blocca: lo stato in cui ci si ferma dice dove cercare.

Gli stati usano i **cinque tipi di pacchetto** di OSPF: **Hello** (tipo 1), **Database Description** o DBD (tipo 2, l'indice del proprio database), **Link-State Request** o LSR (tipo 3, «mandami questo LSA»), **Link-State Update** o LSU (tipo 4, gli LSA veri e propri) e **Link-State Acknowledgment** o LSAck (tipo 5, la ricevuta). Siccome OSPF non usa TCP, l'affidabilità se la costruisce da solo con le ricevute.

<a id="t-l40-03"></a>
**Tabella 40.3 · T-L40-03** · gli stati di un vicino OSPF

| Stato | Che cosa è successo | Pacchetti |
| --- | --- | --- |
| **Down** | Nessun Hello ricevuto dal vicino nell'ultimo dead interval (o non ancora). | — |
| **Init** | Ho ricevuto un Hello del vicino, ma il mio router ID non c'è ancora nel suo elenco: lui non mi ha ancora sentito. | Hello |
| **2-Way** | Il mio router ID è nel suo Hello: comunicazione nei due sensi. Sui segmenti broadcast qui si elegge DR e BDR, e **due DROTHER si fermano qui**. | Hello |
| **ExStart** | Si decide chi guida lo scambio dei database (il *master*, con il router ID più alto) e da che numero partire. Qui si scopre un **MTU** diverso. | DBD vuoti |
| **Exchange** | Ognuno manda all'altro l'indice del proprio LSDB. | DBD |
| **Loading** | Ognuno chiede gli LSA che gli mancano e li riceve, con le ricevute. | LSR, LSU, LSAck |
| **Full** | I database sono identici: **adiacenza completa**. | Hello (e LSU quando qualcosa cambia) |

Esiste anche uno stato **Attempt**, usato solo sulle reti NBMA con vicini configurati a mano: puoi ignorarlo.

Ecco la risposta a **P-L40-01**: è la **C**. `2WAY/DROTHER` fra RA e RB è **normale**: sono due DROTHER, si sentono a vicenda (2-Way), ma non diventano adiacenti, perché ognuno sincronizza il database solo con il DR e il BDR. Non è un guasto (**A**): «tutti FULL» vale solo con i vicini che sono DR o BDR, o sui collegamenti punto-punto. Con timer diversi (**B**) non si arriverebbe neppure a 2-Way: i due non sarebbero vicini. Con lo stesso router ID (**D**) IOS segnalerebbe un errore e l'adiacenza non funzionerebbe (40.6).

Il blocco di Elena, in **EXSTART**, invece, è un guasto vero: lo risolvi in 40.7.

<a id="f-l40-03"></a>
**Figura 40.3**

![La scala degli stati OSPF: Down, Init, 2-Way, ExStart, Exchange, Loading, Full. Con gli Hello si arriva a 2-Way; con i DBD si passa per ExStart ed Exchange; con richieste e aggiornamenti si passa per Loading fino a Full. Due DROTHER si fermano normalmente a 2-Way; un MTU diverso blocca in ExStart o in Exchange.](../figure/L40/F-L40-03.svg)

Gli stati di un'adiacenza OSPF, da Down a Full, con i pacchetti scambiati in ogni passo; fra due DROTHER il percorso si ferma a 2-Way.

<a id="q-l40-03"></a>
**Ferma e prova · Q-L40-03** · *riordino*

Metti in ordine gli stati che due router attraversano dopo Down, fino all'adiacenza completa.

- **A.** Exchange
- **B.** Init
- **C.** Full
- **D.** ExStart
- **E.** 2-Way
- **F.** Loading

<details>
<summary>Riscontro</summary>

**Ordine corretto: B, E, D, A, F, C.**

Init (mi senti?), 2-Way (ci sentiamo), ExStart (chi guida?), Exchange (gli indici), Loading (i pezzi mancanti), Full (uguali).

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: perché due DROTHER restano in 2-WAY? Se un router con priorità 200 si aggiunge a un segmento dove il DR esiste già, diventa DR?

---

<a id="l40_6"></a>
## 40.6 Che cosa deve coincidere

Due router diventano vicini, e poi adiacenti, solo se alcuni parametri vanno d'accordo. Quasi tutti sono scritti negli Hello: se uno non torna, l'Hello viene scartato, di solito senza avvisi. L'eccezione più comune è l'area diversa, che IOS segnala spesso nel log con un messaggio `%OSPF-4-ERRRCV` che parla di *mismatch area ID*.

<a id="t-l40-04"></a>
**Tabella 40.4 · T-L40-04** · requisiti per l'adiacenza OSPFv2

| Parametro | Che cosa serve | Se non va |
| --- | --- | --- |
| Area | **uguale** sull'interfaccia dei due lati | nessun vicino |
| Subnet e maschera | **stessa** subnet; sui segmenti broadcast anche la **stessa maschera** | nessun vicino |
| Hello e dead interval | **uguali** (predefiniti 10 e 40 s) | nessun vicino |
| Autenticazione | stesso tipo e stessa chiave | nessun vicino |
| Tipo di area (*stub*, cenno in L69) | uguale | nessun vicino |
| Interfaccia passiva | **non** passiva su nessuno dei due lati | nessun vicino (niente Hello) |
| Router ID | **diverso** | messaggio che comincia con `%OSPF-4-DUP_RTRID`, adiacenza che non funziona |
| MTU dell'interfaccia | **uguale** | vicini, ma **bloccati in EXSTART/EXCHANGE** |
| Tipo di rete | coerente sui due lati | l'adiacenza può anche salire, ma le route mancano o sono sbagliate |
| Process ID, priorità, costo | **non** devono coincidere | — |

Nota la differenza fra le righe. Quasi tutti i problemi impediscono di diventare **vicini**: in `show ip ospf neighbor` non compare proprio nulla. L'MTU diverso, invece, si vede: i vicini ci sono, ma non arrivano a FULL.

Un router ID duplicato produce un messaggio che merita di essere riconosciuto. Guarda l'inizio, `%OSPF-4-DUP_RTRID`, e la parola *duplicate*: il resto cambia con il caso e con la versione. Per esempio:

```
%OSPF-4-DUP_RTRID1: Detected router with duplicate router ID 2.2.2.2 in area 0
```

Succede, per esempio, quando si copia la configurazione di un router su un altro e si dimentica di cambiare `router-id`.

### I timer

I timer si cambiano per interfaccia:

```
R1-OFFICINA(config-if)# ip ospf hello-interval 5
R1-OFFICINA(config-if)# ip ospf dead-interval 20
```

Se cambi solo l'Hello, IOS porta da solo il dead interval a **quattro volte** il nuovo valore. Ma i due lati devono avere **gli stessi** valori: se li cambi su un router, li cambi anche sul vicino. Timer più corti fanno scoprire prima un vicino morto, al prezzo di più Hello. Li leggi con `show ip ospf interface`:

```
R1-OFFICINA# show ip ospf interface GigabitEthernet0/0/2
GigabitEthernet0/0/2 is up, line protocol is up
  Internet Address 192.168.10.241/30, Area 0, Attached via Network Statement
  Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 1
  …
  Transmit Delay is 1 sec, State DR, Priority 1
  Designated Router (ID) 1.1.1.1, Interface address 192.168.10.241
  Backup Designated router (ID) 2.2.2.2, Interface address 192.168.10.242
  Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5
  …
  Neighbor Count is 1, Adjacent neighbor count is 1
    Adjacent with neighbor 2.2.2.2  (Backup Designated Router)
```

È l'output più ricco per diagnosticare un'adiacenza: area, tipo di rete, costo, stato e priorità dell'interfaccia, chi sono DR e BDR, timer, quanti vicini e quanti adiacenti.

<a id="q-l40-04"></a>
**Ferma e prova · Q-L40-04** · *scelta multipla (più risposte giuste)*

Quali parametri **devono coincidere** perché due router OSPFv2 diventino adiacenti su un segmento Ethernet? Seleziona tutte le risposte corrette.

- **A.** Il numero di processo OSPF (`router ospf 1`).
- **B.** L'area dell'interfaccia.
- **C.** Hello e dead interval.
- **D.** La priorità OSPF.
- **E.** L'MTU dell'interfaccia.

<details>
<summary>Riscontro</summary>

**Risposte corrette: B, C, E.**

- **A.** Il process ID è locale: `router ospf 1` e `router ospf 7` si parlano.
- **B.** Corretta.
- **C.** Corretta.
- **D.** La priorità serve solo all'elezione; è normale che sia diversa.
- **E.** Corretta: con MTU diverso i vicini restano bloccati in EXSTART/EXCHANGE.

</details>

---

<a id="l40_7"></a>
## 40.7 Il caso risolto: EXSTART

Torniamo al Valle Alta. RA vede tutto a posto: RC e RD in FULL, RB in 2-WAY, che ora sai essere normale. RB, invece, non riesce a sincronizzarsi con il DR e il BDR: resta in **EXSTART**. Dopo un po' compare un messaggio come questo, e il tentativo ricomincia:

```
%OSPF-5-ADJCHG: Process 1, Nbr 10.0.0.4 on GigabitEthernet0/0/0 from EXSTART to DOWN,
 Neighbor Down: Too many retransmissions
```

I vicini ci sono, quindi area, subnet, timer e autenticazione vanno bene. Il blocco è nello scambio dei DBD. Nei DBD ogni router scrive l'MTU della propria interfaccia, cioè il pacchetto IP più grande che può mandare; un router che riceve un DBD con un MTU **più grande** del proprio lo rifiuta, perché i pacchetti del vicino potrebbero non stargli. Elena guarda l'interfaccia:

```
RB# show ip interface GigabitEthernet0/0/0
GigabitEthernet0/0/0 is up, line protocol is up
  Internet address is 10.10.0.2/24
  Broadcast address is 255.255.255.255
  …
  MTU is 1400 bytes
  …
```

Sugli altri tre router il valore è 1500. Nella configurazione di RB c'era una riga `ip mtu 1400` rimasta da un esercizio della settimana prima. La correzione:

```
RB(config)# interface GigabitEthernet0/0/0
RB(config-if)# no ip mtu
```

In pochi secondi RB passa per Exchange e Loading e arriva in FULL con RD e RC. Con RA resta in 2-WAY, come deve.

Dall'altra parte, sui router con MTU più grande, lo stesso vicino può comparire in EXSTART o in EXCHANGE: dipende da chi rifiuta che cosa. La regola pratica non cambia: **vicini bloccati in EXSTART/EXCHANGE = controlla l'MTU** delle due interfacce.

> **Sotto il cofano · `ip ospf mtu-ignore`.** Esiste un comando di interfaccia che dice a OSPF di non controllare l'MTU nei DBD. Fa sparire il sintomo, ma non la causa: se gli MTU sono davvero diversi, prima o poi un pacchetto grande verrà perso. Si usa solo quando la differenza è voluta e innocua; la soluzione normale è rendere uguali gli MTU.

Ecco quindi la risposta della professoressa: il 2-WAY di Davide è il comportamento previsto fra DROTHER; l'EXSTART di Elena è un guasto, un MTU diverso.

<a id="q-l40-05"></a>
**Ferma e prova · Q-L40-05** · *scelta singola*

Due router collegati da un cavo restano a lungo con il vicino in `EXSTART`. Hello e dead interval sono uguali. Che cosa controlli per primo?

- **A.** La priorità OSPF delle due interfacce.
- **B.** La banda di riferimento.
- **C.** Il process ID dei due router.
- **D.** L'MTU IP delle due interfacce.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** La priorità influisce sull'elezione, non sullo scambio dei database.
- **B.** Un riferimento diverso cambia i costi, non blocca l'adiacenza.
- **C.** Il process ID è locale e non viene confrontato.
- **D.** Giusto: EXSTART/EXCHANGE è il sintomo classico di MTU diversi.

</details>

---

<a id="l40_8"></a>
## 40.8 Punto-punto, in officina

Torniamo alla domanda del tecnico. Il collegamento fra `R1-OFFICINA` e `R-CARROZZERIA` è un punto-punto del provider: dall'altra parte del cavo di R1 c'è solo R-CARROZZERIA, e sempre ci sarà. Eleggere un DR e un BDR fra due router è inutile: c'è l'attesa di 40 secondi all'accensione, un LSA di tipo 2 in più nel database e un ruolo (`DR`/`BDR`) che confonde chi legge gli output.

Si dice a OSPF che il collegamento è punto-punto, **su entrambi i lati**:

```
R1-OFFICINA(config)# interface GigabitEthernet0/0/2
R1-OFFICINA(config-if)# ip ospf network point-to-point
```

```
R-CARROZZERIA(config)# interface GigabitEthernet0/0/0
R-CARROZZERIA(config-if)# ip ospf network point-to-point
```

Al cambio, l'adiacenza cade e risale in pochi secondi: per questo lo fai a fine giornata, con la carrozzeria chiusa. Fra il primo e il secondo comando i due lati hanno tipi diversi: non lasciare il lavoro a metà.

```
R1-OFFICINA# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           0   FULL/  -        00:00:36    192.168.10.242  GigabitEthernet0/0/2
```

Il ruolo è un trattino: nessun DR, nessun BDR. Nella colonna *Pri* puoi trovare 0 oppure 1, secondo la versione: qui non conta, perché su un punto-punto non c'è elezione. E l'interfaccia:

```
R1-OFFICINA# show ip ospf interface brief
Interface    PID   Area            IP Address/Mask    Cost  State Nbrs F/C
Gi0/0/2      1     0               192.168.10.241/30  1     P2P   1/1
…
```

In `show ip ospf interface GigabitEthernet0/0/2` leggeresti `Network Type POINT_TO_POINT` e nessuna riga su DR e BDR.

> **Nel mondo reale · Ethernet fra due router.** Fra due router collegati direttamente, o attraverso un circuito punto-punto del provider, molti amministratori configurano sempre `ip ospf network point-to-point`. Lascia invece il tipo broadcast dove su un segmento possono esserci più di due router: un punto-punto con tre router non funziona.

<a id="q-l40-06"></a>
**Ferma e prova · Q-L40-06** · *vero o falso, con motivazione*

«Dopo `ip ospf network point-to-point` su entrambi i lati, `show ip ospf neighbor` mostra il vicino in `FULL/DR`.»

<details>
<summary>Riscontro</summary>

**Falso.** Sul punto-punto non si elegge nessun DR: lo stato è `FULL/  -`. `FULL/DR` lo vedi solo dove si elegge un DR, per esempio su un segmento broadcast.

</details>

---

<a id="l40_9"></a>
## 40.9 Laboratorio: ruoli, priorità e punto-punto

<a id="a-l40-01"></a>
**Attività · A-L40-01** · i ruoli sul triangolo, poi tutto punto-punto

Apri `L39_ospf_tre_router_fatto.pkt` (il triangolo di L39, Figura 39.3).

1. **Elezione da zero.** All'apertura del file i tre router si accendono insieme. Su un foglio disegna il triangolo e, usando solo i router ID, **prevedi** DR e BDR di ogni lato. Poi aspetta almeno un minuto (o usa *Fast Forward Time*) e controlla su ognuno dei tre router con `show ip ospf interface brief` e `show ip ospf neighbor`.
2. **La priorità che aspetta.** Su R1, interfaccia G0/0/2 (verso la carrozzeria): `ip ospf priority 100`. Guarda `show ip ospf neighbor` su R1: è cambiato qualcosa? Poi su R-CARROZZERIA scrivi `clear ip ospf process`, conferma con `yes` e, quando le adiacenze sono risalite, guarda di nuovo. Se in Packet Tracer i ruoli non si aggiornano, salva la configurazione dei router e il file, chiudi e riapri.
3. **Priorità 0.** Su R3-LAB, interfaccia G0/0/0 (verso R1): `ip ospf priority 0`. Chi è DR adesso su quel lato? Se i ruoli non sono cambiati, su R3 `clear ip ospf process` e ricontrolla. Alla fine togli le due prove con `no ip ospf priority`, su R1 G0/0/2 e su R3 G0/0/0.
4. **Tutto punto-punto.** Su **entrambi i capi** di ognuno dei tre collegamenti fra router (sei interfacce): `ip ospf network point-to-point`. Sugli apparati veri le adiacenze risalgono in pochi secondi; in Packet Tracer possono restare giù. Quindi, finite le sei interfacce, su tutti e tre i router dai `copy running-config startup-config` e poi `reload`, confermando con Invio. Quando sono ripartiti, ricontrolla `show ip ospf neighbor` e `show ip ospf interface brief`.
5. La configurazione è già salvata nei router: salva il file, con *Save As* con il nome `L40_ospf_punto_punto.pkt`.

<details>
<summary>Che cosa aspettarsi</summary>

1. Vince il router ID più alto su ogni lato: R1–R-CARROZZERIA → DR **R-CARROZZERIA** (2.2.2.2), BDR R1; R1–R3 → DR **R3** (3.3.3.3), BDR R1; R-CARROZZERIA–R3 → DR **R3**, BDR R-CARROZZERIA. In L39, invece, R1 era DR dei suoi lati, perché l'avevi configurato per primo: stessa rete, ordine diverso, ruoli diversi. Se vedi ancora altro, un router si è acceso con qualche secondo di vantaggio: la non preemption fa il resto.
2. Alzare la priorità non cambia nulla: il DR resta R-CARROZZERIA (R1 la vede ancora `FULL/DR`). Dopo il `clear`, R1, che era BDR, diventa DR, e R-CARROZZERIA torna come BDR: ora R1 la vede `FULL/BDR`.
3. Lo zero è un caso speciale. **Alzare** una priorità non scalza il DR in carica, ma la priorità **0** rende il router **ineleggibile**: se R3 era DR, deve lasciare il posto senza aspettare un guasto. (Se il simulatore non lo fa subito, `clear ip ospf process` lo costringe.) Alla fine, sul collegamento R1–R3, R1 è DR e non c'è BDR, perché R3 non può esserlo: R1 vede `3.3.3.3  0  FULL/DROTHER`, R3 vede `1.1.1.1  1  FULL/DR`.
4. Tutti i vicini in `FULL/  -` (nella colonna *Pri* può esserci 0 o 1); tutte le interfacce fra router in stato `P2P` (in Packet Tracer può esserci scritto `POINT`). Le LAN passive restano di tipo broadcast (in `show ip ospf interface brief` compaiono come `DR` con 0 vicini), e va bene così. Se dimentichi un lato, su quel collegamento vedrai un comportamento strano: i due lati non sono d'accordo sul tipo di rete.

L'ultima colonna di `show ip ospf interface brief` (*Nbrs F/C*) in Packet Tracer può dire `0/0` anche con i vicini attivi: conta quelli di `show ip ospf neighbor`. Se la tua versione è vecchia e rifiuta `ip ospf network point-to-point`, salta il punto 4: L41 si può fare lo stesso, e in OSPFv2 vedrai ancora DR e BDR.

</details>

<a id="a-l40-02"></a>
**Attività · A-L40-02** · variante senza istruzioni: il laboratorio del Valle Alta

Costruisci in un file nuovo, `L40_segmento_condiviso.pkt`, il laboratorio di 40.1: quattro router ISR4331 con G0/0/0 collegate a uno switch 2960, rete `10.10.0.0/24`, router ID da `10.0.0.1` a `10.0.0.4`, OSPF in area 0 con un solo comando `network`. Poi:

- ottieni **RD** come DR e **RC** come BDR (pensa a come accenderli «insieme»);
- fai diventare **RA** DR senza toccare RB, RC, RD se non con `clear ip ospf process`;
- **facoltativo:** riproduci il guasto di Elena su RB e risolvilo. Packet Tracer potrebbe non simularlo.

<details>
<summary>Che cosa aspettarsi</summary>

- Configura tutti e quattro, salva, chiudi e riapri il file: con l'accensione contemporanea vincono i router ID più alti, RD e RC. Su RA, `show ip ospf neighbor` deve somigliare al primo output di 40.1 (senza il guasto). Il comando `network 10.10.0.0 0.0.0.255 area 0` va bene su tutti e quattro.
- `ip ospf priority 100` su RA, poi `clear ip ospf process` su RD (RC diventa DR, RA BDR) e poi su RC (RA diventa DR, RD BDR), come in CG-L40-01.
- `ip mtu 1400` sulla G0/0/0 di RB: RB resta in EXSTART (o EXCHANGE) con DR e BDR; `no ip mtu` risolve. In Packet Tracer l'adiacenza può salire lo stesso, se il simulatore non controlla l'MTU nei DBD: non è un tuo errore. Il guasto lo rivedi su IOS vero, per esempio in CML; per l'esame conta riconoscerlo dagli output di 40.1 e 40.7.

</details>

<a id="ct-l40-01"></a>
**Caso tuo · CT-L40-01** · il vicino che non compare

Un collega, per «rendere OSPF più veloce», ha toccato R-CARROZZERIA. Ora R1 non ha più vicini sulla G0/0/2. Su R-CARROZZERIA leggi:

```
R-CARROZZERIA# show ip ospf interface GigabitEthernet0/0/0
GigabitEthernet0/0/0 is up, line protocol is up
  Internet Address 192.168.10.242/30, Area 0, Attached via Interface Enable
  Process ID 1, Router ID 2.2.2.2, Network Type POINT_TO_POINT, Cost: 1
  …
  Timer intervals configured, Hello 5, Dead 20, Wait 20, Retransmit 5
  …
  Neighbor Count is 0, Adjacent neighbor count is 0
```

Su R1, sull'interfaccia all'altro capo del collegamento (G0/0/2), i timer sono `Hello 10, Dead 40`. Qual è il problema, che comando aveva scritto il collega e come lo correggi? Che cosa vedi in `show ip ospf neighbor` durante il guasto?

<details>
<summary>Soluzione</summary>

I **timer non coincidono**: R-CARROZZERIA usa Hello 5 e dead 20, R1 Hello 10 e dead 40. Ognuno scarta gli Hello dell'altro e non diventano vicini: in `show ip ospf neighbor` **non compare nulla** (non un vicino bloccato: nessun vicino). Il collega aveva scritto `ip ospf hello-interval 5` sulla G0/0/0: il dead è passato da solo a 20.

Correzione su R-CARROZZERIA: `interface GigabitEthernet0/0/0`, `no ip ospf hello-interval` (torna a 10, e il dead a 40). In alternativa, se i timer più corti sono una scelta voluta, si mettono **gli stessi** su R1. *Attached via Interface Enable* ti ricorda che su R-CARROZZERIA OSPF è acceso con `ip ospf 1 area 0` (L39).

</details>

---

<a id="l40_10"></a>
## 40.10 Spiegalo con parole tue

<a id="e-l40-01"></a>
**Spiegalo con parole tue · E-L40-01** · *risposta aperta*

Davide è ancora convinto che «tutti i vicini devono essere FULL». Spiegagli in 5–7 righe perché su uno switch con molti router si elegge un DR e perché il suo 2-WAY con RB è normale. Aggiungi una frase su che cosa, invece, avrebbe dovuto allarmarlo.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che con tanti router «tutti con tutti» le sincronizzazioni crescono molto, e che il **DR** (con il **BDR** di riserva) fa da centro;
- spiega che ogni router sincronizza il database **solo** con DR e BDR, quindi due **DROTHER** restano **vicini** in 2-WAY senza diventare adiacenti;
- indica come segnale d'allarme un vicino **bloccato** in EXSTART/EXCHANGE (o un vicino che non compare proprio).

**Esempio:** «Su uno switch con tanti router, se ognuno si mettesse d'accordo con tutti gli altri, le sincronizzazioni sarebbero tantissime. Così se ne elegge uno che fa da centro, il DR, con un vice, il BDR. Ogni router porta le novità a loro due e le riceve da loro. Tu e RB non siete né DR né BDR: vi sentite e sapete di esserci, che è lo stato 2-WAY, ma non vi serve sincronizzarvi fra voi. Ti dovresti preoccupare se un vicino resta fermo in EXSTART, come succedeva a RB con il DR, o se non compare affatto.»

</details>

---

<a id="l40_r2"></a>
## Riepilogo

- Tipi di rete: **broadcast** (predefinito su Ethernet; DR e BDR) e **punto-punto** (predefinito su seriali; niente elezione; su Ethernet `ip ospf network point-to-point` su **entrambi** i lati). Hello/dead **10/40** in tutti e due; NBMA 30/120 (solo cenno).
- **DR** e **BDR** riducono le adiacenze su un segmento condiviso: ogni router è FULL con loro; i **DROTHER** fra loro restano in **2-WAY** (normale). Aggiornamenti dei DROTHER a **`224.0.0.6`**, del DR a **`224.0.0.5`**. Il DR scrive l'LSA di tipo 2.
- **Elezione:** priorità più alta (0–255, predefinita **1**; **0** = mai DR/BDR), poi **router ID** più alto. **Non preemptive**: un router migliore che arriva dopo aspetta. All'accensione, **wait** di 40 s.
- **Stati:** Down, Init, 2-Way, ExStart, Exchange, Loading, Full. Pacchetti: Hello, DBD, LSR, LSU, LSAck.
- **Requisiti:** stessa area, stessa subnet (e maschera su broadcast), stessi timer, stessa autenticazione, interfacce non passive, router ID **diversi**, MTU uguale. Process ID, priorità e costo possono differire.
- **Diagnosi:** nessun vicino → area, subnet, timer, autenticazione, interfaccia passiva; vicino fermo in **EXSTART/EXCHANGE** → **MTU**; `2WAY/DROTHER` → normale, se sul segmento c'è un DR; se nessuno diventa DR perché tutti i router hanno priorità 0, è un errore di configurazione. Comando principe: `show ip ospf interface`.

---

<a id="l40_v"></a>
## 40.11 Verifica della lezione

Dodici domande; le ultime quattro ripassano L39, L22 e L12. Annota la sicurezza, poi controlla nel paragrafo 40.12.

<a id="v-l40-01"></a>
### V-L40-01 · scelta singola

Che cosa vuol dire `ip ospf priority 0` su un'interfaccia broadcast?

- **A.** Il router diventerà sicuramente DR.
- **B.** Il costo dell'interfaccia diventa 0.
- **C.** L'interfaccia non manda più Hello.
- **D.** Il router non può diventare né DR né BDR.

<a id="v-l40-02"></a>
### V-L40-02 · calcolo

Cinque router su uno switch, accesi insieme. Chi è DR e chi BDR?

| Router | Priorità | Router ID |
| --- | --- | --- |
| X1 | 10 | `192.0.2.1` |
| X2 | 10 | `198.51.100.7` |
| X3 | 255 | `1.1.1.1` |
| X4 | 0 | `203.0.113.9` |
| X5 | 10 | `198.51.100.10` |

<a id="v-l40-03"></a>
### V-L40-03 · abbinamento

Abbina ogni stato alla sua descrizione.

| Stato | | Descrizione |
| --- | --- | --- |
| 1. Init | | a. I database sono identici. |
| 2. 2-Way | | b. Si chiedono e si ricevono gli LSA mancanti. |
| 3. ExStart | | c. Ho ricevuto un Hello, ma il vicino non mi ha ancora sentito. |
| 4. Loading | | d. Si decide chi guida lo scambio dei database. |
| 5. Full | | e. Ci sentiamo a vicenda; qui si elegge il DR. |

<a id="v-l40-04"></a>
### V-L40-04 · scelta singola

R1 ha G0/0/0 in area 0, R3 ha la G0/0/0 dello stesso collegamento in area 1 (per errore). Che cosa vedi su R1?

- **A.** Il vicino 3.3.3.3 fermo in EXSTART.
- **B.** Il vicino 3.3.3.3 in 2WAY/DROTHER.
- **C.** Nessun vicino sulla G0/0/0.
- **D.** Il vicino in FULL, ma con costo più alto.

<a id="v-l40-05"></a>
### V-L40-05 · lettura di un output

```
R2# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.9.9.1          1   FULL/DR         00:00:33    10.9.0.1        GigabitEthernet0/0/0
10.9.9.3          1   EXSTART/BDR     00:00:37    10.9.0.3        GigabitEthernet0/0/0
10.9.9.4          1   2WAY/DROTHER    00:00:31    10.9.0.4        GigabitEthernet0/0/0
```

Quale riga indica un problema, e qual è la causa più probabile?

<a id="v-l40-06"></a>
### V-L40-06 · vero o falso, con motivazione

«Se su un segmento con DR attivo si aggiunge un router con priorità 255, alla prima occasione l'elezione si ripete e il nuovo router diventa DR.»

<a id="v-l40-07"></a>
### V-L40-07 · scelta singola

Dopo `ip ospf network point-to-point` su entrambi i capi di un collegamento Ethernet, che cosa leggi in `show ip ospf neighbor`?

- **A.** `FULL/  -`
- **B.** `FULL/DR`
- **C.** `2WAY/DROTHER`
- **D.** `FULL/BDR`

<a id="v-l40-08"></a>
### V-L40-08 · calcolo

Sei router OSPF sono collegati allo stesso switch, tipo di rete broadcast. Quante adiacenze FULL ci sono? Quante coppie di vicini restano in 2-WAY? Quante adiacenze ci sarebbero se ognuno fosse adiacente con tutti?

<a id="v-l40-09"></a>
### V-L40-09 · ripasso L39 · scenario

Su R3-LAB, con OSPF già attivo, cambi `router-id 3.3.3.3` in `router-id 33.33.33.33`. `show ip protocols` mostra ancora `Router ID 3.3.3.3`. Perché, e che cosa fai?

<a id="v-l40-10"></a>
### V-L40-10 · ripasso L39 · scelta singola

Al Valle Alta qualcuno scrive su RA `passive-interface GigabitEthernet0/0/0` (l'unica interfaccia verso lo switch). Che cosa succede?

- **A.** RA resta DROTHER ma mantiene le adiacenze.
- **B.** RA perde tutti i vicini sul segmento.
- **C.** RA diventa il DR di tutti i router del segmento.
- **D.** Non cambia nulla: passive riguarda solo le LAN con i PC.

<a id="v-l40-11"></a>
### V-L40-11 · ripasso L22 · scelta singola

Su quale protocollo di trasporto viaggiano i pacchetti OSPF, e come ottengono l'affidabilità?

- **A.** TCP, con l'handshake e le conferme di TCP.
- **B.** UDP, senza nessuna affidabilità.
- **C.** Nessuno: direttamente in IP (protocollo 89), con le proprie ricevute (LSAck).
- **D.** UDP sulla porta 89, con ritrasmissioni di UDP.

<a id="v-l40-12"></a>
### V-L40-12 · ripasso L12 · scelta singola

Sul segmento del Valle Alta (quattro router su uno switch, una sola VLAN), RA manda un Hello a `224.0.0.5`. Quanti router lo ricevono?

- **A.** Nessuno: lo switch scarta i multicast.
- **B.** Solo il DR.
- **C.** Solo DR e BDR.
- **D.** Tutti e tre gli altri router.

---

<a id="l40_s"></a>
## 40.12 Soluzioni ragionate

<a id="s-v-l40-01"></a>
### Soluzione V-L40-01

**Risposta corretta: D.**

- **A.** È il contrario: 0 esclude dall'elezione.
- **B.** La priorità non c'entra con il costo, che comunque non può essere 0.
- **C.** Gli Hello continuano: il router resta vicino e adiacente con DR e BDR. Niente Hello è l'effetto di `passive-interface`.
- **D.** Corretta: il router sarà DROTHER su quel segmento.

Rileggi [40.4](#l40_4).

<a id="s-v-l40-02"></a>
### Soluzione V-L40-02

X4 ha priorità 0: escluso. **X3** ha la priorità più alta (255): **DR**, anche con il router ID più basso. Fra X1, X2 e X5 (priorità 10) vince il router ID più alto: `198.51.100.10` batte `198.51.100.7` (10 > 7 nell'ultimo ottetto) e `192.0.2.1`. **BDR = X5**. Rileggi [ES-L40-01](#es-l40-01).

<a id="s-v-l40-03"></a>
### Soluzione V-L40-03

**1–c, 2–e, 3–d, 4–b, 5–a.** Rileggi [40.5](#l40_5).

<a id="s-v-l40-04"></a>
### Soluzione V-L40-04

**Risposta corretta: C.**

- **A.** EXSTART richiede di essere già vicini; con aree diverse non lo si diventa.
- **B.** Anche 2-WAY richiede di essere vicini.
- **C.** Corretta: l'area è scritta nell'Hello e deve coincidere; gli Hello vengono scartati.
- **D.** L'area non c'entra con il costo, e l'adiacenza non sale.

Rileggi [40.6](#l40_6).

<a id="s-v-l40-05"></a>
### Soluzione V-L40-05

La riga problematica è **10.9.9.3, `EXSTART/BDR`**: R2 dovrebbe essere FULL con il BDR. Causa più probabile: **MTU diversi** fra l'interfaccia di R2 e quella del BDR. La riga `2WAY/DROTHER` è normale (due DROTHER), la riga `FULL/DR` è corretta. Rileggi [40.7](#l40_7).

<a id="s-v-l40-06"></a>
### Soluzione V-L40-06

**Falso.** L'elezione **non è preemptive**: il nuovo router diventa DROTHER e aspetta. Diventerà BDR solo quando uno dei due cade (se cade il DR, il BDR prende il suo posto e si elegge un nuovo BDR), e DR solo quando, con lui come BDR, cadrà il DR in carica. Rileggi [40.4](#l40_4).

<a id="s-v-l40-07"></a>
### Soluzione V-L40-07

**Risposta corretta: A.**

- **A.** Corretta: il trattino indica che non ci sono ruoli.
- **B.** Sul punto-punto non c'è DR.
- **C.** `2WAY/DROTHER` compare solo dove si elegge un DR, per esempio su un segmento broadcast, fra due router che non sono né DR né BDR. Sul punto-punto non c'è elezione: i due router arrivano a FULL.
- **D.** Nemmeno il BDR esiste sul punto-punto.

Rileggi [40.8](#l40_8).

<a id="s-v-l40-08"></a>
### Soluzione V-L40-08

Con DR e BDR: 2 × (6 − 2) + 1 = **9** adiacenze FULL. I DROTHER sono 4: le loro coppie, in 2-WAY, sono 4 × 3 ÷ 2 = **6**. Tutti con tutti: 6 × 5 ÷ 2 = **15** (9 + 6, infatti). Rileggi [40.3](#l40_3).

<a id="s-v-l40-09"></a>
### Soluzione V-L40-09

Il router ID si sceglie **all'avvio del processo**: il nuovo valore entra in vigore solo al riavvio di OSPF. IOS lo segnala con il messaggio `Reload or use "clear ip ospf process"…`. Si esegue `clear ip ospf process` (conferma `yes`), sapendo che le adiacenze di R3 cadranno per qualche secondo. Rileggi [39.6 in L39](L39_ospf.md#l39_6).

<a id="s-v-l40-10"></a>
### Soluzione V-L40-10

**Risposta corretta: B.**

- **A.** Senza Hello, RA non resta vicino di nessuno.
- **B.** Corretta: un'interfaccia passiva non manda né accetta Hello, quindi tutte le adiacenze di RA su quel segmento cadono; gli altri router se ne accorgono al più tardi allo scadere del dead interval.
- **C.** Rimasto solo, RA può dichiararsi DR nel proprio `show ip ospf interface`, ma gli altri non lo sentono: eleggono DR e BDR fra loro.
- **D.** `passive-interface` agisce su qualunque interfaccia: si usa sulle LAN proprio perché lì non servono vicini.

Rileggi [39.7 in L39](L39_ospf.md#l39_7).

<a id="s-v-l40-11"></a>
### Soluzione V-L40-11

**Risposta corretta: C.**

- **A.** OSPF non usa TCP.
- **B.** Non usa UDP, e l'affidabilità c'è: se la costruisce.
- **C.** Corretta: protocollo IP 89; gli LSU vengono confermati con gli LSAck e ritrasmessi se la conferma non arriva.
- **D.** 89 è il numero di protocollo nell'intestazione IP, non una porta.

Rileggi [22.3 in L22](L22_tcp_udp.md#l22_3).

<a id="s-v-l40-12"></a>
### Soluzione V-L40-12

**Risposta corretta: D.**

- **A.** Lo switch non scarta i multicast: in mancanza di regole particolari li inonda come i broadcast.
- **B.** L'Hello va a «tutti i router OSPF», non solo al DR.
- **C.** È `224.0.0.6` ad essere ascoltato solo da DR e BDR.
- **D.** Corretta: lo switch inonda il frame su tutte le porte della VLAN tranne quella di RA; i tre router lo ricevono.

Rileggi [12.3 in L12](L12_switch.md#l12_3).

---

<a id="l40_k"></a>
## 40.13 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L40-01 | Tipo di rete OSPF predefinito su Ethernet? | Broadcast (con DR e BDR) |
| K-L40-02 | Come si evita l'elezione fra due router collegati via Ethernet? | `ip ospf network point-to-point` su entrambi i lati |
| K-L40-03 | Regole dell'elezione DR/BDR? | Priorità più alta (predefinita 1, 0 = escluso), poi router ID più alto; non preemptive |
| K-L40-04 | A che cosa servono `224.0.0.5` e `224.0.0.6`? | Tutti i router OSPF; solo DR e BDR |
| K-L40-05 | Gli stati di un vicino, in ordine? | Down, Init, 2-Way, ExStart, Exchange, Loading, Full |
| K-L40-06 | `2WAY/DROTHER` è un problema? | No, se sul segmento c'è un DR: due DROTHER non diventano adiacenti |
| K-L40-07 | Vicino bloccato in EXSTART/EXCHANGE? | MTU diversi sulle due interfacce |
| K-L40-08 | Che cosa deve coincidere per l'adiacenza? | Area, subnet (e maschera), Hello/dead, autenticazione, MTU; router ID diversi; non passive |
| K-L40-09 | Che cosa può essere diverso fra due vicini? | Process ID, priorità, costo |

---

<a id="l40_f"></a>
## Fonti della lezione

- J. Moy, *OSPF Version 2*, RFC 2328, 1998: tipi di rete, elezione di DR e BDR, wait timer, macchina a stati del vicino, controllo dell'MTU nei Database Description (§ 10.6).
- IANA, *IPv4 Multicast Address Space Registry*: `224.0.0.5` AllSPFRouters, `224.0.0.6` AllDRouters.
- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, capitolo OSPF, e *Cisco IOS IP Routing: OSPF Command Reference*: `ip ospf network`, `ip ospf priority`, `ip ospf hello-interval` e `dead-interval`, `ip ospf mtu-ignore`, `clear ip ospf process`.
- Cisco, note tecniche *Troubleshoot OSPF Neighbors Stuck in Exstart/Exchange State* (documento 13684) e *Understand OSPF Neighbor States* (documento 13685).
- Cisco, *OSPF, MTU and LSA Packing Tech Note*, documento 116119 (messaggio `Too many retransmissions` con MTU diverse): <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/116119-technote-ospf-mtu-00.html>.
- Cisco, nota tecnica sui router ID duplicati in OSPF, documento 23862 (messaggi `%OSPF-4-DUP_RTRID`): <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/23862-duplicate-router-id-ospf.html>.
- Cisco Networking Academy, *Lab 11.6.1: Basic OSPF Configuration Lab*, 2007 (vicini punto-punto con *Pri* 0): <https://community.cisco.com/legacyfs/online/legacy/8/9/9/68998-OSPF%20Lab11-1.pdf>; guida in linea di Packet Tracer, domande frequenti (*Pri* 0 o 1 secondo la versione)..
- Cisco Networking Academy, attività *Packet Tracer* 2.3.11 *Determine the DR and BDR* (priorità, `clear ip ospf process`, riavvio di Packet Tracer se i ruoli non si aggiornano), copia dell'Università di Radford: <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/2.3.11%20Packet%20Tracer%20-%20Determine%20the%20DR%20and%20BDR.docx>.
- W. Odom, *Config Lab: OSPF Network Type*, <https://www.certskills.com/clab312/>, e *Big OSPF Lab 1*, <https://www.certskills.com/clab355/>: `ip ospf network point-to-point` in Packet Tracer 8.0, con `reload`; stato `POINT`; colonna dei vicini a `0/0`.
- Cisco, programma ufficiale dell'esame 200-301 v2.0, punti 3.3.a–d.

L'Istituto tecnico «Valle Alta», la professoressa Bassi, Davide ed Elena sono inventati, come i router dell'esempio svolto e delle domande. Gli output sono ricostruiti e abbreviati; il formato esatto dei messaggi di log e lo stato mostrato dal lato con MTU più grande (EXSTART o EXCHANGE) possono variare con la versione di IOS. Resta da verificare se Packet Tracer controlla l'MTU nei DBD.

---

[← Lezione 39 · OSPF: come i router si parlano](L39_ospf.md) · [Indice](../README.md#indice) · [Lezione 41 · OSPFv3 per IPv6 →](L41_ospfv3.md)
