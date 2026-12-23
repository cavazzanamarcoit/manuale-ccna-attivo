<a id="L33"></a>
# Lezione 33 · CDP e LLDP

*Parte IV · Le mani sugli apparati*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza, laboratorio compreso. La pausa naturale è dopo il paragrafo 33.4. |
| **Ti serve** | Quaderno e matita: disegnerai uno schema. Per il paragrafo 33.7, Packet Tracer e il file `L32_etherchannel.pkt`. |
| **Prima di questa lezione** | [L29 Collegare il bordo della rete](L29_bordo_rete.md) (tipi di porte, telefoni, porte parcheggiate). Torna utile anche [L32](L32_etherchannel.md) per il port-channel. |
| **Esame CCNA v2.0** | 2.3: verificare che la documentazione della rete sia corretta usando CDP e LLDP. |

**Alla fine di questa lezione saprai:**

1. spiegare come due apparati vicini si **presentano** con **CDP** (Cisco) e **LLDP** (standard), e confrontarne tempi e impostazioni predefinite;
2. leggere `show cdp neighbors`, `show cdp neighbors detail` e `show lldp neighbors`, senza confondere la porta **locale** con quella del **vicino**;
3. attivare LLDP e spegnere i due protocolli dove serve, per tutto l'apparato o per una sola porta;
4. **confrontare uno schema con la realtà**, trovare le differenze e correggere il documento;
5. dire che cosa rivelano CDP e LLDP a chi ascolta, e dove conviene spegnerli.

---

<a id="L33_1"></a>
## 33.1 Il caso di oggi: lo schema che mente

*Caso inventato.* L'Albergo Belvedere ha tre switch Cisco: `SW-CENTRALE` al piano terra, `SW-PIANO1` e `SW-PIANO2` ai piani. Nell'armadio di rete è appeso uno schema, firmato da un tecnico che non lavora più lì. Dice così:

<a id="T-L33-01"></a>
**Tabella 33.1 · T-L33-01** · i collegamenti secondo lo schema appeso

| Da | Porta | A | Porta |
| --- | --- | --- | --- |
| SW-CENTRALE | Gi0/1 | SW-PIANO1 | Gi0/1 |
| SW-CENTRALE | Gi0/2 | SW-PIANO2 | Gi0/1 |
| SW-CENTRALE | Fa0/24 | router `R-ALBERGO` | Gi0/0/1 |
| SW-CENTRALE | Fa0/10 | access point della hall | — |

Una stella ordinata: ogni piano ha il suo cavo verso il piano terra. Alle tre di notte il tecnico di turno riavvia `SW-PIANO1` per un aggiornamento, dopo aver avvisato gli ospiti del primo piano. Si spegne anche la rete del **secondo**.

> «Secondo lo schema non è possibile», dice il direttore.

Se il fatto contraddice lo schema, è lo schema che sbaglia. Gli armadi sono chiusi a chiave, i cavi spariscono nei muri e nessuno ha voglia di seguirli a mano. Per fortuna non serve: gli apparati sanno già chi hanno accanto, e basta chiederglielo.

<a id="L33_P"></a>
### Prova a indovinare

<a id="P-L33-01"></a>
**Prova a indovinare · P-L33-01** · *previsione*

Su `SW-CENTRALE` chiedi l'elenco dei vicini. Chi ti aspetti che compaia?

- **A.** Tutti gli apparati dell'albergo, anche quelli dietro altri switch.
- **B.** Solo gli apparati collegati direttamente a uno dei suoi cavi.
- **C.** Solo quelli a cui lo switch riesce a fare ping.
- **D.** Tutti i PC degli ospiti.

<a id="P-L33-02"></a>
**Prova a indovinare · P-L33-02** · *previsione*

Su una porta è collegato uno switch di un'altra marca, acceso e funzionante. `show cdp neighbors` non lo mostra. Qual è la spiegazione più probabile?

- **A.** Lo switch è in una VLAN diversa.
- **B.** Gli manca l'indirizzo IP di gestione.
- **C.** Non parla CDP, che è un protocollo di Cisco.
- **D.** La porta è in *discarding* per lo Spanning Tree.

Le risposte arriveranno nei paragrafi 33.2 e 33.4.

<a id="L33_R"></a>
### Cosa ti serve già sapere

<a id="R-L33-01"></a>
**Controllo lampo · R-L33-01**

Come fa un telefono IP a sapere qual è la VLAN voce, se nessuno gliel'ha configurata?

<details>
<summary>Riscontro</summary>

Glielo dice lo **switch**, con CDP (telefoni Cisco) o con LLDP-MED (gli altri). Oggi vedi da vicino quei due protocolli. Rileggi [29.4 in L29](L29_bordo_rete.md#L29_4).

</details>

<a id="R-L33-02"></a>
**Controllo lampo · R-L33-02**

Un frame multicast, per uno switch senza funzioni particolari, dove va?

<details>
<summary>Riscontro</summary>

Viene **inondato** come un broadcast, su tutte le porte della VLAN tranne quella di ingresso. Alcuni indirizzi multicast, però, sono riservati ai protocolli fra apparati, e lo switch che li conosce li **legge** e non li inoltra: è ciò che succede con le BPDU di L30, e oggi con CDP e LLDP. Rileggi [11.4 in L11](L11_ethernet_frame_mac.md#L11_4).

</details>

---

<a id="L33_2"></a>
## 33.2 Vicini che si presentano

**CDP** (*Cisco Discovery Protocol*) è un protocollo di livello 2 **di proprietà di Cisco**. L'idea è quella di un condominio educato: ogni tanto ciascuno suona al vicino di porta e si presenta. Un apparato con CDP attivo manda da ogni porta accesa, ogni **60 secondi**, un piccolo annuncio: come mi chiamo, che modello sono, da quale porta ti sto parlando, che indirizzo ho. Chi lo riceve lo scrive in una tabella e lo tiene per **180 secondi** (*holdtime*, tempo di conservazione). Se entro quel tempo non arriva un altro annuncio, la riga sparisce.

Tre conseguenze, tutte utili:

- **Si vedono solo i vicini diretti.** L'annuncio va a un indirizzo multicast riservato, `0100.0ccc.cccc`; un apparato Cisco con CDP attivo lo legge e **non lo inoltra**. Per sapere chi c'è dopo il vicino, bisogna andare sul vicino e chiederlo a lui.
- **Non serve l'IP.** CDP viaggia direttamente nei frame, sotto il livello 3. Funziona anche se gli indirizzi sono sbagliati o mancano: basta che il collegamento sia acceso.
- **Funziona anche sulle porte bloccate da STP.** Una porta `Altn BLK` scarta i frame degli utenti, ma continua a trattare le BPDU e gli annunci CDP.

Ecco la risposta a **P-L33-01**: è la **B**. CDP non attraversa gli apparati Cisco, quindi non può elencare tutto l'albergo (**A**). Il ping non c'entra (**C**): un vicino compare anche senza IP. E i PC (**D**) di solito non parlano CDP.

**LLDP** (*Link Layer Discovery Protocol*) fa lo stesso mestiere, ma è uno **standard**, IEEE 802.1AB: lo parlano switch, access point, telefoni e server di quasi tutte le marche. Annuncia ogni **30 secondi**, con un tempo di conservazione di **120 secondi**, verso il multicast `0180.c200.000e`. Le informazioni viaggiano in piccoli blocchi «tipo, lunghezza, valore», i **TLV** (*Type, Length, Value*). Un'estensione, **LLDP-MED** (*Media Endpoint Discovery*), aggiunge ciò che serve ai telefoni: la VLAN voce e i dettagli del PoE.

<a id="T-L33-02"></a>
**Tabella 33.2 · T-L33-02** · CDP e LLDP a confronto

| | CDP | LLDP |
| --- | --- | --- |
| Chi lo definisce | Cisco | IEEE 802.1AB |
| Funziona con | apparati Cisco (e pochi altri) | apparati di tutte le marche |
| Annuncio ogni | 60 s | 30 s |
| Tempo di conservazione | 180 s | 120 s |
| Multicast di destinazione | `0100.0ccc.cccc` | `0180.c200.000e` |
| Sugli switch Cisco, di solito | **acceso** | **spento** |
| Accendere e spegnere, tutto l'apparato | `cdp run` · `no cdp run` | `lldp run` · `no lldp run` |
| Per una porta | `cdp enable` · `no cdp enable` | `lldp transmit` e `lldp receive` (con `no` per spegnere) |

I valori sono quelli predefiniti degli switch Catalyst; su altri modelli e versioni controlla con `show cdp` e `show lldp`. I due protocolli possono stare accesi insieme. C'è un'eccezione: sulle porte PoE dove la potenza si negozia con CDP, Cisco chiede di spegnere LLDP, o almeno la sua parte sulla potenza (`no lldp tlv-select power-management`).

<a id="F-L33-01"></a>
**Figura 33.1**

![Tre switch collegati in fila si scambiano annunci CDP. Ogni annuncio si ferma al primo apparato che lo riceve. Lo switch centrale conosce quindi solo quello del primo piano, e quello del primo piano conosce sia il centrale sia quello del secondo. Se un vicino tace, dopo 180 secondi senza annunci la sua riga viene cancellata.](../figure/L33/F-L33-01.svg)

Ogni switch si presenta solo a chi sta all'altro capo del cavo: l'annuncio non va oltre.

<a id="Q-L33-01"></a>
**Ferma e prova · Q-L33-01** · *scelta multipla (più risposte giuste)*

Quali affermazioni sono vere? Seleziona tutte le risposte corrette.

- **A.** LLDP è adatto a una rete con switch di marche diverse.
- **B.** CDP mostra un vicino solo se gli indirizzi IP dei due sono nella stessa rete.
- **C.** Un vicino che ha smesso di annunciarsi può restare nella tabella CDP ancora per qualche minuto.
- **D.** CDP e LLDP non possono essere accesi insieme.
- **E.** Con i valori predefiniti, LLDP annuncia più spesso di CDP.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta: è uno standard.
- **B.** CDP lavora al livello 2: degli indirizzi IP non ha bisogno.
- **C.** Corretta: se il vicino smette di annunciarsi mentre la porta resta accesa, la riga dura fino allo scadere dell'holdtime, al massimo 180 secondi.
- **D.** Possono convivere, ed è comune tenerli accesi tutti e due.
- **E.** Corretta: ogni 30 secondi contro 60.

</details>

---

<a id="L33_3"></a>
## 33.3 Leggere i vicini

Prima di affrontare l'albergo, facciamo pratica dove conosciamo la risposta: il banco di prova dell'Officina Rossi. Su `SW1-UFFICIO` (estratto: telefoni e altri dispositivi sono omessi):

```
SW1-UFFICIO# show cdp neighbors
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone,
                  D - Remote, C - CVTA, M - Two-port Mac Relay

Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW2-MAGAZZINO    Gig 0/1           163              S I   WS-C2960- Gig 0/1
SW2-MAGAZZINO    Gig 0/2           163              S I   WS-C2960- Gig 0/2
SW3-OFFICINA     Fas 0/23          137              S I   WS-C2960- Gig 0/1
```

<a id="T-L33-03"></a>
**Tabella 33.3 · T-L33-03** · le colonne di `show cdp neighbors`

| Colonna | Significato |
| --- | --- |
| **Device ID** | il nome del **vicino** (il suo `hostname`) |
| **Local Intrfce** | la porta di **questo** apparato, quello su cui stai scrivendo |
| **Holdtme** | quanti secondi mancano alla scadenza della riga |
| **Capability** | che tipo di apparato è: `S` switch, `R` router, `P` telefono, `I` conosce IGMP, un protocollo del multicast |
| **Platform** | il modello, spesso tagliato |
| **Port ID** | la porta **del vicino**, all'altro capo del cavo |

La terza riga si legge così: «dalla **mia** `Fa0/23` parte un cavo che arriva alla `Gi0/1` di `SW3-OFFICINA`». È esattamente il collegamento che hai fatto in L30.

Guarda anche le prime due righe: SW2 compare **due volte**, una per cavo, e non c'è traccia di `Port-channel1`. CDP parla su ogni **porta fisica**. È un pregio: il canale di L32 ti dice che il collegamento logico è sano, CDP ti dice dove va ogni singolo cavo.

> **Errore tipico · Scambiare le due porte.** *Local Intrfce* è la tua, *Port ID* è la sua. Nell'output sono lontane, ai due lati del nome del modello, e all'esame un'opzione sbagliata le scambia quasi sempre. Leggi la riga come una frase: «dalla **mia** porta… alla **sua** porta…».

**I dettagli.** Con `detail` ottieni un blocco per ogni vicino; si può chiedere anche per una sola porta:

```
SW1-UFFICIO# show cdp neighbors gigabitEthernet 0/1 detail
-------------------------
Device ID: SW2-MAGAZZINO
Entry address(es):
  IP address: 192.168.10.227
Platform: cisco WS-C2960-24TT-L,  Capabilities: Switch IGMP
Interface: GigabitEthernet0/1,  Port ID (outgoing port): GigabitEthernet0/1
Holdtime : 148 sec

Version :
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
…
Native VLAN: 999
Duplex: full
…
```

Le novità sono preziose: l'**indirizzo IP** di gestione del vicino (con cui puoi entrarci in SSH e continuare l'esplorazione), il **modello** completo, la **versione** del software, la **VLAN nativa** e il **duplex**. Le ultime due spiegano due vecchie conoscenze: i messaggi `NATIVE_VLAN_MISMATCH` (L28) e `DUPLEX_MISMATCH` (L26) nascono proprio da qui, perché ogni switch confronta i valori ricevuti con i propri.

> **Sotto il cofano · Il nome con il cognome.** Su alcuni apparati il *Device ID* comprende anche un nome di dominio, come quello che in L25 serviva per SSH: per esempio `SW2-MAGAZZINO.officinarossi.example`. È lungo, e il resto della riga può andare a capo. Non è un altro apparato: è lo stesso, con il cognome.

<a id="Q-L33-02"></a>
**Ferma e prova · Q-L33-02** · *lettura di un output*

Sei su `SW3-OFFICINA`:

```
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW1-UFFICIO      Gig 0/1           155              S I   WS-C2960- Fas 0/23
SW2-MAGAZZINO    Gig 0/2           121              S I   WS-C2960- Fas 0/23
```

1. Da quale porta di SW3 parte il cavo verso SW2? A quale porta di SW2 arriva?
2. La `Gi0/2` di SW3 è `Altn BLK` (L31). È strano che SW2 compaia?

<details>
<summary>Riscontro</summary>

1. Parte dalla **`Gi0/2`** di SW3 (*Local Intrfce*) e arriva alla **`Fa0/23`** di SW2 (*Port ID*).
2. No. La porta scarta i frame degli utenti, ma continua a ricevere gli annunci CDP. È comodo: puoi controllare dove va un cavo di riserva **senza** aspettare il giorno in cui serve.

</details>

---

<a id="L33_4"></a>
## 33.4 Lo schema dell'albergo, messo alla prova

Torniamo al Belvedere. Il metodo è sempre lo stesso: **un apparato alla volta, un collegamento alla volta**, con lo schema in una mano e l'output nell'altra.

<a id="ES-L33-01"></a>
**Esempio svolto · ES-L33-01** · primo controllo, da `SW-CENTRALE`

```
SW-CENTRALE# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-PIANO1        Gig 0/1           149              S I   WS-C2960- Gig 0/1
R-ALBERGO        Fas 0/24          172             R S I  ISR4331/K Gig 0/0/1
```

| Riga dello schema | Che cosa dice CDP | Esito |
| --- | --- | --- |
| `Gi0/1` → SW-PIANO1 `Gi0/1` | identico | **confermata** |
| `Gi0/2` → SW-PIANO2 `Gi0/1` | nessun vicino CDP sulla `Gi0/2` | **senza riscontro**, da chiarire |
| `Fa0/24` → R-ALBERGO `Gi0/0/1` | identico | **confermata** |
| `Fa0/10` → access point | nessun vicino | da chiarire: l'access point è di un'altra marca |

`SW-PIANO2` non compare. Forse non è collegato al centrale, forse ha CDP spento: da qui non possiamo saperlo. Bisogna spostarsi sul vicino.

**Il ragionamento in breve:** una riga confermata si spunta; una riga senza riscontro è una domanda, non ancora una risposta.

<a id="CG-L33-01"></a>
**Caso guidato · CG-L33-01** · secondo controllo, da `SW-PIANO1`

`show cdp neighbors detail` ti ha dato l'indirizzo di `SW-PIANO1`. Ci entri in SSH:

```
SW-PIANO1# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-CENTRALE      Gig 0/1           158              S I   WS-C2960- Gig 0/1
SW-PIANO2        Gig 0/2           133              S I   WS-C2960- Gig 0/1
```

Completa.

1. `SW-PIANO2` è collegato alla porta **____** di **____**, e vi arriva dalla sua porta **____**.
2. I tre switch non formano una stella, ma una **____**.
3. Quando `SW-PIANO1` si riavvia, il secondo piano **____**, perché **____**.

<details>
<summary>Riscontro</summary>

1. Porta **`Gi0/2`** di **`SW-PIANO1`**; `SW-PIANO2` vi arriva dalla sua **`Gi0/1`**.
2. Una **fila** (catena): centrale → primo piano → secondo piano.
3. **Resta isolato**, perché la sua unica strada verso il resto della rete passa da `SW-PIANO1`. Ecco spiegata la notte del riavvio.

Ora la riga dello schema `Gi0/2` → SW-PIANO2 `Gi0/1` è **smentita**: la `Gi0/1` di SW-PIANO2 è collegata a SW-PIANO1, non al centrale.

</details>

**E la `Gi0/2` del centrale?** `show interfaces status` (L26) la dà `connected`: un cavo c'è, e dall'altra parte c'è qualcosa di acceso. Ma che cosa? Ecco la risposta a **P-L33-02**: è la **C**. Se un vicino è acceso e CDP non lo vede, per prima cosa sospetta che **non parli CDP**. La VLAN (**A**) e l'indirizzo IP (**B**) non contano, perché CDP lavora a livello 2 e fra vicini diretti. Lo Spanning Tree (**D**) non ferma questi annunci. L'altra possibilità è che dall'altra parte CDP ci sia ma qualcuno l'abbia spento.

Serve la lingua comune: **LLDP**. Sugli switch Cisco di solito è spento, e lo switch lo dice:

```
SW-CENTRALE# show lldp neighbors
% LLDP is not enabled

SW-CENTRALE# configure terminal
SW-CENTRALE(config)# lldp run
SW-CENTRALE(config)# end
```

Mezzo minuto dopo, il tempo di ricevere un annuncio:

```
SW-CENTRALE# show lldp neighbors
Capability codes:
    (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
    (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other

Device ID           Local Intf     Hold-time  Capability      Port ID
SW-BAR              Gi0/2          120        B               24
AP-HALL             Fa0/10         120        B,W             eth0

Total entries displayed: 2
```

Le colonne sono quasi le stesse: *Local Intf* è la **tua** porta, *Port ID* quella **del vicino**, scritta come la scrive lui (qui `24` ed `eth0`, perché non sono apparati Cisco). *Capability* usa lettere diverse: uno switch è **`B`**, *bridge*, non `S`, che in LLDP vuol dire *station*, un dispositivo finale.

L'access point c'è, dove lo schema diceva. E sulla `Gi0/2` c'è uno switch che **nessuno ha mai disegnato**: `SW-BAR`. Il direttore ricorda: due anni prima una ditta aveva sistemato la cassa del bar e «gli serviva un cavo». Ha preso quello del secondo piano, che è stato ricollegato al primo piano senza dirlo a nessuno.

Gli altri switch dell'albergo non compaiono in LLDP perché lì `lldp run` non è ancora stato dato: **ogni apparato annuncia solo con i protocolli che ha accesi**.

<a id="F-L33-02"></a>
**Figura 33.2**

![Confronto fra schema e realtà. Nello schema lo switch centrale è collegato direttamente agli switch del primo e del secondo piano. Nella realtà il secondo piano è collegato al primo, e sulla porta Gi0/2 del centrale si trova uno switch del bar di un'altra marca, assente dallo schema. Router, access point e collegamento con il primo piano sono confermati.](../figure/L33/F-L33-02.svg)

Lo schema appeso e la rete vera: un collegamento inesistente, uno switch mai disegnato e una fila al posto della stella.

<a id="Q-L33-03"></a>
**Ferma e prova · Q-L33-03** · *scelta singola*

Hai dato `lldp run` su `SW-CENTRALE` e vedi `SW-BAR`, ma non `SW-PIANO1`, che invece compare in CDP. Perché?

- **A.** LLDP non funziona fra due apparati Cisco.
- **B.** La riga di CDP occupa il posto di quella di LLDP.
- **C.** Il trunk verso `SW-PIANO1` non ammette la VLAN di LLDP.
- **D.** Su `SW-PIANO1` LLDP è ancora spento.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** È uno standard: funziona fra qualunque coppia di apparati che lo abbiano acceso.
- **B.** Le due tabelle sono separate.
- **C.** LLDP non viaggia in una VLAN degli utenti: sta direttamente sul collegamento.
- **D.** Corretta: per comparire, il vicino deve **mandare** annunci. Basta `lldp run` anche là.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: che differenza c'è fra *Local Intrfce* e *Port ID*? Perché `SW-BAR` si vedeva solo con LLDP?

---

<a id="L33_5"></a>
## 33.5 Dal sospetto allo schema corretto

Validare uno schema non vuol dire dare un'occhiata a un output. Vuol dire passare **ogni riga** e scrivere un esito.

<a id="T-L33-04"></a>
**Tabella 33.4 · T-L33-04** · il metodo, in cinque passi

| Passo | Che cosa fai | Con che cosa |
| --- | --- | --- |
| 1 | Parti da un apparato noto e accendi ciò che manca | `show cdp`, `show lldp`, `lldp run` |
| 2 | Elenca i vicini e confronta **porta per porta** con lo schema | `show cdp neighbors`, `show lldp neighbors` |
| 3 | Cerca le porte accese **senza** vicini dichiarati | `show interfaces status`, `show mac address-table` |
| 4 | Spostati sul vicino e ripeti, finché non ci sono apparati nuovi | indirizzo dal `detail`, poi SSH |
| 5 | Correggi il documento: data, chi ha verificato, che cosa è cambiato | lo schema, la tabella dei collegamenti, le `description` |

Il passo 3 è quello che si dimentica. Un vicino che non compare **non** dimostra che non ci sia niente: un PC, uno switch non gestito o un apparato con CDP e LLDP spenti sono muti. Ma la tabella MAC (L12) li tradisce: molti indirizzi su una porta che dovrebbe avere un solo PC vogliono dire che dietro c'è uno switch.

> **Nel mondo reale · Due vicini su una porta sola.** A volte `show cdp neighbors` mostra **due** apparati sulla stessa *Local Intrfce*. Un cavo ha due capi, quindi in mezzo c'è qualcosa: di solito un piccolo switch di un'altra marca, che non conosce il multicast di CDP e lo inonda come un frame qualunque. È un altro modo per scoprire un apparato che nello schema non c'è.

E all'Officina Rossi? Dopo L32 il tecnico ti chiede la tabella dei collegamenti, e stavolta la compili **dagli output**, non a memoria:

| Da | Porta | A | Porta | Note |
| --- | --- | --- | --- | --- |
| SW1-UFFICIO | Gi0/1 | SW2-MAGAZZINO | Gi0/1 | Po1, LACP |
| SW1-UFFICIO | Gi0/2 | SW2-MAGAZZINO | Gi0/2 | Po1, LACP |
| SW1-UFFICIO | Fa0/23 | SW3-OFFICINA | Gi0/1 | trunk |
| SW2-MAGAZZINO | Fa0/23 | SW3-OFFICINA | Gi0/2 | trunk, di riserva (STP) |

Marta la appende nell'armadio. In fondo c'è la data.

<a id="Q-L33-04"></a>
**Ferma e prova · Q-L33-04** · *scelta singola*

Nello schema la porta `Fa0/8` è «PC della reception». Né CDP né LLDP mostrano vicini, ma la tabella MAC ha **nove** indirizzi su quella porta. Che cosa scrivi?

- **A.** «Confermato»: nessun vicino vuol dire un PC.
- **B.** «Da verificare sul posto»: dietro c'è probabilmente uno switch non gestito.
- **C.** «Porta guasta»: un PC ha un solo indirizzo MAC.
- **D.** «Anello»: nove indirizzi indicano una tempesta.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Un vicino muto può essere molte cose, e qui la tabella MAC contraddice il «PC».
- **B.** Corretta: uno switch non gestito non si annuncia, ma lascia passare i MAC di tutti quelli che ha dietro.
- **C.** La porta funziona: ha imparato nove mittenti.
- **D.** In un anello lo stesso MAC **salta** fra porte diverse (L30); qui nove MAC stanno fermi su una.

</details>

---

<a id="L33_6"></a>
## 33.6 Quanto è bene far sapere

Rileggi l'output di `detail` con gli occhi di un estraneo: nome, modello, versione esatta del software, indirizzo di gestione, VLAN nativa. Viaggia **in chiaro**, senza autenticazione, da ogni porta accesa. Chi collega un portatile a una presa e ascolta per un minuto sa già quale apparato ha davanti, e può cercare le vulnerabilità note di quella versione (L53).

C'è anche il rischio inverso: chiunque può **mandare** annunci falsi. Uno schema ricavato da CDP vale quanto la fiducia che hai negli apparati collegati.

La regola è di buon senso: **accesi fra i tuoi apparati, spenti verso chi non controlli**.

| Porta | CDP e LLDP | Perché |
| --- | --- | --- |
| Fra i tuoi switch, router e access point | accesi | servono a te, per lavorare e per la documentazione |
| Telefoni IP | accesi (CDP o LLDP, secondo la marca) | il telefono ne ha bisogno per la VLAN voce (L29) |
| Dispositivi PoE che negoziano la potenza | accesi, se serve alla negoziazione | alcuni access point lo richiedono (L29, L50) |
| Verso Internet o un altro ente | **spenti** | informazioni interne a un estraneo |
| Prese pubbliche, ospiti, cavi che escono dall'edificio | **spenti** | chiunque può collegarsi |

All'officina il caso chiaro sono le telecamere del parcheggio: i cavi escono dal muro, e chi ne stacca una trova una presa di rete. Il tecnico ti fa spegnere gli annunci sulle loro porte:

```
SW1-UFFICIO(config)# interface range fastEthernet 0/17 - 20
SW1-UFFICIO(config-if-range)# no cdp enable
SW1-UFFICIO(config-if-range)# no lldp transmit
SW1-UFFICIO(config-if-range)# no lldp receive
SW1-UFFICIO(config-if-range)# end
```

LLDP ha **due** interruttori per porta, trasmettere e ricevere: si può ascoltare senza farsi sentire. CDP ne ha uno solo. Le telecamere sono di classe 3 e prendono la potenza dalla classe, senza negoziarla: spegnere gli annunci non le disturba. Le porte dei telefoni, invece, restano come sono.

> **Errore tipico · Spegnere tutto per sicurezza.** `no cdp run` e `no lldp run` sull'intero switch sembrano la scelta prudente. Il giorno dopo i telefoni non trovano la VLAN voce, gli access point più esigenti non ricevono tutta la potenza, e chi deve cercare un guasto lavora alla cieca. Si spegne **per porta**, dove serve.

> **All'esame.** L'obiettivo 2.3 chiede di verificare la documentazione. Aspettati uno schema e un output, con la domanda «quale collegamento è sbagliato?». Confronta quattro cose per ogni riga: nome del vicino, porta locale, porta remota, tipo di apparato.

<a id="Q-L33-05"></a>
**Ferma e prova · Q-L33-05** · *abbinamento*

Abbina l'obiettivo al comando.

| Obiettivo | Comando |
| --- | --- |
| 1. Accendere LLDP su tutto lo switch | a. `no cdp enable` |
| 2. Spegnere CDP su una porta sola | b. `show cdp neighbors detail` |
| 3. Spegnere CDP su tutto lo switch | c. `lldp run` |
| 4. Trovare l'indirizzo IP di un vicino Cisco | d. `no cdp run` |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–d, 4–b.** Il trucco: `run` è globale, `enable` è della porta.

</details>

---

<a id="L33_7"></a>
## 33.7 CDP e LLDP nel laboratorio

<a id="A-L33-01"></a>
**Attività · A-L33-01** · la tabella dei collegamenti del banco di prova

Apri `L32_etherchannel.pkt`.

1. **I tempi.** Su SW1: `show cdp`. Ogni quanti secondi annuncia? Per quanto tempo valgono gli annunci?
2. **I vicini.** `show cdp neighbors` su SW1, SW2 e SW3. Per ogni riga scrivi la frase «dalla mia… alla sua…».
3. **La tabella.** Compila la tabella dei collegamenti **solo** dagli output e confrontala con quella di 33.5. Ogni collegamento deve comparire due volte, visto dai due capi.
4. **I dettagli.** Su SW1: `show cdp neighbors detail`. Trova l'indirizzo di gestione di SW2 e di SW3.
5. **LLDP.** `show lldp neighbors` su SW1; poi `lldp run` solo su SW1 e, dopo un minuto, ripeti. Ora `lldp run` anche su SW2 e SW3, e ripeti ancora.
6. **Una porta muta.** Su SW1, `interface fastEthernet0/23`, `no cdp enable`. Aspetta tre minuti (o *Fast Forward Time*): che cosa vede SW3? E SW1? Alla fine rimetti `cdp enable`.
7. **Salva** come `L33_vicini.pkt`.

<details>
<summary>Che cosa aspettarsi</summary>

1. Annunci ogni 60 secondi, validi 180.
2. SW1 vede SW2 due volte (`Gi0/1` e `Gi0/2`) e SW3 una volta; SW3 vede SW1 e SW2, anche se la sua `Gi0/2` è bloccata da STP. Su SW1 può comparire anche il telefono di L29. In Packet Tracer la colonna *Platform* può essere più corta che su un apparato vero, per esempio solo `2960`.
3. Quattro collegamenti, otto righe di output in tutto.
4. `192.168.10.227` per SW2 e `192.168.10.228` per SW3, se hai configurato la `Vlan99` con i suoi indirizzi.
5. Prima volta: LLDP non è attivo. Con LLDP acceso solo su SW1, nessuno switch: gli altri ancora non annunciano. Con tutti e tre accesi compaiono anche gli switch vicini. In Packet Tracer possono mancare alcuni campi di `show lldp neighbors detail`, come l'indirizzo di gestione.
6. Scaduto l'holdtime, la riga di SW1 sparisce da SW3. E sparisce anche quella di SW3 da SW1: `no cdp enable` fa smettere alla porta sia di mandare sia di ricevere. Il collegamento, intanto, funziona come prima.

</details>

<a id="A-L33-02"></a>
**Attività · A-L33-02** · variante senza istruzioni: lo schema di qualcun altro

Questa riesce meglio in due. Uno prepara una copia del file (`L33_bugia.pkt`) spostando **un** cavo fra switch su un'altra porta (configurata come trunk) e aggiungendo un quarto switch da qualche parte. L'altro riceve la tabella di 33.5 e deve trovare tutte le differenze **senza guardare i cavi nell'area di lavoro**, solo dalla riga di comando. Se sei solo, fai le modifiche oggi e la caccia fra una settimana.

<details>
<summary>Che cosa aspettarsi</summary>

Il cavo spostato si vede subito: cambiano *Local Intrfce* o *Port ID* di una riga. Il quarto switch compare come vicino di uno dei tre, con il nome predefinito `Switch` se nessuno l'ha cambiato. Se non compare, la porta a cui è collegato è parcheggiata e spenta (L29), oppure è in err-disabled per BPDU Guard (L31): `show interfaces status` te lo dice. Una buona consegna è la tabella corretta, con la data e, per ogni differenza, l'output che la prova.

</details>

<a id="CT-L33-01"></a>
**Caso tuo · CT-L33-01** · ricostruisci lo schema

*Caso inventato.* Di una piccola cooperativa non esiste nessuno schema. Hai accesso a due switch soltanto:

```
SW-A# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-B             Gig 0/1           140              S I   WS-C2960- Gig 0/2
SW-C             Gig 0/2           166              S I   WS-C2960- Gig 0/1
R-COOP           Fas 0/24          129             R S I  ISR4331/K Gig 0/0/1
```

```
SW-B# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-A             Gig 0/2           151              S I   WS-C2960- Gig 0/1
SW-D             Fas 0/20          174              S I   WS-C2960- Gig 0/1
```

1. Disegna lo schema, con le porte.
2. Quanti collegamenti hai trovato? Quale hai visto da entrambi i capi?
3. Su quali apparati devi ancora entrare prima di dire che lo schema è completo? Perché?
4. Puoi già escludere un anello?

<details>
<summary>Soluzione</summary>

1. `SW-A` `Gi0/1` – `SW-B` `Gi0/2`; `SW-A` `Gi0/2` – `SW-C` `Gi0/1`; `SW-A` `Fa0/24` – `R-COOP` `Gi0/0/1`; `SW-B` `Fa0/20` – `SW-D` `Gi0/1`.
2. **Quattro** collegamenti. Solo **SW-A–SW-B** è visto da tutti e due i capi: le altre tre righe, per ora, hanno un testimone solo.
3. Su **SW-C**, **SW-D** e **R-COOP**: ognuno può avere altri vicini che SW-A e SW-B non vedono, perché CDP mostra solo i collegamenti diretti. E su tutti serve anche un giro con LLDP e con `show interfaces status`, per i vicini che non parlano CDP.
4. **No.** Un cavo fra SW-C e SW-D chiuderebbe un anello, e da SW-A e SW-B non si vedrebbe. Lo scopri solo entrando in uno dei due.

Una buona risposta separa ciò che hai **visto** da ciò che **supponi**.

</details>

---

<a id="L33_8"></a>
## 33.8 Spiegalo con parole tue

<a id="E-L33-01"></a>
**Spiegalo con parole tue · E-L33-01** · *risposta aperta*

Scrivi al direttore dell'albergo, in 5–7 righe: perché si è spento anche il secondo piano, come l'avete scoperto senza aprire i muri, e che cosa proponi. Usa le parole schema, vicino e collegamento.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che lo **schema** non corrisponde alla realtà, e dove;
- spiega che ogni apparato conosce il proprio **vicino** e la porta a cui è attaccato;
- propone un'azione: schema corretto e datato, e un **collegamento** diretto per il secondo piano.

**Esempio:** «Lo schema appeso nell'armadio dice che il secondo piano è collegato al piano terra, ma non è più così: il suo cavo è stato usato per il bar, e il secondo piano ora passa dal primo. Per questo, riavviando il primo, si sono spenti tutti e due. Lo abbiamo scoperto chiedendo agli apparati stessi: ognuno sa chi è il suo vicino e su quale porta. Le mando lo schema aggiornato, con la data. Propongo di ridare al secondo piano un collegamento suo con il piano terra, e di segnare sullo schema ogni cavo spostato, il giorno stesso.»

</details>

---

<a id="L33_R2"></a>
## Riepilogo

- **CDP** (Cisco) e **LLDP** (IEEE 802.1AB) sono protocolli di livello 2 con cui gli apparati si presentano ai **vicini diretti**. Non hanno bisogno dell'IP; CDP mostra il vicino anche dietro una porta bloccata da STP.
- **CDP:** annuncio ogni 60 s, valido 180 s; sugli switch Cisco di solito acceso. **LLDP:** ogni 30 s, valido 120 s; di solito spento: `lldp run`.
- `show cdp neighbors`: *Device ID* (vicino), *Local Intrfce* (**mia** porta), *Port ID* (**sua** porta), *Capability*, *Platform*. Con `detail`: indirizzo IP, versione, VLAN nativa, duplex. `show lldp neighbors` è simile: lì uno switch è `B`.
- Si vedono le **porte fisiche**: i membri di un port-channel compaiono uno per uno.
- **Validare uno schema:** ogni riga confrontata porta per porta; porte accese senza vicini da chiarire (stato, tabella MAC); spostarsi da un vicino all'altro; correggere e datare.
- **Vicino assente ≠ niente collegato:** può essere di un'altra marca, muto o con il protocollo spento.
- **Sicurezza:** annunci in chiaro e non autenticati. Accesi fra i propri apparati e verso i telefoni; spenti verso l'esterno: `no cdp enable`, `no lldp transmit`, `no lldp receive` sulla porta.

---

<a id="L33_V"></a>
## 33.9 Verifica della lezione

Dodici domande; le ultime quattro ripassano L28, L29, L31 e L32. Annota la sicurezza, poi controlla nel paragrafo 33.10.

<a id="V-L33-01"></a>
### V-L33-01 · scelta singola

In `show cdp neighbors`, che cosa indica la colonna *Port ID*?

- **A.** La porta del vicino a cui arriva il cavo.
- **B.** La porta locale da cui parte il cavo.
- **C.** Il numero della porta TCP usata da CDP.
- **D.** Il port ID di Spanning Tree.

<a id="V-L33-02"></a>
### V-L33-02 · scelta singola

Quali sono i tempi predefiniti di LLDP sugli switch Cisco?

- **A.** Annuncio ogni 60 s, valido 180 s
- **B.** Annuncio ogni 2 s, valido 20 s
- **C.** Annuncio ogni 30 s, valido 120 s
- **D.** Annuncio ogni 30 s, valido 180 s

<a id="V-L33-03"></a>
### V-L33-03 · lettura di un output

Lo schema dice: «`SW-NORD` `Gi0/1` – `SW-SUD` `Gi0/1`». Su `SW-NORD` leggi:

```
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-SUD           Gig 0/2           147              S I   WS-C2960- Gig 0/1
```

Che cosa è giusto e che cosa va corretto nello schema?

<a id="V-L33-04"></a>
### V-L33-04 · vero o falso, con motivazione

«Se `show cdp neighbors` non mostra niente sulla `Fa0/7`, su quella porta non è collegato nulla.»

<a id="V-L33-05"></a>
### V-L33-05 · trova l'errore

Un collega vuole che lo switch smetta di annunciarsi con CDP sulla **sola** porta verso il provider, e scrive:

```
SW-UFFICI(config)# interface gigabitEthernet0/2
SW-UFFICI(config-if)# exit
SW-UFFICI(config)# no cdp run
```

Che cosa ha fatto davvero? Scrivi i comandi giusti.

<a id="V-L33-06"></a>
### V-L33-06 · riordino

Metti in ordine i passi per controllare lo schema di una rete che non conosci, partendo da uno switch a cui hai accesso.

- **A.** Entrare in SSH sul vicino e ripetere il controllo da lì.
- **B.** Confrontare ogni riga dell'output con lo schema, porta per porta.
- **C.** Correggere lo schema e scriverci la data.
- **D.** Trovare l'indirizzo del vicino con `show cdp neighbors detail`.
- **E.** Elencare i vicini con `show cdp neighbors` e `show lldp neighbors`.

<a id="V-L33-07"></a>
### V-L33-07 · scelta singola

Quale informazione **non** trovi in `show cdp neighbors detail`?

- **A.** La versione del software del vicino
- **B.** La password di `enable` del vicino
- **C.** La VLAN nativa del vicino
- **D.** L'indirizzo IP di gestione del vicino

<a id="V-L33-08"></a>
### V-L33-08 · scenario

Una rete ha switch Cisco e switch di un'altra marca. Vuoi un unico comando, uguale su tutti gli switch Cisco, che mostri **tutti** gli switch vicini. Che cosa accendi, dove, e perché non basta CDP?

<a id="V-L33-09"></a>
### V-L33-09 · ripasso L29 · scelta singola

Un telefono IP di una marca diversa da Cisco non prende la VLAN voce. La porta è configurata bene, LLDP è spento sullo switch. Qual è il primo rimedio da provare?

- **A.** Trasformare la porta in un trunk.
- **B.** Mettere la VLAN voce come VLAN di accesso della porta.
- **C.** Spegnere il PoE sulla porta.
- **D.** Accendere LLDP sullo switch.

<a id="V-L33-10"></a>
### V-L33-10 · ripasso L28 · scenario

Sulla console compare `%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/1 (999), with SW-SUD GigabitEthernet0/1 (1).` Quale dei due lati ha la VLAN nativa sbagliata, se il progetto prevede la 999? Come si corregge? E perché spegnere CDP non è una soluzione?

<a id="V-L33-11"></a>
### V-L33-11 · ripasso L31 · scelta singola

Colleghi uno switch Cisco a una porta con PortFast e BPDU Guard. Perché, dopo qualche secondo, `show cdp neighbors` non lo mostra?

- **A.** PortFast spegne CDP sulla porta.
- **B.** La porta è in err-disabled, quindi è giù.
- **C.** BPDU Guard scarta gli annunci CDP e lascia la porta accesa.
- **D.** CDP richiede che la porta sia un trunk.

<a id="V-L33-12"></a>
### V-L33-12 · ripasso L32 · lettura di un output

`show etherchannel summary` su `SW-EST` mostra `Po1(SU)` con `Gi0/1(P)` e `Gi0/2(I)`. Poi:

```
SW-EST# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-OVEST         Gig 0/1           142              S I   WS-C2960- Gig 0/1
SW-MENSA         Gig 0/2           160              S I   WS-C2960- Gig 0/1
```

Perché la `Gi0/2` non entra nel canale?

---

<a id="L33_S"></a>
## 33.10 Soluzioni ragionate

<a id="S-V-L33-01"></a>
### Soluzione V-L33-01

**Risposta corretta: A.**

- **A.** Corretta: è l'altro capo del cavo.
- **B.** Quella è *Local Intrfce*.
- **C.** CDP non usa TCP: viaggia nei frame, al livello 2.
- **D.** Il port ID di STP è un'altra cosa (`128.25`, L30), e qui non compare.

Rileggi [33.3](#L33_3).

<a id="S-V-L33-02"></a>
### Soluzione V-L33-02

**Risposta corretta: C.**

- **A.** Sono i tempi di CDP.
- **B.** Sono *hello* e *max age* dello Spanning Tree.
- **C.** Corretta.
- **D.** Mescola l'annuncio di LLDP con la durata di CDP.

<a id="S-V-L33-03"></a>
### Soluzione V-L33-03

Giusti: il vicino (`SW-SUD`) e la **sua** porta, `Gi0/1` (*Port ID*). Da correggere: la porta di `SW-NORD`, che è la **`Gi0/2`** (*Local Intrfce*), non la `Gi0/1`. La riga corretta è «`SW-NORD` `Gi0/2` – `SW-SUD` `Gi0/1`». Rileggi [33.3](#L33_3).

<a id="S-V-L33-04"></a>
### Soluzione V-L33-04

**Falso.** Il dispositivo può non parlare CDP (un PC, uno switch di un'altra marca), oppure averlo spento. Si controllano `show lldp neighbors`, `show interfaces status` e la tabella MAC. Rileggi [33.5](#L33_5).

<a id="S-V-L33-05"></a>
### Soluzione V-L33-05

`no cdp run` è un comando **globale**: ha spento CDP su **tutto** lo switch. Prima si riaccende, poi si spegne sulla porta:

```
SW-UFFICI(config)# cdp run
SW-UFFICI(config)# interface gigabitEthernet0/2
SW-UFFICI(config-if)# no cdp enable
```

Se è acceso anche LLDP, sulla stessa porta servono `no lldp transmit` e `no lldp receive`. Rileggi [33.6](#L33_6).

<a id="S-V-L33-06"></a>
### Soluzione V-L33-06

**Ordine corretto: E, B, D, A, C.** Prima i vicini, poi il confronto, poi ci si sposta; il documento si chiude alla fine, quando non compaiono più apparati nuovi.

<a id="S-V-L33-07"></a>
### Soluzione V-L33-07

**Risposta corretta: B.**

- **A.** C'è, per esteso: è una delle ragioni per non annunciarsi agli estranei.
- **B.** Corretta: CDP non trasmette password.
- **C.** C'è, e serve a scoprire i trunk con native diverse.
- **D.** C'è, se il vicino ha un indirizzo configurato.

<a id="S-V-L33-08"></a>
### Soluzione V-L33-08

Accendi **LLDP** (`lldp run`) su tutti gli switch Cisco e controlla che sia attivo anche sugli altri; poi `show lldp neighbors`. CDP non basta perché è proprietario: gli switch di altre marche di solito non lo parlano. CDP può restare acceso accanto a LLDP.

<a id="S-V-L33-09"></a>
### Soluzione V-L33-09

**Risposta corretta: D.**

- **A.** La porta del telefono resta di accesso, con la voice VLAN.
- **B.** Il PC dietro al telefono finirebbe nella VLAN voce.
- **C.** Toglieresti la corrente al telefono.
- **D.** Corretta: un telefono che non parla CDP impara la VLAN dallo switch con **LLDP-MED**, e lo switch deve avere LLDP acceso. (Su alcuni modelli la VLAN si può anche impostare a mano o ricevere via DHCP, ma il primo rimedio è questo.)

Rileggi [29.4 in L29](L29_bordo_rete.md#L29_4).

<a id="S-V-L33-10"></a>
### Soluzione V-L33-10

Sbagliato è il lato di **SW-SUD**, che ha la nativa 1. Si corregge sulla sua `Gi0/1` con `switchport trunk native vlan 999`. Spegnere CDP farebbe sparire il **messaggio**, non il problema: il traffico senza etichetta continuerebbe a finire nella VLAN sbagliata. Rileggi [28.4 in L28](L28_trunk.md#L28_4).

<a id="S-V-L33-11"></a>
### Soluzione V-L33-11

**Risposta corretta: B.**

- **A.** PortFast riguarda solo Spanning Tree.
- **B.** Corretta: la prima BPDU ha fatto spegnere la porta, e su una porta giù non passa più niente, CDP compreso.
- **C.** BPDU Guard non filtra: spegne la porta.
- **D.** CDP funziona anche sulle porte di accesso.

Rileggi [31.6 in L31](L31_rapid_pvst.md#L31_6).

<a id="S-V-L33-12"></a>
### Soluzione V-L33-12

Il cavo della `Gi0/2` non va a `SW-OVEST`: va a **`SW-MENSA`**. Un canale collega gli **stessi due** apparati, quindi la porta resta da sola, `(I)`. La configurazione può essere perfetta: è sbagliato il **cablaggio**, e senza CDP l'avresti cercato a lungo. Rileggi [32.5 in L32](L32_etherchannel.md#L32_5).

---

<a id="L33_K"></a>
## 33.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L33-01 | CDP e LLDP: chi li definisce? | CDP è di Cisco; LLDP è lo standard IEEE 802.1AB |
| K-L33-02 | Tempi predefiniti di CDP? | Annuncio ogni 60 s, valido 180 s |
| K-L33-03 | Tempi predefiniti di LLDP? | Annuncio ogni 30 s, valido 120 s |
| K-L33-04 | Quali vicini si vedono? | Solo quelli collegati direttamente |
| K-L33-05 | *Local Intrfce* e *Port ID*? | La mia porta; la porta del vicino |
| K-L33-06 | Che cosa aggiunge `detail`? | Indirizzo IP, versione, VLAN nativa, duplex |
| K-L33-07 | Come si accende LLDP su uno switch Cisco? | `lldp run`, in configurazione globale |
| K-L33-08 | Spegnere CDP: globale e per porta? | `no cdp run`; `no cdp enable` sull'interfaccia |
| K-L33-09 | Dove conviene spegnere CDP e LLDP? | Verso Internet, altri enti, ospiti e prese accessibili a estranei |
| K-L33-10 | Porta accesa, nessun vicino: che cosa pensi? | Un'altra marca, un apparato muto o il protocollo spento: controlla LLDP e tabella MAC |

---

<a id="L33_F"></a>
## Fonti della lezione

- IEEE Std 802.1AB-2016, *Station and Media Access Control Connectivity Discovery* (LLDP: TLV, indirizzo multicast, tempi), sostituita nel novembre 2026 dalla IEEE Std 802.1AB-2026.
- ANSI/TIA-1057, *LLDP for Media Endpoint Devices* (LLDP-MED), 2006.
- Cisco, guide del Catalyst 2960-X (IOS 15.2(6)E) e del Catalyst 9300 (IOS XE 17.12.x): comandi e valori predefiniti di CDP e LLDP; *Cisco IOS Cisco Discovery Protocol Command Reference* e *Application Services Configuration Guide*, IOS XE: formato degli output.
- Cisco, [*Troubleshoot Layer 2 Loops* (documento 221191, Catalyst 9000)](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9200-series-switches/221191-troubleshoot-layer-2-loops.html): vicini CDP visti da porte `Altn BLK`.
- Cisco, [*Best Practices for Catalyst 6500/6000 Series and Catalyst 4500/4000 Series Switches Running Cisco IOS Software* (documento 24330)](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/24330-185.html): gli apparati che non riconoscono i frame di CDP li inondano.
- Cisco Networking Academy, guida in linea di Packet Tracer, [elenco dei comandi del 2960](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): `lldp run`, `lldp transmit`, `lldp receive`, `cdp enable` (versione 9.2, consultata il 22/12/2026).
- Cisco Networking Academy, attività Packet Tracer [10.8.1, *Configure CDP, LLDP, and NTP*](https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/10.8.1%20Packet%20Tracer%20-%20Configure%20CDP,%20LLDP,%20and%20NTP.docx): LLDP e CDP per porta sugli switch. Copia per studenti ospitata dalla Radford University, consultata il 22/12/2026.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 2.3.

L'Albergo Belvedere e gli altri casi sono inventati. Gli output sono ricostruiti sul formato del 2960 con IOS 15 e accorciati: spaziatura, codici e righe finali cambiano con la versione. Da verificare: il comportamento del *Device ID* con il nome di dominio.

---

[← Lezione 32 · EtherChannel e LACP](L32_etherchannel.md) · [Indice](../README.md#indice) · [Lezione 34 · Come decide un router →](L34_router_decide.md)
