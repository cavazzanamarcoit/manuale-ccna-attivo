<a id="l63"></a>
# Lezione 63 · Chiedere aiuto all'AI

*Parte IX · La rete moderna*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza. La pausa naturale è dopo il paragrafo 63.4. |
| **Ti serve** | Carta e matita. Packet Tracer per il laboratorio. Un assistente di AI è facoltativo: la lezione si svolge tutta anche senza. |
| **Prima di questa lezione** | [L46 Syslog e NTP](L46_syslog_ntp.md), [L56 ACL estese](L56_acl_estese.md) e [L61 Modi di gestire una rete](L61_gestione_rete.md). |
| **Esame CCNA v2.0** | 5.2: scegliere un prompt da inviare a un sistema di AI generativa per un compito di rete, tenendo conto di classificazione dei dati, formato dell'output, persona e istruzioni. |

**Alla fine di questa lezione saprai:**

1. spiegare in parole semplici che cosa fa un modello di **AI generativa** e perché può inventare;
2. riconoscere e scrivere le parti di un buon **prompt**: istruzioni, contesto, persona, formato dell'output;
3. **classificare i dati** e decidere che cosa non deve mai uscire dall'azienda;
4. **anonimizzare** una configurazione senza toglierle significato;
5. **verificare** una risposta prima che un comando tocchi la rete.

---

<a id="l63_1"></a>
## 63.1 Il problema di oggi: «chiedilo all'intelligenza artificiale»

Giorgio, in magazzino, ha una richiesta piccola. Dal suo tablet vorrebbe stampare le bolle sulla stampante dell'ufficio, la `192.168.10.171`. Oggi non può: l'ACL `MAGAZZINO-IN`, che hai scritto in L56, lascia passare verso l'ufficio soltanto il gestionale.

Marta ha letto un articolo e ha una proposta:

> «Incolla tutto in uno di quegli assistenti, la configurazione intera, e fatti dire che cosa cambiare. Due minuti e abbiamo finito.»

Il tecnico alza un sopracciglio: «L'aiuto va benissimo, lo uso anch'io. Ma in quella frase ci sono due problemi. Il primo è *tutto*. Il secondo è *abbiamo finito*. Facciamo la prova proprio con questa richiesta: la riga giusta l'hai già trovata sulla carta in L56, quindi sei in grado di **giudicare** la risposta.»

Poi apre un foglio e ti mostra **tre modi** di fare la stessa richiesta. Uno solo va bene. Alla fine della lezione saprai dire quale, perché, e che cosa fare **dopo** aver ricevuto la risposta.

<a id="l63_p"></a>
### Prova a indovinare

<a id="p-l63-01"></a>
**Prova a indovinare · P-L63-01** · *previsione*

Chiedi a un assistente di AI un comando Cisco poco usato. Ti risponde con sicurezza, con una sintassi perfettamente credibile. Il comando, però, non esiste. Perché può succedere?

- **A.** L'assistente ha consultato un manuale vecchio e ha copiato male.
- **B.** L'assistente lo fa apposta, per controllare se stai attento.
- **C.** L'assistente produce il testo più plausibile, e plausibile non vuol dire vero.
- **D.** È un guasto raro: se riscrivi la stessa domanda, la seconda risposta è giusta.

<a id="p-l63-02"></a>
**Prova a indovinare · P-L63-02** · *previsione*

Devi mandare a un servizio di AI pubblico un pezzo di configurazione. Quale riga è la più pericolosa da incollare?

- **A.** `switchport mode trunk`
- **B.** `tacacs server SRV-GESTIONE` con sotto la riga `key 7 …`
- **C.** `spanning-tree mode rapid-pvst`
- **D.** `description Stampante ufficio`

Le risposte arriveranno nei paragrafi 63.2 e 63.4.

<a id="l63_r"></a>
### Cosa ti serve già sapere

<a id="r-l63-01"></a>
**Controllo lampo · R-L63-01**

In un'ACL estesa, in quale ordine il router legge le righe, e che cosa succede dopo la prima che corrisponde?

<details>
<summary>Riscontro</summary>

Le legge **dall'alto in basso**, in ordine di numero. Alla **prima** riga che corrisponde si ferma e fa quello che dice la riga. Per questo una riga giusta nel posto sbagliato può non servire a niente. Se non ti veniva, rileggi [55.2 in L55](L55_acl_standard.md#l55_2) e [56.2 in L56](L56_acl_estese.md#l56_2).

</details>

<a id="r-l63-02"></a>
**Controllo lampo · R-L63-02**

Che differenza c'è fra una password scritta con `secret` e una scritta con cifratura di tipo 7?

<details>
<summary>Riscontro</summary>

`secret` salva un **hash**: dal valore scritto non si torna direttamente alla password. Il **tipo 7** è solo una mascheratura: chi legge la stringa ricava la password in un attimo. Se non ti veniva, rileggi [25.3 in L25](L25_configurazione_base_ssh.md#l25_3).

</details>

<a id="r-l63-03"></a>
**Controllo lampo · R-L63-03**

In un messaggio syslog, quale parte ti dice quanto è grave il problema?

<details>
<summary>Riscontro</summary>

La cifra fra la *facility* e il nome breve: in `%LINK-3-UPDOWN` è il **3** (*error*). Più il numero è basso, più è grave. Se non ti veniva, rileggi [46.3 in L46](L46_syslog_ntp.md#l46_3).

</details>

---

<a id="l63_2"></a>
## 63.2 Che cosa fa davvero un modello generativo

**AI** sta per *Artificial Intelligence*, intelligenza artificiale. L'**AI generativa** (*generative AI*) è la famiglia che **produce** contenuti nuovi: testo, immagini, codice, configurazioni. Gli assistenti che rispondono per iscritto usano un **modello linguistico** (*large language model*, **LLM**): un programma che, durante l'addestramento, ha letto quantità enormi di testo e ha imparato quali parole tendono a seguirne altre.

Il testo che gli mandi si chiama **prompt**. Il modello lo legge e costruisce la risposta un pezzetto alla volta, scegliendo ogni volta una continuazione **probabile**. Non è poco: per continuare bene una frase sulle ACL bisogna aver «digerito» moltissime ACL. Ma questo meccanismo ha quattro conseguenze pratiche.

1. **Può inventare.** Quando non ha informazioni solide, il modello produce lo stesso una frase ben fatta. Si chiama **allucinazione** (*hallucination*): un contenuto falso, presentato con lo stesso tono di uno vero.
2. **Non vede la tua rete.** Sa solo quello che c'è nel prompt. Se non gli dici che esiste un secondo router, non può ricordartelo: nel migliore dei casi te lo chiede.
3. **Ha imparato fino a una certa data.** Versioni e comandi usciti dopo possono mancargli, a meno che il servizio non consulti anche documenti aggiornati.
4. **Non risponde sempre allo stesso modo.** La stessa domanda può dare due risposte diverse. Riprovare non è una verifica.

Ecco la risposta a **P-L63-01**: è la **C**. Il modello cerca il testo plausibile, e un comando inventato con la forma giusta è plausibilissimo. Non sta copiando male da un manuale (**A**): in generale non sta copiando da nessuna parte. Non ti mette alla prova (**B**). E rifare la domanda (**D**) può darti un altro errore, oppure lo stesso, ripetuto con uguale sicurezza.

> **Sotto il cofano · Token e finestra di contesto.** Il modello non lavora direttamente sulle parole ma su **token**, pezzi di testo lunghi in media qualche lettera: una parola breve e comune può essere un token solo, una lunga o rara si divide in più token. Il numero di token che può tenere presenti in una conversazione si chiama **finestra di contesto** (*context window*). Se incolli una configurazione di diecimila righe, una parte può restare fuori, o pesare poco. È un altro motivo per mandare **solo il pezzo che serve**.

Questo non vuol dire che l'AI sia inutile. Vuol dire che è adatta ai compiti in cui **tu puoi controllare** il risultato:

| Compito | Adatto? | Perché |
| --- | --- | --- |
| Spiegare un messaggio di log | sì | confronti con la guida e con gli `show` |
| Scrivere la **bozza** di un'ACL o di un playbook | sì | la leggi riga per riga e la provi in laboratorio |
| Riassumere cento righe di log anonimizzate | sì, con cautela | può saltare la riga decisiva: conserva l'originale |
| Dire se **adesso** il trunk è su | no | non vede lo switch: lo dice `show interfaces trunk` |
| Decidere se spegnere il router di venerdì pomeriggio | no | è una decisione di Marta, con le sue conseguenze |

<a id="q-l63-01"></a>
**Ferma e prova · Q-L63-01** · *scelta singola*

Un assistente ti ha dato un comando che non conosci. Qual è il modo più affidabile per sapere se esiste sul tuo switch?

- **A.** Cercarlo nella guida di riferimento della tua versione e provarlo con il `?` su un apparato di laboratorio.
- **B.** Chiedere allo stesso assistente: «Sei sicuro?».
- **C.** Rifare la domanda tre volte e tenere la risposta più frequente.
- **D.** Controllare che la sintassi somigli a quella degli altri comandi.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: la guida e l'aiuto in linea di IOS sono fonti **indipendenti** dal modello.
- **B.** Può confermare un errore, oppure «correggere» una risposta giusta solo perché hai mostrato un dubbio.
- **C.** Un errore plausibile può essere anche il più frequente.
- **D.** La somiglianza è proprio quello che il modello sa imitare meglio.

</details>

---

<a id="l63_3"></a>
## 63.3 Anatomia di un buon prompt

Immagina di affidare un lavoro a un collega bravissimo, arrivato cinque minuti fa, che non ha mai visto l'officina. Se gli dici «sistema la stampante», farà domande, o peggio tirerà a indovinare. Gli servono quattro cose, e sono le stesse che servono a un modello.

<a id="t-l63-01"></a>
**Tabella 63.1 · T-L63-01** · le quattro parti di un prompt, più una regola

| Parte | Domanda a cui risponde | Esempio per la stampante di Giorgio |
| --- | --- | --- |
| **Istruzioni** (*instructions*) | Che cosa devi fare, di preciso? Che cosa **non** devi fare? | «Proponi la riga da aggiungere. Non cambiare le righe esistenti.» |
| **Contesto** (*context*) | Qual è la situazione? Quali dati ti servono? | l'ACL attuale, dov'è applicata, l'apparato, la versione |
| **Persona** (*persona*) o ruolo | Con quale competenza, e per quale lettore? | «Agisci come un amministratore di reti Cisco che spiega a un principiante.» |
| **Formato dell'output** (*output format*) | In che forma vuoi la risposta? | «Prima il blocco di comandi, poi una tabella riga per riga.» |
| *Regola:* **classificazione dei dati** (*data classification*) | Che cosa **posso** mandare a questo servizio? | nomi e indirizzi sostituiti, nessun segreto |

Le prime quattro sono parti del **testo**. La quinta è diversa: è un filtro che applichi **prima** di premere invio, e il programma d'esame la mette sullo stesso piano delle altre. Le dedichiamo il paragrafo 63.4.

Qualche osservazione su ciascuna.

**Istruzioni.** Usa un verbo preciso: *spiega*, *confronta*, *elenca*, *proponi una bozza*. Scrivi anche i **limiti**, per esempio «se ti manca un'informazione, chiedila invece di supporla». È una delle frasi più utili che puoi aggiungere: non elimina le invenzioni, ma ti fa vedere dove il modello è incerto.

**Contesto.** Poco e giusto. Per un'ACL bastano l'ACL, l'interfaccia, il verso, il modello e la versione del sistema. Tutta la *running-config* non serve, e aumenta il rischio.

**Persona.** Orienta il **tono** e il **livello** della risposta: «rispondi a un esperto» e «rispondi a Marta, che non è un tecnico» danno testi diversi. Non aggiunge conoscenze che il modello non ha. Scrivere «sei il massimo esperto mondiale» non rende vero un comando inventato.

**Formato.** Una tabella, un elenco numerato, un blocco di comandi senza commenti, un JSON con certe chiavi ([L62](L62_ansible.md#l62_3)). Il formato giusto ti fa risparmiare tempo e, soprattutto, rende la risposta **facile da controllare**.

<a id="f-l63-01"></a>
**Figura 63.1**

![Un foglio diviso in quattro parti, persona, istruzioni, contesto e formato, passa da un cancello chiamato classificazione dei dati. Il cancello trattiene password, chiavi e indirizzi pubblici; solo dopo il foglio raggiunge il servizio di AI.](../figure/L63/F-L63-01.svg)

Un prompt ben fatto ha parti riconoscibili. La classificazione dei dati non è una parte del testo: è il cancello da cui passa tutto, prima dell'invio.

<a id="q-l63-02"></a>
**Ferma e prova · Q-L63-02** · *abbinamento*

Abbina ogni frase alla parte del prompt a cui appartiene.

| Frase | Parte |
| --- | --- |
| 1. «Rispondi con una tabella: messaggio, significato, controllo da fare.» | a. Persona |
| 2. «Agisci come un formatore che prepara al CCNA.» | b. Istruzioni |
| 3. «Lo switch è un Catalyst 9200 con IOS XE 17; la porta collega un telefono.» | c. Formato dell'output |
| 4. «Spiega i messaggi e non proporre modifiche alla configurazione.» | d. Contesto |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–d, 4–b.**

La 1 dice in che **forma** vuoi la risposta. La 2 sceglie **chi** parla. La 3 descrive la **situazione**. La 4 dice **che cosa fare**, e che cosa non fare: anche un divieto è un'istruzione.

</details>

<a id="es-l63-01"></a>
**Esempio svolto · ES-L63-01** · da una riga vaga a un prompt

Partenza: «Cosa significa questo log?», con incollate quaranta righe.

1. **Qual è il compito?** Non «capire il log», ma «spiegarmi **un** messaggio e dirmi che cosa controllare». Istruzione: *spiega il messaggio e indica tre cause possibili, dalla più probabile*.
2. **Che contesto serve?** Il messaggio, il tipo di apparato, che cosa c'è su quella porta. Non le altre trentanove righe.
3. **Per chi?** Per chi studia il CCNA. Persona: *formatore di reti*.
4. **In che forma?** *Una tabella con causa e comando `show` per verificarla*. Così ogni riga della risposta porta con sé il suo controllo.
5. **Che cosa tolgo?** Il nome dello switch, la descrizione della porta, il nome utente se compare.

Risultato:

```
Agisci come un formatore di reti che prepara al CCNA.
Spiega in parole semplici il messaggio syslog riportato sotto.
Contesto: switch Cisco Catalyst con IOS XE; alla porta e collegato
un telefono IP con un PC dietro.
  %PM-4-ERR_DISABLE: psecure-violation error detected on Gi1/0/8,
  putting Gi1/0/8 in err-disable state
Rispondi con una tabella: causa possibile, perche, comando show
per verificarla. Al massimo tre righe, dalla piu probabile.
Non proporre comandi di configurazione. Se ti manca
un'informazione, chiedila.
```

Nota che l'istruzione «non proporre comandi di configurazione» non è pignoleria: in questo momento vuoi **capire**. Riaccendere una porta prima di aver capito perché si è spenta è l'errore di [57.5 in L57](L57_port_security.md#l57_5).

---

<a id="l63_4"></a>
## 63.4 Classificare i dati: che cosa non esce mai

Quando premi invio, il testo lascia l'azienda e arriva sui computer di qualcun altro. Che cosa succede dopo dipende dal **contratto**: alcuni servizi conservano le conversazioni, alcuni possono usarle per migliorare i modelli, altri si impegnano a non farlo. Con un servizio pubblico usato «al volo», di solito nessuno in azienda ha letto quelle condizioni.

Per questo la domanda non è «mi fido dell'AI?», ma «**questo dato può stare lì?**». Classificare i dati (*data classification*) vuol dire dare a ogni informazione un'etichetta, e a ogni etichetta una regola.

<a id="t-l63-02"></a>
**Tabella 63.2 · T-L63-02** · quattro classi di dati, applicate alla rete

| Classe | Esempi | Servizio pubblico | Servizio approvato dall'azienda |
| --- | --- | --- | --- |
| **Pubblico** | la sintassi di un comando, il testo di una RFC, il significato di un messaggio syslog | sì | sì |
| **Interno** | nomi degli apparati, piano di indirizzi, VLAN, descrizioni, versioni in uso | solo **anonimizzato** | secondo la politica aziendale |
| **Riservato** | nomi di clienti e dipendenti, log con nomi utente, indirizzi pubblici, schemi delle difese | no | solo se la politica lo prevede |
| **Segreto** | password, **hash**, chiavi TACACS+/RADIUS, chiavi VPN, password del Wi-Fi, *community* SNMP, chiavi private, token delle API | **mai** | **mai** |

I nomi delle classi cambiano da un'azienda all'altra; l'idea no. Se l'azienda ha una politica, vale quella. Se non ce l'ha, chiedi a chi decide: all'officina è Marta.

Ecco la risposta a **P-L63-02**: è la **B**. La chiave TACACS+ è un **segreto**, e il tipo 7 è reversibile: chi legge la riga ha la chiave, e con la chiave può provare a ingannare il sistema che decide chi amministra gli apparati. Le righe **A** e **C** sono sintassi comune: da sole non dicono niente dell'officina. La **D** rivela un dettaglio interno, e va tolta o resa neutra, ma non apre nessuna porta.

Ora guarda un estratto di configurazione con questi occhi. I valori sono tagliati apposta.

```
hostname R1-OFFICINA
enable secret 9 $9$…
username emergenza privilege 15 secret 9 $9$…
!
tacacs server SRV-GESTIONE
 address ipv4 192.168.10.234
 key 7 …
!
crypto ikev2 keyring CHIAVI-VPN
 peer CARROZZERIA
  pre-shared-key …
!
interface GigabitEthernet0/0/0
 description WAN verso il provider
 ip address 198.51.100.37 255.255.255.252
 ip nat outside
```

- **Segreti:** l'hash dopo `enable secret`, quello dell'utente `emergenza`, la chiave TACACS+, la chiave della VPN. L'hash non si inverte, ma chi lo possiede può provare una password dopo l'altra sul proprio computer, giorno e notte, senza che nessuno se ne accorga. Trattalo come una password.
- **Riservati:** l'indirizzo pubblico e il nome dell'utente di emergenza. Insieme dicono a un estraneo **dove** bussare e **con quale nome**.
- **Interni:** il nome del router, l'indirizzo e il nome del server di gestione, il nome dell'altra sede, la descrizione.
- **Pubblico:** la struttura dei comandi.

> **Errore tipico · «Tanto è un indirizzo privato».** `192.168.10.234` non si raggiunge da Internet ([14.3 in L14](L14_indirizzi_speciali.md#l14_3)), quindi sembra innocuo. Ma insieme a nomi, ruoli e regole racconta **com'è fatta** la rete e dov'è il server che comanda. È la ricognizione di [53.5 in L53](L53_sicurezza_concetti.md#l53_5), fatta da te al posto dell'attaccante.

> **Nel mondo reale · Il segreto è già uscito.** Se ti accorgi di aver incollato una password o una chiave in un servizio esterno, cancellare la conversazione **non basta**: non sai chi l'ha già copiata. Il segreto va considerato perso. Si **cambia** subito, su tutti gli apparati che lo usano, e si avvisa chi è responsabile. Nasconderlo è l'unica mossa davvero sbagliata.

<a id="q-l63-03"></a>
**Ferma e prova · Q-L63-03** · *scelta multipla (più risposte giuste)*

Quali di questi elementi **non** vanno mai incollati in un servizio esterno, nemmeno se l'azienda lo ha approvato?

- **A.** La riga `pre-shared-key` di una VPN
- **B.** Il testo `show ip interface brief`
- **C.** L'hash di `enable secret`
- **D.** La password della rete `Rossi-Staff`
- **E.** La domanda «che cosa fa `spanning-tree portfast`?»

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, D.**

- **A.** Corretta: è la chiave che protegge il tunnel.
- **B.** È solo il **nome** di un comando, pubblico. Il suo *output*, con indirizzi veri, sarebbe invece un dato interno.
- **C.** Corretta: un hash si può attaccare con calma, fuori dalla tua rete.
- **D.** Corretta: è un segreto, qualunque sia il servizio.
- **E.** È una domanda di sintassi, senza dati dell'azienda.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: quali sono le quattro parti di un prompt? Che cosa fai se un segreto è già uscito?

---

<a id="l63_5"></a>
## 63.5 Anonimizzare senza perdere il senso

Togliere i segreti è facile: si cancella la riga, o si scrive `<RIMOSSO>`. I dati **interni** sono più delicati, perché al modello servono: senza indirizzi, un'ACL non vuol dire niente. La soluzione è **sostituirli**, non toglierli.

Tre regole.

1. **Sostituzione coerente.** Lo stesso valore diventa sempre lo stesso sostituto. Se `.170` diventa in un punto `.170` e in un altro `.20`, hai creato un errore che nella rete non c'è.
2. **Conserva la struttura.** Prefissi, wildcard e appartenenza alle reti devono restare uguali. Il modo più semplice è cambiare la **parte comune** degli indirizzi e tenere l'ultimo ottetto.
3. **Tieni tu la tabella delle sostituzioni**, in un file che resta in azienda. Ti serve per tradurre la risposta al ritorno.

Per l'officina il tecnico usa questa:

<a id="t-l63-03"></a>
**Tabella 63.3 · T-L63-03** · la tabella delle sostituzioni (resta in azienda)

| Valore vero | Sostituto | Che cosa si conserva |
| --- | --- | --- |
| `192.168.10.` | `172.16.50.` | l'ultimo ottetto, quindi le `/27`, le `/28` e le wildcard |
| `198.51.100.37` | `203.0.113.5` | il fatto che sia un indirizzo pubblico |
| `R1-OFFICINA` | `ROUTER-A` | il ruolo |
| `MAGAZZINO-IN` | `ACL-ZONA-B` | il fatto che sia un nome |
| ogni segreto | `<RIMOSSO>` | niente, ed è giusto così |

Perché funziona con le wildcard? `192.168.10.192 0.0.0.15` va da `.192` a `.207`. `172.16.50.192 0.0.0.15` va da `172.16.50.192` a `172.16.50.207`: stessa dimensione, stesso confine. Se avessi messo `172.16.50.208` al posto di `.192`, la rete sarebbe cambiata, e la risposta sarebbe stata sbagliata **per colpa tua**.

Su un computer Linux la parte meccanica si può affidare a `sed`, che cerca e sostituisce testo in un file:

```
utente@automazione:~$ sed -e 's/192\.168\.10\./172.16.50./g' \
    -e 's/R1-OFFICINA/ROUTER-A/g' \
    -e 's/MAGAZZINO-IN/ACL-ZONA-B/g' acl.txt > acl_anonima.txt
```

Le barre rovesciate prima dei punti servono perché, per `sed`, un punto da solo vuol dire «un carattere qualunque». Ma `sed` toglie solo quello che gli hai detto di togliere. **L'ultimo controllo lo fai tu, con gli occhi**, leggendo `acl_anonima.txt` dall'inizio alla fine.

> **Errore tipico · Lo screenshot.** Un'immagine della finestra del terminale porta con sé il prompt con il nome dell'apparato, la barra del titolo con l'indirizzo, magari una password nella riga sopra. Manda testo, non immagini: il testo lo puoi ripulire.

<a id="cg-l63-01"></a>
**Caso guidato · CG-L63-01** · ripulire un log

Per vedere che cosa blocca il tablet di Giorgio hai aggiunto per qualche minuto `log` alla riga 20 dell'ACL ([56.6 in L56](L56_acl_estese.md#l56_6)). Vuoi chiedere a un servizio pubblico che cosa significano queste righe. Completa la versione anonima con la tabella T-L63-03.

```
Dec  9 16:05:41.207 CET: %SEC-6-IPACCESSLOGP: list MAGAZZINO-IN denied tcp 192.168.10.196(51734) -> 192.168.10.171(9100), 1 packet
Dec  9 16:06:02.514 CET: %SYS-5-CONFIG_I: Configured from console by tecnico on vty0 (192.168.10.234)
```

1. `… list` **____** `denied tcp` **____**`(51734) ->` **____**`(9100), 1 packet`
2. Nella seconda riga c'è un dato in più da sostituire, che nella tabella manca: **____**
3. Le porte `51734` e `9100` vanno nascoste? **____**

<details>
<summary>Riscontro</summary>

1. `list` **`ACL-ZONA-B`** `denied tcp` **`172.16.50.196`**`(51734) ->` **`172.16.50.171`**`(9100), 1 packet`.
2. Il **nome utente** `tecnico`: diventa, per esempio, `UTENTE-1`. Va aggiunto alla tabella delle sostituzioni. E la seconda riga serve davvero alla domanda? Se no, il modo migliore di ripulirla è **non mandarla**.
3. **No**: la `51734` è una porta temporanea del client, la `9100` è la porta su cui ricevono i dati molte stampanti di rete. Senza la `9100` il modello non potrebbe capire che si tratta di una stampa.

</details>

<a id="q-l63-04"></a>
**Ferma e prova · Q-L63-04** · *trova l'errore*

Un collega anonimizza così: `192.168.10.161/27` diventa `10.1.1.1/27`, `192.168.10.175/27` diventa `10.1.1.60/27`. Poi chiede all'assistente perché il PC non raggiunge il gateway. Che cosa succederà?

<details>
<summary>Riscontro</summary>

Nella rete vera `.161` e `.175` stanno nella **stessa** `/27` (da `.160` a `.191`). Nella versione anonima, `10.1.1.1/27` sta nella rete da `.0` a `.31` e `10.1.1.60/27` in quella da `.32` a `.63`: due reti **diverse**. L'assistente risponderà, con ragione, che il gateway è fuori dalla rete del PC: un guasto creato dall'anonimizzazione. Bastava tenere l'ultimo ottetto.

</details>

---

<a id="l63_6"></a>
## 63.6 Tre prompt, uno solo va bene

Torniamo al foglio del tecnico. Il compito: permettere ai dispositivi del magazzino di stampare sulla stampante dell'ufficio, porta TCP `9100`, senza aprire altro.

**Prompt 1**

```
Non riesco a stampare dal magazzino. Come risolvo?
```

**Prompt 2**

```
Sei un esperto Cisco. Questa e la configurazione completa del nostro
router R1-OFFICINA dell'Officina Rossi. Modifica l'ACL in modo che i
tablet stampino sulla 192.168.10.171, porta 9100. Rispondi solo con
i comandi.
  [seguono 310 righe, dalla prima all'ultima, con enable secret,
   chiave TACACS+ e indirizzo pubblico]
```

**Prompt 3**

```
Agisci come un amministratore di reti Cisco che spiega a un collega
alle prime armi.

Contesto: router con IOS XE 17. L'ACL qui sotto e applicata in
ingresso sulla sottointerfaccia della zona B (172.16.50.192/28).
  ip access-list extended ACL-ZONA-B
   5 permit tcp host 172.16.50.201 host 172.16.50.170
   10 permit tcp 172.16.50.192 0.0.0.15 host 172.16.50.170 eq 443
   20 deny ip 172.16.50.192 0.0.0.15 172.16.50.160 0.0.0.31
   30 permit ip any any

Compito: i dispositivi della zona B devono poter stampare sulla
stampante 172.16.50.171, porta TCP 9100. Nient'altro deve cambiare.
Proponi la modifica minima, senza riscrivere le righe esistenti.

Formato: 1) il blocco di comandi; 2) una tabella che spieghi ogni
parte della riga nuova; 3) i comandi show per verificarla.
Se ti manca un'informazione, chiedila invece di supporla.
```

Prima di leggere il commento, decidi da solo.

<a id="q-l63-05"></a>
**Ferma e prova · Q-L63-05** · *scelta singola*

Il Prompt 2 ha una persona, un compito preciso, tutto il contesto e un formato. Perché è il **peggiore** dei tre?

- **A.** Perché chiede solo i comandi, senza spiegazione.
- **B.** Perché porta fuori dall'azienda segreti e dati riservati, e il danno non si annulla.
- **C.** Perché 310 righe sono troppe per qualunque modello.
- **D.** Perché la persona «esperto Cisco» è troppo generica.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** È un difetto vero (la risposta sarà più difficile da controllare), ma si rimedia con un secondo messaggio.
- **B.** Corretta: il Prompt 1 fa perdere tempo, il Prompt 2 fa perdere segreti.
- **C.** Molti modelli leggono ben più di 310 righe. Il problema non è la quantità, è **che cosa** c'è dentro.
- **D.** Anche un ruolo breve può bastare, e non ha conseguenze sulla sicurezza.

</details>

<a id="t-l63-04"></a>
**Tabella 63.4 · T-L63-04** · i tre prompt a confronto

| | Prompt 1 | Prompt 2 | Prompt 3 |
| --- | --- | --- | --- |
| Istruzioni | vaghe | precise | precise, con i limiti |
| Contesto | nessuno | troppo | quello che serve |
| Persona | assente | presente | presente, con il lettore |
| Formato | assente | solo comandi | adatto al controllo |
| Classificazione dei dati | nessun dato | **violata** | rispettata |
| Esito | risposta generica | segreti da cambiare | bozza da verificare |

Il Prompt 1 non è pericoloso, è **inutile**: la risposta parlerà di driver, carta inceppata e riavvii, perché il modello non può sapere dell'ACL. Il Prompt 3 è quello giusto. Non perché sia il più lungo: un prompt lungo può essere pessimo, e il 2 lo dimostra.

> **All'esame.** L'obiettivo 5.2 chiede di **scegliere** un prompt fra più proposte, e nomina quattro componenti: **classificazione dei dati**, **formato dell'output**, **persona**, **istruzioni**. Il contesto non è nell'elenco ufficiale, ma senza contesto le istruzioni restano vaghe. Leggi prima i dati e scarta subito ogni prompt che contiene segreti o dati interni in chiaro, per quanto sia ben scritto. Fra quelli rimasti, cerca istruzioni precise, contesto sufficiente, persona adatta e formato richiesto dalla domanda.

---

<a id="l63_7"></a>
## 63.7 La risposta è una bozza: come si verifica

Mandi il Prompt 3. L'assistente risponde con tono sicuro (la risposta è costruita per la lezione, con errori tipici):

```
ip access-list extended ACL-ZONA-B
 40 permit tcp 172.16.50.192 255.255.255.240 host 172.16.50.171 eq 9100

Per verificare: show access-lists ACL-ZONA-B
               show ip access-list test ACL-ZONA-B
```

A prima vista è perfetta. Leggila come leggeresti il lavoro di un apprendista.

**Primo errore: la posizione.** La riga `40` viene dopo la `20`, che scarta tutto il traffico dal magazzino all'ufficio. La stampa va verso `.171`, che è nella `/27` dell'ufficio: decide la riga 20, e la 40 non sarà mai letta per quei pacchetti. Serve un numero **prima** di 20.

**Secondo errore: la maschera al posto della wildcard.** `255.255.255.240` è la subnet mask di una `/28`; la wildcard giusta è `0.0.0.15` ([55.3 in L55](L55_acl_standard.md#l55_3)). La trappola è che IOS **accetta** la riga senza protestare. Con quella wildcard il router guarda solo gli ultimi quattro bit dell'indirizzo: corrisponde chiunque abbia l'ultimo ottetto multiplo di 16, e **non** corrisponde il tablet `.196`.

**Terzo errore: il comando inventato.** `show access-lists ACL-ZONA-B` esiste. `show ip access-list test …` no: dopo `show ip access-lists` si scrive subito il numero o il nome dell'ACL, e una parola `test` non è prevista. Ha l'aria giusta, e basta.

La riga corretta, tradotta con la tabella delle sostituzioni, è questa:

```
R1-OFFICINA(config)# ip access-list extended MAGAZZINO-IN
R1-OFFICINA(config-ext-nacl)# 15 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 9100
R1-OFFICINA(config-ext-nacl)# end
R1-OFFICINA# show access-lists MAGAZZINO-IN
Extended IP access list MAGAZZINO-IN
    5 permit tcp host 192.168.10.201 host 192.168.10.170 (2036 matches)
    10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443 (8412 matches)
    15 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 9100 (36 matches)
    20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31 (127 matches)
    30 permit ip any any (51930 matches)
```

I 36 pacchetti sulla riga 15 sono la bolla di prova di Giorgio. E c'è un **quarto** problema, che nessuno può rimproverare al modello: la stessa ACL sta anche su `R2-OFFICINA` ([56.5 in L56](L56_acl_estese.md#l56_5)), pronta per il giorno in cui R1 si ferma. Nel prompt non l'avevi scritto. Il modello non conosce la tua rete: **tu sì**. Aggiungi la riga anche lì.

<a id="t-l63-05"></a>
**Tabella 63.5 · T-L63-05** · il controllo in cinque domande

| Domanda | Con che cosa rispondi |
| --- | --- |
| 1. **Capisco** ogni riga? | se no, non si applica: chiedi una spiegazione o apri la guida |
| 2. I comandi **esistono** nella mia versione? | guida di riferimento Cisco, `?` in laboratorio |
| 3. Fa **quello che ho chiesto**, e solo quello? | prova a mano con due o tre pacchetti, come in L56 |
| 4. Che cosa **non sapeva** il modello? | il secondo router, gli orari, le dipendenze |
| 5. L'ho **provato**, e so tornare indietro? | laboratorio, finestra di manutenzione, copia della configurazione |

Se la risposta è quasi buona, non ricominciare: **raffina**. «La riga 40 non verrebbe mai raggiunta, perché la 20 scarta prima. Correggi la posizione e usa una wildcard.» Di solito la seconda versione migliora. Ma deve superare lo stesso controllo della prima.

Un'ultima responsabilità, che non si delega: chi applica il comando ne risponde. «Me l'ha detto l'AI» vale quanto «l'ho letto su un forum».

<a id="ct-l63-01"></a>
**Caso tuo · CT-L63-01** · il prompt per la palestra

*Caso inventato.* La Palestra Aurora ha uno switch che ogni notte, verso le 3, scrive nel log `%LINK-3-UPDOWN: Interface GigabitEthernet1/0/14, changed state to down`, e un minuto dopo `up`. Sulla porta c'è il sistema dei tornelli. Il responsabile ti ha mandato, in un'email, questo materiale: il log di una settimana (con nomi utente degli amministratori), la *running-config* completa, la foto dell'armadio con le etichette.

1. Che cosa mandi a un servizio di AI pubblico, e che cosa no?
2. Scrivi il prompt, con le quattro parti.
3. Quale verifica farai sulle cause che ti proporrà?

<details>
<summary>Soluzione</summary>

1. Mandi **due righe** di log (una *down* e una *up*), con l'orario e senza nomi, e la descrizione «dispositivo di controllo accessi». Non mandi la configurazione, i nomi utente, la foto, il nome della palestra.
2. Un esempio:

```
Agisci come un tecnico di reti che aiuta un collega a fare diagnosi.
Contesto: switch Cisco Catalyst con IOS XE. Una porta di accesso, a
cui e collegato un dispositivo di controllo accessi, va down ogni
notte verso le 03:00 e torna up dopo circa un minuto:
  03:00:07: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/14, changed
  state to down
  03:01:12: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/14, changed
  state to up
Elenca le cause possibili, dalla piu probabile, tenendo conto della
regolarita dell'orario.
Formato: tabella con causa, indizio a favore, controllo da fare.
Non proporre modifiche. Se ti serve altro, chiedilo.
```

3. Ogni causa va confrontata con un fatto: `show interfaces GigabitEthernet1/0/14` per i contatori e gli errori, il log del dispositivo, la domanda al fornitore dei tornelli («si riavvia da solo la notte?»). La regolarità dell'orario fa pensare a un **riavvio programmato**, più che a un cavo difettoso; ma finché non lo confermi è un'ipotesi.

Una buona risposta manda poco, dice il fatto più utile (l'ora fissa) e chiede un formato che contenga già i controlli.

</details>

---

<a id="l63_8"></a>
## 63.8 Laboratorio: prima si prova, poi si applica

<a id="a-l63-01"></a>
**Attività · A-L63-01** · la bozza dell'assistente in Packet Tracer

Metti alla prova le due righe, quella sbagliata e quella giusta. File proposto: `L63_bozza_acl.pkt`. Packet Tracer non offre un servizio sulla porta 9100: useremo un server web e la porta **80** come controfigura della stampante.

1. Metti un router **ISR4331** (`R1`), due switch **2960**, un PC (`TABLET`) e un **Server-PT** (`STAMPANTE`). Collega `R1` G0/0/0 allo switch del magazzino con `TABLET`, e G0/0/1 allo switch dell'ufficio con `STAMPANTE`.
2. Indirizzi: `R1` G0/0/0 `192.168.10.193 255.255.255.240`, G0/0/1 `192.168.10.161 255.255.255.224`, `no shutdown` su entrambe. `TABLET` `192.168.10.196/28`, gateway `.193`. `STAMPANTE` `192.168.10.171/27`, gateway `.161`; nella scheda *Services* controlla che **HTTP** sia acceso.
3. Da `TABLET`, scheda *Desktop*, *Web Browser*: apri `http://192.168.10.171`. Funziona.
4. Su `R1` crea l'ACL di partenza e applicala (senza la riga 5, perché qui l'etichettatrice non c'è):
   `ip access-list extended MAGAZZINO-IN`, poi `10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443`, `20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31`, `30 permit ip any any`; infine `interface GigabitEthernet0/0/0` e `ip access-group MAGAZZINO-IN in`. Riprova la pagina.
5. Aggiungi la bozza sbagliata: `40 permit tcp 192.168.10.192 255.255.255.240 host 192.168.10.171 eq 80`. Riprova, poi `show access-lists`. Come ha scritto la riga 40 il router?
6. Togli la riga (`no 40`) e aggiungi `15 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 80`. Riprova e rileggi i contatori.

<details>
<summary>Che cosa aspettarsi</summary>

- Al punto 4 la pagina non si apre più, e il contatore della riga **20** sale.
- Al punto 5 la pagina **continua a non aprirsi**, senza nessun errore da IOS. Un router vero di solito azzera i bit che la wildcard ignora, e la riga 40 compare come `permit tcp 0.0.0.0 255.255.255.240 host 192.168.10.171 eq www`; Packet Tracer potrebbe mostrarti l'indirizzo come l'hai scritto. In tutti e due i casi l'indizio è lo stesso: `255.255.255.240` al posto della wildcard.
- Al punto 6 la pagina si apre, e il contatore che sale è quello della riga **15**. Il ping verso `.171` continua a fallire: hai aperto **solo** la porta richiesta.

</details>

<a id="a-l63-02"></a>
**Attività · A-L63-02** · variante senza istruzioni

Scrivi un prompt per ottenere la bozza di un'ACL che permetta al **PC di Marta**, e a nessun altro dell'ufficio, di aprire una sessione SSH verso un nuovo apparato del magazzino. Anonimizza, scegli il formato, poi: se hai un assistente approvato, manda il prompt; se non l'hai, scrivi tu la risposta con **un errore nascosto** e passala a un compagno, oppure rileggila tu domani. Verifica la bozza con le cinque domande di T-L63-05 e in Packet Tracer.

<details>
<summary>Che cosa aspettarsi</summary>

Il prompt deve dire: origine (un solo host), destinazione (un solo host), porta TCP 22, interfaccia e verso, righe già presenti. Se non hai detto **dov'è applicata** l'ACL, la risposta dovrà supporlo: è la lacuna più comune.

C'è poi il **ritorno**. Se il nuovo apparato sta nella rete del magazzino, le sue risposte entrano nel router dal lato dove è applicata `MAGAZZINO-IN`, e la riga 20 le scarta: la sessione SSH non si apre, anche se l'ACL per l'andata è giusta. Serve un'eccezione in `MAGAZZINO-IN`, prima della 20, per esempio `17 permit tcp host <apparato> eq 22 host <PC di Marta> established` ([56.7 in L56](L56_acl_estese.md#l56_7)). Qui `eq 22` sta dopo l'origine, perché è la risposta del server SSH. Nel prompt, quindi, metti anche `MAGAZZINO-IN`, con interfaccia e verso; in officina la riga va aggiunta anche su `R2-OFFICINA`.

Gli errori che si nascondono meglio: origine e destinazione scambiate; nella riga dell'andata, `eq 22` messo accanto all'origine invece che alla destinazione; la riga aggiunta dopo un `deny` più ampio; `permit ip` al posto di `permit tcp`; il `deny` implicito finale dimenticato, che blocca tutto il resto dell'ufficio.

Un'altra osservazione da non perdere: il PC di Marta prende l'indirizzo dal DHCP. Un'ACL che lo cita con `host` funziona solo finché l'indirizzo resta quello. È una domanda che l'assistente **potrebbe** farti, e che tu **devi** farti.

</details>

---

<a id="l63_9"></a>
## 63.9 Spiegalo con parole tue

<a id="e-l63-01"></a>
**Spiegalo con parole tue · E-L63-01** · *risposta aperta*

Rispondi a Marta in 5–7 righe: «Perché non posso incollare tutta la configurazione e fare quello che mi dice?». Usa le parole segreto, anonimizzare e verifica.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che nella configurazione ci sono **segreti**, e che una volta usciti vanno cambiati;
- spiega che si manda **solo il pezzo che serve**, **anonimizzato**;
- spiega che la risposta è plausibile ma può essere falsa, e che il modello **non vede** la nostra rete;
- conclude con la **verifica** prima di applicare, e con chi è responsabile.

**Esempio:** «Nella configurazione ci sono le chiavi di casa: password, chiave del server, indirizzo da cui si entra. Se le incollo in un servizio esterno, non sono più un segreto e dobbiamo cambiarle tutte. Quindi mando solo le quattro righe che servono, anonimizzate: nomi e indirizzi finti, ma con la stessa struttura. La risposta poi è una bozza scritta da qualcuno che non ha mai visto l'officina e che, quando non sa, inventa con aria sicura. Perciò la verifica la faccio io: leggo ogni riga, la provo sul simulatore e solo dopo tocco il router.»

</details>

---

<a id="l63_r2"></a>
## Riepilogo

- Un modello di **AI generativa** produce il testo più plausibile. Può **allucinare**, non vede la tua rete, ha una data limite di conoscenza, può rispondere in modo diverso ogni volta.
- Un buon prompt ha **istruzioni** (con i limiti), **contesto** (poco e giusto), **persona**, **formato dell'output**.
- La **classificazione dei dati** viene prima dell'invio. I **segreti** (password, hash, chiavi, community) non escono **mai**; i dati interni escono solo anonimizzati o verso servizi approvati.
- Per **anonimizzare**: sostituzioni coerenti, struttura delle reti conservata, tabella delle sostituzioni tenuta in azienda, rilettura finale a occhio.
- Un segreto uscito si considera perso: si **cambia** e si avvisa.
- La risposta è una **bozza**. Cinque domande: la capisco? Esiste? Fa solo quello che ho chiesto? Che cosa non sapeva? L'ho provata e so tornare indietro? IOS controlla la sintassi, non l'intenzione: chi applica il comando ne risponde.

Nella prossima lezione l'AI non si limita a rispondere: osserva, decide e **agisce**. Le domande di oggi diventeranno molto più importanti.

---

<a id="l63_v"></a>
## 63.10 Verifica della lezione

<a id="v-l63-01"></a>
### V-L63-01 · scelta singola

Vuoi capire perché una porta è in err-disabled. Quale prompt invii a un servizio di AI pubblico?

- **A.** «La porta non va, aiuto.»
- **B.** «Agisci come un tecnico Cisco. Ecco la running-config completa di SW1-UFFICIO: dimmi che cosa non va.»
- **C.** «Agisci come il massimo esperto mondiale di reti e non sbagliare: perché una porta si spegne?»
- **D.** «Agisci come un tecnico Cisco. Uno switch Catalyst mostra `psecure-violation` su una porta di accesso. Elenca le cause in una tabella con il comando show per verificarle.»

<a id="v-l63-02"></a>
### V-L63-02 · scelta singola

Quale parte del prompt manca qui? «Agisci come un amministratore di reti. Su uno switch Catalyst con IOS XE 17 la porta Gi1/0/3 collega un telefono. Rispondi con un elenco numerato.»

- **A.** Le istruzioni
- **B.** Il contesto
- **C.** La persona
- **D.** Il formato dell'output

<a id="v-l63-03"></a>
### V-L63-03 · abbinamento

Abbina ogni dato alla classe di T-L63-02.

| Dato | Classe |
| --- | --- |
| 1. La chiave condivisa RADIUS | a. Pubblico |
| 2. Il piano delle VLAN dell'officina | b. Interno |
| 3. La sintassi di `ip nat inside source` | c. Riservato |
| 4. Un log con i nomi dei dipendenti che si collegano | d. Segreto |

<a id="v-l63-04"></a>
### V-L63-04 · riordino

Metti in ordine i passi.

- **A.** Applicare la modifica in una finestra concordata, con una copia della configurazione.
- **B.** Scegliere il pezzo di configurazione che serve davvero.
- **C.** Leggere la risposta riga per riga e provarla in laboratorio.
- **D.** Togliere i segreti e sostituire nomi e indirizzi.
- **E.** Inviare il prompt con istruzioni, contesto, persona e formato.

<a id="v-l63-05"></a>
### V-L63-05 · trova l'errore

L'assistente propone, per permettere al magazzino (`192.168.10.192/28`) di usare SSH verso `192.168.10.176`:

```
ip access-list extended MAGAZZINO-IN
 25 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.176 eq 22
```

Le righe 5, 10, 20 e 30 sono quelle che conosci. Funzionerà? Perché?

<a id="v-l63-06"></a>
### V-L63-06 · scenario

Ti accorgi che ieri un collega ha incollato in un servizio pubblico una configurazione con la chiave TACACS+ in tipo 7. Ha già cancellato la conversazione. Che cosa fate?

<a id="v-l63-07"></a>
### V-L63-07 · scelta singola

Vuoi anonimizzare `10.20.30.64/26` conservando la struttura. Quale sostituto va bene?

- **A.** `172.16.9.0/24`
- **B.** `172.16.9.32/26`
- **C.** `172.16.9.64/26`
- **D.** `172.16.9.64/27`

<a id="v-l63-08"></a>
### V-L63-08 · ripasso L46 · scelta singola

Quale di questi messaggi syslog è il più grave?

- **A.** `%SYS-5-CONFIG_I`
- **B.** `%LINK-3-UPDOWN`
- **C.** `%PM-4-ERR_DISABLE`
- **D.** `%SEC-6-IPACCESSLOGP`

<a id="v-l63-09"></a>
### V-L63-09 · ripasso L61 · scelta singola

Un assistente di AI che interroga un controller di rete per avere i dati degli apparati, quale interfaccia usa?

- **A.** La *southbound* del controller
- **B.** Il piano dati degli switch
- **C.** La porta console di ogni apparato
- **D.** La *northbound* del controller, di solito un'API REST

<a id="v-l63-10"></a>
### V-L63-10 · ripasso L62 · scelta singola

Chiedi a un assistente la bozza di un playbook che **legge** la versione di IOS da tre switch. Quale modulo ti aspetti di trovare?

- **A.** `cisco.ios.ios_config`
- **B.** `cisco.ios.ios_command`
- **C.** `cisco.ios.ios_read`
- **D.** `ansible-inventory`

---

<a id="l63_s"></a>
## 63.11 Soluzioni ragionate

<a id="s-v-l63-01"></a>
### Soluzione V-L63-01

**Risposta corretta: D.**

- **A.** Nessun contesto, nessuna istruzione: la risposta sarà generica.
- **B.** Manda fuori una configurazione intera, segreti compresi. Da scartare subito.
- **C.** La persona esagerata e il «non sbagliare» non aggiungono informazioni, e il contesto manca.
- **D.** Corretta: persona, contesto essenziale, istruzione e formato; nessun dato interno.

Rileggi [63.6](#l63_6).

<a id="s-v-l63-02"></a>
### Soluzione V-L63-02

**Risposta corretta: A.**

- **A.** Corretta: non c'è scritto **che cosa fare**. Elencare che cosa?
- **B.** C'è: switch, versione, telefono sulla porta.
- **C.** C'è: «amministratore di reti».
- **D.** C'è: «un elenco numerato».

Rileggi [63.3](#l63_3).

<a id="s-v-l63-03"></a>
### Soluzione V-L63-03

**1–d, 2–b, 3–a, 4–c.**

La chiave RADIUS è un segreto. Il piano delle VLAN è interno: si può usare solo anonimizzato, o in un servizio approvato. La sintassi è pubblica. Il log con i nomi contiene dati di persone: riservato. Rileggi [63.4](#l63_4).

<a id="s-v-l63-04"></a>
### Soluzione V-L63-04

**Ordine corretto: B, D, E, C, A.**

Scegliere prima il pezzo utile (B) riduce il lavoro di pulizia (D). Solo il testo pulito si invia (E). La risposta si verifica (C) **prima** di toccare la rete (A). Rileggi [63.7](#l63_7).

<a id="s-v-l63-05"></a>
### Soluzione V-L63-05

**Non funzionerà.** La riga 25 viene dopo la `20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31`. L'indirizzo `.176` è nella `/27` dell'ufficio (da `.160` a `.191`), quindi il pacchetto corrisponde alla 20 e viene scartato. Indirizzi, wildcard e porta sono giusti: è sbagliato solo il **numero**. Serve un numero **più basso di 20** e ancora libero, per esempio 17 (il 15 è già della stampante). Rileggi [63.7](#l63_7).

<a id="s-v-l63-06"></a>
### Soluzione V-L63-06

La chiave va considerata **persa**: il tipo 7 si decodifica subito e cancellare la conversazione non dimostra che nessuno l'abbia copiata. Quindi: avvisare il responsabile, **cambiare la chiave** sul server e su tutti gli apparati (tenendo aperta una sessione e pronto l'utente locale di emergenza, [54.7 in L54](L54_aaa.md#l54_7)), controllare nella configurazione incollata quali **altri** segreti c'erano e cambiare anche quelli, guardare i registri degli accessi. Infine si scrive una regola, perché non succeda di nuovo. Rileggi [63.4](#l63_4).

<a id="s-v-l63-07"></a>
### Soluzione V-L63-07

**Risposta corretta: C.**

- **A.** Cambia la dimensione della rete.
- **B.** `.32` non è l'inizio di una `/26`: le `/26` cominciano a 0, 64, 128, 192.
- **C.** Corretta: stesso prefisso, stesso ultimo ottetto, stessi confini (da `.64` a `.127`).
- **D.** Il prefisso è diverso: metà degli host resterebbe fuori.

Rileggi [63.5](#l63_5) e [15.6 in L15](L15_subnetting_1.md#l15_6).

<a id="s-v-l63-08"></a>
### Soluzione V-L63-08

**Risposta corretta: B.**

- **A.** Livello 5, *notification*.
- **B.** Corretta: livello 3, *error*, il numero più basso dei quattro.
- **C.** Livello 4, *warning*.
- **D.** Livello 6, *informational*.

Rileggi [46.3 in L46](L46_syslog_ntp.md#l46_3).

<a id="s-v-l63-09"></a>
### Soluzione V-L63-09

**Risposta corretta: D.**

- **A.** La southbound va dal controller **verso gli apparati**.
- **B.** Il piano dati inoltra il traffico, non offre servizi ai programmi.
- **C.** La console serve a una persona davanti all'apparato.
- **D.** Corretta: le applicazioni parlano con il controller dalla sua interfaccia verso nord.

Rileggi [61.4 in L61](L61_gestione_rete.md#l61_4).

<a id="s-v-l63-10"></a>
### Soluzione V-L63-10

**Risposta corretta: B.**

- **A.** Serve a **cambiare** la configurazione.
- **B.** Corretta: manda comandi `show` e raccoglie l'output.
- **C.** Nome plausibile ma inventato: è proprio il tipo di errore da cercare in una bozza.
- **D.** È un comando di Ansible per guardare l'inventario, non un modulo.

Rileggi [62.7 in L62](L62_ansible.md#l62_7).

---

<a id="l63_k"></a>
## 63.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L63-01 | Che cos'è un'allucinazione? | Un contenuto falso prodotto dall'AI con lo stesso tono di uno vero |
| K-L63-02 | Le quattro parti di un prompt? | Istruzioni, contesto, persona, formato dell'output |
| K-L63-03 | Che cosa fa la persona, e che cosa non fa? | Orienta tono e livello; non aggiunge conoscenze |
| K-L63-04 | Che cos'è la classificazione dei dati? | Dare a ogni informazione una classe e una regola su dove può andare |
| K-L63-05 | Quali dati non escono mai? | Password, hash, chiavi, community, token |
| K-L63-06 | Come si anonimizzano gli indirizzi? | In modo coerente, conservando prefissi e confini; la tabella resta in azienda |
| K-L63-07 | Un segreto è uscito: che cosa fai? | Lo consideri perso: lo cambi e avvisi il responsabile |
| K-L63-08 | Le cinque domande sulla risposta? | La capisco? Esiste? Fa solo quello? Che cosa non sapeva? Provata e reversibile? |
| K-L63-09 | IOS accetta la riga: è giusta? | Non è detto: IOS controlla la sintassi, non l'intenzione |
| K-L63-10 | I quattro componenti nominati dall'obiettivo 5.2, e quale prompt scarti per primo? | Classificazione dei dati, formato dell'output, persona, istruzioni. Si scarta quello con segreti o dati interni in chiaro |

---

<a id="l63_f"></a>
## Fonti della lezione

- Cisco, programma ufficiale dell'esame 200-301 v2.0, obiettivo 5.2: i quattro elementi da considerare sono *data classification*, *output format*, *persona* e *instructions*. Il contesto come parte separata è una scelta didattica di questa lezione.
- NIST, *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*, AI 600-1, luglio 2024 (contenuti inventati, che il documento chiama *confabulation*; riservatezza dei dati).
- Cisco, *Security Command Reference* e *Security and VPN Configuration Guide* per IOS XE 17.x (numeri di riga, wildcard, `show access-lists`).
- Cisco Networking Academy, attività Packet Tracer 5.4.13 *Configure Extended IPv4 ACLs - Scenario 2* (corso ENSA v7), copia universitaria in https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/ (inserire una riga con il suo numero).
- Anthropic, documentazione, *Glossary*, voce *Tokens*: https://platform.claude.com/docs/en/about-claude/glossary (un token può essere una parola, una parte di parola o un carattere).
- Le classi di dati della Tabella 63.2 sono un modello comune, non una norma: i nomi e le regole li decide ogni azienda.

La Palestra Aurora è inventata. La risposta «dell'assistente» in 63.7 è costruita per la lezione e non viene da un prodotto reale. Contatori e orari sono d'esempio; le password e le chiavi sono tagliate apposta.

---

[← Lezione 62 · Dati strutturati e Ansible](L62_ansible.md) · [Indice](../README.md#indice) · [Lezione 64 · AI agentica e assistenti di rete →](L64_ai_agentica.md)
