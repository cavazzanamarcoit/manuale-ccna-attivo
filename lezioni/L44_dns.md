<a id="l44"></a>
# Lezione 44 · DNS

*Parte VI · Servizi che fanno funzionare tutto*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti, laboratorio compreso. La pausa naturale è dopo il paragrafo 44.5. |
| **Ti serve** | Quaderno, il terminale del tuo computer (con accesso a Internet) e Packet Tracer. |
| **Prima di questa lezione** | [L22 TCP e UDP](L22_tcp_udp.md) (porte) e [L23 Il client](L23_client.md) (dove si legge il server DNS). Utile anche [L43 DHCPv4](L43_dhcpv4.md) (l'opzione DNS dei pool). |
| **Esame CCNA v2.0** | 4.4: diagnosticare i problemi dei record DNS (A, AAAA, CNAME, MX, NS e PTR) per l'accesso per nome a host, applicazioni web e server di posta. Risoluzione, cache e comandi di IOS non sono nominati nell'obiettivo, ma senza di loro la diagnosi non si fa. |

**Alla fine di questa lezione saprai:**

1. spiegare come è organizzato lo spazio dei **nomi a dominio** e chi è **autorevole** per un nome;
2. descrivere una **risoluzione** completa: domanda **ricorsiva** del client, domande **iterative** del resolver;
3. spiegare la **cache** e il **TTL**, e prevedere quando una modifica diventa visibile;
4. riconoscere i record **A, AAAA, CNAME, MX, NS, PTR** (e SOA, TXT) e interrogarli con `nslookup`, `Resolve-DnsName` e `dig`;
5. configurare il DNS su un router Cisco: `ip domain-lookup`, `ip name-server`, `ip host` e `ip dns server`.

---

<a id="l44_1"></a>
## 44.1 Il problema di oggi: il sito e la posta

Marta ha fatto le cose in grande. Ha registrato il dominio **`officinarossi.example`** presso il provider, che le gestisce anche la posta; un'agenzia le ha preparato il sito, `www.officinarossi.example`, ospitato da un fornitore esterno. Mercoledì mattina ti lascia sulla scrivania un foglio con tre righe:

> 1. «Il sito nuovo: da casa lo vedo, in officina vedo ancora la pagina provvisoria "sito in costruzione". Perché?»
> 2. «I clienti dicono che le email a `info@officinarossi.example` tornano indietro. Il provider dice che la casella esiste.»
> 3. «Si può scrivere `gestionale.officinarossi.example` invece di `192.168.10.170`? Nessuno si ricorda i numeri.»

Tre problemi diversi, un solo protocollo: il **DNS** (*Domain Name System*), il servizio che traduce i nomi in indirizzi. L'hai incontrato molte volte come «quello che, se non va, i nomi non funzionano» (L21, L23). Oggi guardi dentro.

<a id="l44_p"></a>
### Prova a indovinare

<a id="p-l44-01"></a>
**Prova a indovinare · P-L44-01** · *previsione*

Il PC di Marta chiede al suo server DNS l'indirizzo di `www.officinarossi.example`, un nome che il server non ha mai sentito. Per trovare la risposta bisogna interrogare diversi server sparsi per Internet. Chi fa questo «giro»?

- **A.** Il PC di Marta, che interroga un server dopo l'altro.
- **B.** Un server centrale di Internet, che conosce tutti i nomi del mondo.
- **C.** Il server DNS a cui il PC si è rivolto, o uno a cui quello inoltra.
- **D.** Il server del sito, che risponde a chi lo cerca.

<a id="p-l44-02"></a>
**Prova a indovinare · P-L44-02** · *previsione*

Il sito di Marta funziona, la casella `info@` esiste, ma le email inviate dai clienti tornano indietro. Che cosa manca, molto probabilmente, nel DNS di `officinarossi.example`?

- **A.** Il record che dice quale server riceve la posta del dominio.
- **B.** Il record IPv6 del sito.
- **C.** Il record inverso, dall'indirizzo al nome.
- **D.** Niente: il DNS non c'entra con la posta.

Le risposte arriveranno nei paragrafi 44.3 e 44.5.

<a id="l44_r"></a>
### Cosa ti serve già sapere

<a id="r-l44-01"></a>
**Controllo lampo · R-L44-01**

Su quale porta lavora il DNS, e con quale protocollo di trasporto, di solito?

<details>
<summary>Riscontro</summary>

Porta **53**, di solito su **UDP** (domande e risposte brevi); su TCP per le risposte grandi. Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

</details>

<a id="r-l44-02"></a>
**Controllo lampo · R-L44-02**

`ping 1.1.1.1` risponde, `ping www.fornitore.example` dà «Impossibile trovare l'host». Dov'è il problema?

<details>
<summary>Riscontro</summary>

Nel **DNS**: la rete funziona (l'indirizzo risponde), è la traduzione del nome che fallisce. Rileggi [21.3 in L21](L21_icmp_ping_traceroute.md#l21_3) e la scaletta di [23.6 in L23](L23_client.md#l23_6).

</details>

<a id="r-l44-03"></a>
**Controllo lampo · R-L44-03**

Su un PC Windows, con quale comando leggi quale server DNS sta usando? E su Linux?

<details>
<summary>Riscontro</summary>

`ipconfig /all` (riga «Server DNS») su Windows; `resolvectl status` su Linux. Rileggi [23.3](L23_client.md#l23_3) e [23.4 in L23](L23_client.md#l23_4).

</details>

---

<a id="l44_2"></a>
## 44.2 Un albero di nomi

Un nome come `www.officinarossi.example` si legge **da destra a sinistra**, dal generale al particolare, come un indirizzo postale scritto al contrario:

- in cima a tutto c'è la **radice** (*root*), che si scrive con un punto finale, di solito sottinteso: `www.officinarossi.example.`;
- sotto la radice ci sono i **domini di primo livello** (*TLD, Top-Level Domain*): `.it`, `.com`, `.org`… e, nei libri, `.example`;
- sotto il TLD, il **dominio** registrato da qualcuno: `officinarossi.example`;
- sotto il dominio, i nomi che il proprietario crea come vuole: `www`, `prenota`, `posta`…

Il nome completo, dalla foglia fino alla radice, si chiama **FQDN** (*Fully Qualified Domain Name*, nome di dominio completo).

Nessun server conosce tutti i nomi. L'albero è diviso in **zone**, e ogni zona ha i suoi server **autorevoli** (*authoritative*): quelli che hanno l'elenco ufficiale dei suoi nomi. I server della radice sanno solo chi gestisce ogni TLD; i server del TLD `.example` sanno solo chi gestisce ciascun dominio sotto di loro, per esempio `officinarossi.example`; i server autorevoli di `officinarossi.example`, quelli del provider di Marta (`ns1.provider.example` e `ns2.provider.example`), conoscono `www`, `prenota` e gli altri nomi della zona. È una catena di **deleghe**.

> **Nel mondo reale · `.example`.** Il dominio `.example` è riservato agli esempi e **non esiste** su Internet, come gli indirizzi `203.0.113.0/24`. Nella storia fai finta che esista; nel tuo laboratorio di casa usa nomi veri solo per leggere, mai per configurare.

<a id="f-l44-01"></a>
**Figura 44.1**

![Albero dei nomi a dominio: la radice in cima, sotto i domini di primo livello come it, com ed example, sotto example i domini officinarossi e provider, sotto officinarossi i nomi www e prenota, sotto provider i nomi ns1, ns2 e mail. Quattro riquadri segnano le zone: radice, example, officinarossi.example e provider.example. Ogni zona è gestita dai suoi server autorevoli.](../figure/L44/F-L44-01.svg)

Lo spazio dei nomi è un albero: la radice delega i TLD, i TLD delegano i domini, e ogni zona ha i suoi server autorevoli.

<a id="q-l44-01"></a>
**Ferma e prova · Q-L44-01** · *scelta singola*

Nel nome `mail.provider.example`, qual è il dominio di primo livello?

- **A.** `mail`
- **B.** `provider`
- **C.** `example`
- **D.** La radice.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** `mail` è il nome più a sinistra, la «foglia»: il livello più particolare.
- **B.** `provider` è il secondo livello, il dominio registrato.
- **C.** Corretta: il TLD è l'ultima etichetta scritta a destra (prima del punto della radice, sottinteso).
- **D.** La radice sta sopra il TLD. La sua etichetta è vuota: nel nome scritto per intero la riconosci solo dal punto finale.

</details>

---

<a id="l44_3"></a>
## 44.3 La risoluzione: ricorsiva e iterativa

Nella risoluzione di un nome lavorano due tipi di attori.

- Il **resolver del client** (*stub resolver*): la piccola parte del sistema operativo che fa le domande per i programmi. Non sa fare il giro dell'albero; sa solo chiedere a un server e aspettare.
- Il **server ricorsivo** (*recursive resolver*): il server DNS configurato sul client (quello che leggi in `ipconfig /all`). Prende in carico la domanda e trova la risposta, chiedendo in giro se serve.

E due modi di chiedere:

- una domanda **ricorsiva**: «dammi **la risposta**, quale che sia il lavoro necessario». È quella che il client fa al suo server;
- una domanda **iterativa**: «dimmi ciò che sai». Il server interrogato risponde con la risposta, se è autorevole, oppure con un **rimando** (*referral*): «io non lo so, ma chiedi a questi». È così che il server ricorsivo interroga la radice, il TLD e i server autorevoli.

<a id="es-l44-01"></a>
**Esempio svolto · ES-L44-01** · il giro di `www.officinarossi.example`

Il PC di Marta chiede il nome a `R1-OFFICINA` (dopo questa lezione sarà lui il server DNS dell'officina). R1 non fa il giro da sé: è un semplice **inoltratore** (*forwarder*), e passa la domanda al server DNS del provider, `203.0.113.53`, che è un server ricorsivo. Nessuno ha il nome in memoria.

1. **PC → R1** (ricorsiva): «indirizzo di `www.officinarossi.example`?».
2. **R1 → `203.0.113.53`** (ricorsiva): la stessa domanda, inoltrata.
3. **`203.0.113.53` → un server della radice** (iterativa). Risposta: «non lo so; per `.example` chiedi a questi server del TLD».
4. **`203.0.113.53` → un server del TLD `.example`** (iterativa). Risposta: «non lo so; `officinarossi.example` è delegato a `ns1.provider.example` e `ns2.provider.example`».
5. **`203.0.113.53` → `ns1.provider.example`** (iterativa). Risposta **autorevole**: «`www.officinarossi.example` è `203.0.113.200`, valido per 3600 secondi».
6. Il server del provider risponde a R1, R1 risponde al PC. Tutti e due si **ricordano** la risposta (44.4).

**Il ragionamento in breve:** il client fa una sola domanda ricorsiva e aspetta; il giro iterativo dalla radice al server autorevole lo fa il server ricorsivo.

Ecco la risposta a **P-L44-01**: è la **C**. Il giro lo fa il **server ricorsivo**: qui quello del provider, a cui R1 inoltra la domanda. Il PC (**A**) fa una domanda sola. Nessun server conosce tutti i nomi (**B**): la radice conosce solo i TLD. E il server del sito (**D**) non partecipa: il DNS sa dov'è il sito, il sito non sa niente del DNS.

<a id="f-l44-02"></a>
**Figura 44.2**

![Il PC fa una domanda ricorsiva a R1, che la inoltra al server del provider. Il server del provider interroga in modo iterativo la radice, che rimanda ai server di .example, che rimandano ai server autorevoli del dominio. Il server autorevole risponde con l'indirizzo e il TTL. La risposta torna al PC e viene conservata nelle cache.](../figure/L44/F-L44-02.svg)

La risoluzione: una domanda ricorsiva dal PC al server, poi domande iterative dalla radice al server autorevole, e la risposta che torna indietro e resta nelle cache.

**UDP o TCP?** Domande e risposte normali sono piccole e viaggiano su **UDP, porta 53**: niente connessione da aprire, una domanda e una risposta. Se una domanda non riceve risposta, il resolver la ripete o prova un altro server. Il DNS usa invece **TCP, porta 53**, quando la risposta è troppo grande per un singolo messaggio UDP (il server la manda troncata con una bandierina, e il client richiede su TCP) e per i **trasferimenti di zona**, con cui un server autorevole secondario copia l'intera zona dal primario. Esistono anche versioni cifrate del DNS (su TLS, porta 853, o dentro HTTPS, porta 443): nascondono le domande a chi ascolta lungo la strada.

<a id="q-l44-02"></a>
**Ferma e prova · Q-L44-02** · *scelta singola*

Un server della radice riceve dal server del provider la domanda «indirizzo di `www.officinarossi.example`?». Che cosa risponde?

- **A.** L'indirizzo `203.0.113.200`.
- **B.** Un rimando: l'elenco dei server autorevoli del TLD `.example`.
- **C.** Un errore: il nome non esiste.
- **D.** Un rimando ai server di `officinarossi.example`.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** La radice non conosce gli indirizzi dei singoli nomi: delega.
- **B.** Corretta: la radice sa solo chi gestisce ciascun TLD.
- **C.** Il nome esiste: la radice semplicemente non è il posto dove saperlo.
- **D.** Questo lo sa il server del TLD, non la radice: ogni livello conosce solo il livello sotto di sé.

</details>

---

<a id="l44_4"></a>
## 44.4 La cache e il TTL

Rifare il giro della radice a ogni domanda sarebbe lento, e la radice sarebbe sommersa. Per questo ogni risposta viene **conservata** per un po' da chi l'ha ricevuta: è la **cache** DNS. È la stessa idea della tabella ARP di L20: prima di chiedere, si guarda in memoria; le righe vecchie scadono. Con una differenza importante: nella tabella ARP decide il dispositivo quanto tenere una riga; nel DNS lo decide **il proprietario del nome**.

Ogni record ha infatti un **TTL** (*Time To Live*, tempo di vita) in **secondi**, scritto dal proprietario nella zona. Chi riceve la risposta la può tenere in cache al massimo per quel tempo, poi deve chiedere di nuovo. (Stesso nome del TTL dei pacchetti IP di L21, ma tutt'altra cosa: là contava i router, qui i secondi.)

Hanno una cache:

- il **server ricorsivo** del provider, il più importante: serve migliaia di clienti;
- **R1**, quando fa da server DNS per l'officina;
- il **sistema operativo** del PC: su Windows la vedi con `ipconfig /displaydns` e la svuoti con `ipconfig /flushdns`; su Linux con systemd la svuoti con `resolvectl flush-caches`;
- spesso anche il **browser**.

Anche le risposte **negative** («questo nome non esiste») restano in cache per un tempo stabilito dalla zona: se cerchi un nome prima che sia stato creato, il «non esiste» può restare per un po' anche dopo.

Ora puoi rispondere alla **prima riga del foglio di Marta**. L'agenzia aveva messo online la pagina provvisoria su un server temporaneo, `203.0.113.150`, con un record `www` a TTL **86400** secondi (24 ore). Ieri alle 17:00 ha spostato il sito sul server definitivo, `203.0.113.200`, e ha cambiato il record. Ma ieri mattina i PC dell'officina avevano già cercato il sito: il server DNS che usano ha in cache `www → 203.0.113.150`, e stamattina la riga non è ancora scaduta. Marta, a casa, usa un altro server DNS, che non aveva il nome in cache: ha chiesto ai server autorevoli e ha avuto subito l'indirizzo nuovo.

Che cosa si può fare? Aspettare: entro le 24 ore dalla domanda di ieri mattina la riga scade, e tutto si sistema da solo. Svuotare la cache del PC serve a poco, se la risposta vecchia sta nella cache di un server che non è tuo. La lezione vera è per la prossima volta: **prima** di cambiare un indirizzo, si abbassa il TTL (per esempio a 300 secondi) con un giorno di anticipo; si fa il cambio; poi si rialza.

<a id="q-l44-03"></a>
**Ferma e prova · Q-L44-03** · *scelta multipla (più risposte giuste)*

Quali affermazioni sulla cache DNS sono vere? Seleziona tutte le risposte corrette.

- **A.** Il TTL di un record lo decide il proprietario della zona.
- **B.** Il TTL di un record DNS si misura in numero di router attraversati.
- **C.** Anche il sistema operativo del client tiene una cache DNS.
- **D.** Svuotare la cache del proprio PC cancella anche quella del server del provider.
- **E.** Una risposta «il nome non esiste» può restare in cache.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta: è scritto nella zona, accanto al record.
- **B.** Quello è il TTL dei pacchetti IP (L21). Il TTL del DNS è in **secondi**.
- **C.** Corretta.
- **D.** Ogni cache è indipendente: `ipconfig /flushdns` svuota solo quella del tuo PC.
- **E.** Corretta: è la cache negativa.

</details>

---

<a id="l44_5"></a>
## 44.5 I tipi di record

Una zona è un elenco di **record** (*resource record*). Ogni record ha un nome, un TTL, un **tipo** e un valore.

<a id="t-l44-01"></a>
**Tabella 44.1 · T-L44-01** · i tipi di record da conoscere

| Tipo | Che cosa dice | Esempio |
| --- | --- | --- |
| **A** | nome → indirizzo **IPv4** | `www.officinarossi.example` → `203.0.113.200` |
| **AAAA** | nome → indirizzo **IPv6** | `www.officinarossi.example` → `2001:db8:c0de::200` |
| **CNAME** | nome → **un altro nome** (il primo è un alias, il secondo è il *canonical name*) | `prenota.officinarossi.example` → `rossi.agenda.example` |
| **MX** | dominio → **server di posta** che riceve, con una **preferenza** | `officinarossi.example` → `10 mail.provider.example` |
| **NS** | zona → i suoi **server autorevoli** | `officinarossi.example` → `ns1.provider.example`, `ns2.provider.example` |
| **PTR** | indirizzo → nome (risoluzione **inversa**) | `200.113.0.203.in-addr.arpa` → `www.officinarossi.example` |
| **SOA** | i dati della zona: server primario, responsabile, numero di serie, tempi | uno per zona |
| **TXT** | testo libero, usato per verifiche e regole della posta | `"v=spf1 include:_spf.provider.example -all"` |

Qualche dettaglio che conta:

- **CNAME.** Un nome con un CNAME non può avere altri record: è solo un rimando. Il resolver segue la catena (`prenota` → `rossi.agenda.example` → il suo record A). Marta lo usa per la pagina di prenotazione dei tagliandi, che sta su una piattaforma esterna: se la piattaforma cambia indirizzo, Marta non deve cambiare niente.
- **MX.** Il numero è una **preferenza**: si prova prima il server con il valore **più basso**; gli altri sono riserve. Un MX punta a un **nome** (che avrà il suo record A o AAAA), mai direttamente a un indirizzo.
- **PTR.** Per la risoluzione inversa gli ottetti dell'indirizzo si scrivono **in ordine inverso**, seguiti da `in-addr.arpa` (per IPv6, `ip6.arpa`, una cifra esadecimale alla volta). `192.168.10.170` diventa `170.10.168.192.in-addr.arpa`. I record PTR di un indirizzo pubblico li gestisce di solito chi possiede l'indirizzo, cioè il provider o il fornitore del server.
- **TXT.** Il più noto è **SPF**, che dice quali server possono **spedire** posta a nome del dominio; i server dei destinatari lo controllano per riconoscere i falsi.

La zona di Marta, dopo le correzioni di oggi, si legge così (il formato è quello standard dei file di zona; TTL in secondi):

```
officinarossi.example.          3600  IN  SOA   ns1.provider.example. hostmaster.provider.example. (
                                               2027051901 7200 900 1209600 3600 )
officinarossi.example.          3600  IN  NS    ns1.provider.example.
officinarossi.example.          3600  IN  NS    ns2.provider.example.
officinarossi.example.          3600  IN  A     203.0.113.200
officinarossi.example.          3600  IN  MX    10 mail.provider.example.
officinarossi.example.          3600  IN  TXT   "v=spf1 include:_spf.provider.example -all"
www.officinarossi.example.      3600  IN  A     203.0.113.200
www.officinarossi.example.      3600  IN  AAAA  2001:db8:c0de::200
prenota.officinarossi.example.  3600  IN  CNAME rossi.agenda.example.
```

Ora la **seconda riga del foglio**. Prima di oggi, nella zona mancava la riga **MX**. Un server di posta che deve consegnare un messaggio a `info@officinarossi.example` chiede al DNS: «MX di `officinarossi.example`?». Senza MX, le regole della posta dicono di provare l'indirizzo del dominio stesso (il suo record A): `203.0.113.200`, il server del **sito**, che non riceve posta. Il messaggio non trova nessuno che lo accetti e, dopo qualche tentativo, torna indietro. Il provider aggiunge `MX 10 mail.provider.example` e la posta comincia ad arrivare.

Ecco la risposta a **P-L44-02**: è la **A**, il record **MX**. Il record IPv6 (**B**) riguarda il sito, che funziona. Il record inverso (**C**) conta per chi **spedisce** posta (molti server rifiutano mittenti senza PTR coerente), non per chi la riceve. E il DNS c'entra eccome (**D**): è il DNS a dire dove consegnare la posta di un dominio.

<a id="q-l44-04"></a>
**Ferma e prova · Q-L44-04** · *scelta singola*

Un dominio ha due record MX: `20 mx2.posta.example` e `10 mx1.posta.example`. Un server che deve consegnare un messaggio, a quale prova prima?

- **A.** `mx2.posta.example`, perché ha il numero più alto.
- **B.** A quello elencato per primo nella zona.
- **C.** A uno dei due a caso: i numeri servono solo a dividere il carico.
- **D.** `mx1.posta.example`, perché ha la preferenza più bassa.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Nel MX vince il valore **più basso**, al contrario della priorità di HSRP (L42).
- **B.** L'ordine nella zona non conta.
- **C.** Il caso vale solo fra record con la **stessa** preferenza.
- **D.** Corretta: `mx2` è la riserva.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, recita i sei tipi di record principali con un esempio ciascuno, e spiega in una frase perché la posta di Marta tornava indietro.

---

<a id="l44_6"></a>
## 44.6 Interrogare il DNS: nslookup, Resolve-DnsName, dig

Per vedere che cosa risponde il DNS, senza passare dal browser, ci sono tre strumenti.

**`nslookup`** esiste su Windows, macOS e Linux. Dal PC di Marta, dopo le modifiche di oggi:

```
C:\> nslookup www.officinarossi.example
Server:  UnKnown
Address:  192.168.10.189

Risposta da un server non autorevole:
Nome:    www.officinarossi.example
Addresses:  2001:db8:c0de::200
          203.0.113.200
```

- **Server / Address:** il server DNS interrogato, cioè quello configurato sul PC (R1). «UnKnown» non è un errore: `nslookup` cerca anche il **nome** del server con una domanda inversa, e per `192.168.10.189` non esiste un PTR;
- **Risposta da un server non autorevole:** R1 non è autorevole per `officinarossi.example`: la risposta viene da una cache o da un inoltro;
- seguono il nome e gli indirizzi, IPv6 e IPv4.

`nslookup` accetta anche il tipo di record e il server da interrogare: `nslookup -type=MX officinarossi.example` chiede gli MX; `nslookup www.officinarossi.example 203.0.113.53` interroga direttamente il server del provider, scavalcando quello configurato. È il modo più rapido per capire se il problema è il **tuo** server DNS o il nome.

**`Resolve-DnsName`**, in PowerShell, dà un output più ordinato e mostra il TTL:

```
PS C:\> Resolve-DnsName prenota.officinarossi.example

Name                           Type   TTL   Section    NameHost
----                           ----   ---   -------    --------
prenota.officinarossi.example  CNAME  3600  Answer     rossi.agenda.example

Name       : rossi.agenda.example
QueryType  : A
TTL        : 3600
Section    : Answer
IP4Address : 203.0.113.77
```

Qui vedi la catena del CNAME: il nome è un alias di `rossi.agenda.example`, che ha l'indirizzo `203.0.113.77`. Con `-Type MX` chiedi gli MX:

```
PS C:\> Resolve-DnsName officinarossi.example -Type MX

Name                      Type   TTL   Section    NameExchange              Preference
----                      ----   ---   -------    ------------              ----------
officinarossi.example     MX     3600  Answer     mail.provider.example     10
```

**`dig`**, su Linux e macOS (su Linux a volte va installato), è lo strumento dei sistemisti. Ecco che cosa rispondeva la stazione di diagnosi **stamattina alle 8:30**, prima delle modifiche, quando il sito sembrava ancora vecchio:

```
$ dig www.officinarossi.example

; <<>> DiG 9.18.28 <<>> www.officinarossi.example
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41872
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;www.officinarossi.example.     IN      A

;; ANSWER SECTION:
www.officinarossi.example. 5400 IN      A       203.0.113.150

;; Query time: 2 msec
;; SERVER: 192.168.10.246#53(192.168.10.246) (UDP)
;; MSG SIZE  rcvd: 70
```

- **status: NOERROR:** il nome esiste (se non esistesse, `NXDOMAIN`);
- **flags:** `qr` è una risposta, `rd` il client ha chiesto la ricorsione, `ra` il server la offre. Manca **`aa`** (*authoritative answer*): la risposta non viene da un server autorevole;
- **ANSWER SECTION:** il record, con il **TTL rimasto**: 5400 secondi. Il record era entrato in cache con 86400: sono passati 86400 − 5400 = 81000 secondi, cioè 22 ore e mezza. La domanda era quindi delle 10:00 di ieri, prima del cambio delle 17:00. Ecco la prova della cache: indirizzo vecchio, TTL che scende. E sai anche quando tutto si sistema da solo: fra un'ora e mezza, alle 10:00;
- **Query time: 2 msec:** risposta dalla cache, rapidissima;
- **SERVER:** chi ha risposto, la scatoletta, su **UDP** porta 53.

<a id="cg-l44-01"></a>
**Caso guidato · CG-L44-01** · leggere `dig` a casa di Marta

Stamattina, prima di venire in officina, sei passato da casa di Marta e hai lanciato lo stesso comando dal tuo portatile, collegato alla sua rete. Ecco le righe importanti:

```
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
www.officinarossi.example. 3600 IN      A       203.0.113.200
;; Query time: 148 msec
;; SERVER: 192.168.1.1#53(192.168.1.1) (UDP)
```

Completa.

1. Da casa di Marta si vede l'indirizzo **____**, cioè il sito **____** (nuovo o vecchio).
2. Il TTL è **____**: il record è appena arrivato dal server autorevole, perché è pieno, e la zona ora usa un TTL di **____** (un'ora).
3. Il tempo di risposta, **____** ms, è molto più lungo di quello dell'officina: il server di casa **____** (aveva / non aveva) il nome in cache e ha fatto il giro.
4. La risposta **____** (è / non è) autorevole, perché fra le bandierine manca **____**.

<details>
<summary>Riscontro</summary>

1. **`203.0.113.200`**, il sito **nuovo**.
2. TTL **3600**, che è il valore pieno: nessun secondo è ancora passato in cache. La zona ora usa **3600** secondi.
3. **148** ms; il server di casa **non aveva** il nome in cache.
4. **Non è** autorevole: manca **`aa`**. Il server di casa (il modem-router `192.168.1.1`) è un intermediario, non il proprietario della zona.

</details>

---

<a id="l44_7"></a>
## 44.7 Il DNS sugli apparati Cisco

Un router Cisco può usare il DNS in due modi: come **client**, per risolvere i nomi che scrivi tu nella CLI (per esempio `ping www.officinarossi.example`), e come **server**, per rispondere ai PC.

**Il router come client.**

```
R1-OFFICINA(config)# ip domain-lookup
R1-OFFICINA(config)# ip name-server 203.0.113.53
R1-OFFICINA(config)# ip domain-name officinarossi.example
```

- `ip domain-lookup`: attiva la risoluzione dei nomi. È **attivo per impostazione predefinita**. Nella documentazione recente lo trovi scritto `ip domain lookup`, senza trattino: è la forma nuova dello stesso comando, e IOS accetta ancora quella vecchia;
- `ip name-server`: il server DNS da interrogare (se ne possono indicare più d'uno);
- `ip domain-name`: il dominio da aggiungere ai nomi brevi. Ti è già servito in L25 per generare le chiavi di SSH.

Se `ip domain-lookup` è attivo ma **non** c'è nessun `ip name-server`, il router cerca i nomi chiedendo in **broadcast** a `255.255.255.255`. È la causa di un fastidio che conosce chiunque abbia usato IOS: scrivi un comando sbagliato, IOS lo prende per il nome di un host a cui collegarsi, e prova a risolverlo.

```
R1-OFFICINA# shwo
Translating "shwo"...domain server (255.255.255.255)
% Unknown command or computer name, or unable to find computer address
```

E aspetti diversi secondi prima di riavere il prompt. In laboratorio la soluzione abituale è `no ip domain-lookup`. Su un router che deve risolvere i nomi, come R1, non puoi spegnerlo; puoi però dire alle linee di non interpretare le parole sconosciute come nomi di host, con `transport preferred none` sotto `line console 0` e `line vty 0 4`.

**I nomi scritti a mano.** Un router ha anche una piccola tabella di nomi locali, che non chiede niente a nessuno:

```
R1-OFFICINA(config)# ip host gestionale.officinarossi.example 192.168.10.170
```

E per vedere che cosa sa il router, a mano e in cache:

```
R1-OFFICINA# show hosts
Default domain is officinarossi.example
Name/address lookup uses domain service
Name servers are 203.0.113.53

Codes: UN - unknown, EX - expired, OK - OK, ?? - revalidate
       temp - temporary, perm - permanent
       NA - Not Applicable None - Not defined

Host                                Port  Flags      Age Type   Address(es)
gestionale.officinarossi.example    None  (perm, OK)  0   IP    192.168.10.170
www.officinarossi.example           None  (temp, OK)  0   IP    203.0.113.200
…
```

`perm` è un nome scritto con `ip host`, `temp` una risposta del DNS conservata in cache. `clear host NOME` toglie dalla cache un solo nome, per esempio `clear host www.officinarossi.example`. `clear host *` svuota tutta la cache: la documentazione Cisco non dice che le voci scritte con `ip host` si salvino, quindi su un router che fa da server DNS è più prudente indicare il nome.

**Il router come server.** Con una riga sola R1 diventa un server DNS per i PC:

```
R1-OFFICINA(config)# ip dns server
```

Da quel momento R1 risponde alle domande DNS che riceve sui suoi indirizzi: per i nomi della sua tabella (`ip host`) risponde da sé; per tutti gli altri **inoltra** la domanda ai server di `ip name-server` e conserva la risposta in cache. Perché l'inoltro funzioni, la risoluzione dei nomi deve restare attiva (`ip domain-lookup`).

<a id="es-l44-02"></a>
**Esempio svolto · ES-L44-02** · R1 diventa il DNS dell'officina

È la **terza riga del foglio** di Marta, e c'è anche un buon motivo in più: il provider ha scritto che fra qualche settimana la scatoletta passerà in modalità ponte (L45) e smetterà di rispondere alle domande DNS. Meglio spostare il servizio adesso.

1. **R1 risolve i nomi e conosce il gestionale.**

```
R1-OFFICINA(config)# ip domain-lookup
R1-OFFICINA(config)# ip domain-name officinarossi.example
R1-OFFICINA(config)# ip name-server 203.0.113.53
R1-OFFICINA(config)# ip host gestionale.officinarossi.example 192.168.10.170
R1-OFFICINA(config)# ip dns server
```

2. **I client devono usarlo.** Nei pool DHCP di L43 il DNS era la scatoletta. Lo sostituisci con l'indirizzo **reale** di R1 nella VLAN di ciascun pool: `192.168.10.189` per l'ufficio, `.205` per il magazzino, `.221` per l'officina, `.125` per gli ospiti, `192.168.11.61` per la voce. Sul pool di `R-CARROZZERIA` (L43) scrivi l'indirizzo di R1 sul collegamento fra le sedi, `192.168.10.241`.

```
R1-OFFICINA(config)# ip dhcp pool UFFICIO
R1-OFFICINA(dhcp-config)# dns-server 192.168.10.189
```

   Un nuovo `dns-server` sostituisce il precedente. I PC ricevono il nuovo DNS al prossimo rinnovo del lease; per non aspettare, `ipconfig /renew`. Chi ha la configurazione **fissa**, invece, non lo riceve mai: sulla stazione di diagnosi il DNS `192.168.10.246` (L37) va cambiato a mano in `192.168.10.221`, e allo stesso modo sul PC di Luca, in `192.168.10.241`.

3. **La prova.** Dal PC di Marta, `nslookup gestionale.officinarossi.example` risponde `192.168.10.170`; `ping gestionale` (nome breve) funziona anche lui, perché il PC aggiunge il suffisso `officinarossi.example` ricevuto dal DHCP (L43).

Perché l'indirizzo reale di R1 e non il VIP di HSRP? Il servizio DNS è configurato solo su R1, e il VIP è pensato per inoltrare il traffico, non per offrire servizi del router: affidargli il DNS non è garantito. La conseguenza è la stessa del DHCP (L43): se R1 si ferma, si ferma anche il DNS. Per i siti cambia poco, perché con R1 spento Internet è giù comunque (L42). Per il **gestionale** invece conta: attraverso R2 resta raggiungibile, ma solo scrivendo `192.168.10.170`; il nome non si traduce più. Per questo, per ora, il programma sui PC e sui tablet resta configurato con l'indirizzo, e il nome è una comodità per le persone. Il rimedio completo sarebbe fare anche di R2 un server DNS con la stessa riga `ip host`, e mettere nei pool due indirizzi, per esempio `dns-server 192.168.10.189 192.168.10.190`. Per ora è una proposta da fare a Marta: la metterete in pratica in [70.11](L70_bgp.md#l70_11), quando anche R2 avrà la sua linea.

**Il ragionamento in breve:** il router risponde da sé per i nomi interni e inoltra il resto al provider; i client lo ricevono come DNS dal DHCP. Se R1 si ferma, si fermano anche i nomi.

> **Errore tipico.** Configurare `ip host` e `ip dns server` su R1 e dimenticarsi dei **client**: se i pool distribuiscono ancora un altro DNS (la scatoletta, o il server del provider), i PC non chiederanno mai niente a R1, e il nome interno non funzionerà, mentre i siti di Internet sì. Il sintomo «Internet va, il nome interno no» punta proprio qui.

> **Sotto il cofano · e in Packet Tracer?** Packet Tracer accetta `ip domain-lookup`, `ip name-server`, `ip domain-name` e `ip host` sui router, ma **non ha** `ip dns server`: un router simulato può fare domande al DNS, non rispondere. Nel laboratorio il server DNS dell'officina lo farà un **Server-PT** con il servizio DNS.

---

<a id="l44_8"></a>
## 44.8 Laboratorio: nomi veri e nomi dell'officina

<a id="a-l44-01"></a>
**Attività · A-L44-01** · il DNS dal tuo computer

Sono comandi che **leggono** soltanto. Usa nomi veri di Internet.

1. Windows: `nslookup example.com`. Chi è il tuo server DNS? La risposta è autorevole?
2. PowerShell: `Resolve-DnsName example.com -Type NS` e poi `Resolve-DnsName example.com -Type AAAA`.
3. Lancia due volte `Resolve-DnsName www.wikipedia.org` a pochi secondi di distanza, e guarda il TTL. Che cosa noti? (Su Linux o macOS: `dig www.wikipedia.org` due volte.)
4. Linux o macOS: `dig -x 1.1.1.1`. Che tipo di record stai chiedendo, e per quale nome?

<details>
<summary>Che cosa aspettarsi</summary>

1. Il server è quello che vedi in `ipconfig /all`, spesso il modem-router di casa. La risposta è «non autorevole»: il tuo server non è il proprietario di `example.com`.
2. Due o più server NS (i server autorevoli di `example.com`); un indirizzo IPv6 (se il dominio lo pubblica: `example.com` lo fa).
3. Di solito il TTL della seconda volta è **più basso**, più o meno dei secondi passati: la risposta arriva dalla cache e il TTL scende. Se invece risale, la prima riga era scaduta, oppure ti ha risposto un'altra cache del tuo provider. Spesso troverai anche un **CNAME**: `www.wikipedia.org` è un alias di un altro nome.
4. Un **PTR**, per il nome `1.1.1.1.in-addr.arpa`. La risposta è il nome che il proprietario ha dato a quell'indirizzo (per questo servizio, `one.one.one.one`).

I nomi e i valori reali cambiano nel tempo: conta il tipo di risposta, non il valore esatto.

</details>

<a id="a-l44-02"></a>
**Attività · A-L44-02** · un DNS per l'ufficio in Packet Tracer

File proposto: `L44_dns.pkt`.

1. **Gli apparati.** Un router **ISR4331** (`R1-OFFICINA`), uno switch **2960**, due PC, due **Server-PT**: `GESTIONALE` e `DNS-UFFICIO`.
2. **Gli indirizzi.** Collega tutto allo switch, lasciando le porte nella VLAN 1. R1 G0/0/1 `192.168.10.161/27`, con `no shutdown`. `GESTIONALE` `192.168.10.170`, `DNS-UFFICIO` `192.168.10.172`, entrambi con gateway `.161`. `PC0` `.175` e `PC1` `.176`, gateway `.161`, **DNS `192.168.10.172`**. (Nella storia il DNS è R1: qui lo sostituisce il Server-PT.)
3. **Il servizio DNS.** Su `DNS-UFFICIO`, scheda *Services* → **DNS**: *On*. Aggiungi un record **A** `gestionale.officinarossi.example` → `192.168.10.170`, un record **A** `www.officinarossi.example` → `203.0.113.200` e un record **CNAME** `intranet.officinarossi.example` → `gestionale.officinarossi.example`.
4. **Il sito interno.** Su `GESTIONALE`, *Services* → **HTTP** attivo (la pagina predefinita va bene).
5. **Dai PC.** *Command Prompt*: `nslookup gestionale.officinarossi.example`, poi `ping gestionale.officinarossi.example`. Nel *Web Browser*: `http://intranet.officinarossi.example`.
6. **Dal router.** `ip domain-lookup`, `ip name-server 192.168.10.172`, poi `ping gestionale.officinarossi.example`. Aggiungi `ip host stampante.officinarossi.example 192.168.10.171` e guarda `show hosts`.
7. **In simulazione.** Filtro su **DNS**: rilancia un `nslookup` da PC1 e clicca sui messaggi. Porta e trasporto?

<details>
<summary>Che cosa aspettarsi</summary>

- `nslookup` risponde con `192.168.10.170`; il ping va; il browser apre la pagina del gestionale seguendo il CNAME.
- Dal router, il ping per nome prima traduce il nome chiedendolo a `192.168.10.172` (su IOS lo vedi in una riga che comincia con «Translating»), poi mostra i `!`. In `show hosts` cerca la stampante, scritta a mano, e il gestionale, imparato dal DNS. La disposizione delle colonne può essere diversa da quella di 44.7.
- In simulazione: domanda e risposta su **UDP**, porta di destinazione **53** verso il server.
- `www.officinarossi.example` si risolve, ma il ping non risponde: `203.0.113.200` non esiste nel laboratorio. È la prova che il DNS dà l'indirizzo, non la raggiungibilità.

</details>

<a id="a-l44-03"></a>
**Attività · A-L44-03** · variante senza istruzioni: il magazzino

Riprendi il file di A-L44-02. Aggiungi la rete del magazzino, `192.168.10.192/28`, su G0/0/2 di R1 (con il modulo GLC-T e un secondo switch), con un PC che prende **tutto** dal DHCP di R1 (L43). Fai in modo che dal PC del magazzino `ping intranet.officinarossi.example` funzioni.

<details>
<summary>Che cosa aspettarsi</summary>

Servono: G0/0/2 con `192.168.10.193/28`; le esclusioni e un pool `MAGAZZINO` con `network 192.168.10.192 255.255.255.240`, `default-router 192.168.10.193` e **`dns-server 192.168.10.172`**; il PC in DHCP. Il server DNS sta in un'altra rete: il PC lo raggiunge attraverso il gateway, e il server risponde attraverso il **suo** gateway (`.161`). Se ti dimentichi `dns-server`, il PC ottiene l'indirizzo ma i nomi non funzionano: «ping per IP sì, per nome no». Se il server DNS non ha il gateway, le domande arrivano ma le risposte no.

</details>

<a id="ct-l44-01"></a>
**Caso tuo · CT-L44-01** · la zona della pasticceria

La **Pasticceria Bianchi** (un caso inventato) ha il dominio `pasticceriabianchi.example`. Ti chiede:

- il sito su `www`, ospitato a `198.51.100.80` e `2001:db8:b1a::80`;
- `ordini.pasticceriabianchi.example` deve portare alla sua pagina su una piattaforma esterna, `bianchi.negozi.example`, che può cambiare indirizzo senza avvisare;
- la posta su `mx1.posta.example`, con `mx2.posta.example` come riserva;
- un TTL di un'ora per tutto.

Scrivi i record (nome, TTL, tipo, valore). Poi rispondi: la pasticceria cambierà hosting il mese prossimo; che cosa le consigli di fare con il TTL di `www`?

<details>
<summary>Soluzione</summary>

```
www.pasticceriabianchi.example.     3600  IN  A      198.51.100.80
www.pasticceriabianchi.example.     3600  IN  AAAA   2001:db8:b1a::80
ordini.pasticceriabianchi.example.  3600  IN  CNAME  bianchi.negozi.example.
pasticceriabianchi.example.         3600  IN  MX     10 mx1.posta.example.
pasticceriabianchi.example.         3600  IN  MX     20 mx2.posta.example.
```

Il **CNAME** per `ordini` evita di inseguire gli indirizzi della piattaforma. I due **MX** con preferenze diverse: il valore più basso è il principale. Qualsiasi coppia di numeri con `mx1` più basso va bene. Per il trasloco: abbassare il TTL di `www` (per esempio a 300 secondi) **almeno un'ora prima**, cioè con un anticipo pari almeno al vecchio TTL, così tutte le copie vecchie fanno in tempo a scadere; farlo il giorno prima è più comodo e più prudente; cambiare i record A e AAAA il giorno del trasloco; dopo qualche giorno, rialzarlo a 3600. Così le cache dimenticano l'indirizzo vecchio in pochi minuti, invece che in un'ora. Una buona risposta potrebbe aggiungere anche un record A per il dominio senza `www`, se la pasticceria vuole che funzioni anche quello.

</details>

---

<a id="l44_9"></a>
## 44.9 Spiegalo con parole tue

<a id="e-l44-01"></a>
**Spiegalo con parole tue · E-L44-01** · *risposta aperta*

Rispondi a Marta, in 6–8 righe, sulle prime due righe del suo foglio: perché in officina vedeva il sito vecchio e perché la posta tornava indietro. Usa le parole elenco, memoria, scadenza e posta.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che il DNS è un **elenco** che traduce nomi in indirizzi, e che la risposta viene tenuta in **memoria** (cache) da chi la riceve;
- spiega che ogni riga ha una **scadenza** decisa dal proprietario, e che in officina la riga vecchia non era ancora scaduta;
- spiega che per la **posta** c'è una riga apposita, che mancava, e che senza di lei i messaggi andavano al server del sito.

**Esempio:** «Internet trova i siti grazie a un grande elenco dei nomi, distribuito su tanti server. Per non chiedere sempre, chi riceve una risposta se la segna in memoria, con una scadenza decisa da chi possiede il nome. L'agenzia aveva messo una scadenza di un giorno: in officina il nostro server si era segnato l'indirizzo della pagina provvisoria prima del cambio, e lo ha usato finché non è scaduto. A casa tua nessuno se l'era segnato, e hai visto subito il sito nuovo. Per la posta, nell'elenco serve una riga che dica "la posta di questo dominio va consegnata a quel server". Mancava, e i messaggi provavano ad andare al server del sito, che non li accetta. Il provider l'ha aggiunta.»

</details>

---

<a id="l44_r2"></a>
## Riepilogo

- Il **DNS** traduce nomi in indirizzi (e altro). I nomi formano un **albero**: radice, **TLD**, dominio, nomi. Un **FQDN** si legge da destra a sinistra. Ogni **zona** ha i suoi server **autorevoli**; i livelli si collegano con **deleghe**.
- **Risoluzione:** il client fa una domanda **ricorsiva** al suo server; il server ricorsivo fa domande **iterative** a radice, TLD e server autorevole, ricevendo **rimandi** fino alla risposta.
- **Cache e TTL:** chi riceve una risposta la conserva per il **TTL** (in **secondi**, deciso dal proprietario della zona); anche le risposte negative. Prima di un cambio d'indirizzo, si abbassa il TTL. `ipconfig /displaydns`, `ipconfig /flushdns`.
- **Record:** **A** (IPv4), **AAAA** (IPv6), **CNAME** (alias), **MX** (posta, preferenza più bassa = prima), **NS** (server autorevoli), **PTR** (inverso, `in-addr.arpa`), **SOA** (dati della zona), **TXT** (testo, SPF).
- **Trasporto:** **UDP 53** per domande e risposte normali; **TCP 53** per risposte grandi e trasferimenti di zona.
- **Strumenti:** `nslookup` (anche `-type=MX` e un server esplicito), `Resolve-DnsName` (PowerShell, `-Type`), `dig` (status, flag `aa`, TTL rimasto, server).
- **IOS:** `ip domain-lookup` (predefinito; senza `ip name-server` chiede in broadcast), `ip name-server`, `ip domain-name`, `ip host`, `show hosts`, `ip dns server` (risponde dalla tabella e inoltra il resto; è un servizio di **quel** router, e si ferma con lui). `no ip domain-lookup` o `transport preferred none` contro l'attesa dopo un comando sbagliato.

---

<a id="l44_v"></a>
## 44.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L43, L22, L21 e L23. Annota la sicurezza, poi controlla nel paragrafo 44.11.

<a id="v-l44-01"></a>
### V-L44-01 · abbinamento

Abbina il tipo di record alla sua funzione.

| Record | Funzione |
| --- | --- |
| 1. AAAA | a. Indica il server che riceve la posta del dominio |
| 2. CNAME | b. Traduce un indirizzo in un nome |
| 3. MX | c. Traduce un nome in un indirizzo IPv6 |
| 4. PTR | d. Indica i server autorevoli della zona |
| 5. NS | e. Fa di un nome l'alias di un altro nome |

<a id="v-l44-02"></a>
### V-L44-02 · scelta singola

Quale nome si interroga per la risoluzione inversa di `192.168.10.170`?

- **A.** `192.168.10.170.in-addr.arpa`
- **B.** `170.10.168.192.in-addr.arpa`
- **C.** `170.10.168.192.ip6.arpa`
- **D.** `in-addr.arpa.192.168.10.170`

<a id="v-l44-03"></a>
### V-L44-03 · lettura di un output

```
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
officinarossi.example.  3600  IN  MX  10 mail.provider.example.
;; SERVER: 203.0.113.11#53(203.0.113.11) (UDP)
```

Che tipo di record è stato chiesto? La risposta è autorevole? Che cosa ne deduci sul server `203.0.113.11`?

<a id="v-l44-04"></a>
### V-L44-04 · vero o falso, con motivazione

«Il DNS usa esclusivamente UDP, perché le domande sono brevi.»

<a id="v-l44-05"></a>
### V-L44-05 · scenario

Dal PC di Giorgio, `ping 192.168.10.170` risponde, `ping gestionale.officinarossi.example` dà «Impossibile trovare l'host». `ipconfig /all` mostra «Server DNS: 203.0.113.53». Qual è la causa più probabile, e dove la correggi?

<a id="v-l44-06"></a>
### V-L44-06 · scelta singola

Quale fra queste è una domanda **ricorsiva**?

- **A.** Il PC di Marta chiede a R1 l'indirizzo di `www.officinarossi.example`, e si aspetta la risposta finale.
- **B.** Il server del provider chiede a un server della radice chi gestisce `.example`.
- **C.** Il server del provider chiede a `ns1.provider.example` il record di `www`.
- **D.** Un server secondario copia la zona dal primario.

<a id="v-l44-07"></a>
### V-L44-07 · trova l'errore

Su un router con `no ip domain-lookup` (lasciato dal laboratorio) un collega aggiunge:

```
ip name-server 203.0.113.53
ip host gestionale.officinarossi.example 192.168.10.170
ip dns server
```

I PC che usano il router come DNS risolvono `gestionale.officinarossi.example`, ma non i siti di Internet. Che cosa manca?

<a id="v-l44-08"></a>
### V-L44-08 · scelta multipla (più risposte giuste)

Un record ha TTL 86400. Quali affermazioni sono vere? Seleziona tutte le risposte corrette.

- **A.** Un server che lo riceve può tenerlo in cache fino a 24 ore.
- **B.** Il record attraversa al massimo 86400 router.
- **C.** Se il proprietario cambia il record, chi l'ha in cache può vedere il valore vecchio fino alla scadenza.
- **D.** `ipconfig /flushdns` sul PC svuota anche la cache del server DNS dell'azienda.
- **E.** In `dig`, interrogando più volte un server che l'ha in cache, il TTL mostrato scende.

<a id="v-l44-09"></a>
### V-L44-09 · ripasso L43 · scelta singola

Hai cambiato `dns-server` nel pool DHCP. Quando lo ricevono i PC già accesi?

- **A.** Subito: il router manda il nuovo valore a tutti.
- **B.** Mai: un PC tiene per sempre il primo DNS ricevuto.
- **C.** Al prossimo rinnovo del lease, oppure subito con un rinnovo forzato (`ipconfig /renew`).
- **D.** Solo dopo il riavvio del router.

<a id="v-l44-10"></a>
### V-L44-10 · ripasso L22 · scelta singola

Porta e trasporto delle domande DNS normali, e porte di DHCP?

- **A.** DNS TCP 53; DHCP TCP 67/68
- **B.** DNS TCP 443; DHCP UDP 68/69
- **C.** DNS UDP 67; DHCP UDP 53
- **D.** DNS UDP 53; DHCP UDP 67/68

<a id="v-l44-11"></a>
### V-L44-11 · ripasso L21 · scelta singola

`ping www.officinarossi.example` dà «Richiesta scaduta.» quattro volte, ma la prima riga dice «Esecuzione di Ping www.officinarossi.example [203.0.113.200]». Che cosa sai del DNS?

- **A.** Il DNS non funziona.
- **B.** Il DNS ha funzionato: il nome è stato tradotto; il problema, se c'è, è altrove.
- **C.** Il DNS ha dato un indirizzo sbagliato, per forza.
- **D.** Il DNS funziona solo in IPv6.

<a id="v-l44-12"></a>
### V-L44-12 · ripasso L23 · scelta singola

Sulla stazione di diagnosi (Linux), quale comando mostra il server DNS che il sistema sta usando davvero?

- **A.** `ip route`
- **B.** `ipconfig /all`
- **C.** `ip neigh`
- **D.** `resolvectl status`

---

<a id="l44_s"></a>
## 44.11 Soluzioni ragionate

<a id="s-v-l44-01"></a>
### Soluzione V-L44-01

**1–c, 2–e, 3–a, 4–b, 5–d.** Rileggi T-L44-01 in [44.5](#l44_5).

<a id="s-v-l44-02"></a>
### Soluzione V-L44-02

**Risposta corretta: B.**

- **A.** Gli ottetti vanno **in ordine inverso**: il nome va dal particolare al generale, l'indirizzo dal generale al particolare.
- **B.** Corretta.
- **C.** `ip6.arpa` è per IPv6.
- **D.** Il suffisso sta in fondo, come in ogni nome.

Rileggi [44.5](#l44_5).

<a id="s-v-l44-03"></a>
### Soluzione V-L44-03

Record **MX** del dominio. La risposta è **autorevole**: c'è la bandierina **`aa`**, e il TTL è pieno (3600). Manca `ra`: il server non offre la ricorsione. È quindi un server **autorevole** per `officinarossi.example`, molto probabilmente uno dei server NS del provider (per esempio `ns1.provider.example`), non un server ricorsivo per i client. Rileggi [44.6](#l44_6).

<a id="s-v-l44-04"></a>
### Soluzione V-L44-04

**Falso.** Le domande normali usano UDP, ma il DNS usa anche **TCP, porta 53**: quando una risposta è troppo grande (arriva troncata e il client richiede su TCP) e per i trasferimenti di zona fra server autorevoli. Rileggi [44.3](#l44_3).

<a id="s-v-l44-05"></a>
### Soluzione V-L44-05

Il PC usa come DNS il server del **provider**, che non conosce il nome interno `gestionale.officinarossi.example` (lo conosce solo R1, con `ip host`). La rete funziona: è un problema di DNS. Se il PC è in DHCP, la correzione va nel **pool** (`dns-server` con l'indirizzo di R1 nella VLAN 20, `192.168.10.205`), poi `ipconfig /renew`; se il DNS è scritto a mano sul PC, si corregge sul PC. È l'errore tipico di [44.7](#l44_7).

<a id="s-v-l44-06"></a>
### Soluzione V-L44-06

**Risposta corretta: A.**

- **A.** Corretta: il client vuole la risposta finale e lascia il lavoro al server.
- **B.** È iterativa: il server accetta un rimando.
- **C.** È iterativa anche questa: l'ultimo passo del giro, verso il server autorevole.
- **D.** È un trasferimento di zona, su TCP: non una domanda di risoluzione.

Rileggi [44.3](#l44_3).

<a id="s-v-l44-07"></a>
### Soluzione V-L44-07

Manca **`ip domain-lookup`**: con la risoluzione dei nomi spenta, il router risponde solo con i nomi della sua tabella (`ip host`) e non inoltra le altre domande a `203.0.113.53`. Correzione: `ip domain-lookup` (e, per evitare l'attesa dopo un comando sbagliato, `transport preferred none` sulle linee). Rileggi [44.7](#l44_7).

<a id="s-v-l44-08"></a>
### Soluzione V-L44-08

**Risposte corrette: A, C, E.**

- **A.** Corretta: 86400 secondi = 24 ore.
- **B.** Il TTL dei record è in **secondi**, non in router: quello è il TTL dei pacchetti IP.
- **C.** Corretta: è il problema del sito di Marta.
- **D.** Ogni cache è indipendente.
- **E.** Corretta: il TTL mostrato è quello **rimasto**.

Rileggi [44.4](#l44_4).

<a id="s-v-l44-09"></a>
### Soluzione V-L44-09

**Risposta corretta: C.**

- **A.** Il server DHCP non «spinge» niente: risponde solo quando il client chiede.
- **B.** A ogni rinnovo il client riceve i parametri aggiornati.
- **C.** Corretta: il nuovo valore arriva con l'Ack del rinnovo (T1) o di un rinnovo forzato.
- **D.** Riavviare il router non manda niente ai client.

Rileggi [43.4 in L43](L43_dhcpv4.md#l43_4).

<a id="s-v-l44-10"></a>
### Soluzione V-L44-10

**Risposta corretta: D.**

- **A.** DHCP non usa TCP, e il DNS usa TCP solo per risposte grandi e trasferimenti.
- **B.** 443 è HTTPS (il DNS cifrato può usarla, ma non è il DNS normale); 69 è TFTP.
- **C.** I numeri sono scambiati.
- **D.** Corretta.

Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l44-11"></a>
### Soluzione V-L44-11

**Risposta corretta: B.**

- **A.** Se il DNS non funzionasse, il ping non avrebbe un indirizzo da mostrare: direbbe «Impossibile trovare l'host».
- **B.** Corretta: il nome è stato tradotto. Il server potrebbe non rispondere al ping per scelta (L21), oppure il problema è sulla strada.
- **C.** Niente lo dice: `203.0.113.200` è proprio l'indirizzo del sito.
- **D.** L'indirizzo tradotto è IPv4.

Rileggi [21.3 in L21](L21_icmp_ping_traceroute.md#l21_3).

<a id="s-v-l44-12"></a>
### Soluzione V-L44-12

**Risposta corretta: D.**

- **A.** `ip route` mostra la tabella di routing e il gateway.
- **B.** `ipconfig /all` è di Windows.
- **C.** `ip neigh` mostra la tabella dei vicini (ARP).
- **D.** Corretta: mostra il server DNS in uso per ogni interfaccia (in `/etc/resolv.conf` trovi spesso solo l'intermediario locale `127.0.0.53`).

Rileggi [23.4 in L23](L23_client.md#l23_4).

---

<a id="l44_k"></a>
## 44.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L44-01 | Ricorsiva e iterativa: chi fa che cosa? | Il client fa una domanda ricorsiva al suo server; il server ricorsivo fa domande iterative a radice, TLD e autorevole |
| K-L44-02 | Che cos'è un server autorevole? | Un server che ha l'elenco ufficiale dei nomi di una zona |
| K-L44-03 | Che cos'è il TTL di un record? | I secondi per cui una risposta può restare in cache, decisi dal proprietario della zona |
| K-L44-04 | A, AAAA, CNAME? | Nome → IPv4; nome → IPv6; nome → altro nome (alias) |
| K-L44-05 | MX, NS, PTR? | Server di posta (preferenza più bassa = prima); server autorevoli; indirizzo → nome |
| K-L44-06 | Nome per l'inverso di `203.0.113.200`? | `200.113.0.203.in-addr.arpa` |
| K-L44-07 | Trasporto del DNS? | UDP 53 di norma; TCP 53 per risposte grandi e trasferimenti di zona |
| K-L44-08 | Tre strumenti per interrogare il DNS? | `nslookup`, `Resolve-DnsName`, `dig` |
| K-L44-09 | Comandi DNS di IOS? | `ip domain-lookup`, `ip name-server`, `ip domain-name`, `ip host`, `ip dns server`, `show hosts` |
| K-L44-10 | Che cosa succede in IOS con domain-lookup attivo e nessun name-server? | Le domande partono in broadcast a 255.255.255.255 (attesa dopo un comando sbagliato) |

---

<a id="l44_f"></a>
## Fonti della lezione

- P. Mockapetris, *Domain Names: Concepts and Facilities*, RFC 1034, e *Domain Names: Implementation and Specification*, RFC 1035, 1987.
- M. Andrews, *Negative Caching of DNS Queries*, RFC 2308, 1998.
- S. Thomson e altri, *DNS Extensions to Support IP Version 6*, RFC 3596, 2003 (AAAA, `ip6.arpa`).
- J. Dickinson e altri, *DNS Transport over TCP: Implementation Requirements*, RFC 7766, 2016.
- J. Klensin, *Simple Mail Transfer Protocol*, RFC 5321, 2008, § 5.1 (MX e ripiego sul record A).
- P. Hoffman e altri, *DNS Terminology*, RFC 9499, 2024 (ricorsiva, iterativa, stub resolver).
- D. Eastlake, A. Panitz, *Reserved Top Level DNS Names*, RFC 2606, 1999 (`.example`).
- Cisco, *IP Addressing Configuration Guide, Cisco IOS XE 17.x*, capitolo DNS (`ip domain lookup`, `ip name-server`, `ip host`, `ip dns server`, `show hosts`).
- Cisco, *IP Addressing Services Command Reference, Cisco IOS XE Release 3SE (Catalyst 3850 Switches)*, voce `ip domain lookup` (forma nuova e forma col trattino), https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr/command/ipaddr-xe-3se-3850-cr-book/ipaddr-xe-3se-3850-cr-book_chapter_01.html.
- Documentazione Microsoft di `nslookup` e `Resolve-DnsName`; documentazione di BIND 9.20 (`dig`).
- Cisco Packet Tracer, guida in linea: comandi DNS del router, https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm, e servizio DNS del Server-PT, https://tutorials.ptnetacad.net/help/default/config_servers.htm.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 4.4.

Gli output sono ricostruiti per questa storia e abbreviati; le etichette di `nslookup` cambiano con la lingua di Windows, e la versione di `dig` varia fra sistemi. Il dominio `officinarossi.example`, i server del provider e la piattaforma `agenda.example` sono fittizi. La Pasticceria Bianchi è un caso inventato.

---

[← Lezione 43 · DHCPv4](L43_dhcpv4.md) · [Indice](../README.md#indice) · [Lezione 45 · NAT e PAT →](L45_nat.md)
