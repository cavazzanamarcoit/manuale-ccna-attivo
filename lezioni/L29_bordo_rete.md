<a id="l29"></a>
# Lezione 29 · Collegare il bordo della rete

*Parte IV · Le mani sugli apparati*

| | |
| --- | --- |
| **Durata** | Circa due ore e un quarto. La pausa naturale è dopo il paragrafo 29.4. |
| **Ti serve** | Quaderno, calcolatrice e Packet Tracer, con il file `L28_trunk.pkt`. |
| **Prima di questa lezione** | [L27 VLAN e porte di accesso](L27_vlan.md) e [L28 Trunk 802.1Q](L28_trunk.md). Per il PoE, [9.6 in L09](L09_rame.md#l09_6) (i cavi in rame). |
| **Esame CCNA v2.0** | 2.2.a–e: configurare le porte verso PC, stampanti e dispositivi IoT (a), access point autonomi e con controller (b), telefoni IP (c), host virtualizzati (d) e appliance di rete (e), con VLAN e PoE. Port channel e LACP verso gli host li vedrai in L32. |

**Alla fine di questa lezione saprai:**

1. scegliere, per ogni tipo di dispositivo, **porta di accesso o trunk** e la VLAN giusta;
2. configurare una porta per **telefono e PC insieme** con la **voice VLAN**;
3. spiegare il **PoE**: chi dà e chi riceve energia, le norme 802.3af/at/bt, le **classi** e il **budget** dello switch;
4. usare `power inline` e leggere `show power inline`;
5. sapere come si collegano **access point**, **host virtualizzati** e **appliance**;
6. mettere in sicurezza le **porte inutilizzate**: VLAN 998 e `shutdown`.

---

<a id="l29_1"></a>
## 29.1 Il problema di oggi: telefoni, telecamere e access point

Marta ha deciso di fare le cose per bene, e in una settimana arrivano tre scatoloni:

- **tre telefoni IP** per le scrivanie dell'ufficio, perché il provider sposta il centralino su Internet;
- **quattro telecamere** per il parcheggio, quelle che desiderava da L08, con un **videoregistratore di rete** (NVR, *Network Video Recorder*) che le registra e le mostra su un monitor;
- **tre access point**, che il tecnico configurerà nella Parte VII.

`SW1-UFFICIO` è ancora sul banco di prova, accanto all'armadio dell'ufficio, e **non** è collegato alla rete vecchia. Ma si può già preparare tutto: i telefoni li provate sul banco, i cavi delle telecamere arrivano già lì, e il giorno della migrazione (L37) basterà portare sullo switch i cavi delle scrivanie. Le scrivanie hanno una sola presa di rete ciascuna; il parcheggio non ha prese di corrente.

> «Il telefono e il PC dove li attacco, se la presa è una? E le telecamere, fuori, chi le accende? Mi hanno detto che basta il cavo di rete. Ma allora lo switch è anche una ciabatta?»

È il momento di decidere, porta per porta, che cosa si collega e come. Lo switch arrivato in L24 era stato scelto con il **PoE** proprio per questo ([9.6 in L09](L09_rame.md#l09_6) te l'aveva promesso).

> Nella storia `SW1-UFFICIO` è un Catalyst PoE con IOS XE e le porte si chiamano `GigabitEthernet1/0/1`…`1/0/24`; il 2960-24TT di Packet Tracer ha `Fa0/1`…`Fa0/24` e **non ha PoE**. Le configurazioni usano i nomi di Packet Tracer (stesso numero di porta); gli output del PoE vengono dallo switch vero.

<a id="l29_p"></a>
### Prova a indovinare

<a id="p-l29-01"></a>
**Prova a indovinare · P-L29-01** · *previsione*

Alla scrivania c'è una sola presa. Il telefono deve stare nella VLAN 50 VOCE, il PC nella VLAN 10 UFFICIO. Come si fa?

- **A.** Serve un secondo cavo: una porta può stare in una sola VLAN.
- **B.** La porta diventa un trunk che ammette tutte le VLAN, e telefono e PC scelgono la loro.
- **C.** Il PC si collega al telefono, il telefono allo switch; la porta resta di accesso nella VLAN 10, con in più una VLAN per la voce.
- **D.** Si mettono telefono e PC nella stessa VLAN 10: la VLAN voce non serve.

<a id="p-l29-02"></a>
**Prova a indovinare · P-L29-02** · *previsione*

Una telecamera PoE dichiara di consumare al massimo **12,95 W**. Quanta potenza riserva lo switch sulla sua porta?

- **A.** 12,95 W, esattamente quanto consuma.
- **B.** 15,4 W, un po' di più.
- **C.** 30 W, il massimo di qualunque porta.
- **D.** Nessuna: lo switch dà corrente finché ce n'è.

Le risposte arriveranno nei paragrafi 29.4 e 29.5.

<a id="l29_r"></a>
### Cosa ti serve già sapere

<a id="r-l29-01"></a>
**Controllo lampo · R-L29-01**

Una porta di accesso porta quante VLAN? E un trunk? Su quale dei due viaggiano frame con l'etichetta 802.1Q?

<details>
<summary>Riscontro</summary>

La porta di accesso **una**, senza etichetta; il trunk **molte**, con l'etichetta (tranne la nativa). Rileggi [28.2 in L28](L28_trunk.md#l28_2).

</details>

<a id="r-l29-02"></a>
**Controllo lampo · R-L29-02**

Quale campo dell'etichetta 802.1Q porta la **priorità** del frame, e su quanti bit?

<details>
<summary>Riscontro</summary>

Il **PCP** (*Priority Code Point*), 3 bit: valori da 0 a 7. Rileggi [28.3 in L28](L28_trunk.md#l28_3).

</details>

<a id="r-l29-03"></a>
**Controllo lampo · R-L29-03**

Qual è la lunghezza massima di un collegamento Ethernet su rame (1000BASE-T)? Quante coppie usa?

<details>
<summary>Riscontro</summary>

**100 metri**, usando tutte e **quattro** le coppie. Rileggi [9.3](L09_rame.md#l09_3) (la distanza) e [9.6 in L09](L09_rame.md#l09_6) (le coppie).

</details>

---

<a id="l29_2"></a>
## 29.2 Una porta, un mestiere

Finora hai configurato porte «generiche»: di accesso in una VLAN, oppure trunk. Al bordo della rete (*edge*), dove si collegano i dispositivi, ogni tipo di dispositivo ha le sue esigenze. Conviene pensare per **schede porta**: per ogni tipo, che modo, che VLAN, se serve il PoE, che cosa aggiungere per la sicurezza.

<a id="t-l29-01"></a>
**Tabella 29.1 · T-L29-01** · le schede porta in sintesi (le sigle nuove sono spiegate nei paragrafi dell'ultima colonna)

| Dispositivo | Modo della porta | VLAN | PoE | Dove lo studi |
| --- | --- | --- | --- | --- |
| PC, stampante | accesso | quella del gruppo (10, 20, 30) | di solito no | 29.3 |
| Dispositivo IoT (telecamera, sensore) | accesso | una VLAN **sua** (60) | spesso sì | 29.3, 29.5 |
| Telefono IP (con PC dietro) | accesso + **voice VLAN** | dati 10, voce 50 | sì | 29.4, 29.5 |
| Access point con controller | di solito accesso | VLAN degli AP (99) | sì | 29.6, L50 |
| Access point autonomo o gestito dal cloud | di solito trunk | VLAN degli SSID + gestione | sì | 29.6, L50 |
| Host di virtualizzazione | trunk (spesso due porte in LACP) | VLAN delle VM + gestione | no | 29.7, L60 |
| Appliance (firewall, NVR, NAS) | accesso o trunk, secondo il ruolo | dipende | di solito no | 29.7 |
| Porta inutilizzata | accesso, **spenta** | 998 PARCHEGGIO | — | 29.8 |

Due aggiunte valgono per **tutte** le porte verso i dispositivi e le vedrai più avanti: **PortFast**, che accende subito la porta senza le attese dello Spanning Tree (L31), e la **port security**, che limita chi può collegarsi (L57).

<a id="f-l29-01"></a>
**Figura 29.1**

![Otto schede, una per tipo di dispositivo. PC, stampante e telecamera su porte di accesso nella loro VLAN; telefono con PC dietro su porta di accesso con VLAN voce; access point su accesso o trunk secondo l'architettura; host di virtualizzazione su trunk; firewall, NAS e NVR su accesso o trunk secondo il ruolo, con l'NVR nella VLAN 60; porta inutilizzata spenta nella VLAN 998. Un fulmine indica le porte con PoE.](../figure/L29/F-L29-01.svg)

Una scheda per ogni tipo di dispositivo: modo della porta, VLAN, PoE e comandi chiave.

---

<a id="l29_3"></a>
## 29.3 PC, stampanti e dispositivi IoT

**PC e stampanti** sono il caso di L27: porta di accesso nella VLAN del gruppo, con una `description` che dica che cosa c'è dall'altra parte. Per la **stampante** vale un'abitudine in più: ha un **indirizzo fisso** (all'officina `192.168.10.171`, nel piano), perché tutti i PC la cercano lì. Oggi ne prepari la porta, la Fa0/6; il giorno della migrazione (L37) la stampante passerà dal Wi-Fi al cavo, così ai preventivi che a volte non si stampano (L01) togliete almeno un sospetto.

**Dispositivi IoT** (*Internet of Things*): telecamere, sensori, badge, condizionatori collegati. Funzionano come un PC (porta di accesso, una VLAN), ma con due differenze che contano:

- il loro software si aggiorna di rado ed è spesso il punto debole della rete: meglio che stiano in una **VLAN loro**, separata da PC e server, dove un router potrà decidere che cosa possono raggiungere (le ACL, L55);
- molti si alimentano con il **PoE** (29.5).

All'officina i dispositivi IoT sono le **telecamere** del parcheggio, in una VLAN nuova: la **60 TELECAMERE**. Anche l'NVR va lì, perché deve parlare con loro (lo vedi in 29.7).

**Due VLAN nuove, due reti nuove.** Telecamere e telefoni non c'erano nel piano di L17, e nella `192.168.10.0/24` sono rimasti liberi solo dodici indirizzi, da `.244` a `.255`. Il tecnico apre allora un secondo blocco privato, `192.168.11.0/24`, e ne usa due pezzi: **`192.168.11.0/26`** per la VLAN 50 VOCE (62 host) e **`192.168.11.64/27`** per la VLAN 60 TELECAMERE (30 host). Il gateway sarà, come sempre, il primo host: `192.168.11.1` e `192.168.11.65`.

Per le telecamere riserva agli indirizzi fissi il tratto `.70`–`.80`: NVR `192.168.11.70`, telecamere da `.71` a `.74`. Telecamere e NVR nella stessa VLAN funzionano già oggi, senza router: è un'«isola», e sono i primi dispositivi a lavorare davvero sulla rete nuova.

Ecco i comandi. Le Fa0/5 e Fa0/6 sono già di accesso nella VLAN 10 da L27: qui cambi solo la descrizione.

```
SW1-UFFICIO(config)# vlan 60
SW1-UFFICIO(config-vlan)# name TELECAMERE
SW1-UFFICIO(config-vlan)# exit
SW1-UFFICIO(config)# interface range fastEthernet 0/16 - 20
SW1-UFFICIO(config-if-range)# switchport mode access
SW1-UFFICIO(config-if-range)# switchport access vlan 60
SW1-UFFICIO(config-if-range)# interface fastEthernet 0/16
SW1-UFFICIO(config-if)# description NVR TELECAMERE
SW1-UFFICIO(config-if)# interface fastEthernet 0/17
SW1-UFFICIO(config-if)# description TELECAMERA 1
SW1-UFFICIO(config-if)# interface fastEthernet 0/5
SW1-UFFICIO(config-if)# description SERVER GESTIONALE
SW1-UFFICIO(config-if)# interface fastEthernet 0/6
SW1-UFFICIO(config-if)# description STAMPANTE
SW1-UFFICIO(config-if)# end
```

Le Fa0/18–Fa0/20 ricevono allo stesso modo le descrizioni `TELECAMERA 2`, `3` e `4`.

> **Errore tipico · L'IoT insieme ai PC.** «Tanto è solo una telecamera»: e la si mette nella VLAN dell'ufficio. Ma se qualcuno ne sfrutta un difetto, si ritrova nella stessa VLAN dei PC e del server del gestionale, senza nessun router in mezzo. Una VLAN per l'IoT costa un comando.

<a id="q-l29-01"></a>
**Ferma e prova · Q-L29-01** · *scelta singola*

Arriva un sensore di temperatura con il cavo di rete per il magazzino. Qual è la scelta migliore per la sua porta?

- **A.** Porta di accesso in una VLAN separata dai PC, per esempio una VLAN dei dispositivi IoT.
- **B.** Trunk, così il sensore può raggiungere tutte le VLAN.
- **C.** Porta di accesso nella VLAN 1, che è fatta per i dispositivi semplici.
- **D.** Porta di accesso nella VLAN 99, insieme agli apparati di rete.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: accesso, in una VLAN separata da PC e server. All'officina potrebbe stare con le telecamere, o in una VLAN IoT nuova se ne arriveranno altri.
- **B.** Un sensore non capisce le etichette e non deve vedere tutte le VLAN.
- **C.** La VLAN 1 non è per nessun dispositivo: è quella da evitare (L27).
- **D.** La VLAN di gestione è riservata agli apparati di rete: metterci un dispositivo IoT gli darebbe accesso agli switch.

</details>

---

<a id="l29_4"></a>
## 29.4 Telefono e PC sulla stessa presa: la voice VLAN

Un **telefono IP** ha dentro un piccolo switch a tre porte: una verso la presa a muro (lo switch), una verso il PC, una interna per il telefono stesso. Così basta **una presa** per due dispositivi: il PC si collega al telefono, il telefono allo switch.

Ma voce e dati devono stare in VLAN diverse (voce 50, ufficio 10): la voce ha bisogno di priorità (una telefonata soffre il ritardo più di un'e-mail, L22) e di un'altra rete IP (la `192.168.11.0/26` di 29.3). La soluzione si chiama **voice VLAN**:

- la porta dello switch resta una **porta di accesso** nella VLAN 10: i frame del **PC** viaggiano **senza etichetta**, come sempre;
- in più la porta ha una **VLAN voce**, la 50: il **telefono** manda i suoi frame **con l'etichetta 802.1Q** della VLAN 50, e nel campo **PCP** (R-L29-02) mette una priorità alta, di solito **5**;
- il telefono scopre il numero della VLAN voce dallo switch stesso, con **CDP** (i telefoni Cisco) o **LLDP-MED** (gli altri): sono i protocolli di presentazione fra vicini che vedrai in L33.

Ecco la risposta a **P-L29-01**: è la **C**. PC dietro al telefono, porta di accesso nella VLAN 10 con la voice VLAN 50: due VLAN sulla stessa presa, una senza etichetta (dati) e una con l'etichetta (voce). Non serve un secondo cavo (**A**): la regola «una porta, una VLAN» ha questa eccezione voluta. Un trunk con tutte le VLAN (**B**) funzionerebbe tecnicamente, ma porterebbe al PC e al telefono VLAN che non devono vedere, e il PC non sa scegliere niente: è un rischio, non una soluzione. Telefono e PC nella stessa VLAN (**D**) mescolano voce e dati: niente priorità separata, niente rete separata per i telefoni.

<a id="f-l29-02"></a>
**Figura 29.2**

![Un PC è collegato a un telefono IP, che è collegato allo switch. Lo switch comunica al telefono che la VLAN voce è la 50. I frame del PC arrivano allo switch senza etichetta e finiscono nella VLAN 10; i frame del telefono hanno l'etichetta della VLAN 50 con priorità 5 e finiscono nella VLAN 50.](../figure/L29/F-L29-02.svg)

Telefono e PC sulla stessa presa: i frame del PC viaggiano senza etichetta nella VLAN 10, quelli del telefono con l'etichetta della VLAN 50 e la priorità 5.

<a id="es-l29-01"></a>
**Esempio svolto · ES-L29-01** · le tre scrivanie dell'ufficio

La VLAN 50 non esiste ancora: la crei, poi configuri le porte Fa0/1–Fa0/3.

```
SW1-UFFICIO(config)# vlan 50
SW1-UFFICIO(config-vlan)# name VOCE
SW1-UFFICIO(config-vlan)# exit
SW1-UFFICIO(config)# interface range fastEthernet 0/1 - 3
SW1-UFFICIO(config-if-range)# description SCRIVANIA TEL+PC
SW1-UFFICIO(config-if-range)# switchport mode access
SW1-UFFICIO(config-if-range)# switchport access vlan 10
SW1-UFFICIO(config-if-range)# switchport voice vlan 50
SW1-UFFICIO(config-if-range)# end
```

La verifica, porta per porta:

```
SW1-UFFICIO# show interfaces fastEthernet 0/1 switchport
Name: Fa0/1
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
…
Access Mode VLAN: 10 (UFFICIO)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: 50 (VOCE)
…
```

La porta è ancora `static access`, non un trunk: non comparirà in `show interfaces trunk`. In `show vlan brief`, invece, la Fa0/1 compare **due volte**: nella riga della VLAN 10 e in quella della VLAN 50.

Ultimo passo: il trunk. Un giorno anche il magazzino avrà un telefono, su `SW2-MAGAZZINO`, e più avanti un secondo router si collegherà proprio a quello switch (L42) e dovrà vedere tutte le VLAN. Quindi la 50 e la 60 vanno **create** anche su SW2 e **aggiunte** alle ammesse ai due capi del trunk, con **`add`**, come hai imparato in [28.5](L28_trunk.md#l28_5):

```
SW1-UFFICIO(config)# interface gigabitEthernet 0/1
SW1-UFFICIO(config-if)# switchport trunk allowed vlan add 50,60
```

(Lo stesso sulla `Gi0/1` di SW2.)

**Il ragionamento in breve:** voice VLAN = porta di accesso con una seconda VLAN, etichettata, solo per il telefono.

> **Nel mondo reale · La priorità della voce.** Marcare i frame con PCP 5 serve solo se gli apparati **rispettano** la marcatura. Sugli switch Cisco si usano comandi di QoS come `mls qos trust` o `auto qos voip` (variano fra modelli, e Packet Tracer ne simula pochi). È la **qualità del servizio**, che vedrai in L71, oltre l'esame.

<a id="q-l29-02"></a>
**Ferma e prova · Q-L29-02** · *scelta multipla (più risposte giuste)*

Sulla porta Fa0/2 configurata come in ES-L29-01, quali affermazioni sono vere? Seleziona tutte le risposte corrette.

- **A.** I frame del PC arrivano allo switch senza etichetta e finiscono nella VLAN 10.
- **B.** I frame del telefono hanno l'etichetta 802.1Q della VLAN 50.
- **C.** La porta compare in `show interfaces trunk`.
- **D.** Il telefono può imparare il numero della VLAN voce con CDP o LLDP-MED.
- **E.** Il PC deve essere configurato con il numero della VLAN 10.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D.**

- **A.** Corretta.
- **B.** Corretta: e con la priorità nel campo PCP.
- **C.** È una porta di accesso con voice VLAN, non un trunk.
- **D.** Corretta.
- **E.** Il PC non sa nulla di VLAN: è la porta ad assegnarlo alla VLAN 10.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: perché la porta di una scrivania non diventa un trunk? Quale dei due frame, del PC o del telefono, porta l'etichetta?

---

<a id="l29_5"></a>
## 29.5 Il PoE: energia sullo stesso cavo

Ed ecco la promessa di L09. Il **PoE** (*Power over Ethernet*) porta sullo stesso cavo i dati e l'**alimentazione**. I ruoli hanno un nome:

- **PSE** (*Power Sourcing Equipment*): chi **dà** l'energia. Di solito lo switch; per una porta sola si può usare un **iniettore** PoE, una scatoletta fra uno switch normale e il dispositivo;
- **PD** (*Powered Device*): chi la **riceve**: telefoni, telecamere, access point.

Lo switch non manda corrente alla cieca. Prima di alimentare una porta segue tre passi:

1. **rilevamento** (*detection*): applica una tensione bassa, innocua, e cerca la «firma» elettrica di un PD (una resistenza di circa 25 kΩ). Un PC normale non ce l'ha, e non riceve niente;
2. **classificazione** (*classification*): il PD dichiara una **classe**, cioè quanta potenza gli serve al massimo;
3. **accensione**: se ha ancora abbastanza potenza da distribuire (il *budget*, fra poco), lo switch dà la tensione di lavoro (circa 50 V in continua) e da lì in poi controlla l'assorbimento.

Per questo collegare un PC a una porta PoE non è pericoloso: è la domanda che Marta fa sempre.

<a id="t-l29-02"></a>
**Tabella 29.2 · T-L29-02** · le norme PoE

| Norma (anno) | Nome comune | Tipo | Potenza alla porta dello switch (PSE) | Potenza garantita al dispositivo (PD) | Coppie usate |
| --- | --- | --- | --- | --- | --- |
| IEEE 802.3af (2003) | PoE | 1 | 15,4 W | 12,95 W | 2 |
| IEEE 802.3at (2009) | PoE+ | 2 | 30 W | 25,5 W | 2 |
| IEEE 802.3bt (2018) | PoE++, 4PPoE | 3 | 60 W | 51 W | 2 o 4 (4 sopra i 30 W) |
| IEEE 802.3bt (2018) | PoE++, 4PPoE | 4 | 90 W | 71,3 W | 4 |

Oggi tutte queste norme sono confluite nella norma Ethernet IEEE 802.3. Cisco usa anche due nomi suoi: **UPOE** (60 W), una soluzione proprietaria nata prima della 802.3bt, e **UPOE+** (90 W), che invece si basa sulla 802.3bt.

Perché la potenza al dispositivo è più bassa? Perché una parte si **disperde** nel cavo, che per lo standard può essere lungo fino a **100 m** (lo stesso limite di L09: il PoE non lo allunga). Il PSE deve garantire al PD la sua potenza anche con il cavo più lungo e peggiore ammesso.

<a id="t-l29-03"></a>
**Tabella 29.3 · T-L29-03** · le classi PoE

| Classe | Riservato dallo switch (PSE) | Massimo al dispositivo (PD) | Esempi | Norma |
| --- | --- | --- | --- | --- |
| 0 | 15,4 W | 12,95 W | dispositivi che non dichiarano una classe | 802.3af |
| 1 | 4,0 W | 3,84 W | sensori, piccoli telefoni | 802.3af |
| 2 | 7,0 W | 6,49 W | telefoni IP | 802.3af |
| 3 | 15,4 W | 12,95 W | telecamere, telefoni con schermo | 802.3af |
| 4 | 30 W | 25,5 W | access point, telecamere motorizzate | 802.3at |
| 5 | 45 W | 40 W | access point di fascia alta | 802.3bt |
| 6 | 60 W | 51 W | schermi, piccoli computer | 802.3bt |
| 7 | 75 W | 62 W | illuminazione, apparati grandi | 802.3bt |
| 8 | 90 W | 71,3 W | schermi grandi, riscaldatori di telecamere | 802.3bt |

Gli esempi sono indicativi: conta la classe scritta sulla scheda tecnica del dispositivo. Per la classe 4 alcuni switch assegnano all'inizio solo 15,4 W e salgono fino a 30 W quando il dispositivo lo chiede con CDP o LLDP. Nel calcolo del budget conta sempre 30 W.

Ecco la risposta a **P-L29-02**: è la **B**. Una telecamera da 12,95 W è di **classe 3**, e lo switch le **riserva 15,4 W**: i 2,45 W in più sono il margine per le perdite nel cavo. Riservare esattamente il consumo (**A**) non basterebbe con un cavo lungo. I 30 W (**C**) sono il massimo di una porta PoE+, non quello che si dà a tutti. E lo switch non dà corrente «finché ce n'è» (**D**): tiene il conto, porta per porta, di quanto ha promesso.

**Il budget PoE.** Ogni switch PoE ha un **budget**: la potenza totale che può distribuire, che dipende dall'alimentatore e di solito è **minore** di «tutte le porte al massimo». Lo switch somma quanto riserva a ogni porta; quando il budget è finito, un nuovo PD resta **senza corrente**, anche se la sua porta è configurata bene. Il budget è una delle prime cose da guardare nella scheda tecnica di uno switch PoE.

<a id="es-l29-02"></a>
**Esempio svolto · ES-L29-02** · basta il budget di `SW1-UFFICIO`?

Supponiamo che il modello scelto per `SW1-UFFICIO` abbia un budget PoE di **370 W** (un valore tipico per un 24 porte PoE+; quello vero va letto nella scheda tecnica). I dispositivi PoE previsti:

| Dispositivi | Classe | Riservato per porta | Totale |
| --- | --- | --- | --- |
| 3 telefoni IP | 2 | 7,0 W | 21,0 W |
| 4 telecamere | 3 | 15,4 W | 61,6 W |
| 2 access point (AP1, AP3) | 4 | 30,0 W | 60,0 W |
| **Totale** | | | **142,6 W** |

Restano 370 − 142,6 = **227,4 W**: ampio margine, anche per altri access point o telecamere più esigenti. AP2, quello del magazzino, si collegherà a `SW2-MAGAZZINO` (L50).

**Il ragionamento in breve:** si somma ciò che lo switch **riserva** per classe, non il consumo medio dei dispositivi.

**I comandi.** Su uno switch PoE ogni porta è, per impostazione, in `power inline auto`: rileva, classifica e alimenta da sola. I comandi da conoscere, nel modo interfaccia:

| Comando | Effetto |
| --- | --- |
| `power inline auto` | predefinito: alimenta se rileva un PD, secondo la classe |
| `power inline auto max 15400` | come sopra, ma con un tetto di 15,4 W (il valore è in **milliwatt**): se il PD dichiara una classe che chiede di più, per esempio la 4, la porta **non** lo alimenta |
| `power inline static` | riserva la potenza in anticipo, anche prima che il PD si colleghi |
| `power inline never` | niente PoE su questa porta |

E la verifica, dallo switch vero, con i telefoni e le telecamere collegati:

```
SW1-UFFICIO# show power inline

Module   Available     Used     Remaining
          (Watts)     (Watts)    (Watts)
------   ---------   --------   ---------
1           370.0       82.6       287.4
Interface Admin  Oper       Power   Device              Class Max
                            (Watts)
--------- ------ ---------- ------- ------------------- ----- ----
Gi1/0/1   auto   on         7.0     Ieee PD             2     30.0
Gi1/0/2   auto   on         7.0     Ieee PD             2     30.0
Gi1/0/3   auto   on         7.0     Ieee PD             2     30.0
Gi1/0/4   auto   off        0.0     n/a                 n/a   30.0
Gi1/0/5   auto   off        0.0     n/a                 n/a   30.0
…
Gi1/0/16  auto   off        0.0     n/a                 n/a   30.0
Gi1/0/17  auto   on         15.4    Ieee PD             3     30.0
Gi1/0/18  auto   on         15.4    Ieee PD             3     30.0
Gi1/0/19  auto   on         15.4    Ieee PD             3     30.0
Gi1/0/20  auto   on         15.4    Ieee PD             3     30.0
…
```

Come si legge:

- in alto il **budget**: 370 W disponibili, 82,6 usati (3 × 7,0 + 4 × 15,4), 287,4 rimasti. Gli access point non sono ancora accesi;
- **Admin** è la configurazione (`auto`, oppure `off` con `power inline never`, `static` con `power inline static`); **Oper** è lo stato reale: `on` se alimenta, `off` se non c'è niente da alimentare, `power-deny` se ha riconosciuto un PD ma il budget non basta, `faulty` se c'è un guasto;
- **Power** è la potenza assegnata alla porta (qui secondo la classe; alcuni modelli e versioni mostrano il valore negoziato con CDP o LLDP, più preciso);
- **Device** dice che cosa ha riconosciuto: `Ieee PD` è un dispositivo standard; un telefono Cisco, grazie a CDP, compare con il suo modello;
- **Class** è la classe dichiarata; **Max** il massimo che la porta può dare (30 W su uno switch PoE+).

La Gi1/0/16 è l'NVR: si alimenta dalla presa di corrente, non è un PD, e la porta resta giustamente `off`. Per i dettagli di una porta c'è `show power inline gigabitEthernet 1/0/17 detail`.

> **All'esame · Packet Tracer e il PoE.** In Packet Tracer il 2960-24TT non ha PoE e non accetta i comandi `power inline`; i telefoni IP del simulatore si accendono con un alimentatore (lo vedi nel laboratorio). Il 3560 del simulatore ha invece `show power inline`, ma non aspettarti che si comporti in tutto come uno switch vero. All'esame ti basta sapere che cosa fanno i comandi, leggere `show power inline` e fare il conto del budget.

<a id="q-l29-03"></a>
**Ferma e prova · Q-L29-03** · *calcolo*

All'officina arriva una quinta telecamera, motorizzata, di **classe 4**. Quanto riserva lo switch per lei, e quanto resta del budget di ES-L29-02 (con gli access point compresi)?

<details>
<summary>Riscontro</summary>

Classe 4: **30 W**. Il totale passa da 142,6 a 172,6 W; restano 370 − 172,6 = **197,4 W**.

</details>

<a id="cg-l29-01"></a>
**Caso guidato · CG-L29-01** · la telecamera spenta

Il tecnico collega la quarta telecamera alla Gi1/0/20, ma la telecamera resta spenta. Leggi la riga e completa.

```
Interface Admin  Oper       Power   Device              Class Max
--------- ------ ---------- ------- ------------------- ----- ----
Gi1/0/20  off    off        0.0     n/a                 n/a   30.0
```

1. La colonna **Admin** dice **____**: sulla porta è configurato il comando **____**.
2. Quindi lo switch **____** il rilevamento, e la telecamera non riceve energia.
3. La correzione, nel modo interfaccia: **____**.
4. Se invece la riga avesse detto `auto` e `off`, con la telecamera collegata, quali due cause controlleresti? **____** e **____**.

<details>
<summary>Riscontro</summary>

1. `off`: è configurato `power inline never` (forse copiato da un'altra porta).
2. Lo switch **non fa nemmeno** il rilevamento.
3. `power inline auto` (oppure `no power inline never`, che riporta al predefinito).
4. La porta **spenta** con `shutdown` (una porta amministrativamente spenta non alimenta): `show interfaces status` la mostra `disabled`. Oppure il **cavo o la telecamera**: se lo switch non sente la firma del PD, per lui non c'è niente da alimentare. Il budget esaurito, invece, si riconosce perché *Oper* mostra `power-deny`, non `off`.

</details>

> **Nel mondo reale · Le telecamere d'inverno.** Molte telecamere da esterno hanno un piccolo riscaldatore per il vetro, che d'inverno fa salire il consumo: possono richiedere la classe 4 o la 802.3bt. Controlla sempre la classe sulla scheda tecnica, non solo il consumo «tipico».

---

<a id="l29_6"></a>
## 29.6 Gli access point

Un access point (L08) porta i dispositivi Wi-Fi nella rete. Come si collega allo switch dipende dall'**architettura**, che vedrai in L50:

- **AP autonomo** (*standalone*): fa tutto da solo. Ogni rete Wi-Fi (**SSID**) che trasmette corrisponde a una VLAN: per esempio la rete del personale alla VLAN 10, quella dei clienti alla VLAN 40. L'AP deve ricevere e mandare frame di più VLAN: la porta dello switch è un **trunk**, con le VLAN degli SSID e quella di gestione dell'AP. La gestione dell'AP può viaggiare con l'etichetta o senza, cioè nella nativa: la nativa del trunk deve corrispondere a come è configurato l'AP;
- **AP con controller** (*controller-based*, gli AP *lightweight* di L08): l'AP chiude il traffico Wi-Fi in un **tunnel** (CAPWAP) verso il **controller** (WLC), che lo consegna nelle VLAN giuste. Allo switch l'AP manda solo frame del tunnel, in **una** VLAN: la porta è di **accesso**, nella VLAN degli AP. Fa eccezione la modalità *FlexConnect*, in cui l'AP consegna localmente il traffico di alcune VLAN: allora serve un trunk;
- **AP gestito dal cloud**: si comporta come un autonomo nella consegna del traffico, quindi di solito ha un **trunk**.

In tutti i casi gli AP si alimentano con il **PoE**: gli AP Wi-Fi 6 chiedono di solito la classe 4 (PoE+), i più recenti anche la 802.3bt.

All'officina la scelta dell'architettura la farete in L50. Per ora il tecnico prepara le porte di AP1 (Fa0/7) e AP3 (Fa0/8) nel modo più comune con un controller, **accesso nella VLAN 99**, dove il piano mette gli indirizzi degli AP (`.229`–`.231`), e le lascia **spente** finché gli AP non verranno montati:

```
SW1-UFFICIO(config)# interface fastEthernet 0/7
SW1-UFFICIO(config-if)# description AP1 UFFICIO (L50)
SW1-UFFICIO(config-if)# switchport mode access
SW1-UFFICIO(config-if)# switchport access vlan 99
SW1-UFFICIO(config-if)# shutdown
```

E lo stesso per la Fa0/8 con `description AP3 SALA CLIENTI (L50)`. Se in L50 sceglierete AP autonomi, le due porte diventeranno trunk.

<a id="q-l29-04"></a>
**Ferma e prova · Q-L29-04** · *scelta singola*

Un access point lavora con un controller in modalità locale: tutto il traffico Wi-Fi viaggia nel tunnel CAPWAP. Come configuri la porta dello switch?

- **A.** Trunk con tutte le VLAN degli SSID.
- **B.** Accesso nella VLAN degli ospiti.
- **C.** Accesso nella VLAN degli AP, con PoE.
- **D.** Accesso con voice VLAN.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Il trunk serve agli AP che consegnano da soli il traffico nelle VLAN (autonomi, FlexConnect, cloud); qui ci pensa il controller.
- **B.** La VLAN degli ospiti è quella di un SSID, che il controller gestisce; l'AP non ci sta.
- **C.** Corretta: l'AP parla solo con il controller, dalla sua VLAN.
- **D.** La voice VLAN è per i telefoni.

</details>

---

<a id="l29_7"></a>
## 29.7 Host virtualizzati e appliance

**Host di virtualizzazione.** Un solo server fisico può far girare molte **macchine virtuali** (VM), grazie a un programma chiamato **hypervisor** (L60). Dentro il server c'è uno **switch virtuale** (*vSwitch*) che collega le VM alla scheda di rete fisica. Se le VM stanno in VLAN diverse (per esempio il gestionale nella 10 e un server di prova nella 30), la porta dello switch verso il server deve essere un **trunk**: lo switch virtuale legge le etichette e consegna ogni frame alla VM giusta. Le regole sono quelle di L28: VLAN ammesse solo quelle che servono, nativa concordata, DTP spento. Spesso il server ha **due** schede collegate a due porte, unite in un unico canale con **LACP** per avere più banda e una riserva: lo vedrai in L32. All'officina succederà in L60, quando il server del gestionale diventerà una VM.

**Appliance.** È un apparato dedicato a un solo mestiere: un firewall (L08), un NAS (*Network Attached Storage*, un disco di rete) per i backup, un controller wireless, un NVR. Come lo colleghi dipende dal ruolo:

- se lavora in **una** VLAN, porta di **accesso** (l'NVR dell'officina nella VLAN 60);
- se deve stare in **più** VLAN, per esempio un firewall che fa da gateway per l'ufficio e per gli ospiti, un **trunk** verso le sue interfacce logiche, come il router di L36;
- se serve banda o ridondanza, due porte in **LACP** (L32).

<a id="q-l29-05"></a>
**Ferma e prova · Q-L29-05** · *abbinamento*

Abbina il dispositivo alla configurazione della porta.

| Dispositivo | Porta |
| --- | --- |
| 1. Server con hypervisor e VM nelle VLAN 10 e 30 | a. Accesso nella VLAN 60 |
| 2. NVR delle telecamere | b. Trunk con le VLAN 10 e 30 (e la gestione dell'host) |
| 3. Telefono IP con PC dietro | c. Accesso nella VLAN 998, spenta |
| 4. Presa libera nella sala riunioni | d. Accesso nella VLAN 10 con voice VLAN 50 |

<details>
<summary>Riscontro</summary>

**1–b, 2–a, 3–d, 4–c.**

</details>

---

<a id="l29_8"></a>
## 29.8 Le porte che nessuno usa

Ogni porta accesa e non configurata è un invito: chiunque ci colleghi un portatile si ritrova nella VLAN 1, o peggio (L28) può negoziare un trunk. La regola dell'officina per le porte **inutilizzate**:

1. **VLAN 998 PARCHEGGIO**: una VLAN senza rete IP, senza router, **non ammessa** sui trunk. Anche se qualcuno riaccendesse la porta, non arriverebbe da nessuna parte;
2. `switchport mode access`, così non diventa mai un trunk;
3. `shutdown`;
4. una `description` che lo dica.

Vale anche per le porte **riservate** a collegamenti futuri: finché il cavo non c'è, restano parcheggiate e spente.

<a id="t-l29-04"></a>
**Tabella 29.4 · T-L29-04** · la mappa delle porte di `SW1-UFFICIO`

| Porte | Dispositivo | Modo | VLAN | PoE | Stato |
| --- | --- | --- | --- | --- | --- |
| Fa0/1–Fa0/3 | scrivanie: telefono IP + PC (i PC dalla migrazione, L37) | accesso | 10, voce 50 | sì (classe 2) | attive |
| Fa0/4 | riserva | accesso | 998 | — | spenta |
| Fa0/5 | server del gestionale (dalla migrazione, L37) | accesso | 10 | — | attiva |
| Fa0/6 | stampante (dalla migrazione, L37) | accesso | 10 | — | attiva |
| Fa0/7, Fa0/8 | AP1 ufficio, AP3 sala clienti | accesso (provvisorio, L50) | 99 | sì (classe 4) | spente fino a L50 |
| Fa0/9–Fa0/15 | inutilizzate (comprese le porte di prova di L27) | accesso | 998 | — | spente |
| Fa0/16 | NVR | accesso | 60 | — | attiva |
| Fa0/17–Fa0/20 | telecamere del parcheggio | accesso | 60 | sì (classe 3) | attive |
| Fa0/21 | inutilizzata | accesso | 998 | — | spenta |
| Fa0/22 | inutilizzata: il portatile del tecnico, qui da L25, si stacca | accesso | 998 (era 99) | — | spenta |
| Fa0/23 | riservata: trunk verso `SW3-OFFICINA` (L30) | accesso | 998 | — | spenta |
| Fa0/24 | riservata: trunk verso `R1-OFFICINA` (L36) | accesso | 998 | — | spenta |
| Gi0/1 | trunk verso `SW2-MAGAZZINO` | trunk | nativa 999 | — | attiva |
| Gi0/2 | riservata: secondo cavo verso SW2 (L32) | accesso | 998 | — | spenta |

<a id="es-l29-03"></a>
**Esempio svolto · ES-L29-03** · parcheggiare le porte

```
SW1-UFFICIO(config)# vlan 998
SW1-UFFICIO(config-vlan)# name PARCHEGGIO
SW1-UFFICIO(config-vlan)# exit
SW1-UFFICIO(config)# interface range fa0/4 , fa0/9 - 15 , fa0/21 - 24 , gi0/2
SW1-UFFICIO(config-if-range)# description NON USATA
SW1-UFFICIO(config-if-range)# switchport mode access
SW1-UFFICIO(config-if-range)# switchport access vlan 998
SW1-UFFICIO(config-if-range)# shutdown
SW1-UFFICIO(config-if-range)# exit
SW1-UFFICIO(config)# interface fastEthernet 0/23
SW1-UFFICIO(config-if)# description RISERVATA trunk SW3-OFFICINA (L30)
SW1-UFFICIO(config-if)# interface fastEthernet 0/24
SW1-UFFICIO(config-if)# description RISERVATA trunk R1-OFFICINA (L36)
SW1-UFFICIO(config-if)# interface gigabitEthernet 0/2
SW1-UFFICIO(config-if)# description RISERVATA secondo cavo SW2 (L32)
SW1-UFFICIO(config-if)# end
SW1-UFFICIO# copy running-config startup-config
```

In `interface range` si possono elencare più intervalli separati da virgole (con uno spazio prima e dopo la virgola, che alcune versioni di IOS richiedono); `fa` e `gi` sono le abbreviazioni dei nomi interi (L24). Le porte Fa0/23, Fa0/24 e Gi0/2 ricevono dopo una descrizione più precisa, che sostituisce «NON USATA».

**E la porta del portatile?** Fra le porte parcheggiate c'è la Fa0/22, che da L25 era nella VLAN 99: lì il tecnico collegava il suo portatile (`192.168.10.233`) per gestire lo switch. Le prove sono finite, il portatile si stacca, e una presa aperta sulla rete di gestione è proprio quella da non lasciare in giro. Lo switch resta raggiungibile in tre modi:

- dalla **console**, sempre (L24);
- in **SSH**, finché non c'è il router, riaprendo la Fa0/22 solo per il tempo che serve: dalla console, sull'interfaccia, `switchport access vlan 99` e `no shutdown`; alla fine la parcheggi di nuovo;
- in **SSH attraverso il router**, da L36 in poi, senza bisogno di una presa dedicata. Da quali reti sarà permesso entrare lo deciderete in L55.

L'indirizzo `192.168.10.226` non si spegne: la `Vlan99` resta `up` / `up` perché il trunk `Gi0/1` porta la VLAN 99 ([28.5](L28_trunk.md#l28_5)).

> **Errore tipico · Segare il ramo su cui sei seduto.** Se dai i comandi di ES-L29-03 in SSH dal portatile sulla Fa0/22, appena cambi VLAN a quella porta la sessione cade, a metà lavoro e senza aver salvato. Prima di toccare una porta, chiediti se è quella da cui stai passando. Qui si lavora dalla console.

La verifica d'insieme si fa con `show interfaces status`, una riga per porta (estratto):

```
SW1-UFFICIO# show interfaces status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     SCRIVANIA TEL+PC   connected    10         a-full  a-100 10/100BaseTX
Fa0/4     NON USATA          disabled     998          auto   auto 10/100BaseTX
Fa0/5     SERVER GESTIONALE  notconnect   10           auto   auto 10/100BaseTX
Fa0/7     AP1 UFFICIO (L50)  disabled     99           auto   auto 10/100BaseTX
Fa0/16    NVR TELECAMERE     connected    60         a-full  a-100 10/100BaseTX
Fa0/17    TELECAMERA 1       connected    60         a-full  a-100 10/100BaseTX
Gi0/1     Trunk verso SW2-MA connected    trunk      a-full a-1000 10/100/1000BaseTX
…
```

**Status** è `connected` (collegata e attiva), `notconnect` (accesa ma senza nessuno dall'altra parte: il server arriverà con la migrazione) o `disabled` (spenta con `shutdown`). **Vlan** è la VLAN di accesso, oppure `trunk`. La colonna **Name** è la `description`, tagliata quando è troppo lunga: qui succede alla `Gi0/1`. Duplex e velocità li hai studiati in L26.

E `show vlan brief` ora non ha più nessuna porta nella VLAN 1:

```
SW1-UFFICIO# show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
10   UFFICIO                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/5
                                                Fa0/6
20   MAGAZZINO                        active
30   OFFICINA                         active
40   OSPITI                           active
50   VOCE                             active    Fa0/1, Fa0/2, Fa0/3
60   TELECAMERE                       active    Fa0/16, Fa0/17, Fa0/18, Fa0/19
                                                Fa0/20
99   GESTIONE                         active    Fa0/7, Fa0/8
998  PARCHEGGIO                       active    Fa0/4, Fa0/9, Fa0/10, Fa0/11
                                                Fa0/12, Fa0/13, Fa0/14, Fa0/15
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gi0/2
999  NATIVA                           active
1002 fddi-default                     act/unsup
…
```

Nota la Fa0/1–Fa0/3 sia nella 10 sia nella 50 (la voice VLAN), e la Gi0/1 assente (è un trunk). La Fa0/22 è passata dalla VLAN 99 alla 998.

**Il ragionamento in breve:** una porta che non serve non resta mai nella VLAN 1 accesa: VLAN 998, accesso, `shutdown`, descrizione.

> **Errore tipico · Spegnere senza parcheggiare (o il contrario).** Una porta solo spenta, ma nella VLAN 1, basta un `no shutdown` distratto per riaprirla sulla rete. Una porta solo parcheggiata, ma accesa, fa comunque passare chi si collega nella VLAN 998 (dove per fortuna non c'è niente). Servono **entrambe** le cose; la port security di L57 aggiungerà un terzo strato.

<a id="q-l29-06"></a>
**Ferma e prova · Q-L29-06** · *vero o falso*

«La VLAN 998 PARCHEGGIO va aggiunta alle VLAN ammesse sul trunk, così le porte parcheggiate di SW1 e di SW2 stanno nella stessa VLAN.»

<details>
<summary>Riscontro</summary>

**Falso.** La VLAN parcheggio deve restare **isolata**: non ammessa sui trunk, senza rete IP, senza router. Il suo scopo è che una porta parcheggiata, anche se riaccesa per errore, non raggiunga niente.

</details>

---

<a id="l29_9"></a>
## 29.9 Laboratorio: le porte di `SW1-UFFICIO`

<a id="a-l29-01"></a>
**Attività · A-L29-01** · telefono, PC e porte parcheggiate

Parti da `L28_trunk.pkt` e salvalo subito come `L29_bordo_rete.pkt`. Dai i comandi dalla scheda **CLI** degli switch, che è la console.

1. **Pulizia.** Togli `PC-MAG1` e `PC-MAG2` da SW1: il magazzino ora ha il suo switch. Togli anche i due PC della VLAN 30, se hai fatto A-L27-02, e il portatile del tecnico dalla Fa0/22: fra poco quelle porte si parcheggiano.
2. **Le VLAN nuove.** Su SW1 e su SW2 crea 50 VOCE, 60 TELECAMERE, 998 PARCHEGGIO. Sui trunk `Gi0/1` dei due switch aggiungi le VLAN 50 e 60 (con `add`!).
3. **Il telefono.** Fra i dispositivi finali scegli un **IP Phone** (modello 7960). Nella scheda *Physical* trascina l'alimentatore (*power adapter*) nella presa del telefono: il 2960 di Packet Tracer non dà PoE. Collega la porta *Switch* del telefono alla Fa0/1 di SW1 e `PC-UFF1` alla porta *PC* del telefono (sposta il cavo di PC-UFF1 dalla Fa0/1 al telefono).
4. **La porta.** Configura le Fa0/1–Fa0/3 come in ES-L29-01.
5. **Le telecamere, in simulazione.** Al posto dell'NVR e di una telecamera usa due PC come segnaposto, `NVR` sulla Fa0/16 (`192.168.11.70/27`) e `CAM1` sulla Fa0/17 (`192.168.11.71/27`), con le porte configurate come in 29.3.
6. **Il parcheggio.** Configura le porte inutilizzate e riservate come in ES-L29-03.
7. **La verifica.** `show interfaces fastEthernet 0/1 switchport`; `show vlan brief`; `show interfaces status`; `show interfaces trunk` (le VLAN 50 e 60 ci sono?). Ping da `PC-UFF1` a `PC-UFF2` e da `CAM1` a `NVR`. Poi, da SW1, `show ip interface brief` e `ping 192.168.10.227`: la gestione funziona ancora, senza il portatile?
8. **La prova del parcheggio.** Collega alla Fa0/10 un PC con un indirizzo dell'ufficio, `192.168.10.167/27`: che colore ha il collegamento? Poi, per prova, `no shutdown` sulla Fa0/10, aspetta il verde e fai un ping verso `PC-UFF1` (`192.168.10.165`). Infine togli il PC e rispegni la porta.
9. **Salva** gli switch e il file `L29_bordo_rete.pkt`.

<details>
<summary>Che cosa aspettarsi</summary>

3. Senza alimentatore lo schermo del telefono resta spento. Con l'alimentatore il telefono si accende e cerca la configurazione: impara la VLAN voce dallo switch con CDP, ma non riceve un indirizzo, perché nella VLAN 50 non c'è ancora un server DHCP (L43). Non è un errore.
7. `Voice VLAN: 50 (VOCE)` sulla Fa0/1; la Fa0/1 nelle righe della VLAN 10 e della VLAN 50 di `show vlan brief`. In `show interfaces status` le porte parcheggiate sono `disabled` nella VLAN 998. Il trunk ammette ora 10,20,30,40,50,60,99,999. Il ping fra i PC dell'ufficio funziona anche con PC-UFF1 dietro al telefono: il telefono fa da piccolo switch. Il ping fra `CAM1` e `NVR` funziona: stessa VLAN 60, nessun router necessario. La `Vlan99` è ancora `up` / `up` e il ping verso SW2 riesce: la tiene su il trunk.
8. Il collegamento resta **rosso**: la porta è spenta. Dopo `no shutdown` diventa verde, ma il ping fallisce, anche se i due PC sono nella stessa rete IP: la porta è nella VLAN 998, dove non c'è nessuno, e la 998 non passa sul trunk. È la doppia protezione di 29.8.

In Packet Tracer `show interfaces status` può mostrare colonne leggermente diverse; i campi Status e Vlan ci sono.

</details>

<a id="a-l29-02"></a>
**Attività · A-L29-02** · variante senza istruzioni

Nello stesso file `L29_bordo_rete.pkt`, su `SW2-MAGAZZINO` metti in ordine le porte. La Fa0/1 è dell'etichettatrice, la Fa0/2 del PC del magazzino, la Fa0/3 di un futuro telefono con il PC dietro; la Fa0/23 è riservata al trunk verso `SW3-OFFICINA` (L30), la Fa0/24 a `R2-OFFICINA` (L42), la Gi0/2 al secondo cavo verso SW1 (L32). Tutto il resto non serve, compresa la porta di prova Fa0/10 di L28. Scrivi prima la tabella delle porte, poi la configurazione, poi verifica che nessuna porta di accesso sia rimasta nella VLAN 1. Salva: il laboratorio di L30 riparte da qui.

<details>
<summary>Che cosa aspettarsi</summary>

Fa0/1 e Fa0/2 accesso nella VLAN 20; Fa0/3 accesso nella VLAN 20 con `switchport voice vlan 50`; Fa0/4–Fa0/22, Fa0/23, Fa0/24 e Gi0/2 nella VLAN 998, accesso, spente, con le descrizioni giuste per le riservate; Gi0/1 resta il trunk. `PC-MAG3` sulla Fa0/2 fa la parte del PC del magazzino; togli `PC-UFF3` dalla Fa0/10. In `show vlan brief` la riga della VLAN 1 è vuota; la VLAN 20 elenca Fa0/1–Fa0/3, la 50 la Fa0/3.

Se hai lasciato le Fa0/4–Fa0/8 nella VLAN 20, come in L28, chiediti: c'è un dispositivo? Se no, vanno parcheggiate.

</details>

<a id="ct-l29-01"></a>
**Caso tuo · CT-L29-01** · lo studio dentistico (caso inventato)

Lo Studio Dentistico Fabbri compra uno switch PoE+ a 24 porte con un budget di **240 W**. Da collegare: 4 PC con telefono IP dietro (telefoni di classe 2), 2 PC senza telefono, una stampante, un NAS per le radiografie, un access point autonomo con due SSID (personale nella VLAN 10, sala d'attesa nella VLAN 40), 3 telecamere di classe 3, il router. Le VLAN: 10 STUDIO, 40 OSPITI, 50 VOCE, 60 CAMERE, 90 GESTIONE, 998 PARCHEGGIO, 999 NATIVA.

1. Scrivi la mappa delle porte (dispositivo, modo, VLAN, PoE).
2. Calcola il budget PoE, sapendo che l'access point è di classe 4.
3. Scrivi la configurazione della porta del telefono e di quella dell'access point.

<details>
<summary>Soluzione</summary>

1. Una mappa possibile: Fa0/1–4 PC + telefono (accesso 10, voce 50, PoE); Fa0/5–6 PC (accesso 10); Fa0/7 stampante (accesso 10); Fa0/8 NAS (accesso 10, oppure in una VLAN server se lo studio la vuole); Fa0/9 access point (**trunk** con 10, 40 e 90, PoE); Fa0/10–12 telecamere (accesso 60, PoE); Fa0/24 router (trunk, come vedrai in L36); tutte le altre nella 998, spente.
2. 4 × 7,0 + 1 × 30,0 + 3 × 15,4 = 28,0 + 30,0 + 46,2 = **104,2 W**; restano 240 − 104,2 = **135,8 W**.
3. Telefono: `switchport mode access`, `switchport access vlan 10`, `switchport voice vlan 50` (e `power inline auto`, che è il predefinito). Access point autonomo: `switchport mode trunk`, `switchport trunk allowed vlan 10,40,90,999`, `switchport trunk native vlan 999` (se l'AP etichetta anche la sua gestione nella VLAN 90; se la manda senza etichetta, la nativa sarà la 90, concordata con l'AP), `switchport nonegotiate`.

Una buona risposta non lascia porte nella VLAN 1, mette il NAS e le telecamere su porte di accesso e motiva il trunk dell'AP con i due SSID.

</details>

---

<a id="l29_10"></a>
## 29.10 Spiegalo con parole tue

<a id="e-l29-01"></a>
**Spiegalo con parole tue · E-L29-01** · *risposta aperta*

Rispondi a Marta in 5–7 righe: «Lo switch è anche una ciabatta? E se ci attacco il portatile, lo brucio?». Usa le parole PoE, classe e budget.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che il **PoE** porta energia sullo stesso cavo dei dati, a telefoni, telecamere e access point;
- spiega che lo switch prima **verifica** che il dispositivo sia fatto per il PoE, poi ne legge la **classe**;
- spiega il **budget**: lo switch ha un totale di energia da distribuire e tiene il conto.

**Esempio:** «In un certo senso sì: lo switch dà corrente ai telefoni, alle telecamere e agli access point attraverso lo stesso cavo dei dati. Ma prima di farlo "bussa" con una tensione bassissima: se dall'altra parte c'è un portatile, che non risponde nel modo giusto, non gli manda niente. Se c'è una telecamera, lei dice di che classe è, cioè quanta energia le serve, e lo switch gliela riserva. In tutto lo switch ha un budget di energia, come un contatore: noi ne usiamo meno della metà.»

</details>

---

<a id="l29_r2"></a>
## Riepilogo

- Al bordo della rete ogni dispositivo ha la sua **scheda porta** (T-L29-01). PC, stampanti, appliance di una sola VLAN: **accesso**. IoT: accesso in una **VLAN sua** (all'officina 60 TELECAMERE).
- **Voice VLAN**: `switchport access vlan 10` + `switchport voice vlan 50`. PC senza etichetta (VLAN 10), telefono con etichetta 802.1Q (VLAN 50, PCP 5); il telefono impara la VLAN con CDP o LLDP-MED. È ancora una porta di accesso, elencata in `show vlan brief` in entrambe le VLAN.
- **PoE**: PSE (switch o iniettore) e PD; rilevamento, classificazione, accensione. **802.3af** 15,4/12,95 W; **802.3at** (PoE+) 30/25,5 W; **802.3bt** tipo 3 60/51 W e tipo 4 90/71,3 W. Classi 0–8 (2 = 7,0 W, 3 = 15,4 W, 4 = 30 W riservati). Il **budget** si calcola sulla potenza riservata per classe. 100 m come sempre.
- Comandi PoE: `power inline auto` (predefinito), `auto max` in milliwatt, `static`, `never`. Verifica: `show power inline` (budget, Admin/Oper, Power, Device, Class).
- **AP**: con controller → di solito accesso nella VLAN degli AP; autonomi, FlexConnect e cloud → trunk con le VLAN degli SSID (L50). **Hypervisor** → trunk, spesso in LACP (L32, L60). **Appliance** → accesso o trunk secondo il ruolo.
- **Porte inutilizzate**: VLAN 998 (non ammessa sui trunk), `switchport mode access`, `shutdown`, `description`. Verifica con `show interfaces status`. All'officina anche la Fa0/22 del portatile del tecnico: la gestione resta raggiungibile dalla console e, da L36, in SSH attraverso il router.

---

<a id="l29_v"></a>
## 29.11 Verifica della lezione

Dodici domande; le ultime quattro ripassano L27, L28, L09 e L17. Annota la sicurezza, poi controlla nel paragrafo 29.12.

<a id="v-l29-01"></a>
### V-L29-01 · scelta singola

Una porta ha `switchport access vlan 10` e `switchport voice vlan 50`. Quali frame la attraversano con l'etichetta 802.1Q?

- **A.** Quelli del PC e quelli del telefono.
- **B.** Nessuno: è una porta di accesso.
- **C.** Solo quelli del PC, nella VLAN 10.
- **D.** Solo quelli del telefono, nella VLAN 50.

<a id="v-l29-02"></a>
### V-L29-02 · scelta singola

Un access point ha bisogno di 25 W al dispositivo. Quale norma deve supportare, come minimo, la porta dello switch?

- **A.** IEEE 802.3af
- **B.** IEEE 802.3at
- **C.** IEEE 802.3bt tipo 4
- **D.** IEEE 802.1Q

<a id="v-l29-03"></a>
### V-L29-03 · calcolo

Uno switch ha un budget PoE di 240 W. Vuoi collegare 10 telefoni di classe 2 e 8 access point di classe 4. Basta il budget? Se no, quanti access point al massimo puoi alimentare dopo i telefoni?

<a id="v-l29-04"></a>
### V-L29-04 · lettura di un output

```
Interface Admin  Oper       Power   Device              Class Max
--------- ------ ---------- ------- ------------------- ----- ----
Gi1/0/7   auto   on         30.0    Ieee PD             4     30.0
Gi1/0/8   auto   off        0.0     n/a                 n/a   30.0
Gi1/0/17  static on         30.0    Ieee PD             3     30.0
Gi1/0/18  off    off        0.0     n/a                 n/a   30.0
```

Quale porta **non** darà energia nemmeno se ci colleghi un dispositivo PoE funzionante, per come è impostato il suo PoE?

- **A.** Gi1/0/7
- **B.** Gi1/0/8
- **C.** Gi1/0/17
- **D.** Gi1/0/18

<a id="v-l29-05"></a>
### V-L29-05 · trova l'errore

Per le porte inutilizzate, un collega scrive:

```
SW1-UFFICIO(config)# interface range fastEthernet 0/9 - 15
SW1-UFFICIO(config-if-range)# description NON USATA
SW1-UFFICIO(config-if-range)# shutdown
```

Che cosa manca, rispetto alla regola dell'officina, e perché conta?

<a id="v-l29-06"></a>
### V-L29-06 · vero o falso, con motivazione

«Una porta con la voice VLAN è un trunk con due VLAN ammesse.»

<a id="v-l29-07"></a>
### V-L29-07 · scelta multipla

Quali dispositivi si collegano **di solito** a una porta trunk? Seleziona tutte le risposte corrette.

- **A.** Un host di virtualizzazione con VM in tre VLAN.
- **B.** Una stampante di rete.
- **C.** Un access point autonomo con due SSID su due VLAN.
- **D.** Una telecamera IP.
- **E.** Un access point lightweight in modalità locale con un controller.

<a id="v-l29-08"></a>
### V-L29-08 · riordino

Metti in ordine ciò che succede quando colleghi una telecamera PoE a una porta in `power inline auto`.

- **A.** Lo switch alimenta la porta con la tensione di lavoro.
- **B.** La telecamera dichiara la sua classe.
- **C.** Lo switch verifica che nel budget ci sia la potenza della classe.
- **D.** Lo switch applica una tensione bassa e rileva la firma di un PD.

<a id="v-l29-09"></a>
### V-L29-09 · ripasso L27 · scelta singola

Una porta mai configurata, accesa, in quale VLAN si trova?

- **A.** Nella VLAN 1.
- **B.** Nella VLAN 998.
- **C.** In nessuna, finché non la configuri.
- **D.** Nella VLAN nativa del trunk, la 999.

<a id="v-l29-10"></a>
### V-L29-10 · ripasso L28 · scelta singola

Il trunk `Gi0/1` di SW1 ammette 10,20,30,40,99,999. Per far passare voce e telecamere, quale comando è corretto?

- **A.** `switchport trunk allowed vlan 50,60`
- **B.** `switchport trunk native vlan 50`
- **C.** `switchport voice vlan 50`
- **D.** `switchport trunk allowed vlan add 50,60`

<a id="v-l29-11"></a>
### V-L29-11 · ripasso L09 · scelta singola

Una telecamera del parcheggio dista 115 m di cavo dallo switch. Che cosa fai?

- **A.** Niente: con il PoE il limite dei 100 m non vale.
- **B.** Usi un cavo Cat6 al posto del Cat5e: arriva a 150 m.
- **C.** Metti a metà strada un apparato che rigeneri il segnale e porti il PoE (per esempio un piccolo switch PoE alimentato), oppure usi la fibra fino a un punto vicino.
- **D.** Imposti `power inline static` per dare più potenza.

<a id="v-l29-12"></a>
### V-L29-12 · ripasso L17 · calcolo

La VLAN 60 TELECAMERE ha la rete `192.168.11.64/27`. Quanti host ammette? Il blocco di indirizzi fissi `192.168.11.70`–`.80` ci sta? Qual è il broadcast?

---

<a id="l29_s"></a>
## 29.12 Soluzioni ragionate

<a id="s-v-l29-01"></a>
### Soluzione V-L29-01

**Risposta corretta: D.**

- **A.** Il PC non sa nulla di VLAN: manda frame senza etichetta.
- **B.** È una porta di accesso, ma la voice VLAN è proprio l'eccezione con l'etichetta.
- **C.** È il contrario: i dati del PC viaggiano senza etichetta.
- **D.** Corretta: il telefono etichetta i suoi frame con la VLAN 50.

Rileggi [29.4](#l29_4).

<a id="s-v-l29-02"></a>
### Soluzione V-L29-02

**Risposta corretta: B.**

- **A.** La 802.3af garantisce al massimo 12,95 W al dispositivo.
- **B.** Corretta: la 802.3at (PoE+) garantisce 25,5 W al dispositivo.
- **C.** Funzionerebbe, ma è molto più del minimo necessario.
- **D.** La 802.1Q è la norma delle etichette di VLAN, non del PoE.

Rileggi [29.5](#l29_5).

<a id="s-v-l29-03"></a>
### Soluzione V-L29-03

Telefoni: 10 × 7,0 = 70 W. Access point: 8 × 30 = 240 W. Totale **310 W**: **non basta** (240 W). Dopo i telefoni restano 240 − 70 = 170 W; 170 / 30 = 5,67, quindi **5 access point** (150 W), con 20 W che avanzano. Per tutti e otto serve un alimentatore più grande, un secondo switch o iniettori. Rileggi [29.5](#l29_5).

<a id="s-v-l29-04"></a>
### Soluzione V-L29-04

**Risposta corretta: D.**

- **A.** Gi1/0/7 sta già alimentando un dispositivo di classe 4.
- **B.** Gi1/0/8 è in `auto`: il rilevamento è attivo. È `off` di solito perché non c'è un PD collegato, ma può dipendere anche da una porta in `shutdown`, dal cavo o dal dispositivo. Tolti questi ostacoli, alimenterà un PD.
- **C.** Gi1/0/17 è in `static`: ha la potenza massima riservata in anticipo, 30 W anche se il dispositivo è di classe 3, e sta alimentando.
- **D.** Corretta: Admin `off` vuol dire `power inline never`. Nessun rilevamento, nessuna energia.

Rileggi CG-L29-01 in [29.5](#l29_5).

<a id="s-v-l29-05"></a>
### Soluzione V-L29-05

Mancano `switchport mode access` e `switchport access vlan 998`. Le porte sono spente, ma restano nella **VLAN 1** e nel modo predefinito: basta un `no shutdown` distratto per riaprirle sulla VLAN 1, e in modo dinamico potrebbero perfino negoziare un trunk (L28). La regola vuole entrambe le protezioni: parcheggio **e** spegnimento. Rileggi [29.8](#l29_8).

<a id="s-v-l29-06"></a>
### Soluzione V-L29-06

**Falso.** Resta una porta di **accesso** (`Operational Mode: static access`) e non compare in `show interfaces trunk`. Ha una VLAN di accesso senza etichetta per il PC e una VLAN voce con l'etichetta per il telefono: è un caso particolare della porta di accesso, non un trunk. Rileggi [29.4](#l29_4).

<a id="s-v-l29-07"></a>
### Soluzione V-L29-07

**Risposte corrette: A, C.**

- **A.** Corretta: lo switch virtuale deve distinguere le VLAN delle VM.
- **B.** La stampante sta in una VLAN: accesso.
- **C.** Corretta: due SSID su due VLAN, che l'AP consegna da sé.
- **D.** La telecamera sta in una VLAN: accesso (con PoE).
- **E.** Con il controller in modalità locale tutto passa nel tunnel: di solito basta l'accesso.

Rileggi [29.6](#l29_6) e [29.7](#l29_7).

<a id="s-v-l29-08"></a>
### Soluzione V-L29-08

**Ordine corretto: D, B, C, A.**

Prima il rilevamento con una tensione innocua, poi la classe dichiarata dalla telecamera, poi il controllo del budget, infine l'alimentazione vera. Rileggi [29.5](#l29_5).

<a id="s-v-l29-09"></a>
### Soluzione V-L29-09

**Risposta corretta: A.**

- **A.** Corretta: tutte le porte nascono nella VLAN 1.
- **B.** La 998 è una scelta dell'officina: una porta ci va solo se la configuri.
- **C.** Una porta di switch è sempre in una VLAN.
- **D.** La nativa riguarda i trunk, non le porte di accesso.

Rileggi [27.3 in L27](L27_vlan.md#l27_3).

<a id="s-v-l29-10"></a>
### Soluzione V-L29-10

**Risposta corretta: D.**

- **A.** Sostituisce l'elenco: resterebbero solo 50 e 60.
- **B.** Cambierebbe la VLAN nativa, con un mismatch verso SW2.
- **C.** È un comando per le porte dei telefoni, non per i trunk.
- **D.** Corretta: le aggiunge alle VLAN già ammesse.

Rileggi [28.5 in L28](L28_trunk.md#l28_5).

<a id="s-v-l29-11"></a>
### Soluzione V-L29-11

**Risposta corretta: C.**

- **A.** Il PoE viaggia sullo stesso cavo e rispetta lo stesso limite di 100 m.
- **B.** Anche il Cat6 è garantito fino a 100 m per 1000BASE-T.
- **C.** Corretta: oltre i 100 m serve un apparato intermedio (che a sua volta deve essere alimentato o ricevere PoE) o un tratto in fibra (L10), che però il PoE non lo porta.
- **D.** La potenza non allunga il cavo; e il problema è anche dei dati, non solo dell'energia.

Rileggi [9.3 in L09](L09_rame.md#l09_3).

<a id="s-v-l29-12"></a>
### Soluzione V-L29-12

Un `/27` lascia 5 bit per gli host: 2^5 − 2 = **30 host**, da `192.168.11.65` (il gateway) a `192.168.11.94`. Il blocco `.70`–`.80` (11 indirizzi) ci sta tutto. Il broadcast è **`192.168.11.95`**. Rileggi [17.4 in L17](L17_subnetting_3.md#l17_4).

---

<a id="l29_k"></a>
## 29.13 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L29-01 | Comandi di una porta per telefono + PC? | `switchport mode access`, `switchport access vlan 10`, `switchport voice vlan 50` |
| K-L29-02 | Sulla porta con voice VLAN, chi usa l'etichetta? | Il telefono (VLAN voce, con priorità PCP); il PC no |
| K-L29-03 | Come impara il telefono la VLAN voce? | Con CDP (Cisco) o LLDP-MED |
| K-L29-04 | PSE e PD? | Chi dà l'energia (switch, iniettore) e chi la riceve (telefono, telecamera, AP) |
| K-L29-05 | Potenze di 802.3af, 802.3at, 802.3bt? | 15,4/12,95 W; 30/25,5 W; tipo 3 60/51 W, tipo 4 90/71,3 W (PSE/PD) |
| K-L29-06 | Quanto riserva lo switch per le classi 2, 3 e 4? | 7,0 W; 15,4 W; 30 W |
| K-L29-07 | Comandi PoE da conoscere? | `power inline auto` (predefinito), `auto max` (mW), `static`, `never`; `show power inline` |
| K-L29-08 | AP con controller e AP autonomo: che porta? | Con controller di solito accesso; autonomo (o cloud, FlexConnect) trunk |
| K-L29-09 | Porta verso un hypervisor con VM in più VLAN? | Trunk, spesso due porte in LACP |
| K-L29-10 | Regola per le porte inutilizzate? | VLAN parcheggio (998) non ammessa sui trunk, `switchport mode access`, `shutdown`, `description` |

---

<a id="l29_f"></a>
## Fonti della lezione

- IEEE Std 802.3-2022, clausola 33 (PoE su due coppie, ex 802.3af e 802.3at) e clausola 145 (PoE su quattro coppie, ex 802.3bt): tipi, classi, potenze al PSE e al PD, rilevamento e classificazione.
- Ethernet Alliance, *Overview of 802.3bt — Power over Ethernet Standard* (2018): classi 1–8 con le potenze al PSE e al PD; Cisco, documento 215636: anche la classe 0.
- Cisco, *Interface and Hardware Components Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* (PoE, `power inline`, `show power inline`) e nota tecnica *Troubleshoot Power over Ethernet on Catalyst 9000 Switches* (documento 215636, 5/9/2024).
- Cisco, *VLAN Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*: voice VLAN e CDP; *Interface and Hardware Components Configuration Guide*, stessa versione: LLDP-MED per i telefoni.
- Cisco, *Cisco Catalyst 9800 Series Configuration Best Practices* (4/9/2026) e *Cisco Wireless Controller Configuration Guide, Release 8.5*, FlexConnect (modalità locale, FlexConnect, collegamento degli AP allo switch).
- Cisco, *Verify Differences Between PoE 802.3at and 802.3bt on Catalyst 9300*: potenza iniziale e massima della classe 4. <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9300-series-switches/220318-verify-differences-between-poe-802-3at-8.html>.
- Cisco, *Cisco Access Point Power Requirements Quick Reference*: alimentazione richiesta dagli access point. <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9100-access-points/215467-cisco-access-point-power-requirements-qu.html>.
- Cisco Networking Academy, Packet Tracer: IP Phone 7960 con alimentatore, assenza di PoE sul 2960-24TT.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 2.2.a–e.

Il budget di 370 W è un valore d'esempio per uno switch PoE+ a 24 porte: va letto nella scheda tecnica del modello. Il significato della colonna *Power* di `show power inline` (potenza riservata o negoziata) e le classi dei dispositivi reali variano con modelli e versioni. Lo Studio Dentistico Fabbri di CT-L29-01 è un caso inventato.

---

[← Lezione 28 · Trunk 802.1Q](L28_trunk.md) · [Indice](../README.md#indice) · [Lezione 30 · Perché servono STP e la root →](L30_stp.md)
