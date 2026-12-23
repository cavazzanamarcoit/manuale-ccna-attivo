<a id="l04"></a>
# Lezione 4 · Bit, byte e numeri binari

*Parte I · Il linguaggio delle macchine*

| | |
| --- | --- |
| **Durata** | Circa due ore. È una lezione da fare con la matita in mano: i calcoli si imparano facendoli. La pausa naturale è dopo il paragrafo 4.3. |
| **Ti serve** | Quaderno, matita, gomma. Per l'attività 4.8, la calcolatrice del tuo computer. |
| **Prima di questa lezione** | [L03 Che cos'è una rete](L03_che_cos_e_una_rete.md). Per i calcoli bastano le operazioni delle elementari: somma, sottrazione, raddoppio. |
| **Esame CCNA v2.0** | Base per l'obiettivo 1.3 (indirizzi IPv4 e subnetting): senza binario il subnetting non si capisce. Lo userai di nuovo in L05, L13, L15 e in molte altre lezioni. |

**Alla fine di questa lezione saprai:**

1. spiegare che cos'è un **bit** e perché le macchine usano solo 0 e 1;
2. dire quanti valori diversi si rappresentano con un certo numero di bit;
3. convertire un numero binario di 8 bit in decimale, con la tabella dei pesi **128 64 32 16 8 4 2 1**;
4. convertire un numero decimale da 0 a 255 in binario a 8 bit;
5. scrivere un indirizzo IPv4 in binario e spiegare perché nessuno dei suoi quattro numeri supera 255.

---

<a id="l04_1"></a>
## 4.1 Il problema di oggi: perché proprio 255?

Marta ha seguito il tuo consiglio e la sera, a casa, ha provato `ipconfig` sul suo portatile. Ti manda una foto dello schermo con una domanda:

> «Indirizzo 192.168.1.23, subnet mask 255.255.255.0. Ma chi ha scelto questi numeri? Perché 255 e non 100, o 1000? Sembrano messi a caso.»

Non sono messi a caso. Sono numeri «tondi», solo che sono tondi nella lingua del computer, non nella nostra. Il computer conta in **binario**, con due sole cifre, 0 e 1. In quella lingua 255 è tondo come per noi lo è 999. Oggi impari a leggerla.

<a id="l04_p"></a>
### Prova a indovinare

<a id="p-l04-01"></a>
**Prova a indovinare · P-L04-01** · *previsione*

Hai una fila di 8 interruttori, ognuno può stare acceso o spento. Quante combinazioni diverse puoi ottenere?

- **A.** 8
- **B.** 16
- **C.** 255
- **D.** 256

<a id="p-l04-02"></a>
**Prova a indovinare · P-L04-02** · *previsione*

Negli indirizzi come `192.168.1.23` nessuno dei quattro numeri supera mai 255. Perché, secondo te?

- **A.** È una convenzione scelta per comodità, si sarebbe potuto usare 999.
- **B.** Ogni numero occupa 8 bit, e con 8 bit non si va oltre 255.
- **C.** Perché i router più vecchi non sapevano contare oltre 255.
- **D.** Perché nessuna rete ha più di 255 dispositivi.

Le risposte arriveranno nei paragrafi 4.5 e 4.6.

<a id="l04_r"></a>
### Cosa ti serve già sapere

<a id="r-l04-01"></a>
**Controllo lampo · R-L04-01**

Nel numero 345, quanto «vale» la cifra 3? E la cifra 4?

<details>
<summary>Riscontro</summary>

Il 3 vale **300**, il 4 vale **40**: in un numero, una cifra vale di più quanto più sta a sinistra. È l'idea di **valore della posizione**, e userai esattamente la stessa idea per il binario. Se ti sembra strana, non preoccuparti: la riprendiamo passo passo nel paragrafo 4.3.

</details>

<a id="r-l04-02"></a>
**Controllo lampo · R-L04-02**

Parti da 1 e raddoppia sette volte. Scrivi tutti i numeri che ottieni.

<details>
<summary>Riscontro</summary>

**1, 2, 4, 8, 16, 32, 64, 128.** Sono i **pesi** delle posizioni del binario: li userai in tutta la lezione, letti da destra a sinistra. Se hai sbagliato un raddoppio, rifallo con calma: 16 + 16 = 32, 32 + 32 = 64, 64 + 64 = 128.

</details>

<a id="r-l04-03"></a>
**Controllo lampo · R-L04-03**

In L03 abbiamo detto che ogni pacchetto porta con sé due informazioni. Quali?

<details>
<summary>Riscontro</summary>

**Mittente** e **destinatario**. Sono scritti come indirizzi, e oggi scoprirai che per il computer un indirizzo è soltanto una fila di 0 e 1. Rileggi [3.4 in L03](L03_che_cos_e_una_rete.md#l03_4).

</details>

---

<a id="l04_2"></a>
## 4.2 Il bit: acceso o spento

Dentro un computer, e lungo un cavo di rete, non ci sono lettere né numeri. Ci sono segnali: una tensione elettrica più alta o più bassa, un lampo di luce in una fibra o il buio, un'onda radio in una forma o in un'altra. Nel caso più semplice, in ogni istante la macchina deve solo distinguere fra **due** stati.

Chiamiamo questi due stati **0** e **1**. Una singola informazione di questo tipo si chiama **bit**, da *binary digit*, cifra binaria. È la più piccola informazione possibile: sì o no, acceso o spento.

Perché solo due stati e non dieci, come le nostre cifre? Perché distinguere «acceso» da «spento» è facile e sicuro anche quando il segnale arriva disturbato, dopo cento metri di cavo o mille chilometri di fibra. Distinguere dieci livelli diversi sarebbe molto più delicato: un piccolo disturbo farebbe scambiare un 6 per un 7.

Con un solo bit diciamo poco. Ma mettendone in fila tanti possiamo rappresentare qualunque cosa: numeri, lettere, immagini, il preventivo di Marta. È quello che fanno tutte le macchine digitali.

<a id="f-l04-01"></a>
**Figura 4.1**

![Un interruttore spento rappresenta 0 e acceso rappresenta 1. La sequenza 1 0 1 1 è mostrata come segnale elettrico su un cavo, come impulsi di luce in una fibra e come onde radio.](../figure/L04/F-L04-01.svg)

Un bit è un interruttore: spento vale 0, acceso vale 1. Lo stesso bit può viaggiare come tensione su un cavo, come luce in una fibra, come onda radio.

---

<a id="l04_3"></a>
## 4.3 Il valore delle posizioni: da binario a decimale

Partiamo da ciò che sai già. Nel nostro sistema, il **decimale**, ci sono dieci cifre (da 0 a 9) e ogni posizione vale **dieci volte** quella alla sua destra: unità, decine, centinaia, migliaia.

| Posizione | centinaia | decine | unità |
| --- | --- | --- | --- |
| Peso | 100 | 10 | 1 |
| Cifra di 345 | 3 | 4 | 5 |
| Valore | 300 | 40 | 5 |

345 = 300 + 40 + 5. Niente di nuovo.

Nel **binario** le cifre sono solo due, 0 e 1, e ogni posizione vale **il doppio** di quella alla sua destra. I pesi, da destra a sinistra, sono quindi 1, 2, 4, 8, 16, 32, 64, 128: proprio i numeri del controllo lampo R-L04-02.

<a id="t-l04-01"></a>
**Tabella 4.1 · T-L04-01** · i pesi di 8 bit

| Posizione (da sinistra) | 1ª | 2ª | 3ª | 4ª | 5ª | 6ª | 7ª | 8ª |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Peso** | **128** | **64** | **32** | **16** | **8** | **4** | **2** | **1** |

Questa riga di otto numeri è lo strumento più usato della prima metà del libro. **Imparala a memoria**: scrivila in cima al foglio ogni volta che fai un calcolo, finché non ti viene da sola.

**Per convertire da binario a decimale** si fa come con 345: si sommano i pesi delle posizioni dove c'è un 1. Dove c'è uno 0, quella posizione non conta.

<a id="es-l04-01"></a>
**Esempio svolto · ES-L04-01** · `11000000` in decimale

Scriviamo il numero sotto i pesi, cifra per cifra.

| Peso | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bit | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| Conta? | 128 | 64 | – | – | – | – | – | – |

Sommiamo i pesi con l'1: 128 + 64 = **192**.

Ti suona familiare? È il primo numero dell'indirizzo di Marta, `192.168.1.23`.

Un secondo esempio, `10101000`:

| Peso | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bit | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 |
| Conta? | 128 | – | 32 | – | 8 | – | – | – |

128 + 32 + 8 = **168**. Il secondo numero dell'indirizzo.

**Il ragionamento in breve:** scrivi i pesi, metti sotto i bit, somma i pesi sopra agli 1.

<a id="f-l04-02"></a>
**Figura 4.2**

![Otto interruttori etichettati con i pesi da 128 a 1. Accendendo quelli da 128 e 64 il contatore segna 192; accendendo 128, 32 e 8 segna 168.](../figure/L04/F-L04-02.svg)

Otto interruttori con il loro peso: si sommano i pesi degli interruttori accesi. Qui sono accesi 128 e 64, il totale è 192.

<a id="q-l04-01"></a>
**Ferma e prova · Q-L04-01** · *calcolo*

Converti in decimale: `00001010`.

<details>
<summary>Riscontro</summary>

**10.** Gli 1 sono sotto i pesi 8 e 2: 8 + 2 = 10.

Se hai ottenuto 80, hai messo il 128 a destra: ricorda che il **128 sta a sinistra**. Se hai ottenuto 160, hai saltato gli zeri iniziali e messo `1010` sotto 128, 64, 32, 16: ogni bit va sotto il **suo** peso. Gli zeri all'inizio non cambiano il valore, come 0045 vale 45, ma servono a tenere i bit al loro posto.

</details>

<a id="q-l04-02"></a>
**Ferma e prova · Q-L04-02** · *calcolo*

Converti in decimale: `11111111` e `10000001`.

<details>
<summary>Riscontro</summary>

- `11111111` = 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = **255**. Tutti accesi: è il numero più grande che si scrive con 8 bit.
- `10000001` = 128 + 1 = **129**.

Un trucco per controllare il primo: la somma di tutti i pesi fino a 128 vale sempre il peso successivo meno 1, cioè 256 − 1 = 255.

</details>

> **Pausa.** Se ti serve, fermati qui. Prima di riprendere, prova a scrivere a memoria la riga dei pesi e a convertire `01000000`. (Risultato: 64.)

---

<a id="l04_4"></a>
## 4.4 Da decimale a binario

Ora la strada inversa: hai un numero come 200 e vuoi scriverlo con 8 bit. Il metodo più comodo è quello delle **sottrazioni**: si va da sinistra a destra lungo la tabella dei pesi e, per ogni peso, ci si chiede: **ci sta?**

- Se il peso **ci sta** nel numero che rimane, scrivi **1** e sottrai il peso.
- Se **non ci sta**, scrivi **0** e vai avanti senza sottrarre.

È come pagare una somma con banconote da 128, 64, 32 e così via: parti dalla più grande e ne usi al massimo una per taglio.

<a id="es-l04-02"></a>
**Esempio svolto · ES-L04-02** · 200 in binario

| Peso | Ci sta in quello che rimane? | Bit | Rimane |
| --- | --- | --- | --- |
| 128 | 128 ci sta in 200: sì | **1** | 200 − 128 = 72 |
| 64 | 64 ci sta in 72: sì | **1** | 72 − 64 = 8 |
| 32 | 32 in 8: no | **0** | 8 |
| 16 | 16 in 8: no | **0** | 8 |
| 8 | 8 in 8: sì | **1** | 8 − 8 = 0 |
| 4 | rimane 0: no | **0** | 0 |
| 2 | no | **0** | 0 |
| 1 | no | **0** | 0 |

Leggendo la colonna dei bit dall'alto in basso: **200 = `11001000`**.

**Controllo:** si torna indietro con il metodo di 4.3: 128 + 64 + 8 = 200. Fai sempre questo controllo: costa dieci secondi e ti salva da quasi tutti gli errori.

**Il ragionamento in breve:** peso per peso, da sinistra, «ci sta? 1 e sottraggo; non ci sta? 0». Quando rimane 0, tutti i bit seguenti sono 0. Alla fine i bit devono essere **sempre otto**.

<a id="f-l04-03"></a>
**Figura 4.3**

![Per scrivere 200 in binario si usano le banconote da 128, 64 e 8, che sommate fanno 200: il risultato è 11001000.](../figure/L04/F-L04-03.svg)

Il metodo delle sottrazioni come un pagamento: per pagare 200 si usano le «banconote» da 128, 64 e 8.

<a id="q-l04-03"></a>
**Ferma e prova · Q-L04-03** · *calcolo*

Converti in binario a 8 bit: **100**.

<details>
<summary>Riscontro</summary>

**`01100100`.**

128 non ci sta (0). 64 sì (1, rimane 36). 32 sì (1, rimane 4). 16 no (0). 8 no (0). 4 sì (1, rimane 0). 2 no (0). 1 no (0).

Controllo: 64 + 32 + 4 = 100.

Se hai scritto `1100100`, il calcolo è giusto ma hai solo **sette** cifre: aggiungi lo 0 iniziale del 128. Negli indirizzi i bit sono **sempre otto**, e un bit in meno sposta tutto.

</details>

<a id="cg-l04-01"></a>
**Caso guidato · CG-L04-01** · 23 in binario

Completa la tabella per convertire 23, l'ultimo numero dell'indirizzo di Marta.

| Peso | Ci sta? | Bit | Rimane |
| --- | --- | --- | --- |
| 128 | no | 0 | 23 |
| 64 | no | 0 | 23 |
| 32 | **____** | **____** | 23 |
| 16 | sì | 1 | **____** |
| 8 | **____** | **____** | 7 |
| 4 | sì | **____** | **____** |
| 2 | **____** | **____** | **____** |
| 1 | **____** | **____** | **____** |

Risultato: 23 = **________**. Controllo: **____** + **____** + **____** + **____** = 23.

<details>
<summary>Riscontro</summary>

| Peso | Ci sta? | Bit | Rimane |
| --- | --- | --- | --- |
| 128 | no | 0 | 23 |
| 64 | no | 0 | 23 |
| 32 | **no** | **0** | 23 |
| 16 | sì | 1 | **7** |
| 8 | **no** | **0** | 7 |
| 4 | sì | **1** | **3** |
| 2 | **sì** | **1** | **1** |
| 1 | **sì** | **1** | **0** |

Risultato: 23 = **`00010111`**. Controllo: 16 + 4 + 2 + 1 = 23.

L'errore più comune qui è sulla riga dell'8: «8 ci sta in 7?» No, 8 è più grande di 7.

</details>

<a id="ct-l04-01"></a>
**Caso tuo · CT-L04-01** · numeri a scelta

Converti in binario, senza tabella guida, poi fai il controllo all'indietro: **172**, **63**, **1**.

<details>
<summary>Soluzione</summary>

- **172 = `10101100`.** 128 sì (rimane 44), 64 no, 32 sì (rimane 12), 16 no, 8 sì (rimane 4), 4 sì (rimane 0), 2 no, 1 no. Controllo: 128 + 32 + 8 + 4 = 172.
- **63 = `00111111`.** 128 no, 64 no (64 è più di 63, per uno!), poi tutti sì: 32 + 16 + 8 + 4 + 2 + 1 = 63.
- **1 = `00000001`.** Sette zeri e un 1 in fondo. Non dimenticare gli zeri: sono loro a dire che quell'1 vale proprio 1.

</details>

> **Errore tipico · Saltare un peso.** Chi va di fretta passa da «64 sì» direttamente a «8 sì» e dimentica di scrivere gli zeri di 32 e 16. Il risultato ha meno di otto bit, e quando lo rimetti sotto la tabella i pesi slittano. Rimedio: scrivi **sempre** la riga dei pesi completa e metti un bit sotto **ogni** peso, anche quando è 0.

> **Sotto il cofano · Il metodo delle divisioni.** Esiste un altro metodo, che forse incontrerai in altri libri: si divide il numero per 2 ripetutamente e si scrivono i resti, poi si leggono **dal basso verso l'alto**. Per 23: 23 : 2 = 11 resto **1**; 11 : 2 = 5 resto **1**; 5 : 2 = 2 resto **1**; 2 : 2 = 1 resto **0**; 1 : 2 = 0 resto **1**. Dal basso: 10111, cioè `00010111`. Funziona sempre, ma per i numeri fino a 255 il metodo delle sottrazioni è più rapido e, soprattutto, ti abitua ai pesi, che nel subnetting userai di continuo.

---

<a id="l04_5"></a>
## 4.5 Quante combinazioni?

Torniamo agli interruttori di **P-L04-01**. Con **1** bit hai 2 possibilità: 0 e 1. Aggiungi un secondo bit: per ogni possibilità del primo, il secondo può essere 0 oppure 1, quindi le combinazioni **raddoppiano**: 00, 01, 10, 11, cioè 4. Ogni bit in più le raddoppia ancora.

<a id="t-l04-02"></a>
**Tabella 4.2 · T-L04-02** · bit e combinazioni

| Bit | Combinazioni | Valori possibili |
| --- | --- | --- |
| 1 | 2 | da 0 a 1 |
| 2 | 4 | da 0 a 3 |
| 3 | 8 | da 0 a 7 |
| 4 | 16 | da 0 a 15 |
| 5 | 32 | da 0 a 31 |
| 6 | 64 | da 0 a 63 |
| 7 | 128 | da 0 a 127 |
| **8** | **256** | **da 0 a 255** |
| 10 | 1.024 | da 0 a 1.023 |
| 16 | 65.536 | da 0 a 65.535 |
| 32 | 4.294.967.296 | circa 4,3 miliardi |

In formula: con *n* bit ci sono **2ⁿ** combinazioni (il prodotto di *n* fattori uguali a 2). Il valore più grande è **2ⁿ − 1**, perché si parte a contare da 0.

Ecco quindi la risposta a **P-L04-01**: è la **D**, **256**. Chi risponde **A** (8) conta gli interruttori, non le combinazioni. Chi risponde **B** (16) di solito ha fatto 8 × 2 invece di raddoppiare otto volte. Chi risponde **C** (255) confonde il numero di combinazioni con il valore più grande: 256 combinazioni, da 0 a 255. È una distinzione che nel subnetting tornerà spesso, quindi vale la pena fissarla: **256 combinazioni, la più grande vale 255**.

<a id="q-l04-04"></a>
**Ferma e prova · Q-L04-04** · *scelta singola*

Con 5 bit, qual è il valore più grande che puoi scrivere?

- **A.** 5
- **B.** 10
- **C.** 31
- **D.** 32

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** È il numero di bit, non il valore.
- **B.** È 5 × 2: le combinazioni raddoppiano a ogni bit, non si sommano.
- **C.** Giusto: con 5 bit ci sono 32 combinazioni, da 0 a 31. In binario 31 è `11111` = 16 + 8 + 4 + 2 + 1.
- **D.** 32 è il numero di combinazioni; il valore più grande è uno in meno, perché si parte da 0.

</details>

> **Nel mondo reale.** Gli indirizzi IPv4 sono lunghi 32 bit: per questo ne esistono «solo» circa 4,3 miliardi, meno delle persone sulla Terra. È uno dei motivi per cui è nato IPv6, con indirizzi da 128 bit: un numero di combinazioni così grande che non ha un nome comune. Lo vedrai in L18.

---

<a id="l04_6"></a>
## 4.6 Byte, ottetti e l'indirizzo di Marta

Un gruppo di **8 bit** si chiama **byte**. È l'unità con cui si misurano file e memorie: un documento da 300 kilobyte contiene circa 300.000 byte, cioè circa 2,4 milioni di bit. Le misure le vedrai per bene in L06.

Nelle reti, per un gruppo di 8 bit si usa spesso anche la parola **ottetto**, che vuol dire la stessa cosa ma non lascia dubbi: «byte», in qualche vecchio sistema, non era di 8 bit. In questo libro useremo «ottetto» soprattutto quando parliamo di indirizzi.

Ora possiamo rispondere a **P-L04-02**: è la **B**. Un indirizzo IPv4 è fatto di 32 bit, divisi in **quattro ottetti**. Per comodità di noi umani, ogni ottetto si scrive in decimale e gli ottetti si separano con un punto: è la cosiddetta **notazione decimale puntata**. Siccome ogni ottetto ha 8 bit, ogni numero va da 0 a 255. Non è una convenzione arbitraria (**A**), né un limite dei vecchi router (**C**). E non ha a che fare con il numero di dispositivi (**D**): quello dipende dalla maschera, come vedrai in L13 e L15.

Ecco l'indirizzo di Marta, ottetto per ottetto. Due conversioni le hai fatte in ES-L04-01 e una in CG-L04-01.

| | 1° ottetto | 2° ottetto | 3° ottetto | 4° ottetto |
| --- | --- | --- | --- | --- |
| Decimale | 192 | 168 | 1 | 23 |
| Binario | `11000000` | `10101000` | `00000001` | `00010111` |

Per il computer, l'indirizzo è questa fila unica di 32 bit:

`11000000101010000000000100010111`

Illeggibile per noi, ecco perché la scriviamo in decimale puntato.

<a id="f-l04-04"></a>
**Figura 4.4**

![L'indirizzo 192.168.1.23 è diviso in quattro ottetti: 11000000, 10101000, 00000001, 00010111. Messi di fila formano 32 bit.](../figure/L04/F-L04-04.svg)

Lo stesso indirizzo come lo leggiamo noi (quattro numeri decimali) e come lo tratta il computer (32 bit, quattro ottetti).

E la maschera `255.255.255.0` che incuriosiva Marta? Ogni 255 è `11111111`, lo 0 è `00000000`. In binario la maschera è **24 uni seguiti da 8 zeri**:

`11111111.11111111.11111111.00000000`

Che cosa vogliano dire quegli uni e quegli zeri lo scoprirai in L13. Per ora nota che 255 non è affatto un numero strano: è «tutti accesi».

<a id="q-l04-05"></a>
**Ferma e prova · Q-L04-05** · *calcolo*

Scrivi in binario l'indirizzo `10.0.0.1`, ottetto per ottetto.

<details>
<summary>Riscontro</summary>

**`00001010.00000000.00000000.00000001`.**

- 10 = 8 + 2 → `00001010` (l'hai già incontrato in Q-L04-01).
- 0 → `00000000`: otto zeri, non uno solo.
- 1 → `00000001`.

Se hai scritto solo `1010.0.0.1`, il valore è giusto ma il formato no: ogni ottetto ha **sempre** 8 bit.

</details>

---

<a id="l04_7"></a>
## 4.7 Otto numeri da conoscere a memoria

Nel subnetting (L15) incontrerai di continuo un piccolo gruppo di numeri. Sono gli ottetti formati da **uni a sinistra, uno dopo l'altro, seguiti da zeri**. Conviene riconoscerli a colpo d'occhio.

<a id="t-l04-03"></a>
**Tabella 4.3 · T-L04-03** · uni da sinistra

| Uni da sinistra | Binario | Decimale | Come si ottiene |
| --- | --- | --- | --- |
| 1 | `10000000` | 128 | 128 |
| 2 | `11000000` | 192 | 128 + 64 |
| 3 | `11100000` | 224 | 192 + 32 |
| 4 | `11110000` | 240 | 224 + 16 |
| 5 | `11111000` | 248 | 240 + 8 |
| 6 | `11111100` | 252 | 248 + 4 |
| 7 | `11111110` | 254 | 252 + 2 |
| 8 | `11111111` | 255 | 254 + 1 |

Non serve impararla come una poesia: basta saperla **ricostruire**. Si parte da 128 e si aggiunge ogni volta il peso successivo: 64, 32, 16, 8, 4, 2, 1.

<a id="q-l04-06"></a>
**Ferma e prova · Q-L04-06** · *scelta singola*

Quale di questi numeri, scritto in binario a 8 bit, ha **quattro uni a sinistra seguiti da quattro zeri**?

- **A.** 15
- **B.** 128
- **C.** 240
- **D.** 255

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** 15 è `00001111`: quattro uni, ma a **destra**.
- **B.** 128 è `10000000`: un solo uno.
- **C.** Giusto: `11110000` = 128 + 64 + 32 + 16 = 240.
- **D.** 255 è `11111111`: otto uni.

</details>

---

<a id="l04_8"></a>
## 4.8 Controlla con il computer

Il computer sa fare queste conversioni in un istante. Usalo per **controllare** i tuoi calcoli, non per sostituirli: all'esame non puoi portare la tua calcolatrice. Un articolo di Cisco del 2024 dice che il software d'esame ne contiene una, ma non farci affidamento: a mano, con un po' di pratica, fai prima. Anche nel lavoro di tutti i giorni il binario si fa a mente.

<a id="a-l04-01"></a>
**Attività · A-L04-01** · la calcolatrice in modalità programmatore

1. Apri la calcolatrice del tuo sistema e passa alla modalità per programmatori:
   - **Windows:** app *Calcolatrice*, menu in alto a sinistra, voce *Programmatore*.
   - **macOS:** app *Calcolatrice*, menu *Vista* → *Programmatore*.
   - **Linux:** dipende dall'ambiente; in quello più diffuso (GNOME), menu dell'app *Calcolatrice* → modalità *Programmazione*. Se non la trovi, scrivi nel terminale `python3 -c "print(format(200, '08b'))"`.
2. Scrivi in decimale 200 e leggi la riga del binario (BIN). Deve uscire `11001000` (su Windows con uno spazio in mezzo: `1100 1000`).
3. Ora converti **prima a mano** i quattro ottetti del **tuo** indirizzo IP (quello di A-L02-01), poi controlla con la calcolatrice. Annota sul quaderno quanti ne hai fatti giusti al primo colpo.

<details>
<summary>Che cosa aspettarsi</summary>

La calcolatrice **non sempre mostra tutti gli otto bit**. Quella di Windows scrive le cifre a gruppi di quattro e aggiunge zeri solo per completare il gruppo: 23 appare come `0001 0111`, ma 10 soltanto come `1010`. Altre calcolatrici tolgono tutti gli zeri iniziali, e per 23 scrivono `10111`. Non è un errore: completa tu a 8 bit aggiungendo zeri a sinistra.

Se i tuoi calcoli a mano e quelli della calcolatrice non coincidono, rifai il controllo all'indietro con i pesi: di solito l'errore è un peso saltato.

</details>

---

<a id="l04_9"></a>
## 4.9 Spiegalo con parole tue

<a id="e-l04-01"></a>
**Spiegalo con parole tue · E-L04-01** · *risposta aperta*

Rispondi a Marta, in 4–6 righe: perché nella maschera c'è proprio 255, e perché nessun numero dell'indirizzo supera 255? Usa le parole bit, ottetto e combinazioni.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che ogni numero dell'indirizzo è un **ottetto**, cioè 8 **bit**;
- spiega che 8 bit danno 256 **combinazioni**, da 0 a 255;
- spiega che 255 è il caso «tutti i bit a 1», quindi un numero tondo per il computer.

**Esempio:** «Il computer non conta in decimale, ma con bit che valgono 0 o 1. Ogni numero dell'indirizzo è un ottetto, cioè un gruppo di 8 bit. Con 8 bit si possono fare 256 combinazioni, da 0 a 255: ecco perché non si va oltre. E 255 è il numero con tutti gli otto bit a 1, quindi per il computer è un numero tondo, come per noi 999.»

</details>

---

<a id="l04_r2"></a>
## Riepilogo

- Un **bit** è la più piccola informazione: 0 o 1, spento o acceso. Le macchine usano due stati perché sono facili da distinguere anche con segnali disturbati.
- In binario ogni posizione vale il **doppio** della precedente. I pesi di 8 bit sono **128 64 32 16 8 4 2 1**.
- **Da binario a decimale:** somma i pesi sopra gli 1.
- **Da decimale a binario:** peso per peso, da sinistra, «ci sta? 1 e sottraggo; non ci sta? 0». Poi controlla all'indietro.
- I bit di un ottetto sono **sempre otto**: gli zeri a sinistra contano.
- Con *n* bit ci sono **2ⁿ** combinazioni; il valore più grande è **2ⁿ − 1**. Con 8 bit: 256 combinazioni, da 0 a 255.
- **Byte** e **ottetto** = 8 bit. Un indirizzo IPv4 è di **32 bit**, scritto come quattro ottetti in decimale puntato.
- Uni da sinistra: **128, 192, 224, 240, 248, 252, 254, 255**.

---

<a id="l04_v"></a>
## 4.10 Verifica della lezione

Dodici domande; le ultime tre ripassano L02 e L03. Fai i calcoli a mano. Annota la sicurezza, poi controlla nel paragrafo 4.11.

<a id="v-l04-01"></a>
### V-L04-01 · calcolo

Converti in decimale: `01010101`.

<a id="v-l04-02"></a>
### V-L04-02 · calcolo

Converti in binario a 8 bit: **129** e **254**.

<a id="v-l04-03"></a>
### V-L04-03 · scelta singola

Quante combinazioni diverse si ottengono con 4 bit?

- **A.** 4
- **B.** 8
- **C.** 15
- **D.** 16

<a id="v-l04-04"></a>
### V-L04-04 · trova l'errore

Uno studente converte 96 in binario e scrive: «128 no, 64 sì (rimane 32), 32 sì (rimane 0). Risultato: `011`». Dov'è l'errore, e qual è il risultato corretto?

<a id="v-l04-05"></a>
### V-L04-05 · vero o falso, con motivazione

«`11100000` vale più di `00011111`.» Vero o falso? Motiva la risposta senza convertire i due numeri, poi controlla convertendoli.

<a id="v-l04-06"></a>
### V-L04-06 · calcolo

Scrivi in decimale puntato l'indirizzo `10101100.00010000.00000101.11111110`.

<a id="v-l04-07"></a>
### V-L04-07 · scelta multipla (più risposte giuste)

Quali di questi numeri, in binario a 8 bit, hanno gli uni **tutti a sinistra**, uno dopo l'altro, seguiti solo da zeri? Seleziona tutte le risposte corrette.

- **A.** 192
- **B.** 200
- **C.** 248
- **D.** 252
- **E.** 127

<a id="v-l04-08"></a>
### V-L04-08 · scenario

Un tecnico ti dice: «Questa vecchia apparecchiatura identifica i dispositivi con un numero di 7 bit». Quanti dispositivi diversi può distinguere al massimo, e qual è il numero più alto che può usare?

<a id="v-l04-09"></a>
### V-L04-09 · risposta aperta

Spiega perché l'indirizzo `192.168.300.1` non può essere un indirizzo IPv4 valido.

<a id="v-l04-10"></a>
### V-L04-10 · ripasso L03 · scelta singola

Quale apparato collega **reti diverse** e sceglie la strada verso una rete lontana?

- **A.** Il router.
- **B.** L'access point.
- **C.** Lo switch.
- **D.** Il server.

<a id="v-l04-11"></a>
### V-L04-11 · ripasso L03 · scenario

Il computer del gestionale dell'officina condivide anche una cartella di foto con i meccanici, e di sera scarica gli aggiornamenti da Internet. In ciascuna delle due attività, fa da client o da server?

<a id="v-l04-12"></a>
### V-L04-12 · ripasso L02 · scelta singola

Su Linux il comando `ping` non si ferma da solo. Come lo fermi, o come gli dici di inviare solo 4 messaggi?

- **A.** Con Esc, oppure con `ping -n 4`.
- **B.** Con Ctrl + C, oppure con `ping -c 4`.
- **C.** Chiudendo il Wi-Fi, oppure con `ping -4`.
- **D.** Non si può fermare: bisogna chiudere il terminale.

---

<a id="l04_s"></a>
## 4.11 Soluzioni ragionate

<a id="s-v-l04-01"></a>
### Soluzione V-L04-01

**85.** Gli 1 sono sotto 64, 16, 4 e 1: 64 + 16 + 4 + 1 = 85.

<a id="s-v-l04-02"></a>
### Soluzione V-L04-02

- **129 = `10000001`.** 128 sì (rimane 1), poi no fino all'ultimo, 1 sì.
- **254 = `11111110`.** Tutti sì tranne l'ultimo: 128 + 64 + 32 + 16 + 8 + 4 + 2 = 254. Scorciatoia: 254 = 255 − 1, cioè «tutti accesi» tranne il bit da 1.

<a id="s-v-l04-03"></a>
### Soluzione V-L04-03

**Risposta corretta: D.**

- **A.** È il numero di bit.
- **B.** È 4 × 2: le combinazioni raddoppiano a ogni bit, 2 × 2 × 2 × 2.
- **C.** È il valore più grande, non il numero di combinazioni.
- **D.** Corretta: 2⁴ = 16, da 0 a 15. Questo gruppo di 4 bit ha un nome, *nibble*, e sarà il protagonista di L05.

<a id="s-v-l04-04"></a>
### Soluzione V-L04-04

L'errore è che lo studente **si è fermato** quando è rimasto 0, senza scrivere gli zeri dei pesi restanti (16, 8, 4, 2, 1). Il calcolo era giusto, il formato no: servono otto bit. Il risultato corretto è **`01100000`** (64 + 32 = 96). Scritto `011`, sotto la tabella verrebbe letto come 3.

<a id="s-v-l04-05"></a>
### Soluzione V-L04-05

**Vero.** Il primo ha un 1 nella posizione da 128, il secondo no: e da solo il 128 vale più di tutti i pesi più piccoli messi insieme (64 + 32 + 16 + 8 + 4 + 2 + 1 = 127). Controllo: `11100000` = 224, `00011111` = 31. Nota che il secondo ha **più** uni (cinque contro tre): non conta quanti uni ci sono, ma **dove** stanno.

<a id="s-v-l04-06"></a>
### Soluzione V-L04-06

**172.16.5.254.**

- `10101100` = 128 + 32 + 8 + 4 = 172
- `00010000` = 16
- `00000101` = 4 + 1 = 5
- `11111110` = 254

<a id="s-v-l04-07"></a>
### Soluzione V-L04-07

**Risposte corrette: A, C, D.**

- **A.** Corretta: 192 = `11000000`.
- **B.** 200 = `11001000`: dopo i due uni ci sono due zeri e poi un altro 1, quindi non sono tutti a sinistra.
- **C.** Corretta: 248 = `11111000`.
- **D.** Corretta: 252 = `11111100`.
- **E.** 127 = `01111111`: gli uni sono a **destra**, c'è uno zero in testa.

<a id="s-v-l04-08"></a>
### Soluzione V-L04-08

Con 7 bit ci sono 2⁷ = **128** combinazioni, quindi al massimo **128** dispositivi diversi. Il numero più alto è **127** (`1111111`), perché si parte da 0.

<a id="s-v-l04-09"></a>
### Soluzione V-L04-09

Ogni numero di un indirizzo IPv4 è un **ottetto**, cioè 8 bit, e con 8 bit il valore massimo è **255**. Il numero 300 avrebbe bisogno di 9 bit (300 = 256 + 32 + 8 + 4), quindi non può stare in un ottetto. Una buona risposta cita entrambe le cose: gli 8 bit e il massimo di 255.

<a id="s-v-l04-10"></a>
### Soluzione V-L04-10

**Risposta corretta: A.**

- **A.** Corretta.
- **B.** L'access point porta il Wi-Fi nella rete locale.
- **C.** Lo switch lavora dentro una rete locale.
- **D.** Il server è un host: risponde alle richieste, non inoltra.

Se ti sei bloccato, rileggi [3.5 in L03](L03_che_cos_e_una_rete.md#l03_5).

<a id="s-v-l04-11"></a>
### Soluzione V-L04-11

- Quando i meccanici aprono la cartella di foto, il computer **risponde**: fa da **server**.
- Quando scarica gli aggiornamenti, **chiede** a un server su Internet: fa da **client**.

Stesso apparecchio, due ruoli: client e server sono ruoli, non tipi di computer. Rileggi [3.3.1 in L03](L03_che_cos_e_una_rete.md#l03_3_1).

<a id="s-v-l04-12"></a>
### Soluzione V-L04-12

**Risposta corretta: B.**

- **A.** Esc non ferma il ping, e `-n 4` è l'opzione di **Windows**, che però si ferma già da sola dopo quattro messaggi.
- **B.** Corretta.
- **C.** `-4` serve a usare IPv4, non a limitare il numero di messaggi; spegnere il Wi-Fi non ferma il comando.
- **D.** Si ferma benissimo, con Ctrl + C.

Rileggi [2.5 in L02](L02_il_tuo_laboratorio.md#l02_5).

---

<a id="l04_k"></a>
## 4.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L04-01 | Che cos'è un bit? | La più piccola informazione: 0 o 1 (binary digit) |
| K-L04-02 | I pesi di 8 bit, da sinistra? | 128 64 32 16 8 4 2 1 |
| K-L04-03 | Come si converte da binario a decimale? | Si sommano i pesi delle posizioni con l'1 |
| K-L04-04 | Come si converte da decimale a binario? | Peso per peso da sinistra: ci sta → 1 e sottraggo; non ci sta → 0. Poi controllo |
| K-L04-05 | Quante combinazioni con n bit? Valore massimo? | 2ⁿ combinazioni; massimo 2ⁿ − 1 |
| K-L04-06 | Quanti bit in un byte, o ottetto? | 8 |
| K-L04-07 | Quanti bit in un indirizzo IPv4? | 32, cioè quattro ottetti |
| K-L04-08 | Uni da sinistra in un ottetto: gli otto valori? | 128, 192, 224, 240, 248, 252, 254, 255 |
| K-L04-09 | 200, 168 e 23 in binario? | 11001000, 10101000, 00010111 |

---

<a id="l04_f"></a>
## Fonti della lezione

- J. Postel (a cura di), *Internet Protocol*, RFC 791, 1981: indirizzi di 32 bit.
- S. Deering, R. Hinden, *Internet Protocol, Version 6 (IPv6) Specification*, RFC 8200, 2017: indirizzi di 128 bit.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.3, per cui il binario è prerequisito.
- Cisco Blogs, *Planning for Cisco Certification Exam Success*, <https://blogs.cisco.com/learning/planning-for-cisco-certification-exam-success>, 2024: la propria calcolatrice non si porta all'esame (consultata il 22/12/2026).

Tutti i calcoli della lezione sono ricontrollati con un programma.

---

[← Lezione 3 · Che cos'è una rete](L03_che_cos_e_una_rete.md) · [Indice](../README.md#indice) · [Lezione 5 · Esadecimale →](L05_esadecimale.md)
