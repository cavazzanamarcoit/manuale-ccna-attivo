<a id="l51"></a>
# Lezione 51 · Sicurezza Wi-Fi

*Parte VII · Senza fili*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratorio compreso. La pausa naturale è dopo il paragrafo 51.4. |
| **Ti serve** | Quaderno e Packet Tracer, con il file finale del laboratorio di L50. |
| **Prima di questa lezione** | [L49 Onde radio e Wi-Fi](L49_wifi_radio.md) (SSID, associazione) e [L50 Architetture wireless](L50_architetture_wireless.md) (controller, WLAN e VLAN). |
| **Esame CCNA v2.0** | 1.5.c: descrivere i protocolli di sicurezza del Wi-Fi. Serve anche per 1.6 (i parametri di sicurezza sui client, L52). |

**Alla fine di questa lezione saprai:**

1. spiegare perché il Wi-Fi ha bisogno di **autenticazione**, **cifratura** e **integrità**;
2. riconoscere **WEP**, **WPA**, **WPA2** e **WPA3**, con i loro algoritmi (**RC4**, **TKIP**, **AES-CCMP**, **SAE**), e dire quali non si usano più;
3. scegliere fra **Personal** (una password per tutti) ed **Enterprise** (un'identità per ciascuno);
4. descrivere i tre ruoli di **802.1X**, il compito di **EAP** e quello del server **RADIUS**;
5. spiegare che cosa aggiunge **WPA3**: SAE, **PMF** obbligatorio, e **Enhanced Open** per le reti senza password;
6. configurare in Packet Tracer una WLAN **WPA2-Enterprise** con un server RADIUS.

---

<a id="l51_1"></a>
## 51.1 Il problema di oggi: la password del Wi-Fi sul cartello

Gli access point sono al loro posto, le due reti funzionano. Marta arriva con un cartello già stampato, da appendere in sala d'attesa.

> **Wi-Fi per i nostri clienti**
> Rete: `Rossi-Clienti` · Password: …

«Così non devo dettarla a tutti. Va bene, no?» Poi aggiunge: «E per noi la stessa cosa: una password sola per i dipendenti, la scrivo sulla bacheca dello spogliatoio».

Sono **due domande diverse**. Nel primo caso la password è pubblica apposta: conta che cosa può fare chi la conosce. Nel secondo, dietro la password c'è il gestionale. E c'è un dettaglio a cui Marta non ha pensato: un ragazzo stagionale ha appena finito il contratto, e la password del Wi-Fi provvisorio dei tablet, quello dell'access point in ufficio, ce l'ha ancora nel telefono.

<a id="l51_p"></a>
### Prova a indovinare

<a id="p-l51-01"></a>
**Prova a indovinare · P-L51-01** · *previsione*

La rete dei clienti usa **WPA2-Personal**, con la password sul cartello. Un cliente curioso, seduto in sala, registra con il portatile tutto ciò che passa nell'aria. Che cosa può fare, al massimo, con il traffico degli altri clienti?

- **A.** Niente: la rete ha una password, quindi è cifrata.
- **B.** Può decifrare i frame di un altro cliente, se ne ha registrato anche il momento del collegamento.
- **C.** Può entrare nella rete dei dipendenti.
- **D.** Può cambiare la password della rete.

<a id="p-l51-02"></a>
**Prova a indovinare · P-L51-02** · *previsione*

I dipendenti usano tutti la stessa password del Wi-Fi. Il ragazzo stagionale ha finito il contratto. Che cosa bisogna fare perché non possa più collegarsi?

- **A.** Cancellare il suo account.
- **B.** Nascondere il nome della rete.
- **C.** Niente: la password vale solo sul telefono su cui è stata scritta.
- **D.** Cambiare la password e reinserirla su tutti i dispositivi di tutti.

Le risposte arriveranno tutte e due nel paragrafo 51.4.

<a id="l51_r"></a>
### Cosa ti serve già sapere

<a id="r-l51-01"></a>
**Controllo lampo · R-L51-01**

Quando il telefono di un cliente trasmette, chi può ricevere quelle onde?

<details>
<summary>Riscontro</summary>

**Chiunque sia abbastanza vicino** e ascolti lo stesso canale: l'aria è un mezzo condiviso, come l'hub. Rileggi [49.7 in L49](L49_wifi_radio.md#l49_7).

</details>

<a id="r-l51-02"></a>
**Controllo lampo · R-L51-02**

In un'architettura con controller, chi si occupa dell'autenticazione dei client: l'AP leggero o il controller?

<details>
<summary>Riscontro</summary>

Il **controller**. L'AP cura la parte radio, cifratura dei frame compresa. Rileggi [50.3 in L50](L50_architetture_wireless.md#l50_3).

</details>

<a id="r-l51-03"></a>
**Controllo lampo · R-L51-03**

Che cosa identifica una porta UDP di destinazione?

<details>
<summary>Riscontro</summary>

Il **servizio** (il programma) a cui consegnare il messaggio sul computer di destinazione. Rileggi [22.2 in L22](L22_tcp_udp.md#l22_2). Oggi incontrerai le porte 1812 e 1813.

</details>

---

<a id="l51_2"></a>
## 51.2 Che cosa deve fare una rete senza fili sicura

Su una rete cablata, per ascoltare il traffico bisogna almeno entrare nell'edificio. Le onde radio invece attraversano i muri: nel parcheggio dell'officina il segnale di AP3 si riceve benissimo. Una rete senza fili deve quindi risolvere tre problemi.

- **Autenticazione** (*authentication*): **chi sei?** Far entrare solo chi ne ha diritto. E, nell'altro senso, permettere al client di capire se l'access point è quello vero: chiunque può accendere un AP che si chiama `Rossi-Staff`. Un AP falso che imita una rete vera si chiama **evil twin**, il gemello cattivo.
- **Cifratura** (*encryption*): chi ascolta senza averne diritto deve sentire solo rumore incomprensibile. È la **riservatezza**.
- **Integrità** (*integrity*): nessuno deve poter **modificare** un frame lungo la strada senza che il destinatario se ne accorga. Ogni frame porta un codice di controllo calcolato con una chiave segreta, il **MIC** (*Message Integrity Check*). Non confonderlo con l'FCS di L11: quello scopre gli errori casuali, non le modifiche volute.

Attenzione a un confine importante: la sicurezza del Wi-Fi protegge il tratto **fra client e access point**. Da lì in poi il frame viaggia sul cavo come tutti gli altri. Per proteggere i dati fino al sito di destinazione serve un'altra protezione, per esempio **HTTPS**.

<a id="q-l51-01"></a>
**Ferma e prova · Q-L51-01** · *abbinamento*

Abbina il fatto al bisogno che risolve.

| Fatto | Bisogno |
| --- | --- |
| 1. Chi ascolta dal parcheggio non capisce nulla | a. Integrità |
| 2. Entra solo chi conosce una credenziale valida | b. Cifratura |
| 3. Un frame ritoccato lungo la strada viene scartato | c. Autenticazione |

<details>
<summary>Riscontro</summary>

**1–b, 2–c, 3–a.**

</details>

---

<a id="l51_3"></a>
## 51.3 Da WEP a WPA2: una storia di rimedi

Il primo Wi-Fi nacque con una protezione chiamata **WEP** (*Wired Equivalent Privacy*, «riservatezza equivalente al cavo»). Il nome prometteva troppo. Usava l'algoritmo **RC4** con una chiave fissa, uguale per tutti, a cui aggiungeva un numerino diverso per ogni frame, il **vettore di inizializzazione** (IV), lungo solo **24 bit**. Fai il conto: 2²⁴ fa circa 16,8 milioni di valori. A 1.000 frame al secondo finiscono in meno di **5 ore**, e poi si ripetono. Le ripetizioni, insieme a un difetto nel modo di usare RC4, rivelano la chiave: dal 2001 WEP si rompe con programmi gratuiti, oggi in pochi minuti.

Serviva un rimedio che funzionasse sugli apparecchi già venduti. Nel 2003 arrivò **WPA** (*Wi-Fi Protected Access*) con **TKIP**: ancora RC4, ma con una chiave diversa per ogni frame e un controllo di integrità vero. Era un cerotto, dichiaratamente provvisorio.

La soluzione solida arrivò nel 2004 con lo standard IEEE **802.11i**, certificato come **WPA2**: l'algoritmo **AES**, usato con un metodo chiamato **CCMP**, che fornisce insieme cifratura e integrità. AES è robusto ancora oggi. Nel 2018 è arrivato **WPA3**, che vedremo in 51.6.

<a id="t-l51-01"></a>
**Tabella 51.1 · T-L51-01** · i protocolli di sicurezza del Wi-Fi

| Protocollo | Anno | Cifratura | Autenticazione Personal | Si usa oggi? |
| --- | --- | --- | --- | --- |
| **WEP** | 1997 | RC4, IV di 24 bit | chiave fissa condivisa | **No, mai**: si rompe in minuti |
| **WPA** | 2003 | **TKIP** (basato su RC4) | PSK | **No**: superato |
| **WPA2** | 2004 | **AES-CCMP** | PSK | Sì, con una password robusta |
| **WPA3** | 2018 | AES-CCMP, oppure AES-**GCMP** | **SAE** | Sì, è la scelta da preferire |

> **All'esame.** Le coppie da non sbagliare: WEP → RC4; WPA → **TKIP**; WPA2 → **AES-CCMP**; WPA3 → **SAE**. Se in una configurazione vedi «WPA2 con TKIP» e «WPA2 con AES», la scelta giusta è **AES**.

> **Errore tipico · «Nascondo il nome della rete e filtro i MAC, quindi sono al sicuro».** Un SSID nascosto compare comunque nei frame dei client che si collegano. E un elenco di MAC ammessi si aggira copiando il MAC di un dispositivo autorizzato, che viaggia in chiaro in ogni frame. In più, i MAC casuali (L11) fanno impazzire chi gestisce l'elenco. Non sono protezioni: sono complicazioni.

<a id="q-l51-02"></a>
**Ferma e prova · Q-L51-02** · *scelta singola*

Un vecchio access point offre queste opzioni. Quale scegli?

- **A.** WEP a 128 bit.
- **B.** WPA con TKIP.
- **C.** WPA2 con TKIP.
- **D.** WPA2 con AES.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** I bit in più della chiave non salvano WEP: il difetto è nel metodo, non nella lunghezza.
- **B.** WPA con TKIP era un rimedio provvisorio.
- **C.** Il nome è quello giusto, ma la cifratura è ancora quella vecchia. In più, con TKIP le velocità di Wi-Fi 4 e successivi non sono disponibili.
- **D.** Corretta: AES (CCMP) è la cifratura propria di WPA2.

</details>

---

<a id="l51_4"></a>
## 51.4 Personal: una password per tutti

Ogni versione di WPA esiste in due forme. La prima è **Personal**, quella di casa: una sola password, uguale per tutti. Si chiama anche **PSK** (*Pre-Shared Key*, chiave condivisa in anticipo).

La password di WPA2-Personal è lunga da **8 a 63 caratteri**. Non viaggia mai nell'aria. Funziona così:

1. client e access point ricavano entrambi, dalla password e dall'SSID, la stessa **chiave madre** (**PMK**);
2. al momento del collegamento si scambiano quattro messaggi, il **4-way handshake** (stretta di mano in quattro passi). Ognuno manda all'altro un numero casuale, e ognuno dimostra di conoscere la chiave madre **senza dirla**;
3. dalla chiave madre, dai due numeri casuali e dai due MAC nascono le **chiavi di sessione**, diverse per ogni client e per ogni collegamento. Sono quelle che cifrano i frame.

Due clienti, quindi, usano la stessa password ma chiavi di sessione diverse. Sembra perfetto. Il problema è che i due numeri casuali viaggiano **in chiaro**. Da qui i due punti deboli di WPA2-Personal.

**Primo: chi conosce la password può ricostruire le chiavi degli altri.** Se ha registrato i quattro messaggi di un altro client, ha tutti gli ingredienti.

Ecco la risposta a **P-L51-01**: è la **B**. Il cliente curioso conosce la password dal cartello; se ha registrato il collegamento di un altro cliente, può calcolarne le chiavi e decifrarne i frame. La cifratura c'è (**A**), ma la chiave di partenza è pubblica. Non entra nella rete dei dipendenti (**C**): è un altro SSID, con altre credenziali e un'altra VLAN. E cambiare la password (**D**) si può solo dal controller. Una consolazione: oggi quasi tutti i siti usano HTTPS, quindi il curioso vedrebbe soprattutto **dove** vanno gli altri, non che cosa scrivono.

**Secondo: chi non conosce la password può provare a indovinarla con calma, a casa sua.** Registra un 4-way handshake dal parcheggio e poi fa provare a un computer milioni di password, senza più toccare la rete: è l'**attacco a dizionario offline**.

<a id="es-l51-01"></a>
**Esempio svolto · ES-L51-01** · quanto resiste una password?

Un computer prova un milione di password al secondo (una cifra modesta: con schede grafiche potenti si fa molto di più).

1. **8 lettere minuscole a caso.** Ogni posizione ha 26 possibilità: 26⁸ = 208.827.064.576 combinazioni. Diviso 1.000.000 al secondo fa 208.827 secondi: per provarle tutte servono circa **58 ore**.
2. **12 lettere minuscole a caso.** 26¹² è circa 95 milioni di miliardi. Allo stesso ritmo, per provarle tutte servono circa **3.000 anni**. (Sono i tempi massimi: in media la password si trova a metà strada.)
3. **`officina2026`**: anche questa ha 12 caratteri, ma non è a caso. È una parola seguita da un anno, fra le prime cose che un dizionario prova: **pochi secondi**.

**Il ragionamento in breve:** conta la lunghezza, ma solo se i caratteri sono imprevedibili. Quattro o cinque parole scelte a caso vanno bene e si ricordano.

Ed ecco la risposta a **P-L51-02**: è la **D**. Con una password unica non esiste un «account» da cancellare (**A**): la rete non distingue il ragazzo stagionale da Giorgio. Per tagliare fuori uno bisogna cambiare la password a **tutti**. La password vale su qualunque dispositivo (**C**), e nascondere l'SSID (**B**) non ferma chi la rete la conosce già. È il limite vero di Personal in azienda: prima ancora della crittografia, è un problema di **gestione delle persone**.

<a id="q-l51-03"></a>
**Ferma e prova · Q-L51-03** · *scelta singola*

Perché, con WPA2-Personal, due clienti con la stessa password hanno chiavi di sessione diverse?

- **A.** Perché nelle chiavi entrano anche numeri casuali e indirizzi MAC.
- **B.** Perché l'access point cambia password a ogni collegamento.
- **C.** Perché il server RADIUS assegna a ciascuno una chiave.
- **D.** Perché usano canali diversi.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: il 4-way handshake aggiunge due numeri casuali e i due MAC alla chiave madre comune.
- **B.** La password resta la stessa finché qualcuno non la cambia.
- **C.** RADIUS appartiene a Enterprise (51.5): in Personal non c'è.
- **D.** Il canale non entra nel calcolo: due clienti sullo stesso canale hanno comunque chiavi diverse.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi a voce: quali sono i due punti deboli di WPA2-Personal? Che cosa succede quando un dipendente se ne va?

---

<a id="l51_5"></a>
## 51.5 Enterprise: un'identità per ciascuno

La seconda forma è **Enterprise**. Ognuno entra con le **proprie** credenziali: nome utente e password, oppure un certificato digitale. Non c'è niente da scrivere in bacheca. Quando qualcuno se ne va, si disattiva **il suo** account e gli altri non se ne accorgono.

Il meccanismo è lo standard IEEE **802.1X**, il «controllo all'ingresso». Ha tre ruoli.

<a id="t-l51-02"></a>
**Tabella 51.2 · T-L51-02** · i tre ruoli di 802.1X

| Ruolo | Chi è nell'officina | Che cosa fa | Come il locale con il buttafuori |
| --- | --- | --- | --- |
| **Supplicant** (richiedente) | il programma Wi-Fi sul tablet di Giorgio | presenta le credenziali | il cliente all'ingresso |
| **Authenticator** (autenticatore) | `WLC-OFFICINA`, attraverso l'AP | tiene chiusa la porta e fa da tramite; **non decide** | il buttafuori con la radio |
| **Authentication server** | `SRV-GESTIONE`, con il servizio RADIUS | conosce gli utenti e **decide** | l'ufficio con l'elenco degli invitati |

Finché la risposta non arriva, l'autenticatore lascia passare **solo** i messaggi di autenticazione: niente DHCP, niente gateway, niente Internet.

Le credenziali viaggiano con **EAP** (*Extensible Authentication Protocol*), un contenitore che può trasportare metodi diversi. Fra il client e l'access point EAP viaggia direttamente nei frame (si chiama **EAPOL**, *EAP over LAN*). Fra il controller e il server viaggia dentro **RADIUS** (*Remote Authentication Dial-In User Service*), su **UDP 1812** per l'autenticazione e **UDP 1813** per la contabilità degli accessi. Controller e server si riconoscono grazie a un segreto comune, lo **shared secret**, che non ha niente a che fare con le password degli utenti.

I metodi EAP più comuni:

- **PEAP**: il server mostra il proprio **certificato**, si apre un canale cifrato (come in HTTPS) e lì dentro l'utente manda nome e password. Serve un certificato **solo sul server**;
- **EAP-TLS**: certificati **su entrambi** i lati, nessuna password. È il più robusto, ma bisogna distribuire un certificato a ogni dispositivo;
- **EAP-TTLS**, simile a PEAP, ed **EAP-FAST**, nato in casa Cisco: li puoi incontrare.

<a id="f-l51-01"></a>
**Figura 51.1**

![Il tablet si associa all'access point e manda le credenziali con EAP. Il controller le inoltra al server RADIUS su UDP 1812. Il server risponde con un Access-Accept che contiene la chiave e la VLAN. Dopo il 4-way handshake il controller apre il passaggio e il tablet chiede un indirizzo con il DHCP.](../figure/L51/F-L51-01.svg)

L'autenticazione Enterprise: il tablet presenta le credenziali, il controller fa da tramite, il server RADIUS decide.

Il flusso, passo per passo:

1. il tablet si **associa** all'AP (per ora è aperto solo lo sportello dell'autenticazione);
2. il controller chiede l'identità con **EAP**;
3. inoltra la risposta al server RADIUS in un messaggio **Access-Request**;
4. tablet e server si scambiano i messaggi del metodo scelto, per esempio PEAP (nei messaggi RADIUS il server risponde con **Access-Challenge**, finché non ha deciso); il controller li porta avanti e indietro, senza poter leggere la password;
5. il server risponde **Access-Accept** (o **Access-Reject**). Con l'Accept consegna anche il materiale per la chiave madre, diversa per ogni utente e per ogni accesso;
6. **4-way handshake**, come in Personal, ma a partire da quella chiave;
7. il passaggio si apre: il tablet fa il **DHCP** e comincia a lavorare.

> **Sotto il cofano · La VLAN la decide il server.** Nell'Access-Accept il server può scrivere anche la **VLAN** dell'utente (tre attributi RADIUS: tipo di tunnel «VLAN», mezzo «802» e il numero della VLAN). Così, con un solo SSID `Rossi-Staff`, Marta finisce nella VLAN 10, Giorgio nella 20, i meccanici nella 30. Sul controller bisogna permettere che la risposta del server prevalga sull'impostazione della WLAN (*AAA override*).

> **Errore tipico · Cliccare «Accetta» sul certificato sconosciuto.** Con PEAP il certificato del server è ciò che distingue la rete vera da un evil twin. Se l'utente accetta qualunque certificato, un AP falso con un server RADIUS falso può raccogliere le sue credenziali. I dispositivi dell'azienda si configurano in modo che si fidino **solo** del certificato giusto.

<a id="cg-l51-01"></a>
**Caso guidato · CG-L51-01** · chi fa che cosa

Uno dei meccanici si collega a `Rossi-Staff` con il tablet. Completa.

1. Il tablet è il **____**; presenta nome utente e password con il metodo **____**, dentro un canale cifrato.
2. `WLC-OFFICINA` è l'**____**: inoltra i messaggi al server sulla porta UDP **____**.
3. `SRV-GESTIONE` trova l'utente nel gruppo «officina» e risponde con un **____**, indicando la VLAN **____**.
4. Se il meccanico cambia lavoro, il tecnico **____**; gli altri dipendenti devono cambiare **____**.

<details>
<summary>Riscontro</summary>

1. **Supplicant**; **PEAP**.
2. **Authenticator**; porta **1812**.
3. **Access-Accept**, VLAN **30**.
4. **Disattiva il suo account**; gli altri non devono cambiare **niente**. È la differenza con P-L51-02.

</details>

<a id="q-l51-04"></a>
**Ferma e prova · Q-L51-04** · *scelta singola*

In 802.1X, chi decide se l'utente può entrare?

- **A.** Il supplicant.
- **B.** L'access point leggero.
- **C.** Il server di autenticazione.
- **D.** Il server DHCP.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Il supplicant è il client: chiede, non decide.
- **B.** L'access point e il controller fanno da tramite e applicano la decisione.
- **C.** Corretta: il server, di solito RADIUS, confronta le credenziali e risponde.
- **D.** Il DHCP entra in scena solo dopo l'autenticazione.

</details>

---

<a id="l51_6"></a>
## 51.6 WPA3: che cosa cambia

WPA3 tiene le due forme, Personal ed Enterprise, e chiude i punti deboli che hai visto.

**WPA3-Personal usa SAE** (*Simultaneous Authentication of Equals*) al posto del semplice PSK. Per l'utente non cambia niente: scrive una password. Sotto, client e AP fanno prima uno scambio in cui dimostrano di conoscerla e concordano una chiave madre **nuova a ogni collegamento**. Il 4-way handshake viene dopo. Due conseguenze:

- **niente dizionario offline**: ciò che si registra nell'aria non basta per provare le password a casa; ogni tentativo richiede di parlare con la rete, che può rallentarli o bloccarli;
- **segretezza in avanti** (*forward secrecy*): chi scopre la password domani non può decifrare il traffico registrato ieri. E chi la legge sul cartello non può decifrare i frame degli altri clienti solo ascoltando.

**PMF obbligatorio** (*Protected Management Frames*, 802.11w). Nel Wi-Fi classico i messaggi di servizio, come «ti scollego», non erano firmati: un attaccante poteva fingersi l'AP e scollegare chiunque (*deauthentication*), per disturbo o per costringerlo a ripetere l'handshake e registrarlo. Con PMF questi messaggi sono protetti. In WPA2 è facoltativo, in WPA3 è **obbligatorio**.

**WPA3-Enterprise** resta 802.1X con RADIUS, con PMF obbligatorio. Aggiunge un profilo facoltativo a **192 bit** (con AES-GCMP a 256 bit) per ambienti molto delicati, come banche e pubblica amministrazione.

**Enhanced Open** è la novità per le reti **senza password**, come quelle di un bar. Usa **OWE** (*Opportunistic Wireless Encryption*, RFC 8110): nessuna credenziale, ma ogni client concorda una chiave sua e i frame sono **cifrati**. Protegge da chi ascolta; **non** autentica nessuno, quindi non distingue l'AP vero da un evil twin.

**La modalità di transizione.** Un dispositivo vecchio che non conosce SAE non può entrare in una rete solo WPA3. Per questo si può attivare la **transizione WPA2/WPA3**: lo stesso SSID accetta entrambi, con PMF facoltativo. Comoda, ma chi entra con WPA2 ha i limiti di WPA2. Nella banda a **6 GHz** la scelta non c'è: sono ammessi solo WPA3 ed Enhanced Open (L49).

<a id="t-l51-03"></a>
**Tabella 51.3 · T-L51-03** · quale sicurezza per quale rete

| Modo | Che cosa serve all'utente | Da preferire per | Limite |
| --- | --- | --- | --- |
| Aperta, senza cifratura | niente | nessun caso | tutto si legge nell'aria |
| **Enhanced Open** (OWE) | niente | ospiti, luoghi pubblici | nessuna autenticazione; serve un client recente |
| **WPA2-Personal** (PSK, AES) | la password comune | casa, dispositivi vecchi | dizionario offline; password condivisa |
| **WPA3-Personal** (SAE) | la password comune | casa, piccoli uffici, ospiti | password condivisa: non si toglie **una** persona |
| **WPA2/WPA3-Enterprise** (802.1X) | credenziali personali o certificato | dipendenti | serve un server RADIUS e qualcuno che lo gestisca |

> **Nel mondo reale · Nessun protocollo è perfetto.** Nel 2017 la ricerca chiamata KRACK trovò un difetto nello **standard** stesso, nell'handshake di WPA2: erano colpiti quasi tutti i dispositivi. Nel 2019 Dragonblood trovò altri difetti nelle prime versioni di WPA3. In entrambi i casi sono arrivati gli aggiornamenti. La morale: scegli il protocollo giusto **e** aggiorna access point, controller e client.

<a id="q-l51-05"></a>
**Ferma e prova · Q-L51-05** · *scelta multipla (più risposte giuste)*

Quali affermazioni su WPA3 e su Enhanced Open sono corrette? Seleziona tutte le risposte corrette.

- **A.** WPA3-Personal usa SAE al posto di PSK.
- **B.** PMF è obbligatorio.
- **C.** WPA3-Enterprise elimina il server RADIUS.
- **D.** Enhanced Open cifra i frame anche se l'utente non inserisce una password.
- **E.** Qualunque dispositivo che supporta WPA2 può entrare in una rete solo WPA3.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D.**

- **A.** Corretta.
- **B.** Corretta: protegge i frame di servizio.
- **C.** Enterprise resta 802.1X con un server di autenticazione.
- **D.** Corretta: cifra con OWE, ma non autentica.
- **E.** Serve il supporto a WPA3; per i dispositivi vecchi esiste la modalità di transizione.

</details>

---

<a id="l51_7"></a>
## 51.7 Torniamo al cartello

<a id="es-l51-02"></a>
**Esempio svolto · ES-L51-02** · le due reti dell'officina

**`Rossi-Clienti`.** Che cosa va protetto? La rete dell'officina **dai** clienti, e i clienti **fra loro**.

1. **La password sul cartello va bene**, perché qui non è un segreto: serve a lasciare fuori i passanti e i vicini. Marta la cambia **ogni mese**, una volta sola, sul controller. Sul cartello il tecnico aggiunge un codice QR, così nessuno deve copiarla a mano.
2. **WPA3-Personal in transizione con WPA2**: chi ha un telefono recente ha la protezione di SAE, chi ha un telefono vecchio entra lo stesso.
3. **Isolamento dei client** (*peer-to-peer blocking* sui controller Cisco): due clienti non possono parlarsi direttamente, nemmeno sulla stessa rete.
4. **VLAN 40**, con il filtro sul router verso le altre reti (L50): il gestionale non è raggiungibile.

Enhanced Open sarebbe un'alternativa sensata, senza password. Marta preferisce la password: il bar accanto ha la sala piena, e la linea è la sua.

**`Rossi-Staff`.** Qui la bacheca dello spogliatoio non va bene. Dietro c'è il gestionale, e le persone cambiano.

1. **WPA3-Enterprise**, con WPA2-Enterprise come riserva per i dispositivi che non supportano WPA3.
2. Un **account per persona** su `SRV-GESTIONE`, dove il tecnico attiva il servizio RADIUS. L'account del ragazzo stagionale viene disattivato: gli altri non se ne accorgono.
3. La **VLAN dipende dalla persona**: ufficio 10, magazzino 20, officina 30. Finora l'access point provvisorio metteva tutti i tablet nella 20; ora quelli dei meccanici passano alla loro, la 30, e il provvisorio si spegne.
4. Metodo **PEAP** per cominciare; i tablet, configurati dal tecnico, si fidano solo del certificato di `SRV-GESTIONE`.

**Il ragionamento in breve:** prima chiediti **che cosa c'è dietro** la rete e **chi deve poter essere escluso**. Se la risposta è «nessuno in particolare», basta Personal; se è «le singole persone», serve Enterprise.

<a id="ct-l51-01"></a>
**Caso tuo · CT-L51-01** · la palestra

Una palestra (caso inventato) ha una rete Wi-Fi sola, WPA2-Personal, con la password scritta alla reception. La usano i clienti, i sei istruttori con i tablet delle schede, il PC della cassa e otto vecchi tornelli «intelligenti» che supportano solo WPA2-Personal a 2,4 GHz. Proponi quante reti, con quale sicurezza, e motiva ogni scelta in una riga.

<details>
<summary>Soluzione</summary>

Una buona soluzione ha **tre** reti, ciascuna nella sua VLAN:

1. **Clienti:** WPA3-Personal in transizione (o Enhanced Open), isolamento dei client, solo Internet. La password alla reception va bene, perché non protegge segreti.
2. **Istruttori:** WPA2/WPA3-**Enterprise**, un account per persona, così chi se ne va si esclude senza toccare gli altri. Il **PC della cassa**, che non si sposta, sta meglio sul **cavo**.
3. **Tornelli:** WPA2-Personal con AES, a 2,4 GHz, con una password lunga e casuale, diversa da tutte le altre, in una VLAN che raggiunge solo il loro server. I dispositivi vecchi si **isolano**: non si abbassa la sicurezza di tutti per loro.

Errore da evitare: tenere una rete sola «perché i tornelli non supportano altro». Accettabile anche chi, con sei istruttori, sceglie WPA3-Personal, purché dica che a ogni uscita dovrà cambiare la password a tutti.

</details>

---

<a id="l51_8"></a>
## 51.8 Laboratorio: `Rossi-Staff` con RADIUS

<a id="a-l51-01"></a>
**Attività · A-L51-01** · una WLAN WPA2-Enterprise in Packet Tracer

Parti dal risultato di A-L50-01 e salvalo come `L51_wifi_enterprise.pkt`. Aggiungi la VLAN 10 su `SW1-UFFICIO` e su `R1-OFFICINA` (sottointerfaccia `.10`, `192.168.10.161/27`, con il pool DHCP `.175`–`.188`), e il server `SRV-GESTIONE` (`192.168.10.234/28`, gateway `.225`) su una porta di accesso nella VLAN 99. L'attività di Cisco per Packet Tracer usa **WPA2**: lo usiamo anche qui, sapendo che il ruolo di 802.1X è lo stesso in WPA3-Enterprise.

> **Come in L50, FlexConnect.** Anche qui i dati dei client escono dall'AP, per il motivo spiegato in [A-L50-01](L50_architetture_wireless.md#a-l50-01): la VLAN 10 deve quindi arrivare fino alla **porta dell'AP**. Nel simulatore l'interfaccia della WLAN sta fissa nella VLAN 10: la VLAN diversa per ogni utente (*AAA override*) qui non si prova. La sequenza segue l'attività di Cisco, ma con questa topologia non è ancora stata eseguita. Anche la casella *FlexConnect Local Auth* serve alla sequenza del simulatore: su apparati veri affida l'autenticazione all'**AP**, che parla lui con il server RADIUS, e sul server va quindi registrato l'indirizzo dell'AP. Nell'officina vera, in modalità *local*, l'authenticator è il controller (Tabella 51.2).

1. **I trunk.** Su `SW1-UFFICIO`, sulla Fa0/7 (AP1) **e** sulla Fa0/21 (controller): `switchport trunk allowed vlan add 10`. Controlla con `show interfaces trunk` che la VLAN 10 ci sia anche su Fa0/24, verso il router.
2. **Il server RADIUS.** Clicca su `SRV-GESTIONE` → *Services* → **AAA** e metti il servizio su *On*. In *Network Configuration*: *Client Name* `WLC-OFFICINA`, *Client IP* `192.168.10.232`, *Secret* `Esempio-Chiave-Lab-5`, *ServerType* **Radius**, *Add*. In *User Setup* crea `marta` con password `Esempio-Solo-Lab-5` e `giorgio` con `Esempio-Solo-Lab-6`. Annota la **porta RADIUS** mostrata in alto.
3. **Il controller conosce il server.** Da `PC-ADMIN` apri `https://192.168.10.232`. In *SECURITY → AAA → RADIUS → Authentication → New*: *Server IP Address* `192.168.10.234`, *Shared Secret* identico a quello del passo 2. Il numero di porta dev'essere **lo stesso** annotato al passo 2 (può essere 1812 oppure la vecchia 1645). *Apply*.
4. **L'interfaccia per la VLAN 10.** *CONTROLLER → Interfaces → New*: nome `ufficio`, VLAN Id `10`; porta `1`, indirizzo `192.168.10.172`, maschera `255.255.255.224`, gateway e server DHCP primario `192.168.10.161`. *Apply*.
5. **La WLAN.** *WLANs → Create New*: profilo e SSID `Rossi-Staff`, ID `5`. *General*: *Enabled*, interfaccia `ufficio`. *Security → Layer 2*: *WPA+WPA2*, *WPA2 Policy* con *AES*, *Authentication Key Management*: **802.1X**. *Security → AAA Servers*: *Authentication Server 1* = `192.168.10.234`. *Advanced*: **FlexConnect Local Switching** e **FlexConnect Local Auth**. *Apply*, poi *Save Configuration*.
6. **Il client.** Sul portatile: *Desktop → PC Wireless → Profiles → New*, nome `Staff`; scegli `Rossi-Staff`, *Advanced Setup*, rete in DHCP, sicurezza **WPA2-Enterprise**, *Login Name* `marta` e la sua password. Salva e premi *Connect to Network*.

<details>
<summary>Che cosa aspettarsi</summary>

- Il portatile si collega e riceve un indirizzo della VLAN 10, di solito `192.168.10.175`, con gateway `.161`. Il ping al gateway riesce.
- Con una password sbagliata l'associazione non si completa e l'indirizzo non arriva: prima si autentica, poi si fa il DHCP.
- Se **nessun** utente entra, il sospetto va alla coppia controller-server: segreto diverso, *Client IP* sbagliato (in questo laboratorio dev'essere quello del controller, non quello del portatile), porta diversa, servizio su *Off*.
- Se l'utente entra ma non ha indirizzo: VLAN 10 non ammessa sulla porta dell'AP o sul trunk verso il router, spunte di FlexConnect dimenticate, oppure interfaccia `ufficio` sbagliata.

I nomi dei menu possono cambiare un po' fra le versioni di Packet Tracer.

</details>

<a id="a-l51-02"></a>
**Attività · A-L51-02** · variante senza istruzioni

1. Il ragazzo stagionale aveva l'account `stagionale`: crealo, verifica che entri, poi escludilo **senza** toccare la WLAN. Marta entra ancora?
2. Cambia lo *shared secret* solo sul controller. Prima prevedi: chi resta fuori? Poi verifica e ripara.

<details>
<summary>Che cosa aspettarsi</summary>

1. Basta togliere l'utente dall'elenco del server. `marta` entra come prima. Il portatile già collegato come `stagionale` può restare in rete finché non si ricollega: sugli apparati veri si può forzare una nuova autenticazione.
2. Restano fuori **tutti** gli utenti di `Rossi-Staff`, perché controller e server non si capiscono più; `Rossi-Clienti` continua a funzionare, perché non usa RADIUS. Un guasto che colpisce tutti gli utenti Enterprise, e solo loro, punta al server o al suo collegamento con il controller.

</details>

---

<a id="l51_9"></a>
## 51.9 Spiegalo con parole tue

<a id="e-l51-01"></a>
**Spiegalo con parole tue · E-L51-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, perché la password può stare sul cartello dei clienti ma non sulla bacheca dei dipendenti. Usa le parole account, VLAN e cifratura.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che le due reti proteggono cose diverse, perché stanno su **VLAN** diverse;
- dice che con un **account** per persona si esclude una persona sola;
- dice che la **cifratura** c'è in entrambi i casi, ma non risponde alla domanda «chi sei?».

**Esempio:** «La rete dei clienti è come la sala d'attesa: la porta c'è, ma chi entra trova solo le sedie e Internet, perché sta in una VLAN separata. Quella password può vederla chiunque sieda lì. La rete dei dipendenti invece porta al gestionale. La cifratura c'è in tutte e due, ma una password in bacheca non dice chi sta entrando, e quando qualcuno va via dovremmo cambiarla a tutti. Con un account a testa, il tecnico spegne solo il suo, e domani mattina nessun altro se ne accorge.»

</details>

---

<a id="l51_r2"></a>
## Riepilogo

- L'aria è condivisa: servono **autenticazione**, **cifratura** e **integrità**. La protezione vale fra client e AP; oltre ci pensa, per esempio, HTTPS.
- **WEP** (RC4, IV di 24 bit) e **WPA** (TKIP) non si usano più. **WPA2** = **AES-CCMP**. **WPA3** = **SAE**, PMF obbligatorio.
- **Personal:** una password per tutti (8–63 caratteri). In WPA2 (PSK) si può attaccare offline l'handshake registrato, e chi conosce la password può ricavare le chiavi degli altri. Per escludere una persona si cambia la password a tutti.
- **Enterprise (802.1X):** **supplicant** (client), **authenticator** (AP o controller), **authentication server** (RADIUS, UDP **1812** e **1813**). Metodi EAP: **PEAP** (certificato sul server), **EAP-TLS** (certificati sui due lati). Prima l'autenticazione, poi il DHCP.
- **WPA3-Personal:** niente dizionario offline, chiavi nuove a ogni collegamento. **Enhanced Open** (OWE): cifra senza password, non autentica. **Transizione** WPA2/WPA3 per i dispositivi vecchi; a 6 GHz solo WPA3 o Enhanced Open.
- SSID nascosto e filtro MAC **non** sono protezioni.
- Officina: `Rossi-Clienti` = WPA3/WPA2-Personal, password mensile, isolamento, VLAN 40; `Rossi-Staff` = WPA3-Enterprise (riserva WPA2-Enterprise), RADIUS su `SRV-GESTIONE`, VLAN secondo l'utente.

---

<a id="l51_v"></a>
## 51.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L50, L49, L43 e L11. Annota la sicurezza, poi controlla nel paragrafo 51.11.

<a id="v-l51-01"></a>
### V-L51-01 · abbinamento

Abbina il protocollo alla parola chiave.

| Protocollo | Parola chiave |
| --- | --- |
| 1. WEP | a. SAE |
| 2. WPA | b. AES-CCMP |
| 3. WPA2 | c. RC4 con IV di 24 bit |
| 4. WPA3-Personal | d. TKIP |

<a id="v-l51-02"></a>
### V-L51-02 · scelta singola

Un'azienda vuole che ogni dipendente entri nel Wi-Fi con il proprio nome utente. Che cosa sceglie?

- **A.** WPA2-Enterprise
- **B.** WPA3-Personal
- **C.** Enhanced Open
- **D.** WPA2-Personal con filtro MAC

<a id="v-l51-03"></a>
### V-L51-03 · riordino

Metti in ordine gli eventi di un collegamento Enterprise.

- **A.** Il client riceve un indirizzo IP dal DHCP.
- **B.** Il server RADIUS risponde Access-Accept.
- **C.** Il client si associa all'access point.
- **D.** Client e rete eseguono il 4-way handshake.
- **E.** Il client presenta le credenziali con EAP.

<a id="v-l51-04"></a>
### V-L51-04 · vero o falso, con motivazione

«Con WPA3-Personal non serve più scegliere una password robusta.»

<a id="v-l51-05"></a>
### V-L51-05 · scelta singola

Quale difesa impedisce a un attaccante di scollegare i client con falsi messaggi di deautenticazione?

- **A.** TKIP
- **B.** L'SSID nascosto
- **C.** PMF
- **D.** Un canale diverso

<a id="v-l51-06"></a>
### V-L51-06 · trova l'errore

Lunedì mattina nessun dipendente riesce a entrare in `Rossi-Staff`; `Rossi-Clienti` funziona. Un collega propone: «Rifacciamo le password di tutti gli utenti». Perché è la direzione sbagliata, e che cosa controlli per primo?

<a id="v-l51-07"></a>
### V-L51-07 · scelta multipla (più risposte giuste)

Quali affermazioni su Enhanced Open (OWE) sono vere? Seleziona tutte le risposte corrette.

- **A.** L'utente non inserisce nessuna password.
- **B.** I frame fra client e AP sono cifrati.
- **C.** Garantisce che l'access point sia quello vero.
- **D.** Richiede un server RADIUS.
- **E.** È ammesso nella banda a 6 GHz.

<a id="v-l51-08"></a>
### V-L51-08 · risposta aperta

Perché, con PEAP, è importante che il client controlli il certificato del server?

<a id="v-l51-09"></a>
### V-L51-09 · ripasso L50 · scelta singola

Gli AP dell'officina lavorano in modalità local. Per aggiungere la WLAN `Rossi-Staff` sulla VLAN 10, su quale porta dello switch dev'essere ammessa la VLAN 10?

- **A.** Su quella di ogni access point.
- **B.** Su quella del server RADIUS.
- **C.** Su quella del controller.
- **D.** Su nessuna: CAPWAP non usa VLAN.

<a id="v-l51-10"></a>
### V-L51-10 · ripasso L49 · scelta singola

Un evil twin copia il nome della rete. Che cosa ha copiato, esattamente?

- **A.** Il BSSID, che è il nome della rete.
- **B.** L'SSID.
- **C.** L'ESS.
- **D.** La chiave di sessione.

<a id="v-l51-11"></a>
### V-L51-11 · ripasso L43 · scenario

Un portatile entra in `Rossi-Clienti` con la password giusta, ma resta con un indirizzo `169.254.x.x`. L'autenticazione è riuscita? Quale dei quattro messaggi DORA non ha avuto risposta, con ogni probabilità?

<a id="v-l51-12"></a>
### V-L51-12 · ripasso L11 · scelta singola

Un amministratore ammette al Wi-Fi solo i MAC di un elenco. Dopo un aggiornamento, un telefono non entra più e si presenta con `a6:3c:10:5b:72:e4`. Qual è la spiegazione più probabile?

- **A.** Usa un MAC casuale, amministrato localmente.
- **B.** È un indirizzo multicast.
- **C.** La scheda Wi-Fi è guasta.
- **D.** Il produttore ha cambiato il MAC di fabbrica.

---

<a id="l51_s"></a>
## 51.11 Soluzioni ragionate

<a id="s-v-l51-01"></a>
### Soluzione V-L51-01

**1–c, 2–d, 3–b, 4–a.** Rileggi [51.3](#l51_3) e [51.6](#l51_6).

<a id="s-v-l51-02"></a>
### Soluzione V-L51-02

**Risposta corretta: A.**

- **A.** Corretta: 802.1X dà un'identità a ogni utente.
- **B.** È più robusto di WPA2-Personal, ma la password resta una sola per tutti.
- **C.** Non chiede nessuna credenziale.
- **D.** Un MAC indica (male) un dispositivo, non una persona, e si copia facilmente.

Rileggi [51.5](#l51_5).

<a id="s-v-l51-03"></a>
### Soluzione V-L51-03

**Ordine corretto: C, E, B, D, A.** Associazione, credenziali, decisione del server, chiavi di sessione, e solo alla fine il DHCP. Se un client ha un indirizzo IP, l'autenticazione è già riuscita. Rileggi [51.5](#l51_5).

<a id="s-v-l51-04"></a>
### Soluzione V-L51-04

**Falso.** SAE impedisce di provare le password **offline**, ma un attaccante può ancora provarle **parlando con la rete**, un tentativo alla volta: una password come `12345678` cade comunque. E in modalità di transizione chi usa WPA2 resta esposto all'attacco offline. Rileggi [51.6](#l51_6).

<a id="s-v-l51-05"></a>
### Soluzione V-L51-05

**Risposta corretta: C.**

- **A.** TKIP riguarda la cifratura dei dati, ed è superato.
- **B.** Il nome della rete si scopre lo stesso, e il messaggio falso funziona comunque.
- **C.** Corretta: PMF protegge i frame di gestione, e i falsi vengono scartati.
- **D.** L'attaccante cambia canale anche lui.

Rileggi [51.6](#l51_6).

<a id="s-v-l51-06"></a>
### Soluzione V-L51-06

Se non entra **nessuno**, il problema non sta nelle password dei singoli: sta in ciò che hanno **in comune**. `Rossi-Clienti` funziona, quindi AP, controller e radio vanno. Resta la parte usata solo da Enterprise: il **server RADIUS** (`SRV-GESTIONE` acceso? servizio attivo? raggiungibile dal controller?), lo **shared secret** e il **certificato** del server, che potrebbe essere scaduto proprio nel fine settimana. Rileggi [51.8](#l51_8).

<a id="s-v-l51-07"></a>
### Soluzione V-L51-07

**Risposte corrette: A, B, E.**

- **A.** Corretta.
- **B.** Corretta: ogni client concorda una chiave sua.
- **C.** OWE non autentica: un evil twin può offrire anche lui Enhanced Open.
- **D.** RADIUS serve a Enterprise.
- **E.** Corretta: a 6 GHz sono ammessi WPA3 ed Enhanced Open.

Rileggi [51.6](#l51_6).

<a id="s-v-l51-08"></a>
### Soluzione V-L51-08

Perché il certificato è la prova che dall'altra parte c'è il **server vero**. Dentro il canale cifrato di PEAP il client manda le proprie credenziali: se apre il canale con un server falso, dietro un **evil twin**, le consegna all'attaccante. La cifratura da sola non basta: bisogna sapere **con chi** si sta cifrando. Rileggi [51.5](#l51_5).

<a id="s-v-l51-09"></a>
### Soluzione V-L51-09

**Risposta corretta: C.**

- **A.** In local le porte degli AP sono di accesso nella VLAN 99: i client viaggiano nel tunnel.
- **B.** Il server RADIUS sta nella VLAN 99 e parla solo con il controller.
- **C.** Corretta: è il controller a consegnare i client alla loro VLAN, quindi il suo trunk deve ammetterla.
- **D.** Il tunnel porta i frame al controller; da lì in poi le VLAN contano.

Rileggi [50.6 in L50](L50_architetture_wireless.md#l50_6).

<a id="s-v-l51-10"></a>
### Soluzione V-L51-10

**Risposta corretta: B.**

- **A.** Il BSSID è un MAC, non il nome (anche se pure quello si può falsificare).
- **B.** Corretta: l'SSID è solo un nome, e chiunque può trasmetterlo. Per questo serve l'autenticazione della rete.
- **C.** L'ESS è un insieme di access point, non qualcosa che si copia.
- **D.** La chiave di sessione nasce durante l'handshake e non viene trasmessa.

Rileggi [49.6 in L49](L49_wifi_radio.md#l49_6).

<a id="s-v-l51-11"></a>
### Soluzione V-L51-11

**Sì**, l'autenticazione è riuscita: altrimenti il client non arriverebbe nemmeno a tentare il DHCP sulla rete. Con ogni probabilità è il **Discover** a non avere risposta (nessun Offer torna): la richiesta non raggiunge il server, oppure il server non ha più indirizzi liberi. Primo sospetto: la VLAN 40 fra controller, switch e router. Rileggi [43.3 in L43](L43_dhcpv4.md#l43_3).

<a id="s-v-l51-12"></a>
### Soluzione V-L51-12

**Risposta corretta: A.**

- **A.** Corretta: `a6` = `10100110`, penultimo bit a 1, cioè indirizzo locale. Il telefono ha attivato il MAC casuale e non corrisponde più all'elenco.
- **B.** L'ultimo bit del primo byte è 0: è unicast.
- **C.** Una scheda guasta non si presenterebbe affatto.
- **D.** Il MAC di fabbrica non cambia con un aggiornamento, e sarebbe universale.

Rileggi [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

---

<a id="l51_k"></a>
## 51.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L51-01 | Cifratura di WEP, WPA, WPA2? | RC4; TKIP; AES-CCMP |
| K-L51-02 | Che cosa usa WPA3-Personal al posto di PSK? | SAE: niente attacco a dizionario offline, chiavi nuove a ogni collegamento |
| K-L51-03 | Personal o Enterprise? | Personal: una password per tutti. Enterprise: credenziali personali con 802.1X |
| K-L51-04 | I tre ruoli di 802.1X? | Supplicant (client), authenticator (AP o controller), authentication server (RADIUS) |
| K-L51-05 | Porte di RADIUS? | UDP 1812 autenticazione, UDP 1813 accounting (vecchie 1645 e 1646) |
| K-L51-06 | PEAP ed EAP-TLS? | PEAP: certificato solo sul server; EAP-TLS: certificati su entrambi i lati |
| K-L51-07 | Che cosa protegge PMF? | I frame di gestione, per esempio dalla falsa deautenticazione; obbligatorio in WPA3 |
| K-L51-08 | Che cosa offre Enhanced Open? | Cifratura senza password (OWE), ma nessuna autenticazione |
| K-L51-09 | Viene prima il DHCP o l'autenticazione? | L'autenticazione; il DHCP solo dopo |
| K-L51-10 | SSID nascosto e filtro MAC proteggono? | No: il nome si scopre, il MAC si copia |

---

<a id="l51_f"></a>
## Fonti della lezione

- IEEE, *IEEE Std 802.11-2024* (sostituisce la 802.11-2020): sicurezza RSN (802.11i), CCMP, GCMP, SAE, protezione dei frame di gestione (802.11w).
- IEEE, *IEEE Std 802.1X-2020*, Port-Based Network Access Control.
- Wi-Fi Alliance, *WPA3 Specification*, v4.0, 2026, e *Wi-Fi Enhanced Open Specification*, v1.2 (la specifica di OWE): modalità di transizione, requisiti PMF, requisiti a 6 GHz.
- Progetto hostap (`wpa_supplicant`), codice sorgente `wpa_passphrase.c` e `wpa_common.c`: la PMK dalla password e dall'SSID, le chiavi di sessione dalla PMK, dai due numeri casuali e dai due MAC. https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_passphrase.c e https://w1.fi/cgit/hostap/plain/src/common/wpa_common.c.
- D. Harkins, W. Kumari, *Opportunistic Wireless Encryption*, RFC 8110, 2017.
- B. Aboba e altri, *Extensible Authentication Protocol (EAP)*, RFC 3748, 2004; D. Simon e altri, *EAP-TLS*, RFC 5216, 2008 (aggiornato da RFC 9190, 2022).
- C. Rigney e altri, *RADIUS*, RFC 2865, e *RADIUS Accounting*, RFC 2866, 2000; RFC 3580 (uso di RADIUS con 802.1X, VLAN compresa).
- S. Fluhrer, I. Mantin, A. Shamir, *Weaknesses in the Key Scheduling Algorithm of RC4*, 2001 (WEP); M. Vanhoef, F. Piessens, *Key Reinstallation Attacks* (KRACK), 2017; M. Vanhoef, E. Ronen, *Dragonblood*, 2019 (pubblicato nel 2020).
- Cisco Networking Academy, attività Packet Tracer 13.3.12 *Configure a WPA2 Enterprise WLAN on the WLC* (corso SRWE). Si apre dal corso, con l'accesso a netacad.com (non riscontrato). Cisco Packet Tracer, guida in linea, https://tutorials.ptnetacad.net/help/default/config_WLCs.htm.
- Cisco, *Configure FlexConnect with Authentication on Catalyst 9800 WLC*, documento 213921, aggiornato il 4/4/2023 (con l'autenticazione locale, sul server RADIUS si registra l'AP). https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213921-flexconnect-configuration-with-central-a.html.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.5.c.

I tempi di ES-L51-01 dipendono dalla velocità ipotizzata. Gli anni di T-L51-01 sono quelli delle certificazioni o degli standard; per WEP, quello del primo 802.11. Tutte le password e le chiavi sono esempi da laboratorio. La palestra di CT-L51-01 è inventata.

---

[← Lezione 50 · Architetture wireless](L50_architetture_wireless.md) · [Indice](../README.md#indice) · [Lezione 52 · Client che non si connettono →](L52_client_non_connessi.md)
