<a id="l08"></a>
# Lezione 8 · Dispositivi e topologie

*Parte II · Come viaggiano i messaggi*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza. La pausa naturale è dopo il paragrafo 8.4. |
| **Ti serve** | Quaderno, matita, lo schema della tua rete di casa dell'attività A-L03-01. |
| **Prima di questa lezione** | [L07 Regole condivise: protocolli e livelli](L07_protocolli_e_livelli.md): a che livello lavorano switch e router. |
| **Esame CCNA v2.0** | Nessun obiettivo da solo, ma ruoli degli apparati, simboli e architetture (a due e tre livelli, spine-leaf) sono il vocabolario di tutto il dominio 1 e di molte domande del dominio 2. |

**Alla fine di questa lezione saprai:**

1. riconoscere il ruolo di **switch**, **router**, **access point**, **controller wireless**, **firewall** e **server**;
2. leggere e disegnare uno schema di rete con i **simboli standard**;
3. distinguere le **topologie** a stella, a stella estesa, a maglia e punto-punto;
4. descrivere una rete di **campus a due e a tre livelli** e una rete di **data center spine-leaf**;
5. scegliere l'architettura adatta a un caso semplice.

---

<a id="l08_1"></a>
## 8.1 Il problema di oggi: «mandami uno schema»

L'Officina Rossi vuole crescere: telecamere nel parcheggio, il Wi-Fi in magazzino, forse un giorno una seconda sede. Marta chiama un installatore per un preventivo, e lui chiede la prima cosa che chiede ogni tecnico:

> «Mi manda uno schema della rete com'è adesso?»

Marta non sa da dove cominciare. Tu sì, quasi: in L03 hai fatto l'inventario di casa tua. Oggi impari a scriverlo nella lingua che tutti i tecnici leggono, e a riconoscere le forme che prendono le reti quando diventano grandi.

<a id="l08_p"></a>
### Prova a indovinare

<a id="p-l08-01"></a>
**Prova a indovinare · P-L08-01** · *previsione*

Un'azienda con 500 dipendenti ha bisogno degli stessi servizi della scatoletta di Marta: switch, Wi-Fi, router. Come pensi che sia fatta la sua rete?

- **A.** Una scatoletta tutto in uno più grande e potente.
- **B.** Apparati separati, uno per ogni mestiere, spesso in coppia per non fermarsi se uno si guasta.
- **C.** Cinquecento scatolette, una per dipendente.
- **D.** Nessun apparato: si collega tutto direttamente a Internet.

<a id="p-l08-02"></a>
**Prova a indovinare · P-L08-02** · *previsione*

Oggi, nelle reti locali con il cavo, qual è la forma più comune dei collegamenti?

- **A.** Un unico cavo lungo a cui si attaccano tutti, uno dopo l'altro.
- **B.** Un anello chiuso, in cui i messaggi girano in tondo.
- **C.** Ogni dispositivo ha il suo cavo verso uno switch centrale, come i raggi di una stella.
- **D.** Ogni dispositivo è collegato direttamente a tutti gli altri.

Le risposte arriveranno nei paragrafi 8.2 e 8.4.

<a id="l08_r"></a>
### Cosa ti serve già sapere

<a id="r-l08-01"></a>
**Controllo lampo · R-L08-01**

A che livello lavora lo switch? E il router?

<details>
<summary>Riscontro</summary>

Lo **switch** al livello **2** (legge i MAC nei frame), il **router** al livello **3** (legge gli IP nei pacchetti). Rileggi [7.7 in L07](L07_protocolli_e_livelli.md#l07_7).

</details>

<a id="r-l08-02"></a>
**Controllo lampo · R-L08-02**

Quali quattro apparati contiene la scatoletta del provider?

<details>
<summary>Riscontro</summary>

**Switch**, **access point**, **router** e **modem**. Rileggi [3.5 in L03](L03_che_cos_e_una_rete.md#l03_5).

</details>

---

<a id="l08_2"></a>
## 8.2 Gli apparati, uno per mestiere

In casa e nei piccoli uffici, i mestieri della rete stanno tutti in una scatoletta. Quando una rete cresce, ogni mestiere ha bisogno di più potenza, più porte, più controllo, e soprattutto di **non fermarsi**. Ecco la risposta a **P-L08-01**: è la **B**. Le reti aziendali usano **apparati separati**, uno per ogni compito, e i più importanti sono spesso **doppi**: se uno si guasta, l'altro continua. Una scatoletta più grande (**A**) sarebbe un unico punto di guasto. Cinquecento scatolette (**C**) creerebbero cinquecento reti scollegate. E collegare tutto direttamente a Internet (**D**) non si può: ogni dispositivo ha bisogno di una rete locale per raggiungere il router, e la rete va anche protetta.

<a id="t-l08-01"></a>
**Tabella 8.1 · T-L08-01** · gli apparati e il loro mestiere

| Apparato | Mestiere | Livello | Lo approfondisci in |
| --- | --- | --- | --- |
| **Host** (endpoint): PC, telefoni, stampanti, telecamere, server | Usa la rete: è mittente o destinatario | tutti | L03 |
| **Switch** | Collega i dispositivi di una rete locale; consegna ogni frame alla porta giusta | 2 | L12 |
| **Switch di livello 3** (*multilayer*) | Uno switch che sa anche instradare fra reti, come un router, ma con molte porte e molto veloce | 2 e 3 | L36 |
| **Router** | Collega reti diverse e sceglie la strada; spesso collega la rete aziendale alla WAN o a Internet | 3 | L34 |
| **Access point** (AP) | Porta i dispositivi Wi-Fi nella rete con i cavi | 1 e 2 | L49 |
| **Controller wireless** (WLC) | Gestisce da un unico punto decine o centinaia di access point | — | L50 |
| **Firewall** | Lascia passare o blocca il traffico in base a regole; separa la rete interna da quella esterna | 3 e oltre | L53, L56, L73 |
| **Server** | Un host che offre servizi: file, gestionale, posta, siti | tutti | — |

Qualche parola in più sui due apparati nuovi.

- Il **firewall** è il «portiere» della rete: controlla chi entra e chi esce secondo un regolamento. I firewall moderni, detti *next-generation* (NGFW), riconoscono anche le **applicazioni** (non solo gli indirizzi) e spesso integrano un sistema che riconosce gli attacchi noti (IPS, *Intrusion Prevention System*). Nella scatoletta di Marta c'è un firewall semplice, integrato nel router.
- Il **controller wireless** serve quando gli access point sono tanti. Invece di configurarli uno per uno, li si configura una volta sola sul controller, che distribuisce le impostazioni. Gli access point gestiti così si chiamano *lightweight*; quelli che fanno tutto da soli, come quello di casa, *autonomi*.

<a id="q-l08-01"></a>
**Ferma e prova · Q-L08-01** · *scelta singola*

Un'azienda vuole bloccare l'accesso dall'esterno a tutti i suoi PC, lasciando raggiungibile solo il server del sito web. Quale apparato svolge questo compito?

- **A.** Il firewall.
- **B.** L'access point.
- **C.** Lo switch.
- **D.** Il controller wireless.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: lasciar passare o bloccare il traffico secondo regole è il mestiere del firewall.
- **B.** L'access point collega i dispositivi Wi-Fi alla rete.
- **C.** Lo switch consegna i frame nella rete locale, non applica regole su chi può entrare da fuori.
- **D.** Il controller gestisce gli access point.

</details>

---

<a id="l08_3"></a>
## 8.3 I simboli standard

Negli schemi di rete ogni apparato ha un simbolo. Quelli di Cisco sono così diffusi da essere diventati uno standard di fatto, e riconoscerli ti serve per leggere qualsiasi schema, anche in una domanda d'esame.

<a id="f-l08-01"></a>
**Figura 8.1**

![Tabella di simboli di rete: switch con frecce in versi opposti, router a cilindro con frecce, access point con onde, firewall a mattoni, server a torre, PC, stampante, nuvola per Internet; linee diverse per cavo, WAN e Wi-Fi.](../figure/L08/F-L08-01.svg)

I simboli più comuni negli schemi di rete, con il nome dell'apparato.

Uno schema può mostrare due cose diverse, ed è bene dichiarare quale.

- Lo **schema fisico** mostra dove sono gli apparati e come sono collegati i cavi: quale porta va dove, in quale stanza, in quale armadio.
- Lo **schema logico** mostra come viaggiano i dati: quali reti ci sono, con quali indirizzi, dove passano i confini fra le reti.

Per ora disegneremo schemi fisici; quelli logici arriveranno nella Parte III, insieme agli indirizzi.

<a id="es-l08-01"></a>
**Esempio svolto · ES-L08-01** · lo schema dell'Officina Rossi

Ecco come si disegna la rete di oggi dell'officina, partendo dall'inventario.

1. **Inventario.** Tre PC (uno è quello del gestionale), una stampante sul Wi-Fi, il telefono di Marta sul Wi-Fi, la scatoletta del provider, la linea verso Internet.
2. **Scomporre la scatoletta.** Nello schema disegniamo, dentro il riquadro della scatoletta, **un router**, **uno switch** e **un access point**: così si vede chi fa che cosa. (Il modem non lo disegniamo, per semplicità: adatta solo i segnali alla linea del provider.) Molti tecnici disegnano tutta la scatoletta come un solo simbolo di router con l'etichetta «modem-router»: va bene anche così, purché sia scritto.
3. **Collegamenti.** Linee continue dai tre PC allo switch; linee ondulate da stampante e telefono all'access point; dal router, una linea verso una nuvola «Internet».
4. **Etichette.** Accanto a ogni apparato, nome e, quando li sapremo, indirizzo e porta.

<a id="f-l08-02"></a>
**Figura 8.2**

![Schema dell'officina: dentro la scatoletta del provider ci sono un router, uno switch e un access point. Tre PC sono collegati allo switch con il cavo, la stampante e il telefono all'access point con il Wi-Fi, e il router è collegato a Internet con una linea da 100/20 Mbit/s.](../figure/L08/F-L08-02.svg)

La rete dell'Officina Rossi disegnata con i simboli standard: dentro la scatoletta del provider ci sono router, switch e access point (il modem non è disegnato).

<a id="a-l08-01"></a>
**Attività · A-L08-01** · il tuo schema, in versione professionale

Riprendi lo schema di casa che hai disegnato in L03 (A-L03-01) e ridisegnalo con i simboli standard:

1. scomponi il modem-router nei suoi apparati, come in ES-L08-01;
2. usa linee continue per i cavi e ondulate per il Wi-Fi;
3. aggiungi la nuvola «Internet»;
4. scrivi in alto a destra «schema fisico» e la data.

<details>
<summary>Che cosa aspettarsi</summary>

Ne verrà uno schema a forma di **stella**: tutti i dispositivi convergono sul modem-router. Se in casa hai un ripetitore Wi-Fi o uno switch dietro la TV, vedrai una stella con una «stellina» attaccata: è la stella estesa del paragrafo 8.4. Conserva lo schema: con gli indirizzi che troverai in L13 potrai farne anche uno schema logico.

</details>

---

<a id="l08_4"></a>
## 8.4 Topologie: le forme delle reti

La **topologia** è la forma dei collegamenti. Ecco le principali.

<a id="f-l08-03"></a>
**Figura 8.3**

![Cinque topologie: a stella con uno switch al centro, a stella estesa con switch collegati a uno switch centrale, a maglia completa con quattro router collegati tutti fra loro, a maglia parziale con solo alcuni collegamenti, punto-punto con due router.](../figure/L08/F-L08-03.svg)

Stella, stella estesa, maglia completa, maglia parziale e punto-punto.

| Topologia | Come è fatta | Pregi | Difetti | Dove la trovi |
| --- | --- | --- | --- | --- |
| **Stella** | Ogni dispositivo ha un cavo verso un apparato centrale | Semplice; un cavo rotto ferma un solo dispositivo | Se si guasta il centro, si ferma tutto | Ogni rete locale |
| **Stella estesa** | Più stelle collegate a un centro | Cresce facilmente, piano per piano | Il centro resta critico | Uffici su più piani, campus |
| **Maglia completa** | Ogni apparato è collegato con tutti gli altri | Massima ridondanza: tante strade alternative | Costosa: i collegamenti crescono in fretta | Pochi apparati molto importanti |
| **Maglia parziale** | Solo alcuni dei collegamenti diretti possibili fra gli apparati | Buon compromesso | Va progettata | WAN fra molte sedi |
| **Punto-punto** | Due apparati collegati direttamente | Semplicissima | Collega solo due punti | Collegamenti fra router, fra sedi |

Ecco la risposta a **P-L08-02**: è la **C**, la **stella**. Le forme **A** (un cavo unico, detto *bus*) e **B** (l'anello) erano comuni nelle prime reti locali, ma oggi sono storia: un solo guasto poteva fermare tutti. La **D** è la maglia completa: ottima per pochi apparati critici, impensabile per centinaia di PC.

**Quanto costa una maglia completa?** Con *n* apparati, ognuno si collega agli altri *n* − 1; ma ogni cavo serve due apparati, quindi i collegamenti sono:

**collegamenti = n × (n − 1) : 2**

Con 4 router: 4 × 3 : 2 = **6**. Con 10 router: 10 × 9 : 2 = **45**. Con 50: 50 × 49 : 2 = **1.225**. Ecco perché la maglia completa si usa solo per pochi apparati.

<a id="q-l08-02"></a>
**Ferma e prova · Q-L08-02** · *calcolo*

Quanti collegamenti servono per collegare **6** router in maglia completa?

<details>
<summary>Riscontro</summary>

**15.** 6 × 5 : 2 = 30 : 2 = 15.

Se hai ottenuto 30, hai dimenticato di dividere per 2: ogni cavo collega **due** router e l'hai contato due volte. Se hai ottenuto 36, hai calcolato 6 × 6: un router non si collega a sé stesso.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a disegnare a memoria una stella estesa con un centro e due «stelline».

---

<a id="l08_5"></a>
## 8.5 Le architetture delle reti più grandi

Quando le reti crescono, le stelle si organizzano in **livelli gerarchici** (attenzione: qui «livello» indica un gradino della struttura fisica, non i livelli OSI di L07). Le architetture che devi conoscere sono tre.

### Campus a tre livelli

Un **campus** è la rete di una sede grande: un'azienda su più edifici, un ospedale, un'università. Il progetto classico ha tre livelli.

| Livello | Che cosa fa | Che apparati ci sono |
| --- | --- | --- |
| **Accesso** (*access*) | È dove si collegano gli utenti: PC, telefoni, stampanti, access point | Molti switch, di solito uno o più per piano |
| **Distribuzione** (*distribution*) | Raccoglie gli switch di accesso di un'area (un edificio) e applica le regole: quali reti, chi parla con chi | Switch di livello 3, in coppia |
| **Nucleo** (*core*) | Collega fra loro le distribuzioni, velocissimo; deve solo trasportare, senza perdere tempo | Switch di livello 3 molto potenti, in coppia |

Ogni switch di accesso è collegato a **entrambi** gli switch di distribuzione della sua area, e ogni distribuzione a entrambi i core: se si guasta un cavo fra switch, uno switch di distribuzione o uno switch core, c'è ancora un'altra strada. (Se si guasta uno switch di accesso, restano isolati solo i dispositivi collegati a quello.)

### Campus a due livelli (*collapsed core*)

In una sede più piccola, per esempio con un solo edificio, un livello di nucleo separato sarebbe sprecato: non ci sono diverse aree di distribuzione da collegare fra loro. Allora si **fondono** distribuzione e nucleo in un'unica coppia di switch: si parla di *collapsed core*, nucleo «compresso». Gli switch di accesso si collegano direttamente a questa coppia. È l'architettura che Cisco consiglia per i campus piccoli. Quando ci sono più edifici, o più aree di distribuzione da collegare, conviene passare ai tre livelli.

<a id="f-l08-04"></a>
**Figura 8.4**

![Due schemi di campus. A tre livelli: switch di accesso collegati a due switch di distribuzione, a loro volta collegati a due switch di nucleo. A due livelli: switch di accesso collegati direttamente a una coppia di switch che fa da distribuzione e nucleo.](../figure/L08/F-L08-04.svg)

In alto il campus a tre livelli (accesso, distribuzione, nucleo); in basso il campus a due livelli, con distribuzione e nucleo fusi.

### Data center: spine-leaf

Nei **data center**, dove centinaia di server si parlano continuamente fra loro, si usa un'architettura diversa, a due soli livelli:

- gli switch **leaf** («foglia») sono quelli a cui si collegano i server, di solito uno o due per armadio;
- gli switch **spine** («spina dorsale») collegano fra loro i leaf.

Le regole sono semplici e rigide: **ogni leaf è collegato a ogni spine**; i leaf non si collegano fra loro, e nemmeno gli spine. Risultato: per andare da un server sotto un leaf a un server sotto un altro leaf si passa sempre da **leaf → spine → leaf**, con lo stesso numero di passaggi e lo stesso ritardo prevedibile. E se serve più capacità, si aggiunge uno spine.

<a id="f-l08-05"></a>
**Figura 8.5**

![Due switch spine in alto e quattro switch leaf in basso, ciascun leaf collegato a entrambi gli spine. Un messaggio fra due server sotto leaf diversi attraversa leaf, spine e leaf. Aggiungendo uno spine si aggiungono quattro collegamenti.](../figure/L08/F-L08-05.svg)

In una rete spine-leaf ogni leaf è collegato a ogni spine; fra due server collegati a leaf diversi il percorso è sempre leaf, spine, leaf.

Quanti collegamenti servono? Ogni leaf a ogni spine: **collegamenti = spine × leaf**. Con 2 spine e 4 leaf: **8**.

<a id="q-l08-03"></a>
**Ferma e prova · Q-L08-03** · *scelta singola*

In una rete spine-leaf, quale collegamento **non** dovresti mai trovare?

- **A.** Leaf 1 – Spine 1
- **B.** Leaf 3 – Spine 2
- **C.** Un server collegato al Leaf 4
- **D.** Leaf 1 – Leaf 2

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Collegamento normale: ogni leaf va a ogni spine.
- **B.** Collegamento normale, per la stessa regola.
- **C.** Collegamento normale: i server si collegano ai leaf.
- **D.** Giusto: i leaf non si collegano fra loro. Il percorso fra leaf passa sempre da uno spine.

</details>

<a id="cg-l08-01"></a>
**Caso guidato · CG-L08-01** · far crescere un data center

Un piccolo data center ha 2 spine e 6 leaf.

1. Collegamenti fra spine e leaf: **____** × **____** = **____**.
2. Si aggiunge un terzo spine. Il nuovo spine deve collegarsi a **____** leaf. I collegamenti diventano **____**.
3. Fra un server sotto il leaf 1 e uno sotto il leaf 6, quanti switch attraversa il messaggio? **____** (quali: **____**).

<details>
<summary>Riscontro</summary>

1. **2** × **6** = **12**.
2. A **tutti e 6** i leaf; i collegamenti diventano **18** (3 × 6).
3. **3** switch: leaf 1, uno spine, leaf 6. Sempre tre, qualunque coppia di leaf scegli: è la prevedibilità che rende questa architettura adatta ai data center.

</details>

---

<a id="l08_6"></a>
## 8.6 Dove stanno i servizi: in casa o nel cloud

Un'ultima distinzione, che incontrerai sempre più spesso:

- **on-premises** («in sede»): i server sono dell'azienda e stanno nei suoi locali, come oggi il gestionale di Marta, sul PC in fondo all'ufficio;
- **cloud**: i servizi girano su server di un fornitore esterno, raggiungibili via Internet, e si pagano a consumo o in abbonamento, come il servizio di backup di L06.

Molte aziende usano entrambi: si parla di soluzione **ibrida**. Per la rete cambia molto: se i servizi sono nel cloud, il collegamento a Internet diventa importante quanto la rete interna. Lo vedrai nella Parte IX.

<a id="ct-l08-01"></a>
**Caso tuo · CT-L08-01** · la scuola su tre piani

Una scuola ha un solo edificio su tre piani. Su ogni piano ci sono circa 40 prese di rete e 4 access point. Nel seminterrato c'è la sala server con il collegamento a Internet. La scuola vuole che un guasto a un singolo switch centrale non fermi tutto l'edificio.

Proponi un'architettura (a due o a tre livelli?), dì quanti switch metti a ogni livello e come li colleghi, e disegna lo schema.

<details>
<summary>Soluzione</summary>

Una soluzione ragionevole è un campus **a due livelli** (*collapsed core*): con un solo edificio, un nucleo separato non servirebbe.

- **Accesso:** su ogni piano, switch con abbastanza porte per 40 prese e 4 access point, per esempio uno switch da 48 porte (o due da 24). In tutto tre switch di accesso (o sei).
- **Distribuzione e nucleo:** una **coppia** di switch di livello 3 nella sala server.
- **Collegamenti:** ogni switch di accesso è collegato a **entrambi** gli switch della coppia; i due switch della coppia sono collegati fra loro e al router o firewall verso Internet.

Se si guasta uno switch della coppia, ogni piano continua a funzionare attraverso l'altro. Se si guasta uno switch di accesso, si ferma solo il suo piano: per questo alcuni progetti ne mettono due per piano.

Se hai proposto tre livelli, non è sbagliato, ma è più costoso del necessario: il nucleo separato ha senso quando ci sono più edifici o più aree di distribuzione da collegare.

</details>

---

<a id="l08_7"></a>
## 8.7 Spiegalo con parole tue

<a id="e-l08-01"></a>
**Spiegalo con parole tue · E-L08-01** · *risposta aperta*

L'installatore propone a Marta di sostituire la scatoletta tutto in uno con un router, uno switch e un access point separati. Marta chiede: «Perché tre apparati, se ora ne ho uno?». Rispondi in 4–6 righe, citando almeno due vantaggi.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta** cita almeno due di questi vantaggi, spiegati in modo concreto:

- **più porte e più potenza** dove servono (le telecamere, il magazzino);
- **un guasto non ferma tutto**: se si rompe l'access point, i PC con il cavo continuano a lavorare;
- **più controllo**: regole, reti separate, Wi-Fi in magazzino ben coperto;
- **si cambia un pezzo alla volta** quando cresce l'officina.

**Esempio:** «Adesso un'unica scatola fa tutto, e se si guasta vi fermate. Con tre apparati separati, ognuno fa il suo mestiere meglio: lo switch avrà le porte per le telecamere, l'access point coprirà anche il magazzino. E se uno si rompe, gli altri continuano: i PC con il cavo lavorano anche senza Wi-Fi. Quando l'officina crescerà, cambieremo solo il pezzo che non basta più.»

</details>

---

<a id="l08_r2"></a>
## Riepilogo

- Nelle reti aziendali ogni mestiere ha il suo apparato: **switch**, **switch di livello 3**, **router**, **access point**, **controller wireless**, **firewall**, **server**. I più importanti sono **in coppia**.
- Il **firewall** lascia passare o blocca il traffico secondo regole; un **NGFW** riconosce anche le applicazioni.
- Il **controller wireless** gestisce molti access point da un unico punto.
- Gli schemi usano **simboli standard**. Lo **schema fisico** mostra apparati e cavi; lo **schema logico** reti e indirizzi.
- Topologie: **stella** (la più comune), **stella estesa**, **maglia** completa o parziale, **punto-punto**. Maglia completa: **n × (n − 1) : 2** collegamenti.
- **Campus a tre livelli:** accesso, distribuzione, nucleo. **A due livelli** (*collapsed core*): distribuzione e nucleo fusi.
- **Spine-leaf:** ogni leaf collegato a ogni spine, niente leaf–leaf né spine–spine; fra leaf diversi il percorso è sempre leaf–spine–leaf; collegamenti = **spine × leaf**.
- **On-premises** = server in sede; **cloud** = servizi da un fornitore via Internet; spesso **ibrido**.

---

<a id="l08_v"></a>
## 8.8 Verifica della lezione

Dieci domande; le ultime tre ripassano L03, L06 e L07. Annota la sicurezza, poi controlla nel paragrafo 8.9.

<a id="v-l08-01"></a>
### V-L08-01 · abbinamento

Abbina ogni apparato al suo mestiere.

| Apparato | Mestiere |
| --- | --- |
| 1. Firewall | a. Gestisce molti access point da un unico punto |
| 2. Controller wireless | b. Collega reti diverse e sceglie la strada |
| 3. Router | c. Blocca o lascia passare il traffico secondo regole |
| 4. Switch | d. Consegna i frame alla porta giusta nella rete locale |

<a id="v-l08-02"></a>
### V-L08-02 · calcolo

Quanti collegamenti servono per una maglia completa di **5** router? E per una rete spine-leaf con **4** spine e **10** leaf?

<a id="v-l08-03"></a>
### V-L08-03 · scelta singola

In un campus a tre livelli, a quale livello si collegano i PC degli utenti?

- **A.** Nucleo
- **B.** Distribuzione
- **C.** Accesso
- **D.** Spine

<a id="v-l08-04"></a>
### V-L08-04 · vero o falso, con motivazione

«Nella topologia a stella, se si rompe il cavo di un PC, si ferma tutta la rete.»

<a id="v-l08-05"></a>
### V-L08-05 · trova l'errore

Un progettista descrive il suo data center: «Architettura spine-leaf: 2 spine e 6 leaf. Ogni leaf è collegato a uno spine; per sicurezza ho collegato anche i leaf fra loro, a coppie». Trova i due errori.

<a id="v-l08-06"></a>
### V-L08-06 · scenario

Un'azienda ha tre edifici in un'area industriale, ciascuno con quattro piani di uffici. Architettura a due o a tre livelli? Motiva in due righe.

<a id="v-l08-07"></a>
### V-L08-07 · scelta multipla (più risposte giuste)

Quali di questi elementi sono tipici di uno **schema logico** più che di uno schema fisico? Seleziona tutte le risposte corrette.

- **A.** Gli indirizzi delle reti.
- **B.** In quale armadio si trova lo switch.
- **C.** Dove passano i confini fra una rete e l'altra.
- **D.** Il colore e la lunghezza dei cavi.

<a id="v-l08-08"></a>
### V-L08-08 · ripasso L07 · scelta singola

Uno switch di livello 3 è chiamato così perché:

- **A.** sta al terzo piano dell'edificio;
- **B.** oltre a inoltrare i frame, sa instradare i pacchetti fra reti diverse;
- **C.** ha tre porte;
- **D.** è il terzo switch della catena.

<a id="v-l08-09"></a>
### V-L08-09 · ripasso L06 · scenario

Gli switch di accesso di un campus hanno porte da 1 Gbit/s verso i PC. Perché, secondo te, i collegamenti fra accesso e distribuzione sono spesso da 10 Gbit/s?

<a id="v-l08-10"></a>
### V-L08-10 · ripasso L03 · scelta singola

Il gestionale di Marta oggi è installato su un PC in fondo all'ufficio. In che posizione è il gestionale, con il vocabolario di questa lezione e di L03?

- **A.** Cloud, host client.
- **B.** On-premises, host che fa da server.
- **C.** Cloud, apparato di rete.
- **D.** On-premises, apparato di rete.

---

<a id="l08_s"></a>
## 8.9 Soluzioni ragionate

<a id="s-v-l08-01"></a>
### Soluzione V-L08-01

**1–c, 2–a, 3–b, 4–d.**

<a id="s-v-l08-02"></a>
### Soluzione V-L08-02

- Maglia completa di 5: 5 × 4 : 2 = **10**.
- Spine-leaf 4 × 10 = **40**.

<a id="s-v-l08-03"></a>
### Soluzione V-L08-03

**Risposta corretta: C.**

- **A.** Il nucleo collega le distribuzioni e deve solo trasportare: niente utenti.
- **B.** La distribuzione raccoglie gli switch di accesso.
- **C.** Corretta: l'accesso è dove si collegano gli utenti.
- **D.** Spine è un livello dell'architettura spine-leaf, non del campus a tre livelli. E anche lì gli utenti e i server si collegano ai leaf, non agli spine.

<a id="s-v-l08-04"></a>
### Soluzione V-L08-04

**Falso.** Nella stella ogni dispositivo ha il **suo** cavo verso il centro: se si rompe, si ferma solo quel dispositivo. La rete si ferma tutta se si guasta il **centro**, cioè lo switch.

<a id="s-v-l08-05"></a>
### Soluzione V-L08-05

1. Ogni leaf deve essere collegato a **ogni** spine, non a uno solo: servono 2 × 6 = 12 collegamenti.
2. I leaf **non** si collegano fra loro: il percorso fra leaf passa sempre da uno spine. Le coppie leaf–leaf rompono la regola e rendono i percorsi diversi fra loro.

<a id="s-v-l08-06"></a>
### Soluzione V-L08-06

**A tre livelli** è la scelta naturale: ogni edificio ha la sua coppia di distribuzione per i suoi quattro piani, e un nucleo collega i tre edifici. Una soluzione a due livelli con un'unica coppia centrale per tre edifici è possibile, ma riceverebbe i collegamenti di tutti i piani di tutti gli edifici: più difficile da gestire e da far crescere.

<a id="s-v-l08-07"></a>
### Soluzione V-L08-07

**Risposte corrette: A, C.**

- **A.** Corretta: le reti e i loro indirizzi sono informazioni logiche.
- **B.** È un'informazione fisica: dove sta l'apparato.
- **C.** Corretta: i confini fra le reti sono logici (li tracciano i router).
- **D.** È un'informazione fisica.

<a id="s-v-l08-08"></a>
### Soluzione V-L08-08

**Risposta corretta: B.**

- **A.** «Livello» qui si riferisce al modello OSI, non ai piani dell'edificio.
- **B.** Corretta: lavora anche al livello 3, quello degli IP e delle reti.
- **C.** Il numero di porte non c'entra.
- **D.** Nemmeno la posizione nella catena.

Rileggi [7.5 in L07](L07_protocolli_e_livelli.md#l07_5).

<a id="s-v-l08-09"></a>
### Soluzione V-L08-09

Perché da quel collegamento passa il traffico di **tutti** i PC dello switch di accesso, magari 48. Se fosse da 1 Gbit/s come le singole porte, diventerebbe il **collo di bottiglia** di L06 appena qualche PC lavora insieme. Rileggi [6.7 in L06](L06_velocita_e_misure.md#l06_7).

<a id="s-v-l08-10"></a>
### Soluzione V-L08-10

**Risposta corretta: B.**

- **A.** Il gestionale è in sede, non nel cloud; e il PC che lo ospita risponde alle richieste, quindi fa da server.
- **B.** Corretta.
- **C.** Non è nel cloud, e un PC non è un apparato di rete.
- **D.** È in sede, ma un PC che ospita il gestionale è un host.

Rileggi [3.3 in L03](L03_che_cos_e_una_rete.md#l03_3).

---

<a id="l08_k"></a>
## 8.10 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L08-01 | Che cosa fa un firewall? E un NGFW? | Blocca o lascia passare il traffico secondo regole; un NGFW riconosce anche le applicazioni |
| K-L08-02 | A che cosa serve un controller wireless? | A gestire molti access point da un unico punto |
| K-L08-03 | Schema fisico e schema logico: differenza? | Fisico: apparati, cavi, porte, luoghi. Logico: reti, indirizzi, confini |
| K-L08-04 | Topologia più comune nelle LAN? | Stella (e stella estesa) |
| K-L08-05 | Collegamenti di una maglia completa di n apparati? | n × (n − 1) : 2 |
| K-L08-06 | I tre livelli del campus? | Accesso, distribuzione, nucleo (core) |
| K-L08-07 | Che cos'è il collapsed core? | Campus a due livelli: distribuzione e nucleo fusi |
| K-L08-08 | Le regole dello spine-leaf? | Ogni leaf a ogni spine; niente leaf–leaf né spine–spine; fra leaf diversi, percorso leaf–spine–leaf |
| K-L08-09 | On-premises e cloud? | Server in sede; servizi di un fornitore via Internet |

---

<a id="l08_f"></a>
## Fonti della lezione

- Cisco, *Campus LAN and Wireless LAN Solution Design Guide* (Cisco Validated Design, aggiornata il 4/5/2020): architetture a tre livelli e *collapsed core*.
- Cisco, *Borderless Campus 1.0 Design Guide*, capitolo *Campus Models*: quando scegliere due o tre livelli. <https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Campus/Borderless_Campus_Network_1-0/Borderless_Campus_1-0_Design_Guide/BN_Campus_Models.html>.
- Cisco, *Cisco Massively Scalable Data Center Network Fabric Design and Operation White Paper* (20/10/2026): ogni leaf collegato a ogni spine; *Cisco Data Center Spine-and-Leaf Architecture: Design Overview*, altre regole dello spine-leaf (non riscontrato).
- Cisco, *Network Topology Icons*: i simboli standard.
- Cisco, programma ufficiale dell'esame 200-301 v2.0.

L'officina, la scuola e il data center degli esempi sono inventati.

---

[← Lezione 7 · Regole condivise: protocolli e livelli](L07_protocolli_e_livelli.md) · [Indice](../README.md#indice) · [Lezione 9 · Il rame: segnali, cavi e connettori →](L09_rame.md)
