<a id="l37"></a>
# Lezione 37 · Route statiche IPv4

*Parte V · Trovare la strada*

| | |
| --- | --- |
| **Durata** | Circa tre ore. È una lezione lunga: falla in **tre sedute**, come indicato qui sotto. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio 37.8. |
| **Prima di questa lezione** | [L34 Come decide un router](L34_router_decide.md#l34) (prefisso più lungo, distanza amministrativa, route di default) e [L35 Primo router e collegamenti L3](L35_primo_router.md#l35) (interfacce, route connesse e locali). Ti aiuta avere fresco [L36 Routing fra VLAN](L36_inter_vlan.md#l36). |
| **Esame CCNA v2.0** | 3.2: configurare e verificare le route statiche IPv4 e IPv6. Qui la parte IPv4: route di default (a), di rete (b), host (c) e floating (d). IPv6 in [L38](L38_statiche_ipv6.md#l38). |

**Alla fine di questa lezione saprai:**

1. spiegare **quando** serve una route statica e scriverla con `ip route`;
2. configurare una **route di default**, una **route di rete**, una **route host** e una **route floating**;
3. scegliere fra **next hop**, **interfaccia di uscita** o **tutti e due**, e spiegare la **ricerca ricorsiva**;
4. riconoscere e correggere la **route di ritorno dimenticata**, l'errore più comune;
5. verificare con `show ip route`, `show ip route static`, `ping` (anche con l'origine scelta) e `traceroute`.

> **Come dividerla.** **Prima seduta**, 37.1–37.4: la migrazione, la route di default e la strada del ritorno. **Seconda seduta**, 37.5–37.7: la carrozzeria, le forme del comando, le route host e floating. **Terza seduta**, da 37.8 alla fine: laboratorio e verifica. Alla fine delle prime due c'è una **Pausa**; la seconda seduta si apre ricordandoti a che punto è la rete.

---

<a id="l37_1"></a>
## 37.1 Il problema di oggi: il sabato della migrazione

È sabato e l'officina è chiusa. Da settimane, sul banco di prova accanto all'armadio di rete, la rete nuova aspetta il suo turno: tre switch con le VLAN (Parte IV) e il router `R1-OFFICINA`, che fa parlare le VLAN fra loro (L36). Oggi la rete nuova va **in produzione**: prende il posto della vecchia rete piatta `192.168.10.0/24` e realizza il piano VLSM che il tecnico e tu avete scritto in L17.

Prima di toccare i cavi, un router che va in produzione va chiuso a chiave come gli switch. Su `R1-OFFICINA` ripeti la configurazione di base di [25.7 in L25](L25_configurazione_base_ssh.md#l25_7): `enable secret`, gli utenti `tecnico` e `allievo`, il banner e SSH. Salti le righe della VLAN 99, della `Fa0/22` e di `ip default-gateway`, che riguardano lo switch: il router ha già un indirizzo in ogni rete.

Poi il tecnico tira fuori la lista dei cambi. Tu leggi, lui sposta i cavi.

<a id="t-l37-01"></a>
**Tabella 37.1 · T-L37-01** · che cosa cambia il sabato della migrazione

| Dispositivo | Prima | Dopo | Rete nuova |
| --- | --- | --- | --- |
| Scatoletta del provider (lato LAN) | `192.168.10.1/24`, gateway di tutti | `192.168.10.246/30`, solo verso `R1-OFFICINA` | transito `192.168.10.244/30` |
| `R1-OFFICINA` G0/0/0 | `192.168.10.245/30`, collegata al portatile del tecnico (L35) | `192.168.10.245/30`, collegata alla scatoletta | transito |
| Server del gestionale | `192.168.10.10` | **`192.168.10.170`** | VLAN 10 UFFICIO, `.160/27` |
| Stampante | `192.168.10.31`, sul Wi-Fi | **`192.168.10.171`**, con il cavo | VLAN 10 |
| PC dell'ufficio | automatici (il PC di Marta aveva `.23`) | automatici, fra `.175` e `.188` | VLAN 10 |
| Etichettatrice | `192.168.10.210` | **`192.168.10.201`** | VLAN 20 MAGAZZINO, `.192/28` |
| Stazione di diagnosi | `192.168.10.40` | **`192.168.10.210`** | VLAN 30 OFFICINA, `.208/28` |
| Gateway dei dispositivi | `.1` per tutti | il primo host di ogni rete: `.161`, `.193`, `.209`… | |

Qualche dettaglio che la tabella non dice:

- l'indirizzo `.210` **cambia proprietario**: era dell'etichettatrice, ora è della stazione di diagnosi. Per questo il tecnico cambia prima l'etichettatrice e poi la stazione, mai il contrario;
- la stazione di diagnosi ha una configurazione **fissa** (L13, L23): il tecnico le scrive a mano indirizzo `192.168.10.210/28`, gateway `192.168.10.209` e DNS `192.168.10.246`, perché il DNS lo fa ancora la scatoletta, al suo nuovo indirizzo;
- il server del gestionale cambia indirizzo, e il programma su ogni PC va aggiornato a mano con `192.168.10.170`. Il tecnico sbuffa: «Quando avremo un nome (L44), questo lavoro non lo faremo più»;
- i PC e i tablet continuano a prendere l'indirizzo in automatico (DHCP). La scatoletta, però, dal suo collegamento di transito non raggiunge più le loro reti: per ora gli indirizzi li distribuisce un vecchio mini-PC che il tecnico ha messo accanto agli switch. Come funziona lo vedrai in L43. Il PC di Marta riceve `192.168.10.175`;
- il Wi-Fi della scatoletta si spegne: il suo lato LAN ora è un collegamento di due soli indirizzi. Fino alla Parte VII i telefoni useranno la rete mobile; per i tablet il tecnico lascia in ufficio un piccolo access point provvisorio. Lo switch non gestito a 8 porte di L12 va nel cassetto;
- `SW2-MAGAZZINO` lascia il banco e va davvero in magazzino, a 120 m: troppi per il rame (L09). Il tecnico ha fatto posare un cavo in **fibra multimodale**, e nelle due porte Gi0/1 e Gi0/2 di ogni switch entra un modulo SFP 1000BASE-SX ([L10](L10_fibra_e_moduli.md#l10)). La configurazione del Port-channel1 (L32) non cambia di una riga. Sul banco, e in Packet Tracer, i due cavi di rame bastavano;
- il disco di rete per le copie serali (L32) si collega alla Fa0/4 di `SW2-MAGAZZINO`, nella VLAN 10, con l'indirizzo fisso `192.168.10.173`.

Alle undici tutto ciò che è **dentro** funziona: il PC di Marta stampa, il gestionale risponde, Giorgio vede le etichette. Poi Marta apre il sito del fornitore, `203.0.113.80`, e il browser gira a vuoto. **Nessuno va su Internet.**

> «Il cavo della scatoletta è attaccato al router, le lucine sono verdi. Che cosa manca?»

Manca una cosa che un router non può indovinare: la **strada**. Oggi impari a scriverla a mano.

<a id="l37_p"></a>
### Prova a indovinare

<a id="p-l37-01"></a>
**Prova a indovinare · P-L37-01** · *previsione*

Nella tabella di routing di `R1-OFFICINA` ci sono solo le reti collegate alle sue interfacce. Arriva dal PC di Marta un pacchetto per `203.0.113.80`. Che cosa fa R1?

- **A.** Lo manda alla scatoletta, l'unico altro router che conosce.
- **B.** Lo scarta e avvisa il PC con un messaggio ICMP.
- **C.** Lo inoltra su tutte le interfacce, come uno switch con una destinazione sconosciuta.
- **D.** Chiede con ARP il MAC di `203.0.113.80`.

<a id="p-l37-02"></a>
**Prova a indovinare · P-L37-02** · *previsione*

Il tecnico aggiunge su R1 la strada «tutto il resto va alla scatoletta». Ora il ping da R1 verso `203.0.113.80` riesce, ma quello dal PC di Marta no. Che cosa manca, secondo te?

- **A.** La stessa strada anche sul PC di Marta.
- **B.** Una seconda strada uguale su R1, per sicurezza.
- **C.** Un riavvio di R1, perché la strada nuova diventi attiva.
- **D.** Alla scatoletta, la strada per **tornare** verso la rete dell'ufficio.

Le risposte arriveranno nei paragrafi 37.3 e 37.4.

<a id="l37_r"></a>
### Cosa ti serve già sapere

<a id="r-l37-01"></a>
**Controllo lampo · R-L37-01**

Un router ha nella tabella `192.168.10.0/24` e `192.168.10.128/27`. Quale riga usa per un pacchetto diretto a `192.168.10.130`? E se avesse per la stessa rete una route imparata da OSPF e una statica, quale metterebbe nella tabella?

<details>
<summary>Riscontro</summary>

La `/27`: fra le righe che contengono la destinazione vince il **prefisso più lungo**. Per la stessa rete imparata in due modi vince la **distanza amministrativa** più bassa: statica **1**, OSPF **110**, quindi la statica. Rileggi [34.4](L34_router_decide.md#l34_4) e [34.5 in L34](L34_router_decide.md#l34_5).

</details>

<a id="r-l37-02"></a>
**Controllo lampo · R-L37-02**

Nella rete `192.168.10.244/30`, quali indirizzi si possono dare alle interfacce? Quale è la rete e quale il broadcast?

<details>
<summary>Riscontro</summary>

Utilizzabili **`.245`** e **`.246`**; `.244` è la rete, `.247` il broadcast. Una `/30` ha esattamente due host: perfetta per un collegamento fra due router. Rileggi [17.4 in L17](L17_subnetting_3.md#l17_4).

</details>

<a id="r-l37-03"></a>
**Controllo lampo · R-L37-03**

Che cosa fa un router quando il TTL di un pacchetto arriva a zero? Quale strumento sfrutta questo comportamento?

<details>
<summary>Riscontro</summary>

Scarta il pacchetto e manda al mittente un ICMP **Time Exceeded**. Lo sfrutta **traceroute**, che manda pacchetti con TTL 1, 2, 3… Rileggi [21.4 in L21](L21_icmp_ping_traceroute.md#l21_4).

</details>

---

<a id="l37_2"></a>
## 37.2 Come un router conosce le strade

Le lettere della tabella (L34) ti dicono da dove un router conosce le reti: **connesse** (`C` e `L`), che compaiono da sole con le interfacce accese; **statiche** (`S`), che scrivi **tu**, una per una; **dinamiche** (`O` e altre), che gli raccontano gli altri router con un protocollo come OSPF (L39). Oggi tocca alle statiche.

Una **route statica** (*static route*) è un cartello stradale che pianti tu: «per andare a quella rete, consegna il pacchetto a quel router». L'analogia funziona fino a un punto preciso: il cartello **non controlla** che la strada dopo il prossimo incrocio sia aperta. Il router si fida di ciò che hai scritto; se oltre il router vicino la strada è interrotta, i pacchetti si perdono lì.

Il comando, in modalità di configurazione globale, ha tre forme. Le parentesi angolari indicano ciò che devi sostituire con i tuoi valori, quelle quadre ciò che è facoltativo: nessuna delle due si scrive.

```
ip route <rete> <maschera> <next hop> [<distanza>]
ip route <rete> <maschera> <interfaccia di uscita> [<distanza>]
ip route <rete> <maschera> <interfaccia di uscita> <next hop> [<distanza>]
```

- **rete e maschera:** la destinazione, scritta come **indirizzo di rete** e **maschera in decimale puntato**. IOS non accetta `/27` in questo comando.
- **next hop** (*prossimo salto*): l'indirizzo IP del **router vicino** a cui consegnare il pacchetto. Deve stare in una rete che il router sa raggiungere, di solito una rete connessa.
- **interfaccia di uscita** (*exit interface*): da quale porta far uscire il pacchetto.
- **distanza** (*administrative distance*): facoltativa; senza, vale **1**. Serve per le route floating (37.7).

Le route statiche hanno quattro usi tipici, tutti all'esame.

<a id="t-l37-02"></a>
**Tabella 37.2 · T-L37-02** · i quattro tipi di route statica

| Tipo | Destinazione | Esempio | A che cosa serve |
| --- | --- | --- | --- |
| **Di default** (*default route*) | `0.0.0.0 0.0.0.0` | `ip route 0.0.0.0 0.0.0.0 192.168.10.246` | «tutto ciò che non conosco va lì»: l'uscita verso Internet, o l'unica uscita di una sede piccola |
| **Di rete** (*network route*) | una rete intera | `ip route 192.168.10.128 255.255.255.224 192.168.10.242` | raggiungere una rete precisa dietro un altro router |
| **Host** (*host route*) | un solo indirizzo, `/32` | `ip route 203.0.113.45 255.255.255.255 10.0.2.1` | mandare un singolo host per una strada diversa dalle altre |
| **Floating** (*floating static*) | qualunque | `ip route 0.0.0.0 0.0.0.0 10.0.2.1 10` | strada di **riserva**: distanza più alta, entra in tabella solo se sparisce la principale |

<a id="f-l37-01"></a>
**Figura 37.1**

![Il router dell'officina al centro: a sinistra le VLAN dell'officina, in alto il collegamento di transito 192.168.10.244/30 verso la scatoletta e Internet, a destra il collegamento 192.168.10.240/30 verso il router della carrozzeria, che ha dietro la rete 192.168.10.128/27.](../figure/L37/F-L37-01.svg)

Le tre strade di questa lezione: dall'officina alla scatoletta (Internet), dall'officina alla carrozzeria, e le reti dietro ciascun router.

<a id="q-l37-01"></a>
**Ferma e prova · Q-L37-01** · *scelta singola*

Quale comando crea correttamente una route verso la rete `192.168.10.128/27`, attraverso `192.168.10.242`?

- **A.** `ip route 192.168.10.128/27 192.168.10.242`
- **B.** `ip route 192.168.10.130 255.255.255.224 192.168.10.242`
- **C.** `ip route 192.168.10.128 255.255.255.224 192.168.10.242`
- **D.** `ip route 192.168.10.128 255.255.255.240 192.168.10.242`

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** IOS vuole la maschera in decimale puntato: la notazione `/27` in questo comando non è accettata.
- **B.** `.130` è un host, non l'indirizzo di rete. IOS rifiuta il comando con `%Inconsistent address and mask`.
- **C.** Corretta: rete `.128`, maschera `/27` = `255.255.255.224`, next hop `.242`.
- **D.** `255.255.255.240` è una `/28`: copre solo da `.128` a `.143`, metà della rete.

</details>

---

<a id="l37_3"></a>
## 37.3 La route di default

Torniamo a sabato. Il tecnico ti passa la tastiera: «Guarda la tabella di R1».

```
R1-OFFICINA#show ip route
…
Gateway of last resort is not set

      192.168.10.0/24 is variably subnetted, 12 subnets, 5 masks
C        192.168.10.0/25 is directly connected, GigabitEthernet0/0/1.40
L        192.168.10.1/32 is directly connected, GigabitEthernet0/0/1.40
C        192.168.10.160/27 is directly connected, GigabitEthernet0/0/1.10
…
C        192.168.10.192/28 is directly connected, GigabitEthernet0/0/1.20
…
C        192.168.10.208/28 is directly connected, GigabitEthernet0/0/1.30
…
C        192.168.10.224/28 is directly connected, GigabitEthernet0/0/1.99
…
C        192.168.10.244/30 is directly connected, GigabitEthernet0/0/0
L        192.168.10.245/32 is directly connected, GigabitEthernet0/0/0
      192.168.11.0/24 is variably subnetted, 4 subnets, 3 masks
…
```

È la tabella che hai visto in [36.4](L36_inter_vlan.md#l36_4), qui abbreviata: solo righe `C` e `L`. E soprattutto **`Gateway of last resort is not set`**: nessuna route di default. Per R1 il mondo finisce alle sue interfacce. Sul PC di Marta:

```
C:\> ping 203.0.113.80

Esecuzione di Ping 203.0.113.80 con 32 byte di dati:
Risposta da 192.168.10.161: Host di destinazione non raggiungibile.
Risposta da 192.168.10.161: Host di destinazione non raggiungibile.
…
```

Ecco la risposta a **P-L37-01**: è la **B**. Un router che non trova nessuna riga adatta **scarta** il pacchetto e avvisa il mittente con un ICMP **Destination Unreachable**: è la risposta che arriva da `.161`, il gateway. Senza una riga nella tabella, la scatoletta per R1 è soltanto un vicino, non una strada (**A**); inondare è un comportamento degli switch, mai dei router (**C**); e ARP serve solo dentro una rete connessa, non per un indirizzo remoto (**D**).

La soluzione è una sola riga:

```
R1-OFFICINA#configure terminal
R1-OFFICINA(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.246
R1-OFFICINA(config)#end
```

`0.0.0.0` con maschera `0.0.0.0` è la `0.0.0.0/0` di L34: contiene ogni indirizzo, ma è il prefisso più corto possibile e vince solo quando nessun'altra riga corrisponde. È proprio ciò che vogliamo: «se non conosci la destinazione, dalla alla scatoletta».

```
R1-OFFICINA#show ip route
…
Gateway of last resort is 192.168.10.246 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 192.168.10.246
      192.168.10.0/24 is variably subnetted, 12 subnets, 5 masks
C        192.168.10.0/25 is directly connected, GigabitEthernet0/0/1.40
…
```

Leggi la riga nuova: `S` statica, `*` candidata a essere la default, `0.0.0.0/0` la destinazione, `via 192.168.10.246` il next hop. Fra parentesi quadre, `[1/0]`: la **distanza amministrativa** (1, quella predefinita di una statica) e la **metrica** (0: una statica non ha un costo). In alto, `Gateway of last resort` ora è la scatoletta.

```
R1-OFFICINA#ping 203.0.113.80
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 203.0.113.80, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 17/18/21 ms
```

Il primo punto non è un guasto: è il tempo che R1 impiega a chiedere con ARP il MAC di `.246`, che non aveva ancora (L20). Gli altri quattro tornano.

> **Errore tipico · `ip default-gateway` su un router.** Su uno switch ([25.5 in L25](L25_configurazione_base_ssh.md#l25_5)) il gateway si imposta con `ip default-gateway`. Su un router che instrada, quel comando **non ha effetto**: vale solo quando l'instradamento è spento (`no ip routing`). Su un router la strada di default si scrive con `ip route 0.0.0.0 0.0.0.0 …`.

<a id="q-l37-02"></a>
**Ferma e prova · Q-L37-02** · *scelta singola*

R1 ha le reti connesse della tabella qui sopra e la route di default verso `.246`. Arriva un pacchetto per `192.168.10.150`, un indirizzo che oggi non appartiene a nessuna rete configurata. Che cosa fa R1?

- **A.** Lo scarta, perché fa parte di `192.168.10.0/24`, che R1 conosce.
- **B.** Chiede con ARP il MAC di `192.168.10.150` su tutte le interfacce.
- **C.** Lo manda su G0/0/1.10, la rete con il numero più vicino.
- **D.** Lo manda alla scatoletta, seguendo la route di default.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** La riga `192.168.10.0/24 is variably subnetted` è solo un titolo che raggruppa le sottoreti: non è una route. R1 confronta la destinazione con le righe vere, e nessuna contiene `.150`.
- **B.** ARP solo per destinazioni dentro una rete connessa.
- **C.** Il router non sceglie per «vicinanza» dei numeri: la riga deve **contenere** la destinazione. `.150` non sta in `.160/27`.
- **D.** Corretta: nessuna riga più specifica corrisponde, resta la `0.0.0.0/0`.

</details>

---

<a id="l37_4"></a>
## 37.4 La strada del ritorno

Con la route di default R1 raggiunge il fornitore. Il PC di Marta no:

```
C:\> ping 203.0.113.80

Esecuzione di Ping 203.0.113.80 con 32 byte di dati:
Richiesta scaduta.
Richiesta scaduta.
Richiesta scaduta.
Richiesta scaduta.
```

Il messaggio è cambiato: non più «non raggiungibile» da `.161`, ma silenzio. R1 adesso **inoltra** il pacchetto. Allora dove si perde?

Il tecnico ti fa provare un trucco: un ping **da R1**, ma con l'indirizzo di origine della rete di Marta. Così il router si comporta come se fosse un PC dell'ufficio.

```
R1-OFFICINA#ping 203.0.113.80 source GigabitEthernet0/0/1.10
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 203.0.113.80, timeout is 2 seconds:
Packet sent with a source address of 192.168.10.161
.....
Success rate is 0 percent (0/5)
```

Stesso router, stessa destinazione, stessa route. Cambia solo l'**origine**. Senza `source`, R1 usa l'indirizzo dell'interfaccia da cui esce il pacchetto, `.245` (rete di transito); con `source` ha usato `.161` (rete dell'ufficio). Con `.245` funziona, con `.161` no.

Ecco la risposta a **P-L37-02**: è la **D**. Un ping è un viaggio di **andata e ritorno**. All'andata il pacchetto arriva alla scatoletta, che sostituisce l'indirizzo privato con il suo pubblico (è il NAT, la traduzione degli indirizzi di L14) e lo manda su Internet. Al ritorno la scatoletta rimette l'indirizzo privato, `192.168.10.161` (o `.175`, se il ping viene dal PC di Marta), e cerca nella sua tabella: conosce solo la sua rete connessa `192.168.10.244/30` e Internet. La rete dell'ufficio, per lei, non esiste più: manda la risposta verso Internet, dove si perde. Con origine `.245` invece funzionava, perché `.245` sta nella rete connessa della scatoletta.

Le altre opzioni: il PC ha già la sua strada di default, il gateway `.161` (**A**); una seconda route uguale (**B**) non cambia niente, perché il guasto non è su R1; le route di IOS sono attive appena scritte, senza riavvii (**C**).

<a id="f-l37-02"></a>
**Figura 37.2**

![Il pacchetto del PC arriva al server passando da R1 e dalla scatoletta. La risposta torna alla scatoletta, che non ha una strada per la rete dell'ufficio e la rimanda verso Internet, dove si perde. Dopo che si aggiunge sulla scatoletta la route per 192.168.10.0/24 verso R1, la risposta torna al PC.](../figure/L37/F-L37-02.svg)

L'andata funziona, il ritorno no: la scatoletta non sa che la rete dell'ufficio sta dietro R1. Per semplicità la figura non mostra il NAT della scatoletta: su Internet la risposta viaggia verso il suo indirizzo pubblico, ed è lei a rimetterci la destinazione `.175`.

La scatoletta non è tua: la gestisce il provider. Marta chiama l'assistenza (il contratto «business» prevede queste modifiche) e il provider aggiunge due route statiche sulla scatoletta:

| Rete | Next hop |
| --- | --- |
| `192.168.10.0/24` | `192.168.10.245` (R1) |
| `192.168.11.0/24` | `192.168.10.245` (R1) |

Due righe larghe invece di sette precise: la `/24` copre tutte le reti del piano di L17, comprese quelle che oggi non esistono ancora, come la carrozzeria `.128/27`. E la rete di transito? Anche `.244/30` sta dentro la `/24`, ma sulla scatoletta la riga connessa `/30` è più lunga e vince: nessun conflitto. Il provider controlla anche che il NAT traduca gli indirizzi di tutte le reti nuove: è un lavoro che la scatoletta farà fino a L45.

Dieci minuti dopo, il PC di Marta apre il sito del fornitore. Tu salvi la configurazione di R1 con `copy running-config startup-config` (L24): senza, al primo riavvio la route sparirebbe.

> **Errore tipico · La route di ritorno dimenticata.** Si configura la strada di andata, si prova, non funziona, e si cerca il guasto **sul router appena configurato**. Ma ogni pacchetto ha bisogno di una strada **in tutti e due i sensi**, su **ogni** router del percorso. Quando un ping fallisce e la route di andata è giusta, chiediti sempre: «chi deve rispondere sa come tornare?».

> **All'esame.** Le domande sulle route statiche mostrano spesso due o tre router e la configurazione di uno solo. Prima di cercare l'errore nella riga scritta, controlla se **manca** una riga sull'altro router.

<a id="q-l37-03"></a>
**Ferma e prova · Q-L37-03** · *scelta multipla (più risposte giuste)*

Perché il PC di Marta (`192.168.10.175`) apra il sito `203.0.113.80`, che cosa serve? Seleziona tutte le risposte corrette.

- **A.** Sul PC, il gateway `192.168.10.161`.
- **B.** Su R1, una route specifica per `203.0.113.0/24`.
- **C.** Su R1, una route `0.0.0.0/0` verso `192.168.10.246`.
- **D.** Sulla scatoletta, una route `0.0.0.0/0` verso `192.168.10.245`.
- **E.** Sulla scatoletta, una route che contenga `192.168.10.175` verso `192.168.10.245`.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta: senza gateway il PC non manda fuori dalla sua rete niente.
- **B.** Non serve: la route di default copre già `203.0.113.80`.
- **C.** Corretta: è la strada di andata da R1.
- **D.** Sbagliata e pericolosa: la scatoletta manderebbe a R1 **tutto** ciò che non conosce, Internet compresa, e R1 glielo rimanderebbe indietro.
- **E.** Corretta: è la strada di ritorno. La `/24` del provider va benissimo, perché contiene `.175`.

</details>

> **Sotto il cofano · Il pacchetto che rimbalza.** Ripensa al pacchetto per `.150` di Q-L37-02. R1 lo manda alla scatoletta, che ora ha una strada per tutta la `192.168.10.0/24` verso R1 e glielo rimanda; R1 lo rimanda alla scatoletta… finché il TTL arriva a zero. È un piccolo **anello di routing** (*routing loop*) che riguarda solo gli indirizzi non usati. Nelle reti grandi si evita con una route verso l'interfaccia `Null0`, un «cestino» che scarta tutto ciò che riceve: è oltre il programma d'esame.

> **Pausa · fine della prima seduta.** Fermati qui: la migrazione è finita e la rete dell'officina va su Internet. Prima di chiudere, spiega a voce perché il ping da R1 funzionava e quello dal PC di Marta no, e che cosa cambiava l'opzione `source`. Se vuoi mettere subito le mani sulla tastiera, i **passi 1–5** di A-L37-01, in [37.8](#l37_8), usano solo ciò che hai letto finora.

---

<a id="l37_5"></a>
## 37.5 Arriva la carrozzeria: le route di rete

> **Si riparte da qui.** `R1-OFFICINA` conosce le sue sette VLAN e ha una route di default verso la scatoletta, `192.168.10.246`. La scatoletta ha le route di ritorno per `192.168.10.0/24` e `192.168.11.0/24` verso R1, `192.168.10.245`. La regola da non dimenticare: ogni pacchetto ha bisogno dell'andata **e** del ritorno.

Tre settimane dopo la migrazione, Marta rileva la carrozzeria di un amico che va in pensione, a pochi chilometri dall'officina. Il responsabile è **Luca**, il carrozziere più esperto, che ha una richiesta precisa: «Voglio aprire le schede dei lavori nel gestionale, come fate voi, e voglio Internet. Il resto non mi interessa».

Il provider ha steso un **collegamento punto-punto** (*point-to-point*) fra le due sedi: per i router è come un lungo cavo Ethernet. Il tecnico ha montato in carrozzeria il secondo router, `R-CARROZZERIA`, e ha già configurato le interfacce secondo il piano di L17:

| Router | Interfaccia | Indirizzo | Rete |
| --- | --- | --- | --- |
| `R1-OFFICINA` | G0/0/2 | `192.168.10.241/30` | collegamento `192.168.10.240/30` |
| `R-CARROZZERIA` | G0/0/0 | `192.168.10.242/30` | collegamento |
| `R-CARROZZERIA` | G0/0/1 | `192.168.10.129/27` | LAN carrozzeria `192.168.10.128/27` |

In carrozzeria per ora c'è una sola rete, senza VLAN; il PC dell'accettazione, quello di Luca, ha l'indirizzo fisso `192.168.10.130`, gateway `.129`. «Le route», dice il tecnico, «le scrivi tu.»

**Su R1** serve una strada per la rete della carrozzeria. È una **route di rete**:

```
R1-OFFICINA(config)#ip route 192.168.10.128 255.255.255.224 192.168.10.242
```

**Su R-CARROZZERIA** potresti scrivere una route per ogni rete dell'officina: sette, più una per Internet. Ma guarda la carrozzeria dal punto di vista del suo router: **qualunque** destinazione che non sia la sua LAN sta dall'altra parte del collegamento. Una rete con una sola uscita si chiama **rete terminale** (*stub network*), e per lei la scelta giusta è una sola route di default:

```
R-CARROZZERIA(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.241
```

Una riga invece di otto, e quando l'officina aggiungerà una VLAN, la carrozzeria non dovrà cambiare niente.

Per vedere solo le route statiche c'è `show ip route static`:

```
R1-OFFICINA#show ip route static
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       …

Gateway of last resort is 192.168.10.246 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 192.168.10.246
      192.168.10.0/24 is variably subnetted, 15 subnets, 5 masks
S        192.168.10.128/27 [1/0] via 192.168.10.242
```

La riga di titolo conta **tutte** le sottoreti di `192.168.10.0/24` nella tabella (ora 15: le 12 di prima, la rete del collegamento con il suo indirizzo locale, e la statica), anche se il comando ne mostra solo una.

```
R-CARROZZERIA#show ip route
…
Gateway of last resort is 192.168.10.241 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 192.168.10.241
      192.168.10.0/24 is variably subnetted, 4 subnets, 3 masks
C        192.168.10.128/27 is directly connected, GigabitEthernet0/0/1
L        192.168.10.129/32 is directly connected, GigabitEthernet0/0/1
C        192.168.10.240/30 is directly connected, GigabitEthernet0/0/0
L        192.168.10.242/32 is directly connected, GigabitEthernet0/0/0
```

E la scatoletta, quando Luca naviga? Non serve richiamare il provider: la sua `192.168.10.0/24` verso R1 copre già `.128/27`, e R1 passa le risposte a R-CARROZZERIA con la route di rete.

<a id="q-l37-04"></a>
**Ferma e prova · Q-L37-04** · *scelta singola*

Luca apre un sito su Internet. Per quali router passa la **risposta** del sito, e con quale riga ciascuno la inoltra?

- **A.** Scatoletta (`0.0.0.0/0`), poi R1 (`0.0.0.0/0`), poi R-CARROZZERIA (rete connessa).
- **B.** Scatoletta (`192.168.10.0/24` → `.245`), poi R1 (`192.168.10.128/27` → `.242`), poi R-CARROZZERIA (rete connessa).
- **C.** Scatoletta (`192.168.10.0/24` → `.245`), poi R-CARROZZERIA direttamente, senza passare da R1.
- **D.** Scatoletta (nessuna riga: serve una route `.128/27` sulla scatoletta), poi R1.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Le route di default portano **verso** Internet, non indietro: R1 rimanderebbe il pacchetto alla scatoletta.
- **B.** Corretta: ogni router usa la riga più specifica che contiene `192.168.10.130`.
- **C.** La scatoletta non è collegata alla carrozzeria: il suo next hop è `.245`, cioè R1.
- **D.** La `/24` contiene già `.128/27`: una route in più non serve.

</details>

---

<a id="l37_6"></a>
## 37.6 Next hop, interfaccia di uscita o tutti e due

Hai scritto le route con il **next hop**. Ci sono altri due modi, e all'esame li trovi tutti e tre.

<a id="t-l37-03"></a>
**Tabella 37.3 · T-L37-03** · tre modi di indicare la strada verso `192.168.10.128/27`

| Forma | Comando | Come appare nella tabella | Come trova la strada il router |
| --- | --- | --- | --- |
| Next hop | `ip route 192.168.10.128 255.255.255.224 192.168.10.242` | `S 192.168.10.128/27 [1/0] via 192.168.10.242` | cerca `.242` nella tabella (ricerca ricorsiva), trova G0/0/2, chiede con ARP il MAC di `.242` |
| Interfaccia di uscita | `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2` | `S 192.168.10.128/27 is directly connected, GigabitEthernet0/0/2` | tratta la destinazione come se fosse sul cavo: chiede con ARP il MAC di **ogni** destinazione (`.130`, `.131`…) |
| Tutti e due | `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2 192.168.10.242` | `S 192.168.10.128/27 [1/0] via 192.168.10.242, GigabitEthernet0/0/2` | esce da G0/0/2 verso `.242`, senza ricerca ricorsiva |

**La ricerca ricorsiva** (*recursive lookup*). L'hai incontrata in [34.3](L34_router_decide.md#l34_3): con il solo next hop, R1 fa **due** ricerche. Cerca `192.168.10.130` e trova «via `192.168.10.242`»; poi cerca `.242` e trova la riga connessa `192.168.10.240/30` su G0/0/2. Ora sa da dove uscire: chiede con ARP il MAC di `.242` (una volta sola: resta nella tabella ARP, L20) e lo mette nel frame.

**In Packet Tracer** la terza forma, con interfaccia e next hop insieme, in IPv4 **non è accettata**: è un limite del simulatore, non di IOS. Nei laboratori usi quindi il solo next hop; la forma completa la impari qui, perché negli apparati veri serve.

<a id="f-l37-03"></a>
**Figura 37.3**

![R1 cerca la destinazione 192.168.10.130 e trova la route statica via 192.168.10.242; poi cerca 192.168.10.242 e trova la rete connessa su GigabitEthernet0/0/2. Il pacchetto esce da quell'interfaccia, nel frame il MAC del router della carrozzeria.](../figure/L37/F-L37-03.svg)

La ricerca ricorsiva: la prima riga dice «a chi» consegnare, la seconda «da dove» uscire.

**Quando una route statica sparisce dalla tabella.** Una route statica resta nella configurazione, ma entra nella **tabella** solo se è utilizzabile:

- con il **next hop**, solo se un'altra riga della tabella porta al next hop. Se G0/0/2 si spegne, sparisce la riga connessa `.240/30`, l'unica che porta davvero a `.242`;
- con l'**interfaccia di uscita**, da sola o insieme al next hop, solo se l'interfaccia è accesa (*up/up*).

Di un guasto **oltre** il next hop, invece, il router non si accorge: la route resta lì e i pacchetti si perdono più avanti.

> **Errore tipico · La route che non vuole sparire.** Se il collegamento cade, ma un'**altra** route più larga contiene il next hop, la ricerca ricorsiva trova comunque una risposta e la statica **resta** nella tabella, puntando dalla parte sbagliata. Per esempio: la route usa il next hop `10.10.10.2`, il suo collegamento è spento, ma c'è anche una route per tutta la `10.0.0.0/8` verso un altro router. Con la sola route di default il comportamento può cambiare da una versione di IOS all'altra. Il rimedio è la forma con **tutti e due**, interfaccia e next hop: spenta l'interfaccia, la route esce di sicuro. Conta soprattutto per le route di riserva del prossimo paragrafo. In Packet Tracer, dove questa forma manca, si toglie la causa: sul router con la route di riserva non si mette una default che possa «prendersi» il next hop. Lo provi in [F.4](../appendici/F_laboratori_integrati.md#f_4).

**Quale forma scegliere.** Su un collegamento Ethernet usa il **next hop**, o tutti e due. La sola interfaccia va bene sui vecchi collegamenti seriali punto-punto, dove dall'altra parte c'è un solo apparato. Su Ethernet funziona soltanto se il router vicino risponde agli ARP «al posto» degli host che stanno dietro di lui (*proxy ARP*, attivo per impostazione predefinita su IOS): la tabella ARP si riempie con una riga per ogni destinazione e, se qualcuno spegne il proxy ARP, tutto si ferma.

> **Errore tipico · La default sull'interfaccia Ethernet.** `ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0/0` sembra comoda, ma obbliga R1 a chiedere con ARP il MAC di **ogni indirizzo di Internet** che qualcuno visita. Anche IOS può avvisarti, quando la scrivi, che senza gateway le prestazioni ne risentono. Per la default su Ethernet, indica sempre il next hop.

> **Sotto il cofano · Ricorsione su più livelli.** Il next hop può anche stare lontano, se un'altra riga della tabella lo contiene: il router fa una ricerca in più. Funziona, ma ogni livello è un punto in più in cui sbagliare: nelle reti piccole, next hop sempre sul collegamento diretto.

<a id="q-l37-05"></a>
**Ferma e prova · Q-L37-05** · *lettura di un output*

Su un router leggi questa riga:

```
S        192.168.10.128/27 is directly connected, GigabitEthernet0/0/2
```

Quale comando l'ha creata?

- **A.** `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2`
- **B.** `ip route 192.168.10.128 255.255.255.224 192.168.10.242`
- **C.** `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2 192.168.10.242`
- **D.** Nessuno: è una rete connessa, configurata sull'interfaccia.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: con la sola interfaccia la statica appare «direttamente connessa», senza `via`.
- **B.** Con il next hop la riga mostrerebbe `[1/0] via 192.168.10.242`.
- **C.** Con tutti e due comparirebbe `via 192.168.10.242, GigabitEthernet0/0/2`.
- **D.** La lettera all'inizio è `S`, non `C`: è una statica, anche se la frase dice «directly connected».

</details>

---

<a id="l37_7"></a>
## 37.7 Route host e route floating: il caso del 4G

Lasciamo per un momento l'officina. La **Pasticceria Bianchi** (un caso inventato) vende anche online, e senza Internet non riceve gli ordini. Ha due collegamenti: la **fibra**, veloce, e un router **4G** di riserva. Il router della pasticceria, `R-PASTICCERIA`, è collegato a entrambi.

| Interfaccia di `R-PASTICCERIA` | Indirizzo | Verso |
| --- | --- | --- |
| G0/0/0 | `10.0.1.2/30` | router della fibra, `10.0.1.1` |
| G0/0/1 | `10.0.2.2/30` | router 4G, `10.0.2.1` |
| G0/0/2 | `192.168.50.1/24` | LAN della pasticceria |

I due router del provider fanno il NAT per la LAN, quindi la strada del ritorno è affar loro.

**La route floating.** Si vuole: «esci dalla fibra; se la fibra non c'è, esci dal 4G». Due route di default, con **distanze amministrative diverse**:

```
R-PASTICCERIA(config)#ip route 0.0.0.0 0.0.0.0 10.0.1.1
R-PASTICCERIA(config)#ip route 0.0.0.0 0.0.0.0 10.0.2.1 10
```

La prima ha distanza 1 (predefinita), la seconda **10**. Per la stessa destinazione entra nella tabella solo la distanza più bassa (L34): la seconda resta nella configurazione, invisibile nella tabella, «galleggiante» (*floating*): è pronta, ma non lavora.

**La route host.** Il fornitore del registratore di cassa telematico chiede che la cassa raggiunga il suo server, `203.0.113.45`, sempre attraverso il 4G, perché la SIM è sua e il traffico verso quel server è compreso nel contratto. Serve una route per **un solo indirizzo**, con maschera `255.255.255.255` (`/32`):

```
R-PASTICCERIA(config)#ip route 203.0.113.45 255.255.255.255 10.0.2.1
```

La `/32` è il prefisso più lungo possibile e batte la default, che ha la stessa distanza: fra reti **diverse** decide il prefisso, non la distanza (L34).

```
R-PASTICCERIA#show ip route static
…
Gateway of last resort is 10.0.1.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 10.0.1.1
      203.0.113.0/32 is subnetted, 1 subnets
S        203.0.113.45 [1/0] via 10.0.2.1
```

La floating non c'è. Poi, un martedì, un escavatore taglia la fibra in strada e il router della fibra perde il collegamento; per semplicità, in questo caso anche la porta G0/0/0 della pasticceria si spegne:

```
%LINK-3-UPDOWN: Interface GigabitEthernet0/0/0, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/0, changed state to down
```

```
R-PASTICCERIA#show ip route static
…
Gateway of last resort is 10.0.2.1 to network 0.0.0.0

S*    0.0.0.0/0 [10/0] via 10.0.2.1
      203.0.113.0/32 is subnetted, 1 subnets
S        203.0.113.45 [1/0] via 10.0.2.1
```

La rete `10.0.1.0/30` non è più connessa, il next hop `10.0.1.1` non è più raggiungibile, la route principale esce dalla tabella e la floating **entra**: `[10/0]`, la sua distanza. Gli ordini online riprendono attraverso il 4G. Quando la fibra torna, la route principale rientra e la floating torna nell'ombra, da sola.

<a id="f-l37-04"></a>
**Figura 37.4**

![Il router ha due route di default nella configurazione, con distanza 1 verso la fibra e 10 verso il 4G. Nella tabella c'è solo quella della fibra. Quando la fibra si interrompe e l'interfaccia si spegne, la route principale sparisce e quella del 4G entra nella tabella; quando la fibra torna, la situazione si ripristina.](../figure/L37/F-L37-04.svg)

La floating che subentra: due route nella configurazione, una sola nella tabella, finché la principale non sparisce.

> **Nel mondo reale · Quando la floating non scatta.** La floating subentra solo se la route principale **esce dalla tabella**, cioè se si spegne l'interfaccia o nessuna riga porta più al next hop (37.6). Ma spesso il guasto è più lontano: il router della fibra resta acceso, la porta verso la pasticceria resta verde, e la linea è interrotta **oltre**. La route principale resta, la floating resta nell'ombra, e la pasticceria è isolata. Per questi casi IOS può sorvegliare una destinazione lontana con dei ping automatici (IP SLA) e ritirare la route quando non risponde più: è oltre il programma d'esame.

> **All'esame · Floating e protocolli dinamici.** Una floating deve avere una distanza **più alta** della route che protegge. Contro una statica (1) basta 2 o più. Contro una route OSPF (110, L39) serve più di 110, per esempio **111** o 130: una statica con distanza 10 **vincerebbe** su OSPF e prenderebbe il suo posto, invece di aspettare.

<a id="q-l37-06"></a>
**Ferma e prova · Q-L37-06** · *scenario*

Fibra tagliata, la pasticceria lavora sul 4G. Il server del registratore di cassa, `203.0.113.45`, è ancora raggiungibile? E quando la fibra torna, per quale strada ci arriva la cassa?

<details>
<summary>Riscontro</summary>

Sì, e **sempre dal 4G**, in tutti e due i momenti: la route host `/32` via `10.0.2.1` resta nella tabella finché G0/0/1 è accesa, e vince sulla default (qualunque essa sia) perché ha il prefisso più lungo. Se invece si spegnesse la porta verso il **4G**, anche la cassa passerebbe dalla fibra, l'unica strada rimasta. Rileggi il paragrafo [37.7](#l37_7).

</details>

<a id="cg-l37-01"></a>
**Caso guidato · CG-L37-01** · il negozio di biciclette

Il router `R-BICI` (caso inventato) ha la LAN `192.168.60.0/24`, il collegamento principale verso il router del provider `172.16.0.1` (rete `172.16.0.0/30`, interfaccia G0/0/0) e uno di riserva verso un secondo router `172.16.0.5` (rete `172.16.0.4/30`, G0/0/1). In più, la telecamera del negozio deve inviare le immagini al server dell'assicurazione, `198.51.100.77`, sempre dal collegamento di riserva. Completa.

1. Route di default principale: `ip route ________ ________ ________`
2. Route di default di riserva, con distanza 5: `ip route 0.0.0.0 0.0.0.0 ________ ____`
3. Route host per il server: `ip route ________ ________ 172.16.0.5`
4. Che cosa mostra `show ip route static` quando tutto funziona? Quante righe `S`?

<details>
<summary>Riscontro</summary>

1. `ip route 0.0.0.0 0.0.0.0 172.16.0.1`
2. `ip route 0.0.0.0 0.0.0.0 172.16.0.5 5`
3. `ip route 198.51.100.77 255.255.255.255 172.16.0.5`
4. **Due** righe `S`: la default principale `S* 0.0.0.0/0 [1/0] via 172.16.0.1` e la host `S 198.51.100.77 [1/0] via 172.16.0.5`. La floating non compare finché la principale è nella tabella.

</details>

> **Pausa · fine della seconda seduta.** Fermati qui. Quando riprendi, prima del laboratorio, rispondi senza guardare: quali due route hai scritto per collegare la carrozzeria, e su quali router? Perché una floating con distanza 10 non si vede in `show ip route`? Le risposte sono nei paragrafi [37.5](#l37_5) e [37.7](#l37_7).

---

<a id="l37_8"></a>
## 37.8 Laboratorio: la migrazione e la carrozzeria

Nel laboratorio i router sono **ISR4331** di Packet Tracer: le porte hanno gli stessi nomi usati nella storia (G0/0/0, G0/0/1, G0/0/2). Attento alla **G0/0/2**: è un alloggiamento SFP vuoto, e prima di collegarci un cavo in rame serve un modulo **GLC-T**. Nel file già pronto c'è; se costruisci la rete da zero, montalo a router spento come in [A-L35-02](L35_primo_router.md#a-l35-02).

Prima un esempio svolto, poi tocca a te.

<a id="es-l37-01"></a>
**Esempio svolto · ES-L37-01** · la route di ritorno dimenticata, in carrozzeria

In 37.5 hai visto le due route già scritte. In realtà, quel giorno, scrivi prima quella di R1 verso `.128/27` e provi subito dal PC di Marta verso il PC di Luca: fallisce. Ecco come si ragiona.

**Passo 1. Dove si ferma?** Dal PC di Marta:

```
C:\> tracert 192.168.10.130

Traccia instradamento verso 192.168.10.130 su un massimo di 30 punti di passaggio

  1    <1 ms    <1 ms    <1 ms  192.168.10.161
  2     *        *        *     Richiesta scaduta.
  3     *        *        *     Richiesta scaduta.
…
```

Il primo salto risponde, poi silenzio. Attenzione: traceroute **non** dice se il pacchetto si perde all'andata o al ritorno. Dice solo che dal secondo salto le risposte **non arrivano**.

**Passo 2. Prova da R1, con due origini.**

```
R1-OFFICINA#ping 192.168.10.130
…
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/2 ms
R1-OFFICINA#ping 192.168.10.130 source GigabitEthernet0/0/1.10
…
Packet sent with a source address of 192.168.10.161
.....
Success rate is 0 percent (0/5)
```

Senza `source`, l'origine è `.241`, l'interfaccia di uscita: una rete che R-CARROZZERIA **conosce** (è connessa). Con l'origine `.161`, no. È lo stesso schema della scatoletta: l'andata c'è, il ritorno manca.

**Passo 3. Guarda la tabella dell'altro router.**

```
R-CARROZZERIA#show ip route
…
Gateway of last resort is not set

      192.168.10.0/24 is variably subnetted, 4 subnets, 3 masks
C        192.168.10.128/27 is directly connected, GigabitEthernet0/0/1
…
```

Nessuna strada per `192.168.10.160/27`, nessun gateway di ultima istanza. La risposta del PC di Luca arriva al suo gateway, R-CARROZZERIA, che la scarta.

**Passo 4. Correggi e verifica.** `ip route 0.0.0.0 0.0.0.0 192.168.10.241` su R-CARROZZERIA. Poi di nuovo:

```
C:\> tracert 192.168.10.130

Traccia instradamento verso 192.168.10.130 su un massimo di 30 punti di passaggio

  1    <1 ms    <1 ms    <1 ms  192.168.10.161
  2     1 ms     1 ms     1 ms  192.168.10.242
  3     2 ms     1 ms     1 ms  192.168.10.130

Traccia completata.
```

Il secondo salto è R-CARROZZERIA, con l'indirizzo dell'interfaccia da cui ha ricevuto il pacchetto, `.242`.

**Il ragionamento in breve:** traceroute ti dice dove smettono le risposte; il ping da R1 con due origini ti dice se manca l'andata o il ritorno; la tabella dell'**altro** router ti dice quale riga manca.

<a id="a-l37-01"></a>
**Attività · A-L37-01** · le route statiche dell'officina in Packet Tracer

Costruisci questa rete e salvala come `L37_statiche.pkt`. Configura gli indirizzi, ma **nessuna route statica**:

- `R1-OFFICINA`: G0/0/0 `192.168.10.245/30`, G0/0/1.10 `192.168.10.161/27` (la LAN dell'ufficio ridotta alla sola VLAN 10, con `SW1-UFFICIO`), G0/0/2 `192.168.10.241/30`;
- `PC-MARTA` `192.168.10.175/27` e `SRV-GESTIONALE` `192.168.10.170/27`, gateway `.161` (nel laboratorio gli indirizzi sono fissi);
- `SCATOLETTA`, un ISR4331 che fa la parte della scatoletta: G0/0/0 `192.168.10.246/30`, G0/0/1 `203.0.113.1/24` verso `SRV-FORNITORE` `203.0.113.80` (gateway `203.0.113.1`). Nel laboratorio Internet è ridotta a questo server, e non c'è NAT;
- `R-CARROZZERIA`: G0/0/0 `192.168.10.242/30`, G0/0/1 `192.168.10.129/27`, uno switch e `PC-LUCA` `192.168.10.130/27`, gateway `.129`.

I passi 1–5 ripercorrono la prima seduta, i passi 6–9 la seconda.

1. Su ogni router, `show ip interface brief`: le interfacce usate devono essere `up up`. Da R1 fai `ping 192.168.10.246` e `ping 192.168.10.242`: i vicini rispondono anche senza route, perché sono su reti connesse.
2. Da `PC-MARTA` (*Desktop → Command Prompt*) fai `ping 203.0.113.80`. Annota il messaggio.
3. Su R1 configura la route di default verso `192.168.10.246`. Verifica con `show ip route`: cerca la riga `S*` e `Gateway of last resort`.
4. Da R1 `ping 203.0.113.80`; poi da `PC-MARTA` di nuovo. Annota la differenza.
5. Fai la parte del provider: su `SCATOLETTA` configura `ip route 192.168.10.0 255.255.255.0 192.168.10.245`. Riprova da `PC-MARTA`.
6. Su R1 configura la route di rete verso `192.168.10.128/27`. Da `PC-MARTA` fai `ping 192.168.10.130` e `tracert 192.168.10.130`.
7. Correggi come in ES-L37-01 e riprova. Poi da `PC-LUCA` fai `ping 203.0.113.80` e `ping 192.168.10.170`.
8. Esperimento: su R1 togli la route di rete con `no ip route 192.168.10.128 255.255.255.224 192.168.10.242` e mettila con la sola interfaccia, `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2`. Guarda `show ip route static`, fai un ping da `PC-MARTA` a `PC-LUCA` e poi guarda `show ip arp` su R1. Alla fine rimetti la forma con il next hop.
9. Salva la configurazione su tutti e tre i router (`copy running-config startup-config`) e il file con un nome tuo: lo stesso laboratorio, completato, è il punto di partenza di L38.

<details>
<summary>Che cosa aspettarsi</summary>

2. `Reply from 192.168.10.161: Destination host unreachable.`: Packet Tracer mostra i messaggi in inglese. È l'ICMP di R1, che non ha una strada.
3. `S* 0.0.0.0/0 [1/0] via 192.168.10.246` e `Gateway of last resort is 192.168.10.246 to network 0.0.0.0`.
4. Da R1 il ping riesce (il primo pacchetto può andare perso per l'ARP). Da `PC-MARTA` invece `Request timed out.`: la scatoletta non sa tornare verso `.160/27`.
5. Ora `PC-MARTA` raggiunge `SRV-FORNITORE`.
6. Il ping fallisce; `tracert` mostra `192.168.10.161` e poi asterischi. Manca la route di ritorno su R-CARROZZERIA.
7. Con `ip route 0.0.0.0 0.0.0.0 192.168.10.241` su R-CARROZZERIA tutto funziona: `PC-LUCA` raggiunge anche il fornitore, perché la route `/24` della scatoletta copre la carrozzeria.
8. All'inserimento può comparire un avviso sulla route senza gateway: è quello di 37.6. La riga diventa `S 192.168.10.128/27 is directly connected, GigabitEthernet0/0/2`. Se il ping funziona, è grazie al proxy ARP di R-CARROZZERIA; in `show ip arp` su R1 compare una riga per `192.168.10.130` con il MAC di R-CARROZZERIA G0/0/0, cioè lo stesso MAC della riga di `.242`. Se invece il ping si ferma, è probabile che il simulatore non stia facendo il proxy ARP: su Ethernet questa forma dipende proprio dal vicino. Passa alla forma con il next hop.

In Packet Tracer il ping con `source` su una riga sola può essere rifiutato. In quel caso scrivi solo `ping` e premi Invio: il ping esteso ti chiede le opzioni una per una. Alla richiesta dell'origine scrivi un **indirizzo IP** del router, per esempio `192.168.10.161`, non il nome dell'interfaccia. Se `show ip route static` non è accettato, usa `show ip route` e guarda le righe `S`.

</details>

<a id="a-l37-02"></a>
**Attività · A-L37-02** · variante senza istruzioni: la floating della pasticceria

Costruisci da zero in Packet Tracer la rete della Pasticceria Bianchi di 37.7, con tre ISR4331 (`R-PASTICCERIA`, `FIBRA`, `MODEM-4G`), un PC nella LAN (`192.168.50.10/24`, gateway `.1`) e un server `203.0.113.80/24` collegato con uno switch sia a `FIBRA` (G0/0/1 `203.0.113.1`) sia a `MODEM-4G` (G0/0/1 `203.0.113.2`); gateway del server `203.0.113.1`. La LAN della pasticceria sta sulla G0/0/2 di `R-PASTICCERIA`: ricorda il modulo GLC-T.

**Obiettivo:** il PC raggiunge il server dalla fibra; se stacchi il cavo fra `R-PASTICCERIA` e `FIBRA`, lo raggiunge dal 4G; quando lo riattacchi, si torna alla fibra. Verifica ogni stato con `show ip route static` e con `tracert` dal PC.

Un aiuto solo: nel laboratorio non c'è NAT, quindi **anche il ritorno** ha bisogno delle sue route, e di una sua floating.

<details>
<summary>Che cosa aspettarsi</summary>

- Su `R-PASTICCERIA`: `ip route 0.0.0.0 0.0.0.0 10.0.1.1` e `ip route 0.0.0.0 0.0.0.0 10.0.2.1 10`.
- Su `MODEM-4G`: `ip route 192.168.50.0 255.255.255.0 10.0.2.2`.
- Su `FIBRA`: `ip route 192.168.50.0 255.255.255.0 10.0.1.2` e la floating di ritorno `ip route 192.168.50.0 255.255.255.0 203.0.113.2 10`: quando il collegamento con la pasticceria cade, le risposte del server arrivano comunque a `FIBRA` (è il gateway del server), che le passa a `MODEM-4G`. Il solo next hop basta, perché su `FIBRA` non c'è una default che possa tenere in vita la route principale (37.6).
- Fibra attiva: `tracert` dal PC mostra `192.168.50.1`, `10.0.1.1`, `203.0.113.80`. Cavo staccato: `192.168.50.1`, `10.0.2.1`, `203.0.113.80`, e la tabella mostra `S* 0.0.0.0/0 [10/0] via 10.0.2.1`. Riattaccato il cavo, si torna alla fibra appena l'interfaccia è di nuovo `up`.
- Se ti sei dimenticato la floating di ritorno su `FIBRA`, a cavo staccato il `tracert` mostra i primi due salti, `192.168.50.1` e `10.0.2.1`, poi asterischi. `MODEM-4G` risponde perché ha la sua route verso la LAN; le risposte del server, invece, arrivano a `FIBRA`, che non ha più una strada verso la pasticceria. È di nuovo la route di ritorno dimenticata.

Nella realtà i due router del provider farebbero il NAT, e il problema del ritorno non ci sarebbe: il laboratorio ti costringe a vederlo.

</details>

<a id="ct-l37-01"></a>
**Caso tuo · CT-L37-01** · l'agenzia con la filiale

L'agenzia immobiliare Neri (caso inventato) ha una sede e una filiale.

| Router | Interfaccia | Indirizzo | Verso |
| --- | --- | --- | --- |
| `R-SEDE` | G0/0/0 | `198.51.100.6/30` | router del provider `198.51.100.5` (Internet) |
| `R-SEDE` | G0/0/1 | `10.10.1.1/24` | LAN della sede |
| `R-SEDE` | G0/0/2 | `10.10.255.1/30` | collegamento con la filiale |
| `R-FILIALE` | G0/0/0 | `10.10.255.2/30` | collegamento con la sede |
| `R-FILIALE` | G0/0/1 | `10.10.2.1/24` | LAN della filiale |
| `R-FILIALE` | G0/0/2 | `10.10.3.2/30` | router 4G `10.10.3.1` (Internet di riserva) |

`R-SEDE` fa il NAT verso Internet per tutte e due le LAN; anche il router 4G fa il NAT. Scrivi:

1. le route statiche di `R-SEDE`;
2. le route statiche di `R-FILIALE`, compresa una riserva verso Internet attraverso il 4G;
3. se il collegamento sede–filiale cade, la filiale raggiunge ancora Internet? E raggiunge ancora la LAN della sede?

<details>
<summary>Soluzione</summary>

1. `R-SEDE`: `ip route 0.0.0.0 0.0.0.0 198.51.100.5` e `ip route 10.10.2.0 255.255.255.0 10.10.255.2`.
2. `R-FILIALE`: `ip route 0.0.0.0 0.0.0.0 10.10.255.1` (la filiale è una rete terminale: tutto passa dalla sede) e la floating `ip route 0.0.0.0 0.0.0.0 10.10.3.1 10` (qualunque distanza maggiore di 1 va bene).
3. **Internet sì**: G0/0/0 si spegne, la default principale esce dalla tabella e la floating porta tutto al 4G, che fa il NAT. **La LAN della sede no**: i pacchetti per `10.10.1.0/24` seguono la default verso il 4G e finiscono su Internet, dove gli indirizzi privati non si instradano (L14). Per collegare le due LAN attraverso Internet serve una VPN, che vedrai in L59.

**Criterio di riuscita:** ogni route ha la destinazione scritta come rete e maschera, il next hop su una rete connessa, e nessuna strada di andata è senza la sua strada di ritorno.

</details>

---

<a id="l37_9"></a>
## 37.9 Spiegalo con parole tue

<a id="e-l37-01"></a>
**Spiegalo con parole tue · E-L37-01** · *risposta aperta*

Luca ti chiede: «Il router dell'officina sapeva la strada per la carrozzeria. Perché, finché non hai toccato il mio router, il PC di Marta non mi raggiungeva?». Rispondigli in 5–7 righe, senza sigle, usando le parole andata, ritorno e cartello.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che ogni messaggio ha bisogno di una risposta, quindi di due viaggi;
- dice che il router dell'officina aveva il cartello per l'andata, ma quello della carrozzeria non aveva il cartello per tornare;
- spiega perché il router dell'officina, da solo, sembrava funzionare (parlava da un indirizzo che la carrozzeria conosceva già).

**Esempio:** «Ogni messaggio del PC di Marta aspetta una risposta del tuo PC: sono due viaggi, l'andata e il ritorno. Il router dell'officina aveva il cartello per venire da te, quindi l'andata funzionava. Il tuo PC rispondeva e consegnava la risposta al tuo router, ma il tuo router non aveva nessun cartello per l'ufficio di Marta, e la buttava via. Quando provavo dal router dell'officina sembrava tutto a posto, perché il router parlava dal suo lato del cavo che vi unisce, e quello il tuo router lo conosce. Ho aggiunto sul tuo router un cartello solo: "tutto ciò che non è qui, va all'officina".»

</details>

---

<a id="l37_r2"></a>
## Riepilogo

- Senza una riga adatta nella tabella, un router **scarta** il pacchetto e di norma manda un ICMP Destination Unreachable. Le reti non connesse gliele dici tu, con le route **statiche** (`S`), o un protocollo.
- `ip route <rete> <maschera> {next hop | interfaccia | interfaccia next hop} [distanza]`. Maschera in decimale puntato; distanza predefinita **1**.
- **Default:** `0.0.0.0 0.0.0.0`, la `S*`, e `Gateway of last resort`. È la soluzione naturale per le **reti terminali** (*stub*). Su un router non si usa `ip default-gateway`.
- **Di rete:** una rete precisa. **Host:** maschera `255.255.255.255`, `/32`, vince su tutto per il prefisso più lungo. **Floating:** distanza più alta della principale; entra in tabella solo quando la principale esce.
- Con il **next hop** il router fa una **ricerca ricorsiva**; con la sola **interfaccia** su Ethernet chiede l'ARP di ogni destinazione e dipende dal proxy ARP. Su Ethernet: next hop, o tutti e due.
- Una statica esce dalla tabella se l'interfaccia indicata si spegne o se nessuna riga porta più al next hop, ma **non** se il guasto è oltre il router vicino. Per una strada con una riserva, la forma più sicura è interfaccia **e** next hop.
- **Andata e ritorno:** ogni router del percorso deve sapere tornare. Per scoprire il ritorno mancante: `traceroute`, `ping … source …` dal router, `show ip route` sull'**altro** router.
- Officina: R1 `0.0.0.0/0` → `.246` e `192.168.10.128/27` → `.242`; R-CARROZZERIA `0.0.0.0/0` → `.241`; la scatoletta (provider) `192.168.10.0/24` e `192.168.11.0/24` → `.245`.

---

<a id="l37_v"></a>
## 37.10 Verifica della lezione

Dodici domande; le quattro prima dell'ultima ripassano L34, L17, L21 e L20. Annota la sicurezza, poi controlla nel paragrafo 37.11.

<a id="v-l37-01"></a>
### V-L37-01 · scelta singola

Quale comando crea su un router una route di default verso `10.0.1.1`?

- **A.** `ip default-gateway 10.0.1.1`
- **B.** `ip route 0.0.0.0 255.255.255.255 10.0.1.1`
- **C.** `ip route 0.0.0.0/0 10.0.1.1`
- **D.** `ip route 0.0.0.0 0.0.0.0 10.0.1.1`

<a id="v-l37-02"></a>
### V-L37-02 · lettura di un output

Nella riga `S        192.168.10.128/27 [1/0] via 192.168.10.242`, che cosa indicano i numeri fra parentesi quadre?

- **A.** Il numero di salti e il numero di route.
- **B.** La distanza amministrativa e la metrica.
- **C.** La metrica e la distanza amministrativa.
- **D.** La priorità e il numero dell'interfaccia.

<a id="v-l37-03"></a>
### V-L37-03 · vero o falso, con motivazione

«Una route floating compare nella tabella di routing con la sua distanza alta, pronta a subentrare: per questo `show ip route` mostra due route di default.»

<a id="v-l37-04"></a>
### V-L37-04 · scenario

Per «fare ordine», sulla scatoletta il provider sostituisce la route `192.168.10.0/24` → `.245` con quattro route precise: `192.168.10.0/25`, `192.168.10.160/27`, `192.168.10.192/28` e `192.168.10.208/28`, tutte verso `.245`. Il lunedì, chi resta senza Internet? Perché?

<a id="v-l37-05"></a>
### V-L37-05 · calcolo

Scrivi su `R-CARROZZERIA` una route host verso il server del gestionale, attraverso R1. Serve davvero, nella configurazione di oggi?

<a id="v-l37-06"></a>
### V-L37-06 · trova l'errore

Su R1 c'è:

```
ip route 0.0.0.0 0.0.0.0 192.168.10.246
ip route 192.168.10.128 255.255.255.240 192.168.10.242
```

R-CARROZZERIA ha la sua default verso `.241`. Dal PC di Marta il PC di Luca (`.130`) risponde, ma la nuova stampante della carrozzeria, `192.168.10.150`, no. Trova l'errore e scrivi la riga corretta.

<a id="v-l37-07"></a>
### V-L37-07 · riordino

Metti in ordine ciò che fa R1 per inoltrare un pacchetto diretto a `192.168.10.130`, con la route `ip route 192.168.10.128 255.255.255.224 192.168.10.242`.

- **A.** Cerca `192.168.10.242` nella tabella e trova la rete connessa su G0/0/2.
- **B.** Manda il frame da G0/0/2, con il MAC di R-CARROZZERIA come destinazione.
- **C.** Cerca `192.168.10.130` nella tabella e trova la riga `192.168.10.128/27` via `.242`.
- **D.** Trova il MAC di `.242` nella tabella ARP, o lo chiede con ARP.

<a id="v-l37-08"></a>
### V-L37-08 · ripasso L34 · scelta singola

Un router impara `172.16.3.0/24` da OSPF e ha anche `ip route 172.16.3.0 255.255.255.0 10.0.13.1 130`. Quale route mette nella tabella?

- **A.** La statica, perché le statiche vincono sempre sui protocolli.
- **B.** Tutte e due, e divide il traffico.
- **C.** Quella OSPF, perché 110 è minore di 130.
- **D.** La statica, perché 130 è maggiore di 110.

<a id="v-l37-09"></a>
### V-L37-09 · ripasso L17 · calcolo

Dopo la migrazione, nel blocco libero `.244`–`.255` del piano di L17 il transito usa `192.168.10.244/30`. Quali indirizzi restano liberi, e quale rete, con quale prefisso, li contiene tutti?

<a id="v-l37-10"></a>
### V-L37-10 · ripasso L21 · scelta singola

Un `tracert` mostra il primo salto con i tempi e poi solo asterischi fino alla fine. Che cosa puoi concludere con certezza?

- **A.** Il router del secondo salto è spento.
- **B.** La destinazione blocca i ping, ma la strada è a posto.
- **C.** Il primo router non ha la route verso la destinazione.
- **D.** Dopo il primo salto le risposte non arrivano: la causa può essere un guasto o un filtro, all'andata o al ritorno.

<a id="v-l37-11"></a>
### V-L37-11 · ripasso L20 · scelta singola

Un pacchetto dal PC di Marta (`192.168.10.175`) al PC di Luca (`192.168.10.130`) esce da R1 su G0/0/2. Che indirizzi ha il frame?

- **A.** MAC di destinazione del PC di Luca; IP di destinazione `192.168.10.130`.
- **B.** MAC di destinazione di R-CARROZZERIA G0/0/0; IP di destinazione `192.168.10.242`.
- **C.** MAC di destinazione di R-CARROZZERIA G0/0/0; IP di destinazione `192.168.10.130`.
- **D.** MAC di destinazione broadcast; IP di destinazione `192.168.10.130`.

<a id="v-l37-12"></a>
### V-L37-12 · risposta aperta

Perché su `R-CARROZZERIA` hai messo una sola route di default invece di una route per ogni rete dell'officina? In quale situazione futura questa scelta non basterebbe più?

---

<a id="l37_s"></a>
## 37.11 Soluzioni ragionate

<a id="s-v-l37-01"></a>
### Soluzione V-L37-01

**Risposta corretta: D.**

- **A.** `ip default-gateway` vale sugli switch o sui router con l'instradamento spento: su un router che instrada non ha effetto.
- **B.** La maschera `255.255.255.255` indica un solo indirizzo, `0.0.0.0`: non è una default.
- **C.** Il comando IPv4 non accetta la notazione con la barra.
- **D.** Corretta: rete `0.0.0.0`, maschera `0.0.0.0`.

Rileggi [37.3](#l37_3).

<a id="s-v-l37-02"></a>
### Soluzione V-L37-02

**Risposta corretta: B.**

- **A.** I salti non compaiono in una route statica.
- **B.** Corretta: `[distanza amministrativa/metrica]`. Per una statica, 1 e 0.
- **C.** È l'ordine inverso.
- **D.** Non esistono questi campi nella riga.

Rileggi [37.3](#l37_3).

<a id="s-v-l37-03"></a>
### Soluzione V-L37-03

**Falso.** Per la stessa destinazione nella tabella entra solo la route con la distanza più bassa. La floating resta **solo nella configurazione** (la vedi con `show running-config`) ed entra nella tabella quando la principale esce. Rileggi [37.7](#l37_7).

<a id="s-v-l37-04"></a>
### Soluzione V-L37-04

Restano senza Internet la **carrozzeria** (`192.168.10.128/27`) e la rete di **gestione** (`192.168.10.224/28`): nessuna delle quattro route nuove le contiene. Le reti voce e telecamere invece funzionano ancora, perché la route `192.168.11.0/24` è rimasta. Le richieste della carrozzeria e della gestione escono (R1 e R-CARROZZERIA hanno le default), ma le risposte arrivano alla scatoletta, che non ha più una riga che contenga quegli indirizzi e le rimanda verso Internet. È la route di ritorno dimenticata. Una sola `/24` era più semplice **e** più completa. Rileggi [37.4](#l37_4).

<a id="s-v-l37-05"></a>
### Soluzione V-L37-05

`ip route 192.168.10.170 255.255.255.255 192.168.10.241`. **Non serve:** la default di R-CARROZZERIA porta già a R1 tutto ciò che non è in carrozzeria, server compreso. Una route host ha senso quando quel singolo indirizzo deve seguire una strada **diversa** dalle altre, come la cassa della pasticceria. Rileggi [37.7](#l37_7).

<a id="s-v-l37-06"></a>
### Soluzione V-L37-06

La maschera è sbagliata: `255.255.255.240` è una `/28`, che va da `.128` a `.143`. Il PC di Luca, `.130`, ci sta; la stampante `.150` no, e per lei R1 usa la default verso la scatoletta. Riga corretta, dopo aver tolto quella sbagliata con `no ip route 192.168.10.128 255.255.255.240 192.168.10.242`:

```
ip route 192.168.10.128 255.255.255.224 192.168.10.242
```

Rileggi Q-L37-01 in [37.2](#l37_2).

<a id="s-v-l37-07"></a>
### Soluzione V-L37-07

**Ordine corretto: C, A, D, B.** Prima la destinazione (prefisso più lungo), poi la ricerca ricorsiva del next hop, poi il MAC del next hop, infine il frame. Rileggi [37.6](#l37_6).

<a id="s-v-l37-08"></a>
### Soluzione V-L37-08

**Risposta corretta: C.**

- **A.** Le statiche vincono solo perché la loro distanza predefinita (1) è bassa; qui è stata alzata a 130.
- **B.** Con distanze diverse non c'è divisione: entra solo la migliore.
- **C.** Corretta: vince la distanza più bassa, OSPF 110. La statica è una floating che aspetta che OSPF perda la rete.
- **D.** È la regola rovesciata: conta la distanza più **bassa**.

Rileggi [34.5 in L34](L34_router_decide.md#l34_5).

<a id="s-v-l37-09"></a>
### Soluzione V-L37-09

Restano liberi da **`.248` a `.255`**: 8 indirizzi, cioè la rete **`192.168.10.248/29`**. Il `/30` di transito ha preso `.244`–`.247`, 4 dei 12 indirizzi liberi di L17; gli altri 8 formano la `/29`. Rileggi [17.4 in L17](L17_subnetting_3.md#l17_4).

<a id="s-v-l37-10"></a>
### Soluzione V-L37-10

**Risposta corretta: D.**

- **A.** Possibile, ma non certo: potrebbe essere acceso e senza la strada per rispondere.
- **B.** Se il problema fosse solo la destinazione, risponderebbero almeno i router intermedi.
- **C.** Senza una riga adatta, il primo router di norma manderebbe un Destination Unreachable, e `tracert` lo mostrerebbe al posto degli asterischi.
- **D.** Corretta: traceroute vede solo le risposte; non distingue l'andata dal ritorno.

Rileggi [21.4 in L21](L21_icmp_ping_traceroute.md#l21_4) e ES-L37-01.

<a id="s-v-l37-11"></a>
### Soluzione V-L37-11

**Risposta corretta: C.**

- **A.** Il PC di Luca non è sul collegamento `.240/30`: il frame va al router vicino.
- **B.** L'IP di destinazione qui non cambia (lo cambierebbe solo un NAT): resta quello del PC di Luca.
- **C.** Corretta: il MAC cambia a ogni salto (ora è quello del next hop), l'IP resta quello finale.
- **D.** Il broadcast si usa per la richiesta ARP, non per i dati.

Rileggi [20.5 in L20](L20_arp.md#l20_5).

<a id="s-v-l37-12"></a>
### Soluzione V-L37-12

La carrozzeria è una **rete terminale**: qualunque destinazione che non sia la sua LAN sta oltre il collegamento con l'officina. Una default dice proprio questo, in una riga, e non va cambiata quando l'officina aggiunge reti. Non basterebbe più se la carrozzeria avesse **una seconda uscita**: per esempio un collegamento di riserva o una propria linea Internet. Allora servirebbe decidere quali reti vanno da quale parte (route di rete, floating) o passare a un protocollo dinamico come OSPF (L39). Rileggi [37.5](#l37_5).

---

<a id="l37_k"></a>
## 37.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L37-01 | Sintassi della route statica IPv4? | `ip route <rete> <maschera> {next hop \| interfaccia \| interfaccia next hop} [distanza]` |
| K-L37-02 | Route di default IPv4? | `ip route 0.0.0.0 0.0.0.0 <next hop>`; in tabella `S*` e `Gateway of last resort` |
| K-L37-03 | Route host IPv4? | Maschera `255.255.255.255` (`/32`): un solo indirizzo |
| K-L37-04 | Che cos'è una route floating? | Una statica con distanza più alta della principale: entra in tabella solo se la principale esce |
| K-L37-05 | Distanza predefinita di una statica? E di OSPF? | 1; 110 |
| K-L37-06 | Cosa vuol dire `[1/0]`? | Distanza amministrativa 1, metrica 0 |
| K-L37-07 | Che cos'è la ricerca ricorsiva? | Cercare nella tabella anche il next hop, per trovare l'interfaccia di uscita |
| K-L37-08 | Perché evitare la sola interfaccia di uscita su Ethernet? | ARP per ogni destinazione, dipendenza dal proxy ARP |
| K-L37-09 | Quando una statica esce dalla tabella? | Se l'interfaccia indicata si spegne o nessuna riga porta più al next hop; non per guasti oltre il vicino |
| K-L37-10 | Ping da R1 riesce, dal PC no: primo sospetto? | Manca la route di ritorno verso la rete del PC su un altro router |

---

<a id="l37_f"></a>
## Fonti della lezione

- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x* (capitolo sulle route statiche IPv4: next hop, interfaccia di uscita, floating) e *Cisco IOS IP Routing: Protocol-Independent Command Reference* (`ip route`, `show ip route`).
- Cisco, documento tecnico 118263, *Configure a Next Hop IP Address for Static Routes* (route che resta in tabella per ricorsione, forma con interfaccia e next hop), consultato il 20/12/2026.
- Cisco, documento tecnico *Understand Administrative Distance* (documento 15986) (valori predefiniti: connessa 0, statica 1, OSPF 110).
- F. Baker (a cura di), *Requirements for IP Version 4 Routers*, RFC 1812, 1995 (inoltro, scelta della route, messaggi ICMP generati dai router).
- J. Postel, *Internet Control Message Protocol*, RFC 792, 1981 (Destination Unreachable, Time Exceeded).
- Cisco Networking Academy, attività *Packet Tracer* 6.2.2.4 *Configuring IPv4 Static and Default Routes* (la forma con interfaccia e next hop non è disponibile nel simulatore) e 6.4.3.4 *Configuring a Floating Static Route* (subentro della riserva), copie dell'Università tecnica di Sofia: <https://cisco.tu-sofia.bg/wp-content/uploads/courses/CCNA2/course/files/6.2.2.4%20Packet%20Tracer%20-%20Configuring%20IPv4%20Static%20and%20Default%20Routes%20Instructions.pdf>, <https://cisco.tu-sofia.bg/wp-content/uploads/courses/CCNA2/course/files/6.4.3.4%20Packet%20Tracer%20-%20Configuring%20a%20Floating%20Static%20Route%20Instructions.pdf>. Cisco Packet Tracer, guida in linea, domande frequenti: <https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm>.
- Cisco Networking Academy, guida in linea di Packet Tracer, elenco dei comandi del 4331 (`show ip route static`, `ip proxy-arp`; per `ping` non elenca la forma con `source`): <https://tutorials.ptnetacad.net/help/default/commandReference/4331_universal_security_16.6.4.html>. Le domande frequenti dicono che nel ping esteso l'origine è un indirizzo IP dell'apparato.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 3.2.a–d.

La Pasticceria Bianchi, il negozio di biciclette e l'agenzia immobiliare Neri sono casi **inventati**. I tempi negli output sono d'esempio. Il testo esatto dei messaggi di IOS e di Windows può variare leggermente fra versioni.

---

[← Lezione 36 · Routing fra VLAN](L36_inter_vlan.md) · [Indice](../README.md#indice) · [Lezione 38 · Route statiche IPv6 →](L38_statiche_ipv6.md)
