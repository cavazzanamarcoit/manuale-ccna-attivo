<a id="l28"></a>
# Lezione 28 · Trunk 802.1Q

*Parte IV · Le mani sugli apparati*

| | |
| --- | --- |
| **Durata** | Circa due ore. La pausa naturale è dopo il paragrafo 28.5. |
| **Ti serve** | Quaderno e Packet Tracer, con il file `L27_vlan.pkt` del laboratorio precedente. |
| **Prima di questa lezione** | [L27 VLAN e porte di accesso](L27_vlan.md) (creare VLAN, porte di accesso, `show vlan brief`). Utili anche [11.2 in L11](L11_ethernet_frame_mac.md#l11_2) (i campi del frame) e [25.7 in L25](L25_configurazione_base_ssh.md#l25_7) (configurazione di base di uno switch). |
| **Esame CCNA v2.0** | 2.1.b: configurare e verificare i trunk 802.1Q fra switch: VLAN nativa, VLAN ammesse, DTP. Gli stessi trunk tornano verso il router (L36), gli access point e gli hypervisor (L29). |

**Alla fine di questa lezione saprai:**

1. spiegare che cos'è un **trunk** e perché un solo cavo può portare molte VLAN;
2. descrivere l'**etichetta 802.1Q**: dove si inserisce, quanto è lunga, che cosa contiene;
3. spiegare la **VLAN nativa** e perché all'officina sarà la 999;
4. configurare un trunk con le **VLAN ammesse** e senza negoziazione (**DTP**);
5. verificarlo con `show interfaces trunk` e riconoscere i guasti tipici: **VLAN nativa diversa**, VLAN non ammessa o non creata, modi incompatibili.

---

<a id="l28_1"></a>
## 28.1 Il problema di oggi: il secondo switch

È arrivato il secondo switch, `SW2-MAGAZZINO`, un Catalyst compatto. Il tecnico l'ha messo sul banco di prova accanto a `SW1-UFFICIO`, gli ha dato il nome e l'indirizzo di gestione come avete fatto in L25 (`192.168.10.227/28` sull'interfaccia `Vlan99`), ha creato le stesse VLAN di L27 e ha messo le porte Fa0/1–Fa0/8 nella VLAN 20 del magazzino. Poi ha collegato i due switch con un cavo, dalla `Gi0/1` di SW1 alla `Gi0/1` di SW2.

Sul banco ci sono ancora i PC di prova di L27. Il tecnico ne aggiunge uno su SW2, `PC-MAG3` (`192.168.10.196/28`, porta Fa0/2, VLAN 20), e prova un ping verso `PC-MAG1` (`192.168.10.194/28`), che sta su SW1, sempre nella VLAN 20.

> «Stessa VLAN, stessa rete, cavo collegato e verde. Eppure il ping non passa. E Marta mi ha già chiesto: con un solo cavo fra ufficio e magazzino, come fanno a passarci ufficio, magazzino, officina e gestione?»

Le due domande hanno la stessa risposta: il cavo fra due switch deve diventare un **trunk**.

> Nella storia `SW2-MAGAZZINO` è un Catalyst compatto con nomi di porta diversi; nel laboratorio è un 2960 di Packet Tracer come SW1, collegato con `Gi0/1` ↔ `Gi0/1`. Nel testo usiamo i nomi di Packet Tracer.

<a id="l28_p"></a>
### Prova a indovinare

<a id="p-l28-01"></a>
**Prova a indovinare · P-L28-01** · *previsione*

Le due porte `Gi0/1` non sono state configurate: sono nel loro modo predefinito, che su questi switch si chiama *dynamic auto*. Che cosa diventa il collegamento?

- **A.** Un trunk: due switch collegati formano sempre un trunk.
- **B.** Un trunk solo per le VLAN create su entrambi gli switch.
- **C.** Un collegamento spento, finché non lo configuri.
- **D.** Un collegamento di accesso nella VLAN 1: nessuno dei due lati chiede il trunk.

<a id="p-l28-02"></a>
**Prova a indovinare · P-L28-02** · *previsione*

Su un trunk, ogni frame porta scritto a quale VLAN appartiene. Dove pensi che si scriva questa informazione?

- **A.** In un campo aggiunto prima del MAC di destinazione.
- **B.** In un campo di 4 byte inserito fra il MAC di origine e il campo Tipo.
- **C.** In un campo aggiunto dopo l'FCS, in fondo al frame.
- **D.** Nell'intestazione IP del pacchetto, al posto di un campo poco usato.

Le risposte arriveranno nei paragrafi 28.3 e 28.6.

<a id="l28_r"></a>
### Cosa ti serve già sapere

<a id="r-l28-01"></a>
**Controllo lampo · R-L28-01**

Che cos'è una porta di accesso? Il PC collegato sa in quale VLAN si trova?

<details>
<summary>Riscontro</summary>

Una porta che appartiene a **una sola** VLAN. Il PC **non** lo sa: manda frame normali; è lo switch a sapere la VLAN della porta. Rileggi [27.4 in L27](L27_vlan.md#l27_4).

</details>

<a id="r-l28-02"></a>
**Controllo lampo · R-L28-02**

In che ordine stanno i campi di un frame Ethernet, dal MAC di destinazione all'FCS? Quanto è lungo, al massimo, un frame?

<details>
<summary>Riscontro</summary>

MAC di destinazione (6 byte), MAC di origine (6), Tipo (2), dati (46–1.500), FCS (4): al massimo **1.518 byte**. Rileggi [11.2 in L11](L11_ethernet_frame_mac.md#l11_2).

</details>

<a id="r-l28-03"></a>
**Controllo lampo · R-L28-03**

L'interfaccia `Vlan99` di uno switch è `up` / `down`. Che cosa le manca, di solito?

<details>
<summary>Riscontro</summary>

Una porta attiva che appartenga alla VLAN 99 o che la trasporti: finché nessuna porta accesa porta la VLAN 99, la SVI resta giù. Rileggi [27.5 in L27](L27_vlan.md#l27_5).

</details>

---

<a id="l28_2"></a>
## 28.2 Un cavo, molte VLAN

Fra `SW1-UFFICIO` e `SW2-MAGAZZINO` devono passare almeno quattro VLAN: ufficio (10), magazzino (20), officina (30) e gestione (99), e presto gli ospiti (40). Che cosa si potrebbe fare?

**Soluzione ingenua: un cavo per VLAN.** Su ciascuno switch una porta di accesso nella VLAN 10, una nella 20, una nella 30, una nella 99, e quattro cavi fra i due switch. Funziona, ma consuma quattro porte per lato, e ogni VLAN nuova vuol dire un cavo nuovo da tirare fra l'ufficio e il magazzino.

**Soluzione vera: un trunk.** Un **trunk** è un collegamento che porta i frame di **molte** VLAN sullo stesso cavo. Perché lo switch che riceve sappia a quale VLAN appartiene ogni frame, lo switch che lo spedisce gli attacca un'**etichetta** (*tag*) con il numero della VLAN. Chi riceve legge l'etichetta, la toglie e consegna il frame solo alle porte di quella VLAN.

Torna l'analogia del condominio di L27: il trunk è il passaggio di servizio fra due palazzi gemelli. Ogni pacco che ci passa porta un cartellino con il numero dell'appartamento; all'arrivo il portiere legge il cartellino, lo stacca e consegna il pacco solo nell'appartamento giusto.

<a id="t-l28-01"></a>
**Tabella 28.1 · T-L28-01** · porta di accesso e porta trunk

| | Porta di accesso | Porta trunk |
| --- | --- | --- |
| VLAN trasportate | **una** | **molte** (quelle ammesse) |
| Etichetta sui frame | **no**: frame normali | **sì**, 802.1Q, tranne la VLAN nativa |
| Che cosa ci si collega | PC, stampanti, server, telecamere | altri switch, router (L36), a volte access point e hypervisor (L29) |
| Comando | `switchport mode access` | `switchport mode trunk` |
| Dove la vedi | `show vlan brief` | `show interfaces trunk` |

<a id="f-l28-01"></a>
**Figura 28.1**

![Due switch collegati da un trunk. Un frame del magazzino entra in SW1 senza etichetta, riceve l'etichetta della VLAN 20, attraversa il trunk e in SW2 perde l'etichetta, arrivando solo al PC del magazzino. Lo stesso accade a un frame dell'ufficio con l'etichetta della VLAN 10.](../figure/L28/F-L28-01.svg)

Il tag che entra ed esce dal trunk: SW1 aggiunge l'etichetta della VLAN, SW2 la legge, la toglie e consegna il frame solo nella VLAN giusta.

<a id="q-l28-01"></a>
**Ferma e prova · Q-L28-01** · *scelta singola*

Su quale collegamento serve un trunk?

- **A.** Fra lo switch e la stampante dell'ufficio.
- **B.** Fra lo switch e un PC che deve stare in una VLAN diversa dalla 1.
- **C.** Fra due PC della stessa VLAN.
- **D.** Fra due switch che hanno porte nelle VLAN 10, 20 e 99, quando ogni VLAN deve funzionare su entrambi.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** La stampante sta in una sola VLAN e non capisce le etichette: porta di accesso.
- **B.** Basta una porta di accesso nella VLAN scelta (L27).
- **C.** Due PC non si collegano con un trunk, e se sono della stessa VLAN basta una porta di accesso per ciascuno.
- **D.** Corretta: più VLAN sullo stesso cavo.

</details>

---

<a id="l28_3"></a>
## 28.3 L'etichetta 802.1Q

Lo standard delle etichette di VLAN è **IEEE 802.1Q** (in breve *dot1q*, come lo chiama IOS). L'etichetta è lunga **4 byte** e viene **inserita** nel frame fra il **MAC di origine** e il campo **Tipo**.

Ecco la risposta a **P-L28-02**: è la **B**. I MAC restano al loro posto, in testa al frame, così ogni switch può leggerli subito come sempre (L11); subito dopo arrivano i 4 byte dell'etichetta, e poi il Tipo originale, i dati e l'FCS. Prima del MAC di destinazione (**A**) l'etichetta spingerebbe in avanti proprio i campi che lo switch deve leggere per primi. In fondo, dopo l'FCS (**C**), lo switch la leggerebbe solo alla fine del frame. E l'intestazione IP (**D**) è di livello 3: le VLAN sono un affare del livello 2, e un frame può anche non portare IP (per esempio ARP).

<a id="t-l28-02"></a>
**Tabella 28.2 · T-L28-02** · i campi dell'etichetta 802.1Q

| Campo | Bit | Che cosa contiene |
| --- | --- | --- |
| **TPID** (*Tag Protocol Identifier*) | 16 | Sempre **`0x8100`**: sta dove di solito c'è il campo Tipo, e dice «attenzione, qui c'è un'etichetta di VLAN» |
| **PCP** (*Priority Code Point*) | 3 | La **priorità** del frame, da 0 a 7 (detta anche CoS o 802.1p). La userai per la voce (L29) |
| **DEI** (*Drop Eligible Indicator*) | 1 | Segna i frame da scartare per primi in caso di congestione (un tempo si chiamava CFI) |
| **VID** (*VLAN Identifier*) | 12 | Il **numero della VLAN**: 2^12 = 4.096 valori, di cui usabili 1–4094 |

Gli ultimi tre campi insieme (3 + 1 + 12 = 16 bit) si chiamano **TCI** (*Tag Control Information*). Con il TPID fanno 32 bit, cioè i 4 byte.

Il TPID spiega il trucco: ricordi in L11 che `0x8100` nel campo Tipo voleva dire «frame con etichetta di VLAN»? Una scheda che riceve il frame legge `0x8100` dove si aspetta il Tipo, capisce che seguono gli altri 2 byte dell'etichetta e trova il **vero** Tipo (per esempio `0x0800`, IPv4) subito dopo.

**Che cosa cambia nelle dimensioni.** Il frame più grande passa da 1.518 a **1.522 byte** (1.518 + 4). I dati restano al massimo 1.500 byte: l'MTU non cambia. E poiché il contenuto del frame cambia, lo switch che aggiunge o toglie l'etichetta **ricalcola l'FCS**.

<a id="f-l28-02"></a>
**Figura 28.2**

![Confronto fra un frame Ethernet normale e uno con l'etichetta 802.1Q. L'etichetta di 4 byte si inserisce fra il MAC di origine e il campo tipo e contiene il TPID 0x8100 su 16 bit, la priorità su 3 bit, il bit DEI e il numero della VLAN su 12 bit. L'FCS viene ricalcolato e il frame massimo passa da 1.518 a 1.522 byte.](../figure/L28/F-L28-02.svg)

L'etichetta 802.1Q, 4 byte, si inserisce fra il MAC di origine e il Tipo; dentro, TPID `0x8100`, priorità, DEI e il numero della VLAN.

> **Sotto il cofano · ISL, il vecchio concorrente.** Prima che 802.1Q si imponesse, Cisco usava un suo metodo, **ISL** (*Inter-Switch Link*), che invece di inserire un'etichetta **incapsulava** tutto il frame in un'intestazione nuova di 26 byte più un FCS di 4. È obsoleto: gli switch attuali conoscono solo 802.1Q. Alcuni switch più vecchi, che conoscono entrambi, vogliono che tu scelga prima l'incapsulamento (lo vedi in 28.5).

<a id="q-l28-02"></a>
**Ferma e prova · Q-L28-02** · *calcolo*

Un frame trasporta 1.000 byte di dati e attraversa un trunk nella VLAN 20, con l'etichetta. Quanto è lungo sul trunk, dal MAC di destinazione all'FCS? E quanto è lungo quando esce dalla porta di accesso verso il PC?

<details>
<summary>Riscontro</summary>

Sul trunk: 1.000 + 18 + 4 = **1.022 byte**. Verso il PC l'etichetta viene tolta: **1.018 byte**, come in L11.

</details>

<a id="q-l28-03"></a>
**Ferma e prova · Q-L28-03** · *scelta singola*

In un'etichetta 802.1Q, quale campo dice a quale VLAN appartiene il frame?

- **A.** Il TPID, che vale `0x8100`.
- **B.** Il PCP, su 3 bit.
- **C.** Il VID, su 12 bit.
- **D.** Il campo Tipo originale, che si sposta dopo l'etichetta.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Il TPID è uguale per tutte le VLAN: dice solo che c'è un'etichetta.
- **B.** Il PCP è la priorità, non la VLAN.
- **C.** Corretta: il VID, 12 bit, valori usabili 1–4094.
- **D.** Il Tipo originale dice che cosa c'è nei dati (IPv4, ARP…), non la VLAN.

</details>

---

<a id="l28_4"></a>
## 28.4 La VLAN nativa: i frame senza etichetta

Su un trunk quasi tutti i frame hanno l'etichetta. **Quasi**: lo standard prevede che una VLAN viaggi **senza** etichetta. Si chiama **VLAN nativa** (*native VLAN*). Le regole sono due:

- un frame della VLAN nativa esce sul trunk **senza etichetta**;
- un frame che arriva da un trunk **senza etichetta** viene messo nella VLAN nativa.

Per impostazione predefinita la VLAN nativa è la **1**. L'idea nasceva per la compatibilità con apparati che non capiscono le etichette: i loro frame finiscono comunque in una VLAN.

Perché deve essere **uguale** ai due capi? Immagina SW1 con nativa 999 e SW2 con nativa 1. Un frame della VLAN 999 lascia SW1 senza etichetta; SW2 lo riceve senza etichetta e lo mette nella **sua** nativa, la VLAN 1. Il frame è passato da una VLAN all'altra senza nessun router: le due VLAN si sono «fuse» attraverso il trunk. È un errore di configurazione, e anche un rischio.

**Perché all'officina la nativa sarà la 999.** Per tre motivi:

- la VLAN 1 è quella dove finiscono le porte non configurate: meglio non legare i trunk a lei;
- in una VLAN nativa **senza nessun host** non c'è traffico utente che possa viaggiare senza etichetta, e quindi senza controllo;
- un attacco noto, il **salto di VLAN con doppia etichetta** (*double tagging*), sfrutta proprio la VLAN nativa: un malintenzionato in una porta di accesso della stessa VLAN nativa manda un frame con due etichette; il primo switch toglie la prima, il secondo legge la seconda e consegna il frame in una VLAN dove non dovrebbe arrivare. Se nessuna porta di accesso sta nella VLAN nativa, l'attacco non ha da dove partire. Le altre difese della sicurezza di livello 2 le vedrai nella Parte VIII.

Per questo nel piano la **VLAN 999 NATIVA** ha un nome e nessuna rete IP: esiste solo per essere la nativa dei trunk.

> **Nel mondo reale · Etichettare anche la nativa.** Molti switch Cisco permettono di etichettare anche la VLAN nativa con il comando globale `vlan dot1q tag native`: così sul trunk non viaggia più niente senza etichetta. È una difesa in più contro la doppia etichetta, ma va usata su tutti gli switch della rete e non tutti i modelli (né Packet Tracer) la supportano. All'officina basta la 999 senza host.

<a id="q-l28-04"></a>
**Ferma e prova · Q-L28-04** · *scelta singola*

Su un trunk con VLAN nativa 999, arriva un frame **senza etichetta**. In quale VLAN lo mette lo switch?

- **A.** Nella VLAN 999.
- **B.** Nella VLAN 1, la predefinita.
- **C.** In nessuna: un frame senza etichetta su un trunk viene scartato.
- **D.** Nella VLAN della porta di accesso da cui uscirà.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: senza etichetta vuol dire VLAN nativa, qualunque essa sia.
- **B.** La VLAN 1 è la nativa solo finché non la cambi.
- **C.** Non viene scartato: è proprio il caso previsto dalla VLAN nativa.
- **D.** Lo switch decide la VLAN quando il frame **entra**, non quando esce.

</details>

---

<a id="l28_5"></a>
## 28.5 Configurare il trunk

Su un 2960 (e sugli switch Catalyst attuali, che conoscono solo 802.1Q) bastano pochi comandi sull'interfaccia:

| Comando | Che cosa fa |
| --- | --- |
| `switchport mode trunk` | la porta è **sempre** un trunk |
| `switchport trunk native vlan 999` | sceglie la VLAN nativa |
| `switchport trunk allowed vlan 10,20,30,40,99,999` | elenca le VLAN **ammesse** sul trunk |
| `switchport nonegotiate` | spegne la negoziazione automatica (DTP, in 28.6) |

**Le VLAN ammesse.** Per impostazione predefinita un trunk porta **tutte** le VLAN (1–4094). Con `switchport trunk allowed vlan` ne scegli un elenco: le altre vengono scartate su quel trunk. È una buona pratica: su un trunk passa solo ciò che serve. All'officina l'elenco è 10, 20, 30, 40, 99 più la nativa 999, che è prassi comune lasciare fra le ammesse.

<a id="es-l28-01"></a>
**Esempio svolto · ES-L28-01** · il trunk fra `SW1-UFFICIO` e `SW2-MAGAZZINO`

Su **SW1**, prima la VLAN nativa, poi l'interfaccia:

```
SW1-UFFICIO(config)# vlan 999
SW1-UFFICIO(config-vlan)# name NATIVA
SW1-UFFICIO(config-vlan)# exit
SW1-UFFICIO(config)# interface gigabitEthernet 0/1
SW1-UFFICIO(config-if)# description Trunk verso SW2-MAGAZZINO Gi0/1
SW1-UFFICIO(config-if)# switchport mode trunk
SW1-UFFICIO(config-if)# switchport trunk native vlan 999
SW1-UFFICIO(config-if)# switchport trunk allowed vlan 10,20,30,40,99,999
SW1-UFFICIO(config-if)# end
```

Su **SW2**, gli stessi comandi con la descrizione rovesciata (`Trunk verso SW1-UFFICIO Gi0/1`). Anche su SW2 la VLAN 999 va creata: le VLAN non si copiano da sole da uno switch all'altro.

Fra la configurazione di SW1 e quella di SW2 potresti vedere comparire sulla console di SW1 un messaggio come questo:

```
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/1 (999),
 with SW2-MAGAZZINO GigabitEthernet0/1 (1).
```

È **CDP** (L33), un protocollo con cui gli apparati Cisco si presentano ai vicini, che ti avvisa: «qui la nativa è 999, di là è 1». Finché configuri un lato alla volta è normale; quando SW2 ha anche lui la nativa 999, il messaggio smette di ripetersi.

**La verifica principale: `show interfaces trunk`.**

```
SW1-UFFICIO# show interfaces trunk

Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       on           802.1q         trunking      999

Port        Vlans allowed on trunk
Gi0/1       10,20,30,40,99,999

Port        Vlans allowed and active in management domain
Gi0/1       10,20,30,40,99,999

Port        Vlans in spanning tree forwarding state and not pruned
Gi0/1       10,20,30,40,99,999
```

Quattro blocchi, da leggere in ordine:

1. **Mode** `on` = configurato con `switchport mode trunk` (vedrai `auto` o `desirable` per i trunk negoziati); **Status** `trunking` = il trunk è attivo; **Native vlan** 999.
2. **Vlans allowed on trunk**: l'elenco che hai scritto con `allowed vlan`.
3. **Vlans allowed and active in management domain**: le VLAN ammesse **che esistono** su questo switch. Se una VLAN è ammessa ma non l'hai creata, qui manca.
4. **Vlans in spanning tree forwarding state and not pruned**: le VLAN che il trunk sta davvero inoltrando. C'entra lo *Spanning Tree*, che vedrai in L30 e L31: per ora, se le VLAN qui coincidono con quelle del blocco 3, il trunk le porta tutte.

**L'altra vista: `show interfaces … switchport`.**

```
SW1-UFFICIO# show interfaces gigabitEthernet 0/1 switchport
Name: Gi0/1
Switchport: Enabled
Administrative Mode: trunk
Operational Mode: trunk
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: dot1q
Negotiation of Trunking: On
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 999 (NATIVA)
…
Trunking VLANs Enabled: 10,20,30,40,99,999
…
```

Ora le righe che in L27 rimandavano a questa lezione hanno un senso: modo `trunk`, incapsulamento `dot1q`, nativa 999. La riga `Negotiation of Trunking: On` dice che la porta parla ancora DTP: la spegnerai in 28.6.

**La prova del nove.** Da SW1 un ping all'indirizzo di gestione di SW2, che sta nella VLAN 99, dall'altra parte del trunk:

```
SW1-UFFICIO# ping 192.168.10.227
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.10.227, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/3 ms
```

Il primo punto è il ping perso durante la richiesta ARP (L20); poi tutto risponde. L'interfaccia `Vlan99` di SW2, che prima del trunk era `up` / `down`, ora è `up` / `up`: il trunk porta la VLAN 99 (R-L28-03). Per la stessa ragione quella di SW1 resta su anche se il tecnico stacca il portatile dalla Fa0/22; e, finché è collegato lì, dal portatile raggiunge **tutti e due** gli switch. Anche il ping fra PC-MAG3 e PC-MAG1, quello del problema di oggi, ora funziona.

> **Errore tipico · `switchport trunk allowed vlan` senza `add`.** Il comando **sostituisce** l'elenco. Se domani, per aggiungere la VLAN 50, scrivi `switchport trunk allowed vlan 50`, il trunk porterà **solo** la 50: ufficio, magazzino e anche la gestione 99 spariscono, e se eri collegato in SSH attraverso quel trunk perdi la sessione. Per aggiungere si scrive `switchport trunk allowed vlan add 50`; per togliere, `remove`. Esistono anche `all`, `none` ed `except`.

> **All'esame · `switchport trunk encapsulation dot1q`.** Alcuni switch (per esempio i Catalyst 3560 e 3750, anche in Packet Tracer) conoscono sia ISL sia 802.1Q. Lì `switchport mode trunk` viene rifiutato con un messaggio come `Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.` Bisogna prima scegliere: `switchport trunk encapsulation dot1q`. Sul 2960 e sui Catalyst con IOS XE di oggi il comando non serve (spesso non esiste nemmeno).

<a id="q-l28-05"></a>
**Ferma e prova · Q-L28-05** · *scelta singola*

Il trunk di SW1 ammette le VLAN 10,20,30,40,99,999. Il tecnico deve aggiungere la VLAN 50. Quale comando usa?

- **A.** `switchport trunk allowed vlan 50`
- **B.** `switchport trunk native vlan 50`
- **C.** `switchport trunk allowed vlan add 50`
- **D.** `switchport access vlan 50`

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Sostituisce l'elenco: resterebbe solo la 50.
- **B.** Cambia la VLAN nativa, e creerebbe un mismatch con SW2.
- **C.** Corretta: aggiunge la 50 alle VLAN già ammesse.
- **D.** È un comando da porta di accesso: su un trunk non ha effetto sul traffico.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: dove si inserisce l'etichetta 802.1Q e quanto è lunga? Che cosa succede a un frame senza etichetta che arriva da un trunk?

---

<a id="l28_6"></a>
## 28.6 DTP: quando gli switch si mettono d'accordo da soli

Gli switch Cisco possono **negoziare** da soli se un collegamento deve diventare un trunk, con un protocollo proprietario: **DTP** (*Dynamic Trunking Protocol*). Una porta può stare in quattro modi:

| Modo | Comando | Comportamento |
| --- | --- | --- |
| **access** | `switchport mode access` | sempre accesso |
| **trunk** | `switchport mode trunk` | sempre trunk; per impostazione predefinita invia anche messaggi DTP |
| **dynamic desirable** | `switchport mode dynamic desirable` | **chiede** attivamente il trunk: diventa trunk se l'altro lato è trunk, desirable o auto |
| **dynamic auto** | `switchport mode dynamic auto` | **aspetta**: diventa trunk solo se l'altro lato lo chiede (trunk o desirable) |

Il modo predefinito dipende dal modello: sul 2960 e su molti Catalyst attuali è *dynamic auto*; su altri, per esempio i Catalyst 6500, è *dynamic desirable*. Verificalo con `show interfaces … switchport` (riga `Administrative Mode`).

<a id="t-l28-03"></a>
**Tabella 28.3 · T-L28-03** · che cosa diventa il collegamento

| Lato A ↓ · Lato B → | access | dynamic auto | dynamic desirable | trunk |
| --- | --- | --- | --- | --- |
| **access** | accesso | accesso | accesso | **non funziona** |
| **dynamic auto** | accesso | **accesso** | trunk | trunk |
| **dynamic desirable** | accesso | trunk | trunk | trunk |
| **trunk** | **non funziona** | trunk | trunk | trunk |

«Non funziona» vuol dire che un lato manda frame con l'etichetta e l'altro non li capisce: il collegamento è acceso, ma il traffico delle VLAN non passa correttamente.

Ecco la risposta a **P-L28-01**: è la **D**. Due porte in *dynamic auto* **aspettano** entrambe che sia l'altra a chiedere il trunk, e nessuna lo chiede: il collegamento resta di **accesso**, nella VLAN 1 di ciascuna porta. Per questo il ping di PC-MAG3 non passava: la VLAN 20 non attraversava il cavo. Due switch collegati **non** formano un trunk «per forza» (**A**). Il collegamento non è spento (**C**): è acceso e porta la VLAN 1. E una porta di accesso non porta un sottoinsieme di VLAN (**B**): ne porta una sola.

**Perché spegnere DTP.** Lasciare le porte in modo dinamico vuol dire lasciare che **un altro apparato decida** che cosa diventano. Un portatile con il software giusto può fingersi uno switch, chiedere il trunk a una porta *dynamic auto* e ricevere il traffico di **tutte** le VLAN (*switch spoofing*). La regola dell'officina, e di quasi tutte le reti:

- porte verso i dispositivi: `switchport mode access` (L27);
- trunk: `switchport mode trunk` **e** `switchport nonegotiate`, che smette di inviare messaggi DTP.

```
SW1-UFFICIO(config)# interface gigabitEthernet 0/1
SW1-UFFICIO(config-if)# switchport nonegotiate
```

Dopo, `show interfaces gigabitEthernet 0/1 switchport` mostra `Negotiation of Trunking: Off`. Fai lo stesso su SW2.

> **Errore tipico · `nonegotiate` da un lato solo, con l'altro in modo dinamico.** Se SW1 è `trunk` con `nonegotiate` e SW2 è rimasto `dynamic auto`, SW2 non riceve più nessuna richiesta e resta in **accesso**: è la casella «non funziona» della tabella. Con `nonegotiate` l'altro lato deve essere configurato esplicitamente `trunk`. Configura prima `switchport mode trunk` su entrambi gli switch, poi `nonegotiate`.

<a id="q-l28-06"></a>
**Ferma e prova · Q-L28-06** · *scelta singola*

SW-A ha la porta in *dynamic desirable*, SW-B in *dynamic auto*. Che cosa diventa il collegamento?

- **A.** Accesso.
- **B.** Trunk.
- **C.** Non funziona.
- **D.** Dipende da quale switch si accende per primo.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Sarebbe accesso con auto + auto, perché nessuno chiede.
- **B.** Corretta: desirable chiede, auto accetta.
- **C.** «Non funziona» capita fra trunk e access, non fra due modi dinamici.
- **D.** La negoziazione non dipende dall'ordine di accensione.

</details>

---

<a id="l28_7"></a>
## 28.7 Quando il trunk non porta quello che dovrebbe

I guasti tipici di un trunk sono quattro. Tutti si vedono confrontando `show interfaces trunk` **sui due capi**.

1. **VLAN nativa diversa.** Il messaggio CDP di 28.5 si ripete; la colonna *Native vlan* è diversa sui due lati. Il traffico della nativa di un lato finisce nella nativa dell'altro, e Rapid PVST+ (L31) può bloccare le VLAN coinvolte. Rimedio: la stessa nativa ai due capi.
2. **VLAN non ammessa** da un lato. La VLAN manca nella riga *Vlans allowed on trunk* di uno dei due switch: i suoi frame vengono scartati lì. Rimedio: `switchport trunk allowed vlan add …`.
3. **VLAN non creata** su uno switch. È ammessa, ma manca nella riga *allowed and active in management domain* di quello switch: lo switch scarta i frame di una VLAN che per lui non esiste. Rimedio: crearla (`vlan 30`, `name OFFICINA`).
4. **Modi incompatibili.** Un lato è trunk, l'altro accesso (o *dynamic auto* con un `nonegotiate` dall'altra parte): su un lato `show interfaces trunk` non mostra la porta. Rimedio: `switchport mode trunk` su entrambi.

<a id="cg-l28-01"></a>
**Caso guidato · CG-L28-01** · due switch, due versioni

Dopo una modifica, PC-UFF1 (VLAN 10, su SW1) e PC-UFF3 (VLAN 10, su SW2) si parlano, ma i PC del magazzino no, e sulla console compaiono messaggi CDP. Ecco gli estratti.

```
SW1-UFFICIO# show interfaces trunk

Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       on           802.1q         trunking      999

Port        Vlans allowed on trunk
Gi0/1       10,20,30,40,99,999
…
```

```
SW2-MAGAZZINO# show interfaces trunk

Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gi0/1       10,30,40,99,999
…
```

Completa.

1. Le VLAN native sono **____** su SW1 e **____** su SW2: è un **____**, ed è la causa dei messaggi **____**.
2. Nell'elenco delle VLAN ammesse di SW2 manca la VLAN **____**: per questo **____** non comunicano.
3. Su SW2 servono due comandi nell'interfaccia `Gi0/1`: **____** e **____**.

<details>
<summary>Riscontro</summary>

1. **999** su SW1 e **1** su SW2: è un **mismatch della VLAN nativa**, che genera i messaggi **CDP** `NATIVE_VLAN_MISMATCH`.
2. Manca la **20**: i frame del magazzino arrivano a SW2 con l'etichetta 20 e vengono scartati. Per questo i **PC del magazzino** non comunicano fra i due switch. La VLAN 10 c'è, ed è per questo che l'ufficio funziona.
3. `switchport trunk native vlan 999` e `switchport trunk allowed vlan add 20`.

Prima di toccare, verifica che la VLAN 20 esista su SW2 (`show vlan brief`): se mancasse anche lì, dopo averla ammessa la vedresti assente nella riga *allowed and active*.

</details>

<a id="q-l28-07"></a>
**Ferma e prova · Q-L28-07** · *lettura di un output*

Su SW2 leggi:

```
Port        Vlans allowed on trunk
Gi0/1       10,20,30,40,99,999

Port        Vlans allowed and active in management domain
Gi0/1       10,20,40,99,999
```

Che cosa non va?

- **A.** La VLAN 30 è ammessa ma non esiste su SW2.
- **B.** La VLAN 30 non è ammessa sul trunk.
- **C.** La VLAN 30 è bloccata dallo Spanning Tree.
- **D.** Niente: le due righe dicono la stessa cosa.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: «active in management domain» elenca solo le VLAN ammesse che esistono sullo switch. Basta creare la VLAN 30 su SW2.
- **B.** Nella prima riga la 30 c'è: è ammessa.
- **C.** Lo Spanning Tree riguarda il quarto blocco, che qui non vedi.
- **D.** Le righe differiscono proprio per la 30.

</details>

---

<a id="l28_8"></a>
## 28.8 Laboratorio: il trunk del banco di prova

<a id="a-l28-01"></a>
**Attività · A-L28-01** · collegare `SW2-MAGAZZINO`

1. **Il secondo switch.** Parti da `L27_vlan.pkt` e salvalo subito come `L28_trunk.pkt`. Aggiungi un 2960 e chiamalo `SW2-MAGAZZINO`. Dagli la configurazione di base di ES-L25-01, ma senza la porta Fa0/22, che qui non serve, e con un altro indirizzo sull'interfaccia di gestione: `interface vlan 99`, `ip address 192.168.10.227 255.255.255.240`, `no shutdown`.
2. **Le VLAN su SW2.** Crea 10 UFFICIO, 20 MAGAZZINO, 30 OFFICINA, 40 OSPITI, 99 GESTIONE, 999 NATIVA. Metti Fa0/1–Fa0/8 nella VLAN 20 (`description MAGAZZINO`) e Fa0/10 nella VLAN 10 (`description PROVA UFFICIO`). Su SW1 crea la VLAN 999.
3. **I PC.** `PC-MAG3` sulla Fa0/2 di SW2, `192.168.10.196/28`; `PC-UFF3` sulla Fa0/10 di SW2, `192.168.10.168/27`.
4. **Il cavo.** Con un cavo **incrociato** in rame (*Copper Cross-Over*, come in L26) collega `Gi0/1` di SW1 con `Gi0/1` di SW2. Aspetta il verde.
5. **Prima del trunk.** Su entrambi: `show interfaces gigabitEthernet 0/1 switchport`. Che *Administrative Mode* e che *Operational Mode* leggi? Prova il ping da PC-MAG3 a PC-MAG1 (`192.168.10.194`) e da PC-UFF3 a PC-UFF1 (`192.168.10.165`).
6. **Il trunk.** Configura su SW1 la `Gi0/1` come in ES-L28-01. **Prima** di configurare SW2, guarda la console di SW1: compare il messaggio CDP? Poi configura SW2.
7. **La verifica.** `show interfaces trunk` su entrambi; `show vlan brief` su SW1: dove è finita la `Gi0/1`? `show ip interface brief` su SW2: la `Vlan99`, che prima era `up` / `down`, com'è? Ripeti i ping del punto 5 e fai `ping 192.168.10.227` da SW1.
8. **Niente DTP.** `switchport nonegotiate` sulla `Gi0/1` di entrambi; controlla `Negotiation of Trunking`.
9. **Salva** gli switch e il file `L28_trunk.pkt`.

<details>
<summary>Che cosa aspettarsi</summary>

5. *Administrative Mode: dynamic auto*, *Operational Mode: static access*: è P-L28-01. I due ping falliscono: il collegamento porta solo la VLAN 1.
6. Sì: Packet Tracer mostra il messaggio `%CDP-4-NATIVE_VLAN_MISMATCH` sulla console di SW1 (può volerci un minuto: CDP manda i suoi messaggi a intervalli). Appena configuri SW2, smette.
7. `show interfaces trunk` come in 28.5, con nativa 999 su entrambi. In `show vlan brief` la `Gi0/1` **non compare** più: è un trunk. La `Vlan99` di SW2 è `up` / `up` e il ping verso `.227` riesce (il primo ping può andare perso durante la richiesta ARP). I ping fra i PC ora funzionano, VLAN 10 con VLAN 10 e VLAN 20 con VLAN 20. Un PC della VLAN 10 non raggiunge comunque uno della VLAN 20: per quello serve il router (L36).
8. `Negotiation of Trunking: Off`. Il trunk resta su, perché entrambi i lati sono `trunk`.

Se il trunk non sale, segui i quattro guasti di 28.7 confrontando i due `show interfaces trunk`. In alcune versioni di Packet Tracer `show interfaces trunk` mostra blocchi leggermente diversi: i campi principali sono gli stessi.

</details>

<a id="a-l28-02"></a>
**Attività · A-L28-02** · variante senza istruzioni: guasti su ordinazione

Nel file `L28_trunk.pkt` provoca un guasto alla volta, prevedi l'effetto **prima** di provarlo, poi verificalo e ripara:

1. su SW2 togli la VLAN 20 dalle ammesse;
2. su SW2 riporta la nativa alla 1;
3. su SW2 cancella la VLAN 30 (poi ricreala);
4. su SW2 metti la `Gi0/1` in `switchport mode access`.

Per ognuno, annota quale riga di quale `show` ti ha mostrato il problema.

<details>
<summary>Che cosa aspettarsi</summary>

1. I PC della VLAN 20 non si parlano più fra i due switch; su SW2 la 20 sparisce da *Vlans allowed on trunk*. Riparazione: `switchport trunk allowed vlan add 20`.
2. Messaggi CDP di mismatch su entrambi gli switch; *Native vlan* 999 da un lato e 1 dall'altro. Le VLAN con etichetta continuano a passare; il problema riguarda il traffico senza etichetta. Riparazione: nativa 999.
3. Su SW2 la 30 resta in *Vlans allowed on trunk* ma sparisce da *allowed and active*. Riparazione: `vlan 30`, `name OFFICINA`.
4. Su SW2 la porta sparisce da `show interfaces trunk` e ricompare in `show vlan brief` (nella VLAN 1); SW1 la mostra ancora come trunk, ma il traffico delle VLAN non passa. È la casella «non funziona» di T-L28-03. Riparazione: `switchport mode trunk` (e di nuovo `nonegotiate`).

</details>

<a id="ct-l28-01"></a>
**Caso tuo · CT-L28-01** · la ferramenta su due piani (caso inventato)

La Ferramenta Bassi ha uno switch al piano terra (negozio, VLAN 10 CASSE e VLAN 20 MAGAZZINO) e uno al primo piano (VLAN 30 UFFICI). La gestione degli switch sta nella VLAN 90. I due switch sono collegati dalla porta `Gi0/1` di ciascuno. Scrivi la configurazione completa del trunk di **uno** dei due switch, seguendo le buone pratiche di questa lezione, e i due comandi con cui la verifichi. Quale VLAN nativa scegli, e perché?

<details>
<summary>Soluzione</summary>

Una soluzione (la VLAN nativa è una scelta: deve essere senza host e uguale ai due capi):

```
Switch(config)# vlan 999
Switch(config-vlan)# name NATIVA
Switch(config-vlan)# exit
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk native vlan 999
Switch(config-if)# switchport trunk allowed vlan 10,20,30,90,999
Switch(config-if)# switchport nonegotiate
Switch(config-if)# end
Switch# show interfaces trunk
Switch# show interfaces gigabitEthernet 0/1 switchport
```

Una buona risposta: ammette tutte e quattro le VLAN usate (comprese la 30, che al piano terra non ha porte, ma serve per arrivare agli uffici se il router sta al piano terra, e la 90 di gestione); sceglie una nativa **senza host** e diversa dalla 1; ricorda che lo stesso va fatto sull'altro switch, con la stessa nativa, e che tutte le VLAN vanno **create** su entrambi.

</details>

---

<a id="l28_9"></a>
## 28.9 Spiegalo con parole tue

<a id="e-l28-01"></a>
**Spiegalo con parole tue · E-L28-01** · *risposta aperta*

Rispondi a Marta in 5–7 righe: «Con un solo cavo fra ufficio e magazzino, come fanno a passarci ufficio, magazzino, officina e gestione senza mescolarsi?». Usa le parole etichetta, trunk e VLAN nativa.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che il cavo fra gli switch è un **trunk**, che porta molte VLAN;
- spiega l'**etichetta** con il numero della VLAN, messa da uno switch e tolta dall'altro;
- cita la **VLAN nativa** come l'eccezione senza etichetta, e perché all'officina non ha nessun dispositivo.

**Esempio:** «Il cavo fra i due switch è un trunk: ci passano i messaggi di tutti i gruppi, ma ognuno con un'etichetta che dice a quale gruppo appartiene. Lo switch dell'ufficio attacca l'etichetta, quello del magazzino la legge, la stacca e consegna il messaggio solo alle prese di quel gruppo. Così sullo stesso filo viaggiano ufficio, magazzino, officina e gestione senza mescolarsi. C'è un solo gruppo che viaggia senza etichetta, la VLAN nativa: per prudenza le abbiamo dato un numero tutto suo, 999, e non ci colleghiamo niente.»

</details>

---

<a id="l28_r2"></a>
## Riepilogo

- Un **trunk** porta molte VLAN su un solo collegamento, distinguendole con un'**etichetta**; una porta di accesso ne porta una sola, senza etichetta.
- **802.1Q**: 4 byte inseriti fra **MAC di origine** e **Tipo**: TPID **`0x8100`** (16 bit), PCP priorità (3), DEI (1), **VID** (12 bit, VLAN 1–4094). Frame massimo **1.522 byte**; FCS ricalcolato. ISL è obsoleto.
- **VLAN nativa**: viaggia **senza etichetta**; i frame senza etichetta finiscono lì. Predefinita 1; deve essere **uguale** ai due capi (altrimenti messaggi CDP `NATIVE_VLAN_MISMATCH` e VLAN che si mescolano). All'officina **999**, senza host.
- Configurazione: `switchport mode trunk`, `switchport trunk native vlan 999`, `switchport trunk allowed vlan …` (**`add`** per aggiungere!), `switchport nonegotiate`. Su alcuni switch prima `switchport trunk encapsulation dot1q`.
- **DTP**: modi access, trunk, dynamic desirable (chiede), dynamic auto (aspetta). auto + auto = accesso; trunk + access = non funziona. Buona pratica: modi espliciti e DTP spento.
- Verifica: `show interfaces trunk` (modo, stato, nativa, VLAN ammesse, attive, inoltrate) e `show interfaces … switchport`. Un trunk attivo cercalo lì, non in `show vlan brief`.

---

<a id="l28_v"></a>
## 28.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L27, L11, L05 e L12. Annota la sicurezza, poi controlla nel paragrafo 28.11.

<a id="v-l28-01"></a>
### V-L28-01 · scelta singola

Quanto è lunga l'etichetta 802.1Q, e quanti bit ha il campo della VLAN?

- **A.** 4 byte; 12 bit
- **B.** 2 byte; 12 bit
- **C.** 4 byte; 16 bit
- **D.** 26 byte; 15 bit

<a id="v-l28-02"></a>
### V-L28-02 · scelta singola

Due switch: SW-A con la porta in `switchport mode trunk`, SW-B con la porta in `switchport mode access`. Che cosa succede?

- **A.** Il collegamento diventa un trunk, perché SW-A lo impone.
- **B.** Il collegamento diventa di accesso, perché vince il modo più restrittivo.
- **C.** Il collegamento non funziona correttamente: un lato etichetta, l'altro no.
- **D.** I due switch scelgono con DTP il modo migliore.

<a id="v-l28-03"></a>
### V-L28-03 · trova l'errore

Per aggiungere le VLAN 50 e 60 al trunk `Gi0/1`, che oggi porta 10,20,30,40,99,999, un collega scrive `switchport trunk allowed vlan 50,60`. Che cosa succede, e che cosa avrebbe dovuto scrivere?

<a id="v-l28-04"></a>
### V-L28-04 · scelta multipla

Un trunk 802.1Q ha la VLAN nativa 999 e le impostazioni predefinite per il resto. Quali affermazioni sono vere? Seleziona tutte le risposte corrette.

- **A.** I frame della VLAN 999 viaggiano senza etichetta.
- **B.** I frame della VLAN 1 viaggiano senza etichetta.
- **C.** I frame della VLAN 10 viaggiano con l'etichetta 10.
- **D.** Un frame che arriva senza etichetta viene messo nella VLAN 999.
- **E.** Un frame che arriva senza etichetta viene scartato.

<a id="v-l28-05"></a>
### V-L28-05 · lettura di un output

```
Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       auto         802.1q         trunking      1
```

Che cosa ti dice questa riga, e che cosa cambieresti seguendo le buone pratiche dell'officina?

<a id="v-l28-06"></a>
### V-L28-06 · riordino

Metti in ordine i passi per creare il trunk fra SW1 e SW2 senza mai passare per la casella «non funziona» della tabella DTP.

- **A.** `switchport nonegotiate` su SW1 e su SW2.
- **B.** Creare la VLAN 999 su entrambi gli switch.
- **C.** `switchport mode trunk` e `switchport trunk native vlan 999` su SW2.
- **D.** `switchport mode trunk` e `switchport trunk native vlan 999` su SW1.
- **E.** Verificare con `show interfaces trunk` su entrambi.

<a id="v-l28-07"></a>
### V-L28-07 · vero o falso, con motivazione

«Se la VLAN nativa è diversa ai due capi, il trunk si spegne.»

<a id="v-l28-08"></a>
### V-L28-08 · scenario

Un portatile collegato a una presa dell'ufficio riesce a ricevere il traffico di tutte le VLAN. La porta era stata lasciata nella configurazione predefinita. Che cosa è probabilmente successo, e quali comandi lo avrebbero evitato?

<a id="v-l28-09"></a>
### V-L28-09 · ripasso L27 · scelta singola

La `Gi0/1` di SW1 è un trunk attivo. Quale comando ti mostra quali VLAN sono **ammesse** su quel trunk?

- **A.** `show mac address-table`
- **B.** `show vlan brief`
- **C.** `show interfaces trunk`
- **D.** `show ip interface brief`

<a id="v-l28-10"></a>
### V-L28-10 · ripasso L11 · calcolo

Un frame trasporta il massimo dei dati (1.500 byte) su un trunk, con l'etichetta. Quanto è lungo dal MAC di destinazione all'FCS? E contando anche preambolo e SFD?

<a id="v-l28-11"></a>
### V-L28-11 · ripasso L05 · calcolo

Il TPID vale `0x8100`. Scrivilo in binario (16 bit) e in decimale.

<a id="v-l28-12"></a>
### V-L28-12 · ripasso L12 · scelta singola

Un frame della VLAN 20 con destinazione **sconosciuta** arriva a SW2 dal trunk. Su quali porte lo inonda SW2?

- **A.** Sulle porte di accesso della VLAN 20 e sugli altri trunk che ammettono la VLAN 20, tranne quella di ingresso.
- **B.** Su tutte le porte tranne il trunk.
- **C.** Solo sul trunk, per rimandarlo indietro.
- **D.** Da nessuna parte: i frame sconosciuti si scartano.

---

<a id="l28_s"></a>
## 28.11 Soluzioni ragionate

<a id="s-v-l28-01"></a>
### Soluzione V-L28-01

**Risposta corretta: A.**

- **A.** Corretta: 4 byte in tutto; VID di 12 bit.
- **B.** 2 byte è solo il TPID (o solo il TCI).
- **C.** 16 bit è il TPID, o l'intero TCI; la VLAN ne usa 12.
- **D.** 26 byte è l'intestazione di ISL, non di 802.1Q.

Rileggi [28.3](#l28_3).

<a id="s-v-l28-02"></a>
### Soluzione V-L28-02

**Risposta corretta: C.**

- **A.** SW-B in modo access non accetta di diventare trunk.
- **B.** Non c'è un modo che «vince»: SW-A resta trunk comunque.
- **C.** Corretta: SW-A manda frame etichettati che SW-B non si aspetta. È la casella «non funziona» di T-L28-03.
- **D.** I modi sono fissi da entrambi i lati: non c'è niente da negoziare.

Rileggi [28.6](#l28_6).

<a id="s-v-l28-03"></a>
### Soluzione V-L28-03

Il comando **sostituisce** l'elenco: il trunk porterà solo le VLAN 50 e 60, e ufficio, magazzino, officina, ospiti, gestione e nativa smettono di passare (e un'eventuale sessione SSH attraverso il trunk cade). Il comando giusto: `switchport trunk allowed vlan add 50,60`. Rileggi [28.5](#l28_5).

<a id="s-v-l28-04"></a>
### Soluzione V-L28-04

**Risposte corrette: A, C, D.**

- **A.** Corretta: solo la nativa viaggia senza etichetta.
- **B.** Con la nativa cambiata in 999, anche la VLAN 1 viaggia con l'etichetta.
- **C.** Corretta: ogni VLAN diversa dalla nativa porta il suo numero.
- **D.** Corretta: senza etichetta vuol dire VLAN nativa, anche in arrivo.
- **E.** Non viene scartato: la nativa esiste proprio per questi frame.

Rileggi [28.4](#l28_4).

<a id="s-v-l28-05"></a>
### Soluzione V-L28-05

La porta `Gi0/1` è un trunk attivo (`trunking`) ottenuto per **negoziazione**: il suo modo è *dynamic auto* e l'altro lato ha chiesto il trunk. La nativa è la predefinita, **1**. Seguendo le buone pratiche: `switchport mode trunk`, `switchport trunk native vlan 999` (uguale all'altro capo), `switchport trunk allowed vlan` con l'elenco necessario, `switchport nonegotiate`. Rileggi [28.6](#l28_6).

<a id="s-v-l28-06"></a>
### Soluzione V-L28-06

**Ordine corretto: B, D, C, A, E.** (Vale anche B, C, D, A, E: puoi cominciare dall'uno o dall'altro switch.)

La VLAN nativa deve esistere prima. Con SW1 in `trunk` e SW2 ancora in *dynamic auto*, DTP fa salire il trunk (trunk + auto = trunk): non si passa mai da «non funziona». Il `nonegotiate` va **dopo**, quando entrambi sono `trunk`; messo prima su SW1, lascerebbe SW2 in accesso. Infine la verifica. Fra i passi D e C vedrai per poco il messaggio CDP di nativa diversa: è atteso.

<a id="s-v-l28-07"></a>
### Soluzione V-L28-07

**Falso.** Il trunk resta acceso e le VLAN con l'etichetta continuano a passare. Il problema riguarda il traffico **senza** etichetta, che finisce nella nativa sbagliata dall'altra parte; CDP lo segnala con `NATIVE_VLAN_MISMATCH` e lo Spanning Tree può bloccare le VLAN coinvolte (L31). Rileggi [28.4](#l28_4) e [28.7](#l28_7).

<a id="s-v-l28-08"></a>
### Soluzione V-L28-08

La porta era in modo dinamico (*dynamic auto* o *desirable*): il portatile, con un software apposito, si è finto uno switch e ha chiesto il trunk con **DTP**, ottenendolo (*switch spoofing*). Lo avrebbe evitato `switchport mode access` (con la VLAN giusta) sulla porta. In generale, sui trunk si aggiunge anche `switchport nonegotiate`. Le porte inutilizzate, poi, andrebbero spente (L29). Rileggi [28.6](#l28_6).

<a id="s-v-l28-09"></a>
### Soluzione V-L28-09

**Risposta corretta: C.**

- **A.** Mostra quali MAC lo switch ha imparato, su quale porta e in quale VLAN: non le VLAN ammesse.
- **B.** Mostra le VLAN dello switch e le porte assegnate a ciascuna: non dice che cosa ammette un trunk.
- **C.** Corretta: il secondo blocco, *Vlans allowed on trunk*, è l'elenco delle VLAN ammesse.
- **D.** Mostra indirizzo IP e stato delle interfacce: di VLAN ammesse non parla.

Rileggi [27.5 in L27](L27_vlan.md#l27_5) e [28.5](#l28_5).

<a id="s-v-l28-10"></a>
### Soluzione V-L28-10

1.500 + 18 + 4 = **1.522 byte**. Con preambolo (7) e SFD (1): 1.522 + 8 = **1.530 byte**. Rileggi [11.2 in L11](L11_ethernet_frame_mac.md#l11_2).

<a id="s-v-l28-11"></a>
### Soluzione V-L28-11

Ogni cifra esadecimale vale 4 bit: 8 = `1000`, 1 = `0001`, 0 = `0000`, 0 = `0000`. Quindi **`1000 0001 0000 0000`**. In decimale: 8 × 4096 + 1 × 256 = 32.768 + 256 = **33.024**. Rileggi [5.4 in L05](L05_esadecimale.md#l05_4) e [5.6](L05_esadecimale.md#l05_6).

<a id="s-v-l28-12"></a>
### Soluzione V-L28-12

**Risposta corretta: A.**

- **A.** Corretta: porte di accesso della VLAN 20 e trunk che la ammettono, tranne quello da cui è entrato.
- **B.** Il flooding resta dentro la VLAN 20: le porte delle altre VLAN non lo ricevono.
- **C.** Uno switch non rimanda mai un frame dalla porta da cui è entrato.
- **D.** I frame con destinazione sconosciuta si inondano (L12), non si scartano.

Rileggi [12.3 in L12](L12_switch.md#l12_3).

---

<a id="l28_k"></a>
## 28.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L28-01 | Che cos'è un trunk? | Un collegamento che porta più VLAN, distinte da un'etichetta |
| K-L28-02 | Dove si inserisce l'etichetta 802.1Q e quanto è lunga? | Fra MAC di origine e Tipo; 4 byte |
| K-L28-03 | Campi dell'etichetta 802.1Q? | TPID `0x8100` (16 bit), PCP (3), DEI (1), VID (12) |
| K-L28-04 | Frame massimo con etichetta? | 1.522 byte (1.518 + 4) |
| K-L28-05 | Che cos'è la VLAN nativa? | La VLAN che viaggia senza etichetta sul trunk; predefinita 1 |
| K-L28-06 | Sintomo di una nativa diversa ai due capi? | Messaggio CDP `NATIVE_VLAN_MISMATCH`; traffico senza etichetta nella VLAN sbagliata |
| K-L28-07 | Come si aggiunge una VLAN alle ammesse? | `switchport trunk allowed vlan add N` |
| K-L28-08 | dynamic auto + dynamic auto? | Accesso: nessuno chiede il trunk |
| K-L28-09 | Come si spegne DTP su un trunk? | `switchport nonegotiate` (con `switchport mode trunk`) |
| K-L28-10 | Comando principale di verifica dei trunk? | `show interfaces trunk` |

---

<a id="l28_f"></a>
## Fonti della lezione

- IEEE Std 802.1Q-2022, *Bridges and Bridged Networks*: formato dell'etichetta (TPID `0x8100`, PCP, DEI, VID), VLAN nativa (PVID).
- IEEE Std 802.3-2022, clausola 3: frame con etichetta, lunghezza massima 1.522 byte.
- Cisco, *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)* e *VLAN Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*: trunk, `allowed vlan`, `native vlan`, DTP e modi predefiniti, `switchport nonegotiate`; *Command Reference, Cisco IOS XE Dublin 17.12.x*: `vlan dot1q tag native`.
- Cisco, *Cisco IOS Cisco Discovery Protocol Command Reference*: CDP versione 2 annuncia la VLAN nativa; testo del messaggio `%CDP-4-NATIVE_VLAN_MISMATCH` (non riscontrato).
- Cisco, *Layer 2 LAN Port Configuration* (Catalyst 6500, IOS 15.4SY): modo predefinito *dynamic desirable*. <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst6500/ios/15-4SY/config_guide/sup6T/15_3_sy_swcg_6T/layer2.html>.
- Cisco, E. Vyncke, presentazione SEC-206 sulla sicurezza del livello 2 (2006): salto di VLAN con doppia etichetta e difese. <https://www.cisco.com/c/dam/global/da_dk/assets/docs/security2006/Security2006_Eric_Vyncke_2.pdf>.
- Cisco, *Configure Inter-VLAN Routing with Catalyst Switches* (documento 41260): i quattro blocchi di `show interfaces trunk`.
- Cisco Networking Academy, guida in linea di Packet Tracer, elenco dei comandi del 2960: `vlan dot1q tag native` non c'è.
- Cisco Networking Academy, Packet Tracer: comandi e uscite sul 2960; necessità di `switchport trunk encapsulation dot1q` sul 3560.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 2.1.b.

Gli output sono abbreviati; tempi e contatori del ping sono d'esempio. Il modo DTP predefinito, il supporto di ISL e di `vlan dot1q tag native` e la forma esatta dei messaggi variano fra modelli e versioni. La Ferramenta Bassi di CT-L28-01 è un caso inventato.

---

[← Lezione 27 · VLAN e porte di accesso](L27_vlan.md) · [Indice](../README.md#indice) · [Lezione 29 · Collegare il bordo della rete →](L29_bordo_rete.md)
