<a id="L54"></a>
# Lezione 54 · AAA con TACACS+ e RADIUS

*Parte VIII · Difendere la rete*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratorio compreso. La pausa naturale è dopo il paragrafo 54.4. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio 54.8. |
| **Prima di questa lezione** | [L25 Configurazione di base e accesso SSH](L25_configurazione_base_ssh.md#L25) (utenti locali, `secret`, linee VTY, SSH) e [L53 Pensare la sicurezza](L53_sicurezza_concetti.md) (privilegio minimo, registrazione degli accessi). |
| **Esame CCNA v2.0** | 4.1: controllo dell'accesso agli apparati con utenti locali e **AAA**; confronto fra **TACACS+** e **RADIUS** (porte, cifratura, separazione delle funzioni, uso tipico). |

**Alla fine di questa lezione saprai:**

1. spiegare le tre A: **autenticazione**, **autorizzazione** e **accounting**, con un esempio per ciascuna;
2. dire perché un **server centrale** è meglio degli utenti locali quando gli apparati e le persone aumentano;
3. confrontare **TACACS+** (TCP 49, cifra tutto il corpo, separa le tre A) e **RADIUS** (UDP 1812/1813, cifra solo la password, unisce autenticazione e autorizzazione);
4. configurare un apparato IOS XE come client AAA con `aaa new-model`, `tacacs server`, `aaa group server` e le **liste di metodi**, con il **fallback locale**;
5. verificare la configurazione e **non chiuderti fuori** dagli apparati.

---

<a id="L54_1"></a>
## 54.1 Il problema di oggi: l'officina assume un tecnico esterno

Dopo l'e-mail sospetta di L53, Marta ha firmato un contratto di assistenza con una ditta esterna: per le emergenze del sabato e gli interventi fuori orario, quando il tecnico non c'è. Il loro **consulente** comincerà il mese prossimo. Lavorerà in sede, con il suo portatile collegato a una **porta di servizio** della **VLAN 99** (gestione), con l'indirizzo `192.168.10.235`.

La porta di servizio è la Fa0/22 di `SW1-UFFICIO`. Di norma resta com'è da L29: in VLAN 998 e spenta. Tu o il tecnico la riaprite in VLAN 99 per il tempo dell'intervento, dalla console o da `SRV-GESTIONE`, e alla fine la parcheggiate di nuovo. Anche il portatile del tecnico, quando serve, si collega lì.

> «Gli diamo la password che usi tu, così fa prima?» chiede Marta.
>
> «Nemmeno per sogno» risponde il tecnico. «E nemmeno un utente locale nuovo su ogni apparato. Guarda quanti sono.»

Il tecnico conta sulle dita: `SW1-UFFICIO`, `SW2-MAGAZZINO`, `SW3-OFFICINA`, `R1-OFFICINA`, `R2-OFFICINA`, `R-CARROZZERIA`. Sei apparati. Su ciascuno avete creato gli utenti locali con la procedura di L25, uno per uno. Per il consulente servirebbero sei modifiche oggi e sei il giorno in cui il contratto finisce (sempre che qualcuno se ne ricordi). E nessuno saprebbe **che cosa** ha fatto il consulente, e quando.

> «Ci serve un posto solo dove stanno gli utenti, che dica agli apparati chi può entrare, che cosa può fare, e che si segni tutto. Il server di gestione ce l'abbiamo già.»

È **AAA**, e il posto solo è `SRV-GESTIONE` (`192.168.10.234`, sulla Fa0/9 di `SW1-UFFICIO`, VLAN 99), che già raccoglie i messaggi syslog (L46) e risponde alle richieste RADIUS del Wi-Fi dei dipendenti (L51).

<a id="L54_P"></a>
### Prova a indovinare

<a id="P-L54-01"></a>
**Prova a indovinare · P-L54-01** · *previsione*

Il router è configurato così: «per il login chiedi prima al server di gestione; se non va, usa gli utenti locali». Un sabato il server è spento per un guasto. Il tecnico prova a entrare nel router. Che cosa succede?

- **A.** Nessuno può entrare finché il server non si riaccende.
- **B.** Il router lascia entrare chiunque, per non bloccare il lavoro.
- **C.** Il router, dopo un'attesa, controlla gli utenti locali.
- **D.** Il router si riavvia per ritrovare il server.

<a id="P-L54-02"></a>
**Prova a indovinare · P-L54-02** · *previsione*

Stessa configurazione, ma il server **funziona**. Il consulente sbaglia la password e il server risponde «rifiutato». Il router prova allora gli utenti locali?

- **A.** No: passa al metodo successivo solo se il server **non risponde**.
- **B.** Sì: prova sempre tutti i metodi della lista, in ordine.
- **C.** Sì, ma solo se il consulente è collegato alla console.
- **D.** No, e blocca il nome utente per 24 ore.

Le risposte arriveranno nel paragrafo 54.5.

<a id="L54_R"></a>
### Cosa ti serve già sapere

<a id="R-L54-01"></a>
**Controllo lampo · R-L54-01**

Come si crea, su un apparato Cisco, un utente locale con la password salvata come hash? E che cosa si scrive sulle linee VTY perché chiedano nome utente e password locali?

<details>
<summary>Riscontro</summary>

`username tecnico secret …` (con `secret`, non `password`) in configurazione globale, e `login local` sotto `line vty`. Con `transport input ssh` le linee accettano solo SSH. Rileggi [25.4](L25_configurazione_base_ssh.md#L25_4) e [25.6 in L25](L25_configurazione_base_ssh.md#L25_6).

</details>

<a id="R-L54-02"></a>
**Controllo lampo · R-L54-02**

Che cosa offre TCP che UDP non offre? Basta una risposta di una riga.

<details>
<summary>Riscontro</summary>

Una **connessione** aperta con la stretta di mano in tre passi, conferme e ritrasmissione dei pezzi persi, ordine. UDP spedisce e basta. Rileggi [22.3 in L22](L22_tcp_udp.md#L22_3).

</details>

<a id="R-L54-03"></a>
**Controllo lampo · R-L54-03**

Che cosa dice il principio del **privilegio minimo**?

<details>
<summary>Riscontro</summary>

Ognuno ha solo gli accessi che gli servono per il suo lavoro, e solo per il tempo che servono. Rileggi [53.6 in L53](L53_sicurezza_concetti.md#L53_6).

</details>

---

<a id="L54_2"></a>
## 54.2 Le tre A

Pensa a un albergo.

- Alla reception mostri un documento: dimostri **chi sei**. È l'**autenticazione** (*authentication*).
- Ti danno una tessera che apre la tua camera e la palestra, ma non le altre camere né la cucina: decide **che cosa puoi fare**. È l'**autorizzazione** (*authorization*).
- Il minibar e la cena finiscono sul conto, con data e ora: si registra **che cosa hai fatto**. È l'**accounting** (in italiano si dice a volte «contabilizzazione» o «registrazione»; all'esame e sugli apparati resta *accounting*).

Le iniziali formano **AAA**, che si legge «tripla A». Sugli apparati di rete le tre A diventano:

<a id="T-L54-01"></a>
**Tabella 54.1 · T-L54-01** · le tre A su un apparato di rete

| A | Domanda | Sul router dell'officina |
| --- | --- | --- |
| Autenticazione | Chi sei? | il consulente scrive nome utente e password; il server li verifica |
| Autorizzazione | Che cosa puoi fare? | il server dice al router il **livello di privilegio** del consulente (per esempio 15, cioè tutti i comandi) o quali comandi può usare |
| Accounting | Che cosa hai fatto? | il router manda al server l'inizio e la fine di ogni sessione e i comandi eseguiti, con utente, ora e indirizzo di provenienza |

L'ordine conta: non puoi autorizzare qualcuno che non hai ancora riconosciuto, e l'accounting registra ciò che una persona **autorizzata** ha fatto.

> **Errore tipico · Autenticazione e autorizzazione.** Le due parole si somigliano e vengono scambiate di continuo. Un trucco: aut**ent**icazione è l'**ent**rata (chi sei, alla porta); aut**oriz**zazione è l'**oriz**zonte di ciò che puoi fare una volta dentro.

<a id="Q-L54-01"></a>
**Ferma e prova · Q-L54-01** · *abbinamento*

Abbina ogni fatto alla A giusta.

| Fatto | A |
| --- | --- |
| 1. Il server conferma che la password di `consulente` è giusta | a. autorizzazione |
| 2. Il server dice al router che `consulente` ha il livello di privilegio 15 | b. accounting |
| 3. Sul server compare la riga «consulente, R1-OFFICINA, 10:04, configure terminal» | c. autenticazione |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–b.** Verificare la password è autenticazione; decidere il livello è autorizzazione; registrare il comando è accounting.

</details>

---

<a id="L54_3"></a>
## 54.3 Utenti locali o un server centrale

Con gli **utenti locali** di L25 ogni apparato tiene il suo elenco. È semplice e funziona sempre, anche quando la rete è giù. Ma con sei apparati e tre persone hai diciotto righe da tenere allineate, e nessuna traccia centrale di chi ha fatto che cosa.

Con **AAA centralizzato** gli apparati diventano **client AAA** (nel gergo di RADIUS si chiamano **NAS**, *Network Access Server*): quando qualcuno prova a entrare, l'apparato **chiede** al **server AAA**. Gli utenti stanno in un posto solo.

<a id="T-L54-02"></a>
**Tabella 54.2 · T-L54-02** · utenti locali e server AAA a confronto

| | Utenti locali (L25) | Server AAA |
| --- | --- | --- |
| Dove stanno gli utenti | su ogni apparato | sul server, una volta sola |
| Aggiungere o togliere una persona | su ogni apparato | sul server, una modifica |
| Autorizzazione | livello di privilegio scritto su ogni apparato | decisa dal server, anche comando per comando |
| Registrazione | solo i messaggi syslog, se configurati | accounting di sessioni e comandi |
| Se la rete o il server non funzionano | funziona lo stesso | serve un **piano di riserva**: gli utenti locali |

L'ultima riga è il motivo per cui gli utenti locali **non spariscono**: restano come **riserva** (*fallback*), per il giorno in cui il server non risponde. Lo vedrai in 54.5.

<a id="F-L54-01"></a>
**Figura 54.1**

![Il portatile del consulente apre una sessione SSH verso il router. Il router chiede al server TACACS+ di verificare utente e password, poi di dire quale livello di privilegio dargli; il server risponde positivamente e il consulente entra in modalità privilegiata. Ogni comando viene poi registrato sul server con l'accounting.](../figure/L54/F-L54-01.svg)

Il flusso di AAA: il consulente si collega al router con SSH; il router chiede al server di gestione chi è, che cosa può fare, e gli comunica che cosa ha fatto.

<a id="Q-L54-02"></a>
**Ferma e prova · Q-L54-02** · *scelta singola*

Il contratto del consulente finisce. Con AAA centralizzato, che cosa basta fare perché non possa più entrare in nessuno dei sei apparati?

- **A.** Togliere il suo utente da ciascun apparato.
- **B.** Spegnere la porta di servizio della VLAN 99.
- **C.** Cambiare la chiave condivisa fra apparati e server.
- **D.** Disattivare il suo utente sul server AAA.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** È proprio il lavoro che AAA evita: l'utente del consulente non è mai stato sugli apparati.
- **B.** Spegnere la porta è una buona difesa in più, ma non basta: il consulente potrebbe entrare da un'altra presa della VLAN 99, e le sue credenziali resterebbero valide.
- **C.** La chiave protegge il dialogo fra apparati e server; cambiarla non toglie l'utente, e se non la cambi ovunque nello stesso momento blocchi gli accessi di tutti.
- **D.** Corretta: gli apparati chiedono al server; il server ora risponde «rifiutato».

</details>

---

<a id="L54_4"></a>
## 54.4 Due protocolli: TACACS+ e RADIUS

Router e server AAA devono parlarsi con un protocollo. Ce ne sono due, e l'esame chiede di confrontarli.

**TACACS+** (*Terminal Access Controller Access-Control System Plus*) è nato in Cisco; oggi è descritto in un documento pubblico dell'IETF (RFC 8907). Le sue caratteristiche:

- usa **TCP**, porta **49**: c'è una connessione vera, e se il server non risponde la connessione non si apre: il router lo scopre subito se il servizio è fermo (rifiuto), dopo un'attesa se il computer è spento;
- **cifra tutto il corpo** del messaggio: nome utente, password, comandi, risposte. Resta in chiaro solo una piccola intestazione;
- **separa** le tre A: autenticazione, autorizzazione e accounting sono scambi distinti. Si può usare TACACS+ solo per una delle tre, e autorizzare **comando per comando**;
- è la scelta tipica per l'**amministrazione degli apparati** (*device administration*): chi entra negli switch e nei router, con che privilegi, e che cosa digita.

**RADIUS** (*Remote Authentication Dial-In User Service*) è uno **standard aperto** dell'IETF (RFC 2865 e 2866), supportato da tutti i produttori:

- usa **UDP**: porta **1812** per autenticazione e autorizzazione, **1813** per l'accounting (molti apparati, Cisco compreso, usano ancora per impostazione predefinita le vecchie porte **1645** e **1646**: conviene scriverle sempre in modo esplicito);
- **cifra solo la password**; nome utente e tutti gli altri dati viaggiano in chiaro;
- **unisce** autenticazione e autorizzazione: la stessa risposta che dice «accetto» (*Access-Accept*) contiene anche che cosa l'utente può fare (per esempio, in quale VLAN metterlo);
- è la scelta tipica per l'**accesso di rete** (*network access*): il Wi-Fi aziendale con 802.1X (L51), le porte degli switch con 802.1X, le VPN di accesso remoto.

<a id="T-L54-03"></a>
**Tabella 54.3 · T-L54-03** · TACACS+ e RADIUS a confronto

| | TACACS+ | RADIUS |
| --- | --- | --- |
| Origine | Cisco (oggi documentato in RFC 8907) | standard IETF (RFC 2865, 2866) |
| Trasporto e porte | **TCP 49** | **UDP 1812** (autenticazione) e **1813** (accounting); vecchie 1645/1646 |
| Che cosa cifra | **tutto il corpo** del messaggio | **solo la password** |
| Tre A | **separate** | autenticazione e autorizzazione **unite**; accounting a parte |
| Autorizzazione dei singoli comandi | **sì** | non in modo standard |
| Uso tipico | **gestione degli apparati** | **accesso alla rete** (802.1X, Wi-Fi, VPN) |

Nell'officina, quindi: TACACS+ per chi entra negli apparati (il tecnico, tu, il consulente); RADIUS per i dipendenti che entrano nel Wi-Fi `Rossi-Staff`, come in L51. Lo stesso `SRV-GESTIONE` fa tutte e due le cose.

<a id="F-L54-02"></a>
**Figura 54.2**

![Confronto fra un messaggio TACACS+, in cui solo l'intestazione è leggibile e tutto il resto è cifrato, e un messaggio RADIUS, in cui nome utente e altri attributi sono leggibili e solo la password è nascosta.](../figure/L54/F-L54-02.svg)

Che cosa vede chi intercetta: in TACACS+ tutto il corpo è illeggibile; in RADIUS solo la password.

> **Sotto il cofano · Quanto è forte quella cifratura?** Né TACACS+ né RADIUS usano una cifratura moderna: entrambi mescolano i dati con una sequenza ricavata dalla **chiave condivisa** (*shared secret*) con l'algoritmo MD5, oggi considerato debole. Per questo la chiave deve essere lunga e il traffico AAA deve passare su una rete di gestione separata, come la VLAN 99. Esistono versioni dei due protocolli protette da **TLS**, la stessa cifratura dei siti HTTPS: per RADIUS è nota come *RadSec*, per TACACS+ è uno standard dalla fine del 2025 (RFC 9887). Non tutti gli apparati le supportano già.

> **All'esame.** La tabella T-L54-03 va saputa a memoria, soprattutto quattro coppie: **TCP 49** contro **UDP 1812/1813**; **tutto il corpo** contro **solo la password**; **tre A separate** contro **autenticazione e autorizzazione unite**; **gestione degli apparati** contro **accesso alla rete**.

<a id="Q-L54-03"></a>
**Ferma e prova · Q-L54-03** · *scelta multipla (più risposte giuste)*

Quali affermazioni valgono per **TACACS+**? Seleziona tutte le risposte corrette.

- **A.** Usa TCP sulla porta 49.
- **B.** Cifra solo la password.
- **C.** Permette di autorizzare i singoli comandi.
- **D.** È lo standard più usato per il Wi-Fi aziendale con 802.1X.
- **E.** Tiene separate autenticazione, autorizzazione e accounting.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta.
- **B.** È RADIUS a cifrare solo la password; TACACS+ cifra tutto il corpo.
- **C.** Corretta: è uno dei motivi per cui si usa nella gestione degli apparati.
- **D.** Per l'802.1X si usa RADIUS.
- **E.** Corretta.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, recita le quattro coppie del box «All'esame» senza guardare.

---

<a id="L54_5"></a>
## 54.5 Le liste di metodi e il fallback

Su IOS, AAA si accende con un comando solo, in configurazione globale:

```text
R1-OFFICINA(config)# aaa new-model
```

Da quel momento l'apparato non usa più le vecchie regole delle linee (`login`, `login local`, la `password` di linea): per decidere chi entra consulta le **liste di metodi** (*method lists*). Finché non ne scrivi una, le linee VTY controllano gli utenti locali: ecco perché l'utente locale va creato **prima** di questo comando. Una lista di metodi dice **dove chiedere, e in che ordine**. Si legge da sinistra a destra:

```text
aaa authentication login default group GESTIONE-TACACS local
```

- `aaa authentication login`: la lista riguarda l'**autenticazione** di chi fa **login** (console, VTY);
- `default`: è la lista **predefinita**, usata da tutte le linee che non ne indicano un'altra. Al posto di `default` puoi scrivere un nome (per esempio `CONSOLE`) e assegnare la lista a una linea con `login authentication CONSOLE`;
- `group GESTIONE-TACACS`: primo metodo, i server del gruppo `GESTIONE-TACACS`;
- `local`: secondo metodo, gli utenti locali (`username … secret …`).

**La regola del fallback.** Il router passa al metodo successivo **solo se quello prima non risponde** (in gergo Cisco, restituisce un *errore*). Se il metodo risponde, anche con un «no», la decisione è presa.

| Il server… | Risultato | Il router prova `local`? |
| --- | --- | --- |
| risponde «accetto» (*PASS*) | l'utente entra | no |
| risponde «rifiuto» (*FAIL*) | l'utente resta fuori | **no** |
| non risponde (spento, irraggiungibile, nessuna risposta entro il tempo massimo) | errore | **sì** |

Ecco la risposta a **P-L54-01**: è la **C**. Il server spento **non risponde**: dopo il tempo d'attesa (qualche secondo per ciascun server del gruppo) il router passa al metodo successivo, `local`, e il tecnico entra con l'utente locale. Non resta tutto bloccato (**A**): è proprio lo scopo di `local` in fondo alla lista. Il router non lascia mai entrare chiunque (**B**): per ottenere un accesso senza controllo bisognerebbe scrivere di proposito il metodo `none`, che non si usa mai sugli accessi amministrativi. E non si riavvia (**D**).

Ecco la risposta a **P-L54-02**: è la **A**. Il server **ha risposto**, con un rifiuto: la decisione è presa e `local` non viene consultato. Se il router provasse comunque gli utenti locali (**B**), un attaccante avrebbe due possibilità di indovinare invece di una. La console non cambia la regola (**C**). E il blocco dopo troppi tentativi (**D**) esiste, ma si configura a parte, non è un effetto della lista.

<a id="ES-L54-01"></a>
**Esempio svolto · ES-L54-01** · l'utente d'emergenza

Su `R1-OFFICINA` esiste l'utente locale `emergenza` (la password è in una busta chiusa nella cassaforte di Marta). Il server conosce `tecnico` e `consulente`, **non** `emergenza`. La lista è `group GESTIONE-TACACS local`. Chi entra?

| Situazione | Chi prova | Che cosa risponde il server | Entra? |
| --- | --- | --- | --- |
| Server acceso | `tecnico`, password giusta | PASS | **sì** |
| Server acceso | `consulente`, password sbagliata | FAIL | **no** (`local` non viene provato) |
| Server acceso | `emergenza`, password della busta | FAIL: per il server l'utente non esiste | **no** |
| Server spento | `emergenza`, password della busta | nessuna risposta | **sì**, dopo l'attesa, con l'utente locale |
| Server spento | `consulente`, password giusta | nessuna risposta | **no**: `consulente` non esiste in locale |

**Il ragionamento in breve:** prima chiediti se il server **risponde**. Se risponde, decide lui. Solo se tace decide il metodo successivo. L'utente d'emergenza funziona **solo** quando il server non risponde: è proprio ciò che vuoi.

<a id="Q-L54-04"></a>
**Ferma e prova · Q-L54-04** · *scelta singola*

Su uno switch c'è la lista `aaa authentication login default group GESTIONE-TACACS none`. Il server è spento, e una persona senza credenziali apre una sessione SSH verso lo switch. Che cosa rischi?

- **A.** Niente: senza il server nessuno può entrare.
- **B.** Che entri: `none` vuol dire «nessun controllo».
- **C.** Niente: lo switch passa da solo agli utenti locali.
- **D.** Che lo switch si blocchi finché il server non torna.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Varrebbe se la lista finisse con il gruppo di server; qui c'è un altro metodo dopo.
- **B.** Corretta: il server non risponde, quindi si passa al metodo successivo, e `none` accetta **senza verificare niente**. Basta far cadere il server per entrare.
- **C.** Gli utenti locali si usano solo se nella lista c'è scritto `local`.
- **D.** Lo switch continua a funzionare: cambia solo il modo in cui decide chi entra.

</details>

> **Sotto il cofano · `local` in testa.** E con l'ordine inverso, `local group GESTIONE-TACACS`? Gli utenti locali vengono consultati **per primi**, anche quando il server funziona: chi conosce la password di `emergenza` entra sempre, e il server centrale non decide più per tutti. Che cosa succede a un utente che in locale non esiste dipende dalla versione di IOS. La regola pratica: **il server prima, `local` dopo**.

---

<a id="L54_6"></a>
## 54.6 Configurare il client AAA su IOS XE

Ora configuri `R1-OFFICINA`. Il tecnico ha già preparato `SRV-GESTIONE`: il servizio TACACS+ è attivo, conosce gli utenti `tecnico`, `allievo` (il tuo, L25) e `consulente` (con livello 15, attivo solo per la durata del contratto) e ha registrato fra i suoi client `R1-OFFICINA` con l'indirizzo `192.168.10.237` e la chiave condivisa. Come si fa sul server dipende dal prodotto (Cisco ISE, o programmi liberi come `tac_plus`): qui ci interessa l'apparato.

**Regola zero.** Prima di toccare AAA, **apri una seconda sessione** (o resta collegato alla console) e non chiuderla finché non hai provato che si entra di nuovo. Se sbagli, è la tua via di riserva.

**Passo 1 · l'utente d'emergenza.**

```text
R1-OFFICINA(config)# username emergenza privilege 15 secret Esempio-Solo-Lab-8
```

La password è un esempio: quella vera, lunga e diversa per ogni apparato, va in busta chiusa. Gli utenti locali di L25 possono restare, ma ricorda l'esempio svolto: con il server acceso, decide il server.

**Passo 2 · accendere AAA.**

```text
R1-OFFICINA(config)# aaa new-model
```

**Passo 3 · il server e la chiave.** Con la sintassi attuale di IOS XE si dà un nome al server, poi indirizzo e chiave condivisa:

```text
R1-OFFICINA(config)# tacacs server SRV-GESTIONE
R1-OFFICINA(config-server-tacacs)# address ipv4 192.168.10.234
R1-OFFICINA(config-server-tacacs)# key Esempio-Chiave-Lab-2
R1-OFFICINA(config-server-tacacs)# exit
```

La chiave deve essere **identica** a quella registrata sul server per questo client. Anche questa è un esempio, da sostituire con una lunga e casuale.

**Passo 4 · il gruppo di server.** Le liste di metodi puntano a un **gruppo**, non a un server singolo. Così, se domani aggiungi un secondo server, cambi il gruppo e non le liste:

```text
R1-OFFICINA(config)# aaa group server tacacs+ GESTIONE-TACACS
R1-OFFICINA(config-sg-tacacs+)# server name SRV-GESTIONE
R1-OFFICINA(config-sg-tacacs+)# exit
```

**Passo 5 · le liste di autenticazione.** Una predefinita per tutti, e una dedicata alla console, **solo locale**: la console è l'ultima spiaggia e non deve dipendere dalla rete.

```text
R1-OFFICINA(config)# aaa authentication login default group GESTIONE-TACACS local
R1-OFFICINA(config)# aaa authentication login CONSOLE local
R1-OFFICINA(config)# line console 0
R1-OFFICINA(config-line)# login authentication CONSOLE
R1-OFFICINA(config-line)# exit
```

Le linee VTY usano la lista `default` senza bisogno di scriverlo; il `transport input ssh` di L25 resta com'è.

**Passo 6 · l'autorizzazione.** Il server decide il livello di privilegio di chi entra dalle VTY: chi ha il livello 15 arriva direttamente al prompt `#`, senza `enable`.

```text
R1-OFFICINA(config)# aaa authorization exec default group GESTIONE-TACACS local
```

Anche qui `local` fa da riserva: se il server tace, vale il `privilege 15` scritto accanto a `emergenza`. Attenzione a non dimenticare questa riga: con AAA attivo è l'autorizzazione `exec` che assegna il livello a chi entra. Se manca, anche un utente con `privilege 15` può ritrovarsi al livello 1, quello predefinito, e deve usare `enable`. E sulla **console** l'autorizzazione `exec` non si applica, a meno di `aaa authorization console`: da lì entri al prompt `>` e passi a `#` con `enable` e la *enable secret* di L25.

**Passo 7 · l'accounting.** Inizio e fine di ogni sessione, e ogni comando di livello 15:

```text
R1-OFFICINA(config)# aaa accounting exec default start-stop group GESTIONE-TACACS
R1-OFFICINA(config)# aaa accounting commands 15 default start-stop group GESTIONE-TACACS
```

Per l'accounting **non esiste** il metodo `local`: i registri vanno su un server. Se nessun server del gruppo risponde, finiti i tentativi il router scarta quei registri (per questo i messaggi syslog verso `SRV-GESTIONE`, L46, restano utili).

**Il risultato.** Ecco come appare la parte AAA della configurazione:

```text
R1-OFFICINA# show running-config | section aaa
aaa new-model
aaa group server tacacs+ GESTIONE-TACACS
 server name SRV-GESTIONE
aaa authentication login default group GESTIONE-TACACS local
aaa authentication login CONSOLE local
aaa authorization exec default group GESTIONE-TACACS local
aaa accounting exec default start-stop group GESTIONE-TACACS
aaa accounting commands 15 default start-stop group GESTIONE-TACACS
aaa session-id common
```

L'ultima riga, `aaa session-id common`, la aggiunge IOS da sé: fa sì che tutti i registri di una stessa sessione abbiano lo stesso numero identificativo. Il blocco `tacacs server` compare a parte, più in basso nella configurazione.

> **Nel mondo reale · La sintassi vecchia.** In molti esempi in rete (e in Packet Tracer) trovi `tacacs-server host 192.168.10.234 key …` e `radius-server host …`, in una riga sola. È la sintassi delle versioni precedenti: su IOS XE recenti è sconsigliata o già sostituita dai blocchi `tacacs server` e `radius server` che hai usato qui. All'esame possono comparire entrambe.

**E con RADIUS?** Lo schema è identico; cambiano i nomi dei blocchi e le porte:

```text
R1-OFFICINA(config)# radius server SRV-GESTIONE-R
R1-OFFICINA(config-radius-server)# address ipv4 192.168.10.234 auth-port 1812 acct-port 1813
R1-OFFICINA(config-radius-server)# key Esempio-Chiave-Lab-3
R1-OFFICINA(config-radius-server)# exit
R1-OFFICINA(config)# aaa group server radius GESTIONE-RADIUS
R1-OFFICINA(config-sg-radius)# server name SRV-GESTIONE-R
R1-OFFICINA(config-sg-radius)# exit
R1-OFFICINA(config)# aaa authentication login default group GESTIONE-RADIUS local
```

Nell'officina resta TACACS+ per la gestione: questo blocco serve solo a riconoscere la forma.

**Verificare.** Tre controlli, dal più semplice.

1. **Il server risponde?** `test aaa group` prova un'autenticazione senza aprire una sessione:

```text
R1-OFFICINA# test aaa group GESTIONE-TACACS consulente Esempio-Solo-Lab-7 legacy
Attempting authentication test to server-group GESTIONE-TACACS using tacacs+
User was successfully authenticated.
```

(La password resta nella cronologia dei comandi: usa un utente di prova, o cambiala dopo. La documentazione di Cisco non è uniforme su questo comando: la guida alla diagnosi di TACACS+ lo usa così, il riferimento dei comandi dice che con TACACS+ non funziona. Se dà errore, prova con un accesso vero da una seconda sessione.)

2. **Il dialogo con il server è sano?** `show tacacs` conta connessioni e messaggi (output abbreviato; i campi variano un po' fra versioni):

```text
R1-OFFICINA# show tacacs

Tacacs+ Server -  public  :
               Server name: SRV-GESTIONE
            Server address: 192.168.10.234
               Server port: 49
              Socket opens:          6
             Socket closes:          6
             Socket aborts:          0
             Socket errors:          0
           Socket Timeouts:          0
   Failed Connect Attempts:          0
        Total Packets Sent:         14
        Total Packets Recv:         14
```

Connessioni aperte e chiuse in pari, nessun errore né timeout, messaggi inviati e ricevuti in pari: tutto bene. Se crescono **Socket Timeouts** o **Failed Connect Attempts** e i messaggi ricevuti restano fermi, il router non riesce a parlare con il server: indirizzo sbagliato, server spento, oppure un filtro che blocca TCP 49.

3. **L'accesso vero.** Dal portatile del consulente (o da un'altra sessione), con il server acceso:

```text
C:\> ssh consulente@192.168.10.237
consulente@192.168.10.237's password:

R1-OFFICINA# show privilege
Current privilege level is 15
```

Il consulente è entrato **direttamente** con il prompt `#`: il livello 15 gliel'ha dato il server (autorizzazione). Sul server, intanto, compaiono i registri dell'accounting. Il formato dipende dal prodotto; il contenuto è questo:

| Ora | Utente | Apparato | Da | Evento |
| --- | --- | --- | --- | --- |
| 10:02:11 | consulente | 192.168.10.237 | 192.168.10.235 | inizio sessione (exec start) |
| 10:04:37 | consulente | 192.168.10.237 | 192.168.10.235 | comando `configure terminal` |
| 10:05:02 | consulente | 192.168.10.237 | 192.168.10.235 | comando `interface GigabitEthernet0/0/2` |
| 10:05:20 | consulente | 192.168.10.237 | 192.168.10.235 | comando `description Collegamento carrozzeria` |
| 10:09:48 | consulente | 192.168.10.237 | 192.168.10.235 | fine sessione (exec stop) |

Nota che manca `show privilege`, che il consulente ha dato appena entrato: come molti comandi `show` è di livello 1, e la riga `aaa accounting commands 15` registra solo i comandi di livello 15 (fra cui `show running-config`). Per registrare anche gli altri serve `aaa accounting commands 1 …`.

<a id="Q-L54-05"></a>
**Ferma e prova · Q-L54-05** · *lettura di un output*

Dopo un intervento sul server, il tecnico lancia `show tacacs` due volte, a un minuto di distanza, mentre tu provi a entrare. Fra le due volte vedi: Socket opens da 6 a 6, Failed Connect Attempts da 0 a 2, Total Packets Recv da 14 a 14. Tu sei entrato con `emergenza`. Che cosa è successo?

- **A.** Il server ha rifiutato la tua password.
- **B.** Il router ha cifrato male la password con la chiave sbagliata.
- **C.** Il router non è riuscito ad aprire la connessione TCP verso il server, ed è passato agli utenti locali.
- **D.** Tutto normale: con `emergenza` il server non viene interpellato.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Un rifiuto richiede una connessione riuscita e un messaggio ricevuto; qui nessuna connessione si è aperta. E con un rifiuto non saresti entrato.
- **B.** Con una chiave sbagliata la connessione TCP si aprirebbe comunque (Socket opens crescerebbe); il problema starebbe nel contenuto.
- **C.** Corretta: i tentativi di connessione falliti dicono che il server non ha risposto su TCP 49. Il router ha considerato il metodo in errore e ha usato `local`. Il servizio TACACS+ sul server va controllato.
- **D.** Con la lista `default`, il router chiede **sempre** prima al server, qualunque sia il nome utente.

</details>

---

<a id="L54_7"></a>
## 54.7 Non chiuderti fuori

AAA è uno dei pochi argomenti in cui un errore di configurazione può lasciarti **fuori dal tuo stesso apparato**. I casi tipici:

- una lista **senza `local`** in fondo, e il server che non risponde: nessuno entra;
- nessun utente locale, oppure utenti locali con una password che nessuno ricorda;
- la lista `default` usata **anche dalla console**, che così dipende dalla rete;
- l'autorizzazione dei comandi (`aaa authorization commands`) configurata male: entri, ma ogni comando viene negato;
- la chiave diversa fra apparato e server.

Se ti chiudi fuori da remoto, resta la console. Se ti chiudi fuori anche dalla console, controlla prima il server: se è spento, irraggiungibile o ha una chiave diversa, spesso basta rimediare lì. Se non basta, resta la **procedura di recupero della password**: si va davanti all'apparato, lo si riavvia interrompendo l'avvio, si fa partire senza la configurazione salvata e la si corregge. Funziona, ma vuol dire andare in officina di notte con il portatile e il cavo console.

> **Nel mondo reale · La rete di sicurezza `reload in`.** Prima di una modifica rischiosa da remoto, alcuni tecnici scrivono `reload in 15`: se entro 15 minuti non annullano con `reload cancel`, l'apparato si riavvia con la configurazione **salvata**, cioè quella di prima. Funziona solo se non hai ancora salvato con `copy running-config startup-config`. E un riavvio interrompe il traffico: in produzione si usa con giudizio, in un orario concordato con Marta.

<a id="CG-L54-01"></a>
**Caso guidato · CG-L54-01** · la notte del venerdì

Un altro tecnico, su `SW3-OFFICINA`, ha scritto questa configurazione e ha salvato. Il sabato mattina `SRV-GESTIONE` è spento per la manutenzione del disco.

```text
aaa new-model
tacacs server SRV-GESTIONE
 address ipv4 192.168.10.234
 key Esempio-Chiave-Lab-2
aaa group server tacacs+ GESTIONE-TACACS
 server name SRV-GESTIONE
aaa authentication login default group GESTIONE-TACACS
```

1. Il tecnico prova a entrare con SSH. Il server non risponde; nella lista c'è un metodo successivo? **____**. Risultato: **____**.
2. Va alla console. Quale lista usa la console? **____**. Risultato: **____**.
3. Che cosa manca? Scrivi le righe che avrebbero evitato il problema: **____**.

<details>
<summary>Riscontro</summary>

1. **No**: la lista ha solo `group GESTIONE-TACACS`. Il metodo va in errore e non c'è riserva: **accesso negato**.
2. La console non ha una lista sua, quindi usa la **`default`**: anche lei dipende dal server. **Accesso negato** anche in console.
3. Mancano l'utente locale, il fallback e la lista dedicata alla console:

```text
username emergenza privilege 15 secret Esempio-Solo-Lab-8
aaa authentication login default group GESTIONE-TACACS local
aaa authentication login CONSOLE local
line console 0
 login authentication CONSOLE
```

Così, con il server spento, SSH funziona con `emergenza` dopo l'attesa, e la console funziona sempre. Senza queste righe nessuno entra finché il server non torna a rispondere; se non può tornare, resta solo il recupero della password davanti allo switch.

</details>

> **Errore tipico · «Ho provato e funziona.»** Provare con il server **acceso** dimostra solo metà della configurazione. Prima di salvare, prova anche il caso del server che non risponde (in laboratorio: spegni il servizio; in produzione: un test concordato). È il fallback la parte che ti salva il sabato mattina.

---

<a id="L54_8"></a>
## 54.8 Laboratorio: il consulente entra, e il server si spegne

<a id="A-L54-01"></a>
**Attività · A-L54-01** · AAA con TACACS+ in Packet Tracer

Apri la rete di L53 e salvala come `L54_aaa.pkt`. Aggiungi un portatile in più, `PORTATILE-CONS`, nella VLAN 99 (`192.168.10.235/28`, gateway `.225`). Senza HSRP, `R1-OFFICINA` ha l'indirizzo `192.168.10.225` nella VLAN 99. Attiva SSH sul router, come in L25, con una *enable secret* d'esempio, `Esempio-Solo-Lab-1`.

> In Packet Tracer i router usano la **sintassi vecchia** (`tacacs-server host …`); quella a blocchi di 54.6 arriva con la versione 9.2. L'**autenticazione** funziona. L'**autorizzazione** no: i comandi sono accettati ma non hanno effetto. L'**accounting** non fa parte del laboratorio: lo studi in 54.6.

1. **Il server.** Clicca su `SRV-GESTIONE` → *Services* → **AAA**. Metti il servizio su *On*. In *Network Configuration* aggiungi un client: *Client Name* `R1-OFFICINA`, *Client IP* `192.168.10.225`, *Secret* `Esempio-Chiave-Lab-2`, *ServerType* **Tacacs**; premi *Add*. In *User Setup* aggiungi l'utente `consulente` con password `Esempio-Solo-Lab-7`; premi *Add*.
2. **L'utente d'emergenza.** Sul router, in configurazione globale: `username emergenza privilege 15 secret Esempio-Solo-Lab-8`.
3. **AAA e server.** `aaa new-model`, poi `tacacs-server host 192.168.10.234 key Esempio-Chiave-Lab-2`.
4. **Le liste.** `aaa authentication login default group tacacs+ local` (in Packet Tracer il gruppo predefinito si chiama semplicemente `tacacs+`). Poi `aaa authentication login CONSOLE local` e, sotto `line console 0`, `login authentication CONSOLE`. Prima di uscire dalla console controlla che l'utente `emergenza` ci sia: da adesso si entra solo così.
5. **La prova con il server acceso.** Da `PORTATILE-CONS`, *Desktop → Command Prompt*: `ssh -l consulente 192.168.10.225`, password `Esempio-Solo-Lab-7`. Poi esci (`exit`) e prova `ssh -l emergenza 192.168.10.225`.
6. **La prova con il server spento** (facoltativa in Packet Tracer). Prima scrivi la tua previsione: chi entra dei due? Poi su `SRV-GESTIONE` metti il servizio AAA su *Off* e ripeti le due prove del passo 5.

<details>
<summary>Che cosa aspettarsi</summary>

5. `consulente` **entra**: il router ha chiesto al server, che ha risposto «accetto». In Packet Tracer aspettati il prompt `>`, perché nessuno ha **autorizzato** un livello più alto: passi a `#` con `enable` e la *enable secret*. `emergenza` **non entra**: il server risponde e non lo conosce.
6. Su IOS vero `consulente` **non entra** (non esiste in locale), mentre `emergenza` **entra**, dopo qualche secondo d'attesa: il server non risponde e il router passa a `local`. Sono le due previsioni della lezione. In Packet Tracer il passaggio alla riserva non è garantito: se nemmeno `emergenza` entra, rileggi la lista (`group tacacs+ local`, in quest'ordine); se è giusta, è il simulatore. La console, con la lista `CONSOLE`, non chiede niente al server.

   Se invece `emergenza` entra già al passo 5, controlla l'ordine della lista; se al passo 5 non entra nessuno, controlla che *Client IP* e *Secret* sul server coincidano con indirizzo del router e chiave.

Rimetti il servizio AAA su *On* alla fine.

</details>

<a id="A-L54-02"></a>
**Attività · A-L54-02** · variante senza istruzioni

Nello stesso file aggiungi un secondo router ISR4331, `R2-OFFICINA`: G0/0/1 `192.168.10.238/28`, collegata a una porta libera di `SW1-UFFICIO` in accesso nella VLAN 99, con SSH come in L25. Fai entrare il consulente anche lì, questa volta con **RADIUS** invece di TACACS+. Ti servono: un secondo client sul server (con il tipo giusto), la riga `radius-server host …` sul router e una lista che usi il gruppo `radius` con il fallback locale. (Con uno switch vero i comandi sarebbero gli stessi; il 2960 di Packet Tracer può non accettarli.)

<details>
<summary>Che cosa aspettarsi</summary>

Sul server: client `R2-OFFICINA`, IP `192.168.10.238`, *ServerType* **Radius**, una chiave a tua scelta. Su R2: `username emergenza privilege 15 secret …`, `aaa new-model`, `radius-server host 192.168.10.234 key …`, `aaa authentication login default group radius local`, e sulle linee VTY SSH come in L25. Con `ssh -l consulente 192.168.10.238` da `PORTATILE-CONS` il consulente entra. A server spento, su IOS vero, entrerebbe solo `emergenza`: provarlo qui è facoltativo, come al passo 6 di A-L54-01. Se nulla funziona, controlla le **porte**: client e server devono usare la stessa. Se nella scheda *AAA* del server leggi una porta RADIUS, per esempio la vecchia **1645**, scrivila anche sul router: `radius-server host 192.168.10.234 auth-port 1645 key …`. È lo stesso tranello di 54.4, dal vivo.

</details>

<a id="CT-L54-01"></a>
**Caso tuo · CT-L54-01** · la falegnameria Conti

*(Caso indipendente; gli indirizzi sono inventati.)* La falegnameria Conti di L10 ha ora quattro switch IOS XE, gestiti dalla rete `10.10.99.0/24`. Il loro server AAA è `10.10.99.20` e parla **TACACS+**. Il titolare chiede:

- che il server decida chi entra, con riserva locale se non risponde;
- che la console funzioni sempre, anche a rete spenta;
- che il server decida il livello di privilegio;
- che resti traccia dell'inizio e della fine di ogni sessione.

Scrivi la configurazione completa per uno switch (nome server `AAA-CONTI`, gruppo `CONTI-TACACS`, chiave e password d'esempio a tua scelta) e indica in che ordine la applicheresti per non chiuderti fuori.

<details>
<summary>Soluzione</summary>

```text
username emergenza privilege 15 secret Esempio-Solo-Lab-5
aaa new-model
tacacs server AAA-CONTI
 address ipv4 10.10.99.20
 key Esempio-Chiave-Lab-6
aaa group server tacacs+ CONTI-TACACS
 server name AAA-CONTI
aaa authentication login default group CONTI-TACACS local
aaa authentication login CONSOLE local
aaa authorization exec default group CONTI-TACACS local
aaa accounting exec default start-stop group CONTI-TACACS
line console 0
 login authentication CONSOLE
```

Ordine sicuro: (1) restare collegati in console o con una seconda sessione aperta; (2) **utente locale** per primo; (3) `aaa new-model`; (4) server e gruppo; (5) liste di autenticazione, con la `CONSOLE` subito; (6) autorizzazione e accounting; (7) provare con il server acceso **e** con il server che non risponde; (8) solo alla fine salvare. Una buona risposta spiega perché l'utente locale viene prima di `aaa new-model`: da quel momento le linee VTY cercano gli utenti locali o i server, e senza nessuno dei due da remoto non entra nessuno.

</details>

---

<a id="L54_9"></a>
## 54.9 Spiegalo con parole tue

<a id="E-L54-01"></a>
**Spiegalo con parole tue · E-L54-01** · *risposta aperta*

Marta chiede: «Perché tutta questa fatica? Bastava dare al consulente la password del tecnico». Rispondile in 5–7 righe. Usa le parole autenticazione, autorizzazione, accounting e riserva.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che con un **utente personale** sul server si sa sempre **chi** è entrato (autenticazione), e lo si toglie in un punto solo;
- spiega che il server decide **che cosa** può fare (autorizzazione);
- spiega che ogni sessione e ogni comando restano **registrati** (accounting);
- cita la **riserva** locale per quando il server non risponde.

**Esempio:** «Se il consulente usa la password del tecnico, per gli apparati sono la stessa persona: se qualcosa va storto non sappiamo chi è stato, e a fine contratto dovremmo cambiare la password ovunque. Con il server, il consulente ha il suo nome: gli apparati chiedono al server chi è (autenticazione) e che cosa può fare (autorizzazione), e il server si segna ogni sua sessione e ogni suo comando (accounting). Quando il contratto finisce, lo disattiviamo in un colpo solo. E se il server si guasta, c'è una password di riserva in busta chiusa nella tua cassaforte.»

</details>

---

<a id="L54_R2"></a>
## Riepilogo

- **AAA:** **autenticazione** (chi sei), **autorizzazione** (che cosa puoi fare), **accounting** (che cosa hai fatto). Gli apparati sono **client AAA** (NAS) e chiedono a un **server AAA**.
- Server centrale: utenti in un posto solo, autorizzazione decisa dal server, registro delle sessioni e dei comandi. Gli **utenti locali** restano come **riserva**.
- **TACACS+:** TCP **49**, cifra **tutto il corpo**, tre A **separate**, autorizzazione dei singoli comandi, tipico per la **gestione degli apparati**. **RADIUS:** UDP **1812/1813** (vecchie 1645/1646), cifra **solo la password**, autenticazione e autorizzazione **unite**, standard aperto, tipico per l'**accesso alla rete** (802.1X, Wi-Fi, VPN).
- Configurazione IOS XE: `aaa new-model`; `tacacs server NOME` con `address ipv4` e `key`; `aaa group server tacacs+ GRUPPO` con `server name`; `aaa authentication login default group GRUPPO local`; `aaa authorization exec default group GRUPPO local`; `aaa accounting exec|commands 15 default start-stop group GRUPPO`. Sintassi vecchia: `tacacs-server host … key …`.
- **Fallback:** il metodo successivo si prova solo se il precedente **non risponde**; un **rifiuto** chiude la questione. `local` va **dopo** il gruppo di server. Per l'accounting non esiste `local`.
- Per non chiuderti fuori: utente locale prima di `aaa new-model`, lista **solo locale per la console**, seconda sessione aperta, prova anche con il server spento. Verifica con `test aaa group`, `show tacacs`, `show privilege`.

---

<a id="L54_V"></a>
## 54.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L25, L22, L53 e L15. Annota la sicurezza, poi controlla nel paragrafo 54.11.

<a id="V-L54-01"></a>
### V-L54-01 · scelta singola

Quale funzione di AAA registra i comandi eseguiti da un utente?

- **A.** L'autenticazione.
- **B.** L'autorizzazione.
- **C.** L'accounting.
- **D.** Il fallback.

<a id="V-L54-02"></a>
### V-L54-02 · abbinamento

Abbina ogni caratteristica al protocollo.

| Caratteristica | Protocollo |
| --- | --- |
| 1. UDP 1812 e 1813 | a. TACACS+ |
| 2. Cifra tutto il corpo del messaggio | b. RADIUS |
| 3. Usato per l'802.1X sul Wi-Fi | |
| 4. TCP 49 | |
| 5. Unisce autenticazione e autorizzazione | |

<a id="V-L54-03"></a>
### V-L54-03 · scelta singola

Quale riga crea una lista di autenticazione che usa i server TACACS+ del gruppo `GESTIONE-TACACS` e, se non rispondono, gli utenti locali?

- **A.** `aaa authentication login default local group GESTIONE-TACACS`
- **B.** `aaa authentication login default group GESTIONE-TACACS none`
- **C.** `aaa authorization exec default group GESTIONE-TACACS local`
- **D.** `aaa authentication login default group GESTIONE-TACACS local`

<a id="V-L54-04"></a>
### V-L54-04 · scenario

Su `R2-OFFICINA` la lista è `group GESTIONE-TACACS local`. Il server è acceso. Il tecnico prova a entrare con l'utente locale `emergenza`, che il server non conosce. Entra? Perché? E se il server fosse spento?

<a id="V-L54-05"></a>
### V-L54-05 · trova l'errore

Un collega propone questa configurazione per `SW2-MAGAZZINO` e vuole salvarla subito:

```text
aaa new-model
tacacs server SRV-GESTIONE
 address ipv4 192.168.10.234
 key Esempio-Chiave-Lab-2
aaa group server tacacs+ GESTIONE-TACACS
 server name SRV-GESTIONE
aaa authentication login default group GESTIONE-TACACS
```

Sullo switch non c'è nessun `username`. Che cosa rischia, e che cosa aggiungeresti?

<a id="V-L54-06"></a>
### V-L54-06 · vero o falso, con motivazione

«RADIUS cifra l'intero messaggio fra l'apparato e il server, come TACACS+.»

<a id="V-L54-07"></a>
### V-L54-07 · riordino

Metti in ordine i passi per attivare AAA su un apparato **senza rischiare di chiuderti fuori**.

- **A.** Configurare `aaa authentication login default group … local`.
- **B.** Creare un utente locale con `username … secret …`.
- **C.** Scrivere `aaa new-model`.
- **D.** Provare l'accesso da una seconda sessione, con il server acceso e spento, poi salvare.
- **E.** Definire il server TACACS+ e il gruppo di server.

<a id="V-L54-08"></a>
### V-L54-08 · scelta multipla (più risposte giuste)

Quali affermazioni sono vere? Seleziona tutte le risposte corrette.

- **A.** Dopo `aaa new-model`, le linee VTY senza una lista con nome usano la lista `default`.
- **B.** Per l'accounting si può usare il metodo `local` come riserva.
- **C.** Un gruppo di server permette di aggiungere un secondo server senza cambiare le liste.
- **D.** Se il server risponde «rifiuto», il router prova il metodo successivo.
- **E.** Il server AAA deve avere registrato il client con il suo indirizzo e la stessa chiave.

<a id="V-L54-09"></a>
### V-L54-09 · ripasso L25 · scelta singola

Quale comando crea un utente locale con la password salvata come hash?

- **A.** `username emergenza password Esempio-Solo-Lab-8`
- **B.** `password Esempio-Solo-Lab-8` sotto `line vty 0 4`
- **C.** `enable password Esempio-Solo-Lab-8`
- **D.** `username emergenza secret Esempio-Solo-Lab-8`

<a id="V-L54-10"></a>
### V-L54-10 · ripasso L22 · scelta singola

TACACS+ usa TCP. Che vantaggio dà al router, rispetto a un protocollo su UDP, quando il computer del server è acceso ma il servizio TACACS+ è fermo?

- **A.** Nessuno: con UDP e con TCP il router se ne accorge allo stesso modo.
- **B.** Il router lo scopre subito, perché la connessione TCP viene rifiutata.
- **C.** TCP accende il server da remoto.
- **D.** TCP cifra i dati, UDP no.

<a id="V-L54-11"></a>
### V-L54-11 · ripasso L53 · scelta singola

Dare al consulente un utente personale che scade alla fine del contratto applica soprattutto il principio di…

- **A.** privilegio minimo.
- **B.** difesa in profondità.
- **C.** disponibilità.
- **D.** segmentazione.

<a id="V-L54-12"></a>
### V-L54-12 · ripasso L15 · calcolo

`SRV-GESTIONE` è `192.168.10.234/28`. Il portatile del consulente è `192.168.10.235` e `R1-OFFICINA` ha `192.168.10.237` nella stessa VLAN. Qual è l'intervallo di indirizzi della rete? I tre indirizzi ci stanno tutti?

---

<a id="L54_S"></a>
## 54.11 Soluzioni ragionate

<a id="S-V-L54-01"></a>
### Soluzione V-L54-01

**Risposta corretta: C.**

- **A.** L'autenticazione verifica chi sei, prima di entrare.
- **B.** L'autorizzazione decide che cosa puoi fare, non registra ciò che hai fatto.
- **C.** Corretta: l'accounting registra sessioni e comandi.
- **D.** Il fallback non è una delle tre A: è il passaggio al metodo successivo di una lista.

Rileggi [54.2](#L54_2).

<a id="S-V-L54-02"></a>
### Soluzione V-L54-02

**1–b, 2–a, 3–b, 4–a, 5–b.** Rileggi [54.4](#L54_4) e la tabella T-L54-03.

<a id="S-V-L54-03"></a>
### Soluzione V-L54-03

**Risposta corretta: D.**

- **A.** L'ordine è invertito: gli utenti locali verrebbero consultati per primi, non come riserva.
- **B.** `none` come riserva farebbe entrare **chiunque** quando il server non risponde.
- **C.** È una lista di **autorizzazione**, non di autenticazione.
- **D.** Corretta: prima il gruppo, poi `local` come riserva.

Rileggi [54.5](#L54_5).

<a id="S-V-L54-04"></a>
### Soluzione V-L54-04

Con il server acceso **non entra**: il server **risponde** con un rifiuto (per lui `emergenza` non esiste) e il router non prova `local`. Con il server spento **entra**, dopo l'attesa: il gruppo va in errore e il router passa agli utenti locali. Rileggi [54.5](#L54_5) e l'esempio ES-L54-01.

<a id="S-V-L54-05"></a>
### Soluzione V-L54-05

Rischia di **chiudersi fuori**: la lista non ha riserva, e non esistono utenti locali. Se il server non risponde (spento, irraggiungibile, chiave sbagliata), nessuno entra né da SSH né dalla **console**, che senza una lista sua usa la `default`. Bisognerebbe prima sistemare il server (riaccenderlo, ripristinare il collegamento o correggere lì la chiave); se non è possibile, resta il recupero della password davanti allo switch. Da aggiungere prima di salvare: `username emergenza privilege 15 secret …`, `local` in fondo alla lista `default`, una lista `CONSOLE` solo locale assegnata a `line console 0`. E provare con il server spento. Rileggi [54.7](#L54_7).

<a id="S-V-L54-06"></a>
### Soluzione V-L54-06

**Falso.** RADIUS nasconde **solo la password** (l'attributo *User-Password*); nome utente e altri attributi viaggiano leggibili. TACACS+ cifra tutto il corpo del messaggio. Rileggi [54.4](#L54_4).

<a id="S-V-L54-07"></a>
### Soluzione V-L54-07

**Ordine corretto: B, C, E, A, D.** Prima l'utente locale (la riserva deve esistere prima che AAA cominci a decidere), poi `aaa new-model`, poi server e gruppo (la lista deve puntare a qualcosa che esiste), poi la lista, infine la prova completa e il salvataggio. Rileggi [54.6](#L54_6) e [54.7](#L54_7).

<a id="S-V-L54-08"></a>
### Soluzione V-L54-08

**Risposte corrette: A, C, E.**

- **A.** Corretta: `default` vale per tutte le linee che non ne indicano un'altra.
- **B.** Per l'accounting non esiste il metodo `local`: i registri vanno su un server.
- **C.** Corretta: le liste puntano al gruppo; si aggiunge il server al gruppo.
- **D.** Un rifiuto è una risposta: la decisione è presa, il metodo successivo non viene provato.
- **E.** Corretta: senza il client registrato (indirizzo giusto, chiave uguale) il server non risponde o non riesce a leggere i messaggi.

Rileggi [54.5](#L54_5) e [54.6](#L54_6).

<a id="S-V-L54-09"></a>
### Soluzione V-L54-09

**Risposta corretta: D.**

- **A.** Con `password` la password è salvata in chiaro (o con una cifratura debole, se è attivo `service password-encryption`).
- **B.** È la password della linea, senza nome utente: proprio ciò che gli utenti locali e AAA sostituiscono.
- **C.** `enable password` protegge l'ingresso in modalità privilegiata, non crea utenti, ed è in chiaro.
- **D.** Corretta: `secret` la salva come hash.

Rileggi [25.4 in L25](L25_configurazione_base_ssh.md#L25_4).

<a id="S-V-L54-10"></a>
### Soluzione V-L54-10

**Risposta corretta: B.**

- **A.** UDP non apre una connessione e non ha un suo modo per rifiutarla. Il computer può segnalare la porta chiusa con un ICMP «porta irraggiungibile» (L22), ma quel messaggio può essere filtrato o ignorato: allora il router aspetta fino allo scadere del tempo. Con TCP il rifiuto arriva subito. Se invece il computer fosse spento, anche con TCP il router dovrebbe attendere lo scadere del tempo.
- **B.** Corretta: il computer risponde con un `RST` alla richiesta di aprire la connessione; il router sa che il metodo è in errore e passa al successivo.
- **C.** Nessun protocollo di trasporto accende un server.
- **D.** TCP non cifra niente: la cifratura di TACACS+ è del protocollo stesso.

Rileggi [22.3 in L22](L22_tcp_udp.md#L22_3).

<a id="S-V-L54-11"></a>
### Soluzione V-L54-11

**Risposta corretta: A.**

- **A.** Corretta: solo l'accesso che serve, solo per il tempo che serve.
- **B.** La difesa in profondità è la somma di più strati; qui si parla di **quanto** accesso dare a una persona.
- **C.** La disponibilità è una proprietà da proteggere, non un principio per assegnare gli accessi.
- **D.** La segmentazione divide la rete in zone.

Rileggi [53.6 in L53](L53_sicurezza_concetti.md#L53_6).

<a id="S-V-L54-12"></a>
### Soluzione V-L54-12

Il /28 ha blocchi di 16 indirizzi: 224, 240… `.234` sta nel blocco **192.168.10.224–192.168.10.239** (rete `.224`, broadcast `.239`, host da `.225` a `.238`). `.235` e `.237` ci stanno: tutti e tre sono nella stessa rete, la VLAN 99. Rileggi [15.6 in L15](L15_subnetting_1.md#L15_6).

---

<a id="L54_K"></a>
## 54.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L54-01 | Le tre A? | Autenticazione (chi sei), autorizzazione (che cosa puoi fare), accounting (che cosa hai fatto) |
| K-L54-02 | TACACS+: trasporto e porta? | TCP 49 |
| K-L54-03 | RADIUS: trasporto e porte? | UDP 1812 (autenticazione) e 1813 (accounting); vecchie 1645/1646 |
| K-L54-04 | Che cosa cifrano TACACS+ e RADIUS? | TACACS+ tutto il corpo; RADIUS solo la password |
| K-L54-05 | Uso tipico di TACACS+ e di RADIUS? | TACACS+ gestione degli apparati; RADIUS accesso alla rete (802.1X, Wi-Fi, VPN) |
| K-L54-06 | Comando che accende AAA? | `aaa new-model` |
| K-L54-07 | Lista di login con server e riserva locale? | `aaa authentication login default group GRUPPO local` |
| K-L54-08 | Quando si passa al metodo successivo? | Solo se il precedente non risponde (errore), non se rifiuta |
| K-L54-09 | Come si protegge la console da un server irraggiungibile? | Lista solo locale (`aaa authentication login CONSOLE local`) e `login authentication CONSOLE` su `line console 0` |
| K-L54-10 | Comandi per verificare AAA? | Un accesso vero da una seconda sessione, `show tacacs`, `show privilege`; `test aaa group`, se la versione lo accetta |

---

<a id="L54_F"></a>
## Fonti della lezione

- T. Dahm e altri, *The Terminal Access Controller Access-Control System Plus (TACACS+) Protocol*, RFC 8907, 2020.
- C. Rigney e altri, *Remote Authentication Dial In User Service (RADIUS)*, RFC 2865, 2000; C. Rigney, *RADIUS Accounting*, RFC 2866, 2000.
- S. Winter e altri, *Transport Layer Security (TLS) Encryption for RADIUS*, RFC 6614, 2012 (RadSec, sperimentale); T. Dahm e altri, *TACACS+ over TLS 1.3*, RFC 9887, dicembre 2025 (supporto sugli apparati da verificare).
- Cisco, *Security and VPN Configuration Guide*, IOS XE 17.x (capitoli «Configuring Authentication» e «Configuring TACACS»), e *Security Configuration Guide*, Catalyst 9300, IOS XE 17.17 («Configuring RADIUS»): sintassi `tacacs server`, `aaa group server`, liste di metodi, porte RADIUS predefinite 1645/1646. Capitoli «Configuring Authorization» e «Configuring Accounting» (non riscontrato).
- Cisco, *Troubleshoot TACACS on Catalyst 9000 Series Switches*, documento 200467 (`test aaa group` con `legacy`).
- Cisco, *Security Command Reference*, voci `test aaa group`, `show tacacs`, `aaa session-id` (formato degli output da verificare su IOS XE reale).
- Cisco, *User Security Configuration Guide, Cisco IOS Release 15S*, capitolo «Configuring Security with Passwords, Privileges, and Logins» (livelli 1 e 15, `show privilege`), https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_usr_cfg/configuration/15-s/sec-usr-cfg-15-s-book/sec-cfg-sec-4cli.html.
- Cisco, *System Message Guide*, IOS XE SD-WAN 16.12, messaggi AAA (`DROPACCTFAIL`: registro di accounting scartato dopo i tentativi), https://www.cisco.com/c/en/us/td/docs/routers/sdwan/sem/xe-16-12/ISR/b-sem-sd-wan-16-12-x/m-sem-sd-wan-16-12-x-AAA-COMMON_FIB.pdf.
- Cisco Packet Tracer, guida in linea: comandi AAA del router, https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm; domande frequenti, sull'autorizzazione senza effetto, https://tutorials.ptnetacad.net/help/default/faqTroubleShoot.htm. Cisco Networking Academy, attività Packet Tracer *Configure AAA Authentication on Cisco Routers* e *Configure Server-based AAA with TACACS+ and RADIUS*, dai corsi su netacad.com (non riscontrato).
- R. Braden, *Requirements for Internet Hosts - Communication Layers*, RFC 1122, 1989, § 4.1.3.1 (ICMP «porta irraggiungibile» per una porta UDP chiusa).
- Cisco, programma ufficiale dell'esame 200-301 v2.0, obiettivo 4.1.

La ditta del consulente, gli utenti `consulente` ed `emergenza`, le chiavi e le password (`Esempio-…`) sono inventati e servono solo per il laboratorio: non riusarli mai su apparati veri. La falegnameria Conti è il caso indipendente di L10; i suoi indirizzi sono inventati. Il formato dei registri di accounting della tabella in 54.6 è semplificato: ogni server AAA ha il suo.

---

[← Lezione 53 · Pensare la sicurezza](L53_sicurezza_concetti.md) · [Indice](../README.md#indice) · [Lezione 55 · ACL standard →](L55_acl_standard.md)
