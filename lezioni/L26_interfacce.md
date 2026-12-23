<a id="l26"></a>
# Lezione 26 · Interfacce: stato, velocità, duplex ed errori

*Parte IV · Le mani sugli apparati*

| | |
| --- | --- |
| **Durata** | Circa due ore. La pausa naturale è dopo il paragrafo 26.4. |
| **Ti serve** | Quaderno, calcolatrice, Packet Tracer e il file `L25_ssh.pkt` dell'attività A-L25-01. |
| **Prima di questa lezione** | [L09 Il rame](L09_rame.md) (coppie, 100BASE-TX e 1000BASE-T), [L10 La fibra e i moduli](L10_fibra_e_moduli.md) (moduli che devono combaciare), [L25 Configurazione di base](L25_configurazione_base_ssh.md) (`show ip interface brief`, SVI). Ti servono anche l'FCS di [11.5 in L11](L11_ethernet_frame_mac.md#l11_5) e il duplex di [12.5 in L12](L12_switch.md#l12_5). |
| **Esame CCNA v2.0** | 1.1: diagnosticare problemi di interfacce e cavi, in rame e in fibra (collisioni, errori, duplex e velocità non concordati, distanza, livelli del segnale, pinout, tipi di cavo). 2.1.a: configurare le interfacce fisiche. 2.4: diagnosticare con i comandi `show`. |

**Alla fine di questa lezione saprai:**

1. leggere lo **stato** di un'interfaccia (`up/up`, `down/down`, `administratively down`, `err-disabled`) e dire a quale livello cercare il guasto;
2. configurare **descrizione**, **velocità** e **duplex**, e spiegare che cosa fa l'**autonegoziazione** e quando fallisce;
3. leggere `show interfaces status` e `show interfaces` riga per riga;
4. interpretare i **contatori di errore** (CRC, runts, giants, input errors, collisions, late collisions) e calcolare un **tasso di errore**;
5. riconoscere un **duplex mismatch** e i problemi di **cavo** e di **fibra** dai loro sintomi.

---

<a id="l26_1"></a>
## 26.1 Il caso di oggi: il PC lento solo nell'ufficio 3

*Caso indipendente, con nomi inventati.* Lo **Studio Moretti** è uno studio di architetti con tre uffici, una stampante e un server per i progetti, tutti collegati a un vecchio switch Catalyst 2960 chiamato `SW-STUDIO`. Da mesi l'architetta che lavora nell'ufficio 3 si lamenta: aprire un progetto dal server richiede un'eternità, mentre negli uffici 1 e 2 gli stessi file si aprono in pochi secondi.

Hanno già provato di tutto: un PC nuovo, poi un cavo nuovo e certificato. Niente. Il ping verso il server risponde quasi sempre, con qualche perdita ogni tanto. L'amica dell'architetta che «si intende di reti» si collega allo switch e manda una foto dello schermo:

```
SW-STUDIO#show interfaces status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     PC ufficio 1       connected    1          a-full  a-100 10/100BaseTX
Fa0/2     PC ufficio 2       connected    1          a-full  a-100 10/100BaseTX
Fa0/3     PC ufficio 3       connected    1            full    100 10/100BaseTX
Fa0/4     Stampante          connected    1          a-full  a-100 10/100BaseTX
…
```

> «Le tre porte sembrano uguali: tutte collegate, tutte a 100. Eppure una è diversa, me lo sento. Ma quale riga devo guardare?»

Alla fine della lezione saprai leggere quella foto, e anche l'altro output che le chiederai di mandarti. E ritroverai, sul banco di prova dell'Officina Rossi, il cavo schiacciato di L09 e gli errori CRC che L11 ti aveva promesso.

<a id="l26_p"></a>
### Prova a indovinare

<a id="p-l26-01"></a>
**Prova a indovinare · P-L26-01** · *previsione*

Una porta dello switch è configurata a mano con velocità 100 e full duplex. Il PC collegato ha la scheda di rete in automatico, come tutte di fabbrica. Che cosa succede?

- **A.** Il collegamento non si accende.
- **B.** Si accende a 100 Mbit/s, ma il PC lavora in half duplex: errori e lentezza quando c'è traffico.
- **C.** Si accende a 100 Mbit/s in full duplex da tutte e due le parti: tutto bene.
- **D.** Il PC capisce che lo switch è veloce e si collega a 1 Gbit/s.

<a id="p-l26-02"></a>
**Prova a indovinare · P-L26-02** · *previsione*

Il contatore degli errori CRC di una porta vale **4.817**. È un problema?

- **A.** Sì, sempre: qualunque numero diverso da zero è un guasto in corso.
- **B.** No: gli errori CRC sono normali, li corregge Ethernet.
- **C.** Non si può dire senza sapere da quanto tempo il contatore conta, su quanti frame, e se sta ancora crescendo.
- **D.** Sì, ma solo se supera 10.000.

Le risposte arriveranno nei paragrafi 26.4 e 26.5.

<a id="l26_r"></a>
### Cosa ti serve già sapere

<a id="r-l26-01"></a>
**Controllo lampo · R-L26-01**

Quante coppie di fili usano 100BASE-TX e 1000BASE-T? Che cosa può succedere a un collegamento Gigabit se una coppia è danneggiata?

<details>
<summary>Riscontro</summary>

100BASE-TX ne usa **2**, 1000BASE-T **tutte e 4**. Con una coppia danneggiata molte schede **ripiegano** su 100 Mbit/s, che non ne ha bisogno. Rileggi [9.6 in L09](L09_rame.md#l09_6).

</details>

<a id="r-l26-02"></a>
**Controllo lampo · R-L26-02**

Che cosa fa una scheda di rete quando il controllo dell'FCS di un frame non torna?

<details>
<summary>Riscontro</summary>

**Scarta** il frame, in silenzio: il CRC scopre l'errore ma non lo corregge, ed Ethernet non chiede di rimandarlo. Se serve, rimedierà TCP. Rileggi [11.5 in L11](L11_ethernet_frame_mac.md#l11_5).

</details>

<a id="r-l26-03"></a>
**Controllo lampo · R-L26-03**

Che differenza c'è fra half duplex e full duplex? In quale dei due ci possono essere collisioni?

<details>
<summary>Riscontro</summary>

In **half duplex** si trasmette o si riceve, a turno, e se due trasmettono insieme c'è una **collisione**. In **full duplex** si trasmette e si riceve insieme, e le collisioni non esistono. Rileggi [12.5 in L12](L12_switch.md#l12_5).

</details>

---

<a id="l26_2"></a>
## 26.2 Le interfacce: nomi, descrizioni, accensione

In IOS ogni porta fisica è un'**interfaccia**, con un nome fatto di tipo e numeri (L24). Sul 2960: `FastEthernet0/3` (si abbrevia `Fa0/3`) o `GigabitEthernet0/1` (`Gi0/1`). Sugli switch IOS XE, che possono essere impilati in gruppi, c'è un numero in più: `GigabitEthernet1/0/3` vuol dire switch 1, modulo 0, porta 3. Le porte a 10 Gbit/s si chiamano `TenGigabitEthernet`.

**La descrizione.** Ogni interfaccia può avere un'etichetta per gli esseri umani:

```
SW-STUDIO(config)#interface FastEthernet0/3
SW-STUDIO(config-if)#description PC ufficio 3
```

È la colonna *Name* di `show interfaces status`. Sembra un dettaglio, ma è la differenza fra «la porta 3» e «il PC dell'ufficio 3» quando, alle otto di sera, cerchi un guasto. Documentare le porte è una buona abitudine fin dal primo giorno.

**Più porte insieme.** Per configurare molte porte con gli stessi comandi c'è `interface range`:

```
SW-STUDIO(config)#interface range FastEthernet0/9 - 12
SW-STUDIO(config-if-range)#description Libera
```

**Accendere e spegnere.** `shutdown` spegne una porta, `no shutdown` la riaccende. Sugli switch Cisco, di fabbrica, le porte sono **accese**: basta collegare un cavo. Sui router è il contrario: le interfacce partono spente e vanno accese a mano (L35). Le porte inutilizzate di uno switch, per sicurezza, si spengono e si parcheggiano in una VLAN a parte: lo farai in L29 e L57.

---

<a id="l26_3"></a>
## 26.3 Lo stato di un'interfaccia, in due parole

La prima riga di `show interfaces`, e le colonne *Status* e *Protocol* di `show ip interface brief` che hai visto in L25, descrivono un'interfaccia con **due** parole.

- La prima (*line status*) riguarda il **livello 1**: c'è un segnale, il collegamento fisico è acceso?
- La seconda (*line protocol*) riguarda il **livello 2**: il collegamento funziona davvero, i frame passano?

<a id="t-l26-01"></a>
**Tabella 26.1 · T-L26-01** · gli stati di un'interfaccia

| Stato (`show interfaces`) | In `show interfaces status` | Che cosa vuol dire | Dove cerchi |
| --- | --- | --- | --- |
| `up`, line protocol `up` | `connected` | tutto a posto, almeno ai livelli 1 e 2 | se c'è un problema, nei contatori (26.5) o più in alto |
| `down`, line protocol `down` | `notconnect` | nessun collegamento: cavo staccato o rotto, apparato spento, velocità fissate diverse ai due capi, moduli o fibre sbagliati | livello 1 |
| `administratively down`, line protocol `down` | `disabled` | qualcuno ha scritto `shutdown` | la configurazione: `no shutdown` |
| `down`, line protocol `down` (`err-disabled`) | `err-disabled` | lo switch ha spento la porta per proteggersi (L31, L57) | la causa, poi `shutdown` e `no shutdown` |
| `up`, line protocol `down` | — | segnale presente, ma il livello 2 non va | raro sulle porte di uno switch; l'hai visto sulla SVI in L25 |

Ecco la prima riga di `show interfaces` nei tre casi più comuni:

```
FastEthernet0/3 is up, line protocol is up (connected)
FastEthernet0/5 is down, line protocol is down (notconnect)
FastEthernet0/6 is administratively down, line protocol is down (disabled)
```

**Il riassunto di tutte le porte.** `show interfaces status` mostra una riga per porta, e su uno switch è spesso il primo comando da lanciare:

```
SW-STUDIO#show interfaces status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     PC ufficio 1       connected    1          a-full  a-100 10/100BaseTX
Fa0/2     PC ufficio 2       connected    1          a-full  a-100 10/100BaseTX
Fa0/3     PC ufficio 3       connected    1            full    100 10/100BaseTX
Fa0/4     Stampante          connected    1          a-full  a-100 10/100BaseTX
Fa0/5                        notconnect   1            auto   auto 10/100BaseTX
Fa0/6     Sala riunioni      disabled     1            auto   auto 10/100BaseTX
…
Gi0/1     Server             connected    1          a-full a-1000 10/100/1000BaseTX
Gi0/2                        notconnect   1            auto   auto 10/100/1000BaseTX
```

Le colonne: *Port*, *Name* (la descrizione), *Status* (della tabella 26.1), *Vlan* (la VLAN della porta, oppure `trunk`, L28), *Duplex* e *Speed*, *Type* (che cosa sa fare la porta: `10/100BaseTX` arriva a 100 Mbit/s, `10/100/1000BaseTX` a 1 Gbit/s). Su una porta non collegata *Duplex* e *Speed* mostrano soltanto l'impostazione, `auto`.

Il dettaglio che l'amica dello studio non ha notato è il prefisso **`a-`**, che vuol dire «**negoziato** automaticamente». Le porte 1, 2 e 4 hanno `a-full a-100`: velocità e duplex concordati con il PC. La porta 3 ha `full 100`, senza `a-`: sono valori **scritti a mano** nella configurazione. Che cosa comporta, lo vedi subito.

(In Packet Tracer il prefisso può mancare: su una porta negoziata puoi trovare semplicemente `auto auto`. La differenza con una porta fissata a mano, `full 100`, si vede lo stesso.)

<a id="q-l26-01"></a>
**Ferma e prova · Q-L26-01** · *lettura di un output*

Nella riga `Fa0/6     Sala riunioni      disabled     1            auto   auto 10/100BaseTX`, che cosa vuol dire `disabled`, e con quale comando la porta tornerebbe a funzionare?

- **A.** La porta è spenta con `shutdown`; si riaccende con `no shutdown`.
- **B.** Il cavo è staccato; bisogna ricollegarlo.
- **C.** Lo switch l'ha spenta per proteggersi; si riaccende da sola dopo 5 minuti.
- **D.** La porta è guasta e va sostituita.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: `disabled` corrisponde ad `administratively down`. Sull'interfaccia: `no shutdown`.
- **B.** Un cavo staccato dà `notconnect`.
- **C.** È la descrizione di `err-disabled`, e il ripristino automatico non è attivo di fabbrica.
- **D.** Un guasto hardware non si presenta come `disabled`: lo stato dice che è stata una scelta della configurazione.

</details>

---

<a id="l26_4"></a>
## 26.4 Velocità, duplex e autonegoziazione

Una porta `10/100/1000BaseTX` sa lavorare a tre velocità, in half o full duplex. Il PC dall'altra parte, di solito, anche. Chi decide? Di fabbrica decidono **insieme**: all'accensione del collegamento le due schede si scambiano un breve messaggio con l'elenco di ciò che sanno fare, e scelgono la combinazione migliore che hanno in comune. È l'**autonegoziazione** (*autonegotiation*), definita nello standard Ethernet. Sullo switch corrisponde a `speed auto` e `duplex auto`, i valori predefiniti.

Si possono anche fissare a mano:

```
SW-STUDIO(config)#interface FastEthernet0/3
SW-STUDIO(config-if)#speed 100
SW-STUDIO(config-if)#duplex full
```

Con velocità e duplex fissati, la porta **smette di negoziare**: non manda più il suo elenco. E qui nasce il problema.

**Quando un lato negozia e l'altro no.** Il lato rimasto in automatico ascolta, non riceve nessun elenco e deve arrangiarsi.

- La **velocità** riesce a indovinarla: dalla forma del segnale capisce se arriva a 10 o a 100 Mbit/s (si chiama *rilevamento parallelo*).
- Il **duplex** no: non c'è modo di capirlo dal segnale. Lo standard dice allora di scegliere l'ipotesi prudente, **half duplex**, quella che andava bene ai tempi degli hub.

Ecco la risposta a **P-L26-01**: è la **B**. Il PC capisce la velocità, 100 Mbit/s, e il collegamento si accende; ma, non ricevendo l'elenco dello switch, si mette in **half duplex**. Lo switch, fissato a mano, lavora in **full**. È un **duplex mismatch**, un disaccordo sul duplex: il collegamento funziona, con poco traffico sembra perfino normale, ma sotto carico produce errori e lentezza. Il collegamento non resta spento (**A**): resterebbe spento se **le velocità** fossero fissate diverse ai due capi. Non va tutto bene (**C**): il PC non può sapere che lo switch è in full. E il PC non può andare a 1 Gbit/s (**D**) su una porta che arriva a 100.

È esattamente la situazione dello Studio Moretti: qualcuno, anni fa, ha fissato `Fa0/3` a `speed 100` e `duplex full` (forse per una vecchia stampante che non negoziava bene), e quella configurazione è rimasta lì quando al posto della stampante è arrivato un PC.

<a id="t-l26-02"></a>
**Tabella 26.2 · T-L26-02** · che cosa succede ai due capi di un cavo (porte 10/100)

| Lato A | Lato B | Risultato |
| --- | --- | --- |
| auto | auto | la combinazione migliore comune, di solito 100 full: **ok** |
| 100 full, fissato | 100 full, fissato | 100 full: **ok**, ma va mantenuto a mano da tutte e due le parti |
| 100 full, fissato | auto | B rileva 100 e sceglie **half**: **duplex mismatch** |
| 100 half, fissato | auto | B rileva 100 e sceglie half: concordano, ma in half (collisioni normali, prestazioni più basse) |
| 100, fissato | 10, fissato | velocità diverse: il collegamento **non si accende** (`notconnect`) |

La regola pratica: **auto da tutte e due le parti**, salvo rare eccezioni; se proprio un apparato vecchio non negozia, **fissa entrambi i lati** con gli stessi valori. Mai un lato fisso e l'altro automatico.

> **Sotto il cofano · E a 1 Gbit/s?** Su rame, 1000BASE-T **richiede** l'autonegoziazione: le due schede la usano anche per accordarsi su chi fa da riferimento per il tempo del segnale. Per questo il duplex mismatch è un problema quasi solo dei collegamenti a 10 e 100 Mbit/s, e a 1 Gbit/s l'half duplex in pratica non si usa. Chi vuole solo il gigabit, secondo lo standard, continua a negoziare e propone soltanto quella velocità. Che cosa fa di preciso una porta in rame quando scrivi `speed 1000` cambia fra modelli: controlla la guida del tuo apparato.

<a id="q-l26-02"></a>
**Ferma e prova · Q-L26-02** · *scelta singola*

Quale di queste coppie di impostazioni produce un duplex mismatch?

- **A.** Switch `auto`, PC `auto`.
- **B.** Switch `speed 100`, PC fissato a 10.
- **C.** Switch `speed 100` + `duplex full`, PC fissato a 100 full.
- **D.** Switch `speed 100` + `duplex full`, PC `auto`.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Entrambi negoziano: si accordano.
- **B.** Velocità diverse: il collegamento non si accende proprio. È un guasto, ma non un duplex mismatch.
- **C.** Entrambi fissati agli stessi valori: funziona.
- **D.** Giusto: lo switch non negozia, il PC rileva 100 e sceglie half.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: che cosa vuol dire `a-` in `show interfaces status`? Perché il lato in automatico, davanti a un lato fisso, sceglie half duplex?

---

<a id="l26_5"></a>
## 26.5 I contatori di `show interfaces`

`show interfaces status` dice **come** è collegata una porta. Per sapere **come sta lavorando** serve `show interfaces` seguito dal nome della porta: una pagina intera di informazioni. È l'output che hai chiesto all'amica dello studio.

```
SW-STUDIO#show interfaces FastEthernet0/3
FastEthernet0/3 is up, line protocol is up (connected)
  Hardware is Fast Ethernet, address is 0019.e8a2.7c03 (bia 0019.e8a2.7c03)
  Description: PC ufficio 3
  MTU 1500 bytes, BW 100000 Kbit/sec, DLY 100 usec,
     reliability 252/255, txload 9/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s, media type is 10/100BaseTX
  input flow-control is off, output flow-control is unsupported
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input never, output 00:00:01, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 62000 bits/sec, 97 packets/sec
  5 minute output rate 3517000 bits/sec, 305 packets/sec
     9184522 packets input, 1873409121 bytes, 0 no buffer
     Received 41236 broadcasts (12877 multicasts)
     27419 runts, 0 giants, 0 throttles
     103562 input errors, 76143 CRC, 0 frame, 0 overrun, 0 ignored
     0 watchdog, 12877 multicast, 0 pause input
     0 input packets with dribble condition detected
     21843310 packets output, 29870533112 bytes, 0 underruns
     0 output errors, 0 collisions, 2 interface resets
     0 unknown protocol drops
     0 babbles, 0 late collision, 0 deferred
     0 lost carrier, 0 no carrier, 0 PAUSE output
     0 output buffer failures, 0 output buffers swapped out
```

Non devi capire ogni riga. Devi saper trovare le **sei cose** che contano.

<a id="f-l26-01"></a>
**Figura 26.1**

![L'output del comando show interfaces per la porta FastEthernet0/3, con sei zone evidenziate: lo stato up/up nella prima riga; l'indirizzo MAC e la descrizione; il full duplex a 100 Mbit/s; la riga che dice che i contatori non sono mai stati azzerati; il traffico degli ultimi cinque minuti; e i contatori di errore, con 27.419 runts, 103.562 input errors e 76.143 CRC.](../figure/L26/F-L26-01.svg)

Le sei zone di `show interfaces` da leggere sempre: stato, identità, duplex e velocità, da quando contano i contatori, carico attuale, errori.

Le prime zone si leggono in fretta.

1. **Stato:** `up`, `up`. I livelli 1 e 2 funzionano.
2. **Identità:** l'indirizzo MAC della porta e la descrizione.
3. **Duplex e velocità** decisi da questa porta: `Full-duplex, 100Mb/s`.
4. **Da quando contano i contatori:** `never`, cioè da quando lo switch si è acceso. Lo switch è acceso da sei settimane: tutti i contatori sono la somma di sei settimane.
5. **Il carico attuale:** la media degli ultimi cinque minuti. In questo momento la porta manda verso il PC circa 3,5 Mbit/s (l'architetta sta aprendo un progetto). `txload 9/255` dice la stessa cosa in un altro modo: circa il 3,5% della capacità.

La zona 6 è quella che interessa a te.

<a id="t-l26-03"></a>
**Tabella 26.3 · T-L26-03** · i contatori da conoscere

| Contatore | Che cosa conta | Cause tipiche |
| --- | --- | --- |
| `packets input` / `packets output` | frame ricevuti / trasmessi | — (servono per calcolare le proporzioni; Cisco conta qui i frame arrivati senza errori, ma con pochi errori la differenza è trascurabile) |
| **`runts`** | frame ricevuti **più corti di 64 byte**, il minimo di Ethernet (L11) | collisioni, duplex mismatch (sul lato in full), schede guaste |
| **`giants`** | frame ricevuti **più lunghi del massimo** (1518 byte, o 1522 con l'etichetta di VLAN di L28) | dimensione massima diversa fra i due capi (frame *jumbo*), schede guaste |
| **`CRC`** | frame il cui **FCS non torna** (L11), scartati | cavo danneggiato o troppo lungo, connettore montato male o sporco, disturbi elettrici (L09, L10); duplex mismatch (lato in full) |
| `frame` | frame con errore CRC e un numero di bit non multiplo di 8 | come CRC |
| **`input errors`** | **totale** degli errori in ingresso: runts, giants, CRC, frame, overrun, ignored e altri | — (è la somma; guarda le voci) |
| `output errors` | errori che hanno impedito di trasmettere un frame | collisioni tardive, problemi della porta |
| **`collisions`** | collisioni durante la trasmissione | **normali in half duplex**, se poche; in **full duplex** devono restare a **zero** |
| **`late collision`** | collisioni avvenute **dopo i primi 64 byte** del frame | **duplex mismatch** (sul lato in half), cavo oltre i 100 m |
| `interface resets` | volte in cui la porta si è reimpostata | collegamento instabile, cavo o connettore difettoso |
| `Total output drops`, code piene | frame scartati perché la porta era troppo carica | congestione (L06): non è un guasto del cavo |

Nel nostro output: `27419 runts` + `76143 CRC` = `103562 input errors`. Qui la somma torna esatta; in generale non è sempre così, perché un frame può avere più di un difetto e alcuni errori non hanno una voce propria.

**Un numero da solo non basta.** Ecco la risposta a **P-L26-02**: è la **C**. Un contatore conta da quando lo switch si è acceso o da quando qualcuno l'ha azzerato (zona 4). 4.817 errori in un giorno su poche migliaia di frame sono un disastro; 4.817 errori accumulati in un anno, magari tutti durante un temporale di sei mesi fa, su miliardi di frame, sono storia passata. Non è vero che ogni numero diverso da zero sia un guasto in corso (**A**). Non sono «normali» (**B**): un collegamento sano in full duplex ha CRC a zero o quasi, ed Ethernet non corregge niente, scarta (L11). E non esiste una soglia magica come 10.000 (**D**): conta la **proporzione** e se il numero **sta crescendo**.

Per questo il metodo ha due passi.

1. **La proporzione.** Dividi gli errori per i frame ricevuti.
2. **La crescita.** Azzera i contatori della porta e guarda di nuovo dopo qualche minuto di lavoro normale:

```
SW-STUDIO#clear counters FastEthernet0/3
Clear "show interface" counters on this interface [confirm]
SW-STUDIO#
```

Da quel momento la zona 4 dirà da quanto tempo contano, per esempio `Last clearing of "show interface" counters 00:10:04`. Azzerare non ripara niente: serve a vedere **adesso**.

<a id="es-l26-01"></a>
**Esempio svolto · ES-L26-01** · il tasso di errore della porta 3 (il conto promesso in L11)

In L11 hai imparato che un frame rovinato viene scartato e **contato**. Ecco come si usa quel conteggio.

1. **Errori CRC su frame ricevuti:** 76.143 / 9.184.522 = 0,0083, cioè circa lo **0,83%**.
2. **Tutti gli errori in ingresso:** 103.562 / 9.184.522 ≈ **1,13%**.
3. **In parole:** contando i soli CRC, circa **un frame su 120** che il PC manda allo switch arriva rovinato e viene buttato (9.184.522 / 76.143 ≈ 120,6).
4. **È tanto?** Su un collegamento in rame sano, in full duplex, il numero giusto è **zero**, o qualche unità in mesi. Uno su 120 è enorme. E siccome la sessione con il server viaggia su TCP (L22), ogni frame buttato provoca un'attesa e una ritrasmissione, e TCP rallenta perché pensa che la rete sia congestionata: ecco l'«eternità» per aprire un progetto.
5. **Sta ancora succedendo?** Sono sei settimane di dati: bisogna azzerare e guardare (CG-L26-01).

**Il ragionamento in breve:** errori ÷ frame ricevuti, poi azzera e guarda se crescono. Un numero assoluto, da solo, non dice niente.

> **Errore tipico · Cercare il guasto dalla parte sbagliata del cavo.** I contatori di **input** di una porta raccontano i frame che **arrivano** a quella porta, cioè ciò che ha **trasmesso l'altro capo**. Se `Fa0/3` riceve frame rovinati, il problema sta fra la scheda del PC e la porta: cavo, connettori, la scheda del PC, oppure un disaccordo fra i due. Non significa che sia guasto lo switch.

---

<a id="l26_6"></a>
## 26.6 Il duplex mismatch, e il caso risolto

Perché un disaccordo sul duplex produce proprio runts ed errori CRC? Segui i due lati.

- Il **PC, in half duplex**, crede di stare su un hub (L12): prima di trasmettere ascolta, e se mentre trasmette sente arrivare qualcosa pensa a una **collisione**, **interrompe** il frame a metà e riprova più tardi.
- Lo **switch, in full duplex**, trasmette quando vuole, anche mentre il PC sta trasmettendo: in full duplex è lecito.

Quando lo switch manda al PC una parte di file mentre il PC sta trasmettendo a sua volta, il PC vede una «collisione», tronca il suo frame e lo rimanda. Lo switch riceve un pezzo di frame: se è più corto di 64 byte lo conta come **runt**, se è più lungo ma troncato il suo FCS non torna e lo conta come **CRC**. E quando il PC sente la «collisione» dopo aver già trasmesso più di 64 byte, la collisione è **tardiva**: il PC conta **late collisions**, che in una rete half duplex costruita a regola d'arte non dovrebbero mai esserci. Dopo una collisione tardiva molte schede **non** rimandano il frame: è perso, e deve rimediare TCP, più lentamente.

<a id="f-l26-02"></a>
**Figura 26.2**

![In half duplex due dispositivi trasmettono a turno e le collisioni si scoprono entro i primi 64 byte. In full duplex trasmettono insieme senza collisioni. In un duplex mismatch il PC in half duplex interrompe i suoi frame quando lo switch trasmette: il PC conta collisioni tardive, lo switch riceve frame troncati e conta runts ed errori CRC.](../figure/L26/F-L26-02.svg)

In un duplex mismatch il lato in half duplex interrompe i suoi frame quando l'altro trasmette: da una parte si contano late collisions, dall'altra runts ed errori CRC.

**Il caso risolto.** Ora la foto dello Studio Moretti si legge da sola:

- in `show interfaces status`, `Fa0/3` ha `full 100` **senza `a-`**: velocità e duplex fissati a mano, mentre il PC, di fabbrica, negozia;
- in `show interfaces`, la porta è `Full-duplex` e riceve **runts** ed errori **CRC**, circa l'1% dei frame: è il lato in full di un duplex mismatch;
- il cavo nuovo e il PC nuovo non hanno cambiato niente, perché il problema era nella **configurazione della porta**. Le perdite ogni tanto nel ping (L21) e la lentezza solo sotto carico sono i sintomi tipici.

La correzione è riportare la porta in automatico, come le altre:

```
SW-STUDIO(config)#interface FastEthernet0/3
SW-STUDIO(config-if)#speed auto
SW-STUDIO(config-if)#duplex auto
SW-STUDIO(config-if)#end
SW-STUDIO#copy running-config startup-config
```

Il collegamento si spegne e si riaccende per un attimo, il tempo di negoziare. Dopo, `show interfaces status` mostra `a-full a-100` anche su `Fa0/3`. Poi si azzerano i contatori e si ricontrolla dopo un po' di lavoro: gli errori devono restare a zero.

> **Nel mondo reale · Il messaggio che ti avvisa, fra apparati Cisco.** Quando dall'altra parte del cavo c'è un altro apparato Cisco, i due si presentano a vicenda con il protocollo **CDP** (lo vedrai in L33), che fra le altre cose dice il duplex di ciascuno. Se non concorda, compare un messaggio come questo: `%CDP-4-DUPLEX_MISMATCH: duplex mismatch discovered on FastEthernet0/1 (not full duplex), with SW-B FastEthernet0/1 (full duplex).` Con un PC o una stampante, che non parlano CDP, nessuno ti avvisa: devi accorgertene tu, dai contatori.

<a id="cg-l26-01"></a>
**Caso guidato · CG-L26-01** · prima e dopo la correzione

Prima di correggere, l'amica dello studio azzera i contatori di `Fa0/3` e, dopo dieci minuti di lavoro, rilancia `show interfaces FastEthernet0/3`. Ecco le righe utili:

```
  Last clearing of "show interface" counters 00:10:04
…
     58212 packets input, 11873040 bytes, 0 no buffer
…
     187 runts, 0 giants, 0 throttles
     690 input errors, 503 CRC, 0 frame, 0 overrun, 0 ignored
```

Completa.

1. Errori CRC sui frame ricevuti: 503 / 58.212 ≈ **____** %.
2. Tutti gli errori in ingresso: **____** / 58.212 ≈ **____** %.
3. Rispetto alle sei settimane (0,83% di CRC), la proporzione è **____** (molto più bassa / simile / molto più alta): il problema è **____** (passato / ancora in corso).
4. Dopo `speed auto` e `duplex auto`, la colonna *Duplex* di `Fa0/3` in `show interfaces status` dovrebbe mostrare **____**.
5. Dieci minuti dopo la correzione e un nuovo azzeramento, i contatori `runts` e `CRC` dovrebbero valere **____**.

<details>
<summary>Riscontro</summary>

1. 503 / 58.212 ≈ **0,86%**.
2. 187 + 503 = **690**; 690 / 58.212 ≈ **1,19%**.
3. **Simile**: il problema è **ancora in corso**, non è un ricordo del passato.
4. **`a-full`** (e `a-100` nella colonna *Speed*).
5. **Zero**, o al più qualche unità nel momento in cui il collegamento si è riacceso. Se continuassero a crescere, il duplex non era l'unica causa e si passerebbe al cavo e alla scheda del PC (26.7).

</details>

> **All'esame.** Tre regole da sapere a memoria. **Velocità** diverse fissate ai due capi → collegamento **giù**. **Duplex** diverso → collegamento **su**, ma con errori: il lato in **half** conta **late collisions**, il lato in **full** conta **runts** ed errori **CRC**. Un lato fisso e l'altro in automatico → il lato automatico sceglie **half** (a 10 e 100 Mbit/s).

<a id="q-l26-03"></a>
**Ferma e prova · Q-L26-03** · *scelta singola*

Su una porta dello switch vedi crescere le **late collisions**, mentre runts e CRC restano a zero. Che cosa ne deduci?

- **A.** La porta dello switch è in full duplex, il dispositivo collegato in half.
- **B.** La porta dello switch è in half duplex, il dispositivo collegato probabilmente in full.
- **C.** È un normale segno di traffico intenso in full duplex.
- **D.** Il cavo è troppo corto.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** È il contrario: chi conta le late collisions è il lato in **half**. Il lato in full conterebbe runts e CRC.
- **B.** Giusto: lo switch è in half e subisce le trasmissioni dell'altro lato, che non aspetta il suo turno. L'altra causa possibile è un cavo oltre i 100 m.
- **C.** In full duplex le collisioni, tardive o no, non esistono.
- **D.** Un cavo troppo **lungo** può causare collisioni tardive; uno corto no.

</details>

---

<a id="l26_7"></a>
## 26.7 Cavi e fibre, visti dallo switch

In L09 e L10 hai guardato i cavi da vicino. Lo switch li vede da un'altra angolazione: non vede la guaina schiacciata, vede i suoi effetti.

<a id="t-l26-04"></a>
**Tabella 26.4 · T-L26-04** · dal sintomo alla causa

| Che cosa vedi sullo switch | Cause probabili | Lezione |
| --- | --- | --- |
| `notconnect` (spia spenta) | cavo staccato o interrotto; apparato spento; velocità fissate diverse; cavo incrociato o dritto sbagliato fra apparati senza Auto-MDIX; in fibra: moduli diversi ai due capi (SR con LR), fibre di trasmissione e ricezione non incrociate, fibra del tipo sbagliato | L09, L10 |
| `connected` ma `a-100` su una porta `10/100/1000` con un PC Gigabit | coppia danneggiata, cavo con solo due coppie collegate, connettore montato male (pinout sbagliato) | L09 |
| CRC e input errors in crescita, duplex giusto | cavo danneggiato o di categoria inadatta, connettore difettoso, disturbi elettrici, cavo oltre i 100 m; in fibra: connettore sporco, troppe giunte, segnale troppo debole | L09, L10 |
| runts e CRC sul lato full, late collisions sul lato half | duplex mismatch | 26.6 |
| late collisions con il duplex giusto (half da entrambe le parti) | cavo oltre i 100 m | L09 |
| `interface resets` e messaggi di porta su e giù | connettore allentato, cavo difettoso, apparato che si riavvia | — |
| giants | dimensione massima dei frame diversa ai due capi | L28 |

**Sul banco di prova dell'officina.** Il tecnico ha tenuto il cavo schiacciato di L09, quello del PC del gestionale, «per farti vedere una cosa». Lo collega con un portatile alla porta 5 dello switch dell'officina e, per confronto, un cavo nuovo alla porta 6. Qui uso i nomi **veri** dello switch, `GigabitEthernet1/0/x`: tutte le sue porte sono Gigabit, e con le porte FastEthernet del 2960 di Packet Tracer non potresti vedere la differenza fra 100 e 1000.

```
SW1-UFFICIO#show interfaces status
Port         Name               Status       Vlan       Duplex  Speed Type
…
Gi1/0/5      PROVA CAVO L09     connected    1          a-full  a-100 10/100/1000BaseTX
Gi1/0/6      PROVA CAVO NUOVO   connected    1          a-full a-1000 10/100/1000BaseTX
…
```

Il cavo vecchio si è fermato a **`a-100`**: la scheda e lo switch si sono accordati sulla velocità che non usa la coppia rovinata, proprio come avevi scoperto dal lato del PC in L09. Il contatore CRC di `Gi1/0/5` resta a zero: a 100 Mbit/s bastano due coppie, e sono sane.

Poi il tecnico fa la prova che L11 ti aveva promesso: costringe la porta a provare solo il gigabit, con `speed 1000`. Con questo cavo il collegamento si riaccende a 1 Gbit/s, usando anche la coppia rovinata; dopo cinque minuti di traffico di prova:

```
SW1-UFFICIO#show interfaces GigabitEthernet1/0/5
GigabitEthernet1/0/5 is up, line protocol is up (connected)
…
  Full-duplex, 1000Mb/s, media type is 10/100/1000BaseTX
…
  Last clearing of "show interface" counters 00:05:02
…
     412350 packets input, 98271650 bytes, 0 no buffer
…
     0 runts, 0 giants, 0 throttles
     2915 input errors, 2915 CRC, 0 frame, 0 overrun, 0 ignored
```

2.915 / 412.350 ≈ **0,71%** di frame scartati: circa uno su 141. Errori CRC con il duplex giusto e nessun runt: è la firma di un **cavo** danneggiato. Con un cavo più rovinato il collegamento a 1 Gbit/s non si sarebbe acceso affatto. Il tecnico toglie il `speed 1000` (`no speed`, che riporta a `auto`), butta il cavo e ti dice: «Adesso sai perché lo switch a volte preferisce andare piano».

**La fibra e i livelli del segnale.** Sulle porte in fibra c'è un'informazione in più. Molti moduli SFP misurano la **potenza della luce** che trasmettono e che ricevono (si esprime in dBm) e gli switch la mostrano con `show interfaces transceiver` (il comando non esiste in Packet Tracer). Una potenza ricevuta troppo bassa rispetto ai valori della scheda tecnica del modulo indica una fibra troppo lunga per quel modulo, un connettore sporco, una curva troppo stretta o una giunta difettosa (L10): prima i CRC, poi, se peggiora, il collegamento che cade.

<a id="q-l26-04"></a>
**Ferma e prova · Q-L26-04** · *scelta multipla (più risposte giuste)*

Su una porta in full duplex, con velocità e duplex negoziati correttamente, gli errori CRC crescono. Quali cause sono plausibili? Seleziona tutte le risposte corrette.

- **A.** La porta in `shutdown`.
- **B.** Un cavo che corre accanto a un grosso motore elettrico.
- **C.** Un connettore RJ-45 montato male.
- **D.** Un connettore in fibra sporco.
- **E.** Troppo traffico broadcast.

<details>
<summary>Riscontro</summary>

**Risposte corrette: B, C, D.**

- **A.** Una porta spenta non riceve niente, quindi non conta errori.
- **B.** Corretta: disturbi elettrici (L09).
- **C.** Corretta: il segnale arriva alterato.
- **D.** Corretta: luce attenuata o dispersa, bit sbagliati (L10).
- **E.** Il traffico, anche tanto, non altera i bit: può riempire le code, ma non rovina gli FCS.

</details>

---

<a id="l26_8"></a>
## 26.8 Laboratorio: stati, velocità e duplex

<a id="a-l26-01"></a>
**Attività · A-L26-01** · interfacce in Packet Tracer

1. **Il file.** Apri `L25_ssh.pkt` e salvalo come `L26_interfacce.pkt`. Aggiungi un secondo switch **2960** e chiamalo `SW-PROVA` (`hostname SW-PROVA`). Collega `Fa0/1` di `SW1-UFFICIO` a `Fa0/1` di `SW-PROVA` con un cavo **incrociato** in rame (*Copper Cross-Over*): fra due switch, in Packet Tracer, è la scelta sicura (L09). Per scrivere i comandi usa la scheda **CLI** di ciascuno switch; su `SW1-UFFICIO` entra con l'utente `allievo` e le password di L25. Aspetta che gli indicatori diventino verdi.
2. **Il riassunto.** Su `SW1-UFFICIO`: `show interfaces status`. Che cosa mostrano `Fa0/1`, `Fa0/22` e `Fa0/2`?
3. **Il dettaglio.** `show interfaces FastEthernet0/1`. Trova le sei zone di F-L26-01.
4. **La descrizione.** Su `Fa0/1` di SW1: `description Prova verso SW-PROVA`. Ripeti `show interfaces status`.
5. **Spegnere.** Su `Fa0/1` di SW1: `shutdown`. Leggi i messaggi, poi `show interfaces status` su **tutti e due** gli switch. Poi `no shutdown`.
6. **Velocità diverse.** Su `Fa0/1` di SW1: `speed 10`. Su `Fa0/1` di SW-PROVA: `speed 100`. Che cosa succede al collegamento? Poi riporta entrambi a `speed auto`.
7. **Il duplex mismatch.** Su `Fa0/1` di SW1: `speed 100` e `duplex full`. Su SW-PROVA non toccare niente. Aspetta un minuto (o usa *Fast Forward Time*) e guarda: `show interfaces status` su SW-PROVA e i messaggi che compaiono sulle due console.
8. **Rimettere a posto.** Su `Fa0/1` di SW1: `speed auto` e `duplex auto`. Poi guarda i contatori della porta del laptop, `Fa0/22`: dalla EXEC privilegiata `show interfaces FastEthernet0/22`, poi qualche ping dal laptop a `192.168.10.226`, poi di nuovo `show interfaces FastEthernet0/22`. Conta la **differenza** fra le due letture. Su uno switch vero azzereresti prima i contatori con `clear counters FastEthernet0/22`; in Packet Tracer quel comando può mancare, e il confronto fra due letture dà la stessa informazione. Salva la configurazione dei due switch e il file.

<details>
<summary>Che cosa aspettarsi</summary>

2. `Fa0/1` e `Fa0/22` sono `connected`, con `auto auto` oppure `a-full a-100` secondo la versione di Packet Tracer; `Fa0/22` ha la descrizione di L25 e la VLAN **99**. `Fa0/2` è `notconnect`, con `auto auto`.
3. La prima riga è `FastEthernet0/1 is up, line protocol is up (connected)`; poi l'indirizzo MAC della porta, `Full-duplex, 100Mb/s`, `Last clearing … never`, e contatori di errore a zero.
4. Nella colonna *Name* compare `Prova verso SW-PROVA` (tagliato se troppo lungo).
5. Su SW1 messaggi come `%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to administratively down`; `Fa0/1` è `disabled`. Su SW-PROVA la sua `Fa0/1` è `notconnect`: dal suo punto di vista il cavo è come staccato. Dopo `no shutdown` tornano entrambe `connected`.
6. Il collegamento **cade** da tutte e due le parti (`notconnect`, indicatori rossi): velocità diverse non si parlano. Con `speed auto` su entrambi torna su.
7. Qui Packet Tracer e la realtà si separano. Su un apparato reale il collegamento resta **acceso**: `Fa0/1` di SW-PROVA mostrerebbe `a-half a-100`, e dopo circa un minuto comparirebbero i messaggi `%CDP-4-DUPLEX_MISMATCH` (CDP si fa sentire ogni 60 secondi). **Packet Tracer non simula CRC, runts e late collisions**, e segnala il problema a modo suo: secondo la sua guida, con un lato fissato in full e l'altro in automatico il collegamento **non si accende**. Se nella tua versione resta acceso, non hai sbagliato niente. Per l'esame conta il comportamento reale: collegamento su, ma con errori e lentezza.
8. Fra le due letture i contatori di frame crescono con i ping, quelli di errore restano a zero. Se su un apparato reale usi `clear counters`, i numeri ripartono da zero e `Last clearing of "show interface" counters` mostra da quanto. Packet Tracer può aggiornare questi numeri solo in parte, secondo la versione. Perché proprio `Fa0/22`? Perché i ping del laptop entrano da lì e si fermano allo switch: su `Fa0/1` non passano.

</details>

<a id="a-l26-02"></a>
**Attività · A-L26-02** · variante senza istruzioni: lo Studio Moretti in laboratorio

In un file nuovo, ricrea lo Studio Moretti in piccolo: un 2960 chiamato `SW-STUDIO` e tre PC sulle porte `Fa0/1`, `Fa0/2`, `Fa0/3`, con descrizioni sensate. Poi, senza guardare i passi:

1. riproduci la configurazione sbagliata della porta 3 e dimostra con **un** comando che la porta 3 è diversa dalle altre;
2. correggila e dimostralo con lo stesso comando;
3. salva in modo che la correzione resti dopo un riavvio.

<details>
<summary>Che cosa aspettarsi</summary>

1. Su `Fa0/3`: `speed 100` e `duplex full`. In `show interfaces status` le porte 1 e 2 mostrano `a-full a-100` (o `auto auto`, secondo la versione di Packet Tracer), la 3 `full 100`. La porta 3 può risultare anche `notconnect`: Packet Tracer tratta così il duplex mismatch, mentre su uno switch vero resterebbe `connected` (punto 7 di A-L26-01). (In Packet Tracer anche la scheda del PC si può fissare: nella scheda *Config* del PC, interfaccia *FastEthernet0*, ci sono le impostazioni *Bandwidth* e *Duplex*. Lasciale su *Auto*, come un PC di fabbrica.)
2. `speed auto` e `duplex auto` su `Fa0/3` (oppure `no speed` e `no duplex`); in `show interfaces status` la porta 3 torna uguale alle altre due.
3. `copy running-config startup-config`.

</details>

<a id="ct-l26-01"></a>
**Caso tuo · CT-L26-01** · la cassa che si blocca

*Caso indipendente, con nomi inventati.* Nella **Ferramenta Gatti** la cassa si blocca per qualche secondo, più volte al giorno, quando stampa gli scontrini e aggiorna il magazzino sul server. Il PC della cassa è collegato alla porta `Fa0/8` dello switch del negozio. Qualcuno, mesi fa, ha impostato a mano la scheda di rete del PC su «100 Mbit full duplex». Ecco le righe utili di `show interfaces FastEthernet0/8`, venti minuti dopo un azzeramento:

```
FastEthernet0/8 is up, line protocol is up (connected)
…
  Half-duplex, 100Mb/s, media type is 10/100BaseTX
…
  Last clearing of "show interface" counters 00:20:00
…
     48211 packets input, 9532118 bytes, 0 no buffer
…
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
…
     51347 packets output, 41208733 bytes, 0 underruns
     1276 output errors, 3412 collisions, 0 interface resets
…
     0 babbles, 1276 late collision, 0 deferred
```

Diagnostica il problema: in che duplex lavora ciascun lato, quale lato conta che cosa, che cosa trovi probabilmente nella configurazione della porta dello switch, e come correggi. Se potessi leggere i contatori della scheda del PC, che cosa ti aspetteresti di trovare?

<details>
<summary>Soluzione</summary>

- **Lo switch è in half duplex** (`Half-duplex, 100Mb/s`), il PC è **fissato in full**. Il PC non negozia. Molto probabilmente la porta è rimasta in automatico, com'è di fabbrica: non ricevendo l'elenco del PC, ha scelto half (tabella 26.2), e nella configurazione non trovi né `speed` né `duplex`. È possibile, ma più raro, che qualcuno l'abbia fissata a mano con `speed 100` e `duplex half`. Lo dirà la colonna *Duplex* di `show interfaces status`: con il prefisso `a-` la porta è in automatico, senza è fissata.
- **Lo switch, lato half**, conta **collisioni** (3.412) e **collisioni tardive** (1.276): il PC trasmette quando vuole e lo switch interrompe i suoi frame anche dopo i primi 64 byte. Gli `output errors` crescono insieme alle late collisions: sono frame che lo switch non è riuscito a consegnare. Gli errori in **ingresso** sono a zero, perché il PC non interrompe mai le sue trasmissioni.
- **La scheda del PC, lato full**, conterebbe **runts** ed errori **CRC** (o *errori di allineamento*): riceve i pezzi di frame troncati dallo switch.
- **La correzione** migliore: rimettere **in automatico** la scheda del PC e, se non lo è già, anche la porta (`speed auto`, `duplex auto`). Se proprio si volesse tenere tutto fisso, entrambi a 100 full. Poi `clear counters` e controllo: collisioni a zero.

Una buona risposta individua il lato half dalle late collisions, propone di avere **la stessa impostazione ai due capi** (se la porta è già in automatico, basta correggere il PC) e prevede che cosa si vedrebbe dall'altra parte.

</details>

---

<a id="l26_9"></a>
## 26.9 Spiegalo con parole tue

<a id="e-l26-01"></a>
**Spiegalo con parole tue · E-L26-01** · *risposta aperta*

L'architetta dell'ufficio 3 ti chiede: «Ma se il cavo era nuovo e il PC pure, che cosa c'era che non andava?». Rispondile in 5–7 righe, usando le parole impostazione, accordo, a turno e errori.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che il problema era un'**impostazione** della porta dello switch, non un pezzo guasto;
- spiega che di solito switch e PC si mettono d'**accordo** da soli, e che quella porta era stata bloccata a mano;
- spiega con un'immagine semplice che il PC parlava **a turno** mentre lo switch parlava sopra di lui, e che i pezzi interrotti diventavano **errori** da rimandare;
- dice come si è verificata la soluzione (errori a zero).

**Esempio:** «Il cavo e il PC andavano benissimo. Il guaio era un'impostazione della porta dello switch, bloccata a mano anni fa per una vecchia stampante. Di solito lo switch e il PC si mettono d'accordo da soli su come parlarsi; quella porta invece non si accordava, e il suo PC, per prudenza, ha scelto di parlare a turno. Lo switch però parlava quando voleva, anche sopra di lui: il PC si interrompeva, e i pezzi di messaggio interrotti arrivavano rovinati e andavano rimandati. Ho riportato la porta in automatico e ho controllato che gli errori restino a zero.»

</details>

---

<a id="l26_r2"></a>
## Riepilogo

- Nomi: `FastEthernet0/3` (`Fa0/3`), `GigabitEthernet1/0/3` (switch/modulo/porta). `description` documenta; `interface range` configura più porte; `shutdown` / `no shutdown`. Porte di switch accese di fabbrica, interfacce di router spente.
- Stato in due parole (livello 1 / livello 2): `up/up` = **connected**; `down/down` = **notconnect** (livello 1); `administratively down` = **disabled** (`shutdown`); `err-disabled` (protezioni, L31, L57).
- `show interfaces status`: una riga per porta; **`a-`** = negoziato. `show interfaces`: stato, MAC, duplex e velocità, `Last clearing`, carico, contatori.
- **Autonegoziazione** (`speed auto`, `duplex auto`): scelgono insieme. Lato fisso in full + lato automatico → l'automatico rileva la velocità ma sceglie **half** → **duplex mismatch**. Velocità fissate diverse → collegamento **giù**. Regola: auto/auto, oppure fissi e uguali ai due capi. 1000BASE-T richiede l'autonegoziazione.
- Contatori: **runts** (< 64 byte), **giants** (> 1518), **CRC** (FCS errato), **input errors** (totale), **collisions** (solo half; zero in full), **late collision** (dopo 64 byte: duplex mismatch o cavo oltre 100 m).
- **Duplex mismatch:** lato **half** → late collisions; lato **full** → runts e CRC. Funziona, ma lento sotto carico.
- Metodo: errori **÷** frame ricevuti, poi **`clear counters`** e guarda se crescono. Un numero assoluto da solo non dice niente.
- Cavi (L09): `a-100` su porta Gigabit → coppia danneggiata; CRC con duplex giusto → cavo, connettore, disturbi, distanza. Fibra (L10): `notconnect` → moduli o fibre sbagliati; CRC e potenza ricevuta bassa (`show interfaces transceiver`) → connettore sporco, distanza, curve.

---

<a id="l26_v"></a>
## 26.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L10, L11, L24 e L25. Annota la sicurezza, poi controlla nel paragrafo 26.11.

<a id="v-l26-01"></a>
### V-L26-01 · scelta singola

`show interfaces` mostra `FastEthernet0/9 is administratively down, line protocol is down (disabled)`. Qual è la causa?

- **A.** Il cavo è staccato.
- **B.** C'è un duplex mismatch.
- **C.** Lo switch ha spento la porta per una violazione.
- **D.** La porta è stata spenta con `shutdown`.

<a id="v-l26-02"></a>
### V-L26-02 · lettura di un output

Un PC nuovo ha una scheda Gigabit ed è collegato con un cavo di 20 m a una porta `10/100/1000BaseTX`. In `show interfaces status` la sua porta è `connected  1  a-full  a-100`. Qual è la causa più probabile, e che cosa fai?

<a id="v-l26-03"></a>
### V-L26-03 · abbinamento

Abbina il contatore al suo significato.

| Contatore | Significato |
| --- | --- |
| 1. runts | a. frame più lunghi del massimo consentito |
| 2. giants | b. frame più corti di 64 byte |
| 3. CRC | c. collisioni dopo i primi 64 byte del frame |
| 4. late collision | d. frame il cui FCS non corrisponde al contenuto |

<a id="v-l26-04"></a>
### V-L26-04 · calcolo

Dopo un azzeramento, una porta ha ricevuto 1.200.000 frame e contato 3.000 errori CRC. Qual è la proporzione di frame scartati? Ogni quanti frame ricevuti, in media, uno è rovinato?

<a id="v-l26-05"></a>
### V-L26-05 · scelta singola

Su un collegamento fra due switch, il lato A ha `speed 100`, il lato B `speed 10`, entrambi con `duplex full`. Che cosa succede?

- **A.** Il collegamento sale a 10 Mbit/s, la velocità più bassa.
- **B.** Il collegamento sale a 100 Mbit/s con molti errori.
- **C.** Il collegamento non si accende.
- **D.** Il collegamento sale, ma in half duplex.

<a id="v-l26-06"></a>
### V-L26-06 · vero o falso, con motivazione

«Su una porta che lavora in full duplex, il contatore `collisions` dovrebbe restare a zero.»

<a id="v-l26-07"></a>
### V-L26-07 · scenario

Una porta dello switch ha `a-half a-100` in `show interfaces status`. Il PC collegato è stato impostato a mano su 100 Mbit full duplex. Quale lato conta le late collisions, quale i runts? Qual è la correzione migliore?

<a id="v-l26-08"></a>
### V-L26-08 · scelta multipla (più risposte giuste)

Quali situazioni portano una porta in rame allo stato `notconnect`? Seleziona tutte le risposte corrette.

- **A.** Un connettore leggermente difettoso che produce qualche errore CRC.
- **B.** Velocità fissate diverse ai due capi.
- **C.** Un duplex mismatch.
- **D.** L'apparato collegato è senza corrente.
- **E.** Il cavo è staccato dal PC.

<a id="v-l26-09"></a>
### V-L26-09 · ripasso L25 · scelta singola

`show ip interface brief` mostra `Vlan99  192.168.10.226  YES manual up  down`. Qual è la causa più probabile?

- **A.** Nessuna porta attiva nella VLAN 99.
- **B.** Manca `ip default-gateway`.
- **C.** La SVI è in `shutdown`.
- **D.** Manca `ip domain-name`.

<a id="v-l26-10"></a>
### V-L26-10 · ripasso L10 · scenario

Il tecnico collega due switch in fibra. Da un capo mette un modulo SFP 1000BASE-SX, dall'altro un SFP 1000BASE-LX, con una fibra multimodale. Le due porte restano `notconnect`. Perché? Come si risolve?

<a id="v-l26-11"></a>
### V-L26-11 · ripasso L11 · scelta singola

Un runt è un frame più corto del minimo di Ethernet. Quanti byte misura quel minimo, dal MAC di destinazione all'FCS?

- **A.** 46
- **B.** 64
- **C.** 1500
- **D.** 1518

<a id="v-l26-12"></a>
### V-L26-12 · ripasso L24 · scelta singola

Vuoi riportare `Fa0/3` in automatico. In quale modalità scrivi `duplex auto`?

- **A.** `SW-STUDIO#`
- **B.** `SW-STUDIO(config)#`
- **C.** `SW-STUDIO(config-if)#`, dopo `interface FastEthernet0/3`
- **D.** `SW-STUDIO(config-line)#`

---

<a id="l26_s"></a>
## 26.11 Soluzioni ragionate

<a id="s-v-l26-01"></a>
### Soluzione V-L26-01

**Risposta corretta: D.**

- **A.** Un cavo staccato dà `down`, `down (notconnect)`.
- **B.** Con un duplex mismatch la porta è `up/up`, con errori.
- **C.** Sarebbe `err-disabled`.
- **D.** Corretta: `administratively down` vuol dire spenta dalla configurazione.

Rileggi la tabella 26.1.

<a id="s-v-l26-02"></a>
### Soluzione V-L26-02

La porta e il PC sanno andare a 1 Gbit/s, la distanza è ben sotto i 100 m, eppure hanno **negoziato 100**: la causa più probabile è il **cavo**, con una coppia danneggiata, un connettore montato male o un vecchio cavo con due sole coppie (L09). Si sostituisce il cavo (o si rifà il connettore) e si ricontrolla che diventi `a-1000`. Rileggi [26.7](#l26_7) e [9.6 in L09](L09_rame.md#l09_6).

<a id="s-v-l26-03"></a>
### Soluzione V-L26-03

**1–b, 2–a, 3–d, 4–c.**

<a id="s-v-l26-04"></a>
### Soluzione V-L26-04

3.000 / 1.200.000 = 0,0025 = **0,25%**; 1.200.000 / 3.000 = **400**: in media un frame rovinato ogni **400**. Su un collegamento in rame sano dovrebbe essere zero: va cercata la causa. Rileggi ES-L26-01.

<a id="s-v-l26-05"></a>
### Soluzione V-L26-05

**Risposta corretta: C.**

- **A.** Con le velocità fissate nessuno dei due negozia, e non c'è un «accordo al ribasso».
- **B.** Due segnali a velocità diverse non si capiscono: niente collegamento.
- **C.** Corretta: `notconnect` da tutte e due le parti.
- **D.** Il ripiego su half riguarda il duplex, quando un lato negozia e l'altro no.

<a id="s-v-l26-06"></a>
### Soluzione V-L26-06

**Vero.** In full duplex si trasmette e si riceve contemporaneamente, su canali separati: le collisioni non esistono. Collisioni su una porta in full sono il segno di un problema (o di un contatore rimasto da un periodo in half). Rileggi [12.5 in L12](L12_switch.md#l12_5) e la tabella 26.3.

<a id="s-v-l26-07"></a>
### Soluzione V-L26-07

Lo **switch** è in half (`a-half`: ha negoziato senza ricevere risposta dal PC e ha scelto half), il **PC** è in full. Lo switch, lato half, conta **collisioni e late collisions**; il PC, lato full, conta **runts** ed errori **CRC**. Correzione migliore: rimettere **in automatico** la scheda del PC: lo switch è già in `auto`, e i due si accorderanno su `a-full a-100`. È la situazione di CT-L26-01, ma qui il prefisso `a-` toglie un dubbio: la porta dello switch non è fissata a mano.

<a id="s-v-l26-08"></a>
### Soluzione V-L26-08

**Risposte corrette: B, D, E.**

- **A.** Un difetto leggero produce errori ma il collegamento resta su; se peggiora, la porta può cominciare a cadere e risalire.
- **B.** Corretta: le velocità non si parlano.
- **C.** Con un duplex mismatch il collegamento è su (`connected`), con errori.
- **D.** Corretta: una scheda senza corrente non manda segnale. (Un PC soltanto spento, ma con la spina inserita, a volte tiene accesa la scheda di rete, e il collegamento resta su.)
- **E.** Corretta: niente segnale.

<a id="s-v-l26-09"></a>
### Soluzione V-L26-09

**Risposta corretta: A.**

- **A.** Corretta: la SVI è accesa ma nessuna porta della sua VLAN è attiva.
- **B.** Il gateway non influisce sullo stato della SVI.
- **C.** In quel caso vedresti `administratively down`.
- **D.** Il dominio serve per le chiavi di SSH, non per la SVI.

Rileggi [25.5 in L25](L25_configurazione_base_ssh.md#l25_5).

<a id="s-v-l26-10"></a>
### Soluzione V-L26-10

I moduli **devono combaciare**: SX e LX usano luce di lunghezza d'onda diversa e sono pensati per fibre diverse (SX multimodale, LX soprattutto monomodale). Il ricevitore di un capo non capisce il trasmettitore dell'altro, e il collegamento non si accende. Si risolve mettendo due moduli **uguali** adatti alla fibra posata: con la multimodale e distanze entro circa 550 m, due **1000BASE-SX**. Rileggi [10.6 in L10](L10_fibra_e_moduli.md#l10_6).

<a id="s-v-l26-11"></a>
### Soluzione V-L26-11

**Risposta corretta: B.**

- **A.** 46 byte è il minimo dei **dati**, non del frame.
- **B.** Corretta: 46 di dati + 18 di intestazione e FCS = 64.
- **C.** 1500 è il massimo dei dati (MTU).
- **D.** 1518 è il frame **massimo**: sopra, si parla di giants.

Rileggi [11.2 in L11](L11_ethernet_frame_mac.md#l11_2).

<a id="s-v-l26-12"></a>
### Soluzione V-L26-12

**Risposta corretta: C.**

- **A.** Nella EXEC privilegiata si guarda e si salva, non si configura.
- **B.** Velocità e duplex sono impostazioni di una porta: serve la modalità di interfaccia.
- **C.** Corretta.
- **D.** La modalità di linea riguarda console e accessi remoti.

Rileggi [24.4 in L24](L24_ios.md#l24_4).

---

<a id="l26_k"></a>
## 26.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L26-01 | Che cosa dicono le due parole dello stato di un'interfaccia? | La prima il livello 1 (segnale), la seconda il livello 2 (protocollo) |
| K-L26-02 | `notconnect`, `disabled`, `err-disabled`? | Nessun collegamento fisico; spenta con `shutdown`; spenta da una protezione |
| K-L26-03 | Che cosa vuol dire `a-full a-100`? | Duplex e velocità negoziati automaticamente |
| K-L26-04 | Lato fisso in full, lato automatico: che cosa succede? | L'automatico rileva la velocità ma sceglie half duplex (a 10/100): duplex mismatch |
| K-L26-05 | Velocità fissate diverse ai due capi? | Il collegamento non si accende |
| K-L26-06 | Duplex mismatch: chi conta che cosa? | Lato half: late collisions. Lato full: runts ed errori CRC |
| K-L26-07 | Runt e giant? | Runt: frame sotto i 64 byte. Giant: sopra il massimo (1518 byte) |
| K-L26-08 | Che cos'è una late collision? | Una collisione dopo i primi 64 byte: duplex mismatch o cavo oltre 100 m |
| K-L26-09 | Come si giudica un contatore di errori? | Errori ÷ frame ricevuti, poi `clear counters` e si guarda se cresce |
| K-L26-10 | `a-100` su una porta Gigabit con un PC Gigabit? | Probabile coppia danneggiata o cavo con due sole coppie (L09) |

---

<a id="l26_f"></a>
## Fonti della lezione

- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*: clausola 28 (autonegoziazione e rilevamento parallelo), clausola 40 (1000BASE-T, autonegoziazione obbligatoria), clausola 4 (CSMA/CD, finestra di collisione di 512 bit).
- Cisco, *Troubleshoot Switch Port and Interface Problems* (documento 12027, 3/11/2023; significato dei contatori di `show interfaces` e cause tipiche).
- Cisco, *Configure and Verify Ethernet 10/100/1000Mb Half/Full Duplex Auto-Negotiation* (documento 10561, 6/11/2025; comportamento con un lato fisso e uno automatico).
- Cisco, *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)* e *Interface and Hardware Components Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* (`speed`, `duplex`, `show interfaces status`, `show interfaces transceiver`).
- Cisco IOS, *Interface and Hardware Component Command Reference*, comando `show interfaces`.
- Cisco, *Troubleshoot Catalyst Switches to NIC Compatibility Issues* (documento 17053, 27/10/2009; tabella 1: velocità fissate diverse, nessun collegamento; 100 full contro auto, duplex mismatch). <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/17053-46.html>.
- IEEE, *802.3 Interpretation 2-07/05* (1000BASE-T richiede l'autonegoziazione anche quando si vuole solo il gigabit). <https://grouper.ieee.org/groups/802/3/interp/interp-2-0705.pdf>.
- Cisco Press, *Routing Concepts*, 1/1/2018 (interfacce del router spente per impostazione predefinita). <https://www.ciscopress.com/articles/article.asp?p=2756479&seqNum=4>.
- Cisco Networking Academy, guida in linea di Packet Tracer, [domande frequenti](https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm) (con un duplex mismatch il collegamento non si accende; niente statistiche delle porte).
- QNX, *User's Guide* 6.6, [voce *Late collision*](https://www.qnx.com/developers/docs/6.6.0.update/com.qnx.doc.neutrino.user_guide/topic/hardware_Late_collision.html) (di norma le schede non ritrasmettono i frame persi per una collisione tardiva).
- Cisco Networking Academy, Packet Tracer: limiti della simulazione dei contatori di errore e del duplex.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivi 1.1, 2.1.a e 2.4.

I numeri dei contatori sono costruiti per l'esempio e ricontrollati (somme e proporzioni). Lo Studio Moretti e la Ferramenta Gatti sono inventati. Il comportamento di `speed 1000` sulle porte in rame e il formato di `show interfaces transceiver` cambiano fra modelli e versioni di IOS.

---

[← Lezione 25 · Configurazione di base e accesso SSH](L25_configurazione_base_ssh.md) · [Indice](../README.md#indice) · [Lezione 27 · VLAN e porte di accesso →](L27_vlan.md)
