<a id="l73"></a>
# Lezione 73 · Sicurezza oltre le ACL

*Parte XI · Oltre l'esame*

| | |
| --- | --- |
| **Durata** | Circa due ore e un quarto. La pausa naturale è dopo il paragrafo 73.3. |
| **Ti serve** | Quaderno e Packet Tracer, per il laboratorio 73.9. |
| **Prima di questa lezione** | [L56 ACL estese](L56_acl_estese.md#l56) e [L58 DHCP snooping e DAI](L58_snooping_dai.md#l58). Aiutano anche [L51](L51_sicurezza_wifi.md#l51) (i ruoli di 802.1X) e [L54](L54_aaa.md#l54) (RADIUS). |
| **Esame CCNA v2.0** | Oltre l'esame: firewall, 802.1X sulle porte cablate e zero trust non sono obiettivi del programma v2.0. Poggiano però su due argomenti d'esame, le ACL (4.6) e la sicurezza di livello 2 (4.7). |

**Alla fine di questa lezione saprai:**

1. spiegare la differenza fra un filtro **senza stato** (*stateless*) e un firewall **con stato** (*stateful*), e leggere una tabella delle sessioni;
2. dire che cosa aggiunge un **firewall di nuova generazione** (NGFW) e che cosa non vede lo stesso;
3. descrivere **802.1X** sulle porte **cablate**, e che cosa si fa con i dispositivi che non lo parlano;
4. **segmentare** una rete per ruoli, e chiudere la rete di gestione dell'officina con un'ACL che tiene conto di tutti i versi del traffico;
5. spiegare l'idea dello **zero trust** senza ridurla a un prodotto;
6. configurare in laboratorio un piccolo **firewall a zone**.

---

<a id="l73_1"></a>
## 73.1 Il problema di oggi: un attacco evitato

Giovedì, 11:20. Marta si affaccia alla porta:

> «Il preventivo non si stampa.»

È la frase con cui tutto è cominciato, in L01. Stavolta però hai degli strumenti. Guardi i messaggi arrivati a `SRV-GESTIONE` ([46.4 in L46](L46_syslog_ntp.md#l46_4)). Sono due; qui ciascuno va a capo per stare nella pagina:

```
11:07:31 SW1-UFFICIO: %PM-4-ERR_DISABLE: psecure-violation error detected on Gi1/0/6,
         putting Gi1/0/6 in err-disable state
11:07:31 SW1-UFFICIO: %PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred,
         caused by MAC address 02a1.7c44.9e10 on port GigabitEthernet1/0/6.
```

La porta 6 è quella della stampante. (Sullo switch vero le porte si chiamano `GigabitEthernet1/0/x`; in Packet Tracer la stessa porta è la `Fa0/6`.) Dopo L57 hai messo la port security anche sulle porte dell'ufficio, e un MAC mai visto l'ha spenta.

Vai a vedere. Dietro la stampante trovi una scatolina nera grande come un pacchetto di sigarette, con due prese di rete. Da una parte il cavo della stampante, dall'altra quello del muro. Marta ricorda: alle undici è passato un uomo con la giacca di una ditta di assistenza. «Controllo annuale della stampante.» Poi è uscito «a prendere un pezzo in macchina» e non è tornato.

Stacchi la scatolina e la chiudi in una busta con data e ora; accanto, la foto dei cavi e una copia dei log. Marta chiama la ditta: nessuno doveva venire. La denuncia la farà lei, nel pomeriggio. L'attacco è fallito: la port security ha spento la porta appena ha visto il MAC estraneo.

Poi Marta fa la domanda giusta, come al solito:

> «E se quella scatola avesse copiato l'indirizzo della stampante?»

Silenzio. Un MAC si copia in pochi secondi ([57.2 in L57](L57_port_security.md#l57_2)). La scatola sarebbe rimasta lì, invisibile. Le domande diventano tre, e sono le tre parti di questa lezione:

- **Che cosa avrebbe potuto fare verso Internet?** È il mestiere dei firewall (73.2 e 73.3).
- **Chi l'avrebbe fermata alla presa?** È il mestiere di 802.1X (73.4 e 73.5).
- **Che cosa avrebbe potuto raggiungere, una volta dentro?** È il mestiere della segmentazione (73.6 e 73.7).

<a id="l73_p"></a>
### Prova a indovinare

<a id="p-l73-01"></a>
**Prova a indovinare · P-L73-01** · *previsione*

Un firewall fra l'ufficio e Internet ha **una sola** regola: «da dentro verso fuori, permetti». Nessuna regola parla del verso opposto. Il PC di Marta apre un sito. La risposta del sito passa?

- **A.** No: manca la regola per il verso di ritorno.
- **B.** Sì, perché senza una regola che nega, tutto è permesso.
- **C.** Sì, se il firewall ricorda che è stata Marta ad aprire quella connessione.
- **D.** Sì, ma solo se il sito usa la porta 443.

<a id="p-l73-02"></a>
**Prova a indovinare · P-L73-02** · *previsione*

La porta di una scrivania richiede 802.1X, e il PC si è già autenticato. Un estraneo stacca il cavo dal PC e lo infila nel suo portatile, che ha **lo stesso MAC** del PC. Che cosa succede?

- **A.** Entra: per lo switch è sempre lo stesso dispositivo.
- **B.** Resta fuori: caduto il collegamento, la porta chiede di nuovo le credenziali.
- **C.** La porta va in err-disabled per violazione.
- **D.** Entra, ma solo nella rete degli ospiti, sempre.

Le risposte arriveranno nei paragrafi 73.2 e 73.4.

<a id="l73_r"></a>
### Cosa ti serve già sapere

<a id="r-l73-01"></a>
**Controllo lampo · R-L73-01**

La riga `permit tcp any any established` quali pacchetti lascia passare? Perché non basta a fare un firewall?

<details>
<summary>Riscontro</summary>

I segmenti TCP con la bandierina **ACK** o **RST** accesa, cioè quelli che *sembrano* appartenere a una connessione già aperta. Ma la bandierina la scrive chi spedisce: un attaccante può accenderla a piacere. E per UDP e ICMP non serve a niente. Rileggi [56.7 in L56](L56_acl_estese.md#l56_7).

</details>

<a id="r-l73-02"></a>
**Controllo lampo · R-L73-02**

Nel Wi-Fi Enterprise, chi decide se un tablet può entrare: l'access point, il controller o il server RADIUS?

<details>
<summary>Riscontro</summary>

Il server **RADIUS** (*authentication server*). Access point e controller sono l'**autenticatore**: tengono chiusa la porta e fanno da tramite, ma non decidono. Rileggi [51.5 in L51](L51_sicurezza_wifi.md#l51_5).

</details>

<a id="r-l73-03"></a>
**Controllo lampo · R-L73-03**

`MAGAZZINO-IN` è applicata in ingresso sulla `.20` di R1. Vieta al magazzino l'ufficio. Gli vieta anche la VLAN 99, quella di gestione?

<details>
<summary>Riscontro</summary>

**No.** La riga 20 nomina solo l'ufficio (`192.168.10.160/27`) e la 25, di L66, solo Rossi Gomme; la riga 30 permette tutto il resto, gestione compresa. Gli apparati si difendono da soli su due servizi: SSH con `GESTIONE-VTY` e SNMP con l'ACL 10 ([L47](L47_snmp.md#l47)). Per tutto il resto non c'è niente. È un buco rimasto aperto da L56, e oggi lo chiudi. Rileggi [56.5 in L56](L56_acl_estese.md#l56_5) e [55.8 in L55](L55_acl_standard.md#l55_8).

</details>

---

<a id="l73_2"></a>
## 73.2 Un filtro con la memoria

Un'ACL guarda **un pacchetto alla volta** e poi se ne dimentica. Si dice che è **senza stato** (*stateless*). È come un portiere che controlla i documenti di chiunque passi, ma non ricorda chi è appena uscito a prendere il caffè.

Un **firewall con stato** (*stateful firewall*) tiene invece una **tabella delle sessioni**. Quando un pacchetto autorizzato apre una conversazione, il firewall ne scrive i dati: indirizzi, porte, protocollo, e per TCP anche a che punto è la connessione. Quando arriva un pacchetto dal lato opposto, guarda prima nella tabella: se appartiene a una conversazione registrata passa, altrimenti si applicano le regole.

<a id="t-l73-01"></a>
**Tabella 73.1 · T-L73-01** · la tabella delle sessioni mentre Marta lavora

| Protocollo | Dentro | Fuori | Stato | Scade fra |
| --- | --- | --- | --- | --- |
| TCP | `192.168.10.175:51902` | `203.0.113.80:443` | aperta | 58 min |
| TCP | `192.168.10.175:51907` | `203.0.113.200:443` | in apertura (SYN visto) | 25 s |
| UDP | `192.168.10.176:60112` | `203.0.113.90:443` | attiva | 21 s |

(Valori d'esempio; i tempi cambiano secondo il prodotto.) UDP non ha un'apertura né una chiusura: il firewall registra lo stesso la coppia di indirizzi e porte, e la cancella dopo un breve silenzio.

Ecco la risposta a **P-L73-01**: è la **C**. La richiesta di Marta esce grazie alla regola, il firewall registra la sessione, e la risposta passa perché **corrisponde** a quella sessione. Non serve una regola di ritorno (**A**): è proprio ciò che distingue il firewall da un'ACL, dove la seconda regola andrebbe scritta. Il motivo non è che «tutto è permesso» (**B**): un firewall di norma nega ciò che nessuna regola ammette, e un pacchetto inatteso da fuori viene scartato. La porta 443 (**D**) non c'entra: conta la sessione, non il numero.

<a id="f-l73-01"></a>
**Figura 73.1**

![Confronto in due corsie. Il filtro senza stato lascia entrare ogni segmento TCP con la bandierina ACK, anche quello costruito da un attaccante, e blocca le risposte UDP. Il firewall con stato registra la conversazione aperta dal PC, lascia entrare le risposte TCP e UDP che vi corrispondono e scarta il segmento dell'attaccante.](../figure/L73/F-L73-01.svg)

Lo stesso traffico davanti a un filtro senza stato e a un firewall con stato. Il primo rilegge le regole ogni volta; il secondo confronta con la tabella delle sessioni.

> **Errore tipico · «Ho il NAT, quindi ho un firewall».** Il PAT ha una tabella delle traduzioni, e un pacchetto inatteso da Internet di solito non trova nessuna riga e si ferma. È un **effetto collaterale**, non una politica: il NAT non sa che cosa dovrebbe passare e che cosa no ([45.2 in L45](L45_nat.md#l45_2)). E con **IPv6** il NAT non c'è. I PC dell'ufficio hanno un indirizzo globale, raggiungibile da tutta Internet se nessuno filtra. Un filtro in ingresso va scritto apposta: a Rossi Gomme c'è già da [66.9](L66_progetto_finale.md#l66_9), su `R1-OFFICINA` manca ancora. Lo metti in 73.8.

**Dove sta un firewall con stato?** Può essere un apparato dedicato, una macchina virtuale, un servizio nel cloud, il programma dentro Windows o Linux, oppure una funzione del router. In IOS XE si chiama **firewall a zone** (*Zone-Based Policy Firewall*, ZBF). Ogni interfaccia entra in una **zona**, e le regole si scrivono fra coppie di zone, in un verso preciso.

Tre regole da ricordare: fra due zone **senza** una politica il traffico è **scartato**; fra due interfacce della **stessa** zona, di norma, passa; un'interfaccia **senza** zona non parla con quelle che ne hanno una. Il traffico diretto **al router stesso** appartiene a una zona speciale, `self`, e per impostazione predefinita è permesso. Lo configurerai in 73.9.

> **Sotto il cofano · La strada di andata e quella di ritorno.** Un firewall con stato deve vedere **tutti e due** i versi. Se la richiesta esce da un apparato e la risposta rientra da un altro (*percorso asimmetrico*), il secondo non trova la sessione e scarta un pacchetto legittimo. L'officina ha due router e due linee (L70): per questo i firewall in coppia si **sincronizzano** le tabelle, e si progetta la rete in modo che andata e ritorno passino dallo stesso punto.

<a id="q-l73-01"></a>
**Ferma e prova · Q-L73-01** · *scelta singola*

Da Internet arriva verso il PC di Marta un segmento TCP con la bandierina ACK accesa. Nessuno, dall'ufficio, ha mai parlato con quel mittente. Che cosa fa un firewall con stato?

- **A.** Lo scarta, perché non corrisponde a nessuna sessione registrata.
- **B.** Lo lascia passare: l'ACK dimostra che la connessione è aperta.
- **C.** Crea una sessione nuova e lo lascia passare.
- **D.** Chiede al PC di Marta se lo aspettava.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: la prova è la riga nella tabella, non la bandierina scritta dal mittente.
- **B.** È il ragionamento di `established` in un'ACL, ed è il suo limite.
- **C.** Una sessione nasce da un pacchetto che **apre** la conversazione e che una regola permette. Qui mancano tutte e due le cose.
- **D.** Il firewall decide da solo, con tabella e regole.

</details>

---

<a id="l73_3"></a>
## 73.3 Firewall di nuova generazione

Torniamo alla scatolina. Supponi che sia rimasta collegata. Non aspetta che qualcuno la chiami: è **lei** a chiamare un server su Internet, in HTTPS, porta 443. Dal punto di vista di un firewall con stato è una connessione aperta da dentro, verso una porta normalissima. **Passa.**

Indirizzi e porte non dicono **che cosa** c'è dentro la conversazione. Un **firewall di nuova generazione** (*Next-Generation Firewall*, **NGFW**) parte dalla tabella delle sessioni e aggiunge altri sguardi.

<a id="t-l73-02"></a>
**Tabella 73.2 · T-L73-02** · che cosa aggiunge un NGFW

| Funzione | La domanda a cui risponde | Esempio in officina |
| --- | --- | --- |
| **Riconoscimento delle applicazioni** | che programma è, a prescindere dalla porta? | un programma di controllo remoto che usa la 443 |
| **Utenti**, non solo indirizzi | chi sta usando quel PC? | l'amministrazione raggiunge la banca, gli stagionali no |
| **IPS** (*Intrusion Prevention System*) | il contenuto somiglia a un attacco noto? | un tentativo di sfruttare una falla del gestionale |
| **Reputazione e filtro degli indirizzi web** | il sito è noto come pericoloso? | il falso sito del provider di L53 |
| **Analisi dei file** | l'allegato scaricato è malware? | una «fattura» che è un programma |

Un **IDS** (*Intrusion Detection System*) **avvisa** soltanto; un **IPS** sta sulla strada del traffico e può anche **bloccare**.

**Quello che non vede.** Quasi tutto il traffico oggi è cifrato. Senza aprire la cifratura, il firewall riconosce la destinazione, il nome del sito quando è leggibile, la forma del traffico, ma non il contenuto. Alcune aziende attivano l'**ispezione TLS**: il firewall apre la connessione, la controlla e la richiude. È potente, e delicata: serve un certificato su ogni PC, alcune applicazioni smettono di funzionare, e si leggono dati personali, dalla posta alla salute. Va decisa con chi dirige l'azienda e con un consulente per la privacy, mai attivata «perché c'è la casella».

> **Nel mondo reale · Le firme scadono.** Riconoscere applicazioni, siti e attacchi richiede elenchi sempre aggiornati, e gli aggiornamenti di solito sono un **abbonamento**. Un NGFW con l'abbonamento scaduto torna a essere, più o meno, un firewall con stato. Nel preventivo conta il costo dei prossimi anni, non solo quello della scatola.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: che cosa c'è scritto nella tabella delle sessioni? Perché un firewall con stato non avrebbe fermato la scatolina?

---

<a id="l73_4"></a>
## 73.4 Il buttafuori alla presa: 802.1X sul cavo

Il firewall guarda il confine. Ma la scatolina è entrata dal **muro**. La port security le ha chiesto «che MAC hai?», una domanda a cui si può mentire. **802.1X** ne fa una migliore: «**chi sei?** Dimostralo».

Il meccanismo è quello che hai visto per il Wi-Fi in [51.5](L51_sicurezza_wifi.md#l51_5). Cambia una cosa sola: l'autenticatore adesso è lo **switch**.

<a id="t-l73-03"></a>
**Tabella 73.3 · T-L73-03** · i tre ruoli, sul cavo

| Ruolo | Nel Wi-Fi (L51) | Sul cavo |
| --- | --- | --- |
| Supplicant | il programma Wi-Fi del tablet | il servizio di autenticazione cablata del PC |
| Authenticator | `WLC-OFFICINA` | **`SW1-UFFICIO`**, porta per porta |
| Authentication server | `SRV-GESTIONE`, RADIUS | `SRV-GESTIONE`, RADIUS: lo stesso elenco di utenti |

Finché il server non risponde di sì, la porta lascia passare dal PC quasi soltanto i messaggi di autenticazione (EAPOL): niente DHCP, niente ARP, niente rete. Dopo il sì la porta si apre, e il server può anche dire **in quale VLAN** metterla, o quale ACL applicarle: la regola segue la persona, non la presa.

Ecco la risposta a **P-L73-02**: è la **B**. Staccando il cavo la porta va giù, e con lei l'autorizzazione. Il portatile dell'estraneo si ritrova davanti la stessa domanda del mattino: «chi sei?». Avere lo stesso MAC (**A**) non basta più, perché la prova è la credenziale. Non c'è nessuna violazione (**C**): quella è la port security, che conta i MAC. E la rete degli ospiti (**D**) è una scelta che si **può** configurare per chi non si autentica, non una cosa che succede sempre.

Un dettaglio conta, perché in officina il PC è attaccato **dietro il telefono**. Lì, staccando il PC, la porta dello switch resta su. Deve essere il telefono ad avvisare lo switch che il PC se n'è andato: i telefoni Cisco lo fanno, e anche alcuni di altri produttori, ma va provato con il proprio modello. Altrimenti la sessione resta aperta, e un MAC copiato la eredita.

> **Nel mondo reale · Un limite onesto.** 802.1X controlla l'**ingresso**. Chi si mette **in mezzo**, con un apparecchio trasparente fra il PC autenticato e la presa, può viaggiare «sotto» la sessione già aperta. La risposta completa esiste, si chiama **MACsec** (IEEE 802.1AE) e cifra il cavo fra PC e switch; richiede schede e switch adatti, e nelle reti piccole si vede di rado. Anche per questo la sicurezza si fa a strati ([53.6 in L53](L53_sicurezza_concetti.md#l53_6)).

<a id="q-l73-02"></a>
**Ferma e prova · Q-L73-02** · *scelta singola*

In 802.1X cablato, quale dispositivo parla **RADIUS** con il server?

- **A.** Il PC dell'utente.
- **B.** Il server DHCP.
- **C.** Il telefono IP.
- **D.** Lo switch.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il PC parla **EAPOL** con lo switch: non conosce nemmeno l'indirizzo del server.
- **B.** Il DHCP viene dopo, quando la porta è già aperta.
- **C.** Il telefono è un altro richiedente, non un tramite.
- **D.** Corretta: lo switch toglie i messaggi EAP da EAPOL e li mette dentro RADIUS, e viceversa.

</details>

---

<a id="l73_5"></a>
## 73.5 Chi non sa rispondere: MAB, e il coraggio di partire piano

Accendere 802.1X ovunque di lunedì mattina è un ottimo modo per fermare un'azienda. Stampanti, telecamere ed etichettatrici spesso non hanno un programma per rispondere, o nessuno l'ha mai configurato. Per loro c'è il **MAB** (*MAC Authentication Bypass*): se nessuno risponde a 802.1X, lo switch manda al server RADIUS il **MAC** del dispositivo, e il server controlla se è in elenco. Con i tempi di fabbrica lo switch aspetta circa un minuto e mezzo prima di arrendersi e provare il MAB: una stampante appena accesa può sembrare guasta, e sta solo aspettando.

Te ne sarai accorto: siamo tornati al MAC, che si copia. Il MAB **non è autenticazione vera**; è un'eccezione annotata. Il rimedio sta nel **che cosa** si concede: la stampante riconosciuta con il MAB finisce in una zona da cui può solo stampare. Chi si finge la stampante ottiene i permessi di una stampante.

Ecco la configurazione di prova che prepari con il tecnico, su **una sola** porta, la scrivania di Marta. AAA è già acceso da [54.6](L54_aaa.md#l54_6); il segreto è d'esempio, da sostituire. Lo stesso segreto va scritto sul server, dove `SW1-UFFICIO` (`192.168.10.226`) si registra come client RADIUS: finora c'era solo il controller Wi-Fi. Da quella porta togliete prima la port security: le guide dei Catalyst 9000 dicono che non è supportata insieme a 802.1X, che fa già il lavoro migliore.

```
SW1-UFFICIO(config)# radius server SRV-GESTIONE-R
SW1-UFFICIO(config-radius-server)# address ipv4 192.168.10.234 auth-port 1812 acct-port 1813
SW1-UFFICIO(config-radius-server)# key Esempio-Chiave-Lab-4
SW1-UFFICIO(config-radius-server)# exit
SW1-UFFICIO(config)# aaa group server radius ACCESSO-PORTE
SW1-UFFICIO(config-sg-radius)# server name SRV-GESTIONE-R
SW1-UFFICIO(config-sg-radius)# exit
SW1-UFFICIO(config)# aaa authentication dot1x default group ACCESSO-PORTE
SW1-UFFICIO(config)# aaa authorization network default group ACCESSO-PORTE
SW1-UFFICIO(config)# dot1x system-auth-control
SW1-UFFICIO(config)# interface GigabitEthernet1/0/1
SW1-UFFICIO(config-if)# switchport mode access
SW1-UFFICIO(config-if)# authentication host-mode multi-domain
SW1-UFFICIO(config-if)# authentication order dot1x mab
SW1-UFFICIO(config-if)# authentication priority dot1x mab
SW1-UFFICIO(config-if)# authentication open
SW1-UFFICIO(config-if)# mab
SW1-UFFICIO(config-if)# dot1x pae authenticator
SW1-UFFICIO(config-if)# authentication port-control auto
```

- `aaa authentication dot1x` e `aaa authorization network`: chi decide sulle porte è il gruppo RADIUS. La seconda riga serve ad accettare la VLAN o l'ACL mandate dal server.
- `dot1x system-auth-control` accende 802.1X su tutto lo switch; finché nessuna porta lo richiede, non cambia niente.
- `switchport mode access`: la porta dev'essere di accesso in modo esplicito. Se è rimasta in modo dinamico ([L28](L28_trunk.md#l28)), lo switch rifiuta 802.1X con un errore.
- `host-mode multi-domain`: sulla stessa presa un telefono (VLAN voce) **e** un PC (VLAN dati), come in [29.4 in L29](L29_bordo_rete.md#l29_4). Il server deve dire allo switch che il telefono è un telefono, con un attributo apposito: per Cisco è `device-traffic-class=voice`.
- `order dot1x mab`: prima la domanda vera, poi, se nessuno risponde, il MAC.
- `port-control auto` attiva il controllo sulla porta. Si scrive per ultima apposta: prima si prepara tutto, poi si chiude.
- **`authentication open`** è la riga della prudenza. La porta chiede le credenziali, registra la risposta, ma **lascia passare anche chi non si autentica**. Si chiama *monitor mode*: per qualche settimana guardi nei log chi sarebbe rimasto fuori, e sistemi. Solo dopo togli la riga. **Attenzione:** il limite di `multi-domain` (un telefono e un PC) vale anche adesso. Un dispositivo in più è una violazione, e lo switch può spegnere la porta. Può succedere anche con un solo PC dietro al telefono, se il server non dice che il telefono è un telefono: lo switch conta due PC. Se durante la prova vuoi evitarlo, c'è `authentication host-mode multi-auth`, che accetta più dispositivi e li autentica uno per uno.

```
SW1-UFFICIO# show authentication sessions interface GigabitEthernet1/0/1 details
            Interface:  GigabitEthernet1/0/1
          MAC Address:  001a.2b3c.4d5e
         IPv4 Address:  192.168.10.175
            User-Name:  marta
               Status:  Authorized
               Domain:  DATA
       Oper host mode:  multi-domain
…
Method status list:
      Method           State
      dot1x            Authc Success
```

Si legge: sulla porta c'è il PC di Marta, riconosciuto come `marta`, con 802.1X e non con il MAB.

Una domanda da farsi **prima** di chiudere: e se `SRV-GESTIONE` è spento? Senza server nessuno entra più, e al mattino l'ufficio resta fermo. Si decide in anticipo: un secondo server, oppure una regola di riserva che ammetta le porte in una VLAN prestabilita quando il server non risponde (la scriverai in [76.2](L76_mestiere.md#l76_2)).

> **Nel mondo reale · Due stili di comandi.** Sui Catalyst esistono due famiglie: quella qui sopra (`authentication …`, la più diffusa negli esempi) e una più recente, con `access-session …` e politiche a parte (*IBNS 2.0*). Fanno lo stesso mestiere. Guarda quale usa il tuo switch prima di copiare righe da una guida, e non mescolarle. In Packet Tracer 802.1X c'è solo in parte (alcuni switch, con pochi comandi) e non puoi contare su MAB: prendi questa configurazione come una lettura, da provare su uno switch vero.

<a id="q-l73-03"></a>
**Ferma e prova · Q-L73-03** · *scelta multipla (più risposte giuste)*

Hai acceso 802.1X con `authentication open` su venti porte. Quali affermazioni sono vere? Seleziona tutte le risposte corrette.

- **A.** Chi non si autentica oggi resta collegato lo stesso.
- **B.** Le porte sono già protette dagli estranei.
- **C.** Nei log puoi vedere quali dispositivi resterebbero fuori.
- **D.** Prima di togliere `authentication open` conviene sistemare stampanti e telecamere.
- **E.** Non serve nessun server RADIUS, perché tutti passano.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, D.**

- **A.** Corretta: è lo scopo della riga.
- **B.** No: è una fase di **osservazione**. La protezione comincia quando la riga sparisce.
- **C.** Corretta: gli esiti, positivi e negativi, vengono registrati.
- **D.** Corretta: altrimenti si fermano il giorno dopo.
- **E.** Il server serve eccome: è lui a dare gli esiti che vuoi osservare.

</details>

---

<a id="l73_6"></a>
## 73.6 Segmentare: che cosa può raggiungere chi è dentro

Terza domanda: e se la scatolina fosse entrata? La risposta dipende da quanto è divisa la rete.

Il traffico che entra ed esce dall'azienda si chiama, per come lo si disegna, **nord-sud**; quello fra dispositivi interni **est-ovest**. Le difese del confine vedono solo il primo. Un ransomware entra una volta sola, poi si muove di lato (*movimento laterale*), da un PC all'altro. **Segmentare** (*segmentation*) vuol dire rendere corto quel viaggio.

<a id="t-l73-04"></a>
**Tabella 73.4 · T-L73-04** · tre livelli di segmentazione

| Livello | Come si fa | Che cosa ferma | Limite |
| --- | --- | --- | --- |
| **Per reti** | VLAN + ACL sul router (L27, L55, L56) | il passaggio fra una rete e l'altra | dentro la stessa VLAN nessuno controlla |
| **Per zone** | firewall fra gruppi di reti | come sopra, con memoria e contenuto | il firewall deve stare sulla strada |
| **Per singolo dispositivo** (*microsegmentazione*) | regole per identità: etichette di gruppo assegnate da 802.1X, firewall su ogni PC, porte isolate | anche il vicino di scrivania | più regole da gestire; serve automazione |

Cominciamo dal buco di R-L73-03. La **VLAN 99** contiene switch, access point, controller Wi-Fi, `HV1`, `SRV-GESTIONE`. Da [L53](L53_sicurezza_concetti.md#l53_8) sai che il router instrada fra le VLAN tutto ciò che nessuno gli vieta: dal magazzino si può ancora bussare alla pagina web del controller, all'interfaccia dell'hypervisor, ai servizi di `SRV-GESTIONE`. SSH e SNMP degli apparati rispondono solo a chi devono; il resto è aperto.

<a id="es-l73-01"></a>
**Esempio svolto · ES-L73-01** · chiudere la rete di gestione

**Dove.** Le origini da fermare sono tante (magazzino, ufficio, officina, sedi), la destinazione è **una**. Invece di toccare ogni ACL d'ingresso, ne metti una sola **in uscita sulla `.99`**: ogni pacchetto che il router sta per consegnare alla gestione passa di lì.

**Che cosa deve continuare a passare.** Prima di scrivere un `deny`, si fa l'elenco.

1. Le **risposte** alle conversazioni aperte **dalla** gestione: l'SSH di Ansible verso la carrozzeria, gli aggiornamenti scaricati da `AUTOMAZIONE`, i ping di controllo del pannello. Le risposte **DNS** qui non servono: `AUTOMAZIONE` e `SRV-GESTIONE` chiedono i nomi a R1 (`.237`) e, di riserva, a R2 (`.238`), che stanno nella loro stessa rete; e un'ACL in uscita non controlla i pacchetti che il router genera da sé. Con un DNS esterno ci vorrebbe una riga in più, con la porta 53 come **origine**, perché `established` non vale per UDP.
2. Ciò che `R-CARROZZERIA` manda a `SRV-GESTIONE`: syslog, Trap SNMP, risposte SNMP, accessi TACACS+, copie della configurazione. Parla da `.242` sul collegamento punto-punto, oppure da `.246` quando subentra il tunnel di [59.6](L59_vpn_ipsec.md#l59_6). (Sul punto-punto questi pacchetti hanno già superato `CARROZZERIA-IN`, grazie alla riga 7 di [L65](L65_troubleshooting.md#ct-l65-03): qui incontrano una seconda porta.) Gli apparati di Rossi Gomme mandano le stesse cose dalla **loro** rete di gestione, `192.168.30.128/27` ([66.10](L66_progetto_finale.md#l66_10)); in più, i suoi due access point parlano con `WLC-OFFICINA` in **CAPWAP**, UDP 5246 e 5247 ([66.8](L66_progetto_finale.md#l66_8)).
3. Il traffico che **attraversa** la VLAN 99 senza fermarsi. Da [70.11](L70_bgp.md#l70_11), se cade la linea A, R1 manda il traffico verso Internet a R2 (`.238`) **proprio da qui**. La sua destinazione non è la gestione: è un sito qualunque.

Il terzo punto è la trappola. Un'ACL che finisse con «nega tutto» funzionerebbe per mesi, e il giorno del guasto terrebbe l'officina senza Internet **con** la seconda linea in perfetta salute. Il `deny` deve nominare la rete di gestione.

```
R1-OFFICINA(config)# ip access-list extended PROTEGGI-GESTIONE
R1-OFFICINA(config-ext-nacl)# 10 permit tcp any 192.168.10.224 0.0.0.15 established
R1-OFFICINA(config-ext-nacl)# 20 permit icmp any 192.168.10.224 0.0.0.15 echo-reply
R1-OFFICINA(config-ext-nacl)# 30 permit icmp any 192.168.10.224 0.0.0.15 unreachable
R1-OFFICINA(config-ext-nacl)# 40 permit icmp any 192.168.10.224 0.0.0.15 time-exceeded
R1-OFFICINA(config-ext-nacl)# 50 permit udp 192.168.10.240 0.0.0.7 host 192.168.10.234 eq syslog
R1-OFFICINA(config-ext-nacl)# 60 permit udp 192.168.10.240 0.0.0.7 host 192.168.10.234 eq snmptrap
R1-OFFICINA(config-ext-nacl)# 70 permit udp 192.168.10.240 0.0.0.7 eq snmp host 192.168.10.234
R1-OFFICINA(config-ext-nacl)# 80 permit tcp 192.168.10.240 0.0.0.7 host 192.168.10.234 eq tacacs
R1-OFFICINA(config-ext-nacl)# 90 permit tcp 192.168.10.240 0.0.0.7 host 192.168.10.234 eq 22
R1-OFFICINA(config-ext-nacl)# 100 permit udp 192.168.30.128 0.0.0.31 host 192.168.10.234 eq syslog
R1-OFFICINA(config-ext-nacl)# 110 permit udp 192.168.30.128 0.0.0.31 host 192.168.10.234 eq snmptrap
R1-OFFICINA(config-ext-nacl)# 120 permit udp 192.168.30.128 0.0.0.31 eq snmp host 192.168.10.234
R1-OFFICINA(config-ext-nacl)# 130 permit tcp 192.168.30.128 0.0.0.31 host 192.168.10.234 eq tacacs
R1-OFFICINA(config-ext-nacl)# 140 permit tcp 192.168.30.128 0.0.0.31 host 192.168.10.234 eq 22
R1-OFFICINA(config-ext-nacl)# 150 permit udp 192.168.30.128 0.0.0.31 host 192.168.10.232 range 5246 5247
R1-OFFICINA(config-ext-nacl)# 200 deny ip any 192.168.10.224 0.0.0.15 log
R1-OFFICINA(config-ext-nacl)# 210 permit ip any any
R1-OFFICINA(config-ext-nacl)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.99
R1-OFFICINA(config-subif)# ip access-group PROTEGGI-GESTIONE out
```

`192.168.10.240 0.0.0.7` va da `.240` a `.247`: i due piccoli collegamenti fra le sedi, dove abitano solo router. Il resto della carrozzeria, PC di Luca compreso, resta fuori. Le righe 100–140 ripetono le cinque precedenti per Rossi Gomme, la 150 tiene collegati i suoi access point. Alle righe 70 e 120 la porta 161 è di **origine**: sono le risposte alle domande del pannello.

**La prova**, pacchetto per pacchetto:

| Pacchetto | Riga | Esito |
| --- | --- | --- |
| tablet `.196` → pagina web di `HV1` `.233`, TCP 443 | 200 | scartato |
| PC dell'ufficio `.176` → controller Wi-Fi `.232`, TCP 443 | 200 | scartato |
| tablet `.196` → SNMP di `SW1-UFFICIO` `.226`, UDP 161 | 200 | scartato |
| PC di Luca `.130` → `SRV-GESTIONE` `.234`, TCP 443 | 200 | scartato |
| risposta di un tablet al ping di `SRV-GESTIONE` | 20 | passa |
| syslog di `R-CARROZZERIA`, anche dal tunnel | 50 | passa |
| accesso TACACS+ di `SW-GOMME` `192.168.30.130` | 130 | passa |
| `AP-GOMME1` `192.168.30.134` → controller, UDP 5246 | 150 | passa |
| ufficio → `203.0.113.80` via R2, linea A guasta | 210 | passa |

**Che cosa resta scoperto.** La riga 10 è `established`: un ACK falso passa ancora (R-L73-01). E un'ACL **in uscita** non vede i pacchetti diretti **al router**: per quelli restano `GESTIONE-VTY` e l'ACL 10 di SNMP. È una porta chiusa a chiave, non una cassaforte.

Lo stesso blocco va messo su **`R2-OFFICINA`**, che può diventare il gateway in ogni momento. Una quarta sede, un giorno, vorrà le sue righe. In IPv6 la rete di gestione è `2001:db8:4f2a:1050::/64`, e su R1 serve la gemella: risposte TCP (`established`) ed `echo-reply`; gli errori ICMPv6 `destination-unreachable`, `packet-too-big` e `time-exceeded`; poi `deny ipv6 any 2001:db8:4f2a:1050::/64 log` e `permit ipv6 any any`. Si applica con `ipv6 traffic-filter … out` ([56.8 in L56](L56_acl_estese.md#l56_8)).

**Il ragionamento in breve:** elenco di ciò che deve passare, risposte comprese; una sola ACL dove la destinazione è una sola; il `deny` nomina ciò che protegge, così non tocca il traffico di passaggio.

<a id="cg-l73-01"></a>
**Caso guidato · CG-L73-01** · la zona delle stampanti

Immagina di spostare la stampante in una VLAN tutta sua, la **70 STAMPANTI**, rete `192.168.11.96/29`. *(È un esercizio: in officina lo spostamento resta da fare.)* Completa.

1. Il gateway è il primo host, **____**; la stampante prende `.98`. La wildcard del /29 è **____**.
2. I PC dell'ufficio (`192.168.10.160/27`) devono stampare sulla porta TCP 9100. In uscita verso la VLAN 70 scrivi: `permit tcp 192.168.10.160 ____ host 192.168.11.98 eq ____`.
3. La stampante non deve **aprire** nessuna conversazione. In ingresso dalla VLAN 70 scrivi una riga sola: `permit tcp host 192.168.11.98 eq 9100 192.168.10.160 0.0.0.31 ____`.
4. Se la scatolina si finge la stampante e chiama un server su Internet in HTTPS, che cosa succede? **____**.

<details>
<summary>Riscontro</summary>

1. **`192.168.11.97`**; wildcard **`0.0.0.7`** (blocco da .96 a .103).
2. **`0.0.0.31`**, porta **`9100`**.
3. **`established`**: solo risposte a connessioni già aperte dall'ufficio.
4. **Viene scartata** dal `deny` implicito: verso Internet la stampante non ha nessun permesso. Copiare il MAC non le serve più a molto.

Se la stampante prende l'indirizzo dal DHCP o si controlla con SNMP, servono altre righe: ecco perché prima si fa l'elenco.

</details>

---

<a id="l73_7"></a>
## 73.7 Zero trust: non fidarsi del posto

Per anni le reti sono state castelli: muro spesso fuori, fiducia dentro. Marta che lavora da casa, i servizi che stanno nel cloud, la scatolina dietro la stampante: «dentro» non vuol dire più «amico».

**Zero trust** («fiducia zero») è un modo di progettare che parte da qui. Il documento di riferimento, pubblicato nel 2020 dal NIST, l'istituto americano degli standard (SP 800-207), si può riassumere così:

- il **posto** da cui arrivi non ti dà nessun diritto: ogni accesso si verifica, anche dall'ufficio;
- si concede l'accesso a **una risorsa**, non a una rete, con il **minimo** dei permessi ([53.6](L53_sicurezza_concetti.md#l53_6));
- la decisione considera **chi** chiede, con **quale dispositivo**, in che stato (aggiornato?), in che momento;
- non si decide una volta per tutte: la fiducia scade, e si continua a **osservare**.

Lo schema ha due pezzi. Un **punto di decisione** (*policy decision point*), che conosce le regole; e molti **punti di applicazione** (*policy enforcement point*), che aprono e chiudono. Ti ricorda qualcosa? In 802.1X il server RADIUS decide e lo switch applica: è lo stesso disegno, limitato alla presa.

<a id="f-l73-02"></a>
**Figura 73.2**

![Nel modello a castello un dispositivo estraneo, superato il muro, raggiunge tutto. Nel modello zero trust ogni risorsa ha un punto di controllo che chiede a un centro di decisione chi è l'utente, con quale dispositivo e che cosa gli serve; l'estraneo si ferma al primo.](../figure/L73/F-L73-02.svg)

A sinistra il castello: un muro solo, e dentro tutti si fidano. A destra lo zero trust: ogni risorsa ha la sua porta, e ogni porta chiede a chi decide.

> **Errore tipico · «Compriamo lo zero trust».** Non è un prodotto, e nemmeno un interruttore. È una direzione. L'MFA sulla posta (L53), gli account personali sul Wi-Fi (L51), il consulente con la sua utenza a scadenza (L54) sono già passi in quella direzione. Diffida di chi te lo vende in una scatola sola.

---

<a id="l73_8"></a>
## 73.8 La decisione di Marta

Davanti alla busta con la scatolina, tu, Marta e il tecnico mettete tutto in ordine di **rischio e costo**.

<a id="t-l73-05"></a>
**Tabella 73.5 · T-L73-05** · il piano dell'officina

| Che cosa | Perché | Quando |
| --- | --- | --- |
| Chi entra si registra, e nessuno tocca apparati senza una conferma per telefono alla sua ditta, al numero che abbiamo **noi** | è bastata una giacca | da oggi, costo zero |
| `PROTEGGI-GESTIONE` su R1 e R2, più la gemella IPv6 su R1 | rete di gestione aperta | stasera |
| `INTERNET-IN-V6` su R1, in ingresso dalla linea A | in IPv6 oggi entra tutto | stasera |
| Firewall a zone su R1 (IPv4 **e IPv6**) e su R2 (IPv4) | da fuori devono entrare solo le risposte | il primo sabato possibile, con un piano |
| 802.1X in *monitor mode* sulla scrivania di Marta, poi sulle altre | prese nel muro | subito la prova; la chiusura dopo qualche settimana di log |
| NGFW in coppia | applicazioni e contenuti | preventivo, si decide con il bilancio |

**Il filtro IPv6 di stasera.** È il lavoro lasciato aperto in [66.9](L66_progetto_finale.md#l66_9). In IPv4 il PAT nasconde i PC, per caso; in IPv6 non li nasconde niente, e `INTERNET-IN` guarda solo IPv4. In attesa del firewall, tre righe:

```
R1-OFFICINA(config)# ipv6 access-list INTERNET-IN-V6
R1-OFFICINA(config-ipv6-acl)# permit icmp any any
R1-OFFICINA(config-ipv6-acl)# permit tcp any any established
R1-OFFICINA(config-ipv6-acl)# permit udp any any gt 1023
R1-OFFICINA(config-ipv6-acl)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/0
R1-OFFICINA(config-if)# ipv6 traffic-filter INTERNET-IN-V6 in
```

La prima riga serve al Neighbor Discovery con il provider e ai messaggi *packet too big*. Le altre due ammettono le risposte, come sa farlo un filtro senza memoria: un ACK falso, o un UDP verso una porta alta, entra ancora. Le connessioni TCP nuove da fuori, invece, si fermano al `deny` implicito. Su R2 non serve: non ha IPv6.

Osserva l'ordine del piano: la prima difesa è una regola per le persone, l'ultima è quella che costa di più. Il firewall a zone va preparato con calma, perché **ogni** interfaccia deve avere la sua zona, compresi i due tunnel e il collegamento con la carrozzeria: quella dimenticata smette di parlare con le altre. E la chiusura di 802.1X è un cambiamento che tocca tutti: la ritroverai in [L76](L76_mestiere.md#l76).

<a id="ct-l73-01"></a>
**Caso tuo · CT-L73-01** · l'ambulatorio Lari

*(Caso inventato.)* Un ambulatorio ha una sola rete: PC della segreteria, un ecografo con un sistema vecchio che nessuno può aggiornare, il Wi-Fi dei pazienti, un server con le cartelle cliniche. Verso Internet c'è un router con il solo PAT. I soldi bastano per **due** interventi quest'anno. Le proposte: (a) un NGFW molto costoso, lasciando la rete unica; (b) VLAN e regole fra pazienti, segreteria, ecografo e server; (c) 802.1X in modalità chiusa da lunedì, su tutte le porte; (d) un firewall con stato, anche per IPv6.

1. Quali due scegli, e perché?
2. Che cosa dici di (c)?
3. L'ecografo non si può aggiornare. Come lo proteggi?

<details>
<summary>Soluzione</summary>

1. **(b) e (d).** Oggi il telefono di un paziente può bussare al server delle cartelle cliniche: è il rischio più grande, e si riduce dividendo la rete. Il firewall con stato mette una politica vera al confine, dove adesso c'è solo l'effetto collaterale del PAT (e niente, per IPv6). L'NGFW (a) al confine di una rete unica non vede il traffico fra i pazienti e il server: i soldi andrebbero dove quel traffico non passa.
2. L'idea è buona, il **modo** no: accesa chiusa di lunedì ferma l'ecografo, la stampante e chissà che altro. Si comincia in *monitor mode*, con l'elenco dei dispositivi per il MAB.
3. Con la **segmentazione**: una VLAN sua, da cui raggiunge solo il server delle immagini, su una porta sola; nessuna uscita su Internet; nessuno che lo chiami tranne chi serve. Quando non puoi correggere la vulnerabilità, riduci chi può raggiungerla.

</details>

---

<a id="l73_9"></a>
## 73.9 Laboratorio: senza memoria, con memoria

<a id="a-l73-01"></a>
**Attività · A-L73-01** · da `established` a un firewall a zone

Usa `L73_firewall_zone.pkt`, oppure costruisci: un router **1941** chiamato `R-LAB`; su G0/0 uno switch 2960 con il PC `192.168.10.175/27` (gateway `.161`); su G0/1 un **Server-PT** `ESTERNO` `198.51.100.38/30` (gateway `.37`), con HTTP attivo. G0/0 ha `192.168.10.161/27`, G0/1 ha `198.51.100.37/30`. Niente NAT: qui interessa solo il filtro.

1. **Aperto.** Dal PC: ping e pagina web di `198.51.100.38`. Da `ESTERNO`: ping a `192.168.10.175`. Annota i tre esiti.
2. **Senza memoria.** Su `R-LAB`:

```
R-LAB(config)# access-list 120 permit tcp any any established
R-LAB(config)# interface GigabitEthernet0/1
R-LAB(config-if)# ip access-group 120 in
```

   Ripeti le tre prove. Quale smette di funzionare che **non** volevi fermare?
3. **Pulizia e licenza.** Togli l'ACL dall'interfaccia (`no ip access-group 120 in`). Attiva la licenza di sicurezza: `license boot module c1900 technology-package securityk9`, accetta, salva, `reload`.
4. **Con memoria.**

```
R-LAB(config)# zone security DENTRO
R-LAB(config-sec-zone)# exit
R-LAB(config)# zone security FUORI
R-LAB(config-sec-zone)# exit
R-LAB(config)# access-list 101 permit ip 192.168.10.160 0.0.0.31 any
R-LAB(config)# class-map type inspect match-all DA-DENTRO
R-LAB(config-cmap)# match access-group 101
R-LAB(config-cmap)# exit
R-LAB(config)# policy-map type inspect REGOLE-USCITA
R-LAB(config-pmap)# class type inspect DA-DENTRO
R-LAB(config-pmap-c)# inspect
R-LAB(config-pmap-c)# exit
R-LAB(config-pmap)# exit
R-LAB(config)# zone-pair security DENTRO-FUORI source DENTRO destination FUORI
R-LAB(config-sec-zone-pair)# service-policy type inspect REGOLE-USCITA
R-LAB(config-sec-zone-pair)# exit
R-LAB(config)# interface GigabitEthernet0/0
R-LAB(config-if)# zone-member security DENTRO
R-LAB(config-if)# interface GigabitEthernet0/1
R-LAB(config-if)# zone-member security FUORI
```

5. Ripeti le tre prove. Poi scrivi sul router, **senza** premere Invio, `show policy-map type inspect zone-pair sessions`; ricarica la pagina dal PC e premi subito Invio.

<details>
<summary>Che cosa aspettarsi</summary>

- **Passo 1:** tutti e tre riescono.
- **Passo 2:** la pagina web **si apre** (le risposte TCP hanno l'ACK). Il ping da `ESTERNO` fallisce, come volevi. Ma fallisce anche il **ping del PC verso fuori**: la richiesta esce, la risposta è ICMP, e nessuna riga la ammette. Lo stesso succederebbe al DNS su UDP. Il filtro senza memoria costringe ad aggiungere righe a mano, una per ogni tipo di risposta.
- **Passo 4:** dopo `inspect` può comparire un avviso: nessun protocollo specificato, quindi verranno ispezionati tutti. Va bene così.
- **Passo 5:** ping e web del PC **funzionano**, il ping da `ESTERNO` **no**. Nessuno ha scritto una regola di ritorno. L'elenco delle sessioni mostra indirizzi e porte della conversazione; se quando guardi la sessione è già finita, l'elenco è vuoto: ripeti più in fretta.

Prova in più: da `ESTERNO` fai ping a `198.51.100.37`, l'indirizzo **del router**. Risponde: è la zona `self`, permessa per impostazione predefinita. Se dopo il passo 4 non passa più niente, controlla che **tutte e due** le interfacce abbiano la zona.

</details>

<a id="a-l73-02"></a>
**Attività · A-L73-02** · variante senza istruzioni: una porta verso l'interno

Aggiungi dentro un Server-PT `192.168.10.170` con HTTP. Da `ESTERNO` si deve aprire la sua pagina web, e nient'altro: niente ping, nessun accesso al PC. Non toccare la coppia di zone esistente.

<details>
<summary>Che cosa aspettarsi</summary>

Serve una seconda coppia, nel verso opposto, con la sua politica:

```
access-list 102 permit tcp any host 192.168.10.170 eq 80
class-map type inspect match-all VERSO-WEB
 match access-group 102
policy-map type inspect REGOLE-INGRESSO
 class type inspect VERSO-WEB
  inspect
zone-pair security FUORI-DENTRO source FUORI destination DENTRO
 service-policy type inspect REGOLE-INGRESSO
```

Le coppie di zone hanno **un verso**: quella di prima non dice niente sul traffico che nasce fuori. In una rete vera il server pubblico starebbe in una terza zona, la **DMZ** (*demilitarized zone*): se viene violato, l'attaccante non è ancora «dentro».

</details>

---

<a id="l73_10"></a>
## 73.10 Spiegalo con parole tue

<a id="e-l73-01"></a>
**Spiegalo con parole tue · E-L73-01** · *risposta aperta*

Il cugino di Marta commenta: «Con un firewall buono la scatolina non entrava». Rispondigli in 6–8 righe. Usa le parole presa, identità, sessione e segmentazione.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- fa notare che la scatolina è entrata dalla **presa**, non da Internet;
- spiega che, una volta dentro, avrebbe aperto lei la **sessione** verso l'esterno, e un firewall con stato l'avrebbe vista come normale;
- indica chi ferma alla presa: un controllo dell'**identità** (802.1X);
- aggiunge la **segmentazione**, che limita i danni se qualcosa passa.

**Esempio:** «Il firewall sta al confine con Internet, ma quella scatola è arrivata a piedi, e si è attaccata alla presa dietro la stampante. Da lì avrebbe chiamato fuori lei: per il firewall è una sessione aperta da dentro, come quando apri un sito. Uno più furbo forse se ne accorge, forse no. Quello che serve è chiedere l'identità a chi si attacca alla presa, prima di dargli la rete. E siccome nessun controllo è perfetto, dividiamo la rete in zone, cioè facciamo segmentazione: chi si finge una stampante può fare solo quello che fa una stampante. Il firewall resta utile, ma è uno strato, non il recinto intero.»

</details>

---

<a id="l73_r2"></a>
## Riepilogo

- **Stateless:** un'ACL giudica ogni pacchetto da solo. **Stateful:** il firewall registra le sessioni e lascia rientrare ciò che vi corrisponde, TCP, UDP e ICMP. Nega ciò che nessuno ha chiesto.
- Il **NAT** non è un firewall, e con IPv6 non c'è.
- **ZBF** su IOS XE: zone, coppie di zone con un verso, `inspect`. Fra zone senza politica si scarta; `self` è permessa per impostazione predefinita.
- **NGFW:** applicazioni, utenti, IPS, reputazione, file. Senza ispezione TLS non legge il contenuto cifrato. Ha un costo annuale.
- **802.1X cablato:** PC (EAPOL) → switch → RADIUS. La porta si apre dopo il sì; staccato il cavo, si ricomincia. **MAB** per chi non sa rispondere: è un'eccezione, va accompagnata da pochi permessi.
- `authentication open` (*monitor mode*): prima si osserva, poi si chiude.
- **Segmentare** accorcia il movimento laterale. Il `deny` nomina ciò che protegge: così non tocca il traffico di passaggio.
- **Zero trust:** nessun diritto dal posto in cui sei; accesso alla singola risorsa, minimo, verificato, osservato. Non è un prodotto.

---

<a id="l73_v"></a>
## 73.11 Verifica della lezione

Dieci domande; le ultime tre ripassano L58, L55 e L45. Annota la sicurezza, poi controlla nel paragrafo 73.12.

<a id="v-l73-01"></a>
### V-L73-01 · scelta singola

Che cosa distingue un firewall con stato da un'ACL estesa?

- **A.** Controlla anche le porte, non solo gli indirizzi.
- **B.** Si può applicare in ingresso e in uscita.
- **C.** Cifra il traffico che lascia passare.
- **D.** Ricorda le conversazioni aperte e le usa per decidere.

<a id="v-l73-02"></a>
### V-L73-02 · scenario

Un firewall con stato ha la sola regola «da dentro a fuori, permetti». Per ciascun pacchetto scrivi se passa: (a) la risposta DNS (UDP 53) a una domanda fatta un attimo fa da un PC interno; (b) un SYN da Internet verso un PC interno; (c) la risposta a un ping lanciato da dentro; (d) un segmento TCP con FIN e ACK da un indirizzo mai contattato.

<a id="v-l73-03"></a>
### V-L73-03 · riordino

Metti in ordine ciò che succede quando un PC si collega a una porta con 802.1X.

- **A.** Il server RADIUS risponde che l'utente è ammesso.
- **B.** Il PC chiede un indirizzo con il DHCP.
- **C.** Lo switch chiede l'identità, e il PC risponde con EAPOL.
- **D.** Il collegamento sale, ma la porta non inoltra traffico normale.
- **E.** Lo switch apre la porta nella VLAN indicata.

<a id="v-l73-04"></a>
### V-L73-04 · scelta singola

Una telecamera non supporta 802.1X. Quale soluzione è la più sensata?

- **A.** Spegnere 802.1X su tutto lo switch.
- **B.** Riconoscerla con il MAB e metterla in una rete da cui raggiunge solo il videoregistratore.
- **C.** Riconoscerla con il MAB e lasciarla nella VLAN dell'ufficio.
- **D.** Darle il nome utente e la password di Marta.

<a id="v-l73-05"></a>
### V-L73-05 · trova l'errore

Per proteggere la gestione, un collega applica in uscita sulla `.99` di R1 questa ACL. Tutto sembra a posto, finché un giorno cade la linea del provider A e l'officina resta senza Internet, nonostante la seconda linea su R2. Qual è l'errore?

```
ip access-list extended GESTIONE-OUT
 10 permit tcp any 192.168.10.224 0.0.0.15 established
 20 permit icmp any 192.168.10.224 0.0.0.15 echo-reply
 30 deny ip any any log
```

<a id="v-l73-06"></a>
### V-L73-06 · vero o falso, con motivazione

«Un NGFW riconosce sempre il contenuto di una connessione HTTPS, perché lavora fino al livello di applicazione.»

<a id="v-l73-07"></a>
### V-L73-07 · risposta aperta

Quali sono le due idee centrali dello zero trust, e in che senso 802.1X ne è un piccolo esempio?

<a id="v-l73-08"></a>
### V-L73-08 · ripasso L58 · scelta singola

La scatolina manda ARP falsi, fingendosi il gateway, da una porta non fidata della VLAN 10. Quale difesa li scarta?

- **A.** BPDU Guard
- **B.** RA guard
- **C.** DAI
- **D.** storm control

<a id="v-l73-09"></a>
### V-L73-09 · ripasso L55 · calcolo

Quale wildcard sceglie esattamente gli indirizzi da `192.168.10.240` a `192.168.10.247`? E da `192.168.11.64` a `192.168.11.95`?

<a id="v-l73-10"></a>
### V-L73-10 · ripasso L45 · scelta singola

Da Internet arriva un pacchetto TCP verso l'indirizzo pubblico di R1, porta 50123. Nella tabella NAT non c'è nessuna riga per quella porta. Dove finisce?

- **A.** Al PC che ha navigato per ultimo.
- **B.** A tutti i PC, e ognuno decide.
- **C.** A nessun PC interno: il router non sa a chi tradurlo.
- **D.** Al server del gestionale, che è sempre acceso.

---

<a id="l73_s"></a>
## 73.12 Soluzioni ragionate

<a id="s-v-l73-01"></a>
### Soluzione V-L73-01

**Risposta corretta: D.**

- **A.** Le porte le controlla anche un'ACL estesa (L56).
- **B.** Anche un'ACL si applica nei due versi.
- **C.** Cifrare è il mestiere delle VPN.
- **D.** Corretta: la tabella delle sessioni è la differenza.

Rileggi [73.2](#l73_2).

<a id="s-v-l73-02"></a>
### Soluzione V-L73-02

(a) **Passa**: la domanda ha creato una sessione UDP. (b) **Scartato**: apre una conversazione da fuori, e nessuna regola lo ammette. (c) **Passa**: anche i ping hanno la loro riga in tabella. (d) **Scartato**: ha l'ACK, ma nessuna sessione. Con `established` in un'ACL sarebbe passato. Rileggi [73.2](#l73_2).

<a id="s-v-l73-03"></a>
### Soluzione V-L73-03

**Ordine corretto: D, C, A, E, B.**

Il DHCP viene per ultimo: prima del sì il PC scambia con lo switch solo messaggi di autenticazione. Rileggi [73.4](#l73_4).

<a id="s-v-l73-04"></a>
### Soluzione V-L73-04

**Risposta corretta: B.**

- **A.** Per un dispositivo si toglie la protezione a tutti.
- **B.** Corretta: il MAC si copia, quindi chi lo copia deve ottenere pochissimo.
- **C.** Chi imita la telecamera si ritrova in ufficio: il MAB senza segmentazione vale poco.
- **D.** La telecamera non parla 802.1X, quindi le credenziali non saprebbe usarle; e le credenziali di una persona non si danno a un oggetto.

Rileggi [73.5](#l73_5).

<a id="s-v-l73-05"></a>
### Soluzione V-L73-05

L'ultima riga nega **tutto**, non solo ciò che va verso la gestione. Quando cade la linea A, R1 manda il traffico verso Internet a R2 attraverso la VLAN 99: esce dalla `.99`, non è diretto alla gestione e finisce nel `deny`. Correzione: `30 deny ip any 192.168.10.224 0.0.0.15 log` e `40 permit ip any any`. (Mancano anche i permessi per i log e gli accessi della carrozzeria.) La lezione più generale: un'ACL si prova **anche** nello scenario di guasto. Rileggi [ES-L73-01](#es-l73-01).

<a id="s-v-l73-06"></a>
### Soluzione V-L73-06

**Falso.** Il contenuto HTTPS è cifrato. Senza ispezione TLS il firewall usa indizi: destinazione, nome del sito quando è leggibile, forma del traffico. L'ispezione TLS lo legge, ma richiede un certificato su ogni PC, rompe alcune applicazioni e pone questioni di riservatezza. Rileggi [73.3](#l73_3).

<a id="s-v-l73-07"></a>
### Soluzione V-L73-07

Una risposta buona dice, con parole proprie: (1) il **posto** in cui ti trovi non ti rende fidato, e ogni accesso va verificato; (2) si concede il **minimo**, alla singola risorsa, e si continua a controllare. In 802.1X essere fisicamente dentro l'ufficio non basta: il server decide in base all'identità, lo switch applica. È limitato, perché controlla la presa, non ogni applicazione. Rileggi [73.7](#l73_7).

<a id="s-v-l73-08"></a>
### Soluzione V-L73-08

**Risposta corretta: C.**

- **A.** BPDU Guard reagisce agli switch abusivi, cioè ai messaggi di Spanning Tree.
- **B.** RA guard protegge dai falsi router IPv6.
- **C.** Corretta: la *Dynamic ARP Inspection* confronta gli ARP delle porte non fidate con il registro dei binding e con l'elenco degli statici.
- **D.** Lo storm control limita la quantità di broadcast, non controlla se un ARP è vero.

Rileggi [58.6 in L58](L58_snooping_dai.md#l58_6).

<a id="s-v-l73-09"></a>
### Soluzione V-L73-09

Da `.240` a `.247` sono 8 indirizzi: `192.168.10.240` con wildcard **`0.0.0.7`**. Da `.64` a `.95` sono 32: `192.168.11.64` con wildcard **`0.0.0.31`**. L'ultimo ottetto della wildcard è il numero di indirizzi del blocco meno uno. Rileggi [55.3 in L55](L55_acl_standard.md#l55_3).

<a id="s-v-l73-10"></a>
### Soluzione V-L73-10

**Risposta corretta: C.**

- **A.** Il router non indovina: segue la tabella.
- **B.** Nessun broadcast: l'indirizzo è quello del router.
- **C.** Corretta: senza traduzione il pacchetto resta un pacchetto per il router, che non ha nessun servizio su quella porta. Protegge per effetto collaterale, non per scelta.
- **D.** Succederebbe solo con una traduzione statica verso quel server, e qui non c'è.

Rileggi [45.6 in L45](L45_nat.md#l45_6).

---

<a id="l73_k"></a>
## 73.13 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L73-01 | Stateless e stateful? | Ogni pacchetto da solo; oppure confronto con la tabella delle sessioni |
| K-L73-02 | Perché il NAT non è un firewall? | Blocca per effetto collaterale, non per una politica; con IPv6 non c'è |
| K-L73-03 | ZBF: che cosa succede fra due zone senza politica? | Il traffico è scartato |
| K-L73-04 | Che cosa aggiunge un NGFW? | Applicazioni, utenti, IPS, reputazione dei siti, analisi dei file |
| K-L73-05 | IDS e IPS? | L'IDS avvisa; l'IPS sta sulla strada e può bloccare |
| K-L73-06 | 802.1X cablato: chi è l'autenticatore? | Lo switch; decide il server RADIUS |
| K-L73-07 | Che cos'è il MAB, e qual è il suo limite? | Riconoscere un dispositivo dal MAC; il MAC si copia, quindi pochi permessi |
| K-L73-08 | A che cosa serve `authentication open`? | Osservare chi resterebbe fuori, senza bloccare chi non si autentica |
| K-L73-09 | Traffico nord-sud ed est-ovest? | Verso e da Internet; fra dispositivi interni |
| K-L73-10 | Zero trust in una frase? | Il posto non dà fiducia: ogni accesso si verifica, minimo e per singola risorsa |

---

<a id="l73_f"></a>
## Fonti della lezione

- S. Rose e altri, *Zero Trust Architecture*, NIST SP 800-207, agosto 2020 (consultata in sintesi il 20/12/2026).
- Cisco, *Security and VPN Configuration Guide, Cisco IOS XE 17.x*, capitolo «Zone-Based Policy Firewalls» (zone, coppie di zone, zona `self`, scarto predefinito) (consultata in sintesi il 20/12/2026).
- Cisco, *Security Configuration Guide, Catalyst 9200, IOS XE 17.9.x*, «Configuring IEEE 802.1x Port-Based Authentication»; documento 220919, *Troubleshoot Dot1x on Catalyst 9000 Series Switches* (forma dei comandi e di `show authentication sessions`). La frase «Port security is not supported with IEEE 802.1x» è nella guida del Catalyst 9300, IOS XE 17.10 (consultata il 22/12/2026).
- Cisco, *IEEE 802.1X Open Authentication* (il limite dell'*host mode* resta valido con `authentication open`): <https://www.cisco.com/en/US/docs/ios-xml/ios/sec_usr_8021x/configuration/15-2mt/sec-ieee-open-auth.html>; Cisco, *MAC Authentication Bypass Deployment Guide* (in *multi-domain* un MAC in più è una violazione): <https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Security/TrustSec_1-99/MAB/MAB_Dep_Guide.html>.
- Cisco, *IP Telephony for 802.1X Design Guide* (il telefono avvisa lo switch quando il PC si stacca): <https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Security/TrustSec_1-99/IP_Tele/IP_Telephony_DIG.html>.
- Cisco, *Zone-Based Firewall Troubleshooting*, documento 109479 (avviso dopo `inspect` senza protocolli): <https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/109479-zbf-vpn-traffic.html>.
- IEEE Std 802.1X-2020 (accesso alla rete basato sulla porta); IEEE Std 802.1AE-2018 (MACsec).
- Cisco Networking Academy, attività Packet Tracer *Configuring a Zone-Based Policy Firewall (ZPF)*, dai corsi di sicurezza su netacad.com: gli stessi comandi di A-L73-01, sullo stesso modello di router (non riscontrato). Cisco Packet Tracer, guida in linea, https://tutorials.ptnetacad.net/help/default/model_layer3IP.htm (zona `self`).
- Cisco Networking Academy, guida in linea di Packet Tracer, [elenco dei comandi del 2960](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): forma minima di 802.1X, senza MAB (versione 9.2, consultata il 22/12/2026). La configurazione di 73.4 e 73.5 non è stata provata su un apparato vero.

Gli output sono ricostruiti sulla configurazione mostrata e abbreviati. L'ambulatorio Lari, la scatolina, il falso tecnico e il MAC `02a1.7c44.9e10` sono inventati.

---

[← Lezione 72 · SD-WAN e sedi moderne](L72_sdwan.md) · [Indice](../README.md#indice) · [Lezione 74 · Automazione con Python e API →](L74_python_api.md)
