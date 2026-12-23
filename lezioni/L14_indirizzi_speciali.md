<a id="l14"></a>
# Lezione 14 · Pubblici, privati e speciali

*Parte III · Indirizzi e destinazioni*

| | |
| --- | --- |
| **Durata** | Circa un'ora e un quarto. La pausa naturale è dopo il paragrafo 14.4. |
| **Ti serve** | Quaderno. Per l'attività 14.7, il terminale e un browser. |
| **Prima di questa lezione** | [L13 IPv4: indirizzo, maschera e gateway](L13_ipv4.md): ottetti, prefisso, rete. |
| **Esame CCNA v2.0** | 1.3: indirizzi privati (RFC 1918) e indirizzi speciali da riconoscere nella diagnosi. |

**Alla fine di questa lezione saprai:**

1. spiegare perché gli indirizzi IPv4 **non bastano** per tutti e che cosa si è fatto per rimediare;
2. riconoscere al volo gli indirizzi **privati** (RFC 1918) e spiegare perché non escono su Internet da soli;
3. riconoscere gli indirizzi **speciali**: loopback, APIPA (`169.254`), documentazione, `0.0.0.0`, broadcast limitato, spazio condiviso dei provider;
4. capire che cosa significa trovare uno di questi indirizzi su un PC che non funziona;
5. riconoscere le vecchie **classi** A, B e C, e sapere perché oggi non si usano più.

---

<a id="l14_1"></a>
## 14.1 Il caso di oggi: il 169.254 misterioso

Lo **Studio Ferri**, un piccolo studio di commercialisti, chiama per un guasto. Il lunedì mattina il PC della segretaria non va né su Internet né sul server dei documenti. Gli altri PC funzionano.

La segretaria, guidata al telefono, scrive `ipconfig` e legge:

| Impostazione | Valore |
| --- | --- |
| Indirizzo IPv4 (configurazione automatica) | 169.254.37.112 |
| Subnet mask | 255.255.0.0 |
| Gateway predefinito | *(vuoto)* |

Windows, per questi indirizzi, usa un'etichetta un po' diversa dal solito, che parla di configurazione automatica (la forma esatta cambia fra le versioni): è già un indizio. La rete dello studio è `192.168.1.0/24`. Quell'indirizzo, `169.254.37.112`, non è mai stato configurato da nessuno. Da dove viene? E che cosa dice del guasto?

<a id="l14_p"></a>
### Prova a indovinare

<a id="p-l14-01"></a>
**Prova a indovinare · P-L14-01** · *previsione*

Da dove viene, secondo te, l'indirizzo `169.254.37.112`?

- **A.** Da un virus che ha cambiato le impostazioni.
- **B.** Se l'è dato il PC da solo, perché non è riuscito a ottenere un indirizzo dalla rete.
- **C.** Dal provider, che ha assegnato un indirizzo pubblico al PC.
- **D.** Da un secondo router nascosto nella rete.

<a id="p-l14-02"></a>
**Prova a indovinare · P-L14-02** · *previsione*

Quasi tutte le case e gli uffici d'Italia usano indirizzi che cominciano per `192.168.`. Come è possibile che non si «scontrino» su Internet?

- **A.** Ogni provider controlla che due clienti non abbiano lo stesso `192.168`.
- **B.** Quegli indirizzi valgono solo dentro la rete locale e non circolano su Internet: all'uscita vengono sostituiti.
- **C.** Si scontrano davvero, ma Internet risolve i conflitti da sola.
- **D.** Ogni città ha i suoi `192.168`, diversi da quelli delle altre.

Le risposte arriveranno nei paragrafi 14.3 e 14.4.

<a id="l14_r"></a>
### Cosa ti serve già sapere

<a id="r-l14-01"></a>
**Controllo lampo · R-L14-01**

Qual è l'indirizzo di rete di `172.20.8.1/16`?

<details>
<summary>Riscontro</summary>

**`172.20.0.0`**: con `/16` si tengono i primi due ottetti e si azzerano gli altri. Rileggi [13.4 in L13](L13_ipv4.md#l13_4).

</details>

<a id="r-l14-02"></a>
**Controllo lampo · R-L14-02**

Un PC senza gateway che cosa riesce a raggiungere?

<details>
<summary>Riscontro</summary>

Solo i dispositivi della **sua rete**. Per uscire serve il gateway. Rileggi [13.5 in L13](L13_ipv4.md#l13_5).

</details>

---

<a id="l14_2"></a>
## 14.2 Quattro miliardi non bastano

Con 32 bit si scrivono 2³² = **4.294.967.296** indirizzi: poco più di quattro miliardi. Negli anni '80 sembravano infiniti. Oggi ci sono più persone che indirizzi, e ogni persona ha telefono, computer, televisore, orologio…

Gli indirizzi IPv4 liberi sono **finiti**: l'organizzazione che li distribuisce nel mondo (IANA) ha consegnato gli ultimi blocchi ai registri continentali nel **2011**, e il registro europeo (RIPE NCC) ha esaurito i suoi nel 2019. Oggi un indirizzo IPv4 pubblico si compra, si affitta o si riceve dal provider, che li raziona.

Per tirare avanti si sono usati tre rimedi, che vedrai uno per uno:

1. gli **indirizzi privati** con il **NAT**: tante reti riusano gli stessi indirizzi al loro interno (paragrafo 14.3 e L45);
2. una distribuzione più **attenta**, senza le vecchie classi (paragrafo 14.6);
3. il rimedio definitivo: **IPv6**, con indirizzi da 128 bit (L18).

<a id="l14_3"></a>
## 14.3 Pubblici e privati

Un indirizzo **pubblico** è unico in tutto il mondo e circola su Internet: quello di un server web, quello che il provider dà alla scatoletta dell'officina sul lato della linea.

Un indirizzo **privato** si può usare solo **dentro** una rete locale. Tre blocchi sono riservati a questo uso dalla RFC 1918, e **su Internet non valgono**: i provider non devono né accettarli né inoltrarli:

<a id="t-l14-01"></a>
**Tabella 14.1 · T-L14-01** · gli indirizzi privati (RFC 1918)

| Blocco | Da… a… | Dove lo trovi |
| --- | --- | --- |
| **`10.0.0.0/8`** | 10.0.0.0 – 10.255.255.255 | aziende grandi, con tante reti |
| **`172.16.0.0/12`** | 172.16.0.0 – 172.31.255.255 | aziende medie, alcune reti di laboratorio |
| **`192.168.0.0/16`** | 192.168.0.0 – 192.168.255.255 | case e piccoli uffici, come l'officina |

Il blocco centrale è il più insidioso: con `/12` la parte di rete è di 12 bit, cioè il primo ottetto più **4 bit** del secondo. Per questo il blocco va da `172.16` a `172.31`, e non è «tutto il 172». `172.15.0.1` e `172.32.0.1` sono indirizzi **pubblici**. Capirai il perché dei 16 numeri quando i prefissi che tagliano dentro un ottetto ti saranno familiari (L15).

Ecco la risposta a **P-L14-02**: è la **B**. Gli indirizzi privati valgono solo dentro la rete locale: milioni di case usano `192.168.1.x` senza disturbarsi, perché ciascuna li usa soltanto al proprio interno. All'uscita, la scatoletta **sostituisce** l'indirizzo privato con il proprio indirizzo pubblico: è il **NAT** (*Network Address Translation*), che vedrai in L45. Nessun provider controlla i `192.168` dei clienti (**A**), non ci sono conflitti da risolvere (**C**) e non c'entra la geografia (**D**).

<a id="f-l14-01"></a>
**Figura 14.1**

![Due case usano entrambe l'indirizzo privato 192.168.1.10. Passando dal modem-router, ciascun pacchetto riceve l'indirizzo pubblico di quella casa, diverso dall'altra; su Internet circolano solo indirizzi pubblici.](../figure/L14/F-L14-01.svg)

Due reti di casa con gli stessi indirizzi privati escono su Internet con due indirizzi pubblici diversi: all'uscita il NAT sostituisce l'indirizzo.

<a id="q-l14-01"></a>
**Ferma e prova · Q-L14-01** · *scelta multipla (più risposte giuste)*

Quali indirizzi sono **privati**? Seleziona tutte le risposte corrette.

- **A.** `10.250.3.4`
- **B.** `172.20.1.1`
- **C.** `172.40.1.1`
- **D.** `192.169.1.1`
- **E.** `192.168.200.7`

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, E.**

- **A.** Corretta: tutto il `10.` è privato.
- **B.** Corretta: 20 è fra 16 e 31.
- **C.** 40 è fuori dall'intervallo 16–31: pubblico.
- **D.** `192.169` non è `192.168`: pubblico. È l'errore di lettura più comune.
- **E.** Corretta.

</details>

---

<a id="l14_4"></a>
## 14.4 Gli indirizzi speciali

Oltre ai privati, alcuni blocchi hanno un significato fisso. Riconoscerli è metà della diagnosi.

<a id="t-l14-02"></a>
**Tabella 14.2 · T-L14-02** · gli indirizzi speciali da riconoscere

| Blocco | Nome | Che cosa significa |
| --- | --- | --- |
| **`127.0.0.0/8`** | loopback | «me stesso». Un pacchetto per `127.0.0.1` non esce mai dal computer e non arriva nemmeno alla scheda. `ping 127.0.0.1` controlla che il software di rete funzioni |
| **`169.254.0.0/16`** | link-local, detto **APIPA** su Windows | il computer **non ha ricevuto** un indirizzo dalla rete e se n'è dato uno da solo. Di regola serve solo a parlare con i vicini che hanno anche loro un `169.254` |
| **`0.0.0.0`** | «nessun indirizzo» o «qualsiasi» | un computer che non ha ancora un indirizzo lo usa come origine mentre lo chiede (L43); nelle tabelle di routing `0.0.0.0/0` vuol dire «qualsiasi destinazione», la strada predefinita (L34) |
| **`255.255.255.255`** | broadcast limitato | «tutti, nella mia rete locale». Non attraversa mai un router |
| **`192.0.2.0/24`**, **`198.51.100.0/24`**, **`203.0.113.0/24`** | documentazione | riservati a libri ed esempi: non esistono su Internet. Questo libro li usa per i «server qualsiasi» |
| **`100.64.0.0/10`** | spazio condiviso dei provider | usato dai provider che mettono **molti clienti dietro un solo indirizzo pubblico** (CGNAT). Se la tua scatoletta ha sul lato linea un `100.64`–`100.127`, sei in questo caso |
| **`224.0.0.0/4`** | multicast | da 224 a 239 nel primo ottetto: destinazioni di gruppo, come i MAC multicast di L11 |

Ecco la risposta a **P-L14-01**: è la **B**. Un indirizzo `169.254.x.x` vuol dire che il computer ha chiesto un indirizzo alla rete (al server **DHCP**, che nelle case e negli uffici piccoli sta di solito nel modem-router; L43), **non ha ricevuto risposta**, e se n'è dato uno da solo per non restare del tutto muto. Non è un virus (**A**), non è un indirizzo pubblico (**C**: è riservato, e in più non c'è gateway) e un router nascosto (**D**) darebbe indirizzi di una rete vera, non `169.254`.

> **All'esame e nella vita · 169.254 = «il DHCP non ha risposto».** È uno dei sintomi più facili da riconoscere. Le cause tipiche: cavo o connettore che fa contatto male, porta dello switch in una VLAN sbagliata, dove nessun DHCP risponde (L27), server DHCP spento o senza indirizzi liberi. Se invece il cavo è **del tutto** scollegato o la porta dello switch è spenta, `ipconfig` non mostra un `169.254`: scrive «Supporto disconnesso», senza nessun indirizzo. Il passo successivo è controllare il collegamento fisico, poi il server DHCP.

<a id="q-l14-02"></a>
**Ferma e prova · Q-L14-02** · *abbinamento*

Abbina ogni indirizzo trovato su un PC al suo significato.

| Indirizzo | Significato |
| --- | --- |
| 1. `127.0.0.1` | a. Il PC non ha ricevuto un indirizzo dal DHCP |
| 2. `169.254.10.20` | b. Il PC stesso |
| 3. `192.168.1.35` | c. Un indirizzo privato normale |
| 4. `203.0.113.9` | d. Un indirizzo degli esempi, che non esiste su Internet |

<details>
<summary>Riscontro</summary>

**1–b, 2–a, 3–c, 4–d.**

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a scrivere a memoria i tre blocchi privati e il significato di `169.254`.

---

<a id="l14_5"></a>
## 14.5 Torniamo allo Studio Ferri

<a id="es-l14-01"></a>
**Esempio svolto · ES-L14-01** · leggere l'indirizzo come un sintomo

1. **L'indirizzo** `169.254.37.112` è un **APIPA**: il PC non ha avuto risposta dal DHCP.
2. **La maschera** 255.255.0.0 e il **gateway vuoto** confermano: è la configurazione automatica di emergenza, non una configurazione della rete.
3. **Che cosa funziona?** Quasi niente: il server dei documenti (`192.168.1.x`) è, per il PC, in un'altra rete, e il gateway non c'è.
4. **Dove guardare?** Il DHCP dello studio funziona per gli altri PC, quindi il problema riguarda **solo questo PC**. Primo sospettato: il **collegamento fisico**. Si guardano il cavo, i connettori e la spia della scheda e della porta.
5. **Il colpevole:** durante le pulizie del weekend il cavo è stato tirato e il connettore è uscito a metà dalla presa a muro. Fa contatto male: la spia si accende e si spegne, e i messaggi del DHCP si perdono. (Con il connettore tutto fuori, Windows avrebbe scritto «Supporto disconnesso».)
6. **Correzione:** reinserire bene il connettore, poi rinnovare l'indirizzo (su Windows `ipconfig /renew`, o scollegare e ricollegare). Il PC riceve `192.168.1.x`, maschera e gateway.

**Il ragionamento in breve:** `169.254` non è il guasto, è il **sintomo**: dice «il DHCP non ha risposto a questo PC». Se gli altri PC funzionano, cerca vicino al PC; se nessuno funziona, cerca il server DHCP.

<a id="cg-l14-01"></a>
**Caso guidato · CG-L14-01** · tutti a 169.254

Il martedì, **tutti** i PC dello Studio Ferri hanno indirizzi `169.254.x.x`. Completa il ragionamento.

1. Se il problema riguarda tutti, il primo sospettato non è un cavo, ma **____**.
2. Nello studio il DHCP sta nel **____**.
3. Il primo controllo da fare è quindi **____**.
4. Fra loro, i PC riescono a parlarsi? **____**, perché **____**.

<details>
<summary>Riscontro</summary>

1. Il **server DHCP** (o qualcosa che sta fra lui e tutti i PC, come lo switch principale).
2. Nel **modem-router**, come in quasi tutti i piccoli uffici.
3. Controllare che il modem-router sia **acceso** e collegato allo switch; poi che il suo servizio DHCP sia attivo e abbia indirizzi liberi.
4. **In parte sì**: hanno tutti indirizzi della rete `169.254.0.0/16` sullo stesso switch, quindi per loro sono vicini e possono parlarsi direttamente. Ma i programmi che cercano il server con l'indirizzo vero (`192.168.1.x`) non lo trovano.

</details>

---

<a id="l14_6"></a>
## 14.6 Le vecchie classi, e perché non si usano più

Nei primi anni di Internet la maschera non si scriveva: la si **deduceva** dal primo ottetto dell'indirizzo. Gli indirizzi erano divisi in **classi**.

<a id="t-l14-03"></a>
**Tabella 14.3 · T-L14-03** · le classi storiche

| Classe | Primo ottetto | Primi bit | Maschera implicita | Uso |
| --- | --- | --- | --- | --- |
| **A** | 1 – 126 | `0` | 255.0.0.0 (`/8`) | reti enormi |
| **B** | 128 – 191 | `10` | 255.255.0.0 (`/16`) | reti medie |
| **C** | 192 – 223 | `110` | 255.255.255.0 (`/24`) | reti piccole |
| **D** | 224 – 239 | `1110` | — | multicast |
| **E** | 240 – 255 | `1111` | — | sperimentale, riservata |

(Il 127, che per i primi bit sarebbe di classe A, è riservato al loopback; lo 0 ha i suoi usi speciali.)

Il difetto era lo **spreco**. Un'azienda con 300 dispositivi era troppo grande per una classe C (254 host) e riceveva una classe B: **65.534** indirizzi, quasi tutti inutilizzati. Con le classi, i quattro miliardi si sarebbero esauriti molto prima.

Dal **1993** le classi sono state abbandonate a favore del **CIDR** (*Classless Inter-Domain Routing*): la maschera si scrive sempre, con il prefisso, e può avere qualunque lunghezza. Un'azienda da 300 dispositivi riceve un `/23` (510 host), non un `/16`. È il sistema che usi da L13 e che approfondirai in L15–L17.

Perché impararle, allora? Perché il vocabolario è rimasto: si sente dire «una classe C» per dire «un `/24`», alcuni apparati e programmi propongono ancora la maschera «di classe» quando scrivi un indirizzo, e una domanda d'esame può ancora nominarle.

> **Errore tipico · «10.1.1.0/24 è una classe A, quindi la maschera è 255.0.0.0».** No. Oggi la maschera è quella **scritta**: `10.1.1.0/24` ha maschera 255.255.255.0. La classe dice solo da quale vecchia famiglia viene il primo ottetto.

<a id="q-l14-03"></a>
**Ferma e prova · Q-L14-03** · *scelta singola*

Di quale classe storica è l'indirizzo `172.16.5.9`?

- **A.** A
- **B.** B
- **C.** C
- **D.** D

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** La classe A arriva fino a 126.
- **B.** Giusto: 172 è fra 128 e 191. Nota che è anche un indirizzo **privato**: classe e pubblico/privato sono due classificazioni diverse.
- **C.** La C comincia da 192.
- **D.** La D comincia da 224.

</details>

---

<a id="l14_7"></a>
## 14.7 Il tuo indirizzo, dentro e fuori

<a id="a-l14-01"></a>
**Attività · A-L14-01** · privato e pubblico

1. Con il comando di L13 (A-L13-01) leggi l'indirizzo del tuo computer. È privato? Di quale blocco?
2. Apri un browser e cerca «qual è il mio indirizzo IP». Il motore di ricerca o un sito ti mostra l'indirizzo con cui **Internet** vede la tua casa.
3. Prova `ping 127.0.0.1` (su macOS e Linux, `ping -c 4 127.0.0.1`).
4. Annota: indirizzo privato, indirizzo pubblico, esito del ping.

<details>
<summary>Che cosa aspettarsi</summary>

1. Quasi certamente un **privato** del blocco `192.168.0.0/16`, a volte `10.x` o `172.16`–`172.31`.
2. Un indirizzo **diverso**, pubblico: quello del tuo modem-router sul lato della linea. Se è un indirizzo IPv6 (con i due punti), il tuo provider usa IPv6 (L18): cerca la voce IPv4 nella stessa pagina, se c'è.
3. Risposte in meno di un millisecondo: il pacchetto non è uscito dal computer.

Se l'indirizzo pubblico che leggi è diverso da quello che il modem-router mostra nella sua pagina di stato sul lato linea, guarda come comincia quest'ultimo:

- se è fra `100.64` e `100.127`, il provider usa il **CGNAT**: molti clienti dietro un solo indirizzo pubblico;
- se è un indirizzo **privato**, può essere ancora il CGNAT, oppure il tuo router è collegato dietro un altro router di casa, che traduce anche lui gli indirizzi (è il **NAT** di L45).

</details>

<a id="ct-l14-01"></a>
**Caso tuo · CT-L14-01** · tre telefonate

Tre clienti ti chiamano. Per ciascuno, dì che cosa significa l'indirizzo e quale controllo faresti per primo.

1. Un PC mostra `169.254.200.3`; gli altri PC dell'ufficio funzionano.
2. Un collega dice: «Ho messo al mio server l'indirizzo `10.0.0.5` così è raggiungibile da Internet».
3. Un programma di prova si collega a `127.0.0.1` e funziona, ma da un altro PC non si collega a quel computer.

<details>
<summary>Soluzione</summary>

1. **APIPA**: questo PC non ha ricevuto risposta dal DHCP. Primo controllo: il **collegamento fisico** del PC (cavo, presa, spia, Wi-Fi), perché gli altri funzionano.
2. `10.0.0.5` è **privato**: da Internet non è raggiungibile così com'è. Per esporre un server servono un indirizzo pubblico o una regola di NAT sul router di confine (L45).
3. `127.0.0.1` è il **loopback**: dimostra che il programma funziona **sul computer stesso**, non che sia raggiungibile dalla rete. Da un altro PC si usa l'indirizzo vero del computer; se non funziona, si guardano indirizzo, rete e firewall (Parte VIII).

</details>

---

<a id="l14_8"></a>
## 14.8 Spiegalo con parole tue

<a id="e-l14-01"></a>
**Spiegalo con parole tue · E-L14-01** · *risposta aperta*

Spiega alla titolare dello Studio Ferri, in 4–6 righe, che cosa significava l'indirizzo `169.254` e perché è stato utile trovarlo.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che il PC non ha ricevuto un indirizzo dalla rete e se n'è dato uno «di emergenza»;
- spiega che con quell'indirizzo non raggiunge né il server né Internet;
- dice che l'indirizzo ha indicato subito **dove** cercare: il collegamento di quel PC.

**Esempio:** «All'accensione ogni PC chiede alla rete un indirizzo. Il PC della segretaria non ha ricevuto risposta, perché il cavo era mezzo fuori dalla presa e faceva contatto male, e si è dato da solo un indirizzo di emergenza che comincia per 169.254. Con quello non vede né il server né Internet. Trovarlo ci ha detto subito che il problema era fra quel PC e la rete, non nel server o nella linea: abbiamo controllato il cavo e l'abbiamo trovato in due minuti.»

</details>

---

<a id="l14_r2"></a>
## Riepilogo

- IPv4 ha 2³² ≈ **4,3 miliardi** di indirizzi: **esauriti**. Rimedi: privati + NAT, CIDR, IPv6.
- **Privati (RFC 1918):** `10.0.0.0/8`, `172.16.0.0/12` (da 172.16 a **172.31**), `192.168.0.0/16`. Non circolano su Internet; all'uscita il **NAT** li sostituisce (L45).
- **Speciali:** `127.0.0.0/8` loopback; `169.254.0.0/16` **APIPA** = «il DHCP non ha risposto»; `0.0.0.0` «nessuno / qualsiasi»; `255.255.255.255` broadcast limitato; `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` documentazione; `100.64.0.0/10` provider con CGNAT; `224.0.0.0/4` multicast.
- **Classi storiche:** A 1–126 (`/8`), B 128–191 (`/16`), C 192–223 (`/24`), D 224–239 multicast, E 240–255. Abbandonate dal 1993 (CIDR): oggi conta solo il **prefisso scritto**.

---

<a id="l14_v"></a>
## 14.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L06, L11 e L13. Annota la sicurezza, poi controlla nel paragrafo 14.10.

<a id="v-l14-01"></a>
### V-L14-01 · scelta singola

Quale di questi indirizzi è **pubblico**?

- **A.** `172.31.255.1`
- **B.** `10.10.10.10`
- **C.** `172.32.0.1`
- **D.** `192.168.0.1`

<a id="v-l14-02"></a>
### V-L14-02 · scenario

Un utente scrive: «`ping 127.0.0.1` funziona, quindi la mia connessione a Internet è a posto». Ha ragione?

<a id="v-l14-03"></a>
### V-L14-03 · scelta singola

Tutti i PC di un ufficio, dopo un temporale, hanno indirizzi `169.254.x.x`. Qual è il controllo più sensato da fare per primo?

- **A.** Sostituire i cavi di tutti i PC.
- **B.** Controllare che l'apparato che fa da server DHCP sia acceso e funzionante.
- **C.** Cambiare a mano la maschera di ogni PC.
- **D.** Chiamare il provider per farsi dare indirizzi pubblici.

<a id="v-l14-04"></a>
### V-L14-04 · abbinamento

Abbina il primo ottetto alla classe storica.

| Primo ottetto | Classe |
| --- | --- |
| 1. 10 | a. C |
| 2. 191 | b. D |
| 3. 200 | c. A |
| 4. 230 | d. B |

<a id="v-l14-05"></a>
### V-L14-05 · trova l'errore

In un documento tecnico leggi: «Il server ha indirizzo `10.1.1.20/24`. Essendo di classe A, la sua maschera è 255.0.0.0». Correggi.

<a id="v-l14-06"></a>
### V-L14-06 · vero o falso, con motivazione

«Due case diverse possono usare entrambe la rete `192.168.1.0/24` senza alcun problema.»

<a id="v-l14-07"></a>
### V-L14-07 · risposta aperta

Perché il libro usa indirizzi come `203.0.113.80` per i «server su Internet», invece di indirizzi veri?

<a id="v-l14-08"></a>
### V-L14-08 · ripasso L13 · calcolo

Un PC ha `169.254.37.112/16`. Il server dello studio è `192.168.1.5`. Secondo il PC, il server è locale o remoto? Che cosa succede, visto che il gateway manca?

<a id="v-l14-09"></a>
### V-L14-09 · ripasso L11 · scelta singola

Il broadcast IP `255.255.255.255` viaggia, sulla rete locale, dentro un frame con quale MAC di destinazione?

- **A.** Il MAC del gateway
- **B.** `ff:ff:ff:ff:ff:ff`
- **C.** `01:00:5e:00:00:01`
- **D.** Il MAC del server DHCP

<a id="v-l14-10"></a>
### V-L14-10 · ripasso L06 · calcolo

Gli indirizzi IPv4 sono 2³². Quanti sono, all'incirca, in miliardi? E se fossero 2³³, quanti sarebbero?

---

<a id="l14_s"></a>
## 14.10 Soluzioni ragionate

<a id="s-v-l14-01"></a>
### Soluzione V-L14-01

**Risposta corretta: C.**

- **A.** 31 è l'ultimo valore del blocco 172.16–172.31: privato.
- **B.** Tutto il `10.` è privato.
- **C.** Corretta: 32 è appena fuori dal blocco.
- **D.** Privato, il più comune.

<a id="s-v-l14-02"></a>
### Soluzione V-L14-02

**No.** `127.0.0.1` è il **loopback**: il pacchetto non esce nemmeno dalla scheda di rete. Il ping dimostra solo che il software di rete del computer funziona. Per Internet servono scheda, collegamento, indirizzo, gateway e tutto il resto.

<a id="s-v-l14-03"></a>
### Soluzione V-L14-03

**Risposta corretta: B.**

- **A.** Tutti i cavi insieme è improbabile: il sintomo comune indica una causa comune.
- **B.** Corretta: se nessuno riceve un indirizzo, il server DHCP (spesso il modem-router, magari spento dal temporale) è il primo sospettato.
- **C.** La maschera di APIPA non è la causa, è un effetto.
- **D.** Gli indirizzi dei PC di un ufficio sono privati; il provider non c'entra con il DHCP interno.

<a id="s-v-l14-04"></a>
### Soluzione V-L14-04

**1–c, 2–d, 3–a, 4–b.** 10 è A (1–126); 191 è l'ultimo della B (128–191); 200 è C (192–223); 230 è D (224–239).

<a id="s-v-l14-05"></a>
### Soluzione V-L14-05

Le classi non si usano più: la maschera è quella **scritta**. `10.1.1.20/24` ha maschera **255.255.255.0**. Che il primo ottetto sia della vecchia classe A non cambia nulla.

<a id="s-v-l14-06"></a>
### Soluzione V-L14-06

**Vero.** `192.168.1.0/24` è privato: vale solo dentro ciascuna casa, e all'uscita il NAT del modem-router sostituisce gli indirizzi con quello pubblico della casa. Le due reti non si incontrano mai.

<a id="s-v-l14-07"></a>
### Soluzione V-L14-07

Perché `203.0.113.0/24` (con `192.0.2.0/24` e `198.51.100.0/24`) è riservato alla **documentazione**: non appartiene a nessuno su Internet. Se un lettore copia un esempio in una rete vera, non manda pacchetti a un server reale di qualcun altro. Una buona risposta cita il fatto che sono riservati.

<a id="s-v-l14-08"></a>
### Soluzione V-L14-08

`169.254.37.112` AND 255.255.0.0 = `169.254.0.0`; `192.168.1.5` AND 255.255.0.0 = `192.168.0.0`. Reti diverse: per il PC il server è **remoto**. Servirebbe il gateway, che manca: il PC non può raggiungere il server. Rileggi [13.5 in L13](L13_ipv4.md#l13_5).

<a id="s-v-l14-09"></a>
### Soluzione V-L14-09

**Risposta corretta: B.**

- **A.** Il broadcast è per tutti, non per il gateway.
- **B.** Corretta: un broadcast IP sulla rete locale viaggia in un frame broadcast.
- **C.** È un MAC multicast IPv4, non il broadcast.
- **D.** Chi chiede un indirizzo spesso non conosce ancora il server DHCP: per questo usa il broadcast (L43).

Rileggi [11.4 in L11](L11_ethernet_frame_mac.md#l11_4).

<a id="s-v-l14-10"></a>
### Soluzione V-L14-10

2³² = 4.294.967.296, circa **4,3 miliardi**. Ogni bit in più raddoppia: 2³³ sarebbero circa **8,6 miliardi**, ancora pochi per tutti i dispositivi del mondo. IPv6, con 128 bit, risolve il problema per sempre (L18). Rileggi [6.3 in L06](L06_velocita_e_misure.md#l06_3) per i prefissi kilo, mega e giga.

---

<a id="l14_k"></a>
## 14.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L14-01 | I tre blocchi privati RFC 1918? | `10.0.0.0/8`, `172.16.0.0/12` (172.16–172.31), `192.168.0.0/16` |
| K-L14-02 | Che cosa significa un indirizzo `169.254.x.x`? | APIPA: il DHCP non ha risposto, il PC se l'è dato da solo |
| K-L14-03 | Che cos'è `127.0.0.1`? | Loopback: il computer stesso; il pacchetto non esce |
| K-L14-04 | Blocchi per la documentazione? | `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` |
| K-L14-05 | Che cos'è `100.64.0.0/10`? | Spazio condiviso dei provider (CGNAT) |
| K-L14-06 | Classi A, B, C: primo ottetto e maschera implicita? | A 1–126 `/8`; B 128–191 `/16`; C 192–223 `/24` |
| K-L14-07 | Classi D ed E? | D 224–239 multicast; E 240–255 riservata |
| K-L14-08 | Perché le classi sono state abbandonate? | Spreco di indirizzi; dal 1993 il CIDR con il prefisso scritto |

---

<a id="l14_f"></a>
## Fonti della lezione

- Y. Rekhter e altri, *Address Allocation for Private Internets*, RFC 1918, 1996.
- M. Cotton e altri, *Special-Purpose IP Address Registries*, RFC 6890, 2013: loopback, link-local, documentazione, broadcast limitato.
- S. Cheshire e altri, *Dynamic Configuration of IPv4 Link-Local Addresses*, RFC 3927, 2005 (169.254).
- Microsoft Learn, *How to use automatic TCP/IP addressing without a DHCP server*: APIPA su Windows. <https://learn.microsoft.com/en-us/windows-server/troubleshoot/how-to-use-automatic-tcpip-addressing-without-a-dh>.
- Microsoft Learn, *Guidance for troubleshooting DHCP*: cavi, indirizzi liberi e VLAN fra i controlli. <https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/troubleshoot-dhcp-guidance>.
- J. Arkko e altri, *IPv4 Address Blocks Reserved for Documentation*, RFC 5737, 2010.
- J. Weil e altri, *IANA-Reserved IPv4 Prefix for Shared Address Space*, RFC 6598, 2012 (100.64.0.0/10).
- V. Fuller, T. Li, *CIDR*, RFC 4632, 2006, e RFC 1519 (1993, resa obsoleta dalla RFC 4632).
- RIPE NCC, annuncio dell'esaurimento degli IPv4 (25 novembre 2019); Number Resource Organization, annuncio dell'esaurimento del pool centrale della IANA (3 febbraio 2011).
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.3.

Lo Studio Ferri è inventato.

---

[← Lezione 13 · IPv4: indirizzo, maschera e gateway](L13_ipv4.md) · [Indice](../README.md#indice) · [Lezione 15 · Subnetting 1: trovare rete, broadcast e host →](L15_subnetting_1.md)
