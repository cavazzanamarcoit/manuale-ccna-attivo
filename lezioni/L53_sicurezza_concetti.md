<a id="l53"></a>
# Lezione 53 · Pensare la sicurezza

*Parte VIII · Difendere la rete*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 53.5. |
| **Ti serve** | Quaderno. Per l'attività 53.8, Packet Tracer. |
| **Prima di questa lezione** | [L22 TCP e UDP](L22_tcp_udp.md) (porte e servizi). Ti aiutano anche [L20 ARP](L20_arp.md) (l'ARP spoofing di 20.6) e le VLAN ([27.2 in L27](L27_vlan.md#l27_2)). |
| **Esame CCNA v2.0** | Base: il programma v2.0 non ha un obiettivo dedicato al vocabolario della sicurezza, ma le domande su AAA, ACL, sicurezza di livello 2 e VPN (4.1–4.7) danno per noti i termini di questa lezione: minaccia, vulnerabilità, exploit, contromisura. |

**Alla fine di questa lezione saprai:**

1. distinguere **minaccia**, **vulnerabilità**, **exploit** e **rischio**, con un esempio dell'officina per ciascuno;
2. spiegare che cosa vuol dire proteggere **riservatezza**, **integrità** e **disponibilità**;
3. riconoscere gli attacchi più comuni: **phishing** e ingegneria sociale, malware e **ransomware**, attacchi alle password, **DoS/DDoS**, **spoofing**, **uomo nel mezzo**, ricognizione;
4. descrivere le difese di base: **difesa in profondità**, **privilegio minimo**, **MFA**, aggiornamenti, formazione, **segmentazione**, backup;
5. costruire una **mappa attacchi-difese** per una piccola rete e decidere da dove cominciare.

---

<a id="l53_1"></a>
## 53.1 Il problema di oggi: l'e-mail sospetta

Lunedì, ore 8:40. Marta ti chiama alla scrivania, con la tazza del caffè ancora in mano.

> «Guarda qui. È arrivata stanotte. Stavo per cliccare, poi mi è sembrato strano che il provider mi scriva alle tre di notte. Che dici, è vera?»

Sullo schermo c'è un messaggio così:

```text
Da:       Assistenza Provider <assistenza@provider-supporto.example>
A:        marta@officinarossi.example
Oggetto:  URGENTE: la sua casella verrà sospesa entro 24 ore

Gentile cliente,
abbiamo rilevato un accesso anomalo alla sua casella di posta.
Per evitare la sospensione, confermi subito le sue credenziali:

        [ VERIFICA IL MIO ACCOUNT ]

Se non conferma entro 24 ore, la casella e tutti i messaggi
verranno cancellati definitivamente.

Il team Assistenza
```

Passando il mouse sul pulsante (senza cliccare), in basso a sinistra compare l'indirizzo vero del collegamento: `https://provider-verifica.example/login`. La posta dell'officina, però, sta su `provider.example` (L44).

È un **phishing**, e ci torniamo fra poco con tutti i suoi segnali. Ma la domanda di Marta, mentre chiude il messaggio, è più grande:

> «Va bene, questa l'abbiamo scampata. Ma la prossima? Il consulente che entrerà negli apparati, i tablet del magazzino che usano anche i ragazzi stagionali, la carrozzeria… Siamo al sicuro? E da dove si comincia?»

Il tecnico sorride: «Si comincia dalle parole. Se non sai distinguere un pericolo da un punto debole, compri le difese sbagliate». È il lavoro di oggi: imparare a **pensare** la sicurezza, prima di configurarla. Le prossime sei lezioni (L54–L59) metteranno in pratica la mappa che costruirai qui.

<a id="l53_p"></a>
### Prova a indovinare

<a id="p-l53-01"></a>
**Prova a indovinare · P-L53-01** · *previsione*

Il server del gestionale usa un sistema operativo che non riceve aggiornamenti di sicurezza da due anni. In termini di sicurezza, questo fatto è…

- **A.** una minaccia.
- **B.** un attacco in corso.
- **C.** un exploit.
- **D.** una vulnerabilità.

<a id="p-l53-02"></a>
**Prova a indovinare · P-L53-02** · *previsione*

Immagina che Marta avesse cliccato e scritto la password della posta sul sito falso. Quale difesa, se fosse stata attiva, avrebbe ancora impedito all'attaccante di entrare nella sua casella?

- **A.** Un antivirus aggiornato sul PC di Marta.
- **B.** Una password lunga e complessa.
- **C.** Un secondo fattore: un codice sul telefono di Marta a ogni accesso da un nuovo dispositivo.
- **D.** Un firewall fra la rete dell'officina e Internet.

Le risposte arriveranno nei paragrafi 53.2 e 53.6.

<a id="l53_r"></a>
### Cosa ti serve già sapere

<a id="r-l53-01"></a>
**Controllo lampo · R-L53-01**

Telnet e SSH servono entrambi ad aprire una riga di comando su un apparato remoto. Su quali porte TCP ascoltano, e quale dei due manda la password in chiaro?

<details>
<summary>Riscontro</summary>

Telnet porta **23**, SSH porta **22**. **Telnet** manda tutto in chiaro, password compresa; SSH cifra. Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

</details>

<a id="r-l53-02"></a>
**Controllo lampo · R-L53-02**

Nella tabella ARP di un PC l'IP del gateway compare, all'improvviso, con il MAC di un altro PC dell'ufficio. Che cosa può voler dire?

<details>
<summary>Riscontro</summary>

Un conflitto di indirizzi oppure qualcuno che **finge di essere il gateway** per vedere passare il traffico (*ARP spoofing*). Rileggi [20.6 in L20](L20_arp.md#l20_6).

</details>

<a id="r-l53-03"></a>
**Controllo lampo · R-L53-03**

Un PC nella VLAN 20 (magazzino) e uno nella VLAN 10 (ufficio) sono collegati allo stesso switch. Possono parlarsi direttamente, senza passare da un router?

<details>
<summary>Riscontro</summary>

**No.** Ogni VLAN è un dominio di broadcast separato e una rete IP separata: per passare dall'una all'altra serve un router (o uno switch di livello 3). Proprio questo passaggio obbligato sarà il punto dove filtrare il traffico, in L55. Rileggi [27.2 in L27](L27_vlan.md#l27_2) e [36.2 in L36](L36_inter_vlan.md#l36_2).

</details>

---

<a id="l53_2"></a>
## 53.2 Le parole della sicurezza

Pensa a una cosa che conosci bene: la cassaforte dell'officina, dove Marta tiene i contanti della settimana.

- Quello che vuoi proteggere, i contanti, si chiama **bene** o **risorsa** (*asset*). In una rete sono i dati (fatture, buste paga, la lista clienti), i servizi (il gestionale, la posta) e gli apparati stessi.
- Un **punto debole** è una **vulnerabilità** (*vulnerability*): la serratura vecchia, la combinazione scritta su un biglietto sotto la tastiera. In rete: un software non aggiornato, una password di fabbrica mai cambiata, un servizio acceso che nessuno usa.
- Chi o che cosa potrebbe approfittarne è una **minaccia** (*threat*): un ladro, ma anche un incendio o un dipendente distratto. In rete: un criminale che manda phishing, un programma dannoso, un guasto, un errore umano.
- Il **modo concreto** di sfruttare una vulnerabilità è un **exploit**: il grimaldello fatto apposta per quel modello di serratura. In rete è un programma, una sequenza di comandi o anche solo un messaggio confezionato che approfitta di quel difetto preciso.
- Il **rischio** (*risk*) mette tutto insieme: quanto è **probabile** che una minaccia sfrutti una vulnerabilità, e quanto **danno** farebbe. In modo semplice: **rischio = probabilità × impatto**.
- Ciò che riduce il rischio è una **contromisura** o **mitigazione** (*countermeasure*, *mitigation*): una serratura nuova, un allarme, un'assicurazione.

<a id="t-l53-01"></a>
**Tabella 53.1 · T-L53-01** · le parole della sicurezza

| Termine | Domanda a cui risponde | In cassaforte | Nell'officina |
| --- | --- | --- | --- |
| Bene (*asset*) | Che cosa voglio proteggere? | i contanti | le fatture sul server del gestionale |
| Vulnerabilità | Dov'è il punto debole? | la serratura vecchia | il sistema operativo del server senza aggiornamenti |
| Minaccia | Chi o che cosa può approfittarne? | il ladro | un ransomware arrivato con un allegato |
| Exploit | Con quale strumento concreto? | il grimaldello per quella serratura | il codice che sfrutta quel difetto del sistema |
| Rischio | Quanto è probabile, e quanto costerebbe? | furto: poco probabile, danno medio | blocco del gestionale: probabile, danno alto |
| Contromisura | Che cosa lo riduce? | serratura nuova, allarme | aggiornamenti, backup, separazione delle reti |

Ecco la risposta a **P-L53-01**: è la **D**. Un sistema senza aggiornamenti è un **punto debole**, una vulnerabilità: da solo non fa danni, ma aspetta qualcuno che lo sfrutti. La **minaccia** (**A**) è quel qualcuno, per esempio un programma dannoso che gira in rete. L'**exploit** (**C**) è lo strumento con cui la minaccia sfrutta il difetto. E non c'è nessun **attacco in corso** (**B**): un punto debole esiste anche quando nessuno lo sta usando.

> **Errore tipico · Confondere minaccia e vulnerabilità.** Una prova veloce: la vulnerabilità è un **difetto** di ciò che proteggi, e puoi correggerlo (aggiornare, cambiare la password, spegnere il servizio). La minaccia è **chi o che cosa** può approfittarne: spesso viene da fuori, ma può anche essere interna (un dipendente distratto o infedele, un guasto). Di solito non puoi eliminarla: puoi ridurre i punti deboli che le servono e limitare i danni.

**Che cosa si fa con un rischio?** Le strade sono quattro: **ridurlo** (con contromisure), **trasferirlo** (un'assicurazione, un contratto con un fornitore), **evitarlo** (rinunciare all'attività rischiosa: per esempio non pubblicare il gestionale su Internet) o **accettarlo** consapevolmente, quando la difesa costerebbe più del danno. Marta decide; tu le dai gli elementi per decidere.

<a id="es-l53-01"></a>
**Esempio svolto · ES-L53-01** · i tablet del magazzino

Marta ha nominato i tablet del magazzino. Applichiamo le parole, una per una.

| Parola | Nei tablet del magazzino |
| --- | --- |
| Bene | soprattutto i dati **dell'ufficio** (fatture, buste paga sui PC della VLAN 10), che i tablet oggi possono raggiungere |
| Vulnerabilità | tablet condivisi, con lo stesso PIN per tutti; app installate dai ragazzi stagionali; nessun filtro fra VLAN 20 e VLAN 10 |
| Minaccia | un'app dannosa scaricata per errore; una persona curiosa con accesso al tablet |
| Exploit | un programma che, dal tablet, cerca condivisioni di file aperte nella rete e ne copia il contenuto |
| Rischio | probabilità **media** (tanti utenti, poco controllo) × impatto **alto** (dati personali e contabili) = rischio **alto** |
| Contromisure | PIN personali e aggiornamenti sui tablet; **un filtro che impedisca al magazzino di raggiungere l'ufficio** (le ACL di L55 e L56), lasciando passare solo il gestionale |

**Il ragionamento in breve:** prima il bene da proteggere, poi il punto debole, poi chi può sfruttarlo. Il rischio decide l'urgenza; la contromisura colpisce la vulnerabilità, perché la minaccia, di solito, non puoi eliminarla.

<a id="q-l53-01"></a>
**Ferma e prova · Q-L53-01** · *abbinamento*

Abbina ogni fatto dell'officina alla parola giusta.

| Fatto | Parola |
| --- | --- |
| 1. La password di fabbrica `admin` mai cambiata sulla telecamera del parcheggio | a. minaccia |
| 2. Un gruppo criminale che cerca su Internet telecamere con password di fabbrica | b. exploit |
| 3. Lo script che prova `admin/admin` su migliaia di telecamere in un'ora | c. vulnerabilità |
| 4. «Probabile e grave: se ne prendono il controllo, vedono il parcheggio e possono usarle per attaccare altri» | d. rischio |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–b, 4–d.** La password di fabbrica è il punto debole (vulnerabilità); il gruppo criminale è la minaccia; lo script è lo strumento concreto (exploit); la valutazione «probabile e grave» è il rischio.

</details>

---

<a id="l53_3"></a>
## 53.3 Che cosa proteggiamo: riservatezza, integrità, disponibilità

Dire «proteggo le fatture» non basta: protette da **che cosa**? Gli esperti usano tre parole, spesso indicate con la sigla inglese **CIA** (nessun legame con l'agenzia americana):

- **Riservatezza** (*confidentiality*): solo chi ha il diritto può **leggere**. Le buste paga non devono finire sul tablet del magazzino.
- **Integrità** (*integrity*): nessuno può **modificare** senza che ce ne accorgiamo. L'IBAN su una fattura non deve cambiare in viaggio.
- **Disponibilità** (*availability*): il servizio c'è **quando serve**. Il gestionale deve funzionare il lunedì mattina, non solo quando l'attacco è finito.

<a id="f-l53-01"></a>
**Figura 53.1**

![Un triangolo con ai vertici riservatezza (solo chi ha diritto legge), integrità (nessuno modifica di nascosto) e disponibilità (il servizio funziona quando serve), con al centro il server del gestionale.](../figure/L53/F-L53-01.svg)

Le tre proprietà da proteggere: riservatezza, integrità, disponibilità. Ogni attacco ne colpisce almeno una.

Le tre proprietà a volte tirano in direzioni opposte. Una password lunghissima che cambia ogni settimana aumenta la riservatezza ma, se gli utenti se la scordano o la scrivono su un biglietto, peggiora la disponibilità e alla fine anche la riservatezza. La sicurezza è sempre un **compromesso**, e il compromesso lo decide chi conosce l'attività: Marta.

<a id="q-l53-02"></a>
**Ferma e prova · Q-L53-02** · *scelta singola*

Un attaccante intercetta l'e-mail con cui l'officina manda una fattura a un cliente e, prima che arrivi, cambia l'IBAN con il suo. Quale proprietà viene violata **dal cambio dell'IBAN**?

- **A.** La riservatezza.
- **B.** L'integrità.
- **C.** La disponibilità.
- **D.** Nessuna: la fattura è arrivata.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Leggere la fattura viola la riservatezza, ma la domanda riguarda il **cambio** dell'IBAN: quella è una modifica, e per colpa sua il cliente paga l'attaccante.
- **B.** Corretta: il contenuto è stato **modificato** senza che nessuno se ne accorgesse.
- **C.** La fattura è arrivata in tempo: il servizio era disponibile.
- **D.** Che arrivi non basta: deve arrivare **intatta**.

</details>

---

<a id="l53_4"></a>
## 53.4 Gli attacchi che passano dalle persone

Molti attacchi non cominciano da un apparato ma da una persona. Costa meno convincere qualcuno ad aprire la porta che forzare la serratura.

**Ingegneria sociale** (*social engineering*). È l'arte di manipolare le persone perché facciano qualcosa che non dovrebbero: dare una password, aprire un allegato, far entrare uno sconosciuto. Le forme più comuni:

- **Phishing:** un messaggio (di solito e-mail) che finge di venire da qualcuno di fidato e spinge a cliccare un collegamento o aprire un allegato. Se è confezionato su misura per una persona precisa si chiama *spear phishing*; se punta ai dirigenti, *whaling*. Per SMS si dice *smishing*, per telefono *vishing* (da *voice*).
- **Pretesto** (*pretexting*): una storia inventata per ottenere fiducia. «Buongiorno, sono del supporto del gestionale, mi serve la sua password per un aggiornamento urgente.»
- **Accodarsi** (*tailgating*): entrare in un locale chiuso dietro a qualcuno che ha il badge, magari con le mani occupate da uno scatolone.
- **Esca** (*baiting*): una chiavetta USB «dimenticata» nel parcheggio, con scritto «Stipendi 2027».
- **Sbirciare** (*shoulder surfing*): guardare la tastiera mentre qualcuno scrive la password.

**Torniamo all'e-mail di Marta.** Ha quasi tutti i segnali tipici del phishing:

<a id="t-l53-02"></a>
**Tabella 53.2 · T-L53-02** · i segnali dell'e-mail sospetta

| Segnale | Nell'e-mail di Marta |
| --- | --- |
| Dominio del mittente simile ma diverso | `provider-supporto.example` invece di `provider.example` |
| Collegamento che porta altrove | il pulsante punta a `provider-verifica.example` |
| Urgenza e minaccia | «entro 24 ore», «cancellati definitivamente» |
| Saluto generico | «Gentile cliente», senza nome |
| Richiesta di credenziali | «confermi le sue credenziali»: un provider vero non chiede mai la password per e-mail |
| Orario e contesto insoliti | arrivata alle tre di notte, senza nessun motivo atteso |

Nessun segnale, da solo, è una prova. Insieme, non lasciano dubbi. E la regola d'oro vale anche quando i segnali mancano: **se un messaggio chiede credenziali o soldi, verifica con un altro canale**. Marta può chiamare il provider al numero del contratto, non a quello scritto nel messaggio.

> **Nel mondo reale · Che cosa fare con un phishing.** Non cliccare e non rispondere. Segnalalo a chi gestisce la rete (qui, a te e al tecnico) e poi cancellalo. Se qualcuno ha già cliccato e scritto la password: cambiarla **subito** da un dispositivo sicuro, controllare che nella casella non siano comparse regole di inoltro automatico (un classico per spiare la posta in silenzio), avvisare il provider. Non è una colpa: è un incidente, e prima si dice, meno danni fa.

**Malware.** È il nome generale del software dannoso (*malicious software*). Le famiglie da riconoscere:

- **virus:** si attacca a un file o a un programma e si attiva quando qualcuno lo apre;
- **worm:** si propaga **da solo** attraverso la rete, sfruttando vulnerabilità degli altri computer, senza che nessuno apra niente;
- **trojan** (cavallo di Troia): si presenta come un programma utile e nasconde una funzione dannosa, per esempio un accesso nascosto per l'attaccante;
- **spyware** e *keylogger*: spiano e registrano ciò che scrivi, password comprese;
- **ransomware:** **cifra** i file e chiede un riscatto per la chiave. Oggi è fra i pericoli più gravi per le aziende, anche piccole, spesso con la minaccia aggiuntiva di pubblicare i dati rubati.

**Attacchi alle password.** Se l'attaccante non riesce a farsi dare la password, prova a indovinarla:

- **forza bruta** (*brute force*): tutte le combinazioni, una dopo l'altra; funziona contro le password corte;
- **dizionario:** parole comuni e varianti (`Officina2027!`); funziona contro le password «furbe» ma prevedibili;
- **riuso delle credenziali** (*credential stuffing*): coppie utente-password rubate a un altro sito e provate qui; funziona perché molti usano la stessa password ovunque;
- *password spraying*: **una** password comune provata su **molti** utenti, per non far scattare i blocchi dopo troppi tentativi sullo stesso utente.

<a id="q-l53-03"></a>
**Ferma e prova · Q-L53-03** · *scelta multipla (più risposte giuste)*

Giorgio riceve un SMS: «Il suo pacco è fermo in deposito. Paghi 1,99 € di spese entro oggi: https://consegne-rapide.example/p». Quali elementi lo rendono sospetto? Seleziona tutte le risposte corrette.

- **A.** L'urgenza: «entro oggi».
- **B.** La cifra piccola, che spinge a non pensarci troppo.
- **C.** Il fatto che arrivi per SMS e non per e-mail.
- **D.** La richiesta di pagare tramite un collegamento ricevuto.
- **E.** Il fatto che Giorgio non aspetti nessun pacco.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D, E.**

- **A.** Corretta: la fretta impedisce di ragionare.
- **B.** Corretta: chi chiede 1,99 € in realtà vuole i dati della carta.
- **C.** Il canale da solo non dice nulla: anche i corrieri veri mandano SMS. È *smishing* per gli altri motivi, non perché è un SMS.
- **D.** Corretta: pagamenti e credenziali si danno solo sul sito che apri tu, non da un collegamento ricevuto.
- **E.** Corretta: un messaggio che non corrisponde a nulla di atteso è il primo campanello d'allarme.

</details>

---

<a id="l53_5"></a>
## 53.5 Gli attacchi che passano dalla rete

Altri attacchi usano proprio i meccanismi che hai studiato nelle parti precedenti: indirizzi, ARP, porte.

**Ricognizione** (*reconnaissance*). Prima di attaccare, si osserva. L'attaccante raccoglie informazioni pubbliche (sito, social, annunci di lavoro che citano il gestionale usato: si chiama *OSINT*, da *open-source intelligence*), poi, se è già dentro la rete, cerca chi risponde: una **scansione dei ping** (*ping sweep*) su tutti gli indirizzi di una rete, poi una **scansione delle porte** (*port scan*) sugli host vivi, per scoprire quali servizi offrono (la porta 22 aperta dice «qui c'è SSH», L22). La ricognizione in sé non rompe niente, ma è il primo passo di quasi ogni attacco.

**DoS e DDoS.** Un attacco di **negazione del servizio** (*Denial of Service*, DoS) vuole colpire la **disponibilità**: sommergere un server o una linea con più richieste di quante possa gestire, oppure mandargli messaggi confezionati che lo fanno bloccare. Se le richieste arrivano da **migliaia** di dispositivi infetti coordinati (una *botnet*, spesso fatta di telecamere e router domestici con password di fabbrica), si parla di **DDoS** (*Distributed* DoS). Contro un DDoS grosso una piccola azienda non può fare molto da sola: la difesa vera sta dal provider o da servizi di protezione dedicati.

> **Sotto il cofano · SYN flood e amplificazione.** Due tecniche classiche. Il **SYN flood** apre migliaia di connessioni TCP senza mai completare l'apertura in tre passi (L22): il server mette ognuna in una coda di connessioni aperte a metà (*backlog*), che ha un numero limitato di posti. Quando la coda è piena, anche le richieste legittime vengono rifiutate o ignorate. L'**amplificazione** manda piccole richieste UDP a server pubblici mal configurati (DNS, NTP), con l'IP di origine **falsificato** uguale a quello della vittima: i server rispondono con messaggi molto più grandi, tutti verso la vittima. UDP lo permette perché non c'è un'apertura che verifichi il mittente.

**Spoofing** (falsificazione). Mettere nei pacchetti un indirizzo che non è il proprio, per fingersi qualcun altro o nascondersi:

- **IP spoofing:** IP di origine falso, come nell'amplificazione;
- **MAC spoofing:** la scheda usa il MAC di un altro dispositivo, per esempio per superare un controllo basato sul MAC;
- **ARP spoofing:** risposte ARP false che dicono «il gateway sono io» (R-L53-02);
- **server DHCP abusivo:** un apparato che risponde alle richieste DHCP prima di quello vero e distribuisce un gateway o un DNS falsi.

**Uomo nel mezzo** (*man-in-the-middle*, MITM). L'attaccante si mette **fra** due interlocutori, legge (e magari modifica) tutto ciò che passa, e lo inoltra perché nessuno se ne accorga. Lo spoofing è spesso il modo per mettersi in mezzo: con l'ARP spoofing il PC dell'attaccante diventa il «gateway» di un collega; con un access point che imita l'SSID dell'officina (un *evil twin*, L51) diventa il Wi-Fi di chi si collega. La difesa più robusta è **cifrare** ciò che viaggia (HTTPS, SSH, VPN): chi sta in mezzo vede passare dati illeggibili. Sugli switch, le difese contro ARP e DHCP falsi le configurerai in L58.

<a id="q-l53-04"></a>
**Ferma e prova · Q-L53-04** · *scelta singola*

Un venerdì il sito `www.officinarossi.example` diventa irraggiungibile: il fornitore che lo ospita vede arrivare richieste da circa 40 000 indirizzi diversi in tutto il mondo, quasi tutti di telecamere e router domestici. Di che attacco si tratta?

- **A.** Phishing.
- **B.** Ricognizione.
- **C.** DDoS con una botnet.
- **D.** Uomo nel mezzo.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Il phishing inganna una persona; qui nessuno è stato ingannato.
- **B.** La ricognizione osserva e non rende niente irraggiungibile.
- **C.** Corretta: migliaia di dispositivi infetti (la botnet) sommergono il sito, che non è più **disponibile**.
- **D.** L'uomo nel mezzo si nasconde fra due interlocutori per leggere il traffico; qui non si nasconde nessuno.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a elencare a memoria cinque attacchi e, per ciascuno, la proprietà (riservatezza, integrità, disponibilità) che colpisce per prima.

---

<a id="l53_6"></a>
## 53.6 Le difese di base

Non esiste una difesa che basti da sola. Esiste un modo di metterle insieme.

**Difesa in profondità** (*defense in depth*). Come in un castello: fossato, mura, porta, guardie, e la cassaforte nella torre. Se un livello cede, il successivo ferma o almeno rallenta l'attaccante, e dà tempo di accorgersene. In una rete i livelli sono: le **persone** (formazione), l'**accesso fisico** (porte chiuse, armadio di rete chiuso a chiave), il **perimetro** (firewall verso Internet), la **rete interna** (VLAN, ACL, sicurezza delle porte degli switch), gli **apparati e i computer** (aggiornamenti, password, antivirus), i **dati** (cifratura e backup).

<a id="f-l53-02"></a>
**Figura 53.2**

![Cerchi concentrici che rappresentano gli strati di difesa, dalle persone all'esterno ai dati al centro. Una freccia che rappresenta un attacco supera uno strato ma viene fermata da quelli successivi.](../figure/L53/F-L53-02.svg)

Difesa in profondità: un attacco che supera un livello trova il successivo.

**Privilegio minimo** (*least privilege*). Ognuno ha **solo** gli accessi che gli servono per il suo lavoro, e solo per il tempo che servono. Il tablet del magazzino deve raggiungere il gestionale, non i PC dell'amministrazione. Il consulente esterno deve entrare negli apparati durante il contratto, non per sempre, e con un suo nome utente, non con quello del tecnico.

**Autenticazione a più fattori** (*multi-factor authentication*, **MFA**). Per dimostrare chi sei puoi usare tre tipi di prova, detti **fattori**:

- qualcosa che **sai**: una password, un PIN;
- qualcosa che **hai**: il telefono con un'app che genera codici, una chiave di sicurezza fisica, un badge;
- qualcosa che **sei**: l'impronta digitale, il volto.

MFA vuol dire chiederne **almeno due di tipo diverso**. Due password non sono MFA: sono due cose che sai.

Ecco la risposta a **P-L53-02**: è la **C**. Con un secondo fattore, la password rubata non basta: l'attaccante dovrebbe avere anche il telefono di Marta. L'antivirus (**A**) non serve, perché Marta la password l'ha data di sua mano, senza nessun programma dannoso. Una password lunga e complessa (**B**) protegge dagli attacchi a forza bruta, non da chi se la fa consegnare: rubata, vale come una corta. Il firewall dell'officina (**D**) non c'entra: l'attaccante entra nella casella dal **suo** computer, direttamente sui server del provider, senza passare dalla rete dell'officina.

> **Sotto il cofano · Anche l'MFA si può aggirare.** Esistono siti di phishing che fanno da intermediari in tempo reale: Marta scrive password e codice sul sito falso, e il sito li usa subito sul sito vero. Il codice a sei cifre alza molto l'asticella, ma non è invincibile. Le chiavi di sicurezza fisiche e le *passkey* (standard FIDO2) resistono anche a questo trucco, perché controllano da sole il nome del sito su cui vengono usate. Per una piccola azienda, già il codice sul telefono è un enorme passo avanti.

> **Nel mondo reale · Password: lunghe, uniche, in un gestore.** Le indicazioni attuali (per esempio le linee guida NIST SP 800-63B-4, del 2025) privilegiano la **lunghezza** rispetto ai simboli strani e chiedono di cambiarla quando c'è un motivo (un furto sospetto), non a scadenza fissa. Una regola altrettanto importante è **non riusare** la stessa password in più posti. Un **gestore di password** permette di avere password diverse e lunghe senza ricordarle tutte. Per gli apparati di rete, la password non si scrive mai in chiaro nella configurazione: in L25 hai usato `secret`, che la salva come hash. Contro i tentativi a raffica serve anche un **blocco**: molti servizi fermano l'accesso dopo alcuni errori, e su IOS lo fa, per esempio, `login block-for 120 attempts 3 within 60` (tre errori in 60 secondi, accesso fermo per 120).

**Aggiornamenti** (*patching*). Ogni aggiornamento di sicurezza chiude vulnerabilità **già note**, quindi già sfruttabili da chiunque. Vale per i PC, i telefoni, i tablet, ma anche per gli apparati di rete: il software degli switch e dei router si aggiorna anche lui (L48).

**Formazione e consapevolezza** (*security awareness*). Le persone sono il primo strato. Un programma di sicurezza serio comprende: **consapevolezza** (tutti sanno che il phishing esiste e come riconoscerlo), **formazione** (chi gestisce i sistemi sa come configurarli bene) e regole chiare (a chi segnalare, che cosa non si fa). Un dipendente che segnala un'e-mail sospetta, come ha fatto Marta, vale più di molti apparati.

**Controllo dell'accesso fisico.** Chi può toccare un apparato può fare quasi tutto: collegarsi alla console, riavviarlo, collegare un suo switch. L'armadio di rete chiuso a chiave e le porte di rete inutilizzate spente sono difese vere (L57).

**Segmentazione.** Dividere la rete in zone (le VLAN, che hai già) e **controllare** che cosa passa fra una zona e l'altra (le **ACL**, da L55). Se un tablet viene infettato, il danno resta nel magazzino.

**Backup.** Contro il ransomware è l'ultima linea, ed è decisiva: copie regolari, **almeno una non raggiungibile dalla rete** (scollegata, o in un servizio che non permette di cancellare le copie) e **provate**, perché un backup che non si riesce a ripristinare non è un backup.

**Registrazione e controllo** (*logging and monitoring*). Sapere **chi** ha fatto **che cosa** e **quando**: i messaggi syslog verso `SRV-GESTIONE` (L46) e, da L54, la registrazione di ogni accesso agli apparati.

<a id="q-l53-05"></a>
**Ferma e prova · Q-L53-05** · *scelta singola*

Quale di queste combinazioni è davvero un'autenticazione **a più fattori**?

- **A.** Password e codice generato da un'app sul telefono.
- **B.** Password e domanda segreta («il nome del tuo primo cane»).
- **C.** Due password diverse, una per il PC e una per il gestionale.
- **D.** Impronta digitale sul portatile, ripetuta due volte.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: qualcosa che sai (la password) e qualcosa che hai (il telefono con l'app).
- **B.** Password e domanda segreta sono **due cose che sai**: un solo tipo di fattore.
- **C.** Sono due accessi diversi, ciascuno con un solo fattore.
- **D.** Ripetere lo stesso fattore non aggiunge un tipo nuovo.

</details>

---

<a id="l53_7"></a>
## 53.7 La mappa attacchi-difese dell'officina

Ora metti insieme tutto. Una **mappa attacchi-difese** è una tabella che, per ogni attacco probabile, dice quale proprietà colpisce, quale difesa lo ferma e chi se ne occupa. È lo strumento per decidere **da dove cominciare**: prima i rischi alti con difese economiche.

<a id="t-l53-03"></a>
**Tabella 53.3 · T-L53-03** · mappa attacchi-difese di base

| Attacco | Colpisce soprattutto | Difese principali | Dove nel libro |
| --- | --- | --- | --- |
| Phishing, ingegneria sociale | riservatezza | formazione, MFA, verifica con un altro canale | questa lezione |
| Ransomware e altro malware | disponibilità (e riservatezza) | aggiornamenti, backup non raggiungibili, segmentazione, privilegio minimo | questa lezione, L55, L56 |
| Attacchi alle password | riservatezza | password lunghe e uniche, MFA, blocco dopo troppi tentativi, nessuna password di fabbrica | L25, questa lezione |
| Accesso abusivo agli apparati | integrità | utenti personali, AAA, SSH, accesso alle VTY solo dalla rete di gestione | L25, L54, L55 |
| Ricognizione interna | riservatezza | segmentazione, ACL, servizi inutili spenti | L55, L56 |
| DoS e DDoS | disponibilità | provider e servizi di protezione; limiti sulle porte degli switch | L57 |
| Spoofing ARP e DHCP, uomo nel mezzo | riservatezza e integrità | DHCP snooping, DAI, cifratura (HTTPS, SSH, VPN) | L58, L59 |
| Accesso fisico non autorizzato | tutte | armadio chiuso, porte inutilizzate spente, port security | L57 |

<a id="f-l53-03"></a>
**Figura 53.3**

![Schema a due colonne: a sinistra gli attacchi (phishing, malware e ransomware, attacchi alle password, accesso abusivo agli apparati, ricognizione, DoS, spoofing e uomo nel mezzo, accesso fisico), a destra le difese corrispondenti, collegate da frecce e con l'indicazione della lezione in cui si configurano.](../figure/L53/F-L53-03.svg)

La mappa attacchi-difese dell'officina: a sinistra gli attacchi, a destra le difese, al centro le frecce che li collegano.

<a id="cg-l53-01"></a>
**Caso guidato · CG-L53-01** · le decisioni di Marta

Il tecnico e tu presentate a Marta i quattro rischi più alti. Completa le due colonne mancanti, poi metti in ordine di priorità.

| Rischio | Proprietà colpita | Difesa proposta |
| --- | --- | --- |
| 1. Il consulente esterno entra negli apparati con la password del tecnico, e nessuno sa che cosa ha fatto | **____** | **____** |
| 2. Un tablet del magazzino infetto raggiunge i PC dell'amministrazione | **____** | **____** |
| 3. Un ransomware cifra il server del gestionale | **____** | **____** |
| 4. Marta (o un altro) consegna la password della posta a un phishing | **____** | **____** |

<details>
<summary>Riscontro</summary>

1. **Integrità** degli apparati (e riservatezza delle configurazioni). Difesa: un **utente personale per il consulente**, gestito in un punto solo, con la registrazione di ogni accesso e di ogni comando: è **AAA**, che configurerai in L54.
2. **Riservatezza** dei dati dell'ufficio. Difesa: **segmentazione** con una **ACL** che impedisca al magazzino di raggiungere l'ufficio, lasciando passare il gestionale: L55 e L56.
3. **Disponibilità** (e riservatezza, se i dati vengono anche rubati). Difese: **backup non raggiungibile** dalla rete e provato, aggiornamenti, segmentazione.
4. **Riservatezza** della posta. Difese: **MFA** sulla posta (il provider lo offre) e **formazione** di tutti.

Un ordine sensato: prima **4** e **3**, perché costano poco (attivare l'MFA, controllare i backup) e coprono i rischi più probabili; poi **1**, perché il consulente arriva il mese prossimo; poi **2**. Ordini diversi vanno bene se motivati con probabilità, impatto e costo: è esattamente la decisione che spetta a Marta.

</details>

Marta ascolta, prende appunti e decide: MFA sulla posta da oggi, prova di ripristino del backup sabato, poi un piano in tre tappe per la rete. **Primo**, un accesso personale e registrato per il consulente (L54). **Secondo**, il magazzino separato dall'ufficio (L55 e L56). **Terzo**, le porte degli switch e le difese contro i falsi server (L57 e L58). La VPN con la carrozzeria e per il lavoro da casa chiuderà la parte (L59).

---

<a id="l53_8"></a>
## 53.8 Laboratorio: che cosa vede il magazzino

Le attività di questa lezione **osservano** soltanto. Non fare scansioni su reti che non sono tue.

> **Errore tipico · «Provo a vedere se è sicura.»** Scandire le porte o tentare l'accesso a reti o apparati di altri, senza un'autorizzazione scritta, è vietato e in molti Paesi è un reato, anche se «non si rompe niente». Il laboratorio, Packet Tracer e la tua rete di casa sono i posti giusti per provare.

<a id="a-l53-01"></a>
**Attività · A-L53-01** · le intestazioni dell'e-mail

Il tecnico apre l'e-mail di Marta e mostra l'**intestazione completa** (nel programma di posta: «mostra originale» o «visualizza sorgente»). Eccone alcune righe, semplificate:

```text
Return-Path: <bounce@provider-supporto.example>
From: "Assistenza Provider" <assistenza@provider-supporto.example>
Reply-To: <recupero.account@posta-rapida.example>
Received: from mail.provider-supporto.example (192.0.2.77)
        by mail.provider.example; Mon, 4 Oct 2027 03:12:44 +0200
Authentication-Results: mail.provider.example;
        spf=pass smtp.mailfrom=provider-supporto.example;
        dkim=none; dmarc=none header.from=provider-supporto.example
```

1. Da quale **dominio** viene davvero il messaggio? È quello del provider di Marta?
2. Se Marta rispondesse, a chi arriverebbe la risposta?
3. Il controllo **SPF** dice `pass`. Vuol dire che il messaggio è affidabile?

<details>
<summary>Che cosa aspettarsi</summary>

1. Da `provider-supporto.example` (lo dicono `From`, `Return-Path` e `Received`). Il mittente può falsificare `From` e `Return-Path`, ma qui il controllo SPF, fatto dal server del provider, conferma che il server che ha spedito è autorizzato per quel dominio. **Non** è `provider.example`: è un dominio registrato apposta per sembrare simile.
2. A `posta-rapida.example`, un terzo dominio: il `Reply-To` sposta le risposte altrove. Un altro segnale.
3. **No.** SPF (*Sender Policy Framework*) controlla solo che il server che ha spedito fosse autorizzato a spedire **per quel dominio**. Il dominio è dell'attaccante, e l'attaccante ha autorizzato il suo server: il controllo passa. SPF, DKIM e DMARC servono a smascherare chi **falsifica** un dominio altrui, non chi ne registra uno simile. Il segnale decisivo resta il **nome del dominio**, che va letto con attenzione.

</details>

<a id="a-l53-02"></a>
**Attività · A-L53-02** · ricognizione dal magazzino in Packet Tracer

Costruisci questa rete e salvala come `L53_ricognizione.pkt`. È una versione ridotta della rete dell'officina: `R1-OFFICINA` (ISR4331) con le sottointerfacce per le VLAN 10, 20 e 99 sul collegamento verso `SW1-UFFICIO` (2960); nella VLAN 10 il server del gestionale `192.168.10.170`, la stampante `.171` e il PC di Marta `.175`; nella VLAN 20 il tablet del magazzino `TABLET-MAG` (`192.168.10.195`) e l'etichettatrice `.201`; nella VLAN 99 `SRV-GESTIONE` (`192.168.10.234`). Per semplicità c'è un solo switch e un solo router, senza HSRP: il gateway di ogni VLAN è il primo host (`.161`, `.193`, `.225`), configurato sul router. Per il tablet e per l'etichettatrice usa due **PC-PT** collegati con il cavo: il «Tablet» di Packet Tracer ha solo il Wi-Fi, e qui non c'è un access point.

1. Clicca su `TABLET-MAG`, *Desktop → Command Prompt*. Fai una piccola «scansione dei ping» a mano: `ping 192.168.10.170`, `ping 192.168.10.171`, `ping 192.168.10.175`. Chi risponde?
2. Sempre dal tablet, *Desktop → Web Browser*: apri `http://192.168.10.170`. Che cosa vedi?
3. Ora `ping 192.168.10.234`. Il magazzino raggiunge anche il server di gestione?
4. Sul router, in modalità privilegiata, scrivi `show ip interface brief`, poi `show running-config` e scorri fino alle interfacce. C'è qualche filtro sulle sottointerfacce?

<details>
<summary>Che cosa aspettarsi</summary>

1. Rispondono **tutti e tre** (il primo ping può andare perso per l'ARP, come in L20). Dal magazzino si «vede» tutto l'ufficio.
2. La pagina web d'esempio del server di Packet Tracer (se non compare, controlla sul server che in *Services → HTTP* il servizio sia su *On*): il tablet raggiunge anche i **servizi** del server, non solo il ping.
3. **Sì**: anche la rete di gestione, dove stanno gli apparati e il server che ne custodisce i backup, è raggiungibile dal magazzino.
4. Nessuna riga `ip access-group`: il router instrada fra le VLAN tutto ciò che riceve. Le VLAN **separano** i domini di broadcast, ma il router le **ricollega** senza condizioni. È il punto debole del rischio 2 di CG-L53-01, e lo chiuderai in L55.

</details>

<a id="a-l53-03"></a>
**Attività · A-L53-03** · variante senza istruzioni

Nello stesso file, partendo da `SRV-GESTIONE`, scopri quali dispositivi delle VLAN 10 e 20 rispondono al ping e quali offrono anche una pagina web. Scrivi il risultato in una tabella «indirizzo · risponde al ping · offre una pagina web». Poi rispondi: quali di queste risposte servono davvero al lavoro dell'officina, e quali sono solo «superficie d'attacco»?

<details>
<summary>Che cosa aspettarsi</summary>

Rispondono al ping tutti i dispositivi accesi (server, stampante, PC, tablet, etichettatrice). Una pagina web la offre almeno il server del gestionale (e, nei file di Packet Tracer, ogni Server-PT con il servizio HTTP attivo). Una buona risposta distingue: il gestionale **deve** essere raggiungibile dai tablet; i PC dell'ufficio **non** devono essere raggiungibili dal magazzino; la rete di gestione deve essere raggiungibile solo da chi gestisce. Tutto ciò che risponde senza motivo è **superficie d'attacco** (*attack surface*): più è piccola, meno punti deboli ci sono da sfruttare.

</details>

<a id="ct-l53-01"></a>
**Caso tuo · CT-L53-01** · lo studio dentistico

*(Caso inventato.)* Lo studio dentistico Marchetti ha cinque PC, un server con le cartelle cliniche e un Wi-Fi unico per dipendenti e pazienti in sala d'attesa. La password del Wi-Fi è sul bancone. Il server non si aggiorna «perché il programma delle cartelle è vecchio e potrebbe non funzionare più». Il backup si fa ogni sera su un disco USB **sempre collegato** al server.

1. Elenca almeno tre vulnerabilità.
2. Per ciascuna, una minaccia realistica e la proprietà (CIA) colpita.
3. Proponi tre difese in ordine di priorità, motivando l'ordine.

<details>
<summary>Soluzione</summary>

1. Vulnerabilità: Wi-Fi **unico** per pazienti e dipendenti (nessuna segmentazione), password del Wi-Fi esposta; server **non aggiornato**; backup su un disco **sempre collegato** (un ransomware lo cifra insieme al server).
2. Minacce: un paziente (o il suo telefono infetto) in sala d'attesa che raggiunge il server dalla stessa rete → **riservatezza** delle cartelle cliniche; un worm o un ransomware che sfrutta le vulnerabilità del server → **disponibilità** (e riservatezza, se i dati vengono rubati); lo stesso ransomware che cifra anche il backup → **disponibilità**, senza possibilità di ripristino.
3. Un ordine ragionevole: **(1) backup** con una copia scollegata o non cancellabile, provato con un ripristino: è economico e salva lo studio nel caso peggiore; **(2) separare** il Wi-Fi dei pazienti in una rete ospiti che raggiunge solo Internet; **(3) aggiornare** o isolare il server, chiedendo al fornitore del programma una versione compatibile, e nel frattempo permettere di raggiungerlo solo dai PC dello studio. Una buona risposta motiva l'ordine con probabilità, impatto e costo.

</details>

---

<a id="l53_9"></a>
## 53.9 Spiegalo con parole tue

<a id="e-l53-01"></a>
**Spiegalo con parole tue · E-L53-01** · *risposta aperta*

Il cugino di Marta, come al solito, ha la soluzione: «Compra un firewall buono e sei a posto». Spiega a Marta, in 5–7 righe, perché un firewall da solo non basta. Usa le parole difesa in profondità, phishing e segmentazione.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- riconosce che il firewall è **utile**, ma protegge un solo strato (il confine con Internet);
- porta almeno un esempio di attacco che il firewall non vede: il **phishing**, che passa dalle persone, o il tablet infetto che attacca dall'interno;
- spiega la **difesa in profondità**: più strati, ciascuno ferma ciò che è sfuggito agli altri;
- cita la **segmentazione** come strato interno.

**Esempio:** «Il firewall è come il portone dell'officina: serve, ma non basta. Il phishing non forza il portone, convince qualcuno ad aprirlo: lì servono formazione e un secondo fattore sulla posta. E se un tablet del magazzino si infetta, l'attacco parte da dentro e il portone non lo vede nemmeno: per questo dividiamo la rete in zone e controlliamo che cosa passa fra l'una e l'altra, la segmentazione. È la difesa in profondità: tanti strati, ciascuno ferma quello che è sfuggito agli altri.»

</details>

---

<a id="l53_r2"></a>
## Riepilogo

- **Bene** = ciò che proteggi; **vulnerabilità** = punto debole (un difetto tuo, si corregge); **minaccia** = chi o che cosa può sfruttarlo (esterna o interna); **exploit** = lo strumento concreto che sfrutta la vulnerabilità; **rischio** = probabilità × impatto; **contromisura** = ciò che riduce il rischio. Un rischio si riduce, si trasferisce, si evita o si accetta.
- Le tre proprietà da proteggere: **riservatezza**, **integrità**, **disponibilità** (CIA).
- Attacchi alle persone: **phishing** (e *spear phishing*, *smishing*, *vishing*), pretesto, *tailgating*, esca. Segnali del phishing: dominio simile ma diverso, collegamento che porta altrove, urgenza, richiesta di credenziali. Regola: verifica con un altro canale.
- **Malware:** virus, worm (si propaga da solo), trojan, spyware, **ransomware** (cifra e chiede un riscatto). Attacchi alle password: forza bruta, dizionario, riuso delle credenziali, *spraying*.
- Attacchi alla rete: **ricognizione** (ping sweep, port scan), **DoS/DDoS** (botnet), **spoofing** (IP, MAC, ARP, DHCP), **uomo nel mezzo**.
- Difese: **difesa in profondità**, **privilegio minimo**, **MFA** (due fattori di tipo diverso: sai, hai, sei), aggiornamenti, formazione e consapevolezza, accesso fisico, **segmentazione** con VLAN e ACL, backup non raggiungibili e provati, registrazione degli accessi.
- La **mappa attacchi-difese** collega ogni attacco probabile alla difesa che lo ferma e aiuta a decidere le priorità.

---

<a id="l53_v"></a>
## 53.10 Verifica della lezione

Undici domande; le ultime quattro ripassano L22, L20, L14 e L21. Annota la sicurezza, poi controlla nel paragrafo 53.11.

<a id="v-l53-01"></a>
### V-L53-01 · scelta singola

Che cos'è un **exploit**?

- **A.** Un punto debole di un sistema.
- **B.** Una persona o un gruppo che vuole attaccare.
- **C.** Lo strumento o la tecnica che sfrutta un punto debole preciso.
- **D.** La stima di quanto un attacco è probabile e dannoso.

<a id="v-l53-02"></a>
### V-L53-02 · scelta multipla (più risposte giuste)

Quali di questi sono esempi di **ingegneria sociale**? Seleziona tutte le risposte corrette.

- **A.** Una telefonata di un finto tecnico del gestionale che chiede la password.
- **B.** Una persona che entra nel magazzino dietro a Giorgio, con uno scatolone in mano.
- **C.** Un programma che prova tutte le password di otto caratteri.
- **D.** Una chiavetta USB con scritto «Stipendi» lasciata nel parcheggio.
- **E.** Migliaia di richieste al sito da una botnet.

<a id="v-l53-03"></a>
### V-L53-03 · abbinamento

Abbina l'attacco alla difesa più efficace.

| Attacco | Difesa |
| --- | --- |
| 1. Password della posta consegnata a un phishing | a. backup scollegato e provato |
| 2. Ransomware sul server | b. MFA |
| 3. Tablet infetto che attacca i PC dell'ufficio | c. DHCP snooping e DAI sugli switch |
| 4. Falso gateway con ARP spoofing | d. segmentazione con ACL fra le VLAN |

<a id="v-l53-04"></a>
### V-L53-04 · vero o falso, con motivazione

«Se il firewall verso Internet blocca tutte le connessioni in entrata, la rete interna dell'officina è al sicuro.»

<a id="v-l53-05"></a>
### V-L53-05 · scenario

Giorgio riceve una telefonata: «Sono Andrea del supporto del gestionale. Stiamo aggiornando il server: mi detti la password del magazzino, faccio io, ci vogliono due minuti». Che tipo di attacco è? Che cosa deve fare Giorgio?

<a id="v-l53-06"></a>
### V-L53-06 · scelta singola

Un attacco DDoS colpisce soprattutto…

- **A.** la riservatezza.
- **B.** l'integrità.
- **C.** la disponibilità.
- **D.** l'autenticazione.

<a id="v-l53-07"></a>
### V-L53-07 · risposta aperta

Il consulente esterno che arriverà in L54 deve poter fare manutenzione sugli apparati. Applica il **privilegio minimo**: scrivi almeno tre regole per il suo accesso.

<a id="v-l53-08"></a>
### V-L53-08 · ripasso L22 · scelta singola

Una ricognizione trova un apparato con la porta TCP **23** aperta. Perché è una cattiva notizia?

- **A.** È la porta di SSH, che è lento.
- **B.** È la porta di HTTPS, che è cifrato e quindi non si può controllare.
- **C.** È la porta di DNS, che rivela i nomi.
- **D.** È la porta di Telnet, che manda le password in chiaro.

<a id="v-l53-09"></a>
### V-L53-09 · ripasso L20 · scelta singola

Un attaccante nel magazzino manda risposte ARP non richieste che associano l'IP del gateway `192.168.10.193` al MAC del suo portatile. Che tipo di attacco prepara?

- **A.** Un uomo nel mezzo, con ARP spoofing.
- **B.** Un DDoS.
- **C.** Un attacco a forza bruta.
- **D.** Nessuno: le risposte ARP non richieste vengono sempre ignorate.

<a id="v-l53-10"></a>
### V-L53-10 · ripasso L14 · vero o falso, con motivazione

«Il server del gestionale ha un indirizzo privato, `192.168.10.170`: per questo nessun attacco può raggiungerlo.»

<a id="v-l53-11"></a>
### V-L53-11 · ripasso L21 · scenario

In una ricognizione, un host non risponde al ping. Il tecnico dice: «Non vuol dire che sia spento, né che sia protetto». Perché ha ragione?

---

<a id="l53_s"></a>
## 53.11 Soluzioni ragionate

<a id="s-v-l53-01"></a>
### Soluzione V-L53-01

**Risposta corretta: C.**

- **A.** Il punto debole è la **vulnerabilità**.
- **B.** Chi vuole attaccare è la **minaccia** (o, più precisamente, l'attore della minaccia).
- **C.** Corretta: l'exploit è il grimaldello fatto per quella serratura.
- **D.** Probabilità e danno insieme sono il **rischio**.

Rileggi [53.2](#l53_2).

<a id="s-v-l53-02"></a>
### Soluzione V-L53-02

**Risposte corrette: A, B, D.**

- **A.** Corretta: è un **pretesto** (e, per telefono, *vishing*).
- **B.** Corretta: è *tailgating*, accodarsi a chi ha diritto di entrare.
- **C.** È un attacco a **forza bruta**: colpisce la password, non una persona.
- **D.** Corretta: è un'**esca** (*baiting*), che conta sulla curiosità.
- **E.** È un **DDoS**: nessuna persona viene ingannata.

Rileggi [53.4](#l53_4).

<a id="s-v-l53-03"></a>
### Soluzione V-L53-03

**1–b, 2–a, 3–d, 4–c.** Con l'MFA la password rubata non basta. Il backup scollegato permette di ripristinare senza pagare. La segmentazione tiene il tablet nella sua zona. DHCP snooping e DAI (L58) scartano le risposte ARP false. Rileggi [53.7](#l53_7).

<a id="s-v-l53-04"></a>
### Soluzione V-L53-04

**Falso.** Il firewall protegge un solo strato, il confine. Il phishing arriva comunque, dentro la posta che il PC stesso va a prendere dal provider; un tablet infetto attacca dall'interno, chi ha rubato o indovinato una password entra dalla porta principale. Serve la **difesa in profondità**. Rileggi [53.6](#l53_6).

<a id="s-v-l53-05"></a>
### Soluzione V-L53-05

È **ingegneria sociale** per telefono: un **pretesto** (*vishing*). Giorgio **non** deve dare la password: nessun supporto serio la chiede. Deve chiudere gentilmente, avvisare te o il tecnico e, se vuole, richiamare il fornitore del gestionale al numero **del contratto**, non a quello che gli è stato dato al telefono. Rileggi [53.4](#l53_4).

<a id="s-v-l53-06"></a>
### Soluzione V-L53-06

**Risposta corretta: C.**

- **A.** Un DDoS non legge i dati: li rende irraggiungibili.
- **B.** Non modifica i dati.
- **C.** Corretta: il servizio non è più disponibile per chi ne ha diritto.
- **D.** L'autenticazione non è una delle tre proprietà CIA: è uno strumento per proteggerle.

Rileggi [53.3](#l53_3) e [53.5](#l53_5).

<a id="s-v-l53-07"></a>
### Soluzione V-L53-07

Regole possibili (ne bastano tre ben motivate):

- un **nome utente personale** per il consulente, mai la password del tecnico o un utente condiviso;
- accesso **solo per la durata del contratto**, disattivabile in un punto solo;
- solo gli apparati e i comandi che gli servono per la manutenzione concordata;
- accesso solo **dalla rete di gestione** (VLAN 99), con **SSH**;
- **registrazione** di ogni accesso e di ogni comando.

Sono proprio le richieste che soddisferai con AAA in L54. Rileggi [53.6](#l53_6).

<a id="s-v-l53-08"></a>
### Soluzione V-L53-08

**Risposta corretta: D.**

- **A.** SSH usa la porta 22, ed è la scelta giusta per l'accesso remoto.
- **B.** HTTPS usa la porta 443.
- **C.** DNS usa la porta 53.
- **D.** Corretta: chiunque osservi il traffico legge nome utente e password.

Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l53-09"></a>
### Soluzione V-L53-09

**Risposta corretta: A.**

- **A.** Corretta: i PC del magazzino aggiornano la tabella ARP e mandano al portatile i frame destinati al gateway. L'attaccante li legge e li inoltra: è in mezzo.
- **B.** Un DDoS sommerge di traffico da molte fonti; qui c'è un solo attaccante che vuole **ricevere** il traffico altrui.
- **C.** La forza bruta prova password, non indirizzi.
- **D.** Molti sistemi accettano risposte ARP non richieste (è lo stesso meccanismo dell'ARP gratuito): per questo servono difese come DAI (L58).

Rileggi [20.6 in L20](L20_arp.md#l20_6).

<a id="s-v-l53-10"></a>
### Soluzione V-L53-10

**Falso.** È vero che un indirizzo privato (RFC 1918) non è raggiungibile **direttamente** da Internet, perché i router di Internet non instradano quegli indirizzi. Ma un attacco può partire **dall'interno** (un tablet infetto, un PC che ha aperto un allegato), oppure usare una connessione che il server stesso ha aperto verso l'esterno. L'indirizzo privato riduce l'esposizione, non è una difesa completa. Rileggi [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

<a id="s-v-l53-11"></a>
### Soluzione V-L53-11

Un host può **filtrare** l'ICMP (molti firewall dei PC lo fanno) e intanto offrire servizi su porte TCP o UDP. Una mancata risposta al ping dice solo che l'host non ha risposto all'ICMP, non che sia spento né che sia protetto: per questo una ricognizione seria prosegue con una **scansione delle porte**. È lo stesso ragionamento del caso della cooperativa in L21. Rileggi [21.5 in L21](L21_icmp_ping_traceroute.md#l21_5).

---

<a id="l53_k"></a>
## 53.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L53-01 | Vulnerabilità e minaccia: differenza? | La vulnerabilità è il punto debole di ciò che proteggi; la minaccia è chi o che cosa può sfruttarlo (esterna o interna) |
| K-L53-02 | Che cos'è un exploit? | Lo strumento o la tecnica concreta che sfrutta una vulnerabilità precisa |
| K-L53-03 | Come si stima un rischio? | Probabilità × impatto |
| K-L53-04 | Che cosa vuol dire CIA? | Riservatezza, integrità, disponibilità |
| K-L53-05 | Tre segnali di un phishing? | Dominio simile ma diverso, urgenza, richiesta di credenziali (anche: collegamento che porta altrove, saluto generico) |
| K-L53-06 | Worm e virus: differenza? | Il worm si propaga da solo in rete; il virus ha bisogno che qualcuno apra il file infetto |
| K-L53-07 | DoS e DDoS: differenza? | Il DDoS arriva da molte fonti coordinate (botnet) |
| K-L53-08 | I tre tipi di fattore dell'MFA? | Qualcosa che sai, che hai, che sei (almeno due di tipo diverso) |
| K-L53-09 | Che cos'è il privilegio minimo? | Ognuno ha solo gli accessi che gli servono, solo per il tempo che servono |
| K-L53-10 | Che cos'è la difesa in profondità? | Più strati di difesa: se uno cede, il successivo ferma o rallenta l'attacco |

---

<a id="l53_f"></a>
## Fonti della lezione

- NIST, *Guide for Conducting Risk Assessments*, SP 800-30 Rev. 1, 2012 (minaccia, vulnerabilità, probabilità e impatto).
- NIST, *Digital Identity Guidelines: Authentication*, SP 800-63B-4, luglio 2025 (fattori di autenticazione, indicazioni sulle password).
- ISO/IEC 27000:2018, *Information security management systems — Overview and vocabulary* (riservatezza, integrità, disponibilità), sostituita nel luglio 2026 dalla ISO/IEC 27000:2026, *Overview*.
- S. Kitterman, *Sender Policy Framework (SPF)*, RFC 7208, 2014; D. Crocker e altri, *DKIM Signatures*, RFC 6376, 2011; M. Kucherawy, E. Zwicky, *DMARC*, RFC 7489, 2015, sostituita nel maggio 2026 dalla RFC 9989 (con le parti sui rapporti nelle RFC 9990 e RFC 9991).
- W. Eddy, *TCP SYN Flooding Attacks and Common Mitigations*, RFC 4987, 2007.
- ENISA, *Threat Landscape* (rapporto annuale; l'edizione 2025 indica il ransomware come la minaccia di maggiore impatto) (edizione 2025, versione 1.3 del 22/9/2026; dal 22/9/2026 è uscita anche l'edizione 2026).
- Cisco, *Security and VPN Configuration Guide, Cisco IOS XE 17.x*, capitolo *Cisco IOS Login Enhancements-Login Block* (sintassi di `login block-for`).
- Cisco Networking Academy, guida in linea di Packet Tracer, *Configuring Servers* (servizio HTTP del server e pagine incluse), https://tutorials.ptnetacad.net/help/default/config_servers.htm.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: concetti presupposti dagli obiettivi 4.1–4.7.

L'e-mail di Marta, i domini `provider-supporto.example`, `provider-verifica.example`, `posta-rapida.example` e `consegne-rapide.example`, l'indirizzo `192.0.2.77` e lo studio dentistico Marchetti sono inventati. Le intestazioni dell'e-mail sono semplificate: un messaggio vero ne ha molte di più.

---

[← Lezione 52 · Client che non si connettono](L52_client_non_connessi.md) · [Indice](../README.md#indice) · [Lezione 54 · AAA con TACACS+ e RADIUS →](L54_aaa.md)
