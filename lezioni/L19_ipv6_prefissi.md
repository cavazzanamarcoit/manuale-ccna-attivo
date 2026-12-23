<a id="l19"></a>
# Lezione 19 · IPv6: prefissi e assegnazione

*Parte III · Indirizzi e destinazioni*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 19.4. |
| **Ti serve** | Quaderno, la tabella delle cifre esadecimali di L05, il riepilogo del bit U/L di L11. Per l'attività 19.7, il terminale. |
| **Prima di questa lezione** | [L18 IPv6: perché e come si scrive](L18_ipv6.md): abbreviare, `/64`, tipi di indirizzo. |
| **Esame CCNA v2.0** | 1.4: dimensionare prefissi, EUI-64 modificato, SLAAC e DHCPv6. |

**Alla fine di questa lezione saprai:**

1. dire quante reti `/64` ci sono in un `/48`, in un `/56` e in un `/60`, e progettare le reti di una sede;
2. costruire un identificativo di interfaccia con l'**EUI-64 modificato** partendo da un MAC;
3. spiegare come un dispositivo si dà da solo un indirizzo globale con **SLAAC**;
4. distinguere **SLAAC**, **DHCPv6 senza stato** e **DHCPv6 con stato**, e dire quale usa una rete guardando i suoi annunci;
5. spiegare perché le reti locali IPv6 sono sempre `/64`.

---

<a id="l19_1"></a>
## 19.1 Il problema di oggi: i /64 dell'officina

Il piano di indirizzi IPv4 di L17 è pronto: ospiti, seconda sede, ufficio, magazzino, officina, gestione. Ora che il provider dà anche IPv6, il tecnico vuole il piano gemello. Nella pagina della scatoletta c'è scritto:

| Voce | Valore |
| --- | --- |
| Prefisso IPv6 delegato | 2001:db8:4f2a:1000::/56 |
| Indirizzo IPv6 LAN | 2001:db8:4f2a:1010::1/64 |

> «In IPv4 abbiamo fatto i salti mortali per far stare tutto in 256 indirizzi. Qui quante reti ci entrano? E perché la scatoletta ha scelto proprio `1010`?»

Due domande che portano dritte al modo di pensare IPv6: **le reti si contano a `/64`**, e non si risparmia mai dentro una rete.

<a id="l19_p"></a>
### Prova a indovinare

<a id="p-l19-01"></a>
**Prova a indovinare · P-L19-01** · *previsione*

Quante reti `/64` ci sono nel prefisso `/56` dell'officina?

- **A.** 8
- **B.** 56
- **C.** 256
- **D.** 2⁶⁴

<a id="p-l19-02"></a>
**Prova a indovinare · P-L19-02** · *previsione*

Il PC di Marta si è dato da solo un indirizzo globale IPv6, senza alcun server DHCP. Come ha saputo il prefisso?

- **A.** Se l'è inventato a caso.
- **B.** Gliel'ha annunciato il router (la scatoletta) con un messaggio periodico.
- **C.** L'ha letto dal proprio MAC.
- **D.** Gliel'ha dato il provider direttamente, via Internet.

Le risposte arriveranno nei paragrafi 19.2 e 19.4.

<a id="l19_r"></a>
### Cosa ti serve già sapere

<a id="r-l19-01"></a>
**Controllo lampo · R-L19-01**

In una rete locale IPv6, quanti bit ha il prefisso e quanti l'identificativo di interfaccia?

<details>
<summary>Riscontro</summary>

**64 e 64.** Rileggi [18.4 in L18](L18_ipv6.md#l18_4).

</details>

<a id="r-l19-02"></a>
**Controllo lampo · R-L19-02**

Nel primo byte di un MAC, quale bit dice se l'indirizzo è universale o locale, e quanto «pesa»?

<details>
<summary>Riscontro</summary>

Il bit **U/L**, quello da **2** (il penultimo a destra). 0 = universale, 1 = locale. Oggi lo userai di nuovo. Rileggi [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

</details>

---

<a id="l19_2"></a>
## 19.2 Contare le reti: /48, /56, /64

In IPv4 dividevamo un blocco in sottoreti prendendo bit in prestito. In IPv6 è uguale, con una differenza di misura: **la rete locale ha sempre 64 bit di prefisso**, e i bit fra il prefisso ricevuto e il 64 servono a numerare le reti.

| Prefisso ricevuto | Bit per numerare le reti | Reti `/64` disponibili | Chi lo riceve di solito |
| --- | --- | --- | --- |
| `/48` | 64 − 48 = 16 | 2¹⁶ = **65.536** | un'azienda, una sede importante |
| `/56` | 64 − 56 = 8 | 2⁸ = **256** | una casa o un piccolo ufficio |
| `/60` | 64 − 60 = 4 | 2⁴ = **16** | una casa, se il provider assegna meno di un `/56` |
| `/64` | 0 | **1** | un solo collegamento |

Ecco la risposta a **P-L19-01**: è la **C**, **256**. Il `/56` lascia 8 bit, fino al 64 compreso,: 2⁸ = 256 reti. Non 8 (**A**: quello è il numero di bit), non 56 (**B**), non 2⁶⁴ (**D**: quelli sono gli indirizzi **dentro** ciascuna rete).

**Dove stanno quegli 8 bit?** Un `/56` sono 3 gruppi e mezzo: i primi 3 gruppi e le prime **2 cifre** del quarto. Le ultime **2 cifre** del quarto gruppo numerano le reti. Nel prefisso dell'officina, `2001:db8:4f2a:1000::/56`, il quarto gruppo comincia con `10`, e le reti vanno da `1000` a `10ff`.

Per questo la scatoletta ha usato `1010`: è una delle 256 reti, scelta dal suo software. Il tecnico può decidere il resto.

<a id="es-l19-01"></a>
**Esempio svolto · ES-L19-01** · il piano IPv6 dell'officina

Una buona abitudine: numerare le reti in modo che si **leggano**. Il tecnico usa la terza cifra del quarto gruppo come «numero della rete», nell'ordine del primo piano IPv4, quello di L16 (ufficio, officina, magazzino, ospiti), con la gestione in fondo:

<a id="t-l19-01"></a>
**Tabella 19.1 · T-L19-01** · il piano IPv6 dell'officina (bozza)

| Rete | Prefisso IPv6 | Router (gateway) | Nel piano IPv4 (L17) |
| --- | --- | --- | --- |
| Ufficio | `2001:db8:4f2a:1010::/64` | `2001:db8:4f2a:1010::1` | `192.168.10.160/27` |
| Officina | `2001:db8:4f2a:1020::/64` | `2001:db8:4f2a:1020::1` | `192.168.10.208/28` |
| Magazzino | `2001:db8:4f2a:1030::/64` | `2001:db8:4f2a:1030::1` | `192.168.10.192/28` |
| Ospiti | `2001:db8:4f2a:1040::/64` | `2001:db8:4f2a:1040::1` | `192.168.10.0/25` |
| Gestione | `2001:db8:4f2a:1050::/64` | `2001:db8:4f2a:1050::1` | `192.168.10.224/28` |

Niente calcoli di capienza: ogni `/64` contiene 2⁶⁴ indirizzi, per ospiti o per tre stampanti è lo stesso. Restano libere 251 reti su 256. E la seconda sede? Riceverà dal suo provider un prefisso suo, oppure l'officina le dedicherà una parte del proprio: il piano lo deciderà nella Parte V.

**Il ragionamento in breve:** prefisso ricevuto → bit fino a 64 → quante reti; numera le reti in modo leggibile; ogni rete locale è un `/64`, e il gateway prende `::1` per convenzione.

<a id="q-l19-01"></a>
**Ferma e prova · Q-L19-01** · *calcolo*

Un'azienda riceve `2001:db8:ab00::/48`.

1. Quante reti `/64` può creare?
2. Quale gruppo dell'indirizzo numera le reti?
3. Scrivi la prima e l'ultima rete `/64`.

<details>
<summary>Riscontro</summary>

1. 64 − 48 = 16 bit → **65.536** reti.
2. Il **quarto** gruppo, per intero (16 bit = 4 cifre).
3. Prima **`2001:db8:ab00:0::/64`**, cioè `2001:db8:ab00::/64`; ultima **`2001:db8:ab00:ffff::/64`**.

</details>

---

<a id="l19_3"></a>
## 19.3 L'identificativo di interfaccia: EUI-64 modificato

Il prefisso lo dà la rete. E gli altri 64 bit? Un dispositivo può sceglierli in tre modi:

1. **a mano**, come `::1` per il router;
2. **derivandoli dal proprio MAC**, con il metodo **EUI-64 modificato**;
3. **a caso**, per la privacy (il temporaneo di L18) o con un metodo che dà un numero casuale ma stabile per ogni rete.

Oggi i computer e i telefoni usano quasi sempre il terzo modo. Ma l'**EUI-64** è usato dagli apparati Cisco (per esempio per costruire il link-local delle interfacce dei router) ed è un classico dell'esame. Funziona in tre passi.

<a id="es-l19-02"></a>
**Esempio svolto · ES-L19-02** · l'EUI-64 della stampante

MAC della stampante dell'officina: `a4:5e:60:0b:3c:9f` (L05).

**Passo 1. Dividi il MAC a metà** (3 byte e 3 byte): `a45e60` | `0b3c9f`.

**Passo 2. Inserisci `fffe` in mezzo:** `a45e60` **`fffe`** `0b3c9f`. Ora sono 8 byte, cioè 64 bit: `a45e:60ff:fe0b:3c9f`.

**Passo 3. Inverti il bit U/L** (il bit da 2 del primo byte, L11):

| | Esadecimale | Binario |
| --- | --- | --- |
| Primo byte prima | `a4` | `1010 0100` |
| Bit da 2 invertito | | `1010 0110` |
| Primo byte dopo | **`a6`** | |

Identificativo di interfaccia: **`a65e:60ff:fe0b:3c9f`**.

Con il prefisso dell'ufficio: **`2001:db8:4f2a:1010:a65e:60ff:fe0b:3c9f`**.

**Il ragionamento in breve:** metà MAC + `fffe` + metà MAC, poi inverti il secondo bit da destra del primo byte. La seconda cifra esadecimale cambia così: 0↔2, 4↔6, 8↔a, c↔e (e viceversa).

Perché invertire quel bit? È una convenzione di IPv6, il «modificato» del nome: un MAC universale (U/L = 0) produce un identificativo con quel bit a 1. Così gli identificativi scelti a mano, come `::1`, hanno il bit a 0 e non si confondono con quelli derivati da un MAC universale.

> **Come riconoscerlo al volo.** Un identificativo EUI-64 ha sempre **`ff:fe`** al centro: `…xxff:fexx…`. Se lo vedi, quasi certamente deriva da un MAC (in un numero casuale capita una volta su 65.536), e puoi risalire al MAC al contrario.

<a id="f-l19-01"></a>
**Figura 19.1**

![Il MAC a4:5e:60:0b:3c:9f viene diviso a metà, al centro si inserisce fffe, e nel primo byte si inverte il bit di peso 2, che trasforma a4 in a6. Si ottiene l'identificativo a65e:60ff:fe0b:3c9f.](../figure/L19/F-L19-01.svg)

L'EUI-64 modificato in tre passi: dividere il MAC, inserire `fffe`, invertire il bit U/L.

<a id="cg-l19-01"></a>
**Caso guidato · CG-L19-01** · altri due MAC

Completa.

| MAC | Dopo `fffe` | Primo byte: prima → dopo | Identificativo EUI-64 |
| --- | --- | --- | --- |
| `00:1a:2b:3c:4d:5e` | **________** | `00` → **____** | **________** |
| `c8:d3:ff:12:34:56` | **________** | `c8` → **____** | **________** |

<details>
<summary>Riscontro</summary>

| MAC | Dopo `fffe` | Primo byte: prima → dopo | Identificativo EUI-64 |
| --- | --- | --- | --- |
| `00:1a:2b:3c:4d:5e` | `001a:2bff:fe3c:4d5e` | `00` → **`02`** | **`021a:2bff:fe3c:4d5e`** |
| `c8:d3:ff:12:34:56` | `c8d3:ffff:fe12:3456` | `c8` → **`ca`** | **`cad3:ffff:fe12:3456`** |

Il secondo inganna: il MAC contiene già un `ff`, e dopo l'inserimento compare `ffff:fe`. Il `fffe` va comunque **esattamente a metà**, dopo il terzo byte.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, costruisci a voce l'EUI-64 di `a4:5e:60:0b:3c:9f` senza guardare.

---

<a id="l19_4"></a>
## 19.4 SLAAC: l'indirizzo fai da te

In IPv4 un PC appena acceso non ha indirizzo e lo chiede a un server DHCP (L43). In IPv6 c'è un'alternativa più semplice, che non ha bisogno di nessun server: **SLAAC** (*Stateless Address Autoconfiguration*, configurazione automatica senza stato).

Funziona così:

1. il PC si crea il **link-local** (`fe80::` + un identificativo). Con quello può già parlare con i vicini;
2. il PC ascolta, o chiede, gli **annunci del router** (*Router Advertisement*, RA). Il router della rete, se è configurato per farlo (L35), li manda periodicamente, in multicast a `ff02::1`, e subito se qualcuno li chiede (*Router Solicitation*, a `ff02::2`);
3. l'annuncio contiene il **prefisso** della rete (per esempio `2001:db8:4f2a:1010::/64`) e arriva dall'indirizzo **del router**, per la precisione dal suo link-local;
4. il PC unisce il prefisso al proprio identificativo (EUI-64 o casuale) e ottiene un **indirizzo globale**;
5. prima di usarlo, controlla che nessun altro lo abbia già (*Duplicate Address Detection*, L21);
6. come **gateway** usa il link-local del router che ha mandato l'annuncio.

Ecco la risposta a **P-L19-02**: è la **B**. Il prefisso glielo ha **annunciato il router**, cioè la scatoletta, con un Router Advertisement. Non è casuale (**A**: casuale può essere l'identificativo, non il prefisso), il MAC dà al massimo l'identificativo (**C**), e il provider non parla con i singoli PC (**D**): ha dato il `/56` alla scatoletta, e la scatoletta annuncia un `/64` in casa.

**Per questo le reti locali sono `/64`.** SLAAC funziona solo se restano 64 bit per l'identificativo: con un `/65` o un `/80` i dispositivi non riuscirebbero a costruirsi l'indirizzo. È uno dei motivi per cui in IPv6 non si «risparmia» dentro le reti.

<a id="f-l19-02"></a>
**Figura 19.2**

![Il PC si crea un indirizzo link-local, chiede gli annunci del router, riceve un annuncio con il prefisso della rete, unisce il prefisso al proprio identificativo e ottiene l'indirizzo globale; come gateway usa il link-local del router.](../figure/L19/F-L19-02.svg)

SLAAC: il PC si crea il link-local, ascolta l'annuncio del router con il prefisso, e si costruisce da solo l'indirizzo globale.

---

<a id="l19_5"></a>
## 19.5 SLAAC, DHCPv6 senza stato, DHCPv6 con stato

SLAAC dà l'indirizzo e il gateway. Ma un PC ha bisogno anche d'altro, per esempio dell'indirizzo del server **DNS** (L44). E alcune organizzazioni vogliono **sapere e decidere** quale indirizzo ha ogni dispositivo, come con il DHCP di IPv4. Per questo esistono tre modi, e il router dice quale usare con due «bandierine» nei suoi annunci:

<a id="t-l19-02"></a>
**Tabella 19.2 · T-L19-02** · tre modi di assegnare gli indirizzi IPv6

| Modo | Chi decide l'indirizzo | Chi dà il DNS e le altre informazioni | Bandierine nell'annuncio |
| --- | --- | --- | --- |
| **Solo SLAAC** | il dispositivo (prefisso dal router) | il router stesso, dentro l'annuncio (opzione RDNSS) | M = 0, O = 0 |
| **SLAAC + DHCPv6 senza stato** (*stateless*) | il dispositivo (prefisso dal router) | un server DHCPv6, che però **non tiene** l'elenco degli indirizzi | M = 0, **O = 1** |
| **DHCPv6 con stato** (*stateful*) | il **server DHCPv6**, che tiene l'elenco di chi ha quale indirizzo | il server DHCPv6 | **M = 1** |

M sta per *Managed* (gestito: «un server DHCPv6 dà gli indirizzi»), O per *Other* (altre informazioni: «chiedi il resto al server»). Attenzione: M = 1 da solo **non spegne SLAAC**. Ogni prefisso annunciato ha una sua bandierina, **A** (*Autonomous*, autonomo): se vale 1, il dispositivo può costruirsi anche un indirizzo con SLAAC, e averne così due. Perché gli indirizzi globali vengano solo dal server servono M = 1 e A = 0.

Una differenza importante con IPv4: **anche con DHCPv6 con stato, il gateway lo dà l'annuncio del router**, non il server DHCPv6. Il DHCPv6 non ha un'opzione per il gateway.

> **Nel mondo reale · Il telefono che non prende l'indirizzo.** Alcuni sistemi operativi, per scelta dei loro progettisti, non chiedono il proprio indirizzo a un server DHCPv6: il caso più noto è Android (dal 2025 sa chiedere con DHCPv6 un intero prefisso, ma non un singolo indirizzo). In una rete che assegna gli indirizzi **solo** con DHCPv6 con stato, uno per dispositivo, quei telefoni restano senza indirizzo globale. Per questo le reti con ospiti, come quella della sala d'attesa dell'officina, usano quasi sempre SLAAC.

<a id="q-l19-02"></a>
**Ferma e prova · Q-L19-02** · *scelta singola*

Un router annuncia il prefisso `2001:db8:4f2a:1040::/64` con M = 0 e O = 1. Come ottiene un PC l'indirizzo e il DNS?

- **A.** Indirizzo e DNS dal server DHCPv6.
- **B.** Indirizzo con SLAAC; DNS dal server DHCPv6.
- **C.** Indirizzo dal server DHCPv6; DNS dall'annuncio.
- **D.** Indirizzo e DNS scritti a mano.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Sarebbe M = 1.
- **B.** Giusto: M = 0 → l'indirizzo se lo costruisce il PC con SLAAC; O = 1 → le altre informazioni, come il DNS, le chiede al DHCPv6 senza stato.
- **C.** Il server non dà l'indirizzo se M = 0.
- **D.** Non serve nessuna configurazione manuale.

</details>

<a id="ct-l19-01"></a>
**Caso tuo · CT-L19-01** · che modo scegli?

Per ciascuna rete del piano dell'officina, scegli fra solo SLAAC, SLAAC + DHCPv6 senza stato, DHCPv6 con stato e indirizzi scritti a mano, e motiva.

1. Ospiti (telefoni e tablet dei clienti).
2. Ufficio (tre PC e un server, gestiti dal tecnico).
3. Gestione (switch e access point).

<details>
<summary>Soluzione</summary>

1. **Ospiti: solo SLAAC, con il DNS dentro l'annuncio** (RDNSS). Funziona anche con i telefoni che non chiedono indirizzo e DNS al DHCPv6, come quelli Android, e non serve sapere quale indirizzo ha ciascun telefono. Il DHCPv6 senza stato si può aggiungere, ma da solo non darebbe il DNS IPv6 a quei telefoni.
2. **Ufficio: SLAAC + DHCPv6 senza stato**, o **solo SLAAC** con il DNS nell'annuncio. Il **server** del gestionale avrà invece un indirizzo **scritto a mano**, facile da ricordare (per esempio `2001:db8:4f2a:1010::10`, come il `.10` di IPv4). Il DHCPv6 con stato è una scelta possibile se il tecnico vuole un registro di chi ha quale indirizzo.
3. **Gestione: indirizzi scritti a mano.** Gli apparati di rete devono avere indirizzi fissi e noti, per poterli raggiungere sempre (L25).

Più risposte sono difendibili; una buona risposta motiva con la compatibilità dei dispositivi e con il bisogno, o no, di sapere chi ha quale indirizzo.

</details>

---

<a id="l19_6"></a>
## 19.6 Tutto insieme: dal provider al PC

Ricapitoliamo il viaggio del prefisso nell'officina:

1. il **provider** delega alla scatoletta il prefisso **`2001:db8:4f2a:1000::/56`** (con un meccanismo che si chiama *DHCPv6 Prefix Delegation*);
2. la **scatoletta** sceglie una delle 256 reti, `2001:db8:4f2a:1010::/64`, se ne prende l'indirizzo `::1` e la **annuncia** nella rete dell'ufficio;
3. ogni **PC** si costruisce con **SLAAC** i propri indirizzi globali (uno stabile e uno temporaneo) e usa come gateway il **link-local** della scatoletta.

Quando arriveranno lo switch gestito e il router (Parti IV e V), le altre reti del piano T-L19-01 saranno annunciate allo stesso modo, ciascuna nella sua rete.

---

<a id="l19_7"></a>
## 19.7 Il tuo identificativo: EUI-64 o casuale?

<a id="a-l19-01"></a>
**Attività · A-L19-01** · da dove viene il tuo indirizzo

1. Con il comando di A-L18-01 leggi gli indirizzi IPv6 della tua scheda e il suo MAC (A-L05-01).
2. Guarda gli ultimi 64 bit di ogni indirizzo (link-local e, se ci sono, globali). C'è `ff:fe` al centro?
3. Se sì, ricostruisci il MAC al contrario (togli `fffe`, reinverti il bit U/L) e confrontalo con quello vero.
4. Se usi Linux, `ip -6 addr` mostra anche la parola `temporary` accanto agli indirizzi temporanei; su Windows `ipconfig` li chiama «Indirizzo IPv6 temporaneo».

<details>
<summary>Che cosa aspettarsi</summary>

Su Windows, macOS e sui telefoni recenti molto probabilmente **non** trovi `ff:fe`: gli identificativi sono casuali, per la privacy, anche nel link-local. Su alcuni sistemi Linux e su apparati più semplici (stampanti, apparati di rete) puoi trovare l'EUI-64 e ricostruire il MAC: ecco perché i sistemi moderni lo evitano negli indirizzi globali, perché il MAC rivelerebbe il dispositivo ovunque vada.

</details>

---

<a id="l19_8"></a>
## 19.8 Spiegalo con parole tue

<a id="e-l19-01"></a>
**Spiegalo con parole tue · E-L19-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, come fa il suo PC a darsi da solo un indirizzo IPv6 senza nessun server. Usa le parole annuncio, prefisso e identificativo.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che il router (la scatoletta) manda periodicamente un **annuncio** con il **prefisso** della rete;
- spiega che il PC aggiunge un proprio **identificativo** (dal MAC o casuale) e ottiene l'indirizzo completo;
- cita che come gateway usa il router che ha fatto l'annuncio, e che controlla che l'indirizzo non sia già usato.

**Esempio:** «La scatoletta ogni tanto annuncia a tutti: "la rete dell'ufficio è 2001:db8:4f2a:1010". È come il nome della via. Il PC aggiunge il suo numero civico, l'identificativo, che si sceglie da solo: oggi quasi sempre un numero casuale, per la privacy. Prima di usarlo chiede in giro se qualcuno ce l'ha già. Poi, per uscire dalla rete, usa come gateway proprio chi ha fatto l'annuncio. Nessun server deve tenere l'elenco.»

</details>

---

<a id="l19_r2"></a>
## Riepilogo

- Le reti locali IPv6 sono **`/64`**. Da un prefisso `/p` si ricavano **2^(64 − p)** reti: `/48` → 65.536, `/56` → 256, `/60` → 16.
- In un `/56` le reti si numerano con le **ultime 2 cifre del quarto gruppo**; in un `/48` con il **quarto gruppo intero**.
- **EUI-64 modificato:** metà MAC + `fffe` + metà MAC, poi **inverti il bit U/L** (bit da 2 del primo byte). Si riconosce da `ff:fe` al centro. Oggi PC e telefoni preferiscono identificativi casuali.
- **SLAAC:** il router annuncia il prefisso (RA, a `ff02::1`; il PC può chiederlo con RS a `ff02::2`); il PC aggiunge il suo identificativo, controlla i duplicati, usa il **link-local del router** come gateway.
- Bandierine dell'annuncio: **M = 1** → DHCPv6 **con stato** (indirizzo dal server, ma SLAAC si spegne solo con A = 0 sul prefisso); **O = 1** → DHCPv6 **senza stato** (solo DNS e altro). Il gateway viene **sempre** dall'annuncio.
- Viaggio del prefisso: provider → `/56` alla scatoletta (DHCPv6-PD) → `/64` annunciato nella LAN → SLAAC sui PC.

---

<a id="l19_v"></a>
## 19.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L11, L17 e L18. Annota la sicurezza, poi controlla nel paragrafo 19.10.

<a id="v-l19-01"></a>
### V-L19-01 · calcolo

Quante reti `/64` contiene un `/52`? E un `/60`?

<a id="v-l19-02"></a>
### V-L19-02 · calcolo

Costruisci l'identificativo EUI-64 modificato del MAC `02:00:4c:4f:4f:50`.

<a id="v-l19-03"></a>
### V-L19-03 · scenario

L'identificativo di un'interfaccia è `021a:2bff:fe3c:4d5e`. Da quale MAC deriva? Spiega i passaggi.

<a id="v-l19-04"></a>
### V-L19-04 · scelta singola

Con SLAAC, quale indirizzo usa un PC come gateway predefinito?

- **A.** L'indirizzo globale `::1` della rete.
- **B.** Il link-local del router che ha mandato l'annuncio.
- **C.** Quello indicato dal server DHCPv6.
- **D.** `ff02::2`.

<a id="v-l19-05"></a>
### V-L19-05 · vero o falso, con motivazione

«Per risparmiare indirizzi, la rete degli ospiti dell'officina si può configurare come `/120`, con 256 indirizzi, e i telefoni useranno SLAAC.»

<a id="v-l19-06"></a>
### V-L19-06 · abbinamento

Abbina le bandierine dell'annuncio al modo di assegnazione.

| Bandierine | Modo |
| --- | --- |
| 1. M = 0, O = 0 | a. DHCPv6 con stato |
| 2. M = 0, O = 1 | b. Solo SLAAC |
| 3. M = 1 | c. SLAAC + DHCPv6 senza stato |

<a id="v-l19-07"></a>
### V-L19-07 · risposta aperta

Perché i sistemi operativi moderni evitano l'EUI-64 negli indirizzi globali?

<a id="v-l19-08"></a>
### V-L19-08 · ripasso L18 · calcolo

Abbrevia `2001:0db8:4f2a:1030:0000:0000:0000:0001` e dì di quale rete del piano T-L19-01 fa parte.

<a id="v-l19-09"></a>
### V-L19-09 · ripasso L17 · scelta singola

Nel piano IPv4 dell'officina la rete degli ospiti è un `/25` da 126 host. Nel piano IPv6 è un `/64`. Perché in IPv6 non si fa VLSM per risparmiare indirizzi nelle reti locali?

- **A.** Perché IPv6 non permette prefissi diversi da `/64`.
- **B.** Perché gli indirizzi sono talmente tanti che non serve, e SLAAC richiede `/64`.
- **C.** Perché in IPv6 non esistono sottoreti.
- **D.** Perché il VLSM è vietato dall'esame.

<a id="v-l19-10"></a>
### V-L19-10 · ripasso L11 · scelta singola

Nel MAC `a4:5e:60:0b:3c:9f`, il bit U/L vale 0. Che cosa significa?

- **A.** Che l'indirizzo è multicast.
- **B.** Che l'indirizzo è universale, assegnato dal produttore.
- **C.** Che l'indirizzo è locale, scelto da un amministratore.
- **D.** Che l'indirizzo è il broadcast.

---

<a id="l19_s"></a>
## 19.10 Soluzioni ragionate

<a id="s-v-l19-01"></a>
### Soluzione V-L19-01

`/52`: 64 − 52 = 12 bit → 2¹² = **4.096** reti. `/60`: 4 bit → **16** reti.

<a id="s-v-l19-02"></a>
### Soluzione V-L19-02

Dividi: `02004c` | `4f4f50`. Inserisci `fffe`: `0200:4cff:fe4f:4f50`. Inverti il bit U/L del primo byte: `02` = `0000 0010` → `0000 0000` = `00`. Identificativo: **`0000:4cff:fe4f:4f50`**, che si abbrevia **`0:4cff:fe4f:4f50`**. Qui il MAC era **locale** (U/L = 1), e l'inversione porta il bit a 0.

<a id="s-v-l19-03"></a>
### Soluzione V-L19-03

1. Togli `ff:fe` dal centro: `021a:2b` | `3c:4d5e` → `02 1a 2b 3c 4d 5e`.
2. Reinverti il bit U/L del primo byte: `02` → `00`.
3. MAC: **`00:1a:2b:3c:4d:5e`** (è il PC di Marta; questo indirizzo l'hai visto in L11).

<a id="s-v-l19-04"></a>
### Soluzione V-L19-04

**Risposta corretta: B.**

- **A.** Il router può anche avere `::1`, ma con SLAAC il gateway è il link-local da cui arriva l'annuncio.
- **B.** Corretta.
- **C.** Il DHCPv6 non dà il gateway.
- **D.** È il gruppo multicast dei router, non un gateway.

<a id="s-v-l19-05"></a>
### Soluzione V-L19-05

**Falso.** SLAAC funziona solo con prefissi **`/64`**: con un `/120` i telefoni non riescono a costruirsi l'indirizzo. E non c'è niente da risparmiare: l'officina ha 256 reti `/64`, ciascuna con 2⁶⁴ indirizzi.

<a id="s-v-l19-06"></a>
### Soluzione V-L19-06

**1–b, 2–c, 3–a.**

<a id="s-v-l19-07"></a>
### Soluzione V-L19-07

Perché l'EUI-64 contiene il **MAC**, e il MAC di fabbrica di una scheda resta sempre lo stesso: un dispositivo sarebbe riconoscibile ovunque si colleghi, in qualunque rete del mondo, dagli ultimi 64 bit del suo indirizzo. Gli identificativi casuali (temporanei, o stabili per rete ma diversi da rete a rete) proteggono la **privacy**.

<a id="s-v-l19-08"></a>
### Soluzione V-L19-08

**`2001:db8:4f2a:1030::1`**: è il gateway della rete del **magazzino**, `2001:db8:4f2a:1030::/64`. Rileggi [18.3 in L18](L18_ipv6.md#l18_3).

<a id="s-v-l19-09"></a>
### Soluzione V-L19-09

**Risposta corretta: B.**

- **A.** IPv6 ammette prefissi di ogni lunghezza (per esempio `/127` fra due router), ma le reti locali con SLAAC sono `/64`.
- **B.** Corretta.
- **C.** Le sottoreti esistono: ogni `/64` lo è.
- **D.** Il VLSM è materia d'esame per IPv4.

Rileggi [17.2 in L17](L17_subnetting_3.md#l17_2).

<a id="s-v-l19-10"></a>
### Soluzione V-L19-10

**Risposta corretta: B.**

- **A.** Il multicast si legge nel bit I/G, il bit da 1.
- **B.** Corretta.
- **C.** Sarebbe U/L = 1.
- **D.** Il broadcast ha tutti i bit a 1.

Rileggi [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

---

<a id="l19_k"></a>
## 19.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L19-01 | Quante `/64` in un `/48`, `/56`, `/60`? | 65.536, 256, 16 |
| K-L19-02 | I tre passi dell'EUI-64 modificato? | Dividi il MAC, inserisci `fffe` al centro, inverti il bit U/L |
| K-L19-03 | Come riconosci un identificativo EUI-64? | `ff:fe` al centro |
| K-L19-04 | Che cosa contiene un Router Advertisement? | Prefisso della rete, bandierine M e O; arriva dal link-local del router |
| K-L19-05 | Gateway con SLAAC? | Il link-local del router che manda l'annuncio |
| K-L19-06 | M = 1? O = 1? | M: DHCPv6 con stato (indirizzo dal server; SLAAC si spegne solo con A = 0 sul prefisso). O: DHCPv6 senza stato (DNS e altro) |
| K-L19-07 | Il DHCPv6 dà il gateway? | No: il gateway viene sempre dall'annuncio del router |
| K-L19-08 | Perché le LAN IPv6 sono `/64`? | SLAAC richiede 64 bit di identificativo |

---

<a id="l19_f"></a>
## Fonti della lezione

- Android Developers Blog, *Simplifying advanced networking with DHCPv6 Prefix Delegation*, settembre 2025: <https://android-developers.googleblog.com/2025/09/simplifying-advanced-networking-with.html>.
- S. Thomson e altri, *IPv6 Stateless Address Autoconfiguration*, RFC 4862, 2007.
- T. Narten e altri, *Neighbor Discovery for IPv6*, RFC 4861, 2007: Router Advertisement, Router Solicitation, bandierine M e O.
- Cisco, *Implementing IPv6 Addressing and Basic Connectivity*, IOS 15.0SY (annunci del router periodici e in risposta alle richieste): <https://www.cisco.com/en/US/docs/ios-xml/ios/ipv6/configuration/15-0sy/ip6-addrg-bsc-con.html>.
- R. Hinden, S. Deering, *IPv6 Addressing Architecture*, RFC 4291, 2006, appendice A: EUI-64 modificato.
- T. Mrugalski e altri, *Dynamic Host Configuration Protocol for IPv6 (DHCPv6)*, RFC 9915, 2026 (sostituisce la RFC 8415 del 2018): con e senza stato, delega del prefisso.
- J. Jeong e altri, *IPv6 Router Advertisement Options for DNS Configuration*, RFC 8106, 2017 (RDNSS).
- F. Gont, *A Method for Generating Semantically Opaque Interface Identifiers with IPv6 Stateless Address Autoconfiguration (SLAAC)*, RFC 7217, 2014; RFC 8981 (indirizzi temporanei).
- RIPE NCC, *Best Current Operational Practice for Operators: IPv6 prefix assignment for end-users*, RIPE-690, 2017: `/48` e `/56`.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.4.

Android non chiede il singolo indirizzo con DHCPv6; dal 2025 supporta la delega di prefisso.

---

[← Lezione 18 · IPv6: perché e come si scrive](L18_ipv6.md) · [Indice](../README.md#indice) · [Lezione 20 · ARP: dall'IP al MAC →](L20_arp.md)
