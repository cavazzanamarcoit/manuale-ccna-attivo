<a id="l02"></a>
# Lezione 2 · Il tuo laboratorio

*Parte 0 · Prima di cominciare*

| | |
| --- | --- |
| **Durata** | Circa due ore, compreso il tempo per installare Packet Tracer. Puoi dividerla in due sedute: prima i paragrafi 2.2–2.5, sul tuo PC; poi 2.6–2.8, con il simulatore. |
| **Ti serve** | Il tuo computer (Windows, macOS o Linux), una connessione a Internet e un indirizzo e-mail per creare l'account gratuito Cisco. Il quaderno di bordo. |
| **Prima di questa lezione** | [L01 Come usare questo libro](L01_come_usare_il_libro.md) |
| **Esame CCNA v2.0** | Nessun obiettivo diretto. Prepara il terreno per 2.4 (*ping* e diagnosi della connettività), che riprenderai in L21 e L65. |

**Alla fine di questa lezione saprai:**

1. distinguere i tre «laboratori» che userai nel libro: carta e matita, il tuo PC, il simulatore;
2. aprire un terminale sul tuo sistema e leggere il tuo indirizzo IP;
3. usare `ping` e leggerne il risultato: risposta, tempo, perdita;
4. installare Cisco Packet Tracer e costruire la tua prima piccola rete;
5. vedere in simulazione un messaggio che viaggia da un PC all'altro.

---

<a id="l02_1"></a>
## 2.1 Il problema di oggi: «non toccare la rete dell'officina!»

Hai deciso di aiutare Marta, e la prima idea è quella di tutti: mettersi subito a «smanettare» sulla rete dell'officina. Marta ti ferma con un sorriso, ma è seria:

> «Il gestionale non si deve fermare, i preventivi devono uscire e venerdì arriva il commercialista. Prova pure, ma non qui.»

Ha ragione. Nessun professionista impara su una rete che deve funzionare. Gli elettricisti fanno pratica su un pannello di prova, i piloti sul simulatore di volo. A noi serve un **laboratorio**: un posto dove provare, sbagliare, rompere tutto e ricominciare, senza conseguenze.

La buona notizia è che non devi comprare niente. Il laboratorio di questo libro sta tutto nel tuo computer.

<a id="l02_p"></a>
### Prova a indovinare

<a id="p-l02-01"></a>
**Prova a indovinare · P-L02-01** · *previsione*

Stacchi il cavo di rete e spegni il Wi-Fi del tuo computer. Poi gli chiedi di inviare un messaggio di prova (un *ping*) all'indirizzo speciale `127.0.0.1`. Che cosa succede?

- **A.** Errore: senza rete non si può inviare niente.
- **B.** Il messaggio parte e si perde per strada.
- **C.** Arriva una risposta: il messaggio non lascia nemmeno il computer.
- **D.** Il computer si riconnette da solo per inviarlo.

<a id="p-l02-02"></a>
**Prova a indovinare · P-L02-02** · *previsione*

Packet Tracer, il programma che installeremo, è un simulatore di reti. Che cosa ti aspetti che faccia?

- **A.** Ti fa costruire reti virtuali con apparati Cisco simulati, da configurare come quelli veri.
- **B.** Controlla la rete di casa tua e ti dice che cosa non va.
- **C.** È un videogioco a tema reti, senza comandi veri.
- **D.** Serve solo a disegnare gli schemi di rete.

Le risposte arriveranno nei paragrafi 2.5 e 2.6.

<a id="l02_r"></a>
### Cosa ti serve già sapere

<a id="r-l02-01"></a>
**Controllo lampo · R-L02-01**

Prima di guardare un riscontro, che cosa devi fare sempre?

<details>
<summary>Riscontro</summary>

**Rispondere**, almeno scrivendo la lettera o il risultato sul quaderno, e annotare quanto sei sicuro (*sicuro*, *incerto*, *a caso*). Se non ti veniva, rileggi [1.5 in L01](L01_come_usare_il_libro.md#l01_5).

</details>

<a id="r-l02-02"></a>
**Controllo lampo · R-L02-02**

Ieri hai ripassato una carta e hai risposto giusto. In quale scatola va?

<details>
<summary>Riscontro</summary>

Dipende da dove era. Ogni risposta giusta la fa salire di **una** scatola: da «domani» a «fra 3 giorni», da «fra 3 giorni» a «fra 1 settimana», e così via. Se ti sei bloccato, rileggi l'[esempio delle carte in L01](L01_come_usare_il_libro.md#es-l01-01).

</details>

<a id="r-l02-03"></a>
**Controllo lampo · R-L02-03**

Che cosa scrivi sul quaderno di bordo accanto a ogni risposta, oltre alla risposta stessa?

<details>
<summary>Riscontro</summary>

Quanto sei **sicuro**: *sicuro*, *incerto* o *a caso*. Poi, dopo il riscontro, l'esito; e se ti sei bloccato, dove, con quale aiuto e il nuovo tentativo. Rileggi [1.7 in L01](L01_come_usare_il_libro.md#l01_7).

</details>

---

<a id="l02_2"></a>
## 2.2 Tre laboratori

Nel libro userai tre tipi di laboratorio, uno dopo l'altro.

<a id="f-l02-01"></a>
**Figura 2.1**

![Tre riquadri: carta e matita per calcoli e ragionamenti, il proprio PC per osservare una rete vera, il simulatore Packet Tracer per configurare apparati Cisco virtuali.](../figure/L02/F-L02-01.svg)

I tre laboratori del libro: si comincia con carta e matita, si passa al proprio PC, si arriva al simulatore.

| Laboratorio | Che cosa ci fai | Quando |
| --- | --- | --- |
| **Carta e matita** | Conversioni, calcoli sugli indirizzi, schemi, ragionamenti | Soprattutto nelle Parti I–III, ma lo userai sempre |
| **Il tuo PC** | Osservi una rete vera, quella di casa tua: il tuo indirizzo (il «numero civico» del PC nella rete), il tuo gateway (l'apparato che ti collega al resto del mondo, a casa di solito il modem-router), la strada verso Internet. Solo comandi che **guardano**, non che cambiano | Da questa lezione, in tutto il libro |
| **Packet Tracer** | Costruisci reti virtuali con PC e apparati di rete simulati (switch, router: li conoscerai strada facendo) e le configuri come quelle vere | Da questa lezione per un primo assaggio; ogni giorno dalla Parte IV |

> **Sotto il cofano · Altri laboratori.** I professionisti usano anche apparati veri (spesso usati, comprati per pochi euro) e simulatori più potenti, che eseguono il vero software Cisco: Cisco Modeling Labs, GNS3, containerlab. Per il percorso di questo libro non sono necessari. Quando un laboratorio ne avrà bisogno, te lo diremo, con un'alternativa in Packet Tracer.

> **Errore tipico · Fare esperimenti sulla rete di qualcun altro.** La rete dell'ufficio, della scuola o del vicino non è un laboratorio. Anche un comando innocuo, ripetuto o usato male, può disturbare qualcuno; e provare a «entrare» in apparati che non sono tuoi è vietato. In questo libro, sul tuo PC userai solo comandi che **osservano**. Tutto ciò che **modifica** una rete lo farai nel simulatore.

<a id="q-l02-01"></a>
**Ferma e prova · Q-L02-01** · *scelta singola*

Vuoi provare a configurare per la prima volta uno switch Cisco. Dove lo fai?

- **A.** In Packet Tracer.
- **B.** Sullo switch dell'officina, di sera, quando non c'è nessuno.
- **C.** Sul router di casa tua.
- **D.** Su carta e matita.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: nel simulatore puoi sbagliare e ricominciare senza conseguenze.
- **B.** Anche di sera la rete di un'attività deve funzionare, per esempio per i backup o le telecamere. E un errore lo scopriresti lunedì mattina.
- **C.** Il router di casa non è uno switch Cisco, e se lo configuri male resti senza Internet.
- **D.** Carta e matita servono per ragionare e calcolare, ma una configurazione va provata su un apparato, anche simulato.

</details>

---

<a id="l02_3"></a>
## 2.3 Aprire il terminale

Il **terminale** (o *prompt dei comandi*, o *riga di comando*) è una finestra in cui scrivi comandi testuali e il computer ti risponde con del testo. Niente icone, niente menu: all'inizio sembra spartano, ma è lo strumento principale di chi lavora con le reti. Anche gli apparati Cisco si configurano così, come vedrai in L24.

Ecco come aprirlo.

| Sistema | Come si apre |
| --- | --- |
| **Windows** | Premi il tasto **Windows**, scrivi `cmd` e premi **Invio**. Si apre il *Prompt dei comandi*. (Va bene anche *PowerShell*, da solo o dentro l'app *Terminale*: i comandi di questa lezione funzionano allo stesso modo. Più avanti qualche comando funzionerà solo in PowerShell: te lo diremo ogni volta.) |
| **macOS** | Premi **Cmd + Spazio**, scrivi `Terminale` (o `Terminal`) e premi **Invio**. |
| **Linux** | Di solito **Ctrl + Alt + T**, oppure cerca «Terminale» nel menu delle applicazioni. |

Vedrai una riga che finisce con un simbolo come `>`, `%` o `$`, seguito dal cursore che lampeggia. È il **prompt**: il computer aspetta un comando. Nel libro i comandi da scrivere sono in questo carattere: `così`. Si scrivono esattamente come sono e si confermano con **Invio**.

> **Sotto il cofano · Perché proprio il testo?** Un comando testuale si può scrivere in un documento, ripetere identico, inviare a un collega, eseguire su cento apparati insieme con uno script. Con i clic del mouse niente di tutto questo è possibile. È anche per questo che nella Parte IX userai l'automazione: è fatta di comandi.

---

<a id="l02_4"></a>
## 2.4 Il tuo primo comando: chi sono in questa rete?

Ogni dispositivo collegato a una rete ha un **indirizzo IP**, una specie di numero civico che permette agli altri di trovarlo. Che cosa sia esattamente lo scoprirai nella Parte III. Per ora basta sapere che è fatto di **quattro numeri separati da punti**, come `192.168.1.23`, e che possiamo leggerlo.

Scrivi nel terminale il comando adatto al tuo sistema:

| Sistema | Comando |
| --- | --- |
| Windows | `ipconfig` |
| macOS | `ipconfig getifaddr en0` (se non risponde nulla, prova `en1`) |
| Linux | `ip -4 addr` |

Su Windows comparirà un elenco simile a questo. I numeri del tuo PC saranno diversi: questi sono d'esempio.

```text
Scheda LAN wireless Wi-Fi:

   Suffisso DNS specifico per connessione:
   Indirizzo IPv6 locale rispetto al collegamento . : fe80::1c2b:9a4f:6d3e:21a7%12
   Indirizzo IPv4. . . . . . . . . . . . : 192.168.1.23
   Subnet mask . . . . . . . . . . . . . : 255.255.255.0
   Gateway predefinito . . . . . . . . . : 192.168.1.1
```

<a id="f-l02-02"></a>
**Figura 2.2**

![Output del comando ipconfig con tre righe evidenziate: indirizzo IPv4, subnet mask e gateway predefinito, ciascuna con il rimando alla lezione che la spiega.](../figure/L02/F-L02-02.svg)

Le tre righe da cercare: il tuo indirizzo IPv4, la maschera e il gateway. Per ora ti serve soprattutto la prima.

**Attenzione alle schede.** Su Windows l'elenco può contenere molte schede: Ethernet scollegata, Bluetooth, schede virtuali con nomi come «vEthernet» o «VirtualBox». Quella giusta è la scheda che ha anche il **Gateway predefinito** compilato.

Su Linux trovi l'indirizzo nella riga che comincia con `inet`, seguito da una barra e un numero, per esempio `inet 192.168.1.23/24`. **Salta il blocco `lo`**: è il loopback (`127.0.0.1`), di cui parliamo fra poco, non la tua scheda di rete. Su macOS il comando risponde con il solo indirizzo.

Non preoccuparti delle altre righe: impareremo a leggerle una alla volta. Oggi ci basta trovare il nostro indirizzo.

<a id="a-l02-01"></a>
**Attività · A-L02-01** · il tuo indirizzo

1. Apri il terminale e scrivi il comando del tuo sistema.
2. Trova il tuo indirizzo IPv4 e scrivilo sul quaderno di bordo, con la data e il luogo («casa, Wi-Fi»).
3. Se puoi, ripeti da un altro posto (ufficio, biblioteca, con l'hotspot del telefono) e confronta: l'indirizzo è cambiato?

<details>
<summary>Che cosa aspettarsi</summary>

A casa troverai molto probabilmente un indirizzo che comincia con `192.168.`, con `10.` oppure con un numero fra `172.16.` e `172.31.` (per esempio con l'hotspot di alcuni telefoni). Cambiando rete, di solito cambia anche l'indirizzo: è la rete in cui entri ad assegnarlo, come scoprirai in L43. Se trovi un indirizzo che comincia con `169.254.`, il computer non ha ricevuto un indirizzo dalla rete: ne parliamo in L14. Se il comando non trova niente, controlla di essere collegato e, su macOS, prova `en1`.

</details>

<a id="q-l02-02"></a>
**Ferma e prova · Q-L02-02** · *scelta singola*

Su Windows, quale riga dell'output di `ipconfig` contiene l'indirizzo con cui il tuo PC è conosciuto nella rete?

- **A.** Subnet mask
- **B.** Gateway predefinito
- **C.** Indirizzo IPv4
- **D.** Suffisso DNS specifico per connessione

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** La subnet mask dice quanto è grande la rete (L13), non chi sei tu.
- **B.** Il gateway è l'indirizzo di un *altro* apparato, quello che porta fuori dalla tua rete.
- **C.** Giusto.
- **D.** Il suffisso DNS riguarda i nomi (L44), e spesso è vuoto.

</details>

---

<a id="l02_5"></a>
## 2.5 `ping`: «ci sei?»

Il secondo comando è il più usato in assoluto da chi lavora con le reti. Si chiama **ping**, come il suono di un sonar. Il tuo computer invia un piccolo messaggio a un indirizzo e chiede: «ci sei? rispondimi». Se dall'altra parte qualcuno risponde, sai che il messaggio è arrivato e tornato indietro, e quanto tempo ci ha messo.

Proviamo, in tre passi.

**Passo 1. Ping a te stesso.**

| Sistema | Comando |
| --- | --- |
| Windows | `ping 127.0.0.1` |
| macOS e Linux | `ping -c 4 127.0.0.1` |

Su macOS e Linux, senza `-c 4` il ping continua all'infinito: lo fermi con **Ctrl + C**. Windows invia quattro messaggi e si ferma da solo.

Su Windows vedrai qualcosa come:

```text
Esecuzione di Ping 127.0.0.1 con 32 byte di dati:
Risposta da 127.0.0.1: byte=32 durata<1ms TTL=128
Risposta da 127.0.0.1: byte=32 durata<1ms TTL=128
Risposta da 127.0.0.1: byte=32 durata<1ms TTL=128
Risposta da 127.0.0.1: byte=32 durata<1ms TTL=128

Statistiche Ping per 127.0.0.1:
    Pacchetti: Trasmessi = 4, Ricevuti = 4,
    Persi = 0 (0% persi),
Tempo approssimativo percorsi andata/ritorno in millisecondi:
    Minimo = 0ms, Massimo = 0ms, Medio = 0ms
```

Per ora ignora `byte=` e `TTL=`: li capirai più avanti (il TTL in L21).

E ora la risposta a **P-L02-01**: è la **C**. L'indirizzo `127.0.0.1` è speciale: si chiama **loopback** e vuol dire «me stesso». Un messaggio inviato lì non esce mai dal computer: lo spedisce e lo riceve il computer stesso, con o senza cavo. Per questo arriva la risposta anche con il Wi-Fi spento, e in meno di un millisecondo. A che cosa serve, allora? A controllare che il software di rete del computer funzioni. Se fallisse anche questo, il problema sarebbe nel computer, non nella rete. Se avevi risposto **A**, hai pensato che ogni ping debba passare da un cavo; la **B** e la **D** immaginano un viaggio che in realtà non avviene.

**Passo 2. Ping al tuo gateway.** Il gateway è l'apparato che collega la tua rete al resto del mondo: a casa, di solito, il modem-router. Su Windows l'hai trovato con `ipconfig`, alla riga «Gateway predefinito». Su macOS scrivi `route -n get default` e leggi la riga `gateway:`. Su Linux scrivi `ip route` e leggi la riga che comincia con `default`: l'indirizzo dopo `via` è il gateway. Scrivi `ping` seguito da quell'indirizzo, per esempio `ping 192.168.1.1`.

**Passo 3. Ping a un sito.** Prova `ping www.cisco.com` (su macOS e Linux `ping -c 4 www.cisco.com`). Questa volta il messaggio esce dalla tua rete e attraversa Internet.

> **Non spaventarti se…** Su Windows potresti vedere un nome diverso da quello che hai scritto, per esempio qualcosa che finisce con `akamaiedge.net`: molti siti grandi si appoggiano a reti di distribuzione dei contenuti, e risponde un loro server vicino a te. Se le risposte arrivano da un indirizzo pieno di «:», stai usando IPv6 (L18): su Windows puoi scrivere `ping -4 www.cisco.com` per restare su IPv4. Se compare «Impossibile trovare l'host», controlla di essere connesso e di aver scritto bene il nome.

<a id="f-l02-03"></a>
**Figura 2.3**

![Tre ping a distanza crescente: verso sé stessi con l'indirizzo di loopback, verso il router di casa e verso un sito su Internet. Il tempo di risposta cresce con la distanza.](../figure/L02/F-L02-03.svg)

Tre ping, tre distanze: a te stesso (il messaggio non esce dal PC), al gateway (resta in casa), a un sito (attraversa Internet). Più lontano va, più tempo impiega.

**Come si legge il risultato.** Tre cose da guardare:

| Che cosa | Dove la trovi | Che cosa ti dice |
| --- | --- | --- |
| **Risposta** | «Risposta da …» / «bytes from …» | Il messaggio è arrivato ed è tornato |
| **Tempo** | «durata=12ms» / «time=12.3 ms» | Quanto ha impiegato per andare e tornare, in millisecondi (ms) |
| **Perdita** | «Persi = 0 (0% persi)» / «0% packet loss» | Quanti messaggi non sono tornati |

> **Errore tipico · «Il ping non risponde, quindi è spento».** Non è detto. Molti apparati e molti siti **scelgono** di non rispondere ai ping, per sicurezza o per non essere disturbati. Anche Windows, con le impostazioni predefinite, spesso non risponde ai ping che arrivano da altri computer. Un ping che risponde ti dice molto; un ping che **non** risponde ti dice soltanto che non hai ricevuto risposta, e va interpretato. Ci torneremo in L21 e in L65.

<a id="q-l02-03"></a>
**Ferma e prova · Q-L02-03** · *scelta singola*

Il ping a `127.0.0.1` risponde, quello al gateway no. Dove cerchi il problema?

- **A.** Nel software di rete del tuo computer, che non funziona.
- **B.** Fra il PC e il gateway, oppure nel gateway stesso.
- **C.** Su Internet, nel tratto dopo il gateway.
- **D.** Nel sito www.cisco.com, che è spento.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Il loopback risponde: il software di rete del PC funziona.
- **B.** Giusto: il problema sta nel tratto fra PC e gateway (cavo, Wi-Fi) o nel gateway; oppure, come hai visto nel box, il gateway potrebbe semplicemente non rispondere ai ping. Andrà verificato.
- **C.** Il gateway è prima di Internet. Se non lo raggiungi, Internet non è ancora entrata in gioco.
- **D.** Non hai ancora provato il sito: il problema si presenta prima.

</details>

<a id="q-l02-04"></a>
**Ferma e prova · Q-L02-04** · *lettura di un output*

Leggi questo risultato e rispondi: quanti messaggi sono tornati, e in quanto tempo il più lento?

```text
Risposta da 192.168.1.1: byte=32 durata=3ms TTL=64
Risposta da 192.168.1.1: byte=32 durata=2ms TTL=64
Richiesta scaduta.
Risposta da 192.168.1.1: byte=32 durata=15ms TTL=64

Statistiche Ping per 192.168.1.1:
    Pacchetti: Trasmessi = 4, Ricevuti = 3,
    Persi = 1 (25% persi),
```

<details>
<summary>Riscontro</summary>

**Sono tornati 3 messaggi su 4** (25% persi). Il più lento ha impiegato **15 ms**. «Richiesta scaduta» vuol dire che per quel messaggio non è arrivata risposta entro il tempo di attesa. Una perdita occasionale su una rete Wi-Fi non è grave; se si ripete spesso è un sintomo da indagare.

Se hai risposto «4», hai contato le righe e non le risposte: la terza riga non è una risposta.

</details>

---

<a id="l02_6"></a>
## 2.6 Packet Tracer: il simulatore

Ecco la risposta a **P-L02-02**: è la **A**. **Cisco Packet Tracer** è un programma gratuito di Cisco che ti fa costruire reti virtuali: trascini sullo schermo PC, switch, router, server e access point, li colleghi con cavi virtuali e li configuri con gli stessi comandi degli apparati veri. Poi puoi guardare i messaggi viaggiare, uno per uno, al rallentatore. Non controlla la tua rete di casa (**B**). Non è un gioco senza comandi veri (**C**), anche se a volte è divertente come uno. E fa molto più che disegnare schemi (**D**).

Ha dei limiti, li vedremo quando serviranno. Simula molte funzioni degli apparati Cisco, non tutte. Per il percorso CCNA, però, è lo strumento giusto, ed è quello che Cisco stessa usa nei suoi corsi.

### Installazione

La procedura può cambiare leggermente nel tempo; al momento della scrittura (dicembre 2026) funziona così:

1. Vai sul sito ufficiale della **Cisco Networking Academy** (`netacad.com`) e crea un **account gratuito**.
2. Iscriviti al corso gratuito introduttivo dedicato a Packet Tracer (*Getting Started with Cisco Packet Tracer*). Dentro il corso, o nella sezione delle risorse del sito, trovi il link per scaricare il programma.
3. Scegli la versione per il tuo sistema: **Windows**, **macOS** o **Linux** (pacchetto per Ubuntu).
4. Installa il programma come un qualunque altro.
5. Al primo avvio Packet Tracer ti chiede di **accedere** con l'account appena creato.

> **Errore tipico · Scaricare Packet Tracer da siti non ufficiali.** In rete circolano copie «già pronte» o «sbloccate». Evitale: possono contenere programmi dannosi e non ti servono, perché quello ufficiale è gratuito. Scaricalo solo da `netacad.com`.

Se qualcosa non corrisponde a questa descrizione, perché il sito cambia o la versione è più recente, cerca «Packet Tracer» nel sito di Networking Academy: il principio resta lo stesso.

<a id="f-l02-04"></a>
**Figura 2.4**

![Schema della finestra di Packet Tracer con quattro zone: l'area di lavoro al centro, la scelta degli apparati e dei cavi in basso a sinistra, i comandi per passare dal tempo reale alla simulazione in basso a destra.](../figure/L02/F-L02-04.svg)

Le quattro zone di Packet Tracer che userai subito: l'area di lavoro, la scelta degli apparati, i cavi, il passaggio fra tempo reale e simulazione.

---

<a id="l02_7"></a>
## 2.7 La tua prima rete virtuale

Costruiamo insieme la rete più semplice possibile: due PC collegati a uno switch. Uno **switch** è la «ciabatta intelligente» a cui si collegano i dispositivi di una rete locale. Come lavora lo scoprirai in L12; oggi lo usiamo e basta.

<a id="f-l02-05"></a>
**Figura 2.5**

![Due PC, con indirizzi 192.168.1.10 e 192.168.1.11, collegati a uno switch.](../figure/L02/F-L02-05.svg)

Il primo laboratorio: due PC collegati a uno switch, ciascuno con il suo indirizzo.

<a id="es-l02-01"></a>
**Esempio svolto · ES-L02-01** · due PC e uno switch

Segui i passi in Packet Tracer. Ogni passo ha il risultato che dovresti vedere.

1. **Lo switch.** In basso a sinistra scegli la categoria degli switch e trascina nell'area di lavoro uno switch qualunque (per esempio il modello 2960). Compare «Switch0».
2. **I PC.** Scegli la categoria dei dispositivi finali (*End Devices*) e trascina due PC. Compaiono «PC0» e «PC1».
3. **I cavi.** Fra i collegamenti (il fulmine) scegli quello automatico: Packet Tracer sceglierà il cavo giusto. Clicca su PC0, poi su Switch0. Ripeti per PC1. Ai capi di ogni cavo compaiono degli indicatori colorati, dei triangolini o dei pallini a seconda della versione: prima arancioni, poi **verdi**. Verde vuol dire «collegamento attivo». Sul lato dello switch può servire **poco più di mezzo minuto**: lo switch controlla che il nuovo collegamento non crei problemi (lo capirai in L30). Per non aspettare puoi premere *Fast Forward Time*, in basso: ogni volta il tempo simulato avanza di 30 secondi. **Aspetta il verde prima di fare il ping.**
4. **L'indirizzo di PC0.** Clicca su PC0, apri la scheda **Desktop**, poi **IP Configuration**. Scrivi *IPv4 Address* `192.168.1.10` e *Subnet Mask* `255.255.255.0`. Chiudi la finestra: le impostazioni restano salvate.
5. **L'indirizzo di PC1.** Allo stesso modo: `192.168.1.11` e `255.255.255.0`.
6. **Il ping.** Clicca su PC0, scheda **Desktop**, poi **Command Prompt**. Si apre un terminale simulato. Scrivi `ping 192.168.1.11` e premi Invio.
7. **Il risultato.** Vedrai delle righe «Reply from 192.168.1.11». A volte la **prima** richiesta va persa («Request timed out») e le altre tre rispondono. Se rispondono tutte e quattro, va benissimo.
8. **Salva.** Menu *File* → *Save As*, nome `L02_primo_lab.pkt`, nella cartella dove terrai i laboratori del libro. I file `.pkt` non accompagnano il manuale: li costruisci tu, seguendo la descrizione di ogni laboratorio, e li salvi con il nome proposto. Alcuni ti serviranno nelle lezioni dopo.

> **Sotto il cofano · Perché il primo ping a volte va perso?** Prima di inviare il primo messaggio, PC0 deve scoprire una cosa su PC1 con una domanda preliminare a tutta la rete. Mentre aspetta la risposta, la prima richiesta può andare persa. Il meccanismo si chiama ARP e lo vedrai per bene in L20: lì capirai anche perché dal secondo ping in poi tutto va liscio.

<a id="l02_8"></a>
## 2.8 Guardare un messaggio che viaggia

Ora la parte più bella. Packet Tracer ha una **modalità simulazione** in cui il tempo si ferma e puoi seguire i messaggi uno alla volta.

1. In basso a destra passa da **Realtime** a **Simulation**. Si apre il pannello della simulazione, con la lista degli eventi.
2. Apri di nuovo il Command Prompt di PC0 e lancia `ping 192.168.1.11`.
3. Nel pannello della simulazione premi il pulsante per **avanzare di un passo** (*Capture / Forward*). Sull'area di lavoro vedrai una piccola busta muoversi da PC0 allo switch, poi dallo switch a PC1, poi tornare indietro. Il nome del pulsante cambia un po' fra le versioni (*Capture/Forward*, *Capture then Forward*).

   Vedrai anche **altre buste**, che non hai inviato tu: lo switch manda da solo, a intervalli regolari, piccoli messaggi di servizio (STP, CDP), e prima del ping può comparire la domanda ARP di PC0. Li conoscerai più avanti. Per seguire solo il ping, nel pannello della simulazione apri *Edit Filters* e lascia selezionato soltanto **ICMP**, il protocollo usato da ping.
4. Clicca su una busta: Packet Tracer ti mostra che cosa c'è dentro, a livelli. Per ora sembrerà una lingua straniera; entro la Parte III saprai leggerla quasi tutta.
5. Quando hai finito, torna in **Realtime**.

<a id="f-l02-06"></a>
**Figura 2.6**

![Una richiesta di ping parte da PC0, passa dallo switch e arriva a PC1; la risposta torna da PC1 attraverso lo switch fino a PC0.](../figure/L02/F-L02-06.svg)

In modalità simulazione la richiesta di ping va da PC0 allo switch e a PC1; la risposta fa il percorso inverso.

<a id="cg-l02-01"></a>
**Caso guidato · CG-L02-01** · un terzo PC

Aggiungi alla rete un terzo PC.

1. Trascina un PC: diventa **____**. Collegalo allo switch con il cavo automatico e aspetta che i triangolini diventino **____**.
2. Dagli l'indirizzo `192.168.1.12` e la maschera **____**, come gli altri.
3. Da PC2, fai ping a PC0 (indirizzo **____**) e a PC1 (indirizzo **____**).
4. Salva il file.

<details>
<summary>Riscontro</summary>

1. **PC2**; i triangolini diventano **verdi**.
2. Maschera **255.255.255.0**.
3. PC0 è **192.168.1.10**, PC1 è **192.168.1.11**. Entrambi i ping devono rispondere: magari il primo va perso, come hai visto prima. Ricorda di aspettare che gli indicatori di PC2 siano verdi prima di lanciarli.

Se un ping non risponde affatto, controlla di aver scritto bene indirizzo e maschera nell'*IP Configuration*: un errore di battitura è la causa più comune. Controlla anche che i triangolini siano verdi.

</details>

<a id="ct-l02-01"></a>
**Caso tuo · CT-L02-01** · PC2 cambia indirizzo

Cambia l'indirizzo di PC2 in `192.168.2.12`, sempre con maschera 255.255.255.0. **Prima di provare**, scrivi sul quaderno: secondo te il ping da PC2 a PC0 funzionerà? Poi prova e annota il risultato.

<details>
<summary>Soluzione</summary>

**Il ping non funziona**, anche se PC2 è collegato allo stesso switch e il cavo è verde. A seconda della versione, vedrai «Request timed out» o un messaggio di errore.

Perché? Con quella maschera, PC2 considera «vicini» solo gli indirizzi che cominciano con `192.168.2.`, e PC0 (`192.168.1.10`) per lui sta in un'altra rete. Per raggiungere un'altra rete servirebbe un router, che qui non c'è. Lo capirai per bene in L13. Per ora tieni a mente la lezione più importante: **essere collegati allo stesso switch non basta; contano anche gli indirizzi.** Se avevi previsto che funzionasse, perfetto: hai appena fatto la scoperta che motiva un'intera parte del libro. Riporta PC2 a `192.168.1.12` e salva.

</details>

<a id="q-l02-05"></a>
**Ferma e prova · Q-L02-05** · *scelta singola*

In Packet Tracer, che cosa ti dicono i triangolini **verdi** ai capi di un cavo?

- **A.** Che i due apparati hanno indirizzi corretti.
- **B.** Che il ping funzionerà sicuramente.
- **C.** Che il cavo è di tipo automatico.
- **D.** Che il collegamento fisico è attivo.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il colore riguarda il collegamento, non gli indirizzi: in CT-L02-01 i triangolini erano verdi ma il ping falliva.
- **B.** Un collegamento attivo è necessario, ma non basta: servono anche indirizzi coerenti.
- **C.** Il tipo di cavo lo scegli tu; il colore indica lo stato del collegamento.
- **D.** Giusto.

</details>

---

<a id="l02_9"></a>
## 2.9 Spiegalo con parole tue

<a id="e-l02-01"></a>
**Spiegalo con parole tue · E-L02-01** · *risposta aperta*

Marta ti chiede: «Ma perché non provi direttamente sulla nostra rete? Fai prima!». Spiegale in 3–5 righe perché usi un simulatore e che cosa ci fai.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che sulla rete dell'officina un errore avrebbe **conseguenze** (gestionale fermo, preventivi bloccati);
- dice che nel simulatore si può **sbagliare e ricominciare**;
- accenna a che cosa si fa nel simulatore: costruire e configurare reti con apparati simulati, osservare i messaggi.

**Esempio:** «Se sbaglio qualcosa sulla vostra rete, domattina il gestionale non va e i preventivi non si stampano. Nel simulatore costruisco una rete finta con gli stessi apparati e gli stessi comandi, provo, sbaglio, ricomincio quante volte voglio, e vedo anche i messaggi che viaggiano. Quando so esattamente che cosa fare, lo faccio da voi, una volta sola e bene.»

</details>

---

<a id="l02_r2"></a>
## Riepilogo

- I tre laboratori del libro sono **carta e matita**, **il tuo PC** (solo comandi che osservano) e **Packet Tracer** (dove modifichi e rompi senza danni).
- Il **terminale** si apre con `cmd` su Windows, *Terminale* su macOS, Ctrl+Alt+T su Linux.
- `ipconfig` (Windows), `ipconfig getifaddr en0` (macOS) e `ip -4 addr` (Linux) mostrano il tuo **indirizzo IPv4**.
- `ping` chiede «ci sei?». Guarda **risposta**, **tempo** e **perdita**. Su macOS e Linux usa `-c 4` o fermalo con Ctrl+C.
- `127.0.0.1` è il **loopback**: il messaggio non esce dal computer e verifica il software di rete del PC.
- Un ping **senza risposta** non prova che la destinazione sia spenta: molti apparati non rispondono per scelta.
- Packet Tracer si scarica gratis, **solo** da `netacad.com`, con un account Networking Academy.
- In Packet Tracer: triangolini **verdi** = collegamento attivo. La modalità **Simulation** mostra i messaggi passo passo.
- Stesso switch non vuol dire stessa rete: **contano anche gli indirizzi**.

---

<a id="l02_v"></a>
## 2.10 Verifica della lezione

Dieci domande; le ultime tre riguardano la lezione 1. Rispondi a tutte, annota la sicurezza, poi controlla nel paragrafo 2.11.

<a id="v-l02-01"></a>
### V-L02-01 · scelta singola

Su un PC Linux, quale comando mostra il tuo indirizzo IPv4?

- **A.** `ipconfig`
- **B.** `ping 127.0.0.1`
- **C.** `ip -4 addr`
- **D.** `ipconfig getifaddr en0`

<a id="v-l02-02"></a>
### V-L02-02 · vero o falso, con motivazione

«Se il ping a `127.0.0.1` risponde, allora il mio computer è connesso a Internet.»

<a id="v-l02-03"></a>
### V-L02-03 · lettura di un output

Leggi il risultato di un ping su Linux e rispondi: quanti messaggi sono stati inviati, quanti ne sono tornati e qual è la percentuale di perdita?

```text
--- 192.168.1.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 1.912/2.403/3.118/0.451 ms
```

<a id="v-l02-04"></a>
### V-L02-04 · scenario

Fai `ping` a un sito e non ricevi nessuna risposta. Un collega conclude: «Il sito è spento». Valuta la conclusione e proponi un controllo utile.

<a id="v-l02-05"></a>
### V-L02-05 · scelta multipla (più risposte giuste)

Quali di queste attività sono adatte al laboratorio «il tuo PC»? Seleziona tutte le risposte corrette.

- **A.** Leggere il tuo indirizzo IP.
- **B.** Fare ping al tuo gateway.
- **C.** Provare a configurare lo switch dell'ufficio.
- **D.** Fare ping a `127.0.0.1`.
- **E.** Cambiare le impostazioni del modem-router di casa «per vedere che succede».

<a id="v-l02-06"></a>
### V-L02-06 · riordino

Metti in ordine i passi per costruire e provare la rete di ES-L02-01.

- **A.** Assegnare indirizzo e maschera ai PC.
- **B.** Trascinare lo switch e i PC nell'area di lavoro.
- **C.** Lanciare `ping` dal Command Prompt di un PC.
- **D.** Collegare i PC allo switch e attendere i triangolini verdi.

<a id="v-l02-07"></a>
### V-L02-07 · trova l'errore

Un collega descrive così il suo laboratorio: «Ho collegato PC0 (`192.168.1.10`, maschera 255.255.255.0) e PC1 (`192.168.10.11`, maschera 255.255.255.0) allo stesso switch, i cavi sono verdi ma il ping non va. Dev'essere rotto lo switch». Dov'è più probabilmente l'errore?

<a id="v-l02-08"></a>
### V-L02-08 · ripasso L01 · scelta singola

Quale di queste abitudini sfrutta l'**effetto di spaziatura**?

- **A.** Ripassare le carte dopo 1, 3, 7 e 14 giorni.
- **B.** Fare 20 esercizi uguali di fila.
- **C.** Rileggere la lezione appena finita.
- **D.** Studiare tre ore la sera prima della verifica.

<a id="v-l02-09"></a>
### V-L02-09 · ripasso L01 · scelta singola

Una settimana fa, nella verifica di L01, hai sbagliato V-L01-04 e poi hai letto la soluzione. Oggi che cosa ti conviene fare con quella domanda?

- **A.** Rileggere la soluzione ragionata.
- **B.** Saltarla: la soluzione l'hai già vista.
- **C.** Copiare la soluzione tre volte sul quaderno.
- **D.** Rifarla a libro chiuso, poi controllare.

<a id="v-l02-10"></a>
### V-L02-10 · ripasso L01 · risposta aperta

Prima del ping di CT-L02-01 ti abbiamo chiesto di scrivere una previsione. Quale principio di L01 stavamo applicando, e perché aiuta anche se la previsione era sbagliata?

---

<a id="l02_s"></a>
## 2.11 Soluzioni ragionate

<a id="s-v-l02-01"></a>
### Soluzione V-L02-01

**Risposta corretta: C.**

- **A.** `ipconfig` è il comando di Windows.
- **B.** `ping 127.0.0.1` verifica il software di rete, ma non mostra il tuo indirizzo.
- **C.** Corretta.
- **D.** È il comando per macOS.

<a id="s-v-l02-02"></a>
### Soluzione V-L02-02

**Falso.** `127.0.0.1` è il **loopback**: il messaggio non esce dal computer. La risposta dimostra solo che il software di rete del PC funziona; non dice nulla sul collegamento, sul gateway o su Internet. Per quelli servono un ping al gateway e uno verso l'esterno. Rileggi [2.5](#l02_5).

<a id="s-v-l02-03"></a>
### Soluzione V-L02-03

**4 inviati, 4 tornati, 0% di perdita.** L'ultima riga riporta i tempi di andata e ritorno: minimo, medio e massimo (circa 1,9, 2,4 e 3,1 ms) e quanto variano. Non ti serviva per rispondere, ma è utile saperla trovare.

<a id="s-v-l02-04"></a>
### Soluzione V-L02-04

La conclusione **non è dimostrata**. Molti siti scelgono di non rispondere ai ping. Inoltre il problema potrebbe essere sulla tua strada: il tuo collegamento, il tuo gateway, la tua connessione a Internet.

**Controlli utili:**
- prova ad aprire il sito con il browser: se si apre, è acceso, semplicemente non risponde ai ping;
- fai ping al tuo gateway e a un altro sito, per capire se il problema è tuo o di quel sito.

Una buona risposta propone almeno un controllo che **distingua** fra le spiegazioni possibili.

<a id="s-v-l02-05"></a>
### Soluzione V-L02-05

**Risposte corrette: A, B, D.**

- **A.** Corretta: è un comando che osserva.
- **B.** Corretta: il ping al tuo gateway è innocuo e utile.
- **C.** La rete dell'ufficio non è il tuo laboratorio: le configurazioni si provano nel simulatore.
- **D.** Corretta.
- **E.** Cambiare le impostazioni del router di casa «per vedere che succede» può lasciarti senza Internet. Le modifiche si fanno in Packet Tracer.

<a id="s-v-l02-06"></a>
### Soluzione V-L02-06

**Ordine corretto: B, D, A, C** (va bene anche **B, A, D, C**). Gli indirizzi (A) si possono assegnare prima o dopo aver collegato i cavi (D). Gli apparati però vanno prima trascinati nell'area di lavoro (B), e il ping viene sempre per ultimo (C), quando tutto è pronto.

<a id="s-v-l02-07"></a>
### Soluzione V-L02-07

L'errore è quasi certamente negli **indirizzi**: PC0 è `192.168.1.10` e PC1 `192.168.10.11`. Con quella maschera i due PC si considerano in reti diverse (`192.168.1.` e `192.168.10.`), proprio come in CT-L02-01. Probabilmente è un errore di battitura: l'indirizzo voluto era `192.168.1.11`. Lo switch non c'entra: i cavi verdi dicono che il collegamento è attivo.

<a id="s-v-l02-08"></a>
### Soluzione V-L02-08

**Risposta corretta: A.**

- **A.** Corretta: ripassi distribuiti a intervalli crescenti.
- **B.** È il contrario del **mescolare**, e non c'entra con la spaziatura.
- **C.** Rileggere subito è riconoscimento, non spaziatura.
- **D.** È il «ripassone» concentrato: l'opposto della spaziatura.

Se ti sei bloccato, rileggi [1.6 in L01](L01_come_usare_il_libro.md#l01_6).

<a id="s-v-l02-09"></a>
### Soluzione V-L02-09

**Risposta corretta: D.**

- **A.** Rileggere la soluzione è riconoscimento: ti sembrerà chiara, ma non sai se sapresti rispondere da solo.
- **B.** Aver visto la soluzione non vuol dire saperla: è la trappola del riconoscimento.
- **C.** Copiare tiene gli occhi sul testo: non ti obbliga a ricordare.
- **D.** Corretta: è richiamo, a distanza di giorni. È proprio il nuovo tentativo che annoti sul quaderno.

Se ti sei bloccato, rileggi [1.5](L01_come_usare_il_libro.md#l01_5) e [1.7](L01_come_usare_il_libro.md#l01_7) in L01.

<a id="s-v-l02-10"></a>
### Soluzione V-L02-10

È il principio della **previsione**: rispondere prima di avere la risposta. Aiuta anche quando è sbagliata, perché poi guardi il risultato *cercando* la risposta e lo **confronti** con la tua idea: è quel confronto («pensavo funzionasse, invece no: perché?») a lasciare il segno. Una buona risposta cita anche la curiosità che la previsione crea per la spiegazione di L13.

---

<a id="l02_k"></a>
## 2.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L02-01 | Quali sono i tre laboratori del libro? | Carta e matita, il tuo PC (solo comandi che osservano), Packet Tracer |
| K-L02-02 | Comando per vedere il tuo indirizzo IP su Windows, macOS e Linux? | `ipconfig`; `ipconfig getifaddr en0`; `ip -4 addr` |
| K-L02-03 | Che cosa chiede un ping? | «Ci sei?»: invia un messaggio e attende la risposta, misurando il tempo |
| K-L02-04 | Che cos'è 127.0.0.1? | Il loopback: «me stesso». Il messaggio non esce dal computer |
| K-L02-05 | Tre cose da leggere nel risultato di un ping? | Risposta, tempo (ms), perdita (%) |
| K-L02-06 | Un ping senza risposta prova che la destinazione è spenta? | No: molti apparati non rispondono per scelta, o il problema è sulla strada |
| K-L02-07 | In Packet Tracer, che cosa indicano i triangolini verdi? | Collegamento fisico attivo (non che gli indirizzi siano giusti) |
| K-L02-08 | Da dove si scarica Packet Tracer? | Solo da netacad.com, con un account gratuito Networking Academy |

---

<a id="l02_f"></a>
## Fonti della lezione

- Cisco Networking Academy, *Resource Hub* (<https://www.netacad.com/resources/lab-downloads>) e *Cisco Packet Tracer Download and Installation Instructions* (2026): Packet Tracer 9.2.0 per Windows 11, macOS 12 o successivo e Ubuntu 22.04, 24.04 e 26.04; per scaricare e al primo avvio serve l'accesso con l'account. Consultate il 22/12/2026.
- Cisco Networking Academy, *Cisco Packet Tracer*, <https://www.netacad.com/learning-collections/cisco-packet-tracer?courseLang=en-US>: programma e corso introduttivo gratuiti.
- Cisco Networking Academy, guida in linea di Packet Tracer, domande frequenti, <https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm>: attesa di STP, messaggi inviati da soli da router e switch.
- Cisco Networking Academy, guida in linea di Packet Tracer, *Realtime Mode*, <https://tutorials.ptnetacad.net/help/default/mode_realtime.htm>: *Fast Forward Time*.
- J. Postel, *Internet Control Message Protocol*, RFC 792, 1981: messaggi Echo Request ed Echo Reply usati da ping.
- *Special-Purpose IP Address Registries*, RFC 6890, 2013: 127.0.0.0/8 come blocco di loopback.
- Microsoft, documentazione dei comandi `ipconfig` e `ping`; pagine di manuale `ip(8)` e `ping(8)` per Linux; `ipconfig(8)` per macOS; `ipconfig(8)` di macOS (sorgenti pubblicati da Apple).

Gli output sono esempi costruiti per la lezione: indirizzi, tempi e nomi delle schede del tuo computer saranno diversi.

---

[← Lezione 1 · Come usare questo libro (e come si impara davvero)](L01_come_usare_il_libro.md) · [Indice](../README.md#indice) · [Lezione 3 · Che cos'è una rete →](L03_che_cos_e_una_rete.md)
