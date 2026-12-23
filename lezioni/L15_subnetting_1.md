<a id="l15"></a>
# Lezione 15 · Subnetting 1: trovare rete, broadcast e host

*Parte III · Indirizzi e destinazioni*

| | |
| --- | --- |
| **Durata** | Circa due ore e mezza. Conviene dividerla in due sedute, con la pausa dopo il paragrafo 15.6. |
| **Ti serve** | Carta, matita e, se vuoi, la calcolatrice del telefono. Niente laboratorio. |
| **Prima di questa lezione** | [L04 Bit, byte e numeri binari](L04_bit_byte_binario.md) e [L13 IPv4: indirizzo, maschera e gateway](L13_ipv4.md) |
| **Esame CCNA v2.0** | 1.3: *Troubleshoot IPv4 address configuration, assignment, and subnetting (public and private)* |

**Alla fine di questa lezione saprai:**

1. dire quanti indirizzi contiene una rete partendo dal suo prefisso, per esempio `/26`;
2. trovare, dato un indirizzo con il suo prefisso, l'**indirizzo di rete**, l'**indirizzo di broadcast**, il **primo** e l'**ultimo host**;
3. farlo in due modi, con i **bit** e con i **blocchi**, e usare un modo per controllare l'altro;
4. capire se due indirizzi appartengono alla stessa rete;
5. accorgerti di un errore di configurazione come quello che stai per incontrare nell'officina.

---

<a id="l15_1"></a>
## 15.1 Il problema di oggi: il tablet che funziona a metà

È martedì e all'Officina Rossi è arrivato un tablet nuovo per il magazzino. Serve a Giorgio, il magazziniere, per tre cose: stampare le etichette dei ricambi, consultare il gestionale e ordinare i pezzi dal sito del fornitore.

Il tecnico mandato dal venditore del tablet (non quello che conosci) l'ha configurato in fretta, copiando le impostazioni da un altro cliente, e se n'è andato. Dopo un'ora Marta ti chiama:

> «Il tablet stampa le etichette, quindi la rete funziona. Però il gestionale non si apre e Internet nemmeno. Il Wi-Fi è pieno. Ci dai un'occhiata?»

Apri le impostazioni del tablet e trovi questo:

| Impostazione | Valore sul tablet |
| --- | --- |
| Indirizzo IP | 192.168.10.200 |
| Maschera | 255.255.255.192 |
| Gateway | 192.168.10.1 |

Sai già (lo hai visto in [L13](L13_ipv4.md)) che la rete dell'officina è `192.168.10.0/24`, cioè maschera 255.255.255.0. Il router della scatoletta, che fa da gateway, è `192.168.10.1`. Il server del gestionale è `192.168.10.10`. L'etichettatrice, installata il mese scorso, è `192.168.10.210`.

<a id="f-l15-01"></a>
**Figura 15.1**

![Schema della rete: uno switch collega router, server, etichettatrice e access point. Il tablet, collegato via Wi-Fi, ha maschera 255.255.255.192 mentre tutti gli altri hanno 255.255.255.0.](../figure/L15/F-L15-01.svg)

La rete dell'officina dopo l'arrivo del tablet. Tutti gli apparati usano la maschera 255.255.255.0, tranne il tablet. Per chiarezza router e access point sono disegnati separati: nell'officina, per ora, stanno tutti e due nella scatoletta del provider.

Qualcosa non torna, ma cosa? L'indirizzo del tablet sembra a posto: comincia per 192.168.10 come tutti gli altri. Il gateway è quello giusto. Resta la maschera, diversa da quella degli altri apparati. Ma una maschera diversa può davvero far funzionare *una* stampante e non il resto?

Alla fine di questa lezione saprai rispondere con certezza, e capirai perché il sintomo «funziona a metà» è un indizio prezioso.

<a id="l15_p"></a>
### Prova a indovinare

Prima di leggere la spiegazione, prova a rispondere. Non c'è un voto e puoi sbagliare tranquillamente: serve a te. Fra un'ora potrai confrontare la tua risposta con quello che avrai imparato, e ti accorgerai di che cosa è cambiato nel tuo modo di ragionare. Scrivi la risposta su un foglio, anche solo la lettera.

<a id="p-l15-01"></a>
**Prova a indovinare · P-L15-01** · *previsione*

Secondo il tablet (indirizzo 192.168.10.200, maschera 255.255.255.192), il router `192.168.10.1` si trova nella sua stessa rete?

- **A.** Sì: i primi tre ottetti coincidono.
- **B.** Sì: il gateway è sempre nella rete dell'host.
- **C.** No: il router dovrebbe avere l'indirizzo .193.
- **D.** No: la maschera lo esclude.

<a id="p-l15-02"></a>
**Prova a indovinare · P-L15-02** · *previsione*

Quanti indirizzi pensi che contenga una rete con maschera 255.255.255.192? Va bene anche andare a intuito.

- **A.** 192
- **B.** 26
- **C.** 64
- **D.** 256

Tieni da parte le tue risposte. Torneremo su P-L15-01 nel paragrafo 15.5 e su P-L15-02 nel paragrafo 15.3.

<a id="l15_r"></a>
### Cosa ti serve già sapere

Tre domande lampo per controllare di avere gli attrezzi pronti. Se una risposta non ti viene, non andare avanti a fatica: apri la lezione indicata, rileggi il paragrafo e poi torna qui. Ci vogliono dieci minuti e ne risparmi un'ora.

<a id="r-l15-01"></a>
**Controllo lampo · R-L15-01**

Scrivi 200 in binario, usando 8 bit.

<details>
<summary>Riscontro</summary>

**11001000.** I pesi delle posizioni, da sinistra, sono 128, 64, 32, 16, 8, 4, 2, 1. Ti servono 128 + 64 + 8 = 200, quindi metti un 1 sotto 128, 64 e 8 e uno 0 sotto gli altri.

Se ti sei bloccato, rileggi la [conversione da decimale a binario in L04](L04_bit_byte_binario.md#l04_4).

</details>

<a id="r-l15-02"></a>
**Controllo lampo · R-L15-02**

Che cosa significa scrivere `192.168.10.0/24`? Quale maschera corrisponde a `/24`?

<details>
<summary>Riscontro</summary>

Il numero dopo la barra è il **prefisso**: indica quanti bit, contando da sinistra, sono a 1 nella maschera. `/24` vuol dire 24 bit a 1, cioè i primi tre ottetti tutti a 1: **255.255.255.0**.

Se ti sei bloccato, rileggi la [notazione con il prefisso in L13](L13_ipv4.md#l13_3).

</details>

<a id="r-l15-03"></a>
**Controllo lampo · R-L15-03**

Quanto fa l'operazione AND fra 1 e 0? E fra 1 e 1?

<details>
<summary>Riscontro</summary>

1 AND 0 = **0**; 1 AND 1 = **1**. L'AND dà 1 solo quando entrambi i bit valgono 1. In L13 l'hai usato per ricavare la rete di un host: la maschera «lascia passare» i bit dove ha 1 e azzera quelli dove ha 0.

Se ti sei bloccato, rileggi [l'AND bit a bit in L13](L13_ipv4.md#l13_4).

</details>

---

<a id="l15_2"></a>
## 15.2 Una rete è un blocco di indirizzi

Partiamo da un'immagine. Pensa a una via con i numeri civici. Tutte le case di via Roma hanno in comune il nome della via. Ciò che le distingue è il numero civico.

Un indirizzo IPv4 funziona allo stesso modo: una parte dice **in quale rete** si trova il dispositivo (la «via»), l'altra dice **quale dispositivo** è dentro quella rete (il «civico»). Il prefisso, cioè il numero dopo la barra, indica dove finisce la prima parte e comincia la seconda.

Un indirizzo IPv4 è fatto di 32 bit. Con `/24`:

- i primi **24 bit** sono la **parte di rete**: sono uguali per tutti i dispositivi della rete;
- gli ultimi **8 bit** sono la **parte host**: cambiano da un dispositivo all'altro.

La parola **host** indica qualunque apparato che ha un indirizzo IP: un PC, una stampante, un tablet, l'interfaccia di un router.

Fin qui niente di nuovo rispetto a L13. Il punto nuovo è questo: **il confine non deve per forza cadere alla fine di un ottetto.** Può trovarsi dopo 26 bit, dopo 20, dopo 29: in qualunque posizione da 0 a 32. Ed è proprio quello che succede sul tablet: 255.255.255.192 corrisponde a `/26`.

> **Dove l'analogia smette di funzionare.** Nelle vie i civici possono essere sparsi, con buchi e numeri «bis». In una rete IP no: gli indirizzi di una rete sono **tutti consecutivi**, senza buchi, e formano un **blocco**. Il blocco comincia e finisce in punti precisi, che fra poco impareremo a calcolare.

<a id="f-l15-02"></a>
**Figura 15.2**

![I 32 bit dell'indirizzo 192.168.10.200 divisi in 26 bit di rete e 6 bit host](../figure/L15/F-L15-02.svg)

Con `/26` il confine cade dentro il quarto ottetto: i primi 26 bit identificano la rete, gli ultimi 6 il dispositivo.

<a id="l15_2_1"></a>
### 15.2.1 Dal prefisso alla maschera, e ritorno

In L13 hai incontrato soprattutto la maschera 255.255.255.0, dove ogni ottetto è tutto a 1 (255) o tutto a 0. Ora il confine può cadere a metà di un ottetto, e quell'ottetto della maschera avrà alcuni 1 a sinistra e degli 0 a destra. Che numero decimale viene fuori?

Basta usare i pesi delle posizioni che conosci da L04: 128, 64, 32, 16, 8, 4, 2, 1. Gli 1 della maschera stanno sempre **a sinistra**, uno dopo l'altro, senza buchi. Quindi:

- un solo bit a 1 vale 128;
- due bit a 1 valgono 128 + 64 = **192**;
- tre bit a 1 valgono 192 + 32 = **224**;
- e così via: ogni bit a 1 in più **aggiunge il peso successivo**.

<a id="t-l15-02"></a>
*Tabella 15.1 · I nove valori possibili di un ottetto della maschera*

| Bit a 1 nell'ottetto | Binario | Decimale | Come si ottiene |
| --- | --- | --- | --- |
| 0 | `00000000` | 0 | — |
| 1 | `10000000` | 128 | 128 |
| 2 | `11000000` | 192 | 128 + 64 |
| 3 | `11100000` | 224 | 192 + 32 |
| 4 | `11110000` | 240 | 224 + 16 |
| 5 | `11111000` | 248 | 240 + 8 |
| 6 | `11111100` | 252 | 248 + 4 |
| 7 | `11111110` | 254 | 252 + 2 |
| 8 | `11111111` | 255 | 254 + 1 |

Un ottetto della maschera può valere **solo** uno di questi nove numeri. Se vedi una maschera come 255.255.255.200, sai subito che è sbagliata: 200 = `11001000` ha degli 0 in mezzo agli 1.

**Dal prefisso alla maschera.** Esempio: `/26`. Riempi gli ottetti da sinistra a 8 bit per volta: 8 + 8 + 8 = 24, ne restano 2 per il quarto ottetto. Due bit a 1 valgono 192. Maschera: **255.255.255.192**.

**Dalla maschera al prefisso.** Esempio: 255.255.240.0. Due ottetti da 255 fanno 16 bit; 240 vale quattro bit a 1 (lo leggi nella tabella, oppure ricordi che 128 + 64 + 32 + 16 = 240); l'ultimo ottetto, 0, non ne aggiunge. Prefisso: 16 + 4 = **/20**.

<a id="q-l15-11"></a>
**Ferma e prova · Q-L15-11** · *scelta singola*

Quale maschera corrisponde a `/27`?

- **A.** 255.255.255.27
- **B.** 255.255.255.192
- **C.** 255.255.255.224
- **D.** 255.255.255.240

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.** 27 − 24 = 3 bit a 1 nel quarto ottetto: 128 + 64 + 32 = 224.

- **A.** Il prefisso conta i bit a 1, non è il valore di un ottetto. E 27 non è neppure uno dei nove valori possibili della tabella.
- **B.** 192 sono **due** bit a 1: è la maschera di un `/26`.
- **C.** Giusto.
- **D.** 240 sono **quattro** bit a 1: è la maschera di un `/28`.

</details>

Per tutta la lezione chiameremo:

- **p** il numero di bit del prefisso (il numero dopo la barra);
- **h** il numero di bit host, cioè quelli rimasti: **h = 32 − p**.

Con `/26`, h = 32 − 26 = 6. Con `/24`, h = 8. Con `/30`, h = 2.

<a id="q-l15-01"></a>
**Ferma e prova · Q-L15-01** · *scelta singola*

Un indirizzo ha prefisso `/27`. Quanti bit host ha?

- **A.** 27
- **B.** 8
- **C.** 3
- **D.** 5

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** 27 sono i bit di **rete**, cioè il prefisso stesso. I bit host sono quelli che restano.
- **B.** 8 sono i bit host di un `/24`. Qui il confine è spostato di tre bit verso destra, quindi i bit host sono tre di meno.
- **C.** 3 è di quanto il prefisso supera 24, cioè quanti bit di rete sono «entrati» nel quarto ottetto. È un numero utile, ma non è quello richiesto.
- **D.** Giusto: 32 − 27 = 5.

</details>

<a id="q-l15-02"></a>
**Ferma e prova · Q-L15-02** · *scelta singola*

Nella rete `192.168.10.0/24` ci sono il server `192.168.10.10` e l'etichettatrice `192.168.10.210`. Quale parte dei loro indirizzi è **obbligatoriamente** uguale?

- **A.** Tutti e quattro gli ottetti.
- **B.** I primi tre ottetti.
- **C.** Solo il primo ottetto.
- **D.** Nessuna: basta che siano collegati allo stesso switch.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Se fossero uguali tutti e quattro, i due apparati avrebbero lo stesso indirizzo: sarebbe un conflitto.
- **B.** Giusto: con `/24` i primi 24 bit, cioè tre ottetti, sono la parte di rete e devono coincidere. Il quarto ottetto è la parte host.
- **C.** Il prefisso è 24, non 8. Guardare solo il primo ottetto è un'abitudine che viene dalle vecchie «classi» di indirizzi, un sistema abbandonato da tempo di cui parliamo in [L14](L14_indirizzi_speciali.md): oggi conta solo il prefisso.
- **D.** Lo switch li collega fisicamente, ma due host si considerano nella stessa rete IP solo se hanno la stessa parte di rete. È esattamente il problema del tablet.

</details>

---

<a id="l15_3"></a>
## 15.3 Quanti indirizzi ci sono in un blocco

Se la parte host ha h bit, quanti indirizzi diversi possiamo formare? Ragioniamo un bit alla volta.

- Con **1** bit host abbiamo due possibilità: 0 e 1.
- Con **2** bit: 00, 01, 10, 11. Sono quattro.
- Con **3** bit: otto possibilità. Ogni volta che aggiungiamo un bit, le combinazioni **raddoppiano**, perché ogni combinazione precedente può proseguire con uno 0 o con un 1.

Quindi un blocco con h bit host contiene **2ʰ indirizzi** (2 elevato alla h: il prodotto di h fattori 2, per esempio 2⁶ = 2×2×2×2×2×2 = 64).

<a id="f-l15-03"></a>
**Figura 15.3**

![Con un bit host ci sono 2 combinazioni, con due bit 4, con tre bit 8: ogni bit in più raddoppia il numero di indirizzi.](../figure/L15/F-L15-03.svg)

Ogni bit host in più raddoppia il numero di indirizzi del blocco.

Ora la risposta a **P-L15-02**. Con maschera 255.255.255.192, cioè `/26`, h = 6 e gli indirizzi sono 2⁶ = **64**. Se avevi risposto 192 o 26 hai preso un numero che compare nella maschera o nel prefisso: è un errore molto facile da fare, ed è proprio per scoprirlo che te l'abbiamo chiesto. Il numero della maschera non dice *quanti* indirizzi ci sono: dice *dove* sta il confine. E se avevi risposto 256, hai contato gli indirizzi di un `/24`: è l'intera rete dell'officina, non quella che si è costruito il tablet.

<a id="l15_3_1"></a>
### 15.3.1 Due indirizzi che non puoi dare a nessuno

In ogni blocco ordinario due indirizzi hanno un ruolo speciale e non si assegnano ai dispositivi:

- l'**indirizzo di rete**, con tutti i bit host a **0**. È il «nome» del blocco: quello che scrivi quando parli della rete intera, per esempio nelle tabelle di routing che incontrerai in L34;
- l'**indirizzo di broadcast**, con tutti i bit host a **1**. È l'indirizzo «per tutti»: un pacchetto inviato lì è destinato a tutti gli host del blocco. Ricordi in L11 il MAC di broadcast `ff:ff:ff:ff:ff:ff`? Qui c'è l'equivalente al livello IP.

Gli indirizzi assegnabili ai dispositivi (si dice anche **host validi** o **utilizzabili**) sono quindi:

**host utilizzabili = 2ʰ − 2**

Il **primo host** è l'indirizzo subito dopo quello di rete; l'**ultimo host** è quello subito prima del broadcast.

<a id="t-l15-01"></a>
*Tabella 15.2 · Prefissi da /24 a /30*

| Prefisso | Maschera | Bit host (h) | Indirizzi (2ʰ) | Host utilizzabili (2ʰ − 2) |
| --- | --- | --- | --- | --- |
| /24 | 255.255.255.0 | 8 | 256 | 254 |
| /25 | 255.255.255.128 | 7 | 128 | 126 |
| /26 | 255.255.255.192 | 6 | 64 | 62 |
| /27 | 255.255.255.224 | 5 | 32 | 30 |
| /28 | 255.255.255.240 | 4 | 16 | 14 |
| /29 | 255.255.255.248 | 3 | 8 | 6 |
| /30 | 255.255.255.252 | 2 | 4 | 2 |

Non devi impararla a memoria oggi. Prova piuttosto a ricostruirne una riga da solo partendo da h: se ci riesci, la tabella ti servirà solo per controllare.

> **Errore tipico · Dimenticare il «− 2» (o metterlo dove non serve).**
> Due errori speculari. Il primo: dire che un `/27` ha 32 host. Ha 32 *indirizzi*, ma due sono riservati, quindi gli host sono 30. Il secondo: togliere 2 quando la domanda chiede quanti **indirizzi** contiene il blocco. Prima di rispondere, rileggi la domanda e chiediti: *indirizzi* o *host*?

<a id="q-l15-03"></a>
**Ferma e prova · Q-L15-03** · *calcolo*

Una rete ha prefisso `/28`. Quanti indirizzi contiene? Quanti host utilizzabili?

<details>
<summary>Riscontro</summary>

**16 indirizzi, 14 host utilizzabili.** h = 32 − 28 = 4; 2⁴ = 16; 16 − 2 = 14.

Se hai risposto 28 o 240, hai usato il prefisso o la maschera come se fossero un conteggio: torna all'inizio del paragrafo 15.3. Se hai risposto 4, hai calcolato h ma non hai fatto la potenza.

</details>

<a id="q-l15-04"></a>
**Ferma e prova · Q-L15-04** · *scelta singola*

Un blocco ha 3 bit host. Quanti dispositivi puoi indirizzare?

- **A.** 6
- **B.** 8
- **C.** 3
- **D.** 5

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: 2³ − 2 = 6. È un `/29`.
- **B.** 8 è il numero di **indirizzi** (2³). Due sono riservati: rete e broadcast.
- **C.** 3 è il numero di bit, non di combinazioni. Con 3 bit si formano 2 × 2 × 2 = 8 combinazioni.
- **D.** Probabilmente hai tolto 3 a 8 (i bit invece dei 2 indirizzi riservati), oppure hai fatto 2 + 3. Le combinazioni si ottengono moltiplicando 2 per sé stesso tante volte quanti sono i bit (2 × 2 × 2 = 8), poi si tolgono esattamente 2 indirizzi.

</details>

<a id="q-l15-05"></a>
**Ferma e prova · Q-L15-05** · *vero o falso, con motivazione*

«L'indirizzo `192.168.10.192` con prefisso `/26` è un buon indirizzo da dare a una stampante.» Vero o falso? Prova a motivare la risposta, anche se non hai ancora fatto i calcoli: ragiona su quali bit host ha.

<details>
<summary>Riscontro</summary>

**Falso.** 192 in binario è `11000000`. Con `/26` gli ultimi 6 bit sono la parte host e qui valgono tutti 0: è l'**indirizzo di rete** del blocco, che non si assegna a nessun dispositivo.

Se non sapevi come cominciare, niente paura: è esattamente quello che impariamo a fare nel prossimo paragrafo.

</details>

---

<a id="l15_4"></a>
## 15.4 Metodo dei bit: vedere la rete con i propri occhi

Ora mettiamo insieme tutto e risolviamo il caso del tablet. Il primo metodo è lento ma **non sbaglia mai**, perché mostra esattamente che cosa succede ai bit. Il secondo, che vedremo in 15.6, è molto più veloce. Imparali entrambi: il primo per capire, il secondo per lavorare. Quando avrai un dubbio, userai il primo per controllare il secondo.

<a id="es-l15-01"></a>
**Esempio svolto · ES-L15-01** · 192.168.10.200/26

**Passo 1. Quanti bit host?** h = 32 − 26 = 6. Il confine cade nel **quarto ottetto**, perché 24 < 26 < 32. I primi tre ottetti (192.168.10) sono interamente parte di rete e resteranno uguali. Possiamo concentrarci sul quarto, quello che contiene il confine: lo chiameremo **ottetto interessante**.

**Passo 2. Scrivi in binario l'ottetto interessante dell'indirizzo e della maschera.**

| | Decimale | Binario |
| --- | --- | --- |
| Indirizzo (4° ottetto) | 200 | `11 001000` |
| Maschera (4° ottetto) | 192 | `11 000000` |

Abbiamo lasciato uno spazio fra i primi 2 bit e gli altri 6: a sinistra la parte di rete (i due bit che, sommati ai 24 dei primi ottetti, fanno 26), a destra i 6 bit host.

**Passo 3. Indirizzo di rete: tutti i bit host a 0.** È lo stesso risultato dell'AND con la maschera che conosci da L13: dove la maschera ha 1 il bit resta, dove ha 0 diventa 0.

`11 001000` AND `11 000000` = `11 000000` = **192**

Indirizzo di rete: **192.168.10.192**

**Passo 4. Broadcast: tutti i bit host a 1.** Tieni i bit di rete come sono e porta a 1 i sei bit host.

`11 111111` = **255**

Broadcast: **192.168.10.255**

**Passo 5. Primo e ultimo host.** Il primo è subito dopo la rete: **192.168.10.193**. L'ultimo è subito prima del broadcast: **192.168.10.254**.

**Passo 6. Controllo.** Da 192 a 255 compresi ci sono 255 − 192 + 1 = 64 indirizzi: corrisponde a 2⁶. L'indirizzo di partenza, 200, è fra 193 e 254. Tutto torna.

> **Perché quel «+ 1»?** Se conti gli indirizzi da 192 a 255 facendo solo la sottrazione, ottieni 63 e ne perdi uno: il primo. È come contare i giorni dal 1° al 5 del mese: sono 5, non 4.

<a id="f-l15-04"></a>
**Figura 15.4**

![Calcolo binario del quarto ottetto di 192.168.10.200/26: rete 192 e broadcast 255](../figure/L15/F-L15-04.svg)

Dall'indirizzo alla rete e al broadcast. I bit di rete restano identici; cambiano solo i 6 bit host, tutti a 0 per la rete e tutti a 1 per il broadcast.

Hai appena visto il metodo intero. Adesso tocca a te, ma con le rotelle: alcuni passaggi sono già fatti, gli altri li completi tu. Prova a riempire ogni spazio prima di andare al riscontro corrispondente.

<a id="cg-l15-01"></a>
**Caso guidato · CG-L15-01** · 192.168.10.77/27

1. h = 32 − 27 = **____**. L'ottetto interessante è il **quarto**.
2. 77 in binario: `010 01101`. La maschera `/27` nel quarto ottetto è 224: `111 00000`. (Lo spazio separa 3 bit di rete da 5 bit host.)
3. Rete: bit host a 0 → `010 00000` = **____** → indirizzo di rete 192.168.10.____
4. Broadcast: bit host a 1 → `010 11111` = **____** → 192.168.10.____
5. Primo host: 192.168.10.____; ultimo host: 192.168.10.____
6. Controllo: quanti indirizzi ci sono fra rete e broadcast compresi? Corrisponde a 2ʰ?

<details>
<summary>Riscontro</summary>

1. h = **5**.
2. (Già svolto: `010 01101` e `111 00000`.)
3. `01000000` = **64** → rete **192.168.10.64**.
4. `01011111` = 64 + 31 = **95** → broadcast **192.168.10.95**.
5. Primo host **192.168.10.65**, ultimo **192.168.10.94**.
6. 95 − 64 + 1 = 32 = 2⁵. ✔ E 77 sta fra 65 e 94. ✔

Se al punto 4 hai scritto 255, hai portato a 1 **tutti** gli 8 bit dell'ottetto, compresi i 3 di rete. Ricorda: i bit di rete non si toccano mai.

</details>

<a id="q-l15-06"></a>
**Ferma e prova · Q-L15-06** · *riordino*

Metti in ordine i passi del metodo dei bit.

- **A.** Porta a 1 tutti i bit host per ottenere il broadcast.
- **B.** Calcola h = 32 − p e individua l'ottetto interessante.
- **C.** Controlla che l'indirizzo di partenza cada dentro il blocco che hai trovato.
- **D.** Scrivi in binario l'ottetto interessante dell'indirizzo e della maschera.
- **E.** Porta a 0 tutti i bit host per ottenere l'indirizzo di rete.

<details>
<summary>Riscontro</summary>

**Ordine corretto: B, D, E, A, C.**

Rete e broadcast (E e A) si possono anche invertire: sono due operazioni indipendenti sugli stessi bit. Il controllo (C) va sempre per ultimo, perché verifica tutto ciò che hai fatto prima. Se lo salti, un errore di conversione passa inosservato.

</details>

---

<a id="l15_5"></a>
## 15.5 Torniamo al tablet

Adesso hai tutto quello che serve per capire il problema dell'officina.

Il tablet ha `192.168.10.200` con maschera 255.255.255.192, cioè `/26`. Hai appena calcolato che, **dal suo punto di vista**, la sua rete va da **192.168.10.192** a **192.168.10.255**, e i suoi «vicini» sono gli host da .193 a .254.

Rifacciamo allora la domanda di L13 per ogni destinazione: *è nella mia rete o no?*

| Destinazione | Indirizzo | È fra .192 e .255? | Che cosa conclude il tablet |
| --- | --- | --- | --- |
| Etichettatrice | 192.168.10.210 | Sì | È locale: la contatto direttamente. ✔ Funziona |
| Server gestionale | 192.168.10.10 | No | È remota: devo passare dal gateway |
| Sito del fornitore | su Internet | No | È remota: devo passare dal gateway |
| Gateway (router) | 192.168.10.1 | **No** | Il mio gateway è *fuori* dalla mia rete: non so raggiungerlo |

Ecco la risposta a **P-L15-01**: è la **D**. Il gateway deve stare nella stessa rete dell'host, perché l'host lo raggiunge direttamente, senza intermediari. Con la maschera sbagliata, il tablet si è costruito una rete piccola, di 64 indirizzi, e il router ne è rimasto fuori. Davanti a una configurazione così i sistemi operativi reagiscono in modi diversi: alcuni la rifiutano, altri mostrano un avviso, altri ancora provano a usare lo stesso quel gateway. Il tablet di Giorgio non ci riesce, e per lui tutto ciò che non è «vicino» è irraggiungibile. La regola da ricordare, anche all'esame, non cambia: un gateway fuori dalla rete dell'host è un errore di configurazione.

Se avevi scelto la **A** («i primi tre ottetti coincidono»), avevi applicato la regola del `/24` a una rete che non è un `/24`. È un errore utilissimo da aver fatto *adesso*, su carta, invece che davanti a un cliente. La **B** descrive come *dovrebbe* essere una configurazione corretta, ma il tablet non controlla le buone intenzioni: applica la maschera che ha. La **C** individua il blocco giusto, ma sposta la colpa sul router: il router serve tutta l'officina, ed è il tablet a essere configurato male.

Ora il sintomo «funziona a metà» ha senso. L'etichettatrice ha un indirizzo che per caso cade nel piccolo blocco del tablet, quindi funziona; tutto il resto no. E l'etichettatrice risponde senza problemi, perché lei ha la maschera giusta (`/24`) e dal *suo* punto di vista il tablet è un vicino. Ricordalo: ogni host decide da solo, con la propria maschera. Quando una parte della rete funziona e un'altra no, **controlla la maschera**: è un errore facile da fare e difficile da notare.

<a id="f-l15-05"></a>
**Figura 15.5**

![I 256 indirizzi da 192.168.10.0 a 192.168.10.255 divisi in quattro blocchi da 64; il tablet e l'etichettatrice cadono nell'ultimo, il router e il server nel primo](../figure/L15/F-L15-05.svg)

Con la maschera `/26` il tablet «vede» solo l'ultimo blocco da 64. Il router e il server stanno nel primo blocco: per il tablet sono fuori dalla rete.

**La correzione.** Il problema non è l'indirizzo, è la maschera. Basta impostare sul tablet **255.255.255.0** (`/24`), come su tutti gli altri apparati. Così la rete del tablet va da 192.168.10.0 a 192.168.10.255, il gateway è un «vicino» e tutto funziona.

> **Nel mondo reale.** «Copiare le impostazioni da un altro cliente» è un modo facile per creare guasti come questo. Quel tecnico ha copiato una maschera giusta *per un'altra rete*. Quando configuri un dispositivo, ricava **sempre** indirizzo, maschera e gateway dal piano della rete in cui lo stai installando. Nell'officina, quel piano lo scriverai insieme a Marta nella lezione [L17](L17_subnetting_3.md).

---

<a id="l15_6"></a>
## 15.6 Metodo dei blocchi: la scorciatoia

Il metodo dei bit funziona sempre, ma scrivere ogni volta i numeri in binario è lento. Osserva però i risultati della Figura 15.5: con `/26` i blocchi cominciano a 0, 64, 128, 192. Sono **multipli di 64**, cioè della dimensione del blocco. Non è un caso.

Un blocco comincia sempre dove i bit host valgono tutti 0. Nell'ottetto interessante, questo succede esattamente ai multipli della dimensione del blocco. Da qui nasce la scorciatoia.

**Passo 1. Trova l'ottetto interessante:** è quello in cui la maschera non vale né 255 né 0. Se non c'è, come con `/24` o `/16`, il confine cade esattamente fra due ottetti: prendi il primo ottetto in cui la maschera vale 0. Lì il blocco è 256 − 0 = 256, cioè l'ottetto varia per intero, da 0 a 255.

**Passo 2. Calcola la dimensione del blocco in quell'ottetto:**

**dimensione del blocco = 256 − valore della maschera nell'ottetto interessante**

Con 192: 256 − 192 = **64**.

**Passo 3. Trova il multiplo giusto.** Elenca i multipli della dimensione del blocco (0, 64, 128, 192…) e prendi **il più grande che non supera** il valore dell'indirizzo nell'ottetto interessante. Quello è l'ottetto interessante dell'indirizzo di rete.

**Passo 4. Trova il broadcast:** è il multiplo successivo **meno 1**.

**Passo 5. Completa l'indirizzo.** Gli ottetti *prima* di quello interessante restano uguali all'indirizzo di partenza. Quelli *dopo* valgono 0 nell'indirizzo di rete e 255 nel broadcast.

> **Perché 256 meno la maschera?** Nell'ottetto interessante la maschera ha degli 1 a sinistra e degli 0 a destra. Gli 0 sono i bit host di quell'ottetto. 192 = `11000000` ha sei 0, e 2⁶ = 64. Fare 256 − 192 è solo un modo rapido di contare: 256 è il totale dei valori possibili di un ottetto, 192 è la somma dei pesi dei bit di rete, e quello che resta è la dimensione del blocco. Se hai un dubbio, puoi sempre ricontare gli 0.

<a id="es-l15-02"></a>
**Esempio svolto · ES-L15-02** · 192.168.10.200/26 con il metodo dei blocchi

1. Maschera 255.255.255.**192**: l'ottetto interessante è il quarto.
2. Dimensione del blocco: 256 − 192 = **64**.
3. Multipli di 64: 0, 64, 128, **192**, 256. Il più grande che non supera 200 è **192**. Rete: **192.168.10.192**.
4. Multiplo successivo: 256; meno 1 = **255**. Broadcast: **192.168.10.255**.
5. Primo host .193, ultimo host .254.

È lo stesso risultato del metodo dei bit, in un terzo del tempo. Quando due metodi diversi danno lo stesso risultato, puoi fidarti: è il **controllo incrociato**.

<a id="es-l15-03"></a>
**Esempio svolto · ES-L15-03** · 10.0.0.150/28

1. `/28` → maschera 255.255.255.**240**. Ottetto interessante: il quarto.
2. Dimensione del blocco: 256 − 240 = **16**.
3. Il più grande multiplo di 16 che non supera 150. Invece di elencarli tutti, dividi: 150 ÷ 16 = 9 con resto 6. Il multiplo è 9 × 16 = **144**. Rete: **10.0.0.144**.
4. Multiplo successivo 160; meno 1 = **159**. Broadcast: **10.0.0.159**.
5. Primo host **10.0.0.145**, ultimo **10.0.0.158**. Gli host sono 16 − 2 = 14.

> **Errore tipico · Arrotondare per eccesso.** 150 ÷ 16 = 9,375. La tentazione è arrotondare a 10 e scrivere rete = 160, ma 160 è **più grande** di 150: l'indirizzo non può stare in un blocco che comincia dopo di lui. Si arrotonda sempre per **difetto**: tieni solo la parte intera della divisione (9) e moltiplicala per la dimensione del blocco (9 × 16 = 144).

<a id="q-l15-07"></a>
**Ferma e prova · Q-L15-07** · *scelta singola*

La maschera è 255.255.255.240. Qual è la dimensione del blocco?

- **A.** 240
- **B.** 16
- **C.** 15
- **D.** 4

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** 240 è il valore della maschera, non la dimensione del blocco: sottrailo da 256.
- **B.** Giusto: 256 − 240 = 16.
- **C.** Hai fatto 255 − 240. Il totale dei valori di un ottetto è 256 (da 0 a 255 compresi), non 255. È di nuovo il problema del «+ 1».
- **D.** 4 è il numero di bit host nell'ottetto (240 = `11110000`). La dimensione del blocco è 2⁴ = 16.

</details>

<a id="q-l15-08"></a>
**Ferma e prova · Q-L15-08** · *scelta singola*

Qual è l'indirizzo di rete di `192.168.1.100/27`?

- **A.** 192.168.1.96
- **B.** 192.168.1.64
- **C.** 192.168.1.100
- **D.** 192.168.1.128

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

`/27` → maschera 224 → blocco 256 − 224 = 32. Multipli di 32: 0, 32, 64, **96**, 128. Il più grande che non supera 100 è 96.

- **A.** Giusto.
- **B.** 64 è un multiplo di 32, ma non il più grande sotto 100: il blocco che comincia a 64 finisce a 95, e 100 ne resta fuori.
- **C.** Un indirizzo è di rete solo se i suoi bit host valgono tutti 0. 100 = `01100100` ha dei bit host a 1.
- **D.** 128 è più grande di 100: è l'errore dell'arrotondamento per eccesso.

</details>

<a id="ct-l15-01"></a>
**Caso tuo · CT-L15-01** · 192.168.50.130/25

Senza aiuti: trova rete, broadcast, primo e ultimo host e numero di host utilizzabili. Usa il metodo dei blocchi, poi controlla con il metodo dei bit.

<details>
<summary>Soluzione</summary>

`/25` → maschera 255.255.255.128 → blocco 256 − 128 = 128. Multipli: 0, **128**. 130 è nel blocco che comincia a 128.

| Rete | Broadcast | Primo host | Ultimo host | Host |
| --- | --- | --- | --- | --- |
| 192.168.50.128 | 192.168.50.255 | 192.168.50.129 | 192.168.50.254 | 126 |

Controllo con i bit: 130 = `1 0000010`. Con i 7 bit host a 0 si ottiene `1 0000000` = 128; con i bit host a 1 `1 1111111` = 255. ✔

</details>

> **Pausa consigliata.** Se stai facendo la lezione in due sedute, fermati qui. Prima di riprendere, prova a rifare a memoria su un foglio l'esempio ES-L15-01 con il metodo dei bit e ES-L15-03 con quello dei blocchi: è il miglior ripasso possibile.

---

<a id="l15_7"></a>
## 15.7 Quando il confine cade in un altro ottetto

Finora l'ottetto interessante era sempre il quarto. Le reti grandi, però, hanno prefissi più corti di 24, e allora il confine cade nel **terzo** ottetto (o addirittura nel secondo). La buona notizia è che il metodo non cambia: cambia solo **dove** guardi.

Prendiamo una rete aziendale più grande dell'officina: un fornitore di ricambi usa l'indirizzo `172.16.45.10/20`.

<a id="es-l15-04"></a>
**Esempio svolto · ES-L15-04** · 172.16.45.10/20

1. `/20`: 20 bit di rete. I primi due ottetti ne contengono 16; gli altri 4 sono nel **terzo** ottetto: `11110000` = 128 + 64 + 32 + 16 = 240. La maschera è **255.255.240.0** e l'ottetto interessante è il **terzo**.

   Prima di usare la scorciatoia, guardiamo i bit, come in ES-L15-01. I bit host sono h = 32 − 20 = **12**: 4 nel terzo ottetto e tutti gli 8 del quarto.

   | | 3° ottetto | 4° ottetto |
   | --- | --- | --- |
   | Indirizzo (45 . 10) | `0010 1101` | `00001010` |
   | Rete: bit host a 0 | `0010 0000` = 32 | `00000000` = 0 |
   | Broadcast: bit host a 1 | `0010 1111` = 47 | `11111111` = 255 |

   Ecco perché, nella scorciatoia, gli ottetti *dopo* quello interessante valgono 0 nella rete e 255 nel broadcast: sono fatti **solo** di bit host, quindi diventano tutti 0 o tutti 1.
2. Dimensione del blocco nel terzo ottetto: 256 − 240 = **16**.
3. Valore dell'indirizzo nel terzo ottetto: 45. Il più grande multiplo di 16 che non supera 45 è **32** (45 ÷ 16 = 2 con resto 13; 2 × 16 = 32).
4. Multiplo successivo 48; meno 1 = **47**.
5. Ora completa. Gli ottetti **prima** del terzo (172.16) restano uguali. L'ottetto **dopo** (il quarto) vale **0** nella rete e **255** nel broadcast.

| | Indirizzo |
| --- | --- |
| Rete | **172.16.32.0** |
| Broadcast | **172.16.47.255** |
| Primo host | **172.16.32.1** |
| Ultimo host | **172.16.47.254** |

Gli indirizzi del blocco sono 2¹² = **4096**. Puoi ritrovarli anche così: il terzo ottetto prende 16 valori (da 32 a 47) e per ciascuno il quarto ne prende 256; 16 × 256 = 4096. Gli host sono 4096 − 2 = **4094**.

Fermati un attimo sul risultato, perché contiene una sorpresa. Il primo host è `172.16.32.1` e l'ultimo `172.16.47.254`: **anche il terzo ottetto cambia** da un host all'altro. In questa rete `172.16.33.0`, che a prima vista sembra «un indirizzo di rete» perché finisce con .0, è un host perfettamente valido. Lo stesso vale per `172.16.40.255`, anche se finisce con .255. Non è la cifra finale a dire se un indirizzo è di rete o di broadcast: sono i **bit host**, tutti.

<a id="f-l15-06"></a>
**Figura 15.6**

![Il terzo ottetto da 0 a 255 diviso in blocchi da 16. L'indirizzo 172.16.45.10 cade nel blocco da 32 a 47, quindi la rete è 172.16.32.0 e il broadcast 172.16.47.255. Ogni valore del terzo ottetto contiene tutti i 256 valori del quarto.](../figure/L15/F-L15-06.svg)

Con `/20` il blocco si misura nel terzo ottetto: ogni «passo» di 16 nel terzo ottetto contiene 16 × 256 = 4096 indirizzi.

<a id="q-l15-09"></a>
**Ferma e prova · Q-L15-09** · *scelta singola*

In un indirizzo con prefisso `/20`, qual è l'ottetto interessante?

- **A.** Il secondo
- **B.** Il terzo
- **C.** Il quarto
- **D.** Dipende dalla classe dell'indirizzo

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Il secondo ottetto finisce al bit 16. Con 20 bit di rete il secondo ottetto è già tutto rete (255).
- **B.** Giusto: i bit da 17 a 24 formano il terzo ottetto e il confine cade al bit 20, lì in mezzo.
- **C.** Il quarto ottetto, con `/20`, è interamente host (maschera 0).
- **D.** Le classi sono un sistema abbandonato (L14). Il confine lo stabilisce solo il prefisso: /20 lo mette dopo il 20° bit, qualunque sia l'indirizzo.

</details>

<a id="cg-l15-02"></a>
**Caso guidato · CG-L15-02** · 10.20.130.5/18

1. `/18` → 16 bit nei primi due ottetti + **____** bit nel terzo. Maschera: 255.255.**____**.0
2. Dimensione del blocco nel terzo ottetto: 256 − ____ = **____**
3. Il più grande multiplo che non supera 130: **____**
4. Rete: 10.20.____.____ · Broadcast: 10.20.____.____
5. Primo host: ____ · Ultimo host: ____

<details>
<summary>Riscontro</summary>

1. 2 bit nel terzo ottetto → `11000000` = 192. Maschera **255.255.192.0**.
2. 256 − 192 = **64**.
3. Multipli: 0, 64, **128**, 192. Il più grande che non supera 130 è **128**.
4. Rete **10.20.128.0** · Broadcast **10.20.191.255** (multiplo successivo 192, meno 1 = 191; il quarto ottetto va a 255).
5. Primo host **10.20.128.1** · Ultimo host **10.20.191.254**. Gli host sono 2¹⁴ − 2 = 16.382.

Se nel broadcast hai scritto 10.20.191.0 oppure 10.20.128.255, hai sistemato un solo ottetto. Nel broadcast **tutti** i bit host valgono 1: quelli del terzo ottetto *e* tutti quelli del quarto.

</details>

<a id="q-l15-10"></a>
**Ferma e prova · Q-L15-10** · *scelta multipla (più risposte giuste)*

La rete è `172.16.32.0/20`. Quali di questi indirizzi puoi assegnare a un dispositivo di **quella** rete? Seleziona tutte le risposte corrette.

- **A.** 172.16.40.1
- **B.** 172.16.33.0
- **C.** 172.16.47.255
- **D.** 172.16.48.1
- **E.** 172.16.31.254

<details>
<summary>Riscontro</summary>

**Risposte corrette: A e B.** La rete va da 172.16.32.0 (rete) a 172.16.47.255 (broadcast).

- **A.** Corretta: 40 è fra 32 e 47 e l'indirizzo non è né rete né broadcast.
- **B.** Corretta, anche se finisce con .0: l'indirizzo di rete è solo 172.16.**32**.0. Qui il terzo ottetto vale 33, quindi non tutti i bit host sono a 0.
- **C.** È il **broadcast** del blocco: tutti i bit host a 1. Appartiene al blocco ma non si assegna.
- **D.** 48 è l'inizio del blocco **successivo** (48–63).
- **E.** 31 appartiene al blocco **precedente** (16–31).

</details>

<a id="ct-l15-02"></a>
**Caso tuo · CT-L15-02** · 172.30.77.200/21

Senza aiuti: maschera, rete, broadcast, primo e ultimo host, numero di host.

<details>
<summary>Soluzione</summary>

`/21` → 5 bit nel terzo ottetto → `11111000` = 248. Maschera **255.255.248.0**. Blocco 256 − 248 = **8**. Il più grande multiplo di 8 che non supera 77 è 72 (77 ÷ 8 = 9 resto 5; 9 × 8 = 72).

| Rete | Broadcast | Primo host | Ultimo host | Host |
| --- | --- | --- | --- | --- |
| 172.30.72.0 | 172.30.79.255 | 172.30.72.1 | 172.30.79.254 | 2046 |

Il .200 del quarto ottetto non conta: con `/21` il quarto ottetto è interamente host e varia liberamente da 0 a 255.

</details>

> **All'esame.** Le domande sul subnetting vanno risolte in fretta, senza calcolatrice. Allenati con il metodo dei blocchi finché ti viene in meno di un minuto. Se una risposta non ti convince, controllala con i bit soltanto sull'ottetto interessante: sono 8 bit, non 32. E occhio ai distrattori che finiscono con .0 o .255: non sono per forza reti o broadcast, come hai visto in Q-L15-10.

> **Sotto il cofano · Le eccezioni /31 e /32.** La regola «2ʰ − 2» vale per le reti ordinarie, quelle in cui collegare più dispositivi. Due casi la superano.
> - Un **/31** ha due soli indirizzi. Su un collegamento punto-punto fra due router (RFC 3021) si usano **entrambi**, senza rete né broadcast: altrimenti non resterebbe nulla.
> - Un **/32** indica **un solo indirizzo**. Non è una LAN: si usa per indicare un host preciso, per esempio una route verso un singolo indirizzo (L37) o, molto spesso, l'interfaccia di loopback di un router.
>
> Per ora ricorda soltanto che esistono e che sono casi speciali. Li ritroverai al momento giusto.

---

<a id="l15_8"></a>
## 15.8 Prova sul tuo computer

Facciamo un ultimo passo: applichiamo quanto imparato a una rete vera, quella di casa tua.

<a id="a-l15-01"></a>
**Attività · A-L15-01** · la tua rete

1. Apri un terminale. Su Windows: `ipconfig`. Su macOS: `ipconfig getifaddr en0` per l'indirizzo e `ipconfig getoption en0 subnet_mask` per la maschera (se nessuno dei due risponde, prova `en1` al posto di `en0`; se manca solo la maschera, forse l'indirizzo è impostato a mano: usa `ifconfig en0`, che la scrive in esadecimale dopo `netmask`, e `0xffffff00` è 255.255.255.0). Su Linux: `ip -4 addr` (qui la maschera compare già come prefisso, per esempio `/24`, e dopo `brd` di solito trovi il broadcast: un ottimo controllo del tuo calcolo).
2. Annota il tuo indirizzo IPv4 e la maschera (o il prefisso).
3. Calcola indirizzo di rete, broadcast, primo e ultimo host e numero di host.
4. Confronta: il tuo gateway (Windows: «Gateway predefinito»; macOS: `netstat -rn`; Linux: `ip route`, alla riga *default*) è dentro l'intervallo degli host? Deve esserlo.

<details>
<summary>Che cosa aspettarsi</summary>

Nella maggior parte delle case troverai una maschera 255.255.255.0 (`/24`) e un indirizzo che comincia per 192.168 o 10. In questo caso il calcolo è semplice: rete «x.x.x.0», broadcast «x.x.x.255». Se trovi una maschera diversa, per esempio 255.255.254.0 o 255.255.255.128, ancora meglio: hai un esercizio vero. Se il tuo indirizzo comincia per 169.254, il PC non ha ricevuto una configurazione: ne parliamo in [L14](L14_indirizzi_speciali.md) e in [L43](L43_dhcpv4.md).

</details>

---

<a id="l15_9"></a>
## 15.9 Spiegalo con parole tue

<a id="e-l15-01"></a>
**Spiegalo con parole tue · E-L15-01** · *risposta aperta*

Marta ti chiede: «Ma se l'indirizzo era giusto, perché cambiando solo quel numero strano è andato tutto a posto?». Scrivi una risposta di 4–6 righe che Marta, che non sa niente di reti, possa capire.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che la maschera stabilisce **quanto è grande** la rete che il dispositivo considera «sua»;
- spiega che con la maschera sbagliata la rete del tablet era troppo **piccola** e il router ne restava fuori;
- collega il sintomo alla causa: l'etichettatrice era «dentro»; il server e Internet erano «fuori», e per il tablet era «fuori» anche il router che serve a raggiungerli;
- non usa termini tecnici senza spiegarli.

**Esempio:** «La maschera dice al tablet quali indirizzi sono suoi vicini di casa. Il tecnico del venditore ne aveva messa una che rendeva il vicinato piccolissimo: solo 64 indirizzi, da .192 a .255. L'etichettatrice, che è al .210, ci rientrava per caso, quindi funzionava. Il gestionale, al .10, e Internet restavano fuori. Per uscire dal vicinato si passa dal router, ma anche lui, al .1, era rimasto fuori e il tablet non sapeva come raggiungerlo. Con la maschera giusta il vicinato comprende tutta l'officina: anche il gestionale è un vicino, e il router apre la strada per Internet.»

</details>

---

<a id="l15_10"></a>
## 15.10 Riepilogo

- Un indirizzo IPv4 ha 32 bit. Il **prefisso** `/p` divide i primi **p bit di rete** dagli ultimi **h = 32 − p bit host**. Il confine può cadere dentro qualunque ottetto.
- Gli indirizzi di una rete formano un **blocco** consecutivo di **2ʰ** indirizzi. Quelli assegnabili sono **2ʰ − 2**: si tolgono **rete** (bit host tutti a 0) e **broadcast** (bit host tutti a 1).
- **Metodo dei bit:** scrivi in binario l'ottetto interessante, porta i bit host a 0 per la rete e a 1 per il broadcast. È lento ma sicuro.
- **Metodo dei blocchi:** dimensione del blocco = 256 − maschera nell'ottetto interessante. In quell'ottetto la rete ha il più grande multiplo della dimensione del blocco che non supera il valore dell'indirizzo; il broadcast ha il multiplo successivo meno 1. Gli ottetti prima restano uguali; quelli dopo valgono 0 nella rete e 255 nel broadcast.
- Usa un metodo per **controllare** l'altro. Controlla sempre che l'indirizzo di partenza cada dentro il blocco, dalla rete al broadcast. Se coincide con uno dei due, non è un host utilizzabile.
- Un indirizzo che finisce con .0 o .255 **non** è per forza rete o broadcast: dipende da tutti i bit host.
- Il **gateway** deve stare nella stessa rete dell'host. Una maschera sbagliata può lasciarlo fuori: il sintomo tipico è che «funziona a metà».

<a id="f-l15-07"></a>
**Figura 15.7**

![Diagramma della procedura in cinque passi con un esempio svolto accanto e un riquadro di controllo finale.](../figure/L15/F-L15-07.svg)

La procedura completa in una pagina, da tenere vicino mentre ti eserciti.

---

<a id="l15_v"></a>
## 15.11 Verifica della lezione

Quattordici domande. Alcune riprendono lezioni precedenti, perché tornare su ciò che hai studiato giorni fa è il modo più efficace per fissarlo. Rispondi a tutte su un foglio **prima** di guardare le soluzioni, che trovi nel paragrafo 15.12. Per ogni risposta annota anche quanto ne sei sicuro: *sicuro*, *incerto*, *a caso*. Le risposte giuste date «a caso» vanno ripassate come quelle sbagliate.

<a id="v-l15-01"></a>
### V-L15-01 · calcolo

Per `192.168.50.130/25` hai già trovato i risultati nel caso CT-L15-01. Ora fai lo stesso, senza guardare, per **192.168.50.60/26**: rete, broadcast, primo e ultimo host.

<a id="v-l15-02"></a>
### V-L15-02 · calcolo

Per **10.1.1.45/29**: rete, broadcast, primo e ultimo host, numero di host utilizzabili.

<a id="v-l15-03"></a>
### V-L15-03 · scelta singola

Qual è il broadcast della rete a cui appartiene `192.168.7.66/28`?

- **A.** 192.168.7.80
- **B.** 192.168.7.255
- **C.** 192.168.7.78
- **D.** 192.168.7.79

<a id="v-l15-04"></a>
### V-L15-04 · scelta multipla (più risposte giuste)

Quali indirizzi sono host utilizzabili della rete `192.168.20.64/26`?

- **A.** 192.168.20.64
- **B.** 192.168.20.65
- **C.** 192.168.20.100
- **D.** 192.168.20.127
- **E.** 192.168.20.128
- **F.** 192.168.20.126

<a id="v-l15-05"></a>
### V-L15-05 · vero o falso, con motivazione

«I PC `192.168.5.20/28` e `192.168.5.40/28` sono nella stessa rete e possono comunicare senza passare dal gateway.»

<a id="v-l15-06"></a>
### V-L15-06 · trova l'errore

Un collega ha svolto questo calcolo. Trova l'errore e correggi il risultato.

> «10.0.0.150/28. Blocco: 256 − 240 = 16. 150 ÷ 16 = 9,375, arrotondo a 10. 10 × 16 = 160. Rete 10.0.0.160, broadcast 10.0.0.175.»

<a id="v-l15-07"></a>
### V-L15-07 · calcolo

Per **172.20.100.9/22**: maschera in decimale, rete, broadcast, primo e ultimo host, numero di host.

<a id="v-l15-08"></a>
### V-L15-08 · scenario

Un PC di un altro ufficio (non l'officina) è configurato così: indirizzo `192.168.30.70`, maschera `255.255.255.224`, gateway `192.168.30.95`. Il PC raggiunge le stampanti vicine ma non Internet. Qual è l'errore e come lo correggeresti? (Supponi che il router abbia un indirizzo valido nella rete del PC.)

<a id="v-l15-09"></a>
### V-L15-09 · ripasso L04 · calcolo

Scrivi 248 in binario a 8 bit. Quanti bit a 1 contiene?

<a id="v-l15-10"></a>
### V-L15-10 · ripasso L13 · scelta singola

L'host `192.168.10.200` deve inviare un pacchetto a `192.168.10.5`. Con maschera 255.255.255.0 e con maschera 255.255.255.192, la destinazione è locale o remota?

- **A.** Locale in entrambi i casi
- **B.** Remota con /24, locale con /26
- **C.** Locale con /24, remota con /26
- **D.** Remota in entrambi i casi

<a id="v-l15-11"></a>
### V-L15-11 · ripasso L11 · scelta singola

Un host invia un pacchetto all'indirizzo di broadcast della sua rete, `192.168.10.255`. Quale indirizzo MAC di destinazione userà il frame Ethernet?

- **A.** ff:ff:ff:ff:ff:ff
- **B.** Il MAC del router
- **C.** 00:00:00:00:00:00
- **D.** Il MAC dello switch

<a id="v-l15-12"></a>
### V-L15-12 · riordino

Metti in ordine i passi del metodo dei blocchi.

- **A.** Prendi il più grande multiplo che non supera il valore dell'indirizzo in quell'ottetto.
- **B.** Individua l'ottetto interessante.
- **C.** Completa: ottetti precedenti uguali, successivi a 0 (rete) o 255 (broadcast).
- **D.** Calcola 256 − maschera nell'ottetto interessante.
- **E.** Broadcast = multiplo successivo − 1.

<a id="v-l15-13"></a>
### V-L15-13 · abbinamento

Abbina ogni prefisso al numero di host utilizzabili.

| Prefisso | | Host |
| --- | --- | --- |
| 1. /25 | | a. 2 |
| 2. /27 | | b. 126 |
| 3. /29 | | c. 30 |
| 4. /30 | | d. 6 |

<a id="v-l15-14"></a>
### V-L15-14 · risposta aperta

Spiega perché `172.16.33.0` può essere un host valido. Fai un esempio di prefisso con cui lo è e uno con cui non lo è.

---

<a id="l15_s"></a>
## 15.12 Soluzioni ragionate

<a id="s-v-l15-01"></a>
### Soluzione V-L15-01

`/26` → blocco 64. Multipli: 0, **64**… Il più grande che non supera 60 è **0**.
Rete **192.168.50.0** · broadcast **192.168.50.63** · primo host **.1** · ultimo host **.62**.
Se hai scritto rete .64, hai preso il multiplo *successivo*: 64 è più grande di 60. Zero è un multiplo valido ed è il punto di partenza del primo blocco. Rileggi [15.6](#l15_6).

<a id="s-v-l15-02"></a>
### Soluzione V-L15-02

`/29` → maschera 248 → blocco 8. 45 ÷ 8 = 5 resto 5; 5 × 8 = **40**.
Rete **10.1.1.40** · broadcast **10.1.1.47** · primo **10.1.1.41** · ultimo **10.1.1.46** · **6** host (2³ − 2).

<a id="s-v-l15-03"></a>
### Soluzione V-L15-03

**Risposta corretta: D.** `/28` → blocco 16; 66 sta nel blocco 64–79.

- **A.** 80 è l'inizio del blocco **successivo**, cioè un indirizzo di rete. Hai dimenticato il «− 1».
- **B.** .255 sarebbe il broadcast di un `/24`. Con `/28` il broadcast cade alla fine del blocco da 16.
- **C.** .78 è l'**ultimo host**, non il broadcast.
- **D.** Corretta: multiplo successivo 80, meno 1 = 79.

<a id="s-v-l15-04"></a>
### Soluzione V-L15-04

**Risposte corrette: B, C, F.** La rete va da .64 (rete) a .127 (broadcast); gli host vanno da .65 a .126.

- **A.** .64 è l'indirizzo di **rete**.
- **B.** Corretta: è il primo host.
- **C.** Corretta: 100 è fra 65 e 126.
- **D.** .127 è il **broadcast**.
- **E.** .128 appartiene al blocco **successivo**.
- **F.** Corretta: è l'ultimo host.

<a id="s-v-l15-05"></a>
### Soluzione V-L15-05

**Falso.** Con `/28` i blocchi sono da 16: .20 sta nel blocco 16–31, .40 nel blocco 32–47. Sono in due reti diverse: per parlarsi hanno bisogno di un router. Il fatto che i primi tre ottetti siano uguali non basta (è l'errore della risposta A in P-L15-01).

<a id="s-v-l15-06"></a>
### Soluzione V-L15-06

L'errore è l'**arrotondamento per eccesso**. Il blocco che comincia a 160 non può contenere 150, che è più piccolo. Si prende la parte intera: 9 × 16 = **144**.
Risultato corretto: rete **10.0.0.144**, broadcast **10.0.0.159**. È l'esempio ES-L15-03: se ti è sfuggito, rileggi il box «Errore tipico» del paragrafo [15.6](#l15_6).

<a id="s-v-l15-07"></a>
### Soluzione V-L15-07

`/22` → 6 bit nel terzo ottetto → `11111100` = 252. Maschera **255.255.252.0**. Blocco 256 − 252 = **4**. Multiplo di 4 che non supera 100: **100** stesso (100 ÷ 4 = 25 esatto).
Rete **172.20.100.0** · broadcast **172.20.103.255** · primo **172.20.100.1** · ultimo **172.20.103.254** · host 2¹⁰ − 2 = **1022**.
Nota: quando il valore è già un multiplo, il blocco comincia proprio lì. «Non supera» comprende anche l'uguaglianza.

<a id="s-v-l15-08"></a>
### Soluzione V-L15-08

255.255.255.224 = `/27` → blocco 32. 70 sta nel blocco 64–95: rete .64, broadcast **.95**, host da .65 a .94.
Il gateway configurato, **.95**, è l'indirizzo di **broadcast** della rete del PC: non può essere l'indirizzo di un router. Le stampanti «vicine», cioè nello stesso blocco, sono raggiungibili direttamente, quindi funzionano. Tutto ciò che passa dal gateway no.
**Correzione:** impostare come gateway l'indirizzo reale del router in quella rete, uno fra .65 e .94, ma non .70, che è del PC (per convenzione spesso il primo, .65). Va letto nel piano della rete, non inventato.

<a id="s-v-l15-09"></a>
### Soluzione V-L15-09

**11111000**: 128 + 64 + 32 + 16 + 8 = 248. Contiene **5** bit a 1. Per questo 248, nell'ottetto interessante, indica 5 bit di rete in quell'ottetto: è la maschera di un `/29` (nel quarto ottetto) o di un `/21` (nel terzo).

<a id="s-v-l15-10"></a>
### Soluzione V-L15-10

**Risposta corretta: C.**

- **A.** Con `/26` la rete dell'host è .192–.255 e .5 ne resta fuori.
- **B.** È l'inverso: una maschera più lunga rende la rete più **piccola**, non più grande.
- **C.** Corretta: con `/24` tutto 192.168.10.x è locale; con `/26` .5 sta nel blocco 0–63, diverso da quello dell'host.
- **D.** Con `/24` i primi tre ottetti coincidono, quindi la destinazione è locale.

Se ti sei bloccato, rileggi la [decisione locale/remota in L13](L13_ipv4.md#l13_5).

<a id="s-v-l15-11"></a>
### Soluzione V-L15-11

**Risposta corretta: A.**

- **A.** Corretta: un pacchetto destinato a tutti gli host della rete viaggia in un frame destinato a tutte le schede, cioè al broadcast Ethernet.
- **B.** Il MAC del router si usa per le destinazioni remote. Il broadcast della propria rete è locale per definizione.
- **C.** 00:00:00:00:00:00 non è il broadcast. Non si usa come destinazione di un frame ordinario.
- **D.** Uno switch non è il destinatario dei frame che inoltra: li smista. Rileggi [L12](L12_switch.md).

<a id="s-v-l15-12"></a>
### Soluzione V-L15-12

**Ordine corretto: B, D, A, E, C.** Prima trovi *dove* guardare (B), poi *quanto* è grande il blocco (D), poi *dove* comincia (A) e *dove* finisce (E); infine ricomponi l'indirizzo intero (C).

<a id="s-v-l15-13"></a>
### Soluzione V-L15-13

**1-b, 2-c, 3-d, 4-a.** /25: 2⁷ − 2 = 126; /27: 2⁵ − 2 = 30; /29: 2³ − 2 = 6; /30: 2² − 2 = 2.

<a id="s-v-l15-14"></a>
### Soluzione V-L15-14

Un indirizzo è di rete solo se **tutti** i suoi bit host valgono 0, e quali bit sono host dipende dal prefisso.

- **È un host valido** con `/20` (rete 172.16.32.0, host da 172.16.32.1 a 172.16.47.254): il terzo ottetto 33 contiene bit host a 1. Va bene anche con `/22` (rete 172.16.32.0, broadcast 172.16.35.255) o con `/23` (rete 172.16.32.0, broadcast 172.16.33.255).
- **Non è un host** con `/24`: lì è l'indirizzo di rete di 172.16.33.0/24.

Una buona risposta cita il prefisso e mostra almeno un controllo con i blocchi o con i bit.

---

<a id="l15_k"></a>
## 15.13 Carte da ripasso

Ripassa queste carte domani, fra tre giorni e fra una settimana. Copri la colonna di destra e prova a rispondere.

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L15-01 | Con prefisso /p, quanti sono i bit host? | h = 32 − p |
| K-L15-02 | Quanti indirizzi ha un blocco con h bit host? E quanti host? | 2ʰ indirizzi, 2ʰ − 2 host |
| K-L15-03 | Come si riconosce l'indirizzo di rete? | Tutti i bit host a 0 |
| K-L15-04 | Come si riconosce il broadcast? | Tutti i bit host a 1 |
| K-L15-05 | Dimensione del blocco nell'ottetto interessante? | 256 − valore della maschera in quell'ottetto |
| K-L15-06 | Nel metodo dei blocchi, come trovi la rete? | Il più grande multiplo della dimensione del blocco che non supera il valore dell'indirizzo nell'ottetto interessante |
| K-L15-07 | Un indirizzo che finisce con .0 è sempre di rete? | No: dipende da tutti i bit host. Con /20, 172.16.33.0 è un host |
| K-L15-08 | Sintomo tipico di una maschera sbagliata? | «Funziona a metà»: raggiungi alcuni vicini ma non il gateway e ciò che sta oltre |
| K-L15-09 | Host utilizzabili di /26, /27, /28? | 62, 30, 14 |

---

<a id="l15_f"></a>
## Fonti della lezione

- J. Mogul, J. Postel, *Internet Standard Subnetting Procedure*, RFC 950, 1985: suddivisione in sottoreti e indirizzi riservati di rete e broadcast.
- V. Fuller, T. Li, *Classless Inter-domain Routing (CIDR)*, RFC 4632, 2006: notazione con prefisso, superamento delle classi.
- A. Retana e altri, *Using 31-Bit Prefixes on IPv4 Point-to-Point Links*, RFC 3021, 2000: il caso /31.
- Cisco, *200-301 CCNA v2.0 Exam Topics*, obiettivo 1.3.

Gli indirizzi degli esempi sono privati (RFC 1918) o scelti per l'esercizio. L'Officina Rossi e le sue configurazioni sono fittizie.

---

[← Lezione 14 · Pubblici, privati e speciali](L14_indirizzi_speciali.md) · [Indice](../README.md#indice) · [Lezione 16 · Subnetting 2: dividere una rete →](L16_subnetting_2.md)
