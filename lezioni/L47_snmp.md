<a id="l47"></a>
# Lezione 47 · SNMP

*Parte VI · Servizi che fanno funzionare tutto*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 47.4. |
| **Ti serve** | Quaderno, una calcolatrice e Packet Tracer per il laboratorio 47.8. |
| **Prima di questa lezione** | [L46 Syslog e orologi](L46_syslog_ntp.md) (messaggi, gravità, server di gestione), [L22 TCP e UDP](L22_tcp_udp.md) (UDP e porte) e [L45 NAT e PAT](L45_nat.md) (ACL standard come selettore). |
| **Esame CCNA v2.0** | 5.4: descrivere la funzione di SNMP nella gestione della rete. |

**Alla fine di questa lezione saprai:**

1. descrivere i ruoli di **manager** e **agent** e che cosa sono una **MIB** e un **OID**;
2. distinguere le operazioni **Get**, **GetNext**, **GetBulk**, **Set**, **Trap** e **Inform**, e le porte **UDP 161** e **162**;
3. confrontare **SNMPv1**, **v2c** e **v3**, con le *community* e i tre livelli di sicurezza di v3 (**noAuthNoPriv**, **authNoPriv**, **authPriv**);
4. configurare un apparato Cisco come agent SNMP **v2c** e **v3**, con le notifiche verso un manager;
5. riconoscere i **rischi** di SNMP e le buone pratiche per ridurli.

---

<a id="l47_1"></a>
## 47.1 Il problema di oggi: il pannello che diventa rosso

Sul server di gestione, `SRV-GESTIONE`, il tecnico ha installato un programma di monitoraggio. Sullo schermo grande dell'ufficio mostra lo schema della rete: un riquadro per ogni apparato e una linea per ogni collegamento, tutti verdi. Sotto, un grafico del traffico della linea Internet, aggiornato ogni cinque minuti. Il tecnico l'ha configurato così: ogni **cinque minuti** il programma chiede a ogni apparato come sta. Non legge i messaggi syslog di L46: quelli restano in un archivio a parte.

Lunedì mattina, alle 10:12:07, la linea fra `R1-OFFICINA` e la carrozzeria diventa **rossa**. Non dopo cinque minuti: nello stesso secondo in cui il provider ha avuto un guasto sul collegamento punto-punto. Marta, che stava passando davanti allo schermo, ha chiamato Luca prima ancora che lui si accorgesse di qualcosa.

> «Se il programma chiede notizie ogni cinque minuti, come ha fatto a saperlo subito? E il grafico del traffico: come fa a sapere quanti dati passano sulla linea?»

<a id="l47_p"></a>
### Prova a indovinare

<a id="p-l47-01"></a>
**Prova a indovinare · P-L47-01** · *previsione*

Come ha fatto il pannello a colorare di rosso il collegamento nello stesso secondo del guasto?

- **A.** Ha interrogato `R1-OFFICINA` per caso proprio in quel momento.
- **B.** `R1-OFFICINA` gli ha mandato un avviso di sua iniziativa, appena l'interfaccia è caduta.
- **C.** Ha letto il messaggio syslog dell'interfaccia caduta.
- **D.** Fa un ping alla carrozzeria ogni secondo.

<a id="p-l47-02"></a>
**Prova a indovinare · P-L47-02** · *previsione*

Per disegnare il grafico del traffico della linea Internet, che cosa fa con più probabilità il pannello?

- **A.** Riceve un avviso dal router per ogni pacchetto che passa.
- **B.** Chiede al provider il traffico della giornata.
- **C.** Cattura e conta tutto il traffico della linea.
- **D.** Ogni cinque minuti chiede al router quanti byte sono passati in tutto, e fa la differenza con la volta prima.

Le risposte arriveranno nel paragrafo 47.3.

<a id="l47_r"></a>
### Cosa ti serve già sapere

<a id="r-l47-01"></a>
**Controllo lampo · R-L47-01**

Un messaggio syslog parte da sé quando succede qualcosa, o qualcuno deve chiederlo? Con quale trasporto e porta viaggia verso il server?

<details>
<summary>Riscontro</summary>

Parte **da sé**, quando succede l'evento. Viaggia su **UDP**, porta **514**. Rileggi [46.4 in L46](L46_syslog_ntp.md#l46_4).

</details>

<a id="r-l47-02"></a>
**Controllo lampo · R-L47-02**

Che cosa sceglie la riga `access-list 10 permit 192.168.10.234 0.0.0.0`?

<details>
<summary>Riscontro</summary>

Il solo indirizzo `192.168.10.234`: con la wildcard tutta a zero ogni bit deve coincidere. Si può scrivere anche `access-list 10 permit host 192.168.10.234`, dove la parola `host` sostituisce la wildcard `0.0.0.0`. In `show running-config` IOS mostra di solito la riga con il solo indirizzo, senza `host`. Rileggi [45.5 in L45](L45_nat.md#l45_5).

</details>

<a id="r-l47-03"></a>
**Controllo lampo · R-L47-03**

Un contatore conta i byte entrati da un'interfaccia. Alle 10:00 vale 1.000.000, alle 10:01 vale 7.000.000. Quanti bit al secondo sono entrati, in media?

<details>
<summary>Riscontro</summary>

6.000.000 byte in 60 secondi = 100.000 byte/s = **800.000 bit/s**, cioè 800 kbit/s. Ricorda il fattore 8 fra byte e bit. Rileggi [6.2 in L06](L06_velocita_e_misure.md#l06_2).

</details>

---

<a id="l47_2"></a>
## 47.2 Manager, agent e MIB

**SNMP** (*Simple Network Management Protocol*, protocollo semplice di gestione della rete) permette a un programma centrale di **leggere** lo stato degli apparati, di **ricevere** avvisi da loro e, se lo si permette, di **cambiare** alcune impostazioni. Ci sono due ruoli.

- Il **manager** (o **NMS**, *Network Management System*) è il programma centrale: in officina, il pannello su `SRV-GESTIONE`. Fa le domande e raccoglie gli avvisi.
- L'**agent** è un piccolo programma dentro ogni apparato gestito: router, switch, access point, anche stampanti e gruppi di continuità. Risponde alle domande e manda gli avvisi.

**La MIB.** Che cosa si può chiedere a un agent? Tutto ciò che sta nella sua **MIB** (*Management Information Base*): un catalogo di variabili, organizzato ad albero, che descrive l'apparato. Ci sono il nome, da quanto tempo è acceso, le interfacce, lo stato di ciascuna, i byte entrati e usciti, gli errori, la temperatura, la memoria libera… Una parte della MIB è **standard** e uguale per tutti i costruttori; ogni costruttore aggiunge poi i suoi rami.

**L'OID.** Ogni variabile ha un indirizzo nell'albero, l'**OID** (*Object Identifier*): una sequenza di numeri separati da punti, che si legge come un percorso dalla radice. Per esempio `1.3.6.1.2.1.1.5.0` è il **nome** dell'apparato. I nomi dei rami aiutano a leggerlo: `iso(1).org(3).dod(6).internet(1).mgmt(2).mib-2(1).system(1).sysName(5)`, più lo `.0` finale, che indica l'unico esemplare di quella variabile.

<a id="t-l47-01"></a>
**Tabella 47.1 · T-L47-01** · alcune variabili della MIB standard

| Nome | OID | Che cosa contiene |
| --- | --- | --- |
| `sysDescr` | `1.3.6.1.2.1.1.1.0` | descrizione dell'apparato e del software |
| `sysUpTime` | `1.3.6.1.2.1.1.3.0` | da quanto tempo l'agent è attivo, in centesimi di secondo |
| `sysContact` | `1.3.6.1.2.1.1.4.0` | chi contattare |
| `sysName` | `1.3.6.1.2.1.1.5.0` | il nome (l'hostname) |
| `sysLocation` | `1.3.6.1.2.1.1.6.0` | dove si trova |
| `ifDescr` | `1.3.6.1.2.1.2.2.1.2.`*n* | nome dell'interfaccia numero *n* |
| `ifAdminStatus` | `1.3.6.1.2.1.2.2.1.7.`*n* | stato voluto dalla configurazione: 1 = up, 2 = down (spenta con `shutdown`) |
| `ifOperStatus` | `1.3.6.1.2.1.2.2.1.8.`*n* | stato reale dell'interfaccia: 1 = up, 2 = down |
| `ifInOctets` | `1.3.6.1.2.1.2.2.1.10.`*n* | byte entrati, contatore a 32 bit |
| `ifHCInOctets` | `1.3.6.1.2.1.31.1.1.1.6.`*n* | byte entrati, contatore a 64 bit (*HC*, *high capacity*) |

Per le interfacce, l'ultimo numero *n* è l'**indice** dell'interfaccia (*ifIndex*), un numero che l'agent assegna a ciascuna: è come il numero di una riga in una tabella. Non coincide con il numero della porta: negli esempi di questa lezione, su `R1-OFFICINA` l'indice **3** è quello di `G0/0/0`, l'interfaccia verso il provider. Quindi `ifHCInOctets.3` sono i byte entrati da `G0/0/0`. Il manager scopre quale indice ha ogni interfaccia leggendo `ifDescr`.

<a id="f-l47-01"></a>
**Figura 47.1**

![Albero della MIB: dalla radice si scende per iso 1, org 3, dod 6, internet 1, mgmt 2, mib-2 1; da qui il ramo system con sysName, OID 1.3.6.1.2.1.1.5.0, e il ramo interfaces con stato e contatori di ogni interfaccia. Un ramo separato, private.enterprises, contiene le variabili dei costruttori, come Cisco con il numero 9.](../figure/L47/F-L47-01.svg)

Un pezzo dell'albero della MIB: il percorso numerato dalla radice fino a `sysName` e alle variabili delle interfacce.

<a id="q-l47-01"></a>
**Ferma e prova · Q-L47-01** · *scelta singola*

Dove «vive» la MIB di uno switch?

- **A.** Sul manager: è il database del programma di monitoraggio.
- **B.** Nel file di configurazione dello switch.
- **C.** Su Internet, in un archivio pubblico di Cisco.
- **D.** Nello switch: è il catalogo delle variabili che il suo agent può fornire.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il manager conosce la **descrizione** delle MIB (per tradurre i numeri in nomi), ma i valori stanno nell'apparato.
- **B.** La configurazione dice come si comporta lo switch; la MIB descrive anche stato e contatori, che nella configurazione non ci sono.
- **C.** Le **definizioni** delle MIB si scaricano da Cisco e dagli standard, ma i valori di uno switch stanno nello switch.
- **D.** Corretta: l'agent espone le variabili della sua MIB, con i valori di quel momento.

</details>

---

<a id="l47_3"></a>
## 47.3 Domande e avvisi: le operazioni di SNMP

SNMP lavora in due modi.

**Le interrogazioni** (*polling*). Il manager chiede, l'agent risponde. Il manager decide quando e quanto spesso: in officina ogni cinque minuti.

- **Get**: «dammi il valore di questo OID».
- **GetNext**: «dammi la variabile che viene **dopo** questo OID nell'albero». Ripetendola si percorre un ramo intero senza conoscerne in anticipo il contenuto, per esempio tutte le interfacce. È ciò che fanno i programmi detti *walk*.
- **GetBulk** (da v2c): «dammi in un colpo solo molte variabili successive». Fa con una domanda ciò che con GetNext richiederebbe decine di domande.
- **Set**: «metti questo valore in questo OID». Per esempio spegnere un'interfaccia. Funziona solo se l'agent lo permette.
- L'agent risponde a tutte con una **Response**.

**Le notifiche.** È l'agent a parlare per primo, senza che nessuno chieda, quando succede qualcosa: un'interfaccia che cade o risale, un riavvio, una soglia superata.

- **Trap**: un avviso «spara e dimentica». L'agent lo manda e non sa se è arrivato.
- **Inform** (da v2c): un avviso con **ricevuta**. Il manager risponde con una conferma; se la conferma non arriva, l'agent lo rimanda, per un numero limitato di volte. Costa un po' di più, ma è molto più difficile che si perda.

Ecco la risposta a **P-L47-01**: è la **B**. Quando l'interfaccia `G0/0/2` è caduta, `R1-OFFICINA` ha mandato subito una **Trap** (*linkDown*) al pannello, che ha colorato la linea senza aspettare il giro successivo di domande. Che il giro di domande cadesse proprio in quel secondo (**A**) è possibile, ma sarebbe una coincidenza: con un giro ogni cinque minuti, di solito il ritardo sarebbe stato di minuti. Il pannello non legge i syslog (**C**), come ha detto il tecnico; e non fa ping ogni secondo (**D**).

Ecco la risposta a **P-L47-02**: è la **D**. Ogni interfaccia ha un **contatore** di byte entrati e usciti, che cresce a ogni byte (`ifHCInOctets`, `ifHCOutOctets`). Di solito torna a zero solo se l'apparato si riavvia o se arriva al suo massimo. Il pannello lo legge ogni cinque minuti con una Get e divide la differenza per il tempo: ottiene la velocità media. Un avviso per ogni pacchetto (**A**) sommergerebbe la rete; catturare tutto (**C**) sarebbe un altro mestiere, molto più pesante; e il provider (**B**) non c'entra con il pannello dell'officina.

<a id="t-l47-02"></a>
**Tabella 47.2 · T-L47-02** · chi parla, verso quale porta

| Messaggio | Da → a | Porta UDP di destinazione |
| --- | --- | --- |
| Get, GetNext, GetBulk, Set | manager → agent | **161** |
| Response | agent → manager | la porta da cui è partita la domanda |
| Trap, Inform | agent → manager | **162** |
| conferma di un Inform | manager → agent | la porta da cui è partito l'Inform |

SNMP usa **UDP**: le domande sono piccole, e se una risposta si perde il manager rifà la domanda al giro successivo. Un modo semplice per ricordare le porte: l'**agent ascolta** sulla **161**, il **manager ascolta** sulla **162**.

<a id="f-l47-02"></a>
**Figura 47.2**

![Il manager interroga periodicamente l'agent del router, sulla porta UDP 161, e riceve le risposte con i contatori. Quando un'interfaccia cade, il router manda di sua iniziativa una trap alla porta UDP 162 del manager, che aggiorna subito lo schema.](../figure/L47/F-L47-02.svg)

Interrogazioni e notifiche: il manager chiede ogni cinque minuti sulla porta 161; l'agent avvisa subito sulla porta 162.

<a id="es-l47-01"></a>
**Esempio svolto · ES-L47-01** · dal contatore al grafico

Il pannello legge `ifHCInOctets.3`, cioè il contatore dell'interfaccia verso il provider, `G0/0/0` (indice 3), due volte a cinque minuti di distanza.

| Ora | Valore letto |
| --- | --- |
| 10:00:00 | 815.204.337.912 |
| 10:05:00 | 816.929.337.912 |

1. **Differenza:** 816.929.337.912 − 815.204.337.912 = **1.725.000.000** byte.
2. **In bit:** × 8 = 13.800.000.000 bit.
3. **Al secondo:** cinque minuti sono 300 secondi; 13.800.000.000 ÷ 300 = **46.000.000** bit/s = **46 Mbit/s**.

È il punto delle 10:05 sul grafico: la linea, da 100 Mbit/s in entrata (L06), era occupata in media per un po' meno della metà.

**Il ragionamento in breve:** un contatore non dice la velocità, dice il totale; la velocità è la differenza fra due letture, diviso il tempo, per 8. E il grafico mostra una **media** su cinque minuti: un picco di dieci secondi a 100 Mbit/s si «spalma» e non si vede.

<a id="q-l47-02"></a>
**Ferma e prova · Q-L47-02** · *abbinamento*

Abbina l'operazione alla sua descrizione.

| Operazione | Descrizione |
| --- | --- |
| 1. Get | a. avviso con ricevuta, ripetuto se non confermato |
| 2. Set | b. avviso senza ricevuta, mandato dall'agent |
| 3. Trap | c. lettura del valore di un OID |
| 4. Inform | d. scrittura di un valore in un OID |

<details>
<summary>Riscontro</summary>

**1–c, 2–d, 3–b, 4–a.**

</details>

---

<a id="l47_4"></a>
## 47.4 Tre versioni, due modi di proteggersi

Di SNMP si usano ancora tre versioni. La differenza che conta di più è **come l'agent decide di chi fidarsi**.

**SNMPv1 e SNMPv2c: la community.** Il manager allega a ogni domanda una parola, la **community** (*community string*), e l'agent risponde solo se coincide con una di quelle configurate. Di solito se ne configurano due tipi: una di **sola lettura** (RO, *read-only*: permette Get e simili) e, se proprio serve, una di **lettura e scrittura** (RW, *read-write*: permette anche Set). La community è a tutti gli effetti una password, ma viaggia **in chiaro**: chiunque catturi un pacchetto SNMP la legge.

La **v2c** (la «c» sta proprio per *community*) ha la stessa sicurezza della v1, ma aggiunge **GetBulk**, gli **Inform** e i contatori a **64 bit**. È la versione più diffusa fra quelle vecchie.

**SNMPv3: utenti, autenticazione e cifratura.** Al posto della community ci sono **utenti**, ciascuno con un livello di sicurezza.

<a id="t-l47-03"></a>
**Tabella 47.3 · T-L47-03** · i tre livelli di sicurezza di SNMPv3

| Livello | Parola chiave IOS | Autenticazione | Cifratura | In pratica |
| --- | --- | --- | --- | --- |
| **noAuthNoPriv** | `noauth` | no (basta il nome utente) | no | poco meglio di una community |
| **authNoPriv** | `auth` | **sì** (con un codice calcolato con SHA o MD5) | no | si sa chi parla e che il messaggio non è stato alterato, ma si legge |
| **authPriv** | `priv` | **sì** | **sì** (AES o DES) | il livello da usare |

*Auth* sta per autenticazione: ogni messaggio porta un codice calcolato con la password dell'utente, così l'agent sa che viene davvero da lui e che nessuno l'ha modificato per strada. *Priv* sta per *privacy*: il contenuto è cifrato, e chi cattura il pacchetto non legge niente.

<a id="t-l47-04"></a>
**Tabella 47.4 · T-L47-04** · le tre versioni a confronto

| | v1 | v2c | v3 |
| --- | --- | --- | --- |
| Chi è ammesso | community | community | utenti |
| Autenticazione vera | no | no | sì (`auth`, `priv`) |
| Cifratura | no | no | sì (`priv`) |
| GetBulk e Inform | no | sì | sì |
| Contatori a 64 bit | no | sì | sì |

<a id="q-l47-03"></a>
**Ferma e prova · Q-L47-03** · *scelta singola*

Quale versione e livello garantiscono che chi cattura il traffico SNMP **non** possa leggere i valori?

- **A.** v2c con una community lunga e complicata.
- **B.** v3 con livello authNoPriv.
- **C.** v3 con livello authPriv.
- **D.** v1 con una community di sola lettura.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** In v2c tutto viaggia in chiaro, community compresa: la lunghezza non cambia niente per chi cattura.
- **B.** authNoPriv autentica, ma non cifra: i valori si leggono.
- **C.** Corretta: *priv* vuol dire cifratura.
- **D.** La sola lettura limita che cosa si può fare, non chi può leggere il traffico.

</details>

> **Errore tipico · «La community di sola lettura è innocua».** Con la community RO non si cambia niente, ma si **legge** tutto: nomi, indirizzi, tabelle di routing, a volte informazioni sugli utenti. È una mappa della rete regalata a chi la trova. E molti apparati, in passato, uscivano di fabbrica con le community `public` (RO) e `private` (RW): sono le prime che un attaccante prova.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi a voce: su quale porta ascolta l'agent? Che differenza c'è fra una Trap e un Inform? Quale livello di v3 cifra?

---

<a id="l47_5"></a>
## 47.5 Configurare SNMPv2c su IOS

Il tecnico vuole prima provare il pannello in modo semplice, con la v2c, e solo dopo passare alla v3. Su un apparato Cisco l'agent SNMP è spento finché non scrivi il primo comando `snmp-server`; per rispondere alle domande gli serve poi almeno una community o un utente.

```
R1-OFFICINA(config)# access-list 10 remark Chi puo interrogare con SNMP
R1-OFFICINA(config)# access-list 10 permit host 192.168.10.234
R1-OFFICINA(config)# snmp-server community Esempio-Solo-Lab-7 RO 10
R1-OFFICINA(config)# snmp-server location Officina Rossi, armadio dell'ufficio
R1-OFFICINA(config)# snmp-server contact tecnico@officinarossi.example
R1-OFFICINA(config)# snmp-server enable traps snmp linkdown linkup
R1-OFFICINA(config)# snmp-server host 192.168.10.234 version 2c Esempio-Solo-Lab-7
```

- L'ACL 10, un'ACL standard come quella del NAT (L45), sceglie il solo `SRV-GESTIONE`. Citata alla fine di `snmp-server community`, fa sì che l'agent risponda **solo** a lui, anche se qualcun altro conoscesse la community.
- `snmp-server community Esempio-Solo-Lab-7 RO 10`: la community, di sola lettura, limitata dall'ACL 10. È una parola d'esempio, da non riusare: in una rete vera è una password, e va scelta e custodita come tale.
- `snmp-server location` e `snmp-server contact` riempiono `sysLocation` e `sysContact`: il pannello li mostra accanto all'apparato.
- `snmp-server enable traps snmp linkdown linkup`: l'agent manderà le notifiche di interfaccia caduta e risalita. Con il solo `snmp-server enable traps` si accendono **tutte** le notifiche disponibili: sono tante, e conviene sceglierle.
- `snmp-server host 192.168.10.234 version 2c Esempio-Solo-Lab-7`: le notifiche vanno a `SRV-GESTIONE`, in v2c, con quella community. Senza altre parole sono Trap; con `informs` dopo l'indirizzo diventano Inform.

Il controllo:

```
R1-OFFICINA# show snmp host
Notification host: 192.168.10.234       udp-port: 162   type: trap
user: Esempio-Solo-Lab-7        security model: v2c

R1-OFFICINA# show snmp location
Officina Rossi, armadio dell'ufficio
```

In `show snmp host` la porta di destinazione è la **162**, e la community compare come «user»: in v2c ne fa le veci. Il comando `show snmp` mostra invece i contatori dei pacchetti SNMP entrati e usciti, utili per capire se il manager sta davvero interrogando.

<a id="q-l47-04"></a>
**Ferma e prova · Q-L47-04** · *trova l'errore*

Su `SW3-OFFICINA` qualcuno ha scritto:

```
snmp-server community public RW
```

Elenca tre problemi di questa riga.

<details>
<summary>Riscontro</summary>

1. **`public`** è la community più nota del mondo: è la prima che si prova.
2. **`RW`**: chi la conosce può anche **cambiare** valori con Set, per esempio spegnere interfacce. Per il monitoraggio basta RO.
3. **Nessuna ACL**: l'agent risponde a chiunque possa raggiungerlo, non solo a `SRV-GESTIONE`.

A questo si aggiunge che, essendo v2c, la community viaggia in chiaro. La correzione minima: togliere la riga (`no snmp-server community public RW`) e scriverne una RO, con una community seria e un'ACL; meglio ancora passare alla v3.

</details>

---

<a id="l47_6"></a>
## 47.6 Configurare SNMPv3

Il pannello funziona, e il tecnico passa alla v3 con il livello **authPriv**. In IOS la v3 si configura in tre pezzi: una **vista** (che cosa si può leggere), un **gruppo** (con quale livello di sicurezza e quale vista) e un **utente** (con le sue password, dentro il gruppo).

```
R1-OFFICINA(config)# snmp-server view TUTTO iso included
R1-OFFICINA(config)# snmp-server group GESTIONE v3 priv read TUTTO access 10
R1-OFFICINA(config)# snmp-server user pannello GESTIONE v3 auth sha Esempio-Solo-Lab-8 priv aes 128 Esempio-Solo-Lab-9
R1-OFFICINA(config)# snmp-server host 192.168.10.234 version 3 priv pannello
R1-OFFICINA(config)# no snmp-server host 192.168.10.234 version 2c Esempio-Solo-Lab-7
R1-OFFICINA(config)# no snmp-server community Esempio-Solo-Lab-7
```

- `snmp-server view TUTTO iso included`: una vista chiamata `TUTTO` che comprende l'albero intero, a partire da `iso`. Si potrebbe limitare a certi rami.
- `snmp-server group GESTIONE v3 priv read TUTTO access 10`: il gruppo `GESTIONE` richiede il livello **priv** (authPriv), può leggere la vista `TUTTO`, e solo dagli indirizzi scelti dall'ACL 10. Non ha una vista in scrittura: nessuno può fare Set.
- `snmp-server user pannello GESTIONE v3 auth sha … priv aes 128 …`: l'utente `pannello`, nel gruppo `GESTIONE`, con una password per l'autenticazione (SHA) e una per la cifratura (AES a 128 bit). Le due password dell'esempio vanno sostituite con password vere; sul pannello si inseriscono le stesse.
- `snmp-server host … version 3 priv pannello`: le notifiche vanno a `SRV-GESTIONE` in v3, autenticate e cifrate, con l'utente `pannello`.
- Le ultime due righe tolgono la v2c: lasciarla accesa vorrebbe dire lasciare aperta la porta che la v3 voleva chiudere.

```
R1-OFFICINA# show snmp user

User name: pannello
Engine ID: 80000009030000A3D1F25B60
storage-type: nonvolatile        active
Authentication Protocol: SHA
Privacy Protocol: AES128
Group-name: GESTIONE
```

Si legge: l'utente esiste, è attivo, usa SHA per l'autenticazione e AES a 128 bit per la cifratura, quindi è un utente **authPriv**. L'*Engine ID* è l'identità dell'agent nella v3; IOS la ricava da sé, di solito dal MAC dell'apparato.

> **Sotto il cofano · L'utente che non si vede.** Cerca `snmp-server user` in `show running-config`: non c'è. IOS non mostra nella configurazione gli utenti SNMPv3 con autenticazione, come `pannello`: li conserva a parte e li mostra solo con `show snmp user`. (Le versioni più recenti, dalla 17.15.3 e dalla 17.17.1, li mostrano solo se li crei quando sull'apparato è già attiva la cifratura delle password di tipo 6; gli utenti creati prima restano nascosti finché non li riconfiguri.) Conseguenza pratica: se ricopi la configurazione di un router su un altro (L48), gli utenti v3 vanno ricreati a mano. Le loro chiavi, del resto, sono calcolate anche dall'Engine ID, che è diverso su ogni apparato. Annotalo nella documentazione.

> **Nel mondo reale · Dopo SNMP.** SNMP ha più di trent'anni ed è ancora ovunque, perché tutto lo parla, dalla stampante al gruppo di continuità. Ma il modello «chiedo ogni cinque minuti» mostra i suoi limiti nelle reti grandi: troppi apparati, medie troppo lunghe. Gli apparati moderni sanno anche **spingere** i loro dati da soli, di continuo, verso un raccoglitore: è la **telemetria**, che vedrai in L75 insieme a NetFlow.

<a id="cg-l47-01"></a>
**Caso guidato · CG-L47-01** · lo stesso su `SW1-UFFICIO`

Configura `SW1-UFFICIO` come `R1-OFFICINA`: v3 authPriv, solo `SRV-GESTIONE` può interrogare, trap di interfaccia verso di lui. Usa la stessa ACL, lo stesso gruppo e lo stesso utente (con le stesse password d'esempio).

```
SW1-UFFICIO(config)# access-list 10 permit host ________
SW1-UFFICIO(config)# snmp-server view TUTTO ________ included
SW1-UFFICIO(config)# snmp-server group GESTIONE v3 ________ read TUTTO access ________
SW1-UFFICIO(config)# snmp-server user pannello ________ v3 auth sha Esempio-Solo-Lab-8 priv aes 128 Esempio-Solo-Lab-9
SW1-UFFICIO(config)# snmp-server enable traps snmp ________ ________
SW1-UFFICIO(config)# snmp-server host 192.168.10.234 version 3 ________ pannello
```

<details>
<summary>Riscontro</summary>

```
SW1-UFFICIO(config)# access-list 10 permit host 192.168.10.234
SW1-UFFICIO(config)# snmp-server view TUTTO iso included
SW1-UFFICIO(config)# snmp-server group GESTIONE v3 priv read TUTTO access 10
SW1-UFFICIO(config)# snmp-server user pannello GESTIONE v3 auth sha Esempio-Solo-Lab-8 priv aes 128 Esempio-Solo-Lab-9
SW1-UFFICIO(config)# snmp-server enable traps snmp linkdown linkup
SW1-UFFICIO(config)# snmp-server host 192.168.10.234 version 3 priv pannello
```

Controlli: scrivi `priv` sia nel gruppo sia nella riga `snmp-server host`, perché il livello del gruppo è il **minimo** richiesto e uno più basso non basta; il nome del gruppo nella riga dell'utente deve coincidere con quello creato. Le password sono le stesse di `R1-OFFICINA`, ma ogni switch avrà il suo Engine ID: il pannello lo scopre da sé al primo contatto.

</details>

---

<a id="l47_7"></a>
## 47.7 Rischi e buone pratiche

SNMP è nato quando le reti erano piccole e fidate. Usato male, diventa una delle porte più comode per chi attacca.

<a id="t-l47-05"></a>
**Tabella 47.5 · T-L47-05** · i rischi di SNMP e le difese

| Rischio | Perché | Difesa |
| --- | --- | --- |
| Community intercettata | v1 e v2c la mandano in chiaro | v3 con authPriv |
| Community indovinata | `public`, `private`, nomi dell'azienda | community lunghe e casuali; meglio v3 |
| Modifiche non volute | una community RW permette Set: spegnere interfacce, e su molti apparati perfino copiare o sostituire la configurazione | niente RW; in v3, nessuna vista in scrittura |
| Interrogazioni da chiunque | l'agent risponde a tutti quelli che lo raggiungono | ACL su community e gruppi; filtri sulla porta UDP 161 (L56) |
| Uso come «amplificatore» in un attacco | una piccola GetBulk produce una risposta grande, e su UDP l'origine si può falsificare | mai SNMP raggiungibile da Internet |
| Notifiche perse | le Trap non sono confermate | Inform per gli eventi importanti; il polling come rete di sicurezza |

In officina il tecnico applica tutte le difese: solo v3 authPriv, solo lettura, solo da `SRV-GESTIONE`, e nessuna risposta a chi chiede da Internet. Su quest'ultimo punto serve attenzione. Gli switch hanno indirizzi privati e da fuori non si raggiungono. `R1-OFFICINA` invece ha un indirizzo pubblico **suo**, `198.51.100.37`: una domanda mandata alla sua porta 161 gli arriva, e il PAT di L45 non la ferma. Oggi la fa ignorare l'ACL 10, che ammette solo `SRV-GESTIONE`; il tecnico vuole anche un filtro esplicito sull'interfaccia esterna, che scriverai in L56.

<a id="ct-l47-01"></a>
**Caso tuo · CT-L47-01** · il riquadro grigio

Dopo il passaggio alla v3, sul pannello il riquadro di `SW3-OFFICINA` è **grigio** («nessuna risposta SNMP»), mentre il ping verso di lui funziona. Gli altri apparati sono verdi. Su `SW3-OFFICINA` trovi:

```
SW3-OFFICINA# show access-lists 10
Standard IP access list 10
    10 permit 192.168.10.243
SW3-OFFICINA# show running-config | include snmp-server
snmp-server group GESTIONE v3 priv read TUTTO access 10
snmp-server view TUTTO iso included
snmp-server enable traps snmp linkdown linkup
snmp-server host 192.168.10.234 version 3 priv pannello
SW3-OFFICINA# show snmp user

User name: pannello
Engine ID: 8000000903000062EC71A2C1
storage-type: nonvolatile        active
Authentication Protocol: SHA
Privacy Protocol: AES128
Group-name: GESTIONE
```

Trova la causa e scrivi la correzione. Un collega dice: «Il ping risponde, quindi SNMP è a posto». Dove sbaglia?

<details>
<summary>Soluzione</summary>

L'utente e il gruppo sono giusti, ma l'**ACL 10** sceglie `192.168.10.243` invece di `192.168.10.234`: due cifre scambiate. Il gruppo accetta domande solo dagli indirizzi scelti dall'ACL, quindi l'agent ignora le Get del pannello, che non riceve risposta.

```
SW3-OFFICINA(config)# no access-list 10
SW3-OFFICINA(config)# access-list 10 permit host 192.168.10.234
```

Il collega sbaglia perché il **ping** usa ICMP: dice che lo switch è acceso e raggiungibile, non che l'agent accetta le domande di quel manager. L'ACL 10 è citata solo nel gruppo SNMP, quindi non tocca il ping. Neppure una **Trap** ricevuta proverebbe che il polling funziona: la spedisce l'agent di sua iniziativa, verso la porta UDP 162, senza che il pannello chieda niente. La prova giusta, dopo la correzione, è una Get dal pannello.

</details>

---

<a id="l47_8"></a>
## 47.8 Laboratorio: interrogare un router

<a id="a-l47-01"></a>
**Attività · A-L47-01** · SNMPv2c e il MIB Browser di Packet Tracer

Riapri `L46_syslog_ntp.pkt`, salvato alla fine di A-L46-01 (o il file di partenza: per questa attività NTP e syslog non servono). Packet Tracer ha sui PC e sui server, nella scheda *Desktop*, un piccolo manager: il **MIB Browser**.

1. Su `R1-OFFICINA`: `snmp-server community Esempio-Solo-Lab-7 RO`. Il router simulato non accetta il numero dell'ACL in fondo alla riga: per questo qui la community è **senza** il filtro di 47.5. Tienilo a mente per il passo 6.
2. Su `SRV-GESTIONE`, *Desktop* → **MIB Browser**. In *Advanced*: indirizzo `192.168.10.237`, porta 161, community di lettura `Esempio-Solo-Lab-7`, versione v2 (o v2c). Conferma.
3. Nell'albero a sinistra scendi fino a `system` e fai **Get** su `sysName` e `sysUpTime`. Annota OID e valori.
4. Scendi fino alla tabella delle interfacce e fai **Get** su `ifOperStatus` di `GigabitEthernet0/0/0`; poi spegni quell'interfaccia sul router (`shutdown`) e ripeti. Non spegnere `G0/0/1`: è la strada fra il router e `SRV-GESTIONE`. Riaccendila.
5. Cambia la community nel MIB Browser in una parola sbagliata e ripeti un Get.
6. Da `PC-PROVA`, *Desktop* → **MIB Browser**, ripeti un Get con la community **giusta**. Prima prevedi: risponde? E sul vero `R1-OFFICINA`, configurato come in 47.5?

<details>
<summary>Che cosa aspettarsi</summary>

3. `sysName` (`.1.3.6.1.2.1.1.5.0`) = `R1-OFFICINA`; `sysUpTime` in centesimi di secondo (o già convertito in giorni e ore, secondo la versione).
4. `ifOperStatus` vale **1** (up), poi **2** (down) dopo lo `shutdown`. Packet Tracer può mostrare il nome del valore invece del numero.
5. Nessuna risposta: l'agent ignora le community sbagliate, senza dire niente. Il MIB Browser aspetta e segnala un tempo scaduto.
6. Il router **risponde anche a `PC-PROVA`**: chi conosce la parola legge tutto, da qualunque posto. Su un router vero, con `access-list 10 permit host 192.168.10.234` e `RO 10`, la stessa domanda resterebbe senza risposta. È il motivo per cui la community non si configura mai senza un'ACL.

Packet Tracer supporta SNMP in modo semplificato. GetBulk c'è, e lo puoi provare dal MIB Browser con la versione v2. SNMPv3 e la configurazione delle Trap arrivano con la versione 9.2, ma nessun server simulato **riceve** le Trap: per quelle resta la teoria di 47.3.

</details>

<a id="a-l47-02"></a>
**Attività · A-L47-02** · variante senza istruzioni

Sullo stesso file, senza passi guidati:

1. fai in modo che `SW1-UFFICIO` risponda al MIB Browser di `SRV-GESTIONE` con una community diversa da quella del router, di sola lettura; poi scrivi sul quaderno come la limiteresti al solo server su uno switch vero;
2. trova con il MIB Browser l'**ifIndex** della porta a cui è collegato `SRV-GESTIONE` e leggi quanti byte sono entrati da quella porta;
3. lancia da `SRV-GESTIONE` `ping -n 100 192.168.10.237`, ripeti la lettura un minuto dopo la prima e calcola la velocità media in bit/s.

<details>
<summary>Che cosa aspettarsi</summary>

1. Sullo switch simulato: `snmp-server community <altra-parola> RO`; nel MIB Browser l'indirizzo dello switch, `192.168.10.226`, e la nuova community. Su uno switch vero: un'ACL con `permit host 192.168.10.234` e `snmp-server community <altra-parola> RO <numero ACL>`.
2. Percorrendo `ifDescr` (nel MIB Browser scegli la versione v2 e l'operazione *Get Bulk*) trovi la riga con il nome della porta, per esempio `FastEthernet0/3`: il numero finale dell'OID è l'ifIndex. Con quel numero leggi `ifInOctets`.
3. La differenza dei due valori, per 8, diviso i secondi trascorsi. Un ping manda pacchetti piccoli, uno al secondo: aspettati poche centinaia di bit/s (circa 600–1000, contando anche l'altro traffico mandato dal server, per esempio le domande del MIB Browser). Il calcolo è quello di ES-L47-01. Se nel tuo MIB Browser l'agent non risponde per `ifInOctets`, fai il conto con `packets input, … bytes` di `show interfaces`: è lo stesso contatore.

</details>

---

<a id="l47_9"></a>
## 47.9 Spiegalo con parole tue

<a id="e-l47-01"></a>
**Spiegalo con parole tue · E-L47-01** · *risposta aperta*

Marta chiede: «Il pannello ha due modi di sapere le cose, mi ha detto il tecnico. Quali, e perché servono tutti e due?». Rispondi in 5–7 righe, usando le parole domanda, avviso, contatore e porta.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- descrive le **domande** periodiche del pannello agli apparati (polling), utili per i **contatori** e i grafici;
- descrive l'**avviso** che l'apparato manda da solo quando succede qualcosa (trap);
- spiega che servono entrambi: le domande danno il quadro continuo e recuperano gli avvisi persi, gli avvisi danno la velocità;
- facoltativo: cita le due **porte**, 161 per le domande e 162 per gli avvisi.

**Esempio:** «Il pannello fa domande: ogni cinque minuti chiede a ogni apparato come sta e quanti dati sono passati, e dai contatori disegna i grafici. Ma cinque minuti sono tanti, se si rompe qualcosa. Così ogni apparato, quando succede un guaio, manda lui un avviso al pannello, senza aspettare la domanda: è quello che ha fatto diventare rossa la linea della carrozzeria in un secondo. Gli avvisi però possono perdersi, e allora la domanda successiva fa da rete di sicurezza. Le domande arrivano agli apparati sulla porta 161, gli avvisi arrivano al pannello sulla 162.»

</details>

---

<a id="l47_r2"></a>
## Riepilogo

- **Manager** (NMS): il programma centrale che chiede e raccoglie. **Agent**: dentro ogni apparato, risponde e avvisa. **MIB**: il catalogo ad albero delle variabili dell'apparato. **OID**: l'indirizzo numerico di una variabile (`1.3.6.1.2.1.1.5.0` = `sysName`).
- **Interrogazioni** (manager → agent, **UDP 161**): Get, GetNext, GetBulk (v2c+), Set; risposta con Response. **Notifiche** (agent → manager, **UDP 162**): Trap (senza conferma), Inform (con conferma, v2c+).
- La velocità di un'interfaccia si ricava da due letture di un **contatore** di byte: differenza × 8 ÷ secondi. I contatori a 64 bit (`ifHC…`) evitano il giro del contatore sulle linee veloci.
- **v1/v2c:** **community** in chiaro, RO o RW. **v2c** aggiunge GetBulk, Inform, contatori a 64 bit. **v3:** utenti e livelli **noAuthNoPriv**, **authNoPriv**, **authPriv** (autenticazione e cifratura).
- IOS v2c: `snmp-server community <c> RO <acl>`, `snmp-server host <ip> version 2c <c>`, `snmp-server enable traps …`. IOS v3: `snmp-server view`, `snmp-server group … v3 priv`, `snmp-server user … auth sha … priv aes 128 …`, `snmp-server host … version 3 priv <utente>`. Gli utenti v3 si vedono con `show snmp user`; di norma non compaiono nella configurazione.
- Rischi: community in chiaro o indovinabili, RW, agent aperto a tutti, SNMP esposto su Internet. Difese: v3 authPriv, sola lettura, ACL, filtri.

---

<a id="l47_v"></a>
## 47.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L46, L22, L45 e L26. Annota la sicurezza, poi controlla nel paragrafo 47.11.

<a id="v-l47-01"></a>
### V-L47-01 · scelta singola

Su quale porta UDP il manager riceve Trap e Inform?

- **A.** 161
- **B.** 514
- **C.** 162
- **D.** 123

<a id="v-l47-02"></a>
### V-L47-02 · vero o falso, con motivazione

«Una Trap viene confermata dal manager; se la conferma non arriva, l'agent la rimanda.»

<a id="v-l47-03"></a>
### V-L47-03 · scelta multipla (più risposte giuste)

Che cosa aggiunge SNMPv2c rispetto a SNMPv1? Seleziona tutte le risposte corrette.

- **A.** L'operazione GetBulk.
- **B.** Gli Inform.
- **C.** La cifratura della community.
- **D.** I contatori a 64 bit.
- **E.** Gli utenti con password.

<a id="v-l47-04"></a>
### V-L47-04 · lettura di un output

```
User name: monitor
Engine ID: 80000009030000B0C1D2E3F4
storage-type: nonvolatile        active
Authentication Protocol: SHA
Privacy Protocol: None
Group-name: SOLA-LETTURA
```

Qual è il livello di sicurezza di questo utente? Che cosa vede chi cattura il traffico SNMP fra lui e l'apparato?

<a id="v-l47-05"></a>
### V-L47-05 · calcolo

Un contatore a 32 bit di byte in uscita, su un'interfaccia da 100 Mbit/s, passa, in cinque minuti, da 4.100.000.000 a 250.000.000. Il contatore non è stato azzerato. Quanti byte sono usciti, e qual è la velocità media in Mbit/s (arrotonda a una cifra decimale)?

<a id="v-l47-06"></a>
### V-L47-06 · scelta singola

Quale operazione usa un programma che vuole elencare **tutte** le interfacce di uno switch, senza sapere in anticipo quante sono?

- **A.** Set
- **B.** Trap
- **C.** GetNext (o GetBulk)
- **D.** Inform

<a id="v-l47-07"></a>
### V-L47-07 · scenario

In un'azienda la community di lettura e scrittura è `private`, senza ACL, e la porta UDP 161 del router di confine è raggiungibile da Internet. Descrivi due cose che un attaccante potrebbe fare e tre correzioni.

<a id="v-l47-08"></a>
### V-L47-08 · abbinamento

Abbina il livello di SNMPv3 alla sua descrizione.

| Livello | Descrizione |
| --- | --- |
| 1. noAuthNoPriv | a. autenticazione e cifratura |
| 2. authNoPriv | b. solo il nome utente, niente autenticazione né cifratura |
| 3. authPriv | c. autenticazione senza cifratura |

<a id="v-l47-09"></a>
### V-L47-09 · ripasso L46 · scelta singola

Sia syslog sia le Trap SNMP avvisano quando cade un'interfaccia. Quale affermazione è corretta?

- **A.** Syslog usa la porta UDP 162, come le Trap.
- **B.** Le Trap hanno le gravità da 0 a 7 come syslog.
- **C.** I messaggi syslog si leggono solo con un manager SNMP.
- **D.** Tutti e due partono dall'apparato senza che nessuno li chieda.

<a id="v-l47-10"></a>
### V-L47-10 · ripasso L22 · scelta singola

Perché per SNMP va bene UDP?

- **A.** Perché domande e risposte sono piccole, e se una si perde basta rifare la domanda.
- **B.** Perché UDP cifra i messaggi.
- **C.** Perché UDP garantisce che le Trap arrivino.
- **D.** Perché TCP non può usare le porte 161 e 162.

<a id="v-l47-11"></a>
### V-L47-11 · ripasso L45 · calcolo

Vuoi che la community SNMP accetti domande da tutta la rete di gestione `192.168.10.224/28` invece che dal solo server. Scrivi la riga dell'ACL standard 11 e indica primo e ultimo indirizzo scelti.

<a id="v-l47-12"></a>
### V-L47-12 · ripasso L26 · scelta singola

Il pannello legge, per l'interfaccia di uno switch, `ifAdminStatus` = 1 (up) e `ifOperStatus` = 2 (down). Che cosa vedresti con `show interfaces` su quella porta?

- **A.** `administratively down, line protocol is down`
- **B.** `down, line protocol is down`
- **C.** `up, line protocol is up`
- **D.** Niente: le porte senza collegamento non compaiono

---

<a id="l47_s"></a>
## 47.11 Soluzioni ragionate

<a id="s-v-l47-01"></a>
### Soluzione V-L47-01

**Risposta corretta: C.**

- **A.** La 161 è quella su cui ascolta l'**agent**, per le domande.
- **B.** La 514 è di syslog.
- **C.** Corretta: il manager ascolta sulla 162.
- **D.** La 123 è di NTP.

Rileggi [47.3](#l47_3).

<a id="s-v-l47-02"></a>
### Soluzione V-L47-02

**Falso.** È la descrizione dell'**Inform**. La Trap parte e basta: l'agent non sa se è arrivata. Rileggi [47.3](#l47_3).

<a id="s-v-l47-03"></a>
### Soluzione V-L47-03

**Risposte corrette: A, B, D.**

- **A.** Corretta.
- **B.** Corretta.
- **C.** In v2c la community viaggia in chiaro, come in v1.
- **D.** Corretta.
- **E.** Gli utenti arrivano con la v3.

Rileggi [47.4](#l47_4).

<a id="s-v-l47-04"></a>
### Soluzione V-L47-04

**authNoPriv**: c'è un protocollo di autenticazione (SHA) ma nessuna cifratura (`Privacy Protocol: None`). Chi cattura il traffico **legge i valori** (nomi, contatori, stati), ma non può fingersi `monitor` né modificare i messaggi senza che l'agent se ne accorga. Rileggi [47.4](#l47_4) e [47.6](#l47_6).

<a id="s-v-l47-05"></a>
### Soluzione V-L47-05

Il valore è sceso senza un azzeramento: il contatore ha fatto il **giro** (dopo 4.294.967.295 riparte da 0), e uno solo: a 100 Mbit/s in cinque minuti escono al massimo 3.750.000.000 byte, meno di un giro intero. Byte usciti: (4.294.967.296 − 4.100.000.000) + 250.000.000 = 194.967.296 + 250.000.000 = **444.967.296** byte. Velocità: 444.967.296 × 8 ÷ 300 ≈ 11.865.795 bit/s ≈ **11,9 Mbit/s**. Con un contatore a 64 bit il problema non si porrebbe. Rileggi [ES-L47-01](#es-l47-01).

<a id="s-v-l47-06"></a>
### Soluzione V-L47-06

**Risposta corretta: C.**

- **A.** Set scrive, non legge.
- **B.** La Trap la manda l'agent, quando vuole lui.
- **C.** Corretta: GetNext percorre l'albero una variabile alla volta; GetBulk ne chiede molte in un colpo.
- **D.** Anche l'Inform è una notifica dell'agent.

Rileggi [47.3](#l47_3).

<a id="s-v-l47-07"></a>
### Soluzione V-L47-07

**Che cosa può fare un attaccante:** leggere tutto ciò che la MIB espone (interfacce, indirizzi, routing: una mappa della rete); **cambiare** valori con Set, per esempio spegnere interfacce o, su molti apparati, copiare o sostituire la configurazione; usare il router come amplificatore in un attacco verso terzi.

**Correzioni** (ne bastano tre): togliere la community RW o sostituirla con una RO; usare SNMPv3 authPriv; limitare con un'ACL gli indirizzi ammessi; bloccare la porta UDP 161 dall'esterno; cambiare le community prevedibili. Rileggi [47.7](#l47_7).

<a id="s-v-l47-08"></a>
### Soluzione V-L47-08

**1–b, 2–c, 3–a.**

<a id="s-v-l47-09"></a>
### Soluzione V-L47-09

**Risposta corretta: D.**

- **A.** Syslog usa la 514; la 162 è delle notifiche SNMP.
- **B.** Le gravità da 0 a 7 sono di syslog.
- **C.** I messaggi syslog si leggono con un server syslog, o sull'apparato con `show logging`.
- **D.** Corretta: sono entrambi messaggi spontanei dell'apparato.

Rileggi [46.4 in L46](L46_syslog_ntp.md#l46_4).

<a id="s-v-l47-10"></a>
### Soluzione V-L47-10

**Risposta corretta: A.**

- **A.** Corretta.
- **B.** UDP non cifra niente; la cifratura in SNMP la fa la v3, se configurata.
- **C.** È il contrario: UDP non garantisce niente, ed è per questo che esistono gli Inform.
- **D.** Anche TCP ha le sue porte 161 e 162: usare UDP è stata una scelta di chi ha progettato SNMP, non un obbligo.

Rileggi [22.3 in L22](L22_tcp_udp.md#l22_3).

<a id="s-v-l47-11"></a>
### Soluzione V-L47-11

`access-list 11 permit 192.168.10.224 0.0.0.15`. Una /28 ha maschera `255.255.255.240`; wildcard 255 − 240 = **15**. Sceglie da **`192.168.10.224`** a **`192.168.10.239`**. Rileggi [45.5 in L45](L45_nat.md#l45_5).

<a id="s-v-l47-12"></a>
### Soluzione V-L47-12

**Risposta corretta: B.**

- **A.** *Administratively down* corrisponderebbe a `ifAdminStatus` = 2 (down), cioè una porta spenta con `shutdown`.
- **B.** Corretta: la porta è accesa (stato amministrativo up) ma non ha il collegamento (stato operativo down), per esempio con il cavo staccato.
- **C.** Con `ifOperStatus` = 2 la porta non è operativa.
- **D.** `show interfaces` elenca tutte le porte, anche quelle senza cavo.

Rileggi [26.3 in L26](L26_interfacce.md#l26_3).

---

<a id="l47_k"></a>
## 47.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L47-01 | Manager e agent? | Il programma centrale che chiede e raccoglie; il programma nell'apparato che risponde e avvisa |
| K-L47-02 | MIB e OID? | Catalogo ad albero delle variabili dell'apparato; indirizzo numerico di una variabile |
| K-L47-03 | OID di `sysName`? | `1.3.6.1.2.1.1.5.0` |
| K-L47-04 | Porte di SNMP? | UDP 161 verso l'agent (domande); UDP 162 verso il manager (Trap e Inform) |
| K-L47-05 | Trap o Inform: quale è confermato? | L'Inform |
| K-L47-06 | Che cosa aggiunge v2c a v1? | GetBulk, Inform, contatori a 64 bit (la community resta in chiaro) |
| K-L47-07 | Livelli di SNMPv3? | noAuthNoPriv, authNoPriv, authPriv |
| K-L47-08 | Come si limita chi può interrogare? | Un'ACL alla fine di `snmp-server community` o con `access` nel gruppo v3 |
| K-L47-09 | Dove si vedono gli utenti SNMPv3? | Con `show snmp user`; di norma non nella running-config |
| K-L47-10 | Velocità da un contatore? | (valore 2 − valore 1) × 8 ÷ secondi |

---

<a id="l47_f"></a>
## Fonti della lezione

- J. Case e altri, *A Simple Network Management Protocol (SNMP)*, RFC 1157, 1990 (v1).
- J. Case e altri, *Introduction to Community-based SNMPv2*, RFC 1901, 1996; R. Presuhn (a cura di), *Version 2 of the Protocol Operations for SNMP*, RFC 3416, 2002 (GetBulk, Inform).
- D. Harrington e altri, *An Architecture for Describing SNMP Management Frameworks*, RFC 3411, 2002; U. Blumenthal, B. Wijnen, *User-based Security Model (USM) for SNMPv3*, RFC 3414, 2002 (livelli di sicurezza, chiavi legate all'Engine ID); RFC 3826 (AES per USM).
- B. Wijnen, R. Presuhn, K. McCloghrie, *View-based Access Control Model (VACM) for SNMP*, RFC 3415, 2002 (il livello del gruppo è il minimo richiesto), https://www.rfc-editor.org/rfc/rfc3415.
- K. McCloghrie, M. Rose, *MIB-II*, RFC 1213, 1991; K. McCloghrie, F. Kastenholz, *The Interfaces Group MIB*, RFC 2863, 2000 (contatori a 64 bit).
- R. Presuhn (a cura di), *Transport Mappings for SNMP*, RFC 3417, 2002 (porte UDP 161 e 162).
- Cisco, *SNMP Configuration Guide, Cisco IOS XE 17*, e *Network Management Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)*: `snmp-server community`, `view`, `group`, `user`, `host`, `enable traps`; utenti v3 non mostrati nella running-config.
- Cisco Packet Tracer, guida in linea: MIB Browser, https://tutorials.ptnetacad.net/help/default/config_PCs.htm; comandi `snmp-server`, https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm; novità della 9.2, https://tutorials.ptnetacad.net/help/default/whatsNew.htm.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 5.4.

Gli output sono ricostruiti e abbreviati. Engine ID, contatori, community e password sono d'esempio.

---

[← Lezione 46 · Syslog e orologi](L46_syslog_ntp.md) · [Indice](../README.md#indice) · [Lezione 48 · Gestire configurazioni e software →](L48_configurazioni_software.md)
