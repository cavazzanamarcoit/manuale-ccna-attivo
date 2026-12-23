<a id="l18"></a>
# Lezione 18 · IPv6: perché e come si scrive

*Parte III · Indirizzi e destinazioni*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 18.4. |
| **Ti serve** | Quaderno e la tabella delle cifre esadecimali di L05. Per l'attività 18.7, il terminale. |
| **Prima di questa lezione** | [L05 Esadecimale](L05_esadecimale.md) (leggere un gruppo IPv6) e [L13 IPv4](L13_ipv4.md) (parte di rete e parte di host, prefisso). |
| **Esame CCNA v2.0** | 1.4: abbreviare ed espandere indirizzi IPv6; riconoscere i tipi (globale, unico locale, link-local, multicast, anycast). |

**Alla fine di questa lezione saprai:**

1. spiegare perché serve IPv6 e quanti indirizzi offre;
2. **abbreviare** un indirizzo IPv6 secondo le regole, e **espanderlo** alla forma completa;
3. leggere il **prefisso** e distinguere la parte di rete dall'**identificativo di interfaccia**;
4. riconoscere i tipi di indirizzo: **globale** (GUA), **unico locale** (ULA), **link-local**, **multicast**, **anycast**, più loopback e non specificato;
5. spiegare perché un'interfaccia IPv6 ha **più indirizzi** contemporaneamente, e perché in IPv6 il broadcast non esiste.

---

<a id="l18_1"></a>
## 18.1 Il problema di oggi: il provider offre IPv6

Una mattina Marta riceve una mail dal provider: «Gentile cliente, la sua linea è ora abilitata a IPv6. Non è richiesta alcuna azione». Incuriosita, apre la pagina di stato della scatoletta, come le hai insegnato, e trova:

| Voce | Valore |
| --- | --- |
| Indirizzo IPv4 WAN | 198.51.100.37 |
| Indirizzo IPv6 WAN | 2001:db8:4f2a::2 |
| Prefisso IPv6 delegato | 2001:db8:4f2a:1000::/56 |
| Indirizzo IPv6 LAN | 2001:db8:4f2a:1010::1/64 |

E sul suo PC, con `ipconfig`, oltre al solito `192.168.10.23` compaiono **tre** indirizzi IPv6 diversi.

> «Che cosa sono tutti questi due punti? Perché il PC ne ha tre? E soprattutto: devo fare qualcosa?»

Per ora no: la rete funziona come prima, e in più parla IPv6. Ma un giorno ti capiterà di dover leggere, scrivere e confrontare questi indirizzi, e senza le regole giuste sembrano geroglifici.

<a id="l18_p"></a>
### Prova a indovinare

<a id="p-l18-01"></a>
**Prova a indovinare · P-L18-01** · *previsione*

Quanti indirizzi IPv6 esistono, all'incirca?

- **A.** Il doppio di IPv4: circa 8,6 miliardi.
- **B.** 128 miliardi.
- **C.** Circa 3,4 × 10³⁸: un numero di 39 cifre.
- **D.** Infiniti.

<a id="p-l18-02"></a>
**Prova a indovinare · P-L18-02** · *previsione*

In IPv4 il broadcast serve, per esempio, ad ARP. In IPv6 com'è?

- **A.** C'è un broadcast uguale, `ffff:ffff:…`.
- **B.** Non esiste il broadcast: si usano indirizzi multicast, più mirati.
- **C.** Il broadcast c'è, ma solo fra router.
- **D.** IPv6 non ha bisogno di mandare messaggi a più destinatari.

Le risposte arriveranno nei paragrafi 18.2 e 18.5.

<a id="l18_r"></a>
### Cosa ti serve già sapere

<a id="r-l18-01"></a>
**Controllo lampo · R-L18-01**

Quanti bit ha un gruppo di un indirizzo IPv6 come `0db8`, e perché?

<details>
<summary>Riscontro</summary>

**16 bit**: 4 cifre esadecimali, ciascuna da 4 bit. Rileggi [5.8 in L05](L05_esadecimale.md#l05_8).

</details>

<a id="r-l18-02"></a>
**Controllo lampo · R-L18-02**

In `192.168.10.23/24`, che cosa indica il `/24`?

<details>
<summary>Riscontro</summary>

Che i primi **24 bit** sono la parte di rete; il resto è la parte di host. In IPv6 il prefisso funziona allo stesso modo. Rileggi [13.3 in L13](L13_ipv4.md#l13_3).

</details>

---

<a id="l18_2"></a>
## 18.2 128 bit

IPv4 ha esaurito gli indirizzi (L14). Il NAT ha comprato tempo, ma con costi: complica le applicazioni che devono essere raggiunte dall'esterno, nasconde chi sta parlando, richiede apparati che ricordano ogni connessione. La soluzione definitiva, standardizzata già alla fine degli anni '90, è **IPv6**: indirizzi da **128 bit** invece di 32.

Ecco la risposta a **P-L18-01**: è la **C**. 2¹²⁸ ≈ **3,4 × 10³⁸**: 340 miliardi di miliardi di miliardi di miliardi. Non il doppio (**A**: quello sarebbe un bit in più, non 96), non 128 miliardi (**B**: il 128 sono i bit), e non infiniti (**D**), anche se in pratica non finiranno. Per dare un'idea: una sola rete `/64`, quella che vedrai dentro l'ufficio di Marta, contiene 2⁶⁴ indirizzi, cioè circa quattro miliardi di volte **tutto** Internet IPv4.

Con tanti indirizzi cambia il modo di pensare:

- **niente NAT** per mancanza di indirizzi: ogni dispositivo può avere un indirizzo globale (la protezione la fa il firewall, Parte VIII);
- **niente risparmio** dentro le reti: ogni rete locale è un `/64`, anche se ci sono tre dispositivi;
- **più indirizzi per interfaccia**, ciascuno con un compito.

IPv4 e IPv6 convivono: molte reti oggi usano **entrambi** insieme (*dual stack*), ed è il caso dell'officina dopo la mail del provider.

---

<a id="l18_3"></a>
## 18.3 Scrivere e abbreviare

Un indirizzo IPv6 completo è fatto di **8 gruppi** di **4 cifre esadecimali**, separati dai due punti (L05):

`2001:0db8:0000:0000:0000:ff00:0042:8329`

Scritti così sono lunghi e pieni di zeri. Due regole permettono di abbreviarli.

**Regola 1. Gli zeri iniziali di ogni gruppo si possono togliere.** `0db8` → `db8`; `0042` → `42`; `0000` → `0`. Solo quelli **iniziali**: `ff00` resta `ff00`, perché gli zeri finali hanno un valore.

`2001:db8:0:0:0:ff00:42:8329`

**Regola 2. Una sola sequenza di gruppi tutti a zero si sostituisce con `::`.** I tre `0` consecutivi diventano `::`:

`2001:db8::ff00:42:8329`

Il `::` si può usare **una volta sola**: se ce ne fossero due, non si saprebbe quanti gruppi a zero mettere in ciascuno.

Per avere una forma unica (utile per confrontare e cercare), le linee guida della RFC 5952 aggiungono tre precisazioni:

- se ci sono più sequenze di zeri, si abbrevia **la più lunga**; a parità di lunghezza, **la prima**;
- un **singolo** gruppo a zero non si sostituisce con `::`, si scrive `0`;
- le lettere si scrivono **minuscole**.

<a id="t-l18-01"></a>
**Tabella 18.1 · T-L18-01** · esempi di abbreviazione

| Forma completa | Forma abbreviata | Che cosa è successo |
| --- | --- | --- |
| `2001:0db8:0000:0010:0000:0000:0000:0001` | `2001:db8:0:10::1` | il primo `0000` è da solo, resta `0`; i tre finali diventano `::` |
| `2001:0db8:0000:0000:0001:0000:0000:0001` | `2001:db8::1:0:0:1` | due sequenze di due zeri: si abbrevia la prima |
| `2001:0db8:1234:0000:abcd:0000:0000:0000` | `2001:db8:1234:0:abcd::` | il `::` può stare anche in fondo |
| `0000:0000:0000:0000:0000:0000:0000:0001` | `::1` | il loopback |
| `fe80:0000:0000:0000:1c2b:9a4f:6d3e:21a7` | `fe80::1c2b:9a4f:6d3e:21a7` | il link-local di L02 |

<a id="q-l18-01"></a>
**Ferma e prova · Q-L18-01** · *scelta singola*

Qual è la forma abbreviata corretta di `2001:0db8:0a00:0000:0000:0000:0000:00c1`?

- **A.** `2001:db8:a::c1`
- **B.** `2001:db8:a00::c1`
- **C.** `2001:db8:a00:0:0:0:0:c1`
- **D.** `2001:db8:a00::c1::`

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** `0a00` → `a00`, non `a`: si tolgono solo gli zeri **iniziali**.
- **B.** Giusto.
- **C.** È corretta come scrittura, ma non abbreviata del tutto: la sequenza di zeri va sostituita con `::`.
- **D.** Due `::` non sono mai ammessi.

</details>

### Espandere

Per tornare alla forma completa si fa il contrario:

1. si contano i gruppi scritti;
2. il `::` vale tanti gruppi `0000` quanti ne mancano per arrivare a **8**;
3. si completano a 4 cifre i gruppi più corti, aggiungendo zeri **a sinistra**.

<a id="es-l18-01"></a>
**Esempio svolto · ES-L18-01** · espandere `fd12:3456:789a:1::25`

1. Gruppi scritti: `fd12`, `3456`, `789a`, `1`, `25` → **5**.
2. Il `::` vale 8 − 5 = **3** gruppi: `0000:0000:0000`.
3. Completamento: `1` → `0001`; `25` → `0025`.

Risultato: **`fd12:3456:789a:0001:0000:0000:0000:0025`**.

**Il ragionamento in breve:** conta i gruppi, il `::` riempie fino a otto, gli zeri si aggiungono a sinistra.

<a id="cg-l18-01"></a>
**Caso guidato · CG-L18-01** · avanti e indietro

Completa.

| Forma abbreviata | Gruppi scritti | Il `::` vale | Forma completa |
| --- | --- | --- | --- |
| `2001:db8:c::d` | **____** | **____** gruppi | **________________** |
| `2001:db8:0:a::5` | **____** | **____** gruppi | **________________** |
| **________** | | | `2001:0db8:aaaa:0001:0000:0000:0000:0100` |

<details>
<summary>Riscontro</summary>

| Forma abbreviata | Gruppi scritti | Il `::` vale | Forma completa |
| --- | --- | --- | --- |
| `2001:db8:c::d` | **4** | **4** gruppi | `2001:0db8:000c:0000:0000:0000:0000:000d` |
| `2001:db8:0:a::5` | **5** | **3** gruppi | `2001:0db8:0000:000a:0000:0000:0000:0005` |
| **`2001:db8:aaaa:1::100`** | | | `2001:0db8:aaaa:0001:0000:0000:0000:0100` |

Nell'ultima: `0100` diventa `100`, non `1`: gli zeri finali restano.

</details>

---

<a id="l18_4"></a>
## 18.4 Prefisso e identificativo di interfaccia

Come in IPv4, un indirizzo IPv6 ha una parte di **rete** e una parte che indica il **dispositivo**. In IPv6 non si scrive la maschera: si usa **sempre** il prefisso con la barra.

Nelle reti locali la regola è quasi sempre la stessa: **`/64`**. I primi **64 bit** (i primi 4 gruppi) sono il **prefisso** della rete; gli ultimi **64 bit** (gli ultimi 4 gruppi) sono l'**identificativo di interfaccia** (*interface ID*), l'equivalente della parte di host.

<a id="f-l18-01"></a>
**Figura 18.1**

![L'indirizzo 2001:db8:4f2a:1010::1 con prefisso /64: i primi quattro gruppi formano il prefisso di rete, gli ultimi quattro l'identificativo dell'interfaccia.](../figure/L18/F-L18-01.svg)

In una rete locale IPv6, i primi 64 bit dicono la rete, gli ultimi 64 dicono l'interfaccia.

Per trovare il prefisso di un indirizzo `/64` basta tenere i primi 4 gruppi e azzerare il resto:

`2001:db8:4f2a:1010:a8b3:ff:fe12:3456/64` → prefisso **`2001:db8:4f2a:1010::/64`**

Nell'ufficio di Marta, il prefisso è `2001:db8:4f2a:1010::/64` e la scatoletta ha preso per sé l'identificativo `::1`. Da dove vengono i numeri `4f2a` e `1010`, e come i PC si scelgono il loro identificativo, lo vedrai in L19.

> **Errore tipico · Contare il prefisso in cifre invece che in bit.** `/64` sono 64 **bit**, cioè **16 cifre** esadecimali, cioè **4 gruppi**. Un `/48` sono 3 gruppi; un `/56` sono 3 gruppi e mezzo (le prime 2 cifre del quarto gruppo).

<a id="q-l18-02"></a>
**Ferma e prova · Q-L18-02** · *calcolo*

Qual è il prefisso `/64` dell'indirizzo `2001:db8:0:a::5`?

<details>
<summary>Riscontro</summary>

**`2001:db8:0:a::/64`**. Espandendo, i primi quattro gruppi sono `2001:0db8:0000:000a`; si azzerano gli altri e si riabbrevia. Se hai scritto `2001:db8::a/64`, hai spostato il `a` nell'ultimo gruppo: tutt'altra rete (anzi, nemmeno un prefisso valido).

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, abbrevia a voce `2001:0db8:0000:0000:0000:ff00:0042:8329` (il tuo vecchio esempio di L05).

---

<a id="l18_5"></a>
## 18.5 I tipi di indirizzo

In IPv6 il **tipo** di un indirizzo si riconosce dalle prime cifre. È la cosa da guardare per prima quando ne leggi uno.

<a id="t-l18-02"></a>
**Tabella 18.2 · T-L18-02** · i tipi di indirizzo IPv6

| Tipo | Prefisso | Come comincia | A che cosa serve | L'equivalente IPv4 |
| --- | --- | --- | --- | --- |
| **Globale unicast** (GUA) | `2000::/3` | `2` o `3` | raggiungibile da tutta Internet | indirizzo pubblico |
| **Unico locale** (ULA) | `fc00::/7` | in pratica `fd` | solo dentro un'organizzazione, non circola su Internet | indirizzo privato (circa) |
| **Link-local** | `fe80::/10` | `fe80` | solo sul collegamento locale; **ogni** interfaccia IPv6 ne ha uno, creato da sola | `169.254` (ma qui è sempre presente e usato) |
| **Multicast** | `ff00::/8` | `ff` | un gruppo di destinatari | multicast `224.0.0.0/4`, e sostituisce il broadcast |
| **Loopback** | `::1/128` | — | «me stesso» | `127.0.0.1` |
| **Non specificato** | `::/128` | — | «nessun indirizzo», usato come origine prima di averne uno | `0.0.0.0` |
| **Documentazione** | `2001:db8::/32` | `2001:db8` | esempi e libri, come questo | `192.0.2.0/24` e compagni |

**Il link-local merita una parola.** Ogni interfaccia IPv6 se lo crea da sola all'accensione, senza nessun server: per questo hai visto `fe80::…` in L02 anche se nessuno l'aveva configurato. Non attraversa mai un router, ma è usatissimo: i dispositivi lo usano per parlare con i vicini e con il router, e i router lo usano fra loro (Parte V). In IPv4 un `169.254` è un segnale di guasto; in IPv6 un `fe80` è **normale**.

**Il multicast al posto del broadcast.** Ecco la risposta a **P-L18-02**: è la **B**. In IPv6 il broadcast **non esiste**. Al suo posto ci sono gruppi multicast mirati: un messaggio per «tutti i dispositivi del collegamento» va a `ff02::1`, uno per «tutti i router» a `ff02::2`. Chi non è interessato non deve nemmeno aprirlo. Non c'è un `ffff:…` (**A**), non c'è nemmeno fra router (**C**), e i messaggi a più destinatari servono eccome (**D**), per esempio per trovare i vicini (L21).

**Anycast.** Un indirizzo **anycast** è un indirizzo unicast assegnato a **più** dispositivi, di solito in luoghi diversi: il pacchetto arriva a **quello più vicino**. Non ha un prefisso speciale, si riconosce solo dalla configurazione. Si usa, per esempio, per i grandi server DNS sparsi nel mondo.

<a id="f-l18-02"></a>
**Figura 18.2**

![Mappa dello spazio IPv6: gli indirizzi globali cominciano per 2 o 3, gli unici locali per fd, i link-local per fe80, i multicast per ff; il loopback è ::1 e il non specificato è ::.](../figure/L18/F-L18-02.svg)

Le prime cifre di un indirizzo IPv6 dicono il suo tipo: 2 o 3 globale, fd unico locale, fe80 link-local, ff multicast.

<a id="q-l18-03"></a>
**Ferma e prova · Q-L18-03** · *abbinamento*

Abbina l'indirizzo al tipo.

| Indirizzo | Tipo |
| --- | --- |
| 1. `fe80::a8b3:ff:fe12:3456` | a. Multicast |
| 2. `2001:db8:4f2a:1010::1` | b. Unico locale |
| 3. `ff02::2` | c. Link-local |
| 4. `fd00:ab:cd::7` | d. Globale (di documentazione) |

<details>
<summary>Riscontro</summary>

**1–c, 2–d, 3–a, 4–b.** Il secondo comincia per `2`, come molti globali (ma non tutti): qui è del blocco riservato agli esempi, `2001:db8::/32`. In una rete vera al suo posto ci sarebbe il prefisso assegnato dal provider.

</details>

---

<a id="l18_6"></a>
## 18.6 Perché il PC di Marta ha tre indirizzi

Ora possiamo leggere quello che `ipconfig` mostrava sul PC di Marta:

| Indirizzo | Tipo | Da dove viene |
| --- | --- | --- |
| `2001:db8:4f2a:1010:91c4:7e2:3b5a:c08d` | globale | costruito dal PC con il prefisso annunciato dalla scatoletta (L19) |
| `2001:db8:4f2a:1010:5d1e:a02f:9c33:417b` | globale **temporaneo** | come il precedente, ma con un identificativo casuale che viene rinnovato nel tempo (lo standard propone ogni giorno), per la privacy (come il MAC casuale di L05) |
| `fe80::91c4:7e2:3b5a:c08d%12` | link-local | creato dal PC da solo; il `%12` è il numero della scheda: tutte le schede hanno indirizzi che cominciano per `fe80::`, e il numero dice a Windows quale usare |

Tre indirizzi, tre mestieri: il link-local per i vicini, il globale stabile per essere raggiungibile, il temporaneo per uscire su Internet senza farsi riconoscere sempre con lo stesso identificativo. È normale, ed è il funzionamento previsto.

<a id="es-l18-02"></a>
**Esempio svolto · ES-L18-02** · leggere un indirizzo sconosciuto

Nel registro di un apparato compare `fd3c:91b7:20e4::53`. Che cosa ne sappiamo?

1. **Tipo:** comincia per `fd` → **unico locale**. Non viene da Internet: è un indirizzo interno di qualche organizzazione.
2. **Espansione:** gruppi scritti 4 (`fd3c`, `91b7`, `20e4`, `53`), quindi `::` = 4 gruppi: `fd3c:91b7:20e4:0000:0000:0000:0000:0053`.
3. **Prefisso `/64`:** `fd3c:91b7:20e4::/64` (il quarto gruppo è 0).
4. **Identificativo:** `::53`, scelto a mano: un numero così piccolo indica quasi sempre un indirizzo configurato da una persona, spesso un server.

**Il ragionamento in breve:** tipo dalle prime cifre → espansione per vedere i gruppi → prefisso e identificativo.

<a id="ct-l18-01"></a>
**Caso tuo · CT-L18-01** · quattro indirizzi in un registro

Per ciascuno: tipo, forma completa e, se è unicast, prefisso `/64`.

1. `2001:db8:4f2a:1010::1`
2. `ff02::1`
3. `fe80::1`
4. `2001:db8::1:0:0:1`

<details>
<summary>Soluzione</summary>

1. **Globale** (documentazione). `2001:0db8:4f2a:1010:0000:0000:0000:0001`. Prefisso `2001:db8:4f2a:1010::/64`. È la scatoletta, nell'ufficio di Marta.
2. **Multicast**, «tutti i nodi del collegamento». `ff02:0000:0000:0000:0000:0000:0000:0001`. Non ha senso parlare di prefisso `/64` per un multicast.
3. **Link-local**. `fe80:0000:0000:0000:0000:0000:0000:0001`. Prefisso `fe80::/64`. Un identificativo così corto è quasi certamente scelto a mano: per esempio, chi configura un router può scegliere `fe80::1` perché è facile da ricordare.
4. **Globale** (documentazione). `2001:0db8:0000:0000:0001:0000:0000:0001`: il `::` sta al posto della prima delle due sequenze di zeri. Prefisso `2001:db8::/64`.

</details>

---

<a id="l18_7"></a>
## 18.7 Gli indirizzi IPv6 del tuo computer

<a id="a-l18-01"></a>
**Attività · A-L18-01** · contare e classificare

Trova gli indirizzi IPv6 del tuo computer. Sono comandi che **osservano** soltanto.

| Sistema | Comando |
| --- | --- |
| Windows | `ipconfig` |
| macOS | `ifconfig en0 \| grep inet6` (o la tua scheda) |
| Linux | `ip -6 addr` |

1. Quanti indirizzi IPv6 ha la scheda in uso?
2. Per ognuno, scrivi il tipo e, se è unicast, il prefisso `/64`.
3. Prova `ping ::1` (su macOS `ping6 ::1`; su Linux `ping -6 ::1`, o `ping6 ::1` nelle versioni più vecchie).

<details>
<summary>Che cosa aspettarsi</summary>

Sempre almeno un **link-local** `fe80::…`. Se il tuo provider e il tuo modem-router usano IPv6, anche uno o più **globali** che cominciano per `2` (spesso uno stabile e uno o più temporanei, con lo stesso prefisso `/64`). Su Linux il link-local ha accanto `scope link`, i globali `scope global`. Il ping a `::1` risponde subito: è il loopback.

Se vedi solo il `fe80`, la tua linea non usa IPv6, o il modem-router non lo distribuisce in casa: è comune, e non è un guasto.

</details>

---

<a id="l18_8"></a>
## 18.8 Spiegalo con parole tue

<a id="e-l18-01"></a>
**Spiegalo con parole tue · E-L18-01** · *risposta aperta*

Rispondi a Marta in 5–7 righe: «Perché il mio PC ha tre indirizzi IPv6, e devo preoccuparmi?». Usa le parole link-local, globale e temporaneo.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che in IPv6 ogni interfaccia ha normalmente più indirizzi con compiti diversi;
- descrive il **link-local** (solo per i vicini, sempre presente), il **globale** (raggiungibile da Internet) e il **temporaneo** (per la privacy);
- rassicura: è il funzionamento previsto, non c'è niente da fare.

**Esempio:** «Con IPv6 ogni PC ha più indirizzi, ciascuno per un compito. Quello che comincia con fe80 è il link-local: il PC se lo crea da solo e serve per parlare con i vicini e con la scatoletta. Poi ci sono due indirizzi globali, costruiti con il prefisso che il provider ha dato all'officina: uno fisso, per essere trovato, e uno temporaneo che cambia spesso, così i siti che visiti non ti riconoscono sempre dallo stesso numero. È tutto normale: non devi toccare nulla.»

</details>

---

<a id="l18_r2"></a>
## Riepilogo

- **IPv6:** indirizzi da **128 bit**, 2¹²⁸ ≈ 3,4 × 10³⁸. Convive con IPv4 (**dual stack**).
- Si scrive in **8 gruppi** di 4 cifre esadecimali separati da `:`.
- **Abbreviare:** togli gli zeri **iniziali** di ogni gruppo; sostituisci **una** sequenza di gruppi a zero con `::` (la più lunga, a parità la prima; mai per un gruppo solo); minuscole.
- **Espandere:** il `::` vale tanti gruppi `0000` quanti mancano per arrivare a 8; completa ogni gruppo a 4 cifre con zeri a sinistra.
- Nelle reti locali: **`/64`** = 64 bit di prefisso + 64 bit di **identificativo di interfaccia**.
- Tipi: **globale** `2000::/3` (2 o 3), **unico locale** `fc00::/7` (`fd`), **link-local** `fe80::/10` (sempre presente), **multicast** `ff00::/8`, **loopback** `::1`, **non specificato** `::`, **documentazione** `2001:db8::/32`. **Anycast:** un unicast assegnato a più dispositivi.
- In IPv6 **non esiste il broadcast**: si usa il multicast (`ff02::1` tutti i nodi, `ff02::2` tutti i router).

---

<a id="l18_v"></a>
## 18.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L05, L13 e L14. Annota la sicurezza, poi controlla nel paragrafo 18.10.

<a id="v-l18-01"></a>
### V-L18-01 · calcolo

Abbrevia `2001:0db8:0000:0000:0000:0000:0000:0001` e `2001:0db8:0001:0000:0000:0000:0000:0000`.

<a id="v-l18-02"></a>
### V-L18-02 · calcolo

Espandi `2001:db8:c::d`. Quanti gruppi vale il `::`?

<a id="v-l18-03"></a>
### V-L18-03 · trova l'errore

Uno studente abbrevia `2001:0db8:0000:00a0:0000:0000:0000:0001` così: `2001:db8::a::1`. Trova i due errori e scrivi la forma corretta.

<a id="v-l18-04"></a>
### V-L18-04 · scelta singola

Quale indirizzo ha **ogni** interfaccia IPv6 attiva, anche senza alcun server o router nella rete?

- **A.** Un globale `2000::/3`
- **B.** Un unico locale `fd00::/8`
- **C.** Un link-local `fe80::/10`
- **D.** Il multicast `ff02::2`

<a id="v-l18-05"></a>
### V-L18-05 · vero o falso, con motivazione

«In IPv6, per mandare un messaggio a tutti i dispositivi della rete locale si usa l'indirizzo `ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff`.»

<a id="v-l18-06"></a>
### V-L18-06 · scelta multipla (più risposte giuste)

Quali indirizzi sono **globali unicast**? Seleziona tutte le risposte corrette. (Conta il tipo di indirizzo, non se è davvero usato su Internet.)

- **A.** `2a00:1450:4002:80a::200e`
- **B.** `fe80::1`
- **C.** `2600:3c00::1`
- **D.** `fd12::1`
- **E.** `2001:db8:4f2a:1010::1`

<a id="v-l18-07"></a>
### V-L18-07 · risposta aperta

Perché la regola dice che il `::` si può usare una volta sola?

<a id="v-l18-08"></a>
### V-L18-08 · ripasso L14 · abbinamento

Abbina ogni indirizzo IPv4 al suo «equivalente» IPv6.

| IPv4 | IPv6 |
| --- | --- |
| 1. `127.0.0.1` | a. `2001:db8::/32` |
| 2. `0.0.0.0` | b. `::1` |
| 3. `192.0.2.0/24` | c. `::` |

<a id="v-l18-09"></a>
### V-L18-09 · ripasso L13 · calcolo

Un indirizzo IPv4 ha 32 bit, di cui 24 di rete con `/24`. Un IPv6 `/64` quanti bit ha di identificativo di interfaccia? Quante volte più lungo è l'intero indirizzo IPv6 rispetto all'IPv4?

<a id="v-l18-10"></a>
### V-L18-10 · ripasso L05 · calcolo

Converti in binario il gruppo `fe80`, e dì quante cifre esadecimali corrispondono ai primi 10 bit del prefisso `fe80::/10`.

---

<a id="l18_s"></a>
## 18.10 Soluzioni ragionate

<a id="s-v-l18-01"></a>
### Soluzione V-L18-01

**`2001:db8::1`** e **`2001:db8:1::`**. Nel secondo il `::` sta in fondo e vale cinque gruppi.

<a id="s-v-l18-02"></a>
### Soluzione V-L18-02

`2001:0db8:000c:0000:0000:0000:0000:000d`: gruppi scritti 4, il `::` vale **4** gruppi.

<a id="s-v-l18-03"></a>
### Soluzione V-L18-03

Errori: **due `::`** (vietato: non si saprebbe quanti zeri mettere in ciascuno) e **`00a0` scritto come `a`** (lo zero finale ha valore: `00a0` → `a0`). Forma corretta: **`2001:db8:0:a0::1`**. Il gruppo singolo a zero resta `0`; il `::` va sulla sequenza più lunga, i tre gruppi a zero prima dell'`1`.

<a id="s-v-l18-04"></a>
### Soluzione V-L18-04

**Risposta corretta: C.**

- **A.** Il globale non nasce da solo: va scritto a mano oppure ottenuto dalla rete, con l'annuncio del router o con DHCPv6 (L19).
- **B.** Anche l'unico locale va configurato o annunciato.
- **C.** Corretta: il link-local se lo crea ogni interfaccia da sola.
- **D.** È un gruppo multicast a cui si iscrivono i router, non un indirizzo di ogni interfaccia.

<a id="s-v-l18-05"></a>
### Soluzione V-L18-05

**Falso.** In IPv6 il broadcast non esiste. Per «tutti i dispositivi del collegamento» si usa il multicast **`ff02::1`**.

<a id="s-v-l18-06"></a>
### Soluzione V-L18-06

**Risposte corrette: A, C, E.**

- **A.** Corretta: comincia per `2`.
- **B.** Link-local.
- **C.** Corretta: comincia per `2`, dentro `2000::/3`.
- **D.** Unico locale.
- **E.** Corretta: ha la forma di un globale unicast, dentro `2000::/3`. È del blocco riservato alla documentazione, quindi su Internet non viene instradato.

<a id="s-v-l18-07"></a>
### Soluzione V-L18-07

Perché il `::` sta per «tanti gruppi a zero quanti ne mancano per arrivare a 8». Con un solo `::` il conto è univoco; con due, i gruppi mancanti si potrebbero dividere fra i due in più modi, e l'indirizzo sarebbe ambiguo. Una buona risposta cita l'ambiguità.

<a id="s-v-l18-08"></a>
### Soluzione V-L18-08

**1–b, 2–c, 3–a.** Rileggi [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

<a id="s-v-l18-09"></a>
### Soluzione V-L18-09

**64 bit** di identificativo di interfaccia (128 − 64). L'indirizzo IPv6 è **4 volte** più lungo (128 ÷ 32). Rileggi [13.3 in L13](L13_ipv4.md#l13_3).

<a id="s-v-l18-10"></a>
### Soluzione V-L18-10

`fe80` = `1111` `1110` `1000` `0000`. I primi 10 bit sono `1111111010`: le prime **due** cifre (`fe`, 8 bit) più 2 bit della terza. Per questo `fe80::/10` comprende anche `fe9…`, `fea…` e `feb…`, ma in pratica si vede quasi solo `fe80`. Rileggi [5.5 in L05](L05_esadecimale.md#l05_5).

---

<a id="l18_k"></a>
## 18.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L18-01 | Quanti bit ha un indirizzo IPv6, e come si scrive? | 128 bit; 8 gruppi di 4 cifre esadecimali separati da `:` |
| K-L18-02 | Le due regole di abbreviazione? | Togliere gli zeri iniziali di ogni gruppo; una sola sequenza di gruppi a zero → `::` |
| K-L18-03 | Più sequenze di zeri: quale si abbrevia? | La più lunga; a parità, la prima. Mai un gruppo solo |
| K-L18-04 | Come si espande il `::`? | Tanti `0000` quanti mancano per arrivare a 8 gruppi |
| K-L18-05 | Struttura di un indirizzo in una rete locale? | `/64`: 64 bit di prefisso + 64 di identificativo di interfaccia |
| K-L18-06 | Prefissi di globale, unico locale, link-local, multicast? | `2000::/3`, `fc00::/7` (`fd`), `fe80::/10`, `ff00::/8` |
| K-L18-07 | Loopback e non specificato in IPv6? | `::1` e `::` |
| K-L18-08 | Che cosa sostituisce il broadcast in IPv6? | Il multicast (`ff02::1` tutti i nodi) |
| K-L18-09 | Che cos'è un indirizzo anycast? | Un unicast assegnato a più dispositivi; risponde il più vicino |

---

<a id="l18_f"></a>
## Fonti della lezione

- S. Deering, R. Hinden, *Internet Protocol, Version 6 (IPv6) Specification*, RFC 8200, 2017.
- R. Hinden, S. Deering, *IP Version 6 Addressing Architecture*, RFC 4291, 2006: formato, tipi, anycast.
- S. Kawamura, M. Kawashima, *A Recommendation for IPv6 Address Text Representation*, RFC 5952, 2010: la forma abbreviata canonica.
- R. Hinden, B. Haberman, *Unique Local IPv6 Unicast Addresses*, RFC 4193, 2005.
- F. Gont e altri, *Temporary Address Extensions for Stateless Address Autoconfiguration in IPv6*, RFC 8981, 2021 (indirizzi temporanei).
- RFC 3849 (`2001:db8::/32`).
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.4.

Gli indirizzi della scatoletta e del PC di Marta usano il blocco di documentazione: un provider vero assegna un prefisso proprio.

---

[← Lezione 17 · Subnetting 3: VLSM e piano di indirizzi](L17_subnetting_3.md) · [Indice](../README.md#indice) · [Lezione 19 · IPv6: prefissi e assegnazione →](L19_ipv6_prefissi.md)
