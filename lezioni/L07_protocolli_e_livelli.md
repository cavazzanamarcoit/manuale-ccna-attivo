<a id="l07"></a>
# Lezione 7 · Regole condivise: protocolli e livelli

*Parte II · Come viaggiano i messaggi*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza. La pausa naturale è dopo il paragrafo 7.5. |
| **Ti serve** | Quaderno; per l'attività 7.8, Packet Tracer e il file `L02_primo_lab.pkt` di L02. |
| **Prima di questa lezione** | [L03 Che cos'è una rete](L03_che_cos_e_una_rete.md): host, apparati di rete, pacchetti con mittente e destinatario. |
| **Esame CCNA v2.0** | Nessun obiettivo esplicito, ma il programma dà per scontato questo vocabolario: «livello 2», «livello 3», «frame», «pacchetto» compaiono ovunque. |

**Alla fine di questa lezione saprai:**

1. spiegare che cos'è un **protocollo** e perché le regole devono essere standard;
2. elencare i livelli del modello **TCP/IP** e del modello **OSI**, con il compito di ciascuno;
3. spiegare l'**incapsulamento**: ogni livello aggiunge la sua «busta»;
4. usare i nomi giusti: **bit**, **frame**, **pacchetto**, **segmento**;
5. collocare un'informazione (un indirizzo, un cavo, un sito) nel livello giusto.

---

<a id="l07_1"></a>
## 7.1 Il problema di oggi: la lettera dentro la busta dentro il pacco

Marta ordina un ricambio sul sito del fornitore. Fra il suo PC e il server del fornitore ci sono la scatoletta del provider, decine di router di aziende diverse, cavi di rame, fibre ottiche, forse un tratto via radio. Apparecchi di cento marche diverse, che nessuno ha messo d'accordo fra loro uno per uno.

Eppure l'ordine arriva, intatto, in un secondo. Come è possibile?

Pensa a un ordine spedito per posta, all'antica. Marta scrive la **lettera** con l'elenco dei pezzi. La mette in una **busta** con il nome dell'ufficio acquisti. Il corriere infila la busta in un **pacco** con l'indirizzo del magazzino del fornitore. Il pacco viaggia su un **furgone** fino allo smistamento, poi su un altro furgone, poi su un altro ancora. Nessun autista legge la lettera, e la lettera non sa nulla dei furgoni. Ognuno fa il suo pezzo di lavoro e si fida degli altri.

Le reti funzionano esattamente così. Oggi vediamo come.

<a id="l07_p"></a>
### Prova a indovinare

<a id="p-l07-01"></a>
**Prova a indovinare · P-L07-01** · *previsione*

Il preventivo di Marta attraversa un router del provider. Che cosa legge il router?

- **A.** Solo le informazioni sull'indirizzo che gli servono per scegliere la strada.
- **B.** Tutto il preventivo, per controllare che sia corretto.
- **C.** Tutto, e lo traduce nel formato della rete successiva.
- **D.** Niente: lo inoltra a caso, e prima o poi arriva.

<a id="p-l07-02"></a>
**Prova a indovinare · P-L07-02** · *previsione*

Le regole delle reti sono organizzate a **livelli**, uno sopra l'altro. Qual è il vantaggio principale?

- **A.** I messaggi viaggiano più veloci.
- **B.** Così i messaggi sono cifrati e nessuno li può leggere.
- **C.** È un obbligo di legge.
- **D.** Si può cambiare un livello, per esempio passare dal cavo al Wi-Fi, senza cambiare tutti gli altri.

Le risposte arriveranno nei paragrafi 7.3 e 7.7.

<a id="l07_r"></a>
### Cosa ti serve già sapere

<a id="r-l07-01"></a>
**Controllo lampo · R-L07-01**

In L03 hai visto quattro ingredienti di una rete. Qual è quello di cui parliamo oggi?

<details>
<summary>Riscontro</summary>

Le **regole**, cioè i **protocolli**. Gli altri tre sono dispositivi, collegamenti e messaggi. Se non te lo ricordavi, rileggi [3.2 in L03](L03_che_cos_e_una_rete.md#l03_2).

</details>

<a id="r-l07-02"></a>
**Controllo lampo · R-L07-02**

Che differenza c'è fra un host e un apparato di rete?

<details>
<summary>Riscontro</summary>

L'**host** usa la rete: è mittente o destinatario. L'**apparato di rete** (switch, router) la fa funzionare: inoltra i messaggi degli altri. Oggi scoprirai che i due tipi di dispositivi «guardano» livelli diversi del messaggio. Rileggi [3.3 in L03](L03_che_cos_e_una_rete.md#l03_3).

</details>

---

<a id="l07_2"></a>
## 7.2 Protocolli: accordi scritti

Un **protocollo** è un insieme di regole scritte su come due dispositivi si scambiano un certo tipo di messaggi: in che formato, in che ordine, che cosa fare se qualcosa va storto. Per esempio, il protocollo che il browser usa per chiedere una pagina web stabilisce come si scrive la richiesta, come si scrive la risposta, che cosa vuol dire «pagina non trovata».

Perché funzioni con apparecchi di cento marche, le regole devono essere **standard**: pubbliche, scritte da organizzazioni riconosciute, uguali per tutti. Ne incontrerai soprattutto due.

| Organizzazione | Che cosa standardizza | Come si chiamano i documenti |
| --- | --- | --- |
| **IETF** (*Internet Engineering Task Force*) | I protocolli di Internet: IP, TCP, UDP, DNS, HTTP… | **RFC** (*Request for Comments*), numerati: RFC 791 è IP |
| **IEEE** (*Institute of Electrical and Electronics Engineers*) | Le reti locali: Ethernet (802.3), Wi-Fi (802.11) | Standard numerati: IEEE 802.3 |

Hai già incontrato qualche RFC nelle fonti in fondo alle lezioni: ora sai che cosa sono.

> **Nel mondo reale.** Accanto agli standard esistono protocolli **proprietari**, inventati da un'azienda per i suoi prodotti. Cisco ne ha diversi, e alcuni sono nel programma d'esame, come CDP (L33). Funzionano bene fra apparati Cisco, ma con altri marchi si usa l'equivalente standard: per CDP è LLDP.

<a id="q-l07-01"></a>
**Ferma e prova · Q-L07-01** · *scelta singola*

Perché il PC di Marta, di una marca, riesce a comunicare con il server del fornitore, di tutt'altra marca?

- **A.** Perché entrambi seguono gli stessi protocolli standard, pubblici.
- **B.** Perché i produttori si mettono d'accordo ogni volta che esce un modello nuovo.
- **C.** Perché il provider traduce i messaggi da una marca all'altra.
- **D.** Perché su Internet si usano solo apparati Cisco.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto.
- **B.** Sarebbe impossibile: le marche sono migliaia. Ci si mette d'accordo una volta sola, nello standard.
- **C.** Il provider non traduce: inoltra messaggi che seguono già le stesse regole.
- **D.** Cisco è diffusa, ma Internet è fatta di apparati di moltissime marche, proprio grazie agli standard.

</details>

---

<a id="l07_3"></a>
## 7.3 L'idea dei livelli

Spedire un messaggio da un PC a un server dall'altra parte del mondo è un problema enorme. Il trucco è **spezzarlo** in problemi più piccoli, ciascuno affidato a un **livello** (in inglese *layer*, a volte tradotto «strato»):

- c'è chi si occupa di trasformare i bit in segnali sul cavo;
- chi di consegnare il messaggio all'apparecchio vicino, nella stessa rete;
- chi di trovare la strada fra reti diverse;
- chi di consegnarlo al **programma** giusto dentro il computer, e di recuperare i pezzi persi;
- chi, infine, del contenuto vero e proprio: la pagina web, l'e-mail, l'ordine.

Ogni livello **offre un servizio** a quello sopra e **usa il servizio** di quello sotto. E soprattutto: ognuno si fida degli altri senza sapere come lavorano. Il livello che trova la strada fra le reti non sa se sotto c'è un cavo o il Wi-Fi.

Ecco la risposta a **P-L07-02**: è la **D**. Se sposti un portatile dal cavo al Wi-Fi, il browser, il gestionale e il modo in cui si scrivono gli indirizzi IP non cambiano: cambia solo la parte più bassa, quella che porta i bit fino all'apparato vicino. I livelli non rendono i messaggi più veloci (**A**), né li cifrano (**B**): la cifratura è un servizio che qualche livello *può* offrire, non un effetto dei livelli in sé. E nessuna legge li impone (**C**): è una scelta di progetto, che si è dimostrata vincente.

---

<a id="l07_4"></a>
## 7.4 Il modello TCP/IP

Le reti che usiamo tutti i giorni seguono il **modello TCP/IP**, che prende il nome dai suoi due protocolli più famosi. In questo libro lo descriviamo con **cinque livelli**, come fa la guida ufficiale all'esame di Cisco Press; altri materiali Cisco ne usano quattro (vedi la nota qui sotto).

<a id="t-l07-01"></a>
**Tabella 7.1 · T-L07-01** · i cinque livelli del modello TCP/IP

| N. | Livello | Che cosa fa | Esempi di protocolli | Apparato tipico | Nel paragone della posta |
| --- | --- | --- | --- | --- | --- |
| 5 | **Applicazione** | Il contenuto e il «dialogo» fra programmi | HTTP (web), DNS (nomi), SMTP (e-mail) | — (gli host) | La lettera con l'ordine |
| 4 | **Trasporto** | Consegna al **programma** giusto; con TCP, recupera anche i pezzi persi | TCP, UDP | — (gli host) | La busta «all'attenzione dell'ufficio acquisti» |
| 3 | **Rete** | Indirizzi **IP** e strada **fra reti** diverse | IP (IPv4, IPv6) | **Router** | Il pacco con l'indirizzo del magazzino |
| 2 | **Collegamento dati** | Consegna al vicino, **nello stesso tratto** di rete; indirizzi **MAC** | Ethernet, Wi-Fi | **Switch**, access point | L'etichetta del furgone per una sola tappa |
| 1 | **Fisico** | I bit come segnali: tensioni, luce, onde radio | Le parti «fisiche» di Ethernet e Wi-Fi | Cavi, connettori, fibre | La strada su cui corre il furgone |

Leggila dal basso verso l'alto: i livelli bassi sono vicini al cavo, quelli alti vicini all'utente. Due cose da notare:

- gli **indirizzi** sono due, a due livelli diversi: il **MAC** (L05) al livello 2, per la consegna nel tratto locale; l'**IP** (L02, L04) al livello 3, per la strada fra reti. Perché servano tutti e due lo capirai pienamente in L20;
- gli apparati che conosci da L03 hanno un livello «di casa»: lo **switch** lavora al **2**, il **router** al **3**. Per questo i tecnici dicono «apparato di livello 2» o «di livello 3».

> **Sotto il cofano · Quattro o cinque?** Il documento originale (RFC 1122) descrive il modello TCP/IP con **quattro** livelli: i livelli fisico e collegamento dati sono uniti in un unico livello «di accesso alla rete» (*link*). Molti libri li tengono separati, come facciamo noi, perché aiuta a ragionare: un cavo rotto e un indirizzo MAC sbagliato sono problemi molto diversi. Se studi anche con i corsi Cisco NetAcad troverai la versione a quattro livelli, con questi nomi: *Application* (applicazione), *Transport* (trasporto), *Internet* (la nostra «rete») e *Network Access* (collegamento dati più fisico).

---

<a id="l07_5"></a>
## 7.5 Il modello OSI

Esiste un secondo modello, nato qualche anno dopo i primi lavori su TCP/IP e mai diventato davvero una rete di uso comune: il **modello OSI** (*Open Systems Interconnection*), con **sette** livelli. Perché studiarlo, allora? Perché il suo **vocabolario** ha vinto: quando un tecnico dice «è un problema di livello 1» o «uno switch di livello 3», usa la numerazione OSI.

<a id="f-l07-01"></a>
**Figura 7.1**

![Il modello OSI con sette livelli accanto al modello TCP/IP con cinque. Fisico, collegamento dati, rete e trasporto corrispondono uno a uno; sessione, presentazione e applicazione dell'OSI formano il solo livello applicazione del TCP/IP.](../figure/L07/F-L07-01.svg)

I sette livelli OSI accanto ai cinque del modello TCP/IP: i livelli 5, 6 e 7 dell'OSI corrispondono al solo livello applicazione del TCP/IP.

| OSI | Nome | Che cosa fa | In TCP/IP |
| --- | --- | --- | --- |
| 7 | Applicazione | Servizi per i programmi | Applicazione |
| 6 | Presentazione | Formato dei dati, codifica, cifratura | Applicazione |
| 5 | Sessione | Apertura e chiusura dei «dialoghi» | Applicazione |
| 4 | Trasporto | Come in TCP/IP | Trasporto |
| 3 | Rete | Come in TCP/IP | Rete |
| 2 | Collegamento dati | Come in TCP/IP | Collegamento dati |
| 1 | Fisico | Come in TCP/IP | Fisico |

Per ricordare l'ordine dal basso: «**F**ra **C**ento **R**agazzi, **T**re **S**anno **P**arlare **A**rabo» (Fisico, Collegamento, Rete, Trasporto, Sessione, Presentazione, Applicazione).

> **Errore tipico · Mescolare le numerazioni.** «Livello 4» vuol dire **trasporto** in entrambi i modelli, ma «livello 5» nell'OSI è la sessione, mentre nel nostro TCP/IP è l'applicazione. Regola pratica: quando senti un **numero**, pensa all'OSI. Così parlano i tecnici e così ragiona l'esame.

<a id="q-l07-02"></a>
**Ferma e prova · Q-L07-02** · *scelta singola*

Un collega dice: «È un problema di livello 3». Di che cosa sta probabilmente parlando?

- **A.** Di un cavo danneggiato.
- **B.** Di un indirizzo MAC.
- **C.** Di un programma che non si apre.
- **D.** Di indirizzi IP o della strada fra reti.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il cavo è il livello **1**.
- **B.** Il MAC è al livello **2**.
- **C.** Il programma è al livello applicazione, il 7 dell'OSI.
- **D.** Giusto: il livello 3 è la rete, con gli indirizzi IP e i router.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a scrivere a memoria i sette livelli OSI dal basso, con un esempio per ciascuno dei primi quattro.

---

<a id="l07_6"></a>
## 7.6 Incapsulamento: buste dentro buste

Ora mettiamo in movimento i livelli. Quando Marta invia l'ordine, il messaggio **scende** i livelli del suo PC, dall'alto verso il basso. Ogni livello prende ciò che riceve da sopra, **senza aprirlo**, e ci aggiunge davanti la sua **intestazione** (in inglese *header*): le informazioni che servono a lui. È come infilare la lettera in una busta, la busta in un pacco, e scrivere su ogni involucro solo ciò che serve a chi lo maneggerà. Questo processo si chiama **incapsulamento**.

All'arrivo, sul server, il messaggio **risale** i livelli: ognuno legge la sua intestazione, la toglie e passa il resto al livello sopra. Si chiama **decapsulamento**.

Il pacchetto con tutte le sue buste ha un nome diverso a ogni livello. In generale si chiama **PDU** (*Protocol Data Unit*, unità di dati del protocollo).

<a id="t-l07-02"></a>
**Tabella 7.2 · T-L07-02** · i nomi delle PDU

| Livello | Che cosa aggiunge | Nome della PDU |
| --- | --- | --- |
| Applicazione | — (è il contenuto) | **dati** |
| Trasporto | intestazione TCP o UDP (con le **porte**, che indicano il programma) | **segmento** (con UDP si dice anche *datagramma*) |
| Rete | intestazione IP (con gli indirizzi **IP**) | **pacchetto** |
| Collegamento dati | intestazione Ethernet (con gli indirizzi **MAC**) **e** una coda di controllo in fondo | **frame** |
| Fisico | — trasforma tutto in segnali | **bit** |

Di norma il livello di collegamento dati è l'unico che aggiunge qualcosa anche **in fondo**: un piccolo campo di controllo che permette di scoprire se il frame si è rovinato per strada. Lo vedrai in L11. Finora abbiamo usato «pacchetto» in senso generico, come in L03: da qui in poi, quando la precisione conta, useremo il nome giusto.

<a id="es-l07-01"></a>
**Esempio svolto · ES-L07-01** · l'ordine di Marta, livello per livello

1. **Applicazione.** Il browser scrive la richiesta: «invia l'ordine: 2 filtri olio, 1 cinghia». Questi sono i **dati**.
2. **Trasporto.** TCP aggiunge la sua intestazione: fra le altre cose, il numero di **porta** del servizio web sul server e un numero d'ordine per ricomporre i pezzi. Ora è un **segmento**.
3. **Rete.** IP aggiunge l'indirizzo IP del PC di Marta (mittente) e quello del server del fornitore (destinatario). Ora è un **pacchetto**.
4. **Collegamento dati.** Ethernet aggiunge il MAC della scheda di rete di Marta e il MAC del **prossimo apparato** sulla strada (la scatoletta del provider: il server è lontano), più la coda di controllo. Ora è un **frame**.
5. **Fisico.** La scheda di rete trasforma il frame in **bit**, cioè in segnali elettrici sul cavo.

**Che cosa notare:** il MAC di destinazione al punto 4 **non** è quello del server, ma quello del primo apparato della strada. Il livello 2 si occupa di un tratto per volta; il viaggio completo lo organizza il livello 3.

<a id="f-l07-02"></a>
**Figura 7.2**

![I dati dell'ordine scendono i livelli del PC: il trasporto aggiunge l'intestazione TCP formando un segmento, la rete l'intestazione IP formando un pacchetto, il collegamento dati l'intestazione Ethernet e la coda di controllo formando un frame, il fisico lo trasmette come bit. Sul server il processo si inverte.](../figure/L07/F-L07-02.svg)

Scendendo i livelli, ogni livello aggiunge la sua intestazione; salendo, ogni livello toglie la sua.

<a id="q-l07-03"></a>
**Ferma e prova · Q-L07-03** · *scelta singola*

Come si chiama la PDU del livello di collegamento dati, quella che contiene gli indirizzi MAC?

- **A.** Segmento
- **B.** Pacchetto
- **C.** Frame
- **D.** Bit

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Il segmento è al livello di trasporto.
- **B.** Il pacchetto è al livello di rete, con gli indirizzi IP.
- **C.** Giusto: il frame, con i MAC in testa e la coda di controllo in fondo.
- **D.** I bit sono ciò che viaggia al livello fisico.

Per ricordarli dall'alto: **dati, segmento, pacchetto, frame, bit**. Qualcuno usa «**D**omani **S**i **P**arte **F**inalmente **B**asta» o inventa la sua frase: la migliore è quella che ti ricordi.

</details>

---

<a id="l07_7"></a>
## 7.7 Chi guarda che cosa

Ora possiamo rispondere a **P-L07-01**: è la **A**. Ogni apparato apre solo le buste che gli servono.

- Lo **switch** legge l'intestazione del **frame** (livello 2): gli basta il MAC di destinazione per decidere su quale porta mandarlo. Non apre il pacchetto.
- Il **router** apre il frame, legge l'intestazione del **pacchetto** (livello 3), sceglie la strada in base all'IP di destinazione e poi **chiude il pacchetto in un frame nuovo**, adatto al tratto successivo. Per scegliere la strada non gli servono né il segmento né i dati. (Più avanti vedrai due funzioni, il NAT in L45 e le ACL estese in L56, con cui un router può guardare anche le porte.)
- Solo l'**host** di destinazione risale tutti i livelli fino al contenuto.

Il router non controlla il preventivo (**B**): non è affar suo. Non lo «traduce» (**C**): cambia solo la busta esterna, il frame, per il tratto successivo, ma il pacchetto IP viaggia sostanzialmente intatto da un capo all'altro (con qualche eccezione, come il NAT di L45, che cambia un indirizzo). E non inoltra a caso (**D**): sceglie la strada in base all'indirizzo, come vedrai nella Parte V.

<a id="f-l07-03"></a>
**Figura 7.3**

![Un frame attraversa uno switch, che legge solo l'intestazione di livello 2, e un router, che toglie il frame, legge l'indirizzo IP del pacchetto e lo racchiude in un nuovo frame per il tratto successivo.](../figure/L07/F-L07-03.svg)

Lungo il percorso lo switch guarda solo il frame, il router apre il frame, legge il pacchetto e lo rimette in un frame nuovo.

<a id="cg-l07-01"></a>
**Caso guidato · CG-L07-01** · a che livello sta?

Completa con il numero del livello OSI.

| Informazione | Livello |
| --- | --- |
| Il cavo di rete del PC è staccato | 1 |
| L'indirizzo IP `192.168.10.20` | **____** |
| Il MAC `A4:5E:60:0B:3C:9F` della stampante | **____** |
| La porta del servizio web sul server | **____** |
| Il testo della pagina del fornitore | **____** |
| Il segnale del Wi-Fi è debolissimo | **____** |

<details>
<summary>Riscontro</summary>

| Informazione | Livello |
| --- | --- |
| Il cavo di rete del PC è staccato | 1 |
| L'indirizzo IP `192.168.10.20` | **3** |
| Il MAC della stampante | **2** |
| La porta del servizio web | **4** |
| Il testo della pagina | **7** |
| Il segnale del Wi-Fi è debolissimo | **1** |

L'ultima è un piccolo tranello: il Wi-Fi è uno standard dei livelli 1 e 2, ma la **potenza del segnale** è una questione fisica, quindi livello 1. Se hai scritto 2 hai ragionato su «Wi-Fi», non su «segnale»: va bene come ragionamento, ma guarda sempre di che cosa parla davvero il problema.

</details>

<a id="ct-l07-01"></a>
**Caso tuo · CT-L07-01** · dal basso verso l'alto

La stampante dell'officina, collegata con il Wi-Fi, ogni tanto non stampa. Un tecnico esperto ragiona **per livelli, dal basso verso l'alto**: prima verifica il livello 1, poi il 2, poi il 3, e così via. Per ognuno dei primi tre livelli, scrivi una domanda che il tecnico potrebbe farsi e un controllo che potrebbe fare con ciò che sai finora.

<details>
<summary>Soluzione</summary>

Una risposta possibile:

- **Livello 1 (fisico):** «Il segnale Wi-Fi arriva bene fino alla stampante?» Controllo: guardare l'indicatore del segnale sul pannello della stampante; avvicinarla al modem-router e vedere se il problema sparisce.
- **Livello 2 (collegamento dati):** «La stampante è davvero collegata alla rete Wi-Fi giusta?» Controllo: nel menu della stampante, verificare il nome della rete e lo stato «connessa».
- **Livello 3 (rete):** «La stampante ha un indirizzo IP, e il PC la raggiunge?» Controllo: leggere l'indirizzo IP sul pannello della stampante e fare `ping` a quell'indirizzo dal PC di Marta (L02).

Ogni domanda che riguardi il livello giusto va bene. Il metodo «dal basso» ha una logica: se il livello 1 non funziona, è inutile controllare gli indirizzi. Lo riprenderai, completo, in L65.

</details>

---

<a id="l07_8"></a>
## 7.8 Guarda i livelli in Packet Tracer

<a id="a-l07-01"></a>
**Attività · A-L07-01** · aprire le buste

1. Apri in Packet Tracer il file `L02_primo_lab.pkt` (se non l'hai salvato, ricostruisci in pochi minuti la rete di L02: due o tre PC e uno switch).
2. Passa in **Simulation** e, con *Edit Filters*, lascia visibile solo **ICMP**.
3. Lancia `ping 192.168.1.11` dal Command Prompt di PC0, **senza** avanzare: la busta resta ferma su PC0.
4. Clicca sulla busta ferma su PC0 (se è già partita, o se vedi solo una busta ARP, clicca la prima riga ICMP nella lista degli eventi). Si apre una finestra con la scheda **OSI Model**: guarda la colonna dei livelli in uscita (*Out Layers*), con quelli usati evidenziati.
5. Fai avanzare la busta fino allo switch e clicca di nuovo. Annota sul quaderno: **fino a quale livello arriva lo switch?**

<details>
<summary>Che cosa aspettarsi</summary>

Su PC0 dovresti vedere attivi i livelli 3, 2 e 1: ping usa un protocollo che sta al livello di rete (ICMP, L21), quindi i livelli superiori non c'entrano. Sullo switch dovresti vedere solo i livelli **2 e 1**: legge il frame e lo inoltra, senza aprire il pacchetto. Proprio come in 7.7. Se su PC0 il livello 1 non è attivo, probabilmente il PC sta ancora cercando il MAC di PC1 con ARP (L20) e il ping deve aspettare: lascia finire il ping, rilancialo e guarda la nuova busta.

I nomi delle schede possono cambiare leggermente fra le versioni di Packet Tracer; cerca quella che mostra i livelli numerati.

</details>

---

<a id="l07_9"></a>
## 7.9 Spiegalo con parole tue

<a id="e-l07-01"></a>
**Spiegalo con parole tue · E-L07-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe e usando il paragone della posta, perché il suo ordine arriva al fornitore anche se passa da apparati di tante marche diverse. Usa le parole protocollo, livello, incapsulamento, router.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che tutti seguono gli stessi **protocolli** standard;
- spiega che ogni **livello** fa un lavoro diverso e si fida degli altri;
- descrive l'**incapsulamento** come buste dentro buste;
- dice che il **router** guarda solo l'indirizzo che gli serve, non il contenuto.

**Esempio:** «È come una spedizione: tu scrivi l'ordine, lo metti in una busta, il corriere la mette in un pacco con l'indirizzo. In rete ogni livello aggiunge la sua busta: questo è l'incapsulamento. Lungo la strada i router di mille marche diverse leggono solo l'indirizzo sul pacco e lo passano avanti, senza aprire la tua lettera. Funziona perché tutti seguono gli stessi protocolli, regole scritte e pubbliche.»

</details>

---

<a id="l07_r2"></a>
## Riepilogo

- Un **protocollo** è un insieme di regole scritte per scambiarsi messaggi. Gli **standard** (RFC dell'IETF, IEEE 802) permettono a marche diverse di capirsi.
- Le regole sono organizzate in **livelli**: ognuno offre un servizio a quello sopra e usa quello sotto. Si può cambiare un livello senza toccare gli altri.
- **TCP/IP** (5 livelli in questo libro): fisico, collegamento dati, rete, trasporto, applicazione.
- **OSI** (7 livelli): fisico, collegamento dati, rete, trasporto, sessione, presentazione, applicazione. Quando senti un **numero** di livello, pensa all'OSI.
- Due indirizzi: **MAC** al livello 2 (un tratto), **IP** al livello 3 (tutto il viaggio).
- **Incapsulamento:** scendendo, ogni livello aggiunge un'intestazione; **decapsulamento:** salendo, ognuno toglie la sua.
- PDU dall'alto: **dati, segmento, pacchetto, frame, bit**. Il frame ha anche una coda di controllo.
- Lo **switch** guarda il frame (livello 2); il **router** guarda il pacchetto (livello 3) e lo mette in un frame nuovo; solo l'host di destinazione arriva al contenuto.

---

<a id="l07_v"></a>
## 7.10 Verifica della lezione

Dieci domande; le ultime tre ripassano L04, L05 e L06. Annota la sicurezza, poi controlla nel paragrafo 7.11.

<a id="v-l07-01"></a>
### V-L07-01 · riordino

Metti in ordine dal livello 1 al livello 7 del modello OSI.

- **A.** Trasporto
- **B.** Fisico
- **C.** Applicazione
- **D.** Rete
- **E.** Sessione
- **F.** Collegamento dati

*(La Presentazione, livello 6, è già al suo posto fra la Sessione e l'Applicazione.)*

<a id="v-l07-02"></a>
### V-L07-02 · abbinamento

Abbina ogni PDU al suo livello.

| PDU | Livello |
| --- | --- |
| 1. Frame | a. Rete |
| 2. Pacchetto | b. Trasporto |
| 3. Segmento | c. Fisico |
| 4. Bit | d. Collegamento dati |

<a id="v-l07-03"></a>
### V-L07-03 · scelta singola

Quale organizzazione pubblica gli RFC, come quello che descrive IP?

- **A.** IEEE
- **B.** IETF
- **C.** Cisco
- **D.** Il provider di ciascun paese

<a id="v-l07-04"></a>
### V-L07-04 · vero o falso, con motivazione

«Un router, per inoltrare un pacchetto, deve leggerne il contenuto applicativo, per esempio il testo dell'e-mail.»

<a id="v-l07-05"></a>
### V-L07-05 · trova l'errore

Uno studente scrive: «Nell'incapsulamento, il livello di rete aggiunge gli indirizzi MAC e il livello di collegamento dati aggiunge gli indirizzi IP». Correggi.

<a id="v-l07-06"></a>
### V-L07-06 · scenario

Un utente dice: «Da stamattina nessun sito si apre, e la spia del cavo di rete è spenta». Da quale livello OSI cominci, e perché?

<a id="v-l07-07"></a>
### V-L07-07 · risposta aperta

Nell'esempio ES-L07-01, perché il MAC di destinazione del frame che esce dal PC di Marta non è quello del server del fornitore?

<a id="v-l07-08"></a>
### V-L07-08 · ripasso L06 · calcolo

Un collegamento è da 1 Gbit/s. Quanti secondi servono, idealmente, per trasferire un file da 250 MB?

<a id="v-l07-09"></a>
### V-L07-09 · ripasso L05 · scelta singola

Quanti bit contiene un indirizzo MAC?

- **A.** 12
- **B.** 32
- **C.** 48
- **D.** 128

<a id="v-l07-10"></a>
### V-L07-10 · ripasso L04 · calcolo

Scrivi in binario a 8 bit il numero **20**.

---

<a id="l07_s"></a>
## 7.11 Soluzioni ragionate

<a id="s-v-l07-01"></a>
### Soluzione V-L07-01

**Ordine corretto: B, F, D, A, E, C** (Fisico, Collegamento dati, Rete, Trasporto, Sessione, [Presentazione], Applicazione). Con la frase: «Fra Cento Ragazzi, Tre Sanno Parlare Arabo».

<a id="s-v-l07-02"></a>
### Soluzione V-L07-02

**1–d, 2–a, 3–b, 4–c.**

<a id="s-v-l07-03"></a>
### Soluzione V-L07-03

**Risposta corretta: B.**

- **A.** L'IEEE scrive gli standard delle reti locali (802.3, 802.11), non gli RFC.
- **B.** Corretta.
- **C.** Cisco scrive la documentazione dei suoi prodotti e alcuni protocolli proprietari; molti suoi ingegneri partecipano all'IETF, ma gli RFC sono dell'IETF.
- **D.** I provider applicano gli standard, non li scrivono.

<a id="s-v-l07-04"></a>
### Soluzione V-L07-04

**Falso.** Il router legge l'intestazione del **pacchetto** (livello 3), in particolare l'IP di destinazione, e non apre le buste interne. Il contenuto applicativo lo legge solo l'host di destinazione. (Esistono funzioni e apparati, come il NAT di L45, le ACL estese di L56 e certi firewall, che possono guardare anche più in profondità; ma non è ciò che serve a un router per inoltrare.)

<a id="s-v-l07-05"></a>
### Soluzione V-L07-05

Lo studente ha invertito i due livelli: è il livello di **rete** ad aggiungere gli indirizzi **IP**, e il livello di **collegamento dati** ad aggiungere gli indirizzi **MAC** (più la coda di controllo).

<a id="s-v-l07-06"></a>
### Soluzione V-L07-06

Dal **livello 1**, il fisico. La spia del cavo spenta suggerisce che non c'è collegamento fisico: cavo staccato o rotto, porta spenta. Finché il livello 1 non funziona, controllare indirizzi o siti è inutile. È il metodo «dal basso verso l'alto» di CT-L07-01.

<a id="s-v-l07-07"></a>
### Soluzione V-L07-07

Perché il livello 2 si occupa di **un solo tratto**, quello fino al prossimo apparato. Il server è in un'altra rete, lontana: il frame deve arrivare al primo apparato sulla strada, la scatoletta del provider, che fa da router. Il viaggio completo fino al server lo garantisce l'indirizzo **IP**, al livello 3. A ogni router il pacchetto viene messo in un frame nuovo, con nuovi MAC.

<a id="s-v-l07-08"></a>
### Soluzione V-L07-08

**2 secondi.** 250 MB × 8 = 2.000 Mbit; 1 Gbit/s = 1.000 Mbit/s; 2.000 : 1.000 = 2 s. Se ti sei bloccato, rileggi [6.6 in L06](L06_velocita_e_misure.md#l06_6).

<a id="s-v-l07-09"></a>
### Soluzione V-L07-09

**Risposta corretta: C.**

- **A.** 12 sono le **cifre esadecimali**.
- **B.** 32 sono i bit di un indirizzo IPv4.
- **C.** Corretta: 48 bit, 6 byte.
- **D.** 128 sono i bit di un indirizzo IPv6.

Rileggi [5.7 in L05](L05_esadecimale.md#l05_7).

<a id="s-v-l07-10"></a>
### Soluzione V-L07-10

**`00010100`** = 16 + 4. Rileggi il [metodo delle sottrazioni in L04](L04_bit_byte_binario.md#l04_4).

---

<a id="l07_k"></a>
## 7.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L07-01 | Che cos'è un protocollo? | Un insieme di regole scritte su come scambiarsi un tipo di messaggi |
| K-L07-02 | Chi scrive gli RFC? E gli standard 802? | IETF; IEEE |
| K-L07-03 | I cinque livelli TCP/IP di questo libro, dal basso? | Fisico, collegamento dati, rete, trasporto, applicazione |
| K-L07-04 | I sette livelli OSI dal basso? | Fisico, collegamento dati, rete, trasporto, sessione, presentazione, applicazione |
| K-L07-05 | Che cos'è l'incapsulamento? | Scendendo i livelli, ognuno aggiunge la sua intestazione |
| K-L07-06 | Le PDU dall'alto? | Dati, segmento, pacchetto, frame, bit |
| K-L07-07 | A che livello lavora lo switch? E il router? | Switch: 2 (MAC, frame). Router: 3 (IP, pacchetto) |
| K-L07-08 | Che cosa fa un router con il frame che riceve? | Lo apre, legge il pacchetto, lo rimette in un frame nuovo per il tratto successivo |

---

<a id="l07_f"></a>
## Fonti della lezione

- R. Braden (a cura di), *Requirements for Internet Hosts — Communication Layers*, RFC 1122, 1989: il modello TCP/IP a quattro livelli.
- ISO/IEC 7498-1:1994, *Open Systems Interconnection — Basic Reference Model*: i sette livelli OSI.
- J. Postel (a cura di), *Internet Protocol*, RFC 791, 1981.
- W. Odom, *CCNA 200-301 Official Cert Guide, Volume 1*, Cisco Press, 2ª ed., 2024: modello TCP/IP a cinque livelli e nomi delle PDU. La 2ª edizione segue l'esame v1.1; la 3ª è annunciata per la fine di dicembre 2026.
- Cisco Press, *Network Communication Models*, <https://www.ciscopress.com/articles/article.asp?p=3192417&seqNum=6>: modello TCP/IP a quattro livelli, con i nomi inglesi (consultata il 22/12/2026).
- Cisco, programma ufficiale dell'esame 200-301 v2.0.

I nomi delle schede di Packet Tracer possono variare fra le versioni.

---

[← Lezione 6 · Velocità e misure](L06_velocita_e_misure.md) · [Indice](../README.md#indice) · [Lezione 8 · Dispositivi e topologie →](L08_dispositivi_e_topologie.md)
