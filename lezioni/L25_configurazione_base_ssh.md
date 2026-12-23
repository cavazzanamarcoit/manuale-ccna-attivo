<a id="l25"></a>
# Lezione 25 · Configurazione di base e accesso SSH

*Parte IV · Le mani sugli apparati*

| | |
| --- | --- |
| **Durata** | Circa due ore. La pausa naturale è dopo il paragrafo 25.4. |
| **Ti serve** | Quaderno, Packet Tracer e il file `L24_primo_switch.pkt` dell'attività A-L24-01. |
| **Prima di questa lezione** | [L24 Primo incontro con Cisco IOS](L24_ios.md) (modalità, salvataggio). Ti servono anche le porte di SSH e Telnet di [22.5 in L22](L22_tcp_udp.md#l22_5) e la rete di gestione del piano di [17.4 in L17](L17_subnetting_3.md#l17_4). |
| **Esame CCNA v2.0** | 4.1: configurare gli apparati con **utenti locali** per la gestione (la parte AAA, con server centrali, è in L54). 2.1.d: l'interfaccia virtuale dello switch (**SVI**). È anche la configurazione di partenza di quasi tutte le simulazioni d'esame. |

**Alla fine di questa lezione saprai:**

1. proteggere l'accesso con **`enable secret`**, gli **utenti locali** e `login local`, e spiegare i **limiti** di `service password-encryption`;
2. scrivere un **banner** di avviso e impostare `exec-timeout` e `logging synchronous`;
3. dare allo switch un **indirizzo di gestione** su una SVI nella VLAN 99, con **`ip default-gateway`**;
4. attivare **SSH versione 2** (nome di dominio, chiavi RSA, linee `vty`) e chiudere la porta a Telnet;
5. verificare il lavoro con `show running-config`, `show ip interface brief`, `show ip ssh`, `show users` e un accesso di prova.

---

<a id="l25_1"></a>
## 25.1 Il problema di oggi: «nessuno deve entrare nello switch»

Il giorno dopo il primo incontro con lo switch, Marta torna sul discorso. Ieri ha visto una cosa che non le è piaciuta: hai collegato il cavo azzurro, hai premuto Invio, hai scritto `enable`, e lo switch ti ha dato il prompt con il `#`. Nessuna password, nessuna domanda.

> «Quindi chiunque entri in ufficio con quel cavetto può fare quello che vuole con il nostro switch? Quando sarà in funzione, lì dentro passerà tutto: il gestionale, le fatture, le telecamere. Nessuno deve entrare nello switch, tranne voi due.»

Il tecnico aggiunge la sua richiesta: quando lo switch sarà nell'armadio, lui vuole gestirlo **dal suo portatile**, dalla rete, senza andare ogni volta con il cavo. «Ma non in chiaro», precisa, e ti guarda come se dovessi sapere che cosa intende.

Oggi chiudi le porte dello switch, una per una, e ne apri una sola, sicura.

<a id="l25_p"></a>
### Prova a indovinare

<a id="p-l25-01"></a>
**Prova a indovinare · P-L25-01** · *previsione*

Il tecnico entra nello switch dalla rete con **Telnet** e scrive la sua password. Un curioso, sulla stessa rete, registra il traffico con un programma come quello di L20. Che cosa vede?

- **A.** Niente: gli apparati Cisco cifrano sempre le password.
- **B.** La password in chiaro, lettera per lettera, e tutti i comandi.
- **C.** Solo che c'è stata una connessione sulla porta 22.
- **D.** La password, ma nella forma cifrata «tipo 7».

<a id="p-l25-02"></a>
**Prova a indovinare · P-L25-02** · *previsione*

Dopo il comando `service password-encryption`, nella configurazione una password compare così: `password 7 08045F4B04090C185F38030825660829317870`. Quanto è protetta?

- **A.** Molto: senza conoscere la password non si può risalire al testo.
- **B.** Per niente: è la password scritta lettera per lettera in esadecimale.
- **C.** Come la password di `enable secret`.
- **D.** Poco: non si legge a colpo d'occhio, ma si decifra in un istante.

Le risposte arriveranno nei paragrafi 25.3 e 25.6.

<a id="l25_r"></a>
### Cosa ti serve già sapere

<a id="r-l25-01"></a>
**Controllo lampo · R-L25-01**

Partendo da `SW1-UFFICIO>`, con quali comandi arrivi alla configurazione globale? Come si chiama il prompt che vedi?

<details>
<summary>Riscontro</summary>

`enable` e poi `configure terminal`: il prompt diventa `SW1-UFFICIO(config)#`. Rileggi [24.4 in L24](L24_ios.md#l24_4).

</details>

<a id="r-l25-02"></a>
**Controllo lampo · R-L25-02**

Su quale trasporto e quale porta lavorano Telnet e SSH?

<details>
<summary>Riscontro</summary>

Entrambi su **TCP**: Telnet sulla porta **23**, SSH sulla porta **22**. Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

</details>

<a id="r-l25-03"></a>
**Controllo lampo · R-L25-03**

Nel piano VLSM dell'officina, qual è la rete di **gestione**, e quale indirizzo fa da gateway?

<details>
<summary>Riscontro</summary>

`192.168.10.224/28`, con gateway il primo host, **`192.168.10.225`**. Gli host vanno da `.225` a `.238`; il broadcast è `.239`. Rileggi [17.4 in L17](L17_subnetting_3.md#l17_4).

</details>

---

<a id="l25_2"></a>
## 25.2 Le porte d'ingresso di uno switch

Prima di mettere lucchetti, conviene contare le porte. Uno switch si può comandare da tre ingressi.

- **La console**, che conosci: in IOS è la **linea** `line console 0`.
- **Gli accessi remoti**, attraverso la rete, con Telnet o SSH. Ogni sessione remota occupa una **linea virtuale** (*vty*, *virtual teletype*). Il 2960 ne ha sedici, numerate da 0 a 15: per questo nella running-config di L24 c'erano `line vty 0 4` e `line vty 5 15`. Sedici linee vogliono dire al massimo sedici sessioni remote contemporanee (con SSH il 2960 si ferma prima, a cinque).
- **La EXEC privilegiata**: non è un ingresso fisico, ma una porta interna. Chi entra da console o da remoto arriva in `>`; per arrivare in `#`, dove si può cambiare tutto, serve `enable`.

<a id="t-l25-01"></a>
**Tabella 25.1 · T-L25-01** · gli ingressi e i loro lucchetti

| Ingresso | Dove si configura | Switch nuovo | Dopo questa lezione |
| --- | --- | --- | --- |
| Console | `line console 0` | entra chiunque abbia il cavo, senza password | utente e password (`login local`) |
| Accesso remoto | `line vty 0 15` | nessuno: lo switch non ha un indirizzo, e le linee chiedono una password che non esiste | solo **SSH**, con utente e password |
| EXEC privilegiata | `enable secret` | basta scrivere `enable` | serve la password di enable |

Due lucchetti, quindi, uno dopo l'altro: **chi sei** (all'ingresso) e **se puoi cambiare** (all'`enable`). Sembra una complicazione, ma è utile: in futuro potrai dare a qualcuno un accesso «per guardare» senza dargli il potere di modificare.

> **Sotto il cofano · I livelli di privilegio.** IOS ha sedici livelli di privilegio, da 0 a 15. La EXEC utente è il livello **1**, la EXEC privilegiata il livello **15**. `enable` vuol dire «portami al 15». Si possono dare a un utente livelli intermedi o farlo entrare direttamente al 15 (`username … privilege 15 …`); in questa lezione lasciamo gli utenti al livello 1, così l'`enable secret` resta un secondo lucchetto.

---

<a id="l25_3"></a>
## 25.3 Le password: `enable secret`, la console e il testo in chiaro

**Una parola sulle password del libro.** Tutte le password di questa lezione sono **d'esempio**: `Esempio-Solo-Lab-1`, `Esempio-Solo-Lab-2` e così via. Servono solo in laboratorio. Su un apparato vero usa password lunghe, diverse per ogni apparato e per ogni persona, conservate in un gestore di password, e **non** usare mai quelle di un libro.

**La password di enable.** Esistono due comandi, uno vecchio e uno giusto.

- `enable password …` salva la password **in chiaro** nella configurazione: chiunque veda la running-config, o un suo backup, la legge.
- `enable secret …` salva solo un **hash** della password: un'impronta calcolata con una funzione a senso unico (la stessa idea dell'FCS di L11, ma progettata perché non si possa tornare indietro). Quando scrivi `enable`, IOS calcola l'impronta di ciò che digiti e la confronta.

Se ci sono tutti e due, **vince `enable secret`**, e IOS ignora l'altra. Usa sempre e solo `enable secret`.

```
SW1-UFFICIO(config)#enable secret Esempio-Solo-Lab-1
```

Nella running-config compare così (l'hash è abbreviato):

```
enable secret 5 $1$…
```

Il numero dopo `secret` è il **tipo** dell'impronta: **5** è un hash MD5, quello che vedi in Packet Tracer e su IOS meno recente; le versioni recenti di IOS XE usano di solito il tipo **9** (*scrypt*), molto più resistente ai tentativi di indovinare.

**La password della console.** Si configura nella linea:

```
SW1-UFFICIO(config)#line console 0
SW1-UFFICIO(config-line)#password Esempio-Solo-Lab-2
SW1-UFFICIO(config-line)#login
SW1-UFFICIO(config-line)#exec-timeout 5 0
SW1-UFFICIO(config-line)#logging synchronous
SW1-UFFICIO(config-line)#exit
```

- `password` scrive la password; **`login`** dice alla linea di **chiederla**. Senza `login`, la password resta scritta ma nessuno la chiede: è l'errore più comune.
- `exec-timeout 5 0` chiude la sessione dopo **5 minuti e 0 secondi** senza attività, così una console lasciata aperta non resta a disposizione del primo che passa. (Se non scrivi niente, il valore predefinito è 10 minuti. `exec-timeout 0 0` vorrebbe dire «mai»: da evitare.)
- `logging synchronous` evita che i messaggi di log ti spezzino a metà il comando che stai scrivendo: IOS, dopo un messaggio, ristampa la tua riga.

**Il problema del testo in chiaro.** Guarda come compare ora la console nella running-config:

```
line con 0
 exec-timeout 5 0
 password Esempio-Solo-Lab-2
 logging synchronous
 login
```

La password è leggibile da chiunque veda lo schermo o un backup della configurazione. Per questo esiste un comando globale:

```
SW1-UFFICIO(config)#service password-encryption
```

Da quel momento le password in chiaro della configurazione (quelle di linea, `enable password`, gli utenti creati con `password`) vengono **offuscate**:

```
line con 0
 exec-timeout 5 0
 password 7 08045F4B04090C185F38030825660829317870
 logging synchronous
 login
```

Ecco la risposta a **P-L25-02**: è la **D**. Il «tipo 7» è una codifica con una chiave **nota a tutti**: protegge solo da chi sbircia lo schermo da dietro le tue spalle; qualunque programma, o una pagina web, la riporta in chiaro in un istante. Non è vero che senza la password non si possa risalire al testo (**A**): la chiave per farlo è nota da decenni. Non è la protezione di `enable secret` (**C**), che è un hash a senso unico. E non è la password scritta lettera per lettera in esadecimale (**B**): un'offuscatura c'è, ma è debolissima.

<a id="t-l25-02"></a>
**Tabella 25.2 · T-L25-02** · come può comparire una password nella configurazione

| Nella configurazione | Che cos'è | Quanto protegge |
| --- | --- | --- |
| `password Esempio-Solo-Lab-2` | **tipo 0**: testo in chiaro | niente |
| `password 7 0804…` | **tipo 7**: offuscata da `service password-encryption` | quasi niente: si decifra subito |
| `secret 5 $1$…` | **tipo 5**: hash MD5 | buona, oggi non più la migliore |
| `secret 9 $9$…` | **tipo 9**: hash scrypt (IOS XE recente) | la migliore fra queste |

> **Errore tipico · «Ho attivato la cifratura delle password, sono al sicuro».** `service password-encryption` non cambia nulla di ciò che viaggia in rete e non rende robuste le password: le rende solo illeggibili a colpo d'occhio. Usalo, perché non costa niente, ma la protezione vera viene da `secret`, da password lunghe e da SSH.

<a id="q-l25-01"></a>
**Ferma e prova · Q-L25-01** · *scelta singola*

Nella configurazione ci sono sia `enable password Esempio-Solo-Lab-8` sia `enable secret Esempio-Solo-Lab-1`. Scrivi `enable`: quale password ti fa entrare?

- **A.** Tutte e due: IOS le prova entrambe.
- **B.** Solo `Esempio-Solo-Lab-8`, perché `enable password` è più vecchio e ha la precedenza.
- **C.** Solo `Esempio-Solo-Lab-1`, quella di `enable secret`.
- **D.** Nessuna: con due password diverse IOS blocca la EXEC privilegiata.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** IOS non le prova entrambe: se esiste `enable secret`, l'altra viene ignorata.
- **B.** È il contrario: il comando più vecchio è quello che perde.
- **C.** Giusto: `enable secret` ha sempre la precedenza.
- **D.** Nessun blocco: semplicemente vale solo una delle due. Conviene comunque cancellare l'altra con `no enable password`.

</details>

<a id="q-l25-02"></a>
**Ferma e prova · Q-L25-02** · *scelta multipla (più risposte giuste)*

Che cosa fa `service password-encryption`? Seleziona tutte le risposte corrette.

- **A.** Offusca con il tipo 7 le password di linea scritte in chiaro.
- **B.** Cifra il traffico di Telnet.
- **C.** Rende illeggibili a colpo d'occhio le password in un backup della configurazione.
- **D.** Trasforma `enable secret` in un hash più robusto.
- **E.** Protegge da chi sa decifrare il tipo 7.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C.**

- **A.** Corretta.
- **B.** Non tocca il traffico: Telnet resta in chiaro (25.6).
- **C.** Corretta: solo a colpo d'occhio.
- **D.** `enable secret` è già un hash e non viene toccato.
- **E.** Il tipo 7 si decifra con strumenti alla portata di tutti.

</details>

---

<a id="l25_4"></a>
## 25.4 Gli utenti locali

Una password condivisa ha due difetti. Chi la conosce la può passare ad altri, e se qualcuno combina un guaio non sai chi è stato. Meglio che ognuno entri con il **suo nome** e la **sua password**. Lo switch tiene un piccolo elenco di **utenti locali**, cioè scritti nella sua configurazione.

```
SW1-UFFICIO(config)#username tecnico secret Esempio-Solo-Lab-3
SW1-UFFICIO(config)#username allievo secret Esempio-Solo-Lab-4
```

Un utente per il tecnico e uno per te (il nome `allievo` l'ha scelto lui, scherzando). Anche qui usa **`secret`**, non `password`: con `password` l'utente verrebbe salvato in chiaro, o al massimo nel tipo 7.

Poi si dice alla linea di chiedere **nome e password** di un utente locale, invece della password di linea. Il comando è **`login local`**:

```
SW1-UFFICIO(config)#line console 0
SW1-UFFICIO(config-line)#login local
SW1-UFFICIO(config-line)#no password
SW1-UFFICIO(config-line)#end
```

Con `login local` la password di linea non serve più: la togli con `no password`, così nella configurazione non resta un lucchetto inutile. Al prossimo accesso dalla console lo switch chiede:

```
User Access Verification

Username: allievo
Password:
SW1-UFFICIO>enable
Password:
SW1-UFFICIO#
```

La password non compare mentre la scrivi: è normale. Prima `allievo` con la sua password, poi l'`enable secret`.

<a id="t-l25-03"></a>
**Tabella 25.3 · T-L25-03** · che cosa chiede una linea

| Nella linea | Che cosa succede all'accesso |
| --- | --- |
| niente (né `login` né `password`) | si entra **senza domande**: è lo stato di fabbrica della console. Sulle `vty` di fabbrica c'è `login`; toglierlo con `no login` aprirebbe l'accesso remoto a chiunque |
| `password …` senza `login` | la password è scritta ma **non viene chiesta** |
| `login` senza `password` | la console ti avvisa che il login resta disattivato finché non c'è una password; una sessione remota viene chiusa con `Password required, but none set` |
| `password …` e `login` | chiede la password di linea, uguale per tutti |
| `login local` | chiede **nome utente e password** di un utente locale |

> **Errore tipico · Chiudersi fuori.** Se metti `login local` sulla console **prima** di aver creato gli utenti, e poi esci, al rientro lo switch chiede un nome che non esiste. Se non avevi ancora salvato, te la cavi: togli e ridai corrente, e lo switch riparte dalla configurazione di prima (L24). Se invece avevi salvato, resta solo una procedura di recupero delle password, che richiede di riavviare lo switch e interrompere l'avvio. L'ordine sicuro è: **crea l'utente**, attiva `login local`, **prova** ad entrare con una seconda sessione (o con `exit` e un nuovo accesso dalla console mentre il tecnico ti guarda), e **solo dopo** salva.

> **Nel mondo reale · Un elenco per ogni apparato?** Con tre switch, un elenco di utenti su ciascuno si gestisce. Con trenta diventa un incubo: ogni volta che qualcuno cambia password o lascia l'azienda bisogna ripassarli tutti. Per questo le reti più grandi usano un server centrale degli utenti (**AAA**, con TACACS+ o RADIUS), e tengono sull'apparato un solo utente locale di emergenza, per quando il server non risponde. È quello che farete per il consulente esterno in L54.

<a id="q-l25-03"></a>
**Ferma e prova · Q-L25-03** · *scenario*

Sulla console c'è `password Esempio-Solo-Lab-2` e niente altro. Esiste l'utente `tecnico`. Il tecnico collega il cavo e preme Invio: che cosa gli chiede lo switch? E che cosa bisogna scrivere nella linea perché gli chieda il suo nome utente?

<details>
<summary>Riscontro</summary>

**Niente**: senza `login`, la password è scritta ma non viene chiesta, e si entra direttamente in `SW1-UFFICIO>`. Perché chieda nome e password dell'utente serve **`login local`** nella `line console 0` (e conviene togliere la password di linea con `no password`). Rileggi la tabella 25.3.

</details>

> **Pausa.** Se ti serve, fermati qui e salva il laboratorio. Quando riprendi, ripeti a voce: perché `secret` e non `password`, che cosa fa `login local`, e perché il tipo 7 non è una vera protezione.

---

<a id="l25_5"></a>
## 25.5 Un indirizzo per lo switch: la SVI di gestione

Per entrare dalla rete, lo switch deve avere un **indirizzo IP**, come un qualunque host. Ma su quale porta? Ricordi L12: uno switch inoltra i frame guardando i MAC, e per farlo non ha bisogno di alcun indirizzo IP. Le sue porte di accesso sono porte di **livello 2**, e non hanno indirizzi.

L'indirizzo si mette allora su un'interfaccia **virtuale**, che non corrisponde a nessuna presa: la **SVI** (*Switch Virtual Interface*). È come se dentro lo switch ci fosse un piccolo host, collegato a una delle sue reti.

**Un ponte verso le VLAN.** Quale rete? Qui serve un'idea che vedrai per bene in L27: una **VLAN** è una rete locale **separata**, creata dentro lo switch. Le porte di una VLAN si parlano fra loro, ma non con quelle di un'altra VLAN, come se fossero switch diversi. Ogni VLAN ha un numero. Di fabbrica tutte le porte stanno nella **VLAN 1**, ed è per questo che in L24 hai visto un'interfaccia `Vlan1`: la SVI della VLAN 1.

Il piano di L17 riserva alla gestione degli apparati una rete a parte, `192.168.10.224/28`, separata dagli utenti: è la **VLAN 99, GESTIONE**. Separare la gestione è una buona pratica: i PC degli utenti, anche se infettati da un programma ostile, non arrivano facilmente agli apparati. La VLAN 1, che tutti gli switch del mondo usano di fabbrica, si lascia perdere per la gestione; il perché lo approfondirai in L27 e L28.

Nel piano, il tecnico ha già distribuito gli indirizzi di questa rete: a `SW1-UFFICIO` tocca **`192.168.10.226/28`**, e il gateway è il primo host, **`192.168.10.225`**. Sul banco di prova il tecnico collega il suo portatile alla porta **`FastEthernet0/22`**, con l'indirizzo `192.168.10.233/28`.

I passi sono tre: creare la VLAN, mettere nella VLAN la porta del portatile, dare l'indirizzo alla SVI.

```
SW1-UFFICIO(config)#vlan 99
SW1-UFFICIO(config-vlan)#name GESTIONE
SW1-UFFICIO(config-vlan)#exit
SW1-UFFICIO(config)#interface FastEthernet0/22
SW1-UFFICIO(config-if)#description Gestione - portatile del tecnico (banco di prova)
SW1-UFFICIO(config-if)#switchport mode access
SW1-UFFICIO(config-if)#switchport access vlan 99
SW1-UFFICIO(config-if)#exit
SW1-UFFICIO(config)#interface vlan 99
SW1-UFFICIO(config-if)#description Gestione SW1
SW1-UFFICIO(config-if)#ip address 192.168.10.226 255.255.255.240
SW1-UFFICIO(config-if)#no shutdown
SW1-UFFICIO(config-if)#exit
SW1-UFFICIO(config)#ip default-gateway 192.168.10.225
```

Che cosa hai fatto, riga per riga:

- `vlan 99` crea la VLAN e ti porta in `(config-vlan)#`; `name GESTIONE` le dà un nome leggibile.
- Sulla porta `FastEthernet0/22`: `description` è un'etichetta per gli esseri umani (la ritroverai in L26); `switchport mode access` dice che la porta serve un solo dispositivo finale; `switchport access vlan 99` la mette nella VLAN 99. Il significato preciso di questi comandi è in L27; per ora basta l'idea.
- `interface vlan 99` crea la SVI; `ip address` le dà indirizzo e **maschera** (`/28` = `255.255.255.240`, L15); **`no shutdown`** la accende.
- `ip default-gateway` dice allo switch **a chi mandare** i pacchetti per le reti diverse dalla sua, esattamente come il gateway di un PC (L13). Senza, lo switch risponderebbe solo agli host della sua rete di gestione.

Quando la SVI si accende, lo switch lo annuncia:

```
%LINK-5-CHANGED: Interface Vlan99, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan99, changed state to up
```

**Quando una SVI è davvero attiva.** Una SVI funziona solo se tre condizioni sono vere insieme: la **VLAN esiste**, almeno una **porta di quella VLAN è attiva** (qui `Fa0/22`, con il portatile acceso e collegato) e la SVI **non è spenta** (`no shutdown`). Si controlla con `show ip interface brief`, un comando che userai ogni giorno:

```
SW1-UFFICIO#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/1        unassigned      YES unset  down                  down
…
FastEthernet0/22       unassigned      YES unset  up                    up
…
Vlan1                  unassigned      YES unset  administratively down down
Vlan99                 192.168.10.226  YES manual up                    up
```

Per ogni interfaccia: l'indirizzo IP, come è stato dato (`manual`, a mano), e due stati. **Status** dice se l'interfaccia è accesa e collegata, **Protocol** se funziona davvero. `administratively down` vuol dire «spenta con `shutdown`»: è la `Vlan1`, che non usiamo. Le combinazioni di questi due stati sono il cuore di L26. (In Packet Tracer la colonna *Method* può mostrare `manual` anche per le interfacce senza indirizzo, e l'ordine delle righe può cambiare.)

Se la porta del portatile fosse scollegata, `Vlan99` comparirebbe **`up` / `down`**: accesa, ma senza nessuna porta attiva nella sua VLAN.

> **Sotto il cofano · Perché `ip default-gateway` e non una route.** Uno switch di livello 2 non instrada: non sceglie strade per gli altri, ha solo bisogno di sapere dove mandare le **proprie** risposte. `ip default-gateway` serve proprio a questo, ed è usato finché lo switch non fa routing. Sugli switch di livello 3 con il routing attivo (L36) si usa invece una route di default, che vedrai in L37.

**E oggi il gateway c'è?** No: `192.168.10.225` sarà l'indirizzo del router, che arriva in L34 e comincia a lavorare per le VLAN in L36. Lo configuri adesso perché fa parte del piano e perché, quando il router arriverà, lo switch sarà già pronto. Sul banco di prova, intanto, il portatile del tecnico è nella **stessa rete** dello switch e non ha bisogno del gateway per raggiungerlo.

<a id="q-l25-04"></a>
**Ferma e prova · Q-L25-04** · *lettura di un output*

Il tecnico ha scollegato il portatile per portarlo in macchina. Tu scrivi `show ip interface brief` e vedi:

```
Vlan99                 192.168.10.226  YES manual up                    down
```

Qual è la spiegazione più probabile?

- **A.** L'indirizzo IP è sbagliato.
- **B.** Nessuna porta della VLAN 99 è attiva.
- **C.** Manca `ip default-gateway`.
- **D.** La SVI è stata spenta con `shutdown`.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Un indirizzo sbagliato non cambia lo stato dell'interfaccia: la SVI sarebbe `up/up` con l'indirizzo sbagliato.
- **B.** Giusto: l'unica porta della VLAN 99 era `Fa0/22`, e il portatile è stato scollegato.
- **C.** Il gateway serve per raggiungere altre reti; non ha effetto sullo stato della SVI.
- **D.** In quel caso vedresti `administratively down`.

</details>

<a id="cg-l25-01"></a>
**Caso guidato · CG-L25-01** · gli indirizzi di gestione degli altri switch

Nel piano dell'officina arriveranno altri due switch: `SW2-MAGAZZINO` (L28) con `.227` e `SW3-OFFICINA` (L30) con `.228`, entrambi nella rete `192.168.10.224/28`. Completa.

1. La maschera da scrivere in `ip address` è **____**.
2. Su `SW2-MAGAZZINO` il comando sulla SVI è `ip address` **____** **____**.
3. Il comando per il gateway, uguale sui tre switch, è **____**.
4. L'indirizzo più alto che puoi dare a un apparato di questa rete è **____**; il broadcast è **____**.
5. Il tecnico propone di dare a `SW3-OFFICINA` l'indirizzo `192.168.10.240`, «perché è tondo». Funziona? **____**

<details>
<summary>Riscontro</summary>

1. `/28` → **255.255.255.240** (28 uni: tre ottetti interi più 4 bit, 128 + 64 + 32 + 16 = 240).
2. `ip address 192.168.10.227 255.255.255.240`.
3. `ip default-gateway 192.168.10.225`.
4. Il blocco è di 16 indirizzi, da `.224` a `.239`: l'ultimo host è **`.238`**, il broadcast **`.239`**.
5. **No**: `.240` è fuori dal blocco `.224`–`.239`. È il primo indirizzo del blocco successivo, che nel piano di L17 è il **collegamento** `192.168.10.240/30` fra l'officina e la carrozzeria. Inoltre, con la maschera `/28`, `.240` è l'indirizzo **di rete** di quel blocco, non un host: IOS rifiuterebbe il comando `ip address`. Rileggi [15.6 in L15](L15_subnetting_1.md#l15_6).

</details>

---

<a id="l25_6"></a>
## 25.6 SSH: entrare da remoto, ma cifrato

Per entrare da remoto esistono due protocolli.

- **Telnet** (TCP, porta 23) è nato quando le reti erano piccole e fidate: trasmette **tutto in chiaro**, password comprese.
- **SSH** (*Secure Shell*, TCP, porta 22) fa la stessa cosa, ma **cifra** la sessione dall'inizio alla fine. Prima di qualunque password, client e server si accordano su una chiave segreta che nessuno, guardando il traffico, può ricavare; poi tutto viaggia cifrato. In più il server presenta una sua **chiave pubblica**, che permette al client di riconoscerlo alle connessioni successive.

Ecco la risposta a **P-L25-01**: è la **B**. Con Telnet chi registra il traffico vede la password **lettera per lettera** e ogni comando, perché nulla è cifrato. Gli apparati Cisco non cifrano il normale traffico Telnet (**A**): Telnet, così come si usa di solito, trasmette tutto in chiaro. La porta 22 (**C**) è quella di SSH; con Telnet si vedrebbe la 23, e tutto il contenuto. Il tipo 7 (**D**) riguarda solo come la password è scritta nella configurazione, non come viaggia.

<a id="f-l25-01"></a>
**Figura 25.1**

![Con Telnet, nome utente, password e comandi viaggiano in chiaro e chi intercetta il traffico li legge. Con SSH client e server si accordano su una chiave, lo switch si fa riconoscere con la sua chiave pubblica, e da quel momento chi intercetta vede solo dati cifrati.](../figure/L25/F-L25-01.svg)

Telnet e SSH a confronto: con Telnet chi ascolta legge password e comandi; con SSH vede solo dati cifrati.

**La ricetta di SSH.** Per attivare SSH su IOS servono alcuni ingredienti, in quest'ordine.

<a id="t-l25-04"></a>
**Tabella 25.4 · T-L25-04** · gli ingredienti di SSH

| N. | Ingrediente | Comando | Perché |
| --- | --- | --- | --- |
| 1 | un nome diverso da `Switch` | `hostname SW1-UFFICIO` | il nome entra nel nome delle chiavi |
| 2 | un nome di dominio | `ip domain-name officinarossi.example` | anche questo entra nel nome delle chiavi |
| 3 | le chiavi RSA | `crypto key generate rsa` (2048 bit) | sono la chiave pubblica e privata dello switch; generarle **accende** SSH |
| 4 | solo la versione 2 | `ip ssh version 2` | la versione 1 ha debolezze note |
| 5 | gli utenti | `username … secret …` | SSH chiede sempre un nome utente |
| 6 | le linee remote | `line vty 0 15` con `login local` e `transport input ssh` | gli accessi remoti chiedono un utente e accettano **solo** SSH |
| 7 | la raggiungibilità | SVI e `ip default-gateway` (25.5) | senza un indirizzo, nessuno arriva allo switch |

Il nome di dominio `officinarossi.example` è quello dell'officina nel libro: `.example` è un dominio riservato agli esempi, come gli indirizzi di documentazione. Sulle versioni recenti di IOS XE il comando si scrive anche `ip domain name` (con lo spazio); la forma con il trattino è ancora accettata.

Ecco i passi 2, 3, 4 e 6 sullo switch (il nome e gli utenti ci sono già):

```
SW1-UFFICIO(config)#ip domain-name officinarossi.example
SW1-UFFICIO(config)#crypto key generate rsa
The name for the keys will be: SW1-UFFICIO.officinarossi.example
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 2048
% Generating 2048 bit RSA keys, keys will be non-exportable...[OK]

%SSH-5-ENABLED: SSH 1.99 has been enabled
SW1-UFFICIO(config)#ip ssh version 2
SW1-UFFICIO(config)#line vty 0 15
SW1-UFFICIO(config-line)#login local
SW1-UFFICIO(config-line)#transport input ssh
SW1-UFFICIO(config-line)#exec-timeout 5 0
SW1-UFFICIO(config-line)#logging synchronous
SW1-UFFICIO(config-line)#end
```

Qualche dettaglio:

- Alla domanda sui bit, rispondi **2048**: la proposta di 512 è troppo debole, e SSH versione 2 ne richiede almeno 768 nelle versioni vecchie, 2048 in quelle recenti di IOS XE (dalla 17.10 o dalla 17.11: i documenti Cisco non concordano). In Packet Tracer l'intervallo proposto si ferma a 2048 o arriva a 4096, secondo il modello e la versione: 2048 va bene in ogni caso. Puoi anche scrivere tutto in una riga: `crypto key generate rsa modulus 2048` su IOS XE, `crypto key generate rsa general-keys modulus 2048` nelle versioni recenti di Packet Tracer.
- Il messaggio `SSH 1.99 has been enabled` vuol dire che SSH è acceso e accetta **sia** la versione 1 **sia** la 2. `ip ssh version 2` lascia solo la 2.
- **`transport input ssh`** è il comando che chiude la porta a Telnet: le linee remote accettano solo SSH. Il valore predefinito, se non scrivi niente, cambia fra apparati e versioni; non fidarti: scrivilo sempre.
- Le chiavi **non** compaiono nella running-config: IOS le tiene in una parte nascosta della NVRAM. Ci arrivano però solo quando salvi la configurazione: se riavvii senza salvare, secondo la documentazione Cisco perdi anche le chiavi. Quindi alla fine salva come sempre.

**Se manca un ingrediente**, IOS te lo dice, con messaggi come questi (le parole cambiano un po' fra versioni):

```
Switch(config)#crypto key generate rsa
% Please define a hostname other than Switch.
SW1-UFFICIO(config)#crypto key generate rsa
% Please define a domain-name first.
```

**Verifica.** `show ip ssh` dice se SSH è attivo e in quale versione:

```
SW1-UFFICIO#show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3
```

Su un apparato reale l'output ha qualche riga in più (i metodi di autenticazione, gli algoritmi), anche in mezzo a queste due: cerca la riga che comincia con `SSH Enabled`. Poi la prova vera, dal portatile del tecnico. Nel Command Prompt di un PC di Packet Tracer si scrive `ssh -l` seguito dal nome utente e dall'indirizzo; su Windows, macOS e Linux veri il comando è `ssh tecnico@192.168.10.226`.

```
C:\>ssh -l tecnico 192.168.10.226

Password:

Accesso riservato al personale autorizzato.

SW1-UFFICIO>
```

Anche qui la password non compare mentre la scrivi. Il messaggio «Accesso riservato…» è il banner che scriverai in 25.7. Per chiudere la sessione e tornare al prompt del PC si scrive `exit`.

Al primo collegamento con un client SSH vero ti viene chiesto di accettare l'**impronta** della chiave dello switch: confrontala, se puoi, con quella mostrata dallo switch, e accettala; dalla volta successiva il client si accorgerà se qualcuno si spaccia per lo switch.

Infine, chi è collegato? `show users` elenca le sessioni aperte; l'asterisco segna la tua:

```
SW1-UFFICIO#show users
    Line       User       Host(s)              Idle       Location
*  0 con 0     allievo    idle                 00:00:00
   1 vty 0     tecnico    idle                 00:00:41 192.168.10.233
```

E se il tecnico prova con Telnet, la connessione viene **rifiutata**: è esattamente ciò che volevi.

> **All'esame.** Sono domande classiche: gli ingredienti di SSH (nome non predefinito, `ip domain-name`, `crypto key generate rsa`, utenti, `login local`, `transport input ssh`); la differenza fra `login` e `login local`; `enable secret` contro `enable password`; i limiti di `service password-encryption`; una SVI `up/down` o un `ip default-gateway` mancante. Nelle simulazioni, ricordati di **salvare**.

<a id="q-l25-05"></a>
**Ferma e prova · Q-L25-05** · *scelta singola*

Sulle linee `vty` c'è `login local`, ma non c'è `transport input ssh`. Su questo apparato le linee accettano sia Telnet sia SSH. Che cosa rischi?

- **A.** Che qualcuno entri con Telnet, mandando nome utente e password in chiaro.
- **B.** Niente: con `login local` anche Telnet diventa cifrato.
- **C.** Che SSH non funzioni più.
- **D.** Che lo switch chieda la password due volte.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: per chiudere Telnet serve `transport input ssh`.
- **B.** `login local` decide **che cosa** chiedere, non **come** viaggia: Telnet resta in chiaro.
- **C.** SSH funziona lo stesso, insieme a Telnet.
- **D.** Lo switch chiede una volta il nome e la password dell'utente.

</details>

---

<a id="l25_7"></a>
## 25.7 Il quadro completo

Manca un ultimo ritocco: il **banner**, un messaggio che compare a chiunque si colleghi.

```
SW1-UFFICIO(config)#banner motd # Accesso riservato al personale autorizzato. #
```

`motd` sta per *message of the day*. Dalla console lo vedi **prima** della richiesta del nome; con SSH, di solito, compare solo **dopo** la password, come nell'esempio di 25.6. (Se vuoi un avviso che si veda prima della password anche con SSH, esiste `banner login`, che si scrive allo stesso modo; non tutti i client lo mostrano.) Il carattere `#` fa da **delimitatore**: il messaggio è tutto ciò che sta fra il primo e il secondo `#`, e quindi non può contenere quel carattere. Nella running-config IOS mostra il delimitatore come `^C`. Due consigli: scrivi un **avviso**, non un benvenuto (in molti paesi un avviso chiaro aiuta in caso di accessi abusivi); e non mettere nel banner informazioni utili a un intruso, come il modello o gli indirizzi. Meglio evitare le lettere accentate, che alcuni terminali mostrano male.

<a id="es-l25-01"></a>
**Esempio svolto · ES-L25-01** · la configurazione di base di `SW1-UFFICIO`

Ecco tutto quello che hai fatto in questa lezione, nell'ordine in cui conviene farlo su uno switch nuovo, partendo dalla configurazione di fabbrica. Le password sono d'esempio.

```
enable
configure terminal
 hostname SW1-UFFICIO
 no ip domain-lookup
 ip domain-name officinarossi.example
 enable secret Esempio-Solo-Lab-1
 service password-encryption
 username tecnico secret Esempio-Solo-Lab-3
 username allievo secret Esempio-Solo-Lab-4
 banner motd # Accesso riservato al personale autorizzato. #
 vlan 99
  name GESTIONE
 interface FastEthernet0/22
  description Gestione - portatile del tecnico (banco di prova)
  switchport mode access
  switchport access vlan 99
 interface vlan 99
  description Gestione SW1
  ip address 192.168.10.226 255.255.255.240
  no shutdown
 ip default-gateway 192.168.10.225
 crypto key generate rsa
 ip ssh version 2
 line vty 0 15
  login local
  transport input ssh
  exec-timeout 5 0
  logging synchronous
 line console 0
  login local
  exec-timeout 5 0
  logging synchronous
 end
copy running-config startup-config
```

(I rientri servono solo a te, per vedere i blocchi: IOS li ignora. Al comando `crypto key generate rsa` rispondi 2048.) Gli utenti vengono creati **prima** di `login local`, e la console viene toccata solo alla fine: è l'ordine sicuro di 25.4.

Ecco i pezzi principali della running-config che ne risulta, nel 2960 di Packet Tracer (gli hash sono abbreviati):

```
SW1-UFFICIO#show running-config
…
service password-encryption
!
hostname SW1-UFFICIO
!
enable secret 5 $1$…
!
no ip domain-lookup
ip domain-name officinarossi.example
!
username tecnico secret 5 $1$…
username allievo secret 5 $1$…
!
ip ssh version 2
!
…
interface FastEthernet0/22
 description Gestione - portatile del tecnico (banco di prova)
 switchport access vlan 99
 switchport mode access
!
…
interface Vlan1
 no ip address
 shutdown
!
interface Vlan99
 description Gestione SW1
 ip address 192.168.10.226 255.255.255.240
!
ip default-gateway 192.168.10.225
!
banner motd ^C Accesso riservato al personale autorizzato. ^C
!
line con 0
 exec-timeout 5 0
 logging synchronous
 login local
!
line vty 0 4
 exec-timeout 5 0
 logging synchronous
 login local
 transport input ssh
line vty 5 15
 exec-timeout 5 0
 logging synchronous
 login local
 transport input ssh
!
end
```

Come si legge, e che cosa **non** c'è:

- `line vty 0 15` è diventato due blocchi, `0 4` e `5 15`, con gli stessi comandi: IOS li mostra divisi, ma il risultato è quello che volevi.
- `no shutdown` sulla SVI non compare: è lo stato normale, e IOS mostra solo `shutdown` quando c'è.
- La **VLAN 99** non compare: sugli switch le VLAN sono salvate nel loro file (L27). Si vede con `show vlan brief`.
- Le **chiavi RSA** non compaiono: sono salvate a parte.
- Nessuna password è leggibile: le password di utenti ed enable sono hash; la console non ha più una password di linea.

**Il ragionamento in breve:** prima l'identità (nome, dominio), poi i lucchetti (enable, utenti), poi l'indirizzo (VLAN, SVI, gateway), poi SSH, e la console per ultima. Alla fine, **salva** e **prova** da una seconda sessione.

<a id="ct-l25-01"></a>
**Caso tuo · CT-L25-01** · tre errori in una configurazione

*Caso indipendente, con nomi inventati.* In un ufficio, uno switch è configurato così (estratto). Il titolare non riesce a entrare con SSH dal suo portatile, che sta in **un'altra rete**, `10.20.30.0/24`; dai portatili della rete di gestione si entra, ma con Telnet. Trova **tre** problemi e scrivi come correggerli.

```
hostname SW-STUDIO
ip domain-name studio.example
username titolare secret 5 $1$…
!
interface Vlan50
 ip address 10.50.0.2 255.255.255.0
!
line vty 0 15
 login local
 transport input telnet
```

L'apparato ha le chiavi RSA da 2048 bit e la SVI è `up/up`. Il router della rete `10.50.0.0/24` è `10.50.0.1`.

<details>
<summary>Soluzione</summary>

1. **`transport input telnet`**: le linee accettano solo Telnet, ecco perché si entra in chiaro e SSH viene rifiutato. Correzione: `transport input ssh`.
2. **Manca `ip default-gateway`**: lo switch risponde solo agli host della sua rete; il portatile in `10.20.30.0/24` non riceve mai risposta. Correzione: `ip default-gateway 10.50.0.1`.
3. **Manca `ip ssh version 2`**: SSH accetterebbe anche la versione 1, debole. Correzione: `ip ssh version 2`.

Valgono anche altre osservazioni corrette: per esempio, non si vede un `enable secret` (chi entra non può arrivare a `#`, oppure la password di enable è in chiaro in un'altra riga); manca `service password-encryption`. Poi: `copy running-config startup-config` e una prova da una seconda sessione prima di chiudere la prima.

Una buona risposta collega ogni sintomo alla sua causa: «si entra in chiaro» → `transport input`; «dall'altra rete no» → gateway.

</details>

---

<a id="l25_8"></a>
## 25.8 Laboratorio: chiudere e aprire le porte

<a id="a-l25-01"></a>
**Attività · A-L25-01** · utenti, SVI di gestione e SSH in Packet Tracer

1. **Il file.** Apri `L24_primo_switch.pkt` e salvalo subito con il nome `L25_ssh.pkt`. Lo switch si chiama già `SW1-UFFICIO` e ha `no ip domain-lookup`; il PC è collegato alla console.
2. **Il portatile del tecnico.** Aggiungi un **Laptop** (fra i dispositivi finali) e collegalo con un cavo **dritto** in rame (*Copper Straight-Through*) dalla sua porta FastEthernet0 alla porta **`FastEthernet0/22`** dello switch. Nel laptop, *Desktop → IP Configuration*: indirizzo `192.168.10.233`, maschera `255.255.255.240`, gateway `192.168.10.225`.
3. **I lucchetti.** Dalla console (o dalla scheda CLI), in configurazione globale: `enable secret`, `service password-encryption` e i due utenti, come in ES-L25-01. Controlla con `show running-config` che nessuna password sia leggibile.
4. **La gestione.** Con i comandi di 25.5 crea la VLAN 99, metti `Fa0/22` nella VLAN 99, configura la SVI e il gateway. Aspetta che l'indicatore del cavo passi da arancione a verde (circa mezzo minuto: il motivo è in L30). Torna in EXEC privilegiata e lancia `show ip interface brief`: com'è `Vlan99`?
5. **Il ping.** Dal Command Prompt del laptop: `ping 192.168.10.226`.
6. **SSH.** `ip domain-name officinarossi.example`, `crypto key generate rsa` (2048), `ip ssh version 2`, poi le linee `vty` con `login local`, `transport input ssh`, `exec-timeout`, `logging synchronous`. Verifica con `show ip ssh`.
7. **Il banner e la console.** Aggiungi il banner; solo alla fine, sulla console, `login local`. Salva con `copy running-config startup-config`.
8. **La prova.** Dal laptop: `ssh -l tecnico 192.168.10.226`. Scrivi la password dell'utente `tecnico`, poi `enable` e la password di enable. Lascia aperta la sessione, torna alla console dello switch e lancia `show users`. Alla fine, dal laptop, chiudi la sessione con `exit`: deve ricomparire `C:\>`.
9. **La controprova.** Dal laptop: `telnet 192.168.10.226`.
10. **La console.** Dal prompt `SW1-UFFICIO#` della console chiudi la sessione con `exit` e premi Invio: che cosa ti chiede lo switch?

<details>
<summary>Che cosa aspettarsi</summary>

3. Le righe `enable secret 5 …` e `username … secret 5 …` mostrano un hash; in Packet Tracer tutti gli hash di tipo 5 cominciano con la stessa sequenza, perché il simulatore usa sempre lo stesso «sale». Su un apparato vero ogni hash è diverso.
4. `Vlan99  192.168.10.226  YES manual up  up` (se vedi `up/down`, controlla che il laptop sia collegato proprio a `Fa0/22` e che l'indicatore del cavo sia verde; se vedi `administratively down`, manca `no shutdown`). La `Vlan1` resta `administratively down`.
5. Il ping risponde. Il primo pacchetto può andare perso mentre il laptop fa ARP per `.226`: è lo stesso rito di L20.
6. `SSH Enabled - version 2.0`.
7. Nessuna risposta particolare, salvo `[OK]` dopo il salvataggio. La sessione della console già aperta resta aperta: la nuova regola vale dal prossimo accesso.
8. La richiesta di password e il banner (di solito in quest'ordine); il prompt è `SW1-UFFICIO>`, e dopo `enable` diventa `SW1-UFFICIO#`. In `show users` vedi la sessione della console e una riga `vty 0` con l'utente `tecnico` e l'indirizzo `192.168.10.233`.
9. La connessione viene rifiutata: le linee accettano solo SSH. Il messaggio esatto dipende dalla versione di Packet Tracer.
10. Compaiono il banner e `Username:`: anche la console, ora, vuole un utente.

Se SSH non risponde, ripercorri gli ingredienti della tabella 25.4 nell'ordine: è quasi sempre un pezzo mancante.

</details>

<a id="a-l25-02"></a>
**Attività · A-L25-02** · variante senza istruzioni: la prova generale per il magazzino

In L28 arriverà `SW2-MAGAZZINO`. Fai una prova generale, senza guardare i passi. Lavora su una **copia**: salva il file con il nome `L25_prova_sw2.pkt`, così `L25_ssh.pkt` resta com'è per L26.

1. aggiungi un secondo 2960 e collegagli il laptop (cancella il cavo fra il laptop e SW1 e tirane uno nuovo verso la `Fa0/22` del nuovo switch). Per i comandi usa la scheda **CLI** del nuovo switch;
2. configuralo come `SW2-MAGAZZINO`, con gestione nella VLAN 99 all'indirizzo `192.168.10.227/28`, gateway `.225`, gli stessi utenti, SSH versione 2, niente Telnet, banner, console con `login local`;
3. verifica dal laptop con SSH e salva.

<details>
<summary>Che cosa aspettarsi</summary>

La configurazione è quella di ES-L25-01 con tre differenze: `hostname SW2-MAGAZZINO`, `ip address 192.168.10.227 255.255.255.240` sulla SVI, e il nome delle chiavi, che diventa `SW2-MAGAZZINO.officinarossi.example`. Il laptop non cambia indirizzo: è nella stessa rete di gestione. `ssh -l tecnico 192.168.10.227` porta al prompt `SW2-MAGAZZINO>`.

Se hai lasciato SW1 senza il laptop, la sua `Vlan99` è ora `up/down`: è normale, l'hai visto in Q-L25-04. I due switch non sono ancora collegati fra loro: lo farai con un trunk in L28.

</details>

---

<a id="l25_9"></a>
## 25.9 Spiegalo con parole tue

<a id="e-l25-01"></a>
**Spiegalo con parole tue · E-L25-01** · *risposta aperta*

Marta ti chiede: «Allora, adesso chi può entrare nello switch, e come?». Rispondile in 6–8 righe, usando le parole console, utente, password di enable, SSH e Telnet.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- distingue l'accesso dalla **console** (fisico, con il cavo) da quello dalla rete con **SSH**;
- spiega che entrambi chiedono un **utente** personale e la sua password, e che per modificare serve in più la **password di enable**;
- dice che **Telnet** è chiuso perché manda tutto in chiaro;
- non promette una sicurezza assoluta (chi ha il cavo e tempo può tentare il recupero delle password: lo switch va tenuto in un armadio chiuso).

**Esempio:** «Ci sono due strade per entrare. La prima è il cavo azzurro, attaccato direttamente allo switch: adesso chiede un nome utente e una password, e ci siamo solo io e il tecnico. La seconda è dalla rete, ma solo con SSH, che cifra tutto: anche se qualcuno registrasse il traffico, vedrebbe solo caratteri senza senso. Telnet, che manda tutto in chiaro, l'abbiamo chiuso. E anche una volta dentro, per cambiare qualcosa serve una seconda password. Resta una regola fisica: lo switch va chiuso nell'armadio, perché chi lo ha in mano può sempre provare a forzarlo.»

</details>

---

<a id="l25_r2"></a>
## Riepilogo

- Tre ingressi: **console** (`line console 0`), **accessi remoti** (`line vty 0 15`), **EXEC privilegiata** (`enable`). Due lucchetti: chi sei, e se puoi modificare.
- **`enable secret`** salva un hash (tipo 5 MD5, tipo 9 scrypt su IOS XE recente) e vince su `enable password`, che è in chiaro.
- Sulla linea: `password` + **`login`** chiede la password di linea; **`login local`** chiede utente e password locali. `exec-timeout 5 0` chiude le sessioni inattive; `logging synchronous` non spezza i comandi.
- **`service password-encryption`** offusca le password in chiaro con il **tipo 7**: si decifra subito, protegge solo dagli sguardi. Non tocca `secret` né il traffico.
- **Utenti locali:** `username NOME secret …`. Crea gli utenti **prima** di `login local`, prova da una seconda sessione, poi salva.
- **SVI di gestione:** `vlan 99` (+ `name`), una porta in `switchport access vlan 99`, `interface vlan 99` con `ip address` e `no shutdown`, **`ip default-gateway`** per le altre reti. Una SVI è `up/up` solo se la VLAN esiste, ha almeno una porta attiva e non è spenta.
- **SSH:** nome non predefinito, `ip domain-name`, `crypto key generate rsa` (2048), `ip ssh version 2`, utenti, `line vty` con `login local` e **`transport input ssh`**. Telnet (TCP 23) è in chiaro; SSH (TCP 22) è cifrato.
- Verifiche: `show running-config`, `show ip interface brief`, `show ip ssh`, `show users`, un accesso di prova. **Banner:** `banner motd # … #`, un avviso, non un benvenuto.

---

<a id="l25_v"></a>
## 25.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L15, L20, L22 e L24. Annota la sicurezza, poi controlla nel paragrafo 25.11.

<a id="v-l25-01"></a>
### V-L25-01 · scelta singola

Quale comando, nelle linee `vty`, impedisce gli accessi con Telnet?

- **A.** `login local`
- **B.** `ip ssh version 2`
- **C.** `transport input ssh`
- **D.** `service password-encryption`

<a id="v-l25-02"></a>
### V-L25-02 · trova l'errore

Uno studente scrive, su uno switch nuovo:

```
Switch(config)#hostname SW-LAB
SW-LAB(config)#crypto key generate rsa
% Please define a domain-name first.
```

Che cosa manca, e quale comando lo risolve?

<a id="v-l25-03"></a>
### V-L25-03 · scelta multipla (più risposte giuste)

Quali di questi passi sono **necessari** per generare le chiavi RSA con il comando di 25.6, senza altre opzioni, e accendere SSH su uno switch? Seleziona tutte le risposte corrette.

- **A.** Un nome diverso da quello di fabbrica.
- **B.** `enable password …`
- **C.** `crypto key generate rsa`
- **D.** `service password-encryption`
- **E.** `ip domain-name …`

<a id="v-l25-04"></a>
### V-L25-04 · lettura di un output

In una running-config trovi queste due righe. Quale password funziona per `enable`, e perché?

```
enable secret 5 $1$…
enable password 7 112C0A001A02020349192428277E1923114A4E
```

- **A.** Quella della riga `enable secret`, perché quando c'è vince sempre.
- **B.** Quella della riga `enable password`, perché il tipo 7 è più recente del tipo 5.
- **C.** Tutte e due, a scelta.
- **D.** Nessuna: il tipo 7 blocca l'altra.

<a id="v-l25-05"></a>
### V-L25-05 · vero o falso, con motivazione

«Con `service password-encryption`, anche le password che il tecnico digita in una sessione Telnet viaggiano cifrate.»

<a id="v-l25-06"></a>
### V-L25-06 · scenario

Lo switch ha la SVI `192.168.10.226/28` `up/up`. Dal portatile `192.168.10.233` SSH funziona. Più avanti un PC dell'ufficio viene spostato in un'altra rete: da lì nessuna risposta, anche se il router fra le due reti funziona. Che cosa controlli per primo sullo switch?

<a id="v-l25-07"></a>
### V-L25-07 · riordino

Vuoi passare la console a `login local` senza rischiare di chiuderti fuori. Metti in ordine i passi.

- **A.** Salvi con `copy running-config startup-config`.
- **B.** Nella `line console 0` scrivi `login local`.
- **C.** Crei l'utente con `username … secret …`.
- **D.** Provi a entrare con il nuovo utente, tenendo aperta una seconda sessione.

<a id="v-l25-08"></a>
### V-L25-08 · risposta aperta

Perché conviene che ognuno abbia il suo utente invece di condividere una sola password? Dai almeno due motivi.

<a id="v-l25-09"></a>
### V-L25-09 · ripasso L15 · calcolo

La SVI di `SW3-OFFICINA` avrà `192.168.10.228/28`. Scrivi la maschera in decimale puntato, l'indirizzo di rete, il broadcast e il numero di host utilizzabili.

<a id="v-l25-10"></a>
### V-L25-10 · ripasso L20 · scenario

Il portatile del tecnico (`192.168.10.233/28`) fa il primo ping allo switch (`192.168.10.226`) con la tabella ARP vuota. Per quale indirizzo IP fa la richiesta ARP: per lo switch o per il gateway `.225`? Perché?

<a id="v-l25-11"></a>
### V-L25-11 · ripasso L22 · scelta singola

Che cosa hanno in comune Telnet e SSH?

- **A.** Usano entrambi UDP.
- **B.** Cifrano entrambi la sessione.
- **C.** Usano entrambi la porta 22.
- **D.** Usano entrambi TCP, su porte diverse.

<a id="v-l25-12"></a>
### V-L25-12 · ripasso L24 · scelta singola

Hai configurato tutto quello di questa lezione ma non hai salvato. Il tecnico stacca la spina per spostare lo switch. Alla riaccensione, che cosa trovi?

- **A.** Tutto come prima, perché le chiavi RSA salvano anche la configurazione.
- **B.** L'ultima configurazione salvata: in questo caso solo il nome e `no ip domain-lookup` di L24.
- **C.** Lo switch allo stato di fabbrica, nome compreso.
- **D.** Uno switch bloccato, che chiede un utente che non esiste.

---

<a id="l25_s"></a>
## 25.11 Soluzioni ragionate

<a id="s-v-l25-01"></a>
### Soluzione V-L25-01

**Risposta corretta: C.**

- **A.** `login local` decide che cosa chiedere (utente e password), non quale protocollo accettare.
- **B.** `ip ssh version 2` riguarda la versione di SSH, non Telnet.
- **C.** Corretta: le linee accettano solo SSH.
- **D.** Riguarda come sono scritte le password nella configurazione.

Rileggi [25.6](#l25_6).

<a id="s-v-l25-02"></a>
### Soluzione V-L25-02

Manca il **nome di dominio**, che insieme al nome dello switch forma il nome delle chiavi. Si risolve con `ip domain-name` seguito da un dominio, per esempio `ip domain-name officinarossi.example`, e poi si ripete `crypto key generate rsa`. Rileggi la tabella 25.4.

<a id="s-v-l25-03"></a>
### Soluzione V-L25-03

**Risposte corrette: A, C, E.**

- **A.** Corretta: con il nome `Switch` IOS rifiuta di generare le chiavi.
- **B.** Non serve, ed è anche sconsigliato: si usa `enable secret`.
- **C.** Corretta: generare le chiavi accende SSH.
- **D.** Utile, ma non c'entra con SSH.
- **E.** Corretta: senza dominio IOS rifiuta di generare le chiavi.

Esiste anche la forma `crypto key generate rsa label NOME`, che dà un nome alle chiavi e non chiede né hostname né dominio: all'esame conta la procedura classica.

Per **entrare** con SSH servono poi anche un utente e le linee `vty` configurate.

<a id="s-v-l25-04"></a>
### Soluzione V-L25-04

**Risposta corretta: A.**

- **A.** Corretta.
- **B.** Il tipo 7 non è più recente: è un'offuscatura debole, e comunque `enable password` perde sempre contro `enable secret`.
- **C.** IOS usa solo `enable secret` quando c'è.
- **D.** Nessun blocco. Conviene però togliere la riga inutile con `no enable password`: tra l'altro, quel tipo 7 si decifra in un istante.

<a id="s-v-l25-05"></a>
### Soluzione V-L25-05

**Falso.** `service password-encryption` cambia solo il modo in cui le password sono **scritte nella configurazione**. Ciò che viaggia in una sessione Telnet resta in chiaro; per cifrare la sessione serve SSH. Rileggi [25.3](#l25_3) e [25.6](#l25_6).

<a id="s-v-l25-06"></a>
### Soluzione V-L25-06

Per prima cosa **`ip default-gateway`**: dalla stessa rete lo switch risponde anche senza, ma per rispondere a un host di un'altra rete deve sapere a chi consegnare la risposta. Controlli che ci sia (`show running-config | include default-gateway`, se il filtro è disponibile, oppure scorrendo la configurazione) e che l'indirizzo sia quello giusto, `192.168.10.225`, **nella stessa rete** della SVI. Rileggi [25.5](#l25_5).

<a id="s-v-l25-07"></a>
### Soluzione V-L25-07

**Ordine corretto: C, B, D, A.** Prima l'utente, poi `login local`, poi la prova (con una sessione ancora aperta, per correggere se qualcosa non va), e solo alla fine il salvataggio: se la prova fallisce e non hai salvato, un riavvio ti riporta alla configurazione di prima.

<a id="s-v-l25-08"></a>
### Soluzione V-L25-08

Motivi possibili:

- **responsabilità**: si sa chi è entrato e, con i log (L46), chi ha fatto che cosa;
- **revoca**: se una persona lascia l'azienda o perde la password, si cancella o si cambia solo il suo utente, senza cambiare la password a tutti;
- una password condivisa tende a circolare, a essere scritta su biglietti, a non essere mai cambiata.

Una buona risposta ne dà almeno due.

<a id="s-v-l25-09"></a>
### Soluzione V-L25-09

Maschera **255.255.255.240**; il blocco è di 16 indirizzi, e `.228` sta nel blocco che comincia a **`192.168.10.224`** (224 è il multiplo di 16 più vicino sotto 228). Broadcast **`192.168.10.239`**; host utilizzabili 16 − 2 = **14** (da `.225` a `.238`). È la stessa rete di SW1. Rileggi [15.6 in L15](L15_subnetting_1.md#l15_6).

<a id="s-v-l25-10"></a>
### Soluzione V-L25-10

Per lo **switch**, `192.168.10.226`. Il portatile confronta le reti: `.226` con maschera `/28` è nella sua stessa rete `192.168.10.224/28`, quindi la destinazione è **locale** e il gateway non serve. Risponde la SVI dello switch, con il suo MAC. Rileggi [20.4 in L20](L20_arp.md#l20_4).

<a id="s-v-l25-11"></a>
### Soluzione V-L25-11

**Risposta corretta: D.**

- **A.** Tutti e due hanno bisogno di una connessione affidabile: TCP.
- **B.** Solo SSH cifra.
- **C.** La 22 è solo di SSH.
- **D.** Corretta: Telnet 23, SSH 22.

Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l25-12"></a>
### Soluzione V-L25-12

**Risposta corretta: B.**

- **A.** Generare le chiavi non salva la configurazione. Anzi, secondo la documentazione Cisco, senza salvataggio al riavvio si perdono anche le chiavi.
- **B.** Corretta: all'avvio lo switch carica la startup-config, ferma al salvataggio di L24. Resta anche la VLAN 99, perché le VLAN sono salvate in un file a parte (L27); la porta `Fa0/22` e la SVI, invece, sono da riconfigurare.
- **C.** Il nome di L24 era stato salvato, quindi resta.
- **D.** `login local` non era stato salvato: la console torna come in L24, senza richiesta di utente.

Rileggi [24.6 in L24](L24_ios.md#l24_6).

---

<a id="l25_k"></a>
## 25.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L25-01 | `enable secret` o `enable password`? | `enable secret`: salva un hash e, se ci sono entrambi, vince |
| K-L25-02 | Che cosa fa `service password-encryption`? | Offusca con il tipo 7 le password in chiaro della configurazione; si decifra facilmente |
| K-L25-03 | `login` contro `login local`? | `login`: chiede la password di linea. `login local`: chiede utente e password locali |
| K-L25-04 | Come si crea un utente locale sicuro? | `username NOME secret PASSWORD` |
| K-L25-05 | Ingredienti di SSH? | Nome non predefinito, `ip domain-name`, `crypto key generate rsa` (2048 bit; il minimo per la v2 è 768 nelle versioni vecchie, 2048 in quelle recenti di IOS XE), `ip ssh version 2`, utenti, `line vty` con `login local` e `transport input ssh` |
| K-L25-06 | Porte e differenze di Telnet e SSH? | Telnet TCP 23, in chiaro; SSH TCP 22, cifrato |
| K-L25-07 | Comandi per la SVI di gestione? | `interface vlan 99`, `ip address …`, `no shutdown`; più `ip default-gateway …` in globale |
| K-L25-08 | Quando una SVI è `up/up`? | VLAN esistente, almeno una porta attiva in quella VLAN, SVI non in `shutdown` |
| K-L25-09 | A che cosa serve `ip default-gateway` su uno switch di livello 2? | A rispondere agli host di altre reti (gestione da remoto) |
| K-L25-10 | Che cosa fanno `exec-timeout 5 0` e `logging synchronous`? | Chiude le sessioni dopo 5 minuti di inattività (predefinito: 10); ristampa la riga dopo un messaggio di log |

---

<a id="l25_f"></a>
## Fonti della lezione

- Cisco, *Security Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* (password, `enable secret`, tipi 5/7/9, utenti locali, linee); banner e valore predefinito di `transport input` (non riscontrato).
- Cisco, *Security and VPN Configuration Guide, Cisco IOS XE 17.x*, *Secure Shell Version 2 Support* (requisiti di SSH, `crypto key generate rsa`, `ip ssh version 2`, modulo minimo di 2048 bit dalla 17.10), e *Secure Shell Configuration Guide, Cisco IOS XE Release 2* (modulo minimo di 768 bit per SSH v2 nelle versioni precedenti).
- Cisco, *Catalyst 2960, 2960-S, 2960-C, and 2960-Plus Switches Software Configuration Guide, Cisco IOS Release 15.0(2)SE and Later*, sezioni su SVI, `ip default-gateway` e linee vty. Stessa guida, [*Using the Command-Line Interface*](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-0_2_se/configuration/guide/scg2960/swcli.html) (fino a 16 sessioni Telnet e 5 SSH) e [*Configuring VLANs*](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-0_2_se/configuration/guide/scg2960/swvlan.html) (VLAN 1–1005 salvate in `vlan.dat`).
- Cisco, *Cisco IOS Security Command Reference: Commands A to C*, [`crypto key generate rsa`](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/security/a1/sec-a1-cr-book/sec-cr-c4.html) (le chiavi si perdono al riavvio se la configurazione non è salvata).
- Cisco, *Configure SSH on Routers* (documento 4145, 30/7/2026): `banner motd` dopo l'accesso con SSH versione 2, `banner login` prima; esempio completo di `show ip ssh`. <https://www.cisco.com/c/en/us/support/docs/security-vpn/secure-shell-ssh/4145-ssh.html>.
- T. Ylonen, C. Lonvick, *The Secure Shell (SSH) Protocol Architecture*, RFC 4251, 2006; RFC 4253 (trasporto e scambio delle chiavi).
- J. Postel, J. Reynolds, *Telnet Protocol Specification*, RFC 854, 1983.
- RFC 2606 e RFC 6761 (domini riservati, `.example`).
- Cisco Networking Academy, Packet Tracer: comandi `ssh -l` e `telnet` del PC, output di `show ip ssh` e `show ip interface brief`.
- Cisco Networking Academy, guida in linea di Packet Tracer, [elenco dei comandi del 2960](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): `crypto key generate rsa general-keys modulus`, da 360 a 4096 bit (versione 9.2, consultata il 22/12/2026).
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivi 4.1 e 2.1.d.

Le password sono d'esempio e non vanno usate su apparati reali. Gli output sono del 2960 di Packet Tracer o di IOS, abbreviati con `…`; gli hash sono troncati. La codifica di tipo 7 mostrata corrisponde davvero a `Esempio-Solo-Lab-2`: è proprio la prova che si decifra. Il caso dello studio di CT-L25-01 è inventato.

---

[← Lezione 24 · Primo incontro con Cisco IOS](L24_ios.md) · [Indice](../README.md#indice) · [Lezione 26 · Interfacce: stato, velocità, duplex ed errori →](L26_interfacce.md)
