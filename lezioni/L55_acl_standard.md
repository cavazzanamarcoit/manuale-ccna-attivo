<a id="l55"></a>
# Lezione 55 · ACL standard

*Parte VIII · Difendere la rete*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratorio compreso. La pausa naturale è dopo il paragrafo 55.5. |
| **Ti serve** | Quaderno per le wildcard e Packet Tracer per il laboratorio 55.9. |
| **Prima di questa lezione** | [L34 Come decide un router](L34_router_decide.md#l34) e [L53 Pensare la sicurezza](L53_sicurezza_concetti.md#l53) (segmentazione). Ti aiutano anche [L36](L36_inter_vlan.md#l36) (sottointerfacce) e [45.5 in L45](L45_nat.md#l45_5) (la prima ACL che hai scritto). |
| **Esame CCNA v2.0** | 4.6: configurare e verificare le ACL IPv4. Qui le **standard**; le estese sono in L56. |

**Alla fine di questa lezione saprai:**

1. prevedere il destino di un pacchetto leggendo una ACL: ordine, **prima corrispondenza**, **`deny` implicito**;
2. ricavare una **wildcard** da un prefisso e usare `host` e `any`;
3. scrivere ACL standard **numerate** (1–99, 1300–1999) e **nominate**;
4. scegliere **interfaccia e verso** (`in`, `out`) e dire perché una standard va vicino alla **destinazione**;
5. **modificare** una ACL con i numeri di sequenza e verificarla con i contatori;
6. limitare l'accesso SSH agli apparati con **`access-class`**.

---

<a id="l55_1"></a>
## 55.1 Il problema di oggi: il magazzino non deve vedere l'amministrazione

Venerdì pomeriggio, seconda tappa del piano di Marta (L53). Nella prova di ricognizione, un tablet del magazzino arrivava ovunque: PC dell'ufficio, stampante, server. Le VLAN separano le reti, ma il router le ricollega **senza condizioni**.

> «I tablet li usano in tanti, anche gli stagionali» dice Marta. «Le buste paga stanno sui PC dell'ufficio. Da stasera il magazzino non deve più entrare in quella rete.»
>
> «Tutto il magazzino?» chiede il tecnico. «C'è l'etichettatrice. Prende i dati dal gestionale, che sta in ufficio.»
>
> «Quella deve funzionare.»

Ecco i dati, che conosci già:

| Dispositivo | Indirizzo | VLAN |
| --- | --- | --- |
| rete dell'ufficio | `192.168.10.160/27` | 10 |
| server del gestionale | `192.168.10.170` | 10 |
| PC di Marta (preso dal DHCP) | `192.168.10.175` | 10 |
| rete del magazzino | `192.168.10.192/28` | 20 |
| un tablet (preso dal DHCP) | `192.168.10.195` | 20 |
| etichettatrice | `192.168.10.201` | 20 |

Il tecnico ti lascia la tastiera: «Il punto giusto è il router, perché fra le due VLAN si passa solo da lì. Cominciamo dallo strumento più semplice: una **ACL standard**».

<a id="l55_p"></a>
### Prova a indovinare

<a id="p-l55-01"></a>
**Prova a indovinare · P-L55-01** · *previsione*

Una ACL ha due righe: la prima **permette** la rete del magazzino, la seconda **nega** il tablet `.195`. Arriva un pacchetto dal tablet. Che cosa succede?

- **A.** Passa: decide la prima riga che corrisponde.
- **B.** È scartato: decide l'ultima riga che corrisponde.
- **C.** È scartato: vince la riga più precisa, come nella tabella di routing.
- **D.** È scartato: un `deny` vince sempre su un `permit`.

<a id="p-l55-02"></a>
**Prova a indovinare · P-L55-02** · *previsione*

Il router scarta tutto ciò che **dal magazzino** va verso l'ufficio. Il server del gestionale, in ufficio, apre una connessione TCP verso l'etichettatrice, in magazzino. Le etichette escono?

- **A.** Sì: la connessione parte dall'ufficio, e l'ufficio non è bloccato.
- **B.** Sì: il router riconosce le risposte e le lascia passare.
- **C.** No: le risposte dell'etichettatrice vanno dal magazzino all'ufficio, e sono scartate.
- **D.** No: il router blocca sempre le due direzioni insieme.

Le risposte arriveranno nei paragrafi 55.2 e 55.6.

<a id="l55_r"></a>
### Cosa ti serve già sapere

<a id="r-l55-01"></a>
**Controllo lampo · R-L55-01**

Quali sono la maschera, il primo e l'ultimo indirizzo del blocco `192.168.10.192/28`?

<details>
<summary>Riscontro</summary>

Maschera `255.255.255.240`; blocco da **16** indirizzi, da `192.168.10.192` a `192.168.10.207`. Rileggi [15.2.1 in L15](L15_subnetting_1.md#l15_2_1) e [15.6](L15_subnetting_1.md#l15_6).

</details>

<a id="r-l55-02"></a>
**Controllo lampo · R-L55-02**

Per scegliere dove mandare un pacchetto, quale indirizzo guarda il router: l'origine o la destinazione?

<details>
<summary>Riscontro</summary>

La **destinazione**, cercata nella tabella di routing. Tienilo a mente: la ACL standard di oggi guarda **l'altro** indirizzo. Rileggi [34.2 in L34](L34_router_decide.md#l34_2).

</details>

<a id="r-l55-03"></a>
**Controllo lampo · R-L55-03**

Un tablet della VLAN 20 scrive al server della VLAN 10. Da quale sottointerfaccia di `R1-OFFICINA` entra il pacchetto, e da quale esce?

<details>
<summary>Riscontro</summary>

Entra da `G0/0/1.20` ed esce da `G0/0/1.10`, anche se il cavo è lo stesso. Rileggi [36.3 in L36](L36_inter_vlan.md#l36_3).

</details>

---

<a id="l55_2"></a>
## 55.2 Come il router legge una ACL

Una **ACL** (*Access Control List*, lista di controllo degli accessi) è un elenco di righe. Ogni riga dice **`permit`** (lascia passare) o **`deny`** (scarta), e descrive i pacchetti a cui si applica. Pensa a un portiere con un foglio: legge dall'alto, e appena trova una riga che parla di te fa quello che c'è scritto.

Le regole sono tre, e reggono tutta la lezione:

1. **In ordine.** Le righe si leggono dall'alto in basso.
2. **Prima corrispondenza** (*first match*). La prima riga che corrisponde decide, e il router **smette di leggere**.
3. **`deny` implicito.** Se nessuna riga corrisponde, il pacchetto è **scartato**. In fondo a ogni ACL c'è un «nega tutto il resto» che non si vede.

Una ACL **standard**, il tipo di oggi, descrive i pacchetti con **una sola** informazione: l'**indirizzo IP di origine**. Non sa dove il pacchetto va, né quale servizio porta. Per guardare anche destinazione, protocollo e porta servono le **estese** (L56).

Ecco la risposta a **P-L55-01**: è la **A**. La prima riga parla della rete del magazzino, e il tablet ne fa parte: il router permette e si ferma. La seconda riga non viene **mai** raggiunta. Non conta l'ultima riga (**B**) e non esiste una precedenza del `deny` (**D**). La **C** è la trappola più insidiosa: il «più preciso vince» vale per la **tabella di routing** (L34), non per le ACL. Qui la precisione la garantisci **tu**, mettendo le eccezioni **prima** della regola generale.

<a id="f-l55-01"></a>
**Figura 55.1**

![Tre pacchetti scorrono una ACL di tre righe. Quello con origine 192.168.10.201 è permesso dalla prima riga, quello con origine 192.168.10.195 è scartato dalla seconda, quello con origine 192.168.10.210 è permesso dalla terza. Senza la terza riga, l'ultimo pacchetto sarebbe scartato dal deny implicito.](../figure/L55/F-L55-01.svg)

Il pacchetto scorre le righe dall'alto: la prima che corrisponde decide. Se nessuna corrisponde, lo aspetta il `deny` implicito.

**A che cosa serve una ACL?** La lista, da sola, descrive pacchetti e basta: l'effetto dipende da **dove la usi**.

- Applicata a un'**interfaccia**, filtra: `permit` passa, `deny` scarta. È il lavoro di oggi.
- Usata dal **NAT** (L45), sceglie chi tradurre: lì un pacchetto «negato» **non** viene scartato, solo non tradotto.
- Applicata alle **linee VTY**, decide chi può collegarsi all'apparato (55.8).

<a id="q-l55-01"></a>
**Ferma e prova · Q-L55-01** · *scelta singola*

Una ACL applicata a un'interfaccia contiene una sola riga: `deny 192.168.10.192 0.0.0.15` (la rete del magazzino). Che cosa succede a un pacchetto con origine `192.168.10.210`, in officina?

- **A.** Passa: la riga riguarda solo il magazzino.
- **B.** È scartato dal `deny` implicito.
- **C.** È scartato dalla riga scritta.
- **D.** Passa: una ACL senza `permit` non ha effetto.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** È vero che la riga non lo riguarda, ma dopo l'ultima riga c'è il `deny` implicito.
- **B.** Corretta: nessuna riga corrisponde, quindi è scartato. Una ACL di soli `deny` blocca **tutto**.
- **C.** `.210` è fuori dal blocco `.192`–`.207`.
- **D.** L'effetto c'è, ed è il massimo possibile: non passa più niente.

</details>

> **Errore tipico · Dimenticare `permit any`.** Se vuoi bloccare **qualcuno** e lasciar passare gli altri, l'ultima riga deve essere `permit any`. Se invece vuoi ammettere **solo qualcuno**, bastano i `permit`: al resto pensa il `deny` implicito. Prima di scrivere, chiediti quale dei due mestieri fa la tua ACL.

---

<a id="l55_3"></a>
## 55.3 La wildcard: quali bit contano

Per dire «tutta la rete del magazzino» in una riga sola serve un indirizzo più una **wildcard** (*wildcard mask*). L'hai già usata con OSPF (L39) e con il NAT (L45). Si legge bit per bit:

- **0** = questo bit **deve coincidere**;
- **1** = questo bit **non conta**.

Guarda l'ultimo ottetto di `192.168.10.192 0.0.0.15`. I primi tre ottetti della wildcard sono `0`: devono coincidere tutti.

| | Ultimo ottetto in binario |
| --- | --- |
| indirizzo della riga, 192 | `1100 0000` |
| wildcard, 15 | `0000 1111` |
| che cosa deve coincidere | `1100 ----` |
| il tablet, 195 | `1100 0011` → corrisponde |
| la stazione di diagnosi, 210 | `1101 0010` → non corrisponde (quarto bit diverso) |

**Dal prefisso alla wildcard.** Per un blocco intero la wildcard è la maschera capovolta, e il conto è una sottrazione, ottetto per ottetto: **255 meno la maschera**. Per un /28: 255 − 240 = **15**. C'è anche un controllo veloce, per i prefissi da /24 in su: l'ultimo ottetto della wildcard è la **dimensione del blocco meno 1** (16 − 1 = 15).

<a id="t-l55-01"></a>
**Tabella 55.1 · T-L55-01** · prefissi, maschere e wildcard

| Prefisso | Maschera | Wildcard | Nell'officina |
| --- | --- | --- | --- |
| /32 | `255.255.255.255` | `0.0.0.0` | un solo indirizzo |
| /30 | `255.255.255.252` | `0.0.0.3` | collegamento con la carrozzeria `192.168.10.240` |
| /28 | `255.255.255.240` | `0.0.0.15` | magazzino `192.168.10.192`, gestione `192.168.10.224` |
| /27 | `255.255.255.224` | `0.0.0.31` | ufficio `192.168.10.160` |
| /26 | `255.255.255.192` | `0.0.0.63` | voce `192.168.11.0` |
| /25 | `255.255.255.128` | `0.0.0.127` | ospiti `192.168.10.0` |
| /24 | `255.255.255.0` | `0.0.0.255` | tutta `192.168.10.0` |
| /20 | `255.255.240.0` | `0.0.15.255` | — |
| /0 | `0.0.0.0` | `255.255.255.255` | qualunque indirizzo |

**Due abbreviazioni** per i casi estremi:

- `host 192.168.10.201` vale `192.168.10.201 0.0.0.0`: **un** indirizzo, tutti i bit contano;
- `any` vale `0.0.0.0 255.255.255.255`: **qualunque** indirizzo, nessun bit conta.

<a id="es-l55-01"></a>
**Esempio svolto · ES-L55-01** · da una richiesta a una coppia indirizzo-wildcard

«Scegli gli indirizzi da `172.16.32.0` a `172.16.47.255`.»

1. **Quali ottetti sono fissi?** I primi due: `172.16`. Wildcard `0.0` per loro.
2. **Il terzo ottetto** va da 32 a 47: sono 16 valori, e 32 è multiplo di 16. È un blocco valido; wildcard 16 − 1 = **15**.
3. **Il quarto** va da 0 a 255: non conta, wildcard **255**.
4. Risultato: `172.16.32.0 0.0.15.255`, cioè la rete `172.16.32.0/20`. Controllo: 32 + 15 = 47. Giusto.

**Il ragionamento in breve:** la wildcard si **somma** all'indirizzo di partenza e dà l'ultimo indirizzo del blocco. È la prova più rapida che puoi fare a mente, purché l'inizio sia un inizio di blocco.

<a id="cg-l55-01"></a>
**Caso guidato · CG-L55-01** · tre wildcard

Completa.

1. L'ufficio, `192.168.10.160/27`: wildcard 255 − 224 = **____**; ultimo indirizzo 160 + **____** = **____**.
2. La prima metà della VLAN 30, da `192.168.10.208` a `.215`: **____** indirizzi, quindi wildcard `0.0.0.`**____**.
3. La rete `10.4.8.0/21`: maschera `255.255.248.0`, wildcard **____**; ultimo indirizzo **____**.

<details>
<summary>Riscontro</summary>

1. **31**; 160 + **31** = **191**. La coppia è `192.168.10.160 0.0.0.31`.
2. **8** indirizzi, wildcard `0.0.0.`**7** (è un /29).
3. 255 − 248 = 7, quindi **`0.0.7.255`**; 8 + 7 = 15, ultimo indirizzo **`10.4.15.255`**.

</details>

> **Errore tipico · La maschera al posto della wildcard.** `deny 192.168.10.192 255.255.255.240` non indica il magazzino. Letta come wildcard, `255.255.255.240` dice: i primi tre ottetti non contano, e dell'ultimo devono coincidere solo gli ultimi quattro bit, che devono valere `0000`. Corrispondono quindi gli indirizzi **di qualunque rete** che finiscono per 0, 16, 32, 48… 240. Il tablet `.195` **non** corrisponde. IOS accetta la riga e spesso la mostra riscritta come `0.0.0.0, wildcard bits 255.255.255.240`: se vedi una wildcard che comincia per 255 e non è `any`, fermati.

> **Sotto il cofano · Wildcard «bucate».** Nella wildcard gli 1 possono anche non essere tutti in fondo. `192.168.10.0 0.0.0.254`, per esempio, lascia contare solo l'ultimo bit: sceglie gli indirizzi **pari** della rete. È lecito ma raro, perché poco leggibile. Se incontri una wildcard strana, scrivila in binario e cerca gli zeri.

<a id="q-l55-02"></a>
**Ferma e prova · Q-L55-02** · *scelta singola*

Quale riga nega **soltanto** gli ospiti, e **tutti** gli ospiti, `192.168.10.0/25`?

- **A.** `deny 192.168.10.0 255.255.255.128`
- **B.** `deny 192.168.10.0 0.0.0.255`
- **C.** `deny 192.168.10.0 0.0.0.127`
- **D.** `deny 192.168.10.0 0.0.0.128`

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** È la **maschera**, non la wildcard.
- **B.** È la wildcard di una /24: negherebbe anche ufficio, magazzino, officina e gestione.
- **C.** Corretta: 255 − 128 = 127, da `.0` a `.127`.
- **D.** Hai usato la dimensione del blocco senza togliere 1. In binario 128 è `1000 0000`: corrispondono solo `.0` e `.128`.

</details>

---

<a id="l55_4"></a>
## 55.4 Scriverla: numerate e nominate

**Numerata.** Il numero dice a IOS di che tipo è la lista: per le standard **1–99** e **1300–1999**. Ogni riga ripete il numero, e si aggiunge **in fondo** alle precedenti.

```text
R1-OFFICINA(config)# access-list 50 remark Esempio: magazzino bloccato
R1-OFFICINA(config)# access-list 50 deny 192.168.10.192 0.0.0.15
R1-OFFICINA(config)# access-list 50 permit any
```

**Nominata.** Si dà un nome, e si entra in una modalità dedicata, `(config-std-nacl)#`:

```text
R1-OFFICINA(config)# ip access-list standard PROVA
R1-OFFICINA(config-std-nacl)# remark Esempio: magazzino bloccato
R1-OFFICINA(config-std-nacl)# deny 192.168.10.192 0.0.0.15
R1-OFFICINA(config-std-nacl)# permit any
```

`remark` è un commento: il router lo ignora, il collega che leggerà fra due anni no. Se in una standard scrivi un indirizzo **senza** wildcard, IOS lo intende come un host solo: `deny 192.168.10.195` e `deny host 192.168.10.195` sono uguali.

<a id="t-l55-02"></a>
**Tabella 55.2 · T-L55-02** · numerate e nominate

| | Numerata | Nominata |
| --- | --- | --- |
| Si crea con | `access-list 50 …` | `ip access-list standard NOME` |
| Identificativo | 1–99 o 1300–1999 | un nome, da riscrivere sempre identico, maiuscole comprese |
| Dice a che cosa serve | no | sì, se il nome è scelto bene |
| Modifica di una riga | dalla modalità delle nominate: `ip access-list standard 50` | `ip access-list standard NOME` |

Per il router le due forme valgono lo stesso. In officina due ACL numerate esistono già: la **1** è il selettore del NAT (L45), la **10** dice chi può interrogare gli apparati con SNMP (L47). **Non toccarle**: una riga in più finirebbe in fondo a una lista che fa un altro mestiere. Per i filtri userete i nomi. I numeri **100–199** e **2000–2699** sono delle estese: li vedrai in L56.

<a id="q-l55-03"></a>
**Ferma e prova · Q-L55-03** · *scelta multipla (più risposte giuste)*

Quali affermazioni sono vere? Seleziona tutte le risposte corrette.

- **A.** `access-list 1350 permit any` crea una ACL standard.
- **B.** Una ACL standard può controllare la porta di destinazione.
- **C.** In una standard, `permit 192.168.10.170` e `permit 192.168.10.170 0.0.0.0` hanno lo stesso effetto.
- **D.** Una ACL nominata controlla più informazioni di una numerata dello stesso tipo.
- **E.** Il numero 150 indica una ACL estesa.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta: 1300–1999 è il secondo intervallo delle standard.
- **B.** Una standard vede solo l'**origine**; le porte sono delle estese.
- **C.** Corretta: senza wildcard, in una standard, si intende un host solo.
- **D.** Cambiano nome e comodità, non ciò che sanno controllare.
- **E.** Corretta: 100–199 è delle estese.

</details>

---

<a id="l55_5"></a>
## 55.5 Applicarla: in che verso e dove

Finché non la applichi, una ACL non filtra niente. Su un'interfaccia il comando è `ip access-group`, con il **verso** visto **dal router**:

- **`in`**: controlla i pacchetti che **entrano** nel router da quell'interfaccia, prima dell'instradamento;
- **`out`**: controlla i pacchetti che **escono** dal router da quell'interfaccia, dopo l'instradamento.

Il trucco è metterti **dentro** il router e guardare fuori. Un pacchetto dal tablet al server entra dalla `.20` (`in`) ed esce dalla `.10` (`out`).

Tre regole d'uso:

- **una sola** ACL IPv4 per interfaccia e per verso: se ne applichi un'altra nello stesso verso, sostituisce la prima;
- una ACL in **uscita** non controlla i pacchetti **generati dal router stesso** (i suoi ping, gli Hello di HSRP, le risposte del suo server DHCP);
- il controllo avviene **sul router**: due PC della **stessa** VLAN si parlano attraverso lo switch, e la ACL del router non li vede.

**Dove metterla?** Una standard conosce solo l'**origine**. Se la metti vicino al magazzino, il magazzino resta bloccato verso **tutto**. Devi quindi aspettare che il pacchetto sia **vicino alla destinazione** da proteggere: lì resta da filtrare solo ciò che va proprio lì.

> **All'esame.** La regola classica: ACL **standard** vicino alla **destinazione**; ACL **estesa** vicino all'**origine** (L56). La prima non per scelta, ma per miopia: vede solo da dove vieni.

<a id="es-l55-02"></a>
**Esempio svolto · ES-L55-02** · stessa ACL, due posti diversi

La lista `deny 192.168.10.192 0.0.0.15` + `permit any`, applicata in due punti di `R1-OFFICINA`:

| Il tablet `.195` va verso… | In ingresso su `.20` (vicino all'origine) | In uscita su `.10` (vicino alla destinazione) |
| --- | --- | --- |
| il PC di Marta, `.175` | scartato | scartato |
| un sito su Internet, `203.0.113.80` | **scartato** | passa: non esce dalla `.10` |
| la stazione di diagnosi in officina, `.210` | **scartato** | passa: non esce dalla `.10` |

Al centro hai bloccato l'ufficio, ma anche Internet e tutto il resto. A destra solo l'ufficio. **La lista è identica: cambia solo il posto.**

**Il ragionamento in breve:** «vicino alla destinazione» vuol dire **in uscita** dall'interfaccia che porta alla rete da proteggere: qui `G0/0/1.10`, `out`.

<a id="f-l55-02"></a>
**Figura 55.2**

![Il router con il magazzino a sinistra e, a destra, ufficio, officina e Internet. La ACL è un cancello in uscita verso l'ufficio: ferma il tablet e lascia passare l'etichettatrice. Verso officina e Internet il tablet passa senza incontrare cancelli.](../figure/L55/F-L55-02.svg)

Il tablet entra dalla sottointerfaccia .20 ed esce verso l'ufficio dalla .10: la ACL standard sta in uscita sulla .10, e il resto del traffico del magazzino non la incontra.

<a id="q-l55-04"></a>
**Ferma e prova · Q-L55-04** · *scelta singola*

Immagina una rete senza altri filtri. Vuoi che gli **ospiti** (VLAN 40) non raggiungano la rete di **gestione** (VLAN 99), ma navighino su Internet. Hai una ACL standard che nega gli ospiti e permette il resto. Dove la applichi?

- **A.** `G0/0/1.40`, `in`
- **B.** `G0/0/1.40`, `out`
- **C.** `G0/0/1.99`, `in`
- **D.** `G0/0/1.99`, `out`

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** È vicino all'origine: gli ospiti perderebbero anche Internet.
- **B.** In uscita verso gli ospiti passano pacchetti con origine **altrove**: la riga `deny` non corrisponde.
- **C.** In ingresso sulla `.99` entrano i pacchetti **della gestione**, non quelli degli ospiti.
- **D.** Corretta: in uscita verso la rete da proteggere, vicino alla destinazione.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, ripeti le tre regole di lettura e spiega in una frase perché una standard va vicino alla destinazione.

---

<a id="l55_6"></a>
## 55.6 La ACL dell'ufficio

Ora hai tutto. Torniamo al venerdì pomeriggio.

**Prima idea.** Nega il magazzino, permetti gli altri, in uscita sulla `.10`. Prima di applicarla, il tecnico ti ferma: «E l'etichettatrice?».

Ecco la risposta a **P-L55-02**: è la **C**. Il server `.170` apre la connessione, e il suo SYN esce tranquillo verso il magazzino. Ma l'etichettatrice deve **rispondere**: il suo SYN + ACK ha origine `.201`, deve uscire dalla `.10` e viene scartato. La connessione non si apre mai. Non basta che a parlare per primo sia l'ufficio (**A**), perché ogni conversazione ha bisogno dei **due versi**. Il router non riconosce le risposte da solo (**B**): questa ACL controlla ogni pacchetto per conto suo, senza memoria (*stateless*); a ricordare le conversazioni sono i firewall *stateful* (L73). E non blocca le due direzioni insieme (**D**): blocca solo il verso in cui l'hai applicata. È bastato perdere **un** verso.

**La ACL giusta** ammette l'etichettatrice prima di negare il resto del magazzino:

```text
R1-OFFICINA(config)# ip access-list standard PROTEGGI-UFFICIO
R1-OFFICINA(config-std-nacl)# remark Etichettatrice: riceve i dati dal gestionale
R1-OFFICINA(config-std-nacl)# permit host 192.168.10.201
R1-OFFICINA(config-std-nacl)# remark Il resto del magazzino non entra in ufficio
R1-OFFICINA(config-std-nacl)# deny 192.168.10.192 0.0.0.15
R1-OFFICINA(config-std-nacl)# permit any
R1-OFFICINA(config-std-nacl)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.10
R1-OFFICINA(config-subif)# ip access-group PROTEGGI-UFFICIO out
R1-OFFICINA(config-subif)# end
```

Perché questo ordine? L'etichettatrice **fa parte** di `192.168.10.192/28`: se il `deny` venisse prima, la sua riga non verrebbe mai raggiunta. **Prima l'eccezione, poi la regola, poi tutti gli altri.**

**La prova a tavolino.** Prima di applicare una ACL, falla girare sulla carta con i flussi che contano. Qui le righe hanno i numeri 10, 20 e 30, quelli che IOS assegna di solito. Per ogni flusso chiediti: il pacchetto di **andata** incontra la ACL? E quello di **ritorno**?

<a id="t-l55-03"></a>
**Tabella 55.3 · T-L55-03** · i flussi dell'officina e `PROTEGGI-UFFICIO`

| Chi apre → verso chi | Andata | Ritorno | Funziona? |
| --- | --- | --- | --- |
| tablet `.195` → PC di Marta `.175` | riga 20, **scartato** | — | **no** (voluto) |
| tablet `.195` → gestionale `.170` | riga 20, **scartato** | — | **no** (limite, vedi sotto) |
| gestionale `.170` → etichettatrice `.201` | nessuna ACL: esce dalla `.20` | riga 10, passa | **sì** |
| PC di Marta `.175` → tablet `.195` | nessuna ACL: esce dalla `.20` | riga 20, **scartato** | **no** (effetto collaterale) |
| tablet `.195` → Internet | nessuna ACL | nessuna ACL | **sì** |
| stazione di diagnosi `.210` → gestionale `.170` | riga 30, passa | nessuna ACL | **sì** |
| PC di Marta `.175` → Internet | nessuna ACL | origine su Internet: riga 30, passa | **sì** |

L'ultima riga merita uno sguardo: anche le **risposte** da Internet escono dalla `.10`. Senza `permit any`, l'ufficio sarebbe rimasto senza Internet.

**Il limite.** Guarda la seconda riga della tabella. I tablet non raggiungono più **nemmeno il gestionale**, e qui non c'è rimedio: per dire «il tablet sì, ma solo verso `.170`» dovresti nominare la **destinazione**, e una standard non la vede. Puoi ammettere un dispositivo verso **tutto** l'ufficio, come l'etichettatrice, o verso **niente**.

Lo dici a Marta **prima** di applicarla. Lei ci pensa un attimo:

> «Stasera si chiude. Le buste paga mi preoccupano più degli scarichi di magazzino: applicala, e lunedì trovate il modo di ridare il gestionale ai tablet. A Giorgio lo dico io.»

Se ne dimenticherà, e il modo lo troverai in L56.

> **Nel mondo reale · Due router e due protocolli.** In officina i gateway sono condivisi da `R1-OFFICINA` e `R2-OFFICINA` con HSRP ([42.4 in L42](L42_hsrp_vrrp.md#l42_4)). Se la ACL sta solo su R1, il giorno in cui R1 si guasta il filtro sparisce: la configuri subito, **identica**, anche su `R2-OFFICINA`, sulla sua `G0/0/1.10`. Gli Hello che i due router si scambiano non ne risentono: ognuno **genera** i propri (e in uscita la ACL non li vede) e riceve quelli dell'altro in **ingresso**. Secondo buco: da L36 nelle VLAN c'è anche **IPv6**, e una ACL IPv4 non lo vede. Serve una ACL IPv6 gemella: la scriverai in [56.8](L56_acl_estese.md#l56_8).

> **Sotto il cofano · E se filtrassimo le risposte?** Un'astuzia: applicare in uscita sulla `.20`, verso il magazzino, una standard che ammette l'origine `.170` e nega il resto dell'ufficio. I tablet userebbero il gestionale e non riceverebbero risposta dai PC. Fa fallire le connessioni, ma i pacchetti dei tablet **arrivano** comunque ai PC dell'ufficio: un programma ostile che non ha bisogno di risposta passerebbe. Per proteggere una rete si ferma il traffico **che entra**, non le risposte.

<a id="q-l55-05"></a>
**Ferma e prova · Q-L55-05** · *trova l'errore*

Su un apparato di prova un collega scrive la stessa ACL così:

```text
10 deny 192.168.10.192 0.0.0.15
20 permit host 192.168.10.201
30 permit any
```

L'etichettatrice funziona? Perché?

<details>
<summary>Riscontro</summary>

**No.** `.201` sta nel blocco `.192`–`.207`: corrisponde alla riga 10 ed è scartato, e la riga 20 non viene mai raggiunta. L'eccezione va **prima** della regola generale.

Alcune versioni di IOS ti aiutano: in una ACL **standard** rifiutano un host già compreso in una riga precedente, con un messaggio d'errore. Altre versioni, o Packet Tracer, possono accettarlo in silenzio: non contarci.

</details>

---

<a id="l55_7"></a>
## 55.7 Verificarla e modificarla

**Che cosa c'è, e quanto lavora.** Un'ora dopo:

```text
R1-OFFICINA# show access-lists PROTEGGI-UFFICIO
Standard IP access list PROTEGGI-UFFICIO
    10 permit 192.168.10.201 (326 matches)
    20 deny   192.168.10.192, wildcard bits 0.0.0.15 (87 matches)
    30 permit any (41873 matches)
```

- Il numero a sinistra è il **numero di sequenza**: se non lo scrivi tu, IOS parte da 10 e va di dieci in dieci. Prima di togliere o inserire una riga leggi i numeri sul **tuo** apparato: con i `remark` in mezzo, in qualche versione potrebbero non essere questi.
- Il numero fra parentesi è il **contatore** dei pacchetti che quella riga ha deciso.
- I `remark` cercali in `show running-config`: qui contano le righe che filtrano.
- Il `deny` **implicito** non compare e non ha un contatore. Se ti interessa contarlo, in una ACL senza `permit any` scrivi un `deny any` esplicito in fondo.

Gli 87 pacchetti della riga 20 vengono dal magazzino e andavano verso l'ufficio: sono i tentativi dei tablet, ma anche le loro **risposte** a chi li cerca dall'ufficio. Se quel contatore restasse a zero mentre un tablet prova, la ACL sarebbe nel posto sbagliato, nel verso sbagliato o su un altro router. `clear access-list counters PROTEGGI-UFFICIO` azzera i contatori prima di una prova.

**Dove è applicata.** `show access-lists` **non** lo dice. Serve `show ip interface` (output abbreviato):

```text
R1-OFFICINA# show ip interface GigabitEthernet0/0/1.10
GigabitEthernet0/0/1.10 is up, line protocol is up
  Internet address is 192.168.10.189/27
  …
  Outgoing access list is PROTEGGI-UFFICIO
  …
  Inbound  access list is not set
  …
```

(`.189` è l'indirizzo reale di R1 nella VLAN 10; `.161` è quello virtuale di HSRP, L42.)

<a id="es-l55-03"></a>
**Esempio svolto · ES-L55-03** · aggiungere e togliere una riga

Il tecnico deve provare il gestionale da un tablet di servizio con indirizzo fisso `192.168.10.194`, per un'ora. In fondo alla lista la riga sarebbe inutile. I numeri di sequenza, di dieci in dieci, lasciano spazio apposta:

```text
R1-OFFICINA(config)# ip access-list standard PROTEGGI-UFFICIO
R1-OFFICINA(config-std-nacl)# 15 permit host 192.168.10.194
R1-OFFICINA(config-std-nacl)# do show access-lists PROTEGGI-UFFICIO
Standard IP access list PROTEGGI-UFFICIO
    10 permit 192.168.10.201 (326 matches)
    15 permit 192.168.10.194
    20 deny   192.168.10.192, wildcard bits 0.0.0.15 (87 matches)
    30 permit any (41902 matches)
```

Finita la prova, si toglie **solo** quella riga: `no 15`.

**Il ragionamento in breve:** numero più basso del `deny` = prima del `deny`. Le modifiche valgono **subito**, senza riapplicare la ACL.

Se lo spazio fra i numeri finisce, `ip access-list resequence PROTEGGI-UFFICIO 10 10` rinumera da 10 a passi di 10 (Packet Tracer può non averlo).

> **Errore tipico · `no access-list 50 …`.** Con la sintassi delle numerate, `no access-list 50 deny 192.168.10.192 0.0.0.15` **non** toglie una riga: cancella la ACL **intera**. Per modificare una numerata usa la modalità delle nominate: `ip access-list standard 50`, poi `no 20`.

> **Sotto il cofano · Due sorprese.** In una ACL standard IOS può mostrare le righe dei singoli host in un ordine diverso da quello dei numeri: è un'ottimizzazione interna e **non** cambia il risultato. E se applichi a un'interfaccia una ACL che **non esiste**, per esempio con il nome scritto male, il traffico passa tutto, senza avvisi.

<a id="q-l55-06"></a>
**Ferma e prova · Q-L55-06** · *lettura di un output*

In una prova di laboratorio l'etichettatrice è ferma. Sul router leggi:

```text
Standard IP access list PROTEGGI-UFFICIO
    10 permit 192.168.10.210
    20 deny   192.168.10.192, wildcard bits 0.0.0.15 (54 matches)
    30 permit any (9120 matches)
```

Qual è la causa più probabile?

- **A.** La riga 10 ammette l'indirizzo sbagliato.
- **B.** Manca un `deny any` in fondo alla lista.
- **C.** La wildcard della riga 20 è troppo piccola.
- **D.** La ACL non è applicata a nessuna interfaccia.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: l'etichettatrice è `.201`. `.210` era il suo indirizzo prima della migrazione di L37, e ora è della stazione di diagnosi. La riga 10 non ha contatore, quindi non ha mai deciso niente; le risposte di `.201` cadono nella 20. Rimedio: `no 10`, poi `10 permit host 192.168.10.201`.
- **B.** Dopo `permit any` un `deny any` non verrebbe mai raggiunto, e non aiuterebbe certo a far passare l'etichettatrice.
- **C.** `0.0.0.15` copre esattamente `.192`–`.207`, la VLAN 20.
- **D.** I contatori crescono: la ACL è applicata e lavora.

</details>

---

<a id="l55_8"></a>
## 55.8 Chi può aprire una sessione SSH: `access-class`

In L53 dal tablet rispondeva anche la rete di gestione. SSH (L25) e AAA (L54) chiedono nome e password, ma a chi non ha motivo di collegarsi è meglio non far vedere nemmeno la richiesta. È la difesa in profondità.

Potresti filtrare sulle interfacce, ma un router ha **un indirizzo per ogni interfaccia**, e su ognuno risponde a SSH. Più semplice mettere il controllo sulla porta comune: le **linee VTY**. La ACL è la stessa di sempre; cambia il comando che la applica.

```text
R1-OFFICINA(config)# ip access-list standard GESTIONE-VTY
R1-OFFICINA(config-std-nacl)# remark Solo la VLAN 99 apre sessioni SSH
R1-OFFICINA(config-std-nacl)# permit 192.168.10.224 0.0.0.15
R1-OFFICINA(config-std-nacl)# exit
R1-OFFICINA(config)# line vty 0 15
R1-OFFICINA(config-line)# access-class GESTIONE-VTY in
```

- **`access-class`** si usa sulle **linee**; `ip access-group` sulle **interfacce**.
- Qui la ACL è **nominata**: i router con IOS XE 17 lo accettano. Alcune guide, per esempio quella dei Catalyst 9300, ammettono sulle linee solo ACL **numerate**: se lo switch rifiuta il nome, scrivi la stessa riga in una ACL da 1 a 99.
- **`in`**: le connessioni che arrivano **a questo apparato**.
- Una sola riga `permit`, perché qui il mestiere è «ammetti solo loro»: al resto pensa il `deny` implicito. Entrano `SRV-GESTIONE` (`.234`) e il portatile del consulente (`.235`, L54).
- Vale per **tutte** le linee: se ne dimentichi alcune (`0 4` sì, `5 15` no), l'accesso resta aperto da quelle.

Lo stesso blocco va su ogni apparato: switch, `R2-OFFICINA` e `R-CARROZZERIA`.

**E voi, da dove entrate?** Da oggi non basta più un PC qualunque dell'officina. Le strade sono tre: `SRV-GESTIONE`, sulla Fa0/9 di `SW1-UFFICIO`, sempre in VLAN 99; la **porta di servizio** Fa0/22 dello stesso switch, di norma in VLAN 998 e spenta (L29), che riaprite in VLAN 99 per il portatile del tecnico o del consulente solo per il tempo che serve; la console, sempre. Così è decisa anche la domanda rimasta aperta in [29.8 in L29](L29_bordo_rete.md#l29_8).

**Manca IPv6.** `access-class` controlla solo le connessioni IPv4, e `R1-OFFICINA` ha anche indirizzi IPv6 (L36). Serve un secondo comando, con una ACL IPv6: lo aggiungerai in [56.8](L56_acl_estese.md#l56_8).

> **Errore tipico · Chiudersi fuori, di nuovo.** Se scrivi `access-class` da un PC che la ACL **non** ammette, la prossima connessione viene rifiutata. La sessione già aperta può continuare a funzionare e farti credere che vada tutto bene: il controllo si fa quando la connessione arriva. Come in L54: tieni aperta la prima sessione, provane una seconda, e solo dopo salva. La console non passa dalle VTY e resta la via di riserva.

<a id="q-l55-07"></a>
**Ferma e prova · Q-L55-07** · *scelta singola*

Con `GESTIONE-VTY` applicata alle linee VTY di `R1-OFFICINA`, Marta dal suo PC (`192.168.10.175`) prova due cose: un ping al router e un SSH verso il router. Che cosa succede?

- **A.** Funzionano entrambi.
- **B.** Il ping fallisce; l'SSH chiede la password.
- **C.** Il ping risponde; l'SSH è rifiutato.
- **D.** Falliscono entrambi.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** `.175` non è nella rete `.224`–`.239`: l'SSH non passa.
- **B.** È il contrario.
- **C.** Corretta: `access-class` controlla solo le connessioni verso le **linee VTY**. Il ping non le usa.
- **D.** Per bloccare anche il ping servirebbe una ACL sull'interfaccia.

</details>

---

<a id="l55_9"></a>
## 55.9 Laboratorio: chiudere la porta giusta

<a id="a-l55-01"></a>
**Attività · A-L55-01** · `PROTEGGI-UFFICIO` in Packet Tracer

Apri la rete di L54, o quella di L53, e salvala come `L55_acl_standard.pkt`: `R1-OFFICINA` (ISR4331) collegato in trunk a `SW1-UFFICIO` (2960), senza R2 e senza HSRP. I gateway sono quindi sulle sottointerfacce: `.161` (VLAN 10), `.193` (VLAN 20), `.225` (VLAN 99). Ci sono il gestionale `.170` e il PC di Marta `.175` (VLAN 10); `TABLET-MAG` `.195` e l'etichettatrice `.201` (VLAN 20, due PC-PT); `SRV-GESTIONE` `.234` e `PORTATILE-CONS` `.235` (VLAN 99). Tutti gli indirizzi sono `192.168.10.x`.

1. **Prima della ACL.** Prova tutti i ping del punto 3: devono riuscire. Se no, sistema prima VLAN e trunk (L36). Ripetili finché non si perde più niente per l'ARP.
2. Sul router crea `PROTEGGI-UFFICIO` con le tre righe di 55.6 e applicala **in uscita** su `G0/0/1.10`.
3. Prevedi l'esito di questi ping, scrivilo, poi lanciali, **una volta ciascuno**: (a) tablet → `.175`; (b) tablet → `.170`; (c) tablet → `.234`; (d) gestionale → `.201`; (e) PC di Marta → `.195`; (f) `SRV-GESTIONE` → `.175`.
4. `show access-lists` e `show ip interface GigabitEthernet0/0/1.10`. Quali righe hanno contato i tuoi ping? Quanti pacchetti ciascuna?
5. **Il posto sbagliato.** Togli la ACL dalla `.10` (`no ip access-group PROTEGGI-UFFICIO out`) e mettila in ingresso sulla `.20`. Ripeti (c). Poi rimetti tutto come al punto 2.

<details>
<summary>Che cosa aspettarsi</summary>

Punto 3: falliscono **(a)**, **(b)**, **(e)**. Riescono **(c)** (non esce dalla `.10`), **(d)** (la risposta di `.201` passa dalla riga 10) e **(f)** (riga 30). In (a) e (b), invece di *Request timed out*, il tablet può leggere un avviso del gateway, *Destination host unreachable*: il router avvisa il mittente del pacchetto scartato. In (e) il PC di Marta vede solo *Request timed out*, perché il suo ping è **arrivato** e a essere scartata è la risposta.

Punto 4: un ping di un PC manda 4 richieste. Riga 10: **4** (le risposte di d). Riga 20: **12** (le richieste di a e b, le risposte di e). Riga 30: **4** (le richieste di f). Se hai ripetuto le prove i numeri sono più alti. Packet Tracer scrive `(4 match(es))` e può mostrare `permit host 192.168.10.201`.

Punto 5: ora fallisce anche **(c)**. Vicino all'origine, il tablet è bloccato verso **tutto**: è ES-L55-02 dal vivo.

</details>

<a id="a-l55-02"></a>
**Attività · A-L55-02** · proteggere le VTY, senza istruzioni

Nello stesso file SSH è già attivo sul router (utente `tecnico`, password d'esempio `Esempio-Solo-Lab-3`). Fai in modo che solo la VLAN 99 possa aprire sessioni SSH verso `R1-OFFICINA`, lasciando funzionare i ping verso il router da tutte le VLAN. Dimostralo con due prove che riescono e due che falliscono.

<details>
<summary>Che cosa aspettarsi</summary>

Una ACL standard con il solo `permit 192.168.10.224 0.0.0.15` e `access-class … in` su tutte le linee VTY. Riescono: `ssh -l tecnico 192.168.10.225` da `PORTATILE-CONS`; un ping al router dal tablet. Falliscono: `ssh -l tecnico 192.168.10.193` dal tablet e `ssh -l tecnico 192.168.10.161` dal PC di Marta, con un messaggio di connessione rifiutata o chiusa. Prova anche, dal tablet, `192.168.10.225`: fallisce lo stesso. L'indirizzo del router che usi non conta: conta **da dove** arrivi.

</details>

<a id="ct-l55-01"></a>
**Caso tuo · CT-L55-01** · gli ospiti fuori da tutto

Marta vuole che i clienti del Wi-Fi (VLAN 40, `192.168.10.0/25`) navighino su Internet ma non raggiungano ufficio, magazzino, officina e gestione (VLAN 10, 20, 30, 99). Ci pensa già il filtro provvisorio messo dal tecnico in L50, che sostituirai in L56. Qui, come esercizio sulla carta, ottieni lo stesso risultato con sole ACL standard.

1. Quali sottointerfacce devi usare, e in che verso?
2. Sulla `.10` c'è già `PROTEGGI-UFFICIO`. Che cosa fai? Scrivi i comandi.
3. Scrivi la ACL per le altre tre VLAN e applicala.
4. Che cosa ti convince che qui una standard non sia lo strumento migliore?

<details>
<summary>Soluzione</summary>

1. Vicino a ciascuna destinazione: **in uscita** su `.10`, `.20`, `.30` e `.99`. In ingresso sulla `.40` gli ospiti perderebbero Internet.
2. C'è posto per **una** ACL per verso: applicarne una nuova toglierebbe la protezione dal magazzino. Si **aggiunge una riga** a quella esistente, prima di `permit any`:

```text
ip access-list standard PROTEGGI-UFFICIO
 25 deny 192.168.10.0 0.0.0.127
```

3. Le altre tre possono usare la stessa lista:

```text
ip access-list standard NO-OSPITI
 deny 192.168.10.0 0.0.0.127
 permit any
interface GigabitEthernet0/0/1.20
 ip access-group NO-OSPITI out
interface GigabitEthernet0/0/1.30
 ip access-group NO-OSPITI out
interface GigabitEthernet0/0/1.99
 ip access-group NO-OSPITI out
```

4. Servono quattro applicazioni su ogni router, e ogni altra rete (voce, telecamere, carrozzeria) va ricordata a mano. Con una **estesa**, che vede la destinazione, basta **una** lista in ingresso sulla `.40`: lo strumento è in L56.

Una buona risposta nota anche che gli ospiti raggiungono ancora gli indirizzi **del router**: per l'SSH ci pensa `GESTIONE-VTY`.

</details>

---

<a id="l55_10"></a>
## 55.10 Spiegalo con parole tue

<a id="e-l55-01"></a>
**Spiegalo con parole tue · E-L55-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, che cosa fa la regola di venerdì sera, perché l'etichettatrice funziona ancora e perché i tablet non aprono più il gestionale. Usa le parole ordine, origine ed eccezione.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che il router legge le righe in **ordine** e si ferma alla prima che corrisponde;
- spiega l'**eccezione** dell'etichettatrice, scritta prima del divieto;
- spiega che la regola guarda solo l'**origine**, e quindi non sa distinguere il gestionale dagli altri computer dell'ufficio;
- non promette più di quanto la ACL faccia.

**Esempio:** «Ho messo un portiere sulla porta dell'ufficio, con un foglio. Legge le righe in ordine e si ferma alla prima che ti riguarda. La prima è un'eccezione: l'etichettatrice entra. La seconda dice: chiunque altro venga dal magazzino resta fuori. La terza: gli altri passino. Ma il portiere vede solo da dove vieni, l'origine, e non ti chiede dove stai andando: per questo non può dire al tablet "tu sì, ma solo fino al gestionale". Per quello serve un portiere che legga tutto il biglietto, e lo mettiamo la prossima volta.»

</details>

---

<a id="l55_r2"></a>
## Riepilogo

- Una **ACL** si legge in **ordine**; decide la **prima corrispondenza**; in fondo c'è un **`deny` implicito**. Eccezioni prima, regola generale dopo, `permit any` se gli altri devono passare.
- Una ACL **standard** vede solo l'**origine**. Numeri **1–99** e **1300–1999**, oppure un nome (`ip access-list standard NOME`).
- **Wildcard:** 0 = deve coincidere, 1 = non conta; per un blocco, **255 − maschera**. `host X` = `X 0.0.0.0`; `any` = `0.0.0.0 255.255.255.255`.
- Si applica con `ip access-group NOME in|out`, verso visto **dal router**; una per interfaccia e per verso. `out` non controlla i pacchetti generati dal router.
- **Posizione:** standard vicino alla **destinazione** (in uscita verso la rete da proteggere). Controlla sempre anche il **ritorno**: questa ACL non ha memoria.
- **Modifica** con i numeri di sequenza: `15 permit …`, `no 15`. `no access-list 50 …` cancella tutta la lista.
- **Verifica:** `show access-lists` (righe e contatori), `show ip interface` (dove e in che verso).
- **VTY:** `access-class NOME in` su tutte le linee: SSH su IPv4 solo dalla VLAN 99. Per IPv6 c'è un comando a parte (L56).

---

<a id="l55_v"></a>
## 55.11 Verifica della lezione

Dodici domande; le ultime quattro ripassano L34, L36, L45 e L54. Annota la sicurezza, poi controlla nel paragrafo 55.12.

<a id="v-l55-01"></a>
### V-L55-01 · abbinamento

Abbina ogni indirizzo di origine alla riga di questa ACL che decide.

```text
Standard IP access list FILTRO
    10 deny   172.16.8.20
    20 permit 172.16.8.0, wildcard bits 0.0.0.63
    30 deny   172.16.8.0, wildcard bits 0.0.0.255
    40 permit any
```

| Origine | Riga |
| --- | --- |
| 1. `172.16.8.64` | a. riga 10 |
| 2. `172.16.9.5` | b. riga 20 |
| 3. `172.16.8.20` | c. riga 30 |
| 4. `172.16.8.63` | d. riga 40 |

<a id="v-l55-02"></a>
### V-L55-02 · scelta singola

Una ACL standard applicata a un'interfaccia finisce con `permit any`. Qualcuno cancella quella riga. Che cosa succede a un pacchetto che nessun'altra riga descrive?

- **A.** Passa, come prima.
- **B.** È scartato dal `deny` implicito.
- **C.** È deciso dall'ultima riga rimasta.
- **D.** Lo decide la tabella di routing.

<a id="v-l55-03"></a>
### V-L55-03 · calcolo

Scrivi la coppia indirizzo-wildcard per: (a) `10.4.0.0/22`; (b) `192.168.50.64/26`; (c) il solo host `192.168.50.9`. Per (a) e (b) indica anche l'ultimo indirizzo.

<a id="v-l55-04"></a>
### V-L55-04 · scelta singola

Quale riga nega tutta la rete `192.168.30.0/24` in una ACL standard?

- **A.** `access-list 100 deny 192.168.30.0 0.0.0.255`
- **B.** `access-list 20 deny host 192.168.30.0`
- **C.** `access-list 20 deny 192.168.30.0 255.255.255.0`
- **D.** `access-list 20 deny 192.168.30.0 0.0.0.255`

<a id="v-l55-05"></a>
### V-L55-05 · riordino

Vuoi: l'host `10.1.1.5` ammesso, il resto della rete `10.1.1.0/24` bloccato, il resto della rete `10.1.0.0/16` ammesso, tutti gli altri bloccati e contati. Metti in ordine le righe.

- **A.** `deny any`
- **B.** `permit 10.1.0.0 0.0.255.255`
- **C.** `permit host 10.1.1.5`
- **D.** `deny 10.1.1.0 0.0.0.255`

<a id="v-l55-06"></a>
### V-L55-06 · trova l'errore

Per bloccare il magazzino verso l'ufficio, un collega scrive questo. Subito dopo il magazzino non naviga più e non raggiunge nessun'altra VLAN. Trova i due errori.

```text
ip access-list standard BLOCCO
 deny 192.168.10.192 0.0.0.15
interface GigabitEthernet0/0/1.20
 ip access-group BLOCCO in
```

<a id="v-l55-07"></a>
### V-L55-07 · scelta multipla (più risposte giuste)

Quali affermazioni su `access-class … in` sono vere? Seleziona tutte le risposte corrette.

- **A.** Si configura sulle linee VTY.
- **B.** Blocca anche i ping verso il router.
- **C.** Controlla l'origine di chi apre la sessione, qualunque indirizzo del router usi.
- **D.** Sostituisce la password: chi è ammesso entra senza autenticarsi.
- **E.** Applicato alle VTY, non limita l'accesso dalla console.

<a id="v-l55-08"></a>
### V-L55-08 · scenario

Hai applicato `PROTEGGI-UFFICIO` solo a `R1-OFFICINA`. Un mese dopo R1 si guasta, `R2-OFFICINA` prende il suo posto, e un tablet del magazzino apre la cartella condivisa di un PC dell'ufficio. Perché? Come lo eviti?

<a id="v-l55-09"></a>
### V-L55-09 · ripasso L34 · scelta singola

Un router ha le route `10.0.0.0/8` e `10.1.1.0/24`, in quest'ordine nella tabella. Un pacchetto va a `10.1.1.5`. Quale usa, e perché?

- **A.** La `/8`, perché viene prima nell'elenco.
- **B.** La `/8`, perché contiene più indirizzi.
- **C.** La `/24`, perché ha il prefisso più lungo.
- **D.** La `/24`, perché è l'ultima che corrisponde.

<a id="v-l55-10"></a>
### V-L55-10 · ripasso L36 · scelta singola

Quale comando lega la sottointerfaccia `G0/0/1.20` alla VLAN 20?

- **A.** `encapsulation dot1Q 20`
- **B.** `switchport access vlan 20`
- **C.** `ip access-group 20 in`
- **D.** Nessuno: basta il `.20` nel nome.

<a id="v-l55-11"></a>
### V-L55-11 · ripasso L45 · scelta singola

Un pacchetto da `192.168.11.70` non corrisponde a nessuna riga della ACL 1, usata **solo** in `ip nat inside source list 1 …`. Che cosa gli fa il router, quando il pacchetto è diretto a Internet?

- **A.** Lo scarta, per il `deny` implicito.
- **B.** Lo fa uscire senza tradurre l'indirizzo.
- **C.** Lo traduce con la prima porta libera.
- **D.** Lo rimanda al mittente con un errore.

<a id="v-l55-12"></a>
### V-L55-12 · ripasso L54 · vero o falso, con motivazione

«Con la lista `group GESTIONE-TACACS local`, se il server rifiuta la password del consulente, il router prova gli utenti locali.»

---

<a id="l55_s"></a>
## 55.12 Soluzioni ragionate

<a id="s-v-l55-01"></a>
### Soluzione V-L55-01

**1–c, 2–d, 3–a, 4–b.** `.64` è appena fuori dal blocco della riga 20 (`.0`–`.63`) e cade nella 30: scartato. `172.16.9.5` ha il terzo ottetto diverso: riga 40, passa. `.20` si ferma alla riga 10, anche se la 20 lo permetterebbe. `.63` è l'ultimo indirizzo della riga 20: passa. Rileggi [55.2](#l55_2) e [55.3](#l55_3).

<a id="s-v-l55-02"></a>
### Soluzione V-L55-02

**Risposta corretta: B.**

- **A.** Passava proprio grazie a `permit any`.
- **B.** Corretta: nessuna riga corrisponde, e vale il «nega tutto il resto» che non si vede.
- **C.** Una riga decide solo i pacchetti che descrive: essere l'ultima non le dà poteri in più.
- **D.** La tabella di routing sceglie la strada; non salva un pacchetto scartato da una ACL.

Rileggi [55.2](#l55_2).

<a id="s-v-l55-03"></a>
### Soluzione V-L55-03

(a) `10.4.0.0 0.0.3.255`: 255 − 252 = 3; ultimo `10.4.3.255`. (b) `192.168.50.64 0.0.0.63`: 64 + 63 = 127, ultimo `192.168.50.127`. (c) `host 192.168.50.9`, cioè `192.168.50.9 0.0.0.0`. Rileggi [55.3](#l55_3).

<a id="s-v-l55-04"></a>
### Soluzione V-L55-04

**Risposta corretta: D.**

- **A.** 100 è un numero da **estesa**, che vuole anche protocollo e destinazione: IOS rifiuta la riga.
- **B.** `host` indica un solo indirizzo, e per giunta quello di rete.
- **C.** `255.255.255.0` è la maschera. Come wildcard sceglierebbe gli indirizzi di qualunque rete che finiscono per `.0`.
- **D.** Corretta: 20 è fra 1 e 99, e la wildcard di una /24 è `0.0.0.255`.

Rileggi [55.4](#l55_4).

<a id="s-v-l55-05"></a>
### Soluzione V-L55-05

**Ordine corretto: C, D, B, A.** Dal più preciso al più generale: l'host, la sua /24, la /16 che la contiene, il resto. Con la B prima della D, la rete `10.1.1.0/24` passerebbe tutta. `deny any` ripete il `deny` implicito, ma in più **conta**. Rileggi [55.2](#l55_2) e [55.7](#l55_7).

<a id="s-v-l55-06"></a>
### Soluzione V-L55-06

Primo errore: manca **`permit any`**, quindi la lista scarta tutto. Secondo: è **vicino all'origine**, in ingresso sulla `.20`, e ferma il magazzino verso qualunque destinazione. Aggiungere solo `permit any` non basterebbe: il `deny` continuerebbe a bloccare il magazzino verso Internet e verso le altre VLAN. La soluzione: aggiungere `permit any` e spostare la ACL **in uscita** su `G0/0/1.10` (e ricordare l'eccezione dell'etichettatrice). Rileggi [55.5](#l55_5).

<a id="s-v-l55-07"></a>
### Soluzione V-L55-07

**Risposte corrette: A, C, E.**

- **A.** Corretta: `line vty …`, poi `access-class NOME in`.
- **B.** Il ping non usa le linee VTY.
- **C.** Corretta: è il vantaggio rispetto a una ACL su ogni interfaccia.
- **D.** Chi è ammesso deve ancora autenticarsi (L25, L54): sono due strati.
- **E.** Corretta: la console è una linea diversa.

Rileggi [55.8](#l55_8).

<a id="s-v-l55-08"></a>
### Soluzione V-L55-08

Le ACL **non** si copiano da sole fra i router: HSRP condivide l'indirizzo del gateway, non la configurazione. Su `R2-OFFICINA` il filtro non c'è, e quando R2 diventa attivo il magazzino torna a vedere tutto. Si evita configurando la stessa ACL, in uscita sulla `G0/0/1.10` di R2, e provandola con R1 spento in un momento concordato. Rileggi [55.6](#l55_6).

<a id="s-v-l55-09"></a>
### Soluzione V-L55-09

**Risposta corretta: C.**

- **A.** L'ordine conta nelle **ACL**, non nella tabella di routing.
- **B.** Più indirizzi vuol dire meno precisione: è il motivo per cui perde.
- **C.** Corretta: fra le route che contengono la destinazione vince il prefisso più lungo.
- **D.** La route è giusta, il motivo no: la posizione nell'elenco non conta.

Rileggi [34.4 in L34](L34_router_decide.md#l34_4).

<a id="s-v-l55-10"></a>
### Soluzione V-L55-10

**Risposta corretta: A.**

- **A.** Corretta: lega la sottointerfaccia ai frame con il tag 20.
- **B.** È un comando delle porte di uno **switch**.
- **C.** Applicherebbe la ACL numero 20: non c'entra con la VLAN.
- **D.** Il numero nel nome è solo una comodità per chi legge.

Rileggi [36.3 in L36](L36_inter_vlan.md#l36_3).

<a id="s-v-l55-11"></a>
### Soluzione V-L55-11

**Risposta corretta: B.**

- **A.** Succederebbe se la ACL fosse applicata a un'interfaccia con `ip access-group`; qui fa da selettore.
- **B.** Corretta: «non scelto» vuol dire «non tradotto». Esce con l'indirizzo privato, e le risposte non tornano.
- **C.** Il PAT traduce solo chi è scelto dalla lista.
- **D.** Il router non segnala nessun errore: la regola del NAT semplicemente non lo riguarda.

Rileggi [45.5 in L45](L45_nat.md#l45_5).

<a id="s-v-l55-12"></a>
### Soluzione V-L55-12

**Falso.** Un rifiuto è una **risposta**: la decisione è presa. Il metodo successivo si prova solo se il server **non risponde**. Somiglia alla logica delle ACL: chi decide per primo chiude la questione. Rileggi [54.5 in L54](L54_aaa.md#l54_5).

---

<a id="l55_k"></a>
## 55.13 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L55-01 | Le tre regole di lettura di una ACL? | In ordine; prima corrispondenza; `deny` implicito in fondo |
| K-L55-02 | Che cosa controlla una ACL standard? | Solo l'indirizzo IP di origine |
| K-L55-03 | Numeri delle ACL standard? | 1–99 e 1300–1999 |
| K-L55-04 | Nella wildcard, che cosa dicono 0 e 1? | 0 = il bit deve coincidere; 1 = non conta |
| K-L55-05 | Wildcard di /25, /27, /28, /30? | `0.0.0.127`, `0.0.0.31`, `0.0.0.15`, `0.0.0.3` |
| K-L55-06 | `host X` e `any` scritti per esteso? | `X 0.0.0.0` e `0.0.0.0 255.255.255.255` |
| K-L55-07 | Dove si mette una standard, e perché? | Vicino alla destinazione: vede solo l'origine, e più indietro bloccherebbe tutto |
| K-L55-08 | Come si inserisce una riga fra la 10 e la 20? | `ip access-list standard NOME`, poi `15 permit …` |
| K-L55-09 | Quale comando dice dove è applicata una ACL? | `show ip interface` (i contatori sono in `show access-lists`) |
| K-L55-10 | Come si limita chi apre SSH verso un apparato? | ACL standard con `access-class NOME in` sulle linee VTY |

---

<a id="l55_f"></a>
## Fonti della lezione

- Cisco, *Security and VPN Configuration Guide*, IOS XE 17.x, e *ACLs Configuration Guide*, Catalyst 9000 (panoramica delle ACL, ACL standard numerate e nominate, numeri di sequenza, `access-class`).
- Cisco, *Application Services Configuration Guide, Cisco IOS XE 17.x*, capitolo *VRF Awareness Access Class Line* (`access-class` accetta ACL numerate e nominate).
- Cisco, *Security Command Reference*, voci `access-class` e `show access-lists`; riferimento dei comandi, voce `show ip interface` (formato degli output da verificare su IOS XE reale). Voci `access-list (IP standard)`, `ip access-list`, `ip access-group` (non riscontrato).
- Cisco, programma ufficiale dell'esame 200-301 v2.0, obiettivo 4.6.

I contatori degli output di 55.7 sono esempi. Il comportamento di IOS con un host già compreso in una riga precedente, e l'ordine con cui mostra gli host, cambiano fra versioni. Il tablet di servizio `192.168.10.194` è inventato per l'esempio.

---

[← Lezione 54 · AAA con TACACS+ e RADIUS](L54_aaa.md) · [Indice](../README.md#indice) · [Lezione 56 · ACL estese →](L56_acl_estese.md)
