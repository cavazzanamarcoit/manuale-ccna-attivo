<a id="l12"></a>
# Lezione 12 · Come uno switch impara e inoltra

*Parte II · Come viaggiano i messaggi*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza. La pausa naturale è dopo il paragrafo 12.4. |
| **Ti serve** | Quaderno e due matite di colore diverso. Per l'attività 12.7, Packet Tracer e il file `L02_primo_lab.pkt`. |
| **Prima di questa lezione** | [L11 Ethernet: il frame e il MAC](L11_ethernet_frame_mac.md): campi del frame, broadcast, unicast. |
| **Esame CCNA v2.0** | Base per 2.4 e per tutta la Parte IV: apprendimento dei MAC, inoltro, flooding, tabella MAC, comando `show mac address-table`. |

**Alla fine di questa lezione saprai:**

1. spiegare come uno switch **impara** dove si trovano i dispositivi, leggendo il MAC di **origine**;
2. descrivere le tre decisioni di inoltro: **inoltrare**, **filtrare**, **inondare** (*flooding*);
3. prevedere, frame per frame, che cosa fa uno switch e come cambia la sua **tabella MAC**;
4. leggere l'output di `show mac address-table` su uno switch Cisco;
5. spiegare perché lo switch ha sostituito l'hub, e che cos'è un **dominio di broadcast**.

---

<a id="l12_1"></a>
## 12.1 Il problema di oggi: il nuovo switch in ufficio

La scatoletta del provider ha **quattro porte** per i cavi. Tre sono occupate dai PC dell'ufficio. La quarta, da qualche settimana, dalla **stazione di diagnosi** dell'officina, il computer che legge le centraline delle auto e scarica gli aggiornamenti. Ora arriva l'**etichettatrice** per il magazzino, anche lei con il cavo. Le porte sono finite.

Il tecnico (l'installatore di L08) porta un piccolo **switch** a 8 porte, di quelli economici che non si configurano (*non gestiti*), e lo mette in ufficio: un cavo dallo switch alla scatoletta, e tutti i dispositivi con il cavo sullo switch. Lo accende, collega i cavi, e funziona. Nessuna configurazione.

Marta, che da qualche lezione fa domande sempre più precise, chiede:

> «Ma come fa a sapere dove sta la stampante e dove sta il PC del gestionale? Nessuno gliel'ha detto.»

Domanda giustissima. Oggi la risposta.

<a id="l12_p"></a>
### Prova a indovinare

<a id="p-l12-01"></a>
**Prova a indovinare · P-L12-01** · *previsione*

Lo switch è appena acceso e non sa nulla. Il PC di Marta manda un frame al PC del gestionale. Che cosa fa lo switch?

- **A.** Scarta il frame, perché non sa dove sia il destinatario.
- **B.** Lo tiene in memoria finché il PC del gestionale non si «presenta».
- **C.** Lo manda su tutte le porte, tranne quella da cui è arrivato.
- **D.** Lo rimanda indietro al PC di Marta con un errore.

<a id="p-l12-02"></a>
**Prova a indovinare · P-L12-02** · *previsione*

Per capire dove si trova un dispositivo, lo switch guarda il MAC…

- **A.** di destinazione dei frame che arrivano.
- **B.** di origine dei frame che arrivano.
- **C.** che il tecnico scrive nella configurazione.
- **D.** che il router gli comunica ogni minuto.

Le risposte arriveranno nei paragrafi 12.2 e 12.3.

<a id="l12_r"></a>
### Cosa ti serve già sapere

<a id="r-l12-01"></a>
**Controllo lampo · R-L12-01**

Nel frame Ethernet viene prima il MAC di destinazione o quello di origine?

<details>
<summary>Riscontro</summary>

Prima la **destinazione**, poi l'**origine**. Rileggi [11.2 in L11](L11_ethernet_frame_mac.md#l11_2).

</details>

<a id="r-l12-02"></a>
**Controllo lampo · R-L12-02**

Chi riceve un frame con destinazione `ff:ff:ff:ff:ff:ff`?

<details>
<summary>Riscontro</summary>

**Tutti** i dispositivi della rete locale: è il **broadcast**. Rileggi [11.4 in L11](L11_ethernet_frame_mac.md#l11_4).

</details>

---

<a id="l12_2"></a>
## 12.2 Imparare: il MAC di origine

Uno switch ha una piccola rubrica interna, la **tabella MAC** (Cisco la chiama anche *CAM table*, dal tipo di memoria in cui è conservata). Ogni riga dice: «il MAC tal dei tali si trova dietro la porta tal dei tali».

All'accensione la tabella è **vuota**. Come si riempie? Con un'idea semplice: **ogni frame che arriva porta scritto chi l'ha mandato**. Il MAC di **origine** di un frame entrato dalla porta 3 è, per forza, un dispositivo che si raggiunge dalla porta 3.

Così, per **ogni** frame che riceve, lo switch:

1. legge il **MAC di origine** e la **porta** da cui il frame è entrato;
2. se la coppia non c'è, la **aggiunge** alla tabella; se c'è già, ne **rinfresca** il tempo; se il MAC c'era ma su un'altra porta (il dispositivo è stato spostato), **aggiorna** la porta.

Ecco la risposta a **P-L12-02**: è la **B**, il MAC di **origine**. Il MAC di destinazione (**A**) dice dove il frame vuole andare, non dove si trova qualcuno: lo switch lo usa per **decidere**, non per **imparare**. Nessuno deve scrivere niente nella configurazione (**C**): è il motivo per cui lo switch del tecnico ha funzionato appena acceso. E il router non c'entra (**D**): lo switch impara da solo.

**Dimenticare.** Una riga che non viene rinfrescata per un certo tempo viene **cancellata**: il dispositivo potrebbe essere stato spento o spostato. Sugli switch Cisco questo tempo (*aging time*) è di **300 secondi**, cioè 5 minuti, se non lo si cambia. Così la tabella resta aggiornata e non si riempie di dispositivi che non ci sono più.

<a id="q-l12-01"></a>
**Ferma e prova · Q-L12-01** · *scelta singola*

Un frame entra dalla porta 5 con origine `aa:aa:aa:00:00:05` e destinazione `bb:bb:bb:00:00:01`. Che cosa impara lo switch?

- **A.** Che `bb:bb:bb:00:00:01` si trova dietro la porta 5.
- **B.** Che `aa:aa:aa:00:00:05` si trova dietro la porta 5.
- **C.** Entrambe le cose.
- **D.** Nulla, finché il destinatario non risponde.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Il destinatario non è passato dalla porta 5: è il **mittente** che sta lì.
- **B.** Giusto: origine + porta di ingresso.
- **C.** Dal frame si impara solo il mittente.
- **D.** Lo switch impara subito, dal frame stesso.

</details>

---

<a id="l12_3"></a>
## 12.3 Decidere: inoltrare, filtrare, inondare

Dopo aver imparato, lo switch deve decidere che cosa fare del frame. Guarda il **MAC di destinazione** e consulta la tabella. I casi sono tre.

<a id="t-l12-01"></a>
**Tabella 12.1 · T-L12-01** · le decisioni dello switch

| Destinazione | Che cosa fa lo switch | Nome |
| --- | --- | --- |
| Unicast **presente** nella tabella, su una porta **diversa** da quella di ingresso | Manda il frame **solo** su quella porta | **inoltro** (*forwarding*) |
| Unicast presente nella tabella, sulla **stessa** porta di ingresso | **Scarta** il frame: il destinatario l'ha già ricevuto per un'altra via | **filtraggio** (*filtering*) |
| Unicast **assente** dalla tabella (*unknown unicast*), oppure **broadcast** (o multicast, salvo funzioni apposite) | Manda il frame su **tutte le porte tranne quella di ingresso** | **inondazione** (*flooding*) |

Ecco la risposta a **P-L12-01**: è la **C**. Lo switch non sa dove sia il PC del gestionale, quindi **inonda**: manda il frame ovunque tranne da dove è arrivato. Il PC del gestionale lo riceve; gli altri vedono che la destinazione non è il loro MAC e lo ignorano. Lo switch non scarta (**A**): la rete non funzionerebbe finché tutti non avessero parlato. Non trattiene il frame (**B**): non ha né il tempo né il posto per farlo. E non segnala errori (**D**): per lui non c'è nessun errore.

Quando il PC del gestionale **risponde**, il suo frame entra da una porta: lo switch impara dove si trova, e da quel momento i frame verso di lui vengono **inoltrati** solo lì. Dopo un breve scambio, la tabella contiene tutti i dispositivi che hanno parlato, e il flooding diventa raro.

Il caso del **filtraggio** sembra strano: come fa un destinatario a stare sulla stessa porta del mittente? Succede quando dietro una porta c'è **un altro switch** (o un vecchio hub) con più dispositivi: due PC collegati allo stesso switchino si parlano lì, e il frame che arriva comunque allo switch principale non deve tornare indietro.

> **Errore tipico · «Il flooding vuol dire che c'è un problema».** No: è il comportamento normale con un destinatario sconosciuto o con un broadcast. Diventa un problema solo se è continuo, per esempio perché la tabella è troppo piccola o perché c'è un anello di cavi fra switch (L30).

<a id="f-l12-01"></a>
**Figura 12.1**

![Uno switch con quattro dispositivi e la tabella MAC vuota. Il primo frame dal PC di Marta al gestionale fa imparare allo switch la posizione di Marta e viene inviato su tutte le altre porte. La risposta del gestionale fa imparare la sua posizione e va solo verso Marta. Da quel momento i frame fra i due vanno solo sulle porte giuste. Un broadcast viene sempre inviato su tutte le porte tranne quella di ingresso.](../figure/L12/F-L12-01.svg)

La tabella MAC si riempie frame dopo frame: il primo frame viene inondato, la risposta insegna allo switch dove sta il destinatario, i frame successivi vanno dritti.

<a id="q-l12-02"></a>
**Ferma e prova · Q-L12-02** · *scelta singola*

La tabella di uno switch è **completa e aggiornata**. Arriva un frame con destinazione `ff:ff:ff:ff:ff:ff`. Che cosa fa lo switch?

- **A.** Lo inoltra solo al router.
- **B.** Lo scarta, perché `ff:ff:ff:ff:ff:ff` non è nella tabella.
- **C.** Lo inonda su tutte le porte tranne quella di ingresso.
- **D.** Lo inonda su tutte le porte, compresa quella di ingresso.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Il broadcast è per tutti, non per il router.
- **B.** Il broadcast non viene mai imparato nella tabella (non è il MAC di origine di nessuno), ma non per questo viene scartato.
- **C.** Giusto: il broadcast viene sempre inondato, qualunque sia lo stato della tabella.
- **D.** Mai sulla porta di ingresso: il mittente non ha bisogno di ricevere il suo stesso frame.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a ripetere a voce le due regole: **impara** dall'origine, **decide** dalla destinazione.

---

<a id="l12_4"></a>
## 12.4 Passo passo: la tabella che si riempie

<a id="es-l12-01"></a>
**Esempio svolto · ES-L12-01** · quattro frame nel nuovo switch

Il nuovo switch è appena acceso. Per semplicità abbreviamo i MAC con le ultime due cifre.

| Porta | Dispositivo | MAC (abbreviato) |
| --- | --- | --- |
| 1 | PC di Marta | `…:5e` |
| 2 | PC del gestionale | `…:0c` |
| 3 | etichettatrice | `…:e7` |
| 8 | collegamento alla scatoletta | `…:01` (il router della scatoletta) |

**Frame 1:** dal PC di Marta (porta 1) al PC del gestionale (`…:0c`).

- *Impara:* `…:5e` → porta 1. Tabella: {5e→1}.
- *Decide:* `…:0c` è sconosciuto → **flooding** sulle porte 2, 3, 8 (e sulle altre porte con un cavo collegato).

**Frame 2:** il PC del gestionale (porta 2) risponde a Marta (`…:5e`).

- *Impara:* `…:0c` → porta 2. Tabella: {5e→1, 0c→2}.
- *Decide:* `…:5e` è sulla porta 1 → **inoltro** solo sulla porta 1.

**Frame 3:** l'etichettatrice (porta 3) manda un **broadcast**.

- *Impara:* `…:e7` → porta 3. Tabella: {5e→1, 0c→2, e7→3}.
- *Decide:* broadcast → **flooding** su tutte le porte tranne la 3.

**Frame 4:** il PC di Marta (porta 1) scrive di nuovo al gestionale.

- *Impara:* `…:5e` è già sulla porta 1: rinfresca il tempo.
- *Decide:* `…:0c` è sulla porta 2 → **inoltro** solo sulla porta 2.

**Il ragionamento in breve:** per ogni frame, due mosse nell'ordine. Prima **impara** (origine + porta), poi **decide** (destinazione: nota → inoltra o filtra; ignota o broadcast → inonda).

<a id="cg-l12-01"></a>
**Caso guidato · CG-L12-01** · continua tu

Riparti dalla tabella dopo il frame 4: {5e→1, 0c→2, e7→3}. Completa.

**Frame 5:** il router della scatoletta (porta 8) manda un frame al PC di Marta.

- *Impara:* **____** → porta **____**.
- *Decide:* **____** (inoltro / filtraggio / flooding) sulla porta o sulle porte **____**.

**Frame 6:** il PC del gestionale (porta 2) manda un frame alla stampante, che è sul Wi-Fi della scatoletta e ha MAC `…:9f`. Nessuno ha ancora visto passare un frame della stampante.

- *Impara:* **____**.
- *Decide:* **____** sulle porte **____**.

<details>
<summary>Riscontro</summary>

**Frame 5.** Impara `…:01` → porta **8**. Decide: `…:5e` è noto sulla porta 1 → **inoltro** solo sulla porta **1**.

**Frame 6.** Impara: `…:0c` è già sulla porta 2, rinfresca. Decide: `…:9f` è **sconosciuto** → **flooding** su **1, 3, 8** e sulle altre porte con un cavo collegato (tutte tranne la 2). Il frame arriva alla scatoletta dalla porta 8, e lei lo porta alla stampante sul Wi-Fi.

Quando la stampante risponderà, il suo frame arriverà allo switch dalla **porta 8**: lo switch scriverà `…:9f` → porta 8. Per lui la stampante sta «dietro» la porta 8, come la scatoletta. Non sa e non gli interessa che ci sia di mezzo il Wi-Fi.

</details>

<a id="ct-l12-01"></a>
**Caso tuo · CT-L12-01** · il PC che cambia scrivania

Marta stacca il suo PC dalla porta 1 e lo collega alla porta 6, perché ha cambiato scrivania. Subito dopo, il PC del gestionale le manda un frame. Che cosa succede, e quando la situazione si sistema da sola? Descrivi lo stato della tabella in ogni momento.

<details>
<summary>Soluzione</summary>

1. Il PC si stacca dalla porta 1. Molti switch, quando una porta va giù, **cancellano subito** le righe di quella porta; in quel caso `…:5e` sparisce dalla tabella e il frame del gestionale viene **inondato**, arrivando anche alla porta 6. Tutto funziona.
2. Se invece la riga `…:5e` → 1 fosse ancora presente (per esempio perché il PC non era collegato direttamente alla porta 1, ma attraverso un piccolo switch: quello resta acceso e la porta 1 non va giù), il frame verrebbe **inoltrato sulla porta 1**, dove Marta non c'è più, e andrebbe perso.
3. In ogni caso, appena il PC **manda un frame** dalla porta 6, lo switch **aggiorna** la riga: `…:5e` → 6. Da lì tutto torna normale.
4. Nel caso peggiore, se il PC restasse muto, la riga vecchia scadrebbe dopo **300 secondi**.

Una buona risposta cita l'aggiornamento della riga quando il PC parla dalla nuova porta. I computer, in pratica, mandano frame di continuo: la tabella si sistema in pochi secondi.

</details>

---

<a id="l12_5"></a>
## 12.5 Prima dello switch: l'hub

Prima degli switch, nelle reti locali c'era l'**hub**. Un hub è un **ripetitore a più porte**: tutto ciò che entra da una porta viene ripetuto su **tutte** le altre, sempre, come segnale elettrico. Non legge i MAC, non ha tabelle: lavora al livello 1.

Le conseguenze:

- tutti ricevono tutto: la rete è **un'unica strada condivisa**;
- se due dispositivi trasmettono insieme, i segnali si sovrappongono: è una **collisione**, e bisogna ritrasmettere. Per questo i dispositivi su un hub lavorano in **half duplex**: o parlano o ascoltano, a turno, con un meccanismo per gestire le collisioni (CSMA/CD);
- più dispositivi ci sono, più collisioni, più lentezza.

Lo switch ha cambiato tutto. Ogni porta è un collegamento **separato**, e il frame va solo dove serve. Con un dispositivo per porta e il **full duplex** (trasmettere e ricevere insieme, su coppie diverse del cavo o con tecniche apposite), le collisioni **spariscono**. Ogni porta da 1 Gbit/s ha il suo gigabit in ciascuna direzione.

<a id="t-l12-02"></a>
**Tabella 12.2 · T-L12-02** · hub e switch a confronto

| | Hub | Switch |
| --- | --- | --- |
| Livello | 1 (fisico) | 2 (collegamento dati) |
| Legge i MAC? | no | sì, origine e destinazione |
| Dove manda un frame | sempre su tutte le altre porte | solo dove serve (salvo flooding) |
| Duplex | half | full |
| Collisioni | sì, frequenti | no, con full duplex |
| Oggi | scomparso | ovunque |

Un'ultima parola di quel vocabolario: il **dominio di collisione** è l'insieme dei dispositivi le cui trasmissioni possono scontrarsi fra loro. Tutti i dispositivi collegati a un hub formano **un solo** dominio di collisione; ogni porta di uno switch è invece un dominio **a sé**, perché lo switch separa i collegamenti. La regola per contarli: **ogni cavo collegato a una porta di switch o di router è un dominio di collisione; un hub, con tutto ciò che ha attaccato, è un dominio solo.** Conta i cavi, non le porte: un cavo fra due switch, o fra uno switch e un router, occupa due porte ma è un dominio solo. E il cavo fra uno switch e un hub fa già parte del dominio dell'hub.

<a id="q-l12-05"></a>
**Ferma e prova · Q-L12-05** · *calcolo*

Uno switch ha 5 porte usate: su quattro c'è un PC, sulla quinta un vecchio hub con 3 PC. Quanti domini di collisione ci sono?

<details>
<summary>Riscontro</summary>

**Cinque**: uno per ogni cavo collegato allo switch. I 3 PC dell'hub e la porta dello switch a cui è collegato formano insieme **un** dominio, perché l'hub ripete tutto a tutti. Se hai risposto 7, hai contato un dominio per ogni PC; se hai risposto 8, hai contato tutti i cavi, come se l'hub fosse uno switch.

</details>

Perché parlarne, se gli hub non ci sono più? Perché all'esame e nelle discussioni tecniche torna il loro vocabolario: **collisione**, **half duplex**, **dominio di collisione**. E perché a volte un problema di **duplex** sbagliato (una parte in full, l'altra in half) produce sintomi da hub su una rete moderna: lo vedrai in L26.

<a id="q-l12-03"></a>
**Ferma e prova · Q-L12-03** · *scelta multipla (più risposte giuste)*

Quali affermazioni sono vere? Seleziona tutte le risposte corrette.

- **A.** Un hub ripete ogni segnale su tutte le altre porte.
- **B.** Uno switch impara i MAC di destinazione.
- **C.** Con un dispositivo per porta in full duplex non ci sono collisioni.
- **D.** Uno switch senza VLAN configurate inoltra i broadcast su tutte le porte tranne quella di ingresso.
- **E.** L'hub lavora al livello 2.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, D.**

- **A.** Corretta.
- **B.** Impara i MAC di **origine**; la destinazione la usa per decidere.
- **C.** Corretta.
- **D.** Corretta.
- **E.** L'hub lavora al livello 1: non legge i frame.

</details>

---

<a id="l12_6"></a>
## 12.6 Il dominio di broadcast

Un broadcast inondato da uno switch esce da tutte le altre porte. Se dietro una di queste c'è un altro switch, lui lo inonda a sua volta su tutte le sue altre porte. E così via: il broadcast raggiunge **ogni** dispositivo collegato, attraverso qualunque numero di switch.

L'insieme dei dispositivi raggiunti da un broadcast si chiama **dominio di broadcast**. Chi lo ferma? Il **router**: un router **non inoltra** i broadcast da una rete all'altra. Ogni porta di uno stesso router sta in un dominio di broadcast diverso.

Perché è importante? Perché ogni broadcast disturba **tutti**: ogni dispositivo deve riceverlo e aprirlo. In un ufficio con dieci dispositivi non è un problema; in una rete piatta con duemila dispositivi i broadcast diventano rumore di fondo che consuma banda e lavoro. Per questo le reti grandi si **dividono** in più domini di broadcast: con i router, e con le **VLAN** che vedrai in L27, che permettono di farlo anche dentro uno stesso switch. E il dominio di broadcast è anche, di solito, la **rete IP** che imparerai a calcolare da L13 in poi.

> **All'esame · Contare i domini.** Una domanda classica mostra uno schema con switch e router e chiede quanti domini di broadcast ci sono. Regola: con un solo router, i domini sono tanti quante le sue **interfacce usate**. Con più router, non sommare le interfacce: il collegamento fra due router occupa un'interfaccia su ciascuno, ma è **un dominio solo**. Per esempio, due router collegati fra loro, ognuno con uno switch, fanno **tre** domini, non quattro. Gli switch (senza VLAN) non dividono nulla. Due switch collegati fra loro e a un'unica porta di router formano **un** dominio.

<a id="f-l12-02"></a>
**Figura 12.2**

![Un router separa due gruppi di switch e PC. Un broadcast inviato da un PC del primo gruppo raggiunge tutti i dispositivi del primo gruppo, attraversando entrambi gli switch, ma si ferma al router e non raggiunge il secondo gruppo.](../figure/L12/F-L12-02.svg)

Il broadcast attraversa gli switch ma si ferma al router: ogni porta di questo router sta in un dominio di broadcast diverso.

<a id="q-l12-04"></a>
**Ferma e prova · Q-L12-04** · *calcolo*

Un router ha **tre** interfacce in uso. Sulla prima ci sono due switch collegati fra loro; sulla seconda un solo switch; sulla terza un collegamento diretto a un altro router. Quanti domini di broadcast vedi? (Nessuna VLAN.)

<details>
<summary>Riscontro</summary>

**Tre**: uno per ogni interfaccia del router in uso. I due switch sulla prima interfaccia formano un solo dominio; anche il collegamento fra i due router è un dominio, piccolo, con due soli membri.

</details>

---

<a id="l12_7"></a>
## 12.7 La tabella MAC in Packet Tracer

Sugli switch Cisco la tabella MAC si legge con il comando **`show mac address-table`**. È il tuo primo comando su un apparato Cisco: in L24 imparerai per bene come funziona la riga di comando; qui basta sapere dove scriverlo.

<a id="a-l12-01"></a>
**Attività · A-L12-01** · guardare lo switch che impara

1. Apri `L02_primo_lab.pkt`. Ci sono PC0, PC1 e PC2 collegati allo switch (se nella tua versione del file manca PC2, va bene lo stesso). Qui supponiamo che sia un 2960, come suggerito in L02; con un altro modello i nomi delle porte possono cambiare.
2. Clicca sullo switch, apri la scheda **CLI** e premi Invio finché compare il prompt `Switch>`.
3. Scrivi `show mac address-table` e premi Invio. Annota quante righe vedi.
4. Da PC0 lancia `ping 192.168.1.11`.
5. Torna nella CLI dello switch e ripeti `show mac address-table`. Annota le righe nuove: MAC e porta.
6. Confronta i MAC con quelli dei PC: su ogni PC, nella scheda **Desktop → Command Prompt**, il comando `ipconfig /all` mostra il *Physical Address*.

<details>
<summary>Che cosa aspettarsi</summary>

Al punto 3 la tabella può essere vuota, o contenere già qualche riga se i PC hanno mandato frame di servizio. Dopo il ping vedrai almeno due righe come queste (i MAC e le porte saranno diversi nel tuo laboratorio):

```
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.4290.1a3b    DYNAMIC     Fa0/1
   1    0060.2f84.7c11    DYNAMIC     Fa0/2
```

Come si legge:

- **Vlan**: la VLAN della porta. Per ora sempre 1, quella predefinita; il significato in L27.
- **Mac Address**: il formato Cisco, tre gruppi di quattro cifre separati da punti. `0001.4290.1a3b` è lo stesso indirizzo di `00:01:42:90:1a:3b`.
- **Type**: **DYNAMIC** vuol dire imparato dai frame, come in questa lezione. Esistono anche righe **STATIC**, scritte a mano o messe lì dallo switch stesso.
- **Ports**: la porta, per esempio **Fa0/1** (FastEthernet, modulo 0, porta 1). Il modello 2960-24TT ha 24 porte FastEthernet e due porte Gigabit: di solito le vedi come Fa0/1–Fa0/24 e Gi0/1–Gi0/2.

Se aspetti più di 5 minuti senza traffico e ripeti il comando, le righe possono sparire: è l'invecchiamento di 300 secondi. In Packet Tracer il tempo della simulazione può scorrere in modo diverso da quello reale.

</details>

---

<a id="l12_8"></a>
## 12.8 Spiegalo con parole tue

<a id="e-l12-01"></a>
**Spiegalo con parole tue · E-L12-01** · *risposta aperta*

Rispondi alla domanda di Marta in 5–7 righe: «Come fa lo switch a sapere dove sta la stampante e dove sta il PC del gestionale, se nessuno gliel'ha detto?». Usa le parole origine, tabella e inonda.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che lo switch **impara** dal MAC di **origine** di ogni frame e dalla porta da cui entra, costruendo una **tabella**;
- spiega che, se non conosce ancora il destinatario, **inonda** il frame su tutte le porte tranne quella di ingresso;
- dice che dopo qualche scambio conosce tutti e manda i frame solo dove serve.

**Esempio:** «Ogni frame porta scritta la sua origine, cioè chi l'ha mandato. Quando un frame del gestionale entra dalla porta 2, lo switch annota nella sua tabella: "il gestionale sta sulla porta 2". All'inizio non sa niente: se deve consegnare un frame a qualcuno che non conosce, lo inonda, cioè lo manda su tutte le altre porte, e lascia che il destinatario lo riconosca. Appena quello risponde, lo switch impara anche la sua posizione. Dopo pochi secondi conosce tutti, e ogni frame va solo sulla porta giusta.»

</details>

---

<a id="l12_r2"></a>
## Riepilogo

- Lo switch **impara** dal **MAC di origine** e dalla porta di ingresso; costruisce la **tabella MAC** (o CAM). Le righe non rinfrescate scadono dopo **300 s** (predefinito Cisco).
- Lo switch **decide** dal **MAC di destinazione**:
  - noto su un'altra porta → **inoltro** solo lì;
  - noto sulla stessa porta di ingresso → **filtraggio** (scarta);
  - sconosciuto (*unknown unicast*) o **broadcast** → **flooding** su tutte le porte tranne quella di ingresso.
- Lo switch non **impara** mai il broadcast (non è il MAC di origine di nessuno) e lo inonda sempre. Su alcuni switch Cisco la tabella mostra una riga `ffff.ffff.ffff` di tipo **STATIC** con porta CPU: l'ha messa lo switch stesso, non è stata imparata.
- **Hub**: livello 1, ripete tutto ovunque, half duplex, collisioni, un solo **dominio di collisione**. **Switch**: livello 2, full duplex, niente collisioni, un dominio di collisione per ogni cavo collegato.
- **Dominio di broadcast**: i dispositivi raggiunti da un broadcast. Gli switch lo estendono, il **router** lo ferma; le VLAN (L27) lo dividono.
- `show mac address-table`: colonne **Vlan**, **Mac Address** (formato `xxxx.xxxx.xxxx`), **Type** (DYNAMIC/STATIC), **Ports**.

---

<a id="l12_v"></a>
## 12.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L08, L10 e L11. Annota la sicurezza, poi controlla nel paragrafo 12.10.

<a id="v-l12-01"></a>
### V-L12-01 · scelta singola

Che cosa usa lo switch per **riempire** la tabella MAC?

- **A.** Il MAC di destinazione e la porta di uscita.
- **B.** Il MAC di origine e la porta di ingresso.
- **C.** L'indirizzo IP di origine.
- **D.** Il campo Tipo del frame.

<a id="v-l12-02"></a>
### V-L12-02 · scenario

Tabella di uno switch: {`…:11` → Fa0/1, `…:22` → Fa0/2}. Arriva da Fa0/3 un frame con origine `…:33` e destinazione `…:44`. Che cosa impara lo switch, e su quali porte invia il frame? (Lo switch ha 4 porte con un cavo collegato: Fa0/1–Fa0/4.)

<a id="v-l12-03"></a>
### V-L12-03 · scenario

Stessa tabella, dopo il frame di V-L12-02. Arriva da Fa0/1 un frame con origine `…:11` e destinazione `…:22`. Che cosa fa lo switch?

<a id="v-l12-04"></a>
### V-L12-04 · riordino

Metti in ordine le operazioni dello switch quando riceve un frame.

- **A.** Cerca il MAC di destinazione nella tabella.
- **B.** Riceve il frame da una porta.
- **C.** Inoltra, filtra o inonda.
- **D.** Aggiunge o rinfresca la riga del MAC di origine.

<a id="v-l12-05"></a>
### V-L12-05 · vero o falso, con motivazione

«Uno switch appena acceso, con la tabella vuota, non riesce a consegnare frame finché il tecnico non lo configura.»

<a id="v-l12-06"></a>
### V-L12-06 · lettura di un output

Il tecnico ha ricostruito l'ufficio in Packet Tracer, con uno switch 2960 al posto dello switchino, e legge questa tabella:

```
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    a45e.600b.3c9f    DYNAMIC     Gi0/1
   1    3e91.c257.081d    DYNAMIC     Gi0/1
   1    001a.2b3c.4d5e    DYNAMIC     Fa0/4
```

Due MAC diversi sono sulla stessa porta Gi0/1. Che cosa c'è, probabilmente, dietro quella porta? Che cosa sono i primi due indirizzi, se li confronti con l'Officina Rossi (L05 e L11)?

<a id="v-l12-07"></a>
### V-L12-07 · calcolo

Due switch sono collegati fra loro, e uno dei due è collegato a una porta di un router. Sull'altra porta del router c'è un terzo switch. Quanti domini di broadcast ci sono? (Nessuna VLAN.)

<a id="v-l12-08"></a>
### V-L12-08 · ripasso L11 · scelta singola

Quale MAC **non** può mai comparire nella tabella di uno switch come indirizzo imparato?

- **A.** `00:1a:2b:3c:4d:5e`
- **B.** `3e:91:c2:57:08:1d`
- **C.** `ff:ff:ff:ff:ff:ff`
- **D.** `a4:5e:60:0b:3c:9f`

<a id="v-l12-09"></a>
### V-L12-09 · ripasso L10 · scelta singola

Lo switch gestito che l'officina comprerà più avanti avrà due porte SFP. Per collegarci il magazzino a 120 m, a 1 Gbit/s su multimodale, che moduli servono?

- **A.** Due SFP 1000BASE-SX.
- **B.** Due SFP+ 10GBASE-LR.
- **C.** Un SFP 1000BASE-SX e un 1000BASE-LX.
- **D.** Nessuno: le porte SFP accettano direttamente l'RJ-45.

<a id="v-l12-10"></a>
### V-L12-10 · ripasso L08 · scelta singola

In un campus a tre livelli, a quale livello sono collegati gli switch come quello dell'officina, a cui arrivano i PC?

- **A.** Nucleo (core)
- **B.** Distribuzione
- **C.** Accesso
- **D.** Spine

---

<a id="l12_s"></a>
## 12.10 Soluzioni ragionate

<a id="s-v-l12-01"></a>
### Soluzione V-L12-01

**Risposta corretta: B.**

- **A.** La destinazione serve a decidere, non a imparare.
- **B.** Corretta.
- **C.** Lo switch lavora con i MAC, al livello 2; non guarda gli IP per imparare.
- **D.** Il Tipo dice che cosa c'è dentro, non chi l'ha mandato.

<a id="s-v-l12-02"></a>
### Soluzione V-L12-02

*Impara* `…:33` → Fa0/3. *Decide*: `…:44` è sconosciuto → **flooding** su **Fa0/1, Fa0/2, Fa0/4** (tutte tranne Fa0/3). Tabella: {11→Fa0/1, 22→Fa0/2, 33→Fa0/3}.

<a id="s-v-l12-03"></a>
### Soluzione V-L12-03

*Impara*: rinfresca `…:11` → Fa0/1. *Decide*: `…:22` è noto su **Fa0/2**, diversa dalla porta di ingresso → **inoltro** solo su Fa0/2.

<a id="s-v-l12-04"></a>
### Soluzione V-L12-04

**Ordine corretto: B, D, A, C**: riceve, impara dall'origine, cerca la destinazione, decide.

<a id="s-v-l12-05"></a>
### Soluzione V-L12-05

**Falso.** Con la tabella vuota lo switch **inonda** i frame con destinazione sconosciuta: arrivano comunque a destinazione. Intanto impara dai MAC di origine. Nessuna configurazione è necessaria perché uno switch faccia il suo lavoro di base: è ciò che è successo al tecnico in 12.1.

<a id="s-v-l12-06"></a>
### Soluzione V-L12-06

Dietro Gi0/1 ci sono **più dispositivi**: con ogni probabilità un altro apparato che ne raccoglie diversi, per esempio la scatoletta del provider con il suo Wi-Fi. I primi due MAC sono infatti quelli della **stampante** (`a4:5e:60:0b:3c:9f`, l'etichetta di L05) e del **telefono di Marta** (`3e:91:c2:57:08:1d`, il MAC casuale di ES-L11-01), entrambi sul Wi-Fi della scatoletta. Lo switch li vede «dietro» la porta che lo collega alla scatoletta.

<a id="s-v-l12-07"></a>
### Soluzione V-L12-07

**Due.** I due switch collegati fra loro e alla prima porta del router formano un dominio; il terzo switch, sull'altra porta del router, ne forma un secondo.

<a id="s-v-l12-08"></a>
### Soluzione V-L12-08

**Risposta corretta: C.**

- **A.** Un MAC unicast universale: può comparire.
- **B.** Un MAC unicast locale (casuale): può comparire.
- **C.** Corretta: la tabella si riempie con i MAC di **origine**, e il broadcast non è mai un'origine (L11).
- **D.** Il MAC della stampante: può comparire.

Rileggi [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

<a id="s-v-l12-09"></a>
### Soluzione V-L12-09

**Risposta corretta: A.**

- **A.** Corretta: 1 Gbit/s su multimodale, 120 m ben dentro i circa 550 m, due moduli uguali.
- **B.** 10 Gbit/s e monomodale: non è ciò che serve, e un SFP+ non è il formato richiesto.
- **C.** I due capi devono combaciare.
- **D.** Le porte SFP richiedono un modulo; esistono moduli SFP con RJ-45, ma per il rame, e il magazzino è a 120 m.

Rileggi [10.6 in L10](L10_fibra_e_moduli.md#l10_6).

<a id="s-v-l12-10"></a>
### Soluzione V-L12-10

**Risposta corretta: C.**

- **A.** Il nucleo collega le distribuzioni fra loro.
- **B.** La distribuzione raccoglie gli switch di accesso.
- **C.** Corretta: gli switch a cui si collegano i dispositivi sono di accesso.
- **D.** Spine è un termine delle architetture spine-leaf dei data center.

Rileggi [8.5 in L08](L08_dispositivi_e_topologie.md#l08_5).

---

<a id="l12_k"></a>
## 12.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L12-01 | Da che cosa impara lo switch? | Dal MAC di origine e dalla porta di ingresso |
| K-L12-02 | Su che cosa decide lo switch? | Sul MAC di destinazione |
| K-L12-03 | Che cosa fa con un unicast sconosciuto? | Flooding: tutte le porte tranne quella di ingresso |
| K-L12-04 | Che cosa fa con un broadcast? | Flooding, sempre |
| K-L12-05 | Che cos'è il filtraggio? | Scartare un frame il cui destinatario sta sulla stessa porta di ingresso |
| K-L12-06 | Aging time predefinito sugli switch Cisco? | 300 secondi |
| K-L12-07 | Hub contro switch? | Hub: livello 1, ripete ovunque, half duplex, collisioni. Switch: livello 2, inoltro mirato, full duplex |
| K-L12-08 | Chi ferma un broadcast? | Il router (e le VLAN lo dividono) |
| K-L12-09 | Comando per leggere la tabella MAC? | `show mac address-table` |
| K-L12-10 | Che cos'è un dominio di collisione, e come si contano? | I dispositivi le cui trasmissioni possono scontrarsi. Ogni cavo collegato a una porta di switch o router è un dominio (un cavo fra due apparati conta una volta sola); un hub con tutto ciò che ha attaccato è un dominio solo |

---

<a id="l12_f"></a>
## Fonti della lezione

- IEEE Std 802.1Q-2022, *Bridges and Bridged Networks*, clausola 8: apprendimento, inoltro, filtraggio, invecchiamento.
- RFC 4188, *Definitions of Managed Objects for Bridges*, oggetto `dot1dTpAgingTime`: 300 secondi è il valore raccomandato da IEEE 802.1D-1998. <https://www.rfc-editor.org/rfc/rfc4188.txt>.
- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*: half e full duplex, CSMA/CD.
- Cisco, *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)*, tabella degli indirizzi MAC (aging time predefinito), e *Consolidated Platform Command Reference, Cisco IOS Release 15.2(7)E* (formato di `show mac address-table`).
- Cisco, *Catalyst 2960 Switch Hardware Installation Guide*, *Product Overview*: porte del 2960-24TT-L. <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/hardware/installation/guide/2960_hg/higover.html>.
- Cisco Networking Academy, Packet Tracer: porte del modello 2960 da verificare sulla versione in uso.
- Cisco, programma ufficiale dell'esame 200-301 v2.0.

Il comportamento alla caduta di una porta (cancellazione immediata delle righe) è frequente, ma non è garantito su ogni apparato. L'output di `show mac address-table` è d'esempio: MAC e porte sono inventati, la forma è quella dei Catalyst.

---

[← Lezione 11 · Ethernet: il frame e il MAC](L11_ethernet_frame_mac.md) · [Indice](../README.md#indice) · [Lezione 13 · IPv4: indirizzo, maschera e gateway →](L13_ipv4.md)
