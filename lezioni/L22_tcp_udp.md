<a id="l22"></a>
# Lezione 22 · TCP e UDP

*Parte III · Indirizzi e destinazioni*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 22.4. |
| **Ti serve** | Quaderno e il terminale del tuo computer. Per l'attività 22.7, Packet Tracer. |
| **Prima di questa lezione** | [L07 Protocolli e livelli](L07_protocolli_e_livelli.md) (incapsulamento, livello di trasporto) e [L13 IPv4](L13_ipv4.md). |
| **Esame CCNA v2.0** | Base: il confronto fra TCP e UDP non è un obiettivo a sé della v2.0, ma è presupposto ovunque. Anche le porte dei servizi più comuni, che tornano in tutto l'esame (ACL, NAT, servizi di rete). |

**Alla fine di questa lezione saprai:**

1. spiegare a che cosa servono le **porte** e che cos'è una **coppia indirizzo-porta** (*socket*);
2. confrontare **TCP** e **UDP**: affidabilità, ordine, controllo del flusso, intestazione, velocità;
3. descrivere l'**apertura in tre passi** (*three-way handshake*) e la chiusura di una connessione TCP;
4. spiegare **numeri di sequenza**, **conferme** e **finestra**;
5. scegliere fra TCP e UDP per un'applicazione, e riconoscere le **porte note** dei servizi principali.

---

<a id="l22_1"></a>
## 22.1 Il problema di oggi: la videochiamata che scatta

Ogni mattina alle 9:30 Marta fa la videochiamata con il fornitore dei ricambi. Il backup che intasava l'upload è stato spostato alla sera da tempo (L06), e per settimane tutto è filato liscio. Da qualche giorno, però, quando il gestionale scarica il catalogo aggiornato, la videochiamata **scatta** di nuovo, in un modo diverso: è Marta a vedere e sentire male il fornitore, non il contrario. L'immagine si blocca per un attimo, la voce salta una parola, poi tutto riprende. Il catalogo, invece, arriva sempre intero.

> «Se la rete perde qualcosa, perché il catalogo arriva perfetto e la videochiamata no? E perché la videochiamata non si ferma ad aspettare il pezzo mancante, come fa il catalogo?»

La risposta sta in un livello che finora abbiamo solo nominato: il **trasporto** (L07). Due protocolli, **TCP** e **UDP**, con due filosofie opposte.

<a id="l22_p"></a>
### Prova a indovinare

<a id="p-l22-01"></a>
**Prova a indovinare · P-L22-01** · *previsione*

Un pacchetto della videochiamata va perso. Che cosa conviene fare all'applicazione?

- **A.** Fermarsi e chiederne una copia, a costo di bloccare l'immagine.
- **B.** Andare avanti senza: un pezzo di immagine vecchio di mezzo secondo non serve più.
- **C.** Chiudere la chiamata e ricominciare.
- **D.** Rimandare tutto il secondo di audio e video.

<a id="p-l22-02"></a>
**Prova a indovinare · P-L22-02** · *previsione*

Sul PC di Marta sono aperti il browser con tre siti, il gestionale e la videochiamata. Arriva un pacchetto con l'IP del PC. Come fa il PC a sapere a quale programma consegnarlo?

- **A.** Dal MAC di destinazione.
- **B.** Dal numero di **porta** nell'intestazione di trasporto.
- **C.** Lo consegna a tutti i programmi, e ognuno tiene ciò che gli serve.
- **D.** Dall'ordine di arrivo.

Le risposte arriveranno nei paragrafi 22.2 e 22.3.

<a id="l22_r"></a>
### Cosa ti serve già sapere

<a id="r-l22-01"></a>
**Controllo lampo · R-L22-01**

Nel modello TCP/IP, quali sono i cinque livelli, dall'alto in basso? Come si chiama l'unità del livello di trasporto?

<details>
<summary>Riscontro</summary>

Applicazione, **trasporto**, rete, collegamento dati, fisico. L'unità del trasporto è il **segmento** (per UDP si dice spesso **datagramma**). Rileggi [7.4 in L07](L07_protocolli_e_livelli.md#l07_4) e [7.6](L07_protocolli_e_livelli.md#l07_6).

</details>

<a id="r-l22-02"></a>
**Controllo lampo · R-L22-02**

L'indirizzo IP identifica… che cosa, esattamente?

<details>
<summary>Riscontro</summary>

Un'**interfaccia** di un dispositivo in una rete: dice **a quale computer** arriva il pacchetto, non a quale programma. Rileggi [13.2 in L13](L13_ipv4.md#l13_2).

</details>

---

<a id="l22_2"></a>
## 22.2 Le porte: dal computer al programma

L'indirizzo IP porta il pacchetto al **computer** giusto. Ma su quel computer girano decine di programmi che usano la rete. Serve un secondo indirizzo, più piccolo, che dica **a quale programma** consegnare: la **porta**.

Una porta è un numero da **0 a 65535** (16 bit), scritto nell'intestazione del livello di trasporto. Ogni segmento ha una **porta di origine** e una **porta di destinazione**.

- I **servizi** (un server web, un server di posta) ascoltano su porte **note e fisse**: chi vuole un sito web sa che deve bussare alla porta **443** (HTTPS) o **80** (HTTP).
- I **client** (il browser di Marta) usano come origine una porta **temporanea** (*effimera*), scelta dal sistema operativo per ogni connessione e liberata alla fine.

<a id="t-l22-01"></a>
**Tabella 22.1 · T-L22-01** · gli intervalli delle porte

| Intervallo | Nome | Uso |
| --- | --- | --- |
| 0–1023 | porte note (*well-known*) | servizi standard: web, posta, DNS… |
| 1024–49151 | porte registrate | servizi di applicazioni specifiche, registrati presso l'IANA |
| 49152–65535 | porte dinamiche o private | porte temporanee dei client (Windows usa proprio queste; Linux, per impostazione, 32768–60999) |

La combinazione **indirizzo IP + protocollo + porta** si chiama *socket*. Una **connessione** è identificata da **cinque** valori: IP di origine, porta di origine, IP di destinazione, porta di destinazione e protocollo (TCP o UDP).

Ecco la risposta a **P-L22-02**: è la **B**. Il PC legge la **porta di destinazione** e consegna il segmento al programma che la usa. Il MAC (**A**) porta il frame alla scheda, non al programma. Consegnare a tutti (**C**) sarebbe uno spreco e un rischio. L'ordine di arrivo (**D**) non dice niente su chi aspetta che cosa.

<a id="es-l22-01"></a>
**Esempio svolto · ES-L22-01** · tre schede del browser, un server

Marta apre tre schede sullo stesso sito del fornitore, `203.0.113.80`. Per semplicità supponiamo che il browser apra una connessione per scheda. (Nella realtà più schede possono condividerne una sola, e una scheda può aprirne più di una.) Ecco le tre connessioni:

| Connessione | IP origine | Porta origine | IP destinazione | Porta destinazione | Protocollo |
| --- | --- | --- | --- | --- | --- |
| 1 | `192.168.10.23` | 51734 | `203.0.113.80` | 443 | TCP |
| 2 | `192.168.10.23` | 51735 | `203.0.113.80` | 443 | TCP |
| 3 | `192.168.10.23` | 51736 | `203.0.113.80` | 443 | TCP |

Quattro valori su cinque sono uguali; cambia solo la **porta di origine**. È quella che permette al PC, e al server, di tenere separate le tre conversazioni. Le risposte del server arrivano con le porte **scambiate**: origine 443, destinazione 51734 (o 51735, o 51736).

**Il ragionamento in breve:** il server si trova con la porta di destinazione nota; la conversazione si distingue con la porta di origine temporanea.

---

<a id="l22_3"></a>
## 22.3 Due filosofie: TCP e UDP

**TCP** (*Transmission Control Protocol*) è il corriere con la ricevuta di ritorno. Prima di spedire si mette d'accordo con il destinatario (apre una **connessione**), numera ogni pezzo, aspetta le conferme, **rispedisce** ciò che va perso, rimette i pezzi **in ordine**, e rallenta se il destinatario o la rete non ce la fanno. Il prezzo: un po' di attesa e un'intestazione più grande.

**UDP** (*User Datagram Protocol*) è la cartolina. Nessun accordo, nessuna numerazione, nessuna conferma: scrive porta di origine, porta di destinazione, lunghezza, un controllo degli errori, e spedisce. Se qualcosa si perde, UDP non lo sa. Se all'applicazione serve affidabilità, deve occuparsene da sola.

<a id="t-l22-02"></a>
**Tabella 22.2 · T-L22-02** · TCP e UDP a confronto

| Caratteristica | TCP | UDP |
| --- | --- | --- |
| Connessione | **sì**: apertura in tre passi, poi chiusura | **no**: si spedisce e basta |
| Affidabilità | conferme e **ritrasmissione** dei segmenti persi | nessuna |
| Ordine | rimette i dati **in ordine** | consegna come arrivano |
| Controllo del flusso | **finestra**: il ricevente dice quanto può accogliere | nessuno |
| Controllo della congestione | rallenta se la rete perde pacchetti | nessuno (se ne occupa l'applicazione, se vuole) |
| Intestazione | **20 byte** (minimo) | **8 byte** |
| Ritardo | maggiore: attese di conferme e ritrasmissioni | minimo |
| Usato per | web, posta, trasferimento di file, accesso remoto (SSH) | voce e video in tempo reale, DNS (domande brevi), DHCP, NTP, SNMP, syslog, TFTP |

Ecco la risposta a **P-L22-01**: è la **B**. Per la voce e il video conta il **tempo**: un pezzo di immagine che arriva in ritardo di mezzo secondo non serve più, la scena è già andata avanti. Meglio un attimo di immagine sgranata che un blocco in attesa della copia (**A**). Chiudere (**C**) o rimandare un secondo intero (**D**) peggiorerebbe tutto. Per questo le videochiamate usano **UDP**, e l'applicazione nasconde le piccole perdite (ripete l'ultimo fotogramma, interpola la voce).

E il catalogo? Viaggia su **TCP**: ogni byte conta, un file con un buco è inutile. Se un segmento va perso, TCP lo rispedisce: il catalogo arriva in un secondo in più, ma **intero**.

<a id="f-l22-01"></a>
**Figura 22.1**

![L'intestazione UDP ha quattro campi in 8 byte: porte di origine e destinazione, lunghezza e checksum. L'intestazione TCP ha almeno 20 byte: porte, numero di sequenza, numero di conferma, bandierine, finestra, checksum e puntatore urgente.](../figure/L22/F-L22-01.svg)

Le intestazioni di TCP (20 byte) e di UDP (8 byte) a confronto: TCP ha i campi per numerare, confermare e regolare il flusso.

<a id="q-l22-01"></a>
**Ferma e prova · Q-L22-01** · *scelta multipla (più risposte giuste)*

Quali caratteristiche appartengono a TCP e **non** a UDP? Seleziona tutte le risposte corrette.

- **A.** Numeri di porta di origine e destinazione.
- **B.** Ritrasmissione dei segmenti persi.
- **C.** Apertura della connessione prima di spedire i dati.
- **D.** Un campo di controllo degli errori (checksum).
- **E.** Controllo del flusso con una finestra.

<details>
<summary>Riscontro</summary>

**Risposte corrette: B, C, E.**

- **A.** Le porte ce le hanno **tutti e due**.
- **B.** Corretta.
- **C.** Corretta.
- **D.** Anche UDP ha un checksum: scopre gli errori, ma non ripara niente (il segmento sbagliato viene scartato).
- **E.** Corretta.

</details>

---

<a id="l22_4"></a>
## 22.4 TCP da vicino: apertura, sequenze, finestra, chiusura

**L'apertura in tre passi** (*three-way handshake*). Prima di spedire dati, il client e il server si accordano:

1. il client manda un segmento con la bandierina **SYN** (*synchronize*): «voglio parlare; il mio numero di partenza è x»;
2. il server risponde con **SYN + ACK**: «va bene (confermo x + 1); il mio numero di partenza è y»;
3. il client risponde con **ACK**: «confermo y + 1».

Da qui in poi la connessione è aperta e i dati viaggiano nei due sensi.

<a id="f-l22-02"></a>
**Figura 22.2**

![Il client invia un segmento SYN con il suo numero di sequenza iniziale; il server risponde con SYN e ACK, confermando e indicando il proprio numero iniziale; il client conferma con ACK. Ora la connessione è aperta.](../figure/L22/F-L22-02.svg)

L'apertura di una connessione TCP in tre passi: SYN, SYN-ACK, ACK.

**Numeri di sequenza e conferme.** TCP numera i **byte** che spedisce. Il ricevente conferma con un **ACK** che dice «ho ricevuto tutto fino a qui; il prossimo byte che aspetto è il numero n». Se un segmento si perde, le conferme si fermano a quel punto; il mittente se ne accorge (perché la conferma non arriva entro un tempo, o perché arrivano conferme ripetute) e **rispedisce** il pezzo mancante. Il ricevente, grazie ai numeri, rimette tutto **in ordine** anche se i segmenti arrivano mescolati.

**La finestra** (*window*). Aspettare la conferma di ogni singolo segmento prima di mandare il successivo sarebbe lentissimo. Così il ricevente annuncia una **finestra**: «puoi mandarmi fino a tanti byte senza aspettare le mie conferme». Se il ricevente è sommerso, riduce la finestra; se va tutto bene, la finestra cresce. È il **controllo del flusso**. In più, se la rete perde pacchetti, TCP stesso riduce la velocità: è il **controllo della congestione**, ed è proprio ciò che succede quando il catalogo si contende la linea con la videochiamata.

**La chiusura.** Ciascun lato, quando ha finito, manda un **FIN** e riceve un **ACK**: di solito quattro segmenti (FIN, ACK, FIN, ACK), a volte tre se due si uniscono. La bandierina **RST** (*reset*) serve invece in due casi: per **interrompere di colpo** una connessione già aperta, senza lo scambio dei FIN, e per **rifiutare** un'apertura, per esempio quando si contatta una porta su cui non ascolta nessuno.

<a id="cg-l22-01"></a>
**Caso guidato · CG-L22-01** · i numeri dell'apertura

Il client manda SYN con seq = **300**. Il server risponde con SYN + ACK e seq = **8000**. Completa.

1. Nel SYN + ACK, il numero di conferma (ack) è **____**.
2. Nell'ACK finale del client, il numero di conferma è **____**.
3. Il client manda poi 500 byte di dati, a partire dal numero **____**. Il server, ricevuti tutti, conferma con ack = **____**.

<details>
<summary>Riscontro</summary>

1. **301**: il SYN «consuma» un numero, e il server aspetta il successivo.
2. **8001**, per lo stesso motivo.
3. Dati dal numero **301**; ricevuti 500 byte (da 301 a 800), il server conferma **801**: «il prossimo che aspetto è l'801».

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, recita i tre passi dell'apertura e spiega in una frase a che cosa serve la finestra.

---

<a id="l22_5"></a>
## 22.5 Le porte da conoscere

Queste porte tornano in tutto il manuale e all'esame: nelle ACL (Parte VIII), nel NAT (L45), nei servizi di rete (Parte VI, da L43 a L48). Non impararle a memoria in una volta: le ritroverai, e le carte di ripasso faranno il resto.

<a id="t-l22-03"></a>
**Tabella 22.3 · T-L22-03** · porte dei servizi principali

| Servizio | Porta | Trasporto | Lezione in cui torna |
| --- | --- | --- | --- |
| FTP (dati / controllo) | 20 / 21 | TCP | — |
| SSH (accesso remoto sicuro) | 22 | TCP | L25 |
| Telnet (accesso remoto in chiaro) | 23 | TCP | L25 |
| SMTP (invio della posta) | 25 | TCP | — |
| DNS | 53 | **UDP** (e TCP per risposte grandi) | L44 |
| DHCP (server / client) | 67 / 68 | UDP | L43 |
| TFTP | 69 | UDP | L48 |
| HTTP | 80 | TCP | — |
| POP3 | 110 | TCP | — |
| NTP (ora) | 123 | UDP | L46 |
| IMAP | 143 | TCP | — |
| SNMP (interrogazioni / avvisi) | 161 / 162 | UDP | L47 |
| HTTPS | 443 | TCP (e UDP con HTTP/3) | — |
| Syslog | 514 | UDP | L46 |
| Desktop remoto di Windows (RDP) | 3389 | TCP (e UDP) | — |

> **Nel mondo reale · QUIC e HTTP/3.** Molti siti moderni usano **HTTP/3**, che viaggia su **QUIC**, un protocollo costruito **sopra UDP**, porta 443. Fa da sé ciò che faceva TCP (conferme, ritrasmissioni, ordine) e in più cifra quasi tutto, ma evita alcuni ritardi di TCP. È un buon esempio dell'idea di UDP: «se ti serve affidabilità, costruiscitela da solo, come ti serve».

<a id="q-l22-02"></a>
**Ferma e prova · Q-L22-02** · *abbinamento*

Abbina il servizio alla porta.

| Servizio | Porta |
| --- | --- |
| 1. SSH | a. 53 |
| 2. DNS | b. 443 |
| 3. HTTPS | c. 22 |
| 4. DHCP server | d. 67 |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–b, 4–d.**

</details>

---

<a id="l22_6"></a>
## 22.6 Torniamo alla videochiamata

<a id="es-l22-02"></a>
**Esempio svolto · ES-L22-02** · perché scatta

1. **La videochiamata** usa UDP: ogni pacchetto perso è un pezzo di immagine o di voce che manca. Nessuna ritrasmissione.
2. **Il catalogo** usa TCP: quando parte, TCP aumenta la velocità finché la linea è piena. Questa volta si riempie la linea **in entrata**, il **download**: gli apparati del provider, a monte della linea dell'officina, mettono in **coda** i pacchetti e, quando la coda è piena, ne **scartano** alcuni (L06). Per questo è Marta a vedere male il fornitore: è il video in arrivo a soffrire.
3. Anche i pacchetti della videochiamata ne fanno le spese: alcuni aspettano in coda e arrivano tardi, altri vengono scartati e non arrivano: l'immagine **scatta**. TCP, invece, se ne accorge, rispedisce e rallenta un po': il catalogo arriva **intero**, un po' più tardi.
4. **Che cosa si può fare?** Due strade: spostare lo scaricamento del catalogo fuori dall'orario della chiamata (il gestionale lo permette: il tecnico lo programma per le 7:00); oppure, quando ci sarà un router con questa funzione, dare **priorità** alla voce e al video. Per il download, però, la coda piena sta dal provider: un router dell'officina può solo limitare il traffico in arrivo un po' sotto la velocità della linea, o chiedere aiuto al provider. È la **qualità del servizio** (QoS), che vedrai in L71, oltre il programma d'esame.

**Il ragionamento in breve:** TCP ripara le perdite al prezzo del ritardo; UDP non ripara niente ma non aspetta. Quando la linea è piena, chi soffre di più è il traffico in tempo reale.

---

<a id="l22_7"></a>
## 22.7 Porte e connessioni dal vivo

<a id="a-l22-01"></a>
**Attività · A-L22-01** · le connessioni aperte sul tuo computer

Sono comandi che **osservano** soltanto.

| Sistema | Comando |
| --- | --- |
| Windows | `netstat -an` (aggiungi `-b` in un terminale da amministratore per vedere i programmi) |
| macOS | `netstat -an` (solo TCP: `-p tcp`; solo UDP: `-p udp`) |
| Linux | `ss -tun` (aggiungi `-l` per le porte in ascolto) |

1. Apri un sito nel browser, poi lancia il comando.
2. Trova alcune righe con porta remota **443**. Che porte locali usano? In che intervallo stanno?
3. Trova righe con lo stato `LISTENING` (Windows) o `LISTEN` (Linux, macOS): sono servizi del tuo computer **in ascolto**. Su che porte?
4. Ci sono righe **UDP**? Hanno uno stato?

<details>
<summary>Che cosa aspettarsi</summary>

2. Porte locali alte, tipicamente fra **49152 e 65535** su Windows e macOS, fra 32768 e 60999 su Linux: sono le porte temporanee.
3. Alcuni servizi del sistema (per esempio, su Windows, la 445 per la condivisione dei file e la 135 per un servizio interno di Windows). Non preoccuparti: non significa che siano raggiungibili da Internet.
4. Su Windows le righe UDP **non hanno stato** (né `ESTABLISHED` né altro). Linux scrive per UDP `ESTAB` se il programma ha fissato con chi parlare, `UNCONN` se non l'ha fatto. Nemmeno `ESTAB` indica una vera connessione: non c'è nessuna apertura in tre passi. È la differenza di 22.3 vista dal vivo.

Lo stato `ESTABLISHED` indica una connessione TCP aperta; `TIME_WAIT` una connessione chiusa da poco, che il sistema tiene ancora un momento per sicurezza.

</details>

<a id="a-l22-02"></a>
**Attività · A-L22-02** · l'apertura in Packet Tracer

1. Nel file `L02_primo_lab.pkt`, sostituisci PC2 con un **Server** (*End Devices → Server-PT*), collegato allo switch, con indirizzo `192.168.1.12/24`. Nella scheda *Services* verifica che **HTTP** sia attivo.
2. Passa in **Simulation**; in *Edit Filters* lascia visibili **TCP** e **HTTP** (e ARP).
3. Su PC0, *Desktop → Web Browser*, scrivi `http://192.168.1.12` e premi *Go*.
4. Avanza un passo alla volta. Riconosci i tre segmenti dell'apertura? Cliccando su ciascuno, nella scheda dei dettagli del livello 4, trovi le bandierine SYN e ACK e le porte.

<details>
<summary>Che cosa aspettarsi</summary>

Prima l'eventuale ARP, poi tre buste TCP: PC0 → server (SYN), server → PC0 (SYN + ACK), PC0 → server (ACK). Poi la busta HTTP con la richiesta della pagina, e le risposte. Nei dettagli: porta di destinazione **80** verso il server, porta di origine scelta da PC0, più alta di 1023 (può essere molto più bassa di quelle viste sul tuo computer: Packet Tracer sceglie i numeri a modo suo). Alla fine, le buste con FIN che chiudono la connessione. Il simulatore semplifica alcuni numeri, ma l'ordine è quello vero.

</details>

<a id="ct-l22-01"></a>
**Caso tuo · CT-L22-01** · TCP o UDP?

Per ciascuna applicazione scegli il trasporto più adatto e motiva in una riga.

1. Il gestionale che salva una fattura sul server.
2. Le telecamere del parcheggio che mandano il video in diretta a un monitor.
3. Un sensore che ogni minuto manda la temperatura del magazzino a un server (un numero solo).
4. L'aggiornamento del sistema operativo dei PC.

<details>
<summary>Soluzione</summary>

1. **TCP**: una fattura con un pezzo mancante è inutile, e qualche millisecondo di attesa non conta.
2. **UDP** (spesso, con protocolli come RTP sopra): il video in diretta preferisce perdere un fotogramma piuttosto che bloccarsi. Alcuni sistemi di telecamere usano comunque TCP, e accettano un piccolo ritardo.
3. **UDP** va bene: un messaggio piccolo, e se uno si perde, un minuto dopo arriva il successivo. Aprire una connessione per ogni numero sarebbe uno spreco.
4. **TCP**: i file devono arrivare identici. Il tempo in più non conta.

Una buona risposta motiva sempre con la domanda chiave: **conta di più arrivare tutto, o arrivare subito?**

</details>

---

<a id="l22_8"></a>
## 22.8 Spiegalo con parole tue

<a id="e-l22-01"></a>
**Spiegalo con parole tue · E-L22-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, perché il catalogo arriva intero e la videochiamata scatta. Usa le parole conferma, ritardo e perdita.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che il catalogo viaggia con un protocollo che chiede **conferma** di ogni pezzo e rispedisce ciò che va perso;
- spiega che la videochiamata non aspetta, perché un pezzo in **ritardo** non serve più;
- collega la **perdita** alla linea piena quando il catalogo si scarica.

**Esempio:** «Il catalogo viaggia come una raccomandata: ogni pezzo deve avere la sua conferma, e se un pezzo si perde viene rispedito. Arriva un po' più tardi, ma intero. La videochiamata invece è come una diretta: se un pezzo si perde, rispedirlo non ha senso, la conversazione è già andata avanti. Quando il catalogo si scarica, la linea si riempie e qualche pacchetto si perde: il catalogo lo recupera, la videochiamata no, e scatta. Basta scaricare il catalogo prima di aprire.»

</details>

---

<a id="l22_r2"></a>
## Riepilogo

- La **porta** (0–65535) dice **a quale programma** consegnare. Servizi su porte **note** (0–1023), client su porte **temporanee** (49152–65535 secondo l'IANA). Una connessione = IP e porta di origine, IP e porta di destinazione, protocollo.
- **TCP:** con connessione, affidabile, ordinato, controllo del flusso (finestra) e della congestione; intestazione di **20 byte**. Web, posta, file, SSH.
- **UDP:** senza connessione, nessuna conferma né ordine; intestazione di **8 byte**; minimo ritardo. Voce e video, DNS, DHCP, NTP, SNMP, syslog, TFTP.
- **Apertura TCP:** SYN → SYN + ACK → ACK. **Chiusura:** FIN e ACK da ciascun lato; **RST** per una chiusura brusca o per rifiutare un'apertura.
- **Sequenze e conferme:** TCP numera i byte; l'ACK dice il prossimo byte atteso; i segmenti persi vengono rispediti.
- Porte da sapere: 20/21 FTP, 22 SSH, 23 Telnet, 25 SMTP, 53 DNS, 67/68 DHCP, 69 TFTP, 80 HTTP, 110 POP3, 123 NTP, 143 IMAP, 161/162 SNMP, 443 HTTPS, 514 syslog.

---

<a id="l22_v"></a>
## 22.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L07, L13 e L21. Annota la sicurezza, poi controlla nel paragrafo 22.10.

<a id="v-l22-01"></a>
### V-L22-01 · scelta singola

Quanti byte misura, come minimo, l'intestazione TCP? E quella UDP?

- **A.** 8 e 20
- **B.** 20 e 8
- **C.** 20 e 20
- **D.** 40 e 8

<a id="v-l22-02"></a>
### V-L22-02 · riordino

Metti in ordine i segmenti di una connessione TCP, dall'apertura ai primi dati.

- **A.** Il client manda ACK.
- **B.** Il server manda SYN + ACK.
- **C.** Il client manda la richiesta della pagina.
- **D.** Il client manda SYN.

<a id="v-l22-03"></a>
### V-L22-03 · scenario

Una risposta del server web arriva al PC di Marta con porta di origine 443 e porta di destinazione 51735. Quale programma la riceve, e da che cosa lo capisce il PC?

<a id="v-l22-04"></a>
### V-L22-04 · vero o falso, con motivazione

«UDP non è affidabile, quindi le applicazioni che lo usano perdono sempre dei dati.»

<a id="v-l22-05"></a>
### V-L22-05 · abbinamento

Abbina il servizio al suo trasporto più tipico.

| Servizio | Trasporto |
| --- | --- |
| 1. SSH | a. UDP |
| 2. TFTP | b. TCP |
| 3. Syslog | |
| 4. HTTP | |

<a id="v-l22-06"></a>
### V-L22-06 · calcolo

Un client ha mandato dati a partire dal byte 1001; il server conferma con ack = 2461. Quanti byte ha ricevuto il server in ordine, e quale byte aspetta adesso?

<a id="v-l22-07"></a>
### V-L22-07 · risposta aperta

A che cosa serve la finestra di TCP? Che cosa succede se il ricevente la riduce?

<a id="v-l22-08"></a>
### V-L22-08 · ripasso L21 · scelta singola

Traceroute su Linux, per impostazione, manda datagrammi UDP verso porte alte, sulle quali di solito nessuno ascolta. Che cosa risponde il destinatario quando finalmente li riceve?

- **A.** Un SYN + ACK.
- **B.** Un ICMP Destination Unreachable, «porta irraggiungibile».
- **C.** Un Time Exceeded.
- **D.** Niente: UDP non ha risposte.

<a id="v-l22-09"></a>
### V-L22-09 · ripasso L13 · scenario

Il PC di Marta (`192.168.10.23/24`) apre una connessione TCP verso `192.168.10.10`, porta 5432 (il database del gestionale). Il pacchetto va al gateway o direttamente al server? Perché?

<a id="v-l22-10"></a>
### V-L22-10 · ripasso L07 · scelta singola

Nell'incapsulamento, in che ordine si trovano le intestazioni di un frame che porta una pagina web, dall'esterno verso l'interno?

- **A.** TCP, IP, Ethernet, HTTP
- **B.** Ethernet, IP, TCP, HTTP
- **C.** IP, Ethernet, TCP, HTTP
- **D.** HTTP, TCP, IP, Ethernet

---

<a id="l22_s"></a>
## 22.10 Soluzioni ragionate

<a id="s-v-l22-01"></a>
### Soluzione V-L22-01

**Risposta corretta: B.**

- **A.** Sono invertiti.
- **B.** Corretta: TCP 20 byte (più eventuali opzioni), UDP 8.
- **C.** UDP è molto più piccolo.
- **D.** 40 byte sono un'intestazione IPv6, o IPv4 + TCP insieme.

<a id="s-v-l22-02"></a>
### Soluzione V-L22-02

**Ordine corretto: D, B, A, C.**

<a id="s-v-l22-03"></a>
### Soluzione V-L22-03

La riceve il **browser**, più precisamente la scheda che ha aperto la connessione con porta di origine 51735 (la connessione 2 di ES-L22-01). Il PC lo capisce dalla **porta di destinazione 51735**, che il sistema aveva assegnato a quella connessione.

<a id="s-v-l22-04"></a>
### Soluzione V-L22-04

**Falso.** UDP **non garantisce** la consegna, ma in una rete sana quasi tutti i pacchetti arrivano. E se l'affidabilità serve, l'applicazione può costruirla da sé: il DNS ripete la domanda se non arriva risposta, QUIC fa conferme e ritrasmissioni sopra UDP.

<a id="s-v-l22-05"></a>
### Soluzione V-L22-05

**1–b, 2–a, 3–a, 4–b.** SSH e HTTP su TCP; TFTP e syslog su UDP.

<a id="s-v-l22-06"></a>
### Soluzione V-L22-06

Ha ricevuto in ordine i byte da **1001 a 2460**: 2460 − 1001 + 1 = **1460** byte (un segmento pieno su Ethernet). Ora aspetta il byte **2461**.

<a id="s-v-l22-07"></a>
### Soluzione V-L22-07

La **finestra** dice al mittente quanti byte può spedire senza aspettare conferme: evita sia l'attesa di una conferma per ogni segmento, sia di sommergere un ricevente lento. Se il ricevente la **riduce** (fino a zero), il mittente rallenta (fino a fermarsi) finché la finestra non si riapre. È il **controllo del flusso**.

<a id="s-v-l22-08"></a>
### Soluzione V-L22-08

**Risposta corretta: B.**

- **A.** SYN + ACK è di TCP.
- **B.** Corretta: nessun programma ascolta su quella porta, e il destinatario lo segnala con ICMP «porta irraggiungibile». È così che traceroute capisce di essere arrivato.
- **C.** Time Exceeded lo mandano i router intermedi.
- **D.** UDP non ha risposte proprie, ma ICMP sì.

Rileggi [21.4 in L21](L21_icmp_ping_traceroute.md#l21_4).

<a id="s-v-l22-09"></a>
### Soluzione V-L22-09

**Direttamente al server.** `192.168.10.10` è nella stessa rete `192.168.10.0/24`: destinazione **locale**. La porta (5432) non c'entra con la decisione: il PC decide dall'**IP**, la porta serve solo al server per consegnare al database. Rileggi [13.5 in L13](L13_ipv4.md#l13_5).

<a id="s-v-l22-10"></a>
### Soluzione V-L22-10

**Risposta corretta: B.**

- **A.** Ethernet è il guscio più esterno.
- **B.** Corretta: Ethernet avvolge IP, che avvolge TCP, che avvolge HTTP.
- **C.** IP sta dentro Ethernet, non fuori.
- **D.** È l'ordine dall'interno verso l'esterno.

Rileggi [7.6 in L07](L07_protocolli_e_livelli.md#l07_6).

---

<a id="l22_k"></a>
## 22.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L22-01 | A che cosa serve la porta? | A consegnare il segmento al programma giusto |
| K-L22-02 | Intervalli delle porte? | 0–1023 note, 1024–49151 registrate, 49152–65535 dinamiche |
| K-L22-03 | Che cosa identifica una connessione? | IP e porta di origine, IP e porta di destinazione, protocollo |
| K-L22-04 | Apertura TCP? | SYN, SYN + ACK, ACK |
| K-L22-05 | Intestazioni TCP e UDP? | 20 byte (minimo) e 8 byte |
| K-L22-06 | Che cosa dice un ACK TCP? | Il numero del prossimo byte atteso |
| K-L22-07 | A che cosa serve la finestra? | Controllo del flusso: quanti byte senza aspettare conferma |
| K-L22-08 | Quando scegliere UDP? | Quando conta arrivare subito più che arrivare tutto (voce, video) o per messaggi brevi |
| K-L22-09 | Porte di SSH, DNS, DHCP, HTTP, HTTPS? | 22, 53, 67/68, 80, 443 |
| K-L22-10 | Porte di FTP, Telnet, SMTP, TFTP, NTP, SNMP, syslog? | 20/21, 23, 25, 69, 123, 161/162, 514 |

---

<a id="l22_f"></a>
## Fonti della lezione

- W. Eddy (a cura di), *Transmission Control Protocol (TCP)*, RFC 9293, 2022.
- J. Postel, *User Datagram Protocol*, RFC 768, 1980.
- M. Cotton e altri, *IANA Procedures for the Management of the Service Name and Transport Protocol Port Number Registry*, RFC 6335, 2011 (intervalli delle porte); registro IANA delle porte.
- J. Iyengar, M. Thomson (a cura di), *QUIC*, RFC 9000, 2021; RFC 9114 (HTTP/3).
- Documentazione di Microsoft (intervallo delle porte dinamiche) e del kernel Linux (`ip_local_port_range`).
- Cisco, programma ufficiale dell'esame 200-301 v2.0: argomento di base, presupposto da più obiettivi.

I numeri di sequenza degli esempi sono piccoli per leggibilità: nella realtà il numero iniziale è casuale e di solito molto grande.

---

[← Lezione 21 · ICMP, ping, traceroute e Neighbor Discovery](L21_icmp_ping_traceroute.md) · [Indice](../README.md#indice) · [Lezione 23 · Il client: configurare e controllare →](L23_client.md)
