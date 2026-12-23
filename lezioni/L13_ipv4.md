<a id="l13"></a>
# Lezione 13 · IPv4: indirizzo, maschera e gateway

*Parte III · Indirizzi e destinazioni*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 13.4. |
| **Ti serve** | Quaderno, matita, la tabella dei pesi dei bit di L04. Per l'attività 13.7, il terminale del tuo computer. |
| **Prima di questa lezione** | [L04 Bit, byte e numeri binari](L04_bit_byte_binario.md) (conversioni a 8 bit) e [L12 Come uno switch impara e inoltra](L12_switch.md) (che cosa fa uno switch, e che cosa non fa). |
| **Esame CCNA v2.0** | 1.3: *Troubleshoot IPv4 address configuration, assignment, and subnetting (public and private)*. Qui le basi: indirizzo, maschera, prefisso, gateway, decisione locale o remota. |

**Alla fine di questa lezione saprai:**

1. leggere un indirizzo IPv4 come **quattro ottetti** e come **32 bit**;
2. spiegare che cosa fa la **maschera**: separa la parte di **rete** dalla parte di **host**;
3. passare dalla maschera al **prefisso** e viceversa, per esempio da 255.255.255.0 a `/24`;
4. ricavare l'indirizzo di **rete** di un host con l'**AND bit a bit**;
5. decidere, come fa un computer, se una destinazione è **locale** o **remota**, e spiegare a che cosa serve il **gateway**.

---

<a id="l13_1"></a>
## 13.1 Il problema di oggi: il PC che stampa ma non va su Internet

All'officina sono successe due cose dall'ultima volta.

La prima: il gestionale ha traslocato. Girava sul PC in fondo all'ufficio, che però serviva anche per lavorare, e ogni volta che qualcuno lo spegneva il magazzino restava senza gestionale. Il tecnico ha installato un piccolo **server**, una scatola silenziosa sotto la scrivania che resta sempre accesa, e ci ha spostato il gestionale. Il PC in fondo all'ufficio è tornato un PC come gli altri.

La seconda: il fornitore delle apparecchiature di diagnosi ha aggiornato la **stazione di diagnosi**, quella collegata allo switch dell'ufficio. Ha impostato la rete a mano, e da allora:

> «Stampa le schede di lavoro senza problemi. Ma non scarica più gli aggiornamenti delle centraline: dice che Internet non c'è. Eppure gli altri PC navigano.»

Il tecnico apre le impostazioni di rete della stazione di diagnosi e trova:

| Impostazione | Valore |
| --- | --- |
| Indirizzo IP | 192.168.10.40 |
| Maschera | 255.255.255.0 |
| Gateway predefinito | 192.168.1.1 |

E per confronto quelle di un PC che funziona:

| Impostazione | Valore |
| --- | --- |
| Indirizzo IP | 192.168.10.23 |
| Maschera | 255.255.255.0 |
| Gateway predefinito | 192.168.10.1 |

Gli indirizzi IP sono diversi, ma è normale: ogni dispositivo ha il suo. L'altra riga diversa è il gateway. Ma perché proprio quella riga blocca Internet e non la stampa? Alla fine della lezione lo saprai spiegare, con un ragionamento che userai in ogni guasto di rete della tua vita.

<a id="l13_p"></a>
### Prova a indovinare

<a id="p-l13-01"></a>
**Prova a indovinare · P-L13-01** · *previsione*

Quando la stazione di diagnosi manda le schede alla stampante, che sta nella stessa rete dell'ufficio, usa il gateway?

- **A.** Sì, ogni messaggio passa sempre dal gateway.
- **B.** No: per le destinazioni nella stessa rete il computer consegna direttamente, senza gateway.
- **C.** Solo se la stampante è sul Wi-Fi.
- **D.** Solo la prima volta, poi impara la strada diretta.

<a id="p-l13-02"></a>
**Prova a indovinare · P-L13-02** · *previsione*

Un indirizzo IPv4 come `192.168.10.40` è fatto di…

- **A.** 4 numeri da 0 a 255, cioè 32 bit in tutto.
- **B.** 4 numeri da 0 a 999.
- **C.** 12 cifre decimali qualsiasi.
- **D.** 6 byte, come un indirizzo MAC.

Le risposte arriveranno nei paragrafi 13.2 e 13.5.

<a id="l13_r"></a>
### Cosa ti serve già sapere

<a id="r-l13-01"></a>
**Controllo lampo · R-L13-01**

Qual è il numero più grande che si può scrivere con 8 bit? E come si scrive in binario?

<details>
<summary>Riscontro</summary>

**255**, cioè `11111111`: 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1. Rileggi [4.4 in L04](L04_bit_byte_binario.md#l04_4).

</details>

<a id="r-l13-02"></a>
**Controllo lampo · R-L13-02**

Due PC sono collegati allo stesso switch. Basta questo perché si parlino?

<details>
<summary>Riscontro</summary>

**No.** Lo switch consegna i frame, ma ogni PC decide **da solo** se l'altro è un vicino, guardando gli indirizzi IP. Lo hai visto in L02 (CT-L02-01): con indirizzi di reti diverse il ping non andava, anche sullo stesso switch. Oggi scopri il perché. Rileggi [12.6 in L12](L12_switch.md#l12_6).

</details>

---

<a id="l13_2"></a>
## 13.2 L'indirizzo IPv4

Ogni dispositivo che parla con il protocollo IP ha, su ogni sua scheda di rete, un **indirizzo IP**. Quello che usiamo qui è la versione 4, **IPv4**: la più diffusa, anche se il suo successore, IPv6, avanza (lo vedrai in L18).

Un indirizzo IPv4 è un numero di **32 bit**. Scritto in binario sarebbe illeggibile:

`11000000101010000000101000101000`

Per comodità lo si divide in **4 gruppi da 8 bit**, chiamati **ottetti**, e ogni ottetto si scrive in decimale, separato dagli altri con un punto. È la **notazione decimale puntata**:

| | 1° ottetto | 2° ottetto | 3° ottetto | 4° ottetto |
| --- | --- | --- | --- | --- |
| Binario | `11000000` | `10101000` | `00001010` | `00101000` |
| Decimale | 192 | 168 | 10 | 40 |

Ecco la risposta a **P-L13-02**: è la **A**. Quattro numeri, ciascuno da **0 a 255** perché è il massimo che stia in 8 bit, per un totale di **32 bit**. Un numero come 300 in un indirizzo IPv4 è sempre un errore di battitura (**B**). Le cifre decimali sono al massimo 12, ma non sono «qualsiasi» (**C**). E 6 byte sono quelli del MAC (**D**): l'IPv4 ne ha 4.

**MAC e IP: due indirizzi, due mestieri.** Il MAC (L11) è scritto nella scheda dal produttore e serve a consegnare i frame **dentro** una rete locale. L'indirizzo IP lo decide chi gestisce la rete e serve a raggiungere un dispositivo **ovunque**, anche attraverso molte reti. È come la differenza fra il nome sul campanello e l'indirizzo postale completo: il primo basta per chi è già sul pianerottolo, il secondo serve per arrivarci da un'altra città.

<a id="q-l13-01"></a>
**Ferma e prova · Q-L13-01** · *scelta multipla (più risposte giuste)*

Quali di questi sono indirizzi IPv4 scritti correttamente? Seleziona tutte le risposte corrette.

- **A.** `10.0.0.1`
- **B.** `192.168.1.256`
- **C.** `172.16.254.3`
- **D.** `192.168.1`
- **E.** `0.0.0.0`

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta: quattro ottetti fra 0 e 255.
- **B.** 256 non sta in 8 bit.
- **C.** Corretta.
- **D.** Manca un ottetto: gli ottetti sono sempre quattro.
- **E.** Corretta come scrittura: è un indirizzo con un significato speciale, che vedrai in L14.

</details>

---

<a id="l13_3"></a>
## 13.3 Rete e host: la maschera e il prefisso

Un indirizzo IP ha **due parti**, come un indirizzo postale ha la via e il numero civico:

- la parte di **rete** dice **in quale rete** si trova il dispositivo; è uguale per tutti i dispositivi della stessa rete;
- la parte di **host** dice **quale dispositivo**, dentro quella rete.

Nell'ufficio dell'officina tutti gli indirizzi cominciano con `192.168.10.`: è la parte di rete. L'ultimo numero cambia da dispositivo a dispositivo: `.1` la scatoletta, `.10` il server, `.23` un PC, `.40` la stazione di diagnosi.

Ma dove finisce la rete e dove comincia l'host? Non è sempre dopo il terzo ottetto. Lo dice un secondo numero di 32 bit che accompagna sempre l'indirizzo: la **maschera di sottorete** (*subnet mask*).

La maschera è fatta così: **una fila di 1, seguita da una fila di 0**. Gli 1 coprono la parte di rete, gli 0 la parte di host.

| | 1° ottetto | 2° ottetto | 3° ottetto | 4° ottetto |
| --- | --- | --- | --- | --- |
| Indirizzo | 192 | 168 | 10 | 40 |
| Maschera | 255 | 255 | 255 | 0 |
| Maschera in binario | `11111111` | `11111111` | `11111111` | `00000000` |
| | rete | rete | rete | host |

Poiché gli 1 sono sempre tutti a sinistra, per descrivere la maschera basta dire **quanti sono**. È il **prefisso**, che si scrive dopo l'indirizzo con una barra: 255.255.255.0 ha 24 bit a 1, quindi si scrive **`/24`**. L'indirizzo della stazione di diagnosi con la sua maschera diventa **`192.168.10.40/24`**.

<a id="t-l13-01"></a>
**Tabella 13.1 · T-L13-01** · le tre maschere più semplici

| Maschera | Prefisso | Parte di rete | Esempio |
| --- | --- | --- | --- |
| 255.0.0.0 | `/8` | il 1° ottetto | `10.20.30.40/8` → rete `10.` |
| 255.255.0.0 | `/16` | i primi due ottetti | `172.16.5.9/16` → rete `172.16.` |
| 255.255.255.0 | `/24` | i primi tre ottetti | `192.168.10.40/24` → rete `192.168.10.` |

Esistono anche maschere che tagliano **dentro** un ottetto, come 255.255.255.192 (`/26`): sono il cuore del *subnetting*, che imparerai in L15. Oggi bastano queste tre, perché il ragionamento è lo stesso.

> **Errore tipico · «255.0.255.0 è una maschera».** No. In una maschera gli 1 devono essere tutti consecutivi a sinistra: 255.0.255.0 in binario ha degli 0 in mezzo agli 1, quindi non è valida. Windows, per esempio, la rifiuta con un messaggio di errore. Per lo stesso motivo nei singoli ottetti di una maschera compaiono solo pochi valori: 0, 128, 192, 224, 240, 248, 252, 254, 255. Li incontrerai in L15.

<a id="q-l13-02"></a>
**Ferma e prova · Q-L13-02** · *calcolo*

1. Che prefisso corrisponde alla maschera 255.255.0.0?
2. Che maschera corrisponde al prefisso `/8`?
3. Nell'indirizzo `172.16.5.9/16`, qual è la parte di host?

<details>
<summary>Riscontro</summary>

1. **`/16`**: due ottetti da 8 bit a 1.
2. **255.0.0.0**.
3. **`5.9`**: gli ultimi due ottetti. La parte di rete è `172.16`.

</details>

---

<a id="l13_4"></a>
## 13.4 L'AND bit a bit: trovare la rete

Un computer non «guarda» gli ottetti come facciamo noi. Per ricavare la rete a cui appartiene, fa un'operazione meccanica sui bit: l'**AND bit a bit** fra indirizzo e maschera.

L'AND fra due bit dà **1 solo se entrambi valgono 1**:

| a | b | a AND b |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Si mettono indirizzo e maschera uno sopra l'altro, in binario, e si fa l'AND colonna per colonna. Dove la maschera ha **1**, il bit dell'indirizzo **passa** così com'è; dove la maschera ha **0**, il risultato è **0**. Il risultato è l'**indirizzo di rete**: la parte di rete dell'indirizzo, con la parte di host azzerata.

<a id="es-l13-01"></a>
**Esempio svolto · ES-L13-01** · la rete della stazione di diagnosi

Indirizzo `192.168.10.40`, maschera 255.255.255.0.

| | 1° ottetto | 2° ottetto | 3° ottetto | 4° ottetto |
| --- | --- | --- | --- | --- |
| Indirizzo | `11000000` | `10101000` | `00001010` | `00101000` |
| Maschera | `11111111` | `11111111` | `11111111` | `00000000` |
| AND | `11000000` | `10101000` | `00001010` | `00000000` |
| Decimale | 192 | 168 | 10 | 0 |

La rete è **`192.168.10.0/24`**.

Nota la scorciatoia: con un ottetto della maschera a **255** il risultato è l'ottetto dell'indirizzo così com'è; con un ottetto a **0** il risultato è 0. Con le maschere di oggi, quindi, basta copiare gli ottetti di rete e azzerare gli altri. Il calcolo bit per bit diventa indispensabile quando la maschera taglia dentro un ottetto, in L15.

**Il ragionamento in breve:** indirizzo AND maschera = indirizzo di rete. Ottetto di maschera 255 → copia; 0 → azzera.

<a id="f-l13-01"></a>
**Figura 13.1**

![L'indirizzo 192.168.10.40 e la maschera 255.255.255.0 scritti in binario uno sopra l'altro. Nei primi 24 bit, dove la maschera vale 1, i bit dell'indirizzo passano nel risultato; negli ultimi 8, dove vale 0, il risultato è 0. Si ottiene 192.168.10.0.](../figure/L13/F-L13-01.svg)

L'AND bit a bit: dove la maschera ha 1 il bit dell'indirizzo passa, dove ha 0 viene azzerato. Il risultato è l'indirizzo di rete.

<a id="cg-l13-01"></a>
**Caso guidato · CG-L13-01** · tre reti

Completa. Per il terzo usa il binario almeno per l'ottetto che cambia.

| Indirizzo | Maschera | Rete |
| --- | --- | --- |
| `10.20.30.40` | 255.0.0.0 | **________** |
| `172.16.200.9` | 255.255.0.0 | **________** |
| `192.168.37.129` | 255.255.255.0 | **________** |

<details>
<summary>Riscontro</summary>

| Indirizzo | Maschera | Rete |
| --- | --- | --- |
| `10.20.30.40` | 255.0.0.0 | **`10.0.0.0/8`** |
| `172.16.200.9` | 255.255.0.0 | **`172.16.0.0/16`** |
| `192.168.37.129` | 255.255.255.0 | **`192.168.37.0/24`** |

Nel terzo: 129 = `10000001`, AND `00000000` = `00000000`. Se nel secondo hai scritto `172.16.200.0`, hai copiato un ottetto di troppo: con `/16` la rete è solo nei primi due.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi a voce: che cosa indica il `/24`? Che cosa fa l'AND fra indirizzo e maschera?

---

<a id="l13_5"></a>
## 13.5 Locale o remota? La decisione dell'host e il gateway

Ogni volta che un computer deve spedire un pacchetto, prima di tutto si chiede: **il destinatario è nella mia rete?**

- Se **sì** (destinazione **locale**), lo consegna **direttamente**: mette nel frame il MAC del destinatario e lo affida allo switch.
- Se **no** (destinazione **remota**), lo consegna al **gateway predefinito** (*default gateway*): il router della sua rete, che sa come portarlo fuori. Nel frame mette il MAC **del gateway**, mentre nel pacchetto l'indirizzo IP di destinazione resta quello finale.

Come fa a decidere? Con l'AND, due volte:

1. **la mia rete:** il mio indirizzo AND la **mia** maschera;
2. **la rete del destinatario, vista da me:** l'indirizzo del destinatario AND la **mia** maschera;
3. se i due risultati sono **uguali** → locale; se sono **diversi** → remota.

Attenzione al punto 2: il computer usa sempre la **propria** maschera, perché non conosce quella del destinatario. È per questo che una maschera sbagliata su un solo dispositivo produce guasti strani, come vedrai in L15.

Ecco la risposta a **P-L13-01**: è la **B**. La stampante è nella stessa rete: la stazione di diagnosi le consegna le schede **direttamente**, e il gateway non entra in gioco. Non tutto passa dal gateway (**A**): solo ciò che esce dalla rete. Il Wi-Fi non cambia la decisione (**C**): la stampante sul Wi-Fi della scatoletta è comunque nella stessa rete IP. E non c'è nessuna «strada imparata» (**D**): la decisione si rifà, uguale, per ogni pacchetto.

<a id="f-l13-02"></a>
**Figura 13.2**

![Diagramma: il computer confronta la rete della destinazione, calcolata con la propria maschera, con la propria rete. Se coincidono consegna direttamente al destinatario; se no consegna al gateway predefinito, che porta il pacchetto fuori dalla rete.](../figure/L13/F-L13-02.svg)

La decisione dell'host: se la destinazione, filtrata con la propria maschera, dà la stessa rete, la consegna è diretta; altrimenti il pacchetto va al gateway.

**Due regole sul gateway** che discendono da questo meccanismo:

- il gateway deve stare **nella stessa rete** dell'host: l'host deve poterlo raggiungere **direttamente**, perché è proprio a lui che consegna ciò che non sa consegnare da solo;
- senza gateway, o con un gateway sbagliato, l'host parla benissimo con i **vicini** e con **nessun altro**.

Nella rete dell'officina il gateway è la scatoletta del provider, `192.168.10.1`: dentro c'è il router (L03).

> **Sotto il cofano · E il MAC del gateway, chi glielo dice?** Il computer conosce l'IP del gateway, ma per costruire il frame gli serve il suo MAC. Lo chiede con un broadcast: «chi ha 192.168.10.1?». È ARP, il protagonista di L20.

<a id="q-l13-03"></a>
**Ferma e prova · Q-L13-03** · *scelta singola*

Un PC ha `192.168.10.23/24`. Deve mandare un pacchetto al server del gestionale, `192.168.10.10`, e poi uno al sito del fornitore, `203.0.113.80`. A chi consegna i due pacchetti?

- **A.** Entrambi al gateway.
- **B.** Il primo direttamente al server, il secondo al gateway.
- **C.** Il primo al gateway, il secondo direttamente.
- **D.** Entrambi direttamente.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Il server è nella stessa rete: niente gateway.
- **B.** Giusto: `192.168.10.10` AND 255.255.255.0 = `192.168.10.0`, la rete del PC; `203.0.113.80` dà `203.0.113.0`, una rete diversa.
- **C.** È l'inverso.
- **D.** Il sito del fornitore non è raggiungibile senza router.

</details>

---

<a id="l13_6"></a>
## 13.6 Torniamo alla stazione di diagnosi

Ora rileggiamo le impostazioni con occhi nuovi.

- **La sua rete:** `192.168.10.40` AND 255.255.255.0 = **`192.168.10.0`**.
- **La stampante** (`192.168.10.31`): stessa rete → consegna diretta. **Funziona.**
- **Il server degli aggiornamenti** (su Internet): rete diversa → va al gateway. Il gateway configurato è `192.168.1.1`.
- **Il gateway è nella sua rete?** `192.168.1.1` AND 255.255.255.0 = `192.168.1.0`, diverso da `192.168.10.0`. **No.** La stazione di diagnosi non può raggiungerlo direttamente: è come se le avessero dato, come ufficio postale di quartiere, l'indirizzo di un ufficio in un'altra città.

**Diagnosi:** il gateway è sbagliato. Con ogni probabilità il fornitore ha lasciato il valore di un'altra installazione, dove la rete era `192.168.1.0/24`. **Correzione:** gateway `192.168.10.1`. (Windows avvisa quando il gateway non sta nella rete dell'indirizzo, ma lascia salvare lo stesso. Altri sistemi si comportano in modo diverso: non contare sull'avviso.)

Ecco perché il sintomo «stampa ma non va su Internet» è così prezioso: dice che la parte **locale** funziona (cavo, scheda, indirizzo, maschera vanno bene per i vicini) e che il problema sta nella strada per **uscire**. Il primo indiziato è il gateway.

<a id="ct-l13-01"></a>
**Caso tuo · CT-L13-01** · il terzo PC

Un terzo dispositivo dell'ufficio, il PC in fondo all'ufficio, ha queste impostazioni: indirizzo `192.168.10.24`, maschera 255.255.255.0, **nessun gateway**. Che cosa funziona e che cosa no? Ragiona sui tre destinatari: la stampante (`192.168.10.31`), il server del gestionale (`192.168.10.10`) e il sito del fornitore (`203.0.113.80`).

<details>
<summary>Soluzione</summary>

- **Stampante:** stessa rete → consegna diretta. **Funziona.**
- **Server del gestionale:** stessa rete → consegna diretta. **Funziona.**
- **Sito del fornitore:** rete diversa → servirebbe il gateway, che manca. **Non funziona.**

Il sintomo è identico a quello della stazione di diagnosi: tutto il locale va, niente di remoto. La correzione: gateway `192.168.10.1`. Se nella tua risposta hai separato i destinatari in locali e remoti prima di decidere, hai seguito il ragionamento giusto.

</details>

---

<a id="l13_7"></a>
## 13.7 I tuoi tre numeri

<a id="a-l13-01"></a>
**Attività · A-L13-01** · indirizzo, maschera, gateway del tuo computer

Trova i tre valori del tuo computer e annotali. Sono comandi che **osservano** soltanto.

| Sistema | Comando | Dove guardare |
| --- | --- | --- |
| Windows | `ipconfig` | sotto la scheda in uso: **Indirizzo IPv4**, **Subnet mask**, **Gateway predefinito** |
| macOS | `ipconfig getifaddr en0` per l'indirizzo, `ipconfig getoption en0 subnet_mask` per la maschera, `netstat -rn -f inet` (riga `default`) per il gateway | sostituisci `en0` con la tua scheda se diversa. Se l'indirizzo è impostato a mano, il comando per la maschera può non rispondere: usa `ifconfig en0`, che la scrive in esadecimale dopo `netmask` (`0xffffff00` è 255.255.255.0) |
| Linux | `ip -4 addr` per indirizzo e prefisso; `ip route` (riga `default via`) per il gateway | il prefisso è scritto con la barra, per esempio `/24` |

Poi:

1. scrivi il prefisso corrispondente alla maschera (o la maschera corrispondente al prefisso);
2. calcola l'indirizzo di **rete** con l'AND;
3. controlla che il gateway sia **nella stessa rete**.

<details>
<summary>Che cosa aspettarsi</summary>

In casa trovi quasi sempre una maschera 255.255.255.0 (`/24`), un indirizzo come `192.168.1.x` o `192.168.0.x` e un gateway con lo stesso inizio e un numero basso alla fine, spesso `.1` o `.254`: è il modem-router. La rete si ottiene azzerando l'ultimo ottetto.

Se l'indirizzo comincia per `169.254`, il computer non ha ricevuto una configurazione dalla rete: è il caso misterioso di L14. Se trovi una maschera diversa, come 255.255.254.0, tienila da parte per L15.

</details>

---

<a id="l13_8"></a>
## 13.8 Spiegalo con parole tue

<a id="e-l13-01"></a>
**Spiegalo con parole tue · E-L13-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, perché la stazione di diagnosi stampava ma non andava su Internet. Usa le parole rete, gateway e «direttamente».

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che il computer consegna **direttamente** ciò che è nella sua **rete**, e affida al **gateway** tutto il resto;
- dice che la stampante è nella stessa rete, quindi non serve il gateway;
- spiega che il gateway impostato apparteneva a un'altra rete, quindi irraggiungibile, e che va corretto in `192.168.10.1`.

**Esempio:** «Ogni computer divide le destinazioni in vicine e lontane. Le vicine, quelle della stessa rete dell'ufficio, le raggiunge direttamente: per questo la stampante funzionava. Per le lontane, come i server degli aggiornamenti, deve passare dal gateway, cioè dalla scatoletta del provider. Il fornitore aveva scritto come gateway un indirizzo di un'altra rete, che la stazione di diagnosi non può raggiungere. Ho messo il gateway giusto, 192.168.10.1, e ora esce anche su Internet.»

</details>

---

<a id="l13_r2"></a>
## Riepilogo

- Un indirizzo **IPv4** è un numero di **32 bit**, scritto come **4 ottetti** decimali da 0 a 255 separati da punti.
- L'indirizzo ha una parte di **rete** e una parte di **host**. La **maschera** (fila di 1 seguita da fila di 0) dice dove finisce la rete.
- Il **prefisso** conta gli 1 della maschera: 255.0.0.0 = `/8`, 255.255.0.0 = `/16`, 255.255.255.0 = `/24`.
- **Indirizzo AND maschera = indirizzo di rete.** Ottetto di maschera 255 → copia; 0 → azzera.
- **Decisione dell'host:** destinazione AND **mia** maschera = mia rete? Sì → consegna **diretta**; no → **gateway predefinito**.
- Il gateway deve stare **nella rete** dell'host. Gateway mancante o sbagliato → funziona tutto il locale, niente di remoto.
- Nell'officina: rete `192.168.10.0/24`, gateway `192.168.10.1` (la scatoletta), server del gestionale `192.168.10.10`.

---

<a id="l13_v"></a>
## 13.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L04, L07 e L12. Annota la sicurezza, poi controlla nel paragrafo 13.10.

<a id="v-l13-01"></a>
### V-L13-01 · scelta singola

Quale di queste è una maschera valida?

- **A.** 255.0.255.0
- **B.** 255.255.256.0
- **C.** 255.255.255.0
- **D.** 0.255.255.255

<a id="v-l13-02"></a>
### V-L13-02 · calcolo

Scrivi in notazione con prefisso l'indirizzo `10.4.5.6` con maschera 255.255.0.0, e calcola il suo indirizzo di rete.

<a id="v-l13-03"></a>
### V-L13-03 · scenario

Un host ha `10.1.2.3/8`. Deve raggiungere `10.200.0.1`. Locale o remota? Motiva con l'AND.

<a id="v-l13-04"></a>
### V-L13-04 · trova l'errore

Un PC è configurato con indirizzo `192.168.10.50`, maschera 255.255.255.0, gateway `192.168.20.1`. Il PC raggiunge la stampante ma non Internet. Dov'è l'errore, e come lo correggi?

<a id="v-l13-05"></a>
### V-L13-05 · vero o falso, con motivazione

«Per mandare un documento alla stampante della stessa rete, il PC lo consegna al gateway, che lo gira alla stampante.»

<a id="v-l13-06"></a>
### V-L13-06 · scelta singola

Un host deve mandare un pacchetto a una destinazione remota. Nel frame che esce dalla sua scheda, quale MAC di destinazione mette?

- **A.** Il MAC del destinatario finale.
- **B.** Il MAC del gateway.
- **C.** Il broadcast `ff:ff:ff:ff:ff:ff`.
- **D.** Il proprio MAC.

<a id="v-l13-07"></a>
### V-L13-07 · risposta aperta

Il computer, per decidere se una destinazione è locale, usa la **propria** maschera anche sull'indirizzo del destinatario. Perché non usa quella del destinatario?

<a id="v-l13-08"></a>
### V-L13-08 · ripasso L12 · scenario

PC A (`192.168.10.5/24`) e PC B (`192.168.20.5/24`) sono collegati allo stesso switch, senza router. Il ping fra i due funziona? Che ruolo ha lo switch in questo risultato?

<a id="v-l13-09"></a>
### V-L13-09 · ripasso L04 · calcolo

Scrivi in binario a 8 bit i quattro ottetti dell'indirizzo `172.16.5.9`.

<a id="v-l13-10"></a>
### V-L13-10 · ripasso L07 · scelta singola

In quale PDU, e a quale livello, si trova l'indirizzo IP di destinazione?

- **A.** Nel frame, livello 2
- **B.** Nel pacchetto, livello 3
- **C.** Nel segmento, livello 4
- **D.** Nei bit, livello 1

---

<a id="l13_s"></a>
## 13.10 Soluzioni ragionate

<a id="s-v-l13-01"></a>
### Soluzione V-L13-01

**Risposta corretta: C.**

- **A.** Gli 1 non sono consecutivi: c'è un ottetto di 0 in mezzo.
- **B.** 256 non sta in 8 bit.
- **C.** Corretta: 24 bit a 1 seguiti da 8 bit a 0.
- **D.** Gli 1 devono stare a **sinistra**, non a destra.

<a id="s-v-l13-02"></a>
### Soluzione V-L13-02

**`10.4.5.6/16`**; rete **`10.4.0.0`**: con 255.255.0.0 si copiano i primi due ottetti e si azzerano gli altri.

<a id="s-v-l13-03"></a>
### Soluzione V-L13-03

**Locale.** Con `/8` conta solo il primo ottetto: `10.1.2.3` AND 255.0.0.0 = `10.0.0.0`; `10.200.0.1` AND 255.0.0.0 = `10.0.0.0`. Stessa rete. Gli altri ottetti diversi non contano: sono parte di host.

<a id="s-v-l13-04"></a>
### Soluzione V-L13-04

Il **gateway**: `192.168.20.1` sta nella rete `192.168.20.0`, mentre il PC è in `192.168.10.0`. Il PC non può raggiungerlo direttamente, quindi non esce dalla rete. La stampante funziona perché è locale. Correzione: il gateway della rete, nell'officina **`192.168.10.1`**.

<a id="s-v-l13-05"></a>
### Soluzione V-L13-05

**Falso.** La stampante è nella stessa rete: il PC la raggiunge **direttamente**, mettendo nel frame il MAC della stampante. Il gateway serve solo per le destinazioni di **altre** reti.

<a id="s-v-l13-06"></a>
### Soluzione V-L13-06

**Risposta corretta: B.**

- **A.** Il destinatario finale è in un'altra rete: il suo MAC non serve, e l'host non può conoscerlo.
- **B.** Corretta: il frame va al gateway, mentre l'IP di destinazione nel pacchetto resta quello finale.
- **C.** Il broadcast raggiunge **tutti** i dispositivi della rete locale: serve, per esempio, per chiedere un MAC con ARP. Un pacchetto per un solo host remoto va invece nel frame diretto al gateway.
- **D.** Il proprio MAC è l'**origine**.

<a id="s-v-l13-07"></a>
### Soluzione V-L13-07

Perché **non la conosce**: nel pacchetto c'è solo l'indirizzo IP del destinatario, non la sua maschera. L'host sa soltanto com'è fatta la **sua** rete, e si chiede se il destinatario ci sta dentro. Per questo tutti gli host di una rete devono avere la **stessa** maschera: se uno ha la maschera sbagliata, si fa un'idea sbagliata dei suoi vicini (è il caso del tablet di L15).

<a id="s-v-l13-08"></a>
### Soluzione V-L13-08

**No.** PC A calcola la rete di B con la propria maschera: `192.168.20.0`, diversa dalla sua. Per lui B è **remoto**, e cercherebbe un gateway che non c'è. Lo switch non c'entra: consegnerebbe volentieri i frame, ma i PC non glieli mandano nemmeno, perché la decisione «locale o remota» la prende l'host. È ciò che hai visto in L02, CT-L02-01. Rileggi [12.6 in L12](L12_switch.md#l12_6).

<a id="s-v-l13-09"></a>
### Soluzione V-L13-09

`10101100` . `00010000` . `00000101` . `00001001`

172 = 128 + 32 + 8 + 4; 16 = 16; 5 = 4 + 1; 9 = 8 + 1. Rileggi [4.4 in L04](L04_bit_byte_binario.md#l04_4).

<a id="s-v-l13-10"></a>
### Soluzione V-L13-10

**Risposta corretta: B.**

- **A.** Nel frame ci sono i MAC.
- **B.** Corretta.
- **C.** Nel segmento ci sono le porte (L22).
- **D.** Al livello 1 ci sono solo segnali.

Rileggi [7.6 in L07](L07_protocolli_e_livelli.md#l07_6).

---

<a id="l13_k"></a>
## 13.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L13-01 | Quanti bit ha un indirizzo IPv4, e come si scrive? | 32 bit; 4 ottetti decimali da 0 a 255 separati da punti |
| K-L13-02 | Che cosa fa la maschera? | Separa la parte di rete (bit a 1) dalla parte di host (bit a 0) |
| K-L13-03 | Prefissi di 255.0.0.0, 255.255.0.0, 255.255.255.0? | `/8`, `/16`, `/24` |
| K-L13-04 | Come si ricava l'indirizzo di rete? | Indirizzo AND maschera |
| K-L13-05 | Come decide un host se una destinazione è locale? | Destinazione AND propria maschera = propria rete? |
| K-L13-06 | Dove va un pacchetto per una destinazione remota? | Al gateway predefinito (frame al MAC del gateway, pacchetto con l'IP finale) |
| K-L13-07 | Dove deve stare il gateway? | Nella stessa rete dell'host |
| K-L13-08 | Sintomo tipico di un gateway sbagliato? | Funziona tutto il locale, niente di remoto |

---

<a id="l13_f"></a>
## Fonti della lezione

- J. Postel (a cura di), *Internet Protocol*, RFC 791, 1981: formato dell'indirizzo IPv4.
- R. Braden (a cura di), *Requirements for Internet Hosts — Communication Layers*, RFC 1122, 1989, § 3.3.1: la decisione locale/remota dell'host e il gateway.
- J. Mogul, J. Postel, *Internet Standard Subnetting Procedure*, RFC 950, 1985: maschera di sottorete.
- V. Fuller, T. Li, *CIDR*, RFC 4632, 2006: notazione con il prefisso.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.3.

Gli indirizzi `203.0.113.x` sono riservati alla documentazione (RFC 5737) e stanno per «un server qualsiasi su Internet». I comandi di macOS vanno verificati sulla versione in uso.

---

[← Lezione 12 · Come uno switch impara e inoltra](L12_switch.md) · [Indice](../README.md#indice) · [Lezione 14 · Pubblici, privati e speciali →](L14_indirizzi_speciali.md)
