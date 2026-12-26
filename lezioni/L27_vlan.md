<a id="l27"></a>
# Lezione 27 · VLAN e porte di accesso

*Parte IV · Le mani sugli apparati*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 27.4. |
| **Ti serve** | Quaderno e Packet Tracer, con il file `L25_ssh.pkt`, per il laboratorio 27.7. |
| **Prima di questa lezione** | [L12 Come uno switch impara e inoltra](L12_switch.md) (tabella MAC, dominio di broadcast) e [L25 Configurazione di base e accesso SSH](L25_configurazione_base_ssh.md#l25) (modi di configurazione, nome, salvataggio, SVI di gestione nella VLAN 99). |
| **Esame CCNA v2.0** | 2.2: configurare le porte verso i dispositivi, a partire dalla VLAN di una porta di accesso. È la base di 2.1.b (trunk, L28) e di tutta la Parte IV. |

**Alla fine di questa lezione saprai:**

1. spiegare che cos'è una **VLAN** e perché divide un switch in più **domini di broadcast**;
2. conoscere i **numeri** delle VLAN: quelli usabili, quelli riservati e la VLAN 1;
3. **creare** le VLAN e dare loro un nome su uno switch Cisco;
4. configurare una **porta di accesso** e assegnarla a una VLAN;
5. verificare il risultato con `show vlan brief`, `show interfaces … switchport` e la tabella MAC, e riconoscere gli errori più comuni.

---

<a id="l27_1"></a>
## 27.1 Il problema di oggi: le etichette stampate in ufficio

Lunedì mattina la stampante dell'ufficio sputa trenta pagine di etichette per il magazzino. Nessuno in ufficio ha stampato niente: è stato Giorgio, dal tablet del magazzino, che nell'elenco delle stampanti ha scelto quella sbagliata. Il tablet le vede **tutte**, perché nella rete piatta dell'officina (`192.168.10.0/24`, L13) ogni dispositivo sente gli annunci di tutti gli altri.

> «Non voglio che il magazzino veda le stampanti dell'ufficio, e tanto meno le cartelle della contabilità. Ma non voglio nemmeno tirare un secondo impianto di cavi. Si può?»

Il tecnico sorride e indica lo switch gestito appena arrivato, che da L24 sta sul banco di prova accanto alla rete vecchia: `SW1-UFFICIO`. «Si può, con lo stesso switch. Si chiamano **VLAN**. Le prepariamo qui sul banco: gli utenti restano sulla rete vecchia finché tutto non è pronto.» Poi ti passa la tastiera.

Oggi crei le VLAN dell'officina e assegni le prime porte. Il tablet di Giorgio non cambierà ancora: la rete nuova entrerà in funzione nel «sabato della migrazione» (L37).

> Nello switch vero, un Catalyst con IOS XE, le porte si chiamano `GigabitEthernet1/0/1`, `GigabitEthernet1/0/2`… Nel laboratorio usiamo il 2960-24TT di Packet Tracer, con le porte da `Fa0/1` a `Fa0/24` più `Gi0/1` e `Gi0/2`. Nel testo usiamo i nomi di Packet Tracer; i comandi sono gli stessi.

<a id="l27_p"></a>
### Prova a indovinare

<a id="p-l27-01"></a>
**Prova a indovinare · P-L27-01** · *previsione*

Sullo switch, la porta Fa0/1 è nella VLAN 10 e la porta Fa0/11 nella VLAN 20. Al PC sulla Fa0/1 dai `192.168.10.165/27`, al PC sulla Fa0/11 `192.168.10.167/27`: stessa rete IP, nessun gateway. Il ping fra i due funziona?

- **A.** Sì: stesso switch e stessa rete IP bastano.
- **B.** Sì, perché lo switch inoltra i frame unicast fra tutte le sue porte.
- **C.** Sì, ma solo dopo aver configurato un gateway sui due PC.
- **D.** No: i due PC sono in due VLAN diverse.

<a id="p-l27-02"></a>
**Prova a indovinare · P-L27-02** · *previsione*

Su uno switch a 24 porte, sei porte sono nella VLAN 10, due nella VLAN 20, tutte le altre nella VLAN 1. Quanti domini di broadcast ci sono?

- **A.** Uno: è un solo switch.
- **B.** Due: VLAN 10 e VLAN 20.
- **C.** Tre: uno per ogni VLAN.
- **D.** Ventiquattro: uno per porta.

Le risposte arriveranno nei paragrafi 27.2 e 27.5.

<a id="l27_r"></a>
### Cosa ti serve già sapere

<a id="r-l27-01"></a>
**Controllo lampo · R-L27-01**

Che cos'è un dominio di broadcast? Senza VLAN, chi lo ferma?

<details>
<summary>Riscontro</summary>

È l'insieme dei dispositivi raggiunti da un broadcast. Gli switch lo **estendono**, il **router** lo ferma: ogni interfaccia di router delimita un dominio. Rileggi [12.6 in L12](L12_switch.md#l12_6).

</details>

<a id="r-l27-02"></a>
**Controllo lampo · R-L27-02**

Nel piano di L17 il magazzino ha la rete `192.168.10.192/28`. Qual è il primo host e quale l'ultimo?

<details>
<summary>Riscontro</summary>

Primo host `192.168.10.193` (il futuro gateway), ultimo `192.168.10.206`; il broadcast è `.207`. Rileggi [17.4 in L17](L17_subnetting_3.md#l17_4).

</details>

<a id="r-l27-03"></a>
**Controllo lampo · R-L27-03**

Che prompt ha lo switch quando sei in configurazione globale? E come salvi la configurazione perché sopravviva a un riavvio?

<details>
<summary>Riscontro</summary>

`SW1-UFFICIO(config)#`; si salva da modo privilegiato con `copy running-config startup-config` (o `write memory`). Rileggi [24.4](L24_ios.md#l24_4) e [24.6 in L24](L24_ios.md#l24_6).

</details>

---

<a id="l27_2"></a>
## 27.2 Uno switch, tanti switch: che cos'è una VLAN

Ricordi L12? Uno switch inonda i broadcast su **tutte** le porte, e tutti i dispositivi collegati formano un solo **dominio di broadcast**. Per dividere quel dominio serviva un router.

Una **VLAN** (*Virtual LAN*, rete locale virtuale) è un gruppo di porte dello switch che si comporta **come uno switch a sé**. Se configuri due VLAN, è come se nella stessa scatola ci fossero due switch separati, senza nessun cavo fra loro:

- un broadcast entrato da una porta della VLAN 10 viene inondato **solo** sulle porte della VLAN 10;
- lo switch tiene la tabella MAC **separata per VLAN**: un MAC imparato nella VLAN 10 non serve a inoltrare frame della VLAN 20;
- un frame **non passa mai** da una VLAN all'altra dentro lo switch. Per far parlare due VLAN serve un apparato di livello 3, un router o uno switch di livello 3: lo farai in L36.

Pensa a un condominio. Il palazzo è lo switch; le VLAN sono gli appartamenti. Chi parla ad alta voce in un appartamento si fa sentire da tutti quelli di casa sua, non dai vicini. Per andare da un appartamento all'altro bisogna uscire sul pianerottolo e bussare: il «pianerottolo» è il router. L'analogia zoppica in un punto: nel condominio i muri sono fissi, mentre le VLAN le sposti con un comando. La porta 5 oggi è nell'«appartamento» ufficio, domani può essere nel magazzino, senza toccare un cavo.

<a id="f-l27-01"></a>
**Figura 27.1**

![Uno switch con porte di due colori: blu per la VLAN 10, arancione per la VLAN 20. Un broadcast inviato da un PC arancione raggiunge solo l'altro PC arancione; non arriva ai PC blu. Lo switch si comporta come due switch separati.](../figure/L27/F-L27-01.svg)

Il broadcast resta nella sua VLAN: lo switch lo inonda solo sulle porte della stessa VLAN.

**Perché conviene?** Quattro motivi, tutti presenti all'officina:

- **Separazione e sicurezza.** Il magazzino non vede le stampanti e le cartelle dell'ufficio: per raggiungerle dovrebbe passare da un router, dove si possono mettere regole (le ACL, L55).
- **Meno rumore.** Ogni broadcast disturba solo la sua VLAN, non tutta la rete.
- **Ordine per funzione, non per posizione.** Un PC dell'ufficio che sta fisicamente in magazzino può stare nella VLAN dell'ufficio: decide la porta, non la stanza.
- **Regole diverse per gruppi diversi.** Gli ospiti del Wi-Fi in una VLAN che va solo su Internet; i telefoni in una VLAN con la priorità alla voce (L29).

Ecco la risposta a **P-L27-02**: è la **C**. Ogni VLAN è un dominio di broadcast, compresa la VLAN 1, dove stanno tutte le porte che non hai toccato: tre VLAN con porte, tre domini. Uno solo (**A**) era vero prima delle VLAN, come in L12. Contarne due (**B**) dimentica la VLAN 1, che esiste sempre. Ventiquattro (**D**) confonde il dominio di broadcast con il **dominio di collisione**, che in uno switch è uno per porta (L12).

> **All'esame · Una VLAN, una rete IP.** La regola che userai sempre: **una VLAN = un dominio di broadcast = una sottorete IP**. Se una domanda mostra due VLAN con indirizzi della stessa rete, o una VLAN con due reti, c'è un errore di progetto.

<a id="q-l27-01"></a>
**Ferma e prova · Q-L27-01** · *scelta multipla (più risposte giuste)*

Quali affermazioni sulle VLAN sono vere? Seleziona tutte le risposte corrette.

- **A.** Un broadcast entrato da una porta della VLAN 10 esce solo dalle porte della VLAN 10.
- **B.** Lo switch inoltra un frame dalla VLAN 10 alla VLAN 20 se conosce il MAC di destinazione.
- **C.** Per far comunicare due VLAN serve un apparato di livello 3.
- **D.** Due porte nella stessa VLAN si comportano come due porte dello stesso switch semplice.
- **E.** Ogni VLAN richiede un cavo separato fra il PC e lo switch.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, D.**

- **A.** Corretta: il flooding resta dentro la VLAN.
- **B.** Lo switch non fa mai passare un frame da una VLAN all'altra, neanche se conosce il MAC: la tabella MAC è separata per VLAN.
- **C.** Corretta: un router o uno switch di livello 3 (L36).
- **D.** Corretta: dentro una VLAN valgono le regole di L12, apprendimento, inoltro e flooding.
- **E.** Il PC usa il suo solito cavo: è la **porta** dello switch a essere assegnata a una VLAN.

</details>

---

<a id="l27_3"></a>
## 27.3 I numeri delle VLAN e il piano dell'officina

Ogni VLAN ha un **numero**, il *VLAN ID* (VID), e facoltativamente un **nome**. Il numero è quello che conta: il nome serve a te e ai colleghi. Il VID occupa **12 bit** (vedrai dove in L28): i valori possibili sono 2^12 = 4.096, da 0 a 4095, ma **0 e 4095 sono riservati**. Le VLAN usabili vanno quindi da **1 a 4094**.

<a id="t-l27-01"></a>
**Tabella 27.1 · T-L27-01** · i numeri delle VLAN su uno switch Cisco

| Numeri | Nome | Che cosa sono |
| --- | --- | --- |
| 0 e 4095 | riservati | non sono VLAN: non puoi crearle né assegnarle a una porta |
| **1** | VLAN predefinita (*default*) | esiste sempre e **non si può cancellare**. Tutte le porte nascono qui |
| 2–1001 | intervallo normale | le VLAN di tutti i giorni |
| 1002–1005 | riservate | VLAN storiche per FDDI e Token Ring, tecnologie scomparse: esistono, non si cancellano, non si usano |
| 1006–4094 | intervallo esteso (*extended*) | VLAN per reti grandi; su alcuni switch richiedono impostazioni particolari (vedi «Sotto il cofano», in questo paragrafo) |

L'intervallo «normale», nei documenti Cisco, è 1–1005; l'esteso 1006–4094.

**Perché non lasciare tutto nella VLAN 1?** Perché è la VLAN che tutti conoscono: ogni porta non configurata ci finisce dentro, e con lei chiunque si colleghi a una presa libera. Inoltre gli switch Cisco la usano per alcuni messaggi di servizio. La buona pratica, che seguirai in tutto il libro, è **non mettere utenti nella VLAN 1**: ogni porta va in una VLAN scelta da te, e le porte che non servono vanno in una VLAN «parcheggio», spente (L29).

Il piano delle VLAN dell'officina lo avete già scritto, tu e il tecnico, quando avete fatto il piano degli indirizzi (L17). Oggi gli diamo i numeri:

<a id="t-l27-02"></a>
**Tabella 27.2 · T-L27-02** · le VLAN dell'Officina Rossi

| VLAN | Nome | Rete IPv4 | Che cosa ci va | Quando |
| --- | --- | --- | --- | --- |
| 10 | UFFICIO | `192.168.10.160/27` | PC dell'ufficio, server del gestionale, stampante | oggi |
| 20 | MAGAZZINO | `192.168.10.192/28` | etichettatrice, tablet del magazzino | oggi |
| 30 | OFFICINA | `192.168.10.208/28` | stazione di diagnosi, tablet dei meccanici | oggi |
| 40 | OSPITI | `192.168.10.0/25` | Wi-Fi dei clienti | oggi (si usa dalla Parte VII) |
| 99 | GESTIONE | `192.168.10.224/28` | indirizzi di gestione di switch e access point | oggi (la SVI c'è da L25) |
| 999 | NATIVA | — | nessun host | L28 |
| 50, 60 | VOCE, TELECAMERE | le sceglierete in L29 | telefoni, telecamere | L29 |
| 998 | PARCHEGGIO | — | porte inutilizzate | L29 |

Nota la regola di 27.2 applicata: ogni VLAN che ospita dispositivi ha la **sua** rete IP. La 998 e la 999 non ne hanno, perché non ospitano nessuno.

> **Sotto il cofano · Dove finiscono le VLAN, e che cos'è VTP.** Su molti switch Cisco le VLAN dell'intervallo normale non si salvano nella configurazione, ma in un file a parte nella memoria flash, `vlan.dat`. Per questo `show running-config` a volte **non** mostra le righe `vlan 10` / `name UFFICIO`, e cancellare la configurazione salvata non cancella le VLAN: resta `vlan.dat`. Il motivo è un vecchio protocollo Cisco, **VTP** (*VLAN Trunking Protocol*), pensato per copiare l'elenco delle VLAN da uno switch all'altro. In modalità VTP *transparent* o *off* le VLAN compaiono anche nella running-config, e in queste modalità sono disponibili le VLAN estese (con VTP versione 1 e 2). VTP non è negli obiettivi della v2.0 e in molte reti lo si spegne, perché un errore può cancellare le VLAN di tutti gli switch. Il comportamento preciso dipende dal modello e dalla versione: verificalo sul tuo apparato con `show vtp status`.

<a id="q-l27-02"></a>
**Ferma e prova · Q-L27-02** · *scelta singola*

Quale di queste VLAN puoi creare e usare per gli utenti su uno switch Cisco?

- **A.** VLAN 0
- **B.** VLAN 1003
- **C.** VLAN 4095
- **D.** VLAN 999

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Lo 0 è riservato: non identifica nessuna VLAN.
- **B.** 1002–1005 sono le VLAN storiche riservate: esistono già e non si usano.
- **C.** Anche 4095 è riservato. L'ultima VLAN usabile è la 4094.
- **D.** Corretta: 999 è nell'intervallo normale. All'officina sarà la VLAN nativa dei trunk (L28).

</details>

---

<a id="l27_4"></a>
## 27.4 Creare le VLAN e le porte di accesso

Una **porta di accesso** (*access port*) è una porta che appartiene a **una sola** VLAN. È la porta tipica a cui si collega un PC, una stampante, un server. Il dispositivo non sa niente di VLAN: manda e riceve frame Ethernet normali, come in L11. È lo switch a sapere che quella porta sta nella VLAN 10.

La configurazione ha due tempi: prima **crei** le VLAN, poi **assegni** le porte.

**Creare una VLAN.** In configurazione globale, `vlan` seguito dal numero ti porta nel sottomodo della VLAN, dove dai il nome:

```
SW1-UFFICIO(config)# vlan 10
SW1-UFFICIO(config-vlan)# name UFFICIO
SW1-UFFICIO(config-vlan)# exit
```

Il nome è facoltativo (fino a 32 caratteri); se non lo dai, lo switch usa `VLAN0010`. Se la VLAN esiste già, `vlan 10` non dà errore: ti porta dentro e puoi cambiarle nome.

**Assegnare una porta.** Nella configurazione dell'interfaccia servono due comandi:

```
SW1-UFFICIO(config)# interface fastEthernet 0/1
SW1-UFFICIO(config-if)# switchport mode access
SW1-UFFICIO(config-if)# switchport access vlan 10
```

- `switchport mode access` dice: «questa porta è **sempre** di accesso». Senza, la porta resta nel modo predefinito, che su molti switch è *dynamic auto*: potrebbe trasformarsi in un trunk se dall'altra parte c'è uno switch che lo chiede. Che cos'è un trunk e perché questo è un rischio lo vedi in L28.
- `switchport access vlan 10` sceglie la VLAN.

Per configurare molte porte insieme c'è `interface range`, che apre il sottomodo `(config-if-range)#`:

```
SW1-UFFICIO(config)# interface range fastEthernet 0/1 - 6
SW1-UFFICIO(config-if-range)# switchport mode access
SW1-UFFICIO(config-if-range)# switchport access vlan 10
```

Se assegni una porta a una VLAN che **non esiste**, lo switch la crea per te e te lo dice:

```
SW1-UFFICIO(config-if)# switchport access vlan 20
% Access VLAN does not exist. Creating vlan 20
```

Comodo, ma la VLAN nasce con il nome `VLAN0020`: meglio crearla prima, con il nome giusto.

<a id="es-l27-01"></a>
**Esempio svolto · ES-L27-01** · le VLAN di `SW1-UFFICIO` sul banco di prova

Sul banco, il tecnico ha collegato quattro PC di prova: due alle porte Fa0/1 e Fa0/2 (ufficio), due alle porte Fa0/11 e Fa0/12 (magazzino). Le porte Fa0/1–Fa0/6 sono destinate all'ufficio. Le Fa0/11 e Fa0/12 servono solo per la prova: quando arriverà lo switch del magazzino (L28), i dispositivi del magazzino andranno lì.

```
SW1-UFFICIO> enable
SW1-UFFICIO# configure terminal
SW1-UFFICIO(config)# vlan 10
SW1-UFFICIO(config-vlan)# name UFFICIO
SW1-UFFICIO(config-vlan)# vlan 20
SW1-UFFICIO(config-vlan)# name MAGAZZINO
SW1-UFFICIO(config-vlan)# vlan 30
SW1-UFFICIO(config-vlan)# name OFFICINA
SW1-UFFICIO(config-vlan)# vlan 40
SW1-UFFICIO(config-vlan)# name OSPITI
SW1-UFFICIO(config-vlan)# vlan 99
SW1-UFFICIO(config-vlan)# name GESTIONE
SW1-UFFICIO(config-vlan)# exit
SW1-UFFICIO(config)# interface range fastEthernet 0/1 - 6
SW1-UFFICIO(config-if-range)# description UFFICIO
SW1-UFFICIO(config-if-range)# switchport mode access
SW1-UFFICIO(config-if-range)# switchport access vlan 10
SW1-UFFICIO(config-if-range)# exit
SW1-UFFICIO(config)# interface range fastEthernet 0/11 - 12
SW1-UFFICIO(config-if-range)# description PROVA MAGAZZINO
SW1-UFFICIO(config-if-range)# switchport mode access
SW1-UFFICIO(config-if-range)# switchport access vlan 20
SW1-UFFICIO(config-if-range)# end
SW1-UFFICIO# copy running-config startup-config
```

Tre osservazioni:

- dal sottomodo di una VLAN puoi passare direttamente alla successiva con un altro `vlan`, senza `exit`;
- la VLAN 99 c'è già: l'hai creata in L25, insieme alla SVI di gestione. Ripetere `vlan 99` e `name GESTIONE` non cambia niente e non dà errore;
- `description` non cambia il funzionamento: è un'etichetta per chi leggerà la configurazione, e la vedrai in `show interfaces status` e in `show running-config`.

**Il ragionamento in breve:** prima le VLAN con il nome, poi le porte con `switchport mode access` e `switchport access vlan`, infine il salvataggio.

> **Errore tipico · Dimenticare `switchport mode access`.** La porta funziona lo stesso, e per questo l'errore sfugge: con un PC collegato si comporta da porta di accesso. Ma se un giorno qualcuno ci collega uno switch che chiede un trunk, la porta può diventare un trunk e portare **tutte** le VLAN a chi non dovrebbe vederle. Scrivi sempre i due comandi insieme.

<a id="q-l27-03"></a>
**Ferma e prova · Q-L27-03** · *riordino*

La porta Fa0/7 è già una porta di accesso (`switchport mode access`) nella VLAN 10. Metti in ordine i comandi per spostarla nella VLAN 30, che esiste già, e salvare. Parti dal modo privilegiato.

- **A.** `copy running-config startup-config`
- **B.** `configure terminal`
- **C.** `switchport access vlan 30`
- **D.** `interface fastEthernet 0/7`
- **E.** `end`

<details>
<summary>Riscontro</summary>

**Ordine corretto: B, D, C, E, A.**

Prima la configurazione globale, poi l'interfaccia, dove un nuovo `switchport access vlan` sostituisce il vecchio; `end` riporta al modo privilegiato, dove si salva. Se avessi messo `copy running-config startup-config` dentro l'interfaccia, lo switch l'avrebbe rifiutato: si salva dal modo privilegiato (oppure, da un modo di configurazione, con `do copy running-config startup-config`).

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: quanti domini di broadcast crea una VLAN? Quali due comandi servono per una porta di accesso?

---

<a id="l27_5"></a>
## 27.5 Verificare: chi sta in quale VLAN

Configurare è metà del lavoro; l'altra metà è **controllare**. Tre comandi, dal modo privilegiato.

**`show vlan brief`: l'elenco delle VLAN e delle loro porte.**

```
SW1-UFFICIO# show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/7, Fa0/8, Fa0/9, Fa0/10
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/23, Fa0/24, Gi0/1
                                                Gi0/2
10   UFFICIO                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6
20   MAGAZZINO                        active    Fa0/11, Fa0/12
30   OFFICINA                         active
40   OSPITI                           active
99   GESTIONE                         active    Fa0/22
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
```

Come si legge:

- ogni riga è una VLAN, con **numero**, **nome**, **stato** e le **porte di accesso** che le appartengono, accese o spente;
- le VLAN 30 e 40 esistono ma non hanno porte: va bene, le userai più avanti. Nella 99 c'è la Fa0/22, la porta del portatile del tecnico che hai configurato in L25;
- le porte che non hai toccato sono tutte nella VLAN 1. Le sistemerai in L29;
- le righe 1002–1005 ci sono sempre (in Packet Tracer lo stato può comparire come `active`).

Un dettaglio che tornerà utile in L28: `show vlan brief` elenca solo le porte di **accesso**. Una porta che sta lavorando come trunk sparisce da questo elenco.

**`show interfaces … switchport`: la carta d'identità di una porta.**

```
SW1-UFFICIO# show interfaces fastEthernet 0/1 switchport
Name: Fa0/1
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 10 (UFFICIO)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
…
```

Le righe da guardare per ora:

- **Administrative Mode**: il modo che **hai configurato** (`static access` = `switchport mode access`);
- **Operational Mode**: il modo in cui la porta **sta lavorando adesso**. Se la porta è spenta o senza cavo, qui leggi `down`;
- **Access Mode VLAN**: la VLAN della porta, con il nome fra parentesi;
- **Voice VLAN**: la VLAN dei telefoni, che configurerai in L29.

Le righe sul *trunking* e la *native VLAN* le capirai in L28.

**`show mac address-table`: la tabella MAC, VLAN per VLAN.** Dopo qualche ping fra i PC di prova:

```
SW1-UFFICIO# show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

  10    0001.4290.1a3b    DYNAMIC     Fa0/1
  10    0060.2f84.7c11    DYNAMIC     Fa0/2
  20    00d0.97a1.5e02    DYNAMIC     Fa0/11
  20    0090.0c3b.88d4    DYNAMIC     Fa0/12
```

La colonna **Vlan**, che in L12 diceva sempre 1, ora ha un senso: ogni MAC è imparato **dentro** una VLAN. Se anche il portatile del tecnico ha appena parlato, trovi pure una riga con la VLAN 99 e la Fa0/22. Uno switch vero aggiunge in testa alcune righe `STATIC`, gli indirizzi che usa per sé. Con `show mac address-table vlan 10` vedi solo le righe della VLAN 10.

<a id="f-l27-02"></a>
**Figura 27.2**

![Pannello dello switch SW1-UFFICIO: le porte da 1 a 6 sono blu, nella VLAN 10 dell'ufficio; le porte 11 e 12 arancioni, nella VLAN 20 del magazzino; la 22 grigio scuro, nella VLAN 99 di gestione; tutte le altre grigio chiaro, nella VLAN 1 predefinita.](../figure/L27/F-L27-02.svg)

Le porte di `SW1-UFFICIO` dopo ES-L27-01: sei porte per l'ufficio, due di prova per il magazzino, una per il portatile del tecnico, tutte le altre ancora nella VLAN 1.

Ora la risposta a **P-L27-01**: è la **D**. Il PC sulla Fa0/1 vuole raggiungere `192.168.10.167`, che per lui è **locale** (stessa rete `/27`, L13): manda una richiesta ARP in broadcast (L20). Ma il broadcast entra nella VLAN 10 e resta lì; il PC sulla Fa0/11, nella VLAN 20, non la riceve mai, e nessuno risponde. Il ping fallisce. Avere indirizzi della stessa rete (**A**) non basta, se lo switch li tiene in due VLAN. Un gateway (**C**) non servirebbe: il PC ritiene la destinazione locale e non lo userebbe nemmeno; e comunque per passare da una VLAN all'altra serve un router, che non c'è. Lo switch non inoltra niente fra porte di VLAN diverse, unicast compreso (**B**). È l'esperimento che farai nel laboratorio, e mostra il punto chiave: **le VLAN separano davvero**, indipendentemente dagli indirizzi IP.

> **Nel mondo reale · La SVI di gestione vive in una VLAN.** In L25 hai dato a `SW1-UFFICIO` l'indirizzo `192.168.10.226/28` sull'interfaccia `Vlan99`. Ora sai che cosa vuol dire: lo switch ha una «presa» virtuale **dentro la VLAN 99**. La raggiungi da un dispositivo nella VLAN 99 o, dalla Parte V, attraverso un router. E l'interfaccia `Vlan99` è `up` solo se la VLAN 99 esiste e almeno una porta attiva la trasporta: adesso la tiene su la Fa0/22, con il portatile del tecnico. Se lo stacchi, nessuna porta accesa è più nella VLAN 99 e `show ip interface brief` mostra `up` / `down` (o `down` / `down`). Da L28 ci penserà anche un trunk.

<a id="q-l27-04"></a>
**Ferma e prova · Q-L27-04** · *lettura di un output*

Leggi l'estratto e rispondi: in quale VLAN è la porta, e in che stato è adesso?

```
SW1-UFFICIO# show interfaces fastEthernet 0/5 switchport
Name: Fa0/5
Switchport: Enabled
Administrative Mode: static access
Operational Mode: down
…
Access Mode VLAN: 10 (UFFICIO)
```

- **A.** VLAN 10; la porta è configurata come accesso ma ora è spenta o senza cavo.
- **B.** VLAN 1; la porta è un trunk spento.
- **C.** VLAN 10; la porta è un trunk attivo.
- **D.** Nessuna VLAN: una porta `down` non appartiene a nessuna VLAN.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: `Administrative Mode: static access` e `Access Mode VLAN: 10`; `Operational Mode: down` dice che in questo momento la porta non lavora (all'officina è la porta destinata al server, che sul banco non c'è ancora).
- **B.** La VLAN è scritta chiaramente: 10, non 1. E il modo configurato è accesso.
- **C.** `static access` non è un trunk.
- **D.** La porta resta assegnata alla VLAN 10 anche quando è spenta: `show vlan brief` la elenca comunque.

</details>

---

<a id="l27_6"></a>
## 27.6 Spostare, togliere, cancellare

**Spostare una porta** da una VLAN all'altra è un solo comando: un nuovo `switchport access vlan` sostituisce il precedente. **Riportarla alla VLAN 1** si fa con `no switchport access vlan`.

**Cancellare una VLAN** si fa con `no vlan 20`. Qui c'è la trappola più famosa delle VLAN: le porte che erano nella VLAN 20 **non tornano** nella VLAN 1. Restano assegnate alla VLAN 20, che però non esiste più, e diventano **inattive**: non passa più niente. In `show vlan brief` spariscono da ogni riga, come se non esistessero; `show interfaces … switchport` mostra `Access Mode VLAN: 20 (Inactive)`, e `show interfaces status` dà la porta come `inactive`. Appena ricrei la VLAN 20, tornano a funzionare.

La VLAN 1 e le 1002–1005, invece, non si cancellano: lo switch risponde con un messaggio come `% Default VLAN 1 may not be deleted.`

> **Errore tipico · «Ho cancellato la VLAN e le porte sono morte».** Prima di cancellare una VLAN, sposta le sue porte. E se un collega lamenta una porta «che non fa passare niente» con il cavo buono e la porta non spenta, controlla con `show interfaces … switchport` che la sua VLAN esista ancora.

<a id="cg-l27-01"></a>
**Caso guidato · CG-L27-01** · la porta che non compare

Il venerdì il tecnico fa pulizia sul banco e cancella la VLAN 20 «tanto il magazzino avrà il suo switch». Il lunedì colleghi un PC di prova alla Fa0/11: il cavo è buono e la porta non è spenta, ma il PC non riesce a fare ping a PC-MAG2 sulla Fa0/12. Completa.

1. In `show vlan brief` cerchi la Fa0/11: la trovi nella riga della VLAN **____**? In realtà **____**.
2. `show interfaces fastEthernet 0/11 switchport` mostra `Access Mode VLAN:` **____**.
3. Le porte di una VLAN cancellata **____** nella VLAN 1: restano **____**.
4. La soluzione più rapida, se la VLAN serve ancora: **____**. Se non serve più: **____**.

<details>
<summary>Riscontro</summary>

1. Non la trovi in **nessuna** riga: le porte di una VLAN cancellata spariscono da `show vlan brief`.
2. `20 (Inactive)`.
3. **Non tornano** nella VLAN 1; restano **inattive**, assegnate a una VLAN che non esiste.
4. Ricreare la VLAN: `vlan 20` e `name MAGAZZINO`, e le due porte riprendono a funzionare. Se non serve più: spostare le porte in un'altra VLAN, o nella VLAN «parcheggio» che creerai in L29.

</details>

<a id="q-l27-05"></a>
**Ferma e prova · Q-L27-05** · *vero o falso*

«Dopo `no vlan 30`, le porte che erano nella VLAN 30 tornano automaticamente nella VLAN 1 e continuano a funzionare.»

<details>
<summary>Riscontro</summary>

**Falso.** Restano assegnate alla VLAN 30, che non esiste più: diventano **inattive** e non inoltrano traffico finché non ricrei la VLAN o non le sposti.

</details>

---

<a id="l27_7"></a>
## 27.7 Laboratorio: le prime VLAN

<a id="a-l27-01"></a>
**Attività · A-L27-01** · due VLAN su `SW1-UFFICIO`

Porta in Packet Tracer il banco di prova di ES-L27-01, partendo dallo switch che hai già configurato.

1. **La topologia.** Apri `L25_ssh.pkt` e salvalo subito come `L27_vlan.pkt`: c'è già `SW1-UFFICIO` con la gestione nella VLAN 99 e il portatile del tecnico sulla Fa0/22. (Non partire da `L26_interfacce.pkt`: lì la Fa0/1 è occupata da `SW-PROVA`.) Aggiungi quattro **PC** e chiamali `PC-UFF1`, `PC-UFF2`, `PC-MAG1`, `PC-MAG2`. Collega con cavi **dritti** in rame (*Copper Straight-Through*): PC-UFF1 alla Fa0/1, PC-UFF2 alla Fa0/2, PC-MAG1 alla Fa0/11, PC-MAG2 alla Fa0/12. Quando clicchi sullo switch con il cavo in mano compare l'elenco delle porte; con il cavo automatico, invece, la porta la sceglierebbe Packet Tracer. Aspetta il verde.
2. **Gli indirizzi** (scheda *Desktop → IP Configuration*): PC-UFF1 `192.168.10.165`, PC-UFF2 `192.168.10.166`, maschera `255.255.255.224`; PC-MAG1 `192.168.10.194`, PC-MAG2 `192.168.10.195`, maschera `255.255.255.240`. Niente gateway. Sono indirizzi di prova, presi dalle reti del piano: li toglierai prima della migrazione.
3. **Prima delle VLAN.** Da PC-UFF1 fai ping a PC-UFF2, poi da PC-MAG1 a PC-MAG2. Annota.
4. **Le VLAN.** Nella scheda CLI dello switch entra con l'utente `allievo` e le password di L25, poi inserisci la configurazione di ES-L27-01 (puoi saltare le `description`).
5. **La verifica.** `show vlan brief`; `show interfaces fastEthernet 0/11 switchport`. Corrispondono a 27.5?
6. **Di nuovo i ping** del punto 3. Poi `show mac address-table`.
7. **L'esperimento di P-L27-01.** Cambia l'indirizzo di PC-MAG1 in `192.168.10.167`, maschera `255.255.255.224`: ora PC-MAG1 e PC-UFF1 sono nella **stessa rete IP**. Fai ping da PC-UFF1 a `192.168.10.167`.
8. **La controprova.** Sullo switch metti la Fa0/11 nella VLAN 10 e ripeti il ping del punto 7. Poi rimetti la Fa0/11 nella VLAN 20 e ridai a PC-MAG1 il suo indirizzo `192.168.10.194/28`.
9. **Salva** lo switch (`copy running-config startup-config`) e il file `L27_vlan.pkt`.

<details>
<summary>Che cosa aspettarsi</summary>

3. Entrambi i ping funzionano: le porte dei quattro PC sono ancora tutte nella VLAN 1. (Un ping fra PC-UFF1 e PC-MAG1 non funzionerebbe neanche ora: sono in **reti IP** diverse e non c'è un router.)
5. Le uscite sono quelle di 27.5. In Packet Tracer le righe 1002–1005 possono mostrare `active`.
6. I ping dentro ciascuna VLAN funzionano come prima. Nella tabella MAC trovi i MAC dei PC con la loro VLAN, 10 o 20. Se una riga manca, è perché quel PC non ha ancora mandato frame: rifai il ping.
7. **Il ping fallisce** (*Request timed out*): stessa rete IP, VLAN diverse. In modalità *Simulation* vedresti la richiesta ARP di PC-UFF1 arrivare solo a PC-UFF2.
8. Con la Fa0/11 nella VLAN 10 il ping **funziona**: la VLAN è l'unica cosa che hai cambiato. È la prova che decide la porta, non l'indirizzo.

Se un ping fallisce subito dopo che hai cambiato la VLAN di una porta, aspetta una trentina di secondi e riprova: la porta può aver bisogno di un po' di tempo prima di lasciar passare i frame, come quando colleghi il cavo.

Se un ping continua a fallire quando dovrebbe funzionare, controlla nell'ordine: indicatori verdi, porta giusta (passa il mouse sul cavo per vedere i nomi), VLAN della porta (`show vlan brief`), indirizzo e maschera del PC.

</details>

<a id="a-l27-02"></a>
**Attività · A-L27-02** · variante senza istruzioni

Nel file `L27_vlan.pkt` aggiungi due PC di prova per l'officina (VLAN 30, rete `192.168.10.208/28`) sulle porte Fa0/13 e Fa0/14, con indirizzi a tua scelta nella rete giusta. Evita il primo host, che sarà il gateway, e `.210`, che il piano riserva alla stazione di diagnosi. Verifica con un comando che le porte siano nella VLAN 30 e con un ping che i due PC si parlino. Poi dimostra con un ping che **non** raggiungono i PC dell'ufficio.

<details>
<summary>Che cosa aspettarsi</summary>

Una soluzione: `interface range fastEthernet 0/13 - 14`, `switchport mode access`, `switchport access vlan 30`; PC con `192.168.10.211/28` e `192.168.10.212/28` (maschera `255.255.255.240`). `show vlan brief` mostra Fa0/13 e Fa0/14 nella riga della VLAN 30. Il ping fra loro funziona; verso `192.168.10.165` fallisce, per due motivi insieme: rete IP diversa senza gateway, e VLAN diversa senza router. In L36 aggiungerai il router che fa passare il traffico fra le VLAN, solo dove lo vorrai tu.

Anche il laptop del tecnico, nella VLAN 99, resta separato da tutti: per la stessa ragione.

</details>

<a id="ct-l27-01"></a>
**Caso tuo · CT-L27-01** · la palestra (caso inventato)

La palestra «Corpo Libero» ha un solo switch a 24 porte e vuole tre gruppi: la reception (4 PC, una stampante), le telecamere (6) e i tornelli d'ingresso (2). Scegli tre numeri di VLAN e tre nomi, assegna gli intervalli di porte, scrivi i comandi completi a partire dal modo privilegiato e il comando con cui controlleresti il risultato. Che cosa faresti con le porte avanzate?

<details>
<summary>Soluzione</summary>

Una soluzione (i numeri sono una scelta: contano la coerenza e il non usare la VLAN 1):

```
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name RECEPTION
Switch(config-vlan)# vlan 20
Switch(config-vlan)# name TELECAMERE
Switch(config-vlan)# vlan 30
Switch(config-vlan)# name TORNELLI
Switch(config-vlan)# exit
Switch(config)# interface range fastEthernet 0/1 - 5
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
Switch(config-if-range)# interface range fastEthernet 0/6 - 11
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20
Switch(config-if-range)# interface range fastEthernet 0/12 - 13
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 30
Switch(config-if-range)# end
Switch# copy running-config startup-config
Switch# show vlan brief
```

Cinque porte per la reception (4 PC e la stampante), sei per le telecamere, due per i tornelli: 13 porte. Le altre 11 non vanno lasciate nella VLAN 1, accese: chiunque potrebbe collegarsi. In L29 imparerai a metterle in una VLAN «parcheggio» e a spegnerle. Ogni VLAN avrà poi la sua rete IP (L17 ti dice come dimensionarle).

</details>

---

<a id="l27_8"></a>
## 27.8 Spiegalo con parole tue

<a id="e-l27-01"></a>
**Spiegalo con parole tue · E-L27-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, perché dopo la migrazione il tablet di Giorgio non vedrà più la stampante dell'ufficio, anche se saranno collegati allo stesso switch. Usa le parole VLAN, porta e router.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che lo switch è diviso in **VLAN**, gruppi di porte che si comportano come switch separati;
- dice che la VLAN dipende dalla **porta** (o, per il Wi-Fi, dalla rete a cui ci si collega), non dalla stanza;
- spiega che fra due VLAN si passa solo attraverso un **router**, dove si decide che cosa può passare.

**Esempio:** «Lo switch nuovo è come un palazzo diviso in appartamenti: ogni gruppo di porte è un appartamento, e quello che si dice in uno non si sente nell'altro. La stampante dell'ufficio sarà nell'appartamento "ufficio", il magazzino nel suo. Il tablet di Giorgio non sentirà più gli annunci della stampante, quindi non la vedrà nell'elenco. Se un giorno servirà far passare qualcosa da un appartamento all'altro, lo farà il router, e solo per ciò che decidiamo noi.»

</details>

---

<a id="l27_r2"></a>
## Riepilogo

- Una **VLAN** è un gruppo di porte che si comporta come uno switch separato: un **dominio di broadcast** suo, una tabella MAC sua. Fra due VLAN si passa solo con un apparato di **livello 3** (L36).
- Regola di progetto: **una VLAN = un dominio di broadcast = una sottorete IP**.
- **VID** di 12 bit: usabili **1–4094** (0 e 4095 riservati). **VLAN 1** predefinita, non cancellabile; **1002–1005** riservate; normali 1–1005, estese 1006–4094.
- Creare: `vlan 10`, `name UFFICIO`. Assegnare: `switchport mode access` e `switchport access vlan 10` (anche con `interface range`). Una VLAN inesistente viene creata da `switchport access vlan`, con il nome `VLAN00xx`.
- Verificare: `show vlan brief` (porte di accesso per VLAN), `show interfaces … switchport` (modo configurato e operativo, VLAN di accesso), `show mac address-table` (colonna Vlan).
- `no vlan 20` lascia le porte **inattive** nella VLAN 20, non le riporta nella VLAN 1.
- Non mettere utenti nella VLAN 1; le porte non usate andranno in una VLAN parcheggio, spente (L29).

---

<a id="l27_v"></a>
## 27.9 Verifica della lezione

Dodici domande; le ultime quattro ripassano L12, L20, L17 e L11. Annota la sicurezza, poi controlla nel paragrafo 27.10.

<a id="v-l27-01"></a>
### V-L27-01 · scelta singola

Che cosa fa uno switch con un broadcast entrato da una porta di accesso della VLAN 20?

- **A.** Lo inonda su tutte le porte tranne quella di ingresso.
- **B.** Lo manda al router, che decide.
- **C.** Lo inonda solo sulle porte che portano la VLAN 20, tranne quella di ingresso.
- **D.** Lo scarta: i broadcast non attraversano le VLAN.

<a id="v-l27-02"></a>
### V-L27-02 · scelta singola

Quante VLAN sono utilizzabili, in teoria, con un VID di 12 bit?

- **A.** 4096
- **B.** 4094
- **C.** 1005
- **D.** 1024

<a id="v-l27-03"></a>
### V-L27-03 · trova l'errore

Un collega vuole mettere la porta Fa0/8 nella VLAN 40 e scrive:

```
SW1-UFFICIO(config)# vlan 40
SW1-UFFICIO(config-vlan)# switchport access vlan 40
```

Che cosa non va? Scrivi la sequenza giusta.

<a id="v-l27-04"></a>
### V-L27-04 · lettura di un output

In `show vlan brief` la riga della VLAN 20 è `20   MAGAZZINO   active   Fa0/11`. Hai scritto i comandi per mettere anche la Fa0/12 nella VLAN 20, e il suo cavo è scollegato. Che cosa puoi concludere dall'assenza della Fa0/12?

- **A.** Che è normale: le porte senza cavo non compaiono.
- **B.** Che la Fa0/12 è nella VLAN 20 ma spenta con `shutdown`.
- **C.** Che la VLAN 20 è piena.
- **D.** Che la Fa0/12 non è assegnata alla VLAN 20: forse il comando è finito su un'altra porta.

<a id="v-l27-05"></a>
### V-L27-05 · vero o falso, con motivazione

«Se due PC hanno indirizzi della stessa rete IP e sono collegati allo stesso switch, si parlano di sicuro.»

<a id="v-l27-06"></a>
### V-L27-06 · scelta multipla

Quali sono buoni motivi per usare le VLAN? Seleziona tutte le risposte corrette.

- **A.** Ridurre il numero di dispositivi raggiunti da ogni broadcast.
- **B.** Separare gruppi di utenti senza nuovi cavi o nuovi switch.
- **C.** Aumentare la velocità delle porte.
- **D.** Applicare regole diverse a gruppi diversi, per esempio agli ospiti.
- **E.** Non dover più usare un router.

<a id="v-l27-07"></a>
### V-L27-07 · scenario

Dopo `no vlan 10` sullo switch, i PC dell'ufficio non comunicano più, nemmeno fra loro. Spiega perché e indica due modi di rimediare.

<a id="v-l27-08"></a>
### V-L27-08 · abbinamento

Abbina il comando a ciò che mostra.

| Comando | Che cosa mostra |
| --- | --- |
| 1. `show vlan brief` | a. Il modo configurato e operativo di una porta e la sua VLAN di accesso |
| 2. `show interfaces fa0/3 switchport` | b. I MAC imparati, con la VLAN e la porta |
| 3. `show mac address-table` | c. Le VLAN esistenti con nome, stato e porte di accesso |

<a id="v-l27-09"></a>
### V-L27-09 · ripasso L12 · scelta singola

Due switch senza VLAN sono collegati fra loro e a una sola porta di un router. Quanti domini di broadcast formano?

- **A.** Uno
- **B.** Due
- **C.** Tre
- **D.** Uno per ogni porta degli switch

<a id="v-l27-10"></a>
### V-L27-10 · ripasso L20 · scelta singola

Nell'esperimento di P-L27-01, quale messaggio del PC sulla Fa0/1 non arriva al PC sulla Fa0/11, facendo fallire il ping fin dall'inizio?

- **A.** La richiesta DNS.
- **B.** La risposta ARP in unicast.
- **C.** La richiesta ARP in broadcast.
- **D.** Il ping stesso, perché ARP non serve fra PC della stessa rete.

<a id="v-l27-11"></a>
### V-L27-11 · ripasso L17 · calcolo

La VLAN 30 OFFICINA ha la rete `192.168.10.208/28`. Quanti host può avere, quale indirizzo è il broadcast, e `192.168.10.224` ne fa parte?

<a id="v-l27-12"></a>
### V-L27-12 · ripasso L11 · scelta singola

Un PC collegato a una porta di accesso della VLAN 10 manda un frame. Che cosa c'è nel campo Tipo del frame che esce dal PC, se trasporta un pacchetto IPv4?

- **A.** `0x8100`, perché la porta è in una VLAN.
- **B.** `0x0800`: il PC manda un frame normale, senza sapere nulla della VLAN.
- **C.** `0x0806`.
- **D.** Il numero della VLAN, 10.

---

<a id="l27_s"></a>
## 27.10 Soluzioni ragionate

<a id="s-v-l27-01"></a>
### Soluzione V-L27-01

**Risposta corretta: C.**

- **A.** Era il comportamento senza VLAN (L12): ora il flooding resta nella VLAN.
- **B.** Lo switch non manda i broadcast al router per farli decidere; e il router non li inoltra comunque.
- **C.** Corretta: le porte di accesso della VLAN 20 e, se ci sono, i collegamenti fra switch che la trasportano (i trunk, L28).
- **D.** Non li scarta: li inonda, ma solo dentro la loro VLAN.

Rileggi [27.2](#l27_2).

<a id="s-v-l27-02"></a>
### Soluzione V-L27-02

**Risposta corretta: B.**

- **A.** 4096 sono i valori possibili con 12 bit (2^12), ma 0 e 4095 sono riservati.
- **B.** Corretta: da 1 a 4094.
- **C.** 1005 è il limite dell'intervallo normale.
- **D.** 1024 sarebbe 2^10: i bit del VID sono 12.

Rileggi [27.3](#l27_3).

<a id="s-v-l27-03"></a>
### Soluzione V-L27-03

Il comando `switchport access vlan` è un comando **di interfaccia**, non del sottomodo della VLAN (lo switch lo rifiuta con un errore di comando non valido). Manca il passaggio nell'interfaccia, e manca `switchport mode access`:

```
SW1-UFFICIO(config)# vlan 40
SW1-UFFICIO(config-vlan)# name OSPITI
SW1-UFFICIO(config-vlan)# exit
SW1-UFFICIO(config)# interface fastEthernet 0/8
SW1-UFFICIO(config-if)# switchport mode access
SW1-UFFICIO(config-if)# switchport access vlan 40
```

Rileggi [27.4](#l27_4).

<a id="s-v-l27-04"></a>
### Soluzione V-L27-04

**Risposta corretta: D.**

- **A.** `show vlan brief` elenca le porte di accesso anche se sono spente o senza cavo.
- **B.** Anche una porta spenta con `shutdown` resta elencata nella sua VLAN.
- **C.** Una VLAN non si «riempie»: non c'è un numero massimo di porte.
- **D.** Corretta: se manca dalla riga, non è assegnata alla VLAN 20. La causa tipica: il comando è finito su un'altra porta, o non è mai stato dato. (Con il cavo collegato ci sarebbe anche un'altra possibilità: una porta che lavora come trunk non compare in `show vlan brief`, L28.) Controlla con `show interfaces fastEthernet 0/12 switchport`.

Rileggi [27.5](#l27_5).

<a id="s-v-l27-05"></a>
### Soluzione V-L27-05

**Falso.** Se le loro porte sono in **VLAN diverse**, lo switch li tiene separati: la richiesta ARP non attraversa la VLAN e il ping fallisce. Stessa rete IP e stesso switch non bastano: serve anche la stessa VLAN. È l'esperimento di A-L27-01.

<a id="s-v-l27-06"></a>
### Soluzione V-L27-06

**Risposte corrette: A, B, D.**

- **A.** Corretta: ogni broadcast resta nella sua VLAN.
- **B.** Corretta: le VLAN si cambiano con un comando, sulle stesse porte.
- **C.** La velocità della porta non dipende dalla VLAN.
- **D.** Corretta: per esempio, gli ospiti solo verso Internet.
- **E.** Al contrario: per far parlare le VLAN fra loro **serve** un router (o uno switch di livello 3).

Rileggi [27.2](#l27_2).

<a id="s-v-l27-07"></a>
### Soluzione V-L27-07

Le porte erano nella VLAN 10; cancellando la VLAN restano **assegnate** alla VLAN 10, che non esiste più, e diventano **inattive**: niente passa, neppure fra PC della stessa stanza. Rimedi: **ricreare** la VLAN 10 (`vlan 10`, `name UFFICIO`), e le porte riprendono a funzionare; oppure **spostare** le porte in un'altra VLAN esistente con `switchport access vlan`. Rileggi [27.6](#l27_6).

<a id="s-v-l27-08"></a>
### Soluzione V-L27-08

**1–c, 2–a, 3–b.** Rileggi [27.5](#l27_5).

<a id="s-v-l27-09"></a>
### Soluzione V-L27-09

**Risposta corretta: A.**

- **A.** Corretta: senza VLAN gli switch estendono il dominio; il router ne delimita uno per interfaccia usata, e qui ne è usata una sola.
- **B.** Due switch non fanno due domini.
- **C.** Non ci sono tre confini.
- **D.** Uno per porta è il dominio di **collisione**.

Rileggi [12.6 in L12](L12_switch.md#l12_6).

<a id="s-v-l27-10"></a>
### Soluzione V-L27-10

**Risposta corretta: C.**

- **A.** Il ping a un indirizzo IP non usa il DNS.
- **B.** La risposta non parte mai, perché la richiesta non è arrivata.
- **C.** Corretta: il PC deve prima scoprire il MAC con una richiesta ARP in broadcast, e il broadcast resta nella VLAN 10.
- **D.** ARP serve proprio fra dispositivi della stessa rete.

Rileggi [20.3 in L20](L20_arp.md#l20_3).

<a id="s-v-l27-11"></a>
### Soluzione V-L27-11

Un `/28` lascia 4 bit per gli host: 2^4 − 2 = **14 host** (da `.209` a `.222`). Il broadcast è **`192.168.10.223`**. `192.168.10.224` **non** ne fa parte: è l'inizio del blocco successivo, la rete della gestione `192.168.10.224/28` (VLAN 99). Rileggi [17.4 in L17](L17_subnetting_3.md#l17_4).

<a id="s-v-l27-12"></a>
### Soluzione V-L27-12

**Risposta corretta: B.**

- **A.** `0x8100` indica un'etichetta di VLAN, che qui **non** c'è: il PC non sa nulla di VLAN. L'etichetta la vedrai sui trunk (L28).
- **B.** Corretta: un frame normale con un pacchetto IPv4, Tipo `0x0800`.
- **C.** `0x0806` è ARP.
- **D.** Il campo Tipo non contiene numeri di VLAN.

Rileggi [11.3 in L11](L11_ethernet_frame_mac.md#l11_3).

---

<a id="l27_k"></a>
## 27.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L27-01 | Che cos'è una VLAN? | Un gruppo di porte che si comporta come uno switch separato: un dominio di broadcast suo |
| K-L27-02 | VLAN, dominio di broadcast e rete IP: che relazione? | Una VLAN = un dominio di broadcast = una sottorete IP |
| K-L27-03 | Che cosa serve per far comunicare due VLAN? | Un apparato di livello 3: router o switch L3 |
| K-L27-04 | VLAN usabili e riservate? | Usabili 1–4094; 0 e 4095 riservati; 1002–1005 storiche; VLAN 1 non cancellabile |
| K-L27-05 | Comandi per creare e nominare una VLAN? | `vlan 10` e `name UFFICIO` |
| K-L27-06 | Comandi per una porta di accesso? | `switchport mode access` e `switchport access vlan 10` |
| K-L27-07 | Che cosa mostra `show vlan brief`? | Le VLAN con nome, stato e porte di accesso (non i trunk attivi) |
| K-L27-08 | Che cosa succede alle porte dopo `no vlan 20`? | Restano nella VLAN 20 inesistente, inattive |
| K-L27-09 | Perché scrivere sempre `switchport mode access`? | Per evitare che la porta diventi un trunk negoziato (L28) |
| K-L27-10 | Dove salvano le VLAN molti switch Cisco? | Nel file `vlan.dat` in flash (legato a VTP) |

---

<a id="l27_f"></a>
## Fonti della lezione

- IEEE Std 802.1Q-2022, *Bridges and Bridged Networks*: VLAN, VID di 12 bit, valori 0 e 4095 (FFF) riservati.
- Cisco, *VLAN Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* (VLAN normali ed estese, VLAN 1002–1005, `vlan.dat`, VTP).
- Cisco, *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)* (porte di accesso, `switchport mode access`, modo predefinito *dynamic auto*), e *Layer 2 Configuration Guide* per IE3x00 (messaggio «Access VLAN does not exist»).
- Cisco Networking Academy, *Lab – Configure VLANs and Trunking* (SRWE 3.4.6): `show vlan brief` elenca anche le porte di accesso senza cavo, non quelle in trunk. <https://www.netacad.com/content/srwe/1.0/courses/content/m3/en-US/assets/3.4.6-lab---configure-vlans-and-trunking.pdf>.
- Cisco, *Troubleshooting WS-X6348 Module Port Connectivity* (documento 29423, 1/9/2005): stato `inactive` in `show interfaces status` quando la VLAN non esiste più. <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/29423-162.pdf>.
- Cisco Networking Academy, Packet Tracer: porte del 2960-24TT, comportamento di `show vlan brief`.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 2.2.

Gli indirizzi MAC degli output sono d'esempio. Il modo predefinito delle porte (*dynamic auto* o *dynamic desirable*), la presenza delle VLAN nella running-config e i messaggi esatti cambiano fra modelli e versioni di IOS: verificali sul tuo apparato. La palestra «Corpo Libero» di CT-L27-01 è un caso inventato.

---

[← Lezione 26 · Interfacce: stato, velocità, duplex ed errori](L26_interfacce.md) · [Indice](../README.md#indice) · [Lezione 28 · Trunk 802.1Q →](L28_trunk.md)
