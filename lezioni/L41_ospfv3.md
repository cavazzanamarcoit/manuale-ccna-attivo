<a id="l41"></a>
# Lezione 41 · OSPFv3 per IPv6

*Parte V · Trovare la strada*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza. La pausa naturale è dopo il paragrafo 41.4. |
| **Ti serve** | Quaderno e Packet Tracer con il file salvato in L40, `L40_ospf_punto_punto.pkt`. |
| **Prima di questa lezione** | [L38 Route statiche IPv6](L38_statiche_ipv6.md#l38) (next hop link-local, `ipv6 unicast-routing`) e [L40 OSPFv2: punto-punto e broadcast](L40_ospf_reti.md#l40) (stati, DR e BDR, requisiti). |
| **Esame CCNA v2.0** | 3.3: le stesse abilità di L39 e L40 (adiacenze, punto-punto, broadcast, router ID), applicate a OSPFv3 in area singola. |

**Alla fine di questa lezione saprai:**

1. dire che cosa **resta uguale** e che cosa **cambia** fra OSPFv2 e OSPFv3;
2. spiegare perché i vicini OSPFv3 si parlano con gli indirizzi **link-local**, e che cosa ne segue nella tabella di routing;
3. configurare OSPFv3 in area 0 con `ipv6 router ospf` e `ipv6 ospf 1 area 0`;
4. prevedere quando il **router ID** va scritto a mano per forza;
5. verificare e diagnosticare con `show ipv6 ospf neighbor`, `show ipv6 route ospf` e `show ipv6 ospf interface brief`.

---

<a id="l41_1"></a>
## 41.1 Il problema di oggi: e per IPv6?

Da qualche giorno officina e carrozzeria si scambiano le route con OSPF. Il tecnico, però, apre la configurazione di R1 e indica una riga che conosci bene, perché l'hai scritta tu in L38:

```
ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2
```

«Per IPv4 i router si arrangiano da soli. Per IPv6 siamo ancora ai cartelli piantati a mano», dice. «Il giorno della terza sede, le statiche IPv6 le riscriviamo tutte?»

Marta, che passa di lì con un caffè, ha una domanda più diretta:

> «Ma OSPF non l'avete già acceso? Non può portare in giro anche quegli altri indirizzi, quelli lunghi?»

La domanda è buona. L'OSPF che hai configurato in L39 è la **versione 2**, e i suoi messaggi hanno spazio solo per indirizzi IPv4. Per IPv6 esiste la **versione 3**, **OSPFv3**: stessa logica, messaggi riscritti. La buona notizia è che quasi tutto quello che sai vale ancora. Oggi impari le poche cose che cambiano.

<a id="l41_p"></a>
### Prova a indovinare

<a id="p-l41-01"></a>
**Prova a indovinare · P-L41-01** · *previsione*

Due router OSPFv3 si mandano gli Hello sul collegamento che li unisce. Quale indirizzo usano come **origine** di quei pacchetti?

- **A.** Il loro indirizzo IPv6 globale sul collegamento.
- **B.** Il loro indirizzo **link-local** sul collegamento.
- **C.** Il loro indirizzo IPv4, perché OSPF nasce per IPv4.
- **D.** Il router ID, per esempio `1.1.1.1`.

<a id="p-l41-02"></a>
**Prova a indovinare · P-L41-02** · *previsione*

Un router ha **solo** indirizzi IPv6, nessun IPv4 su nessuna interfaccia. Accendi OSPFv3 senza scrivere `router-id`. Che cosa succede?

- **A.** Il router ID diventa l'indirizzo IPv6 più alto.
- **B.** Il router ID si ricava dall'indirizzo MAC.
- **C.** OSPFv3 non riesce a scegliere un router ID e non lavora finché non lo scrivi tu.
- **D.** OSPFv3 non ha bisogno di un router ID.

Le risposte arriveranno nei paragrafi 41.3 e 41.5.

<a id="l41_r"></a>
### Cosa ti serve già sapere

<a id="r-l41-01"></a>
**Controllo lampo · R-L41-01**

Nella tabella IPv6 di un router, perché una route con next hop `fe80::1` deve riportare anche l'interfaccia?

<details>
<summary>Riscontro</summary>

Perché un link-local vale **solo sul suo collegamento**: lo stesso `fe80::1` può esistere su più interfacce del router. Senza l'interfaccia il next hop è ambiguo. Rileggi [38.4 in L38](L38_statiche_ipv6.md#l38_4).

</details>

<a id="r-l41-02"></a>
**Controllo lampo · R-L41-02**

Quali parametri devono coincidere perché due router OSPFv2 diventino adiacenti? Citane almeno quattro.

<details>
<summary>Riscontro</summary>

Area, subnet (e maschera sui segmenti broadcast), Hello e dead interval, autenticazione, MTU. I router ID, invece, devono essere **diversi**. Rileggi [40.6 in L40](L40_ospf_reti.md#l40_6).

</details>

<a id="r-l41-03"></a>
**Controllo lampo · R-L41-03**

Quale comando globale serve perché un router Cisco inoltri i pacchetti IPv6?

<details>
<summary>Riscontro</summary>

`ipv6 unicast-routing`. Senza, il router ha i suoi indirizzi IPv6 ma non fa da router. Rileggi [38.2 in L38](L38_statiche_ipv6.md#l38_2).

</details>

---

<a id="l41_2"></a>
## 41.2 Che cosa resta uguale

Quasi tutto. Se chiudi gli occhi e ripensi a L39 e L40, ritrovi in OSPFv3:

- i router che si presentano con gli **Hello**, ogni **10** secondi, con un dead interval di **40**;
- gli stessi **stati**, da Down a Full, e gli stessi cinque tipi di pacchetto;
- un **LSDB** identico in tutta l'area, e l'algoritmo **SPF** che ci calcola sopra i percorsi;
- il **costo** = riferimento ÷ banda, con lo stesso riferimento predefinito di 100 Mbit/s e gli stessi difetti;
- i tipi di rete **broadcast** (con DR e BDR, stesse regole di elezione) e **punto-punto**;
- le **aree**, con l'area 0 come dorsale;
- la distanza amministrativa **110**;
- il trasporto diretto dentro IP, con il numero di protocollo **89** (in IPv6 si legge nel campo *Next Header*).

Chi sa diagnosticare un'adiacenza OSPFv2 sa già diagnosticare, per nove decimi, un'adiacenza OSPFv3.

---

<a id="l41_3"></a>
## 41.3 Che cosa cambia

### I vicini si parlano con i link-local

Ecco la risposta a **P-L41-01**: è la **B**. Gli Hello partono dall'indirizzo **link-local** dell'interfaccia e vanno al multicast **`ff02::5`**, «tutti i router OSPF» del collegamento. (DR e BDR ascoltano anche `ff02::6`, proprio come `224.0.0.6` in IPv4.)

Ha senso: gli Hello non escono mai dal collegamento, e il link-local è l'indirizzo che **ogni** interfaccia IPv6 possiede di sicuro. L'indirizzo globale (**A**) può anche non esserci: ricordi il transito verso la scatoletta, in L38, dove R1 ha soltanto `fe80::2`? L'IPv4 (**C**) non c'entra: i messaggi di OSPFv3 viaggiano in pacchetti IPv6. E il router ID (**D**) è un nome scritto **dentro** il messaggio, non un indirizzo da cui spedire.

Ne seguono due cose importanti.

1. **I next hop sono link-local.** Le route imparate da OSPFv3 hanno come prossimo salto il `fe80::…` del vicino, sempre accompagnato dall'interfaccia.
2. **I vicini non devono avere lo stesso prefisso.** In OSPFv2 due interfacce in subnet diverse non diventano vicine. In OSPFv3 quel controllo non esiste: due router con prefissi globali diversi sullo stesso collegamento, o addirittura senza prefissi, diventano adiacenti lo stesso.

### Si accende solo sull'interfaccia

In OSPFv2 avevi due modi: il comando `network` con la wildcard, oppure `ip ospf 1 area 0` sull'interfaccia. In OSPFv3 **il comando `network` non c'è**: si va sull'interfaccia e si scrive `ipv6 ospf 1 area 0`. Niente wildcard, un errore in meno.

### Il router ID resta a 32 bit

È il dettaglio che sorprende: anche in un mondo tutto IPv6, il router ID di OSPFv3 è un numero a **32 bit** scritto come `1.1.1.1`. In 41.5 vedrai la conseguenza.

### Gli LSA cambiano forma

In OSPFv2 gli LSA di tipo 1 e 2 contengono, insieme, la forma della rete («sono collegato a questi router») e gli indirizzi. OSPFv3 separa le due cose: gli LSA di tipo 1 e 2 descrivono **solo la forma**, e i prefissi IPv6 viaggiano in un LSA a parte, l'*Intra-Area Prefix LSA* (tipo 9). Un altro LSA nuovo, il *Link LSA* (tipo 8), comunica ai vicini il link-local e i prefissi del collegamento, e non esce dal collegamento. All'esame basta l'idea: la mappa da una parte, gli indirizzi dall'altra.

<a id="t-l41-01"></a>
**Tabella 41.1 · T-L41-01** · OSPFv2 e OSPFv3 a confronto

| | OSPFv2 | OSPFv3 |
| --- | --- | --- |
| Porta le route di | IPv4 | IPv6 |
| Standard | RFC 2328 | RFC 5340 |
| Origine dei messaggi | indirizzo IPv4 dell'interfaccia | **link-local** dell'interfaccia |
| «Tutti i router OSPF» | `224.0.0.5` | `ff02::5` |
| «DR e BDR» | `224.0.0.6` | `ff02::6` |
| Creare il processo | `router ospf 1` | `ipv6 router ospf 1` |
| Accenderlo sulle interfacce | `network …` oppure `ip ospf 1 area 0` | **solo** `ipv6 ospf 1 area 0` |
| Stessa subnet fra i vicini | obbligatoria | non richiesta |
| Router ID | 32 bit | 32 bit; **a mano** se non c'è nessun IPv4 |
| Next hop nelle route | IPv4 del vicino | **link-local** del vicino, con l'interfaccia |
| Autenticazione | nel protocollo (password o hash) | affidata a IPsec, o a un'estensione più recente |
| Hello e dead, costo, SPF, DR e BDR, stati, AD 110 | come in L39 e L40 | **identici** |

<a id="f-l41-01"></a>
**Figura 41.1**

![Fra due router passano due conversazioni separate: OSPFv2, con indirizzi IPv4 e multicast 224.0.0.5, e OSPFv3, con indirizzi link-local e multicast ff02::5. Ognuna riempie il proprio database; se una si ferma, l'altra continua.](../figure/L41/F-L41-01.svg)

Lo stesso collegamento, due conversazioni: gli Hello di OSPFv2 partono dagli indirizzi IPv4 verso 224.0.0.5, quelli di OSPFv3 dai link-local verso ff02::5. I due protocolli non si scambiano nulla.

### Due processi, fianco a fianco

OSPFv2 e OSPFv3 sullo stesso router sono **due protocolli separati**: due processi, due tabelle dei vicini, due database, due calcoli. Non si aiutano e non si disturbano. Se l'adiacenza IPv4 cade per un errore nella configurazione di OSPFv2, quella IPv6 resta in piedi, e viceversa. Anche il riferimento del costo e le interfacce passive vanno impostati **due volte**.

> **Sotto il cofano · `router ospfv3`.** Su IOS XE esiste anche una forma più nuova, `router ospfv3 1`, che con le *address family* può portare le route di IPv4 e di IPv6 sotto la stessa configurazione; sull'interfaccia si scrive `ospfv3 1 ipv6 area 0` e si verifica con `show ospfv3 neighbor`. Qui usiamo la forma classica, `ipv6 router ospf`, che è quella di Packet Tracer. Se incontri l'altra in una configurazione vera, il ragionamento è lo stesso.

<a id="q-l41-01"></a>
**Ferma e prova · Q-L41-01** · *scelta multipla (più risposte giuste)*

Quali affermazioni su OSPFv3 sono vere? Seleziona tutte le risposte corrette.

- **A.** Gli Hello vanno a `ff02::5`.
- **B.** Si attiva con il comando `network` e un prefisso IPv6.
- **C.** Il router ID è un numero a 32 bit.
- **D.** Due vicini devono avere un indirizzo globale nello stesso prefisso.
- **E.** Su un segmento broadcast si eleggono un DR e un BDR.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta: è il corrispondente di `224.0.0.5`.
- **B.** In OSPFv3 `network` non esiste: si configura l'interfaccia.
- **C.** Corretta, anche se le reti sono IPv6.
- **D.** Bastano i link-local; i prefissi globali possono essere diversi o mancare.
- **E.** Corretta: stesse regole di L40.

</details>

---

<a id="l41_4"></a>
## 41.4 OSPFv3 in officina

Il lavoro è breve: il router inoltra già IPv6 (`ipv6 unicast-routing` è acceso su entrambi da prima, L38) e gli indirizzi ci sono. Ricorda la mappa del collegamento: R1 ha `2001:db8:4f2a:10f0::1` e `fe80::1`, R-CARROZZERIA `…10f0::2` e `fe80::2`.

**Su R1**, prima il processo, poi le interfacce:

```
R1-OFFICINA(config)# ipv6 router ospf 1
R1-OFFICINA(config-rtr)# router-id 1.1.1.1
R1-OFFICINA(config-rtr)# passive-interface default
R1-OFFICINA(config-rtr)# no passive-interface GigabitEthernet0/0/2
R1-OFFICINA(config-rtr)# default-information originate
R1-OFFICINA(config-rtr)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/2
R1-OFFICINA(config-if)# ipv6 ospf 1 area 0
R1-OFFICINA(config-if)# ipv6 ospf network point-to-point
R1-OFFICINA(config-if)# interface GigabitEthernet0/0/1.10
R1-OFFICINA(config-subif)# ipv6 ospf 1 area 0
```

Nota il prompt del processo, `(config-rtr)#`, diverso dal `(config-router)#` di OSPFv2. L'ultima riga va ripetuta sulle altre sottointerfacce con un indirizzo IPv6: `.20`, `.30`, `.40`, `.50` e `.99`. La VLAN 60 delle telecamere non ha IPv6, quindi niente. E il transito G0/0/0? Non lo metti in OSPFv3: la scatoletta non lo parla, e lì non c'è nessun prefisso globale da annunciare.

I comandi `passive-interface`, `default-information originate` e il tipo punto-punto fanno esattamente quello che facevano in L39 e L40. La default da annunciare c'è: è la statica `::/0` verso la scatoletta che hai scritto in L38.

Il process ID `1` è lo stesso numero di OSPFv2 solo per comodità di lettura: sono due processi diversi, e potevi usare un altro numero. Lo stesso vale per il router ID: riusare `1.1.1.1` non crea conflitti, e chi legge gli output riconosce subito il router.

**Su R-CARROZZERIA:**

```
R-CARROZZERIA(config)# ipv6 router ospf 1
R-CARROZZERIA(config-rtr)# router-id 2.2.2.2
R-CARROZZERIA(config-rtr)# passive-interface GigabitEthernet0/0/1
R-CARROZZERIA(config-rtr)# exit
R-CARROZZERIA(config)# interface GigabitEthernet0/0/0
R-CARROZZERIA(config-if)# ipv6 ospf 1 area 0
R-CARROZZERIA(config-if)# ipv6 ospf network point-to-point
R-CARROZZERIA(config-if)# interface GigabitEthernet0/0/1
R-CARROZZERIA(config-if)# ipv6 ospf 1 area 0
```

Dopo pochi secondi il log annuncia l'adiacenza. Il nome del protocollo, questa volta, è `OSPFv3`:

```
%OSPFv3-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/0/0 from LOADING to FULL, Loading Done
```

Non caschi più nel tranello di L39: finché le statiche sono al loro posto, le route OSPF per le stesse destinazioni restano fuori dalla tabella (AD 1 contro 110). Le togli, **dopo** aver visto l'adiacenza FULL:

```
R1-OFFICINA(config)# no ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2
R-CARROZZERIA(config)# no ipv6 route ::/0 2001:db8:4f2a:10f0::1
```

La default di R1 verso la scatoletta, invece, **resta**.

### Verificare

```
R1-OFFICINA# show ipv6 ospf neighbor

            OSPFv3 Router with ID (1.1.1.1) (Process ID 1)

Neighbor ID     Pri   State           Dead Time   Interface ID    Interface
2.2.2.2           0   FULL/  -        00:00:36    5               GigabitEthernet0/0/2
```

Confrontalo con l'output di L40: manca la colonna *Address*, al suo posto c'è **Interface ID**, un numero con cui il vicino identifica la propria interfaccia (cambia da un apparato all'altro, non ti serve quasi mai). Per vedere l'indirizzo del vicino si chiede il dettaglio:

```
R1-OFFICINA# show ipv6 ospf neighbor detail
…
 Neighbor 2.2.2.2
    In the area 0 via interface GigabitEthernet0/0/2
    Neighbor: interface-id 5, link-local address FE80::2
    Neighbor priority is 0, State is FULL, 6 state changes
    …
```

Eccolo, il link-local di R-CARROZZERIA. E dall'altra parte, le route:

```
R-CARROZZERIA# show ipv6 route ospf
IPv6 Routing Table - default - 12 entries
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
       …
       O - OSPF Intra, OI - OSPF Inter, OE1 - OSPF ext 1, OE2 - OSPF ext 2
       …
OE2 ::/0 [110/1], tag 1
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1010::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1020::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1030::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1040::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1050::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
O   2001:DB8:4F2A:1070::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
```

Sei reti, una per VLAN con IPv6, tutte a costo 2 (uscita di R-CARROZZERIA più interfaccia di R1), più la default **`OE2`**: è la `O*E2` di L39, scritta alla maniera di IPv6, senza asterisco (il `tag 1` è un'etichetta che accompagna le route esterne: puoi ignorarlo). Tutte hanno lo stesso next hop: `FE80::1`, il link-local di R1 **su quel collegamento**. Le 12 voci del titolo contano l'intera tabella: queste sette, le due `C` e le due `L` delle interfacce e `FF00::/8`.

Il tecnico controlla, salva le configurazioni e scrive sul quaderno della rete: «OSPFv3 area 0, stessi router ID di OSPFv2; statiche IPv6 fra le sedi tolte». E Marta ha la sua risposta: OSPF può portare anche gli indirizzi lunghi, ma ci voleva la versione giusta.

<a id="q-l41-02"></a>
**Ferma e prova · Q-L41-02** · *lettura di un output*

Su R-CARROZZERIA leggi:

```
O   2001:DB8:4F2A:1010::/64 [110/2]
     via FE80::1, GigabitEthernet0/0/0
```

Chi è `FE80::1`?

- **A.** R-CARROZZERIA stesso, che sulla sua LAN ha proprio `fe80::1`.
- **B.** Il DR del segmento, scelto con un indirizzo riservato.
- **C.** La scatoletta del provider, l'uscita verso Internet.
- **D.** R1-OFFICINA, sul collegamento fra le due sedi.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** È vero che R-CARROZZERIA ha `fe80::1`, ma su G0/0/1. Qui l'interfaccia è G0/0/0.
- **B.** Su un punto-punto non c'è DR, e nessun indirizzo è riservato al DR.
- **C.** Anche la scatoletta ha `fe80::1`, ma sul transito con R1: R-CARROZZERIA non la vede.
- **D.** Giusto: l'interfaccia G0/0/0 dice di quale collegamento si parla, e lì `fe80::1` è R1.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: perché i vicini OSPFv3 non hanno bisogno di un prefisso in comune? Quale comando di OSPFv2 in OSPFv3 non esiste?

---

<a id="l41_5"></a>
## 41.5 Il router ID, quando non c'è IPv4

OSPFv3 sceglie il router ID con lo **stesso ordine** di OSPFv2 (L39): il comando `router-id`; poi la loopback attiva con l'indirizzo **IPv4** più alto; poi l'interfaccia attiva con l'indirizzo **IPv4** più alto. Hai letto bene: cerca indirizzi **IPv4**, perché gli servono 32 bit.

Ecco la risposta a **P-L41-02**: è la **C**. Su un router senza nessun indirizzo IPv4 la ricerca non trova niente, e il router lo dice con un messaggio di questo tipo:

```
R-NUOVO(config)# ipv6 router ospf 1
%OSPFv3-4-NORTRID: Process OSPFv3-1-IPv6 could not pick a router-id, please configure manually
```

Le parole cambiano con la versione: il senso è sempre «non ho un router ID, scrivilo tu».

Il processo esiste nella configurazione, ma non manda Hello e non forma vicini finché non scrivi `router-id`. Un indirizzo IPv6 (**A**) ha 128 bit e non può stare in un numero da 32; il MAC (**B**) ne ha 48 e serve semmai per l'identificativo di interfaccia (L19); e un router ID serve eccome (**D**): è il nome con cui ogni router firma i suoi LSA.

Nella nostra rete R1 e R-CARROZZERIA hanno anche IPv4, quindi il router ID si sarebbe scelto da solo. Ma scriverlo sempre è la buona abitudine: il nome è leggibile, non cambia quando cambiano gli indirizzi, e la configurazione funziona anche il giorno in cui IPv4 non ci sarà più.

Se cambi il router ID di un processo già attivo, vale quello che sai: serve un riavvio, qui con `clear ipv6 ospf process`.

> **Errore tipico · `ip` e `ipv6`.** I due processi sono separati anche nei comandi. `clear ip ospf process` riavvia solo OSPFv2, `show ip ospf neighbor` mostra solo i vicini OSPFv2. Se cerchi un vicino IPv6 nell'output sbagliato, concluderai che non c'è. Nel dubbio, guarda la parola dopo `show`.

<a id="q-l41-03"></a>
**Ferma e prova · Q-L41-03** · *scelta singola*

Un router ha una loopback attiva con il solo indirizzo `2001:db8::9/128` e un'interfaccia attiva con `192.0.2.14/24` e `2001:db8:0:a::1/64`. Nessun `router-id`. Quale router ID usa OSPFv3?

- **A.** Nessuno: con IPv6 va sempre scritto a mano.
- **B.** `2001:db8::9`
- **C.** `192.0.2.14`
- **D.** `0.0.0.9`

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** È obbligatorio solo se non c'è **nessun** indirizzo IPv4 attivo. Qui ce n'è uno.
- **B.** È la loopback, ma ha solo IPv6: un router ID ha 32 bit, non 128.
- **C.** Giusto: nessuna loopback ha un IPv4, quindi si passa alle altre interfacce attive.
- **D.** IOS non costruisce il router ID a partire da un indirizzo IPv6.

</details>

---

<a id="l41_6"></a>
## 41.6 Costi separati, strade diverse

Il fatto che i due processi siano indipendenti ha un effetto curioso, che nel laboratorio vedrai con i tuoi occhi.

<a id="es-l41-01"></a>
**Esempio svolto · ES-L41-01** · la stessa destinazione, due strade

Nel triangolo di L39 il collegamento R1–R3 è dichiarato a 100 Mbit/s (`bandwidth 100000`) e in **OSPFv2** hai messo `auto-cost reference-bandwidth 10000` su tutti i router. Ora accendi OSPFv3 senza toccare il suo riferimento. Da R1, che strada prende il traffico verso la LAN di R3?

| | Costo di R1 G0/0/0 (100 Mbit/s) | Costo delle gigabit | Strada diretta | Via carrozzeria | Vince |
| --- | --- | --- | --- | --- | --- |
| IPv4 (OSPFv2, riferimento 10 000) | 100 | 10 | 100 + 10 = 110 | 10 + 10 + 10 = 30 | la carrozzeria, costo **30** |
| IPv6 (OSPFv3, riferimento predefinito 100) | 1 | 1 | 1 + 1 = 2 | 1 + 1 + 1 = 3 | la strada diretta, costo **2** |

Stessi cavi, stessa destinazione, due strade diverse: IPv4 evita la linea lenta, IPv6 ci passa sopra. Nessuno dei due sbaglia: hanno metri diversi. La correzione è dare a OSPFv3 lo **stesso** riferimento, su tutti i router:

```
R1-OFFICINA(config)# ipv6 router ospf 1
R1-OFFICINA(config-rtr)# auto-cost reference-bandwidth 10000
```

Adesso anche IPv6 passa dalla carrozzeria, a costo 30.

**Il ragionamento in breve:** il valore `bandwidth` dell'interfaccia è uno solo e vale per tutti; il **riferimento** appartiene al processo e va impostato in ciascuno. Se devi cambiare il costo a mano su un'interfaccia, anche i comandi sono due: `ip ospf cost` e `ipv6 ospf cost`.

<a id="q-l41-04"></a>
**Ferma e prova · Q-L41-04** · *vero o falso, con motivazione*

«Ho impostato `auto-cost reference-bandwidth 10000` in `router ospf 1` su tutti i router: anche i costi di OSPFv3 sono a posto.»

<details>
<summary>Riscontro</summary>

**Falso.** Il riferimento vale solo per il processo in cui è scritto. OSPFv3 continua a usare 100 Mbit/s finché non lo cambi in `ipv6 router ospf 1`, su tutti i router.

</details>

<a id="cg-l41-01"></a>
**Caso guidato · CG-L41-01** · OSPFv3 su R3-LAB

`R3-LAB` ha G0/0/0 verso R1, G0/0/1 verso R-CARROZZERIA e G0/0/2 verso la sua LAN. Gli indirizzi IPv6 ci sono già. Completa la configurazione.

1. Accendere l'instradamento IPv6: `____________________`
2. Creare il processo: `______ router ospf 1`
3. Dargli il nome: `router-id ________`
4. Niente Hello sulla LAN: `____________________ GigabitEthernet0/0/2`
5. Su **quali** interfacce va scritto `ipv6 ospf 1 area 0`? ________
6. Se ti dimentichi il comando sulla G0/0/2, i vicini salgono lo stesso? E che cosa manca agli altri router?

<details>
<summary>Riscontro</summary>

1. `ipv6 unicast-routing`
2. `ipv6`
3. `3.3.3.3`
4. `passive-interface`
5. Su **tutte e tre**: anche sulla LAN, che è passiva ma va annunciata.
6. Sì, i vicini salgono: dipendono da G0/0/0 e G0/0/1. Ma il prefisso della LAN di R3 non entra in OSPFv3, e gli altri router **non lo conoscono**. È l'errore da «tutto FULL, ma il ping non va».

</details>

---

<a id="l41_7"></a>
## 41.7 Quando l'adiacenza non sale

Il metodo è quello di L40. Cambiano poche voci dell'elenco.

<a id="t-l41-02"></a>
**Tabella 41.2 · T-L41-02** · sintomi e cause in OSPFv3

| Sintomo | Dove guardare | Causa tipica |
| --- | --- | --- |
| Nessun vicino, messaggio che chiede di configurare il router ID (per esempio `NORTRID`) | il log, `show running-config` | router senza IPv4 e senza `router-id` |
| Nessun vicino, di solito nessun messaggio | `show ipv6 ospf interface` su **entrambi** i lati | manca `ipv6 ospf 1 area 0` sull'interfaccia, interfaccia passiva, timer diversi |
| Nessun vicino, spesso un messaggio nel log che parla di area sbagliata (*incorrect area*) | il log, `show ipv6 ospf interface brief` su **entrambi** i lati | area diversa ai due capi |
| Vicino fermo in EXSTART/EXCHANGE | `show ipv6 interface` | MTU IPv6 diverso |
| Vicino FULL, manca una rete | `show ipv6 ospf interface brief` sul router **che ha** la rete | OSPFv3 non attivo sulla LAN |
| Vicino FULL, la route in tabella è `S` e non `O` | `show ipv6 route` | una statica con AD 1 per lo stesso prefisso |
| `ipv6 router ospf 1` viene rifiutato | il messaggio di errore, `show running-config` | `ipv6 unicast-routing` spento: va acceso prima di OSPFv3 |
| Route a posto, ma gli host non comunicano | indirizzo e gateway degli host | host senza gateway, o con un prefisso sbagliato |

Una voce **sparisce** rispetto a L40: i prefissi diversi ai due capi. In OSPFv3 non impediscono l'adiacenza.

```
R1-OFFICINA# show ipv6 ospf interface brief
Interface    PID   Area            Intf ID    Cost  State Nbrs F/C
Gi0/0/2      1     0               7          1     P2P   1/1
Gi0/0/1.10   1     0               12         1     DR    0/0
…
```

Anche qui un numero, l'*Intf ID*, sostituisce l'indirizzo. Le colonne utili sono le altre: area, costo, stato, vicini.

<a id="q-l41-05"></a>
**Ferma e prova · Q-L41-05** · *scelta singola*

Due router OSPFv3 collegati direttamente hanno, per errore, `2001:db8:0:a::1/64` da una parte e `2001:db8:0:b::2/64` dall'altra. Link-local, area e timer sono a posto. Che cosa succede?

- **A.** L'adiacenza sale normalmente.
- **B.** I due router non si vedono, come in OSPFv2.
- **C.** I due router si fermano in EXSTART.
- **D.** I due router si fermano in 2-WAY.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: gli Hello usano i link-local, e OSPFv3 non confronta i prefissi globali.
- **B.** È ciò che succederebbe in OSPFv2 con due subnet diverse.
- **C.** EXSTART è il sintomo di un MTU diverso.
- **D.** In 2-WAY si fermano due DROTHER di un segmento broadcast; qui i router sono solo due e, con la priorità predefinita, uno è DR e l'altro BDR.

</details>

---

<a id="l41_8"></a>
## 41.8 Laboratorio: il triangolo in IPv6

Riparti da `L40_ospf_punto_punto.pkt`: il triangolo con OSPFv2 funzionante, il riferimento a 10 000 e la linea R1–R3 dichiarata a 100 Mbit/s. Ci aggiungi IPv6.

Le reti che nella storia non esistono, quelle di R3-LAB, usano prefissi **solo di laboratorio** che ricordano i loro gemelli IPv4: `10.0.13.0` diventa `2001:db8:0:13::`, `10.0.23.0` diventa `2001:db8:0:23::`, `172.16.3.0` diventa `2001:db8:0:3::`.

<a id="t-l41-03"></a>
**Tabella 41.3 · T-L41-03** · indirizzi IPv6 del laboratorio

| Router | Interfaccia | Globale | Link-local | Verso |
| --- | --- | --- | --- | --- |
| R1-OFFICINA | G0/0/0 | `2001:db8:0:13::1/64` | `fe80::1` | R3-LAB |
| R1-OFFICINA | G0/0/1 | `2001:db8:4f2a:1010::1/64` | `fe80::1` | PC-UFFICIO `2001:db8:4f2a:1010::20` |
| R1-OFFICINA | G0/0/2 | `2001:db8:4f2a:10f0::1/64` | `fe80::1` | R-CARROZZERIA |
| R-CARROZZERIA | G0/0/0 | `2001:db8:4f2a:10f0::2/64` | `fe80::2` | R1-OFFICINA |
| R-CARROZZERIA | G0/0/1 | `2001:db8:4f2a:1060::1/64` | `fe80::1` | PC-CARROZZERIA `2001:db8:4f2a:1060::20` |
| R-CARROZZERIA | G0/0/2 | `2001:db8:0:23::1/64` | `fe80::2` | R3-LAB |
| R3-LAB | G0/0/0 | `2001:db8:0:13::2/64` | `fe80::3` | R1-OFFICINA |
| R3-LAB | G0/0/1 | `2001:db8:0:23::2/64` | `fe80::3` | R-CARROZZERIA |
| R3-LAB | G0/0/2 | `2001:db8:0:3::1/64` | `fe80::1` | PC-LAB `2001:db8:0:3::10` |

Sui PC, il gateway IPv6 è `fe80::1`. Come in L39, nel laboratorio la scatoletta non c'è e la G0/0/0 di R1 va a R3-LAB: per questo lì R1 ha `fe80::1` e non l'`fe80::2` che usa in officina.

<a id="f-l41-02"></a>
**Figura 41.2**

![Triangolo di tre router in area 0 con indirizzi IPv6. Ogni collegamento ha un prefisso /64 e due indirizzi link-local diversi ai capi: fe80::1 per R1, fe80::2 per R-CARROZZERIA, fe80::3 per R3. Ogni LAN ha come gateway fe80::1.](../figure/L41/F-L41-02.svg)

Il triangolo di L39 con IPv6: sui collegamenti fra router contano i link-local, diversi ai due capi; sulle LAN il gateway è sempre fe80::1.

<a id="a-l41-01"></a>
**Attività · A-L41-01** · OSPFv3 sul triangolo, passo passo

1. **Indirizzi.** Su ogni router `ipv6 unicast-routing`, poi gli indirizzi della tabella 41.3: su ogni interfaccia una riga `ipv6 address <globale>/64` e una `ipv6 address <link-local> link-local`. Configura i tre PC. Controlla con `show ipv6 interface brief`.
2. **Il processo su R1:**
   ```
   ipv6 router ospf 1
    router-id 1.1.1.1
    passive-interface GigabitEthernet0/0/1
   ```
   Poi `ipv6 ospf 1 area 0` sulle tre interfacce. Lascia il tipo di rete predefinito.
3. **R-CARROZZERIA e R3-LAB.** Lo stesso, con router ID `2.2.2.2` e `3.3.3.3` e la loro LAN passiva (per R3 usa CG-L41-01).
4. **Vicini.** Su R1, `show ipv6 ospf neighbor` e `show ip ospf neighbor`: confronta i due output. Perché in uno vedi DR o BDR e nell'altro un trattino?
5. **Route.** Prima di guardare, prevedi il costo da R1 verso `2001:db8:0:3::/64` e il numero di next hop verso `2001:db8:0:23::/64`. Poi, su R1, `show ipv6 route ospf`.
6. **Due strade.** Da PC-UFFICIO, `tracert 172.16.3.10` e poi `tracert 2001:db8:0:3::10`. Passano dagli stessi router?
7. **Il metro giusto.** Su **tutti e tre** i router, in `ipv6 router ospf 1`, scrivi `auto-cost reference-bandwidth 10000`. Poi, come in L39, fissa i costi che nel simulatore possono non tornare: `ipv6 ospf cost 100` su G0/0/0 di R1 e di R3, `ipv6 ospf cost 10` sulla porta della LAN di ogni router. È un comando a parte: l'`ip ospf cost` di L39 vale solo per OSPFv2. Ripeti i punti 5 e 6.
8. **Indipendenza.** Su R1 G0/0/2, verso la carrozzeria, scrivi `ip ospf hello-interval 5`. Dopo un minuto, che cosa è successo al vicino 2.2.2.2 in OSPFv2? E in OSPFv3? Poi rimetti a posto con `no ip ospf hello-interval`.
9. Salva: `copy running-config startup-config` sui tre router, poi *Save As* con il nome `L41_ospfv3_fatto.pkt`.

<details>
<summary>Che cosa aspettarsi</summary>

1. Ogni interfaccia è `up/up` con due indirizzi: il `FE80::…` e il globale.
2. Nessun vicino: gli altri tacciono.
3. Le adiacenze salgono, a volte dopo una pausa: con il tipo broadcast può passare il *wait* di 40 secondi prima dell'elezione (L40).
4. In OSPFv2 i collegamenti sono punto-punto (li hai cambiati in L40): `FULL/  -`. In OSPFv3 il tipo è rimasto quello predefinito, broadcast: `FULL/DR` o `FULL/BDR`, secondo l'ordine di accensione. È la prova che `ip ospf network` non tocca OSPFv3: ci vorrebbe `ipv6 ospf network point-to-point`.
5. Con il riferimento predefinito tutti i costi valgono 1:
   ```
   O   2001:DB8:0:3::/64 [110/2]
        via FE80::3, GigabitEthernet0/0/0
   O   2001:DB8:0:23::/64 [110/2]
        via FE80::2, GigabitEthernet0/0/2
        via FE80::3, GigabitEthernet0/0/0
   O   2001:DB8:4F2A:1060::/64 [110/2]
        via FE80::2, GigabitEthernet0/0/2
   ```
   Due next hop verso `2001:db8:0:23::/64`: l'ECMP di L39, in IPv6.
6. No: IPv4 passa dalla carrozzeria (`192.168.10.161`, `192.168.10.242`, `10.0.23.2`, destinazione), IPv6 va diretto (`2001:db8:4f2a:1010::1`, `2001:db8:0:13::2`, destinazione). È ES-L41-01.
7. Ora `2001:DB8:0:3::/64` è `[110/30] via FE80::2, GigabitEthernet0/0/2`; `2001:DB8:0:23::/64` e `2001:DB8:4F2A:1060::/64` sono `[110/20]`, sempre via `FE80::2`. I due `tracert` passano dagli stessi router. Se invece i costi non cambiano dopo `ipv6 ospf cost`, controlla con `show ipv6 ospf interface` se il valore è stato preso. Se il comando c'è nella configurazione ma il costo resta quello vecchio, è il simulatore: la rete funziona lo stesso, e il conto (100 per la strada diretta, 10 + 10 passando dalla carrozzeria, più 10 della LAN) lo fai sul quaderno.
8. In OSPFv2 il vicino 2.2.2.2 cade, perché i timer non coincidono più; in OSPFv3 resta FULL. Due protocolli separati.

Se al punto 4 vedi DR e BDR anche in OSPFv2, il file di partenza non ha i collegamenti punto-punto di L40: non cambia nulla per il resto dell'attività. In Packet Tracer `show ipv6 protocols` può avere un formato diverso da quello di IOS: per i vicini e le route usa i comandi dei punti 4 e 5.

</details>

<a id="a-l41-02"></a>
**Attività · A-L41-02** · variante senza istruzioni: un collegamento senza indirizzi globali

Lavora su una copia di `L41_ospfv3_fatto.pkt`. Sul collegamento R-CARROZZERIA–R3 togli gli indirizzi IPv6 **globali** da entrambi i lati, lasciando i link-local. Prima di farlo, scrivi sul quaderno tre previsioni: l'adiacenza OSPFv3 resta? Da PC-UFFICIO si raggiunge ancora PC-LAB in IPv6? Quale rete sparisce dalla tabella di R1? Poi verifica.

<details>
<summary>Che cosa aspettarsi</summary>

Il comando è `no ipv6 address 2001:db8:0:23::1/64` su R-CARROZZERIA G0/0/2, e `no ipv6 address 2001:db8:0:23::2/64` su R3 G0/0/1. Togli **solo** la riga globale: `no ipv6 address` da solo cancellerebbe anche il link-local scritto a mano.

- L'adiacenza **resta** FULL: vive sui link-local.
- PC-LAB si raggiunge ancora, sempre via carrozzeria: i next hop erano `FE80::…` già prima.
- Da R1 sparisce solo `2001:db8:0:23::/64`, la rete che non esiste più.

In un `tracert` IPv6 il salto di R3 può ora mostrare un altro indirizzo globale di R3, o un asterisco: l'interfaccia da cui il pacchetto è entrato non ne ha più uno suo con cui rispondere. È il prezzo di questa scelta: meno indirizzi da gestire, diagnosi un po' più scomoda.

</details>

<a id="ct-l41-01"></a>
**Caso tuo · CT-L41-01** · la cantina passa a OSPFv3

Ricordi la **Cantina Moretti** di L38 (caso inventato)? `R-SEDE` e `R-CANTINA` sono uniti da una fibra (G0/0/0 su entrambi) e da un ponte radio di riserva (G0/0/1 su entrambi); le due LAN stanno sulle G0/0/2. I router hanno **solo IPv6**. Il tecnico della cantina ha sostituito le statiche con OSPFv3, ma non sale nessun vicino. Su R-SEDE tutto è corretto, con router ID `10.0.0.1` e area 0 ovunque. Su R-CANTINA trovi:

```
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 ipv6 address 2001:db8:c5:f1::2/64
 ipv6 address fe80::2 link-local
 ipv6 ospf 1 area 0
!
interface GigabitEthernet0/0/1
 ipv6 address 2001:db8:c5:f2::2/64
 ipv6 address fe80::2 link-local
 ipv6 ospf 1 area 1
!
interface GigabitEthernet0/0/2
 ipv6 address 2001:db8:c5:20::1/64
 ipv6 ospf 1 area 0
!
ipv6 router ospf 1
 passive-interface GigabitEthernet0/0/2
```

1. Trova i **due** errori. Quale dei due spiega che non salga **nessun** vicino?
2. Corretti gli errori, con i costi predefiniti (tutte porte gigabit) quali strade usa R-SEDE verso la LAN della cantina?
3. Il ponte radio deve essere **solo** la riserva. Che comando scrivi, e dove? Quanto costa allora la strada via fibra, e quanto quella via radio?

<details>
<summary>Soluzione</summary>

1. **Manca il `router-id`**: senza IPv4 il processo non può sceglierne uno e non lavora affatto. È questo a impedire **tutti** i vicini. Il secondo errore è l'**area 1** sulla G0/0/1: anche con il router ID a posto, sul ponte radio non si diventerebbe vicini. Correzione: `router-id 10.0.0.2` nel processo e `ipv6 ospf 1 area 0` sulla G0/0/1.
2. Fibra e ponte radio costano entrambi 1: verso `2001:db8:c5:20::/64` R-SEDE ha **due** strade a costo 1 + 1 = **2**, e divide il traffico (ECMP). OSPF non sa che il ponte radio è più lento: vede due porte gigabit.
3. `ipv6 ospf cost 100` sulla **G0/0/1 di entrambi** i router: il costo si guarda dal lato di uscita (L39), quindi va alzato in tutte e due le direzioni. Via fibra: 1 + 1 = **2**. Via radio: 100 + 1 = **101**. In tabella resta solo la fibra; se cade, il ponte radio subentra da solo, senza nessuna floating da scrivere.

</details>

---

<a id="l41_9"></a>
## 41.9 Spiegalo con parole tue

<a id="e-l41-01"></a>
**Spiegalo con parole tue · E-L41-01** · *risposta aperta*

Un compagno di studi ha capito bene OSPFv2 e ti chiede: «OSPFv3 lo devo studiare da capo?». Rispondigli in 6–8 righe: che cosa può riusare, e quali sono le tre differenze da ricordare.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che il funzionamento è lo **stesso**: Hello, stati, database, SPF, costi, DR e BDR;
- cita i **link-local** come origine dei messaggi e come next hop;
- cita la configurazione **solo sull'interfaccia**, senza `network`;
- cita il **router ID a 32 bit**, da scrivere a mano se non c'è IPv4;
- se possibile, ricorda che i due processi sono **separati**.

**Esempio:** «No, per nove decimi lo sai già: Hello ogni dieci secondi, stessi stati, stessa mappa, stesso calcolo dei costi, stessa elezione del DR. Ricorda tre cose. I router si parlano con gli indirizzi link-local, e quindi nella tabella vedrai next hop che cominciano per fe80, con accanto l'interfaccia. OSPFv3 si accende interfaccia per interfaccia: il comando network con la wildcard non c'è più. E il router ID è ancora un numero come 1.1.1.1: se il router non ha nessun indirizzo IPv4, lo devi scrivere tu, altrimenti il processo non lavora. E tieni a mente che OSPFv2 e OSPFv3 sono due processi distinti: quello che imposti in uno non vale per l'altro.»

</details>

---

<a id="l41_r2"></a>
## Riepilogo

- **OSPFv3** (RFC 5340) porta le route **IPv6** con la stessa logica di OSPFv2: Hello 10/40, stati, LSDB, SPF, costo, DR e BDR, aree, AD **110**, protocollo 89.
- I messaggi partono dal **link-local** e vanno a **`ff02::5`** (tutti) o **`ff02::6`** (DR e BDR). I **next hop** sono link-local con l'interfaccia; i vicini **non** hanno bisogno di un prefisso in comune.
- Configurazione: `ipv6 unicast-routing`; `ipv6 router ospf 1` con `router-id`; `ipv6 ospf 1 area 0` su **ogni** interfaccia da includere, LAN comprese. Il comando `network` **non esiste**.
- **Router ID** a **32 bit**, stesso ordine di scelta di OSPFv2. Senza nessun IPv4 attivo è **obbligatorio** scriverlo, altrimenti il processo non lavora e un messaggio nel log lo segnala.
- OSPFv2 e OSPFv3 sono **processi separati**: passive, tipo di rete, riferimento del costo, timer e `clear` vanno gestiti in ciascuno.
- Verifica: `show ipv6 ospf neighbor` (con `detail` per il link-local), `show ipv6 route ospf` (`O`, e `OE2` per la default), `show ipv6 ospf interface brief`.
- In officina: OSPFv3 in area 0 fra R1 e R-CARROZZERIA, punto-punto, default annunciata da R1; statiche IPv6 fra le sedi tolte.

---

<a id="l41_v"></a>
## 41.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L18, L19, L39 e L40. Annota la sicurezza, poi controlla nel paragrafo 41.11.

<a id="v-l41-01"></a>
### V-L41-01 · scelta singola

A quale indirizzo un router manda gli Hello OSPFv3?

- **A.** `224.0.0.5`
- **B.** `ff02::1`
- **C.** `ff02::2`
- **D.** `ff02::5`

<a id="v-l41-02"></a>
### V-L41-02 · scelta singola

Un router ha la LAN `2001:db8:0:3::/64` sulla G0/0/1. Come si include in OSPFv3, area 0, processo 1?

- **A.** In `ipv6 router ospf 1`, con `network 2001:db8:0:3::/64 area 0`.
- **B.** Su G0/0/1, con `ipv6 ospf 1 area 0`.
- **C.** Su G0/0/1, con `ip ospf 1 area 0`.
- **D.** Da sola: OSPFv3 include tutte le interfacce con IPv6.

<a id="v-l41-03"></a>
### V-L41-03 · abbinamento

Abbina ogni voce di OSPFv2 a quella corrispondente di OSPFv3.

| OSPFv2 | | OSPFv3 |
| --- | --- | --- |
| 1. `224.0.0.6` | | a. `show ipv6 route ospf` |
| 2. `router ospf 1` | | b. `OE2 ::/0` |
| 3. `O*E2 0.0.0.0/0` | | c. `ff02::6` |
| 4. `show ip route ospf` | | d. `clear ipv6 ospf process` |
| 5. `clear ip ospf process` | | e. `ipv6 router ospf 1` |

<a id="v-l41-04"></a>
### V-L41-04 · trova l'errore

Un router nuovo, solo IPv6, non forma vicini. La configurazione:

```
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 ipv6 address 2001:db8:0:40::2/64
 ipv6 ospf 1 area 0
!
ipv6 router ospf 1
```

Il vicino, dall'altra parte, è configurato bene. Che cosa manca, e quale messaggio ti aspetti nel log?

<a id="v-l41-05"></a>
### V-L41-05 · lettura di un output

```
R9# show ipv6 route ospf
…
O   2001:DB8:0:70::/64 [110/3]
     via FE80::5, GigabitEthernet0/0/1
     via FE80::5, GigabitEthernet0/0/2
```

Quante strade ha R9 verso `2001:db8:0:70::/64`? Il next hop `FE80::5` è per forza lo stesso router nei due casi?

<a id="v-l41-06"></a>
### V-L41-06 · scelta multipla (più risposte giuste)

Quali condizioni sono necessarie perché due router OSPFv3 collegati direttamente diventino adiacenti? Seleziona tutte le risposte corrette.

- **A.** La stessa area sull'interfaccia.
- **B.** Un indirizzo globale nello stesso `/64`.
- **C.** Gli stessi Hello e dead interval.
- **D.** Router ID diversi.
- **E.** Lo stesso process ID.

<a id="v-l41-07"></a>
### V-L41-07 · scenario

Sul triangolo, tutti i vicini OSPFv3 sono FULL, ma da R1 non si raggiunge la LAN di R3 (`2001:db8:0:3::/64`): la rete non compare in `show ipv6 route`. Le altre reti ci sono. Su quale router guardi, con quale comando, e che cosa ti aspetti di trovare?

<a id="v-l41-08"></a>
### V-L41-08 · vero o falso, con motivazione

«Se per errore cancello `router ospf 1` su R1, anche le route IPv6 imparate da R-CARROZZERIA spariscono.»

<a id="v-l41-09"></a>
### V-L41-09 · ripasso L18 · scelta singola

Quale di questi valori può comparire come next hop in una route imparata da OSPFv3?

- **A.** `fe80::2`
- **B.** `ff02::5`
- **C.** `::1`
- **D.** `2001:db8:0:13::/64`

<a id="v-l41-10"></a>
### V-L41-10 · ripasso L19 · calcolo

Su un'interfaccia nessuno ha scritto un link-local a mano: il router Cisco lo costruisce con l'EUI-64 modificato dal MAC `5c:71:0d:a4:0b:02`. Quale link-local vedrà il suo vicino OSPFv3?

<a id="v-l41-11"></a>
### V-L41-11 · ripasso L39 · calcolo

In OSPFv3, riferimento 10 000 su tutti i router. Da R-X a una LAN la strada attraversa, in uscita: una porta 10 Gigabit, una GigabitEthernet, una FastEthernet; la LAN finale è GigabitEthernet. Quanto costa in tutto?

<a id="v-l41-12"></a>
### V-L41-12 · ripasso L40 · scelta singola

Tre router OSPFv3 sullo stesso switch, accesi insieme. Priorità e router ID: RX 1 e `9.9.9.9`; RY 5 e `1.1.1.1`; RZ 5 e `2.2.2.2`. Chi è il DR?

- **A.** RX
- **B.** RY
- **C.** RZ
- **D.** Nessuno: in IPv6 il DR non esiste

---

<a id="l41_s"></a>
## 41.11 Soluzioni ragionate

<a id="s-v-l41-01"></a>
### Soluzione V-L41-01

**Risposta corretta: D.**

- **A.** È il gruppo di OSPFv2, in IPv4.
- **B.** `ff02::1` sono **tutti** i nodi del collegamento, PC compresi.
- **C.** `ff02::2` sono tutti i router, anche quelli senza OSPF: lo usano le Router Solicitation (L19).
- **D.** Corretta: tutti i router OSPF del collegamento.

Rileggi [41.3](#l41_3).

<a id="s-v-l41-02"></a>
### Soluzione V-L41-02

**Risposta corretta: B.**

- **A.** In OSPFv3 il comando `network` non c'è.
- **B.** Corretta: si va sull'interfaccia.
- **C.** `ip ospf` riguarda OSPFv2: annuncerebbe la rete IPv4 di quella interfaccia.
- **D.** Nessuna interfaccia entra in OSPFv3 senza il comando.

Rileggi [41.3](#l41_3).

<a id="s-v-l41-03"></a>
### Soluzione V-L41-03

**1–c, 2–e, 3–b, 4–a, 5–d.** Quasi sempre basta scambiare `ip` con `ipv6`; nella tabella la default perde l'asterisco. Rileggi la [tabella 41.1](#t-l41-01).

<a id="s-v-l41-04"></a>
### Soluzione V-L41-04

Manca **`router-id`**: il router non ha nessun indirizzo IPv4 da cui ricavarlo. Il processo non ottiene un router ID, e il log chiede di configurarlo. Si corregge con, per esempio, `router-id 4.4.4.4` in `ipv6 router ospf 1`. L'assenza di un link-local scritto a mano non è un errore: il router se lo crea da solo. Rileggi [41.5](#l41_5).

<a id="s-v-l41-05"></a>
### Soluzione V-L41-05

**Due** strade a costo uguale, 3: ECMP, una per G0/0/1 e una per G0/0/2. No, `FE80::5` **non** è per forza lo stesso router: un link-local vale solo sul suo collegamento, e due router diversi possono usare `fe80::5` su collegamenti diversi. Per saperlo si guarda `show ipv6 ospf neighbor`, che per ogni interfaccia riporta il router ID. Rileggi [41.4](#l41_4).

<a id="s-v-l41-06"></a>
### Soluzione V-L41-06

**Risposte corrette: A, C, D.**

- **A.** Corretta: l'area è scritta nei messaggi e deve essere la stessa.
- **B.** È un requisito di OSPFv2. In OSPFv3 bastano i link-local.
- **C.** Corretta: come in OSPFv2.
- **D.** Corretta: il router ID è il nome, e due router con lo stesso nome non possono diventare adiacenti.
- **E.** Il process ID è locale, come in OSPFv2.

Rileggi [41.3](#l41_3).

<a id="s-v-l41-07"></a>
### Soluzione V-L41-07

Su **R3-LAB**, il router che possiede la rete: `show ipv6 ospf interface brief`. Ci si aspetta di **non** trovare G0/0/2: manca `ipv6 ospf 1 area 0` sulla LAN. I vicini sono FULL perché dipendono dalle altre due interfacce. Se invece G0/0/2 c'è, si controlla che sia accesa e che abbia l'indirizzo giusto. L'interfaccia passiva non è un sospetto: passiva, ma annunciata. Rileggi [CG-L41-01](#cg-l41-01).

<a id="s-v-l41-08"></a>
### Soluzione V-L41-08

**Falso.** `router ospf 1` è il processo OSPFv2: spariscono le route **IPv4**. OSPFv3 è un processo separato, con vicini e database suoi, e continua a lavorare. Rileggi [41.3](#l41_3).

<a id="s-v-l41-09"></a>
### Soluzione V-L41-09

**Risposta corretta: A.**

- **A.** Corretta: un link-local, con la sua interfaccia.
- **B.** È un multicast: un gruppo di destinatari, mai un next hop.
- **C.** È il loopback: indica il dispositivo stesso.
- **D.** È un prefisso, cioè una rete, non l'indirizzo di un vicino.

Rileggi [18.5 in L18](L18_ipv6.md#l18_5).

<a id="s-v-l41-10"></a>
### Soluzione V-L41-10

1. Si divide il MAC a metà e si inserisce `ff:fe`: `5c:71:0d:ff:fe:a4:0b:02`.
2. Si inverte il settimo bit del primo byte: `5c` = `01011100` → `01011110` = `5e`.
3. Si raggruppa: `5e71:0dff:fea4:0b02`.

Link-local: **`fe80::5e71:dff:fea4:b02`**. Rileggi [19.3 in L19](L19_ipv6_prefissi.md#l19_3).

<a id="s-v-l41-11"></a>
### Soluzione V-L41-11

10 Gigabit: 10 000 ÷ 10 000 = 1. GigabitEthernet: 10. FastEthernet: 100. LAN finale GigabitEthernet: 10. Totale 1 + 10 + 100 + 10 = **121**. La formula è la stessa di OSPFv2. Rileggi [39.5 in L39](L39_ospf.md#l39_5).

<a id="s-v-l41-12"></a>
### Soluzione V-L41-12

**Risposta corretta: C.**

- **A.** Ha il router ID più alto, ma la priorità si guarda **prima**.
- **B.** Ha la stessa priorità di RZ, ma un router ID più basso: è il BDR.
- **C.** Corretta: priorità 5, e `2.2.2.2` batte `1.1.1.1`.
- **D.** OSPFv3 elegge DR e BDR come OSPFv2.

Rileggi [40.4 in L40](L40_ospf_reti.md#l40_4).

---

<a id="l41_k"></a>
## 41.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L41-01 | Da quale indirizzo partono gli Hello OSPFv3, e verso quale? | Dal link-local dell'interfaccia a `ff02::5` |
| K-L41-02 | Come si attiva OSPFv3 su un'interfaccia? | `ipv6 ospf 1 area 0` sull'interfaccia; `network` non esiste |
| K-L41-03 | Quanti bit ha il router ID di OSPFv3? | 32, scritto come un indirizzo IPv4 |
| K-L41-04 | Quando il `router-id` è obbligatorio in OSPFv3? | Quando il router non ha nessun indirizzo IPv4 attivo |
| K-L41-05 | Che next hop hanno le route OSPFv3? | Il link-local del vicino, con l'interfaccia di uscita |
| K-L41-06 | Due vicini OSPFv3 devono avere lo stesso prefisso globale? | No: bastano i link-local |
| K-L41-07 | `auto-cost` in `router ospf 1` vale anche per OSPFv3? | No: va ripetuto in `ipv6 router ospf 1` |
| K-L41-08 | Come appare la default annunciata da OSPFv3? | `OE2 ::/0 [110/1]` |
| K-L41-09 | Dove si legge l'indirizzo di un vicino OSPFv3? | `show ipv6 ospf neighbor detail` (campo *link-local address*) |

---

<a id="l41_f"></a>
## Fonti della lezione

- R. Coltun, D. Ferguson, J. Moy, A. Lindem, *OSPF for IPv6*, RFC 5340, 2008: link-local come origine, assenza del controllo sulla subnet, router ID a 32 bit, Link LSA e Intra-Area Prefix LSA, `ff02::5` e `ff02::6`.
- M. Gupta, N. Melam, *Authentication/Confidentiality for OSPFv3*, RFC 4552, 2006 (IPsec); M. Bhatia, V. Manral, A. Lindem, *Supporting Authentication Trailer for OSPFv3*, RFC 7166, 2014.
- A. Lindem e altri, *Support of Address Families in OSPFv3*, RFC 5838, 2010 (box su `router ospfv3`).
- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, capitolo OSPFv3, e *OSPF Configuration Guide* del Catalyst C9000: `ipv6 router ospf`, `ipv6 ospf area`, scelta del router ID, `default-information originate`, `auto-cost`.
- Cisco, *Cisco IOS IPv6 Command Reference*, `router-id` (IPv6): senza router ID e senza indirizzi IPv4 il processo OSPFv3 non ottiene un router ID; prompt `(config-rtr)#`. <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/command/ipv6-cr-book/ipv6-r1.html>.
- Cisco Networking Academy, attività *Packet Tracer* 8.3.3.5 *Configuring Basic OSPFv3 in a Single Area* (processo, router ID, `auto-cost` in OSPFv3), copia dell'Università di Radford: <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/Labs/Cisco_ScalingNetworks/ScaNv6/ScaN%20v6%20Student%20Packet%20Tracer%20Source%20Files/8.3.3.5%20Packet%20Tracer%20-%20Configuring%20Basic%20OSPFv3%20in%20a%20Single%20Area%20Instructions.docx>.
- Cisco, programma ufficiale dell'esame 200-301 v2.0, punto 3.3.

Gli output sono ricostruiti sulla configurazione mostrata e abbreviati; numeri di interfaccia, tempi e conteggi dei cambi di stato variano. Il testo esatto del messaggio sul router ID mancante dipende dalla versione. I prefissi `2001:db8:0:…` servono solo al laboratorio. `R-NUOVO`, `R9`, `R-X`, RX, RY, RZ e la Cantina Moretti sono inventati.

---

[← Lezione 40 · OSPFv2: punto-punto e broadcast](L40_ospf_reti.md) · [Indice](../README.md#indice) · [Lezione 42 · HSRP e VRRP →](L42_hsrp_vrrp.md)
