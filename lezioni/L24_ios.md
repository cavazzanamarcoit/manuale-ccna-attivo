<a id="l24"></a>
# Lezione 24 · Primo incontro con Cisco IOS

*Parte IV · Le mani sugli apparati*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 24.5. |
| **Ti serve** | Quaderno e Packet Tracer (dal paragrafo 24.3 in poi tienilo aperto: ogni comando di questa lezione si prova). |
| **Prima di questa lezione** | [L02 Il tuo laboratorio](L02_il_tuo_laboratorio.md) (Packet Tracer, il terminale) e [L08 Dispositivi e topologie](L08_dispositivi_e_topologie.md) (che mestiere fa uno switch). Utile anche [12.7 in L12](L12_switch.md#l12_7), dove hai scritto il tuo primo comando su uno switch. |
| **Esame CCNA v2.0** | Base per tutta la Parte IV e per l'obiettivo 2.4: entrare in un apparato, muoversi fra le modalità, usare i comandi `show` e salvare la configurazione. All'esame ci sono simulazioni in cui scrivi comandi veri. |

**Alla fine di questa lezione saprai:**

1. collegarti a uno switch Cisco dalla **console**, con il cavo giusto e le impostazioni del terminale **9600 8N1**;
2. riconoscere la **modalità** dal prompt e muoverti fra le modalità con `enable`, `configure terminal`, `exit`, `end` e `disable`;
3. farti aiutare dalla riga di comando: il **punto di domanda**, il tasto **Tab**, le **abbreviazioni**, i **messaggi di errore**;
4. distinguere la **running-config** dalla **startup-config**, salvare, annullare un comando e riportare lo switch allo stato di fabbrica;
5. leggere le prime informazioni di un apparato con `show version` e `show running-config`.

---

<a id="l24_1"></a>
## 24.1 Il problema di oggi: arriva il primo switch Cisco

Lunedì mattina, sul bancone dell'ufficio, c'è una scatola nuova. Dentro c'è uno **switch Cisco Catalyst a 24 porte**, con l'alimentazione PoE per le telecamere che Marta sogna da tempo (L09). È il primo apparato **gestito** dell'officina: a differenza dello switch da 8 porte di L12, questo si configura, si controlla e si protegge. Marta l'ha comprato perché il piano di indirizzi di L17 non resti sulla carta.

Il tecnico lo appoggia su un tavolino accanto all'armadio: sarà il **banco di prova**. La rete vecchia, quella piatta `192.168.10.0/24` con la scatoletta del provider, continua a funzionare come sempre; nessun PC verrà spostato sulla rete nuova finché non sarà pronta e collaudata. Poi il tecnico fa una cosa che non aveva mai fatto: ti allunga un cavetto azzurro e ti cede la sedia.

> «Da oggi la tastiera la tieni tu. Io guardo e ti fermo se stai per combinare un guaio.»

Marta osserva lo switch con sospetto: niente schermo, niente tasti, solo file di prese e qualche lucina.

> «Ma come si parla con una scatola senza schermo? E se sbagli un comando, si rompe?»

Alla fine di questa lezione saprai rispondere a tutte e due le domande, e lo switch avrà il suo nome: **`SW1-UFFICIO`**.

<a id="l24_p"></a>
### Prova a indovinare

<a id="p-l24-01"></a>
**Prova a indovinare · P-L24-01** · *previsione*

Lo switch è nuovo, appena acceso, mai configurato. Come ti colleghi la prima volta per configurarlo?

- **A.** Apri il browser e scrivi `192.168.10.226`, l'indirizzo che avrà nella rete di gestione.
- **B.** Con un cavo console fra il PC e la porta CONSOLE dello switch, e un programma di terminale.
- **C.** Con SSH dal PC di Marta, attraverso la rete dell'ufficio.
- **D.** Lo colleghi alla scatoletta del provider, che lo configura da sola.

<a id="p-l24-02"></a>
**Prova a indovinare · P-L24-02** · *previsione*

Dai allo switch un nome nuovo e lo vedi comparire subito sullo schermo. Un'ora dopo salta la corrente. Quando lo switch si riaccende, che nome ha?

- **A.** Il nome nuovo: lo switch registra ogni comando appena lo scrivi.
- **B.** Dipende: lo switch, all'avvio, chiede se vuoi recuperare le modifiche.
- **C.** Il nome di fabbrica, se nel frattempo non hai salvato.
- **D.** Nessun nome: dopo un'interruzione di corrente la configurazione va sempre persa, anche quella salvata.

Le risposte arriveranno nei paragrafi 24.3 e 24.6.

<a id="l24_r"></a>
### Cosa ti serve già sapere

<a id="r-l24-01"></a>
**Controllo lampo · R-L24-01**

Che mestiere fa uno switch, e a quale livello lavora?

<details>
<summary>Riscontro</summary>

Collega i dispositivi di una **rete locale** e consegna ogni frame alla porta giusta; lavora al **livello 2**, con i MAC. Rileggi [8.2 in L08](L08_dispositivi_e_topologie.md#l08_2).

</details>

<a id="r-l24-02"></a>
**Controllo lampo · R-L24-02**

Che cos'è un terminale (o riga di comando)?

<details>
<summary>Riscontro</summary>

Una finestra in cui scrivi **comandi testuali** e il sistema ti risponde con del testo, senza icone né menu. Rileggi [2.3 in L02](L02_il_tuo_laboratorio.md#l02_3).

</details>

<a id="r-l24-03"></a>
**Controllo lampo · R-L24-03**

In L12, nella scheda CLI dello switch di Packet Tracer, hai scritto un comando che cominciava con `show`. Quale, e che cosa mostrava?

<details>
<summary>Riscontro</summary>

`show mac address-table`: la **tabella MAC**, cioè quale MAC lo switch ha imparato su quale porta. Rileggi [12.7 in L12](L12_switch.md#l12_7).

</details>

---

<a id="l24_2"></a>
## 24.2 IOS, e com'è fatto lo switch

Uno switch gestito è un piccolo computer specializzato: ha un processore, della memoria e un **sistema operativo**. Sugli apparati Cisco il sistema si chiama **IOS** (*Internetwork Operating System*). Gli apparati più recenti, come lo switch dell'officina e il router che arriverà in L34, usano **IOS XE**: dentro è costruito diversamente (gira sopra un nucleo Linux), ma la riga di comando è quasi identica. Quello che impari qui vale per tutti e due; quando c'è una differenza importante, te la segnalo.

Lo switch ha tre cose che ti interessano subito. Le prime due sono sul davanti; la presa CONSOLE, secondo il modello, è davanti o sul retro:

- le **porte** RJ-45 numerate, per i cavi in rame di L09;
- alcune porte **uplink**, alloggiamenti vuoti per i moduli SFP di L10, per collegare altri switch anche in fibra;
- una presa marcata **CONSOLE**: non porta traffico di rete, serve solo a parlare con lo switch.

**I nomi delle porte.** In IOS ogni porta ha un nome fatto di **tipo** e **numeri**. Lo switch vero dell'officina ha 24 porte Gigabit, che si chiamano `GigabitEthernet1/0/1` … `GigabitEthernet1/0/24` (switch 1, modulo 0, porta 1…24). Nei laboratori userai il **2960** di Packet Tracer, che ha 24 porte `FastEthernet0/1` … `FastEthernet0/24` e due porte `GigabitEthernet0/1` e `GigabitEthernet0/2`. Il nome dice la velocità massima, come hai visto in L06: FastEthernet arriva a 100 Mbit/s, GigabitEthernet a 1 Gbit/s. In questa parte del libro, negli esempi, uso i nomi del 2960 di Packet Tracer, così puoi rifare tutto: sullo switch vero cambierebbe solo il nome della porta.

**Le memorie.** Per capire il salvataggio (24.6) ti servono quattro memorie, ognuna con il suo compito.

<a id="t-l24-01"></a>
**Tabella 24.1 · T-L24-01** · le memorie di un apparato Cisco

| Memoria | Che cosa contiene | Quando la corrente va via |
| --- | --- | --- |
| **ROM** | il programmino di avvio e di diagnosi | resta (non si cancella) |
| **Flash** | il **file di IOS** (il sistema operativo) e altri file | resta |
| **NVRAM** | la **startup-config**, la configurazione salvata | resta |
| **RAM** | la **running-config**, la configurazione in uso; le tabelle MAC e ARP | **si perde** |

All'accensione succede questo: la ROM fa i controlli e avvia il caricamento, IOS viene copiato dalla flash nella RAM e parte, poi IOS legge la startup-config dalla NVRAM e la copia nella RAM, dove diventa la running-config. Da quel momento lo switch lavora con quella.

> **Sotto il cofano · La NVRAM degli apparati moderni.** Non sempre la NVRAM è un chip a parte: per gli switch Catalyst 9300, per esempio, una guida Cisco la descrive come una sezione della memoria flash. Il nome che vedi in IOS resta `nvram:`. Per te non cambia niente: i comandi e il comportamento sono gli stessi.

<a id="q-l24-01"></a>
**Ferma e prova · Q-L24-01** · *scelta singola*

In quale memoria si trova la configurazione che lo switch sta usando **in questo momento**?

- **A.** Flash
- **B.** NVRAM
- **C.** RAM
- **D.** ROM

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Nella flash c'è il sistema operativo, non la configurazione in uso.
- **B.** Nella NVRAM c'è la configurazione **salvata**, che viene letta all'avvio: può essere diversa da quella in uso.
- **C.** Giusto: è la running-config, in RAM.
- **D.** La ROM contiene solo il programma di avvio.

</details>

---

<a id="l24_3"></a>
## 24.3 La console: il primo collegamento

Uno switch nuovo non ha un indirizzo IP, non ha utenti, non ha nessun servizio acceso per entrare dalla rete. Per parlargli serve una strada che non dipenda dalla rete: la **console**.

Ecco la risposta a **P-L24-01**: è la **B**. Ti colleghi con un **cavo console** fra il tuo computer e la presa CONSOLE dello switch, e apri un **programma di terminale**. L'indirizzo `192.168.10.226` (**A**) lo darai tu allo switch nella prossima lezione: oggi non esiste ancora. Anche SSH (**C**) va configurato prima di poterlo usare, e richiede un indirizzo (L25). La scatoletta del provider (**D**) non sa nulla dello switch e non lo configura.

**Il cavo.** Il cavo console classico è azzurro, con un connettore RJ-45 da un lato e, dall'altro, un connettore **DB-9** per la porta **seriale** (una porta che manda i bit in fila, uno alla volta). I computer di oggi non hanno più la porta seriale, quindi si aggiunge un piccolo **adattatore USB–seriale**. Molti apparati recenti hanno anche una presa console **USB** (mini-USB o USB-C): basta un cavo USB e, a volte, un *driver* (il programma che insegna al computer a usare quella presa). Attenzione: anche se il connettore è un RJ-45, la porta CONSOLE **non** è una porta di rete; collegarci un cavo di rete normale non serve a niente.

**Il programma.** Su Windows si usano programmi come PuTTY o Tera Term: si sceglie il collegamento **Serial** e si indica il nome della porta, per esempio `COM3` (lo trovi in *Gestione dispositivi*, alla voce *Porte (COM e LPT)*, dopo aver collegato l'adattatore). Su macOS e Linux si può usare il comando `screen` seguito dal nome della porta seriale e dalla velocità, per esempio `screen /dev/ttyUSB0 9600` su Linux; il nome della porta cambia da computer a computer. In Packet Tracer c'è un terminale già pronto nel PC.

**Le impostazioni.** La console di un apparato Cisco parla a **9600 bit/s**, con **8** bit di dati, **nessuna** parità, **1** bit di stop e **nessun** controllo di flusso. Si abbrevia in **9600 8N1**. Se sbagli la velocità vedi caratteri senza senso, oppure niente.

<a id="f-l24-01"></a>
**Figura 24.1**

![Un portatile è collegato alla presa CONSOLE di uno switch con un cavo console azzurro e un adattatore USB–seriale. Il programma di terminale è impostato a 9600 bit al secondo, 8 bit di dati, nessuna parità, 1 bit di stop, nessun controllo di flusso.](../figure/L24/F-L24-01.svg)

Il portatile e lo switch collegati dalla console: cavo azzurro, adattatore USB–seriale, programma di terminale impostato a 9600 8N1. Su molti modelli la presa CONSOLE RJ-45 è sul retro.

**La prima accensione.** Lo switch non ha un tasto di accensione: si accende quando lo colleghi alla corrente. Uno switch IOS XE ci mette qualche minuto; nel terminale scorrono molte righe di avvio. Su un apparato senza configurazione salvata, alla fine compare una domanda:

```
         --- System Configuration Dialog ---

Would you like to enter the initial configuration dialog? [yes/no]: no

Press RETURN to get started!
```

È una procedura guidata a domande. Rispondi **`no`**: imparerai a configurare a mano, che è ciò che serve davvero e che chiede l'esame. Premi Invio e compare il prompt:

```
Switch>
```

`Switch` è il nome di fabbrica. Il segno `>` dice in quale modalità sei: lo vedi nel prossimo paragrafo.

(Su uno switch vero le domande possono essere di più. Se compare `Would you like to terminate autoinstall? [yes]:`, premi Invio. Dalla versione 17.7 di IOS XE, anche rispondendo `no`, lo switch ti fa scegliere subito una password di *enable*: annotala, ti servirà al prossimo paragrafo. Lo switch dell'officina ha una versione precedente, e lo switch di Packet Tracer di solito parte senza farti domande.)

> **Nel mondo reale · Perché la console conta anche dopo.** Quando lo switch avrà un indirizzo e SSH (L25), entrerai quasi sempre dalla rete. Ma la console resta la strada **fuori banda** (*out-of-band*): funziona anche se la rete è guasta o se un comando sbagliato ti ha chiuso fuori. Nelle aziende grandi le console di molti apparati arrivano a un *server di console*, raggiungibile da una rete separata, proprio per questo.

<a id="q-l24-02"></a>
**Ferma e prova · Q-L24-02** · *scelta multipla (più risposte giuste)*

Quali affermazioni sulla console sono vere? Seleziona tutte le risposte corrette.

- **A.** Funziona anche se lo switch non ha nessun indirizzo IP.
- **B.** Le impostazioni tipiche del terminale sono 9600 bit/s, 8 bit di dati, nessuna parità, 1 bit di stop.
- **C.** Si usa un normale cavo di rete collegato a una porta qualsiasi, per esempio `FastEthernet0/1`.
- **D.** È la strada di emergenza se un errore ti chiude fuori dall'accesso via rete.
- **E.** È il modo normale per gestire lo switch da casa.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D.**

- **A.** Corretta: la console non usa la rete.
- **B.** Corretta: è il famoso 9600 8N1.
- **C.** Serve il cavo console nella presa CONSOLE; una porta di rete non è una console e, collegandoci un cavo, non si apre nessuna riga di comando.
- **D.** Corretta: è l'accesso fuori banda.
- **E.** La console richiede di essere fisicamente accanto all'apparato (o un server di console); da casa si usa SSH, attraverso la rete e con un collegamento protetto (la VPN, L59).

</details>

---

<a id="l24_4"></a>
## 24.4 Le modalità e il prompt

IOS non ti lascia fare tutto da subito. Funziona come un edificio con stanze sempre più riservate: dall'ingresso guardi soltanto; per cambiare qualcosa devi entrare in stanze precise. Ogni stanza è una **modalità**, e il **prompt** ti dice sempre dove sei.

<a id="t-l24-02"></a>
**Tabella 24.2 · T-L24-02** · le modalità principali

| Modalità | Prompt | Come ci entri | Che cosa ci fai |
| --- | --- | --- | --- |
| **EXEC utente** (*user EXEC*) | `Switch>` | è la prima che trovi | guardi poche informazioni; non cambi nulla |
| **EXEC privilegiata** (*privileged EXEC*) | `Switch#` | `enable` | tutti i comandi `show`, salvi, riavvii, copi file |
| **Configurazione globale** (*global configuration*) | `Switch(config)#` | `configure terminal` | comandi che valgono per tutto lo switch, come il nome |
| **Configurazione di interfaccia** | `Switch(config-if)#` | `interface FastEthernet0/1` | impostazioni di una porta |
| **Configurazione di linea** | `Switch(config-line)#` | `line console 0` | impostazioni della console o degli accessi remoti (L25) |

Per uscire:

- `exit` ti fa salire **di un livello** (da `(config-if)#` a `(config)#`, da `(config)#` a `#`);
- `end`, oppure **Ctrl+Z**, ti riporta **direttamente** alla EXEC privilegiata da qualunque modalità di configurazione;
- `disable` ti riporta da `#` a `>`;
- `exit` (o `logout`) in una modalità EXEC chiude la sessione.

> **Come si leggono gli esempi.** Nelle righe che cominciano con un prompt, tu scrivi **solo la parte dopo** il prompt: di `Switch>enable` scrivi `enable`, perché `Switch>` lo mette già lo switch. Poi premi **Invio**: senza Invio non succede niente. Le righe senza prompt sono risposte dello switch. Maiuscole e minuscole nei comandi non contano (contano invece nelle password). Il mouse non sposta il cursore: per correggere usa le frecce e il tasto Backspace, e Ctrl+U per cancellare dal cursore fino all'inizio della riga (tutta la riga, se il cursore è in fondo).

Ecco un giro completo.

```
Switch>enable
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#interface FastEthernet0/1
Switch(config-if)#exit
Switch(config)#line console 0
Switch(config-line)#end
Switch#
%SYS-5-CONFIG_I: Configured from console by console
Switch#disable
Switch>
```

Due cose da notare. Il messaggio `%SYS-5-CONFIG_I` è un **messaggio di log**: lo switch annota che qualcuno, dalla console, è passato dalla configurazione. Di questi messaggi ne vedrai molti; li imparerai a leggere in L46. E nessun comando qui sopra ha cambiato niente: hai solo attraversato le stanze.

<a id="f-l24-02"></a>
**Figura 24.2**

![Mappa delle modalità di IOS. Dalla EXEC utente si passa con enable alla EXEC privilegiata, con configure terminal alla configurazione globale, e da lì con interface o line alle configurazioni di interfaccia e di linea. Exit sale di un livello, disable torna alla EXEC utente, end o Ctrl+Z riportano direttamente alla EXEC privilegiata.](../figure/L24/F-L24-02.svg)

Le modalità di IOS come stanze sempre più riservate: i comandi sulle frecce ti fanno entrare e uscire, il prompt ti dice dove sei.

**Comandi EXEC dalla configurazione: `do`.** I comandi `show` vivono nelle modalità EXEC. Se sei in configurazione e li scrivi, IOS non li capisce:

```
Switch(config)#show running-config
               ^
% Invalid input detected at '^' marker.
```

Puoi uscire con `end` e ripetere, oppure mettere davanti **`do`**: `do show running-config` esegue il comando EXEC senza lasciare la configurazione.

> **Errore tipico · Scrivere il comando nella stanza sbagliata.** Il messaggio `% Invalid input detected` spaventa, ma nove volte su dieci vuol dire solo «questo comando non esiste **qui**». Prima di pensare a un errore di battitura, guarda il prompt: sei nella modalità giusta?

<a id="q-l24-03"></a>
**Ferma e prova · Q-L24-03** · *scelta singola*

Il prompt è `Switch(config-if)#`. Scrivi `end`. Dove ti trovi?

- **A.** `Switch#`
- **B.** `Switch(config)#`
- **C.** `Switch>`
- **D.** La sessione si chiude.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: `end` (o Ctrl+Z) riporta sempre alla EXEC privilegiata.
- **B.** Ci arriveresti con `exit`, che sale di un solo livello.
- **C.** Per arrivare a `>` serve poi `disable`.
- **D.** La sessione si chiude con `exit` o `logout` in una modalità EXEC.

</details>

---

<a id="l24_5"></a>
## 24.5 Farsi aiutare: punto di domanda, Tab, abbreviazioni, errori

Nessuno ricorda tutti i comandi di IOS. Chi lavora con gli apparati usa di continuo l'aiuto incorporato, e anche tu dovresti farlo, fin da subito.

**Il punto di domanda.** Funziona in tre modi.

- `?` da solo: l'elenco dei comandi disponibili **in questa modalità**, ciascuno con una breve descrizione.
- `sh?` (lettere **attaccate** al punto di domanda): le parole che cominciano con quelle lettere. Utile quando ricordi solo l'inizio.
- `show ?` (parola, **spazio**, punto di domanda): che cosa può venire **dopo**. Se nell'elenco compare `<cr>` (*carriage return*, il tasto Invio), il comando può anche finire lì.

Il punto di domanda non vuole Invio: l'elenco compare appena lo scrivi. Subito dopo IOS ti **riscrive la riga com'era**, senza il punto di domanda, e puoi continuare da lì. Se invece vuoi scrivere un altro comando, prima cancella quello che è rimasto.

**Il tasto Tab.** Scrivi l'inizio di una parola e premi Tab: IOS la completa, se l'inizio basta a riconoscerla. `conf` + Tab diventa `configure`.

**Le abbreviazioni.** Non serve nemmeno completare: IOS accetta qualunque inizio di parola che non sia ambiguo. `en` vale `enable`, `conf t` vale `configure terminal`, `sh run` vale `show running-config`, `int fa0/1` vale `interface FastEthernet0/1`. Nel libro scrivo i comandi per intero, perché si leggano bene; tu, alla tastiera, abbrevia pure.

**La storia dei comandi.** La freccia **su** (o Ctrl+P) richiama i comandi precedenti, la freccia **giù** (o Ctrl+N) quelli successivi. Ti risparmia di riscrivere un comando lungo per cambiarne una lettera.

**Le pagine.** Quando un output è più lungo dello schermo, si ferma con `--More--`. **Spazio** mostra la pagina successiva, **Invio** una riga sola, qualunque altro tasto interrompe.

**I messaggi di errore.** Sono pochi, e ognuno ti dice una cosa precisa.

<a id="t-l24-03"></a>
**Tabella 24.3 · T-L24-03** · i messaggi di errore della riga di comando

| Messaggio | Che cosa vuol dire | Che cosa fai |
| --- | --- | --- |
| `% Invalid input detected at '^' marker.` | IOS non capisce il comando dal punto segnato con `^` | controlla la modalità e l'ortografia |
| `% Incomplete command.` | il comando è giusto ma manca un pezzo | ripeti il comando con ` ?` alla fine |
| `% Ambiguous command: "co"` | l'abbreviazione vale per più comandi | aggiungi qualche lettera |
| `Translating "sow"...domain server (255.255.255.255)` | in una modalità EXEC hai scritto una parola che non è un comando: IOS pensa che sia il nome di un computer a cui collegarti e prova a cercarlo | aspetta qualche secondo; puoi provare a interrompere con **Ctrl+Shift+6**, ma non sempre funziona |

Quest'ultimo è il più fastidioso: quando IOS prende un tuo errore di battitura per il nome di un computer, il terminale si blocca per qualche secondo, mentre lo switch chiede invano a un server DNS che non esiste. L'attesa si evita con un comando di configurazione globale che userai su tutti gli apparati del libro:

```
Switch(config)#no ip domain-lookup
```

Il prefisso **`no`** davanti a un comando lo disattiva o lo cancella: qui spegne la ricerca dei nomi, e dopo un errore di battitura il messaggio arriva subito, senza attesa. (Sulle versioni recenti di IOS XE il comando si scrive anche `no ip domain lookup`, con lo spazio.) È una regola generale di IOS, e la ritroverai fra poco.

<a id="es-l24-01"></a>
**Esempio svolto · ES-L24-01** · trovare un comando che non conosci

Vuoi sapere quale versione di IOS gira sullo switch, ma non ricordi il comando. Sai solo che per guardare si usa `show`.

1. Nella EXEC privilegiata scrivi `show ?`. Compare un elenco lungo, con `--More--`. Scorri con lo spazio.
2. Fra le righe trovi `version  System hardware and software status`. È quello che cerchi.
3. Scrivi `show version` (o `sh ver`) e premi Invio.

Ecco un estratto dell'output nel 2960 di Packet Tracer (le righe esatte cambiano con la versione del programma):

```
Switch#show version
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2013 by Cisco Systems, Inc.
…
Switch uptime is 12 minutes
System returned to ROM by power-on
System image file is "flash:c2960-lanbasek9-mz.150-2.SE4.bin"
…
24 FastEthernet interfaces
2 Gigabit Ethernet interfaces
…
Model number                    : WS-C2960-24TT-L
…
Configuration register is 0xF
```

Da qui leggi: la **versione** del sistema (15.0), da quanto tempo lo switch è acceso (*uptime*), il **file di IOS** nella flash, quante **porte** ha e il **modello**. Lo switch vero dell'officina, al posto della prima riga, mostra `Cisco IOS XE Software` e una versione 17. Il *configuration register* è un numero che decide alcune cose dell'avvio; per ora basta sapere che esiste.

**Il ragionamento in breve:** quando non sai il comando, parti dalla parola che conosci e chiedi a IOS che cosa può venire dopo, con `?`.

<a id="q-l24-04"></a>
**Ferma e prova · Q-L24-04** · *scelta singola*

Nella EXEC privilegiata scrivi `copy running-config` e premi Invio. Lo switch risponde `% Incomplete command.`. Che cosa fai?

- **A.** Riavvii lo switch: il comando ha lasciato la memoria in uno stato incompleto.
- **B.** Scrivi `no copy running-config` per annullarlo.
- **C.** Entri in configurazione globale e ripeti il comando lì.
- **D.** Scrivi `copy running-config ?` per vedere che cosa deve venire dopo.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Non è successo niente: il comando è stato rifiutato prima di fare qualcosa.
- **B.** Non c'è niente da annullare, e `no` si usa con i comandi di configurazione.
- **C.** `copy` è un comando EXEC; in configurazione otterresti `% Invalid input`.
- **D.** Giusto: il comando è giusto ma manca la destinazione; il punto di domanda dopo uno spazio te la suggerisce.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a disegnare a memoria la mappa delle modalità con i comandi sulle frecce, e a dire che cosa cambia fra `sh?` e `sh ?`.

---

<a id="l24_6"></a>
## 24.6 Running-config e startup-config

Ora puoi dare allo switch il suo nome. In configurazione globale:

```
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname SW1-UFFICIO
SW1-UFFICIO(config)#
```

Il prompt cambia **subito**: in IOS ogni comando di configurazione ha effetto nel momento in cui premi Invio. Non c'è un tasto «Applica». Il comando è finito nella **running-config**, la configurazione in uso, in RAM.

Ma la RAM si svuota quando va via la corrente. Per conservare la configurazione bisogna copiarla nella **startup-config**, in NVRAM, quella che lo switch legge all'avvio. Il comando è:

```
SW1-UFFICIO#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

Alla domanda `Destination filename [startup-config]?` basta premere Invio: il nome fra parentesi quadre è la risposta proposta. Troverai spesso anche il comando più vecchio **`write memory`** (abbreviato `wr`), che fa lo stesso lavoro: funziona ancora quasi ovunque.

Ecco la risposta a **P-L24-02**: è la **C**. Se non hai copiato la running-config nella startup-config, alla riaccensione lo switch legge la configurazione salvata, che non contiene il nome nuovo, e torna a chiamarsi `Switch`. IOS **non** registra da solo ogni comando nella memoria permanente (**A**), e all'avvio **non** chiede niente sulle modifiche perse (**B**): semplicemente non le ha. Quello che hai salvato, invece, resta (**D**): la NVRAM non si cancella senza corrente.

<a id="f-l24-03"></a>
**Figura 24.3**

![Ogni comando modifica la running-config, nella RAM. Il comando copy running-config startup-config la copia nella startup-config, nella NVRAM. Se la corrente va via la RAM si cancella; all'accensione lo switch ricarica nella RAM la startup-config. Ciò che non è stato salvato si perde.](../figure/L24/F-L24-03.svg)

La running-config è la lavagna su cui lo switch lavora; la startup-config è il quaderno che conserva. `copy running-config startup-config` ricopia la lavagna sul quaderno; all'accensione il quaderno viene ricopiato sulla lavagna. Qui lo switch era già stato salvato una volta con il nome di fabbrica, quindi sul quaderno c'è `hostname Switch`. Su uno switch mai salvato il quaderno sarebbe vuoto (`startup-config is not present`), ma il risultato sarebbe lo stesso: alla riaccensione il nome è `Switch`.

**Guardare le due configurazioni.**

- `show running-config` mostra la configurazione in uso.
- `show startup-config` mostra quella salvata. Su uno switch mai salvato risponde `startup-config is not present`.

Ecco l'inizio e la fine della running-config del 2960 di Packet Tracer, dopo il comando `hostname` (le righe con `…` sono state tolte):

```
SW1-UFFICIO#show running-config
Building configuration...

Current configuration : 1084 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname SW1-UFFICIO
!
…
interface FastEthernet0/1
!
interface FastEthernet0/2
!
…
interface GigabitEthernet0/2
!
interface Vlan1
 no ip address
 shutdown
!
…
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
end
```

Come si legge: ogni riga è un **comando**, scritto come lo scriveresti tu; i punti esclamativi `!` sono solo separatori; le righe rientrate appartengono al blocco sopra di loro (per esempio, `login` appartiene a `line vty 0 4`). La configurazione mostra **solo** ciò che è diverso dai valori predefiniti, più qualche riga che IOS mostra sempre. Il numero di byte cambia da apparato ad apparato. Le righe `line con 0` e `line vty …` sono gli ingressi della console e degli accessi remoti: li proteggerai in L25.

**Annullare un comando.** Basta il prefisso `no`: `no hostname` riporta il nome a `Switch`. Vale quasi sempre: per togliere un comando, si scrive lo stesso comando preceduto da `no`.

**Riavviare.** Il comando `reload` riavvia lo switch. Se la running-config è diversa da quella salvata, IOS ti avverte:

```
SW1-UFFICIO#reload
System configuration has been modified. Save? [yes/no]:no
Proceed with reload? [confirm]
```

Alla prima domanda si risponde scrivendo `yes` o `no` e premendo Invio: con `no` scarti le modifiche non salvate. `[confirm]` vuol dire invece che basta premere Invio per procedere. Se non ci sono modifiche da salvare, la domanda `Save?` non compare. Questo ti dà una **rete di sicurezza**: se in laboratorio hai fatto un pasticcio e non hai ancora salvato, un riavvio senza salvare ti riporta all'ultima configurazione buona. Sugli apparati in produzione, però, un riavvio interrompe il servizio: si fa solo quando è previsto.

**Ripartire da zero.** Per riportare lo switch allo stato di fabbrica si cancella la configurazione salvata e si riavvia:

```
SW1-UFFICIO#erase startup-config
Erasing the nvram filesystem will remove all configuration files! Continue? [confirm]
[OK]
Erase of nvram: complete
%SYS-7-NV_BLOCK_INIT: Initialized the geometry of nvram
SW1-UFFICIO#reload
System configuration has been modified. Save? [yes/no]:no
Proceed with reload? [confirm]
```

Fai attenzione alla domanda del `reload`, se compare: se rispondi `yes`, IOS **ricopia** la running-config nella NVRAM appena cancellata e lo switch si riaccende esattamente come prima. (Sugli switch le VLAN, che vedrai in L27, sono salvate in un file a parte e si cancellano a parte.)

> **Errore tipico · «Ho cancellato tutto, ma al riavvio c'è ancora».** È quasi sempre il `yes` dato alla domanda `Save?` dopo `erase startup-config`. Dopo aver cancellato, al `reload` la risposta giusta è **no**.

<a id="q-l24-05"></a>
**Ferma e prova · Q-L24-05** · *scelta singola*

Hai configurato lo switch per un'ora e non hai mai salvato. Scrivi `reload` e alla domanda `Save? [yes/no]` rispondi `no`. Che cosa succede?

- **A.** Lo switch si riavvia con tutte le modifiche dell'ultima ora.
- **B.** Lo switch si riavvia con l'ultima configurazione salvata, senza le modifiche dell'ultima ora.
- **C.** Lo switch non si riavvia finché non salvi.
- **D.** Lo switch si riavvia con la configurazione di fabbrica, anche se in passato avevi salvato.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Le modifiche erano solo nella running-config, in RAM: il riavvio le cancella.
- **B.** Giusto: all'avvio lo switch carica la startup-config, che è ferma all'ultimo salvataggio.
- **C.** IOS ti chiede se vuoi salvare, ma ti lascia riavviare anche senza.
- **D.** Torneresti alla configurazione di fabbrica solo dopo aver cancellato la startup-config.

</details>

<a id="cg-l24-01"></a>
**Caso guidato · CG-L24-01** · dal prompt al salvataggio

Partendo da `Switch>`, vuoi spegnere la ricerca dei nomi, dare il nome `SW1-UFFICIO`, tornare alla EXEC privilegiata e salvare. Completa i comandi e i prompt.

1. `Switch>` **____** → il prompt diventa **____**.
2. `Switch#` **____** → il prompt diventa `Switch(config)#`.
3. `Switch(config)#` **____** (niente più blocchi per gli errori di battitura).
4. `Switch(config)#hostname SW1-UFFICIO` → il prompt diventa **____**.
5. `SW1-UFFICIO(config)#` **____** → il prompt diventa `SW1-UFFICIO#`.
6. `SW1-UFFICIO#` **____** → alla domanda sul nome del file premi **____**.
7. Per controllare che il nome sia stato salvato, scrivi **____**.

<details>
<summary>Riscontro</summary>

1. `enable` → `Switch#`.
2. `configure terminal`.
3. `no ip domain-lookup`.
4. `SW1-UFFICIO(config)#`: il nome cambia subito, perché il comando è già nella running-config.
5. `end` (o Ctrl+Z).
6. `copy running-config startup-config`; premi **Invio**, che accetta il nome proposto `startup-config`.
7. `show startup-config`: fra le prime righe deve comparire `hostname SW1-UFFICIO`.

</details>

---

<a id="l24_7"></a>
## 24.7 Laboratorio: il tuo primo switch

<a id="a-l24-01"></a>
**Attività · A-L24-01** · console, modalità, help e salvataggio in Packet Tracer

In Packet Tracer lo switch ha anche una scheda **CLI** che fa le veci della console. Qui però usiamo la console vera e propria, con il cavo, perché è la stessa procedura che farai su un apparato reale.

1. **La topologia.** In un file nuovo trascina uno switch **2960** e un **PC**. Fra i collegamenti (il fulmine) scegli il cavo **Console**, azzurro chiaro. Clicca sul PC e scegli la porta **RS 232**, poi sullo switch e scegli **Console**.
2. **Il terminale.** Clicca sul PC, scheda **Desktop**, poi **Terminal**. Vedi le impostazioni: controlla che siano *Bits Per Second* 9600, *Data Bits* 8, *Parity* None, *Stop Bits* 1, *Flow Control* None. Premi **OK**, poi Invio una o due volte. Di solito compare direttamente `Switch>`; se invece compare la domanda del dialogo iniziale, rispondi `no`. Se non compare niente, controlla i due capi del cavo (**RS 232** sul PC, **Console** sullo switch) e le impostazioni.
3. **Il giro delle modalità.** Scrivi, uno per riga, i comandi del giro di 24.4: `enable`, `configure terminal`, `interface FastEthernet0/1`, `exit`, `line console 0`, `end`, `disable`. Dopo ogni comando guarda il prompt.
4. **L'aiuto.** In `Switch>` scrivi `?` e conta più o meno quanti comandi vedi. (Quando si ferma su `--More--`, vai avanti con Spazio.) Poi `enable` e di nuovo `?`: sono di più? Prova `sh?`, poi `show ?`, poi `conf` + Tab. Fra una prova e l'altra cancella con Backspace le lettere rimaste sulla riga.
5. **Un errore di battitura.** In `Switch#` scrivi `sow` e premi Invio. Che cosa succede?
6. **Le due configurazioni.** Scrivi `show startup-config`, poi `show running-config`. Nella running-config cerca la riga `hostname`, le interfacce e i blocchi `line`. Quante interfacce FastEthernet conti?
7. **Il nome e il salvataggio.** Entra in configurazione globale e scrivi `no ip domain-lookup` e `hostname SW1-UFFICIO`. Torna con `end` e salva con `copy running-config startup-config`. Ripeti `show startup-config`.
8. **La prova del riavvio.** Entra in configurazione e scrivi `hostname PROVA`, **senza salvare**. Torna con `end`, scrivi `reload`, rispondi `no` alla domanda `Save?` e premi Invio; premi di nuovo Invio alla domanda `[confirm]`. Aspetta la fine dell'avvio e premi Invio: quale nome ha lo switch?
9. **Salva il file** di Packet Tracer come `L24_primo_switch.pkt`, nella cartella dei laboratori.

<details>
<summary>Che cosa aspettarsi</summary>

3. Il prompt cambia a ogni passo: `Switch#`, `Switch(config)#`, `Switch(config-if)#`, `Switch(config)#`, `Switch(config-line)#`, `Switch#` (con il messaggio `%SYS-5-CONFIG_I`), `Switch>`.
4. Nella EXEC privilegiata i comandi sono molti di più: è la modalità di lavoro. `sh?` mostra le parole che cominciano con «sh» (in questa modalità, `show`); `show ?` mostra un lungo elenco di argomenti con `--More--`; `conf` + Tab diventa `configure`.
5. Compare `Translating "sow"...domain server (255.255.255.255)` e, dopo qualche secondo, un messaggio di comando o computer sconosciuto. È il blocco della tabella 24.3: dopo il punto 7 l'errore comparirà subito, senza attesa.
6. `startup-config is not present`. Le interfacce sono **24 FastEthernet** più **2 GigabitEthernet**, e c'è un'interfaccia `Vlan1`, che è virtuale (la userai, in un'altra VLAN, in L25).
7. Dopo il salvataggio, `show startup-config` mostra la configurazione con `hostname SW1-UFFICIO` e `no ip domain-lookup`.
8. Lo switch si riavvia: in Packet Tracer bastano pochi secondi e vedi scorrere le righe di avvio. Alla fine il nome è **`SW1-UFFICIO`**, non `PROVA`: il nome di prova non era stato salvato. Se vedi `PROVA`, hai risposto `yes` alla domanda `Save?`.

</details>

<a id="a-l24-02"></a>
**Attività · A-L24-02** · variante senza istruzioni: ritorno alla fabbrica

Nello stesso file, senza guardare i passi di questa lezione:

1. riporta lo switch esattamente allo **stato di fabbrica**;
2. dimostra con **due comandi** che ci sei riuscito;
3. ridagli il nome `SW1-UFFICIO`, spegni la ricerca dei nomi, e fai in modo che sopravvivano a un riavvio. Verifica con un riavvio vero.

<details>
<summary>Che cosa aspettarsi</summary>

1. `erase startup-config`, confermi con Invio, poi `reload`. Se compare la domanda `Save?`, rispondi **no** (se non hai modifiche in sospeso non compare).
2. Dopo il riavvio il prompt è `Switch>` (primo indizio) e, nella EXEC privilegiata, `show startup-config` risponde `startup-config is not present`. Anche `show running-config` non contiene più `no ip domain-lookup`.
3. `enable`, `configure terminal`, `no ip domain-lookup`, `hostname SW1-UFFICIO`, `end`, `copy running-config startup-config`; poi `reload` (stavolta la domanda `Save?` non compare, perché non ci sono modifiche da salvare) e, alla fine, il prompt è `SW1-UFFICIO>`.

Se dopo il passo 1 lo switch si chiama ancora `SW1-UFFICIO`, rileggi l'errore tipico alla fine di 24.6.

</details>

<a id="ct-l24-01"></a>
**Caso tuo · CT-L24-01** · il lunedì dopo il temporale

*Caso indipendente, con nomi inventati.* Il venerdì pomeriggio un tecnico della ditta Lanzi configura per tre ore lo switch nuovo di un cliente: nome, porte, tutto. Prima di andare via controlla con `show running-config`: c'è tutto. Nel fine settimana un temporale toglie la corrente. Il lunedì lo switch si chiama `Switch` e non ha più nessuna delle sue configurazioni.

Spiega che cosa è successo, che cosa avrebbe dovuto fare il venerdì e con quale comando poteva accorgersi del problema prima di andarsene.

<details>
<summary>Soluzione</summary>

Il tecnico ha controllato la **running-config**, che era completa, ma non l'ha mai copiata nella **startup-config**. Senza corrente la RAM si è svuotata; alla riaccensione lo switch ha caricato la startup-config, vuota, ed è ripartito come nuovo.

Avrebbe dovuto chiudere il lavoro con `copy running-config startup-config` (o `write memory`). Per accorgersene bastava `show startup-config`: avrebbe risposto `startup-config is not present`, oppure avrebbe mostrato una configurazione diversa da quella in uso.

Una buona risposta distingue le due configurazioni, nomina la RAM e la NVRAM, e indica sia il comando per salvare sia quello per controllare. Abitudine da prendere subito: **finito un lavoro, salva; prima di andare via, confronta.**

</details>

---

<a id="l24_8"></a>
## 24.8 Spiegalo con parole tue

<a id="e-l24-01"></a>
**Spiegalo con parole tue · E-L24-01** · *risposta aperta*

Marta ti ha chiesto: «E se sbagli un comando, si rompe?». Rispondile in 5–7 righe, usando le parole configurazione in uso, configurazione salvata e `no`.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che un comando sbagliato cambia solo la **configurazione in uso**, non l'hardware;
- dice che si può annullare quasi ogni comando scrivendolo con **`no`** davanti;
- spiega che finché non salvi la **configurazione salvata** resta quella di prima, e un riavvio la ripristina;
- avverte che un comando sbagliato su una rete in funzione può però interrompere il servizio, ed è per questo che si lavora sul banco di prova.

**Esempio:** «Lo switch non si rompe: un comando sbagliato cambia solo la configurazione con cui sta lavorando adesso. Quasi ogni comando si annulla riscrivendolo con "no" davanti. E finché non salvo, lo switch tiene da parte la configurazione buona: se faccio un pasticcio, lo riavvio senza salvare e torna com'era. Il rischio vero è un altro: un errore su uno switch in uso può lasciare qualcuno senza rete per qualche minuto. Per questo stiamo provando tutto qui, sul tavolino, mentre la rete vecchia continua a lavorare.»

</details>

---

<a id="l24_r2"></a>
## Riepilogo

- **IOS** (e il più recente **IOS XE**) è il sistema operativo degli apparati Cisco; la riga di comando è quasi la stessa.
- Memorie: **ROM** (avvio), **flash** (file di IOS), **NVRAM** (**startup-config**, resta), **RAM** (**running-config**, si perde senza corrente).
- Il primo accesso è dalla **console**: cavo console (RJ-45 ↔ DB-9, spesso con adattatore USB, o presa USB), terminale a **9600 8N1**. È l'accesso **fuori banda**. Al dialogo iniziale si risponde `no`.
- Modalità: **EXEC utente** `>` → `enable` → **EXEC privilegiata** `#` → `configure terminal` → **configurazione globale** `(config)#` → `interface …` / `line …`. `exit` sale di un livello, `end` o Ctrl+Z tornano a `#`, `disable` torna a `>`. `do` esegue un comando EXEC dalla configurazione.
- Aiuto: `?`, `sh?`, `show ?`, Tab, abbreviazioni, frecce per la storia, `--More--`. Errori: *Invalid input*, *Incomplete command*, *Ambiguous command*, *Translating…* (si evita con `no ip domain-lookup`).
- Ogni comando ha effetto **subito** nella running-config. **`copy running-config startup-config`** (o `write memory`) salva. `no` davanti a un comando lo annulla. `reload` riavvia; `erase startup-config` + `reload` (rispondendo **no** a `Save?`) riporta allo stato di fabbrica.
- `show version`: versione, uptime, file di IOS, porte, modello. `show running-config` e `show startup-config`: le due configurazioni.

---

<a id="l24_v"></a>
## 24.9 Verifica della lezione

Dodici domande; le ultime quattro ripassano L06, L10, L12 e L22. Annota la sicurezza, poi controlla nel paragrafo 24.10.

<a id="v-l24-01"></a>
### V-L24-01 · scelta singola

Il prompt è `Switch#`. In quale modalità sei?

- **A.** EXEC utente
- **B.** EXEC privilegiata
- **C.** Configurazione globale
- **D.** Configurazione di interfaccia

<a id="v-l24-02"></a>
### V-L24-02 · riordino

Partendo da `Switch>`, metti in ordine i comandi per dare allo switch un nome e salvarlo.

- **A.** `copy running-config startup-config`
- **B.** `hostname SW-PROVA`
- **C.** `enable`
- **D.** `end`
- **E.** `configure terminal`

<a id="v-l24-03"></a>
### V-L24-03 · scelta singola

Che cosa mostra `show ?`, con lo spazio prima del punto di domanda?

- **A.** Le parole che possono venire dopo `show`.
- **B.** I comandi che cominciano con «show».
- **C.** La spiegazione dettagliata del comando `show`.
- **D.** Gli ultimi comandi `show` che hai scritto.

<a id="v-l24-04"></a>
### V-L24-04 · lettura di un output

Che cosa è successo, e come rimedi?

```
Switch(config)#show interfaces
               ^
% Invalid input detected at '^' marker.
```

- **A.** Il comando non esiste su questo modello di switch.
- **B.** Lo switch non ha interfacce configurate.
- **C.** Manca un pezzo: bisogna scrivere il nome dell'interfaccia.
- **D.** `show` è un comando EXEC: esci con `end` oppure scrivi `do show interfaces`.

<a id="v-l24-05"></a>
### V-L24-05 · vero o falso, con motivazione

«`copy startup-config running-config` è un altro modo per salvare la configurazione.»

<a id="v-l24-06"></a>
### V-L24-06 · scelta multipla (più risposte giuste)

Lo switch perde la corrente. Che cosa va perso? Seleziona tutte le risposte corrette.

- **A.** Un nome cambiato con `hostname` e mai salvato.
- **B.** Il file di IOS nella flash.
- **C.** La tabella MAC.
- **D.** La startup-config.
- **E.** La tabella ARP.

<a id="v-l24-07"></a>
### V-L24-07 · scenario

Nella EXEC privilegiata scrivi per sbaglio `sohw`. Il terminale si blocca per qualche secondo con un messaggio che comincia con `Translating "sohw"`. Perché succede? Come eviti che succeda ancora?

<a id="v-l24-08"></a>
### V-L24-08 · risposta aperta

Lo switch avrà presto un indirizzo e l'accesso SSH. Perché la console resta importante? Che cosa vuol dire che è un accesso «fuori banda»?

<a id="v-l24-09"></a>
### V-L24-09 · ripasso L06 · scelta singola

Una porta si chiama `FastEthernet0/5`. Qual è la sua velocità massima?

- **A.** 10 Mbit/s
- **B.** 100 Mbit/s
- **C.** 1 Gbit/s
- **D.** 10 Gbit/s

<a id="v-l24-10"></a>
### V-L24-10 · ripasso L10 · scelta singola

Gli alloggiamenti uplink dello switch nuovo sono vuoti e accettano moduli SFP. Vuoi collegarne uno a un altro switch a 1 Gbit/s su fibra multimodale, a 200 m. Che cosa inserisci, ai due capi?

- **A.** Un modulo SFP 1000BASE-SX
- **B.** Un modulo SFP+ 10GBASE-LR
- **C.** Un cavo console
- **D.** Un modulo SFP 1000BASE-SX da un capo e 1000BASE-LX dall'altro

<a id="v-l24-11"></a>
### V-L24-11 · ripasso L12 · lettura di un output

In `show mac address-table` trovi la riga `1    0060.2f84.7c11    DYNAMIC     Fa0/2`. Che cosa vuol dire `DYNAMIC`, e che cosa ti dice `Fa0/2`?

<a id="v-l24-12"></a>
### V-L24-12 · ripasso L22 · scelta singola

Nella prossima lezione entrerai nello switch da remoto con SSH. Quale trasporto e quale porta usa SSH?

- **A.** UDP, porta 22
- **B.** TCP, porta 23
- **C.** TCP, porta 22
- **D.** TCP, porta 443

---

<a id="l24_s"></a>
## 24.10 Soluzioni ragionate

<a id="s-v-l24-01"></a>
### Soluzione V-L24-01

**Risposta corretta: B.**

- **A.** La EXEC utente ha il prompt `>`.
- **B.** Corretta: il `#` senza parentesi è la EXEC privilegiata.
- **C.** La configurazione globale mostra `(config)#`.
- **D.** La configurazione di interfaccia mostra `(config-if)#`.

Rileggi [24.4](#l24_4).

<a id="s-v-l24-02"></a>
### Soluzione V-L24-02

**Ordine corretto: C, E, B, D, A.** `enable`, `configure terminal`, `hostname SW-PROVA`, `end`, `copy running-config startup-config`. Il salvataggio è un comando EXEC: si fa dopo essere tornati a `#`.

<a id="s-v-l24-03"></a>
### Soluzione V-L24-03

**Risposta corretta: A.**

- **A.** Corretta: con lo spazio, IOS elenca il pezzo successivo del comando.
- **B.** È ciò che fa `sh?`, senza spazio.
- **C.** L'aiuto di IOS dà descrizioni di una riga, non spiegazioni dettagliate.
- **D.** La storia dei comandi si richiama con la freccia su o con `show history`.

Rileggi [24.5](#l24_5).

<a id="s-v-l24-04"></a>
### Soluzione V-L24-04

**Risposta corretta: D.**

- **A.** Il comando esiste, ma nelle modalità EXEC.
- **B.** Le interfacce ci sono sempre; il problema è la modalità.
- **C.** Un pezzo mancante darebbe `% Incomplete command`, non `Invalid input`; e `show interfaces` da solo è valido.
- **D.** Corretta: il prompt `(config)#` dice che sei in configurazione globale.

Rileggi [24.4](#l24_4).

<a id="s-v-l24-05"></a>
### Soluzione V-L24-05

**Falso.** Il comando copia **dalla** configurazione salvata **verso** quella in uso: fa il contrario di salvare. In più non sostituisce la running-config, la **unisce** a quella salvata. Per salvare si usa `copy running-config startup-config`: il primo nome è l'origine, il secondo la destinazione.

<a id="s-v-l24-06"></a>
### Soluzione V-L24-06

**Risposte corrette: A, C, E.**

- **A.** Corretta: era solo nella running-config, in RAM.
- **B.** La flash conserva i file senza corrente.
- **C.** Corretta: la tabella MAC sta in RAM e si ricostruisce imparando di nuovo (L12).
- **D.** La startup-config sta in NVRAM, che non si cancella.
- **E.** Corretta: anche la tabella ARP sta in RAM.

<a id="s-v-l24-07"></a>
### Soluzione V-L24-07

In una modalità EXEC, una parola che non è un comando viene presa per il **nome di un computer** a cui collegarsi; IOS prova a tradurlo con il DNS e aspetta una risposta che non arriva. Basta aspettare qualche secondo (a volte Ctrl+Shift+6 accorcia l'attesa). Lo eviti con **`no ip domain-lookup`** in configurazione globale (e poi salvi). Rileggi [24.5](#l24_5).

<a id="s-v-l24-08"></a>
### Soluzione V-L24-08

La console non dipende dalla rete: funziona anche se lo switch non ha indirizzo, se la rete è guasta o se un comando sbagliato ha bloccato l'accesso da remoto (per esempio dopo un errore sugli utenti o sugli indirizzi). «Fuori banda» vuol dire proprio questo: la strada di gestione non passa per la rete che stai gestendo. Una buona risposta cita almeno il caso «mi sono chiuso fuori» e il primo avvio.

<a id="s-v-l24-09"></a>
### Soluzione V-L24-09

**Risposta corretta: B.**

- **A.** 10 Mbit/s è la velocità di Ethernet classica.
- **B.** Corretta: FastEthernet è il nome delle porte da 100 Mbit/s.
- **C.** 1 Gbit/s è GigabitEthernet.
- **D.** 10 Gbit/s è TenGigabitEthernet.

Rileggi [6.4 in L06](L06_velocita_e_misure.md#l06_4).

<a id="s-v-l24-10"></a>
### Soluzione V-L24-10

**Risposta corretta: A.**

- **A.** Corretta: SFP per 1 Gbit/s, SX per la multimodale, che a 1 Gbit/s arriva a circa 550 m. Lo stesso modulo ai due capi.
- **B.** SFP+ LR è per 10 Gbit/s su monomodale: velocità e fibra sbagliate.
- **C.** Il cavo console non va nelle porte uplink e non porta traffico.
- **D.** I due capi devono combaciare: SX con SX.

Rileggi [10.6 in L10](L10_fibra_e_moduli.md#l10_6).

<a id="s-v-l24-11"></a>
### Soluzione V-L24-11

`DYNAMIC` vuol dire che lo switch ha **imparato** quel MAC dai frame, leggendo il MAC di origine; `Fa0/2` è la porta da cui sono arrivati quei frame, cioè la porta dietro cui si trova il dispositivo con MAC `0060.2f84.7c11`. Rileggi [12.7 in L12](L12_switch.md#l12_7).

<a id="s-v-l24-12"></a>
### Soluzione V-L24-12

**Risposta corretta: C.**

- **A.** SSH ha bisogno di una connessione affidabile: usa TCP.
- **B.** La 23 è Telnet, l'accesso in chiaro.
- **C.** Corretta.
- **D.** La 443 è HTTPS.

Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

---

<a id="l24_k"></a>
## 24.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L24-01 | Impostazioni del terminale per la console Cisco? | 9600 bit/s, 8 bit di dati, nessuna parità, 1 bit di stop, nessun controllo di flusso (9600 8N1) |
| K-L24-02 | Dove stanno running-config e startup-config? | Running in RAM (si perde); startup in NVRAM (resta) |
| K-L24-03 | Prompt delle modalità principali? | `>` EXEC utente; `#` EXEC privilegiata; `(config)#` globale; `(config-if)#` interfaccia; `(config-line)#` linea |
| K-L24-04 | `exit` contro `end`? | `exit` sale di un livello; `end` (o Ctrl+Z) torna subito alla EXEC privilegiata |
| K-L24-05 | `sh?` contro `show ?` | Senza spazio: parole che cominciano così. Con lo spazio: che cosa può venire dopo |
| K-L24-06 | Come si salva la configurazione? | `copy running-config startup-config` (oppure `write memory`) |
| K-L24-07 | Come si annulla un comando di configurazione? | Riscrivendolo con `no` davanti |
| K-L24-08 | Come si torna allo stato di fabbrica? | `erase startup-config`, poi `reload` rispondendo no a `Save?` |
| K-L24-09 | Come si evita il blocco «Translating…» dopo un errore di battitura? | `no ip domain-lookup` in configurazione globale |
| K-L24-10 | Come si esegue un `show` dalla configurazione? | Con `do` davanti: `do show running-config` |

---

<a id="l24_f"></a>
## Fonti della lezione

- Cisco, *Security Configuration Guide, Cisco IOS XE Cupertino 17.7.x (Catalyst 9500 Switches)*, capitolo *Controlling Switch Access with Passwords and Privilege Levels* (password di *enable* obbligatoria al primo avvio).
- Cisco, *Command Reference, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*, *Using the Command-Line Interface* (modalità, aiuto, messaggi di errore), e *System Management Configuration Guide, Cisco IOS XE 17.x*, *Managing Configuration Files* (gestione dei file di configurazione).
- Cisco, *System Management Configuration Guide, Cisco IOS XE Everest 16.5.1a (Catalyst 9300 Switches)*, capitolo *Working with the Flash File System* (NVRAM come sezione della flash). https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/16-5/configuration_guide/sys_mgmt/b_165_sys_mgmt_9300_cg/working_with_the_flash_file_system.html.
- Cisco, *Catalyst 2960 Switch Getting Started Guide* (2006; porta console, impostazioni 9600 8N1) e *Catalyst 2960 Switch Hardware Installation Guide* (2008; dialogo iniziale).
- Cisco, *Cisco Catalyst 9200 Series Switches Hardware Installation Guide* (19/7/2022; porte console RJ-45 e USB) come esempio di switch IOS XE a 24 porte PoE.
- Cisco Networking Academy, Packet Tracer: modello 2960-24TT, cavo console, terminale del PC, output di `show version` e `show running-config`.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 2.4.

Gli output sono quelli del 2960 di Packet Tracer, abbreviati con `…`: numeri di versione, byte e tempi cambiano con la versione del programma e dell'apparato. Il caso della ditta Lanzi è inventato.

---

[← Lezione 23 · Il client: configurare e controllare](L23_client.md) · [Indice](../README.md#indice) · [Lezione 25 · Configurazione di base e accesso SSH →](L25_configurazione_base_ssh.md)
