<a id="l45"></a>
# Lezione 45 · NAT e PAT

*Parte VI · Servizi che fanno funzionare tutto*

| | |
| --- | --- |
| **Durata** | Circa due ore. La pausa naturale è dopo il paragrafo 45.5. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio 45.9. |
| **Prima di questa lezione** | [L14 Pubblici, privati e speciali](L14_indirizzi_speciali.md) (indirizzi privati RFC 1918), [L22 TCP e UDP](L22_tcp_udp.md) (porte) e [L37 Route statiche IPv4](L37_statiche_ipv4.md#l37) (route di default). |
| **Esame CCNA v2.0** | 4.3: configurare NAT e PAT sui router IOS XE. |

**Alla fine di questa lezione saprai:**

1. spiegare **perché** gli indirizzi privati non possono uscire su Internet così come sono, e che cosa fa il **NAT**;
2. usare i quattro nomi **inside local**, **inside global**, **outside local** e **outside global** senza confonderli;
3. distinguere **NAT statico**, **NAT dinamico** con un gruppo di indirizzi e **PAT** (*overload*), e scegliere quello giusto;
4. configurare il PAT su IOS XE con `ip nat inside`, `ip nat outside`, una **ACL standard** come selettore e `overload`;
5. verificare con `show ip nat translations` e `show ip nat statistics` e riconoscere gli errori tipici.

---

<a id="l45_1"></a>
## 45.1 Il problema di oggi: la scatoletta in bridge

Fino a ieri la strada verso Internet dell'officina passava per la **scatoletta** del provider. `R1-OFFICINA` le consegnava i pacchetti sul piccolo collegamento di transito `192.168.10.244/30`, e la scatoletta, come ha sempre fatto dal primo giorno (L14), sostituiva gli indirizzi privati con il suo indirizzo pubblico, `198.51.100.37`.

Il tecnico non è mai stato contento di questa soluzione. Il router vero dell'officina non vede l'indirizzo pubblico, non sa chi sta usando la linea, e per farlo funzionare il provider ha dovuto scrivere sulla scatoletta delle route verso le reti interne (L37). Per questo la novità annunciata qualche settimana fa (L44) gli è piaciuta: la scatoletta passa in modalità ponte, il **bridge**. Da oggi è solo un modem, che passa i frame senza guardarli. L'indirizzo pubblico lo prende `R1-OFFICINA`.

Il provider ha mandato i dati del nuovo collegamento: rete `198.51.100.36/30`, indirizzo dell'officina **`198.51.100.37`**, gateway del provider **`198.51.100.38`**. Sabato mattina, alle otto, la scatoletta cambia modalità. Il tecnico ti lascia la tastiera: tu configuri su `G0/0/0` il nuovo indirizzo e sostituisci la route di default. Dal router, la prova è subito positiva:

```
R1-OFFICINA# ping 203.0.113.80
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 203.0.113.80, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 7/8/10 ms
```

Dal PC dell'ufficio, invece, niente: il sito del fornitore non si apre, e il ping verso `203.0.113.80` dà solo «Richiesta scaduta». Il gateway del PC risponde, il router raggiunge Internet, eppure il PC no.

<a id="l45_p"></a>
### Prova a indovinare

<a id="p-l45-01"></a>
**Prova a indovinare · P-L45-01** · *previsione*

Perché il router raggiunge `203.0.113.80` e il PC dell'ufficio no?

- **A.** Il PC ha il gateway sbagliato.
- **B.** I pacchetti del PC escono con un indirizzo di origine privato, e le risposte non possono tornare.
- **C.** Il provider blocca il ping che non arriva dal router.
- **D.** Il router non sa come raggiungere le reti interne.

<a id="p-l45-02"></a>
**Prova a indovinare · P-L45-02** · *previsione*

Nell'officina e nella carrozzeria ci sono una quarantina di dispositivi che, in certi momenti, navigano tutti insieme. Il provider ha dato **un solo** indirizzo pubblico. Quanti indirizzi pubblici servirebbero, come minimo, perché navighino contemporaneamente?

- **A.** Uno per dispositivo: una quarantina.
- **B.** Uno per VLAN.
- **C.** Uno solo basta.
- **D.** Uno ogni 254 dispositivi.

Le risposte arriveranno nei paragrafi 45.2 e 45.4.

<a id="l45_r"></a>
### Cosa ti serve già sapere

<a id="r-l45-01"></a>
**Controllo lampo · R-L45-01**

Quali sono i tre blocchi di indirizzi privati? Un router di Internet inoltra un pacchetto diretto a `192.168.10.175`?

<details>
<summary>Riscontro</summary>

`10.0.0.0/8`, `172.16.0.0/12` (da 172.16 a 172.31) e `192.168.0.0/16` (RFC 1918). **No**: nessun router di Internet ha una route per gli indirizzi privati, che valgono solo dentro una rete locale. Rileggi [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

</details>

<a id="r-l45-02"></a>
**Controllo lampo · R-L45-02**

Il PC di Marta apre tre schede sullo stesso sito, e il browser usa una connessione per ciascuna. Quale valore distingue le tre connessioni?

<details>
<summary>Riscontro</summary>

La **porta di origine**, temporanea, scelta dal sistema operativo per ogni connessione: gli altri quattro valori (IP di origine e destinazione, porta di destinazione, protocollo) sono uguali. Rileggi [22.2 in L22](L22_tcp_udp.md#l22_2).

</details>

<a id="r-l45-03"></a>
**Controllo lampo · R-L45-03**

Scrivi il comando che dà a `R1-OFFICINA` una route di default verso `198.51.100.38`.

<details>
<summary>Riscontro</summary>

`ip route 0.0.0.0 0.0.0.0 198.51.100.38`, in modalità di configurazione globale. Rileggi [37.3 in L37](L37_statiche_ipv4.md#l37_3).

</details>

---

<a id="l45_2"></a>
## 45.2 Che cosa fa il NAT

Segui il pacchetto del PC dell'ufficio, `192.168.10.175`, verso il sito del fornitore.

1. Il PC lo manda al suo gateway, `R1-OFFICINA`. Origine `192.168.10.175`, destinazione `203.0.113.80`.
2. `R1-OFFICINA` consulta la tabella di routing, trova la route di default e lo spedisce al provider, **così com'è**.
3. Il provider può scartarlo subito, perché molti provider rifiutano i pacchetti con un'origine privata; oppure lo inoltra, e il server del fornitore riceve una richiesta da `192.168.10.175`.
4. Il server risponde **a `192.168.10.175`**. Ma quel numero, su Internet, non porta da nessuna parte: nessun router ha una route per gli indirizzi privati, e migliaia di altre reti usano lo stesso indirizzo. La risposta si perde.

Il ping dal router, invece, funziona perché il router usa come origine l'indirizzo dell'interfaccia da cui esce, `198.51.100.37`: un indirizzo pubblico, a cui le risposte sanno tornare.

Ecco la risposta a **P-L45-01**: è la **B**. Il problema non è all'andata ma al **ritorno**: un indirizzo privato non può fare da indirizzo di risposta su Internet. Il gateway del PC funziona (**A** è smentita dal fatto che il PC raggiunge il router). Il provider non ce l'ha con il ping: se scarta il pacchetto del PC, lo fa per l'origine privata, qualunque sia il messaggio (**C**). E il router conosce benissimo le reti interne: sono collegate alle sue interfacce (**D**).

Serve qualcuno che, sul confine fra la rete interna e Internet, **sostituisca** l'indirizzo privato con quello pubblico all'uscita, si **ricordi** di averlo fatto e rimetta a posto l'indirizzo quando arriva la risposta. È il **NAT** (*Network Address Translation*, traduzione degli indirizzi di rete). Finora lo faceva la scatoletta; da oggi deve farlo `R1-OFFICINA`.

Il NAT lavora con una **tabella delle traduzioni**:

- all'**andata** il router cambia l'**origine** (`192.168.10.175` → `198.51.100.37`) e scrive la coppia nella tabella;
- al **ritorno** il router cerca nella tabella la **destinazione** del pacchetto (`198.51.100.37`), trova a chi corrisponde e la rimette com'era (`198.51.100.37` → `192.168.10.175`), poi consegna il pacchetto.

Il server del fornitore non saprà mai che dietro `198.51.100.37` c'è un PC con un indirizzo privato.

<a id="f-l45-01"></a>
**Figura 45.1**

![Un PC con indirizzo privato invia un pacchetto a un server su Internet. Il router di confine sostituisce l'indirizzo di origine privato con il proprio indirizzo pubblico e annota la sostituzione in una tabella. Quando arriva la risposta, indirizzata all'indirizzo pubblico, il router consulta la tabella e rimette l'indirizzo privato come destinazione.](../figure/L45/F-L45-01.svg)

Il NAT sostituisce l'indirizzo di origine all'andata e l'indirizzo di destinazione al ritorno, aiutandosi con la tabella delle traduzioni.

<a id="q-l45-01"></a>
**Ferma e prova · Q-L45-01** · *scelta singola*

Un pacchetto di **risposta** arriva da Internet a `R1-OFFICINA`. Che cosa cambia il NAT?

- **A.** L'indirizzo di origine.
- **B.** L'indirizzo di destinazione.
- **C.** Tutti e due.
- **D.** Nessuno: il NAT lavora solo all'andata.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** È ciò che cambia all'**andata**. Al ritorno l'origine è il server di Internet, che non va toccato.
- **B.** Corretta: la destinazione pubblica torna l'indirizzo privato del PC, grazie alla tabella.
- **C.** Il NAT dei nostri esempi traduce un solo indirizzo, quello del dispositivo interno.
- **D.** Senza la traduzione al ritorno la risposta arriverebbe al router e si fermerebbe lì.

</details>

---

<a id="l45_3"></a>
## 45.3 Quattro nomi per un indirizzo

Per parlare di NAT Cisco usa due coppie di parole, e conviene impararle subito, perché compaiono negli output e all'esame.

- **Inside** (dentro) e **outside** (fuori) dicono **di chi** è l'indirizzo: di un dispositivo della rete interna (il PC dell'ufficio) o di uno esterno (il server del fornitore).
- **Local** (locale) e **global** (globale) dicono **da dove lo guardi**: come appare dentro la rete interna, o come appare fuori, su Internet.

<a id="t-l45-01"></a>
**Tabella 45.1 · T-L45-01** · i quattro indirizzi del NAT

| Nome | Di chi | Visto da | Nell'esempio di 45.2 |
| --- | --- | --- | --- |
| **Inside local** | dispositivo interno | dentro | `192.168.10.175` (il PC, indirizzo privato) |
| **Inside global** | dispositivo interno | fuori | `198.51.100.37` (il PC come lo vede Internet) |
| **Outside global** | dispositivo esterno | fuori | `203.0.113.80` (il server, il suo indirizzo vero) |
| **Outside local** | dispositivo esterno | dentro | `203.0.113.80` (il server come lo vede il PC) |

Nella quasi totalità dei casi l'**outside local** e l'**outside global** coincidono: il NAT traduce l'indirizzo del dispositivo interno e lascia stare quello esterno. Esistono configurazioni che traducono anche l'indirizzo esterno, ma sono oltre il programma.

<a id="f-l45-02"></a>
**Figura 45.2**

![Griglia con quattro caselle. Inside local 192.168.10.175 e inside global 198.51.100.37 sono il PC visto da dentro e da fuori; outside local e outside global sono entrambi 203.0.113.80, il server visto da dentro e da fuori.](../figure/L45/F-L45-02.svg)

I quattro nomi del NAT su una griglia: le righe dicono di chi è l'indirizzo, le colonne da quale lato lo guardi.

<a id="es-l45-01"></a>
**Esempio svolto · ES-L45-01** · i quattro indirizzi della stazione di diagnosi

La stazione di diagnosi (`192.168.10.210`, VLAN 30) scarica gli aggiornamenti delle centraline da un server del costruttore, `203.0.113.160`. Il NAT di `R1-OFFICINA` usa `198.51.100.37`.

1. **Di chi** è `192.168.10.210`? Della stazione, che sta dentro: è un indirizzo **inside**. Come appare dentro? Così com'è: **inside local**.
2. Come appare la stazione **fuori**? Con l'indirizzo del router: `198.51.100.37` è l'**inside global**.
3. `203.0.113.160` è del server, che sta fuori: **outside global** (il suo indirizzo vero) e, visto che nessuno lo traduce, anche **outside local**.

**Il ragionamento in breve:** prima chiediti di chi è l'indirizzo (inside o outside), poi da quale lato lo stai guardando (local o global).

<a id="q-l45-02"></a>
**Ferma e prova · Q-L45-02** · *scelta singola*

Con quale nome il NAT chiama `198.51.100.37` quando rappresenta, su Internet, il tablet del magazzino?

- **A.** Inside local
- **B.** Outside local
- **C.** Inside global
- **D.** Outside global

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Inside local è l'indirizzo privato del tablet, quello che vede la rete interna.
- **B.** Outside si riferisce ai dispositivi di Internet, non al tablet.
- **C.** Corretta: è il tablet (inside) visto da fuori (global).
- **D.** Hai pensato «pubblico = outside». Ma l'indirizzo è del tablet, quindi inside, anche se è pubblico.

</details>

> **Errore tipico · «Global vuol dire pubblico, outside vuol dire Internet».** Spesso coincide, ma non è la definizione. Inside e outside dicono **di chi** è l'indirizzo; local e global **da dove lo guardi**. L'inside global è pubblico, ma appartiene a un dispositivo interno.

---

<a id="l45_4"></a>
## 45.4 Tre modi di tradurre: statico, dinamico, PAT

Il NAT si presenta in tre forme.

**NAT statico.** Una coppia **fissa**, scritta a mano: un indirizzo interno corrisponde sempre allo stesso indirizzo pubblico, in tutti e due i sensi. Serve quando qualcuno, da Internet, deve poter **raggiungere** un dispositivo interno, per esempio un server: chi è fuori conosce il suo indirizzo pubblico e la traduzione esiste anche se il server non ha ancora parlato. È la «regola di NAT sul router di confine» di cui ti parlava L14 per esporre un server.

**NAT dinamico.** Il router ha un **gruppo** (*pool*) di indirizzi pubblici e li presta ai dispositivi interni man mano che escono, **uno a testa**. Finita la conversazione, dopo un tempo di inattività, l'indirizzo torna nel gruppo. Se i dispositivi che vogliono uscire insieme sono più degli indirizzi, gli ultimi restano fuori.

**PAT** (*Port Address Translation*), chiamato anche **NAT overload** («sovraccarico»). Tutti i dispositivi interni escono con **lo stesso** indirizzo pubblico, e il router li distingue con le **porte**. Ogni connessione ha una porta di origine (L22); il router annota nella tabella la coppia «indirizzo interno e porta» ↔ «indirizzo pubblico e porta». Quando la risposta arriva alla porta 51734 di `198.51.100.37`, il router sa a quale PC e a quale connessione restituirla. Se due PC usano per caso la stessa porta di origine, il router ne assegna un'altra libera a uno dei due.

Ecco la risposta a **P-L45-02**: è la **C**. Con il PAT basta **un** indirizzo pubblico: le connessioni si distinguono per porta, e le porte sono decine di migliaia per ogni protocollo. È così che lavora la scatoletta di casa tua, ed è così che lavorerà `R1-OFFICINA`. Uno per dispositivo (**A**) servirebbe con il NAT dinamico senza overload, o con il NAT statico. Uno per VLAN (**B**) o uno ogni 254 dispositivi (**D**) confondono il NAT con la divisione in sottoreti: il NAT non guarda le reti, guarda le connessioni.

<a id="t-l45-02"></a>
**Tabella 45.2 · T-L45-02** · le tre forme del NAT

| | NAT statico | NAT dinamico | PAT (overload) |
| --- | --- | --- | --- |
| Corrispondenza | 1 interno ↔ 1 pubblico, fissa | 1 interno ↔ 1 pubblico, presa dal gruppo | molti interni ↔ 1 pubblico, con le porte |
| Chi la crea | l'amministratore, nella configurazione | il router, quando il dispositivo esce | il router, a ogni nuova connessione |
| Raggiungibile da fuori? | **sì**, sempre | solo mentre la traduzione esiste | no, salvo regole statiche aggiunte |
| Indirizzi pubblici necessari | uno per dispositivo esposto | tanti quanti i dispositivi che escono insieme | **uno** (o pochi) |
| Uso tipico | server da esporre | oggi raro | uffici, case, quasi ovunque |

<a id="f-l45-03"></a>
**Figura 45.3**

![Tre PC con indirizzi privati inviano richieste a Internet, due allo stesso server e uno a un altro. Il router sostituisce l'indirizzo di origine di tutti con l'unico indirizzo pubblico 198.51.100.37 e tiene le porte di origine; quando due PC usano la stessa porta verso lo stesso server, ne assegna una diversa al secondo. Le risposte arrivano tutte all'indirizzo pubblico e il router le smista in base alla porta.](../figure/L45/F-L45-03.svg)

Con il PAT tre dispositivi escono con lo stesso indirizzo pubblico; il router li distingue grazie alle porte.

<a id="q-l45-03"></a>
**Ferma e prova · Q-L45-03** · *abbinamento*

Abbina ogni esigenza alla forma di NAT più adatta.

| Esigenza | Forma |
| --- | --- |
| 1. Trenta PC navigano con un solo indirizzo pubblico | a. NAT statico |
| 2. Un server web interno deve essere raggiungibile da Internet sempre allo stesso indirizzo | b. NAT dinamico |
| 3. Dieci dispositivi, dieci indirizzi pubblici, assegnati a chi esce per primo | c. PAT |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–b.**

</details>

> **Nel mondo reale · CGNAT, il NAT del provider.** Gli indirizzi IPv4 pubblici scarseggiano (L14), e molti provider non ne danno uno a ciascun cliente domestico: lo fanno uscire con un indirizzo dello spazio condiviso `100.64.0.0/10` e applicano un **secondo** NAT nella loro rete, il **CGNAT** (*Carrier-Grade NAT*), che mette migliaia di clienti dietro pochi indirizzi pubblici. L'officina non è in questo caso: ha un indirizzo pubblico **suo**, `198.51.100.37`, ed è proprio quello che serve: dietro un CGNAT nessuno da Internet potrebbe raggiungere la rete dell'officina, e la VPN con la carrozzeria (L59) sarebbe molto più complicata.

---

<a id="l45_5"></a>
## 45.5 Configurare il PAT su IOS XE

Configurare il NAT su un router Cisco richiede **tre** cose:

1. dire quali interfacce stanno **dentro** e quale sta **fuori**;
2. dire **chi** va tradotto: lo si fa con una **ACL**;
3. scrivere la **regola** che lega i due: «gli indirizzi scelti dall'ACL, quando escono, prendono l'indirizzo dell'interfaccia esterna, con le porte».

### Dentro e fuori

Sull'interfaccia verso il provider scrivi `ip nat outside`; su ogni interfaccia verso le reti interne `ip nat inside`. In `R1-OFFICINA` le reti interne sono le sottointerfacce del trunk verso `SW1-UFFICIO` (L36), una per VLAN. L'indirizzo di `G0/0/0` e la route di default li hai già cambiati alle otto (45.1): li ritrovi qui per avere sott'occhio la configurazione completa.

```
R1-OFFICINA(config)# interface GigabitEthernet0/0/0
R1-OFFICINA(config-if)# description WAN verso il provider (scatoletta in bridge)
R1-OFFICINA(config-if)# ip address 198.51.100.37 255.255.255.252
R1-OFFICINA(config-if)# ip nat outside
R1-OFFICINA(config-if)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.10
R1-OFFICINA(config-subif)# ip nat inside
R1-OFFICINA(config-subif)# interface GigabitEthernet0/0/1.20
R1-OFFICINA(config-subif)# ip nat inside
R1-OFFICINA(config-subif)# interface GigabitEthernet0/0/1.30
R1-OFFICINA(config-subif)# ip nat inside
R1-OFFICINA(config-subif)# interface GigabitEthernet0/0/1.40
R1-OFFICINA(config-subif)# ip nat inside
R1-OFFICINA(config-subif)# interface GigabitEthernet0/0/1.50
R1-OFFICINA(config-subif)# ip nat inside
R1-OFFICINA(config-subif)# interface GigabitEthernet0/0/1.60
R1-OFFICINA(config-subif)# ip nat inside
R1-OFFICINA(config-subif)# interface GigabitEthernet0/0/1.99
R1-OFFICINA(config-subif)# ip nat inside
R1-OFFICINA(config-subif)# exit
R1-OFFICINA(config)# no ip route 0.0.0.0 0.0.0.0 192.168.10.246
R1-OFFICINA(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.38
```

Le ultime due righe tolgono la vecchia route di default verso la scatoletta e mettono quella verso il provider: senza una route verso Internet il NAT non ha niente da tradurre, perché il router non saprebbe dove mandare i pacchetti. Il transito `192.168.10.244/30` da oggi è libero. Alla carrozzeria non devi dire niente: R1 le annuncia una route di default con OSPF (L39), e `default-information originate` vale anche per quella nuova.

Prima di spegnere un indirizzo, chiediti sempre **chi lo usa ancora**. `192.168.10.246` era anche il DNS di tutta l'officina e della carrozzeria: se in L44 non avessi spostato su `R1-OFFICINA` i pool DHCP e i due indirizzi scritti a mano (la stazione di diagnosi e il PC di Luca), da oggi quei dispositivi non risolverebbero più nessun nome.

**E `R2-OFFICINA`?** Verso Internet non fa niente, e non riceve nessun comando di NAT. La WAN arriva a una porta sola, `G0/0/0` di R1, e R2 non ha un'uscita sua (L42). Finché R1 è vivo è lui l'attivo dei gruppi HSRP, e tutto il traffico verso Internet passa da lui; se R1 si ferma, R2 tiene in piedi il traffico **fra le VLAN**, ma Internet resta giù, con il NAT o senza. Per un'uscita di riserva servirebbe una seconda linea ([70.11](L70_bgp.md#l70_11)).

### Chi va tradotto: l'ACL standard come selettore

Una **ACL** (*Access Control List*, lista di controllo degli accessi) è un elenco di righe numerate che **descrivono** pacchetti. Le ACL servono soprattutto a filtrare il traffico, e le studierai per bene in L55. Qui ne usiamo il tipo più semplice, l'ACL **standard**, solo come **selettore**: ogni riga dice «gli indirizzi di origine che stanno in questo intervallo».

Un intervallo si scrive con un indirizzo e una **maschera wildcard** (*wildcard mask*), che si legge al contrario della maschera di rete: **0** vuol dire «questo bit deve coincidere», **1** vuol dire «questo bit può essere qualsiasi». Per un blocco intero la wildcard è la maschera «rovesciata»: a una /24 (`255.255.255.0`) corrisponde `0.0.0.255`, a una /26 (`255.255.255.192`) `0.0.0.63`.

Marta ha deciso una cosa: le **telecamere** del parcheggio (VLAN 60, `192.168.11.64/27`) registrano sul videoregistratore interno e non devono uscire su Internet. La voce (VLAN 50, `192.168.11.0/26`) sì, perché il centralino telefonico sta presso un fornitore. Ecco il selettore:

```
R1-OFFICINA(config)# access-list 1 remark Reti che escono su Internet con il PAT
R1-OFFICINA(config)# access-list 1 permit 192.168.10.0 0.0.0.255
R1-OFFICINA(config)# access-list 1 permit 192.168.11.0 0.0.0.63
```

- La prima riga `permit` sceglie tutto `192.168.10.0`–`192.168.10.255`: ufficio, magazzino, officina, ospiti, gestione, e anche la carrozzeria (`192.168.10.128/27`).
- La seconda sceglie `192.168.11.0`–`192.168.11.63`: la voce. Le telecamere, da `.64` in su, non corrispondono a nessuna riga.
- Ogni ACL finisce con un **«nega tutto il resto» implicito**, che non si vede: un indirizzo che non corrisponde a nessuna riga è «non scelto».

### La regola

```
R1-OFFICINA(config)# ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
```

Leggila da sinistra a destra: «traduci l'**origine** dei pacchetti che arrivano da **dentro** (`inside source`), se l'ACL **1** li sceglie, con l'indirizzo dell'**interfaccia** `G0/0/0`, **condividendolo** con le porte (`overload`)». Usare l'interfaccia invece di scrivere l'indirizzo ha un vantaggio: se un giorno il provider cambia l'indirizzo pubblico, la regola continua a funzionare.

Senza la parola `overload`, la stessa regola sarebbe un NAT dinamico con un gruppo di **un solo** indirizzo: il primo PC uscirebbe, tutti gli altri resterebbero fermi finché la sua traduzione non scade. (Con la forma `interface`, Packet Tracer aggiunge `overload` da solo, e può succedere anche su un router vero; tu scrivilo sempre, e controllalo nella configurazione. Con un gruppo, invece, non lo aggiunge nessuno.)

> **Errore tipico · L'ACL del NAT non è un filtro.** Un pacchetto che l'ACL non sceglie **non viene scartato**: semplicemente non viene tradotto, ed esce con l'indirizzo privato. Le telecamere, quindi, non navigano solo perché le risposte non possono tornare. Se Marta vuole che i loro pacchetti non escano proprio, serve un'ACL che **filtri** sull'interfaccia, ed è il lavoro di L55 e L56.

> **Errore tipico · La maschera al posto della wildcard.** `access-list 1 permit 192.168.10.0 255.255.255.0` non sceglie la rete `192.168.10.0/24`: con quella wildcard i primi tre ottetti possono essere qualsiasi e l'ultimo deve essere `0`. Sceglie solo indirizzi che finiscono per `.0`, cioè quasi nessun dispositivo reale. Il router accetta la riga senza protestare, e il NAT semplicemente non traduce nessuno.

> **Sotto il cofano · Prima la strada, poi la traduzione.** Per un pacchetto che va da dentro a fuori, il router prima **instrada** (sceglie l'interfaccia d'uscita con la tabella di routing, usando la destinazione) e poi **traduce** l'origine. Per un pacchetto che arriva da fuori, prima **traduce** la destinazione e poi instrada verso l'interno. Per questo l'ACL del NAT descrive gli indirizzi **privati** (inside local), e per questo una route di default mancante blocca tutto anche con un NAT perfetto.

<a id="q-l45-04"></a>
**Ferma e prova · Q-L45-04** · *scelta multipla (più risposte giuste)*

Quali elementi **devono comparire** nella configurazione del router perché il PAT sull'interfaccia funzioni? Seleziona tutte le risposte corrette.

- **A.** `ip nat inside` sulle interfacce verso le reti interne.
- **B.** `ip nat outside` sull'interfaccia verso il provider.
- **C.** Un gruppo di indirizzi creato con `ip nat pool`.
- **D.** Un'ACL che sceglie gli indirizzi interni da tradurre.
- **E.** La parola `overload` nella regola.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D, E.**

- **A.** Corretta: senza, il router non considera «da dentro» i pacchetti dei PC.
- **B.** Corretta: senza, non sa qual è il confine verso fuori.
- **C.** Il gruppo serve al NAT **dinamico**. Il PAT sull'interfaccia usa l'indirizzo dell'interfaccia, senza gruppo.
- **D.** Corretta: la regola cita l'ACL (`list 1`).
- **E.** Corretta: è la parola che trasforma la regola in PAT. Senza, l'indirizzo non sarebbe condiviso e uscirebbe un solo dispositivo alla volta (se la tua versione la aggiunge da sé, la trovi comunque nella configurazione).

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, scrivi a memoria le tre parti della configurazione del PAT e spiega in una frase che cosa fa la parola `overload`.

---

<a id="l45_6"></a>
## 45.6 Verificare: la tabella delle traduzioni

Configurato il PAT, il PC dell'ufficio apre il sito del fornitore al primo colpo. Il tecnico ti chiede di fargli vedere la prova, e tu apri la tabella delle traduzioni.

```
R1-OFFICINA# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
tcp  198.51.100.37:51734   192.168.10.175:51734  203.0.113.80:443      203.0.113.80:443
tcp  198.51.100.37:51735   192.168.10.175:51735  203.0.113.80:443      203.0.113.80:443
icmp 198.51.100.37:1       192.168.10.175:1      203.0.113.80:1        203.0.113.80:1
udp  198.51.100.37:50211   192.168.10.176:50211  203.0.113.200:443     203.0.113.200:443
tcp  198.51.100.37:1024    192.168.10.177:51734  203.0.113.80:443      203.0.113.80:443
Total number of translations: 5
```

Come si legge, riga per riga:

- la colonna **Pro** dice il protocollo; le altre quattro sono i quattro nomi di 45.3, nell'ordine inside global, inside local, outside local, outside global, ciascuno con la sua porta;
- le prime due righe sono due schede del browser del PC `.175` verso il sito del fornitore, porta 443: l'**inside global** è sempre `198.51.100.37`, e il router ha **tenuto** le porte di origine originali;
- la riga `icmp` è il ping del PC: ICMP non ha porte, e il router usa al loro posto l'**identificativo** del messaggio di eco, che qui vale 1;
- la riga `udp` verso la porta 443 è il browser del PC `.176` che apre il sito dell'officina con HTTP/3, sopra UDP (ricordi QUIC in L22);
- l'ultima riga è la più interessante: il PC `.177` ha scelto come origine la stessa porta 51734 già usata dal `.175` verso lo stesso server. Due traduzioni con `198.51.100.37:51734` verso `203.0.113.80:443` sarebbero indistinguibili, quindi il router ha assegnato al `.177` un'altra porta libera, **1024**. È il caso della Figura 45.3. Il numero preciso che sceglie dipende dalla versione del software.

Il secondo comando dà il quadro d'insieme:

```
R1-OFFICINA# show ip nat statistics
Total active translations: 5 (0 static, 5 dynamic; 5 extended)
Outside interfaces:
  GigabitEthernet0/0/0
Inside interfaces:
  GigabitEthernet0/0/1.10, GigabitEthernet0/0/1.20, GigabitEthernet0/0/1.30
  GigabitEthernet0/0/1.40, GigabitEthernet0/0/1.50, GigabitEthernet0/0/1.60
  GigabitEthernet0/0/1.99
…
Expired translations: 37
Dynamic mappings:
-- Inside Source
[Id: 1] access-list 1 interface GigabitEthernet0/0/0 refcount 5
…
```

- **Total active translations:** quante righe ci sono adesso; *extended* vuol dire «con le porte», come quelle del PAT.
- **Outside / Inside interfaces:** è il primo controllo da fare quando il NAT non va. Un'interfaccia che manca qui è un'interfaccia senza `ip nat inside` o `ip nat outside`.
- **Dynamic mappings:** la regola, con l'ACL e l'interfaccia; *refcount* conta le traduzioni che la usano.
- Le righe finali, che qui abbiamo tagliato con `…`, contano i pacchetti scartati per vari motivi e cambiano molto fra versioni.

Le traduzioni dinamiche **scadono** da sole dopo un periodo di inattività: pochi minuti per UDP, di più per una connessione TCP aperta (i valori predefiniti dipendono dalla versione). Per svuotare la tabella subito, per esempio dopo aver cambiato la regola, c'è:

```
R1-OFFICINA# clear ip nat translation *
```

Cancella tutte le traduzioni **dinamiche** (le statiche restano, perché fanno parte della configurazione). Le connessioni in corso possono interrompersi, e in quel caso i dispositivi dovranno riaprirle: in orario di lavoro, avvisa prima.

> **All'esame.** Saper leggere `show ip nat translations` è il cuore dell'obiettivo 4.3. Ricorda l'ordine delle colonne (inside global **prima** di inside local) e che nel PAT l'inside global si ripete su tutte le righe, con porte diverse. Packet Tracer mostra la stessa tabella, ma il suo `show ip nat statistics` è più corto, e le porte che sceglie possono essere diverse da quelle di un router vero.

<a id="q-l45-05"></a>
**Ferma e prova · Q-L45-05** · *lettura di un output*

In questa riga, qual è l'indirizzo **privato** del dispositivo, e a quale porta del router arriverà la risposta del server?

```
tcp  198.51.100.37:1031   192.168.10.201:49170  203.0.113.80:443      203.0.113.80:443
```

<details>
<summary>Riscontro</summary>

L'indirizzo privato è l'**inside local**, la **seconda** colonna: `192.168.10.201` (l'etichettatrice del magazzino), porta 49170. Il server ha visto la connessione arrivare da `198.51.100.37:1031`, quindi la risposta arriverà alla porta **1031** dell'indirizzo pubblico; il router la tradurrà in `192.168.10.201:49170`. Se hai letto l'indirizzo privato nella prima colonna, ricorda: l'output mette l'inside global per primo.

</details>

---

<a id="l45_7"></a>
## 45.7 NAT statico e dinamico: il laboratorio di analisi

L'officina usa solo il PAT, ma all'esame, e nel lavoro, incontrerai anche le altre due forme. Le vediamo in un caso indipendente.

Il **Laboratorio Analisi Bruni** ha una rete interna `10.1.1.0/24` e un router, `RT-BRUNI`. Il provider gli ha assegnato un piccolo blocco di indirizzi pubblici, `203.0.113.64/29`: sei indirizzi utilizzabili, da `.65` a `.70`.

<a id="t-l45-03"></a>
**Tabella 45.3 · T-L45-03** · gli indirizzi pubblici del laboratorio

| Indirizzo | Uso |
| --- | --- |
| `203.0.113.65` | router del provider (gateway) |
| `203.0.113.66` | `RT-BRUNI`, interfaccia `G0/0/0` |
| `203.0.113.67` | NAT **statico** per il server dei referti `10.1.1.20` |
| `203.0.113.68`–`203.0.113.70` | gruppo per il NAT **dinamico** dei PC (tre indirizzi) |

I medici, da fuori, devono poter aprire il sito dei referti: serve un indirizzo pubblico fisso, quindi un **NAT statico**. Per i PC il titolare ha voluto un NAT dinamico, «così ognuno ha il suo indirizzo».

```
RT-BRUNI(config)# interface GigabitEthernet0/0/0
RT-BRUNI(config-if)# ip nat outside
RT-BRUNI(config-if)# interface GigabitEthernet0/0/1
RT-BRUNI(config-if)# ip nat inside
RT-BRUNI(config-if)# exit
RT-BRUNI(config)# ip nat inside source static 10.1.1.20 203.0.113.67
RT-BRUNI(config)# access-list 10 permit 10.1.1.0 0.0.0.255
RT-BRUNI(config)# ip nat pool BRUNI 203.0.113.68 203.0.113.70 netmask 255.255.255.248
RT-BRUNI(config)# ip nat inside source list 10 pool BRUNI
```

- `ip nat inside source static 10.1.1.20 203.0.113.67` lega per sempre il server al suo indirizzo pubblico. Non serve nessuna ACL: la coppia è scritta per intero. Gli indirizzi da `.67` a `.70` non stanno su nessuna interfaccia, ma appartengono alla rete fra i due router: quando il router del provider li cerca con ARP (L20), risponde `RT-BRUNI`.
- `ip nat pool BRUNI 203.0.113.68 203.0.113.70 netmask 255.255.255.248` crea il gruppo: primo indirizzo, ultimo indirizzo e maschera della rete a cui appartengono (al posto di `netmask` si può scrivere `prefix-length 29`).
- `ip nat inside source list 10 pool BRUNI` è la regola dinamica: chi è scelto dall'ACL 10 prende un indirizzo dal gruppo. Senza `overload`.

Il server `10.1.1.20` è anche dentro la rete scelta dall'ACL 10: per lui vale la traduzione statica, che ha la precedenza. Cisco consiglia comunque di evitare la sovrapposizione, escludendo quell'indirizzo dall'ACL (un `deny host 10.1.1.20` sopra il `permit`): qui l'ACL resta corta per semplicità. Se aggiungi la statica quando il NAT dinamico è già in funzione, cancella anche le vecchie traduzioni dinamiche di quell'indirizzo.

Lunedì mattina: tre PC lavorano già, il quarto non riesce ad aprire nessun sito. La tabella e le statistiche spiegano perché.

```
RT-BRUNI# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
---  203.0.113.67          10.1.1.20             ---                   ---
---  203.0.113.68          10.1.1.101            ---                   ---
---  203.0.113.69          10.1.1.102            ---                   ---
---  203.0.113.70          10.1.1.103            ---                   ---
…
RT-BRUNI# show ip nat statistics
Total active translations: 4 (1 static, 3 dynamic; 0 extended)
…
Dynamic mappings:
-- Inside Source
[Id: 1] access-list 10 pool BRUNI refcount 3
 pool BRUNI: id 1, netmask 255.255.255.248
        start 203.0.113.68 end 203.0.113.70
        type generic, total addresses 3, allocated 3 (100%), misses 6
…
```

- Le righe con `---` nella colonna del protocollo e nelle colonne «outside» sono traduzioni **semplici**: solo indirizzo ↔ indirizzo, senza porte. La prima è quella statica, sempre presente; le altre tre sono i PC che hanno preso un indirizzo del gruppo. A seconda della versione, accanto a queste possono comparire anche righe con le porte per le singole connessioni.
- `allocated 3 (100%)`: il gruppo è **esaurito**. `misses 6`: sei volte un PC ha chiesto un indirizzo e non l'ha avuto. È il quarto PC.

Le strade sono due: dare al gruppo più indirizzi (che il laboratorio non ha), o aggiungere `overload`, così i tre indirizzi del gruppo vengono condivisi con le porte. Per cambiare la regola va tolta quella vecchia; se il router rifiuta perché la regola è in uso, prima si svuota la tabella:

```
RT-BRUNI# clear ip nat translation *
RT-BRUNI# configure terminal
RT-BRUNI(config)# no ip nat inside source list 10 pool BRUNI
RT-BRUNI(config)# ip nat inside source list 10 pool BRUNI overload
```

> **Nel mondo reale · Port forwarding.** Con un solo indirizzo pubblico si può esporre anche **una sola porta**: `ip nat inside source static tcp 10.1.1.20 443 203.0.113.66 443` manda al server interno solo ciò che arriva alla porta 443 dell'indirizzo pubblico, e lascia libere le altre porte per il PAT. È il NAT statico con le porte, che nei modem-router di casa si chiama *port forwarding*. Esporre un servizio, però, vuol dire esporlo a tutta Internet: all'officina Marta raggiungerà il gestionale da casa con una VPN (L59), non così.

<a id="cg-l45-01"></a>
**Caso guidato · CG-L45-01** · la stessa configurazione, in un'altra sede

Il Laboratorio Bruni apre un punto prelievi con la rete interna `10.2.2.0/24`, il router `RT-PRELIEVI` (interno `G0/0/1`, verso il provider `G0/0/0`) e il blocco pubblico `198.51.100.80/29`, utilizzabili da `.81` a `.86`. Il gateway del provider è `.81`, il router ha `.82`, il server delle prenotazioni `10.2.2.15` va esposto con `.83`, e i PC escono **con PAT** sul gruppo `.84`–`.86`. Completa.

```
RT-PRELIEVI(config)# interface GigabitEthernet0/0/0
RT-PRELIEVI(config-if)# ip nat ________
RT-PRELIEVI(config-if)# interface GigabitEthernet0/0/1
RT-PRELIEVI(config-if)# ip nat ________
RT-PRELIEVI(config-if)# exit
RT-PRELIEVI(config)# ip nat inside source static ________ ________
RT-PRELIEVI(config)# access-list 20 permit 10.2.2.0 ________
RT-PRELIEVI(config)# ip nat pool PRELIEVI ________ ________ netmask ________
RT-PRELIEVI(config)# ip nat inside source list 20 pool PRELIEVI ________
```

<details>
<summary>Riscontro</summary>

```
RT-PRELIEVI(config)# interface GigabitEthernet0/0/0
RT-PRELIEVI(config-if)# ip nat outside
RT-PRELIEVI(config-if)# interface GigabitEthernet0/0/1
RT-PRELIEVI(config-if)# ip nat inside
RT-PRELIEVI(config-if)# exit
RT-PRELIEVI(config)# ip nat inside source static 10.2.2.15 198.51.100.83
RT-PRELIEVI(config)# access-list 20 permit 10.2.2.0 0.0.0.255
RT-PRELIEVI(config)# ip nat pool PRELIEVI 198.51.100.84 198.51.100.86 netmask 255.255.255.248
RT-PRELIEVI(config)# ip nat inside source list 20 pool PRELIEVI overload
```

Controlli: nella regola statica viene **prima** l'indirizzo interno, poi quello pubblico; la wildcard di una /24 è `0.0.0.255`; la maschera del gruppo è quella del blocco /29, `255.255.255.248`; `overload` trasforma il NAT dinamico in PAT sul gruppo.

</details>

---

<a id="l45_8"></a>
## 45.8 Quando il NAT non funziona

Lunedì mattina il telefono squilla alle 8:10. È Luca, dalla carrozzeria: «Qui Internet non va. Il gestionale dell'officina sì, ma i siti no». Nell'officina, invece, tutto funziona.

Prima di leggere la soluzione, guarda la configurazione che hai scritto sabato in 45.5 e la lista delle interfacce di `show ip nat statistics` in 45.6. Ti manca qualcosa?

<a id="ct-l45-01"></a>
**Caso tuo · CT-L45-01** · la carrozzeria senza Internet

La carrozzeria (`192.168.10.128/27`) è collegata a `R1-OFFICINA` sull'interfaccia `G0/0/2`, con il collegamento punto-punto del provider (L37). Il gestionale `192.168.10.170` è raggiungibile, Internet no. L'ACL 1 è quella di 45.5. Trova la causa, scrivi la correzione e indica un comando per verificarla.

<details>
<summary>Soluzione</summary>

L'ACL 1 sceglie già la carrozzeria (`192.168.10.0 0.0.0.255` comprende `192.168.10.128`–`.159`), e la route di default c'è. Ma sabato hai scritto `ip nat inside` solo sulle sottointerfacce del trunk: **`G0/0/2` non è un'interfaccia inside**, e lo confermava già la lista *Inside interfaces* di 45.6. I pacchetti della carrozzeria entrano da un'interfaccia che per il NAT non è «dentro», quindi escono **senza traduzione**, con l'origine privata, e le risposte non tornano. Il gestionale funziona perché è un traffico interno, che il NAT non tocca.

```
R1-OFFICINA(config)# interface GigabitEthernet0/0/2
R1-OFFICINA(config-if)# ip nat inside
```

Verifica: `show ip nat statistics` deve elencare `GigabitEthernet0/0/2` fra le *Inside interfaces*; poi, mentre Luca apre un sito, `show ip nat translations` deve mostrare righe con un inside local della carrozzeria, per esempio `192.168.10.130`, il PC di Luca.

</details>

Le cause di un NAT che non va sono poche, e conviene controllarle sempre nello stesso ordine.

<a id="t-l45-04"></a>
**Tabella 45.4 · T-L45-04** · errori tipici del NAT e come si vedono

| Errore | Sintomo | Dove lo vedi |
| --- | --- | --- |
| `ip nat inside` mancante su un'interfaccia interna | una sola rete interna non esce | *Inside interfaces* in `show ip nat statistics` |
| `ip nat inside` e `ip nat outside` invertiti | nessuno esce | le due liste di `show ip nat statistics` |
| ACL che non sceglie gli indirizzi giusti (wildcard sbagliata, rete dimenticata) | alcuni dispositivi escono, altri no; nessuna riga nella tabella per loro | `show access-lists` e `show running-config` |
| `overload` dimenticato | escono insieme solo tanti dispositivi quanti sono gli indirizzi pubblici: con il solo indirizzo dell'interfaccia, uno alla volta | `show running-config \| include ip nat` |
| gruppo esaurito nel NAT dinamico | i primi escono, gli ultimi no | `allocated … (100%)` e `misses` in `show ip nat statistics` |
| route di default mancante o sbagliata | nessuno esce, e la tabella resta vuota | `show ip route` |
| regola cambiata con traduzioni vecchie ancora attive | comportamento «misto» per qualche minuto | `show ip nat translations`; poi `clear ip nat translation *` |

> **Nel mondo reale · IPv6 senza NAT.** Da oggi `R1-OFFICINA` ha anche l'indirizzo IPv6 della WAN, `2001:db8:4f2a::2/64`, e il provider risponde a `2001:db8:4f2a::1`. La route di default di L38, che passava per il link-local della scatoletta, va sostituita come quella IPv4: prima l'indirizzo, con `ipv6 address 2001:db8:4f2a::2/64` su `G0/0/0`, poi `no ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1` e `ipv6 route ::/0 2001:db8:4f2a::1`. Il provider, da parte sua, manda ora a R1 tutto il prefisso dell'officina. Per IPv6 **non c'è nessuna traduzione**: ogni dispositivo dell'officina ha già un indirizzo globale del prefisso `2001:db8:4f2a:1000::/56` (L19), e i pacchetti escono e rientrano con gli indirizzi veri. Il NAT di IPv4 è nato per la scarsità di indirizzi, che in IPv6 non esiste. La protezione che il NAT dava «per caso» (da fuori non si raggiungono i dispositivi interni) in IPv6 la dà un filtro vero, sul router o su un firewall: lo vedrai nella Parte VIII. Esistono meccanismi di traduzione per IPv6 (per esempio NAT64, per far parlare reti solo IPv6 con server solo IPv4), ma sono oltre il programma.

---

<a id="l45_9"></a>
## 45.9 Laboratorio: il PAT dell'officina

<a id="a-l45-01"></a>
**Attività · A-L45-01** · configurare e verificare il PAT

Costruisci questa rete e salvala come `L45_nat.pkt`, con gli indirizzi configurati e senza NAT. La topologia è semplificata rispetto all'officina vera: al posto del trunk con le sottointerfacce, `R1-OFFICINA` (un ISR4331) ha la sola rete dell'ufficio su `G0/0/1`, `192.168.10.161/27`, con uno switch e due PC, `PC-UFFICIO1` (`192.168.10.175`) e `PC-UFFICIO2` (`192.168.10.176`), gateway `.161`. Su `G0/0/0` ha `198.51.100.37/30`, collegata al router `PROVIDER` (`198.51.100.38`), dietro il quale c'è il server `SITO-FORNITORE` `203.0.113.80` con il servizio web attivo. Il router `PROVIDER` **non** ha route verso le reti private, come un vero router di Internet.

1. Dalla CLI di `R1-OFFICINA` lancia `ping 203.0.113.80` (nel file manca di proposito la route di default). Poi aggiungila, `ip route 0.0.0.0 0.0.0.0 198.51.100.38`, e ripeti.
2. Dal *Command Prompt* di `PC-UFFICIO1` lancia lo stesso ping. Annota i due risultati: quello del router e quello del PC.
3. Configura il PAT: `ip nat outside` su `G0/0/0`, `ip nat inside` su `G0/0/1`, `access-list 1 permit 192.168.10.160 0.0.0.31`, e la regola `ip nat inside source list 1 interface GigabitEthernet0/0/0 overload`.
4. Ripeti il ping da `PC-UFFICIO1`. Poi, da tutti e due i PC, apri `http://203.0.113.80` nel *Web Browser* della scheda *Desktop*.
5. Subito dopo, su `R1-OFFICINA`: `show ip nat translations` e `show ip nat statistics`.
6. `clear ip nat translation *`, poi di nuovo `show ip nat translations`.
7. Salva con un altro nome, `L45_nat_fatto.pkt`, così il file di partenza resta pulito.

<details>
<summary>Che cosa aspettarsi</summary>

1. Senza la route, nessuna risposta: `R1-OFFICINA` non sa dove mandare il pacchetto. Con la route il ping dal router riesce.
2. Dal PC, invece, niente: è il problema di 45.1. La strada verso Internet c'è, ma i pacchetti escono con l'origine `192.168.10.175` e `PROVIDER` non sa come rispondere. In modalità *Simulation* puoi vedere la richiesta arrivare al server e la risposta fermarsi su `PROVIDER`.
3. Nessun messaggio: la configurazione del NAT non produce avvisi.
4. Il ping risponde (il primo può andare perso per ARP) e la pagina si apre da tutti e due i PC.
5. Righe `tcp` con inside global `198.51.100.37` per entrambi i PC e outside `203.0.113.80:80`; per il ping di `PC-UFFICIO1`, righe `icmp` con l'identificativo al posto della porta. Packet Tracer sceglie le porte a modo suo: le porte dei PC possono essere numeri di poco superiori a 1023, e la tabella non ha la riga finale con il totale. Le statistiche sono più corte di quelle di 45.6, ma riportano le interfacce inside e outside.
6. La tabella è vuota (o ricompare subito qualche riga, se un PC sta ancora comunicando). Le righe `icmp` spariscono comunque da sole dopo circa un minuto.

Se in Packet Tracer il PC non esce subito dopo il punto 3 e la configurazione è giusta, salva sul router e nel file, chiudi e riapri: a volte il NAT del simulatore si comporta bene solo dopo. Se continua a non uscire, controlla le due liste di interfacce in `show ip nat statistics` e la wildcard dell'ACL: `0.0.0.31` per una /27.

</details>

<a id="a-l45-02"></a>
**Attività · A-L45-02** · variante senza istruzioni: il Laboratorio Bruni

Costruisci e salva come `L45_nat_bruni.pkt` la rete di 45.7, con `RT-BRUNI`, il server dei referti `10.1.1.20`, quattro PC da `10.1.1.101` a `10.1.1.104`, il router del provider `203.0.113.65` e, dietro di lui, il PC `MEDICO` `198.51.100.77`. Configura gli indirizzi e, su `RT-BRUNI`, la route di default `ip route 0.0.0.0 0.0.0.0 203.0.113.65`; il router del provider non ha route verso `10.1.1.0/24`. Fermati prima del NAT.

Obiettivi, senza passi guidati:

1. il `MEDICO` apre `http://203.0.113.67` e vede la pagina del server dei referti;
2. i PC escono con il NAT dinamico sul gruppo `203.0.113.68`–`203.0.113.70`; verifica che il quarto PC resti fuori e trova la prova nelle statistiche;
3. trasforma il NAT dinamico in PAT sul gruppo e verifica che escano tutti e quattro.

<details>
<summary>Che cosa aspettarsi</summary>

1. Con il solo NAT statico, il `MEDICO` raggiunge il server; in `show ip nat translations` compare la riga fissa `203.0.113.67 ↔ 10.1.1.20` e, durante la visita, una riga `tcp` con outside `198.51.100.77`.
   In Packet Tracer le righe possono mostrare numeri di porta **anche senza PAT**, qui e al punto 2. Su IOS vero, per una traduzione statica o dinamica che cambia solo l'indirizzo, la riga che lega inside local e inside global non ha porte.
2. Dopo il traffico dei primi tre PC, il quarto non esce; le statistiche mostrano il gruppo al 100%. Packet Tracer può non riportare il contatore `misses`, ma basta la prova pratica: in tabella ci sono tre soli indirizzi del gruppo, e il quarto PC non esce.
3. Dopo `clear ip nat translation *` e la regola con `overload`, tutti e quattro escono; le righe diventano `tcp`/`icmp` con le porte, tutte con indirizzi del gruppo.

La configurazione completa è quella di 45.7. Se il `MEDICO` non vede il server, controlla che `ip nat outside` sia su `G0/0/0` e che l'ordine nella regola statica sia «interno, poi pubblico».

</details>

---

<a id="l45_10"></a>
## 45.10 Spiegalo con parole tue

<a id="e-l45-01"></a>
**Spiegalo con parole tue · E-L45-01** · *risposta aperta*

Marta ti chiede: «Prima lo faceva la scatoletta, adesso lo fa il router: ma che cosa fa, esattamente, questo PAT? E come fa a non confondere i computer?». Rispondi in 5–7 righe, usando le parole indirizzo pubblico, porta e tabella.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che i dispositivi interni hanno indirizzi che valgono solo dentro, e che fuori si presentano tutti con l'unico **indirizzo pubblico**;
- spiega che il router distingue le conversazioni con il numero di **porta**;
- spiega la **tabella** in cui il router si segna chi ha mandato che cosa, per consegnare le risposte.

**Esempio:** «I nostri computer hanno indirizzi "di casa", che fuori non valgono. Quando un computer va su Internet, il router cambia il mittente con l'unico indirizzo pubblico che il provider ci ha dato, come un centralino che fa uscire tutte le telefonate con lo stesso numero. Per non confondersi, a ogni conversazione dà un numero di interno diverso, la porta, e si segna in una tabella chi l'ha iniziata. Quando arriva la risposta, guarda il numero, controlla la tabella e la passa al computer giusto.»

</details>

---

<a id="l45_r2"></a>
## Riepilogo

- Gli indirizzi **privati** non possono fare da indirizzo di risposta su Internet. Il **NAT** sul router di confine sostituisce l'origine all'andata, la destinazione al ritorno, e tiene una **tabella delle traduzioni**.
- **Inside/outside** = di chi è l'indirizzo; **local/global** = da quale lato lo guardi. Inside local = privato del dispositivo; inside global = come lo vede Internet; outside local e global di solito coincidono.
- **NAT statico:** coppia fissa, per esporre un server (`ip nat inside source static <interno> <pubblico>`). **Dinamico:** gruppo di indirizzi, uno a testa (`ip nat pool` + `ip nat inside source list … pool …`). **PAT/overload:** tutti con un indirizzo, distinti dalle porte.
- Configurazione del PAT: `ip nat inside` / `ip nat outside` sulle interfacce, **ACL standard** come selettore (wildcard: 0 = deve coincidere, 1 = qualsiasi; «nega tutto» implicito), `ip nat inside source list 1 interface G0/0/0 overload`. Serve anche la route di default.
- L'ACL del NAT **sceglie**, non filtra: ciò che non è scelto esce senza traduzione.
- Verifica: `show ip nat translations` (inside global, inside local, outside local, outside global, con le porte), `show ip nat statistics` (interfacce, regole, gruppo), `clear ip nat translation *` (solo le dinamiche).
- **CGNAT:** NAT del provider con lo spazio `100.64.0.0/10`. **IPv6:** niente NAT, indirizzi globali e filtri veri.

---

<a id="l45_v"></a>
## 45.11 Verifica della lezione

Dodici domande; le ultime quattro ripassano L14, L22, L37 e L20. Annota la sicurezza, poi controlla nel paragrafo 45.12.

<a id="v-l45-01"></a>
### V-L45-01 · scelta singola

Che cos'è l'**inside local**?

- **A.** L'indirizzo pubblico con cui un dispositivo interno esce su Internet.
- **B.** L'indirizzo dell'interfaccia `ip nat inside` del router.
- **C.** L'indirizzo di un server di Internet visto dalla rete interna.
- **D.** L'indirizzo di un dispositivo interno così come lo vede la rete interna.

<a id="v-l45-02"></a>
### V-L45-02 · lettura di un output

```
Pro  Inside global         Inside local          Outside local         Outside global
udp  198.51.100.37:62001   192.168.10.196:62001  203.0.113.123:123     203.0.113.123:123
```

Quale dispositivo interno ha aperto questa traduzione, con quale protocollo e verso quale servizio (aiutati con le porte note di L22)?

<a id="v-l45-03"></a>
### V-L45-03 · trova l'errore

Un collega ha configurato così il PAT e nessuno esce su Internet. `G0/0/0` va al provider, `G0/0/1` alla LAN `192.168.50.0/24`. Trova i due errori.

```
interface GigabitEthernet0/0/0
 ip nat inside
interface GigabitEthernet0/0/1
 ip nat outside
access-list 1 permit 192.168.50.0 255.255.255.0
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
```

<a id="v-l45-04"></a>
### V-L45-04 · scenario

Dopo una modifica, `show ip nat statistics` mostra `type generic, total addresses 4, allocated 4 (100%), misses 23`. Gli utenti dicono che «Internet va a qualcuno sì e a qualcuno no». Che forma di NAT è configurata, che cosa sta succedendo, e qual è la correzione più semplice?

<a id="v-l45-05"></a>
### V-L45-05 · vero o falso, con motivazione

«Le telecamere della VLAN 60 non sono scelte dall'ACL 1, quindi il router scarta i loro pacchetti diretti a Internet.»

<a id="v-l45-06"></a>
### V-L45-06 · scelta singola

Quale comando rende il server `10.0.0.25` raggiungibile da Internet sempre all'indirizzo `203.0.113.10`?

- **A.** `ip nat inside source static 203.0.113.10 10.0.0.25`
- **B.** `ip nat outside source static 10.0.0.25 203.0.113.10`
- **C.** `ip nat inside source static 10.0.0.25 203.0.113.10`
- **D.** `ip nat inside source list 1 pool 203.0.113.10`

<a id="v-l45-07"></a>
### V-L45-07 · calcolo

Vuoi che l'ACL del NAT scelga **solo** l'ufficio, `192.168.10.160/27`. Scrivi la riga dell'ACL standard numero 2, e indica primo e ultimo indirizzo scelti.

<a id="v-l45-08"></a>
### V-L45-08 · riordino

Metti in ordine ciò che succede alla risposta di un server che torna verso un PC interno, in un router con PAT.

- **A.** Il router consegna il pacchetto al PC sulla rete interna.
- **B.** Il pacchetto arriva sull'interfaccia `ip nat outside` con destinazione `198.51.100.37:51734`.
- **C.** Il router cerca la porta 51734 nella tabella delle traduzioni.
- **D.** Il router instrada il pacchetto verso l'interfaccia interna giusta.
- **E.** Il router sostituisce la destinazione con `192.168.10.175:51734`.

<a id="v-l45-09"></a>
### V-L45-09 · ripasso L14 · scelta singola

Quale di questi indirizzi è **privato** e quindi, per uscire su Internet, ha bisogno del NAT?

- **A.** `172.32.4.10`
- **B.** `172.31.4.10`
- **C.** `100.64.4.10`
- **D.** `192.0.2.10`

<a id="v-l45-10"></a>
### V-L45-10 · ripasso L22 · scelta singola

Con il PAT, due PC interni aprono una connessione verso lo stesso server web, sulla stessa porta 443. Che cosa permette al router di non confondere le risposte?

- **A.** Le porte di origine, diverse nella tabella delle traduzioni.
- **B.** I MAC dei due PC.
- **C.** Il numero di sequenza TCP.
- **D.** Il TTL dei pacchetti.

<a id="v-l45-11"></a>
### V-L45-11 · ripasso L37 · scenario

Dopo il passaggio della scatoletta in bridge, il NAT è configurato correttamente ma `show ip nat translations` resta vuota e i PC non escono. In `show running-config` trovi ancora `ip route 0.0.0.0 0.0.0.0 192.168.10.246`. Perché non funziona, e come correggi?

<a id="v-l45-12"></a>
### V-L45-12 · ripasso L20 · scelta singola

Un pacchetto va dal PC `192.168.10.175` a `203.0.113.80` attraverso `R1-OFFICINA` (con PAT) e tre router del provider. Su quanti tratti il pacchetto ha come IP di **origine** `192.168.10.175`?

- **A.** Su nessuno.
- **B.** Su uno: dal PC a `R1-OFFICINA`.
- **C.** Su tutti i tratti.
- **D.** Su tutti tranne l'ultimo.

---

<a id="l45_s"></a>
## 45.12 Soluzioni ragionate

<a id="s-v-l45-01"></a>
### Soluzione V-L45-01

**Risposta corretta: D.**

- **A.** È l'**inside global**: il dispositivo interno visto da fuori.
- **B.** L'indirizzo dell'interfaccia del router non ha un nome nel NAT: `ip nat inside` dice solo da che parte sta l'interfaccia.
- **C.** È l'**outside local**.
- **D.** Corretta: inside = di un dispositivo interno; local = visto da dentro. Di solito è un indirizzo privato.

Rileggi [45.3](#l45_3).

<a id="s-v-l45-02"></a>
### Soluzione V-L45-02

L'inside local, seconda colonna, è `192.168.10.196`: un dispositivo della VLAN 20 (magazzino), un tablet con un indirizzo del pool DHCP. Per ora tutti i tablet stanno lì, anche quelli dei meccanici (L42). Il protocollo è **UDP**, la porta di destinazione **123**: è **NTP**, la richiesta dell'ora a un server esterno (L46). Il dispositivo esce come `198.51.100.37:62001`. Rileggi [45.6](#l45_6) e [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l45-03"></a>
### Soluzione V-L45-03

1. **Inside e outside invertiti**: `G0/0/0`, verso il provider, deve essere `ip nat outside`; `G0/0/1`, verso la LAN, `ip nat inside`.
2. **Wildcard sbagliata**: `255.255.255.0` è una maschera, non una wildcard. La riga giusta è `access-list 1 permit 192.168.50.0 0.0.0.255`.

La regola `ip nat inside source …` è corretta. Rileggi [45.5](#l45_5) e la tabella [T-L45-04](#t-l45-04).

<a id="s-v-l45-04"></a>
### Soluzione V-L45-04

È un **NAT dinamico con gruppo**, senza `overload`: lo dice la riga del pool, con 4 indirizzi tutti assegnati. I primi quattro dispositivi hanno preso un indirizzo a testa; gli altri chiedono e non ottengono niente (`misses 23`). La correzione più semplice è aggiungere **`overload`** alla regola (dopo `clear ip nat translation *`, se il router non permette di cambiarla): i quattro indirizzi diventano condivisibili con le porte. Rileggi [45.7](#l45_7).

<a id="s-v-l45-05"></a>
### Soluzione V-L45-05

**Falso.** L'ACL del NAT **sceglie** chi tradurre, non filtra. I pacchetti delle telecamere escono **senza traduzione**, con origine `192.168.11.x`, e si perdono perché le risposte non possono tornare. Per scartarli davvero serve un'ACL che filtri (L55, L56). Rileggi [45.5](#l45_5).

<a id="s-v-l45-06"></a>
### Soluzione V-L45-06

**Risposta corretta: C.**

- **A.** Ordine invertito: nella regola statica viene prima l'indirizzo **interno**, poi quello pubblico.
- **B.** `outside source` traduce gli indirizzi dei dispositivi **esterni**: non è il nostro caso.
- **C.** Corretta.
- **D.** È la forma della regola dinamica, e `pool` vuole il nome di un gruppo, non un indirizzo.

Rileggi [45.7](#l45_7).

<a id="s-v-l45-07"></a>
### Soluzione V-L45-07

`access-list 2 permit 192.168.10.160 0.0.0.31`. Una /27 ha maschera `255.255.255.224`; la wildcard è il complemento, 255 − 224 = **31**. Sceglie da **`192.168.10.160`** a **`192.168.10.191`** (160 + 31). Rileggi [45.5](#l45_5).

<a id="s-v-l45-08"></a>
### Soluzione V-L45-08

**Ordine corretto: B, C, E, D, A.**

Da fuori verso dentro il router prima **traduce** (cerca e sostituisce la destinazione) e poi **instrada**. Rileggi il riquadro «Prima la strada, poi la traduzione» in [45.5](#l45_5).

<a id="s-v-l45-09"></a>
### Soluzione V-L45-09

**Risposta corretta: B.**

- **A.** `172.32` è fuori dal blocco `172.16.0.0/12`, che si ferma a `172.31`: è pubblico.
- **B.** Corretta: `172.31.4.10` è nell'ultimo pezzo del blocco privato `172.16.0.0/12`.
- **C.** `100.64.0.0/10` è lo spazio condiviso dei provider (CGNAT), non un blocco RFC 1918.
- **D.** `192.0.2.0/24` è un blocco di documentazione.

Rileggi [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

<a id="s-v-l45-10"></a>
### Soluzione V-L45-10

**Risposta corretta: A.**

- **A.** Corretta: ogni connessione ha la sua porta di origine; se due coincidono, il router ne assegna una diversa nell'inside global.
- **B.** I MAC dei PC non escono dalla rete locale, e il router non li usa per il NAT.
- **C.** I numeri di sequenza servono a TCP per ordinare i byte, non al router per smistare.
- **D.** Il TTL serve a evitare che i pacchetti girino per sempre.

Rileggi [22.2 in L22](L22_tcp_udp.md#l22_2).

<a id="s-v-l45-11"></a>
### Soluzione V-L45-11

La route di default punta ancora alla scatoletta (`192.168.10.246`), che in bridge non ha più quell'indirizzo e il transito non esiste più: il next hop non è raggiungibile e la route non viene usata. Senza una strada verso Internet il router non fa uscire i pacchetti e non crea traduzioni. Correzione: `no ip route 0.0.0.0 0.0.0.0 192.168.10.246` e `ip route 0.0.0.0 0.0.0.0 198.51.100.38`. Rileggi [37.3 in L37](L37_statiche_ipv4.md#l37_3).

<a id="s-v-l45-12"></a>
### Soluzione V-L45-12

**Risposta corretta: B.**

- **A.** Sul primo tratto il pacchetto non è ancora stato tradotto.
- **B.** Corretta: `R1-OFFICINA` sostituisce l'origine con `198.51.100.37`, che resta tale su tutti i tratti successivi.
- **C.** Sarebbe vero senza NAT, che è proprio l'eccezione alla regola «gli IP restano».
- **D.** La traduzione avviene al primo router, non all'ultimo.

Rileggi [20.5 in L20](L20_arp.md#l20_5).

---

<a id="l45_k"></a>
## 45.13 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L45-01 | Perché un indirizzo privato non può uscire su Internet senza NAT? | Le risposte non possono tornare: nessun router di Internet instrada gli indirizzi privati |
| K-L45-02 | Inside local e inside global? | Il dispositivo interno visto da dentro (privato) e visto da fuori (pubblico) |
| K-L45-03 | Statico, dinamico, PAT: uno per uno? | Coppia fissa; gruppo, uno a testa; tutti su un indirizzo, distinti dalle porte |
| K-L45-04 | Le tre parti della configurazione del PAT? | `ip nat inside`/`outside`; ACL che sceglie; `ip nat inside source list … interface … overload` |
| K-L45-05 | Wildcard di una /24 e di una /27? | `0.0.0.255` e `0.0.0.31` |
| K-L45-06 | Che cosa succede a un pacchetto non scelto dall'ACL del NAT? | Esce senza traduzione: l'ACL del NAT non filtra |
| K-L45-07 | Ordine delle colonne di `show ip nat translations`? | Pro, inside global, inside local, outside local, outside global |
| K-L45-08 | Come si vede un gruppo esaurito? | `allocated … (100%)` e `misses` in `show ip nat statistics` |
| K-L45-09 | Che cosa cancella `clear ip nat translation *`? | Tutte le traduzioni dinamiche (non le statiche) |
| K-L45-10 | Che cos'è il CGNAT? | NAT del provider che mette molti clienti dietro pochi indirizzi pubblici, con lo spazio `100.64.0.0/10` |

---

<a id="l45_f"></a>
## Fonti della lezione

- P. Srisuresh, M. Holdrege, *IP Network Address Translator (NAT) Terminology and Considerations*, RFC 2663, 1999.
- P. Srisuresh, K. Egevang, *Traditional IP Network Address Translator (Traditional NAT)*, RFC 3022, 2001 (NAT e NAPT).
- Y. Rekhter e altri, *Address Allocation for Private Internets*, RFC 1918, 1996.
- J. Weil e altri, RFC 6598, 2012 (spazio condiviso `100.64.0.0/10`, CGNAT).
- Cisco, *IP Addressing Configuration Guide, Cisco IOS XE 17.x*, capitoli sul NAT: terminologia inside/outside local/global, `ip nat inside source`, `ip nat pool`, `show ip nat translations`, `show ip nat statistics`, tempi di scadenza; scelta della porta in caso di conflitto (non riscontrato).
- Cisco, *NAT Configuration Guide, Cisco IOS XE 17* (Catalyst 9000): precedenza della regola statica, cautela nel cancellare le traduzioni attive, https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr3-fwd/nat/nat-configuration-guide/nat.html.
- Cisco Packet Tracer, guida in linea, domande frequenti: `overload` aggiunto da solo con la forma `interface`, voci ICMP che scadono dopo un minuto, https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm.
- Cisco Networking Academy, attività *Packet Tracer* 6.4.5 *Configure Static NAT* e 6.6.7 *Configure PAT*, copie dell'Università di Radford: <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/6.4.5%20Packet%20Tracer%20-%20Configure%20Static%20NAT.docx>, <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/6.6.7%20Packet%20Tracer%20-%20Configure%20PAT.docx>.
- W. Odom, *Config Lab: Static NAT 1* e *Dynamic NAT 1*, <https://www.certskills.com/clab126/>, <https://www.certskills.com/clab127/>: porte mostrate da Packet Tracer anche senza PAT.
- W. Odom, *Config Lab: Interface PAT 1*, https://www.certskills.com/clab128/: salvare e riaprire il file se il NAT di Packet Tracer non parte.
- Cisco Networking Academy, Packet Tracer: formato dell'output sull'ISR4331. Controllalo nella versione che usi.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 4.3.

Gli output sono ricostruiti e abbreviati a scopo didattico; le porte e i contatori sono d'esempio. Il Laboratorio Analisi Bruni e il suo punto prelievi sono inventati.

---

[← Lezione 44 · DNS](L44_dns.md) · [Indice](../README.md#indice) · [Lezione 46 · Syslog e orologi →](L46_syslog_ntp.md)
