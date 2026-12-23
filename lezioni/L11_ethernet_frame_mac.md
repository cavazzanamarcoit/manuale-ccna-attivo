<a id="l11"></a>
# Lezione 11 · Ethernet: il frame e il MAC

*Parte II · Come viaggiano i messaggi*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza. La pausa naturale è dopo il paragrafo 11.4. |
| **Ti serve** | Quaderno, la tabella delle cifre esadecimali di L05. Per l'attività 11.7, Packet Tracer. |
| **Prima di questa lezione** | [L05 Esadecimale](L05_esadecimale.md) (leggere un MAC, esadecimale ↔ binario) e [L07 Protocolli e livelli](L07_protocolli_e_livelli.md) (incapsulamento, il frame). |
| **Esame CCNA v2.0** | Base per 1.1 e per la lettura delle catture e degli output (2.4): campi del frame, tipi di indirizzo MAC. Lo userai in L12, L20, L27 e L28. |

**Alla fine di questa lezione saprai:**

1. elencare i campi di un **frame Ethernet** e dire a che cosa serve ciascuno;
2. spiegare il campo **Tipo** e riconoscere i valori di IPv4, IPv6 e ARP;
3. spiegare che cosa fa il campo di controllo **FCS** e che cosa succede a un frame rovinato;
4. distinguere indirizzi MAC **unicast**, **broadcast** e **multicast**, anche leggendo un bit del primo byte;
5. riconoscere un MAC **amministrato localmente**, come i MAC casuali dei telefoni.

---

<a id="l11_1"></a>
## 11.1 Il problema di oggi: chi è «ff:ff:ff:ff:ff:ff»?

L'installatore che Marta aveva chiamato per il preventivo (L08), d'ora in poi «il tecnico», è tornato in officina, ed è un tipo curioso. Prima di andarsene ha lasciato in funzione per qualche minuto, sul portatile, un programma che **cattura** i frame che passano sulla rete dell'officina, e ha mostrato a Marta l'elenco.

Fra decine di righe con indirizzi che lei ormai sa leggere, come `a4:5e:60:0b:3c:9f`, ce n'è una che ricorre spesso, con un destinatario strano:

`Destinazione: ff:ff:ff:ff:ff:ff`

> «Tutte effe. Chi è questo? Un apparato misterioso?»

Non è un apparato. È un indirizzo speciale, e capirlo è il primo passo per capire come lavora uno switch.

<a id="l11_p"></a>
### Prova a indovinare

<a id="p-l11-01"></a>
**Prova a indovinare · P-L11-01** · *previsione*

Un frame ha come destinazione `ff:ff:ff:ff:ff:ff`. Chi lo riceve?

- **A.** Nessuno: è un indirizzo non valido e il frame viene scartato.
- **B.** Il router, che è l'apparato «di riferimento» della rete.
- **C.** Solo lo switch.
- **D.** Tutti i dispositivi della rete locale.

<a id="p-l11-02"></a>
**Prova a indovinare · P-L11-02** · *previsione*

Un frame arriva con alcuni bit alterati da un disturbo. Che cosa fa la scheda che lo riceve?

- **A.** Lo corregge da sola.
- **B.** Se ne accorge e lo scarta.
- **C.** Non se ne accorge e lo passa al livello superiore così com'è.
- **D.** Chiede subito al mittente di rimandarlo.

Le risposte arriveranno nei paragrafi 11.4 e 11.5.

<a id="l11_r"></a>
### Cosa ti serve già sapere

<a id="r-l11-01"></a>
**Controllo lampo · R-L11-01**

Quanti bit ha un indirizzo MAC, e quante cifre esadecimali?

<details>
<summary>Riscontro</summary>

**48 bit**, cioè 6 byte, cioè **12 cifre esadecimali**. Rileggi [5.7 in L05](L05_esadecimale.md#l05_7).

</details>

<a id="r-l11-02"></a>
**Controllo lampo · R-L11-02**

Converti in binario a 8 bit il numero esadecimale `A4`.

<details>
<summary>Riscontro</summary>

**`10100100`**: A = `1010`, 4 = `0100`. Oggi leggerai proprio gli ultimi due bit di questo byte. Rileggi [5.5 in L05](L05_esadecimale.md#l05_5).

</details>

<a id="r-l11-03"></a>
**Controllo lampo · R-L11-03**

Quale livello aggiunge, oltre all'intestazione, anche una coda in fondo alla PDU?

<details>
<summary>Riscontro</summary>

Il **collegamento dati** (livello 2): il frame ha una coda di controllo. Oggi scopri come funziona. Rileggi [7.6 in L07](L07_protocolli_e_livelli.md#l07_6).

</details>

---

<a id="l11_2"></a>
## 11.2 Anatomia di un frame

**Ethernet** è la famiglia di standard (IEEE 802.3) che governa le reti locali con il cavo: i livelli 1 e 2. Del livello fisico hai visto cavi e fibre; oggi guardiamo il livello 2, cioè il **frame**.

Un frame Ethernet è fatto così, nell'ordine in cui viaggia sul cavo:

<a id="t-l11-01"></a>
**Tabella 11.1 · T-L11-01** · i campi del frame Ethernet

| Campo | Lunghezza | A che cosa serve |
| --- | --- | --- |
| **Preambolo** | 7 byte | Una sequenza fissa di 1 e 0 alternati: «sveglia» il ricevitore e lo sincronizza |
| **SFD** (*Start Frame Delimiter*) | 1 byte | Segna l'inizio vero del frame |
| **MAC di destinazione** | 6 byte | A chi è destinato il frame |
| **MAC di origine** | 6 byte | Chi lo ha inviato |
| **Tipo** (*EtherType*) | 2 byte | Che cosa c'è dentro: un pacchetto IPv4, IPv6, ARP… |
| **Dati** (*payload*) | da 46 a 1.500 byte | Il contenuto: di solito il pacchetto IP |
| **FCS** (*Frame Check Sequence*) | 4 byte | Il controllo per scoprire se il frame si è rovinato |

Tre osservazioni che contano.

- La **destinazione viene prima** dell'origine. Non è un caso: chi riceve deve sapere il prima possibile se il frame è per lui. Uno switch veloce può cominciare a decidere dove mandarlo appena ha letto i primi 6 byte.
- Preambolo e SFD servono al livello fisico per agganciarsi al segnale. Quando si parla di «dimensione del frame», di solito **non** si contano.
- I **dati** sono al massimo **1.500 byte**: questo limite si chiama **MTU** (*Maximum Transmission Unit*) di Ethernet. Un pacchetto più grande va diviso prima.

**Quanto è grande un frame?** Contando dal MAC di destinazione all'FCS: 6 + 6 + 2 + 4 = **18 byte** di intestazione e coda, più i dati. Il più piccolo, con 46 byte di dati, è di **64 byte**; il più grande, con 1.500 byte di dati, è di **1.518 byte**. Se i dati sono meno di 46 byte, la scheda aggiunge riempitivo (*padding*) fino a 46.

<a id="f-l11-01"></a>
**Figura 11.1**

![Frame Ethernet: preambolo di 7 byte, SFD di 1 byte, MAC di destinazione e di origine di 6 byte ciascuno, campo tipo di 2 byte, dati da 46 a 1.500 byte e FCS di 4 byte. Dalla destinazione all'FCS il frame misura da 64 a 1.518 byte.](../figure/L11/F-L11-01.svg)

I campi del frame Ethernet (larghezze indicative): la destinazione viene prima dell'origine, i dati occupano quasi tutto, l'FCS chiude.

<a id="q-l11-01"></a>
**Ferma e prova · Q-L11-01** · *calcolo*

Un frame trasporta **1.000 byte** di dati. Quanto è lungo, contando dal MAC di destinazione all'FCS? E un frame con **20 byte** di dati?

<details>
<summary>Riscontro</summary>

- **1.018 byte**: 1.000 di dati più 18 di intestazione e coda (6 + 6 + 2 + 4).
- **64 byte**: 20 byte di dati sono meno del minimo di 46, quindi la scheda aggiunge 26 byte di riempitivo. 46 + 18 = 64.

Se per il secondo hai risposto 38 (20 + 18), hai dimenticato il minimo: nessun frame Ethernet valido è più corto di 64 byte.

</details>

---

<a id="l11_3"></a>
## 11.3 Il campo Tipo: che cosa c'è dentro

Quando una scheda riceve un frame e lo apre, deve sapere a quale «ufficio» del livello superiore consegnare il contenuto. Lo dice il campo **Tipo**, 2 byte scritti di solito in esadecimale:

| Valore | Contenuto |
| --- | --- |
| `0x0800` | un pacchetto **IPv4** |
| `0x86DD` | un pacchetto **IPv6** |
| `0x0806` | un messaggio **ARP** (L20) |
| `0x8100` | un frame con l'etichetta di **VLAN** (802.1Q, L28) |

Il `0x` davanti, come hai visto in L05, dice solo «questo è esadecimale».

> **Sotto il cofano · Tipo o lunghezza?** L'Ethernet originale (oggi chiamato Ethernet II) usava già questi 2 byte per il tipo. Lo standard IEEE 802.3, arrivato dopo, li ha usati per indicare la **lunghezza** dei dati. Oggi sono ammessi tutti e due i significati, e i pacchetti IP viaggiano di norma nei frame con il Tipo. Come fa la scheda a capire quale dei due significati vale? Semplice: una lunghezza non può superare 1.500, mentre tutti i valori di Tipo sono 1.536 (`0x0600`) o più. Se il numero è piccolo è una lunghezza, se è grande è un tipo.

<a id="q-l11-02"></a>
**Ferma e prova · Q-L11-02** · *scelta singola*

In una cattura vedi un frame con Tipo `0x86DD`. Che cosa contiene?

- **A.** Un pacchetto IPv4.
- **B.** Un messaggio ARP.
- **C.** Un frame con l'etichetta di VLAN.
- **D.** Un pacchetto IPv6.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** IPv4 è `0x0800`.
- **B.** ARP è `0x0806`.
- **C.** L'etichetta di VLAN è `0x8100`.
- **D.** Giusto: `0x86DD` è IPv6.

Per ricordarli: IPv4 e ARP sono «vicini» (`08 00`, `08 06`); IPv6 è quello lungo e «strano», `86 DD`.

</details>

---

<a id="l11_4"></a>
## 11.4 Unicast, broadcast, multicast

Il MAC di destinazione può indicare **una** scheda, **tutte** le schede o **un gruppo** di schede.

- **Unicast**: un solo destinatario. È il caso normale: il frame dal PC di Marta alla stampante.
- **Broadcast**: **tutti** i dispositivi della rete locale. L'indirizzo è uno solo, con tutti i 48 bit a 1: **`ff:ff:ff:ff:ff:ff`**.
- **Multicast**: un **gruppo** di dispositivi che si sono «iscritti» a un certo flusso, per esempio un video trasmesso a più schermi o i messaggi che i router si scambiano fra loro.

Ecco la risposta a **P-L11-01**: è la **D**. `ff:ff:ff:ff:ff:ff` è l'indirizzo di **broadcast**: il frame va a **tutti** i dispositivi della rete locale, e ognuno lo apre. Non è un indirizzo non valido (**A**): è uno dei più usati. Non è riservato al router (**B**) né allo switch (**C**): lo switch, anzi, è proprio l'apparato che lo **distribuisce** a tutti, come vedrai in L12.

A che cosa serve un messaggio a tutti? A **chiedere** qualcosa quando non sai a chi chiederlo. È il caso di ARP, il meccanismo che ha fatto «perdere» il primo ping in L02: «chi ha questo indirizzo IP? Mi dica il suo MAC». Le righe con `ff:ff:ff:ff:ff:ff` nella cattura del tecnico erano quasi certamente domande di questo tipo (lo vedrai in L20) o richieste di indirizzo IP a un server che il PC non conosce ancora (L43).

<a id="f-l11-02"></a>
**Figura 11.2**

![Tre scene nella stessa rete: un frame unicast raggiunge solo la stampante, un frame broadcast raggiunge tutti i dispositivi, un frame multicast viene accettato solo dai due dispositivi iscritti a un gruppo.](../figure/L11/F-L11-02.svg)

Un frame unicast è per un solo dispositivo, un broadcast è per tutti, un multicast è per quelli del gruppo. Attenzione: uno switch senza funzioni apposite manda il multicast a tutte le porte tranne quella di ingresso; sono i dispositivi non iscritti a ignorarlo (L12).

### Come si riconosce un multicast: un bit del primo byte

Gli indirizzi MAC portano scritto dentro, in un bit preciso, se sono individuali o di gruppo. È il **bit meno significativo del primo byte**: l'ultimo a destra della prima coppia di cifre, quello che pesa 1.

- Se vale **0**: indirizzo **individuale** (unicast).
- Se vale **1**: indirizzo **di gruppo** (multicast, e il broadcast è il caso «gruppo di tutti»).

Questo bit si chiama **I/G** (*Individual/Group*). Per leggerlo basta la seconda cifra esadecimale del primo byte: se è **dispari**, il bit da 1 vale 1.

| Primo byte | In binario | Ultimo bit | Tipo |
| --- | --- | --- | --- |
| `a4` | `10100100` | 0 | unicast |
| `01` | `00000001` | 1 | multicast (per esempio `01:00:5e:…`, il multicast IPv4) |
| `33` | `00110011` | 1 | multicast (per esempio `33:33:…`, il multicast IPv6) |
| `ff` | `11111111` | 1 | broadcast (tutto a 1) |

<a id="q-l11-03"></a>
**Ferma e prova · Q-L11-03** · *scelta singola*

Quale di questi è un indirizzo **multicast**?

- **A.** `01:00:5e:00:00:fb`
- **B.** `00:1a:2b:3c:4d:5e`
- **C.** `a4:5e:60:0b:3c:9f`
- **D.** `ff:ff:ff:ff:ff:ff`

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: primo byte `01`, seconda cifra dispari, bit I/G a 1. Ed è proprio della famiglia `01:00:5e`, il multicast IPv4.
- **B.** Primo byte `00`: seconda cifra pari, bit I/G a 0, unicast.
- **C.** Primo byte `a4`: seconda cifra 4, pari, unicast.
- **D.** Anche questo ha il bit I/G a 1, ma è il caso speciale del **broadcast**: tutti, non un gruppo. Quando la domanda distingue i due, è broadcast.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a scrivere a memoria i campi del frame, nell'ordine, con le lunghezze.

---

<a id="l11_5"></a>
## 11.5 L'FCS: il frame rovinato

L'ultimo campo, l'**FCS**, contiene 4 byte calcolati dal mittente su **tutto** ciò che va dal MAC di destinazione alla fine dei dati (preambolo e SFD restano fuori), con una formula chiamata **CRC** (*Cyclic Redundancy Check*). È una specie di «impronta» del contenuto.

Chi riceve rifà lo stesso calcolo sul frame arrivato e confronta il risultato con l'FCS:

- se coincidono, il frame è integro;
- se non coincidono, qualche bit si è alterato per strada, e il frame viene **scartato**, in silenzio.

Ecco la risposta a **P-L11-02**: è la **B**. La scheda se ne accorge, grazie all'FCS, e scarta il frame. Non lo corregge (**A**): il CRC scopre gli errori, ma non dice quale bit era sbagliato. Non lo lascia passare (**C**): proprio per evitarlo esiste l'FCS. E Ethernet non chiede di rimandarlo (**D**): non ha un meccanismo per farlo. Se il pezzo mancante è importante, se ne accorgerà più in alto il livello di trasporto, con TCP, che lo farà rimandare (L22).

Gli switch e i router **contano** i frame scartati per errore di FCS. Su un apparato Cisco li vedrai nel contatore «CRC» delle interfacce (L26): se crescono, c'è quasi sempre un problema fisico, come un cavo rovinato o un connettore sporco. Se il collegamento del cavo schiacciato di L09 fosse rimasto a 1 Gbit/s, avrebbe prodotto parecchi errori CRC.

<a id="q-l11-04"></a>
**Ferma e prova · Q-L11-04** · *scenario*

Sull'interfaccia di uno switch il contatore degli errori CRC aumenta di continuo. A quale livello OSI cerchi per primo la causa, e quale potrebbe essere?

<details>
<summary>Riscontro</summary>

Al **livello 1**, il fisico. Gli errori CRC dicono che i frame arrivano **rovinati**: bit alterati durante il viaggio. Le cause tipiche sono un cavo danneggiato o di categoria inadatta, un connettore montato male o sporco, interferenze forti (L09, L10). Il controllo lo fa il livello 2, ma il guasto quasi sempre sta al livello 1.

</details>

---

<a id="l11_6"></a>
## 11.6 Universali e locali: il secondo bit

C'è un secondo bit speciale nel primo byte di un MAC: quello **subito a sinistra** del bit I/G, che pesa 2. Si chiama **U/L** (*Universal/Local*).

- Se vale **0**: l'indirizzo è **universale**, assegnato dal produttore secondo le regole dell'IEEE (la prima metà è l'OUI, L05).
- Se vale **1**: l'indirizzo è **amministrato localmente**, cioè scelto da qualcuno (un amministratore, un programma, un sistema operativo) invece che dal produttore.

Ricordi il **MAC casuale** che i telefoni usano sul Wi-Fi per proteggere la privacy (L05)? È proprio un indirizzo amministrato localmente: ha il bit U/L a 1. Per riconoscerlo a colpo d'occhio basta la seconda cifra del primo byte: se è **2, 6, A** o **E**, l'indirizzo è locale e unicast.

| Primo byte | Ultimi due bit (U/L, I/G) | Significato |
| --- | --- | --- |
| `a4` = `10100100` | 0, 0 | universale, unicast |
| `a6` = `10100110` | 1, 0 | **locale**, unicast (tipico di un MAC casuale) |
| `01` = `00000001` | 0, 1 | universale, multicast |

<a id="f-l11-03"></a>
**Figura 11.3**

![Il primo byte a6 del MAC scritto in binario, 10100110. Il bit di peso 2 vale 1 e indica un indirizzo amministrato localmente; il bit di peso 1 vale 0 e indica un indirizzo individuale.](../figure/L11/F-L11-03.svg)

Nel primo byte di un MAC, il bit da 1 dice se l'indirizzo è individuale o di gruppo (I/G), il bit da 2 se è universale o locale (U/L).

<a id="es-l11-01"></a>
**Esempio svolto · ES-L11-01** · leggere tre MAC della cattura

Nella cattura del tecnico compaiono tre MAC di origine. Che cosa possiamo dire di ciascuno?

1. **`a4:5e:60:0b:3c:9f`** (la stampante). Primo byte `a4` = `10100100`. Ultimo bit 0: **unicast**. Penultimo bit 0: **universale**, assegnato dal produttore.
2. **`3e:91:c2:57:08:1d`** (il telefono di Marta). Primo byte `3e` = `00111110`. Ultimo bit 0: **unicast**. Penultimo bit 1: **locale**. Con ogni probabilità è il MAC casuale del telefono sul Wi-Fi dell'officina.
3. **`00:1a:2b:3c:4d:5e`** (un PC). Primo byte `00`: unicast e universale.

E se in una cattura trovassimo un MAC di **origine** con il bit I/G a 1? Sarebbe un errore: un frame parte sempre da **una** scheda, quindi l'origine è sempre unicast. Solo la **destinazione** può essere di gruppo.

**Il ragionamento in breve:** guarda la seconda cifra del primo byte. Dispari → gruppo. Altrimenti 2, 6, A, E → locale; 0, 4, 8, C → universale.

<a id="cg-l11-01"></a>
**Caso guidato · CG-L11-01** · che tipo di indirizzo?

Completa la tabella.

| MAC | Primo byte in binario | I/G | U/L | Tipo |
| --- | --- | --- | --- | --- |
| `02:00:4c:4f:4f:50` | `00000010` | 0 | **____** | **____** |
| `33:33:00:00:00:01` | **________** | **____** | 1 | **____** |
| `c8:d3:ff:12:34:56` | **________** | **____** | **____** | **____** |

<details>
<summary>Riscontro</summary>

| MAC | Primo byte in binario | I/G | U/L | Tipo |
| --- | --- | --- | --- | --- |
| `02:00:4c:4f:4f:50` | `00000010` | 0 | **1** | **unicast, locale** |
| `33:33:00:00:00:01` | **`00110011`** | **1** | 1 | **multicast** (la famiglia `33:33`, IPv6) |
| `c8:d3:ff:12:34:56` | **`11001000`** | **0** | **0** | **unicast, universale** |

Nota il secondo: anche il bit U/L vale 1, ma per gli indirizzi multicast quel bit si guarda poco. Conta che sia di gruppo.

</details>

<a id="ct-l11-01"></a>
**Caso tuo · CT-L11-01** · il tuo MAC

Riprendi il MAC della tua scheda di rete che hai trovato in L05 (A-L05-01), e quello del Wi-Fi del tuo telefono se riesci a leggerlo nei dettagli della rete Wi-Fi a cui è collegato («Indirizzo Wi-Fi» o simile). Per ciascuno, scrivi il primo byte in binario e decidi: unicast o multicast? Universale o locale?

<details>
<summary>Soluzione</summary>

I MAC delle schede dei PC sono quasi sempre **unicast universali**: seconda cifra 0, 4, 8 o C. Il MAC del Wi-Fi del telefono, se è attiva la funzione di indirizzo privato o casuale, è **unicast locale**: seconda cifra 2, 6, A o E. Se invece trovi un MAC «universale» anche sul telefono, controlla dove lo hai letto. La pagina generale «Info» può mostrare un indirizzo diverso da quello in uso, per esempio il MAC di fabbrica. Conta l'indirizzo scritto nei dettagli della rete Wi-Fi a cui sei collegato: se è universale anche lì, per quella rete la funzione è spenta.

In ogni caso **non** troverai un multicast: le schede hanno sempre indirizzi individuali.

</details>

---

<a id="l11_7"></a>
## 11.7 Un frame in Packet Tracer

<a id="a-l11-01"></a>
**Attività · A-L11-01** · aprire un frame

1. Apri `L02_primo_lab.pkt` e passa in **Simulation**. Questa volta, in *Edit Filters*, lascia visibili **ARP** e **ICMP**.
2. Da PC0 lancia `ping 192.168.1.11`. Se la «rubrica» di PC0 è vuota, la prima busta a partire è una **ARP**. Su PC0 può comparire subito anche una busta ICMP: per ora ignorala, aspetta la risposta ARP.
3. Clicca sulla busta ARP e apri la scheda dei dettagli del frame in uscita (*Outbound PDU Details*). Annota: **MAC di destinazione** e **Tipo**.
4. Avanza finché la risposta ARP torna a PC0 e la busta ICMP parte verso lo switch. Guarda la stessa scheda e annota di nuovo MAC di destinazione e Tipo.

<details>
<summary>Che cosa aspettarsi</summary>

- Nella busta **ARP** il MAC di destinazione è il broadcast, cioè tutte `F` (il formato può essere quello Cisco, `FFFF.FFFF.FFFF`), e il tipo è `0x0806`. È la domanda «a tutti» di 11.4.
- Nella busta **ICMP** il MAC di destinazione è quello di PC1 (unicast) e il tipo è `0x0800`, IPv4.

Se la busta ARP non compare, la rubrica di PC0 contiene già il MAC di PC1: svuotala scrivendo `arp -d` nel Command Prompt di PC0, poi riprova. Nella versione di Packet Tracer che usi, i nomi delle schede potrebbero essere leggermente diversi.

</details>

---

<a id="l11_8"></a>
## 11.8 Spiegalo con parole tue

<a id="e-l11-01"></a>
**Spiegalo con parole tue · E-L11-01** · *risposta aperta*

Spiega a Marta, in 4–6 righe, che cos'è `ff:ff:ff:ff:ff:ff` e perché nella cattura compare così spesso. Usa le parole broadcast, frame e «tutti».

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che è l'indirizzo di **broadcast**, con tutti i bit a 1;
- spiega che un **frame** con quella destinazione arriva a **tutti** i dispositivi della rete locale;
- spiega l'uso: fare una domanda quando non si sa a chi farla (per esempio «chi ha questo indirizzo IP?»).

**Esempio:** «Non è un apparato: è l'indirizzo "a tutti". Un frame mandato a ff:ff:ff:ff:ff:ff, cioè con tutti i bit a uno, arriva a ogni dispositivo della rete locale. Si usa quando un PC deve chiedere qualcosa ma non sa a chi: per esempio "chi ha questo indirizzo IP? Dimmi il tuo MAC". È normale vederne tanti: ogni dispositivo ogni tanto fa una domanda così.»

</details>

---

<a id="l11_r2"></a>
## Riepilogo

- Frame Ethernet: **preambolo** (7) e **SFD** (1), poi **destinazione** (6), **origine** (6), **Tipo** (2), **dati** (46–1.500), **FCS** (4).
- Dimensione del frame, dalla destinazione all'FCS: **da 64 a 1.518 byte**. La **MTU** di Ethernet è **1.500** byte di dati.
- **Tipo**: `0x0800` IPv4, `0x86DD` IPv6, `0x0806` ARP, `0x8100` etichetta VLAN.
- **FCS**: controllo CRC. Un frame rovinato viene **scartato**; Ethernet non lo fa rimandare. Errori CRC che crescono → quasi sempre un problema **fisico**.
- **Unicast** (uno), **broadcast** `ff:ff:ff:ff:ff:ff` (tutti), **multicast** (un gruppo).
- Primo byte del MAC: bit da 1 = **I/G** (1 = gruppo: seconda cifra dispari); bit da 2 = **U/L** (1 = locale: seconda cifra 2, 6, A, E per gli unicast).
- Il MAC di **origine** è sempre unicast.

---

<a id="l11_v"></a>
## 11.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L05, L07 e L09. Annota la sicurezza, poi controlla nel paragrafo 11.10.

<a id="v-l11-01"></a>
### V-L11-01 · riordino

Metti in ordine i campi del frame Ethernet, dal primo che viaggia sul cavo all'ultimo.

- **A.** MAC di origine
- **B.** FCS
- **C.** Preambolo e SFD
- **D.** Tipo
- **E.** MAC di destinazione
- **F.** Dati

<a id="v-l11-02"></a>
### V-L11-02 · calcolo

Un frame porta **1.500 byte** di dati. Quanto è lungo, dalla destinazione all'FCS? E quanto lo è contando anche preambolo e SFD?

<a id="v-l11-03"></a>
### V-L11-03 · scelta singola

Che cosa succede a un frame il cui FCS non corrisponde al calcolo del ricevitore?

- **A.** Viene corretto.
- **B.** Viene scartato.
- **C.** Viene inoltrato con un avviso.
- **D.** Viene rimandato automaticamente da Ethernet.

<a id="v-l11-04"></a>
### V-L11-04 · scelta multipla (più risposte giuste)

Quali di questi indirizzi sono **amministrati localmente** e **unicast**? Seleziona tutte le risposte corrette.

- **A.** `02:11:22:33:44:55`
- **B.** `0a:bb:cc:dd:ee:ff`
- **C.** `08:00:27:12:34:56`
- **D.** `fe:01:02:03:04:05`
- **E.** `01:00:5e:7f:00:01`

<a id="v-l11-05"></a>
### V-L11-05 · vero o falso, con motivazione

«Il MAC di origine di un frame può essere `ff:ff:ff:ff:ff:ff`, quando un PC vuole presentarsi a tutti.»

<a id="v-l11-06"></a>
### V-L11-06 · trova l'errore

Uno studente scrive: «Il campo Tipo `0x0806` indica che il frame trasporta un pacchetto IPv4». Correggi.

<a id="v-l11-07"></a>
### V-L11-07 · risposta aperta

Perché, secondo te, nel frame Ethernet il MAC di destinazione viene **prima** del MAC di origine?

<a id="v-l11-08"></a>
### V-L11-08 · ripasso L09 · scelta singola

Errori CRC in aumento su una porta collegata con un cavo che passa accanto a un grosso motore elettrico. Quale soluzione affronta la causa più probabile?

- **A.** Usare un cavo schermato o spostare il percorso del cavo.
- **B.** Cambiare l'indirizzo IP del PC.
- **C.** Passare da T568B a T568A.
- **D.** Aumentare la MTU.

<a id="v-l11-09"></a>
### V-L11-09 · ripasso L07 · scelta singola

In quale PDU si trovano gli indirizzi MAC?

- **A.** Segmento
- **B.** Pacchetto
- **C.** Frame
- **D.** Dati

<a id="v-l11-10"></a>
### V-L11-10 · ripasso L05 · calcolo

Converti in binario a 8 bit il primo byte del MAC `5c:26:0a:11:22:33`, poi dì se il MAC è unicast o multicast.

---

<a id="l11_s"></a>
## 11.10 Soluzioni ragionate

<a id="s-v-l11-01"></a>
### Soluzione V-L11-01

**Ordine corretto: C, E, A, D, F, B**: preambolo e SFD, destinazione, origine, Tipo, dati, FCS.

<a id="s-v-l11-02"></a>
### Soluzione V-L11-02

- **1.518 byte** dalla destinazione all'FCS: 1.500 + 18.
- **1.526 byte** con preambolo e SFD: 1.518 + 8. È il frame standard più grande, senza etichetta di VLAN.

<a id="s-v-l11-03"></a>
### Soluzione V-L11-03

**Risposta corretta: B.**

- **A.** Il CRC scopre gli errori, non li corregge.
- **B.** Corretta.
- **C.** Ethernet non prevede «avvisi»: chi controlla l'FCS e trova un errore scarta il frame. (Alcuni switch molto veloci cominciano a trasmettere prima di aver letto l'FCS: in quel caso il frame rovinato può passare, e lo scarta chi lo riceve dopo.)
- **D.** Ethernet non rimanda i frame scartati per un FCS sbagliato: se serve, se ne occupa TCP, più in alto.

<a id="s-v-l11-04"></a>
### Soluzione V-L11-04

**Risposte corrette: A, B, D.**

- **A.** Corretta: seconda cifra **2** → bit U/L a 1, I/G a 0.
- **B.** Corretta: seconda cifra **A** → `00001010`, U/L 1, I/G 0.
- **C.** Seconda cifra **8** → `00001000`, U/L 0: universale. (`08:00:27` è un OUI registrato all'IEEE.)
- **D.** Corretta: seconda cifra **E** → `11111110`, U/L 1, I/G 0.
- **E.** Seconda cifra **1**, dispari: multicast.

<a id="s-v-l11-05"></a>
### Soluzione V-L11-05

**Falso.** Il MAC di origine è **sempre unicast**: un frame parte da una sola scheda. `ff:ff:ff:ff:ff:ff` si usa solo come **destinazione**. Un PC che vuole parlare a tutti mette il broadcast come destinazione e il **suo** MAC come origine.

<a id="s-v-l11-06"></a>
### Soluzione V-L11-06

`0x0806` indica **ARP**. IPv4 è `0x0800`. I due valori sono molto simili: è facile confonderli.

<a id="s-v-l11-07"></a>
### Soluzione V-L11-07

Perché chi riceve deve sapere **il prima possibile** se il frame lo riguarda e, per uno switch, **dove** mandarlo. Con la destinazione in testa, una scheda può ignorare subito un frame non suo, e uno switch può cominciare a decidere dopo aver letto appena 6 byte. Una buona risposta cita la rapidità della decisione.

<a id="s-v-l11-08"></a>
### Soluzione V-L11-08

**Risposta corretta: A.**

- **A.** Corretta: le interferenze elettromagnetiche del motore alterano i bit; schermatura o percorso diverso affrontano la causa.
- **B.** L'IP è al livello 3 e non c'entra con i frame rovinati.
- **C.** Le due sequenze sono equivalenti; cambiarle non protegge dai disturbi.
- **D.** La MTU riguarda la grandezza dei dati, non gli errori.

Rileggi [9.2 in L09](L09_rame.md#l09_2).

<a id="s-v-l11-09"></a>
### Soluzione V-L11-09

**Risposta corretta: C.**

- **A.** Nel segmento ci sono le porte.
- **B.** Nel pacchetto ci sono gli indirizzi IP.
- **C.** Corretta.
- **D.** I dati sono il contenuto applicativo.

Rileggi [7.6 in L07](L07_protocolli_e_livelli.md#l07_6).

<a id="s-v-l11-10"></a>
### Soluzione V-L11-10

`5c` = `0101` `1100` = **`01011100`**. Ultimo bit 0: **unicast** (e penultimo 0: universale). Rileggi [5.5 in L05](L05_esadecimale.md#l05_5).

---

<a id="l11_k"></a>
## 11.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L11-01 | I campi del frame Ethernet, in ordine? | Preambolo, SFD, destinazione, origine, Tipo, dati, FCS |
| K-L11-02 | Dimensione minima e massima del frame? | 64 e 1.518 byte (dalla destinazione all'FCS) |
| K-L11-03 | Che cos'è la MTU di Ethernet? | 1.500 byte: il massimo dei dati in un frame |
| K-L11-04 | Valori del Tipo per IPv4, IPv6, ARP? | `0x0800`, `0x86DD`, `0x0806` |
| K-L11-05 | Che cosa succede a un frame con FCS sbagliato? | Viene scartato; Ethernet non lo fa rimandare |
| K-L11-06 | L'indirizzo di broadcast? | `ff:ff:ff:ff:ff:ff` |
| K-L11-07 | Come riconosci un MAC di gruppo? | Seconda cifra del primo byte dispari (bit I/G = 1) |
| K-L11-08 | Come riconosci un MAC unicast locale? | Seconda cifra del primo byte 2, 6, A o E (bit U/L = 1) |
| K-L11-09 | Il MAC di origine può essere di gruppo? | No, è sempre unicast |

---

<a id="l11_f"></a>
## Fonti della lezione

- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*, clausola 3: struttura del frame, lunghezze minima e massima, FCS.
- Cisco, *Inter-Switch Link and IEEE 802.1Q Frame Format*: i campi coperti dall'FCS. <https://www.cisco.com/c/en/us/support/docs/lan-switching/8021q/17056-741-4.html>.
- Cisco Press, *Ethernet Switching*, 7.1 *Ethernet Frames*: il frame con FCS sbagliato viene scartato. <https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=4>.
- Cisco Press, *Ethernet Switching*, 7.2 *Ethernet MAC Address*: il MAC di origine è sempre unicast. <https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=5>.
- IEEE Registration Authority, elenco degli OUI: `08:00:27`. <https://standards-oui.ieee.org/oui/oui.csv>.
- Cisco Packet Tracer, guida in linea, *Simulation Mode: PDU Information*: le schede dei dettagli. <https://tutorials.ptnetacad.net/help/default/mode_simulation_PDUinfo.htm>.
- IEEE Std 802-2024, *Overview and Architecture*, § 8: bit I/G e U/L degli indirizzi MAC (sostituisce l'edizione 2014).
- IEEE Registration Authority, elenco degli EtherType: `0x0800`, `0x0806`, `0x86DD`, `0x8100`.
- RFC 1112 (multicast IPv4 su Ethernet, `01:00:5e`) e RFC 2464 (IPv6 su Ethernet, `33:33`).
- RFC 4541, *Considerations for IGMP and MLD Snooping Switches*: che cosa fa uno switch con i frame multicast. <https://www.rfc-editor.org/rfc/rfc4541.html>.
- Cisco, programma ufficiale dell'esame 200-301 v2.0.

I MAC degli esempi sono inventati, salvo i prefissi di gruppo standard (`01:00:5e`, `33:33`) e il prefisso `08:00:27` citato nella soluzione di V-L11-04.

---

[← Lezione 10 · La fibra e i moduli](L10_fibra_e_moduli.md) · [Indice](../README.md#indice) · [Lezione 12 · Come uno switch impara e inoltra →](L12_switch.md)
