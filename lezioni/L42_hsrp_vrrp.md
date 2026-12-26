<a id="l42"></a>
# Lezione 42 · HSRP e VRRP

*Parte V · Trovare la strada*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti, laboratorio compreso. La pausa naturale è dopo il paragrafo 42.4. |
| **Ti serve** | Quaderno e Packet Tracer. |
| **Prima di questa lezione** | [L36 Routing fra VLAN](L36_inter_vlan.md#l36) (sottointerfacce e router-on-a-stick) e [L37 Route statiche IPv4](L37_statiche_ipv4.md#l37). Utile anche [L20 ARP](L20_arp.md) (ARP gratuito). |
| **Esame CCNA v2.0** | 3.4: interpretare lo stato operativo dei protocolli di ridondanza del primo salto (FHRP), cioè HSRP e VRRP. L'esame chiede di leggere e capire, non di configurare a memoria; qui configuri comunque, perché è il modo migliore per capire. |

**Alla fine di questa lezione saprai:**

1. spiegare perché il **gateway** di una rete è un **punto unico di guasto** e che cosa risolve un **FHRP**;
2. descrivere **HSRP**: gruppo, **indirizzo IP virtuale**, **MAC virtuale**, router **attivo** e **di riserva**, **priorità**, **preempt**, hello e hold;
3. configurare HSRP su due router e leggere `show standby brief` e `show standby`;
4. prevedere che cosa succede quando il router attivo si guasta e quando ritorna;
5. confrontare HSRP con **VRRP** (e sapere che cos'è **GLBP**), e leggere `show vrrp brief`.

---

<a id="l42_1"></a>
## 42.1 Il problema di oggi: il router che si guasta il venerdì

Da quando la rete nuova è in produzione (L37), `R1-OFFICINA` fa tutto: è il gateway di ogni VLAN, porta il traffico verso la scatoletta e verso la carrozzeria. Funziona così bene che nessuno ci pensa più.

Fino a un venerdì pomeriggio di fine febbraio. Alle 16:40 l'alimentatore di R1 si brucia, con un piccolo odore di plastica. In un attimo:

- Giorgio, in magazzino, non riesce più ad aprire il gestionale dal tablet;
- i meccanici non vedono le schede di lavoro: anche i loro tablet, come quello di Giorgio, passano per ora dall'access point provvisorio (L37), che sta nella VLAN 20;
- Marta, in ufficio, il gestionale lo apre ancora (lei e il server sono nella stessa VLAN, la 10), ma la posta e Internet sono spariti;
- le telecamere continuano a registrare, ma il monitor in ufficio (VLAN 10) non le mostra più (sono nella VLAN 60).

Il tecnico arriva il sabato mattina con un alimentatore di ricambio. Il lunedì Marta ti chiama.

> «Un pezzo da cento euro ha fermato tutta l'officina per un pomeriggio. Se compro un secondo router uguale, la prossima volta va avanti da solo? Oppure qualcuno deve correre a cambiare qualcosa su tutti i computer?»

È la domanda giusta. Un secondo router, da solo, non basta: bisogna che i computer **lo usino** quando il primo si ferma, senza che nessuno tocchi niente. È il lavoro dei **protocolli di ridondanza del primo salto**.

<a id="l42_p"></a>
### Prova a indovinare

<a id="p-l42-01"></a>
**Prova a indovinare · P-L42-01** · *previsione*

Marta compra `R2-OFFICINA`. Il tecnico lo collega alla rete e gli dà, nella VLAN 10, l'indirizzo `192.168.10.190`. I PC hanno ancora come gateway `192.168.10.161`, l'indirizzo di R1. R1 si guasta. Che cosa succede ai PC dell'ufficio?

- **A.** Si accorgono del guasto e passano da soli a `192.168.10.190`.
- **B.** Lo switch manda il traffico al router che funziona.
- **C.** ARP trova da solo l'altro router e lo usa.
- **D.** Restano isolati: continuano a mandare tutto a `192.168.10.161`.

<a id="p-l42-02"></a>
**Prova a indovinare · P-L42-02** · *previsione*

Con il protocollo che vedrai oggi, i PC usano come gateway un indirizzo «virtuale», che il router di turno fa suo. Quando R1 si guasta e R2 prende il suo posto, la riga del gateway nella tabella ARP dei PC deve cambiare?

- **A.** Sì: il PC deve rifare ARP per scoprire il MAC di R2.
- **B.** Sì: bisogna svuotare la tabella ARP di ogni PC.
- **C.** No: anche il MAC è virtuale, e R2 lo usa al posto di R1.
- **D.** Non serve, perché i PC non usano ARP per il gateway.

Le risposte arriveranno nei paragrafi 42.2 e 42.3.

<a id="l42_r"></a>
### Cosa ti serve già sapere

<a id="r-l42-01"></a>
**Controllo lampo · R-L42-01**

Un PC deve mandare un pacchetto a un indirizzo di un'altra rete. A chi consegna il frame, e come scopre il MAC di destinazione?

<details>
<summary>Riscontro</summary>

Al **gateway** predefinito. Il MAC lo scopre con una richiesta **ARP** per l'IP del gateway (se non l'ha già in tabella). Rileggi [13.5 in L13](L13_ipv4.md#l13_5) e [20.4 in L20](L20_arp.md#l20_4).

</details>

<a id="r-l42-02"></a>
**Controllo lampo · R-L42-02**

Sulla porta G0/0/1 di R1 arrivano tutte le VLAN dell'officina attraverso un trunk. Come fa R1 ad avere un indirizzo in ciascuna VLAN?

<details>
<summary>Riscontro</summary>

Con una **sottointerfaccia** per VLAN (`GigabitEthernet0/0/1.10`, `.20`…), ognuna con `encapsulation dot1Q` e il numero della VLAN, e con il suo indirizzo IP. È il router-on-a-stick. Rileggi [36.3 in L36](L36_inter_vlan.md#l36_3).

</details>

<a id="r-l42-03"></a>
**Controllo lampo · R-L42-03**

Che cos'è un ARP gratuito e a che cosa serve?

<details>
<summary>Riscontro</summary>

Un messaggio ARP che un dispositivo manda **per il proprio indirizzo**, senza che nessuno l'abbia chiesto: annuncia a tutti «questo IP ora è a questo MAC», così switch e host aggiornano le loro tabelle. Rileggi [20.6 in L20](L20_arp.md#l20_6).

</details>

---

<a id="l42_2"></a>
## 42.2 Il gateway è un punto unico di guasto

Un PC conosce **un solo** gateway: l'indirizzo che ha ricevuto dal DHCP o che qualcuno ha scritto a mano. Non controlla se il gateway è vivo, non ne cerca un altro. Se il gateway sparisce, il PC continua a fare richieste ARP per `192.168.10.161` e nessuno risponde: tutto ciò che sta fuori dalla sua VLAN diventa irraggiungibile.

Ecco la risposta a **P-L42-01**: è la **D**. Il PC non sa che esiste un secondo router (**A**): il suo gateway è scritto nella sua configurazione, e lì resta. ARP (**C**) risponde a una domanda precisa, «chi ha `192.168.10.161`?», e R2 non ha quell'indirizzo. Lo switch (**B**) consegna i frame in base al MAC di destinazione, e quel MAC appartiene a un router spento: non ha nessun modo di «correggere» il destinatario.

Si potrebbe pensare di cambiare il gateway di tutti i PC a mano, o di dare ai PC due gateway. La prima idea è lenta e sbagliabile; la seconda funziona male, perché la maggior parte dei sistemi usa comunque un gateway alla volta e se ne accorge tardi.

La soluzione vera è rovesciare il problema: **non cambiare il gateway dei PC, ma fare in modo che il gateway non muoia mai**. Due (o più) router si mettono d'accordo e presentano ai PC un **router virtuale**: un indirizzo IP e un MAC che non appartengono a nessuno dei due in particolare. In ogni momento **uno** dei router risponde a quell'indirizzo; se si guasta, un altro lo rileva e prende il suo posto. I PC non si accorgono di niente, o quasi.

I protocolli che fanno questo lavoro si chiamano **FHRP** (*First Hop Redundancy Protocol*, protocolli di ridondanza del primo salto): il «primo salto» è proprio il gateway, il primo router che il pacchetto incontra. I tre che devi conoscere:

- **HSRP** (*Hot Standby Router Protocol*), di Cisco;
- **VRRP** (*Virtual Router Redundancy Protocol*), standard aperto dell'IETF;
- **GLBP** (*Gateway Load Balancing Protocol*), di Cisco, che in più divide il carico.

<a id="f-l42-01"></a>
**Figura 42.1**

![Due router, con indirizzi 192.168.10.189 e 192.168.10.190, formano un router virtuale con indirizzo 192.168.10.161 e MAC 0000.0c9f.f00a. I PC usano come gateway l'indirizzo virtuale. Il primo router è attivo e risponde per il router virtuale; il secondo è di riserva.](../figure/L42/F-L42-01.svg)

Due router reali presentano ai PC un solo router virtuale, con un IP e un MAC propri. Il router attivo risponde per lui.

<a id="q-l42-01"></a>
**Ferma e prova · Q-L42-01** · *scelta singola*

Qual è il problema che un FHRP risolve?

- **A.** Il gateway è un solo apparato: se si guasta, i PC restano isolati.
- **B.** I PC non sanno scegliere la strada migliore verso Internet.
- **C.** Due router nella stessa rete si scambiano le route in modo troppo lento.
- **D.** Il DHCP non riesce a dare più di un gateway ai PC.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: il «primo salto» è un punto unico di guasto, e l'FHRP lo rende ridondante senza toccare i PC.
- **B.** La strada migliore la sceglie il router, con la sua tabella di routing (L34): i PC non scelgono niente.
- **C.** Lo scambio di route è il lavoro dei protocolli di routing come OSPF (L39), non degli FHRP.
- **D.** Il DHCP può anche dare più gateway, ma la maggior parte dei client ne usa comunque uno alla volta: non è questo il punto.

</details>

---

<a id="l42_3"></a>
## 42.3 HSRP: come funziona

Prendiamo HSRP, che è il protocollo più diffuso sugli apparati Cisco e quello che userai all'officina. I concetti valgono quasi tutti anche per VRRP.

**Il gruppo.** I router che si coprono a vicenda in una rete formano un **gruppo** HSRP, identificato da un numero (il *group number*). In una rete con più VLAN ci sono più gruppi, uno per VLAN. Un'abitudine comoda, che seguirai anche tu, è dare al gruppo lo stesso numero della VLAN: gruppo 10 per la VLAN 10, gruppo 20 per la VLAN 20, e così via.

**L'indirizzo IP virtuale** (*virtual IP*, VIP). È l'indirizzo che i PC usano come gateway. Non è scritto come indirizzo di nessuna interfaccia: ogni router ha il **suo** indirizzo reale nella rete, e in più conosce il VIP del gruppo.

**Il MAC virtuale.** Quando un PC chiede con ARP «chi ha `192.168.10.161`?», risponde il router di turno, ma **non con il suo MAC**: con un MAC virtuale, calcolato dal numero del gruppo. Il formato dipende dalla versione di HSRP:

- **HSRP versione 1:** `0000.0c07.acXX`, dove `XX` è il numero del gruppo in **esadecimale** (un byte: gruppi da 0 a 255);
- **HSRP versione 2:** `0000.0c9f.fXXX`, dove `XXX` è il numero del gruppo in esadecimale su tre cifre (gruppi da 0 a 4095).

**Attivo e di riserva.** Nel gruppo, un router è **attivo** (*active*): risponde all'ARP per il VIP e inoltra i pacchetti che i PC mandano al MAC virtuale. Un altro è **di riserva** (*standby*): non inoltra niente per il gruppo, ma ascolta ed è pronto a subentrare. Se ci sono più di due router, gli altri restano in ascolto (*listen*).

**Hello e hold.** Attivo e di riserva si mandano periodicamente un messaggio **hello**: «ci sono ancora». Per impostazione predefinita, un hello ogni **3 secondi**; se per **10 secondi** (il tempo di *hold*) il router di riserva non sente l'attivo, lo considera morto e diventa attivo lui. Gli hello viaggiano in **UDP, porta 1985**, verso un indirizzo multicast: `224.0.0.2` in versione 1, `224.0.0.102` in versione 2.

**La priorità.** Chi diventa attivo? Quello con la **priorità** più alta, un numero da 1 a 255; il valore predefinito è **100**. A parità di priorità vince l'**indirizzo IP reale più alto** nella rete.

**Preempt.** Supponi che R1 abbia priorità 110 e R2 100, ma che R2 si accenda prima e diventi attivo. Quando R1 arriva, riprende il ruolo? Con HSRP, **per impostazione predefinita no**: l'attivo resta attivo finché non si guasta. Se vuoi che il router con la priorità più alta si riprenda il posto appena può, devi attivare il **preempt** (dall'inglese *to preempt*, «far valere la prelazione»).

Ecco la risposta a **P-L42-02**: è la **C**. Il PC conosce il gateway come `192.168.10.161` → `0000.0c9f.f00a`. Quando R2 diventa attivo, inizia a rispondere **per lo stesso IP con lo stesso MAC**: la riga nella tabella ARP del PC resta valida, e il PC non deve fare niente (**A** e **B** sono sbagliate). Ad accorgersi del cambio deve essere lo **switch**, perché quel MAC ora arriva da un'altra porta: per questo il nuovo attivo manda subito un **ARP gratuito** con il MAC virtuale, e la tabella MAC dello switch si aggiorna. I PC usano ARP anche per il gateway (**D**): è proprio quello che rende il trucco possibile.

<a id="t-l42-01"></a>
**Tabella 42.1 · T-L42-01** · gli stati di HSRP

| Stato | Che cosa significa |
| --- | --- |
| *Initial* | HSRP è appena partito, oppure l'interfaccia è appena tornata su |
| *Learn* | il router non conosce ancora il VIP (non gliel'hanno configurato) e aspetta di impararlo dagli hello dell'attivo |
| *Listen* | conosce il VIP, ma non è né attivo né di riserva: ascolta gli hello |
| *Speak* | manda i suoi hello e partecipa all'elezione dell'attivo e del riserva |
| *Standby* | è il **riserva**: il prossimo candidato a diventare attivo |
| *Active* | è l'**attivo**: risponde per il VIP e inoltra il traffico dei PC |

In un gruppo funzionante vedrai quasi sempre solo gli ultimi due: un router *Active* e uno *Standby*. Gli stati intermedi durano pochi secondi, all'avvio o dopo un guasto.

<a id="t-l42-02"></a>
**Tabella 42.2 · T-L42-02** · HSRP versione 1 e versione 2

| | Versione 1 | Versione 2 |
| --- | --- | --- |
| Numeri di gruppo | 0–255 | 0–4095 |
| MAC virtuale | `0000.0c07.acXX` | `0000.0c9f.fXXX` |
| Indirizzo degli hello | `224.0.0.2` | `224.0.0.102` |
| Trasporto | UDP 1985 | UDP 1985 |
| IPv6 | no | sì (hello verso `ff02::66`, UDP 2029) |
| Predefinita su IOS | **sì** | si attiva con `standby version 2` |

<a id="es-l42-01"></a>
**Esempio svolto · ES-L42-01** · i MAC virtuali dell'officina

Il tecnico propone gruppi con lo stesso numero della VLAN. Calcoliamo il MAC virtuale del gruppo 10 e del gruppo 99, nelle due versioni.

1. **Gruppo 10.** 10 in esadecimale è `a` (L05). Su due cifre: `0a`; su tre: `00a`.
   - Versione 1: `0000.0c07.ac` + `0a` = **`0000.0c07.ac0a`**.
   - Versione 2: `0000.0c9f.f` + `00a` = **`0000.0c9f.f00a`**.
2. **Gruppo 99.** 99 = 6 × 16 + 3, cioè `63` in esadecimale; su tre cifre `063`.
   - Versione 1: **`0000.0c07.ac63`**.
   - Versione 2: **`0000.0c9f.f063`**.

**Il ragionamento in breve:** prendi il prefisso fisso della versione e aggiungi in coda il numero del gruppo in esadecimale, con gli zeri davanti che servono a riempire le cifre. Se in una tabella ARP vedi un gateway con un MAC che comincia per `0000.0c07.ac` o `0000.0c9f.f`, c'è HSRP dietro.

<a id="q-l42-02"></a>
**Ferma e prova · Q-L42-02** · *scelta singola*

In una tabella ARP vedi il gateway con il MAC `0000.0c07.ac14`. Che cosa ne deduci?

- **A.** HSRP versione 2, gruppo 14.
- **B.** HSRP versione 1, gruppo 20.
- **C.** HSRP versione 1, gruppo 14.
- **D.** VRRP, gruppo 20.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Il prefisso `0000.0c07.ac` è della versione 1; la versione 2 comincia per `0000.0c9f.f`.
- **B.** Corretta: `14` in esadecimale vale 1 × 16 + 4 = **20**.
- **C.** Hai letto `14` come decimale: nel MAC le cifre sono sempre esadecimali.
- **D.** Il MAC virtuale di VRRP comincia per `0000.5e00.01` (lo vedrai in 42.7).

</details>

<a id="q-l42-03"></a>
**Ferma e prova · Q-L42-03** · *scelta multipla (più risposte giuste)*

Quali affermazioni su HSRP sono vere con le impostazioni predefinite? Seleziona tutte le risposte corrette.

- **A.** La priorità vale 100.
- **B.** Il router con la priorità più alta si riprende sempre il ruolo di attivo appena si accende.
- **C.** Gli hello partono ogni 3 secondi e il tempo di hold è di 10 secondi.
- **D.** Se due router con la stessa priorità si accendono insieme, diventa attivo quello con l'indirizzo IP reale più alto.
- **E.** I PC devono conoscere gli indirizzi reali di entrambi i router.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, D.**

- **A.** Corretta.
- **B.** Questo succede solo con il **preempt**, che in HSRP è **disattivato** per impostazione predefinita.
- **C.** Corretta.
- **D.** Corretta.
- **E.** I PC conoscono solo il **VIP**: è il senso di tutto il meccanismo.

</details>

---

<a id="l42_4"></a>
## 42.4 Configurare HSRP all'officina

Il secondo router arriva. `R2-OFFICINA` è uguale a R1 e si collega con la sua porta G0/0/1 alla porta Fa0/24 di `SW2-MAGAZZINO`, che da L29 lo aspettava spenta nel parcheggio. Diventa un trunk con le stesse righe della porta di R1 (L36), più `no shutdown`:

```
SW2-MAGAZZINO(config)# interface FastEthernet0/24
SW2-MAGAZZINO(config-if)# description Trunk verso R2-OFFICINA G0/0/1
SW2-MAGAZZINO(config-if)# switchport mode trunk
SW2-MAGAZZINO(config-if)# switchport trunk native vlan 999
SW2-MAGAZZINO(config-if)# switchport trunk allowed vlan 10,20,30,40,50,60,99,999
SW2-MAGAZZINO(config-if)# switchport nonegotiate
SW2-MAGAZZINO(config-if)# no shutdown
```

Così i due router stanno su due switch diversi: se si guasta uno switch, l'altro router resta raggiungibile dalle VLAN che passano per lo switch sano.

> **In Packet Tracer.** Nei laboratori i router sono degli ISR4331 e gli switch dei 2960: i nomi delle porte sono quelli che leggi qui. Sugli apparati veri dell'officina (ISR serie 1000) i nomi possono differire leggermente.

<a id="f-l42-02"></a>
**Figura 42.2**

![Schema della rete dell'officina: tre switch a triangolo. R1 è collegato a SW1, alla scatoletta del provider e al collegamento con la carrozzeria. R2 è collegato solo a SW2. Nella VLAN 10, R1 ha l'indirizzo .189, R2 il .190, e il gateway virtuale è .161.](../figure/L42/F-L42-02.svg)

La rete dell'officina con il secondo router: R1 sul trunk di SW1, R2 sul trunk di SW2, la scatoletta e la carrozzeria solo dietro R1.

**Il piano degli indirizzi.** Il gateway di ogni VLAN resta il **primo host**, come nel piano di L17: i PC e il DHCP non devono cambiare niente. Quell'indirizzo, però, diventa il **VIP**. I due router prendono gli **ultimi due host** della rete: R1 il penultimo, R2 l'ultimo.

<a id="t-l42-03"></a>
**Tabella 42.3 · T-L42-03** · indirizzi HSRP dell'officina (gruppo = numero della VLAN)

| VLAN | Rete | VIP (gateway dei PC) | R1 (reale) | R2 (reale) | MAC virtuale (v2) |
| --- | --- | --- | --- | --- | --- |
| 10 UFFICIO | 192.168.10.160/27 | .161 | .189 | .190 | `0000.0c9f.f00a` |
| 20 MAGAZZINO | 192.168.10.192/28 | .193 | .205 | .206 | `0000.0c9f.f014` |
| 30 OFFICINA | 192.168.10.208/28 | .209 | .221 | .222 | `0000.0c9f.f01e` |
| 40 OSPITI | 192.168.10.0/25 | .1 | .125 | .126 | `0000.0c9f.f028` |
| 50 VOCE | 192.168.11.0/26 | 192.168.11.1 | .61 | .62 | `0000.0c9f.f032` |
| 60 TELECAMERE | 192.168.11.64/27 | 192.168.11.65 | .93 | .94 | `0000.0c9f.f03c` |
| 99 GESTIONE | 192.168.10.224/28 | .225 | .237 | .238 | `0000.0c9f.f063` |

Userai la **versione 2**: è quella che serve anche per IPv6, e con i gruppi numerati come le VLAN è la scelta più ordinata. R1 sarà l'attivo, con **priorità 110** e **preempt**; R2 resta con la priorità predefinita.

<a id="es-l42-02"></a>
**Esempio svolto · ES-L42-02** · HSRP per la VLAN 10

Il lavoro si fa il sabato pomeriggio, a officina chiusa: cambiare l'indirizzo di R1 interrompe per qualche secondo il traffico della VLAN. Lavora dalla **console**: se fossi collegato a R1 in SSH, cambiandogli l'indirizzo taglieresti la tua stessa sessione.

**Su R1.** La sottointerfaccia aveva `192.168.10.161`: la sposti sull'indirizzo reale e affidi `.161` al gruppo.

```
R1-OFFICINA# configure terminal
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.10
R1-OFFICINA(config-subif)# ip address 192.168.10.189 255.255.255.224
R1-OFFICINA(config-subif)# standby version 2
R1-OFFICINA(config-subif)# standby 10 ip 192.168.10.161
R1-OFFICINA(config-subif)# standby 10 priority 110
R1-OFFICINA(config-subif)# standby 10 preempt
R1-OFFICINA(config-subif)# end
```

**Su R2.** La porta fisica G0/0/1 va accesa (`no shutdown`) e resta senza indirizzo. Le sottointerfacce si creano come su R1 in L36 (`encapsulation dot1Q` con il numero della VLAN, la nativa 999 compresa); poi l'indirizzo reale e lo stesso gruppo, con lo stesso VIP.

```
R2-OFFICINA(config)# interface GigabitEthernet0/0/1.10
R2-OFFICINA(config-subif)# encapsulation dot1Q 10
R2-OFFICINA(config-subif)# ip address 192.168.10.190 255.255.255.224
R2-OFFICINA(config-subif)# standby version 2
R2-OFFICINA(config-subif)# standby 10 ip 192.168.10.161
R2-OFFICINA(config-subif)# end
```

Riga per riga:

- `standby version 2`: la versione si sceglie **per interfaccia**, e deve essere uguale sui due router;
- `standby 10 ip 192.168.10.161`: entra nel gruppo 10, con questo VIP. Su R2 potresti anche omettere l'indirizzo (`standby 10 ip`): lo imparerebbe dagli hello di R1 (è lo stato *Learn*). Scriverlo è più chiaro;
- `standby 10 priority 110`: R1 batte R2, che ha 100;
- `standby 10 preempt`: se R1 si riaccende dopo un guasto, si riprende il ruolo di attivo.

Per le altre VLAN ripeti le stesse righe con i valori di T-L42-03. Su R2 non serve né la priorità né il preempt: resta di riserva finché R1 è vivo.

Il tecnico ti fa copiare su R2 anche una riga che c'è già sulle sottointerfacce `.10`, `.20`, `.30` e `.50` di R1: `ip helper-address 192.168.10.233`. Serve a far arrivare le richieste DHCP dei client al mini-PC che dal giorno della migrazione distribuisce gli indirizzi. Come funziona lo vedrai in L43; per oggi basta l'idea: ciò che R1 fa per le VLAN deve saperlo fare anche R2, altrimenti si ferma con R1.

Da oggi, per entrare con SSH in un router preciso, usi il suo indirizzo **reale** (`192.168.10.237` per R1, `.238` per R2): al VIP risponde chi è attivo in quel momento.

**Il ragionamento in breve:** l'indirizzo che i PC conoscono diventa il VIP; ogni router ha il suo indirizzo reale; numero di gruppo, versione e VIP devono coincidere sui due router; la priorità decide chi è attivo, il preempt decide se lo ridiventa.

> **Errore tipico.** Configurare HSRP su R1 **senza** cambiare l'indirizzo della sottointerfaccia, cioè lasciando `192.168.10.161` come indirizzo reale di R1 e usandolo anche come VIP. In HSRP il VIP deve essere un indirizzo **diverso** da quelli reali dei router: questa configurazione è sbagliata. E finché `.161` è l'indirizzo di R1, sparisce con R1. Ordine giusto: prima l'indirizzo reale nuovo, poi il gruppo.

> **Sotto il cofano · e IPv6?** Qui rendi ridondante il gateway **IPv4**. Per IPv6 serve un gruppo HSRP versione 2 a parte, con un link-local virtuale come gateway. All'officina per ora non lo configuri: il gateway IPv6 resta R1 (`fe80::1`, L36) e R2 non ha IPv6. Se R1 si ferma, dentro l'officina si continua in IPv4.

> **Errore tipico.** Numeri di gruppo o versioni diverse sui due router. Se R1 usa il gruppo 10 e R2 il gruppo 11, i due non si sentono come membri dello stesso gruppo: **ciascuno** si crede solo e si candida ad attivo nel suo gruppo, con lo stesso VIP. Il segno tipico in `show standby brief` sono due *Active* con `Standby unknown`; nel log possono comparire avvisi di indirizzo duplicato.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a scrivere a memoria le righe di R1 per la VLAN 20, con gli indirizzi di T-L42-03.

---

<a id="l42_5"></a>
## 42.5 Leggere lo stato

Il comando che userai di più è `show standby brief`: una riga per gruppo.

```
R1-OFFICINA# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0/1.10  10   110 P Active  local           192.168.10.190  192.168.10.161
Gi0/0/1.20  20   110 P Active  local           192.168.10.206  192.168.10.193
Gi0/0/1.30  30   110 P Active  local           192.168.10.222  192.168.10.209
Gi0/0/1.40  40   110 P Active  local           192.168.10.126  192.168.10.1
Gi0/0/1.50  50   110 P Active  local           192.168.11.62   192.168.11.1
Gi0/0/1.60  60   110 P Active  local           192.168.11.94   192.168.11.65
Gi0/0/1.99  99   110 P Active  local           192.168.10.238  192.168.10.225
```

Come si legge, colonna per colonna:

- **Grp:** il numero del gruppo;
- **Pri:** la priorità **di questo** router;
- **P:** c'è la `P` se il preempt è attivo **su questo** router;
- **State:** lo stato di questo router nel gruppo;
- **Active** e **Standby:** chi sono gli altri. `local` vuol dire «io»; un indirizzo è l'indirizzo **reale** dell'altro router; `unknown` vuol dire che quel ruolo non è coperto da nessuno;
- **Virtual IP:** il VIP del gruppo.

Lo stesso comando su R2 mostra il gruppo dall'altro lato:

```
R2-OFFICINA# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0/1.10  10   100   Standby 192.168.10.189  local           192.168.10.161
Gi0/0/1.20  20   100   Standby 192.168.10.205  local           192.168.10.193
…
```

Per i dettagli di un gruppo c'è `show standby` (qui limitato alla VLAN 10):

```
R1-OFFICINA# show standby GigabitEthernet0/0/1.10
GigabitEthernet0/0/1.10 - Group 10 (version 2)
  State is Active
    2 state changes, last state change 00:41:07
  Virtual IP address is 192.168.10.161
  Active virtual MAC address is 0000.0c9f.f00a (MAC In Use)
    Local virtual MAC address is 0000.0c9f.f00a (v2 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 0.912 secs
  Preemption enabled
  Active router is local
  Standby router is 192.168.10.190, priority 100 (expires in 9.344 sec)
  Priority 110 (configured 110)
  Group name is "hsrp-Gi0/0/1.10-10" (default)
```

Qui ritrovi tutto ciò che hai visto in 42.3: la versione, il VIP, il MAC virtuale, i tempi 3 e 10, il preempt, le due priorità. La riga «expires in 9.344 sec» è il conto alla rovescia del tempo di hold per il router di riserva: ogni hello che arriva lo riporta a circa 10.

E dal lato dei PC? Sul PC di Marta, dopo il primo pacchetto verso Internet:

```
C:\> arp -a

Interfaccia: 192.168.10.175 --- 0xc
  Indirizzo Internet    Indirizzo fisico      Tipo
  192.168.10.161        00-00-0c-9f-f0-0a     dinamico
  192.168.10.170        00-d8-61-a4-01-70     dinamico
  …
```

Il gateway ha il **MAC virtuale**. Il PC non sa niente di R1 e R2.

<a id="cg-l42-01"></a>
**Caso guidato · CG-L42-01** · leggere un output di un'altra rete

Su un router di un'altra azienda leggi:

```
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/1       5    90    Standby 10.20.5.3       local           10.20.5.1
```

Completa.

1. Questo router ha priorità **____** ed è nello stato **____**.
2. Il router attivo ha l'indirizzo reale **____**; i PC usano come gateway **____**.
3. Il preempt su questo router è **____** (lo capisci dalla colonna **____**).
4. Se il gruppo usa la versione 1, il MAC virtuale è **____**.
5. La priorità dell'attivo non compare in questa riga, ma deve essere **____** di 90, oppure uguale con un indirizzo reale più alto, oppure l'attivo è arrivato prima e questo router, che non ha il preempt, non può togliergli il ruolo.

<details>
<summary>Riscontro</summary>

1. Priorità **90**, stato **Standby** (è il riserva).
2. Attivo **10.20.5.3**; gateway dei PC **10.20.5.1**, il VIP.
3. **Disattivato**: la colonna **P** è vuota.
4. Gruppo 5 = `05` in esadecimale: **`0000.0c07.ac05`**.
5. **Maggiore**. L'ultima possibilità è importante: senza preempt, chi è attivo resta attivo anche se un altro ha una priorità più alta. Per sapere la priorità dell'attivo usa `show standby`, che la mostra nella riga «Active router is…» quando l'attivo è un altro.

</details>

<a id="q-l42-04"></a>
**Ferma e prova · Q-L42-04** · *lettura di un output*

Su R2 leggi `Gi0/0/1.30  30  100    Active  local  unknown  192.168.10.209`. Che cosa è successo, molto probabilmente?

- **A.** Tutto normale: R2 è il riserva della VLAN 30.
- **B.** Il VIP della VLAN 30 è sbagliato.
- **C.** R2 ha il preempt e ha tolto il ruolo a R1, che è ancora acceso.
- **D.** R2 è attivo e non sente più R1 nella VLAN 30.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Lo stato è *Active*, non *Standby*.
- **B.** `192.168.10.209` è proprio il primo host della VLAN 30, il gateway previsto.
- **C.** Manca la `P`: R2 non ha il preempt. E anche con il preempt non toglierebbe il ruolo a R1, che ha priorità 110.
- **D.** Corretta: `local` come attivo e `unknown` come riserva vogliono dire che R2 è solo nel gruppo. R1 è spento, oppure non raggiunge la VLAN 30 (porta, trunk, sottointerfaccia), oppure ha un gruppo o una versione diversi.

</details>

---

<a id="l42_6"></a>
## 42.6 Il venerdì della prova

Tre settimane dopo, un altro venerdì, alle 18:00, a officina chiusa. Il tecnico ti propone di fare quello che a febbraio è successo per caso: spegnere R1 e guardare.

Dal portatile del tecnico, collegato a una porta del magazzino (VLAN 20), lanci un ping continuo verso il server del gestionale, nella VLAN 10. Il pacchetto deve passare per il gateway della VLAN 20, `.193`: è il caso che a febbraio si era fermato.

```
C:\> ping -t 192.168.10.170

Esecuzione di Ping 192.168.10.170 con 32 byte di dati:
Risposta da 192.168.10.170: byte=32 durata<1ms TTL=127
Risposta da 192.168.10.170: byte=32 durata<1ms TTL=127
Richiesta scaduta.
Richiesta scaduta.
Risposta da 192.168.10.170: byte=32 durata=1ms TTL=127
Risposta da 192.168.10.170: byte=32 durata<1ms TTL=127
…
```

Fra la seconda risposta e la prima richiesta scaduta, il tecnico stacca l'alimentazione di R1. Due richieste perse, una decina di secondi, poi tutto riprende. Che cosa è successo dietro le quinte?

<a id="f-l42-03"></a>
**Figura 42.3**

![R1 e R2 si scambiano messaggi hello. R1 si spegne; R2 aspetta il tempo di hold di 10 secondi, poi diventa attivo e manda un ARP gratuito con il MAC virtuale. Lo switch aggiorna la sua tabella e il traffico del portatile passa da R2. Quando R1 si riaccende, con priorità più alta e preempt, torna attivo.](../figure/L42/F-L42-03.svg)

Il failover di HSRP: R2 non sente più gli hello di R1, aspetta il tempo di hold, diventa attivo e annuncia il MAC virtuale con un ARP gratuito.

1. R1 si spegne: smette di mandare hello e di inoltrare. I pacchetti del portatile continuano ad andare al MAC virtuale, che per lo switch è ancora dietro la porta verso R1: si perdono.
2. R2 non sente più hello. Il suo tempo di hold scade (al massimo 10 secondi dall'ultimo hello ricevuto, quindi fra 7 e 10 secondi dopo il guasto).
3. R2 diventa **attivo** in tutti i gruppi e lo scrive nel log:

```
%HSRP-5-STATECHANGE: GigabitEthernet0/0/1.20 Grp 20 state Standby -> Active
```

4. R2 manda un **ARP gratuito** per il VIP con il MAC virtuale. Gli switch vedono quel MAC arrivare da un'altra porta e aggiornano la tabella MAC (L12). Il portatile non cambia niente: il suo gateway è sempre `.193` con lo stesso MAC.
5. Il traffico riprende attraverso R2.

Ora il tecnico ti chiede di aprire un sito dal portatile. Non va. E nemmeno la carrozzeria risponde. È un guasto della prova? No: è la **pianta della rete**. La scatoletta e il collegamento con la carrozzeria sono collegati **solo a R1** (F-L42-02). HSRP ha protetto il **primo salto**, il gateway delle VLAN; non può inventare un'uscita verso Internet che R2 non ha. Prima di parlarne con Marta, fai l'elenco onesto di che cosa va e che cosa no.

<a id="t-l42-04"></a>
**Tabella 42.4 · T-L42-04** · l'officina con R1 spento

| Servizio | Con R1 spento | Perché |
| --- | --- | --- |
| Gestionale, stampante, etichettatrice, telecamere sul monitor | **funzionano**, da tutte le VLAN | sono dentro l'officina, e il gateway lo fa R2 |
| Indirizzi ai client (DHCP) | **funziona** | il mini-PC sta nella VLAN 99, e R2 gli passa le richieste. Se il DHCP fosse **su R1**, si fermerebbe con lui: tienilo a mente per L43 |
| Nomi (DNS) | **fermo** | il server DNS è la scatoletta, dietro R1. Il gestionale si apre lo stesso, perché i programmi usano il suo indirizzo, non un nome |
| Internet e posta | **fermi** | l'unica uscita è su R1 |
| Carrozzeria | **isolata**: niente gestionale e niente Internet per Luca | il collegamento fra le sedi arriva solo a R1 |

È già molto più di quel venerdì di febbraio, ma non è «tutto». Una seconda uscita verso Internet, con un secondo provider, è un altro progetto: lo vedrai in [70.11](L70_bgp.md#l70_11).

Il tecnico riattacca l'alimentazione di R1. Dopo l'avvio (qualche minuto), R1 entra nei gruppi, sente R2 attivo con priorità 100 e, avendo priorità 110 e il **preempt**, si riprende il ruolo. Il ping, nel frattempo, perde di solito pochissimi pacchetti, o nessuno: questo passaggio è pianificato, e i due router se lo scambiano con un messaggio apposito invece di aspettare il tempo di hold. `show standby brief` su R1 torna come in 42.5.

> **Nel mondo reale · e se si guasta solo l'uscita?** Se si rompe il collegamento fra R1 e la scatoletta, R1 è vivo e resta attivo: il gateway funziona, ma porta il traffico verso un'uscita morta. HSRP può **seguire** (*track*) lo stato di un'interfaccia o di una route e abbassare la priorità del router quando l'uscita cade. Perché l'altro prenda il suo posto servono due cose: la priorità deve scendere **sotto** quella dell'altro, e l'altro deve avere il **preempt**. Senza preempt resterebbe di riserva, perché il primo router è ancora vivo e manda i suoi hello. All'officina non servirebbe, perché R2 non ha un'uscita sua; in una rete con due uscite è la regola. Un altro accorgimento comune è `standby 10 preempt delay minimum 60`: R1 aspetta un minuto dopo l'avvio prima di riprendersi il ruolo, per dare tempo al resto (routing, trunk) di essere pronto.

<a id="q-l42-05"></a>
**Ferma e prova · Q-L42-05** · *scelta singola*

Durante la prova, perché il portatile non deve rifare ARP per il suo gateway quando R2 diventa attivo?

- **A.** Perché R2 usa lo stesso IP virtuale e lo stesso MAC virtuale.
- **B.** Perché il portatile ha svuotato la tabella ARP durante il guasto.
- **C.** Perché R2 risponde con il suo MAC reale, che il portatile conosce già.
- **D.** Perché lo switch traduce il MAC di R1 in quello di R2.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: IP e MAC del gateway non cambiano, quindi la riga del portatile resta giusta; cambia solo il router che li usa.
- **B.** Il portatile non svuota niente: la riga del gateway resta e resta valida.
- **C.** Il MAC reale di R2 non compare mai nella tabella ARP dei PC per il VIP.
- **D.** Lo switch non traduce MAC: aggiorna la sua tabella, grazie all'ARP gratuito, con la nuova porta da cui arriva lo stesso MAC.

</details>

---

<a id="l42_7"></a>
## 42.7 VRRP e GLBP

**VRRP** fa lo stesso lavoro di HSRP, ma è uno **standard** dell'IETF: lo trovi anche su router e firewall di altre marche, e sugli apparati Cisco convive con HSRP. Le idee sono le stesse, con qualche nome e valore diverso.

- Il router di turno si chiama **master** (non *active*), gli altri **backup**.
- Il MAC virtuale è **`0000.5e00.01XX`**, con `XX` il numero del gruppo (in VRRP si chiama *VRID*, identificativo del router virtuale) in esadecimale. Gruppo 10: `0000.5e00.010a`.
- Il master manda un annuncio (*advertisement*) ogni **secondo**; i backup lo dichiarano morto dopo circa **3 secondi** e mezzo.
- Gli annunci non usano né TCP né UDP: viaggiano direttamente su IP (protocollo numero **112**) verso il multicast `224.0.0.18`.
- La priorità predefinita è **100**, come in HSRP. Ma il **preempt è attivo per impostazione predefinita**: il router con la priorità più alta torna master appena può.
- Il VIP può anche essere l'indirizzo **reale** di uno dei router: quel router si chiama *proprietario* (*owner*) dell'indirizzo, ha automaticamente priorità 255 ed è sempre master quando è vivo. HSRP non lo permette.

Se all'officina avessi scelto VRRP, la VLAN 10 su R1 sarebbe stata così:

```
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.10
R1-OFFICINA(config-subif)# ip address 192.168.10.189 255.255.255.224
R1-OFFICINA(config-subif)# vrrp 10 ip 192.168.10.161
R1-OFFICINA(config-subif)# vrrp 10 priority 110
```

Niente `preempt`: c'è già. E la verifica:

```
R1-OFFICINA# show vrrp brief
Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
Gi0/0/1.10         10  110 3570       Y  Master  192.168.10.189  192.168.10.161
```

- **Pri** 110 e **State** *Master*: è R1 a rispondere per il VIP;
- **Time** 3570 è il tempo, in millisecondi, dopo il quale un backup considera morto il master: tre annunci persi più un piccolo margine che dipende dalla priorità (più è alta, più è breve). Su R2, con priorità 100, leggeresti 3609;
- **Own** vuota: R1 non è il proprietario del VIP (il suo indirizzo reale è `.189`);
- **Pre** `Y`: preempt attivo;
- **Master addr** è l'indirizzo reale del master, **Group addr** il VIP.

> **Sotto il cofano · due sintassi per VRRP.** Le righe `vrrp 10 ip …` sono la sintassi classica (VRRP versione 2). Le versioni recenti di IOS XE offrono anche **VRRPv3** (che supporta IPv6), con una sintassi diversa: si attiva con `fhrp version vrrp v3` e poi si configura il gruppo con `vrrp 10 address-family ipv4`. Anche l'output di `show vrrp brief` cambia un po': c'è una colonna in più, `A-F` (la famiglia di indirizzi, `IPv4` o `IPv6`), e lo stato è scritto in maiuscolo (`MASTER`, `BACKUP`). Il significato è lo stesso; all'esame conta il concetto. Anche i nomi si muovono: lo standard più recente (RFC 9568, 2024) chiama *active router* quello che i comandi di IOS e i libri chiamano *master*.

<a id="q-l42-06"></a>
**Ferma e prova · Q-L42-06** · *lettura di un output*

Su un router di un'altra azienda leggi:

```
Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
Gi0/1              20  120 3531       Y  Backup  10.30.20.2      10.30.20.1
```

Quale conclusione è giusta?

- **A.** Questo router sta facendo da gateway per i PC.
- **B.** Il preempt è spento, quindi questo router resta di riserva.
- **C.** Il master è `10.30.20.2` e ha una priorità di almeno 120.
- **D.** Il VIP `10.30.20.1` è l'indirizzo reale di questo router.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Lo stato è *Backup*: il gateway lo fa il master.
- **B.** La colonna **Pre** dice `Y`: il preempt è attivo, com'è predefinito in VRRP.
- **C.** Corretta: con il preempt attivo, questo router (priorità 120) si prenderebbe il ruolo se il master avesse una priorità più bassa. Se resta *Backup*, il master ha una priorità più alta oppure uguale: a parità di priorità un backup non toglie il ruolo al master.
- **D.** La colonna **Own** è vuota: questo router non è il proprietario del VIP.

</details>

**GLBP**, solo per riconoscerlo. HSRP e VRRP lasciano il router di riserva a guardare: lavora uno solo per gruppo. **GLBP**, di Cisco, fa lavorare tutti: un router del gruppo, l'**AVG** (*Active Virtual Gateway*), risponde alle richieste ARP per il VIP dando a PC diversi MAC virtuali diversi, ciascuno di un router diverso (gli **AVF**, *Active Virtual Forwarder*, fino a quattro). Così il traffico si **divide** fra i router. I suoi MAC virtuali cominciano per `0007.b400`. Con HSRP e VRRP si ottiene un effetto simile in modo più grossolano: più gruppi, con un attivo diverso per ciascuno (per esempio R1 attivo per le VLAN 10 e 30, R2 per la 20).

<a id="t-l42-05"></a>
**Tabella 42.5 · T-L42-05** · i tre FHRP a confronto

| | HSRP | VRRP | GLBP |
| --- | --- | --- | --- |
| Di chi | Cisco | standard IETF | Cisco |
| Ruoli | *active* / *standby* | *master* / *backup* | AVG e fino a 4 AVF |
| MAC virtuale | `0000.0c07.acXX` (v1), `0000.0c9f.fXXX` (v2) | `0000.5e00.01XX` | `0007.b400.XXYY` |
| Messaggi | hello ogni 3 s, hold 10 s; UDP 1985 | annuncio ogni 1 s; IP protocollo 112 | hello ogni 3 s, hold 10 s |
| Multicast | `224.0.0.2` (v1), `224.0.0.102` (v2) | `224.0.0.18` | `224.0.0.102` |
| Priorità predefinita | 100 | 100 | 100 |
| Preempt predefinito | **disattivato** | **attivo** | disattivato (per l'AVG) |
| VIP uguale a un indirizzo reale | no | sì (proprietario, priorità 255) | usa un indirizzo diverso |
| Divisione del carico in un gruppo | no | no | **sì** |

> **All'esame.** Le domande tipiche: quale protocollo è standard (VRRP), quale divide il carico in un solo gruppo (GLBP), i nomi dei ruoli, i MAC virtuali da riconoscere, priorità predefinita 100 e chi ha il preempt attivo di default (VRRP). Attento ai nomi incrociati: *active/standby* sono di HSRP, *master/backup* di VRRP.

---

<a id="l42_8"></a>
## 42.8 Laboratorio: HSRP in Packet Tracer

<a id="a-l42-01"></a>
**Attività · A-L42-01** · due router, un gateway

Costruisci una versione ridotta della rete dell'officina: una sola VLAN, senza sottointerfacce, così ti concentri su HSRP. File proposto: `L42_hsrp.pkt`.

1. **Gli apparati.** Due router **ISR4331** (`R1-OFFICINA`, `R2-OFFICINA`), due switch **2960** (`SW-LAN` e `SW-SERVER`), due PC (`PC-MARTA` e `PC-MAGAZZINO`) e un **Server-PT** (`SERVER`).
2. **I cavi.** Lato PC: R1 G0/0/1 → SW-LAN Fa0/24; R2 G0/0/1 → SW-LAN Fa0/23; i due PC su Fa0/1 e Fa0/2. Lato server: R1 G0/0/2 → SW-SERVER Fa0/24; R2 G0/0/2 → SW-SERVER Fa0/23; il server su Fa0/1. La G0/0/2 dell'ISR4331 è un alloggiamento SFP: prima del cavo monta in ciascun router un modulo **GLC-T**, a router spento, come in [A-L35-02](L35_primo_router.md#a-l35-02). Lascia le porte degli switch nella VLAN 1: oggi le VLAN non contano.
3. **Gli indirizzi degli host.** `PC-MARTA` `192.168.10.175/27`, `PC-MAGAZZINO` `192.168.10.176/27`, gateway `192.168.10.161`. `SERVER` `172.16.1.10/24`, gateway `172.16.1.1`. Anche il server ha bisogno di un gateway che non muoia: lo proteggerai con un secondo gruppo.
4. **R1.** In CLI, `interface GigabitEthernet0/0/1`: `ip address 192.168.10.189 255.255.255.224`, `standby version 2`, `standby 10 ip 192.168.10.161`, `standby 10 priority 110`, `standby 10 preempt`, `no shutdown`. Poi `interface GigabitEthernet0/0/2`: `ip address 172.16.1.2 255.255.255.0`, `standby version 2`, `standby 1 ip 172.16.1.1`, `standby 1 priority 110`, `standby 1 preempt`, `no shutdown`.
5. **R2.** `interface GigabitEthernet0/0/1`: `ip address 192.168.10.190 255.255.255.224`, `standby version 2`, `standby 10 ip 192.168.10.161`, `no shutdown`. `interface GigabitEthernet0/0/2`: `ip address 172.16.1.3 255.255.255.0`, `standby version 2`, `standby 1 ip 172.16.1.1`, `no shutdown`.
6. **Verifica.** Aspetta che i collegamenti siano verdi (usa *Fast Forward Time*), poi `show standby brief` su entrambi i router. Da `PC-MARTA`: `ping 172.16.1.10`, poi `arp -a`.
7. **Il guasto.** Prima salva su tutti e due i router con `copy running-config startup-config`: in Packet Tracer, quando spegni un router, la configurazione non salvata si perde. Poi lancia `ping -t 172.16.1.10` da `PC-MARTA`. Spegni R1 dalla scheda *Physical* (interruttore di alimentazione). Guarda il ping e `show standby brief` su R2. Poi riaccendi R1 e guarda di nuovo, dopo l'avvio.

<details>
<summary>Che cosa aspettarsi</summary>

- Al punto 6: su R1 due righe *Active* con `P` e priorità 110, riserva `192.168.10.190` per il gruppo 10 e `172.16.1.3` per il gruppo 1; su R2 due righe *Standby*. Il ping riesce; in `arp -a` il gateway `192.168.10.161` ha il MAC `0000.0c9f.f00a`.
- Al punto 7: qualche risposta persa (in Packet Tracer il tempo scorre in modo approssimato: possono essere più o meno di due), poi il ping riprende. Su R2: *Active* in entrambi i gruppi, riserva `unknown`. Dopo l'avvio di R1, R1 torna *Active* (preempt) e R2 *Standby*. Se il ping non riprende, controlla il gruppo 1: senza di lui le risposte del server andrebbero a un gateway spento.
- In alternativa puoi simulare il guasto con `shutdown` su G0/0/1 **e** G0/0/2 di R1: anche così R2 diventa attivo. C'è però una differenza: chi viene spento con `shutdown` può avvisare che lascia il ruolo (messaggio **Resign**), e allora R2 subentra subito, senza aspettare il tempo di hold. Per vedere l'attesa, togli l'alimentazione.
- In Packet Tracer il laboratorio si fa con HSRP. L'ISR4331 di Packet Tracer non ha i comandi di **VRRP** né di **GLBP**. VRRP è fra le novità della versione 9.2, ma solo su alcuni apparati, come lo switch C9200L: puoi provarlo lì, ma non serve per questa attività. Un dettaglio: `standby version 2` può comparire in `show running-config` anche se non l'hai scritto. Su un apparato vero, invece, senza quella riga resti alla versione 1. Il formato degli output può differire un po' da quello di IOS XE mostrato nella lezione.

</details>

<a id="a-l42-02"></a>
**Attività · A-L42-02** · variante senza istruzioni

Riprendi il file di A-L42-01. Senza guardare i passi:

1. rendi **R2** l'attivo e R1 il riserva nel gruppo 10, **senza** spegnere niente e senza togliere il preempt a R1;
2. poi cambia idea: vuoi che il ruolo di attivo passi da un router all'altro **solo** in caso di guasto. Chi è attivo deve restarlo anche quando l'altro torna, qualunque sia la sua priorità. Trova la combinazione di priorità e preempt che dà questo comportamento, e prova che funziona.

<details>
<summary>Che cosa aspettarsi</summary>

1. Basta dare a R2 una priorità **più alta** di 110 **e** il preempt (per esempio `standby 10 priority 120` e `standby 10 preempt` su R2): R2 si prende il ruolo subito. Senza il preempt su R2, la priorità alta da sola non basta, perché R1 è già attivo.
2. Lo scopo è: «chi è attivo resta attivo». Togli il preempt **a tutti e due** (`no standby 10 preempt`). Allora il ruolo cambia solo con un guasto: se R2 è attivo e si guasta, R1 diventa attivo e ci resta anche quando R2 torna, nonostante la priorità più bassa. È il comportamento predefinito di HSRP. Lo verifichi con `shutdown` e `no shutdown` su G0/0/1 **e** G0/0/2 dello stesso router, a turno. Se spegni solo G0/0/1 del router attivo nel gruppo 1 (all'inizio è R1), il ping verso il server si ferma: nel gruppo 1 quel router resta attivo e riceve le risposte, ma non ha più la strada verso i PC. È il caso per cui esiste il *track* di 42.6.

</details>

<a id="ct-l42-01"></a>
**Caso tuo · CT-L42-01** · il gateway della biblioteca

La **Biblioteca civica di Montefiore** (un caso inventato) ha due router Cisco e due VLAN: **10** (sala lettura, `10.8.10.0/24`) e **20** (uffici, `10.8.20.0/24`). Il responsabile vuole:

- il primo host di ogni rete come gateway;
- i router reali sugli **ultimi due host**;
- il router A attivo per la VLAN 10 e il router B attivo per la VLAN 20, così i due router lavorano entrambi; ciascuno deve riprendersi il proprio ruolo quando torna;
- HSRP versione 1, gruppo uguale alla VLAN.

Scrivi per ciascuna VLAN: VIP, indirizzi reali, MAC virtuale, e le righe `standby` del router A e del router B.

<details>
<summary>Soluzione</summary>

| VLAN | VIP | Router A | Router B | MAC virtuale (v1) |
| --- | --- | --- | --- | --- |
| 10 | `10.8.10.1` | `10.8.10.253` | `10.8.10.254` | `0000.0c07.ac0a` |
| 20 | `10.8.20.1` | `10.8.20.253` | `10.8.20.254` | `0000.0c07.ac14` |

**Router A**, interfaccia della VLAN 10: `standby 10 ip 10.8.10.1`, `standby 10 priority 110`, `standby 10 preempt`. Interfaccia della VLAN 20: `standby 20 ip 10.8.20.1` (priorità predefinita 100), `standby 20 preempt`.

**Router B**, VLAN 10: `standby 10 ip 10.8.10.1`, `standby 10 preempt`. VLAN 20: `standby 20 ip 10.8.20.1`, `standby 20 priority 110`, `standby 20 preempt`.

Non serve `standby version`: la versione 1 è la predefinita. Il preempt va su **entrambi** i router, ma conta solo per chi ha la priorità più alta in quel gruppo: «ciascuno deve riprendersi il proprio ruolo». Una buona risposta spiega anche il limite: se un router si guasta, l'altro porta da solo **tutte e due** le VLAN, quindi ciascun router deve essere dimensionato per l'intero traffico.

</details>

---

<a id="l42_9"></a>
## 42.9 Spiegalo con parole tue

<a id="e-l42-01"></a>
**Spiegalo con parole tue · E-L42-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, che cosa è successo durante la prova del venerdì: perché il gestionale ha continuato a funzionare da magazzino, perché Internet no, e perché i computer non si sono accorti di niente. Usa le parole gateway, indirizzo virtuale e uscita.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che i computer usano come **gateway** un indirizzo che non appartiene a un router preciso (**indirizzo virtuale**), e che R2 l'ha preso quando R1 si è spento;
- spiega che per questo i computer non hanno dovuto cambiare niente;
- spiega che l'**uscita** verso Internet e la carrozzeria è collegata solo a R1, quindi con R1 spento resta chiusa.

**Esempio:** «I computer non parlano con un router preciso: parlano con un "indirizzo di servizio" che i due router si passano, come il numero del centralino che squilla sul telefono di chi è di turno. Venerdì R1 si è spento, R2 se n'è accorto in pochi secondi e ha preso il numero. Il magazzino ha continuato ad aprire il gestionale, e nessuno ha dovuto toccare i computer. Internet invece si è fermato, perché il cavo verso il provider arriva solo a R1: R2 sa fare da centralino, ma non ha una linea esterna sua.»

</details>

---

<a id="l42_r2"></a>
## Riepilogo

- Il **gateway** dei PC è un punto unico di guasto: i PC ne conoscono uno e non lo cambiano da soli. Un **FHRP** fa sì che più router presentino un **router virtuale** (IP e MAC virtuali), servito da uno di loro alla volta.
- **HSRP** (Cisco): gruppo, **VIP**, **MAC virtuale** `0000.0c07.acXX` (v1, gruppi 0–255) o `0000.0c9f.fXXX` (v2, gruppi 0–4095); router **attivo** e **di riserva**; stati Initial, Learn, Listen, Speak, Standby, Active.
- Valori predefiniti di HSRP: **priorità 100** (vince la più alta, poi l'IP reale più alto); **preempt disattivato**; **hello 3 s, hold 10 s**; UDP 1985, multicast `224.0.0.2` (v1) o `224.0.0.102` (v2).
- Configurazione: indirizzo reale sull'interfaccia, poi `standby version 2`, `standby N ip VIP`, `standby N priority`, `standby N preempt`. Versione, gruppo e VIP uguali sui due router.
- Verifica: `show standby brief` (Grp, Pri, P, State, Active, Standby, Virtual IP), `show standby` per i dettagli.
- **Failover:** il riserva non sente hello per il tempo di hold, diventa attivo e manda un **ARP gratuito**; i PC non cambiano niente. Con il **preempt**, il router con priorità più alta si riprende il ruolo. Un FHRP protegge il **primo salto**, non ciò che esiste su un solo router: un'uscita, un collegamento, un servizio.
- **VRRP** (standard): **master/backup**, MAC `0000.5e00.01XX`, annunci ogni 1 s, IP protocollo 112 verso `224.0.0.18`, priorità 100, **preempt attivo** di default, il VIP può essere un indirizzo reale (proprietario, 255). `show vrrp brief`.
- **GLBP** (Cisco): divide il carico di un gruppo fra più router (AVG e AVF), MAC `0007.b400.XXYY`.

---

<a id="l42_v"></a>
## 42.10 Verifica della lezione

Undici domande; le ultime quattro ripassano L20, L36, L37 e L14. Annota la sicurezza, poi controlla nel paragrafo 42.11.

<a id="v-l42-01"></a>
### V-L42-01 · scelta singola

Con le impostazioni predefinite di HSRP, quali sono la priorità e lo stato del preempt?

- **A.** Priorità 100, preempt attivo.
- **B.** Priorità 255, preempt disattivato.
- **C.** Priorità 100, preempt disattivato.
- **D.** Priorità 0, preempt attivo.

<a id="v-l42-02"></a>
### V-L42-02 · lettura di un output

Su R2 leggi:

```
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0/1.99  99   100   Standby 192.168.10.237  local           192.168.10.225
```

Quale indirizzo usano gli switch come gateway nella VLAN 99, quale router lo serve in questo momento e con quale MAC, se il gruppo usa la versione 2?

<a id="v-l42-03"></a>
### V-L42-03 · calcolo

Calcola il MAC virtuale del gruppo 30 in HSRP versione 1, in HSRP versione 2 e in VRRP.

<a id="v-l42-04"></a>
### V-L42-04 · scelta multipla (più risposte giuste)

Quali affermazioni sono vere per **VRRP**? Seleziona tutte le risposte corrette.

- **A.** Divide il traffico di un gruppo fra tutti i router.
- **B.** Nell'output di `show vrrp brief` il router che inoltra il traffico compare come *Active*.
- **C.** Il preempt è attivo per impostazione predefinita.
- **D.** Il VIP può coincidere con l'indirizzo reale di uno dei router.
- **E.** È uno standard aperto, non solo di Cisco.

<a id="v-l42-05"></a>
### V-L42-05 · riordino

R1 (attivo, priorità 110, preempt) si spegne e poi si riaccende. Metti in ordine gli eventi.

- **A.** R2 manda un ARP gratuito con il MAC virtuale.
- **B.** R1 torna attivo grazie al preempt.
- **C.** R2 smette di ricevere hello da R1.
- **D.** Scade il tempo di hold e R2 diventa attivo.
- **E.** R1 si riaccende e rientra nel gruppo con priorità 110.

<a id="v-l42-06"></a>
### V-L42-06 · trova l'errore

Dopo la configurazione, `show standby brief` mostra *Active* sia su R1 sia su R2 per la VLAN 20, e il log segnala un indirizzo duplicato. Le righe sono:

```
R1: interface GigabitEthernet0/0/1.20
     ip address 192.168.10.205 255.255.255.240
     standby version 2
     standby 20 ip 192.168.10.193
     standby 20 priority 110
     standby 20 preempt
R2: interface GigabitEthernet0/0/1.20
     ip address 192.168.10.206 255.255.255.240
     standby version 2
     standby 2 ip 192.168.10.193
```

Trova l'errore e correggilo.

<a id="v-l42-07"></a>
### V-L42-07 · vero o falso, con motivazione

«All'officina, con HSRP configurato, se si guasta il collegamento fra R1 e la scatoletta il traffico verso Internet passa automaticamente da R2.»

<a id="v-l42-08"></a>
### V-L42-08 · ripasso L20 · scelta singola

Un ARP gratuito è…

- **A.** una richiesta ARP per il proprio indirizzo, mandata a tutti.
- **B.** una risposta ARP mandata senza costo da un router del provider.
- **C.** una richiesta ARP per l'indirizzo del gateway.
- **D.** una risposta ARP mandata a un indirizzo multicast.

<a id="v-l42-09"></a>
### V-L42-09 · ripasso L36 · scelta singola

Sulla sottointerfaccia `GigabitEthernet0/0/1.20` di R2 manca la riga `encapsulation dot1Q 20`. Che cosa succede al gruppo HSRP 20?

- **A.** Nulla: HSRP funziona anche senza.
- **B.** I frame della VLAN 20 arrivano a R2 senza tag e HSRP funziona lo stesso.
- **C.** R2 diventa attivo nella VLAN 1.
- **D.** R2 resta fuori dalla VLAN 20, e R1 resta senza un riserva.

<a id="v-l42-10"></a>
### V-L42-10 · ripasso L37 · scelta singola

Una route statica *floating* serve a…

- **A.** dividere il traffico fra due uscite in parti uguali.
- **B.** offrire una strada di riserva, che entra in tabella solo se cade la principale.
- **C.** sostituire HSRP sul gateway dei PC.
- **D.** raggiungere un host preciso con prefisso /32.

<a id="v-l42-11"></a>
### V-L42-11 · ripasso L14 · scelta singola

Gli hello di HSRP versione 2 vanno a `224.0.0.102`. Che tipo di indirizzo è?

- **A.** Un indirizzo privato.
- **B.** Un indirizzo di broadcast.
- **C.** Un indirizzo multicast.
- **D.** Un indirizzo APIPA, che il dispositivo si dà da solo.

---

<a id="l42_s"></a>
## 42.11 Soluzioni ragionate

<a id="s-v-l42-01"></a>
### Soluzione V-L42-01

**Risposta corretta: C.**

- **A.** Il preempt attivo di default è di VRRP, non di HSRP.
- **B.** 255 è il massimo, e in VRRP è la priorità del proprietario del VIP.
- **C.** Corretta.
- **D.** La priorità predefinita è 100, e il preempt va attivato a mano.

Rileggi [42.3](#l42_3).

<a id="s-v-l42-02"></a>
### Soluzione V-L42-02

Il gateway della VLAN 99 è il VIP **`192.168.10.225`**. In questo momento lo serve il router attivo, con indirizzo reale **`192.168.10.237`**, cioè **R1** (R2 è *Standby*). Il MAC, gruppo 99 in versione 2: 99 = `063` in esadecimale, quindi **`0000.0c9f.f063`**. Rileggi [42.5](#l42_5).

<a id="s-v-l42-03"></a>
### Soluzione V-L42-03

30 = 1 × 16 + 14 = `1e` in esadecimale.

- HSRP v1: **`0000.0c07.ac1e`**;
- HSRP v2: **`0000.0c9f.f01e`**;
- VRRP: **`0000.5e00.011e`**.

Rileggi [42.3](#l42_3) e [L05](L05_esadecimale.md).

<a id="s-v-l42-04"></a>
### Soluzione V-L42-04

**Risposte corrette: C, D, E.**

- **A.** Questo lo fa GLBP. Con VRRP lavora solo il master del gruppo.
- **B.** Nei comandi di IOS compare come *Master*; *Active* è lo stato di HSRP. (Lo standard più recente, RFC 9568, usa *active router*, ma i comandi della lezione no.)
- **C.** Corretta.
- **D.** Corretta: quel router è il proprietario, con priorità 255.
- **E.** Corretta: è dell'IETF.

Rileggi [42.7](#l42_7).

<a id="s-v-l42-05"></a>
### Soluzione V-L42-05

**Ordine corretto: C, D, A, E, B.**

R2 smette di sentire R1, aspetta il tempo di hold, diventa attivo e annuncia il MAC virtuale; poi R1 torna e, con priorità più alta e preempt, si riprende il ruolo. Rileggi [42.6](#l42_6).

<a id="s-v-l42-06"></a>
### Soluzione V-L42-06

Su R2 il gruppo è **`2`** invece di **`20`**. I due router sono in gruppi diversi, non si considerano a vicenda, e ciascuno si fa attivo per lo stesso VIP: da qui il duplicato. Correzione su R2: `no standby 2 ip 192.168.10.193` e `standby 20 ip 192.168.10.193`. Versione e VIP sono già uguali. Rileggi l'errore tipico in [42.4](#l42_4).

<a id="s-v-l42-07"></a>
### Soluzione V-L42-07

**Falso.** R1 resta vivo nelle VLAN e quindi resta **attivo**: i PC continuano a consegnargli il traffico, che non ha più un'uscita. E anche se R2 diventasse attivo, all'officina R2 **non ha** un collegamento verso la scatoletta. Nelle reti con due uscite si usa il **tracciamento** dell'interfaccia per abbassare la priorità dell'attivo sotto quella dell'altro router quando l'uscita cade; l'altro deve avere il **preempt**, altrimenti resta di riserva. Rileggi [42.6](#l42_6).

<a id="s-v-l42-08"></a>
### Soluzione V-L42-08

**Risposta corretta: A.**

- **A.** Corretta: annuncia a tutti la corrispondenza IP–MAC. È il meccanismo che il nuovo attivo usa per aggiornare le tabelle degli switch.
- **B.** «Gratuito» vuol dire «non richiesto», non «senza costo».
- **C.** Una richiesta per il gateway è un ARP normale.
- **D.** ARP non usa indirizzi multicast: l'ARP gratuito viaggia in broadcast.

Rileggi [20.6 in L20](L20_arp.md#l20_6).

<a id="s-v-l42-09"></a>
### Soluzione V-L42-09

**Risposta corretta: D.**

- **A.** Senza incapsulamento la sottointerfaccia non appartiene a nessuna VLAN.
- **B.** I frame della VLAN 20 sul trunk portano il tag 20: senza `encapsulation dot1Q 20` nessuna sottointerfaccia li accetta.
- **C.** Una sottointerfaccia senza incapsulamento non finisce in automatico nella VLAN 1.
- **D.** Corretta: è `encapsulation dot1Q 20` a legare la sottointerfaccia alla VLAN 20, e va scritto prima dell'indirizzo IP. Senza, gli hello dei due router non si incontrano e il gruppo 20 ha solo R1 (riserva `unknown`).

Rileggi [36.3 in L36](L36_inter_vlan.md#l36_3).

<a id="s-v-l42-10"></a>
### Soluzione V-L42-10

**Risposta corretta: B.**

- **A.** Una floating non divide il carico: resta fuori dalla tabella finché la principale è presente.
- **B.** Corretta: ha una distanza amministrativa più alta della principale, e per questo di solito resta fuori dalla tabella.
- **C.** La floating protegge una **strada** del router, HSRP il **gateway** dei PC: sono due livelli diversi di ridondanza.
- **D.** Quella è una route host.

Rileggi [37.7 in L37](L37_statiche_ipv4.md#l37_7).

<a id="s-v-l42-11"></a>
### Soluzione V-L42-11

**Risposta corretta: C.**

- **A.** I privati sono 10/8, 172.16/12 e 192.168/16.
- **B.** Il broadcast limitato è `255.255.255.255`.
- **C.** Corretta: da 224 a 239 nel primo ottetto è multicast; `224.0.0.x` è riservato ai protocolli della rete locale e non attraversa i router.
- **D.** Gli indirizzi APIPA sono in `169.254.0.0/16`.

Rileggi [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

---

<a id="l42_k"></a>
## 42.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L42-01 | Che problema risolve un FHRP? | Il gateway come punto unico di guasto: più router presentano un router virtuale |
| K-L42-02 | MAC virtuale di HSRP v1 e v2? | `0000.0c07.acXX` (v1, gruppi 0–255); `0000.0c9f.fXXX` (v2, gruppi 0–4095) |
| K-L42-03 | MAC virtuale di VRRP? | `0000.5e00.01XX` |
| K-L42-04 | Priorità e preempt predefiniti in HSRP? | 100; preempt disattivato |
| K-L42-05 | Tempi predefiniti di HSRP? | Hello 3 s, hold 10 s |
| K-L42-06 | Stati di HSRP? | Initial, Learn, Listen, Speak, Standby, Active |
| K-L42-07 | Chi vince l'elezione HSRP a parità di priorità? | L'indirizzo IP reale più alto |
| K-L42-08 | Ruoli in VRRP e preempt predefinito? | Master e backup; preempt attivo |
| K-L42-09 | Quale FHRP divide il carico in un solo gruppo? | GLBP (AVG e fino a 4 AVF) |
| K-L42-10 | Comandi di verifica? | `show standby brief`, `show standby`; `show vrrp brief` |

---

<a id="l42_f"></a>
## Fonti della lezione

- T. Li e altri, *Cisco Hot Standby Router Protocol (HSRP)*, RFC 2281, 1998 (informativo: descrive la versione 1; VIP diverso dagli indirizzi reali, messaggio Resign).
- S. Nadas (a cura di), *Virtual Router Redundancy Protocol (VRRP) Version 3 for IPv4 and IPv6*, RFC 5798, 2010, sostituita da RFC 9568, 2024; R. Hinden (a cura di), *VRRP*, RFC 3768, 2004 (versione 2).
- Cisco, *Network Services Configuration Guide, Cisco IOS XE 17.x*, e *Cisco IOS First Hop Redundancy Protocols Command Reference* (HSRP versione 2, MAC virtuali, tempi, preempt, `show standby`; VRRP e VRRPv3; GLBP).
- Cisco Packet Tracer, guida in linea della versione 9.2: protocolli supportati (HSRP; VRRP fra le novità; GLBP non nominato), <https://tutorials.ptnetacad.net/help/default/whatsNew.htm>, e domande frequenti su `standby version 2`, <https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm>.
- Cisco Packet Tracer, guida in linea della versione 9.2, elenchi dei comandi: ISR4331, <https://tutorials.ptnetacad.net/help/default/commandReference/4331_universal_security_16.6.4.html>.
- Cisco Packet Tracer, guida in linea della versione 9.2, elenco dei comandi del C9200L (`vrrp`): <https://tutorials.ptnetacad.net/help/default/commandReference/9200l_cat9k_lite_17_12_5.html>.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 3.4.

Gli output di IOS XE sono ricostruiti per questa rete e abbreviati; l'allineamento delle colonne e alcuni campi possono variare fra versioni. I numeri del portatile e del server (TTL, tempi) sono d'esempio. La Biblioteca civica di Montefiore è un caso inventato.

---

[← Lezione 41 · OSPFv3 per IPv6](L41_ospfv3.md) · [Indice](../README.md#indice) · [Lezione 43 · DHCPv4 →](L43_dhcpv4.md)
