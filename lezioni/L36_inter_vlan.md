<a id="L36"></a>
# Lezione 36 · Routing fra VLAN

*Parte V · Trovare la strada*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratorio compreso. La pausa naturale è dopo il paragrafo 36.4. |
| **Ti serve** | Packet Tracer, il file `L35_primo_router.pkt` salvato nella lezione precedente, il quaderno. |
| **Prima di questa lezione** | [L27 VLAN](L27_vlan.md#L27_2) (porte di accesso, una VLAN = una rete), [L28 Trunk 802.1Q](L28_trunk.md#L28_3) (tag, VLAN nativa, VLAN ammesse), [L34 Come decide un router](L34_router_decide.md) e [L35 Primo router](L35_primo_router.md) (interfacce L3, route connesse). |
| **Esame CCNA v2.0** | 2.1.a (interfacce L3, comprese le sottointerfacce) e 2.1.d (SVI): configurare e verificare il routing fra VLAN con *router-on-a-stick* e con uno switch di livello 3, e riconoscere gli errori tipici. |

**Alla fine di questa lezione saprai:**

1. spiegare perché due VLAN diverse hanno bisogno di un router per parlarsi;
2. configurare il **router-on-a-stick**: sottointerfacce con `encapsulation dot1Q`, la VLAN nativa, il trunk sullo switch;
3. configurare uno **switch di livello 3** con le **SVI**, `ip routing` e una **porta routed** (`no switchport`);
4. scegliere fra le due soluzioni e motivare la scelta;
5. diagnosticare i tre errori più comuni: VLAN non ammessa nel trunk, sottointerfaccia con la VLAN sbagliata, SVI giù perché la VLAN non ha porte attive.

---

<a id="L36_1"></a>
## 36.1 Il problema di oggi: ufficio e magazzino devono parlarsi

Sul banco di prova le VLAN funzionano da settimane: ufficio, magazzino e officina sono separati, come voleva Marta (L27). Poi arriva Giorgio, con una domanda pratica.

> «Le etichette per gli scaffali le stampa l'etichettatrice del magazzino, ma i dati li prende dal gestionale, che sta in ufficio. Se li mettete in due VLAN diverse, l'etichettatrice smette di funzionare?»

Il tecnico annuisce.

> «Con le sole VLAN, sì. Sono due reti diverse, e fra reti diverse serve un router. Ma `R1-OFFICINA` ha una sola porta verso lo switch, e le VLAN sono sette.»

Sul banco c'è ancora il computer di prova di L35, che fa la parte del server del gestionale (`192.168.10.170`, VLAN 10). Il tecnico ha riaperto la Fa0/11 di `SW1-UFFICIO`, una delle porte di prova di L27, e ci ha collegato un PC con l'indirizzo che avrà l'etichettatrice dopo la migrazione: `192.168.10.201/28`, VLAN 20, gateway `192.168.10.193`. Dal server, `ping 192.168.10.201` fallisce.

<a id="L36_P"></a>
### Prova a indovinare

<a id="P-L36-01"></a>
**Prova a indovinare · P-L36-01** · *previsione*

Fra `R1-OFFICINA` e `SW1-UFFICIO` c'è un solo cavo. Come può il router fare da gateway per tutte e sette le VLAN?

- **A.** Non può: un'interfaccia fisica ha un solo indirizzo, quindi serve un cavo per VLAN.
- **B.** Si danno sette indirizzi alla stessa interfaccia fisica, uno per rete.
- **C.** Si mettono tutte le VLAN come native, così arrivano al router senza tag.
- **D.** Il cavo diventa un trunk e il router crea, sulla stessa porta, un'interfaccia logica per ogni VLAN.

<a id="P-L36-02"></a>
**Prova a indovinare · P-L36-02** · *previsione*

Con la soluzione giusta, un pacchetto va dal server (VLAN 10) al PC del magazzino (VLAN 20). Entrambi sono collegati a `SW1-UFFICIO`. Quante volte il pacchetto attraversa il cavo fra lo switch e il router?

- **A.** Nessuna: sono sullo stesso switch, lo switch lo consegna direttamente.
- **B.** Una: va al router e il router lo consegna.
- **C.** Due: sale al router con il tag 10 e ridiscende con il tag 20.
- **D.** Quattro: andata e ritorno della richiesta ARP, più andata e ritorno del pacchetto.

Le risposte arriveranno nei paragrafi 36.3 e 36.4.

<a id="L36_R"></a>
### Cosa ti serve già sapere

<a id="R-L36-01"></a>
**Controllo lampo · R-L36-01**

Su un trunk 802.1Q, come fa lo switch dall'altra parte a sapere a quale VLAN appartiene un frame? E quale VLAN viaggia senza questa informazione?

<details>
<summary>Riscontro</summary>

Dal **tag** 802.1Q inserito nel frame, che contiene il numero della VLAN. La **VLAN nativa** viaggia **senza tag**: nel piano dell'officina è la 999, che non ha host. Rileggi [28.3](L28_trunk.md#L28_3) e [28.4 in L28](L28_trunk.md#L28_4).

</details>

<a id="R-L36-02"></a>
**Controllo lampo · R-L36-02**

Perché il server in VLAN 10 e il PC in VLAN 20 non si parlano, anche se sono sullo stesso switch?

<details>
<summary>Riscontro</summary>

Perché ogni VLAN è un **dominio di broadcast** separato e, nel piano dell'officina, una **rete IP diversa** (`.160/27` e `.192/28`). Lo switch non inoltra frame da una VLAN all'altra; e per IP la destinazione è remota, quindi va al gateway. Rileggi [27.2 in L27](L27_vlan.md#L27_2) e [13.5 in L13](L13_ipv4.md#L13_5).

</details>

<a id="R-L36-03"></a>
**Controllo lampo · R-L36-03**

Un'interfaccia del router con `192.168.10.193/28` è `up/up`. Quali righe produce nella tabella di routing?

<details>
<summary>Riscontro</summary>

`C 192.168.10.192/28` e `L 192.168.10.193/32`. Rileggi [35.5 in L35](L35_primo_router.md#L35_5).

</details>

---

<a id="L36_2"></a>
## 36.2 Le VLAN sono reti: serve un router

Riepiloghiamo che cosa succede quando il server prova a raggiungere `192.168.10.201`:

1. il server fa la decisione di L13: `.201` non è nella sua rete `.160/27`, quindi la destinazione è **remota** e il pacchetto va al gateway `192.168.10.161`;
2. il gateway deve stare nella **VLAN 10**, perché il server, per raggiungerlo, manda un frame che lo switch consegna solo dentro la VLAN 10;
3. il gateway, ricevuto il pacchetto, deve poterlo consegnare nella **VLAN 20**, dove sta `.201`.

Serve quindi un apparato di livello 3 che abbia **un piede in ogni VLAN**: un indirizzo nella rete di ciascuna. Questo è il **routing fra VLAN** (*inter-VLAN routing*). Ci sono tre modi di farlo.

<a id="F-L36-01"></a>
**Figura 36.1**

![Tre modi per il routing fra VLAN: un router con un cavo separato per ogni VLAN; un router con un solo cavo trunk e una sottointerfaccia logica per ogni VLAN; uno switch di livello 3 con un'interfaccia virtuale per ogni VLAN al suo interno.](../figure/L36/F-L36-01.svg)

Un router con una porta per VLAN, un router con un solo trunk e le sottointerfacce (router-on-a-stick), uno switch di livello 3 con un'interfaccia virtuale per VLAN.

Il primo modo, **una porta del router per ogni VLAN**, funziona ma consuma porte: `R1-OFFICINA` ne ha tre, e le VLAN sono sette. Si usa solo con pochissime VLAN. Restano gli altri due, che sono il cuore della lezione.

---

<a id="L36_3"></a>
## 36.3 Router-on-a-stick

L'idea è nel nome: il router sta «su un bastone», collegato allo switch con **un solo cavo**, che però è un **trunk**. Sul trunk viaggiano i frame di tutte le VLAN, ciascuno con il suo tag (L28). Il router, dalla sua parte, divide l'interfaccia fisica in tante **sottointerfacce** (*subinterfaces*): interfacce **logiche**, una per VLAN, ciascuna con il suo indirizzo.

Ecco la risposta a **P-L36-01**: è la **D**. Un'interfaccia fisica, con le sottointerfacce, diventa tante interfacce logiche, e il trunk porta a ognuna i frame della sua VLAN. Un cavo per VLAN (**A**) è una soluzione possibile, ma non l'unica, e qui le porte non bastano. Le VLAN native (**C**) sono **una** per trunk: per definizione è l'unica senza tag. E sette indirizzi sulla stessa interfaccia fisica (**B**) metterebbero sette reti sullo stesso dominio di broadcast: proprio ciò che le VLAN dovevano evitare.

**Come si scrive.** Una sottointerfaccia si chiama come l'interfaccia fisica più un punto e un numero: `GigabitEthernet0/0/1.10`. Dentro, il comando che conta è:

```
encapsulation dot1Q <numero VLAN>
```

Dice al router: «i frame che arrivano con questo tag sono miei; quelli che mando, li etichetto con questo tag». Il **numero dopo il punto** è solo un nome: per chiarezza si usa lo stesso numero della VLAN, ma ciò che lega la sottointerfaccia alla VLAN è **soltanto** `encapsulation dot1Q`.

<a id="ES-L36-01"></a>
**Esempio svolto · ES-L36-01** · le sottointerfacce di `R1-OFFICINA`

Partiamo dalla configurazione di L35: G0/0/1 ha l'indirizzo dell'ufficio direttamente sulla porta fisica. Prima lo togli, poi crei le sottointerfacce. Qui le prime due; le altre sono uguali, con i valori della tabella che segue.

```
R1-OFFICINA#configure terminal
R1-OFFICINA(config)#interface GigabitEthernet0/0/1
R1-OFFICINA(config-if)#description Trunk verso SW1-UFFICIO Fa0/24
R1-OFFICINA(config-if)#no ip address
R1-OFFICINA(config-if)#no ipv6 address
R1-OFFICINA(config-if)#exit
R1-OFFICINA(config)#interface GigabitEthernet0/0/1.10
R1-OFFICINA(config-subif)#description VLAN 10 UFFICIO
R1-OFFICINA(config-subif)#encapsulation dot1Q 10
R1-OFFICINA(config-subif)#ip address 192.168.10.161 255.255.255.224
R1-OFFICINA(config-subif)#ipv6 address 2001:db8:4f2a:1010::1/64
R1-OFFICINA(config-subif)#ipv6 address fe80::1 link-local
R1-OFFICINA(config-subif)#exit
R1-OFFICINA(config)#interface GigabitEthernet0/0/1.20
R1-OFFICINA(config-subif)#description VLAN 20 MAGAZZINO
R1-OFFICINA(config-subif)#encapsulation dot1Q 20
R1-OFFICINA(config-subif)#ip address 192.168.10.193 255.255.255.240
R1-OFFICINA(config-subif)#ipv6 address 2001:db8:4f2a:1030::1/64
R1-OFFICINA(config-subif)#ipv6 address fe80::1 link-local
R1-OFFICINA(config-subif)#exit
…
R1-OFFICINA(config)#interface GigabitEthernet0/0/1.999
R1-OFFICINA(config-subif)#description VLAN 999 NATIVA, nessun host
R1-OFFICINA(config-subif)#encapsulation dot1Q 999 native
R1-OFFICINA(config-subif)#end
```

Nota il prompt nuovo, `(config-subif)#`. La porta fisica resta accesa (`no shutdown` di L35) e **senza indirizzo**: ora fa solo da «tubo» per le sottointerfacce. Le sottointerfacce non hanno bisogno di `no shutdown`: seguono lo stato della porta fisica.

<a id="T-L36-01"></a>
**Tabella 36.1 · T-L36-01** · le sottointerfacce di `R1-OFFICINA` G0/0/1

| Sottointerfaccia | VLAN | IPv4 (gateway della VLAN) | IPv6 |
| --- | --- | --- | --- |
| `.10` | 10 UFFICIO | `192.168.10.161/27` | `2001:db8:4f2a:1010::1/64` |
| `.20` | 20 MAGAZZINO | `192.168.10.193/28` | `2001:db8:4f2a:1030::1/64` |
| `.30` | 30 OFFICINA | `192.168.10.209/28` | `2001:db8:4f2a:1020::1/64` |
| `.40` | 40 OSPITI | `192.168.10.1/25` | `2001:db8:4f2a:1040::1/64` |
| `.50` | 50 VOCE | `192.168.11.1/26` | `2001:db8:4f2a:1070::1/64` |
| `.60` | 60 TELECAMERE | `192.168.11.65/27` | — |
| `.99` | 99 GESTIONE | `192.168.10.225/28` | `2001:db8:4f2a:1050::1/64` |
| `.999` | 999 NATIVA (`native`) | — | — |

Tutte le sottointerfacce con IPv6 hanno anche `ipv6 address fe80::1 link-local`: lo stesso link-local su collegamenti diversi va bene, perché ogni VLAN è un collegamento a sé. Attento ai prefissi IPv6: nel piano di L19 l'officina è `…:1020::` e il magazzino `…:1030::`, non il contrario. La VLAN 50, nata in L29 dopo quel piano, prende il primo prefisso libero, `…:1070::`. Le telecamere per ora restano solo IPv4.

> **Nel mondo reale · Il banco e la rete vecchia.** La sottointerfaccia `.40` ha `192.168.10.1`, lo stesso indirizzo che oggi ha la scatoletta nella rete vecchia. Sul banco non è un problema, perché il banco è isolato; il giorno della migrazione (L37) la scatoletta lascerà `.1` e passerà a `.246`, sul collegamento di transito.

**La VLAN nativa.** I frame della VLAN nativa arrivano al router **senza tag**. Il router deve sapere a quale sottointerfaccia appartengono: lo dice la parola chiave `native` in `encapsulation dot1Q 999 native`. Nell'officina la nativa è la 999, che non ha host: la sottointerfaccia `.999` non ha indirizzo e serve solo a tenere il router d'accordo con lo switch. In una rete dove la nativa porta host (per esempio la VLAN 1, il valore predefinito), la sottointerfaccia con `native` avrebbe il suo indirizzo come le altre. In alternativa, IOS accetta che l'indirizzo della VLAN nativa stia sulla **porta fisica**: i frame senza tag sono suoi.

**Lo switch.** Dall'altra parte del cavo, la porta Fa0/24 di `SW1-UFFICIO` passa da accesso a trunk, con la nativa e le VLAN ammesse del piano (L28 e, per 50 e 60, L29):

```
SW1-UFFICIO(config)#interface FastEthernet0/24
SW1-UFFICIO(config-if)#description Trunk verso R1-OFFICINA G0/0/1
SW1-UFFICIO(config-if)#switchport mode trunk
SW1-UFFICIO(config-if)#switchport trunk native vlan 999
SW1-UFFICIO(config-if)#switchport trunk allowed vlan 10,20,30,40,50,60,99,999
SW1-UFFICIO(config-if)#switchport nonegotiate
```

Il router non negozia i trunk con DTP: per questo sullo switch si scrive `switchport mode trunk`, che accende il trunk senza aspettare l'altra parte, e `switchport nonegotiate`, che smette di mandare messaggi DTP a chi non li capisce (L28). La porta è già accesa da L35; se fosse ancora nel parcheggio di L29, servirebbe anche `no shutdown`.

> **Errore tipico · L'indirizzo prima dell'incapsulamento.** Se in una sottointerfaccia scrivi `ip address` **prima** di `encapsulation dot1Q`, IOS rifiuta il comando con un messaggio del tipo `% Configuring IP routing on a LAN subinterface is only allowed if that subinterface is already configured as part of an IEEE 802.10, IEEE 802.1Q, or ISL vLAN.` Tradotto: prima dimmi a quale VLAN appartiene, poi dalle un indirizzo. L'ordine di ES-L36-01 è quello giusto.

> **Errore tipico · L'indirizzo rimasto sulla porta fisica.** Se dimentichi `no ip address` su G0/0/1, quando dai a `.10` l'indirizzo `192.168.10.161/27` IOS risponde `% 192.168.10.160 overlaps with GigabitEthernet0/0/1`: è l'errore delle reti sovrapposte di L35. Prima togli, poi sposta.

<a id="Q-L36-01"></a>
**Ferma e prova · Q-L36-01** · *scelta singola*

Un collega configura `interface GigabitEthernet0/0/1.30` con `encapsulation dot1Q 20`. A quale VLAN appartiene la sottointerfaccia?

- **A.** Alla 20, perché conta `encapsulation dot1Q`.
- **B.** Alla 30, perché il numero dopo il punto è 30.
- **C.** A tutte e due: riceve i frame con tag 20 e con tag 30.
- **D.** A nessuna: IOS rifiuta numeri diversi.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: è l'incapsulamento a legare la sottointerfaccia alla VLAN.
- **B.** Il numero dopo il punto è solo un nome; usarlo uguale alla VLAN è una buona abitudine, non una regola.
- **C.** Una sottointerfaccia ha **un** solo `encapsulation dot1Q`.
- **D.** IOS accetta qualunque numero di sottointerfaccia: è proprio per questo che l'errore passa inosservato (36.7).

</details>

---

<a id="L36_4"></a>
## 36.4 Verificare e seguire il pacchetto

**Il router.** Le sottointerfacce compaiono in `show ip interface brief` come interfacce a sé:

```
R1-OFFICINA#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.168.10.245  YES manual up                    up
GigabitEthernet0/0/1   unassigned      YES manual up                    up
GigabitEthernet0/0/1.10 192.168.10.161 YES manual up                    up
GigabitEthernet0/0/1.20 192.168.10.193 YES manual up                    up
GigabitEthernet0/0/1.30 192.168.10.209 YES manual up                    up
GigabitEthernet0/0/1.40 192.168.10.1   YES manual up                    up
GigabitEthernet0/0/1.50 192.168.11.1   YES manual up                    up
GigabitEthernet0/0/1.60 192.168.11.65  YES manual up                    up
GigabitEthernet0/0/1.99 192.168.10.225 YES manual up                    up
GigabitEthernet0/0/1.999 unassigned    YES unset  up                    up
GigabitEthernet0/0/2   unassigned      YES unset  administratively down down
```

La porta fisica è `up/up` e `unassigned`: corretto. (La colonna Method può dire `manual`, `unset` o `NVRAM` a seconda di come e quando è stata configurata: non conta.) E la tabella:

```
R1-OFFICINA#show ip route
…
Gateway of last resort is not set

      192.168.10.0/24 is variably subnetted, 12 subnets, 5 masks
C        192.168.10.0/25 is directly connected, GigabitEthernet0/0/1.40
L        192.168.10.1/32 is directly connected, GigabitEthernet0/0/1.40
C        192.168.10.160/27 is directly connected, GigabitEthernet0/0/1.10
L        192.168.10.161/32 is directly connected, GigabitEthernet0/0/1.10
C        192.168.10.192/28 is directly connected, GigabitEthernet0/0/1.20
L        192.168.10.193/32 is directly connected, GigabitEthernet0/0/1.20
C        192.168.10.208/28 is directly connected, GigabitEthernet0/0/1.30
L        192.168.10.209/32 is directly connected, GigabitEthernet0/0/1.30
C        192.168.10.224/28 is directly connected, GigabitEthernet0/0/1.99
L        192.168.10.225/32 is directly connected, GigabitEthernet0/0/1.99
C        192.168.10.244/30 is directly connected, GigabitEthernet0/0/0
L        192.168.10.245/32 is directly connected, GigabitEthernet0/0/0
      192.168.11.0/24 is variably subnetted, 4 subnets, 3 masks
C        192.168.11.0/26 is directly connected, GigabitEthernet0/0/1.50
L        192.168.11.1/32 is directly connected, GigabitEthernet0/0/1.50
C        192.168.11.64/27 is directly connected, GigabitEthernet0/0/1.60
L        192.168.11.65/32 is directly connected, GigabitEthernet0/0/1.60
```

Ogni VLAN è una rete **collegata**: il router le conosce tutte senza statiche né protocolli, e può passare pacchetti fra qualunque coppia. È la tabella di 34.7 meno la default e la carrozzeria, che arriveranno in L37.

**Lo switch.** Il comando per il trunk è `show interfaces trunk`; con il nome della porta mostra solo quella (se Packet Tracer non accetta la forma con la porta, usa `show interfaces trunk`):

```
SW1-UFFICIO#show interfaces FastEthernet0/24 trunk

Port        Mode             Encapsulation  Status        Native vlan
Fa0/24      on               802.1q         trunking      999

Port        Vlans allowed on trunk
Fa0/24      10,20,30,40,50,60,99,999

Port        Vlans allowed and active in management domain
Fa0/24      10,20,30,40,50,60,99,999

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/24      10,20,30,40,50,60,99,999
```

`Mode on` vuol dire trunk forzato con `switchport mode trunk`; `trunking` che il trunk è attivo; la nativa è 999. Le tre liste dicono: le VLAN **ammesse** dalla configurazione, quelle ammesse **ed esistenti** sullo switch, quelle effettivamente in **inoltro** (STP, L30). Una VLAN che manca nella prima lista non passerà mai.

**Il pacchetto.** Dal server, `tracert 192.168.10.201` ora mostra due righe: `192.168.10.161` (il router) e `192.168.10.201`. Un solo router in mezzo, quindi un solo salto in più. Ma che strada fa, fisicamente?

<a id="T-L36-02"></a>
**Tabella 36.2 · T-L36-02** · dal server (VLAN 10) al PC del magazzino (VLAN 20)

| Tratto | Tag | MAC origine | MAC destinazione | IP origine → destinazione |
| --- | --- | --- | --- | --- |
| server → SW1 (porta di accesso) | nessuno | server | R1 G0/0/1 | `.170` → `.201` |
| SW1 Fa0/24 → R1 G0/0/1 (trunk) | **10** | server | R1 G0/0/1 | `.170` → `.201` |
| R1 G0/0/1 → SW1 Fa0/24 (trunk) | **20** | R1 G0/0/1 | PC del magazzino | `.170` → `.201` |
| SW1 → PC del magazzino (porta di accesso) | nessuno | R1 G0/0/1 | PC del magazzino | `.170` → `.201` |

Ecco la risposta a **P-L36-02**: è la **C**. Il pacchetto **sale** al router sul trunk con il tag 10, entra nella sottointerfaccia `.10`, il router trova la destinazione nella connessa `.192/28` di `.20`, rifà il frame (L34) e lo **rimanda giù** sullo stesso cavo con il tag 20. Lo switch da solo non può consegnarlo (**A**): le VLAN sono separate, ed è proprio per questo che serve il router. Una volta sola (**B**) non basta, perché il router è collegato allo switch dallo stesso cavo per entrambe le VLAN. E le richieste ARP (**D**) non attraversano il router: ciascuna resta nella sua VLAN (il server chiede il MAC del gateway nella VLAN 10, il router chiede quello del PC nella VLAN 20), e comunque non contano come passaggi del pacchetto.

Nota il MAC: di norma tutte le sottointerfacce usano il **MAC della porta fisica**. Lo switch lo impara sulla Fa0/24 sia nella VLAN 10 sia nella VLAN 20: nessun conflitto, perché la tabella MAC è divisa per VLAN.

<a id="F-L36-02"></a>
**Figura 36.2**

![Un pacchetto dal server nella VLAN 10 arriva allo switch, sale al router lungo il trunk con il tag 10, viene instradato dalla sottointerfaccia della VLAN 10 a quella della VLAN 20, ridiscende lungo lo stesso cavo con il tag 20 e lo switch lo consegna al PC del magazzino senza tag.](../figure/L36/F-L36-02.svg)

Router-on-a-stick: il pacchetto sale al router sul trunk con il tag della VLAN di partenza e ridiscende sullo stesso cavo con il tag della VLAN di arrivo.

Da qui il limite del router-on-a-stick: tutto il traffico **fra** VLAN passa due volte sullo stesso cavo e dal router. In laboratorio il cavo va a 100 Mbit/s (la Fa0/24 del 2960); nella storia a 1 Gbit/s. Per un'officina basta e avanza; per una scuola con trecento PC che scambiano file fra VLAN, no.

<a id="CG-L36-01"></a>
**Caso guidato · CG-L36-01** · la stazione di diagnosi

Sul banco aggiungi un PC che fa la parte della stazione di diagnosi, con l'indirizzo che avrà dopo la migrazione (`192.168.10.210/28`, VLAN 30). Completa la catena di controlli.

1. Gateway da configurare sulla stazione: **________** (primo host di `.208/28`).
2. Sottointerfaccia del router che deve esistere: **________**, con `encapsulation dot1Q` **____** e indirizzo **________** **________**.
3. Comando sullo switch che conferma che la VLAN 30 passa sul trunk: **________**; la VLAN 30 deve comparire nella riga **________**.
4. Riga che deve esistere nella tabella del router: **________**.
5. Dal server, `tracert 192.168.10.210` mostra come primo salto **________**.

<details>
<summary>Riscontro</summary>

1. **`192.168.10.209`**.
2. **`GigabitEthernet0/0/1.30`**, con `encapsulation dot1Q` **30** e `ip address` **`192.168.10.209 255.255.255.240`**.
3. **`show interfaces trunk`** (o `show interfaces FastEthernet0/24 trunk`); la VLAN 30 deve comparire almeno in **«Vlans allowed on trunk»**, e per funzionare anche nelle due righe successive.
4. **`C 192.168.10.208/28 is directly connected, GigabitEthernet0/0/1.30`** (con la `L 192.168.10.209/32`).
5. **`192.168.10.161`**: il gateway **del server**, cioè la sottointerfaccia `.10`. Il primo salto lo vedi dalla parte di chi parte.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: che cosa lega una sottointerfaccia a una VLAN? Perché il pacchetto fra due VLAN attraversa il trunk due volte?

---

<a id="L36_5"></a>
## 36.5 Lo switch di livello 3

Il secondo modo toglie il router dal bastone e mette il routing **dentro lo switch**. Uno **switch di livello 3** (*multilayer switch*) è uno switch che sa anche instradare: oltre a confrontare MAC, legge gli IP e ha una tabella di routing.

Per l'esempio lasciamo l'officina, che userà il router-on-a-stick, e andiamo in un'azienda più grande.

**La Tipografia Lanzi** ha tre reparti, ciascuno in una VLAN: UFFICI (VLAN 10, `10.20.10.0/24`), STAMPA (VLAN 20, `10.20.20.0/24`), GRAFICA (VLAN 30, `10.20.30.0/24`). I grafici spostano file da centinaia di megabyte verso i server della stampa, tutto il giorno. Il centro della rete è uno switch L3, `SW-LANZI`; verso Internet c'è un router con un firewall, collegato su un piccolo collegamento `10.20.255.0/30` (switch `.1`, router `.2`).

Gli ingredienti sono tre.

**1. Le SVI.** Una **SVI** (*Switch Virtual Interface*, interfaccia virtuale dello switch) è un'interfaccia **logica** che rappresenta una VLAN dentro lo switch: `interface Vlan10`. Ne hai già usata una per la gestione dello switch (L25): lì serviva allo switch per farsi raggiungere; qui fa da **gateway** per gli host della VLAN.

**2. Il routing acceso.** Su molti switch L3, e sul 3560 di Packet Tracer, il routing IPv4 è **spento** per impostazione predefinita: le SVI hanno un indirizzo, ma lo switch non passa pacchetti dall'una all'altra. Si accende con `ip routing` (e, per IPv6, `ipv6 unicast-routing`). È spento anche su switch recenti, come il Catalyst 9300: controllalo sempre.

**3. Una porta routed verso il router.** Il collegamento verso il router Internet non è in nessuna VLAN: è un collegamento fra due apparati L3, come quelli di L35. Su uno switch L3 una porta fisica diventa un'interfaccia di router con `no switchport`: è una **porta routed** (*routed port*). Non appartiene a nessuna VLAN e non partecipa a STP.

<a id="ES-L36-02"></a>
**Esempio svolto · ES-L36-02** · `SW-LANZI`

```
SW-LANZI(config)#ip routing
SW-LANZI(config)#vlan 10
SW-LANZI(config-vlan)#name UFFICI
SW-LANZI(config-vlan)#exit
SW-LANZI(config)#vlan 20
SW-LANZI(config-vlan)#name STAMPA
SW-LANZI(config-vlan)#exit
SW-LANZI(config)#vlan 30
SW-LANZI(config-vlan)#name GRAFICA
SW-LANZI(config-vlan)#exit
SW-LANZI(config)#interface Vlan10
SW-LANZI(config-if)#ip address 10.20.10.1 255.255.255.0
SW-LANZI(config-if)#no shutdown
SW-LANZI(config-if)#interface Vlan20
SW-LANZI(config-if)#ip address 10.20.20.1 255.255.255.0
SW-LANZI(config-if)#no shutdown
SW-LANZI(config-if)#interface Vlan30
SW-LANZI(config-if)#ip address 10.20.30.1 255.255.255.0
SW-LANZI(config-if)#no shutdown
SW-LANZI(config-if)#interface GigabitEthernet0/1
SW-LANZI(config-if)#description Porta routed verso il router Internet
SW-LANZI(config-if)#no switchport
SW-LANZI(config-if)#ip address 10.20.255.1 255.255.255.252
SW-LANZI(config-if)#no shutdown
SW-LANZI(config-if)#exit
SW-LANZI(config)#ip route 0.0.0.0 0.0.0.0 10.20.255.2
```

Le porte dei PC restano porte di accesso nelle loro VLAN, come in L27. L'ultima riga è una route di default statica verso il router Internet: la sintassi la impari in L37, qui basta sapere che fa nascere `S* 0.0.0.0/0` (L34). Il `no shutdown` sulle SVI è prudente: la `Vlan1` nasce spenta, e su alcune piattaforme anche le altre.

Il risultato:

```
SW-LANZI#show ip route
…
Gateway of last resort is 10.20.255.2 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 10.20.255.2
      10.0.0.0/8 is variably subnetted, 8 subnets, 3 masks
C        10.20.10.0/24 is directly connected, Vlan10
L        10.20.10.1/32 is directly connected, Vlan10
C        10.20.20.0/24 is directly connected, Vlan20
L        10.20.20.1/32 is directly connected, Vlan20
C        10.20.30.0/24 is directly connected, Vlan30
L        10.20.30.1/32 is directly connected, Vlan30
C        10.20.255.0/30 is directly connected, GigabitEthernet0/1
L        10.20.255.1/32 is directly connected, GigabitEthernet0/1
```

Al posto delle sottointerfacce ci sono le `Vlan10`, `Vlan20`, `Vlan30`; il resto è una tabella di routing come quella di un router. E il traffico fra grafica e stampa non esce mai dallo switch: passa da una VLAN all'altra **dentro** l'apparato, in hardware, alla velocità delle porte.

<a id="F-L36-03"></a>
**Figura 36.3**

![Uno switch di livello 3 contiene un router virtuale con un'interfaccia per ogni VLAN, le SVI, collegate ai gruppi di porte della rispettiva VLAN. Una porta fisica configurata come routed collega il router virtuale a un router esterno senza appartenere a nessuna VLAN.](../figure/L36/F-L36-03.svg)

Le SVI sono le porte di un router virtuale dentro lo switch: ogni VLAN ha la sua, e la porta routed esce verso l'esterno senza appartenere a nessuna VLAN.

**Quando una SVI è `up/up`.** Una SVI non ha un cavo suo, quindi il suo stato lo decide lo switch, con una regola (si chiama *autostate*). La SVI è `up/up` solo se:

1. la **VLAN esiste** nel database delle VLAN dello switch (`show vlan brief`);
2. **almeno una porta** di livello 2 in quella VLAN è `up` e in inoltro STP: una porta di accesso della VLAN, oppure un trunk che la ammette;
3. la SVI **non è spenta** con `shutdown`.

Se manca una delle tre, la SVI resta giù, la sua rete sparisce dalla tabella (L35) e gli host di quella VLAN perdono il gateway. È l'errore 3 di 36.7.

<a id="Q-L36-02"></a>
**Ferma e prova · Q-L36-02** · *scelta singola*

Su `SW-LANZI` togli `ip routing` e lasci tutto il resto. Che cosa succede?

- **A.** Le SVI vanno giù.
- **B.** Le VLAN si fondono in un'unica rete.
- **C.** Ogni PC raggiunge ancora il proprio gateway, ma i pacchetti fra VLAN diverse non passano.
- **D.** Lo switch usa automaticamente la porta routed come trunk.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Lo stato delle SVI dipende dalle tre condizioni, non da `ip routing`.
- **B.** Le VLAN restano separate: togliere il routing le isola ancora di più.
- **C.** Giusto: le SVI restano raggiungibili dalla loro VLAN, ma lo switch non instrada. È un errore subdolo, perché il ping al gateway funziona.
- **D.** La porta routed resta tale; e senza routing perde di senso.

</details>

---

<a id="L36_6"></a>
## 36.6 Quale scegliere

<a id="T-L36-03"></a>
**Tabella 36.3 · T-L36-03** · le tre soluzioni a confronto

| | Una porta del router per VLAN | Router-on-a-stick | Switch di livello 3 |
| --- | --- | --- | --- |
| Collegamenti router–switch | uno per VLAN | **uno** (trunk) | nessuno: il routing è dentro lo switch |
| Dove sta il gateway delle VLAN | interfacce fisiche del router | **sottointerfacce** | **SVI** |
| Traffico fra VLAN | passa dal router | passa **due volte** sul trunk e dal router | resta nello switch, in hardware |
| Punto debole | le porte finiscono presto | il trunk e il router sono un collo di bottiglia e un punto unico di guasto | lo switch costa di più; spesso non fa NAT, VPN e firewall |
| Quando | pochissime VLAN, reti vecchie | piccole sedi, poco traffico fra VLAN | reti medie e grandi, molto traffico fra VLAN |

**Per l'officina** il tecnico sceglie il router-on-a-stick. Il traffico fra VLAN è poco (qualche etichetta, i tablet che leggono il gestionale), e `R1-OFFICINA` serve comunque: per Internet, per la carrozzeria, e più avanti per il NAT (L45) e la VPN (L59). Uno switch L3 sarebbe una spesa in più senza un problema da risolvere.

**Per la Tipografia Lanzi** è il contrario: i file pesanti fra grafica e stampa saturerebbero un trunk da 1 Gbit/s attraversato due volte. Lo switch L3 instrada alla velocità delle porte, e il router Internet si occupa solo di ciò che esce.

> **Nel mondo reale · Gli switch L3 sono ovunque.** Nelle reti aziendali di medie dimensioni il centro della rete è quasi sempre uno switch L3, con una SVI per VLAN, e i collegamenti verso altri switch L3 o verso i router sono porte routed, spesso riunite in un EtherChannel di livello 3 (L32). Il router-on-a-stick resta comune nelle piccole sedi e nei laboratori.

> **All'esame.** Aspettati configurazioni da completare o da correggere: il comando mancante è quasi sempre `encapsulation dot1Q`, la parola `native`, `switchport mode trunk` sullo switch, `ip routing` sullo switch L3, o `no switchport` sulla porta verso il router. Ricorda che sulle sottointerfacce l'incapsulamento va **prima** dell'indirizzo.

---

<a id="L36_7"></a>
## 36.7 Tre errori tipici e come trovarli

Il metodo è sempre lo stesso: parti da **chi** non funziona (una VLAN sola? tutte?), poi controlli il percorso: host (indirizzo e gateway) → porta di accesso (VLAN giusta) → trunk (VLAN ammessa) → router (sottointerfaccia o SVI `up/up`, VLAN giusta, indirizzo giusto).

**Errore 1 · La VLAN non ammessa nel trunk.** Sintomo: i dispositivi della VLAN 20 non raggiungono nemmeno il loro gateway `.193`; tutte le altre VLAN funzionano. Sul router `GigabitEthernet0/0/1.20` è `up/up` e la riga `C 192.168.10.192/28` c'è: dal router tutto sembra a posto. Il problema si vede sullo switch:

```
SW1-UFFICIO#show interfaces FastEthernet0/24 trunk

Port        Mode             Encapsulation  Status        Native vlan
Fa0/24      on               802.1q         trunking      999

Port        Vlans allowed on trunk
Fa0/24      10,30,40,50,60,99,999
…
```

Manca la 20. Rimedio: `switchport trunk allowed vlan add 20`.

> **Errore tipico · Dimenticare `add`.** `switchport trunk allowed vlan 20`, **senza** `add`, non aggiunge la 20: **sostituisce** l'elenco con la sola 20, e tutte le altre VLAN smettono di passare. Per modificare un elenco esistente si usano `add` e `remove`.

**Errore 2 · La sottointerfaccia con la VLAN sbagliata.** Sintomo: la stazione di diagnosi (VLAN 30) non raggiunge il gateway `.209`; le altre VLAN funzionano. Lo switch è a posto (la 30 è ammessa), la sottointerfaccia `.30` è `up/up` e ha l'indirizzo giusto. Allora guardi la configurazione:

```
R1-OFFICINA#show running-config interface GigabitEthernet0/0/1.30
…
interface GigabitEthernet0/0/1.30
 description VLAN 30 OFFICINA
 encapsulation dot1Q 3
 ip address 192.168.10.209 255.255.255.240
 …
end
```

Un `0` mancato: `dot1Q 3` invece di `dot1Q 30`. I frame con tag 30 arrivano al router, ma nessuna sottointerfaccia li reclama, e vengono scartati. Rimedio: `encapsulation dot1Q 30` nella sottointerfaccia.

**Errore 3 · La SVI giù perché la VLAN non ha porte attive.** Alla Tipografia Lanzi, il lunedì mattina, i grafici arrivano per primi e nessuno raggiunge il gateway. Su `SW-LANZI`:

```
SW-LANZI#show ip interface brief | include Vlan
Vlan10                 10.20.10.1      YES manual up                    up
Vlan20                 10.20.20.1      YES manual up                    up
Vlan30                 10.20.30.1      YES manual up                    down
```

`Vlan30` è `up/down`: non spenta (altrimenti direbbe `administratively down`), ma senza nessuna porta attiva nella sua VLAN. Con `show vlan brief` scopri il motivo: durante il fine settimana un collega ha riordinato i cavi e ha messo le porte dei grafici nella VLAN 10. Rimedio: `switchport access vlan 30` sulle porte giuste; appena una di esse sale, la SVI torna `up/up`. La stessa riga `up/down` compare se tutti i PC della VLAN sono spenti. Se invece la VLAN 30 **non esiste** sullo switch (manca `vlan 30`), la SVI resta giù lo stesso, ma le due colonne non bastano a dirtelo: puoi leggere ancora `up/down` oppure, su altri switch, `down/down`. Per questo il controllo decisivo è `show vlan brief`: ti dice se la VLAN c'è e quali porte ha.

> **Sotto il cofano · Perché proprio `up/down`.** Per una SVI la colonna Status dice prima di tutto se l'interfaccia è accesa, la colonna Protocol se dietro c'è una VLAN che lavora, con almeno una porta attiva. Così la SVI non «finge» di funzionare: se la VLAN è vuota, la sua rete sparisce dalla tabella di routing e lo switch non attira traffico che non saprebbe consegnare.

<a id="Q-L36-03"></a>
**Ferma e prova · Q-L36-03** · *trova l'errore*

Su `SW1-UFFICIO` la porta verso il router è configurata così. Tutte le VLAN funzionano tranne la 99: gli switch non sono raggiungibili per la gestione da nessun'altra VLAN. Quale riga è sbagliata?

```
interface FastEthernet0/24
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,999
 switchport mode trunk
```

- **A.** `switchport trunk native vlan 999`: la nativa deve essere la 1.
- **B.** `switchport trunk allowed vlan …`: manca la 99.
- **C.** `switchport mode trunk`: verso un router serve `switchport mode access`.
- **D.** Nessuna: il problema è sul router.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** La nativa può essere qualunque VLAN, purché uguale ai due capi; 999 è la scelta del piano.
- **B.** Giusto: la 99 non è nell'elenco, quindi i frame della gestione non arrivano alla sottointerfaccia `.99`. Rimedio: `switchport trunk allowed vlan add 99`.
- **C.** Il router-on-a-stick richiede proprio il trunk.
- **D.** Prima di guardare il router, l'elenco delle VLAN ammesse mostra già la causa.

</details>

---

<a id="L36_8"></a>
## 36.8 Laboratorio: le VLAN si parlano

<a id="A-L36-01"></a>
**Attività · A-L36-01** · router-on-a-stick sul banco di prova

Apri `L35_primo_router.pkt` e salvalo subito come `L36_inter_vlan.pkt`. Per il laboratorio bastano cinque VLAN: 10, 20, 30, 99 e la nativa 999.

1. **Due dispositivi nuovi.** Aggiungi due PC: `PC-MAGAZZINO` su Fa0/11 di `SW1-UFFICIO` (`192.168.10.201`, `255.255.255.240`, gateway `192.168.10.193`) e `PC-OFFICINA` su Fa0/13 (`192.168.10.210`, `255.255.255.240`, gateway `192.168.10.209`).
2. **Lo switch.** Crea le VLAN `20` (MAGAZZINO), `30` (OFFICINA), `99` (GESTIONE), `999` (NATIVA). Metti Fa0/11 in accesso nella 20 e Fa0/13 nella 30. Trasforma Fa0/24 in trunk come in 36.3, ma con `switchport trunk allowed vlan 10,20,30,99,999`. Dai allo switch l'indirizzo di gestione: `interface Vlan99`, `ip address 192.168.10.226 255.255.255.240`, `no shutdown`; in globale `ip default-gateway 192.168.10.225`.
3. **Il router.** Togli gli indirizzi dalla porta fisica G0/0/1 e crea le sottointerfacce `.10`, `.20`, `.30`, `.99` e `.999` con i valori di T-L36-01 (IPv6 su `.10` e `.20` è facoltativo).
4. **Verifica sul router:** `show ip interface brief` e `show ip route`. **Sullo switch:** `show interfaces trunk` e `show vlan brief`.
5. **Prova:** dal server `ping 192.168.10.201`, `ping 192.168.10.210`, `ping 192.168.10.226`; poi `tracert 192.168.10.201`.
6. **Salva** la configurazione su router e switch, e il file.

<details>
<summary>Che cosa aspettarsi</summary>

4. Sul router, cinque sottointerfacce `up/up` (la `.999` senza indirizzo) e, in tabella, le connesse `.160/27`, `.192/28`, `.208/28`, `.224/28` con le loro `L`, più il transito `.244/30` di L35. Sullo switch, Fa0/24 `trunking` con nativa 999 e le VLAN 10, 20, 30, 99, 999 in tutte e tre le liste.
5. I ping riescono (dopo il cambio in trunk, aspetta che l'indicatore sulla Fa0/24 torni verde: può volerci mezzo minuto, L30). I primi possono andare persi: servono un ARP del server per il gateway e uno del router per la destinazione (L20). Il ping a `.226` dimostra che anche la gestione dello switch è raggiungibile da un'altra VLAN, grazie al suo `ip default-gateway`. Il `tracert` mostra `192.168.10.161` e poi `192.168.10.201`.

Se un ping non va, segui il metodo di 36.7: VLAN della porta di accesso (`show vlan brief`), VLAN ammesse sul trunk, `encapsulation dot1Q` della sottointerfaccia, gateway del PC.

</details>

<a id="A-L36-02"></a>
**Attività · A-L36-02** · variante senza istruzioni: lo switch L3 della Tipografia Lanzi

In un file nuovo costruisci la rete di 36.5 con uno switch **3560-24PS**, tre PC (uno per VLAN, con gateway `.1` della loro rete) e un router ISR4331 collegato alla porta routed Gi0/1 (sul router bastano l'indirizzo `10.20.255.2/30` su un'interfaccia accesa e una route per tornare verso le VLAN: `ip route 10.20.0.0 255.255.0.0 10.20.255.1`, che capirai in L37). Fai funzionare il ping fra i tre PC e dal PC degli UFFICI al router. Poi rompi la rete in due modi, uno alla volta, e annota che cosa vedi con `show ip interface brief` e `show ip route`: (1) stacca il cavo del PC della GRAFICA; (2) togli `ip routing`. Rimetti tutto a posto e salva come `L36_switch_l3.pkt`.

<details>
<summary>Che cosa aspettarsi</summary>

Con la configurazione di ES-L36-02 i tre PC si raggiungono e il PC degli UFFICI raggiunge `10.20.255.2`. Nella tabella dello switch non cercare le righe `L`: il 3560 di Packet Tracer ha un IOS vecchio (12.2) che non le mostra. Le righe `C` bastano.

Se i PC si raggiungono fra loro ma il ping a `10.20.255.2` fallisce, controlla la route sul router Internet. Senza, il router riceve la richiesta ma non ha nessuna riga per `10.20.10.0/24`, e la sua risposta viene scartata (L34).

1. Cavo del PC della GRAFICA staccato: `Vlan30` diventa `up/down` e la riga `C 10.20.30.0/24` sparisce dalla tabella. Ricollegato il cavo (e passati i secondi di STP), tutto torna. Su uno switch con IOS recente, come nell'output di ES-L36-02, sparirebbe anche `L 10.20.30.1/32`.
2. Senza `ip routing`: ogni PC raggiunge il proprio gateway, ma non gli altri PC. `show ip route` non mostra più una tabella di routing: lo switch si comporta come un host. Al posto delle righe `C` puoi trovare il suo gateway predefinito, per esempio `Default gateway is not set`; il testo cambia fra versioni e nel simulatore.

</details>

<a id="CT-L36-01"></a>
**Caso tuo · CT-L36-01** · il lunedì dopo la sistemazione

Qualche settimana dopo la migrazione, un collega «sistema» il trunk verso il router perché gli sembrava troppo lungo l'elenco delle VLAN. Il lunedì mattina: nessun PC, telefono o tablet va su Internet né raggiunge il gestionale da un'altra VLAN; però dal router riesci ancora a fare SSH agli switch. Lo switch mostra:

```
SW1-UFFICIO#show interfaces FastEthernet0/24 trunk

Port        Mode             Encapsulation  Status        Native vlan
Fa0/24      on               802.1q         trunking      999

Port        Vlans allowed on trunk
Fa0/24      99
…
```

Che comando ha probabilmente scritto il collega? Perché la gestione funziona ancora? Qual è il comando che ripara, e come lo verifichi?

<details>
<summary>Soluzione</summary>

Il collega ha scritto `switchport trunk allowed vlan 99`, **senza** `add`, pensando di aggiungere la 99 o di «riordinare»: l'elenco è stato **sostituito** dalla sola 99. Passano solo i frame della gestione, per questo gli switch sono ancora raggiungibili dal router tramite la sottointerfaccia `.99`; tutte le altre VLAN hanno perso il gateway.

Riparazione: `switchport trunk allowed vlan 10,20,30,40,50,60,99,999` (l'elenco completo, scritto di nuovo), oppure `switchport trunk allowed vlan add 10,20,30,40,50,60,999`. Verifica con `show interfaces FastEthernet0/24 trunk`: tutte e otto le VLAN devono comparire nelle tre liste. Poi un ping da un PC di ogni VLAN al suo gateway.

Morale per il quaderno del banco: prima di toccare un trunk, `show interfaces trunk` e una copia dell'elenco.

</details>

---

<a id="L36_9"></a>
## 36.9 Spiegalo con parole tue

<a id="E-L36-01"></a>
**Spiegalo con parole tue · E-L36-01** · *risposta aperta*

Rispondi a Giorgio, in 5–7 righe: l'etichettatrice continuerà a ricevere i dati dal gestionale dopo la migrazione? Spiega come, senza gergo, e perché la separazione delle VLAN non viene «annullata» dal router.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice di **sì**, grazie al router;
- spiega che il magazzino e l'ufficio sono reti diverse e che il router fa da «porta» fra loro;
- spiega in modo semplice il cavo unico che porta tutte le VLAN, con un'etichetta per ciascuna;
- spiega che la separazione resta: i broadcast non passano, e il traffico fra reti passa da un punto unico dove in futuro si potranno mettere delle regole (le ACL di L55).

**Esempio:** «Sì. Magazzino e ufficio ora sono due reti separate, come due appartamenti. Il router è il pianerottolo: ha una porta su ogni appartamento, e chi deve andare dall'uno all'altro passa da lì. Tutte le "porte" del router viaggiano sullo stesso cavo, e ogni messaggio porta un'etichetta con il numero della sua rete, così niente si mescola. Le reti restano separate: le chiacchiere interne di ogni appartamento non escono, e tutto ciò che passa da una rete all'altra attraversa un solo punto, dove un giorno potremo anche decidere chi può passare.»

</details>

---

<a id="L36_R2"></a>
## Riepilogo

- Ogni VLAN è una rete IP: fra VLAN serve un apparato di livello 3 con un indirizzo in ciascuna. Tre modi: una porta del router per VLAN, **router-on-a-stick**, **switch L3**.
- **Router-on-a-stick:** un trunk fra switch e router; sul router una **sottointerfaccia** per VLAN (`interface G0/0/1.10`), con `encapsulation dot1Q <VLAN>` **prima** di `ip address`. Il numero dopo il punto è solo un nome. La porta fisica resta accesa e senza indirizzo.
- **VLAN nativa:** `encapsulation dot1Q <VLAN> native` (o l'indirizzo sulla porta fisica). Nell'officina la nativa 999 non ha host.
- Sullo switch: `switchport mode trunk`, nativa uguale al router, `switchport trunk allowed vlan` con tutte le VLAN servite; per modificare l'elenco, `add` e `remove`.
- Il traffico fra VLAN attraversa il trunk **due volte**; di norma le sottointerfacce usano il MAC della porta fisica.
- **Switch L3:** `ip routing` (spento di default su molti modelli), una **SVI** per VLAN (`interface Vlan10`) come gateway, **porta routed** con `no switchport`. Una SVI è `up/up` solo se la VLAN esiste, ha almeno una porta attiva in inoltro e la SVI non è spenta.
- Verifiche: `show ip interface brief`, `show ip route`, `show interfaces trunk`, `show vlan brief`, `show running-config interface …`.
- Errori tipici: VLAN non ammessa nel trunk, `encapsulation dot1Q` con la VLAN sbagliata, SVI giù perché la VLAN non ha porte attive o non esiste (controlla con `show vlan brief`), `ip routing` dimenticato.

---

<a id="L36_V"></a>
## 36.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L28, L34, L35 e L27. Annota la sicurezza, poi controlla nel paragrafo 36.11.

<a id="V-L36-01"></a>
### V-L36-01 · scelta singola

Quale comando, dentro `interface GigabitEthernet0/0/1.20`, lega la sottointerfaccia alla VLAN 20?

- **A.** `switchport access vlan 20`
- **B.** `vlan 20`
- **C.** `encapsulation dot1Q 20`
- **D.** `switchport trunk allowed vlan 20`

<a id="V-L36-02"></a>
### V-L36-02 · trova l'errore

Un collega scrive, in quest'ordine, e riceve un messaggio di errore al secondo comando. Perché, e come si corregge?

```
R1-OFFICINA(config)#interface GigabitEthernet0/0/1.30
R1-OFFICINA(config-subif)#ip address 192.168.10.209 255.255.255.240
R1-OFFICINA(config-subif)#encapsulation dot1Q 30
```

<a id="V-L36-03"></a>
### V-L36-03 · scenario

Un pacchetto va dal PC dell'officina (`192.168.10.210`, VLAN 30) al server del gestionale (`192.168.10.170`, VLAN 10), con il router-on-a-stick. Di quanto diminuisce il TTL? Con quale tag sale al router e con quale ridiscende?

<a id="V-L36-04"></a>
### V-L36-04 · vero o falso, con motivazione

«Perché la sottointerfaccia `GigabitEthernet0/0/1.50` serva la VLAN 50, il suo numero deve essere 50.»

<a id="V-L36-05"></a>
### V-L36-05 · scelta multipla (più risposte giuste)

Quali condizioni servono perché `interface Vlan20` di uno switch L3 sia `up/up`? Seleziona tutte le risposte corrette.

- **A.** La VLAN 20 esiste sullo switch.
- **B.** Almeno una porta della VLAN 20 (o un trunk che la ammette) è attiva e in inoltro.
- **C.** La SVI non è spenta con `shutdown`.
- **D.** Il comando `ip routing` è attivo.
- **E.** Lo switch ha una porta routed.

<a id="V-L36-06"></a>
### V-L36-06 · lettura di un output

Su uno switch L3 vedi questa riga. Che cosa significa e quali sono due cause possibili?

```
Vlan40                 10.20.40.1      YES manual up                    down
```

<a id="V-L36-07"></a>
### V-L36-07 · abbinamento

Abbina il comando al suo ruolo nel routing fra VLAN.

| Comando | Ruolo |
| --- | --- |
| 1. `encapsulation dot1Q 99 native` | a. accende l'instradamento IPv4 su uno switch L3 |
| 2. `no switchport` | b. trasforma una porta di switch in interfaccia L3 |
| 3. `ip routing` | c. associa una sottointerfaccia alla VLAN nativa |
| 4. `interface Vlan10` | d. crea il gateway della VLAN 10 su uno switch L3 |

<a id="V-L36-08"></a>
### V-L36-08 · scelta singola

Su uno switch L3 ogni PC fa ping al proprio gateway, ma nessun PC raggiunge quelli delle altre VLAN. Le SVI sono tutte `up/up`. Qual è la causa più probabile?

- **A.** Manca `ip routing`.
- **B.** Manca `no switchport` sulle porte dei PC.
- **C.** Le VLAN non sono ammesse nei trunk.
- **D.** Manca `encapsulation dot1Q` sulle SVI.

<a id="V-L36-09"></a>
### V-L36-09 · ripasso L28 · scelta singola

Sul trunk fra `SW1-UFFICIO` e `R1-OFFICINA` la nativa è la 999. Come viaggiano i frame della VLAN 999?

- **A.** Senza tag.
- **B.** Con il tag 999.
- **C.** Con il tag 1, la VLAN predefinita.
- **D.** Non viaggiano: la nativa non passa mai sui trunk.

<a id="V-L36-10"></a>
### V-L36-10 · ripasso L34 · lettura di un output

Nella tabella di `R1-OFFICINA` di 36.4, quale riga usa un pacchetto per la telecamera `192.168.11.70`, e da quale interfaccia esce?

<a id="V-L36-11"></a>
### V-L36-11 · ripasso L35 · scelta singola

Sul router-on-a-stick qualcuno scrive `shutdown` sulla porta **fisica** G0/0/1. Che cosa succede?

- **A.** Nulla: le sottointerfacce hanno uno stato indipendente.
- **B.** Le sottointerfacce restano `up` ma perdono l'indirizzo.
- **C.** Si spegne solo la sottointerfaccia della VLAN nativa.
- **D.** Si spengono tutte le sottointerfacce e le loro route connesse spariscono dalla tabella.

<a id="V-L36-12"></a>
### V-L36-12 · ripasso L27 · scelta singola

Il server del gestionale (VLAN 10) manda una richiesta ARP in broadcast. Chi la riceve?

- **A.** Tutti i dispositivi collegati a `SW1-UFFICIO`, in qualunque VLAN.
- **B.** I dispositivi della VLAN 10, e il router la inoltra anche alle altre VLAN.
- **C.** I dispositivi della VLAN 10 e la sottointerfaccia `.10` del router.
- **D.** Solo il router.

---

<a id="L36_S"></a>
## 36.11 Soluzioni ragionate

<a id="S-V-L36-01"></a>
### Soluzione V-L36-01

**Risposta corretta: C.**

- **A.** È un comando delle porte di switch, non delle interfacce di router.
- **B.** `vlan 20` crea la VLAN sullo switch, in configurazione globale.
- **C.** Corretta.
- **D.** È un comando del trunk sullo switch.

Rileggi [36.3](#L36_3).

<a id="S-V-L36-02"></a>
### Soluzione V-L36-02

Su una sottointerfaccia IOS non accetta un indirizzo IP finché non sa a quale VLAN appartiene: il secondo comando viene rifiutato. Si corregge invertendo l'ordine: prima `encapsulation dot1Q 30`, poi `ip address 192.168.10.209 255.255.255.240`. Dopo l'errore, l'indirizzo **non** è stato applicato: va riscritto. Rileggi [36.3](#L36_3).

<a id="S-V-L36-03"></a>
### Soluzione V-L36-03

Il TTL diminuisce di **1**: c'è un solo router. Il pacchetto sale con il tag **30** (entra nella `.30`) e ridiscende con il tag **10** (esce dalla `.10`). Attraversa il trunk due volte, ma il router è uno. Rileggi [36.4](#L36_4).

<a id="S-V-L36-04"></a>
### Soluzione V-L36-04

**Falso.** Il numero dopo il punto è solo un nome. A legare la sottointerfaccia alla VLAN 50 è `encapsulation dot1Q 50`. Usare lo stesso numero è un'ottima abitudine, perché evita confusione. Rileggi [36.3](#L36_3).

<a id="S-V-L36-05"></a>
### Soluzione V-L36-05

**Risposte corrette: A, B, C.**

- **A.** Corretta.
- **B.** Corretta.
- **C.** Corretta.
- **D.** `ip routing` decide se lo switch instrada fra le SVI, non se sono `up`.
- **E.** La porta routed è un'altra interfaccia L3: non c'entra con lo stato della SVI.

Rileggi [36.5](#L36_5).

<a id="S-V-L36-06"></a>
### Soluzione V-L36-06

La SVI della VLAN 40 è accesa (non `administratively down`) ma il protocollo è giù: dietro non c'è una VLAN con almeno una **porta attiva** in inoltro. Cause possibili: nessuna porta di accesso è nella VLAN 40; le sue porte sono tutte giù (dispositivi spenti, cavi staccati); la VLAN arriva solo da un trunk, e il trunk è giù o non la ammette. Anche una VLAN 40 mai creata o cancellata dallo switch tiene giù la SVI: lo scopri con `show vlan brief`. Finché resta così, la rete `10.20.40.0/24` non compare nella tabella. Rileggi [36.7](#L36_7).

<a id="S-V-L36-07"></a>
### Soluzione V-L36-07

**1–c, 2–b, 3–a, 4–d.** Rileggi [36.3](#L36_3) e [36.5](#L36_5).

<a id="S-V-L36-08"></a>
### Soluzione V-L36-08

**Risposta corretta: A.**

- **A.** Corretta: il ping al gateway funziona perché la SVI è nella VLAN del PC, ma senza `ip routing` lo switch non passa i pacchetti da una SVI all'altra.
- **B.** Le porte dei PC devono restare porte di accesso: `no switchport` le toglierebbe dalla VLAN.
- **C.** Se le VLAN non arrivassero, le SVI sarebbero giù o i PC non raggiungerebbero il gateway.
- **D.** `encapsulation dot1Q` è un comando delle sottointerfacce di router, non delle SVI.

Rileggi [36.5](#L36_5).

<a id="S-V-L36-09"></a>
### Soluzione V-L36-09

**Risposta corretta: A.**

- **A.** Corretta: la nativa viaggia senza tag; per questo il router deve sapere, con `native`, a quale sottointerfaccia appartengono i frame senza tag.
- **B.** È proprio la VLAN che non riceve il tag.
- **C.** La VLAN 1 è la nativa **predefinita**, ma qui è stata cambiata in 999. E la nativa non porta comunque tag.
- **D.** La nativa passa, senza tag.

Rileggi [28.4 in L28](L28_trunk.md#L28_4).

<a id="S-V-L36-10"></a>
### Soluzione V-L36-10

`192.168.11.70` sta in `192.168.11.64/27` (da .64 a .95). Vince `C 192.168.11.64/27 is directly connected, GigabitEthernet0/0/1.60`: consegna diretta dalla sottointerfaccia `.60`, cioè con il tag 60 sul trunk. Rileggi [34.4 in L34](L34_router_decide.md#L34_4).

<a id="S-V-L36-11"></a>
### Soluzione V-L36-11

**Risposta corretta: D.**

- **A.** Le sottointerfacce dipendono dalla porta fisica: se il «tubo» è chiuso, nessuna passa.
- **B.** Gli indirizzi restano configurati; è lo stato che va giù.
- **C.** Si spengono tutte, non solo la nativa.
- **D.** Corretta: tutte giù, e con loro spariscono le route connesse di tutte le VLAN (L35). Tutti gli host perdono il gateway.

Rileggi [35.5 in L35](L35_primo_router.md#L35_5).

<a id="S-V-L36-12"></a>
### Soluzione V-L36-12

**Risposta corretta: C.**

- **A.** Il broadcast resta nella sua VLAN: è lo scopo delle VLAN.
- **B.** Il router non inoltra i broadcast: ogni sua interfaccia è un confine (L35).
- **C.** Corretta: tutti i dispositivi della VLAN 10, compreso il router attraverso il trunk (con il tag 10, sulla `.10`).
- **D.** Il broadcast va a tutta la VLAN, non solo al router.

Rileggi [27.2 in L27](L27_vlan.md#L27_2).

---

<a id="L36_K"></a>
## 36.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L36-01 | Che cos'è il router-on-a-stick? | Un router collegato allo switch con un solo trunk, con una sottointerfaccia per VLAN |
| K-L36-02 | Che cosa lega una sottointerfaccia alla sua VLAN? | `encapsulation dot1Q <VLAN>` (non il numero dopo il punto) |
| K-L36-03 | In che ordine si configura una sottointerfaccia? | Prima `encapsulation dot1Q`, poi `ip address` |
| K-L36-04 | Come si indica la VLAN nativa sul router? | `encapsulation dot1Q <VLAN> native` (o l'indirizzo sulla porta fisica) |
| K-L36-05 | Quante volte il traffico fra VLAN attraversa il trunk? | Due: sale con un tag, scende con l'altro |
| K-L36-06 | Che cos'è una SVI? | Un'interfaccia logica di una VLAN su uno switch (`interface Vlan10`) |
| K-L36-07 | Comando per far instradare uno switch L3? | `ip routing` (IPv6: `ipv6 unicast-routing`) |
| K-L36-08 | Comando per una porta routed? | `no switchport` |
| K-L36-09 | Condizioni per una SVI up/up? | VLAN esistente, almeno una porta attiva in inoltro, SVI non spenta |
| K-L36-10 | Come si aggiunge una VLAN a un trunk senza cancellare le altre? | `switchport trunk allowed vlan add <VLAN>` |

---

<a id="L36_F"></a>
## Fonti della lezione

- IEEE Std 802.1Q-2022, *Bridges and Bridged Networks* (tag e VLAN nativa).
- Cisco, *LAN and WAN Configuration Guide, Cisco IOS XE 17.x* (sottointerfacce, `encapsulation dot1Q … native`).
- Cisco, *Catalyst 3560 Switch Software Configuration Guide, Release 15.0(1)SE*, e guide del Catalyst 9300, IOS XE 17.12.x, sezioni su SVI, *autostate*, porte routed e `ip routing` (spento per impostazione predefinita sul 9300).
- Cisco, documento tecnico *Configure Inter-VLAN Routing with Catalyst Switches* (documento 41260, 23/1/2024).
- Cisco Press, W. Odom, *IP Routing in the LAN* (capitolo campione di *CCNA 200-301 Official Cert Guide, Volume 1*), 13/2/2020 (indirizzo della VLAN nativa sulla porta fisica; SVI `up/down` quando la VLAN viene cancellata): <https://www.ciscopress.com/articles/article.asp?p=2990405&seqNum=2>, <https://www.ciscopress.com/articles/article.asp?p=2990405&seqNum=3>.
- Cisco Networking Academy, Packet Tracer: modelli ISR4331, 2960 e 3560-24PS.
- Cisco, programma ufficiale dell'esame 200-301 v2.0, obiettivi 2.1.a e 2.1.d.

La Tipografia Lanzi è un caso inventato; gli indirizzi `10.20.x.x` sono privati. I messaggi di errore di IOS citati e alcune colonne di `show ip interface brief` (Method) possono cambiare leggermente fra versioni e in Packet Tracer.

---

[← Lezione 35 · Primo router e collegamenti L3](L35_primo_router.md) · [Indice](../README.md#indice) · [Lezione 37 · Route statiche IPv4 →](L37_statiche_ipv4.md)
