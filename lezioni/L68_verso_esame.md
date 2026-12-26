<a id="l68"></a>
# Lezione 68 · Verso l'esame: simulazioni

*Parte X · Mettere tutto insieme*

| | |
| --- | --- |
| **Durata** | Circa otto ore, in almeno quattro giornate diverse: un'ora per i paragrafi 68.1–68.5, due ore per ciascuna prova, il resto per le correzioni. Non fare tutto di seguito. |
| **Ti serve** | Quaderno, penna, un foglio bianco per i calcoli, un orologio e due mezze giornate tranquille. Niente calcolatrice durante le prove. |
| **Prima di questa lezione** | Tutte le lezioni fino alla [L67](L67_documentazione.md#l67), in particolare il metodo di troubleshooting di [L65](L65_troubleshooting.md#l65). Se una parte è ancora debole, ripassala prima: la simulazione misura, non insegna da zero. |
| **Esame CCNA v2.0** | Tutti i cinque domini e tutti i 29 obiettivi del programma ufficiale. |

**Alla fine di questa lezione saprai:**

1. dire che cosa è ufficiale, sull'esame, e che cosa invece va controllato di persona sul sito di Cisco;
2. leggere una domanda cominciando da ciò che chiede, e scartare le alternative con un motivo;
3. fare una prova di 60 domande con tempi e condizioni simili a un esame;
4. correggere la prova per dominio e trasformare gli errori in un piano di ripasso.

---

<a id="l68_1"></a>
## 68.1 Il problema di oggi: sapere e saperlo dimostrare

Hai configurato VLAN, instradato fra sedi, letto log, progettato una rete. Se Marta ti chiede perché un PC non naviga, sai da dove cominciare, e se non ricordi un comando lo cerchi.

All'esame cambiano tre cose. Il **tempo** è limitato. Il **libro** non c'è. E le domande arrivano **mescolate**: una sulla fibra, una su OSPF, una su un record DNS, senza il titolo di un capitolo a suggerirti l'argomento. Sono tre abilità diverse dal sapere le cose, e si allenano a parte. Questa lezione serve a quello: due prove complete, **A** e **B**, con le soluzioni ragionate e un metodo per usare bene gli errori.

<a id="l68_p"></a>
### Prova a indovinare

<a id="p-l68-01"></a>
**Prova a indovinare · P-L68-01** · *previsione*

Finita una simulazione, hai poco tempo per ripassare. Da quali domande ti conviene cominciare?

- **A.** Da quelle sbagliate che avevi segnato «a caso».
- **B.** Da quelle sbagliate che avevi segnato «sicuro».
- **C.** Da quelle giuste che avevi segnato «incerto».
- **D.** Da tutte, in ordine di numero.

La risposta arriva nel paragrafo 68.4.

<a id="l68_r"></a>
### Cosa ti serve già sapere

<a id="r-l68-01"></a>
**Controllo lampo · R-L68-01**

Perché rispondere a una domanda prima di guardare la soluzione vale più che rileggere il capitolo?

<details>
<summary>Riscontro</summary>

Perché **richiamare** un'informazione dalla memoria la rinforza e ti dice se c'è davvero; rileggendo, il testo sembra familiare anche quando non sapresti ripeterlo. Rileggi [1.5 in L01](L01_come_usare_il_libro.md#l01_5).

</details>

<a id="r-l68-02"></a>
**Controllo lampo · R-L68-02**

Sul quaderno di bordo, oltre alla risposta, che cosa annoti accanto a ogni domanda, e quando?

<details>
<summary>Riscontro</summary>

La **sicurezza**: «sicuro», «incerto» o «a caso». La scrivi **prima** di conoscere la soluzione: dopo, ti sembrerà sempre di averlo saputo. Rileggi [1.7 in L01](L01_come_usare_il_libro.md#l01_7).

</details>

---

<a id="l68_2"></a>
## 68.2 Che cosa si sa dell'esame

Sull'esame girano molti numeri: quante domande, quale punteggio per passare, quante simulazioni. Qui trovi solo ciò che risulta da fonti di Cisco, lette il **20 dicembre 2026**. Il resto è segnato come da controllare: le regole cambiano, e prima di iscriverti devi comunque passare dal sito ufficiale.

<a id="t-l68-01"></a>
**Tabella 68.1 · T-L68-01** · i fatti ufficiali

| Voce | Che cosa dice Cisco | Dove |
| --- | --- | --- |
| Nome e codice | *Implementing and Administering Cisco Solutions*, 200-301 CCNA v2.0 | programma d'esame |
| Durata | **120 minuti** | programma d'esame |
| Contenuto | cinque domini, con i pesi della tabella 68.3. Il programma è una «guida generale»: possono comparire argomenti collegati | programma d'esame |
| AI | può essere chiesto di **valutare** output e raccomandazioni di AI agentica e assistenti di rete | programma d'esame |
| Tipi di domande | formati vari, fra cui **domande pratiche** (*performance-based*), **scelta multipla** e **trascinamento** (*drag-and-drop*) | pagina della certificazione |
| Calendario | ultimo giorno della v1.1: 2 febbraio 2027; primo giorno della v2.0: **3 febbraio 2027** | pagina della certificazione |
| Lingue della v2.0 | inglese e giapponese | pagina della certificazione |
| Prezzo | 300 dollari USA, o crediti *Cisco Learning Credits* | pagina della certificazione |
| Requisiti | nessun esame richiesto prima | pagina della certificazione |
| Iscrizione | dal portale *Cisco Certification Tracker*; gli esami si tengono con Pearson VUE | pagina della certificazione |
| Documenti | due documenti d'identità firmati, di cui uno ufficiale con fotografia | regolamento degli esami |
| Se non lo superi | si può riprovare dopo **cinque giorni** di calendario, contati dal giorno successivo | regolamento degli esami |
| Punteggio per passare | Cisco **non lo pubblica**, perché può cambiare da un esame all'altro | regolamento degli esami |

**Da controllare sul sito ufficiale, prima di iscriverti:**

- il **numero di domande**: non compare nelle pagine ufficiali che abbiamo letto;
- se durante l'esame si può **tornare** a una domanda già confermata;
- come vengono valutate le risposte **parziali** nelle domande con più scelte;
- l'esame da casa: se è disponibile dove vivi, e con quali regole;
- prezzo, tasse, lingue ed eventuale tempo aggiuntivo: possono cambiare.

> **Le nostre simulazioni non sono l'esame.** Hanno **60 domande** perché l'abbiamo deciso noi: è una lunghezza che permette di rispettare i pesi dei domini e di stare in due ore. Non dice nulla sul numero di domande dell'esame vero. Anche le domande sono nate da questo manuale, non da esami reali: non troverai «la stessa domanda» all'esame, e diffida di chi te la promette.

L'esame non è previsto in italiano. Per questo, in tutto il libro, accanto ai termini italiani hai trovato quelli inglesi. Ecco le formule che si incontrano più spesso nelle domande in inglese.

<a id="t-l68-02"></a>
**Tabella 68.2 · T-L68-02** · le parole delle domande

| In inglese | Vuol dire | Che cosa fare |
| --- | --- | --- |
| *Refer to the exhibit* | guarda la figura o l'output | leggi **prima** la domanda, poi l'output |
| *Which **two** …* / *Choose two* | scegli esattamente due | conta le risposte prima di confermare |
| *most likely* | la causa più probabile | più alternative sono possibili: cerca quella che spiega **tutti** gli indizi |
| *first* | la prima cosa da fare | conta l'ordine, non solo se l'azione è utile |
| *must* / *requirement* | vincolo obbligatorio | scarta tutto ciò che lo viola, anche se funziona |
| *without* / *least* | con una rinuncia o il minimo | la soluzione che funziona ma fa di più è sbagliata |
| *drag and drop* | abbina o metti in ordine | comincia dalle coppie sicure |

<a id="q-l68-01"></a>
**Ferma e prova · Q-L68-01** · *scelta singola*

Su un forum leggi: «Il CCNA si passa con 825 punti». Come tratti questa informazione?

- **A.** È ufficiale: lo scrivono in tanti.
- **B.** È un'opinione: Cisco non pubblica il punteggio per passare.
- **C.** È falsa: per passare bisogna rispondere a tutto.
- **D.** È ufficiale, ma vale solo per la v2.0.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Il numero di persone che lo ripetono non ne fa una fonte.
- **B.** Corretta. Non puoi preparare «il minimo per passare», perché non sai quale sia: puoi preparare gli obiettivi.
- **C.** Nessuna fonte ufficiale lo dice.
- **D.** Il regolamento vale in generale: i punteggi possono cambiare da un esame all'altro e non vengono pubblicati.

Rileggi la tabella 68.1.

</details>

---

<a id="l68_3"></a>
## 68.3 Come leggere una domanda

Molti errori non nascono da ciò che non sai, ma da una domanda letta a metà. Ecco un metodo in cinque passi. All'inizio rallenta; dopo una ventina di domande diventa automatico.

1. **Parti dalla fine.** Leggi prima la richiesta («Qual è la causa più probabile?», «Quali due comandi…?»). Così, quando leggi lo scenario, sai che cosa cerchi.
2. **Sottolinea i vincoli.** Parole come *solo*, *senza*, *il minimo*, *deve restare in servizio*, *qualunque sia* eliminano da sole una o due alternative.
3. **Leggi lo scenario o l'output con uno scopo.** In un output di `show`, guarda prima le righe che parlano della richiesta. Le altre spesso ci sono solo perché ci sarebbero davvero.
4. **Rispondi da solo, prima di guardare le alternative.** Anche con una mezza frase: «manca il ritorno», «la /26 finisce a .63». Poi cerca l'alternativa che dice la stessa cosa.
5. **Scarta con un motivo.** Di ogni alternativa esclusa devi saper dire **perché** è sbagliata. Se non sai dirlo, non l'hai scartata: l'hai solo trovata antipatica.

**Tipi diversi, trucchi diversi:**

- **Scelta multipla.** Tratta ogni alternativa come un vero o falso a sé. Alla fine conta: ne chiedevano due o tre?
- **Abbinamento.** Comincia dalle coppie di cui sei certo: quelle dubbie si restringono da sole.
- **Riordino.** Trova il primo e l'ultimo, poi chiediti, per ogni passo, «che cosa deve essere già successo?».
- **Calcolo.** Scrivi i passaggi sul foglio. Poi controlla il risultato con una prova rapida: la rete è un multiplo del blocco? L'host sta fra rete e broadcast?
- **Output.** Cerca la riga che **non** ti aspettavi. Se tutto è normale, anche «è normale» può essere la risposta.
- **Configurazione da completare.** Guarda il **prompt**: dice in che modo sei, e quindi quali comandi sono possibili.

<a id="es-l68-01"></a>
**Esempio svolto · ES-L68-01** · una domanda, cinque passi

> Un PC ha indirizzo `10.9.4.140/26` e gateway `10.9.4.129`. Raggiunge il server `10.9.4.190`, ma non `10.9.4.200`, che è acceso, risponde agli altri PC della **propria** rete ed è in un'altra rete dello stesso router. Dal PC, il ping al gateway funziona. Qual è la causa più probabile?
>
> Alternative: il gateway del PC è fuori dalla sua rete; il server `.200` non ha un gateway corretto; la maschera del PC è sbagliata; il router non ha una route verso la rete di `.200`.

1. **La richiesta:** la causa **più probabile**. Devo spiegare tutti gli indizi.
2. **I vincoli:** `.200` è acceso, parla con i suoi vicini, ed è in una rete collegata allo **stesso** router.
3. **I dati:** /26, quindi blocchi da 64: il PC sta in `.128`–`.191`. `.190` è un vicino, `.200` sta nel blocco `.192`–`.255`: per raggiungerlo serve il router.
4. **La mia risposta:** andata e ritorno. Il PC arriva al gateway. Il router conosce tutte e due le reti, perché sono collegate a lui. Se `.200` parla con i vicini ma non con l'esterno, il sospetto è il suo **gateway**.
5. **Scarto con un motivo:** il gateway del PC, `.129`, è nel blocco giusto e risponde. La maschera colloca bene tutti e tre gli indirizzi. Una rete direttamente collegata non ha bisogno di una route scritta a mano. Resta: il server `.200` non ha un gateway corretto.

**Il ragionamento in breve:** chiedersi prima **chi** comunica e chi no, poi cercare l'alternativa che spiega tutta la lista.

<a id="q-l68-02"></a>
**Ferma e prova · Q-L68-02** · *scelta singola*

Una domanda dice: «Devi impedire lo spionaggio delle password **senza** sostituire gli apparati e **senza** fermare il servizio». Due alternative funzionano, ma una richiede un riavvio di tutti gli switch. Che cosa fai?

- **A.** Scegli quella con il riavvio, se protegge di più.
- **B.** Le segni tutte e due.
- **C.** Scegli quella senza riavvio.
- **D.** Scegli quella che contiene il comando più lungo.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** «Protegge di più» non è un criterio della domanda. «Senza fermare il servizio» sì.
- **B.** Se la domanda è a scelta singola, una delle due viola un vincolo: cercalo.
- **C.** Corretta: il vincolo decide fra due soluzioni che funzionano.
- **D.** La lunghezza di un'alternativa non dice niente sulla sua correttezza.

Rileggi il passo 2 di questo paragrafo.

</details>

---

<a id="l68_4"></a>
## 68.4 Esercitarsi con la simulazione

Una simulazione fatta a pezzi, con il telefono accanto e le soluzioni aperte, misura poco. Queste sono le condizioni che ti consigliamo.

**Il tempo.** Dai alla prova **120 minuti**, la durata dell'esame. Con le nostre 60 domande fanno due minuti ciascuna, in media. Le domande di teoria ne chiedono meno di uno; calcoli, output e configurazioni tre o quattro. Non guardare l'orologio a ogni domanda: bastano tre controlli.

<a id="t-l68-04"></a>
**Tabella 68.4 · T-L68-04** · i tre controlli dell'orologio

| Dopo la domanda… | Dovresti essere entro… | Se sei in ritardo |
| --- | --- | --- |
| 15 | 30 minuti | stai leggendo gli output per intero: torna al metodo di 68.3 |
| 30 | 60 minuti | metti un limite di 4 minuti alle domande lunghe |
| 45 | 90 minuti | rispondi, segna la sicurezza e passa oltre |

**Le condizioni.** Una stanza tranquilla, telefono lontano, un foglio bianco e una penna. Niente libro, niente terminale, niente calcolatrice: i calcoli di subnetting si fanno a mano. Una sola seduta, senza pause lunghe.

**Non tornare indietro.** Non abbiamo una fonte ufficiale che dica se all'esame si possa tornare su una domanda confermata. Allenati alla condizione più severa: decidi, scrivi, vai avanti. Se poi scoprirai che si può tornare, sarà un vantaggio in più.

**Rispondi sempre.** In una prova del genere una risposta data dopo aver scartato due alternative su quattro vale più di uno spazio vuoto, soprattutto per te: ti dice fin dove arrivavi. Segnala però come «incerto» o «a caso».

**La sicurezza.** Accanto a ogni risposta scrivi **S** (sicuro), **I** (incerto), **C** (a caso), prima di guardare le soluzioni. Alla correzione, sicurezza ed esito insieme dicono che cosa fare.

<a id="f-l68-01"></a>
**Figura 68.1**

![Griglia con l'esito della risposta sulle righe e la sicurezza sulle colonne. Il ripasso comincia dalle risposte sbagliate date con sicurezza, poi da quelle sbagliate e incerte, poi da quelle giuste ma incerte.](../figure/L68/F-L68-01.svg)

Sicurezza ed esito incrociati: quattro caselle, quattro azioni diverse.

Ecco la risposta a **P-L68-01**: è la **B**. Una risposta sbagliata data con sicurezza rivela un'**idea sbagliata**, che continuerà a produrre errori in silenzio: nessun dubbio ti spingerà a ricontrollarla. Le sbagliate «a caso» (**A**) vengono subito dopo: sapevi già di non sapere. Le giuste ma incerte (**C**) vengono per terze. Andare in ordine di numero (**D**) fa spendere il tempo migliore sulle domande che capitano per prime, non su quelle più utili.

**Il quaderno degli errori.** Per ogni domanda sbagliata o incerta scrivi una riga, non un riassunto.

<a id="t-l68-05"></a>
**Tabella 68.5 · T-L68-05** · una pagina del quaderno degli errori (esempio inventato: i numeri non corrispondono alle domande delle nostre prove)

| Domanda | Esito e sicurezza | Che cosa ho pensato | Che cosa mi è sfuggito | Tipo | Riletto | Rifatto il |
| --- | --- | --- | --- | --- | --- | --- |
| A, 12 | ✗ S | «La statica vince sempre» | prima si guarda la lunghezza del prefisso | concetto | 34.4 | 3/3 ✓ |
| A, 27 | ✗ I | ho scritto la maschera nell'ACL | la wildcard è il complemento | calcolo | 55.3 | 3/3 ✗ → 10/3 ✓ |
| A, 41 | ✗ S | ho segnato due risposte | ne chiedevano tre | lettura | 68.3 | — |

La colonna **Tipo** è la più utile. Usa quattro parole: **concetto** (non lo sapevo, o lo sapevo male), **calcolo**, **lettura** (ho letto male la domanda o l'output), **tempo** (non ci sono arrivato). Gli errori di concetto si curano studiando; quelli di lettura e di tempo si curano solo facendo altre prove.

<a id="cg-l68-01"></a>
**Caso guidato · CG-L68-01** · a metà della prova

Sei alla domanda 30 e sono passati 72 minuti. Completa.

1. Il controllo di T-L68-04 diceva **____** minuti: sei in ritardo di **____** minuti.
2. Ti restano **____** minuti per 30 domande, cioè circa **____** minuti ciascuna.
3. La domanda 31 chiede un subnetting con quattro reti. Le dedichi al massimo **____** minuti, poi scrivi la risposta migliore e vai avanti.

<details>
<summary>Riscontro</summary>

1. **60**; **12** minuti di ritardo.
2. 120 − 72 = **48** minuti; 48 ÷ 30 = **1,6** minuti, cioè circa un minuto e mezzo.
3. **4**, il limite della tabella. Non è una perdita: è una domanda su sessanta, e altre ventinove ti aspettano.

</details>

<a id="ct-l68-01"></a>
**Caso tuo · CT-L68-01** · tre errori, tre cure

*Caso inventato.* Dopo una prova, tre persone hanno 38 risposte giuste su 60. Il quaderno degli errori dice:

- **Nadia:** 22 errori, quasi tutti di *concetto*, 10 dei quali nel dominio 3;
- **Omar:** 22 errori, di cui 14 di *tempo*: le ultime domande sono in bianco;
- **Livia:** 22 errori sparsi in tutti i domini, 12 di *lettura*.

Che cosa consigli a ciascuno per la settimana dopo?

<details>
<summary>Soluzione</summary>

- **Nadia** studia il **routing**: rilegge le lezioni del dominio 3 e rifà gli esercizi, prima di affrontare la prova B. Un'altra simulazione subito misurerebbe lo stesso buco.
- **Omar** sa più di quanto dica il punteggio. Si allena sul **ritmo**: blocchi di 15 domande in 30 minuti, con il limite di 4 minuti per le più lunghe.
- **Livia** conosce gli argomenti ma legge in fretta. Riprende le 12 domande lette male e, per ognuna, scrive la **richiesta** e i **vincoli** prima di rispondere.

**Il punto:** lo stesso punteggio, tre cure diverse. È il motivo per cui il numero totale, da solo, serve a poco.

</details>

<a id="a-l68-01"></a>
**Attività · A-L68-01** · organizza le due prove

1. Scegli **due date** per le prove, a una o due settimane di distanza. Nel mezzo metti la correzione e il ripasso della prova A.
2. Prepara sul quaderno una tabella con sei colonne (numero, risposta, sicurezza, esito, tipo d'errore, dominio) e 60 righe per ciascuna prova.
3. Fai la **prova A** (68.6) in una sola seduta. Non aprire il paragrafo 68.8.
4. Correggi il giorno stesso o il giorno dopo, con 68.8 e poi con 68.10.
5. Ripassa per una settimana o due, poi fai la **prova B** (68.7) nelle stesse condizioni.

<details>
<summary>Che cosa aspettarsi</summary>

La prima volta è normale arrivare stanchi alle ultime quindici domande e scoprire errori di lettura che non avresti fatto a mente fresca: è proprio ciò che la prova deve mostrarti. Non fare la prova B il giorno dopo la A: misurerebbe la memoria delle soluzioni, non ciò che sai.

</details>

> **Pausa.** Fermati qui. La prova A chiede due ore piene e una testa riposata: falla in un altro momento, non adesso.

---

<a id="l68_5"></a>
## 68.5 Come sono fatte le due prove

Le due prove hanno la stessa struttura. Le domande sono distribuite fra i domini secondo i **pesi ufficiali** del programma, e ogni prova tocca tutti i **29 obiettivi**, ciascuno almeno una volta.

<a id="t-l68-03"></a>
**Tabella 68.3 · T-L68-03** · la distribuzione delle 60 domande di ciascuna prova

| Dominio | Peso ufficiale | Calcolo | Domande | Obiettivi toccati |
| --- | --- | --- | --- | --- |
| 1 · Infrastruttura di rete e connettività | 25% | 60 × 0,25 | 15 | 7 su 7 (1.1–1.7) |
| 2 · Switching e accesso alla rete | 25% | 60 × 0,25 | 15 | 5 su 5 (2.1–2.5) |
| 3 · Routing IP | 20% | 60 × 0,20 | 12 | 4 su 4 (3.1–3.4) |
| 4 · Servizi di rete e sicurezza | 20% | 60 × 0,20 | 12 | 7 su 7 (4.1–4.7) |
| 5 · AI, operazioni e gestione della rete | 10% | 60 × 0,10 | 6 | 6 su 6 (5.1–5.6) |
| **Totale** | **100%** | | **60** | **29 su 29** |

Le domande dei vari domini sono **mescolate**, come in un esame: il titolo dice solo il tipo di domanda, non l'argomento. A quale obiettivo appartiene ciascuna lo scopri nelle soluzioni e nella tabella 68.8.

<a id="t-l68-06"></a>
**Tabella 68.6 · T-L68-06** · i tipi di domanda

| Tipo | Prova A | Prova B |
| --- | --- | --- |
| scelta singola | 41 | 34 |
| scelta multipla («scegli due» o «scegli tre») | 8 | 10 |
| abbinamento | 3 | 3 |
| riordino | 1 | 2 |
| calcolo | 3 | 5 |
| configurazione da completare | 4 | 6 |
| *domande di qualsiasi tipo con un output, una configurazione o una cattura da leggere* | 35 | 31 |

**Le regole:**

- dove c'è scritto «scegli due» o «scegli tre», la risposta vale solo se è **tutta** giusta. È una regola nostra, severa e semplice da applicare;
- negli abbinamenti e nei riordini vale lo stesso: un punto se tutto è a posto, zero altrimenti;
- nelle configurazioni da completare vanno bene le abbreviazioni che IOS accetta, se sono senza ambiguità;
- gli output sono abbreviati con `…`. Ciò che manca non serve per rispondere.

**Le reti delle prove.** Non sono quelle dell'officina: lì conosci già nomi e indirizzi, e un po' di memoria ti aiuterebbe. Qui trovi otto organizzazioni nuove e inventate. Prova A: il *Teatro Meridiana*, il *Cantiere Brezza*, il *Birrificio Tramontana* e l'*Osservatorio Valdorsa*. Prova B: il *Museo Ardesia*, i *Vivai Collinverde*, la *Stamperia Quarzo* e le *Funivie Altacresta*. Ogni domanda sta in piedi da sola: anche quando un nome ritorna, non ti servono i dati di una domanda precedente.

---

<a id="l68_v"></a>
<a id="l68_6"></a>
## 68.6 Simulazione A

**60 domande, 120 minuti.** Prima di cominciare: quaderno pronto, telefono lontano, orologio in vista. Per ogni domanda scrivi risposta e sicurezza (S, I, C). Le soluzioni sono nel paragrafo 68.8: non aprirlo prima di aver finito.

<a id="v-l68-01"></a>
### V-L68-01 · scelta singola

*Cantiere Brezza.* Quattro router OSPF sono collegati allo stesso switch, con il tipo di rete predefinito. In questo momento:

| Router | Priorità | Router ID | Ruolo |
| --- | --- | --- | --- |
| R1 | 1 | 10.0.0.1 | DROTHER |
| R2 | 1 | 10.0.0.9 | DR |
| R4 | 1 | 10.0.0.5 | BDR |
| R5 | 100 | 10.0.0.2 | DROTHER, acceso per ultimo |

R2 si spegne. Quando tutto si è assestato, chi sono DR e BDR?

- **A.** DR R5, BDR R4
- **B.** DR R4, BDR R5
- **C.** DR R4, BDR R1
- **D.** DR R5, BDR R1

<a id="v-l68-02"></a>
### V-L68-02 · calcolo

*Birrificio Tramontana.* Uno switch ha 370 W di budget PoE e riserva la potenza per classe: 7 W per la classe 2, 15,4 W per la classe 3, 30 W per la classe 4. Sono già collegati 24 telefoni di classe 2 e 5 access point di classe 4. Quante telecamere di classe 3 puoi aggiungere, al massimo? Quanti watt restano?

<a id="v-l68-03"></a>
### V-L68-03 · lettura di un output, scelta singola

*Cantiere Brezza.* La tabella di `R-BREZZA` contiene, fra le altre, queste righe:

```
S*    0.0.0.0/0 [1/0] via 10.44.255.2
O     10.60.0.0/16 [110/20] via 10.44.255.6, 02:14:08, GigabitEthernet0/0/2
S     10.60.16.0/21 [1/0] via 10.44.255.10
O     10.60.18.0/26 [110/30] via 10.44.255.14, 02:14:08, GigabitEthernet0/1/0
O     10.60.18.64/28 [110/40] via 10.44.255.18, 02:14:08, GigabitEthernet0/1/1
```

A quale next hop va un pacchetto per `10.60.18.77`?

- **A.** `10.44.255.6`
- **B.** `10.44.255.10`
- **C.** `10.44.255.14`
- **D.** `10.44.255.18`

<a id="v-l68-04"></a>
### V-L68-04 · lettura di un output, scelta singola

*Birrificio Tramontana.* Hai appena configurato un router-on-a-stick. Nessun PC raggiunge il proprio gateway. Lo switch è a posto.

```
R-TRAMONTANA# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.0.2.10      YES manual up                    up
GigabitEthernet0/0/1   unassigned      YES unset  administratively down down
Gi0/0/1.20             172.28.20.1     YES manual administratively down down
Gi0/0/1.30             172.28.30.1     YES manual administratively down down
```

Qual è la correzione minima?

- **A.** `ip routing` in configurazione globale
- **B.** Un indirizzo IP su `GigabitEthernet0/0/1`
- **C.** `no shutdown` su ciascuna sottointerfaccia
- **D.** `no shutdown` su `GigabitEthernet0/0/1`

<a id="v-l68-05"></a>
### V-L68-05 · configurazione da completare

*Cantiere Brezza.* Gli accessi a `SW-GRU` vanno verificati dal server RADIUS `10.44.99.30`; se il server **non risponde**, devono valere gli utenti locali, che già esistono. Completa.

```
SW-GRU(config)# aaa new-model
SW-GRU(config)# [1] RAD-BREZZA
SW-GRU(config-radius-server)# address ipv4 10.44.99.30 auth-port 1812 acct-port 1813
SW-GRU(config-radius-server)# key Esempio-Solo-Lab-7
SW-GRU(config-radius-server)# exit
SW-GRU(config)# aaa group server radius GR-GESTIONE
SW-GRU(config-sg-radius)# server name RAD-BREZZA
SW-GRU(config-sg-radius)# exit
SW-GRU(config)# aaa authentication login default group [2] [3]
```

<a id="v-l68-06"></a>
### V-L68-06 · lettura di un output, scelta singola

*Teatro Meridiana.* Il server web `10.44.60.15` deve rispondere da Internet all'indirizzo `203.0.113.18`, che il provider porta al router. Da fuori non risponde; dalla rete interna, al suo indirizzo privato, sì.

```
R-MERIDIANA# show running-config
…
interface GigabitEthernet0/0/0
 description verso il provider
 ip address 203.0.113.17 255.255.255.248
 ip nat inside
!
interface GigabitEthernet0/0/1
 description verso il server
 ip address 10.44.60.1 255.255.255.0
 ip nat inside
!
ip nat inside source static 10.44.60.15 203.0.113.18
```

Che cosa correggi?

- **A.** La regola statica: manca `overload`.
- **B.** L'interfaccia verso il provider: dev'essere `ip nat outside`.
- **C.** La regola statica: gli indirizzi sono in ordine inverso.
- **D.** L'interfaccia verso il server: dev'essere `ip nat outside`.

<a id="v-l68-07"></a>
### V-L68-07 · lettura di un output, scelta singola

*Teatro Meridiana.* Due router collegati con un cavo non diventano vicini. Il ping fra i due funziona.

```
R-MERIDIANA# show ip ospf interface GigabitEthernet0/0/0
GigabitEthernet0/0/0 is up, line protocol is up
  Internet Address 10.44.255.1/30, Area 0, Attached via Network Statement
  Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 1
  …
  Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5

R-PROVE# show ip ospf interface GigabitEthernet0/0/0
GigabitEthernet0/0/0 is up, line protocol is up
  Internet Address 10.44.255.2/29, Area 0, Attached via Network Statement
  Process ID 7, Router ID 2.2.2.2, Network Type BROADCAST, Cost: 10
  …
  Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5
```

Quale differenza blocca l'adiacenza?

- **A.** La maschera, /30 e /29
- **B.** Il router ID, 1.1.1.1 e 2.2.2.2
- **C.** Il costo, 1 e 10
- **D.** Il process ID, 1 e 7

<a id="v-l68-08"></a>
### V-L68-08 · lettura di un output, scegli tre

*Teatro Meridiana.* Su uno switch leggi:

```
SW-FOYER# show spanning-tree vlan 20

VLAN0020
  Spanning tree enabled protocol rstp
  Root ID    Priority    24596
             Address     0c75.bd11.4a00
             Cost        4
             Port        1 (GigabitEthernet1/0/1)
             …
  Bridge ID  Priority    32788  (priority 32768 sys-id-ext 20)
             Address     0c75.bd2f.9100
             …
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi1/0/1             Root FWD 4         128.1    P2p
Gi1/0/2             Altn BLK 4         128.2    P2p
Gi1/0/7             Desg FWD 4         128.7    P2p Edge
```

Quali tre affermazioni sono vere?

- **A.** La Gi1/0/2 può prendere il posto della Gi1/0/1 se questa cade.
- **B.** Lo switch tratta la Gi1/0/7 come una porta edge.
- **C.** Sulla root è impostata la priorità 24576.
- **D.** La Gi1/0/2 è in errore e va riattivata a mano.
- **E.** `SW-FOYER` è la root della VLAN 20.

<a id="v-l68-09"></a>
### V-L68-09 · configurazione da completare

*Cantiere Brezza.* Alle linee remote di `R-BREZZA` si deve arrivare solo dalla rete di gestione `10.44.99.0/27`. Completa.

```
R-BREZZA(config)# ip access-list [1] SOLO-GESTIONE
R-BREZZA(config-std-nacl)# permit 10.44.99.0 [2]
R-BREZZA(config-std-nacl)# exit
R-BREZZA(config)# line vty 0 4
R-BREZZA(config-line)# [3] SOLO-GESTIONE in
```

<a id="v-l68-10"></a>
### V-L68-10 · lettura di un output, scelta singola

*Cantiere Brezza.* Lanci un playbook che aggiunge il server syslog a tre switch:

```
PLAY RECAP *********************************************************************
SW-BANCHINA   : ok=1    changed=1    unreachable=0    failed=0    …
SW-GRU        : ok=1    changed=0    unreachable=0    failed=0    …
SW-HANGAR     : ok=0    changed=0    unreachable=1    failed=0    …
```

Il playbook ha un solo task, con `cisco.ios.ios_config`. Quale lettura è giusta?

- **A.** Il server va aggiunto a mano su `SW-GRU` e `SW-HANGAR`.
- **B.** `SW-GRU` aveva già la riga; `SW-HANGAR` non è stato raggiunto.
- **C.** `SW-HANGAR` ha ricevuto la riga, ma non l'ha salvata.
- **D.** `SW-GRU` ha rifiutato il comando.

<a id="v-l68-11"></a>
### V-L68-11 · lettura di un output, scelta singola

*Cantiere Brezza.* Da stamattina il Wi-Fi `Brezza-Uffici` accetta solo **WPA3-Personal**, con la stessa password di prima. Tutti i portatili, aggiornati e compatibili, si sono ricollegati tranne uno. Su quello leggi:

```
C:\Users\paolo>netsh wlan show profile name="Brezza-Uffici"
…
Impostazioni di sicurezza
-------------------------
    Autenticazione         : WPA2-Personal
    Crittografia           : CCMP
    Chiave di sicurezza    : Presente
…
```

Il portatile vede la rete, con un segnale ottimo, ma non si collega. Che cosa fai?

- **A.** Dimentichi la rete e ti ricolleghi.
- **B.** Sposti il portatile accanto all'access point.
- **C.** Riporti la rete a WPA2-Personal.
- **D.** Lanci `ipconfig /renew`.

<a id="v-l68-12"></a>
### V-L68-12 · lettura di un output, scelta singola

*Cantiere Brezza.* I PC della banchina (`10.44.20.0/24`) non raggiungono il server `10.50.1.10` della sede di montagna. Il loro gateway è `R-BREZZA`: `10.44.20.1` su G0/0/1 verso la banchina, `10.44.255.9/30` verso la montagna.

```
R-BREZZA# ping 10.50.1.10
…
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 8/9/12 ms
R-BREZZA# ping 10.50.1.10 source GigabitEthernet0/0/1
…
Packet sent with a source address of 10.44.20.1
.....
Success rate is 0 percent (0/5)
```

Nel percorso non ci sono ACL. Qual è la causa più probabile?

- **A.** A `R-BREZZA` manca la route verso `10.50.1.0`.
- **B.** Alla montagna manca la route di ritorno.
- **C.** L'interfaccia G0/0/1 è spenta.
- **D.** Il server ha un gateway sbagliato.

<a id="v-l68-13"></a>
### V-L68-13 · lettura di un output, scelta singola

*Teatro Meridiana.* Lo schema del teatro dice:

| Porta di `SW-TORRE` | Apparato vicino | Porta del vicino |
| --- | --- | --- |
| Gi1/0/1 | `SW-FOYER` | Gi1/0/24 |
| Gi1/0/2 | `SW-PALCO` | Gi1/0/24 |
| Gi1/0/3 | `R-MERIDIANA` | Gi0/0/1 |

Sullo switch leggi:

```
SW-TORRE# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW-PALCO         Gig 1/0/1         141              S I   C9200L-24 Gig 1/0/24
SW-FOYER         Gig 1/0/2         166              S I   C9200L-24 Gig 1/0/24
R-MERIDIANA      Gig 1/0/3         128            R S I   ISR4331/K Gig 0/0/1
```

Che cosa correggi nello schema?

- **A.** Le porte locali verso `SW-FOYER` e `SW-PALCO`, che sono scambiate.
- **B.** La porta del router: è `Gig 1/0/3`, non `Gi0/0/1`.
- **C.** Niente: ordine delle righe a parte, coincide tutto.
- **D.** Le porte `Gi1/0/24` dei due vicini, che non possono essere uguali.

<a id="v-l68-14"></a>
### V-L68-14 · abbinamento

*Casi vari.* Abbina ogni descrizione all'approccio di gestione.

| Descrizione | Approccio |
| --- | --- |
| 1. Il tecnico entra in SSH in uno switch alla volta | a. con controller |
| 2. Ogni notte uno script raccoglie le versioni da 200 switch | b. dal cloud |
| 3. Gli apparati dei negozi si collegano da sé al pannello web del fornitore | c. infrastruttura come codice |
| 4. Lo stato voluto della rete sta in file versionati, e ogni modifica passa da una revisione | d. per dispositivo |
| 5. Un sistema nella sede applica le stesse regole a tutti gli switch attraverso le API | e. con automazione |

<a id="v-l68-15"></a>
### V-L68-15 · scelta multipla, scegli tre

*Teatro Meridiana.* Un host di virtualizzazione con un solo cavo ospita VM nelle VLAN 20 e 60; la sua gestione è nella VLAN 99. Il vSwitch aggiunge le etichette a tutte e tre le VLAN. Quali tre comandi servono sulla porta dello switch, perché porti solo quelle VLAN e inoltri subito all'accensione dell'host?

- **A.** `switchport voice vlan 60`
- **B.** `switchport access vlan 20`
- **C.** `switchport mode trunk`
- **D.** `switchport trunk allowed vlan 20,60,99`
- **E.** `spanning-tree portfast trunk`

<a id="v-l68-16"></a>
### V-L68-16 · configurazione da completare

*Cantiere Brezza.* Completa la configurazione OSPF di `R-HANGAR`. Requisiti: router ID `3.3.3.3`; la riga `network` deve comprendere **esattamente** la rete della LAN, `10.44.16.1/22` su G0/0/1; la LAN si annuncia, ma su G0/0/1 non devono uscire Hello.

```
R-HANGAR(config)# router ospf 1
R-HANGAR(config-router)# [1]
R-HANGAR(config-router)# network 10.44.16.0 [2] area 0
R-HANGAR(config-router)# [3]
```

<a id="v-l68-17"></a>
### V-L68-17 · riordino

*Teatro Meridiana.* Il server DHCP sta in un'altra rete e il router fa da relay. Metti in ordine ciò che accade quando si accende un PC della cassa, fino alla prima offerta.

- **A.** Il router consegna l'Offer nella rete della cassa.
- **B.** Il router scrive il proprio indirizzo della rete della cassa nel campo *giaddr*.
- **C.** Il server sceglie il pool in base al *giaddr*.
- **D.** Il server manda l'Offer al router.
- **E.** Il PC manda un Discover in broadcast.
- **F.** Il router spedisce il messaggio in unicast al server.

<a id="v-l68-18"></a>
### V-L68-18 · lettura di un output, scelta singola

*Cantiere Brezza.* La LAN della montagna va da `10.61.0.0` a `10.61.3.255`. Un collega prova a scriverne la route:

```
R-BREZZA(config)# ip route 10.61.2.0 255.255.252.0 10.44.255.10
%Inconsistent address and mask
```

Quale comando è giusto?

- **A.** `ip route 10.61.0.0 0.0.3.255 10.44.255.10`
- **B.** `ip route 10.61.2.0 255.255.255.0 10.44.255.10`
- **C.** `ip route 10.61.0.0 255.255.255.0 10.44.255.10`
- **D.** `ip route 10.61.0.0 255.255.252.0 10.44.255.10`

<a id="v-l68-19"></a>
### V-L68-19 · lettura di un output, scelta singola

*Cantiere Brezza.* Da oggi i tablet che si collegano per la prima volta al Wi-Fi della banchina, una rete a parte, ricevono `169.254.x.x`; quelli già in uso lavorano. Il server DHCP è il router, e la configurazione non è cambiata.

```
R-BREZZA# show running-config | section dhcp
ip dhcp excluded-address 10.44.24.1 10.44.24.6
ip dhcp pool BANCHINA
 network 10.44.24.0 255.255.255.224
 default-router 10.44.24.1
 lease 8
R-BREZZA# show ip dhcp pool BANCHINA
Pool BANCHINA :
 …
 Total addresses                : 30
 Leased addresses               : 24
 …
```

Qual è la causa?

- **A.** Gli indirizzi del pool sono finiti.
- **B.** Restano 6 indirizzi liberi, ma il lease è troppo lungo per darli.
- **C.** Il gateway del pool è fra gli indirizzi esclusi.
- **D.** Manca `ip helper-address` sull'interfaccia.

<a id="v-l68-20"></a>
### V-L68-20 · scelta singola

*Birrificio Tramontana.* L'access point della sala usa il canale 6 a 2,4 GHz, largo 20 MHz. Nel punto in cui siedono i clienti misuri le altre reti:

| Rete | Canale | Segnale |
| --- | --- | --- |
| Caffè vicino | 8 | −56 dBm |
| Birrificio, magazzino | 11 | −84 dBm |
| Birrificio, ufficio | 1 | −85 dBm |

La navigazione è lenta nelle ore di punta. Qual è la mossa migliore, restando a 2,4 GHz?

- **A.** Passare al canale 1.
- **B.** Restare sul 6 e allargare il canale a 40 MHz.
- **C.** Passare al canale 11.
- **D.** Passare al canale 8, come il caffè.

<a id="v-l68-21"></a>
### V-L68-21 · scelta singola

*Osservatorio Valdorsa.* `R-VALDORSA` conosce la rete `172.28.8.0/22` da tre fonti: RIP con metrica 3; OSPF con metrica 30; una route statica scritta con distanza 115. Quale riga compare nella tabella di routing?

- **A.** `R 172.28.8.0 [120/3]`
- **B.** `S 172.28.8.0 [115/0]`
- **C.** Tutte e tre, con il traffico diviso
- **D.** `O 172.28.8.0 [110/30]`

<a id="v-l68-22"></a>
### V-L68-22 · scelta multipla, scegli tre

*Birrificio Tramontana.* Da un vecchio elenco devi tenere solo gli indirizzi **privati secondo la RFC 1918**, da usare nella nuova LAN. Quali tre tieni?

- **A.** `172.31.4.9`
- **B.** `192.168.200.3`
- **C.** `172.32.0.5`
- **D.** `10.255.0.1`
- **E.** `100.64.10.2`

<a id="v-l68-23"></a>
### V-L68-23 · lettura di un output, scelta singola

*Cantiere Brezza.* Nel server syslog trovi un messaggio, qui diviso su due righe:

```
Nov 14 2027 03:12:44.871 CET: %SEC_LOGIN-4-LOGIN_FAILED: Login failed [user: admin] [Source: 10.44.30.77]
 [localport: 22] [Reason: Login Authentication Failed] at 03:12:44 CET Sun Nov 14 2027
```

Quale lettura è corretta?

- **A.** Facility `LOGIN_FAILED`, gravità 4 (*warnings*): l'utente `admin` è stato cancellato.
- **B.** Facility `SEC_LOGIN`, gravità 4 (*warnings*): un accesso SSH fallito da `10.44.30.77`.
- **C.** Facility `SEC_LOGIN`, gravità 4 (*errors*): il servizio SSH non funziona.
- **D.** Facility `SEC_LOGIN`, gravità 22: un accesso dalla porta 22 dello switch.

<a id="v-l68-24"></a>
### V-L68-24 · lettura di un output, scelta singola

*Teatro Meridiana.* Dal portatile Linux della regia il sito interno non si apre. Raccogli:

```
anna@regia:~$ ip route
default via 10.44.8.1 dev wlp3s0 proto dhcp metric 600
10.44.8.0/24 dev wlp3s0 proto kernel scope link src 10.44.8.37 metric 600
anna@regia:~$ resolvectl status wlp3s0
  …
  Current DNS Server: 10.44.9.53
anna@regia:~$ ping -c 2 10.44.60.15
…
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
anna@regia:~$ dig www.meridiana.example @10.44.9.53
;; communications error to 10.44.9.53#53: timed out
…
;; no servers could be reached
```

`10.44.60.15` è il server del sito, in un'altra rete. Dove si ferma la catena?

- **A.** Al DNS: il server `10.44.9.53` non risponde.
- **B.** Al server web: il servizio è fermo.
- **C.** Al gateway: il portatile non esce dalla sua rete.
- **D.** All'indirizzo: il DHCP non ha risposto.

<a id="v-l68-25"></a>
### V-L68-25 · lettura di un output, scelta singola

*Cantiere Brezza.* Due capannoni sono uniti da 6 km di fibra monomodale con due moduli 10GBASE-LR uguali. Il collegamento cade più volte al giorno. Il modulo del capo lontano trasmette a −2,3 dBm. La scheda tecnica indica, in ricezione, un minimo di −14,4 dBm e un massimo di +0,5 dBm. Su `SW-BANCHINA` leggi:

```
SW-BANCHINA# show interfaces TenGigabitEthernet1/1/1 transceiver
…
                                 Optical   Optical
           Temperature  Voltage  Tx Power  Rx Power
Port       (Celsius)    (Volts)  (dBm)     (dBm)
---------  -----------  -------  --------  --------
Te1/1/1      34.2       3.29      -2.1     -19.8
```

Che cosa ne concludi?

- **A.** Si perde troppa luce lungo la tratta.
- **B.** Il laser di `SW-BANCHINA` è guasto.
- **C.** I due moduli usano lunghezze d'onda diverse.
- **D.** La luce ricevuta è troppo forte e acceca il modulo.

<a id="v-l68-26"></a>
### V-L68-26 · scelta singola

*Cantiere Brezza.* Quando cade l'uplink di uno switch, il sistema di monitoraggio deve saperlo subito, senza aspettare la prossima interrogazione, e l'agent deve avere una **conferma** che l'avviso è arrivato. Quale operazione SNMP usi?

- **A.** Set
- **B.** GetBulk
- **C.** Inform
- **D.** Trap

<a id="v-l68-27"></a>
### V-L68-27 · lettura di un output, scelta singola

*Teatro Meridiana.* Hai attivato il DHCP snooping su `SW-FOYER`. Il server sta oltre l'uplink `Gi1/0/24`, e da quel momento nessun PC della VLAN 20 riceve un indirizzo.

```
SW-FOYER# show ip dhcp snooping
Switch DHCP snooping is enabled
…
DHCP snooping is operational on following VLANs:
20
…
Insertion of option 82 is disabled
…
Interface                  Trusted    Allow option    Rate limit (pps)
-----------------------    -------    ------------    ----------------
GigabitEthernet1/0/5       yes        yes             unlimited
```

Sulla `Gi1/0/5` c'è un PC. Che cosa correggi?

- **A.** Alzi il limite di messaggi sulla `Gi1/0/24`.
- **B.** Riattivi l'inserimento dell'opzione 82.
- **C.** Sposti la fiducia dalla `Gi1/0/5` alla `Gi1/0/24`.
- **D.** Aggiungi la VLAN 1 allo snooping.

<a id="v-l68-28"></a>
### V-L68-28 · calcolo

*Teatro Meridiana.* Un server della regia ha l'indirizzo `172.20.93.201/21`. Scrivi: (a) l'indirizzo di rete; (b) il broadcast; (c) quanti host può contenere la rete.

<a id="v-l68-29"></a>
### V-L68-29 · lettura di un output, scegli tre

*Birrificio Tramontana.* Su uno dei due router della sede leggi:

```
R-TRA2# show vrrp brief
Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
Gi0/0/1            12  100 3609       Y  Backup  172.28.20.2     172.28.20.1
```

Quali tre affermazioni sono vere?

- **A.** Il traffico dei PC verso Internet passa adesso da `R-TRA2`.
- **B.** Il router `172.28.20.2` è quello che inoltra il traffico.
- **C.** Se il master torna dopo un guasto, resta di riserva per sempre.
- **D.** Il MAC virtuale del gruppo è `0000.5e00.010c`.
- **E.** I PC della rete usano `172.28.20.1` come gateway.

<a id="v-l68-30"></a>
### V-L68-30 · lettura di un output, scelta singola

*Teatro Meridiana.* Vuoi usare una porta dello switch multilayer `SW-TORRE` come collegamento diretto, di livello 3, verso il router. Scrivi:

```
SW-TORRE(config)# interface GigabitEthernet1/0/24
SW-TORRE(config-if)# ip address 10.44.255.1 255.255.255.252
% IP addresses may not be configured on L2 links.
```

Quale comando mancava prima di `ip address`?

- **A.** `switchport mode trunk`, sull'interfaccia
- **B.** `no switchport`, sull'interfaccia
- **C.** `ip routing`, in configurazione globale
- **D.** `interface vlan 24`, in configurazione globale

<a id="v-l68-31"></a>
### V-L68-31 · lettura di un output, scelta singola

*Cantiere Brezza.* Da un PC della banchina un sito esterno non si apre:

```
C:\>tracert -d 203.0.113.80
…
  1    <1 ms    <1 ms    <1 ms  10.44.20.1
  2     1 ms     1 ms     1 ms  10.44.255.2
  3     1 ms     1 ms     1 ms  10.44.255.1
  4     2 ms     2 ms     2 ms  10.44.255.2
  5     2 ms     2 ms     2 ms  10.44.255.1
  …
```

`10.44.255.1` e `10.44.255.2` sono i due capi del collegamento fra `R-BREZZA` e `R-BORDO`. Che cosa è successo?

- **A.** Il pacchetto percorre due strade con lo stesso costo.
- **B.** I due router si rimandano il pacchetto a vicenda.
- **C.** Il server `203.0.113.80` filtra ICMP.
- **D.** Il PC ha il gateway sbagliato.

<a id="v-l68-32"></a>
### V-L68-32 · lettura di un output, scegli due

*Osservatorio Valdorsa.* Leggi:

```
R-CUPOLA# show ipv6 ospf neighbor

            OSPFv3 Router with ID (3.3.3.3) (Process ID 1)

Neighbor ID     Pri   State           Dead Time   Interface ID    Interface
1.1.1.1           0   FULL/  -        00:00:34    7               GigabitEthernet0/0/0
```

Quali due affermazioni sono vere?

- **A.** `1.1.1.1` è l'indirizzo IPv4 dell'interfaccia del vicino.
- **B.** L'interfaccia è di tipo punto-punto.
- **C.** Il trattino indica che l'elezione del DR è ancora in corso.
- **D.** I due router hanno sincronizzato i loro database.
- **E.** `R-CUPOLA` è un DROTHER.

<a id="v-l68-33"></a>
### V-L68-33 · scelta singola

*Teatro Meridiana.* In biglietteria, alla porta `Gi1/0/8` si collega un telefono IP con un PC in cascata. Il PC sta nella VLAN 20, il telefono nella VLAN 70 con i frame etichettati. Quale configurazione è giusta?

- **A.** `switchport mode access` · `switchport access vlan 20` · `switchport trunk allowed vlan 20,70`
- **B.** `switchport mode access` · `switchport access vlan 20` · `switchport access vlan 70`
- **C.** `switchport mode access` · `switchport access vlan 20` · `switchport voice vlan 70`
- **D.** `switchport mode access` · `switchport access vlan 70` · `switchport voice vlan 20`

<a id="v-l68-34"></a>
### V-L68-34 · scelta singola

*Teatro Meridiana.* Un'ACL estesa blocca troppo traffico. Vuoi farti aiutare da un servizio di AI **pubblico**. Quale prompt scegli?

- **A.** «Agisci come un esperto di ACL. Ti mando solo nome del teatro, indirizzi pubblici e password di enable, così puoi collegarti e correggere da solo.»
- **B.** «La mia ACL non funziona. Perché?»
- **C.** «Agisci come un esperto di reti. Ti incollo tutta la running-config di R-MERIDIANA, con utenti e chiavi: trova l'errore nell'ACL e rispondi con un elenco.»
- **D.** «Agisci come un esperto di ACL Cisco IOS. Queste 6 righe hanno indirizzi sostituiti. I client devono usare solo HTTPS e DNS: dimmi quale riga li blocca e perché, in una tabella riga–effetto. Se manca un dato, chiedilo.»

<a id="v-l68-35"></a>
### V-L68-35 · configurazione da completare

*Teatro Meridiana.* Fra gli switch multilayer `SW-TORRE` e `SW-PALCO` serve un EtherChannel di livello 3. `SW-PALCO` è già pronto, con le porte in modo `passive`. Completa i tre spazi su `SW-TORRE`.

```
SW-TORRE(config)# interface range GigabitEthernet1/0/21 - 22
SW-TORRE(config-if-range)# [1]
SW-TORRE(config-if-range)# channel-group 5 mode [2]
SW-TORRE(config-if-range)# exit
SW-TORRE(config)# interface [3]
SW-TORRE(config-if)# ip address 10.44.255.5 255.255.255.252
```

<a id="v-l68-36"></a>
### V-L68-36 · lettura di un output, scelta singola

*Teatro Meridiana.* La rete ospiti `10.44.30.0/24` non deve aprire sessioni SSH verso il server `10.44.60.15`; tutto il resto è permesso. L'ACL è applicata in ingresso sull'interfaccia degli ospiti, ma SSH passa ancora:

```
R-MERIDIANA# show access-lists OSPITI
Extended IP access list OSPITI
    10 permit ip 10.44.30.0 0.0.0.255 any (4817 matches)
    20 deny tcp 10.44.30.0 0.0.0.255 host 10.44.60.15 eq 22
```

Qual è la correzione giusta?

- **A.** Applicarla in uscita sulla stessa interfaccia.
- **B.** Aggiungere `30 permit ip any any`.
- **C.** Mettere il divieto prima del permesso.
- **D.** Spostare `eq 22` dopo la rete di origine.

<a id="v-l68-37"></a>
### V-L68-37 · abbinamento

*Cantiere Brezza.* Abbina ogni collegamento al mezzo adatto. Per il rame scegli la categoria **minima** sufficiente. Una voce a destra resta inutilizzata.

| Collegamento | Mezzo |
| --- | --- |
| 1. PC a 1 Gbit/s, 70 m, dentro gli uffici | a. Cat6a |
| 2. Server a 10 Gbit/s, 90 m, in rame | b. modulo 10GBASE-SR |
| 3. Due edifici a 1 Gbit/s, 300 m, fibra multimodale | c. modulo 10GBASE-LR |
| 4. Due sedi a 10 Gbit/s, 8 km, fibra monomodale | d. UTP Cat5e |
|  | e. modulo 1000BASE-SX |

<a id="v-l68-38"></a>
### V-L68-38 · lettura di un output, scelta singola

*Teatro Meridiana.* L'applicazione della biglietteria non si collega al server. Sul PC catturi:

| N. | Tempo (s) | Origine | Destinazione | Informazioni |
| --- | --- | --- | --- | --- |
| 1 | 0,000 | 10.44.20.51 | 10.44.60.15 | TCP 50210 → 8443 [SYN] |
| 2 | 0,001 | 10.44.60.15 | 10.44.20.51 | TCP 8443 → 50210 [RST, ACK] |
| 3 | 0,512 | 10.44.20.51 | 10.44.60.15 | TCP 50210 → 8443 [SYN] |
| 4 | 0,513 | 10.44.60.15 | 10.44.20.51 | TCP 8443 → 50210 [RST, ACK] |

Né nel percorso né sul server ci sono filtri. Da dove cominci?

- **A.** Dal gateway del PC, che non inoltra.
- **B.** Dalla tabella ARP del PC.
- **C.** Dal servizio sulla porta 8443 del server.
- **D.** Dalla perdita di pacchetti sulla linea.

<a id="v-l68-39"></a>
### V-L68-39 · scelta singola

*Teatro Meridiana.* Il PC della cassa ha indirizzo `10.44.6.70`, maschera `255.255.255.192`, gateway `10.44.6.62`. Parla con gli altri PC della cassa, ma non esce dalla sua rete. Il router ha `10.44.6.65/26` sull'interfaccia della cassa. Che cosa correggi?

- **A.** L'indirizzo del router: il primo host della rete è .62.
- **B.** L'indirizzo del PC: .70 è il broadcast della rete.
- **C.** La maschera del PC: dev'essere `255.255.255.0`.
- **D.** Il gateway del PC: dev'essere `10.44.6.65`.

<a id="v-l68-40"></a>
### V-L68-40 · lettura di un output, scelta singola

*Cantiere Brezza.* Su un router interno leggi:

```
R-HANGAR# show ip route
…
Gateway of last resort is not set

      10.0.0.0/8 is variably subnetted, 6 subnets, 5 masks
C        10.44.30.0/24 is directly connected, GigabitEthernet0/0/1
L        10.44.30.1/32 is directly connected, GigabitEthernet0/0/1
…
O        10.60.0.0/19 [110/3] via 10.44.255.21, 00:41:10, GigabitEthernet0/0/0
O        10.60.32.0/21 [110/4] via 10.44.255.21, 00:41:10, GigabitEthernet0/0/0
```

Nelle righe omesse ci sono solo la connessa e la locale del collegamento `10.44.255.20/30`. Che cosa fa il router con un pacchetto per `10.60.40.9`?

- **A.** Lo scarta, perché non trova nessuna riga.
- **B.** Lo manda in broadcast sulle interfacce attive.
- **C.** Lo manda a `10.44.255.21` con la route /19.
- **D.** Lo manda a `10.44.255.21` con la route /21.

<a id="v-l68-41"></a>
### V-L68-41 · lettura di un output, scelta singola

*Teatro Meridiana.* Da quando hai sistemato il DNS, nessuno riceve più posta all'indirizzo `info@meridiana.example`. Da fuori interroghi i record:

```
$ dig +noall +answer meridiana.example MX
meridiana.example.   3600   IN   MX   10 posta.meridiana.example.
$ dig posta.meridiana.example A
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 21644
…
```

Che cosa manca?

- **A.** Il record NS del dominio.
- **B.** Il record PTR del server di posta.
- **C.** Il record MX del dominio.
- **D.** Il record A di `posta.meridiana.example`.

<a id="v-l68-42"></a>
### V-L68-42 · scelta singola

*Teatro Meridiana.* Il server della biglietteria è un host KVM con una VM Windows Server. Servono dodici copie di un piccolo servizio web per Linux: devono partire in pochi secondi, ognuna con le proprie librerie, e occupare il minimo di memoria. Quale soluzione scegli?

- **A.** Un hypervisor di tipo 2 dentro la VM Windows, con dodici ospiti.
- **B.** Dodici VM Linux complete.
- **C.** Una VM Linux con dodici container.
- **D.** Dodici container Linux avviati direttamente sul kernel della VM Windows.

<a id="v-l68-43"></a>
### V-L68-43 · lettura di un output, scelta singola

*Teatro Meridiana.* `SW-FOYER` ha due strade verso la root. Su una leggi:

```
SW-FOYER# show interfaces GigabitEthernet1/0/2 trunk

Port        Mode         Encapsulation  Status        Native vlan
Gi1/0/2     on           802.1q         trunking      999

Port        Vlans allowed on trunk
Gi1/0/2     20,30,70,999

Port        Vlans allowed and active in management domain
Gi1/0/2     20,30,70,999

Port        Vlans in spanning tree forwarding state and not pruned
Gi1/0/2     20,30,999
```

Nella rete non si usa il pruning. Perché la VLAN 70 manca dall'ultimo elenco?

- **A.** Non è ammessa sul trunk.
- **B.** La VLAN nativa è diversa ai due capi.
- **C.** In quella VLAN, STP tiene la porta bloccata.
- **D.** Non è stata creata su `SW-FOYER`.

<a id="v-l68-44"></a>
### V-L68-44 · abbinamento

*Teatro Meridiana.* Abbina ogni episodio alla funzione dello switch fatta per impedirlo.

| Episodio | Funzione |
| --- | --- |
| 1. Una scheda guasta riempie la VLAN di broadcast | a. port security |
| 2. Un portatile si annuncia come router IPv6 | b. Dynamic ARP Inspection |
| 3. Un router domestico, collegato da un ospite, distribuisce indirizzi IPv4 | c. RA guard |
| 4. Un PC risponde agli ARP dicendo di essere il gateway | d. DHCP snooping |
| 5. A una presa vengono collegati otto dispositivi invece di uno | e. storm control |

<a id="v-l68-45"></a>
### V-L68-45 · lettura di un output, scelta singola

*Teatro Meridiana.* Dopo un riavvio serale di `R-MER1`, la mattina leggi:

```
R-MER1# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0/1.20  20   150   Standby 10.44.20.3      local           10.44.20.1
```

`R-MER2` (`10.44.20.3`) ha priorità 100. Perché `R-MER1` non è attivo?

- **A.** Non riceve gli hello di `R-MER2`.
- **B.** La sua priorità è più bassa di quella di `R-MER2`.
- **C.** Non conosce l'indirizzo virtuale.
- **D.** Non ha il preempt configurato.

<a id="v-l68-46"></a>
### V-L68-46 · scelta singola

*Osservatorio Valdorsa.* Un sensore con MAC `3c:a8:2a:0f:71:5e` si configura con SLAAC nella rete `2001:db8:7c10:25::/64` e usa l'EUI-64 modificato. Quale indirizzo globale si assegna?

- **A.** `2001:db8:7c10:25:3ea8:2a0f:71ff:fe5e`
- **B.** `2001:db8:7c10:25:3ea8:2aff:fe0f:715e`
- **C.** `2001:db8:7c10:25:3ca8:2aff:fe0f:715e`
- **D.** `2001:db8:7c10:25:3da8:2aff:fe0f:715e`

<a id="v-l68-47"></a>
### V-L68-47 · lettura di un output, scelta singola

*Cantiere Brezza.* Ieri il collegamento con la montagna è passato dalla vecchia linea alla nuova. Tutta la rete `10.61.8.0/24` si raggiunge, tranne il server `10.61.8.25`, che da un PC della sua stessa rete risponde.

```
R-BREZZA# show running-config | include ip route
ip route 0.0.0.0 0.0.0.0 10.44.255.2
ip route 10.61.8.0 255.255.255.0 10.44.255.10
ip route 10.61.8.25 255.255.255.255 10.44.255.6
```

`10.44.255.6` è l'altro capo della vecchia linea. L'interfaccia è ancora accesa, ma dall'altra parte nessuno porta più il traffico a destinazione. Che cosa fai?

- **A.** Dai alla route `/24` una distanza più bassa.
- **B.** Togli la route di default.
- **C.** Cambi il gateway del server.
- **D.** Togli la route host verso `10.44.255.6`.

<a id="v-l68-48"></a>
### V-L68-48 · scelta singola

*Teatro Meridiana.* Devi salvare la configurazione **attiva** di `R-MERIDIANA` sul server `10.44.99.40`, con autenticazione e cifratura. Quale comando scegli?

- **A.** `copy scp://backup@10.44.99.40/r-meridiana.cfg running-config`
- **B.** `copy startup-config scp://backup@10.44.99.40/r-meridiana.cfg`
- **C.** `copy running-config tftp://10.44.99.40/r-meridiana.cfg`
- **D.** `copy running-config scp://backup@10.44.99.40/r-meridiana.cfg`

<a id="v-l68-49"></a>
### V-L68-49 · scelta multipla, scegli due

*Osservatorio Valdorsa.* Un fornitore propone un sistema di **AI agentica** per le operazioni di rete. Quali due affermazioni descrivono ciò che lo distingue da un semplice assistente che risponde a domande?

- **A.** Può usare strumenti, per esempio lanciare comandi `show`, e decidere il passo successivo in base ai risultati.
- **B.** Funziona solo su reti gestite dal cloud.
- **C.** Persegue un obiettivo con più passaggi, entro i permessi che gli hai dato.
- **D.** Le sue conclusioni non hanno bisogno di verifica, perché legge dati veri.
- **E.** Sostituisce il piano di controllo degli apparati, calcolando le route al posto di OSPF.

<a id="v-l68-50"></a>
### V-L68-50 · scelta singola

*Teatro Meridiana.* Vuoi che `SW-TORRE` sia la root della VLAN 20 e la riserva per la VLAN 30. Gli altri switch hanno la priorità predefinita, tranne `SW-PALCO`, root della VLAN 30 con priorità 24576. Quali comandi dai su `SW-TORRE`?

- **A.** `spanning-tree vlan 20 root secondary` · `spanning-tree vlan 30 root primary`
- **B.** `spanning-tree vlan 20 priority 61440` · `spanning-tree vlan 30 priority 28672`
- **C.** `spanning-tree vlan 20 root primary` · `spanning-tree vlan 30 root secondary`
- **D.** `spanning-tree vlan 20 priority 100` · `spanning-tree vlan 30 priority 200`

<a id="v-l68-51"></a>
### V-L68-51 · scelta singola

*Osservatorio Valdorsa.* `R-VALDORSA` impara la default IPv6 da OSPFv3. Vuoi una route di riserva verso `2001:db8:7c10:ff::2`, che entri in tabella **solo** se quella di OSPFv3 sparisce. Quale comando scegli?

- **A.** `ipv6 route ::/0 2001:db8:7c10:ff::2 200`
- **B.** `ipv6 route ::/0 2001:db8:7c10:ff::2 90`
- **C.** `ipv6 route ::/128 2001:db8:7c10:ff::2 200`
- **D.** `ipv6 route ::/0 2001:db8:7c10:ff::2`

<a id="v-l68-52"></a>
### V-L68-52 · scelta singola

*Birrificio Tramontana.* Il nuovo SSID per i tablet trasmette **solo a 6 GHz**. Il titolare vuole una password condivisa, senza server, e vuole che chi registra il traffico non possa provare le password con calma, fuori dalla rete. Che cosa configuri?

- **A.** WPA3-Personal (SAE)
- **B.** WPA3-Enterprise
- **C.** WPA2-Personal con AES-CCMP
- **D.** Enhanced Open (OWE)

<a id="v-l68-53"></a>
### V-L68-53 · lettura di un output, scelta singola

*Cantiere Brezza.* Gli uffici sono passati da `10.44.26.0/24` a `10.44.26.0/23`. I PC `10.44.26.x` navigano, i PC `10.44.27.x` no, pur raggiungendo il gateway e le altre reti interne.

```
R-BORDO# show running-config | include nat|access-list
 ip nat outside
 ip nat inside
ip nat inside source list 10 interface GigabitEthernet0/0/0 overload
access-list 10 permit 10.44.26.0 0.0.0.255
```

Che cosa correggi?

- **A.** `ip nat inside` e `ip nat outside`, da scambiare.
- **B.** `overload`, da togliere.
- **C.** La wildcard dell'ACL 10: `0.0.1.255`.
- **D.** La regola, da riscrivere come `ip nat outside source`.

<a id="v-l68-54"></a>
### V-L68-54 · scelta multipla, scegli tre

*Cantiere Brezza.* Su Internet, fra le due sedi, qualcuno cattura questo pacchetto:

| Campo | Valore |
| --- | --- |
| IP di origine | 192.0.2.10 (router della sede A) |
| IP di destinazione | 198.51.100.20 (router della sede B) |
| Protocollo IP | 50 |
| Contenuto | illeggibile |

La VPN è configurata in modalità **tunnel**. Quali tre affermazioni sono vere?

- **A.** Il pacchetto è protetto con ESP.
- **B.** Il pacchetto è protetto con AH.
- **C.** I due indirizzi visibili sono i capi del tunnel.
- **D.** Il traffico usa la porta TCP 50.
- **E.** Gli indirizzi dei PC che si parlano non sono visibili.

<a id="v-l68-55"></a>
### V-L68-55 · lettura di un output, scelta singola

*Cantiere Brezza.* La telecamera della banchina è collegata con 92 m di UTP non schermato, che corre accanto ai cavi delle saldatrici. Le immagini si bloccano solo nelle ore di lavoro. Entrambi i capi negoziano da soli velocità e duplex. Hai già provato un'altra porta dello switch e un'altra telecamera, senza cambiamenti. Dopo `clear counters` e un'ora di lavoro leggi:

```
SW-BANCHINA# show interfaces GigabitEthernet1/0/14
GigabitEthernet1/0/14 is up, line protocol is up (connected)
  …
  Full-duplex, 1000Mb/s, media type is 10/100/1000BaseTX
  …
     1843200 packets input, 1290240000 bytes, 0 no buffer
     0 runts, 0 giants, 0 throttles
     9216 input errors, 9216 CRC, 0 frame, 0 overrun, 0 ignored
  …
     0 output errors, 0 collisions, 1 interface resets
     0 babbles, 0 late collision, 0 deferred
```

Qual è la causa più probabile?

- **A.** Una coda di uscita satura sulla porta.
- **B.** I disturbi elettromagnetici sul cavo.
- **C.** Un duplex mismatch fra switch e telecamera.
- **D.** Un cavo più lungo del limite di Ethernet.

<a id="v-l68-56"></a>
### V-L68-56 · scelta singola

*Teatro Meridiana.* Una compagnia ospite collega il proprio switch alla porta `Gi1/0/20` di `SW-TORRE`, che è root. Il collegamento **deve restare in servizio**, ma lo switch della compagnia non deve mai poter diventare la root della rete del teatro. Che cosa configuri sulla porta?

- **A.** BPDU guard
- **B.** Loop guard
- **C.** Root guard
- **D.** PortFast

<a id="v-l68-57"></a>
### V-L68-57 · lettura di un output, scegli due

*Birrificio Tramontana.* Su uno switch senza AAA, con le chiavi RSA e SSH versione 2 già a posto e l'utente `carla` creato con `username`, le linee remote sono così:

```
line vty 0 15
 password Esempio-Solo-Lab-5
 login
 transport input all
```

Vuoi che si entri **solo** in SSH e **solo** con un utente personale. Quali due comandi dai sotto `line vty 0 15`?

- **A.** `login local`
- **B.** `enable secret Esempio-Solo-Lab-6`
- **C.** `service password-encryption`
- **D.** `login`
- **E.** `transport input ssh`

<a id="v-l68-58"></a>
### V-L68-58 · calcolo

*Cantiere Brezza.* Tutti gli switch usano i costi **lunghi**: 200.000 per 100 Mbit/s, 20.000 per 1 Gbit/s, 2.000 per 10 Gbit/s. `SW-GRU` ha tre strade verso la root `SW-BANCHINA`:

| Porta di `SW-GRU` | Percorso |
| --- | --- |
| Fa1/0/1 | diretta alla root, 100 Mbit/s |
| Gi1/0/2 | 1 Gbit/s fino a `SW-HANGAR`, poi 1 Gbit/s fino alla root |
| Gi1/0/3 | 1 Gbit/s fino a `SW-UFFICI`, poi 10 Gbit/s fino alla root |

Qual è la root port di `SW-GRU`, e quanto costa la sua strada?

<a id="v-l68-59"></a>
### V-L68-59 · lettura di un output, scelta singola

*Osservatorio Valdorsa.* I PC della cupola ricevono gli annunci del router, ma hanno soltanto un indirizzo `fe80::`. Devono ottenere l'indirizzo globale con SLAAC. Sul router leggi:

```
R-VALDORSA# show ipv6 interface GigabitEthernet0/0/1
GigabitEthernet0/0/1 is up, line protocol is up
  IPv6 is enabled, link-local address is FE80::1
  …
  Global unicast address(es):
    2001:DB8:7C10:A1::1, subnet is 2001:DB8:7C10:A1::/80
  Joined group address(es):
    FF02::1
    FF02::2
    …
```

Che cosa correggi?

- **A.** Porti il prefisso dell'interfaccia a `/64`.
- **B.** Aggiungi `ipv6 unicast-routing`.
- **C.** Sostituisci il link-local `FE80::1` con un indirizzo EUI-64.
- **D.** Configuri a mano il gateway sui PC.

<a id="v-l68-60"></a>
### V-L68-60 · lettura di un output, scelta singola

*Osservatorio Valdorsa.* Il sito si è spostato su un nuovo server. Solo i client con IPv6 vedono ancora la pagina vecchia, anche dopo aver svuotato la cache e molte ore dopo il cambio.

```
$ dig +noall +answer www.valdorsa.example A
www.valdorsa.example.   300   IN   A      203.0.113.61
$ dig +noall +answer www.valdorsa.example AAAA
www.valdorsa.example.   300   IN   AAAA   2001:db8:7c10:5::60
```

Il nuovo server ha `203.0.113.61` e `2001:db8:7c10:5::61`. Che cosa correggi?

- **A.** Il TTL dei due record
- **B.** Il record AAAA
- **C.** Il record A
- **D.** Il record PTR del vecchio server

> **Fine della prova A.** Segna l'ora e il numero di domande senza risposta. Per la correzione vai al [paragrafo 68.8](#l68_8), poi al [68.10](#l68_10). La prova B è per un altro giorno.

---

<a id="l68_7"></a>
## 68.7 Simulazione B

**60 domande, 120 minuti.** Comincia solo dopo aver corretto la prova A e ripassato, a una o due settimane di distanza. Stesse condizioni: risposta e sicurezza per ogni domanda, nessun aiuto. Le soluzioni sono nel paragrafo 68.9.

<a id="v-l68-61"></a>
### V-L68-61 · lettura di un output, scelta singola

*Vivai Collinverde.* Il canale fra due switch non si forma. Le porte sono uguali in tutto.

```
SW-NEGOZIO# show etherchannel summary
…
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
3      Po3(SD)         LACP      Gi1/0/1(I)  Gi1/0/2(I)

SW-NEGOZIO# show running-config interface GigabitEthernet1/0/1 | include channel
 channel-group 3 mode passive
SW-SERRE# show running-config interface GigabitEthernet1/0/1 | include channel
 channel-group 3 mode passive
```

Qual è la correzione minima?

- **A.** `channel-group 3 mode active` sulle porte di `SW-SERRE`
- **B.** Un numero di gruppo diverso su `SW-SERRE`
- **C.** `channel-group 3 mode on` su `SW-NEGOZIO`
- **D.** `channel-group 3 mode desirable` su tutti e due

<a id="v-l68-62"></a>
### V-L68-62 · scelta singola

*Funivie Altacresta.* Un'ACL **standard** deve impedire alla rete dei maestri di sci, `10.75.40.0/24`, di raggiungere la rete della contabilità, `10.75.80.0/24`, e **solo** quella. Le due reti sono su interfacce diverse dello stesso router: maestri su G0/0/1, contabilità su G0/0/2, Internet su G0/0/0. Quale scelta è giusta?

- **A.** `deny 10.75.80.0 0.0.0.255` e `permit any`, in uscita su G0/0/2
- **B.** `deny 10.75.40.0 0.0.0.255`, da sola, in uscita su G0/0/2
- **C.** `deny 10.75.40.0 0.0.0.255` e `permit any`, in ingresso su G0/0/1
- **D.** `deny 10.75.40.0 0.0.0.255` e `permit any`, in uscita su G0/0/2

<a id="v-l68-63"></a>
### V-L68-63 · scelta singola

*Funivie Altacresta.* La configurazione voluta di 60 switch sta in file YAML in un archivio con le versioni. Ogni modifica passa dalla revisione di un collega; poi uno strumento la applica, e la notte riporta gli switch che si sono discostati allo stato scritto nei file. Come si chiama questo approccio?

- **A.** Gestione con un controller SDN
- **B.** Infrastruttura come codice
- **C.** Gestione per dispositivo
- **D.** Gestione dal cloud

<a id="v-l68-64"></a>
### V-L68-64 · scelta multipla, scegli tre

*Funivie Altacresta.* Un firewall si collega a `SW-VALLE` con **due cavi in LACP** e porta le VLAN 20 e 60, con etichetta. Quali tre comandi servono sulle due porte dello switch?

- **A.** `switchport access vlan 20`
- **B.** `channel-group 4 mode desirable`
- **C.** `switchport trunk allowed vlan 20,60`
- **D.** `switchport mode trunk`
- **E.** `channel-group 4 mode active`
- **F.** `switchport voice vlan 60`

<a id="v-l68-65"></a>
### V-L68-65 · calcolo

*Funivie Altacresta.* Su **tutti** i router c'è `auto-cost reference-bandwidth 10000`. Da `R-VALLE` si arriva alla LAN di `R-MONTE` per due strade (le velocità sono quelle delle interfacce di uscita, LAN finale compresa):

| Strada | Interfacce di uscita |
| --- | --- |
| 1 | 1 Gbit/s, poi 1 Gbit/s, poi LAN a 1 Gbit/s |
| 2 | 100 Mbit/s, poi LAN a 1 Gbit/s |

Calcola il costo delle due strade. Quale finisce nella tabella di routing?

<a id="v-l68-66"></a>
### V-L68-66 · lettura di un output, scelta singola

*Funivie Altacresta.* `R-VALLE` ha due uscite, tutte e due attraverso uno switch del provider:

```
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0/0 198.51.100.5
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0/2 198.51.100.9 10
```

Il router `198.51.100.5` del provider si blocca, ma la G0/0/0 di `R-VALLE` resta `up/up`. Internet non funziona. Perché la seconda route non subentra?

- **A.** La seconda route ha il next hop fuori dalle reti connesse.
- **B.** La prima route resta in tabella: l'interfaccia è accesa.
- **C.** Una default non può avere una riserva.
- **D.** La distanza 10 è troppo bassa per una riserva.

<a id="v-l68-67"></a>
### V-L68-67 · calcolo

*Funivie Altacresta.* Il provider assegna `2001:db8:b20e:4c00::/56`. Scrivi: (a) quante reti /64 puoi ricavarne; (b) la prima; (c) l'ultima.

<a id="v-l68-68"></a>
### V-L68-68 · configurazione da completare

*Vivai Collinverde.* La porta della cassa deve accettare **al massimo due** indirizzi MAC, impararli e scriverli nella configurazione; in caso di violazione deve scartare i frame, contarli e mandare un messaggio di log, **senza spegnersi**. Completa.

```
SW-NEGOZIO(config)# interface GigabitEthernet1/0/6
SW-NEGOZIO(config-if)# switchport mode access
SW-NEGOZIO(config-if)# switchport port-security maximum [1]
SW-NEGOZIO(config-if)# switchport port-security mac-address [2]
SW-NEGOZIO(config-if)# switchport port-security violation [3]
SW-NEGOZIO(config-if)# switchport port-security
```

<a id="v-l68-69"></a>
### V-L68-69 · abbinamento

*Museo Ardesia.* Questa ACL è applicata **in ingresso** sull'interfaccia dei visitatori, `10.75.30.0/24`:

```
R-ARDESIA# show access-lists VISITATORI
Extended IP access list VISITATORI
    10 permit udp 10.75.30.0 0.0.0.255 host 10.75.99.53 eq domain
    20 deny ip 10.75.30.0 0.0.0.255 10.75.0.0 0.0.255.255
    30 permit tcp 10.75.30.0 0.0.0.255 any eq 443
```

Abbina ogni pacchetto di `10.75.30.40` alla riga che decide.

| Pacchetto | Riga |
| --- | --- |
| 1. TCP verso `203.0.113.80`, porta 80 | a. riga 10 |
| 2. TCP verso `203.0.113.80`, porta 443 | b. `deny` implicito |
| 3. TCP verso `10.75.60.15`, porta 443 | c. riga 30 |
| 4. UDP verso `10.75.99.53`, porta 53 | d. riga 20 |

<a id="v-l68-70"></a>
### V-L68-70 · scelta singola

*Museo Ardesia.* Due soli router sono collegati con un cavo Ethernet. Vuoi che OSPF non perda tempo a eleggere DR e BDR su quel collegamento. Quale configurazione scegli?

- **A.** `passive-interface` sulle due interfacce
- **B.** `ip ospf priority 255` sulle due interfacce
- **C.** `ip ospf priority 0` su un solo lato
- **D.** `ip ospf network point-to-point` sulle due interfacce

<a id="v-l68-71"></a>
### V-L68-71 · scelta singola

*Stamperia Quarzo.* Due server, tutti e due con un indirizzo pubblico, devono cifrare le comunicazioni **fra loro**, senza passare da un gateway VPN e aggiungendo meno byte possibile. Non è un problema se gli indirizzi dei due server si vedono. Quale combinazione scegli?

- **A.** AH in modalità trasporto
- **B.** ESP in modalità trasporto
- **C.** ESP in modalità tunnel
- **D.** AH in modalità tunnel

<a id="v-l68-72"></a>
### V-L68-72 · lettura di un output, scelta singola

*Museo Ardesia.* Colleghi il terzo access point alla `Gi1/0/7`, ma resta spento.

```
SW-ATRIO# show power inline
Module   Available     Used     Remaining
          (Watts)     (Watts)    (Watts)
------   ---------   --------   ---------
1           120.0      106.2        13.8
Interface Admin  Oper       Power   Device              Class Max
                            (Watts)
--------- ------ ---------- ------- ------------------- ----- ----
Gi1/0/1   auto   on         30.0    AP-SALA1            4     30.0
Gi1/0/2   auto   on         30.0    AP-SALA2            4     30.0
Gi1/0/3   auto   on         15.4    Ieee PD             3     30.0
Gi1/0/4   auto   on         15.4    Ieee PD             3     30.0
Gi1/0/5   auto   on         15.4    Ieee PD             3     30.0
Gi1/0/7   auto   power-deny 0.0     n/a                 n/a   30.0
```

Il terzo access point è uguale ai primi due. Perché non si accende?

- **A.** Il budget residuo non basta.
- **B.** La porta ha il PoE disattivato.
- **C.** L'access point è di una classe che lo switch non conosce.
- **D.** La porta non può dare più di 15,4 W.

<a id="v-l68-73"></a>
### V-L68-73 · scelta multipla, scegli due

*Funivie Altacresta.* La stazione a valle e quella a monte distano 2 km, unite da una coppia di fibre **monomodali** in buono stato. A valle c'è un modulo 1000BASE-LX, a monte un 1000BASE-SX. Scopri anche che le due fibre collegano trasmettitore con trasmettitore e ricevitore con ricevitore. La porta è `notconnect`. Quali due interventi servono?

- **A.** Sostituire la tratta con fibra multimodale.
- **B.** Montare un 1000BASE-LX anche a monte.
- **C.** Montare un 1000BASE-SX anche a valle.
- **D.** Scambiare le due fibre a **entrambi** i capi.
- **E.** Scambiare le due fibre a **uno** dei capi.

<a id="v-l68-74"></a>
### V-L68-74 · lettura di un output, scelta singola

*Vivai Collinverde.* Gli utenti del negozio segnalano interruzioni brevi. Nel log del 9 marzo 2027 (qui senza data, millesimi e fuso):

```
SW-NEGOZIO# show logging
…
10:14:02: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/24, changed state to down
10:14:03: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/24, changed state to down
10:14:07: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/24, changed state to up
10:14:08: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/24, changed state to up
10:16:31: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/24, changed state to down
…
```

La sequenza si ripete ogni pochi minuti, per tutta la mattina. Da dove cominci?

- **A.** Dalla tabella di routing del gateway.
- **B.** Dal cavo e dall'apparato collegati alla Gi1/0/24.
- **C.** Dalla VLAN della porta.
- **D.** Da chi ha scritto `shutdown` sulla porta.

<a id="v-l68-75"></a>
### V-L68-75 · lettura di un output, scelta singola

*Museo Ardesia.* La rete ha apparati di più marche, quindi usi LLDP. Lo schema dice: Gi1/0/1 switch `SW-DEPOSITO`; Gi1/0/10 access point; Gi1/0/11 telefono della portineria; Gi1/0/15 PC del custode. Tutti i telefoni e gli access point annunciano con LLDP.

```
SW-ATRIO# show lldp neighbors
Capability codes:
    (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
    (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other

Device ID           Local Intf     Hold-time  Capability      Port ID
SW-DEPOSITO         Gi1/0/1        120        B               Gi1/0/24
AP-ATRIO            Gi1/0/10       120        B,W             eth0
GS308T-portineria   Gi1/0/11       120        B               8

Total entries displayed: 3
```

Quale voce dello schema è smentita?

- **A.** `SW-DEPOSITO` sulla Gi1/0/1: dovrebbe avere la lettera S.
- **B.** L'access point sulla Gi1/0/10: ha la lettera B.
- **C.** Il PC del custode sulla Gi1/0/15: non compare, quindi non c'è.
- **D.** Il telefono della portineria sulla Gi1/0/11.

<a id="v-l68-76"></a>
### V-L68-76 · configurazione da completare

*Vivai Collinverde.* Il router deve distribuire gli indirizzi della rete `10.75.30.0/24`. Il gateway è `10.75.30.1`; gli indirizzi da `.1` a `.20` non vanno **mai** assegnati. Completa.

```
R-VIVAI(config)# [1]
R-VIVAI(config)# ip dhcp pool SERRE
R-VIVAI(dhcp-config)# network [2]
R-VIVAI(dhcp-config)# [3]
R-VIVAI(dhcp-config)# dns-server 10.75.99.53
```

<a id="v-l68-77"></a>
### V-L68-77 · scelta multipla, scegli tre

*Funivie Altacresta.* Uno switch ha `logging host 10.75.99.20` e `logging trap warnings`. Quali tre messaggi arrivano al server?

- **A.** `%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Gi1/0/16 with BPDU Guard enabled. Disabling port.`
- **B.** `%SYS-5-CONFIG_I: Configured from console by admin on vty0`
- **C.** `%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/9, changed state to down`
- **D.** `%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet1/0/1 (1), with SW-MONTE GigabitEthernet1/0/24 (999).`
- **E.** `%LINK-3-UPDOWN: Interface GigabitEthernet1/0/9, changed state to down`

<a id="v-l68-78"></a>
### V-L68-78 · scelta multipla, scegli tre

*Funivie Altacresta.* Lo switch multilayer `SW-VALLE` ha le VLAN 20 e 30, già create e con porte di accesso attive. Deve **instradare** fra le due, senza altri router. Quali tre configurazioni servono?

- **A.** `ip default-gateway` con l'indirizzo della VLAN 20
- **B.** Una SVI `interface vlan 30` con l'indirizzo che farà da gateway ai suoi PC
- **C.** Una SVI `interface vlan 20` con l'indirizzo che farà da gateway ai suoi PC
- **D.** `encapsulation dot1Q 20` sulla porta dei PC
- **E.** `ip routing` in configurazione globale

<a id="v-l68-79"></a>
### V-L68-79 · riordino

*Vivai Collinverde.* Un PC cablato «non va su Internet». Metti i controlli in ordine, dal vicino al lontano, così che ogni passo riuscito escluda i precedenti.

- **A.** Ping al gateway
- **B.** Apertura del sito nel browser
- **C.** Risoluzione di un nome con `nslookup`
- **D.** Ping a un indirizzo IP esterno
- **E.** Spia della porta e stato del collegamento
- **F.** Indirizzo e maschera del PC

<a id="v-l68-80"></a>
### V-L68-80 · configurazione da completare

*Museo Ardesia.* Il router vicino, su G0/0/1, ha solo l'indirizzo link-local `fe80::2`. Attraverso di lui si arriva al server `2001:db8:b20e:60::15`. Completa la route **host** verso quel server.

```
R-ARDESIA(config)# ipv6 route 2001:db8:b20e:60::15/[1] [2] [3]
```

<a id="v-l68-81"></a>
### V-L68-81 · calcolo

*Vivai Collinverde.* Nella VLAN 40 la root attuale mostra `Priority 20520`. Vuoi che `SW-SERRE` diventi root **qualunque sia il suo MAC**, con `spanning-tree vlan 40 priority …`. Qual è il valore **più alto** che puoi scrivere?

<a id="v-l68-82"></a>
### V-L68-82 · scelta singola

*Museo Ardesia.* Con il tester controlli un cavo trovato in un cassetto. I fili collegano questi pin:

| Capo A | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Capo B | 3 | 6 | 1 | 4 | 5 | 2 | 7 | 8 |

Che cavo è, e a che cosa serve per tradizione?

- **A.** È un cavo console, per la prima configurazione.
- **B.** È un cavo guasto: i pin 1, 2, 3 e 6 sono montati per errore.
- **C.** È un cavo dritto, per collegare un PC a uno switch.
- **D.** È un cavo incrociato, per collegare due switch senza Auto-MDIX.

<a id="v-l68-83"></a>
### V-L68-83 · lettura di un output, scelta singola

*Museo Ardesia.* Su `SW-ATRIO` leggi:

```
SW-ATRIO# show spanning-tree vlan 10 | begin Interface
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi1/0/1             Root FWD 4         128.1    P2p
Gi1/0/3             Desg BKN*4         128.3    P2p *ROOT_Inc
Gi1/0/5             Desg FWD 4         128.5    P2p Edge
```

Che cosa è successo alla `Gi1/0/3`?

- **A.** Root guard l'ha bloccata per BPDU migliori della root.
- **B.** Loop guard l'ha bloccata: non arrivano più BPDU.
- **C.** È la porta di riserva verso la root.
- **D.** BPDU guard l'ha spenta: serve `shutdown` e poi `no shutdown`.

<a id="v-l68-84"></a>
### V-L68-84 · lettura di un output, scelta singola

*Vivai Collinverde.* Leggi due righe della tabella di `R-VIVAI`:

```
C     10.75.20.0/24 is directly connected, GigabitEthernet0/0/1
O     10.75.20.128/25 [110/2] via 10.75.255.6, 00:03:51, GigabitEthernet0/0/2
```

Dove va un pacchetto per `10.75.20.200`?

- **A.** Da G0/0/1, perché una rete connessa ha distanza 0.
- **B.** Da G0/0/2, verso `10.75.255.6`.
- **C.** Metà da una parte e metà dall'altra.
- **D.** Viene scartato, perché le due righe si contraddicono.

<a id="v-l68-85"></a>
### V-L68-85 · scelta singola

*Funivie Altacresta.* Tre ditte esterne gestiscono gli stessi switch. Serve decidere, **comando per comando**, che cosa può fare ciascuna, e tenere il registro dei comandi. Quale soluzione scegli?

- **A.** Utenti locali con `privilege 15` per tutte le ditte
- **B.** TACACS+, perché separa autorizzazione e autenticazione
- **C.** 802.1X sulle porte degli switch
- **D.** RADIUS, perché cifra l'intero messaggio

<a id="v-l68-86"></a>
### V-L68-86 · lettura di un output, scelta singola

*Museo Ardesia.* Tre PC della biblioteca interna navigano a singhiozzo; gli altri vanno bene. Il server DHCP ufficiale è `10.75.99.10` e il gateway vero è `10.75.20.1`. Su uno dei tre:

```
C:\>ipconfig /all
…
   DHCP abilitato . . . . . . . . . . : Sì
   Indirizzo IPv4 . . . . . . . . . . : 10.75.20.134(Preferenziale)
   Subnet mask . . . . . . . . . . .  : 255.255.255.0
   Gateway predefinito . . . . . . .  : 10.75.20.66
   Server DHCP . . . . . . . . . . .  : 10.75.20.66
   Server DNS . . . . . . . . . . . . : 10.75.20.66
```

Qual è la lettura più plausibile?

- **A.** La maschera è sbagliata per la rete della biblioteca.
- **B.** Il PC ha un indirizzo fisso scritto male.
- **C.** Il server ufficiale ha finito gli indirizzi.
- **D.** Un dispositivo non autorizzato, `10.75.20.66`, fa da server DHCP.

<a id="v-l68-87"></a>
### V-L68-87 · configurazione da completare

*Stamperia Quarzo.* Il gruppo dell'inventario si chiama `switch_quarzo`. Il playbook deve **leggere** la tabella delle VLAN da tutti gli switch, senza cambiare niente. Completa.

```yaml
- name: Leggi le VLAN
  hosts: [1]
  gather_facts: false
  tasks:
    - name: Esegui il comando
      cisco.ios.[2]:
        [3]:
          - show vlan brief
      register: risultato
```

<a id="v-l68-88"></a>
### V-L68-88 · lettura di un output, scelta singola

*Stamperia Quarzo.* Un PC con indirizzo fisso, appena spostato in un altro ufficio, non raggiunge niente. Sul PC catturi:

| N. | Tempo (s) | Origine | Destinazione | Informazioni |
| --- | --- | --- | --- | --- |
| 1 | 0,000 | PC | broadcast | ARP: Who has 10.75.40.1? Tell 10.75.40.57 |
| 2 | 1,002 | PC | broadcast | ARP: Who has 10.75.40.1? Tell 10.75.40.57 |
| 3 | 2,005 | PC | broadcast | ARP: Who has 10.75.40.1? Tell 10.75.40.57 |

`10.75.40.1` è il gateway della VLAN 40 e, dagli altri PC della VLAN 40, risponde. Che cosa controlli per primo?

- **A.** La route di default del router.
- **B.** Un'ACL che blocca il ping verso il gateway.
- **C.** La VLAN della porta a cui è collegato ora il PC.
- **D.** Il server DNS scritto sul PC.

<a id="v-l68-89"></a>
### V-L68-89 · abbinamento

*Museo Ardesia.* Abbina ogni sintomo al record da controllare **per primo**.

| Sintomo | Record |
| --- | --- |
| 1. Un client solo IPv6 non apre il sito; i client IPv4 sì | a. AAAA |
| 2. Un controllo inverso su un indirizzo del museo restituisce un nome vecchio | b. MX |
| 3. Dopo il cambio di gestore, tutta la zona è ancora servita dai vecchi server DNS | c. CNAME |
| 4. `shop.ardesia.example` è un alias del negozio online, che ha cambiato nome | d. NS |
| 5. La posta diretta al dominio non arriva più; il sito funziona | e. PTR |

<a id="v-l68-90"></a>
### V-L68-90 · calcolo

*Vivai Collinverde.* Devi dividere `10.75.12.0/24` in tre reti: serre (50 host), negozio (25 host), ufficio (10 host). Usi per ciascuna la rete più piccola che basta e le metti una dopo l'altra, dalla più grande alla più piccola, partendo da `10.75.12.0`. Scrivi le tre reti e il primo indirizzo che resta libero.

<a id="v-l68-91"></a>
### V-L68-91 · lettura di un output, scelta singola

*Museo Ardesia.* Sul PC della biglietteria, che naviga senza problemi anche in IPv6, leggi:

```
   Indirizzo IPv6 . . . . . . . . . . . . . . . . . : 2001:db8:b20e:14:9d1c:40ff:7a52:e803(Preferenziale)
   Indirizzo IPv6 locale rispetto al collegamento . : fe80::51b3:8e0a:77c4:12d9%12(Preferenziale)
   …
   Gateway predefinito . . . . . . . . . . . . . .  : fe80::1%12
                                                      10.75.20.1
```

Un collega dice: «Il gateway IPv6 è sbagliato: dovrebbe cominciare con `2001:db8:b20e:14:`». Che cosa rispondi?

- **A.** Ha ragione: `fe80::1` si usa solo quando manca un indirizzo globale.
- **B.** Ha torto: il gateway imparato dagli annunci del router è il suo link-local.
- **C.** Ha ragione: il gateway dev'essere nella stessa rete globale del PC.
- **D.** Ha torto: il gateway IPv6 non serve, basta quello IPv4.

<a id="v-l68-92"></a>
### V-L68-92 · scelta singola

*Museo Ardesia.* Alcuni PC della sala studio hanno **due** gateway IPv6, `fe80::1` (il router vero) e `fe80::a4c2:17ff:fe33:5b01`. Il secondo è il portatile di un visitatore. Quale funzione, sulle porte della sala, avrebbe scartato i suoi annunci?

- **A.** RA guard, con ruolo *host*
- **B.** BPDU guard
- **C.** DHCP snooping
- **D.** Dynamic ARP Inspection

<a id="v-l68-93"></a>
### V-L68-93 · scelta multipla, scegli tre

*Museo Ardesia.* Nella sala grande entrano fino a 200 visitatori, quasi tutti con telefoni recenti a doppia banda. Quali tre scelte aiutano a servire **molti** client insieme?

- **A.** Usare canali da 40 MHz a 2,4 GHz, per raddoppiare la velocità.
- **B.** Usare più access point, vicini e a potenza moderata, su canali diversi.
- **C.** Nascondere l'SSID, per ridurre il traffico.
- **D.** Trasmettere alla massima potenza da un solo access point.
- **E.** Portare i client sui 5 GHz, dove i canali non sovrapposti sono molti di più.
- **F.** Lasciare i 2,4 GHz a 20 MHz, sui canali 1, 6 e 11.

<a id="v-l68-94"></a>
### V-L68-94 · lettura di un output, scelta singola

*Stamperia Quarzo.* La nuova stampante di etichette ha l'indirizzo fisso `10.75.40.9/24` e il gateway `10.75.40.1`, quelli della VLAN 40. Nessuno la raggiunge.

```
SW-QUARZO# show interfaces status
Port         Name               Status       Vlan       Duplex  Speed Type
…
Gi1/0/11     PC spedizioni      connected    40         a-full a-1000 10/100/1000BaseTX
Gi1/0/12     Etichette          connected    1          a-full  a-100 10/100/1000BaseTX
Gi1/0/24     Uplink             connected    trunk      a-full a-1000 10/100/1000BaseTX
```

Che cosa fai sulla `Gi1/0/12`?

- **A.** `no shutdown`
- **B.** `speed 1000`
- **C.** `switchport access vlan 40`
- **D.** `switchport mode trunk`

<a id="v-l68-95"></a>
### V-L68-95 · scelta singola

*Stamperia Quarzo.* Il provider assegna la rete pubblica `203.0.113.40/29` e usa per sé il primo host, che sarà il tuo gateway. Quale indirizzo puoi dare al tuo router?

- **A.** `203.0.113.46`
- **B.** `203.0.113.48`
- **C.** `203.0.113.47`
- **D.** `203.0.113.41`

<a id="v-l68-96"></a>
### V-L68-96 · lettura di un output, scelta singola

*Vivai Collinverde.* Una vecchia centralina lavora solo a 100 Mbit/s in half duplex, e i due capi sono impostati apposta così. Da quando è stata spostata nella serra più lontana, la rete è lenta.

```
SW-SERRE# show interfaces FastEthernet0/11
FastEthernet0/11 is up, line protocol is up (connected)
  …
  Half-duplex, 100Mb/s, media type is 10/100BaseTX
  …
     417 input errors, 396 CRC, 0 frame, 0 overrun, 0 ignored
  …
     812 output errors, 5210 collisions, 1 interface resets
     0 babbles, 812 late collision, 0 deferred
```

Qual è la causa più probabile?

- **A.** Le normali collisioni del half duplex.
- **B.** Un duplex mismatch.
- **C.** La velocità diversa ai due capi.
- **D.** Un cavo più lungo di 100 m.

<a id="v-l68-97"></a>
### V-L68-97 · lettura di un output, scelta singola

*Funivie Altacresta.* Un assistente di rete con AI ha letto l'output che segue e scrive: «La porta perde il 2% dei frame in ingresso per colpa del cavo: va sostituito subito».

```
SW-MONTE# show interfaces GigabitEthernet1/0/9
GigabitEthernet1/0/9 is up, line protocol is up (connected)
  …
  Full-duplex, 1000Mb/s, media type is 10/100/1000BaseTX
  Last clearing of "show interface" counters never
  Input queue: 0/2000/0/0 (size/max/drops/flushes); Total output drops: 20480
  …
     88064000 packets input, 61203480000 bytes, 0 no buffer
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     1024000 packets output, 812441600 bytes, 0 underruns
```

Come valuti la raccomandazione?

- **A.** È sbagliata: gli errori in ingresso sono zero, e gli scarti in uscita indicano congestione.
- **B.** È giusta: 20.480 errori su 1.024.000 frame sono il 2%.
- **C.** È giusta nella sostanza: conviene cambiare il cavo, non costa niente.
- **D.** È sbagliata: i contatori non sono mai stati azzerati, quindi l'output non dice nulla.

<a id="v-l68-98"></a>
### V-L68-98 · scelta multipla, scegli tre

*Stamperia Quarzo.* Dal tuo PC vuoi copiare un file **verso** il router con un client SCP: è il router a fare da server. Quali tre condizioni servono sul router?

- **A.** `tftp-server flash:`
- **B.** Un utente con privilegi sufficienti per scrivere i file
- **C.** `ip scp server enable`
- **D.** SSH funzionante
- **E.** La porta UDP 69 aperta nel firewall

<a id="v-l68-99"></a>
### V-L68-99 · lettura di un output, scelta singola

*Museo Ardesia.* Dopo la sostituzione di uno switch, nel log di `SW-ATRIO` compare ogni minuto questo messaggio, qui diviso su due righe:

```
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet1/0/1 (1),
 with SW-DEPOSITO GigabitEthernet1/0/24 (999).
```

Su `SW-ATRIO`, `show interfaces trunk` indica 1 come VLAN nativa della Gi1/0/1. La regola del museo è che la VLAN nativa dei trunk sia la 999. Quale comando dai, e dove?

- **A.** `no cdp enable` su `SW-ATRIO`, Gi1/0/1
- **B.** `switchport trunk native vlan 1` su `SW-DEPOSITO`, Gi1/0/24
- **C.** `switchport trunk native vlan 999` su `SW-ATRIO`, Gi1/0/1
- **D.** `switchport trunk native vlan 999` su `SW-DEPOSITO`, Gi1/0/24

<a id="v-l68-100"></a>
### V-L68-100 · calcolo

*Vivai Collinverde.* Il sistema di monitoraggio legge con SNMP il contatore dei byte in uscita (64 bit) di un'interfaccia: alle 10:00:00 vale 1.200.000.000, alle 10:05:00 vale 1.950.000.000. Qual è la velocità media in uscita, in Mbit/s? Se l'interfaccia è da 100 Mbit/s, quanto è occupata?

<a id="v-l68-101"></a>
### V-L68-101 · configurazione da completare

*Museo Ardesia.* Il trunk `Gi1/0/2` porta già le VLAN 10, 20 e 999. Devi **aggiungere** la VLAN 40 senza toccare le altre, fissare la nativa a 999 e spegnere DTP. Completa.

```
SW-ATRIO(config)# interface GigabitEthernet1/0/2
SW-ATRIO(config-if)# switchport mode trunk
SW-ATRIO(config-if)# switchport trunk allowed vlan [1]
SW-ATRIO(config-if)# switchport trunk native vlan [2]
SW-ATRIO(config-if)# switchport [3]
```

<a id="v-l68-102"></a>
### V-L68-102 · scelta singola

*Funivie Altacresta.* Un agente AI sorveglia la rete e ha il permesso di **proporre** modifiche. Scrive: «Sulla Gi1/0/24 di `SW-VALLE` vedo 41 cambiamenti di topologia STP in un'ora. Consiglio di disattivare Spanning Tree sulla VLAN 20: il problema sparirà. Confermi?». Fra gli switch ci sono collegamenti ridondanti. Che cosa fai?

- **A.** Confermi: l'agente ha letto i dati veri degli switch.
- **B.** Confermi, ma chiedi di farlo di notte.
- **C.** Rifiuti e cerchi la causa dei cambiamenti di topologia.
- **D.** Rifiuti e spegni l'agente: in una rete l'AI non serve.

<a id="v-l68-103"></a>
### V-L68-103 · lettura di un output, scelta singola

*Vivai Collinverde.* Su `R-VIVAI` leggi:

```
R-VIVAI# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
tcp  198.51.100.30:5063    10.75.20.18:51204     203.0.113.9:443       203.0.113.9:443
tcp  198.51.100.30:5064    10.75.20.41:51204     203.0.113.9:443       203.0.113.9:443
udp  198.51.100.30:5065    10.75.30.22:49977     203.0.113.53:53       203.0.113.53:53
```

Arriva un segmento TCP da `203.0.113.9:443` a `198.51.100.30:5064`. A chi lo consegna il router?

- **A.** A `10.75.20.18`, porta 51204
- **B.** A `10.75.30.22`, porta 49977
- **C.** A `10.75.20.41`, porta 5064
- **D.** A `10.75.20.41`, porta 51204

<a id="v-l68-104"></a>
### V-L68-104 · scelta singola

*Stamperia Quarzo.* Nel reparto di confezione i telefoni Wi-Fi hanno l'audio a scatti. Con l'app di misura leggi: segnale −74 dBm, rumore −95 dBm. Come riferimenti per la voce usi almeno −67 dBm di segnale e almeno 25 dB di SNR. Che cosa concludi?

- **A.** Va bene il segnale, ma non l'SNR.
- **B.** Va bene l'SNR, ma non il segnale.
- **C.** Tutti e due i valori vanno bene.
- **D.** Nessuno dei due basta.

<a id="v-l68-105"></a>
### V-L68-105 · configurazione da completare

*Funivie Altacresta.* Tutta la rete `10.75.16.0/20` deve uscire su Internet con l'**unico** indirizzo dell'interfaccia G0/0/0. Le interfacce sono già `inside` e `outside`. Completa.

```
R-VALLE(config)# access-list 5 permit 10.75.16.0 [1]
R-VALLE(config)# ip nat inside source list [2] interface GigabitEthernet0/0/0 [3]
```

<a id="v-l68-106"></a>
### V-L68-106 · riordino

*Funivie Altacresta.* Due router usano HSRP. Quello attivo si spegne di colpo. Metti in ordine ciò che accade.

- **A.** Il router di riserva passa allo stato *Active*.
- **B.** Sul router di riserva scade il tempo di *hold*.
- **C.** I frame dei PC verso il gateway arrivano al nuovo attivo.
- **D.** Gli switch aggiornano la porta da cui si raggiunge il MAC virtuale.
- **E.** Il nuovo attivo manda un ARP gratuito con il MAC virtuale.
- **F.** Il router di riserva non sente più gli hello.

<a id="v-l68-107"></a>
### V-L68-107 · lettura di un output, scelta singola

*Vivai Collinverde.* I PC non raggiungono la LAN del deposito, `2001:db8:b20e:60::/64`, dietro il router `2001:db8:b20e:f0::2`. Il collegamento fra i router funziona e il deposito ha la route di ritorno.

```
R-VIVAI# show ipv6 route static
…
S   2001:DB8:B20E:6::/64 [1/0]
     via 2001:DB8:B20E:F0::2
```

Non ci sono altre route statiche né una default. Che cosa correggi?

- **A.** Il next hop: deve essere un link-local.
- **B.** La distanza amministrativa: deve essere più bassa di 1.
- **C.** Il prefisso della route: `2001:db8:b20e:60::/64`.
- **D.** Niente: `6` è l'abbreviazione di `60`.

<a id="v-l68-108"></a>
### V-L68-108 · scelta singola

*Funivie Altacresta.* Fra due switch ci sono due collegamenti in fibra, uno dei quali in riserva; tutti e due passano da convertitori rame-fibra. Si guasta **una sola** delle due fibre della riserva: grazie al convertitore la porta dello switch resta accesa, ma non riceve più BPDU. Dopo circa mezzo minuto STP la mette in inoltro e nasce un anello. Quale funzione lo avrebbe evitato?

- **A.** PortFast
- **B.** BPDU guard
- **C.** Loop guard
- **D.** Root guard

<a id="v-l68-109"></a>
### V-L68-109 · lettura di un output, scegli tre

*Museo Ardesia.* Leggi:

```
R-ARDESIA# show ip route ospf
…
O*E2  0.0.0.0/0 [110/1] via 10.75.255.2, 01:20:07, GigabitEthernet0/0/0
      10.0.0.0/8 is variably subnetted, 9 subnets, 3 masks
O        10.75.64.0/20 [110/12] via 10.75.255.10, 01:20:07, GigabitEthernet0/0/2
                       [110/12] via 10.75.255.6, 01:20:07, GigabitEthernet0/0/1
```

Quali tre affermazioni sono vere?

- **A.** Il traffico verso `10.75.64.0/20` si divide fra due strade.
- **B.** Per `10.75.64.0/20` si usa G0/0/1; l'altra strada è di riserva.
- **C.** La route di default è stata imparata da un altro router OSPF.
- **D.** La rete `10.75.64.0/20` finisce a `10.75.64.255`.
- **E.** Il costo OSPF verso `10.75.64.0/20` è 12.

<a id="v-l68-110"></a>
### V-L68-110 · scelta singola

*Vivai Collinverde.* Nella VLAN 20 la root è `SW-NEGOZIO`. `SW-SERRE` e `SW-UFFICI` sono collegati alla root con un cavo da 1 Gbit/s ciascuno, e sono collegati anche **fra loro** con un cavo da 100 Mbit/s. I costi sono quelli corti: 4 per 1 Gbit/s, 19 per 100 Mbit/s.

| Switch | Priorità nella VLAN 20 | MAC |
| --- | --- | --- |
| `SW-SERRE` | 32788 | 0c75.bd40.2200 |
| `SW-UFFICI` | 32788 | 0c75.bd3e.9900 |

Sul cavo fra `SW-SERRE` e `SW-UFFICI`, quale porta è designated?

- **A.** Nessuna, perché il cavo è il più lento.
- **B.** Quella di `SW-UFFICI`, perché ha il bridge ID più basso.
- **C.** Quella di `SW-SERRE`, perché ha il MAC più alto.
- **D.** Tutte e due, perché il costo verso la root è uguale.

<a id="v-l68-111"></a>
### V-L68-111 · lettura di un output, scelta singola

*Museo Ardesia.* Su uno switch, su **tutte** le linee, vale questa sola lista:

```
aaa new-model
aaa authentication login default group GR-TACACS
```

Nella configurazione c'è anche l'utente locale `custode`. Il server TACACS+ si spegne per un guasto. Che cosa succede a chi prova a entrare?

- **A.** Non entra nessuno, nemmeno dalla console.
- **B.** Entra solo chi usa SSH con le chiavi del server.
- **C.** Entra chiunque, senza password.
- **D.** Entra chi conosce l'utente `custode`.

<a id="v-l68-112"></a>
### V-L68-112 · scelta multipla, scegli tre

*Stamperia Quarzo.* Su un host di virtualizzazione lavorano tre VM: `ARCHIVIO` e `CODE` nella VLAN 20, `WEB` nella VLAN 60. Tutte e tre usano lo stesso vSwitch, che è solo di livello 2; i gateway delle VLAN sono su uno switch multilayer esterno. Quali tre comunicazioni passano dal cavo fisico dell'host?

- **A.** `WEB` verso il proprio gateway
- **B.** `CODE` verso una stampante della VLAN 20 collegata a uno switch fisico
- **C.** `ARCHIVIO` verso `WEB`
- **D.** `ARCHIVIO` verso `CODE`
- **E.** La risposta ARP, in unicast, di `CODE` ad `ARCHIVIO`

<a id="v-l68-113"></a>
### V-L68-113 · scelta multipla, scegli tre

*Vivai Collinverde.* Vuoi mandare a un servizio di AI **pubblico** un pezzo di configurazione, per capire perché il NAT non traduce. Quali tre elementi togli o sostituisci **prima** dell'invio?

- **A.** L'hash di `enable secret`
- **B.** Gli indirizzi pubblici dell'azienda
- **C.** La versione di IOS XE, quando non identifica l'azienda
- **D.** La riga `snmp-server community …`
- **E.** La parola `overload` nella regola NAT

<a id="v-l68-114"></a>
### V-L68-114 · lettura di un output, scelta singola

*Museo Ardesia.* Sul router, G0/0/1 è già attiva con `10.75.12.1 255.255.255.128`. Configuri la sala nuova su G0/0/2:

```
R-ARDESIA(config-if)# ip address 10.75.12.97 255.255.255.224
% 10.75.12.96 overlaps with GigabitEthernet0/0/1
```

Per la sala nuova vuoi ancora una /27. Quale indirizzo puoi usare?

- **A.** `10.75.12.96 255.255.255.224`
- **B.** `10.75.12.129 255.255.255.224`
- **C.** `10.75.12.65 255.255.255.224`
- **D.** `10.75.12.97 255.255.255.240`

<a id="v-l68-115"></a>
### V-L68-115 · scelta multipla, scegli tre

*Stamperia Quarzo.* Un router nuovo ha **solo** indirizzi IPv6 e deve partecipare a OSPFv3 in area 0. Quali tre configurazioni sono necessarie?

- **A.** `ipv6 unicast-routing` in configurazione globale
- **B.** Un indirizzo globale sull'interfaccia verso il vicino
- **C.** `router-id 7.7.7.7` in `ipv6 router ospf 1`
- **D.** `ipv6 ospf 1 area 0` sulle interfacce da includere
- **E.** `network 2001:db8:b20e:70::/64 area 0` in `ipv6 router ospf 1`

<a id="v-l68-116"></a>
### V-L68-116 · lettura di un output, scelta singola

*Stamperia Quarzo.* La posta in arrivo funziona. Quella in uscita viene rifiutata da molti destinatari, con un messaggio che parla di nome inverso. Il server spedisce da `198.51.100.77` e si presenta come `mail.quarzo.example`.

```
$ dig +noall +answer mail.quarzo.example A
mail.quarzo.example.            3600  IN  A    198.51.100.77
$ dig +noall +answer -x 198.51.100.77
77.100.51.198.in-addr.arpa.     86400 IN  PTR  host77.provider.example.
```

Che cosa va corretto?

- **A.** Il record MX di `quarzo.example`
- **B.** Un CNAME da `host77.provider.example` a `mail.quarzo.example`
- **C.** Il record PTR dell'indirizzo `198.51.100.77`
- **D.** Il record A di `mail.quarzo.example`

<a id="v-l68-117"></a>
### V-L68-117 · lettura di un output, scelta singola

*Vivai Collinverde.* `R-VIVAI` non trova il vicino `R-DEPOSITO` su G0/0/0. Dall'altra parte la configurazione è corretta e il ping fra i due funziona.

```
R-VIVAI# show ip ospf neighbor
R-VIVAI# show ip protocols
Routing Protocol is "ospf 1"
  …
  Router ID 4.4.4.4
  …
  Routing for Networks:
    10.75.20.0 0.0.0.255 area 0
    10.75.255.4 0.0.0.3 area 0
  Passive Interface(s):
    GigabitEthernet0/0/0
    GigabitEthernet0/0/1
  …
```

G0/0/0 ha l'indirizzo `10.75.255.5/30`; G0/0/1 è la LAN `10.75.20.0/24`. Che cosa correggi?

- **A.** Il router ID: dev'essere un indirizzo configurato sul router.
- **B.** La wildcard della seconda rete: dev'essere `0.0.0.255`.
- **C.** Togli G0/0/0 dalle interfacce passive.
- **D.** L'area: dev'essere diversa sui due router.

<a id="v-l68-118"></a>
### V-L68-118 · lettura di un output, scelta singola

*Stamperia Quarzo.* I PC della rete `10.75.50.0/24`, collegata a G0/0/1, non ricevono indirizzi. Il server DHCP `10.75.99.10` sta dietro G0/0/0 e ha il pool giusto.

```
R-QUARZO# show running-config | section interface
interface GigabitEthernet0/0/0
 ip address 10.75.99.1 255.255.255.0
 ip helper-address 10.75.99.10
interface GigabitEthernet0/0/1
 ip address 10.75.50.1 255.255.255.0
```

Che cosa correggi?

- **A.** Il posto del relay: va spostato su G0/0/1.
- **B.** L'indirizzo del relay: dev'essere `10.75.50.1`.
- **C.** Il pool: va aggiunto anche sul router.
- **D.** Il server: va spostato nella rete dei PC.

<a id="v-l68-119"></a>
### V-L68-119 · abbinamento

*Funivie Altacresta.* Nella tabella di `R-VALLE` ci sono queste route:

```
O*E2  0.0.0.0/0 [110/1] via 10.75.255.2
O     10.80.0.0/14 [110/20] via 10.75.255.6
O     10.80.64.0/18 [110/30] via 10.75.255.10
S     10.80.96.0/20 [1/0] via 10.75.255.14
```

Abbina ogni destinazione al next hop. Ogni next hop si usa una volta sola.

| Destinazione | Next hop |
| --- | --- |
| 1. `10.80.100.7` | a. `10.75.255.2` |
| 2. `10.83.4.7` | b. `10.75.255.10` |
| 3. `10.84.4.7` | c. `10.75.255.14` |
| 4. `10.80.120.7` | d. `10.75.255.6` |

<a id="v-l68-120"></a>
### V-L68-120 · lettura di un output, scelta singola

*Museo Ardesia.* Su un PC leggi:

```
C:\>arp -a
Interfaccia: 10.75.20.134 --- 0xc
  Indirizzo Internet    Indirizzo fisico      Tipo
  10.75.20.1            00-00-0c-9f-f0-14     dinamico
```

Che cosa deduci sul gateway `10.75.20.1`?

- **A.** È un router virtuale HSRP versione 2, gruppo 20.
- **B.** È un router HSRP versione 1, gruppo 14.
- **C.** È un router VRRP, gruppo 14.
- **D.** È il MAC reale di un'interfaccia Cisco.

> **Fine della prova B.** Per la correzione vai al [paragrafo 68.9](#l68_9), poi confronta le due prove con la griglia del [68.10](#l68_10).

---

<a id="l68_s"></a>
<a id="l68_8"></a>
## 68.8 Soluzioni ragionate della simulazione A

> **Fermati, se non hai finito la prova A.** Da qui in poi ci sono le risposte.

Leggi anche le soluzioni delle domande giuste, se eri incerto: la spiegazione delle alternative sbagliate vale quanto quella della risposta corretta.

<a id="s-v-l68-01"></a>
### Soluzione V-L68-01

**Risposta corretta: B.**

- **A.** R5 ha la priorità più alta, ma non scavalca il BDR: quando il DR sparisce, il BDR ne prende il posto.
- **B.** Corretta. Il BDR diventa DR senza rifare l'elezione da capo. Poi si sceglie un nuovo BDR fra R1 e R5, e vince la priorità 100.
- **C.** Per il nuovo BDR conta prima la priorità: 100 contro 1.
- **D.** R4 era BDR ed è ancora acceso: non perde il posto.

*Obiettivo 3.3.* Rileggi [40.4 in L40](L40_ospf_reti.md#l40_4).

<a id="s-v-l68-02"></a>
### Soluzione V-L68-02

**Risposta: 3 telecamere; restano 5,8 W.**

- Telefoni: 24 × 7 = 168 W. Access point: 5 × 30 = 150 W. Totale: **318 W**.
- Restano 370 − 318 = **52 W**.
- 52 ÷ 15,4 = 3,37…: ne entrano **3**, che occupano 46,2 W. Restano 52 − 46,2 = **5,8 W**.

**Errore tipico:** 4 telecamere. Lo ottieni se arrotondi per eccesso (servirebbero 61,6 W), o se conti i 12,95 W che arrivano al dispositivo invece dei 15,4 W **riservati** dallo switch (52 ÷ 12,95 ≈ 4,02).

*Obiettivo 2.2.* Rileggi [29.5 in L29](L29_bordo_rete.md#l29_5).

<a id="s-v-l68-03"></a>
### Soluzione V-L68-03

**Risposta corretta: D.**

- **A.** La /16 lo contiene, ma è il prefisso più corto dopo la default.
- **B.** La /21 lo contiene (da 10.60.16.0 a 10.60.23.255) ed è statica, ma la distanza amministrativa si confronta solo fra route verso lo **stesso** prefisso.
- **C.** La /26 va da .0 a .63: il .77 resta fuori.
- **D.** Corretta. La /28 va da .64 a .79, contiene il .77 ed è il prefisso più lungo fra quelli che vanno bene. La metrica più alta non conta.

*Obiettivo 3.1.* Rileggi [34.4 in L34](L34_router_decide.md#l34_4).

<a id="s-v-l68-04"></a>
### Soluzione V-L68-04

**Risposta corretta: D.**

- **A.** Su un router il routing IPv4 è già attivo; è sugli switch multilayer che di solito va acceso.
- **B.** La porta fisica di un router-on-a-stick sta bene senza indirizzo; quelli che contano sono sulle sottointerfacce.
- **C.** Non erano spente a mano: il loro stato dipende dalla porta fisica, che resterebbe giù.
- **D.** Corretta. Le sottointerfacce seguono la porta fisica: finché è spenta, sono spente anche loro. Riaccesa quella, salgono tutte.

*Obiettivo 2.1.* Rileggi [36.3 in L36](L36_inter_vlan.md#l36_3) e [36.7 in L36](L36_inter_vlan.md#l36_7).

<a id="s-v-l68-05"></a>
### Soluzione V-L68-05

**Risposta: [1] `radius server`; [2] `GR-GESTIONE`; [3] `local`.**

- **[1]** `radius server NOME` definisce il server e apre il modo in cui si scrivono indirizzo e chiave. La logica è la stessa di `tacacs server`, vista nella lezione su AAA.
- **[2]** Dopo `group` va il nome del **gruppo** di server, non quello del singolo server.
- **[3]** Il metodo successivo si prova solo se il precedente non risponde: `local` è la riserva richiesta.

**Errori tipici:** mettere `none` al posto di `local`: con il server spento entrerebbe chiunque, senza password. Scrivere `local` **prima** del gruppo: il server verrebbe interpellato solo in casi particolari, e non per gli utenti locali.

*Obiettivo 4.1.* Rileggi [54.6 in L54](L54_aaa.md#l54_6).

<a id="s-v-l68-06"></a>
### Soluzione V-L68-06

**Risposta corretta: B.**

- **A.** `overload` serve al PAT, quando molti indirizzi ne condividono uno. Qui c'è una coppia fissa.
- **B.** Corretta. Senza un lato *outside* il router non riconosce il passaggio fra dentro e fuori, e non traduce.
- **C.** L'ordine è giusto: prima l'indirizzo interno, poi quello pubblico.
- **D.** Il server sta **dentro**: `inside` è giusto.

*Obiettivo 4.3.* Rileggi [45.5 in L45](L45_nat.md#l45_5), [45.7 in L45](L45_nat.md#l45_7) e [45.8 in L45](L45_nat.md#l45_8).

<a id="s-v-l68-07"></a>
### Soluzione V-L68-07

**Risposta corretta: A.**

- **A.** Corretta. Sulle reti broadcast la maschera viaggia nell'Hello e deve coincidere. Il ping funziona lo stesso, perché i due indirizzi si vedono a vicenda come locali.
- **B.** Devono essere **diversi**: è giusto così.
- **C.** Costi diversi ai due capi sono permessi: cambiano la scelta delle strade, non l'adiacenza.
- **D.** Il process ID ha valore solo dentro ciascun router: può essere diverso.

*Obiettivo 3.3.* Rileggi [40.6 in L40](L40_ospf_reti.md#l40_6).

<a id="s-v-l68-08"></a>
### Soluzione V-L68-08

**Risposte corrette: A, B, C.**

- **A.** Corretta. *Altn* è la riserva della root port: in Rapid STP subentra quasi subito.
- **B.** Corretta. Il tipo `Edge` lo dice: è l'effetto di PortFast, adatto a una porta verso un dispositivo finale.
- **C.** Corretta. 24596 − 20 (la VLAN) = 24576, il valore che di solito scrive `root primary`.
- **D.** `BLK` con ruolo *Altn* è il funzionamento normale: STP evita l'anello.
- **E.** La root non ha root port, e qui la Gi1/0/1 lo è; inoltre *Root ID* e *Bridge ID* sono diversi.

*Obiettivo 2.5.* Rileggi [31.2](L31_rapid_pvst.md#l31_2), [31.4](L31_rapid_pvst.md#l31_4) e [31.5 in L31](L31_rapid_pvst.md#l31_5), [30.4](L30_stp.md#l30_4) e [30.5 in L30](L30_stp.md#l30_5).

<a id="s-v-l68-09"></a>
### Soluzione V-L68-09

**Risposta: [1] `standard`; [2] `0.0.0.31`; [3] `access-class`.**

- **[1]** Il prompt successivo, `config-std-nacl`, è quello di una ACL standard: basta guardare l'origine.
- **[2]** Maschera /27 = `255.255.255.224`; 255 − 224 = **31**.
- **[3]** Sulle linee VTY si usa `access-class`; `ip access-group` è per le interfacce.

Non serve una riga di divieto: il `deny` implicito chiude a tutti gli altri. **Errori tipici:** scrivere la maschera al posto della wildcard, o `0.0.0.32`, confondendo la grandezza del blocco con la wildcard.

*Obiettivo 4.6.* Rileggi [55.8 in L55](L55_acl_standard.md#l55_8) e [55.3 in L55](L55_acl_standard.md#l55_3).

<a id="s-v-l68-10"></a>
### Soluzione V-L68-10

**Risposta corretta: B.**

- **A.** Su `SW-GRU` la riga c'è già. `SW-HANGAR` va prima reso raggiungibile; poi si rilancia il playbook.
- **B.** Corretta. `ok=1 changed=0` significa stato già corretto (idempotenza); `unreachable=1` indica un problema di collegamento o di accesso SSH.
- **C.** Con `unreachable=1` Ansible non si è nemmeno collegato.
- **D.** Un comando rifiutato darebbe `failed=1`.

*Obiettivo 5.5.* Rileggi [62.8](L62_ansible.md#l62_8) e [62.9 in L62](L62_ansible.md#l62_9).

<a id="s-v-l68-11"></a>
### Soluzione V-L68-11

**Risposta corretta: A.**

- **A.** Corretta. Il profilo salvato è ancora per WPA2-Personal, mentre la rete accetta solo WPA3. Dimentichi la rete e ti ricolleghi con la password: Windows crea un profilo nuovo, con la sicurezza che la rete offre oggi.
- **B.** Il segnale è già ottimo: la distanza non c'entra.
- **C.** Abbasseresti la sicurezza di tutti per il profilo vecchio di un solo portatile.
- **D.** Il DHCP viene **dopo** l'autenticazione: finché il client non si collega, non c'è nessuno a cui chiedere un indirizzo.

*Obiettivo 1.6.* Rileggi [52.3 in L52](L52_client_non_connessi.md#l52_3) e [52.5 in L52](L52_client_non_connessi.md#l52_5).

<a id="s-v-l68-12"></a>
### Soluzione V-L68-12

**Risposta corretta: B.**

- **A.** Il primo ping arriva e torna: `R-BREZZA` la strada la conosce.
- **B.** Corretta. Il router della montagna non sa tornare verso `10.44.20.0/24`. Cambia solo l'origine: alla rete del collegamento la montagna sa rispondere, alla LAN della banchina no.
- **C.** Un'interfaccia spenta non potrebbe fare da origine del ping, e i PC non raggiungerebbero il gateway.
- **D.** Il server ha risposto al primo ping, che arriva da un'altra rete: il suo gateway funziona.

*Obiettivo 2.4.* Rileggi [37.4 in L37](L37_statiche_ipv4.md#l37_4) e [65.5 in L65](L65_troubleshooting.md#l65_5).

<a id="s-v-l68-13"></a>
### Soluzione V-L68-13

**Risposta corretta: A.**

- **A.** Corretta. CDP mostra `SW-PALCO` sulla Gi1/0/1 e `SW-FOYER` sulla Gi1/0/2: il contrario dello schema.
- **B.** `Gig 1/0/3` è nella colonna *Local Intrfce*: è la porta di `SW-TORRE`. Quella del router è nella colonna *Port ID* e coincide con lo schema.
- **C.** L'ordine non conta, ma le porte locali dei due switch sì, e sono diverse.
- **D.** Sono su due switch diversi: possono avere lo stesso nome.

*Obiettivo 2.3.* Rileggi [33.3 in L33](L33_cdp_lldp.md#l33_3) e [33.4 in L33](L33_cdp_lldp.md#l33_4).

<a id="s-v-l68-14"></a>
### Soluzione V-L68-14

**1–d, 2–e, 3–b, 4–c, 5–a.**

| | Corrispondenza |
| --- | --- |
| 1–d | Il tecnico entra in SSH in uno switch alla volta → per dispositivo |
| 2–e | Ogni notte uno script raccoglie le versioni da 200 switch → con automazione |
| 3–b | Gli apparati dei negozi si collegano da sé al pannello web del fornitore → dal cloud |
| 4–c | Lo stato voluto della rete sta in file versionati, e ogni modifica passa da una revisione → infrastruttura come codice |
| 5–a | Un sistema nella sede applica le stesse regole a tutti gli switch attraverso le API → con controller |

**Come non confonderli:** controller e cloud hanno entrambi un punto centrale; cambia **dove** sta e chi lo mantiene. Automazione e infrastruttura come codice usano spesso gli stessi strumenti; nella seconda i file versionati sono la **fonte di verità** della rete, non solo un programma che fa un compito.

*Obiettivo 5.3.* Rileggi [61.2 in L61](L61_gestione_rete.md#l61_2), [61.4 in L61](L61_gestione_rete.md#l61_4), [61.5 in L61](L61_gestione_rete.md#l61_5), [61.6 in L61](L61_gestione_rete.md#l61_6) e [61.7 in L61](L61_gestione_rete.md#l61_7).

<a id="s-v-l68-15"></a>
### Soluzione V-L68-15

**Risposte corrette: C, D, E.**

- **A.** Serve ai telefoni, su una porta di accesso.
- **B.** Vale per una porta di accesso, con una sola VLAN senza etichetta.
- **C.** Corretta. Più VLAN con etichetta su un cavo: la porta è un trunk.
- **D.** Corretta. Limita il trunk alle VLAN che l'host usa davvero.
- **E.** Corretta. Dall'altra parte c'è un host, non uno switch: la porta può passare subito in inoltro. Sulle versioni recenti si trova anche come `spanning-tree portfast edge trunk`.

*Obiettivo 2.2.* Rileggi [29.7 in L29](L29_bordo_rete.md#l29_7) e [60.5 in L60](L60_virtualizzazione.md#l60_5).

<a id="s-v-l68-16"></a>
### Soluzione V-L68-16

**Risposta: [1] `router-id 3.3.3.3`; [2] `0.0.3.255`; [3] `passive-interface GigabitEthernet0/0/1`.**

- **[1]** Scritto a mano, il router ID non dipende da quali interfacce sono accese.
- **[2]** La maschera /22 è `255.255.252.0`; la wildcard è il complemento: 255 − 252 = 3, quindi `0.0.3.255`.
- **[3]** L'interfaccia passiva non manda Hello e non forma vicini, ma la sua rete viene ancora annunciata.

**Errori tipici:** scrivere la maschera al posto della wildcard; usare `0.0.0.255`, che corrisponde solo a una /24; togliere la riga `network` per zittire gli Hello, perdendo così anche l'annuncio della LAN.

*Obiettivo 3.3.* Rileggi [39.6 in L39](L39_ospf.md#l39_6) e [39.7 in L39](L39_ospf.md#l39_7).

<a id="s-v-l68-17"></a>
### Soluzione V-L68-17

**Ordine corretto: E, B, F, C, D, A.**

1. Il PC manda un Discover in broadcast. (**E**)
2. Il router scrive il proprio indirizzo della rete della cassa nel campo *giaddr*. (**B**)
3. Il router spedisce il messaggio in unicast al server. (**F**)
4. Il server sceglie il pool in base al *giaddr*. (**C**)
5. Il server manda l'Offer al router. (**D**)
6. Il router consegna l'Offer nella rete della cassa. (**A**)

Il punto che inganna è il **giaddr**: lo scrive il relay **prima** di spedire, e serve al server per capire da quale rete arriva la domanda. Senza, il server non saprebbe quale pool usare. L'Offer non torna direttamente al PC, che non ha ancora un indirizzo: passa dal router.

*Obiettivo 1.7.* Rileggi [43.7 in L43](L43_dhcpv4.md#l43_7).

<a id="s-v-l68-18"></a>
### Soluzione V-L68-18

**Risposta corretta: D.**

- **A.** `0.0.3.255` è una wildcard, che si usa in OSPF e nelle ACL. `ip route` vuole la maschera.
- **B.** IOS lo accetta, ma copre solo un quarto della LAN: da 10.61.2.0 a 10.61.2.255.
- **C.** Copre soltanto da 10.61.0.0 a 10.61.0.255.
- **D.** Corretta. Con la maschera /22 i blocchi vanno di 4 in 4: la rete comincia a `10.61.0.0`. Il 10.61.2.0 è un indirizzo interno al blocco, e per questo IOS protesta.

*Obiettivo 3.2.* Rileggi [37.2 in L37](L37_statiche_ipv4.md#l37_2) e [15.7 in L15](L15_subnetting_1.md#l15_7).

<a id="s-v-l68-19"></a>
### Soluzione V-L68-19

**Risposta corretta: A.**

- **A.** Corretta. 30 host meno 6 esclusi = 24 indirizzi da distribuire, e 24 sono in prestito. Rimedi: un lease più corto di 8 giorni, o una rete più grande.
- **B.** I 6 che mancano a 30 sono quelli **esclusi**: non sono liberi. Un lease lungo aggrava il problema, ma non trattiene indirizzi mai prestati.
- **C.** È giusto così: il gateway si esclude proprio perché nessun client lo riceva.
- **D.** Il server è il router stesso, collegato alla stessa rete: non serve nessun relay, e fino a ieri funzionava.

*Obiettivo 1.7.* Rileggi [43.5 in L43](L43_dhcpv4.md#l43_5) e [43.6 in L43](L43_dhcpv4.md#l43_6).

<a id="s-v-l68-20"></a>
### Soluzione V-L68-20

**Risposta corretta: A.**

- **A.** Corretta. Il disturbo forte è sul canale 8, che si sovrappone al 6 e anche all'11. Il canale 1 è libero dal caffè e incontra solo una rete propria, debolissima.
- **B.** Un canale più largo occupa ancora più banda e incontra ancora più vicini.
- **C.** L'11 dista solo 3 canali dall'8: i due si sovrappongono e il disturbo resta.
- **D.** Useresti lo stesso canale di una rete fortissima: vi dividereste il tempo di trasmissione.

*Obiettivo 1.5.* Rileggi [49.9 in L49](L49_wifi_radio.md#l49_9) e [49.5 in L49](L49_wifi_radio.md#l49_5).

<a id="s-v-l68-21"></a>
### Soluzione V-L68-21

**Risposta corretta: D.**

- **A.** Ha la metrica più bassa, ma le metriche di protocolli diversi non si confrontano. Prima decide la distanza, e 120 è la più alta.
- **B.** Una statica vince quando ha la distanza predefinita, 1. Qui è stata alzata a 115, sopra OSPF.
- **C.** Il traffico si divide fra strade della **stessa** fonte, con la stessa distanza e la stessa metrica.
- **D.** Corretta. A parità di prefisso vince la distanza amministrativa più bassa: 110, contro 115 e 120.

*Obiettivo 3.1.* Rileggi [34.5 in L34](L34_router_decide.md#l34_5).

<a id="s-v-l68-22"></a>
### Soluzione V-L68-22

**Risposte corrette: A, B, D.**

- **A.** Corretta. Sta in `172.16.0.0/12`, che va da `172.16.0.0` a `172.31.255.255`.
- **B.** Corretta. Sta in `192.168.0.0/16`.
- **C.** Il blocco privato `172.16.0.0/12` finisce a `172.31.255.255`: il secondo ottetto 32 è fuori di uno.
- **D.** Corretta. Tutto `10.0.0.0/8` è privato.
- **E.** È lo spazio condiviso dei provider per il CGNAT (`100.64.0.0/10`): non è instradato su Internet, ma non è uno dei tre blocchi della RFC 1918.

*Obiettivo 1.3.* Rileggi [14.3 in L14](L14_indirizzi_speciali.md#l14_3) e [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

<a id="s-v-l68-23"></a>
### Soluzione V-L68-23

**Risposta corretta: B.**

- **A.** `LOGIN_FAILED` è lo **mnemonico**; il messaggio parla di un accesso fallito, non di un utente tolto.
- **B.** Corretta. La forma è `%FACILITY-GRAVITÀ-MNEMONICO`; la porta locale 22 è quella di SSH.
- **C.** Il livello 4 è *warnings*; *errors* è il 3. SSH funziona: ha ricevuto il tentativo e lo ha rifiutato.
- **D.** 22 è la porta TCP del servizio, non la gravità, che va solo da 0 a 7.

*Obiettivo 5.6.* Rileggi [46.2 in L46](L46_syslog_ntp.md#l46_2) e [46.3 in L46](L46_syslog_ntp.md#l46_3).

<a id="s-v-l68-24"></a>
### Soluzione V-L68-24

**Risposta corretta: A.**

- **A.** Corretta. Il server del sito si raggiunge per indirizzo, ma la domanda sul nome scade. Controlli il servizio DNS e il percorso verso `10.44.9.53`.
- **B.** Il portatile non ci è ancora arrivato: non conosce l'indirizzo del nome. L'output non dice nulla sul servizio web.
- **C.** `10.44.60.15` è in un'altra rete e risponde: il gateway lavora.
- **D.** La route `proto dhcp` e l'indirizzo `10.44.8.37` dicono che il DHCP ha funzionato.

*Obiettivo 1.6.* Rileggi [52.2 in L52](L52_client_non_connessi.md#l52_2) e [23.6 in L23](L23_client.md#l23_6).

<a id="s-v-l68-25"></a>
### Soluzione V-L68-25

**Risposta corretta: A.**

- **A.** Corretta. Dal capo lontano partono −2,3 dBm e ne arrivano −19,8: si scende sotto il minimo di −14,4 dBm. Si comincia pulendo e ispezionando i connettori.
- **B.** La colonna *Tx Power* segna −2,1 dBm, quasi come il modulo gemello: il laser locale trasmette.
- **C.** I moduli sono uguali e 10GBASE-LR è fatto per la monomodale, fino a circa 10 km. Il problema è **quanta** luce arriva.
- **D.** −19,8 dBm è molto **più debole** di −14,4. Il limite alto, +0,5 dBm, è lontanissimo.

Perdita: −2,3 − (−19,8) = **17,5 dB**. Mancano 5,4 dB per arrivare al minimo del ricevitore.

*Obiettivo 1.1.* Rileggi [10.6 in L10](L10_fibra_e_moduli.md#l10_6) e [26.7 in L26](L26_interfacce.md#l26_7).

<a id="s-v-l68-26"></a>
### Soluzione V-L68-26

**Risposta corretta: C.**

- **A.** Serve al manager per **cambiare** un valore sull'apparato.
- **B.** È il manager che chiede molti valori insieme: non è un avviso spontaneo.
- **C.** Corretta. Parte dall'agent quando accade l'evento, verso la porta UDP 162 del manager, e vuole una conferma.
- **D.** Parte anch'essa dall'agent, ma senza conferma: se si perde, nessuno lo sa.

*Obiettivo 5.4.* Rileggi [47.3 in L47](L47_snmp.md#l47_3).

<a id="s-v-l68-27"></a>
### Soluzione V-L68-27

**Risposta corretta: C.**

- **A.** Il limite conta i messaggi al secondo; qui le risposte sono scartate perché la porta non è fidata.
- **B.** Da sola l'opzione 82 può creare problemi, non risolverli; e le risposte continuerebbero a essere scartate.
- **C.** Corretta. Offer e Ack arrivano dall'uplink, che non è fidato: lo switch li scarta. In più, la porta di un PC non dev'essere mai fidata.
- **D.** I client sono nella VLAN 20, dove lo snooping è già operativo.

*Obiettivo 4.7.* Rileggi [58.3 in L58](L58_snooping_dai.md#l58_3).

<a id="s-v-l68-28"></a>
### Soluzione V-L68-28

**Risposta: (a) `172.20.88.0`; (b) `172.20.95.255`; (c) 2.046 host.**

- La maschera `/21` è `255.255.248.0`: il confine cade nel terzo ottetto, con blocchi da 256 − 248 = **8**.
- Multipli di 8 vicini a 93: 88 e 96. La rete parte da `172.20.88.0` e la successiva da `172.20.96.0`, quindi il broadcast è `172.20.95.255`.
- Bit di host: 32 − 21 = 11; 2¹¹ − 2 = **2.046**.

**Errori tipici:** `172.20.93.0`, se tratti la rete come una `/24`; `172.20.93.255` come broadcast, se dimentichi che il blocco occupa otto valori del terzo ottetto; 2.048, se non togli rete e broadcast.

*Obiettivo 1.3.* Rileggi [15.6 in L15](L15_subnetting_1.md#l15_6) e [15.7 in L15](L15_subnetting_1.md#l15_7).

<a id="s-v-l68-29"></a>
### Soluzione V-L68-29

**Risposte corrette: B, D, E.**

- **A.** `R-TRA2` è *Backup*: inoltra il master.
- **B.** Corretta. È il *Master addr*, l'indirizzo reale del master.
- **C.** In VRRP il preempt è attivo di default: se ha la priorità più alta, si riprende il ruolo.
- **D.** Corretta. Il prefisso di VRRP è `0000.5e00.01`, seguito dal gruppo in esadecimale: 12 = `0c`.
- **E.** Corretta. È il *Group addr*, l'indirizzo virtuale.

*Obiettivo 3.4.* Rileggi [42.7 in L42](L42_hsrp_vrrp.md#l42_7).

<a id="s-v-l68-30"></a>
### Soluzione V-L68-30

**Risposta corretta: B.**

- **A.** La porta resterebbe di livello 2, e una porta di livello 2 non accetta indirizzi IP.
- **B.** Corretta. Trasforma la porta da livello 2 a livello 3: da quel momento si comporta come l'interfaccia di un router e accetta l'indirizzo.
- **C.** Serve perché lo switch instradi fra le reti, ma non cambia la natura della porta: il comando verrebbe ancora rifiutato.
- **D.** Crea una SVI, cioè un'interfaccia logica della VLAN 24. La porta fisica resterebbe di livello 2.

*Obiettivo 2.1.* Rileggi [36.5 in L36](L36_inter_vlan.md#l36_5).

<a id="s-v-l68-31"></a>
### Soluzione V-L68-31

**Risposta corretta: B.**

- **A.** Il bilanciamento mostrerebbe più router allo **stesso** salto, non il ritorno a un router già attraversato.
- **B.** Corretta. Gli stessi due indirizzi si alternano: per quella destinazione ciascun router indica l'altro come next hop. Di solito è una default sbagliata su uno dei due.
- **C.** Vedresti asterischi **dopo** gli ultimi router del percorso, non due indirizzi che si ripetono.
- **D.** Il primo salto, `10.44.20.1`, risponde e inoltra: il gateway è giusto.

*Obiettivo 2.4.* Rileggi [21.4 in L21](L21_icmp_ping_traceroute.md#l21_4) e [37.4 in L37](L37_statiche_ipv4.md#l37_4).

<a id="s-v-l68-32"></a>
### Soluzione V-L68-32

**Risposte corrette: B, D.**

- **A.** È il **router ID**: ha la forma di un IPv4, ma non deve essere un indirizzo configurato.
- **B.** Corretta. Al posto di DR, BDR o DROTHER c'è un trattino: su una rete punto-punto questi ruoli non esistono.
- **C.** Durante l'attesa vedresti stati come 2WAY. Con `FULL` e il trattino non c'è nessuna elezione da aspettare.
- **D.** Corretta. Lo stato `FULL` indica l'adiacenza completa.
- **E.** I ruoli DR, BDR e DROTHER esistono sulle reti broadcast; e comunque la colonna parla del **vicino**, non di chi lancia il comando.

*Obiettivo 3.3.* Rileggi [41.4 in L41](L41_ospfv3.md#l41_4) e [40.2 in L40](L40_ospf_reti.md#l40_2).

<a id="s-v-l68-33"></a>
### Soluzione V-L68-33

**Risposta corretta: C.**

- **A.** L'elenco delle VLAN del trunk non ha effetto su una porta di accesso: il telefono resterebbe senza VLAN voce.
- **B.** Il secondo comando **sostituisce** il primo: rimane solo la VLAN 70.
- **C.** Corretta. I frame del PC, senza etichetta, vanno nella VLAN 20; il telefono impara dallo switch la VLAN 70 e la usa con l'etichetta.
- **D.** I numeri sono scambiati: il PC finirebbe nella VLAN della voce e il telefono in quella dei dati.

*Obiettivo 2.2.* Rileggi [29.4 in L29](L29_bordo_rete.md#l29_4) e [27.4 in L27](L27_vlan.md#l27_4).

<a id="s-v-l68-34"></a>
### Soluzione V-L68-34

**Risposta corretta: D.**

- **A.** È il caso peggiore: consegna accessi e dati sensibili a un servizio esterno.
- **B.** Non espone niente, ma mancano contesto, obiettivo e formato: otterrai solo ipotesi generiche.
- **C.** Ha persona, compito e formato, ma porta fuori i **segreti** dell'apparato.
- **D.** Corretta. Persona, contesto minimo e anonimizzato, obiettivo, istruzioni e formato: c'è tutto, e nessun segreto.

*Obiettivo 5.2.* Rileggi [63.3 in L63](L63_prompt_ai.md#l63_3) e [63.4 in L63](L63_prompt_ai.md#l63_4).

<a id="s-v-l68-35"></a>
### Soluzione V-L68-35

**Risposta: [1] `no switchport`; [2] `active`; [3] `port-channel 5`.**

- **[1]** Le porte membro devono essere di livello 3 **prima** di entrare nel gruppo, altrimenti il canale nasce di livello 2.
- **[2]** Dall'altra parte c'è `passive`, che risponde e non propone: da questa parte serve `active`. Con `passive` nessuno comincerebbe; `on` non parla LACP; `desirable` e `auto` sono di PAgP.
- **[3]** L'indirizzo va sull'interfaccia logica, non sulle porte fisiche, e il numero è quello del `channel-group`.

*Obiettivo 2.1.* Rileggi [32.7 in L32](L32_etherchannel.md#l32_7).

<a id="s-v-l68-36"></a>
### Soluzione V-L68-36

**Risposta corretta: C.**

- **A.** In uscita vedrebbe il traffico **verso** gli ospiti, e l'ordine delle righe resterebbe sbagliato.
- **B.** Le righe dopo la 10 non vengono mai raggiunte dal traffico degli ospiti.
- **C.** Corretta. Per esempio con il numero di sequenza 5. Decide la **prima corrispondenza**: oggi la riga 10 fa passare tutto, e la 20 ha zero corrispondenze.
- **D.** Controllerebbe la porta di **origine**, che nel client è temporanea. Quella di destinazione è già al posto giusto.

*Obiettivo 4.6.* Rileggi [55.2](L55_acl_standard.md#l55_2) e [55.7 in L55](L55_acl_standard.md#l55_7), [56.2 in L56](L56_acl_estese.md#l56_2).

<a id="s-v-l68-37"></a>
### Soluzione V-L68-37

**1–d, 2–a, 3–e, 4–c.**

| | Corrispondenza |
| --- | --- |
| 1–d | PC a 1 Gbit/s, 70 m, dentro gli uffici → UTP Cat5e |
| 2–a | Server a 10 Gbit/s, 90 m, in rame → Cat6a |
| 3–e | Due edifici a 1 Gbit/s, 300 m, fibra multimodale → modulo 1000BASE-SX |
| 4–c | Due sedi a 10 Gbit/s, 8 km, fibra monomodale → modulo 10GBASE-LR |

Cat5e regge 1 Gbit/s fino a 100 m. Per 10 Gbit/s su 90 m di rame la Cat6 non basta (arriva a circa 55 m): serve la **Cat6a**. La lettera **S** indica la multimodale a corto raggio, la **L** la monomodale. Avanza 10GBASE-SR: è a 10 Gbit/s, ma solo per poche centinaia di metri di multimodale, quindi non va né per il collegamento a 1 Gbit/s né per gli 8 km.

*Obiettivo 1.1.* Rileggi [9.3 in L09](L09_rame.md#l09_3), [10.4 in L10](L10_fibra_e_moduli.md#l10_4) e [10.6 in L10](L10_fibra_e_moduli.md#l10_6).

<a id="s-v-l68-38"></a>
### Soluzione V-L68-38

**Risposta corretta: C.**

- **A.** I SYN arrivano al server e le risposte tornano: il percorso funziona nei due sensi.
- **B.** Se mancasse il MAC del gateway, non vedresti nemmeno partire il SYN, ma solo richieste ARP.
- **C.** Corretta. Sulla porta 8443 nessuno ascolta: il server risponde subito con **RST**: è vivo, ma rifiuta la connessione a quella porta. Controlli se il servizio è avviato e su quale porta.
- **D.** Nessun segmento è perso: ogni SYN riceve la sua risposta in un millesimo di secondo.

Un servizio **filtrato** di solito lascia i SYN senza risposta. Qui la risposta c'è, ed è un rifiuto.

*Obiettivo 2.4.* Rileggi [22.4 in L22](L22_tcp_udp.md#l22_4) e [65.6 in L65](L65_troubleshooting.md#l65_6).

<a id="s-v-l68-39"></a>
### Soluzione V-L68-39

**Risposta corretta: D.**

- **A.** Il primo host è `.65`, proprio quello che il router ha già. .62 è l'ultimo host del blocco `10.44.6.0/26`.
- **B.** Il broadcast della rete `10.44.6.64/26` è `.127`; .70 è un host valido.
- **C.** La /26 coincide con quella del router. Allargandola, il PC crederebbe locali anche indirizzi che stanno dietro il router.
- **D.** Corretta. Con la /26 il PC sta nella rete `10.44.6.64`, che va da .64 a .127. L'indirizzo .62 è nel blocco precedente: il PC non può usarlo come vicino.

*Obiettivo 1.3.* Rileggi [13.5 in L13](L13_ipv4.md#l13_5), [15.6 in L15](L15_subnetting_1.md#l15_6) e [23.6 in L23](L23_client.md#l23_6).

<a id="s-v-l68-40"></a>
### Soluzione V-L68-40

**Risposta corretta: A.**

- **A.** Corretta. La /21 finisce a `10.60.39.255` e non c'è una default: il pacchetto viene scartato e di norma parte un ICMP *Destination Unreachable*.
- **B.** Un router non inonda mai: senza una route scarta.
- **C.** La /19 finisce a `10.60.31.255`.
- **D.** La /21 copre otto valori del terzo ottetto, da 32 a 39: il 40 è il primo fuori.

*Obiettivo 3.1.* Rileggi [34.4 in L34](L34_router_decide.md#l34_4) e [34.6 in L34](L34_router_decide.md#l34_6).

<a id="s-v-l68-41"></a>
### Soluzione V-L68-41

**Risposta corretta: D.**

- **A.** Se mancasse la delega non avresti risposte autorevoli nemmeno per l'MX.
- **B.** Conta per chi **spedisce** posta; qui il problema è riceverla.
- **C.** C'è, e indica `posta.meridiana.example`.
- **D.** Corretta. L'MX dà un **nome**, non un indirizzo. Se quel nome non esiste (`NXDOMAIN`), chi spedisce non sa a quale server collegarsi.

*Obiettivo 4.4.* Rileggi [44.5 in L44](L44_dns.md#l44_5).

<a id="s-v-l68-42"></a>
### Soluzione V-L68-42

**Risposta corretta: C.**

- **A.** Aggiunge uno strato in più e restano dodici sistemi completi: l'opposto del minimo.
- **B.** Funzionerebbero, ma con dodici sistemi operativi da avviare e da tenere in memoria: non è il minimo.
- **C.** Corretta. Un solo kernel Linux, condiviso da dodici processi isolati, ciascuno con la propria immagine e le proprie librerie.
- **D.** Un container **condivide il kernel** del sistema che lo ospita: un'applicazione Linux ha bisogno di un kernel Linux.

*Obiettivo 1.2.* Rileggi [60.6 in L60](L60_virtualizzazione.md#l60_6) e [60.7 in L60](L60_virtualizzazione.md#l60_7).

<a id="s-v-l68-43"></a>
### Soluzione V-L68-43

**Risposta corretta: C.**

- **A.** È nel secondo elenco, *allowed on trunk*.
- **B.** Con una nativa diversa ai due capi, Rapid PVST+ bloccherebbe su questa porta anche la nativa locale, la 999. Qui invece la 999 è nell'ultimo elenco: sta inoltrando.
- **C.** Corretta. La VLAN esiste ed è ammessa, ma la porta non inoltra: con Rapid PVST+ ogni VLAN ha il suo albero, e per la 70 questa è la strada di riserva. Di per sé non è un guasto.
- **D.** Se non esistesse mancherebbe già dal terzo elenco, quello delle VLAN *active*.

*Obiettivo 2.1.* Rileggi [28.7 in L28](L28_trunk.md#l28_7) e [31.2 in L31](L31_rapid_pvst.md#l31_2).

<a id="s-v-l68-44"></a>
### Soluzione V-L68-44

**1–e, 2–c, 3–d, 4–b, 5–a.**

| | Corrispondenza |
| --- | --- |
| 1–e | Una scheda guasta riempie la VLAN di broadcast → storm control |
| 2–c | Un portatile si annuncia come router IPv6 → RA guard |
| 3–d | Un router domestico, collegato da un ospite, distribuisce indirizzi IPv4 → DHCP snooping |
| 4–b | Un PC risponde agli ARP dicendo di essere il gateway → Dynamic ARP Inspection |
| 5–a | A una presa vengono collegati otto dispositivi invece di uno → port security |

**Come non confonderle:** lo **snooping** guarda i messaggi DHCP; la **DAI** guarda gli ARP, confrontandoli con il registro creato dallo snooping; **RA guard** guarda gli annunci dei router IPv6; **storm control** misura *quanto* traffico arriva, non chi lo manda; la **port security** conta i MAC di una porta.

*Obiettivo 4.7.* Rileggi [57.2 in L57](L57_port_security.md#l57_2), [57.7 in L57](L57_port_security.md#l57_7), [58.3 in L58](L58_snooping_dai.md#l58_3), [58.6 in L58](L58_snooping_dai.md#l58_6) e [58.7 in L58](L58_snooping_dai.md#l58_7).

<a id="s-v-l68-45"></a>
### Soluzione V-L68-45

**Risposta corretta: D.**

- **A.** Se non li ricevesse, si crederebbe solo e diventerebbe *Active*. Invece sa che l'attivo è `10.44.20.3`.
- **B.** In HSRP vince la priorità **più alta**: 150 batte 100.
- **C.** La colonna *Virtual IP* lo mostra: `10.44.20.1`.
- **D.** Corretta. La colonna **P** è vuota. Al rientro ha trovato un router già attivo e, senza preempt, non si riprende il ruolo, anche se ha la priorità più alta.

*Obiettivo 3.4.* Rileggi [42.5 in L42](L42_hsrp_vrrp.md#l42_5) e [42.3 in L42](L42_hsrp_vrrp.md#l42_3).

<a id="s-v-l68-46"></a>
### Soluzione V-L68-46

**Risposta corretta: B.**

- **A.** `fffe` va a **metà** del MAC, dopo i primi tre byte, non prima dell'ultimo.
- **B.** Corretta. `fffe` al centro del MAC e bit U/L invertito: `3c` = `00111100` diventa `00111110` = `3e`.
- **C.** Manca l'ultimo passo: il bit U/L del primo byte va **invertito**.
- **D.** Hai invertito il bit che vale 1 (unicast/multicast); quello giusto vale **2**.

*Obiettivo 1.4.* Rileggi [19.3 in L19](L19_ipv6_prefissi.md#l19_3).

<a id="s-v-l68-47"></a>
### Soluzione V-L68-47

**Risposta corretta: D.**

- **A.** La distanza conta fra route dello **stesso** prefisso. Contro una `/32` la `/24` perde comunque.
- **B.** Non c'entra: per il server vince una riga più precisa. Toglieresti Internet a tutti.
- **C.** Non servirebbe: il router manda i pacchetti per il server sulla linea vecchia, quindi non arrivano mai, qualunque gateway usi il server.
- **D.** Corretta. La `/32` vince sulla `/24` perché è più precisa, e manda quel solo indirizzo sulla linea vecchia. Tolta quella, il server segue la stessa strada degli altri.

*Obiettivo 3.2.* Rileggi [37.7 in L37](L37_statiche_ipv4.md#l37_7) e [34.4 in L34](L34_router_decide.md#l34_4).

<a id="s-v-l68-48"></a>
### Soluzione V-L68-48

**Risposta corretta: D.**

- **A.** È il verso opposto: prende il file dal server e lo **unisce** alla configurazione attiva.
- **B.** Il trasferimento è sicuro, ma copia la configurazione **salvata**: le ultime modifiche potrebbero mancare.
- **C.** TFTP non ha utenti e non cifra niente.
- **D.** Corretta. Origine: la configurazione attiva. Destinazione: il server, dentro SSH, con un utente e tutto cifrato.

*Obiettivo 4.2.* Rileggi [48.4 in L48](L48_configurazioni_software.md#l48_4) e [48.3 in L48](L48_configurazioni_software.md#l48_3).

<a id="s-v-l68-49"></a>
### Soluzione V-L68-49

**Risposte corrette: A, C.**

- **A.** Corretta. È il ciclo dell'agente: osserva, ragiona, agisce, osserva di nuovo.
- **B.** Serve un modo per leggere dati e agire (SSH, API), non un tipo particolare di gestione.
- **C.** Corretta. Non si limita a una risposta: pianifica e agisce. Per questo i permessi e i limiti contano tanto.
- **D.** Anche con dati veri può interpretarli male. La verifica e l'approvazione umana restano.
- **E.** Lavora sopra la rete, come strumento di gestione: le tabelle continuano a riempirle i protocolli.

*Obiettivo 5.1.* Rileggi [64.3 in L64](L64_ai_agentica.md#l64_3) e [64.5 in L64](L64_ai_agentica.md#l64_5).

<a id="s-v-l68-50"></a>
### Soluzione V-L68-50

**Risposta corretta: C.**

- **A.** I ruoli sono scambiati: nella VLAN 30 toglieresti la root a `SW-PALCO`.
- **B.** Il secondo va bene, ma 61440 è il valore **peggiore**: vince la priorità più bassa.
- **C.** Corretta. Il primo porta la priorità a 24576 nella VLAN 20; il secondo a 28672 nella VLAN 30, fra la root (24576) e gli altri (32768).
- **D.** La priorità accetta solo multipli di 4096: i due comandi vengono rifiutati.

*Obiettivo 2.5.* Rileggi [31.4 in L31](L31_rapid_pvst.md#l31_4).

<a id="s-v-l68-51"></a>
### Soluzione V-L68-51

**Risposta corretta: A.**

- **A.** Corretta. OSPFv3 ha distanza 110: con 200 la statica resta fuori dalla tabella finché l'altra c'è.
- **B.** 90 è più basso di 110: la riserva diventerebbe la principale.
- **C.** Una /128 è una route **host** verso il solo indirizzo `::`. La default è `::/0`.
- **D.** Ha distanza 1: prenderebbe subito il posto di quella di OSPFv3.

*Obiettivo 3.2.* Rileggi [38.5 in L38](L38_statiche_ipv6.md#l38_5) e [37.7 in L37](L37_statiche_ipv4.md#l37_7).

<a id="s-v-l68-52"></a>
### Soluzione V-L68-52

**Risposta corretta: A.**

- **A.** Corretta. Password condivisa, niente server, e SAE impedisce le prove offline. È ammesso a 6 GHz.
- **B.** È robusto, ma vuole un server RADIUS e un'identità per ciascuno.
- **C.** L'handshake registrato si può attaccare offline con un dizionario, e a 6 GHz WPA2 non è ammesso.
- **D.** Cifra, ma non chiede nessuna password.

*Obiettivo 1.5.* Rileggi [51.6 in L51](L51_sicurezza_wifi.md#l51_6).

<a id="s-v-l68-53"></a>
### Soluzione V-L68-53

**Risposta corretta: C.**

- **A.** Se fossero scambiati non navigherebbe nessuno.
- **B.** Senza *overload* si perderebbe la condivisione dell'indirizzo: un solo PC alla volta.
- **C.** Corretta. L'ACL sceglie chi tradurre, e oggi sceglie solo `10.44.26.x`. I pacchetti di `10.44.27.x` escono con l'indirizzo privato e nessuno può rispondere.
- **D.** Gli indirizzi da tradurre sono **interni**: `ip nat inside source` è la forma giusta.

*Obiettivo 4.3.* Rileggi [45.5 in L45](L45_nat.md#l45_5) e [45.8 in L45](L45_nat.md#l45_8).

<a id="s-v-l68-54"></a>
### Soluzione V-L68-54

**Risposte corrette: A, C, E.**

- **A.** Corretta. Il protocollo IP 50 è ESP.
- **B.** AH è il protocollo 51, e non cifra.
- **C.** Corretta. Sono gli indirizzi dell'intestazione nuova, aggiunta dai router.
- **D.** 50 è un numero di **protocollo IP**, come 6 per TCP: non è una porta.
- **E.** Corretta. In modalità tunnel l'intestazione IP originale è dentro la parte cifrata.

*Obiettivo 4.5.* Rileggi [59.4 in L59](L59_vpn_ipsec.md#l59_4).

<a id="s-v-l68-55"></a>
### Soluzione V-L68-55

**Risposta corretta: B.**

- **A.** La congestione fa crescere `Total output drops`, non gli errori **CRC** in ingresso.
- **B.** Corretta. I frame arrivano con l'FCS sbagliato solo quando le saldatrici lavorano; porta, telecamera e duplex sono già esclusi. Rimane il percorso del cavo: serve un cavo schermato, un altro percorso o la fibra.
- **C.** I due capi negoziano e la porta è in full; un mismatch lascerebbe anche **runts** sul lato full, e late collision sul lato half.
- **D.** 92 m stanno nei 100 m previsti per il rame, e la distanza non cambia con l'orario di lavoro.

Tasso di errore: 9.216 ÷ 1.843.200 = 0,5%, troppo per una porta sana. Il CRC dice che i bit sono cambiati per strada.

*Obiettivo 1.1.* Rileggi [26.5 in L26](L26_interfacce.md#l26_5) e [26.7 in L26](L26_interfacce.md#l26_7).

<a id="s-v-l68-56"></a>
### Soluzione V-L68-56

**Risposta corretta: C.**

- **A.** Spegnerebbe la porta alla prima BPDU dello switch ospite: niente servizio.
- **B.** Protegge root port e alternate quando le BPDU **spariscono**. Qui le BPDU arrivano, e la porta è designated.
- **C.** Corretta. La porta lavora normalmente e si blocca, in *root-inconsistent*, solo finché riceve BPDU migliori di quelle della root attuale.
- **D.** Fa inoltrare subito la porta, ma non impedisce a nessuno di diventare root.

*Obiettivo 2.5.* Rileggi [31.7 in L31](L31_rapid_pvst.md#l31_7).

<a id="s-v-l68-57"></a>
### Soluzione V-L68-57

**Risposte corrette: A, E.**

- **A.** Corretta. Chiede nome utente e password, e li confronta con gli utenti creati con `username`.
- **B.** Protegge il passaggio alla modalità privilegiata, si scrive in configurazione globale e non decide chi entra.
- **C.** Offusca le password nella configurazione; anche questo è un comando globale e non cambia l'accesso.
- **D.** È già attivo, e chiede solo la password della linea, uguale per tutti.
- **E.** Corretta. Chiude Telnet e lascia entrare soltanto SSH.

*Obiettivo 4.1.* Rileggi [25.6 in L25](L25_configurazione_base_ssh.md#l25_6) e [25.4 in L25](L25_configurazione_base_ssh.md#l25_4).

<a id="s-v-l68-58"></a>
### Soluzione V-L68-58

**Risposta: la root port è Gi1/0/3, con costo 22.000.**

- Fa1/0/1: **200.000**.
- Gi1/0/2: 20.000 + 20.000 = **40.000**.
- Gi1/0/3: 20.000 + 2.000 = **22.000**, la più bassa.

**Errori tipici:** scegliere Fa1/0/1 perché è diretta: STP somma i **costi**, non conta i salti. Scrivere 20.000, se guardi solo il costo della porta locale e dimentichi il tratto successivo.

*Obiettivo 2.5.* Rileggi [30.5 in L30](L30_stp.md#l30_5).

<a id="s-v-l68-59"></a>
### Soluzione V-L68-59

**Risposta corretta: A.**

- **A.** Corretta. Con SLAAC il client aggiunge 64 bit suoi: il prefisso annunciato deve essere lungo **64**. Con una `/80` i PC leggono l'annuncio ma non costruiscono l'indirizzo.
- **B.** L'interfaccia appartiene già a `FF02::2`, il gruppo dei router, e i PC ricevono gli annunci: il routing IPv6 è attivo.
- **C.** Un link-local scritto a mano è valido, e `FE80::1` è una scelta comune per il gateway.
- **D.** Il gateway arriva dagli annunci ed è il link-local del router; quello che manca è l'indirizzo globale.

*Obiettivo 1.4.* Rileggi [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

<a id="s-v-l68-60"></a>
### Soluzione V-L68-60

**Risposta corretta: B.**

- **A.** 300 secondi sono cinque minuti: dopo molte ore nessuna cache conserva ancora i valori vecchi.
- **B.** Corretta. Indica ancora `…::60`, il vecchio server. I client con IPv6 di solito lo provano per primo e il server vecchio risponde.
- **C.** Porta già al nuovo indirizzo IPv4.
- **D.** Serve alla risoluzione inversa; il browser non lo usa per trovare il sito.

*Obiettivo 4.4.* Rileggi [44.5 in L44](L44_dns.md#l44_5) e [44.6 in L44](L44_dns.md#l44_6).

---

<a id="l68_9"></a>
## 68.9 Soluzioni ragionate della simulazione B

> **Fermati, se non hai finito la prova B.** Da qui in poi ci sono le risposte.

<a id="s-v-l68-61"></a>
### Soluzione V-L68-61

**Risposta corretta: A.**

- **A.** Corretta. `passive` risponde ma non propone. Basta che **un** lato passi ad `active` perché la trattativa cominci.
- **B.** Il numero ha valore solo dentro ciascuno switch: cambiarlo non risolve niente.
- **C.** `on` non parla LACP: con `passive` dall'altra parte non si accordano.
- **D.** `desirable` è di PAgP: cambierebbe protocollo su entrambi, molto più della correzione minima.

*Obiettivo 2.1.* Rileggi [32.3 in L32](L32_etherchannel.md#l32_3) e [32.5 in L32](L32_etherchannel.md#l32_5).

<a id="s-v-l68-62"></a>
### Soluzione V-L68-62

**Risposta corretta: D.**

- **A.** Da quella parte escono i pacchetti **verso** la contabilità: la loro origine non è mai `10.75.80.x`, e la riga non corrisponde.
- **B.** Il `deny` implicito fermerebbe anche tutti gli altri diretti alla contabilità.
- **C.** Una standard guarda solo l'origine: i maestri resterebbero isolati da **tutto**, Internet compreso.
- **D.** Corretta. Una standard si mette vicino alla **destinazione**: lì ferma solo ciò che va alla contabilità, e lascia passare le altre origini.

*Obiettivo 4.6.* Rileggi [55.5 in L55](L55_acl_standard.md#l55_5) e [55.3 in L55](L55_acl_standard.md#l55_3).

<a id="s-v-l68-63"></a>
### Soluzione V-L68-63

**Risposta corretta: B.**

- **A.** Qui non c'è un controller che decide: la fonte di verità sono i **file**.
- **B.** Corretta. File versionati, revisione, applicazione automatica e correzione della deriva: sono i suoi quattro segni.
- **C.** Nessuno entra nei 60 switch uno per uno.
- **D.** Nessun fornitore esterno gestisce gli apparati: i file e lo strumento sono dell'azienda.

*Obiettivo 5.3.* Rileggi [61.7 in L61](L61_gestione_rete.md#l61_7) e [61.6 in L61](L61_gestione_rete.md#l61_6).

<a id="s-v-l68-64"></a>
### Soluzione V-L68-64

**Risposte corrette: C, D, E.**

- **A.** La porta porterebbe una sola VLAN, senza etichetta.
- **B.** È PAgP, un protocollo di Cisco: il firewall parla LACP.
- **C.** Corretta. Solo le VLAN che servono al firewall.
- **D.** Corretta. Due VLAN con etichetta: serve un trunk.
- **E.** Corretta. Unisce le due porte in un canale e comincia la trattativa LACP.
- **F.** È per i telefoni su una porta di accesso.

*Obiettivo 2.2.* Rileggi [29.7 in L29](L29_bordo_rete.md#l29_7) e [32.5 in L32](L32_etherchannel.md#l32_5).

<a id="s-v-l68-65"></a>
### Soluzione V-L68-65

**Risposta: strada 1, costo 30; strada 2, costo 110. In tabella va la strada 1.**

- Il riferimento è in Mbit/s: 10.000. Costo a 1 Gbit/s = 10.000 ÷ 1.000 = **10**; a 100 Mbit/s = 10.000 ÷ 100 = **100**.
- Strada 1: 10 + 10 + 10 = **30**.
- Strada 2: 100 + 10 = **110**.

**Errori tipici:** scegliere la strada 2 perché ha meno router: OSPF non conta i salti. Usare il riferimento predefinito di 100 Mbit/s: i costi sarebbero 3 e 2, e vincerebbe proprio la strada più lenta. È il motivo per cui il riferimento si alza, e su tutti i router.

*Obiettivo 3.3.* Rileggi [39.5 in L39](L39_ospf.md#l39_5).

<a id="s-v-l68-66"></a>
### Soluzione V-L68-66

**Risposta corretta: B.**

- **A.** Niente lo fa pensare: indica anche l'interfaccia, e non è ancora entrata in tabella solo perché la prima c'è.
- **B.** Corretta. Una statica sparisce se cade l'interfaccia o il modo di raggiungere il next hop, non se il router dall'altra parte smette di lavorare.
- **C.** Può averla: è l'uso più comune delle route floating.
- **D.** 10 è più alta di 1, la distanza predefinita: basta per restare di riserva.

*Obiettivo 3.2.* Rileggi [37.7 in L37](L37_statiche_ipv4.md#l37_7).

<a id="s-v-l68-67"></a>
### Soluzione V-L68-67

**Risposta: (a) 256; (b) `2001:db8:b20e:4c00::/64`; (c) `2001:db8:b20e:4cff::/64`.**

- Fra /56 e /64 ci sono 64 − 56 = 8 bit: 2⁸ = **256** reti.
- 8 bit sono **due cifre esadecimali**: le ultime due del quarto gruppo, da `00` a `ff`. Le prime due, `4c`, sono fissate dal provider.

**Errori tipici:** contare fino a `4c99` invece che fino a `4cff`, come se le cifre fossero decimali; cambiare tutto il quarto gruppo, come si farebbe con una /48.

*Obiettivo 1.4.* Rileggi [19.2 in L19](L19_ipv6_prefissi.md#l19_2).

<a id="s-v-l68-68"></a>
### Soluzione V-L68-68

**Risposta: [1] `2`; [2] `sticky`; [3] `restrict`.**

- **[1]** Il valore predefinito è 1: per due indirizzi va scritto.
- **[2]** `sticky` impara gli indirizzi e li scrive nella running-config. Per non perderli al riavvio va salvata.
- **[3]** `restrict` scarta, conta e avvisa. `protect` scarterebbe in silenzio; `shutdown`, il predefinito, spegnerebbe la porta.

L'ultima riga è quella che **accende** la port security: senza, le altre restano scritte ma non fanno niente.

*Obiettivo 4.7.* Rileggi [57.3 in L57](L57_port_security.md#l57_3), [57.4 in L57](L57_port_security.md#l57_4) e [57.6 in L57](L57_port_security.md#l57_6).

<a id="s-v-l68-69"></a>
### Soluzione V-L68-69

**1–b, 2–c, 3–d, 4–a.**

| | Corrispondenza |
| --- | --- |
| 1–b | TCP verso `203.0.113.80`, porta 80 → `deny` implicito |
| 2–c | TCP verso `203.0.113.80`, porta 443 → riga 30 |
| 3–d | TCP verso `10.75.60.15`, porta 443 → riga 20 |
| 4–a | UDP verso `10.75.99.53`, porta 53 → riga 10 |

- Il DNS interno passa con la riga 10, **prima** del divieto generale verso la rete interna.
- L'HTTPS verso `10.75.60.15` è fermato dalla riga 20: la 30 lo permetterebbe, ma viene dopo.
- L'HTTPS verso Internet non corrisponde né alla 10 né alla 20, e passa con la 30.
- La porta 80 non corrisponde a nessuna riga: la ferma il divieto implicito in fondo.

**Errore tipico:** fermarsi alla riga che sembra parlare del servizio, senza leggere quelle prima.

*Obiettivo 4.6.* Rileggi [55.2 in L55](L55_acl_standard.md#l55_2) e [56.4 in L56](L56_acl_estese.md#l56_4).

<a id="s-v-l68-70"></a>
### Soluzione V-L68-70

**Risposta corretta: D.**

- **A.** Sparirebbe l'elezione, ma anche il vicino: niente Hello, niente adiacenza.
- **B.** Cambia chi vince, non toglie l'elezione: a parità deciderebbe il router ID.
- **C.** L'elezione si fa lo stesso: diventa DR l'altro router.
- **D.** Corretta. Su una rete punto-punto l'elezione non esiste. Il tipo si cambia su **entrambi** i lati, perché resti coerente.

*Obiettivo 3.3.* Rileggi [40.2 in L40](L40_ospf_reti.md#l40_2) e [40.8 in L40](L40_ospf_reti.md#l40_8).

<a id="s-v-l68-71"></a>
### Soluzione V-L68-71

**Risposta corretta: B.**

- **A.** AH controlla l'integrità ma non cifra.
- **B.** Corretta. Cifra il contenuto e lascia davanti l'intestazione IP originale: i capi della protezione sono i due server stessi.
- **C.** Cifra, ma aggiunge una seconda intestazione IP che qui non serve: più byte del necessario.
- **D.** Non cifra, e in più aggiunge l'intestazione nuova.

*Obiettivo 4.5.* Rileggi [59.4 in L59](L59_vpn_ipsec.md#l59_4).

<a id="s-v-l68-72"></a>
### Soluzione V-L68-72

**Risposta corretta: A.**

- **A.** Corretta. Un access point di classe 4 ha bisogno di 30 W e ne restano 13,8. Non bastano nemmeno per i 15,4 W che alcuni switch assegnano all'inizio, prima che il dispositivo chieda di più con CDP o LLDP. Lo switch nega l'energia (`power-deny`). Serve un iniettore, un altro switch o un alimentatore più grande.
- **B.** *Admin* è `auto`: la porta darebbe energia, se ce ne fosse.
- **C.** È uguale ai primi due, di classe 4, che funzionano.
- **D.** *Max* è 30 W, come sulle porte dei primi due.

*Obiettivo 2.2.* Rileggi [29.5 in L29](L29_bordo_rete.md#l29_5).

<a id="s-v-l68-73"></a>
### Soluzione V-L68-73

**Risposte corrette: B, E.**

- **A.** A 2 km e 1 Gbit/s la multimodale non basta: la fibra giusta è già quella.
- **B.** Corretta. I due capi devono usare lo stesso standard, adatto alla monomodale: LX.
- **C.** SX è fatto per la multimodale e per qualche centinaio di metri: non va né con questa fibra né a 2 km.
- **D.** Due scambi si annullano: si torna a TX con TX.
- **E.** Corretta. Il trasmettitore di un lato deve arrivare al ricevitore dell'altro.

*Obiettivo 1.1.* Rileggi [10.3 in L10](L10_fibra_e_moduli.md#l10_3) e [10.6 in L10](L10_fibra_e_moduli.md#l10_6).

<a id="s-v-l68-74"></a>
### Soluzione V-L68-74

**Risposta corretta: B.**

- **A.** Il log parla di un'interfaccia che perde il **collegamento**: le route vengono molto più in alto.
- **B.** Corretta. Il collegamento fisico cade (`%LINK-3-UPDOWN`) e torna da solo, più volte: è un contatto incerto, oppure un vicino che si riavvia o ha la porta guasta.
- **C.** Una VLAN sbagliata non fa cadere il collegamento: la porta resterebbe `up/up`.
- **D.** Uno `shutdown` lascerebbe `administratively down` e un messaggio `%LINK-5-CHANGED`, e la porta non risalirebbe da sola dopo pochi secondi.

*Obiettivo 2.4.* Rileggi [46.2 in L46](L46_syslog_ntp.md#l46_2) e [26.7 in L26](L26_interfacce.md#l26_7).

<a id="s-v-l68-75"></a>
### Soluzione V-L68-75

**Risposta corretta: D.**

- **A.** In LLDP uno switch è **B**; **S** vuol dire *Station*. In CDP le lettere sono diverse.
- **B.** `B,W` è normale per un access point: la **W** dice WLAN.
- **C.** Un PC spesso non annuncia niente con LLDP: l'assenza non prova nulla.
- **D.** Corretta. La capability è **B** (*bridge*), non **T**: lì c'è uno switch non documentato. Il telefono può stare dietro, ma non è collegato direttamente.

*Obiettivo 2.3.* Rileggi [33.3 in L33](L33_cdp_lldp.md#l33_3) e [33.4 in L33](L33_cdp_lldp.md#l33_4).

<a id="s-v-l68-76"></a>
### Soluzione V-L68-76

**Risposta: [1] `ip dhcp excluded-address 10.75.30.1 10.75.30.20`; [2] `10.75.30.0 255.255.255.0` (va bene anche `10.75.30.0 /24`); [3] `default-router 10.75.30.1`.**

- **[1]** L'esclusione è un comando **globale**, con il primo e l'ultimo indirizzo dell'intervallo.
- **[2]** Il pool vuole l'indirizzo di **rete** e la maschera, non l'intervallo da distribuire.
- **[3]** `default-router` è il nome che IOS dà al gateway dei client.

**Errori tipici:** usare la wildcard `0.0.0.255` in `network`, come in OSPF; scrivere `ip default-gateway`, che serve a uno switch di livello 2 e non al pool; dimenticare l'esclusione, così il router può offrire un indirizzo già usato da una stampante.

*Obiettivo 1.7.* Rileggi [43.5 in L43](L43_dhcpv4.md#l43_5).

<a id="s-v-l68-77"></a>
### Soluzione V-L68-77

**Risposte corrette: A, D, E.**

- **A.** Corretta. Gravità 2 (*critical*): passa.
- **B.** Gravità 5: al server non arriva, e non sapresti chi ha cambiato la configurazione.
- **C.** Gravità 5 (*notifications*): è oltre la soglia.
- **D.** Corretta. Gravità 4 (*warnings*): è proprio la soglia, e la soglia è compresa.
- **E.** Corretta. Gravità 3 (*errors*): più grave di 4, quindi passa.

Una soglia lascia passare il proprio livello e tutti quelli più gravi, cioè con un numero **più basso**.

*Obiettivo 5.6.* Rileggi [46.3 in L46](L46_syslog_ntp.md#l46_3) e [46.4 in L46](L46_syslog_ntp.md#l46_4).

<a id="s-v-l68-78"></a>
### Soluzione V-L68-78

**Risposte corrette: B, C, E.**

- **A.** È per la gestione di uno switch che **non** instrada.
- **B.** Corretta. Con le due SVI attive e `ip routing`, le due reti sono connesse e lo switch instrada fra loro.
- **C.** Corretta. Ogni rete ha bisogno del suo gateway.
- **D.** Si usa sulle sottointerfacce di un **router**, non sulle porte di accesso.
- **E.** Corretta. Senza, lo switch ha gli indirizzi ma non inoltra pacchetti fra le reti.

*Obiettivo 2.1.* Rileggi [36.5 in L36](L36_inter_vlan.md#l36_5).

<a id="s-v-l68-79"></a>
### Soluzione V-L68-79

**Ordine corretto: E, F, A, D, C, B.**

1. Spia della porta e stato del collegamento (**E**)
2. Indirizzo e maschera del PC (**F**)
3. Ping al gateway (**A**)
4. Ping a un indirizzo IP esterno (**D**)
5. Risoluzione di un nome con `nslookup` (**C**)
6. Apertura del sito nel browser (**B**)

Ogni passo si appoggia al precedente: senza collegamento non c'è indirizzo, senza indirizzo non si raggiunge il gateway, e così via fino all'applicazione. L'**ultimo passo riuscito** dice dove cercare: se il ping all'IP esterno va e `nslookup` no, il problema è il DNS. Un'eccezione da ricordare: un ping che fallisce può anche essere **filtrato**.

*Obiettivo 1.6.* Rileggi [23.6 in L23](L23_client.md#l23_6) e [52.2 in L52](L52_client_non_connessi.md#l52_2).

<a id="s-v-l68-80"></a>
### Soluzione V-L68-80

**Risposta: [1] `128`; [2] `GigabitEthernet0/0/1` (o l'abbreviazione `g0/0/1`); [3] `fe80::2`.**

- **[1]** Un solo host IPv6 è una **/128**, come la /32 in IPv4.
- **[2]** Lo stesso link-local può esistere su più collegamenti: con un next hop link-local l'interfaccia è **obbligatoria**.
- **[3]** Prima l'interfaccia, poi il next hop.

**Errori tipici:** `/64`, che è la rete intera; scrivere solo `fe80::2`, che IOS rifiuta chiedendo l'interfaccia; invertire i due parametri.

*Obiettivo 3.2.* Rileggi [38.5 in L38](L38_statiche_ipv6.md#l38_5) e [38.4 in L38](L38_statiche_ipv6.md#l38_4).

<a id="s-v-l68-81"></a>
### Soluzione V-L68-81

**Risposta: 16384.**

- 20520 = priorità + VLAN: 20520 − 40 = **20480**, cioè 5 × 4096.
- Per vincere senza guardare il MAC serve una priorità **più bassa**; i valori ammessi sono multipli di 4096, e quello appena sotto è 4 × 4096 = **16384**.
- Nell'output si leggerà 16384 + 40 = 16424.

**Errori tipici:** 20480, che pareggia e fa decidere il MAC più basso; 20519 o 20479, che IOS rifiuta perché non sono multipli di 4096; 24576, il valore che si ricorda da `root primary`, ma che qui è più alto di quello della root.

*Obiettivo 2.5.* Rileggi [31.4 in L31](L31_rapid_pvst.md#l31_4) e [30.4 in L30](L30_stp.md#l30_4).

<a id="s-v-l68-82"></a>
### Soluzione V-L68-82

**Risposta corretta: D.**

- **A.** Il cavo console ha un'altra disposizione dei fili: non si riconosce dallo scambio 1-2 con 3-6.
- **B.** Lo scambio è regolare, coppia con coppia: è la firma del cavo incrociato, non di un errore di montaggio.
- **C.** Nel cavo dritto ogni pin arriva allo stesso numero: 1 con 1, 2 con 2.
- **D.** Corretta. Le coppie 1-2 e 3-6 sono scambiate: un capo è T568A, l'altro T568B. Trasmissione di un lato e ricezione dell'altro si incontrano.

*Obiettivo 1.1.* Rileggi [9.4 in L09](L09_rame.md#l09_4) e [9.5 in L09](L09_rame.md#l09_5).

<a id="s-v-l68-83"></a>
### Soluzione V-L68-83

**Risposta corretta: A.**

- **A.** Corretta. `*ROOT_Inc` è *root-inconsistent*. La porta torna da sola quando le BPDU migliori finiscono: va cercato lo switch che le manda.
- **B.** Il suo segno è `*LOOP_Inc`, e il problema è il contrario: BPDU che **spariscono**.
- **C.** La riserva ha ruolo *Altn* e stato `BLK`, senza asterisco né segnalazioni.
- **D.** BPDU guard mette la porta in **err-disabled**, e non la vedresti qui con il ruolo *Desg*.

*Obiettivo 2.5.* Rileggi [31.7 in L31](L31_rapid_pvst.md#l31_7).

<a id="s-v-l68-84"></a>
### Soluzione V-L68-84

**Risposta corretta: B.**

- **A.** La distanza si confronta solo fra route verso lo **stesso** prefisso. Qui i prefissi sono diversi.
- **B.** Corretta. La /25 va da .128 a .255 e contiene il .200: è più lunga della /24 e vince, anche contro una connessa.
- **C.** Il traffico si divide solo fra route verso lo **stesso** prefisso, di norma con la stessa metrica (ECMP). Qui i prefissi sono diversi.
- **D.** Reti sovrapposte possono stare insieme in tabella: decide la regola del prefisso più lungo.

Nella realtà questa tabella indica quasi sempre un errore di indirizzamento: un altro router annuncia mezza rete che tu hai in casa.

*Obiettivo 3.1.* Rileggi [34.4 in L34](L34_router_decide.md#l34_4) e [34.5 in L34](L34_router_decide.md#l34_5).

<a id="s-v-l68-85"></a>
### Soluzione V-L68-85

**Risposta corretta: B.**

- **A.** Avrebbero tutte pieni poteri, e gli utenti andrebbero gestiti switch per switch.
- **B.** Corretta. Le tre A separate permettono di autorizzare ogni comando, e l'accounting li registra.
- **C.** Decide chi entra **nella rete**, non che cosa può scrivere un amministratore sulla CLI.
- **D.** RADIUS cifra solo la password; e unisce autenticazione e autorizzazione, senza il controllo dei singoli comandi.

*Obiettivo 4.1.* Rileggi [54.4 in L54](L54_aaa.md#l54_4).

<a id="s-v-l68-86"></a>
### Soluzione V-L68-86

**Risposta corretta: D.**

- **A.** `255.255.255.0` comprende sia il PC sia il vero gateway `10.75.20.1`.
- **B.** *DHCP abilitato: Sì* dice il contrario.
- **C.** Il PC ha ricevuto un indirizzo, ma non dal server ufficiale.
- **D.** Corretta. La riga *Server DHCP* non indica `10.75.99.10`, e gateway e DNS puntano allo stesso intruso. Lo rintracci dal MAC nella tabella dello switch.

*Obiettivo 1.6.* Rileggi [23.3 in L23](L23_client.md#l23_3) e [58.2 in L58](L58_snooping_dai.md#l58_2).

<a id="s-v-l68-87"></a>
### Soluzione V-L68-87

**Risposta: [1] `switch_quarzo`; [2] `ios_command`; [3] `commands`.**

- **[1]** `hosts` indica il gruppo dell'inventario su cui lavora il play.
- **[2]** `ios_command` esegue comandi `show` e simili, senza entrare in configurazione.
- **[3]** Il modulo `ios_command` riceve la lista in `commands`.

**Errori tipici:** `ios_config` con `lines`, la coppia usata per **cambiare** la configurazione: `show vlan brief` non è una riga di configurazione. Mescolare le due coppie, per esempio `ios_command` con `lines`.

*Obiettivo 5.5.* Rileggi [62.7 in L62](L62_ansible.md#l62_7) e [62.6 in L62](L62_ansible.md#l62_6).

<a id="s-v-l68-88"></a>
### Soluzione V-L68-88

**Risposta corretta: C.**

- **A.** Il router non riceve la domanda del PC; la sua tabella di routing non è ancora in gioco.
- **B.** Un'ACL IP non ferma le richieste ARP, che qui restano senza risposta.
- **C.** Corretta. La domanda ARP è un broadcast e resta nella VLAN della porta. Se la presa nuova è in un'altra VLAN, il gateway della 40 non la sente.
- **D.** Il PC non è ancora arrivato a chiedere un nome: non ha nemmeno il MAC del gateway.

*Obiettivo 2.4.* Rileggi [20.3 in L20](L20_arp.md#l20_3), [27.5 in L27](L27_vlan.md#l27_5) e [65.6 in L65](L65_troubleshooting.md#l65_6).

<a id="s-v-l68-89"></a>
### Soluzione V-L68-89

**1–a, 2–e, 3–d, 4–c, 5–b.**

| | Corrispondenza |
| --- | --- |
| 1–a | Un client solo IPv6 non apre il sito; i client IPv4 sì → AAAA |
| 2–e | Un controllo inverso su un indirizzo del museo restituisce un nome vecchio → PTR |
| 3–d | Dopo il cambio di gestore, tutta la zona è ancora servita dai vecchi server DNS → NS |
| 4–c | `shop.ardesia.example` è un alias del negozio online, che ha cambiato nome → CNAME |
| 5–b | La posta diretta al dominio non arriva più; il sito funziona → MX |

**Come non confonderli:** **MX** porta la posta del dominio a un nome; **CNAME** porta un nome a un altro nome; **AAAA** porta un nome a un indirizzo IPv6; **NS** dice quali server rispondono per la zona; **PTR** fa il percorso inverso, da indirizzo a nome.

*Obiettivo 4.4.* Rileggi [44.5 in L44](L44_dns.md#l44_5).

<a id="s-v-l68-90"></a>
### Soluzione V-L68-90

**Risposta: serre `10.75.12.0/26`; negozio `10.75.12.64/27`; ufficio `10.75.12.96/28`; primo indirizzo libero `10.75.12.112`.**

- 50 host: servono 6 bit (62 posti) → **/26**, da .0 a .63.
- 25 host: servono 5 bit (30 posti) → **/27**, da .64 a .95.
- 10 host: servono 4 bit (14 posti) → **/28**, da .96 a .111.
- Il blocco successivo può cominciare da **.112**.

**Errori tipici:** dare una /27 all'ufficio, contando 16 − 2 come troppo pochi per 10 host: 14 bastano. Partire dalla più piccola, e ritrovarsi con blocchi non allineati.

*Obiettivo 1.3.* Rileggi [17.2 in L17](L17_subnetting_3.md#l17_2) e [17.3 in L17](L17_subnetting_3.md#l17_3).

<a id="s-v-l68-91"></a>
### Soluzione V-L68-91

**Risposta corretta: B.**

- **A.** Il link-local c'è **sempre**, accanto al globale.
- **B.** Corretta. Il PC usa l'indirizzo di origine dell'annuncio, che è `fe80::…`. Il `%12` indica solo l'interfaccia del PC.
- **C.** È la regola che conosci da IPv4. In IPv6 il gateway è di norma un link-local, valido su quel collegamento.
- **D.** I due protocolli sono indipendenti: senza gateway IPv6 il PC non uscirebbe in IPv6.

*Obiettivo 1.4.* Rileggi [23.7 in L23](L23_client.md#l23_7) e [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

<a id="s-v-l68-92"></a>
### Soluzione V-L68-92

**Risposta corretta: A.**

- **A.** Corretta. I Router Advertisement che arrivano da una porta con ruolo *host* vengono scartati: solo il router può annunciarsi.
- **B.** Reagisce alle BPDU di STP, cioè a uno switch, non a un finto router.
- **C.** Controlla i messaggi DHCP**v4**. Qui il gateway arriva da un annuncio IPv6.
- **D.** Controlla gli ARP, che in IPv6 non esistono.

*Obiettivo 4.7.* Rileggi [58.7 in L58](L58_snooping_dai.md#l58_7).

<a id="s-v-l68-93"></a>
### Soluzione V-L68-93

**Risposte corrette: B, E, F.**

- **A.** A 2,4 GHz un canale così largo occupa gran parte della banda e aumenta le sovrapposizioni.
- **B.** Corretta. Celle piccole: meno client per ciascuna, e meno disturbo fra loro.
- **C.** Non alleggerisce la cella: gli access point mandano lo stesso i *beacon*, solo senza il nome. E non è una protezione: il nome compare in chiaro in altri frame.
- **D.** I 200 client si dividerebbero il tempo di una sola cella, e i telefoni, più deboli, non riuscirebbero a rispondere da lontano.
- **E.** Corretta. Più canali liberi significano più conversazioni contemporanee.
- **F.** Corretta. È il modo di avere il massimo di celle senza sovrapposizioni in quella banda.

*Obiettivo 1.5.* Rileggi [49.9 in L49](L49_wifi_radio.md#l49_9) e [49.5 in L49](L49_wifi_radio.md#l49_5).

<a id="s-v-l68-94"></a>
### Soluzione V-L68-94

**Risposta corretta: C.**

- **A.** La porta è già `connected`.
- **B.** Molte stampanti lavorano a 100 Mbit/s: la velocità è negoziata e non impedisce la comunicazione.
- **C.** Corretta. La colonna *Vlan* segna 1, quella predefinita: la stampante ha l'indirizzo della VLAN 40 ma sta in un'altra rete.
- **D.** Una stampante usa una sola VLAN, senza etichetta: le serve una porta di accesso.

*Obiettivo 2.2.* Rileggi [27.5 in L27](L27_vlan.md#l27_5) e [29.3 in L29](L29_bordo_rete.md#l29_3).

<a id="s-v-l68-95"></a>
### Soluzione V-L68-95

**Risposta corretta: A.**

- **A.** Corretta. La /29 va da .40 a .47: gli host sono da .41 a .46. Tolto .41, che è del provider, .46 è libero.
- **B.** È l'indirizzo di rete del blocco successivo.
- **C.** È il broadcast del blocco.
- **D.** È il primo host: lo usa già il provider.

*Obiettivo 1.3.* Rileggi [15.6 in L15](L15_subnetting_1.md#l15_6) e [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

<a id="s-v-l68-96"></a>
### Soluzione V-L68-96

**Risposta corretta: D.**

- **A.** Le `collisions` in half sono normali; le **late** collision, dopo i primi 64 byte, no.
- **B.** I due capi sono impostati uguali, in half: non c'è differenza fra loro.
- **C.** Con velocità diverse il collegamento resterebbe giù, e qui è `up/up`.
- **D.** Corretta. Con duplex uguale ai due capi, le late collision indicano che il segnale impiega troppo a percorrere il cavo; gli errori CRC e lo spostamento della centralina lo confermano.

*Obiettivo 1.1.* Rileggi [26.5](L26_interfacce.md#l26_5), [26.7 in L26](L26_interfacce.md#l26_7) e [9.3 in L09](L09_rame.md#l09_3).

<a id="s-v-l68-97"></a>
### Soluzione V-L68-97

**Risposta corretta: A.**

- **A.** Corretta. `0 input errors, 0 CRC` assolve il cavo. `Total output drops` conta i frame scartati perché la coda di uscita era piena. Prima di agire, azzeri i contatori e guardi se crescono.
- **B.** Il calcolo torna, ma quei 20.480 non sono errori in ingresso: sono scarti in **uscita**.
- **C.** Un intervento su una diagnosi falsa costa un'interruzione e lascia il problema vero dov'è.
- **D.** Contatori vecchi vanno letti con prudenza, ma «zero errori da sempre» qualcosa dice: il cavo non corrompe frame.

*Obiettivo 2.4.* Rileggi [26.5 in L26](L26_interfacce.md#l26_5) e [64.6 in L64](L64_ai_agentica.md#l64_6).

<a id="s-v-l68-98"></a>
### Soluzione V-L68-98

**Risposte corrette: B, C, D.**

- **A.** Offre file con TFTP, senza utenti e senza cifratura: è un altro servizio.
- **B.** Corretta. SCP chiede nome utente e password, e il router accetta solo un utente con livello 15, autorizzato ad aprire la sessione.
- **C.** Corretta. Accende il server SCP del router. Per le copie lanciate **dal** router non servirebbe.
- **D.** Corretta. SCP viaggia dentro SSH, sulla porta TCP 22.
- **E.** È la porta di TFTP.

*Obiettivo 4.2.* Rileggi [48.3 in L48](L48_configurazioni_software.md#l48_3) e [48.4 in L48](L48_configurazioni_software.md#l48_4).

<a id="s-v-l68-99"></a>
### Soluzione V-L68-99

**Risposta corretta: C.**

- **A.** Spegnerebbe il messaggio, non il problema: le due VLAN continuerebbero a mescolarsi.
- **B.** Il messaggio sparirebbe, ma contro la regola del museo.
- **C.** Corretta. La nativa della porta locale è la 1, quella predefinita: lo dice `show interfaces trunk`, e nel messaggio è il numero fra parentesi accanto alla porta. È questo lato che va riportato alla regola.
- **D.** Quel lato ha già la 999: è l'altro numero fra parentesi.

*Obiettivo 2.1.* Rileggi [28.4 in L28](L28_trunk.md#l28_4) e [28.5 in L28](L28_trunk.md#l28_5).

<a id="s-v-l68-100"></a>
### Soluzione V-L68-100

**Risposta: 20 Mbit/s, cioè il 20%.**

- Differenza: 1.950.000.000 − 1.200.000.000 = **750.000.000 byte** in 300 secondi.
- In bit: 750.000.000 × 8 = 6.000.000.000 bit; ÷ 300 s = 20.000.000 bit/s = **20 Mbit/s**.
- Occupazione: 20 ÷ 100 = **20%**.

**Errori tipici:** 2,5, se dimentichi di moltiplicare per 8 (sono megabyte al secondo); usare il valore del contatore invece della **differenza** fra due letture.

*Obiettivo 5.4.* Rileggi [47.3 in L47](L47_snmp.md#l47_3).

<a id="s-v-l68-101"></a>
### Soluzione V-L68-101

**Risposta: [1] `add 40`; [2] `999`; [3] `nonegotiate`.**

- **[1]** Senza `add` l'elenco viene **sostituito**: resterebbe ammessa solo la VLAN 40. Anche `10,20,40,999` darebbe lo stesso elenco finale, ma riscrive tutto invece di aggiungere: la consegna chiede `add 40`.
- **[2]** La nativa deve essere uguale ai due capi.
- **[3]** `nonegotiate` ferma i messaggi DTP. `mode trunk` da solo rende la porta un trunk, ma continua a mandarli.

*Obiettivo 2.1.* Rileggi [28.5 in L28](L28_trunk.md#l28_5) e [28.6 in L28](L28_trunk.md#l28_6).

<a id="s-v-l68-102"></a>
### Soluzione V-L68-102

**Risposta corretta: C.**

- **A.** Il dato può essere giusto e la **cura** sbagliata: dati e raccomandazione si verificano separatamente.
- **B.** L'orario non cambia l'effetto: senza STP i collegamenti ridondanti formano un anello.
- **C.** Corretta. Parti dalla porta da cui arrivano. Togliere STP nasconde il sintomo e apre la strada a una tempesta di broadcast. I cambiamenti possono venire da una porta che cade e risale, o da una porta verso un PC senza PortFast.
- **D.** La segnalazione dei 41 cambiamenti è utile. Va tenuta la segnalazione e respinta l'azione.

*Obiettivo 5.1.* Rileggi [64.6 in L64](L64_ai_agentica.md#l64_6) e [30.2 in L30](L30_stp.md#l30_2).

<a id="s-v-l68-103"></a>
### Soluzione V-L68-103

**Risposta corretta: D.**

- **A.** La porta interna è la stessa, ma la traduzione della 5063 è un'altra riga.
- **B.** È la riga UDP verso il DNS, con la porta 5065.
- **C.** Il router rimette anche la **porta** originale del PC: 51204.
- **D.** Corretta. La porta 5064 indica la seconda riga: il router riscrive destinazione e porta con i valori della colonna *Inside local*.

*Obiettivo 4.3.* Rileggi [45.6 in L45](L45_nat.md#l45_6).

<a id="s-v-l68-104"></a>
### Soluzione V-L68-104

**Risposta corretta: D.**

- **A.** Il segnale è sotto il riferimento di 7 dB.
- **B.** −74 − (−95) = 21 dB, meno dei 25 richiesti.
- **C.** −74 dBm è **più debole** di −67, e l'SNR è di 21 dB.
- **D.** Corretta. Segnale −74 dBm (servono −67) e SNR 21 dB (ne servono 25): occorre un access point più vicino, o messo meglio rispetto agli ostacoli.

*Obiettivo 1.5.* Rileggi [49.4 in L49](L49_wifi_radio.md#l49_4) e [49.3 in L49](L49_wifi_radio.md#l49_3).

<a id="s-v-l68-105"></a>
### Soluzione V-L68-105

**Risposta: [1] `0.0.15.255`; [2] `5`; [3] `overload`.**

- **[1]** Maschera /20 = `255.255.240.0`; 255 − 240 = 15, quindi la wildcard è `0.0.15.255`.
- **[2]** È il numero dell'ACL che sceglie chi tradurre.
- **[3]** `overload` accende il PAT: molti dispositivi su un solo indirizzo, distinti dalle porte.

**Errori tipici:** scrivere la maschera nell'ACL; usare `0.0.0.255`, che sceglie solo `10.75.16.x`; dimenticare `overload`, la parola che permette a tutti di condividere l'indirizzo. In questa forma qualche versione può aggiungerla da sola (L45), ma tu scrivila sempre.

*Obiettivo 4.3.* Rileggi [45.5 in L45](L45_nat.md#l45_5).

<a id="s-v-l68-106"></a>
### Soluzione V-L68-106

**Ordine corretto: F, B, A, E, D, C.**

1. Il router di riserva non sente più gli hello. (**F**)
2. Sul router di riserva scade il tempo di *hold*. (**B**)
3. Il router di riserva passa allo stato *Active*. (**A**)
4. Il nuovo attivo manda un ARP gratuito con il MAC virtuale. (**E**)
5. Gli switch aggiornano la porta da cui si raggiunge il MAC virtuale. (**D**)
6. I frame dei PC verso il gateway arrivano al nuovo attivo. (**C**)

Con i tempi predefiniti (hello 3 s, hold 10 s) l'interruzione dura una decina di secondi. I PC non cambiano **niente**: stesso gateway e stesso MAC virtuale. L'ARP gratuito serve soprattutto agli switch, che devono imparare la nuova posizione di quel MAC.

*Obiettivo 3.4.* Rileggi [42.3 in L42](L42_hsrp_vrrp.md#l42_3) e [42.6 in L42](L42_hsrp_vrrp.md#l42_6).

<a id="s-v-l68-107"></a>
### Soluzione V-L68-107

**Risposta corretta: C.**

- **A.** Un next hop globale è valido, e il router l'ha trovato: la route è in tabella.
- **B.** La route è già in tabella: il problema è che descrive un'altra rete.
- **C.** Corretta. `6` e `60` sono gruppi diversi: `0006` e `0060`. Si possono omettere solo gli zeri a **sinistra**.
- **D.** Gli zeri finali di un gruppo non si omettono mai.

*Obiettivo 3.2.* Rileggi [38.6 in L38](L38_statiche_ipv6.md#l38_6) e [18.3 in L18](L18_ipv6.md#l18_3).

<a id="s-v-l68-108"></a>
### Soluzione V-L68-108

**Risposta corretta: C.**

- **A.** Salterebbe le attese e peggiorerebbe la situazione: è per le porte verso i dispositivi finali.
- **B.** Reagisce quando una BPDU **arriva** su una porta di bordo. Qui il problema è che non arriva più.
- **C.** Corretta. Se su una porta root o alternate le BPDU spariscono, la mette in *loop-inconsistent* invece di lasciarla inoltrare.
- **D.** Reagisce a BPDU **migliori** della root, su porte designated.

*Obiettivo 2.5.* Rileggi [31.7 in L31](L31_rapid_pvst.md#l31_7) e [31.6 in L31](L31_rapid_pvst.md#l31_6).

<a id="s-v-l68-109"></a>
### Soluzione V-L68-109

**Risposte corrette: A, C, E.**

- **A.** Corretta. Due next hop con la stessa distanza e lo stesso costo: il router li usa entrambi (ECMP).
- **B.** Una riserva non comparirebbe in tabella: qui ci sono tutte e due perché sono pari.
- **C.** Corretta. `O*E2` è una default esterna portata dentro OSPF, per esempio con `default-information originate`.
- **D.** Una /20 occupa 16 valori del terzo ottetto: finisce a `10.75.79.255`.
- **E.** Corretta. Fra parentesi ci sono distanza amministrativa, 110, e metrica, 12.

*Obiettivo 3.1.* Rileggi [34.3 in L34](L34_router_decide.md#l34_3), [39.5](L39_ospf.md#l39_5) e [39.10 in L39](L39_ospf.md#l39_10).

<a id="s-v-l68-110"></a>
### Soluzione V-L68-110

**Risposta corretta: B.**

- **A.** Anche il cavo di riserva ha una designated; a bloccarsi è solo l'altro capo.
- **B.** Corretta. I due annunciano lo stesso costo verso la root, 4. A parità decide il bridge ID: priorità uguali, e `0c75.bd3e…` è più basso di `0c75.bd40…`.
- **C.** Nello spareggio vince il bridge ID più **basso**.
- **D.** Su ogni collegamento c'è **una sola** designated: due riaprirebbero l'anello.

*Obiettivo 2.5.* Rileggi [30.6 in L30](L30_stp.md#l30_6) e [30.4 in L30](L30_stp.md#l30_4).

<a id="s-v-l68-111"></a>
### Soluzione V-L68-111

**Risposta corretta: A.**

- **A.** Corretta. L'unico metodo non risponde e non c'è un'alternativa. Serviva `group GR-TACACS local`, meglio con una lista solo locale per la console.
- **B.** Le linee seguono tutte la stessa lista, che non prevede altri metodi.
- **C.** Succederebbe con il metodo `none` in fondo alla lista.
- **D.** L'utente esiste, ma la lista non dice mai di usarlo: manca `local`.

*Obiettivo 4.1.* Rileggi [54.5 in L54](L54_aaa.md#l54_5) e [54.7 in L54](L54_aaa.md#l54_7).

<a id="s-v-l68-112"></a>
### Soluzione V-L68-112

**Risposte corrette: A, B, C.**

- **A.** Corretta. Il gateway è sullo switch multilayer, fuori dall'host.
- **B.** Corretta. Stessa VLAN, ma la stampante sta fuori dall'host.
- **C.** Corretta. VLAN diverse: il pacchetto deve uscire fino al gateway esterno e rientrare.
- **D.** Stessa VLAN e stesso vSwitch: il frame resta dentro l'host.
- **E.** È un frame unicast fra due VM della stessa VLAN: lo consegna il vSwitch, dentro l'host. Una richiesta ARP in broadcast, invece, uscirebbe anche sul cavo.

*Obiettivo 1.2.* Rileggi [60.4 in L60](L60_virtualizzazione.md#l60_4).

<a id="s-v-l68-113"></a>
### Soluzione V-L68-113

**Risposte corrette: A, B, D.**

- **A.** Corretta. È un segreto, anche se non è la password in chiaro: si può attaccare con calma.
- **B.** Corretta. Identificano la rete: si sostituiscono in modo coerente, per esempio con quelli di documentazione.
- **C.** Aiuta a ricevere comandi giusti. Basta un numero di versione, senza dire di chi è l'apparato.
- **D.** Corretta. La community è una credenziale: non esce mai.
- **E.** È un comando pubblico e serve alla diagnosi.

*Obiettivo 5.2.* Rileggi [63.4 in L63](L63_prompt_ai.md#l63_4) e [63.5 in L63](L63_prompt_ai.md#l63_5).

<a id="s-v-l68-114"></a>
### Soluzione V-L68-114

**Risposta corretta: B.**

- **A.** È l'indirizzo di **rete** di quel blocco, e il blocco si sovrappone lo stesso.
- **B.** Corretta. La /25 di G0/0/1 finisce a .127: il blocco da .128 a .159 è il primo libero, e .129 è il suo primo host.
- **C.** .65 sta ancora nella rete di G0/0/1, che va da .0 a .127.
- **D.** Cambiare la maschera non basta: .97 resta dentro la /25 di G0/0/1.

*Obiettivo 1.3.* Rileggi [35.3 in L35](L35_primo_router.md#l35_3) e [15.6 in L15](L15_subnetting_1.md#l15_6).

<a id="s-v-l68-115"></a>
### Soluzione V-L68-115

**Risposte corrette: A, C, D.**

- **A.** Corretta. Senza, il router non instrada IPv6 e OSPFv3 non parte.
- **B.** I vicini si parlano con i **link-local**: un prefisso globale sul collegamento non è obbligatorio.
- **C.** Corretta. Il router ID è di 32 bit: senza nessun IPv4 il router non può sceglierlo da solo.
- **D.** Corretta. È il comando che accende OSPFv3 su ciascuna interfaccia, LAN comprese.
- **E.** In questa configurazione di OSPFv3 il comando `network` non esiste: si attiva interfaccia per interfaccia.

*Obiettivo 3.3.* Rileggi [41.3 in L41](L41_ospfv3.md#l41_3), [41.5 in L41](L41_ospfv3.md#l41_5) e [41.4 in L41](L41_ospfv3.md#l41_4).

<a id="s-v-l68-116"></a>
### Soluzione V-L68-116

**Risposta corretta: C.**

- **A.** Guida la posta **in arrivo**, che funziona.
- **B.** Sarebbe nella zona del provider e non cambierebbe la risposta inversa.
- **C.** Corretta. Deve restituire `mail.quarzo.example`, coerente con il nome con cui il server si presenta. Di solito lo cambia chi gestisce il blocco di indirizzi, cioè il provider.
- **D.** Porta già all'indirizzo giusto.

*Obiettivo 4.4.* Rileggi [44.5 in L44](L44_dns.md#l44_5).

<a id="s-v-l68-117"></a>
### Soluzione V-L68-117

**Risposta corretta: C.**

- **A.** È un numero di 32 bit scritto come un IPv4: può essere l'indirizzo di un'interfaccia, ma non è obbligatorio che lo sia.
- **B.** `0.0.0.3` corrisponde alla /30 del collegamento e contiene `10.75.255.5`.
- **C.** Corretta. Con `no passive-interface GigabitEthernet0/0/0`. Un'interfaccia passiva non manda e non considera Hello: senza Hello non c'è vicino. Sulla LAN, G0/0/1, va invece bene così.
- **D.** L'area deve **coincidere** ai due capi del collegamento.

*Obiettivo 3.3.* Rileggi [39.7 in L39](L39_ospf.md#l39_7) e [40.6 in L40](L40_ospf_reti.md#l40_6).

<a id="s-v-l68-118"></a>
### Soluzione V-L68-118

**Risposta corretta: A.**

- **A.** Corretta. `ip helper-address 10.75.99.10` va tolto da G0/0/0 e scritto su G0/0/1: il relay ascolta i broadcast dei **client**, quindi sta sull'interfaccia che li riceve.
- **B.** `ip helper-address` indica il **server**, non il router stesso.
- **C.** Creeresti un secondo server con lo stesso intervallo di indirizzi. Il pool giusto esiste già.
- **D.** Funzionerebbe, ma non serve: il relay esiste proprio per evitarlo.

*Obiettivo 1.7.* Rileggi [43.7 in L43](L43_dhcpv4.md#l43_7).

<a id="s-v-l68-119"></a>
### Soluzione V-L68-119

**1–c, 2–d, 3–a, 4–b.**

| | Corrispondenza |
| --- | --- |
| 1–c | `10.80.100.7` → `10.75.255.14` |
| 2–d | `10.83.4.7` → `10.75.255.6` |
| 3–a | `10.84.4.7` → `10.75.255.2` |
| 4–b | `10.80.120.7` → `10.75.255.10` |

- `10.80.96.0/20` va da 10.80.96.0 a 10.80.111.255: contiene il 100, non il 120.
- `10.80.64.0/18` va da 10.80.64.0 a 10.80.127.255: contiene il 120. Contiene anche il 100, ma per quello la /20 è più precisa.
- `10.80.0.0/14` va da 10.80.0.0 a 10.83.255.255: contiene 10.83.4.7, non 10.84.4.7.
- Per `10.84.4.7` resta solo la default.

**Errore tipico:** scegliere la statica o la metrica più bassa. Fra prefissi diversi decide **prima** la lunghezza del prefisso.

*Obiettivo 3.1.* Rileggi [34.4 in L34](L34_router_decide.md#l34_4).

<a id="s-v-l68-120"></a>
### Soluzione V-L68-120

**Risposta corretta: A.**

- **A.** Corretta. `0000.0c9f.f` e poi il gruppo in tre cifre esadecimali: `014` = 16 + 4 = **20**.
- **B.** La versione 1 usa `0000.0c07.ac`, seguito da due cifre esadecimali.
- **C.** Il MAC virtuale di VRRP comincia con `0000.5e00.01`.
- **D.** Il formato `0000.0c9f.f` è riservato ai MAC **virtuali** di HSRP.

*Obiettivo 3.4.* Rileggi [42.3 in L42](L42_hsrp_vrrp.md#l42_3) e [42.7 in L42](L42_hsrp_vrrp.md#l42_7).

---

<a id="l68_10"></a>
## 68.10 Dopo la prova

Hai un foglio con 60 esiti. Da solo, il totale ti dice poco. I quattro passi che seguono lo trasformano in un programma di studio.

<a id="l68_10_1"></a>
### 1. La griglia per dominio

Riporta le risposte giuste nella griglia, una per prova. I numeri fra parentesi sono i massimi. Per trovare il dominio di ogni domanda usa la tabella 68.8.

<a id="t-l68-07"></a>
**Tabella 68.7 · T-L68-07** · la griglia di correzione (da copiare sul quaderno)

| Dominio | Prova A: giuste | % | Prova B: giuste | % | Sbagliate e «sicuro» (A + B) |
| --- | --- | --- | --- | --- | --- |
| 1 · Infrastruttura e connettività | ___ (15) | | ___ (15) | | |
| 2 · Switching e accesso alla rete | ___ (15) | | ___ (15) | | |
| 3 · Routing IP | ___ (12) | | ___ (12) | | |
| 4 · Servizi di rete e sicurezza | ___ (12) | | ___ (12) | | |
| 5 · AI, operazioni e gestione | ___ (6) | | ___ (6) | | |
| **Totale** | ___ (60) | | ___ (60) | | |

<a id="t-l68-08"></a>
**Tabella 68.8 · T-L68-08** · dagli obiettivi alle domande e alle lezioni (il numero è la parte finale dell'ID)

| Obiettivo | Prova A | Prova B | Lezioni |
| --- | --- | --- | --- |
| **1.1** Interfacce e cavi | [25](#v-l68-25), [37](#v-l68-37), [55](#v-l68-55) | [73](#v-l68-73), [82](#v-l68-82), [96](#v-l68-96) | L09, L10, L26 |
| **1.2** Hypervisor, VM, container | [42](#v-l68-42) | [112](#v-l68-112) | L60 |
| **1.3** IPv4 e subnetting | [22](#v-l68-22), [28](#v-l68-28), [39](#v-l68-39) | [90](#v-l68-90), [95](#v-l68-95), [114](#v-l68-114) | L13–L17 |
| **1.4** IPv6 ed EUI-64 | [46](#v-l68-46), [59](#v-l68-59) | [67](#v-l68-67), [91](#v-l68-91) | L18, L19 |
| **1.5** Principi wireless | [20](#v-l68-20), [52](#v-l68-52) | [93](#v-l68-93), [104](#v-l68-104) | L49, L51 |
| **1.6** Connettività dei client | [11](#v-l68-11), [24](#v-l68-24) | [79](#v-l68-79), [86](#v-l68-86) | L23, L52 |
| **1.7** DHCPv4 | [17](#v-l68-17), [19](#v-l68-19) | [76](#v-l68-76), [118](#v-l68-118) | L43 |
| **2.1** Interfacce L2/L3, trunk, port-channel, SVI | [04](#v-l68-04), [30](#v-l68-30), [35](#v-l68-35), [43](#v-l68-43) | [61](#v-l68-61), [78](#v-l68-78), [99](#v-l68-99), [101](#v-l68-101) | L25, L26, L28, L32, L35, L36 |
| **2.2** Porte verso i dispositivi, PoE | [02](#v-l68-02), [15](#v-l68-15), [33](#v-l68-33) | [64](#v-l68-64), [72](#v-l68-72), [94](#v-l68-94) | L27, L29, L50 |
| **2.3** CDP e LLDP | [13](#v-l68-13) | [75](#v-l68-75) | L33 |
| **2.4** Diagnosi con `show`, ping, traceroute, catture | [12](#v-l68-12), [31](#v-l68-31), [38](#v-l68-38) | [74](#v-l68-74), [88](#v-l68-88), [97](#v-l68-97) | L20–L22, L26, L65 |
| **2.5** Rapid PVST+ | [08](#v-l68-08), [50](#v-l68-50), [56](#v-l68-56), [58](#v-l68-58) | [81](#v-l68-81), [83](#v-l68-83), [108](#v-l68-108), [110](#v-l68-110) | L30, L31 |
| **3.1** Tabella di routing | [03](#v-l68-03), [21](#v-l68-21), [40](#v-l68-40) | [84](#v-l68-84), [109](#v-l68-109), [119](#v-l68-119) | L34 |
| **3.2** Route statiche IPv4 e IPv6 | [18](#v-l68-18), [47](#v-l68-47), [51](#v-l68-51) | [66](#v-l68-66), [80](#v-l68-80), [107](#v-l68-107) | L37, L38 |
| **3.3** OSPFv2 e OSPFv3 | [01](#v-l68-01), [07](#v-l68-07), [16](#v-l68-16), [32](#v-l68-32) | [65](#v-l68-65), [70](#v-l68-70), [115](#v-l68-115), [117](#v-l68-117) | L39–L41 |
| **3.4** HSRP e VRRP | [29](#v-l68-29), [45](#v-l68-45) | [106](#v-l68-106), [120](#v-l68-120) | L42 |
| **4.1** Utenti locali e AAA | [05](#v-l68-05), [57](#v-l68-57) | [85](#v-l68-85), [111](#v-l68-111) | L25, L54 |
| **4.2** SCP e SFTP | [48](#v-l68-48) | [98](#v-l68-98) | L48 |
| **4.3** NAT e PAT | [06](#v-l68-06), [53](#v-l68-53) | [103](#v-l68-103), [105](#v-l68-105) | L45 |
| **4.4** Record DNS | [41](#v-l68-41), [60](#v-l68-60) | [89](#v-l68-89), [116](#v-l68-116) | L44 |
| **4.5** VPN IPsec | [54](#v-l68-54) | [71](#v-l68-71) | L59 |
| **4.6** ACL IPv4 | [09](#v-l68-09), [36](#v-l68-36) | [62](#v-l68-62), [69](#v-l68-69) | L55, L56 |
| **4.7** Sicurezza di livello 2 | [27](#v-l68-27), [44](#v-l68-44) | [68](#v-l68-68), [92](#v-l68-92) | L57, L58 |
| **5.1** AI agentica | [49](#v-l68-49) | [102](#v-l68-102) | L64 |
| **5.2** Prompt per l'AI generativa | [34](#v-l68-34) | [113](#v-l68-113) | L63 |
| **5.3** Approcci alla gestione | [14](#v-l68-14) | [63](#v-l68-63) | L61 |
| **5.4** SNMP | [26](#v-l68-26) | [100](#v-l68-100) | L47 |
| **5.5** Ansible | [10](#v-l68-10) | [87](#v-l68-87) | L62 |
| **5.6** Syslog | [23](#v-l68-23) | [77](#v-l68-77) | L46 |

<a id="l68_10_2"></a>
### 2. Leggere il risultato

**Guarda i domini prima del totale.** Il 70% fatto di cinque domini al 70% e il 70% fatto di quattro domini buoni e uno al 30% sono due situazioni diverse, e chiedono due piani diversi.

**Usa soglie di lavoro, non promozioni.** Le percentuali della tabella 68.9 le abbiamo scelte noi per decidere **che cosa studiare**. Non sono il punteggio dell'esame, che Cisco non pubblica, e non prevedono l'esito dell'esame vero.

<a id="t-l68-09"></a>
**Tabella 68.9 · T-L68-09** · che cosa fare, dominio per dominio

| Nel dominio hai… | Vuol dire che… | Che cosa fai |
| --- | --- | --- |
| meno del 60% | c'è un buco, non una distrazione | riprendi le lezioni del dominio dall'inizio, laboratori compresi; poi rifai le loro verifiche |
| fra il 60% e l'80% | le basi ci sono, alcuni argomenti no | rileggi solo i paragrafi indicati nelle soluzioni; rifai un laboratorio per argomento |
| più dell'80% | il dominio regge | ripassa le carte e controlla le risposte giuste ma incerte |

**Attento ai numeri piccoli.** Nel dominio 5 ci sono sei domande: **una** sola vale quasi 17 punti percentuali. Nei domini 1 e 2 una domanda vale quasi 7 punti. Passare da 10 a 11 su 15 fra la prova A e la B può essere un caso; passare da 7 a 12 è un miglioramento vero.

**Guarda l'ultima colonna.** Le risposte sbagliate date con sicurezza contano più della percentuale: un dominio all'80% con tre errori «sicuri» merita una rilettura.

<a id="q-l68-03"></a>
**Ferma e prova · Q-L68-03** · *scelta singola*

Nel dominio 5 hai 4 risposte giuste su 6 nella prova A e 5 su 6 nella prova B. Nel dominio 3 hai 6 su 12 e poi 7 su 12. Dove metti la prossima settimana di studio?

- **A.** Nel dominio 5, perché 4 su 6 è il numero più basso.
- **B.** Nel dominio 3.
- **C.** In parti uguali nei due domini.
- **D.** In nessuno dei due: sei migliorato in entrambi.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Conta la percentuale: 4 su 6 è il 67%, 6 su 12 è il 50%.
- **B.** Corretta: il dominio 3 resta sotto il 60% nelle due prove (50% e 58%), e all'esame pesa il doppio del dominio 5.
- **C.** Il dominio 5 è già all'83%: gli bastano le carte.
- **D.** Una domanda in più è un cambiamento troppo piccolo per dire che il problema è risolto.

Rileggi la tabella 68.9.

</details>

<a id="l68_10_3"></a>
### 3. Il piano di ripasso per dominio

Parti dal dominio con la percentuale più bassa. A parità, scegli quello che pesa di più. In ogni riga le lezioni sono nell'ordine in cui conviene riprenderle.

<a id="t-l68-10"></a>
**Tabella 68.10 · T-L68-10** · le lezioni da riprendere

| Dominio | Se hai sbagliato soprattutto… | Riprendi |
| --- | --- | --- |
| 1 | cavi, fibre, contatori | [L09](L09_rame.md#l09), [L10](L10_fibra_e_moduli.md#l10), [L26](L26_interfacce.md#l26) |
| 1 | subnetting | [L15](L15_subnetting_1.md#l15), [L16](L16_subnetting_2.md#l16), [L17](L17_subnetting_3.md#l17); poi 10 reti a caso al giorno, a mano |
| 1 | IPv6 ed EUI-64 | [L18](L18_ipv6.md#l18), [L19](L19_ipv6_prefissi.md#l19) |
| 1 | Wi-Fi | [L49](L49_wifi_radio.md#l49), [L51](L51_sicurezza_wifi.md#l51) |
| 1 | client e DHCP | [L23](L23_client.md#l23), [L43](L43_dhcpv4.md#l43), [L52](L52_client_non_connessi.md#l52) |
| 1 | virtualizzazione | [L60](L60_virtualizzazione.md#l60) |
| 2 | trunk, port-channel, SVI | [L28](L28_trunk.md#l28), [L32](L32_etherchannel.md#l32), [L36](L36_inter_vlan.md#l36) |
| 2 | porte verso i dispositivi | [L27](L27_vlan.md#l27), [L29](L29_bordo_rete.md#l29), [L50](L50_architetture_wireless.md#l50) |
| 2 | schema della rete, vicini | [L33](L33_cdp_lldp.md#l33) |
| 2 | `show`, ping, traceroute, catture | [L20](L20_arp.md#l20), [L21](L21_icmp_ping_traceroute.md#l21), [L22](L22_tcp_udp.md#l22), [L65](L65_troubleshooting.md#l65) |
| 2 | Spanning Tree | [L30](L30_stp.md#l30), [L31](L31_rapid_pvst.md#l31) |
| 3 | leggere la tabella di routing | [L34](L34_router_decide.md#l34) |
| 3 | route statiche | [L37](L37_statiche_ipv4.md#l37), [L38](L38_statiche_ipv6.md#l38) |
| 3 | OSPF | [L39](L39_ospf.md#l39), [L40](L40_ospf_reti.md#l40), [L41](L41_ospfv3.md#l41) |
| 3 | HSRP e VRRP | [L42](L42_hsrp_vrrp.md#l42) |
| 4 | accesso agli apparati, copie dei file | [L25](L25_configurazione_base_ssh.md#l25), [L54](L54_aaa.md#l54), [L48](L48_configurazioni_software.md#l48) |
| 4 | NAT e DNS | [L45](L45_nat.md#l45), [L44](L44_dns.md#l44) |
| 4 | VPN | [L59](L59_vpn_ipsec.md#l59) |
| 4 | ACL | [L55](L55_acl_standard.md#l55), [L56](L56_acl_estese.md#l56) |
| 4 | sicurezza delle porte | [L57](L57_port_security.md#l57), [L58](L58_snooping_dai.md#l58) |
| 5 | AI e prompt | [L63](L63_prompt_ai.md#l63), [L64](L64_ai_agentica.md#l64) |
| 5 | gestione, Ansible | [L61](L61_gestione_rete.md#l61), [L62](L62_ansible.md#l62) |
| 5 | SNMP e syslog | [L47](L47_snmp.md#l47), [L46](L46_syslog_ntp.md#l46) |

Una settimana di ripasso può essere così:

1. **Giorno 1:** correzione completa e quaderno degli errori.
2. **Giorni 2 e 3:** le risposte sbagliate e «sicure», con i paragrafi indicati nelle soluzioni.
3. **Giorni 4 e 5:** il dominio più debole: lezioni e **un laboratorio**. Le domande di configurazione non si imparano leggendo.
4. **Giorno 6:** rifai a libro chiuso tutte le domande sbagliate. Quelle che sbagli di nuovo vanno nelle carte.
5. **Giorno 7:** riposo, oppure solo le carte.

<a id="l68_10_4"></a>
### 4. Quando iscriversi

Nessun libro può dirti con certezza «sei pronto», e una buona prova qui non garantisce l'esame. Puoi però cercare segnali onesti:

- due prove fatte a distanza di giorni, nelle condizioni di 68.4, senza domini sotto il 60%;
- pochi errori dati con sicurezza;
- sai **spiegare** perché le alternative sbagliate sono sbagliate;
- configuri senza appunti un trunk, un port-channel, OSPF, un'ACL e un PAT, e li verifichi con `show`.

Se i segnali ci sono, scegli una data: avere un giorno sul calendario aiuta a studiare. Prima di pagare, rileggi sul sito ufficiale i punti segnati «da controllare» in 68.2. E se l'esame non va, non è un giudizio su di te: il rapporto mostra come sei andato per sezione, il quaderno degli errori è già pronto, e dopo i giorni d'attesa previsti si può riprovare.

---

<a id="l68_11"></a>
## 68.11 Spiegalo con parole tue

<a id="e-l68-01"></a>
**Spiegalo con parole tue · E-L68-01** · *risposta aperta*

Un amico ha fatto la prova A, ha ottenuto 45 su 60 e ti dice: «Il 75%: sono pronto, e la prova B non mi serve». Rispondigli in 5–7 righe.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- chiede il risultato **per dominio**, non solo il totale;
- chiede quante risposte erano sbagliate ma **sicure**, e quante giuste ma a caso;
- ricorda che il punteggio per passare non è pubblico e che la simulazione non prevede l'esame;
- propone un passo concreto: ripasso mirato, poi la prova B a distanza di giorni.

**Esempio:** «Il 75% è un buon inizio, ma dimmi com'è fatto. Se in routing hai 5 su 12, hai un buco in un dominio che vale un quinto dell'esame. E quante ne hai indovinate a caso? Nessuno sa qual è il punteggio per passare, perché Cisco non lo pubblica, e questa prova non è l'esame. Usala per quello che può dirti: ripassa i due domini più deboli per una settimana, rifai le domande sbagliate, poi affronta la prova B. Se il miglioramento resta anche lì, hai un segnale serio.»

</details>

---

<a id="l68_r2"></a>
## Riepilogo

- **Ufficiale:** esame 200-301 CCNA v2.0, **120 minuti**, cinque domini (25, 25, 20, 20, 10%), domande pratiche, a scelta multipla e a trascinamento. **Non pubblicato:** il punteggio per passare. **Da controllare:** numero di domande, possibilità di tornare indietro, punteggio parziale.
- **Leggere una domanda:** prima la richiesta, poi i vincoli, poi i dati; rispondi da solo; scarta ogni alternativa con un motivo.
- **La prova:** 60 domande (una scelta nostra) in 120 minuti, in una seduta, senza libro; controlli dell'orologio alle domande 15, 30 e 45; sicurezza annotata **prima** della correzione.
- **Dopo:** griglia per dominio; si comincia dalle risposte **sbagliate e sicure**; errori divisi in concetto, calcolo, lettura, tempo.
- **Soglie di lavoro** (nostre): sotto il 60% si riprendono le lezioni, fra 60 e 80% i paragrafi, sopra l'80% le carte. Nessuna soglia prevede l'esito dell'esame.

---

<a id="l68_k"></a>
## 68.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L68-01 | Quanto dura l'esame 200-301 CCNA v2.0? | 120 minuti |
| K-L68-02 | I cinque domini e i loro pesi? | Infrastruttura e connettività 25%; switching e accesso 25%; routing IP 20%; servizi e sicurezza 20%; AI, operazioni e gestione 10% |
| K-L68-03 | Qual è il punteggio per passare? | Cisco non lo pubblica, e può cambiare da un esame all'altro |
| K-L68-04 | Da dove si comincia a leggere una domanda? | Dalla richiesta finale, poi dai vincoli |
| K-L68-05 | Quando un'alternativa è davvero scartata? | Quando sai dire perché è sbagliata |
| K-L68-06 | Quale errore si ripassa per primo? | Quello dato con sicurezza: rivela un'idea sbagliata |
| K-L68-07 | I quattro tipi di errore del quaderno? | Concetto, calcolo, lettura, tempo |
| K-L68-08 | Che cosa vuol dire *most likely*? | La causa più probabile: quella che spiega tutti gli indizi |
| K-L68-09 | In un riordino, quale domanda ti fai per ogni passo? | «Che cosa deve essere già successo?» |
| K-L68-10 | Perché non fare la prova B il giorno dopo la A? | Misurerebbe il ricordo delle soluzioni, non ciò che sai |

---

<a id="l68_f"></a>
## Fonti della lezione

- Cisco, *Implementing and Administering Cisco Solutions (200-301 CCNA) v2.0, Exam Topics*, 2026: durata, descrizione, domini, pesi e i 29 obiettivi.
- Cisco, pagina della certificazione CCNA, `https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html`, consultata il 20/12/2026: date della v1.1 e della v2.0, formati delle domande, lingue, prezzo, requisiti, iscrizione.
- Cisco, *Exam, Testing, and Certification Policies*, `https://www.cisco.com/site/us/en/learn/training-certifications/exams/policies.html`, consultata il 20/12/2026: punteggi non pubblicati, rapporto per sezione, attesa di cinque giorni, documenti d'identità.
- Cisco, *Interface and Hardware Component Configuration Guide, Cisco IOS XE Fuji 16.9.x*, «Configuring Virtual Interfaces»: le sottointerfacce seguono lo stato della porta fisica, <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/configuration/xe-16-9/ir-xe-16-9-book/ir-cfg-vir-if-xe.html>.
- Cisco, *Troubleshoot Cisco Catalyst Switches to NIC Compatibility Issues* (documento 17053): velocità fissate diverse, nessun collegamento, <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/17053-46.html>.
- Cisco, *FAQ on Cisco Aironet Wireless Security* (documento 68583): l'SSID nascosto resta leggibile in altri frame, <https://www.cisco.com/c/en/us/support/docs/wireless-mobility/wlan-security/68583-FAQ-Wireless-Security.html>.
- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, «Default Passive Interfaces»: OSPF sulle interfacce passive, <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_iri-default-passive-interface.html>.
- I contenuti tecnici delle domande vengono dalle lezioni indicate in ogni soluzione; le fonti (RFC, standard, guide Cisco) sono elencate in fondo a ciascuna di esse.

**Prezzi, date, lingue e regole possono cambiare:** ricontrollali sul sito ufficiale prima di iscriverti.

*Casi inventati:* tutte le organizzazioni, le persone, gli indirizzi, i MAC e gli output delle due prove sono di fantasia. Gli indirizzi pubblici appartengono ai blocchi riservati alla documentazione; le password sono esempi e non vanno usate altrove. Gli output di `show` e i messaggi di IOS sono ricostruiti sul formato di IOS e IOS XE e abbreviati: su un apparato vero, parole dei messaggi, lettere di stato, colonne e spazi possono cambiare con la versione. Le domande sono originali: nessuna è tratta da esami reali o da raccolte di altri.

---

[← Lezione 67 · Documentazione e vita della rete](L67_documentazione.md) · [Indice](../README.md#indice) · [Lezione 69 · OSPF multi-area →](L69_ospf_multiarea.md)
