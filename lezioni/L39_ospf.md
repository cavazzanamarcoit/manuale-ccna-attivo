<a id="l39"></a>
# Lezione 39 · OSPF: come i router si parlano

*Parte V · Trovare la strada*

| | |
| --- | --- |
| **Durata** | Circa tre ore e mezza. È una delle lezioni più impegnative del manuale: falla in **quattro sedute**, come indicato qui sotto. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio del paragrafo 39.9 (file `L39_ospf_tre_router.pkt`). |
| **Prima di questa lezione** | [L37 Route statiche IPv4](L37_statiche_ipv4.md#l37) (route di rete e di default, prossimo salto) e, dietro di lei, [L34 Come decide un router](L34_router_decide.md#l34) (distanza amministrativa e metrica). |
| **Esame CCNA v2.0** | 3.3.a (vicini e adiacenze) e 3.3.d (router ID). Servono anche per tutto il resto del punto 3.3: costo, configurazione e verifica di OSPFv2 in area singola. |

**Alla fine di questa lezione saprai:**

1. spiegare che cosa fa un protocollo di routing **dinamico** e perché OSPF è detto **link-state**;
2. descrivere come due router diventano **vicini** con i messaggi **Hello** e che cosa contengono il **database** (LSDB) e gli **LSA**;
3. calcolare il **costo** di un'interfaccia e il percorso scelto dall'algoritmo **SPF**, anche cambiando il **riferimento** con `auto-cost reference-bandwidth`;
4. prevedere il **router ID** di un router, nell'ordine in cui IOS lo sceglie;
5. configurare OSPFv2 in area 0 con `network` e **wildcard** oppure con `ip ospf 1 area 0`, usare `passive-interface` e `default-information originate`;
6. verificare il risultato con `show ip ospf neighbor`, `show ip route ospf`, `show ip protocols` e `show ip ospf interface brief`.

> **Come dividerla.** **Prima seduta**, 39.1–39.4: come i router si conoscono e si scambiano la mappa. **Seconda seduta**, 39.5–39.6: come calcolano la strada, e il loro nome. **Terza seduta**, 39.7–39.8 e i passi 1–6 del laboratorio (39.9): accendi OSPF e lo controlli. **Quarta seduta**, dal passo 7 del laboratorio alla fine: guasti, costi, la rete vera dell'officina e la verifica. Alla fine delle prime tre c'è una **Pausa**; la verifica può aspettare il giorno dopo. Gli aiuti calano strada facendo: prima un esempio svolto, poi un caso guidato, un laboratorio a passi, una variante senza istruzioni e un caso tutto tuo.

---

<a id="l39_1"></a>
## 39.1 Il problema di oggi: tre sedi, troppe route statiche

La carrozzeria funziona da qualche settimana. In L37 hai scritto a mano le route statiche che servono: su `R1-OFFICINA` quella verso la LAN della carrozzeria, su `R-CARROZZERIA` la route di default verso l'officina. Due router, poche righe, nessun problema.

Poi una sera Marta, con un foglio pieno di conti, ti fa una domanda:

> «Sto pensando a una terza sede, un punto vendita di gomme dall'altra parte della città. Niente di deciso, eh. Ma se la apriamo, dobbiamo scrivere di nuovo tutte quelle route a mano? E se un giorno si rompe un collegamento, la rete se ne accorge da sola o chiamo voi?»

Il tecnico sorride: «Con tre sedi conviene collegarle a triangolo, così se cade un collegamento si passa dall'altro. Ma con le statiche, a triangolo, le route diventano tante e nessuna cambia da sola. È il momento di far parlare i router fra loro.» Poi si gira verso di te: «Prima lo proviamo sul simulatore: tre router, `R1-OFFICINA`, `R-CARROZZERIA` e un router di prova, `R3-LAB`, che fa la parte della sede che non c'è. La tastiera è tua.»

La terza sede, per ora, resta un'idea: la progetterai davvero nella Parte X (L66). Oggi la usi come banco di prova per **OSPF** (*Open Shortest Path First*), il protocollo con cui i router si scambiano le informazioni sulle reti e calcolano da soli la strada migliore.

Ecco il triangolo di prova. Copialo sul quaderno: ti servirà per tutta la lezione (lo schema completo, con le porte, è la Figura 39.3).

```
  LAN dell'ufficio                                LAN della carrozzeria
  192.168.10.160/27                               192.168.10.128/27
         |                                               |
    R1-OFFICINA ------- 192.168.10.240/30 ------- R-CARROZZERIA
           \                                          /
         10.0.13.0/30                         10.0.23.0/30
               \                                  /
                +------------ R3-LAB ------------+
                                |
                    LAN di prova 172.16.3.0/24
```

<a id="l39_p"></a>
### Prova a indovinare

<a id="p-l39-01"></a>
**Prova a indovinare · P-L39-01** · *previsione*

Nel triangolo di prova `R1-OFFICINA` raggiunge la LAN di `R3-LAB` con una route statica che passa dal collegamento diretto R1–R3. Il collegamento R1–R3 si guasta. Non ci sono altre route statiche di riserva. Che cosa succede al traffico da R1 verso la LAN di R3?

- **A.** Si perde finché qualcuno non cambia le route a mano.
- **B.** Passa da solo attraverso la carrozzeria, perché il collegamento c'è.
- **C.** R1 lo manda in broadcast a tutti i router vicini.
- **D.** R1 aspetta che il collegamento torni e poi lo spedisce.

<a id="p-l39-02"></a>
**Prova a indovinare · P-L39-02** · *previsione*

Fra due strade possibili, secondo te OSPF sceglie quella…

- **A.** che attraversa meno router.
- **B.** che contiene il singolo collegamento più veloce.
- **C.** che ha imparato per prima.
- **D.** con la somma dei costi dei collegamenti più bassa.

Le risposte arriveranno nei paragrafi 39.2 e 39.5.

<a id="l39_r"></a>
### Cosa ti serve già sapere

<a id="r-l39-01"></a>
**Controllo lampo · R-L39-01**

Un router conosce la stessa rete da due fonti diverse: una route statica e una route imparata da un protocollo di routing. Con quale criterio sceglie, e chi vince di solito?

<details>
<summary>Riscontro</summary>

Sceglie con la **distanza amministrativa** (*administrative distance*, AD): la fiducia nella fonte, più bassa è meglio. Una statica ha AD **1** e vince su qualunque protocollo di routing dinamico (OSPF ha **110**). Rileggi [34.5 in L34](L34_router_decide.md#l34_5).

</details>

<a id="r-l39-02"></a>
**Controllo lampo · R-L39-02**

Che maschera decimale corrisponde a `/30`, e quanti host ha una rete `/30`?

<details>
<summary>Riscontro</summary>

`255.255.255.252`; **2** host (4 indirizzi meno rete e broadcast). È la misura classica dei collegamenti fra due router. Rileggi [15.2.1 in L15](L15_subnetting_1.md#l15_2_1).

</details>

<a id="r-l39-03"></a>
**Controllo lampo · R-L39-03**

Che cosa dice al router il comando `ip route 172.16.3.0 255.255.255.0 10.0.13.2`?

<details>
<summary>Riscontro</summary>

«Per raggiungere la rete `172.16.3.0/24` manda i pacchetti al **prossimo salto** `10.0.13.2`.» È una route statica di rete. Rileggi [37.5 in L37](L37_statiche_ipv4.md#l37_5).

</details>

---

<a id="l39_2"></a>
## 39.2 Statiche o dinamiche?

Una route statica è un cartello stradale piantato da te: funziona finché la strada c'è, ma non sa che ne esiste un'altra.

Ecco la risposta a **P-L39-01**: è la **A**. Quando il collegamento R1–R3 cade, l'interfaccia di R1 va giù e la route statica che usava quel prossimo salto sparisce dalla tabella. R1 non ha più nessuna route per la LAN di R3 e scarta i pacchetti (o li manda verso la route di default, se c'è, che non porta comunque a R3). Non passano da soli dalla carrozzeria (**B**): nessuno ha detto a R1 che quella strada esiste. Una statica di riserva, la *floating* di L37, potrebbe farlo, ma va scritta a mano per ogni rete. Un router non manda pacchetti in broadcast ai vicini «per vedere se qualcuno li vuole» (**C**), e non tiene i pacchetti in attesa (**D**): o ha una route, o li scarta.

Un **protocollo di routing dinamico** risolve proprio questo. I router imparano le reti gli uni dagli altri, si accorgono dei guasti e ricalcolano le strade da soli. Il prezzo è un po' di traffico, di memoria e di calcolo, e qualcosa in più da capire.

<a id="t-l39-01"></a>
**Tabella 39.1 · T-L39-01** · route statiche e routing dinamico a confronto

| | Route statiche | Routing dinamico (OSPF) |
| --- | --- | --- |
| Chi scrive le route | tu, una per una, su ogni router | i router, scambiandosi informazioni |
| Nuova rete da aggiungere | una riga su **ogni** router che deve raggiungerla | la annunci su un solo router, gli altri la imparano |
| Guasto di un collegamento | nessuna alternativa, se non l'hai prevista tu | i router se ne accorgono e ricalcolano la strada |
| Traffico di servizio | nessuno | piccoli messaggi periodici fra router |
| Dove conviene | reti piccole, uscita di default, sedi con un solo collegamento | più router e più strade possibili |

### Due famiglie di protocolli

I protocolli di routing usati **dentro** un'organizzazione si chiamano **IGP** (*Interior Gateway Protocol*). Si dividono in due famiglie, che si capiscono bene con un'analogia.

- **Vettore di distanza** (*distance vector*). Ogni router dice ai vicini soltanto «io raggiungo questa rete a questa distanza». È come viaggiare seguendo i cartelli: sai la direzione e quanti chilometri mancano, ma non vedi la cartina. Esempio storico: **RIP** (L34).
- **Stato dei collegamenti** (*link-state*). Ogni router descrive **i propri collegamenti** a tutti gli altri, e ognuno si costruisce la **cartina completa** della rete. Poi calcola da solo la strada migliore. È come avere in tasca la stessa mappa di tutti gli altri.

**OSPF è un protocollo link-state.** È uno standard aperto (lo implementano Cisco e tutti gli altri costruttori), descritto per IPv4 nella RFC 2328 (OSPF versione 2). Lo vedrai in tre lezioni: oggi il funzionamento e la configurazione di base, in L40 i tipi di rete e le adiacenze, in L41 la versione per IPv6.

<a id="q-l39-01"></a>
**Ferma e prova · Q-L39-01** · *scelta singola*

Che cosa distingue un protocollo **link-state** come OSPF da uno a vettore di distanza?

- **A.** Usa solo route statiche, scritte una volta per tutte.
- **B.** Ogni router conosce solo la direzione e la distanza annunciate dai vicini.
- **C.** Ogni router costruisce la mappa completa e calcola da sé la strada.
- **D.** Funziona solo fra router dello stesso costruttore.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Un protocollo di routing serve proprio a non scrivere le route a mano.
- **B.** È la descrizione del vettore di distanza, il viaggiatore che segue i cartelli.
- **C.** Giusto: ognuno descrive i propri collegamenti, tutti hanno la stessa mappa e ognuno calcola.
- **D.** OSPF è uno standard aperto: un router Cisco e uno di un altro costruttore si parlano.

</details>

---

<a id="l39_3"></a>
## 39.3 Hello: farsi conoscere dai vicini

Prima di scambiarsi le mappe, due router devono **conoscersi**. OSPF lo fa con un messaggio piccolissimo, l'**Hello**.

- Ogni router con OSPF attivo su un'interfaccia manda un Hello da quell'interfaccia **ogni 10 secondi** (sulle interfacce Ethernet; è il valore predefinito, l'*hello interval*).
- L'Hello va all'indirizzo **multicast `224.0.0.5`**, «tutti i router OSPF» (*AllSPFRouters*). Ricordi in L11 i messaggi «che i router si scambiano fra loro» come esempio di multicast, e in L14 il blocco `224.0.0.0/4`? Eccoli.
- I messaggi OSPF viaggiano **direttamente dentro IP**, senza TCP né UDP: nell'intestazione IPv4 il campo Protocollo vale **89**. Gli Hello hanno TTL 1: non attraversano mai un router.

Che cosa c'è scritto in un Hello? In sostanza: «Sono il router **1.1.1.1** (il mio *router ID*, 39.6), sono in **area 0**, la mia rete ha **questa maschera**, mando Hello ogni **10** secondi e ti considero morto dopo **40**. E questi sono i vicini che ho già sentito su questo collegamento.»

Quell'ultimo elenco è il trucco che rende sicura la conoscenza reciproca. Quando R3 riceve un Hello di R1 che contiene **il proprio** router ID, sa che R1 lo sente: la comunicazione funziona in **tutte e due** le direzioni. A quel punto i due sono **vicini** (*neighbor*).

Il **dead interval** (predefinito **40 secondi**, quattro volte l'Hello) è il tempo di pazienza: se da un vicino non arriva più nessun Hello per 40 secondi, il vicino è considerato morto e le strade che passavano da lui vengono ricalcolate. Se invece l'interfaccia va giù fisicamente (il cavo staccato), il router non aspetta: se ne accorge subito.

Ogni router tiene l'elenco dei suoi vicini nella **tabella dei vicini** (*neighbor table*), che leggerai con `show ip ospf neighbor` (39.8).

### Vicini e adiacenze

Essere vicini non basta. Due vicini, dopo essersi riconosciuti, **sincronizzano** i loro database: si scambiano le descrizioni di ciò che sanno e si chiedono a vicenda i pezzi mancanti. Quando hanno lo stesso identico database, sono **adiacenti** (*adjacent*) e lo stato finale si chiama **FULL**. Nella maggior parte dei collegamenti fra due router, vicino e adiacente finiscono per coincidere. In L40 vedrai i casi in cui due vicini restano volutamente un passo prima, e tutti gli stati intermedi.

Due router diventano vicini solo se alcuni parametri dell'Hello **coincidono**: la stessa area, la stessa subnet e la stessa maschera, gli stessi timer Hello e dead, la stessa autenticazione. Se uno di questi non torna, i due non diventano vicini. La lista completa, con le diagnosi, è in [40.6 in L40](L40_ospf_reti.md#l40_6).

<a id="f-l39-01"></a>
**Figura 39.1**

![R1 e R3 si mandano messaggi Hello in multicast ogni 10 secondi. Quando ciascuno trova il proprio identificativo nell'Hello dell'altro, diventano vicini; poi sincronizzano i database e raggiungono lo stato FULL. Se un vicino tace per 40 secondi, viene considerato morto.](../figure/L39/F-L39-01.svg)

Due router si scambiano Hello; quando ciascuno legge il proprio router ID nell'Hello dell'altro, sono vicini. Poi sincronizzano il database e diventano adiacenti (FULL).

<a id="q-l39-02"></a>
**Ferma e prova · Q-L39-02** · *scelta multipla (più risposte giuste)*

Quali affermazioni sugli Hello di OSPF, su un'interfaccia Ethernet con i valori predefiniti, sono vere? Seleziona tutte le risposte corrette.

- **A.** Partono ogni 10 secondi.
- **B.** Vanno all'indirizzo multicast `224.0.0.5`.
- **C.** Viaggiano dentro segmenti TCP, per essere affidabili.
- **D.** Contengono l'elenco dei vicini già sentiti sul collegamento.
- **E.** Attraversano i router e raggiungono tutta la rete.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D.**

- **A.** Corretta: hello interval predefinito di 10 secondi (dead interval 40).
- **B.** Corretta: «tutti i router OSPF» del collegamento.
- **C.** OSPF non usa né TCP né UDP: sta direttamente dentro IP, protocollo 89.
- **D.** Corretta: è così che ciascuno capisce di essere sentito dall'altro.
- **E.** Gli Hello restano sul collegamento (TTL 1): servono a conoscere i vicini diretti.

</details>

---

<a id="l39_4"></a>
## 39.4 La mappa comune: LSA e LSDB

Una volta vicini, i router si scambiano la cosa che conta: la descrizione dei collegamenti.

Ogni router scrive un **LSA** (*Link-State Advertisement*, annuncio dello stato dei collegamenti): una scheda che dice «io sono il router 3.3.3.3, ho questi collegamenti, verso questi vicini o queste reti, ciascuno con questo **costo**». Gli LSA viaggiano dentro messaggi di aggiornamento e vengono **inondati** (*flooding*) in tutta l'area: ogni router che riceve un LSA nuovo lo conferma e lo passa ai propri vicini.

Tutti questi LSA, quello scritto dal router stesso e quelli ricevuti, formano il **database dello stato dei collegamenti**, l'**LSDB** (*Link-State Database*). È la mappa. E qui sta la proprietà fondamentale:

> Tutti i router della stessa **area** hanno lo **stesso identico LSDB**.

Un'**area** è un gruppo di router che condividono la stessa mappa. Nel CCNA lavori con una sola area, l'**area 0**, detta anche *backbone* (dorsale). Quando la rete diventa grande, la si divide in più aree per alleggerire le mappe: lo vedrai in L69, oltre l'esame.

Ti basta conoscere, per ora, due tipi di LSA:

- **tipo 1, Router LSA**: lo scrive **ogni** router e descrive i suoi collegamenti nell'area. Nel triangolo di prova ce ne sono tre, uno per router;
- **tipo 2, Network LSA**: descrive una rete condivisa da più router, come un segmento Ethernet con uno switch e tanti router. Lo scrive un router speciale di quel segmento, il **DR** (*Designated Router*), che conoscerai in L40.

Esistono altri tipi (per esempio quelli che descrivono le reti di altre aree o le route esterne, come la route di default che vedrai in 39.7), ma servono soprattutto con più aree.

Gli LSA non vengono rimandati di continuo: un router rimanda il proprio quando qualcosa cambia (un collegamento che cade, una rete nuova) e comunque lo rinfresca ogni **30 minuti**. Fra un cambiamento e l'altro la rete è silenziosa, salvo gli Hello.

<a id="q-l39-03"></a>
**Ferma e prova · Q-L39-03** · *vero o falso, con motivazione*

«Nel triangolo di prova, ogni router ha un LSDB diverso, perché ciascuno vede la rete dal proprio punto di vista.»

<details>
<summary>Riscontro</summary>

**Falso.** Nella stessa area l'**LSDB** è **identico** su tutti i router: è la stessa mappa. Ciò che cambia da router a router è il **risultato del calcolo** fatto su quella mappa, cioè la tabella di routing: ognuno calcola le strade partendo da sé stesso (39.5).

</details>

> **Pausa · fine della prima seduta.** Fermati qui. Quando riprendi, rispondi senza guardare: ogni quanto partono gli Hello su Ethernet, e dopo quanto silenzio un vicino è considerato morto? Che differenza c'è fra un LSA e l'LSDB? Le risposte sono in [39.3](#l39_3) e [39.4](#l39_4).

---

<a id="l39_5"></a>
## 39.5 Il percorso più corto: SPF e costo

Ogni router, sulla mappa, cerca la strada migliore per ogni rete. Lo fa con l'algoritmo **SPF** (*Shortest Path First*), detto anche **algoritmo di Dijkstra** dal nome del matematico che lo ha inventato.

### Il costo

Ogni interfaccia OSPF ha un **costo** (*cost*), un numero intero. Il costo di una strada è la **somma dei costi delle interfacce da cui escono i pacchetti** lungo la strada, fino all'interfaccia del router che tocca la rete di destinazione compresa. Vince la somma più bassa.

Ecco la risposta a **P-L39-02**: è la **D**. OSPF sceglie la strada con il **costo totale** più basso, e il costo di ogni interfaccia viene, per impostazione predefinita, dalla sua **velocità**. Non conta il numero di router attraversati (**A**): quella è la logica di RIP. Non conta l'ordine di arrivo delle informazioni (**C**): SPF ricalcola tutto sulla mappa completa. E un singolo collegamento veloce non basta (**B**): un tratto lento può rovinare la somma.

### Da dove viene il costo

IOS calcola il costo di un'interfaccia così:

> **costo = banda di riferimento ÷ banda dell'interfaccia**, troncato all'intero, con un **minimo di 1**.

- La **banda di riferimento** (*reference bandwidth*) vale per impostazione predefinita **100 Mbit/s**.
- La **banda dell'interfaccia** è il valore che IOS associa all'interfaccia (lo vedi in `show interfaces`, alla voce `BW`, in kbit/s): di solito la sua velocità.

Con il riferimento predefinito, un'interfaccia a 10 Mbit/s costa 100 ÷ 10 = **10** e una FastEthernet 100 ÷ 100 = **1**. Una GigabitEthernet darebbe 100 ÷ 1000 = 0,1; ma sotto 1 non si scende, quindi costa anche lei **1**, come una 10 Gigabit.

Ecco il problema: **da 100 Mbit/s in su costano tutte 1**, e per OSPF sono uguali. Il valore predefinito viene da un'epoca in cui 100 Mbit/s erano tantissimi.

La soluzione è alzare il riferimento, con un comando nella configurazione di OSPF:

```
R1-OFFICINA(config)# router ospf 1
R1-OFFICINA(config-router)# auto-cost reference-bandwidth 10000
% OSPF: Reference bandwidth is changed.
        Please ensure reference bandwidth is consistent across all routers.
```

Il valore si scrive in **Mbit/s**: `10000` vuol dire 10 Gbit/s. Il messaggio di IOS è un avvertimento importante: il riferimento va cambiato **su tutti i router**, con lo stesso valore.

<a id="t-l39-02"></a>
**Tabella 39.2 · T-L39-02** · costo OSPF per velocità, con due riferimenti

| Interfaccia | Banda | Riferimento 100 Mbit/s (predefinito) | Riferimento 10 000 Mbit/s (`auto-cost reference-bandwidth 10000`) |
| --- | --- | --- | --- |
| Ethernet | 10 Mbit/s | 10 | 1000 |
| FastEthernet | 100 Mbit/s | **1** | 100 |
| GigabitEthernet | 1 Gbit/s | **1** (minimo) | 10 |
| 10 Gigabit | 10 Gbit/s | **1** (minimo) | 1 |
| 40 Gigabit | 40 Gbit/s | 1 (minimo) | 1 (minimo) |

Ci sono altri due modi per influire sul costo, su una sola interfaccia:

- `ip ospf cost 50` nell'interfaccia: imposta il costo **a mano**, ignorando il calcolo;
- `bandwidth 100000` nell'interfaccia: cambia la banda **dichiarata** (in kbit/s), e quindi il costo calcolato. Attenzione: non cambia la velocità vera della porta, solo il numero che IOS usa per i calcoli. Se una porta ha anche `ip ospf cost`, vince quello.

> **Errore tipico · Cambiare il riferimento su un router solo.** Se R1 e R3 usano 10 000 e R-CARROZZERIA lascia 100, le interfacce gigabit di R1 e R3 costano 10, quelle di R-CARROZZERIA 1. La mappa è una sola, ma i costi scritti negli LSA sono misurati con metri diversi: i router possono scegliere strade diverse da quelle che hai progettato.

### SPF passo passo

L'algoritmo, a parole, è quello che faresti tu con una cartina e una matita:

1. Parti da te stesso, a costo 0. Segna «confermato».
2. Guarda i vicini del nodo appena confermato e annota, per ognuno, il costo per raggiungerlo passando di lì. Se trovi una strada più economica di quella annotata prima, la sostituisci.
3. Fra tutti i nodi annotati e non ancora confermati, scegli **quello con il costo più basso** e confermalo.
4. Ripeti dal passo 2 finché non hai confermato tutto.

Il risultato è un **albero dei percorsi più corti** con la radice in te: per ogni rete sai il costo totale e il **primo salto**, cioè il vicino a cui consegnare.

<a id="f-l39-02"></a>
**Figura 39.2**

![Animazione dell'algoritmo SPF sul triangolo: partendo da R1, i router e le reti vengono confermati uno alla volta in ordine di costo totale. Con tutti i costi a 1 la LAN di R3 si raggiunge direttamente a costo 2; con il collegamento R1–R3 a costo 100, la strada migliore passa dalla carrozzeria a costo 30.](../figure/L39/F-L39-02.svg)

L'algoritmo SPF eseguito da R1 sul triangolo di prova: i nodi vengono confermati in ordine di costo crescente, e alla fine resta l'albero dei percorsi più corti.

<a id="es-l39-01"></a>
**Esempio svolto · ES-L39-01** · SPF sul triangolo, con due riferimenti

Riprendi il triangolo di 39.1: collegamenti e LAN sono tutti GigabitEthernet. Calcoliamo, **da R1**, il costo verso la LAN di R3 (`172.16.3.0/24`) e verso il collegamento R-CARROZZERIA–R3 (`10.0.23.0/30`).

**Caso 1: riferimento predefinito.** Tutte le interfacce costano 1.

| Destinazione | Strada | Somma dei costi in uscita | Totale |
| --- | --- | --- | --- |
| `172.16.3.0/24` | R1 → R3 → LAN | 1 (R1 G0/0/0) + 1 (R3 G0/0/2) | **2** |
| `172.16.3.0/24` | R1 → R-CARROZZERIA → R3 → LAN | 1 + 1 + 1 | 3 |
| `10.0.23.0/30` | R1 → R-CARROZZERIA | 1 (R1 G0/0/2) + 1 (R-CARROZZERIA G0/0/2) | **2** |
| `10.0.23.0/30` | R1 → R3 | 1 (R1 G0/0/0) + 1 (R3 G0/0/1) | **2** |

Verso la LAN di R3 vince la strada diretta, costo 2. Verso `10.0.23.0/30` le due strade costano **uguale**: R1 le mette **entrambe** in tabella e divide il traffico fra le due. È l'**ECMP** (*Equal-Cost Multi-Path*) di L34; per OSPF, IOS tiene fino a 4 strade uguali per impostazione predefinita.

**Caso 2: la «terza sede» con una linea lenta.** Immagina che il collegamento R1–R3 sia una linea a 100 Mbit/s: lo dichiari con `bandwidth 100000` sulle due interfacce. Con il riferimento predefinito il suo costo resta **1** (100 ÷ 100): il traffico per la LAN di R3 continua a passare dalla linea lenta.

Ora metti `auto-cost reference-bandwidth 10000` su tutti e tre i router: le gigabit costano 10, la linea a 100 Mbit/s costa 100.

| Destinazione | Strada | Totale |
| --- | --- | --- |
| `172.16.3.0/24` | R1 → R3 → LAN | 100 + 10 = 110 |
| `172.16.3.0/24` | R1 → R-CARROZZERIA → R3 → LAN | 10 + 10 + 10 = **30** |
| `10.0.23.0/30` | R1 → R-CARROZZERIA | 10 + 10 = **20** |
| `10.0.23.0/30` | R1 → R3 | 100 + 10 = 110 |

Ora vince la strada **più lunga ma più veloce**, attraverso la carrozzeria, a costo 30. E l'ECMP verso `10.0.23.0/30` sparisce: la strada via R3 costa troppo.

**Come ci arriva R1.** Tu hai confrontato le strade a occhio; il router segue i quattro passi di SPF. Nel caso 2:

| Giro | Nodo confermato | Costo totale | Che cosa annota guardando i suoi vicini |
| --- | --- | --- | --- |
| 1 | R1 (la partenza) | 0 | R-CARROZZERIA a 10; R3-LAB a 100 |
| 2 | R-CARROZZERIA, il più basso | 10 | `10.0.23.0/30` a 10 + 10 = 20; R3-LAB a 10 + 10 = **20**: meglio di 100, sostituisce |
| 3 | R3-LAB | 20 | `172.16.3.0/24` a 20 + 10 = **30** |

Il primo salto verso R3-LAB è quello annotato al giro 2, R-CARROZZERIA, e la LAN di R3 lo eredita. Nella tabella di routing finiranno il costo 30 e quel primo salto.

**Il ragionamento in breve:** costo di ogni interfaccia = riferimento ÷ banda (minimo 1); costo di una strada = somma delle interfacce di uscita, LAN finale compresa; vince la somma più bassa; a parità, ECMP.

<a id="q-l39-04"></a>
**Ferma e prova · Q-L39-04** · *scelta singola*

Con la banda di riferimento predefinita, quanto costano un'interfaccia FastEthernet e una GigabitEthernet?

- **A.** 10 e 1
- **B.** 1 e 0,1
- **C.** 1 e 1
- **D.** 100 e 10

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** 10 è il costo di un'interfaccia a 10 Mbit/s, non a 100.
- **B.** Il costo è un intero e non scende sotto 1: lo 0,1 diventa 1.
- **C.** Giusto: 100 ÷ 100 = 1 e 100 ÷ 1000 → 1. Per questo conviene alzare il riferimento.
- **D.** Sono i costi con il riferimento a 10 000 Mbit/s.

</details>

<a id="q-l39-05"></a>
**Ferma e prova · Q-L39-05** · *calcolo*

Un'azienda usa `auto-cost reference-bandwidth 100000` (100 Gbit/s) su tutti i router. Quanto costa un'interfaccia GigabitEthernet?

<details>
<summary>Riscontro</summary>

**100.** Il riferimento è 100 000 Mbit/s, la banda 1000 Mbit/s: 100 000 ÷ 1000 = 100. Una 10 Gigabit costerebbe 10, una 100 Gigabit 1.

</details>

---

<a id="l39_6"></a>
## 39.6 Il router ID

Ogni router OSPF ha un nome unico nel protocollo: il **router ID** (RID). È un numero a **32 bit** scritto come un indirizzo IPv4, per esempio `1.1.1.1`. Compare negli Hello, negli LSA, nella tabella dei vicini: è il modo con cui gli altri router lo riconoscono. Due router con lo stesso router ID nella stessa area creano guai seri (L40).

Attenzione: **sembra** un indirizzo IPv4, ma è solo un nome. Non serve che `1.1.1.1` esista su un'interfaccia, né che risponda a un ping.

IOS sceglie il router ID **all'avvio del processo OSPF**, seguendo quest'ordine:

1. il valore scritto con il comando **`router-id`** nella configurazione di OSPF, se c'è;
2. altrimenti, l'indirizzo IPv4 **più alto** fra le interfacce **loopback** attive;
3. altrimenti, l'indirizzo IPv4 **più alto** fra le altre interfacce **attive**.

Due dettagli che all'esame contano. L'interfaccia scelta al punto 2 o 3 **non deve** per forza partecipare a OSPF: basta che sia attiva e abbia un indirizzo. E un'interfaccia **loopback** è un'interfaccia virtuale del router, sempre attiva finché non la spegni tu (la crei con `interface Loopback0` e un indirizzo `/32`): per questo, senza `router-id`, vince la loopback anche se il suo indirizzo è più basso di quello di una porta fisica.

Che cosa succederebbe a `R1-OFFICINA` vero, quello dell'officina, senza il comando `router-id`? Non ha loopback; fra le interfacce attive, l'indirizzo più alto è quello della sottointerfaccia della VLAN 60, `192.168.11.65`. Un nome scomodo da leggere negli output, e che cambierebbe se un giorno spegnessi quella sottointerfaccia e riavviassi il processo. Per questo nel laboratorio e in officina lo scrivi a mano: **R1 1.1.1.1, R-CARROZZERIA 2.2.2.2, R3-LAB 3.3.3.3**.

```
R1-OFFICINA(config)# router ospf 1
R1-OFFICINA(config-router)# router-id 1.1.1.1
```

Se il processo è già attivo con un altro router ID e ha già dei vicini, IOS non lo cambia subito e te lo dice:

```
% OSPF: Reload or use "clear ip ospf process" command, for this to take effect
```

Il comando `clear ip ospf process` riavvia OSPF (IOS chiede conferma: `Reset ALL OSPF processes? [no]:`, rispondi `yes`). Fa cadere per qualche secondo tutte le adiacenze: in produzione si usa con prudenza.

Questo è il comportamento classico, quello da sapere per l'esame. Da IOS XE 17.13.1a il nuovo router ID vale **subito**, senza `clear` né riavvio, e le adiacenze attive cadono e si riformano da sole: su un router recente, quindi, anche il solo comando `router-id` va dato con prudenza.

<a id="q-l39-06"></a>
**Ferma e prova · Q-L39-06** · *scelta singola*

Un router non ha il comando `router-id`. Ha due loopback attive, `10.0.0.9` e `10.0.0.10`, e un'interfaccia GigabitEthernet attiva con `192.168.50.1`. Qual è il suo router ID?

- **A.** `10.0.0.10`
- **B.** `192.168.50.1`
- **C.** `10.0.0.9`
- **D.** Nessuno: senza `router-id` OSPF non parte.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: fra le loopback vince l'indirizzo più alto, e 10 è più di 9 nell'ultimo ottetto.
- **B.** È l'indirizzo più alto in assoluto, ma le loopback vengono prima delle interfacce fisiche.
- **C.** Hai confrontato i numeri come testo («9» dopo «1»): si confrontano come numeri.
- **D.** In OSPFv2 il comando è consigliato ma non obbligatorio, se il router ha almeno un indirizzo IPv4 attivo. (In L41 vedrai il caso in cui diventa obbligatorio.)

</details>

> **Pausa · fine della seconda seduta.** Fermati qui. Quando riprendi, rispondi senza guardare: perché FastEthernet e GigabitEthernet costano uguale con il riferimento predefinito? Nel triangolo con la linea lenta, perché R1 passa dalla carrozzeria? In che ordine IOS sceglie il router ID? Le risposte sono in [39.5](#l39_5) e [39.6](#l39_6). La prossima volta accendi Packet Tracer.

---

<a id="l39_7"></a>
## 39.7 Accendere OSPF: network, wildcard e interfacce

La configurazione di OSPF ha due parti: si crea il **processo** e si dice **su quali interfacce** OSPF deve lavorare. Le interfacce scelte faranno due cose: manderanno Hello per cercare vicini, e la loro rete verrà annunciata agli altri.

### Il processo

Lo crei con `router ospf 1`, e subito dopo gli dai il nome con `router-id`, come in 39.6. Il numero `1` è il **process ID**: un'etichetta **locale** del router, da 1 a 65535. Non deve coincidere con quello dei vicini (R1 potrebbe usare 1 e R3 usare 7 e si parlerebbero lo stesso), ma usare lo stesso numero ovunque rende le configurazioni più leggibili.

### Primo modo: il comando network e la wildcard

```
R1-OFFICINA(config-router)# network 10.0.13.0 0.0.0.3 area 0
```

Il comando `network` **non annuncia una rete**, nonostante il nome. Dice: «attiva OSPF in **area 0** su tutte le interfacce il cui indirizzo IP rientra in questo intervallo». Poi è l'interfaccia attivata a portare dentro OSPF la propria rete, con la maschera vera dell'interfaccia.

L'intervallo si scrive con un indirizzo e una **wildcard** (maschera inversa, *wildcard mask*). La wildcard si legge bit per bit:

- **0** = questo bit **deve** coincidere con l'indirizzo scritto;
- **1** = questo bit **non importa**.

I ruoli di 0 e 1 sono scambiati rispetto alla maschera di rete. Per trasformare una maschera nella wildcard corrispondente basta sottrarre ogni ottetto da 255: la maschera `255.255.255.252` diventa `0.0.0.3`, la `255.255.255.224` diventa `0.0.0.31`.

<a id="t-l39-03"></a>
**Tabella 39.3 · T-L39-03** · maschere e wildcard dei prefissi che userai

| Prefisso | Maschera | Wildcard | Esempio di `network` | Che cosa attiva |
| --- | --- | --- | --- | --- |
| `/30` | `255.255.255.252` | `0.0.0.3` | `network 10.0.13.0 0.0.0.3 area 0` | le interfacce da `10.0.13.0` a `10.0.13.3` |
| `/27` | `255.255.255.224` | `0.0.0.31` | `network 192.168.10.160 0.0.0.31 area 0` | da `.160` a `.191` |
| `/24` | `255.255.255.0` | `0.0.0.255` | `network 172.16.3.0 0.0.0.255 area 0` | da `172.16.3.0` a `172.16.3.255` |
| `/32` | `255.255.255.255` | `0.0.0.0` | `network 192.168.10.241 0.0.0.0 area 0` | solo l'interfaccia con quell'indirizzo esatto |
| tutto | — | `255.255.255.255` | `network 0.0.0.0 255.255.255.255 area 0` | **tutte** le interfacce con IPv4 |

L'ultima riga è comoda in laboratorio, pericolosa in produzione: accende OSPF anche dove non vuoi, per esempio verso il provider.

> **Errore tipico · La maschera al posto della wildcard.** Scrivere `network 10.0.13.0 255.255.255.252 area 0` è l'errore più comune. Non contare sul router perché la corregga: la forma corretta, anche all'esame, è **sempre** la wildcard. Dopo ogni modifica controlla con `show ip protocols` (39.8) che cosa è stato scritto davvero e su quali interfacce OSPF lavora.

<a id="cg-l39-01"></a>
**Caso guidato · CG-L39-01** · i comandi network di R3-LAB

`R3-LAB` ha tre interfacce: G0/0/0 `10.0.13.2/30` (verso R1), G0/0/1 `10.0.23.2/30` (verso R-CARROZZERIA), G0/0/2 `172.16.3.1/24` (la sua LAN). Vuoi attivare OSPF in area 0 su tutte e tre, con un comando `network` preciso per ciascuna. Completa.

1. `router ospf 1` e poi `router-id ____`.
2. Per G0/0/0: `network 10.0.13.0 ____ area 0`.
3. Per G0/0/1: `network ____ 0.0.0.3 area 0`.
4. Per G0/0/2: `network 172.16.3.0 ____ area 0`.
5. Un comando solo che coprirebbe G0/0/0 e G0/0/1 ma non la LAN: `network 10.0.0.0 ____ area 0`.

<details>
<summary>Riscontro</summary>

1. `router-id 3.3.3.3`.
2. `0.0.0.3` (la rete è `/30`).
3. `10.0.23.0`: l'indirizzo di **rete** del collegamento, non quello dell'interfaccia (anche `10.0.23.2 0.0.0.3` funzionerebbe, perché i bit liberi non contano, ma la forma pulita usa la rete).
4. `0.0.0.255` (rete `/24`).
5. `0.255.255.255`: «il primo ottetto deve essere 10, il resto non importa». Copre `10.0.13.2` e `10.0.23.2`, non `172.16.3.1`. Funziona, ma è meno preciso: se un giorno aggiungessi un'interfaccia `10.x.x.x` che non deve parlare OSPF, verrebbe accesa anche quella. È giusta anche una wildcard più stretta, come `0.0.255.255` («i primi due ottetti devono essere 10.0»).

</details>

### Secondo modo: OSPF direttamente sull'interfaccia

Invece di descrivere gli indirizzi, puoi andare sull'interfaccia e dire «tu sei in OSPF, processo 1, area 0»:

```
R-CARROZZERIA(config)# interface GigabitEthernet0/0/0
R-CARROZZERIA(config-if)# ip ospf 1 area 0
```

Il risultato è lo stesso del comando `network`, ma è più esplicito: guardando la configurazione dell'interfaccia sai subito se fa parte di OSPF. Il processo va comunque creato (`router ospf 1`), anche solo per il router ID. Se su un router usi entrambi i modi per la stessa interfaccia, vince il comando sull'interfaccia.

> **Nel mondo reale · Quale dei due?** Il comando `network` è il più antico e il più diffuso nelle reti esistenti, quindi devi saperlo leggere bene. Molti amministratori oggi preferiscono `ip ospf … area` sull'interfaccia, perché un errore di wildcard non può accendere OSPF dove non vuoi.

### Le interfacce passive

Sulla LAN dell'ufficio non ci sono router: solo PC, stampanti e telefoni. Mandarci un Hello ogni 10 secondi è inutile, e anche un piccolo rischio: chiunque collegasse lì un router (o un programma che finge di esserlo) potrebbe diventare vicino di R1 e annunciare reti false.

Il comando `passive-interface` risolve: sull'interfaccia passiva OSPF **smette di mandare Hello** e ignora quelli che arrivano (quindi non forma vicini), ma **continua ad annunciare la rete** dell'interfaccia agli altri router.

```
R1-OFFICINA(config-router)# passive-interface GigabitEthernet0/0/1
```

Quando le interfacce verso gli utenti sono tante, si fa il contrario: tutte passive, tranne quelle verso altri router.

```
R1-OFFICINA(config-router)# passive-interface default
R1-OFFICINA(config-router)# no passive-interface GigabitEthernet0/0/2
```

### La route di default dentro OSPF

In officina, `R1-OFFICINA` ha una route di default verso la scatoletta, `R-CARROZZERIA` una statica verso R1 (L37). Con OSPF si può fare meglio: R1 **annuncia** la propria route di default a tutti gli altri router.

```
R1-OFFICINA(config-router)# default-information originate
```

Il comando funziona solo se R1 ha già una route di default nella sua tabella. Gli altri router imparano `0.0.0.0/0` come **route esterna** a OSPF e la vedono in tabella con il codice `O*E2` (39.10). Se un giorno la route di default di R1 sparisce, sparisce anche l'annuncio. Il router che porta dentro OSPF informazioni esterne si chiama **ASBR** (*Autonomous System Boundary Router*).

<a id="q-l39-07"></a>
**Ferma e prova · Q-L39-07** · *scelta singola*

Che cosa fa `passive-interface GigabitEthernet0/0/1` nella configurazione di OSPF?

- **A.** Spegne l'interfaccia G0/0/1.
- **B.** Toglie da OSPF la rete di G0/0/1: gli altri router non la conoscono più.
- **C.** Blocca il traffico degli utenti sulla LAN di G0/0/1.
- **D.** Smette di mandare Hello da G0/0/1, ma la sua rete continua a essere annunciata.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** L'interfaccia resta accesa e funziona normalmente: si spegne con `shutdown`.
- **B.** È l'equivoco più frequente: la rete resta annunciata, è proprio questo il bello.
- **C.** Non tocca il traffico degli utenti: riguarda solo i messaggi di OSPF.
- **D.** Giusto: niente vicini su quella interfaccia, ma la LAN resta raggiungibile da tutta la rete.

</details>

---

<a id="l39_8"></a>
## 39.8 Verificare: quattro comandi

Immagina il triangolo già configurato (lo farai tu fra poco, in 39.9): R1 con i comandi `network`, R-CARROZZERIA con `ip ospf 1 area 0` sulle interfacce, R3 come nel caso guidato CG-L39-01, e in ognuno la LAN passiva. Ecco che cosa vedi su R1, con il riferimento predefinito.

<a id="t-l39-04"></a>
**Tabella 39.4 · T-L39-04** · i comandi di verifica di OSPFv2

| Comando | A che domanda risponde |
| --- | --- |
| `show ip ospf neighbor` | Chi sono i miei vicini, e in che stato siamo? |
| `show ip route ospf` | Quali route ho imparato da OSPF, con che costo e per quale strada? |
| `show ip protocols` | Con che router ID, su quali reti e interfacce lavora OSPF? Quali sono passive? |
| `show ip ospf interface brief` | Su quali interfacce è attivo OSPF, in che area e con che costo? |

**I vicini.**

```
R1-OFFICINA# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
3.3.3.3           1   FULL/BDR        00:00:36    10.0.13.2       GigabitEthernet0/0/0
2.2.2.2           1   FULL/BDR        00:00:33    192.168.10.242  GigabitEthernet0/0/2
```

Si legge così: **Neighbor ID** è il router ID del vicino; **State** `FULL` vuol dire adiacenza completa (database sincronizzati); dopo la barra c'è il ruolo del vicino su quel collegamento (`BDR`: lo capirai in L40, per ora ti basta `FULL`); **Dead Time** è il conto alla rovescia dei 40 secondi, che riparte da 40 a ogni Hello ricevuto e quindi oscilla fra 30 e 40; **Address** è l'indirizzo dell'interfaccia del vicino; **Interface** è l'interfaccia di R1 da cui lo senti.

**Le route.**

```
R1-OFFICINA# show ip route ospf
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       …

Gateway of last resort is not set

      10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
O        10.0.23.0/30 [110/2] via 192.168.10.242, 00:02:41, GigabitEthernet0/0/2
                      [110/2] via 10.0.13.2, 00:02:41, GigabitEthernet0/0/0
      172.16.0.0/24 is subnetted, 1 subnets
O        172.16.3.0 [110/2] via 10.0.13.2, 00:02:38, GigabitEthernet0/0/0
      192.168.10.0/24 is variably subnetted, 5 subnets, 3 masks
O        192.168.10.128/27 [110/2] via 192.168.10.242, 00:02:41, GigabitEthernet0/0/2
```

Ogni riga con `O` è una route OSPF. Fra parentesi quadre ci sono **[distanza amministrativa / metrica]**: 110 è l'AD di OSPF, 2 è il **costo** totale di ES-L39-01. Poi il prossimo salto (`via`), da quanto tempo la route esiste e l'interfaccia di uscita. La rete `10.0.23.0/30` ha **due righe**: è l'ECMP che avevi previsto. Le righe di intestazione (`is variably subnetted…`) contano tutte le reti di quel blocco in tabella, comprese le connesse e le locali che qui non sono mostrate. Nel laboratorio non c'è la scatoletta, per questo `Gateway of last resort is not set`.

**Il quadro generale.**

```
R1-OFFICINA# show ip protocols
…
Routing Protocol is "ospf 1"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Router ID 1.1.1.1
  Number of areas in this router is 1. 1 normal 0 stub 0 nssa
  Maximum path: 4
  Routing for Networks:
    10.0.13.0 0.0.0.3 area 0
    192.168.10.160 0.0.0.31 area 0
    192.168.10.240 0.0.0.3 area 0
  Passive Interface(s):
    GigabitEthernet0/0/1
  Routing Information Sources:
    Gateway         Distance      Last Update
    3.3.3.3              110      00:02:38
    2.2.2.2              110      00:02:41
  Distance: (default is 110)
```

Qui leggi il **router ID**, i comandi `network` (con le wildcard, così come IOS li ha capiti), le interfacce **passive**, il numero massimo di percorsi a costo uguale (`Maximum path: 4`) e, sotto *Routing Information Sources*, i router ID da cui hai imparato qualcosa. Su R-CARROZZERIA, sotto `Routing for Networks:` non troveresti nessun intervallo; subito dopo ci sarebbe la sezione `Routing on Interfaces Configured Explicitly (Area 0):` con l'elenco delle interfacce configurate con `ip ospf 1 area 0`.

**Le interfacce e i costi.**

```
R1-OFFICINA# show ip ospf interface brief
Interface    PID   Area            IP Address/Mask    Cost  State Nbrs F/C
Gi0/0/1      1     0               192.168.10.161/27  1     DR    0/0
Gi0/0/0      1     0               10.0.13.1/30       1     DR    1/1
Gi0/0/2      1     0               192.168.10.241/30  1     DR    1/1
```

La colonna **Cost** è quella da guardare quando una strada non è quella che ti aspetti. `Nbrs F/C` dice quanti vicini sono in FULL sul totale: la LAN passiva ne ha 0, com'è giusto. La colonna *State* la capirai in L40.

<a id="q-l39-08"></a>
**Ferma e prova · Q-L39-08** · *lettura di un output*

Nella riga `O 172.16.3.0 [110/2] via 10.0.13.2, 00:02:38, GigabitEthernet0/0/0`, che cosa sono 110 e 2? E chi è `10.0.13.2`?

<details>
<summary>Riscontro</summary>

**110** è la distanza amministrativa di OSPF; **2** è il **costo** totale della strada (1 per l'uscita di R1 verso R3, 1 per l'interfaccia LAN di R3). `10.0.13.2` è il **prossimo salto**: l'interfaccia di R3-LAB sul collegamento con R1.

</details>

---

<a id="l39_9"></a>
## 39.9 Laboratorio: il triangolo

In Packet Tracer usi tre router **ISR4331**, come nel resto della Parte V: le porte si chiamano `GigabitEthernet0/0/0`, `0/0/1`, `0/0/2`. Nel laboratorio la scatoletta non c'è: la G0/0/0 di `R1-OFFICINA`, che nella storia va a lei, qui va a R3-LAB. Le LAN sono ridotte all'essenziale: un PC per router, collegato direttamente.

I passi 1–6 chiudono la terza seduta, i passi 7–9 aprono la quarta.

<a id="f-l39-03"></a>
**Figura 39.3**

![Tre router collegati a triangolo in area 0 OSPF: R1-OFFICINA, R-CARROZZERIA e R3-LAB, con router ID 1.1.1.1, 2.2.2.2 e 3.3.3.3. Ogni router ha una LAN con un PC.](../figure/L39/F-L39-03.svg)

Il triangolo di prova: R1-OFFICINA, R-CARROZZERIA e R3-LAB in area 0, ciascuno con un PC sulla propria LAN.

<a id="t-l39-05"></a>
**Tabella 39.5 · T-L39-05** · indirizzi del laboratorio

| Router | Interfaccia | Indirizzo | Verso |
| --- | --- | --- | --- |
| R1-OFFICINA | G0/0/0 | `10.0.13.1/30` | R3-LAB |
| R1-OFFICINA | G0/0/1 | `192.168.10.161/27` | PC-UFFICIO `192.168.10.175`, gateway `.161` |
| R1-OFFICINA | G0/0/2 | `192.168.10.241/30` | R-CARROZZERIA |
| R-CARROZZERIA | G0/0/0 | `192.168.10.242/30` | R1-OFFICINA |
| R-CARROZZERIA | G0/0/1 | `192.168.10.129/27` | PC-CARROZZERIA `192.168.10.130`, gateway `.129` |
| R-CARROZZERIA | G0/0/2 | `10.0.23.1/30` | R3-LAB |
| R3-LAB | G0/0/0 | `10.0.13.2/30` | R1-OFFICINA |
| R3-LAB | G0/0/1 | `10.0.23.2/30` | R-CARROZZERIA |
| R3-LAB | G0/0/2 | `172.16.3.1/24` | PC-LAB `172.16.3.10`, gateway `.1` |

<a id="a-l39-01"></a>
**Attività · A-L39-01** · OSPF sul triangolo, passo passo

Apri `L39_ospf_tre_router.pkt`: se non l'hai ancora, costruiscilo con router, PC, cavi e indirizzi della tabella 39.5 (gli indirizzi li sai mettere da L35): su tutti e tre i router la G0/0/2 è un alloggiamento SFP e vuole il modulo **GLC-T**, montato a router spento come in [A-L35-02](L35_primo_router.md#a-l35-02). Se la porta di R3-LAB collegata direttamente a PC-LAB resta spenta, metti in mezzo uno switch 2960.

1. **Controllo di partenza.** Su R1, `show ip interface brief`: le tre interfacce devono essere `up/up`. Poi `show ip route`: solo reti `C` e `L`. Da PC-UFFICIO, `ping 172.16.3.10`: fallisce, perché R1 non conosce la LAN di R3.
2. **R1 con network.** In configurazione globale:
   ```
   router ospf 1
    router-id 1.1.1.1
    network 10.0.13.0 0.0.0.3 area 0
    network 192.168.10.160 0.0.0.31 area 0
    network 192.168.10.240 0.0.0.3 area 0
    passive-interface GigabitEthernet0/0/1
   ```
   Per ora nessun vicino: gli altri due tacciono.
3. **R-CARROZZERIA sulle interfacce.** Crea il processo con `router ospf 1`, `router-id 2.2.2.2`, `passive-interface GigabitEthernet0/0/1`; poi su **ognuna** delle tre interfacce scrivi `ip ospf 1 area 0`. Dopo pochi secondi compare un messaggio come questo:
   ```
   %OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/0/0 from LOADING to FULL, Loading Done
   ```
4. **R3-LAB da solo.** Usa i comandi che hai scritto in CG-L39-01, con la LAN G0/0/2 passiva. Aspetta i due messaggi `ADJCHG … to FULL`.
5. **Verifica.** Su R1: `show ip ospf neighbor` (due vicini FULL), `show ip route ospf` (tre route, una doppia), `show ip protocols`. Confronta con 39.8.
6. **Prova di connettività.** Da PC-UFFICIO, `ping 172.16.3.10` e `tracert 172.16.3.10`. Poi **salva**: `copy running-config startup-config` sui tre router e *File → Save As* con il nome `L39_ospf_tre_router_fatto.pkt`. Qui puoi fermarti (vedi la Pausa in fondo all'attività).
7. **Il guasto.** Su R1, interfaccia G0/0/0, scrivi `shutdown`: è come tagliare il cavo R1–R3. Subito dopo, `show ip route ospf`. Ripeti `tracert 172.16.3.10` da PC-UFFICIO. Poi riaccendi con `no shutdown`.
8. **La linea lenta**, in tre mosse, guardando ogni volta `show ip ospf interface brief` su R1.
   - Su R1 G0/0/0 **e** su R3 G0/0/0 dichiara la velocità: `bandwidth 100000`. Il costo è cambiato?
   - **Su tutti e tre i router**, `router ospf 1` e `auto-cost reference-bandwidth 10000`. Prima di guardare, calcola i costi nuovi come in 39.5.
   - **Fissa i costi a mano.** Nel progetto le LAN sono gigabit, ma la scheda dei PC di Packet Tracer va a 100 Mbit/s, e il simulatore può calcolare un costo diverso da quello del progetto. Con `ip ospf cost` decidi tu: **100** su G0/0/0 di R1 e di R3, **10** sulla porta della LAN di ogni router (G0/0/1 di R1 e di R-CARROZZERIA, G0/0/2 di R3).

   Poi `show ip route ospf`, e rifai il `tracert`.
9. **Salva di nuovo**, con gli stessi due passaggi e lo stesso nome: L40 e L41 ripartono da questo file, con il riferimento a 10 000, la linea lenta a costo 100 e le LAN a costo 10.

<details>
<summary>Che cosa aspettarsi</summary>

1. Il ping fallisce: da PC-UFFICIO di solito vedi `Destination host unreachable` restituito dal gateway, o `Request timed out`.
2. Su R1, nessun vicino.
3. Il primo vicino di R1 è R-CARROZZERIA. Il messaggio può passare per diversi stati (`from EXCHANGE to LOADING`, `from LOADING to FULL`): li studierai in L40.
4. R3 diventa FULL con R1 e con R-CARROZZERIA.
5. Come in 39.8. Il ruolo dopo la barra (`DR`, `BDR`) può essere diverso da quello del libro: dipende dall'ordine e dai tempi con cui hai acceso OSPF sui router. Lo capirai in L40; conta che lo stato sia `FULL`.
6. Il ping risponde (a volte il primo va perso per ARP). Il `tracert` mostra tre righe: `192.168.10.161` (R1), `10.0.13.2` (R3) e infine `172.16.3.10`.
7. Appena il collegamento cade, il vicino 3.3.3.3 sparisce e le route vengono ricalcolate: `172.16.3.0` ora è `[110/3] via 192.168.10.242`. Il `tracert` passa per la carrozzeria: `192.168.10.161`, `192.168.10.242`, `10.0.23.2`, `172.16.3.10`. È la risposta alla domanda di Marta.
8. Dopo `bandwidth 100000` il costo di G0/0/0 resta **1**: con il riferimento predefinito 100 Mbit/s e 1 Gbit/s costano uguale. Dopo `auto-cost reference-bandwidth 10000` su tutti e tre, il calcolo di IOS dà **100** a G0/0/0 e **10** ai collegamenti gigabit; in Packet Tracer G0/0/0 o la porta della LAN possono mostrare un altro numero. Con `ip ospf cost` i valori sono certi: G0/0/0 di R1 e di R3 **100**, tutte le altre interfacce **10**. Le route di R1 diventano `10.0.23.0/30 [110/20]`, `192.168.10.128/27 [110/20]` e `172.16.3.0 [110/30]`, tutte via `192.168.10.242`. Il `tracert` passa per la carrozzeria anche con il collegamento diretto attivo. Se i costi non tornano, controlla di non aver dimenticato il riferimento su un router, o `ip ospf cost 10` sulla porta di una LAN: calcolata a 100 Mbit/s la LAN costerebbe 100, e i totali verso la carrozzeria e verso R3 diventerebbero 110 e 120.

In Packet Tracer il messaggio `ADJCHG` può avere un formato leggermente diverso. Altre due differenze innocue: `show ip protocols` su R-CARROZZERIA può non elencare le interfacce accese con `ip ospf 1 area 0`, e l'ultima colonna di `show ip ospf interface brief` può dire `0/0` anche quando i vicini ci sono. Per i vicini fidati di `show ip ospf neighbor`.

</details>

> **Pausa · fine della terza seduta (dopo il passo 6).** OSPF funziona: ti sei guadagnato lo stop. Quando riprendi, riapri il file, aspetta un minuto e, prima di toccare qualcosa, rispondi: che cosa fa `network 10.0.13.0 0.0.0.3 area 0`? Nella riga `[110/2]`, che cosa sono i due numeri? Le risposte sono in [39.7](#l39_7) e [39.8](#l39_8). Poi riparti dal passo 7.

<a id="a-l39-02"></a>
**Attività · A-L39-02** · variante senza istruzioni: una strada scelta da te

Lavora su una **copia** del file salvato (*Save As*, `L39_variante.pkt`): l'originale ti serve intatto in L40. Togli la linea lenta: sulla G0/0/0 di R1 e di R3 scrivi `ip ospf cost 10`, e lascia il riferimento a 10 000 su tutti. Ora ogni interfaccia costa 10.

Obiettivo: il traffico **da R1 verso la LAN di R3** deve passare dalla carrozzeria, cambiando **un solo valore su un solo router** e senza toccare banda e riferimento. Poi guarda il traffico **di ritorno**, da R3 verso la LAN di R1: che strada fa? Prevedi prima, sul quaderno, i costi; poi verifica con `show ip route ospf` su R1 e R3 e con `tracert` dai due PC.

<details>
<summary>Che cosa aspettarsi</summary>

Una soluzione: `ip ospf cost` su R1 G0/0/0, con un valore **di almeno 21**. Con 21 o più la strada diretta costa almeno 31, quella via carrozzeria 10 + 10 + 10 = **30**: vince la carrozzeria. Con **esattamente 20** le due strade costano 30 e hai un ECMP (due righe in tabella). Con meno di 20 resta la strada diretta.

Il ritorno, da R3 verso `192.168.10.160/27`, **non cambia**: G0/0/0 di R3 (10) più la LAN di R1 (10) = 20, contro 30 via carrozzeria. Il traffico va per una strada e torna per un'altra: si chiama **instradamento asimmetrico**. Il costo di un collegamento si guarda **dal lato da cui escono i pacchetti**: per avere un collegamento «caro» in tutte e due le direzioni, il costo va cambiato a **entrambi** i capi.

</details>

<a id="ct-l39-01"></a>
**Caso tuo · CT-L39-01** · quattro sedi su carta

Un'azienda (inventata) ha una sede centrale H e tre sedi S1, S2, S3, tutte con OSPF in area 0 e `auto-cost reference-bandwidth 10000` su tutti i router. Collegamenti: H–S1 a 1 Gbit/s; H–S2 a 100 Mbit/s; S1–S2 a 1 Gbit/s; S1–S3 a 100 Mbit/s; S2–S3 a 1 Gbit/s. La LAN di S3 è gigabit.

1. Calcola il costo di ogni collegamento.
2. Da H, qual è la strada migliore verso la LAN di S3, con quale costo totale e quale primo salto?
3. Rifai il calcolo con il riferimento **predefinito**. Che cosa cambia?

<details>
<summary>Soluzione</summary>

1. Gigabit: 10 000 ÷ 1000 = **10**; 100 Mbit/s: 10 000 ÷ 100 = **100**.
2. Le strade principali: H → S2 → S3 costa 100 + 10 + 10 (LAN) = 120; H → S1 → S3 costa 10 + 100 + 10 = 120; H → S1 → S2 → S3 costa 10 + 10 + 10 + 10 = **40**. Vince la strada con **più router**, ma tutta gigabit: costo **40**, primo salto **S1**.
3. Con il riferimento predefinito tutti i collegamenti costano 1: H → S1 → S3 e H → S2 → S3 costano entrambe **3** (ECMP, primi salti S1 e S2), H → S1 → S2 → S3 costa 4. OSPF dividerebbe il traffico fra due strade che hanno **entrambe** un tratto a 100 Mbit/s, ignorando quella tutta gigabit.

</details>

---

<a id="l39_10"></a>
## 39.10 In officina: dalla prova alla rete vera

La prova sul simulatore convince Marta: «Una rete che trova la strada da sola la voglio anche fra officina e carrozzeria. La terza sede, intanto, resta sulla carta.» Il tecnico propone di farlo a fine giornata, quando la carrozzeria chiude. Tu prepari i comandi, lui controlla.

In officina i router sono solo due e il collegamento è uno: se cade, OSPF non può inventarne un altro. Ma le reti si imparano da sole, la route di default arriva a R-CARROZZERIA da R1, e il giorno della terza sede, con il triangolo, la riserva ci sarà davvero.

Su `R1-OFFICINA` le reti sono tante (le sottointerfacce di L36, il collegamento con la carrozzeria, il transito verso la scatoletta): usi due comandi `network` larghi, e tutte le interfacce passive tranne quella verso la carrozzeria:

```
R1-OFFICINA(config)# router ospf 1
R1-OFFICINA(config-router)# router-id 1.1.1.1
R1-OFFICINA(config-router)# network 192.168.10.0 0.0.0.255 area 0
R1-OFFICINA(config-router)# network 192.168.11.0 0.0.0.127 area 0
R1-OFFICINA(config-router)# passive-interface default
R1-OFFICINA(config-router)# no passive-interface GigabitEthernet0/0/2
R1-OFFICINA(config-router)# default-information originate
```

Il primo `network` copre tutte le reti `192.168.10.x`: le VLAN 10, 20, 30, 40 e 99, il collegamento con la carrozzeria e **anche** il transito `192.168.10.244/30` verso la scatoletta. Grazie a `passive-interface default`, però, G0/0/0 non manda Hello alla scatoletta: la rete di transito viene solo annunciata. Il secondo `network` copre la VLAN 50 (`192.168.11.0/26`) e la VLAN 60 (`192.168.11.64/27`): `0.0.0.127` va da `.0` a `.127`.

Su `R-CARROZZERIA` usi il metodo dell'interfaccia:

```
R-CARROZZERIA(config)# router ospf 1
R-CARROZZERIA(config-router)# router-id 2.2.2.2
R-CARROZZERIA(config-router)# passive-interface GigabitEthernet0/0/1
R-CARROZZERIA(config-router)# exit
R-CARROZZERIA(config)# interface GigabitEthernet0/0/0
R-CARROZZERIA(config-if)# ip ospf 1 area 0
R-CARROZZERIA(config-if)# interface GigabitEthernet0/0/1
R-CARROZZERIA(config-if)# ip ospf 1 area 0
```

L'adiacenza sale in meno di un minuto. Ma su R1 `show ip route ospf` è **vuoto**. Perché? Perché R1 ha ancora la **statica** di L37 verso la LAN della carrozzeria: stesso prefisso, AD 1 contro 110. Vince la statica, e la route OSPF resta in panchina. Lo stesso succede su R-CARROZZERIA per la route di default. Le reti dell'officina invece compaiono subito su R-CARROZZERIA, perché lì non c'è nessuna statica per gli stessi prefissi: la default è un'altra route, più corta.

Il tecnico annuisce: «Ora le statiche si tolgono.» Con `show running-config | include ip route` trovi le righe di L37 e le cancelli con `no` davanti allo **stesso** comando:

```
R1-OFFICINA(config)# no ip route 192.168.10.128 255.255.255.224 192.168.10.242
R-CARROZZERIA(config)# no ip route 0.0.0.0 0.0.0.0 192.168.10.241
```

**Non** togli la route di default di R1 verso la scatoletta: è quella che `default-information originate` annuncia.

```
R-CARROZZERIA# show ip route ospf
…
Gateway of last resort is 192.168.10.241 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 192.168.10.241, 00:00:41, GigabitEthernet0/0/0
      192.168.10.0/24 is variably subnetted, 10 subnets, 5 masks
O        192.168.10.0/25 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.10.160/27 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.10.192/28 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.10.208/28 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.10.224/28 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.10.244/30 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
      192.168.11.0/24 is variably subnetted, 2 subnets, 2 masks
O        192.168.11.0/26 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
O        192.168.11.64/27 [110/2] via 192.168.10.241, 00:03:12, GigabitEthernet0/0/0
```

Leggi la prima riga: `O*E2` vuol dire route OSPF (**O**), candidata a route di default (**\***), **esterna di tipo 2** (**E2**: arriva da fuori OSPF, e la sua metrica resta quella annunciata, qui 1, senza sommare i costi interni). Il `Gateway of last resort` ora è R1. Tutte le reti dell'officina hanno costo 2: l'uscita di R-CARROZZERIA (1) più l'interfaccia di R1 (1).

Ultimo controllo: un ping dal PC della carrozzeria al server del gestionale (`192.168.10.170`) e a un sito esterno. Tutto risponde. Il tecnico salva le configurazioni con `copy running-config startup-config` su tutti e due i router, e annota sul quaderno della rete: «OSPF area 0 fra R1 e R-CARROZZERIA; statiche verso la carrozzeria tolte; default annunciata da R1».

> **Nel mondo reale · Il riferimento in produzione.** In officina la strada fra le sedi è una sola, quindi il riferimento predefinito non crea problemi e lo lasci com'è. Molte aziende, però, lo alzano fin dal primo giorno (a 10 000 o a 100 000, cioè 10 o 100 Gbit/s) su **tutti** i router, per non doverci tornare quando le strade diventano tante.

<a id="q-l39-09"></a>
**Ferma e prova · Q-L39-09** · *scelta singola*

Dopo aver acceso OSPF, su R1 `show ip route ospf` non mostra la LAN della carrozzeria, anche se il vicino 2.2.2.2 è FULL. Qual è la causa più probabile?

- **A.** La LAN della carrozzeria è passiva, quindi non viene annunciata.
- **B.** Una route statica per la stessa rete, con AD 1, batte quella OSPF.
- **C.** R1 deve prima ricevere la route di default.
- **D.** Il process ID di R-CARROZZERIA è diverso da quello di R1.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Un'interfaccia passiva non manda Hello, ma la sua rete viene annunciata lo stesso (39.7).
- **B.** Giusto: a parità di prefisso decide la distanza amministrativa ([34.5 in L34](L34_router_decide.md#l34_5)), e la statica di L37 vince.
- **C.** La route di default non c'entra con l'imparare le altre reti.
- **D.** Il process ID è locale: se il vicino è FULL, i due si parlano benissimo.

</details>

---

<a id="l39_11"></a>
## 39.11 Spiegalo con parole tue

<a id="e-l39-01"></a>
**Spiegalo con parole tue · E-L39-01** · *risposta aperta*

Marta ti chiede: «Quindi adesso i router si parlano. Ma che cosa si dicono, e come decidono la strada?». Rispondile in 6–8 righe, senza sigle non spiegate. Usa le parole vicini, mappa e costo.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che i router si **presentano** ai vicini con messaggi periodici e si accorgono quando uno tace;
- spiega che ognuno descrive **i propri collegamenti** e che tutti mettono insieme la **stessa mappa**;
- spiega che ognuno calcola la strada con la **somma dei costi** più bassa, e che il costo dipende dalla **velocità** dei collegamenti;
- collega il tutto al **guasto**: se un collegamento cade, ricalcolano da soli.

**Esempio:** «Ogni router, ogni dieci secondi, saluta i router che ha accanto: così sa chi sono i suoi vicini e si accorge se uno smette di rispondere. Poi ognuno racconta agli altri quali collegamenti ha e quanto sono veloci, e alla fine tutti hanno in mano la stessa cartina della rete. Su quella cartina ognuno calcola la strada più conveniente verso ogni rete: ogni tratto ha un costo, più basso se il collegamento è veloce, e vince la strada con la somma più bassa. Se un collegamento si rompe, la cartina cambia e i router ricalcolano in pochi secondi, senza che nessuno debba intervenire.»

</details>

---

<a id="l39_r2"></a>
## Riepilogo

- Le route **statiche** non si adattano ai guasti; un protocollo di routing **dinamico** fa imparare le reti ai router e ricalcola le strade. **OSPF** è un IGP **link-state** e standard aperto (OSPFv2, RFC 2328), AD **110**.
- **Hello** ogni **10 s** a **`224.0.0.5`**, dead interval **40 s**; OSPF sta dentro IP, protocollo **89**. Due router sono **vicini** quando ciascuno legge il proprio router ID nell'Hello dell'altro; sono **adiacenti** (FULL) quando hanno sincronizzato i database. Per diventare vicini devono coincidere area, subnet e maschera, timer, autenticazione (L40).
- Ogni router descrive i suoi collegamenti in un **LSA** (tipo 1 *Router*; tipo 2 *Network* del DR, L40); gli LSA formano l'**LSDB**, **identico** in tutta l'area. Nel CCNA si usa l'**area 0**.
- **SPF** (Dijkstra) calcola da ogni router l'albero dei percorsi più corti. **Costo** = riferimento ÷ banda, intero, minimo **1**; riferimento predefinito **100 Mbit/s**, quindi Fa, Gi e 10G costano **1**. Si cambia con `auto-cost reference-bandwidth` (in Mbit/s) **su tutti i router**, o per interfaccia con `ip ospf cost` e `bandwidth`. A costo uguale, **ECMP** (fino a 4).
- **Router ID** (32 bit): comando `router-id`, poi loopback attiva più alta, poi interfaccia attiva più alta. Si sceglie all'avvio: per cambiarlo, `clear ip ospf process`.
- Configurazione: `router ospf 1` (process ID locale); `network <indirizzo> <wildcard> area 0` oppure `ip ospf 1 area 0` sull'interfaccia; `passive-interface` (niente Hello né vicini, rete annunciata); `default-information originate` (annuncia la default che il router ha già: `O*E2` sugli altri).
- Verifica: `show ip ospf neighbor`, `show ip route ospf` (`[110/costo]`), `show ip protocols`, `show ip ospf interface brief`.

---

<a id="l39_v"></a>
## 39.12 Verifica della lezione

Dieci domande; le ultime quattro ripassano L14, L15, L17 e L06. Annota la sicurezza, poi controlla nel paragrafo 39.13.

<a id="v-l39-01"></a>
### V-L39-01 · calcolo

Con `auto-cost reference-bandwidth 1000` su tutti i router, quanto costano un'interfaccia FastEthernet (100 Mbit/s) e una GigabitEthernet?

<a id="v-l39-02"></a>
### V-L39-02 · scenario

Quattro router in area 0. Costi delle interfacce (uguali ai due capi): A–B 1, B–D 100, A–C 10, C–D 10; l'interfaccia LAN di D costa 1. Da A, quale strada sceglie OSPF verso la LAN di D, con che costo totale e quale primo salto?

<a id="v-l39-03"></a>
### V-L39-03 · scelta singola

Un router senza comando `router-id` ha: Loopback0 `10.255.255.1` (attiva), G0/0/0 `192.168.1.1` (attiva), G0/0/1 `172.16.0.1` (attiva). Qual è il suo router ID OSPF?

- **A.** `192.168.1.1`
- **B.** `172.16.0.1`
- **C.** `10.255.255.1`
- **D.** Nessuno, finché non si scrive `router-id`.

<a id="v-l39-04"></a>
### V-L39-04 · trova l'errore

R3-LAB non diventa vicino di R-CARROZZERIA, mentre con R1 è tutto FULL. Indirizzi: G0/0/0 `10.0.13.2/30`, G0/0/1 `10.0.23.2/30`, G0/0/2 `172.16.3.1/24`. Configurazione:

```
router ospf 1
 router-id 3.3.3.3
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.32.0 0.0.0.3 area 0
 network 172.16.3.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/0/2
```

Trova l'errore e scrivi la correzione.

<a id="v-l39-05"></a>
### V-L39-05 · lettura di un output

```
R-CARROZZERIA# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/DR         00:00:34    192.168.10.241  GigabitEthernet0/0/0
3.3.3.3           1   FULL/BDR        00:00:38    10.0.23.2       GigabitEthernet0/0/2
```

Quanti vicini ha R-CARROZZERIA? Con quali router? I database sono sincronizzati? Da quale interfaccia di R-CARROZZERIA si raggiunge R3-LAB?

<a id="v-l39-06"></a>
### V-L39-06 · scelta multipla (più risposte giuste)

Su R1 scrivi `passive-interface GigabitEthernet0/0/1` (la LAN dell'ufficio). Quali effetti ha? Seleziona tutte le risposte corrette.

- **A.** R1 smette di mandare Hello su G0/0/1.
- **B.** La rete di G0/0/1 continua a essere annunciata agli altri router.
- **C.** La rete di G0/0/1 sparisce dalle tabelle degli altri router.
- **D.** Un router collegato per errore alla LAN dell'ufficio non può diventare vicino di R1.
- **E.** I PC dell'ufficio non possono più usare R1 come gateway.

<a id="v-l39-07"></a>
### V-L39-07 · ripasso L14 · scelta singola

Gli Hello vanno a `224.0.0.5`. Che tipo di indirizzo è?

- **A.** Un indirizzo privato RFC 1918
- **B.** Un indirizzo di documentazione
- **C.** Un indirizzo di broadcast
- **D.** Un indirizzo multicast

<a id="v-l39-08"></a>
### V-L39-08 · ripasso L15 · scelta singola

La VLAN 99 dell'officina è `192.168.10.224/28`. Quale comando attiva OSPF esattamente sull'interfaccia di quella rete, e su nient'altro di più largo?

- **A.** `network 192.168.10.224 0.0.0.15 area 0`
- **B.** `network 192.168.10.224 255.255.255.240 area 0`
- **C.** `network 192.168.10.224 0.0.0.16 area 0`
- **D.** `network 192.168.10.224 0.0.0.31 area 0`

<a id="v-l39-09"></a>
### V-L39-09 · ripasso L17 · vero o falso, con motivazione

«Su `R1-OFFICINA`, il comando `network 192.168.10.0 0.0.0.255 area 0` attiva OSPF anche sull'interfaccia G0/0/0 verso la scatoletta, `192.168.10.245/30`.»

<a id="v-l39-10"></a>
### V-L39-10 · ripasso L06 · scelta singola

Vuoi una banda di riferimento di **10 Gbit/s**. Quale valore scrivi in `auto-cost reference-bandwidth`?

- **A.** `10`
- **B.** `10000`
- **C.** `10000000`
- **D.** `1250`

---

<a id="l39_s"></a>
## 39.13 Soluzioni ragionate

<a id="s-v-l39-01"></a>
### Soluzione V-L39-01

FastEthernet: 1000 ÷ 100 = **10**. GigabitEthernet: 1000 ÷ 1000 = **1**. Con questo riferimento le gigabit e le 10 Gigabit tornerebbero a costare uguale (1). Rileggi [39.5](#l39_5).

<a id="s-v-l39-02"></a>
### Soluzione V-L39-02

Via B: 1 + 100 + 1 = 102. Via C: 10 + 10 + 1 = **21**. OSPF sceglie **A → C → D**, costo **21**, primo salto **C**. La strada via B ha un primo tratto più economico, ma il tratto B–D la rovina: conta la somma. Rileggi [ES-L39-01](#es-l39-01).

<a id="s-v-l39-03"></a>
### Soluzione V-L39-03

**Risposta corretta: C.**

- **A.** È l'indirizzo più alto, ma le loopback attive vengono prima delle interfacce fisiche.
- **B.** Non è né il più alto né una loopback.
- **C.** Corretta: senza `router-id`, vince la loopback attiva con l'indirizzo più alto, anche se è più basso delle interfacce fisiche.
- **D.** In OSPFv2 il router ID si sceglie da solo, se c'è almeno un indirizzo IPv4 attivo.

Rileggi [39.6](#l39_6).

<a id="s-v-l39-04"></a>
### Soluzione V-L39-04

Il secondo `network` contiene `10.0.32.0` invece di `10.0.23.0`: due cifre invertite. L'indirizzo di G0/0/1, `10.0.23.2`, non rientra nell'intervallo `10.0.32.0`–`10.0.32.3`, quindi OSPF **non è attivo** su G0/0/1: niente Hello verso R-CARROZZERIA e rete `10.0.23.0/30` non annunciata da R3. Correzione:

```
router ospf 1
 no network 10.0.32.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
```

`show ip protocols` avrebbe mostrato l'intervallo sbagliato sotto *Routing for Networks*. Rileggi [39.7](#l39_7).

<a id="s-v-l39-05"></a>
### Soluzione V-L39-05

**Due** vicini: **1.1.1.1** (R1-OFFICINA) e **3.3.3.3** (R3-LAB). Entrambi in **FULL**: database sincronizzati. R3-LAB si raggiunge da **GigabitEthernet0/0/2**, all'indirizzo `10.0.23.2`. `DR` e `BDR` dopo la barra sono i ruoli dei vicini su quei collegamenti: li vedrai in L40. Rileggi [39.8](#l39_8).

<a id="s-v-l39-06"></a>
### Soluzione V-L39-06

**Risposte corrette: A, B, D.**

- **A.** Corretta: è l'effetto principale.
- **B.** Corretta: la rete resta in OSPF, gli altri router continuano a raggiungerla.
- **C.** È l'equivoco tipico: passiva non vuol dire esclusa.
- **D.** Corretta: senza Hello non nasce nessun vicino, ed è un vantaggio di sicurezza.
- **E.** Il traffico degli utenti non c'entra: G0/0/1 continua a fare da gateway.

Rileggi [39.7](#l39_7).

<a id="s-v-l39-07"></a>
### Soluzione V-L39-07

**Risposta corretta: D.**

- **A.** I privati sono `10/8`, `172.16/12`, `192.168/16`.
- **B.** I blocchi di documentazione sono `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`.
- **C.** Il broadcast limitato è `255.255.255.255`; OSPF usa il multicast proprio per non disturbare tutti.
- **D.** Corretta: `224.0.0.0/4` è il multicast; `224.0.0.5` è il gruppo «tutti i router OSPF».

Rileggi [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

<a id="s-v-l39-08"></a>
### Soluzione V-L39-08

**Risposta corretta: A.**

- **A.** Corretta: `/28` = `255.255.255.240`, wildcard 255 − 240 = **15**.
- **B.** È la maschera, non la wildcard (39.7, errore tipico).
- **C.** 16 è la dimensione del blocco; la wildcard è il blocco meno 1.
- **D.** `0.0.0.31` è la wildcard di un `/27`: coprirebbe anche `.240`–`.255`, cioè il collegamento con la carrozzeria e il transito.

Rileggi [15.2.1 in L15](L15_subnetting_1.md#l15_2_1).

<a id="s-v-l39-09"></a>
### Soluzione V-L39-09

**Vero.** `192.168.10.245` rientra in `192.168.10.0`–`192.168.10.255`: il comando `network` con wildcard `0.0.0.255` copre l'intero blocco `/24`, che contiene **tutte** le reti del piano VLSM di L17 in `192.168.10.x`, transito compreso. Per questo in 39.10 R1 usa `passive-interface default`: la rete di transito viene annunciata, ma la scatoletta non riceve Hello. Rileggi [17.6 in L17](L17_subnetting_3.md#l17_6).

<a id="s-v-l39-10"></a>
### Soluzione V-L39-10

**Risposta corretta: B.**

- **A.** Il valore è in **Mbit/s**, non in Gbit/s: `10` vorrebbe dire 10 Mbit/s.
- **B.** Corretta: 10 Gbit/s = 10 × 1000 Mbit/s = **10 000** Mbit/s.
- **C.** Sarebbero 10 000 000 Mbit/s, cioè 10 Tbit/s: hai usato i kbit/s (e IOS rifiuterebbe il valore: il massimo è 4294967).
- **D.** Hai diviso per 8: confusione fra bit e byte.

Rileggi [6.3 in L06](L06_velocita_e_misure.md#l06_3).

---

<a id="l39_k"></a>
## 39.14 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L39-01 | OSPF è distance vector o link-state? AD? | Link-state; AD 110 |
| K-L39-02 | Hello e dead interval predefiniti su Ethernet? | 10 s e 40 s |
| K-L39-03 | A quale indirizzo vanno gli Hello OSPFv2? Che protocollo IP? | `224.0.0.5`; protocollo IP 89 |
| K-L39-04 | Che cos'è l'LSDB? | La mappa formata da tutti gli LSA; identica su tutti i router dell'area |
| K-L39-05 | LSA tipo 1 e tipo 2? | Tipo 1 Router LSA (ogni router); tipo 2 Network LSA (il DR, su reti condivise) |
| K-L39-06 | Formula del costo e riferimento predefinito? | Riferimento ÷ banda, intero, minimo 1; 100 Mbit/s |
| K-L39-07 | Perché Fa e Gi costano uguale per impostazione predefinita? | 100 ÷ 100 = 1 e 100 ÷ 1000 → minimo 1 |
| K-L39-08 | Ordine di scelta del router ID? | `router-id`; loopback attiva più alta; interfaccia attiva più alta |
| K-L39-09 | `network 10.0.13.0 0.0.0.3 area 0` che cosa fa? | Attiva OSPF in area 0 sulle interfacce con indirizzo da `10.0.13.0` a `10.0.13.3` |
| K-L39-10 | `passive-interface` e `default-information originate`? | Niente Hello ma rete annunciata; annuncia in OSPF la default che il router ha già (`O*E2`) |

---

<a id="l39_f"></a>
## Fonti della lezione

- J. Moy, *OSPF Version 2*, RFC 2328, 1998: Hello, stati dei vicini, LSA di tipo 1 e 2, flooding, LSRefreshTime di 30 minuti, calcolo SPF.
- E. W. Dijkstra, *A note on two problems in connexion with graphs*, Numerische Mathematik 1, 1959 (l'algoritmo del percorso più corto).
- IANA, *Protocol Numbers* (OSPF = 89) e *IPv4 Multicast Address Space Registry* (`224.0.0.5` AllSPFRouters, `224.0.0.6` AllDRouters).
- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, capitolo OSPF, e, per `maximum-paths`, *IP Routing Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*: `router ospf`, `network … area`, `ip ospf … area`, `passive-interface`, `auto-cost reference-bandwidth` (predefinito 100 Mbit/s), `default-information originate`, selezione del router ID, `maximum-paths` (predefinito 4).
- Cisco, *Cisco IOS IP Routing: OSPF Command Reference*: formato di `show ip ospf neighbor` e `show ip ospf interface brief`; *Protocol-Independent Command Reference*: formato di `show ip protocols`.
- W. Odom, *CCNA 200-301 Official Cert Guide, Volume 1*, 2ª edizione, Cisco Press, estratto *Implementing OSPFv2 Using Interface Subcommands* (`show ip protocols` con OSPF acceso sulle interfacce): <https://www.ciscopress.com/articles/article.asp?p=3197438&seqNum=4>.
- Cisco Networking Academy, *Lab 11.6.1: Basic OSPF Configuration Lab*, 2007 (testo dei messaggi per il router ID e per la banda di riferimento, conferma di `clear ip ospf process`): <https://community.cisco.com/legacyfs/online/legacy/8/9/9/68998-OSPF%20Lab11-1.pdf>.
- Cisco Networking Academy, attività *Packet Tracer*: 2.2.13 *Point-to-Point Single-Area OSPFv2 Configuration* (OSPF acceso sull'interfaccia), 2.7.1 *Single-Area OSPFv2 Configuration* (riferimento, costo scritto a mano), 2.4.11 *Modify Single-Area OSPFv2* (`bandwidth` su seriale). Copie dell'Università di Radford: <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/2.2.13%20Packet%20Tracer%20-%20Point-to-Point%20Single-Area%20OSPFv2%20Configuration.docx>, <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/2.7.1%20Packet%20Tracer%20-%20Single-Area%20OSPFv2%20Configuration.docx>, <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/2.4.11%20Packet%20Tracer%20-%20Modify%20Single-Area%20OSPFv2.docx>.
- Cisco, programma ufficiale dell'esame 200-301 v2.0, punti 3.3.a e 3.3.d.

Gli output sono ricostruiti sulla configurazione mostrata, abbreviati con `…`; l'ordine delle righe, i tempi e i ruoli DR/BDR cambiano da prova a prova. L'azienda delle quattro sedi di CT-L39-01 è inventata.

---

[← Lezione 38 · Route statiche IPv6](L38_statiche_ipv6.md) · [Indice](../README.md#indice) · [Lezione 40 · OSPFv2: punto-punto e broadcast →](L40_ospf_reti.md)
