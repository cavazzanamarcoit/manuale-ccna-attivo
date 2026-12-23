<a id="l72"></a>
# Lezione 72 · SD-WAN e sedi moderne

*Parte XI · Oltre l'esame*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 72.5. |
| **Ti serve** | Quaderno e matita. Packet Tracer oggi resta chiuso: non simula l'SD-WAN, e il paragrafo 72.9 ti dice che cosa usare al suo posto. |
| **Prima di questa lezione** | [L59 VPN e IPsec](L59_vpn_ipsec.md#l59) e [L61 Gestire la rete](L61_gestione_rete.md#l61). Utili anche [L66](L66_progetto_finale.md#l66), [L70](L70_bgp.md#l70) e [L71](L71_qos.md#l71). |
| **Esame CCNA v2.0** | **Oltre l'esame.** Le idee di fondo, però, sono quelle di L61: piani separati, controller, overlay. |

**Alla fine di questa lezione saprai:**

1. dire quali sono i **limiti** di una rete fra sedi costruita tunnel per tunnel;
2. distinguere **underlay** e **overlay**;
3. spiegare i quattro piani dell'SD-WAN (gestione, controllo, dati, **orchestrazione**) e chi li svolge in Cisco Catalyst SD-WAN;
4. raccontare che cosa succede quando si accende il router di una sede nuova;
5. leggere una **politica per applicazione** e prevedere quale linea sceglierà;
6. confrontare l'SD-WAN con le VPN che hai già costruito, e dire **quando non conviene**.

---

<a id="l72_1"></a>
## 72.1 Il problema di oggi: cinque sedi

Rossi Gomme va bene. Tanto bene che Marta ha due fogli sulla scrivania: due locali, in due città, per altri **due punti vendita**. Non è ancora deciso, ma i conti li vuole fare prima.

> «Per la terza sede abbiamo scritto il progetto, il tunnel, le ACL, e toccato il router di qui. Per la quarta e la quinta rifacciamo tutto daccapo? E se domani i negozi devono parlarsi fra loro?»

Poi tira fuori il volantino di un fornitore: «SD-WAN: tutte le tue sedi in un clic».

> «Questo è il futuro o è pubblicità?»

Un po' tutte e due. Alla fine di questa lezione saprai risponderle.

<a id="l72_p"></a>
### Prova a indovinare

<a id="p-l72-01"></a>
**Prova a indovinare · P-L72-01** · *previsione*

Una ditta passa all'SD-WAN. Che cosa trasporta i pacchetti da una sede all'altra?

- **A.** Una rete privata nuova, posata dal fornitore dell'SD-WAN.
- **B.** Le stesse linee di prima, per esempio quelle Internet, con sopra dei tunnel.
- **C.** Il controller centrale: ogni pacchetto passa da lui.
- **D.** Il cloud del fornitore, che sostituisce i provider.

<a id="p-l72-02"></a>
**Prova a indovinare · P-L72-02** · *previsione*

Alle 10 di mattina il controller dell'SD-WAN diventa irraggiungibile, per un'ora. I collegamenti Internet delle sedi funzionano. Che cosa succede al gestionale che un negozio usa attraverso il tunnel?

- **A.** Si ferma subito.
- **B.** Funziona, ma senza cifratura.
- **C.** Continua a funzionare come prima.
- **D.** Funziona solo nella sede dove sta il controller.

Le risposte arriveranno nei paragrafi 72.3 e 72.4.

<a id="l72_r"></a>
### Cosa ti serve già sapere

<a id="r-l72-01"></a>
**Controllo lampo · R-L72-01**

In un tunnel IPsec fra due sedi, quali indirizzi vede il provider? E quali vedono i PC?

<details>
<summary>Riscontro</summary>

Il provider vede solo gli indirizzi **pubblici** dei due router, nell'intestazione esterna. I PC usano i loro indirizzi **privati**, che viaggiano cifrati dentro. Rileggi [59.4 in L59](L59_vpn_ipsec.md#l59_4).

</details>

<a id="r-l72-02"></a>
**Controllo lampo · R-L72-02**

Quali sono i tre piani di un apparato di rete, e che cosa fa ciascuno?

<details>
<summary>Riscontro</summary>

Piano dei **dati**: inoltra i pacchetti. Piano di **controllo**: decide le strade (OSPF, per esempio). Piano di **gestione**: è la porta da cui si configura e si osserva (SSH, SNMP). Rileggi [61.3 in L61](L61_gestione_rete.md#l61_3).

</details>

<a id="r-l72-03"></a>
**Controllo lampo · R-L72-03**

Che cosa vuol dire *zero-touch provisioning*?

<details>
<summary>Riscontro</summary>

L'apparato nuovo, collegato alla corrente e a Internet, si presenta **da solo** al suo sistema di gestione e scarica la configurazione preparata per lui. Rileggi [61.5 in L61](L61_gestione_rete.md#l61_5).

</details>

---

<a id="l72_2"></a>
## 72.2 I limiti della WAN tradizionale

La rete fra sedi lontane si chiama **WAN**, come sai da L03. Quella di Marta l'hai costruita tu, ed è fatta bene: un punto-punto con la carrozzeria, la sua VPN di riserva, un tunnel verso Rossi Gomme, OSPF che annuncia le reti. Con tre sedi, funziona e si governa.

I problemi crescono con il numero.

**1. Ogni sede si configura a mano.** Un tunnel ha due capi, quindi una sede nuova vuol dire toccare **almeno due** router, uno dei quali in produzione. Con Ansible (L62) si scrive più in fretta, ma la logica resta: un file per apparato.

**2. I tunnel si moltiplicano.** Se ogni sede deve parlare **direttamente** con tutte le altre (*full mesh*, maglia completa), i collegamenti fra *n* sedi sono:

> n × (n − 1) ÷ 2

<a id="es-l72-01"></a>
**Esempio svolto · ES-L72-01** · quanti tunnel per quante sedi

Cinque sedi, maglia completa. Quanti tunnel, e quanti «capi» da configurare?

1. Ogni sede parla con le altre quattro: 5 × 4 = 20.
2. Così però ogni tunnel è contato due volte, una per capo: 20 ÷ 2 = **10 tunnel**, **20 capi**.

<a id="t-l72-01"></a>
**Tabella 72.1 · T-L72-01** · la maglia completa cresce in fretta

| Sedi | Tunnel | Capi da configurare |
| --- | --- | --- |
| 3 | 3 | 6 |
| 5 | 10 | 20 |
| 10 | 45 | 90 |
| 20 | 190 | 380 |

E se ogni sede ha **due** linee, e le vuoi usare entrambe, i tunnel raddoppiano come minimo.

**Il ragionamento in breve:** le sedi raddoppiano, i tunnel quasi **quadruplicano**. Per questo di solito si ripiega su un disegno **a stella** (*hub-and-spoke*, mozzo e raggi): tutti i tunnel vanno verso la sede centrale. Cinque sedi, quattro tunnel.

**3. La stella allunga la strada.** Se il negozio 4 chiama il negozio 5, il traffico va in officina e torna fuori: due volte sulla stessa linea. Peggio ancora quando **tutta** l'uscita su Internet passa dalla sede centrale, per farla controllare da un solo firewall: un negozio che apre un'applicazione nel cloud fa il giro dall'officina e ritorno. Si chiama *backhaul*.

**4. Il router non sa che cosa trasporta.** OSPF sceglie la strada dal **costo** (L39), uguale per tutti. Se la linea A perde il 3% dei pacchetti ma è accesa, per OSPF va benissimo: le telefonate vanno a scatti, e nessuno cambia strada.

**5. La riserva sta ferma.** Una linea pagata tutto l'anno e usata due giorni: è il *floating* di L37 e L70.

<a id="q-l72-01"></a>
**Ferma e prova · Q-L72-01** · *calcolo*

Una catena ha 8 sedi. Quanti tunnel servono con la maglia completa? E con una stella? Quanti tunnel nuovi richiede, nei due casi, la nona sede?

<details>
<summary>Riscontro</summary>

Maglia completa: 8 × 7 ÷ 2 = **28**. Stella: **7**, uno per ogni sede che non è il centro. La nona sede: **8** tunnel nuovi nella maglia (uno verso ciascuna delle altre), **1** nella stella.

</details>

---

<a id="l72_3"></a>
## 72.3 Due reti, una sopra l'altra

L'idea dell'**SD-WAN** (*Software-Defined WAN*, WAN definita dal software) comincia con una distinzione che in realtà usi già da L59.

- L'**underlay** (la rete «di sotto») è il trasporto vero: le linee dei provider, la fibra, il 4G o il 5G. Il suo unico compito è far arrivare un pacchetto da un indirizzo pubblico a un altro.
- L'**overlay** (la rete «di sopra») è la rete **logica** fra le tue sedi, fatta di tunnel. Qui vivono i tuoi indirizzi privati, le tue regole, le tue strade.

Pensa a una ditta di consegne. Le strade statali le mantiene qualcun altro, e le usano tutti: sono l'underlay. I **giri** dei tuoi furgoni li disegni tu: sono l'overlay. Se una statale è chiusa, cambi il giro; la mappa delle tue consegne resta la stessa.

Ecco la risposta a **P-L72-01**: è la **B**. L'SD-WAN non posa cavi (**A**) e non sostituisce i provider (**D**): usa le linee che ci sono, anche diverse fra loro, e costruisce sopra i tunnel. E i pacchetti vanno da sede a sede senza passare dal controller (**C**), come vedrai fra un attimo. Conseguenza pratica: se tutte le linee di un negozio sono interrotte, **nessuna** SD-WAN lo collega.

<a id="f-l72-01"></a>
**Figura 72.1**

![Due piani sovrapposti. In basso le reti dei provider, con molti router e percorsi intrecciati. In alto cinque sedi: due tunnel esistono oggi, dall'officina alla carrozzeria e dall'officina a Rossi Gomme; gli altri, tratteggiati, sarebbero possibili con l'SD-WAN. Linee verticali collegano ogni sede alla sua linea fisica.](../figure/L72/F-L72-01.svg)

Sotto, le linee dei provider; sopra, la rete logica fra le sedi: gli stessi cinque punti, due mappe diverse. A tratteggio, i tunnel che oggi non esistono.

Fin qui niente di nuovo: anche `Tunnel2` verso Rossi Gomme è un overlay. Nella figura i tunnel di oggi sono i due pieni; quelli tratteggiati completano la maglia, e l'SD-WAN li potrebbe creare da sé. La novità è **chi** costruisce e governa i tunnel.

<a id="q-l72-02"></a>
**Ferma e prova · Q-L72-02** · *classificazione*

Underlay o overlay?

1. La linea in fibra dell'officina, indirizzo `198.51.100.37`.
2. La route per `192.168.30.0/24` che passa dal tunnel.
3. Il router di un provider che sta a metà strada.
4. La regola «le telefonate fra le sedi preferiscono la linea A».

<details>
<summary>Riscontro</summary>

1 **underlay**; 2 **overlay** (rete privata, strada logica); 3 **underlay**; 4 **overlay**: è una tua politica, i provider non ne sanno niente.

</details>

---

<a id="l72_4"></a>
## 72.4 Quattro piani, quattro mestieri

In L61 hai visto che un controller può togliere agli apparati una parte delle decisioni e lasciare loro il lavoro di inoltro. L'SD-WAN porta l'idea fra sedi lontane, e ai tre piani ne aggiunge uno, l'**orchestrazione**: far incontrare e riconoscere i pezzi.

Ogni prodotto lo fa a modo suo. Qui seguiamo quello di Cisco, **Cisco Catalyst SD-WAN**.

<a id="t-l72-02"></a>
**Tabella 72.2 · T-L72-02** · i componenti di Cisco Catalyst SD-WAN

| Piano | Componente | Nome precedente | Che cosa fa |
| --- | --- | --- | --- |
| **Orchestrazione** | **SD-WAN Validator** | vBond | accoglie chi arriva, ne verifica l'identità, gli dice dove trovare gli altri, aiuta chi sta dietro un NAT |
| **Gestione** | **SD-WAN Manager** | vManage | il pannello: configurazioni, politiche, software, statistiche, API |
| **Controllo** | **SD-WAN Controller** | vSmart | distribuisce a tutti strade, chiavi e politiche |
| **Dati** | **router di bordo** (*WAN Edge*) | vEdge / cEdge | sta nella sede: costruisce i tunnel e inoltra il traffico |

I nomi nuovi sono comparsi nel 2023, con le versioni 20.12 e IOS XE 17.12. I vecchi li trovi ancora dappertutto, anche negli output dei comandi: impara **tutte e due** le colonne.

I primi tre sono programmi, di solito ospitati nel cloud dal produttore o da un provider. Ti viene consegnato un indirizzo e un pannello. Nelle sedi c'è solo il quarto: un router che somiglia molto a quelli che conosci. Molti modelli con IOS XE possono lavorare nei due modi, autonomo o SD-WAN; per ogni modello si controlla la tabella di compatibilità.

Un'immagine per ricordarli, l'aeroporto:

- il **Validator** è il banco dei documenti: sei davvero chi dici di essere? Il tuo gate è quello;
- il **Manager** è la direzione: decide orari e regole;
- il **Controller** è la torre: dice a ogni aereo quali rotte usare;
- gli **Edge** sono gli aerei. I passeggeri stanno **solo** qui.

L'analogia ha un limite: senza torre gli aerei non decollano. Nell'SD-WAN invece chi è in volo prosegue. Ecco la risposta a **P-L72-02**: è la **C**. I pacchetti degli utenti vanno **da bordo a bordo**, cifrati, e non toccano mai i tre componenti centrali. Se il Controller non risponde, i router continuano con le ultime strade e chiavi ricevute, per un periodo stabilito (nei prodotti Cisco il valore predefinito è di 12 ore). Quindi niente stop immediato (**A**), la cifratura resta (**B**), e nessuna sede è privilegiata (**D**). Quello che perdi è la possibilità di **cambiare**: niente sedi nuove, niente politiche nuove.

<a id="f-l72-02"></a>
**Figura 72.2**

![In alto i tre componenti centrali dell'SD-WAN: Validator, Manager e Controller. In basso i router di tre sedi, uniti fra loro da tunnel cifrati. I router ricevono dall'alto identità, configurazione, strade e chiavi. I dati degli utenti passano soltanto nei tunnel fra i router, anche quando i componenti centrali non rispondono.](../figure/L72/F-L72-02.svg)

In alto chi decide, in basso chi trasporta: le linee sottili sono di controllo, i tubi spessi portano i dati.

<a id="q-l72-03"></a>
**Ferma e prova · Q-L72-03** · *scelta singola*

Il tecnico vuole cambiare, in una volta sola, i server NTP di tutti i router di bordo. Con quale componente lavora?

- **A.** Manager
- **B.** Validator
- **C.** Controller
- **D.** Con ogni router, in SSH

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: la configurazione è il piano di gestione. Si cambia il modello una volta, e il Manager lo applica a tutti.
- **B.** Il Validator si occupa dell'ingresso e dell'identità, non delle configurazioni.
- **C.** Il Controller distribuisce strade, chiavi e politiche; le impostazioni del router non sono affar suo.
- **D.** È proprio il modo che l'SD-WAN vuole evitare. E una modifica fatta a mano, su un router governato dal Manager, non è permessa o viene sovrascritta.

</details>

---

<a id="l72_5"></a>
## 72.5 La mattina in cui apre il Punto 4

Vediamo i pezzi lavorare insieme. Il router del nuovo negozio è ancora nella scatola. Il tecnico ha già registrato il suo numero di serie e gli ha assegnato un **modello** di configurazione: lo stesso di Rossi Gomme, con altri valori per nome e reti.

1. Qualcuno collega il router alla corrente e alla linea Internet. Il router prende un indirizzo e cerca il **Validator** (nella messa in servizio automatica, un servizio di Cisco gli dice qual è quello della sua azienda).
2. Router e Validator si **autenticano** a vicenda, con i **certificati** (L59). Se il numero di serie non è nell'elenco, finisce qui. Altrimenti il Validator gli dà gli indirizzi di Manager e Controller.
3. Il router si collega al **Manager** e riceve la configurazione.
4. Si collega al **Controller** e, con un protocollo chiamato **OMP** (*Overlay Management Protocol*), gli racconta le proprie reti. Il Controller le comunica agli altri, e a lui racconta le loro.
5. Il router apre i **tunnel IPsec** verso le altre sedi e comincia a misurarli.

Nessuno ha toccato il router dell'officina. È qui la differenza con L59 e L66.

### Tre parole che incontrerai

**OMP** somiglia a un protocollo di routing, ma i router di bordo **non sono vicini fra loro**: ognuno parla solo con il Controller. Con 20 sedi, OSPF in maglia completa vorrebbe 190 adiacenze; qui bastano 20 conversazioni (una per sede, per ogni Controller).

**TLOC** (*Transport Locator*) è il «punto d'attacco» di una sede su **una** linea. È fatto di tre cose: l'indirizzo che identifica il router (**system IP**), il **colore** della linea, e il tipo di incapsulamento (di solito IPsec). L'officina, con due linee, ha due TLOC. Una route OMP dice: «la rete `192.168.30.0/24` sta dietro **questo** TLOC».

**Colore** (*color*) è solo un'etichetta per il tipo di linea, scelta da un elenco: `biz-internet`, `public-internet`, `lte`, `mpls` e altre. Serve a scrivere regole come «la voce su `biz-internet`» senza nominare provider e indirizzi.

> **Sotto il cofano · E IKE?** In L59 ogni coppia di router negoziava le chiavi con IKE. Qui ogni router genera la **propria** chiave e la consegna al Controller, che la distribuisce con OMP agli altri, dentro connessioni già cifrate. Niente negoziazione coppia per coppia: è ciò che rende sopportabili centinaia di tunnel. I dati, poi, viaggiano in IPsec con ESP, come sai già.

**BFD** (*Bidirectional Forwarding Detection*) è il controllo di salute. Dentro **ogni** tunnel i due router si scambiano piccoli pacchetti, di norma **uno al secondo**. Servono a due cose: accorgersi che il tunnel è morto (sette mancati di fila, circa **7 secondi**), e **misurare** perdita, latenza e jitter. Queste tre misure, le stesse di [71.2](L71_qos.md#l71_2), sono il carburante del prossimo paragrafo.

<a id="q-l72-04"></a>
**Ferma e prova · Q-L72-04** · *riordino*

Metti in ordine la messa in servizio di un router di bordo.

- **A.** Riceve la configurazione dal Manager.
- **B.** Apre i tunnel IPsec con le altre sedi.
- **C.** Si autentica con il Validator.
- **D.** Scambia le strade con il Controller, via OMP.

<details>
<summary>Riscontro</summary>

**Ordine corretto: C, A, D, B.**

Identità, configurazione, strade e chiavi, tunnel. I tunnel vengono per ultimi: senza le informazioni del Controller il router non saprebbe verso chi aprirli.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi senza guardare: che differenza c'è fra underlay e overlay? Quali sono i quattro componenti, con i vecchi nomi? Quale dei quattro vede i dati degli utenti?

---

<a id="l72_6"></a>
## 72.6 Scegliere la strada per applicazione

Ecco il vantaggio che si sente. Se una sede ha due linee, e ogni tunnel viene misurato di continuo, si può scrivere una regola così:

> «Le telefonate fra le sedi vanno sulla linea A, **purché** perdita, latenza e jitter stiano dentro l'obiettivo. Altrimenti, su un'altra linea che lo rispetti.»

Si chiama **instradamento in base all'applicazione** (*application-aware routing*). Ha tre ingredienti:

1. **l'applicazione**: riconosciuta da indirizzi, porte, DSCP o dal contenuto, come in [71.4](L71_qos.md#l71_4);
2. la **classe SLA**: i limiti massimi di perdita, latenza e jitter. SLA sta per *Service Level Agreement*, livello di servizio;
3. la **preferenza**: quale colore usare, se più di uno va bene.

<a id="cg-l72-01"></a>
**Caso guidato · CG-L72-01** · quale linea, per chi?

Sono le 10. Fra l'officina e un negozio ci sono due tunnel, misurati così:

| Tunnel | Perdita | Latenza | Jitter |
| --- | --- | --- | --- |
| `biz-internet` | 3% | 18 ms | 12 ms |
| `lte` | 0,2% | 55 ms | 14 ms |

Le politiche:

- **voce**: perdita ≤ 1%, latenza ≤ 150 ms, jitter ≤ 30 ms; preferita `biz-internet`;
- **copia notturna dei file**: nessuna classe SLA; preferita `biz-internet`.

Completa.

1. `biz-internet` rispetta la classe della voce? ____, perché ____.
2. `lte` la rispetta? ____.
3. La voce va quindi su ____.
4. La copia dei file va su ____, perché ____.
5. Con OSPF, e il costo più basso su `biz-internet`, la voce sarebbe andata su ____.

<details>
<summary>Riscontro</summary>

1. **No**: la **perdita** è 3%, oltre l'1%. Latenza e jitter vanno bene, ma i limiti devono essere rispettati **tutti**.
2. **Sì**: 0,2%, 55 ms e 14 ms sono tutti dentro.
3. **`lte`**, anche se la preferita era l'altra e anche se ha una latenza più alta: 55 ms all'orecchio non si sentono, il 3% di perdita sì.
4. **`biz-internet`**: non ha limiti da rispettare, e il tunnel è attivo. TCP rimedia alle perdite, rallentando.
5. **`biz-internet`**: la linea è accesa, e OSPF non guarda le perdite.

</details>

Due applicazioni, due strade, nello stesso istante: con una tabella di routing sola, che guarda la destinazione, non si può fare.

**Quanto è veloce?** Se un tunnel **muore**, se ne accorge BFD in pochi secondi. Se la linea **peggiora soltanto**, la decisione si prende su medie calcolate in un certo tempo: con i valori predefiniti la finestra è lunga, da dieci minuti a un'ora. Si può accorciare, pagando con più cambi di strada e più lavoro per i router. Un dettaglio da chiedere sempre al fornitore che promette cambi «istantanei».

> **Errore tipico · «Con l'SD-WAN la QoS non serve più».** Sono due decisioni diverse. La politica per applicazione sceglie **quale linea**; la QoS decide **chi passa prima** dentro quella linea. Se tutte e due le linee del negozio sono piene, cambiare strada non serve: servono ancora marche, code e shaping (L71), che il Manager può distribuire a tutte le sedi.

<a id="q-l72-05"></a>
**Ferma e prova · Q-L72-05** · *scelta singola*

In un negozio con **una sola** linea si attiva una politica che, per la voce, richiede una perdita massima dell'1%. Un giorno la linea perde il 4%. Che cosa può fare l'SD-WAN?

- **A.** Riparare la linea.
- **B.** Raddoppiare la banda.
- **C.** Mandare la voce attraverso il Controller.
- **D.** Segnalarlo; ma la voce resta su quella linea, perché non ce n'è un'altra.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** L'underlay è del provider.
- **B.** Nessun software aumenta la banda di una linea.
- **C.** Il Controller non trasporta mai i dati degli utenti.
- **D.** Giusto: scegliere richiede almeno due possibilità. Le misure restano preziose per aprire un reclamo con il provider, dati alla mano.

</details>

---

<a id="l72_7"></a>
## 72.7 Uscire su Internet dal negozio

Un tempo le applicazioni stavano nella sede centrale, e far passare tutto da lì aveva senso. Oggi posta, documenti e centralino stanno su Internet. Conviene che ogni negozio esca **direttamente** dalla propria linea: *Direct Internet Access*, **DIA**.

A Rossi Gomme l'hai già fatto, in [66.8](L66_progetto_finale.md#l66_8): il gestionale nel tunnel, il resto fuori con il PAT. Con l'SD-WAN la scelta diventa una politica, **per applicazione**: «le videochiamate escono subito; i siti non classificati passano prima dal controllo centrale».

Il vantaggio è evidente: meno strada, meno traffico sulla linea dell'officina. Il prezzo è meno evidente: **ogni negozio diventa una porta su Internet**, da difendere. Con cinque uscite servono cinque difese, tutte uguali e tutte aggiornate. Ci sono due strade, che si possono combinare:

- mettere le difese nel **router di bordo** (firewall, filtri dei siti), configurate dal Manager;
- mandare il traffico a un servizio di sicurezza **nel cloud**, che lo controlla e lo lascia proseguire.

La seconda, unita all'SD-WAN e venduta come un servizio solo, ha un nome che sentirai spesso: **SASE** (*Secure Access Service Edge*, si legge «sassi»). Dentro ci trovi di solito un filtro per i siti, un firewall nel cloud, un controllo sulle applicazioni e un accesso per chi lavora fuori sede, deciso in base a **chi sei** e non a dove sei collegato (un approccio chiamato *Zero Trust*, «nessuna fiducia in partenza»). È una **categoria** di prodotti, non un protocollo: due offerte SASE possono contenere cose diverse, e si confrontano voce per voce.

**La segmentazione.** I router di bordo tengono separate più reti logiche, che Cisco qui chiama **VPN** con un numero. Attenzione alla parola: non è la VPN di L59, è più simile a una VLAN che attraversa le sedi, con una **tabella di routing propria**. La `VPN 0` è riservata alle linee verso i provider, la `VPN 512` alla gestione, le altre sono tue: per esempio la 10 per il lavoro e la 40 per gli ospiti. Fra l'una e l'altra non si passa, a meno che tu non lo decida.

<a id="q-l72-06"></a>
**Ferma e prova · Q-L72-06** · *scenario*

Il fornitore propone: «Attiviamo l'uscita diretta in tutti i negozi, così il traffico verso il cloud è più veloce». Quale domanda gli fai prima di firmare?

<details>
<summary>Riscontro</summary>

«**Chi controlla** quel traffico, adesso che non passa più dalla sede centrale?» E poi: con quali filtri, aggiornati da chi, e a quale costo per negozio. L'uscita diretta è una buona idea quando la difesa la segue.

</details>

---

<a id="l72_8"></a>
## 72.8 Conviene? Il confronto con L59

<a id="t-l72-03"></a>
**Tabella 72.3 · T-L72-03** · VPN costruite a mano e SD-WAN

| | **VPN di L59 e L66** | **SD-WAN** |
| --- | --- | --- |
| Cifratura dei dati | IPsec | IPsec |
| Chiavi | IKE, per ogni coppia di router | distribuite dal Controller |
| Sede nuova | si configurano **due** capi | si prepara un modello; gli altri lo imparano |
| Scelta della strada | destinazione e costo | anche applicazione e qualità misurata |
| Due linee | di solito una attiva e una ferma | tutte attive |
| Gestione | router per router, o con script | un pannello, con API |
| Costi | nessun abbonamento; su molti router Cisco la licenza di sicurezza per IPsec (`securityk9`), una per router; ore di lavoro | abbonamento per ogni router, da rinnovare alla scadenza (per Cisco dura di solito 3, 5 o 7 anni) |
| Dipendenze | nessuna, oltre ai provider | componenti centrali e contratto con il produttore |
| Competenze | quelle che hai | quelle che hai, **più** il prodotto |

La prima riga è la più importante per Marta: l'SD-WAN **non** è «più cifrata». La sicurezza dei dati in viaggio è dello stesso tipo. Cambia il modo di **governare**.

> **Nel mondo reale · La via di mezzo.** Esiste anche **DMVPN**, una tecnologia Cisco più vecchia: una stella in cui i raggi scoprono gli indirizzi l'uno dell'altro e aprono tunnel diretti solo quando servono. Riduce le righe da scrivere, ma non offre pannello, misure e politiche per applicazione. La trovi in molte reti esistenti.

**La risposta a Marta.** Torni da lei con un foglio solo.

- **Oggi, tre sedi.** Il gestionale sta in officina, quindi basta la **stella**, e la stella c'è già. I negozi non hanno motivo di parlarsi direttamente. La VPN va bene.
- **Con cinque sedi.** Quattro collegamenti verso l'officina, tutti con lo stesso modello di Rossi Gomme: un giorno di lavoro per sede. Si regge ancora, e si regge meglio se le configurazioni nascono da Ansible (L62).
- **Quando ripensarci.** Se i negozi diventassero dieci; se ognuno avesse due linee da sfruttare; se aprire o spostare sedi diventasse abituale; se le applicazioni del cloud diventassero il cuore del lavoro.

«Quindi il volantino?» «È una cosa seria, non un trucco. Ma risolve un problema che non hai ancora.» Marta decide di chiedere comunque **due preventivi**, con il costo su cinque anni, da tenere nella cartella dei nuovi negozi. Intanto le sedi restano collegate come sono.

<a id="ct-l72-01"></a>
**Caso tuo · CT-L72-01** · tre aziende, tre risposte

Per ognuna (tutte inventate), scegli fra **VPN tradizionali** e **SD-WAN** e motiva in due righe.

1. **Studio Peretti**: due uffici, una linea ciascuno, un solo server nel primo.
2. **Farmacie del Lago**: 60 farmacie, due linee ciascuna, applicazioni quasi tutte nel cloud, tre aperture all'anno, due tecnici in tutto.
3. **Molino Serra**: quattro stabilimenti con una linea ciascuno; i tre periferici usano il gestionale della sede centrale. Il proprietario vuole l'SD-WAN «perché è più sicura».

<details>
<summary>Soluzione</summary>

1. **VPN**: un solo tunnel. Con una linea per sede non c'è nessuna strada da scegliere.
2. **SD-WAN**: 60 sedi, doppia linea, uscita diretta verso il cloud, aperture frequenti e pochi tecnici. Ogni vantaggio della tabella 72.3 viene usato. Con la maglia completa sarebbero 60 × 59 ÷ 2 = **1770** coppie di sedi.
3. **VPN**: tre tunnel a stella. La motivazione è sbagliata: i dati sono cifrati con IPsec in tutti e due i casi. Se vuole più sicurezza, i soldi rendono di più altrove: aggiornamenti, MFA, copie di riserva provate.

Se hai risposto in modo diverso, controlla che la tua motivazione citi almeno uno fra: numero di sedi, numero di linee, frequenza dei cambiamenti, dove stanno le applicazioni.

</details>

<a id="q-l72-07"></a>
**Ferma e prova · Q-L72-07** · *vero o falso, con motivazione*

«Passando all'SD-WAN possiamo disdire le linee dei provider.»

<details>
<summary>Riscontro</summary>

**Falso.** L'overlay ha bisogno dell'underlay: senza linee non c'è niente su cui costruire i tunnel. Si può, semmai, sostituire una linea dedicata costosa con una o due linee Internet comuni, accettando che su Internet nessuno garantisce la qualità.

</details>

---

<a id="l72_9"></a>
## 72.9 Dal vivo, sulla carta

Packet Tracer non ha i componenti dell'SD-WAN. Per provarli davvero, cerca «SD-WAN» fra i laboratori **gratuiti su prenotazione** di Cisco DevNet (*Sandbox*): il catalogo cambia, e in quel momento potrebbe non essercene uno. L'alternativa è Cisco Modeling Labs, con immagini e licenze adatte. Le due attività che seguono si fanno con la matita, e allenano la parte che conta.

<a id="a-l72-01"></a>
**Attività · A-L72-01** · leggere un router di bordo

È un esempio costruito: la rete di Marta **se** passasse all'SD-WAN. Sei su `R-GOMME`.

```
R-GOMME# show sdwan control connections
PEER     PEER  PEER          SITE  …
TYPE     PROT  SYSTEM IP     ID    …  LOCAL COLOR   STATE  UPTIME
--------------------------------------------------------------------
vsmart   dtls  10.255.0.3    100   …  biz-internet  up     12:03:11:40
vmanage  dtls  10.255.0.1    100   …  biz-internet  up     12:03:11:38
```

```
R-GOMME# show sdwan bfd sessions
                                                              DETECT  TX
             SITE         REMOTE TLOC      DST PUBLIC         MULTI-  INTERVAL
SYSTEM IP    ID    STATE  COLOR            IP              …  PLIER   (msec)    UPTIME       TRANSITIONS
--------------------------------------------------------------------------------------------------------
10.255.0.11  1     up     biz-internet     198.51.100.37   …  7       1000      12:03:10:02  0
10.255.0.12  1     down   public-internet  198.51.100.201  …  7       1000      NA           4
10.255.0.21  2     up     biz-internet     192.0.2.130     …  7       1000      3:01:22:47   1
```

Rispondi:

1. Quali componenti centrali sono collegati, con i nomi **nuovi**? Perché manca il terzo?
2. A quali sedi e linee corrispondono le tre righe BFD? (L'officina è il sito 1, con R1 sulla linea A e R2 sulla linea B; la carrozzeria è il sito 2.)
3. Rossi Gomme raggiunge ancora l'officina?
4. Il tunnel verso la carrozzeria ti colpisce? Confrontalo con il progetto di L66.
5. Quanto tempo serve perché un tunnel silenzioso venga dichiarato `down`?

<details>
<summary>Che cosa aspettarsi</summary>

1. `vsmart` è il **Controller**, `vmanage` il **Manager**. Il Validator (`vbond`) non c'è perché il router di bordo ci parla solo all'inizio, per farsi riconoscere; poi quella connessione si chiude. Non è un guasto.
2. La prima: officina, `R1`, linea A. La seconda: officina, `R2`, linea B, **giù**, dopo quattro cambi di stato. La terza: carrozzeria, dalla sua linea Internet.
3. **Sì**, attraverso R1: un tunnel su due basta. Ma la riserva non c'è più, e quattro transizioni dicono che la linea B è instabile. Si apre una segnalazione al provider B **prima** che serva.
4. È **diretto**, da negozio a carrozzeria, e nessuno l'ha configurato: la maglia completa è il comportamento predefinito. Nel progetto di L66 quel traffico passava dall'officina. Se non lo vuoi, lo vieti con una politica.
5. 7 × 1000 ms = circa **7 secondi**.

</details>

<a id="a-l72-02"></a>
**Attività · A-L72-02** · le politiche di Marta, su un foglio

Immagina cinque sedi, e in ogni negozio due linee: `biz-internet` (fibra) e `lte` (rete mobile, a consumo). Scrivi una tabella con una riga per applicazione: **gestionale** (sta in officina), **voce** (il centralino è su Internet), **copia serale delle foto** verso l'officina, **Wi-Fi dei clienti**. Le colonne: dove esce (tunnel o Internet diretta), linea preferita, che cosa succede se la preferita non va bene.

**Variante senza istruzioni.** Rifai la tabella per un negozio che, al posto della fibra, ha due linee mobili di due operatori diversi.

<details>
<summary>Che cosa aspettarsi</summary>

Una soluzione ragionevole:

| Applicazione | Uscita | Preferita | Se non va bene |
| --- | --- | --- | --- |
| Gestionale | tunnel verso l'officina | `biz-internet` | passa su `lte`: senza gestionale il negozio si ferma |
| Voce | Internet diretta | `biz-internet`, con limiti di 1%, 150 ms, 30 ms | passa su `lte`: consuma pochissimo (L71) |
| Copia delle foto | tunnel | `biz-internet` | **aspetta**: su una linea a consumo costerebbe troppo |
| Wi-Fi dei clienti | Internet diretta, rete separata | `biz-internet` | si ferma: non è un servizio essenziale |

Il punto da non mancare è l'ultima colonna: quando restano poche risorse, una buona politica dice anche **chi si ferma**. Nota sulla voce: il centralino sta su Internet, quindi non c'è un tunnel da misurare con BFD. Per le applicazioni nel cloud i prodotti usano sonde apposite (in Cisco, *Cloud OnRamp for SaaS*) o una regola più semplice.

Nella variante tutte e due le linee sono a consumo: la copia delle foto va ridotta o spostata, e per la voce conta davvero la misura, perché le due reti mobili cambiano qualità durante il giorno.

</details>

---

<a id="l72_10"></a>
## 72.10 Spiegalo con parole tue

<a id="e-l72-01"></a>
**Spiegalo con parole tue · E-L72-01** · *risposta aperta*

Marta ti chiede: «In due parole: che cos'è questa SD-WAN, e perché non la prendiamo subito?». Rispondile in 6–8 righe, senza sigle non spiegate.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che le linee restano quelle dei provider;
- spiega la regia centrale: le sedi nuove si aggiungono da un pannello;
- cita la scelta della linea in base al tipo di traffico e alla qualità misurata;
- motiva il «non ancora» con i **suoi** numeri, non con un giudizio generico;
- dice quando ripensarci.

**Esempio:** «Oggi ogni collegamento fra le sedi l'ho costruito io, un tunnel cifrato alla volta. Con questa tecnologia i tunnel li crea e li governa un sistema centrale: accendi il router del negozio nuovo e si collega da solo a tutti gli altri. In più misura le linee di continuo, e manda le telefonate su quella che in quel momento va meglio. Le linee, però, restano le stesse e si pagano lo stesso, e in più c'è un abbonamento per ogni sede. Con tre negozi che parlano solo con l'officina non lo sfrutteresti. Se arriviamo a una decina, con due linee ciascuno, ne riparliamo: i preventivi li abbiamo già.»

</details>

---

<a id="l72_r2"></a>
## Riepilogo

- Una WAN fatta a mano ha limiti che crescono con le sedi: configurazione router per router, **n(n−1)/2** tunnel in maglia completa, giri lunghi nella stella, strade scelte senza guardare l'applicazione, riserve ferme.
- **Underlay**: le linee dei provider. **Overlay**: la rete logica di tunnel, tua. L'SD-WAN governa la seconda e non può fare a meno della prima.
- Cisco Catalyst SD-WAN: **Validator** (vBond, orchestrazione), **Manager** (vManage, gestione), **Controller** (vSmart, controllo), **router di bordo** (dati).
- I dati degli utenti vanno **da bordo a bordo**. Se i componenti centrali non rispondono, il traffico continua; non si può però cambiare niente.
- Una sede nuova: identità, configurazione, strade e chiavi con **OMP**, tunnel IPsec misurati da **BFD**. Un **TLOC** è system IP + colore + incapsulamento.
- **Instradamento per applicazione**: ogni traffico usa una linea che rispetta la sua **classe SLA**. Non sostituisce la QoS: una sceglie la strada, l'altra l'ordine in coda.
- **DIA**: uscita diretta su Internet dalla sede, con la difesa che deve seguirla. **SASE**: SD-WAN e sicurezza dal cloud, come servizio.
- Conviene con molte sedi, più linee, cambiamenti frequenti, applicazioni nel cloud. Con poche sedi a stella, le VPN di L59 bastano, e la cifratura è IPsec in entrambi i casi.

---

<a id="l72_v"></a>
## 72.11 Verifica della lezione

Undici domande; le ultime quattro ripassano L59, L61, L39 e L70. Annota la sicurezza, poi controlla nel paragrafo 72.12.

<a id="v-l72-01"></a>
### V-L72-01 · calcolo

Un'azienda ha 12 sedi in maglia completa. Quanti tunnel? Quanti tunnel in più servono per aggiungere la tredicesima?

<a id="v-l72-02"></a>
### V-L72-02 · abbinamento

| Componente | Compito |
| --- | --- |
| 1. Validator | a. distribuisce strade, chiavi e politiche con OMP |
| 2. Manager | b. inoltra e cifra il traffico della sede |
| 3. Controller | c. verifica l'identità di chi entra e lo presenta agli altri |
| 4. Router di bordo | d. offre il pannello per configurare e osservare |

<a id="v-l72-03"></a>
### V-L72-03 · scelta singola

Quale affermazione descrive l'overlay?

- **A.** È la rete logica di tunnel fra le sedi, sopra le linee dei provider.
- **B.** È la fibra del provider principale.
- **C.** È la linea di riserva, usata quando la prima si guasta.
- **D.** È il collegamento fra il tecnico e il Manager.

<a id="v-l72-04"></a>
### V-L72-04 · scelta multipla (più risposte giuste)

Un tunnel ha 0,5% di perdita, 170 ms di latenza e 10 ms di jitter. La classe SLA della voce ammette 1%, 150 ms e 30 ms. Un secondo tunnel ha 0,8%, 60 ms e 25 ms. Quali affermazioni sono vere? Seleziona tutte le risposte corrette.

- **A.** Il primo tunnel non rispetta la classe, per la latenza.
- **B.** Il secondo tunnel rispetta la classe.
- **C.** Il primo è da preferire, perché perde di meno.
- **D.** La voce va sul secondo tunnel.
- **E.** Il primo tunnel viene spento per tutte le applicazioni.

<a id="v-l72-05"></a>
### V-L72-05 · trova l'errore

Un collega scrive nella relazione: «Con l'SD-WAN tutto il traffico fra le sedi passa dal Controller, che lo decifra, lo controlla e lo inoltra. Il Controller va quindi dimensionato per la somma delle linee.» Correggi.

<a id="v-l72-06"></a>
### V-L72-06 · scelta singola

Da quali tre elementi è identificato un TLOC?

- **A.** Indirizzo MAC, VLAN, numero di porta
- **B.** AS, router ID, costo
- **C.** Nome della sede, provider, banda
- **D.** System IP, colore, incapsulamento

<a id="v-l72-07"></a>
### V-L72-07 · risposta aperta

Un negozio ha due linee, tutte e due piene nelle ore di punta, e le telefonate vanno a scatti. Perché l'instradamento per applicazione da solo non basta? Che cosa aggiungi?

<a id="v-l72-08"></a>
### V-L72-08 · ripasso L59 · scelta singola

Il traffico del gestionale viaggia in una VPN IPsec con ESP in modalità tunnel. Che cosa vede chi intercetta i pacchetti a metà strada, su Internet?

- **A.** Gli indirizzi privati dei PC e il contenuto.
- **B.** Gli indirizzi privati dei PC, ma non il contenuto.
- **C.** Solo gli indirizzi pubblici dei due router, e dati cifrati.
- **D.** Niente: i pacchetti in un tunnel sono invisibili.

<a id="v-l72-09"></a>
### V-L72-09 · ripasso L61 · scelta singola

Uno script chiede al Manager, con una richiesta HTTPS, l'elenco delle sedi, e riceve JSON. Come si chiama quel tipo di interfaccia?

- **A.** Northbound
- **B.** Southbound
- **C.** Underlay
- **D.** Console

<a id="v-l72-10"></a>
### V-L72-10 · ripasso L39 · vero o falso, con motivazione

«Se un collegamento perde il 3% dei pacchetti, OSPF ne alza il costo e sposta il traffico.»

<a id="v-l72-11"></a>
### V-L72-11 · ripasso L70 · scenario

L'officina ha due linee, A e B. Un collega dice: «Con l'SD-WAN avremmo due provider attivi per i tunnel, quindi ci serve BGP». Ha ragione?

---

<a id="l72_s"></a>
## 72.12 Soluzioni ragionate

<a id="s-v-l72-01"></a>
### Soluzione V-L72-01

12 × 11 ÷ 2 = **66** tunnel. La tredicesima ne richiede **12** in più, uno verso ogni sede esistente (13 × 12 ÷ 2 = 78, cioè 66 + 12). Rileggi [72.2](#l72_2).

<a id="s-v-l72-02"></a>
### Soluzione V-L72-02

**1–c, 2–d, 3–a, 4–b.** Rileggi [72.4](#l72_4).

<a id="s-v-l72-03"></a>
### Soluzione V-L72-03

**Risposta corretta: A.**

- **A.** Corretta.
- **B.** La fibra è underlay.
- **C.** Anche la linea di riserva è underlay; l'overlay può usare tutte e due le linee insieme.
- **D.** È traffico di gestione.

Rileggi [72.3](#l72_3).

<a id="s-v-l72-04"></a>
### Soluzione V-L72-04

**Risposte corrette: A, B, D.**

- **A.** Corretta: 170 ms supera 150.
- **B.** Corretta: 0,8%, 60 ms e 25 ms sono tutti entro i limiti.
- **C.** Basta un limite superato per uscire dalla classe; la perdita più bassa non compensa.
- **D.** Corretta: è l'unico che rispetta la classe.
- **E.** Resta attivo: le applicazioni con limiti diversi, o senza limiti, possono usarlo.

Rileggi [72.6](#l72_6).

<a id="s-v-l72-05"></a>
### Soluzione V-L72-05

Il Controller lavora nel piano di **controllo**: distribuisce strade, chiavi e politiche. I dati degli utenti viaggiano cifrati **da router di bordo a router di bordo**, e il Controller non li vede. Si dimensiona quindi sul numero di sedi e di strade, non sulla banda; a reggere la cifratura devono essere i router di bordo. Rileggi [72.4](#l72_4).

<a id="s-v-l72-06"></a>
### Soluzione V-L72-06

**Risposta corretta: D.**

- **A.** Sono elementi di livello 2 di una rete locale.
- **B.** Appartengono a BGP e a OSPF.
- **C.** Sono informazioni utili nel quaderno, non un identificatore del protocollo.
- **D.** Corretta: chi è il router, su quale linea, con quale tipo di tunnel.

Rileggi [72.5](#l72_5).

<a id="s-v-l72-07"></a>
### Soluzione V-L72-07

Può solo scegliere **fra** le linee, e qui nessuna delle due è libera: le perdite e il ritardo ci sono su entrambe. Serve la **QoS** su ogni linea: shaping poco sotto la velocità reale e coda a priorità per la voce. Se sono piene tutto il giorno, serve anche più banda o meno traffico. Rileggi l'errore tipico in [72.6](#l72_6) e [71.7 in L71](L71_qos.md#l71_7).

<a id="s-v-l72-08"></a>
### Soluzione V-L72-08

**Risposta corretta: C.**

- **A.** Succederebbe con un tunnel senza cifratura, come GRE da solo.
- **B.** In modalità tunnel è cifrata anche l'intestazione originale, con gli indirizzi dei PC.
- **C.** Corretta.
- **D.** I pacchetti si vedono, e se ne possono contare quantità e orari: è il contenuto a essere illeggibile.

Rileggi [59.4 in L59](L59_vpn_ipsec.md#l59_4).

<a id="s-v-l72-09"></a>
### Soluzione V-L72-09

**Risposta corretta: A.**

- **A.** Corretta: applicazione verso controller, di solito REST con JSON.
- **B.** La southbound sta fra il controller e gli apparati.
- **C.** L'underlay è il trasporto, non un'interfaccia per i programmi.
- **D.** La console è l'accesso fisico al singolo apparato.

Rileggi [61.4 in L61](L61_gestione_rete.md#l61_4).

<a id="s-v-l72-10"></a>
### Soluzione V-L72-10

**Falso.** Il costo di OSPF dipende dalla **banda** configurata o da un valore scritto a mano, non dalla qualità misurata. Finché passa abbastanza Hello da non far scadere il *dead interval*, il vicinato resta in piedi e la strada non cambia. È uno dei limiti elencati in 72.2. Rileggi [39.3 in L39](L39_ospf.md#l39_3) e [39.5](L39_ospf.md#l39_5).

<a id="s-v-l72-11"></a>
### Soluzione V-L72-11

**No.** I tunnel partono da ciascuna linea con l'indirizzo pubblico di quella linea, e per farlo bastano due indirizzi e una default per provider. BGP serve a chi annuncia a Internet un **proprio** blocco di indirizzi, raggiungibile da entrambi i provider: l'officina non ne ha e non ospita servizi pubblici. Rileggi [70.11 in L70](L70_bgp.md#l70_11).

---

<a id="l72_k"></a>
## 72.13 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L72-01 | Tunnel in maglia completa fra n sedi? | n(n−1)/2: 5 sedi 10, 20 sedi 190 |
| K-L72-02 | Underlay e overlay? | Le linee dei provider; la rete logica di tunnel costruita sopra |
| K-L72-03 | Chi è il Validator (vBond)? | Orchestrazione: autentica chi entra e lo presenta agli altri |
| K-L72-04 | Chi è il Manager (vManage)? | Gestione: pannello, modelli, software, statistiche, API |
| K-L72-05 | Chi è il Controller (vSmart)? | Controllo: distribuisce strade, chiavi e politiche con OMP |
| K-L72-06 | Dove passano i dati degli utenti? | Solo fra i router di bordo, in IPsec; mai dai componenti centrali |
| K-L72-07 | Che cos'è un TLOC? | System IP + colore + incapsulamento: l'attacco di una sede a una linea |
| K-L72-08 | A che cosa serve BFD nei tunnel? | A scoprire i guasti (circa 7 s) e a misurare perdita, latenza, jitter |
| K-L72-09 | Classe SLA? | I limiti di perdita, latenza e jitter che una linea deve rispettare per un'applicazione |
| K-L72-10 | DIA e SASE? | Uscita diretta su Internet dalla sede; SD-WAN e sicurezza dal cloud come servizio unico |
| K-L72-11 | Quando conviene l'SD-WAN? | Molte sedi, più linee, cambiamenti frequenti, applicazioni nel cloud |

---

<a id="l72_f"></a>
## Fonti della lezione

- Cisco, *Cisco Catalyst SD-WAN Terminologies* (nomi attuali e precedenti dei componenti): `https://www.cisco.com/c/en/us/td/docs/routers/sdwan/terminology/sd-wan-terminologies.html`, consultata il 20/12/2026.
- Cisco, *Cisco Catalyst SD-WAN Getting Started Guide* e *Design Guide* (messa in servizio, OMP, TLOC, colori, VPN 0 e 512, ripresa dopo la perdita dei Controller).
- Cisco, *Understand BFD Protocol Relationship with App-Aware Routing* (Hello ogni secondo, finestre di dieci minuti, moltiplicatore 6), documento 221604. Moltiplicatore BFD predefinito per colore, 7: documentazione Cisco *Network as Code*, modello BFD.
- Cisco, *Policies Configuration Guide, Cisco IOS XE Catalyst SD-WAN Release 17.x* (*application-aware routing*, classi SLA) e *Cloud OnRamp Configuration Guide*, stessa versione.
- Cisco, *Policies Configuration Guide for vEdge Routers, Releases 19.1, 19.2, and 19.3*, capitolo «Data Policy» (preferire un colore senza classe SLA): <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/vedge/policies-book/data-policies.html>.
- NIST, SP 800-207, *Zero Trust Architecture*, 2020.
- Costi della Tabella 72.3: Cisco, *Cisco 1000 Series Integrated Services Routers Ordering Guide* (IPsec nel pacchetto di sicurezza, non in quello base): <https://www.cisco.com/c/en/us/products/collateral/routers/1000-series-integrated-services-routers-isr/1kseries-integrated-services-routers-guide.html>; Cisco, *Cisco DNA Software for SD-WAN and Routing Ordering Guide* (durate di 3, 5 e 7 anni): <https://www.cisco.com/c/en/us/products/collateral/software/dna-subscription-routing/guide-c07-740642.html>.

Gli output di 72.9 sono ricostruiti, con le colonne ridotte, e descrivono una rete ipotetica. I due punti vendita in programma, lo Studio Peretti, le Farmacie del Lago e il Molino Serra sono inventati. Nomi dei prodotti, licenze e modelli compatibili cambiano spesso: vanno riverificati prima della pubblicazione.

---

[← Lezione 71 · QoS: dare priorità](L71_qos.md) · [Indice](../README.md#indice) · [Lezione 73 · Sicurezza oltre le ACL →](L73_sicurezza_avanzata.md)
