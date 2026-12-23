<a id="l46"></a>
# Lezione 46 · Syslog e orologi

*Parte VI · Servizi che fanno funzionare tutto*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 46.4. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio 46.8. |
| **Prima di questa lezione** | [L26 Interfacce: stato, velocità, duplex ed errori](L26_interfacce.md#l26) (stato dell'interfaccia e del protocollo di linea) e [L22 TCP e UDP](L22_tcp_udp.md) (UDP e porte). |
| **Esame CCNA v2.0** | 5.6: interpretare il contenuto dei messaggi syslog, i livelli di gravità e le *facility*. NTP non è un obiettivo esplicito della v2.0, ma senza un orologio giusto i messaggi non si possono interpretare. |

**Alla fine di questa lezione saprai:**

1. leggere un messaggio syslog di un apparato Cisco: **data e ora**, **facility**, **gravità**, **mnemonico** e descrizione;
2. elencare le otto **gravità**, da 0 a 7, con il nome giusto, e prevedere quali messaggi passano con un certo livello;
3. mandare i messaggi alla console, alle sessioni SSH, alla memoria dell'apparato e a un **server syslog**, e controllarli con `show logging`;
4. spiegare perché ogni apparato deve avere l'**ora giusta**, e configurare **NTP**, il fuso orario e le marche temporali;
5. ricostruire una sequenza di eventi da log di apparati diversi.

---

<a id="l46_1"></a>
## 46.1 Il caso di oggi: ricostruire la notte del guasto

Il tecnico arriva in officina con una cartellina. «Prima di installare il server di gestione voglio farti vedere perché serve. È successo il mese scorso da un altro cliente.»

La **Tipografia Bassani** lavora anche di notte: il server di stampa manda i lavori alla macchina da stampa, che va da sola fino al mattino. Venerdì 7 maggio, all'arrivo, il titolare ha trovato il lavoro fermo a metà. Il registro del server di stampa, che ha l'ora giusta, dice soltanto: «03:12:31, connessione con la macchina da stampa persa». Il titolare è convinto che la colpa sia del router.

La rete della tipografia ha tre apparati Cisco: il router `RT-BASSANI`; lo switch `SW-STAMPA`, nel reparto macchine, a cui sono collegati il server e la macchina da stampa; lo switch `SW-UFFICI`. `SW-STAMPA` è collegato sia al router (porta `G0/0/1` del router) sia a `SW-UFFICI` (porta `Gi1/0/48` di `SW-UFFICI`). Il tecnico, al mattino, ha copiato i messaggi registrati dai tre apparati.

```
RT-BASSANI# show logging
…
May  7 03:18:52.005 CEST: %LINK-3-UPDOWN: Interface GigabitEthernet0/0/1, changed state to down
May  7 03:18:53.005 CEST: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/1, changed state to down
May  7 03:22:40.441 CEST: %LINK-3-UPDOWN: Interface GigabitEthernet0/0/1, changed state to up
May  7 03:22:41.441 CEST: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/1, changed state to up
```

```
SW-UFFICI# show logging
…
May  7 01:12:30.005: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/48, changed state to down
May  7 01:12:31.007: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/48, changed state to down
May  7 01:16:18.441: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/48, changed state to up
May  7 01:16:19.443: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/48, changed state to up
```

```
SW-STAMPA# show logging
…
*Mar  1 00:00:52.311: %SYS-5-RESTART: System restarted --
…
*Mar  1 00:01:47.400: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/24, changed state to up
*Mar  1 00:01:47.402: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/23, changed state to up
*Mar  1 00:01:48.400: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/24, changed state to up
*Mar  1 00:01:48.402: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/23, changed state to up
```

> «Il router dice 3:18, uno switch dice 1:12, l'altro dice primo marzo. Chi ha ragione? E che cosa è successo, davvero?»

<a id="l46_p"></a>
### Prova a indovinare

<a id="p-l46-01"></a>
**Prova a indovinare · P-L46-01** · *previsione*

Quanti guasti diversi raccontano i tre log?

- **A.** Tre guasti, a tre ore diverse.
- **B.** Uno solo, visto da tre apparati con orologi diversi.
- **C.** Due: uno del router e uno degli switch.
- **D.** Nessuno: i log sono corrotti.

<a id="p-l46-02"></a>
**Prova a indovinare · P-L46-02** · *previsione*

Nei messaggi compaiono un **3** (`%LINK-3-UPDOWN`) e un **5** (`%LINEPROTO-5-UPDOWN`). Sono livelli di gravità. Quale dei due messaggi è più grave?

- **A.** Quello con il 3: il numero più basso indica un problema più grave.
- **B.** Quello con il 5: il numero più alto indica un problema più grande.
- **C.** Sono uguali: il numero è solo un codice del tipo di messaggio.
- **D.** Dipende dall'interfaccia.

Le risposte arriveranno nei paragrafi 46.3 e 46.5.

<a id="l46_r"></a>
### Cosa ti serve già sapere

<a id="r-l46-01"></a>
**Controllo lampo · R-L46-01**

In `show interfaces`, che differenza c'è fra lo stato dell'interfaccia (*up/down*) e lo stato del protocollo di linea (*line protocol*)?

<details>
<summary>Riscontro</summary>

Il primo dice se c'è il **segnale fisico** (livello 1: cavo collegato, apparato acceso dall'altra parte); il secondo dice se il **livello 2** funziona e la linea è utilizzabile. Quando si stacca un cavo cadono tutti e due: senza il fisico il protocollo non può reggersi. Rileggi [26.3 in L26](L26_interfacce.md#l26_3).

</details>

<a id="r-l46-02"></a>
**Controllo lampo · R-L46-02**

Un protocollo che usa UDP che cosa sa, se un suo messaggio si perde per strada?

<details>
<summary>Riscontro</summary>

**Niente**: UDP non ha conferme né ritrasmissioni. Se all'applicazione serve sapere che il messaggio è arrivato, deve occuparsene da sola. Rileggi [22.3 in L22](L22_tcp_udp.md#l22_3).

</details>

---

<a id="l46_2"></a>
## 46.2 Anatomia di un messaggio

Ogni apparato Cisco racconta ciò che gli succede con brevi messaggi di testo: un'interfaccia che cade, un utente che entra, una configurazione cambiata, un vicino OSPF perso. Il formato e il modo di spedirli seguono uno standard, **syslog**, e per questo si chiamano **messaggi syslog**.

Prendi il primo messaggio del router della tipografia.

```
May  7 03:18:52.005 CEST: %LINK-3-UPDOWN: Interface GigabitEthernet0/0/1, changed state to down
```

<a id="t-l46-01"></a>
**Tabella 46.1 · T-L46-01** · le parti di un messaggio syslog di IOS

| Parte | Nell'esempio | Che cosa dice |
| --- | --- | --- |
| Numero di sequenza (facoltativo) | qui assente | un contatore progressivo, se attivato con `service sequence-numbers`: utile per accorgersi dei messaggi persi |
| Marca temporale (*timestamp*) | `May  7 03:18:52.005 CEST` | quando è successo, **secondo l'orologio dell'apparato** |
| **Facility** | `LINK` | la parte del sistema che parla: `LINK` le interfacce fisiche, `LINEPROTO` il protocollo di linea, `SYS` il sistema, `OSPF`, `HSRP`… |
| **Gravità** (*severity*) | `3` | quanto è serio, da 0 (gravissimo) a 7 (dettagli di diagnosi) |
| **Mnemonico** | `UPDOWN` | una sigla che identifica il tipo preciso di evento |
| Descrizione | `Interface GigabitEthernet0/0/1, changed state to down` | la frase per gli esseri umani |

La parte centrale ha sempre la stessa forma: **`%FACILITY-GRAVITÀ-MNEMONICO`**. Il simbolo `%` la apre, i trattini separano i tre pezzi, i due punti chiudono.

<a id="f-l46-01"></a>
**Figura 46.1**

![Un messaggio syslog diviso in parti: numero di sequenza facoltativo, data e ora, poi fra il simbolo percentuale e i due punti la facility LINK, la gravità 3 e il mnemonico UPDOWN, infine la descrizione dell'evento.](../figure/L46/F-L46-01.svg)

Anatomia di un messaggio syslog di IOS: marca temporale, facility, gravità, mnemonico e descrizione.

<a id="t-l46-02"></a>
**Tabella 46.2 · T-L46-02** · messaggi che incontrerai spesso

| Messaggio | Che cosa vuol dire |
| --- | --- |
| `%LINK-3-UPDOWN: Interface …, changed state to down` | l'interfaccia ha perso il segnale (cavo staccato, apparato spento dall'altra parte) |
| `%LINK-5-CHANGED: Interface …, changed state to administratively down` | qualcuno ha spento l'interfaccia con `shutdown` |
| `%LINEPROTO-5-UPDOWN: Line protocol on Interface …, changed state to up` | il protocollo di linea è salito |
| `%SYS-5-CONFIG_I: Configured from console by allievo on vty0 (192.168.10.234)` | qualcuno ha cambiato la configurazione, e da dove |
| `%SYS-5-RESTART: System restarted --` | l'apparato si è riavviato |
| `%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on …` | i due lati di un trunk hanno VLAN native diverse (L28, L33) |
| `%PM-4-ERR_DISABLE: … error detected on …, putting … in err-disable state` | lo switch ha disattivato una porta per proteggersi (L31, L57) |
| `%HSRP-5-STATECHANGE: … Grp 10 state Standby -> Active` | un router è diventato attivo per un gruppo HSRP (L42) |
| `%SYS-2-MALLOCFAIL: Memory allocation of … bytes failed …` | memoria esaurita: un problema serio |

> **Sotto il cofano · Quale riga arriva prima?** Quando un collegamento **sale**, l'ordine normale è uno solo: prima `%LINK-3-UPDOWN`, poi, circa un secondo dopo, `%LINEPROTO-5-UPDOWN`. Quando **cade**, l'ordine può cambiare da un apparato all'altro: alcuni scrivono prima `LINK`, altri, come spesso gli switch Catalyst, prima `LINEPROTO` e circa un secondo dopo `LINK`. Vedi i due casi nei log di `RT-BASSANI` e di `SW-UFFICI`. Il guasto è lo stesso: le due righe vanno lette insieme.

> **Sotto il cofano · Due «facility» diverse.** La parola *facility* nel messaggio Cisco (`LINK`, `SYS`, `OSPF`) indica il **componente** che ha generato il messaggio. Il protocollo syslog ha anche una sua *facility*, un numero nell'intestazione del pacchetto che il server usa per smistare i messaggi in file diversi: IOS usa per impostazione `local7` (si cambia con `logging facility`). Sul filo, un messaggio di gravità 5 parte con il prefisso `<189>`: 23 (il codice di `local7`) × 8 + 5. Per l'esame conta la prima: il pezzo prima della gravità.

<a id="q-l46-01"></a>
**Ferma e prova · Q-L46-01** · *lettura di un output*

```
Jun 17 10:02:17.338 CEST: %SYS-5-CONFIG_I: Configured from console by allievo on vty0 (192.168.10.234)
```

Indica facility, gravità e mnemonico. Che cosa è successo, e da quale indirizzo?

<details>
<summary>Riscontro</summary>

Facility **`SYS`**, gravità **5**, mnemonico **`CONFIG_I`**. Qualcuno, con l'utente `allievo` (il tuo, L25), ha cambiato la configurazione da una sessione remota (`vty0`) aperta dall'indirizzo `192.168.10.234`. «From console» in questo messaggio vuol dire «dalla riga di comando», non per forza dalla porta console: la sessione è `vty0`, quindi SSH o Telnet.

</details>

---

<a id="l46_3"></a>
## 46.3 La scala delle gravità

La gravità è un numero da **0** a **7**. Più il numero è **basso**, più il messaggio è **grave**. Ogni numero ha un nome, che è anche la parola chiave da usare nei comandi.

<a id="t-l46-03"></a>
**Tabella 46.3 · T-L46-03** · le otto gravità di syslog

| Livello | Parola chiave IOS | Significato | Esempio |
| --- | --- | --- | --- |
| **0** | `emergencies` | il sistema è inutilizzabile | l'apparato sta per fermarsi |
| **1** | `alerts` | serve un intervento immediato | temperatura oltre la soglia critica |
| **2** | `critical` | condizione critica | `%SYS-2-MALLOCFAIL`, memoria esaurita |
| **3** | `errors` | errore | `%LINK-3-UPDOWN`, interfaccia caduta |
| **4** | `warnings` | avvertimento | `%CDP-4-NATIVE_VLAN_MISMATCH` |
| **5** | `notifications` | evento normale ma significativo | `%LINEPROTO-5-UPDOWN`, `%SYS-5-CONFIG_I` |
| **6** | `informational` | informazione | `%SYS-6-LOGGINGHOST_STARTSTOP`, avvio del log verso un server |
| **7** | `debugging` | dettagli per la diagnosi | i messaggi dei comandi `debug` |

Per ricordare l'ordine dei nomi, da 0 a 7, gli studenti di tutto il mondo usano una frase inglese in cui le iniziali sono quelle delle parole chiave: **«Every Awesome Cisco Engineer Will Need Ice cream Daily»** (*E*mergencies, *A*lerts, *C*ritical, *E*rrors, *W*arnings, *N*otifications, *I*nformational, *D*ebugging). Se preferisci, inventane una tua in italiano con le stesse iniziali: quella che costruisci da te si ricorda meglio.

Ecco la risposta a **P-L46-02**: è la **A**. `%LINK-3-UPDOWN` ha gravità 3, *errors*: un'interfaccia che perde il segnale è un errore. `%LINEPROTO-5-UPDOWN` ha gravità 5, *notifications*: il protocollo di linea che cade è la **conseguenza** attesa, un evento normale ma da notare. Il numero più alto non vuol dire «più grave» (**B**), anzi: è il contrario. Non è un codice di tipo (**C**): il tipo lo dice il mnemonico. E la gravità è fissata dal messaggio, non dall'interfaccia (**D**).

**Il livello come soglia.** Quando dici a un apparato di registrare a un certo livello, registra quel livello **e tutti quelli più gravi**, cioè con numero più basso. Con il livello `warnings` (4) passano i messaggi da 0 a 4; i 5, i 6 e i 7 restano fuori.

<a id="f-l46-02"></a>
**Figura 46.2**

![Scala di otto gradini da 0, emergencies, in alto, a 7, debugging, in basso. Scegliendo il livello 4 passano i messaggi dei livelli da 0 a 4; quelli di livello 5, 6 e 7 vengono scartati.](../figure/L46/F-L46-02.svg)

La scala delle gravità come una scala a gradini: scegliere un livello fa passare quel gradino e tutti quelli sopra, più gravi.

<a id="q-l46-02"></a>
**Ferma e prova · Q-L46-02** · *scelta singola*

Configuri un server syslog con il livello `notifications`. Quale di questi messaggi **non** gli arriva?

- **A.** `%LINK-3-UPDOWN`
- **B.** `%SYS-5-CONFIG_I`
- **C.** `%SYS-6-LOGGINGHOST_STARTSTOP`
- **D.** `%CDP-4-NATIVE_VLAN_MISMATCH`

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Gravità 3, più grave di 5: passa.
- **B.** Gravità 5, proprio la soglia: passa.
- **C.** Corretta: 6 è meno grave di 5, resta fuori.
- **D.** Gravità 4: passa.

</details>

> **Errore tipico · «Il livello 7 è il più grave».** È un errore molto comune. Il 7 (*debugging*) è il **meno** grave e il più chiacchierone. E ricordati che il livello scelto è una soglia: «livello 3» vuol dire «da 0 a 3», non «solo il 3».

---

<a id="l46_4"></a>
## 46.4 Dove vanno i messaggi

Un apparato Cisco può mandare ogni messaggio in quattro posti, ciascuno con la sua soglia.

<a id="t-l46-04"></a>
**Tabella 46.4 · T-L46-04** · le destinazioni dei messaggi

| Destinazione | Comando (configurazione globale) | Soglia predefinita tipica | Note |
| --- | --- | --- | --- |
| **Console** | `logging console <livello>` | `debugging` (7) | i messaggi compaiono sul cavo console |
| **Sessioni remote** (SSH, Telnet) | `logging monitor <livello>` | `debugging` (7) | compaiono **solo** nelle sessioni che hanno dato `terminal monitor` |
| **Memoria** (buffer) | `logging buffered <byte> <livello>` | `debugging` (7) | si leggono con `show logging`; **si perdono al riavvio** |
| **Server syslog** | `logging host <indirizzo>` e `logging trap <livello>` | `informational` (6) | il messaggio esce in un pacchetto **UDP**, porta **514** |

Le soglie predefinite e la dimensione della memoria cambiano fra piattaforme e versioni: controllale sempre con `show logging`.

Ora capisci perché `SW-STAMPA` non ha niente da dire su che cosa è successo **prima** del riavvio: i messaggi stavano nella sua memoria, e la memoria si è svuotata quando si è spento. E uno switch comune non fa in tempo ad avvisare «sto perdendo la corrente». I messaggi che vuoi conservare devono **uscire** dall'apparato, verso un server. È proprio quello che il tecnico vuole fare in officina.

Il tecnico ha installato il server di gestione **`SRV-GESTIONE`**, `192.168.10.234`, nella VLAN 99 di gestione. Lo ha collegato alla porta Fa0/9 di `SW1-UFFICIO`, che da L29 era inutilizzata e spenta: l'avete riaperta e messa in VLAN 99. Il server raccoglierà i messaggi di tutti gli apparati (e più avanti farà altri lavori). Tu configuri `R1-OFFICINA`:

```
R1-OFFICINA(config)# logging buffered 64000 informational
R1-OFFICINA(config)# logging console warnings
R1-OFFICINA(config)# logging host 192.168.10.234
R1-OFFICINA(config)# logging trap informational
R1-OFFICINA(config)# logging source-interface GigabitEthernet0/0/1.99
```

- `logging buffered 64000 informational`: 64000 byte di memoria per i messaggi dei livelli da 0 a 6 (quelli di debug non sprecano spazio).
- `logging console warnings`: sulla console solo i messaggi da 0 a 4, così chi lavora al cavo non viene sommerso.
- `logging host` e `logging trap`: il server e la soglia per il server. Sulle versioni più vecchie il primo comando si scriveva senza la parola `host`: `logging 192.168.10.234`.
- `logging source-interface`: i messaggi partono sempre con l'indirizzo dell'interfaccia di gestione, qualunque sia l'interfaccia da cui escono. Il server riconosce l'apparato da quell'indirizzo.

Se lavori in SSH e vuoi vedere i messaggi mentre arrivano:

```
R1-OFFICINA# terminal monitor
```

Vale solo per la sessione in cui lo scrivi, e solo finché non esci (`terminal no monitor` lo spegne prima).

Il controllo si fa con `show logging`. L'output è lungo; queste sono le righe che contano. (Le marche temporali sono già nell'ora italiana: l'orologio di R1 era stato sistemato poco prima, con i comandi di 46.5 e 46.6.)

```
R1-OFFICINA# show logging
Syslog logging: enabled (0 messages dropped, 0 messages rate-limited, …)
…
    Console logging: level warnings, 12 messages logged, xml disabled,
                     filtering disabled
    Monitor logging: level debugging, 0 messages logged, xml disabled,
                     filtering disabled
    Buffer logging:  level informational, 87 messages logged, xml disabled,
                    filtering disabled
…
    Trap logging: level informational, 87 message lines logged
        Logging to 192.168.10.234  (udp port 514, audit disabled,
              link up),
              3 message lines logged,
…
        Logging Source-Interface:       VRF Name:
        GigabitEthernet0/0/1.99

Log Buffer (64000 bytes):
…
Jun 17 09:41:26.902 CEST: %SYS-6-LOGGINGHOST_STARTSTOP: Logging to host 192.168.10.234 port 514 started - CLI initiated
Jun 17 09:42:03.118 CEST: %SYS-5-CONFIG_I: Configured from console by allievo on vty0 (192.168.10.234)
```

Si legge dall'alto: per ogni destinazione la soglia (`level …`) e quanti messaggi ha ricevuto; per il server l'indirizzo, la porta **UDP 514** e quanti messaggi gli sono stati spediti; in fondo, il contenuto della memoria.

> **Errore tipico · «In SSH non vedo i messaggi».** Hai configurato tutto, stacchi un cavo di prova e nella tua sessione SSH non compare niente. Manca `terminal monitor`: senza, i messaggi vanno nella memoria e al server, ma non sul tuo schermo. Al contrario, se sei in console e i messaggi interrompono quello che scrivi, `logging synchronous` sotto `line console 0` li fa comparire senza spezzare la riga di comando.

> **Nel mondo reale · Syslog su UDP.** Syslog usa UDP: se un messaggio si perde, nessuno se ne accorge, e nessuno può essere sicuro che il server abbia ricevuto tutto. Per questo è utile `service sequence-numbers` (un buco nella numerazione si vede subito, anche se può dipendere da un filtro), e per questo nelle reti grandi si usa syslog su **TCP** o cifrato con **TLS**, che IOS XE supporta con opzioni di `logging host`. In officina, su una rete interna e con un solo server, UDP basta.

<a id="q-l46-03"></a>
**Ferma e prova · Q-L46-03** · *scelta singola*

Configuri `logging trap warnings` e `logging buffered informational`. Si stacca un cavo e compaiono `%LINK-3-UPDOWN` e `%LINEPROTO-5-UPDOWN`. Dove li trovi?

- **A.** Tutti e due nella memoria e sul server.
- **B.** Tutti e due nella memoria; sul server solo `%LINK-3-UPDOWN`.
- **C.** Sul server tutti e due; nella memoria solo `%LINK-3-UPDOWN`.
- **D.** Solo nella memoria: il server riceve solo i livelli da 0 a 2.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Il server ha soglia 4: il messaggio di livello 5 resta fuori.
- **B.** Corretta: la memoria (soglia 6) li prende tutti e due; il server (soglia 4) solo quello di livello 3.
- **C.** Hai invertito le due soglie.
- **D.** `warnings` è il livello 4, non il 2: passano i livelli da 0 a 4.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, recita a memoria le otto gravità con i numeri e spiega perché i messaggi in memoria non bastano.

---

<a id="l46_5"></a>
## 46.5 Un log vale quanto il suo orologio

La marca temporale è l'ora **dell'orologio dell'apparato**, non l'ora vera. Se l'orologio è sbagliato, il log è sbagliato, anche se ogni messaggio è perfetto. Torniamo alla tipografia, e guardiamo i tre orologi.

- **`RT-BASSANI`** mostra il fuso `CEST` (l'ora legale italiana), quindi qualcuno ha configurato il fuso orario; ma l'ora è stata impostata **a mano** anni fa, e da allora l'orologio è andato avanti per conto suo. Al mattino, alle 9:30 vere, il tecnico ha lanciato `show clock` sul router e ha letto `09:36:22`: il router è **avanti di 6 minuti e 22 secondi**.
- **`SW-UFFICI`** prende l'ora giusta da un server, ma nessuno gli ha detto il fuso orario: le sue marche temporali sono in **UTC**, il tempo universale, che con l'ora legale è due ore **indietro** rispetto all'Italia. Il suo `01:12:30` è in realtà il `03:12:30` italiano.
- **`SW-STAMPA`** non ha nessun orologio impostato. Quando un apparato Cisco non sa che ora è, al riavvio fa partire il conto da una data convenzionale (su molti modelli il **1° marzo**, a mezzanotte), e l'**asterisco** davanti alla marca temporale avverte: «quest'ora non è affidabile». `*Mar  1 00:00:52` vuol dire soltanto «52 secondi dopo che l'orologio è ripartito». Al posto dell'asterisco puoi trovare un **punto**: l'orologio era stato sincronizzato, ma ha perso il contatto con la sua fonte.

Ecco la risposta a **P-L46-01**: è la **B**. I tre log raccontano **un solo** evento: alle 03:12:30 (ora italiana) `SW-STAMPA` si è spento, il router e `SW-UFFICI` hanno visto cadere nello **stesso istante** le loro porte verso di lui, due minuti dopo `SW-STAMPA` si è riacceso e, quasi quattro minuti dopo lo spegnimento, i collegamenti sono tornati. L'anticipo del router (**A**) e il fuso di `SW-UFFICI` creano l'illusione di eventi separati; il router non ha avuto un guasto suo (**C**): ha solo visto cadere la porta; e i log non sono corrotti (**D**), sono solo misurati con orologi diversi. Lo dimostrerai passo passo in 46.7.

Per evitare tutto questo servono tre cose: un orologio **giusto** su ogni apparato (NTP, nel prossimo paragrafo), il **fuso orario** giusto, e marche temporali **complete**.

```
R1-OFFICINA(config)# clock timezone CET 1 0
R1-OFFICINA(config)# clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
R1-OFFICINA(config)# service timestamps log datetime msec localtime show-timezone
R1-OFFICINA(config)# service timestamps debug datetime msec localtime show-timezone
```

- `clock timezone CET 1 0`: il fuso si chiama CET ed è un'ora (e zero minuti) avanti rispetto a UTC.
- `clock summer-time CEST recurring …`: l'ora legale, dall'ultima domenica di marzo alle 2:00 all'ultima domenica di ottobre alle 3:00, come in Italia.
- `service timestamps log datetime msec localtime show-timezone`: nei messaggi metti la data e l'ora (`datetime`) con i millisecondi (`msec`), nell'ora **locale** (`localtime`, altrimenti resta UTC anche con il fuso configurato, con lo stesso effetto visto su `SW-UFFICI`) e scrivi il nome del fuso (`show-timezone`). La seconda riga fa lo stesso per i messaggi di `debug`.

Senza questi comandi, che cosa trovi davanti ai messaggi dipende dal modello e dalla versione: la data e l'ora in UTC, il tempo trascorso dall'accensione (nella forma `1w2d:` o `00:03:12:`), oppure niente. Scrivere i comandi per intero toglie ogni dubbio.

<a id="q-l46-04"></a>
**Ferma e prova · Q-L46-04** · *scelta singola*

Un messaggio di uno switch comincia con `*Mar  1 02:47:10.113:`. Che cosa ti dice l'asterisco?

- **A.** Che il messaggio è molto grave.
- **B.** Che l'ora è in UTC.
- **C.** Che il messaggio è stato ripetuto più volte.
- **D.** Che l'orologio dello switch non è affidabile: non è impostato né sincronizzato.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** La gravità la dice il numero dopo la facility, non l'asterisco.
- **B.** Un'ora in UTC senza asterisco è un'ora giusta, solo in un altro fuso.
- **C.** Le ripetizioni IOS le segnala in altro modo, con un messaggio a parte.
- **D.** Corretta: l'ora non è autorevole. Probabilmente lo switch conta dal suo ultimo riavvio, partito dal 1° marzo convenzionale.

</details>

---

<a id="l46_6"></a>
## 46.6 NTP: tutti con la stessa ora

**NTP** (*Network Time Protocol*) permette a un apparato di chiedere l'ora a un altro, più affidabile, e di regolarsi di continuo, correggendo anche il ritardo con cui i messaggi viaggiano in rete. Usa **UDP**, porta **123** (L22), e su una rete normale tiene gli orologi allineati a pochi millisecondi.

**Lo stratum.** Gli orologi NTP formano una gerarchia, e ogni livello si chiama **stratum**.

- **Stratum 0:** gli orologi di riferimento veri, come un orologio atomico o un ricevitore GPS. Non stanno in rete: sono collegati direttamente a un server.
- **Stratum 1:** i server collegati a un orologio di stratum 0.
- **Stratum 2:** chi prende l'ora da uno stratum 1; e così via, aggiungendo 1 a ogni passaggio, fino a **15**.
- **Stratum 16** vuol dire «non sincronizzato».

Il numero non misura la precisione: dice solo **quanti passaggi** separano un apparato dall'orologio di riferimento. Un numero più basso vuol dire più vicino alla fonte.

<a id="f-l46-03"></a>
**Figura 46.3**

![Gerarchia NTP: orologi di riferimento allo stratum 0, due server pubblici allo stratum 1, il router dell'officina allo stratum 2, switch e server di gestione allo stratum 3. Ogni apparato chiede l'ora a quello sopra di lui.](../figure/L46/F-L46-03.svg)

La gerarchia NTP dell'officina: dai server pubblici a `R1-OFFICINA`, e da lui agli switch e al server di gestione.

**La configurazione dell'officina.** `R1-OFFICINA` prende l'ora da due server pubblici e la dà a tutti gli altri apparati. Su IOS un apparato sincronizzato con NTP risponde da sé alle richieste degli altri: non serve un comando per farlo diventare server.

```
R1-OFFICINA(config)# ntp server 203.0.113.123 prefer
R1-OFFICINA(config)# ntp server 192.0.2.123
```

Due server sono meglio di uno: se uno si guasta, resta l'altro. Se però uno dei due dà un'ora sbagliata, il router non può sapere quale ha ragione: per riconoscere chi sbaglia ne servono almeno tre, meglio quattro. `prefer` indica quale usare quando sono equivalenti. Gli indirizzi sono d'esempio: in un caso vero useresti i server del provider o quelli di un servizio pubblico come quello del progetto *NTP Pool*.

Sugli switch, il server è `R1-OFFICINA`, al suo indirizzo **reale** nella VLAN di gestione, `192.168.10.237` (L42):

```
SW1-UFFICIO(config)# clock timezone CET 1 0
SW1-UFFICIO(config)# clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
SW1-UFFICIO(config)# ntp server 192.168.10.237
SW1-UFFICIO(config)# service timestamps log datetime msec localtime show-timezone
SW1-UFFICIO(config)# logging host 192.168.10.234
SW1-UFFICIO(config)# logging trap informational
```

Lo stesso su `SW2-MAGAZZINO`, `SW3-OFFICINA` e `R2-OFFICINA`. Anche `SRV-GESTIONE` prende l'ora da `R1-OFFICINA`: così il server che riceve i messaggi e gli apparati che li mandano hanno lo stesso orologio.

**La verifica.** NTP impiega qualche minuto a fidarsi di un server. Dopo una decina di minuti:

```
R1-OFFICINA# show ntp associations

  address         ref clock       st   when   poll reach  delay  offset   disp
*~203.0.113.123   .GPS.            1     25     64   377 18.310   0.452  1.210
+~192.0.2.123     .PPS.            1     41     64   377 21.002   0.871  1.502
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

- `*` indica il server **scelto** per sincronizzarsi; `+` un candidato buono, di riserva; `~` che il server è stato configurato a mano.
- `ref clock` è la fonte del server: `.GPS.` e `.PPS.` sono orologi di riferimento, quindi quei server sono stratum 1 (colonna `st`).
- `reach 377` è un registro, in ottale, delle ultime otto risposte: 377 vuol dire «tutte e otto ricevute». `delay` e `offset` sono in millisecondi.

```
R1-OFFICINA# show ntp status
Clock is synchronized, stratum 2, reference is 203.0.113.123
…
reference time is EFBDFB3D.1C28F5C2 (09:14:05.110 CEST Thu Jun 17 2027)
clock offset is 0.4520 msec, root delay is 18.31 msec
…
system poll interval is 64, last update was 25 sec ago.

R1-OFFICINA# show clock detail
09:14:30.512 CEST Thu Jun 17 2027
Time source is NTP
```

La prima riga è quella che conta: **sincronizzato**, stratum **2** (uno in più del server scelto), con il riferimento. Su uno switch vedresti `stratum 3, reference is 192.168.10.237`. E `show clock` senza asterisco, con `Time source is NTP`, chiude il cerchio.

**`ntp master`, in breve.** Il comando `ntp master` (con un numero di stratum facoltativo; senza, vale 8) dice a un apparato: «fidati del tuo orologio interno e fallo da server agli altri». È utile in laboratorio o in una rete isolata, dove non si può raggiungere un server esterno: almeno gli apparati sono d'accordo **fra loro**, anche se l'ora non è quella vera. In una rete collegata a Internet è meglio una fonte vera, come in officina.

> **Nel mondo reale · Un orologio di cui fidarsi.** Un falso server NTP può spostare l'ora di tutta la rete e rendere i log inutili, o far sembrare scaduti certificati e chiavi ancora validi. Per questo NTP permette l'**autenticazione** fra client e server, con chiavi condivise (`ntp authenticate`, `ntp authentication-key`, `ntp trusted-key`), e su IOS si può limitare chi può chiedere l'ora (`ntp access-group`). Il tecnico lo annota per la Parte VIII.

<a id="q-l46-05"></a>
**Ferma e prova · Q-L46-05** · *vero o falso, con motivazione*

«`SW3-OFFICINA` mostra `stratum 3`: quindi il suo orologio è meno preciso di quello di uno switch che mostrasse `stratum 2`.»

<details>
<summary>Riscontro</summary>

**Falso**, o almeno: non è quello che dice lo stratum. Lo stratum conta i **passaggi** dalla fonte di riferimento: `SW3-OFFICINA` è a tre passaggi perché prende l'ora da `R1-OFFICINA`, che è a due. La precisione dipende dal ritardo e dalla sua variabilità sulla rete, che in una LAN sono minimi: `SW3-OFFICINA` sarà quasi certamente entro pochi millisecondi da `R1-OFFICINA`.

</details>

---

<a id="l46_7"></a>
## 46.7 Torniamo alla notte del guasto

<a id="es-l46-01"></a>
**Esempio svolto · ES-L46-01** · tre log, una sola ora

1. **Trova la correzione di ogni orologio.** `RT-BASSANI` è avanti di 6 min 22 s (dal `show clock` del mattino): si **tolgono**. `SW-UFFICI` è in UTC: con l'ora legale si **aggiungono** due ore. `SW-STAMPA` non ha un'ora: per ora lo lasciamo da parte.
2. **Converti i messaggi.** La porta del router verso `SW-STAMPA` cade alle 03:18:52 − 6:22 = **03:12:30**. La porta di `SW-UFFICI` verso `SW-STAMPA` cade alle 01:12:30 + 2 h = **03:12:30**. Stesso istante: le due porte hanno perso il segnale insieme, e l'unica cosa che hanno in comune è `SW-STAMPA`.
3. **Il ritorno.** Il router vede la porta risalire alle 03:22:40 − 6:22 = **03:16:18**; `SW-UFFICI` alle 01:16:18 + 2 h = **03:16:18**. Di nuovo insieme.
4. **Aggancia l'orologio senza ora.** Nel log di `SW-STAMPA` le due porte salgono a `*Mar 1 00:01:47`: è lo **stesso evento**, avvenuto alle 03:16:18. Quindi il suo orologio è ripartito alle 03:16:18 − 1:47 = **03:14:31**, e il messaggio `%SYS-5-RESTART` (`00:00:52`) è delle **03:15:23**.
5. **Scrivi la storia.**

| Ora vera (CEST) | Evento | Fonte |
| --- | --- | --- |
| 03:12:30 | `SW-STAMPA` si spegne: router e `SW-UFFICI` perdono il collegamento con lui | router, `SW-UFFICI` |
| 03:12:31 | il server di stampa perde la macchina | registro del server di stampa |
| 03:14:31 | `SW-STAMPA` riparte (il suo orologio ricomincia dal 1° marzo) | `SW-STAMPA` |
| 03:15:23 | `SW-STAMPA` ha finito di avviarsi: `%SYS-5-RESTART` | `SW-STAMPA` |
| 03:16:18 | i collegamenti tornano | tutti e tre |

**Il ragionamento in breve:** il router non ha colpe. `SW-STAMPA` si è riavviato da solo, senza nessun messaggio prima: tipico di un'interruzione della corrente. Il tecnico ha poi scoperto che `SW-STAMPA` era l'unico apparato collegato a una presa senza gruppo di continuità. Per arrivarci è servito agganciare gli orologi a un evento comune; con NTP e un server syslog sarebbe bastato leggere.

<a id="cg-l46-01"></a>
**Caso guidato · CG-L46-01** · il controllo del mattino

Alle 09:30:00 vere di quella mattina, il tecnico ha lanciato `show clock` sui tre apparati, uno dopo l'altro in pochi secondi. Completa, usando le correzioni dell'esempio.

1. `RT-BASSANI` mostra **____** (CEST).
2. `SW-UFFICI` mostra **____** (UTC).
3. `SW-STAMPA`, ripartito alle 03:14:31, mostra **____**, con un **____** davanti.
4. Un messaggio di `SW-STAMPA` delle `*Mar  1 05:02:10` corrisponde all'ora vera **____**.

<details>
<summary>Riscontro</summary>

1. **09:36:22**: 09:30:00 + 6 min 22 s.
2. **07:30:00**: due ore indietro.
3. **06:15:29** circa (da 03:14:31 a 09:30:00 passano 6 h 15 min 29 s), con un **asterisco** davanti: `*06:15:29 UTC Mon Mar 1 1993` o simile, a seconda del modello. La data è quella convenzionale, non conta.
4. **08:16:41**: 03:14:31 + 5 h 2 min 10 s.

</details>

<a id="ct-l46-01"></a>
**Caso tuo · CT-L46-01** · il primo guasto con l'orologio giusto

Due settimane dopo, in officina, con NTP e il server syslog in funzione, `SRV-GESTIONE` raccoglie questi messaggi (il programma del server scrive il nome dell'apparato davanti al messaggio). Ricorda il triangolo degli switch (L30): `SW1-UFFICIO` Fa0/23 ↔ `SW3-OFFICINA` Gi0/1, `SW2-MAGAZZINO` Fa0/23 ↔ `SW3-OFFICINA` Gi0/2.

```
Jun 30 16:05:41.207 CEST  SW3-OFFICINA  %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to down
Jun 30 16:05:41.209 CEST  SW1-UFFICIO   %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down
Jun 30 16:05:42.208 CEST  SW3-OFFICINA  %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down
Jun 30 16:05:42.211 CEST  SW1-UFFICIO   %LINK-3-UPDOWN: Interface FastEthernet0/23, changed state to down
```

1. Che cosa è successo, e dove?
2. Gli utenti dell'officina hanno perso la rete?
3. Il tecnico propone di mandare al server solo i messaggi di livello `warnings` e più gravi, «per non riempirlo». Quali di queste quattro righe arriverebbero ancora?

<details>
<summary>Soluzione</summary>

1. Alle 16:05:41 si è interrotto il collegamento **fra `SW1-UFFICIO` e `SW3-OFFICINA`**: le due estremità dello stesso cavo cadono a 2 millisecondi l'una dall'altra. Nessun riavvio, nessun messaggio prima: un cavo staccato o danneggiato, oppure un modulo guasto. Con gli orologi sincronizzati non serve nessuna conversione.
2. Con ogni probabilità **no**, o solo per un istante: `SW3-OFFICINA` ha ancora il collegamento con `SW2-MAGAZZINO`, e Rapid PVST+ (L31) fa passare il traffico di là. È il «cavo di sicurezza» di L30 che fa il suo lavoro.
3. Arriverebbero solo le due righe `%LINK-3-UPDOWN` (gravità 3); le `%LINEPROTO-5` (gravità 5) no. Qui bastano, ma per esempio `%SYS-5-CONFIG_I`, chi ha cambiato la configurazione, andrebbe perso: è un messaggio di livello 5 che in officina conviene tenere. Meglio lasciare `informational`.

</details>

---

<a id="l46_8"></a>
## 46.8 Laboratorio: log e orologi in officina

<a id="a-l46-01"></a>
**Attività · A-L46-01** · NTP e syslog verso il server di gestione

Costruisci questa rete e salvala come `L46_syslog_ntp.pkt`. La topologia è semplificata: `R1-OFFICINA` (ISR4331) ha su `G0/0/1` la sola rete di gestione, `192.168.10.237/28`; uno switch `SW1-UFFICIO` (2960) con l'indirizzo di gestione `192.168.10.226`; il server `SRV-GESTIONE` `192.168.10.234` e un computer, `PC-PROVA`, `192.168.10.233`, tutti con maschera /28. Su `G0/0/0`, verso il router `PROVIDER`, c'è il server `NTP-PUBBLICO` `203.0.113.123`, con il servizio NTP attivo; su `R1-OFFICINA` configura anche il PAT, come in L45.

1. Su `SRV-GESTIONE`, scheda *Services*: attiva **SYSLOG**. Su `NTP-PUBBLICO`, scheda *Services* → **NTP**: verifica che il servizio sia attivo.
2. Su `R1-OFFICINA` e su `SW1-UFFICIO`: `show clock`. Annota l'ora e l'eventuale asterisco.
3. Su `R1-OFFICINA`: `clock timezone CET 1 0`, `ntp server 203.0.113.123`, `service timestamps log datetime msec`, `logging host 192.168.10.234`, `logging trap debugging`. Nelle versioni di Packet Tracer precedenti alla 9.2 potresti trovare solo il livello `debugging`; usa quello, che c'è anche nella 9.2: al server va tutto. Su un apparato vero useresti `informational`, come in 46.4.
4. Su `SW1-UFFICIO`: gli stessi comandi, **tranne** `ntp server`. Nelle versioni di Packet Tracer precedenti alla 9.2 il 2960 potrebbe non accettarlo: qui gli darai l'ora a mano, fra poco. (Facoltativo, dalla 9.2: provalo con `ntp server 192.168.10.237`. Che poi si sincronizzi non è certo.)
5. Aspetta qualche minuto (puoi usare *Fast Forward Time*), poi, su `R1-OFFICINA`: `show ntp status`, `show ntp associations` e di nuovo `show clock`. Leggi l'ora di R1 e scrivila sullo switch, dal prompt `#`: per esempio `clock set 10:30:00 15 July 2027`. Confronta `show clock` sui due apparati.
6. Su `SW1-UFFICIO` spegni e riaccendi la porta a cui è collegato `PC-PROVA` (`shutdown`, poi `no shutdown`).
7. Su `SRV-GESTIONE`, *Services* → *SYSLOG*: leggi i messaggi arrivati. Poi `show logging` su `SW1-UFFICIO`.

<details>
<summary>Che cosa aspettarsi</summary>

2. Ore diverse fra i due apparati, con l'asterisco: nessuno dei due ha un orologio sincronizzato.
3. e 4. Nessun messaggio; in alcune versioni compare `%SYS-6-LOGGINGHOST_STARTSTOP`.
5. `R1-OFFICINA`: `Clock is synchronized, stratum 2, reference is 203.0.113.123`. In `show ntp associations` il server scelto ha l'asterisco e stratum 1. `show clock` su R1 mostra l'ora del server. Lo switch ha **quasi** la stessa ora: qualche secondo l'hai perso scrivendo, e da adesso nessuno lo correggerà più. È la differenza fra regolare un orologio e **sincronizzarlo**. Su un 2960 vero basterebbe `ntp server 192.168.10.237`, e leggeresti `stratum 3, reference is 192.168.10.237`.
6. Sulla console: `%LINK-5-CHANGED: Interface FastEthernet0/…, changed state to administratively down`; poi, alla riaccensione, `%LINK-3-UPDOWN` e `%LINEPROTO-5-UPDOWN`. In Packet Tracer il primo dei due può essere `%LINK-5-CHANGED: …, changed state to up`: il senso è lo stesso, guarda lo stato scritto in fondo alla riga.
7. Sul server, gli stessi messaggi con l'indirizzo di `SW1-UFFICIO` e l'ora dell'apparato. L'ora legale automatica (`clock summer-time`, 46.5) non fa parte di questo laboratorio: non contare di trovarla in Packet Tracer.

</details>

<a id="a-l46-02"></a>
**Attività · A-L46-02** · variante senza istruzioni

Questa variante si fa **su carta**: in Packet Tracer le soglie dipendono dalla versione, e non puoi contare sulla soglia della memoria né sui numeri di sequenza. Il tecnico ti chiede, per il vero `R1-OFFICINA`:

1. che la console mostri solo i messaggi di livello `warnings` e più gravi, mentre la memoria tenga quelli di livello `informational` e più gravi;
2. che ogni messaggio abbia un numero di sequenza;
3. che al server vadano gli stessi messaggi della memoria.

Scrivi i comandi e il comando con cui controlli le soglie. Poi spegni con la mente la G0/0/0 (`shutdown`) e riaccendila, e di' dove finisce ciascuno di questi quattro messaggi: `%LINK-5-CHANGED`, `%LINK-3-UPDOWN`, `%LINEPROTO-5-UPDOWN`, e un messaggio di debug (gravità 7).

<details>
<summary>Che cosa aspettarsi</summary>

Comandi: `logging console warnings`, `logging buffered informational` (con o senza dimensione), `logging trap informational`, `service sequence-numbers`. Il controllo è `show logging`: `Console logging: level warnings`, `Buffer logging: level informational`, `Trap logging: level informational`.

| Messaggio | Gravità | Console | Memoria | Server |
| --- | --- | --- | --- | --- |
| `%LINK-5-CHANGED` | 5 | no | sì | sì |
| `%LINK-3-UPDOWN` | 3 | sì | sì | sì |
| `%LINEPROTO-5-UPDOWN` | 5 | no | sì | sì |
| messaggio di debug | 7 | no | no | no |

In memoria ogni riga è preceduta da un numero progressivo. Se ne manca uno, il messaggio può essersi perso, oppure l'apparato può averlo scartato di proposito, per un filtro o un limite di frequenza: il buco è un indizio da controllare, non una prova. Se hai CML o un router vero, prova lì gli stessi comandi.

</details>

---

<a id="l46_9"></a>
## 46.9 Spiegalo con parole tue

<a id="e-l46-01"></a>
**Spiegalo con parole tue · E-L46-01** · *risposta aperta*

Marta ha sentito la storia della tipografia e chiede: «A che cosa ci serve questo server dei log? E perché il tecnico insiste tanto con l'ora?». Rispondi in 5–7 righe, usando le parole messaggio, gravità, server e orologio.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che gli apparati scrivono un **messaggio** per ogni evento, con una **gravità** che dice quanto è serio;
- spiega che i messaggi tenuti nell'apparato si perdono se si spegne, e che il **server** li conserva tutti in un posto solo;
- spiega che senza lo stesso **orologio** non si può mettere in fila che cosa è successo prima e che cosa dopo.

**Esempio:** «Router e switch tengono un diario: ogni volta che succede qualcosa scrivono un messaggio, con un numero che dice quanto è grave. Ma il diario sta nella loro memoria, e se un apparato si spegne lo perde proprio quando servirebbe. Il server lo copia tutto, da tutti gli apparati, in un posto sicuro. L'ora serve perché, dopo un guasto, dobbiamo mettere in fila i messaggi di apparati diversi: se ognuno ha il suo orologio sbagliato, un solo guasto sembra tre. Con NTP tutti hanno la stessa ora, e la storia si legge di seguito.»

</details>

---

<a id="l46_r2"></a>
## Riepilogo

- Messaggio syslog di IOS: (numero di sequenza), **marca temporale**, **`%FACILITY-GRAVITÀ-MNEMONICO`**, descrizione. La facility è il componente che parla (`LINK`, `LINEPROTO`, `SYS`…).
- **Gravità:** 0 emergencies, 1 alerts, 2 critical, 3 errors, 4 warnings, 5 notifications, 6 informational, 7 debugging. Numero basso = più grave. Un livello è una **soglia**: passano quel livello e i più gravi.
- **Destinazioni:** console (`logging console`), sessioni remote (`logging monitor` + `terminal monitor`), memoria (`logging buffered`, persa al riavvio), server (`logging host` + `logging trap`, **UDP 514**, soglia predefinita `informational`). Controllo: `show logging`.
- Un log vale quanto il suo **orologio**. Asterisco = ora non affidabile. `clock timezone`, `clock summer-time`, `service timestamps log datetime msec localtime show-timezone`.
- **NTP**, **UDP 123**: stratum 0 = orologio di riferimento, 1 = server collegato a esso, +1 a ogni passaggio, 16 = non sincronizzato. `ntp server`; `ntp master` solo in reti isolate o in laboratorio. Verifica: `show ntp status`, `show ntp associations` (`*` = server scelto), `show clock detail`.
- In officina: `SRV-GESTIONE` `192.168.10.234` raccoglie i log; `R1-OFFICINA` prende l'ora da due server pubblici e la dà agli switch e al server.

---

<a id="l46_v"></a>
## 46.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L26, L22, L45 e L24. Annota la sicurezza, poi controlla nel paragrafo 46.11.

<a id="v-l46-01"></a>
### V-L46-01 · scelta singola

Qual è la gravità di `%OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/0/2 from FULL to DOWN`?

- **A.** 2, critical
- **B.** 1, alerts
- **C.** 5, warnings
- **D.** 5, notifications

<a id="v-l46-02"></a>
### V-L46-02 · abbinamento

Abbina il livello al suo nome.

| Livello | Nome |
| --- | --- |
| 1. 0 | a. warnings |
| 2. 3 | b. debugging |
| 3. 4 | c. emergencies |
| 4. 7 | d. errors |

<a id="v-l46-03"></a>
### V-L46-03 · scelta singola

Con `logging trap errors`, quali livelli arrivano al server syslog?

- **A.** Solo il 3.
- **B.** Dal 3 al 7.
- **C.** Dallo 0 al 3.
- **D.** Dallo 0 al 4.

<a id="v-l46-04"></a>
### V-L46-04 · riordino

Metti in ordine le parti di un messaggio syslog di IOS, da sinistra a destra.

- **A.** Mnemonico
- **B.** Marca temporale
- **C.** Gravità
- **D.** Descrizione
- **E.** Facility

<a id="v-l46-05"></a>
### V-L46-05 · lettura di un output

```
SW2-MAGAZZINO# show ntp associations

  address         ref clock       st   when   poll reach  delay  offset   disp
*~192.168.10.237  203.0.113.123    2     41     64   377  0.912   0.188  0.944
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

Da chi prende l'ora `SW2-MAGAZZINO`? Che stratum ha il suo server, e quale avrà lui? Da dove prende l'ora il suo server?

<a id="v-l46-06"></a>
### V-L46-06 · trova l'errore

Un collega vuole che al server arrivino anche i messaggi su chi cambia la configurazione (`%SYS-5-CONFIG_I`). Ha scritto:

```
logging host 192.168.10.234
logging trap warnings
```

I messaggi delle interfacce cadute arrivano, quelli delle modifiche no. Perché, e come correggi?

<a id="v-l46-07"></a>
### V-L46-07 · scenario

Due switch hanno l'ora sincronizzata con NTP e lo stesso fuso configurato. I messaggi del primo mostrano `Jun 17 09:14:05.110 CEST`, quelli del secondo `Jun 17 07:14:05.110` per lo stesso evento. Qual è la differenza di configurazione più probabile?

<a id="v-l46-08"></a>
### V-L46-08 · scelta singola

In una rete di laboratorio isolata, senza accesso a Internet, vuoi che tutti gli apparati abbiano almeno la **stessa** ora. Quale comando usi sul router centrale?

- **A.** `ntp master`
- **B.** `ntp server 127.0.0.1`
- **C.** `clock timezone CET 1 0`
- **D.** `service timestamps log datetime`

<a id="v-l46-09"></a>
### V-L46-09 · ripasso L26 · scelta singola

Colleghi un PC acceso a una porta attiva ma libera di uno switch. Quali messaggi compaiono, e in quale ordine?

- **A.** Prima `%LINEPROTO-5-UPDOWN … up`, poi `%LINK-3-UPDOWN … up`.
- **B.** Prima `%LINK-3-UPDOWN … up`, poi `%LINEPROTO-5-UPDOWN … up`.
- **C.** Solo `%LINK-5-CHANGED … administratively down`.
- **D.** Nessuno: collegare un cavo non genera messaggi.

<a id="v-l46-10"></a>
### V-L46-10 · ripasso L22 · scelta singola

Syslog verso il server usa UDP, porta 514. Quale conseguenza ha questa scelta?

- **A.** Ogni messaggio perso viene ritrasmesso.
- **B.** Il server deve aprire una connessione con ogni apparato.
- **C.** Un messaggio perso per strada non viene né segnalato né ripetuto.
- **D.** I messaggi arrivano sempre nell'ordine giusto.

<a id="v-l46-11"></a>
### V-L46-11 · ripasso L45 · scenario

`R1-OFFICINA` fa il PAT con `access-list 1 permit 192.168.10.0 0.0.0.255`. Le richieste NTP di `SW1-UFFICIO` verso `192.168.10.237` vengono tradotte? E quelle di `R1-OFFICINA` verso `203.0.113.123`?

<a id="v-l46-12"></a>
### V-L46-12 · ripasso L24 · scelta singola

Hai configurato NTP, fuso orario e syslog su `SW3-OFFICINA`. Che cosa devi fare perché la configurazione resti dopo un riavvio?

- **A.** Niente: i comandi di configurazione si salvano da soli.
- **B.** `show running-config`.
- **C.** `copy startup-config running-config`.
- **D.** `copy running-config startup-config`.

---

<a id="l46_s"></a>
## 46.11 Soluzioni ragionate

<a id="s-v-l46-01"></a>
### Soluzione V-L46-01

**Risposta corretta: D.**

- **A.** Il numero dopo la facility è 5, non 2.
- **B.** Hai letto il «1» del processo OSPF, che fa parte della descrizione.
- **C.** Il 5 è *notifications*; *warnings* è il 4.
- **D.** Corretta: 5, *notifications*. Un vicino OSPF perso è un evento normale ma significativo.

Rileggi [46.3](#l46_3).

<a id="s-v-l46-02"></a>
### Soluzione V-L46-02

**1–c, 2–d, 3–a, 4–b.**

<a id="s-v-l46-03"></a>
### Soluzione V-L46-03

**Risposta corretta: C.**

- **A.** Il livello è una soglia: comprende anche i più gravi.
- **B.** Hai pensato che il numero più alto fosse il più grave.
- **C.** Corretta: *errors* è il 3, passano 0, 1, 2 e 3.
- **D.** Il 4 è *warnings*, meno grave di *errors*.

Rileggi [46.3](#l46_3).

<a id="s-v-l46-04"></a>
### Soluzione V-L46-04

**Ordine corretto: B, E, C, A, D.**

Marca temporale, poi `%FACILITY-GRAVITÀ-MNEMONICO`, poi la descrizione. Rileggi [46.2](#l46_2).

<a id="s-v-l46-05"></a>
### Soluzione V-L46-05

`SW2-MAGAZZINO` prende l'ora da **`192.168.10.237`**, cioè `R1-OFFICINA` (l'asterisco lo indica come server scelto). Il server ha stratum **2** (colonna `st`), quindi lo switch avrà stratum **3**. `R1-OFFICINA` prende a sua volta l'ora da `203.0.113.123` (colonna `ref clock`). Rileggi [46.6](#l46_6).

<a id="s-v-l46-06"></a>
### Soluzione V-L46-06

Con `logging trap warnings` passano i livelli da 0 a **4**. `%SYS-5-CONFIG_I` è di livello **5**, quindi resta fuori; le interfacce cadute (`%LINK-3`) passano. Correzione: `logging trap notifications` (o `informational`, il valore predefinito). Rileggi [46.4](#l46_4).

<a id="s-v-l46-07"></a>
### Soluzione V-L46-07

Il secondo switch ha `service timestamps log datetime msec` **senza** `localtime` (e senza `show-timezone`): scrive le marche temporali in **UTC** anche se il fuso è configurato. L'effetto è lo stesso di `SW-UFFICI` nella tipografia, dove però mancava anche il fuso. Rileggi [46.5](#l46_5).

<a id="s-v-l46-08"></a>
### Soluzione V-L46-08

**Risposta corretta: A.**

- **A.** Corretta: `ntp master` rende il router una fonte basata sul suo orologio interno; gli altri lo usano con `ntp server`.
- **B.** Chiedere l'ora a sé stessi come client non crea una fonte.
- **C.** Il fuso orario non sincronizza niente.
- **D.** Cambia solo il formato delle marche temporali.

Rileggi [46.6](#l46_6).

<a id="s-v-l46-09"></a>
### Soluzione V-L46-09

**Risposta corretta: B.**

- **A.** Il protocollo di linea (livello 2) non può salire prima del segnale fisico (livello 1).
- **B.** Corretta: prima sale il livello fisico, poi il protocollo di linea.
- **C.** `administratively down` compare quando qualcuno dà `shutdown`, non quando si collega un cavo.
- **D.** Ogni cambio di stato di una porta genera un messaggio.

Rileggi [26.3 in L26](L26_interfacce.md#l26_3).

<a id="s-v-l46-10"></a>
### Soluzione V-L46-10

**Risposta corretta: C.**

- **A.** La ritrasmissione è di TCP.
- **B.** UDP non apre connessioni.
- **C.** Corretta: UDP non ha conferme. Per accorgersi dei buchi aiuta `service sequence-numbers`.
- **D.** UDP non garantisce l'ordine; su una LAN di solito c'è, ma non è garantito.

Rileggi [22.3 in L22](L22_tcp_udp.md#l22_3).

<a id="s-v-l46-11"></a>
### Soluzione V-L46-11

**No, in tutti e due i casi.** Le richieste di `SW1-UFFICIO` non escono dall'interfaccia `ip nat outside`: vanno da una rete interna a un indirizzo del router, e il NAT non entra in gioco. Le richieste di `R1-OFFICINA` partono dal router stesso, già con il suo indirizzo pubblico `198.51.100.37` come origine: non c'è niente da tradurre (come il ping dal router in 45.1). Rileggi [45.5 in L45](L45_nat.md#l45_5).

<a id="s-v-l46-12"></a>
### Soluzione V-L46-12

**Risposta corretta: D.**

- **A.** I comandi cambiano la *running-config*, in memoria: al riavvio si perdono se non li salvi.
- **B.** Mostra la configurazione, non la salva.
- **C.** È la direzione opposta: carica la configurazione salvata in quella in uso.
- **D.** Corretta: copia la configurazione in uso in quella di avvio.

Rileggi [24.6 in L24](L24_ios.md#l24_6).

---

<a id="l46_k"></a>
## 46.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L46-01 | Forma della parte centrale di un messaggio syslog di IOS? | `%FACILITY-GRAVITÀ-MNEMONICO` |
| K-L46-02 | Le otto gravità? | 0 emergencies, 1 alerts, 2 critical, 3 errors, 4 warnings, 5 notifications, 6 informational, 7 debugging |
| K-L46-03 | Frase per ricordarle? | Every Awesome Cisco Engineer Will Need Ice cream Daily |
| K-L46-04 | `logging trap warnings` fa passare…? | I livelli da 0 a 4 |
| K-L46-05 | Porta e trasporto di syslog e di NTP? | Syslog UDP 514; NTP UDP 123 |
| K-L46-06 | Perché i messaggi in memoria non bastano? | Si perdono al riavvio o allo spegnimento dell'apparato |
| K-L46-07 | Che cosa serve per vedere i messaggi in SSH? | `terminal monitor` nella sessione |
| K-L46-08 | Che cosa vuol dire l'asterisco davanti all'ora? | L'orologio non è affidabile (non impostato né sincronizzato) |
| K-L46-09 | Stratum 1 e stratum 16? | Server collegato a un orologio di riferimento; non sincronizzato |
| K-L46-10 | Quale opzione di `service timestamps` scrive l'ora locale? | `localtime` (con `show-timezone` per il nome del fuso) |

---

<a id="l46_f"></a>
## Fonti della lezione

- R. Gerhards, *The Syslog Protocol*, RFC 5424, 2009 (gravità e facility del protocollo).
- C. Lonvick, *The BSD syslog Protocol*, RFC 3164, 2001 (formato tradizionale, UDP 514; resa obsoleta dalla RFC 5424).
- D. Mills e altri, *Network Time Protocol Version 4: Protocol and Algorithms Specification*, RFC 5905, 2010 (stratum, UDP 123).
- D. Reilly, H. Stenn, D. Sibold, *Network Time Protocol Best Current Practices*, RFC 8633, 2019, sezione 3.2 (quanti server usare), https://www.rfc-editor.org/rfc/rfc8633.txt.
- Cisco, *System Management Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*: formato dei messaggi, `logging`, `service timestamps`, soglie predefinite.
- Cisco, *System Management Configuration Guide, Cisco IOS XE 17.x*, capitolo NTP, e *Cisco IOS Basic System Management Command Reference*: `ntp server`, `ntp master` (stratum predefinito 8), `show ntp status`, `show ntp associations`, significato dell'asterisco in `show clock`.
- Cisco, *Cisco IOS Basic System Management Command Reference*, A through M, voce `clock save interval` (data di partenza: 1° marzo 1993 o 2002), https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/bsm/command/bsm-cr-book/m_bsm-cr-a1.html.
- Cisco, *Use Best Practices for Network Time Protocol* (un client può fare da server per gli strati successivi), https://www.cisco.com/c/en/us/support/docs/availability/high-availability/19643-ntpm.html.
- Cisco, *Troubleshoot Port Flaps on Catalyst 9000 Switches* (ordine di `LINK` e `LINEPROTO` nei log), https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9500-series-switches/218397-troubleshoot-port-flaps-on-catalyst-9000.html.
- Cisco, *System Management Configuration Guide, Cisco IOS XE 17.x*, capitolo *Reliable Delivery and Filtering for Syslog* (buchi nei numeri di sequenza dovuti ai filtri), https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_reliable-del-filter-0.html.
- Cisco Networking Academy, attività Packet Tracer 10.3.4 *Configure and Verify NTP* (corso ENSA v7), copia universitaria in https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/ ; attività 8.1.2.5 *Configuring Syslog and NTP*, https://ccna.ilkom.unsri.ac.id/4/course/files/8.1.2.5%20Packet%20Tracer%20-%20Configuring%20Syslog%20and%20NTP%20Instructions.pdf (gli switch si regolano con `clock set`).
- Cisco Packet Tracer, guida in linea: comandi `logging` del router e dello switch, https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm e https://tutorials.ptnetacad.net/help/default/CLI_switchIOS.htm; elenco dei comandi del 2960 (versione 9.2: `ntp server`, `logging trap` con i livelli), https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 5.6.

Gli output sono ricostruiti e abbreviati a scopo didattico. La Tipografia Bassani è inventata. Gli indirizzi dei server NTP pubblici sono d'esempio, presi dai blocchi di documentazione.

---

[← Lezione 45 · NAT e PAT](L45_nat.md) · [Indice](../README.md#indice) · [Lezione 47 · SNMP →](L47_snmp.md)
