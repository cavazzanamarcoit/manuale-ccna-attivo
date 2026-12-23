<a id="l20"></a>
# Lezione 20 · ARP: dall'IP al MAC

*Parte III · Indirizzi e destinazioni*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza. La pausa naturale è dopo il paragrafo 20.4. |
| **Ti serve** | Quaderno. Per l'attività 20.7, Packet Tracer e il terminale. |
| **Prima di questa lezione** | [L12 Come uno switch impara e inoltra](L12_switch.md) (broadcast e tabella MAC) e [L13 IPv4](L13_ipv4.md) (decisione locale o remota, gateway). |
| **Esame CCNA v2.0** | Base per 1.3 e 2.4: il legame fra indirizzo IP e MAC, la tabella ARP, che cosa cambia e che cosa resta in un pacchetto che attraversa un router. |

**Alla fine di questa lezione saprai:**

1. spiegare **perché** serve ARP: chi conosce l'IP deve scoprire il MAC;
2. descrivere una **richiesta ARP** (in broadcast) e una **risposta ARP** (in unicast), con i loro campi;
3. prevedere **a chi** un host chiede il MAC: al destinatario se è locale, al **gateway** se è remoto;
4. leggere la **tabella ARP** di un PC e sapere quanto durano le sue righe, sui PC e sugli apparati Cisco;
5. spiegare che cosa cambia a ogni salto (i MAC) e che cosa resta uguale (gli IP).

---

<a id="l20_1"></a>
## 20.1 Il problema di oggi: il primo messaggio della giornata

Il tecnico, quello curioso della cattura di L11, ha lasciato a Marta un regalo: un piccolo programma che registra i frame del suo PC appena acceso. Ogni mattina, quando Marta manda la prima stampa della giornata, il registro mostra **due righe** prima del documento vero e proprio:

| N. | Origine | Destinazione | Tipo | Contenuto |
| --- | --- | --- | --- | --- |
| 1 | `00:1a:2b:3c:4d:5e` | `ff:ff:ff:ff:ff:ff` | ARP | Chi ha 192.168.10.31? Rispondi a 192.168.10.23 |
| 2 | `a4:5e:60:0b:3c:9f` | `00:1a:2b:3c:4d:5e` | ARP | 192.168.10.31 è a4:5e:60:0b:3c:9f |
| 3 | `00:1a:2b:3c:4d:5e` | `a4:5e:60:0b:3c:9f` | IPv4 | (il documento per la stampante) |

> «Ogni mattina, prima di stampare, il mio PC fa una domanda a tutti e la stampante risponde. Poi per il resto della giornata non lo fa più. Che cos'è questo rito?»

È **ARP**, e l'hai già incontrato senza saperlo: è il motivo per cui in L02 il primo ping a volte andava perso. Oggi capisci perché esiste, che cosa chiede, e perché il «rito» non si ripete a ogni stampa.

<a id="l20_p"></a>
### Prova a indovinare

<a id="p-l20-01"></a>
**Prova a indovinare · P-L20-01** · *previsione*

Il PC di Marta (`192.168.10.23/24`) deve mandare un pacchetto al sito del fornitore, `203.0.113.80`. Di chi chiede il MAC con ARP?

- **A.** Del gateway, `192.168.10.1`.
- **B.** Del server del fornitore, `203.0.113.80`.
- **C.** Di nessuno: per le destinazioni remote ARP non serve.
- **D.** Del server DNS.

<a id="p-l20-02"></a>
**Prova a indovinare · P-L20-02** · *previsione*

Un pacchetto va dal PC di Marta a un server su Internet, attraversando la scatoletta e molti altri router. Durante il viaggio, che cosa resta uguale?

- **A.** Gli indirizzi MAC di origine e destinazione.
- **B.** Sia i MAC sia gli IP.
- **C.** Gli indirizzi IP di origine e destinazione (salvo il NAT).
- **D.** Né i MAC né gli IP.

Le risposte arriveranno nei paragrafi 20.4 e 20.5.

<a id="l20_r"></a>
### Cosa ti serve già sapere

<a id="r-l20-01"></a>
**Controllo lampo · R-L20-01**

Che cosa fa uno switch con un frame la cui destinazione è `ff:ff:ff:ff:ff:ff`?

<details>
<summary>Riscontro</summary>

Lo **inonda** su tutte le porte tranne quella di ingresso. Rileggi [12.3 in L12](L12_switch.md#l12_3).

</details>

<a id="r-l20-02"></a>
**Controllo lampo · R-L20-02**

Un host con destinazione remota: nel frame, quale MAC di destinazione mette?

<details>
<summary>Riscontro</summary>

Quello del **gateway**. L'IP di destinazione nel pacchetto resta quello finale. Rileggi [13.5 in L13](L13_ipv4.md#l13_5).

</details>

---

<a id="l20_2"></a>
## 20.2 Il buco fra due indirizzi

Riassumiamo che cosa sa il PC di Marta quando deve stampare:

- l'**IP** della stampante, `192.168.10.31`: l'ha scritto il tecnico nel PC, quando ha installato la stampante;
- che la stampante è **locale** (L13): va consegnata direttamente;
- che per consegnare sulla rete locale serve un **frame**, e un frame ha bisogno del **MAC** di destinazione (L11).

Ma il MAC della stampante, il PC **non lo sa**. Nessuno gliel'ha scritto. L'IP è un indirizzo logico, deciso da chi gestisce la rete; il MAC è nella scheda. Serve un modo per passare dal primo al secondo.

Questo modo è **ARP** (*Address Resolution Protocol*): «io conosco l'IP, chi sa dirmi il MAC?». È un protocollo piccolissimo, che vive fra il livello 2 e il livello 3: viaggia dentro un frame Ethernet, con il campo Tipo **`0x0806`** (L11), e non dentro un pacchetto IP.

---

<a id="l20_3"></a>
## 20.3 Richiesta e risposta

ARP funziona con due messaggi.

**La richiesta** (*ARP request*). Il PC non sa a chi chiedere, quindi chiede **a tutti**: il frame ha come destinazione il **broadcast** `ff:ff:ff:ff:ff:ff`. Dentro c'è scritto, in sostanza: «Sono `192.168.10.23`, il mio MAC è `00:1a:2b:3c:4d:5e`. Chi ha `192.168.10.31`?».

**La risposta** (*ARP reply*). Tutti ricevono la richiesta (lo switch la inonda), tutti la aprono, ma **risponde solo** chi ha l'IP richiesto. La stampante risponde **solo al PC**, in **unicast**: conosce già il suo MAC, perché era scritto nella richiesta. «`192.168.10.31` sono io, il mio MAC è `a4:5e:60:0b:3c:9f`».

<a id="t-l20-01"></a>
**Tabella 20.1 · T-L20-01** · i campi principali di ARP

| Campo | Richiesta | Risposta |
| --- | --- | --- |
| Operazione | 1 (richiesta) | 2 (risposta) |
| MAC del mittente | `00:1a:2b:3c:4d:5e` (PC) | `a4:5e:60:0b:3c:9f` (stampante) |
| IP del mittente | `192.168.10.23` | `192.168.10.31` |
| MAC del destinatario | `00:00:00:00:00:00` (sconosciuto: è proprio la domanda) | `00:1a:2b:3c:4d:5e` |
| IP del destinatario | `192.168.10.31` | `192.168.10.23` |
| **Frame:** MAC di destinazione | `ff:ff:ff:ff:ff:ff` (broadcast) | `00:1a:2b:3c:4d:5e` (unicast) |

Nota due dettagli: nella richiesta il campo «MAC del destinatario» è tutto a zero, perché è quello che si sta chiedendo; e il **frame** che porta la richiesta è in broadcast, mentre il frame della risposta è in unicast.

<a id="f-l20-01"></a>
**Figura 20.1**

![Il PC di Marta manda una richiesta ARP in broadcast: lo switch la consegna a tutti, ma risponde solo la stampante, con una risposta unicast che contiene il suo MAC. Il PC salva la corrispondenza fra IP e MAC nella sua tabella ARP e invia il documento direttamente alla stampante.](../figure/L20/F-L20-01.svg)

La richiesta ARP va a tutti in broadcast; risponde solo chi ha l'IP cercato, in unicast. Intanto lo switch impara le posizioni di entrambi.

<a id="q-l20-01"></a>
**Ferma e prova · Q-L20-01** · *scelta multipla (più risposte giuste)*

Quali affermazioni su ARP sono vere? Seleziona tutte le risposte corrette.

- **A.** La richiesta ARP viaggia in un frame broadcast.
- **B.** La risposta ARP viaggia in un frame broadcast.
- **C.** Tutti i dispositivi della rete ricevono la richiesta, ma risponde solo chi ha l'IP cercato.
- **D.** ARP viaggia dentro un pacchetto IPv4.
- **E.** Il campo Tipo del frame che porta ARP vale `0x0806`.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta.
- **B.** La risposta è unicast: il mittente della richiesta è noto.
- **C.** Corretta.
- **D.** ARP sta direttamente nel frame Ethernet, senza intestazione IP.
- **E.** Corretta.

</details>

---

<a id="l20_4"></a>
## 20.4 La tabella ARP, e a chi si chiede

Fare una domanda a tutti per ogni pacchetto sarebbe uno spreco. Così ogni dispositivo tiene una **tabella ARP** (o *cache* ARP): l'elenco delle corrispondenze IP → MAC che ha scoperto di recente. Prima di chiedere, guarda lì. Se trova la riga, usa subito il MAC; se non la trova, chiede.

Le righe non restano per sempre: scadono, perché un dispositivo può cambiare scheda o indirizzo. Sui PC durano da pochi secondi a diversi minuti, a seconda del sistema e di quanto vengono usate; sugli apparati Cisco, per impostazione predefinita, **4 ore**.

Ecco spiegato il «rito» di Marta: al mattino la tabella ARP del suo PC è vuota (il PC è stato spento), la prima stampa provoca una richiesta, e per il resto della giornata il PC non riparte da zero: quando la riga della stampante invecchia, il sistema può ricontrollarla con una domanda rivolta **solo** alla stampante, non a tutti (Linux, per esempio, comincia così). Ed ecco perché in L02 il primo ping a volte va perso: mentre PC0 aspetta la risposta ARP, la prima richiesta di ping può andare persa.

**A chi si chiede?** Qui torna la decisione di L13.

- Destinazione **locale** → ARP per l'IP **del destinatario**.
- Destinazione **remota** → ARP per l'IP **del gateway**. Il PC non ha bisogno del MAC del server lontano (e non potrebbe nemmeno ottenerlo: il broadcast non attraversa i router). Ha bisogno del MAC del primo «postino», il gateway.

Ecco la risposta a **P-L20-01**: è la **A**. Il PC chiede il MAC del **gateway**, `192.168.10.1`. Una richiesta per `203.0.113.80` (**B**) non riceverebbe risposta: nessuno nella rete locale ha quell'IP. ARP serve anche per le destinazioni remote (**C**), solo che riguarda il gateway. E il DNS (**D**) traduce nomi in IP, non IP in MAC (L44).

<a id="es-l20-01"></a>
**Esempio svolto · ES-L20-01** · tre destinazioni, tre ragionamenti

Il PC di Marta (`192.168.10.23/24`, gateway `192.168.10.1`) è appena stato acceso e ha la tabella ARP vuota. Manda tre pacchetti, uno dopo l'altro.

| Destinazione | Locale o remota? | ARP per… | Frame: MAC di destinazione | Pacchetto: IP di destinazione |
| --- | --- | --- | --- | --- |
| Server gestionale `192.168.10.10` | locale | `192.168.10.10` | MAC del server | `192.168.10.10` |
| Sito del fornitore `203.0.113.80` | remota | `192.168.10.1` | MAC della scatoletta | `203.0.113.80` |
| Server degli aggiornamenti `198.51.100.20` | remota | **nessuna richiesta**: il MAC del gateway è già in tabella | MAC della scatoletta | `198.51.100.20` |

Dopo i tre pacchetti, la tabella ARP ha **due** righe: il server del gestionale e il gateway. Nessuna riga per i server su Internet.

**Il ragionamento in breve:** prima la decisione locale/remota; poi l'ARP per il destinatario o per il gateway; prima di chiedere, la tabella.

<a id="cg-l20-01"></a>
**Caso guidato · CG-L20-01** · la stazione di diagnosi con il gateway sbagliato

Ricordi la stazione di diagnosi di L13 (`192.168.10.40/24`, gateway sbagliato `192.168.1.1`)? Completa.

1. Per mandare un pacchetto su Internet, la stazione decide che la destinazione è **____** e deve fare ARP per **____**.
2. Ma `192.168.1.1` è, per lei, nella sua rete? **____**.
3. Che cosa succede dipende dal sistema: può fermarsi prima ancora di mandare la richiesta ARP, oppure mandarla. Ma nella rete dell'officina **____** ha l'indirizzo `192.168.1.1`. In entrambi i casi alla stazione manca **____** del gateway.

<details>
<summary>Riscontro</summary>

1. **Remota**; ARP per **il gateway, `192.168.1.1`**.
2. **No**: `192.168.1.1` AND 255.255.255.0 = `192.168.1.0`, diverso da `192.168.10.0`.
3. **Nessuno** ha quell'indirizzo, quindi manca **il MAC** del gateway: senza, i pacchetti per Internet non partono. Un router con il *proxy ARP* attivo può rispondere lo stesso e mascherare l'errore ([37.6 in L37](L37_statiche_ipv4.md#l37_6)), ma il gateway va corretto comunque.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: perché la risposta ARP è unicast? Per una destinazione remota, di chi si chiede il MAC?

---

<a id="l20_5"></a>
## 20.5 Che cosa cambia a ogni salto

Seguiamo un pacchetto dal PC di Marta a un server su Internet, passando dalla scatoletta e da un router del provider.

<a id="t-l20-02"></a>
**Tabella 20.2 · T-L20-02** · gli indirizzi a ogni tratto

| Tratto | MAC origine | MAC destinazione | IP origine | IP destinazione |
| --- | --- | --- | --- | --- |
| PC → scatoletta | PC di Marta | scatoletta (lato ufficio) | `192.168.10.23` | `203.0.113.80` |
| scatoletta → router del provider | scatoletta (lato linea) | router del provider | `198.51.100.37` (NAT, L45) | `203.0.113.80` |
| … altri router … | cambiano a ogni tratto | cambiano a ogni tratto | `198.51.100.37` | `203.0.113.80` |

Ecco la risposta a **P-L20-02**: è la **C**. Gli **IP** restano gli stessi per tutto il viaggio: dicono da dove viene e dove va il pacchetto. I **MAC** invece cambiano a **ogni** tratto (**A** e **B** sono sbagliate): ogni router, come hai visto in L07, toglie il frame che ha ricevuto e ne costruisce uno nuovo, con il proprio MAC come origine e il MAC del prossimo apparato come destinazione (scoperto, se serve, con ARP). Non cambia tutto (**D**).

L'unica eccezione per gli IP è il **NAT** della scatoletta (L14, L45): l'IP di origine privato viene sostituito con quello pubblico al primo passaggio verso Internet. Da lì in poi resta uguale.

<a id="f-l20-02"></a>
**Figura 20.2**

![Un pacchetto viaggia dal PC a un server attraverso più router. A ogni router il frame esterno viene sostituito con uno nuovo, con indirizzi MAC diversi; gli indirizzi IP del pacchetto restano gli stessi, salvo l'origine sostituita dal NAT nel modem-router.](../figure/L20/F-L20-02.svg)

Il pacchetto IP attraversa i router con gli stessi indirizzi IP; il frame che lo avvolge viene rifatto a ogni tratto, con MAC nuovi.

<a id="q-l20-02"></a>
**Ferma e prova · Q-L20-02** · *scelta singola*

Un frame esce dalla scatoletta verso il router del provider, portando un pacchetto per `203.0.113.80`. Qual è il suo MAC di destinazione?

- **A.** Il MAC del server `203.0.113.80`.
- **B.** Il MAC del PC di Marta.
- **C.** `ff:ff:ff:ff:ff:ff`.
- **D.** Il MAC del router del provider.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il server è molti router più in là: il frame arriva solo al prossimo.
- **B.** È l'origine del primo tratto, non la destinazione di questo.
- **C.** Il broadcast si usa per la richiesta ARP, non per consegnare il pacchetto.
- **D.** Giusto: il MAC del **prossimo** apparato sulla strada.

</details>

---

<a id="l20_6"></a>
## 20.6 Curiosità utili: ARP gratuito e conflitti

**ARP gratuito** (*gratuitous ARP*). Un dispositivo, appena acceso o quando cambia indirizzo, può mandare una richiesta ARP **per il proprio IP**. Non si aspetta risposta: serve ad annunciare a tutti «ora `192.168.10.31` è a questo MAC», così le tabelle degli altri si aggiornano. Se invece qualcuno **risponde**, vuol dire che quell'IP è già usato da un altro dispositivo: è un **conflitto di indirizzi**, e il sistema avvisa (Windows mostra un messaggio di «conflitto di indirizzi IP»).

**Un IP, due MAC.** Se nella tabella ARP vedi l'IP del gateway cambiare MAC continuamente, o un altro dispositivo comparire con lo stesso MAC del gateway, c'è qualcosa che non va: un conflitto di indirizzi, o qualcuno che **finge** di essere il gateway per intercettare il traffico (*ARP spoofing*). Le difese, come il *Dynamic ARP Inspection* degli switch Cisco, le vedrai nella Parte VIII.

**E IPv6?** In IPv6 ARP non esiste. Lo stesso compito lo fa il **Neighbor Discovery** con messaggi ICMPv6 in multicast mirato, invece che in broadcast: lo vedrai in L21.

---

<a id="l20_7"></a>
## 20.7 ARP dal vivo

<a id="a-l20-01"></a>
**Attività · A-L20-01** · la tabella ARP del tuo computer

Sono comandi che **osservano** soltanto.

| Sistema | Comando |
| --- | --- |
| Windows | `arp -a` |
| macOS | `arp -a` |
| Linux | `ip neigh` |

1. Leggi la tabella. Trovi l'IP del tuo gateway (A-L13-01)? Con quale MAC?
2. Fai un ping a un altro dispositivo della tua rete (per esempio il telefono, se conosci il suo IP) e rileggi la tabella: è comparsa una riga nuova?
3. Fai un ping a un sito su Internet (per esempio `ping 1.1.1.1`) e rileggi: compare una riga per `1.1.1.1`?

<details>
<summary>Che cosa aspettarsi</summary>

1. Sì: il gateway c'è quasi sempre, perché il computer lo usa di continuo. Su Windows la riga è marcata «dinamico»; trovi anche righe «statiche» per indirizzi di broadcast e multicast, che il sistema scrive da sé.
2. Sì, una riga nuova per quel dispositivo (su Linux con lo stato `REACHABLE` o `STALE`).
3. **No**: `1.1.1.1` è remoto. Il computer ha usato il MAC del gateway, già in tabella. È la prova di 20.4.

</details>

<a id="a-l20-02"></a>
**Attività · A-L20-02** · ARP in Packet Tracer

1. Apri `L02_primo_lab.pkt` (con gli indirizzi originali, come alla fine di A-L16-01). Passa in **Simulation** e, in *Edit Filters*, lascia visibili **ARP** e **ICMP**.
2. Nel Command Prompt di PC0 scrivi `arp -a`: la tabella è vuota? Se non lo è, svuotala con `arp -d`.
3. Lancia `ping 192.168.1.11` e avanza un passo alla volta. Conta le buste ARP: quante vanno a tutti e quante a uno solo?
4. Clicca sulla busta di risposta ARP e guarda i campi (scheda dei dettagli in uscita).
5. A ping finito, `arp -a` su PC0. Poi lo stesso su PC1: anche lui ha imparato qualcosa?

<details>
<summary>Che cosa aspettarsi</summary>

Una richiesta ARP che lo switch moltiplica verso PC1 e PC2, e una sola risposta, da PC1 a PC0. Nei dettagli della risposta trovi i quattro campi di T-L20-01. Alla fine, la tabella di PC0 contiene l'indirizzo di PC1 con il suo MAC. Anche **PC1** ha una riga per PC0: ha imparato IP e MAC di PC0 dalla richiesta stessa, dove erano scritti. È uno dei motivi per cui la risposta ARP può essere unicast, e per cui il ping di ritorno non ha bisogno di un altro ARP.

Il comando `arp -d` è presente nei PC di Packet Tracer; se nella tua versione non c'è, chiudi e riapri il file per partire con le tabelle vuote.

</details>

<a id="ct-l20-01"></a>
**Caso tuo · CT-L20-01** · il server traslocato

Immagina questa scena: un venerdì sera il tecnico sostituisce il server del gestionale con uno nuovo, e gli dà lo **stesso IP** del vecchio, `192.168.10.10`. Il lunedì tutto funziona. Ma un tecnico meno esperto, in un'altra azienda, fa lo stesso a metà mattina, con i PC accesi, e per qualche minuto alcuni PC «non vedono» il nuovo server, poi improvvisamente sì. Spiega perché, e come l'ARP gratuito può evitare il problema.

<details>
<summary>Soluzione</summary>

I PC accesi hanno nella **tabella ARP** la riga `192.168.10.10` → **MAC del vecchio server**. Continuano a mandare i frame a quel MAC, che non esiste più nella rete: i frame vengono inondati dallo switch (il MAC è ignoto, L12) ma nessuno li accetta. Quando la riga **scade**, il PC rifà la richiesta ARP, riceve il MAC nuovo e tutto riprende: ecco il «poi improvvisamente sì».

Il lunedì, nell'officina, il problema non c'era perché i PC erano stati spenti: tabelle vuote.

Se il nuovo server, all'accensione, manda un **ARP gratuito** per `192.168.10.10`, i PC che lo ricevono aggiornano subito la riga, e il problema sparisce. Molti sistemi lo fanno da soli; dove non lo fanno, basta svuotare la tabella ARP dei PC o aspettare la scadenza.

</details>

---

<a id="l20_8"></a>
## 20.8 Spiegalo con parole tue

<a id="e-l20-01"></a>
**Spiegalo con parole tue · E-L20-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, il «rito» del mattino: perché il PC chiede a tutti, perché risponde solo la stampante e perché non lo rifà a ogni stampa. Usa le parole indirizzo IP, MAC e tabella.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che il PC conosce l'**indirizzo IP** della stampante ma, per spedire sulla rete locale, gli serve il **MAC**;
- spiega la domanda a tutti (broadcast) e la risposta della sola stampante;
- spiega la **tabella** ARP che evita di ripetere la domanda, e che si svuota quando il PC si spegne.

**Esempio:** «Il PC sa l'indirizzo IP della stampante, ma sulla rete dell'ufficio le lettere si consegnano usando il MAC, il numero di serie della scheda. Al mattino non se lo ricorda, perché spegnendo il PC ha dimenticato tutto, quindi chiede a voce alta a tutti: "chi ha questo indirizzo?". Tutti sentono, ma risponde solo la stampante. Il PC si segna la risposta in una tabella, e per il resto della giornata usa quella.»

</details>

---

<a id="l20_r2"></a>
## Riepilogo

- **ARP** trova il **MAC** corrispondente a un **IP** nella rete locale. Viaggia direttamente nel frame Ethernet, Tipo **`0x0806`**.
- **Richiesta** in **broadcast** (`ff:ff:ff:ff:ff:ff`), con MAC del destinatario a zero; **risposta** in **unicast**, solo da chi ha l'IP.
- **Tabella ARP:** IP → MAC scoperti di recente; si consulta prima di chiedere; le righe scadono (PC: secondi o minuti; Cisco: 4 ore). `arp -a` (Windows, macOS), `ip neigh` (Linux).
- Destinazione **locale** → ARP per il destinatario; **remota** → ARP per il **gateway**. Un PC configurato bene non fa mai ARP per un IP di un'altra rete. (Per i router c'è un'eccezione: la vedrai in L37.)
- A ogni salto i **MAC cambiano**, gli **IP restano** (salvo il NAT).
- **ARP gratuito:** annuncio del proprio IP; se qualcuno risponde, c'è un conflitto. **ARP spoofing:** finto gateway (difese nella Parte VIII). In IPv6 ARP è sostituito dal **Neighbor Discovery** (L21).

---

<a id="l20_v"></a>
## 20.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L11, L12 e L16. Annota la sicurezza, poi controlla nel paragrafo 20.10.

<a id="v-l20-01"></a>
### V-L20-01 · scelta singola

Dentro il messaggio di richiesta ARP (non nell'intestazione del frame), quanto vale il campo «MAC del destinatario»?

- **A.** `00:00:00:00:00:00`
- **B.** `ff:ff:ff:ff:ff:ff`
- **C.** Il MAC del gateway
- **D.** Il MAC del mittente

<a id="v-l20-02"></a>
### V-L20-02 · scenario

Un PC con `10.0.5.20/24` e gateway `10.0.5.1` deve raggiungere `10.0.6.20`. Per quale IP fa la richiesta ARP? Quale MAC di destinazione avrà il frame con il pacchetto?

<a id="v-l20-03"></a>
### V-L20-03 · riordino

Metti in ordine i passi con cui un PC, con la tabella ARP vuota, manda il primo pacchetto a un host locale.

- **A.** Riceve la risposta ARP in unicast e scrive la riga nella tabella.
- **B.** Decide che la destinazione è locale.
- **C.** Manda il pacchetto in un frame con il MAC del destinatario.
- **D.** Cerca l'IP nella tabella ARP e non lo trova.
- **E.** Manda la richiesta ARP in broadcast.

<a id="v-l20-04"></a>
### V-L20-04 · vero o falso, con motivazione

«Dopo aver navigato su dieci siti diversi, la tabella ARP del PC contiene i MAC dei dieci server.»

<a id="v-l20-05"></a>
### V-L20-05 · scelta singola

Un pacchetto attraversa tre router per arrivare a destinazione. Quante volte viene rifatto il frame Ethernet che lo trasporta, dopo che ha lasciato il PC di origine?

- **A.** Nessuna
- **B.** Una
- **C.** Tre, una per router
- **D.** Dipende dal numero di switch

<a id="v-l20-06"></a>
### V-L20-06 · trova l'errore

Uno studente scrive: «Per raggiungere `8.8.8.8`, il PC manda una richiesta ARP in broadcast chiedendo chi ha `8.8.8.8`; il router la inoltra su Internet finché il server risponde con il suo MAC». Correggi.

<a id="v-l20-07"></a>
### V-L20-07 · risposta aperta

Dopo un ping riuscito da PC0 a PC1, anche PC1 ha una riga per PC0 nella sua tabella ARP, pur non avendo mai fatto una richiesta. Come l'ha ottenuta?

<a id="v-l20-08"></a>
### V-L20-08 · ripasso L16 · scenario

Nel piano dell'officina, l'ufficio è `192.168.10.0/26` e l'officina `192.168.10.64/26` (piano di L16). Un PC dell'ufficio `.20` vuole raggiungere `.70`. Per quale IP fa ARP, supponendo il gateway a `.1`?

<a id="v-l20-09"></a>
### V-L20-09 · ripasso L12 · scelta singola

Quando la stampante manda la risposta ARP al PC di Marta, che cosa impara lo switch dell'ufficio?

- **A.** Nulla: le risposte ARP non insegnano niente allo switch.
- **B.** Che il MAC della stampante si trova dietro la porta da cui è entrata la risposta.
- **C.** L'indirizzo IP della stampante.
- **D.** Che il PC di Marta è sulla porta della stampante.

<a id="v-l20-10"></a>
### V-L20-10 · ripasso L11 · scelta singola

Quanti byte occupa un frame Ethernet che porta una richiesta ARP (28 byte di dati ARP), dal MAC di destinazione all'FCS?

- **A.** 60
- **B.** 28 + 18 = 46
- **C.** 28
- **D.** 46 + 18 = 64

---

<a id="l20_s"></a>
## 20.10 Soluzioni ragionate

<a id="s-v-l20-01"></a>
### Soluzione V-L20-01

**Risposta corretta: A.**

- **A.** Corretta: è sconosciuto, è proprio quello che si chiede.
- **B.** È il MAC di destinazione del **frame**, non il campo dentro ARP.
- **C.** Non c'entra, a meno che la richiesta sia per il gateway, e anche allora il campo è a zero.
- **D.** Il MAC del mittente sta nel suo campo.

<a id="s-v-l20-02"></a>
### Soluzione V-L20-02

`10.0.6.20` AND 255.255.255.0 = `10.0.6.0`, diverso da `10.0.5.0`: **remota**. ARP per **`10.0.5.1`** (il gateway); il frame avrà come destinazione il **MAC del gateway**, il pacchetto l'IP `10.0.6.20`.

<a id="s-v-l20-03"></a>
### Soluzione V-L20-03

**Ordine corretto: B, D, E, A, C.**

<a id="s-v-l20-04"></a>
### Soluzione V-L20-04

**Falso.** I server sono **remoti**: il PC non fa ARP per loro, ma solo per il **gateway**. La tabella contiene il gateway (e i dispositivi locali con cui ha parlato), non i server lontani.

<a id="s-v-l20-05"></a>
### Soluzione V-L20-05

**Risposta corretta: C.**

- **A.** Ogni router toglie il frame e ne costruisce uno nuovo.
- **B.** Una volta sola succederebbe con un router.
- **C.** Corretta: ogni router rifà il frame per il tratto successivo.
- **D.** Gli switch inoltrano i frame senza rifarli.

<a id="s-v-l20-06"></a>
### Soluzione V-L20-06

`8.8.8.8` è **remoto**: il PC fa ARP per il **gateway**, non per `8.8.8.8`. E un router **non inoltra** i broadcast (L12): una richiesta ARP non esce mai dalla rete locale. Il MAC del server lontano non serve a nessuno fuori dalla sua rete.

<a id="s-v-l20-07"></a>
### Soluzione V-L20-07

Dalla **richiesta ARP** di PC0: dentro c'erano l'IP e il MAC del mittente. PC1, che era il destinatario della domanda, ha salvato quella coppia nella sua tabella prima di rispondere. Così, quando deve mandare la risposta al ping, il MAC di PC0 ce l'ha già.

<a id="s-v-l20-08"></a>
### Soluzione V-L20-08

`.70` è nella rete `.64/26`, diversa dalla rete dell'ufficio (`.0/26`): **remota**. ARP per il **gateway `192.168.10.1`**. Rileggi [16.3 in L16](L16_subnetting_2.md#l16_3).

<a id="s-v-l20-09"></a>
### Soluzione V-L20-09

**Risposta corretta: B.**

- **A.** Ogni frame insegna allo switch il suo MAC di origine, ARP compreso.
- **B.** Corretta.
- **C.** Lo switch non legge gli IP.
- **D.** Lo switch impara il mittente del frame, cioè la stampante.

Rileggi [12.2 in L12](L12_switch.md#l12_2).

<a id="s-v-l20-10"></a>
### Soluzione V-L20-10

**Risposta corretta: D.**

- **A.** 60 è il frame minimo **senza** i 4 byte dell'FCS, che qui vanno contati.
- **B.** Hai dimenticato il riempitivo: 46 è il **minimo dei dati**, non del frame.
- **C.** Sono solo i dati ARP.
- **D.** Corretta: 28 byte di ARP sono meno del minimo di 46, quindi si aggiunge riempitivo fino a 46; 46 + 18 = **64**, il frame minimo.

Rileggi [11.2 in L11](L11_ethernet_frame_mac.md#l11_2).

---

<a id="l20_k"></a>
## 20.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L20-01 | A che cosa serve ARP? | Trovare il MAC corrispondente a un IP nella rete locale |
| K-L20-02 | Richiesta e risposta ARP: broadcast o unicast? | Richiesta broadcast; risposta unicast |
| K-L20-03 | EtherType di ARP? | `0x0806` |
| K-L20-04 | Per una destinazione remota, ARP per chi? | Per il gateway |
| K-L20-05 | Comandi per la tabella ARP? | `arp -a` (Windows, macOS); `ip neigh` (Linux) |
| K-L20-06 | Durata predefinita delle righe ARP su Cisco? | 4 ore |
| K-L20-07 | Che cosa cambia e che cosa resta a ogni salto? | Cambiano i MAC; restano gli IP (salvo NAT) |
| K-L20-08 | Che cos'è l'ARP gratuito? | Un annuncio del proprio IP; una risposta indica un conflitto |
| K-L20-09 | Che cosa sostituisce ARP in IPv6? | Neighbor Discovery (ICMPv6) |

---

<a id="l20_f"></a>
## Fonti della lezione

- D. Plummer, *An Ethernet Address Resolution Protocol*, RFC 826, 1982.
- S. Cheshire, *IPv4 Address Conflict Detection*, RFC 5227, 2008 (ARP gratuito e conflitti).
- R. Braden (a cura di), RFC 1122, 1989, § 2.3.2 (cache ARP).
- Cisco, *IP Addressing Configuration Guide, Cisco IOS XE 17.x*, capitolo ARP: timeout predefinito di 4 ore.
- Linux man-pages, *arp(7)* (verifica in unicast delle righe invecchiate): <https://man7.org/linux/man-pages/man7/arp.7.html>.
- Cisco, *Understand Proxy ARP*, documento 13718, 2026: <https://www.cisco.com/c/en/us/support/docs/ip/dynamic-address-allocation-resolution/13718-5.html>.
- Cisco, programma ufficiale dell'esame 200-301 v2.0.

Il registro dei frame di Marta è semplificato: un programma di cattura vero, come Wireshark, mostra le stesse informazioni con più dettagli. La durata delle righe ARP sui PC varia fra sistemi e versioni.

---

[← Lezione 19 · IPv6: prefissi e assegnazione](L19_ipv6_prefissi.md) · [Indice](../README.md#indice) · [Lezione 21 · ICMP, ping, traceroute e Neighbor Discovery →](L21_icmp_ping_traceroute.md)
