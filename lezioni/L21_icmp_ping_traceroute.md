<a id="l21"></a>
# Lezione 21 · ICMP, ping, traceroute e Neighbor Discovery

*Parte III · Indirizzi e destinazioni*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 21.4. |
| **Ti serve** | Quaderno e il terminale del tuo computer, con la connessione a Internet. |
| **Prima di questa lezione** | [L19 IPv6: prefissi e assegnazione](L19_ipv6_prefissi.md) (SLAAC, annunci del router) e [L20 ARP](L20_arp.md) (dall'IP al MAC, MAC e IP a ogni salto). |
| **Esame CCNA v2.0** | 2.4 e la diagnosi in generale: interpretare `ping` e `traceroute` (anche i simboli di Cisco IOS), il TTL, i messaggi ICMP; il ruolo del Neighbor Discovery in IPv6. |

**Alla fine di questa lezione saprai:**

1. spiegare che cos'è **ICMP** e riconoscere i suoi messaggi principali;
2. leggere l'esito di un **ping**: risposta, scadenza, destinazione irraggiungibile, TTL, tempi, e i simboli `!`, `.`, `U` di Cisco;
3. spiegare come funziona **traceroute** con il **TTL**, e leggere le sue righe, comprese quelle con gli asterischi;
4. distinguere «non risponde al ping» da «è spento»;
5. descrivere il **Neighbor Discovery** di IPv6: RS, RA, NS, NA, il multicast del nodo sollecitato e il controllo dei duplicati.

---

<a id="l21_1"></a>
## 21.1 Il caso di oggi: «il ping non risponde, quindi è giù?»

La **Cooperativa Agricola Valle Verde** ha un gestionale online ospitato da un fornitore. Un lunedì gli impiegati non riescono ad aprirlo. Il responsabile, che ha letto qualcosa in rete, apre il terminale:

```
C:\> ping gestionale.valleverde.example
Esecuzione di Ping gestionale.valleverde.example [203.0.113.120] con 32 byte di dati:
Richiesta scaduta.
Richiesta scaduta.
Richiesta scaduta.
Richiesta scaduta.
```

Chiama il fornitore, arrabbiato: «Il vostro server è spento!». Il fornitore risponde calmo: «Il server è acceso e funziona: lo stanno usando duecento clienti. E non risponde al ping da anni, per scelta».

Chi ha ragione? E se il server funziona, perché gli impiegati non riescono ad aprirlo? Alla fine della lezione saprai usare ping e traceroute come strumenti, invece che come oracoli.

<a id="l21_p"></a>
### Prova a indovinare

<a id="p-l21-01"></a>
**Prova a indovinare · P-L21-01** · *previsione*

Un server non risponde al ping. Che cosa puoi concludere con certezza?

- **A.** Che è spento.
- **B.** Che è rotto il cavo della tua scheda di rete.
- **C.** Niente di certo: può essere spento, irraggiungibile, oppure configurato per non rispondere.
- **D.** Che il DNS non funziona.

<a id="p-l21-02"></a>
**Prova a indovinare · P-L21-02** · *previsione*

Traceroute riesce a scoprire, uno per uno, i router che un pacchetto attraversa. Come fa?

- **A.** Chiede a ogni router l'elenco dei router successivi.
- **B.** Legge la strada scritta nel pacchetto di risposta del destinatario.
- **C.** Consulta un elenco pubblico dei router di Internet.
- **D.** Manda pacchetti con una «durata» crescente: ogni router che li vede scadere lo segnala.

Le risposte arriveranno nei paragrafi 21.3 e 21.4.

<a id="l21_r"></a>
### Cosa ti serve già sapere

<a id="r-l21-01"></a>
**Controllo lampo · R-L21-01**

Durante il viaggio di un pacchetto attraverso più router, che cosa resta uguale: i MAC o gli IP?

<details>
<summary>Riscontro</summary>

Gli **IP** (salvo il NAT). I MAC cambiano a ogni tratto. Rileggi [20.5 in L20](L20_arp.md#l20_5).

</details>

<a id="r-l21-02"></a>
**Controllo lampo · R-L21-02**

In IPv6, che cosa sostituisce il broadcast? E da chi riceve il prefisso un PC con SLAAC?

<details>
<summary>Riscontro</summary>

Il **multicast** (per esempio `ff02::1`). Il prefisso arriva dall'**annuncio del router** (RA). Rileggi [18.5 in L18](L18_ipv6.md#l18_5) e [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

</details>

---

<a id="l21_2"></a>
## 21.2 ICMP: i messaggi di servizio di IP

IP consegna pacchetti, ma non ha un modo per dire «qualcosa è andato storto». Per questo esiste **ICMP** (*Internet Control Message Protocol*): un piccolo protocollo che viaggia **dentro** i pacchetti IP e serve a segnalare errori e a fare diagnosi. Non porta dati degli utenti: porta **notizie sulla rete**.

<a id="t-l21-01"></a>
**Tabella 21.1 · T-L21-01** · i messaggi ICMP (IPv4) da conoscere

| Tipo | Nome | Chi lo manda e quando |
| --- | --- | --- |
| 8 | **Echo Request** | chi fa `ping`: «ci sei?» |
| 0 | **Echo Reply** | il destinatario: «ci sono» |
| 3 | **Destination Unreachable** | un router o l'host stesso: «non posso consegnare». Ha dei codici: rete irraggiungibile, host irraggiungibile, porta irraggiungibile, vietato dall'amministratore… |
| 11 | **Time Exceeded** | un router: «il pacchetto è scaduto (TTL a zero) prima di arrivare» |
| 5 | **Redirect** | un router: «per quella destinazione c'è una strada migliore, usa quest'altro router» |

In IPv6 esiste **ICMPv6**, con gli stessi compiti e numeri diversi (Echo Request 128, Echo Reply 129, …), più un compito in più: il **Neighbor Discovery** (paragrafo 21.6).

**Il TTL.** Ogni pacchetto IPv4 ha un campo **TTL** (*Time To Live*, tempo di vita); in IPv6 si chiama *Hop Limit*. Il mittente lo imposta a un valore iniziale e **ogni router** che inoltra il pacchetto lo **diminuisce di 1**. Se arriva a **0**, il router **scarta** il pacchetto e manda al mittente un **Time Exceeded**. Serve a evitare che un pacchetto giri per sempre se c'è un errore di routing che crea un anello.

I valori iniziali tipici: **128** per Windows, **64** per Linux e macOS; molti apparati di rete, fra cui di solito quelli Cisco, partono da **255**, il massimo possibile.

---

<a id="l21_3"></a>
## 21.3 Leggere un ping

`ping` manda alcuni **Echo Request** e aspetta gli **Echo Reply**. Che cosa può succedere?

<a id="t-l21-02"></a>
**Tabella 21.2 · T-L21-02** · gli esiti di un ping

| Esito (Windows) | Che cosa significa | Dove guardare |
| --- | --- | --- |
| `Risposta da 203.0.113.50: byte=32 durata=18ms TTL=54` | il destinatario ha risposto | tutto bene fino al destinatario, per ICMP |
| `Richiesta scaduta.` | nessuna risposta entro il tempo di attesa | destinatario spento, strada interrotta, **oppure ICMP bloccato** da un firewall |
| `Risposta da 192.168.10.23: Host di destinazione non raggiungibile.` | è il **tuo PC** (o il tuo router) a dire che non sa consegnare | se risponde il tuo PC: di solito nessuno ha risposto alla sua richiesta ARP. Controlla la destinazione, se è nella tua rete, oppure il **gateway**, se la destinazione è fuori. Se risponde un router: il router non sa arrivarci |
| `Impossibile trovare l'host …` | il nome non è stato tradotto in IP | la traduzione dei nomi, cioè il **DNS** (L44). Prova prima il ping a un indirizzo IP: se non risponde nemmeno quello, il problema può essere la rete |

**Il TTL della risposta dice qualcosa in più.** Se ricevi `TTL=54`, il server ha probabilmente cominciato da 64 (Linux) e la risposta ha attraversato 64 − 54 = **10** router. Con `TTL=118`, probabilmente un Windows a 10 router di distanza. È una stima, ma utile.

**Sugli apparati Cisco** il ping mostra un simbolo per ogni pacchetto:

| Simbolo | Significato |
| --- | --- |
| `!` | risposta ricevuta |
| `.` | nessuna risposta entro il tempo di attesa |
| `U` | ricevuto un «destinazione irraggiungibile» |

```
Router# ping 192.168.10.10
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.10.10, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/2 ms
```

Il punto all'inizio seguito da quattro `!` è il classico: il primo pacchetto è andato perso mentre il router faceva ARP (L20), gli altri sono arrivati.

Ecco la risposta a **P-L21-01**: è la **C**. Un ping senza risposta **non** dimostra che il server sia spento (**A**): molti server e firewall **scartano** gli Echo Request per scelta, per non farsi scoprire o per ridurre il rumore. Non dice nemmeno dove sia il problema (**B**): potrebbe essere ovunque lungo la strada. E il DNS (**D**) non c'entra con la risposta al ping: il nome è stato tradotto in `203.0.113.120`, quindi il problema, se c'è, sta altrove.

<a id="q-l21-01"></a>
**Ferma e prova · Q-L21-01** · *scelta singola*

Da un router Cisco lanci un ping e ottieni `U.U.U`. Che cosa significa?

- **A.** Tutto bene: `U` vuol dire «up».
- **B.** Il destinatario ha risposto a tre pacchetti su cinque.
- **C.** Alcuni pacchetti hanno ricevuto un «destinazione irraggiungibile», gli altri nessuna risposta.
- **D.** Il ping è stato interrotto dall'utente.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** `U` sta per *unreachable*, irraggiungibile.
- **B.** Le risposte sono `!`.
- **C.** Giusto: un router (spesso uno lungo la strada) segnala che non sa consegnare. I punti in mezzo sono tipici: molti router limitano quanti messaggi di errore mandano al secondo.
- **D.** L'interruzione non produce questi simboli.

</details>

---

<a id="l21_4"></a>
## 21.4 Traceroute: la strada, router per router

Traceroute usa il TTL in modo furbo.

1. Manda un pacchetto con **TTL = 1**. Il primo router lo riceve, porta il TTL a 0, lo scarta e risponde con un **Time Exceeded**. Il mittente ora conosce l'indirizzo del **primo** router.
2. Manda un pacchetto con **TTL = 2**. Il primo router lo inoltra (TTL 1), il secondo lo scarta e risponde. Ora conosce il **secondo**.
3. E così via, aumentando il TTL di 1, finché risponde il **destinatario**.

Per ogni passo manda di solito **tre** pacchetti, e mostra i tre tempi.

Ecco la risposta a **P-L21-02**: è la **D**. Pacchetti con una «durata» (il TTL) crescente: ogni router che li vede scadere lo segnala con un Time Exceeded. I router non si scambiano elenchi di router successivi (**A**), nel pacchetto di risposta la strada non è scritta (**B**), e non esiste un elenco pubblico dei router (**C**).

<a id="f-l21-01"></a>
**Figura 21.1**

![Il PC invia pacchetti con TTL crescente. Il primo scade al primo router, che risponde con un messaggio Time Exceeded; il secondo scade al secondo router; e così via, finché un pacchetto arriva al destinatario, che risponde. La lista delle risposte è la strada.](../figure/L21/F-L21-01.svg)

Traceroute manda pacchetti con TTL 1, 2, 3…: ciascuno scade un router più in là, e quel router lo segnala.

La figura mostra un caso semplificato: tre router, tutti rispondono, e il server è al quarto passo. Una strada vera può essere più lunga e avere tratti silenziosi. Ecco il traceroute dal PC di Marta verso il server della cooperativa:

```
C:\> tracert 203.0.113.120

Traccia instradamento verso 203.0.113.120 su un massimo di 30 punti di passaggio

  1     1 ms     1 ms     1 ms  192.168.10.1
  2     8 ms     7 ms     8 ms  198.51.100.38
  3     9 ms     9 ms    10 ms  198.51.100.9
  4     *        *        *     Richiesta scaduta.
  5    18 ms    17 ms    18 ms  203.0.113.1
  6     *        *        *     Richiesta scaduta.
  7     *        *        *     Richiesta scaduta.
  …
```

Come si legge:

- riga 1: il gateway dell'ufficio. Tempi bassissimi: è a un passo;
- riga 2: il primo router del provider, dall'altra parte della linea dell'officina;
- riga 4: un router che **non risponde** con i Time Exceeded, per scelta. Gli asterischi **non** sono un guasto: la riga 5 risponde, quindi i pacchetti passano;
- dalla riga 6 in poi: asterischi **fino alla fine**. O la strada si interrompe dopo `203.0.113.1`, o il destinatario (come il server del caso) non risponde ai pacchetti di traceroute. Senza altre prove, non si può dire.

**I comandi:** `tracert` su Windows, `traceroute` su macOS, Linux e Cisco IOS (su Linux, se manca, `tracepath`). Attenzione a una differenza: `tracert` di Windows usa ICMP Echo Request, mentre `traceroute` di Linux, macOS e Cisco IOS usa per impostazione pacchetti UDP. Un firewall può lasciar passare gli uni e non gli altri, e due sistemi possono mostrare risultati diversi verso la stessa destinazione.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, spiega a voce: che cosa fa un router quando il TTL arriva a zero? Che cosa vuol dire una riga di asterischi seguita da righe con risposta?

---

<a id="l21_5"></a>
## 21.5 Torniamo alla cooperativa

<a id="es-l21-01"></a>
**Esempio svolto · ES-L21-01** · usare gli strumenti nel modo giusto

1. **Il nome funziona?** Il ping ha tradotto `gestionale.valleverde.example` in `203.0.113.120`. Attenzione però: il PC e il modem ricordano per un po' le traduzioni già fatte (la **cache** DNS, L44). Gli impiegati avevano usato il gestionale fino a poco prima, quindi la traduzione può venire dalla memoria e non prova che il DNS raggiunga Internet.
2. **Il ping non risponde.** Da solo non prova niente: il fornitore dice che il server non risponde al ping per scelta. Va verificato con altri strumenti.
3. **Traceroute** dal PC della cooperativa: le prime righe si fermano dopo il gateway: `192.168.1.1` risponde, poi asterischi fino in fondo. Da un telefono con la rete mobile, invece, traceroute arriva fino a `203.0.113.1` (il router del fornitore) e il gestionale si apre nel browser.
4. **Conclusione:** il server funziona (dal telefono si apre); il problema sta fra la cooperativa e Internet. Un controllo: il ping al gateway risponde? Sì. Un ping a un indirizzo noto su Internet, per esempio `1.1.1.1`? **No**, e nemmeno con altri siti. La **linea Internet della cooperativa** è giù.
5. **Il colpevole:** il modem in fibra, dopo il temporale di metà mattina, è rimasto con la luce rossa della linea. Si chiama il provider della cooperativa, non il fornitore del gestionale.

**Il ragionamento in breve:** prova **più strumenti** e **più destinazioni**. Un'assenza di risposta non è una prova; un confronto (dal telefono sì, dall'ufficio no; il gateway sì, Internet no) lo è.

<a id="cg-l21-01"></a>
**Caso guidato · CG-L21-01** · quattro ping, un'ipotesi

Dal PC di Marta, che non riesce ad aprire alcun sito, il tecnico prova quattro ping. Completa il ragionamento.

| Ping verso | Esito | Che cosa ne deduci |
| --- | --- | --- |
| `127.0.0.1` | risposta | **________** |
| `192.168.10.1` (gateway) | risposta | **________** |
| `1.1.1.1` (Internet) | risposta | **________** |
| `www.fornitore.example` | «Impossibile trovare l'host» | **________** |

Qual è il problema più probabile? **________**

<details>
<summary>Riscontro</summary>

| Ping verso | Esito | Che cosa ne deduci |
| --- | --- | --- |
| `127.0.0.1` | risposta | il software di rete del PC funziona |
| `192.168.10.1` | risposta | cavo, scheda, indirizzo e rete locale funzionano |
| `1.1.1.1` | risposta | il gateway e la linea Internet funzionano |
| `www.fornitore.example` | «Impossibile trovare l'host» | il nome non viene tradotto |

Problema più probabile: il **DNS**, cioè il server dei nomi configurato sul PC è sbagliato o non risponde (L44). È la scala di diagnosi «dal vicino al lontano»: ogni gradino che funziona esclude una parte del problema.

</details>

---

<a id="l21_6"></a>
## 21.6 Neighbor Discovery: ARP e molto altro, in IPv6

In IPv6, ICMPv6 ha un compito che in IPv4 era di ARP e di altri meccanismi sparsi: il **Neighbor Discovery** (NDP). Usa cinque messaggi.

<a id="t-l21-03"></a>
**Tabella 21.3 · T-L21-03** · i messaggi del Neighbor Discovery

| Messaggio | Tipo ICMPv6 | A che cosa serve | Equivalente IPv4 |
| --- | --- | --- | --- |
| **Router Solicitation** (RS) | 133 | «ci sono router?» (a `ff02::2`) | — |
| **Router Advertisement** (RA) | 134 | «sono un router: ecco il prefisso, ecco le bandierine M e O» (a `ff02::1`, L19) | parte di DHCP |
| **Neighbor Solicitation** (NS) | 135 | «chi ha questo indirizzo IPv6? Dimmi il tuo MAC» | richiesta ARP |
| **Neighbor Advertisement** (NA) | 136 | «sono io, ecco il mio MAC» | risposta ARP |
| **Redirect** | 137 | «per quella destinazione usa un altro router» | ICMP Redirect |

**Niente broadcast: il multicast del nodo sollecitato.** Una richiesta ARP disturba **tutti**. Un NS invece va a un indirizzo multicast molto mirato, il **multicast del nodo sollecitato** (*solicited-node multicast*): `ff02::1:ff` seguito dalle **ultime 6 cifre** (24 bit) dell'indirizzo cercato. Ogni dispositivo si iscrive ai gruppi corrispondenti ai propri indirizzi, quindi il messaggio lo apre, in pratica, solo il destinatario.

<a id="es-l21-02"></a>
**Esempio svolto · ES-L21-02** · a quale gruppo va il NS?

Il PC di Marta cerca il MAC del server del gestionale, che in IPv6 ha `2001:db8:4f2a:1010::10`.

1. Ultime 6 cifre (24 bit) dell'indirizzo: espanso, l'ultimo gruppo è `0010` e il penultimo `0000`: le ultime 6 cifre sono `00` `0010` → `00:0010`.
2. Multicast del nodo sollecitato: `ff02::1:ff` + `00:0010` → **`ff02::1:ff00:10`**.

E per la stampante, con l'indirizzo EUI-64 `2001:db8:4f2a:1010:a65e:60ff:fe0b:3c9f` (L19)? Ultime 6 cifre: `0b` `3c9f` → **`ff02::1:ff0b:3c9f`**.

**Il ragionamento in breve:** `ff02::1:ff` + ultimi 24 bit dell'indirizzo cercato.

**Il controllo dei duplicati (DAD).** Prima di usare un indirizzo IPv6 unicast, per esempio uno costruito con SLAAC (L19), il dispositivo manda un NS **per il proprio indirizzo**, con origine `::` (l'indirizzo in prova non si può ancora usare). Se qualcuno risponde con un NA, l'indirizzo è già usato e non lo adotta. In IPv4 il controllo corrispondente è l'**ARP Probe**: una richiesta ARP per l'indirizzo che si vorrebbe usare, con IP mittente `0.0.0.0`. L'ARP gratuito di L20, invece, annuncia un indirizzo che il dispositivo sta già usando: può far scoprire un conflitto, ma solo a cose fatte.

**La tabella dei vicini.** Come la tabella ARP: `netsh interface ipv6 show neighbors` su Windows, `ndp -a` su macOS, `ip -6 neigh` su Linux; su Cisco IOS `show ipv6 neighbors`.

<a id="q-l21-02"></a>
**Ferma e prova · Q-L21-02** · *abbinamento*

Abbina il messaggio al suo scopo.

| Messaggio | Scopo |
| --- | --- |
| 1. RS | a. Annunciare prefisso e presenza di un router |
| 2. RA | b. Chiedere il MAC di un vicino IPv6 |
| 3. NS | c. Rispondere con il proprio MAC |
| 4. NA | d. Chiedere se ci sono router |

<details>
<summary>Riscontro</summary>

**1–d, 2–a, 3–b, 4–c.**

</details>

---

<a id="l21_7"></a>
## 21.7 Ping e traceroute dal tuo computer

<a id="a-l21-01"></a>
**Attività · A-L21-01** · dal vicino al lontano

Esegui, nell'ordine, e annota esito e tempi. Su macOS e Linux aggiungi `-c 4` al ping.

1. `ping 127.0.0.1`
2. `ping` al tuo gateway (A-L13-01)
3. `ping 1.1.1.1`
4. `ping` a un sito che usi spesso, per nome
5. `tracert 1.1.1.1` (Windows) oppure `traceroute 1.1.1.1` (macOS, Linux)

Per il punto 4, stima dal TTL quanti router ha attraversato la risposta. Per il punto 5, conta i salti e cerca righe con asterischi.

<details>
<summary>Che cosa aspettarsi</summary>

Tempi crescenti dal punto 1 al punto 4: meno di un millisecondo, pochi millisecondi, una decina o più. Il TTL delle risposte da Internet è spesso fra 50 e 60 (partito da 64) o fra 110 e 120 (partito da 128). Il traceroute verso `1.1.1.1` di solito richiede pochi salti, perché quel servizio ha server vicino a quasi tutti (è un indirizzo **anycast**, L18). Righe di asterischi in mezzo sono normali; se il punto 3 risponde e il 4 dà «impossibile trovare l'host», il problema è il DNS.

Alcuni siti non rispondono al ping: non è un guasto.

</details>

<a id="ct-l21-01"></a>
**Caso tuo · CT-L21-01** · l'ufficio che va «a scatti»

Un cliente lamenta che Internet va a scatti. Il ping al gateway mostra:

```
Risposta da 192.168.1.1: byte=32 durata=1ms TTL=64
Risposta da 192.168.1.1: byte=32 durata=245ms TTL=64
Richiesta scaduta.
Risposta da 192.168.1.1: byte=32 durata=2ms TTL=64
Risposta da 192.168.1.1: byte=32 durata=310ms TTL=64
Richiesta scaduta.
```

Che cosa ne deduci, e dove cerchi?

<details>
<summary>Soluzione</summary>

Il problema è **vicino**: già verso il **gateway**, a un solo passo, ci sono tempi molto variabili (da 1 a 310 ms) e perdite. Su una rete locale cablata sana i tempi verso il gateway sono stabili sotto pochi millisecondi. Le cause tipiche stanno fra il PC e il gateway:

- **Wi-Fi** debole o disturbato (la causa più comune: Parte VII);
- un **cavo** o una porta difettosi (errori CRC, L11; duplex sbagliato, L26);
- il gateway sovraccarico, o una **coda** piena per un trasferimento pesante (L06).

Primo passo: ripetere il ping da un PC **cablato**. Se è pulito, il colpevole è il Wi-Fi del primo PC; se no, si guarda il gateway e il carico della rete. Una buona risposta riconosce che il problema è **locale**, prima ancora di Internet.

</details>

---

<a id="l21_8"></a>
## 21.8 Spiegalo con parole tue

<a id="e-l21-01"></a>
**Spiegalo con parole tue · E-L21-01** · *risposta aperta*

Spiega al responsabile della cooperativa, in 5–7 righe, perché «il ping non risponde» non voleva dire «il server è spento», e come si è trovato il vero guasto. Usa le parole ping, firewall e confronto.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che molti server e **firewall** scartano i **ping** per scelta;
- dice che l'assenza di risposta, da sola, non distingue fra spento, irraggiungibile e silenzioso;
- spiega che il guasto si è trovato con un **confronto** (dal telefono il server funzionava, dall'ufficio niente rispondeva oltre il gateway).

**Esempio:** «Il ping è come suonare il campanello: se nessuno apre, non sai se la casa è vuota o se semplicemente non aprono agli sconosciuti. Molti firewall scartano i ping per scelta, e molti server, come quello del gestionale, sono configurati per non rispondere. Per capire, abbiamo fatto un confronto: dal telefono il gestionale si apriva, quindi il server era acceso; dall'ufficio nemmeno 1.1.1.1 rispondeva, mentre il nostro router sì. Il guasto era la nostra linea Internet, non il fornitore.»

</details>

---

<a id="l21_r2"></a>
## Riepilogo

- **ICMP** porta notizie sulla rete dentro i pacchetti IP: Echo Request (8) / Reply (0), Destination Unreachable (3), Time Exceeded (11), Redirect (5). In IPv6: **ICMPv6**.
- **TTL** (IPv6: Hop Limit): ogni router lo diminuisce di 1; a 0 il pacchetto è scartato e torna un Time Exceeded. Valori iniziali tipici: Windows 128, Linux e macOS 64.
- **Ping:** risposta, «richiesta scaduta» (anche ICMP bloccato!), «host non raggiungibile» (da chi?), «impossibile trovare l'host» (DNS). Cisco: `!` risposta, `.` nessuna risposta in tempo, `U` irraggiungibile.
- **Nessuna risposta al ping non prova che un host sia spento.** Confronta strumenti e destinazioni.
- **Traceroute:** TTL crescente, ogni router che vede scadere il pacchetto risponde. Asterischi in mezzo con risposte dopo = router silenzioso, non guasto. `tracert` (Windows, ICMP), `traceroute` (macOS, Linux e Cisco IOS, UDP).
- **Neighbor Discovery** (ICMPv6): RS 133, RA 134, **NS 135**, **NA 136**, Redirect 137. NS al **multicast del nodo sollecitato** `ff02::1:ff` + ultimi 24 bit. **DAD:** NS per il proprio indirizzo, da `::`.

---

<a id="l21_v"></a>
## 21.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L14, L19 e L20. Annota la sicurezza, poi controlla nel paragrafo 21.10.

<a id="v-l21-01"></a>
### V-L21-01 · scelta singola

Un router riceve un pacchetto con TTL = 1 da inoltrare verso un'altra rete. Che cosa fa?

- **A.** Lo inoltra con TTL = 0.
- **B.** Lo inoltra con TTL = 1, perché il valore è ancora valido.
- **C.** Lo rimanda al mittente.
- **D.** Lo scarta e manda al mittente un Time Exceeded.

<a id="v-l21-02"></a>
### V-L21-02 · scenario

Una risposta al ping arriva con `TTL=113`. Da che valore è partita probabilmente, e quanti router ha attraversato?

<a id="v-l21-03"></a>
### V-L21-03 · scelta singola

Su un router Cisco il ping mostra `!!!!!`. Che cosa significa?

- **A.** Cinque risposte ricevute
- **B.** Cinque errori
- **C.** Cinque pacchetti senza risposta entro il tempo di attesa
- **D.** Cinque destinazioni irraggiungibili

<a id="v-l21-04"></a>
### V-L21-04 · lettura di un output

```
  1    <1 ms   <1 ms   <1 ms  192.168.10.1
  2     9 ms    8 ms    9 ms  198.51.100.38
  3     *       *       *     Richiesta scaduta.
  4    15 ms   14 ms   15 ms  198.51.100.77
  5    16 ms   16 ms   15 ms  203.0.113.80
```

C'è un guasto al salto 3? Motiva.

<a id="v-l21-05"></a>
### V-L21-05 · vero o falso, con motivazione

«Il messaggio "Impossibile trovare l'host" di ping indica che il cavo di rete è scollegato.»

<a id="v-l21-06"></a>
### V-L21-06 · calcolo

Scrivi il multicast del nodo sollecitato per l'indirizzo `fe80::91c4:7e2:3b5a:c08d`.

<a id="v-l21-07"></a>
### V-L21-07 · risposta aperta

Perché il Neighbor Discovery usa il multicast del nodo sollecitato invece di un messaggio a tutti, come ARP?

<a id="v-l21-08"></a>
### V-L21-08 · ripasso L20 · scelta singola

Un router Cisco si è appena riavviato. Il ping verso un host della rete collegata, acceso da ore, mostra `.!!!!`. Qual è la causa più probabile del primo punto?

- **A.** L'host era spento al primo pacchetto.
- **B.** Il router stava ancora cercando il MAC dell'host con ARP.
- **C.** Il primo ping è sempre un test.
- **D.** Il TTL del primo pacchetto era 0.

<a id="v-l21-09"></a>
### V-L21-09 · ripasso L19 · scelta singola

Quale messaggio ICMPv6 porta il prefisso usato da SLAAC?

- **A.** Neighbor Solicitation
- **B.** Neighbor Advertisement
- **C.** Router Advertisement
- **D.** Echo Reply

<a id="v-l21-10"></a>
### V-L21-10 · ripasso L14 · scenario

Nel traceroute di un cliente, il secondo salto ha indirizzo `100.72.5.1`. Che cosa ti dice questo indirizzo sul suo provider?

---

<a id="l21_s"></a>
## 21.10 Soluzioni ragionate

<a id="s-v-l21-01"></a>
### Soluzione V-L21-01

**Risposta corretta: D.**

- **A.** Un pacchetto con TTL 0 non viene mai inoltrato.
- **B.** Il router diminuisce sempre il TTL prima di inoltrare.
- **C.** Il pacchetto non viene rimandato: viene mandato un messaggio ICMP.
- **D.** Corretta: il TTL scende a 0, il pacchetto è scartato e il mittente riceve un Time Exceeded. È su questo che si basa traceroute.

<a id="s-v-l21-02"></a>
### Soluzione V-L21-02

Probabilmente da **128** (un sistema Windows): 128 − 113 = **15** router. È una stima: il valore iniziale non viaggia nel pacchetto, si deduce dai valori tipici.

<a id="s-v-l21-03"></a>
### Soluzione V-L21-03

**Risposta corretta: A.**

- **A.** Corretta.
- **B.** Gli errori si vedono con `U` o `.`.
- **C.** Sarebbero punti.
- **D.** Sarebbero `U`.

<a id="s-v-l21-04"></a>
### Soluzione V-L21-04

**No.** Il router del salto 3 non risponde ai pacchetti di traceroute (per scelta o per limitazione), ma i salti 4 e 5 rispondono: i pacchetti **passano** da lui. Il destinatario `203.0.113.80` è stato raggiunto.

<a id="s-v-l21-05"></a>
### Soluzione V-L21-05

**Falso.** «Impossibile trovare l'host» vuol dire che il **nome** non è stato tradotto in un indirizzo IP. Con il cavo scollegato non funzionerebbe nemmeno il **DNS**, certo, ma il messaggio da solo non prova che la causa sia il cavo: bisogna provare un ping a un **indirizzo IP**, per esempio il gateway.

<a id="s-v-l21-06"></a>
### Soluzione V-L21-06

Ultime 6 cifre: dal penultimo gruppo `3b5a` le ultime due, `5a`; dall'ultimo `c08d` → `5a:c08d`. Multicast: **`ff02::1:ff5a:c08d`**.

<a id="s-v-l21-07"></a>
### Soluzione V-L21-07

Perché un messaggio a tutti costringe **ogni** dispositivo ad aprirlo e scartarlo, consumando lavoro. Il messaggio al multicast del nodo sollecitato, invece, lo apre in pratica solo il dispositivo che ha le ultime 24 cifre binarie uguali all'indirizzo cercato: di solito uno solo. Le schede di rete moderne scartano i multicast dei gruppi a cui non sono iscritte senza disturbare il sistema.

<a id="s-v-l21-08"></a>
### Soluzione V-L21-08

**Risposta corretta: B.**

- **A.** L'host era acceso da ore.
- **B.** Corretta: dopo il riavvio la tabella ARP del router è vuota. Mentre aspettava la risposta ARP, il router non ha potuto consegnare il primo Echo Request, che è andato perso.
- **C.** Non esiste un «ping di prova».
- **D.** Il TTL non c'entra: l'host è nella rete collegata.

Rileggi [20.4 in L20](L20_arp.md#l20_4).

<a id="s-v-l21-09"></a>
### Soluzione V-L21-09

**Risposta corretta: C.**

- **A.** NS chiede il MAC di un vicino.
- **B.** NA risponde con il MAC.
- **C.** Corretta.
- **D.** Echo Reply è la risposta al ping.

Rileggi [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

<a id="s-v-l21-10"></a>
### Soluzione V-L21-10

`100.72.5.1` sta in `100.64.0.0/10` (da 100.64 a 100.127), lo **spazio condiviso dei provider**: è un **indizio** che il provider usi il **CGNAT**, cioè metta più clienti dietro un indirizzo pubblico. Per esserne sicuro, controlla l'indirizzo WAN del modem-router del cliente: se è anch'esso in `100.64.0.0/10` (o privato), il cliente non ha un indirizzo pubblico tutto suo. Rileggi [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

---

<a id="l21_k"></a>
## 21.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L21-01 | Tipi ICMP di Echo Request, Echo Reply, Unreachable, Time Exceeded? | 8, 0, 3, 11 |
| K-L21-02 | Che cosa fa un router con TTL che arriva a 0? | Scarta il pacchetto e manda un Time Exceeded |
| K-L21-03 | TTL iniziali tipici dei computer? | Windows 128, Linux/macOS 64 |
| K-L21-04 | Simboli del ping Cisco? | `!` risposta, `.` nessuna risposta in tempo, `U` irraggiungibile |
| K-L21-05 | Un ping senza risposta prova che l'host è spento? | No: può essere irraggiungibile o filtrare ICMP |
| K-L21-06 | Come funziona traceroute? | TTL crescente; ogni router che lo vede scadere risponde con Time Exceeded |
| K-L21-07 | I cinque messaggi NDP e i loro tipi? | RS 133, RA 134, NS 135, NA 136, Redirect 137 |
| K-L21-08 | Multicast del nodo sollecitato? | `ff02::1:ff` + ultimi 24 bit dell'indirizzo |
| K-L21-09 | Che cos'è il DAD? | NS per il proprio indirizzo (origine `::`) per scoprire duplicati |

---

<a id="l21_f"></a>
## Fonti della lezione

- J. Postel, *Internet Control Message Protocol*, RFC 792, 1981.
- A. Conta e altri, *ICMPv6*, RFC 4443, 2006.
- T. Narten e altri, *Neighbor Discovery for IPv6*, RFC 4861, 2007; RFC 4862 (DAD).
- S. Cheshire, *IPv4 Address Conflict Detection*, RFC 5227, 2008 (ARP Probe e ARP gratuito).
- R. Braden, *Requirements for Internet Hosts*, RFC 1122, 1989 (§ 2.3.2.2: il primo pacchetto perso durante ARP).
- Cisco, *Troubleshooting Incomplete Adjacencies with CEF* (documento 17812, 7/6/2006): il primo pacchetto del ping e la richiesta ARP. https://www.cisco.com/c/en/us/support/docs/ip/express-forwarding-cef/17812-cef-incomp.html.
- Cisco, *Understand Ping and Traceroute Commands* (documento 12778, 3/9/2026): significato dei simboli.
- Microsoft, documentazione di `ping` e `tracert`.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 2.4.

La Cooperativa Valle Verde è inventata. I messaggi di Windows sono quelli della versione italiana e possono variare leggermente fra versioni.

---

[← Lezione 20 · ARP: dall'IP al MAC](L20_arp.md) · [Indice](../README.md#indice) · [Lezione 22 · TCP e UDP →](L22_tcp_udp.md)
