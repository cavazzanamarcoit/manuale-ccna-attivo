<a id="l50"></a>
# Lezione 50 · Architetture wireless

*Parte VII · Senza fili*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratorio compreso. La pausa naturale è dopo il paragrafo 50.4. |
| **Ti serve** | Quaderno e Packet Tracer. |
| **Prima di questa lezione** | [L27 VLAN e porte di accesso](L27_vlan.md#l27), [L28 Trunk 802.1Q](L28_trunk.md#l28), [L29 Collegare il bordo della rete](L29_bordo_rete.md#l29) (porte per gli AP, PoE) e [L49 Onde radio e Wi-Fi](L49_wifi_radio.md) (SSID, BSS, ESS, canali). |
| **Esame CCNA v2.0** | 2.2.b: configurare le porte dello switch verso gli access point, autonomi (*standalone*) e gestiti da un controller. La configurazione del controller non è un obiettivo esplicito della v2.0: la vediamo come base, perché fa capire tutto il resto. |

**Alla fine di questa lezione saprai:**

1. distinguere **AP autonomi**, **AP leggeri con controller (WLC)** e **AP gestiti dal cloud**, con vantaggi e limiti;
2. spiegare che cos'è il tunnel **CAPWAP**, quali porte usa (UDP **5246** e **5247**) e come un AP trova il suo controller;
3. descrivere la modalità **FlexConnect** e le altre **modalità** degli AP Cisco;
4. decidere se la porta dello switch verso un AP dev'essere di **accesso** o **trunk**, e configurarla;
5. creare in Packet Tracer una **WLAN** su un controller e associarle una VLAN.

---

<a id="l50_1"></a>
## 50.1 Il problema di oggi: Wi-Fi per i clienti

Il sopralluogo di L49 ha deciso **dove** vanno gli access point: AP1 in ufficio, AP2 in magazzino, AP3 in sala clienti, con il loro piano di canali. Ora Marta pone le domande che contano per lei.

> «Voglio il Wi-Fi per i clienti in sala d'attesa, ma non devono vedere il gestionale, né i nostri PC. I dipendenti invece devono lavorare come con il cavo. E quando cambio la password dei clienti, ogni mese, non voglio chiamare qualcuno che passi su tre apparecchi.»

Due reti senza fili, quindi: `Rossi-Staff` per i dipendenti e `Rossi-Clienti` per i clienti, nella **VLAN 40 OSPITI** (`192.168.10.0/25`) che hai preparato nel piano di indirizzi. Tre AP che le trasmettono tutte e due. E un modo per gestire tutto **da un punto solo**.

Il tecnico ti mette davanti tre strade, e chiede a te di spiegarle a Marta.

<a id="l50_p"></a>
### Prova a indovinare

<a id="p-l50-01"></a>
**Prova a indovinare · P-L50-01** · *previsione*

AP3 trasmette due SSID: `Rossi-Staff` (VLAN 10) e `Rossi-Clienti` (VLAN 40). Fra AP3 e lo switch c'è **un solo cavo**. Come fanno i due traffici a restare separati?

- **A.** Non possono: servono due cavi, uno per SSID.
- **B.** Viaggiano con un'etichetta che dice la VLAN, oppure chiusi in un tunnel verso un controller.
- **C.** Basta che le due reti abbiano password diverse.
- **D.** Lo switch li separa guardando gli indirizzi MAC dei client.

<a id="p-l50-02"></a>
**Prova a indovinare · P-L50-02** · *previsione*

Con un controller, un cliente in sala d'attesa apre un sito. Dove «esce» il suo traffico sulla rete cablata, cioè dove viene messo nella VLAN 40?

- **A.** Sul controller, dopo aver viaggiato in un tunnel da AP3.
- **B.** Sulla porta dello switch a cui è collegato AP3.
- **C.** Direttamente su Internet, senza passare dalla rete dell'officina.
- **D.** Sul router, senza passare né dallo switch né dal controller.

Le risposte arriveranno nei paragrafi 50.2 e 50.3.

<a id="l50_r"></a>
### Cosa ti serve già sapere

<a id="r-l50-01"></a>
**Controllo lampo · R-L50-01**

Che differenza c'è fra una porta di **accesso** e una porta **trunk**? Che cos'è la **VLAN nativa**?

<details>
<summary>Riscontro</summary>

Una porta di accesso appartiene a **una** VLAN e manda i frame **senza etichetta**. Un trunk porta **più** VLAN sullo stesso cavo, aggiungendo a ogni frame l'etichetta **802.1Q** con il numero della VLAN; i frame della VLAN **nativa** viaggiano senza etichetta. Rileggi [27.2 in L27](L27_vlan.md#l27_2) e [28.4 in L28](L28_trunk.md#l28_4).

</details>

<a id="r-l50-02"></a>
**Controllo lampo · R-L50-02**

Che cos'è un **ESS**, e che cosa collega fra loro gli AP che lo formano?

<details>
<summary>Riscontro</summary>

Più AP che trasmettono **lo stesso SSID**, così che il client possa passare dall'uno all'altro (roaming). Li collega la **rete cablata**, il sistema di distribuzione: switch e cavi. Rileggi [49.6 in L49](L49_wifi_radio.md#l49_6).

</details>

<a id="r-l50-03"></a>
**Controllo lampo · R-L50-03**

Da dove prende la corrente un access point appeso al soffitto, lontano dalle prese?

<details>
<summary>Riscontro</summary>

Dal **cavo di rete**, con il **PoE** (*Power over Ethernet*): la porta dello switch gli fornisce l'alimentazione. Rileggi [29.5 in L29](L29_bordo_rete.md#l29_5).

</details>

---

<a id="l50_2"></a>
## 50.2 Prima strada: access point autonomi

Un **AP autonomo** (*autonomous* o *standalone*) fa tutto da solo, come quello dentro la scatoletta: ha la sua configurazione (SSID, sicurezza, canale, potenza), il suo indirizzo di gestione, la sua interfaccia web o la sua riga di comando. Con tre AP autonomi, il tecnico configura tre apparecchi, uno per uno.

Come arrivano i client nella VLAN giusta? Dentro l'AP c'è una tabella: **SSID → VLAN**. `Rossi-Staff` va nella VLAN 10, `Rossi-Clienti` nella VLAN 40. L'AP fa da **ponte** (*bridge*) fra il Wi-Fi e il cavo: prende il frame del client e lo manda sul cavo **con l'etichetta** della VLAN del suo SSID. La porta dello switch deve quindi essere un **trunk**.

Ecco la risposta a **P-L50-01**: è la **B**. Sul cavo, i frame dei due SSID viaggiano con l'etichetta **802.1Q** della loro VLAN (o, come vedrai fra poco, chiusi in un tunnel verso il controller): è lo stesso trunk di L28. Due cavi (**A**) non servono. La password (**C**) protegge l'accesso al Wi-Fi, ma non dice nulla sul cavo. E lo switch non separa per MAC (**D**): per lui conta la VLAN.

Per l'AP1, in versione autonoma, la porta di `SW1-UFFICIO` sarebbe così (in Packet Tracer le porte si chiamano FastEthernet; sullo switch vero dell'officina sono Gigabit, e conviene che lo siano: un AP moderno supera i 100 Mbit/s):

```
SW1-UFFICIO(config)# interface fastEthernet0/7
SW1-UFFICIO(config-if)# description AP1 UFFICIO (autonomo)
SW1-UFFICIO(config-if)# switchport mode trunk
SW1-UFFICIO(config-if)# switchport trunk native vlan 99
SW1-UFFICIO(config-if)# switchport trunk allowed vlan 10,40,99
SW1-UFFICIO(config-if)# spanning-tree portfast trunk
```

- La **VLAN nativa è la 99**, quella di gestione: l'AP manda **senza etichetta** il proprio traffico di gestione (il suo indirizzo `192.168.10.229`), e lo switch lo mette nella VLAN 99. Sui trunk **fra switch** la nativa resta la 999 senza host (L28): qui il trunk va verso un apparato che ha bisogno di una nativa vera.
- Solo le VLAN che servono: **10, 40, 99**. La VLAN 30 dei meccanici, per esempio, non c'è.
- **PortFast** anche sul trunk (L31): dall'altra parte c'è un AP, non uno switch che potrebbe creare un anello, e non serve aspettare.

Se un AP autonomo trasmettesse **un solo** SSID, basterebbe una porta di **accesso** nella VLAN di quell'SSID, con la gestione nella stessa VLAN. È raro in un'azienda, comune in casa.

**Quando vanno bene gli AP autonomi?** Con uno o due AP, o in un posto isolato. Con tre già si sente la fatica: cambiare la password dei clienti vuol dire farlo tre volte, identica; scegliere i canali è un lavoro a mano; e il roaming fra AP che non si parlano è più lento. Con trenta AP diventa impossibile.

> **Sotto il cofano · Altri ruoli di un AP autonomo.** Molti AP autonomi possono lavorare anche come **ripetitore** (riceve il Wi-Fi e lo ritrasmette, dimezzando però il tempo d'aria disponibile), come **bridge** fra due edifici (un collegamento radio punto-punto al posto del cavo) o come **workgroup bridge** (si comporta da client e porta nella rete cablata un dispositivo che ha solo la porta Ethernet).

<a id="q-l50-01"></a>
**Ferma e prova · Q-L50-01** · *trova l'errore*

Un AP autonomo trasmette due SSID, mappati sulle VLAN 10 e 40; gestione nella VLAN 99. La porta è configurata così:

```
interface fastEthernet0/22
 switchport mode access
 switchport access vlan 99
```

I client di entrambi gli SSID si associano, ma nessuno riceve un indirizzo IP. Perché?

- **A.** Manca PortFast.
- **B.** Manca il PoE.
- **C.** La VLAN 99 non può essere usata per la gestione.
- **D.** La porta è di accesso: i frame etichettati 10 e 40 dell'AP non vengono accettati.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Senza PortFast la porta impiega più tempo ad attivarsi, ma poi funziona.
- **B.** Senza PoE l'AP non si accenderebbe affatto, e i client non si assocerebbero.
- **C.** La VLAN 99 va benissimo per la gestione.
- **D.** Corretta: l'AP manda i frame dei client **etichettati** con le VLAN 10 e 40; una porta di accesso li scarta. Il DHCP non riceve le richieste: i client restano senza indirizzo (o con un `169.254`). Serve un trunk con nativa 99 e VLAN 10, 40, 99.

</details>

---

<a id="l50_3"></a>
## 50.3 Seconda strada: AP leggeri e controller

Nella seconda strada il «cervello» si sposta in un apparato centrale, il **controller wireless** (**WLC**, *Wireless LAN Controller*), già incontrato in L08. Gli AP diventano **leggeri** (*lightweight*): sanno fare la parte radio, ma la configurazione e le decisioni le prendono dal controller. Si dice che le funzioni del Wi-Fi sono **divise** fra i due (*split-MAC*).

<a id="t-l50-01"></a>
**Tabella 50.1 · T-L50-01** · chi fa che cosa, con il controller

| Sull'AP leggero (le cose da fare subito) | Sul controller (le cose da decidere) |
| --- | --- |
| trasmettere e ricevere le onde radio | configurazione di tutti gli AP (SSID, sicurezza, VLAN) |
| mandare i *beacon* (gli annunci periodici degli SSID) e rispondere ai client che cercano reti | autenticazione e associazione dei client |
| conferme (ACK) e ritrasmissioni (L49) | roaming fra AP |
| cifrare e decifrare i frame radio | scelta automatica di canali e potenze (RRM) |
| | mettere il traffico dei client nella VLAN giusta |

### Il tunnel CAPWAP

AP leggero e controller parlano con il protocollo **CAPWAP** (*Control And Provisioning of Wireless Access Points*), uno standard IETF (RFC 5415). CAPWAP viaggia su **UDP** (L22) e apre due canali:

- **controllo**: porta UDP **5246**. Configurazione, comandi, stato. Dopo i primi messaggi di ricerca del controller, è sempre **cifrato** (con DTLS, una versione di TLS adatta a UDP);
- **dati**: porta UDP **5247**. I frame dei client, chiusi dentro pacchetti CAPWAP. La cifratura di questo canale è facoltativa.

Che cosa vuol dire «tunnel»? Il frame del cliente in sala d'attesa arriva ad AP3 via radio; AP3 lo mette **dentro** un pacchetto IP con il proprio indirizzo come mittente e quello del controller come destinazione, e lo spedisce. Il pacchetto attraversa la rete come qualsiasi altro, anche passando per router. Il controller lo apre, guarda da quale WLAN viene, e mette il frame del cliente nella **VLAN 40**. È come una busta chiusa dentro un'altra busta (L07): chi la trasporta guarda solo l'indirizzo esterno.

Ecco la risposta a **P-L50-02**: è la **A**. Con gli AP in modalità normale, tutto il traffico dei client viaggia nel tunnel fino al **controller**, che lo consegna alla VLAN giusta. Non esce sulla porta dello switch dell'AP (**B**): lì passa solo il tunnel. Non va direttamente su Internet (**C**), né salta switch e controller per arrivare al router (**D**): dopo il controller, il traffico della VLAN 40 va al suo gateway come sempre.

<a id="f-l50-01"></a>
**Figura 50.1**

![Un telefono in sala clienti manda dati ad AP3. AP3 li chiude in un pacchetto CAPWAP indirizzato al controller, che viaggia nella VLAN di gestione. Il controller apre il pacchetto e consegna il frame alla VLAN 40, sul trunk verso lo switch e il router.](../figure/L50/F-L50-01.svg)

Il tunnel CAPWAP: il frame del client viaggia chiuso dentro un pacchetto UDP da AP3 al controller, che lo mette nella VLAN 40.

### Come un AP trova il suo controller

Un AP leggero appena acceso non sa niente. Prima ottiene un indirizzo IP (in DHCP, o scritto dal tecnico), poi cerca un controller in uno di questi modi:

1. manda un messaggio di ricerca in **broadcast** nella sua rete locale: funziona se il controller è nella **stessa VLAN**;
2. legge l'indirizzo del controller in un'**opzione DHCP** (la **43**) ricevuta insieme al proprio indirizzo;
3. chiede al **DNS** il nome `CISCO-CAPWAP-CONTROLLER` nel proprio dominio;
4. usa un controller che ricorda da una volta precedente, o scritto a mano dal tecnico.

Poi si **unisce** (*join*) al controller, scarica configurazione ed eventuale aggiornamento del software, e comincia a trasmettere gli SSID.

> **Sotto il cofano · L'opzione 43 sul router.** Se gli AP prendessero l'indirizzo dal DHCP di `R1-OFFICINA` (L43), si potrebbe aggiungere al pool la riga `option 43 hex f104.c0a8.0ae8`. Si legge così: `f1` è il tipo (elenco di controller), `04` la lunghezza (4 byte, un indirizzo IPv4), e `c0a8.0ae8` è `192.168.10.232` in esadecimale (c0 = 192, a8 = 168, 0a = 10, e8 = 232; L05). Con due controller la lunghezza diventa `08` e seguono due indirizzi.

<a id="q-l50-02"></a>
**Ferma e prova · Q-L50-02** · *scelta multipla (più risposte giuste)*

Quali affermazioni su CAPWAP sono corrette? Seleziona tutte le risposte corrette.

- **A.** Usa la porta UDP 5246 per il controllo e la 5247 per i dati.
- **B.** Usa TCP, perché la configurazione degli AP deve arrivare intera.
- **C.** Il canale di controllo è cifrato.
- **D.** Funziona solo se AP e controller sono nella stessa VLAN.
- **E.** Porta i frame dei client dall'AP al controller, chiusi in pacchetti IP.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta.
- **B.** CAPWAP usa **UDP**; l'affidabilità dei messaggi di controllo la gestisce il protocollo stesso.
- **C.** Corretta: il controllo viaggia con DTLS.
- **D.** CAPWAP viaggia su IP e attraversa i router: il controller può stare in un'altra rete, perfino in un'altra città. La stessa VLAN serve solo per la ricerca in broadcast.
- **E.** Corretta.

</details>

---

<a id="l50_4"></a>
## 50.4 FlexConnect e il controller nel cloud

### FlexConnect: quando il controller è lontano

Immagina che un giorno Marta voglia un AP anche in carrozzeria, la seconda sede (L37), con il controller in officina. Con la modalità normale, ogni frame di un dipendente della carrozzeria farebbe il viaggio fino all'officina nel tunnel e poi tornerebbe indietro per raggiungere la stampante della carrozzeria, a due metri dall'AP. E se il collegamento fra le sedi si interrompesse, il Wi-Fi della carrozzeria si fermerebbe.

La modalità **FlexConnect** risolve i due problemi. Il controllo resta al controller, nel tunnel CAPWAP; ma i **dati** dei client possono **uscire direttamente dall'AP** sulla rete locale (*local switching*), nella VLAN giusta, con l'etichetta 802.1Q. Se il collegamento con il controller cade, i client già collegati continuano a lavorare, e con alcune configurazioni ne possono entrare anche di nuovi.

Conseguenza per lo switch: con FlexConnect e il traffico locale, la porta verso l'AP torna a essere un **trunk**, come per gli AP autonomi, con la VLAN di gestione dell'AP come nativa.

### Il controller nel cloud

Nella terza strada il controller non è un apparato in officina, ma un servizio su Internet: gli AP **gestiti dal cloud** (*cloud-managed*, per esempio la famiglia Cisco Meraki) si collegano da soli a un portale web, da cui si configura e si controlla tutto, anche dal telefono. Di solito solo la **gestione** va nel cloud; i **dati** dei client restano nella rete locale ed escono dall'AP, quindi anche qui la porta dello switch è di solito un **trunk**. Si paga una licenza periodica; in cambio non c'è un controller da comprare, aggiornare e tenere acceso. Se la linea Internet cade, il Wi-Fi continua a funzionare, ma non si possono cambiare le impostazioni.

<a id="t-l50-02"></a>
**Tabella 50.2 · T-L50-02** · le architetture a confronto

| | AP autonomi | Controller, modalità normale (*local*) | Controller, FlexConnect | Gestiti dal cloud |
| --- | --- | --- | --- | --- |
| Dove si configura | su ogni AP | sul controller | sul controller | sul portale web |
| Dove escono i dati dei client | dall'AP | **dal controller** | dall'AP | dall'AP |
| Porta dello switch verso l'AP | trunk (più SSID) | **accesso**, VLAN di gestione degli AP | trunk | di solito trunk |
| Porta verso il controller | — | trunk | trunk | — |
| Adatto a | 1–2 AP | una sede, molti AP | sedi remote con controller centrale | più sedi, poco personale tecnico |

> **Nel mondo reale · Il controller dentro un AP.** Per i siti piccoli esistono anche controller **integrati** in un access point: uno degli AP fa anche da controller per gli altri (Cisco li chiamava *Embedded Wireless Controller* e li offriva solo su alcuni modelli di AP; ha smesso di venderli a fine 2024, ma puoi trovarne ancora in funzione). In quel caso gli AP lavorano in modo simile a FlexConnect, e le porte sono trunk. I controller Cisco attuali sono della famiglia **Catalyst 9800**, con IOS XE, in versione hardware, virtuale o nel cloud; la famiglia precedente, con il sistema AireOS (come il WLC-2504 di Packet Tracer), non si vende più, ma ne trovi ancora molti installati.

**La decisione.** Spieghi le tre strade a Marta. Lei sceglie il **controller**: tutto si configura in un punto solo, la password dei clienti si cambia una volta, canali e potenze si regolano da soli, e per i dipendenti si potrà usare l'autenticazione centralizzata che vedrai in L51. Il tecnico installa un piccolo controller Cisco, `WLC-OFFICINA`, con indirizzo di gestione **`192.168.10.232`** nella VLAN 99; gli AP hanno gli indirizzi fissi **`.229`** (AP1), **`.230`** (AP2) e **`.231`** (AP3), sempre nella VLAN 99. Gli AP lavorano in modalità normale (*local*). Quando le reti nuove saranno in funzione, l'access point provvisorio dell'ufficio, che mette tutti i tablet nella VLAN 20 (L49), andrà in pensione.

> **Attenzione · Una VLAN separa, ma il router unisce.** Mettere i clienti nella VLAN 40 non basta a nascondere il gestionale: `R1-OFFICINA` fa passare i pacchetti da una VLAN all'altra (L36), e un cliente potrebbe raggiungere `192.168.10.170` attraverso il gateway. Serve un **filtro** sul router. Il tecnico ne mette subito uno provvisorio, prima di aprire la rete ai clienti; a scriverlo tu imparerai in L55 e L56.

<a id="q-l50-03"></a>
**Ferma e prova · Q-L50-03** · *scelta singola*

Nell'officina AP e controller sono tutti nella VLAN 99. Quale metodo di ricerca del controller funziona senza configurare niente di particolare?

- **A.** La ricerca in broadcast nella rete locale.
- **B.** L'opzione DHCP 43.
- **C.** Il nome `CISCO-CAPWAP-CONTROLLER` nel DNS.
- **D.** Nessuno: senza DHCP un AP leggero non trova il controller.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: AP e controller sono nella stessa VLAN, il broadcast arriva.
- **B.** L'opzione 43 funziona, ma va configurata sul server DHCP; e gli AP dell'officina hanno indirizzi fissi.
- **C.** Il nome DNS va creato apposta.
- **D.** L'indirizzo può essere scritto a mano, e il broadcast funziona lo stesso.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi a voce: con un controller in modalità normale, la porta dell'AP è di accesso o trunk? E con FlexConnect?

---

<a id="l50_5"></a>
## 50.5 Le modalità degli AP Cisco

Un AP leggero non serve solo a collegare i client. Dal controller gli si può assegnare una **modalità** (*AP mode*), cioè un mestiere.

<a id="t-l50-03"></a>
**Tabella 50.3 · T-L50-03** · le modalità principali

| Modalità | Serve i client? | Che cosa fa |
| --- | --- | --- |
| **Local** | sì | la modalità normale: tutto il traffico nel tunnel verso il controller; ogni tanto ascolta per un attimo gli altri canali, per aiutare il controller a scegliere canali e potenze |
| **FlexConnect** | sì | come local, ma può far uscire i dati dei client direttamente dall'AP e continuare a lavorare se perde il controller |
| **Monitor** | no | ascolta soltanto, su tutti i canali: cerca AP estranei, attacchi, e aiuta a localizzare i dispositivi |
| **Sniffer** | no | cattura tutti i frame di un canale e li manda a un PC con un programma di analisi (come Wireshark) |
| **Rogue detector** | no | spegne la radio e ascolta sul **cavo**: cerca nella rete cablata i dispositivi collegati ad AP estranei (*rogue*) |
| **SE-Connect** | no | analizzatore di spettro: vede anche le interferenze **non Wi-Fi**, come il forno a microonde di L49 |
| **Bridge** (e Flex+Bridge) | sì | collegamenti radio fra AP (reti *mesh*), per esempio per coprire un piazzale dove non arriva il cavo |

> **Nota.** L'elenco completo è quello dei controller AireOS, e lo trovi così in molti libri. Sui Catalyst 9800 le modalità dipendono dalla versione e dal modello di AP: *rogue detector* e *SE-Connect* possono mancare. Verificalo nella guida del tuo controller.

> **All'esame.** Ricorda che **local** e **FlexConnect** servono i client, le altre modalità «di servizio» no, e qual è la differenza fondamentale fra le due: in local i dati passano dal controller, in FlexConnect possono uscire dall'AP.

<a id="q-l50-04"></a>
**Ferma e prova · Q-L50-04** · *abbinamento*

Abbina l'esigenza alla modalità.

| Esigenza | Modalità |
| --- | --- |
| 1. Capire che cosa disturba il Wi-Fi a mezzogiorno, anche se non è Wi-Fi | a. FlexConnect |
| 2. Un AP in carrozzeria che deve funzionare anche se cade il collegamento con l'officina | b. Sniffer |
| 3. Catturare i frame del canale 6 per studiarli con Wireshark | c. SE-Connect |
| 4. Servire i client dell'ufficio, con tutto il traffico al controller | d. Local |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–b, 4–d.**

</details>

---

<a id="l50_6"></a>
## 50.6 Le porte dello switch verso AP e controller

Ora tocca a te: il tecnico ti lascia la tastiera. Gli AP dell'officina lavorano in modalità **local**: tutto il traffico dei client passa nel tunnel e la porta di ogni AP porta **solo** la VLAN di gestione degli AP. Il controller invece deve consegnare il traffico dei client a **più** VLAN: la sua porta è un **trunk**.

<a id="es-l50-01"></a>
**Esempio svolto · ES-L50-01** · le porte dell'officina

Collegamenti (numeri di porta di Packet Tracer): AP1 su `SW1-UFFICIO` Fa0/7 e AP3 su Fa0/8, le due porte che il tecnico aveva preparato e lasciato spente in L29; `WLC-OFFICINA` su `SW1-UFFICIO` Fa0/21, finora parcheggiata; AP2 su `SW2-MAGAZZINO` Fa0/21, parcheggiata anche lei. Gli AP sono alimentati con il PoE (L29).

**1. Il controller: trunk.**

```
SW1-UFFICIO(config)# interface fastEthernet0/21
SW1-UFFICIO(config-if)# description WLC-OFFICINA
SW1-UFFICIO(config-if)# switchport mode trunk
SW1-UFFICIO(config-if)# switchport trunk native vlan 99
SW1-UFFICIO(config-if)# switchport trunk allowed vlan 10,20,30,40,99
SW1-UFFICIO(config-if)# spanning-tree portfast trunk
SW1-UFFICIO(config-if)# no shutdown
```

Le VLAN 10, 20 e 30 servono per `Rossi-Staff` (L51 deciderà quale VLAN a seconda dell'utente), la 40 per `Rossi-Clienti`, la 99 per la gestione del controller, che manda il proprio traffico senza etichetta. È un'eccezione alla regola di L28, dove la nativa dei trunk è la 999, vuota: qui il controller parla senza etichetta, quindi la nativa dev'essere la sua VLAN. In alternativa si può configurare il controller perché etichetti anche la gestione.

**2. Gli AP: accesso nella VLAN 99.**

```
SW1-UFFICIO(config)# interface range fastEthernet0/7 - 8
SW1-UFFICIO(config-if-range)# switchport mode access
SW1-UFFICIO(config-if-range)# switchport access vlan 99
SW1-UFFICIO(config-if-range)# spanning-tree portfast
SW1-UFFICIO(config-if-range)# no shutdown
SW1-UFFICIO(config-if-range)# exit
SW1-UFFICIO(config)# interface fastEthernet0/7
SW1-UFFICIO(config-if)# description AP1 UFFICIO
SW1-UFFICIO(config-if)# interface fastEthernet0/8
SW1-UFFICIO(config-if)# description AP3 SALA CLIENTI
```

Modo e VLAN erano già giusti da L29: riscriverli non fa danni, e qui vedi la configurazione completa. La riga che conta è `no shutdown`.

Su `SW2-MAGAZZINO` la stessa configurazione per Fa0/21 (AP2). La VLAN 99 arriva a SW2 attraverso il port-channel fra i due switch (L32).

**3. La verifica.**

```
SW1-UFFICIO# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
…
Fa0/7     AP1 UFFICIO        connected    99         a-full  a-100 10/100BaseTX
Fa0/8     AP3 SALA CLIENTI   connected    99         a-full  a-100 10/100BaseTX
…
Fa0/21    WLC-OFFICINA       connected    trunk      a-full  a-100 10/100BaseTX
…

SW1-UFFICIO# show interfaces trunk
Port        Mode             Encapsulation  Status        Native vlan
Fa0/21      on               802.1q         trunking      99
…
Port        Vlans allowed on trunk
Fa0/21      10,20,30,40,99
…
```

E sul controller (IOS XE), le colonne che ci interessano di `show ap summary`; l'output vero ne ha altre, che cambiano con la versione:

```
WLC-OFFICINA# show ap summary
Number of APs: 3

AP Name    AP Model      …   IP Address        State
-------------------------------------------------------
AP1        …             …   192.168.10.229    Registered
AP2        …             …   192.168.10.230    Registered
AP3        …             …   192.168.10.231    Registered
```

**Il ragionamento in breve:** in modalità local l'AP porta una sola VLAN, la sua (il tunnel), quindi porta di **accesso**; il controller consegna i client a più VLAN, quindi **trunk**. Con AP autonomi, FlexConnect o cloud, sono gli AP a consegnare i client alle VLAN: allora la porta dell'AP è un **trunk**.

> **Errore tipico · Configurare tutte le porte degli AP allo stesso modo «perché sono AP».** La porta giusta dipende da **dove escono i dati dei client**, non dal tipo di apparecchio. Un AP FlexConnect su una porta di accesso si unisce al controller (la VLAN di gestione c'è) ma i suoi client non trovano la loro VLAN e restano senza indirizzo: sintomo che rivedrai in L52.

> **Nel mondo reale · Più cavi verso il controller.** I controller hanno più porte, e si collegano spesso con due o quattro cavi raggruppati in un **EtherChannel** (L32), per banda e ridondanza. Attenzione ai dettagli: i vecchi controller AireOS non parlano **LACP** e vogliono un canale statico (`channel-group … mode on`) sullo switch; i Catalyst 9800 supportano LACP. Leggi sempre la guida del modello.

<a id="cg-l50-01"></a>
**Caso guidato · CG-L50-01** · l'AP in carrozzeria

Ipotesi di lavoro (non ancora decisa da Marta): un AP4 in carrozzeria, su `R-CARROZZERIA` attraverso un piccolo switch, in **FlexConnect** con traffico locale. In carrozzeria c'è una sola rete, `192.168.10.128/27`; la gestione dell'AP sta in quella stessa rete. Completa.

1. I dati dei client escono **____** (dall'AP / dal controller in officina).
2. Se in carrozzeria c'è una sola VLAN e un solo SSID, la porta dello switch verso AP4 può essere di **____** nella VLAN della carrozzeria.
3. Se in futuro si aggiunge un SSID per i clienti della carrozzeria in una VLAN separata, la porta diventa un **____**, con nativa = VLAN di **____** dell'AP.
4. Il tunnel CAPWAP di controllo fra AP4 e `WLC-OFFICINA` usa la porta UDP **____** e attraversa il collegamento **____** fra le sedi.

<details>
<summary>Riscontro</summary>

1. **Dall'AP**: è il senso del traffico locale di FlexConnect.
2. **Accesso**: una sola VLAN, che porta sia la gestione dell'AP sia i client.
3. **Trunk**, con nativa = VLAN di **gestione** dell'AP.
4. UDP **5246**, attraverso il collegamento **punto-punto** fra `R1-OFFICINA` e `R-CARROZZERIA` (L37): CAPWAP viaggia su IP e passa i router.

</details>

<a id="ct-l50-01"></a>
**Caso tuo · CT-L50-01** · il campeggio

Un campeggio (caso inventato) ha un controller in direzione e dodici AP leggeri. Le VLAN sono: 60 gestione degli AP, 61 personale, 62 campeggiatori; i due SSID corrispondono alle VLAN 61 e 62.

1. Dieci AP sono nell'edificio principale, in modalità **local**. Scrivi la configurazione di una loro porta.
2. Due AP sono al lago, dietro un collegamento radio lento. Il chiosco del lago ha il suo accesso a Internet e le stesse VLAN, e deve funzionare anche se il collegamento con la direzione cade. Quale modalità scegli, e come diventa la porta?
3. Quali VLAN deve ammettere il trunk verso il controller?

<details>
<summary>Soluzione</summary>

1. Porta di accesso nella VLAN di gestione degli AP:

```
switchport mode access
switchport access vlan 60
spanning-tree portfast
```

2. **FlexConnect** con traffico locale: i dati escono al lago, senza attraversare il collegamento lento, e chi è collegato continua a lavorare se il controller non risponde. La porta diventa un trunk:

```
switchport mode trunk
switchport trunk native vlan 60
switchport trunk allowed vlan 60,61,62
spanning-tree portfast trunk
```

3. **60, 61 e 62**: la gestione, più le due VLAN in cui il controller consegna i client degli AP in modalità local.

Errore tipico: mettere in trunk anche i dieci AP in local «per sicurezza». Funzionerebbe, ma porterebbe le VLAN dei client su cavi che non ne hanno bisogno.

</details>

---

<a id="l50_7"></a>
## 50.7 Laboratorio: una WLAN sul controller

<a id="a-l50-01"></a>
**Attività · A-L50-01** · `Rossi-Clienti` su un WLC in Packet Tracer

Costruisci la rete di partenza e salvala come `L50_wireless.pkt`. Contiene: `R1-OFFICINA` (ISR4331) con le sottointerfacce `.40` (`192.168.10.1/25`) e `.99` (`192.168.10.225/28`) e il pool DHCP della VLAN 40 (L43); `SW1-UFFICIO` (2960) con le VLAN 40 e 99 e il trunk verso il router su Fa0/24; un **WLC-2504** già inizializzato, `WLC-OFFICINA`, con interfaccia di gestione `192.168.10.232/28`, gateway `.225`, utente `admin` e password d'esempio `Esempio-Solo-Lab-1` (solo per il laboratorio: su un apparato vero va cambiata); un AP leggero **3702i** (AP1) non ancora collegato; `PC-ADMIN` (`192.168.10.235/28`, gateway `.225`) sulla porta Fa0/1 nella VLAN 99; un portatile. In Packet Tracer il controller si configura **dall'interfaccia web**, non dalla riga di comando.

> **Perché qui FlexConnect.** L'officina vera lavora in modalità *local*: i dati dei client passano nel tunnel e la porta dell'AP è di accesso (50.6). Nelle sue attività per Packet Tracer, però, Cisco usa FlexConnect: nel laboratorio segui quindi la strada di [50.4](#l50_4): i dati escono **dall'AP**, e la sua porta diventa un **trunk**. Il controller è lo stesso: in quelle attività bastano due caselle in più nella WLAN. Su un controller vero non bastano: devi anche mettere l'AP in modalità **FlexConnect** (*AP Mode*), attivare su di lui le VLAN (*VLAN Support*), indicare la nativa e controllare la VLAN di ogni WLAN. Se l'AP resta in *local*, i dati passano ancora dal controller, anche con le caselle spuntate. La sequenza del laboratorio segue quelle attività, ma con questa topologia non è ancora stata eseguita: se un menu ha un altro nome, cerca la voce con lo stesso significato.

1. **Le porte.** Su `SW1-UFFICIO` sia Fa0/21 (verso il controller) sia Fa0/7 (verso AP1) sono trunk, con la VLAN 99 nativa:

   ```
   SW1-UFFICIO(config)# interface fastEthernet0/7
   SW1-UFFICIO(config-if)# switchport mode trunk
   SW1-UFFICIO(config-if)# switchport trunk native vlan 99
   SW1-UFFICIO(config-if)# switchport trunk allowed vlan 40,99
   SW1-UFFICIO(config-if)# spanning-tree portfast trunk
   SW1-UFFICIO(config-if)# no shutdown
   ```

   Ripeti le stesse righe su Fa0/21. Collega con cavi diritti il controller (porta Gig1) a Fa0/21 e AP1 a Fa0/7. Se l'AP non si accende, nella scheda *Physical* collegagli l'alimentatore (*power adapter*): i 2960 di Packet Tracer non danno PoE. Aspetta che i collegamenti siano verdi.
2. **L'interfaccia per la VLAN 40.** Da `PC-ADMIN`, *Desktop → Web Browser*, apri `https://192.168.10.232` (con la **s**) ed entra. *CONTROLLER → Interfaces → New*: nome `ospiti`, VLAN Id `40`. Nella pagina successiva: porta `1`, indirizzo `192.168.10.2`, maschera `255.255.255.128`, gateway `192.168.10.1`, server DHCP primario `192.168.10.1`. *Apply*. È l'**interfaccia dinamica**: il «piede» del controller nella VLAN 40, a cui assocerai la WLAN.
3. **Indirizzi per gli AP.** In Packet Tracer gli AP leggeri prendono l'indirizzo in DHCP: lo darà il controller stesso. Due mosse. Prima, in *CONTROLLER → Interfaces* apri `management` e scrivi come server DHCP primario **`192.168.10.232`**, cioè il controller; *Apply*. Poi *CONTROLLER → Internal DHCP Server → DHCP Scope → New*: nome `ap-gestione`; nella scheda dello scope: inizio `192.168.10.229`, fine `192.168.10.231`, rete `192.168.10.224`, maschera `255.255.255.240`, router predefinito `192.168.10.225`, stato *Enabled*. *Apply*, poi *Save Configuration* in alto a destra.
4. **La WLAN.** *WLANs → Create New → Go*: profilo `Rossi-Clienti`, SSID `Rossi-Clienti`, ID `2`. *Apply*. Nella scheda *General*: stato *Enabled*, *Interface/Interface Group(G)* `ospiti`. Nella scheda *Security → Layer 2*: *WPA+WPA2*, spunta *WPA2 Policy* e la cifratura *AES*, *Authentication Key Management*: **PSK**, formato ASCII, chiave d'esempio `Clienti-Esempio-2026`. Nella scheda *Advanced*, sezione *FlexConnect*, spunta **FlexConnect Local Switching** e **FlexConnect Local Auth**. *Apply*, poi *Save Configuration*.
5. **L'AP si unisce.** Usa *Fast Forward Time*. In *WIRELESS → All APs* deve comparire l'AP, con un indirizzo fra `.229` e `.231`.
6. **Il client.** Sul portatile, nella scheda *Physical*, spegnilo, sostituisci la scheda di rete con la **WPC300N** e riaccendilo. In *Desktop → PC Wireless → Connect* scegli `Rossi-Clienti`, *Connect*, inserisci la chiave. Poi *Desktop → IP Configuration* in DHCP, e `ping 192.168.10.1` dal *Command Prompt*.
7. **Facoltativo: il confronto con la modalità local.** Su una **copia** del file togli le due spunte di FlexConnect, rimetti Fa0/7 in accesso nella VLAN 99 come in ES-L50-01, spegni e riaccendi l'AP. Prima prevedi che cosa succederebbe con apparati veri.

<details>
<summary>Che cosa aspettarsi</summary>

- Al passo 1, `show interfaces trunk` mostra Fa0/7 e Fa0/21 in *trunking* con nativa 99 (e Fa0/24 verso il router).
- Al passo 5 l'AP compare registrato, di solito con `192.168.10.229` (il primo indirizzo libero dello scope). Possono servire diversi secondi simulati: l'AP prende l'indirizzo, cerca il controller con un broadcast nella VLAN 99, si unisce.
- Al passo 6 il portatile si associa e riceve un indirizzo della VLAN 40, di solito `192.168.10.10` (il primo del pool di L43), gateway `192.168.10.1`. Il ping al gateway riesce.
- In modalità *Simulation*, con il filtro su CAPWAP, cerca i pacchetti fra `.229` e `.232`: è il **controllo**. Il ping del portatile invece segue un'altra strada: esce dalla porta dell'AP con l'etichetta 40 e va al router senza passare dal controller.
- Al passo 7, su apparati veri il portatile avrebbe lo stesso indirizzo e la stessa rete: cambierebbe solo la strada dei dati, dentro il tunnel fino al controller. Nel simulatore l'esito può essere diverso: se il portatile si associa ma resta con un `169.254`, ricontrolla la porta dell'AP (accesso, VLAN 99), il trunk del controller e l'interfaccia `ospiti`. Se sono a posto, può dipendere dal simulatore: non cambiare per questo una configurazione giusta.

**Se il portatile resta con un `169.254` al passo 6**, controlla in quest'ordine: la VLAN 40 ammessa sul trunk **dell'AP** e su quello del router; le due spunte di FlexConnect, seguite da *Apply*; l'interfaccia `ospiti` scelta nella WLAN.

**Se l'AP non si unisce**, controlla che abbia un indirizzo (server DHCP primario di `management`, scope *Enabled*) e che la nativa sia 99 sulle due porte.

</details>

<a id="a-l50-02"></a>
**Attività · A-L50-02** · variante senza istruzioni

Partendo dal risultato di A-L50-01 (passi 1–6):

1. aggiungi AP3 su Fa0/8, con la configurazione giusta per **questo** laboratorio, e verifica che si unisca al controller **senza** toccare la WLAN;
2. poi sulla Fa0/8 sbaglia la VLAN nativa: mettila a 1 e spegni e riaccendi AP3. Prevedi che cosa succede, verifica, e rimetti a posto;
3. su carta: quale errore darebbe lo stesso sintomo nell'officina vera, dove gli AP lavorano in modalità local?

<details>
<summary>Che cosa aspettarsi</summary>

1. Fa0/8 è un trunk con nativa 99 e VLAN 40 e 99, come Fa0/7. AP3 prende un altro indirizzo dello scope e si unisce; trasmette subito `Rossi-Clienti`, perché la WLAN è configurata sul controller, non sull'AP. È il vantaggio del controller: un AP in più non costa una configurazione in più.
2. AP3 parla **senza etichetta** quando chiede il proprio indirizzo e cerca il controller. Con la nativa 1 quei frame non finiscono nella VLAN 99: il DHCP del controller non li sente, il broadcast non lo raggiunge. AP3 resta **senza indirizzo** e non si unisce. Nessun client potrà usarlo.
3. La porta di accesso nella VLAN sbagliata, per esempio la 1 invece della 99. Cambia il comando, non la causa: una buona risposta collega il sintomo alla **VLAN di gestione degli AP**.

</details>

---

<a id="l50_8"></a>
## 50.8 Spiegalo con parole tue

<a id="e-l50-01"></a>
**Spiegalo con parole tue · E-L50-01** · *risposta aperta*

Marta guarda la configurazione e chiede: «Perché la porta del controller è diversa da quelle degli access point?». Rispondile in 5–7 righe. Usa le parole tunnel, VLAN e controller.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che gli AP mandano tutto il traffico dei client al **controller** dentro un **tunnel**;
- spiega che quindi sulla porta dell'AP passa una sola **VLAN**, quella di gestione;
- spiega che il controller deve consegnare i client a più VLAN (dipendenti e clienti), quindi la sua porta le porta tutte;
- facoltativo: dice che con un'altra architettura le porte degli AP sarebbero trunk.

**Esempio:** «Gli access point sono come sportelli: ricevono le buste dei clienti e dei dipendenti, le chiudono in un'altra busta e le mandano tutte al controller, che è l'ufficio smistamento. Sul cavo dell'access point passa quindi una sola strada, quella degli apparati, la VLAN 99. È il controller ad aprire le buste e a mettere quelle dei clienti nella loro rete e quelle dei dipendenti nella loro: per questo il suo cavo deve portare tutte le reti insieme, ed è un trunk.»

</details>

---

<a id="l50_r2"></a>
## Riepilogo

- **AP autonomo:** configurato uno per uno; mappa SSID → VLAN e manda i frame etichettati: porta **trunk** (nativa = VLAN di gestione dell'AP, solo le VLAN che servono, PortFast trunk). Va bene con pochi AP.
- **AP leggero + controller (WLC):** funzioni divise (*split-MAC*): radio, beacon, ACK e cifratura sull'AP; configurazione, autenticazione, roaming, RRM e VLAN sul controller.
- **CAPWAP** (RFC 5415): UDP **5246** controllo (cifrato con DTLS) e **5247** dati; attraversa i router. L'AP trova il controller con broadcast locale, **opzione DHCP 43**, DNS `CISCO-CAPWAP-CONTROLLER`, o un indirizzo noto.
- In modalità **local** i dati dei client escono **dal controller**: porta dell'AP di **accesso** nella VLAN di gestione; porta del controller **trunk**.
- **FlexConnect:** i dati possono uscire dall'AP e l'AP sopravvive alla perdita del controller: porta **trunk**. **Cloud** (es. Meraki): gestione su Internet, dati locali, licenza periodica.
- **Modalità:** local e FlexConnect servono i client; monitor, sniffer, rogue detector, SE-Connect sono di servizio; bridge per i collegamenti radio fra AP.
- Officina: `WLC-OFFICINA` `192.168.10.232`, AP1–AP3 `.229`–`.231` nella VLAN 99, in modalità local; controller su `SW1-UFFICIO` Fa0/21 (trunk 10, 20, 30, 40, 99, nativa 99); AP su porte di accesso nella VLAN 99 (Fa0/7 e Fa0/8 di SW1, Fa0/21 di SW2).

---

<a id="l50_v"></a>
## 50.9 Verifica della lezione

Dodici domande; le ultime quattro ripassano L49, L28 e L22. Annota la sicurezza, poi controlla nel paragrafo 50.10.

<a id="v-l50-01"></a>
### V-L50-01 · scelta singola

Un AP leggero lavora in modalità local. Quale configurazione della porta dello switch è la più adatta?

- **A.** Trunk con tutte le VLAN dei client.
- **B.** Accesso nella VLAN di gestione degli AP.
- **C.** Accesso nella VLAN dei clienti.
- **D.** Porta spenta: l'AP comunica solo via radio.

<a id="v-l50-02"></a>
### V-L50-02 · scelta singola

Quali porte usa CAPWAP?

- **A.** TCP 5246 e 5247
- **B.** UDP 1812 e 1813
- **C.** UDP 5246 e 5247
- **D.** UDP 67 e 68

<a id="v-l50-03"></a>
### V-L50-03 · vero o falso, con motivazione

«Con CAPWAP, gli access point e il controller devono stare nella stessa VLAN.»

<a id="v-l50-04"></a>
### V-L50-04 · scelta multipla (più risposte giuste)

Quali funzioni restano sull'AP leggero, in un'architettura con controller? Seleziona tutte le risposte corrette.

- **A.** Trasmettere i beacon.
- **B.** Decidere i canali di tutti gli AP.
- **C.** Mandare gli ACK dei frame ricevuti.
- **D.** Autenticare i client.
- **E.** Cifrare e decifrare i frame radio.

<a id="v-l50-05"></a>
### V-L50-05 · trova l'errore

Un AP in FlexConnect con traffico locale serve gli SSID delle VLAN 10 e 40; la sua gestione è nella VLAN 99. Porta dello switch:

```
interface fastEthernet0/12
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,99
```

I dipendenti funzionano, i clienti no. Qual è l'errore e come lo correggi?

<a id="v-l50-06"></a>
### V-L50-06 · abbinamento

Abbina l'architettura alla frase.

| Architettura | Frase |
| --- | --- |
| 1. AP autonomi | a. Si configura da un portale web su Internet; i dati restano locali |
| 2. Controller, modalità local | b. Ogni AP ha la sua configurazione |
| 3. Gestiti dal cloud | c. I dati dei client escono dal controller |

<a id="v-l50-07"></a>
### V-L50-07 · scenario

Un'azienda ha 40 AP in tre edifici e un solo tecnico. Vuole cambiare la password del Wi-Fi ospiti ogni settimana e avere canali scelti in automatico. Che cosa sconsigli e che cosa proponi? Motiva in tre righe.

<a id="v-l50-08"></a>
### V-L50-08 · risposta aperta

Che cosa fa un AP in modalità **monitor**, e perché non conviene metterci tutti gli AP?

<a id="v-l50-09"></a>
### V-L50-09 · ripasso L49 · scelta singola

Tre AP leggeri dello stesso ESS si sentono fra loro a 2,4 GHz. Quale piano di canali dovrebbe scegliere il controller?

- **A.** 1, 1, 1
- **B.** 1, 3, 5
- **C.** 1, 6, 11
- **D.** 2, 7, 14

<a id="v-l50-10"></a>
### V-L50-10 · ripasso L49 · scelta singola

Che cosa identifica il BSSID che il client vede quando si associa ad AP3 su `Rossi-Clienti`?

- **A.** La rete `Rossi-Clienti` su tutti e tre gli AP.
- **B.** La VLAN 40.
- **C.** Il controller.
- **D.** La radio di AP3 per quell'SSID.

<a id="v-l50-11"></a>
### V-L50-11 · ripasso L28 · scelta singola

Sul trunk verso il controller la VLAN nativa è la 99. Il controller manda un frame **senza etichetta**. In quale VLAN lo mette lo switch?

- **A.** Nella VLAN 1, sempre.
- **B.** Nella VLAN 99.
- **C.** Lo scarta: su un trunk ogni frame deve avere l'etichetta.
- **D.** Nella VLAN 40.

<a id="v-l50-12"></a>
### V-L50-12 · ripasso L22 · scelta singola

CAPWAP usa UDP. Che cosa vuol dire per un pacchetto di dati di un client perso nella rete fra AP e controller?

- **A.** CAPWAP non lo ritrasmette: se serve, se ne occupa il protocollo del client dentro il tunnel, per esempio TCP.
- **B.** UDP lo ritrasmette automaticamente.
- **C.** Il controller chiude il tunnel e lo riapre.
- **D.** Il client perde l'associazione.

---

<a id="l50_s"></a>
## 50.10 Soluzioni ragionate

<a id="s-v-l50-01"></a>
### Soluzione V-L50-01

**Risposta corretta: B.**

- **A.** Un trunk funzionerebbe se la nativa fosse la VLAN di gestione, ma porterebbe VLAN inutili: in local i client arrivano al controller nel tunnel.
- **B.** Corretta: sul cavo passa solo il tunnel, nella VLAN di gestione degli AP.
- **C.** L'AP deve raggiungere il controller: la sua porta sta nella VLAN in cui ha l'indirizzo di gestione.
- **D.** L'AP leggero ha bisogno del cavo per il tunnel e, spesso, per il PoE.

Rileggi [50.6](#l50_6).

<a id="s-v-l50-02"></a>
### Soluzione V-L50-02

**Risposta corretta: C.**

- **A.** CAPWAP non usa TCP.
- **B.** 1812 e 1813 sono le porte di RADIUS, che vedrai in L51.
- **C.** Corretta: 5246 controllo, 5247 dati.
- **D.** 67 e 68 sono le porte del DHCP (L22).

Rileggi [50.3](#l50_3).

<a id="s-v-l50-03"></a>
### Soluzione V-L50-03

**Falso.** CAPWAP viaggia su **IP** (UDP) e attraversa i router: il controller può stare in un'altra rete o in un'altra sede. La stessa VLAN serve solo se l'AP cerca il controller con un **broadcast**; altrimenti si usano l'opzione DHCP 43, il DNS o un indirizzo noto. Rileggi [50.3](#l50_3).

<a id="s-v-l50-04"></a>
### Soluzione V-L50-04

**Risposte corrette: A, C, E.**

- **A.** Corretta: i beacon partono ogni frazione di secondo, li manda l'AP.
- **B.** La scelta dei canali è del controller (RRM), che vede tutti gli AP.
- **C.** Corretta: l'ACK deve partire subito, non può aspettare il controller.
- **D.** L'autenticazione la gestisce il controller.
- **E.** Corretta.

Rileggi [50.3](#l50_3).

<a id="s-v-l50-05"></a>
### Soluzione V-L50-05

La VLAN **40 non è ammessa** sul trunk: i frame dei clienti, che l'AP manda etichettati 40, vengono scartati. Correzione: `switchport trunk allowed vlan add 40` (oppure riscrivere l'elenco con `10,40,99`). Attenzione a non scrivere `allowed vlan 40` da solo: sostituirebbe l'elenco e toglierebbe 10 e 99. Rileggi [50.4](#l50_4) e [28.5 in L28](L28_trunk.md#l28_5).

<a id="s-v-l50-06"></a>
### Soluzione V-L50-06

**1–b, 2–c, 3–a.** Rileggi [T-L50-02 in 50.4](#l50_4).

<a id="s-v-l50-07"></a>
### Soluzione V-L50-07

Sconsiglio gli **AP autonomi**: 40 configurazioni da cambiare ogni settimana, canali a mano, roaming più lento. Propongo un'architettura **centralizzata**: un **controller** (in sede o virtuale) oppure la gestione **dal cloud**. In entrambi i casi la password si cambia una volta e canali e potenze si regolano in automatico. La scelta fra i due dipende da costi (licenze periodiche o acquisto), personale e collegamenti fra gli edifici. Rileggi [50.4](#l50_4).

<a id="s-v-l50-08"></a>
### Soluzione V-L50-08

In modalità **monitor** l'AP **non serve client**: ascolta tutti i canali per scoprire AP estranei, attacchi e interferenze, e aiuta a localizzare i dispositivi. Non conviene usarla per tutti perché quegli AP non darebbero copertura: si mette in monitor qualche AP **in più**, oltre a quelli che servono i client. Rileggi [50.5](#l50_5).

<a id="s-v-l50-09"></a>
### Soluzione V-L50-09

**Risposta corretta: C.**

- **A.** Tre AP sullo stesso canale si dividono il tempo d'aria.
- **B.** 1, 3 e 5 si sovrappongono: interferenza da canale adiacente.
- **C.** Corretta.
- **D.** Il 14 non esiste in Europa (solo in Giappone, per 802.11b), e il 2 si sovrappone all'1 dei vicini.

Rileggi [49.5 in L49](L49_wifi_radio.md#l49_5).

<a id="s-v-l50-10"></a>
### Soluzione V-L50-10

**Risposta corretta: D.**

- **A.** La rete su più AP è l'**ESS**, identificata dall'SSID.
- **B.** La VLAN è un concetto della rete cablata; il client non la vede.
- **C.** Il controller non ha un BSSID: non trasmette onde radio.
- **D.** Corretta: ogni radio, per ogni SSID, ha il suo BSSID.

Rileggi [49.6 in L49](L49_wifi_radio.md#l49_6).

<a id="s-v-l50-11"></a>
### Soluzione V-L50-11

**Risposta corretta: B.**

- **A.** La VLAN 1 è la nativa solo finché non la si cambia.
- **B.** Corretta: i frame senza etichetta su un trunk vanno nella **nativa**, qui la 99. È così che il traffico di gestione del controller arriva nella VLAN 99.
- **C.** I frame della nativa viaggiano proprio senza etichetta.
- **D.** La VLAN 40 viaggia con l'etichetta 40.

Rileggi [28.4 in L28](L28_trunk.md#l28_4).

<a id="s-v-l50-12"></a>
### Soluzione V-L50-12

**Risposta corretta: A.**

- **A.** Corretta: il tunnel non ripara le perdite; se il client usava TCP, sarà TCP a ritrasmettere fra le due estremità della connessione, come se il tunnel non ci fosse.
- **B.** UDP non ritrasmette niente.
- **C.** Una perdita isolata non chiude il tunnel.
- **D.** L'associazione radio non dipende da un pacchetto perso sul cavo.

Rileggi [22.3 in L22](L22_tcp_udp.md#l22_3).

---

<a id="l50_k"></a>
## 50.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L50-01 | Porta verso un AP autonomo con più SSID? | Trunk, nativa = VLAN di gestione dell'AP, solo le VLAN che servono |
| K-L50-02 | Porta verso un AP leggero in modalità local? | Accesso, nella VLAN di gestione degli AP |
| K-L50-03 | Porta verso il controller? | Trunk con tutte le VLAN dei client e quella di gestione |
| K-L50-04 | Porte di CAPWAP? | UDP 5246 controllo (cifrato DTLS), UDP 5247 dati |
| K-L50-05 | Come trova il controller un AP leggero? | Broadcast locale, opzione DHCP 43, DNS CISCO-CAPWAP-CONTROLLER, indirizzo noto |
| K-L50-06 | Che cosa resta sull'AP leggero? | Radio, beacon, ACK e ritrasmissioni, cifratura |
| K-L50-07 | Che cosa cambia con FlexConnect? | I dati possono uscire dall'AP; l'AP continua a lavorare se perde il controller; porta trunk |
| K-L50-08 | AP gestiti dal cloud? | Gestione su un portale Internet, dati locali, licenza periodica |
| K-L50-09 | Modalità che non servono client? | Monitor, sniffer, rogue detector, SE-Connect |
| K-L50-10 | Che cos'è un'interfaccia dinamica del WLC? | L'interfaccia del controller in una VLAN dei client, a cui si associa una WLAN |

---

<a id="l50_f"></a>
## Fonti della lezione

- P. Calhoun, M. Montemurro, D. Stanley (a cura di), *Control And Provisioning of Wireless Access Points (CAPWAP) Protocol Specification*, RFC 5415, 2009; RFC 5416 (CAPWAP per IEEE 802.11).
- Cisco, *Cisco Catalyst 9800 Series Wireless Controller Software Configuration Guide*, IOS XE 17.12, e *Command Reference* (modalità degli AP, FlexConnect, `show ap summary`) (le colonne di `show ap summary` cambiano fra versioni).
- Cisco, *Cisco Wireless Controller Configuration Guide* per AireOS 8.10 (interfacce dinamiche, LAG statico senza LACP, ricerca del controller, opzione DHCP 43). Stessa guida, capitolo *FlexConnect* (modalità dell'AP, VLAN e commutazione locale), https://www.cisco.com/c/en/us/td/docs/wireless/controller/8-10/config-guide/b_cg810/flexconnect.html.
- Cisco, avviso di fine vendita dell'*Embedded Wireless Controller* sugli access point (fine vendita 29/11/2024), https://www.cisco.com/c/en/us/products/collateral/wireless/embedded-wireless-controller-catalyst-access-points/wireless-ewc-access-point-eol.html.
- Cisco Networking Academy, attività Packet Tracer del corso SRWE: 13.2.7 *Configure a Basic WLAN on the WLC*, 13.3.12 *Configure a WPA2 Enterprise WLAN on the WLC*, 13.5.1 *WLAN Configuration* (sequenza dei passi, FlexConnect, porte trunk). Si aprono dal corso, con l'accesso a netacad.com (non riscontrato).
- Cisco Packet Tracer, guida in linea: *Configuring Wireless LAN Controllers*, https://tutorials.ptnetacad.net/help/default/config_WLCs.htm (la guida in rete descrive la 9.2).
- Cisco Meraki, documentazione sulla gestione dal cloud.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 2.2.b.

I menu del WLC in Packet Tracer cambiano un po' fra versioni: se una voce manca, cerca quella con lo stesso significato. L'AP in carrozzeria di CG-L50-01 è un'ipotesi di lavoro, non una decisione della storia.

---

[← Lezione 49 · Onde radio e Wi-Fi](L49_wifi_radio.md) · [Indice](../README.md#indice) · [Lezione 51 · Sicurezza Wi-Fi →](L51_sicurezza_wifi.md)
