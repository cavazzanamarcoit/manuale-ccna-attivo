<a id="l01"></a>
# Lezione 1 · Come usare questo libro (e come si impara davvero)

*Parte 0 · Prima di cominciare*

| | |
| --- | --- |
| **Durata** | Circa un'ora e un quarto, in una seduta sola. |
| **Ti serve** | Un quaderno (o un file) che userai per tutto il libro e una penna. |
| **Prima di questa lezione** | Niente: si comincia da qui. |
| **Esame CCNA v2.0** | Nessun obiettivo diretto. Questa lezione ti insegna a studiare tutti gli altri. |

**Alla fine di questa lezione saprai:**

1. come è fatta una lezione di questo libro e a che cosa serve ogni sua parte;
2. perché qui le domande arrivano *prima* delle spiegazioni, e come sfruttarle;
3. tre abitudini di studio che funzionano meglio del rileggere: **richiamare**, **distanziare**, **mescolare**;
4. come usare riscontri, soluzioni e carte da ripasso senza ingannare te stesso;
5. dove ti porterà il libro, fino all'esame CCNA e oltre, e preparare il tuo piano di studio.

---

<a id="l01_1"></a>
## 1.1 Il problema di oggi: «basta comprare un router nuovo»

Ti presentiamo **Marta Rossi**. Ha un'officina meccanica alla periferia della città, l'**Officina Rossi**: tre ponti sollevatori, un magazzino di ricambi, un piccolo ufficio. Nell'ufficio ci sono tre computer, una stampante e una scatoletta con le lucine che il provider ha installato anni fa e che nessuno ha più toccato.

Da qualche settimana le cose non vanno. Il preventivo a volte non si stampa, il gestionale del magazzino è lento e la videochiamata con il fornitore si blocca. Marta ha già sentito tre opinioni diverse. Il cugino dice che basta comprare un router nuovo. Il fornitore dice che è colpa del Wi-Fi. Il ragazzo del negozio di computer dice che servono «cavi migliori».

Marta non sa a chi credere, e allora chiede a **te**.

Forse sei nella sua stessa situazione: non hai mai studiato le reti, non sai che cosa sia uno switch, e la parola «subnetting» ti sembra un'altra lingua. Va benissimo. Questo libro è scritto esattamente per te. Lezione dopo lezione imparerai come funziona la rete dell'officina; poi la vedrai crescere: nuove stanze, una seconda sede, il Wi-Fi per i clienti, la sicurezza, il cloud. Alla fine saprai progettarla, configurarla e ripararla. E avrai le competenze per l'esame **CCNA** e per lavorarci davvero.

Ma prima di parlare di reti dobbiamo parlare di un'altra cosa: **come si impara**. Perché il modo in cui userai questo libro conta quasi quanto quello che c'è scritto dentro.

<a id="l01_p"></a>
### Prova a indovinare

Ogni lezione comincia con una o due domande a cui non sai ancora rispondere. Non è un trucco e non è un esame: tra poco capirai perché lo facciamo. Rispondi d'istinto, scrivendo la lettera sul quaderno.

<a id="p-l01-01"></a>
**Prova a indovinare · P-L01-01** · *previsione*

Devi ricordare bene un capitolo per un esame fra un mese. Quale di questi modi di usare un'ora di studio funziona meglio?

- **A.** Rileggere il capitolo due volte.
- **B.** Sottolineare le frasi importanti.
- **C.** Scrivere a libro chiuso ciò che ricordi.
- **D.** Copiare sul quaderno le frasi principali.

<a id="p-l01-02"></a>
**Prova a indovinare · P-L01-02** · *previsione*

Hai a disposizione tre ore per ripassare lo stesso argomento. Che cosa ti fa ricordare di più dopo un mese?

- **A.** Un'ora oggi, un'ora fra tre giorni, un'ora fra una settimana.
- **B.** Tre ore di fila la sera prima.
- **C.** È uguale: conta il tempo totale.
- **D.** Dipende solo da quanto sei bravo a memoria.

Torneremo su queste due risposte nei paragrafi 1.4 e 1.6.

> **Cosa ti serve già sapere.** Nelle altre lezioni, qui trovi tre domande lampo sulle lezioni precedenti. Questa è la prima: non ti serve nulla.

---

<a id="l01_2"></a>
## 1.2 Per chi è questo libro (e che cosa non ti serve)

Questo libro presuppone pochissimo:

- sai usare un computer: aprire un programma, salvare un file, navigare in Internet;
- conosci le quattro operazioni. La matematica che useremo, come il sistema binario, la costruiamo insieme da zero nella Parte I;
- hai voglia di provare con le mani, anche sbagliando.

**Non** ti serve:

- avere già studiato informatica o elettronica;
- conoscere l'inglese tecnico. Ogni termine inglese che incontrerai sarà spiegato, perché l'esame, gli apparati Cisco e la documentazione lo usano: impararlo fa parte del mestiere;
- possedere apparati di rete. Basta il tuo computer, più un simulatore gratuito che installerai nella prossima lezione e userai ogni giorno dalla Parte IV.

> **Nel mondo reale.** Non è raro che chi oggi lavora nelle reti abbia cominciato proprio così: senza basi, con un problema concreto da risolvere in un ufficio o in un negozio. La curiosità per «perché non funziona?» è il miglior punto di partenza possibile.

---

<a id="l01_3"></a>
## 1.3 Com'è fatta una lezione

Quasi tutte le lezioni hanno la stessa struttura (la più diversa è L68, che è una prova d'esame). Ti conviene conoscerla subito, così saprai sempre dove ti trovi e perché un certo pezzo è lì.

<a id="f-l01-01"></a>
**Figura 1.1**

![Percorso a tappe di una lezione, dal problema iniziale alle carte da ripasso. Le prime tappe servono a insegnare, quelle centrali a rafforzare, le ultime a mettere alla prova.](../figure/L01/F-L01-01.svg)

Il percorso di ogni lezione: si parte da un problema, si alternano spiegazione e prove, si chiude verificando e ripassando.

Ecco le tappe, con il motivo per cui ci sono.

| Tappa | Che cosa trovi | Perché c'è |
| --- | --- | --- |
| **Il problema di oggi** | Una scena dell'Officina Rossi, o un caso indipendente | Ti dà un motivo concreto per imparare quello che segue |
| **Prova a indovinare** | Una o due domande prima della spiegazione | Prepara la mente a cercare la risposta (paragrafo 1.4) |
| **Cosa ti serve già sapere** | Tre domande lampo sulle lezioni precedenti | Se manca un attrezzo te ne accorgi subito, e sai dove trovarlo |
| **Spiegazione a blocchi** | Testo, figure, esempi, divisi in pezzi brevi | Un concetto alla volta |
| **Ferma e prova** | Una o due domande alla fine di ogni blocco, con il riscontro a parte (paragrafo 1.7) | Controlli subito di aver capito, e fissi il concetto (paragrafo 1.5) |
| **Esempio svolto → Caso guidato → Caso tuo** | Lo stesso tipo di problema, con aiuti che diminuiscono | Passi dal guardare al fare da solo |
| **Box ricorrenti** | *Errore tipico*, *Sotto il cofano*, *Nel mondo reale*, *All'esame* | Errori da evitare, approfondimenti facoltativi, legami con il lavoro e con l'esame |
| **Laboratorio** | Un primo assaggio in L02, poi, dalla Parte IV, esercizi pratici nel simulatore | Le reti si imparano anche con le mani |
| **Spiegalo con parole tue** | Una domanda aperta | Se sai spiegarlo a qualcun altro, l'hai capito davvero |
| **Verifica** | Domande di tipo diverso, alcune su lezioni passate | Misura che cosa sai, e intanto ripassi |
| **Soluzioni ragionate** | Una spiegazione per ogni risposta, anche per quelle sbagliate | Capisci *perché* hai sbagliato, non solo *che* hai sbagliato |
| **Carte da ripasso** | Coppie domanda/risposta | Per ripassare nei giorni successivi (paragrafo 1.6) |

**I box, in breve:**

> **Errore tipico.** Un errore che fanno quasi tutti, spiegato prima che lo faccia tu.

> **Sotto il cofano.** Un approfondimento per curiosi. Puoi saltarlo alla prima lettura senza perdere il filo.

> **Nel mondo reale.** Come si presenta l'argomento nel lavoro di tutti i giorni.

> **All'esame.** Come l'argomento compare nell'esame CCNA e a che cosa stare attento.

<a id="q-l01-01"></a>
**Ferma e prova · Q-L01-01** · *scelta singola*

Stai leggendo la prima volta una lezione e trovi un box «Sotto il cofano» che non capisci bene. Che cosa conviene fare?

- **A.** Fermarti finché non l'hai capito del tutto.
- **B.** Ricominciare la lezione da capo.
- **C.** Passare alla lezione successiva.
- **D.** Saltarlo per ora e proseguire.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** I box «Sotto il cofano» sono facoltativi per definizione: bloccarti lì ti farebbe perdere il filo principale.
- **B.** Il box non contiene premesse della lezione: rileggere tutto non lo renderebbe più chiaro.
- **C.** Il box non c'entra con il resto della lezione: abbandonarla per quello significherebbe perdersi la parte essenziale.
- **D.** Giusto. Il resto della lezione non dipende da quel box. Segnalalo sul quaderno e torna a rileggerlo quando avrai finito la parte.

</details>

---

<a id="l01_4"></a>
## 1.4 Perché ti facciamo domande prima di spiegare

Torniamo alla prima pagina. Ti abbiamo chiesto di indovinare quando non potevi ancora sapere la risposta. Perché?

Gli psicologi che studiano l'apprendimento hanno osservato in molti esperimenti un fatto curioso: **provare a rispondere a una domanda prima di studiare l'argomento aiuta a ricordare meglio la risposta giusta**, *anche quando il primo tentativo è sbagliato*. Una spiegazione probabile è questa: quando hai già fatto un'ipotesi, leggi la spiegazione in modo diverso. Non scorri le righe: le *cerchi*. E quando trovi la risposta, la confronti con la tua: «ah, ecco perché non era così». Quel confronto lascia un segno.

Per questo nelle previsioni:

- **sbagliare non è un problema**, anzi: un errore fatto adesso, su carta, è un errore che non farai davanti a un cliente o all'esame;
- **non devi barare**: se vai a cercare la risposta prima di aver scelto, perdi proprio il beneficio;
- **la risposta arriva sempre**, dentro la lezione, con un commento sulle scelte più probabili.

Ed ecco la risposta a **P-L01-01**: la scelta migliore è la **C**, chiudere il libro e provare a scrivere ciò che ricordi. Ne parliamo nel prossimo paragrafo. Se avevi scelto la **A** o la **B**, sei in ottima compagnia: nei sondaggi fra studenti universitari rileggere è risultato il metodo più usato, e insieme al sottolineare è fra quelli che la ricerca giudica meno efficaci. La **D**, copiare le frasi, assomiglia al rileggere: tieni gli occhi sul testo e non fai lo sforzo di ricordare.

<a id="q-l01-02"></a>
**Ferma e prova · Q-L01-02** · *vero o falso, con motivazione*

«Se sbaglio una previsione, vuol dire che non sono portato per questa materia.» Vero o falso?

<details>
<summary>Riscontro</summary>

**Falso.** Le previsioni si fanno *prima* di avere le informazioni: sbagliarle è normale e utile. Servono a preparare la mente alla spiegazione, non a misurare il talento. Quello che conta è come rispondi *dopo* aver studiato, e soprattutto dopo qualche giorno.

</details>

---

<a id="l01_5"></a>
## 1.5 Richiamare invece di rileggere

Immagina di aver letto con attenzione una pagina sulle porte di uno switch. La rileggi: tutto sembra chiaro, familiare, «lo so». Il giorno dopo un collega ti fa una domanda su quella pagina e... il vuoto.

È una trappola in cui cadiamo tutti. Quando rileggi un testo, lo **riconosci**; e riconoscere dà una sensazione di sicurezza. Ma all'esame, o davanti alla rete dell'officina, il testo non c'è: devi **richiamare** l'informazione dalla memoria, da solo. Sono due abilità diverse, e si allena solo quella che pratichi.

La ricerca su questo punto è molto solida: **sforzarsi di ricordare** un'informazione, cioè rispondere a una domanda senza guardare, fa ricordare di più, **a distanza di giorni**, che rileggerla per lo stesso tempo. Subito dopo lo studio, invece, rileggere può sembrare altrettanto efficace, o persino di più: ed è proprio questa la trappola. Il richiamo funziona anche quando il tentativo è faticoso e incompleto. I ricercatori lo chiamano *pratica di recupero* (in inglese *retrieval practice*).

È per questo che il libro è pieno di domande: ogni «Ferma e prova» è un piccolo esercizio di richiamo. E per lo stesso motivo:

- **rispondi sempre prima di guardare il riscontro**, anche solo a mente o con una lettera sul quaderno;
- alla fine di una sessione di studio, chiudi il libro e scrivi in due minuti le tre idee principali che ricordi. Poi controlla.

> **Errore tipico · Guardare il riscontro «per vedere se avevo ragione» senza aver risposto.** Sembra innocuo, ma trasforma una domanda in una rilettura: riconosci la risposta giusta e ti convinci di averla saputa. Scrivi prima la lettera, poi vai al riscontro. Se ti accorgi di averlo fatto, nessun dramma: segna la domanda e rifalla il giorno dopo.

<a id="f-l01-02"></a>
**Figura 1.2**

![Confronto fra rileggere il libro aperto, che dà l'impressione di sapere, e scrivere a libro chiuso ciò che si ricorda, che lascia un ricordo più duraturo.](../figure/L01/F-L01-02.svg)

Riconoscere e richiamare. Rileggere allena il primo; le domande allenano il secondo, quello che serve davvero.

<a id="q-l01-03"></a>
**Ferma e prova · Q-L01-03** · *scelta singola*

Hai finito di studiare un paragrafo. Quale di queste attività è un esercizio di **richiamo**?

- **A.** Rileggere il paragrafo evidenziando le parole chiave e le definizioni.
- **B.** Guardare di nuovo la figura del paragrafo.
- **C.** Coprire il paragrafo e spiegare a voce alta che cosa dice.
- **D.** Copiare la tabella del paragrafo sul quaderno.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Evidenziare mentre rileggi tiene gli occhi sul testo: riconosci, non richiami.
- **B.** Guardare la figura è ancora riconoscimento: l'informazione è davanti a te.
- **C.** Giusto: il testo è coperto, devi recuperare le idee dalla memoria.
- **D.** Copiare è utile per avere appunti ordinati, ma non obbliga a ricordare. Diventa richiamo se la tabella la *ricostruisci* a libro chiuso e poi controlli.

</details>

---

<a id="l01_6"></a>
## 1.6 Distanziare e mescolare

Ora la risposta a **P-L01-02**: è la **A**. Tre ore distribuite su più giorni fanno ricordare molto di più, a distanza di settimane, di tre ore concentrate in una sera. È uno dei risultati più confermati della ricerca sulla memoria, e si chiama **effetto di spaziatura** (*spacing*). Se avevi risposto **B**, hai descritto il «ripassone» della sera prima: dà buoni risultati il giorno dopo, ma svanisce in fretta. La **C** sembra logica, ma i ricordi non si comportano come un salvadanaio: *quando* ripassi conta quanto *quanto*. La **D** sottovaluta il metodo: la spaziatura aiuta tutti, non solo chi «ha memoria».

Perché funziona? Una spiegazione intuitiva è questa: quando torni su un argomento dopo qualche giorno, una parte l'hai un po' dimenticata, e lo sforzo di recuperarla è proprio il richiamo del paragrafo precedente. Ripassare quando ricordi ancora tutto perfettamente serve molto meno.

<a id="f-l01-03"></a>
**Figura 1.3**

![Grafico illustrativo: senza ripasso il ricordo cala rapidamente; con ripassi a 1, 3, 7 e 14 giorni il ricordo risale ogni volta e cala sempre più lentamente.](../figure/L01/F-L01-03.svg)

Senza ripasso il ricordo cala in fretta. Ogni ripasso distanziato lo riporta su, e dopo ogni ripasso cala più lentamente. Curve illustrative, non dati di un esperimento.

C'è una seconda abitudine, sorella della prima: **mescolare** (*interleaving*). Quando ti eserciti, invece di fare venti esercizi tutti uguali di fila, alterna tipi diversi: un po' di indirizzi, un po' di switch, un po' di routing. All'inizio è più faticoso e sembra di andare peggio, ma impari una cosa preziosa: **riconoscere quale strumento serve**, che è proprio quello che ti chiederanno all'esame e nel lavoro. Nessuno ti dirà mai «questo è un problema di subnetting»: lo dovrai capire tu.

Ecco come il libro mette in pratica queste due abitudini:

- **le verifiche di fine lezione mescolano** domande sulla lezione e domande su lezioni precedenti, circa una su tre;
- **le carte da ripasso** sono fatte per essere riprese a distanza: il giorno dopo, dopo tre giorni, dopo una settimana, dopo due;
- **le lezioni finali** (Parte X) mescolano tutto, come succede nella realtà.

<a id="es-l01-01"></a>
**Esempio svolto · ES-L01-01** · usare le carte

Hai finito la lezione 15 il lunedì. Ecco come Marco, un altro lettore del libro, usa le sue carte:

1. **Lunedì**: copia le 9 carte della lezione su cartoncini (oppure in un'app per flashcard). Sul retro scrive la risposta.
2. **Martedì** (dopo 1 giorno): prende i cartoncini, legge la domanda, risponde *a voce o per iscritto*, poi gira. Quelle giuste vanno nella scatola «fra 3 giorni»; quelle sbagliate restano in «domani».
3. **Venerdì** (3 giorni dopo martedì): ripete con la scatola «fra 3 giorni». Le giuste passano a «fra una settimana», le sbagliate tornano a «domani».
4. **E così via**: ogni carta giusta sale di una scatola, con un intervallo più lungo; ogni carta sbagliata torna all'inizio.

Per sapere che cosa fare ogni giorno, su ogni scatola (o su ogni carta) scrivi la data del prossimo ripasso: ogni giorno prendi soltanto le carte «scadute». Così le carte che conosci bene le rivedi di rado, e quelle difficili spesso. Di solito bastano dieci minuti al giorno. È una versione semplificata del sistema reso popolare negli anni Settanta dal giornalista e divulgatore Sebastian Leitner.

<a id="f-l01-04"></a>
**Figura 1.4**

![Quattro scatole con intervalli crescenti. Una carta risposta bene avanza alla scatola successiva; una carta sbagliata torna alla prima.](../figure/L01/F-L01-04.svg)

Le scatole delle carte. Una risposta giusta sposta la carta nella scatola successiva, con un intervallo più lungo; una sbagliata la riporta alla prima.

<a id="cg-l01-01"></a>
**Caso guidato · CG-L01-01** · dove va la carta?

Completa: una carta è nella scatola «fra 1 settimana». Oggi la ripassi e **sbagli**. Va nella scatola **____**. Domani la ripassi e rispondi **giusto**: va nella scatola **____**.

<details>
<summary>Riscontro</summary>

Dopo l'errore torna in **«domani»**. Domani, con la risposta giusta, passa in **«fra 3 giorni»**. Ogni carta sbagliata riparte dall'inizio, anche se prima era avanti.

</details>

<a id="q-l01-04"></a>
**Ferma e prova · Q-L01-04** · *scelta singola*

Quale di queste sessioni di esercizio applica meglio il principio del **mescolare**?

- **A.** Venti esercizi di subnetting, switch e routing, in ordine casuale.
- **B.** Venti esercizi di subnetting di fila.
- **C.** Rileggere tre lezioni diverse.
- **D.** Un solo esercizio molto lungo.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: alternare tipi diversi obbliga a riconoscere ogni volta il problema.
- **B.** Venti esercizi uguali allenano il procedimento, ma non la capacità di capire *quale* procedimento serve.
- **C.** Rileggere non è esercitarsi, e non obbliga a richiamare.
- **D.** Un esercizio lungo può essere ottimo, ma da solo non alterna tipi diversi di problema.

</details>

---

<a id="l01_7"></a>
## 1.7 Riscontri e soluzioni: usarli senza ingannarsi

Ogni «Ferma e prova» ha il suo **riscontro**, tenuto separato dalla domanda perché l'occhio non ci cada prima del tempo. Sullo schermo è nascosto sotto la domanda, e sei tu ad aprirlo. Nel libro stampato e nel PDF sta in fondo alla lezione: accanto alla domanda trovi il numero di pagina a cui andare. In fondo alla lezione ci sono sempre anche le **soluzioni ragionate** della verifica. Ecco come usarli bene.

**1. Rispondi prima, sempre.** Scrivi la lettera o il risultato. Lo abbiamo già detto, ma è la regola più importante.

**2. Annota quanto sei sicuro.** Accanto a ogni risposta scrivi una di queste tre parole: *sicuro*, *incerto*, *a caso*. Una risposta giusta data «a caso» **non** è una cosa che sai: trattala come una risposta sbagliata e mettila nel ripasso.

**3. Leggi anche i commenti alle risposte sbagliate.** In questo libro ogni alternativa ha la sua spiegazione. Leggila anche se hai risposto giusto: spesso scopri un errore che stavi per fare, o un dettaglio che non avevi considerato.

**4. Quando ti blocchi, tieni traccia.** Se un caso non ti viene, non ricopiare la soluzione. Scrivi sul quaderno:
- *dove* ti sei bloccato (il primo passaggio che non sapevi fare);
- *quale aiuto* hai usato (il riscontro, un rimando, un paragrafo riletto);
- *il nuovo tentativo*, il giorno dopo, su un caso simile ma con numeri diversi.

<a id="f-l01-05"></a>
**Figura 1.5**

![Tabella del quaderno di bordo con identificativo della domanda, risposta data, grado di sicurezza, esito, punto di blocco con l'aiuto usato e data del nuovo tentativo.](../figure/L01/F-L01-05.svg)

Una pagina del quaderno di bordo: la risposta, la sicurezza, l'esito e, quando serve, il blocco e il nuovo tentativo.

> **All'esame.** Libri, appunti e telefono restano fuori: hai solo la tua testa. Ogni volta che ti alleni rispondendo «a libro chiuso» e annotando la sicurezza, ti stai già preparando a quella situazione. Le simulazioni della lezione [L68](L68_verso_esame.md) funzionano proprio così.

<a id="q-l01-05"></a>
**Ferma e prova · Q-L01-05** · *scelta singola*

Rispondi giusto a una domanda, ma sul quaderno avevi scritto «a caso». Che cosa fai?

- **A.** Niente: la risposta è giusta.
- **B.** La consideri da ripassare, come se fosse sbagliata.
- **C.** Cancelli «a caso» e scrivi «sicuro», visto che era giusta.
- **D.** Salti le domande simili, perché le sai.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Una risposta indovinata non dimostra che tu sappia l'argomento: la prossima volta potrebbe andare diversamente.
- **B.** Giusto: va ripassata finché non diventa una risposta «sicura» e giusta.
- **C.** Correggere la sicurezza dopo aver visto la soluzione toglie al quaderno tutta la sua utilità.
- **D.** Proprio quelle domande hanno bisogno di altro esercizio.

</details>

---

<a id="l01_8"></a>
## 1.8 Dove ti porta il libro

Il libro è diviso in dodici parti e segue la crescita della rete dell'Officina Rossi. All'inizio ti prendiamo per mano, con molti esempi e aiuti. Parte dopo parte ti lasceremo più spazio, fino a farti lavorare da solo, come un professionista.

<a id="f-l01-06"></a>
**Figura 1.6**

![Sei schemi in sequenza mostrano la rete dell'officina che cresce: dall'ufficio con tre PC fino a più sedi con Wi-Fi, sicurezza, server virtualizzati, cloud e automazione.](../figure/L01/F-L01-06.svg)

La rete dell'Officina Rossi cresce insieme a te: dai tre PC dell'ufficio a più sedi, con Wi-Fi, sicurezza, cloud e automazione.

| Parte | Titolo | Che cosa imparerai |
| --- | --- | --- |
| 0 | Prima di cominciare | Come studiare e come preparare il laboratorio |
| I | Il linguaggio delle macchine | Che cos'è una rete; bit, numeri binari ed esadecimali; misure e velocità |
| II | Come viaggiano i messaggi | Protocolli e livelli; cavi, fibra ed Ethernet; come lavora uno switch |
| III | Indirizzi e destinazioni | IPv4, subnetting, IPv6, ARP, ping, TCP e UDP |
| IV | Le mani sugli apparati | Configurare switch Cisco: VLAN, trunk, Spanning Tree, EtherChannel |
| V | Trovare la strada | Router, routing statico, OSPF, gateway ridondanti |
| VI | Servizi che fanno funzionare tutto | DHCP, DNS, NAT, log, monitoraggio, backup delle configurazioni |
| VII | Senza fili | Wi-Fi: radio, architetture, sicurezza, problemi dei client |
| VIII | Difendere la rete | Sicurezza: accessi, ACL, protezioni dello switch, VPN |
| IX | La rete moderna | Virtualizzazione, cloud, automazione con Ansible, intelligenza artificiale |
| X | Mettere tutto insieme | Metodo di diagnosi, progetto completo, laboratori, simulazioni d'esame |
| XI | Oltre l'esame | BGP, QoS, SD-WAN, sicurezza avanzata, Python, il mestiere |

Molte di queste sigle oggi non ti dicono nulla, ed è giusto così: ognuna arriverà al momento suo, spiegata da zero.

**L'esame CCNA.** CCNA (*Cisco Certified Network Associate*) è una certificazione di livello associate, che copre le basi delle reti. La rilascia Cisco, uno dei maggiori produttori di apparati di rete per le aziende. Si ottiene superando un esame: il **200-301**. Questo libro segue la **versione 2.0** del programma ufficiale, valida per chi sostiene l'esame **dal 3 febbraio 2027**. Fino al 2 febbraio 2027 si sostiene ancora la versione 1.1, che ha un programma diverso: tienine conto quando prenoti. L'esame dura 120 minuti e il programma si divide in cinque aree. Il peso di ciascuna sul totale è indicato da Cisco:

| Area dell'esame | Peso |
| --- | --- |
| Infrastruttura di rete e connettività | 25% |
| Switching e accesso alla rete | 25% |
| Routing IP | 20% |
| Servizi di rete e sicurezza | 20% |
| AI, operazioni e gestione della rete | 10% |

All'inizio di ogni lezione trovi gli obiettivi d'esame che tratta, e in appendice c'è una mappa completa obiettivo per obiettivo.

> **Nel mondo reale.** La certificazione apre porte, ma chi assume guarda soprattutto se sai ragionare davanti a un problema vero. Per questo il libro non si ferma alle domande d'esame: ti fa progettare, sbagliare in laboratorio e riparare, e nell'ultima parte ti porta oltre il programma.

<a id="q-l01-06"></a>
**Ferma e prova · Q-L01-06** · *scelta singola*

In quale parte del libro imparerai a configurare per la prima volta uno switch Cisco?

- **A.** Parte I
- **B.** Parte III
- **C.** Parte IV
- **D.** Parte IX

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** La Parte I costruisce il linguaggio di base (bit, numeri, misure): niente apparati.
- **B.** La Parte III tratta gli indirizzi. Gli esercizi si fanno su carta e sul tuo PC.
- **C.** Giusto: «Le mani sugli apparati».
- **D.** Nella Parte IX gli switch si gestiscono con l'automazione, ma la prima configurazione arriva molto prima.

</details>

---

<a id="l01_9"></a>
## 1.9 Il tuo piano di studio

Un libro come questo non si legge in un weekend. Contiene 76 lezioni: quasi tutte richiedono da una a tre ore, tre ne richiedono di più. La durata è scritta all'inizio di ognuna, e spesso comprende già il laboratorio. A questo tempo aggiungi quello per il ripasso. Meglio saperlo subito, e organizzarsi.

Ecco un ritmo che funziona per molte persone che lavorano o studiano:

- **4–5 sedute a settimana da 45–60 minuti**, invece di una maratona nel weekend: è la spaziatura del paragrafo 1.6 applicata alla tua agenda;
- **10 minuti al giorno di carte**, anche nei giorni senza lezione;
- **una seduta su cinque dedicata al ripasso**: rifai le verifiche delle lezioni passate (a libro chiuso!) e i casi che ti avevano bloccato;
- **una pausa alla fine di ogni parte**, per rifare le domande segnate «incerto» o «a caso».

Con questo ritmo ci vogliono diversi mesi per arrivare in fondo, ed è normale. Se hai più tempo puoi andare più veloce; se ne hai meno, rallenta, ma **non saltare il ripasso**: è la parte che fa restare le cose.

<a id="a-l01-01"></a>
**Attività · A-L01-01** · prepara il tuo kit di studio

1. Prendi un quaderno o crea un documento: sarà il tuo **quaderno di bordo** per tutto il libro. Nella prima pagina scrivi la data di oggi e perché hai cominciato questo libro, in una o due frasi.
2. Decidi come terrai le **carte**: cartoncini e quattro scatole (o buste), oppure un'app per flashcard con ripetizione dilazionata.
3. Scrivi il tuo **piano**: in quali giorni e a che ora studierai, per quanto tempo. Sii realista: meglio 4 sedute che fai davvero che 7 che salti.
4. Fai la verifica di questa lezione (paragrafo 1.11), annotando la sicurezza di ogni risposta. È la prima pagina vera del quaderno.

<details>
<summary>Che cosa aspettarsi</summary>

Non esiste un piano giusto per tutti. Un buon piano ha giorni e orari precisi («martedì e giovedì alle 21, sabato alle 10»), non intenzioni vaghe («studierò quando posso»). Prevede anche il ripasso e un po' di margine per le settimane difficili. Rivedilo dopo un mese: se non lo stai rispettando, non è un fallimento, è un'informazione. Adattalo.

</details>

---

<a id="l01_10"></a>
## 1.10 Spiegalo con parole tue

<a id="e-l01-01"></a>
**Spiegalo con parole tue · E-L01-01** · *risposta aperta*

Un amico ti dice: «Io studio rileggendo il libro tre volte la sera prima, e mi sembra di sapere tutto». In 4–6 righe, spiegagli perché potrebbe avere una brutta sorpresa e che cosa gli consiglieresti di fare invece.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- distingue **riconoscere** (rileggendo, «mi sembra di sapere») da **richiamare** (rispondere senza il libro);
- cita la **spaziatura**: tutto la sera prima svanisce in fretta;
- propone almeno un'alternativa concreta: domande a libro chiuso, carte, ripassi distribuiti nei giorni.

**Esempio:** «Quando rileggi, il testo ti sembra familiare e pensi di saperlo; ma all'esame il libro non c'è e devi tirare fuori le cose da solo, che è un'altra abilità. In più, quello che studi tutto in una sera lo dimentichi presto. Prova invece a chiudere il libro e rispondere alle domande, a fare delle carte e a ripassarle dopo un giorno, tre giorni, una settimana. All'inizio sembra più faticoso, ma ricorderai molto di più.»

</details>

---

<a id="l01_r"></a>
## Riepilogo

- Ogni lezione segue lo stesso percorso: problema, previsione, prerequisiti, spiegazione con «Ferma e prova», esempi con aiuti decrescenti, verifica, soluzioni, carte.
- **Prevedere prima di studiare** prepara la mente: anche le previsioni sbagliate aiutano.
- **Richiamare batte rileggere.** Rispondi sempre prima di guardare un riscontro.
- **Distanziare** i ripassi (1 giorno, 3 giorni, 1 settimana, 2 settimane) e **mescolare** i tipi di esercizio fanno ricordare di più e riconoscere il problema giusto.
- Annota la **sicurezza** di ogni risposta: le giuste «a caso» vanno ripassate.
- Quando ti blocchi, registra **dove**, **quale aiuto** hai usato e **il nuovo tentativo**.
- Il libro ti porta dal livello zero all'esame CCNA v2.0 e oltre, seguendo la rete dell'Officina Rossi.

---

<a id="l01_v"></a>
## 1.11 Verifica della lezione

Dieci domande. In questa prima lezione non ci sono domande su lezioni precedenti, perché non ce ne sono: dalla prossima, circa una domanda su tre riguarderà le lezioni passate. Rispondi a tutte prima di guardare le soluzioni, e annota la sicurezza.

<a id="v-l01-01"></a>
### V-L01-01 · scelta singola

A che cosa serve, soprattutto, la tappa «Prova a indovinare»?

- **A.** A misurare quanto sei preparato prima della lezione.
- **B.** A decidere se puoi saltare la lezione.
- **C.** A ripassare la lezione precedente.
- **D.** A preparare la mente a cercare la risposta durante la spiegazione.

<a id="v-l01-02"></a>
### V-L01-02 · vero o falso, con motivazione

«Se dopo aver riletto un paragrafo mi sembra tutto chiaro, posso considerarlo imparato.»

<a id="v-l01-03"></a>
### V-L01-03 · scelta multipla (più risposte giuste)

Quali di queste attività sono esercizi di **richiamo**? Seleziona tutte le risposte corrette.

- **A.** Rispondere a un «Ferma e prova» prima di guardare il riscontro.
- **B.** Evidenziare le definizioni importanti.
- **C.** Scrivere a libro chiuso le tre idee principali della lezione.
- **D.** Ripassare le carte leggendo la domanda e rispondendo prima di girarle.
- **E.** Leggere le soluzioni ragionate di una verifica che non hai fatto.

<a id="v-l01-04"></a>
### V-L01-04 · riordino

Metti in ordine gli intervalli delle scatole per le carte, dal più breve al più lungo.

- **A.** Fra 1 settimana
- **B.** Domani
- **C.** Fra 2 settimane
- **D.** Fra 3 giorni

<a id="v-l01-05"></a>
### V-L01-05 · scenario

Giulia ha studiato il subnetting per due ore filate e ha fatto 30 esercizi uguali, tutti giusti. Una settimana dopo, in una verifica mista, non riconosce che una domanda richiede proprio il subnetting e sbaglia. Quale principio le è mancato? Che cosa le consiglieresti?

<a id="v-l01-06"></a>
### V-L01-06 · scelta singola

Quale box puoi saltare alla prima lettura senza perdere il filo della lezione?

- **A.** Errore tipico
- **B.** Sotto il cofano
- **C.** All'esame
- **D.** Ferma e prova

<a id="v-l01-07"></a>
### V-L01-07 · abbinamento

Abbina ogni tappa della lezione alla sua funzione principale.

| Tappa | | Funzione |
| --- | --- | --- |
| 1. Prova a indovinare | | a. Controllare di avere gli attrezzi delle lezioni precedenti |
| 2. Cosa ti serve già sapere | | b. Ripassare a distanza di giorni |
| 3. Caso guidato | | c. Preparare la mente prima della spiegazione |
| 4. Carte da ripasso | | d. Passare dall'esempio al fare da soli, con un aiuto |

<a id="v-l01-08"></a>
### V-L01-08 · trova l'errore

Ecco il piano di studio di Paolo. Trova i due punti più deboli e correggili.

> «Studio tutto il sabato, dalle 9 alle 18. Leggo una parte intera, poi la rileggo la domenica mattina. Le carte non le faccio perché perdo tempo.»

<a id="v-l01-09"></a>
### V-L01-09 · scelta singola

Che cosa indica il numero «200-301»?

- **A.** Il codice dell'esame CCNA.
- **B.** Il numero di domande dell'esame CCNA.
- **C.** Il punteggio minimo per superare l'esame.
- **D.** I minuti a disposizione per l'esame.

<a id="v-l01-10"></a>
### V-L01-10 · risposta aperta

Un caso guidato ti ha bloccato al terzo passaggio. Descrivi che cosa scrivi sul quaderno di bordo e che cosa fai il giorno dopo.

---

<a id="l01_s"></a>
## 1.12 Soluzioni ragionate

<a id="s-v-l01-01"></a>
### Soluzione V-L01-01

**Risposta corretta: D.**

- **A.** La previsione non misura la preparazione: la fai apposta *prima* di avere le informazioni.
- **B.** Nessuna previsione serve a saltare una lezione: anche chi indovina impara dalla spiegazione il *perché*.
- **C.** Il ripasso delle lezioni precedenti si fa con «Cosa ti serve già sapere» e con le verifiche miste.
- **D.** Corretta: avere un'ipotesi ti fa leggere la spiegazione cercando la risposta, e il confronto ti aiuta a ricordare.

<a id="s-v-l01-02"></a>
### Soluzione V-L01-02

**Falso.** Rileggendo **riconosci** il testo, e questo dà una sensazione di sicurezza che può ingannare. Per sapere se l'hai imparato, chiudi il libro e prova a **richiamare**: rispondi a una domanda o spiega il paragrafo a voce. Se ci riesci, e ci riesci ancora qualche giorno dopo, allora l'hai imparato. Rileggi [1.5](#l01_5).

<a id="s-v-l01-03"></a>
### Soluzione V-L01-03

**Risposte corrette: A, C, D.**

- **A.** Corretta: rispondi senza vedere la soluzione.
- **B.** Evidenziare è un'attività sul testo aperto: riconoscimento.
- **C.** Corretta: è l'esercizio di richiamo più semplice e potente.
- **D.** Corretta: rispondi prima di vedere il retro.
- **E.** Leggere soluzioni senza aver risposto è una rilettura, non un richiamo.

<a id="s-v-l01-04"></a>
### Soluzione V-L01-04

**Ordine corretto: B, D, A, C** (domani, fra 3 giorni, fra 1 settimana, fra 2 settimane). Gli intervalli crescono perché, ogni volta che ricordi una carta, il ricordo diventa più stabile e può aspettare di più prima del ripasso successivo.

<a id="s-v-l01-05"></a>
### Soluzione V-L01-05

Le è mancato soprattutto il **mescolare**. Trenta esercizi identici le hanno insegnato il *procedimento*, ma non a *riconoscere quando serve*: nella sessione sapeva già che ogni esercizio era di subnetting. Ha pesato anche la mancanza di **spaziatura**: due ore filate, nessun ripasso nei giorni successivi.
**Consiglio:** alternare esercizi di tipo diverso e distribuirli in più giorni, per esempio dieci minuti di subnetting dentro ogni sessione dedicata ad altri argomenti.

<a id="s-v-l01-06"></a>
### Soluzione V-L01-06

**Risposta corretta: B.**

- **A.** Gli errori tipici sono parte della spiegazione: ti evitano di sbagliare proprio dove sbagliano tutti.
- **B.** Corretta: «Sotto il cofano» è facoltativo per definizione.
- **C.** «All'esame» si può leggere anche dopo, ma contiene consigli pratici che conviene non perdere.
- **D.** Il «Ferma e prova» è il cuore del metodo: saltarlo significa rinunciare al richiamo.

<a id="s-v-l01-07"></a>
### Soluzione V-L01-07

**1-c, 2-a, 3-d, 4-b.**

<a id="s-v-l01-08"></a>
### Soluzione V-L01-08

I punti deboli principali sono due.

1. **Tutto concentrato in un giorno**: nove ore il sabato, senza spaziatura. Meglio dividere lo stesso tempo in 4–5 sedute durante la settimana.
2. **Rilettura invece di richiamo, e niente carte**: la domenica rilegge, quindi riconosce, e rinuncia al ripasso distanziato. Meglio fare le verifiche a libro chiuso e ripassare le carte dieci minuti al giorno.

Se hai indicato anche «legge una parte intera tutta insieme», hai colto un altro aspetto: dividere lo studio in sedute più brevi permette di distribuirlo nei giorni e di fare richiamo fra una seduta e l'altra.

<a id="s-v-l01-09"></a>
### Soluzione V-L01-09

**Risposta corretta: A.**

- **A.** Corretta: 200-301 è il codice dell'esame. Superarlo dà la certificazione CCNA.
- **B.** Il numero non indica le domande: Cisco non lo usa per questo.
- **C.** Il punteggio non fa parte del codice.
- **D.** La durata, secondo il programma ufficiale, è di 120 minuti; non c'entra con il codice.

<a id="s-v-l01-10"></a>
### Soluzione V-L01-10

Una buona risposta contiene:

- **sul quaderno:** l'ID del caso, il **passaggio** preciso in cui ti sei bloccato (il terzo, con una frase su che cosa non sapevi fare), **l'aiuto** usato (il riscontro di quel passaggio, un paragrafo riletto, un rimando a una lezione precedente);
- **il giorno dopo:** un **nuovo tentativo** su un caso simile ma con dati diversi (per esempio il «Caso tuo» della lezione, o una domanda della verifica), senza aiuti, annotando l'esito.

Non basta ricopiare la soluzione: l'obiettivo è riuscire *da solo* su un caso nuovo.

---

<a id="l01_k"></a>
## 1.13 Carte da ripasso

Le tue prime carte. Copiale, e ripassale domani.

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L01-01 | Perché in ogni lezione si risponde a una domanda prima della spiegazione? | Prevedere prepara la mente a cercare la risposta e aiuta a ricordarla, anche se la previsione era sbagliata |
| K-L01-02 | Qual è la differenza fra riconoscere e richiamare? | Riconoscere: il testo è davanti a te e ti sembra familiare. Richiamare: tiri fuori l'informazione dalla memoria, senza testo |
| K-L01-03 | Che cos'è l'effetto di spaziatura? | Lo stesso tempo di studio, distribuito in più giorni, fa ricordare più a lungo che concentrato in una volta |
| K-L01-04 | Perché mescolare tipi diversi di esercizio? | Per imparare a riconoscere quale procedimento serve, come all'esame e nel lavoro |
| K-L01-05 | Che cosa fai con una risposta giusta data «a caso»? | La tratti come sbagliata e la ripassi |
| K-L01-06 | Quando ti blocchi in un caso, che cosa annoti? | Dove ti sei bloccato, quale aiuto hai usato, il nuovo tentativo su un caso simile |
| K-L01-07 | Quali sono gli intervalli delle quattro scatole delle carte? | Domani, fra 3 giorni, fra 1 settimana, fra 2 settimane |

---

<a id="l01_f"></a>
## Fonti della lezione

- J. Dunlosky, K. A. Rawson, E. J. Marsh, M. J. Nathan, D. T. Willingham, *Improving Students' Learning With Effective Learning Techniques*, Psychological Science in the Public Interest 14(1), 2013: utilità alta della pratica di recupero e della pratica distribuita, bassa di rilettura e sottolineatura.
- H. L. Roediger III, J. D. Karpicke, *Test-Enhanced Learning*, Psychological Science 17(3), 2006: effetto del richiamo rispetto alla rilettura.
- N. J. Cepeda e altri, *Distributed Practice in Verbal Recall Tasks: A Review and Quantitative Synthesis*, Psychological Bulletin 132(3), 2006: effetto di spaziatura.
- D. Rohrer, K. Taylor, *The shuffling of mathematics problems improves learning*, Instructional Science 35, 2007: esercizio intrecciato (*interleaving*).
- N. Kornell, M. J. Hays, R. A. Bjork, *Unsuccessful Retrieval Attempts Enhance Subsequent Learning*, Journal of Experimental Psychology: Learning, Memory, and Cognition 35(4), 2009: tentativi sbagliati prima dello studio (coppie di parole).
- L. E. Richland, N. Kornell, L. S. Kao, *The Pretesting Effect: Do Unsuccessful Retrieval Attempts Enhance Learning?*, Journal of Experimental Psychology: Applied 15(3), 2009: domande prima di leggere un testo.
- J. D. Karpicke, A. C. Butler, H. L. Roediger III, *Metacognitive strategies in student learning: Do students practise retrieval when they study on their own?*, Memory 17(4), 2009: rileggere come strategia più usata dagli studenti.
- S. Leitner, *So lernt man lernen*, 1972: il sistema delle scatole, qui in forma semplificata con intervalli fissi.
- Cisco, *200-301 CCNA v2.0 Exam Topics*: durata, aree e pesi.
- Cisco, *CCNA*, pagina della certificazione: date delle versioni 1.1 e 2.0.
- Cisco, *Exam, Testing, and Certification Policies*, <https://www.cisco.com/site/us/en/learn/training-certifications/exams/policies.html>: all'esame non si portano appunti, documenti o telefono.

Marta, Marco, Giulia, Paolo e l'Officina Rossi sono inventati.

---

[Indice](../README.md#indice) · [Lezione 2 · Il tuo laboratorio →](L02_il_tuo_laboratorio.md)
