<a id="l60"></a>
# Lezione 60 · Hypervisor, VM e container

*Parte IX · La rete moderna*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti, laboratori compresi. La pausa naturale è dopo il paragrafo 60.5. |
| **Ti serve** | Packet Tracer per l'attività A-L60-01. Per A-L60-02, un programma di virtualizzazione sul tuo computer (per esempio VirtualBox) e l'immagine di una distribuzione Linux: è la **VM Linux** che userai in tutta la Parte IX. |
| **Prima di questa lezione** | [L29 Collegare il bordo della rete](L29_bordo_rete.md#l29_7) (porte verso host virtualizzati), [L28 Trunk 802.1Q](L28_trunk.md#l28_5), [L12 Come uno switch impara e inoltra](L12_switch.md) e, per le protezioni della porta, [L58 DHCP snooping e DAI](L58_snooping_dai.md#l58_6). |
| **Esame CCNA v2.0** | 1.2 (ruolo e funzioni di hypervisor, macchine virtuali e container) e 2.2.d (porte dello switch verso host virtualizzati). |

**Alla fine di questa lezione saprai:**

1. spiegare che cosa fa un **hypervisor** e distinguere il **tipo 1** dal **tipo 2**;
2. descrivere una **macchina virtuale** (VM) e le sue risorse virtuali, scheda di rete compresa;
3. spiegare come le VM escono sulla rete attraverso il **vSwitch** e perché la porta dello switch verso l'host è spesso un **trunk 802.1Q**;
4. descrivere un **container** (immagine, runtime, isolamento, kernel condiviso) e confrontarlo con una VM;
5. collocare un servizio in **IaaS**, **PaaS** o **SaaS** e distinguere cloud pubblico, privato e ibrido.

---

<a id="l60_1"></a>
## 60.1 Il problema di oggi: il server che invecchia

Il server del gestionale, `192.168.10.170` nella VLAN 10, è lo stesso piccolo server che il tecnico ha installato in L13. Da allora ha cambiato indirizzo, è finito in una VLAN, ha un nome nel DNS (`gestionale.officinarossi.example`), ma dentro è sempre lui: un disco che comincia a dare avvisi, la garanzia scaduta, e il fornitore del gestionale che annuncia una nuova versione «che richiede più memoria».

Marta ha davanti due preventivi.

> «Il primo è un server nuovo, uguale a quello vecchio ma più potente. Il secondo è un server ancora più grosso, che il tecnico chiama "host di virtualizzazione", e dice che dentro ci possono stare il gestionale e "altre macchine, quando serviranno". Costa un po' di più. Che cosa compro, esattamente?»

Il tecnico ti chiede di preparare la risposta per Marta e, già che ci sei, di pensare a che cosa cambia sulla porta dello switch dove arriverà il nuovo server.

<a id="l60_p"></a>
### Prova a indovinare

<a id="p-l60-01"></a>
**Prova a indovinare · P-L60-01** · *previsione*

Nell'host di virtualizzazione gireranno due cose che stanno in VLAN diverse: la VM del gestionale (VLAN 10, UFFICIO) e l'interfaccia di gestione dell'host stesso (VLAN 99, GESTIONE). L'host ha un solo cavo verso `SW1-UFFICIO`. Come va configurata quella porta dello switch?

- **A.** Porta di accesso nella VLAN 10, come per il vecchio server.
- **B.** Trunk 802.1Q che porta le VLAN 10 e 99.
- **C.** Porta di accesso nella VLAN 99, perché è la VLAN di gestione.
- **D.** Non importa: le VM non usano le VLAN.

<a id="p-l60-02"></a>
**Prova a indovinare · P-L60-02** · *previsione*

Su un server Linux girano tre **container**, cioè tre programmi impacchettati e isolati fra loro. Che cosa condividono, fra loro e con il server? (Il **kernel** è il nucleo di un sistema operativo: la parte che parla con l'hardware e divide processore e memoria fra i programmi.)

- **A.** Niente: ognuno ha il suo sistema operativo completo, kernel compreso.
- **B.** Solo l'hardware, attraverso un hypervisor.
- **C.** Lo stesso indirizzo IP e le stesse porte, sempre.
- **D.** Il kernel del sistema operativo del server.

Le risposte arriveranno nei paragrafi 60.5 e 60.6.

<a id="l60_r"></a>
### Cosa ti serve già sapere

<a id="r-l60-01"></a>
**Controllo lampo · R-L60-01**

Su un trunk 802.1Q, come fa lo switch dall'altra parte a sapere a quale VLAN appartiene un frame? E che cosa succede ai frame della VLAN nativa?

<details>
<summary>Riscontro</summary>

Ogni frame porta un'**etichetta** (*tag*) 802.1Q di 4 byte con il numero di VLAN. I frame della **VLAN nativa** viaggiano invece **senza etichetta**. Nell'officina la nativa è la 999, che non ha host. Rileggi [28.3 e 28.4 in L28](L28_trunk.md#l28_3).

</details>

<a id="r-l60-02"></a>
**Controllo lampo · R-L60-02**

Da quale campo del frame uno switch impara dove si trova un dispositivo? Che cosa succede se dietro una sola porta ci sono più dispositivi?

<details>
<summary>Riscontro</summary>

Dal **MAC di origine**: lo switch lo associa alla porta d'ingresso. Se dietro una porta ci sono più dispositivi (per esempio uno switch non gestito), la tabella MAC avrà **più righe con la stessa porta**. Rileggi [12.2 in L12](L12_switch.md#l12_2).

</details>

<a id="r-l60-03"></a>
**Controllo lampo · R-L60-03**

Che differenza c'è fra un servizio **on-premises** e un servizio **nel cloud**?

<details>
<summary>Riscontro</summary>

On-premises: i server sono dell'azienda e stanno nei suoi locali. Cloud: i servizi girano su server di un fornitore, raggiungibili via Internet, e si pagano a consumo o in abbonamento. Rileggi [8.6 in L08](L08_dispositivi_e_topologie.md#l08_6).

</details>

---

<a id="l60_2"></a>
## 60.2 Dal server fisico al server virtuale

Comincia da un'osservazione che il tecnico fa spesso: **il server del gestionale lavora pochissimo**. Per gran parte della giornata il processore è quasi fermo, la memoria è piena solo a metà, il disco gira per le poche richieste dei PC. È normale: un server viene comprato per reggere il momento di punta, e il resto del tempo aspetta.

Ora immagina di avere tre servizi così: il gestionale, un server di backup, magari domani un server per le telecamere. Con un server fisico per servizio compri tre scatole, tre alimentatori, tre garanzie, e tutte e tre aspettano quasi sempre. La **virtualizzazione** risolve il problema al contrario: compri **una** macchina potente e la **dividi** in più computer finti, ciascuno con il suo sistema operativo.

Due parole nuove:

- **Macchina virtuale** (*virtual machine*, **VM**): un computer completo, fatto di software. Ha un processore virtuale (**vCPU**), una memoria virtuale, un **disco virtuale** (in realtà un grosso file sul disco dell'host) e una o più **schede di rete virtuali** (**vNIC**, *virtual network interface card*). Dentro gira un sistema operativo normale, detto **ospite** (*guest*), che di solito non si accorge di essere in una VM.
- **Hypervisor**: il software che crea le VM, divide fra loro le risorse vere (processore, memoria, disco, schede di rete) e le tiene **isolate**: una VM non può leggere la memoria di un'altra. La macchina fisica che lo esegue si chiama **host**.

Che cosa guadagna Marta, in concreto:

| Vantaggio | Che cosa vuol dire per l'officina |
| --- | --- |
| **Consolidamento** | più servizi su un solo server fisico: meno hardware, meno corrente, meno spazio |
| **Istantanee** (*snapshot*) | prima di aggiornare il gestionale si «congela» la VM; se l'aggiornamento va male, si torna indietro in pochi minuti |
| **Indipendenza dall'hardware** | quando l'host invecchierà, la VM si sposta su un host nuovo **così com'è**, con lo stesso sistema, gli stessi programmi e lo stesso indirizzo IP |
| **Isolamento** | un programma o un sistema che si blocca in una VM non ferma le altre. Un malware, invece, può ancora passare da una VM all'altra **attraverso la rete** o una cartella condivisa, come fra due computer veri |
| **Velocità** | una VM nuova si crea in minuti, senza aspettare un ordine |

E che cosa **non** guadagna: se si rompe l'host, si fermano **tutte** le VM che ci girano sopra. Mettere tante uova in un paniere solo richiede un paniere robusto (dischi ridondati, alimentatori doppi) e **backup** fatti bene. Le aziende più grandi usano almeno **due** host, così le VM di uno possono ripartire sull'altro.

> **Errore tipico.** Pensare che un'istantanea sia un backup. L'istantanea sta **sullo stesso disco** dell'host: se si guasta l'host, si perdono la VM e le sue istantanee insieme. Serve per tornare indietro dopo un cambiamento, non per sopravvivere a un guasto.

<a id="f-l60-01"></a>
**Figura 60.1**

![Tre server fisici poco usati vengono sostituiti da un solo host. Sull'hardware dell'host gira l'hypervisor, che esegue tre macchine virtuali, ciascuna con il suo sistema operativo e il suo servizio. Se l'hardware dell'host si guasta, si fermano tutte e tre.](../figure/L60/F-L60-01.svg)

A sinistra, tre server fisici che lavorano poco; a destra, un solo host che, grazie all'hypervisor, esegue tre macchine virtuali.

<a id="q-l60-01"></a>
**Ferma e prova · Q-L60-01** · *scelta singola*

Che cos'è, di solito, il disco di una macchina virtuale visto dall'host?

- **A.** Un disco fisico riservato a quella VM, montato nell'host.
- **B.** Una parte della memoria RAM dell'host.
- **C.** Uno o più file sul disco (o sullo spazio di archiviazione) dell'host.
- **D.** Un disco in cloud, obbligatoriamente.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Si può fare, ma non è la regola: di solito molte VM condividono gli stessi dischi fisici.
- **B.** La RAM si svuota allo spegnimento: un disco virtuale deve sopravvivere.
- **C.** Corretta: per la VM è un disco; per l'host è un file (o un volume) che si può copiare, spostare, fotografare con un'istantanea.
- **D.** Le VM dell'officina staranno nell'host, in sede: il cloud è una possibilità, non un obbligo (60.8).

</details>

---

<a id="l60_3"></a>
## 60.3 Hypervisor di tipo 1 e di tipo 2

Gli hypervisor si dividono in due famiglie, secondo **dove** stanno.

**Tipo 1** (*bare metal*, «sul ferro nudo»). L'hypervisor è installato **direttamente sull'hardware**, al posto di un sistema operativo normale. È lui che parla con processore, memoria e schede di rete. Non c'è niente sotto, e quasi niente intorno: lo si gestisce da remoto, con un'interfaccia web o con un programma dedicato. È la scelta dei server e dei data center. Esempi: **VMware ESXi** (dalla versione 9 il produttore è tornato a chiamarlo **ESX**), **Microsoft Hyper-V**, **KVM** (integrato nel kernel Linux, usato per esempio da Proxmox VE), **Xen**.

**Tipo 2** (*hosted*, «ospitato»). L'hypervisor è un **programma** che gira **sopra un sistema operativo normale** (Windows, macOS, Linux), come un qualsiasi altro programma. È comodo per chi studia o sviluppa: lo installi sul tuo portatile e crei VM mentre continui a usare il computer. Ogni richiesta della VM passa però anche dal sistema operativo sottostante, e questo costa un po' di prestazioni. Esempi: **Oracle VirtualBox**, **VMware Workstation**, **Parallels Desktop**.

<a id="t-l60-01"></a>
**Tabella 60.1 · T-L60-01** · i due tipi di hypervisor

| | Tipo 1 (*bare metal*) | Tipo 2 (*hosted*) |
| --- | --- | --- |
| Dove si installa | direttamente sull'hardware | sopra un sistema operativo |
| Strati fra VM e hardware | hypervisor | hypervisor + sistema operativo dell'host |
| Uso tipico | server, data center, cloud | PC e portatili: studio, prove, sviluppo |
| Prestazioni | migliori | un po' inferiori |
| Esempi | ESXi, Hyper-V, KVM, Xen | VirtualBox, VMware Workstation, Parallels |

L'host che il tecnico propone a Marta avrà un hypervisor di **tipo 1**: è un server che non farà altro che ospitare VM. La VM Linux che installerai tu nell'attività A-L60-02, invece, girerà su un hypervisor di **tipo 2**, sopra il sistema del tuo computer.

> **Nel mondo reale · i confini sfumati.** Alcuni prodotti non stanno comodi nella tabella. **KVM** è un modulo del kernel Linux: Linux diventa esso stesso l'hypervisor, e di solito lo si classifica di tipo 1 anche se sotto «c'è un sistema operativo». **Hyper-V** si attiva da Windows, ma una volta acceso si mette sotto Windows, che diventa a sua volta una specie di VM privilegiata: è di tipo 1. All'esame conta l'idea (sull'hardware o sopra un sistema operativo), non la disputa sui casi di confine. Anche nomi e licenze dei prodotti cambiano spesso: verifica sempre le condizioni attuali prima di scegliere.

<a id="q-l60-02"></a>
**Ferma e prova · Q-L60-02** · *scelta singola*

Un collega installa VirtualBox sul suo portatile Windows e ci crea una VM Linux per esercitarsi. Che tipo di hypervisor sta usando, e che cosa c'è fra la VM e l'hardware?

- **A.** Tipo 2; fra VM e hardware ci sono VirtualBox e Windows.
- **B.** Tipo 1; fra VM e hardware c'è solo VirtualBox.
- **C.** Tipo 2; fra VM e hardware c'è solo Windows.
- **D.** Tipo 1; fra VM e hardware ci sono VirtualBox e Windows.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: è il caso tipico del tipo 2, con il sistema operativo dell'host in mezzo.
- **B.** VirtualBox non si installa sul «ferro nudo»: è un programma dentro Windows.
- **C.** Senza l'hypervisor nessuno creerebbe la VM: Windows da solo non esegue un altro sistema operativo.
- **D.** Se c'è un sistema operativo sotto l'hypervisor, la definizione è quella del tipo 2.

</details>

---

<a id="l60_4"></a>
## 60.4 La rete dentro l'host: vNIC e vSwitch

Una VM ha una scheda di rete virtuale, la **vNIC**. Per il sistema ospite è una scheda Ethernet qualunque: ha un **MAC**, riceve un indirizzo IP, manda e riceve frame. Ma il cavo dove va?

Va in uno **switch virtuale** (**vSwitch**), un programma dentro l'hypervisor che si comporta come uno switch di livello 2: conosce i MAC delle vNIC (secondo il prodotto li impara dai frame, come in L12, oppure glieli comunica l'hypervisor), inoltra i frame fra le VM e verso l'esterno. Il vSwitch esce dall'host attraverso una o più **schede di rete fisiche** dell'host, che fanno da **uplink** verso lo switch vero.

Tre conseguenze, tutte importanti per chi gestisce la rete.

1. **Il vSwitch conosce le VLAN.** Ogni VM si attacca a un **gruppo di porte** (*port group*, il nome varia secondo il prodotto) che ha un numero di VLAN. È l'equivalente di `switchport access vlan` per una porta virtuale. Quando un frame della VM esce dall'uplink, il vSwitch gli mette l'**etichetta 802.1Q** di quella VLAN.
2. **Il traffico fra due VM dello stesso host e della stessa VLAN non esce mai dall'host.** Il vSwitch lo consegna direttamente, in memoria. Lo switch fisico non lo vede: niente righe nei contatori della porta, niente catture sullo switch. Se devi diagnosticare un problema fra due VM, guarda **anche** dentro l'host.
3. **Dietro una sola porta dello switch fisico compaiono molti MAC**: quello dell'host e quelli di tutte le VM. Ricordi R-L60-02? È come avere uno switch dietro la porta, ed è esattamente quello che c'è.

I MAC delle vNIC li inventa l'hypervisor, di solito con un prefisso tutto suo. Molti usano MAC **amministrati localmente**, con il secondo bit da destra del primo byte a 1 (L11): per esempio KVM usa di default il prefisso `52:54:00`, e `0x52` = `0101 0010` ha proprio quel bit acceso. VMware usa invece un prefisso registrato, `00:50:56`, e VirtualBox `08:00:27`. (VMware ha anche un secondo prefisso, `00:0C:29`: lo usa per esempio un host ESXi quando genera i MAC da solo, senza vCenter.) Riconoscerli in una tabella MAC è un indizio utile: «dietro questa porta c'è una macchina virtuale».

<a id="f-l60-02"></a>
**Figura 60.2**

![Nell'host HV1, la VM del gestionale e l'interfaccia di gestione dell'host sono collegate a due gruppi di porte di un vSwitch, nelle VLAN 10 e 99. Il vSwitch esce dall'host con una scheda fisica collegata alla porta Fa0/5 di SW1-UFFICIO, configurata come trunk 802.1Q. I frame delle VM ricevono l'etichetta della loro VLAN quando escono dall'host. Il traffico fra due VM dello stesso host e della stessa VLAN resta dentro il vSwitch.](../figure/L60/F-L60-02.svg)

Dentro l'host, le vNIC delle VM si collegano al vSwitch; il vSwitch esce dall'host con un trunk 802.1Q verso `SW1-UFFICIO`.

<a id="q-l60-03"></a>
**Ferma e prova · Q-L60-03** · *scelta multipla (più risposte giuste)*

Due VM dello stesso host, entrambe nella VLAN 10, si scambiano un file. Quali affermazioni sono vere? Seleziona tutte le risposte corrette.

- **A.** Il vSwitch consegna i frame da una VM all'altra senza farli uscire dall'host.
- **B.** I contatori della porta di `SW1-UFFICIO` verso l'host crescono di conseguenza.
- **C.** Una cattura sullo switch fisico non mostra quello scambio.
- **D.** Il traffico deve passare dal router, perché le VM sono macchine diverse.
- **E.** Il vSwitch conosce i MAC delle due vNIC.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta: stessa VLAN, stesso vSwitch, consegna diretta.
- **B.** Lo scambio non tocca il cavo: i contatori della porta fisica non cambiano.
- **C.** Corretta, ed è una trappola classica della diagnosi.
- **D.** Il router serve fra VLAN **diverse** (L36): qui la VLAN è la stessa.
- **E.** Corretta: come ogni switch, il vSwitch inoltra per MAC; quelli delle vNIC li ha imparati dai frame o ricevuti dall'hypervisor.

</details>

---

<a id="l60_5"></a>
## 60.5 Il cavo verso l'host: un trunk 802.1Q

Marta sceglie il secondo preventivo. Il tecnico installa l'host, lo chiama **`HV1`** e ci crea la VM del gestionale; poi trasferisce il sistema del vecchio server nella VM. La VM tiene **lo stesso indirizzo**, `192.168.10.170/27`, nella VLAN 10: per i PC dell'ufficio non cambia niente, nemmeno il nome nel DNS.

L'host, però, ha anche una sua **interfaccia di gestione**, quella da cui il tecnico lo amministra con il browser. Per le regole dell'officina, tutto ciò che serve a gestire la rete sta nella VLAN 99: il tecnico le dà `192.168.10.233/28`, gateway `192.168.10.225`. (È l'indirizzo che in L25 usava il suo portatile sul banco di prova; ora è libero.)

Sul cavo fra l'host e `SW1-UFFICIO` viaggiano quindi **due VLAN**. Ecco la risposta a **P-L60-01**: è la **B**, un **trunk 802.1Q** che porta le VLAN 10 e 99. Con una porta di accesso nella VLAN 10 (**A**) la VM funzionerebbe, ma l'interfaccia di gestione dell'host finirebbe nella VLAN sbagliata, o resterebbe isolata; con una porta di accesso nella VLAN 99 (**C**) succederebbe il contrario, e il gestionale sparirebbe per tutto l'ufficio. E le VM usano eccome le VLAN (**D**): è il vSwitch a mettere l'etichetta giusta su ogni frame.

L'host prende il posto del vecchio server anche sullo switch: porta 5 di `SW1-UFFICIO`, fino a ieri una porta di **accesso** nella VLAN 10 (T-L29-04 in [L29](L29_bordo_rete.md#l29_8)). Il tecnico fa il cambio di sera, con il gestionale fermo. Nello switch vero la porta si chiama `GigabitEthernet1/0/5`; in Packet Tracer, con il 2960, è `FastEthernet0/5`, e qui usiamo questo nome. È una porta verso un **host**, non verso un altro switch: la configurazione riprende quello che hai visto in L28 e L29.

```
SW1-UFFICIO(config)#interface FastEthernet0/5
SW1-UFFICIO(config-if)#description HV1 trunk VLAN 10 e 99
SW1-UFFICIO(config-if)#switchport mode trunk
SW1-UFFICIO(config-if)#switchport trunk native vlan 999
SW1-UFFICIO(config-if)#switchport trunk allowed vlan 10,99
SW1-UFFICIO(config-if)#switchport nonegotiate
SW1-UFFICIO(config-if)#spanning-tree portfast trunk
SW1-UFFICIO(config-if)#no shutdown
```

Riga per riga:

- `switchport mode trunk` e `switchport nonegotiate`: la porta è un trunk fisso. L'hypervisor non parla DTP (il protocollo con cui due switch Cisco negoziano il trunk), quindi è inutile mandargli quei messaggi.
- `switchport trunk native vlan 999`: la regola dell'officina per tutti i trunk (L28). Le VLAN che servono all'host viaggiano tutte con l'etichetta; nessun frame utile passa nella nativa. Con il controller Wi-Fi di L50 la scelta era diversa (nativa 99), perché quell'apparato manda la propria gestione **senza** etichetta: la nativa va sempre concordata con chi sta dall'altra parte.
- `switchport trunk allowed vlan 10,99`: **solo** le VLAN che servono all'host. Il principio è lo stesso di sempre: non far arrivare a un dispositivo traffico che non gli serve. Il giorno in cui nell'host arriverà una VM della VLAN 20, si aggiungerà con `switchport trunk allowed vlan add 20`.
- `spanning-tree portfast trunk`: dall'altra parte non c'è uno switch che può creare un anello, ma un host; la porta può passare subito all'inoltro (PortFast, L31). La forma esatta del comando varia fra versioni di IOS: su alcune è `spanning-tree portfast edge trunk`.

**E le protezioni della Parte VIII?** Cambiare il dispositivo dietro una porta protetta vuol dire ricontrollare le protezioni, una per una.

- **DAI** ([58.6 in L58](L58_snooping_dai.md#l58_6)): **va aggiornata**. Nella VLAN 10 lo switch controlla ogni ARP, e l'ACL `STATICI-UFFICIO` dice che `192.168.10.170` sta sul MAC del **vecchio server** (`00d8.61a4.0170`). La vNIC della VM ha un MAC nuovo: i suoi ARP verrebbero scartati, e il gestionale sparirebbe pur avendo lo stesso indirizzo IP. Il tecnico cambia la riga durante lo stesso intervento (sullo switch vero: Packet Tracer non ha le ACL ARP):

```
SW1-UFFICIO(config)#arp access-list STATICI-UFFICIO
SW1-UFFICIO(config-arp-nacl)#no permit ip host 192.168.10.170 mac host 00d8.61a4.0170
SW1-UFFICIO(config-arp-nacl)#permit ip host 192.168.10.170 mac host 5254.0012.a170
```

- **DHCP snooping**: niente da fare. `Fa0/5` resta **non fidata**, com'è giusto: dietro non c'è un server DHCP. Se un domani una VM ne accendesse uno per errore, le sue risposte verrebbero scartate. Anche per la DAI la porta resta non fidata.
- **VLAN 99**: snooping e DAI lì non sono attivi (58.5 e 58.6), quindi l'indirizzo fisso di `HV1` non ha bisogno di righe nell'ACL ARP.
- **Port security** (L57): su `Fa0/5` non è configurata. Se lo fosse, con un massimo di **un** MAC, il secondo MAC dell'host farebbe scattare la violazione. Su una porta verso un host virtualizzato il massimo va contato sulle VM.
- **ACL del router** (L56): guardano gli indirizzi IP. Il gestionale tiene il suo `.170`, quindi `MAGAZZINO-IN` continua a valere così com'è.

Sul lato dell'host, il tecnico crea nel vSwitch i due gruppi di porte, **VLAN 10** e **VLAN 99**, e collega a ciascuno la cosa giusta. Se i numeri delle due parti non coincidono, la VM non comunica: se la VLAN dell'etichetta non è ammessa sul trunk, lo switch scarta i frame; se è ammessa ma è quella sbagliata (per esempio 99 invece di 10), i frame finiscono nella VLAN sbagliata. Se una VM non comunica, è uno dei primi controlli da fare.

Il controllo, dallo switch:

```
SW1-UFFICIO#show interfaces FastEthernet0/5 trunk

Port        Mode             Encapsulation  Status        Native vlan
Fa0/5       on               802.1q         trunking      999

Port        Vlans allowed on trunk
Fa0/5       10,99

Port        Vlans allowed and active in management domain
Fa0/5       10,99

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/5       10,99
```

```
SW1-UFFICIO#show mac address-table interface FastEthernet0/5
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  10    5254.0012.a170    DYNAMIC     Fa0/5
  99    b8ca.3a5d.0e21    DYNAMIC     Fa0/5
Total Mac Addresses for this criterion: 2
```

Due MAC dietro una porta sola, in due VLAN diverse: quello della vNIC del gestionale (prefisso `5254.00`, amministrato localmente) e quello della scheda fisica dell'host, usata dall'interfaccia di gestione. Entrambi i MAC sono d'esempio.

> **Errore tipico.** Spostare un server in una VM e guardare solo l'indirizzo IP. Cambia anche il **MAC**, e tutto ciò che è legato al MAC va aggiornato: ACL ARP, port security, prenotazioni DHCP. L'alternativa è dare alla vNIC il MAC del vecchio server, se l'hypervisor lo permette; in quel caso il vecchio server non deve **mai** più tornare in rete, altrimenti lo stesso MAC comparirebbe su due porte.

> **All'esame.** L'obiettivo 2.2.d chiede di configurare le porte verso gli **host virtualizzati**. Riconosci il caso dai segnali: più VLAN dietro una porta sola, più MAC sulla stessa porta, nessun BPDU dall'altra parte. La risposta è quasi sempre un **trunk** con le sole VLAN necessarie (e, se l'host ha due schede, magari un **EtherChannel** verso lo switch, L32). Se **tutto** ciò che sta nell'host, interfaccia di gestione compresa, fosse in **una sola** VLAN, basterebbe una porta di accesso.

<a id="es-l60-01"></a>
**Esempio svolto · ES-L60-01** · leggere i segni di un host virtualizzato

Su un altro switch, in un'altra azienda, trovi questa tabella:

```
SWX#show mac address-table interface GigabitEthernet1/0/11
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  20    0050.5691.3c0a    DYNAMIC     Gi1/0/11
  20    0050.5691.77e2    DYNAMIC     Gi1/0/11
  30    0050.5691.0b14    DYNAMIC     Gi1/0/11
 100    a0b3.cc41.9d02    DYNAMIC     Gi1/0/11
Total Mac Addresses for this criterion: 4
```

**Il ragionamento:**

1. Quattro MAC dietro una porta: dietro c'è più di un dispositivo.
2. Tre MAC cominciano con `0050.56`, il prefisso di VMware: sono vNIC di VM.
3. Le VLAN sono tre (20, 30, 100): la porta **deve** essere un trunk, perché una porta di accesso appartiene a una sola VLAN.
4. Il MAC nella VLAN 100 ha un prefisso diverso: con buona probabilità è la scheda fisica dell'host, usata per la gestione (la VLAN 100 è la VLAN di gestione di quell'azienda).

**Conclusione:** dietro `Gi1/0/11` c'è un host di virtualizzazione con almeno tre VM, in due VLAN, e la sua interfaccia di gestione. Per la VLAN 20 ci sono **due** VM; la lista ammessa sul trunk deve contenere almeno 20, 30 e 100.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: che cosa fa un vSwitch? Perché la porta verso `HV1` è un trunk e non una porta di accesso?

---

<a id="l60_6"></a>
## 60.6 I container

Una VM è un computer intero: il suo sistema operativo ha un kernel, i driver, i servizi di sistema, e occupa qualche gigabyte di disco e di memoria prima ancora di far girare il programma che ti serve. A volte è troppo. Se ti serve solo **un programma**, con le sue librerie, puoi impacchettare quello: è un **container**.

Le parole da conoscere:

- **Immagine** (*image*): il pacchetto, in sola lettura, che contiene il programma, le sue librerie e i file di configurazione di base. Pesa spesso decine o centinaia di megabyte, non gigabyte. Si costruisce da una ricetta scritta (per Docker, un file chiamato `Dockerfile`).
- **Registro** (*registry*): il «magazzino» da cui si scaricano le immagini, pubblico (come Docker Hub) o privato.
- **Container**: un'immagine **in esecuzione**. Dalla stessa immagine si possono avviare molti container identici.
- **Runtime** (*container runtime*, motore dei container): il software che scarica le immagini, avvia e ferma i container e li isola. Esempi: **Docker**, **Podman**, **containerd**.

E adesso il punto chiave. Un container **non ha un kernel suo**: usa il **kernel del sistema operativo dell'host**, condiviso con tutti gli altri container. Il kernel gli fa vedere un mondo privato, con tre attrezzi (su Linux):

- **isolamento della vista** (i *namespace*): il container vede solo i suoi processi, il suo file system, le sue interfacce di rete, il suo nome host;
- **limiti di risorse** (i *cgroup*): non può usare più processore o memoria di quanto gli è concesso;
- **file system a strati**: l'immagine resta in sola lettura; ciò che il container scrive finisce in uno strato suo, che sparisce con il container (i dati da conservare vanno in un **volume** esterno).

Ecco la risposta a **P-L60-02**: è la **D**, il **kernel** dell'host. Non ne hanno uno proprio (**A**): è questo che li rende leggeri e veloci da avviare (secondi o meno, contro le decine di secondi, o i minuti, di una VM che deve avviare un sistema operativo intero). Non c'è un hypervisor in mezzo (**B**): un container è un normale processo dell'host, isolato. E l'indirizzo IP (**C**) non è per forza condiviso: con l'impostazione più comune ogni container ha un suo indirizzo privato dietro un bridge virtuale, come vedi tra poco.

Una conseguenza pratica del kernel condiviso: un container fatto per Linux ha bisogno di un kernel **Linux**. Su Windows e macOS, Docker Desktop lo risolve in modo nascosto: avvia una piccola **VM Linux** e ci fa girare dentro i container.

**I container in rete.** Il runtime crea di solito un **bridge** virtuale nell'host (con Docker si chiama `docker0` e usa per default la rete `172.17.0.0/16`): ogni container riceve lì un indirizzo privato. Per uscire verso la rete, l'host fa NAT con il proprio indirizzo; per raggiungere un servizio dentro il container dall'esterno, si **pubblica una porta**: con `-p 8080:80`, chi si collega alla porta TCP 8080 dell'host arriva alla porta 80 del container. È la stessa idea del port forwarding sui router (L45).

<a id="f-l60-03"></a>
**Figura 60.3**

![Confronto fra due pile. Macchine virtuali: hardware, hypervisor e tre VM, ciascuna con il proprio sistema operativo, kernel compreso, librerie e applicazione. Container: hardware, sistema operativo dell'host con un unico kernel, runtime dei container e tre container che contengono solo librerie e applicazione. Le VM sono più pesanti e lente ad avviarsi; i container più leggeri e rapidi.](../figure/L60/F-L60-03.svg)

Le VM portano ciascuna il proprio sistema operativo sopra un hypervisor; i container condividono il kernel dell'host e portano solo il programma e le sue librerie. Tempi e pesi sono ordini di grandezza (T-L60-02).

<a id="q-l60-04"></a>
**Ferma e prova · Q-L60-04** · *scelta singola*

Il fornitore delle telecamere offre il suo software di registrazione come **container per Linux**. Dove lo può far girare l'officina?

- **A.** Su qualunque sistema, perché il container porta con sé il suo kernel.
- **B.** Solo su uno switch Cisco.
- **C.** Solo su un hypervisor di tipo 1.
- **D.** Su un host (o una VM) Linux con un runtime per container.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** È l'idea sbagliata più diffusa: il container **non** porta un kernel, usa quello dell'host.
- **B.** Alcuni switch Cisco possono ospitare container (vedi il riquadro «Container dentro gli apparati» di 60.6), ma è un caso particolare, non l'unico.
- **C.** Un container non ha bisogno di un hypervisor; semmai di un sistema operativo.
- **D.** Corretta: serve un kernel Linux e un runtime (Docker, Podman…). Può anche essere una VM Linux dentro `HV1`: container e VM si combinano benissimo.

</details>

> **Nel mondo reale · Container dentro gli apparati.** Diversi switch e router Cisco con IOS XE possono ospitare piccole applicazioni in container accanto al sistema operativo di rete (*application hosting*): per esempio un agente di monitoraggio o uno strumento di diagnosi che gira direttamente nello switch. Le piattaforme supportate e i limiti cambiano fra modelli e versioni: verificali nella documentazione dell'apparato.

---

<a id="l60_7"></a>
## 60.7 VM o container?

Non sono rivali: rispondono a domande diverse. Una VM imita **un computer**; un container impacchetta **un'applicazione**.

<a id="t-l60-02"></a>
**Tabella 60.2 · T-L60-02** · VM e container a confronto

| | Macchina virtuale | Container |
| --- | --- | --- |
| Che cosa virtualizza | l'hardware: un computer completo | il sistema operativo: una vista privata dello stesso kernel |
| Chi la esegue | l'hypervisor | il runtime dei container, sul sistema operativo dell'host |
| Sistema operativo | ognuna il suo, kernel compreso | condiviso: il kernel dell'host |
| Sistemi diversi sullo stesso host | sì (Windows e Linux insieme) | no: stesso tipo di kernel dell'host |
| Dimensione tipica | gigabyte | megabyte (decine o centinaia) |
| Avvio | decine di secondi o minuti | secondi o meno |
| Isolamento | forte: confine dell'hypervisor | buono, ma più debole: il kernel è in comune |
| Uso tipico | server completi, sistemi diversi, programmi che non nascono per i container | applicazioni divise in tanti piccoli servizi (*microservizi*), molte copie uguali, ambienti di prova da ricreare in fretta |

Due osservazioni da tecnico. La prima: per **isolamento** le VM restano più forti, perché un difetto del kernel in comune può, in teoria, toccare tutti i container dell'host. La seconda: spesso si usano **insieme**, con i container che girano dentro VM. È quasi sempre così nel cloud.

Quando i container diventano centinaia, sparsi su molti host, li si affida a un **orchestratore** (il più noto è **Kubernetes**), che decide dove avviarli, li riavvia se cadono e ne aggiunge copie quando il carico cresce. Per il CCNA basta sapere che esiste.

<a id="cg-l60-01"></a>
**Caso guidato · CG-L60-01** · VM o container per l'officina

Il tecnico ti chiede di scegliere per tre richieste. Completa.

1. Il gestionale, che il fornitore distribuisce come installazione per Windows Server. Scelta: **____**, perché **____**.
2. Un piccolo server web che deve mostrare in sala clienti lo stato delle riparazioni, preparato da uno sviluppatore come immagine. Scelta: **____**, che può girare in **____** Linux già presente in `HV1`.
3. Un ambiente di prova per Ansible (L62) da cancellare e ricreare uguale ogni volta. Entrambe le scelte funzionano; un container è **più ____ da ricreare**, una VM Linux è **più vicina a ____**.

<details>
<summary>Riscontro</summary>

1. **VM**, perché il gestionale ha bisogno di un sistema operativo intero (e Windows: non può condividere un kernel Linux).
2. **Container**, che può girare in **una VM** Linux già presente in `HV1`, con un runtime installato.
3. Un container è **più rapido** da ricreare; una VM Linux è **più vicina a un computer vero**, come quello da cui lavorerai. Nel manuale userai una VM Linux, che è anche il tuo laboratorio.

</details>

---

<a id="l60_8"></a>
## 60.8 Il cloud in breve

La virtualizzazione è la base del **cloud**. Un fornitore di cloud ha data center pieni di host e ti affitta una parte delle loro risorse, via Internet, pagando a consumo. La definizione più citata (del NIST, l'ente di standard degli Stati Uniti) insiste su alcune caratteristiche: risorse **a richiesta**, che ti prendi da solo da un portale, **accessibili dalla rete**, **condivise** fra molti clienti, **elastiche** (crescono e calano in fretta) e **misurate** (paghi ciò che usi).

Che cosa affitti? Dipende da **dove finisce il tuo lavoro** e comincia quello del fornitore.

<a id="t-l60-03"></a>
**Tabella 60.3 · T-L60-03** · modelli di servizio

| Modello | Il fornitore gestisce | Tu gestisci | Esempio per l'officina |
| --- | --- | --- | --- |
| **IaaS** (*Infrastructure as a Service*) | data center, host, rete, hypervisor | le VM: sistema operativo, aggiornamenti, programmi, dati | spostare la VM del gestionale su una VM affittata nel cloud |
| **PaaS** (*Platform as a Service*) | tutto fino alla piattaforma (sistema, database, ambiente di esecuzione) | la tua applicazione e i suoi dati | il sito dello sviluppatore caricato su una piattaforma che lo esegue |
| **SaaS** (*Software as a Service*) | tutto, applicazione compresa | solo l'uso, gli utenti e i dati | la posta presso il provider; il servizio di backup di L06 |

E **chi** usa quell'infrastruttura:

- **cloud pubblico**: l'infrastruttura del fornitore, condivisa con molti clienti (ognuno isolato dagli altri);
- **cloud privato**: un'infrastruttura con le stesse caratteristiche (portale, risorse a richiesta) ma **dedicata** a una sola organizzazione, nel suo data center o presso un fornitore;
- **cloud ibrido**: pubblico e privato (o on-premises) usati insieme e collegati, per esempio con una VPN (L59).

L'officina, dopo questa lezione, è un piccolo caso **ibrido** in senso largo: il gestionale gira in sede su `HV1`, mentre la posta, il sito e il backup stanno da fornitori esterni. Notalo: un host di virtualizzazione con due VM **non** è un cloud privato. Gli mancano il portale per servirsi da soli e l'elasticità: è semplicemente **virtualizzazione on-premises**.

> **All'esame.** L'obiettivo 1.2 della v2.0 nomina hypervisor, VM e container, non il cloud. Le distinzioni di questo paragrafo sono il contesto in cui quelle tecnologie vivono, e possono comparire nelle domande su argomenti collegati, che il programma ammette. Non serve altro dettaglio.

<a id="q-l60-05"></a>
**Ferma e prova · Q-L60-05** · *abbinamento*

Abbina il servizio al modello.

| Servizio | Modello |
| --- | --- |
| 1. Una VM Linux affittata, di cui curi sistema e aggiornamenti | a. SaaS |
| 2. La posta elettronica dell'officina presso il provider | b. PaaS |
| 3. Una piattaforma a cui consegni solo il codice del sito, che lo esegue per te | c. IaaS |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–b.** Più il fornitore si prende in carico, più si sale da IaaS a SaaS.

</details>

---

<a id="l60_9"></a>
## 60.9 Laboratorio

<a id="a-l60-01"></a>
**Attività · A-L60-01** · il trunk verso l'host in Packet Tracer

Packet Tracer non ha un hypervisor. Possiamo però **simulare** la parte di rete con un trucco onesto: un secondo switch 2960 fa la parte del **vSwitch** dentro l'host, e due server fanno la parte della VM e dell'interfaccia di gestione. Il comportamento visto da `SW1-UFFICIO` è lo stesso di un host vero: un trunk con due VLAN e due MAC.

File proposto: `L60_host_virtuale.pkt`. Se non ce l'hai, costruisci la topologia:

| Dispositivo | Modello in Packet Tracer | Collegamento | Indirizzi |
| --- | --- | --- | --- |
| `SW1-UFFICIO` | 2960-24TT | `Fa0/5` ↔ `HV1-VSWITCH` `Gi0/1`; `Fa0/2` ↔ `PC-UFFICIO` | SVI VLAN 99: `192.168.10.226/28` |
| `HV1-VSWITCH` | 2960-24TT (fa la parte del vSwitch) | `Fa0/1` ↔ `VM-GESTIONALE`; `Fa0/2` ↔ `HV1-GESTIONE` | — |
| `VM-GESTIONALE` | Server-PT | `Fa0/1` di `HV1-VSWITCH` | `192.168.10.170/27`, gateway `.161` |
| `HV1-GESTIONE` | Server-PT | `Fa0/2` di `HV1-VSWITCH` | `192.168.10.233/28`, gateway `.225` |
| `PC-UFFICIO` | PC-PT | `Fa0/2` di `SW1-UFFICIO` | `192.168.10.175/27`, gateway `.161` |

1. Su **entrambi** gli switch crea le VLAN 10 (UFFICIO), 99 (GESTIONE) e 999 (NATIVA). Su `SW1-UFFICIO` metti `Fa0/2` in accesso nella VLAN 10 e crea la SVI `interface vlan 99` con `192.168.10.226 255.255.255.240`.
2. Su `SW1-UFFICIO`, configura `Fa0/5` come in 60.5. Qui dall'altra parte c'è davvero uno switch, quindi **salta** `spanning-tree portfast trunk`: con un host vero lo metteresti. Le protezioni di L57 e L58 qui non sono attive: l'ACL ARP non serve.
3. Su `HV1-VSWITCH` configura il «lato host»: `Gi0/1` trunk con nativa 999 e VLAN ammesse 10 e 99; `Fa0/1` in accesso nella VLAN 10 (è il «gruppo di porte VLAN 10»); `Fa0/2` in accesso nella VLAN 99.
4. Configura indirizzi e gateway dei tre dispositivi finali (scheda *Desktop* → *IP Configuration*).
5. Da `PC-UFFICIO` fai `ping 192.168.10.170`. Da `SW1-UFFICIO` fai `ping 192.168.10.233`.
6. Su `SW1-UFFICIO`: `show interfaces trunk` e `show mac address-table`.

<details>
<summary>Che cosa aspettarsi</summary>

I due ping riescono (il primo può perdere un pacchetto per l'ARP, L20). Le due prove non hanno bisogno del router: ciascuna resta dentro la sua VLAN.

`show interfaces trunk`, alla riga `Fa0/5`, mostra `Mode on`, `802.1q`, `trunking`, nativa `999` e `10,99` nelle VLAN ammesse e attive. (La forma di 60.5, con il nome della porta prima di `trunk`, è per gli apparati veri.) La tabella MAC mostra **due** righe su `Fa0/5`: una nella VLAN 10 (`VM-GESTIONALE`) e una nella VLAN 99 (`HV1-GESTIONE`). In Packet Tracer i MAC sono quelli generati dal programma, non con il prefisso `5254.00` di 60.5. Con il modello di Packet Tracer potresti vedere in tabella anche il MAC di `HV1-VSWITCH` stesso, che manda i suoi BPDU e altri messaggi di servizio: è un limite della simulazione, perché un vSwitch vero di solito non partecipa allo spanning tree.

Se il ping verso `.170` fallisce, controlla le VLAN ammesse **su entrambi** i lati e che `Fa0/1` di `HV1-VSWITCH` sia nella VLAN 10: è l'equivalente del gruppo di porte sbagliato.

</details>

<a id="a-l60-02"></a>
**Attività · A-L60-02** · la tua VM Linux (e un container)

Questa è la VM che userai in tutta la Parte IX. Le istruzioni sono generali, perché i menu cambiano fra versioni.

1. Installa un hypervisor di **tipo 2** sul tuo computer (per esempio VirtualBox) e crea una VM con 2 vCPU, 4 GB di memoria e 25 GB di disco. Installaci una distribuzione Linux per server con supporto lungo (per esempio Ubuntu Server LTS o Debian), scaricata dal **sito ufficiale** della distribuzione.
2. Nelle impostazioni di rete della VM, lascia la modalità **NAT**. Avvia la VM e, al suo interno, scrivi `ip a`. Annota l'indirizzo IPv4 e il MAC della scheda.
3. Spegni la VM, passa la scheda di rete in modalità **bridge** (*Scheda con bridge*), riavvia e ripeti `ip a`.
4. Facoltativo, con il container: installa il runtime (`sudo apt install podman` su Ubuntu o Debian), poi confronta il kernel della VM e quello visto da un container:

```
utente@labvm:~$ uname -r
utente@labvm:~$ podman run --rm docker.io/library/alpine uname -r
```

<details>
<summary>Che cosa aspettarsi</summary>

2. In modalità NAT la VM riceve un indirizzo privato da un piccolo server DHCP interno dell'hypervisor (con VirtualBox, di solito `10.0.2.15/24`) e esce verso la tua rete con l'indirizzo del tuo PC, come dietro un router che fa NAT. Il MAC della scheda virtuale, con VirtualBox, di solito comincia con `08:00:27`.
3. In modalità bridge la VM compare nella tua rete di casa come un dispositivo in più: riceve un indirizzo dal **tuo** router, nella stessa rete del PC. Se il PC è collegato con il **cavo**, la sua scheda fisica trasporta ora frame con due MAC diversi: è il caso di 60.4, in piccolo. Se è in **Wi-Fi**, no: una scheda Wi-Fi di solito può trasmettere solo con il proprio MAC, e VirtualBox sostituisce quello della VM con quello del PC. Alcune reti aziendali non accettano la modalità bridge: in quel caso torna in NAT.
4. I due comandi stampano **lo stesso** numero di versione del kernel, anche se il container è basato su un'altra distribuzione (Alpine): è la prova che il container usa il kernel dell'host. Il primo avvio scarica l'immagine (pochi megabyte) dal registro; i successivi partono in un attimo. Con Docker al posto di Podman il comando è `sudo docker run --rm alpine uname -r` (senza `sudo` funziona solo se il tuo utente è nel gruppo `docker`).

</details>

<a id="ct-l60-01"></a>
**Caso tuo · CT-L60-01** · la seconda VM, senza istruzioni

Il tecnico crea in `HV1` una seconda VM, Linux, chiamata `AUTOMAZIONE`: sarà il punto da cui gestirai gli apparati nelle prossime lezioni. Sta nella VLAN 99 con l'indirizzo `192.168.10.236/28`. Aggiungila al laboratorio di A-L60-01 e falla rispondere al ping da `SW1-UFFICIO`. Prima di cominciare, decidi: serve cambiare qualcosa sulla porta `Fa0/5` di `SW1-UFFICIO`? E su `HV1-VSWITCH`?

<details>
<summary>Soluzione</summary>

Sulla porta `Fa0/5` di `SW1-UFFICIO` **non serve cambiare niente**: la VLAN 99 è già ammessa sul trunk. Su `HV1-VSWITCH` basta collegare un nuovo Server-PT (`AUTOMAZIONE`) a una porta libera, per esempio `Fa0/3`, in accesso nella **VLAN 99**: è come collegare la nuova VM al gruppo di porte già esistente. Indirizzo `192.168.10.236`, maschera `255.255.255.240`, gateway `192.168.10.225`. Il ping da `SW1-UFFICIO` a `192.168.10.236` riesce, e `show mac address-table` mostra ora **tre** righe su `Fa0/5`, due delle quali nella VLAN 99, oltre a quella eventuale di `HV1-VSWITCH` stesso (se una manca, quel dispositivo tace da più di 5 minuti: fagli un ping e riguarda).

Nella rete vera non serve toccare nemmeno le protezioni di 60.5: nella VLAN 99 snooping e DAI non sono attivi, e `AUTOMAZIONE` potrà aprire sessioni SSH verso gli apparati perché l'ACL `GESTIONE-VTY` ammette tutta la rete `192.168.10.224/28` ([55.8 in L55](L55_acl_standard.md#l55_8)).

Se invece la nuova VM fosse stata in una VLAN nuova (per esempio la 20), avresti dovuto creare la VLAN su entrambi gli switch e aggiungerla su **entrambi** i capi del trunk con `switchport trunk allowed vlan add 20`.

</details>

---

<a id="l60_10"></a>
## 60.10 Spiegalo con parole tue

<a id="e-l60-01"></a>
**Spiegalo con parole tue · E-L60-01** · *risposta aperta*

Prepara per Marta la risposta alla sua domanda di 60.1, in 6–8 righe: che cosa compra con il secondo preventivo, che cosa ci guadagna e quale rischio nuovo si prende. Usa le parole host, macchina virtuale e istantanea.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che l'**host** è un server fisico su cui girano più computer «finti», le **macchine virtuali**;
- cita almeno due vantaggi concreti (meno hardware, **istantanee** prima degli aggiornamenti, spostare la VM su un host nuovo senza reinstallare);
- dice il rischio: un guasto dell'host ferma tutte le VM, quindi servono backup veri (l'istantanea non lo è).

**Esempio:** «Con il secondo preventivo compri un server più grosso, l'host, che fa girare dentro di sé più computer virtuali. Il primo sarà il gestionale, identico a oggi, con lo stesso indirizzo. Quando servirà un altro server non dovrai comprarne uno: lo creeremo dentro l'host in pochi minuti. Prima di ogni aggiornamento del gestionale faremo un'istantanea, così se qualcosa va storto torniamo indietro subito. E quando l'host sarà vecchio, sposteremo le macchine virtuali su uno nuovo senza reinstallare niente. Il rischio è che, se si rompe l'host, si fermano tutte le macchine insieme: per questo l'host ha dischi doppi e continueremo a fare il backup ogni sera.»

</details>

---

<a id="l60_r2"></a>
## Riepilogo

- La **virtualizzazione** divide un server fisico (l'**host**) in più **macchine virtuali**. L'**hypervisor** crea le VM, divide le risorse e le isola.
- Una **VM** ha vCPU, memoria, un **disco virtuale** (file sull'host) e una o più **vNIC**, e un sistema operativo ospite completo.
- **Tipo 1** (*bare metal*): sull'hardware; server e data center (ESXi, Hyper-V, KVM). **Tipo 2** (*hosted*): sopra un sistema operativo; PC e prove (VirtualBox, VMware Workstation).
- Le vNIC si collegano a un **vSwitch** con gruppi di porte per VLAN; il vSwitch esce dall'host con un **uplink**. Il traffico fra VM dello stesso host e della stessa VLAN **non esce** dall'host.
- La porta dello switch verso un host con più VLAN è un **trunk 802.1Q** con le **sole** VLAN necessarie, nativa senza host, `nonegotiate`, PortFast per trunk. Segni di un host virtualizzato: più MAC e più VLAN dietro una porta, prefissi come `00:50:56` o `52:54:00`.
- Quando un server diventa VM cambia il **MAC**: aggiorna l'ACL ARP della DAI e la port security, se ci sono.
- Un **container** è un'**immagine** in esecuzione, gestita da un **runtime** (Docker, Podman); è isolato (namespace, cgroup) ma **condivide il kernel** dell'host. Più leggero e rapido di una VM, isolamento più debole, stesso tipo di kernel dell'host.
- **Cloud:** IaaS (affitti VM), PaaS (affitti la piattaforma), SaaS (usi il programma); pubblico, privato, ibrido.

---

<a id="l60_v"></a>
## 60.11 Verifica della lezione

Dodici domande; le ultime quattro ripassano L28, L12, L11 e L45. Annota la sicurezza, poi controlla nel paragrafo 60.12.

<a id="v-l60-01"></a>
### V-L60-01 · scelta singola

Quale frase descrive un hypervisor di tipo 1?

- **A.** Un programma che si installa sopra Windows o macOS per creare VM.
- **B.** Un software che si installa direttamente sull'hardware del server ed esegue le VM.
- **C.** Il runtime che avvia i container.
- **D.** Una VM con privilegi speciali che gestisce le altre.

<a id="v-l60-02"></a>
### V-L60-02 · scelta multipla (più risposte giuste)

Quali risorse ha una macchina virtuale? Seleziona tutte le risposte corrette.

- **A.** Un processore virtuale (vCPU).
- **B.** Uno o più dischi virtuali.
- **C.** Una o più schede di rete virtuali (vNIC), con un MAC.
- **D.** Un collegamento fisico suo allo switch, obbligatorio.
- **E.** Un proprio sistema operativo, con il suo kernel.

<a id="v-l60-03"></a>
### V-L60-03 · vero o falso, con motivazione

«Due VM sullo stesso host e nella stessa VLAN comunicano passando attraverso lo switch fisico a cui l'host è collegato.»

<a id="v-l60-04"></a>
### V-L60-04 · trova l'errore

Un host di virtualizzazione ha VM nelle VLAN 10 e 20 e la sua interfaccia di gestione nella VLAN 99. Le VM della VLAN 20 non comunicano con il resto della rete; le altre sì. Ecco la porta dello switch:

```
interface GigabitEthernet1/0/8
 description HOST-VIRT trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,99
 switchport mode trunk
 switchport nonegotiate
```

Qual è l'errore e come lo correggi?

<a id="v-l60-05"></a>
### V-L60-05 · scelta singola

Un container avviato su un host Linux con kernel 6.8, a partire da un'immagine di un'altra distribuzione Linux, quale kernel usa?

- **A.** Il kernel 6.8 dell'host.
- **B.** Il kernel incluso nell'immagine.
- **C.** Un kernel fornito dall'hypervisor.
- **D.** Nessun kernel: i container non ne hanno bisogno.

<a id="v-l60-06"></a>
### V-L60-06 · abbinamento

Abbina il termine alla definizione.

| Termine | Definizione |
| --- | --- |
| 1. Immagine | a. Il software che scarica, avvia e isola i container |
| 2. Registro | b. Un'immagine in esecuzione |
| 3. Runtime | c. Il pacchetto in sola lettura con programma e librerie |
| 4. Container | d. Il magazzino da cui si scaricano le immagini |

<a id="v-l60-07"></a>
### V-L60-07 · scenario

Un'azienda vuole far girare sullo stesso server fisico un'applicazione che esiste solo per Windows Server e tre servizi Linux. Scegli fra VM e container per ciascuno e motiva in due righe.

<a id="v-l60-08"></a>
### V-L60-08 · scelta singola

Un'azienda affitta da un fornitore alcune VM, sulle quali installa e aggiorna da sé sistema operativo e programmi. Quale modello di servizio usa?

- **A.** SaaS
- **B.** PaaS
- **C.** IaaS
- **D.** Cloud privato

<a id="v-l60-09"></a>
### V-L60-09 · ripasso L28 · scelta singola

Sul trunk verso `HV1` la VLAN nativa è la 999. Il tecnico, per errore, configura nel vSwitch il gruppo di porte della VM del gestionale con «nessuna VLAN» (frame senza etichetta). A quale VLAN `SW1-UFFICIO` associa i frame della VM?

- **A.** Alla VLAN 10, perché la VM ha un indirizzo della VLAN 10.
- **B.** A nessuna, perché un trunk non ammette frame senza etichetta.
- **C.** Alla VLAN 1, perché è quella predefinita.
- **D.** Alla VLAN 999, perché è la nativa del trunk.

<a id="v-l60-10"></a>
### V-L60-10 · ripasso L12 · scenario

Di notte il tecnico sposta, senza spegnerla, una VM da un host collegato a `Gi1/0/11` a un altro host collegato a `Gi1/0/12` dello stesso switch (migrazione «a caldo», *live migration*). Il MAC della vNIC non cambia. Che cosa deve succedere nella tabella MAC dello switch, e che cosa lo provoca?

<a id="v-l60-11"></a>
### V-L60-11 · ripasso L11 · scelta singola

Il MAC `52:54:00:12:a1:70` di una vNIC: che cosa dice il suo primo byte?

- **A.** È un indirizzo multicast.
- **B.** È un indirizzo universale, assegnato a un costruttore dall'IEEE.
- **C.** È un indirizzo amministrato localmente, unicast.
- **D.** È l'indirizzo di broadcast.

<a id="v-l60-12"></a>
### V-L60-12 · ripasso L45 · scelta singola

Un container con un server web sulla porta 80 viene avviato con `-p 8080:80` su un host `192.168.10.236`. Quale indirizzo deve usare un browser di un PC della rete per raggiungerlo?

- **A.** `http://192.168.10.236:80`
- **B.** `http://192.168.10.236:8080`
- **C.** `http://172.17.0.2:8080`
- **D.** `http://192.168.10.236`, senza porta

---

<a id="l60_s"></a>
## 60.12 Soluzioni ragionate

<a id="s-v-l60-01"></a>
### Soluzione V-L60-01

**Risposta corretta: B.**

- **A.** È il tipo 2: sopra un sistema operativo.
- **B.** Corretta: *bare metal*, direttamente sull'hardware.
- **C.** Il runtime gestisce container, non VM, e non è un hypervisor.
- **D.** Alcuni hypervisor hanno una VM privilegiata di servizio, ma non è la definizione del tipo 1.

Rileggi [60.3](#l60_3).

<a id="s-v-l60-02"></a>
### Soluzione V-L60-02

**Risposte corrette: A, B, C, E.**

- **A.** Corretta.
- **B.** Corretta: file o volumi sull'host.
- **C.** Corretta: il MAC lo assegna l'hypervisor.
- **D.** Le VM si collegano al vSwitch; il cavo fisico è dell'host ed è condiviso.
- **E.** Corretta: è la differenza principale rispetto ai container.

Rileggi [60.2](#l60_2).

<a id="s-v-l60-03"></a>
### Soluzione V-L60-03

**Falso.** Stessa VLAN e stesso host: il **vSwitch** consegna i frame direttamente, senza farli uscire dall'uplink. Lo switch fisico non vede quel traffico. Rileggi [60.4](#l60_4).

<a id="s-v-l60-04"></a>
### Soluzione V-L60-04

La VLAN **20** manca dalla lista ammessa: il trunk porta solo 10 e 99, e i frame etichettati 20 vengono scartati. Correzione, in modalità di configurazione dell'interfaccia: `switchport trunk allowed vlan add 20` (oppure `switchport trunk allowed vlan 10,20,99`). Attento a non scrivere `switchport trunk allowed vlan 20` da solo: **sostituirebbe** la lista e taglierebbe fuori le VLAN 10 e 99. Rileggi [60.5](#l60_5).

<a id="s-v-l60-05"></a>
### Soluzione V-L60-05

**Risposta corretta: A.**

- **A.** Corretta: il kernel è condiviso con l'host.
- **B.** L'immagine contiene programmi e librerie, non un kernel che venga avviato.
- **C.** Nei container non c'è un hypervisor.
- **D.** Ogni processo ha bisogno di un kernel: il container usa quello dell'host.

Rileggi [60.6](#l60_6).

<a id="s-v-l60-06"></a>
### Soluzione V-L60-06

**1–c, 2–d, 3–a, 4–b.** Rileggi [60.6](#l60_6).

<a id="s-v-l60-07"></a>
### Soluzione V-L60-07

L'applicazione Windows va in una **VM**: ha bisogno del suo sistema operativo, e un container su un host Linux condividerebbe un kernel Linux. I tre servizi Linux possono andare in **container** (leggeri, rapidi da aggiornare), per esempio dentro una VM Linux sullo stesso host; oppure in tre VM, se serve un isolamento più forte. Una risposta che mette tutto in VM non è sbagliata, ma spreca risorse. Rileggi [60.7](#l60_7).

<a id="s-v-l60-08"></a>
### Soluzione V-L60-08

**Risposta corretta: C.**

- **A.** Nel SaaS non installi niente: usi un programma già pronto.
- **B.** Nel PaaS il sistema operativo lo cura il fornitore.
- **C.** Corretta: affitti l'infrastruttura (VM) e curi tutto il resto.
- **D.** «Privato» dice **per chi** è l'infrastruttura, non che cosa affitti: è un modello di distribuzione, non di servizio.

Rileggi [60.8](#l60_8).

<a id="s-v-l60-09"></a>
### Soluzione V-L60-09

**Risposta corretta: D.**

- **A.** Lo switch non guarda l'indirizzo IP per decidere la VLAN: un frame senza etichetta su un trunk appartiene alla **nativa**.
- **B.** 802.1Q prevede i frame senza etichetta: appartengono alla VLAN nativa.
- **C.** La VLAN 1 è la nativa **predefinita**, ma qui è stata cambiata in 999.
- **D.** Corretta: per lo switch sono frame della 999, che su questo trunk non è nemmeno fra le VLAN ammesse: non arrivano a nessuno, e il gestionale sparisce. È uno dei motivi per cui l'etichetta nel gruppo di porte deve coincidere con lo switch.

Rileggi [28.4 in L28](L28_trunk.md#l28_4).

<a id="s-v-l60-10"></a>
### Soluzione V-L60-10

La riga del MAC della VM deve passare da `Gi1/0/11` a `Gi1/0/12`. Lo switch la aggiorna appena riceve un frame **con quel MAC di origine** da `Gi1/0/12` (apprendimento dal MAC di origine, L12). Per non aspettare il primo frame spontaneo della VM, l'hypervisor di destinazione manda di solito subito un frame di annuncio (per esempio un ARP gratuito o un frame simile, L20) a nome della VM. Rileggi [12.2 in L12](L12_switch.md#l12_2).

<a id="s-v-l60-11"></a>
### Soluzione V-L60-11

**Risposta corretta: C.**

- **A.** Il bit multicast (I/G) è il bit meno significativo di `0x52` = `0101 0010`: vale 0, quindi unicast.
- **B.** Il secondo bit da destra (U/L) vale 1: non è universale.
- **C.** Corretta: amministrato localmente, unicast.
- **D.** Il broadcast è `ff:ff:ff:ff:ff:ff`.

Rileggi [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

<a id="s-v-l60-12"></a>
### Soluzione V-L60-12

**Risposta corretta: B.**

- **A.** La porta 80 è quella **interna** del container; sull'host è pubblicata la 8080.
- **B.** Corretta: indirizzo dell'host, porta pubblicata 8080; l'host la traduce verso la porta 80 del container, come un port forwarding.
- **C.** `172.17.0.2` sarebbe l'indirizzo privato del container, dietro il bridge dell'host: dagli altri PC non si raggiunge, e la porta interna non è la 8080.
- **D.** Senza porta il browser usa la 80 dell'host, dove non c'è niente.

Rileggi [60.6](#l60_6) e [45.7 in L45](L45_nat.md#l45_7).

---

<a id="l60_k"></a>
## 60.13 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L60-01 | Che cosa fa un hypervisor? | Crea le VM, divide fra loro le risorse dell'host e le isola |
| K-L60-02 | Tipo 1 e tipo 2? | Tipo 1 sull'hardware (ESXi, Hyper-V, KVM); tipo 2 sopra un sistema operativo (VirtualBox, VMware Workstation) |
| K-L60-03 | Che cos'è un vSwitch? | Uno switch software nell'hypervisor che collega le vNIC delle VM fra loro e all'uplink fisico |
| K-L60-04 | Porta dello switch verso un host con VM in più VLAN? | Trunk 802.1Q con le sole VLAN necessarie, nativa senza host, nonegotiate, PortFast per trunk |
| K-L60-05 | Che cosa condividono i container di un host? | Il kernel del sistema operativo dell'host |
| K-L60-06 | Immagine, registro, runtime, container? | Pacchetto in sola lettura; magazzino delle immagini; motore che li esegue; immagine in esecuzione |
| K-L60-07 | VM o container: chi isola di più? | La VM (confine dell'hypervisor); il container condivide il kernel |
| K-L60-08 | IaaS, PaaS, SaaS? | Affitti VM e curi il sistema; affitti la piattaforma e curi l'applicazione; usi un programma già pronto |
| K-L60-09 | Prefissi MAC tipici di VM? | VMware `00:50:56`; KVM `52:54:00`; VirtualBox `08:00:27` |
| K-L60-10 | L'istantanea è un backup? | No: sta sullo stesso host; serve a tornare indietro dopo un cambiamento |

---

<a id="l60_f"></a>
## Fonti della lezione

- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivi 1.2 e 2.2.d.
- P. Mell, T. Grance, *The NIST Definition of Cloud Computing*, NIST SP 800-145, 2011 (caratteristiche, modelli di servizio e di distribuzione).
- G. J. Popek, R. P. Goldberg, «Formal Requirements for Virtualizable Third Generation Architectures», *Communications of the ACM* 17(7), 1974 (definizione di hypervisor).
- NIST, [*Guide to Security for Full Virtualization Technologies*](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-125.pdf), SP 800-125, 2011 (che cosa isola l'hypervisor, e che cosa no).
- IEEE Std 802.1Q-2022 (etichetta VLAN).
- Open Container Initiative, *Image Format Specification* e *Runtime Specification* (immagini e runtime) (versioni 1.1.1 e 1.3.0).
- Linux man-pages, `namespaces(7)` e `cgroups(7)`.
- Documentazione di Docker (rete `bridge`, pubblicazione delle porte) e di Podman. Uso di `docker` senza `sudo`: Docker Docs, [*Linux post-installation steps for Docker Engine*](https://docs.docker.com/engine/install/linux-postinstall/).
- Documentazione di Oracle VirtualBox (modalità di rete NAT e bridge), di VMware (prefisso MAC `00:50:56`) e di QEMU/KVM (prefisso `52:54:00`).
- Broadcom, *vSphere Networking*, «MAC Address Generation on ESXi Hosts», vSphere 8.0 (prefisso `00:0C:29`): <https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vsphere-networking/mac-addresses/mac-address-generation-on-esxi-hosts.html>.
- Oracle VirtualBox, codice sorgente, `HostImpl.cpp` (prefisso `08:00:27` nella versione open source): <https://raw.githubusercontent.com/VirtualBox/virtualbox/main/src/VBox/Main/src-server/HostImpl.cpp>.
- Cisco, *VLAN Configuration Guide* (trunk) e *Layer 2 Configuration Guide* (`spanning-tree portfast trunk`), Catalyst 9300, IOS XE 17.12; *Programmability Configuration Guide*, IOS XE 17.12, capitolo «Application Hosting» (la forma del comando PortFast per trunk varia fra versioni).

Il nome dell'host (`HV1`), il suo indirizzo di gestione, la porta 5 di `SW1-UFFICIO` e i MAC degli output sono d'esempio. Prodotti e condizioni di licenza degli hypervisor cambiano spesso: la lezione evita di proposito versioni e prezzi.

---

[← Lezione 59 · VPN e IPsec](L59_vpn_ipsec.md) · [Indice](../README.md#indice) · [Lezione 61 · Modi di gestire una rete →](L61_gestione_rete.md)
