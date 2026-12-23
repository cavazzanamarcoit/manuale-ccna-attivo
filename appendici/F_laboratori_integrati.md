<a id="f"></a>

# Appendice F · Laboratori integrati

Nelle lezioni ogni laboratorio allena un argomento. Una rete vera li chiede tutti insieme: un PC che «non va» può avere la VLAN sbagliata, il pool sbagliato o un'ACL sbagliata, e sta a te capire quale. Questi otto laboratori combinano più lezioni, con aiuti che calano dal primo all'ultimo.

I casi sono **inventati** e indipendenti fra loro e dall'Officina Rossi. Puoi farli nell'ordine che vuoi, purché tu abbia finito le lezioni indicate; l'ordine proposto è anche quello della difficoltà.

<a id="t-f00-01"></a>
**Tabella F.1 · T-F00-01** · gli otto laboratori

| Laboratorio | Argomenti | Lezioni da aver finito | Difficoltà | Tempo | Aiuti |
| --- | --- | --- | --- | --- | --- |
| [F.1 Libreria Quinterno](#f_1) | switch, VLAN, trunk, SSH | L24–L28 | ●○○○○ | 1 h | tutti i passi, con i comandi |
| [F.2 Ostello Tre Fontane](#f_2) | routing fra VLAN, DHCP con relay | L27–L28, L34–L37, L43 | ●●○○○ | 1 h 15 min | comandi con spazi da completare |
| [F.3 Radio Controvento](#f_3) | Rapid PVST+, EtherChannel, porte di bordo | L27–L32 | ●●○○○ | 1 h 15 min | nomi dei comandi, senza i valori |
| [F.4 Apicoltura Monte Rovere](#f_4) | route statiche, default e floating, IPv4 e IPv6 | L35, L37–L38 | ●●●○○ | 1 h 30 min | una tabella da riempire |
| [F.5 Consorzio Valcupa](#f_5) | OSPF: costo, DR, default annunciata | L37, L39–L40 | ●●●○○ | 1 h 30 min | indizi a parte, da leggere se serve |
| [F.6 Galleria Pervinca](#f_6) | NAT, PAT, ACL standard ed estese | L25, L36, L45, L55–L56 | ●●●●○ | 1 h 45 min | un solo consiglio di metodo |
| [F.7 Scuola di musica Contrappunto](#f_7) | otto guasti in una rete già configurata | L26–L45, L55–L56, L65 | ●●●●○ | 2 h | solo le segnalazioni degli utenti |
| [F.8 Acquario Punta Grecale](#f_8) | prova finale, dal piano di indirizzi al collaudo | L17, L24–L45, L55–L58, L67 | ●●●●● | 3–4 h | nessuno |

I tempi sono stime per chi fa il laboratorio la prima volta, costruzione della topologia compresa. Se ti serve il doppio, va bene lo stesso.

## Prima di cominciare

**Come lavorare.** Leggi le consegne, disegna la rete su carta, poi costruiscila. Mentre la costruisci, assegna ai PC, ai server e alle stampanti gli indirizzi fissi della tabella: le consegne parlano soprattutto di router e switch. Dopo ogni blocco di comandi verifica: chi configura tutto e prova alla fine, cerca gli errori in un mucchio. Vai alla soluzione solo dopo aver scritto la tua ipotesi. Una soluzione diversa da quella del libro è giusta se rispetta le consegne e supera tutte le verifiche.

**Gli apparati.** Router **ISR4331** e switch **2960-24TT** in Packet Tracer. Se preferisci un 3650, cambiano i nomi delle porte (`GigabitEthernet1/0/1` e così via), non i comandi: il 3650 va anche alimentato con il suo modulo, dalla scheda *Physical*. In F.3 usa comunque i 2960: i costi STP del testo valgono per le loro porte a 100 Mbit/s.

**La porta G0/0/2 dell'ISR4331**, nei nostri laboratori, è un alloggiamento SFP vuoto. Dove la tabella dei collegamenti la usa, monta prima un modulo **GLC-T** a router spento, come in [A-L35-02](../lezioni/L35_primo_router.md#a-l35-02). Se la porta non compare subito, salva, chiudi e riapri il file. Se invece la porta c'è ma il collegamento con la scheda di un PC resta spento, metti in mezzo uno switch 2960 con la configurazione di fabbrica (router sulla Gi0/1, PC sulla Fa0/1): indirizzi e comandi non cambiano.

**I cavi.** Rame diritto fra dispositivi diversi (PC–switch, switch–router), incrociato fra dispositivi uguali e fra PC e router. Il cavo automatico di Packet Tracer sceglie il tipo giusto, ma a volte non la porta: controllala.

**Come leggere le configurazioni.** Sono scritte come in `show running-config`: senza prompt, con `!` a separare i blocchi. Per usarle entra in `configure terminal` e incollale (scheda *CLI*, pulsante *Paste*), un blocco alla volta. Le password sono **esempi**: in una rete vera se ne scelgono altre. Le interfacce di uno switch sono già accese, quelle di un router no: per questo sui router trovi `no shutdown`.

**Che cosa può non funzionare nel simulatore.** Le configurazioni e gli output sono scritti per IOS e IOS XE. Li abbiamo controllati sulla documentazione e con una simulazione, cioè un programma che legge le configurazioni e segue i pacchetti. **Nessun laboratorio è stato ancora eseguito** in Packet Tracer o su apparati veri. Ogni laboratorio indica i punti in cui il simulatore può comportarsi in un altro modo. In generale: gli output possono avere meno campi, `show running-config` non accetta sempre `| section`, e i nomi `DR` e `BDR` dipendono anche da chi si accende per primo.

---

<a id="f_1"></a>

## F.1 Libreria Quinterno: due switch, tre VLAN e una porta chiusa a chiave

*Guidato · ●○○○○ · circa 1 ora · lezioni L24–L28 · file proposto: `F1_quinterno.pkt`*

**Obiettivo.** Portare due switch appena usciti dalla scatola a una configurazione ordinata: nomi, VLAN, porte di accesso, un trunk con VLAN nativa dedicata, porte inutilizzate chiuse, gestione solo via SSH.

**Scenario.** La Libreria Quinterno ha il negozio davanti e il retro con l'ufficio ordini. Nella sala c'è anche un angolo lettura con due PC per i clienti, uno davanti e uno nel retro. La titolare chiede due cose: i PC dei clienti non devono parlare con quelli del negozio, e nessun estraneo deve poter entrare negli switch. Il router arriverà più avanti: per ora le VLAN restano separate.

<a id="t-f01-01"></a>
**Tabella F.2 · T-F01-01** · collegamenti

| Da | Porta | A | Porta |
| --- | --- | --- | --- |
| SW-BANCO | Gi0/1 | SW-RETRO | Gi0/1 |
| PC-CASSA | Fa0 | SW-BANCO | Fa0/1 |
| PC-LETTURA1 | Fa0 | SW-BANCO | Fa0/11 |
| PC-ORDINI | Fa0 | SW-RETRO | Fa0/1 |
| PC-LETTURA2 | Fa0 | SW-RETRO | Fa0/11 |
| PC-TECNICO | Fa0 | SW-RETRO | Fa0/22 |

<a id="f-f01-01"></a>
**Figura F.1**

![Due switch collegati da un trunk. A sinistra PC-CASSA nella VLAN 110 e PC-LETTURA1 nella VLAN 120; a destra PC-ORDINI nella 110, PC-LETTURA2 nella 120 e PC-TECNICO nella 190.](../figure/F/F-F01-01.svg)

La Libreria Quinterno: due switch, un trunk e tre VLAN.

<a id="t-f01-02"></a>
**Tabella F.3 · T-F01-02** · indirizzi

| Dispositivo | Interfaccia | VLAN | Indirizzo | Gateway |
| --- | --- | --- | --- | --- |
| PC-CASSA | Fa0 | 110 NEGOZIO | `172.22.110.11/24` | — |
| PC-ORDINI | Fa0 | 110 NEGOZIO | `172.22.110.12/24` | — |
| PC-LETTURA1 | Fa0 | 120 LETTURA | `172.22.120.11/24` | — |
| PC-LETTURA2 | Fa0 | 120 LETTURA | `172.22.120.12/24` | — |
| PC-TECNICO | Fa0 | 190 GESTIONE | `172.22.190.10/28` | — |
| SW-BANCO | Vlan190 | 190 GESTIONE | `172.22.190.2/28` | — |
| SW-RETRO | Vlan190 | 190 GESTIONE | `172.22.190.3/28` | — |

Su entrambi gli switch: Fa0/1–10 nella VLAN 110, Fa0/11–20 nella 120, Fa0/22 nella 190, il resto parcheggiato nella VLAN 901 e spento.

### Consegne

Per ogni passo trovi i comandi per SW-BANCO. Su **SW-RETRO** li riscrivi tu, cambiando ciò che va cambiato: il nome, la descrizione del trunk e l'indirizzo di gestione.

1. **Topologia.** Metti gli apparati, tira i cavi della tabella F.2 e assegna gli indirizzi ai PC (*Desktop → IP Configuration*).
2. **Nome e accesso.** Dalla console:

   ```
   enable
   configure terminal
   hostname SW-BANCO
   no ip domain-lookup
   enable secret Esempio-Enable-1
   username tecnico privilege 15 secret Esempio-Tecnico-1
   line console 0
   login local
   logging synchronous
   exit
   ```

3. **VLAN.** Creale **prima** di usarle:

   ```
   vlan 110
   name NEGOZIO
   vlan 120
   name LETTURA
   vlan 190
   name GESTIONE
   vlan 900
   name NATIVA
   vlan 901
   name PARCHEGGIO
   exit
   ```

4. **Porte di accesso.** Un blocco per mestiere:

   ```
   interface range FastEthernet0/1 - 10
   switchport mode access
   switchport access vlan 110
   interface range FastEthernet0/11 - 20
   switchport mode access
   switchport access vlan 120
   interface FastEthernet0/22
   switchport mode access
   switchport access vlan 190
   exit
   ```

   *Ferma e prova:* PC-CASSA e PC-ORDINI si vedono già? Prevedi, poi prova: la risposta è in fondo alla soluzione.

5. **Trunk.** Su Gi0/1, con la nativa dedicata e l'elenco delle VLAN ammesse:

   ```
   interface GigabitEthernet0/1
   description TRUNK verso SW-RETRO Gi0/1
   switchport mode trunk
   switchport trunk native vlan 900
   switchport trunk allowed vlan 110,120,190,900
   switchport nonegotiate
   exit
   ```

   SW-RETRO è ancora da configurare: fino al passo 8 la console può segnalare `NATIVE_VLAN_MISMATCH`. È normale; dopo il passo 8 i messaggi devono smettere.

6. **Porte inutilizzate.**

   ```
   interface range FastEthernet0/21, FastEthernet0/23 - 24, GigabitEthernet0/2
   switchport mode access
   switchport access vlan 901
   shutdown
   exit
   ```

7. **Indirizzo di gestione e SSH.**

   ```
   interface Vlan190
   ip address 172.22.190.2 255.255.255.240
   no shutdown
   exit
   ip domain-name quinterno.example
   crypto key generate rsa
   ```

   Alla domanda sul modulo rispondi `2048`. Poi:

   ```
   ip ssh version 2
   line vty 0 15
   login local
   transport input ssh
   exec-timeout 5 0
   end
   copy running-config startup-config
   ```

8. **SW-RETRO.** Ripeti i passi 2–7 con nome `SW-RETRO`, descrizione `TRUNK verso SW-BANCO Gi0/1` e indirizzo `172.22.190.3`.

### Verifiche

**1. Le VLAN.** Su SW-BANCO (e identico su SW-RETRO):

```
SW-BANCO# show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
110  NEGOZIO                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10
120  LETTURA                          active    Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20
190  GESTIONE                         active    Fa0/22
900  NATIVA                           active
901  PARCHEGGIO                       active    Fa0/21, Fa0/23, Fa0/24, Gi0/2
…
```

`Gi0/1` non compare: è un trunk attivo, e i trunk non appartengono a una VLAN sola.

**2. Il trunk.**

```
SW-BANCO# show interfaces trunk

Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       on           802.1q         trunking      900

Port        Vlans allowed on trunk
Gi0/1       110,120,190,900

Port        Vlans allowed and active in management domain
Gi0/1       110,120,190,900

Port        Vlans in spanning tree forwarding state and not pruned
Gi0/1       110,120,190,900
```

**3. Chi parla con chi.**

| Prova | Esito atteso | Perché |
| --- | --- | --- |
| PC-CASSA → `172.22.110.12` | risponde | stessa VLAN, attraverso il trunk |
| PC-LETTURA1 → `172.22.120.12` | risponde | stessa VLAN, attraverso il trunk |
| PC-CASSA → `172.22.120.11` | nessuna risposta | un'altra rete, e non c'è un gateway |
| PC-TECNICO → `172.22.190.2` e `172.22.190.3` | rispondono | VLAN di gestione |

La terza prova, da sola, non dimostra che le VLAN separano: quei PC hanno anche indirizzi di reti diverse. Per esserne sicuro dai per un minuto a PC-LETTURA1 l'indirizzo `172.22.110.50/24` e ripeti il ping da PC-CASSA verso `.50`: ora la rete IP è la stessa, il cavo finisce nello stesso switch, e **non risponde lo stesso**. A separarli è la VLAN. Poi rimetti `172.22.120.11`.

**4. SSH sì, Telnet no.** Da PC-TECNICO, *Command Prompt*:

```
C:\> ssh -l tecnico 172.22.190.2
Password:
SW-BANCO#
```

`telnet 172.22.190.2` deve essere rifiutato. Entri direttamente al prompt `#` perché l'utente ha il livello 15. Ripeti le due prove con `172.22.190.3`.

**5. Porte chiuse e configurazione salvata.** `show ip interface brief` dà `administratively down` per Fa0/21, Fa0/23, Fa0/24 e Gi0/2. `show startup-config` mostra il nome e le VLAN delle porte che hai configurato.

<details>
<summary>Soluzione completa</summary>

```
hostname SW-BANCO
!
no ip domain-lookup
enable secret Esempio-Enable-1
username tecnico privilege 15 secret Esempio-Tecnico-1
ip domain-name quinterno.example
!
vlan 110
 name NEGOZIO
vlan 120
 name LETTURA
vlan 190
 name GESTIONE
vlan 900
 name NATIVA
vlan 901
 name PARCHEGGIO
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 110
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 120
!
interface FastEthernet0/22
 switchport mode access
 switchport access vlan 190
!
interface range FastEthernet0/21, FastEthernet0/23 - 24, GigabitEthernet0/2
 switchport mode access
 switchport access vlan 901
 shutdown
!
interface GigabitEthernet0/1
 description TRUNK verso SW-RETRO Gi0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 110,120,190,900
 switchport mode trunk
 switchport nonegotiate
!
interface Vlan190
 ip address 172.22.190.2 255.255.255.240
 no shutdown
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line console 0
 login local
 logging synchronous
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
```

```
hostname SW-RETRO
!
no ip domain-lookup
enable secret Esempio-Enable-1
username tecnico privilege 15 secret Esempio-Tecnico-1
ip domain-name quinterno.example
!
vlan 110
 name NEGOZIO
vlan 120
 name LETTURA
vlan 190
 name GESTIONE
vlan 900
 name NATIVA
vlan 901
 name PARCHEGGIO
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 110
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 120
!
interface FastEthernet0/22
 switchport mode access
 switchport access vlan 190
!
interface range FastEthernet0/21, FastEthernet0/23 - 24, GigabitEthernet0/2
 switchport mode access
 switchport access vlan 901
 shutdown
!
interface GigabitEthernet0/1
 description TRUNK verso SW-BANCO Gi0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 110,120,190,900
 switchport mode trunk
 switchport nonegotiate
!
interface Vlan190
 ip address 172.22.190.3 255.255.255.240
 no shutdown
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line console 0
 login local
 logging synchronous
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
```

**Risposta al passo 4.** No, per due motivi. SW-RETRO è ancora vuoto: PC-CASSA è nella VLAN 110, PC-ORDINI nella 1. E anche con il passo 4 già fatto su SW-RETRO non basterebbe: Gi0/1 è ancora nella VLAN 1 e il cavo fra gli switch non porta la 110. (In quel secondo caso, se le due porte negoziassero un trunk da sole, il ping riuscirebbe: per non dipendere dalla negoziazione si scrive `switchport mode trunk` e la si spegne.)

La forma `crypto key generate rsa general-keys modulus 2048` fa in una riga ciò che al passo 7 chiede il modulo. Se la tua versione non la accetta, usa quella del passo 7.

</details>

### Errori tipici

| Sintomo | Causa probabile | Rileggi |
| --- | --- | --- |
| I PC della stessa VLAN non si vedono fra i due switch | la VLAN manca su uno switch, o nell'elenco delle ammesse | [28.7](../lezioni/L28_trunk.md#l28_7) |
| Messaggi `NATIVE_VLAN_MISMATCH` in console | nativa 900 su un solo lato | [28.4](../lezioni/L28_trunk.md#l28_4) |
| `crypto key generate rsa` rifiutato | mancano il nome dell'apparato o il dominio | [25.6](../lezioni/L25_configurazione_base_ssh.md#l25_6) |
| `Vlan190` resta `up/down` | nessuna porta attiva in VLAN 190: il trunk è giù o non la ammette | [25.5](../lezioni/L25_configurazione_base_ssh.md#l25_5) |
| Dopo il riavvio non c'è più niente | configurazione non salvata | [24.6](../lezioni/L24_ios.md#l24_6) |

---

<a id="f_2"></a>

## F.2 Ostello Tre Fontane: le VLAN si parlano e un server lontano dà gli indirizzi

*Guidato a metà · ●●○○○ · circa 1 ora e 15 minuti · lezioni L27–L28, L34–L37, L43 · file proposto: `F2_ostello.pkt`*

**Obiettivo.** Far comunicare tre VLAN con un router-on-a-stick e distribuire gli indirizzi da un server DHCP che sta in un'altra rete, con il relay.

**Scenario.** L'Ostello Tre Fontane ha le prese di rete nelle camere, una reception e un piccolo locale tecnico. Il vecchio router non ha più una linea da servire, ma funziona ancora: farà da server DHCP per tutto l'ostello, `R-SERVIZI`. Il router nuovo, `R-OSTELLO`, collega le reti. La stampante della reception ha un indirizzo fisso, perché il gestionale la cerca sempre lì.

<a id="t-f02-01"></a>
**Tabella F.4 · T-F02-01** · collegamenti

| Da | Porta | A | Porta |
| --- | --- | --- | --- |
| R-OSTELLO | G0/0/1 | SW-OSTELLO | Gi0/1 |
| SW-OSTELLO | Gi0/2 | SW-PIANO | Gi0/1 |
| R-SERVIZI | G0/0/0 | SW-OSTELLO | Fa0/21 |
| PC-CAMERA1 | Fa0 | SW-OSTELLO | Fa0/1 |
| PC-RECEPTION | Fa0 | SW-OSTELLO | Fa0/11 |
| STAMPANTE | Fa0 | SW-OSTELLO | Fa0/12 |
| PC-CAMERA2 | Fa0 | SW-PIANO | Fa0/1 |

<a id="f-f02-01"></a>
**Figura F.2**

![R-OSTELLO in alto collegato allo switch SW-OSTELLO; a questo sono collegati SW-PIANO, un PC delle camere, la reception con la stampante e R-SERVIZI. La richiesta DHCP di una camera sale a R-OSTELLO in broadcast e ne riparte in unicast verso R-SERVIZI.](../figure/F/F-F02-01.svg)

Il Discover di una camera arriva a R-SERVIZI solo perché R-OSTELLO lo trasforma in un messaggio unicast.

<a id="t-f02-02"></a>
**Tabella F.5 · T-F02-02** · indirizzi

| Dispositivo | Interfaccia | VLAN | Indirizzo | Gateway |
| --- | --- | --- | --- | --- |
| R-OSTELLO | G0/0/1.210 | 210 CAMERE | `10.64.10.1/25` | — |
| R-OSTELLO | G0/0/1.220 | 220 RECEPTION | `10.64.10.129/26` | — |
| R-OSTELLO | G0/0/1.230 | 230 SERVIZI | `10.64.10.193/28` | — |
| R-OSTELLO | G0/0/1.290 | 290 GESTIONE | `10.64.10.209/28` | — |
| R-SERVIZI | G0/0/0 | 230 SERVIZI | `10.64.10.194/28` | `10.64.10.193` |
| STAMPANTE | Fa0 | 220 RECEPTION | `10.64.10.135/26` | `10.64.10.129` |
| SW-OSTELLO | Vlan290 | 290 GESTIONE | `10.64.10.210/28` | `10.64.10.209` |
| SW-PIANO | Vlan290 | 290 GESTIONE | `10.64.10.211/28` | `10.64.10.209` |
| PC-CAMERA1 | Fa0 | 210 CAMERE | DHCP | DHCP |
| PC-CAMERA2 | Fa0 | 210 CAMERE | DHCP | DHCP |
| PC-RECEPTION | Fa0 | 220 RECEPTION | DHCP | DHCP |

### Consegne

1. **Gli switch, da solo.** Su entrambi crea le VLAN 210, 220, 230, 290 e 900 (nativa). Porte di accesso su SW-OSTELLO: Fa0/1–10 in 210, Fa0/11–20 in 220, Fa0/21 in 230. Su SW-PIANO: Fa0/1–20 in 210. I trunk, tutti con nativa 900: SW-OSTELLO Gi0/1 (210, 220, 230, 290, 900); Gi0/2 e la Gi0/1 di SW-PIANO (solo 210, 290, 900). Le SVI di gestione con il loro gateway.

2. **Il router, da completare.** Su R-OSTELLO:

   ```
   interface GigabitEthernet0/0/1
    no shutdown
   interface GigabitEthernet0/0/1.210
    encapsulation dot1Q ____
    ip address 10.64.10.1 ________________
   interface GigabitEthernet0/0/1.220
    encapsulation ______________
    ip address 10.64.10.129 ________________
   interface GigabitEthernet0/0/1.230
    ________________________
    ip address 10.64.10.193 ________________
   ```

   La `.290` la scrivi per intero tu. *Ferma e prova:* da R-OSTELLO `ping 10.64.10.210` e `ping 10.64.10.211`.

3. **Il server, da completare.** Su R-SERVIZI: l'indirizzo, poi

   ```
   ip route 0.0.0.0 0.0.0.0 ____________
   ip dhcp excluded-address 10.64.10.1 10.64.10.9
   ip dhcp excluded-address ____________ ____________
   ip dhcp pool CAMERE
    network 10.64.10.0 ________________
    default-router ____________
   ip dhcp pool RECEPTION
    network ____________ ________________
    default-router ____________
   ```

   Nella reception vanno lasciati liberi i primi 11 indirizzi, gateway compreso: ci sta la stampante e qualche altro apparecchio fisso. Prima di andare avanti calcola quanti indirizzi può prestare ciascun pool.

4. **Il relay, da solo.** Su quali sottointerfacce di R-OSTELLO va, e con quale indirizzo?

5. **I client.** Metti i tre PC in DHCP e dai l'indirizzo fisso alla stampante.

6. **Una domanda.** A che serve la route di default di R-SERVIZI, se il server ha un solo cavo e una sola rete? Rispondi, poi toglila e chiedi un indirizzo da una camera. Rimettila.

### Verifiche

**1. Gli indirizzi prestati.** Su R-SERVIZI (il MAC e l'ora saranno i tuoi):

```
R-SERVIZI# show ip dhcp binding
…
IP address      Client-ID/              Lease expiration    Type       State      Interface
…
10.64.10.10     0100.d0ba.1177.01       …                   Automatic  Active     GigabitEthernet0/0/0
10.64.10.11     0100.d0ba.1177.02       …                   Automatic  Active     GigabitEthernet0/0/0
10.64.10.140    0100.d0ba.1177.03       …                   Automatic  Active     GigabitEthernet0/0/0
```

Tutti i prestiti passano dalla G0/0/0: le richieste arrivano dal relay, non dai client.

**2. Il relay.**

```
R-OSTELLO# show ip interface GigabitEthernet0/0/1.210 | include Helper
  Helper address is 10.64.10.194
```

**3. Le strade.** Da PC-CAMERA2 (`10.64.10.10` o `.11`):

| Prova | Esito atteso |
| --- | --- |
| `ping 10.64.10.1` | risponde: è il gateway |
| `ping 10.64.10.135` | risponde: la stampante, attraverso il router |
| `tracert 10.64.10.194` | due righe: `10.64.10.1`, poi `10.64.10.194` |
| `ping 10.64.10.210` | risponde: gli switch hanno il gateway |

Che un ospite possa raggiungere la gestione degli switch non va bene, ma è la rete che hai costruito: il routing fra VLAN apre **tutte** le strade. Chiuderle è il lavoro delle ACL, in [F.6](#f_6).

<details>
<summary>Soluzione completa</summary>

```
hostname R-OSTELLO
!
interface GigabitEthernet0/0/1
 description TRUNK verso SW-OSTELLO Gi0/1
 no shutdown
!
interface GigabitEthernet0/0/1.210
 encapsulation dot1Q 210
 ip address 10.64.10.1 255.255.255.128
 ip helper-address 10.64.10.194
!
interface GigabitEthernet0/0/1.220
 encapsulation dot1Q 220
 ip address 10.64.10.129 255.255.255.192
 ip helper-address 10.64.10.194
!
interface GigabitEthernet0/0/1.230
 encapsulation dot1Q 230
 ip address 10.64.10.193 255.255.255.240
!
interface GigabitEthernet0/0/1.290
 encapsulation dot1Q 290
 ip address 10.64.10.209 255.255.255.240
```

```
hostname R-SERVIZI
!
ip dhcp excluded-address 10.64.10.1 10.64.10.9
ip dhcp excluded-address 10.64.10.129 10.64.10.139
!
ip dhcp pool CAMERE
 network 10.64.10.0 255.255.255.128
 default-router 10.64.10.1
!
ip dhcp pool RECEPTION
 network 10.64.10.128 255.255.255.192
 default-router 10.64.10.129
!
interface GigabitEthernet0/0/0
 ip address 10.64.10.194 255.255.255.240
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.64.10.193
```

```
hostname SW-OSTELLO
!
vlan 210
 name CAMERE
vlan 220
 name RECEPTION
vlan 230
 name SERVIZI
vlan 290
 name GESTIONE
vlan 900
 name NATIVA
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 210
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 220
!
interface FastEthernet0/21
 switchport mode access
 switchport access vlan 230
!
interface GigabitEthernet0/1
 description TRUNK verso R-OSTELLO G0/0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 210,220,230,290,900
 switchport mode trunk
!
interface GigabitEthernet0/2
 description TRUNK verso SW-PIANO Gi0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 210,290,900
 switchport mode trunk
!
interface Vlan290
 ip address 10.64.10.210 255.255.255.240
 no shutdown
!
ip default-gateway 10.64.10.209
```

```
hostname SW-PIANO
!
vlan 210
 name CAMERE
vlan 220
 name RECEPTION
vlan 230
 name SERVIZI
vlan 290
 name GESTIONE
vlan 900
 name NATIVA
!
interface range FastEthernet0/1 - 20
 switchport mode access
 switchport access vlan 210
!
interface GigabitEthernet0/1
 description TRUNK verso SW-OSTELLO Gi0/2
 switchport trunk native vlan 900
 switchport trunk allowed vlan 210,290,900
 switchport mode trunk
!
interface Vlan290
 ip address 10.64.10.211 255.255.255.240
 no shutdown
!
ip default-gateway 10.64.10.209
```

**Perché così.**

- Il relay va dove stanno i **client** (`.210` e `.220`) e punta al **server**. Sulla `.230` non serve: lì il server riceve già i broadcast.
- Il server sceglie il pool dal *giaddr*, che il relay riempie con il proprio indirizzo: `10.64.10.1` per le camere, `10.64.10.129` per la reception.
- **Quanti indirizzi.** CAMERE è una /25: 126 host meno 9 esclusi, **117**. RECEPTION è una /26: 62 host meno 11 esclusi, **51**.
- **La domanda del passo 6.** Le risposte del server vanno in unicast al giaddr, `10.64.10.1`, che per R-SERVIZI è in un'**altra** rete: senza route non sa dove mandarle, e la camera resta senza indirizzo anche se la richiesta era arrivata.
- La VLAN nativa 900 non ha host e sul router non serve una sottointerfaccia dedicata. Se la vuoi scrivere lo stesso, è `encapsulation dot1Q 900 native`.

**In Packet Tracer** `| include` può mancare: usa `show ip interface G0/0/1.210` per intero. Se il primo tentativo DHCP fallisce, aspetta che le porte dello switch diventino verdi e riprova.

</details>

### Errori tipici

| Sintomo | Causa probabile | Rileggi |
| --- | --- | --- |
| Le camere hanno `169.254.x.x`, la reception no | `ip helper-address` dimenticato sulla `.210` | [43.7](../lezioni/L43_dhcpv4.md#l43_7) |
| Nessuno riceve un indirizzo, ma il ping dal router al server riesce | manca la route di ritorno su R-SERVIZI | [37.4](../lezioni/L37_statiche_ipv4.md#l37_4) |
| Un PC riceve `10.64.10.135`, quello della stampante | intervallo escluso troppo corto | [43.5](../lezioni/L43_dhcpv4.md#l43_5) |
| `ip address` rifiutato sulla sottointerfaccia | `encapsulation dot1Q` va scritto prima | [36.3](../lezioni/L36_inter_vlan.md#l36_3) |
| Solo le camere del secondo switch sono isolate | la 210 non è ammessa fra i due switch | [36.7](../lezioni/L36_inter_vlan.md#l36_7) |

---

<a id="f_3"></a>

## F.3 Radio Controvento: due strade, nessun anello

*Con i soli nomi dei comandi · ●●○○○ · circa 1 ora e 15 minuti · lezioni L27–L32 · file proposto: `F3_radio.pkt`*

**Obiettivo.** Prevedere un albero STP, cambiarlo di proposito, raddoppiare un collegamento con LACP e proteggere le porte di bordo.

**Scenario.** Radio Controvento trasmette in diretta 24 ore su 24. Tre switch a triangolo: `SW-REGIA` e `SW-ONDA` nella sala apparati, uniti da due cavi Gigabit; `SW-REDAZIONE` al piano di sopra, con un cavo a 100 Mbit/s verso ciascuno. Il traffico della redazione deve appoggiarsi a SW-REGIA, quello audio a SW-ONDA; se un cavo si rompe, deve bastare l'altro.

<a id="t-f03-01"></a>
**Tabella F.6 · T-F03-01** · collegamenti

| Da | Porta | A | Porta |
| --- | --- | --- | --- |
| SW-REGIA | Gi0/1 | SW-ONDA | Gi0/1 |
| SW-REGIA | Gi0/2 | SW-ONDA | Gi0/2 |
| SW-REGIA | Fa0/23 | SW-REDAZIONE | Fa0/23 |
| SW-ONDA | Fa0/24 | SW-REDAZIONE | Fa0/24 |
| PC-RED1 | Fa0 | SW-REDAZIONE | Fa0/1 |
| PC-RED2 | Fa0 | SW-ONDA | Fa0/1 |
| PC-MIX1 | Fa0 | SW-REDAZIONE | Fa0/11 |
| PC-MIX2 | Fa0 | SW-REGIA | Fa0/11 |

<a id="f-f03-01"></a>
**Figura F.3**

![Tre switch a triangolo, disegnati due volte. Nella VLAN 310 la root è SW-REGIA e SW-REDAZIONE blocca la porta verso SW-ONDA; nella VLAN 320 la root è SW-ONDA e SW-REDAZIONE blocca la porta verso SW-REGIA.](../figure/F/F-F03-01.svg)

Due alberi sullo stesso triangolo: la VLAN 310 ha la root in SW-REGIA, la 320 in SW-ONDA.

<a id="t-f03-02"></a>
**Tabella F.7 · T-F03-02** · indirizzi

| Dispositivo | Interfaccia | VLAN | Indirizzo | Gateway |
| --- | --- | --- | --- | --- |
| PC-RED1 | Fa0 | 310 REDAZIONE | `10.93.31.11/24` | — |
| PC-RED2 | Fa0 | 310 REDAZIONE | `10.93.31.12/24` | — |
| PC-MIX1 | Fa0 | 320 AUDIO | `10.93.32.11/24` | — |
| PC-MIX2 | Fa0 | 320 AUDIO | `10.93.32.12/24` | — |

Su tutti e tre gli switch: Fa0/1–10 nella VLAN 310, Fa0/11–20 nella 320, nativa 900, trunk con 310, 320 e 900 ammesse.

### Consegne

1. **Su carta, prima.** Supponi priorità predefinite, Po1 già formato e questi MAC: SW-REGIA `00d0.ba11.3c00`, SW-ONDA `0060.2f44.1900`, SW-REDAZIONE `0001.6467.a200`. Chi è la root della VLAN 310? Quale porta resta bloccata? Costi: 19 per un cavo a 100 Mbit/s, 3 per Po1 (2 Gbit/s).
2. **VLAN, porte di accesso e trunk** su tutti gli switch: `vlan`, `switchport mode access`, `switchport access vlan`, `switchport mode trunk`, `switchport trunk native vlan`, `switchport trunk allowed vlan`.
3. **EtherChannel** fra SW-REGIA e SW-ONDA con LACP, almeno un lato attivo: `channel-group … mode …`. Prima rendi gemelle le porte.
4. **Rapid PVST+** ovunque: `spanning-tree mode …`.
5. **Le root.** VLAN 310 e 900: root SW-REGIA, riserva SW-ONDA. VLAN 320: root SW-ONDA, riserva SW-REGIA. Usa `spanning-tree vlan … priority …` con 24576 e 28672.
6. **Le porte di bordo.** Su Fa0/1–20 di tutti gli switch: `spanning-tree portfast` e `spanning-tree bpduguard enable`.
7. **I guasti.** Uno alla volta, e ogni volta prevedi prima:
   - a. spegni Gi0/2 su SW-REGIA;
   - b. riaccendi la Gi0/2 e spegni Fa0/23 su SW-REGIA;
   - c. riaccendi la Fa0/23 e collega alla Fa0/5 di SW-REDAZIONE un quarto switch nuovo.

### Verifiche

**1. Il canale.** Su SW-REGIA e su SW-ONDA:

```
SW-REGIA# show etherchannel summary
…
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(P)
```

**2. L'albero della VLAN 310, visto dalla redazione** (i MAC del tuo file saranno altri; priorità, costi e ruoli no):

```
SW-REDAZIONE# show spanning-tree vlan 310

VLAN0310
  Spanning tree enabled protocol rstp
  Root ID    Priority    24886
             Address     00d0.ba11.3c00
             Cost        19
             Port        23 (FastEthernet0/23)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    33078  (priority 32768 sys-id-ext 310)
             Address     0001.6467.a200
             …

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Fa0/1               Desg FWD 19        128.1    P2p Edge
Fa0/23              Root FWD 19        128.23   P2p
Fa0/24              Altn BLK 19        128.24   P2p
```

**3. Tutti i ruoli.**

<a id="t-f03-03"></a>
**Tabella F.8 · T-F03-03** · ruoli e costi attesi

| Switch | VLAN 310: ruolo delle porte | Costo alla root | VLAN 320: ruolo delle porte | Costo alla root |
| --- | --- | --- | --- | --- |
| SW-REGIA | root: Po1 Desg, Fa0/23 Desg | 0 | Po1 Root, Fa0/23 Desg | 3 |
| SW-ONDA | Po1 Root, Fa0/24 Desg | 3 | root: Po1 Desg, Fa0/24 Desg | 0 |
| SW-REDAZIONE | Fa0/23 Root, Fa0/24 **Altn** | 19 | Fa0/24 Root, Fa0/23 **Altn** | 19 |

**4. Il traffico.** PC-RED1 → `10.93.31.12` e PC-MIX1 → `10.93.32.12` rispondono. I due cavi della redazione lavorano entrambi, ciascuno per una VLAN.

<details>
<summary>Soluzione completa</summary>

**Il passo 1.** Le priorità sono uguali (32768 + 310 = 33078), quindi decide il MAC più basso: la root è **SW-REDAZIONE**, lo switch con i collegamenti più lenti. SW-REGIA la raggiunge con costo 19 da Fa0/23 (da Po1 sarebbero 3 + 19 = 22), SW-ONDA con 19 da Fa0/24. Su Po1 i due lati hanno lo stesso costo, 19: è designated chi ha il bridge ID più basso, SW-ONDA. Resta bloccata **Po1 su SW-REGIA**, cioè il collegamento migliore della radio. È il motivo del passo 5.

```
hostname SW-REGIA
!
spanning-tree mode rapid-pvst
spanning-tree vlan 310,900 priority 24576
spanning-tree vlan 320 priority 28672
!
vlan 310
 name REDAZIONE
vlan 320
 name AUDIO
vlan 900
 name NATIVA
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 310
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 320
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/23
 description TRUNK verso SW-REDAZIONE Fa0/23
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
!
interface range GigabitEthernet0/1 - 2
 description Po1 verso SW-ONDA
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
 channel-group 1 mode active
```

```
hostname SW-ONDA
!
spanning-tree mode rapid-pvst
spanning-tree vlan 310,900 priority 28672
spanning-tree vlan 320 priority 24576
!
vlan 310
 name REDAZIONE
vlan 320
 name AUDIO
vlan 900
 name NATIVA
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 310
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 320
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/24
 description TRUNK verso SW-REDAZIONE Fa0/24
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
!
interface range GigabitEthernet0/1 - 2
 description Po1 verso SW-REGIA
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
 channel-group 1 mode active
```

```
hostname SW-REDAZIONE
!
spanning-tree mode rapid-pvst
!
vlan 310
 name REDAZIONE
vlan 320
 name AUDIO
vlan 900
 name NATIVA
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 310
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 320
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/23
 description TRUNK verso SW-REGIA Fa0/23
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
!
interface FastEthernet0/24
 description TRUNK verso SW-ONDA Fa0/24
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
```

**Il passo 7.**

- **a.** `Gi0/2(D)`, ma `Po1(SU)` resta su con un membro. Il costo di Po1 passa da 3 a 4, quello di un cavo solo da 1 Gbit/s; i ruoli non cambiano.
- **b.** Su SW-REDAZIONE la Fa0/24 diventa root port della VLAN 310, con costo 19 + 3 = **22**, in un tempo molto breve. La VLAN 320 non se ne accorge: usava già quella porta.
- **c.** La Fa0/5 va in **err-disabled** appena riceve la prima BPDU. Togli lo switch, poi `shutdown` e `no shutdown` sulla porta.

**In Packet Tracer** il costo di Po1 con due cavi Gigabit è 3, come nella tabella F.8. Se con un membro solo leggi un valore diverso da 4, i ruoli non cambiano: vale per qualunque costo minore di 19.

</details>

### Errori tipici

| Sintomo | Causa probabile | Rileggi |
| --- | --- | --- |
| `Po1(SD)` con le porte `(I)` o `(s)`, secondo la versione | `passive` da entrambe le parti | [32.3](../lezioni/L32_etherchannel.md#l32_3) |
| Una porta del canale è `(s)` | porte non gemelle: nativa o VLAN ammesse diverse | [32.4](../lezioni/L32_etherchannel.md#l32_4) |
| Stessa root per tutte le VLAN | priorità scritta senza l'elenco giusto di VLAN | [31.4](../lezioni/L31_rapid_pvst.md#l31_4) |
| Priorità rifiutata | non è un multiplo di 4096 | [30.4](../lezioni/L30_stp.md#l30_4) |
| Una porta fra switch va in err-disabled | BPDU Guard messa anche sui trunk | [31.6](../lezioni/L31_rapid_pvst.md#l31_6) |

---
<a id="f_4"></a>

## F.4 Apicoltura Monte Rovere: tre sedi e una strada di riserva

*Con una tabella da riempire · ●●●○○ · circa 1 ora e 30 minuti · lezioni L35, L37–L38 · file proposto: `F4_monte_rovere.pkt`*

**Obiettivo.** Collegare tre sedi con sole route statiche, in IPv4 e in IPv6, con una riserva per ogni collegamento fra le sedi e l'uscita verso Internet da una sede sola.

**Scenario.** Apicoltura Monte Rovere ha la sede con gli uffici, il laboratorio di smielatura in collina e un negozio in paese. Le tre sedi sono collegate a triangolo. Internet arriva solo in sede, attraverso la scatola del provider, che è un dispositivo della LAN. Il laboratorio e il negozio devono restare collegati, e navigare, anche se **uno** dei tre cavi si rompe.

Per semplificare, qui il provider conosce le reti private dell'azienda (il NAT lo aggiungerai in F.6) e «Internet» è una rete sola, quella di SRV-WEB: `203.0.113.0/24` e `2001:db8:900d::/64`.

<a id="t-f04-01"></a>
**Tabella F.9 · T-F04-01** · collegamenti

| Da | Porta | A | Porta |
| --- | --- | --- | --- |
| R-SEDE | G0/0/0 | R-SMIELATURA | G0/0/0 |
| R-SEDE | G0/0/2 | R-NEGOZIO | G0/0/0 |
| R-SMIELATURA | G0/0/1 | R-NEGOZIO | G0/0/1 |
| R-SEDE | G0/0/1 | SW-SEDE | Gi0/1 |
| PROVIDER | G0/0/1 | SW-SEDE | Gi0/2 |
| PC-SEDE | Fa0 | SW-SEDE | Fa0/1 |
| PC-SMIELATURA | Fa0 | R-SMIELATURA | G0/0/2 |
| PC-NEGOZIO | Fa0 | R-NEGOZIO | G0/0/2 |
| SRV-WEB | Fa0 | PROVIDER | G0/0/0 |

Serve un modulo GLC-T nella G0/0/2 di R-SEDE, R-SMIELATURA e R-NEGOZIO. `SW-SEDE` resta con la configurazione di fabbrica.

<a id="f-f04-01"></a>
**Figura F.4**

![Tre router a triangolo: R-SEDE, R-SMIELATURA e R-NEGOZIO. R-SEDE raggiunge Internet attraverso PROVIDER, che sta nella sua LAN. Fra le sedi ogni router ha una strada diretta e una di riserva che passa dal terzo; verso SRV-WEB, invece, R-SEDE ha solo la strada attraverso PROVIDER.](../figure/F/F-F04-01.svg)

Il triangolo di Monte Rovere: le frecce piene sono le route principali; quella tratteggiata è la riserva (route floating) fra R-SMIELATURA e R-SEDE. Le altre due riserve passano allo stesso modo dal terzo router.

<a id="t-f04-02"></a>
**Tabella F.10 · T-F04-02** · indirizzi

| Dispositivo | Interfaccia | IPv4 | IPv6 | Gateway |
| --- | --- | --- | --- | --- |
| R-SEDE | G0/0/1 | `10.41.1.1/24` | `2001:db8:a41:1::1/64` | — |
| R-SEDE | G0/0/0 | `10.41.255.1/30` | `2001:db8:a41:f1::1/64` | — |
| R-SEDE | G0/0/2 | `10.41.255.5/30` | `2001:db8:a41:f2::1/64` | — |
| R-SMIELATURA | G0/0/2 | `10.41.2.1/24` | `2001:db8:a41:2::1/64` | — |
| R-SMIELATURA | G0/0/0 | `10.41.255.2/30` | `2001:db8:a41:f1::2/64` | — |
| R-SMIELATURA | G0/0/1 | `10.41.255.9/30` | `2001:db8:a41:f3::1/64` | — |
| R-NEGOZIO | G0/0/2 | `10.41.3.1/24` | `2001:db8:a41:3::1/64` | — |
| R-NEGOZIO | G0/0/0 | `10.41.255.6/30` | `2001:db8:a41:f2::2/64` | — |
| R-NEGOZIO | G0/0/1 | `10.41.255.10/30` | `2001:db8:a41:f3::2/64` | — |
| PROVIDER | G0/0/1 | `10.41.1.254/24` | `2001:db8:a41:1::fe/64` | — |
| PROVIDER | G0/0/0 | `203.0.113.1/24` | `2001:db8:900d::1/64` | — |
| PC-SEDE | Fa0 | `10.41.1.10/24` | `2001:db8:a41:1::10/64` | `10.41.1.1` e `2001:db8:a41:1::1` |
| PC-SMIELATURA | Fa0 | `10.41.2.10/24` | `2001:db8:a41:2::10/64` | `10.41.2.1` e `2001:db8:a41:2::1` |
| PC-NEGOZIO | Fa0 | `10.41.3.10/24` | `2001:db8:a41:3::10/64` | `10.41.3.1` e `2001:db8:a41:3::1` |
| SRV-WEB | Fa0 | `203.0.113.80/24` | `2001:db8:900d::80/64` | `203.0.113.1` e `2001:db8:900d::1` |

**Già dato: il provider.** Incolla questa configurazione su PROVIDER e non toccarla più.

```
hostname PROVIDER
!
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 ip address 203.0.113.1 255.255.255.0
 ipv6 address 2001:db8:900d::1/64
 no shutdown
!
interface GigabitEthernet0/0/1
 ip address 10.41.1.254 255.255.255.0
 ipv6 address 2001:db8:a41:1::fe/64
 no shutdown
!
ip route 10.41.0.0 255.255.0.0 10.41.1.1
ipv6 route 2001:db8:a41::/48 2001:db8:a41:1::1
```

### Consegne

1. **Interfacce.** Indirizzi IPv4 e IPv6 sui tre router, e verifica dei collegamenti con un ping fra vicini. Attento a una riga che in IPv6 si dimentica sempre.
2. **La tabella, prima dei comandi.** Copiala sul quaderno e riempila. Le distanze: 1 per la principale, 5 per la riserva.

   | Router | Destinazione | Principale: next hop | Riserva: next hop |
   | --- | --- | --- | --- |
   | R-SEDE | LAN smielatura | | |
   | R-SEDE | LAN negozio | | |
   | R-SEDE | rete di SRV-WEB | | — |
   | R-SMIELATURA | LAN negozio | | |
   | R-SMIELATURA | tutto il resto | | |
   | R-NEGOZIO | LAN smielatura | | |
   | R-NEGOZIO | tutto il resto | | |

3. **Le route IPv4**, con il solo next hop. Vincolo: su R-SEDE **niente** route di default, ma una route precisa verso la rete di SRV-WEB. Su R-SMIELATURA e R-NEGOZIO la default invece va bene. Perché questa differenza? Pensa a che cosa succede alla route verso `10.41.2.0/24` quando il suo cavo si rompe, e rispondi prima di guardare la soluzione.
4. **Le route IPv6**, con la stessa tabella e lo stesso vincolo: su R-SEDE niente `::/0`. I next hop del piano sono indirizzi globali: al loro posto andrebbero bene anche i link-local?
5. **Il guasto.** Spegni G0/0/0 su R-SEDE. Guarda la tabella di **tutti e tre** i router: in quali cambia qualcosa? Riaccendila, poi rompi uno alla volta gli altri due cavi: ogni volta i tre PC e SRV-WEB devono continuare a rispondersi.

### Verifiche

**1. Con tutti i cavi.**

```
R-SEDE# show ip route static
…
Gateway of last resort is not set

      10.0.0.0/8 is variably subnetted, 8 subnets, 3 masks
S        10.41.2.0/24 [1/0] via 10.41.255.2
S        10.41.3.0/24 [1/0] via 10.41.255.6
S     203.0.113.0/24 [1/0] via 10.41.1.254
```

```
R-SMIELATURA# show ipv6 route static
…
S   ::/0 [1/0]
     via 2001:DB8:A41:F1::1
S   2001:DB8:A41:3::/64 [1/0]
     via 2001:DB8:A41:F3::2
```

`tracert 203.0.113.80` da PC-SMIELATURA: `10.41.2.1`, `10.41.255.1`, `10.41.1.254`, `203.0.113.80`.

**2. Con G0/0/0 di R-SEDE spenta.**

```
R-SEDE# show ip route static
…
      10.0.0.0/8 is variably subnetted, 6 subnets, 3 masks
S        10.41.2.0/24 [5/0] via 10.41.255.6
S        10.41.3.0/24 [1/0] via 10.41.255.6
S     203.0.113.0/24 [1/0] via 10.41.1.254
```

`tracert 203.0.113.80` da PC-SMIELATURA ha una riga in più: `10.41.2.1`, `10.41.255.10`, `10.41.255.5`, `10.41.1.254`, `203.0.113.80`. Lo stesso percorso vale in IPv6 verso `2001:db8:900d::80`. Se il tuo Packet Tracer non accetta la parola `static`, usa `show ip route` o `show ipv6 route` e leggi le righe `S`.

**3. Con il cavo fra R-SMIELATURA e R-NEGOZIO rotto.** I due PC lontani si parlano passando da R-SEDE: `tracert 10.41.3.10` da PC-SMIELATURA dà `10.41.2.1`, `10.41.255.1`, `10.41.255.6`, `10.41.3.10`. Sui due router la route verso l'altra LAN può passare a `[5/0]` oppure restare quella vecchia: il risultato è lo stesso, e la soluzione spiega perché.

<details>
<summary>Soluzione completa</summary>

| Router | Destinazione | Principale | Riserva |
| --- | --- | --- | --- |
| R-SEDE | LAN smielatura | `10.41.255.2` | `10.41.255.6` |
| R-SEDE | LAN negozio | `10.41.255.6` | `10.41.255.2` |
| R-SEDE | rete di SRV-WEB | `10.41.1.254` | — |
| R-SMIELATURA | LAN negozio | `10.41.255.10` | `10.41.255.1` |
| R-SMIELATURA | tutto il resto | `10.41.255.1` | `10.41.255.10` |
| R-NEGOZIO | LAN smielatura | `10.41.255.9` | `10.41.255.5` |
| R-NEGOZIO | tutto il resto | `10.41.255.5` | `10.41.255.9` |

```
hostname R-SEDE
!
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 description verso R-SMIELATURA G0/0/0
 ip address 10.41.255.1 255.255.255.252
 ipv6 address 2001:db8:a41:f1::1/64
 no shutdown
!
interface GigabitEthernet0/0/1
 description LAN sede
 ip address 10.41.1.1 255.255.255.0
 ipv6 address 2001:db8:a41:1::1/64
 no shutdown
!
interface GigabitEthernet0/0/2
 description verso R-NEGOZIO G0/0/0
 ip address 10.41.255.5 255.255.255.252
 ipv6 address 2001:db8:a41:f2::1/64
 no shutdown
!
ip route 203.0.113.0 255.255.255.0 10.41.1.254
ip route 10.41.2.0 255.255.255.0 10.41.255.2
ip route 10.41.2.0 255.255.255.0 10.41.255.6 5
ip route 10.41.3.0 255.255.255.0 10.41.255.6
ip route 10.41.3.0 255.255.255.0 10.41.255.2 5
!
ipv6 route 2001:db8:900d::/64 2001:db8:a41:1::fe
ipv6 route 2001:db8:a41:2::/64 2001:db8:a41:f1::2
ipv6 route 2001:db8:a41:2::/64 2001:db8:a41:f2::2 5
ipv6 route 2001:db8:a41:3::/64 2001:db8:a41:f2::2
ipv6 route 2001:db8:a41:3::/64 2001:db8:a41:f1::2 5
```

```
hostname R-SMIELATURA
!
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 description verso R-SEDE G0/0/0
 ip address 10.41.255.2 255.255.255.252
 ipv6 address 2001:db8:a41:f1::2/64
 no shutdown
!
interface GigabitEthernet0/0/1
 description verso R-NEGOZIO G0/0/1
 ip address 10.41.255.9 255.255.255.252
 ipv6 address 2001:db8:a41:f3::1/64
 no shutdown
!
interface GigabitEthernet0/0/2
 description LAN smielatura
 ip address 10.41.2.1 255.255.255.0
 ipv6 address 2001:db8:a41:2::1/64
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.41.255.1
ip route 0.0.0.0 0.0.0.0 10.41.255.10 5
ip route 10.41.3.0 255.255.255.0 10.41.255.10
ip route 10.41.3.0 255.255.255.0 10.41.255.1 5
!
ipv6 route ::/0 2001:db8:a41:f1::1
ipv6 route ::/0 2001:db8:a41:f3::2 5
ipv6 route 2001:db8:a41:3::/64 2001:db8:a41:f3::2
ipv6 route 2001:db8:a41:3::/64 2001:db8:a41:f1::1 5
```

```
hostname R-NEGOZIO
!
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 description verso R-SEDE G0/0/2
 ip address 10.41.255.6 255.255.255.252
 ipv6 address 2001:db8:a41:f2::2/64
 no shutdown
!
interface GigabitEthernet0/0/1
 description verso R-SMIELATURA G0/0/1
 ip address 10.41.255.10 255.255.255.252
 ipv6 address 2001:db8:a41:f3::2/64
 no shutdown
!
interface GigabitEthernet0/0/2
 description LAN negozio
 ip address 10.41.3.1 255.255.255.0
 ipv6 address 2001:db8:a41:3::1/64
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.41.255.5
ip route 0.0.0.0 0.0.0.0 10.41.255.9 5
ip route 10.41.2.0 255.255.255.0 10.41.255.9
ip route 10.41.2.0 255.255.255.0 10.41.255.5 5
!
ipv6 route ::/0 2001:db8:a41:f2::1
ipv6 route ::/0 2001:db8:a41:f3::1 5
ipv6 route 2001:db8:a41:2::/64 2001:db8:a41:f3::1
ipv6 route 2001:db8:a41:2::/64 2001:db8:a41:f2::1 5
```

**Le risposte.**

- **La riga dimenticata** è `ipv6 unicast-routing`: senza, le interfacce hanno un indirizzo IPv6 ma il router non inoltra.
- **Perché R-SEDE non ha una default.** Immagina `ip route 0.0.0.0 0.0.0.0 10.41.1.254` su R-SEDE, e il cavo verso la smielatura rotto. La route principale dice «per `10.41.2.0/24` vai da `10.41.255.2`». La rete connessa che portava a `10.41.255.2` è sparita, ma la default «porta» a qualunque indirizzo: la ricerca ricorsiva può trovare quella. Allora la principale **resta** in tabella, la riserva non entra, e i pacchetti per la smielatura vanno al provider, che li rimanda a R-SEDE, avanti e indietro. Senza default non c'è niente che possa ingannare la ricerca: caduto il cavo, il next hop non è più raggiungibile, la principale esce e la riserva entra.
- **Perché sui due router periferici la default va bene.** Se si rompe il cavo fra loro, la route di R-SMIELATURA verso il negozio può davvero restare in tabella, risolta con la default. Ma la default porta a R-SEDE, che è proprio la strada di riserva: i pacchetti arrivano lo stesso. Su R-SEDE, invece, la default porta fuori dal triangolo.
- **E in una rete vera?** R-SEDE una default verso Internet la vuole. Lì si scrivono porta **e** next hop, per esempio `ip route 10.41.2.0 255.255.255.0 GigabitEthernet0/0/0 10.41.255.2`: spenta la porta, la route esce di sicuro, default o non default ([37.6](../lezioni/L37_statiche_ipv4.md#l37_6)). Packet Tracer **non accetta** questa forma in IPv4: per questo qui si toglie la causa.
- **I link-local** come next hop andrebbero altrettanto bene, ma con loro la porta è obbligatoria. Qui i next hop sono globali, che si leggono meglio nelle tabelle e sono la forma più sicura nel simulatore.
- **Il passo 5.** Con G0/0/0 di R-SEDE spenta cambia R-SEDE (la LAN della smielatura) e cambia R-SMIELATURA (la default passa a `[5/0]` via `10.41.255.10`; la LAN del negozio resta com'era). **R-NEGOZIO non cambia**: le sue route principali usano gli altri due cavi. La riserva funziona perché è scritta ai **due** capi del cavo rotto.

**Vuoi vedere l'errore dal vivo?** Su una copia del file aggiungi a R-SEDE la default verso `10.41.1.254`, spegni G0/0/0 e guarda la riga di `10.41.2.0/24`. Se resta `[1/0] via 10.41.255.2`, il ping verso la smielatura fallisce ed è la trappola appena descritta; se passa a `[5/0]`, la tua versione toglie la route. Il comportamento può cambiare da una versione all'altra: un buon progetto funziona in entrambi i casi.

</details>

### Errori tipici

| Sintomo | Causa probabile | Rileggi |
| --- | --- | --- |
| Il ping parte da una sede e «non torna» | manca la route dall'altra parte | [37.4](../lezioni/L37_statiche_ipv4.md#l37_4) |
| Le due route per la stessa rete compaiono insieme | distanza 5 dimenticata sulla riserva | [37.7](../lezioni/L37_statiche_ipv4.md#l37_7) |
| Su R-SEDE, a cavo rotto, la route vecchia resta e il ping fallisce | una default su R-SEDE: in alcune versioni il next hop può risolversi attraverso di lei | [37.6](../lezioni/L37_statiche_ipv4.md#l37_6) |
| In IPv6 risponde solo il proprio gateway | `ipv6 unicast-routing` mancante, o route solo IPv4 | [38.6](../lezioni/L38_statiche_ipv6.md#l38_6) |
| I pacchetti girano fra due router fino a esaurire il TTL | una riserva punta a chi rimanda indietro | [37.4](../lezioni/L37_statiche_ipv4.md#l37_4) |

---

<a id="f_5"></a>

## F.5 Consorzio Valcupa: OSPF sceglie, ma lo guidi tu

*Con indizi a parte · ●●●○○ · circa 1 ora e 30 minuti · lezioni L37, L39–L40 · file proposto: `F5_valcupa.pkt`*

**Obiettivo.** Configurare OSPF in area 0 su una rete con un segmento condiviso e un collegamento punto-punto, decidere chi fa il DR, correggere i costi e annunciare l'uscita verso Internet.

**Scenario.** Il Consorzio Valcupa gestisce gli acquedotti di una valle. Tre impianti si affacciano sullo stesso anello Gigabit del consorzio, qui rappresentato da uno switch. Fra l'impianto Nord e l'impianto Sud c'è anche un vecchio ponte radio da **100 Mbit/s**, che deve servire **solo** da riserva. Internet arriva al Centro.

<a id="t-f05-01"></a>
**Tabella F.11 · T-F05-01** · collegamenti

| Da | Porta | A | Porta |
| --- | --- | --- | --- |
| R-CENTRO | G0/0/0 | SW-ANELLO | Fa0/1 |
| R-NORD | G0/0/0 | SW-ANELLO | Fa0/2 |
| R-SUD | G0/0/0 | SW-ANELLO | Fa0/3 |
| R-NORD | G0/0/2 | R-SUD | G0/0/2 |
| R-CENTRO | G0/0/2 | PROVIDER | G0/0/0 |
| PC-CENTRO | Fa0 | R-CENTRO | G0/0/1 |
| PC-NORD | Fa0 | R-NORD | G0/0/1 |
| PC-SUD | Fa0 | R-SUD | G0/0/1 |
| SRV-METEO | Fa0 | PROVIDER | G0/0/1 |

Serve un modulo GLC-T nella G0/0/2 dei tre router del consorzio. `SW-ANELLO` resta com'è in fabbrica.

**Una differenza dal vero.** Le porte Fa del 2960 e le schede dei PC vanno a 100 Mbit/s, e un router può calcolare il costo OSPF sulla velocità negoziata. Nello scenario, invece, l'anello e le LAN sono Gigabit. Per questo, dopo aver cambiato il riferimento, nelle consegne **fissi i costi** con `ip ospf cost`: valgono quelli dello scenario, qualunque velocità abbia il cavo del simulatore.

<a id="f-f05-01"></a>
**Figura F.5**

![Tre router collegati allo stesso switch: R-CENTRO è DR, R-NORD è BDR, R-SUD non partecipa all'elezione. R-NORD e R-SUD hanno anche un ponte radio diretto con costo 100. R-CENTRO è collegato al provider.](../figure/F/F-F05-01.svg)

Il segmento condiviso con il suo DR e, sotto, il ponte radio di riserva fra Nord e Sud.

<a id="t-f05-02"></a>
**Tabella F.12 · T-F05-02** · indirizzi

| Dispositivo | Interfaccia | Indirizzo | Gateway |
| --- | --- | --- | --- |
| R-CENTRO | G0/0/0 | `10.120.0.1/29` | — |
| R-CENTRO | G0/0/1 | `10.120.16.1/23` | — |
| R-CENTRO | G0/0/2 | `198.51.100.18/30` | — |
| R-NORD | G0/0/0 | `10.120.0.2/29` | — |
| R-NORD | G0/0/1 | `10.120.32.1/25` | — |
| R-NORD | G0/0/2 | `10.120.0.9/30` | — |
| R-SUD | G0/0/0 | `10.120.0.3/29` | — |
| R-SUD | G0/0/1 | `10.120.48.1/26` | — |
| R-SUD | G0/0/2 | `10.120.0.10/30` | — |
| PROVIDER | G0/0/0 | `198.51.100.17/30` | — |
| PROVIDER | G0/0/1 | `203.0.113.49/28` | — |
| PC-CENTRO | Fa0 | `10.120.17.10/23` | `10.120.16.1` |
| PC-NORD | Fa0 | `10.120.32.10/25` | `10.120.32.1` |
| PC-SUD | Fa0 | `10.120.48.10/26` | `10.120.48.1` |
| SRV-METEO | Fa0 | `203.0.113.50/28` | `203.0.113.49` |

Router ID: `10.120.255.1` (Centro), `.2` (Nord), `.3` (Sud).

**Già dato: il provider**, che per semplificare conosce le reti del consorzio.

```
hostname PROVIDER
!
interface GigabitEthernet0/0/0
 ip address 198.51.100.17 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/0/1
 ip address 203.0.113.49 255.255.255.240
 no shutdown
!
ip route 10.120.0.0 255.255.0.0 198.51.100.18
```

### Consegne

1. Configura le interfacce dei tre router del consorzio.
2. Accendi OSPF, processo 1, area 0, con comandi `network` che attivino **esattamente** le interfacce interne, ciascuno con la wildcard del suo prefisso. La rete verso il provider non deve entrare in OSPF. LAN passive.
3. R-CENTRO dev'essere DR del segmento condiviso, R-NORD BDR, R-SUD non deve poter diventare né l'uno né l'altro.
4. Il ponte radio è un collegamento con due soli router: configuralo di conseguenza, e dichiarane la velocità vera con `bandwidth`. In Packet Tracer, dopo aver cambiato il tipo di rete ai due capi, salva con `copy running-config startup-config` e riavvia R-NORD e R-SUD con `reload`: i vicini possono non risalire da soli.
5. Guarda la tabella di R-NORD. Come raggiunge la LAN di R-SUD? È quello che vuole il consorzio? Se no, correggi il **metro** di OSPF, uguale su tutti i router, e calcola sul quaderno i tre costi che ne vengono: anello, LAN, ponte radio. Poi scrivili sulle interfacce con `ip ospf cost`, per avere proprio quelli anche nel simulatore.
6. Tutti gli impianti devono uscire su Internet dal Centro, senza route statiche su Nord e Sud.
7. **Il guasto.** Spegni G0/0/0 su R-NORD. Prevedi, con i costi, la nuova strada verso la LAN di R-SUD e verso quella di R-CENTRO, poi controlla.

<details>
<summary>Indizio per il passo 2</summary>

La wildcard è la maschera sottratta da `255.255.255.255`: con una /23 l'ottetto che «si muove» non è l'ultimo soltanto. Rileggi la tabella di [39.7](../lezioni/L39_ospf.md#l39_7).

</details>

<details>
<summary>Indizio per il passo 3</summary>

Le priorità cambiano l'elezione **successiva**, non quella già fatta. Se i ruoli sono già assegnati, serve `clear ip ospf process`, prima sul DR in carica e poi, se occorre, sul BDR: [40.4](../lezioni/L40_ospf_reti.md#l40_4).

</details>

<details>
<summary>Indizio per il passo 5</summary>

Con il riferimento predefinito, 100 Mbit/s e 1 Gbit/s hanno lo stesso costo. Si corregge su **tutti** i router, con un riferimento di 10 000. Il costo è riferimento diviso banda, e per lo scenario la banda dell'anello e delle LAN è 1000 Mbit/s: [39.5](../lezioni/L39_ospf.md#l39_5).

</details>

### Verifiche

**1. I vicini di R-SUD** (l'ordine delle righe può cambiare):

```
R-SUD# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.120.255.1    200   FULL/DR         00:00:34    10.120.0.1      GigabitEthernet0/0/0
10.120.255.2    100   FULL/BDR        00:00:37    10.120.0.2      GigabitEthernet0/0/0
10.120.255.2      0   FULL/  -        00:00:32    10.120.0.9      GigabitEthernet0/0/2
```

R-NORD compare due volte: è vicino su due reti diverse. Sul ponte radio, nella colonna *Pri*, puoi trovare 0 o 1 secondo la versione: lì non c'è elezione, quindi non conta.

**2. I costi di R-NORD.**

```
R-NORD# show ip ospf interface brief
Interface    PID   Area            IP Address/Mask    Cost  State Nbrs F/C
Gi0/0/2      1     0               10.120.0.9/30      100   P2P   1/1
Gi0/0/1      1     0               10.120.32.1/25     10    DR    0/0
Gi0/0/0      1     0               10.120.0.2/29      10    BDR   2/2
```

In Packet Tracer lo stato della G0/0/2 può comparire come `POINT` invece di `P2P`, e l'ultima colonna può dire `0/0` anche con i vicini attivi: per contarli fidati di `show ip ospf neighbor`.

Su R-CENTRO la stessa vista ha solo Gi0/0/0 e Gi0/0/1: la porta verso il provider non è in OSPF. Che le LAN siano passive lo dice `show ip protocols`, su ogni router, alla voce `Passive Interface(s)`.

**3. La tabella di R-NORD.**

```
R-NORD# show ip route ospf
…
Gateway of last resort is 10.120.0.1 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 10.120.0.1, 00:03:12, GigabitEthernet0/0/0
      10.0.0.0/8 is variably subnetted, 8 subnets, 6 masks
O        10.120.16.0/23 [110/20] via 10.120.0.1, 00:03:12, GigabitEthernet0/0/0
O        10.120.48.0/26 [110/20] via 10.120.0.3, 00:03:12, GigabitEthernet0/0/0
```

**4. Con G0/0/0 di R-NORD spenta.**

```
R-NORD# show ip route ospf
…
O*E2  0.0.0.0/0 [110/1] via 10.120.0.10, 00:00:09, GigabitEthernet0/0/2
      10.0.0.0/8 is variably subnetted, 7 subnets, 6 masks
O        10.120.0.0/29 [110/110] via 10.120.0.10, 00:00:09, GigabitEthernet0/0/2
O        10.120.16.0/23 [110/120] via 10.120.0.10, 00:00:09, GigabitEthernet0/0/2
O        10.120.48.0/26 [110/110] via 10.120.0.10, 00:00:09, GigabitEthernet0/0/2
```

In tutti e due i casi PC-NORD raggiunge `203.0.113.50`.

<details>
<summary>Soluzione completa</summary>

```
hostname R-CENTRO
!
interface GigabitEthernet0/0/0
 description ANELLO
 ip address 10.120.0.1 255.255.255.248
 ip ospf cost 10
 ip ospf priority 200
 no shutdown
!
interface GigabitEthernet0/0/1
 description LAN Centro
 ip address 10.120.16.1 255.255.254.0
 ip ospf cost 10
 no shutdown
!
interface GigabitEthernet0/0/2
 description verso PROVIDER
 ip address 198.51.100.18 255.255.255.252
 no shutdown
!
router ospf 1
 router-id 10.120.255.1
 auto-cost reference-bandwidth 10000
 network 10.120.0.0 0.0.0.7 area 0
 network 10.120.16.0 0.0.1.255 area 0
 passive-interface GigabitEthernet0/0/1
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 198.51.100.17
```

```
hostname R-NORD
!
interface GigabitEthernet0/0/0
 description ANELLO
 ip address 10.120.0.2 255.255.255.248
 ip ospf cost 10
 ip ospf priority 100
 no shutdown
!
interface GigabitEthernet0/0/1
 description LAN Nord
 ip address 10.120.32.1 255.255.255.128
 ip ospf cost 10
 no shutdown
!
interface GigabitEthernet0/0/2
 description PONTE RADIO verso R-SUD
 bandwidth 100000
 ip address 10.120.0.9 255.255.255.252
 ip ospf cost 100
 ip ospf network point-to-point
 no shutdown
!
router ospf 1
 router-id 10.120.255.2
 auto-cost reference-bandwidth 10000
 network 10.120.0.0 0.0.0.7 area 0
 network 10.120.0.8 0.0.0.3 area 0
 network 10.120.32.0 0.0.0.127 area 0
 passive-interface GigabitEthernet0/0/1
```

```
hostname R-SUD
!
interface GigabitEthernet0/0/0
 description ANELLO
 ip address 10.120.0.3 255.255.255.248
 ip ospf cost 10
 ip ospf priority 0
 no shutdown
!
interface GigabitEthernet0/0/1
 description LAN Sud
 ip address 10.120.48.1 255.255.255.192
 ip ospf cost 10
 no shutdown
!
interface GigabitEthernet0/0/2
 description PONTE RADIO verso R-NORD
 bandwidth 100000
 ip address 10.120.0.10 255.255.255.252
 ip ospf cost 100
 ip ospf network point-to-point
 no shutdown
!
router ospf 1
 router-id 10.120.255.3
 auto-cost reference-bandwidth 10000
 network 10.120.0.0 0.0.0.7 area 0
 network 10.120.0.8 0.0.0.3 area 0
 network 10.120.48.0 0.0.0.63 area 0
 passive-interface GigabitEthernet0/0/1
```

**Il passo 5.** Con il riferimento predefinito (100 Mbit/s) ogni interfaccia costa 1, ponte radio compreso: R-NORD vede **due** strade da `[110/2]` verso la LAN di R-SUD e divide il traffico, metà sulla radio. Con il riferimento a 10 000 il segmento costa 10 000 ÷ 1000 = 10 e la radio 10 000 ÷ 100 = 100, gli stessi valori scritti con `ip ospf cost`: la strada sull'anello costa 10 + 10 = **20**, quella sulla radio 100 + 10 = **110**. La radio resta fuori dalla tabella, pronta.

**Il passo 7.** Verso la LAN di R-SUD: 100 (radio) + 10 (LAN) = **110**. Verso quella di R-CENTRO: 100 + 10 (anello, da R-SUD) + 10 (LAN) = **120**. La default resta a metrica 1, perché una E2 non somma i costi interni; il next hop però segue la strada nuova.

**Il ritorno.** R-CENTRO fa lo stesso ricalcolo al contrario: la LAN di R-NORD passa da `10.120.0.3` con costo 10 + 100 + 10 = 120.

**Perché tutti e due, riferimento e costi?** In una rete vera basta il riferimento: il router conosce la banda delle sue porte. Qui le porte dello switch e dei PC vanno a 100 Mbit/s, e il costo calcolato dal simulatore può non essere quello dello scenario. `ip ospf cost` ha la precedenza sul calcolo e toglie il dubbio.

**In Packet Tracer**, se la tua versione rifiuta `ip ospf network point-to-point`, il laboratorio funziona lo stesso: sul ponte radio ci saranno un DR e un BDR, e i costi non cambiano.

</details>

### Errori tipici

| Sintomo | Causa probabile | Rileggi |
| --- | --- | --- |
| Nessun vicino sul segmento | wildcard sbagliata, o G0/0/0 resa passiva per errore | [39.7](../lezioni/L39_ospf.md#l39_7) |
| R-CENTRO non è DR nonostante la priorità 200 | l'elezione era già fatta | [40.4](../lezioni/L40_ospf_reti.md#l40_4) |
| Sul ponte radio il vicino può anche essere `FULL`, ma quando si rompe il cavo dell'anello mancano le route che passano dalla radio | tipo di rete diverso ai due capi | [40.6](../lezioni/L40_ospf_reti.md#l40_6) |
| Costi diversi da quelli attesi | riferimento cambiato solo su qualche router, o `ip ospf cost` dimenticato su una porta | [39.5](../lezioni/L39_ospf.md#l39_5) |
| Il vicino sul ponte radio non torna dopo `point-to-point` | in Packet Tracer serve salvare e riavviare i due router | [40.9](../lezioni/L40_ospf_reti.md#l40_9) |
| Nord e Sud senza `O*E2` | su R-CENTRO manca `default-information originate`, o la default statica | [39.7](../lezioni/L39_ospf.md#l39_7) |

---

<a id="f_6"></a>

## F.6 Galleria Pervinca: chi esce, chi entra, chi resta fuori

*Un solo consiglio · ●●●●○ · circa 1 ora e 45 minuti · lezioni L25, L36, L45, L55–L56 · file proposto: `F6_pervinca.pkt`*

**Obiettivo.** Tradurre gli indirizzi verso Internet, pubblicare un server e filtrare il traffico in quattro punti, con ACL standard ed estese, senza bloccare ciò che serve.

**Scenario.** La Galleria Pervinca ha tre reti: l'ufficio, le postazioni per i visitatori e un server con il catalogo delle opere, che dev'essere visibile anche da Internet. Una quarta VLAN serve a gestire lo switch. Il provider ha assegnato il blocco `203.0.113.0/29`: `.1` è suo, `.2` è del router della galleria, `.3` è per il catalogo.

<a id="t-f06-01"></a>
**Tabella F.13 · T-F06-01** · collegamenti

| Da | Porta | A | Porta |
| --- | --- | --- | --- |
| R-GALLERIA | G0/0/1 | SW-GALLERIA | Gi0/1 |
| R-GALLERIA | G0/0/0 | PROVIDER | G0/0/0 |
| PROVIDER | G0/0/1 | SW-INTERNET | Gi0/1 |
| PC-ADMIN | Fa0 | SW-GALLERIA | Fa0/1 |
| PC-UFFICIO | Fa0 | SW-GALLERIA | Fa0/2 |
| PC-VISITA | Fa0 | SW-GALLERIA | Fa0/11 |
| SRV-OPERE | Fa0 | SW-GALLERIA | Fa0/21 |
| SRV-ESTERNO | Fa0 | SW-INTERNET | Fa0/1 |
| PC-ESTERNO | Fa0 | SW-INTERNET | Fa0/2 |

<a id="f-f06-01"></a>
**Figura F.6**

![Il router della galleria con quattro reti interne a sinistra e Internet a destra. Le reti di ufficio, visitatori e catalogo sono inside per il NAT, quella di gestione no. Un'ACL in ingresso filtra i visitatori, una in uscita protegge la gestione, una protegge le linee VTY del router e una, in ingresso dalla parte di Internet, lascia passare solo il catalogo e le risposte.](../figure/F/F-F06-01.svg)

I quattro punti di controllo su R-GALLERIA: visitatori, gestione, linee VTY e Internet. Un'ACL 5 identica sta anche sulle linee VTY di SW-GALLERIA.

<a id="t-f06-02"></a>
**Tabella F.14 · T-F06-02** · indirizzi

| Dispositivo | Interfaccia | VLAN | Indirizzo | Gateway |
| --- | --- | --- | --- | --- |
| R-GALLERIA | G0/0/1.610 | 610 UFFICIO | `172.28.61.1/26` | — |
| R-GALLERIA | G0/0/1.620 | 620 VISITATORI | `172.28.62.1/24` | — |
| R-GALLERIA | G0/0/1.630 | 630 CATALOGO | `172.28.63.1/29` | — |
| R-GALLERIA | G0/0/1.690 | 690 GESTIONE | `172.28.69.1/28` | — |
| R-GALLERIA | G0/0/0 | — | `203.0.113.2/29` | — |
| SW-GALLERIA | Vlan690 | 690 GESTIONE | `172.28.69.2/28` | `172.28.69.1` |
| PC-ADMIN | Fa0 | 610 UFFICIO | `172.28.61.10/26` | `172.28.61.1` |
| PC-UFFICIO | Fa0 | 610 UFFICIO | `172.28.61.11/26` | `172.28.61.1` |
| PC-VISITA | Fa0 | 620 VISITATORI | `172.28.62.50/24` | `172.28.62.1` |
| SRV-OPERE | Fa0 | 630 CATALOGO | `172.28.63.2/29` | `172.28.63.1` |
| PROVIDER | G0/0/0 | — | `203.0.113.1/29` | — |
| PROVIDER | G0/0/1 | — | `198.51.100.1/24` | — |
| SRV-ESTERNO | Fa0 | — | `198.51.100.80/24` | `198.51.100.1` |
| PC-ESTERNO | Fa0 | — | `198.51.100.50/24` | `198.51.100.1` |

**Già dato.** Su SRV-OPERE e SRV-ESTERNO il servizio **HTTP** è acceso (*Services → HTTP*). `SW-INTERNET` resta com'è in fabbrica. Il provider non conosce le reti private:

```
hostname PROVIDER
!
interface GigabitEthernet0/0/0
 ip address 203.0.113.1 255.255.255.248
 no shutdown
!
interface GigabitEthernet0/0/1
 ip address 198.51.100.1 255.255.255.0
 no shutdown
```

### Consegne

1. **La base.** VLAN, porte (Fa0/1–10 ufficio, 11–20 visitatori, 21 catalogo), trunk con nativa 900, sottointerfacce, route di default, SSH su R-GALLERIA e su SW-GALLERIA, con l'utente `tecnico`. Da PC-ADMIN tutto ciò che è interno deve rispondere.
2. **PAT.** Ufficio e visitatori navigano con l'indirizzo della G0/0/0. Usa un'ACL standard numerata come elenco. Il catalogo e la gestione non devono essere in quell'elenco.
3. **NAT statico.** Da Internet il catalogo si apre su `http://203.0.113.3`.
4. **I visitatori** possono: aprire il catalogo in HTTP al suo indirizzo **interno**, pingare il proprio gateway, andare su Internet. Nient'altro: nessun'altra rete interna, nessun altro servizio del server. Un'ACL estesa nominata.
5. **La rete di gestione** si raggiunge solo dall'ufficio. Un'ACL **standard** nominata, nel posto giusto per una standard.
6. **Le linee VTY** di R-GALLERIA e di SW-GALLERIA accettano SSH solo da PC-ADMIN.
7. **Da Internet** entrano solo: le connessioni HTTP al catalogo; le risposte alle connessioni TCP e ai ping aperti dall'interno.

> **Il consiglio.** Metti un'ACL alla volta, e **prima** di applicarla falla girare sulla carta con almeno due flussi che devono passare e due che no, andata e ritorno. Chi le applica tutte insieme non sa quale ha sbagliato.

### Verifiche

<a id="t-f06-03"></a>
**Tabella F.15 · T-F06-03** · il collaudo

| N. | Da | Verso | Esito atteso |
| --- | --- | --- | --- |
| 1 | PC-UFFICIO | `http://198.51.100.80` | si apre |
| 2 | PC-UFFICIO | `ping 198.51.100.80` | risponde |
| 3 | PC-VISITA | `http://198.51.100.80` | si apre |
| 4 | PC-VISITA | `http://172.28.63.2` | si apre |
| 5 | PC-VISITA | `ping 172.28.63.2` | bloccato |
| 6 | PC-VISITA | `ping 172.28.62.1` | risponde |
| 7 | PC-VISITA | `ping 172.28.61.11` | bloccato |
| 8 | PC-VISITA | `ping 172.28.69.2` | bloccato |
| 9 | PC-ADMIN | `ssh -l tecnico 172.28.69.2` | entra |
| 10 | PC-UFFICIO | `ssh -l tecnico 172.28.69.2` | rifiutato |
| 11 | PC-UFFICIO | `ping 172.28.69.2` | risponde |
| 12 | PC-ESTERNO | `http://203.0.113.3` | si apre |
| 13 | PC-ESTERNO | `ping 203.0.113.3` | bloccato |
| 14 | PC-ESTERNO | `ssh -l tecnico 203.0.113.2` | bloccato |
| 15 | PC-VISITA | `ssh -l tecnico 203.0.113.2` | rifiutato |

La prova 15 è quella che si dimentica: per i visitatori l'indirizzo pubblico del router **è** «Internet», quindi la loro ACL lo lascia passare. A fermarli sono le linee VTY.

Completa con quattro controlli rapidi. Da PC-ADMIN `ssh -l tecnico 172.28.61.1` entra in R-GALLERIA; lo stesso comando da PC-UFFICIO è rifiutato. Da SRV-OPERE `ping 172.28.69.2` è bloccato: la gestione si raggiunge solo dall'ufficio. Infine `show access-lists 1` ha due righe sole, ufficio e visitatori.

**La tabella del NAT**, dopo le prove 1, 3 e 12 (le porte saranno altre):

```
R-GALLERIA# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
---  203.0.113.3           172.28.63.2           ---                   ---
tcp  203.0.113.2:1026      172.28.61.11:1026     198.51.100.80:80      198.51.100.80:80
tcp  203.0.113.2:1027      172.28.62.50:1027     198.51.100.80:80      198.51.100.80:80
tcp  203.0.113.3:80        172.28.63.2:80        198.51.100.50:1025    198.51.100.50:1025
```

**I contatori** (i tuoi numeri saranno diversi):

```
R-GALLERIA# show access-lists VISITATORI-IN
Extended IP access list VISITATORI-IN
    10 permit tcp 172.28.62.0 0.0.0.255 host 172.28.63.2 eq www (9 matches)
    20 permit icmp 172.28.62.0 0.0.0.255 host 172.28.62.1 echo (4 matches)
    30 deny ip 172.28.62.0 0.0.0.255 172.28.0.0 0.0.255.255 (12 matches)
    40 permit ip 172.28.62.0 0.0.0.255 any (11 matches)
```

<details>
<summary>Soluzione completa</summary>

```
hostname R-GALLERIA
!
enable secret Esempio-Enable-1
username tecnico privilege 15 secret Esempio-Tecnico-1
ip domain-name pervinca.example
!
interface GigabitEthernet0/0/0
 description verso PROVIDER
 ip address 203.0.113.2 255.255.255.248
 ip nat outside
 ip access-group INTERNET-IN in
 no shutdown
!
interface GigabitEthernet0/0/1
 description TRUNK verso SW-GALLERIA Gi0/1
 no shutdown
!
interface GigabitEthernet0/0/1.610
 encapsulation dot1Q 610
 ip address 172.28.61.1 255.255.255.192
 ip nat inside
!
interface GigabitEthernet0/0/1.620
 encapsulation dot1Q 620
 ip address 172.28.62.1 255.255.255.0
 ip nat inside
 ip access-group VISITATORI-IN in
!
interface GigabitEthernet0/0/1.630
 encapsulation dot1Q 630
 ip address 172.28.63.1 255.255.255.248
 ip nat inside
!
interface GigabitEthernet0/0/1.690
 encapsulation dot1Q 690
 ip address 172.28.69.1 255.255.255.240
 ip access-group SOLO-UFFICIO out
!
ip route 0.0.0.0 0.0.0.0 203.0.113.1
!
access-list 1 permit 172.28.61.0 0.0.0.63
access-list 1 permit 172.28.62.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
ip nat inside source static 172.28.63.2 203.0.113.3
!
access-list 5 permit host 172.28.61.10
!
ip access-list standard SOLO-UFFICIO
 10 permit 172.28.61.0 0.0.0.63
 20 deny any
!
ip access-list extended VISITATORI-IN
 10 permit tcp 172.28.62.0 0.0.0.255 host 172.28.63.2 eq www
 20 permit icmp 172.28.62.0 0.0.0.255 host 172.28.62.1 echo
 30 deny ip 172.28.62.0 0.0.0.255 172.28.0.0 0.0.255.255
 40 permit ip 172.28.62.0 0.0.0.255 any
!
ip access-list extended INTERNET-IN
 10 permit tcp any host 203.0.113.3 eq www
 20 permit tcp any host 203.0.113.2 established
 30 permit icmp any host 203.0.113.2 echo-reply
 40 deny ip any any
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 login local
 transport input ssh
```

```
hostname SW-GALLERIA
!
enable secret Esempio-Enable-1
username tecnico privilege 15 secret Esempio-Tecnico-1
ip domain-name pervinca.example
!
vlan 610
 name UFFICIO
vlan 620
 name VISITATORI
vlan 630
 name CATALOGO
vlan 690
 name GESTIONE
vlan 900
 name NATIVA
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 610
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 620
!
interface FastEthernet0/21
 switchport mode access
 switchport access vlan 630
!
interface GigabitEthernet0/1
 description TRUNK verso R-GALLERIA G0/0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 610,620,630,690,900
 switchport mode trunk
!
interface Vlan690
 ip address 172.28.69.2 255.255.255.240
 no shutdown
!
ip default-gateway 172.28.69.1
!
access-list 5 permit host 172.28.61.10
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 login local
 transport input ssh
```

**Perché così.**

- **`INTERNET-IN` cita `203.0.113.3`**, non `172.28.63.2`. In ingresso da fuori l'ACL lavora **prima** della traduzione: il pacchetto ha ancora l'indirizzo pubblico.
- **`VISITATORI-IN`, l'ordine.** I due permessi stretti stanno prima del divieto largo. La riga 30 copre in una volta `172.28.0.0`–`172.28.255.255`, quindi tutte le reti interne, anche quelle che aggiungerai in questo intervallo.
- **`SOLO-UFFICIO` è in uscita** dalla `.690`: una standard conosce solo l'origine e va vicino alla destinazione. La riga 20 ripete il `deny` implicito, per avere un contatore.
- **Effetto collaterale.** Un ping da PC-UFFICIO a PC-VISITA parte e arriva, ma la risposta entra dalla `.620` e trova la riga 30: per l'ufficio il PC dei visitatori sembra spento. È accettabile; basta saperlo.
- **Che cosa manca.** Le risposte **UDP** (DNS, per esempio) non sono previste dalle consegne: con un DNS esterno servirebbe una riga come quella di [56.7](../lezioni/L56_acl_estese.md#l56_7). Anche SRV-OPERE risponde a chi lo chiama, ma non può aprire connessioni verso Internet: le risposte tornerebbero a `203.0.113.3` su una porta diversa dalla 80. Se gli servono aggiornamenti, aggiungi `permit tcp any host 203.0.113.3 established`.
- Dall'interno il catalogo si apre con l'indirizzo **privato**. Con `http://203.0.113.3` da PC-UFFICIO, su questa configurazione, di solito non funziona: il NAT lavora fra inside e outside.

**In Packet Tracer**, secondo la sua guida, `access-class` è accettato anche sullo switch, e il router accetta `established` ed `echo-reply`. Se li rifiutasse dentro l'ACL nominata, riscrivi `INTERNET-IN` come ACL numerata, per esempio `access-list 110 …`: righe e ordine non cambiano. I contatori compaiono come `(9 match(es))`.

</details>

### Errori tipici

| Sintomo | Causa probabile | Rileggi |
| --- | --- | --- |
| Una sola VLAN non naviga | manca `ip nat inside`, o la rete non è nell'ACL 1 | [45.8](../lezioni/L45_nat.md#l45_8) |
| Da Internet il catalogo non si apre | `INTERNET-IN` cita l'indirizzo privato | [56.7](../lezioni/L56_acl_estese.md#l56_7) |
| L'ufficio non naviga più dopo `INTERNET-IN` | mancano le risposte: `established` | [56.7](../lezioni/L56_acl_estese.md#l56_7) |
| I visitatori non aprono il catalogo | il divieto largo sta prima del permesso | [55.2](../lezioni/L55_acl_standard.md#l55_2) |
| Nessuno raggiunge la gestione, nemmeno l'ufficio | ACL applicata in ingresso invece che in uscita | [55.5](../lezioni/L55_acl_standard.md#l55_5) |
| Ti sei chiuso fuori da SSH | `access-class` con l'host sbagliato: entra dalla console | [55.8](../lezioni/L55_acl_standard.md#l55_8) |

---
<a id="f_7"></a>

## F.7 Scuola di musica Contrappunto: otto guasti

*Solo le segnalazioni · ●●●●○ · circa 2 ore · lezioni L26–L45, L55–L56, L65 · file proposto: `F7_contrappunto_guasti.pkt`*

**Obiettivo.** Trovare e correggere otto guasti in una rete già configurata, partendo da ciò che dicono le persone e non dalla configurazione.

**Scenario.** La Scuola di musica Contrappunto ha due ali di aule nello stesso edificio e un auditorium dall'altra parte della strada. Chi ha configurato la rete ha lasciato il piano degli indirizzi, giusto, e una configurazione che contiene **otto errori**, tutti di configurazione: cavi, porte e apparati sono sani. Lunedì mattina la segretaria ti gira i messaggi.

<a id="t-f07-01"></a>
**Tabella F.16 · T-F07-01** · collegamenti

| Da | Porta | A | Porta |
| --- | --- | --- | --- |
| R-MUSICA | G0/0/0 | PROVIDER | G0/0/0 |
| R-MUSICA | G0/0/1 | SW-AULE1 | Fa0/24 |
| R-MUSICA | G0/0/2 | R-SALA | G0/0/0 |
| SW-AULE1 | Gi0/1 | SW-AULE2 | Gi0/1 |
| SW-AULE1 | Gi0/2 | SW-AULE2 | Gi0/2 |
| PC-SALA | Fa0 | R-SALA | G0/0/1 |
| PC-ALLIEVO1 | Fa0 | SW-AULE1 | Fa0/1 |
| PC-DOCENTE1 | Fa0 | SW-AULE1 | Fa0/11 |
| SRV-SPARTITI | Fa0 | SW-AULE1 | Fa0/12 |
| PC-ALLIEVO2 | Fa0 | SW-AULE2 | Fa0/1 |
| PC-DOCENTE2 | Fa0 | SW-AULE2 | Fa0/11 |
| SRV-ESTERNO | Fa0 | PROVIDER | G0/0/1 |

La G0/0/2 di R-MUSICA vuole il modulo GLC-T.

<a id="f-f07-01"></a>
**Figura F.7**

![R-MUSICA collegato al provider, a R-SALA e allo switch SW-AULE1. Due cavi uniscono SW-AULE1 e SW-AULE2. Ogni switch ha un PC allievo nella VLAN 710 e un PC docente nella 720; il server SRV-SPARTITI è nella VLAN 720.](../figure/F/F-F07-01.svg)

La rete della scuola come dovrebbe essere. Gli otto guasti non sono segnati: li segni tu.

<a id="t-f07-02"></a>
**Tabella F.17 · T-F07-02** · il piano, **giusto**

| Dispositivo | Interfaccia | VLAN | Indirizzo | Gateway |
| --- | --- | --- | --- | --- |
| R-MUSICA | G0/0/1.710 | 710 ALLIEVI | `10.77.10.1/24` | — |
| R-MUSICA | G0/0/1.720 | 720 DOCENTI | `10.77.20.1/25` | — |
| R-MUSICA | G0/0/1.790 | 790 GESTIONE | `10.77.90.1/28` | — |
| R-MUSICA | G0/0/2 | — | `10.77.255.1/30` | — |
| R-MUSICA | G0/0/0 | — | `198.51.100.42/30` | — |
| R-SALA | G0/0/0 | — | `10.77.255.2/30` | — |
| R-SALA | G0/0/1 | — | `10.77.50.1/26` | — |
| SW-AULE1 | Vlan790 | 790 GESTIONE | `10.77.90.2/28` | `10.77.90.1` |
| SW-AULE2 | Vlan790 | 790 GESTIONE | `10.77.90.3/28` | `10.77.90.1` |
| SRV-SPARTITI | Fa0 | 720 DOCENTI | `10.77.20.10/25` | `10.77.20.1` |
| PC-SALA | Fa0 | — | `10.77.50.10/26` | `10.77.50.1` |
| PC-ALLIEVO1 | Fa0 | 710 ALLIEVI | DHCP | DHCP |
| PC-ALLIEVO2 | Fa0 | 710 ALLIEVI | DHCP | DHCP |
| PC-DOCENTE1 | Fa0 | 720 DOCENTI | DHCP | DHCP |
| PC-DOCENTE2 | Fa0 | 720 DOCENTI | DHCP | DHCP |
| PROVIDER | G0/0/0 | — | `198.51.100.41/30` | — |
| PROVIDER | G0/0/1 | — | `203.0.113.89/29` | — |
| SRV-ESTERNO | Fa0 | — | `203.0.113.90/29` | `203.0.113.89` |

**Come dovrebbe funzionare.** Porte Fa0/1–10 agli allievi e Fa0/11–20 ai docenti, su tutti e due gli switch. Fra gli switch un EtherChannel LACP con due cavi. Tutti navigano con il PAT di R-MUSICA. L'auditorium è collegato con OSPF in area 0 e riceve da lì anche la default. Gli allievi, della rete dei docenti, vedono solo la pagina web di SRV-SPARTITI.

### La configurazione, con i guasti dentro

Incollala così com'è, un apparato alla volta. PC-SALA e i due server hanno gli indirizzi fissi della tabella F.17, i quattro PC delle aule sono in DHCP. SRV-SPARTITI e SRV-ESTERNO hanno il servizio HTTP acceso.

```
hostname PROVIDER
!
interface GigabitEthernet0/0/0
 ip address 198.51.100.41 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/0/1
 ip address 203.0.113.89 255.255.255.248
 no shutdown
```

```
hostname R-MUSICA
!
ip dhcp excluded-address 10.77.10.1 10.77.10.29
ip dhcp excluded-address 10.77.20.1 10.77.20.69
!
ip dhcp pool ALLIEVI
 network 10.77.10.0 255.255.255.0
 default-router 10.77.10.254
!
ip dhcp pool DOCENTI
 network 10.77.20.0 255.255.255.128
 default-router 10.77.20.1
!
interface GigabitEthernet0/0/0
 description verso PROVIDER
 ip address 198.51.100.42 255.255.255.252
 ip nat outside
 no shutdown
!
interface GigabitEthernet0/0/1
 description TRUNK verso SW-AULE1 Fa0/24
 no shutdown
!
interface GigabitEthernet0/0/1.710
 encapsulation dot1Q 710
 ip address 10.77.10.1 255.255.255.0
 ip nat inside
 ip access-group ALLIEVI-IN in
!
interface GigabitEthernet0/0/1.720
 encapsulation dot1Q 720
 ip address 10.77.20.1 255.255.255.128
 ip nat inside
!
interface GigabitEthernet0/0/1.790
 encapsulation dot1Q 790
 ip address 10.77.90.1 255.255.255.240
!
interface GigabitEthernet0/0/2
 description verso R-SALA G0/0/0
 ip address 10.77.255.1 255.255.255.252
 ip nat inside
 no shutdown
!
router ospf 1
 router-id 10.77.255.101
 passive-interface GigabitEthernet0/0/1.710
 passive-interface GigabitEthernet0/0/1.720
 passive-interface GigabitEthernet0/0/1.790
 network 10.77.10.0 0.0.0.255 area 0
 network 10.77.20.0 0.0.0.127 area 0
 network 10.77.90.0 0.0.0.15 area 0
 network 10.77.255.0 0.0.0.3 area 0
!
ip route 0.0.0.0 0.0.0.0 198.51.100.41
!
access-list 1 permit 10.77.10.0 0.0.0.255
access-list 1 permit 10.77.20.0 0.0.0.63
access-list 1 permit 10.77.50.0 0.0.0.63
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
!
ip access-list extended ALLIEVI-IN
 10 deny ip 10.77.10.0 0.0.0.255 10.77.20.0 0.0.0.127
 20 permit tcp 10.77.10.0 0.0.0.255 host 10.77.20.10 eq www
 30 permit ip any any
```

```
hostname R-SALA
!
interface GigabitEthernet0/0/0
 description verso R-MUSICA G0/0/2
 ip address 10.77.255.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/0/1
 description LAN auditorium
 ip address 10.77.50.1 255.255.255.192
 no shutdown
!
router ospf 1
 router-id 10.77.255.102
 passive-interface GigabitEthernet0/0/1
 network 10.77.50.0 0.0.0.63 area 0
 network 10.77.255.0 0.0.0.3 area 1
```

```
hostname SW-AULE1
!
spanning-tree mode rapid-pvst
spanning-tree vlan 710,720,790,900 priority 24576
!
vlan 710
 name ALLIEVI
vlan 720
 name DOCENTI
vlan 790
 name GESTIONE
vlan 900
 name NATIVA
!
interface Port-channel1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,790,900
 switchport mode trunk
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 710
 spanning-tree portfast
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 720
 spanning-tree portfast
!
interface FastEthernet0/24
 description TRUNK verso R-MUSICA G0/0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,790,900
 switchport mode trunk
!
interface GigabitEthernet0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,790,900
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet0/2
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,790,900
 switchport mode trunk
 channel-group 1 mode active
!
interface Vlan790
 ip address 10.77.90.2 255.255.255.240
 no shutdown
!
ip default-gateway 10.77.90.1
```

```
hostname SW-AULE2
!
spanning-tree mode rapid-pvst
!
vlan 710
 name ALLIEVI
vlan 720
 name DOCENTI
vlan 790
 name GESTIONE
vlan 900
 name NATIVA
!
interface Port-channel1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,900
 switchport mode trunk
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 710
 spanning-tree portfast
!
interface FastEthernet0/11
 switchport mode access
 switchport access vlan 702
 spanning-tree portfast
!
interface range FastEthernet0/12 - 20
 switchport mode access
 switchport access vlan 720
 spanning-tree portfast
!
interface GigabitEthernet0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,900
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet0/2
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,900
 switchport mode trunk
 channel-group 1 mode active
 shutdown
!
interface Vlan790
 ip address 10.77.90.3 255.255.255.240
 no shutdown
!
ip default-gateway 10.77.90.1
```

### Le segnalazioni

1. *Un'insegnante dell'ala 2 (PC-DOCENTE2):* «Il mio computer dice che non ha la rete. Quello dell'allievo, nella stanza accanto, almeno un indirizzo ce l'ha.»
2. *Il bidello:* «Sabato, per pulire, ho staccato il primo dei due cavi fra gli armadi. Mi avevano detto che bastava l'altro, e invece l'ala 2 si è fermata.»
3. *Chi cura gli switch:* «Dal router raggiungo `10.77.90.2`, ma `10.77.90.3` non risponde.»
4. *Gli allievi di tutte e due le ali:* «Siamo collegati, ci vediamo fra noi, ma non si apre niente.»
5. *Un docente (PC-DOCENTE1):* «Apro gli spartiti dal server, ma Internet no.»
6. *L'auditorium (PC-SALA):* «Siamo isolati: non raggiungiamo la scuola e non va Internet.»

Sei segnalazioni, otto guasti: due si nascondono dietro altri, e li vedrai solo dopo aver corretto i primi.

### Consegne

Per ogni guasto scrivi una riga: **sintomo, ipotesi, comando che la conferma, correzione, verifica**. Correggi una cosa alla volta e, dopo ogni correzione, ripeti la prova che falliva. Non partire da `show running-config`: comincia dagli `show` del livello che sospetti ([65.4](../lezioni/L65_troubleshooting.md#l65_4)).

### Verifiche

Quando hai finito, tutte queste prove riescono, tranne l'ultima:

| N. | Da | Verso | Esito atteso |
| --- | --- | --- | --- |
| 1 | PC-DOCENTE2 | *IP Configuration*, DHCP | un indirizzo da `10.77.20.70` in su |
| 2 | R-MUSICA | `ping 10.77.90.3` | risponde |
| 3 | PC-ALLIEVO1 | `http://203.0.113.90` | si apre |
| 4 | PC-ALLIEVO2 | `http://10.77.20.10` | si apre |
| 5 | PC-DOCENTE1 | `http://203.0.113.90` | si apre |
| 6 | PC-SALA | `http://10.77.20.10` | si apre |
| 7 | PC-SALA | `http://203.0.113.90` | si apre |
| 8 | PC-ALLIEVO1 | `ping 10.77.20.10` | **bloccato**, ed è giusto |

E il canale fra gli switch ha due porte `(P)`:

```
SW-AULE2# show etherchannel summary
…
1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(P)
```

<details>
<summary>Aiuto: da dove cominciare per ogni segnalazione</summary>

| Segnalazione | Primo comando |
| --- | --- |
| 1 | `show vlan brief` su SW-AULE2 |
| 2 | `show etherchannel summary`, poi `show ip interface brief`, su tutti e due gli switch |
| 3 | `show ip interface brief` su SW-AULE2, poi `show interfaces trunk` |
| 4 | `ipconfig` sul PC, e confronto con il piano |
| 5 | `show ip nat translations` su R-MUSICA mentre il docente prova |
| 6 | `show ip ospf neighbor` su R-SALA |

</details>

<details>
<summary>Soluzione, guasto per guasto</summary>

**Guasto 1 · la VLAN con le cifre scambiate** (segnalazione 1)

- **Sintomo:** PC-DOCENTE2 ha un indirizzo `169.254.x.x`.
- **Lo rivela** `show vlan brief` su SW-AULE2. La VLAN 720 non ha la Fa0/11, che sta in una VLAN 702 che nessuno ha voluto:

  ```
  702  VLAN0702                         active    Fa0/11
  720  DOCENTI                          active    Fa0/12, Fa0/13, Fa0/14, Fa0/15
                                                  Fa0/16, Fa0/17, Fa0/18, Fa0/19
                                                  Fa0/20
  ```

- **Correzione:**

  ```
  ! su SW-AULE2
  interface FastEthernet0/11
   switchport access vlan 720
  no vlan 702
  ```

- **Rileggi** [27.5](../lezioni/L27_vlan.md#l27_5).

**Guasto 2 · la porta dimenticata spenta** (segnalazione 2)

- **Sintomo:** il collegamento «doppio» lavora con un cavo solo, il primo; tolto quello, l'ala 2 è isolata.
- **Lo rivela** `show etherchannel summary`, uguale sui due switch:

  ```
  1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(D)
  ```

  La `D` vuol dire giù: il canale vive con un membro solo, e finché quello regge nessuno se ne accorge. Per sapere **da che parte** sta l'errore, confronta `show ip interface brief`: su SW-AULE1 la Gi0/2 è `down` (non sente nessuno dall'altra parte), su SW-AULE2 è `administratively down`, cioè spenta con `shutdown`.
- **Correzione:**

  ```
  ! su SW-AULE2
  interface GigabitEthernet0/2
   no shutdown
  ```

- **Verifica:** due `(P)` nel canale. Poi stacca il primo cavo: l'ala 2 continua a lavorare. Rimettilo.
- **Rileggi** [26.3](../lezioni/L26_interfacce.md#l26_3) e [32.5](../lezioni/L32_etherchannel.md#l32_5).

**Guasto 3 · la VLAN di gestione che non passa** (segnalazione 3)

- **Sintomo:** SW-AULE2 funziona, ma non si raggiunge.
- **Lo rivelano** `show ip interface brief` su SW-AULE2, dove `Vlan790` è `up` ma con protocollo `down`, e `show interfaces trunk`: la 790 manca fra le ammesse di Po1. Nessuna interfaccia trasporta la VLAN 790, quindi la SVI resta giù. Su SW-AULE1, invece, la 790 è ammessa: guardando da un lato solo non te ne accorgi.
- **Correzione**, sul canale, non sui singoli membri:

  ```
  ! su SW-AULE2
  interface Port-channel1
   switchport trunk allowed vlan add 790
  ```

  Controlla con `show running-config` che la modifica sia arrivata anche alle due Gi; se no, ripetila lì, altrimenti i membri non sono più gemelli del canale.
- **Rileggi** [28.7](../lezioni/L28_trunk.md#l28_7) e [36.7](../lezioni/L36_inter_vlan.md#l36_7).

**Guasto 4 · un gateway che non esiste** (segnalazione 4)

- **Sintomo:** gli allievi hanno un indirizzo giusto e si vedono fra loro, ma non escono dalla loro rete.
- **Lo rivela** `ipconfig` su PC-ALLIEVO1: `Default Gateway: 10.77.10.254`. Il piano dice `.1`. Il gateway sbagliato arriva dal pool DHCP.
- **Correzione:**

  ```
  ! su R-MUSICA
  ip dhcp pool ALLIEVI
   default-router 10.77.10.1
  ```

  Poi i PC devono chiedere di nuovo l'indirizzo: hanno ancora in mano i parametri vecchi. Se `show running-config` mostra due gateway, togli il vecchio con `no default-router 10.77.10.254` e riscrivi quello giusto.
- **Rileggi** [43.6](../lezioni/L43_dhcpv4.md#l43_6).

**Guasto 5 · la regola mai raggiunta** (nascosto dietro il 4)

- **Sintomo:** ora gli allievi navigano, ma `http://10.77.20.10` non si apre.
- **Lo rivela** `show access-lists ALLIEVI-IN`: i contatori della riga 10 crescono a ogni tentativo, quelli della 20 restano a zero. Il divieto verso tutta la rete dei docenti sta **prima** del permesso per il server.
- **Correzione:**

  ```
  ! su R-MUSICA
  ip access-list extended ALLIEVI-IN
   no 20
   5 permit tcp 10.77.10.0 0.0.0.255 host 10.77.20.10 eq www
  ```

- **Rileggi** [55.2](../lezioni/L55_acl_standard.md#l55_2) e [56.6](../lezioni/L56_acl_estese.md#l56_6).

**Guasto 6 · mezza rete senza NAT** (segnalazione 5)

- **Sintomo:** i PC dei docenti aprono gli spartiti dal server interno, ma non navigano su Internet. Prova dal browser di SRV-SPARTITI (`.10`), nella stessa rete: lui esce. È l'indizio.
- **Lo rivela** `show ip nat translations`: mentre PC-DOCENTE1 (`10.77.20.70` o seguenti) prova, non compare nessuna riga per lui. `show access-lists 1` mostra `permit 10.77.20.0, wildcard bits 0.0.0.63`, che arriva a `.63`. La rete è una /25: la wildcard giusta è `0.0.0.127`.
- **Correzione:**

  ```
  ! su R-MUSICA
  ip access-list standard 1
   no 20
   20 permit 10.77.20.0 0.0.0.127
  ```

  Se la tua versione non accetta la modifica per riga, cancella l'ACL 1 e riscrivi le tre righe.
- **Rileggi** [45.8](../lezioni/L45_nat.md#l45_8) e [55.3](../lezioni/L55_acl_standard.md#l55_3).

**Guasto 7 · due aree sullo stesso cavo** (segnalazione 6)

- **Sintomo:** l'auditorium è isolato, ma da R-SALA `ping 10.77.255.1` risponde: il cavo e gli indirizzi sono giusti.
- **Lo rivela** `show ip ospf neighbor`, vuoto, e poi `show ip ospf interface G0/0/0` su R-SALA: `Area 1`. Su R-MUSICA la G0/0/2 è in area 0. Gli Hello vengono scartati.
- **Correzione:**

  ```
  ! su R-SALA
  router ospf 1
   no network 10.77.255.0 0.0.0.3 area 1
   network 10.77.255.0 0.0.0.3 area 0
  ```

- **Rileggi** [40.6](../lezioni/L40_ospf_reti.md#l40_6).

**Guasto 8 · la default mai annunciata** (nascosto dietro il 7)

- **Sintomo:** l'auditorium ora apre gli spartiti, ma non Internet.
- **Lo rivela** `show ip route` su R-SALA: ci sono le route `O` della scuola, ma `Gateway of last resort is not set` e nessuna `O*E2`. R-MUSICA la default ce l'ha, ma non la racconta.
- **Correzione:**

  ```
  ! su R-MUSICA
  router ospf 1
   default-information originate
  ```

- **Verifica:**

  ```
  R-SALA# show ip route ospf
  …
  Gateway of last resort is 10.77.255.1 to network 0.0.0.0

  O*E2  0.0.0.0/0 [110/1] via 10.77.255.1, 00:00:21, GigabitEthernet0/0/0
        10.0.0.0/8 is variably subnetted, 7 subnets, 6 masks
  O        10.77.10.0/24 [110/2] via 10.77.255.1, 00:04:02, GigabitEthernet0/0/0
  O        10.77.20.0/25 [110/2] via 10.77.255.1, 00:04:02, GigabitEthernet0/0/0
  O        10.77.90.0/28 [110/2] via 10.77.255.1, 00:04:02, GigabitEthernet0/0/0
  ```

- **Rileggi** [39.7](../lezioni/L39_ospf.md#l39_7).

**In Packet Tracer.** Il guasto 1 crea la VLAN 702 da solo, con un messaggio. Se incolli la configurazione di SW-AULE2 prima di quella di SW-AULE1, aspetta un minuto prima di guardare il canale.

</details>

### Errori tipici di chi cerca i guasti

| Errore | Perché costa tempo | Rileggi |
| --- | --- | --- |
| Correggere due cose insieme | non sai quale delle due ha funzionato | [65.2](../lezioni/L65_troubleshooting.md#l65_2) |
| Fermarsi alla prima correzione | due guasti si nascondono dietro altri: la prova va rifatta dopo ogni correzione | [65.2](../lezioni/L65_troubleshooting.md#l65_2) |
| Leggere la configurazione dall'inizio alla fine | su cinque apparati, il comando giusto è più rapido | [65.3](../lezioni/L65_troubleshooting.md#l65_3) |
| Guardare un lato solo di un collegamento | trunk, canali e OSPF si fanno in due | [65.4](../lezioni/L65_troubleshooting.md#l65_4) |

---

<a id="f_8"></a>

## F.8 Acquario Punta Grecale: la prova finale

*Senza aiuti · ●●●●● · 3–4 ore, anche in due sedute · lezioni L17, L24–L45, L55–L58, L67 · file proposto: `F8_grecale.pkt`*

**Obiettivo.** Progettare, configurare e collaudare da solo una rete di due sedi. Qui non ci sono indizi: trovi i requisiti, la griglia dei punti e, alla fine, **una** soluzione possibile.

**Scenario.** L'Acquario Punta Grecale ha la sede con le vasche e i laboratori, e una biglietteria al porto con una sala per il pubblico. Le due sedi sono unite da un collegamento Gigabit. Internet arriva in sede. Un server mostra le immagini in diretta delle vasche: le guardano i visitatori nella sala e chiunque da Internet.

<a id="t-f08-01"></a>
**Tabella F.18 · T-F08-01** · collegamenti

| Da | Porta | A | Porta |
| --- | --- | --- | --- |
| R-ACQUARIO | G0/0/0 | PROVIDER | G0/0/0 |
| R-ACQUARIO | G0/0/1 | SW-VASCHE1 | Fa0/24 |
| R-ACQUARIO | G0/0/2 | R-PORTO | G0/0/0 |
| SW-VASCHE1 | Gi0/1 | SW-VASCHE2 | Gi0/1 |
| SW-VASCHE1 | Gi0/2 | SW-VASCHE2 | Gi0/2 |
| R-PORTO | G0/0/1 | SW-PORTO | Gi0/1 |
| PC-RICERCA1 | Fa0 | SW-VASCHE1 | Fa0/1 |
| PC-GESTIONE | Fa0 | SW-VASCHE1 | Fa0/21 |
| PC-RICERCA2 | Fa0 | SW-VASCHE2 | Fa0/1 |
| SRV-IMMAGINI | Fa0 | SW-VASCHE2 | Fa0/11 |
| PC-PUBBLICO | Fa0 | SW-PORTO | Fa0/1 |
| PC-BIGLIETTI | Fa0 | SW-PORTO | Fa0/11 |
| SRV-ESTERNO | Fa0 | PROVIDER | G0/0/1 |

La G0/0/2 di R-ACQUARIO vuole il modulo GLC-T.

<a id="f-f08-01"></a>
**Figura F.8**

![Due sedi collegate fra loro. In sede un router, due switch uniti da due cavi, due PC della ricerca, un PC di gestione e un server; al porto un router, uno switch, un PC per il pubblico e uno per la biglietteria. Il router della sede è collegato al provider.](../figure/F/F-F08-01.svg)

Le due sedi dell'Acquario Punta Grecale. Gli indirizzi li decidi tu.

### Requisiti

**R1 · Indirizzi (12 punti).** Tutto da `172.19.96.0/22`, con maschere di lunghezza variabile, partendo dalla rete più grande e senza buchi. Il gateway è il primo indirizzo di ogni rete e **si aggiunge** ai dispositivi elencati.

| Rete | VLAN | Sede | Dispositivi |
| --- | --- | --- | --- |
| PUBBLICO | 830 | porto | 200 |
| RICERCA | 810 | acquario | 100 |
| VASCHE (sensori e server) | 820 | acquario | 25 |
| GESTIONE | 890 | acquario | 10 |
| BIGLIETTERIA | 840 | porto | 12, compreso lo switch del porto |
| collegamento fra i router | — | — | 2 router |

**R2 · Switch (14 punti).** Fa0/1–10 e Fa0/11–20 alla prima e alla seconda VLAN di ogni sede (acquario: 810 e 820; porto: 830 e 840); in sede Fa0/21 di SW-VASCHE1 nella 890. Trunk con nativa 900 e solo le VLAN che servono. Fra i due switch della sede un EtherChannel LACP. Porte inutilizzate spente, in VLAN 901. Rapid PVST+, SW-VASCHE1 root per tutte le VLAN della sede; PortFast e BPDU Guard sulle porte dei dispositivi finali.

**R3 · Routing fra VLAN e DHCP (14 punti).** Router-on-a-stick nelle due sedi. R-ACQUARIO distribuisce gli indirizzi di **tutte e due** le sedi a RICERCA, PUBBLICO e BIGLIETTERIA. Restano liberi per gli indirizzi fissi i primi 9 indirizzi di RICERCA e PUBBLICO e i primi 5 di BIGLIETTERIA, gateway compreso. SRV-IMMAGINI, PC-GESTIONE e gli switch hanno indirizzi fissi.

**R4 · OSPFv2 (12 punti).** Area 0 fra i due router. R-ACQUARIO è DR del collegamento. Nessun Hello verso le LAN. Il porto riceve la default da OSPF, senza route statiche. La rete del provider non entra in OSPF.

**R5 · IPv6 (10 punti).** Prefisso `2001:db8:5e11::/48`. RICERCA, BIGLIETTERIA e collegamento fra i router in dual stack, con OSPFv3 in area 0. I PC delle due reti si raggiungono in IPv6. Internet in IPv6 non c'è.

**R6 · NAT (12 punti).** Il provider è `198.51.100.65/29`; R-ACQUARIO ha `.66`. RICERCA, PUBBLICO e BIGLIETTERIA navigano con quell'indirizzo. SRV-IMMAGINI si vede da Internet su `http://198.51.100.67`. GESTIONE e i sensori di VASCHE non navigano.

**R7 · Filtri (14 punti).** Il pubblico apre `http://` di SRV-IMMAGINI, al suo indirizzo interno, e va su Internet; nessun'altra destinazione interna. Il DHCP deve continuare a funzionare. SSH su tutti i router e gli switch, solo dalla rete GESTIONE: dalle altre reti è rifiutato sia in IPv4 sia in IPv6.

**R8 · Difese al porto (6 punti).** Su SW-PORTO: DHCP snooping per PUBBLICO e BIGLIETTERIA; sulla porta di PC-BIGLIETTI un solo MAC, imparato e scritto nella configurazione, e in caso di violazione la porta scarta e conta senza spegnersi. Fai questo requisito **per ultimo**, dopo il collaudo di tutto il resto: dello snooping si valuta la **configurazione**, non l'indirizzo ricevuto dai PC.

**R9 · Salvataggio e scheda (6 punti).** Configurazioni salvate; una pagina con il piano degli indirizzi, le porte e i collegamenti.

**Già dato: il provider.** Il server esterno è `203.0.113.70/28`, gateway `203.0.113.65`, con HTTP acceso.

```
hostname PROVIDER
!
interface GigabitEthernet0/0/0
 ip address 198.51.100.65 255.255.255.248
 no shutdown
!
interface GigabitEthernet0/0/1
 ip address 203.0.113.65 255.255.255.240
 no shutdown
```

### Collaudo

Gli esiti non dipendono dagli indirizzi che hai scelto. Una riga della griglia va controllata **prima** di applicare i filtri di R7: che tutte le VLAN si raggiungano. Fai quei ping quando hai finito R4, e segnati l'esito. Le prove da 1 a 11 vanno fatte **prima** di accendere lo snooping di R8; dopo, controllalo con `show ip dhcp snooping` e fai la prova 12. Prima di scambiare i PC, fai un ping da PC-BIGLIETTI: lo switch impara il suo MAC solo quando riceve un frame. Alla fine salva di nuovo tutto.

<a id="t-f08-02"></a>
**Tabella F.19 · T-F08-02** · le prove finali

| N. | Prova | Esito atteso |
| --- | --- | --- |
| 1 | PC-RICERCA1, PC-RICERCA2, PC-PUBBLICO, PC-BIGLIETTI in DHCP | ognuno riceve un indirizzo della propria rete |
| 2 | PC-RICERCA1 → ping a PC-BIGLIETTI, IPv4 e IPv6 | risponde |
| 3 | PC-RICERCA2, PC-PUBBLICO e PC-BIGLIETTI → `http://203.0.113.70` | si apre |
| 4 | SRV-ESTERNO → `http://198.51.100.67` | si apre |
| 5 | PC-PUBBLICO → `http://` di SRV-IMMAGINI, indirizzo interno | si apre |
| 6 | PC-PUBBLICO → ping a SRV-IMMAGINI, a PC-RICERCA1 e a PC-BIGLIETTI | bloccati |
| 7 | PC-GESTIONE → SSH ai due router e ai tre switch | entra |
| 8 | PC-RICERCA1 e PC-BIGLIETTI → SSH agli stessi apparati, e ai due router anche in IPv6 | rifiutato |
| 9 | PC-GESTIONE → `ping 203.0.113.70` | nessuna risposta |
| 10 | si stacca un cavo del canale: PC-RICERCA1 → PC-RICERCA2 | risponde, al più con un ping perso |
| 11 | `show ip ospf neighbor` su R-PORTO | un vicino, `FULL/DR` |
| 12 | si collega un altro PC al posto di PC-BIGLIETTI (alla fine rimetti quello giusto) | non comunica, la porta resta accesa |

### Griglia di autovalutazione

Assegna i punti di una riga **solo** se l'hai verificata, non se «dovrebbe andare».

<a id="t-f08-03"></a>
**Tabella F.20 · T-F08-03** · 100 punti

| Requisito | Che cosa controlli | Punti |
| --- | --- | --- |
| R1 | prefissi giusti per tutte e sei le reti | 6 |
| R1 | nessuna sovrapposizione, nessun buco, gateway al primo indirizzo | 6 |
| R2 | VLAN, porte e trunk con le sole VLAN necessarie | 5 |
| R2 | `Po1(SU)` con due `(P)`; prova 10 superata | 4 |
| R2 | SW-VASCHE1 root; PortFast e BPDU Guard | 3 |
| R2 | porte inutilizzate spente e parcheggiate | 2 |
| R3 | tutte le VLAN si raggiungono (prima delle ACL) | 5 |
| R3 | DHCP in sede, con le esclusioni | 4 |
| R3 | DHCP al porto attraverso il relay | 5 |
| R4 | adiacenza FULL e route `O` dai due lati | 5 |
| R4 | R-ACQUARIO DR, interfacce passive | 3 |
| R4 | `O*E2` su R-PORTO | 4 |
| R5 | indirizzi IPv6 e `ipv6 unicast-routing` | 4 |
| R5 | adiacenza OSPFv3 e prova 2 in IPv6 | 6 |
| R6 | PAT per le tre reti (prova 3), e solo per quelle (prova 9 e `show access-lists`) | 7 |
| R6 | NAT statico, prova 4 | 5 |
| R7 | prove 5 e 6, con il DHCP del pubblico ancora vivo | 9 |
| R7 | SSH solo dalla gestione, su **tutti** gli apparati: prove 7 e 8 | 5 |
| R8 | snooping, dalla configurazione: VLAN 830 e 840, fidata solo la porta verso il router | 3 |
| R8 | port security, prova 12 | 3 |
| R9 | configurazioni salvate (`show startup-config` su ogni apparato) e scheda completa | 6 |
| | **Totale** | **100** |

**Come leggere il punteggio.**

- **85–100:** sai costruire una rete di questa taglia da solo. Rifai solo ciò che hai perso.
- **65–84:** le basi ci sono. Guarda quali requisiti hanno tolto più punti e rifai il laboratorio di quel tema, da F.1 a F.6.
- **sotto 65:** non è una bocciatura, è una mappa. Rileggi le lezioni dei requisiti mancati e riprova fra una settimana, con un file nuovo.

<details>
<summary>Una soluzione possibile · il piano degli indirizzi</summary>

| Rete | Dispositivi + gateway | Prefisso | Rete assegnata | Gateway | Broadcast |
| --- | --- | --- | --- | --- | --- |
| PUBBLICO | 201 | /24 (254 host) | `172.19.96.0/24` | `172.19.96.1` | `172.19.96.255` |
| RICERCA | 101 | /25 (126 host) | `172.19.97.0/25` | `172.19.97.1` | `172.19.97.127` |
| VASCHE | 26 | /27 (30 host) | `172.19.97.128/27` | `172.19.97.129` | `172.19.97.159` |
| BIGLIETTERIA | 13 | /28 (14 host) | `172.19.97.160/28` | `172.19.97.161` | `172.19.97.175` |
| GESTIONE | 11 | /28 (14 host) | `172.19.97.176/28` | `172.19.97.177` | `172.19.97.191` |
| collegamento | 2 | /30 (2 host) | `172.19.97.192/30` | — | `172.19.97.195` |

Resta libero da `172.19.97.196` a `172.19.99.255`. Nel collegamento R-ACQUARIO è `.193`, R-PORTO `.194`. BIGLIETTERIA e GESTIONE hanno lo stesso prefisso: scambiarle è altrettanto giusto.

<a id="t-f08-04"></a>
**Tabella F.21 · T-F08-04** · indirizzi della soluzione

| Dispositivo | Interfaccia | VLAN | Indirizzo | Gateway |
| --- | --- | --- | --- | --- |
| R-ACQUARIO | G0/0/0 | — | `198.51.100.66/29` | — |
| R-ACQUARIO | G0/0/1.810 | 810 RICERCA | `172.19.97.1/25` | — |
| R-ACQUARIO | G0/0/1.820 | 820 VASCHE | `172.19.97.129/27` | — |
| R-ACQUARIO | G0/0/1.890 | 890 GESTIONE | `172.19.97.177/28` | — |
| R-ACQUARIO | G0/0/2 | — | `172.19.97.193/30` | — |
| R-PORTO | G0/0/0 | — | `172.19.97.194/30` | — |
| R-PORTO | G0/0/1.830 | 830 PUBBLICO | `172.19.96.1/24` | — |
| R-PORTO | G0/0/1.840 | 840 BIGLIETTERIA | `172.19.97.161/28` | — |
| SW-VASCHE1 | Vlan890 | 890 GESTIONE | `172.19.97.178/28` | `172.19.97.177` |
| SW-VASCHE2 | Vlan890 | 890 GESTIONE | `172.19.97.179/28` | `172.19.97.177` |
| SW-PORTO | Vlan840 | 840 BIGLIETTERIA | `172.19.97.162/28` | `172.19.97.161` |
| SRV-IMMAGINI | Fa0 | 820 VASCHE | `172.19.97.130/27` | `172.19.97.129` |
| PC-GESTIONE | Fa0 | 890 GESTIONE | `172.19.97.180/28` | `172.19.97.177` |
| PC-RICERCA1 | Fa0 | 810 RICERCA | DHCP | DHCP |
| PC-RICERCA2 | Fa0 | 810 RICERCA | DHCP | DHCP |
| PC-PUBBLICO | Fa0 | 830 PUBBLICO | DHCP | DHCP |
| PC-BIGLIETTI | Fa0 | 840 BIGLIETTERIA | DHCP | DHCP |
| PROVIDER | G0/0/0 | — | `198.51.100.65/29` | — |
| PROVIDER | G0/0/1 | — | `203.0.113.65/28` | — |
| SRV-ESTERNO | Fa0 | — | `203.0.113.70/28` | `203.0.113.65` |

</details>

<details>
<summary>Una soluzione possibile · i router</summary>

```
hostname R-ACQUARIO
!
enable secret Esempio-Enable-1
username tecnico privilege 15 secret Esempio-Tecnico-1
ip domain-name grecale.example
ipv6 unicast-routing
!
ip dhcp excluded-address 172.19.97.1 172.19.97.9
ip dhcp excluded-address 172.19.96.1 172.19.96.9
ip dhcp excluded-address 172.19.97.161 172.19.97.165
!
ip dhcp pool RICERCA
 network 172.19.97.0 255.255.255.128
 default-router 172.19.97.1
!
ip dhcp pool PUBBLICO
 network 172.19.96.0 255.255.255.0
 default-router 172.19.96.1
!
ip dhcp pool BIGLIETTERIA
 network 172.19.97.160 255.255.255.240
 default-router 172.19.97.161
!
interface GigabitEthernet0/0/0
 description verso PROVIDER
 ip address 198.51.100.66 255.255.255.248
 ip nat outside
 no shutdown
!
interface GigabitEthernet0/0/1
 description TRUNK verso SW-VASCHE1 Fa0/24
 no shutdown
!
interface GigabitEthernet0/0/1.810
 encapsulation dot1Q 810
 ip address 172.19.97.1 255.255.255.128
 ip nat inside
 ipv6 address 2001:db8:5e11:810::1/64
 ipv6 ospf 1 area 0
!
interface GigabitEthernet0/0/1.820
 encapsulation dot1Q 820
 ip address 172.19.97.129 255.255.255.224
 ip nat inside
!
interface GigabitEthernet0/0/1.890
 encapsulation dot1Q 890
 ip address 172.19.97.177 255.255.255.240
!
interface GigabitEthernet0/0/2
 description verso R-PORTO G0/0/0
 ip address 172.19.97.193 255.255.255.252
 ip nat inside
 ip ospf priority 200
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:5e11:ff::1/64
 ipv6 ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 172.19.255.1
 passive-interface GigabitEthernet0/0/1.810
 passive-interface GigabitEthernet0/0/1.820
 passive-interface GigabitEthernet0/0/1.890
 network 172.19.97.0 0.0.0.127 area 0
 network 172.19.97.128 0.0.0.31 area 0
 network 172.19.97.176 0.0.0.15 area 0
 network 172.19.97.192 0.0.0.3 area 0
 default-information originate
!
ipv6 router ospf 1
 router-id 172.19.255.1
 passive-interface GigabitEthernet0/0/1.810
!
ip route 0.0.0.0 0.0.0.0 198.51.100.65
!
access-list 1 permit 172.19.97.0 0.0.0.127
access-list 1 permit 172.19.96.0 0.0.0.255
access-list 1 permit 172.19.97.160 0.0.0.15
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
ip nat inside source static 172.19.97.130 198.51.100.67
!
access-list 5 permit 172.19.97.176 0.0.0.15
!
ipv6 access-list VTY-V6
 deny ipv6 any any
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 ipv6 access-class VTY-V6 in
 login local
 transport input ssh
```

```
hostname R-PORTO
!
enable secret Esempio-Enable-1
username tecnico privilege 15 secret Esempio-Tecnico-1
ip domain-name grecale.example
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 description verso R-ACQUARIO G0/0/2
 ip address 172.19.97.194 255.255.255.252
 ipv6 address fe80::2 link-local
 ipv6 address 2001:db8:5e11:ff::2/64
 ipv6 ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/0/1
 description TRUNK verso SW-PORTO Gi0/1
 no shutdown
!
interface GigabitEthernet0/0/1.830
 encapsulation dot1Q 830
 ip address 172.19.96.1 255.255.255.0
 ip helper-address 172.19.97.193
 ip access-group PUBBLICO-IN in
!
interface GigabitEthernet0/0/1.840
 encapsulation dot1Q 840
 ip address 172.19.97.161 255.255.255.240
 ip helper-address 172.19.97.193
 ipv6 address 2001:db8:5e11:840::1/64
 ipv6 ospf 1 area 0
!
router ospf 1
 router-id 172.19.255.2
 passive-interface GigabitEthernet0/0/1.830
 passive-interface GigabitEthernet0/0/1.840
 network 172.19.96.0 0.0.0.255 area 0
 network 172.19.97.160 0.0.0.15 area 0
 network 172.19.97.192 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 172.19.255.2
 passive-interface GigabitEthernet0/0/1.840
!
ip access-list extended PUBBLICO-IN
 10 permit udp any any eq bootps
 20 permit tcp 172.19.96.0 0.0.0.255 host 172.19.97.130 eq www
 30 deny ip 172.19.96.0 0.0.0.255 172.19.96.0 0.0.3.255
 40 permit ip 172.19.96.0 0.0.0.255 any
!
access-list 5 permit 172.19.97.176 0.0.0.15
!
ipv6 access-list VTY-V6
 deny ipv6 any any
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 ipv6 access-class VTY-V6 in
 login local
 transport input ssh
```

</details>

<details>
<summary>Una soluzione possibile · gli switch</summary>

```
hostname SW-VASCHE1
!
enable secret Esempio-Enable-1
username tecnico privilege 15 secret Esempio-Tecnico-1
ip domain-name grecale.example
spanning-tree mode rapid-pvst
spanning-tree vlan 810,820,890,900 priority 24576
!
vlan 810
 name RICERCA
vlan 820
 name VASCHE
vlan 890
 name GESTIONE
vlan 900
 name NATIVA
vlan 901
 name PARCHEGGIO
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 810
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 820
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/21
 switchport mode access
 switchport access vlan 890
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/22 - 23
 switchport mode access
 switchport access vlan 901
 shutdown
!
interface FastEthernet0/24
 description TRUNK verso R-ACQUARIO G0/0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 810,820,890,900
 switchport mode trunk
!
interface range GigabitEthernet0/1 - 2
 description Po1 verso SW-VASCHE2
 switchport trunk native vlan 900
 switchport trunk allowed vlan 810,820,890,900
 switchport mode trunk
 channel-group 1 mode active
!
interface Vlan890
 ip address 172.19.97.178 255.255.255.240
 no shutdown
!
ip default-gateway 172.19.97.177
!
access-list 5 permit 172.19.97.176 0.0.0.15
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 login local
 transport input ssh
```

```
hostname SW-VASCHE2
!
enable secret Esempio-Enable-1
username tecnico privilege 15 secret Esempio-Tecnico-1
ip domain-name grecale.example
spanning-tree mode rapid-pvst
!
vlan 810
 name RICERCA
vlan 820
 name VASCHE
vlan 890
 name GESTIONE
vlan 900
 name NATIVA
vlan 901
 name PARCHEGGIO
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 810
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 820
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/21 - 24
 switchport mode access
 switchport access vlan 901
 shutdown
!
interface range GigabitEthernet0/1 - 2
 description Po1 verso SW-VASCHE1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 810,820,890,900
 switchport mode trunk
 channel-group 1 mode active
!
interface Vlan890
 ip address 172.19.97.179 255.255.255.240
 no shutdown
!
ip default-gateway 172.19.97.177
!
access-list 5 permit 172.19.97.176 0.0.0.15
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 login local
 transport input ssh
```

```
hostname SW-PORTO
!
enable secret Esempio-Enable-1
username tecnico privilege 15 secret Esempio-Tecnico-1
ip domain-name grecale.example
spanning-tree mode rapid-pvst
!
vlan 830
 name PUBBLICO
vlan 840
 name BIGLIETTERIA
vlan 900
 name NATIVA
vlan 901
 name PARCHEGGIO
!
ip dhcp snooping
ip dhcp snooping vlan 830,840
no ip dhcp snooping information option
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 830
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 840
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/11
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
!
interface range FastEthernet0/21 - 24, GigabitEthernet0/2
 switchport mode access
 switchport access vlan 901
 shutdown
!
interface GigabitEthernet0/1
 description TRUNK verso R-PORTO G0/0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 830,840,900
 switchport mode trunk
 ip dhcp snooping trust
!
interface Vlan840
 ip address 172.19.97.162 255.255.255.240
 no shutdown
!
ip default-gateway 172.19.97.161
!
access-list 5 permit 172.19.97.176 0.0.0.15
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 login local
 transport input ssh
```

**Le scelte che contano.**

- **La riga 10 di `PUBBLICO-IN`.** Il Discover va da `0.0.0.0` a `255.255.255.255`: senza una riga apposta cade nel `deny` implicito, perché la riga 40 accetta solo origini `172.19.96.0/24`. Un'ACL in ingresso esamina il pacchetto appena entra dalla porta, prima che il router decida dove mandarlo.
- **La riga 30** copre `172.19.96.0`–`172.19.99.255`, cioè tutto il blocco /22, comprese le reti che aggiungerai. Blocca anche il ping del pubblico al proprio gateway: i requisiti non lo chiedevano.
- **SSH e IPv6.** `access-class 5` controlla solo IPv4. RICERCA e BIGLIETTERIA hanno anche IPv6, e senza `ipv6 access-class` potrebbero aprire una sessione verso gli indirizzi IPv6 dei router. GESTIONE non ha IPv6, quindi la lista `VTY-V6` nega tutto. Gli switch non hanno indirizzi IPv6: lì non serve.
- **I PC in IPv6.** Su PC-RICERCA1, PC-RICERCA2 e PC-BIGLIETTI metti la configurazione IPv6 su *Automatic*: prefisso e gateway arrivano dagli annunci del router (SLAAC), senza un server.
- **Il DR.** La priorità 200 vale per l'elezione successiva: se R-PORTO era già DR, esegui `clear ip ospf process` su R-PORTO.
- **La porta fidata** di SW-PORTO è la Gi0/1: le offerte del server arrivano dal router, non da un PC.
- **VASCHE e NAT.** SRV-IMMAGINI ha la traduzione statica, quindi può anche uscire; i sensori no, perché l'ACL 1 non li elenca. `ip nat inside` sulla `.820` serve comunque, per il server.
- **PC-GESTIONE e la prova 9.** I suoi pacchetti escono **senza** traduzione e il provider non sa a chi rispondere. È il comportamento chiesto, ma non è un filtro: per bloccare davvero l'uscita servirebbe un'ACL.
- **IPv6 al porto.** L'ACL del pubblico è solo IPv4, ma la VLAN 830 non ha indirizzi IPv6 globali: il requisito R5 non la comprende.

**In Packet Tracer** `ipv6 access-class` è accettato, ma non è certo che il simulatore blocchi davvero la sessione. Se nella prova 8 la parte IPv6 entra lo stesso e la tua riga è giusta, assegnati i punti e segna «da provare in CML». `violation restrict` è fra i comandi documentati. Il DHCP snooping è accettato, ma con due VLAN e un relay a monte il simulatore può lasciare i PC senza indirizzo anche se la configurazione è giusta. In quel caso confronta le righe di SW-PORTO con quelle qui sopra. Se coincidono, i 3 punti sono tuoi: scrivi `no ip dhcp snooping`, rinnova gli indirizzi e salva così, annotandolo nella scheda. Le altre righe della griglia non cambiano, perché le hai già verificate.

</details>

### Dove rileggere

| Se hai perso punti in | Rileggi |
| --- | --- |
| R1 | [17.2](../lezioni/L17_subnetting_3.md#l17_2), [17.3](../lezioni/L17_subnetting_3.md#l17_3) |
| R2 | [28.5](../lezioni/L28_trunk.md#l28_5), [31.5](../lezioni/L31_rapid_pvst.md#l31_5), [32.5](../lezioni/L32_etherchannel.md#l32_5) |
| R3 | [36.3](../lezioni/L36_inter_vlan.md#l36_3), [43.7](../lezioni/L43_dhcpv4.md#l43_7) |
| R4 | [39.7](../lezioni/L39_ospf.md#l39_7), [40.4](../lezioni/L40_ospf_reti.md#l40_4) |
| R5 | [41.3](../lezioni/L41_ospfv3.md#l41_3), [41.7](../lezioni/L41_ospfv3.md#l41_7) |
| R6 | [45.5](../lezioni/L45_nat.md#l45_5), [45.7](../lezioni/L45_nat.md#l45_7) |
| R7 | [56.5](../lezioni/L56_acl_estese.md#l56_5), [56.7](../lezioni/L56_acl_estese.md#l56_7), [56.8](../lezioni/L56_acl_estese.md#l56_8), [55.8](../lezioni/L55_acl_standard.md#l55_8) |
| R8 | [58.3](../lezioni/L58_snooping_dai.md#l58_3), [57.4](../lezioni/L57_port_security.md#l57_4), [57.6](../lezioni/L57_port_security.md#l57_6) |
| R9 | [67.3](../lezioni/L67_documentazione.md#l67_3), [67.4](../lezioni/L67_documentazione.md#l67_4) |

**E dopo?** Prendi uno di questi file, fallo rompere da un amico in tre punti e trova i guasti a tempo. È l'allenamento più vicino al lavoro vero, e la rete la conosci già.

---

[← Appendice E · Dal sintomo alla causa](E_sintomi.md) · [Indice](../README.md#indice)
