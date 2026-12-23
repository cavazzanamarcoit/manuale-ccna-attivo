<a id="l06"></a>
# Lezione 6 · Velocità e misure

*Parte I · Il linguaggio delle macchine*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza. La pausa naturale è dopo il paragrafo 6.4. |
| **Ti serve** | Quaderno, matita, una calcolatrice qualsiasi (va bene quella del telefono). Per l'attività 6.8, il browser. |
| **Prima di questa lezione** | [L04 Bit, byte e numeri binari](L04_bit_byte_binario.md): che cos'è un bit e che cos'è un byte. Aiuta ricordare il tempo di risposta di `ping` da [L02](L02_il_tuo_laboratorio.md). |
| **Esame CCNA v2.0** | Base per l'obiettivo 1.1 (interfacce e cavi): le velocità delle porte Ethernet e le loro sigle. Ti servirà anche nella diagnosi dei guasti (obiettivo 2.4), quando «la rete è lenta» (L65). |

**Alla fine di questa lezione saprai:**

1. distinguere **bit al secondo** e **byte al secondo**, e convertire fra i due;
2. usare i prefissi k, M, G e riconoscere le velocità tipiche delle porte Ethernet;
3. distinguere **banda** e **latenza**, e dire quale conta di più in una certa attività;
4. stimare quanto tempo serve per trasferire un file;
5. spiegare perché la velocità reale è più bassa di quella dichiarata, e trovare il **collo di bottiglia** di un percorso.

---

<a id="l06_1"></a>
## 6.1 Il problema di oggi: «Internet è lenta»

Marta è arrabbiata con il provider:

> «Il contratto dice "fino a 100 mega". Ieri ho scaricato l'aggiornamento del gestionale e il computer diceva 11 MB/s. Undici! Altro che cento. E poi la videochiamata con il fornitore, la mattina, si blocca sempre. Voglio cambiare operatore.»

Prima di cambiare operatore, conviene capire **che cosa** si sta misurando. In quella frase ci sono due unità di misura diverse, e due problemi che probabilmente non c'entrano l'uno con l'altro.

<a id="l06_p"></a>
### Prova a indovinare

<a id="p-l06-01"></a>
**Prova a indovinare · P-L06-01** · *previsione*

Il contratto di Marta è «fino a 100 Mbit/s». Il download dell'aggiornamento mostra **11 MB/s**. Che cosa ne pensi?

- **A.** Il provider la imbroglia: riceve circa un nono di ciò che paga.
- **B.** Va quasi bene: 11 MB/s sono circa 88 Mbit/s.
- **C.** È impossibile, uno dei due numeri è sbagliato.
- **D.** Va meglio del contratto: 11 è più di 10.

<a id="p-l06-02"></a>
**Prova a indovinare · P-L06-02** · *previsione*

Per una videochiamata, quale di queste due linee scegli?

- **A.** Linea da 1.000 Mbit/s, in cui ogni messaggio impiega 600 ms per andare e tornare.
- **B.** Linea da 50 Mbit/s, in cui ogni messaggio impiega 20 ms per andare e tornare.

Le risposte arriveranno nei paragrafi 6.2 e 6.5.

<a id="l06_r"></a>
### Cosa ti serve già sapere

<a id="r-l06-01"></a>
**Controllo lampo · R-L06-01**

Quanti bit ci sono in un byte?

<details>
<summary>Riscontro</summary>

**8.** Oggi questo numero farà da ponte fra due unità di misura che si confondono spesso. Se non lo ricordavi, rileggi [4.6 in L04](L04_bit_byte_binario.md#l04_6).

</details>

<a id="r-l06-02"></a>
**Controllo lampo · R-L06-02**

Nel risultato di un ping, che cosa indica `durata=12ms`?

<details>
<summary>Riscontro</summary>

Il **tempo di andata e ritorno** del messaggio: 12 millesimi di secondo. Oggi gli diamo un nome preciso. Se non lo ricordavi, rileggi [2.5 in L02](L02_il_tuo_laboratorio.md#l02_5).

</details>

---

<a id="l06_2"></a>
## 6.2 Bit al secondo e byte al secondo

La **velocità** di un collegamento si misura in **bit al secondo**: quanti bit passano in un secondo. È l'unità di chi costruisce le reti: provider, schede di rete, switch e router dichiarano tutti le loro velocità in bit al secondo.

Le **dimensioni** dei file, invece, si misurano in **byte**: un documento da 300 kB, un aggiornamento da 500 MB. E molti programmi, quando scaricano un file, mostrano la velocità in **byte al secondo**.

Le due unità differiscono di un fattore **8**, perché un byte è fatto di 8 bit. E si scrivono in modo quasi uguale: l'unica differenza è una lettera **minuscola** o **maiuscola**.

| Scrittura | Si legge | Che cosa misura |
| --- | --- | --- |
| **b**, **bit** | bit | la singola cifra 0/1 |
| **B** | byte | 8 bit |
| **Mbit/s**, **Mb/s**, **Mbps** | megabit al secondo | velocità di una linea |
| **MB/s** | megabyte al secondo | velocità mostrata da molti programmi di download |

Per passare da una all'altra:

- **da byte/s a bit/s:** moltiplica per 8;
- **da bit/s a byte/s:** dividi per 8.

Ora possiamo rispondere a **P-L06-01**: è la **B**. 11 MB/s × 8 = **88 Mbit/s**. Su una linea «fino a 100 Mbit/s» è un ottimo risultato. Chi ha risposto **A** ha confrontato direttamente 11 con 100, senza notare la B maiuscola. **C** non ha motivo: i due numeri sono compatibili. E **D** fa lo stesso errore di A al contrario. Marta, per il download, non ha nulla da rimproverare al provider.

<a id="f-l06-01"></a>
**Figura 6.1**

![La lettera b minuscola indica un bit, la B maiuscola un byte, cioè otto bit. Un download a 11 megabyte al secondo corrisponde a 88 megabit al secondo, vicino al massimo di 100.](../figure/L06/F-L06-01.svg)

«Mb» e «MB» differiscono per una sola lettera ma valgono otto volte tanto: 11 MB/s sono 88 Mbit/s.

<a id="q-l06-01"></a>
**Ferma e prova · Q-L06-01** · *calcolo*

Un programma mostra un download a **40 MB/s**. A quanti Mbit/s corrisponde? E una linea da **100 Mbit/s**, al massimo, quanti MB/s può dare?

<details>
<summary>Riscontro</summary>

- 40 MB/s × 8 = **320 Mbit/s**.
- 100 Mbit/s : 8 = **12,5 MB/s**.

Se hai sbagliato la direzione (moltiplicato invece di diviso), ragiona così: i byte sono «più grossi» dei bit, quindi lo stesso flusso, contato in byte, dà un numero **più piccolo**.

</details>

---

<a id="l06_3"></a>
## 6.3 Kilo, mega, giga

Come per metri e grammi, per i numeri grandi si usano i prefissi.

| Prefisso | Simbolo | Vale | Esempio |
| --- | --- | --- | --- |
| kilo | k | 1.000 | 64 kbit/s, una vecchia linea telefonica digitale |
| mega | M | 1.000.000 | 100 Mbit/s, una buona linea di casa |
| giga | G | 1.000.000.000 | 1 Gbit/s, la porta di rete di un PC moderno |
| tera | T | 1.000.000.000.000 | 1 Tbit/s, i collegamenti fra grandi data center |

Quindi 1 Gbit/s = 1.000 Mbit/s, e 1 Mbit/s = 1.000 kbit/s. Per le velocità di **linee e porte** i prefissi valgono **sempre** 1.000. (Alcuni programmi, quando mostrano i MB/s, usano invece i prefissi da 1.024 del box qui sotto: una differenza di circa il 5%, che qui ignoriamo.)

> **Sotto il cofano · I prefissi da 1.024.** Per le **dimensioni** di file e memorie, alcuni sistemi contano a multipli di 1.024 invece che di 1.000, perché 1.024 = 2¹⁰ è un numero «tondo» per il computer (L04). Il nome corretto di queste unità è kibibyte (1.024 byte), mebibyte (1.024 × 1.024 = 1.048.576 byte), gibibyte (KiB, MiB, GiB), ma Windows, per esempio, le mostra come «KB», «MB», «GB». Lo fanno anche alcuni programmi di download quando mostrano i «MB/s». La differenza è piccola, circa il 5% al livello dei mega e il 7% a quello dei giga: per le stime di questo libro la ignoriamo e usiamo sempre 1.000.

<a id="l06_4"></a>
## 6.4 Le velocità di Ethernet

Le porte di rete con il cavo seguono uno standard chiamato **Ethernet**, che conoscerai a fondo nelle lezioni da L09 a L11. Nel tempo le sue velocità sono cresciute, all'inizio di dieci volte in dieci volte, e ogni generazione ha un nome.

<a id="t-l06-01"></a>
**Tabella 6.1 · T-L06-01** · le velocità di Ethernet

| Velocità | Nome comune | Dove la trovi oggi |
| --- | --- | --- |
| 10 Mbit/s | Ethernet | apparati molto vecchi |
| 100 Mbit/s | Fast Ethernet | stampanti, telecamere, apparati economici |
| 1 Gbit/s (1.000 Mbit/s) | Gigabit Ethernet | PC, portatili, switch d'ufficio |
| 10 Gbit/s | 10 Gigabit Ethernet | server, collegamenti fra switch |
| 25, 40, 100 Gbit/s e oltre | | data center, reti dei provider |

Sugli apparati vedrai spesso scritto **10/100/1000**: vuol dire che la porta sa lavorare a tutte e tre le velocità e si accorda con l'apparato all'altro capo del cavo. Sugli apparati Cisco i nomi delle porte riflettono la velocità: *FastEthernet* per quelle da 100 Mbit/s, *GigabitEthernet* per quelle da 1 Gbit/s. Il nome indica la velocità **massima** della porta: una porta GigabitEthernet collegata a una stampante da 100 Mbit/s lavora a 100. Li incontrerai già nel primo laboratorio di L24.

<a id="q-l06-02"></a>
**Ferma e prova · Q-L06-02** · *scelta singola*

La porta di un PC è indicata come Gigabit Ethernet. Qual è la sua velocità massima?

- **A.** 1 Mbit/s
- **B.** 100 Mbit/s
- **C.** 1.000 Mbit/s
- **D.** 1.000 MB/s

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** «Giga» vale mille volte «mega», non uno.
- **B.** 100 Mbit/s è Fast Ethernet.
- **C.** Giusto: 1 Gbit/s = 1.000 Mbit/s.
- **D.** La B maiuscola cambia tutto: 1.000 MB/s sarebbero 8.000 Mbit/s. Le porte si misurano in **bit** al secondo.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a rispondere a voce: quanti Mbit/s sono 5 MB/s? (Risposta: 40.)

---

<a id="l06_5"></a>
## 6.5 Banda e latenza: quanto e quanto presto

Torniamo al secondo problema di Marta, la videochiamata. Per capirlo servono **due** misure diverse, che nel linguaggio comune finiscono entrambe sotto la parola «velocità».

- La **banda** (o *larghezza di banda*) è **quanti bit al secondo** può trasportare un collegamento. È la misura che compare nei contratti: 100 Mbit/s.
- La **latenza** è **quanto tempo** impiega un singolo messaggio ad arrivare. Si misura in millisecondi (ms). Il ping ne misura una forma precisa: il tempo di **andata e ritorno**, che in inglese si chiama *round-trip time* (RTT).

L'immagine più utile è quella di un **tubo dell'acqua**. La banda è la **larghezza** del tubo: quanta acqua passa ogni secondo. La latenza è la **lunghezza** del tubo: quanto tempo impiega la prima goccia ad arrivare dall'altra parte. Un tubo può essere larghissimo e lunghissimo: passa tantissima acqua, ma la prima goccia arriva tardi.

<a id="f-l06-02"></a>
**Figura 6.2**

![Due tubi: uno largo e lungo, con molta banda e alta latenza; uno stretto e corto, con poca banda e bassa latenza. Il primo riempie prima un secchio grande, il secondo risponde prima a ogni singolo messaggio.](../figure/L06/F-L06-02.svg)

La banda è la larghezza del tubo, la latenza la sua lunghezza. Un tubo largo e lungo trasporta molto ma risponde tardi; uno stretto e corto trasporta meno ma risponde subito.

**Quando il tubo è pieno: la coda.** Banda e latenza sono due misure diverse, ma c'è un caso in cui si toccano. Se un collegamento è già **pieno**, i nuovi pacchetti non possono entrare subito: si mettono in **fila**, come le auto al casello nell'ora di punta. Il tempo passato in fila si aggiunge alla latenza. Per questo, su una linea satura, anche il ping sale: il tubo non è diventato più lungo, ma davanti all'ingresso c'è la coda.

Quale delle due conta di più? **Dipende da che cosa fai.**

| Attività | Che cosa conta di più | Perché |
| --- | --- | --- |
| Scaricare un aggiornamento, un backup | **Banda** | Conta quanto in fretta arriva *tutto*; qualche decimo di secondo in più all'inizio non si nota |
| Videochiamata, telefonata via Internet | **Latenza** (e la sua regolarità) | È una conversazione: ogni ritardo si sente come una pausa innaturale |
| Giochi online | **Latenza** | Ogni azione deve arrivare subito |
| Guardare un film in streaming | **Banda**, con un minimo costante | Il programma accumula una scorta: qualche ritardo si assorbe |

Ecco la risposta a **P-L06-02**: è la **B**. Per una videochiamata bastano pochi Mbit/s, quindi 50 sono più che sufficienti; ma con 600 ms per andare e tornare, ogni battuta arriverebbe in ritardo e la conversazione diventerebbe faticosa. Chi ha scelto **A** ha guardato solo il numero più grande: è l'errore che fa vendere tanti contratti. (I 600 ms non sono un esempio inventato: sono tipici dei satelliti geostazionari, a circa 36.000 km di altezza. Fra andata e ritorno il segnale percorre quattro volte quel tragitto: su, giù, e di nuovo su e giù.)

> **Nel mondo reale · Download e upload.** Molti contratti hanno due velocità: per esempio «100/20», cioè 100 Mbit/s per **ricevere** (*download*) e 20 Mbit/s per **inviare** (*upload*). Una videochiamata **invia** la tua immagine e la tua voce: se qualcosa sta già occupando l'upload, per esempio un backup verso il cloud, la videochiamata soffre anche se il download è perfetto. Tienilo a mente: ci servirà fra poco per Marta.

<a id="q-l06-03"></a>
**Ferma e prova · Q-L06-03** · *scelta singola*

Un ping verso un server risponde in **250 ms** invece dei soliti **15 ms**. Quale attività ne soffre di più?

- **A.** Il download notturno di un grosso backup.
- **B.** Una telefonata via Internet.
- **C.** Lo streaming di un film.
- **D.** L'invio di un'e-mail con un allegato.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Un download grosso dipende soprattutto dalla banda. Una latenza alta può anche rallentarlo, ma di notte nessuno sta aspettando una risposta immediata.
- **B.** Giusto: in una conversazione la latenza si sente subito.
- **C.** Lo streaming accumula una scorta: un ritardo iniziale maggiore si nota appena, all'avvio.
- **D.** L'e-mail parte e arriva qualche istante dopo: nessuno se ne accorge.

</details>

---

<a id="l06_6"></a>
## 6.6 Quanto ci vuole? Stimare un tempo di trasferimento

Una domanda che un tecnico si sente fare spesso: «quanto ci mette?». Con le unità giuste la risposta è una divisione.

**tempo (secondi) = dimensione in bit : velocità in bit al secondo**

Il passaggio che si sbaglia sempre è il primo: la dimensione del file è in **byte**, la velocità in **bit**. Bisogna portarle alla stessa unità, moltiplicando i byte per 8.

<a id="es-l06-01"></a>
**Esempio svolto · ES-L06-01** · l'aggiornamento del gestionale

L'aggiornamento è di **500 MB**. La linea è da **100 Mbit/s**. Quanto ci vuole, al meglio?

1. **Stessa unità.** 500 MB × 8 = **4.000 Mbit**.
2. **Divisione.** 4.000 Mbit : 100 Mbit/s = **40 secondi**.
3. **Buon senso.** È il tempo ideale, con la linea tutta per noi e al massimo. Nella realtà ci vorrà un po' di più (vedi 6.7): diciamo poco meno di un minuto.

Un secondo esempio, più grande: Marta vuole sapere quanto dura il backup quotidiano dei dati dell'officina verso un servizio cloud, di circa **20 GB**. L'upload della sua linea è di **20 Mbit/s**.

1. 20 GB × 8 = **160 Gbit** = **160.000 Mbit**.
2. 160.000 Mbit : 20 Mbit/s = **8.000 secondi**.
3. 8.000 s : 3.600 s all'ora ≈ **2,2 ore**, cioè circa **2 ore e 13 minuti**.

**Il ragionamento in breve:** byte × 8 → bit; bit : velocità → secondi; poi converti in minuti od ore e aggiungi un margine.

<a id="cg-l06-01"></a>
**Caso guidato · CG-L06-01** · un video da caricare

Devi caricare un video di **2 GB** su una linea con upload di **50 Mbit/s**.

1. 2 GB in Gbit: 2 × 8 = **____** Gbit = **____** Mbit.
2. Tempo: **____** Mbit : 50 Mbit/s = **____** secondi.
3. In minuti: circa **____** minuti e **____** secondi.

<details>
<summary>Riscontro</summary>

1. **16** Gbit = **16.000** Mbit.
2. 16.000 : 50 = **320** secondi.
3. 320 s = **5** minuti e **20** secondi (5 × 60 = 300, più 20).

</details>

<a id="ct-l06-01"></a>
**Caso tuo · CT-L06-01** · la videochiamata del mattino

Marta controlla meglio: il backup dell'officina, in realtà, è di **30 GB**. Il servizio di backup è stato impostato per partire **alle 8:00**, quando Marta accende il computer. L'upload della linea è di **20 Mbit/s**, e la videochiamata con il fornitore è di solito alle 9:30.

Calcola quanto dura il backup e spiega che cosa c'entra con la videochiamata che si blocca. Proponi una soluzione.

<details>
<summary>Soluzione</summary>

**Durata:** 30 GB × 8 = 240 Gbit = 240.000 Mbit; 240.000 : 20 = **12.000 secondi** = **3 ore e 20 minuti** (12.000 : 3.600 = 3,33 ore). Partendo alle 8:00, il backup finisce verso le **11:20**, e forse più tardi.

**Il legame:** alle 9:30 il backup sta ancora occupando **tutto l'upload**. La videochiamata deve inviare immagine e voce, ma trova la strada intasata: i suoi messaggi fanno la **coda** dietro a quelli del backup (il casello di 6.5), la latenza cresce e la chiamata si blocca.

**Una soluzione:** spostare il backup alla sera, per esempio alle 20:00, quando l'officina è chiusa e nessuno usa la linea. Una soluzione più avanzata è dare la precedenza al traffico delle chiamate: si chiama QoS e la vedrai in L71.

Se sei arrivato da solo al legame fra backup e videochiamata, hai fatto un ragionamento da tecnico vero: due cose che sembravano lontane, un backup e una videochiamata, si disturbavano sulla stessa linea. E il router nuovo del cugino non l'avrebbe risolto.

</details>

---

<a id="l06_7"></a>
## 6.7 Perché la velocità reale è più bassa

La velocità dichiarata, sia quella del contratto sia quella della porta di rete, è la **velocità nominale**: il massimo teorico. Quella che misuri davvero si chiama **throughput** (si legge *thru-put*), e quasi sempre è più bassa. Le ragioni principali:

- **Le «buste» occupano spazio.** Ogni pacchetto porta con sé mittente, destinatario e altre informazioni di servizio (L03). Sono bit che viaggiano ma non fanno parte del file: in genere qualche punto percentuale.
- **La linea è condivisa.** Se in ufficio qualcuno guarda un video mentre tu scarichi, la banda si divide.
- **Il Wi-Fi rende meno del cavo.** Distanza, muri, interferenze e altri dispositivi abbassano molto la velocità reale rispetto a quella scritta sulla scatola (Parte VII).
- **Il collo di bottiglia.** Un percorso è fatto di tanti tratti, e **il tratto più lento decide la velocità di tutto il percorso**. Come in autostrada: puoi andare veloce quanto vuoi, ma al casello con una sola corsia rallentano tutti.

<a id="f-l06-03"></a>
**Figura 6.3**

![Un percorso composto da cinque tratti con velocità di 1 Gbit/s, 1 Gbit/s, 100 Mbit/s, 10 Gbit/s e 200 Mbit/s. Il tratto più lento, la linea del provider a 100 Mbit/s, limita l'intero percorso.](../figure/L06/F-L06-03.svg)

Il percorso dal PC al server è una catena di tratti; la velocità massima è quella del tratto più lento, qui la linea del provider.

<a id="q-l06-04"></a>
**Ferma e prova · Q-L06-04** · *scelta singola*

Marta compra per il suo PC una scheda di rete da 10 Gbit/s, che sa lavorare anche a 1 Gbit/s, sperando di scaricare più in fretta da Internet. Il resto non cambia: switch da 1 Gbit/s, linea da 100 Mbit/s. Quanto migliorano i download da Internet?

- **A.** Diventano dieci volte più veloci.
- **B.** Diventano dieci volte più veloci, ma solo in download.
- **C.** Praticamente per nulla.
- **D.** Peggiorano, perché la scheda è troppo veloce per lo switch.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** La scheda non era il collo di bottiglia: lo è la linea da 100 Mbit/s.
- **B.** Vale lo stesso ragionamento di A, in download e in upload.
- **C.** Giusto: il tratto più lento resta la linea del provider. Anche lo switch, a 1 Gbit/s, è già dieci volte più veloce della linea.
- **D.** Non peggiorano: la scheda si accorda con lo switch e lavora a 1 Gbit/s, come fanno le porte 10/100/1000 di 6.4.

</details>

---

<a id="l06_8"></a>
## 6.8 Misura la tua linea

<a id="a-l06-01"></a>
**Attività · A-L06-01** · il tuo speed test

1. Apri un sito di test della velocità, per esempio quello del tuo operatore, o un sito di misura della velocità molto diffuso. Se puoi, collega il computer con il cavo; altrimenti mettiti vicino al modem-router.
2. Avvia il test e annota i tre numeri che compaiono: **download**, **upload** e **ping** (o *latenza*).
3. Converti il download in MB/s e calcola quanto impiegheresti a scaricare un file da 1 GB.
4. Se puoi, ripeti il test con il Wi-Fi da un'altra stanza e confronta.

<details>
<summary>Che cosa aspettarsi</summary>

È normale ottenere un download un po' più basso della velocità del contratto, e un upload molto più basso del download. Il ping verso il server del test, su una linea fissa, è di solito di qualche decina di millisecondi o meno.

Con il Wi-Fi, lontano dal modem-router, il download può scendere di molto: è il Wi-Fi a fare da collo di bottiglia, non la linea.

Esempio di calcolo: download 80 Mbit/s → 10 MB/s; 1 GB = 8.000 Mbit; 8.000 : 80 = 100 secondi, cioè 1 minuto e 40 secondi.

</details>

---

<a id="l06_9"></a>
## 6.9 Spiegalo con parole tue

<a id="e-l06-01"></a>
**Spiegalo con parole tue · E-L06-01** · *risposta aperta*

Scrivi a Marta un messaggio di 5–7 righe che risponda alla sua frase di 6.1: perché gli 11 MB/s non sono un imbroglio, e che cosa probabilmente blocca la videochiamata. Usa le parole bit, byte, banda, latenza, upload.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- converte correttamente 11 MB/s in 88 Mbit/s, spiegando il fattore 8 fra **byte** e **bit**;
- distingue la **banda** (il download veloce) dalla **latenza** (ciò che rovina una conversazione);
- collega il blocco della videochiamata al backup che occupa l'**upload** al mattino;
- propone un rimedio concreto (spostare il backup).

**Esempio:** «Marta, la linea va bene: 11 MB/s sono megabyte, e ogni byte vale 8 bit, quindi sono 88 Mbit/s su 100. La banda c'è. La videochiamata invece soffre per un altro motivo: il backup parte alle 8 e per più di tre ore occupa tutto l'upload, la strada che serve anche per mandare la tua voce e la tua immagine. I messaggi della chiamata restano in coda, la latenza sale e la chiamata si blocca. Spostiamo il backup alla sera, prima di cambiare operatore.»

</details>

---

<a id="l06_r2"></a>
## Riepilogo

- Le **velocità** si misurano in **bit al secondo** (Mbit/s, Mb/s, Mbps); le **dimensioni** dei file in **byte** (MB). **b minuscola = bit, B maiuscola = byte = 8 bit.**
- Da byte/s a bit/s: **× 8**. Da bit/s a byte/s: **: 8**. 11 MB/s = 88 Mbit/s; 100 Mbit/s = 12,5 MB/s.
- Per le velocità **k = 1.000, M = 1.000.000, G = 1.000.000.000**.
- Ethernet: **10 Mbit/s**, **Fast Ethernet 100 Mbit/s**, **Gigabit 1 Gbit/s**, **10 Gigabit**. «10/100/1000» = la porta si accorda sulla velocità.
- **Banda** = quanti bit al secondo (larghezza del tubo). **Latenza** = quanto tempo impiega un messaggio (lunghezza del tubo); il ping misura l'andata e ritorno (RTT).
- Download e backup: conta la banda. Videochiamate e giochi: conta la latenza.
- **Tempo = dimensione in bit : velocità in bit/s.** Prima di dividere, moltiplica i byte per 8.
- La velocità reale (**throughput**) è più bassa di quella nominale. Il **tratto più lento** decide la velocità di tutto il percorso.
- Download e **upload** sono separati: un upload intasato rovina le videochiamate.

---

<a id="l06_v"></a>
## 6.10 Verifica della lezione

Dodici domande; le ultime tre ripassano L03, L04 e L05. Annota la sicurezza, poi controlla nel paragrafo 6.11.

<a id="v-l06-01"></a>
### V-L06-01 · calcolo

Una porta da **1 Gbit/s**, al massimo, quanti **MB/s** può trasferire?

<a id="v-l06-02"></a>
### V-L06-02 · calcolo

Quanto tempo serve, idealmente, per scaricare un file da **5 GB** con una linea da **200 Mbit/s**? Esprimi il risultato in minuti e secondi.

<a id="v-l06-03"></a>
### V-L06-03 · scelta singola

Che cosa misura il tempo indicato da un `ping`?

- **A.** La banda del collegamento.
- **B.** Il tempo di andata e ritorno di un messaggio.
- **C.** Il tempo necessario a scaricare un file.
- **D.** La velocità massima della porta di rete.

<a id="v-l06-04"></a>
### V-L06-04 · trova l'errore

Un collega calcola: «Un file da 800 MB su una linea da 100 Mbit/s: 800 : 100 = 8 secondi». Dov'è l'errore, e qual è il tempo corretto?

<a id="v-l06-05"></a>
### V-L06-05 · vero o falso, con motivazione

«Se passo da una linea da 100 Mbit/s a una da 1 Gbit/s, il tempo del ping scende di dieci volte.»

<a id="v-l06-06"></a>
### V-L06-06 · scenario

Il tuo PC è collegato con il cavo a uno switch da 1 Gbit/s; il router dell'ufficio ha una linea da 300 Mbit/s; il server da cui scarichi non concede più di 50 Mbit/s a ogni utente. Qual è la velocità massima del download, e quale tratto la decide?

<a id="v-l06-07"></a>
### V-L06-07 · scelta multipla (più risposte giuste)

Per quali di queste attività la **latenza** conta più della banda? Seleziona tutte le risposte corrette.

- **A.** Una videochiamata.
- **B.** Il backup notturno di 50 GB.
- **C.** Una partita a un gioco online.
- **D.** Una telefonata via Internet.
- **E.** Scaricare un film da guardare domani.

<a id="v-l06-08"></a>
### V-L06-08 · calcolo

Il contratto di un ufficio è «200/20». Qual è, al massimo, la velocità di upload in **MB/s**?

<a id="v-l06-09"></a>
### V-L06-09 · risposta aperta

Spiega perché, per una videochiamata, conta anche la velocità di **upload**, e non solo quella di download.

<a id="v-l06-10"></a>
### V-L06-10 · ripasso L04 · calcolo

Un vecchio sistema numerava i suoi messaggi usando 10 bit. Quanti messaggi diversi poteva numerare prima di dover ricominciare da capo?

<a id="v-l06-11"></a>
### V-L06-11 · ripasso L05 · calcolo

Quanto vale in decimale il numero esadecimale **7F**?

<a id="v-l06-12"></a>
### V-L06-12 · ripasso L03 · scenario

Il preventivo si stampa sempre, ma la videochiamata si blocca. In quale parte della strada (LAN o oltre) cerchi per prima la causa del problema della videochiamata, e perché?

---

<a id="l06_s"></a>
## 6.11 Soluzioni ragionate

<a id="s-v-l06-01"></a>
### Soluzione V-L06-01

**125 MB/s.** 1 Gbit/s = 1.000 Mbit/s; 1.000 : 8 = 125.

<a id="s-v-l06-02"></a>
### Soluzione V-L06-02

**200 secondi = 3 minuti e 20 secondi.** 5 GB × 8 = 40 Gbit = 40.000 Mbit; 40.000 : 200 = 200 s. Nella realtà un po' di più.

<a id="s-v-l06-03"></a>
### Soluzione V-L06-03

**Risposta corretta: B.**

- **A.** La banda si misura con un test di trasferimento, non con un singolo ping.
- **B.** Corretta: è il *round-trip time*, una misura della latenza.
- **C.** Dipende soprattutto dalla banda e dalla dimensione del file.
- **D.** La velocità della porta è una caratteristica dell'apparato, non si misura con il ping.

<a id="s-v-l06-04"></a>
### Soluzione V-L06-04

Il collega ha diviso **megabyte** per **megabit al secondo** senza convertire. Prima va moltiplicato per 8: 800 MB × 8 = 6.400 Mbit; 6.400 : 100 = **64 secondi**, poco più di un minuto. Il suo risultato era otto volte troppo ottimista.

<a id="s-v-l06-05"></a>
### Soluzione V-L06-05

**Falso.** La banda non decide la latenza di base: dieci volte più banda non accorcia il «tubo», e il ping resta più o meno lo stesso. Una linea satellitare può avere molta banda e una latenza altissima; una linea modesta in fibra vicina al server può avere poca banda e latenza bassissima. C'è un caso in cui più banda aiuta il ping: se la vecchia linea era **satura**, la coda sparisce e il ping scende. Rileggi [6.5](#l06_5).

<a id="s-v-l06-06"></a>
### Soluzione V-L06-06

**50 Mbit/s** (circa 6,25 MB/s). Lo decide il **server**, che è il tratto più lento della catena: 1 Gbit/s, 300 Mbit/s, 50 Mbit/s. Il collo di bottiglia non è sempre nella tua rete.

<a id="s-v-l06-07"></a>
### Soluzione V-L06-07

**Risposte corrette: A, C, D.**

- **A.** Corretta: conversazione in tempo reale.
- **B.** Conta la banda: si tratta di spostare tanti dati, non di rispondere in fretta.
- **C.** Corretta: ogni azione deve arrivare subito.
- **D.** Corretta: come la videochiamata.
- **E.** Conta la banda: il film lo guardi domani.

<a id="s-v-l06-08"></a>
### Soluzione V-L06-08

**2,5 MB/s.** «200/20» vuol dire 200 Mbit/s in download e **20 Mbit/s in upload**; 20 : 8 = 2,5 MB/s.

<a id="s-v-l06-09"></a>
### Soluzione V-L06-09

In una videochiamata non si riceve soltanto: si **invia** continuamente la propria voce e la propria immagine. Quel flusso usa l'**upload**. Se l'upload è scarso o è già occupato da altro, come un backup, i messaggi in uscita restano in coda, la latenza cresce e gli altri ti vedono e ti sentono a scatti. Una buona risposta nomina sia l'invio continuo sia l'effetto della coda.

<a id="s-v-l06-10"></a>
### Soluzione V-L06-10

**1.024** messaggi (da 0 a 1.023), perché con 10 bit ci sono 2¹⁰ = 1.024 combinazioni. È anche il numero che spiega il «kilo» da 1.024 (KiB) del box di 6.3. Se ti sei bloccato, rileggi [4.5 in L04](L04_bit_byte_binario.md#l04_5).

<a id="s-v-l06-11"></a>
### Soluzione V-L06-11

**127.** 7 × 16 + 15 = 112 + 15 = 127. Dal binario: 7F = `0111` `1111` = `01111111` = 64 + 32 + 16 + 8 + 4 + 2 + 1 = 127. Rileggi [5.6 in L05](L05_esadecimale.md#l05_6).

<a id="s-v-l06-12"></a>
### Soluzione V-L06-12

**Oltre la LAN**, o comunque sul tratto che porta a Internet. La stampa, che resta dentro la LAN, funziona sempre: la rete locale sembra sana. La videochiamata, invece, attraversa il router, la linea del provider e Internet. In questa lezione hai visto anche un caso concreto: un upload intasato. Rileggi [3.7 in L03](L03_che_cos_e_una_rete.md#l03_7).

---

<a id="l06_k"></a>
## 6.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L06-01 | Mb e MB: che differenza c'è? | Mb = megabit; MB = megabyte = 8 megabit |
| K-L06-02 | Come si passa da MB/s a Mbit/s? | Si moltiplica per 8 |
| K-L06-03 | Quanto vale 1 Gbit/s in Mbit/s? E in MB/s? | 1.000 Mbit/s; 125 MB/s |
| K-L06-04 | Velocità di Fast Ethernet e di Gigabit Ethernet? | 100 Mbit/s; 1 Gbit/s |
| K-L06-05 | Banda e latenza: definizione in una riga | Banda: quanti bit al secondo. Latenza: quanto tempo impiega un messaggio |
| K-L06-06 | Che cosa misura il ping? | Il tempo di andata e ritorno (RTT), una misura della latenza |
| K-L06-07 | Formula del tempo di trasferimento? | Dimensione in bit : velocità in bit/s (prima byte × 8) |
| K-L06-08 | Che cosa decide la velocità di un percorso? | Il tratto più lento (collo di bottiglia) |
| K-L06-09 | Che cosa vuol dire un contratto «100/20»? | 100 Mbit/s in download, 20 Mbit/s in upload |

---

<a id="l06_f"></a>
## Fonti della lezione

- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*: velocità di Ethernet e autonegoziazione.
- *The International System of Units (SI)*, BIPM, 9ª ed., 2019: prefissi decimali k, M, G, T. IEC 80000-13:2025: prefissi binari Ki, Mi, Gi.
- J. F. Kurose, K. W. Ross, *Computer Networking: A Top-Down Approach*, Pearson, 8ª ed., 2021, cap. 1.4: ritardi, throughput e collo di bottiglia.
- D. Borman e altri, *TCP Extensions for High Performance*, RFC 7323, 2014.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.1.

Velocità e latenze degli esempi sono indicative.

---

[← Lezione 5 · Esadecimale](L05_esadecimale.md) · [Indice](../README.md#indice) · [Lezione 7 · Regole condivise: protocolli e livelli →](L07_protocolli_e_livelli.md)
