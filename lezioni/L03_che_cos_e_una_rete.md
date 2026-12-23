<a id="l03"></a>
# Lezione 3 · Che cos'è una rete

*Parte I · Il linguaggio delle macchine*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza. Se ti serve una pausa, il punto giusto è dopo il paragrafo 3.4. |
| **Ti serve** | Il quaderno di bordo. Per l'attività 3.7, qualche minuto in giro per casa a contare dispositivi. |
| **Prima di questa lezione** | [L01 Come usare questo libro](L01_come_usare_il_libro.md). Aiuta, ma non è indispensabile, aver provato `ping` in [L02](L02_il_tuo_laboratorio.md). |
| **Esame CCNA v2.0** | Nessun obiettivo diretto: è il vocabolario di base che userai in tutti i domini. |

**Alla fine di questa lezione saprai:**

1. dire che cos'è una rete e quali sono i suoi quattro ingredienti;
2. distinguere un **host** da un apparato di rete, e un **client** da un **server**;
3. spiegare che cosa viaggia in una rete: **messaggi** divisi in pezzi, ciascuno con mittente e destinatario;
4. distinguere **LAN**, **WAN** e **Internet**, con un esempio tuo;
5. collocare un problema di rete «vicino» o «lontano», primo passo di ogni diagnosi.

---

<a id="l03_1"></a>
## 3.1 Il problema di oggi: la stampa del preventivo

Lunedì mattina Marta apre l'officina, accende il computer e manda in stampa il preventivo per un cliente. La stampante, dall'altra parte della stanza, si sveglia e comincia a lavorare.

Sembra una cosa da niente. Ma pensaci un momento. Come ha fatto il computer a «trovare» proprio quella stampante, e non il PC della collega? Che lingua hanno parlato? E se la stampante fosse stata in un'altra sede, a venti chilometri, sarebbe cambiato qualcosa?

Ricordi i tre problemi che Marta ti ha raccontato in L01? Il preventivo che a volte non si stampa, il gestionale lento, la videochiamata che si blocca. Prima di cercare le cause, ti serve un vocabolario per descriverli. È quello che costruiamo oggi.

<a id="l03_p"></a>
### Prova a indovinare

<a id="p-l03-01"></a>
**Prova a indovinare · P-L03-01** · *previsione*

Marta manda in stampa il preventivo. Il PC e la stampante sono collegati alla rete dell'ufficio, uno con il cavo e l'altra con il Wi-Fi. Che strada fa il messaggio?

- **A.** Va direttamente dal PC alla stampante, senza passare da altri apparati.
- **B.** Esce su Internet, arriva a un server e torna indietro fino alla stampante.
- **C.** Passa da un apparato dell'ufficio che collega i dispositivi fra loro.
- **D.** Non viaggia: è la stampante che legge periodicamente il disco del PC.

<a id="p-l03-02"></a>
**Prova a indovinare · P-L03-02** · *previsione*

Che cos'è Internet?

- **A.** Un enorme computer centrale, gestito da poche grandi aziende.
- **B.** Una rete di reti: tante reti di proprietari diversi, collegate fra loro.
- **C.** Il segnale Wi-Fi che arriva dal modem.
- **D.** Il programma con cui si aprono i siti, come Chrome o Firefox.

Le risposte arriveranno nei paragrafi 3.5 e 3.6.

<a id="l03_r"></a>
### Cosa ti serve già sapere

<a id="r-l03-01"></a>
**Controllo lampo · R-L03-01**

In L02 hai letto il tuo indirizzo IP. A che cosa serve, in parole semplici?

<details>
<summary>Riscontro</summary>

È come un **numero civico**: permette agli altri dispositivi di trovare il tuo nella rete. Se non lo ricordavi va bene: in questa lezione lo riprendiamo. Se non hai ancora fatto L02, leggi [2.4](L02_il_tuo_laboratorio.md#l02_4).

</details>

<a id="r-l03-02"></a>
**Controllo lampo · R-L03-02**

Prima di guardare un riscontro, hai scritto la tua risposta e quanto eri sicuro?

<details>
<summary>Riscontro</summary>

Se sì, bene. Se no, fallo da adesso: è l'abitudine più importante del libro. Le previsioni P-L03-01 e P-L03-02 valgono anche se sbagliate, purché tu le abbia **scritte**. Rileggi [1.4 in L01](L01_come_usare_il_libro.md#l01_4).

</details>

---

<a id="l03_2"></a>
## 3.2 Quattro ingredienti

Una **rete** è un insieme di dispositivi che si scambiano **messaggi** attraverso dei **collegamenti**, seguendo delle **regole** comuni.

Ogni parola di questa definizione conta. Prendiamole una per una.

| Ingrediente | Che cos'è | All'Officina Rossi |
| --- | --- | --- |
| **Dispositivi** (o *nodi*) | Gli apparecchi collegati: quelli che usano la rete e quelli che la fanno funzionare | I tre PC, la stampante, il telefono di Marta, la scatoletta del provider |
| **Collegamenti** | Il mezzo su cui viaggiano i messaggi: un cavo di rame, una fibra ottica, le onde radio | I cavi dei PC, il Wi-Fi della stampante, la linea del provider |
| **Messaggi** | Quello che si scambiano: un documento da stampare, una pagina web, una voce in una videochiamata | Il preventivo, le schermate del gestionale |
| **Regole** (*protocolli*) | Gli accordi su come si scrive, si indirizza e si consegna un messaggio | Invisibili, ma ci sono: senza, PC e stampante non si capirebbero |

<a id="f-l03-01"></a>
**Figura 3.1**

![Schema dell'ufficio con PC, stampante, smartphone e la scatoletta del provider collegati da cavi e Wi-Fi; una busta viaggia su un cavo; un libretto rappresenta le regole comuni.](../figure/L03/F-L03-01.svg)

Una rete in miniatura: dispositivi, collegamenti, messaggi e regole.

Una rete può essere minuscola, come due computer collegati con un cavo. Oppure enorme, come quella di una banca con mille filiali. Gli ingredienti sono sempre questi quattro.

> **Sotto il cofano · Perché «protocollo»?** La parola viene dalla diplomazia: il protocollo è l'insieme di regole su chi parla per primo, come ci si saluta, come si chiude un incontro. Anche i dispositivi hanno bisogno di accordi di questo tipo: chi inizia, in che formato, che cosa fare se un messaggio si perde. Dedicheremo ai protocolli la lezione L07.

<a id="q-l03-01"></a>
**Ferma e prova · Q-L03-01** · *scelta singola*

Due PC sono collegati con un cavo funzionante, ma usano regole di comunicazione incompatibili. Si scambiano messaggi?

- **A.** Sì: il cavo basta.
- **B.** Sì, ma solo se sono dello stesso produttore.
- **C.** No, perché due PC da soli non formano mai una rete.
- **D.** No: senza regole comuni non si capiscono, anche se il collegamento c'è.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il cavo trasporta segnali, ma i segnali vanno anche interpretati: servono regole comuni.
- **B.** La marca non basta: con regole incompatibili non si capiscono nemmeno due PC dello stesso produttore. E quasi tutte le regole sono standard pubblici, proprio perché apparecchi di marche diverse possano capirsi.
- **C.** Due PC collegati e con regole comuni sono già una rete, la più piccola possibile.
- **D.** Giusto: collegamento e regole sono due ingredienti distinti, e servono entrambi.

</details>

---

<a id="l03_3"></a>
## 3.3 Chi usa la rete e chi la fa funzionare

Non tutti i dispositivi hanno lo stesso ruolo. Distinguiamo due famiglie.

- **Host** (o *dispositivi finali*): sono quelli **che usano** la rete. Producono e ricevono messaggi per conto di qualcuno. PC, portatili, smartphone, stampanti, telecamere, il server del gestionale.
- **Apparati di rete** (o *dispositivi intermedi*): sono quelli **che fanno funzionare** la rete. Non producono il preventivo né lo stampano: lo prendono e lo inoltrano verso la destinazione. Switch, router, access point.

Un modo semplice per ricordarlo: un host è un **mittente** o un **destinatario**; un apparato di rete è un **postino**.

<a id="l03_3_1"></a>
### 3.3.1 Client e server

Fra gli host c'è un'altra distinzione, che riguarda il **ruolo** in una conversazione.

- Il **client** è chi **chiede** un servizio: «stampami questo», «mandami la pagina del fornitore», «dammi i dati del magazzino».
- Il **server** è chi **offre** il servizio e risponde: la stampante che stampa, il sito del fornitore che invia la pagina, il computer del gestionale che manda i dati.

Attenzione: client e server sono **ruoli**, non tipi di apparecchio. Un normale PC che condivide una cartella con i colleghi fa da server per quella cartella; nello stesso momento, mentre Marta naviga, fa da client verso un sito. Esistono anche computer progettati apposta per fare i server, più robusti e sempre accesi, ma il principio non cambia: **server è chi risponde**.

<a id="f-l03-02"></a>
**Figura 3.2**

![Il PC di Marta chiede una pagina al sito del fornitore, quindi fa da client; nello stesso momento risponde alla collega che apre una sua cartella condivisa, quindi fa da server.](../figure/L03/F-L03-02.svg)

Lo stesso PC può fare da client verso il sito del fornitore e da server per la cartella condivisa.

<a id="q-l03-02"></a>
**Ferma e prova · Q-L03-02** · *scelta multipla (più risposte giuste)*

Quali di questi sono **host**? Seleziona tutte le risposte corrette.

- **A.** La stampante dell'ufficio.
- **B.** Lo smartphone di Marta.
- **C.** Lo switch a cui sono collegati i PC.
- **D.** La telecamera del parcheggio collegata alla rete.
- **E.** Il router che collega l'ufficio a Internet.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D.**

- **A.** Corretta: riceve i documenti e li stampa, è un destinatario.
- **B.** Corretta: lo usa una persona per navigare, chattare, telefonare.
- **C.** Lo switch non produce né consuma messaggi: li inoltra. È un apparato di rete.
- **D.** Corretta: produce il video e lo invia a chi lo guarda. Molti si stupiscono, ma anche una telecamera, un termostato o una smart TV sono host.
- **E.** Il router inoltra i messaggi fra reti diverse: è un apparato di rete.

</details>

<a id="q-l03-03"></a>
**Ferma e prova · Q-L03-03** · *scelta singola*

Marta apre dal suo PC il gestionale del magazzino, che è installato su un altro dei tre PC dell'ufficio, quello in fondo alla stanza. In questa conversazione, chi fa da server?

- **A.** Il PC di Marta.
- **B.** Il computer del gestionale.
- **C.** Il router.
- **D.** Nessuno: sono due PC uguali, quindi sono alla pari.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Il PC di Marta **chiede** i dati: è il client.
- **B.** Giusto: il computer del gestionale **risponde** con i dati.
- **C.** Il router non partecipa alla conversazione come mittente o destinatario: al più inoltra i messaggi, e se i due computer sono nella stessa rete locale non serve nemmeno lui.
- **D.** Che siano uguali come apparecchi non importa: i ruoli dipendono da chi chiede e chi risponde.

</details>

---

<a id="l03_4"></a>
## 3.4 Che cosa viaggia: messaggi in pezzi, ciascuno con il suo indirizzo

Il preventivo di Marta è un documento di qualche centinaio di kilobyte (migliaia di byte: che cosa sia un byte lo vedrai in L04). Non viaggia tutto in un blocco: viene diviso in tanti **pezzi**, e ogni pezzo viaggia per conto suo. Ognuno porta con sé, come una busta, almeno due informazioni: **chi lo manda** e **a chi è destinato**. All'arrivo i pezzi vengono rimessi insieme nell'ordine giusto.

Perché dividerlo? Per tre buone ragioni.

1. **Condivisione.** Se il preventivo occupasse il cavo tutto in una volta, nessun altro potrebbe usarlo finché non è finito. A pezzi, i messaggi di tutti si alternano: il preventivo di Marta, la pagina web del collega, la musica del magazzino.
2. **Errori.** Se un pezzo si rovina per strada, basta rimandare quello, non l'intero documento.
3. **Strade diverse.** Su una rete grande, pezzi diversi possono prendere strade diverse e arrivare comunque a destinazione.

In questo libro chiameremo questi pezzi, in modo generico, **pacchetti**. Più avanti scoprirai che a ogni livello della rete hanno un nome preciso (frame, pacchetto, segmento): lo vedremo in L07.

<a id="f-l03-03"></a>
**Figura 3.3**

![Il preventivo viene diviso in cinque pacchetti, ciascuno con mittente, destinatario e numero d'ordine; i pacchetti viaggiano mescolati a quelli di un altro PC e la stampante li rimette in ordine.](../figure/L03/F-L03-03.svg)

Il preventivo viene diviso in pacchetti; ciascuno porta mittente e destinatario; all'arrivo i pacchetti vengono rimessi in ordine. Per semplicità qui i pacchetti sono solo cinque: nella realtà sarebbero centinaia.

<a id="q-l03-04"></a>
**Ferma e prova · Q-L03-04** · *scelta singola*

Durante l'invio del preventivo uno dei pacchetti si rovina. Che cosa succede, di norma?

- **A.** Si rimanda solo il pacchetto rovinato.
- **B.** Si rimanda tutto il preventivo da capo.
- **C.** La stampante stampa il preventivo con un buco.
- **D.** Il cavo si blocca finché qualcuno non lo ricollega.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: è uno dei vantaggi di dividere in pezzi. Chi si occupa di notare il pezzo mancante e di farlo rimandare lo vedrai in L22.
- **B.** È proprio ciò che la divisione in pacchetti evita.
- **C.** Per un documento, le regole prevedono di recuperare i pezzi mancanti prima di consegnarlo. In una videochiamata, invece, un pezzo perso a volte si salta: meglio un istante di voce mancante che un ritardo. Ci torneremo in L22.
- **D.** Un pacchetto rovinato non blocca il collegamento.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova prima a rispondere a voce: quali sono i quattro ingredienti di una rete? Che differenza c'è fra client e server?

---

<a id="l03_5"></a>
## 3.5 Gli apparati che fanno funzionare la rete

Ora possiamo rispondere a **P-L03-01**: la risposta è la **C**. Il messaggio passa da un apparato dell'ufficio che collega i dispositivi fra loro. Nel caso di Marta è la scatoletta del provider: dentro ha più apparati in uno, come vedremo fra poco. Il PC è collegato con il cavo, la stampante con il Wi-Fi: i due non sono collegati direttamente (**A**), quindi serve qualcuno che faccia da tramite. Non occorre uscire su Internet (**B**), perché PC e stampante sono nella stessa rete. E la stampante non va a «leggere» il PC (**D**): è il PC a spedirle il documento, come una lettera.

Conosciamo i tre apparati principali. Per ora basta il loro **compito**; come lo svolgono lo vedrai nella Parte II.

| Apparato | Compito | Paragone |
| --- | --- | --- |
| **Switch** | Collega con il cavo i dispositivi di una stessa rete locale e di solito consegna ogni messaggio solo a chi è destinato (le eccezioni le vedrai in L12) | Il centralino interno di un ufficio |
| **Access point** | Fa entrare nella rete locale i dispositivi senza fili: collega il Wi-Fi alla rete con i cavi. Via radio, però, tutti condividono lo stesso canale | Lo sportello per chi non può entrare dalla porta principale |
| **Router** | Collega **reti diverse** fra loro e sceglie la strada per raggiungere una rete lontana | L'ufficio postale che smista verso altre città |

E la scatoletta del provider? A casa e nei piccoli uffici è quasi sempre un **apparecchio tutto in uno**: contiene un piccolo switch (le porte per i cavi sul retro), un access point (il Wi-Fi), un router (il collegamento fra la rete di casa e la rete del provider) e un **modem**, che adatta i segnali alla linea telefonica o alla fibra (con la fibra, a volte, questa parte è una scatola a parte). Nel linguaggio comune la si chiama «router» o «modem», ma ora sai che fa quattro mestieri. Nelle aziende questi mestieri sono quasi sempre affidati ad apparecchi separati: lo vedrai in L08.

<a id="f-l03-04"></a>
**Figura 3.4**

![Un modem-router domestico visto in trasparenza: contiene uno switch per i cavi, un access point per il Wi-Fi, un router che collega la rete di casa a quella del provider e un modem per la linea.](../figure/L03/F-L03-04.svg)

Il «router di casa» è in realtà quattro apparati in uno: switch, access point, router e modem.

<a id="q-l03-05"></a>
**Ferma e prova · Q-L03-05** · *scelta singola*

Quale apparato serve per collegare la rete dell'ufficio alla rete del provider, cioè **due reti diverse**?

- **A.** Lo switch.
- **B.** L'access point.
- **C.** Il router.
- **D.** La stampante.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Lo switch collega dispositivi della **stessa** rete locale.
- **B.** L'access point porta i dispositivi Wi-Fi nella rete locale: anche lui lavora dentro la stessa rete.
- **C.** Giusto: collegare reti diverse e scegliere la strada è il mestiere del router.
- **D.** La stampante è un host: usa la rete, non la collega ad altre.

</details>

---

<a id="l03_6"></a>
## 3.6 LAN, WAN e Internet

Le reti si distinguono anche per **dimensione** e per **chi le possiede**.

- **LAN** (*Local Area Network*, rete locale): copre un'area limitata, come una casa, un ufficio, un piano, un capannone. Di solito **appartiene a chi la usa**: Marta decide che cosa collegarci e come configurarla. Collegamenti veloci, ritardi minimi.
- **WAN** (*Wide Area Network*, rete geografica): collega **luoghi lontani**, per esempio due sedi di un'azienda in città diverse. Quasi sempre usa linee di un **operatore** (il provider), che l'azienda affitta: stendere un cavo proprio da una città all'altra costa troppo per quasi tutte le aziende.
- **Internet**: è la risposta a **P-L03-02**, cioè la **B**. È una **rete di reti**: milioni di reti di proprietari diversi, case, aziende, università, operatori, collegate fra loro e d'accordo sulle stesse regole. Non è un computer centrale (**A**): nessuno la possiede tutta. Non è il Wi-Fi (**C**): il Wi-Fi è solo il modo in cui il tuo telefono entra nella rete di casa, che a sua volta è collegata a Internet. E non è il browser (**D**): il browser è un programma che usa Internet, come un telefono usa la rete telefonica.

<a id="f-l03-05"></a>
**Figura 3.5**

![La rete locale dell'officina è collegata alla seconda sede con una linea geografica e a Internet, rappresentata come tante reti diverse collegate. Tre messaggi raggiungono rispettivamente la stampante, la seconda sede e il sito del fornitore.](../figure/L03/F-L03-05.svg)

Tre viaggi di diversa lunghezza: dal PC alla stampante (LAN), a un'eventuale seconda sede (WAN), al sito del fornitore (Internet).

<a id="es-l03-01"></a>
**Esempio svolto · ES-L03-01** · dove viaggia ogni messaggio

Prendiamo quattro attività dell'officina e chiediamoci fin dove arriva il messaggio. È un ragionamento che un tecnico fa d'istinto: ti dice **dove cercare** quando qualcosa non va.

| Attività | Da → a | Che cosa attraversa | Ragionamento |
| --- | --- | --- | --- |
| Stampare il preventivo | PC di Marta → stampante | Solo la **LAN** | Entrambi sono in ufficio, nella rete di Marta |
| Aprire il gestionale sul PC in fondo all'ufficio | PC → PC del gestionale | Solo la **LAN** | Il server è in casa |
| *Se un giorno Marta aprisse una seconda sede:* consultarne il magazzino | PC → server della seconda sede | LAN, **WAN**, LAN | Si esce dall'ufficio, ma su una linea privata verso un luogo dell'azienda |
| Ordinare un pezzo sul sito del fornitore | PC → server del fornitore | LAN, **Internet** | Il server appartiene a un'altra organizzazione, raggiungibile attraverso Internet |

**Come si ragiona:** prima ci si chiede **dove si trova la destinazione** (stessa stanza? stessa azienda? altra organizzazione?), poi quali reti si devono attraversare per raggiungerla.

> **Nel mondo reale.** Molte aziende piccole non hanno una vera WAN privata: collegano le sedi **attraverso Internet**, proteggendo i messaggi con una specie di tunnel cifrato, una VPN. Per gli utenti l'effetto è simile. Le VPN le vedrai in L59.

<a id="cg-l03-01"></a>
**Caso guidato · CG-L03-01** · il gestionale si sposta

Marta valuta di spostare il gestionale dal PC in fondo all'ufficio a un servizio «in cloud», cioè su un server di un'azienda esterna, raggiungibile via Internet. Completa il ragionamento.

1. Prima, il messaggio dal PC al gestionale attraversava solo la **____**.
2. Ora la destinazione appartiene a **____** organizzazione.
3. Quindi il messaggio attraversa la LAN e poi **____**.
4. Se un giorno la linea del provider si guasta, la stampante **____** (funziona / non funziona) e il gestionale **____** (funziona / non funziona).

<details>
<summary>Riscontro</summary>

1. **LAN**.
2. Un'**altra** organizzazione.
3. **Internet**.
4. La stampante **funziona**: il viaggio fino a lei resta dentro la LAN. Il gestionale **non funziona**: per raggiungerlo serve Internet.

Questo è un ragionamento che userai spesso: quando qualcosa smette di funzionare, chiediti quale tratto della strada hanno **in comune** i servizi che si sono fermati.

</details>

<a id="ct-l03-01"></a>
**Caso tuo · CT-L03-01** · la biblioteca comunale

Nella biblioteca comunale ci sono: dieci PC per il pubblico, una stampante, un computer con il catalogo dei libri, il Wi-Fi per i visitatori. Il catalogo è consultabile anche dalle altre biblioteche della provincia, collegate con una linea dedicata. I PC del pubblico servono soprattutto per navigare.

Per ciascuna attività indica che cosa attraversa il messaggio (LAN, WAN, Internet) e chi fa da client e chi da server: (a) un visitatore stampa dal PC; (b) una bibliotecaria di un'altra biblioteca cerca un libro nel catalogo; (c) un ragazzo guarda un video dal telefono.

<details>
<summary>Soluzione</summary>

- **(a)** Solo **LAN**. Client: il PC del visitatore; server: la stampante.
- **(b)** LAN dell'altra biblioteca, **WAN** (la linea dedicata), LAN di questa biblioteca. Client: il PC della bibliotecaria; server: il computer del catalogo.
- **(c)** LAN (attraverso il Wi-Fi, quindi un access point) e poi **Internet**. Client: il telefono; server: il server del sito di video.

Se hai scritto «Wi-Fi» al posto di «LAN» in (c), correggi così: il Wi-Fi è il **collegamento** con cui il telefono entra nella LAN. Una LAN senza fili si chiama anche **WLAN** (*Wireless LAN*), ma resta una LAN.

</details>

---

<a id="l03_7"></a>
## 3.7 Vicino o lontano: il primo passo di ogni diagnosi

Torniamo ai problemi di Marta. Con il vocabolario di oggi puoi già metterli in ordine.

| Problema | Dove si trova la destinazione | Dove cercare prima |
| --- | --- | --- |
| Il preventivo a volte non si stampa | Nella LAN | Dentro l'ufficio: stampante, Wi-Fi, scatoletta |
| Il gestionale è lento | Nella LAN (PC in fondo all'ufficio) | Dentro l'ufficio: il computer del gestionale o la rete locale |
| La videochiamata si blocca | Su Internet | Anche fuori: linea del provider, Internet, il servizio di videochiamata |

Non abbiamo ancora risolto nulla, ma abbiamo già capito una cosa importante: i tre problemi **non hanno per forza la stessa causa**. Il cugino che dice «basta un router nuovo» sta pensando solo a un pezzo della strada.

> **Errore tipico · Confondere «il Wi-Fi» con «Internet».** «Non va Internet» e «non va il Wi-Fi» sono problemi diversi. Se il telefono è collegato al Wi-Fi ma i siti non si aprono, il collegamento senza fili c'è: il problema è probabilmente più avanti, nel modem-router o verso Internet. Se invece il telefono non si collega proprio al Wi-Fi, il problema è nella LAN. In L02 hai già visto lo strumento per distinguere i due casi: un ping al gateway e uno verso un sito.

<a id="a-l03-01"></a>
**Attività · A-L03-01** · l'inventario della tua rete

1. Fai il giro della casa (o dell'ufficio, se hai il permesso) e scrivi sul quaderno **tutti** i dispositivi collegati alla rete: non dimenticare TV, console, stampanti, assistenti vocali, telecamere, lampadine «smart».
2. Per ognuno scrivi: host o apparato di rete? Cavo o Wi-Fi?
3. Disegna uno schema semplice: al centro il modem-router, intorno i dispositivi, con linee continue per i cavi e ondulate per il Wi-Fi.
4. Conserva lo schema: lo ridisegnerai in L08 e potrai completarlo con gli indirizzi di L13.

<details>
<summary>Che cosa aspettarsi</summary>

Molti scoprono di avere più dispositivi collegati di quanti pensassero: in una casa normale è facile superare i dieci. Quasi tutti sono **host**; di solito l'unico apparato di rete è il modem-router, che però, come hai visto, ne contiene quattro. Se hai un ripetitore Wi-Fi o uno switch per la TV, anche quelli sono apparati di rete.

Se vuoi controllare, molti modem-router hanno un'app o una pagina con l'elenco dei dispositivi collegati. Guardala soltanto, senza cambiare impostazioni.

</details>

---

<a id="l03_8"></a>
## 3.8 Spiegalo con parole tue

<a id="e-l03-01"></a>
**Spiegalo con parole tue · E-L03-01** · *risposta aperta*

Il cugino di Marta insiste: «Il problema è il router, punto». Spiegagli in 4–6 righe, senza tecnicismi, perché i tre problemi dell'officina potrebbero avere cause diverse. Usa almeno tre di queste parole: LAN, Internet, host, server, router.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- distingue i problemi in cui la destinazione è **dentro** l'ufficio (stampa, gestionale) da quello in cui è **fuori** (videochiamata);
- usa almeno tre dei termini richiesti **nel senso giusto**;
- conclude che cambiare un solo apparato potrebbe non risolvere tutto.

**Esempio:** «La stampante e il computer del gestionale sono nella nostra LAN: per raggiungerli i messaggi non escono nemmeno dall'ufficio, e il router che ci collega a Internet c'entra poco. La videochiamata invece va su Internet, fino al server del servizio: lì il router e la linea del provider contano eccome. Quindi un router nuovo potrebbe aiutare la videochiamata, ma non è detto che sistemi la stampa. Prima di comprare, cerchiamo dove si rompe la strada.»

</details>

---

<a id="l03_r2"></a>
## Riepilogo

- Una **rete** ha quattro ingredienti: **dispositivi**, **collegamenti**, **messaggi**, **regole** (protocolli).
- Gli **host** usano la rete (PC, telefoni, stampanti, telecamere, server); gli **apparati di rete** la fanno funzionare (switch, access point, router).
- **Client** e **server** sono ruoli: il client chiede, il server risponde. Lo stesso apparecchio può avere entrambi i ruoli.
- I messaggi viaggiano divisi in **pacchetti**, ciascuno con **mittente** e **destinatario**: così si condivide il collegamento e si rimanda solo ciò che si perde.
- **Switch**: collega i dispositivi di una rete locale. **Access point**: porta il Wi-Fi nella rete. **Router**: collega reti diverse.
- Il modem-router di casa è quattro apparati in uno: switch, access point, router, modem.
- **LAN**: rete locale, tua. **WAN**: collega luoghi lontani, su linee di un operatore. **Internet**: rete di reti, di nessuno in particolare.
- Davanti a un problema, chiediti prima **dove si trova la destinazione** e quali tratti di strada si attraversano.

---

<a id="l03_v"></a>
## 3.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L01 e L02. Rispondi a tutte, annota la sicurezza, poi controlla nel paragrafo 3.10.

<a id="v-l03-01"></a>
### V-L03-01 · scelta singola

Quale di questi elenchi contiene i quattro ingredienti di una rete?

- **A.** Computer, cavi, Internet, Wi-Fi.
- **B.** Client, server, router, switch.
- **C.** LAN, WAN, Internet, VPN.
- **D.** Dispositivi, collegamenti, messaggi, regole.

<a id="v-l03-02"></a>
### V-L03-02 · vero o falso, con motivazione

«Un server è sempre un computer speciale, diverso dai PC che usiamo tutti i giorni.»

<a id="v-l03-03"></a>
### V-L03-03 · abbinamento

Abbina ogni apparato al suo compito.

| Apparato | Compito |
| --- | --- |
| 1. Switch | a. Collega reti diverse e sceglie la strada |
| 2. Access point | b. Adatta il segnale alla linea del provider |
| 3. Router | c. Collega con il cavo i dispositivi di una rete locale |
| 4. Modem | d. Porta i dispositivi senza fili nella rete locale |

<a id="v-l03-04"></a>
### V-L03-04 · scenario

Un dentista ha due studi in due paesi vicini. In ogni studio ci sono tre PC e una stampante. Le cartelle dei pazienti stanno su un computer nel primo studio e vengono consultate anche dal secondo, attraverso una linea dedicata dell'operatore. Indica: (a) quante LAN ci sono; (b) che tipo di rete collega i due studi; (c) chi fa da server quando la segretaria del secondo studio apre una cartella.

<a id="v-l03-05"></a>
### V-L03-05 · scelta singola

Perché i messaggi vengono divisi in pacchetti? Scegli la ragione **sbagliata**.

- **A.** Perché più dispositivi possano usare a turno lo stesso collegamento.
- **B.** Perché, se un pezzo si rovina, si può rimandare solo quello.
- **C.** Perché un messaggio intero non potrebbe contenere l'indirizzo del destinatario.
- **D.** Perché su una rete grande i pezzi possono seguire strade diverse.

<a id="v-l03-06"></a>
### V-L03-06 · trova l'errore

Un collega scrive nella documentazione dell'ufficio: «Rete aziendale: la nostra WAN è composta dai 12 PC dell'ufficio, dalla stampante e dal Wi-Fi, tutti al primo piano». Dov'è l'errore?

<a id="v-l03-07"></a>
### V-L03-07 · scenario

A casa il telefono risulta collegato al Wi-Fi, con il simbolo pieno, ma nessun sito si apre. Il PC fisso, collegato con il cavo allo stesso modem-router, ha lo stesso problema. In quale tratto della strada cerchi per primo il guasto, e perché?

<a id="v-l03-08"></a>
### V-L03-08 · ripasso L02 · scelta singola

Che cosa dimostra un ping a `127.0.0.1` che risponde?

- **A.** Che il computer è collegato a Internet.
- **B.** Che il gateway funziona.
- **C.** Che il software di rete del computer funziona.
- **D.** Che il Wi-Fi è acceso.

<a id="v-l03-09"></a>
### V-L03-09 · ripasso L02 · scelta singola

Dove fai le prove che **modificano** la configurazione di una rete?

- **A.** Nel simulatore Packet Tracer.
- **B.** Sulla rete di casa, la sera.
- **C.** Sulla rete dell'ufficio, se il capo è d'accordo.
- **D.** Da nessuna parte: in questo libro non si configura niente.

<a id="v-l03-10"></a>
### V-L03-10 · ripasso L01 · risposta aperta

Hai finito questa lezione oggi. Secondo il sistema delle scatole di L01, quando rivedrai per la prima volta le sue carte da ripasso? E che cosa fai se una carta ti mette in difficoltà dopo una settimana?

---

<a id="l03_s"></a>
## 3.10 Soluzioni ragionate

<a id="s-v-l03-01"></a>
### Soluzione V-L03-01

**Risposta corretta: D.**

- **A.** Mescola esempi di dispositivi (computer), di collegamenti (cavi, Wi-Fi) e una rete particolare (Internet).
- **B.** Client e server sono ruoli dei dispositivi, router e switch sono apparati di rete: l'elenco riguarda un ingrediente solo, i dispositivi.
- **C.** Sono tipi di rete, non ingredienti.
- **D.** Corretta.

<a id="s-v-l03-02"></a>
### Soluzione V-L03-02

**Falso.** Server è un **ruolo**: è server chi risponde alle richieste. Un normale PC che condivide una cartella fa da server. Esistono computer costruiti apposta per fare i server, più robusti e sempre accesi, ma non è questo a renderli server. Rileggi [3.3.1](#l03_3_1).

<a id="s-v-l03-03"></a>
### Soluzione V-L03-03

**1–c, 2–d, 3–a, 4–b.** Se hai scambiato switch e router, ricorda: lo switch lavora **dentro** una rete locale, il router **fra** reti diverse.

<a id="s-v-l03-04"></a>
### Soluzione V-L03-04

- **(a)** **Due** LAN, una per studio.
- **(b)** Una **WAN**: collega due luoghi lontani usando la linea di un operatore.
- **(c)** Il **computer delle cartelle** nel primo studio: risponde alla richiesta. Il PC della segretaria è il client.

<a id="s-v-l03-05"></a>
### Soluzione V-L03-05

**Risposta corretta: C.** È la ragione sbagliata.

- **A.** Ragione vera: condivisione del collegamento.
- **B.** Ragione vera: si rimanda solo il pezzo perso.
- **C.** Corretta, perché è la ragione falsa: non c'è niente che impedisca di indirizzare un messaggio intero. Ogni pacchetto porta l'indirizzo proprio perché viaggia da solo.
- **D.** Ragione vera: su reti grandi i pezzi possono seguire strade diverse.

<a id="s-v-l03-06"></a>
### Soluzione V-L03-06

Quella descritta è una **LAN**, non una WAN: dispositivi tutti nello stesso luogo, al primo piano, in una rete dell'azienda. Una WAN collega luoghi **lontani**. Un secondo errore, più piccolo: il Wi-Fi non è un dispositivo della rete, è un modo di collegarsi; il dispositivo è l'access point.

<a id="s-v-l03-07"></a>
### Soluzione V-L03-07

Cerca **dal modem-router in poi**: nel modem-router stesso o nella linea del provider. Il motivo: due dispositivi diversi, uno con il Wi-Fi e uno con il cavo, hanno lo stesso problema. Il tratto che hanno **in comune** è il modem-router e quello che c'è dopo. Il telefono, poi, è collegato al Wi-Fi: il collegamento senza fili c'è. Un ping al gateway (L02) ti aiuterebbe a capire se il guasto è nel modem-router o più avanti.

<a id="s-v-l03-08"></a>
### Soluzione V-L03-08

**Risposta corretta: C.**

- **A.** Il loopback non esce dal computer: non dice nulla su Internet.
- **B.** Il gateway non viene coinvolto.
- **C.** Corretta.
- **D.** Funziona anche con il Wi-Fi spento.

Se ti sei bloccato, rileggi [2.5 in L02](L02_il_tuo_laboratorio.md#l02_5).

<a id="s-v-l03-09"></a>
### Soluzione V-L03-09

**Risposta corretta: A.**

- **A.** Corretta: nel simulatore puoi sbagliare senza danni.
- **B.** Anche di sera, la rete di casa serve a qualcuno, e un errore può lasciarti senza Internet.
- **C.** Anche con un permesso, le prime prove si fanno nel simulatore: sulla rete vera si applica ciò che hai già provato.
- **D.** Configurerai moltissimo, ma nel simulatore.

<a id="s-v-l03-10"></a>
### Soluzione V-L03-10

Le carte nuove partono dalla scatola «**domani**»: le rivedi per la prima volta domani. Se una carta ti mette in difficoltà, anche dopo una settimana, **torna alla prima scatola** e ricomincia il giro. Non è una punizione: è il sistema che ti fa rivedere più spesso proprio ciò che ti serve. Rileggi [1.6 in L01](L01_come_usare_il_libro.md#l01_6).

---

<a id="l03_k"></a>
## 3.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L03-01 | Quali sono i quattro ingredienti di una rete? | Dispositivi, collegamenti, messaggi, regole (protocolli) |
| K-L03-02 | Che differenza c'è fra host e apparato di rete? | L'host usa la rete (mittente o destinatario); l'apparato di rete la fa funzionare (inoltra) |
| K-L03-03 | Client e server sono tipi di computer? | No, sono ruoli: il client chiede, il server risponde |
| K-L03-04 | Perché i messaggi viaggiano in pacchetti? | Per condividere il collegamento, rimandare solo i pezzi persi, poter seguire strade diverse |
| K-L03-05 | Compito dello switch? Del router? | Switch: collega i dispositivi di una rete locale. Router: collega reti diverse |
| K-L03-06 | Quali quattro apparati contiene il modem-router di casa? | Switch, access point, router, modem |
| K-L03-07 | LAN, WAN, Internet: una riga ciascuna | LAN: locale, tua. WAN: collega luoghi lontani su linee di un operatore. Internet: rete di reti |
| K-L03-08 | Prima domanda da farsi davanti a un problema di rete? | Dove si trova la destinazione, e quali tratti di strada si attraversano |

---

<a id="l03_f"></a>
## Fonti della lezione

- R. Braden (a cura di), *Requirements for Internet Hosts — Communication Layers*, RFC 1122, 1989: definizione di host e distinzione dagli apparati che inoltrano (*gateway*, oggi router).
- J. F. Kurose, K. W. Ross, *Computer Networking: A Top-Down Approach*, Pearson, 8ª ed., 2021, cap. 1: Internet come rete di reti, commutazione di pacchetto, client e server.
- Cisco, *What Is a Wireless LAN?*, <https://www.cisco.com/site/us/en/learn/topics/networking/what-is-a-wireless-lan.html>: la WLAN come LAN via radio.
- Cisco, *Wireless LAN Design Guide for High Density Client Environments in Higher Education*, <https://www.cisco.com/c/dam/en_us/solutions/industries/docs/education/cisco_wlan_design_guide.pdf>, 2017: il Wi-Fi come mezzo condiviso.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: nessun obiettivo diretto; vocabolario usato in tutti i domini.

L'Officina Rossi, la biblioteca e lo studio dentistico sono inventati.

---

[← Lezione 2 · Il tuo laboratorio](L02_il_tuo_laboratorio.md) · [Indice](../README.md#indice) · [Lezione 4 · Bit, byte e numeri binari →](L04_bit_byte_binario.md)
