<a id="l61"></a>
# Lezione 61 · Modi di gestire una rete

*Parte IX · La rete moderna*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza. La pausa naturale è dopo il paragrafo 61.4. |
| **Ti serve** | Quaderno e calcolatrice. Packet Tracer per A-L61-01; la VM Linux di A-L60-02 per A-L61-02. |
| **Prima di questa lezione** | [L60 Hypervisor, VM e container](L60_virtualizzazione.md) e, per i protocolli di gestione, [L25](L25_configurazione_base_ssh.md#l25_6) (SSH), [L46](L46_syslog_ntp.md#l46_4) (syslog), [L47](L47_snmp.md#l47_2) (SNMP) e [L48](L48_configurazioni_software.md#l48_4) (backup delle configurazioni). |
| **Esame CCNA v2.0** | 5.3: descrivere gli approcci alla gestione della rete (per dispositivo, dal cloud, con controller, con l'automazione, come codice). |

**Alla fine di questa lezione saprai:**

1. descrivere la gestione **per singolo dispositivo** e riconoscere quando smette di bastare;
2. distinguere **piano dei dati**, **piano di controllo** e **piano di gestione**;
3. spiegare l'architettura con **controller** (SDN), le **API northbound** e **southbound**, con Catalyst Center come esempio;
4. descrivere la gestione **dal cloud** e i suoi compromessi;
5. distinguere **automazione** e **infrastruttura come codice** e scegliere l'approccio adatto a una rete di 3 o di 300 switch.

---

<a id="l61_1"></a>
## 61.1 Il problema di oggi: tre switch o trecento

Finito il trasloco del gestionale nella VM, il tecnico si siede con te e con Marta.

> «Fino a oggi ogni modifica l'abbiamo fatta così: ci colleghiamo a uno switch con SSH, scriviamo i comandi, controlliamo, salviamo, e passiamo al successivo. Con tre switch e tre router va benissimo. Ma la settimana prossima comincio un lavoro per un altro cliente, i **Supermercati Valli**: cento negozi, tre switch per negozio. Trecento switch. Con il mio metodo di sempre non ne esco vivo.»

Marta, pratica come sempre: «E a noi che cosa cambia?». Domanda giusta. Oggi confronti cinque modi di gestire una rete e capisci perché quello giusto per l'officina non è quello giusto per i Supermercati Valli, e viceversa.

I Supermercati Valli sono un **caso inventato**: torneranno in questa lezione e nella prossima.

<a id="l61_p"></a>
### Prova a indovinare

<a id="p-l61-01"></a>
**Prova a indovinare · P-L61-01** · *previsione*

Una modifica a mano richiede, fra collegamento, comandi, controllo e salvataggio, circa 5 minuti per switch. Quanto tempo serve per farla su tutti i 300 switch dei Supermercati Valli, senza pause?

- **A.** Circa 2 ore e mezza.
- **B.** Circa 25 ore.
- **C.** Circa 250 ore.
- **D.** Circa 5 ore, perché i negozi sono tutti uguali.

<a id="p-l61-02"></a>
**Prova a indovinare · P-L61-02** · *previsione*

In una rete gestita da un **controller**, chi inoltra materialmente i frame e i pacchetti degli utenti?

- **A.** Gli switch e i router, come prima.
- **B.** Il controller: tutto il traffico passa da lui.
- **C.** Il cloud del fornitore.
- **D.** Il server su cui girano gli script di automazione.

Le risposte arriveranno nei paragrafi 61.2 e 61.4.

<a id="l61_r"></a>
### Cosa ti serve già sapere

<a id="r-l61-01"></a>
**Controllo lampo · R-L61-01**

Con quale protocollo, e su quale porta, ti colleghi in modo sicuro alla CLI di uno switch dell'officina? Perché non Telnet?

<details>
<summary>Riscontro</summary>

Con **SSH**, porta **TCP 22**. Telnet (porta 23) manda tutto **in chiaro**, password comprese. Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5) e [25.6 in L25](L25_configurazione_base_ssh.md#l25_6).

</details>

<a id="r-l61-02"></a>
**Controllo lampo · R-L61-02**

In SNMP, chi è il *manager* e chi è l'*agent*?

<details>
<summary>Riscontro</summary>

Il **manager** è il programma di monitoraggio (nell'officina gira su `SRV-GESTIONE`) che interroga e riceve le notifiche; l'**agent** è la parte di software dentro ogni apparato che risponde e manda le notifiche. Rileggi [47.2 in L47](L47_snmp.md#l47_2).

</details>

---

<a id="l61_2"></a>
## 61.2 Un dispositivo alla volta

Il primo approccio è quello che usi dalla Parte IV: la **gestione per singolo dispositivo** (*device-based*). Ogni apparato ha la sua configurazione, e tu la cambi collegandoti a lui, uno per uno: in **console** quando è nuovo, poi con **SSH** sulla **CLI**; a volte con una piccola interfaccia web, se l'apparato ne ha una. Gli strumenti di contorno sono quelli della Parte VI: syslog per i messaggi, SNMP per lo stato, i backup delle configurazioni copiati su `SRV-GESTIONE`.

Funziona, ed è il modo in cui ogni tecnico impara. Ha però tre limiti che crescono con il numero di apparati:

- **il tempo**: ogni modifica si ripete per ogni apparato;
- **gli errori**: chi scrive a mano trecento volte, prima o poi sbaglia una riga;
- **la deriva** (*configuration drift*): apparati che dovrebbero essere uguali diventano a poco a poco diversi, perché qualcuno ha fatto una correzione «al volo» su uno solo e non l'ha annotata.

Ecco la risposta a **P-L61-01**: è la **B**. 300 × 5 minuti = 1.500 minuti = **25 ore** di lavoro, cioè più di tre giornate piene. **A** è il conto per 30 switch, **C** per 3.000. **D** confonde due cose: che i negozi siano uguali rende la modifica **ripetibile**, ma a mano la devi comunque ripetere 300 volte. È proprio l'uguaglianza a renderla adatta all'automazione.

<a id="es-l61-01"></a>
**Esempio svolto · ES-L61-01** · il conto degli errori

Supponi che chi lavora con attenzione sbagli una modifica a mano **una volta su cento** (un errore di battitura, un'interfaccia sbagliata, un salvataggio dimenticato).

| | Officina (3 switch) | Supermercati Valli (300 switch) |
| --- | --- | --- |
| Tempo, a 5 minuti per switch | 15 minuti | 25 ore |
| Errori attesi (1 su 100) | 0,03 | 3 |
| Probabilità di almeno un errore: 1 − 0,99ⁿ | 1 − 0,99³ ≈ **3%** | 1 − 0,99³⁰⁰ ≈ **95%** |

**Il ragionamento:** la probabilità che **una** modifica riesca è 0,99; che riescano **tutte** e *n* è 0,99 moltiplicato per sé stesso *n* volte; il resto è la probabilità che almeno una vada storta. Nell'officina un errore è raro, e lo noti subito. Nei Supermercati Valli è quasi certo, e devi anche **trovare** in quale dei 300 switch si nasconde.

> **Errore tipico.** Pensare che l'automazione serva solo «a fare prima». Il guadagno più grande è spesso la **coerenza**: la stessa modifica, scritta una volta e controllata una volta, applicata uguale ovunque. L'automazione può anche ripetere un errore 300 volte, è vero: per questo la si prova prima su pochi apparati (lo vedrai in L62).

---

<a id="l61_3"></a>
## 61.3 Tre piani: dati, controllo, gestione

Per capire che cosa cambia con un controller, devi prima guardare dentro un apparato e separare tre «mestieri», che si chiamano **piani** (*planes*).

<a id="t-l61-01"></a>
**Tabella 61.1 · T-L61-01** · i tre piani di un apparato

| Piano | Che cosa fa | Esempi | Ritmo |
| --- | --- | --- | --- |
| **Dati** (*data plane*, o *forwarding plane*) | inoltra frame e pacchetti degli utenti, guardando le tabelle già pronte | inoltro con la tabella MAC e la tabella di routing, applicazione di ACL e NAT, aggiunta e rimozione delle etichette 802.1Q | milioni di volte al secondo, spesso in hardware |
| **Controllo** (*control plane*) | **decide** le strade parlando con gli altri apparati, e prepara le tabelle per il piano dei dati | OSPF, STP, LACP, ARP | continuo, ma molto più lento |
| **Gestione** (*management plane*) | permette alle persone e ai programmi di **configurare** e **osservare** l'apparato | SSH, console, SNMP, syslog, API | quando qualcuno o qualcosa lo usa |

Un'analogia: in un'azienda di trasporti, i **camion** sono il piano dei dati (portano la merce, seguendo le istruzioni), l'**ufficio rotte** è il piano di controllo (decide le strade e aggiorna le istruzioni), la **direzione** è il piano di gestione (stabilisce le regole, guarda i rapporti). L'analogia si ferma qui: in un apparato tradizionale tutti e tre stanno **nella stessa scatola**, e ogni scatola decide per conto suo.

Non tutte le tabelle, però, nascono nel piano di controllo. OSPF riempie la **tabella di routing**; STP non scrive indirizzi, decide quali porte possono inoltrare. La **tabella MAC** invece si riempie da sola nel piano dei dati: lo switch impara i MAC dai frame che riceve (L12), senza chiedere niente ai vicini.

<a id="f-l61-01"></a>
**Figura 61.1**

![Uno switch diviso in tre strati. Il piano di gestione riceve la configurazione via SSH e le richieste SNMP; il piano di controllo parla con gli apparati vicini con protocolli come OSPF e STP e riempie la tabella di routing; il piano dei dati usa le tabelle per inoltrare il traffico degli utenti, a grande velocità, e impara i MAC dai frame che riceve.](../figure/L61/F-L61-01.svg)

I tre piani dentro un apparato: la gestione configura, il controllo costruisce la tabella di routing, i dati inoltrano (e imparano i MAC dai frame).

<a id="q-l61-01"></a>
**Ferma e prova · Q-L61-01** · *abbinamento*

Abbina l'attività al piano.

| Attività | Piano |
| --- | --- |
| 1. Un router scambia messaggi Hello OSPF con il vicino | a. Dati |
| 2. Uno switch inoltra un frame verso la porta indicata dalla tabella MAC | b. Controllo |
| 3. `SRV-GESTIONE` riceve un messaggio syslog da `SW2-MAGAZZINO` | c. Gestione |

<details>
<summary>Riscontro</summary>

**1–b, 2–a, 3–c.** OSPF costruisce la tabella (controllo); l'inoltro la usa (dati); syslog serve a chi gestisce (gestione).

</details>

---

<a id="l61_4"></a>
## 61.4 Il controller e le reti definite dal software

L'idea delle **reti definite dal software** (*software-defined networking*, **SDN**) è semplice da dire: invece di far decidere ogni scatola per conto suo, si mette un **controller**, un software centrale (di solito su un server o su una VM), che ha la visione d'insieme della rete e **decide e configura per tutti**.

Ecco la risposta a **P-L61-02**: è la **A**. Con un controller si centralizzano la **gestione** e, in parte o del tutto, il **controllo**; ma il **piano dei dati** resta negli switch e nei router. Il traffico degli utenti continua a passare da loro, alla loro velocità (**B** è sbagliata: un controller che inoltrasse tutto il traffico sarebbe un collo di bottiglia, e un guasto del controller fermerebbe la rete). Il cloud (**C**) e il server degli script (**D**) gestiscono, ma non inoltrano.

Un'architettura con controller ha tre strati e due interfacce di programmazione, le **API** (*Application Programming Interface*: un modo ben definito con cui un programma chiede qualcosa a un altro programma).

- **Strato delle applicazioni**: i programmi che usano la rete o la gestiscono: un pannello di monitoraggio, uno script, un sistema di ticket, un assistente di AI.
- **Strato di controllo**: il **controller**.
- **Strato dell'infrastruttura**: gli apparati, cioè switch, router, access point.
- **API northbound** (verso nord, cioè verso l'alto nel disegno): fra le applicazioni e il controller. Di solito è un'**API REST**: le applicazioni mandano richieste HTTPS e ricevono risposte in **JSON**, un formato che leggerai in L62. Esempio: «dammi l'elenco degli apparati con la versione del software».
- **API southbound** (verso sud, verso il basso): fra il controller e gli apparati. Qui si usano protocolli come **SSH** con la CLI, **SNMP**, **NETCONF** e **RESTCONF** (nati perché un programma possa leggere e cambiare la configurazione in forma di dati: li rivedrai in L74), e nelle architetture SDN «pure» **OpenFlow**.

<a id="f-l61-02"></a>
**Figura 61.2**

![Architettura a tre livelli. In alto le applicazioni, che parlano con il controller tramite l'API northbound, di solito REST con dati JSON. Al centro il controller, che configura e controlla gli apparati sotto di lui tramite l'API southbound, con protocolli come SSH, SNMP, NETCONF e RESTCONF. In basso gli apparati, che continuano a inoltrare il traffico degli utenti anche se il controller non è raggiungibile.](../figure/L61/F-L61-02.svg)

L'architettura con controller: le applicazioni parlano al controller con l'API northbound; il controller parla agli apparati con l'API southbound; il traffico degli utenti resta negli apparati.

**Un esempio concreto: Catalyst Center.** Il controller per le reti aziendali di Cisco si chiama **Cisco Catalyst Center**; fino al 2023 si chiamava **Cisco DNA Center**, e trovi ancora entrambi i nomi in documenti e domande. Gira su un server dedicato o su una VM, e fa, fra le altre cose:

- **scoperta e inventario**: trova gli apparati (con CDP, LLDP o intervalli di indirizzi) e ne tiene l'elenco, con modelli e versioni;
- **gestione del software**: tu indichi la versione «approvata» (*golden image*) e il controller la installa su molti apparati;
- **modelli di configurazione** (*template*): una configurazione scritta una volta, con variabili, applicata a tanti apparati;
- **monitoraggio** (*assurance*): lo stato di salute di apparati, client e applicazioni, con suggerimenti per i problemi;
- **politiche**: si dice al controller **che cosa** si vuole («gli ospiti non vedono i server»), e lui traduce in configurazioni. È l'idea delle **reti basate sull'intento** (*intent-based networking*).

Hai già incontrato un controller, più piccolo e specializzato: `WLC-OFFICINA`, il **controller wireless** che gestisce gli access point dell'officina ([50.3 in L50](L50_architetture_wireless.md#l50_3)). L'idea della gestione centralizzata è la stessa, applicata solo al Wi-Fi. C'è però una differenza: con gli AP in modalità *local*, come in officina, anche i **dati** dei client Wi-Fi passano dal controller, dentro il tunnel CAPWAP. Se il controller si ferma e non ce n'è uno di riserva, si ferma anche il Wi-Fi. Con FlexConnect, invece, i dati possono uscire direttamente dall'AP ([50.4 in L50](L50_architetture_wireless.md#l50_4)).

> **Sotto il cofano · SDN «pura» e SDN di Cisco.** Nella proposta originale (con OpenFlow) il controller prende **tutto** il piano di controllo: gli switch non calcolano più niente, eseguono soltanto le regole di inoltro che il controller scrive nelle loro tabelle. Molte soluzioni commerciali, comprese quelle di Cisco, centralizzano soprattutto **gestione e politiche**, e lasciano agli apparati i loro protocolli di controllo (OSPF, STP…), magari con un'architettura a strati sopra (*overlay*, lo vedrai con SD-WAN in L72). All'esame conta il principio: il controller ha la visione d'insieme e parla in due direzioni.

<a id="q-l61-02"></a>
**Ferma e prova · Q-L61-02** · *scelta singola*

Uno script chiede a Catalyst Center, con una richiesta HTTPS, l'elenco degli switch con la loro versione di software, e riceve la risposta in JSON. Quale interfaccia sta usando?

- **A.** L'API southbound.
- **B.** Il piano dei dati.
- **C.** L'API northbound.
- **D.** La console degli switch.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** La southbound è quella fra controller e apparati: è la strada con cui il controller ha raccolto quelle versioni, non quella che usa lo script.
- **B.** Il piano dei dati inoltra il traffico degli utenti: non risponde a domande.
- **C.** Corretta: applicazione ↔ controller, di solito REST con JSON.
- **D.** Lo script non tocca gli switch: parla solo con il controller.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: quali sono i tre piani? Fra chi passa l'API northbound, e fra chi la southbound?

---

<a id="l61_5"></a>
## 61.5 La gestione dal cloud

Un controller va installato, aggiornato, protetto e tenuto acceso, e richiede qualcuno che lo sappia fare. La **gestione dal cloud** (*cloud-based*) toglie questa parte: il «controller» è un servizio del fornitore, su Internet, e tu lo usi da un **pannello web** (*dashboard*), da qualsiasi posto.

Il funzionamento tipico:

1. l'apparato nuovo arriva nel negozio ancora imballato; il suo numero di serie è già registrato nel pannello, nella rete giusta;
2. qualcuno lo collega alla corrente e alla linea Internet: l'apparato si collega **da sé** al cloud del fornitore, con una connessione cifrata che parte **dall'interno verso l'esterno** (quindi non serve aprire porte nel firewall per farlo entrare);
3. scarica la configurazione preparata per lui e comincia a lavorare (*zero-touch provisioning*, «messa in servizio senza toccarlo»);
4. da quel momento manda al cloud stato, statistiche e allarmi, e riceve le modifiche.

L'esempio più noto in casa Cisco è **Meraki**: switch, access point, firewall e telecamere gestiti da un unico pannello web. Cisco sta lavorando per avvicinare la gestione dal cloud e quella con Catalyst Center: nomi e funzioni dei prodotti stanno cambiando, quindi verifica sempre lo stato attuale.

<a id="t-l61-02"></a>
**Tabella 61.2 · T-L61-02** · pregi e limiti della gestione dal cloud

| Pregi | Limiti |
| --- | --- |
| niente server di gestione da installare e aggiornare | serve Internet per **gestire**: senza linea, dal pannello non fai modifiche e non vedi statistiche aggiornate |
| messa in servizio senza tecnico sul posto | abbonamento per apparato, spesso obbligatorio per farlo funzionare |
| un pannello per tutte le sedi, da ovunque | i dati di gestione (stato, statistiche, nomi dei client) stanno presso il fornitore: va valutato |
| aggiornamenti del software pianificati dal pannello | meno libertà della CLI: si fa ciò che il pannello prevede |

Un punto da non sbagliare: se la linea Internet cade, gli apparati **continuano a inoltrare** il traffico locale con la configurazione che hanno. Perdi la **gestione**, non la rete: di nuovo, il piano dei dati resta negli apparati.

<a id="q-l61-03"></a>
**Ferma e prova · Q-L61-03** · *vero o falso*

«Con la gestione dal cloud, se il negozio perde la connessione a Internet, gli switch smettono di far comunicare fra loro i PC e le casse del negozio.»

<details>
<summary>Riscontro</summary>

**Falso.** Il cloud gestisce; l'inoltro resta negli switch, con la configurazione già ricevuta. Il negozio perde la possibilità di cambiare la configurazione dal pannello e di vederci statistiche aggiornate, e ovviamente i servizi su Internet, ma la rete locale continua a funzionare.

</details>

---

<a id="l61_6"></a>
## 61.6 Automazione

L'**automazione** (*automation-based*) fa fare a un programma il lavoro ripetitivo che faresti a mano: collegarsi agli apparati, mandare comandi, leggere le risposte, confrontare. Gli strumenti vanno dallo **script** (per esempio in Python, che vedrai oltre l'esame in L74) agli strumenti di **gestione delle configurazioni** come **Ansible**, che userai in L62: lì il lavoro si scrive in un file di testo chiamato **playbook**.

Per i Supermercati Valli, una modifica con l'automazione diventa:

1. scrivere la modifica **una volta**, in un file;
2. provarla su **uno** o due switch di prova;
3. lanciarla su tutti: il programma lavora su più switch **in parallelo**;
4. leggere il riassunto: quali switch sono cambiati, quali erano già a posto, quali hanno dato errore.

Le 25 ore diventano un'ora di preparazione e qualche minuto di esecuzione; e il programma non «salta una riga» per stanchezza.

Ci sono due stili di automazione.

- **Imperativo** (*imperative*): dici **i passi**. «Collegati, entra in configurazione, scrivi `vlan 50`, esci, salva.» Se lo lanci due volte, ripete i passi due volte.
- **Dichiarativo** (*declarative*): dici **lo stato finale** che vuoi. «Su questo switch deve esistere la VLAN 50, con nome VOCE.» È lo strumento a capire che cosa manca e a fare solo quello: se la VLAN c'è già, non fa niente.

Lo stile dichiarativo porta con sé una proprietà preziosa, l'**idempotenza**: applicare la stessa cosa una, due o dieci volte dà sempre lo stesso risultato, senza danni. Ne vedrai il funzionamento in L62.

---

<a id="l61_7"></a>
## 61.7 Infrastruttura come codice

L'ultimo passo è un cambio di abitudine più che di strumento. Con l'**infrastruttura come codice** (*Infrastructure as Code*, **IaC**) la configurazione voluta della rete **vive in file di testo**, trattati come il codice dei programmatori:

- i file descrivono **lo stato desiderato** (stile dichiarativo): quali VLAN, quali porte, quali server syslog;
- stanno in un sistema di **controllo delle versioni** (di solito **Git**): ogni modifica ha un autore, una data, un motivo, e si può tornare indietro;
- una modifica si **propone**, un collega la **rivede**, e solo dopo un programma la **applica**, sempre nello stesso modo, a volte con prove automatiche prima (questa catena si chiama *pipeline*);
- i file sono la **fonte di verità** (*source of truth*): se uno switch è diverso da ciò che dicono i file, è lo switch ad avere torto. Si può controllare periodicamente la **deriva** e correggerla.

Un frammento, per farti un'idea: un file che **descrive** le VLAN dello switch dell'ufficio, senza dire come configurarle. La sintassi (YAML) la impari in L62.

```yaml
switch: SW1-UFFICIO
vlan:
  - id: 10
    nome: UFFICIO
  - id: 99
    nome: GESTIONE
```

Differenza da ricordare: l'**automazione** è usare programmi per eseguire il lavoro, anche una volta sola («lancia questi comandi su tutti»). L'**infrastruttura come codice** è un modo di lavorare in cui la **descrizione versionata** è la verità e l'automazione è il mezzo per applicarla. Strumenti tipici: Ansible, Terraform, e i controller stessi, che spesso si comandano con le loro API.

<a id="q-l61-04"></a>
**Ferma e prova · Q-L61-04** · *scelta singola*

Quale situazione descrive l'**infrastruttura come codice**, e non solo l'automazione?

- **A.** Il tecnico lancia una volta uno script che salva le configurazioni dei 300 switch su un server.
- **B.** Gli switch scaricano la configurazione dal pannello web del cloud.
- **C.** Il tecnico configura gli switch con la CLI e copia i comandi in un documento di testo.
- **D.** Le VLAN di ogni negozio sono descritte in file sotto Git; ogni modifica passa da una revisione e uno strumento la applica a tutti.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** È automazione utile, ma non c'è una descrizione versionata dello stato desiderato.
- **B.** È gestione dal cloud: la fonte di verità è il pannello, non file versionati.
- **C.** È gestione per dispositivo, con un po' di documentazione.
- **D.** Corretta: descrizione dichiarativa, versioni, revisione, applicazione automatica.

</details>

---

<a id="l61_8"></a>
## 61.8 Cinque approcci, una scelta

Ecco i cinque approcci messi in fila, dal più manuale al più «scritto».

<a id="t-l61-03"></a>
**Tabella 61.3 · T-L61-03** · gli approcci alla gestione a confronto

| Approccio | Dove si decide la configurazione | Strumento tipico | Adatto a | Limite principale |
| --- | --- | --- | --- | --- |
| **Per dispositivo** | in ogni apparato, a mano | CLI via console e SSH | poche unità, prove, guasti | tempo, errori, deriva |
| **Dal cloud** | nel pannello del fornitore | Meraki | molte sedi senza tecnici, poca esperienza in casa | Internet e abbonamento, meno libertà |
| **Con controller** | nel controller, in sede | Catalyst Center, controller wireless | reti aziendali grandi, politiche comuni | costo e competenze per gestire il controller |
| **Con automazione** | in script e playbook | Python, Ansible | molti apparati simili, modifiche ripetute | bisogna saper scrivere e provare l'automazione |
| **Come codice** | in file versionati, fonte di verità | Git + Ansible o Terraform | team, cambiamenti frequenti, audit | disciplina: nessuna modifica «a mano» |

Non si escludono a vicenda. Un'azienda può avere switch gestiti da un controller, che a sua volta viene comandato da script tramite l'API northbound, con le configurazioni descritte in file sotto Git. E la CLI resta sempre lì: quando qualcosa si rompe davvero, ci si collega allo switch.

<a id="f-l61-03"></a>
**Figura 61.3**

![Una freccia con cinque approcci alla gestione: per singolo dispositivo, dal cloud, con controller, con automazione, come codice. L'Officina Rossi, con 3 switch, sta verso sinistra; i Supermercati Valli, con 300 switch, verso destra.](../figure/L61/F-L61-03.svg)

Lo spettro degli approcci alla gestione, dal tecnico alla tastiera alla configurazione scritta come codice.

<a id="cg-l61-01"></a>
**Caso guidato · CG-L61-01** · 3 switch e 300 switch

Completa i ragionamenti del tecnico.

1. **Officina Rossi**, 3 switch e 3 router, un tecnico che li conosce uno per uno, modifiche rare. Approccio principale: **____**. Ma conviene già **salvare le configurazioni** e iniziare a scrivere le modifiche ricorrenti in un **____** (L62), perché la rete crescerà (terza sede in L66).
2. **Supermercati Valli**, 300 switch in 100 negozi, nessun tecnico nei negozi, un piccolo ufficio informatico centrale. Per mettere in servizio un negozio nuovo senza mandare nessuno: **____**, oppure un controller con messa in servizio automatica. Per le modifiche uguali su tutti: **____**, meglio se con i file sotto **____**.
3. In entrambi i casi, quando uno switch non risponde più, il tecnico di zona si collega in **____**.

<details>
<summary>Riscontro</summary>

1. **Per dispositivo** (CLI con SSH); scrivere le modifiche in un **playbook** di Ansible.
2. **Gestione dal cloud** (oppure un controller); **automazione** (per esempio Ansible), meglio se con i file sotto **Git**, cioè come codice.
3. **Console** (o SSH, se lo switch è ancora raggiungibile): la CLI resta lo strumento dell'ultima risorsa.

</details>

<a id="ct-l61-01"></a>
**Caso tuo · CT-L61-01** · lo studio con due sedi

Uno studio di architetti (caso inventato) ha due sedi in due città, 2 switch e 4 access point per sede, nessun informatico interno; il fornitore di fiducia sta a 200 km. Vogliono aggiungere una terza sede l'anno prossimo. Proponi un approccio alla gestione e motiva in 4–5 righe, indicando almeno un pregio e un limite.

<details>
<summary>Soluzione</summary>

Una proposta ragionevole è la **gestione dal cloud**: pochi apparati per sede, nessun tecnico sul posto, fornitore lontano. Il fornitore registra gli apparati nel pannello, lo studio li collega alla corrente e alla linea, e la configurazione arriva da sola; la terza sede si aggiunge allo stesso modo. Il fornitore vede tutte le sedi da un unico pannello. **Limiti:** abbonamento per apparato, e senza Internet la gestione si ferma (non la rete locale). Un controller in sede sarebbe sproporzionato per 18 apparati; la sola CLI costringerebbe il fornitore a viaggiare o a collegarsi apparato per apparato. Anche una risposta con «per dispositivo, via VPN, più qualche automazione» è difendibile, se dice chiaramente che richiede un fornitore esperto.

</details>

---

<a id="l61_9"></a>
## 61.9 Laboratorio

<a id="a-l61-01"></a>
**Attività · A-L61-01** · un controller in Packet Tracer

Packet Tracer contiene un **Network Controller** semplificato, ispirato ai controller Cisco: scopre gli apparati, mostra la topologia e offre una piccola API northbound. Non è Catalyst Center, ma fa vedere bene l'idea. Le voci dei menu possono cambiare fra versioni di Packet Tracer.

Parti dal laboratorio di A-L60-01 (con `SW1-UFFICIO` e la SVI `192.168.10.226` nella VLAN 99).

1. Su `SW1-UFFICIO` prepara l'accesso che il controller userà, come in L25: un utente locale, una *enable secret*, SSH e le linee vty con `login local`. Per esempio `username admin privilege 15 secret Esempio-Solo-Lab-1` ed `enable secret Esempio-Solo-Lab-2` (password d'esempio, solo per il laboratorio).
2. Aggiungi un **Network Controller** (sta fra gli *End Devices*), controlla nella scheda *Physical* che sia **acceso** e collega una sua interfaccia a una porta di `SW1-UFFICIO` in accesso nella **VLAN 99**. Dagli l'indirizzo `192.168.10.238/28` (valido **solo nel laboratorio**: nella rete vera `.237` e `.238` sono dei due router, che qui non ci sono).
3. Collega alla VLAN 99 un PC (`PC-ADMIN`, `192.168.10.237/28`) e apri il suo *Web Browser* all'indirizzo `http://192.168.10.238`. Alla prima apertura crea l'account amministratore del controller (usa ancora una password d'esempio).
4. Nel menu apri *Provisioning → Credentials* e crea le **credenziali**: utente e password del punto 1, la *enable password* e una descrizione, che servirà per riconoscerle. Poi *Provisioning → Discovery → + Discovery*: tipo **CDP**, un nome a piacere, indirizzo `0.0.0.0` (qui serve a non indicare un apparato preciso), le credenziali appena create. Se i campi della tua versione sono diversi, o la scoperta con CDP non trova niente, scegli un intervallo di indirizzi che comprenda `192.168.10.226`.
5. Guarda l'elenco degli apparati e la **topologia**.

<details>
<summary>Che cosa aspettarsi</summary>

Dopo qualche minuto di «in corso», `SW1-UFFICIO` compare fra gli apparati gestiti, con il suo indirizzo e il suo stato; nella topologia vedi lo switch e i suoi vicini, se la scoperta li ha raggiunti. Il controller ha usato le **credenziali** per collegarsi allo switch: è l'API **southbound** in azione. Il browser di `PC-ADMIN` è invece un'applicazione che parla al controller dall'alto.

Se la scoperta fallisce, le cause tipiche sono tre: il controller non raggiunge lo switch (prova il ping da `PC-ADMIN` a `.226`), credenziali sbagliate (anche la *enable password* conta), o accesso SSH non configurato sulle vty. È lo stesso tipo di guasto che incontra un controller vero.

</details>

<a id="a-l61-02"></a>
**Attività · A-L61-02** · la configurazione sotto controllo di versione

Sulla tua VM Linux (A-L60-02) provi il cuore dell'infrastruttura come codice: tenere un file di configurazione sotto Git e vedere ogni cambiamento.

```
utente@labvm:~$ sudo apt install git
utente@labvm:~$ mkdir rete-officina && cd rete-officina
utente@labvm:~/rete-officina$ git init
utente@labvm:~/rete-officina$ git config user.name "Il tuo nome"
utente@labvm:~/rete-officina$ git config user.email "tu@example.com"
```

1. Con un editor (per esempio `nano vlan.yml`) scrivi il file di 61.7 e salvalo.
2. Registra la prima versione: `git add vlan.yml` e poi `git commit -m "VLAN di SW1-UFFICIO"`.
3. Aggiungi la VLAN 20 MAGAZZINO al file, salva, e scrivi `git diff`.
4. Registra la seconda versione con un messaggio che spieghi il motivo, poi guarda la storia con `git log --oneline`.

<details>
<summary>Che cosa aspettarsi</summary>

`git diff` mostra alcune righe di intestazione, qualche riga vicina non cambiata, che serve da contesto, e le righe aggiunte, precedute da `+` (una riga tolta avrebbe un `-`): è esattamente ciò che un collega rivedrebbe prima di applicare la modifica. `git log --oneline` mostra due righe, una per versione, ciascuna con un codice breve e il tuo messaggio. Con `git checkout <codice> -- vlan.yml` potresti riportare il file com'era alla prima versione. Non hai configurato nessuno switch: hai preparato una piccola **fonte di verità**, del tipo che uno strumento come Ansible (L62) può applicare agli apparati.

</details>

---

<a id="l61_10"></a>
## 61.10 Spiegalo con parole tue

<a id="e-l61-01"></a>
**Spiegalo con parole tue · E-L61-01** · *risposta aperta*

Rispondi alla domanda di Marta in 61.1 («E a noi che cosa cambia?») in 5–7 righe, senza sigle non spiegate. Confronta l'officina con i Supermercati Valli.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che per l'officina il modo attuale (uno switch alla volta) va ancora bene, perché gli apparati sono pochi;
- spiega perché con 300 switch non va (tempo, errori, apparati che diventano diversi);
- nomina almeno un'alternativa (controller, cloud, automazione) e un passo utile anche per l'officina.

**Esempio:** «Per noi, per ora, cambia poco: abbiamo sei fra switch e router e il tecnico li conosce uno per uno, quindi configurarli a mano resta il modo più semplice. Per i Supermercati Valli è diverso: fare la stessa modifica a mano su trecento switch vuol dire giorni di lavoro e quasi certamente qualche errore. Lì conviene scrivere la modifica una volta e farla applicare da un programma, oppure gestire tutto da un pannello centrale. Anche noi però cominceremo a scrivere in un file le modifiche che ripetiamo, così quando arriverà la terza sede saremo pronti.»

</details>

---

<a id="l61_r2"></a>
## Riepilogo

- **Per dispositivo**: CLI via console e SSH, un apparato alla volta. Semplice, ma tempo, errori e **deriva** crescono con il numero di apparati (300 × 5 min = 25 h; con 1 errore su 100, almeno un errore quasi certo).
- Tre **piani**: **dati** (inoltro con le tabelle), **controllo** (OSPF, STP, LACP: decide le strade e riempie la tabella di routing; i MAC, invece, si imparano dai frame), **gestione** (SSH, SNMP, syslog, API).
- **Controller / SDN**: gestione (e in parte controllo) centralizzati; il piano dei dati resta negli apparati. **API northbound**: applicazioni ↔ controller (REST, JSON). **API southbound**: controller ↔ apparati (SSH, SNMP, NETCONF, RESTCONF, OpenFlow). Esempio: **Catalyst Center** (ex DNA Center).
- **Cloud**: pannello web del fornitore (Meraki), gli apparati si collegano da sé, messa in servizio senza tecnico; senza Internet si perde la gestione, non la rete locale.
- **Automazione**: programmi che fanno il lavoro ripetitivo (script, Ansible). **Imperativo** (i passi) e **dichiarativo** (lo stato finale, idempotente).
- **Infrastruttura come codice**: stato desiderato in file versionati (Git), revisione, applicazione automatica, fonte di verità.

---

<a id="l61_v"></a>
## 61.11 Verifica della lezione

Dodici domande; le ultime quattro ripassano L60, L22, L46 e L47. Annota la sicurezza, poi controlla nel paragrafo 61.12.

<a id="v-l61-01"></a>
### V-L61-01 · scelta singola

Quale protocollo appartiene al piano di controllo?

- **A.** SSH
- **B.** SNMP
- **C.** Syslog
- **D.** OSPF

<a id="v-l61-02"></a>
### V-L61-02 · abbinamento

Abbina l'interfaccia ai due estremi che collega.

| Interfaccia | Collega |
| --- | --- |
| 1. API northbound | a. controller e apparati di rete |
| 2. API southbound | b. tecnico e singolo apparato |
| 3. CLI via SSH, senza controller | c. applicazioni e controller |

<a id="v-l61-03"></a>
### V-L61-03 · vero o falso, con motivazione

«In una rete con controller, se il controller si guasta, i PC degli utenti non possono più comunicare fra loro.»

<a id="v-l61-04"></a>
### V-L61-04 · scelta multipla (più risposte giuste)

Quali sono caratteristiche tipiche della gestione dal cloud? Seleziona tutte le risposte corrette.

- **A.** Gli apparati si collegano da sé al servizio del fornitore.
- **B.** Serve un controller installato in ogni sede.
- **C.** Un apparato nuovo può prendere la configurazione senza un tecnico sul posto.
- **D.** Si gestisce da un pannello web raggiungibile da ovunque.
- **E.** Senza Internet gli switch smettono di inoltrare il traffico locale.

<a id="v-l61-05"></a>
### V-L61-05 · calcolo

Una catena ha 120 switch. Una modifica a mano richiede 4 minuti per switch. Quante ore servono? Con un errore ogni 200 modifiche, quanti errori ti aspetti?

<a id="v-l61-06"></a>
### V-L61-06 · scelta singola

Quale frase descrive lo stile **dichiarativo**?

- **A.** «Entra in configurazione, scrivi `vlan 50`, scrivi `name VOCE`, esci, salva.»
- **B.** «Sullo switch deve esistere la VLAN 50 con nome VOCE.»
- **C.** «Collegati in console e copia la configurazione da un file.»
- **D.** «Ripeti i comandi finché lo switch non dà errore.»

<a id="v-l61-07"></a>
### V-L61-07 · riordino

Metti in ordine i passi di una modifica fatta come infrastruttura come codice.

- **A.** Uno strumento applica la modifica a tutti gli apparati.
- **B.** Si modifica il file che descrive lo stato desiderato.
- **C.** Un collega rivede la modifica proposta.
- **D.** Si registra la modifica in Git e la si propone ai colleghi.
- **E.** Si verifica che gli apparati corrispondano alla descrizione.

<a id="v-l61-08"></a>
### V-L61-08 · scenario

In un'azienda con 40 switch, il tecnico scopre che 6 switch hanno ancora un vecchio server syslog configurato, anche se tutti dovrebbero essere uguali. Come si chiama il fenomeno, e quali due approcci di questa lezione lo prevengono o lo fanno emergere?

<a id="v-l61-09"></a>
### V-L61-09 · ripasso L60 · scelta singola

Il controller di un'azienda gira come VM su un host di tipo 1. Che cosa c'è fra la VM del controller e l'hardware?

- **A.** Solo l'hypervisor.
- **B.** L'hypervisor e un sistema operativo generico come Windows.
- **C.** Il runtime dei container.
- **D.** Niente: la VM usa l'hardware direttamente.

<a id="v-l61-10"></a>
### V-L61-10 · ripasso L22 · scelta singola

Un'API northbound REST viene usata con richieste HTTPS. Su quale trasporto e porta predefinita viaggia?

- **A.** UDP 443
- **B.** TCP 443
- **C.** TCP 22
- **D.** UDP 161

<a id="v-l61-11"></a>
### V-L61-11 · ripasso L46 · scelta singola

In quale piano collochi l'invio dei messaggi syslog da `SW3-OFFICINA` a `SRV-GESTIONE`?

- **A.** Dati
- **B.** Controllo
- **C.** Gestione
- **D.** In nessuno: syslog non riguarda gli apparati

<a id="v-l61-12"></a>
### V-L61-12 · ripasso L47 · scenario

Catalyst Center deve sapere ogni pochi minuti il carico delle interfacce di 300 switch. Quale protocollo, fra quelli che hai studiato nella Parte VI, può usare sull'API southbound, e chi fa da *agent*?

---

<a id="l61_s"></a>
## 61.12 Soluzioni ragionate

<a id="s-v-l61-01"></a>
### Soluzione V-L61-01

**Risposta corretta: D.**

- **A.** SSH serve a configurare: piano di gestione.
- **B.** SNMP serve a osservare e gestire: piano di gestione.
- **C.** Syslog porta messaggi a chi gestisce: piano di gestione.
- **D.** Corretta: OSPF scambia informazioni con i vicini per costruire la tabella di routing.

Rileggi [61.3](#l61_3).

<a id="s-v-l61-02"></a>
### Soluzione V-L61-02

**1–c, 2–a, 3–b.** Rileggi [61.4](#l61_4).

<a id="s-v-l61-03"></a>
### Soluzione V-L61-03

**Falso.** Il piano dei dati resta negli apparati: switch e router continuano a inoltrare con le tabelle e le configurazioni che hanno. Si perdono la gestione centralizzata e la possibilità di fare modifiche dal controller finché non torna. L'eccezione è il Wi-Fi con gli AP in modalità *local*: lì i dati dei client passano dal controller. Rileggi [61.4](#l61_4).

<a id="s-v-l61-04"></a>
### Soluzione V-L61-04

**Risposte corrette: A, C, D.**

- **A.** Corretta: la connessione parte dall'apparato verso il cloud.
- **B.** Il «controller» è il servizio del fornitore: in sede non serve.
- **C.** Corretta: messa in servizio senza toccarlo.
- **D.** Corretta.
- **E.** Senza Internet si perde la gestione, non l'inoltro locale.

Rileggi [61.5](#l61_5).

<a id="s-v-l61-05"></a>
### Soluzione V-L61-05

120 × 4 = 480 minuti = **8 ore**. Errori attesi: 120 ÷ 200 = **0,6**, cioè in media poco più di un errore ogni due campagne di modifiche come questa: la probabilità di farne almeno uno è 1 − (199/200)¹²⁰ ≈ 45%. Rileggi [ES-L61-01](#es-l61-01).

<a id="s-v-l61-06"></a>
### Soluzione V-L61-06

**Risposta corretta: B.**

- **A.** È una lista di passi: stile imperativo.
- **B.** Corretta: descrive lo stato finale, non come arrivarci.
- **C.** Anche questo è un passo da eseguire, a mano.
- **D.** È una cattiva idea in qualunque stile.

Rileggi [61.6](#l61_6).

<a id="s-v-l61-07"></a>
### Soluzione V-L61-07

**Ordine corretto: B, D, C, A, E.** Si modifica il file, lo si registra e lo si propone, un collega lo rivede, lo strumento applica, si verifica. Il punto chiave è che la revisione venga **prima** dell'applicazione: nessuna modifica arriva agli apparati senza essere passata da Git e da un secondo paio d'occhi. Rileggi [61.7](#l61_7).

<a id="s-v-l61-08"></a>
### Soluzione V-L61-08

È la **deriva della configurazione** (*configuration drift*). La prevengono l'**infrastruttura come codice** (una fonte di verità e il confronto periodico fra file e apparati) e l'**automazione** (la stessa modifica applicata a tutti, invece che a mano su alcuni). Anche un **controller** o il **cloud**, con configurazioni da modello, la riducono. Rileggi [61.2](#l61_2) e [61.7](#l61_7).

<a id="s-v-l61-09"></a>
### Soluzione V-L61-09

**Risposta corretta: A.**

- **A.** Corretta: il tipo 1 sta direttamente sull'hardware.
- **B.** Questo è il tipo 2.
- **C.** Il runtime riguarda i container, non le VM.
- **D.** Senza hypervisor non ci sarebbe la VM.

Rileggi [60.3 in L60](L60_virtualizzazione.md#l60_3).

<a id="s-v-l61-10"></a>
### Soluzione V-L61-10

**Risposta corretta: B.**

- **A.** HTTPS tradizionale usa TCP (UDP 443 è HTTP/3 su QUIC, un caso particolare).
- **B.** Corretta.
- **C.** È SSH.
- **D.** È SNMP.

Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l61-11"></a>
### Soluzione V-L61-11

**Risposta corretta: C.**

- **A.** Il messaggio non è traffico degli utenti.
- **B.** Syslog non serve a costruire tabelle di inoltro.
- **C.** Corretta: serve a chi gestisce la rete.
- **D.** Syslog è proprio il modo in cui gli apparati raccontano che cosa succede.

Rileggi [46.4 in L46](L46_syslog_ntp.md#l46_4) e [61.3](#l61_3).

<a id="s-v-l61-12"></a>
### Soluzione V-L61-12

**SNMP**: il controller fa da *manager* e interroga periodicamente (*polling*) gli **agent** SNMP che girano dentro ogni switch. In alternativa si usano protocolli più moderni (NETCONF, telemetria), ma all'esame basta SNMP. Rileggi [47.2 in L47](L47_snmp.md#l47_2).

---

<a id="l61_k"></a>
## 61.13 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L61-01 | I cinque approcci alla gestione (5.3)? | Per dispositivo, dal cloud, con controller, con automazione, come codice |
| K-L61-02 | I tre piani e un esempio ciascuno? | Dati (inoltro), controllo (OSPF, STP), gestione (SSH, SNMP) |
| K-L61-03 | API northbound? | Fra applicazioni e controller; di solito REST con JSON |
| K-L61-04 | API southbound? | Fra controller e apparati; SSH/CLI, SNMP, NETCONF, RESTCONF, OpenFlow |
| K-L61-05 | Che cosa resta negli apparati con un controller? | Il piano dei dati (l'inoltro) |
| K-L61-06 | Nome attuale di Cisco DNA Center? | Cisco Catalyst Center |
| K-L61-07 | Gestione dal cloud senza Internet? | Si perde la gestione; la rete locale continua a inoltrare |
| K-L61-08 | Imperativo e dichiarativo? | I passi da fare; lo stato finale voluto |
| K-L61-09 | Che cos'è l'idempotenza? | Applicare la stessa cosa più volte dà lo stesso risultato, senza danni |
| K-L61-10 | Infrastruttura come codice in una frase? | Stato desiderato in file versionati, rivisti e applicati da strumenti: la fonte di verità |

---

<a id="l61_f"></a>
## Fonti della lezione

- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 5.3.
- Open Networking Foundation, *Software-Defined Networking: The New Norm for Networks*, white paper, 2012 (architettura a tre strati, northbound e southbound) (l'anno non compare nella pagina).
- RFC 7426, *Software-Defined Networking (SDN): Layers and Architecture Terminology*, 2015 (piani di controllo, inoltro e gestione).
- RFC 6241 (NETCONF) e RFC 8040 (RESTCONF).
- Cisco, documentazione di **Catalyst Center** (ex DNA Center): panoramica della piattaforma e Intent API; la pagina per sviluppatori segnala che i due nomi indicano lo stesso prodotto (API 3.1.6; a dicembre 2026 il nome è invariato e risultano versioni 2.3.7 e 3.x).
- Cisco Meraki, documentazione sulla connessione degli apparati al cloud e sul comportamento senza connessione (Cisco sta unificando gestione cloud e on-premises).
- Cisco Meraki, *Trust* (senza connessione le statistiche d'uso restano nell'apparato e arrivano al cloud quando la linea torna): <https://www.cisco.com/site/us/en/about/corporate-strategy-office/acquisitions/meraki/trust.html>.
- Cisco Packet Tracer, guida in linea: *Configuring Network Controllers*, https://tutorials.ptnetacad.net/help/default/config_NetworkControllers.htm; Cisco Networking Academy, attività Packet Tracer *Manage and Configure Your Network Using a Network Controller*, dal corso su netacad.com (non riscontrato).
- Documentazione di Git (`git init`, `git diff`, `git log`).

I Supermercati Valli e lo studio di architetti sono casi inventati. Il tasso di errore «1 su 100» e i 5 minuti per switch sono ipotesi didattiche, non misure. Gli indirizzi `192.168.10.237` e `.238` usati in A-L61-01 valgono solo nel laboratorio.

---

[← Lezione 60 · Hypervisor, VM e container](L60_virtualizzazione.md) · [Indice](../README.md#indice) · [Lezione 62 · Dati strutturati e Ansible →](L62_ansible.md)
