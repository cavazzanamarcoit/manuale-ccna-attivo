<a id="l30"></a>
# Lezione 30 · Perché servono STP e la root

*Parte IV · Le mani sugli apparati*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratorio compreso. La pausa naturale è dopo il paragrafo 30.5. |
| **Ti serve** | Quaderno, matite di due colori. Per il paragrafo 30.8, Packet Tracer. |
| **Prima di questa lezione** | [L12 Come uno switch impara e inoltra](L12_switch.md) (inondazione e tabella MAC) e [L28 Trunk 802.1Q](L28_trunk.md) (il collegamento fra switch che porta più VLAN). |
| **Esame CCNA v2.0** | 2.5.a: root bridge, root port e gli altri nomi delle porte. È la base di tutto l'obiettivo 2.5 (Rapid PVST+), che completi in L31. |

**Alla fine di questa lezione saprai:**

1. spiegare i tre danni di un anello di switch: **tempesta di broadcast**, **tabella MAC instabile**, **frame duplicati**;
2. leggere un **bridge ID** (priorità, extended system ID, MAC) e prevedere quale switch diventa **root**;
3. calcolare il **costo di percorso** verso la root, con i costi corti e lunghi;
4. trovare la **root port** di ogni switch, la **designated port** di ogni collegamento e la porta **bloccata**, spareggi compresi;
5. spiegare gli stati del vecchio STP e perché una porta nuova resta arancione per **circa 30 secondi**.

---

<a id="l30_1"></a>
## 30.1 Il problema di oggi: il cavo «di sicurezza» che spegne una porta

Sul banco di prova arriva il terzo switch, `SW3-OFFICINA`: un Catalyst compatto che, a migrazione fatta, starà nell'area dei ponti sollevatori, vicino alla stazione di diagnosi. Lo colleghi a `SW1-UFFICIO` con un trunk, come hai imparato in L28: la `Fa0/23` di SW1, che in L29 avevi lasciato parcheggiata e spenta proprio per questo, alla `Gi0/1` di SW3.

Il tecnico guarda lo schema e scuote la testa. «Se quel cavo si rompe, l'officina resta isolata. Mettiamone un secondo, da `SW2-MAGAZZINO` a SW3: un cavo di sicurezza.» Colleghi la `Fa0/23` di SW2 alla `Gi0/2` di SW3 e configuri anche quella come trunk. Ora i tre switch formano un **triangolo**.

Per circa mezzo minuto le spie delle porte nuove restano arancioni, poi diventano verdi. Ora sono verdi tutte le spie tranne una. E quella non è sul cavo nuovo: è la `Gi0/1` di SW2, il collegamento **da 1 Gbit/s** con l'ufficio, che fino a ieri funzionava benissimo.

Marta passa con il caffè. «Avete messo un cavo in più e se n'è spento un altro? Mi sembra un pessimo affare.»

> «Meglio una porta spenta che tutto bloccato», risponde il tecnico. «Se in un triangolo di switch tutte le porte inoltrassero, la rete si fermerebbe in pochi secondi. Ma su quale porta spegnere, lo switch ha fatto una scelta che non mi piace. Spiegale tu perché.»

Oggi scopri il protocollo che ha deciso quale porta spegnere, lo **Spanning Tree Protocol** (STP), e impari a rifare i suoi calcoli a mano. In L31 lo convincerai a scegliere meglio.

<a id="l30_p"></a>
### Prova a indovinare

<a id="p-l30-01"></a>
**Prova a indovinare · P-L30-01** · *previsione*

Immagina il triangolo **senza** nessuna porta spenta. Un PC collegato a SW1 manda un broadcast. Che cosa succede?

- **A.** Ogni dispositivo lo riceve una volta, e lì finisce.
- **B.** Il broadcast gira nel triangolo all'infinito e, con quelli che arrivano dopo, satura la rete.
- **C.** Lo switch che lo vede tornare lo riconosce e lo scarta.
- **D.** Dopo un certo numero di passaggi, il TTL lo elimina.

<a id="p-l30-02"></a>
**Prova a indovinare · P-L30-02** · *previsione*

Come sceglie STP quale porta spegnere?

- **A.** Spegne la porta collegata per ultima.
- **B.** Spegne sempre il collegamento più lento.
- **C.** Prima elegge uno switch di riferimento; poi ognuno tiene la strada più economica verso di lui e spegne il resto.
- **D.** A caso, ma una volta sola.

Le risposte arriveranno nei paragrafi 30.2 e 30.4.

<a id="l30_r"></a>
### Cosa ti serve già sapere

<a id="r-l30-01"></a>
**Controllo lampo · R-L30-01**

Che cosa fa uno switch con un frame broadcast? E con un frame unicast per un MAC che non ha in tabella?

<details>
<summary>Riscontro</summary>

In entrambi i casi lo **inonda**: lo manda su tutte le porte tranne quella da cui è entrato. Rileggi [12.3 in L12](L12_switch.md#l12_3).

</details>

<a id="r-l30-02"></a>
**Controllo lampo · R-L30-02**

Che cosa impara uno switch da un frame che entra dalla porta 7?

<details>
<summary>Riscontro</summary>

Che il **MAC di origine** del frame si trova dietro la porta 7. Se lo aveva già imparato su un'altra porta, **aggiorna** la riga. Rileggi [12.2 in L12](L12_switch.md#l12_2).

</details>

<a id="r-l30-03"></a>
**Controllo lampo · R-L30-03**

A che cosa serve il TTL di un pacchetto IPv4, e chi lo diminuisce?

<details>
<summary>Riscontro</summary>

Evita che un pacchetto giri per sempre: **ogni router** lo diminuisce di 1 e scarta il pacchetto quando arriva a 0. Rileggi [21.2 in L21](L21_icmp_ping_traceroute.md#l21_2).

</details>

---

<a id="l30_2"></a>
## 30.2 Quando un cavo in più fa danni

L'idea del tecnico è giusta: due strade sono meglio di una. Si chiama **ridondanza** (*redundancy*): se un cavo o uno switch si guasta, il traffico passa dall'altra parte. Il guaio è che, fra switch, due strade fra gli stessi punti formano un **anello** (*loop*), e un anello di livello 2 produce tre danni.

**1. La tempesta di broadcast** (*broadcast storm*). Il PC manda un broadcast a SW1. SW1 lo inonda: una copia va a SW2, una a SW3. SW2 inonda la sua copia anche verso SW3; SW3 inonda la sua verso SW2. Ognuno rimanda le copie che riceve, e due copie fanno il giro del triangolo in senso opposto, **per sempre**. Peggio: a ogni giro tutti i PC ricevono di nuovo le stesse copie, e ogni **nuovo** broadcast (un PC ne manda di continuo, per esempio le richieste ARP di L20) ne aggiunge altre due che non si fermano più. In pochi secondi i collegamenti sono pieni di broadcast, la CPU degli switch è sommersa e nessuno riesce più a lavorare.

Perché nessuno le ferma? Perché il frame Ethernet **non ha un TTL**. Il TTL sta nel pacchetto IP e lo guardano i router (L21): uno switch non lo legge e non lo diminuisce. E uno switch non ricorda i frame che ha già visto: per lui ogni copia è un frame nuovo.

Ecco la risposta a **P-L30-01**: è la **B**. La **A** varrebbe senza anelli: è proprio quello che STP ripristina. La **C** attribuisce allo switch una memoria che non ha: decide frame per frame, senza storia. La **D** confonde i livelli: il TTL esiste nel pacchetto IP, non nel frame, e comunque nessuno switch lo diminuirebbe.

**2. La tabella MAC instabile** (*MAC flapping*). Le copie del broadcast arrivano a SW3 una volta dalla `Gi0/1` e una volta dalla `Gi0/2`, sempre con lo stesso MAC di origine, quello del PC. SW3 impara il PC prima su una porta, poi sull'altra, poi di nuovo sulla prima: la riga **salta** in continuazione. Le risposte destinate al PC vanno a finire sulla porta sbagliata. Molti switch Cisco se ne accorgono e lo scrivono nel log, con un messaggio come questo:

```
%SW_MATM-4-MACFLAP_NOTIF: Host 001a.2b3c.4d5e in vlan 10 is flapping between port Gi0/1 and port Gi0/2
```

**3. I frame duplicati.** Un frame unicast per un MAC che gli switch non hanno ancora in tabella viene inondato: il destinatario ne riceve una copia da una strada e una dall'altra. Molti programmi non si aspettano doppioni e si confondono.

<a id="f-l30-01"></a>
**Figura 30.1**

![Tre switch collegati a triangolo, senza porte bloccate. Un broadcast inviato da un PC viene inoltrato in entrambe le direzioni dell'anello e continua a girare, perché il frame Ethernet non ha un contatore di vita. Ogni nuovo broadcast aggiunge altre copie, che saturano i collegamenti, e la tabella MAC di uno switch cambia continuamente porta per lo stesso indirizzo.](../figure/L30/F-L30-01.svg)

Senza STP, un solo broadcast entra nel triangolo e non ne esce più: due copie girano nei due sensi, e ogni nuovo broadcast ne aggiunge altre.

<a id="q-l30-01"></a>
**Ferma e prova · Q-L30-01** · *scelta multipla (più risposte giuste)*

Quali sono conseguenze di un anello fra switch senza STP? Seleziona tutte le risposte corrette.

- **A.** I broadcast girano senza fine e saturano i collegamenti.
- **B.** Lo stesso MAC viene imparato a turno su porte diverse.
- **C.** Un host può ricevere due copie dello stesso frame.
- **D.** I router dell'anello scartano i frame quando il TTL arriva a 0.
- **E.** Gli switch spengono da soli il cavo più lento.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, C.**

- **A.** Corretta: è la tempesta di broadcast.
- **B.** Corretta: è l'instabilità della tabella MAC.
- **C.** Corretta: i frame duplicati.
- **D.** Nell'anello ci sono switch, non router; e il frame non ha TTL.
- **E.** Senza STP nessuno spegne niente: è proprio il problema.

</details>

> **Nel mondo reale · L'anello sotto la scrivania.** La tempesta più comune non nasce da un progetto sbagliato, ma da un cavo: qualcuno collega le due estremità di una patch allo stesso piccolo switch sotto la scrivania, o due prese a muro dello stesso ufficio fra loro. Un minuto dopo «non va più niente», in tutto il piano. In L31 vedrai le difese che chiudono la porta prima che succeda.

---

<a id="l30_3"></a>
## 30.3 L'idea di STP: un albero dentro il triangolo

La soluzione l'ha trovata nel 1985 Radia Perlman, ed è diventata lo standard **IEEE 802.1D**: lo **Spanning Tree Protocol** (STP). L'idea è semplice da dire.

- Gli switch si scambiano piccoli messaggi e si mettono d'accordo su un **albero** (*tree*): un insieme di collegamenti che **tocca tutti gli switch** (*spanning*, «che si estende su tutto») ma **senza anelli**, cioè con **una sola strada** fra due punti qualsiasi.
- Le porte che chiuderebbero un anello vengono messe in **blocco** (*blocking*): restano accese e collegate, ascoltano, ma non inoltrano i frame degli utenti.
- Se un collegamento dell'albero si guasta, gli switch se ne accorgono e **sbloccano** una porta di riserva. La ridondanza c'è ancora: è solo tenuta in panchina.

È esattamente ciò che hai visto sul banco: tre cavi, un albero di due, una porta arancione.

**I messaggi di STP** si chiamano **BPDU** (*Bridge Protocol Data Unit*; *bridge* è il vecchio nome dello switch, e lo trovi ancora in tutti i comandi). Viaggiano in frame multicast che gli switch non inoltrano come i frame normali: li leggono e li elaborano. Una BPDU dice, in sostanza: «secondo me la root è questo switch; io la raggiungo con questo costo; io sono questo switch, e ti parlo da questa porta». Nel vecchio STP la root ne manda una ogni **2 secondi** (il tempo di *hello*), e gli altri la ripetono verso valle aggiornando i propri dati.

Il calcolo dell'albero avviene in tre passi, che vedrai uno per paragrafo:

1. si elegge lo switch di riferimento, la **root** (*root bridge*);
2. ogni altro switch sceglie la sua porta migliore verso la root, la **root port**;
3. su ogni collegamento si sceglie chi inoltra, la **designated port**; le porte rimaste vengono **bloccate**.

> **Sotto il cofano · Una root per ogni VLAN.** Lo standard 802.1D originale calcolava un albero solo per tutta la rete. Cisco, sugli switch con le VLAN, calcola un albero **separato per ogni VLAN**, con BPDU separate sui trunk. È il **PVST+** (*Per-VLAN Spanning Tree Plus*), il modo predefinito del 2960 del laboratorio. I Catalyst recenti con IOS XE partono invece in **Rapid PVST+**, la versione veloce che vedrai in L31: anche lì c'è un albero per VLAN. Così VLAN diverse possono avere root diverse e usare cavi diversi. Le BPDU dello standard vanno all'indirizzo multicast `0180.c200.0000`; quelle di PVST+ e Rapid PVST+ per le VLAN diverse dalla 1 vanno a `0100.0ccc.cccd`. Nel resto della lezione calcoliamo l'albero della **VLAN 10**: per le altre il ragionamento è lo stesso.

---

<a id="l30_4"></a>
## 30.4 Chi comanda: il bridge ID e l'elezione della root

Ogni switch ha un'identità per STP, il **bridge ID** (BID), lungo 8 byte. È fatto di due parti:

- la **priorità** (*bridge priority*), 2 byte, scelta dall'amministratore; il valore predefinito è **32768**;
- il **MAC** dello switch, 6 byte: un indirizzo della sua scheda di base, diverso per ogni apparato.

Con PVST+ c'è un dettaglio in più. I 2 byte della priorità sono divisi: i primi **4 bit** sono la priorità vera e propria, gli altri **12 bit** contengono il **numero della VLAN**, l'*extended system ID* (estensione dell'ID di sistema). Così lo stesso switch ha un BID diverso per ogni VLAN, senza consumare un MAC per VLAN. Due conseguenze pratiche:

- la priorità si può impostare solo a **multipli di 4096** (i 4 bit alti valgono 4096, 8192, 16384 e 32768): da 0 a 61440, **16 valori** possibili;
- la priorità che vedi negli output è **priorità + numero di VLAN**: per la VLAN 10, con il valore predefinito, `32768 + 10 = 32778`.

<a id="f-l30-02"></a>
**Figura 30.2**

![Il bridge ID è lungo 64 bit: 4 bit di priorità, che valgono 32768 per impostazione, 12 bit con il numero di VLAN, qui 10, e 48 bit con il MAC dello switch. Priorità e VLAN sommate danno 32778.](../figure/L30/F-L30-02.svg)

Il bridge ID di SW1 nella VLAN 10: 4 bit di priorità, 12 bit di VLAN, 48 bit di MAC.

**L'elezione.** Vince lo switch con il **bridge ID più basso**. Il confronto è come quello fra due numeri scritti per intero: prima la **priorità** (con la VLAN), e solo a parità di priorità il **MAC**, cifra per cifra.

All'accensione ogni switch si crede root e manda BPDU in cui nomina sé stesso. Quando riceve una BPDU che nomina una root **migliore** (con BID più basso), smette di proclamarsi root, accetta quella e la ripete. In pochi secondi resta una sola root, la stessa per tutti.

<a id="t-l30-01"></a>
**Tabella 30.1 · T-L30-01** · i tre switch del banco di prova, VLAN 10, valori predefiniti

| Switch | Priorità + VLAN | MAC | Chi vince |
| --- | --- | --- | --- |
| `SW1-UFFICIO` | 32778 | `5c5a.c7d1.8a00` | |
| `SW2-MAGAZZINO` | 32778 | `5c5a.c7d1.9b00` | |
| `SW3-OFFICINA` | 32778 | `0026.0b5e.4300` | **root**: priorità uguali, MAC più basso |

Le priorità sono uguali, quindi decide il MAC: `0026…` è più basso di `5c5a…` (la prima cifra, 0 contro 5, basta). **La root è SW3-OFFICINA**, lo switch compatto dell'officina: non il più grande, non il più veloce, non il più centrale. Solo quello con il MAC più basso. E il MAC non dice niente di quanto uno switch sia adatto a fare da root: potrebbe toccare al **più vecchio e lento** della rete.

Ecco la risposta a **P-L30-02**: è la **C**. STP non guarda l'ordine dei collegamenti (**A**) né decide a caso (**D**). E non spegne «il cavo più lento» (**B**): la velocità entra nel calcolo attraverso i costi, ma solo **dopo** l'elezione della root, e infatti sul banco di prova è finito spento proprio il cavo più veloce. Fra poco vedi perché.

> **Errore tipico · «La root la fa lo switch più potente».** No: STP non sa quanto è potente uno switch. Vince il BID più basso, e con le priorità predefinite decide il MAC. Per questo un buon progetto **non lascia** l'elezione al caso: sceglie la root abbassando la priorità (L31).

<a id="q-l30-02"></a>
**Ferma e prova · Q-L30-02** · *calcolo*

Uno switch ha priorità 4096 e il suo `show spanning-tree` riguarda la VLAN 20. Quale numero compare come priorità nel bridge ID? E con la priorità predefinita?

<details>
<summary>Riscontro</summary>

**4116** (4096 + 20) e **32788** (32768 + 20). Il numero di VLAN si somma sempre alla priorità impostata.

</details>

<a id="q-l30-03"></a>
**Ferma e prova · Q-L30-03** · *scelta singola*

Tre switch nella VLAN 1. Quale diventa root?

| Switch | Priorità + VLAN | MAC |
| --- | --- | --- |
| X | 32769 | `0001.0000.0001` |
| Y | 24577 | `00d0.ba11.2233` |
| Z | 24577 | `00d0.ba11.2230` |

- **A.** X, perché ha il MAC più basso.
- **B.** Y, perché il suo MAC finisce con una cifra più alta.
- **C.** Z, perché a parità di priorità ha il MAC più basso.
- **D.** Nessuno: con priorità diverse l'elezione non si conclude.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Il MAC conta solo a parità di priorità: X ha la priorità più alta (32769), quindi è escluso.
- **B.** Vince il BID più **basso**, non il più alto.
- **C.** Corretta: Y e Z hanno la stessa priorità, e `…2230` è più basso di `…2233`.
- **D.** Le priorità diverse decidono anzi più in fretta: vince la più bassa.

</details>

---

<a id="l30_5"></a>
## 30.5 La strada più economica: costi e root port

Eletta la root, ogni altro switch si chiede: **da quale delle mie porte arrivo alla root spendendo meno?** Per rispondere, STP dà a ogni porta un **costo** (*port cost*) che dipende dalla **velocità**: più è veloce, meno costa.

Esistono due tabelle di costi. Quella **corta** (*short*) è la tabella storica di 802.1D, con numeri piccoli; quella **lunga** (*long*) è nata quando sono arrivate velocità che la tabella corta non sapeva più distinguere. I suoi valori, nella tabella qui sotto, si ricavano tutti con una divisione: **20.000.000.000.000 diviso la velocità in bit/s**.

<a id="t-l30-02"></a>
**Tabella 30.2 · T-L30-02** · i costi delle porte

| Velocità | Costo corto (802.1D-1998) | Costo lungo (802.1D-2004, 802.1t) |
| --- | --- | --- |
| 10 Mbit/s | 100 | 2.000.000 |
| 100 Mbit/s | 19 | 200.000 |
| 1 Gbit/s | 4 | 20.000 |
| 10 Gbit/s | 2 | 2.000 |
| 25 Gbit/s | — | 800 |
| 40 Gbit/s | — | 500 |
| 100 Gbit/s | — | 200 |

Negli output IOS i numeri lunghi compaiono senza punti: `200000`, `20000`. Quale tabella sia in uso dipende dal modello e dalla versione: il 2960 del laboratorio usa la **corta**, sui Catalyst 9000 cambia da una versione di IOS XE all'altra. Lo leggi con `show spanning-tree summary`, alla riga *Pathcost method used* (su alcuni modelli comincia con *Configured*). La tabella deve essere la stessa **su tutti gli switch**, altrimenti i costi non sono confrontabili: si sceglie con `spanning-tree pathcost method long` (o `short`). In questa lezione, dove non è detto altro, i conti sono con i costi **corti**.

**Il costo di percorso verso la root** (*root path cost*) si calcola così: la root annuncia costo **0**; ogni switch che riceve una BPDU su una porta **somma il costo di quella porta** e annuncia il totale verso valle. In pratica: il costo di una strada è la somma dei costi delle porte da cui ogni switch **esce** andando verso la root, che sono le stesse da cui **riceve** le BPDU. Le porte all'altro capo dei cavi non si contano.

**La root port** di uno switch è la porta con il costo di percorso più basso. Ogni switch che non è root ne ha **esattamente una**. La root non ne ha nessuna: è già arrivata.

Attenzione a un dettaglio del banco di prova: le porte di SW3 si chiamano `Gi0/1` e `Gi0/2`, ma dall'altra parte ci sono le `Fa0/23` di SW1 e di SW2, che arrivano a 100 Mbit/s. Un collegamento va alla velocità del lato più lento, quindi **anche le porte Gi di SW3 lavorano a 100 Mbit/s e costano 19**. Il costo dipende dalla velocità a cui la porta lavora davvero, non dal nome.

> **Nota sui nomi delle porte.** Nella storia gli switch sono Catalyst con IOS XE, le cui porte si chiamano per esempio `GigabitEthernet1/0/1`. Nel libro usiamo i nomi del modello di Packet Tracer (2960-24TT): 24 porte `Fa0/1`–`Fa0/24` a 100 Mbit/s e due `Gi0/1`–`Gi0/2` a 1 Gbit/s. Sugli switch veri tutte le porte sono a 1 Gbit/s e i tre collegamenti avrebbero tutti lo stesso costo (4 con la tabella corta, 20.000 con la lunga); l'albero con SW3 root e quello di L31 resterebbero gli stessi. Cambierebbe solo il caso guidato CG-L30-01: SW2 e SW3 sarebbero alla pari sul costo, deciderebbe il MAC più basso, quello di SW3, e si bloccherebbe la porta di SW2. Le velocità diverse del modello servono a farti fare i conti.

<a id="es-l30-01"></a>
**Esempio svolto · ES-L30-01** · le root port del banco di prova

Root: **SW3** (30.4). Costi corti. Collegamenti: SW1 `Gi0/1` – SW2 `Gi0/1` a 1 Gbit/s (costo 4); SW1 `Fa0/23` – SW3 `Gi0/1` a 100 Mbit/s (19); SW2 `Fa0/23` – SW3 `Gi0/2` a 100 Mbit/s (19).

**SW1.** Due strade verso SW3:
- diretta, uscendo da `Fa0/23`: **19**;
- passando da SW2: SW1 esce da `Gi0/1` (4), poi SW2 esce da `Fa0/23` (19): 4 + 19 = **23**.

Root port di SW1: **`Fa0/23`**, costo 19.

**SW2.** Per simmetria: diretta da `Fa0/23` **19**; via SW1 4 + 19 = **23**. Root port di SW2: **`Fa0/23`**, costo 19.

**SW3** è la root: nessuna root port, costo 0.

**Il ragionamento in breve:** per ogni switch, elenca le strade verso la root, somma i costi delle porte da cui si esce, prendi la più bassa.

**Gli spareggi.** E se due porte hanno lo stesso costo? STP non lascia mai la scelta al caso: confronta, nell'ordine, i dati delle BPDU ricevute su ciascuna porta.

<a id="t-l30-03"></a>
**Tabella 30.3 · T-L30-03** · come si sceglie la root port, nell'ordine

| Passo | Vince la porta che… |
| --- | --- |
| 1 | ha il **costo di percorso** verso la root più basso |
| 2 | riceve le BPDU dal vicino con il **bridge ID più basso** |
| 3 | riceve le BPDU dalla porta del vicino con la **priorità di porta** più bassa (predefinita 128) |
| 4 | riceve le BPDU dalla porta del vicino con il **numero di porta** più basso |

Il passo 2 serve quando due strade di pari costo passano da vicini diversi. I passi 3 e 4 servono quando ci sono **due cavi paralleli verso lo stesso vicino**: lì il bridge ID del vicino è lo stesso, e decide l'identificativo della porta (*port ID*) **del vicino**, cioè priorità e numero, che negli output trovi come `128.25` (priorità 128, porta numero 25). Negli output di questa lezione le `Fa0/1`–`Fa0/24` hanno i numeri da 1 a 24, la `Gi0/1` il 25 e la `Gi0/2` il 26; su altri modelli i numeri cambiano, quindi leggili sempre nell'output.

<a id="q-l30-04"></a>
**Ferma e prova · Q-L30-04** · *scelta singola*

SW2 ha due cavi da 1 Gbit/s verso la root SW1: la sua `Gi0/1` va alla `Gi0/2` di SW1, la sua `Gi0/2` va alla `Gi0/1` di SW1. Il *port ID* della `Gi0/1` di SW1 è `128.25`, quello della `Gi0/2` di SW1 è `128.26`. Quale porta di SW2 diventa root port?

- **A.** La `Gi0/1` di SW2, perché ha il numero più basso.
- **B.** La `Gi0/2` di SW2, perché è collegata alla porta di SW1 con il numero più basso.
- **C.** Tutte e due: hanno lo stesso costo.
- **D.** Nessuna: con costi uguali STP blocca entrambe.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** È l'errore più comune: lo spareggio guarda il port ID **del vicino** che manda la BPDU, non il proprio.
- **B.** Corretta: costo uguale (4), vicino uguale (SW1); decide la porta di SW1 da cui arriva la BPDU: `Gi0/1` (128.25) batte `Gi0/2` (128.26).
- **C.** La root port è una sola: due porte attive verso lo stesso vicino rifarebbero l'anello.
- **D.** Bloccarle tutte e due isolerebbe SW2: STP sceglie sempre una root port.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi a mente: chi vince l'elezione della root? Come si calcola il costo di una strada verso la root?

---

<a id="l30_6"></a>
## 30.6 Un solo portiere per ogni cavo: designated port e porta bloccata

Le root port portano ogni switch **verso** la root. Ma l'albero deve anche portare il traffico **dalla** root verso tutti i collegamenti. Per questo, su **ogni collegamento** (STP lo chiama *segmento*) c'è una sola porta incaricata di inoltrare verso quel collegamento: la **designated port**. Pensa a un portiere: in ogni corridoio ce n'è uno solo, ed è quello dalla parte della root.

Su ogni collegamento la designated port è quella dello switch che **annuncia il costo verso la root più basso**. Se c'è parità, si usano gli stessi spareggi di prima: bridge ID più basso, poi port ID più basso.

Tre regole che ti fanno risparmiare tempo:

1. tutte le porte attive della **root** sono designated (annunciano costo 0, nessuno fa meglio);
2. su un collegamento che ha una root port a un capo, l'altro capo è **designated**;
3. una porta che non è né root né designated viene **bloccata**. Nel vecchio STP si dice porta *non designata* (*non-designated*) in stato di blocco; negli output Cisco di oggi la trovi come **`Altn BLK`**, porta alternativa bloccata (il nome «alternate» viene da Rapid STP, L31).

<a id="es-l30-02"></a>
**Esempio svolto · ES-L30-02** · chi si blocca sul banco di prova

Continuiamo da ES-L30-01.

| Collegamento | Capo A | Capo B | Chi è designated | L'altro capo |
| --- | --- | --- | --- | --- |
| SW1–SW3 | SW1 `Fa0/23` (root port) | SW3 `Gi0/1` | SW3 (è la root) | root port di SW1 |
| SW2–SW3 | SW2 `Fa0/23` (root port) | SW3 `Gi0/2` | SW3 (è la root) | root port di SW2 |
| SW1–SW2 | SW1 `Gi0/1` | SW2 `Gi0/1` | ? | ? |

Sul collegamento SW1–SW2 nessuno dei due capi è root port. Chi è designated? SW1 annuncia costo **19**, SW2 annuncia **19**: parità. Spareggio: bridge ID. Priorità uguali (32778), MAC di SW1 `5c5a.c7d1.8a00` più basso di quello di SW2 `5c5a.c7d1.9b00`. Vince **SW1**: la sua `Gi0/1` è designated, e la **`Gi0/1` di SW2 viene bloccata**.

Ecco la porta arancione di 30.1. Ed ecco perché non piace al tecnico: il collegamento da 1 Gbit/s fra ufficio e magazzino è in panchina, e il traffico fra SW1 e SW2 fa il giro **passando dall'officina**, su due cavi da 100 Mbit/s. Il «cavo di sicurezza» non è affatto spento: lavora più di tutti.

**Il ragionamento in breve:** root → root port di ciascuno → designated su ogni collegamento → ciò che resta si blocca.

<a id="f-l30-03"></a>
**Figura 30.3**

![Tre switch a triangolo. SW3 ha il MAC più basso ed è eletto root. SW1 e SW2 scelgono come root port il collegamento diretto con SW3, di costo 19. Sul collegamento da 1 gigabit fra SW1 e SW2 entrambi annunciano costo 19; vince SW1, che ha il bridge ID più basso, e la porta di SW2 viene bloccata. Il traffico fra SW1 e SW2 passa quindi da SW3.](../figure/L30/F-L30-03.svg)

L'albero della VLAN 10 sul banco di prova con le priorità predefinite: SW3 è root e la porta bloccata è la Gi0/1 di SW2.

**Come lo vedi sullo switch.** Il comando è `show spanning-tree`, eventualmente limitato a una VLAN. Ecco SW2, nella VLAN 10, con lo switch in modalità PVST+ come esce dalla fabbrica (output del 2960 del laboratorio, accorciato):

```
SW2-MAGAZZINO# show spanning-tree vlan 10

VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    32778
             Address     0026.0b5e.4300
             Cost        19
             Port        23 (FastEthernet0/23)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     5c5a.c7d1.9b00
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  300 sec

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Fa0/23              Root FWD 19        128.23   P2p
Gi0/1               Altn BLK 4         128.25   P2p
```

Come si legge:

- **`protocol ieee`**: è il vecchio STP 802.1D, per VLAN (PVST+). In L31 vedrai `rstp`.
- **Root ID**: chi è la root (priorità e MAC), il **costo** con cui SW2 la raggiunge (19) e la sua **root port** (porta numero 23, `Fa0/23`).
- **Bridge ID**: l'identità di SW2 in questa VLAN, con la scomposizione `priority 32768 sys-id-ext 10`.
- **Tabella delle porte**: ruolo (`Root`, `Desg`, `Altn`), stato (`FWD` inoltra, `BLK` blocca), costo **della porta** (non del percorso), port ID e tipo di collegamento (`P2p`, punto-punto). Il costo 4 della `Gi0/1` è il costo della porta stessa: SW2 lo sommerebbe se un giorno la usasse come root port.

Sulla root, al posto di costo e porta, compare la riga `This bridge is the root`, e tutte le porte sono `Desg FWD`.

<a id="q-l30-05"></a>
**Ferma e prova · Q-L30-05** · *lettura di un output*

Questo è SW1, nella stessa VLAN e nello stesso momento (le porte verso i PC sono omesse). Completa le due righe della tabella delle porte: ruolo, stato, costo.

```
SW1-UFFICIO# show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    32778
             Address     0026.0b5e.4300
             Cost        19
             Port        23 (FastEthernet0/23)
…
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Fa0/23              ____ ___ __        128.23   P2p
Gi0/1               ____ ___ __        128.25   P2p
```

<details>
<summary>Riscontro</summary>

`Fa0/23` **Root FWD 19**: è la root port, a 100 Mbit/s. `Gi0/1` **Desg FWD 4**: SW1 ha vinto lo spareggio sul collegamento con SW2 (stesso costo annunciato, 19; BID più basso), quindi la sua porta inoltra. Rileggi ES-L30-02.

</details>

<a id="cg-l30-01"></a>
**Caso guidato · CG-L30-01** · e se la root fosse SW1?

Il tecnico propone di dare a SW1 la priorità **4096** nella VLAN 10; SW2 e SW3 restano a 32768. Costi corti, stessi collegamenti. Completa.

1. Bridge ID di SW1 nella VLAN 10: priorità **____**. La root è **____**.
2. SW2: strada diretta da `Gi0/1` = **____**; via SW3 = 19 + 19 = **____**. Root port: **____**.
3. SW3: strada diretta da `Gi0/1` = **____**; via SW2 = **____** + **____** = **____**. Root port: **____**.
4. Collegamento SW2–SW3: SW2 annuncia **____**, SW3 annuncia **____**. Designated: **____**. Porta bloccata: **____**.

<details>
<summary>Riscontro</summary>

1. **4106** (4096 + 10). La root è **SW1**: 4106 batte 32778, il MAC non conta più.
2. Diretta **4**; via SW3 **38**. Root port: **`Gi0/1`**.
3. Diretta **19**; via SW2: SW3 esce da `Gi0/2` (19) + SW2 esce da `Gi0/1` (4) = **23**. Root port: **`Gi0/1`**.
4. SW2 annuncia **4**, SW3 annuncia **19**. Designated: **`Fa0/23` di SW2**. Bloccata: **`Gi0/2` di SW3**.

Ora il collegamento da 1 Gbit/s inoltra, e in panchina c'è proprio il cavo di sicurezza, come voleva il tecnico. È la configurazione che farai in L31, con un comando più comodo.

</details>

---

<a id="l30_7"></a>
## 30.7 Gli stati della porta e i 30 secondi

In L02, collegando il primo PC allo switch, ti avevamo chiesto di aspettare il verde, che poteva arrivare «poco più di mezzo minuto» dopo. Ti avevamo promesso la spiegazione: eccola.

Una porta che si accende **non può inoltrare subito**: potrebbe chiudere un anello che STP non ha ancora visto. Il vecchio STP la fa passare per una serie di **stati** (*port states*), con tempi fissi.

<a id="t-l30-04"></a>
**Tabella 30.4 · T-L30-04** · gli stati di una porta nel vecchio STP (802.1D)

| Stato | Inoltra i frame degli utenti? | Impara i MAC? | Tratta le BPDU? | Quanto dura |
| --- | --- | --- | --- | --- |
| *disabled* (spenta) | no | no | no | finché è spenta per configurazione o guasto |
| *blocking* (blocco) | no | no | le riceve | finché STP non la sceglie; dopo un guasto lontano, fino a 20 s (*max age*) |
| *listening* (ascolto) | no | no | le riceve e le manda | 15 s (*forward delay*) |
| *learning* (apprendimento) | no | **sì** | le riceve e le manda | 15 s (*forward delay*) |
| *forwarding* (inoltro) | **sì** | sì | sì | stato normale di root e designated port |

Perché due attese? Nell'**ascolto** la porta aspetta che le BPDU di tutta la rete abbiano avuto il tempo di arrivare, così nessuno inoltra prima che l'albero sia deciso. Nell'**apprendimento** riempie la tabella MAC, così quando comincia a inoltrare non deve inondare tutto. Ecco il conto della spia arancione:

- porta nuova, nessun guasto: ascolto + apprendimento = **15 + 15 = 30** secondi;
- porta bloccata che deve subentrare dopo il guasto di un collegamento **lontano** (che lo switch non vede direttamente): prima aspetta che scadano le vecchie informazioni (*max age*, 20 s), poi ascolto e apprendimento: **20 + 15 + 15 = 50** secondi.

Se il collegamento guasto è proprio quello della root port, lo switch si accorge subito che il cavo è spento: la porta di riserva salta l'attesa di 20 s e restano i 30 s.

<a id="t-l30-05"></a>
**Tabella 30.5 · T-L30-05** · i tre tempi di STP (valori predefiniti)

| Tempo | Valore | A che cosa serve |
| --- | --- | --- |
| *Hello Time* | 2 s | ogni quanto la root manda le BPDU |
| *Max Age* | 20 s | quanto si conservano le informazioni di una BPDU che non viene più rinnovata |
| *Forward Delay* | 15 s | durata di ciascuno degli stati di ascolto e apprendimento |

Sono i tre tempi che vedi in ogni `show spanning-tree`. **Non cambiarli** per accorciare le attese: si sbaglia facilmente e si rischiano anelli. Per un PC, 30 secondi sono un'eternità (al punto che una richiesta DHCP può andare a vuoto, L43): la cura giusta sono **PortFast** e **Rapid STP**, che vedrai in L31 e che portano i tempi a meno di un secondo.

> **All'esame · Nomi e stati.** Le domande sul vecchio STP chiedono spesso l'ordine degli stati (*blocking → listening → learning → forwarding*), in quale stato si imparano i MAC (*learning*) e i tempi (2, 20, 15). Il programma v2.0 parla però di **Rapid PVST+**: gli stati di RSTP (L31) contano di più.

<a id="q-l30-06"></a>
**Ferma e prova · Q-L30-06** · *riordino*

Metti in ordine gli stati che attraversa una porta del vecchio STP appena accesa, che diventerà designated.

- **A.** *forwarding*
- **B.** *learning*
- **C.** *blocking*
- **D.** *listening*

<details>
<summary>Riscontro</summary>

**Ordine corretto: C, D, B, A.** Blocco all'accensione, poi ascolto (15 s), apprendimento (15 s), inoltro.

</details>

> **Sotto il cofano · Quando l'albero cambia.** Se l'albero cambia, molti MAC si trovano ora dietro porte diverse. Lo switch che se ne accorge avvisa la root con una BPDU speciale (*Topology Change Notification*, TCN); la root avvisa tutti, e per un po' gli switch **accorciano** la scadenza delle righe della tabella MAC da 300 a 15 secondi, così le righe vecchie spariscono in fretta. Per questo, dopo un guasto, per qualche secondo vedi più inondazioni del solito.

---

<a id="l30_8"></a>
## 30.8 STP nel laboratorio

<a id="a-l30-01"></a>
**Attività · A-L30-01** · il triangolo in Packet Tracer

Parti da `L29_bordo_rete.pkt`: SW1 e SW2 sono collegati in trunk dalle `Gi0/1`, la VLAN nativa è la 999, e le porte `Fa0/23` dei due switch sono parcheggiate nella VLAN 998 e spente.

1. **Il terzo switch.** Aggiungi uno switch **2960**, nome `SW3-OFFICINA`. Dagli la configurazione di base come in L25, con la gestione su `interface vlan 99`, indirizzo `192.168.10.228 255.255.255.240`.
2. **Le VLAN su SW3.** Crea le stesse VLAN, come in L27: `vlan 10`, `name UFFICIO`, e così via per 20 (`MAGAZZINO`), 30 (`OFFICINA`), 40 (`OSPITI`), 50 (`VOCE`), 60 (`TELECAMERE`), 99 (`GESTIONE`) e 999 (`NATIVA`). Senza la VLAN 10 su SW3, SW3 non partecipa all'albero della VLAN 10.
3. **I cavi.** Fra i collegamenti scegli il cavo incrociato in rame (*Copper Cross-Over*): cliccando su ciascuno switch, Packet Tracer ti fa scegliere la porta da un menu. Collega SW1 `Fa0/23` – SW3 `Gi0/1` e SW2 `Fa0/23` – SW3 `Gi0/2`.
4. **I trunk.** Su SW1 e SW2, porta `Fa0/23`; su SW3, porte `Gi0/1` e `Gi0/2`:

   ```
   SW3-OFFICINA(config)# interface range gigabitEthernet0/1 - 2
   SW3-OFFICINA(config-if-range)# switchport mode trunk
   SW3-OFFICINA(config-if-range)# switchport trunk native vlan 999
   SW3-OFFICINA(config-if-range)# switchport trunk allowed vlan 10,20,30,40,50,60,99,999
   SW3-OFFICINA(config-if-range)# switchport nonegotiate
   SW3-OFFICINA(config-if-range)# end
   ```

   (Su SW1 e SW2 lo stesso, con `interface fastEthernet0/23`; in più aggiorna la `description` e dai `no shutdown`, perché la porta era parcheggiata.)
5. **Aspetta.** Guarda le spie: arancioni, poi verdi dopo circa 30 s; una resta arancione. Per non aspettare, premi *Fast Forward Time*.
6. **Leggi l'albero.** Su ciascuno switch: `show spanning-tree vlan 10`. Annota per ogni switch: priorità e MAC del Root ID, costo, root port; per ogni porta: ruolo e stato.
7. **Prevedi, poi controlla.** I MAC del tuo file **non sono** quelli della storia: Packet Tracer li inventa. Con i **tuoi** MAC rifai a mano il calcolo di ES-L30-01 ed ES-L30-02 (root, root port, designated, bloccata) e confrontalo con gli output.
8. **Salva** come `L30_triangolo.pkt`.

<details>
<summary>Che cosa aspettarsi</summary>

Sei porte fra switch in tutto (due per switch), più le porte accese dei PC nella VLAN 10. Esattamente **una** porta in `BLK`, tutte le altre in `FWD`. La root è lo switch con il MAC più basso, con la riga `This bridge is the root`. Se la root del tuo file è SW1 o SW2, il risultato è diverso dalla storia, ma il metodo è lo stesso, e il tuo calcolo deve combaciare con gli output.

- Packet Tracer può mostrare un **costo 19** anche sulle porte `Gi` di SW3: è giusto, lavorano a 100 Mbit/s.
- Se una porta resta in `BLK` e il tuo calcolo diceva altro, controlla di aver confrontato i MAC dalla prima cifra, e che lo spareggio sul collegamento sia fatto sul **costo annunciato**, non sul costo della porta.
- Se SW3 non compare nell'albero della VLAN 10, manca la VLAN 10 su SW3 o il trunk non è attivo (`show interfaces trunk`, L28).

</details>

<a id="a-l30-02"></a>
**Attività · A-L30-02** · variante senza istruzioni: i 30 secondi e la tempesta

Fai una **copia** del file (`L30_tempesta.pkt`). Due obiettivi, senza passi guidati.

1. Spegni (`shutdown`) e riaccendi (`no shutdown`) una porta in `FWD` di un collegamento fra switch, per esempio la `Fa0/23` di SW1. Con `show spanning-tree vlan 10`, ripetuto ogni pochi secondi, guarda la porta riaccesa passare per gli stati intermedi. Cronometra.
2. Su SW1 c'è già `PC-UFF2` nella VLAN 10; aggiungi un PC nella VLAN 10 anche su SW2 (porta di accesso, L27; se la porta era parcheggiata, riaccendila). Poi **disattiva** STP per la VLAN 10 su tutti e tre gli switch con `no spanning-tree vlan 10`. In modalità *Simulation* fai un ping verso un indirizzo che nessuno ha, e guarda che cosa fanno le richieste ARP. Alla fine **riattiva** STP con `spanning-tree vlan 10`.

<details>
<summary>Che cosa aspettarsi</summary>

1. Negli output la porta passa da `BLK` agli stati intermedi, abbreviati `LIS` (*listening*) e `LRN` (*learning*), poi a `FWD`, in circa **30 s**. Packet Tracer può abbreviare gli stati in modo un po' diverso: conta il passaggio, non le tre lettere. Se usi *Fast Forward Time*, il tempo simulato corre più in fretta di quello reale.
2. Le copie della richiesta ARP girano nei due sensi e non finiscono più; a ogni giro i PC le ricevono di nuovo, e ogni altro ping ne aggiunge: è la tempesta di F-L30-01. In modalità *Realtime* il simulatore può rallentare molto. Ricorda di riattivare STP, e non provarlo **mai** su una rete vera.

</details>

<a id="ct-l30-01"></a>
**Caso tuo · CT-L30-01** · il quadrato del magazzino all'ingrosso

*Caso inventato.* Un magazzino all'ingrosso ha quattro switch ad anello. Nella VLAN 1:

| Switch | Priorità impostata | MAC |
| --- | --- | --- |
| SW-A | 4096 | `001e.7a10.0100` |
| SW-B | 32768 | `001e.7a10.0200` |
| SW-C | 32768 | `001e.7a10.0300` |
| SW-D | 32768 | `001e.7a10.0400` |

Collegamenti: SW-A `Gi0/1` – SW-B `Gi0/1` (1 Gbit/s); SW-B `Gi0/2` – SW-C `Gi0/1` (1 Gbit/s); SW-C `Gi0/2` – SW-D `Gi0/1` (1 Gbit/s); SW-D `Fa0/24` – SW-A `Fa0/24` (100 Mbit/s). Costi corti.

Trova la root, la root port e il costo di percorso di ogni switch, la designated port di ogni collegamento e la porta bloccata. Poi rispondi: il risultato cambia con i costi lunghi?

<details>
<summary>Soluzione</summary>

**Root: SW-A** (4097 contro 32769).

| Switch | Root port | Costo verso la root |
| --- | --- | --- |
| SW-B | `Gi0/1` | 4 |
| SW-C | `Gi0/1` | 4 + 4 = 8 (l'altra strada, via SW-D, costa 4 + 19 = 23) |
| SW-D | `Gi0/1` | 4 + 4 + 4 = 12 (la strada diretta da `Fa0/24` costa 19) |

Designated: SW-A–SW-B → SW-A `Gi0/1`; SW-B–SW-C → SW-B `Gi0/2` (annuncia 4 contro 8); SW-C–SW-D → SW-C `Gi0/2` (8 contro 12); SW-D–SW-A → SW-A `Fa0/24` (la root annuncia 0). **Bloccata: SW-D `Fa0/24`.**

Con i costi lunghi (20.000 per 1 Gbit/s, 200.000 per 100 Mbit/s) il risultato è **lo stesso**: tre salti a 1 Gbit/s costano 60.000, meno dei 200.000 del collegamento lento. Un buon segno: qui STP mette in panchina proprio il cavo più lento, perché la root è stata scelta bene.

</details>

---

<a id="l30_9"></a>
## 30.9 Spiegalo con parole tue

<a id="e-l30-01"></a>
**Spiegalo con parole tue · E-L30-01** · *risposta aperta*

Rispondi a Marta, in 5–7 righe: perché il tecnico ha detto «meglio una porta spenta che tutto bloccato», e perché la porta spenta non è quella che ci si aspettava? Usa le parole anello, root e costo.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che tre switch collegati a triangolo formano un **anello** in cui i broadcast girerebbero senza fine;
- spiega che STP spegne una porta per lasciare una sola strada, tenendo l'altra di riserva;
- spiega che la scelta parte dalla **root**, eletta senza guardare la velocità, e che i **costi** si calcolano verso di lei.

**Esempio:** «Con tre switch in triangolo ci sono due strade fra ogni coppia, e un messaggio "per tutti" girerebbe in tondo all'infinito; ogni messaggio nuovo si aggiungerebbe agli altri, fino a bloccare la rete. Gli switch lo sanno, e si accordano per tenere una porta in riserva: se un cavo si rompe, la riaccendono. Per decidere quale, prima eleggono un capo, la root, e poi ognuno sceglie la strada che costa meno per arrivarci. Il capo l'hanno scelto in base a un numero di fabbrica, ed è uscito lo switch dell'officina: per questo è rimasto in riserva il cavo veloce fra ufficio e magazzino. La prossima volta scegliamo noi il capo.»

</details>

---

<a id="l30_r2"></a>
## Riepilogo

- Un **anello** di switch provoca **tempesta di broadcast**, **tabella MAC instabile** e **frame duplicati**: il frame Ethernet non ha TTL e gli switch non ricordano i frame.
- **STP** (IEEE 802.1D) blocca le porte in più e lascia un **albero** senza anelli; le porte bloccate restano pronte a subentrare. I messaggi sono le **BPDU**. Cisco calcola un albero per ogni VLAN: con **PVST+** sul 2960 del laboratorio, con **Rapid PVST+** (L31) sui Catalyst recenti.
- **Bridge ID** = priorità (multipli di 4096, predefinita 32768) + **extended system ID** (la VLAN) + MAC. Vince la **root** il BID **più basso**: prima la priorità, poi il MAC.
- **Costi** corti: 100, 19, 4, 2 per 10 M, 100 M, 1 G, 10 G. Lunghi: 20 Tbit/s ÷ velocità (2.000.000, 200.000, 20.000, 2.000). Il costo verso la root è la somma dei costi delle porte da cui ogni switch esce verso la root.
- **Root port:** una per switch non root, la più economica. Spareggi: costo, BID del vicino, priorità e poi numero della **porta del vicino**.
- **Designated port:** una per collegamento, dalla parte di chi annuncia il costo più basso (spareggi: BID, port ID). Tutte le porte della root sono designated. Le altre sono **bloccate** (`Altn BLK`).
- Vecchio STP: *blocking → listening (15 s) → learning (15 s) → forwarding*: **30 s** per una porta nuova, fino a **50 s** dopo un guasto lontano. Tempi: hello 2, max age 20, forward delay 15.

---

<a id="l30_v"></a>
## 30.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L12, L28, L21 e L06. Annota la sicurezza, poi controlla nel paragrafo 30.11.

<a id="v-l30-01"></a>
### V-L30-01 · scelta singola

Perché un broadcast può girare per sempre in un anello di switch?

- **A.** Perché gli switch lo rimandano indietro sulla porta d'ingresso.
- **B.** Perché i broadcast hanno priorità sugli altri frame.
- **C.** Perché la tabella MAC è piena.
- **D.** Perché il frame Ethernet non ha un campo che si consuma a ogni passaggio.

<a id="v-l30-02"></a>
### V-L30-02 · calcolo

Uno switch nella VLAN 30 mostra `Bridge ID Priority 24606`. Quale priorità è stata impostata? Era un valore ammesso?

<a id="v-l30-03"></a>
### V-L30-03 · scelta singola

Quale di questi bridge ID vince l'elezione della root?

- **A.** 32769 · `0000.0c00.0001`
- **B.** 61441 · `0000.0000.0001`
- **C.** 32769 · `0001.4200.0001`
- **D.** 28673 · `00d0.ffff.fffe`

<a id="v-l30-04"></a>
### V-L30-04 · calcolo

Con i costi corti, quanto costa la strada verso la root di uno switch che attraversa, nell'ordine, una porta a 100 Mbit/s, una a 1 Gbit/s e una a 1 Gbit/s? E con i costi lunghi?

<a id="v-l30-05"></a>
### V-L30-05 · vero o falso, con motivazione

«Ogni switch ha una root port, root compresa.»

<a id="v-l30-06"></a>
### V-L30-06 · lettura di un output

Da questo output di SW3, in un'altra configurazione del banco di prova, ricava: chi è root? Quanto costa a SW3 raggiungerla? Quale porta è bloccata?

```
SW3-OFFICINA# show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    4106
             Address     5c5a.c7d1.8a00
             Cost        19
             Port        25 (GigabitEthernet0/1)
…
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi0/1               Root FWD 19        128.25   P2p
Gi0/2               Altn BLK 19        128.26   P2p
```

<a id="v-l30-07"></a>
### V-L30-07 · abbinamento

Abbina lo stato del vecchio STP a ciò che fa la porta.

| Stato | Che cosa fa |
| --- | --- |
| 1. *blocking* | a. inoltra i frame degli utenti |
| 2. *listening* | b. impara i MAC ma non inoltra |
| 3. *learning* | c. riceve le BPDU, non le manda, non inoltra |
| 4. *forwarding* | d. manda e riceve BPDU, non impara né inoltra |

<a id="v-l30-08"></a>
### V-L30-08 · trova l'errore

Uno studente scrive: «Sul collegamento fra SW1 e SW2 la designated port è quella con il costo di porta più basso: la porta da 1 Gbit/s batte sempre quella da 100 Mbit/s». Correggi.

<a id="v-l30-09"></a>
### V-L30-09 · ripasso L12 · scelta singola

Uno switch riceve lo stesso MAC di origine prima sulla porta `Gi0/1`, poi, un attimo dopo, sulla `Gi0/2`. Che cosa fa con la sua tabella MAC?

- **A.** Tiene la prima riga e scarta il frame.
- **B.** Crea due righe, una per porta.
- **C.** Aggiorna la riga: ora il MAC è dietro la `Gi0/2`.
- **D.** Cancella la tabella intera.

<a id="v-l30-10"></a>
### V-L30-10 · ripasso L28 · scelta singola

Sul banco di prova i trunk usano la VLAN nativa 999. Che cosa significa per i frame della VLAN 999 che attraversano un trunk?

- **A.** Viaggiano con il tag 802.1Q 999.
- **B.** Viaggiano senza tag.
- **C.** Vengono scartati.
- **D.** Viaggiano con il tag della VLAN 1.

<a id="v-l30-11"></a>
### V-L30-11 · ripasso L21 · scelta singola

Chi diminuisce il TTL di un pacchetto IPv4?

- **A.** Ogni router che inoltra il pacchetto.
- **B.** Ogni switch che inoltra il frame.
- **C.** Solo il destinatario.
- **D.** Solo il mittente, prima di spedire.

<a id="v-l30-12"></a>
### V-L30-12 · ripasso L06 · calcolo

Sul banco di prova, con SW3 root, un file da 600 MB va da un PC su SW1 a un server su SW2 e passa per SW3, su collegamenti da 100 Mbit/s. Quanto tempo serve, almeno? E se tutto il percorso, porte dei due computer comprese, fosse a 1 Gbit/s?

---

<a id="l30_s"></a>
## 30.11 Soluzioni ragionate

<a id="s-v-l30-01"></a>
### Soluzione V-L30-01

**Risposta corretta: D.**

- **A.** Lo switch non rimanda mai un frame sulla porta da cui è entrato: il giro nasce dall'anello, non da un rimbalzo.
- **B.** I broadcast non hanno priorità; girano perché nessuno li ferma.
- **C.** La tabella MAC non c'entra con i broadcast: vengono inondati comunque.
- **D.** Corretta: il frame non ha TTL, e lo switch non ricorda i frame già visti.

Rileggi [30.2](#l30_2).

<a id="s-v-l30-02"></a>
### Soluzione V-L30-02

24606 − 30 = **24576**, che è 6 × 4096: valore **ammesso** (è anche quello che imposta il comando `root primary` di L31). Rileggi [30.4](#l30_4).

<a id="s-v-l30-03"></a>
### Soluzione V-L30-03

**Risposta corretta: D.**

- **A.** Il MAC è bassissimo, ma la priorità 32769 perde con 28673.
- **B.** Priorità 61441, la più alta possibile: il MAC, quasi tutto a zeri, non la salva.
- **C.** Stessa priorità di A e MAC più alto: perde due volte.
- **D.** Corretta: la priorità si confronta per prima, e 28673 è la più bassa. Il MAC alto non conta.

Rileggi [30.4](#l30_4).

<a id="s-v-l30-04"></a>
### Soluzione V-L30-04

Corti: 19 + 4 + 4 = **27**. Lunghi: 200.000 + 20.000 + 20.000 = **240.000**. Rileggi [30.5](#l30_5).

<a id="s-v-l30-05"></a>
### Soluzione V-L30-05

**Falso.** La **root** non ha root port: è lei il punto di arrivo, e tutte le sue porte attive sono designated. Ogni **altro** switch ne ha esattamente una. Rileggi [30.5](#l30_5) e [30.6](#l30_6).

<a id="s-v-l30-06"></a>
### Soluzione V-L30-06

Root: lo switch con MAC `5c5a.c7d1.8a00`, cioè **SW1**, con priorità 4096 (4106 − 10). SW3 la raggiunge con costo **19**, dalla root port `Gi0/1`. La porta bloccata è la **`Gi0/2`** (`Altn BLK`). È la situazione del caso guidato CG-L30-01.

<a id="s-v-l30-07"></a>
### Soluzione V-L30-07

**1–c, 2–d, 3–b, 4–a.** Rileggi [30.7](#l30_7).

<a id="s-v-l30-08"></a>
### Soluzione V-L30-08

Il criterio non è il costo **della porta**, ma il costo **verso la root** che ciascuno switch **annuncia** sul collegamento. I due capi di un collegamento lavorano comunque alla stessa velocità. A parità di costo annunciato vince il bridge ID più basso, poi il port ID. Rileggi [30.6](#l30_6).

<a id="s-v-l30-09"></a>
### Soluzione V-L30-09

**Risposta corretta: C.**

- **A.** Lo switch non scarta frame per questo motivo: impara sempre dall'ultimo frame visto.
- **B.** Un MAC ha una sola riga per VLAN.
- **C.** Corretta: la riga viene aggiornata. Se succede di continuo, è il *MAC flapping* di un anello.
- **D.** Nessuna cancellazione completa.

Rileggi [12.2 in L12](L12_switch.md#l12_2).

<a id="s-v-l30-10"></a>
### Soluzione V-L30-10

**Risposta corretta: B.**

- **A.** Il tag lo ricevono le VLAN **non** native.
- **B.** Corretta: la VLAN nativa è quella che viaggia senza tag.
- **C.** Non vengono scartati: viaggiano normalmente, senza tag.
- **D.** La VLAN 1 è la nativa solo se non la si cambia.

Rileggi [28.4 in L28](L28_trunk.md#l28_4).

<a id="s-v-l30-11"></a>
### Soluzione V-L30-11

**Risposta corretta: A.**

- **A.** Corretta.
- **B.** Gli switch non guardano il pacchetto IP: è proprio per questo che un anello di livello 2 è così pericoloso.
- **C.** Il destinatario lo legge, non lo diminuisce.
- **D.** Il mittente lo imposta, non lo diminuisce.

Rileggi [21.2 in L21](L21_icmp_ping_traceroute.md#l21_2).

<a id="s-v-l30-12"></a>
### Soluzione V-L30-12

600 MB = 600 × 8 = 4.800 Mbit. A 100 Mbit/s: **48 secondi** almeno (passare da due collegamenti in fila non raddoppia il tempo, ma non lo riduce). A 1 Gbit/s: **4,8 secondi**. Attenzione: sul banco di prova cambiare solo la root non basta per arrivare a 4,8 secondi, perché anche le porte dei computer sono a 100 Mbit/s e comanda sempre il tratto più lento. La root scelta male pesa quando le porte dei computer sono a 1 Gbit/s, o quando più trasferimenti si dividono gli stessi cavi da 100 Mbit/s. Rileggi [6.6 in L06](L06_velocita_e_misure.md#l06_6).

---

<a id="l30_k"></a>
## 30.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L30-01 | Tre danni di un anello fra switch? | Tempesta di broadcast, tabella MAC instabile, frame duplicati |
| K-L30-02 | Perché il frame gira all'infinito? | Il frame Ethernet non ha TTL |
| K-L30-03 | Di che cosa è fatto il bridge ID con PVST+? | Priorità (4 bit, multipli di 4096) + extended system ID (VLAN, 12 bit) + MAC |
| K-L30-04 | Chi diventa root? | Il bridge ID più basso: prima la priorità, poi il MAC |
| K-L30-05 | Costi corti di 10 M, 100 M, 1 G, 10 G? | 100, 19, 4, 2 |
| K-L30-06 | Costi lunghi di 100 M, 1 G, 10 G? | 200.000, 20.000, 2.000 |
| K-L30-07 | Spareggi della root port? | Costo, BID del vicino, priorità della porta del vicino, numero della porta del vicino |
| K-L30-08 | Quante designated port per collegamento? E le porte della root? | Una; tutte designated |
| K-L30-09 | Stati del vecchio STP? | Blocking, listening, learning, forwarding (più disabled) |
| K-L30-10 | Tempi di STP e attesa di una porta nuova? | Hello 2 s, max age 20 s, forward delay 15 s; 30 s (fino a 50 dopo un guasto lontano) |

---

<a id="l30_f"></a>
## Fonti della lezione

- IEEE Std 802.1D-1998 (STP, stati, tempi, costi corti) e IEEE Std 802.1D-2004 (costi lunghi, introdotti da 802.1t); oggi i bridge sono descritti in IEEE Std 802.1Q-2022, clausola 13.
- R. Perlman, *An Algorithm for Distributed Computation of a Spanning Tree in an Extended LAN*, ACM SIGCOMM 1985.
- Cisco, *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)* e *Layer 2 Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*, capitolo STP: extended system ID, costi, metodo predefinito dei costi (cambia con la versione); *Troubleshoot STP Issues on Catalyst Switches* (documento 28943): formato di `show spanning-tree`.
- Cisco, *Troubleshoot Layer-2 Loops on Catalyst 9000* (documento 221191): riga *Configured Pathcost method used* di `show spanning-tree summary`; costo 800 sulle porte a 25 Gbit/s. <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9200-series-switches/221191-troubleshoot-layer-2-loops.html>.
- Cisco, messaggi di sistema `SW_MATM-4-MACFLAP_NOTIF`.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 2.5.a.

I MAC degli switch della storia sono inventati. Gli output sono ricostruiti sul formato del 2960 con IOS 15 e accorciati; su IOS XE alcune righe cambiano leggermente. Il metodo predefinito dei costi dipende da piattaforma e versione: è corto sul 2960; sui Catalyst 9300 la guida di IOS XE 17.6 indica il lungo, mentre quella della 17.12 si contraddice: una nota indica il corto, la tabella dei valori predefiniti riporta i costi lunghi. Controlla sempre con `show spanning-tree summary`. I calcoli della lezione sono ricontrollati con un programma.

---

[← Lezione 29 · Collegare il bordo della rete](L29_bordo_rete.md) · [Indice](../README.md#indice) · [Lezione 31 · Rapid PVST+ in pratica →](L31_rapid_pvst.md)
