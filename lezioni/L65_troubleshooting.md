<a id="l65"></a>
# Lezione 65 · Metodo di troubleshooting e catture

*Parte X · Mettere tutto insieme*

| | |
| --- | --- |
| **Durata** | Circa tre ore, meglio in tre sedute: 65.1–65.5 (il metodo e i primi strumenti), 65.6 (le catture), poi da 65.7 alla fine (i sei guasti). |
| **Ti serve** | Carta e matita, la tabella delle VLAN dell'officina, Packet Tracer. Wireshark è consigliato per A-L65-03. |
| **Prima di questa lezione** | [L21 ICMP, ping e traceroute](L21_icmp_ping_traceroute.md), [L26 Interfacce](L26_interfacce.md) e [L46 Syslog e NTP](L46_syslog_ntp.md). I sei guasti toccano tutto il libro: ogni soluzione ti dice dove rileggere. |
| **Esame CCNA v2.0** | 2.4 (problemi di livello 2 e 3 con `show`, log, ping, ping esteso, traceroute e catture), 1.1 (interfacce e cavi), 1.6 (connettività dei client su Windows, macOS e Linux). |

**Alla fine di questa lezione saprai:**

1. seguire un **metodo** in sette passi, dal sintomo alla documentazione;
2. scegliere fra **dal basso**, **dall'alto**, **divide et impera** e **confronto**;
3. collegare ogni **livello** ai comandi `show` che lo interrogano, e leggere il log accanto agli `show`;
4. usare il **ping esteso** e `traceroute` per separare l'andata dal ritorno;
5. ottenere una **cattura di pacchetti**, filtrarla e leggerla;
6. risolvere **sei guasti** completi, con aiuti sempre più rari.

---

<a id="l65_1"></a>
## 65.1 Il problema di oggi: il tecnico è in ferie

Venerdì 14 gennaio 2028, ora di chiusura. Il tecnico posa sul banco un quaderno nuovo. Sulla copertina ha scritto: *Guasti*.

> «La settimana prossima sono in montagna, e dove vado il telefono non prende. La rete la tieni tu.»

Marta guarda lui, poi guarda te. «E se si ferma qualcosa?»

> «Si ferma sempre qualcosa. Quelli bravi non indovinano: si organizzano per **non averne bisogno**.»

Apre il quaderno alla prima pagina. C'è una tabella vuota, sempre la stessa: sintomo, chi è colpito, prove, causa, correzione, verifica, come evitarlo. «Una pagina per guasto. Quando torno la leggo.»

In questa lezione impari il metodo e gli ultimi due strumenti che mancano alla tua cassetta: il ping esteso e la cattura di pacchetti. Poi arriva la settimana: sei guasti, da lunedì a venerdì. Nel primo ti accompagno passo per passo. Nell'ultimo sei da solo.

<a id="l65_p"></a>
### Prova a indovinare

<a id="p-l65-01"></a>
**Prova a indovinare · P-L65-01** · *previsione*

Giorgio ti chiama: «Il gestionale non va». Qual è la prima cosa da fare?

- **A.** Riavviare lo switch del magazzino: risolve la maggior parte dei problemi.
- **B.** Guardare la configurazione del router, riga per riga.
- **C.** Cambiare il cavo del suo PC.
- **D.** Fare domande: che cosa non va, di preciso, a chi, da quando, che cosa è cambiato.

<a id="p-l65-02"></a>
**Prova a indovinare · P-L65-02** · *previsione*

In una cattura vedi un PC che manda un SYN a un server, porta 443, e riceve subito un segmento con **RST**. Che cosa ne deduci?

- **A.** Un firewall scarta in silenzio i pacchetti del PC.
- **B.** Il server è raggiungibile, ma su quella porta non ascolta nessuno, o qualcuno rifiuta attivamente.
- **C.** Il cavo del PC è difettoso.
- **D.** Il DNS ha dato un indirizzo che non esiste.

Le risposte arriveranno nei paragrafi 65.2 e 65.6.

<a id="l65_r"></a>
### Cosa ti serve già sapere

<a id="r-l65-01"></a>
**Controllo lampo · R-L65-01**

Da un router Cisco, `ping` mostra `.!!!!`. C'è un guasto?

<details>
<summary>Riscontro</summary>

**No**, di solito. Il primo pacchetto si è perso mentre il router faceva **ARP**, gli altri sono passati. Se ripeti il ping, ottieni `!!!!!`. Se non ti veniva, rileggi [21.3 in L21](L21_icmp_ping_traceroute.md#l21_3).

</details>

<a id="r-l65-02"></a>
**Controllo lampo · R-L65-02**

Su una porta crescono i CRC, con duplex full e nessuna *late collision*. Pensi prima al duplex o al cavo?

<details>
<summary>Riscontro</summary>

Al **cavo** (o alla presa, al connettore, a un disturbo). Con un duplex diverso, uno dei due capi lavora in half e conta le *late collision*: se puoi, controlla anche l'altro lato. Se non ti veniva, rileggi [26.5](L26_interfacce.md#l26_5) e [26.6 in L26](L26_interfacce.md#l26_6).

</details>

---

<a id="l65_2"></a>
## 65.2 Il metodo, in sette passi

*Troubleshooting* vuol dire ricerca e soluzione dei guasti. È un lavoro da detective, non da indovino, e segue sempre lo stesso ordine.

<a id="t-l65-01"></a>
**Tabella 65.1 · T-L65-01** · i sette passi

| Passo | Domanda | Alla fine hai |
| --- | --- | --- |
| 1. **Definire il problema** | Che cosa non va, a chi, da quando, sempre o a tratti? Che cosa **funziona**? | una frase precisa |
| 2. **Raccogliere** | Che cosa dicono apparati, client e log? | fatti, non opinioni |
| 3. **Ipotizzare** | Quali cause spiegano **tutti** i fatti? | un elenco breve, in ordine di probabilità |
| 4. **Provare** | Quale controllo distingue un'ipotesi dall'altra? | una causa confermata |
| 5. **Correggere** | Qual è la modifica più piccola che toglie la causa? | **una** modifica, annullabile |
| 6. **Verificare** | Il sintomo è sparito? Il resto funziona ancora? | la conferma di chi aveva il problema |
| 7. **Documentare** | Che cosa scrivo perché non ricapiti? | una pagina del quaderno |

Ecco la risposta a **P-L65-01**: è la **D**. «Il gestionale non va» può voler dire tre cose: la pagina non si apre, la password è rifiutata, la stampa esce storta. Riavviare lo switch (**A**) cancella dalla memoria i log e i contatori, cioè le prove, e ferma anche chi lavorava. Leggere la configurazione del router (**B**) potrebbe servire, ma non sai ancora se il router c'entra. Cambiare il cavo (**C**) è una correzione senza diagnosi: se per caso funziona, non saprai mai perché.

**Il passo 1 vale metà del lavoro.** Due domande fanno quasi tutto:

- **Chi è colpito?** Un solo PC: guarda il PC, il cavo, la porta. Una VLAN intera: guarda il trunk, il gateway, il DHCP. Tutti: guarda il router, il server, la linea.
- **Che cosa è cambiato?** Molti guasti seguono una modifica: un'installazione, uno spostamento, un aggiornamento, un comando tuo di venerdì sera.

**Una modifica alla volta.** Se ne fai tre e il problema sparisce, non sai quale l'ha risolto, e le altre due restano lì. Se una modifica non serve, **annullala** prima di provare la successiva.

> **Errore tipico · Innamorarsi della prima ipotesi.** Hai visto un cavo schiacciato il mese scorso, e oggi vedi cavi schiacciati ovunque. Il rimedio è una domanda sola: *quale risultato mi farebbe cambiare idea?* Se non ce n'è nessuno, non stai provando un'ipotesi: stai cercando conferme.

> **Nel mondo reale · Prima il servizio o prima la causa?** Se l'azienda è ferma, a volte si ripristina subito il servizio con un rimedio provvisorio e si cerca la causa dopo. È una scelta legittima, e la fa chi ha la responsabilità: qui, Marta. Tu però, **prima**, salva le prove: copia il log, i contatori, l'output degli `show`. Ci vuole un minuto, e non perdi tutto.

<a id="q-l65-01"></a>
**Ferma e prova · Q-L65-01** · *riordino*

Metti in ordine queste azioni, prese da un guasto vero.

- **A.** Cambi la VLAN della porta, e solo quella.
- **B.** Scrivi nel quaderno che la porta era stata spostata senza avvisare.
- **C.** Chiedi: «Solo a te? Da quando?».
- **D.** Pensi: cavo, VLAN o DHCP. La VLAN che hai letto conferma la seconda ipotesi.
- **E.** Leggi `show interfaces status` e l'indirizzo del PC.
- **F.** Chiedi all'utente di riprovare a lavorare.

<details>
<summary>Riscontro</summary>

**Ordine corretto: C, E, D, A, F, B.**

Definire (C), raccogliere (E), ipotizzare e provare (D): qui la prova è già dentro i dati raccolti. Poi correggere (A), verificare **con l'utente** (F), documentare (B).

</details>

---

<a id="l65_3"></a>
## 65.3 Da dove comincio? Quattro strade

In [7.7 in L07](L07_protocolli_e_livelli.md#l07_7) un tecnico esperto ragionava per livelli, dal basso verso l'alto. È una delle strade. Ce ne sono quattro, e chi ha esperienza passa dall'una all'altra.

**Dal basso** (*bottom-up*). Parti dal livello 1 e sali: cavo, porta, VLAN, indirizzo, gateway, servizio. È sicura, perché non salta niente. È lenta, se il problema sta in alto. *Quando:* apparato nuovo, lavori recenti, spia spenta.

**Dall'alto** (*top-down*). Parti dall'applicazione e scendi. *Quando:* un solo programma non va e tutto il resto sì.

**Divide et impera** (*divide and conquer*). Parti **dal mezzo**, di solito con un `ping`. Se il ping riesce, i livelli 1, 2 e 3 lavorano, almeno per quel percorso, e sali. Se fallisce, scendi. Con una prova sola scarti circa metà delle cause. È la strada che userai più spesso.

**Confronto** (*comparison*, o *spot the differences*). Metti accanto ciò che funziona e ciò che non funziona, e cerchi la differenza. *Quando:* hai un gemello sano, cioè la scrivania accanto, la telecamera vicina, la configurazione di ieri.

<a id="f-l65-01"></a>
**Figura 65.1**

![Una scala con i livelli di rete dal fisico all'applicazione, con una domanda e un comando per gradino. Si può salire dal basso, scendere dall'alto, partire dal livello 3 con un ping per escludere metà della scala, oppure confrontare la scala con quella di un dispositivo che funziona.](../figure/L65/F-L65-01.svg)

Il metodo a livelli. Dal basso sali un gradino alla volta; con il divide et impera parti dal livello 3 e una sola prova decide se salire o scendere.

> **Errore tipico · Il ping come giudice supremo.** Il ping riesce: i livelli 1–3 funzionano **per ICMP, da quell'origine, con pacchetti piccoli**. Il ping fallisce: forse è un firewall che scarta ICMP. Prima di trarre una conclusione, chiediti che cosa hai provato davvero.

<a id="q-l65-02"></a>
**Ferma e prova · Q-L65-02** · *risposta breve*

Quattro telefoni uguali, sulla stessa fila di scrivanie. Tre funzionano, uno no. Quale delle quattro strade è la più rapida, e che cosa guardi?

<details>
<summary>Riscontro</summary>

Il **confronto**: hai tre gemelli sani. Metti accanto la porta di un telefono sano e quella del telefono guasto (stato, VLAN, VLAN voce, PoE) e cerca la differenza. Il centralino e la linea Internet servono anche gli altri tre, quindi li lasci stare.

</details>

---

<a id="l65_4"></a>
## 65.4 Gli `show`, livello per livello

I comandi li conosci già. Quello che cambia è il modo di usarli: non «li lancio tutti», ma «a quale domanda devo rispondere?».

<a id="t-l65-02"></a>
**Tabella 65.2 · T-L65-02** · la domanda, il comando, il segnale d'allarme

| Livello | Domanda | Comando | Che cosa ti allarma |
| --- | --- | --- | --- |
| 1 | La porta è su? | `show interfaces status` | `notconnect`, `disabled`, `err-disabled`, duplex o velocità strani |
| 1 | Il segnale è pulito? | `show interfaces Fa0/18` | CRC, runts, *late collision* che **crescono** |
| 1 | La fibra porta luce? | `show interfaces transceiver` | potenza ricevuta sotto la soglia del modulo |
| 1 | Arriva corrente? | `show power inline` | `off`, `faulty`, budget esaurito |
| 2 | È nella VLAN giusta? | `show vlan brief`, `show interfaces trunk` | porta in un'altra VLAN, VLAN assente dal trunk |
| 2 | Lo switch lo vede? | `show mac address-table` | nessun MAC, MAC sulla porta sbagliata |
| 2 | L'inoltro è bloccato? | `show spanning-tree vlan N` | root inattesa, porta bloccata dove non dovrebbe |
| 2 | Chi c'è dall'altra parte? | `show cdp neighbors`, `show lldp neighbors` | vicino assente o diverso dallo schema |
| 3 | Gli indirizzi sono giusti? | `show ip interface brief` | interfaccia `down`, indirizzo sbagliato |
| 3 | So come arrivarci? | `show ip route` | route assente, o imparata da una fonte inattesa |
| 3 | So a chi consegnare? | `show ip arp` | `Incomplete` |
| 3 | I vicini si parlano? | `show ip ospf neighbor`, `show standby brief` | vicino assente, stato inatteso |
| 4 e oltre | Qualcuno filtra o traduce? | `show access-lists`, `show ip nat translations` | contatore di un `deny` che cresce, traduzione assente |
| servizi | Il DHCP ha indirizzi? | `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict` | pool esaurito, conflitti |

**I contatori sono una storia, non una foto.** `103 CRC` può voler dire 103 errori in un anno o nell'ultimo minuto. Azzera (`clear counters FastEthernet0/18`), aspetta, rileggi: conta la **crescita**. Prima di azzerare, però, copia i valori: sono una prova.

**Il log accanto agli `show`.** Lo `show` dice **come** stanno le cose adesso. Il log dice **da quando**. Cerca i messaggi vicini all'ora del sintomo, e soprattutto le righe `%SYS-5-CONFIG_I`: dicono che qualcuno ha appena finito di configurare.

```
R1-OFFICINA# show logging | include CONFIG_I|UPDOWN|ADJCHG
```

Le barre verticali dentro il filtro vogliono dire «oppure»: ottieni le righe che contengono una delle tre parole. Con i log raccolti su `SRV-GESTIONE` ([46.4 in L46](L46_syslog_ntp.md#l46_4)) confronti **tutti** gli apparati insieme, anche quelli che nel frattempo si sono riavviati.

<a id="q-l65-03"></a>
**Ferma e prova · Q-L65-03** · *vero o falso, con motivazione*

«Su R1, `show ip arp` mostra `Incomplete` per la stampante `192.168.10.171`: a R1 manca la route verso di lei.»

<details>
<summary>Riscontro</summary>

**Falso.** Se R1 fa ARP per `.171`, considera quella rete direttamente connessa: la route c'è. `Incomplete` vuol dire che ha chiesto «chi è `.171`?» e **nessuno ha risposto**. Si guarda ai livelli 1 e 2: stampante spenta, scollegata, nella VLAN sbagliata o con un altro indirizzo.

</details>

---

<a id="l65_5"></a>
## 65.5 Il ping esteso e il traceroute

Quando lanci `ping` da un router, il router sceglie da sé l'indirizzo di **origine**: quello dell'interfaccia da cui il pacchetto esce. Comodo, ma ingannevole. In [37.4](L37_statiche_ipv4.md#l37_4) hai visto che lo stesso ping può riuscire con un'origine e fallire con un'altra, perché la destinazione deve saper **tornare** proprio a quell'indirizzo.

Il **ping esteso** (*extended ping*) ti lascia scegliere. Scrivi `ping` e premi Invio: IOS ti fa le domande, e fra parentesi quadre c'è il valore predefinito.

```
R1-OFFICINA# ping
Protocol [ip]:
Target IP address: 192.168.10.130
Repeat count [5]: 20
Datagram size [100]: 1500
Timeout in seconds [2]:
Extended commands [n]: y
Source address or interface: 192.168.10.189
Type of service [0]:
Set DF bit in IP header? [no]: yes
Validate reply data? [no]:
Data pattern [0x0000ABCD]:
Loose, Strict, Record, Timestamp, Verbose[none]:
Sweep range of sizes [n]:
Type escape sequence to abort.
Sending 20, 1500-byte ICMP Echos to 192.168.10.130, timeout is 2 seconds:
Packet sent with a source address of 192.168.10.189
Packet sent with the DF bit set
!!!!!!!!!!!!!!!!!!!!
Success rate is 100 percent (20/20), round-trip min/avg/max = 2/3/6 ms
```

(Alcune versioni di IOS XE aggiungono una o due domande, per esempio sul DSCP.) Le quattro risposte che contano:

<a id="t-l65-03"></a>
**Tabella 65.3 · T-L65-03** · che cosa scopri cambiando una risposta

| Domanda di IOS | Perché la cambi | Forma breve |
| --- | --- | --- |
| *Source address or interface* | provare come se fossi **in un'altra rete**: verifica il ritorno | `ping 192.168.10.130 source 192.168.10.189` |
| *Repeat count* | scoprire le perdite **a tratti**: con 5 pacchetti spesso non si vedono | `ping 192.168.10.130 repeat 500` |
| *Datagram size* | trovare guai che colpiscono solo i pacchetti **grandi** | `ping 192.168.10.130 size 1500 df-bit` |
| *Set DF bit* | vietare la frammentazione: se un tratto accetta meno byte, lo scopri (simbolo `M`) | come sopra |

Il modo con le domande si usa dalla modalità privilegiata (`#`). Per fermare un ping lungo premi **Ctrl+Shift+6**. Sul client gli equivalenti sono `ping -n 20 -l 1472 -f` su Windows, `ping -c 20 -s 1472 -M do` su Linux e `ping -c 20 -s 1472 -D` su macOS, seguiti dall'indirizzo. Il numero è 1472 e non 1500 perché lì indichi solo i dati: si aggiungono 8 byte di ICMP e 20 di IP, in tutto **1500**.

**Traceroute** risponde a un'altra domanda: *fin dove arrivano?* In [21.4](L21_icmp_ping_traceroute.md#l21_4) l'hai visto da un PC. Su IOS è `traceroute 192.168.10.130`, e accetta anche lui `source`. Tre regole di lettura:

1. ogni riga è un router che ha risposto, di solito con l'indirizzo dell'interfaccia **da cui il pacchetto è entrato**: è così che riconosci **quale strada** è stata presa;
2. se dopo una riga ci sono solo asterischi, le risposte si fermano lì: il problema può essere **dopo** quel router oppure sul **ritorno**, o la destinazione non risponde a traceroute. Il ping con l'origine scelta ti aiuta a distinguere;
3. un asterisco isolato, seguito da righe buone, non è un guasto.

<a id="q-l65-04"></a>
**Ferma e prova · Q-L65-04** · *scelta singola*

Da R1, `ping 192.168.10.130` riesce. Con `source 192.168.10.189` fallisce. I PC dell'ufficio non raggiungono `.130`. Qual è la spiegazione più probabile?

- **A.** R1 non ha una route verso `192.168.10.130`.
- **B.** Il PC `.130` è spento.
- **C.** Manca la strada del ritorno verso la rete dell'ufficio, o un filtro scarta quell'origine.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Se mancasse la route, fallirebbero tutti e due i ping.
- **B.** Al primo ping ha risposto.
- **C.** Corretta: stessa andata, origine diversa, quindi cambia il ritorno, o una regola che guarda l'origine.

</details>

> **Pausa.** Fine della prima seduta. Quando riprendi, rispondi: quali sono i sette passi? Che cosa scopri cambiando l'origine di un ping, e che cosa cambiando la dimensione?

---

<a id="l65_6"></a>
## 65.6 La cattura: guardare i pacchetti uno per uno

A volte gli `show` sono tutti verdi e il programma non va. Allora si smette di chiedere agli apparati che cosa **credono** e si guarda che cosa **passa** davvero.

Una **cattura di pacchetti** (*packet capture*) è la copia dei frame che attraversano un punto della rete, con l'ora di ciascuno. Il programma più noto per farla e leggerla è **Wireshark**, gratuito, per Windows, macOS e Linux. Il formato dei file è `.pcapng` (prima `.pcap`).

### Dove catturare

Da dove guardi decide che cosa vedi. Uno switch manda a ogni porta solo il traffico che la riguarda ([12.3 in L12](L12_switch.md#l12_3)): se attacchi il portatile a una porta qualunque, vedi i **tuoi** pacchetti e i broadcast.

1. **Sul client o sul server.** È il modo più semplice: installi Wireshark lì, o usi `tcpdump` su Linux e macOS.
2. **Sullo switch, con SPAN** (*Switched Port Analyzer*, detto anche *port mirroring*). Lo switch **copia** il traffico di una porta su un'altra, dove sta il portatile con Wireshark.
3. **Sull'apparato stesso**, quando la piattaforma lo permette: IOS XE ha una cattura incorporata (*Embedded Packet Capture*, comandi `monitor capture`).

Ecco SPAN, per guardare la stampante (Fa0/6) da una porta libera, la Fa0/12:

```
SW1-UFFICIO(config)# interface FastEthernet0/12
SW1-UFFICIO(config-if)# no shutdown
SW1-UFFICIO(config-if)# exit
SW1-UFFICIO(config)# monitor session 1 source interface FastEthernet0/6 both
SW1-UFFICIO(config)# monitor session 1 destination interface FastEthernet0/12
SW1-UFFICIO(config)# end
SW1-UFFICIO# show monitor session 1
Session 1
---------
Type                   : Local Session
Source Ports           :
    Both               : Fa0/6
Destination Ports      : Fa0/12
    Encapsulation      : Native
          Ingress      : Disabled
```

- `both` copia i due versi; `rx` solo ciò che lo switch riceve dalla porta, `tx` solo ciò che le manda.
- La porta di **destinazione** smette di essere una porta normale: manda le copie e non fa passare il traffico del portatile. `show interfaces` la dà `down (monitoring)`: è voluto, non è un guasto.
- Se la sorgente porta più traffico di quanto la destinazione regga, le copie in eccesso si perdono. Una cattura con dei buchi non prova che la rete perda pacchetti.
- Alla fine **togli tutto**: `no monitor session 1`, e la porta di nuovo spenta. Una sessione dimenticata è una spia dentro casa.

> **Nel mondo reale · Una cattura contiene le persone.** Dentro ci sono siti visitati, nomi, a volte password in chiaro. Si cattura solo su reti di cui si ha la responsabilità, con l'accordo di chi decide, per il tempo necessario, e il file si conserva come un dato riservato. Incollarlo in un servizio di AI è come incollarci una configurazione ([63.4](L63_prompt_ai.md#l63_4)).

### Trovare l'ago: i filtri

Anche in una rete piccola, un minuto di cattura può contenere migliaia di righe. Wireshark ha **due** tipi di filtro, con due sintassi diverse.

- Il **filtro di cattura** (*capture filter*) decide che cosa **registrare**. Si imposta prima, per esempio `host 192.168.10.171 and tcp port 9100`. Quello che scarta è perso.
- Il **filtro di visualizzazione** (*display filter*) decide che cosa **mostrare**. Si cambia quando vuoi, e non perde niente. Nel dubbio, usa questo.

<a id="t-l65-04"></a>
**Tabella 65.4 · T-L65-04** · i filtri di visualizzazione che userai di più

| Filtro | Mostra |
| --- | --- |
| `arp` | richieste e risposte ARP |
| `icmp` | ping, *Time Exceeded*, destinazione irraggiungibile |
| `dns` | domande e risposte sui nomi |
| `dhcp` | Discover, Offer, Request, Ack (nelle versioni vecchie `bootp`) |
| `ospf` | Hello e aggiornamenti OSPF |
| `ip.addr == 192.168.10.171` | tutto ciò che va verso quell'indirizzo **o** ne arriva |
| `tcp.port == 443` | TCP con quella porta, da una parte o dall'altra |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | solo i primi SYN: chi prova ad aprire una connessione |
| `tcp.flags.reset == 1` | i rifiuti e le chiusure brusche |
| `tcp.analysis.retransmission` | i segmenti che Wireshark riconosce come ripetuti |

I filtri si uniscono con `&&` (e), `||` (oppure), `!` (non): `dns && ip.addr == 192.168.10.37`.

### Leggere una cattura sana

Prima di cercare il malato, impara com'è fatto il sano. Marta apre il gestionale dal suo PC, `192.168.10.175`. Wireshark, sul PC, mostra (colonne ridotte, campo *Info* abbreviato):

```
N. Tempo    Origine           Destinazione      Prot.  Byte  Info
1  0.000000 192.168.10.175    192.168.10.189    DNS      92  Standard query A gestionale.officinarossi…
2  0.000811 192.168.10.189    192.168.10.175    DNS     108  Standard query response A 192.168.10.170
3  0.001120 00:1a:2b:3c:4d:5e ff:ff:ff:ff:ff:ff ARP      42  Who has 192.168.10.170? Tell 192.168.10.175
4  0.001498 52:54:00:12:a1:70 00:1a:2b:3c:4d:5e ARP      60  192.168.10.170 is at 52:54:00:12:a1:70
5  0.001530 192.168.10.175    192.168.10.170    TCP      66  51846 > 443 [SYN] Seq=0 Len=0
6  0.002021 192.168.10.170    192.168.10.175    TCP      66  443 > 51846 [SYN, ACK] Seq=0 Ack=1 Len=0
7  0.002079 192.168.10.175    192.168.10.170    TCP      54  51846 > 443 [ACK] Seq=1 Ack=1 Len=0
8  0.002640 192.168.10.175    192.168.10.170    TLSv1.3 571  Client Hello
9  0.003155 192.168.10.170    192.168.10.175    TCP      60  443 > 51846 [ACK] Seq=1 Ack=518 Len=0
```

<a id="f-l65-02"></a>
**Figura 65.2**

![Una cattura di nove pacchetti in quattro blocchi: domanda e risposta DNS per il nome gestionale; richiesta e risposta ARP per l'indirizzo 192.168.10.170; i tre segmenti di apertura TCP verso la porta 443; l'inizio della sessione cifrata TLS con la conferma del server.](../figure/L65/F-L65-02.svg)

Nove righe, quattro conversazioni: prima il nome, poi il MAC, poi l'apertura TCP, infine l'inizio della sessione cifrata, con il *Client Hello* ancora in chiaro. Ogni passo può partire solo se il precedente è riuscito.

Leggi per blocchi e fai a ogni blocco la stessa domanda: **c'è stata la risposta?**

- **1–2, DNS.** Sì, in 0,8 millesimi di secondo.
- **3–4, ARP.** Il PC cerca direttamente il MAC del **server**, perché `.170` è nella sua stessa `/27`. Se fosse in un'altra rete, gli servirebbe il MAC del gateway ([20.4 in L20](L20_arp.md#l20_4)).
- **5–7, TCP.** SYN, SYN-ACK, ACK: porta 443 aperta. Wireshark mostra numeri di sequenza **relativi**, che partono da 0.
- **8–9, TLS.** Il client manda 517 byte, il server conferma `Ack=518`: il prossimo byte atteso è il 518. Il *Client Hello* viaggia ancora in chiaro: serve a mettersi d'accordo su come cifrare. La cifratura comincia subito dopo il saluto del server (*Server Hello*); da lì vedi **che** parlano, non **che cosa** dicono.

Il tempo fra la 5 e la 6, circa mezzo millesimo di secondo, è il viaggio di andata e ritorno fino al server. Se fra la 9 e la prima risposta cifrata passassero quattro secondi, la rete sarebbe veloce e il **programma** lento: una differenza che mette fine a molte discussioni.

### Tre modi di non riuscire

<a id="t-l65-05"></a>
**Tabella 65.5 · T-L65-05** · quando l'apertura TCP non basta

| Che cosa vedi | Che cosa vuol dire | Dove guardi |
| --- | --- | --- |
| `[SYN]` poi `[RST, ACK]` subito | qualcuno ha **risposto no**: porta chiusa, o firewall che rifiuta | il servizio sul server |
| `[SYN]`, poi `[TCP Retransmission] [SYN]` a distanza di secondi | **silenzio**: scartato lungo la strada, o ritorno che non c'è | ACL, route, gateway del server |
| SYN, SYN-ACK, ACK, poi errore o attesa | la rete ha aperto la strada: cerca prima **sopra** | l'applicazione, il certificato, le credenziali |

Ecco la risposta a **P-L65-02**: è la **B**. Un RST è una risposta: il pacchetto è arrivato e qualcuno l'ha rifiutato. Un firewall che scarta **in silenzio** (**A**) non manda niente, e vedresti solo ritrasmissioni. Con un cavo difettoso (**C**) avresti perdite su tutto il traffico, non un rifiuto pulito e immediato. Se il DNS avesse dato un indirizzo inesistente (**D**), non risponderebbe nessuno.

<a id="q-l65-05"></a>
**Ferma e prova · Q-L65-05** · *lettura di un output*

Un tablet del magazzino (`192.168.10.196`) prova ad aprire una cartella condivisa sul server. Cattura sul tablet, solo le righe TCP:

```
N.  Tempo     Origine         Destinazione    Prot.  Info
1   0.000000  192.168.10.196  192.168.10.170  TCP    50122 > 445 [SYN] Seq=0
2   1.004113  192.168.10.196  192.168.10.170  TCP    [TCP Retransmission] 50122 > 445 [SYN] Seq=0
3   3.011870  192.168.10.196  192.168.10.170  TCP    [TCP Retransmission] 50122 > 445 [SYN] Seq=0
```

Il gestionale, sullo stesso server, funziona. Che cosa controlli per primo?

- **A.** La potenza del Wi-Fi nel magazzino.
- **B.** I contatori dell'ACL `MAGAZZINO-IN`.
- **C.** Il record DNS del server.
- **D.** Il servizio delle cartelle condivise, che sta rifiutando la connessione.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Con un segnale cattivo anche il gestionale soffrirebbe.
- **B.** Corretta: verso lo stesso server la 443 passa e la 445 resta nel silenzio. È il comportamento di un filtro, e la riga 20 dell'ACL fa esattamente questo. Non è un guasto: è la regola di [L56](L56_acl_estese.md#l56_5).
- **C.** Il tablet usa già l'indirizzo giusto.
- **D.** Un rifiuto del server sarebbe un `RST`, non il silenzio.

TCP resta nel silenzio, ma un router Cisco che scarta per una ACL di solito avvisa con un ICMP «destinazione irraggiungibile», a meno che sull'interfaccia ci sia `no ip unreachables`. Guarda anche il filtro `icmp`: può dirti **chi** sta scartando.

</details>

> **Pausa.** Fine della seconda seduta. Quando riprendi, rispondi: che differenza c'è, in una cattura, fra un RST e tre SYN senza risposta? Perché per vedere il traffico di un'altra porta ti serve SPAN?

---

<a id="l65_7"></a>
## 65.7 La settimana, prima metà: i guasti 1, 2 e 3

Tieni accanto la tabella degli indirizzi. Per ogni guasto copia sul quaderno le sette righe della pagina del tecnico e compilale **prima** di andare alla soluzione.

<a id="t-l65-06"></a>
**Tabella 65.6 · T-L65-06** · i sei guasti della settimana

| Quando | Chi chiama | Che cosa dice | Aiuti |
| --- | --- | --- | --- |
| 1 · lunedì | Marta | «Una telecamera va a quadretti» | svolto insieme |
| 2 · martedì | Paola, appena assunta | «Il mio computer non ha Internet» | passi da completare |
| 3 · mercoledì | Luca | «Dalla carrozzeria il gestionale non si apre» | domande guida |
| 4 · giovedì mattina | il commercialista | «Il Wi-Fi è collegato ma non va niente» | due indizi |
| 5 · giovedì pomeriggio | un meccanico | «Il tablet nuovo non entra in rete» | un indizio |
| 6 · venerdì | Luca | «Funziona tutto, ma è lento» | nessuno |

### Guasto 1 · Lunedì: la telecamera a quadretti

<a id="es-l65-01"></a>
**Esempio svolto · ES-L65-01** · un'immagine che si rompe

**1. Definire.** Marta: «La seconda telecamera del parcheggio va a quadretti e ogni tanto si blocca». Solo quella? Sì, le altre tre sono pulite. Da quando? Da sabato. Che cosa è cambiato? Sabato hanno montato la nuova guida del cancello, dice, ma «non c'entra niente con i computer». Tu lo scrivi lo stesso.

**2. Raccogliere.** Una telecamera guasta e tre sane uguali: è il caso perfetto per il **confronto**. La telecamera 2 è sulla Fa0/18 di `SW1-UFFICIO`, la 1 sulla Fa0/17. Una telecamera soprattutto **trasmette**, e lo switch **riceve**: guardi i contatori in ingresso. Copi i valori vecchi, azzeri con `clear counters`, aspetti dieci minuti.

```
SW1-UFFICIO# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/17    TELECAMERA 1       connected    60         a-full  a-100 10/100BaseTX
Fa0/18    TELECAMERA 2       connected    60         a-full  a-100 10/100BaseTX
…
SW1-UFFICIO# show interfaces FastEthernet0/17 | include packets input|CRC
     213904 packets input, 291763210 bytes, 0 no buffer
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
SW1-UFFICIO# show interfaces FastEthernet0/18 | include packets input|CRC|collision
     214300 packets input, 290112876 bytes, 0 no buffer
     2572 input errors, 2566 CRC, 0 frame, 0 overrun, 0 ignored
     0 output errors, 0 collisions, 1 interface resets
     0 babbles, 0 late collision, 0 deferred
```

**3. Ipotizzare.** La telecamera 2 ha 2572 errori su 214 300 pacchetti: 2572 ÷ 214 300 = **1,2%**. Un collegamento in rame sano sta vicino allo zero. Le cause possibili di molti CRC sono quattro. Un duplex diverso è poco probabile: la porta ha negoziato full in automatico, quindi anche l'altro capo ha negoziato. Restano il cavo di permuta (*patch*) nell'armadio, il cavo fisso fino al parcheggio e uno dei due apparati (la porta dello switch o la scheda della telecamera).

**4. Provare, una cosa alla volta.** Parti dalla prova che costa meno. Cambi il cavo di permuta, azzeri, aspetti: gli errori crescono ancora. Rimetti il cavo di prima. Poi provi la porta: nell'armadio scambi fra loro i cavi delle telecamere 1 e 2. Le due porte hanno la stessa configurazione, quindi lo scambio è sicuro. Azzeri entrambe. Adesso gli errori sono sulla Fa0/**17**. Hanno **seguito il cavo**, non la porta: la Fa0/18 è innocente. Restano il cavo lungo e la telecamera.

Esci a guardare. Dove passa la nuova guida del cancello, la guaina del cavo è schiacciata sotto una staffa. Ecco che cosa c'entrava il cancello ([9.6 in L09](L09_rame.md#l09_6)).

**5. Correggere.** L'elettricista passa un cavo nuovo in un tubo protetto. Tu rimetti le due telecamere sulle loro porte.

**6. Verificare.** Azzeri i contatori: dopo dieci minuti, 0 CRC su più di 210 000 pacchetti. Marta guarda il monitor: immagine pulita. Anche la telecamera 1, che avevi spostato, funziona.

**7. Documentare.**

| | |
| --- | --- |
| Sintomo | immagine a quadretti, telecamera 2 (Fa0/18), da sabato 15 gennaio |
| Chi è colpito | solo lei |
| Prove | 1,2% di errori in ingresso, quasi tutti CRC, duplex full negoziato; gli errori seguono il cavo |
| Causa | cavo schiacciato da una staffa della guida del cancello |
| Correzione | cavo nuovo in tubo protetto |
| Verifica | 0 CRC in dieci minuti, immagine pulita |
| Come evitarlo | avvisare chi gestisce la rete prima dei lavori; controllo mensile dei CRC |

**Il ragionamento in breve:** confronto fra gemelli, numeri al posto delle impressioni, una prova alla volta. Lo scambio vale oro: sposti **una** cosa e guardi se il guasto la segue.

> **Sotto il cofano · Lo switch che misura il cavo.** Molti Catalyst hanno un tester incorporato: `test cable-diagnostics tdr interface …`, poi `show cable-diagnostics tdr interface …`. Manda un impulso e misura l'eco: stima a quanti metri si trova un'interruzione, coppia per coppia. La prova può interrompere per un momento il collegamento. Non tutte le porte lo supportano. In Packet Tracer c'è solo dalla versione 9.2, e solo sul Catalyst 9200L.

### Guasto 2 · Martedì: il primo giorno di Paola

<a id="cg-l65-01"></a>
**Caso guidato · CG-L65-01** · la quarta scrivania

Paola è la nuova contabile. Venerdì sera, di fretta, hai attivato per lei la Fa0/4, che era parcheggiata e spenta. Stamattina: «Il mio computer non ha Internet». Alla scrivania accanto (Fa0/3) va tutto bene. Dal suo PC:

```
C:\> ipconfig
   Indirizzo IPv4 configurazione automatica: 169.254.77.12
   Subnet mask . . . . . . . . . . . . . : 255.255.0.0
   Gateway predefinito . . . . . . . . . :
```

Dallo switch:

```
SW1-UFFICIO# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/3     SCRIVANIA TEL+PC   connected    10         a-full  a-100 10/100BaseTX
Fa0/4     SCRIVANIA TEL+PC   connected    11         a-full  a-100 10/100BaseTX
…
SW1-UFFICIO# show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
10   UFFICIO                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/6
11   VLAN0011                         active    Fa0/4
…
```

Completa.

1. L'indirizzo `169.254.77.12` dice che il PC **____**. Il livello 1 è a posto? **____**, perché **____**.
2. Nel confronto fra Fa0/3 e Fa0/4 la differenza è **____**.
3. La VLAN 11 non era nel piano. Esiste perché **____**. Il suo nome, `VLAN0011`, è l'indizio che **____**.
4. Il Discover del PC non arriva a R1 perché sul trunk **____**.
5. Correzione: **____**. Pulizia: **____**.
6. Verifica: **____**.

<details>
<summary>Riscontro</summary>

1. Il PC **ha chiesto un indirizzo al DHCP e nessuno ha risposto** ([14.4 in L14](L14_indirizzi_speciali.md#l14_4)). Livello 1: **sì**, la porta è `connected`, a 100 Mb/s full.
2. La **VLAN**: 10 contro **11**.
3. Venerdì hai scritto `switchport access vlan 11` invece di `10`. Se la VLAN non esiste, lo switch la **crea da solo** e ti avvisa con una riga sola: `% Access VLAN does not exist. Creating vlan 11`. Il nome automatico dice che **nessuno l'ha battezzata**, quindi probabilmente nessuno l'ha voluta.
4. Sul trunk verso R1 la VLAN 11 **non è fra quelle ammesse**, e R1 non ha una sottointerfaccia per lei. Il broadcast gira da solo in una VLAN con un solo abitante.
5. Correzione e pulizia:

```
SW1-UFFICIO(config)# interface FastEthernet0/4
SW1-UFFICIO(config-if)# switchport access vlan 10
SW1-UFFICIO(config-if)# exit
SW1-UFFICIO(config)# no vlan 11
```

   Prima la porta, **poi** la VLAN: se la cancelli prima, la porta resta assegnata a una VLAN che non esiste e si ferma ([27.6 in L27](L27_vlan.md#l27_6)).

6. Sul PC `ipconfig /renew`: arriva `192.168.10.180`, gateway `.161`. Paola apre il gestionale **e** un sito. Poi salvi la configurazione.

**Nel quaderno, riga «come evitarlo»:** dopo aver attivato una porta, `show interfaces status` e un PC di prova, **prima** di andare a casa. Scrivilo anche se l'errore era tuo. Soprattutto se era tuo.

</details>

### Guasto 3 · Mercoledì: il gestionale visto dalla carrozzeria

<a id="cg-l65-02"></a>
**Caso guidato · CG-L65-02** · dentro sì, fuori no

Martedì sera il fornitore del software ha aggiornato la VM del gestionale. Mercoledì alle 8 Luca telefona: «Dalla carrozzeria il gestionale non si apre. Internet sì, e stampo anche sulla stampante dell'ufficio». In ufficio e in magazzino il gestionale va benissimo.

Dal PC di Luca (`192.168.10.130`):

```
C:\> ping 192.168.10.171
Risposta da 192.168.10.171: byte=32 durata=3ms TTL=62
…
C:\> tracert -d 192.168.10.170
  1     1 ms     1 ms     1 ms  192.168.10.129
  2     2 ms     2 ms     3 ms  192.168.10.241
  3     *        *        *     Richiesta scaduta.
  4     *        *        *     Richiesta scaduta.
```

Da R1:

```
R1-OFFICINA# ping 192.168.10.170
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/2 ms
R1-OFFICINA# ping 192.168.10.170 source GigabitEthernet0/0/2
Packet sent with a source address of 192.168.10.241
.....
Success rate is 0 percent (0/5)
```

Dalla console della VM:

```
C:\> ipconfig
   Indirizzo IPv4. . . . . . . . . . . . : 192.168.10.170
   Subnet mask . . . . . . . . . . . . . : 255.255.255.224
   Gateway predefinito . . . . . . . . . : 192.168.10.190
```

Rispondi nell'ordine.

1. La stampante `.171` è nella stessa rete del server e risponde a Luca. Che cosa escludi? **____**
2. Perché il primo ping di R1 riesce e il secondo no? Quale indirizzo usa R1 nel primo? **____**
3. Che cosa non va nella configurazione della VM? Di chi è `.190`? **____**
4. Perché l'ufficio e il magazzino non se ne accorgono, e la carrozzeria sì? **____**
5. Correzione e verifica: **____**

<details>
<summary>Riscontro</summary>

1. Escludi la linea fra le sedi, le route di R1 e di R-CARROZZERIA verso la VLAN 10 e il ritorno **in generale**: la stampante sa rispondere a Luca. Il problema è quasi certamente **del server**.
2. Nel primo ping l'origine è `.189`, l'indirizzo di R1 nella VLAN 10: per il server è un vicino e risponde direttamente, senza gateway. Nel secondo l'origine è `.241`, un'altra rete: per rispondere il server deve usare il **gateway**. Il ping esteso ti ha messo nei panni di Luca.
3. Il gateway è `192.168.10.190`, l'indirizzo **reale** di `R2-OFFICINA`. Doveva essere **`.161`**, quello virtuale. Il fornitore ha ricopiato i parametri da un foglio sbagliato.
4. I PC dell'ufficio sono nella stessa rete del server: il gateway non serve. I tablet sono in un'altra rete, ma R2 ha un piede anche nella VLAN 20 e consegna lui la risposta. R2 però **non conosce la carrozzeria** e non ha una route di default ([42.6 in L42](L42_hsrp_vrrp.md#l42_6)): le risposte per Luca finiscono lì e vengono scartate. L'andata passa da R1, il ritorno muore su R2.
5. Sulla VM il gateway torna `192.168.10.161`. Verifiche: il ping esteso da `.241` dà `!!!!!`; Luca apre il gestionale; ufficio e magazzino funzionano ancora.

**Un pensiero in più.** Anche se R2 avesse avuto tutte le route, il gateway reale sarebbe stato un errore: il giorno in cui R2 si spegne, il server resta senza uscita, e HSRP non può aiutarlo. **Come evitarlo:** i parametri dei server scritti in un solo documento, e una prova **dalla carrozzeria** nell'elenco dei controlli dopo ogni aggiornamento. Rileggi [37.4](L37_statiche_ipv4.md#l37_4).

</details>

> **Pausa.** Metà settimana. Se ti serve, fermati. Quando riprendi, spiega a voce perché nel guasto 3 il ping semplice da R1 era ingannevole.

---

<a id="l65_8"></a>
## 65.8 La settimana, seconda metà: i guasti 4, 5 e 6

### Guasto 4 · Giovedì mattina: il Mac del commercialista

<a id="ct-l65-01"></a>
**Caso tuo · CT-L65-01** · collegato, ma non va niente

Il commercialista ha un Mac, collegato a `Rossi-Clienti`. «Il Wi-Fi è collegato, tutte le tacche, ma non si apre una pagina.» Marta, sulla stessa rete con il telefono, naviga. Dal Mac:

```
$ ipconfig getifaddr en0
192.168.10.37
$ netstat -rn -f inet | grep default
default            192.168.10.1       UGScg                 en0
$ ping -c 2 203.0.113.80
2 packets transmitted, 2 packets received, 0.0% packet loss
$ ping -c 2 www.officinarossi.example
ping: cannot resolve www.officinarossi.example: Unknown host
```

Una cattura sul Mac, con il filtro `dns`:

```
N.   Tempo     Origine        Destinazione  Prot.  Info
12   0.000000  192.168.10.37  192.168.1.1   DNS    Standard query A www.officinarossi.example
19   1.001250  192.168.10.37  192.168.1.1   DNS    Standard query A www.officinarossi.example
33   4.004871  192.168.10.37  192.168.1.1   DNS    Standard query A www.officinarossi.example
```

*Indizio 1:* usa il divide et impera sui due ping. Quali livelli puoi scartare? *Indizio 2:* nella cattura non guardare la domanda, guarda **a chi** è rivolta.

Trova la causa, la correzione e la verifica. Poi scrivi perché il telefono di Marta funziona.

<details>
<summary>Soluzione</summary>

**Prove.** Il primo ping riesce, e arriva fino a un indirizzo su Internet: segnale, autenticazione, indirizzo e linea vanno, e va anche il gateway `.1`, perché il pacchetto è passato di lì. (Il ping **verso** `.1`, invece, fallirebbe anche con la rete sana: lo scarta la riga 20 di `OSPITI-IN`, [56.9 in L56](L56_acl_estese.md#l56_9). In quella rete non è una prova utile.) Fallisce solo il **nome**. La cattura dice perché: le domande DNS vanno a `192.168.1.1` e non torna **nessuna risposta**. Nella VLAN degli ospiti il DHCP indica come DNS `192.168.10.125`, cioè R1.

**Causa.** Sul Mac il server DNS è scritto **a mano**: `192.168.1.1`, probabilmente il modem di casa o di un altro cliente. Un DNS manuale vince su quello del DHCP. All'officina `192.168.1.1` non è di nessuno: R1 manda la domanda verso Internet, dove un indirizzo privato non si raggiunge.

**Conferma e correzione**, con il permesso del proprietario:

```
$ networksetup -getdnsservers Wi-Fi
192.168.1.1
$ networksetup -setdnsservers Wi-Fi empty
```

`empty` toglie l'elenco manuale, e il Mac torna a usare il DNS del DHCP. Dalla grafica: *Impostazioni di Sistema → Wi-Fi → Dettagli → DNS*.

**Verifica.** `networksetup -getdnsservers Wi-Fi` risponde che non ci sono server impostati; `nslookup www.officinarossi.example` ottiene risposta da `192.168.10.125`; la pagina si apre. In una nuova cattura, dopo ogni domanda c'è la risposta. **Perché il telefono funziona:** prende **tutto** dal DHCP, DNS compreso. È la prova che la rete sta bene e che il guasto è nel client.

**Come evitarlo:** il Mac non è tuo, quindi spieghi al commercialista che cosa hai cambiato. Se in un altro posto quel DNS manuale gli serve, gli conviene creare su macOS una *posizione* di rete apposta.

Rileggi [23.5 in L23](L23_client.md#l23_5) e [44.6 in L44](L44_dns.md#l44_6).

</details>

### Guasto 5 · Giovedì pomeriggio: il tablet nuovo dei meccanici

<a id="ct-l65-02"></a>
**Caso tuo · CT-L65-02** · l'ultimo arrivato resta fuori

I meccanici hanno un tablet di diagnosi nuovo, con Windows. Entra in `Rossi-Staff` con le credenziali giuste e finisce nella VLAN 30, ma poi: «Nessuna connessione Internet». Indirizzo: `169.254.30.8`. Gli altri dispositivi dell'officina funzionano, e lo stesso tablet, con le credenziali di Marta, va benissimo nella VLAN 10.

Cattura sul tablet, filtro `dhcp`:

```
N.   Tempo      Origine  Destinazione     Prot.  Info
4    0.000000   0.0.0.0  255.255.255.255  DHCP   DHCP Discover
9    4.012633   0.0.0.0  255.255.255.255  DHCP   DHCP Discover
17   12.040918  0.0.0.0  255.255.255.255  DHCP   DHCP Discover
31   28.077102  0.0.0.0  255.255.255.255  DHCP   DHCP Discover
```

Su R1 (dai prestiti sono tolte le colonne *Type*, *State* e *Interface*, e le righe delle altre VLAN):

```
R1-OFFICINA# show ip dhcp pool OFFICINA
Pool OFFICINA :
 …
 Total addresses                : 14
 Leased addresses               : 10
 Excluded addresses             : 4
 …
R1-OFFICINA# show ip dhcp binding
192.168.10.211  013c.5282.7b04.11       Jan 21 2028 08:02 AM
192.168.10.212  013c.5282.7b04.2e       Jan 21 2028 08:03 AM
192.168.10.213  01da.3f11.90c2.07       Jan 21 2028 08:05 AM
192.168.10.214  0182.a4e0.517b.c9       Jan 21 2028 08:06 AM
192.168.10.215  01f6.0b72.3d18.aa       Jan 21 2028 08:11 AM
192.168.10.216  013c.5282.7b04.35       Jan 21 2028 08:14 AM
192.168.10.217  014e.c8d5.0217.63       Jan 21 2028 01:07 PM
192.168.10.218  01ae.19f7.6c40.5d       Jan 21 2028 01:09 PM
192.168.10.219  0166.2b8e.d1f3.90       Jan 21 2028 01:10 PM
192.168.10.220  01c2.7750.ee09.1b       Jan 21 2028 01:12 PM
```

*Indizio:* conta gli indirizzi. Poi togli lo `01` iniziale da ogni Client-ID e guarda la **seconda cifra** del MAC.

Trova la causa immediata e quella di fondo. Proponi un rimedio per oggi e uno che duri.

<details>
<summary>Soluzione</summary>

**Prove.** Il tablet chiede (Discover) e nessuno offre. L'autenticazione è riuscita, e il server DHCP è vivo: altri dispositivi hanno ricevuto un indirizzo oggi. Il pool ha 14 indirizzi nella `/28`, 4 esclusi (`.209` gateway virtuale, `.210` stazione, `.221` e `.222` router) e **10 prestati**. 14 − 4 − 10 = **0**.

**Causa immediata:** il **pool è esaurito**.

**Causa di fondo.** Chi ha preso dieci indirizzi? Tre MAC cominciano con `3c52.82`: sono i dispositivi dell'officina. Gli altri sette cominciano con `da`, `82`, `f6`, `4e`, `ae`, `66`, `c2`. La seconda cifra è sempre **2, 6, a, e**: sono indirizzi **amministrati localmente**, quasi certamente i MAC **casuali** dei telefoni moderni ([11.6 in L11](L11_ethernet_frame_mac.md#l11_6)). Chiedi, e ti confermano: i meccanici hanno messo le credenziali `Rossi-Staff` anche nei **telefoni personali**. Quattro prestiti sono dell'una passata, la pausa pranzo.

**Rimedio per oggi.** Due meccanici passano i loro telefoni su `Rossi-Clienti`. I loro due prestiti, che trovi confrontando il MAC mostrato dal telefono, si liberano a mano:

```
R1-OFFICINA# clear ip dhcp binding 192.168.10.219
R1-OFFICINA# clear ip dhcp binding 192.168.10.220
```

Cancellare un prestito **senza** staccare il telefono è rischioso: il telefono crede di avere ancora l'indirizzo, e R1 potrebbe darlo a un altro. Poi il tablet riprova, riceve uno dei due indirizzi, e la diagnosi parte.

**Rimedio che dura.** I telefoni personali non devono stare nella rete della diagnosi: è una questione di sicurezza prima che di indirizzi. Marta lo dice a tutti, e il tecnico, al ritorno, farà in modo che in quel gruppo entrino solo i dispositivi aziendali. Allargare la `/28` vorrebbe dire rifare il piano degli indirizzi per dare spazio a chi lì non dovrebbe esserci. Accorciare il prestito aiuta, ma nasconde il problema.

**Verifica:** `show ip dhcp pool OFFICINA` con meno di 10 prestiti, tablet con indirizzo e DNS, telefoni in `192.168.10.0/25`. **Come evitarlo:** un controllo mensile dei pool quasi pieni.

Rileggi [43.6 in L43](L43_dhcpv4.md#l43_6) e [51.5 in L51](L51_sicurezza_wifi.md#l51_5).

</details>

### Guasto 6 · Venerdì: funziona tutto, ma è lento

<a id="ct-l65-03"></a>
**Caso tuo · CT-L65-03** · la linea che nessuno usa

Venerdì 21 gennaio, ore 9. Luca: «Non c'è niente di rotto, eh. Ma da ieri sera il gestionale è lento, e le foto delle auto ci mettono una vita». In ufficio tutto normale.

Dal PC di Luca:

```
C:\> tracert -d 192.168.10.170
  1     1 ms     1 ms     1 ms  192.168.10.129
  2    24 ms    23 ms    27 ms  192.168.10.245
  3    25 ms    24 ms    26 ms  192.168.10.170
```

Da R1:

```
R1-OFFICINA# show ip interface brief
GigabitEthernet0/0/2   192.168.10.241  YES NVRAM  up                    up
Tunnel1                192.168.10.245  YES NVRAM  up                    up
…
R1-OFFICINA# show ip route 192.168.10.128
Routing entry for 192.168.10.128/27
  Known via "static", distance 250, metric 0 (connected)
  Routing Descriptor Blocks:
  * directly connected, via Tunnel1
…
R1-OFFICINA# show ip ospf neighbor

R1-OFFICINA# show logging | include CONFIG_I|ADJCHG
Jan 20 18:41:33.412 CET: %SYS-5-CONFIG_I: Configured from console by allievo on vty0 (192.168.10.234)
Jan 20 18:42:09.087 CET: %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/0/2
 from FULL to DOWN, Neighbor Down: Dead timer expired
R1-OFFICINA# show access-lists CARROZZERIA-IN
Extended IP access list CARROZZERIA-IN
    10 permit ip 192.168.10.128 0.0.0.31 any (412 matches)
R1-OFFICINA# show ip interface GigabitEthernet0/0/2 | include access list
  Outgoing access list is not set
  Inbound  access list is CARROZZERIA-IN
```

Da R-CARROZZERIA:

```
R-CARROZZERIA# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           0   INIT/  -        00:00:34    192.168.10.241  GigabitEthernet0/0/0
```

Nessun indizio. Compila la pagina del quaderno: sintomo, chi è colpito, prove, causa, correzione, verifica, come evitarlo. Spiega **ogni** dato che usi.

<details>
<summary>Soluzione</summary>

**Sintomo.** Lentezza, non interruzione, da giovedì sera. Colpita solo la carrozzeria.

**Prove.**

- Il `tracert` ha un secondo passo inatteso: `.245`. È l'indirizzo di `Tunnel1` su R1, la **VPN di riserva** su Internet ([59.6 in L59](L59_vpn_ipsec.md#l59_6)). Di solito lì si legge `.241`, sulla linea punto-punto: mercoledì era così. Da 2–3 ms si è passati a circa 25.
- `show ip route` conferma: verso la LAN di Luca vale la statica con distanza 250. Può vincere solo se la route OSPF è **sparita**.
- Su R1 l'elenco dei vicini OSPF è vuoto, eppure la G0/0/2 è `up/up`: non sembra un cavo.
- R-CARROZZERIA vede R1 in **INIT**: riceve i suoi Hello, ma dentro non trova il proprio router ID. Quindi **R1 non sente** R-CARROZZERIA. La comunicazione va in un verso solo: qualcosa scarta ciò che **entra** in R1.
- Il log: alle 18:41:33 finisce una sessione di configurazione, la tua. Dopo 36 secondi il vicino cade per *Dead timer expired*. Il conto torna: i 40 secondi partono dall'ultimo Hello accettato, arrivato poco prima che l'ACL entrasse in funzione.
- L'ACL `CARROZZERIA-IN`: giovedì sera hai voluto che dal punto-punto entrassero solo i PC della carrozzeria. L'unica riga permette le origini da `.128` a `.159`. Gli Hello partono da **`192.168.10.242`**, che non è in quell'intervallo. Li scarta il **`deny` implicito**, che non si vede e non ha contatore.

**Causa.** Una ACL in ingresso su G0/0/2 che non permette **OSPF**. La riserva ha funzionato così bene da **nascondere** il guasto: nessuno è rimasto fermo, e per una notte la carrozzeria ha lavorato senza rete di sicurezza.

**Correzione.**

```
R1-OFFICINA(config)# ip access-list extended CARROZZERIA-IN
R1-OFFICINA(config-ext-nacl)# 5 permit ospf host 192.168.10.242 any
R1-OFFICINA(config-ext-nacl)# 6 permit icmp host 192.168.10.242 any
R1-OFFICINA(config-ext-nacl)# 7 permit ip host 192.168.10.242 192.168.10.224 0.0.0.15
```

La riga 5 ha destinazione `any` perché su un collegamento OSPF punto-punto come questo i pacchetti vanno al multicast `224.0.0.5`, non all'indirizzo di R1: con `host 192.168.10.241` gli Hello resterebbero fuori. Con `any` passerebbe anche un eventuale pacchetto OSPF mandato direttamente a R1. La riga 6 fa passare i ping di controllo fra i due router. La riga 7 riguarda il traffico **proprio** di R-CARROZZERIA verso la VLAN 99: è uno degli apparati che chiedono gli accessi a `SRV-GESTIONE` con TACACS+ ([54.6 in L54](L54_aaa.md#l54_6)), manda lì i log, prende l'ora da R1. Anche quei pacchetti partono da `.242`. Senza la riga 7 il vicino OSPF tornerebbe, la strada pure, e l'accesso al router della carrozzeria resterebbe senza server: un secondo guasto nascosto.

**Verifica.**

```
Jan 21 09:38:14.655 CET: %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/0/2
 from LOADING to FULL, Loading Done
```

`show ip ospf neighbor` mostra `FULL/  -` sui due router; la route verso `192.168.10.128/27` è di nuovo `O`, distanza 110; il `tracert` di Luca passa da `.241`; le foto si caricano. E la regola che volevi vale ancora: un'origine estranea sul punto-punto viene scartata.

**Un'ultima scoperta.** Per tutta la notte il traffico è entrato da `Tunnel1`, dove `CARROZZERIA-IN` **non** è applicata. Una regola messa su una sola delle due porte non è una regola: decidi con il tecnico se serve anche lì.

**Come evitarlo.** Prima di applicare una ACL su un collegamento fra router, elenca i **protocolli di controllo** che lo attraversano. Dopo la modifica guarda `show ip ospf neighbor` e aspetta **più** del dead timer: qui il danno è arrivato quando avevi già chiuso la sessione. E fai in modo che il passaggio alla riserva **avvisi** qualcuno: il messaggio `%OSPF-5-ADJCHG` era su `SRV-GESTIONE` da più di quattordici ore.

Rileggi [40.5 in L40](L40_ospf_reti.md#l40_5) e [56.7 in L56](L56_acl_estese.md#l56_7).

</details>

Lunedì il tecnico torna, abbronzato. Legge il quaderno in piedi, accanto alla macchina del caffè, senza dire una parola. Arriva all'ultima pagina, quella in cui l'errore era tuo e l'hai scritto.

«Il guasto numero sei», dice, «è quello che preferisco. Non perché è difficile. Perché **lui non si faceva vedere**, e tu l'hai cercato lo stesso.»

Marta, dalla porta: «E allora le prossime ferie le prendo io.»

---

<a id="l65_9"></a>
## 65.9 Laboratorio: rompi e ripara

<a id="a-l65-01"></a>
**Attività · A-L65-01** · cinque guasti da seminare in Packet Tracer

File proposto: `L65_officina_guasti.pkt`. È una versione ridotta della rete: `R1-OFFICINA` e `R-CARROZZERIA` (**ISR4331**), `SW1-UFFICIO` (**2960-24TT**), `PC-MARTA` su Fa0/1, `PC-PAOLA` su Fa0/4, un **Server-PT** `GESTIONALE` su Fa0/5, `PC-LUCA` in carrozzeria. Non ci sono R2, HSRP né la VPN. Il collegamento fra i router usa la G0/0/2 di R1, che è un alloggiamento SFP: a router spento inserisci un modulo **GLC-T**, come in [37.8 in L37](L37_statiche_ipv4.md#l37_8).

1. **La base.** `SW1-UFFICIO`: VLAN 10, porte Fa0/1, Fa0/4 e Fa0/5 in accesso nella VLAN 10; Fa0/24 trunk verso R1 G0/0/1, con la sola VLAN 10 ammessa.
2. **R1:** `G0/0/1.10` con `encapsulation dot1Q 10` e `192.168.10.161 255.255.255.224`; G0/0/2 `192.168.10.241 255.255.255.252`; accendi G0/0/1 e G0/0/2. Pool DHCP `UFFICIO`: rete `192.168.10.160 255.255.255.224`, `default-router 192.168.10.161`, esclusi `.161`–`.174` e `.189`–`.190`.
3. **R-CARROZZERIA:** G0/0/0 `192.168.10.242 255.255.255.252` verso R1; G0/0/1 `192.168.10.129 255.255.255.224` verso `PC-LUCA` (`192.168.10.130/27`, gateway `.129`).
4. **OSPF** sui due router: processo 1, area 0, su tutte le reti, con `ip ospf network point-to-point` sul collegamento fra loro. In Packet Tracer, se il vicino non risale, salva la configurazione sui due router e riavviali con `reload` (L40). `GESTIONALE` `192.168.10.170/27`, gateway `.161`; `PC-MARTA` e `PC-PAOLA` in DHCP.
5. **Verifica** che Luca, Marta e Paola raggiungano `.170`. Salva il file come «sano».
6. **Guasto A:** sulla Fa0/4 `switchport access vlan 11`. Da `PC-PAOLA`, di nuovo *DHCP*. Osserva sintomo e prove, poi ripara.
7. **Guasto B:** sul server cambia il gateway in `192.168.10.190`. Prova da Marta e da Luca. Su R1 fai il **ping esteso** con le domande, scegliendo come origine `192.168.10.241`. Ripara.
8. **Guasto C:** su R1 crea `ip access-list extended CARROZZERIA-IN` con `permit ip 192.168.10.128 0.0.0.31 any` e applicala `in` su G0/0/2. Aspetta un minuto (*Fast Forward Time*). Guarda `show ip ospf neighbor` sui due router e prova da Luca. Ripara.
9. **Guasto D:** su `GESTIONALE` accendi il servizio **DNS** con un record A `gestionale.officinarossi.example` → `192.168.10.170`; nel pool di R1 aggiungi `dns-server 192.168.10.170` e rinnova il DHCP sui PC. Il ping per nome funziona. Poi su `PC-PAOLA` passa a *Static*: stesso indirizzo, maschera e gateway, ma DNS `192.168.1.1`. Ping per indirizzo, poi per nome. Ripara.
10. **Guasto E:** su R1 guarda `show ip dhcp binding`: `PC-MARTA` e `PC-PAOLA` hanno i loro due indirizzi, di solito `.175` e `.176`. Esaurisci il resto del pool con `ip dhcp excluded-address 192.168.10.177 192.168.10.188`. Ora arriva un terzo PC, `PC-NUOVO`: collegalo alla Fa0/6, in accesso nella VLAN 10, e mettilo in *DHCP*. Che cosa riceve? Guarda di nuovo `show ip dhcp binding`. Ripara con `no` davanti alla riga che hai aggiunto, e riprova.

<details>
<summary>Che cosa aspettarsi</summary>

- **Guasto A:** `PC-PAOLA` riceve un `169.254.x.x` (o «DHCP request failed»); `show vlan brief` mostra `VLAN0011`. Dopo la riparazione, un indirizzo da `.175` in su.
- **Guasto B:** Marta raggiunge il server, Luca no. Il ping semplice da R1 riesce, quello con origine `.241` fallisce. Qui `.190` non esiste proprio, quindi è peggio che all'officina: il server non raggiunge **nessuna** altra rete.
- **Guasto C:** entro circa 40 secondi il vicino sparisce su R1. Qui non c'è la VPN di riserva, quindi Luca **perde** il gestionale: il guasto che all'officina era nascosto, senza riserva si vede subito. Si ripara con `5 permit ospf host 192.168.10.242 any`.
- **Guasto D** (è il guasto 4 dell'officina): per indirizzo va, per nome no. Torna a posto rimettendo il PC in *DHCP*.
- **Guasto E** (è il guasto 5): i due indirizzi liberi sono già prestati, gli altri sono esclusi. `PC-NUOVO` finisce con un `169.254.x.x`, mentre Marta e Paola lavorano come sempre: «gli altri sì, quello nuovo no» è la firma del pool esaurito. Dopo la riparazione riceve `.177`. Se i due prestiti avevano indirizzi diversi da `.175` e `.176`, adatta l'intervallo da escludere.
- Il **guasto 1** in questo laboratorio non si riproduce. Dalla versione 9.2 Packet Tracer permette a chi prepara un'attività di inserire un cavo guasto, ma qui i cavi sono sani. Per vedere crescere i CRC come nell'esempio, conta su hardware vero.
- Il dialogo del ping esteso in Packet Tracer può avere qualche domanda in meno. La stringa dei risultati si legge allo stesso modo.
- Per vedere i pacchetti usa la modalità **Simulation**: i dettagli di ogni busta sono la «cattura» di Packet Tracer. Sul 2960 puoi provare anche lo SPAN di 65.6: `monitor session 1 source interface` e `monitor session 1 destination interface`, con un dispositivo *Sniffer* sulla porta di destinazione. Se la parola `both` è rifiutata, toglila: i due versi sono già il valore predefinito.

</details>

<a id="a-l65-02"></a>
**Attività · A-L65-02** · variante senza istruzioni: il guasto al buio

Parti dal file «sano». Chiedi a qualcuno di scegliere a caso **uno** di questi interventi, farlo e non dirti quale. Se lavori da solo, prepara una copia del file per ogni guasto, mescola i nomi e aprine una il giorno dopo.

Gli interventi: `shutdown` su una porta di accesso; maschera sbagliata su un PC; `encapsulation dot1Q` con un numero sbagliato su R1; `passive-interface` sul collegamento OSPF; `default-router` sbagliato nel pool DHCP; il cavo di Paola spostato su un'altra porta.

Hai quindici minuti. Scrivi ogni comando che lanci e **perché**. Alla fine conta quanti ne servivano davvero.

<details>
<summary>Che cosa aspettarsi</summary>

Con il metodo bastano spesso pochi comandi: l'indirizzo del client, un ping al gateway, `show interfaces status`, `show vlan brief`, `show ip interface brief`, `show ip route`. Se ne hai lanciati venti, rileggi la lista e cerca il punto in cui hai smesso di ragionare.

La firma di ciascun guasto: porta spenta → `disabled`; maschera sbagliata → il PC può raggiungere alcune destinazioni e non altre; tag sbagliato → **tutta** la VLAN senza gateway; interfaccia passiva → nessun vicino OSPF, ma `up/up`; `default-router` sbagliato → la VLAN parla al suo interno e non esce; cavo spostato → MAC su un'altra porta, o porta in un'altra VLAN.

</details>

<a id="a-l65-03"></a>
**Attività · A-L65-03** · la tua prima cattura vera

Sul **tuo** computer e sulla **tua** rete, con Wireshark (scaricalo dal sito ufficiale `wireshark.org`).

1. Avvia la cattura sulla scheda in uso (Wi-Fi o Ethernet). Apri un sito che non visiti da tempo. Ferma la cattura.
2. Filtro `dns`: trova la domanda con il nome del sito e la risposta. Chi è il server?
3. Filtro `tcp.flags.syn == 1`: trova SYN e SYN-ACK verso l'indirizzo trovato. Quanto tempo passa fra i due?
4. Filtro `arp`: chi cerca chi?
5. Scegli tre righe a caso e di' ad alta voce a quale livello lavora il protocollo indicato.

<details>
<summary>Che cosa aspettarsi</summary>

Il server DNS è spesso il tuo router di casa. Se non vedi DNS, il browser potrebbe usare il DNS cifrato (*DNS over HTTPS*): prova con `nslookup`, che lo interroga in chiaro. Al posto di TCP potresti trovare **QUIC**, che viaggia su UDP 443: è il trasporto di HTTP/3. I tempi verso un sito vanno da pochi millesimi di secondo a più di cento, e somigliano a quelli del ping.

Nella cattura c'è il tuo traffico privato: alla fine cancella il file, e non mandarlo a nessuno.

</details>

---

<a id="l65_10"></a>
## 65.10 Spiegalo con parole tue

<a id="e-l65-01"></a>
**Spiegalo con parole tue · E-L65-01** · *risposta aperta*

Marta ti chiede, e tu rispondi in 6–8 righe: «Quando qualcosa si rompe, perché non provi subito a riavviare tutto?». Usa le parole sintomo, prova, ipotesi e verifica.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- distingue **sintomo** e **causa**;
- dice che il riavvio cancella le **prove** e ferma anche chi lavora;
- descrive il giro ipotesi → prova → una modifica → verifica;
- ammette che a volte si ripristina prima il servizio, per scelta e dopo aver salvato i dati.

**Esempio:** «Il sintomo è quello che vedi tu; la causa può stare da un'altra parte. Se riavvio tutto, perdo i registri e i contatori, cioè le prove, e fermo anche chi stava lavorando. Magari riparte, ma non so perché, e fra una settimana siamo da capo. Allora chiedo a chi succede e da quando, faccio un'ipotesi, e cerco la prova che la conferma o la smonta. Poi cambio una cosa sola, e faccio la verifica con la persona che mi ha chiamato. Se l'officina è ferma e tu mi dici di ripartire subito, lo faccio: ma prima salvo i dati, così la causa la cerchiamo dopo.»

</details>

---

<a id="l65_r2"></a>
## Riepilogo

- **Sette passi:** definire, raccogliere, ipotizzare, provare, correggere, verificare, documentare. Una modifica alla volta.
- **Quattro strade:** dal basso, dall'alto, divide et impera (parti dal ping), confronto (cerca la differenza con un gemello sano).
- Ogni livello ha i suoi `show`. I **contatori** valgono per quanto **crescono**; il **log** ti dice quando, e `CONFIG_I` ti dice chi era in configurazione.
- **Ping esteso:** l'origine prova il **ritorno**; il numero scopre le perdite a tratti; dimensione e DF scoprono i problemi di MTU. **Traceroute** mostra quale strada è stata presa.
- **Cattura:** sul client, o con **SPAN** sullo switch. Filtro di cattura prima, filtro di visualizzazione dopo. Si legge per blocchi: nome, MAC, apertura, dati.
- `SYN` → `RST`: rifiutato. `SYN` → silenzio: scartato, o ritorno assente. Apertura riuscita e poi errore: cerca nell'applicazione.
- I sei guasti: cavo danneggiato, VLAN creata per errore, gateway del server sbagliato, DNS scritto a mano, pool esaurito, ACL che scarta OSPF.
- Una riserva che funziona può **nascondere** un guasto: deve avvisare.

Nella prossima lezione cambi mestiere: invece di riparare una rete, ne disegni una.

---

<a id="l65_v"></a>
## 65.11 Verifica della lezione

<a id="v-l65-01"></a>
### V-L65-01 · scenario

Tutti i PC di una VLAN non escono dalla loro rete; fra loro comunicano. Le altre VLAN funzionano. Da dove cominci, e che cosa escludi subito?

<a id="v-l65-02"></a>
### V-L65-02 · abbinamento

| Ciò che vedi nella cattura | Spiegazione |
| --- | --- |
| 1. SYN, poi RST subito | a. Il server DHCP non risponde, o non ha indirizzi |
| 2. SYN ripetuto tre volte, nessuna risposta | b. La porta è chiusa sul server |
| 3. Quattro Discover, nessuna Offer | c. Un filtro scarta in silenzio, o manca il ritorno |
| 4. «Who has 192.168.10.161?» ripetuto, nessuna risposta | d. Il gateway non è raggiungibile al livello 2 |

<a id="v-l65-03"></a>
### V-L65-03 · lettura di un output

```
SW1-UFFICIO# ping 192.168.10.130 size 1500 df-bit
Sending 5, 1500-byte ICMP Echos to 192.168.10.130, timeout is 2 seconds:
Packet sent with the DF bit set
M.M.M
Success rate is 0 percent (0/5)
SW1-UFFICIO# ping 192.168.10.130 size 1400 df-bit
Sending 5, 1400-byte ICMP Echos to 192.168.10.130, timeout is 2 seconds:
Packet sent with the DF bit set
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 23/25/29 ms
```

Che cosa ne deduci?

- **A.** Il PC `.130` è spento per metà del tempo.
- **B.** Manca la route verso `192.168.10.128/27`.
- **C.** Un'ACL blocca ICMP.
- **D.** Un tratto della strada accetta pacchetti più piccoli di 1500 byte: probabilmente si sta usando il tunnel.

<a id="v-l65-04"></a>
### V-L65-04 · trova l'errore

Un collega scrive nel quaderno: «Gestionale lento. Ho cambiato il cavo del server, riavviato R1, aggiornato il browser e allungato il prestito DHCP. Ora va. Causa: risolta». Indica almeno tre errori di metodo.

<a id="v-l65-05"></a>
### V-L65-05 · risposta breve

Scrivi il filtro di visualizzazione di Wireshark per vedere solo il traffico TCP verso o da `192.168.10.171` sulla porta 9100.

<a id="v-l65-06"></a>
### V-L65-06 · ripasso L26 · vero o falso, con motivazione

Dopo un cambio di cavo, una porta in fibra resta `notconnect` e `show interfaces transceiver` indica −40 dBm in ricezione. «La potenza è troppo alta e acceca il ricevitore.»

<a id="v-l65-07"></a>
### V-L65-07 · ripasso L46 · vero o falso, con motivazione

«`%SYS-5-CONFIG_I: Configured from console by allievo on vty0` dimostra che `allievo` era davanti all'apparato con il cavo console e ha salvato la configurazione.»

<a id="v-l65-08"></a>
### V-L65-08 · ripasso L42 · risposta breve

Quale gateway va scritto su un server nella VLAN 10 dell'officina: `.161`, `.189` o `.190`? Perché non gli altri due?

<a id="v-l65-09"></a>
### V-L65-09 · ripasso L52 · scenario

Un cliente dice: «Mi collego a `Rossi-Clienti`, il telefono ha la password salvata, ma non entra più». Il mese scorso era entrato. Gli altri clienti entrano. Qual è l'ipotesi più semplice, e come la provi?

<a id="v-l65-10"></a>
### V-L65-10 · ripasso L64 · scelta singola

Nel guasto 5 un assistente di AI ha letto il pool esaurito e propone: «Ridurre le esclusioni DHCP per liberare quattro indirizzi». Qual è il giudizio migliore?

- **A.** Giusto: più indirizzi nel pool, problema risolto.
- **B.** Sbagliato nei fatti: il pool non è esaurito.
- **C.** Giusto nei fatti, sbagliato nel rimedio: le esclusioni proteggono gateway, router e stazione, e nascerebbero conflitti.
- **D.** Da applicare, ma solo dopo aver disattivato il DHCP snooping.

---

<a id="l65_s"></a>
## 65.12 Soluzioni ragionate

<a id="s-v-l65-01"></a>
### Soluzione V-L65-01

Dal **gateway di quella VLAN**: l'interfaccia o la sottointerfaccia del router, e il trunk che ci porta. Escludi i cavi dei PC, perché fra loro comunicano, e la linea verso Internet, perché le altre VLAN la usano. Nemmeno il DNS spiega il sintomo: senza nomi uscirebbero lo stesso per indirizzo. Rileggi [65.2](#l65_2) e [36.7 in L36](L36_inter_vlan.md#l36_7).

<a id="s-v-l65-02"></a>
### Soluzione V-L65-02

**1–b, 2–c, 3–a, 4–d.**

Un RST è una risposta, il silenzio no. Discover senza Offer: il server non c'è, non è raggiungibile o non ha indirizzi. ARP senza risposta: il problema è al livello 2 o 1. Rileggi [65.6](#l65_6).

<a id="s-v-l65-03"></a>
### Soluzione V-L65-03

**Risposta corretta: D.**

- **A.** Con 1400 byte risponde sempre.
- **B.** Senza route fallirebbero anche i pacchetti piccoli.
- **C.** Un'ACL su ICMP li scarterebbe tutti, di qualunque misura.
- **D.** Corretta: `M` vuol dire che il pacchetto andrebbe frammentato e il bit DF lo vieta. A dirlo allo switch è R1, che dovrebbe mandarlo in `Tunnel1`, dove c'è `ip mtu 1400`; i 25 ms sono quelli della strada su Internet del guasto 6.

Rileggi [65.5](#l65_5) e [59.6 in L59](L59_vpn_ipsec.md#l59_6).

<a id="s-v-l65-04"></a>
### Soluzione V-L65-04

Fra gli errori: **quattro modifiche insieme**, quindi non si sa quale sia servita; il **riavvio** ha cancellato le prove; non c'è la definizione del problema (a chi, da quando, quanto lento); «causa: risolta» **non è una causa**; manca la verifica con gli utenti; il prestito DHCP non c'entra con la lentezza ed è rimasto cambiato. Rileggi [65.2](#l65_2).

<a id="s-v-l65-05"></a>
### Soluzione V-L65-05

`ip.addr == 192.168.10.171 && tcp.port == 9100`. Con `ip.dst` vedresti solo un verso. `host 192.168.10.171 and tcp port 9100` sarebbe un filtro di **cattura**: ha un'altra sintassi e un altro posto. Rileggi [65.6](#l65_6).

<a id="s-v-l65-06"></a>
### Soluzione V-L65-06

**Falso**, è il contrario: più il numero è negativo, più la potenza è **bassa**, e −40 dBm è in pratica buio. Dopo un cambio di cavo il primo sospetto è lo scambio delle due fibre (TX con TX); poi un cavetto difettoso o l'altro capo spento. Rileggi [26.7 in L26](L26_interfacce.md#l26_7).

<a id="s-v-l65-07"></a>
### Soluzione V-L65-07

**Falso**, due volte. «from console» è una formula fissa: `vty0` dice che la sessione era **remota**. E il messaggio segnala l'uscita dalla modalità di configurazione, non il salvataggio. Non dice nemmeno che `allievo` abbia fatto danni: ti dà un'ora e un nome da confrontare con gli altri eventi. Rileggi [46.2 in L46](L46_syslog_ntp.md#l46_2).

<a id="s-v-l65-08"></a>
### Soluzione V-L65-08

**`192.168.10.161`**, l'indirizzo **virtuale** di HSRP: risponde sempre il router attivo, chiunque sia. `.189` è R1: se R1 si ferma, il server resta senza uscita. `.190` è R2, che non conosce la carrozzeria né Internet: è il guasto 3. Rileggi [42.3 in L42](L42_hsrp_vrrp.md#l42_3).

<a id="s-v-l65-09"></a>
### Soluzione V-L65-09

La password di `Rossi-Clienti` **cambia ogni mese**, e il telefono usa ancora quella vecchia. Prova: far **dimenticare** la rete e inserire la password del cartello di oggi. Se entra, l'ipotesi è confermata. Se non entra, si guarda il tipo di sicurezza che il dispositivo supporta. Rileggi [52.5 in L52](L52_client_non_connessi.md#l52_5).

<a id="s-v-l65-10"></a>
### Soluzione V-L65-10

**Risposta corretta: C.**

- **A.** Darebbe ai telefoni l'indirizzo del gateway o della stazione.
- **B.** Il fatto è vero: 10 prestiti su 10 disponibili.
- **C.** Corretta: diagnosi giusta, rimedio dannoso. È lo schema visto in L64.
- **D.** Lo snooping non c'entra, e spegnerlo toglierebbe una protezione.

Rileggi [64.6 in L64](L64_ai_agentica.md#l64_6).

---

<a id="l65_k"></a>
## 65.13 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L65-01 | I sette passi del troubleshooting? | Definire, raccogliere, ipotizzare, provare, correggere, verificare, documentare |
| K-L65-02 | Le prime due domande? | Chi è colpito? Che cosa è cambiato? |
| K-L65-03 | Che cos'è il divide et impera? | Partire dal mezzo, di solito con un ping, ed escludere circa metà delle cause |
| K-L65-04 | Quando conviene il confronto? | Quando hai un gemello che funziona |
| K-L65-05 | Perché scegliere l'origine di un ping? | Per provare il ritorno verso un'altra rete |
| K-L65-06 | Che cosa vuol dire `M` in un ping Cisco? | Pacchetto troppo grande e DF attivo: frammentazione vietata |
| K-L65-07 | Che cosa fa SPAN? | Copia il traffico di una porta su un'altra, per catturarlo |
| K-L65-08 | Filtro di cattura e di visualizzazione? | Il primo decide che cosa registrare, il secondo che cosa mostrare |
| K-L65-09 | SYN seguito da RST? | Qualcuno ha risposto no: porta chiusa o rifiuto attivo |
| K-L65-10 | SYN ripetuti senza risposta? | Scartati lungo la strada, o ritorno assente |

---

<a id="l65_f"></a>
## Fonti della lezione

- Cisco, programma ufficiale dell'esame 200-301 v2.0, obiettivi 1.1, 1.6, 2.4.
- Cisco, *Understand Ping and Traceroute Commands*, documento 12778, e *Understand the Extended Ping and Extended Traceroute Commands*, documento 13730 (ping esteso, simboli `!`, `.`, `U`, `M`). Cisco, guida del Catalyst 2960, IOS 15.0(2)SE, e *Network Management Configuration Guide*, Catalyst 9300, IOS XE 17.12, capitolo su SPAN (`monitor session`, porta di destinazione, opzione *ingress*).
- Cisco, *Configure Catalyst Switched Port Analyzer (SPAN): Example*, documento 10570 (porta di destinazione in stato `down (monitoring)`), https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/10570-41.html.
- Cisco, *TDR for cable status*, IOS XE 17 (la prova può toccare lo stato del collegamento), https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/infra/tdr/tdr-for-cable-status.html.
- Wireshark Foundation, *Wireshark User's Guide* e *Display Filter Reference* (sintassi dei filtri, numeri di sequenza relativi, `tcp.analysis.retransmission`) (versione 5.1.0 della guida). Numeri di sequenza relativi (non riscontrato).
- Cisco Packet Tracer, guida in linea: comandi dello switch, https://tutorials.ptnetacad.net/help/default/CLI_switchIOS.htm; novità della 9.2, https://tutorials.ptnetacad.net/help/default/whatsNew.htm.
- IETF, RFC 9293, 2022 (TCP: apertura, RST); RFC 2131, 1997 (DHCP); RFC 2328, 1998 (OSPFv2: stati dei vicini, dead timer, indirizzo di destinazione sulle reti punto-punto).
- Cisco Networking Academy, guida in linea di Packet Tracer, [elenco dei comandi del 2960](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): `monitor session` (versione 9.2, consultata il 22/12/2026).
- I sette passi e i quattro approcci sono una sintesi didattica di schemi molto diffusi: altri testi ne contano di più o di meno, con nomi simili.

I sei guasti, i contatori, gli orari, i MAC e le catture sono costruiti per la lezione; gli output sono accorciati e il loro formato cambia fra modelli e versioni.

---

[← Lezione 64 · AI agentica e assistenti di rete](L64_ai_agentica.md) · [Indice](../README.md#indice) · [Lezione 66 · Progetto finale: terza sede →](L66_progetto_finale.md)
