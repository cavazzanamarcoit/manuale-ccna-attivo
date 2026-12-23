<a id="l35"></a>
# Lezione 35 · Primo router e collegamenti L3

*Parte V · Trovare la strada*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti, laboratorio compreso. La pausa naturale è dopo il paragrafo 35.4. |
| **Ti serve** | Packet Tracer e il quaderno. |
| **Prima di questa lezione** | [L24 Cisco IOS](L24_ios.md#l24_4) (modalità, `configure terminal`, salvare la configurazione), [L26 Interfacce](L26_interfacce.md#l26_3) (stato delle interfacce), [L34 Come decide un router](L34_router_decide.md) (route `C` e `L`). Utili anche [L19](L19_ipv6_prefissi.md) (link-local e SLAAC) e [L09](L09_rame.md) (cavi dritti e incrociati). |
| **Esame CCNA v2.0** | 2.1.a: configurare e verificare interfacce fisiche di livello 3 (indirizzi IPv4 e IPv6, stato, descrizione). È la base pratica di tutta la Parte V. |

**Alla fine di questa lezione saprai:**

1. riconoscere le interfacce di un router Cisco e il loro nome, e sapere che nascono **spente**;
2. configurare un'interfaccia con `description`, `ip address`, `ipv6 address` e `no shutdown`, e attivare il routing IPv6 con `ipv6 unicast-routing`;
3. leggere `show ip interface brief` e `show ipv6 interface brief`, e capire dalle colonne di stato dove sta il guasto;
4. spiegare quando nascono e quando spariscono le route **connesse** e **locali**;
5. collegare un router a uno switch e dare ai PC il router come gateway.

---

<a id="l35_1"></a>
## 35.1 Il problema di oggi: collegare la LAN al provider

Da oggi il tecnico ti lascia la tastiera anche del router. Lui si siede accanto al banco di prova, con il caffè.

> «Il router ha tre porte. La G0/0/0 andrà alla scatoletta del provider: è la strada verso Internet. La G0/0/1 va allo switch dell'ufficio: è la strada verso la LAN. La G0/0/2 la teniamo per la seconda sede, la carrozzeria a cui pensa Marta. Oggi accendiamo le prime due. Per le VLAN tutte insieme aspettiamo la prossima volta: oggi il router lo colleghiamo solo all'ufficio.»

Per la scatoletta, il tecnico ha già parlato con il provider: il giorno della migrazione (L37) la scatoletta riceverà l'indirizzo `192.168.10.246` su un piccolo **collegamento di transito**, la rete `192.168.10.244/30` del blocco libero del piano di L17, e il router avrà `.245`. Fino ad allora, sul banco, al posto della scatoletta c'è il portatile del tecnico, configurato con `192.168.10.246/30`.

> «Ricorda: il banco non va collegato alla rete vecchia. Lì la scatoletta ha `192.168.10.1/24`, che copre tutti gli indirizzi che usiamo qui: farebbe un pasticcio.»

Anche il server del gestionale vero resta al suo posto, nella rete vecchia. Sul banco ne fa la parte un computer di prova, collegato alla Fa0/5 di `SW1-UFFICIO`, con l'indirizzo che il server avrà dopo la migrazione: `192.168.10.170`. In questa lezione e nella prossima, «il server» è lui.

Colleghi il cavo fra la G0/0/1 del router e la porta Fa0/24 di `SW1-UFFICIO`, che avete appena tolto dal parcheggio di L29 e riacceso (i comandi sono in 35.7). Configuri l'indirizzo sul router e guardi la spia della porta. Resta spenta.

<a id="l35_p"></a>
### Prova a indovinare

<a id="p-l35-01"></a>
**Prova a indovinare · P-L35-01** · *previsione*

Hai appena scritto, su un router nuovo, l'indirizzo IP dell'interfaccia G0/0/1, e il cavo verso lo switch è collegato. Che cosa dice `show ip interface brief` per G0/0/1?

- **A.** `up` e `up`: indirizzo e cavo ci sono, quindi funziona.
- **B.** `administratively down` e `down`: l'interfaccia è spenta.
- **C.** `up` e `down`: il cavo c'è, ma manca il protocollo di routing.
- **D.** `down` e `down`: lo switch rifiuta il router finché non configuri un trunk.

<a id="p-l35-02"></a>
**Prova a indovinare · P-L35-02** · *previsione*

Quando G0/0/1 funziona, con `192.168.10.161/27`, quali righe compaiono nella tabella di routing, senza che tu scriva altro?

- **A.** Solo `C 192.168.10.160/27`.
- **B.** Nessuna: le route compaiono solo con un protocollo di routing o con una statica.
- **C.** `C 192.168.10.0/24`, perché la rete dell'officina è un `/24`.
- **D.** `C 192.168.10.160/27` e `L 192.168.10.161/32`.

Le risposte arriveranno nei paragrafi 35.2 e 35.5.

<a id="l35_r"></a>
### Cosa ti serve già sapere

<a id="r-l35-01"></a>
**Controllo lampo · R-L35-01**

Da quale modalità di IOS si entra nella configurazione di un'interfaccia, e con quale comando si arriva a quella modalità dalla modalità privilegiata?

<details>
<summary>Riscontro</summary>

Dalla **configurazione globale**, `(config)#`, con `interface <nome>`; alla configurazione globale si arriva da `#` con **`configure terminal`**. Rileggi [24.4 in L24](L24_ios.md#l24_4).

</details>

<a id="r-l35-02"></a>
**Controllo lampo · R-L35-02**

Quale maschera in notazione decimale corrisponde a `/27`, e a `/30`?

<details>
<summary>Riscontro</summary>

`/27` = **255.255.255.224**; `/30` = **255.255.255.252**. Rileggi [15.3 in L15](L15_subnetting_1.md#l15_3).

</details>

<a id="r-l35-03"></a>
**Controllo lampo · R-L35-03**

Con quale prefisso comincia un indirizzo IPv6 link-local, e a che cosa serve il link-local del router per i PC che usano SLAAC?

<details>
<summary>Riscontro</summary>

Comincia con **`fe80::`** (`fe80::/10`). I PC lo usano come **gateway**: è l'indirizzo da cui arriva l'annuncio del router. Rileggi [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

</details>

---

<a id="l35_2"></a>
## 35.2 Le interfacce del router

Le porte di un router si chiamano **interfacce**, come quelle di uno switch, e il nome segue lo stesso schema: tipo e posizione. Sul router del laboratorio, un **ISR4331** di Packet Tracer, le tre porte Gigabit integrate sono:

- `GigabitEthernet0/0/0`, `GigabitEthernet0/0/1`, `GigabitEthernet0/0/2`, abbreviate `G0/0/0`, `G0/0/1`, `G0/0/2` (o `Gi0/0/0`…).

I tre numeri sono **slot / sottoslot / porta**: slot 0 (il router stesso), sottoslot 0 (le porte integrate), porta 0, 1 o 2. Moduli aggiuntivi avrebbero altri numeri (per esempio `0/1/0`).

Le porte non sono tutte uguali. Su tre porte, l'ISR4331 ha due prese in rame RJ-45 e due alloggiamenti **SFP** (L10): una porta offre quindi tutti e due gli attacchi. Nei laboratori usiamo in rame G0/0/0 e G0/0/1, e trattiamo G0/0/2 come alloggiamento SFP, vuoto finché non ci metti un modulo; su un apparato vero guarda le scritte accanto alle porte. Oggi usi solo le prime due; il modulo ti servirà in A-L35-02.

> **Nel mondo reale · Il router della storia e quello del laboratorio.** Il router dell'officina è un ISR della serie 1000; quello del laboratorio un ISR4331, perché è il modello che Packet Tracer simula meglio. Entrambi usano IOS XE e gli stessi comandi. I nomi delle porte però cambiano da modello a modello: su molti ISR 1000 le porte di rete principali sono `Gi0/0/0` e `Gi0/0/1`, e le altre sono **porte di switch** integrate (`Gi0/1/0`…). In questo libro usiamo per semplicità i nomi dell'ISR4331, anche nella storia.

Che cosa distingue un'interfaccia di router da una porta di switch?

<a id="t-l35-01"></a>
**Tabella 35.1 · T-L35-01** · porta di switch e interfaccia di router

| | Porta di switch (L2) | Interfaccia di router (L3) |
| --- | --- | --- |
| Che cosa guarda | i MAC (L12) | gli IP (L34) |
| Ha un indirizzo IP? | no (lo ha la SVI di gestione, L25) | **sì**, uno per interfaccia: ogni interfaccia è in una rete diversa |
| Appartiene a una VLAN? | sì | no: è un confine fra reti |
| Inoltra i broadcast? | sì, nella sua VLAN | **no**: il broadcast si ferma al router (L12) |
| Stato iniziale | accesa (`no shutdown`) | **spenta** (`shutdown`) |

L'ultima riga è la risposta al mistero della spia spenta.

Ecco la risposta a **P-L35-01**: è la **B**. Sui router Cisco le interfacce nascono **spente dall'amministratore** (*administratively down*): finché non scrivi `no shutdown`, l'interfaccia non trasmette niente, anche con il cavo collegato e l'indirizzo configurato. È una scelta prudente: un router collega reti diverse, e un'interfaccia accesa per sbaglio potrebbe unire ciò che doveva restare separato. Indirizzo e cavo non bastano (**A**). Nessun protocollo di routing serve perché l'interfaccia salga (**C**): le reti collegate funzionano senza. E lo switch non rifiuta il router (**D**): una porta di accesso va benissimo per una sola VLAN, il trunk servirà in L36.

<a id="q-l35-01"></a>
**Ferma e prova · Q-L35-01** · *scelta singola*

Quale differenza fra uno switch e un router spiega perché il router «separa» i domini di broadcast?

- **A.** Il router ha più porte dello switch.
- **B.** Le interfacce del router nascono spente.
- **C.** Il router usa cavi incrociati.
- **D.** Ogni interfaccia del router è in una rete IP diversa, e il router non inoltra i broadcast.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Anzi, di solito ne ha molte meno: il numero di porte non c'entra.
- **B.** È vero, ma riguarda lo stato iniziale, non il comportamento quando è accesa.
- **C.** Il tipo di cavo riguarda il livello fisico (L09), non i broadcast.
- **D.** Giusto: ogni interfaccia è un confine fra reti, e il broadcast resta dalla sua parte.

</details>

---

<a id="l35_3"></a>
## 35.3 Dare un indirizzo a un'interfaccia

La configurazione di un'interfaccia L3 si fa in quattro comandi, dalla modalità di configurazione dell'interfaccia.

| Comando | Che cosa fa |
| --- | --- |
| `description <testo>` | un'etichetta per gli umani: dove va il cavo. Non cambia il funzionamento |
| `ip address <indirizzo> <maschera>` | l'indirizzo IPv4 del router su questa rete. La maschera si scrive **in decimale**, non come `/27` |
| `ipv6 address <indirizzo>/<prefisso>` | un indirizzo IPv6; qui il prefisso si scrive **con la barra** |
| `no shutdown` | accende l'interfaccia |

<a id="es-l35-01"></a>
**Esempio svolto · ES-L35-01** · le due interfacce di `R1-OFFICINA`

Il piano: G0/0/0 verso la scatoletta, `192.168.10.245/30`; G0/0/1 verso l'ufficio, `192.168.10.161/27`, che è il **primo host** della rete dell'ufficio e sarà il **gateway** dei suoi PC (L17). La parte IPv6 la aggiungi in 35.6.

```
R1-OFFICINA>enable
R1-OFFICINA#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
R1-OFFICINA(config)#interface GigabitEthernet0/0/0
R1-OFFICINA(config-if)#description Transito verso la scatoletta 192.168.10.246
R1-OFFICINA(config-if)#ip address 192.168.10.245 255.255.255.252
R1-OFFICINA(config-if)#no shutdown
R1-OFFICINA(config-if)#exit
R1-OFFICINA(config)#interface GigabitEthernet0/0/1
R1-OFFICINA(config-if)#description Verso SW1-UFFICIO Fa0/24
R1-OFFICINA(config-if)#ip address 192.168.10.161 255.255.255.224
R1-OFFICINA(config-if)#no shutdown
R1-OFFICINA(config-if)#end
R1-OFFICINA#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

Dopo ogni `no shutdown`, se dall'altra parte del cavo c'è un apparato acceso, IOS scrive due messaggi:

```
%LINK-3-UPDOWN: Interface GigabitEthernet0/0/1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/1, changed state to up
```

Il primo dice che il **collegamento fisico** è salito, il secondo che è salito anche il **protocollo di linea** (il livello 2). Su un router reale le righe hanno davanti data e ora; in Packet Tracer il primo messaggio può essere `%LINK-5-CHANGED`. Il senso è lo stesso.

**Il ragionamento in breve:** entra nell'interfaccia → etichetta → indirizzo con maschera decimale → accendi → salva.

<a id="f-l35-01"></a>
**Figura 35.1**

![Il router R1-OFFICINA ha l'interfaccia G0/0/0 collegata a un portatile che simula la scatoletta, sulla rete 192.168.10.244/30, e l'interfaccia G0/0/1 collegata alla porta Fa0/24 dello switch SW1-UFFICIO, nella rete dell'ufficio 192.168.10.160/27. Allo switch è collegato il computer di prova che fa da server del gestionale, 192.168.10.170.](../figure/L35/F-L35-01.svg)

`R1-OFFICINA` sul banco: G0/0/0 verso il portatile che fa da scatoletta, G0/0/1 verso `SW1-UFFICIO`, che porta la VLAN 10 dell'ufficio.

> **Errore tipico · L'indirizzo di rete al posto dell'host.** `ip address 192.168.10.160 255.255.255.224` non è accettato: `.160` è l'indirizzo **di rete** del `/27`, non un host. IOS rifiuta il comando con un messaggio del tipo `Bad mask /27 for address 192.168.10.160`. Lo stesso succede con il broadcast, `.191`. Il messaggio parla di «maschera sbagliata» perché, per IOS, è la combinazione indirizzo-maschera a non andare.

> **Errore tipico · Due interfacce nella stessa rete.** Se G0/0/1 ha già `192.168.10.161/27` e provi a dare a G0/0/2 un indirizzo della stessa rete, per esempio `192.168.10.170 255.255.255.224`, IOS risponde `% 192.168.10.160 overlaps with GigabitEthernet0/0/1`. A seconda della versione, e se l'interfaccia è accesa o spenta, rifiuta subito l'indirizzo oppure rifiuta il `no shutdown` (`incorrect IP address assignment`): in ogni caso l'interfaccia non entra in funzione. Un router collega reti **diverse**: ogni interfaccia deve stare in una rete sua, senza sovrapposizioni.

Un'interfaccia ha **un** indirizzo IPv4 principale: se scrivi un secondo `ip address`, **sostituisce** il primo. (Esiste la parola chiave `secondary` per aggiungerne altri, ma non ti serve.)

<a id="q-l35-02"></a>
**Ferma e prova · Q-L35-02** · *scelta singola*

Quale comando dà a G0/0/1 il primo host della rete `192.168.10.192/28`?

- **A.** `ip address 192.168.10.193/28`
- **B.** `ip address 192.168.10.193 255.255.255.240`
- **C.** `ip address 192.168.10.192 255.255.255.240`
- **D.** `ipv4 address 192.168.10.193 255.255.255.240`

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** In IOS l'indirizzo IPv4 vuole la maschera **in decimale**: la barra è per IPv6.
- **B.** Giusto: `.193` è il primo host del blocco .192–.207, e `/28` = 255.255.255.240.
- **C.** `.192` è l'indirizzo di rete: IOS lo rifiuta.
- **D.** Il comando si chiama `ip address`, non `ipv4 address`.

</details>

---

<a id="l35_4"></a>
## 35.4 Controllare: `show ip interface brief`

Il comando che userai più spesso su un router è anche il più corto da leggere:

```
R1-OFFICINA#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.168.10.245  YES manual up                    up
GigabitEthernet0/0/1   192.168.10.161  YES manual up                    up
GigabitEthernet0/0/2   unassigned      YES unset  administratively down down
…
```

Una riga per interfaccia. Sul router reale vedrai anche altre righe, per esempio la porta di gestione `GigabitEthernet0`; Packet Tracer può mostrarne di diverse. Per ora contano le tre `GigabitEthernet0/0/x`.

- **IP-Address:** l'indirizzo IPv4, oppure `unassigned` se non c'è. **La maschera non compare**: per vederla serve `show ip interface` o `show running-config`.
- **OK?** e **Method:** se l'indirizzo è valido e da dove viene: `manual` se l'hai scritto tu, `NVRAM` se è stato letto dalla configurazione salvata all'avvio, `DHCP` se l'interfaccia l'ha chiesto a un server, `unset` se non è mai stato impostato.
- **Status:** lo stato del **livello 1**, il collegamento fisico.
- **Protocol:** lo stato del **livello 2**, il protocollo di linea.

Le colonne Status e Protocol, lette insieme, dicono dove guardare. Le hai già incontrate sugli switch (L26): sul router valgono allo stesso modo.

<a id="t-l35-02"></a>
**Tabella 35.2 · T-L35-02** · le quattro combinazioni di stato

| Status | Protocol | Che cosa vuol dire | Che cosa controllare |
| --- | --- | --- | --- |
| `up` | `up` | funziona fino al livello 2 | se qualcosa non va, guarda gli indirizzi (livello 3) |
| `administratively down` | `down` | spenta con `shutdown` (o mai accesa) | `no shutdown` |
| `down` | `down` | nessun segnale sul cavo | cavo staccato o rotto, apparato dall'altra parte spento o con la porta spenta |
| `up` | `down` | segnale presente, ma il livello 2 non si accorda | su Ethernet è raro; sui collegamenti seriali, incapsulamento diverso ai due capi |

Per vedere un'interfaccia nel dettaglio, `show interfaces`:

```
R1-OFFICINA#show interfaces GigabitEthernet0/0/1
GigabitEthernet0/0/1 is up, line protocol is up
  Hardware is ISR4331-3x1GE, address is 0050.0f3a.6c02 (bia 0050.0f3a.6c02)
  Description: Verso SW1-UFFICIO Fa0/24
  Internet address is 192.168.10.161/27
  …
  Full Duplex, 100Mbps, link type is auto, media type is RJ45
  …
```

Trovi lo stato in parole, il **MAC** dell'interfaccia (quello che i PC dell'ufficio impareranno con ARP quando cercheranno il gateway, L20), la descrizione, l'indirizzo **con il prefisso**, e la velocità negoziata. Il MAC dell'esempio è inventato: il tuo sarà diverso. E perché 100 Mbit/s su una porta gigabit? Perché in laboratorio la porta Fa0/24 dello switch 2960 è una FastEthernet: i due capi si accordano sulla velocità più alta che hanno **in comune** (L26). Sullo switch vero dell'officina le porte sono gigabit.

Per vedere la configurazione di una sola interfaccia:

```
R1-OFFICINA#show running-config interface GigabitEthernet0/0/1
Building configuration...

Current configuration : … bytes
!
interface GigabitEthernet0/0/1
 description Verso SW1-UFFICIO Fa0/24
 ip address 192.168.10.161 255.255.255.224
 negotiation auto
end
```

La riga `negotiation auto` è un valore predefinito delle porte dell'ISR4331: velocità e duplex si negoziano da soli. In Packet Tracer potresti vedere `duplex auto` e `speed auto` al suo posto.

<a id="cg-l35-01"></a>
**Caso guidato · CG-L35-01** · leggere le colonne

Dopo la pausa pranzo, `show ip interface brief` su `R1-OFFICINA` dice:

```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.168.10.245  YES NVRAM  down                  down
GigabitEthernet0/0/1   192.168.10.161  YES NVRAM  up                    up
GigabitEthernet0/0/2   unassigned      YES NVRAM  administratively down down
```

Completa.

1. La colonna Method dice `NVRAM`: vuol dire che il router è stato **________** e ha letto gli indirizzi dalla **________**.
2. G0/0/0 è `down/down`: il problema è al livello **____**. L'interfaccia è accesa? **____** (altrimenti direbbe **________**).
3. Le cause da controllare sono: **________**, **________**.
4. G0/0/2 non è un guasto: **________**.

<details>
<summary>Riscontro</summary>

1. **Riavviato** (o riacceso); dalla **startup-config**, la configurazione salvata con `copy running-config startup-config`.
2. Livello **1**. **Sì**: se fosse spenta direbbe **`administratively down`**.
3. Il **cavo** fra G0/0/0 e il portatile (staccato, rotto) e il **portatile** dall'altra parte (spento, scheda disattivata). Infatti il tecnico, a pranzo, si era portato via il portatile.
4. È la porta riservata alla seconda sede, **mai configurata e spenta** apposta. (Dopo un riavvio anche qui Method dice `NVRAM`: il router ha letto dalla startup-config che l'indirizzo non c'è.)

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: che cosa significano `administratively down` e `down/down`? In che modo si scrive la maschera nel comando `ip address`?

---

<a id="l35_5"></a>
## 35.5 Route connesse e locali

Appena le due interfacce sono `up/up`, guarda la tabella:

```
R1-OFFICINA#show ip route
Codes: L - local, C - connected, S - static, …

Gateway of last resort is not set

      192.168.10.0/24 is variably subnetted, 4 subnets, 3 masks
C        192.168.10.160/27 is directly connected, GigabitEthernet0/0/1
L        192.168.10.161/32 is directly connected, GigabitEthernet0/0/1
C        192.168.10.244/30 is directly connected, GigabitEthernet0/0/0
L        192.168.10.245/32 is directly connected, GigabitEthernet0/0/0
```

Ecco la risposta a **P-L35-02**: è la **D**. Per ogni interfaccia accesa con un indirizzo, IOS mette **due** righe da solo: la **`C`**, con la **rete** (l'indirizzo con i bit di host a zero: `.161/27` → `.160/27`), e la **`L`**, con l'indirizzo **del router** come `/32`. Manca la `L` nella **A**. La **C** usa il `/24` dell'officina, ma il router calcola la rete con la maschera **dell'interfaccia**, `/27`. E le route connesse non hanno bisogno di nessun protocollo (**B**): il router conosce le reti a cui è collegato perché è lì.

<a id="f-l35-02"></a>
**Figura 35.2**

![Quando l'interfaccia G0/0/1 con indirizzo 192.168.10.161/27 è attiva, la tabella di routing contiene la rete collegata 192.168.10.160/27 e l'indirizzo locale 192.168.10.161/32. Se l'interfaccia si disattiva, entrambe le righe spariscono.](../figure/L35/F-L35-02.svg)

Da un indirizzo su un'interfaccia accesa nascono due righe: la rete collegata (`C`) e l'indirizzo del router (`L`). Se l'interfaccia scende, spariscono entrambe.

Due conseguenze pratiche:

- **Una route connessa esiste solo se l'interfaccia è `up/up`.** Se stacchi il cavo di G0/0/0, le righe `.244/30` e `.245/32` spariscono dalla tabella; quando lo ricolleghi, ritornano. Un'interfaccia con l'indirizzo ma spenta non produce route.
- **Fra reti collegate allo stesso router il routing funziona subito.** Il server del gestionale (`192.168.10.170`, gateway `.161`) può già raggiungere il portatile sul transito (`192.168.10.246`, gateway `.245`): entrambe le reti sono `C` sullo stesso router, e nessuna altra configurazione serve. Lo proverai nel laboratorio.

<a id="q-l35-03"></a>
**Ferma e prova · Q-L35-03** · *scelta singola*

Configuri G0/0/2 con `192.168.10.241 255.255.255.252`, ma dimentichi `no shutdown`. Quali righe nuove compaiono nella tabella di routing?

- **A.** `C 192.168.10.240/30` e `L 192.168.10.241/32`.
- **B.** Solo `L 192.168.10.241/32`.
- **C.** Nessuna.
- **D.** `C 192.168.10.240/30` con la nota «administratively down».

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Le route connesse esistono solo con l'interfaccia `up/up`.
- **B.** Anche la `L` richiede l'interfaccia attiva.
- **C.** Giusto: un'interfaccia spenta non produce route. Dopo `no shutdown`, con il cavo collegato a un apparato acceso, compariranno entrambe.
- **D.** La tabella di routing non mostra le interfacce spente: lo stato lo vedi con `show ip interface brief`.

</details>

---

<a id="l35_6"></a>
## 35.6 IPv6 sul router

Per IPv6 servono due passi: uno **globale** e uno per **interfaccia**.

**1. Accendere il routing IPv6.** Per impostazione predefinita un router Cisco **non inoltra** pacchetti IPv6 fra le sue interfacce, e non manda gli annunci (RA) che servono ai PC per SLAAC (L19). Si accende una volta sola, in configurazione globale:

```
R1-OFFICINA(config)#ipv6 unicast-routing
```

**2. Gli indirizzi dell'interfaccia.** Per la LAN dell'ufficio il piano di L19 dice `2001:db8:4f2a:1010::/64`, con il router a `::1`. Il tecnico aggiunge una regola sua: su tutte le LAN il link-local del router è `fe80::1`, così il gateway dei PC è sempre lo stesso, facile da ricordare.

```
R1-OFFICINA(config)#interface GigabitEthernet0/0/1
R1-OFFICINA(config-if)#ipv6 address 2001:db8:4f2a:1010::1/64
R1-OFFICINA(config-if)#ipv6 address fe80::1 link-local
R1-OFFICINA(config-if)#end
```

Se non scrivi il secondo comando, l'interfaccia si crea **da sola** un link-local con `fe80::` e l'identificativo **EUI-64** ricavato dal suo MAC (L19): funziona lo stesso, ma è lungo e cambia se cambi il router. Il link-local si scrive **senza** prefisso: è sempre un `/64` nella rete `fe80::/10`.

Sulla G0/0/0 per ora niente IPv6: il collegamento verso la scatoletta lo completerai in L38.

Il controllo:

```
R1-OFFICINA#show ipv6 interface brief
GigabitEthernet0/0/0   [up/up]
    unassigned
GigabitEthernet0/0/1   [up/up]
    FE80::1
    2001:DB8:4F2A:1010::1
GigabitEthernet0/0/2   [administratively down/down]
    unassigned
…
```

Fra parentesi quadre ci sono Status e Protocol, come nella versione IPv4; sotto, gli indirizzi: prima il link-local, poi i globali. IOS li mostra in **maiuscolo**: è solo il suo modo di scriverli, `fe80::1` e `FE80::1` sono lo stesso indirizzo.

E la tabella IPv6:

```
R1-OFFICINA#show ipv6 route
IPv6 Routing Table - default - 3 entries
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
       …
C   2001:DB8:4F2A:1010::/64 [0/0]
     via GigabitEthernet0/0/1, directly connected
L   2001:DB8:4F2A:1010::1/128 [0/0]
     via GigabitEthernet0/0/1, receive
L   FF00::/8 [0/0]
     via Null0, receive
```

Le stesse idee di IPv4 (L34): la `C` con la rete `/64`, la `L` con l'indirizzo del router come `/128`. La riga `FF00::/8` è il multicast, che il router gestisce da sé: c'è sempre. Il link-local non compare: non si instrada mai fuori dal suo collegamento.

> **Errore tipico · Gli indirizzi IPv6 ci sono, ma i PC non prendono l'indirizzo.** Senza `ipv6 unicast-routing` gli indirizzi dell'interfaccia funzionano (il router risponde al ping sul suo indirizzo), ma il router non manda gli annunci RA. I PC che usano SLAAC restano con il solo link-local e **senza gateway** IPv6, e il router non inoltrerebbe comunque i loro pacchetti verso altre reti. Il sintomo tipico: «IPv6 funziona solo fino al router».

<a id="q-l35-04"></a>
**Ferma e prova · Q-L35-04** · *scelta singola*

Quale sequenza dà a G0/0/1 l'indirizzo globale `2001:db8:4f2a:1010::1/64` e il link-local `fe80::1`, con il router che inoltra IPv6?

- **A.** `ipv6 unicast-routing` in globale; nell'interfaccia `ipv6 address 2001:db8:4f2a:1010::1/64` e `ipv6 address fe80::1 link-local`.
- **B.** Nell'interfaccia `ipv6 address 2001:db8:4f2a:1010::1 255.255.255.255.255.255.255.255` e `ipv6 address fe80::1/64`.
- **C.** `ipv6 routing` nell'interfaccia; `ipv6 address 2001:db8:4f2a:1010::1/64 link-local`.
- **D.** `ip routing ipv6` in globale; `ipv6 address fe80::1/10`.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: comando globale per il routing, poi l'indirizzo globale con il prefisso e il link-local con la parola `link-local`.
- **B.** In IPv6 la maschera decimale non esiste: si usa `/64`. E per fissare il link-local la forma corretta è `ipv6 address fe80::1 link-local`, senza prefisso e con la parola chiave.
- **C.** `ipv6 unicast-routing` è un comando globale; e la parola `link-local` va con l'indirizzo `fe80::`, non con il globale.
- **D.** Il comando non esiste in questa forma, e il link-local si scrive senza prefisso.

</details>

---

<a id="l35_7"></a>
## 35.7 Collegare router e switch

Il collegamento fra router e switch ha tre ingredienti.

**Il cavo.** Router e switch sono di «famiglie» diverse (L09): basta un cavo **dritto**. Fra il router e un PC, invece, servirebbe un incrociato, come fra il router e il portatile del tecnico; ma quasi tutte le porte moderne hanno l'**Auto-MDIX** e si arrangiano. In Packet Tracer il cavo automatico sceglie per te.

**La porta dello switch.** Per oggi il router serve una sola rete, quella dell'ufficio. La porta Fa0/24 è quindi una semplice **porta di accesso** nella VLAN 10 (L27). In L29 l'avevi parcheggiata nella VLAN 998 e **spenta**: oltre a cambiare la VLAN, va riaccesa.

```
SW1-UFFICIO(config)#interface FastEthernet0/24
SW1-UFFICIO(config-if)#description Verso R1-OFFICINA G0/0/1
SW1-UFFICIO(config-if)#switchport mode access
SW1-UFFICIO(config-if)#switchport access vlan 10
SW1-UFFICIO(config-if)#no shutdown
```

Se dimentichi quest'ultimo comando, il router ha fatto la sua parte ma la G0/0/1 resta `down/down`: la porta spenta è quella di fronte.

Per lo switch il router è un dispositivo come un altro: il suo MAC compare nella tabella MAC sulla porta Fa0/24, nella VLAN 10. Se hai fatto L33, con `show cdp neighbors` su `SW1-UFFICIO` vedi anche il nome `R1-OFFICINA` e la sua porta G0/0/1.

**Il gateway dei dispositivi.** Per i dispositivi della VLAN 10 il router è il **gateway**: il server del gestionale ha `192.168.10.170`, maschera `255.255.255.224`, gateway `192.168.10.161`. Il gateway dei PC è **l'indirizzo dell'interfaccia** del router nella loro rete: una regola semplice che vale in tutta la Parte V.

Questa configurazione è **provvisoria**. Il router, con una porta di accesso, entra in **una** VLAN soltanto. Le altre (magazzino, officina, gestione…) restano isolate. Nella prossima lezione la porta Fa0/24 diventerà un trunk e il router servirà tutte le VLAN con un solo cavo.

<a id="q-l35-05"></a>
**Ferma e prova · Q-L35-05** · *scelta singola*

Immagina di collegare a `SW1-UFFICIO` l'etichettatrice del magazzino, con l'indirizzo che avrà dopo la migrazione (`192.168.10.201/28`, VLAN 20). Con la configurazione di oggi, può usare `R1-OFFICINA` come gateway?

- **A.** Sì: basta configurare come gateway `192.168.10.161`.
- **B.** Sì: lo switch inoltra il traffico della VLAN 20 sulla porta del router perché è la Fa0/24.
- **C.** No: il router è collegato solo alla VLAN 10, e la VLAN 20 non ha un'interfaccia del router.
- **D.** No: l'etichettatrice dovrebbe avere un indirizzo IPv6.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** `.161` è in un'altra rete (`.160/27`): un gateway deve stare nella rete dell'host (L13). E comunque l'etichettatrice, in VLAN 20, non lo raggiungerebbe.
- **B.** Una porta di accesso porta una sola VLAN, qualunque sia il suo numero.
- **C.** Giusto: oggi il router è un «abitante» della sola VLAN 10. Servirà L36.
- **D.** IPv6 non c'entra: il problema è di VLAN e di rete.

</details>

---

<a id="l35_8"></a>
## 35.8 Laboratorio: il primo router

<a id="a-l35-01"></a>
**Attività · A-L35-01** · costruisci il banco di prova

In Packet Tracer, in un file nuovo:

1. **Gli apparati.** Dalla categoria dei router trascina un **ISR4331** e chiamalo `R1-OFFICINA` (clicca sul nome sotto l'icona per cambiarlo). Dagli switch, un **2960**: `SW1-UFFICIO`. Dai dispositivi finali, un **Server** (`SERVER-GESTIONALE`) e un **PC** (`SCATOLETTA-SIM`, che fa la parte del portatile del tecnico).
2. **I cavi**, con il collegamento automatico: `R1-OFFICINA` G0/0/1 ↔ `SW1-UFFICIO` Fa0/24; `SW1-UFFICIO` Fa0/5 ↔ `SERVER-GESTIONALE`; `R1-OFFICINA` G0/0/0 ↔ `SCATOLETTA-SIM`. Se il collegamento automatico non sceglie la porta giusta, usa il cavo dritto (*Copper Straight-Through*) verso lo switch, quello incrociato (*Copper Cross-Over*) fra il router e `SCATOLETTA-SIM`, e scegli tu le porte dal menu che compare. Gli indicatori sul router restano **rossi**: è giusto, le interfacce sono spente.
3. **Lo switch.** Nella CLI di `SW1-UFFICIO`: `enable`, `configure terminal`, `hostname SW1-UFFICIO`, `vlan 10`, `name UFFICIO`, `exit`; poi metti Fa0/5 e Fa0/24 in accesso nella VLAN 10 come in 35.7.
4. **Il router.** Nella CLI del router, alla domanda *Would you like to enter the initial configuration dialog?* rispondi `no`. Poi `enable`, `configure terminal`, `hostname R1-OFFICINA`, e configura G0/0/0 e G0/0/1 come in ES-L35-01. Aggiungi la parte IPv6 di 35.6.
5. **I due dispositivi.** `SERVER-GESTIONALE`, scheda **Desktop**, **IP Configuration**: `192.168.10.170`, `255.255.255.224`, gateway `192.168.10.161`; in IPv6 scegli *Static*, `2001:db8:4f2a:1010::10/64`, gateway `fe80::1`. `SCATOLETTA-SIM`: `192.168.10.246`, `255.255.255.252`, gateway `192.168.10.245`.
6. **Le verifiche** sul router: `show ip interface brief`, `show ipv6 interface brief`, `show ip route`, `show ipv6 route`. Poi `ping 192.168.10.170` e `ping 192.168.10.246`.
7. **Il routing.** Dal Command Prompt del server: `ping 192.168.10.246` e `tracert 192.168.10.246`. Poi `ping 2001:db8:4f2a:1010::1`.
8. **Salva.** `copy running-config startup-config` sul router e sullo switch, poi *File* → *Save As*: `L35_primo_router.pkt`. Ti servirà in L36.

<details>
<summary>Che cosa aspettarsi</summary>

2. Indicatori rossi sul lato router finché non dai `no shutdown`; dopo, verdi (sul lato switch possono servire alcuni secondi, L30).
6. Le tre righe di `show ip interface brief` come in 35.4 (G0/0/0 e G0/0/1 `up/up`, G0/0/2 `administratively down`); le quattro righe `C`/`L` di 35.5; le due interfacce IPv6 come in 35.6. I ping dal router riescono; il primo può andare perso per l'ARP (L20): in IOS lo vedi come `.!!!!`, con un tasso di successo dell'80%.
7. Il ping dal server al portatile riesce: il pacchetto attraversa il router, che usa le sue due route connesse. Il `tracert` mostra **due** righe: `192.168.10.161` (il router) e poi `192.168.10.246`. Il ping IPv6 al router riesce.

Se il ping dal server non va: controlla il gateway del server (`.161`), la maschera (`.224`, non `.0`), la VLAN di Fa0/5 e di Fa0/24 (`show vlan brief` sullo switch) e `show ip interface brief` sul router.

</details>

<a id="a-l35-02"></a>
**Attività · A-L35-02** · variante senza istruzioni: la porta della carrozzeria

Lavora su una copia del file di A-L35-01, salvata come `L35_carrozzeria.pkt`: l'originale ti serve intatto in L36. Aggiungi un secondo ISR4331, `R-CARROZZERIA`, e collegalo dalla sua G0/0/0 alla G0/0/2 di `R1-OFFICINA`.

Prima del cavo serve un passo fisico. La G0/0/2 è un alloggiamento SFP: in `R1-OFFICINA`, dopo aver salvato la configurazione, apri la scheda **Physical**, spegni il router con il suo interruttore, trascina un modulo **GLC-T** (SFP con presa in rame) nell'alloggiamento della G0/0/2 e riaccendi. Se la porta non compare subito, salva il file, chiudilo e riaprilo. Poi usa un cavo in rame: incrociato fra due router, oppure quello automatico.

Configura il collegamento con il piano: `192.168.10.241/30` su R1, `192.168.10.242/30` sull'altro; in IPv6 `2001:db8:4f2a:10f0::1/64` e `::2/64`, link-local `fe80::1` su R1 e `fe80::2` sull'altro router. Ricorda `ipv6 unicast-routing` anche sul nuovo router. Verifica con i comandi di questa lezione e con un ping da ciascun router all'altro, in IPv4 e in IPv6. Infine prova un ping dal **server** a `192.168.10.242`, e spiega il risultato.

<details>
<summary>Che cosa aspettarsi</summary>

I ping fra i due router riescono in IPv4 e in IPv6 (in IPv6 puoi pingare l'indirizzo globale `2001:db8:4f2a:10f0::2`). Su R1 compaiono le righe `C 192.168.10.240/30` e `L 192.168.10.241/32`; con `show ip route` su `R-CARROZZERIA` trovi `C 192.168.10.240/30` e `L 192.168.10.242/32`, e **nient'altro**.

Il ping dal server a `.242` **non riesce**. Il pacchetto all'andata arriva (R1 ha la connessa `.240/30`), ma `R-CARROZZERIA`, per rispondere a `192.168.10.170`, cerca nella sua tabella: nessuna riga contiene quell'indirizzo, nessuna default. Scarta la risposta (L34). Il router della carrozzeria non sa come tornare all'ufficio: insegnarglielo è il lavoro delle route statiche, in L37.

Nei prossimi laboratori alla G0/0/2 collegherai a volte un **PC**. Se la porta c'è ma il collegamento con il PC resta spento, metti in mezzo uno switch 2960 con la configurazione di fabbrica: indirizzi e comandi non cambiano.

Perché `fe80::2` e non `fe80::1` su `R-CARROZZERIA`? Il link-local deve essere unico **sul collegamento**: due interfacce con `fe80::1` sullo stesso cavo andrebbero in conflitto. Su collegamenti diversi lo stesso `fe80::1` va benissimo.

</details>

<a id="ct-l35-01"></a>
**Caso tuo · CT-L35-01** · il forno che non va su Internet

Il Panificio Gallo ha un router con tre interfacce. Il titolare dice che «da stamattina nessuno della produzione e nessuno del negozio va su Internet». Il router mostra:

```
Router#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   203.0.113.6     YES manual up                    up
GigabitEthernet0/0/1   172.16.20.1     YES manual administratively down down
GigabitEthernet0/0/2   172.16.30.1     YES manual down                  down
```

G0/0/0 va al provider, con maschera `255.255.255.252`; G0/0/1 alla LAN della produzione (`172.16.20.0/24`); G0/0/2 alla LAN del negozio (`172.16.30.0/24`). Per ciascuna delle due LAN: qual è il guasto probabile e che cosa fai? E quali righe `C` contiene in questo momento la tabella di routing?

<details>
<summary>Soluzione</summary>

- **Produzione (G0/0/1):** `administratively down`. Qualcuno ha scritto `shutdown`. (Non è l'effetto di un riavvio: in quel caso la colonna Method direbbe `NVRAM`, non `manual`.) Rimedio: `interface GigabitEthernet0/0/1`, `no shutdown`, e poi salvare.
- **Negozio (G0/0/2):** `down/down` con l'interfaccia accesa: problema **fisico**. Controlli il cavo fra il router e lo switch del negozio, che lo switch sia acceso e che la sua porta non sia spenta.
- **Tabella:** una sola `C`, per la rete del provider: con la maschera `/30`, `203.0.113.6` è nel blocco che va da .4 a .7, quindi `C 203.0.113.4/30` (con `L 203.0.113.6/32`). Le reti `172.16.20.0/24` e `172.16.30.0/24` **non ci sono**: le interfacce non sono `up/up`. Anche risolvendo uno solo dei due guasti, l'altra LAN resta fuori.

Il Panificio Gallo è un caso inventato.

</details>

---

<a id="l35_9"></a>
## 35.9 Spiegalo con parole tue

<a id="e-l35-01"></a>
**Spiegalo con parole tue · E-L35-01** · *risposta aperta*

Il tecnico ti chiede di scrivere, sul quaderno del banco di prova, una «ricetta» di 5–7 righe per accendere un'interfaccia di router e controllare che funzioni, da lasciare a chi verrà dopo. Includi IPv4 e IPv6 e spiega che cosa guardare se qualcosa non va.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dà i comandi nell'ordine giusto, con la modalità: `interface`, `description`, `ip address` con maschera decimale, `ipv6 address` con prefisso e link-local, `no shutdown`;
- ricorda `ipv6 unicast-routing` una volta per router;
- indica le verifiche: `show ip interface brief`, `show ipv6 interface brief`, `show ip route` (righe `C` e `L`);
- spiega come leggere `administratively down` e `down/down`;
- ricorda di salvare.

**Esempio:** «1. In `configure terminal`: `ipv6 unicast-routing` (una volta sola). 2. `interface G0/0/x`, `description` con la destinazione del cavo. 3. `ip address` indirizzo e maschera in decimale; `ipv6 address` prefisso/64 e `ipv6 address fe80::1 link-local`. 4. `no shutdown`: le interfacce del router nascono spente. 5. Controllo: `show ip interface brief` deve dire `up up`; se dice `administratively down` manca `no shutdown`, se dice `down down` guarda cavo e apparato dall'altra parte. 6. In `show ip route` devono comparire la `C` della rete e la `L` del router. 7. `copy running-config startup-config`.»

</details>

---

<a id="l35_r2"></a>
## Riepilogo

- Le interfacce dell'ISR4331 si chiamano `GigabitEthernet0/0/0`, `0/0/1`, `0/0/2` (slot/sottoslot/porta). Ogni interfaccia di router è in una **rete diversa** e non inoltra i broadcast.
- Le interfacce di router nascono **spente**: serve `no shutdown`.
- Configurazione: `description`, `ip address <indirizzo> <maschera decimale>`, `ipv6 address <indirizzo>/<prefisso>`, `ipv6 address fe80::1 link-local`, `no shutdown`. In globale, una volta: `ipv6 unicast-routing`.
- IOS rifiuta indirizzi di rete o di broadcast come indirizzo d'interfaccia e non fa funzionare due interfacce con reti sovrapposte.
- `show ip interface brief`: indirizzo, Method, **Status** (livello 1) e **Protocol** (livello 2). `administratively down` = spenta; `down/down` = problema fisico. `show ipv6 interface brief`: stato fra parentesi quadre, link-local e globali.
- Ogni interfaccia `up/up` con un indirizzo crea una route **`C`** (la rete) e una **`L`** (l'indirizzo del router, `/32` o `/128`). Se l'interfaccia scende, spariscono.
- Router ↔ switch: cavo dritto; porta dello switch in accesso nella VLAN della rete (per una sola VLAN); il gateway dei PC è l'indirizzo dell'interfaccia del router.

---

<a id="l35_v"></a>
## 35.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L19, L34, L09 e L15. Annota la sicurezza, poi controlla nel paragrafo 35.11.

<a id="v-l35-01"></a>
### V-L35-01 · scelta singola

Quale comando permette a un router Cisco di inoltrare pacchetti IPv6 e di mandare gli annunci RA?

- **A.** `ipv6 enable`
- **B.** `ipv6 address autoconfig`
- **C.** `ip routing`
- **D.** `ipv6 unicast-routing`

<a id="v-l35-02"></a>
### V-L35-02 · lettura di un output

Che cosa ti dice questa riga, e che cosa devi fare perché l'interfaccia funzioni?

```
GigabitEthernet0/0/2   192.168.10.241  YES manual administratively down down
```

<a id="v-l35-03"></a>
### V-L35-03 · trova l'errore

Un collega configura l'interfaccia verso la VLAN dell'officina (`192.168.10.208/28`, gateway al primo host):

```
R1-OFFICINA(config)#interface GigabitEthernet0/0/2
R1-OFFICINA(config-if)#ip address 192.168.10.208 255.255.255.240
R1-OFFICINA(config-if)#no shutdown
```

Che cosa non va, e qual è il comando giusto?

<a id="v-l35-04"></a>
### V-L35-04 · scelta singola

L'interfaccia G0/0/0 è `up/up` con `192.168.10.245 255.255.255.252`. Quali righe ha prodotto nella tabella di routing?

- **A.** `C 192.168.10.244/30` e `L 192.168.10.245/32`
- **B.** `C 192.168.10.245/30` e `L 192.168.10.245/32`
- **C.** `C 192.168.10.0/24` e `L 192.168.10.245/32`
- **D.** `C 192.168.10.244/30` e `L 192.168.10.246/32`

<a id="v-l35-05"></a>
### V-L35-05 · vero o falso, con motivazione

«Come le porte di uno switch, le interfacce di un router Cisco appena acceso sono attive e aspettano solo un indirizzo.»

<a id="v-l35-06"></a>
### V-L35-06 · scelta multipla (più risposte giuste)

Che cosa serve perché la rete di un'interfaccia compaia come `C` nella tabella di routing IPv4? Seleziona tutte le risposte corrette.

- **A.** Un indirizzo IPv4 sull'interfaccia.
- **B.** Il comando `no shutdown`.
- **C.** Un apparato acceso e collegato dall'altra parte del cavo.
- **D.** Un protocollo di routing come OSPF.
- **E.** Il comando `ipv6 unicast-routing`.

<a id="v-l35-07"></a>
### V-L35-07 · abbinamento

Abbina lo stato di `show ip interface brief` alla causa più probabile.

| Status / Protocol | Causa |
| --- | --- |
| 1. `administratively down` / `down` | a. cavo staccato o apparato remoto spento |
| 2. `down` / `down` | b. funziona fino al livello 2 |
| 3. `up` / `up` | c. manca `no shutdown` |

<a id="v-l35-08"></a>
### V-L35-08 · riordino

Metti in ordine i passi per configurare e salvare l'indirizzo di G0/0/1 partendo dalla modalità utente.

- **A.** `copy running-config startup-config`
- **B.** `interface GigabitEthernet0/0/1`
- **C.** `configure terminal`
- **D.** `enable`
- **E.** `ip address 192.168.10.161 255.255.255.224` e `no shutdown`
- **F.** `end`

<a id="v-l35-09"></a>
### V-L35-09 · ripasso L19 · scelta singola

Su G0/0/1 scrivi solo `ipv6 address 2001:db8:4f2a:1010::1/64`, senza il comando del link-local. Che link-local avrà l'interfaccia?

- **A.** Nessuno: senza il comando il link-local non esiste.
- **B.** `fe80::1`, uguale alla fine dell'indirizzo globale.
- **C.** `fe80::` seguito da un identificativo EUI-64 ricavato dal MAC.
- **D.** `2001:db8:4f2a:1010::1`, perché quello globale vale anche sul collegamento.

<a id="v-l35-10"></a>
### V-L35-10 · ripasso L34 · scenario

Dopo il laboratorio, la tabella di `R1-OFFICINA` contiene solo le quattro righe di 35.5 e `Gateway of last resort is not set`. Dal server del gestionale lanci `ping 203.0.113.80`. Che cosa fa il router con il pacchetto, e che cosa vede il server?

<a id="v-l35-11"></a>
### V-L35-11 · ripasso L09 · scelta singola

Fra la G0/0/0 del router e la scheda del portatile del tecnico, senza Auto-MDIX su nessuno dei due, quale cavo serve?

- **A.** Incrociato, perché router e PC sono della stessa famiglia (MDI).
- **B.** Dritto, perché sono apparati di famiglie diverse.
- **C.** Un cavo console.
- **D.** Qualunque: i router si adattano sempre.

<a id="v-l35-12"></a>
### V-L35-12 · ripasso L15 · calcolo

Scrivi il comando `ip address` per dare all'interfaccia del router il **primo host** della rete della gestione, `192.168.10.224/28`. Qual è l'ultimo host utilizzabile della stessa rete?

---

<a id="l35_s"></a>
## 35.11 Soluzioni ragionate

<a id="s-v-l35-01"></a>
### Soluzione V-L35-01

**Risposta corretta: D.**

- **A.** `ipv6 enable` (in un'interfaccia) attiva IPv6 con il solo link-local, ma non accende l'inoltro.
- **B.** Fa sì che l'interfaccia si prenda un indirizzo con SLAAC, come un client: il contrario di ciò che serve.
- **C.** `ip routing` riguarda IPv4 (sui router è già attivo; lo rivedrai sugli switch L3 in L36).
- **D.** Corretta: è il comando globale per il routing IPv6.

Rileggi [35.6](#l35_6).

<a id="s-v-l35-02"></a>
### Soluzione V-L35-02

L'interfaccia ha l'indirizzo `192.168.10.241`, scritto a mano (`manual`), ma è **spenta dall'amministratore**. Serve `no shutdown` in modalità interfaccia. Finché è spenta, la sua rete non compare nella tabella. Rileggi [35.4](#l35_4).

<a id="s-v-l35-03"></a>
### Soluzione V-L35-03

`192.168.10.208` è l'**indirizzo di rete** del `/28`: IOS rifiuta il comando. Il primo host è `.209`: `ip address 192.168.10.209 255.255.255.240`. Rileggi [35.3](#l35_3).

<a id="s-v-l35-04"></a>
### Soluzione V-L35-04

**Risposta corretta: A.**

- **A.** Corretta: la rete è `.245` AND `/30` = `.244`; la locale è l'indirizzo del router.
- **B.** La riga `C` contiene la **rete**, con i bit di host a zero, non l'indirizzo.
- **C.** Il router usa la maschera dell'interfaccia, `/30`, non il `/24`.
- **D.** `.246` è il portatile, non il router.

Rileggi [35.5](#l35_5).

<a id="s-v-l35-05"></a>
### Soluzione V-L35-05

**Falso.** Le interfacce dei router Cisco nascono `administratively down`: servono l'indirizzo **e** `no shutdown`. Sugli switch, invece, le porte sono accese per impostazione predefinita. Rileggi [35.2](#l35_2).

<a id="s-v-l35-06"></a>
### Soluzione V-L35-06

**Risposte corrette: A, B, C.**

- **A.** Corretta: senza indirizzo non c'è rete da scrivere.
- **B.** Corretta: un'interfaccia spenta non produce route.
- **C.** Corretta: serve il collegamento fisico attivo, cioè `up/up`.
- **D.** Le connesse non hanno bisogno di protocolli di routing.
- **E.** Riguarda IPv6, e non serve nemmeno per le connesse IPv6.

Rileggi [35.5](#l35_5).

<a id="s-v-l35-07"></a>
### Soluzione V-L35-07

**1–c, 2–a, 3–b.** Rileggi [35.4](#l35_4).

<a id="s-v-l35-08"></a>
### Soluzione V-L35-08

**Ordine corretto: D, C, B, E, F, A.**

`copy running-config startup-config` si dà dalla modalità privilegiata, dopo `end`. Rileggi [35.3](#l35_3).

<a id="s-v-l35-09"></a>
### Soluzione V-L35-09

**Risposta corretta: C.**

- **A.** Ogni interfaccia con IPv6 attivo ha sempre un link-local: se non lo scrivi, se lo crea.
- **B.** Il link-local non copia la fine del globale: o lo scrivi tu, o è EUI-64.
- **C.** Corretta: `fe80::` più l'identificativo EUI-64 modificato costruito dal MAC dell'interfaccia.
- **D.** Il globale e il link-local sono due indirizzi distinti, con ruoli diversi.

Rileggi [19.3 in L19](L19_ipv6_prefissi.md#l19_3).

<a id="s-v-l35-10"></a>
### Soluzione V-L35-10

Il router cerca `203.0.113.80` nella tabella: nessuna riga lo contiene e non c'è default. **Scarta** il pacchetto e manda al server un ICMP **Destination Unreachable**. Il server vede risposte del tipo «Host di destinazione non raggiungibile» (in Packet Tracer `Reply from 192.168.10.161: Destination host unreachable.`), che arrivano dall'indirizzo del router. Rileggi [34.6 in L34](L34_router_decide.md#l34_6).

<a id="s-v-l35-11"></a>
### Soluzione V-L35-11

**Risposta corretta: A.**

- **A.** Corretta.
- **B.** Router e PC sono **entrambi** MDI: stessa famiglia.
- **C.** Il cavo console serve a configurare il router dal PC, non a far passare traffico di rete.
- **D.** Si adattano solo le porte con Auto-MDIX, che qui per ipotesi non c'è.

Rileggi [9.5 in L09](L09_rame.md#l09_5).

<a id="s-v-l35-12"></a>
### Soluzione V-L35-12

`ip address 192.168.10.225 255.255.255.240`. Il `/28` è un blocco di 16: da .224 (rete) a .239 (broadcast). L'ultimo host è **`.238`**. Rileggi [15.6 in L15](L15_subnetting_1.md#l15_6).

---

<a id="l35_k"></a>
## 35.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L35-01 | Stato iniziale delle interfacce di un router Cisco? | Spente (`administratively down`): serve `no shutdown` |
| K-L35-02 | Come si scrive la maschera in `ip address`? | In decimale: `ip address 192.168.10.161 255.255.255.224` |
| K-L35-03 | Comando globale per il routing IPv6? | `ipv6 unicast-routing` |
| K-L35-04 | Come si fissa il link-local di un'interfaccia? | `ipv6 address fe80::1 link-local` |
| K-L35-05 | `down/down` in `show ip interface brief`? | Problema fisico: cavo o apparato remoto |
| K-L35-06 | Quali route crea un'interfaccia up/up con indirizzo? | `C` (la rete) e `L` (l'indirizzo del router, /32 o /128) |
| K-L35-07 | Che cosa succede alle connesse se l'interfaccia scende? | Spariscono dalla tabella |
| K-L35-08 | Comando per gli indirizzi IPv6 e lo stato delle interfacce? | `show ipv6 interface brief` |
| K-L35-09 | Cavo fra router e switch? | Dritto (con Auto-MDIX va bene qualunque) |
| K-L35-10 | Che cos'è il gateway dei PC di una LAN collegata al router? | L'indirizzo dell'interfaccia del router in quella rete |

---

<a id="l35_f"></a>
## Fonti della lezione

- Cisco, *Cisco 4000 Series ISRs Software Configuration Guide, Cisco IOS XE 17*: nomi delle interfacce, `shutdown`, `negotiation auto`.
- Cisco, *IP Addressing Configuration Guide, Cisco IOS XE 17.x* (IPv4 e IPv6): `ip address`, `ipv6 address … link-local`, `ipv6 unicast-routing`.
- Cisco, *Hardware Installation Guide for the Cisco 1000 Series Integrated Services Router* (29/10/2025) (porte WAN e porte di switch integrate).
- R. Hinden, S. Deering, *IP Version 6 Addressing Architecture*, RFC 4291, 2006 (link-local, `fe80::/10`).
- T. Narten e altri, *Neighbor Discovery for IP version 6*, RFC 4861, 2007 (annunci del router).
- Cisco Networking Academy, Packet Tracer: modello ISR4331 e messaggi di log.
- Cisco, *Cisco 4000 Family Integrated Services Router Data Sheet* (porte integrate dell'ISR4331: rame e SFP).
- Cisco Press, *Routing Concepts* (da *Routing and Switching Essentials v6 Companion Guide*), 1/1/2018 (interfacce del router spente per impostazione predefinita): <https://www.ciscopress.com/articles/article.asp?p=2756479&seqNum=4>.
- Cisco, programma ufficiale dell'esame 200-301 v2.0, obiettivo 2.1.a.

Gli output sono abbreviati con `…`; il MAC dell'interfaccia è un esempio. I messaggi di errore di IOS (`Bad mask…`, `… overlaps with …`) e alcune righe di `show running-config` possono cambiare leggermente fra versioni e in Packet Tracer. Il Panificio Gallo è un caso inventato.

---

[← Lezione 34 · Come decide un router](L34_router_decide.md) · [Indice](../README.md#indice) · [Lezione 36 · Routing fra VLAN →](L36_inter_vlan.md)
