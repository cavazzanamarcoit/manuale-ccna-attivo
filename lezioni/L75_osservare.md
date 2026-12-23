<a id="l75"></a>
# Lezione 75 · Osservare la rete

*Parte XI · Oltre l'esame*

| | |
| --- | --- |
| **Durata** | Circa due ore. La pausa naturale è dopo il paragrafo 75.4. |
| **Ti serve** | Quaderno, calcolatrice e Packet Tracer, per il laboratorio 75.8. |
| **Prima di questa lezione** | [L47 SNMP](L47_snmp.md#l47). Aiutano anche [L46](L46_syslog_ntp.md#l46) (syslog e NTP) e [L71](L71_qos.md#l71) (la coda sull'upload). |
| **Esame CCNA v2.0** | Oltre l'esame. Riprende l'obiettivo 5.4 (SNMP) e lo porta più avanti: dal «quanto» al «chi», e dal dato all'allarme. |

**Alla fine di questa lezione saprai:**

1. dire che cos'è un **flusso** e leggere i dati di **NetFlow**;
2. configurare la raccolta dei flussi su un router IOS XE, scegliendo interfacce e verso;
3. spiegare la differenza fra **interrogare** (SNMP) e **ricevere** i dati (**telemetria**), e quando serve la seconda;
4. scegliere lo strumento giusto fra syslog, SNMP, NetFlow e telemetria;
5. costruire una **linea di base** e una dashboard che risponde a domande;
6. scrivere un **allarme utile**: pochi, chiari, e con un'azione.

---

<a id="l75_1"></a>
## 75.1 Il problema di oggi: chi consuma la banda?

Mercoledì, ore 10. Chiama Nadia, dal negozio di gomme:

> «Ogni mattina il gestionale è una lumaca. Dopo pranzo torna normale. I clienti aspettano.»

Il gestionale sta in officina; Nadia lo raggiunge con il tunnel su Internet di [66.7](L66_progetto_finale.md#l66_7). Apri il pannello di L47 e guardi l'interfaccia di `R1-OFFICINA` verso il provider. L'upload è un altopiano: **19 Mbit/s** dalle 8 fin quasi all'una. È tutto quello che lo shaping di L71 lascia passare.

Marta ha già un colpevole: «I clienti in sala d'attesa. Guardano video tutto il giorno. Da domani il Wi-Fi lo spengo».

Tu ti fermi un momento. I video che i clienti **guardano** riempiono il download, non l'upload. Ma anche questo è solo un ragionamento. Il pannello ti dice **quanto** traffico passa; non ti dice **di chi**. È come il contatore dell'acqua: sai che il consumo è alto, non quale rubinetto è aperto.

«Dammi un giorno», dici. «Prima guardiamo.»

<a id="l75_p"></a>
### Prova a indovinare

<a id="p-l75-01"></a>
**Prova a indovinare · P-L75-01** · *previsione*

Vuoi sapere **quale dispositivo** riempie la linea. Quale informazione basta raccogliere?

- **A.** Una copia completa di tutti i pacchetti.
- **B.** Il contatore dell'interfaccia, letto ogni secondo invece che ogni cinque minuti.
- **C.** Per ogni conversazione: chi, con chi, su quali porte, quanti byte.
- **D.** I messaggi syslog del router.

<a id="p-l75-02"></a>
**Prova a indovinare · P-L75-02** · *previsione*

Il pannello manda un'e-mail ogni volta che una linea supera l'80%. Ne arrivano circa quaranta al giorno. Che cosa succede dopo un mese?

- **A.** La rete va meglio, perché ogni problema viene segnalato e corretto in tempo.
- **B.** Nessuno le legge più, e quella importante si perde fra le altre.
- **C.** Le linee smettono di superare l'80%.
- **D.** Il server di posta si blocca.

Le risposte arriveranno nei paragrafi 75.2 e 75.7.

<a id="l75_r"></a>
### Cosa ti serve già sapere

<a id="r-l75-01"></a>
**Controllo lampo · R-L75-01**

Come fa il pannello a ricavare i Mbit/s dai contatori SNMP di un'interfaccia?

<details>
<summary>Riscontro</summary>

Legge due volte il contatore dei byte, fa la **differenza**, la moltiplica per 8 e la divide per i secondi trascorsi. Il risultato è una **media** su quell'intervallo. Rileggi [47.3 in L47](L47_snmp.md#l47_3).

</details>

<a id="r-l75-02"></a>
**Controllo lampo · R-L75-02**

Quali valori distinguono una conversazione TCP da tutte le altre?

<details>
<summary>Riscontro</summary>

Indirizzo IP e porta di origine, indirizzo IP e porta di destinazione, più il protocollo (TCP). Rileggi [22.2 in L22](L22_tcp_udp.md#l22_2).

</details>

<a id="r-l75-03"></a>
**Controllo lampo · R-L75-03**

Guardando i pacchetti che escono **dalla porta WAN** di R1 dopo il PAT, riconosceresti il PC di Marta?

<details>
<summary>Riscontro</summary>

No: dopo la traduzione l'origine è per tutti `198.51.100.37`. Per sapere chi è, devi guardare **prima** del NAT, sulle interfacce interne. Rileggi [45.5 in L45](L45_nat.md#l45_5).

</details>

---

<a id="l75_2"></a>
## 75.2 Il flusso: la bolletta delle conversazioni

Pensa alla bolletta telefonica dettagliata. Non contiene le parole dette: contiene chi ha chiamato chi, quando, per quanto tempo. Per scoprire chi ha speso tanto, basta quella.

**NetFlow** fa lo stesso con la rete. Il router raggruppa i pacchetti in **flussi** (*flow*). Un flusso è un insieme di pacchetti che hanno in comune certi valori, le **chiavi**: di solito indirizzo IP di origine e di destinazione, protocollo, porte di origine e di destinazione, interfaccia d'ingresso. Per ogni flusso il router tiene una riga con i totali: quanti byte, quanti pacchetti, quando è cominciato e quando è finito.

Un flusso ha **un verso**. Una conversazione fra due dispositivi ne produce quindi **due**, uno per direzione.

Ecco la risposta a **P-L75-01**: è la **C**. Bastano i dati della bolletta. Copiare tutti i pacchetti (**A**) risponderebbe, ma a che prezzo: a 19 Mbit/s sono circa 8,5 GB all'ora, con dentro le comunicazioni di tutti. Leggere il contatore più spesso (**B**) dà un grafico più fine dello **stesso** totale. I messaggi syslog (**D**) raccontano eventi, non volumi.

<a id="t-l75-01"></a>
**Tabella 75.1 · T-L75-01** · il giro di NetFlow

| Pezzo | Dove sta | Che cosa fa |
| --- | --- | --- |
| **Cache dei flussi** | nel router | una riga per ogni flusso in corso |
| **Esportatore** (*exporter*) | nel router | quando un flusso finisce, o dopo un certo tempo, ne spedisce la riga |
| **Collettore** (*collector*) | su un server | riceve le righe e le conserva |
| **Analizzatore** | sullo stesso server, di solito | le somma e ne fa classifiche e grafici |

Le righe partono in pacchetti **UDP**. Non esiste una porta obbligatoria: si usano spesso la 2055 o la 9996, basta che router e collettore siano d'accordo. I formati che incontrerai sono **NetFlow versione 9** e **IPFIX**, lo standard IETF che ne è nato.

<a id="f-l75-01"></a>
**Figura 75.1**

![Il router inoltra i pacchetti di tre dispositivi verso Internet e, per ogni conversazione, tiene una riga con indirizzi, porte e byte. Le righe, non i pacchetti, vengono spedite in UDP al collettore su SRV-GESTIONE, che mostra una classifica: il server del gestionale è il primo.](../figure/L75/F-L75-01.svg)

I pacchetti passano, il router aggiorna la riga del loro flusso. Al collettore arrivano le righe, non i pacchetti.

> **Errore tipico · «NetFlow legge quello che scrivo».** No: indirizzi, porte e quantità, non il contenuto. Ma **non è innocuo**. Sapere che una certa persona parla ogni giorno con un certo servizio, e a che ora, è un'informazione personale. Si raccoglie per uno scopo dichiarato, si conserva per il tempo che serve, si limita chi può vederla. Nelle aziende, controlli di questo tipo hanno regole precise: prima di attivarli Marta chiede al suo consulente.

<a id="q-l75-01"></a>
**Ferma e prova · Q-L75-01** · *scelta singola*

Il PC di Marta scarica un file da un sito con una sola connessione TCP. Quanti flussi registra un router che osserva **tutti e due** i versi?

- **A.** Due, uno per verso.
- **B.** Uno solo, perché è una connessione sola.
- **C.** Uno per pacchetto.
- **D.** Nessuno, finché la connessione non si chiude.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: richieste e conferme in un verso, dati nell'altro. Origine e destinazione si scambiano, quindi le chiavi sono diverse.
- **B.** La connessione è una, ma un flusso NetFlow ha un verso solo.
- **C.** Il senso del flusso è proprio raggruppare i pacchetti.
- **D.** La riga nasce con il primo pacchetto. La chiusura serve a decidere quando esportarla.

</details>

---

<a id="l75_3"></a>
## 75.3 Configurare la raccolta su `R1-OFFICINA`

Su IOS XE la versione attuale si chiama **Flexible NetFlow**: scegli tu chiavi e contatori. I pezzi da scrivere sono tre, più l'applicazione.

```
R1-OFFICINA(config)# flow record CONVERSAZIONI
R1-OFFICINA(config-flow-record)# match ipv4 source address
R1-OFFICINA(config-flow-record)# match ipv4 destination address
R1-OFFICINA(config-flow-record)# match ipv4 protocol
R1-OFFICINA(config-flow-record)# match transport source-port
R1-OFFICINA(config-flow-record)# match transport destination-port
R1-OFFICINA(config-flow-record)# match interface input
R1-OFFICINA(config-flow-record)# collect counter bytes long
R1-OFFICINA(config-flow-record)# collect counter packets long
R1-OFFICINA(config-flow-record)# collect timestamp absolute first
R1-OFFICINA(config-flow-record)# collect timestamp absolute last
R1-OFFICINA(config-flow-record)# exit
R1-OFFICINA(config)# flow exporter VERSO-SRV
R1-OFFICINA(config-flow-exporter)# destination 192.168.10.234
R1-OFFICINA(config-flow-exporter)# source GigabitEthernet0/0/1.99
R1-OFFICINA(config-flow-exporter)# transport udp 2055
R1-OFFICINA(config-flow-exporter)# exit
R1-OFFICINA(config)# flow monitor CHI-CONSUMA
R1-OFFICINA(config-flow-monitor)# record CONVERSAZIONI
R1-OFFICINA(config-flow-monitor)# exporter VERSO-SRV
R1-OFFICINA(config-flow-monitor)# cache timeout active 60
R1-OFFICINA(config-flow-monitor)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.10
R1-OFFICINA(config-subif)# ip flow monitor CHI-CONSUMA input
```

- **`flow record`**: quali dati. Con `match` le **chiavi**, con `collect` ciò che si annota per ogni flusso: byte e pacchetti sommati, ora del primo e dell'ultimo pacchetto. Senza le due righe `timestamp` alcuni collettori non sanno collocare il flusso nel tempo.
- **`flow exporter`**: dove spedire. `source` fissa l'indirizzo di origine, come per syslog; il formato, se non dici altro, è la versione 9.
- **`flow monitor`**: unisce i due. `cache timeout active 60` fa spedire ogni 60 secondi la riga di un flusso **ancora in corso**. Il valore predefinito è di 30 minuti: con una copia che dura ore, la classifica sarebbe sempre in ritardo.
- **`ip flow monitor … input`** lo applica. La stessa riga va su `.20`, `.30`, `.40`, `.50` e su `G0/0/2`, da dove arriva la carrozzeria.

**Perché in ingresso sulle interfacce interne?** Per quello che hai detto in R-L75-03: lì i pacchetti hanno ancora il loro vero indirizzo. Sulla WAN c'è di mezzo il PAT: sul cavo sembrano tutti di R1, e quale indirizzo registri un monitor messo in uscita può dipendere dal modello. In ingresso, all'interno, il dubbio non c'è.

C'è un limite: da lì passa **tutto** ciò che il router instrada, anche il traffico fra una VLAN e l'altra. Per sapere chi riempie Internet, nel collettore tieni solo le destinazioni **fuori** dalle reti private. E il traffico di Rossi Gomme? Nadia è dall'altra parte del tunnel: le risposte che il gestionale le manda si vedono qui, con destinazione `192.168.30.x`, e anche quelle occupano l'upload.

Altri due dettagli: `R2-OFFICINA` può diventare il gateway in ogni momento, quindi vuole la stessa configurazione; e i flussi IPv6 richiedono un record e un monitor gemelli, con `match ipv6 …`.

<a id="q-l75-02"></a>
**Ferma e prova · Q-L75-02** · *scelta singola*

Un collega cattura con Wireshark i pacchetti **sul cavo** fra `R1-OFFICINA` e il provider. In quelli diretti verso Internet vede un'unica origine, `198.51.100.37`. Perché?

- **A.** L'esportatore di NetFlow ha sostituito gli indirizzi con il proprio.
- **B.** Wireshark nasconde gli indirizzi privati.
- **C.** Nel record manca `collect counter bytes long`.
- **D.** Su quel cavo il PAT ha già tradotto gli indirizzi.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** L'esportatore spedisce le righe dei flussi; non tocca i pacchetti in transito.
- **B.** Non nasconde niente: mostra ciò che passa sul cavo.
- **C.** Quel comando fa contare i byte al router; non cambia le origini.
- **D.** Corretta: per questo NetFlow si applica in ingresso sulle interfacce interne, prima della traduzione.

</details>

---

<a id="l75_4"></a>
## 75.4 Il colpevole

Il giorno dopo, alle 10:30, guardi la cache del router:

```
R1-OFFICINA# show flow monitor CHI-CONSUMA cache sort highest counter bytes long top 5
```

(`sort … top 5` ordina e taglia l'elenco. Se la tua versione non lo accetta, usa `show flow monitor CHI-CONSUMA cache` e cerca a mano i numeri più grandi.) L'output vero elenca un flusso alla volta, un campo per riga. Riscritto in tabella, e abbreviato, dice questo:

| Origine | Destinazione | Porta dest. | Ingresso | Byte |
| --- | --- | --- | --- | --- |
| `192.168.10.170` | `203.0.113.140` | 443 | Gi0/0/1.10 | 12 755 000 |
| `192.168.10.170` | `203.0.113.140` | 443 | Gi0/0/1.10 | 12 748 600 |
| `192.168.10.170` | `203.0.113.140` | 443 | Gi0/0/1.10 | 12 741 200 |
| `192.168.10.170` | `203.0.113.140` | 443 | Gi0/0/1.10 | 12 698 400 |
| `192.168.10.130` | `203.0.113.75` | 443 | Gi0/0/2 | 10 902 300 |

Quattro righe hanno la stessa origine e la stessa destinazione: sono connessioni diverse, aperte in parallelo, ciascuna con la sua porta di origine (qui omessa). La cache mostra i **flussi**, uno per uno, e solo quelli dell'ultimo minuto. Per sapere quanto ha mandato in tutto ogni **dispositivo** serve la somma, e la fa il collettore.

Eccola: traffico verso l'esterno, dalle 10:20 alle 10:30, sommato per origine.

<a id="t-l75-02"></a>
**Tabella 75.2 · T-L75-02** · dieci minuti di upload

| Chi | Byte in 10 minuti | Velocità media | Quota |
| --- | --- | --- | --- |
| `192.168.10.170`, gestionale → `203.0.113.140` | 1020 MB | 13,6 Mbit/s | 71,6% |
| `192.168.10.130`, PC di Luca | 217,5 MB | 2,9 Mbit/s | 15,3% |
| VLAN 40, tutti i clienti | 67,5 MB | 0,9 Mbit/s | 4,7% |
| gestionale → negozio (`192.168.30.0/24`) | 60 MB | 0,8 Mbit/s | 4,2% |
| tutti gli altri | 60 MB | 0,8 Mbit/s | 4,2% |
| **Totale** | **1425 MB** | **19,0 Mbit/s** | **100%** |

<a id="es-l75-01"></a>
**Esempio svolto · ES-L75-01** · dai byte alla risposta

**Domanda:** il server del gestionale ha mandato 1020 MB in dieci minuti. A che velocità? E quanto durerà, se deve spedire 30 GB?

1. In bit: 1020 MB × 8 = 8160 Mbit.
2. Al secondo: 8160 ÷ 600 = **13,6 Mbit/s**.
3. 30 GB × 8 = 240 000 Mbit; 240 000 ÷ 13,6 ≈ 17 650 s, cioè circa **4 ore e 54 minuti**.
4. Partendo alle 8:00 finisce verso le **12:54**. È la forma del grafico: un altopiano dalle 8 fin quasi all'una, e «dopo pranzo torna normale».

**Il ragionamento in breve:** un'ipotesi è buona quando spiega **anche** l'orario, non solo la quantità.

30 GB, alle 8 di mattina, verso un servizio di backup. Ti suona familiare? Sfoglia il quaderno fino alla lezione 6: è **lo stesso backup** del caso di [6.6 in L06](L06_velocita_e_misure.md#l06_6). Lo avevi fatto spostare alla sera. Chiami il fornitore del programma: un aggiornamento, dieci giorni fa, ha rimesso le impostazioni di fabbrica, compreso l'orario. Le otto del mattino.

Riportate l'orario alle 20:00. Il giorno dopo l'upload del mattino sta fra 4 e 6 Mbit/s e Nadia manda un messaggio di una parola sola: «Vola».

I clienti in sala d'attesa pesavano per il 4,7%. Il Wi-Fi resta acceso. Marta ride: «E io che stavo per togliere i video ai clienti».

> **Nel mondo reale · Perché la QoS non bastava.** In L71 la voce ha la precedenza, e infatti al telefono nessuno si è lamentato. Il gestionale di Nadia, invece, sta nella classe comune, insieme al backup, che apriva molte connessioni in parallelo e quindi si prendeva molte delle quote di banda di quella classe. La QoS ordina il traffico; non ti dice se quel traffico **doveva esserci**.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: che cosa contiene la riga di un flusso? Perché il monitor va in ingresso sulle interfacce interne?

---

<a id="l75_5"></a>
## 75.5 Chiedere o ricevere: la telemetria

SNMP funziona a domande: ogni cinque minuti il pannello chiede, il router risponde ([47.3](L47_snmp.md#l47_3)). Per l'officina va benissimo. Con trecento apparati e migliaia di interfacce, chiedere in continuazione diventa pesante; così si chiede di rado, e ciò che succede fra una domanda e l'altra sparisce.

Facciamo il conto. In cinque minuti la linea sta a 19 Mbit/s per **un** minuto e a 4 per gli altri quattro. La media è (19 + 4 × 4) ÷ 5 = **7 Mbit/s**. Sul grafico è una mattina tranquilla. Chi era al telefono in quel minuto non sarebbe d'accordo.

La **telemetria** (*streaming telemetry*) rovescia il rapporto: ci si abbona **una volta sola** ai dati che interessano, e da lì in poi è l'apparato a **spingerli** verso il collettore. L'abbonamento può chiederlo il collettore, oppure lo scrivi tu nella configurazione dell'apparato.

<a id="t-l75-03"></a>
**Tabella 75.3 · T-L75-03** · interrogare e ricevere

| | SNMP, interrogazioni | Telemetria |
| --- | --- | --- |
| Chi comincia | il manager, a ogni giro | l'apparato, dopo l'abbonamento |
| Intervallo tipico | minuti | secondi, oppure **a ogni cambiamento** |
| Come sono descritti i dati | MIB e OID | modelli **YANG** ([74.8](L74_python_api.md#l74_8)) |
| Trasporto | UDP | di solito connessioni TCP, spesso gRPC, anche cifrate |
| Serve | quasi ogni apparato lo parla | apparati recenti e un collettore adatto |

I dati possono partire **periodicamente** (un contatore ogni 10 secondi) oppure **al cambiamento** (*on-change*: lo stato di un'interfaccia, solo quando cambia). Il secondo modo non si presta ai contatori, che cambiano a ogni pacchetto.

Su IOS XE un abbonamento configurato nell'apparato ha questa forma:

```
R1-OFFICINA(config)# netconf-yang
R1-OFFICINA(config)# telemetry ietf subscription 101
R1-OFFICINA(config-mdt-subs)# encoding encode-kvgpb
R1-OFFICINA(config-mdt-subs)# filter xpath /interfaces-ios-xe-oper:interfaces/interface/statistics
R1-OFFICINA(config-mdt-subs)# stream yang-push
R1-OFFICINA(config-mdt-subs)# update-policy periodic 1000
R1-OFFICINA(config-mdt-subs)# receiver ip address 192.168.10.234 57000 protocol grpc-tcp
```

Non impararlo a memoria. Leggi le tre righe che contano: **che cosa** (`filter xpath`: le statistiche delle interfacce), **ogni quanto** (`update-policy`), **a chi** (`receiver`). L'intervallo è in **centesimi di secondo**: 1000 vuol dire dieci secondi. È la trappola più comune di questo comando.

`grpc-tcp` spedisce **in chiaro**. Qui il tragitto è tutto dentro la VLAN di gestione; altrove si usa la variante con TLS.

**Serve all'officina?** Per ora no, e dirlo fa parte del mestiere. Quattro switch, quattro router, un pannello che funziona. Accorciare il giro SNMP a un minuto sulla sola WAN costa niente e risolve quasi tutto. Per i Supermercati Valli, con centinaia di switch, il conto è diverso.

<a id="q-l75-03"></a>
**Ferma e prova · Q-L75-03** · *scelta singola*

Vuoi un campione ogni 30 secondi. Che valore scrivi in `update-policy periodic`?

- **A.** `30`
- **B.** `3000`
- **C.** `300`
- **D.** `30000`

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Sarebbero 0,3 secondi: sotto il minimo ammesso, che è 100 (un secondo).
- **B.** Corretta: 30 secondi × 100 centesimi = 3000.
- **C.** Sono 3 secondi.
- **D.** Sono 300 secondi: cinque minuti. Verrebbe giusto se l'unità fosse il millisecondo, ma non lo è.

</details>

---

<a id="l75_6"></a>
## 75.6 Quale strumento per quale domanda

Ora hai quattro sorgenti. Nessuna sostituisce le altre.

<a id="t-l75-04"></a>
**Tabella 75.4 · T-L75-04** · le quattro sorgenti

| Sorgente | Risponde a | Non dice |
| --- | --- | --- |
| **Syslog** (L46) | che cosa è successo, e quando? | quanto traffico c'era |
| **SNMP** (L47) | quanto? sta bene? | di chi è il traffico |
| **NetFlow** | chi, con chi, quanto? | se un'interfaccia ha errori; il contenuto |
| **Telemetria** | le stesse cose di SNMP e altre, più spesso | niente da sola: serve chi la legge |

Insieme raccontano una storia, a una condizione: che gli orologi siano d'accordo. Senza NTP ([46.6](L46_syslog_ntp.md#l46_6)) non puoi accostare il picco delle 10:20 al messaggio delle 10:21.

<a id="cg-l75-01"></a>
**Caso guidato · CG-L75-01** · anche la carrozzeria

Vuoi i flussi di `R-CARROZZERIA`. Configuri record, esportatore verso `192.168.10.234` porta UDP 2055 e monitor. Sul router la cache si riempie; al collettore non arriva **niente**. Completa.

1. I pacchetti di esportazione partono da `192.168.10.242` ed entrano in R1, dove `CARROZZERIA-IN` li ammette con la riga 7 ([L65](L65_troubleshooting.md#ct-l65-03)). Poi escono dalla sottointerfaccia **____** verso `SRV-GESTIONE`.
2. Lì, da [L73](L73_sicurezza_avanzata.md#es-l73-01), c'è in uscita l'ACL **____**. Fra le righe per la carrozzeria ci sono syslog, Trap, risposte SNMP, TACACS+ e SSH. La riga per la porta 2055 **____**.
3. Li scarta la riga **____**, che ha l'opzione `log`: il fatto ha lasciato una traccia.
4. La correzione, su R1 e R2: `95 permit udp 192.168.10.240 0.0.0.7 host 192.168.10.234 eq ____`.
5. Perché i flussi di **R1** arrivavano lo stesso? Perché un'ACL in uscita non controlla i pacchetti **____**.

<details>
<summary>Riscontro</summary>

1. **`G0/0/1.99`**. 2. **`PROTEGGI-GESTIONE`**; la riga **manca**. 3. **200**, `deny ip any 192.168.10.224 0.0.0.15 log`. 4. **`2055`**. 5. **generati dal router stesso**.

Per `R-GOMME` servirebbero due cose: una riga gemella, con origine `192.168.30.128 0.0.0.31`, e il comando `output-features` nel suo `flow exporter`. I suoi dati devono infatti entrare in un tunnel IPsec che comincia su quello stesso router: senza il comando, l'esportazione non ci passa. Lo stesso comando serve a `R-CARROZZERIA` quando il traffico usa il tunnel di riserva.

Due lezioni. Aprire un servizio nuovo vuol dire anche rivedere le regole che lo attraversano. E UDP non si lamenta: se i dati non arrivano, il mittente non lo sa. Un pannello vuoto non è la prova che non ci sia traffico.

</details>

---

<a id="l75_7"></a>
## 75.7 Dal dato all'allarme utile

Raccogliere è facile. Il difficile è che qualcuno **guardi**, al momento giusto, la cosa giusta.

**La linea di base** (*baseline*). «19 Mbit/s di upload» è un guaio? Dipende: alle dieci di mattina sì, alle nove di sera è il backup. Per riconoscere l'anormale devi conoscere il normale: alcune settimane di dati, divisi per ora e per giorno. È la domanda di ogni buon tecnico, «**rispetto a che cosa?**».

**La dashboard** (il cruscotto). Una buona dashboard risponde a una domanda, non mostra tutto ciò che si può misurare. Quella dell'officina ha quattro riquadri:

1. le sedi sono raggiungibili? (officina, carrozzeria, negozio: verde o rosso);
2. le linee: upload e download di oggi, con la linea di base in grigio sotto;
3. chi consuma: i primi cinque dell'ultima ora;
4. che cosa è cambiato: gli ultimi messaggi syslog importanti e le ultime modifiche.

<a id="f-l75-02"></a>
**Figura 75.2**

![Grafico dell'upload nelle 24 ore. Di solito è fra 4 e 6 megabit al secondo di giorno e 19 dalle 20 alle 23:30. Il giorno anomalo è a 19 dalle 8 alle 12:54. La soglia diurna di 15 viene superata alle 8 e l'allarme parte alle 8:15. La sera il traffico atteso del backup manca.](../figure/L75/F-L75-02.svg)

L'upload dell'officina in uno dei giorni del backup sbagliato, contro la linea di base. Lo stesso valore, 19 Mbit/s, è normale alla sera e anomalo al mattino.

Guarda la sera, nella figura: dove la linea di base sale, il traffico **non c'è**. Anche un'**assenza** è un segnale. Un backup che non parte è più grave di una linea piena, e nessuna soglia del tipo «più di tanto» se ne accorge. Serve un controllo a parte, a un'ora fissa: lo trovi nella tabella 75.5.

**L'allarme.** Ecco la risposta a **P-L75-02**: è la **B**. Quaranta messaggi al giorno, quasi tutti senza conseguenze, insegnano a **ignorare** i messaggi. È la stanchezza da allarmi (*alert fatigue*). Segnalare di più non migliora la rete (**A**), né cambia il traffico (**C**); il server di posta (**D**) sopravvive benissimo, è l'attenzione delle persone a cedere.

Prima di accendere un allarme, rispondi a quattro domande:

1. **Chi** lo riceve?
2. **Che cosa deve fare**, adesso? Se la risposta è «niente», non è un allarme: è una riga sul pannello.
3. **Quanto deve durare** la condizione prima di avvisare?
4. Che cosa deve esserci **scritto**, per cominciare senza cercare altrove?

<a id="t-l75-05"></a>
**Tabella 75.5 · T-L75-05** · prima e dopo

| Prima | Dopo |
| --- | --- |
| «G0/0/0 oltre l'80%», a ogni giro | «Upload oltre 15 Mbit/s da 15 minuti, in orario di lavoro (8–19). Di solito 4–6. Primo: `192.168.10.170`, 72%. Guarda il riquadro 3.» |
| un'e-mail per ogni interfaccia che cambia stato | una notifica solo per le porte **importanti**: linee, trunk, server, access point |
| niente | «Il backup delle 20:00 non risulta completato entro le 2:00» |
| trenta messaggi quando cade la linea del negozio | **uno**: «Negozio non raggiungibile»; gli apparati dietro non gridano |

**Soglia più durata** è la ricetta di base. Un picco di trenta secondi non interessa a nessuno; quindici minuti sì. E quando la condizione finisce, un messaggio di **rientro**. Se un allarme è scattato tre volte e tre volte nessuno ha fatto niente, si corregge o si spegne.

<a id="q-l75-04"></a>
**Ferma e prova · Q-L75-04** · *scelta multipla (più risposte giuste)*

Quali di questi meritano una notifica **immediata** a una persona? Seleziona tutte le risposte corrette.

- **A.** La seconda linea Internet dell'officina è caduta, la prima funziona.
- **B.** Il PC di una scrivania si è spento alle 18:05.
- **C.** `SRV-GESTIONE` non riceve più log da nessun apparato da 20 minuti.
- **D.** La CPU del router è salita al 60% per dieci secondi.
- **E.** Il negozio non è raggiungibile da 5 minuti, in orario di apertura.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta: nessuno se ne accorge, ma l'officina è rimasta **senza riserva**. I guasti nascosti dalla ridondanza sono quelli che un allarme deve scoprire.
- **B.** È la fine della giornata.
- **C.** Corretta: il silenzio totale dice che si è rotta l'osservazione stessa. Fino alla riparazione sei al buio.
- **D.** Breve e senza conseguenze: basta il grafico.
- **E.** Corretta: persone ferme, e un'azione da cominciare subito.

</details>

<a id="ct-l75-01"></a>
**Caso tuo · CT-L75-01** · la piscina comunale

*(Caso inventato.)* Una piscina ha una linea 50/10 Mbit/s, un pannello SNMP con un giro di cinque minuti e 60 allarmi al giorno, tutti ignorati. Ogni sabato alle 15 i tornelli, che interrogano un server su Internet, si bloccano per qualche minuto. Il grafico dell'upload, alle 15, mostra 6 Mbit/s: «la linea è libera», dice il gestore.

1. Perché il grafico può ingannare?
2. Quale strumento aggiungi, e quale domanda gli fai?
3. Scopri che alle 15:00 in punto le telecamere spediscono le registrazioni a un servizio esterno, per due minuti. Scrivi **un** allarme utile, con le quattro risposte.

<details>
<summary>Soluzione</summary>

1. È una **media** su cinque minuti. Due minuti a 10 Mbit/s e tre a 3,3 danno circa 6 di media: (20 + 10) ÷ 5. In quei due minuti la linea è piena.
2. **NetFlow**: chi ha spedito di più verso l'esterno fra le 15:00 e le 15:05 di sabato? E un giro SNMP più fitto, almeno sulla linea Internet.
3. Prima si elimina la causa: si sposta l'invio di notte, o lo si limita. Poi, per esempio: «Upload oltre 8 Mbit/s da 1 minuto, in orario di apertura» (con misure ogni 20–30 secondi, altrimenti un minuto non si vede). Lo riceve chi gestisce l'impianto; deve aprire la classifica e fermare il primo della lista; il messaggio contiene il valore solito e il primo dispositivo. E i 60 allarmi di prima si riducono: quelli senza un'azione diventano riquadri del pannello.

</details>

---

<a id="l75_8"></a>
## 75.8 Laboratorio: i flussi in Packet Tracer

Packet Tracer non conosce Flexible NetFlow in tutti i modelli né la telemetria. Offre però, su alcuni router, la forma **classica** di NetFlow e un piccolo collettore. I concetti sono gli stessi; i comandi no.

<a id="a-l75-01"></a>
**Attività · A-L75-01** · la classifica di chi parla

Usa `L75_netflow.pkt`, oppure costruisci: un router **2811** `R-LAB`; su Fa0/0 (`192.168.10.161/27`) uno switch con `PC-UFFICIO` `.175`, `GESTIONALE` (Server-PT) `.170` e `SRV-GESTIONE` (Server-PT) `.180` *(solo per il laboratorio: così basta una rete)*; su Fa0/1 (`203.0.113.1/24`) un Server-PT `BACKUP` `203.0.113.140`, con HTTP e FTP attivi. Gateway a tutti.

1. Configura il router:

```
R-LAB(config)# interface FastEthernet0/0
R-LAB(config-if)# ip flow ingress
R-LAB(config-if)# exit
R-LAB(config)# ip flow-export destination 192.168.10.180 9996
R-LAB(config)# ip flow-export version 9
```

2. Su `SRV-GESTIONE`, scheda *Desktop*, apri **Netflow Collector** e accendi il servizio.
3. Da `PC-UFFICIO` apri la pagina web di `203.0.113.140`; da `GESTIONALE` fai un ping allo stesso indirizzo e un trasferimento FTP dal *Command Prompt* (`ftp 203.0.113.140`, utente `cisco`, password `cisco`, poi `put` di un file presente in `dir`).
4. Guarda `show ip cache flow` sul router, poi il collettore.

<details>
<summary>Che cosa aspettarsi</summary>

`show ip cache flow` elenca interfaccia, indirizzi, protocollo e porte dei flussi. Nella forma classica protocollo e porte sono in **esadecimale** (L05): `06` è TCP, `11` è UDP (17), `01` ICMP; la porta `0050` è la 80, `0015` la 21. Nel collettore, dopo qualche minuto, compaiono le stesse conversazioni in forma di elenco o di grafico: non appena i flussi scadono, non subito.

Vedi **solo** un verso, quello dall'interno: `ip flow ingress` è su Fa0/0. Per le risposte dovresti metterlo anche su Fa0/1.

Menu, modelli e comandi disponibili cambiano fra versioni di Packet Tracer. Se il tuo router rifiuta `ip flow ingress`, prova un altro modello della serie 2800 o 2900.

</details>

<a id="a-l75-02"></a>
**Attività · A-L75-02** · variante senza istruzioni: la tua linea di base

Sulla **tua** rete di casa, senza installare niente: per tre giorni, a tre ore fisse, misura la velocità di upload e download e il tempo di un ping verso il router e verso un sito. Segna i valori. Poi scrivi **un** allarme che avrebbe senso per casa tua, con le quattro risposte di 75.7.

<details>
<summary>Che cosa aspettarsi</summary>

Con nove misure comincia a vedersi un andamento: spesso la sera la linea è più lenta o il ping verso il sito sale, mentre quello verso il router resta basso (in quel caso il rallentamento sta oltre casa tua). Se il Wi-Fi è coinvolto, ripeti una misura con il cavo.

Un allarme ragionevole: «Il router non raggiunge Internet da 10 minuti; guardo le luci, riavvio **una volta**, poi chiamo il provider». Uno inutile: «il ping ha superato i 40 ms». A chi lo diresti, e per fare che cosa?

</details>

---

<a id="l75_9"></a>
## 75.9 Spiegalo con parole tue

<a id="e-l75-01"></a>
**Spiegalo con parole tue · E-L75-01** · *risposta aperta*

Nadia chiede: «Avevate già il pannello. Perché non si vedeva che era il backup?». Rispondi in 6–8 righe. Usa: quanto, chi, linea di base, allarme.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che il pannello misurava **quanto**, non **chi**;
- spiega in parole semplici che cosa aggiungono i flussi;
- ammette che mancava il confronto con la **linea di base**, e un **allarme**;
- dice che cosa è cambiato, così la prossima volta lo scoprite voi e non lei.

**Esempio:** «Il pannello era come un contatore dell'acqua: ci diceva quanto passava, non quale rubinetto era aperto. Ora il router tiene anche l'elenco di chi parla con chi e quanto manda, senza leggere che cosa dice. In dieci minuti abbiamo visto che era il backup. Ma la colpa è anche nostra: il grafico era pieno da dieci giorni e nessuno lo confrontava con il solito. Adesso c'è la linea di base, e se al mattino la linea resta piena per un quarto d'ora ci arriva un allarme con il nome del primo della lista. La prossima volta ti chiamiamo noi.»

</details>

---

<a id="l75_r2"></a>
## Riepilogo

- **Flusso:** pacchetti con le stesse chiavi (indirizzi, protocollo, porte, interfaccia). Ha **un** verso. Niente contenuto, ma sono comunque dati delicati.
- **NetFlow:** cache nel router → esportatore (UDP) → collettore. Flexible NetFlow: `record`, `exporter`, `monitor`, poi l'interfaccia.
- Si osserva **prima del NAT**, sulle interfacce interne. Occhio al timeout dei flussi lunghi.
- **Telemetria:** l'apparato spinge i dati, descritti con YANG, periodicamente o al cambiamento. Utile quando servono dati fitti da molti apparati.
- **Medie:** un picco breve sparisce in un intervallo lungo.
- **Syslog** che cosa è successo, **SNMP** quanto, **NetFlow** chi. Con gli orologi d'accordo.
- **Linea di base:** «rispetto a che cosa?». Anche un'**assenza** è un segnale.
- **Allarme utile:** chi lo riceve, che cosa deve fare, soglia **più durata**, testo che basta per cominciare.

---

<a id="l75_v"></a>
## 75.10 Verifica della lezione

Undici domande; le ultime quattro ripassano L47, L46, L06 e L71. Annota la sicurezza, poi controlla nel paragrafo 75.11.

<a id="v-l75-01"></a>
### V-L75-01 · scelta singola

Quale domanda trova risposta in NetFlow ma non nei contatori SNMP di un'interfaccia?

- **A.** Quanti Mbit/s passano in questo momento?
- **B.** L'interfaccia ha errori?
- **C.** Chi ha mandato più dati?
- **D.** Da quanto tempo il router è acceso?

<a id="v-l75-02"></a>
### V-L75-02 · calcolo

Un dispositivo risulta aver mandato 450 MB in 5 minuti. Qual è la sua velocità media? Quale quota occupa di un upload da 20 Mbit/s?

<a id="v-l75-03"></a>
### V-L75-03 · abbinamento

| Comando | Che cosa definisce |
| --- | --- |
| 1. `flow record` | a. dove e da quale indirizzo spedire |
| 2. `flow exporter` | b. l'unione dei pezzi, da applicare a un'interfaccia |
| 3. `flow monitor` | c. chiavi e contatori |

<a id="v-l75-04"></a>
### V-L75-04 · scelta singola

Una copia di file dura due ore. Con il timeout attivo lasciato a 30 minuti, che cosa vede il collettore?

- **A.** Niente fino alla fine della copia.
- **B.** Una riga parziale ogni 30 minuti.
- **C.** Una riga per ogni pacchetto.
- **D.** Solo i primi 30 minuti, poi più niente.

<a id="v-l75-05"></a>
### V-L75-05 · vero o falso, con motivazione

«NetFlow non registra il contenuto, quindi si può attivare senza preoccuparsi della riservatezza.»

<a id="v-l75-06"></a>
### V-L75-06 · trova l'errore

Un'azienda ha questo allarme: «Interfaccia verso Internet oltre il 50%: e-mail a tutto l'ufficio, ogni cinque minuti, finché dura». Trova tre difetti e riscrivilo.

<a id="v-l75-07"></a>
### V-L75-07 · scelta singola

Quale situazione giustifica di più la telemetria al posto delle interrogazioni SNMP?

- **A.** Un ufficio con uno switch e un router.
- **B.** Una stampante di cui vuoi sapere, una volta al giorno, il livello del toner.
- **C.** Un router che sa parlare solo SNMP.
- **D.** Centinaia di apparati recenti, di cui servono dati ogni pochi secondi.

<a id="v-l75-08"></a>
### V-L75-08 · ripasso L47 · scelta singola

Un'interfaccia cade. Quale messaggio fa sì che il manager lo sappia subito, con una **conferma** di ricezione?

- **A.** Inform
- **B.** Trap
- **C.** GetBulk
- **D.** Set

<a id="v-l75-09"></a>
### V-L75-09 · ripasso L46 · scelta singola

Il picco sul grafico è alle 10:20. Il messaggio syslog che potrebbe spiegarlo è alle 8:47, su uno switch che non usa NTP. Che cosa concludi?

- **A.** Il messaggio non c'entra: gli orari sono diversi.
- **B.** Il messaggio è la causa: ha impiegato un'ora e mezza ad arrivare.
- **C.** Il grafico è sbagliato.
- **D.** Ancora niente: prima controlli l'orologio dello switch.

<a id="v-l75-10"></a>
### V-L75-10 · ripasso L06 · calcolo

Con l'upload della sera tutto libero, a 19 Mbit/s, quanto dura il backup da 30 GB? Partendo alle 20:00, finisce prima di mezzanotte?

<a id="v-l75-11"></a>
### V-L75-11 · ripasso L71 · scelta singola

Durante il backup del mattino le telefonate erano perfette e il gestionale di Nadia lentissimo. Perché?

- **A.** Le telefonate usano la seconda linea, quella del provider B.
- **B.** Il gestionale usa UDP e la voce TCP.
- **C.** La voce aveva la precedenza, il gestionale no.
- **D.** Lo shaping rallenta solo il traffico del negozio.

---

<a id="l75_s"></a>
## 75.11 Soluzioni ragionate

<a id="s-v-l75-01"></a>
### Soluzione V-L75-01

**Risposta corretta: C.**

- **A.** È il mestiere dei contatori SNMP.
- **B.** Anche gli errori sono contatori dell'interfaccia.
- **C.** Corretta: servono gli indirizzi, e li ha solo il flusso.
- **D.** È una variabile SNMP classica.

Rileggi [75.6](#l75_6).

<a id="s-v-l75-02"></a>
### Soluzione V-L75-02

450 MB × 8 = 3600 Mbit; 3600 ÷ 300 s = **12 Mbit/s**. Su 20 Mbit/s è il **60%**. Rileggi [75.4](#l75_4).

<a id="s-v-l75-03"></a>
### Soluzione V-L75-03

**1–c, 2–a, 3–b.** Rileggi [75.3](#l75_3).

<a id="s-v-l75-04"></a>
### Soluzione V-L75-04

**Risposta corretta: B.**

- **A.** Il timeout attivo serve proprio a non aspettare la fine.
- **B.** Corretta, quindi i dati arrivano in ritardo: per vedere quasi in diretta lo si abbassa, per esempio a 60 secondi.
- **C.** Un flusso raggruppa i pacchetti.
- **D.** Dopo ogni riga parziale il conteggio riprende.

Rileggi [75.3](#l75_3).

<a id="s-v-l75-05"></a>
### Soluzione V-L75-05

**Falso.** Chi parla con chi, quando e quanto è già un'informazione sulle persone. Serve uno scopo dichiarato, una durata di conservazione, pochi che possono leggere, e il parere di chi segue gli obblighi dell'azienda. Rileggi [75.2](#l75_2).

<a id="s-v-l75-06"></a>
### Soluzione V-L75-06

Difetti: la **soglia** è bassa e senza confronto con il solito; manca la **durata**; si ripete ogni cinque minuti; lo riceve **chi non può farci niente**; non dice che cosa fare. (Ne bastano tre.) Una riscrittura: «Linea Internet oltre il 90% da 15 minuti in orario di lavoro (di solito 35%). Primo: … Apri la classifica e verifica se il traffico è previsto». A **una** persona, una volta sola, con un messaggio di rientro. Rileggi [75.7](#l75_7).

<a id="s-v-l75-07"></a>
### Soluzione V-L75-07

**Risposta corretta: D.**

- **A.** Bastano poche interrogazioni.
- **B.** Un valore che cambia in settimane non ha bisogno di secondi.
- **C.** Se non la supporta, la domanda è chiusa.
- **D.** Corretta: molti apparati, dati fitti, modelli adatti.

Rileggi [75.5](#l75_5).

<a id="s-v-l75-08"></a>
### Soluzione V-L75-08

**Risposta corretta: A.**

- **A.** Corretta: il manager conferma, e senza conferma l'agent ripete.
- **B.** Parte subito, ma nessuno conferma.
- **C.** È una domanda del manager, non un avviso.
- **D.** Scrive un valore.

Rileggi [47.3 in L47](L47_snmp.md#l47_3).

<a id="s-v-l75-09"></a>
### Soluzione V-L75-09

**Risposta corretta: D.**

- **A.** È vero solo se gli orologi sono giusti.
- **B.** Un messaggio syslog non viaggia per un'ora e mezza.
- **C.** Non hai nessun indizio contro il grafico.
- **D.** Corretta: senza NTP l'orologio può sbagliare di molto. Confronta l'ora dello switch con quella vera e correggi gli orari. Poi configura NTP.

Rileggi [46.5 in L46](L46_syslog_ntp.md#l46_5).

<a id="s-v-l75-10"></a>
### Soluzione V-L75-10

30 GB × 8 = 240 000 Mbit; 240 000 ÷ 19 ≈ 12 632 s ≈ **3 ore e 31 minuti**. Dalle 20:00 finisce verso le **23:31**: sì, se nient'altro usa la linea. L'allarme «non completato entro le 2:00» lascia un buon margine. Rileggi [6.6 in L06](L06_velocita_e_misure.md#l06_6).

<a id="s-v-l75-11"></a>
### Soluzione V-L75-11

**Risposta corretta: C.**

- **A.** La seconda linea è una riserva.
- **B.** È il contrario: la voce viaggia su UDP, il gestionale su TCP.
- **C.** Corretta: la voce ha una coda a priorità, mentre il gestionale divideva la classe comune con il backup. La QoS ha protetto ciò che le avevi detto di proteggere, e niente altro.
- **D.** Lo shaping riguarda tutta l'uscita verso Internet.

Rileggi [71.8 in L71](L71_qos.md#l71_8).

---

<a id="l75_k"></a>
## 75.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L75-01 | Che cos'è un flusso? | Pacchetti con le stesse chiavi (indirizzi, protocollo, porte, interfaccia), in un verso |
| K-L75-02 | Che cosa non contiene un record NetFlow? | Il contenuto della comunicazione |
| K-L75-03 | I tre blocchi di Flexible NetFlow? | `record` (che cosa), `exporter` (dove), `monitor` (li unisce) |
| K-L75-04 | Dove si osserva, se c'è il NAT? | In ingresso sulle interfacce interne, prima della traduzione |
| K-L75-05 | SNMP e telemetria: chi comincia? | Il manager chiede; l'apparato spinge |
| K-L75-06 | `update-policy periodic 1000`: ogni quanto? | Ogni 10 secondi: l'unità è il centesimo di secondo |
| K-L75-07 | Perché una media lunga inganna? | Nasconde i picchi brevi |
| K-L75-08 | Che cos'è la linea di base? | Il comportamento normale, per ora e giorno, con cui confrontare |
| K-L75-09 | Le quattro domande prima di un allarme? | Chi lo riceve, che cosa deve fare, quanto deve durare, che cosa c'è scritto |

---

<a id="l75_f"></a>
## Fonti della lezione

- B. Claise (a cura di), *Cisco Systems NetFlow Services Export Version 9*, RFC 3954, 2004; B. Claise, B. Trammell, P. Aitken, *IPFIX Protocol*, RFC 7011, 2013.
- Cisco, *Network Services Configuration Guide, Cisco IOS XE 17.x*, «Flexible Netflow Overview», e *Flexible NetFlow Configuration Guide*, IOS XE 3SE, «Top N Talkers Support» (record, exporter, monitor, timeout attivo predefinito di 1800 secondi, `output-features` per esportare in un tunnel IPsec, ordinamento della cache); documento 226065, *Troubleshoot Netflow on IOS XE* (forma del record con `collect timestamp absolute`) (consultate in sintesi il 20 e il 22/12/2026; la forma di `sort … top` dipende dalla versione).
- Cisco, *Programmability Configuration Guide, IOS XE 17.12*, «Model-Driven Telemetry» (abbonamenti, intervallo in centesimi di secondo, ricevitori) (consultata in sintesi il 20/12/2026).
- Cisco, *Configuring and Troubleshooting NetFlow for Cisco Stealthwatch* (un collettore che richiede l'ora di inizio e di fine del flusso): <https://www.cisco.com/c/dam/en/us/td/docs/security/stealthwatch/netflow/config-trouble-netflow-stealth.pdf>.
- A. Clemm, E. Voit, *Subscription to YANG Notifications for Datastore Updates*, RFC 8641, 2019, sezione 3.10 (contatori e aggiornamenti *on-change*): <https://www.rfc-editor.org/rfc/rfc8641>.
- Cisco Networking Academy, guida in linea di Packet Tracer 9.2, elenco dei comandi della serie 2800 (`ip flow ingress`, `ip flow-export`, `show ip cache flow`): <https://tutorials.ptnetacad.net/help/default/commandReference/2800_12.4.html>. In altre versioni, comandi e applicazione *Netflow Collector* vanno verificati.

Gli output e i volumi di traffico sono ricostruiti; i calcoli sono stati controllati con Python. La piscina comunale e il servizio di backup a `203.0.113.140` sono inventati.

---

[← Lezione 74 · Automazione con Python e API](L74_python_api.md) · [Indice](../README.md#indice) · [Lezione 76 · Il mestiere →](L76_mestiere.md)
