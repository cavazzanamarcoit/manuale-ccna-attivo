<a id="l70"></a>
# Lezione 70 · BGP: parlare con Internet

*Parte XI · Oltre l'esame*

| | |
| --- | --- |
| **Durata** | Circa due ore e un quarto. La pausa naturale è dopo il paragrafo 70.5. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio del paragrafo 70.10 (file `L70_bgp_due_provider.pkt`). Per i filtri e le preferenze serve IOS vero (CML o GNS3). |
| **Prima di questa lezione** | [L37 Route statiche](L37_statiche_ipv4.md#l37) (default e floating), [L45 NAT e PAT](L45_nat.md#l45). Utili anche [L34](L34_router_decide.md#l34) e [L69](L69_ospf_multiarea.md#l69) (route verso `Null0`). |
| **Esame CCNA v2.0** | **Oltre l'esame.** Al CCNA basta riconoscere la lettera `B` in una tabella di routing. Qui capisci che cosa c'è dietro. |

**Alla fine di questa lezione saprai:**

1. dire che cosa sono un **sistema autonomo** e il suo numero, e distinguere **eBGP** e **iBGP**;
2. spiegare perché l'indirizzo che ti dà il provider **non basta** per avere due provider con BGP;
3. prevedere quale strada sceglie BGP guardando **local preference**, **AS path** e gli altri attributi di base;
4. configurare un **peering** semplice, annunciare un prefisso e leggere `show ip bgp summary` e `show ip bgp`;
5. impedire alla tua rete di diventare una **strada di transito** fra due provider, con un filtro in uscita;
6. decidere quando BGP serve davvero, e quando due linee si gestiscono in modo più semplice.

---

<a id="l70_1"></a>
## 70.1 Il problema di oggi: la seconda linea

Ricordi la prova del venerdì sera, quando avete spento `R1-OFFICINA` apposta ([42.6 in L42](L42_hsrp_vrrp.md#l42_6))? Dentro l'officina tutto continuava a funzionare; Internet no, perché la linea arrivava a un router solo.

Oggi centralino, posta e prenotazioni stanno fuori, su Internet. Marta ha deciso:

> «Voglio una seconda linea, di **un'altra** compagnia. Così se una scava e taglia il cavo, resta l'altra. Ho parlato con un conoscente che ha un'azienda grande: lui ha due provider e mi ha detto che usa "BGP". Lo facciamo anche noi?»

Il tecnico allarga le braccia: «BGP è il protocollo con cui i pezzi di Internet si parlano fra loro. Prima di dire sì o no, ti conviene vederlo da vicino. Il computer portatile ce l'hai: costruiamo un'Internet in miniatura, con due provider, e la facciamo funzionare. Poi decidiamo per l'officina vera.»

<a id="l70_p"></a>
### Prova a indovinare

<a id="p-l70-01"></a>
**Prova a indovinare · P-L70-01** · *previsione*

Il provider A ti ha dato `198.51.100.36/30`, una piccola rete presa dal suo blocco. Attivi una seconda linea con il provider B. Puoi chiedere a B di annunciare a tutta Internet che `198.51.100.36/30` si raggiunge **anche** da lui?

- **A.** Sì, basta che B accetti di farlo.
- **B.** Sì, ma solo finché la linea di A è guasta.
- **C.** No: il blocco è di A, ed è troppo piccolo perché Internet lo accetti.
- **D.** No, perché gli indirizzi pubblici non si possono annunciare con BGP.

<a id="p-l70-02"></a>
**Prova a indovinare · P-L70-02** · *previsione*

Il tuo router conosce la stessa rete lontana da due provider. Nessuno ha configurato preferenze. In base a che cosa, soprattutto, BGP sceglie la strada?

- **A.** La linea con più banda.
- **B.** La strada che attraversa **meno reti** (meno sistemi autonomi).
- **C.** La strada con la latenza più bassa in quel momento.
- **D.** La strada con il costo OSPF più basso.

Le risposte arriveranno nei paragrafi 70.4 e 70.5.

<a id="l70_r"></a>
### Cosa ti serve già sapere

<a id="r-l70-01"></a>
**Controllo lampo · R-L70-01**

Che cos'è una route **floating**, e quando entra in tabella?

<details>
<summary>Riscontro</summary>

Una statica con una distanza amministrativa **più alta** del normale. Resta in panchina finché la route principale è in tabella, e subentra quando quella sparisce. Rileggi [37.7 in L37](L37_statiche_ipv4.md#l37_7).

</details>

<a id="r-l70-02"></a>
**Controllo lampo · R-L70-02**

Con il PAT, con quale indirizzo di origine escono su Internet i PC dell'officina? Da chi viene quell'indirizzo?

<details>
<summary>Riscontro</summary>

Con `198.51.100.37`, l'indirizzo dell'interfaccia esterna di R1. Appartiene al blocco del **provider**. Rileggi [45.5 in L45](L45_nat.md#l45_5).

</details>

<a id="r-l70-03"></a>
**Controllo lampo · R-L70-03**

Che cosa garantisce una connessione **TCP** che UDP non garantisce?

<details>
<summary>Riscontro</summary>

La consegna completa e in ordine: conferme, ritrasmissioni, controllo del flusso. Rileggi [22.3 in L22](L22_tcp_udp.md#l22_3).

</details>

---

<a id="l70_2"></a>
## 70.2 Internet è fatta di sistemi autonomi

In L03 hai letto che Internet è «una rete di reti». Adesso puoi essere più preciso. I pezzi che la compongono si chiamano **sistemi autonomi** (*Autonomous System*, **AS**): ciascuno è un insieme di reti sotto **una sola gestione**, che decide da sé come instradare al proprio interno e presenta agli altri una politica unica. Un provider è un AS; lo sono anche un grande motore di ricerca, molte università, una banca.

**Dentro** il proprio AS ognuno usa il protocollo che vuole: OSPF, come te, o altri. Sono gli **IGP** di [39.2](L39_ospf.md#l39_2). **Fra** un AS e l'altro si usa un solo protocollo, uguale per tutti: **BGP** (*Border Gateway Protocol*), versione 4. È l'unico **EGP** (*Exterior Gateway Protocol*, protocollo di routing esterno) in uso.

Perché non OSPF anche fuori? Perché OSPF vuole che tutti condividano la stessa mappa e lo stesso metro. Fra aziende concorrenti non può funzionare: nessuno mostra agli altri la propria rete, e ognuno sceglie le strade anche per **motivi commerciali** («da quel provider pago di più»). BGP non cerca la strada più veloce: applica **accordi**.

Ogni AS ha un numero, l'**ASN** (*AS Number*). Come per gli indirizzi IP, lo assegnano i registri regionali; in Europa il RIPE NCC.

<a id="t-l70-01"></a>
**Tabella 70.1 · T-L70-01** · gli intervalli di ASN da riconoscere

| Intervallo | A che cosa serve | Il suo «cugino» fra gli indirizzi |
| --- | --- | --- |
| 1–64495 | pubblici, assegnati dai registri (con qualche riservato) | indirizzi pubblici |
| **64496–64511** | **documentazione**: libri ed esempi, come questo | `192.0.2.0/24` e compagni |
| **64512–65534** | **privati**: si usano fra te e il tuo provider, non compaiono su Internet | `192.168.0.0/16` e compagni |
| oltre 65535 | ASN a 32 bit, oggi normalissimi (anche qui con blocchi di documentazione e privati) | — |

Nelle pagine che seguono usi questi numeri, tutti di documentazione:

- **AS 64496**: la tua rete, l'officina «versione laboratorio»;
- **AS 64500**: il provider A, quello che l'officina ha già;
- **AS 64501**: il provider B, il nuovo;
- **AS 64510**: il resto di Internet, dove sta il server `203.0.113.80`.

<a id="f-l70-01"></a>
**Figura 70.1**

![Quattro sistemi autonomi a rombo: l'officina in basso, i provider A e B ai lati, il resto di Internet in alto. L'annuncio della rete 203.0.113.0/24 parte dall'alto e, passando per ciascun provider, si allunga con il suo numero: l'officina riceve due percorsi, 64500 64510 e 64501 64510.](../figure/L70/F-L70-01.svg)

Gli annunci passano da un AS all'altro, e ogni AS aggiunge il proprio numero davanti al percorso.

<a id="q-l70-01"></a>
**Ferma e prova · Q-L70-01** · *scelta singola*

Un'azienda parla BGP solo con il suo provider, e il provider le ha chiesto di usare un numero che non uscirà mai su Internet. Quale ASN è adatto?

- **A.** 64499
- **B.** 65535
- **C.** 3356
- **D.** 65010

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** È di documentazione: va nei libri, non in una rete vera.
- **B.** 65535 è riservato: i privati finiscono a 65534.
- **C.** È un ASN pubblico, assegnato a qualcun altro.
- **D.** Giusto: sta fra 64512 e 65534, gli ASN privati.

</details>

---

<a id="l70_3"></a>
## 70.3 Due router si danno la mano: eBGP e iBGP

OSPF scopre i vicini da solo, con gli Hello in multicast. BGP no: con un'altra azienda non ci si incontra per caso, ci si mette d'accordo. Ogni vicino (*neighbor* o *peer*) si scrive **a mano**, con il suo indirizzo e il suo ASN, **su tutti e due i lati**.

I due aprono poi una normale connessione **TCP sulla porta 179**. È TCP a garantire che gli annunci arrivino completi e in ordine, quindi BGP può permettersi di mandare ogni novità **una volta sola**. Per far sapere che sono vivi, i due si scambiano un messaggio di *keepalive* ogni 60 secondi; dopo 180 secondi di silenzio il vicino è dichiarato perso (valori predefiniti di Cisco).

La relazione si chiama **peering** o sessione BGP, e ne esistono due tipi:

<a id="t-l70-02"></a>
**Tabella 70.2 · T-L70-02** · eBGP e iBGP

| | **eBGP** (*external*) | **iBGP** (*internal*) |
| --- | --- | --- |
| Fra chi | router di AS **diversi** | router dello **stesso** AS |
| Di solito | collegati direttamente | anche lontani, raggiungibili con l'IGP |
| Distanza amministrativa su Cisco | **20** | **200** |
| AS path | il router aggiunge il proprio ASN uscendo dall'AS | non cambia |
| Prossimo salto | diventa il router che annuncia | **non** cambia, salvo configurazione |

A che cosa serve l'iBGP? Se i tuoi due provider arrivano su **due router diversi**, i due router devono raccontarsi che cosa hanno sentito, altrimenti ognuno conosce metà della storia. Lo fanno con una sessione iBGP. Due trappole, per quando la incontrerai:

- il router che riceve una route via iBGP trova come prossimo salto l'indirizzo del **provider** dell'altro router, che spesso non sa raggiungere. Si rimedia con `neighbor … next-hop-self`;
- una route imparata da un vicino iBGP **non** viene ripetuta a un altro vicino iBGP: è la regola che evita gli anelli dentro l'AS. Quindi tutti i router iBGP devono parlarsi **a coppie**, o si usano accorgimenti che vanno oltre questa lezione.

### Gli stati di una sessione

Prima di funzionare, la sessione attraversa alcuni stati. Te ne servono tre:

- **Idle**: fermo. Non ci sta provando, o ha appena fallito.
- **Active**: il nome inganna. Vuol dire «**sto ancora cercando** di aprire la connessione TCP». Se lo vedi a lungo, qualcosa non va.
- **Established**: la sessione è su. È l'unico stato buono.

In mezzo ci sono *Connect*, *OpenSent* e *OpenConfirm*, che di solito durano un istante.

> **Errore tipico · «È in Active, quindi funziona».** È il tranello più noto di BGP. `Active` significa che il router bussa e nessuno apre. Le cause abituali: indirizzo del vicino sbagliato, vicino non raggiungibile, una ACL che blocca TCP 179, oppure dall'altra parte non ti hanno ancora configurato.

<a id="q-l70-02"></a>
**Ferma e prova · Q-L70-02** · *scelta multipla (più risposte giuste)*

Quali affermazioni su BGP sono vere? Seleziona tutte le risposte corrette.

- **A.** Usa TCP, porta 179.
- **B.** Scopre i vicini da solo con messaggi multicast.
- **C.** Una sessione fra AS 64496 e AS 64500 è eBGP.
- **D.** Una route eBGP ha distanza amministrativa 20 sugli apparati Cisco.
- **E.** Lo stato `Active` indica una sessione che sta scambiando route.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, D.**

- **A.** Corretta: una connessione TCP normale.
- **B.** I vicini si configurano a mano, sui due lati.
- **C.** Corretta: ASN diversi, quindi *external*.
- **D.** Corretta; l'iBGP ha 200.
- **E.** Lo stato in cui si scambiano route è `Established`. `Active` è un tentativo non ancora riuscito.

</details>

---

<a id="l70_4"></a>
## 70.4 Che cosa si annuncia: i prefissi

In BGP un vicino dice all'altro: «questo **prefisso** si raggiunge da me, passando per questi AS». Un prefisso è una rete con la sua lunghezza, per esempio `192.0.2.0/24`.

Non si annuncia un indirizzo, né una linea. E qui arriva la delusione di Marta, perché l'officina un prefisso suo **non ce l'ha**.

### Perché il `/30` del provider non basta

L'indirizzo `198.51.100.37` viene dalla rete `198.51.100.36/30`, che il provider A ha ritagliato dal proprio blocco `198.51.100.0/24`. Al resto di Internet, A annuncia **una riga sola**: «`198.51.100.0/24`, passa da me».

Supponi di voler usare quegli stessi indirizzi anche attraverso B. Ci sono due ostacoli, e ne basterebbe uno:

1. **Non sono tuoi.** Il blocco è assegnato ad A. B non può annunciare un pezzo della rete di un concorrente senza il suo permesso scritto, e un provider serio si rifiuta di farlo.
2. **È troppo piccolo.** Se ogni cliente del mondo annunciasse il suo `/30`, le tabelle dei router esploderebbero. Per convenzione quasi tutti gli operatori **scartano** i prefissi IPv4 più lunghi di **`/24`** (in IPv6, più lunghi di `/48`).

Ecco la risposta a **P-L70-01**: è la **C**. Anche se B fosse disposto (**A**), gli altri butterebbero l'annuncio di una `/30`, e il blocco resterebbe di A. Che la linea di A sia guasta o no (**B**) non cambia la proprietà del blocco né la sua misura. E gli indirizzi pubblici si annunciano eccome (**D**): è proprio il mestiere di BGP.

Da qui la conseguenza pratica. Con due provider e indirizzi presi **da loro**:

- puoi **uscire** da tutti e due, ma ogni linea ha il suo indirizzo pubblico. Se passi da una all'altra cambia l'origine dei pacchetti, e le connessioni aperte cadono;
- chi da fuori ti cerca all'indirizzo di A **non ti trova** quando A è guasto.

Per essere raggiungibile allo stesso indirizzo da due strade (**multihoming** con BGP) ti servono:

1. un **blocco tuo**, di almeno una `/24` in IPv4, che i provider accettino di annunciare;
2. un **ASN** tuo;
3. due provider disposti a fare BGP con te, e un router che lo sappia fare.

Il blocco si chiama **indipendente dal provider** (*provider independent*, PI), contrapposto a quello preso dal provider (*provider aggregatable*, PA). Oggi, con gli IPv4 finiti (L14), averne uno è difficile e costa: si compra o si affitta da chi ne ha, oppure si aspetta in lista. In IPv6 è molto più semplice.

Nel laboratorio fai finta di averlo: la tua rete sarà `192.0.2.0/24`.

> Sui numeri del laboratorio. I blocchi di documentazione per IPv4 sono solo tre, quindi devono fare più mestieri: `192.0.2.0/24` è il **tuo** blocco (in L59 compariva nella linea della carrozzeria), `198.51.100.0/24` è del provider A, `203.0.113.0/24` è la rete del server su Internet. Anche il collegamento con B, `198.51.100.200/30`, è per forza preso da lì: immagina che sia un pezzetto di rete di B.

<a id="q-l70-03"></a>
**Ferma e prova · Q-L70-03** · *vero o falso, con motivazione*

«Con una seconda linea e una route floating, un cliente che si collega dall'esterno al nostro indirizzo `198.51.100.37` continua a raggiungerci anche quando il provider A è guasto.»

<details>
<summary>Riscontro</summary>

**Falso.** La floating cambia la strada **in uscita**. Da fuori, i pacchetti per `198.51.100.37` vanno dove Internet sa che sta `198.51.100.0/24`: dal provider A, che è guasto. La riserva funziona per chi esce, non per chi entra.

</details>

---

<a id="l70_5"></a>
## 70.5 Come sceglie BGP

Ogni annuncio porta con sé degli **attributi**: caratteristiche scritte sul biglietto, che BGP confronta in un ordine fisso. Te ne bastano quattro.

- **AS path** (percorso di AS). L'elenco degli AS attraversati. Ogni AS, quando passa l'annuncio a un altro AS, scrive il proprio numero **davanti**. Serve a due cose: **misurare** (meno AS è meglio) ed **evitare gli anelli**: se un router riceve un annuncio che contiene già il proprio ASN, lo scarta.
- **Next hop** (prossimo salto). L'indirizzo a cui consegnare. Se il router non sa come raggiungerlo, l'annuncio resta inutilizzabile, qualunque siano gli altri attributi.
- **Local preference** (preferenza locale). Un numero che decidi **tu**, valido solo dentro il tuo AS: **più alto è meglio**, predefinito 100. È il tuo modo di dire «preferisco uscire da A».
- **MED** (*Multi-Exit Discriminator*). Un suggerimento che **tu** dai a un AS vicino con cui hai più collegamenti: «se puoi, entra da questo». **Più basso è meglio**. Il vicino può ignorarlo. Nel comando `show ip bgp` è la colonna *Metric*.

<a id="t-l70-03"></a>
**Tabella 70.3 · T-L70-03** · l'ordine di scelta, semplificato

| Passo | Si confronta | Vince |
| --- | --- | --- |
| 0 | il prossimo salto è raggiungibile? | chi non lo è esce dal confronto |
| 1 | *weight* (solo Cisco, solo su quel router) | il più alto |
| 2 | **local preference** | la più **alta** |
| 3 | origine locale | la route che nasce su questo router |
| 4 | **AS path** | il più **corto** |
| 5 | codice di origine (`i` prima di `?`) | `i` |
| 6 | **MED**, se il vicino è lo stesso AS | il più **basso** |
| 7 | eBGP o iBGP | eBGP |
| 8 | spareggi: uscita più vicina, route eBGP ricevuta per prima, router ID più basso | — |

Si scende di un gradino **solo in caso di parità**. Appena un passo decide, gli altri non si guardano.

Ecco la risposta a **P-L70-02**: è la **B**. Senza preferenze configurate, i primi passi sono in parità e decide la lunghezza dell'**AS path**. BGP non sa quanto è larga una linea (**A**) né quanto è lenta in questo momento (**C**): conta i «paesi» attraversati, non i chilometri né il traffico. Può quindi scegliere una strada più lenta ma con un AS in meno. E il costo OSPF (**D**) c'entra solo come spareggio finale, per l'uscita più vicina **dentro** il tuo AS.

> **Sotto il cofano · Due scelte diverse.** Non confondere questa classifica con quella di L34. BGP sceglie la **sua** route migliore fra gli annunci per lo **stesso prefisso**; solo quella viene proposta alla tabella di routing, dove la distanza amministrativa la confronta con le altre fonti. E, come sempre, su tutto vince il **prefisso più lungo**: un `/24` batte un `/22` anche se il suo AS path è lunghissimo.

<a id="es-l70-01"></a>
**Esempio svolto · ES-L70-01** · tre annunci, una scelta

Un router (caso inventato) riceve per `203.0.113.0/24` tre annunci eBGP, tutti con prossimo salto raggiungibile:

| Annuncio | Local preference | AS path | MED |
| --- | --- | --- | --- |
| X | 100 | 64500 64510 | 0 |
| Y | 150 | 64501 64505 64507 64510 | 50 |
| Z | 100 | 64502 64510 | 0 |

1. *Weight*: nessuno configurato, parità.
2. **Local preference**: 150 batte 100. Vince **Y**. Fine.

L'AS path di Y è il doppio degli altri e il MED è il peggiore, ma non vengono nemmeno guardati. E se Y sparisse? Fra X e Z: stessa preferenza, stessa lunghezza (2), stessa origine. Il MED non si confronta, perché arrivano da AS diversi. Si va agli spareggi, per esempio la route ricevuta per prima.

**Il ragionamento in breve:** scendi la tabella un gradino alla volta e fermati al primo che decide.

<a id="q-l70-04"></a>
**Ferma e prova · Q-L70-04** · *scelta singola*

Nessuna preferenza configurata. Per lo stesso prefisso arrivano da A il percorso `64500 64503 64510` e da B il percorso `64501 64510`. La linea di A è dieci volte più veloce. Da dove esce il traffico?

- **A.** Da A, perché ha più banda.
- **B.** Da tutti e due, in proporzione alla velocità.
- **C.** Da B, perché il percorso ha due AS invece di tre.
- **D.** Da A, perché 64500 è più basso di 64501.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** BGP non conosce la banda delle linee.
- **B.** Per impostazione predefinita BGP sceglie **una** strada sola.
- **C.** Giusto: a parità di preferenza vince l'AS path più corto. Se vuoi A, lo dici tu con la local preference.
- **D.** Il valore del numero non conta: conta quanti ce ne sono.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi senza guardare: perché un `/30` del provider non si può annunciare da un'altra linea? Che cosa si confronta prima, la local preference o l'AS path? `Active` è una buona notizia?

---

<a id="l70_6"></a>
## 70.6 Il primo peering

Passiamo alla tastiera. `R1-OFFICINA`, nel laboratorio, ha tre interfacce:

| Interfaccia | Indirizzo | Verso |
| --- | --- | --- |
| G0/0/0 | `198.51.100.37/30` | provider A, `198.51.100.38` |
| G0/0/1 | `198.51.100.201/30` | provider B, `198.51.100.202` |
| G0/0/2 | `192.0.2.1/24` | la LAN con il blocco «tuo» |

```
R1-OFFICINA(config)# router bgp 64496
R1-OFFICINA(config-router)# bgp router-id 1.1.1.1
R1-OFFICINA(config-router)# neighbor 198.51.100.38 remote-as 64500
R1-OFFICINA(config-router)# neighbor 198.51.100.38 description PROVIDER-A
R1-OFFICINA(config-router)# neighbor 198.51.100.202 remote-as 64501
R1-OFFICINA(config-router)# neighbor 198.51.100.202 description PROVIDER-B
R1-OFFICINA(config-router)# network 192.0.2.0 mask 255.255.255.0
```

Riga per riga:

- `router bgp 64496`: il numero è il **tuo ASN**, non un'etichetta locale come in `router ospf 1`. Un router appartiene a un solo AS.
- `neighbor … remote-as …`: indirizzo e ASN del vicino. Il suo ASN è diverso dal tuo, quindi la sessione è eBGP.
- `network 192.0.2.0 mask 255.255.255.0`: attenzione, **non** è il `network` di OSPF. Non accende interfacce. Dice: «annuncia questo prefisso, **se** nella mia tabella di routing c'è **esattamente** questa rete con questa maschera».

> **Errore tipico · L'annuncio che non parte.** Hai diviso la tua `/24` in quattro `/26` e in tabella ci sono solo quelle: `network 192.0.2.0 mask 255.255.255.0` **non annuncia niente**, perché la `/24` esatta non c'è. Il rimedio lo conosci da [69.7 in L69](L69_ospf_multiarea.md#l69_7): `ip route 192.0.2.0 255.255.255.0 Null0`. La route di scarto mette la `/24` in tabella, e le `/26` più lunghe continuano a funzionare.

Dall'altra parte, i due provider scrivono la parte speculare. Dopo qualche secondo:

```
%BGP-5-ADJCHANGE: neighbor 198.51.100.38 Up
%BGP-5-ADJCHANGE: neighbor 198.51.100.202 Up
```

### I vicini: `show ip bgp summary`

```
R1-OFFICINA# show ip bgp summary
BGP router identifier 1.1.1.1, local AS number 64496
BGP table version is 5, main routing table version 5
3 network entries using 744 bytes of memory
5 path entries using 680 bytes of memory
…
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
198.51.100.38   4        64500      18      17        5    0    0 00:12:41        2
198.51.100.202  4        64501      17      17        5    0    0 00:11:58        2
```

La colonna che conta è l'ultima. Se contiene un **numero**, la sessione è su e quello è il numero di prefissi ricevuti: 2 da ciascun provider. Se contiene una **parola** (`Idle`, `Active`), la sessione è giù. `Up/Down` dice da quanto tempo.

### Le route: `show ip bgp`

```
R1-OFFICINA# show ip bgp
BGP table version is 5, local router ID is 1.1.1.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              …
Origin codes: i - IGP, e - EGP, ? - incomplete
…
     Network          Next Hop            Metric LocPrf Weight Path
 *>   192.0.2.0        0.0.0.0                  0         32768 i
 *    198.51.100.0     198.51.100.202                         0 64501 64510 64500 i
 *>                    198.51.100.38            0             0 64500 i
 *    203.0.113.0      198.51.100.202                         0 64501 64510 i
 *>                    198.51.100.38                          0 64500 64510 i
```

(Le reti compaiono senza `/24` perché è la maschera «classica» di quegli indirizzi, [14.6 in L14](L14_indirizzi_speciali.md#l14_6). Alcune versioni la scrivono sempre.)

- `*` = valida, cioè con prossimo salto raggiungibile; `>` = **la migliore**, quella che finisce in tabella di routing.
- **`192.0.2.0`**, prossimo salto `0.0.0.0`: è tua, nasce qui. *Weight* 32768 è il valore delle route locali.
- **`198.51.100.0`** (la rete di A): direttamente da A il percorso è lungo 1, via B è lungo 3 (`64501 64510 64500`). Vince A per **AS path**.
- **`203.0.113.0`** (il server): due AS da una parte e due dall'altra. **Parità**. Si è arrivati agli spareggi, e ha vinto la route ricevuta per prima, quella di A, la cui sessione è salita un minuto prima.
- La `i` in fondo a ogni riga è il codice di origine: il prefisso è stato annunciato con `network`.
- `LocPrf` è vuota: per le route eBGP vale il predefinito, 100, che qui non viene mostrato.

Le righe con `>` arrivano in tabella di routing con la lettera **`B`** e la distanza **20** dell'eBGP:

```
R1-OFFICINA# show ip route bgp
…
      198.51.100.0/24 is variably subnetted, 5 subnets, 3 masks
B        198.51.100.0/24 [20/0] via 198.51.100.38, 00:12:40
B     203.0.113.0/24 [20/0] via 198.51.100.38, 00:12:40
```

La tua `192.0.2.0/24` non compare fra le `B`: è una rete connessa, e in tabella vince con distanza 0.

<a id="q-l70-05"></a>
**Ferma e prova · Q-L70-05** · *lettura di un output*

```
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
198.51.100.38   4        64500     212     209        9    0    0 03:22:10        2
198.51.100.202  4        64501       0       0        1    0    0 never    Active
```

In che stato sono le due sessioni? Da dove cominci a cercare?

<details>
<summary>Riscontro</summary>

Con A è **su** da più di tre ore: 2 prefissi ricevuti. Con B **non è mai salita** (`never`): R1 prova ad aprire la connessione TCP e nessuno risponde. In ordine: `ping 198.51.100.202`; se risponde, l'ASN e l'indirizzo scritti nel `neighbor`; un'eventuale ACL sulla porta TCP 179; infine si chiede a B se ha configurato il suo lato.

</details>

---

<a id="l70_7"></a>
## 70.7 Scegliere l'uscita, suggerire l'entrata

Che il server si raggiunga da A è una coincidenza: se domani la sessione con A riparte, lo spareggio può dare B. Tu vuoi **deciderlo**. Uscita e ingresso sono due problemi diversi.

**In uscita comandi tu**, con la local preference. Si imposta con una **route-map**, una lista di istruzioni «per gli annunci che corrispondono a questo, cambia quello»; qui ne basta una, senza condizioni:

```
R1-OFFICINA(config)# route-map DA-PROVIDER-A permit 10
R1-OFFICINA(config-route-map)# set local-preference 200
R1-OFFICINA(config-route-map)# exit
R1-OFFICINA(config)# router bgp 64496
R1-OFFICINA(config-router)# neighbor 198.51.100.38 route-map DA-PROVIDER-A in
R1-OFFICINA(config-router)# end
R1-OFFICINA# clear ip bgp 198.51.100.38 soft in
```

L'ultimo comando chiede di **riconsiderare** gli annunci già ricevuti **senza far cadere** la sessione. Il comando senza `soft` e senza `in` o `out`, cioè `clear ip bgp 198.51.100.38`, chiuderebbe invece la sessione e la farebbe ripartire.

```
     Network          Next Hop            Metric LocPrf Weight Path
 *>   192.0.2.0        0.0.0.0                  0         32768 i
 *>   198.51.100.0     198.51.100.38            0    200      0 64500 i
 *                     198.51.100.202                         0 64501 64510 64500 i
 *>   203.0.113.0      198.51.100.38                 200      0 64500 64510 i
 *                     198.51.100.202                         0 64501 64510 i
```

Ora `203.0.113.0` passa da A al **passo 2**, per scelta. Se A cade, gli annunci di A spariscono e B subentra da sé.

**In ingresso puoi solo suggerire.** Sono gli altri a decidere da dove entrare da te. Il suggerimento più usato è allungare apposta il tuo percorso dalla parte che vuoi tenere di riserva, ripetendo il tuo ASN (**AS path prepending**):

```
R1-OFFICINA(config)# route-map VERSO-PROVIDER-B permit 10
R1-OFFICINA(config-route-map)# set as-path prepend 64496 64496
R1-OFFICINA(config-route-map)# exit
R1-OFFICINA(config)# router bgp 64496
R1-OFFICINA(config-router)# neighbor 198.51.100.202 route-map VERSO-PROVIDER-B out
R1-OFFICINA(config-router)# end
R1-OFFICINA# clear ip bgp 198.51.100.202 soft out
```

Qui `soft out` rimanda a B gli annunci con il percorso nuovo, sempre senza far cadere la sessione.

Chi sta lontano vede `64500 64496` da una parte e `64501 64496 64496 64496` dall'altra: 2 contro 4, preferisce A. Ma è un suggerimento: il provider B, per esempio, manderà comunque a te **direttamente** il traffico dei propri clienti, perché di solito dà la preferenza più alta alle route dei clienti, e la local preference si guarda prima dell'AS path.

<a id="cg-l70-01"></a>
**Caso guidato · CG-L70-01** · la linea economica

Un'azienda (inventata), AS 64499, ha il provider C (`203.0.113.1`, veloce) e il provider D (`203.0.113.5`, a consumo). Vuole uscire da C e usare D solo in caso di guasto, e vuole che anche il traffico in arrivo preferisca C. Completa.

1. Uscita: agli annunci ricevuti da ____ si dà una local preference **più** ____ di 100, per esempio ____.
2. La route-map si applica al vicino `203.0.113.____` in direzione ____.
3. Ingresso: si allunga l'AS path negli annunci mandati a ____, ripetendo il numero ____, in direzione ____.
4. Se C si guasta, il traffico in uscita passa da ____ perché ____.

<details>
<summary>Riscontro</summary>

1. Da **C**; più **alta**; **200** (qualunque valore sopra 100 va bene).
2. `203.0.113.1`, direzione **in**.
3. A **D**; **64499**, il proprio ASN; direzione **out**.
4. Da **D**, perché gli annunci di C **spariscono** e restano solo quelli di D. La preferenza serve a scegliere fra annunci presenti.

</details>

---

<a id="l70_8"></a>
## 70.8 Non diventare una strada di passaggio

C'è un difetto nella configurazione, nato già in 70.6, ed è serio. Guarda che cosa R1 sta dicendo a B:

```
R1-OFFICINA# show ip bgp neighbors 198.51.100.202 advertised-routes
…
     Network          Next Hop            Metric LocPrf Weight Path
 *>   192.0.2.0        0.0.0.0                  0         32768 i
 *>   198.51.100.0     198.51.100.38            0    200      0 64500 i
 *>   203.0.113.0      198.51.100.38                 200      0 64500 64510 i
```

(Il 200 è la preferenza che R1 usa **al suo interno**, da 70.7: la local preference non viaggia verso un altro AS. B riceve il prefisso con il percorso, allungato dal *prepending*.)

Per impostazione predefinita un router BGP racconta a **ogni** vicino eBGP tutte le sue route migliori, comprese quelle imparate dagli altri. Così R1 sta dicendo al provider B: «la rete di A? Passa da me. Il resto di Internet? Passa da me».

E B può crederci. Di solito i provider preferiscono le route dei **clienti** (chi paga) a tutte le altre. Il risultato: il traffico fra il provider B e il provider A comincia ad attraversare la linea dell'officina. Sei diventato un **AS di transito**: la tua linea si satura con il traffico di estranei, e chi doveva andare da A a B va piano o non arriva.

La regola per un cliente con due provider è una sola:

> In uscita annuncia **soltanto i tuoi prefissi**. Verso **tutti** i provider.

Si fa con una **prefix-list**, un elenco di prefissi ammessi. Come nelle ACL, in fondo c'è un «nega tutto» implicito:

```
R1-OFFICINA(config)# ip prefix-list SOLO-NOSTRI seq 5 permit 192.0.2.0/24
R1-OFFICINA(config)# router bgp 64496
R1-OFFICINA(config-router)# neighbor 198.51.100.38 prefix-list SOLO-NOSTRI out
R1-OFFICINA(config-router)# neighbor 198.51.100.202 prefix-list SOLO-NOSTRI out
R1-OFFICINA(config-router)# end
R1-OFFICINA# clear ip bgp * soft out
R1-OFFICINA# show ip bgp neighbors 198.51.100.202 advertised-routes
…
     Network          Next Hop            Metric LocPrf Weight Path
 *>   192.0.2.0        0.0.0.0                  0         32768 i

Total number of prefixes 1
```

Una prefix-list è più precisa di un'ACL: `permit 192.0.2.0/24` ammette quel prefisso **con quella lunghezza**, e non, per esempio, `192.0.2.0/25`.

In una rete vera si filtra anche **in ingresso** (non accettare i propri prefissi, gli indirizzi privati, i prefissi più lunghi di `/24`) e si mette un tetto al numero di prefissi con `neighbor … maximum-prefix`. Una tabella completa di Internet conta ormai circa **un milione** di prefissi IPv4: un piccolo router non la regge. A un cliente basta chiedere al provider di mandargli **solo una route di default**, o la default più le reti del provider.

<a id="f-l70-02"></a>
**Figura 70.2**

![Due scene. Senza filtro il router dell'officina annuncia al provider B anche le reti del provider A, e il traffico fra i due provider attraversa la linea dell'officina, saturandola. Con una prefix-list in uscita viene annunciata solo la rete 192.0.2.0/24 e il traffico estraneo scompare.](../figure/L70/F-L70-02.svg)

Senza filtro in uscita l'officina diventa la scorciatoia fra due provider; con il filtro annuncia solo la propria rete.

> **Sotto il cofano · Chi ti protegge da te stesso.** Una norma recente (RFC 8212) chiede ai router di **non** scambiare niente su una sessione eBGP finché non si configura un filtro. Non tutti i sistemi la applicano: IOS XE, per impostazione predefinita, annuncia anche senza filtri; dalla versione 17.2.1 puoi chiedergli di seguire la norma, con `bgp safe-ebgp-policy`. Non contare su una protezione che nessuno ha acceso.

<a id="q-l70-06"></a>
**Ferma e prova · Q-L70-06** · *scelta singola*

Hai applicato `SOLO-NOSTRI` in uscita **solo** verso il provider B. Che cosa resta possibile?

- **A.** Niente: basta filtrare da una parte.
- **B.** Che il traffico proveniente da A e diretto alle reti imparate da B passi da te.
- **C.** Che B non conosca più la tua rete.
- **D.** Che la sessione con A cada.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Verso A continui ad annunciare le route migliori imparate da B, quando ce ne sono.
- **B.** Giusto: il transito si chiude filtrando verso **tutti** i provider.
- **C.** `192.0.2.0/24` è permesso dalla lista: B la conosce ancora.
- **D.** Un filtro cambia che cosa si annuncia, non lo stato della sessione.

</details>

---

<a id="l70_9"></a>
## 70.9 Chi garantisce che dici la verità? RPKI

BGP è nato in un'Internet piccola, dove tutti si conoscevano: chi annuncia un prefisso viene creduto sulla parola. Se qualcuno annuncia per errore, o apposta, una rete **non sua**, una parte del traffico per quella rete va da lui; se il suo prefisso è più lungo, ci va quasi tutto. Si chiama **dirottamento** (*prefix hijacking*). È successo davvero: nel febbraio del 2008 un operatore pakistano, che voleva bloccare YouTube nel proprio paese, annunciò per errore al mondo un pezzo della sua rete, e per circa due ore il servizio fu irraggiungibile da gran parte di Internet.

La difesa più diffusa oggi è la **RPKI** (*Resource Public Key Infrastructure*). L'idea, senza i dettagli:

1. chi possiede un blocco pubblica una dichiarazione con firma digitale, la **ROA** (*Route Origin Authorization*): «il prefisso `192.0.2.0/24` può essere **originato** solo dall'AS 64496, e al massimo con lunghezza `/24`»;
2. i router degli altri operatori confrontano ogni annuncio con le ROA. L'esito è **valid** (corrisponde), **invalid** (contraddice una ROA) o **not found** (nessuno ha pubblicato niente);
3. molti operatori **scartano** gli annunci *invalid*.

Il limite da ricordare: la RPKI controlla **chi origina** il prefisso, cioè l'ultimo numero dell'AS path, non tutto il percorso. Se un giorno avrai un tuo blocco, pubblicare la ROA è un'operazione di pochi minuti sul portale del registro: è la prima cosa da fare.

<a id="q-l70-07"></a>
**Ferma e prova · Q-L70-07** · *scenario*

Esiste la ROA «`192.0.2.0/24`, AS 64496, lunghezza massima 24». Arrivano tre annunci: (1) `192.0.2.0/24` originato da 64496; (2) `192.0.2.0/25` originato da 64496; (3) `192.0.2.0/24` originato da 64511. Qual è l'esito di ciascuno?

<details>
<summary>Riscontro</summary>

(1) **Valid**. (2) **Invalid**: l'AS è giusto, ma `/25` supera la lunghezza massima. (3) **Invalid**: un altro AS origina la tua rete, il dirottamento classico. Nota il caso 2: se domani volessi annunciare due `/25`, prima dovresti aggiornare la ROA.

</details>

---

<a id="l70_10"></a>
## 70.10 Laboratorio: un'Internet in miniatura

Quattro router ISR4331, un PC e un server. È una rete di prova, separata dall'officina vera: qui `R1-OFFICINA` tiene tutte e due le linee e nient'altro. La G0/0/2 di R1 e di R-INTERNET è un alloggiamento SFP: a router spento, montaci un modulo **GLC-T** (L35). I collegamenti fra i provider e «Internet» usano indirizzi privati: servono solo ai due router che ci stanno sopra e nessuno li annuncia.

<a id="t-l70-04"></a>
**Tabella 70.4 · T-L70-04** · indirizzi del laboratorio

| Router | AS | Interfaccia | Indirizzo | Verso |
| --- | --- | --- | --- | --- |
| `R1-OFFICINA` | 64496 | G0/0/0 | `198.51.100.37/30` | R-PROV-A |
| | | G0/0/1 | `198.51.100.201/30` | R-PROV-B |
| | | G0/0/2 | `192.0.2.1/24` | PC-OFF `192.0.2.10` |
| `R-PROV-A` | 64500 | G0/0/0 | `198.51.100.38/30` | R1-OFFICINA |
| | | G0/0/1 | `10.0.1.1/30` | R-INTERNET |
| `R-PROV-B` | 64501 | G0/0/0 | `198.51.100.202/30` | R1-OFFICINA |
| | | G0/0/1 | `10.0.2.1/30` | R-INTERNET |
| `R-INTERNET` | 64510 | G0/0/0 | `10.0.1.2/30` | R-PROV-A |
| | | G0/0/1 | `10.0.2.2/30` | R-PROV-B |
| | | G0/0/2 | `203.0.113.1/24` | SERVER `203.0.113.80` |

<a id="a-l70-01"></a>
**Attività · A-L70-01** · peering, annunci, guasto (Packet Tracer)

1. Configura indirizzi e porte (L35) e controlla con un ping ogni collegamento diretto. Gateway dei due host: il primo indirizzo della loro rete.
2. Su `R-INTERNET`: `router bgp 64510`, i due vicini `10.0.1.1` (AS 64500) e `10.0.2.1` (AS 64501), `network 203.0.113.0 mask 255.255.255.0`.
3. Su `R-PROV-A`: `router bgp 64500`, vicini `198.51.100.37` (AS 64496) e `10.0.1.2` (AS 64510). Per annunciare il suo blocco serve la `/24` esatta in tabella: `ip route 198.51.100.0 255.255.255.0 Null0`, poi `network 198.51.100.0 mask 255.255.255.0`. Se Packet Tracer rifiuta `Null0`, costruisci un cestino fatto in casa: `interface Loopback0` con `ip address 172.31.255.1 255.255.255.252`, poi `ip route 198.51.100.0 255.255.255.0 172.31.255.2`, un next hop che non esiste.
4. Su `R-PROV-B`: `router bgp 64501`, vicini `198.51.100.201` (AS 64496) e `10.0.2.2` (AS 64510). Non ha reti da annunciare.
5. Su `R1-OFFICINA`: la configurazione di 70.6, **prima** il vicino A e, un minuto dopo, il vicino B.
6. Verifica su R1: `show ip bgp summary`, `show ip bgp`, `show ip route`. Confronta con 70.6.
7. Da PC-OFF: `ping 203.0.113.80` e `tracert 203.0.113.80`. Da quale provider passi?
8. **Il guasto.** Spegni R1 G0/0/0. Guarda `show ip bgp` e ripeti il `tracert`. Poi riaccendi.
9. **Il pettegolo.** Su `R-PROV-B`, `show ip bgp`: quante strade conosce per `198.51.100.0`? Una passa da 64496?

<details>
<summary>Che cosa aspettarsi</summary>

2–5. I messaggi `%BGP-5-ADJCHANGE … Up` arrivano dopo parecchi secondi, anche un minuto: BGP non ha fretta.
6. Due vicini, `PfxRcd` 2 per ciascuno. In Packet Tracer l'intestazione può essere più corta e mancare la riga dei codici RPKI.
7. Passi da A: `192.0.2.1`, `198.51.100.38`, `10.0.1.2`, `203.0.113.80`.
8. Con l'interfaccia spenta la sessione cade subito e restano gli annunci di B: il `tracert` ora mostra `192.0.2.1`, `198.51.100.202`, `10.0.2.2`, `203.0.113.80`. Quando riaccendi, per `203.0.113.0` resta B: adesso la route ricevuta per prima è la sua. È la «coincidenza» di 70.7. **L'indirizzo del PC non è cambiato**: è questo il vantaggio di avere un blocco proprio. Prova sempre **dal PC**: un ping lanciato da R1 userebbe come origine l'indirizzo del collegamento, che non appartiene al tuo blocco, e la risposta potrebbe perdersi.
9. Sì: oltre alla strada `64510 64500`, B ha `64496 64500`, che passa **dalla tua officina**. Sono lunghe uguali, e quale vinca dipende dagli spareggi. È il transito di 70.8 in azione.

Il cestino del passo 3, `Null0` o loopback, è lo stesso per BGP: `network` chiede solo che la `/24` sia in tabella con quella maschera. Una loopback **dentro** `198.51.100.0/24` non andrebbe bene: si sovrapporrebbe alla rete `/30` di G0/0/0, e IOS la rifiuta (L35).

Packet Tracer simula solo una parte di BGP: accetta vicini eBGP, come in questa attività. Secondo la versione possono mancare iBGP, `neighbor … prefix-list`, `neighbor … route-map` e quindi la local preference, e `show ip bgp neighbors … advertised-routes`.

</details>

<a id="a-l70-02"></a>
**Attività · A-L70-02** · variante senza istruzioni, su IOS vero

In CML o GNS3, sulla stessa topologia: esci dal provider **B** come prima scelta, lascia A di riserva, e fai in modo che nessuno dei due possa usarti come transito. Prima di toccare la tastiera scrivi sul quaderno quali annunci ti aspetti di vedere in `advertised-routes` verso A e verso B, e che cosa troverai nella colonna `LocPrf`.

<details>
<summary>Che cosa aspettarsi</summary>

Una route-map con `set local-preference 200` applicata **in** al vicino `198.51.100.202`, e la prefix-list `SOLO-NOSTRI` applicata **out** a tutti e due. `clear ip bgp * soft` per rendere effettive le modifiche. In `show ip bgp` le righe con `>` verso `203.0.113.0` e **anche** verso `198.51.100.0` passano ora da `198.51.100.202` con `LocPrf` 200: la preferenza viene prima dell'AS path, quindi perfino la rete di A viene raggiunta facendo il giro da B. Se non lo vuoi, la route-map deve agire solo su alcuni prefissi. Verso ciascun provider, `advertised-routes` mostra un solo prefisso, `192.0.2.0`.

</details>

<a id="ct-l70-01"></a>
**Caso tuo · CT-L70-01** · la clinica

La Clinica Santa Chiara (inventata) ospita **in sede** il portale dei referti: i pazienti lo raggiungono da casa giorno e notte. Ha due linee di due provider, ciascuna con una `/29` del provider. Il direttore dice: «Abbiamo due linee, quindi siamo al sicuro».

1. Che cosa succede ai pazienti quando si guasta la linea il cui indirizzo è scritto nel DNS?
2. Che cosa serve per restare raggiungibili allo stesso indirizzo?
3. Proponi un'alternativa **senza** BGP.

<details>
<summary>Soluzione</summary>

1. Il nome del portale punta a un indirizzo del provider guasto: i pazienti non lo raggiungono, anche se l'altra linea funziona. Si può cambiare il record DNS, ma bisogna accorgersene e aspettare il TTL (L44).
2. Un blocco proprio di almeno `/24`, un ASN, sessioni BGP con i due provider e il filtro in uscita. Con le due `/29` non si può: sono dei provider e troppo piccole.
3. Spostare il portale **fuori**: presso un fornitore di hosting o in un data center, che il problema di BGP l'ha già risolto per tutti i suoi clienti. Alla clinica le due linee servono allora solo per **uscire**, e bastano una default e una floating. È spesso la scelta migliore per chi non ha personale di rete.

</details>

---

<a id="l70_11"></a>
## 70.11 La decisione di Marta

Torni da Marta con il quadro chiaro. L'officina:

- **non ospita servizi per il pubblico**: il sito sta presso un fornitore, la posta dal provider, il centralino su Internet. Da fuori arrivano solo le sue VPN, che puntano all'indirizzo di A: un limite che trovi in fondo a questo paragrafo;
- **non ha** un blocco né un ASN, e procurarseli costerebbe più del problema.

Quindi: seconda linea **sì**, BGP **no**. Il provider B arriva su **`R2-OFFICINA`**, porta G0/0/0, con `198.51.100.201/30` e gateway `198.51.100.202` (gli stessi numeri del laboratorio: immagina anche qui un pezzetto della rete di B). Così un solo router guasto non porta via tutte e due le linee. Ecco che cosa cambia, router per router.

**1. R2 diventa un'uscita.** Riceve la ricetta di [45.5](L45_nat.md#l45_5): `ip nat inside` sulle sue sottointerfacce, la stessa ACL 1 come selettore (le telecamere restano dentro), il PAT sulla nuova porta e una default verso B. Sulla porta vanno anche gli stessi filtri in ingresso di R1: `INTERNET-IN` di [56.7](L56_acl_estese.md#l56_7), con le due righe sul DNS aggiunte in [66.10](L66_progetto_finale.md#l66_10).

```
R2-OFFICINA(config)# interface GigabitEthernet0/0/0
R2-OFFICINA(config-if)# description WAN verso il provider B
R2-OFFICINA(config-if)# ip address 198.51.100.201 255.255.255.252
R2-OFFICINA(config-if)# ip nat outside
R2-OFFICINA(config-if)# ip access-group INTERNET-IN in
R2-OFFICINA(config-if)# no shutdown
R2-OFFICINA(config-if)# exit
R2-OFFICINA(config)# ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
R2-OFFICINA(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.202
R2-OFFICINA(config)# ip route 192.168.10.128 255.255.255.224 192.168.10.237
R2-OFFICINA(config)# ip route 192.168.0.0 255.255.0.0 Null0 250
```

(Le sottointerfacce con `ip nat inside`, l'ACL 1 e `INTERNET-IN` si scrivono come su R1 e qui non le ripetiamo.) La penultima riga serve alla carrozzeria: R2 non partecipa a OSPF e non la conosce, quindi le risposte per `192.168.10.128/27` le rimanda a R1, che sta dall'altra parte della VLAN di gestione ([37.4](L37_statiche_ipv4.md#l37_4)). L'ultima è la route di scarto di [66.7](L66_progetto_finale.md#l66_7) e di [69.7](L69_ospf_multiarea.md#l69_7): una rete privata che R2 non conosce, per esempio quella di Rossi Gomme quando R1 è spento, finisce nel cestino invece di uscire verso B.

**2. R1 tiene A e prepara la riserva.** La default verso A resta; di riserva c'è una **floating** verso R2, attraverso la VLAN di gestione. Il traffico arriva a R2 con l'indirizzo privato intatto, perché la `.99` di R1 è `ip nat inside` e non traduce, ed è R2 a fare il PAT. Da lì esce anche la carrozzeria: R1 continua ad annunciarle la default con OSPF, perché una default in tabella ce l'ha sempre.

La linea di A, però, può interrompersi **lontano**, con la porta di R1 ancora accesa: la floating da sola non scatterebbe ([37.7](L37_statiche_ipv4.md#l37_7)). Il tecnico aggiunge **IP SLA**, la funzione accennata lì: R1 manda un ping ogni 10 secondi a un indirizzo lontano, e un oggetto chiamato *track* ritira la default verso A quando le risposte smettono di arrivare.

```
R1-OFFICINA(config)# ip sla 1
R1-OFFICINA(config-ip-sla)# icmp-echo 203.0.113.123 source-interface GigabitEthernet0/0/0
R1-OFFICINA(config-ip-sla-echo)# frequency 10
R1-OFFICINA(config-ip-sla-echo)# exit
R1-OFFICINA(config)# ip sla schedule 1 life forever start-time now
R1-OFFICINA(config)# track 1 ip sla 1 reachability
R1-OFFICINA(config-track)# exit
R1-OFFICINA(config)# ip route 203.0.113.123 255.255.255.255 GigabitEthernet0/0/0 198.51.100.38
R1-OFFICINA(config)# no ip route 0.0.0.0 0.0.0.0 198.51.100.38
R1-OFFICINA(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.38 track 1
R1-OFFICINA(config)# ip route 0.0.0.0 0.0.0.0 192.168.10.238 10
R1-OFFICINA(config)# ip route 192.168.0.0 255.255.0.0 Null0 250
```

- L'indirizzo sorvegliato è il server NTP preferito (L46). La route host lo fa raggiungere **sempre** dalla linea A, ed è scritta con porta **e** next hop: con il solo next hop, la route resta in tabella finché R1 trova una strada qualsiasi per `198.51.100.38`, anche attraverso un'altra linea; con la porta scritta, sparisce appena la porta si spegne ([37.6](L37_statiche_ipv4.md#l37_6)). Senza la route host, quando la default passa a R2 il ping uscirebbe da B con l'indirizzo di A come origine: B potrebbe scartarlo, e il router non si accorgerebbe mai che A è tornata a funzionare. Il prezzo: con A guasta R1 non sente quel server NTP, e usa il secondo, `192.0.2.123`.
- La route verso `Null0` evita un rimbalzo raro ma possibile: se cadono insieme la linea A, il punto-punto e `Tunnel1`, R1 manderebbe a R2 i pacchetti per la carrozzeria e R2, con la sua statica, glieli rimanderebbe.

**3. Se si guasta R1.** HSRP passa il gateway a R2, che adesso **ha** un'uscita sua. Ma DNS e DHCP stanno su R1 ([44.7](L44_dns.md#l44_7), L43): senza nomi, Internet servirebbe a poco. Il tecnico realizza la proposta rimasta in sospeso in 44.7: R2 diventa anche server DNS, con le stesse righe `ip name-server`, `ip host` e `ip dns server` di R1, e ogni pool riceve un secondo DNS, l'indirizzo reale di R2 nella stessa VLAN (per l'ufficio `dns-server 192.168.10.189 192.168.10.190`). In `OSPITI-IN`, identica su R1 e R2, due righe (UDP e TCP) lasciano passare il DNS anche verso `.126`. Il DHCP invece resta solo su R1: con R1 fermo, chi è già in rete tiene l'indirizzo fino alla scadenza del lease, un dispositivo nuovo no. Limite già noto da L43, accettato.

Non serve far seguire a HSRP lo stato della linea, come suggeriva il box di [42.6](L42_hsrp_vrrp.md#l42_6): se cade solo la linea A, R1 resta il gateway e passa il traffico a R2. Ed è meglio così, perché carrozzeria, tunnel e IPv6 arrivano soltanto a R1.

Al cambio di linea cambia l'indirizzo pubblico: una telefonata in corso può cadere, e la si rifà. Per un'officina va benissimo. Restano dei limiti da scrivere sul quaderno, in ordine di peso:

- il tunnel di Rossi Gomme ([66.7](L66_progetto_finale.md#l66_7)) punta all'indirizzo di **A**: se cade quella linea, il negozio resta senza gestionale finché non gli si prepara un secondo tunnel verso B. Il tecnico lo mette in cima alle cose da fare;
- anche la VPN di Marta da casa ([59.7](L59_vpn_ipsec.md#l59_7)) si collega all'indirizzo di A;
- R2 non ha IPv6: durante un guasto di A l'officina esce solo in IPv4. I PC se ne accorgono da soli, dopo qualche istante, e ripiegano su IPv4;
- la VPN di riserva della carrozzeria ([59.6 in L59](L59_vpn_ipsec.md#l59_6)) è costruita fra `192.0.2.130` e l'indirizzo di **A**: se si guastano insieme la linea A e il punto-punto, il tunnel non sale da solo su B;
- se si ferma R1, la carrozzeria resta staccata dall'officina come prima, perché punto-punto e tunnel arrivano entrambi lì.

Gli ultimi due sono guasti doppi o rari: Marta li accetta, per ora.

Il conoscente di Marta, con i suoi server in casa e centinaia di dipendenti, fa bene a usare BGP. Per voi era lo strumento giusto del problema sbagliato.

---

<a id="l70_12"></a>
## 70.12 Spiegalo con parole tue

<a id="e-l70-01"></a>
**Spiegalo con parole tue · E-L70-01** · *risposta aperta*

Scrivi a Marta, in 7–9 righe, che cos'è BGP e perché voi potete avere due provider senza usarlo. Usa le parole annuncio, strada e blocco di indirizzi.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che Internet è fatta di reti di aziende diverse, che si **annunciano** a vicenda quali indirizzi si raggiungono da loro;
- spiega che per farsi raggiungere da due **strade** serve un **blocco** di indirizzi proprio, non uno preso dal provider;
- distingue chi **esce** (voi) da chi deve **essere raggiunto**;
- conclude con la scelta e il suo piccolo prezzo.

**Esempio:** «Internet è fatta di tante reti di aziende diverse. BGP è il modo in cui si passano la voce: "questo blocco di indirizzi si raggiunge da me". Chi ha indirizzi propri può farli annunciare da due provider, e se una strada si interrompe il mondo lo trova dall'altra. Noi gli indirizzi li abbiamo in prestito dal provider: il secondo non può annunciare quelli del primo. Ma il pubblico non ha bisogno di "trovarci": sito, posta e centralino stanno fuori, siamo noi che usciamo a cercarli. Da fuori arrivano solo le nostre VPN, e per quelle accettiamo un limite: puntano alla prima linea. Per uscire bastano due linee e un router che, se la prima non va, usa la seconda. Al massimo, nel momento del cambio, cade una telefonata.»

</details>

---

<a id="l70_r2"></a>
## Riepilogo

- Un **sistema autonomo** (AS) è un insieme di reti sotto una sola gestione; il suo numero è l'**ASN**. Documentazione **64496–64511**, privati **64512–65534**. Dentro l'AS si usa un IGP (OSPF), fra AS si usa **BGP**.
- I vicini BGP si configurano **a mano** e parlano su **TCP 179**. **eBGP** fra AS diversi (distanza 20), **iBGP** nello stesso AS (distanza 200). Lo stato buono è **Established**; `Active` vuol dire «sto ancora provando».
- Si annunciano **prefissi**. Un `/30` del provider non basta per il multihoming: è un pezzo del **suo** blocco, ed è più lungo di **`/24`**, la misura minima che Internet accetta di solito. Servono blocco proprio, ASN e due peering.
- Scelta, in ordine: weight, **local preference** (alta), origine locale, **AS path** (corto), origine, **MED** (basso), eBGP prima di iBGP, spareggi. BGP non conosce banda né latenza.
- In **uscita** decidi tu con la local preference; in **ingresso** puoi solo suggerire, per esempio con il *prepending*.
- `network … mask …` annuncia un prefisso solo se è **esattamente** in tabella (se serve, con una route verso `Null0`).
- **Filtro in uscita** verso tutti i provider: solo i propri prefissi. Senza, diventi un AS di **transito**.
- **RPKI:** le ROA dicono quale AS può originare un prefisso e con quale lunghezza massima.
- Verifica: `show ip bgp summary` (numero = sessione su), `show ip bgp` (`*` valida, `>` migliore), `show ip bgp neighbors … advertised-routes`.
- Chi deve solo **uscire** può usare due linee con default e floating, senza BGP.

---

<a id="l70_v"></a>
## 70.13 Verifica della lezione

Undici domande; le ultime quattro ripassano L37, L45, L22 e L34. Annota la sicurezza, poi controlla nel paragrafo 70.14.

<a id="v-l70-01"></a>
### V-L70-01 · scelta singola

Due router dell'AS 64496 si scambiano le route imparate dai rispettivi provider. Che sessione usano?

- **A.** iBGP
- **B.** eBGP
- **C.** OSPF esterno
- **D.** Nessuna: nello stesso AS non serve

<a id="v-l70-02"></a>
### V-L70-02 · lettura di un output

```
     Network          Next Hop            Metric LocPrf Weight Path
 *    192.0.2.0        198.51.100.6                  100      0 64507 64496 i
 *>                    198.51.100.10                 300      0 64508 64509 64496 i
```

Quale strada è in uso? Perché, se l'altra è più corta?

<a id="v-l70-03"></a>
### V-L70-03 · trova l'errore

In tabella di routing R5 ha `192.0.2.0/26`, `192.0.2.64/26`, `192.0.2.128/26` e `192.0.2.192/26`. Nella configurazione BGP c'è `network 192.0.2.0 mask 255.255.255.0`, la sessione è su, ma il provider non riceve niente. Perché? Scrivi la correzione.

<a id="v-l70-04"></a>
### V-L70-04 · scelta singola

Un router dell'AS 64500 riceve un annuncio con AS path `64501 64500 64496`. Che cosa ne fa?

- **A.** Lo usa, se è il più corto.
- **B.** Lo usa solo come riserva.
- **C.** Lo scarta, perché contiene il proprio ASN.
- **D.** Toglie il proprio numero e lo rimanda.

<a id="v-l70-05"></a>
### V-L70-05 · scelta multipla (più risposte giuste)

Un'azienda con due provider vuole evitare di fare da transito. Quali misure servono allo scopo? Seleziona tutte le risposte corrette.

- **A.** Una prefix-list in uscita verso il primo provider, con i soli prefissi propri.
- **B.** Una prefix-list in uscita verso il secondo provider, con i soli prefissi propri.
- **C.** Una local preference più alta su uno dei due provider.
- **D.** Controllare con `show ip bgp neighbors … advertised-routes` che cosa si annuncia.
- **E.** Una ROA per i propri prefissi.

<a id="v-l70-06"></a>
### V-L70-06 · abbinamento

Abbina l'attributo alla descrizione.

| Attributo | Descrizione |
| --- | --- |
| 1. Local preference | a. suggerimento a un AS vicino: il valore più basso è preferito |
| 2. AS path | b. indirizzo a cui consegnare; se non è raggiungibile, la route non si usa |
| 3. MED | c. scelta interna all'AS: il valore più alto è preferito |
| 4. Next hop | d. elenco degli AS attraversati; serve anche contro gli anelli |

<a id="v-l70-07"></a>
### V-L70-07 · vero o falso, con motivazione

«Se fra due provider preferisco A con la local preference, anche il traffico che arriva da Internet verso di me passerà da A.»

<a id="v-l70-08"></a>
### V-L70-08 · ripasso L37 · scelta singola

R1 ha la default verso A e vuole una default di riserva verso `192.168.10.238`. Quale comando è giusto?

- **A.** `ip route 0.0.0.0 0.0.0.0 192.168.10.238`
- **B.** `ip route 0.0.0.0 255.255.255.255 192.168.10.238 10`
- **C.** `ip route 0.0.0.0 0.0.0.0 192.168.10.238 10`
- **D.** `ip route 192.168.10.238 255.255.255.255 0.0.0.0 10`

<a id="v-l70-09"></a>
### V-L70-09 · ripasso L45 · scenario

La linea A cade e il traffico dell'ufficio passa a B, dove R2 fa il PAT con il proprio indirizzo pubblico. Un lungo download in corso si interrompe. Perché non prosegue da solo sull'altra linea?

<a id="v-l70-10"></a>
### V-L70-10 · ripasso L22 · scelta singola

Una ACL sull'interfaccia verso il provider lascia entrare solo il traffico web di risposta, e la sessione BGP non sale. Quale riga manca, per le connessioni aperte dal provider verso di te (`198.51.100.37`)?

- **A.** `permit udp host 198.51.100.38 host 198.51.100.37 eq 179`
- **B.** `permit tcp host 198.51.100.38 host 198.51.100.37 eq 443`
- **C.** `permit ospf host 198.51.100.38 host 198.51.100.37`
- **D.** `permit tcp host 198.51.100.38 host 198.51.100.37 eq 179`

<a id="v-l70-11"></a>
### V-L70-11 · ripasso L34 · scelta singola

In tabella ci sono `B 203.0.113.0/24 [20/0]` verso A e `O E2 203.0.113.64/26 [110/20]` verso un router interno. Dove va un pacchetto per `203.0.113.80`?

- **A.** Verso A: 20 è più basso di 110.
- **B.** Verso A: BGP vince sempre per le reti di Internet.
- **C.** Verso il router interno: `/26` è più lungo.
- **D.** Metà da una parte e metà dall'altra.

---

<a id="l70_s"></a>
## 70.14 Soluzioni ragionate

<a id="s-v-l70-01"></a>
### Soluzione V-L70-01

**Risposta corretta: A.**

- **A.** Corretta: stesso AS, quindi *internal*.
- **B.** eBGP è fra AS diversi.
- **C.** Non esiste un «OSPF esterno»: OSPF porta dentro route esterne, ma non è questo lo strumento.
- **D.** Senza, ogni router conoscerebbe solo ciò che dice il proprio provider.

Rileggi [70.3](#l70_3).

<a id="s-v-l70-02"></a>
### Soluzione V-L70-02

È in uso quella con `>`, via `198.51.100.10`. Ha local preference **300** contro 100, e la preferenza (passo 2) si guarda prima della lunghezza dell'AS path (passo 4): tre AS battono due. Qualcuno, in quell'AS, l'ha deciso. Rileggi [70.5](#l70_5).

<a id="s-v-l70-03"></a>
### Soluzione V-L70-03

Il comando `network` di BGP annuncia solo un prefisso presente in tabella **con la stessa maschera**. Qui ci sono quattro `/26`, non la `/24`. Correzione: `ip route 192.0.2.0 255.255.255.0 Null0`. La `/24` entra in tabella, viene annunciata, e le quattro `/26`, più lunghe, continuano a portare il traffico. Annunciare le `/26` non servirebbe: sono più lunghe di `/24` e verrebbero scartate. Rileggi [70.6](#l70_6).

<a id="s-v-l70-04"></a>
### Soluzione V-L70-04

**Risposta corretta: C.**

- **A.** La lunghezza si confronta solo fra annunci accettati.
- **B.** Non viene conservato: usarlo creerebbe un anello.
- **C.** Corretta: il proprio numero nel percorso vuol dire che l'annuncio è già passato di qui.
- **D.** Un router non riscrive il percorso degli altri: aggiunge il proprio numero, non lo toglie.

Rileggi [70.5](#l70_5).

<a id="s-v-l70-05"></a>
### Soluzione V-L70-05

**Risposte corrette: A, B, D.**

- **A.** Corretta: il filtro serve verso ciascun provider.
- **B.** Corretta, per lo stesso motivo.
- **C.** Decide da dove **esci**, non che cosa annunci.
- **D.** Corretta: è il controllo che dimostra che il filtro funziona.
- **E.** Protegge i tuoi prefissi da chi li annuncia al posto tuo; non impedisce a te di annunciare quelli degli altri.

Rileggi [70.8](#l70_8).

<a id="s-v-l70-06"></a>
### Soluzione V-L70-06

**1–c, 2–d, 3–a, 4–b.** Rileggi [70.5](#l70_5).

<a id="s-v-l70-07"></a>
### Soluzione V-L70-07

**Falso.** La local preference vale solo **dentro** il tuo AS e decide l'**uscita**. Da dove entra il traffico lo decidono gli altri, guardando i tuoi annunci: puoi influenzarli, per esempio allungando il percorso verso B, ma non obbligarli. Andata e ritorno possono usare linee diverse. Rileggi [70.7](#l70_7).

<a id="s-v-l70-08"></a>
### Soluzione V-L70-08

**Risposta corretta: C.**

- **A.** Distanza 1, uguale alla principale: il router le userebbe tutte e due insieme.
- **B.** La maschera della default è `0.0.0.0`.
- **C.** Corretta: distanza 10, resta in panchina finché la principale è in tabella.
- **D.** È una route verso il solo host `.238`, scritta a rovescio.

Rileggi [37.7 in L37](L37_statiche_ipv4.md#l37_7).

<a id="s-v-l70-09"></a>
### Soluzione V-L70-09

Una connessione TCP è identificata da indirizzi e porte dei due capi. Passando a B, R2 traduce il PC con un **altro** indirizzo pubblico: per il server è uno sconosciuto che manda segmenti di una connessione mai aperta, e li rifiuta. Il programma deve ricominciare. Con un blocco proprio annunciato da entrambe le linee l'indirizzo resterebbe lo stesso. Rileggi [45.4 in L45](L45_nat.md#l45_4) e [70.4](#l70_4).

<a id="s-v-l70-10"></a>
### Soluzione V-L70-10

**Risposta corretta: D.**

- **A.** La porta è giusta, il protocollo no: BGP usa TCP.
- **B.** 443 è HTTPS.
- **C.** OSPF è il protocollo IP 89, e qui non c'entra.
- **D.** Corretta: TCP, porta di destinazione 179.

Se fossi tu ad aprire la connessione, le risposte arriverebbero con la 179 come porta di **origine**: nelle reti vere si permettono tutti e due i casi. Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l70-11"></a>
### Soluzione V-L70-11

**Risposta corretta: C.**

- **A.** La distanza si confronta solo fra prefissi **uguali**.
- **B.** Nessun protocollo vince per principio.
- **C.** Corretta: `203.0.113.64/26` va da `.64` a `.127`, quindi contiene `.80`, ed è il prefisso più lungo.
- **D.** La divisione del carico richiede route allo stesso prefisso, dalla stessa fonte.

Rileggi [34.4 in L34](L34_router_decide.md#l34_4).

---

<a id="l70_k"></a>
## 70.15 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L70-01 | Che cos'è un sistema autonomo? | Un insieme di reti sotto una sola gestione, con un numero (ASN) |
| K-L70-02 | ASN di documentazione e privati (16 bit)? | 64496–64511 e 64512–65534 |
| K-L70-03 | Trasporto e porta di BGP? | TCP 179; i vicini si configurano a mano |
| K-L70-04 | Distanza amministrativa di eBGP e iBGP (Cisco)? | 20 e 200 |
| K-L70-05 | Stato `Active` in `show ip bgp summary`? | La sessione **non** è su: sta ancora provando. Quella buona mostra un numero |
| K-L70-06 | Perché un /30 del provider non basta per due provider con BGP? | È un pezzo del blocco del provider ed è più lungo di /24 |
| K-L70-07 | Local preference e AS path: chi si guarda prima, chi vince? | Prima la local preference (più alta), poi l'AS path (più corto) |
| K-L70-08 | Quando `network X mask Y` di BGP annuncia davvero? | Quando X/Y è esattamente nella tabella di routing |
| K-L70-09 | Come si evita di diventare transito? | Prefix-list in uscita con i soli propri prefissi, verso ogni provider |
| K-L70-10 | Che cosa dice una ROA (RPKI)? | Quale AS può originare un prefisso e con quale lunghezza massima |

---

<a id="l70_f"></a>
## Fonti della lezione

- Y. Rekhter, T. Li, S. Hares (a cura di), *A Border Gateway Protocol 4 (BGP-4)*, RFC 4271, 2006: TCP 179, stati, attributi, processo di scelta.
- G. Huston, *Autonomous System (AS) Number Reservation for Documentation Use*, RFC 5398, 2008; J. Mitchell, *AS Reservation for Private Use*, RFC 6996, 2013.
- J. Arkko e altri, *IPv4 Address Blocks Reserved for Documentation*, RFC 5737, 2010.
- J. Durand, I. Pepelnjak, G. Doering, *BGP Operations and Security*, RFC 7454 (BCP 194), 2015: filtri e lunghezza massima dei prefissi.
- J. Mauch e altri, *Default EBGP Route Propagation Behavior without Policies*, RFC 8212, 2017.
- M. Lepinski, S. Kent, *An Infrastructure to Support Secure Internet Routing*, RFC 6480, 2012; P. Mohapatra e altri, *BGP Prefix Origin Validation*, RFC 6811, 2013.
- RIPE NCC, *YouTube Hijacking: A RIPE NCC RIS case study*, 2008: dirottamento dalle 18:47 alle 21:01 UTC del 24 febbraio.
- Cisco, *IP Routing Configuration Guide* (IOS XE 17.x e Catalyst 9300, 17.17) e nota tecnica *Select BGP Best-path Algorithm*, documento 13753: ordine di scelta, distanze, timer predefiniti 60/180.
- Cisco, *IP Routing Configuration Guide* (IOS XE 17.x), capitolo «Connecting to a Service Provider Using External BGP» (annunci eBGP senza filtri, `bgp safe-ebgp-policy`): <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_irg-external-sp-0.html>.
- Cisco, *Configure a Next Hop IP Address for Static Routes*, documento 118263 (statica con il solo next hop e ricerca ricorsiva).

L'ordine di scelta di T-L70-03 è semplificato. Gli output sono ricostruiti sulla configurazione mostrata e abbreviati con `…`; contatori, tempi e versione della tabella sono d'esempio. La dimensione della tabella di Internet cresce nel tempo. La Clinica Santa Chiara e le altre aziende dei casi sono inventate. Le funzioni di BGP presenti in Packet Tracer dipendono dalla versione.

---

[← Lezione 69 · OSPF multi-area](L69_ospf_multiarea.md) · [Indice](../README.md#indice) · [Lezione 71 · QoS: dare priorità →](L71_qos.md)
