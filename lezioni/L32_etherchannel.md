<a id="l32"></a>
# Lezione 32 · EtherChannel e LACP

*Parte IV · Le mani sugli apparati*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti, laboratorio compreso. La pausa naturale è dopo il paragrafo 32.4. |
| **Ti serve** | Quaderno. Per il paragrafo 32.8, Packet Tracer e il file `L31_rapid.pkt`. |
| **Prima di questa lezione** | [L28 Trunk 802.1Q](L28_trunk.md) (trunk, VLAN nativa, VLAN ammesse) e [L31 Rapid PVST+ in pratica](L31_rapid_pvst.md) (ruoli delle porte, porte alternate). Ripassa anche gli spareggi di [L30](L30_stp.md#l30_5). |
| **Esame CCNA v2.0** | 2.1.c: port-channel/EtherChannel LACP di livello 2 e di livello 3. 2.2: port channel e LACP anche verso gli host (per esempio un server). |

**Alla fine di questa lezione saprai:**

1. spiegare perché due cavi fra gli stessi switch non raddoppiano la banda, se non diventano un **EtherChannel**;
2. scegliere fra **LACP** (*active*, *passive*), **PAgP** e il modo **`on`**, e prevedere quali combinazioni formano il canale;
3. elencare i **requisiti di compatibilità** delle porte di un canale;
4. configurare e verificare un **port-channel** di livello 2 (trunk) e di livello 3, leggendo `show etherchannel summary`;
5. spiegare il **bilanciamento del carico** per flusso e perché una sola conversazione non supera la velocità di un cavo.

---

<a id="l32_1"></a>
## 32.1 Il problema di oggi: il collegamento fra switch è saturo

Marta vuole una copia di tutto fuori dall'ufficio: ogni sera, oltre al backup nel cloud (L06), il server del gestionale e il videoregistratore delle telecamere (L29) copieranno i dati su un disco di rete nel magazzino. Il disco starà lontano dall'ufficio, ma nella **stessa VLAN** del gestionale, la 10: una VLAN non dipende dal posto (L27). Due flussi pesanti, che nella rete nuova passeranno entrambi sul collegamento fra `SW1-UFFICIO` e `SW2-MAGAZZINO`.

Il tecnico vuole sapere prima se il collegamento regge. Sul banco di prova collega a SW1 un server e a SW2 un disco di rete, e lancia una copia lunga. Tu guardi la porta di SW1:

```
SW1-UFFICIO# show interfaces gigabitEthernet0/1
GigabitEthernet0/1 is up, line protocol is up (connected)
  …
  MTU 1500 bytes, BW 1000000 Kbit/sec, DLY 10 usec,
     reliability 255/255, txload 241/255, rxload 3/255
  …
```

`txload 241/255` vuol dire che il traffico **in uscita** usa circa il 95% della capacità (241 ÷ 255). Una copia sola riempie quasi il collegamento: con due insieme, e gli utenti che lavorano, non basterebbe.

«Facile», dice il tecnico. «Le porte `Gi0/2` le avevamo tenute da parte apposta, su tutti e due. Mettiamo il secondo cavo.» Togli le due porte dal parcheggio (L29), le configuri come trunk identiche alla prima, le accendi, colleghi il cavo e lanci **due** copie insieme, da due macchine diverse. Niente: la `Gi0/1` è piena, sulla `Gi0/2` non passa quasi niente.

(Nella storia anche le porte verso i server sono a 1 Gbit/s; sul 2960 di Packet Tracer le `Fa` si fermano a 100 Mbit/s, e numeri così alti non li vedresti.)

<a id="l32_p"></a>
### Prova a indovinare

<a id="p-l32-01"></a>
**Prova a indovinare · P-L32-01** · *previsione*

Perché il secondo cavo non ha cambiato niente?

- **A.** Il secondo cavo è difettoso.
- **B.** Rapid PVST+ ha messo una delle due porte di SW2 in *discarding*: due cavi paralleli sono un anello.
- **C.** Il traffico si divide già fra i due cavi, ma il server non va più veloce.
- **D.** Lo switch usa sempre e solo la prima porta configurata.

<a id="p-l32-02"></a>
**Prova a indovinare · P-L32-02** · *previsione*

Fra un attimo i due cavi diventeranno un canale unico da 2 Gbit/s. Una sola copia di un grande file, da un PC a un server, a che velocità potrà andare al massimo?

- **A.** 2 Gbit/s: il canale li somma.
- **B.** 1 Gbit/s: una conversazione usa un solo cavo.
- **C.** 500 Mbit/s: metà per cavo.
- **D.** Dipende dalla root di STP.

Le risposte arriveranno nei paragrafi 32.2 e 32.6.

<a id="l32_r"></a>
### Cosa ti serve già sapere

<a id="r-l32-01"></a>
**Controllo lampo · R-L32-01**

Quali due impostazioni di un trunk devono coincidere ai due capi perché le VLAN arrivino giuste?

<details>
<summary>Riscontro</summary>

La **VLAN nativa** e l'elenco delle **VLAN ammesse** (oltre, ovviamente, al modo trunk su entrambi i lati). Rileggi [28.5 in L28](L28_trunk.md#l28_5).

</details>

<a id="r-l32-02"></a>
**Controllo lampo · R-L32-02**

Due cavi di pari velocità collegano SW2 alla root SW1. Costo uguale, vicino uguale. Che cosa decide quale porta di SW2 diventa root port?

<details>
<summary>Riscontro</summary>

Il port ID **della porta del vicino** da cui arriva la BPDU: priorità, poi numero più basso. Rileggi [30.5 in L30](L30_stp.md#l30_5).

</details>

<a id="r-l32-03"></a>
**Controllo lampo · R-L32-03**

In Rapid PVST+, che cosa fa una porta `Altn BLK`?

<details>
<summary>Riscontro</summary>

È una strada di riserva verso la root: riceve le BPDU ma **non inoltra** i frame degli utenti finché non deve sostituire la root port. Rileggi [31.2 in L31](L31_rapid_pvst.md#l31_2).

</details>

---

<a id="l32_2"></a>
## 32.2 Più cavi, un solo canale

Guarda che cosa dice SW2 dopo il secondo cavo:

```
SW2-MAGAZZINO# show spanning-tree vlan 10 | begin Interface
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Fa0/23              Desg FWD 19        128.23   P2p
Gi0/1               Root FWD 4         128.25   P2p
Gi0/2               Altn BLK 4         128.26   P2p
```

Ecco la risposta a **P-L32-01**: è la **B**. Due cavi paralleli fra gli stessi switch sono un **anello**, il più piccolo possibile, e Rapid PVST+ fa il suo lavoro: tiene la `Gi0/1` come root port (riceve le BPDU dalla `Gi0/1` di SW1, port ID `128.25`, che batte `128.26`) e mette la `Gi0/2` in riserva. Il cavo non è difettoso (**A**): la porta è accesa e riceve BPDU. Il traffico non si divide (**C**): una porta `BLK` non inoltra niente. E non è una regola fissa sulla «prima porta» (**D**): è lo spareggio di L30, che con altri collegamenti potrebbe scegliere diversamente.

Serve un modo per dire agli switch: «questi due cavi sono **un solo collegamento**». È l'**EtherChannel**: più porte fisiche dello stesso tipo, raggruppate in un'unica **interfaccia logica** chiamata **port-channel** (in IOS `interface Port-channel1`, abbreviata `Po1`). Lo standard IEEE si chiama *link aggregation* (aggregazione di collegamenti), nato come 802.3ad e oggi IEEE 802.1AX.

Che cosa cambia:

- **STP vede una porta sola**, `Po1`: niente anello, niente porta bloccata. Tutti i cavi del canale lavorano.
- **La banda si somma**: due cavi da 1 Gbit/s fanno un canale da 2 Gbit/s, da dividere fra tutte le conversazioni.
- **Se un cavo si rompe**, il canale resta su: il traffico passa da solo sui cavi rimasti, di solito in una frazione di secondo, e STP non deve sbloccare una porta di riserva. Attenzione però: con meno banda, su molti switch il **costo** STP di `Po1` sale. Nella nostra rete i ruoli delle porte non cambiano; dove c'è un'altra strada di costo simile, STP potrebbe passare a quella.
- **Si configura una volta**: le impostazioni di trunk si danno all'interfaccia `Po1` e valgono per tutti i membri.

Un canale può avere fino a **8 porte attive**. Tutti i membri collegano gli stessi due apparati (con un'eccezione per gli switch «impilati», di cui non ci occupiamo qui).

<a id="f-l32-01"></a>
**Figura 32.1**

![Due switch collegati da due cavi. Senza EtherChannel, lo spanning tree blocca uno dei due cavi. Con EtherChannel i due cavi formano un'unica interfaccia logica, Port-channel1, da 2 gigabit al secondo: lo spanning tree vede un solo collegamento e le conversazioni si distribuiscono sui due cavi. Se un cavo si interrompe, il traffico passa sull'altro senza fermare il canale.](../figure/L32/F-L32-01.svg)

Due cavi fra SW1 e SW2: da soli, STP ne blocca uno; uniti in un EtherChannel diventano un unico collegamento logico, e lavorano tutti e due.

<a id="q-l32-01"></a>
**Ferma e prova · Q-L32-01** · *scelta multipla (più risposte giuste)*

Quali affermazioni su un EtherChannel di due cavi da 1 Gbit/s sono vere? Seleziona tutte le risposte corrette.

- **A.** STP lo tratta come un'unica porta.
- **B.** Se si rompe un cavo, il canale continua a funzionare con l'altro.
- **C.** STP blocca uno dei due membri, per sicurezza.
- **D.** La capacità complessiva, sommando tutte le conversazioni, arriva a 2 Gbit/s.
- **E.** I due cavi possono andare a due switch diversi qualsiasi.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D.**

- **A.** Corretta.
- **B.** Corretta.
- **C.** STP vede solo `Po1`: non ha membri da bloccare.
- **D.** Corretta, come somma di più conversazioni (32.6).
- **E.** I membri collegano gli stessi due apparati.

</details>

---

<a id="l32_3"></a>
## 32.3 Come si mettono d'accordo: LACP, PAgP e `on`

I due switch devono essere d'accordo su quali porte formano il canale. Se uno raggruppa i cavi e l'altro no, si torna all'anello. Per questo di solito si usa un **protocollo di negoziazione**, che verifica che dall'altra parte ci sia davvero lo stesso canale.

- **LACP** (*Link Aggregation Control Protocol*): lo **standard** IEEE. Funziona fra apparati di marche diverse e con i server. È quello da usare, ed è quello che chiede l'esame.
- **PAgP** (*Port Aggregation Protocol*): il vecchio protocollo **proprietario** Cisco. Lo trovi ancora negli apparati datati.
- **`on`**: **nessuna** negoziazione. La porta entra nel canale e basta, senza chiedere niente all'altro lato.

<a id="t-l32-01"></a>
**Tabella 32.1 · T-L32-01** · i modi di `channel-group`

| Modo | Protocollo | Che cosa fa |
| --- | --- | --- |
| `active` | LACP | **propone** il canale: manda messaggi LACP |
| `passive` | LACP | **risponde** se l'altro propone, ma non propone mai |
| `desirable` | PAgP | propone il canale |
| `auto` | PAgP | risponde se l'altro propone |
| `on` | nessuno | forma il canale senza negoziare |

<a id="t-l32-02"></a>
**Tabella 32.2 · T-L32-02** · quali combinazioni formano il canale

| Lato A | Lato B | Canale? |
| --- | --- | --- |
| `active` | `active` | **sì** |
| `active` | `passive` | **sì** |
| `passive` | `passive` | **no**: nessuno propone |
| `desirable` | `desirable` o `auto` | **sì** |
| `auto` | `auto` | **no** |
| `on` | `on` | **sì**, senza controlli |
| `on` | `active` o `desirable` | **no**: il lato `on` non parla nessun protocollo |
| LACP (qualsiasi) | PAgP (qualsiasi) | **no**: lingue diverse |

La regola da ricordare: **almeno uno dei due deve proporre**, e tutti e due devono parlare lo **stesso** protocollo. Il modo `on` va solo con `on`.

> **Errore tipico · «`on` è più semplice».** Lo è, finché tutto è giusto. Ma se dall'altra parte il canale non c'è, o un cavo finisce sulla porta sbagliata, il lato `on` inoltra lo stesso come se il canale esistesse, e si possono creare anelli o traffico che sparisce. Con LACP, una porta che non trova il partner giusto **non entra** nel canale. Molti switch Cisco hanno una protezione contro questo errore (*EtherChannel misconfig guard*, che può mettere le porte in err-disabled), ma la scelta giusta è usare LACP.

<a id="q-l32-02"></a>
**Ferma e prova · Q-L32-02** · *scelta singola*

SW1 ha le porte del canale in `passive`. Che cosa devi configurare su SW2 perché il canale si formi con LACP?

- **A.** `active`
- **B.** `passive`
- **C.** `on`
- **D.** `desirable`

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: `active` propone, `passive` risponde.
- **B.** Due `passive` aspettano entrambi che l'altro proponga: il canale non nasce.
- **C.** `on` non parla LACP: SW1 non riceverebbe mai una proposta.
- **D.** `desirable` è PAgP: protocollo diverso.

</details>

> **Sotto il cofano · Chi parla e quanto spesso.** I messaggi LACP (*LACPDU*) viaggiano in frame multicast verso `0180.c200.0002`, di solito ogni 30 secondi (o ogni secondo, nella modalità veloce). Contengono, fra l'altro, l'identità dell'apparato (priorità di sistema e MAC) e una «chiave» che dice quali porte possono stare insieme. Se un canale ha più di 8 porte compatibili, LACP ne tiene 8 attive e le altre pronte a subentrare (*hot-standby*). Il numero del canale (`channel-group 1`) ha valore solo **locale**: non deve coincidere con quello dell'altro switch, anche se per ordine conviene usare lo stesso.

---

<a id="l32_4"></a>
## 32.4 I requisiti: porte gemelle

Le porte di un canale devono essere **identiche** nelle impostazioni che contano. Se una è diversa, lo switch la tiene **fuori** dal canale (la sospende) e lo scrive nel log.

<a id="t-l32-03"></a>
**Tabella 32.3 · T-L32-03** · che cosa deve coincidere fra le porte di un canale

| Impostazione | Esempio di errore |
| --- | --- |
| velocità e duplex | una porta forzata a 100 Mbit/s, l'altra a 1 Gbit/s |
| modo della porta (accesso o trunk) | una in `access`, l'altra in `trunk` |
| per le porte di accesso: la VLAN | una in VLAN 10, l'altra in VLAN 20 |
| per i trunk: VLAN nativa e VLAN ammesse | nativa 999 su una, 1 sull'altra |
| livello: tutte di livello 2 o tutte di livello 3 | una con `no switchport`, l'altra no |

E, naturalmente, lo stesso protocollo e modi compatibili ai due capi (T-L32-02). Un esempio di messaggio, per una porta con la VLAN nativa sbagliata (la seconda porta citata è una di quelle già nel canale; in alcune versioni al suo posto può comparire il canale, `Po1`):

```
%EC-5-CANNOT_BUNDLE2: Gi0/2 is not compatible with Gi0/1 and will be suspended (native vlan …)
```

Il consiglio pratico: **prima** rendi identiche le porte, **poi** le metti nel canale. E una volta formato il canale, cambia le impostazioni sull'interfaccia `Port-channel`, non sui singoli membri: IOS le copia su tutti.

<a id="q-l32-03"></a>
**Ferma e prova · Q-L32-03** · *trova l'errore*

Un collega prepara un canale su SW2 e si lamenta che la `Gi0/2` non entra. Trova il motivo.

```
interface GigabitEthernet0/1
 switchport trunk native vlan 999
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet0/2
 switchport mode trunk
 channel-group 1 mode active
```

<details>
<summary>Riscontro</summary>

Sulla `Gi0/2` manca `switchport trunk native vlan 999`: la sua VLAN nativa è la 1, quella della `Gi0/1` è la 999. Le porte non sono gemelle, e la `Gi0/2` viene **sospesa** (lettera `s` in `show etherchannel summary`, 32.5). Si corregge aggiungendo la riga mancante alla `Gi0/2`.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: quali due modi LACP esistono, e quale combinazione non funziona? Perché il modo `on` è rischioso?

---

<a id="l32_5"></a>
## 32.5 Il Port-channel1 del banco di prova

Il progetto deciso con il tecnico: le `Gi0/1` e `Gi0/2` di SW1 e SW2 formano **`Port-channel1`**, trunk, con **LACP** in modo `active` ai due capi. Su ciascun switch:

```
SW1-UFFICIO(config)# interface range gigabitEthernet0/1 - 2
SW1-UFFICIO(config-if-range)# switchport mode trunk
SW1-UFFICIO(config-if-range)# switchport trunk native vlan 999
SW1-UFFICIO(config-if-range)# switchport trunk allowed vlan 10,20,30,40,50,60,99,999
SW1-UFFICIO(config-if-range)# switchport nonegotiate
SW1-UFFICIO(config-if-range)# channel-group 1 mode active
Creating a port-channel interface Port-channel 1

SW1-UFFICIO(config-if-range)# end
```

Su SW2 gli stessi comandi, con il prompt `SW2-MAGAZZINO`. Le impostazioni di trunk sono quelle di L28 e L29, ripetute su tutte e due le porte **prima** di `channel-group`, così sono gemelle per costruzione. Bastava anche `passive` su un lato; `active` su entrambi è la scelta più diffusa, perché il canale nasce qualunque cosa decida l'altro lato fra i due modi LACP.

Pochi secondi dopo compaiono i messaggi che l'interfaccia `Port-channel1` è salita:

```
%LINK-3-UPDOWN: Interface Port-channel1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up
```

**La verifica principale** è `show etherchannel summary`:

```
SW1-UFFICIO# show etherchannel summary
Flags:  D - down        P - bundled in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator

        M - not in use, minimum links not met
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port

Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(P)
```

Le lettere fra parentesi sono la parte importante. Le più usate:

<a id="t-l32-04"></a>
**Tabella 32.4 · T-L32-04** · le lettere di `show etherchannel summary`

| Lettera | Significato | Dove la trovi |
| --- | --- | --- |
| **S** | *Layer2*: canale di livello 2 | accanto al port-channel |
| **R** | *Layer3*: canale di livello 3 | accanto al port-channel |
| **U** | *in use*: il canale è attivo | accanto al port-channel |
| **D** | *down*: giù | port-channel o porta |
| **P** | *bundled in port-channel*: la porta è nel canale e lavora | accanto alla porta |
| **I** | *stand-alone*: la porta lavora da sola, fuori dal canale (per esempio, su alcuni switch: dall'altra parte nessuno parla LACP) | accanto alla porta |
| **s** | *suspended*: porta sospesa, di solito perché non è gemella delle altre; su alcuni switch anche perché dall'altra parte nessuno parla LACP | accanto alla porta |
| **H** | *Hot-standby*: porta LACP di riserva, oltre le 8 attive | accanto alla porta |
| **w** | *waiting to be aggregated*: in attesa di entrare | accanto alla porta |

Quindi `Po1(SU)` è un canale di livello 2 attivo, e `Gi0/1(P)` `Gi0/2(P)` dicono che entrambe le porte ci sono dentro. Un canale che non funziona si riconosce a colpo d'occhio: `Po1(SD)`, con le porte in `(I)`, `(s)` o `(D)`. Le versioni recenti di IOS XE aggiungono qualche lettera all'elenco; quelle della tabella restano le stesse. Attenzione alle maiuscole: **S** e **s** sono due cose diverse.

**Altre verifiche utili:**

- `show interfaces port-channel 1`: fra le prime righe, `BW 2000000 Kbit/sec` (2 Gbit/s) e, più sotto, `Members in this channel: Gi0/1 Gi0/2`.
- `show interfaces trunk`: ora il trunk è `Po1`, non più le due `Gi`.
- `show lacp neighbor`: le porte del vicino con cui LACP si è accordato.
- `show spanning-tree vlan 10`: al posto di `Gi0/1` e `Gi0/2` compare una sola riga, `Po1`, root port di SW2. Il suo **costo** con i costi corti è **3** (il valore che IOS assegna a un canale di 2 Gbit/s); con i costi lunghi sarebbe 10.000 (20 Tbit/s ÷ 2 Gbit/s). Per SW3 non cambia niente: la strada diretta (19) batte ancora quella da SW2 (19 + 3 = 22), e la `Gi0/2` di SW3 resta alternate.

**Ora la root guard su SW2.** In [31.7](L31_rapid_pvst.md#l31_7) l'avevi rimandata: con un cavo solo fra SW1 e SW2, la rottura di quel cavo avrebbe isolato il magazzino. Adesso, se si rompe un cavo, `Po1` resta su, SW2 tiene la sua root port e la guardia non scatta. Il tecnico ti fa completare il lavoro, sulle due porte verso SW3:

```
SW1-UFFICIO(config)# interface fastEthernet0/23
SW1-UFFICIO(config-if)# spanning-tree guard root
```

```
SW2-MAGAZZINO(config)# interface fastEthernet0/23
SW2-MAGAZZINO(config-if)# spanning-tree guard root
```

Il rischio è diventato piccolo, non nullo: se si rompono **tutti e due** i cavi, o qualcuno sbaglia la configurazione del canale e `Po1` va giù, il magazzino resta isolato anche se il cavo verso SW3 è sano. Conviene far passare i due cavi per strade diverse, e ricordarsi della guardia quando si cerca quel guasto.

<a id="es-l32-01"></a>
**Esempio svolto · ES-L32-01** · leggere un canale che non va

Un'altra prova, con un errore voluto:

```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(s)
```

1. `Po1(SU)`: il canale è di livello 2 e **attivo**, quindi almeno una porta lavora.
2. `Gi0/1(P)`: nel canale.
3. `Gi0/2(s)`: **sospesa**. La causa tipica è una porta non gemella (T-L32-03). Si cerca nel log (`%EC-5-CANNOT_BUNDLE2`) e si confrontano le due configurazioni.
4. Conseguenza: il canale funziona, ma a **1 Gbit/s**. Nessuno se ne accorge finché il carico non sale.

**Il ragionamento in breve:** prima la lettera del port-channel (livello e stato), poi quella di ogni porta.

---

<a id="l32_6"></a>
## 32.6 Bilanciamento del carico: per flusso, non per frame

Come decide lo switch su quale cavo mandare un frame? Non li alterna uno per uno: i frame di una stessa conversazione arriverebbero in disordine. Calcola invece un piccolo numero (un *hash*) a partire da alcuni campi del frame, per esempio gli indirizzi, e da quel numero sceglie il cavo. Frame con gli stessi campi danno lo stesso numero, quindi vanno **sempre sullo stesso cavo**: l'ordine è salvo.

Ecco la risposta a **P-L32-02**: è la **B**. Una sola copia di un file è una sola conversazione, con gli stessi indirizzi in tutti i frame: viaggia su **un solo cavo**, a 1 Gbit/s al massimo. Il canale da 2 Gbit/s (**A**) è la somma delle conversazioni, non la velocità di ognuna. Non si spezza a metà per cavo (**C**). E STP (**D**) vede il canale come un'unica porta: non decide la ripartizione.

Il criterio si sceglie in configurazione globale, uguale per tutti i canali dello switch:

```
SW1-UFFICIO(config)# port-channel load-balance src-dst-ip
```

```
SW1-UFFICIO# show etherchannel load-balance
EtherChannel Load-Balancing Configuration:
        src-dst-ip

EtherChannel Load-Balancing Addresses Used Per-Protocol:
Non-IP: Source XOR Destination MAC address
  IPv4: Source XOR Destination IP address
  IPv6: Source XOR Destination IP address
```

<a id="t-l32-05"></a>
**Tabella 32.5 · T-L32-05** · criteri di bilanciamento comuni

| Criterio | Usa | Si distribuisce bene quando… |
| --- | --- | --- |
| `src-mac` | MAC di origine | ci sono molti mittenti diversi |
| `dst-mac` | MAC di destinazione | ci sono molte destinazioni diverse |
| `src-dst-mac` | entrambi i MAC | in generale, nel solo livello 2 |
| `src-ip` / `dst-ip` | IP di origine / destinazione | come sopra, con gli IP |
| `src-dst-ip` | entrambi gli IP | in generale: è la scelta più equilibrata |

Il valore predefinito dipende dalla piattaforma: sui 2960 è `src-mac`, su altri Catalyst è diverso (sui 6500, per esempio, `src-dst-ip`). Alcuni modelli possono usare anche le porte TCP e UDP. Verificalo sempre con `show etherchannel load-balance`.

Perché importa? Pensa alle copie serali dell'officina. Il gestionale manda verso **un** disco: con qualunque criterio della tabella, un cavo solo. Anche il videoregistratore manda allo stesso disco: con `dst-mac` o `dst-ip` la destinazione è identica, e le due copie finirebbero sullo **stesso** cavo; con `src-dst-ip` le coppie sono due, e **possono** finire su cavi diversi (non è garantito: con due soli flussi l'hash può dare lo stesso risultato). Il canale rende di più quando i flussi sono **molti**: copie, telefoni, PC, tutti insieme.

> **Nel mondo reale · Due, quattro, otto.** Molti switch Cisco distribuiscono l'hash su 8 «cassetti» assegnati ai membri del canale. Con 2, 4 o 8 cavi i cassetti si dividono in parti uguali; con 3, due cavi ne ricevono 3 e il terzo 2, e il carico è meno equilibrato. Per questo i canali si fanno di solito con 2, 4 o 8 porte.

<a id="q-l32-04"></a>
**Ferma e prova · Q-L32-04** · *scelta singola*

Canale di 2 cavi, criterio `src-dst-ip`. Dieci telecamere con indirizzi diversi mandano video allo stesso registratore. Che cosa ti aspetti?

- **A.** Tutto il traffico su un cavo, perché la destinazione è una sola.
- **B.** Il traffico distribuito, in modo non necessariamente identico, sui due cavi.
- **C.** Ogni frame di ogni telecamera alternato fra i due cavi.
- **D.** Il canale si ferma perché le destinazioni sono troppo poche.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Con `src-dst-ip` conta la **coppia** origine-destinazione: dieci origini diverse danno dieci coppie.
- **B.** Corretta: ogni telecamera finisce su un cavo, e le dieci si ripartiscono fra i due, non per forza cinque e cinque.
- **C.** I frame di una conversazione restano sempre sullo stesso cavo.
- **D.** Il numero di destinazioni non ferma niente.

</details>

---

<a id="l32_7"></a>
## 32.7 EtherChannel di livello 3

Finora il canale era un **trunk**: un collegamento di livello 2. Ma esistono apparati che lavorano anche al livello 3, i router e gli **switch multilayer** (switch che sanno anche instradare, li vedrai in L36). Fra due di questi il canale può essere un collegamento **di livello 3**: il port-channel non è un trunk, ma un'interfaccia con un **indirizzo IP**, come la porta di un router.

La differenza principale nei comandi è **`no switchport`**, che trasforma le porte di uno switch multilayer in porte di livello 3. Va data alle porte **prima** di `channel-group`.

<a id="cg-l32-01"></a>
**Caso guidato · CG-L32-01** · il canale fra i due core del centro logistico

*Caso inventato.* Un centro logistico ha due switch multilayer, `CORE-A` e `CORE-B`, collegati dalle porte `Gi1/0/1` e `Gi1/0/2`. Vogliono un canale di livello 3 con LACP, rete `10.20.0.0/30`, `CORE-A` con `.1`. Completa la configurazione di `CORE-A`.

```
CORE-A(config)# interface range gigabitEthernet1/0/1 - 2
CORE-A(config-if-range)# ____________
CORE-A(config-if-range)# channel-group 2 mode ______
CORE-A(config-if-range)# exit
CORE-A(config)# interface port-channel 2
CORE-A(config-if)# ip address ____________ ____________
```

Poi: che cosa ti aspetti di vedere in `show etherchannel summary` accanto a `Po2` e alle due porte?

<details>
<summary>Riscontro</summary>

```
CORE-A(config)# interface range gigabitEthernet1/0/1 - 2
CORE-A(config-if-range)# no switchport
CORE-A(config-if-range)# channel-group 2 mode active
CORE-A(config-if-range)# exit
CORE-A(config)# interface port-channel 2
CORE-A(config-if)# ip address 10.20.0.1 255.255.255.252
```

`no switchport` rende le porte di livello 3; il port-channel creato da porte di livello 3 è anch'esso di livello 3, e l'indirizzo va **sul port-channel**, non sui membri. Su `CORE-B` lo stesso, con `10.20.0.2`. In `show etherchannel summary`: **`Po2(RU)`**, cioè livello 3 (**R**) e in uso (**U**), con `Gi1/0/1(P)` e `Gi1/0/2(P)`. Un `ping 10.20.0.2` da `CORE-A` conferma che il collegamento funziona.

</details>

> **Nel mondo reale · Il canale verso un server.** L'obiettivo 2.2 cita port channel e LACP anche verso gli **host**. Un server o un host di virtualizzazione con due schede di rete può raggrupparle (il sistema operativo lo chiama spesso *bonding* o *teaming*) e parlare LACP con lo switch. Dal lato dello switch la configurazione è quella di 32.5: le porte in un `channel-group` in modo `active`, il port-channel in accesso o in trunk secondo le VLAN del server (L29). Se il server non usa LACP, non usare `on` per accontentarlo senza averne verificato la configurazione: chiedi a chi lo gestisce come sono raggruppate le schede.

---

<a id="l32_8"></a>
## 32.8 EtherChannel nel laboratorio

<a id="a-l32-01"></a>
**Attività · A-L32-01** · il Port-channel1 fra SW1 e SW2

Apri `L31_rapid.pkt`.

1. **Il secondo cavo.** Le `Gi0/2` sono parcheggiate da L29. Su SW1 e SW2 configurale come trunk identico alla `Gi0/1` (nativa 999, stesse VLAN ammesse, `nonegotiate`), aggiorna la `description` e dai `no shutdown`. Con il cavo incrociato in rame collega `Gi0/2` a `Gi0/2`. Dopo qualche secondo, su SW2: `show spanning-tree vlan 10`. Quale porta è `Altn BLK`?
2. **Il canale.** Su SW1 e su SW2 la configurazione di 32.5: `interface range gigabitEthernet0/1 - 2`, le impostazioni di trunk e `channel-group 1 mode active`.
3. **Verifica.** Su entrambi: `show etherchannel summary`, `show interfaces trunk`, `show spanning-tree vlan 10`.
4. **Un cavo in meno.** Cancella il cavo `Gi0/2`–`Gi0/2` (o spegni la porta con `shutdown` su SW1) e ripeti `show etherchannel summary`. Fai intanto un ping continuo fra un PC su SW1 e uno su SW2 (per esempio fra `PC-UFF2` e un PC aggiunto nella VLAN 10 su SW2, con `ping -t` dal Command Prompt del PC; se la tua versione non lo accetta, ripeti il ping più volte): si perde qualche risposta?
5. **Ripristina** il cavo.
6. **La root guard.** Su SW1 e su SW2, `spanning-tree guard root` sulla `Fa0/23`, come in 32.5. Controlla che nessuna porta sia in `BKN`.
7. **Salva** come `L32_etherchannel.pkt`.

<details>
<summary>Che cosa aspettarsi</summary>

1. La `Gi0/2` di SW2 in `Altn BLK`: è lo spareggio sul port ID del vicino, come in 32.2.
2. Su ciascun switch, `Creating a port-channel interface Port-channel 1` e poi le righe `UPDOWN` di `Port-channel1`.
3. `Po1(SU)` con `Gi0/1(P)` e `Gi0/2(P)`; `show interfaces trunk` elenca `Po1`; in `show spanning-tree vlan 10` una sola riga `Po1` (root port su SW2, designated su SW1). Il costo di `Po1` è 3, come nel calcolo di 32.5; il tipo può essere scritto `Shr` invece di `P2p`.
4. `Gi0/2(D)` e `Po1(SU)` ancora su: il canale vive con un membro. Il ping continua, al più con una risposta persa.
5. Con il cavo di nuovo al suo posto, dopo qualche secondo la `Gi0/2` torna `(P)`.
6. Non cambia niente: le due `Fa0/23` restano `Desg FWD`, perché da SW3 non arriva nessuna BPDU migliore. Una guardia che non si vede è una guardia che non ha niente da fermare.

</details>

<a id="a-l32-02"></a>
**Attività · A-L32-02** · variante senza istruzioni: tre guasti da riconoscere

Su una copia del file (`L32_guasti.pkt`) produci, **uno alla volta**, questi tre errori, e per ciascuno annota la riga di `show etherchannel summary` su SW1 e su SW2 e gli eventuali messaggi. Poi rimetti a posto.

1. Su SW2 le porte del canale in `passive`, e su SW1 anche.
2. Su SW2 togli `switchport trunk native vlan 999` dalla sola `Gi0/2`.
3. Su SW1 metti il canale in modo `on`, su SW2 lascialo `active`.

<details>
<summary>Che cosa aspettarsi</summary>

1. Due `passive`: nessuno propone. Il port-channel è giù, `Po1(SD)`, e le porte risultano fuori dal canale: `(I)` o `(s)`, secondo il modello e la versione. Se sono `(I)`, lavorano da sole: STP torna a vedere due cavi paralleli e ne blocca uno. Se sono `(s)`, sono sospese e non passa niente.
2. La `Gi0/2` di SW2 sospesa, `(s)`, con un messaggio `EC-5-CANNOT_BUNDLE2` o simile. Su SW1 la `Gi0/2` può risultare a sua volta fuori dal canale. Il canale resta su con la `Gi0/1`.
3. Su SW1 il canale `on` sembra su (`Po1(SU)`, porte `(P)`), mentre su SW2 le porte LACP non trovano partner e restano fuori dal canale, `(I)` o `(s)`: è l'asimmetria pericolosa dell'Errore tipico di 32.3. A seconda della versione, SW1 può anche mettere le porte in err-disabled per *channel-misconfig*: allora fra SW1 e SW2 non passa più niente, la root guard blocca la `Fa0/23` di SW2 e il magazzino resta isolato. Packet Tracer non riproduce sempre tutti questi dettagli: conta riconoscere la lettera giusta.

</details>

<a id="ct-l32-01"></a>
**Caso tuo · CT-L32-01** · la telefonata del venerdì

*Caso inventato.* Un tecnico ti manda questo output da uno switch di una tipografia e ti dice: «Ho collegato quattro cavi verso l'altro switch, ma il backup va come prima».

```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Gi1/0/1(P)  Gi1/0/2(P)  Gi1/0/3(s)  Gi1/0/4(I)
```

```
SW-TIPO# show etherchannel load-balance
EtherChannel Load-Balancing Configuration:
        src-mac
```

Il backup va da un solo server a un solo NAS. Elenca **tutti** i problemi che vedi, in ordine di importanza, e che cosa faresti per ciascuno.

<details>
<summary>Soluzione</summary>

1. **Il backup è un solo flusso** (un server, un NAS): con qualunque criterio della T-L32-05 va su **un solo cavo**. Quattro cavi non lo accelerano. Va detto per primo, perché è la vera risposta alla domanda.
2. **`Gi1/0/3(s)`**: sospesa, non gemella delle altre. Si confrontano le configurazioni (velocità, duplex, modo, VLAN, nativa, ammesse) e si corregge.
3. **`Gi1/0/4(I)`**: lavora da sola, fuori dal canale: dall'altra parte probabilmente non c'è LACP su quella porta, o il cavo finisce su una porta non configurata. Si controlla l'altro switch (`show etherchannel summary` anche lì) e il cablaggio.
4. **`src-mac`**: per il traffico misto di tutta la tipografia `src-dst-ip` distribuirebbe meglio; per il backup, comunque, non cambia niente.

Una buona risposta distingue ciò che il canale **può** fare (sommare molti flussi) da ciò che non può fare (accelerare un flusso solo).

</details>

---

<a id="l32_9"></a>
## 32.9 Spiegalo con parole tue

<a id="e-l32-01"></a>
**Spiegalo con parole tue · E-L32-01** · *risposta aperta*

Marta chiede: «Perché il secondo cavo, da solo, non serviva a niente? E adesso il backup andrà il doppio più veloce?». Rispondi in 5–7 righe, usando le parole anello, canale e conversazione.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che due cavi fra gli stessi switch sono un **anello**, e che STP ne teneva uno di riserva;
- spiega che il **canale** fa vedere i due cavi come uno solo, e che ora lavorano entrambi;
- chiarisce che una singola **conversazione**, come il backup, usa un cavo solo: il guadagno è per la somma del traffico, non per il backup da solo.

**Esempio:** «Due cavi fra gli stessi due switch formano un giro chiuso, e gli switch, per evitare che i messaggi girino all'infinito, ne tenevano uno fermo di riserva. Ora li abbiamo uniti in un unico "canale": per gli switch è un solo collegamento, più largo, e i cavi lavorano tutti e due. Il backup, però, è una sola conversazione e viaggia su un cavo: non andrà il doppio più veloce. Andrà alla velocità di prima, ma sull'altro cavo resterà posto per il lavoro degli altri. E se un cavo si rompe, il canale continua con l'altro.»

</details>

---

<a id="l32_r2"></a>
## Riepilogo

- Due cavi paralleli fra switch sono un anello: **STP ne blocca uno**. L'**EtherChannel** li unisce in un'interfaccia logica, il **port-channel** (`Po1`): STP vede una porta sola, la banda si somma, un cavo guasto non ferma il canale. Fino a 8 porte attive.
- **LACP** (IEEE 802.1AX, già 802.3ad): `active` propone, `passive` risponde; `passive`–`passive` non funziona. **PAgP** (Cisco): `desirable`/`auto`. **`on`**: nessuna negoziazione, solo con `on`, rischioso.
- **Porte gemelle:** stessa velocità, stesso duplex, stesso modo, stessa VLAN di accesso o stesse nativa e VLAN ammesse, tutte L2 o tutte L3. Una porta diversa viene **sospesa**.
- Configurazione L2: `interface range …`, impostazioni di trunk, `channel-group 1 mode active`. L3: `no switchport` sui membri, poi `channel-group`, poi l'IP su `interface port-channel N`.
- All'officina, con il collegamento SW1–SW2 doppio, entra in servizio la **root guard** sulle `Fa0/23` di SW1 e di SW2, che L31 aveva rimandato.
- `show etherchannel summary`: **S** L2, **R** L3, **U** in uso, **D** giù; porte **P** nel canale, **I** da sola, **s** sospesa, **H** di riserva, **w** in attesa. Canale sano: `Po1(SU)` con porte `(P)`.
- **Bilanciamento per flusso** (`port-channel load-balance`, `show etherchannel load-balance`): una conversazione usa un solo cavo; il canale somma molte conversazioni.

---

<a id="l32_v"></a>
## 32.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L30, L31, L28 e L06. Annota la sicurezza, poi controlla nel paragrafo 32.11.

<a id="v-l32-01"></a>
### V-L32-01 · scelta singola

Quale combinazione di modi **non** forma un EtherChannel?

- **A.** `active` – `passive`
- **B.** `desirable` – `auto`
- **C.** `on` – `on`
- **D.** `passive` – `passive`

<a id="v-l32-02"></a>
### V-L32-02 · lettura di un output

```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
3      Po3(RU)         LACP      Gi1/0/5(P)  Gi1/0/6(P)
```

Il canale è di livello 2 o 3? Funziona? Quante porte lavorano?

<a id="v-l32-03"></a>
### V-L32-03 · scelta multipla (più risposte giuste)

Quali impostazioni devono coincidere fra le porte di un EtherChannel di livello 2 in trunk? Seleziona tutte le risposte corrette.

- **A.** VLAN nativa
- **B.** Descrizione dell'interfaccia (`description`)
- **C.** Velocità e duplex
- **D.** VLAN ammesse
- **E.** Il numero della porta

<a id="v-l32-04"></a>
### V-L32-04 · riordino

Metti in ordine i passi per creare un EtherChannel di livello 3 su uno switch multilayer.

- **A.** `ip address` sull'interfaccia `port-channel`
- **B.** `interface range` sulle porte fisiche
- **C.** `channel-group 2 mode active`
- **D.** `no switchport`

<a id="v-l32-05"></a>
### V-L32-05 · vero o falso, con motivazione

«Con un EtherChannel di 4 cavi da 1 Gbit/s, una copia di file fra due PC può raggiungere 4 Gbit/s.»

<a id="v-l32-06"></a>
### V-L32-06 · scelta singola

Che cosa significa `Gi0/2(I)` in `show etherchannel summary`?

- **A.** La porta è di livello 3.
- **B.** La porta è sospesa per una configurazione diversa.
- **C.** La porta è nel canale e lavora.
- **D.** La porta lavora da sola, fuori dal canale.

<a id="v-l32-07"></a>
### V-L32-07 · trova l'errore

Su SW1 il canale è configurato con `channel-group 1 mode on`, su SW2 con `channel-group 1 mode active`. Il collega dice: «Su SW1 vedo `Po1(SU)`, quindi è tutto a posto». Che cosa non va?

<a id="v-l32-08"></a>
### V-L32-08 · risposta aperta

Perché lo switch non distribuisce i frame sui cavi del canale a turno, uno per cavo?

<a id="v-l32-09"></a>
### V-L32-09 · ripasso L30 · scenario

SW2 ha due cavi da 1 Gbit/s verso la root SW1, senza EtherChannel: la sua `Gi0/1` va alla `Gi0/1` di SW1, la sua `Gi0/2` alla `Gi0/2` di SW1. Quale porta di SW2 diventa root port, e perché?

<a id="v-l32-10"></a>
### V-L32-10 · ripasso L31 · scelta singola

Dopo il Port-channel1, quale porta di SW3 è `Altn BLK` nella VLAN 10, con SW1 root?

- **A.** `Gi0/1`
- **B.** `Gi0/2`
- **C.** Nessuna: l'EtherChannel ha tolto l'anello del triangolo.
- **D.** Tutte e due.

<a id="v-l32-11"></a>
### V-L32-11 · ripasso L28 · scelta singola

Dopo aver formato il canale, devi aggiungere una nuova VLAN 70 alle VLAN ammesse del trunk fra SW1 e SW2. Dove scrivi `switchport trunk allowed vlan add 70`?

- **A.** Sulla sola `Gi0/1`.
- **B.** In configurazione globale.
- **C.** Sull'interfaccia `Port-channel1`.
- **D.** Sulla sola `Gi0/2`.

<a id="v-l32-12"></a>
### V-L32-12 · ripasso L06 · calcolo

Il Port-channel1 ha 2 Gbit/s di capacità complessiva. Quanti megabyte al secondo sono, al massimo, se fosse tutto pieno? E per un singolo flusso?

---

<a id="l32_s"></a>
## 32.11 Soluzioni ragionate

<a id="s-v-l32-01"></a>
### Soluzione V-L32-01

**Risposta corretta: D.**

- **A.** Funziona: `active` propone, `passive` risponde.
- **B.** Funziona: è l'equivalente PAgP.
- **C.** Funziona, senza negoziazione.
- **D.** Corretta: due `passive` aspettano entrambi una proposta che non arriva.

<a id="s-v-l32-02"></a>
### Soluzione V-L32-02

**R**: livello **3**. **U**: in uso, funziona. Due porte `(P)`: **due** porte lavorano nel canale. Rileggi [32.5](#l32_5).

<a id="s-v-l32-03"></a>
### Soluzione V-L32-03

**Risposte corrette: A, C, D.**

- **A.** Corretta.
- **B.** La descrizione è solo un'etichetta per le persone: può essere diversa.
- **C.** Corretta.
- **D.** Corretta.
- **E.** I numeri delle porte sono per forza diversi: non c'entrano.

<a id="s-v-l32-04"></a>
### Soluzione V-L32-04

**Ordine corretto: B, D, C, A.** Le porte diventano di livello 3 **prima** di entrare nel canale; l'indirizzo va sul port-channel.

<a id="s-v-l32-05"></a>
### Soluzione V-L32-05

**Falso.** Una copia di file fra due PC è **una** conversazione: tutti i suoi frame vanno sullo stesso cavo, quindi al massimo **1 Gbit/s**. I 4 Gbit/s sono la capacità complessiva per tante conversazioni. Rileggi [32.6](#l32_6).

<a id="s-v-l32-06"></a>
### Soluzione V-L32-06

**Risposta corretta: D.**

- **A.** Livello 3 si indica con **R**, accanto al port-channel.
- **B.** Quella è la lettera **s** minuscola.
- **C.** Quella è la lettera **P**.
- **D.** Corretta: *stand-alone*.

<a id="s-v-l32-07"></a>
### Soluzione V-L32-07

`on` e `active` **non** sono compatibili: il lato `on` non parla LACP. SW1 forma il canale senza chiedere niente, e infatti mostra `Po1(SU)`; ma SW2 non riceve proposte LACP che si accordino, e le sue porte restano fuori dal canale, `(I)` o `(s)` secondo il modello. I due lati vedono cose diverse: rischio di anelli o di traffico perso. Bisogna guardare **entrambi** gli switch, e usare LACP (`active`) anche su SW1. Rileggi [32.3](#l32_3).

<a id="s-v-l32-08"></a>
### Soluzione V-L32-08

Perché i frame di una stessa conversazione arriverebbero **fuori ordine** se seguissero cavi diversi. Lo switch calcola un hash su alcuni campi (MAC, IP) e tiene ogni flusso su un cavo: l'ordine è garantito, e i flussi diversi si distribuiscono fra i cavi.

<a id="s-v-l32-09"></a>
### Soluzione V-L32-09

La **`Gi0/1`**. Costo uguale (4), vicino uguale (SW1): decide il port ID **della porta di SW1** da cui arriva la BPDU. La `Gi0/1` di SW2 la riceve dalla `Gi0/1` di SW1 (`128.25`), la `Gi0/2` dalla `Gi0/2` di SW1 (`128.26`): vince `128.25`. La `Gi0/2` di SW2 diventa alternate. Rileggi [30.5 in L30](L30_stp.md#l30_5).

<a id="s-v-l32-10"></a>
### Soluzione V-L32-10

**Risposta corretta: B.**

- **A.** La `Gi0/1` resta root port: la strada diretta (19) batte quella da SW2 (19 + 3 = 22).
- **B.** Corretta: il triangolo SW1–SW2–SW3 è ancora un anello, e la `Gi0/2` di SW3 resta in riserva.
- **C.** Il canale toglie solo l'anello fra i due cavi paralleli, non quello del triangolo.
- **D.** SW3 ha bisogno di una root port che inoltri.

Rileggi [31.4 in L31](L31_rapid_pvst.md#l31_4).

<a id="s-v-l32-11"></a>
### Soluzione V-L32-11

**Risposta corretta: C.**

- **A.** Un solo membro diventerebbe diverso dall'altro e rischierebbe la sospensione.
- **B.** Le VLAN ammesse sono un'impostazione dell'interfaccia, non globale.
- **C.** Corretta: le impostazioni del canale si danno al port-channel, che le copia sui membri.
- **D.** Come la A.

Rileggi [28.5 in L28](L28_trunk.md#l28_5).

<a id="s-v-l32-12"></a>
### Soluzione V-L32-12

2 Gbit/s = 2.000 Mbit/s ÷ 8 = **250 MB/s** al massimo, sommando tutto il traffico. Un singolo flusso, su un cavo da 1 Gbit/s: **125 MB/s**. Nella pratica un po' meno, per le intestazioni (L06). Rileggi [6.2 in L06](L06_velocita_e_misure.md#l06_2).

---

<a id="l32_k"></a>
## 32.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L32-01 | Perché due cavi paralleli non raddoppiano la banda senza EtherChannel? | STP ne blocca uno: sono un anello |
| K-L32-02 | Modi LACP e combinazione che non funziona? | `active` e `passive`; `passive`–`passive` non forma il canale |
| K-L32-03 | Modi PAgP? | `desirable` e `auto` (`auto`–`auto` non funziona) |
| K-L32-04 | Con che cosa funziona il modo `on`? | Solo con `on`, senza negoziazione |
| K-L32-05 | Che cosa devono avere in comune le porte di un canale? | Velocità, duplex, modo, VLAN (accesso, o nativa e ammesse), livello 2 o 3 |
| K-L32-06 | Comando per mettere una porta in un canale LACP che propone? | `channel-group 1 mode active` |
| K-L32-07 | Cosa vuol dire `Po1(SU)` con porte `(P)`? | Canale di livello 2, in uso, porte nel canale |
| K-L32-08 | Lettere I, s, R, D? | Stand-alone, sospesa, livello 3, giù |
| K-L32-09 | Come si fa un EtherChannel di livello 3? | `no switchport` sui membri, `channel-group`, IP sul port-channel |
| K-L32-10 | Un flusso singolo su un canale da 2 × 1 Gbit/s? | Al massimo 1 Gbit/s: un flusso usa un solo cavo |

---

<a id="l32_f"></a>
## Fonti della lezione

- IEEE Std 802.1AX-2020, *Link Aggregation* (LACP; già IEEE 802.3ad).
- Cisco, *Layer 2 Configuration Guide* e *Command Reference, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*, e *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)*, EtherChannel: modi, requisiti, `show etherchannel summary`, bilanciamento del carico e valori predefiniti.
- Cisco, [*Change of EtherChannel Member Interface*](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol-stp-8021d/221588-change-of-etherchannel-member-interface.html) (documento 221588, sui Catalyst 9000): il costo STP del canale cambia quando un membro esce.
- Cisco, messaggi di sistema `EC-5-CANNOT_BUNDLE2`.
- Cisco, [*EtherChannel Configuration Guide*, IOS XE 17 (Catalyst 9000)](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/etherchannel/etherchannel-configuration-guide/etherchannels.html) e [guida del Catalyst 2960-L, IOS 15.2(5)E](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960l/software/15-2_5_e/config-guide/b_1525e_consolidated_2960l_cg/b_1525e_consolidated_2960l_cg_chapter_010010.html): porte LACP senza partner, da sole o sospese secondo la piattaforma.
- Cisco, [documento 109638 sul Catalyst 6500](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-virtual-switching-system-1440/109638-vss-pf-tshoot.html): formato di `show etherchannel load-balance` e valore predefinito `src-dst-ip`.
- Cisco Networking Academy, attività Packet Tracer [6.2.4, *Configure EtherChannel*](https://sites.radford.edu/~hlee3/classes/cs451_spring2026/lab/Cisco/CCNA2_v7_SRWE_spring2024/SRWE%20v7%20Student%20Packet%20Tracer%20Source%20Files/6.2.4%20Packet%20Tracer%20-%20Configure%20EtherChannel.docx): LACP e costo STP 3 di un canale di due Gigabit. Copia per studenti ospitata dalla Radford University, consultata il 22/12/2026.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivi 2.1.c e 2.2.

La tipografia e il centro logistico sono casi inventati. Gli output sono ricostruiti sul formato del 2960 con IOS 15 e accorciati; l'elenco delle lettere di `show etherchannel summary` cambia leggermente fra versioni. Da verificare: il costo STP che IOS assegna a un canale di 2 Gbit/s sugli apparati veri (in Packet Tracer è 3), il criterio di bilanciamento predefinito degli switch IOS XE della storia, il comportamento delle porte LACP senza partner (`I` o `s`) e i dettagli riprodotti da Packet Tracer. I calcoli sono ricontrollati con un programma.

---

[← Lezione 31 · Rapid PVST+ in pratica](L31_rapid_pvst.md) · [Indice](../README.md#indice) · [Lezione 33 · CDP e LLDP →](L33_cdp_lldp.md)
