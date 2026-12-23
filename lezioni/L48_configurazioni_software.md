<a id="L48"></a>
# Lezione 48 · Gestire configurazioni e software

*Parte VI · Servizi che fanno funzionare tutto*

| | |
| --- | --- |
| **Durata** | Circa due ore. La pausa naturale è dopo il paragrafo 48.5. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio 48.8. |
| **Prima di questa lezione** | [L24 Primo incontro con Cisco IOS](L24_ios.md) (running-config e startup-config), [L25 Configurazione di base e SSH](L25_configurazione_base_ssh.md) e [L22 TCP e UDP](L22_tcp_udp.md) (porte). Nella storia tornano i due router di [L42](L42_hsrp_vrrp.md) e il server di gestione di [L46](L46_syslog_ntp.md). |
| **Esame CCNA v2.0** | 4.2: gestire i file di configurazione e di software degli apparati con trasferimenti sicuri, **SFTP** e **SCP**. |

**Alla fine di questa lezione saprai:**

1. dire che cosa va conservato **fuori** da un apparato, e perché;
2. scegliere fra **TFTP**, **FTP**, **SFTP** e **SCP**, con porte e protezioni;
3. salvare e ripristinare una configurazione con **SCP** e **SFTP**, sapendo quando `copy` **unisce** e quando **sostituisce**;
4. tenere una storia delle configurazioni con **`archive`**, confrontarle e tornare indietro con **`configure replace`**;
5. aggiornare l'immagine di un router: spazio, copia, **verifica MD5**, `boot system`, riavvio, controlli;
6. preparare una **finestra di manutenzione** con un piano per tornare indietro.

---

<a id="L48_1"></a>
## 48.1 Il caso di oggi: l'aggiornamento del sabato

È un giovedì di metà luglio. Il tecnico ti dice che sabato pomeriggio si aggiorna il software dei router, `R1-OFFICINA` e `R2-OFFICINA`: la versione che usano ha delle vulnerabilità note, corrette in quella nuova. Prima di farti toccare un tasto, però, ti racconta un sabato andato male a un suo collega.

*Caso indipendente, con nomi inventati.* Il **Caseificio Lodi** ha un solo router, `RT-CASEIFICIO`. Un sabato, a caseificio chiuso, il collega fa così:

1. scarica sul portatile la nuova immagine di IOS XE; verso la fine la connessione si interrompe, ma il file nella cartella c'è, e lui non se ne accorge;
2. la flash del router è quasi piena: per fare posto **cancella l'immagine in uso**;
3. copia il file con TFTP. Il router risponde `[OK]`;
4. scrive `boot system` con il nome del file nuovo, salva e dà `reload`.

Il router non si riaccende più come prima. Sulla console c'è solo questo:

```
rommon 1 >
```

Alle cinque di lunedì arrivano i camion del latte, e l'ufficio non può stampare le bolle. Il collega corre con un router di scorta, uguale all'altro. Ma è **vuoto**, e nessuno ha una copia della configurazione: gli indirizzi, il NAT, le route erano scritti solo dentro il router guasto. La rete torna in piedi alle quattro del pomeriggio, ricostruita a memoria.

> «Non ha sbagliato un comando», dice il tecnico. «Ha sbagliato l'ordine delle cose, e ha saltato due controlli da un minuto. Trovali prima di sabato.»

<a id="L48_P"></a>
### Prova a indovinare

<a id="P-L48-01"></a>
**Prova a indovinare · P-L48-01** · *previsione*

Quale controllo, fatto **prima** del riavvio, avrebbe rivelato che il file copiato era rovinato?

- **A.** Guardare la configurazione con `show running-config`.
- **B.** Un ping dal router al portatile.
- **C.** Calcolare l'impronta (hash) del file sul router e confrontarla con quella pubblicata da Cisco.
- **D.** Nessuno: la copia aveva risposto `[OK]`.

<a id="P-L48-02"></a>
**Prova a indovinare · P-L48-02** · *previsione*

Un router ha nella running-config una riga sbagliata, aggiunta oggi. Copi **sopra la running-config** il file salvato ieri, che quella riga non ce l'ha. Che cosa succede alla riga sbagliata?

- **A.** Sparisce: il file di ieri prende il posto della configurazione.
- **B.** Resta: il file di ieri si aggiunge a ciò che c'è.
- **C.** Il router rifiuta la copia perché le due configurazioni sono diverse.
- **D.** Sparisce, ma solo dopo un minuto.

La seconda risposta arriva nel paragrafo 48.2, la prima nel 48.6.

<a id="L48_R"></a>
### Cosa ti serve già sapere

<a id="R-L48-01"></a>
**Controllo lampo · R-L48-01**

Dove stanno la running-config, la startup-config e l'immagine di IOS? Quali sopravvivono a un'interruzione di corrente?

<details>
<summary>Riscontro</summary>

La **running-config** sta nella **RAM** e si perde senza corrente. La **startup-config** sta nella **NVRAM** e l'**immagine** nella **flash**: restano tutte e due. Rileggi [24.6 in L24](L24_ios.md#L24_6) e [24.2 in L24](L24_ios.md#L24_2).

</details>

<a id="R-L48-02"></a>
**Controllo lampo · R-L48-02**

Quale porta usa SSH, e con quale protocollo di trasporto? E TFTP?

<details>
<summary>Riscontro</summary>

**SSH:** TCP **22**. **TFTP:** UDP **69**. Rileggi [22.5 in L22](L22_tcp_udp.md#L22_5).

</details>

<a id="R-L48-03"></a>
**Controllo lampo · R-L48-03**

Che cosa protegge SSH che Telnet lascia scoperto?

<details>
<summary>Riscontro</summary>

SSH **cifra** tutta la sessione, password compresa; Telnet manda tutto in chiaro. Rileggi [25.6 in L25](L25_configurazione_base_ssh.md#L25_6).

</details>

---

<a id="L48_2"></a>
## 48.2 Che cosa conservare, e come si comporta `copy`

Un router è fatto di tre cose: l'**hardware**, che si ricompra; l'**immagine** del software, che si riscarica; la **configurazione**, che esiste solo lì dentro. La terza è la più piccola (pochi kilobyte) e l'unica insostituibile.

`copy running-config startup-config` la salva, ma **dentro lo stesso router**. Ti protegge da un'interruzione di corrente, non da un router bruciato, rubato o cancellato per sbaglio. Un backup vero sta **su un'altra macchina**. In officina sarà `SRV-GESTIONE`, `192.168.10.234`, che raccoglie già i messaggi syslog (L46).

**La forma di `copy`.** Si legge da sinistra a destra: `copy` **da** **a**.

```
copy <sorgente> <destinazione>
```

Sorgente e destinazione possono essere una configurazione (`running-config`, `startup-config`), un file della flash (`flash:nome`) o un server (`tftp:`, `ftp:`, `scp:`, `sftp:`).

La destinazione decide anche **come** si scrive, e qui sta il tranello.

<a id="T-L48-01"></a>
**Tabella 48.1 · T-L48-01** · sostituire o unire

| Comando | Che cosa fa alla destinazione |
| --- | --- |
| `copy running-config startup-config` | **sostituisce** la startup-config |
| `copy running-config scp:` | crea (o sostituisce) il file sul server |
| `copy scp: startup-config` | **sostituisce** la startup-config; ha effetto dal prossimo riavvio |
| `copy scp: running-config` | **unisce** il file alla running-config, subito |
| `copy startup-config running-config` | **unisce** la startup-config alla running-config, subito |
| `configure replace flash:nome` | **sostituisce** la running-config, subito (48.5) |

Copiare verso la running-config equivale a **digitare** il file riga per riga in configurazione globale. Ne seguono tre comportamenti:

- un comando con **un solo valore** (`hostname`, l'indirizzo IP di un'interfaccia) viene sovrascritto da quello del file;
- un comando che si può **ripetere** (una route, un server NTP) si aggiunge a quelli che ci sono;
- una riga presente sul router e **assente** dal file **resta**: il file non contiene nessun `no` per toglierla.

Ecco la risposta a **P-L48-02**: è la **B**. La riga sbagliata resta, perché il file di ieri si unisce alla configurazione di oggi. La **A** descrive ciò che fa `configure replace`, non `copy`. Il router non confronta niente e non rifiuta niente (**C**), e non c'è nessun ritardo (**D**).

> **Errore tipico · «Ho ripristinato, ma le interfacce sono spente».** Le interfacce di un router nuovo sono in `shutdown`. La configurazione salvata dal router vecchio non contiene `no shutdown`, perché IOS scrive lo stato spento e non quello acceso. Se la copi sulla **running-config** del router nuovo, gli indirizzi arrivano ma le interfacce restano spente. Rimedio: dopo il ripristino controlla `show ip interface brief` e dai `no shutdown` dove serve.

<a id="F-L48-01"></a>
**Figura 48.1**

![Copiando un file sulla running-config le righe si aggiungono o aggiornano quelle esistenti, ma una riga in più sul router resta. Con configure replace la running-config diventa uguale al file e la riga in più sparisce.](../figure/L48/F-L48-01.svg)

Verso la running-config `copy` unisce; `configure replace` sostituisce.

<a id="Q-L48-01"></a>
**Ferma e prova · Q-L48-01** · *scelta singola*

La running-config ha `ntp server 203.0.113.123`. Con `copy` ci copi sopra un file che contiene `hostname R1-OFFICINA` e `ntp server 192.0.2.123`. Quali server NTP restano configurati?

- **A.** Solo `203.0.113.123`
- **B.** Solo `192.0.2.123`
- **C.** Nessuno
- **D.** Tutti e due

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il file viene eseguito riga per riga: anche il suo server si aggiunge.
- **B.** Sarebbe vero se il file sostituisse la configurazione, o se NTP ammettesse un solo server.
- **C.** Nessuna riga contiene un `no`.
- **D.** Corretta: `ntp server` si può ripetere, quindi il secondo si aggiunge al primo.

</details>

---

<a id="L48_3"></a>
## 48.3 Quattro modi di trasferire un file

Una configurazione è un documento delicato. Contiene indirizzi, utenti, hash delle password, community e chiavi: chi la legge ha la mappa della rete. Conta quindi **come** viaggia.

<a id="T-L48-02"></a>
**Tabella 48.2 · T-L48-02** · TFTP, FTP, SFTP e SCP

| Protocollo | Trasporto e porta | Chiede chi sei? | Cifra? | Da ricordare |
| --- | --- | --- | --- | --- |
| **TFTP** (*Trivial File Transfer Protocol*) | UDP **69** | no | no | il più semplice; niente elenco dei file |
| **FTP** (*File Transfer Protocol*) | TCP **21** (comandi) e **20** (dati, in modo attivo) | sì, utente e password | no, nemmeno la password | affidabile, ma in chiaro |
| **SFTP** (*SSH File Transfer Protocol*) | TCP **22** | sì | **sì** | copia, elenca, rinomina e cancella file, dentro una sessione SSH |
| **SCP** (*Secure Copy Protocol*) | TCP **22** | sì | **sì** | copia file e basta, dentro una sessione SSH |

SFTP e SCP non hanno una sicurezza propria: usano **SSH**, quello che hai configurato in L25. Per questo condividono la porta 22, cifrano tutto e chiedono un utente.

TFTP merita una parola in più, perché lo troverai ancora spesso nei laboratori. Non ha utenti né cifratura: chiunque raggiunga il server può leggere i file, se ne conosce il nome, e chi cattura il traffico ricostruisce il file intero. Usa UDP, ma non è del tutto indifeso dalle perdite: conferma lui stesso ogni blocco e ritrasmette quelli persi. Va bene su un cavo in laboratorio, non per la configurazione di una rete vera.

> **Errore tipico · SFTP e FTPS.** **SFTP** non è «FTP con la sicurezza sopra»: è un altro protocollo, che vive dentro SSH, sulla porta 22. FTP protetto con TLS si chiama **FTPS** ed è una cosa diversa. Le due sigle si somigliano, i protocolli no.

> **All'esame.** L'obiettivo 4.2 nomina SFTP e SCP. Ti servono tre riflessi: SFTP e SCP = SSH = **TCP 22**, cifrati e autenticati; TFTP = **UDP 69**, niente utenti e niente cifratura; FTP = **TCP 20 e 21**, con la password in chiaro.

<a id="Q-L48-02"></a>
**Ferma e prova · Q-L48-02** · *scelta singola*

Fra il router e il server c'è un firewall. Vuoi salvare le configurazioni con SCP e, in altri giorni, con SFTP. Quali porte deve lasciar passare verso il server?

- **A.** TCP 22
- **B.** TCP 22 e TCP 21
- **C.** UDP 69 e TCP 22
- **D.** TCP 20 e TCP 21

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: tutti e due viaggiano dentro SSH.
- **B.** La 21 è di FTP, che con SFTP ha in comune solo una parte del nome.
- **C.** La UDP 69 è di TFTP.
- **D.** Sono le porte di FTP.

</details>

---

<a id="L48_4"></a>
## 48.4 Il backup su un server, e il ritorno

Il tecnico ha preparato su `SRV-GESTIONE` un servizio SSH e un utente, `backup`, che può leggere e scrivere solo nella sua cartella. Venerdì pomeriggio ti siedi alla tastiera di `R1-OFFICINA`.

```
R1-OFFICINA# copy running-config scp:
Address or name of remote host []? 192.168.10.234
Destination username [allievo]? backup
Destination filename [r1-officina-confg]? r1-officina-2027-07-16.cfg
Writing r1-officina-2027-07-16.cfg
Password:
!
7412 bytes copied in 4.812 secs (1540 bytes/sec)
```

Le domande sono sempre le stesse: **dove**, **con quale utente**, **con quale nome**. Fra parentesi quadre c'è la risposta proposta: per l'utente, quello con cui sei entrato nel router. Qui il router fa da **client** SCP, `SRV-GESTIONE` da server. L'ordine e il testo esatti delle righe cambiano fra le versioni.

Con SFTP nella copia cambia una parola sola. La guida Cisco del client SFTP, scritta per switch Catalyst con IOS XE, chiede però di indicare prima l'interfaccia da cui parte la sessione SSH. Scrivila anche sui router: è una buona abitudine, perché così sai sempre da quale indirizzo parte la copia. In officina è quella di gestione:

```
R1-OFFICINA# configure terminal
R1-OFFICINA(config)# ip ssh source-interface GigabitEthernet0/0/1.99
R1-OFFICINA(config)# end
R1-OFFICINA# copy running-config sftp:
```

La riga vale per tutte le sessioni SSH aperte dal router, quindi anche per SCP.

Non tutte le versioni hanno il client SFTP: se `sftp:` non compare fra le scelte di `copy running-config ?`, usa SCP.

Si può anche scrivere tutto in una riga, con un **URL**:

```
R1-OFFICINA# copy running-config scp://backup@192.168.10.234/r1-officina-2027-07-16.cfg
```

> **Errore tipico · La password nell'URL.** IOS accetta anche `scp://utente:password@server/file`. Non farlo: la password resta nella storia dei comandi e, se la riga finisce nella configurazione, anche lì. Lascia che il router la chieda.

**Un backup non guardato non è un backup.** Sul server apri il file: deve contenere `hostname R1-OFFICINA`, le tue interfacce, e finire con `end`.

<a id="F-L48-02"></a>
**Figura 48.2**

![La configurazione passa dalla RAM alla NVRAM con copy running-config startup-config, e dal router al server con SCP dentro una sessione SSH cifrata. Se il router si guasta, la copia sul server resta e si può riportare su un router nuovo.](../figure/L48/F-L48-02.svg)

Il flusso del backup: dalla RAM alla NVRAM per resistere a un riavvio, dal router al server per resistere alla perdita del router.

**Il ripristino.** Ci sono due situazioni.

- **Router nuovo e vuoto.** Gli dai a mano il minimo per raggiungere il server: un indirizzo, `no shutdown`, eventualmente una route. Poi copi il file nella startup-config e riavvii. Alla domanda sul salvataggio rispondi **`no`**, altrimenti la configurazione minima prende il posto di quella appena arrivata.

```
Router# copy scp://backup@192.168.10.234/r1-officina-2027-07-16.cfg startup-config
…
Router# reload
System configuration has been modified. Save? [yes/no]: no
Proceed with reload? [confirm]
```

- **Router in funzione, da riportare com'era.** Copi il file nella flash e usi `configure replace` (48.5).

In tutti e due i casi, alla fine controlli le interfacce. E ci sono due cose che il file **non** contiene: le **chiavi RSA** di SSH, che si rigenerano con `crypto key generate rsa` (L25), e gli **utenti SNMPv3 con autenticazione**, come `pannello`, che di norma non vi compaiono (L47). Annotale accanto al backup.

> **Sotto il cofano · Nell'altro verso: il router come server SCP.** Può essere comodo che sia il tuo computer a portare un file al router. Il router deve allora fare da server: `ip scp server enable`. Gli servono SSH già attivo e un utente con livello 15, autorizzato ad aprire la sessione. Nella forma descritta dalle guide Cisco:
>
> ```
> Router(config)# username copia privilege 15 secret Esempio-Solo-Lab-10
> Router(config)# aaa new-model
> Router(config)# aaa authentication login default local
> Router(config)# aaa authorization exec default local
> Router(config)# ip scp server enable
> ```
>
> I comandi `aaa` cambiano il modo in cui **tutti** entrano nel router: li studierai in L54, e fino ad allora non darli su un apparato vero. Dal computer si scrive poi `scp file.bin copia@10.0.0.1:flash:file.bin`. Le versioni recenti di OpenSSH usano però il protocollo SFTP anche quando scrivi `scp`: se il router rifiuta, aggiungi l'opzione `-O`, che torna al vecchio SCP. In officina non serve: è il router che va a prendere i file.

<a id="Q-L48-03"></a>
**Ferma e prova · Q-L48-03** · *scelta singola*

Per quale operazione serve `ip scp server enable` sul router?

- **A.** `copy running-config scp:` dato sul router.
- **B.** Un comando `scp` dato sul portatile per mandare un file al router.
- **C.** `copy scp: flash:` dato sul router.
- **D.** L'accesso al router con SSH.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Qui il router è client: basta che il server risponda.
- **B.** Corretta: la copia parte dal portatile, e il router deve rispondere come server SCP.
- **C.** Anche qui è il router a chiedere, quindi è client.
- **D.** L'accesso SSH funziona da L25 senza questo comando.

</details>

---

<a id="L48_5"></a>
## 48.5 `archive`: la storia delle configurazioni

Un solo backup ti dice com'era il router l'ultima volta. Spesso serve di più: *che cosa è cambiato da martedì?* La funzione **archive** tiene una serie di copie numerate.

```
R1-OFFICINA# mkdir flash:archivio
Create directory filename [archivio]?
Created dir bootflash:/archivio
R1-OFFICINA# configure terminal
R1-OFFICINA(config)# archive
R1-OFFICINA(config-archive)# path flash:archivio/$h
R1-OFFICINA(config-archive)# maximum 10
R1-OFFICINA(config-archive)# write-memory
R1-OFFICINA(config-archive)# time-period 1440
R1-OFFICINA(config-archive)# end
```

- `path`: dove mettere le copie e con quale nome. `$h` diventa l'hostname; IOS aggiunge data, ora e numero. Su questi router `flash:` e `bootflash:` sono due nomi della stessa memoria, e negli output vedrai spesso il secondo.
- `maximum 10`: quante copie tenere; poi la più vecchia viene cancellata.
- `write-memory`: fa una copia ogni volta che salvi la configurazione.
- `time-period 1440`: ne fa una anche ogni 1440 **minuti**, cioè ogni giorno.

Puoi chiederne una subito con `archive config`. L'elenco si legge con `show archive`:

```
R1-OFFICINA# archive config
R1-OFFICINA# show archive
The maximum archive configurations allowed is 10.
There are currently 2 archive configurations saved.
The next archive file will be named flash:archivio/R1-OFFICINA-<timestamp>-2
 Archive #  Name
   1        flash:archivio/R1-OFFICINA-Jul-16-15-40-12.318-CEST-0
   2        flash:archivio/R1-OFFICINA-Jul-16-15-41-55.902-CEST-1 <- Most Recent
   3
…
```

**Il confronto.** `show archive config differences` confronta due configurazioni. Se gliene dai una sola, la confronta con la running-config. Una riga con **`+`** c'è nella **seconda** e non nella prima; una riga con **`-`** c'è nella **prima** e non nella seconda.

**Il ritorno.** `configure replace` rende la running-config **uguale** al file: aggiunge ciò che manca e toglie ciò che è di troppo, senza riavvio.

<a id="ES-L48-01"></a>
**Esempio svolto · ES-L48-01** · la prova che non se ne va

Venerdì, alle 15:50, fai una prova con HSRP su `R2-OFFICINA`: nella VLAN 30, quella dell'officina, gli dai priorità 120 e il preempt. Poco dopo Marta ti chiama: «La stazione di diagnosi non scarica più gli aggiornamenti. Il gestionale invece va». Hai capito: `R2-OFFICINA` è diventato il gateway attivo della VLAN 30, e R2 non ha un'uscita verso Internet (L42). Vuoi tornare alla configurazione di prima, che è quella salvata.

1. **Il primo tentativo.** `copy startup-config running-config`. Il router risponde che ha copiato. Ma `show standby brief` mostra ancora R2 attivo nel gruppo 30: la startup-config non contiene nessuna riga sulla priorità del gruppo 30, quindi non c'è niente che sovrascriva il 120.
2. **Guardi la differenza.** Anche su R2 hai attivato `archive`, e l'ultima copia è delle 15:44, prima della prova.

```
R2-OFFICINA# show archive config differences flash:archivio/R2-OFFICINA-Jul-16-15-44-31.207-CEST-0
!Contextual Config Diffs:
interface GigabitEthernet0/0/1.30
 +standby 30 priority 120
 +standby 30 preempt
```

   Le due righe con il `+` sono nella running-config (la seconda) e non nell'archivio (la prima): è esattamente la prova di oggi, e niente altro.

3. **Sostituisci.**

```
R2-OFFICINA# configure replace flash:archivio/R2-OFFICINA-Jul-16-15-44-31.207-CEST-0
This will apply all necessary additions and deletions
to replace the current running configuration with the
contents of the specified configuration file, which is
assumed to be a complete configuration, not a partial
configuration. Enter Y if you are sure you want to proceed. ? [no]: Y
Total number of passes: 1
Rollback Done
```

4. **Verifichi.** Un nuovo confronto non mostra più differenze, R1 torna attivo nel gruppo 30 (ha priorità più alta e il preempt) e gli aggiornamenti ripartono.

**Il ragionamento in breve:** per tornare indietro non basta riapplicare il file vecchio; bisogna anche **togliere** ciò che è stato aggiunto. Prima guardi la differenza, poi sostituisci.

> **Nel mondo reale · Due reti di sicurezza per chi lavora da lontano.** Se stai per cambiare qualcosa che potrebbe tagliarti fuori, per esempio l'indirizzo dell'interfaccia da cui sei entrato, dai prima `reload in 15`: se resti chiuso fuori, dopo 15 minuti il router si riavvia con la startup-config, quella buona. Se invece va tutto bene, scrivi **`reload cancel`**, e solo dopo salvi. In alternativa, con `archive` configurato, `configure terminal revert timer 15` riporta indietro la configurazione da sola, senza riavvio, se entro 15 minuti non confermi con `configure confirm`.

> **Errore tipico · L'archivio in flash come unico backup.** Le copie di `archive` stanno nella flash dello stesso router: se muore lui, muoiono anche loro. Servono a tornare indietro in fretta. Il backup su `SRV-GESTIONE` serve quando il router non c'è più. Tienili tutti e due.

<a id="Q-L48-04"></a>
**Ferma e prova · Q-L48-04** · *lettura di un output*

```
R1-OFFICINA# show archive config differences flash:archivio/R1-OFFICINA-Jul-16-15-41-55.902-CEST-1
!Contextual Config Diffs:
interface GigabitEthernet0/0/2
 +description Prova
interface GigabitEthernet0/0/2
 -description Collegamento alla carrozzeria
 -ip nat inside
```

Che cosa è cambiato rispetto all'archivio? Chi se ne accorgerà per primo?

<details>
<summary>Riscontro</summary>

Su `G0/0/2` la descrizione è diventata «Prova» ed è sparito `ip nat inside`: le righe con `-` c'erano nell'archivio e non ci sono più. Se ne accorgerà **Luca**: senza `ip nat inside` i pacchetti della carrozzeria non vengono tradotti, e Internet da lì non funziona, mentre il gestionale continua ad andare. È il guasto che hai visto in [45.8 in L45](L45_nat.md#L45_8).

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a dire a memoria la differenza fra `copy … running-config` e `configure replace`, con un esempio.

---

<a id="L48_6"></a>
## 48.6 Aggiornare l'immagine

Ora la parte del caseificio. L'**immagine** è un solo file, con estensione `.bin`, che sta nella flash. Il suo nome dice quasi tutto: in `c1100-universalk9.17.09.04a.SPA.bin`, `c1100` è la famiglia di router, `universalk9` il tipo (completo di cifratura), `17.09.04a` la versione.

Si aggiorna per tre motivi: chiudere **vulnerabilità**, correggere **difetti**, avere **funzioni** nuove. Le note di rilascio (*release notes*) dicono che cosa cambia e quanta memoria serve. L'immagine si prende solo dal sito del costruttore, con il contratto di assistenza, e deve essere della famiglia giusta.

Nell'esempio passi dalla 17.09.04a alla 17.12.04. Sono versioni d'esempio: quale sia quella consigliata oggi, lo dice il sito di Cisco.

**1. Da dove parti.**

```
R1-OFFICINA# show version
Cisco IOS XE Software, Version 17.09.04a
…
R1-OFFICINA uptime is 15 weeks, 6 days, 21 hours, 18 minutes
…
System image file is "bootflash:c1100-universalk9.17.09.04a.SPA.bin"
…
Configuration register is 0x2102
```

Quattro notizie: la versione, da quanto il router è acceso, **quale file** ha usato per avviarsi e il *configuration register*, il numero visto in L24 che decide l'avvio. `0x2102` è il valore normale: carica l'immagine secondo le istruzioni `boot system` e poi legge la startup-config.

**2. C'è posto?**

```
R1-OFFICINA# dir flash:
Directory of bootflash:/
…
   13  -rw-        706422784   Sep 8 2026 09:31:07 +02:00  c1100-universalk9.17.09.04a.SPA.bin
…
2908606464 bytes total (2096480256 bytes free)
```

L'immagine nuova è di 745.218.304 byte. Liberi ce ne sono 2.096.480.256: ci sta, **senza toccare** quella vecchia.

**3. La copia.** Il tecnico ha messo il file su `SRV-GESTIONE`. Puoi copiarlo già venerdì: finché non riavvii, il router continua a lavorare con l'immagine di prima.

```
R1-OFFICINA# copy scp: flash:
Address or name of remote host []? 192.168.10.234
Source username [allievo]? backup
Source filename []? c1100-universalk9.17.12.04.SPA.bin
Destination filename [c1100-universalk9.17.12.04.SPA.bin]?
Password:
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
…
745218304 bytes copied in 312.406 secs (2385416 bytes/sec)
```

**4. La verifica.** Sulla pagina da cui si scarica l'immagine, Cisco pubblica la sua **impronta**: un numero calcolato da tutto il contenuto, che cambia del tutto se cambia anche un solo bit. Il comando `verify /md5` la calcola sul file che hai **nella flash** e la confronta con quella che gli dai.

```
R1-OFFICINA# verify /md5 flash:c1100-universalk9.17.12.04.SPA.bin 94a93e0a15dcb95e0929b9d489ec7dbe
....................................................Done!
Verified (bootflash:c1100-universalk9.17.12.04.SPA.bin) = 94a93e0a15dcb95e0929b9d489ec7dbe
```

`Verified`: il file è identico a quello pubblicato. Se fosse diverso, leggeresti un errore con le due impronte, quella calcolata (*computed*) e quella che hai fornito (*submitted*).

Ecco la risposta a **P-L48-01**: è la **C**. La copia del caseificio aveva risposto `[OK]` (**D**), ma quel messaggio dice solo che il router ha ricevuto tutto ciò che il portatile aveva: un file **già** incompleto, copiato alla perfezione. La configurazione (**A**) e un ping (**B**) non dicono niente sul contenuto del file. Anche la dimensione in `dir` avrebbe messo in sospetto, ma non scopre un file della lunghezza giusta con un pezzo rovinato.

> **Sotto il cofano · MD5, SHA-512 e la firma.** L'MD5 va bene per scoprire un file **rovinato per caso**. Contro chi costruisce apposta un file falso è debole: per questo Cisco pubblica anche l'impronta **SHA-512** e **firma** le immagini. Il comando `verify flash:nome`, senza `/md5`, controlla l'integrità con i dati contenuti nel file stesso. Conta anche **da dove** prendi l'impronta: dal sito del costruttore, non dal messaggio che accompagna il file.

**5. Quale immagine avviare.** Il router legge le righe `boot system` **in ordine** e avvia la prima immagine che funziona.

```
R1-OFFICINA(config)# no boot system
R1-OFFICINA(config)# boot system flash:c1100-universalk9.17.12.04.SPA.bin
R1-OFFICINA(config)# boot system flash:c1100-universalk9.17.09.04a.SPA.bin
R1-OFFICINA(config)# end
R1-OFFICINA# copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
R1-OFFICINA# show bootvar
BOOT variable = flash:c1100-universalk9.17.12.04.SPA.bin,1;flash:c1100-universalk9.17.09.04a.SPA.bin,1;
…
Configuration register is 0x2102
```

`no boot system` toglie le righe precedenti, se ce ne sono. Poi la **nuova** per prima e la **vecchia** per seconda, come riserva. Se invertissi le due righe, il router si riavvierebbe con la versione di prima. E se dimenticassi di **salvare**, le righe nuove sparirebbero con il riavvio.

**6. Il riavvio**, nella finestra di manutenzione (48.7).

```
R1-OFFICINA# reload
Proceed with reload? [confirm]
```

**7. I controlli.** `show version` (versione e file), `show ip interface brief`, `show ip route`, `show standby brief`, `show ip nat statistics`, `show logging`, e poi una prova da un PC vero. Solo quando tutto va bene per qualche giorno si può pensare di cancellare l'immagine vecchia con `delete flash:nome`, e se c'è spazio conviene tenerla.

<a id="F-L48-03"></a>
**Figura 48.3**

![Sette passi in ordine: controllare la versione, controllare lo spazio, copiare l'immagine, verificarne l'impronta MD5, impostare boot system e salvare, riavviare, controllare il servizio. Solo il riavvio interrompe la rete. Se l'impronta non coincide si ricopia il file; se i controlli falliscono si torna all'immagine vecchia.](../figure/L48/F-L48-03.svg)

I sette passi di un aggiornamento. Fino al quinto si può tornare indietro senza che nessuno se ne accorga; il servizio si ferma solo al sesto.

> **Sotto il cofano · Se il router resta in ROMMON.** **ROMMON** è il piccolo programma di avvio che lavora prima di IOS. Se non trova nessuna immagine valida, si ferma al prompt `rommon 1 >`. Dalla console puoi guardare che cosa c'è (`dir bootflash:`) e avviare a mano un'immagine buona (`boot bootflash:nome.bin`). È il motivo per cui l'immagine vecchia non si cancella: al caseificio, con quella ancora in flash, il guasto sarebbe durato pochi minuti.

> **Sotto il cofano · Bundle e install.** Avviare direttamente il file `.bin` si chiama **modo bundle**, ed è quello che hai appena visto. Molti apparati IOS XE, a cominciare dagli switch Catalyst recenti, lavorano invece in **modo install**: l'immagine viene scomposta in pacchetti e l'avvio punta a un file, `packages.conf`. La riga `System image file is` di `show version` ti dice in quale modo sei: un `.bin` o `packages.conf`.
>
> In modo install i passi prima del riavvio (backup, spazio, copia, verifica) restano gli stessi, ma non si tocca `boot system`, che deve puntare a `packages.conf`. Si danno tre comandi:
>
> 1. `install add file flash:nome.bin` scompone l'immagine nella flash, senza fermare niente;
> 2. `install activate` **riavvia** l'apparato con la versione nuova;
> 3. `install commit` la rende definitiva, **dopo** i tuoi controlli.
>
> Se il commit non arriva entro un tempo limite (di solito 120 minuti), l'apparato torna da solo alla versione di prima; `install abort` lo fa subito. È un piano di ritorno già pronto. La forma in un colpo solo, `install add file flash:nome.bin activate commit`, salta questa rete. Dopo il commit si torna indietro con `install rollback`, finché i pacchetti vecchi ci sono: `install remove inactive` li cancella, quindi dallo solo a cose sistemate. Cisco consiglia il modo install anche sui router, e ha annunciato che nelle versioni future il modo bundle sparirà.

<a id="Q-L48-05"></a>
**Ferma e prova · Q-L48-05** · *scelta singola*

Hai copiato la nuova immagine e `verify /md5` mostra due impronte **diverse**. Che cosa fai?

- **A.** Riavvii: se il file non va, il router usa comunque quello vecchio.
- **B.** Ripeti il comando, dandogli l'impronta appena calcolata dal router.
- **C.** Cancelli l'immagine vecchia per fare spazio e ricopi.
- **D.** Non riavvii, cancelli il file appena copiato e controlli quello sul server prima di ricopiarlo.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Forse ripartirebbe con la vecchia, se hai messo la seconda riga `boot system`, ma una rete di sicurezza non è un metodo di lavoro.
- **B.** L'impronta giusta è quella pubblicata dal costruttore. Confrontare il file con la sua stessa impronta dà sempre «uguale».
- **C.** L'immagine vecchia è l'unica che sai funzionante.
- **D.** Corretta: il file può essersi rovinato nella copia oppure, come al caseificio, già prima.

</details>

---

<a id="L48_7"></a>
## 48.7 La finestra di manutenzione

Un riavvio ferma la rete per qualche minuto. Farlo bene è più organizzazione che comandi. Una **finestra di manutenzione** (*maintenance window*) è un intervallo concordato in cui il servizio può fermarsi.

<a id="T-L48-03"></a>
**Tabella 48.3 · T-L48-03** · il foglio della finestra

| Domanda | Sabato 17 luglio, in officina |
| --- | --- |
| Quando, e chi è avvisato? | dalle 14:00 alle 16:00, a officina chiusa; Marta e Luca lo sanno da martedì |
| Che cosa si ferma? | Internet e la carrozzeria, durante il riavvio di R1; fra le VLAN solo una breve pausa |
| Che cosa è già pronto? | backup sul server, immagini copiate e verificate venerdì |
| Come capisco che va bene? | elenco delle prove: gestionale, Internet, carrozzeria, centralino, stampa |
| Quando mi fermo? | se alle **15:15** R1 non passa tutte le prove, si torna indietro |
| Come torno indietro? | `boot system` con la 17.09.04a per prima, salvare, `reload` |
| Come entro se la rete è giù? | cavo console, in officina, di persona |

L'orario a cui **ci si ferma** è la riga che si dimentica più spesso. Senza, si resta a «provare ancora una cosa» fino alla fine della finestra, e il ritorno indietro non ci sta più.

> **Nel mondo reale · Una modifica alla volta.** Aggiornare il software e, già che ci sei, cambiare il NAT e riordinare le route è una cattiva idea: se qualcosa si rompe, non sai quale delle tre cose è stata. Nelle aziende più grandi ogni intervento passa da una richiesta scritta e approvata (*change management*), che contiene proprio le righe della tabella.

<a id="CG-L48-01"></a>
**Caso guidato · CG-L48-01** · quale router per primo?

I due router sono uguali e `R2-OFFICINA` è di riserva in tutti i gruppi HSRP. Completa il piano.

1. Il primo da riavviare è **____**, perché mentre riparte **____** continua a fare da gateway e da uscita verso Internet.
2. Prima di passare al secondo controlli su R2 con `show version` che **____**, e con `show standby brief` che sia tornato **____** in tutti i gruppi.
3. Quando riavvii R1, il traffico fra le VLAN passa da **____**, dopo un'interruzione di al massimo una decina di secondi. Internet invece **____**, perché **____**.
4. Quando R1 è ripartito, torna attivo da solo, perché ha priorità più alta e **____**.

<details>
<summary>Riscontro</summary>

1. **`R2-OFFICINA`**; **R1**. Nessuno si accorge del riavvio della riserva, e intanto provi la versione nuova su un router uguale.
2. La versione sia la **17.12.04** (e il file di avvio quello nuovo); **Standby**.
3. **R2**; **resta giù** fino al ritorno di R1; la WAN è collegata **solo a R1** (L42, L45). Lo stesso vale per la carrozzeria. Anche DNS e DHCP stanno su R1: chi ha già un indirizzo lo conserva.
4. Il **preempt** (L42).

</details>

**Sabato, in officina.** Venerdì sera i due router hanno il backup sul server e la nuova immagine, verificata e indicata nelle righe `boot system`. Sabato alle 14:10 riavvii R2; sei minuti dopo è in Standby con la 17.12.04, e nessuno ha notato niente. Alle 14:30 tocca a R1. Il ping verso il gestionale perde qualche pacchetto e riprende attraverso R2; quello verso Internet si ferma. Alle 14:36 R1 è di nuovo attivo. Marta prova il gestionale e la stampante, il tecnico chiama Luca, tu fai il giro di comandi del punto 7. Alle 15:00 è finito, un quarto d'ora prima dell'orario a cui vi sareste fermati. L'ultima cosa è un nuovo backup e una riga nella documentazione: data, versione, chi.

E al caseificio? I controlli da un minuto erano due: il **backup della configurazione** su un'altra macchina e la **verifica dell'impronta**. L'ordine sbagliato era cancellare l'immagine buona **prima** di sapere se la nuova funzionava.

<a id="CT-L48-01"></a>
**Caso tuo · CT-L48-01** · la clinica veterinaria (caso inventato)

La clinica Sala ha un solo router. Vuoi portarlo alla 17.12.04: l'immagine è di 745.218.304 byte e sta, già verificata, sul server SFTP `10.30.0.5` (utente `backup`), raggiungibile dall'interfaccia `GigabitEthernet0/0/1` del router. Ecco la flash:

```
R-SALA# dir flash:
Directory of bootflash:/
…
   12  -rw-        655360000   Feb 3 2025 08:12:44 +01:00  c1100-universalk9.17.06.05.SPA.bin
   13  -rw-        706422784  Jan 20 2026 18:40:02 +01:00  c1100-universalk9.17.09.04a.SPA.bin
…
2908606464 bytes total (610000000 bytes free)
R-SALA# show version | include image
System image file is "bootflash:c1100-universalk9.17.09.04a.SPA.bin"
```

1. C'è abbastanza spazio? Se no, che cosa cancelli, e quanti byte restano liberi **dopo** la copia?
2. Scrivi i comandi, nell'ordine, fino al momento prima del riavvio (backup compreso).
3. La clinica ha il pronto soccorso aperto 24 ore su 24. Che cosa concordi prima?

<details>
<summary>Soluzione</summary>

1. **No**: 610.000.000 < 745.218.304. Si cancella la **17.06.05**, che non è in uso. La 17.09.04a è quella che sta funzionando, ed è la riserva. Liberi diventano 610.000.000 + 655.360.000 = 1.265.360.000; dopo la copia **520.141.696**.
2. Una sequenza corretta:

```
R-SALA# configure terminal
R-SALA(config)# ip ssh source-interface GigabitEthernet0/0/1
R-SALA(config)# end
R-SALA# copy running-config startup-config
R-SALA# copy running-config sftp://backup@10.30.0.5/r-sala-prima.cfg
R-SALA# delete flash:c1100-universalk9.17.06.05.SPA.bin
R-SALA# copy sftp://backup@10.30.0.5/c1100-universalk9.17.12.04.SPA.bin flash:
R-SALA# verify /md5 flash:c1100-universalk9.17.12.04.SPA.bin <impronta dal sito Cisco>
R-SALA# configure terminal
R-SALA(config)# no boot system
R-SALA(config)# boot system flash:c1100-universalk9.17.12.04.SPA.bin
R-SALA(config)# boot system flash:c1100-universalk9.17.09.04a.SPA.bin
R-SALA(config)# end
R-SALA# copy running-config startup-config
R-SALA# show bootvar
```

   Le prime tre righe preparano il client SFTP (48.4). La verifica va ripetuta sul router, anche se il file sul server era già stato controllato: la copia è un viaggio in più. Se il client SFTP non c'è, si usa `scp:`.
3. Non esiste un'ora a servizio fermo, quindi: l'ora di **minor lavoro**, concordata con chi gestisce le emergenze; la durata prevista dell'interruzione e un modo per lavorare senza rete (telefono cellulare, schede su carta); l'orario a cui ci si ferma; qualcuno sul posto con il cavo console. E una proposta per il futuro: un secondo router.

</details>

---

<a id="L48_8"></a>
## 48.8 Laboratorio: salvare, perdere, ritrovare

<a id="A-L48-01"></a>
**Attività · A-L48-01** · backup e ripristino in Packet Tracer

Packet Tracer simula i server **TFTP** e **FTP**, mentre `archive` e `verify` non sono disponibili. Le copie con `scp:` e `sftp:` ci sono nella versione 9.2, ma non in tutte le precedenti: qui non servono. Il gesto è lo stesso: cambia il protocollo, e qui siamo in laboratorio.

Costruisci questa rete e salvala come `L48_backup.pkt`: un router ISR4331 `R1-OFFICINA` (`G0/0/1` `192.168.10.237/28`, con almeno un utente e una route di default, come in L46), uno switch 2960 `SW1-UFFICIO` (`192.168.10.226/28`, gateway `192.168.10.237`) e `SRV-GESTIONE` (`192.168.10.234`) con il servizio TFTP attivo.

1. Da `R1-OFFICINA` fai un ping a `192.168.10.234`, poi salva: `copy running-config startup-config`.
2. `copy running-config tftp:`; server `192.168.10.234`, nome `r1-prima.cfg`. Su `SRV-GESTIONE`, *Services* → *TFTP*, cerca il file.
3. Aggiungi una riga sbagliata: `ip route 10.99.0.0 255.255.0.0 192.168.10.234`. Cambia anche l'hostname in `PROVA`.
4. `copy tftp: running-config`, con `r1-prima.cfg`. Guarda il prompt e poi `show running-config`, alla ricerca delle righe `ip route`. Che cosa è tornato a posto e che cosa no?
5. Togli la riga sbagliata con `no`. Poi simula il disastro: `erase startup-config` e `reload`, **senza** salvare.
6. Il router è vuoto. Rispondi `no` alla configurazione guidata, poi dagli il minimo: sull'interfaccia `G0/0/1` l'indirizzo `192.168.10.237 255.255.255.240` e `no shutdown`. Ripristina con `copy tftp: startup-config` e `reload`, rispondendo `no` a un'eventuale domanda sul salvataggio.
7. Controlla hostname, route e `show ip interface brief`.

<details>
<summary>Che cosa aspettarsi</summary>

2. Uno o più `!` e il numero di byte copiati; il file compare nell'elenco del server.
4. Il prompt torna `R1-OFFICINA#`, perché l'hostname ha un solo valore e il file lo sovrascrive. La route verso `10.99.0.0` **resta**: `copy` verso la running-config unisce. È P-L48-02 dal vivo.
5. Dopo il riavvio il router si presenta come nuovo: la domanda sulla configurazione guidata e poi `Router>`.
6. e 7. Dopo il secondo riavvio tutto è come nel file. Se un'interfaccia risulta `administratively down`, dalle `no shutdown`. Le chiavi RSA vanno rigenerate, se vuoi usare SSH.

</details>

<a id="A-L48-02"></a>
**Attività · A-L48-02** · variante senza istruzioni: cambiare immagine allo switch

Su `SRV-GESTIONE`, *Services* → *TFTP*, ci sono già diverse immagini di IOS. Sono vecchie: quello che conta è la procedura. Senza passi guidati:

1. scopri quale immagine usa `SW1-UFFICIO`, e quanto spazio libero ha;
2. porta nella sua flash un'altra immagine **per 2960**, senza cancellare quella in uso;
3. fai in modo che al prossimo avvio venga usata quella nuova; riavvia e dimostralo;
4. torna alla situazione di partenza.

<details>
<summary>Che cosa aspettarsi</summary>

1. `show version` (riga *System image file is*) e `dir flash:` (ultima riga, *bytes free*).
2. `copy tftp: flash:` con un file il cui nome comincia con `c2960`. Un'immagine di un'altra famiglia non si avvierebbe. Scrivi il nome esattamente come sul server. Se il file non compare nell'elenco del server, spegni e riaccendi il servizio TFTP.
3. `boot system flash <nome>` in configurazione globale (sul 2960 di Packet Tracer dopo `flash` metti uno **spazio**, non i due punti di 48.6; se lo rifiuta, scrivi solo il nome del file), `copy running-config startup-config`, `reload`; dopo l'avvio `show version` mostra un altro file e un'altra versione. Sugli switch 2960 si indica di solito una sola immagine: la vecchia resta comunque in flash.
4. La stessa procedura con il nome dell'immagine originale. Hai appena provato il **ritorno indietro**, la parte che di solito nessuno prova.

I nomi e le versioni delle immagini cambiano con la versione di Packet Tracer.

</details>

---

<a id="L48_9"></a>
## 48.9 Spiegalo con parole tue

<a id="E-L48-01"></a>
**Spiegalo con parole tue · E-L48-01** · *risposta aperta*

Marta chiede: «Ma se il router funziona, perché aggiornarlo? E se sabato qualcosa va storto, lunedì possiamo lavorare?». Rispondi in 6–8 righe, usando le parole vulnerabilità, copia, verifica e tornare indietro.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega perché si aggiorna: la versione attuale ha **vulnerabilità** già note, quindi sfruttabili;
- dice che cosa si fa prima: **copia** della configurazione su un'altra macchina e **verifica** del file nuovo;
- spiega come si può **tornare indietro**: la versione vecchia resta nel router;
- è onesta sull'interruzione: alcuni minuti senza Internet, sabato pomeriggio, e un orario oltre il quale si smette di provare;
- evita le sigle.

**Esempio:** «Il router funziona, ma nella sua versione sono state scoperte delle vulnerabilità, e chi vuole attaccarci le conosce quanto noi: l'aggiornamento le chiude. Prima di cominciare facciamo una copia di tutte le impostazioni sul server, così se il router si rompe ne prepariamo uno uguale in poco tempo. Poi c'è la verifica del programma nuovo: controlliamo che sia arrivato intero, prima di usarlo. Sabato Internet si fermerà per qualche minuto, quando riavviamo. Se alle tre e un quarto qualcosa non va, smettiamo: il programma vecchio è ancora nel router, e tornare indietro vuol dire riavviarlo un'altra volta. Lunedì si lavora, con la versione nuova o con quella di prima.»

</details>

---

<a id="L48_R2"></a>
## Riepilogo

- La configurazione è l'unica parte insostituibile di un apparato. `copy running-config startup-config` protegge da un riavvio; un **backup su un'altra macchina** protegge dalla perdita dell'apparato.
- `copy` verso la **running-config unisce**; verso la **startup-config** o un file **sostituisce**. `configure replace` sostituisce la running-config.
- **TFTP** UDP 69, senza utenti né cifratura; **FTP** TCP 20/21, in chiaro; **SFTP** e **SCP** dentro SSH, **TCP 22**, autenticati e cifrati.
- `copy running-config scp:` (o `sftp:`, indicando prima `ip ssh source-interface`): il router è client. `ip scp server enable`: il router è server.
- **`archive`**: `path`, `maximum`, `write-memory`, `time-period` (minuti). `show archive config differences`: `+` solo nella seconda, `-` solo nella prima.
- **Aggiornamento:** backup → `show version` → `dir flash:` → `copy scp: flash:` → `verify /md5` → `boot system` (nuova, poi vecchia) e salvare → `reload` → controlli. L'immagine vecchia non si cancella. In **modo install** (`packages.conf`) al posto di `boot system` e `reload` si usano `install add`, `install activate` e, dopo i controlli, `install commit`.
- **Finestra di manutenzione:** orario e persone avvisate, elenco delle prove, orario a cui ci si ferma, modo di tornare indietro, accesso dalla console. Con due router si comincia dalla **riserva**.

---

<a id="L48_V"></a>
## 48.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L24, L25, L46 e L42. Annota la sicurezza, poi controlla nel paragrafo 48.11.

<a id="V-L48-01"></a>
### V-L48-01 · scelta singola

Quale protocollo trasferisce file con autenticazione e cifratura, usando la porta TCP 22?

- **A.** TFTP
- **B.** FTP
- **C.** SFTP
- **D.** SNMPv2c

<a id="V-L48-02"></a>
### V-L48-02 · vero o falso, con motivazione

«Dopo `copy startup-config running-config` la running-config è sempre identica alla startup-config.»

<a id="V-L48-03"></a>
### V-L48-03 · scelta multipla (più risposte giuste)

Quali affermazioni su TFTP sono corrette? Seleziona tutte le risposte corrette.

- **A.** Usa UDP, porta 69.
- **B.** Chiede un utente e una password.
- **C.** Manda il contenuto dei file in chiaro.
- **D.** Viaggia dentro SSH.
- **E.** Non permette di elencare i file del server.

<a id="V-L48-04"></a>
### V-L48-04 · lettura di un output

```
Router# verify /md5 flash:c1100-universalk9.17.12.04.SPA.bin 94a93e0a15dcb95e0929b9d489ec7dbe
....................................................Done!
%Error verifying bootflash:c1100-universalk9.17.12.04.SPA.bin
Computed signature  = a3ad193a0c21765c2901adb526cd39e5
Submitted signature = 94a93e0a15dcb95e0929b9d489ec7dbe
```

Che cosa significa? La copia, poco prima, era finita senza errori: com'è possibile?

<a id="V-L48-05"></a>
### V-L48-05 · riordino

Metti nell'ordine giusto i passi di un aggiornamento.

- **A.** `reload`
- **B.** `verify /md5` sul file nella flash
- **C.** Backup della configurazione sul server
- **D.** `boot system` e salvataggio della configurazione
- **E.** `copy scp: flash:`

<a id="V-L48-06"></a>
### V-L48-06 · scelta singola

La startup-config contiene queste righe. La nuova immagine è la 17.12.04. Con quale versione si avvia il router, se i due file sono integri?

```
boot system flash:c1100-universalk9.17.09.04a.SPA.bin
boot system flash:c1100-universalk9.17.12.04.SPA.bin
```

- **A.** Con la 17.12.04, perché è la più recente.
- **B.** Con la 17.09.04a, perché è la prima dell'elenco.
- **C.** Con la 17.12.04, perché l'ultima riga cancella la prima.
- **D.** Con nessuna: resta in ROMMON, perché le righe sono due.

<a id="V-L48-07"></a>
### V-L48-07 · scenario

Un collega vuole cambiare da casa, via SSH, l'indirizzo dell'interfaccia da cui è collegato al router di un cliente lontano. Sul posto non c'è nessuno. Quale comando gli consigli di dare **prima**, che cosa succede se resta chiuso fuori, e che cosa deve ricordare se invece va tutto bene?

<a id="V-L48-08"></a>
### V-L48-08 · abbinamento

Abbina ogni obiettivo al comando.

| Obiettivo | Comando |
| --- | --- |
| 1. vedere quanto spazio libero c'è | a. `show archive config differences` |
| 2. rendere la running-config uguale a un file | b. `dir flash:` |
| 3. vedere quale file ha avviato il router | c. `configure replace` |
| 4. vedere che cosa è cambiato rispetto a una copia | d. `show version` |

<a id="V-L48-09"></a>
### V-L48-09 · ripasso L24 · scelta singola

Cambi l'hostname di uno switch e poi dai `reload`, rispondendo `no` alla domanda sul salvataggio. Quale nome ha lo switch dopo il riavvio?

- **A.** Quello della startup-config.
- **B.** Quello nuovo.
- **C.** Sempre `Switch`.
- **D.** Lo chiede all'avvio.

<a id="V-L48-10"></a>
### V-L48-10 · ripasso L25 · scelta multipla (più risposte giuste)

Che cosa serve perché un router accetti accessi SSH con utenti locali? Seleziona tutte le risposte corrette.

- **A.** Una coppia di chiavi RSA.
- **B.** `service password-encryption`.
- **C.** Almeno un utente creato con `username`.
- **D.** `login local` sulle linee vty.
- **E.** Un banner.

<a id="V-L48-11"></a>
### V-L48-11 · ripasso L46 · lettura di un output

Su `SRV-GESTIONE` trovi questo messaggio di `R1-OFFICINA`. Qual è la gravità? Che cosa è successo, e che cosa controlli per sapere **che cosa** è cambiato?

```
Jul 16 16:02:44.871 CEST: %SYS-5-CONFIG_I: Configured from console by allievo on vty0 (192.168.10.234)
```

<a id="V-L48-12"></a>
### V-L48-12 · ripasso L42 · scelta singola

Dopo il riavvio, `R1-OFFICINA` (priorità 110) deve tornare da solo l'attivo del gruppo 10 al posto di `R2-OFFICINA` (priorità 100). Quale comando HSRP serve su R1?

- **A.** `standby 10 track`
- **B.** `standby 10 priority 90`
- **C.** `standby version 2`
- **D.** `standby 10 preempt`

---

<a id="L48_S"></a>
## 48.11 Soluzioni ragionate

<a id="S-V-L48-01"></a>
### Soluzione V-L48-01

**Risposta corretta: C.**

- **A.** TFTP usa UDP 69, senza utenti né cifratura.
- **B.** FTP chiede la password ma la manda in chiaro, e usa le porte TCP 20 e 21.
- **C.** Corretta: SFTP lavora dentro SSH.
- **D.** SNMPv2c legge variabili degli apparati, su UDP 161, e non cifra.

Rileggi [48.3](#L48_3).

<a id="S-V-L48-02"></a>
### Soluzione V-L48-02

**Falso.** La copia verso la running-config **unisce**: le righe presenti solo nella running-config restano. Per renderle uguali si usa `configure replace`, oppure si riavvia senza salvare. Rileggi [48.2](#L48_2).

<a id="S-V-L48-03"></a>
### Soluzione V-L48-03

**Risposte corrette: A, C, E.**

- **A.** Corretta.
- **B.** TFTP non ha utenti: è uno dei suoi limiti.
- **C.** Corretta: chi cattura il traffico legge il file.
- **D.** Dentro SSH viaggiano SFTP e SCP.
- **E.** Corretta: sa solo leggere e scrivere un file di cui conosci il nome.

Rileggi [48.3](#L48_3).

<a id="S-V-L48-04"></a>
### Soluzione V-L48-04

Le due impronte sono diverse: il file nella flash **non** è quello pubblicato dal costruttore. Non si riavvia. La fine della copia dice solo che il trasferimento è terminato, non che il contenuto è giusto: il file poteva essere già rovinato sul server. Si cancella, si controlla l'impronta del file sul server, si riscarica se serve e si ricopia. Controlla anche di aver dato l'impronta della versione giusta. Rileggi [48.6](#L48_6).

<a id="S-V-L48-05"></a>
### Soluzione V-L48-05

**Ordine corretto: C, E, B, D, A.**

Prima ciò che ti salva se va male, poi la copia e la sua verifica, poi l'istruzione di avvio salvata, e per ultimo il riavvio. Rileggi [48.6](#L48_6).

<a id="S-V-L48-06"></a>
### Soluzione V-L48-06

**Risposta corretta: B.**

- **A.** Il router non confronta le versioni: segue l'ordine scritto.
- **B.** Corretta: avvia la prima immagine dell'elenco che funziona. Per usare la nuova bisogna metterla per prima.
- **C.** Le righe `boot system` si sommano, non si sostituiscono.
- **D.** Avere più righe è normale: le altre sono la riserva.

Rileggi [48.6](#L48_6).

<a id="S-V-L48-07"></a>
### Soluzione V-L48-07

Prima di cominciare: **`reload in 15`** (o un altro numero di minuti), dopo aver controllato che la startup-config sia quella buona. Se il collega resta chiuso fuori, allo scadere il router si riavvia e carica la startup-config, con l'indirizzo di prima: lui può rientrare. Se va tutto bene, deve dare **`reload cancel`**, e solo allora salvare; altrimenti il router si riavvia lo stesso. Non deve salvare prima della prova, perché il riavvio ricaricherebbe anche l'errore. Va bene anche `configure terminal revert timer`, se `archive` è configurato. Rileggi [48.5](#L48_5).

<a id="S-V-L48-08"></a>
### Soluzione V-L48-08

**1–b, 2–c, 3–d, 4–a.**

Rileggi [48.5](#L48_5) e [48.6](#L48_6).

<a id="S-V-L48-09"></a>
### Soluzione V-L48-09

**Risposta corretta: A.**

- **A.** Corretta: all'avvio si legge la startup-config, che contiene l'ultimo nome salvato.
- **B.** Il nome nuovo era solo nella running-config, in RAM.
- **C.** Succede solo se non hai mai salvato un altro nome.
- **D.** All'avvio lo switch non chiede i comandi persi.

Rileggi [24.6 in L24](L24_ios.md#L24_6).

<a id="S-V-L48-10"></a>
### Soluzione V-L48-10

**Risposte corrette: A, C, D.**

- **A.** Corretta: senza chiavi SSH non parte.
- **B.** Nasconde alcune password nella configurazione, ma SSH funziona anche senza.
- **C.** Corretta: SSH chiede sempre un nome utente.
- **D.** Corretta: dice alle linee di usare gli utenti locali.
- **E.** Il banner è un avviso, utile ma non necessario.

Rileggi [25.6 in L25](L25_configurazione_base_ssh.md#L25_6).

<a id="S-V-L48-11"></a>
### Soluzione V-L48-11

Gravità **5**, *notifications*. Alle 16:02:44 l'utente `allievo`, collegato da `192.168.10.234`, ha cambiato la configurazione. Il messaggio dice chi, quando e da dove, ma non **che cosa**: per quello serve `show archive config differences` con l'ultima copia dell'archivio, o il confronto con il backup sul server. Rileggi [46.2 in L46](L46_syslog_ntp.md#L46_2).

<a id="S-V-L48-12"></a>
### Soluzione V-L48-12

**Risposta corretta: D.**

- **A.** Il tracking abbassa la priorità quando cade un'interfaccia o una route: un altro scopo.
- **B.** Con 90 perderebbe contro R2.
- **C.** La versione non decide chi si riprende il ruolo.
- **D.** Corretta: senza preempt R1, pur con priorità più alta, resterebbe di riserva finché R2 è vivo.

Rileggi [42.4 in L42](L42_hsrp_vrrp.md#L42_4).

---

<a id="L48_K"></a>
## 48.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L48-01 | `copy … running-config`: unisce o sostituisce? | Unisce: le righe in più sul router restano |
| K-L48-02 | Come si sostituisce la running-config con un file? | `configure replace flash:nome` |
| K-L48-03 | Porta di SFTP e SCP? | TCP 22: lavorano dentro SSH |
| K-L48-04 | Porta e limiti di TFTP? | UDP 69; niente utenti, niente cifratura |
| K-L48-05 | Quando serve `ip scp server enable`? | Quando è un altro computer, con `scp`, a mandare o prendere file dal router |
| K-L48-06 | In `show archive config differences`, `+` e `-`? | `+` solo nella seconda configurazione, `-` solo nella prima |
| K-L48-07 | Unità di `time-period` in `archive`? | Minuti (1440 = un giorno) |
| K-L48-08 | Come si scopre un'immagine rovinata? | `verify /md5` e confronto con l'impronta pubblicata da Cisco |
| K-L48-09 | In quale ordine si scrivono le righe `boot system`? | Prima la nuova, poi la vecchia come riserva; poi si salva |
| K-L48-10 | Che cosa non si cancella prima di un aggiornamento? | L'immagine in uso |

---

<a id="L48_F"></a>
## Fonti della lezione

- K. Sollins, *The TFTP Protocol (Revision 2)*, RFC 1350, 1992 (UDP 69, conferma dei blocchi).
- J. Postel, J. Reynolds, *File Transfer Protocol (FTP)*, RFC 959, 1985.
- T. Ylonen, C. Lonvick (a cura di), *The Secure Shell (SSH) Transport Layer Protocol*, RFC 4253, 2006 (TCP 22). SFTP è descritto in un Internet-Draft dell'IETF mai diventato RFC; SCP non ha una norma propria.
- Cisco, guide di configurazione IOS XE 17.x: *Secure Copy*, client SFTP, *Configuration Replace and Configuration Rollback* (`archive`, `configure replace`), *Contextual Configuration Diff*, verifica delle immagini (`verify`); *Cisco IOS Configuration Fundamentals Command Reference* (`configure terminal revert`); `boot system` (non riscontrato).
- Cisco, *Installing the Software using install Commands* (guida del Catalyst 8000V, IOS XE 17.x): `install add`, `activate`, `commit`, `abort`, `rollback`, tempo limite di 120 minuti. Cisco, *Cisco IOS XE Bundle Boot Mode Will Be Discontinued After Release 27.01* (bollettino di prodotto, 31/3/2026): abbandono del modo bundle dopo la 27.01.x.
- Cisco, *Change Between Bundle and Install Mode on Catalyst 9500*: in modo install la riga di avvio punta a `packages.conf`, https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9500-series-switches/224890-change-between-bundle-install-mode-on.html.
- Cisco, *Cisco IOS XE Software Integrity Assurance* (risposte di `verify /md5`), https://sec.cloudapps.cisco.com/security/center/resources/ios_xe_integrity_assurance.html.
- Cisco Trust Center, verifica dell'integrità delle immagini (impronte MD5 e SHA-512), https://www.cisco.com/c/en/us/about/trust-center/downloads.html.
- OpenSSH, note di rilascio 9.0 (2022): `scp` usa SFTP per impostazione predefinita; opzione `-O`.
- Cisco Networking Academy, attività Packet Tracer 10.6.10 *Back Up Configuration Files* e 10.7.6 *Use a TFTP Server to Upgrade a Cisco IOS Image* (corso ENSA v7), copia universitaria in https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/ ; Cisco Packet Tracer, guida in linea, https://tutorials.ptnetacad.net/help/default/CLI_switchIOS.htm.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 4.2.

Gli output sono ricostruiti e abbreviati a scopo didattico. Le versioni del software, le dimensioni dei file e le impronte MD5 sono d'esempio: non usarle per verificare un'immagine vera. Il Caseificio Lodi e la clinica Sala sono inventati; la password è d'esempio e va sostituita.

---

[← Lezione 47 · SNMP](L47_snmp.md) · [Indice](../README.md#indice) · [Lezione 49 · Onde radio e Wi-Fi →](L49_wifi_radio.md)
