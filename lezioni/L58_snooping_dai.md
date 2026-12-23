<a id="l58"></a>
# Lezione 58 · DHCP snooping, DAI e RA guard

*Parte VIII · Difendere la rete*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratorio compreso. La pausa naturale è dopo il paragrafo 58.5. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio 58.8. |
| **Prima di questa lezione** | [L43 DHCPv4](L43_dhcpv4.md#l43_3) (i quattro messaggi, il lease), [L20 ARP](L20_arp.md) (richieste, risposte, ARP spoofing) e [L19 IPv6: prefissi e assegnazione](L19_ipv6_prefissi.md) (SLAAC e annunci del router). |
| **Esame CCNA v2.0** | 4.7.a, b, d: le difese di livello 2 contro server DHCP abusivi (DHCP snooping), ARP falsi (Dynamic ARP Inspection) e annunci IPv6 falsi (RA guard). |

**Alla fine di questa lezione saprai:**

1. spiegare come un **server DHCP abusivo** inganna i client, anche senza cattive intenzioni;
2. distinguere porte **fidate** e **non fidate** e configurare il **DHCP snooping**, con il limite di messaggi al secondo;
3. leggere il **database dei binding** e dire a che cosa serve;
4. riconoscere l'effetto collaterale dell'**opzione 82** e rimediare;
5. configurare la **Dynamic ARP Inspection** (DAI) e trattare i dispositivi con **indirizzo fisso** con un'ACL ARP;
6. spiegare che cosa fa la **RA guard** in IPv6 e leggere una policy di base.

---

<a id="l58_1"></a>
## 58.1 Il problema di oggi: il server DHCP abusivo

Un caso inventato. L'**Agenzia assicurativa Bassi** ha venti postazioni sulla VLAN 10, rete `10.10.10.0/24`, gateway `10.10.10.1`. Gli indirizzi li distribuisce un server DHCP, `10.10.10.5`.

Giovedì pomeriggio un impiegato trova debole il Wi-Fi della sala riunioni. Porta da casa un vecchio router Wi-Fi e lo collega alla presa a muro, infilando il cavo in una delle porte **LAN** del router. Il Wi-Fi adesso è fortissimo. Tutti contenti.

Venerdì mattina metà dell'agenzia non lavora: il programma delle polizze non si apre, la stampante non si trova. L'altra metà non ha nessun problema. Su uno dei PC fermi leggi:

```
   Indirizzo IPv4. . . . . . . . . . . . : 192.168.0.104(Preferenziale)
   Subnet mask . . . . . . . . . . . . . : 255.255.255.0
   Gateway predefinito . . . . . . . . . : 192.168.0.1
   Server DHCP . . . . . . . . . . . . . : 192.168.0.1
   Server DNS . . . . . . . . . . . . . : 192.168.0.1
```

Nessuno ha mai configurato una rete `192.168.0.0/24` in agenzia.

<a id="l58_p"></a>
### Prova a indovinare

<a id="p-l58-01"></a>
**Prova a indovinare · P-L58-01** · *previsione*

Perché solo **metà** dei PC ha ricevuto l'indirizzo sbagliato?

- **A.** Perché il server DHCP vero aveva finito gli indirizzi.
- **B.** Perché ogni client accetta di solito la **prima** offerta che arriva: in alcuni casi ha risposto prima il router di casa.
- **C.** Perché il router di casa serve solo i client Wi-Fi.
- **D.** Perché lo switch divide le richieste a metà fra i due server.

<a id="p-l58-02"></a>
**Prova a indovinare · P-L58-02** · *previsione*

Il DHCP snooping divide le porte in fidate e non fidate, e sulle non fidate scarta le risposte dei server DHCP. Quando lo attivi, tutte le porte partono **non fidate**. Che cosa succede se ti dimentichi di indicare la porta del server vero?

- **A.** Niente: lo switch riconosce da solo il server vero.
- **B.** Il server abusivo viene bloccato e quello vero continua a funzionare.
- **C.** Nessun client riceve più un indirizzo, nemmeno dal server vero.
- **D.** I client ricevono l'indirizzo solo dal server abusivo.

Le risposte arriveranno nei paragrafi 58.2 e 58.3.

<a id="l58_r"></a>
### Cosa ti serve già sapere

<a id="r-l58-01"></a>
**Controllo lampo · R-L58-01**

Elenca i quattro messaggi DHCP di un client nuovo. Quali manda il **client** e quali il **server**?

<details>
<summary>Riscontro</summary>

**Discover** (client), **Offer** (server), **Request** (client), **Ack** (server). Rileggi [43.3 in L43](L43_dhcpv4.md#l43_3).

</details>

<a id="r-l58-02"></a>
**Controllo lampo · R-L58-02**

Come fa l'ARP spoofing a ingannare un PC?

<details>
<summary>Riscontro</summary>

Un dispositivo manda messaggi ARP falsi: «l'IP del gateway è al **mio** MAC». Il PC aggiorna la tabella ARP e consegna a lui i frame destinati al gateway. Rileggi [20.6 in L20](L20_arp.md#l20_6).

</details>

<a id="r-l58-03"></a>
**Controllo lampo · R-L58-03**

In una rete IPv6 con SLAAC, da chi un PC impara il prefisso e il gateway?

<details>
<summary>Riscontro</summary>

Dagli **annunci del router** (*Router Advertisement*, RA), mandati in multicast a `ff02::1`. Il gateway è il link-local di chi ha mandato l'annuncio. Rileggi [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

</details>

---

<a id="l58_2"></a>
## 58.2 Un protocollo che si fida di tutti

Il DHCP è nato in un'epoca di fiducia. Il client grida «qualcuno mi dà un indirizzo?» in broadcast, e **chiunque** può rispondere. Non c'è nessuna prova d'identità: un'Offer è un'Offer.

Un router Wi-Fi di casa ha acceso, di fabbrica, un server DHCP sulle sue porte LAN. Collegato alla rete dell'agenzia da una di quelle porte, riceve i Discover di tutti e risponde, con la sua rete `192.168.0.0/24`, sé stesso come gateway e sé stesso come DNS.

Ecco la risposta a **P-L58-01**: è la **B**. I due server rispondono entrambi, e il client di solito sceglie l'offerta che arriva **per prima**. Chi ha dovuto chiedere un indirizzo nuovo, per esempio perché ha acceso il PC con il lease ormai scaduto, e ha ricevuto per prima l'offerta sbagliata è finito nella rete del router di casa. Chi aveva ancora un lease valido ha rinnovato in unicast con il server vero, e non si è accorto di niente. Il server vero non aveva finito gli indirizzi (**A**): quelli finiti non spiegano un `192.168.0.104`. Il router di casa serve chiunque sia collegato al suo lato LAN, via cavo o via radio (**C**). E lo switch non sa che cosa sia una «richiesta DHCP» (**D**): inonda il broadcast su tutte le porte della VLAN (L12). Per ora.

Qui il danno è un disservizio: le vittime hanno il gateway sbagliato e non raggiungono i servizi dell'agenzia. Un server DHCP abusivo **malintenzionato** (*rogue DHCP server*) farebbe di peggio: darebbe indirizzi della rete giusta, ma con **sé stesso** come gateway o come DNS. Tutto sembrerebbe funzionare, e il traffico passerebbe da lui: è un uomo nel mezzo ([53.5 in L53](L53_sicurezza_concetti.md#l53_5)).

C'è anche l'attacco opposto, l'**esaurimento degli indirizzi** (*DHCP starvation*): un programma chiede centinaia di indirizzi con MAC inventati, finché il server vero non ne ha più. Spesso è il primo passo per lasciare campo libero al server abusivo.

<a id="q-l58-01"></a>
**Ferma e prova · Q-L58-01** · *scelta singola*

Stai sul PC con l'indirizzo `192.168.0.104`. Quale riga di `ipconfig /all` ti porta più direttamente al colpevole?

- **A.** Subnet mask: `255.255.255.0`.
- **B.** Server DHCP: `192.168.0.1`.
- **C.** Suffisso DNS specifico per connessione.
- **D.** Indirizzo fisico del PC.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** È la stessa maschera della rete vera: non dice niente.
- **B.** Corretta: il server che ha dato l'indirizzo non è `10.10.10.5`. Con `arp -a` sul PC trovi il MAC di `192.168.0.1`, e con `show mac address-table address …` sullo switch la **porta** a cui è collegato.
- **C.** Può dare un indizio, ma non dice dov'è il server.
- **D.** È il MAC della vittima, non del colpevole.

</details>

---

<a id="l58_3"></a>
## 58.3 DHCP snooping: porte fidate e non fidate

Lo switch è nella posizione ideale per rimediare: ogni messaggio passa da lui, e lui sa **da quale porta** è entrato. Un server DHCP sta in un posto preciso; da tutte le altre porte le risposte di un server non dovrebbero arrivare **mai**.

È l'idea del **DHCP snooping** (*to snoop*: «ficcare il naso»). Lo switch esamina i messaggi DHCP delle VLAN che gli indichi e divide le porte in due categorie:

- **fidate** (*trusted*): da qui possono arrivare i messaggi di un server. Sono le porte verso il server DHCP e verso gli **altri apparati di rete** che portano a lui;
- **non fidate** (*untrusted*): tutte le altre. Da qui si accettano solo i messaggi dei **client**.

<a id="t-l58-01"></a>
**Tabella 58.1 · T-L58-01** · che cosa controlla lo switch in ingresso

| Messaggio | Da porta fidata | Da porta non fidata |
| --- | --- | --- |
| Discover, Request (client) | inoltrati | controllati: il MAC di origine del frame deve coincidere con quello scritto nel messaggio; inoltrati **solo verso le porte fidate** |
| Offer, Ack, NAK (server) | inoltrati | **scartati** |
| Release, Decline (client) | inoltrati | scartati se arrivano da una porta diversa da quella registrata per quell'indirizzo |

Una conseguenza comoda: con lo snooping attivo, il router di casa su una porta non fidata non **riceve** nemmeno i Discover degli altri client.

<a id="f-l58-01"></a>
**Figura 58.1**

![Uno switch con DHCP snooping. Le risposte del server DHCP vero entrano da una porta fidata e raggiungono il PC; le risposte di un router domestico collegato a una porta non fidata vengono scartate. Dopo l'Ack lo switch registra MAC, indirizzo IP, VLAN e porta del PC.](../figure/L58/F-L58-01.svg)

DHCP snooping: l'Offer del server vero entra da una porta fidata e passa; quella del router di casa entra da una porta non fidata e viene scartata.

<a id="es-l58-01"></a>
**Esempio svolto · ES-L58-01** · lo switch dell'agenzia

Su `SW-BASSI`, un Catalyst con IOS XE, il server DHCP è sulla `Gi1/0/23`.

```
SW-BASSI(config)# ip dhcp snooping
SW-BASSI(config)# ip dhcp snooping vlan 10
SW-BASSI(config)# interface GigabitEthernet1/0/23
SW-BASSI(config-if)# description Server DHCP 10.10.10.5
SW-BASSI(config-if)# ip dhcp snooping trust
SW-BASSI(config-if)# exit
SW-BASSI(config)# interface range GigabitEthernet1/0/1 - 22
SW-BASSI(config-if-range)# ip dhcp snooping limit rate 10
```

1. `ip dhcp snooping` accende la funzione sullo switch. **Da sola non basta.**
2. `ip dhcp snooping vlan 10` dice in quali VLAN lavorare. Servono **tutti e due** i comandi.
3. `ip dhcp snooping trust` sulla sola porta del server. Non esiste un comando «untrust» da scrivere: non fidata è la condizione di partenza.
4. `limit rate 10`: al massimo 10 messaggi DHCP **al secondo** dalle porte dei client. Un PC normale ne manda una manciata in tutto; un programma che tenta la *starvation* molti di più. Chi supera il limite finisce in **err-disabled** (L57), con la causa `dhcp-rate-limit`. Senza questo comando non c'è limite.

Verso il gateway (`Gi1/0/24`) la fiducia non serve: quel router non distribuisce indirizzi.

**Il ragionamento in breve:** prima trova **da dove** arrivano le risposte legittime, poi rendi fidate quelle porte e nient'altro.

Ecco la risposta a **P-L58-02**: è la **C**. Se nessuna porta è fidata, anche le Offer del server vero vengono scartate: nessuno riceve più un indirizzo. Lo switch non può sapere quale server è quello buono (**A**); glielo dici tu con `trust`. La **B** sarebbe vera con la porta giusta fidata; la **D** è impossibile, perché anche il server abusivo sta su una porta non fidata. Il guaio è subdolo: chi ha un lease valido continua a lavorare, e l'errore si scopre ore dopo.

Controlliamo:

```
SW-BASSI# show ip dhcp snooping
Switch DHCP snooping is enabled
…
DHCP snooping is configured on following VLANs:
10
DHCP snooping is operational on following VLANs:
10
…
Insertion of option 82 is enabled
…
Verification of hwaddr field is enabled
…
Interface                  Trusted    Allow option    Rate limit (pps)
-----------------------    -------    ------------    ----------------
GigabitEthernet1/0/1       no         no              10
…
GigabitEthernet1/0/23      yes        yes             unlimited
```

E quando il router di casa ci riprova, nel log dello switch:

```
%DHCP_SNOOPING-5-DHCP_SNOOPING_UNTRUSTED_PORT: DHCP_SNOOPING drop message on untrusted port, message type: DHCPOFFER, MAC sa: 0c80.63a1.77e2
```

> **Errore tipico · Acceso, ma su nessuna VLAN.** `show ip dhcp snooping` dice *enabled*, ma l'elenco delle VLAN è vuoto: manca `ip dhcp snooping vlan …`. Lo switch non controlla niente.

<a id="q-l58-02"></a>
**Ferma e prova · Q-L58-02** · *scelta singola*

Due switch, `SW-A` e `SW-B`, sono uniti da un trunk. Il server DHCP è collegato a `SW-A`. Su tutti e due è attivo lo snooping. Quale porta deve essere fidata **su `SW-B`** perché i suoi PC ricevano un indirizzo?

- **A.** Le porte dei PC.
- **B.** Nessuna: il server è su un altro switch.
- **C.** La porta del trunk verso `SW-A`.
- **D.** Tutte le porte.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Dai PC arrivano solo messaggi di client: non serve fiducia, anzi è proprio lì che non va data.
- **B.** Le Offer entrano in `SW-B` dal trunk: se non è fidato, vengono scartate lì.
- **C.** Corretta: fidata è la porta **da cui arrivano** le risposte, anche se il server è due switch più in là.
- **D.** Sarebbe come spegnere lo snooping.

</details>

---

<a id="l58_4"></a>
## 58.4 Il registro dei binding

Mentre controlla, lo switch prende appunti. A ogni Ack che consegna a un client su una porta non fidata scrive una riga nel **database dei binding** (*DHCP snooping binding database*; *binding* = «legame»):

```
SW-BASSI# show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  --------------------
70:B5:E8:12:4C:01   10.10.10.121     82640       dhcp-snooping   10    GigabitEthernet1/0/3
70:B5:E8:12:4D:9A   10.10.10.122     79115       dhcp-snooping   10    GigabitEthernet1/0/4
…
Total number of bindings: 14
```

Una riga dice: «il dispositivo con **questo MAC** ha ricevuto **questo IP**, in **questa VLAN**, su **questa porta**, ancora per tanti secondi». La riga sparisce quando il lease scade o il client manda un Release.

È un registro prezioso, perché contiene la **verità** su chi ha quale indirizzo. Fra due paragrafi servirà a smascherare gli ARP falsi. Una funzione parente, *IP Source Guard*, lo usa per scartare i pacchetti con IP di origine falso (oltre il programma d'esame).

Attento a tre cose:

- un dispositivo con **indirizzo fisso** non parla con il DHCP, quindi **non compare**;
- i lease dati **prima** di attivare lo snooping non compaiono finché il client non rinnova;
- il registro sta in memoria: al riavvio dello switch si perde. Per conservarlo: `ip dhcp snooping database flash:dhcp-snooping.db`.

> **All'esame.** Non confondere i due elenchi. `show ip dhcp binding` si usa sul **server** DHCP (L43) e dice che cosa è stato prestato. `show ip dhcp snooping binding` si usa sullo **switch** e aggiunge **VLAN e porta**.

<a id="q-l58-03"></a>
**Ferma e prova · Q-L58-03** · *vero o falso, con motivazione*

«La stampante dell'agenzia, con indirizzo fisso `10.10.10.31`, deve comparire in `show ip dhcp snooping binding`; se manca, lo snooping è configurato male.»

<details>
<summary>Riscontro</summary>

**Falso.** Il registro si riempie osservando gli Ack del DHCP. Un dispositivo con indirizzo fisso non ne riceve, quindi la sua assenza è normale. Diventerà un problema solo quando userai il registro per altri controlli (58.6).

</details>

---

<a id="l58_5"></a>
## 58.5 All'officina: l'opzione 82 e la mattina senza indirizzi

È il terzo passo del piano di Marta (L53): le difese contro i falsi server. All'officina il server DHCP è `R1-OFFICINA` (L43), collegato a `SW1-UFFICIO` sulla Fa0/24. Su SW1 rendi fidate:

- **Fa0/24**, verso R1;
- **Port-channel1** e **Fa0/23**, verso gli altri due switch: anche loro faranno snooping, quindi i messaggi che arrivano di lì sono già stati controllati. Il comando si scrive sul **Port-channel1**, non sulle due porte che lo compongono (L32);
- **Fa0/21**, verso il controller Wi-Fi ([50.6](L50_architetture_wireless.md#l50_6)): alcuni controller fanno da relay fra i client radio e il server DHCP (i vecchi AireOS lo fanno di fabbrica, i Catalyst 9800 solo se li configuri così). Lo switch scarta i messaggi con un relay già scritto dentro, se arrivano da una porta non fidata: con la porta fidata funzionano tutti e due i casi.

```
SW1-UFFICIO(config)# ip dhcp snooping
SW1-UFFICIO(config)# ip dhcp snooping vlan 10,20,30,40,50
SW1-UFFICIO(config)# interface Port-channel1
SW1-UFFICIO(config-if)# ip dhcp snooping trust
SW1-UFFICIO(config-if)# interface FastEthernet0/21
SW1-UFFICIO(config-if)# ip dhcp snooping trust
SW1-UFFICIO(config-if)# interface range FastEthernet0/23 - 24
SW1-UFFICIO(config-if-range)# ip dhcp snooping trust
```

Lo stesso sugli altri due switch. `SW3-OFFICINA` rende fidate **tutte e due** le sue porte verso la rete, Gi0/1 e Gi0/2: di solito le risposte di R1 arrivano dalla prima, ma se quel cavo si rompe arrivano dalla seconda (L31). Le porte di `SW2-MAGAZZINO` le deciderai tu in CT-L58-01. Tutto giusto. Eppure la mattina dopo un portatile nuovo, collegato con il cavo in ufficio, resta con un indirizzo `169.254`. Le porte fidate sono quelle giuste. Che cosa è successo?

Il colpevole è una comodità attiva per impostazione predefinita: l'**opzione 82** (*relay agent information option*). Quando lo switch fa snooping, **aggiunge** ai messaggi dei client un'etichetta che dice da quale switch e da quale porta arrivano. In una grande rete il server può usarla per scegliere l'indirizzo.

Ma secondo le regole quell'etichetta la mette un **relay** (L43), e un relay scrive sempre il proprio indirizzo nel campo **giaddr**. Lo switch aggiunge l'etichetta **senza** toccare giaddr, che resta `0.0.0.0`. Il server DHCP di IOS vede un messaggio contraddittorio, «sono passato da un relay, ma il relay non c'è», e lo **scarta** senza rispondere. Solo con il debug su R1 (`debug ip dhcp server packet`, da usare con prudenza) si leggerebbe il motivo:

```
DHCPD: inconsistent relay information.
DHCPD: relay information option exists, but giaddr is zero.
```

<a id="t-l58-02"></a>
**Tabella 58.2 · T-L58-02** · due rimedi per l'opzione 82

| Dove | Comando | Quando sceglierlo |
| --- | --- | --- |
| Sugli **switch** | `no ip dhcp snooping information option` | quando nessuno usa l'opzione 82: il caso dell'officina e di quasi tutte le reti piccole |
| Sul **router** server | `ip dhcp relay information trust-all` (tutte le interfacce) o, per interfaccia, `ip dhcp relay information trusted` | quando l'opzione serve, o non puoi toccare gli switch |

Il tecnico sceglie il primo, su tutti e tre gli switch:

```
SW1-UFFICIO(config)# no ip dhcp snooping information option
```

Un `ipconfig /renew`, e il portatile riceve il suo indirizzo. Altri server DHCP ignorano l'etichetta e rispondono lo stesso: per questo all'agenzia Bassi, con un altro tipo di server, il problema non si è visto.

<a id="cg-l58-01"></a>
**Caso guidato · CG-L58-01** · tre segnalazioni, tre cause

Completa. In tutti i casi lo snooping è stato appena attivato.

1. Nessun PC nuovo di uno switch riceve l'indirizzo. `show ip dhcp snooping` mostra `Trusted: no` su **tutte** le porte. Manca **____** sulla porta **____**.
2. Porte fidate corrette, server DHCP su un router IOS **senza relay**, i Discover arrivano al router ma nessuna Offer torna. La causa probabile è l'**____**, perché giaddr vale **____**.
3. Un solo utente è fermo: la sua porta è `err-disabled`, causa `dhcp-rate-limit`. Ha collegato uno switch con dieci PC che si accendono insieme. Il limite era **____** al secondo. Che cosa decidi? **____**

<details>
<summary>Riscontro</summary>

1. Manca **`ip dhcp snooping trust`** sulla porta **da cui arrivano le risposte del server** (il server stesso o il trunk verso di lui).
2. L'**opzione 82** inserita dallo switch; giaddr vale **`0.0.0.0`**. Rimedio: `no ip dhcp snooping information option` sugli switch, oppure `ip dhcp relay information trust-all` sul router.
3. Il limite era quello configurato con `limit rate` (per esempio **10** messaggi). Prima domanda: quello switch è **autorizzato**? Se no, si toglie. Se sì, si alza il limite su quella porta, poi `shutdown` e `no shutdown` (L57).

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: quali messaggi vengono scartati su una porta non fidata? Che cosa contiene una riga del registro dei binding? Perché R1 ha scartato i messaggi con l'opzione 82?

---

<a id="l58_6"></a>
## 58.6 DAI: il registro smaschera gli ARP falsi

In [20.6](L20_arp.md#l20_6) ti avevamo fatto una promessa. Ricordi l'**ARP spoofing**? Un dispositivo nella VLAN manda a tutti risposte ARP false: «`192.168.10.161`, il gateway, è al mio MAC». Anche ARP si fida di tutti: i PC aggiornano la tabella e mandano **a lui** il traffico per Internet. Lui lo legge, lo inoltra al gateway vero, e nessuno si accorge di niente.

Adesso, però, lo switch ha un registro che dice chi ha quale indirizzo. La **Dynamic ARP Inspection** (**DAI**) lo usa così: ferma ogni messaggio ARP che entra da una porta non fidata e confronta la coppia «IP del mittente, MAC del mittente» (T-L20-01) con il registro dei binding.

- La coppia c'è, sulla porta giusta: l'ARP passa.
- La coppia non c'è: l'ARP è **scartato**, e nel log compare una riga.

<a id="f-l58-02"></a>
**Figura 58.2**

![Lo switch confronta i messaggi ARP con il registro dei binding. L'ARP del PC di Marta corrisponde a una riga e passa; l'ARP di un PC che dichiara di avere l'indirizzo del gateway non corrisponde a nessuna riga e viene scartato. Gli ARP del router arrivano da una porta fidata e non vengono controllati.](../figure/L58/F-L58-02.svg)

La DAI confronta ogni ARP in arrivo da una porta non fidata con il registro dei binding: l'ARP vero passa, quello che finge di essere il gateway viene scartato.

**La configurazione** ha due parti: quali porte fidate, e in quali VLAN. Meglio in quest'ordine: se accendessi prima la VLAN, per un momento verrebbero scartati anche gli ARP del router.

```
SW1-UFFICIO(config)# interface Port-channel1
SW1-UFFICIO(config-if)# ip arp inspection trust
SW1-UFFICIO(config-if)# interface FastEthernet0/21
SW1-UFFICIO(config-if)# ip arp inspection trust
SW1-UFFICIO(config-if)# interface range FastEthernet0/23 - 24
SW1-UFFICIO(config-if-range)# ip arp inspection trust
SW1-UFFICIO(config-if-range)# exit
SW1-UFFICIO(config)# ip arp inspection vlan 10,20,30,50
```

Mancano di proposito tre VLAN. La 60 (telecamere) e la 99 (gestione) hanno **solo** indirizzi fissi: il registro sarebbe vuoto, e per accendervi la DAI servirebbe un'ACL ARP completa. La 40, quella degli ospiti, arriva tutta dal controller Wi-Fi, cioè da una porta fidata che la DAI non controllerebbe.

La fiducia della DAI è **separata** da quella dello snooping: sono due comandi diversi e vanno dati entrambi. Le porte sono spesso le stesse, ma il criterio cambia: fidata per la DAI è una porta dietro cui stanno dispositivi che **non sono nel registro** e che controlla già qualcun altro (un altro switch con la DAI, il controller Wi-Fi), oppure un router con indirizzi fissi.

Sulle porte non fidate la DAI applica da sola un limite di **15 messaggi ARP al secondo**; oltre, la porta va in err-disabled (causa `arp-inspection`). Si cambia con `ip arp inspection limit rate …`.

**I dispositivi con indirizzo fisso.** Attiva la DAI così com'è, e dopo pochi minuti i PC non trovano più il **server del gestionale** `.170` né la **stampante** `.171`. Hanno indirizzi fissi: nel registro non ci sono, e i loro ARP, **veri**, vengono scartati. La soluzione è un'**ACL ARP**: un elenco scritto a mano delle coppie IP–MAC ammesse. (In Packet Tracer `arp access-list` e `ip arp inspection filter` non ci sono: qui lavori sul testo, e in A-L58-03 su carta.)

<a id="es-l58-02"></a>
**Esempio svolto · ES-L58-02** · i due indirizzi fissi dell'ufficio

```
SW1-UFFICIO(config)# arp access-list STATICI-UFFICIO
SW1-UFFICIO(config-arp-nacl)# permit ip host 192.168.10.170 mac host 00d8.61a4.0170
SW1-UFFICIO(config-arp-nacl)# permit ip host 192.168.10.171 mac host a45e.600b.3c9f
SW1-UFFICIO(config-arp-nacl)# exit
SW1-UFFICIO(config)# ip arp inspection filter STATICI-UFFICIO vlan 10
```

1. Ogni riga è una coppia: questo IP, con questo MAC. Il primo MAC è quello del server (d'esempio), il secondo è quello sull'etichetta della stampante.
2. `ip arp inspection filter` collega l'ACL alla VLAN 10.
3. La DAI guarda **prima** l'ACL. Se una riga corrisponde, decide lei. Se nessuna corrisponde, si passa al registro dei binding: i PC in DHCP continuano a funzionare. (Con la parola `static` in fondo al comando, invece, il registro non verrebbe consultato: chi non è nell'ACL resta fuori.)

Gli altri indirizzi fissi stanno altrove: l'etichettatrice `.201` e il disco di rete delle copie serali `.173` sono su SW2, la stazione di diagnosi `.210` su SW3. Le loro righe vanno **su quegli switch**, perché l'ARP si controlla dove entra. Su SW3, per esempio:

```
SW3-OFFICINA(config)# arp access-list STATICI-OFFICINA
SW3-OFFICINA(config-arp-nacl)# permit ip host 192.168.10.210 mac host 3c52.826a.19e4
SW3-OFFICINA(config-arp-nacl)# exit
SW3-OFFICINA(config)# ip arp inspection filter STATICI-OFFICINA vlan 30
SW3-OFFICINA(config)# interface range GigabitEthernet0/1 - 2
SW3-OFFICINA(config-if-range)# ip arp inspection trust
SW3-OFFICINA(config-if-range)# exit
SW3-OFFICINA(config)# ip arp inspection vlan 10,20,30,50
```

**Il ragionamento in breve:** DHCP → registro, automatico. Indirizzo fisso → riga nell'ACL ARP. Apparati di rete → porta fidata.

> **Errore tipico · Accendere la DAI il giorno stesso dello snooping.** I PC con un lease vecchio non sono ancora nel registro, e i loro ARP verrebbero scartati: si fermerebbe tutto l'ufficio. Attiva lo snooping, aspetta che i lease si rinnovino (all'officina durano un giorno: il rinnovo arriva a metà), controlla con `show ip dhcp snooping binding` che ci siano tutti, scrivi l'ACL per gli indirizzi fissi, e **solo dopo** accendi la DAI. Per la stessa ragione conviene salvare il registro su flash (58.4): dopo un riavvio, senza registro, la DAI fermerebbe tutti.

**La verifica.** Il tecnico prova a fare l'attaccante, d'accordo con Marta, con il suo portatile sulla Fa0/3:

```
%SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Res) on Fa0/3, vlan 10.([70b5.e899.0c41/192.168.10.161/001a.2b3c.4d5e/192.168.10.175/…])
```

Dentro le parentesi ci sono, nell'ordine: MAC del mittente, IP che dichiara, MAC e IP del destinatario, ora. Si legge: «da Fa0/3 qualcuno con MAC `70b5.e899.0c41` ha detto al PC di Marta di **essere** `192.168.10.161`». Colpevole e porta, in una riga.

```
SW1-UFFICIO# show ip arp inspection vlan 10
…
 Vlan     Configuration    Operation   ACL Match          Static ACL
 ----     -------------    ---------   ---------          ----------
   10     Enabled          Active      STATICI-UFFICIO    No
…
SW1-UFFICIO# show ip arp inspection statistics vlan 10
 Vlan      Forwarded        Dropped     DHCP Drops      ACL Drops
 ----      ---------        -------     ----------      ---------
   10           8412             37             37              0
…
```

*DHCP Drops* conta gli ARP scartati perché senza una riga nel registro: qui i 37 tentativi del tecnico.

> **Sotto il cofano · Controlli in più.** `ip arp inspection validate src-mac dst-mac ip` aggiunge tre verifiche: il MAC di origine del frame deve coincidere con il MAC del mittente scritto nell'ARP; nelle risposte, quello di destinazione con il MAC del destinatario; e gli IP devono essere sensati (non `0.0.0.0`, broadcast o multicast). Sono spente per impostazione predefinita, e vanno scritte tutte nello **stesso** comando: un secondo comando sostituisce il primo.

<a id="q-l58-04"></a>
**Ferma e prova · Q-L58-04** · *scelta singola*

Con la DAI attiva sulla VLAN 10, un nuovo scanner con indirizzo fisso `192.168.10.172` non è raggiungibile. Nel log: `DHCP_SNOOPING_DENY … 192.168.10.172 …`. Qual è il rimedio più corretto?

- **A.** Rendere fidata per la DAI la porta dello scanner.
- **B.** Disattivare la DAI sulla VLAN 10.
- **C.** Aggiungere la coppia IP–MAC dello scanner all'ACL ARP.
- **D.** Aggiungere `ip dhcp snooping trust` sulla porta dello scanner.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Funzionerebbe, ma chi collegasse un PC a quella presa potrebbe mandare qualsiasi ARP falso.
- **B.** Toglie la difesa a tutta la VLAN per un dispositivo.
- **C.** Corretta: ammette quella sola coppia. (In alternativa, una prenotazione DHCP sul server farebbe entrare lo scanner nel registro.)
- **D.** La fiducia dello snooping riguarda i messaggi DHCP dei server, non gli ARP, e aprirebbe la porta a un server abusivo.

</details>

---

<a id="l58_7"></a>
## 58.7 RA guard: lo stesso inganno, in IPv6

In IPv6 il gateway non lo dà il DHCP: lo annuncia il router con i **Router Advertisement** (L19). E, come hai ormai capito, anche qui **chiunque** può annunciarsi. Un dispositivo che manda RA falsi (*rogue RA*) diventa il gateway IPv6 di tutta la VLAN; e poiché i sistemi moderni preferiscono spesso IPv6, può attirare traffico anche in reti dove nessuno ha mai configurato IPv6. Anche qui la causa più comune non è un attacco: è un router di casa, o un PC che condivide la connessione.

La **RA guard** applica la solita idea: gli annunci dei router si accettano solo dalle porte dei router. Sui Catalyst con IOS XE si scrive una **policy** che dice che tipo di dispositivo c'è dietro la porta, e la si attacca all'interfaccia:

```
SW1-UFFICIO(config)# ipv6 nd raguard policy PORTE-HOST
SW1-UFFICIO(config-nd-raguard)# device-role host
SW1-UFFICIO(config-nd-raguard)# exit
SW1-UFFICIO(config)# ipv6 nd raguard policy PORTE-ROUTER
SW1-UFFICIO(config-nd-raguard)# device-role router
SW1-UFFICIO(config-nd-raguard)# exit
SW1-UFFICIO(config)# interface range FastEthernet0/1 - 6
SW1-UFFICIO(config-if-range)# ipv6 nd raguard attach-policy PORTE-HOST
SW1-UFFICIO(config-if-range)# exit
SW1-UFFICIO(config)# interface FastEthernet0/24
SW1-UFFICIO(config-if)# ipv6 nd raguard attach-policy PORTE-ROUTER
```

- `device-role host` (il valore **predefinito**): dietro c'è un PC, una stampante, un telefono. Gli RA in **ingresso** da qui vengono scartati.
- `device-role router`: dietro c'è un router. Gli RA passano, e la policy può aggiungere altri controlli, per esempio sul prefisso annunciato.

Usiamo i nomi di porta di Packet Tracer come nel resto del libro, ma attenzione: **il 2960 di Packet Tracer non ha la RA guard**, e nemmeno tutti gli switch Cisco. Nel simulatore c'è solo dalla versione 9.2, sullo switch C9200L: se ce l'hai, puoi provarla lì, ma non serve per i laboratori. Sullo switch vero le porte si chiamano `GigabitEthernet1/0/x`. Si controlla con `show ipv6 nd raguard policy PORTE-HOST`, che mostra il ruolo e le porte a cui la policy è attaccata.

> **Nel mondo reale · Le altre difese IPv6.** La RA guard fa parte di una famiglia, la *First Hop Security* («sicurezza del primo salto»). La *DHCPv6 guard* fa per DHCPv6 ciò che lo snooping fa per DHCPv4; l'ispezione del Neighbor Discovery fa per NS e NA (L21) ciò che la DAI fa per ARP. La RA guard di base non è perfetta: un attaccante esperto può provare a nasconderle gli annunci spezzandoli in frammenti (RFC 7113).

<a id="t-l58-03"></a>
**Tabella 58.3 · T-L58-03** · tre difese, una sola idea

| | DHCP snooping | DAI | RA guard |
| --- | --- | --- | --- |
| Ferma | server DHCP abusivi, *starvation* | ARP spoofing | RA IPv6 falsi |
| Esamina | messaggi DHCP | messaggi ARP | Router Advertisement |
| Confronta con | la categoria della porta | il registro dei binding e l'ACL ARP | il ruolo scritto nella policy |
| Di partenza le porte sono | non fidate | non fidate | `host`, se attacchi una policy senza indicare il ruolo |
| Dipende da | — | DHCP snooping (o ACL ARP) | — |

<a id="q-l58-05"></a>
**Ferma e prova · Q-L58-05** · *abbinamento*

Abbina il sintomo alla difesa che l'avrebbe impedito.

| Sintomo | Difesa |
| --- | --- |
| 1. Alcuni PC hanno un gateway IPv4 sbagliato e un «Server DHCP» sconosciuto | a. RA guard |
| 2. I PC hanno l'IP giusto, ma nella tabella ARP il gateway ha il MAC di un portatile | b. DHCP snooping |
| 3. I PC hanno un secondo gateway IPv6, un `fe80::…` che nessuno conosce | c. DAI |

<details>
<summary>Riscontro</summary>

**1–b, 2–c, 3–a.** Indirizzo sbagliato dal DHCP: snooping. MAC sbagliato in ARP: DAI. Gateway IPv6 sconosciuto: RA guard.

</details>

---

<a id="l58_8"></a>
## 58.8 Laboratorio: il server abusivo in trappola

<a id="a-l58-01"></a>
**Attività · A-L58-01** · DHCP snooping in Packet Tracer

Usa il file `L58_snooping.pkt`. Se non ce l'hai, costruisci: un router **ISR4331** (`R1-OFFICINA`), `G0/0/1` con `192.168.10.161/27`; uno switch **2960-24TT** (`SW1-UFFICIO`), router sulla Fa0/24; due PC in DHCP sulle Fa0/1 e Fa0/2; un **Server-PT** «Abusivo» sulla Fa0/10. Tutte le porte sono di accesso nella VLAN 10. Per semplicità non ci sono trunk, HSRP né altri switch.

1. Su R1 crea il pool:

```
R1-OFFICINA(config)# ip dhcp excluded-address 192.168.10.161 192.168.10.174
R1-OFFICINA(config)# ip dhcp excluded-address 192.168.10.189 192.168.10.190
R1-OFFICINA(config)# ip dhcp pool UFFICIO
R1-OFFICINA(dhcp-config)# network 192.168.10.160 255.255.255.224
R1-OFFICINA(dhcp-config)# default-router 192.168.10.161
```

2. Sull'Abusivo metti l'indirizzo `192.168.0.1/24` e, in *Services → DHCP*, accendi il servizio con gateway e DNS `192.168.0.1` e indirizzi da `192.168.0.100`.
3. Sui PC (*Desktop → IP Configuration*) passa da *Static* a *DHCP* più volte. Da chi arriva l'indirizzo?
4. Su SW1 attiva lo snooping **senza** porte fidate (`ip dhcp snooping`, `ip dhcp snooping vlan 10`, `no ip dhcp snooping information option`) e riprova. Che cosa succede?
5. Rendi fidata la Fa0/24 e riprova più volte.
6. Guarda `show ip dhcp snooping` e `show ip dhcp snooping binding`.
7. Metti `ip dhcp snooping limit rate 10` sulle porte Fa0/1–Fa0/23.

<details>
<summary>Che cosa aspettarsi</summary>

- Passo 3: a volte `192.168.10.175` o seguenti, a volte `192.168.0.100` o seguenti. Dipende da chi risponde prima; se vince sempre lo stesso server, spegni per un attimo l'altro per vedere tutti e due i casi.
- Passo 4: **nessun** indirizzo, da nessuno dei due: è P-L58-02 dal vivo. Il PC finisce su `169.254.x.x`.
- Passo 5: sempre e solo `192.168.10.x`. L'Abusivo è ancora acceso e collegato, ma le sue Offer muoiono sulla Fa0/10.
- Passo 6: Fa0/24 `yes` nella colonna *Trusted*; nel registro una riga per PC, con MAC, IP, VLAN 10 e porta.
- L'opzione 82: su apparati veri, dimenticare `no ip dhcp snooping information option` lascia i PC senza indirizzo anche con la porta fidata giusta (58.5). Packet Tracer può non riprodurre questo comportamento: scrivi il comando in ogni caso.
- Se al passo 5 un PC resta senza indirizzo e la tua configurazione è quella dei passi 4 e 5, può essere un limite del simulatore. Scrivi `no ip dhcp snooping`, fai prendere gli indirizzi ai PC, riaccendi lo snooping e riprova. Se non basta, fermati alla verifica del passo 6, colonna *Trusted* compresa: la configurazione è giusta.

</details>

<a id="a-l58-02"></a>
**Attività · A-L58-02** · variante senza istruzioni: il secondo switch

Aggiungi `SW2-MAGAZZINO` (2960-24TT), collegato a SW1 fra le porte Gi0/1 (di accesso nella VLAN 10 ai due capi), con un PC in DHCP sulla Fa0/2, nella VLAN 10. Sposta l'Abusivo su SW2, Fa0/10. Fai in modo che il PC di SW2 riceva sempre l'indirizzo da R1 e che l'Abusivo non inganni nessuno, né su SW1 né su SW2.

**Facoltativo.** Configura la DAI sulla VLAN 10 di SW1 e controllala con `show ip arp inspection vlan 10` e `show ip arp inspection interfaces`. Qui verifichi la **configurazione**, non lo scarto: per quello c'è A-L58-03.

<details>
<summary>Che cosa aspettarsi</summary>

Su SW2: `ip dhcp snooping`, `ip dhcp snooping vlan 10`, `no ip dhcp snooping information option`, e **Gi0/1 fidata**, perché è da lì che arrivano le Offer di R1. Su SW1 conviene rendere fidata anche la Gi0/1, come fra gli switch dell'officina. Se attivi lo snooping **solo** su SW1 e rendi fidata la sua Gi0/1, l'Abusivo inganna ancora tutti: le sue Offer entrano in SW1 da una porta fidata. La fiducia verso un altro switch ha senso solo se anche **quello** si difende.

Per la DAI su SW1: `ip arp inspection vlan 10`, fidate Fa0/24 (R1 ha un indirizzo fisso) e Gi0/1. Negli output la VLAN 10 risulta attiva e fidate sono solo quelle due porte. Se dopo l'attivazione i PC non raggiungono il gateway, controlla la fiducia della Fa0/24 e che i PC siano nel registro.

Non stupirti se un PC con l'indirizzo scritto a mano comunica lo stesso: Packet Tracer accetta i comandi della DAI, ma può non scartare gli ARP falsi. Su un apparato vero verrebbero scartati, con il messaggio di log visto in 58.6.

</details>

<a id="a-l58-03"></a>
**Attività · A-L58-03** · su carta: fai tu la DAI

Lo switch sei tu. Su `SW1-UFFICIO` la DAI è attiva nella VLAN 10; sono fidate solo la Gi0/1 e la Fa0/24, dove c'è R1. Hai due elenchi.

| Registro dei binding | MAC | Porta |
| --- | --- | --- |
| `192.168.10.175` | `001a.2b3c.4d5e` | Fa0/1 |
| `192.168.10.176` | `001a.2b3c.7788` | Fa0/2 |

| ACL ARP `STATICI-UFFICIO` | MAC |
| --- | --- |
| `192.168.10.170` | `00d8.61a4.0170` |
| `192.168.10.171` | `a45e.600b.3c9f` |

Arrivano sei messaggi ARP. Per ciascuno decidi: **passa** o **scartato**? E quale elenco, o quale regola, ha deciso?

| N. | Entra da | Il mittente dice di essere | Con il MAC |
| --- | --- | --- | --- |
| 1 | Fa0/1 | `192.168.10.175` | `001a.2b3c.4d5e` |
| 2 | Fa0/2 | `192.168.10.161` | `001a.2b3c.7788` |
| 3 | Fa0/5 | `192.168.10.170` | `00d8.61a4.0170` |
| 4 | Fa0/6 | `192.168.10.171` | `70b5.e899.0c41` |
| 5 | Fa0/3 | `192.168.10.180` | `70b5.e899.0c41` |
| 6 | Fa0/24 | `192.168.10.175` | `70b5.e899.0c41` |

<details>
<summary>Che cosa aspettarsi</summary>

1. **Passa.** Nell'ACL non c'è, nel registro sì: IP e MAC coincidono.
2. **Scartato.** Il PC della Fa0/2 dice di essere il gateway. Nel registro il suo MAC è legato a `.176`, non a `.161`: è l'attacco di 58.6.
3. **Passa.** Il server ha un indirizzo fisso e manca dal registro, ma la coppia è nell'ACL ARP, che si guarda per prima.
4. **Scartato.** L'indirizzo è quello della stampante, il MAC no. Nessuna riga dell'ACL corrisponde e nel registro `.171` non c'è. Succede anche in buona fede, quando si sostituisce la stampante e nessuno aggiorna l'ACL.
5. **Scartato.** È un PC con l'indirizzo scritto a mano: nessuno dei due elenchi lo conosce.
6. **Passa**, ed è falso. La Fa0/24 è fidata e lì la DAI non controlla niente. Ecco perché si rendono fidate solo le porte verso apparati di cui rispondi tu.

</details>

<a id="ct-l58-01"></a>
**Caso tuo · CT-L58-01** · le porte di SW2-MAGAZZINO

Lo switch vero del magazzino, `SW2-MAGAZZINO`, usa queste porte: Fa0/1 etichettatrice (VLAN 20, indirizzo fisso `192.168.10.201`, MAC d'esempio `0080.92c4.2201`); Fa0/2 PC del magazzino (VLAN 20, DHCP); Fa0/4 disco di rete delle copie serali (VLAN 10, indirizzo fisso `192.168.10.173`, MAC d'esempio `0011.32d0.0173`); Fa0/21 AP2 (VLAN 99); Fa0/23 trunk verso SW3; Fa0/24 trunk verso `R2-OFFICINA`, che ha indirizzi fissi in ogni VLAN e **non** è server DHCP; Port-channel1 verso SW1. Vuoi snooping e DAI sulle VLAN 10 e 20. Per ciascuna porta decidi: fidata per lo snooping? Fidata per la DAI? Poi scrivi l'ACL ARP.

<details>
<summary>Soluzione</summary>

| Porta | Snooping | DAI | Perché |
| --- | --- | --- | --- |
| Port-channel1 | **sì** | **sì** | da lì arrivano le risposte di R1 e gli ARP già controllati da SW1 |
| Fa0/23 | **sì** | **sì** | collegamento fra switch: SW3 fa gli stessi controlli dove i messaggi entrano. Per la DAI diventa indispensabile quando la accendi anche nella VLAN dell'officina (VLAN 30), come sugli altri due switch: se il cavo fra SW3 e SW1 si rompe, gli ARP dell'officina passano di qui, e la stazione di diagnosi non è nel registro di SW2. Per lo snooping è una regola di ordine: le risposte di R1 arrivano da Port-channel1, mai di qui (la root guard di L32 non lo permette) |
| Fa0/24 | no | **sì** | R2 non distribuisce indirizzi, ma i suoi indirizzi fissi non sono nel registro: senza fiducia DAI, i suoi ARP verrebbero scartati e il giorno del guasto di R1 la riserva non funzionerebbe |
| Fa0/1 | no | no | è un dispositivo finale: ci pensa l'ACL ARP |
| Fa0/2 | no | no | è in DHCP: ci pensa il registro |
| Fa0/4 | no | no | dispositivo finale con indirizzo fisso, come l'etichettatrice: ci pensa l'ACL ARP. Se la dimentichi, la sera le copie non partono |
| Fa0/21 | — | — | è nella VLAN 99, dove snooping e DAI non sono attivi |

```
SW2-MAGAZZINO(config)# arp access-list STATICI-MAGAZZINO
SW2-MAGAZZINO(config-arp-nacl)# permit ip host 192.168.10.201 mac host 0080.92c4.2201
SW2-MAGAZZINO(config-arp-nacl)# permit ip host 192.168.10.173 mac host 0011.32d0.0173
SW2-MAGAZZINO(config-arp-nacl)# exit
SW2-MAGAZZINO(config)# ip arp inspection filter STATICI-MAGAZZINO vlan 10,20
```

Il punto da non sbagliare è la Fa0/24: le due fiducie rispondono a domande diverse. «Di qui può arrivare un server DHCP?» e «di qui arrivano ARP veri che il registro non conosce?».

</details>

---

<a id="l58_9"></a>
## 58.9 Spiegalo con parole tue

<a id="e-l58-01"></a>
**Spiegalo con parole tue · E-L58-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, perché un router Wi-Fi portato da casa può fermare mezzo ufficio, e come fa lo switch a impedirlo. Usa le parole risposta, porta fidata e registro.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che i PC chiedono un indirizzo a tutti e accettano la prima **risposta**;
- spiega che lo switch accetta le risposte solo dalle **porte fidate**, quelle che portano al server vero;
- dice che lo switch tiene un **registro** di chi ha ricevuto quale indirizzo, utile anche contro chi si finge un altro.

**Esempio:** «Quando un PC si accende chiede ad alta voce un indirizzo, e crede al primo che risponde. Un router di casa attaccato a una presa risponde anche lui, e manda il PC su una rete che non esiste. Allora abbiamo detto allo switch: le risposte valide arrivano solo da questa porta, la porta fidata, dove c'è il nostro router. Se una risposta arriva da una presa dell'ufficio, buttala. E intanto lo switch tiene un registro: questo PC, questo indirizzo, questa presa. Se domani qualcuno dice "sono io il gateway", lo switch guarda il registro e non gli crede.»

</details>

---

<a id="l58_r2"></a>
## Riepilogo

- **Server DHCP abusivo:** i client accettano di solito la prima Offer. Il risultato è un gateway sbagliato o, nel caso peggiore, un uomo nel mezzo.
- **DHCP snooping:** porte **fidate** (verso il server e gli altri switch) e **non fidate** (tutte, in partenza). Dalle non fidate si scartano Offer, Ack e NAK. Servono `ip dhcp snooping`, `ip dhcp snooping vlan …`, `ip dhcp snooping trust`.
- **`ip dhcp snooping limit rate`**: messaggi DHCP al secondo; oltre, err-disabled.
- **Registro dei binding:** MAC, IP, lease, VLAN, porta. Non contiene indirizzi fissi né lease precedenti all'attivazione. `show ip dhcp snooping binding`.
- **Opzione 82:** lo switch la aggiunge con giaddr `0.0.0.0` e un server DHCP IOS scarta il messaggio. Rimedio: `no ip dhcp snooping information option` sugli switch, o `ip dhcp relay information trust-all` sul router.
- **DAI:** confronta IP e MAC del mittente di ogni ARP con il registro. `ip arp inspection vlan …`, `ip arp inspection trust`. Limite predefinito 15 al secondo sulle porte non fidate. Indirizzi fissi: **ACL ARP** (`arp access-list`, `ip arp inspection filter`).
- **RA guard:** scarta gli annunci IPv6 dalle porte con ruolo `host`. `ipv6 nd raguard policy`, `device-role`, `ipv6 nd raguard attach-policy`.

---

<a id="l58_v"></a>
## 58.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L43, L20, L21 e L57. Annota la sicurezza, poi controlla nel paragrafo 58.11.

<a id="v-l58-01"></a>
### V-L58-01 · scelta singola

Quale messaggio DHCP viene scartato se arriva da una porta non fidata?

- **A.** Discover
- **B.** Request
- **C.** Offer
- **D.** Inform

<a id="v-l58-02"></a>
### V-L58-02 · trova l'errore

```
ip dhcp snooping
!
interface GigabitEthernet1/0/24
 description verso il server DHCP
 ip dhcp snooping trust
```

Un server abusivo sulla `Gi1/0/8`, VLAN 20, continua a distribuire indirizzi. Che cosa manca?

<a id="v-l58-03"></a>
### V-L58-03 · scelta multipla

Quali informazioni contiene una riga di `show ip dhcp snooping binding`? Seleziona tutte le risposte corrette.

- **A.** Il MAC del client.
- **B.** Il gateway del client.
- **C.** La porta dello switch.
- **D.** La VLAN.
- **E.** Il nome del computer.

<a id="v-l58-04"></a>
### V-L58-04 · scelta singola

Dopo aver attivato lo snooping, con le porte fidate corrette, nessun client riceve più indirizzi dal server DHCP, che è un router IOS nella **stessa VLAN** dei client. Quale comando sugli switch risolve?

- **A.** `ip dhcp snooping limit rate 100`
- **B.** `no ip dhcp snooping information option`
- **C.** `ip arp inspection trust`
- **D.** `ip helper-address 255.255.255.255`

<a id="v-l58-05"></a>
### V-L58-05 · riordino

Metti in ordine i passi per attivare la DAI in una rete in funzione, senza fermare nessuno.

- **A.** Attivi la DAI sulla VLAN con `ip arp inspection vlan`.
- **B.** Controlli che nel registro ci siano tutti i client in DHCP.
- **C.** Attivi il DHCP snooping e rendi fidate le porte giuste.
- **D.** Aspetti che i client rinnovino il lease.
- **E.** Scrivi l'ACL ARP per gli indirizzi fissi e rendi fidate per la DAI le porte verso gli apparati di rete.

<a id="v-l58-06"></a>
### V-L58-06 · lettura di un output

```
%SW_DAI-4-DHCP_SNOOPING_DENY: 3 Invalid ARPs (Req) on Fa0/11, vlan 20.([0080.92c4.2201/192.168.10.201/0000.0000.0000/192.168.10.193/…])
```

`0080.92c4.2201` è davvero il MAC dell'etichettatrice, che ha l'indirizzo fisso `192.168.10.201`. È un attacco? Che cosa fai?

<a id="v-l58-07"></a>
### V-L58-07 · vero o falso, con motivazione

«Se una porta è fidata per il DHCP snooping, la DAI la considera fidata automaticamente.»

<a id="v-l58-08"></a>
### V-L58-08 · scelta singola

Una policy RA guard con `device-role host` è attaccata alla porta di un PC. Che cosa fa lo switch?

- **A.** Scarta i Router Advertisement che **arrivano** dal PC.
- **B.** Scarta i Router Advertisement **diretti** al PC.
- **C.** Scarta i Router Solicitation del PC.
- **D.** Impedisce al PC di usare IPv6.

<a id="v-l58-09"></a>
### V-L58-09 · ripasso L43 · scelta singola

Un server DHCP sta in un'altra rete rispetto ai client. Che cosa mette il relay nel campo giaddr?

- **A.** L'indirizzo del server DHCP.
- **B.** L'indirizzo della propria interfaccia nella rete dei client.
- **C.** `0.0.0.0`.
- **D.** Il MAC del client.

<a id="v-l58-10"></a>
### V-L58-10 · ripasso L20 · scelta singola

Quale campo di una risposta ARP falsifica chi vuole fingersi il gateway?

- **A.** L'IP del mittente: scrive quello del gateway, accanto al **proprio** MAC.
- **B.** Il MAC del mittente: scrive quello del gateway.
- **C.** L'IP del destinatario: scrive quello del gateway.
- **D.** Il tipo del frame: usa `0x0800`.

<a id="v-l58-11"></a>
### V-L58-11 · ripasso L21 · scelta singola

In IPv6, quale messaggio svolge il compito della **risposta ARP**?

- **A.** Router Advertisement
- **B.** Neighbor Solicitation
- **C.** Neighbor Advertisement
- **D.** Router Solicitation

<a id="v-l58-12"></a>
### V-L58-12 · ripasso L57 · scenario

Un router Wi-Fi di casa viene collegato a una presa con la port security: massimo 1 MAC, sticky, il MAC del PC fisso già imparato, violazione `restrict`. Il router di casa può ingannare i PC dell'ufficio con il suo DHCP? In che cosa le due difese sono diverse?

---

<a id="l58_s"></a>
## 58.11 Soluzioni ragionate

<a id="s-v-l58-01"></a>
### Soluzione V-L58-01

**Risposta corretta: C.**

- **A.** Il Discover lo manda il client: è atteso da una porta non fidata.
- **B.** Anche la Request è del client.
- **C.** Corretta: l'Offer la manda un **server**, che non deve stare dietro una porta non fidata. Vale anche per Ack e NAK.
- **D.** L'Inform è di un client che chiede solo parametri aggiuntivi.

Rileggi [58.3](#l58_3).

<a id="s-v-l58-02"></a>
### Soluzione V-L58-02

Manca **`ip dhcp snooping vlan 20`**. Il comando globale accende la funzione, ma senza un elenco di VLAN lo switch non controlla niente. La porta fidata è giusta.

<a id="s-v-l58-03"></a>
### Soluzione V-L58-03

**Risposte corrette: A, C, D.**

- **A.** Corretta.
- **B.** Il gateway è nell'Ack, ma lo switch non lo annota.
- **C.** Corretta: è l'informazione che il server DHCP non ha.
- **D.** Corretta.
- **E.** Il nome non c'è. Le altre colonne sono IP, durata residua del lease e tipo.

Rileggi [58.4](#l58_4).

<a id="s-v-l58-04"></a>
### Soluzione V-L58-04

**Risposta corretta: B.**

- **A.** Un limite superato spegnerebbe singole porte, non tutti i client.
- **B.** Corretta: lo switch aggiunge l'opzione 82 con giaddr `0.0.0.0`, e il server IOS scarta il messaggio.
- **C.** Riguarda gli ARP, non il DHCP.
- **D.** Non è un comando sensato qui: il server è nella stessa rete, il relay non serve.

Rileggi [58.5](#l58_5).

<a id="s-v-l58-05"></a>
### Soluzione V-L58-05

**Ordine corretto: C, D, B, E, A.** La DAI si accende per ultima, quando registro, ACL ARP e fiducia sono pronti. Accesa prima, scarterebbe gli ARP veri di chi non è ancora nel registro. Il passo E si può fare anche prima, purché sia finito prima di A: qui seguiamo l'ordine del paragrafo 58.6.

<a id="s-v-l58-06"></a>
### Soluzione V-L58-06

**Non sembra un attacco**: IP e MAC sono proprio quelli dell'etichettatrice, che sta chiedendo il MAC del gateway (`.193`). Molto probabilmente è un falso allarme, con due spiegazioni possibili: manca la riga nell'ACL ARP, oppure la riga c'è ma l'ACL non è collegata alla VLAN 20. Nota la porta: **Fa0/11**, mentre nel piano l'etichettatrice sta sulla Fa0/1 di SW2: qualcuno l'ha spostata, oppure sei su un altro switch, che non ha quell'ACL. Prima controlla che dietro quella porta ci sia davvero l'etichettatrice, perché un MAC si può copiare. Poi aggiungi `permit ip host 192.168.10.201 mac host 0080.92c4.2201` e `ip arp inspection filter … vlan 20` sullo switch a cui è collegata. Rileggi [58.6](#l58_6).

<a id="s-v-l58-07"></a>
### Soluzione V-L58-07

**Falso.** Sono due impostazioni indipendenti: `ip dhcp snooping trust` e `ip arp inspection trust`. Una porta può essere fidata per una e non per l'altra, come la Fa0/24 di CT-L58-01.

<a id="s-v-l58-08"></a>
### Soluzione V-L58-08

**Risposta corretta: A.**

- **A.** Corretta: da una porta di host non devono arrivare annunci di router.
- **B.** Gli annunci del router vero devono **raggiungere** il PC: sono quelli che gli danno prefisso e gateway.
- **C.** Il Router Solicitation è la domanda legittima di un host.
- **D.** Il PC usa IPv6 normalmente; non può solo fingersi un router.

Rileggi [58.7](#l58_7).

<a id="s-v-l58-09"></a>
### Soluzione V-L58-09

**Risposta corretta: B.**

- **A.** Quello è la destinazione del pacchetto, non giaddr.
- **B.** Corretta: da giaddr il server capisce quale pool usare e a chi rispondere.
- **C.** È il valore **senza** relay. Per questo l'opzione 82 con giaddr zero insospettisce il server IOS.
- **D.** Il MAC del client sta in un altro campo.

Rileggi [43.7 in L43](L43_dhcpv4.md#l43_7).

<a id="s-v-l58-10"></a>
### Soluzione V-L58-10

**Risposta corretta: A.**

- **A.** Corretta: la bugia è la coppia «IP del gateway, MAC mio». È la coppia che la DAI controlla.
- **B.** Con l'IP e il MAC veri del gateway, le vittime manderebbero i frame al gateway vero.
- **C.** Il destinatario è la vittima.
- **D.** `0x0800` è IPv4: il frame non sarebbe più letto come ARP.

Rileggi [20.3](L20_arp.md#l20_3) e [20.6 in L20](L20_arp.md#l20_6).

<a id="s-v-l58-11"></a>
### Soluzione V-L58-11

**Risposta corretta: C.**

- **A.** L'RA annuncia un router e il prefisso: è quello che la RA guard controlla.
- **B.** L'NS è la **domanda**, come la richiesta ARP.
- **C.** Corretta: «sono io, ecco il mio MAC».
- **D.** L'RS chiede se ci sono router.

Rileggi [21.6 in L21](L21_icmp_ping_traceroute.md#l21_6).

<a id="s-v-l58-12"></a>
### Soluzione V-L58-12

**No**, in questo caso: il MAC del router di casa non è quello autorizzato, quindi tutti i suoi frame vengono scartati, Offer comprese, e il contatore delle violazioni sale. Ma è una protezione indiretta: se quel dispositivo avesse il MAC ammesso (o ci fosse ancora un posto libero), la port security lo lascerebbe fare, perché guarda **chi** parla, non **che cosa** dice. Lo snooping guarda il **contenuto**: nessuna Offer da una porta non fidata, qualunque sia il MAC. Per questo si usano insieme. Rileggi [57.4 in L57](L57_port_security.md#l57_4).

---

<a id="l58_k"></a>
## 58.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L58-01 | Che cosa scarta il DHCP snooping sulle porte non fidate? | I messaggi da server: Offer, Ack, NAK |
| K-L58-02 | Quali porte si rendono fidate per lo snooping? | Verso il server DHCP e verso gli apparati di rete che portano a lui |
| K-L58-03 | Comandi minimi per lo snooping? | `ip dhcp snooping`, `ip dhcp snooping vlan N`, `ip dhcp snooping trust` sulla porta giusta |
| K-L58-04 | Che cosa contiene il registro dei binding? | MAC, IP, lease, VLAN, porta |
| K-L58-05 | Perché l'opzione 82 può fermare il DHCP? | Arriva con giaddr `0.0.0.0` e il server IOS scarta il messaggio |
| K-L58-06 | Con che cosa confronta gli ARP la DAI? | Con l'ACL ARP, se c'è, poi con il registro dei binding |
| K-L58-07 | Come si ammette un indirizzo fisso con la DAI? | `arp access-list` con `permit ip host … mac host …`, poi `ip arp inspection filter … vlan N` |
| K-L58-08 | Limite predefinito della DAI sulle porte non fidate? | 15 ARP al secondo, poi err-disabled |
| K-L58-09 | Che cosa fa la RA guard? | Scarta i Router Advertisement che arrivano da porte con ruolo host |
| K-L58-10 | Perché non accendere la DAI insieme allo snooping? | Il registro è ancora vuoto: scarterebbe gli ARP veri |

---

<a id="l58_f"></a>
## Fonti della lezione

- Cisco, *IP Addressing Services Configuration Guide*, Catalyst 9300, IOS XE 17.12, capitolo *Configuring DHCP* (snooping, opzione 82, database); *Security Configuration Guide*, stessa versione, capitoli *Configuring Dynamic ARP Inspection*, *Configuring IPv6 First Hop Security* (sintassi di `ipv6 nd raguard policy`, `device-role`, predefinito `host`).
- Cisco, *DHCP Snooping Interactions with GIADDR and Option 82 on CAT9000*, documento di supporto 225929 (opzione 82 con giaddr zero, messaggi `DHCPD: inconsistent relay information`; consultato il 20/12/2026).
- Cisco, *Configuring the Cisco IOS DHCP Server*, IP Addressing Configuration Guide, Cisco IOS XE 17.x (il server scarta l'opzione 82 con giaddr a zero, se l'interfaccia non è fidata): https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_config-dhcp-server-xe.html.
- P. Palúch, *DHCP Snooping and Option 82: Friends or Foes?*, Cisco Live EMEA 2026, CISCOU-2336 (messaggi del debug, `trusted` e `trust-all` su relay e server IOS): https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2026/pdf/CISCOU-2336.pdf.
- Cisco, *Cisco Catalyst 9800 Series Configuration Best Practices* (il controller, di partenza, inoltra i messaggi DHCP senza fare da relay).
- R. Droms, RFC 2131, 1997 (DHCP); M. Patrick, *DHCP Relay Agent Information Option*, RFC 3046, 2001 (opzione 82).
- D. Plummer, RFC 826, 1982 (ARP).
- E. Levy-Abegnoli e altri, *IPv6 Router Advertisement Guard*, RFC 6105, 2011; F. Gont, *Implementation Advice for IPv6 RA-Guard*, RFC 7113, 2014.
- Cisco Networking Academy, guida in linea di Packet Tracer, [elenco dei comandi del 2960](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): comandi di DHCP snooping e `ip arp inspection`; assenti ACL ARP e RA guard. [Novità della versione 9.2](https://tutorials.ptnetacad.net/help/default/whatsNew.htm): RA guard (versione 9.2, consultata il 22/12/2026).
- Cisco Networking Academy, attività Packet Tracer [11.6.1, *Switch Security Configuration*](https://sites.radford.edu/~hlee3/classes/cs451_spring2026/lab/Cisco/CCNA2_v7_SRWE_spring2024/SRWE%20v7%20Student%20Packet%20Tracer%20Source%20Files/11.6.1%20Packet%20Tracer%20-%20Switch%20Security%20Configuration.docx): porte fidate e limite di messaggi dello snooping. Copia per studenti ospitata dalla Radford University, consultata il 22/12/2026.
- Cisco, programma ufficiale dell'esame 200-301 v2.0, obiettivi 4.7.a, 4.7.b, 4.7.d.

L'Agenzia assicurativa Bassi è inventata, e così i MAC degli esempi. Gli output sono accorciati e il loro formato cambia fra modelli e versioni.

---

[← Lezione 57 · Port security e storm control](L57_port_security.md) · [Indice](../README.md#indice) · [Lezione 59 · VPN e IPsec →](L59_vpn_ipsec.md)
