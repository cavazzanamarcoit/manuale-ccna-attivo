<a id="L71"></a>
# Lezione 71 · QoS: dare priorità

*Parte XI · Oltre l'esame*

| | |
| --- | --- |
| **Durata** | Circa due ore. La pausa naturale è dopo il paragrafo 71.5. |
| **Ti serve** | Quaderno, il terminale del tuo computer e Packet Tracer (file `L71_qos_wan.pkt`). |
| **Prima di questa lezione** | [L22 TCP e UDP](L22_tcp_udp.md#L22) (chi soffre quando la linea è piena) e [L29 Il bordo della rete](L29_bordo_rete.md#L29) (voice VLAN e PCP). Utili anche [L06](L06_velocita_e_misure.md#L06) e [L56](L56_acl_estese.md#L56). |
| **Esame CCNA v2.0** | **Oltre l'esame.** La QoS non è un obiettivo del programma; nel lavoro la incontri ovunque ci siano telefoni. |

**Alla fine di questa lezione saprai:**

1. distinguere **ritardo**, **jitter** e **perdita** e dire quali valori servono a una telefonata;
2. spiegare che cosa la QoS **fa** e che cosa **non può** fare;
3. classificare e **marcare** il traffico con **CoS** e **DSCP**, e decidere di chi **fidarti**;
4. spiegare la coda a priorità (**LLQ**), le code con banda garantita (**CBWFQ**) e la differenza fra **policing** e **shaping**;
5. leggere e scrivere una politica con `class-map`, `policy-map` e `service-policy`;
6. dire perché in **download** la priorità non basta, e che cosa si può fare.

---

<a id="L71_1"></a>
## 71.1 Il problema di oggi: «la sento a scatti»

Da quando il centralino sta su Internet, i telefoni dell'officina funzionano bene. Quasi sempre. Da un paio di settimane, la mattina, qualche cliente interrompe Marta:

> «Signora, la sento a scatti. Può ripetere?»

Marta, dall'altra parte, sente **benissimo**. E le capita sempre fra le nove e le undici.

Tu hai già un sospetto, perché il sintomo è lo specchio di quello di [22.6](L22_tcp_udp.md#L22_6): là soffriva ciò che **arrivava**, qui soffre ciò che **parte**. Guardi i grafici dell'interfaccia di `R1-OFFICINA` verso il provider (L47) e trovi la conferma: in quella fascia l'upload è inchiodato a **20 Mbit/s**, il massimo della linea.

Chi lo riempie? Luca. Ogni mattina la carrozzeria carica sul portale dell'assicurazione i video delle auto da riparare, e la carrozzeria esce su Internet attraverso R1. Luca non sta facendo niente di male: è il suo lavoro.

«Spostiamo i video alla sera?» «No: il perito li guarda alle undici.» E la seconda linea di L70 è una riserva: il giorno in cui servisse, l'ingorgo si sposterebbe lì. Questa volta bisogna decidere **chi passa prima**.

<a id="L71_P"></a>
### Prova a indovinare

<a id="P-L71-01"></a>
**Prova a indovinare · P-L71-01** · *previsione*

Su R1 attivi una politica che dà la precedenza alla voce. Che cosa succede ai video di Luca, mentre Marta telefona?

- **A.** Si fermano finché la telefonata non finisce.
- **B.** Arrivano tutti, appena un po' più lentamente.
- **C.** Vanno alla stessa velocità di prima: la QoS aumenta la banda disponibile.
- **D.** Arrivano con qualche pezzo mancante.

<a id="P-L71-02"></a>
**Prova a indovinare · P-L71-02** · *previsione*

Un altro giorno è il **download** a essere pieno, e la voce del cliente arriva a Marta a scatti. Dove si trova la coda in cui i pacchetti della voce restano bloccati?

- **A.** In `R1-OFFICINA`, sulla porta verso il provider.
- **B.** Nello switch dell'ufficio.
- **C.** Negli apparati del provider, prima della linea.
- **D.** Nel telefono di Marta.

Le risposte arriveranno nei paragrafi 71.6 e 71.9.

<a id="L71_R"></a>
### Cosa ti serve già sapere

<a id="R-L71-01"></a>
**Controllo lampo · R-L71-01**

La linea è piena e qualche pacchetto viene scartato. Come reagisce TCP? E un flusso UDP come la voce?

<details>
<summary>Riscontro</summary>

TCP **rispedisce** ciò che manca e **rallenta**. UDP non fa nessuna delle due cose: il pezzo perso resta perso e il flusso continua alla stessa velocità. Rileggi [22.6 in L22](L22_tcp_udp.md#L22_6).

</details>

<a id="R-L71-02"></a>
**Controllo lampo · R-L71-02**

Sulla porta di una scrivania, con che cosa il telefono segnala allo switch che i suoi frame sono importanti?

<details>
<summary>Riscontro</summary>

Con il campo **PCP** dell'etichetta 802.1Q, di solito al valore **5**. Il telefono etichetta i frame con la VLAN voce; il PC no. Rileggi [29.4 in L29](L29_bordo_rete.md#L29_4).

</details>

<a id="R-L71-03"></a>
**Controllo lampo · R-L71-03**

Che differenza c'è fra banda e latenza? Che cosa succede alla latenza quando il tubo è pieno?

<details>
<summary>Riscontro</summary>

La banda è quanti bit passano al secondo, la latenza quanto tempo impiega un messaggio. Quando il collegamento è pieno i pacchetti fanno la **coda**, e il tempo in coda si aggiunge alla latenza. Rileggi [6.5 in L06](L06_velocita_e_misure.md#L06_5).

</details>

---

<a id="L71_2"></a>
## 71.2 Di che cosa soffre una telefonata

Un telefono IP taglia la voce in fettine da **20 millisecondi** e ne spedisce una per pacchetto: 50 pacchetti al secondo, in UDP (il protocollo si chiama **RTP**). Dall'altra parte il telefono le ricuce. Tre cose possono rovinare il risultato.

- **Ritardo** (*delay*): quanto ci mette la fettina ad arrivare. Se è troppo, i due si parlano sopra, come nei collegamenti via satellite.
- **Jitter**: quanto **varia** il ritardo da un pacchetto all'altro. Se le fettine partono ogni 20 ms ma arrivano a ondate, il telefono non sa più quando suonarle. Per difendersi tiene una piccola scorta (il *jitter buffer*), che però aggiunge ritardo.
- **Perdita** (*loss*): le fettine che non arrivano, o che arrivano troppo tardi per essere suonate. Una ogni tanto si maschera, molte si sentono come «scatti».

<a id="T-L71-01"></a>
**Tabella 71.1 · T-L71-01** · obiettivi per la voce, in **una** direzione

| Grandezza | Obiettivo | Da dove viene |
| --- | --- | --- |
| Ritardo | fino a **150 ms** | obiettivo classico, dalle prime edizioni di ITU-T G.114: sotto questa soglia la maggior parte delle conversazioni non ne risente; l'edizione attuale fissa **400 ms** come limite per progettare una rete |
| Jitter | fino a circa **30 ms** | guide di progetto Cisco |
| Perdita | fino a circa **1%** | guide di progetto Cisco |

Attenzione: il ping misura **andata e ritorno**. Un ping da 200 ms corrisponde, all'incirca, a 100 ms in una direzione.

**Quanta banda serve?** Pochissima. Con il codec G.711, il più semplice, ogni fettina contiene 160 byte di voce. Si aggiungono 12 byte di RTP, 8 di UDP, 20 di IP: 200 byte. Con i 18 byte di Ethernet (L11) fanno **218 byte**, 50 volte al secondo:

> 218 × 8 × 50 = 87 200 bit/s, circa **87 kbit/s** per direzione.

Su una linea da 20 Mbit/s è meno dello **0,5%**. La voce non chiede spazio: chiede di **non aspettare**.

<a id="ES-L71-01"></a>
**Esempio svolto · ES-L71-01** · quanto aspetta una fettina di voce

Alle 9:30 nella coda in uscita ci sono già 500 pacchetti dei video di Luca, da 1500 byte l'uno. Arriva una fettina della voce di Marta e si mette in fondo. La linea va a 20 Mbit/s.

1. Bit davanti a lei: 500 × 1500 × 8 = 6 000 000 bit.
2. Tempo per smaltirli: 6 000 000 ÷ 20 000 000 = 0,3 s = **300 ms**.
3. Il doppio dell'obiettivo, e la fettina non è ancora partita.

Ora falla passare **davanti** a tutti. Al massimo aspetta che finisca il pacchetto già in trasmissione: 1500 × 8 ÷ 20 000 000 = **0,6 ms**.

Da 300 a 0,6 millisecondi, con la **stessa** linea.

**Il ragionamento in breve:** ritardo in coda = bit che hai davanti ÷ velocità della linea. Per la voce non si allarga la strada: si cambia il posto in fila.

<a id="Q-L71-01"></a>
**Ferma e prova · Q-L71-01** · *scelta singola*

Le fettine partono ogni 20 ms. Al telefono di destinazione arrivano a distanza di 20, 21, 70, 3 e 6 ms l'una dall'altra; nessuna manca. Di che cosa soffre soprattutto questa telefonata?

- **A.** Di perdita
- **B.** Di ritardo costante
- **C.** Di poca banda
- **D.** Di jitter

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Arrivano tutte; alcune, però, potrebbero arrivare troppo tardi per essere suonate.
- **B.** Un ritardo costante lascerebbe gli intervalli tutti uguali.
- **C.** Con poca banda la coda crescerebbe sempre; qui dopo l'ingorgo le fettine arrivano ravvicinate.
- **D.** Giusto: gli intervalli dovrebbero essere tutti vicini a 20 ms, e invece oscillano fra 3 e 70.

</details>

---

<a id="L71_3"></a>
## 71.3 Che cosa fa la QoS, e che cosa non fa

La **qualità del servizio** (*Quality of Service*, **QoS**) è l'insieme delle tecniche con cui un apparato tratta **diversamente** traffici diversi. Entra in gioco solo quando c'è una **coda**: se la linea è libera, ogni pacchetto parte subito e non c'è niente da decidere.

> La QoS **non crea banda**. Decide chi aspetta e chi viene scartato **quando la banda non basta**. Se qualcuno guadagna, qualcun altro cede.

Pensa al pronto soccorso. Il triage non aumenta i medici: decide l'ordine. Chi ha un infarto entra subito, chi ha una caviglia gonfia aspetta un po' di più. Ma se i medici sono troppo pochi **tutto il giorno**, il triage non basta: ne servono altri.

Il lavoro si fa in quattro mosse, che sono anche l'indice delle prossime pagine:

1. **classificare**: riconoscere di che traffico si tratta;
2. **marcare**: scriverlo sul pacchetto, così gli apparati successivi non devono rifare l'esame;
3. **accodare**: mettere ogni classe nella sua coda, e servirle secondo le regole;
4. **limitare**: mettere un tetto, scartando (*policing*) o rallentando (*shaping*).

> **Nel mondo reale · Tre scelte possibili.** Non fare niente si chiama **best effort**, «al meglio che si può»: è Internet, dove tutti sono uguali. Prenotare in anticipo la banda per ogni telefonata si chiama **IntServ** e fuori da pochi casi non si usa: ogni router dovrebbe ricordarsi ogni chiamata. Marcare i pacchetti in poche **classi** e trattarle in modo diverso a ogni salto è **DiffServ**, quello che fanno quasi tutte le reti aziendali e che fai oggi.

---

<a id="L71_4"></a>
## 71.4 Classificare e marcare

**Classificare** vuol dire guardare il pacchetto e rispondere: «questo che cos'è?». Si può decidere dalla VLAN, dagli indirizzi, dalle porte TCP e UDP, da un'ACL, o dal contenuto riconosciuto da una funzione apposita (su Cisco si chiama **NBAR**). È un lavoro che costa, quindi si fa **una volta sola**, il più vicino possibile a chi manda. Poi si **marca**.

La marca può stare in due posti.

- **Nel frame**, livello 2: sono i 3 bit **PCP** dell'etichetta 802.1Q, che conosci da [28.3](L28_trunk.md#L28_3). In QoS si chiamano **CoS** (*Class of Service*), da 0 a 7. Limite: esistono solo dove c'è l'etichetta, e spariscono quando un router toglie il frame.
- **Nel pacchetto IP**, livello 3: sono i 6 bit **DSCP** (*Differentiated Services Code Point*), da 0 a 63, nell'intestazione. Viaggiano con il pacchetto **attraverso i router**. È la marca che conta.

<a id="F-L71-01"></a>
**Figura 71.1**

![Frame Ethernet con etichetta 802.1Q. Nell'etichetta tre bit, il CoS, valgono 5. Nell'intestazione IP sei bit, il DSCP, valgono 46. Dopo il passaggio in un router l'etichetta non c'è più, il DSCP sì.](../figure/L71/F-L71-01.svg)

Due marche in due posti: il CoS nell'etichetta del frame, il DSCP nell'intestazione IP.

### I nomi dei valori DSCP

Nessuno usa i numeri nudi: i valori hanno dei nomi, che dicono come trattare il pacchetto.

<a id="T-L71-02"></a>
**Tabella 71.2 · T-L71-02** · i valori DSCP da conoscere

| Nome | DSCP | Bit | Uso tipico |
| --- | --- | --- | --- |
| **EF** (*Expedited Forwarding*, inoltro accelerato) | **46** | `101110` | la voce |
| **AF41** | 34 | `100010` | videochiamate |
| **AF31** | 26 | `011010` | applicazioni importanti |
| **AF21** | 18 | `010010` | dati transazionali |
| **AF11** | 10 | `001010` | trasferimenti grandi |
| **CS3** | 24 | `011000` | segnalazione delle chiamate |
| **CS6** | 48 | `110000` | protocolli di routing, come OSPF |
| **CS1** | 8 | `001000` | traffico di scarto, meno di tutti |
| **BE** (*best effort*), o CS0 | **0** | `000000` | tutto il resto: il valore predefinito |

Due regole per ricostruirli:

- **CSn** (*Class Selector*): DSCP = **8 × n**. CS3 = 24. Servono anche a restare compatibili con i vecchi sistemi a 3 bit.
- **AFxy** (*Assured Forwarding*, inoltro assicurato): DSCP = **8 × x + 2 × y**. La `x`, da 1 a 4, è la **classe** (in quale coda); la `y`, da 1 a 3, è la **propensione allo scarto**. Dentro la stessa classe, se la coda è gestita per tenerne conto, AF43 viene buttato prima di AF41.

La voce è marcata in due modi coerenti: **CoS 5** nel frame, **DSCP EF** nel pacchetto.

<a id="CG-L71-01"></a>
**Caso guidato · CG-L71-01** · dal nome al numero

Completa, usando le due regole.

1. CS5 = 8 × ____ = ____.
2. AF33 = 8 × ____ + 2 × ____ = ____.
3. Un pacchetto ha DSCP 20. 20 = 8 × ____ + 2 × ____: si chiama AF____.
4. EF vale 46. In una cattura leggi l'intero byte, DSCP più i due bit ECN a zero: il valore è 46 × ____ = ____, in esadecimale `0x____`.

<details>
<summary>Riscontro</summary>

1. 8 × **5** = **40**.
2. 8 × **3** + 2 × **3** = **30**.
3. 8 × **2** + 2 × **2** = 20: **AF22**.
4. Due bit in più a destra vogliono dire moltiplicare per **4**: 46 × 4 = **184**, cioè `0xB8`. È il valore che trovi spesso nelle catture, nel campo che un tempo si chiamava ToS.

</details>

<a id="Q-L71-02"></a>
**Ferma e prova · Q-L71-02** · *scelta singola*

Immagina che in carrozzeria ci sia un telefono IP, e che un telefono dell'ufficio lo chiami. Il pacchetto attraversa `R1-OFFICINA` e `R-CARROZZERIA`. Quale marca legge ancora R-CARROZZERIA?

- **A.** Il CoS 5 messo dal telefono.
- **B.** Il DSCP 46.
- **C.** Tutte e due.
- **D.** Nessuna: il primo router azzera tutto.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Il CoS sta nell'etichetta 802.1Q, che R1 toglie; sul punto-punto i frame non hanno etichetta.
- **B.** Giusto: il DSCP sta nell'intestazione IP e viaggia da un capo all'altro.
- **C.** Il CoS si è fermato al primo router.
- **D.** Un router Cisco, se non gli dici niente, lascia il DSCP com'è.

</details>

---

<a id="L71_5"></a>
## 71.5 Di chi ti fidi?

Se bastasse scrivere 46 per passare davanti, chiunque lo scriverebbe. Un programma sul PC può marcare i propri download come voce. Per questo si decide dove sta il **confine di fiducia** (*trust boundary*): il punto oltre il quale le marche si credono, e prima del quale si **riscrivono**.

Il posto giusto è il più vicino possibile al bordo. All'officina è la **porta dello switch**:

- il **telefono** l'ha comprato e configurato l'officina: gli si crede;
- il **PC** dietro al telefono no: le sue marche si azzerano;
- la porta di un **ospite** o di una telecamera: mai.

Su uno switch Cisco con il vecchio sistema (*MLS QoS*, quello del 2960 di Packet Tracer) si scrive così:

```
SW1-UFFICIO(config)# mls qos
SW1-UFFICIO(config)# interface range fastEthernet 0/1 - 3
SW1-UFFICIO(config-if-range)# mls qos trust device cisco-phone
SW1-UFFICIO(config-if-range)# mls qos trust cos
SW1-UFFICIO(config-if-range)# exit
SW1-UFFICIO(config)# mls qos map cos-dscp 0 8 16 24 32 46 48 56
```

La prima riga accende la QoS su tutto lo switch. Le due righe sulle porte dicono: «credi al CoS, **ma solo se** dall'altra parte c'è davvero un telefono Cisco». Lo switch lo scopre con **CDP** (L33). Se qualcuno stacca il telefono e attacca un PC, la fiducia cade da sola. Con telefoni di altre marche la verifica automatica non c'è: si classifica in base alla VLAN voce.

L'ultima riga è meno ovvia. Quando si fida del CoS, lo switch **riscrive** anche il DSCP, ricavandolo da una tabella: per impostazione predefinita il CoS *n* diventa il DSCP 8 × *n*, quindi il CoS 5 della voce diventerebbe DSCP 40 e non 46. La riga corregge la tabella: nell'ordine, i DSCP per i CoS da 0 a 7, con 46 al sesto posto, quello del CoS 5. Senza, la voce arriverebbe a R1 con una marca che la classe `VOCE` di 71.8 non riconosce.

> **Errore tipico · Accendere `mls qos` e basta.** Su questi switch, finché la QoS è spenta, le marche passano intatte. Appena scrivi `mls qos`, tutte le porte diventano **non fidate** e le marche in arrivo vengono **azzerate**, trunk compresi. Un solo comando, e la voce che prima andava bene smette. Dopo `mls qos` si configura subito la fiducia, anche sui trunk (`mls qos trust dscp`), e si sistema la tabella CoS-DSCP.

Sugli switch Catalyst recenti, con IOS XE, il comportamento è **rovesciato**: le marche si credono per impostazione predefinita, e la fiducia si restringe con le politiche che vedrai in 71.8. Il comando `auto qos voip cisco-phone` sulla porta scrive una configurazione completa consigliata da Cisco. Prima di toccare uno switch vero, controlla sempre di quale delle due famiglie fa parte: `SW1-UFFICIO` nella storia è della seconda, nel simulatore della prima.

<a id="Q-L71-03"></a>
**Ferma e prova · Q-L71-03** · *scenario*

Su uno switch della famiglia 2960 un collega scrive `mls qos` in configurazione globale e nient'altro. Il giorno dopo le telefonate, che prima andavano bene, sono a scatti nelle ore di punta. Perché? Che cosa manca?

<details>
<summary>Riscontro</summary>

Con `mls qos` attivo ogni porta è **non fidata**: il CoS 5 e il DSCP 46 dei telefoni vengono riscritti a 0, e la voce viaggia insieme a tutto il resto. Mancano i comandi di fiducia: `mls qos trust device cisco-phone` e `mls qos trust cos` sulle porte dei telefoni, la tabella `mls qos map cos-dscp` che fa diventare il CoS 5 un DSCP 46, e la fiducia sui trunk verso gli altri apparati.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi senza guardare: quali sono i tre nemici della voce? Che numero è EF? Perché non ci si fida della marca scritta da un PC?

---

<a id="L71_6"></a>
## 71.6 Le code: LLQ e CBWFQ

Una porta che ha più pacchetti di quanti riesca a spedire li mette in coda. Con una **coda unica** (**FIFO**, *first in, first out*), chi arriva prima parte prima: è la fila di ES-L71-01, dove la voce aspetta 300 ms.

Si può fare di meglio, con **più code**, una per classe, e un vigile che sceglie da quale prendere il prossimo pacchetto. Su IOS ne combini due tipi.

**CBWFQ** (*Class-Based Weighted Fair Queueing*). A ogni classe si garantisce una **quota minima** di banda. «Alle videochiamate almeno il 30%.» Se la classe non la usa, la quota resta a disposizione degli altri: niente va sprecato.

**LLQ** (*Low Latency Queueing*, coda a bassa latenza). Aggiunge una coda **a priorità**: quando contiene qualcosa, si serve **per prima**. È per la voce, e solo per lei. Ma una priorità assoluta è pericolosa: se nella coda prioritaria entrasse un fiume di traffico, gli altri non passerebbero mai più (*starvation*, «morte per fame»). Per questo la coda LLQ ha un **tetto**: oltre quella quota, quando la linea è congestionata, l'eccesso viene **scartato**.

Ecco la risposta a **P-L71-01**: è la **B**. Durante una telefonata la voce usa 87 kbit/s su 20 Mbit/s: ai video resta più del 99% della linea, quindi rallentano di un soffio e arrivano interi, perché viaggiano su TCP. Non si fermano (**A**): la coda della voce è quasi sempre vuota, e appena lo è si servono le altre. La banda non aumenta (**C**): la QoS la distribuisce. E TCP ripara le perdite, quindi nessun video arriva con i buchi (**D**).

<a id="F-L71-02"></a>
**Figura 71.2**

![Confronto fra una coda unica e tre code per classe sulla stessa linea da 20 Mbit/s. Nella coda unica la voce aspetta 300 millisecondi dietro ai video. Con una coda a priorità parte dopo al massimo 0,6 millisecondi. La coda a priorità ha un tetto, oltre il quale i pacchetti vengono scartati.](../figure/L71/F-L71-02.svg)

La stessa linea con una coda sola e con le code per classe: la voce non aspetta più dietro ai video.

**Quanto tetto dare alla voce?** Si contano le telefonate contemporanee e si lascia un margine; la regola pratica è non superare **un terzo** della linea in tutto. Una coda a priorità troppo larga non è più una corsia preferenziale.

<a id="Q-L71-04"></a>
**Ferma e prova · Q-L71-04** · *scelta singola*

Un amministratore mette nella coda LLQ la voce, le videochiamate, il gestionale e il backup, «perché sono tutti importanti». Che cosa ottiene?

- **A.** La voce torna ad aspettare, insieme agli altri traffici prioritari.
- **B.** Tutto va più veloce.
- **C.** Il router rifiuta la configurazione.
- **D.** Il backup rallenta, il resto migliora.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: se tutti hanno la priorità, nessuno ce l'ha. E l'eccesso oltre il tetto viene scartato, voce compresa.
- **B.** La banda è sempre quella.
- **C.** La configurazione è valida: è l'idea a essere sbagliata.
- **D.** Il backup, nella coda prioritaria, passerebbe davanti a tutto: è il traffico che ci guadagna di più.

</details>

---

<a id="L71_7"></a>
## 71.7 Due modi di mettere un tetto: policing e shaping

<a id="T-L71-03"></a>
**Tabella 71.3 · T-L71-03** · policing e shaping

| | **Policing** | **Shaping** |
| --- | --- | --- |
| Che cosa fa con l'eccesso | lo **scarta** (o lo rimarca) | lo **trattiene** in coda e lo spedisce poco dopo |
| Effetto sul traffico | taglia le punte | le spiana |
| Aggiunge ritardo? | no | sì, nella coda |
| Dove si applica | in **ingresso** o in uscita | solo in **uscita** |
| Immagine | il buttafuori: il locale è pieno, non entri | il semaforo all'ingresso dell'autostrada |

Lo shaping si fa solo in uscita per un motivo semplice: per trattenere un pacchetto devi averlo **prima** di spedirlo.

Ed è lo shaping a risolvere un problema nascosto dell'officina. La porta di R1 verso la scatoletta è una **gigabit**; la linea, dopo, va a 20 Mbit/s. Per R1 la porta non è mai piena: spedisce tutto subito, quindi la coda **non si forma in R1**, ma dentro la scatoletta, che è del provider e non sa niente di priorità. Puoi scrivere su R1 la politica più bella del mondo: senza coda, non ha niente da ordinare.

Il trucco è **spostare l'ingorgo in casa tua**: dici a R1 di non superare i 19 Mbit/s, appena sotto la velocità vera. Ora la coda si forma in R1, dove comandi tu, e quella della scatoletta resta vuota. Perdi il 5% della linea e guadagni il controllo.

> **Errore tipico · LLQ senza shaping.** È una delle cause più comuni delle configurazioni QoS «che non fanno niente»: code perfette su una porta gigabit, davanti a una linea lenta. Se `show policy-map interface` mostra la coda sempre vuota mentre gli utenti si lamentano, l'ingorgo è **altrove**.

<a id="Q-L71-05"></a>
**Ferma e prova · Q-L71-05** · *vero o falso, con motivazione*

«Su R1, per limitare il traffico che **arriva** dal provider, si usa lo shaping in ingresso su G0/0/0.»

<details>
<summary>Riscontro</summary>

**Falso.** Lo shaping lavora solo in uscita. In ingresso si può usare il **policing**, che scarta l'eccesso. (Oppure lo shaping in uscita dalla porta verso la rete interna: lo vedi in 71.9.)

</details>

---

<a id="L71_8"></a>
## 71.8 La politica dell'officina: tre comandi

Su IOS la QoS si scrive sempre con lo stesso schema, la **MQC** (*Modular QoS CLI*), in tre passi:

1. **`class-map`**: *chi?* Descrive una classe di traffico.
2. **`policy-map`**: *che cosa gli faccio?* Per ogni classe, un'azione.
3. **`service-policy`**: *dove?* Applica la politica a un'interfaccia, in un verso.

È lo stesso modo di pensare delle ACL: prima scrivi le regole, poi le applichi. Finché manca il terzo passo non succede niente.

**Chi.** I telefoni marcano la voce EF e la segnalazione (i messaggi per fare squillare e chiudere) CS3 o, in certi modelli, AF31. Le videochiamate partono dai PC, di cui non ti fidi: le riconosci tu, con un'ACL estesa, e le marchi **all'ingresso** in R1.

```
R1-OFFICINA(config)# ip access-list extended VIDEOCHIAMATE
R1-OFFICINA(config-ext-nacl)# permit udp 192.168.10.160 0.0.0.31 any range 3478 3481
R1-OFFICINA(config-ext-nacl)# exit
R1-OFFICINA(config)# class-map match-any DA-MARCARE-VIDEO
R1-OFFICINA(config-cmap)# match access-group name VIDEOCHIAMATE
R1-OFFICINA(config-cmap)# exit
R1-OFFICINA(config)# policy-map MARCA-UFFICIO
R1-OFFICINA(config-pmap)# class DA-MARCARE-VIDEO
R1-OFFICINA(config-pmap-c)# set dscp af41
R1-OFFICINA(config-pmap-c)# class class-default
R1-OFFICINA(config-pmap-c)# set dscp default
R1-OFFICINA(config-pmap-c)# exit
R1-OFFICINA(config-pmap)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.10
R1-OFFICINA(config-subif)# service-policy input MARCA-UFFICIO
R1-OFFICINA(config-subif)# exit
```

`set dscp default` azzera tutto il resto: è un secondo controllo, dopo quello dello switch. La sottointerfaccia `.10` è quella dei PC; la voce arriva dalla `.50`, dove la marca non si tocca.

E le altre reti? Magazzino, officina, ospiti e la carrozzeria (che arriva da G0/0/2) non hanno telefoni, ma un loro programma potrebbe marcare 46 e infilarsi nella coda della voce. Basta applicare la **stessa** politica anche lì: l'ACL non trova nessun PC dell'ufficio, quindi tutto finisce in `class-default` e la marca viene azzerata.

```
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.20
R1-OFFICINA(config-subif)# service-policy input MARCA-UFFICIO
R1-OFFICINA(config-subif)# interface GigabitEthernet0/0/1.30
R1-OFFICINA(config-subif)# service-policy input MARCA-UFFICIO
R1-OFFICINA(config-subif)# interface GigabitEthernet0/0/1.40
R1-OFFICINA(config-subif)# service-policy input MARCA-UFFICIO
R1-OFFICINA(config-subif)# interface GigabitEthernet0/0/2
R1-OFFICINA(config-if)# service-policy input MARCA-UFFICIO
```

Quando R1 si ferma, è R2 a fare da gateway. Per avere lo stesso controllo anche lì, su R2 servirebbero la stessa ACL, la stessa `class-map` e la stessa `policy-map`, applicate alle sottointerfacce `.10`, `.20`, `.30` e `.40`; non a G0/0/2, perché la carrozzeria è collegata solo a R1. La marcatura da sola, però, non dà precedenza a nessuno: servirebbero anche le code in uscita che vedi qui sotto, con lo shaping regolato sulla velocità della linea di R2. Qui configuriamo solo R1.

(Le porte UDP 3478–3481 sono usate da diversi servizi di videochiamata; quelle del **tuo** servizio le trovi nella sua documentazione.)

> **Sotto il cofano · Perché non riconoscere i PC all'uscita?** Sulla porta WAN R1 fa il PAT (L45), e i pacchetti vanno in coda **dopo** la traduzione, quando hanno tutti la stessa origine, `198.51.100.37`. Non contare quindi, all'uscita, su un'ACL che cerca `192.168.10.160`. Il DSCP invece attraversa il PAT intatto. È un'altra buona ragione per marcare presto e, dopo, guardare solo la marca.

**Le classi in uscita e le loro azioni.**

```
R1-OFFICINA(config)# class-map match-any VOCE
R1-OFFICINA(config-cmap)# match dscp ef
R1-OFFICINA(config-cmap)# class-map match-any SEGNALAZIONE
R1-OFFICINA(config-cmap)# match dscp cs3 af31
R1-OFFICINA(config-cmap)# class-map match-any VIDEO
R1-OFFICINA(config-cmap)# match dscp af41
R1-OFFICINA(config-cmap)# exit
R1-OFFICINA(config)# policy-map CODE-WAN
R1-OFFICINA(config-pmap)# class VOCE
R1-OFFICINA(config-pmap-c)# priority percent 10
R1-OFFICINA(config-pmap-c)# class SEGNALAZIONE
R1-OFFICINA(config-pmap-c)# bandwidth percent 5
R1-OFFICINA(config-pmap-c)# class VIDEO
R1-OFFICINA(config-pmap-c)# bandwidth percent 30
R1-OFFICINA(config-pmap-c)# class class-default
R1-OFFICINA(config-pmap-c)# fair-queue
R1-OFFICINA(config-pmap-c)# exit
R1-OFFICINA(config-pmap)# exit
```

- `priority percent 10` crea la coda **LLQ**: il 10% di 19 Mbit/s è 1,9 Mbit/s, una ventina di telefonate G.711. Ce n'è d'avanzo.
- `bandwidth percent` è la garanzia minima della **CBWFQ**.
- `class-default` esiste sempre: raccoglie ciò che non corrisponde a nessun'altra classe, quindi anche i video di Luca. `fair-queue` fa sì che, dentro quel gruppo, un solo flusso enorme non schiacci i piccoli.

**Il semaforo.** Una seconda politica, che contiene la prima, limita il totale:

```
R1-OFFICINA(config)# policy-map WAN-USCITA
R1-OFFICINA(config-pmap)# class class-default
R1-OFFICINA(config-pmap-c)# shape average 19000000
R1-OFFICINA(config-pmap-c)# service-policy CODE-WAN
R1-OFFICINA(config-pmap-c)# exit
R1-OFFICINA(config-pmap)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/0
R1-OFFICINA(config-if)# service-policy output WAN-USCITA
```

Si chiama politica **gerarchica**: il genitore fa lo shaping, il figlio ordina le code. Il valore di `shape average` è in **bit al secondo**.

**La verifica**, alle 9:40, con due telefonate in corso e Luca che carica:

```
R1-OFFICINA# show policy-map interface GigabitEthernet0/0/0 output
 GigabitEthernet0/0/0

  Service-policy output: WAN-USCITA

    Class-map: class-default (match-any)
      632532 packets, 862599680 bytes
      5 minute offered rate 19397000 bps, drop rate 397000 bps
      Match: any
      Queueing
      …
      (queue depth/total drops/no-buffer drops) 48/12300/0
      (pkts output/bytes output) 620232/844961480
      shape (average) cir 19000000, bc 76000, be 76000
      target shape rate 19000000

      Service-policy : CODE-WAN

        queue stats for all priority classes:
          Queueing
          …
          (queue depth/total drops/no-buffer drops) 0/0/0
          (pkts output/bytes output) 36120/7729680

        Class-map: VOCE (match-any)
          36120 packets, 7729680 bytes
          5 minute offered rate 171000 bps, drop rate 0000 bps
          Match: dscp ef (46)
          Priority: 10% (1900 kbps), burst bytes 47500, b/w exceed drops: 0
        …
        Class-map: class-default (match-any)
          596000 packets, 854664000 bytes
          5 minute offered rate 19221000 bps, drop rate 397000 bps
          Match: any
          …
          (queue depth/total drops/no-buffer drops) 48/12300/0
```

Che cosa leggere, nell'ordine:

1. nella classe **VOCE** i pacchetti **crescono**: la marca arriva e viene riconosciuta. Se restasse a zero, la voce starebbe finendo in `class-default`: si torna a controllare la fiducia sullo switch;
2. `b/w exceed drops: 0`: il tetto non ha mai fatto scartare voce;
3. circa 171 000 bit/s: due telefonate (87 kbit/s l'una; il router non conta i 4 byte dell'FCS);
4. le perdite, 12 300, sono **tutte** in `class-default`. Non è un guasto: sono i video che cedono il passo, e TCP li rispedisce.

Marta richiama il cliente: «Mi sente?». «Benissimo, signora.» Il perito ha i suoi video alle undici.

<a id="Q-L71-06"></a>
**Ferma e prova · Q-L71-06** · *lettura di un output*

Dopo una settimana trovi nella classe VOCE: `0 packets, 0 bytes`, mentre i telefoni lavorano tutto il giorno. La classe `class-default` ha milioni di pacchetti. Dov'è il problema, e dov'è la voce?

<details>
<summary>Riscontro</summary>

La voce arriva a R1 **senza** la marca EF, quindi finisce in `class-default` insieme a tutto il resto: nessuna priorità. La politica di R1 è giusta; il guasto è **prima**, al confine di fiducia. Da controllare: la fiducia sulle porte dei telefoni e sui trunk fra gli switch (conta la porta da cui la marca **entra**), la tabella CoS-DSCP, e se i telefoni marcano davvero (una cattura mostrerebbe DSCP 46, byte `0xB8`).

</details>

---

<a id="L71_9"></a>
## 71.9 E in download? La promessa di L22

Finora hai messo ordine in ciò che **esce**. In [22.6](L22_tcp_udp.md#L22_6) ti avevamo promesso l'altra metà.

Ecco la risposta a **P-L71-02**: è la **C**. Quando il download è pieno, la coda sta nell'apparato del **provider**, a monte della linea: è lì che un flusso enorme si deve infilare in 100 Mbit/s. R1 (**A**) e lo switch (**B**) ricevono i pacchetti **dopo** la strozzatura, e li girano su porte più veloci della linea: da loro non c'è coda. Il telefono (**D**) è la vittima, non l'ingorgo.

La conseguenza è scomoda: **non puoi dare la priorità in una coda che non è tua**. Quando la voce arriva a R1, il ritardo l'ha già preso. Le marche di solito non aiutano: su Internet non hai nessuna garanzia che qualcuno le rispetti, e molte reti le azzerano. Restano tre strade.

**1. Chiedere al provider.** È la soluzione pulita: la politica si applica dove sta la coda. Molti provider la offrono con le linee per la voce o con i collegamenti fra sedi, e ti dicono quale DSCP usare. Su una normale linea Internet di solito non si può.

**2. Limitare in arrivo i flussi pesanti, un po' sotto la velocità della linea.** A prima vista è un'assurdità: perché scartare un pacchetto che è **già arrivato**? Perché dall'altra parte c'è **TCP**. Segui la catena:

1. il catalogo del fornitore scarica a tutta velocità e riempie la coda del provider;
2. R1, in ingresso, fa passare il catalogo fino a 60 Mbit/s e scarta il resto;
3. al server del fornitore mancano le conferme di quei segmenti: crede che la rete sia satura e **rallenta** (L22);
4. in poco tempo si assesta attorno a 60 Mbit/s. La linea ne regge 100: la coda del provider si **svuota**, e la voce non aspetta più.

Non hai messo in ordine la coda del provider: l'hai **fatta sparire**, convincendo chi la riempiva a mandare meno.

```
R1-OFFICINA(config)# ip access-list extended DA-FORNITORE
R1-OFFICINA(config-ext-nacl)# permit tcp host 203.0.113.80 any
R1-OFFICINA(config-ext-nacl)# exit
R1-OFFICINA(config)# class-map match-all CATALOGO
R1-OFFICINA(config-cmap)# match access-group name DA-FORNITORE
R1-OFFICINA(config-cmap)# exit
R1-OFFICINA(config)# policy-map WAN-INGRESSO
R1-OFFICINA(config-pmap)# class CATALOGO
R1-OFFICINA(config-pmap-c)# police 60000000 conform-action transmit exceed-action drop
R1-OFFICINA(config-pmap-c-police)# interface GigabitEthernet0/0/0
R1-OFFICINA(config-if)# service-policy input WAN-INGRESSO
```

Dopo `police` il prompt cambia con la versione: può restare `config-pmap-c`. Il comando `interface` funziona da tutti e due.

L'ACL `DA-FORNITORE` qui **classifica** e non blocca niente: non si confonde con `INTERNET-IN`, l'ACL che dalla Parte VIII filtra la stessa porta. Le due cose convivono.

```
R1-OFFICINA# show policy-map interface GigabitEthernet0/0/0 input
…
    Class-map: CATALOGO (match-all)
      48211 packets, 71834390 bytes
      …
      police:
          cir 60000000 bps, bc 1875000 bytes
        conformed 47702 packets, 71075980 bytes; actions:
          transmit
        exceeded 509 packets, 758410 bytes; actions:
          drop
        …
```

Circa l'1% scartato basta a tenere il server sotto il tetto.

**3. Rallentare verso l'interno, in uscita.** Per i clienti in sala d'attesa, che guardano video sul Wi-Fi, R1 può fare shaping **in uscita** verso la loro VLAN: la sottointerfaccia `G0/0/1.40`, con `shape average 30000000`. Il principio è lo stesso di prima, rallentare TCP, ma con una coda al posto dello scarto: più dolce. Si può fare perché verso la VLAN ospiti passa solo traffico di Internet. Sulla porta intera no: ci passa anche il traffico fra le VLAN dell'officina, e lo rallenteresti per niente.

I limiti vanno detti. Il rimedio funziona con traffico che **si adatta**, come TCP. Un flusso UDP che non ascolta nessuno, o un attacco, riempie la linea lo stesso: scartarlo in R1 non libera niente, ed è di nuovo un lavoro per il provider.

<a id="Q-L71-07"></a>
**Ferma e prova · Q-L71-07** · *riordino*

Metti in ordine gli effetti di un policing in ingresso su un download TCP che riempie la linea.

- **A.** Il mittente rallenta.
- **B.** La coda del provider si svuota e la voce non aspetta più.
- **C.** R1 scarta i pacchetti oltre il tetto.
- **D.** Al mittente mancano le conferme di alcuni segmenti.

<details>
<summary>Riscontro</summary>

**Ordine corretto: C, D, A, B.**

Scarto, conferme mancanti, rallentamento, coda vuota. Senza il terzo passaggio, quello che dipende da TCP, il policing in ingresso non servirebbe a niente.

</details>

---

<a id="L71_10"></a>
## 71.10 Dal vivo

<a id="A-L71-01"></a>
**Attività · A-L71-01** · la coda di casa tua

Serve solo il tuo computer. Scegli un momento in cui non disturbi nessuno.

1. Apri un terminale e lancia un ping continuo verso un indirizzo su Internet: `ping -t 1.1.1.1` su Windows, `ping 1.1.1.1` su macOS e Linux. Lascialo andare mezzo minuto e annota il valore tipico e quanto oscilla.
2. Senza fermarlo, fai partire un **upload** pesante: un video verso il tuo spazio in cloud. Annota di nuovo.
3. Ripeti con un **download** pesante.
4. Ferma tutto (`Ctrl+C`) e confronta con T-L71-01, ricordando che il ping è andata **e** ritorno.

<details>
<summary>Che cosa aspettarsi</summary>

A linea libera i valori sono stabili, spesso fra 5 e 30 ms. Con l'upload pieno molte linee domestiche salgono a 100, 200 o anche più di 500 ms, con grandi oscillazioni: ritardo e jitter, entrambi nati nella coda del modem. Il fenomeno ha un nome, *bufferbloat*: code troppo lunghe e senza ordine. Se da te il ping quasi non si muove, hai un router che gestisce bene le code, oppure l'upload non riempiva la linea.

</details>

<a id="A-L71-02"></a>
**Attività · A-L71-02** · la politica in Packet Tracer

Costruisci `L71_qos_wan.pkt`: un telefono IP e un PC su un 2960, un router ISR4331 (`R1-OFFICINA`: G0/0/1 verso lo switch, G0/0/0 verso l'esterno), un secondo router che fa da provider e un server dietro di lui. Indirizzi a tua scelta, come in L35.

1. Sullo switch, porta del telefono con `switchport voice vlan 50` (L29), e i comandi di fiducia di 71.5. L'ultima riga di quel blocco, `mls qos map cos-dscp`, saltala: in Packet Tracer non c'è. Controlla con `show mls qos interface fastEthernet 0/1`.
2. Su R1 scrivi le tre `class-map`, le `policy-map` `CODE-WAN` e `WAN-USCITA`, e applica la seconda in uscita verso il provider. Due differenze rispetto a 71.8: in Packet Tracer il comando è `match ip dscp`, con **un solo** valore per riga; e la classe `VOCE` deve riconoscere anche `cs5`, il DSCP 40 che lo switch ricava dal CoS 5 senza la tabella corretta.

```
R1-OFFICINA(config)# class-map match-any VOCE
R1-OFFICINA(config-cmap)# match ip dscp ef
R1-OFFICINA(config-cmap)# match ip dscp cs5
R1-OFFICINA(config-cmap)# class-map match-any SEGNALAZIONE
R1-OFFICINA(config-cmap)# match ip dscp cs3
R1-OFFICINA(config-cmap)# match ip dscp af31
R1-OFFICINA(config-cmap)# class-map match-any VIDEO
R1-OFFICINA(config-cmap)# match ip dscp af41
```

3. Controlla con `show class-map`, `show policy-map` e `show policy-map interface`.
4. Per generare traffico marcato senza una vera telefonata: *Add Complex PDU*, dal PC al server. Se la tua versione permette di scegliere il DSCP, o il campo *ToS*, usa 46 (byte 184); altrimenti manda solo ping.
5. Ripeti `show policy-map interface`: quale classe conta i pacchetti?

**Variante senza istruzioni.** Fai in modo che i **ping** verso il server finiscano in una classe `PROVA` con il 5% garantito, riconoscendoli con un'ACL. Verifica con i contatori.

<details>
<summary>Che cosa aspettarsi</summary>

1. Lo stato di fiducia è `trusted` quando c'è un telefono, `not trusted` quando la porta è scollegata o c'è un PC; le parole esatte cambiano con la versione. Se il simulatore riscrive la marca come uno switch vero, la voce arriva a R1 con DSCP 40: per questo la classe `VOCE` riconosce anche `cs5`. È un ripiego da laboratorio: su un apparato vero si corregge la tabella sullo switch, e la classe resta con il solo `ef`.
5. I pacchetti marcati 46 crescono in `VOCE`, i ping normali in `class-default`. Le code restano vuote: nel simulatore è difficile creare una vera congestione, quindi qui controlli la **classificazione**, non il beneficio. Se il pacchetto marcato parte dal PC e finisce in `class-default`, è la fiducia dello switch che funziona: ha azzerato la marca. Se `shape` o la politica annidata non sono accettati, applica direttamente `CODE-WAN`.

Variante: `ip access-list extended PROVA-PING`, `permit icmp any any`; `class-map match-all PROVA` con `match access-group name PROVA-PING`; dentro `CODE-WAN`, `class PROVA` e `bandwidth percent 5`. I contatori di `PROVA` crescono a ogni ping. Le classi si guardano **dall'alto in basso**, come le righe di un'ACL, e `class-default` è sempre l'ultima.

</details>

<a id="CT-L71-01"></a>
**Caso tuo · CT-L71-01** · lo studio legale

Lo Studio Legale Morandi (inventato) ha una linea 50/10 Mbit/s, otto telefoni IP verso un centralino su Internet e un programma che ogni sera, dalle 18, copia i documenti nel cloud. Alle 18:30 gli avvocati sono spesso al telefono, e chi li ascolta li sente a scatti.

1. Quale verso della linea è pieno? Da che cosa lo capisci?
2. Quanta banda serve, al massimo, per la voce in uscita (G.711)?
3. Scrivi in parole la politica: shaping, classi, quote.
4. Il titolare propone: «Passiamo a 50/20 e siamo a posto». Che cosa gli rispondi?

<details>
<summary>Soluzione</summary>

1. L'**upload**: la copia va verso il cloud, e a sentire male è chi sta **fuori**.
2. 8 × 87,2 = **697,6 kbit/s**, circa 0,7 Mbit/s.
3. Shaping in uscita a 9,5 Mbit/s (un po' sotto i 10); voce (EF) in LLQ al 10%, cioè 950 kbit/s: bastano per otto telefonate e lasciano margine; segnalazione al 5%; tutto il resto, copia compresa, in `class-default`. Sullo switch, fiducia ai telefoni.
4. Che la copia userà volentieri anche i 20 Mbit/s: TCP accelera finché trova posto, la coda si riforma, e gli scatti con lei; solo che la copia finirà prima. Più banda è utile, ma non mette ordine. Prima la politica, o in alternativa la copia spostata più tardi; poi, se la linea è piena **tutto il giorno**, anche la banda.

</details>

---

<a id="L71_11"></a>
## 71.11 Spiegalo con parole tue

<a id="E-L71-01"></a>
**Spiegalo con parole tue · E-L71-01** · *risposta aperta*

Luca è preoccupato: «Mi avete rallentato i video per far telefonare Marta?». Rispondigli in 5–7 righe, con sincerità. Usa le parole coda, precedenza e banda.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- ammette che, quando la linea è piena, la voce ha la **precedenza**;
- dice **quanto** costa: meno dell'1% della **banda** a telefonata;
- spiega che prima la voce aspettava nella stessa **coda** dei video;
- rassicura: i video arrivano interi.

**Esempio:** «Un pochino sì, ma non te ne accorgi. I tuoi video e la voce di Marta uscivano dalla stessa porta, in un'unica coda: la voce aspettava dietro ai tuoi file, e chi ascoltava la sentiva a pezzi. Adesso la voce ha una corsia sua e la precedenza. Ma è leggerissima: una telefonata occupa meno di un centesimo della linea. Tutta la banda che resta è tua, e i video arrivano interi come prima. Se un giorno diventassero lenti davvero, vuol dire che la linea è piccola per tutti, e allora ne parliamo con Marta.»

</details>

---

<a id="L71_R2"></a>
## Riepilogo

- La voce soffre **ritardo** (obiettivo ≤ 150 ms in una direzione, ITU-T G.114), **jitter** (≤ 30 ms circa) e **perdita** (≤ 1% circa). Chiede pochissima banda: circa 87 kbit/s a telefonata con G.711.
- La QoS **non crea banda**: decide chi aspetta quando c'è una coda. Quattro mosse: classificare, marcare, accodare, limitare.
- **CoS** (3 bit, nell'etichetta 802.1Q) si ferma al primo router; **DSCP** (6 bit, nell'intestazione IP) viaggia con il pacchetto. **EF = 46** per la voce; **CSn = 8n**; **AFxy = 8x + 2y**; 0 = best effort.
- **Confine di fiducia** alla porta dello switch: al telefono si crede, al PC no. Sui vecchi switch `mls qos` da solo azzera tutte le marche.
- **LLQ**: coda a priorità con un tetto, per la voce. **CBWFQ**: quote minime garantite per le altre classi.
- **Policing** scarta l'eccesso, in ingresso o in uscita; **shaping** lo trattiene, solo in uscita. Se la porta è più veloce della linea serve lo shaping, altrimenti la coda si forma altrove.
- **MQC**: `class-map` (chi), `policy-map` (che cosa), `service-policy` (dove). Verifica: `show policy-map interface`.
- In **download** la coda sta dal provider: si chiede a lui, oppure si limitano in arrivo i flussi TCP pesanti, che rallentano e svuotano la coda.

---

<a id="L71_V"></a>
## 71.12 Verifica della lezione

Undici domande; le ultime quattro ripassano L29, L56, L22 e L06. Annota la sicurezza, poi controlla nel paragrafo 71.13.

<a id="V-L71-01"></a>
### V-L71-01 · calcolo

In coda, davanti a un pacchetto di voce, ci sono 100 pacchetti da 1500 byte. La linea va a 10 Mbit/s. Quanto aspetta? Da solo, questo ritardo supera l'obiettivo di 150 ms?

<a id="V-L71-02"></a>
### V-L71-02 · scelta singola

Che valore numerico ha il DSCP AF31?

- **A.** 31
- **B.** 24
- **C.** 46
- **D.** 26

<a id="V-L71-03"></a>
### V-L71-03 · trova l'errore

```
policy-map USCITA
 class VOCE
  bandwidth percent 10
 class class-default
  fair-queue
!
interface GigabitEthernet0/0/0
 service-policy output USCITA
```

La linea dopo il router va a 20 Mbit/s. La voce è marcata e riconosciuta, ma va ancora a scatti. Trova **due** difetti.

<a id="V-L71-04"></a>
### V-L71-04 · scelta singola

Una ditta vuole limitare a 30 Mbit/s il traffico **in uscita** verso una sede, **senza** scartare pacchetti se non quando la coda è piena. Che cosa usa?

- **A.** Policing in ingresso
- **B.** Policing in uscita
- **C.** Shaping in uscita
- **D.** Una route floating

<a id="V-L71-05"></a>
### V-L71-05 · abbinamento

Abbina il comando alla domanda a cui risponde.

| Comando | Domanda |
| --- | --- |
| 1. `class-map` | a. Su quale interfaccia, e in che verso? |
| 2. `policy-map` | b. Di che traffico si tratta? |
| 3. `service-policy` | c. Ha funzionato? Quanti pacchetti per classe? |
| 4. `show policy-map interface` | d. Come lo tratto? |

<a id="V-L71-06"></a>
### V-L71-06 · scelta multipla (più risposte giuste)

Quali affermazioni sulla coda LLQ sono vere? Seleziona tutte le risposte corrette.

- **A.** Viene servita prima delle altre code.
- **B.** Ha un tetto di banda, per non affamare gli altri.
- **C.** È adatta al backup notturno, perché lo fa finire prima.
- **D.** Se è vuota, la linea resta a disposizione delle altre classi.
- **E.** Funziona anche se la congestione si forma in un apparato più a valle.

<a id="V-L71-07"></a>
### V-L71-07 · risposta aperta

Spiega in tre righe perché un policing in ingresso aiuta contro un grosso download TCP ma non contro un flusso UDP che ignora le perdite.

<a id="V-L71-08"></a>
### V-L71-08 · ripasso L29 · scelta singola

Perché la voce sta in una VLAN sua, oltre ad avere una marca?

- **A.** Per avere una rete IP separata, a cui applicare regole e indirizzi propri.
- **B.** Perché senza VLAN dedicata il PCP non esiste in nessun frame.
- **C.** Perché i telefoni non sanno usare il DSCP.
- **D.** Perché una VLAN aumenta la banda della porta.

<a id="V-L71-09"></a>
### V-L71-09 · ripasso L56 · trova l'errore

Per classificare le videochiamate **dell'ufficio** (`192.168.10.160/27`) un collega scrive: `permit tcp 192.168.10.160 255.255.255.224 any range 3478 3481`. Trova due errori e correggi.

<a id="V-L71-10"></a>
### V-L71-10 · ripasso L22 · vero o falso, con motivazione

«Se la voce viaggiasse su TCP, i pacchetti persi verrebbero rispediti e la telefonata sarebbe perfetta.»

<a id="V-L71-11"></a>
### V-L71-11 · ripasso L06 · calcolo

Luca carica un video da 1,2 GB (1200 MB) su una linea da 20 Mbit/s. Quanto impiega, nel caso ideale? E se lo shaping la limita a 19 Mbit/s?

---

<a id="L71_S"></a>
## 71.13 Soluzioni ragionate

<a id="S-V-L71-01"></a>
### Soluzione V-L71-01

100 × 1500 × 8 = 1 200 000 bit; ÷ 10 000 000 = 0,12 s = **120 ms**. Da solo non supera 150 ms, ma ne lascia appena 30 per tutto il resto del viaggio: in pratica l'obiettivo è quasi perso. Rileggi [ES-L71-01](#ES-L71-01).

<a id="S-V-L71-02"></a>
### Soluzione V-L71-02

**Risposta corretta: D.**

- **A.** «31» è il nome (classe 3, scarto 1), non il valore.
- **B.** 24 è CS3: hai dimenticato 2 × 1.
- **C.** 46 è EF.
- **D.** Corretta: 8 × 3 + 2 × 1 = 26.

Rileggi [71.4](#L71_4).

<a id="S-V-L71-03"></a>
### Soluzione V-L71-03

(1) `bandwidth` garantisce una quota, ma **non** dà la precedenza: per la voce serve `priority percent 10`. (2) Manca lo **shaping**: la porta è gigabit e la linea va a 20 Mbit/s, quindi la coda si forma dopo il router e la politica non ha niente da ordinare. Serve una politica genitore con `shape average 19000000` che contenga `USCITA`. Rileggi [71.6](#L71_6) e [71.7](#L71_7).

<a id="S-V-L71-04"></a>
### Soluzione V-L71-04

**Risposta corretta: C.**

- **A.** Agisce sul verso opposto, e scarta.
- **B.** Il verso è giusto, ma il policing scarta l'eccesso invece di trattenerlo.
- **C.** Corretta: lo shaping mette l'eccesso in coda e lo spedisce poco dopo.
- **D.** Sceglie una strada, non limita la velocità.

Rileggi [71.7](#L71_7).

<a id="S-V-L71-05"></a>
### Soluzione V-L71-05

**1–b, 2–d, 3–a, 4–c.** Rileggi [71.8](#L71_8).

<a id="S-V-L71-06"></a>
### Soluzione V-L71-06

**Risposte corrette: A, B, D.**

- **A.** Corretta: è il suo scopo.
- **B.** Corretta: oltre il tetto, in congestione, scarta.
- **C.** Il backup non soffre il ritardo e riempirebbe la coda prioritaria, rovinando la voce.
- **D.** Corretta: la quota non usata non va sprecata.
- **E.** Ordina solo le code del **proprio** apparato: se l'ingorgo è altrove, serve lo shaping.

Rileggi [71.6](#L71_6).

<a id="S-V-L71-07"></a>
### Soluzione V-L71-07

Il policing scarta pacchetti **già arrivati**, quindi da solo non libera la linea. TCP però interpreta le perdite come congestione e **rallenta**: il mittente manda meno, e la coda del provider si svuota. Un flusso UDP che non reagisce continua a mandare alla stessa velocità e a riempire la linea: serve che lo fermi il provider. Rileggi [71.9](#L71_9).

<a id="S-V-L71-08"></a>
### Soluzione V-L71-08

**Risposta corretta: A.**

- **A.** Corretta: rete, DHCP, ACL e controlli separati; e il telefono è più facile da riconoscere.
- **B.** Il PCP sta in qualunque etichetta 802.1Q, di qualunque VLAN.
- **C.** Marcano tranquillamente sia il CoS sia il DSCP.
- **D.** La banda della porta è la stessa.

Rileggi [29.4 in L29](L29_bordo_rete.md#L29_4).

<a id="S-V-L71-09"></a>
### Soluzione V-L71-09

(1) `255.255.255.224` è la maschera: nell'ACL serve la **wildcard**, `0.0.0.31`. (2) Le videochiamate usano **UDP**, non TCP. Corretta: `permit udp 192.168.10.160 0.0.0.31 any range 3478 3481`. Rileggi [56.2 in L56](L56_acl_estese.md#L56_2) e [56.3](L56_acl_estese.md#L56_3).

<a id="S-V-L71-10"></a>
### Soluzione V-L71-10

**Falso.** La copia arriverebbe dopo almeno un'altra andata e ritorno, quando quella fettina andava già suonata. Intanto TCP terrebbe fermi i pacchetti successivi, per consegnarli in ordine: pause invece di piccoli scatti. Rileggi [22.3 in L22](L22_tcp_udp.md#L22_3).

<a id="S-V-L71-11"></a>
### Soluzione V-L71-11

1200 MB × 8 = 9600 Mbit. A 20 Mbit/s: 9600 ÷ 20 = **480 s**, 8 minuti. A 19 Mbit/s: 9600 ÷ 19 ≈ **505 s**, circa 25 secondi in più. È il prezzo della voce pulita. Rileggi [6.6 in L06](L06_velocita_e_misure.md#L06_6).

---

<a id="L71_K"></a>
## 71.14 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L71-01 | Obiettivi per la voce in una direzione? | Ritardo ≤ 150 ms, jitter ≤ 30 ms circa, perdita ≤ 1% circa |
| K-L71-02 | Banda di una telefonata G.711 su Ethernet? | Circa 87 kbit/s per direzione |
| K-L71-03 | Che cosa non fa la QoS? | Non crea banda: ordina e sacrifica quando c'è coda |
| K-L71-04 | CoS e DSCP: dove stanno e quanti bit? | CoS: etichetta 802.1Q, 3 bit. DSCP: intestazione IP, 6 bit |
| K-L71-05 | DSCP di EF? Regole di CSn e AFxy? | 46; 8n; 8x + 2y |
| K-L71-06 | Che cos'è il confine di fiducia? | Il punto da cui in poi si crede alle marche; prima si riscrivono |
| K-L71-07 | LLQ e CBWFQ? | LLQ: coda a priorità con tetto (`priority`). CBWFQ: quota minima (`bandwidth`) |
| K-L71-08 | Policing e shaping? | Scarta l'eccesso; lo trattiene in coda (solo in uscita) |
| K-L71-09 | Perché serve lo shaping davanti a una linea lenta? | Per far nascere la coda nel proprio router, dove agiscono le priorità |
| K-L71-10 | I tre passi della MQC? | `class-map`, `policy-map`, `service-policy` |
| K-L71-11 | Perché il policing in ingresso aiuta in download? | TCP vede le perdite, rallenta, e la coda del provider si svuota |

---

<a id="L71_F"></a>
## Fonti della lezione

- ITU-T, Raccomandazione G.114, *One-way transmission time*, 05/2003: limite di 400 ms per la pianificazione; la soglia di 150 ms viene dalle edizioni precedenti, richiamate nel testo.
- K. Nichols e altri, RFC 2474, 1998 (campo DS e *Class Selector*); J. Heinanen e altri, RFC 2597, 1999 (AF); B. Davie e altri, RFC 3246, 2002 (EF).
- J. Babiarz, K. Chan, F. Baker, *Configuration Guidelines for DiffServ Service Classes*, RFC 4594, 2006.
- H. Schulzrinne e altri, *RTP*, RFC 3550, 2003. ITU-T G.711 (codec a 64 kbit/s).
- Cisco, *Streamlined Small Branch Network System Assurance Guide*, capitolo «Features and Services»: jitter sotto 30 ms e perdita non oltre l'1% per la voce.
- Cisco, *Quality of Service Configuration Guide*, IOS XE 17.x, capitolo sul MQC, e *QoS: Congestion Management Configuration Guide*, IOS XE 17; *Catalyst 2960 Configuration Guide*, 12.2(55)SE, capitolo QoS (`mls qos`, porte non fidate).
- Cisco, *QoS Hierarchical Queueing Framework* (IOS 15.0M): nella politica figlia le percentuali si calcolano sullo shaping del genitore, se questo è il limite più basso: <https://www.cisco.com/en/US/docs/ios-xml/ios/qos_hrhqf/configuration/15-0m/qos-hrhqf.html>.
- Cisco, *NAT Order of Operation*, documento 6209 (in uscita la traduzione precede le code): <https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/6209-5.html>.
- Cisco Networking Academy, guida in linea di Packet Tracer, [elenco dei comandi del 2960](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html) (`mls qos trust`; nessuna voce `mls qos map`) e [del 4331](https://tutorials.ptnetacad.net/help/default/commandReference/4331_universal_security_16.6.4.html) (`match ip dscp`, `priority percent`, `shape average`) (versione 9.2, consultata il 22/12/2026).
- Cisco Networking Academy, attività Packet Tracer [3.3.12, *VLAN Configuration*](https://sites.radford.edu/~hlee3/classes/cs451_spring2026/lab/Cisco/CCNA2_v7_SRWE_spring2024/SRWE%20v7%20Student%20Packet%20Tracer%20Source%20Files/3.3.12%20Packet%20Tracer%20-%20VLAN%20Configuration.docx): `mls qos trust cos` e VLAN voce. Copia per studenti ospitata dalla Radford University, consultata il 22/12/2026.

Gli output sono ricostruiti e abbreviati con `…`; i totali e le velocità sono coerenti fra loro e ricontrollati con Python. La forma di `show policy-map interface` cambia con la piattaforma. L'uso di AF31 o CS3 per la segnalazione dipende dal modello e dalla versione dei telefoni. Lo Studio Legale Morandi è inventato.

---

[← Lezione 70 · BGP: parlare con Internet](L70_bgp.md) · [Indice](../README.md#indice) · [Lezione 72 · SD-WAN e sedi moderne →](L72_sdwan.md)
