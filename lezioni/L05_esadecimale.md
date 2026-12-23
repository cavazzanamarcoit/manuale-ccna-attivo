<a id="l05"></a>
# Lezione 5 · Esadecimale

*Parte I · Il linguaggio delle macchine*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza, con i calcoli. La pausa naturale è dopo il paragrafo 5.5. |
| **Ti serve** | Quaderno e matita; la tabella dei pesi di L04 (128 … 1). Per l'attività 5.7, il terminale. |
| **Prima di questa lezione** | [L04 Bit, byte e numeri binari](L04_bit_byte_binario.md): conversioni fra decimale e binario a 8 bit. |
| **Esame CCNA v2.0** | Base per l'obiettivo 1.4 (indirizzi IPv6), che si scrivono in esadecimale; e per leggere gli indirizzi MAC, che incontrerai negli obiettivi dei domini 1 e 2. |

**Alla fine di questa lezione saprai:**

1. spiegare perché nelle reti si usa una terza scrittura dei numeri, l'**esadecimale**;
2. riconoscere le sedici cifre esadecimali, da 0 a F, e il loro valore;
3. convertire fra binario ed esadecimale, a gruppi di 4 bit;
4. convertire fra esadecimale a due cifre e decimale;
5. leggere un **indirizzo MAC** e un gruppo di un indirizzo **IPv6**.

---

<a id="l05_1"></a>
## 5.1 Il problema di oggi: l'etichetta sotto la stampante

La stampante dell'officina ha smesso di nuovo di funzionare con il Wi-Fi, e il tecnico del fornitore, al telefono, chiede a Marta: «Mi legge l'indirizzo MAC? È sull'etichetta sotto la stampante».

Marta capovolge la stampante e trova, fra codici a barre e numeri di serie, questa riga:

`MAC: A4:5E:60:0B:3C:9F`

> «Ci sono numeri e lettere mescolati. A4 sarà il formato del foglio? E perché proprio queste lettere, mai una G o una Z?»

Domanda giustissima. Quelle lettere sono **cifre**: appartengono a un terzo modo di scrivere i numeri, dopo il decimale e il binario. Nelle reti lo incontrerai ovunque.

*(L'indirizzo dell'etichetta è d'esempio: quelli veri hanno la stessa forma. La sua prima metà potrebbe coincidere con quella di un produttore vero, ma qui non indica nessuno.)*

<a id="l05_p"></a>
### Prova a indovinare

<a id="p-l05-01"></a>
**Prova a indovinare · P-L05-01** · *previsione*

Nell'etichetta compare `A4`. Che cosa rappresenta?

- **A.** La sigla di un modello o di un formato, come il foglio A4.
- **B.** Un numero, scritto con cifre che comprendono anche alcune lettere.
- **C.** Un codice segreto che solo il produttore sa decifrare.
- **D.** Due informazioni separate: la lettera indica la rete, il numero il dispositivo.

<a id="p-l05-02"></a>
**Prova a indovinare · P-L05-02** · *previsione*

Nel sistema che userai oggi, una sola cifra rappresenta un certo numero di bit. Quanti?

- **A.** 1
- **B.** 2
- **C.** 4
- **D.** 8

Le risposte arriveranno nei paragrafi 5.2 e 5.3.

<a id="l05_r"></a>
### Cosa ti serve già sapere

<a id="r-l05-01"></a>
**Controllo lampo · R-L05-01**

Converti in decimale `00001111`.

<details>
<summary>Riscontro</summary>

**15** = 8 + 4 + 2 + 1. Tienilo a mente: è il numero più grande che si scrive con **4 bit**, e oggi lo ritroverai sotto forma di lettera. Se ti sei bloccato, rileggi [4.3 in L04](L04_bit_byte_binario.md#l04_3).

</details>

<a id="r-l05-02"></a>
**Controllo lampo · R-L05-02**

Quante combinazioni diverse si ottengono con 4 bit?

<details>
<summary>Riscontro</summary>

**16**, da 0 a 15: 2 × 2 × 2 × 2. Se hai risposto 8 o 15, rileggi [4.5 in L04](L04_bit_byte_binario.md#l04_5): le combinazioni raddoppiano a ogni bit, e il valore più grande è il numero di combinazioni meno uno.

</details>

<a id="r-l05-03"></a>
**Controllo lampo · R-L05-03**

Converti in binario a 8 bit: **200**.

<details>
<summary>Riscontro</summary>

**`11001000`** = 128 + 64 + 8. Se ti sei bloccato, rileggi il [metodo delle sottrazioni in L04](L04_bit_byte_binario.md#l04_4).

</details>

---

<a id="l05_2"></a>
## 5.2 Perché un altro modo di scrivere i numeri

Il computer lavora in binario, e a noi il binario serve per capire come ragiona. Però è **lunghissimo**. L'indirizzo MAC sull'etichetta della stampante è di 48 bit: scritto in binario sarebbe una fila di 48 zeri e uni, impossibile da dettare al telefono senza sbagliare.

Il decimale è più corto, ma ha un difetto: non si «aggancia» ai bit. Per sapere quali bit ci sono dentro 168 devi fare un calcolo, come in L04.

Serve una scrittura che sia **corta come il decimale** e **trasparente come il binario**. È l'**esadecimale** (dal greco *hex*, sei, e dal latino *decem*, dieci): un sistema con **sedici** cifre. Ecco la risposta a **P-L05-01**: è la **B**. `A4` è un numero, scritto con cifre esadecimali. Non è un formato di foglio (**A**), né un codice segreto (**C**): la regola è pubblica e la impari oggi. E non sono due informazioni separate (**D**): `A` e `4` sono due cifre dello stesso numero, come il 4 e il 5 di 45.

---

<a id="l05_3"></a>
## 5.3 Sedici cifre

Le cifre da 0 a 9 le abbiamo già. Ne servono altre sei, per i valori da 10 a 15: si usano le prime sei lettere dell'alfabeto.

| Cifra esadecimale | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- |
| **Valore** | 10 | 11 | 12 | 13 | 14 | 15 |

Ed ecco il punto chiave. Con 4 bit ci sono esattamente 16 combinazioni (R-L05-02). Quindi **ogni cifra esadecimale corrisponde a un gruppo di 4 bit**, né uno di più né uno di meno. È la risposta a **P-L05-02**: la **C**. Chi ha risposto **D** pensava al byte: un byte, 8 bit, si scrive con **due** cifre esadecimali.

Un gruppo di 4 bit ha anche un nome simpatico: **nibble** (in inglese, «bocconcino»: mezzo *byte*, che si pronuncia come *bite*, morso).

<a id="t-l05-01"></a>
**Tabella 5.1 · T-L05-01** · le sedici cifre

| Decimale | Binario (4 bit) | Esadecimale | | Decimale | Binario (4 bit) | Esadecimale |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | `0000` | 0 | | 8 | `1000` | 8 |
| 1 | `0001` | 1 | | 9 | `1001` | 9 |
| 2 | `0010` | 2 | | 10 | `1010` | A |
| 3 | `0011` | 3 | | 11 | `1011` | B |
| 4 | `0100` | 4 | | 12 | `1100` | C |
| 5 | `0101` | 5 | | 13 | `1101` | D |
| 6 | `0110` | 6 | | 14 | `1110` | E |
| 7 | `0111` | 7 | | 15 | `1111` | F |

Non serve impararla a memoria: si ricostruisce con i pesi di un nibble, **8 4 2 1**, gli ultimi quattro della riga di L04. Per esempio C = 12 = 8 + 4 → `1100`.

<a id="f-l05-01"></a>
**Figura 5.1**

![Quattro interruttori con pesi 8, 4, 2 e 1 producono una cifra esadecimale da 0 a F. Un byte diviso in due nibble, 1010 e 0100, si scrive A4.](../figure/L05/F-L05-01.svg)

Quattro interruttori con i pesi 8, 4, 2, 1 bastano per una cifra esadecimale: ogni combinazione, da 0000 a 1111, ha la sua cifra, da 0 a F.

<a id="q-l05-01"></a>
**Ferma e prova · Q-L05-01** · *scelta singola*

Quanto vale, in decimale, la cifra esadecimale **D**?

- **A.** 4
- **B.** 12
- **C.** 13
- **D.** 14

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** D è la quarta **lettera**, ma le lettere partono dal valore 10, non da 1.
- **B.** 12 è C.
- **C.** Giusto: A = 10, B = 11, C = 12, **D = 13**.
- **D.** 14 è E.

Un modo per ricordarle: «A come 10», poi si conta.

</details>

---

<a id="l05_4"></a>
## 5.4 Da binario a esadecimale: a gruppi di quattro

Ora il passaggio più comodo di tutta la lezione. Per convertire un numero binario in esadecimale:

1. dividi i bit in gruppi di **quattro**, partendo da **destra**;
2. converti ogni gruppo nella sua cifra (8 4 2 1, oppure la Tabella 5.1);
3. metti le cifre in fila, nello stesso ordine.

<a id="es-l05-01"></a>
**Esempio svolto · ES-L05-01** · due ottetti di L04

In L04 hai scritto 192 come `11000000` e 168 come `10101000`. Passiamoli in esadecimale.

| Ottetto | Gruppi da 4 | Ogni gruppo | Esadecimale |
| --- | --- | --- | --- |
| `11000000` | `1100` `0000` | 8 + 4 = 12 → C; 0 → 0 | **C0** |
| `10101000` | `1010` `1000` | 8 + 2 = 10 → A; 8 → 8 | **A8** |

Nota che **non c'è nessun calcolo sul numero intero**: ogni gruppo si converte per conto suo. È per questo che l'esadecimale è così amato da chi lavora con i bit.

**Il ragionamento in breve:** taglia in quattro da destra, converti ogni pezzo con 8 4 2 1, metti in fila.

<a id="f-l05-02"></a>
**Figura 5.2**

![L'ottetto 10101000 viene diviso in 1010 e 1000. Con i pesi 8, 4, 2, 1 il primo vale 10, cioè A, il secondo 8. Il risultato è A8.](../figure/L05/F-L05-02.svg)

Un ottetto si taglia in due nibble; ogni nibble diventa una cifra. Da `10101000` ad `A8`.

<a id="q-l05-02"></a>
**Ferma e prova · Q-L05-02** · *calcolo*

Due ottetti da passare in esadecimale: `11010110` e `00111111`.

<details>
<summary>Riscontro</summary>

- `1101` `0110` → D 6 → **D6** (8 + 4 + 1 = 13 = D; 4 + 2 = 6).
- `0011` `1111` → 3 F → **3F**.

Se per il secondo hai scritto solo «F», hai saltato il gruppo `0011`, che vale 2 + 1 = 3: anche i gruppi che cominciano con zeri diventano una cifra.

</details>

> **Errore tipico · Raggruppare da sinistra un numero che non è multiplo di 4.** Se ti danno un binario di 6 bit, come `101101`, e lo tagli da sinistra in `1011` `01`, ottieni un risultato sbagliato. Si taglia sempre **da destra**: `10` `1101`, poi si completa il gruppo a sinistra con zeri: `0010` `1101` → **2D**. Con gli ottetti il problema non si pone: 8 bit sono esattamente due gruppi.

---

<a id="l05_5"></a>
## 5.5 Da esadecimale a binario

La strada inversa è altrettanto semplice: **ogni cifra diventa quattro bit**, sempre quattro, anche quando comincia con zeri.

<a id="es-l05-02"></a>
**Esempio svolto · ES-L05-02** · `A4` e `3C` in binario

| Esadecimale | Ogni cifra in 4 bit | Binario |
| --- | --- | --- |
| A4 | A = 10 = 8 + 2 → `1010`; 4 → `0100` | `10100100` |
| 3C | 3 = 2 + 1 → `0011`; C = 12 = 8 + 4 → `1100` | `00111100` |

Attenzione a `4 → 0100`: se scrivi solo `100`, i bit del byte diventano sette e tutto slitta.

<a id="q-l05-03"></a>
**Ferma e prova · Q-L05-03** · *calcolo*

Converti in binario a 8 bit: **5E** e **9F**.

<details>
<summary>Riscontro</summary>

- **5E** → `0101` `1110` → **`01011110`** (5 = 4 + 1; E = 14 = 8 + 4 + 2).
- **9F** → `1001` `1111` → **`10011111`** (9 = 8 + 1; F = 15, tutti a 1).

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, verifica di saper ricostruire senza guardare la tabella le cifre A–F in binario.

---

<a id="l05_6"></a>
## 5.6 Fra esadecimale e decimale

A volte serve sapere quanto vale in decimale un numero esadecimale, o viceversa. Per i numeri di **due cifre**, cioè un byte, il ragionamento è lo stesso del decimale, con pesi diversi.

Nel decimale le posizioni valgono 10 e 1. Nell'esadecimale valgono **16** e **1**. Quindi:

**valore = (prima cifra × 16) + seconda cifra**

<a id="es-l05-03"></a>
**Esempio svolto · ES-L05-03** · da esadecimale a decimale, e ritorno

**Da esadecimale a decimale.**

- **C0** = 12 × 16 + 0 = 192 + 0 = **192**. Torna! In ES-L05-01 era il primo ottetto dell'indirizzo di Marta.
- **A8** = 10 × 16 + 8 = 160 + 8 = **168**.
- **FF** = 15 × 16 + 15 = 240 + 15 = **255**: il byte con tutti gli uni.

**Da decimale a esadecimale.** Si divide per 16: il **quoziente** è la prima cifra, il **resto** la seconda.

- **200**: 200 : 16 = 12 con resto 8 (perché 12 × 16 = 192, e 200 − 192 = 8). Prima cifra 12 = **C**, seconda **8** → **C8**.

**Controllo attraverso il binario:** 200 = `11001000` (L04) → `1100` `1000` → C8. Le due strade danno lo stesso risultato.

**Quale strada scegliere?** Se hai già il binario, passa dal binario: è più rapido e sbagli meno. Se hai solo il decimale, puoi usare la divisione per 16 o passare dal binario: scegli quella che ti viene più naturale e usa l'altra come controllo.

> **Errore tipico · Leggere «10» esadecimale come dieci.** In esadecimale `10` vale 1 × 16 + 0 = **16**, e `20` vale 32. Per evitare equivoci, i programmatori scrivono spesso `0x` davanti ai numeri esadecimali: `0x10` = 16. Negli indirizzi MAC e nei gruppi di un indirizzo IPv6 lo `0x` non si usa, perché il contesto basta: quelle cifre si leggono in esadecimale. È invece decimale il numero che può seguire un indirizzo IPv6 dopo `%` o `/`: lo vedrai in L18.

<a id="q-l05-04"></a>
**Ferma e prova · Q-L05-04** · *calcolo*

Quanto vale in decimale `A4`, la prima coppia dell'etichetta di Marta? Fai il calcolo in due modi.

<details>
<summary>Riscontro</summary>

**164.**

- Con i pesi 16 e 1: 10 × 16 + 4 = 160 + 4 = **164**.
- Attraverso il binario: A4 = `10100100` (ES-L05-02) = 128 + 32 + 4 = **164**.

Se i due risultati non coincidono, c'è un errore in una delle due strade: è proprio a questo che serve il doppio calcolo.

</details>

<a id="cg-l05-01"></a>
**Caso guidato · CG-L05-01** · 250 in esadecimale

1. 250 : 16. Quante volte ci sta 16 in 250? **____** volte, perché **____** × 16 = 240.
2. Resto: 250 − 240 = **____**.
3. Prima cifra: 15 → **____**. Seconda cifra: 10 → **____**.
4. Risultato: **____**.
5. Controllo attraverso il binario: 250 = 128 + 64 + 32 + 16 + 8 + 2 = `________` → `____` `____` → **____**.

<details>
<summary>Riscontro</summary>

1. **15** volte, perché **15** × 16 = 240.
2. Resto **10**.
3. 15 → **F**; 10 → **A**.
4. **FA**.
5. 250 = `11111010` → `1111` `1010` → **FA**. Le due strade coincidono.

</details>

<a id="ct-l05-01"></a>
**Caso tuo · CT-L05-01** · un indirizzo in esadecimale

In L04 (V-L04-06) hai trovato l'indirizzo `172.16.5.254`. Scrivi ciascuno dei quattro ottetti in esadecimale, scegliendo tu la strada, e controlla con l'altra.

<details>
<summary>Soluzione</summary>

| Decimale | Binario | Esadecimale | Controllo |
| --- | --- | --- | --- |
| 172 | `10101100` | **AC** | 10 × 16 + 12 = 172 |
| 16 | `00010000` | **10** | 1 × 16 + 0 = 16 |
| 5 | `00000101` | **05** | 0 × 16 + 5 = 5 |
| 254 | `11111110` | **FE** | 15 × 16 + 14 = 254 |

Il secondo è un bel tranello: **16 in esadecimale si scrive `10`**. Il terzo si scrive `05`, con lo zero, se vuoi due cifre per byte, come negli indirizzi MAC.

</details>

---

<a id="l05_7"></a>
## 5.7 Leggere un indirizzo MAC

Ora puoi leggere l'etichetta di Marta. Un **indirizzo MAC** è il numero che identifica una scheda di rete, quella con il cavo o quella Wi-Fi. È lungo **48 bit**, cioè **6 byte**, cioè **12 cifre esadecimali**. Lo trovi scritto in tre forme diverse, tutte equivalenti:

| Dove | Forma | Esempio |
| --- | --- | --- |
| Etichette, Windows | sei coppie separate da trattini | `A4-5E-60-0B-3C-9F` |
| Linux, macOS, molte etichette | sei coppie separate da due punti | `a4:5e:60:0b:3c:9f` |
| Apparati Cisco | tre gruppi di quattro cifre separati da punti | `a45e.600b.3c9f` |

Maiuscole e minuscole non contano: `A4` e `a4` sono lo stesso numero.

Un MAC ha due metà. Le prime tre coppie identificano di solito il **produttore** della scheda: si chiamano **OUI** (*Organizationally Unique Identifier*) e sono assegnate dall'IEEE, l'organizzazione che cura gli standard di Ethernet e Wi-Fi. Le ultime tre le sceglie il produttore, in modo che ogni scheda abbia un indirizzo diverso. A che cosa serve il MAC, e come lo usano gli switch, lo vedrai in L11 e L12.

<a id="f-l05-03"></a>
**Figura 5.3**

![L'indirizzo MAC A4:5E:60:0B:3C:9F: le prime tre coppie identificano il produttore, le ultime tre la scheda. Sotto, lo stesso indirizzo scritto con trattini, con due punti e nel formato Cisco a gruppi di quattro.](../figure/L05/F-L05-03.svg)

Un MAC è di 48 bit: 12 cifre esadecimali. La prima metà indica di solito il produttore (OUI), la seconda identifica la singola scheda.

> **Nel mondo reale · Il MAC che cambia.** Smartphone e computer recenti, per proteggere la privacy, usano spesso sul Wi-Fi un **MAC casuale**, diverso per ogni rete. In quel caso la prima metà non indica il produttore. Se il MAC del tuo telefono non corrisponde a quello scritto nelle impostazioni «Info», è per questo.

<a id="a-l05-01"></a>
**Attività · A-L05-01** · il tuo MAC

1. Apri il terminale e scrivi il comando del tuo sistema. Sono comandi che **osservano** e non cambiano nulla.

   | Sistema | Comando | Dove guardare |
   | --- | --- | --- |
   | Windows | `ipconfig /all` | riga «Indirizzo fisico» della scheda con il *Gateway predefinito* |
   | macOS | `ifconfig en0` (o `en1`) | riga che comincia con `ether` |
   | Linux | `ip link` | riga `link/ether` della tua scheda (salta `lo`) |

2. Copia il tuo MAC sul quaderno. Riscrivilo nelle altre due forme (con i due punti o i trattini, e nel formato Cisco).
3. Converti in binario la **prima coppia**.

<details>
<summary>Che cosa aspettarsi</summary>

Troverai 12 cifre esadecimali in sei coppie. Su Windows saranno maiuscole e separate da trattini, su macOS e Linux minuscole e separate da due punti.

Se hai più schede (cavo e Wi-Fi), ciascuna ha il **suo** MAC: è normale. Se il MAC del Wi-Fi sembra «inventato» e cambia da una rete all'altra, è il MAC casuale del box «Il MAC che cambia».

</details>

<a id="q-l05-05"></a>
**Ferma e prova · Q-L05-05** · *scelta singola*

Quale di questi **non** può essere un indirizzo MAC valido?

- **A.** `00-1A-2B-3C-4D-5E`
- **B.** `00:1a:2b:3c:4d:5e`
- **C.** `001a.2b3c.4d5e`
- **D.** `00:1A:2B:3C:4D`

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Valido: forma con i trattini.
- **B.** Valido: è lo stesso indirizzo di A, in minuscolo e con i due punti.
- **C.** Valido: ancora lo stesso indirizzo, in formato Cisco.
- **D.** Ha solo **cinque** coppie: 10 cifre, cioè 40 bit. Un MAC ne ha sempre 48, cioè sei coppie. Conta le coppie: è il controllo più rapido.

</details>

---

<a id="l05_8"></a>
## 5.8 Un assaggio di IPv6

In L02 il comando `ipconfig` ti ha mostrato una riga strana, «Indirizzo IPv6 locale rispetto al collegamento», con qualcosa come `fe80::1c2b:9a4f:6d3e:21a7`. Ora puoi riconoscerlo: sono cifre esadecimali.

Un indirizzo **IPv6** è lungo **128 bit**. Si scrive in **8 gruppi** di **4 cifre esadecimali**, separati da due punti. Ogni gruppo è quindi lungo 4 × 4 = **16 bit**. Ecco un esempio, con il blocco di indirizzi che i manuali usano apposta per gli esempi:

`2001:0db8:0000:0000:0000:ff00:0042:8329`

Il gruppo `0db8`, aperto, diventa:

| Cifra | 0 | d | b | 8 |
| --- | --- | --- | --- | --- |
| Bit | `0000` | `1101` | `1011` | `1000` |

Tutti quegli zeri si possono abbreviare, e gli indirizzi IPv6 hanno regole precise per farlo: le vedrai in L18, insieme al resto di IPv6. Per oggi ti basta sapere **leggere** un gruppo.

<a id="q-l05-06"></a>
**Ferma e prova · Q-L05-06** · *calcolo*

Scrivi in binario il gruppo IPv6 `ff00`.

<details>
<summary>Riscontro</summary>

**`1111111100000000`**, cioè `1111` `1111` `0000` `0000`: sedici bit, come ogni gruppo IPv6. Gli zeri finali contano: senza, il gruppo varrebbe tutt'altro.

</details>

---

<a id="l05_9"></a>
## 5.9 Spiegalo con parole tue

<a id="e-l05-01"></a>
**Spiegalo con parole tue · E-L05-01** · *risposta aperta*

Il tecnico al telefono ha detto a Marta: «Il MAC si scrive in esadecimale perché così è corto e si vede subito che bit ci sono». Spiega a Marta, in 4–6 righe, che cosa voleva dire. Usa le parole nibble, bit e cifra.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che **ogni cifra esadecimale corrisponde esattamente a 4 bit** (un nibble);
- spiega che così 48 bit diventano 12 cifre, più facili da leggere e dettare;
- spiega che si passa ai bit cifra per cifra, senza calcoli sul numero intero (a differenza del decimale).

**Esempio:** «Il MAC è fatto di 48 bit. Scritti come zeri e uni sarebbero una fila lunghissima. In esadecimale ogni cifra vale esattamente quattro bit, un nibble: così i 48 bit diventano 12 cifre. E per sapere quali bit ci sono basta trasformare ogni cifra nei suoi quattro bit, una alla volta. Con il decimale invece dovresti fare un calcolo su tutto il numero.»

</details>

---

<a id="l05_r2"></a>
## Riepilogo

- L'**esadecimale** ha sedici cifre: 0–9 e **A–F** (A = 10, B = 11, C = 12, D = 13, E = 14, F = 15).
- **Una cifra esadecimale = 4 bit = un nibble.** Un byte si scrive con due cifre esadecimali.
- **Da binario a esadecimale:** taglia in gruppi di 4 **da destra**, converti ogni gruppo con 8 4 2 1, metti in fila.
- **Da esadecimale a binario:** ogni cifra diventa **sempre** 4 bit, con gli zeri.
- **Da esadecimale (due cifre) a decimale:** prima cifra × 16 + seconda cifra. **Da decimale a esadecimale:** dividi per 16, quoziente e resto. Controlla passando dal binario.
- `10` esadecimale vale **16**. In programmazione si scrive spesso `0x10`.
- Un **MAC** è di 48 bit: 12 cifre esadecimali, scritte con trattini, due punti o, sugli apparati Cisco, a gruppi di quattro con i punti. La prima metà (OUI) indica di solito il produttore.
- Un **IPv6** è di 128 bit: 8 gruppi di 4 cifre esadecimali, ciascuno di 16 bit.

---

<a id="l05_v"></a>
## 5.10 Verifica della lezione

Dodici domande; le ultime tre ripassano L03 e L04. Fai i calcoli a mano, poi controlla nel paragrafo 5.11.

<a id="v-l05-01"></a>
### V-L05-01 · calcolo

Converti in esadecimale: `01111010`.

<a id="v-l05-02"></a>
### V-L05-02 · calcolo

Converti `6C` in binario a 8 bit e in decimale.

<a id="v-l05-03"></a>
### V-L05-03 · scelta singola

Quante cifre esadecimali servono per scrivere un indirizzo MAC completo?

- **A.** 6
- **B.** 12
- **C.** 24
- **D.** 48

<a id="v-l05-04"></a>
### V-L05-04 · trova l'errore

Uno studente scrive: «`4B` in decimale vale 4 × 10 + 11 = 51». Dov'è l'errore, e qual è il valore giusto?

<a id="v-l05-05"></a>
### V-L05-05 · vero o falso, con motivazione

«`aa:bb:cc:00:11:22` e `AA-BB-CC-00-11-22` sono due indirizzi MAC diversi.»

<a id="v-l05-06"></a>
### V-L05-06 · calcolo

Converti in esadecimale il numero decimale **220**, poi il numero decimale **32**.

<a id="v-l05-07"></a>
### V-L05-07 · scelta multipla (più risposte giuste)

Quali di questi sono numeri esadecimali validi? Seleziona tutte le risposte corrette.

- **A.** `1F`
- **B.** `G4`
- **C.** `00`
- **D.** `BE`
- **E.** `2H`

<a id="v-l05-08"></a>
### V-L05-08 · scenario

Su uno switch Cisco leggi il MAC `a45e.600b.3c9f`. Sull'etichetta della stampante di Marta c'è scritto `A4:5E:60:0B:3C:9F`. Si tratta dello stesso dispositivo? Motiva.

<a id="v-l05-09"></a>
### V-L05-09 · risposta aperta

Spiega perché un gruppo di un indirizzo IPv6, come `0db8`, vale 16 bit.

<a id="v-l05-10"></a>
### V-L05-10 · ripasso L04 · calcolo

Converti in binario a 8 bit: **224**.

<a id="v-l05-11"></a>
### V-L05-11 · ripasso L04 · scelta singola

Un sensore del magazzino misura la temperatura e la invia come numero intero, usando 6 bit. Qual è il numero più alto che può inviare?

- **A.** 6
- **B.** 12
- **C.** 63
- **D.** 64

<a id="v-l05-12"></a>
### V-L05-12 · ripasso L03 · scelta singola

La stampante di Marta riceve i documenti dai PC dell'ufficio e li stampa. Che cos'è, nel vocabolario di L03?

- **A.** Un apparato di rete che fa da client.
- **B.** Un host che fa da server.
- **C.** Un host che fa da client.
- **D.** Un apparato di rete che fa da server.

---

<a id="l05_s"></a>
## 5.11 Soluzioni ragionate

<a id="s-v-l05-01"></a>
### Soluzione V-L05-01

**7A.** `0111` = 4 + 2 + 1 = 7; `1010` = 8 + 2 = 10 = A.

<a id="s-v-l05-02"></a>
### Soluzione V-L05-02

**`01101100`**, cioè **108**. 6 → `0110`, C → `1100`. In decimale: 6 × 16 + 12 = 96 + 12 = 108. Controllo dal binario: 64 + 32 + 8 + 4 = 108.

<a id="s-v-l05-03"></a>
### Soluzione V-L05-03

**Risposta corretta: B.**

- **A.** 6 sono i **byte** (o le coppie), non le cifre.
- **B.** Corretta: 48 bit : 4 bit per cifra = 12 cifre.
- **C.** Hai contato 2 bit per cifra: una cifra esadecimale ne vale 4.
- **D.** 48 sono i **bit**.

<a id="s-v-l05-04"></a>
### Soluzione V-L05-04

Lo studente ha dato alla prima cifra il peso **10**, come nel decimale. In esadecimale la prima cifra di una coppia pesa **16**: 4B = 4 × 16 + 11 = 64 + 11 = **75**. Controllo dal binario: `0100` `1011` = `01001011` = 64 + 8 + 2 + 1 = 75.

<a id="s-v-l05-05"></a>
### Soluzione V-L05-05

**Falso.** È lo stesso indirizzo: maiuscole e minuscole non contano, e trattini e due punti sono solo separatori.

<a id="s-v-l05-06"></a>
### Soluzione V-L05-06

- **220 = DC.** 220 : 16 = 13 resto 12 (13 × 16 = 208; 220 − 208 = 12) → D, C. Controllo: 220 = `11011100` → `1101` `1100` → DC.
- **32 = 20.** 32 : 16 = 2 resto 0 → 2, 0. Come in CT-L05-01 con il 16: in esadecimale «20» vale trentadue.

<a id="s-v-l05-07"></a>
### Soluzione V-L05-07

**Risposte corrette: A, C, D.**

- **A.** Corretta: 1 e F sono cifre esadecimali.
- **B.** G non è una cifra esadecimale.
- **C.** Corretta: zero.
- **D.** Corretta: B ed E sono cifre (vale 190).
- **E.** H non è una cifra esadecimale.

<a id="s-v-l05-08"></a>
### Soluzione V-L05-08

**Sì, è lo stesso dispositivo** (o meglio, la stessa scheda di rete). Le 12 cifre sono identiche: a4 5e 60 0b 3c 9f. Cambiano solo il formato (gruppi di quattro con i punti, nello stile Cisco, invece di coppie con i due punti) e le maiuscole, che non contano.

<a id="s-v-l05-09"></a>
### Soluzione V-L05-09

Il gruppo ha **4 cifre esadecimali**, e ogni cifra esadecimale corrisponde a **4 bit**: 4 × 4 = 16 bit. Una buona risposta cita il legame «una cifra = 4 bit»; meglio ancora se aggiunge che 8 gruppi da 16 bit fanno i 128 bit di un indirizzo IPv6.

<a id="s-v-l05-10"></a>
### Soluzione V-L05-10

**`11100000`** = 128 + 64 + 32. È uno degli «uni da sinistra» della [Tabella 4.3 di L04](L04_bit_byte_binario.md#l04_7). In esadecimale, per inciso, è **E0**.

<a id="s-v-l05-11"></a>
### Soluzione V-L05-11

**Risposta corretta: C.**

- **A.** È il numero di bit.
- **B.** È 6 × 2: le combinazioni raddoppiano, non si sommano.
- **C.** Corretta: 2⁶ = 64 combinazioni, da 0 a 63.
- **D.** 64 è il numero di combinazioni, non il valore massimo.

Se ti sei bloccato, rileggi [4.5 in L04](L04_bit_byte_binario.md#l04_5).

<a id="s-v-l05-12"></a>
### Soluzione V-L05-12

**Risposta corretta: B.**

- **A.** La stampante non inoltra messaggi, e non chiede: risponde.
- **B.** Corretta: è un host (usa la rete come destinatario) e fa da server (offre il servizio di stampa).
- **C.** Il client è il PC che chiede di stampare.
- **D.** Non è un apparato di rete: non inoltra i messaggi di altri.

Rileggi [3.3 in L03](L03_che_cos_e_una_rete.md#l03_3).

---

<a id="l05_k"></a>
## 5.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L05-01 | Le cifre esadecimali da 10 a 15? | A = 10, B = 11, C = 12, D = 13, E = 14, F = 15 |
| K-L05-02 | Quanti bit per una cifra esadecimale? Come si chiama il gruppo? | 4 bit, un nibble |
| K-L05-03 | Come si converte da binario a esadecimale? | Gruppi di 4 da destra, ogni gruppo con 8 4 2 1, in fila |
| K-L05-04 | Come si calcola il valore decimale di una coppia esadecimale? | Prima cifra × 16 + seconda cifra |
| K-L05-05 | Quanto vale `10` in esadecimale? | 16 |
| K-L05-06 | Lunghezza di un MAC in bit, byte e cifre esadecimali? | 48 bit, 6 byte, 12 cifre |
| K-L05-07 | Tre forme di scrittura di un MAC? | `A4-5E-…` (trattini), `a4:5e:…` (due punti), `a45e.600b.3c9f` (Cisco) |
| K-L05-08 | Che cosa indica di solito la prima metà di un MAC? | Il produttore (OUI, assegnato dall'IEEE) |
| K-L05-09 | Struttura di un indirizzo IPv6? | 128 bit, 8 gruppi di 4 cifre esadecimali, 16 bit per gruppo |

---

<a id="l05_f"></a>
## Fonti della lezione

- IEEE Std 802-2024, *IEEE Standard for Local and Metropolitan Area Networks: Overview and Architecture*, § 8, «MAC addresses» (sostituisce l'edizione 2014).
- D. Eastlake 3rd, J. Abley, Y. Li, *IANA Considerations and IETF Protocol and Documentation Usage for IEEE 802 Parameters*, RFC 9542, 2024, § 2.1: indirizzi MAC a 48 bit, prefisso assegnato dall'IEEE e OUI. <https://www.rfc-editor.org/rfc/rfc9542>.
- R. Hinden, S. Deering, *IP Version 6 Addressing Architecture*, RFC 4291, 2006: indirizzi di 128 bit, rappresentazione in 8 gruppi da 16 bit.
- G. Huston, A. Lord, P. Smith, *IPv6 Address Prefix Reserved for Documentation*, RFC 3849, 2004: il blocco 2001:db8::/32 usato negli esempi.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.4.

L'indirizzo MAC dell'etichetta è d'esempio. Tutti i calcoli sono ricontrollati con un programma.

---

[← Lezione 4 · Bit, byte e numeri binari](L04_bit_byte_binario.md) · [Indice](../README.md#indice) · [Lezione 6 · Velocità e misure →](L06_velocita_e_misure.md)
