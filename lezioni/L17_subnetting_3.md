<a id="l17"></a>
# Lezione 17 · Subnetting 3: VLSM e piano di indirizzi

*Parte III · Indirizzi e destinazioni*

| | |
| --- | --- |
| **Durata** | Circa due ore. Conviene dividerla in due sedute, con la pausa dopo il paragrafo 17.4. |
| **Ti serve** | Carta a quadretti, matita, la tabella 16.1 di L16. Un foglio di calcolo, se vuoi, per il piano dell'attività 17.7. |
| **Prima di questa lezione** | [L16 Subnetting 2](L16_subnetting_2.md): prefissi dai requisiti, elenco delle sottoreti. |
| **Esame CCNA v2.0** | 1.3: progettare e verificare un piano di indirizzi con sottoreti di dimensioni diverse (VLSM); riconoscere sovrapposizioni e indirizzi non validi. |

**Alla fine di questa lezione saprai:**

1. spiegare che cos'è il **VLSM** e quando serve;
2. assegnare sottoreti di grandezza diversa da un unico blocco, **dalla più grande alla più piccola**, senza sovrapposizioni;
3. controllare che una sottorete sia **allineata** (che il suo inizio sia un multiplo della sua dimensione);
4. scoprire gli errori di un piano: sovrapposizioni, reti non allineate, host che non ci stanno;
5. scrivere e documentare un **piano di indirizzi** con margine per crescere, e riconoscere quando più reti si possono **riassumere** in una.

---

<a id="l17_1"></a>
## 17.1 Il problema di oggi: il piano che non regge

Il tecnico ha mostrato a Marta il piano di L16: quattro `/26` da 62 host. Marta lo ha letto con attenzione e ha fatto tre osservazioni.

> «Nell'officina ci sono la stazione di diagnosi, due tablet e un paio di prese per i portatili dei meccanici: dieci indirizzi bastano e avanzano. Il Wi-Fi per i clienti invece… nelle giornate dei tagliandi ci sono venti persone in sala d'attesa, ognuno con telefono e magari tablet, più i dipendenti con i loro telefoni. Il fornitore degli access point dice di prevedere **ottanta** dispositivi. E poi: stiamo pensando a un secondo punto, la carrozzeria dall'altra parte della città. Non ci servono indirizzi anche per quella?»

Tre osservazioni giuste, e tutte e tre mettono in crisi il piano: gli ospiti non stanno in 62 host; l'officina ne spreca cinquanta; la seconda sede non c'è. Con reti tutte uguali (L16, V-L16-05) non si esce dal problema. Serve un'idea in più.

<a id="l17_p"></a>
### Prova a indovinare

<a id="p-l17-01"></a>
**Prova a indovinare · P-L17-01** · *previsione*

Da un unico `/24` servono una rete da 80 host, una da 30 e alcune da 10. Con quale strategia?

- **A.** Non si può: bisogna chiedere un `/23` al provider.
- **B.** Si usano prefissi diversi, cominciando dalla più piccola, per non sprecare.
- **C.** Si usano prefissi diversi per reti diverse, cominciando ad assegnare la più grande.
- **D.** Si mettono tutti nella rete da 80, che è la più grande.

<a id="p-l17-02"></a>
**Prova a indovinare · P-L17-02** · *previsione*

Un collega propone la sottorete `192.168.10.72/28`. È una sottorete valida?

- **A.** No: un `/28` deve cominciare a un multiplo di 16, e 72 non lo è.
- **B.** Sì: qualunque numero può essere l'inizio di una sottorete.
- **C.** Sì, ma solo se 72 è pari.
- **D.** No: un `/28` può cominciare solo a .0.

Le risposte arriveranno nei paragrafi 17.2 e 17.3.

<a id="l17_r"></a>
### Cosa ti serve già sapere

<a id="r-l17-01"></a>
**Controllo lampo · R-L17-01**

Qual è il prefisso più lungo che offre almeno 30 host?

<details>
<summary>Riscontro</summary>

**`/27`**: 2⁵ − 2 = 30. Il `/28` ne dà solo 14. Rileggi [16.4 in L16](L16_subnetting_2.md#l16_4).

</details>

<a id="r-l17-02"></a>
**Controllo lampo · R-L17-02**

Le sottoreti `/27` di un `/24` cominciano a…?

<details>
<summary>Riscontro</summary>

Multipli di **32**: 0, 32, 64, 96, 128, 160, 192, 224. Rileggi [16.3 in L16](L16_subnetting_2.md#l16_3).

</details>

---

<a id="l17_2"></a>
## 17.2 VLSM: ogni rete con il suo prefisso

**VLSM** (*Variable Length Subnet Mask*, maschera di lunghezza variabile) vuol dire semplicemente: **dentro lo stesso blocco, sottoreti diverse possono avere prefissi diversi**. Una rete grande dove servono molti host, reti piccole dove ne servono pochi.

Il metodo è sempre lo stesso, in quattro passi:

1. **Elenca** le reti con il numero di host richiesti, e per ciascuna trova il **prefisso** più lungo che basta (2ʰ − 2 ≥ host). Nel conto metti anche il **gateway**: occupa un indirizzo come gli altri dispositivi.
2. **Ordina** le reti dalla più grande alla più piccola.
3. **Assegna** in ordine: ogni rete comincia al **primo indirizzo libero** che sia **allineato** alla sua dimensione.
4. **Controlla**: nessuna sovrapposizione, ogni rete dentro il blocco di partenza, il resto libero annotato.

Perché dalla più grande? Perché un blocco grande ha bisogno di un inizio «rotondo» (un multiplo della sua dimensione). Se metti prima le piccole, rischi di lasciare buchi in cui la grande non entra più. Mettendo prima le grandi, le piccole riempiono gli spazi che restano.

Ecco la risposta a **P-L17-01**: è la **C**. Prefissi diversi, cominciando dalla più grande. Un `/23` (**A**) non è necessario, come vedrai fra poco; e gli indirizzi privati, comunque, non si chiedono al provider (L14). Cominciare dalle piccole (**B**) sembra risparmioso, ma è proprio ciò che crea i buchi. Mettere tutto nella rete grande (**D**) annulla la separazione che volevamo.

<a id="f-l17-01"></a>
**Figura 17.1**

![Una barra di 256 indirizzi riempita in ordine: un blocco da 128 per gli ospiti, due da 32, tre da 16 e uno da 4, uno dopo l'altro senza spazi, con l'ultima parte libera. Se i blocchi piccoli si sistemano sparsi, quello grande non trova più posto allineato.](../figure/L17/F-L17-01.svg)

Il blocco `/24` si riempie dalla rete più grande alla più piccola: ogni pezzo entra al primo posto libero allineato alla sua dimensione.

---

<a id="l17_3"></a>
## 17.3 L'allineamento

Una sottorete di dimensione **D** (2ʰ indirizzi) può cominciare **solo a un multiplo di D**. È una conseguenza diretta di come funziona la maschera: l'indirizzo di rete ha tutti i bit di host a 0, e i numeri con gli ultimi h bit a 0 sono esattamente i multipli di 2ʰ.

| Prefisso | Dimensione | Inizi possibili nell'ultimo ottetto |
| --- | --- | --- |
| `/25` | 128 | 0, 128 |
| `/26` | 64 | 0, 64, 128, 192 |
| `/27` | 32 | 0, 32, 64, … , 224 |
| `/28` | 16 | 0, 16, 32, … , 240 |
| `/29` | 8 | 0, 8, 16, … , 248 |
| `/30` | 4 | 0, 4, 8, … , 252 |

Ecco la risposta a **P-L17-02**: è la **A**. 72 non è un multiplo di 16 (16 × 4 = 64, 16 × 5 = 80). `192.168.10.72/28` **non è** un indirizzo di rete: è un host della sottorete `192.168.10.64/28`. Non basta che sia pari (**C**: 72 è pari, ma serve un multiplo di 16), e non c'è solo lo .0 (**D**). Qualunque numero (**B**) andrebbe bene solo per un `/32`.

> **Errore tipico · Scrivere sul piano «`.72/28`».** Con la maschera `/28` quell'indirizzo non è una rete, e il piano descrive una sottorete che non esiste. Alcuni sistemi se ne accorgono: su Windows, per esempio, `route add` rifiuta con un errore una destinazione che non si accorda con la maschera. Il controllo è uno solo: **inizio ÷ dimensione deve dare un numero intero**.

<a id="q-l17-01"></a>
**Ferma e prova · Q-L17-01** · *scelta multipla (più risposte giuste)*

Quali sono indirizzi di rete **validi**? Seleziona tutte le risposte corrette.

- **A.** `10.0.0.96/27`
- **B.** `10.0.0.100/30`
- **C.** `10.0.0.48/26`
- **D.** `10.0.0.200/29`
- **E.** `10.0.0.24/28`

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D.**

- **A.** Corretta: 96 ÷ 32 = 3.
- **B.** Corretta: 100 ÷ 4 = 25.
- **C.** 48 ÷ 64 non è intero: `.48` sta dentro `10.0.0.0/26`.
- **D.** Corretta: 200 ÷ 8 = 25.
- **E.** 24 ÷ 16 = 1,5: `.24` sta dentro `10.0.0.16/28`.

</details>

---

<a id="l17_4"></a>
## 17.4 Il piano dell'officina

<a id="es-l17-01"></a>
**Esempio svolto · ES-L17-01** · VLSM dentro `192.168.10.0/24`

**Passo 1. Requisiti e prefissi.** Il tecnico e Marta elencano le reti, con un po' di margine sugli host richiesti oggi.

| Rete | Host necessari | Prefisso | Host disponibili | Dimensione |
| --- | --- | --- | --- | --- |
| Ospiti (Wi-Fi clienti) | 80 | `/25` | 126 | 128 |
| Seconda sede (futura) | 25 | `/27` | 30 | 32 |
| Ufficio | 20 | `/27` | 30 | 32 |
| Magazzino | 12 | `/28` | 14 | 16 |
| Officina | 10 | `/28` | 14 | 16 |
| Gestione degli apparati | 8 | `/28` | 14 | 16 |
| Collegamento fra le due sedi | 2 | `/30` | 2 | 4 |

(La rete di **gestione** serve a raggiungere gli apparati stessi, come lo switch gestito e gli access point, separatamente dagli utenti: la incontrerai in L25. Il **collegamento** fra le sedi è il pezzo di rete fra i due router: due soli indirizzi, Parte V.)

**Passo 2. Ordine:** già in ordine di dimensione. Fra le due `/27` e fra le tre `/28` l'ordine è indifferente.

**Passo 3. Assegnazione.**

<a id="t-l17-01"></a>
**Tabella 17.1 · T-L17-01** · il piano di indirizzi dell'officina (bozza)

| Rete | Sottorete | Primo host | Ultimo host | Broadcast | Gateway |
| --- | --- | --- | --- | --- | --- |
| Ospiti | `192.168.10.0/25` | 192.168.10.1 | 192.168.10.126 | 192.168.10.127 | .1 |
| Seconda sede | `192.168.10.128/27` | 192.168.10.129 | 192.168.10.158 | 192.168.10.159 | .129 |
| Ufficio | `192.168.10.160/27` | 192.168.10.161 | 192.168.10.190 | 192.168.10.191 | .161 |
| Magazzino | `192.168.10.192/28` | 192.168.10.193 | 192.168.10.206 | 192.168.10.207 | .193 |
| Officina | `192.168.10.208/28` | 192.168.10.209 | 192.168.10.222 | 192.168.10.223 | .209 |
| Gestione | `192.168.10.224/28` | 192.168.10.225 | 192.168.10.238 | 192.168.10.239 | .225 |
| Collegamento | `192.168.10.240/30` | 192.168.10.241 | 192.168.10.242 | 192.168.10.243 | — |
| *Libero* | `.244` – `.255` | | | | |

Come si è arrivati a ogni inizio: gli ospiti a .0 (multiplo di 128); il primo libero dopo è .128, multiplo di 32 → seconda sede; poi .160 → ufficio; poi .192, multiplo di 16 → magazzino; .208 → officina; .224 → gestione; .240, multiplo di 4 → collegamento.

**Passo 4. Controllo.** Ogni broadcast è l'inizio della riga successiva meno uno; nessuna riga esce dal `/24`; restano liberi **12 indirizzi** (da .244 a .255), cioè un `/30` (`.244`) e un `/29` (`.248`) per il futuro.

**Convenzione per il gateway:** il **primo host** di ogni rete. Non è obbligatorio, ma una regola fissa evita errori come quello della stazione di diagnosi di L13.

**Il ragionamento in breve:** prefissi dai requisiti → ordine decrescente → ogni rete al primo inizio libero e allineato → controllo dei confini e del libero.

Rispetto al piano di L16, tutti stanno nel `/24`: gli ospiti hanno 126 host invece di 62, l'officina 14 invece di 62, e ci sono anche la seconda sede, la gestione e il collegamento. È la forza del VLSM.

<a id="cg-l17-01"></a>
**Caso guidato · CG-L17-01** · la ditta di traslochi

Da `172.16.40.0/24` servono: **Magazzino 50 host**, **Uffici 25 host**, **Autisti (tablet) 12 host**, **due collegamenti** fra router da 2 host ciascuno. Completa.

1. Prefissi: Magazzino **____**, Uffici **____**, Autisti **____**, Collegamenti **____**.
2. Assegnazione:

| Rete | Sottorete | Broadcast |
| --- | --- | --- |
| Magazzino | **________** | **________** |
| Uffici | **________** | **________** |
| Autisti | **________** | **________** |
| Collegamento 1 | **________** | **________** |
| Collegamento 2 | **________** | **________** |

3. Primo indirizzo libero dopo il piano: **________**.

<details>
<summary>Riscontro</summary>

1. Magazzino **`/26`** (62), Uffici **`/27`** (30), Autisti **`/28`** (14), Collegamenti **`/30`** (2).
2.

| Rete | Sottorete | Broadcast |
| --- | --- | --- |
| Magazzino | `172.16.40.0/26` | 172.16.40.63 |
| Uffici | `172.16.40.64/27` | 172.16.40.95 |
| Autisti | `172.16.40.96/28` | 172.16.40.111 |
| Collegamento 1 | `172.16.40.112/30` | 172.16.40.115 |
| Collegamento 2 | `172.16.40.116/30` | 172.16.40.119 |

3. **`172.16.40.120`**: da lì a .255 resta tutto libero, compresa la metà alta del blocco (`172.16.40.128/25`).

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, ripeti i quattro passi del VLSM e la regola dell'allineamento.

---

<a id="l17_5"></a>
## 17.5 Trovare gli errori in un piano

Un piano sbagliato produce guasti che sembrano misteriosi: due reti che si «rubano» indirizzi, un gateway che non risponde, dispositivi che non ci stanno. Prima di configurare, si controllano quattro cose:

1. **Allineamento:** ogni inizio è un multiplo della dimensione?
2. **Sovrapposizioni:** l'intervallo di ogni rete (da rete a broadcast) è separato da tutti gli altri?
3. **Capienza:** gli host disponibili bastano per gli host richiesti, gateway compreso?
4. **Confini:** ogni rete sta dentro il blocco di partenza?

<a id="es-l17-02"></a>
**Esempio svolto · ES-L17-02** · il piano con l'errore

Un'agenzia viaggi ha ricevuto da un consulente questo piano per `10.50.0.0/24`:

| Rete | Host richiesti (gateway compreso) | Sottorete scritta |
| --- | --- | --- |
| Sportello | 40 | `10.50.0.0/26` |
| Back office | 20 | `10.50.0.32/27` |
| Telefoni | 10 | `10.50.0.72/28` |
| Ospiti | 30 | `10.50.0.96/28` |

Controlliamo riga per riga, scrivendo gli intervalli.

- **Sportello** `10.50.0.0/26`: da .0 a .63. Allineata, 62 ≥ 40. **OK.**
- **Back office** `10.50.0.32/27`: da .32 a .63. Allineata, ma **dentro lo sportello**: sovrapposizione.
- **Telefoni** `10.50.0.72/28`: 72 non è multiplo di 16. **Non allineata** (la rete vera sarebbe .64/28, da .64 a .79).
- **Ospiti** `10.50.0.96/28`: allineata (96 ÷ 16 = 6), ma 14 host < 30 richiesti. **Capienza insufficiente.**

**Piano corretto** (VLSM dalla più grande): Sportello `10.50.0.0/26` (.0–.63); Ospiti `10.50.0.64/27` (.64–.95); Back office `10.50.0.96/27` (.96–.127); Telefoni `10.50.0.128/28` (.128–.143). Resta libero da .144 a .255.

**Il ragionamento in breve:** scrivi per ogni rete l'intervallo da rete a broadcast; gli errori saltano all'occhio sulla retta dei numeri.

<a id="q-l17-02"></a>
**Ferma e prova · Q-L17-02** · *scelta singola*

Quale coppia di sottoreti si **sovrappone**?

- **A.** `192.168.5.0/26` e `192.168.5.64/26`
- **B.** `192.168.5.0/27` e `192.168.5.32/28`
- **C.** `192.168.5.240/30` e `192.168.5.244/30`
- **D.** `192.168.5.128/25` e `192.168.5.192/27`

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** .0–.63 e .64–.127: confinanti, non sovrapposte.
- **B.** .0–.31 e .32–.47: separate.
- **C.** .240–.243 e .244–.247: separate.
- **D.** Giusto: .128–.255 contiene .192–.223.

</details>

---

<a id="l17_6"></a>
## 17.6 Riassumere: più reti in una

Un piano ben fatto ha un vantaggio nascosto. Le tre reti piccole dell'officina, magazzino (`.192/28`), officina (`.208/28`) e gestione (`.224/28`), insieme al collegamento e al libero, occupano tutto l'intervallo da .192 a .255. Quell'intervallo è un blocco allineato: **`192.168.10.192/26`**.

Un router lontano, per esempio quello della seconda sede, non ha bisogno di conoscere le reti una per una: gli basta sapere che «tutto `192.168.10.192/26` si raggiunge da quella parte». Una sola riga invece di tre, una per il magazzino, una per l'officina e una per la gestione (il collegamento lo conosce già, perché ci è attaccato). Si chiama **riassunto** o **aggregazione** (*summarization*), ed è uno dei motivi per cui i piani si progettano con reti contigue e allineate.

La regola per riconoscere un riassunto **esatto**: più reti contigue diventano un solo blocco, senza niente in più, **solo se** insieme riempiono per intero un blocco allineato. Quattro `/28` consecutive che cominciano a un multiplo di 64 formano un `/26`; le due metà `/25` dello stesso `/24` formano il `/24`. Nel nostro caso le reti in uso non riempiono tutto il `/26`: gli indirizzi da `.244` a `.255` sono liberi. Il riassunto si può usare lo stesso, perché quegli indirizzi fanno parte del nostro piano e nessun altro li usa. Non deve invece comprendere reti che stanno **da un'altra parte**: il traffico per loro potrebbe arrivare a noi.

Userai i riassunti nelle tabelle di routing (L34, L37). Per ora basta riconoscerli.

<a id="q-l17-03"></a>
**Ferma e prova · Q-L17-03** · *scelta singola*

Quale prefisso riassume esattamente `10.1.4.0/24`, `10.1.5.0/24`, `10.1.6.0/24` e `10.1.7.0/24`?

- **A.** `10.1.4.0/22`
- **B.** `10.1.0.0/16`
- **C.** `10.1.4.0/23`
- **D.** `10.1.4.0/21`

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: quattro `/24` = un blocco di 4 nel terzo ottetto (da 4 a 7), allineato perché 4 è multiplo di 4. Quattro reti = 2 bit in meno: `/22`.
- **B.** Comprende anche moltissime altre reti: non è esatto.
- **C.** `/23` copre solo 4 e 5.
- **D.** `/21` è un blocco di 8 nel terzo ottetto: comincerebbe a 0 (`10.1.0.0/21`, da 0 a 7) e includerebbe anche 0–3. Scritto con `.4` non è nemmeno allineato.

</details>

---

<a id="l17_7"></a>
## 17.7 Il tuo piano

<a id="a-l17-01"></a>
**Attività · A-L17-01** · progettare un piano su carta

Una piccola palestra ha `192.168.30.0/24` e chiede posto per questi dispositivi: **Wi-Fi clienti 100**, **Staff 20**, **Telecamere 10**, **Tornelli e casse 5**, **Gestione 5**. A ogni rete aggiungi un indirizzo per il gateway.

1. Scrivi su carta, o in un foglio di calcolo, la tabella dei requisiti con i prefissi.
2. Assegna con il VLSM e compila la tabella completa: sottorete, primo host, ultimo host, broadcast, gateway (primo host).
3. Disegna la retta da 0 a 256 e colora le reti.
4. Annota il libero.

<details>
<summary>Che cosa aspettarsi</summary>

Prefissi, contando anche il gateway: clienti `/25` (101 indirizzi), staff `/27` (21), telecamere `/28` (11), tornelli `/29` (6: i 5 dispositivi e il gateway), gestione `/29` (6). Una soluzione:

| Rete | Sottorete | Primo host | Ultimo host | Broadcast |
| --- | --- | --- | --- | --- |
| Clienti | `192.168.30.0/25` | 192.168.30.1 | 192.168.30.126 | 192.168.30.127 |
| Staff | `192.168.30.128/27` | 192.168.30.129 | 192.168.30.158 | 192.168.30.159 |
| Telecamere | `192.168.30.160/28` | 192.168.30.161 | 192.168.30.174 | 192.168.30.175 |
| Tornelli | `192.168.30.176/29` | 192.168.30.177 | 192.168.30.182 | 192.168.30.183 |
| Gestione | `192.168.30.184/29` | 192.168.30.185 | 192.168.30.190 | 192.168.30.191 |

Libero da .192 a .255: un `/26` intero. Se tornelli o gestione crescessero oltre 5 dispositivi, i `/29` andrebbero allargati a `/28`: è proprio il margine che quel `/26` libero permette. Altre soluzioni sono corrette se rispettano allineamento, capienza e assenza di sovrapposizioni.

</details>

<a id="ct-l17-01"></a>
**Caso tuo · CT-L17-01** · la carrozzeria cresce

Un anno dopo, la seconda sede (la carrozzeria) ha bisogno di **45** host invece di 25. Nel piano dell'officina (T-L17-01) la sua rete è un `/27`. Che cosa proponi? Cerca una soluzione dentro il `/24`, senza spostare le altre reti; se non c'è, dillo e spiega l'alternativa.

<details>
<summary>Soluzione</summary>

45 host richiedono un `/26` (62 host, 64 indirizzi), allineato a un multiplo di 64: 0, 64, 128, 192.

- `.0` e `.64` sono occupati dagli ospiti (`.0/25` copre .0–.127).
- `.128/26` occuperebbe .128–.191: c'è dentro l'ufficio (`.160/27`).
- `.192/26` occuperebbe .192–.255: ci sono magazzino, officina, gestione e collegamento.

Dentro il `/24`, **senza spostare altre reti, non c'è posto**. Le alternative:

1. **Spostare l'ufficio** in un altro punto, liberando `.128/26` per la carrozzeria. Ma l'ufficio (`/27`) non trova spazio libero allineato: il libero è solo .244–.255. Non basta.
2. **Ridurre gli ospiti** a un `/26` (62 host invece dei 126 previsti): libera `.64/26` per la carrozzeria. Ma 62 < 80: rispetta il requisito solo se il fornitore degli access point rivede la stima. Così com'è, non va.
3. **Un blocco nuovo per la seconda sede**, per esempio `192.168.20.0/24`: è la soluzione più pulita. Ogni sede ha il suo `/24`, e il riassunto delle reti per sede resta semplice. In una rete privata gli indirizzi non mancano: è più importante l'ordine.

Una buona risposta riconosce che manca un `/26` allineato libero e propone una delle alternative motivandola. La terza è quella che i professionisti sceglierebbero, e il motivo è una lezione: **un piano deve lasciare spazio per crescere**.

</details>

---

<a id="l17_8"></a>
## 17.8 Spiegalo con parole tue

<a id="e-l17-01"></a>
**Spiegalo con parole tue · E-L17-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, perché nel nuovo piano le reti hanno grandezze diverse e perché il tecnico le ha assegnate dalla più grande alla più piccola. Usa un paragone con un armadio o una scatola da riempire.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che ogni rete ha la grandezza che le serve (ospiti grande, officina piccola);
- spiega che le reti grandi hanno bisogno di partire da punti «rotondi», e che mettendole per prime le piccole riempiono gli spazi rimasti;
- usa un paragone concreto.

**Esempio:** «Prima avevamo diviso in quattro parti uguali, come quattro cassetti identici: nel cassetto degli ospiti non ci stava tutto, in quello dell'officina c'era tanto vuoto. Ora ogni rete ha il cassetto della sua misura. È come riempire una valigia: prima metti le scarpe e il beauty, che sono ingombranti e vanno messi in un certo modo, e poi infili calzini e magliette negli spazi che restano. Se cominci dai calzini, alla fine le scarpe non entrano più.»

</details>

---

<a id="l17_r2"></a>
## Riepilogo

- **VLSM:** sottoreti di prefisso diverso nello stesso blocco, ciascuna grande quanto serve.
- Metodo: **prefissi dai requisiti → ordine decrescente → primo inizio libero e allineato → controllo**. Fra gli host richiesti conta anche il gateway.
- **Allineamento:** una sottorete di dimensione D comincia solo a un multiplo di D (inizio ÷ D intero).
- Errori di un piano: **non allineata**, **sovrapposta**, **troppo piccola**, **fuori dal blocco**. Si trovano scrivendo gli intervalli da rete a broadcast.
- Convenzione utile: gateway = primo host. Lascia sempre **spazio libero** per crescere.
- **Riassunto esatto:** reti contigue che riempiono per intero un blocco allineato si annunciano come un solo prefisso (quattro `/24` da `.4` a `.7` = `/22`).
- Piano dell'officina (bozza): ospiti `.0/25`, seconda sede `.128/27`, ufficio `.160/27`, magazzino `.192/28`, officina `.208/28`, gestione `.224/28`, collegamento `.240/30`, libero `.244`–`.255`.

---

<a id="l17_v"></a>
## 17.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L13, L14 e L16. Annota la sicurezza, poi controlla nel paragrafo 17.10.

<a id="v-l17-01"></a>
### V-L17-01 · scelta singola

Quale di questi è un indirizzo di rete `/29` valido?

- **A.** `192.168.1.20/29`
- **B.** `192.168.1.36/29`
- **C.** `192.168.1.48/29`
- **D.** `192.168.1.100/29`

<a id="v-l17-02"></a>
### V-L17-02 · calcolo

Da `10.0.0.0/24` assegna con il VLSM: A 60 host, B 28 host, C 12 host. Scrivi le tre sottoreti con il loro broadcast.

<a id="v-l17-03"></a>
### V-L17-03 · trova l'errore

In un piano ci sono `172.16.1.0/25` per gli utenti e `172.16.1.64/26` per i server. Dov'è il problema?

<a id="v-l17-04"></a>
### V-L17-04 · scenario

Un collega assegna prima le reti piccole: `/30` a `.0`, poi `/28` a `.16`, poi vuole un `/25`. Qual è il primo inizio possibile per il `/25`? Che cosa è stato sprecato?

<a id="v-l17-05"></a>
### V-L17-05 · scelta singola

Quale prefisso riassume esattamente `192.168.8.0/24` e `192.168.9.0/24`?

- **A.** `192.168.8.0/22`
- **B.** `192.168.8.0/23`
- **C.** `192.168.9.0/23`
- **D.** `192.168.0.0/16`

<a id="v-l17-06"></a>
### V-L17-06 · vero o falso, con motivazione

«Con il VLSM si possono assegnare a un `/24` una rete da 120 host e una da 130 host.»

<a id="v-l17-07"></a>
### V-L17-07 · risposta aperta

Perché è utile lasciare spazio libero in un piano di indirizzi, anche se oggi non serve?

<a id="v-l17-08"></a>
### V-L17-08 · ripasso L16 · calcolo

Quante sottoreti `/28` ci sono in un `/24`, e quanti host ha ciascuna?

<a id="v-l17-09"></a>
### V-L17-09 · ripasso L14 · scelta singola

Il piano della seconda sede usa `192.168.20.0/24`. Che tipo di indirizzo è?

- **A.** Pubblico
- **B.** Di documentazione
- **C.** APIPA
- **D.** Privato

<a id="v-l17-10"></a>
### V-L17-10 · ripasso L13 · trova l'errore

Nel piano dell'officina, un PC dell'ufficio viene configurato con `192.168.10.180/27` e gateway `192.168.10.129`. Che cosa non funzionerà, e perché?

---

<a id="l17_s"></a>
## 17.10 Soluzioni ragionate

<a id="s-v-l17-01"></a>
### Soluzione V-L17-01

**Risposta corretta: C.**

- **A.** 20 ÷ 8 = 2,5: non allineato.
- **B.** 36 ÷ 8 = 4,5: non allineato.
- **C.** Corretta: 48 ÷ 8 = 6.
- **D.** 100 ÷ 8 = 12,5: non allineato.

<a id="s-v-l17-02"></a>
### Soluzione V-L17-02

A `/26`, B `/27`, C `/28`, in quest'ordine:

| Rete | Sottorete | Broadcast |
| --- | --- | --- |
| A | `10.0.0.0/26` | 10.0.0.63 |
| B | `10.0.0.64/27` | 10.0.0.95 |
| C | `10.0.0.96/28` | 10.0.0.111 |

<a id="s-v-l17-03"></a>
### Soluzione V-L17-03

**Sovrapposizione.** `172.16.1.0/25` va da .0 a .127 e contiene `172.16.1.64/26` (.64–.127). La rete dei server sta tutta dentro quella degli utenti. Correzione: per esempio server a `172.16.1.128/26`.

<a id="s-v-l17-04"></a>
### Soluzione V-L17-04

Occupati: .0–.3 (`/30`) e .16–.31 (`/28`). Il `/25` deve cominciare a 0 o 128: lo 0 è occupato, quindi **`.128`**. Gli indirizzi da .4 a .15 e da .32 a .127 restano liberi ma **frammentati**: lì un blocco da 128 non ci sta più, e la metà bassa del `/24` è quasi sprecata per le reti grandi. Con l'ordine decrescente il `/25` sarebbe andato a .0 e le piccole subito dopo, a partire da .128.

<a id="s-v-l17-05"></a>
### Soluzione V-L17-05

**Risposta corretta: B.**

- **A.** `/22` copre da 8 a 11: troppo.
- **B.** Corretta: due `/24` contigui, con 8 multiplo di 2.
- **C.** 9 non è un inizio allineato per un `/23`.
- **D.** Comprende tutte le `192.168.x.0`.

<a id="s-v-l17-06"></a>
### Soluzione V-L17-06

**Falso.** 130 host richiedono un `/24` intero (2⁸ − 2 = 254, mentre un `/25` ne ha solo 126): non resta niente per l'altra rete. Il VLSM aiuta a non sprecare, ma non crea indirizzi: in un `/24` ci sono sempre 256 indirizzi in tutto.

<a id="s-v-l17-07"></a>
### Soluzione V-L17-07

Perché le reti crescono (nuovi dispositivi, nuove sedi, nuovi servizi) e **rinumerare** una rete già in funzione è lungo e rischioso: bisogna cambiare indirizzi, gateway, regole di sicurezza e documentazione. Lo spazio libero permette di allargare o aggiungere reti senza toccare le altre, e di mantenere blocchi contigui che si possono riassumere. Una buona risposta cita la crescita e il costo del rinumerare.

<a id="s-v-l17-08"></a>
### Soluzione V-L17-08

4 bit in prestito: **16 sottoreti**, ciascuna con 2⁴ − 2 = **14 host**. Rileggi [16.2 in L16](L16_subnetting_2.md#l16_2).

<a id="s-v-l17-09"></a>
### Soluzione V-L17-09

**Risposta corretta: D.**

- **A.** Tutto `192.168.0.0/16` è privato.
- **B.** I blocchi di documentazione sono `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`.
- **C.** APIPA è `169.254.0.0/16`.
- **D.** Corretta: è in uno dei blocchi della RFC 1918.

Rileggi [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

<a id="s-v-l17-10"></a>
### Soluzione V-L17-10

Il PC è nella rete dell'ufficio `192.168.10.160/27` (.160–.191). Il gateway `.129` appartiene alla rete della seconda sede (`.128/27`): per il PC è **remoto**, e a un gateway remoto non può consegnare direttamente i pacchetti. Funzioneranno i vicini dell'ufficio; le altre reti e Internet no. In certe reti un router può mascherare l'errore (*proxy ARP*, [37.6 in L37](L37_statiche_ipv4.md#l37_6)), ma il gateway va corretto lo stesso. Quello giusto, secondo la convenzione del piano, è **`192.168.10.161`**. Rileggi [13.5 in L13](L13_ipv4.md#l13_5).

---

<a id="l17_k"></a>
## 17.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L17-01 | Che cos'è il VLSM? | Sottoreti con prefissi diversi nello stesso blocco |
| K-L17-02 | In che ordine si assegnano le reti nel VLSM? | Dalla più grande alla più piccola |
| K-L17-03 | Regola dell'allineamento? | Una sottorete di dimensione D comincia a un multiplo di D |
| K-L17-04 | Quattro controlli di un piano? | Allineamento, sovrapposizioni, capienza, confini |
| K-L17-05 | Come trovi una sovrapposizione? | Scrivi gli intervalli da rete a broadcast e confrontali |
| K-L17-06 | Quando più reti hanno un riassunto esatto? | Quando insieme riempiono per intero un blocco allineato |
| K-L17-07 | Riassunto di `10.1.4.0/24`–`10.1.7.0/24`? | `10.1.4.0/22` |
| K-L17-08 | Perché lasciare spazio libero? | Per crescere senza dover rinumerare |

---

<a id="l17_f"></a>
## Fonti della lezione

- V. Fuller, T. Li, *CIDR*, RFC 4632, 2006: prefissi di lunghezza variabile e aggregazione.
- J. Mogul, J. Postel, *Internet Standard Subnetting Procedure*, RFC 950, 1985.
- Microsoft Learn, *route*: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/route_ws2008>. L'errore sulla maschera è spiegato nell'aiuto del comando, `route /?`.
- Cisco, *Understand Proxy ARP*, documento 13718, 2026: <https://www.cisco.com/c/en/us/support/docs/ip/dynamic-address-allocation-resolution/13718-5.html>.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.3.

L'agenzia viaggi, la ditta di traslochi e la palestra sono inventate.

---

[← Lezione 16 · Subnetting 2: dividere una rete](L16_subnetting_2.md) · [Indice](../README.md#indice) · [Lezione 18 · IPv6: perché e come si scrive →](L18_ipv6.md)
