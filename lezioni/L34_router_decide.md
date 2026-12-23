<a id="L34"></a>
# Lezione 34 · Come decide un router

*Parte V · Trovare la strada*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 34.4. |
| **Ti serve** | Quaderno. Per il laboratorio 34.8, Packet Tracer e il file `L34_tabella.pkt`; per l'attività A-L34-01, il terminale del tuo computer. |
| **Prima di questa lezione** | [L13 IPv4](L13_ipv4.md) (decisione locale o remota, gateway), [L17 Subnetting 3](L17_subnetting_3.md) (blocchi allineati e riassunti), [L20 ARP](L20_arp.md) (i MAC che cambiano a ogni salto), [L21 ICMP](L21_icmp_ping_traceroute.md) (TTL e messaggi di errore) e [L24 Cisco IOS](L24_ios.md#L24_4) (modalità e comandi `show`). |
| **Esame CCNA v2.0** | 3.1: interpretare i componenti della tabella di routing: codice del protocollo, prefisso, maschera, next hop, distanza amministrativa, metrica, gateway of last resort. È uno degli obiettivi su cui l'esame insiste di più, con domande di lettura di output. |

**Alla fine di questa lezione saprai:**

1. descrivere che cosa fa un router con ogni pacchetto, dal frame che arriva al frame nuovo che esce;
2. leggere una riga di `show ip route`: **codice**, **prefisso**, **distanza amministrativa**, **metrica**, **next hop**, **interfaccia** d'uscita;
3. applicare la regola del **prefisso più lungo** (*longest prefix match*) per prevedere quale route usa un pacchetto;
4. spiegare quando contano la **distanza amministrativa** e la **metrica**, e ricordare i valori predefiniti di Cisco;
5. riconoscere la **route di default** e il **gateway of last resort**, e sapere che cosa succede a un pacchetto senza route.

---

<a id="L34_1"></a>
## 34.1 Il problema di oggi: arriva il router

Sul banco di prova, accanto agli switch nuovi della Parte IV, il tecnico apre una scatola: è il router, un Cisco ISR della serie 1000. Sull'etichetta che gli ha preparato c'è già il nome: `R1-OFFICINA`. Fra qualche settimana porterà fuori dalla rete dell'officina tutti i pacchetti delle VLAN, verso Internet e, un giorno, verso la seconda sede a cui Marta pensa: una carrozzeria.

Marta lo guarda con sospetto.

> «Abbiamo appena comprato tre switch. Mio cugino dice che bastava un router nuovo, e ora compriamo pure quello. Ma questo, esattamente, che cosa sa fare che gli switch non fanno?»

Il tecnico non risponde subito. Prende dalla borsa un foglio stampato: è la tabella di un router che usa per allenarsi, il suo «router di palestra». La appoggia sul banco davanti a te.

> «Uno switch guarda i MAC e resta dentro la sua rete. Questo guarda gli IP e sceglie una strada per ogni pacchetto. Le strade che conosce stanno tutte qui. Prima di configurare il nostro, impara a leggerle. Prova: un pacchetto per `10.1.5.200`, da che parte va?»

Il foglio contiene, fra le altre, queste tre righe (le leggerai per intero in 34.3):

```
D        10.0.0.0/8 [90/3072] via 10.1.255.3, 01:12:40, GigabitEthernet0/0/1
S        10.1.0.0/16 [1/0] via 10.1.255.4
O        10.1.5.0/24 [110/2] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1
```

<a id="L34_P"></a>
### Prova a indovinare

<a id="P-L34-01"></a>
**Prova a indovinare · P-L34-01** · *previsione*

L'indirizzo `10.1.5.200` sta dentro tutte e tre le reti delle righe qui sopra. Quale riga usa il router?

- **A.** La prima, `10.0.0.0/8`: è la rete più grande, quindi la più sicura.
- **B.** La seconda, `10.1.0.0/16`: il numero fra parentesi più basso, 1, vince.
- **C.** La terza, `10.1.5.0/24`: è la più precisa.
- **D.** Nessuna: con tre righe valide il router è confuso e scarta il pacchetto.

<a id="P-L34-02"></a>
**Prova a indovinare · P-L34-02** · *previsione*

Un router riceve un pacchetto per un indirizzo che non sta in **nessuna** riga della sua tabella, e non ha una route di default. Che cosa fa?

- **A.** Lo inoltra su tutte le interfacce tranne quella d'ingresso, come uno switch con un MAC sconosciuto.
- **B.** Lo scarta e, di norma, avvisa il mittente con un messaggio ICMP.
- **C.** Lo manda al suo gateway predefinito, come farebbe un PC.
- **D.** Fa una richiesta ARP in broadcast per scoprire dove si trova la destinazione.

Le risposte arriveranno nei paragrafi 34.4 e 34.6.

<a id="L34_R"></a>
### Cosa ti serve già sapere

<a id="R-L34-01"></a>
**Controllo lampo · R-L34-01**

L'indirizzo `192.168.10.200` appartiene alla rete `192.168.10.192/28`?

<details>
<summary>Riscontro</summary>

**Sì.** Un `/28` è un blocco di 16 indirizzi: `192.168.10.192/28` va da .192 a .207, e .200 è dentro. Rileggi [15.6 in L15](L15_subnetting_1.md#L15_6).

</details>

<a id="R-L34-02"></a>
**Controllo lampo · R-L34-02**

Un PC manda un pacchetto a una destinazione remota. Quale MAC mette come destinazione nel frame, e quale IP nel pacchetto?

<details>
<summary>Riscontro</summary>

Il MAC **del gateway** nel frame; l'IP **della destinazione finale** nel pacchetto. Rileggi [20.5 in L20](L20_arp.md#L20_5) e [13.5 in L13](L13_ipv4.md#L13_5).

</details>

<a id="R-L34-03"></a>
**Controllo lampo · R-L34-03**

Che cosa fa ogni router al campo TTL di un pacchetto IPv4 che inoltra, e che cosa succede quando arriva a zero?

<details>
<summary>Riscontro</summary>

Lo **diminuisce di 1**. Se arriva a 0, il router scarta il pacchetto e manda al mittente un ICMP **Time Exceeded**. Rileggi [21.2 in L21](L21_icmp_ping_traceroute.md#L21_2).

</details>

---

<a id="L34_2"></a>
## 34.2 Che cosa fa un router con un pacchetto

Ricordi la decisione dell'host di L13? Prima di spedire, il PC si chiede: «la destinazione è nella mia rete?». Se sì, consegna direttamente; se no, consegna al gateway. È una decisione con **due** possibilità.

Un router fa la stessa cosa, ma in grande: invece di due possibilità ne ha tante quante sono le righe della sua **tabella di routing** (*routing table*), l'elenco delle reti che conosce e della strada per raggiungerle. Per **ogni** pacchetto che riceve, ripete questi passi.

1. **Riceve il frame.** Controlla l'FCS (L11) e guarda il MAC di destinazione: se è il MAC della sua interfaccia (o un broadcast o multicast che lo riguarda), il frame è per lui e lo apre; altrimenti lo ignora.
2. **Toglie il frame e legge il pacchetto.** Il frame ha finito il suo lavoro: serviva solo per quel tratto. Ora conta l'intestazione IP.
3. **Il pacchetto è per me?** Se l'IP di destinazione è uno dei suoi indirizzi (per esempio un ping o una sessione SSH verso il router), lo tiene e lo passa ai suoi programmi.
4. **Diminuisce il TTL.** Se arriva a 0, scarta il pacchetto e manda un ICMP Time Exceeded al mittente (L21).
5. **Cerca la destinazione nella tabella.** Fra tutte le righe che contengono l'IP di destinazione, sceglie la **più precisa** (34.4). Se non ne trova nessuna, scarta (34.6).
6. **Decide a chi consegnare.** La riga scelta dice da quale **interfaccia** uscire e, se la destinazione non è in una rete collegata, a quale router vicino consegnare: il **next hop** (il «prossimo salto»).
7. **Costruisce un frame nuovo.** MAC di origine: quello della propria interfaccia d'uscita. MAC di destinazione: quello del next hop o, se la destinazione è in una rete collegata, della destinazione stessa. Se non lo conosce, lo chiede con ARP (L20). Poi spedisce.

I passi 4 e 5 possono anche essere scambiati, secondo il router: il risultato è lo stesso.

I passi 6 e 7 sono la decisione locale/remota di L13, vista dal router: se la rete di destinazione è **collegata** a una sua interfaccia, la consegna è diretta; altrimenti il pacchetto passa a un altro router. E il passo 7 è il motivo per cui, come hai visto in L20, i MAC cambiano a ogni salto mentre gli IP restano uguali.

<a id="F-L34-01"></a>
**Figura 34.1**

![Un router riceve un frame, lo toglie, abbassa di uno il TTL del pacchetto e cerca l'indirizzo di destinazione nella tabella di routing. Fra le righe che lo contengono sceglie la più precisa e rimette il pacchetto in un frame nuovo, indirizzato al router successivo.](../figure/L34/F-L34-01.svg)

Il pacchetto davanti al bivio: il router toglie il frame, abbassa il TTL, cerca la destinazione nella tabella e rimette il pacchetto in un frame nuovo, diretto al prossimo salto. La figura mostra solo tre delle cinque righe che contengono `10.1.5.200`: mancano la `/8` e la `/22`, che perdono anche loro contro la `/24` (34.4).

> **Sotto il cofano · La tabella e la scorciatoia.** Sui router veri il passo 5 non scorre davvero la tabella riga per riga: sarebbe troppo lento. Cisco IOS ne ricava una struttura ottimizzata, la **FIB** di **CEF** (*Cisco Express Forwarding*), insieme a una tabella dei MAC dei vicini già pronti. Il risultato è identico a quello che otterresti tu con la regola di 34.4, solo milioni di volte più in fretta. All'esame si ragiona sempre sulla tabella di routing.

<a id="Q-L34-01"></a>
**Ferma e prova · Q-L34-01** · *scelta singola*

Un router inoltra un pacchetto dal PC di un ufficio verso un server lontano. Che cosa cambia fra il pacchetto che entra e quello che esce?

- **A.** L'IP di destinazione, che diventa quello del next hop.
- **B.** Niente: il router cambia solo il frame.
- **C.** L'IP di origine, che diventa quello del router.
- **D.** Il TTL, che diminuisce di 1.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il next hop serve solo a scegliere il **MAC** del frame nuovo; nel pacchetto resta l'IP finale.
- **B.** Quasi: il frame è tutto nuovo, ma anche dentro il pacchetto il TTL cambia.
- **C.** L'IP di origine cambia solo con il NAT (L45), che è un'altra funzione.
- **D.** Giusto: il TTL scende di 1 a ogni router (e l'intestazione IP ricalcola il suo controllo, che dipende dal TTL).

</details>

---

<a id="L34_3"></a>
## 34.3 Leggere `show ip route`

Ecco il foglio del tecnico per intero. Lo trovi su qualunque router Cisco con il comando `show ip route`, dalla modalità privilegiata (L24). L'elenco dei codici in testa è lungo: qui è accorciato con `…`.

```
R-PALESTRA#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       …
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       …, * - candidate default, U - per-user static route
       …

Gateway of last resort is 203.0.113.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 203.0.113.1
      10.0.0.0/8 is variably subnetted, 8 subnets, 7 masks
D        10.0.0.0/8 [90/3072] via 10.1.255.3, 01:12:40, GigabitEthernet0/0/1
S        10.1.0.0/16 [1/0] via 10.1.255.4
O        10.1.4.0/22 [110/3] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1
O        10.1.5.0/24 [110/2] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1
C        10.1.5.64/26 is directly connected, GigabitEthernet0/0/2
L        10.1.5.65/32 is directly connected, GigabitEthernet0/0/2
C        10.1.255.0/29 is directly connected, GigabitEthernet0/0/1
L        10.1.255.1/32 is directly connected, GigabitEthernet0/0/1
      203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C        203.0.113.0/30 is directly connected, GigabitEthernet0/0/0
L        203.0.113.2/32 is directly connected, GigabitEthernet0/0/0
```

È una tabella **costruita apposta** per allenarsi, come quelle dell'esame: in una rete vera difficilmente troveresti tante reti una dentro l'altra imparate in modi diversi. Il router ha tre interfacce: G0/0/0 verso il provider (`203.0.113.2/30`), G0/0/1 su un segmento condiviso con tre altri router (`10.1.255.1/29`; i vicini sono `.2`, `.3` e `.4`), G0/0/2 verso una LAN (`10.1.5.65/26`).

### Il codice: da dove viene la riga

La prima colonna dice **chi** ha messo la riga nella tabella.

<a id="T-L34-01"></a>
**Tabella 34.1 · T-L34-01** · i codici da conoscere

| Codice | Significato | Da dove viene | Lo vedrai in |
| --- | --- | --- | --- |
| `C` | *connected*, rete collegata | una rete configurata su un'interfaccia accesa del router | L35 |
| `L` | *local*, indirizzo locale | l'indirizzo del router su quell'interfaccia, come `/32` | L35 |
| `S` | *static*, statica | scritta a mano dall'amministratore | L37 |
| `O` | OSPF | imparata da un vicino con il protocollo OSPF | L39 |
| `D` | EIGRP | imparata con EIGRP, un protocollo di Cisco (la «D» viene da DUAL, il suo algoritmo) | solo lettura |
| `R` | RIP | imparata con RIP, un protocollo vecchio e semplice | solo lettura |
| `*` | *candidate default* | la riga è una route di default candidata | 34.6 |

Le route imparate da un **protocollo di routing** (OSPF, EIGRP, RIP) si dicono **dinamiche**: i router se le scambiano da soli e le aggiornano quando la rete cambia. Le statiche e le connesse no. EIGRP e RIP non sono argomenti d'esame da configurare, ma i loro codici compaiono negli output: devi saperli riconoscere.

### Le route connesse e locali

Una riga `C` nasce da sola quando configuri un indirizzo su un'interfaccia e l'interfaccia è accesa: `10.1.5.65/26` su G0/0/2 produce la rete `10.1.5.64/26`, «direttamente collegata». La riga `L` accanto contiene l'indirizzo **del router stesso** su quell'interfaccia, con prefisso `/32`: un solo indirizzo. Serve al passo 3 di 34.2, per riconoscere subito i pacchetti diretti al router. Le vedrai nascere in L35.

### Anatomia di una riga

<a id="F-L34-02"></a>
**Figura 34.2**

![Una riga della tabella di routing divisa in pezzi: il codice O indica OSPF; 10.1.5.0/24 è la rete di destinazione; fra parentesi quadre 110 è la distanza amministrativa e 2 la metrica; via 10.1.255.2 è il next hop; 00:25:13 è da quanto tempo la route è nota; GigabitEthernet0/0/1 è l'interfaccia d'uscita.](../figure/L34/F-L34-02.svg)

Una riga di `show ip route` scomposta nei suoi sette pezzi: codice, prefisso, distanza amministrativa, metrica, next hop, età e interfaccia d'uscita.

Prendiamo la riga `O 10.1.5.0/24 [110/2] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1`:

- **`O`**: imparata con OSPF.
- **`10.1.5.0/24`**: la rete di destinazione, con la sua lunghezza di prefisso. È la parte che il router confronta con l'IP di destinazione dei pacchetti.
- **`[110/2]`**: fra parentesi quadre, due numeri. Il primo è la **distanza amministrativa** (*administrative distance*, AD): quanto il router si fida della fonte che gli ha dato la riga. Il secondo è la **metrica**: quanto «costa» la strada secondo quel protocollo. Li vedrai in 34.5.
- **`via 10.1.255.2`**: il **next hop**, il router vicino a cui consegnare. Di norma è un indirizzo di una rete collegata, così il router può raggiungerlo direttamente, come il gateway di un PC (L13).
- **`00:25:13`**: da quanto tempo la route è stata imparata o aggiornata (ore, minuti, secondi; oltre un giorno diventa per esempio `2d03h`).
- **`GigabitEthernet0/0/1`**: l'**interfaccia d'uscita**.

Nelle righe `C` e `L` non ci sono né parentesi né next hop: la consegna è diretta. Nelle `S` con next hop mancano età e interfaccia: la riga dice solo «per questa rete, consegna a `10.1.255.4`», e l'interfaccia il router la ricava da sé (vedi il box qui sotto).

Infine le righe senza codice, come `10.0.0.0/8 is variably subnetted, 8 subnets, 7 masks`, **non sono route**: sono intestazioni che raggruppano le righe sotto di esse. Dicono che sotto `10.0.0.0/8` ci sono 8 righe con 7 lunghezze di prefisso diverse (/8, /16, /22, /24, /26, /29, /32). Contale tu: tornano.

> **Sotto il cofano · La ricerca ricorsiva.** Per la riga `S 10.1.0.0/16 [1/0] via 10.1.255.4` il router sa a chi consegnare, ma non da quale interfaccia uscire. Allora fa una seconda ricerca nella tabella, per `10.1.255.4`: la trova nella connessa `10.1.255.0/29`, su G0/0/1. È la **ricerca ricorsiva** (*recursive lookup*). Se il router non sapesse affatto come raggiungere il next hop, la statica resterebbe fuori dalla tabella. Ne riparlerai in L37.

<a id="Q-L34-02"></a>
**Ferma e prova · Q-L34-02** · *lettura di un output*

Nella riga `D        10.0.0.0/8 [90/3072] via 10.1.255.3, 01:12:40, GigabitEthernet0/0/1`, che cosa indica `3072`?

- **A.** La distanza amministrativa di EIGRP.
- **B.** La metrica della route secondo EIGRP.
- **C.** Il numero di secondi da cui la route è nota.
- **D.** Il numero di router da attraversare.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** La distanza amministrativa è il **primo** numero fra parentesi, 90.
- **B.** Giusto: il secondo numero è la metrica. EIGRP la calcola con una formula che usa banda e ritardo dei collegamenti, per questo vengono numeri grandi.
- **C.** L'età è `01:12:40`, dopo il next hop.
- **D.** Il numero di router è la metrica di RIP, non di EIGRP; e comunque non sarebbe 3072.

</details>

---

<a id="L34_4"></a>
## 34.4 La regola del prefisso più lungo

Torna alla domanda del tecnico: un pacchetto per `10.1.5.200`. Quali righe lo contengono?

- `0.0.0.0/0`: sì, la route di default contiene **tutti** gli indirizzi (34.6);
- `10.0.0.0/8`: sì, tutto ciò che comincia con `10.`;
- `10.1.0.0/16`: sì, tutto ciò che comincia con `10.1.`;
- `10.1.4.0/22`: sì, è il blocco da `10.1.4.0` a `10.1.7.255` (L17);
- `10.1.5.0/24`: sì, da `10.1.5.0` a `10.1.5.255`;
- `10.1.5.64/26`: **no**, va da `.64` a `.127`, e 200 è fuori;
- le altre: no.

Cinque righe vanno bene. Il router sceglie quella con il **prefisso più lungo**, cioè quella che fissa più bit dell'indirizzo e quindi descrive il blocco **più piccolo** e **più preciso**: `10.1.5.0/24`. Si chiama **longest prefix match** (corrispondenza del prefisso più lungo), ed è la prima regola, quella che decide sempre.

Ecco la risposta a **P-L34-01**: è la **C**. Vince `/24`, anche se `/16` ha una distanza amministrativa più bassa (**B**): la distanza amministrativa non serve a scegliere fra reti **diverse**, ma solo fra fonti diverse della **stessa** rete (34.5). La rete più grande (**A**) è la meno precisa: perde. E il router non è mai «confuso» (**D**): avere più righe valide è normale, e la regola decide sempre.

Il paragone giusto è l'indirizzo di una lettera. Un'indicazione «Italia» è vera, «Lombardia» anche, «via Roma 12» di più: il postino segue l'indicazione più precisa che ha. Le righe meno precise non sono sbagliate: servono per gli indirizzi che quelle più precise non coprono.

<a id="F-L34-03"></a>
**Figura 34.3**

![Una serie di blocchi di indirizzi uno dentro l'altro, dal /0 al /26. L'indirizzo 10.1.5.200 cade nei blocchi /0, /8, /16, /22 e /24 ma non nel /26: il router sceglie il /24, il più piccolo che lo contiene. L'indirizzo 10.1.5.70 cade anche nel /26, che vince. L'indirizzo 172.16.1.1 cade solo nella route di default.](../figure/L34/F-L34-03.svg)

Il prefisso più lungo: l'indirizzo cade dentro blocchi annidati; vince il blocco più piccolo che lo contiene.

<a id="ES-L34-01"></a>
**Esempio svolto · ES-L34-01** · sei pacchetti per `R-PALESTRA`

Per ogni destinazione: quali righe la contengono, quale vince, dove va il pacchetto.

| Destinazione | Righe che la contengono (oltre a `/0`) | Vince | Il pacchetto va… |
| --- | --- | --- | --- |
| `10.1.5.70` | /8, /16, /22, /24, /26 | `C 10.1.5.64/26` | consegna diretta su G0/0/2: ARP per `10.1.5.70` |
| `10.1.5.200` | /8, /16, /22, /24 | `O 10.1.5.0/24` | a `10.1.255.2`, da G0/0/1 |
| `10.1.6.9` | /8, /16, /22 | `O 10.1.4.0/22` | a `10.1.255.2`, da G0/0/1 |
| `10.1.9.1` | /8, /16 | `S 10.1.0.0/16` | a `10.1.255.4`, da G0/0/1 (ricerca ricorsiva) |
| `10.200.1.1` | /8 | `D 10.0.0.0/8` | a `10.1.255.3`, da G0/0/1 |
| `172.16.1.1` | nessuna | `S* 0.0.0.0/0` | a `203.0.113.1`, da G0/0/0 |

Il caso delicato è `10.1.6.9`: il terzo ottetto 6 sta nel blocco del `/22`, che nel terzo ottetto va a passi di 4 (4, 5, 6, 7), ma non nel `/24`, che vuole esattamente 5.

**Il ragionamento in breve:** elenca le righe che contengono l'indirizzo → prendi quella con il numero dopo la barra più alto → leggi next hop e interfaccia.

<a id="CG-L34-01"></a>
**Caso guidato · CG-L34-01** · tocca a te, con la stessa tabella

Completa con la riga vincente e il next hop (o «consegna diretta»).

1. `10.1.7.255`: il terzo ottetto 7 sta nel blocco 4–7 del `/22`? **____**. Nel `/24` 5? **____**. Vince **________**, next hop **________**.
2. `10.1.3.1`: il `/22` comincia a 4, quindi 3 è **____**. Vince **________**, next hop **________**.
3. `10.1.255.5`: vince **________**, cioè **________**.
4. `11.1.5.70`: sta in `10.0.0.0/8`? **____**. Vince **________**.

<details>
<summary>Riscontro</summary>

1. **Sì**; **no**. Vince **`O 10.1.4.0/22`**, next hop **`10.1.255.2`**.
2. 3 è **fuori** dal blocco 4–7. Restano `/16` e `/8`: vince **`S 10.1.0.0/16`**, next hop **`10.1.255.4`**.
3. Vince **`C 10.1.255.0/29`** (da .0 a .7): **consegna diretta** su G0/0/1, con ARP per `10.1.255.5`.
4. **No**: il primo ottetto è 11. Vince la **route di default**, `S* 0.0.0.0/0`, verso `203.0.113.1`. Attento a non farti ingannare dagli ottetti finali uguali a quelli di `10.1.5.70`: conta il prefisso, dall'inizio.

</details>

> **Errore tipico · Scegliere con la distanza amministrativa prima del prefisso.** È l'errore più frequente all'esame: vedere `[1/0]` accanto a una statica e concludere che «vince la statica». La distanza amministrativa entra in gioco solo quando due fonti offrono **la stessa** rete con **lo stesso** prefisso. Fra reti diverse, decide sempre e solo il prefisso più lungo.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: per `10.1.5.100`, quale riga di `R-PALESTRA` vince? (È nel `/26`: da .64 a .127. Vince la connessa.)

---

<a id="L34_5"></a>
## 34.5 Distanza amministrativa e metrica

Il prefisso più lungo sceglie fra le righe che **ci sono** nella tabella. Ma come ci arrivano? Un router può sentire parlare della **stessa** rete da più fonti: una statica scritta da te, OSPF, EIGRP. Nella tabella però entra **una sola** fonte per ogni prefisso. Per scegliere, il router usa due criteri, in quest'ordine.

**1. La distanza amministrativa.** È un numero da 0 a 255 che misura la **fiducia** nella fonte: **più basso è, meglio è**. Cisco assegna a ogni fonte un valore predefinito.

<a id="T-L34-02"></a>
**Tabella 34.2 · T-L34-02** · distanze amministrative predefinite di Cisco IOS

| Fonte | Distanza amministrativa |
| --- | --- |
| Rete collegata (`C`, e la `L` del router) | 0 |
| Route statica (`S`) | 1 |
| Route di riassunto di EIGRP | 5 |
| BGP esterno (eBGP) | 20 |
| EIGRP interno (`D`) | 90 |
| OSPF (`O`) | 110 |
| IS-IS (`i`) | 115 |
| RIP (`R`) | 120 |
| EIGRP esterno (`D EX`) | 170 |
| BGP interno (iBGP) | 200 |
| Fonte inaffidabile: la route non viene mai usata | 255 |

Da sapere a memoria per l'esame: **0, 1, 90, 110, 120**, e anche 20 e 200 per BGP. La distanza si può cambiare a mano: una statica con distanza più alta di quella del protocollo dinamico resta «di riserva» ed entra nella tabella solo se il protocollo perde la rete. È la **route statica fluttuante** (*floating static route*), la vedrai in L37.

**2. La metrica.** Se le fonti sono dello **stesso** protocollo (per esempio due strade OSPF per la stessa rete), la distanza è uguale e decide la **metrica**: **più bassa è, migliore è la strada**. Ogni protocollo ha la sua:

- **RIP:** il numero di router da attraversare (*hop count*);
- **OSPF:** il **costo**, che dipende dalla velocità dei collegamenti (L39);
- **EIGRP:** una formula con banda e ritardo, da cui i numeri grandi come 3072.

Metriche di protocolli diversi **non si confrontano mai**: un costo OSPF 2 e una metrica EIGRP 3072 sono numeri in unità diverse. Per questo serve la distanza amministrativa: è il «cambio» fra protocolli che non parlano la stessa lingua.

Se due strade dello stesso protocollo hanno **la stessa** metrica, il router le tiene **entrambe** e divide il traffico fra le due: si chiama **ECMP** (*Equal-Cost Multi-Path*). Nella tabella la riga ha due next hop:

```
O        10.1.5.0/24 [110/2] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1
                     [110/2] via 10.1.255.6, 00:25:13, GigabitEthernet0/0/1
```

(Qui `10.1.255.6` è un quinto router, ipotetico, sullo stesso segmento.)

<a id="T-L34-03"></a>
**Tabella 34.3 · T-L34-03** · chi decide che cosa

| Domanda | Criterio | Quando |
| --- | --- | --- |
| Quale **riga** usa questo pacchetto? | prefisso più lungo | per ogni pacchetto, fra prefissi **diversi** |
| Quale **fonte** entra nella tabella per questo prefisso? | distanza amministrativa più bassa | quando fonti diverse offrono lo **stesso** prefisso |
| Quale **strada** sceglie il protocollo? | metrica più bassa | dentro uno stesso protocollo; a parità, ECMP |

**Un aiuto per vedere i dettagli.** Il comando `show ip route` seguito da un **indirizzo** fa la ricerca del prefisso più lungo al posto tuo e mostra la riga scelta con tutti i suoi campi:

```
R-PALESTRA#show ip route 10.1.5.200
Routing entry for 10.1.5.0/24
  Known via "ospf 1", distance 110, metric 2, type intra area
  Last update from 10.1.255.2 on GigabitEthernet0/0/1, 00:25:13 ago
  Routing Descriptor Blocks:
  * 10.1.255.2, from 2.2.2.2, 00:25:13 ago, via GigabitEthernet0/0/1
      Route metric is 2, traffic share count is 1
```

Leggi: la riga vincente è `10.1.5.0/24`, imparata da OSPF («ospf 1» è il numero di processo, L39), distanza 110, metrica 2, next hop `10.1.255.2` su G0/0/1. Il «from 2.2.2.2» è l'identificativo del router OSPF che l'ha annunciata: lo capirai in L39.

> **All'esame.** Le domande sulla tabella di routing si risolvono quasi tutte con tre passi fissi: (1) quali righe contengono l'indirizzo; (2) fra queste, il prefisso più lungo; (3) solo se la domanda chiede quale fonte «entra nella tabella» per un prefisso, la distanza amministrativa, e poi la metrica. Diffida delle opzioni che parlano di «route più veloce» o di «metrica più bassa» quando i prefissi sono diversi.

<a id="Q-L34-03"></a>
**Ferma e prova · Q-L34-03** · *scelta singola*

Un router impara `172.16.8.0/24` da OSPF con metrica 20 e da EIGRP con metrica 30720. Nessuna statica. Quale riga entra nella tabella?

- **A.** Quella EIGRP, perché la sua distanza amministrativa, 90, è più bassa di 110.
- **B.** Quella OSPF, perché 20 è molto meno di 30720.
- **C.** Entrambe, e il router divide il traffico in parti uguali.
- **D.** Quella OSPF, perché la sua distanza amministrativa è più bassa.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: stesso prefisso, fonti diverse → vince la distanza amministrativa più bassa. EIGRP 90 batte OSPF 110.
- **B.** Metriche di protocolli diversi non si confrontano: sono in unità diverse.
- **C.** L'ECMP vale solo per strade dello **stesso** protocollo con la **stessa** metrica.
- **D.** I valori sono invertiti: OSPF ha 110, EIGRP 90.

</details>

---

<a id="L34_6"></a>
## 34.6 La route di default e il gateway of last resort

Che succede a un pacchetto per `172.16.1.1` su `R-PALESTRA`? Nessuna rete specifica lo contiene, ma c'è una riga speciale:

```
S*    0.0.0.0/0 [1/0] via 203.0.113.1
```

`0.0.0.0/0` è un prefisso **lungo zero**: non fissa nessun bit, quindi contiene **tutti** gli indirizzi IPv4. Per la regola del prefisso più lungo è sempre l'**ultima scelta**: vince solo se non c'è nient'altro. È la **route di default** (*default route*): «tutto ciò che non conosco, mandalo lì». L'asterisco dice che è la candidata di default, la `S` che è statica.

La riga in testa alla tabella lo riassume:

```
Gateway of last resort is 203.0.113.1 to network 0.0.0.0
```

Il *gateway of last resort* («gateway di ultima istanza») è il next hop della route di default. Un router senza route di default mostra invece:

```
Gateway of last resort is not set
```

Hai già visto questa idea: il **gateway predefinito** di un PC (L13) è esattamente una route di default. Il PC ha una tabella con due righe, «la mia rete: consegna diretta» e «tutto il resto: al gateway», e fa il prefisso più lungo fra queste due. Un router ha solo più righe.

**E senza route di default?** Il pacchetto che non trova nessuna riga viene **scartato**, e il router, di norma, manda al mittente un ICMP **Destination Unreachable** (L21: è il `U` che vedi nel ping di un apparato Cisco).

Ecco la risposta a **P-L34-02**: è la **B**. Il router **non inonda** (**A**): quello è il comportamento dello switch con un MAC sconosciuto (L12), e un router che inondasse i pacchetti su tutte le interfacce creerebbe disastri fra reti diverse. Un router **non ha un gateway predefinito** separato dalla tabella (**C**): il suo «gateway» è proprio la route di default, che qui manca. E ARP (**D**) serve a trovare il MAC di un vicino in una rete collegata, non a scoprire dove sta una rete lontana.

In un piccolo ufficio la route di default punta verso Internet: è quasi sempre l'unica strada per «tutto il resto». In `R-PALESTRA` punta al provider, `203.0.113.1`. Nell'officina punterà alla scatoletta.

> **Nel mondo reale · Il comando che dice «non c'è».** Su IOS, `show ip route 172.16.1.1` per un indirizzo coperto **solo** dalla route di default risponde `% Network not in table`, anche se il router il pacchetto lo inoltrerebbe benissimo verso il gateway of last resort. Non farti spaventare: il comando cerca fra le reti specifiche. Per vedere davvero che cosa farà il router con quell'indirizzo, guarda la riga `S*` oppure usa `show ip cef 172.16.1.1`: interroga la FIB di 34.2, dove vale sempre il prefisso più lungo, quindi ti aspetti di trovare la voce `0.0.0.0/0`.

<a id="Q-L34-04"></a>
**Ferma e prova · Q-L34-04** · *scelta singola*

In un router compare `Gateway of last resort is not set`. Arriva un pacchetto per `198.51.100.20`, che non è in nessuna riga. Che cosa succede?

- **A.** Il router lo manda al next hop della route con distanza amministrativa più bassa.
- **B.** Il router lo inoltra sulla stessa interfaccia da cui è arrivato.
- **C.** Il router lo scarta e può mandare al mittente un ICMP Destination Unreachable.
- **D.** Il router lo trattiene finché un protocollo di routing non impara la rete.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** La distanza amministrativa non entra in gioco: nessuna riga contiene l'indirizzo.
- **B.** Rimandarlo indietro senza una route sarebbe un errore: nessuna regola lo prevede.
- **C.** Giusto: nessuna corrispondenza e nessuna default → scarto, con l'avviso ICMP.
- **D.** Un router non tiene i pacchetti in attesa di una route: decide subito.

</details>

---

<a id="L34_7"></a>
## 34.7 La tabella di `R1-OFFICINA`, fra qualche settimana

Il tecnico gira il foglio. Sul retro ha scritto a mano come sarà la tabella di `R1-OFFICINA` **dopo il sabato della migrazione** (L37), quando avrà le sottointerfacce per le VLAN (L36) e la route di default verso la scatoletta. Ci ha messo anche la carrozzeria, la seconda sede prevista in L17, come sarà se e quando Marta la aprirà. È una previsione costruita dal piano di indirizzi di L17 e dal piano delle VLAN: i comandi per ottenerla li scriverai tu nelle prossime tre lezioni.

```
R1-OFFICINA#show ip route
Codes: …

Gateway of last resort is 192.168.10.246 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 192.168.10.246
      192.168.10.0/24 is variably subnetted, 15 subnets, 5 masks
C        192.168.10.0/25 is directly connected, GigabitEthernet0/0/1.40
L        192.168.10.1/32 is directly connected, GigabitEthernet0/0/1.40
S        192.168.10.128/27 [1/0] via 192.168.10.242
C        192.168.10.160/27 is directly connected, GigabitEthernet0/0/1.10
L        192.168.10.161/32 is directly connected, GigabitEthernet0/0/1.10
C        192.168.10.192/28 is directly connected, GigabitEthernet0/0/1.20
L        192.168.10.193/32 is directly connected, GigabitEthernet0/0/1.20
C        192.168.10.208/28 is directly connected, GigabitEthernet0/0/1.30
L        192.168.10.209/32 is directly connected, GigabitEthernet0/0/1.30
C        192.168.10.224/28 is directly connected, GigabitEthernet0/0/1.99
L        192.168.10.225/32 is directly connected, GigabitEthernet0/0/1.99
C        192.168.10.240/30 is directly connected, GigabitEthernet0/0/2
L        192.168.10.241/32 is directly connected, GigabitEthernet0/0/2
C        192.168.10.244/30 is directly connected, GigabitEthernet0/0/0
L        192.168.10.245/32 is directly connected, GigabitEthernet0/0/0
      192.168.11.0/24 is variably subnetted, 4 subnets, 3 masks
C        192.168.11.0/26 is directly connected, GigabitEthernet0/0/1.50
L        192.168.11.1/32 is directly connected, GigabitEthernet0/0/1.50
C        192.168.11.64/27 is directly connected, GigabitEthernet0/0/1.60
L        192.168.11.65/32 is directly connected, GigabitEthernet0/0/1.60
```

Riconosci tutto: le sette reti delle VLAN (ospiti `.0/25`, ufficio `.160/27`, magazzino `.192/28`, officina `.208/28`, gestione `.224/28`, voce `192.168.11.0/26`, telecamere `192.168.11.64/27`), ciascuna su una sottointerfaccia di G0/0/1 con il suo gateway come riga `L`; il collegamento con la carrozzeria (`.240/30`, G0/0/2) e la statica per la sua LAN (`.128/27` via `.242`); il transito verso la scatoletta (`.244/30`, G0/0/0) e la route di default verso `.246`.

Nota che la tabella **non ha bisogno** di una riga per Internet: tutto ciò che non è dell'officina finisce nella default, e la scatoletta sa il resto.

<a id="CT-L34-01"></a>
**Caso tuo · CT-L34-01** · dove va il pacchetto, in officina

Con la tabella qui sopra, per ogni destinazione scrivi la riga vincente e che cosa fa `R1-OFFICINA`.

1. `192.168.10.170` (il server del gestionale)
2. `192.168.10.150` (un futuro PC della carrozzeria)
3. `192.168.11.70` (una telecamera)
4. `192.168.10.234` (`SRV-GESTIONE`)
5. `192.168.10.250`
6. `203.0.113.80` (il sito del fornitore)

<details>
<summary>Soluzione</summary>

1. `C 192.168.10.160/27`: consegna diretta sulla sottointerfaccia G0/0/1.10 (VLAN 10), con ARP per `.170`.
2. `S 192.168.10.128/27` (da .128 a .159): al next hop `192.168.10.242`, cioè a `R-CARROZZERIA`, da G0/0/2 (ricerca ricorsiva sulla connessa `.240/30`).
3. `C 192.168.11.64/27` (da .64 a .95): consegna diretta su G0/0/1.60.
4. `C 192.168.10.224/28` (da .224 a .239): consegna diretta su G0/0/1.99.
5. **Nessuna rete specifica**: .250 sta nel blocco libero del piano (da .248 a .255). Vince la **default**: il pacchetto va alla scatoletta, `192.168.10.246`. Non è ciò che si vorrebbe (quell'indirizzo non esiste in officina), ma è ciò che dice la regola. Ne riparlerai in L37.
6. Solo la **default**: verso `192.168.10.246`, da G0/0/0.

Se hai sbagliato il 2 o il 5, ripassa i confini dei blocchi in [17.4 in L17](L17_subnetting_3.md#L17_4).

</details>

> **Sotto il cofano · E in IPv6?** Tutto quello che hai letto vale anche per IPv6. Il comando è `show ipv6 route`, i codici sono gli stessi (`C`, `L`, `S`, `O`…), la regola del prefisso più lungo è la stessa, e la route di default si scrive `::/0`. Le differenze sono di forma: ogni route occupa due righe (la rete con `[distanza/metrica]`, poi `via …`), le righe `L` sono `/128`, e compare una riga `L FF00::/8` per il multicast. La vedrai in L35 e la userai in L38.

---

<a id="L34_8"></a>
## 34.8 Laboratorio: leggere tabelle vere

<a id="A-L34-01"></a>
**Attività · A-L34-01** · anche il tuo computer ha una tabella di routing

Sono comandi che **osservano** soltanto.

| Sistema | Comando |
| --- | --- |
| Windows | `route print -4` |
| macOS | `netstat -rn -f inet` |
| Linux | `ip route` |

1. Cerca la riga della route di default: su Windows `0.0.0.0` con maschera `0.0.0.0`, su macOS `default`, su Linux `default via …`. Verso quale indirizzo punta? È il tuo gateway (A-L13-01)?
2. Cerca la riga della tua rete locale (per esempio `192.168.1.0/24`): ha un gateway?
3. Quante righe ci sono in tutto? Molte sono di servizio (multicast, broadcast, `127.0.0.0/8`): non preoccuparti di capirle tutte.

<details>
<summary>Che cosa aspettarsi</summary>

1. La default punta al **tuo gateway**: è la stessa cosa, vista come route. Su Linux, per esempio, `default via 192.168.1.1 dev eth0` (con il nome della tua interfaccia).
2. La rete locale non ha gateway: su Windows la colonna «Gateway» dice *On-link*, su Linux la riga è del tipo `192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.23`. È l'equivalente di una `C` di Cisco: consegna diretta.
3. Su Windows le righe sono di solito una decina o più; su Linux spesso solo due o tre. Il tuo computer applica il prefisso più lungo come un router: per una destinazione locale vince la rete locale, per tutto il resto la default.

</details>

<a id="A-L34-02"></a>
**Attività · A-L34-02** · la tabella di `R-PALESTRA` in Packet Tracer

Il file `L34_tabella.pkt` contiene una versione di `R-PALESTRA` già configurata: tre router vicini sul segmento `10.1.255.0/29` (uno parla OSPF, uno EIGRP, uno riceve la statica), un router che fa da provider e un PC nella LAN `10.1.5.64/26`. Tu non configuri niente: leggi.

1. Apri il file e aspetta che tutti gli indicatori dei collegamenti siano verdi (con *Fast Forward Time* fai prima). I protocolli di routing hanno bisogno di qualche decina di secondi per scambiarsi le route.
2. Clicca su `R-PALESTRA`, scheda **CLI**, premi Invio ed entra in modalità privilegiata con `enable`.
3. Scrivi `show ip route`. Trova la riga `Gateway of last resort`, conta le righe `C`, `L`, `S`, `O`, `D` e confrontale con la tabella di 34.3.
4. Scrivi `show ip route 10.1.6.9` e poi `show ip route 10.1.9.1`. Quale riga sceglie il router? Coincide con l'esempio svolto ES-L34-01?
5. Dal PC della LAN (scheda **Desktop**, **Command Prompt**) lancia `tracert 10.1.5.200` e poi `tracert 10.1.9.1`. Qual è il secondo salto in ciascun caso?

<details>
<summary>Che cosa aspettarsi</summary>

3. Le stesse righe di 34.3, con gli stessi prefissi, codici, distanze e next hop. **Le metriche** e le età possono essere diverse dalle nostre, perché dipendono da come sono costruiti i router vicini e da quando hai aperto il file: è normale. Se manca qualche `O` o `D`, aspetta ancora un po' e ripeti il comando.
4. Per `10.1.6.9`: `Routing entry for 10.1.4.0/22`, `Known via "ospf 1", distance 110`. Per `10.1.9.1`: `Routing entry for 10.1.0.0/16`, `Known via "static", distance 1, metric 0`. Esattamente le scelte di ES-L34-01. L'output di Packet Tracer può avere qualche riga in meno di quello di IOS reale.
5. Il primo salto è sempre `10.1.5.65` (il gateway del PC, cioè `R-PALESTRA`); il secondo è `10.1.255.2` per `10.1.5.200` e `10.1.255.4` per `10.1.9.1`. Traceroute ti mostra il next hop scelto dalla tabella (L21).

</details>

<a id="A-L34-03"></a>
**Attività · A-L34-03** · variante senza istruzioni: prevedi, poi verifica

Nello stesso file, **prima** di usare il router, scrivi sul quaderno per quattro indirizzi a tua scelta (uno per ciascuna delle righe `/26`, `/22`, `/8` e default) la riga vincente e il secondo salto di traceroute dal PC. Attento a quello nel `/26`: è la rete del PC stesso. Poi verifica i primi tre con `show ip route <indirizzo>` e tutti con `tracert` dal PC. Infine prova `show ip route 172.16.1.1`: che cosa risponde, e perché?

<details>
<summary>Che cosa aspettarsi</summary>

Le tue previsioni devono coincidere con il router: se non coincidono, rifai la ricerca dei blocchi come in CG-L34-01. Per l'indirizzo nel `/26` un secondo salto non c'è: il PC è nella stessa rete, quindi consegna direttamente e il router non entra in gioco (L13). Se l'indirizzo è di un dispositivo acceso, per esempio `10.1.5.65`, vedi una riga sola; se non lo è, solo asterischi. Per gli indirizzi nel `/22` e nell'`/8` il secondo salto è `10.1.255.2` e `10.1.255.3`; le righe dopo possono essere asterischi, se quell'indirizzo non esiste (ferma con Ctrl+C). Per la default il secondo salto è `203.0.113.1`; i salti successivi possono non rispondere, perché nel file il «provider» non ha strade per andare oltre.

`show ip route 172.16.1.1` risponde `% Network not in table`: l'indirizzo è coperto solo dalla default (vedi il box di 34.6). Se in Packet Tracer la risposta è diversa, annotalo: il simulatore non riproduce sempre i messaggi di IOS.

</details>

---

<a id="L34_9"></a>
## 34.9 Spiegalo con parole tue

<a id="E-L34-01"></a>
**Spiegalo con parole tue · E-L34-01** · *risposta aperta*

Spiega a Marta, in 6–8 righe, che cosa fa `R1-OFFICINA` che gli switch non fanno, e come sceglie la strada per un pacchetto. Usa le parole tabella, prefisso più lungo e route di default. Rispondi anche al cugino: perché «un router nuovo» da solo non bastava?

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- distingue lo switch (consegna dentro una rete, con i MAC) dal router (passa da una rete all'altra, con gli IP);
- spiega la **tabella**: un elenco di reti con la strada per ciascuna;
- spiega il **prefisso più lungo** con un esempio o un paragone;
- spiega la **route di default** come «tutto il resto»;
- risponde al cugino: il router serve, ma da solo non separa e non collega le VLAN degli switch; servono entrambi.

**Esempio:** «Gli switch portano i messaggi dentro una stessa rete, come i corridoi di un palazzo. Il router è l'incrocio fra palazzi diversi: ufficio, magazzino, officina, la carrozzeria, Internet. Per ogni messaggio guarda l'indirizzo IP e lo cerca in una tabella che elenca le reti che conosce, con la strada per ciascuna. Se più righe vanno bene, prende la più precisa, come un postino che segue la via e il numero civico prima della città. Quello che non trova va alla strada "per tutto il resto", verso Internet. Tuo cugino aveva ragione a metà: il router serve, ma da solo non basta, perché le reti da collegare le creano gli switch.»

</details>

---

<a id="L34_R2"></a>
## Riepilogo

- Per ogni pacchetto un router: controlla il frame, lo toglie, verifica se il pacchetto è per sé, **abbassa il TTL**, cerca la destinazione nella **tabella di routing**, costruisce un **frame nuovo** per il next hop (ARP se serve).
- `show ip route`: **codice** (`C`, `L`, `S`, `O`, `D`, `R`, `*`), **prefisso**, `[distanza amministrativa/metrica]`, **next hop** (`via`), età, **interfaccia d'uscita**. Le righe «is variably subnetted» sono solo intestazioni.
- `C`: rete collegata a un'interfaccia accesa; `L`: l'indirizzo del router su quell'interfaccia, `/32`.
- **Prefisso più lungo**: fra le righe che contengono l'indirizzo vince la più precisa. È la regola che sceglie sempre la riga.
- **Distanza amministrativa** (più bassa = più fiducia): sceglie la fonte per **lo stesso** prefisso. Connessa 0, statica 1, eBGP 20, EIGRP 90, OSPF 110, IS-IS 115, RIP 120, EIGRP esterno 170, iBGP 200, inaffidabile 255.
- **Metrica** (più bassa = strada migliore): dentro uno stesso protocollo; a parità, **ECMP**.
- **Route di default** `0.0.0.0/0` (in IPv6 `::/0`): vince solo se non c'è altro. Il suo next hop è il **gateway of last resort**. Senza default e senza corrispondenza, il pacchetto è scartato con un ICMP Destination Unreachable.
- `show ip route <indirizzo>` mostra la riga scelta per un indirizzo, con tutti i dettagli.

---

<a id="L34_V"></a>
## 34.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L13, L20, L17 e L21. Dove serve, usa la tabella di `R-PALESTRA` di 34.3. Annota la sicurezza, poi controlla nel paragrafo 34.11.

<a id="V-L34-01"></a>
### V-L34-01 · scelta singola

Che cosa contiene la riga `L 10.1.5.65/32 is directly connected, GigabitEthernet0/0/2`?

- **A.** L'indirizzo di un PC collegato a G0/0/2.
- **B.** La rete collegata a G0/0/2.
- **C.** L'indirizzo del router stesso sull'interfaccia G0/0/2.
- **D.** Una route imparata da un vicino su G0/0/2.

<a id="V-L34-02"></a>
### V-L34-02 · lettura di un output

Nella riga `O        10.1.4.0/22 [110/3] via 10.1.255.2, 00:25:13, GigabitEthernet0/0/1`, indica: la fonte della route, la distanza amministrativa, la metrica, il next hop e l'interfaccia d'uscita.

<a id="V-L34-03"></a>
### V-L34-03 · calcolo

Con la tabella di `R-PALESTRA`, quale riga usa un pacchetto per `10.1.4.130`, e verso quale next hop?

<a id="V-L34-04"></a>
### V-L34-04 · scelta multipla (più risposte giuste)

Quali affermazioni sulla distanza amministrativa sono vere? Seleziona tutte le risposte corrette.

- **A.** Un valore più basso indica una fonte più affidabile.
- **B.** Serve a scegliere fra prefissi di lunghezza diversa.
- **C.** Il valore predefinito di una route statica è 1.
- **D.** Il valore predefinito di OSPF è 120.
- **E.** Una route con distanza 255 non viene mai usata.

<a id="V-L34-05"></a>
### V-L34-05 · scenario

Un router conosce `10.50.0.0/16` da una statica `[1/0]` e anche da OSPF `[110/2]`. Quale delle due compare in `show ip route`? Che cosa succede se togli la statica?

<a id="V-L34-06"></a>
### V-L34-06 · vero o falso, con motivazione

«Un router che ha una route di default non scarta mai un pacchetto perché manca la route.»

<a id="V-L34-07"></a>
### V-L34-07 · riordino

Metti in ordine, come in 34.2, i passi con cui un router inoltra un pacchetto verso una rete remota.

- **A.** Cerca la riga con il prefisso più lungo che contiene la destinazione.
- **B.** Costruisce un frame nuovo con il MAC del next hop come destinazione.
- **C.** Riceve il frame e verifica che il MAC di destinazione sia il suo.
- **D.** Diminuisce di 1 il TTL del pacchetto.
- **E.** Toglie il frame e legge l'IP di destinazione.

<a id="V-L34-08"></a>
### V-L34-08 · trova l'errore

Uno studente scrive: «Per un pacchetto diretto a `10.1.5.9`, `R-PALESTRA` usa la statica `10.1.0.0/16`, perché la sua distanza amministrativa (1) è più bassa di quella di OSPF (110), che pure conosce `10.1.5.0/24`». Correggi.

<a id="V-L34-09"></a>
### V-L34-09 · ripasso L13 · scenario

Un PC ha `192.168.10.172/27` e gateway `192.168.10.161`. Scrivi la sua «tabella di routing» come due righe in stile Cisco (rete di destinazione e dove consegna) e indica quale riga usa per `192.168.10.201`.

<a id="V-L34-10"></a>
### V-L34-10 · ripasso L20 · scelta singola

`R-PALESTRA` inoltra un pacchetto dalla sua LAN verso `10.1.9.1` (riga `S 10.1.0.0/16 via 10.1.255.4`). Qual è il MAC di destinazione del frame che esce da G0/0/1?

- **A.** Il MAC di `10.1.255.4`.
- **B.** Il MAC di `10.1.9.1`.
- **C.** `ff:ff:ff:ff:ff:ff`.
- **D.** Il MAC del PC che ha spedito il pacchetto.

<a id="V-L34-11"></a>
### V-L34-11 · ripasso L17 · calcolo

Un router lontano conosce, verso l'officina, le quattro reti `192.168.10.192/28`, `192.168.10.208/28`, `192.168.10.224/28` e `192.168.10.240/28`. Con quale **unica** riga le può riassumere esattamente?

<a id="V-L34-12"></a>
### V-L34-12 · ripasso L21 · scelta singola

Un router riceve un pacchetto da inoltrare con TTL uguale a 1. Che cosa fa?

- **A.** Lo inoltra con TTL 0: sarà il prossimo router a scartarlo.
- **B.** Lo scarta senza avvisare nessuno.
- **C.** Lo inoltra senza toccare il TTL, perché la destinazione è vicina.
- **D.** Lo scarta e manda al mittente un ICMP Time Exceeded.

---

<a id="L34_S"></a>
## 34.11 Soluzioni ragionate

<a id="S-V-L34-01"></a>
### Soluzione V-L34-01

**Risposta corretta: C.**

- **A.** I PC della LAN non compaiono nella tabella uno per uno: compare la loro rete.
- **B.** La rete collegata è la riga `C 10.1.5.64/26`.
- **C.** Corretta: la `L` è l'indirizzo del router su quell'interfaccia, con `/32`.
- **D.** Le route imparate hanno codici come `O` o `D`, con next hop.

Rileggi [34.3](#L34_3).

<a id="S-V-L34-02"></a>
### Soluzione V-L34-02

Fonte **OSPF** (`O`); distanza amministrativa **110**; metrica **3**; next hop **`10.1.255.2`**; interfaccia d'uscita **GigabitEthernet0/0/1**. L'età è `00:25:13`. Rileggi [34.3](#L34_3).

<a id="S-V-L34-03"></a>
### Soluzione V-L34-03

`10.1.4.130` sta in `/0`, `/8`, `/16` e `/22` (blocco 4–7 nel terzo ottetto); **non** in `10.1.5.0/24`, perché il terzo ottetto è 4. Vince **`O 10.1.4.0/22`**, next hop **`10.1.255.2`**. Rileggi [34.4](#L34_4).

<a id="S-V-L34-04"></a>
### Soluzione V-L34-04

**Risposte corrette: A, C, E.**

- **A.** Corretta.
- **B.** Fra prefissi diversi decide il prefisso più lungo; la distanza sceglie fra fonti dello **stesso** prefisso.
- **C.** Corretta.
- **D.** OSPF ha **110**; 120 è RIP.
- **E.** Corretta: 255 significa «fonte inaffidabile».

Rileggi [34.5](#L34_5).

<a id="S-V-L34-05"></a>
### Soluzione V-L34-05

Stesso prefisso, fonti diverse: entra la **statica**, distanza 1 contro 110. In `show ip route` compare `S 10.50.0.0/16 [1/0]`. Se togli la statica, la route OSPF, che il router conosceva ma teneva da parte, entra nella tabella: `O 10.50.0.0/16 [110/2]`. Rileggi [34.5](#L34_5).

<a id="S-V-L34-06"></a>
### Soluzione V-L34-06

**Vero.** La default `0.0.0.0/0` contiene tutti gli indirizzi: c'è sempre almeno una riga che corrisponde. Il router può ancora scartare pacchetti per **altri** motivi (TTL a zero, next hop che non risponde all'ARP, un'ACL che lo vieta in L55), ma non per «nessuna route». Rileggi [34.6](#L34_6).

<a id="S-V-L34-07"></a>
### Soluzione V-L34-07

**Ordine corretto: C, E, D, A, B**, come in 34.2.

Va bene anche **C, E, A, D, B**: alcuni router cercano prima la riga e poi diminuiscono il TTL, e il risultato è lo stesso. Gli altri passi hanno un posto fisso: prima si controlla e si toglie il frame, alla fine si costruisce quello nuovo. Rileggi [34.2](#L34_2).

<a id="S-V-L34-08"></a>
### Soluzione V-L34-08

L'errore è usare la distanza amministrativa fra prefissi **diversi**. `10.1.5.9` sta sia in `10.1.0.0/16` sia in `10.1.5.0/24` (e anche nel `/22` e nell'`/8`): vince il **prefisso più lungo**, cioè **`O 10.1.5.0/24`** via `10.1.255.2`. La distanza amministrativa conta solo se due fonti offrono la **stessa** rete. Rileggi [34.4](#L34_4).

<a id="S-V-L34-09"></a>
### Soluzione V-L34-09

- `C 192.168.10.160/27`: consegna diretta (la rete del PC: `.172` con maschera `/27` dà `.160`).
- `S* 0.0.0.0/0 via 192.168.10.161`: tutto il resto al gateway.

`192.168.10.201` sta nel blocco `.192`–`.207`, fuori dal `/27` del PC (`.160`–`.191`): vince la **default**, il PC consegna al gateway `.161`. È la decisione «remota» di L13, letta come tabella. Rileggi [13.5 in L13](L13_ipv4.md#L13_5).

<a id="S-V-L34-10"></a>
### Soluzione V-L34-10

**Risposta corretta: A.**

- **A.** Corretta: il MAC del **next hop**, scoperto con ARP se non è già in tabella.
- **B.** `10.1.9.1` è lontano: il frame arriva solo fino al prossimo router.
- **C.** Il broadcast si usa per la richiesta ARP, non per consegnare il pacchetto.
- **D.** Il MAC del PC era l'**origine** del frame del primo tratto, che il router ha buttato.

Rileggi [20.5 in L20](L20_arp.md#L20_5).

<a id="S-V-L34-11"></a>
### Soluzione V-L34-11

**`192.168.10.192/26`.** Quattro `/28` consecutive sono 64 indirizzi (da .192 a .255), e 192 è multiplo di 64: il blocco è allineato. Quattro reti = 2 bit in meno: da `/28` a `/26`. Rileggi [17.6 in L17](L17_subnetting_3.md#L17_6).

<a id="S-V-L34-12"></a>
### Soluzione V-L34-12

**Risposta corretta: D.**

- **A.** Il router stesso porta il TTL a 0 e scarta: un pacchetto con TTL 0 non viene mai inoltrato.
- **B.** Di norma il router avvisa il mittente con il Time Exceeded.
- **C.** Ogni router diminuisce il TTL, qualunque sia la distanza.
- **D.** Corretta: è il meccanismo su cui si basa traceroute.

Rileggi [21.2 in L21](L21_icmp_ping_traceroute.md#L21_2).

---

<a id="L34_K"></a>
## 34.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L34-01 | Con quale regola un router sceglie la riga per un pacchetto? | Il prefisso più lungo che contiene la destinazione |
| K-L34-02 | Che cosa sono i due numeri in `[110/2]`? | Distanza amministrativa / metrica |
| K-L34-03 | Distanze amministrative di connessa, statica, EIGRP, OSPF, RIP? | 0, 1, 90, 110, 120 |
| K-L34-04 | Distanze di eBGP e iBGP? | 20 e 200 |
| K-L34-05 | Quando conta la distanza amministrativa? | Quando fonti diverse offrono lo stesso prefisso |
| K-L34-06 | Che cosa sono le righe `C` e `L`? | Rete collegata a un'interfaccia accesa; indirizzo del router su quell'interfaccia (/32) |
| K-L34-07 | Che cos'è il gateway of last resort? | Il next hop della route di default `0.0.0.0/0` |
| K-L34-08 | Pacchetto senza route e senza default? | Scartato, con ICMP Destination Unreachable al mittente |
| K-L34-09 | Che cos'è l'ECMP? | Più strade dello stesso protocollo con la stessa metrica, usate insieme |
| K-L34-10 | Comando che mostra la riga scelta per un indirizzo? | `show ip route <indirizzo>` |

---

<a id="L34_F"></a>
## Fonti della lezione

- F. Baker (a cura di), *Requirements for IP Version 4 Routers*, RFC 1812, 1995 (§ 5.2.4, ricerca della route e prefisso più lungo; § 5.3.1, TTL).
- V. Fuller, T. Li, *Classless Inter-domain Routing (CIDR)*, RFC 4632, 2006 (prefisso più lungo).
- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, sezioni sulla tabella di routing e sulla distanza amministrativa (tabella dei valori predefiniti).
- Cisco, documento tecnico *Understand Administrative Distance* (ID 15986, 20/7/2026).
- Cisco, *IP Switching: Cisco Express Forwarding* e *IP Routing Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* (CEF e FIB).
- Cisco, documento tecnico 47121, *Configure Policy-based Routing with Next-Hop Commands* (20/11/2023) (`% Network not in table` su un router che ha la route di default): <https://www.cisco.com/c/en/us/support/docs/ip/ip-routed-protocols/47121-pbr-cmds-ce.html>.
- Cisco, programma ufficiale dell'esame 200-301 v2.0, obiettivo 3.1.

La tabella di `R-PALESTRA` è costruita a scopo didattico e il nome è inventato. L'elenco dei codici in testa a `show ip route` cambia fra versioni di IOS e IOS XE: qui è accorciato. Il formato di `show ip route <indirizzo>` e il messaggio `% Network not in table` sono quelli di IOS classico e IOS XE; in Packet Tracer possono differire.

---

[← Lezione 33 · CDP e LLDP](L33_cdp_lldp.md) · [Indice](../README.md#indice) · [Lezione 35 · Primo router e collegamenti L3 →](L35_primo_router.md)
