<a id="l43"></a>
# Lezione 43 · DHCPv4

*Parte VI · Servizi che fanno funzionare tutto*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti, laboratorio compreso. La pausa naturale è dopo il paragrafo 43.5. |
| **Ti serve** | Quaderno, Packet Tracer e il terminale del tuo computer. |
| **Prima di questa lezione** | [L20 ARP](L20_arp.md) (broadcast e unicast), [L36 Routing fra VLAN](L36_inter_vlan.md#l36) (sottointerfacce) e [L42 HSRP e VRRP](L42_hsrp_vrrp.md) (il gateway virtuale). |
| **Esame CCNA v2.0** | 1.7: diagnosticare i problemi di DHCPv4 su apparati IOS come client, server e relay. Per trovare il guasto devi prima sapere come si configura: qui fai tutte e due le cose. |

**Alla fine di questa lezione saprai:**

1. descrivere i quattro messaggi di **DHCP** (*Discover, Offer, Request, Ack*), con indirizzi e porte;
2. spiegare il **lease** e il suo rinnovo;
3. configurare un router Cisco come **server DHCP**: indirizzi esclusi, pool, gateway, DNS, dominio, durata;
4. configurare e spiegare il **relay** con `ip helper-address`;
5. configurare un'interfaccia del router come **client DHCP**, e verificare tutto con `show ip dhcp binding` e i comandi collegati.

---

<a id="l43_1"></a>
## 43.1 Il problema di oggi: i nuovi portatili

Marta ha ordinato tre portatili per l'ufficio: arrivano giovedì. Ma prima che arrivino succede una cosa istruttiva. Mercoledì mattina i tablet di Giorgio e dei meccanici e i PC dell'ufficio si accendono e non trovano niente: indirizzo `169.254.x.x`, niente gestionale. Il tecnico va dritto all'armadio di rete, guarda in basso e sospira: accanto agli switch c'è un vecchio mini-PC, spento. Martedì sera qualcuno gli ha staccato la spina per attaccarci l'aspirapolvere.

Era il **suo** mini-PC. Fino alla migrazione gli indirizzi li dava la scatoletta, ma dal sabato di L37 la scatoletta sta da sola su un piccolo collegamento verso `R1-OFFICINA`: le VLAN non le vede più e non sa distribuire indirizzi nelle loro reti. Quel giorno c'era già troppo da fare, e il tecnico si era arrangiato da sé: aveva prestato all'officina il mini-PC, con sopra un programma che distribuisce gli indirizzi e li presta per dodici ore: quelli di ieri, nella notte, sono scaduti. «Doveva restare lì una settimana», ammette.

> «Domani accendo tre portatili nuovi e non voglio scrivere niente a mano. Ma gli indirizzi di tutta l'officina non possono dipendere da una spina. Chi li darà, d'ora in poi? E un computer appena tolto dalla scatola, che non sa niente della rete, a chi lo chiede?»

Il tecnico riattacca la spina per oggi, ma non ha dubbi: il lavoro passa a `R1-OFFICINA`, che è già in tutte le VLAN, è sempre acceso e lo gestite voi, configurazione salvata compresa. Prima che tu lo configuri, però, devi capire come un computer «senza niente» riesce a farsi dare tutto.

<a id="l43_p"></a>
### Prova a indovinare

<a id="p-l43-01"></a>
**Prova a indovinare · P-L43-01** · *previsione*

Un portatile appena acceso non ha indirizzo IP e non sa dove sia il server che li distribuisce. Con quali indirizzi IP manda la sua prima richiesta?

- **A.** Origine `0.0.0.0`, destinazione `255.255.255.255`.
- **B.** Origine `169.254.x.x`, destinazione il gateway.
- **C.** Origine `0.0.0.0`, destinazione l'indirizzo del server DHCP.
- **D.** Origine l'ultimo indirizzo che aveva, destinazione `192.168.10.255`.

<a id="p-l43-02"></a>
**Prova a indovinare · P-L43-02** · *previsione*

In una rete con molte VLAN, il server DHCP sta in **un'altra** rete, oltre il router. Che cosa succede alla richiesta del portatile quando arriva al router?

- **A.** Il router la inoltra al server, perché riconosce che è DHCP.
- **B.** Il router risponde al posto del server.
- **C.** Il router la scarta, salvo una configurazione apposita.
- **D.** La richiesta non arriva mai al router, perché lo switch la manda direttamente al server.

Le risposte arriveranno nei paragrafi 43.3 e 43.7.

<a id="l43_r"></a>
### Cosa ti serve già sapere

<a id="r-l43-01"></a>
**Controllo lampo · R-L43-01**

Che cosa significano gli indirizzi `0.0.0.0` (come origine) e `255.255.255.255` (come destinazione)? Un router inoltra un pacchetto destinato a `255.255.255.255`?

<details>
<summary>Riscontro</summary>

`0.0.0.0` come origine vuol dire «non ho ancora un indirizzo»; `255.255.255.255` è il **broadcast limitato**, «tutti nella mia rete locale». Un router **non** lo inoltra. Rileggi [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

</details>

<a id="r-l43-02"></a>
**Controllo lampo · R-L43-02**

DHCP usa TCP o UDP? Su quali porte?

<details>
<summary>Riscontro</summary>

**UDP**: porta **67** per il server, **68** per il client. Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

</details>

<a id="r-l43-03"></a>
**Controllo lampo · R-L43-03**

Nella VLAN 10 dell'officina, qual è il gateway dei PC dopo la lezione 42, e a chi appartiene?

<details>
<summary>Riscontro</summary>

`192.168.10.161`, l'**indirizzo virtuale** del gruppo HSRP 10: lo serve il router attivo (R1, con indirizzo reale `.189`), e R2 (`.190`) subentra se R1 si guasta. Rileggi [42.4 in L42](L42_hsrp_vrrp.md#l42_4).

</details>

---

<a id="l43_2"></a>
## 43.2 Che cosa chiede un computer alla rete

In L23 hai visto i parametri che un client deve avere: indirizzo e maschera, gateway, server DNS. Scriverli a mano su ogni computer è lento, e prima o poi qualcuno sbaglia una cifra o usa un indirizzo già occupato (lo Studio Ferri ne sa qualcosa). Il **DHCP** (*Dynamic Host Configuration Protocol*) li fa distribuire da un **server**, che tiene l'elenco degli indirizzi liberi e di quelli assegnati.

Il server non regala un indirizzo per sempre: lo **presta** per un certo tempo, il **lease** (*locazione*, «affitto»). Se il computer resta in rete, rinnova il prestito; se sparisce, prima o poi l'indirizzo torna libero per qualcun altro. È così che una rete con dieci posti può servire, nel corso dei mesi, cinquanta portatili diversi.

Ogni informazione che il server manda viaggia in un campo del messaggio chiamato **opzione**, identificato da un numero. Non devi impararli a memoria, ma riconoscerli aiuta a leggere una cattura.

<a id="t-l43-01"></a>
**Tabella 43.1 · T-L43-01** · le opzioni DHCP più comuni

| Opzione | Contenuto | Sul server Cisco |
| --- | --- | --- |
| 1 | maschera | da `network` |
| 3 | gateway (*router*) | `default-router` |
| 6 | server DNS | `dns-server` |
| 15 | nome di dominio | `domain-name` |
| 51 | durata del lease | `lease` |
| 53 | tipo di messaggio (Discover, Offer…) | automatico |
| 54 | identificativo del server (il suo indirizzo) | automatico |

L'**indirizzo** offerto non è un'opzione: ha un campo tutto suo nel messaggio (*your IP address*, `yiaddr`).

---

<a id="l43_3"></a>
## 43.3 I quattro messaggi: DORA

Un client senza indirizzo ottiene la sua configurazione con quattro messaggi. Dalle iniziali dei nomi inglesi, si chiamano in breve **DORA**.

1. **Discover** (scoperta). Il client grida a tutti: «c'è un server DHCP?». Non ha un indirizzo, quindi usa come origine **`0.0.0.0`**; non sa dove sia il server, quindi manda a **`255.255.255.255`**, in un frame con destinazione `ff:ff:ff:ff:ff:ff`. Dentro c'è il suo MAC.
2. **Offer** (offerta). Ogni server che lo sente propone un indirizzo libero, con maschera, gateway, DNS e durata.
3. **Request** (richiesta). Il client sceglie un'offerta (di solito la prima) e la chiede formalmente. Lo fa ancora in **broadcast**: così anche gli altri server, se ce ne sono, sanno che la loro offerta è stata scartata e liberano l'indirizzo. Dentro c'è l'identificativo del server scelto.
4. **Ack** (conferma, *acknowledgement*). Il server conferma: da questo momento l'indirizzo è del client per la durata del lease.

Tutti e quattro viaggiano in **UDP**: verso la porta **67** quando vanno al server, verso la porta **68** quando vanno al client.

Ecco la risposta a **P-L43-01**: è la **A**. Il client non ha un indirizzo (origine `0.0.0.0`) e non conosce nessun server (destinazione il broadcast limitato). `169.254` (**B**) è ciò che il client si dà **dopo**, se nessuno risponde (L14); e un gateway non lo conosce ancora. L'indirizzo del server (**C**) è proprio quello che non sa. E un indirizzo vecchio (**D**) non è suo finché il server non lo conferma: un client che rientra in rete può **chiederlo** di nuovo, ma dentro il messaggio, non usandolo come origine.

<a id="f-l43-01"></a>
**Figura 43.1**

![Il portatile manda un Discover in broadcast da 0.0.0.0. Il router risponde con un Offer che propone 192.168.10.177 con maschera e gateway. Il portatile manda un Request in broadcast per accettare l'offerta, e il router conferma con un Ack: l'indirizzo è suo per un giorno. Ora il portatile ha la sua configurazione.](../figure/L43/F-L43-01.svg)

DORA: il client chiede a tutti, il server offre, il client sceglie a voce alta, il server conferma.

<a id="es-l43-01"></a>
**Esempio svolto · ES-L43-01** · DORA del primo portatile

Il primo portatile (MAC `58:6c:2e:91:a0:3b`) si accende nella VLAN 10. Il server è R1, che nella VLAN ha l'indirizzo reale `192.168.10.189`. Ecco i quattro messaggi, nel caso più comune in cui le risposte del server vanno in unicast.

<a id="t-l43-02"></a>
**Tabella 43.2 · T-L43-02** · gli indirizzi di DORA

| Messaggio | MAC origine → destinazione | IP origine → destinazione | Porte UDP |
| --- | --- | --- | --- |
| Discover | portatile → `ff:ff:ff:ff:ff:ff` | `0.0.0.0` → `255.255.255.255` | 68 → 67 |
| Offer | R1 → portatile | `192.168.10.189` → `192.168.10.177` | 67 → 68 |
| Request | portatile → `ff:ff:ff:ff:ff:ff` | `0.0.0.0` → `255.255.255.255` | 68 → 67 |
| Ack | R1 → portatile | `192.168.10.189` → `192.168.10.177` | 67 → 68 |

Due dettagli da notare:

- il **Request** è ancora in broadcast e con origine `0.0.0.0`: il client non usa l'indirizzo finché non arriva l'Ack;
- l'Offer e l'Ack vanno al **MAC** del portatile, letto nel Discover, e all'indirizzo offerto. Il portatile accetta il frame perché è per il suo MAC, anche se non ha ancora configurato l'IP.

**Il ragionamento in breve:** il client parla in broadcast perché non ha niente; il server gli risponde direttamente perché ne conosce il MAC.

> **All'esame · broadcast o unicast?** Discover e Request del client sono **broadcast**. Offer e Ack sono di norma **unicast** verso il MAC del client. Un client però può chiedere, con una bandierina nel messaggio (il *broadcast flag*), che le risposte gli arrivino in broadcast; alcuni sistemi lo fanno, e in una cattura vera puoi vedere Offer e Ack in broadcast. All'esame vale la regola: Discover e Request broadcast, Offer e Ack unicast.

<a id="q-l43-01"></a>
**Ferma e prova · Q-L43-01** · *scelta singola*

Perché il client manda il **Request** in broadcast, anche se ormai sa chi è il server?

- **A.** Perché non conosce ancora il MAC del server a cui deve rispondere.
- **B.** Perché il server accetta solo messaggi in broadcast.
- **C.** Perché il broadcast è più veloce dell'unicast.
- **D.** Perché gli altri server sappiano quale offerta ha scelto.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il MAC del server ce l'ha: era nel frame dell'Offer. Non è quello il motivo.
- **B.** Il server riceve anche messaggi unicast: per esempio i rinnovi (43.4).
- **C.** Non è più veloce, e disturba tutti i dispositivi della rete.
- **D.** Corretta: con più server, il Request è anche un «no grazie» per gli altri, che liberano l'indirizzo proposto.

</details>

---

<a id="l43_4"></a>
## 43.4 Il lease: prestito, rinnovo, restituzione

Il server Cisco presta gli indirizzi, per impostazione predefinita, per **un giorno**. Il client non aspetta l'ultimo minuto:

- a **metà** del lease (il tempo **T1**, 50%) manda un **Request** direttamente al server, in **unicast**: «posso tenerlo?». Di solito il server risponde con un Ack e il lease riparte da capo;
- se il server non risponde, all'**87,5%** del lease (il tempo **T2**) il client riprova in **broadcast**, rivolto a qualunque server;
- se il lease scade senza risposta, il client deve abbandonare l'indirizzo e ricomincia da capo con un Discover.

Ci sono anche altri messaggi, meno famosi: **Release** (il client restituisce l'indirizzo, per esempio con `ipconfig /release`), **Decline** (il client rifiuta l'indirizzo perché scopre che qualcun altro lo usa già, con un ARP: L20), **NAK** (il server rifiuta una richiesta, per esempio di un indirizzo che non appartiene a quella rete), **Inform** (un client con indirizzo fisso chiede solo gli altri parametri).

<a id="q-l43-02"></a>
**Ferma e prova · Q-L43-02** · *calcolo*

Un portatile riceve un lease di **un giorno** alle 8:00 di lunedì. A che ora prova il primo rinnovo in unicast? E, se il server non risponde mai, a che ora prova in broadcast?

<details>
<summary>Riscontro</summary>

T1 = 50% di 24 ore = 12 ore → **lunedì alle 20:00** (se il portatile è acceso). T2 = 87,5% di 24 ore = 21 ore → **martedì alle 5:00**. Se il portatile è spento, ci riproverà alla riaccensione: se il lease è ancora valido chiede di riavere lo stesso indirizzo, altrimenti riparte da un Discover.

</details>

---

<a id="l43_5"></a>
## 43.5 Configurare R1 come server DHCP

Il piano degli indirizzi (L17) dice già che cosa distribuire e che cosa no. In ogni VLAN ci sono indirizzi **fissi** (gateway virtuale, indirizzi reali dei router, server, stampanti, apparati) e un **intervallo** da prestare.

<a id="t-l43-03"></a>
**Tabella 43.3 · T-L43-03** · i pool DHCP dell'officina

| VLAN | Rete | Gateway (VIP) | Da escludere | Il pool distribuisce |
| --- | --- | --- | --- | --- |
| 10 UFFICIO | 192.168.10.160/27 | .161 | .161–.174, .189–.190 | .175–.188 |
| 20 MAGAZZINO | 192.168.10.192/28 | .193 | .193–.194, .201, .205–.206 | .195–.200 e .202–.204 |
| 30 OFFICINA | 192.168.10.208/28 | .209 | .209–.210, .221–.222 | .211–.220 |
| 40 OSPITI | 192.168.10.0/25 | .1 | .1–.9, .125–.126 | .10–.124 |
| 50 VOCE | 192.168.11.0/26 | 192.168.11.1 | .1–.9, .61–.62 | .10–.60 |

Nessun pool per la VLAN 60 (le telecamere hanno indirizzi fissi, da `192.168.11.70` a `.80`) né per la VLAN 99 (gli apparati di gestione si configurano a mano). Il pool degli ospiti resta pronto per il Wi-Fi della Parte VII.

Il server DHCP di IOS è attivo per impostazione predefinita: basta creare i pool. La configurazione si fa in tre mosse: **escludere**, **creare il pool**, **descriverlo**.

<a id="es-l43-02"></a>
**Esempio svolto · ES-L43-02** · il pool dell'ufficio

Giovedì, durante la pausa pranzo. Si può fare a officina aperta: spostare il server DHCP non interrompe nessuno, perché i computer accesi hanno già il loro prestito e continuano a usarlo. Fino a oggi R1 passava le richieste DHCP delle VLAN al mini-PC del tecnico, `192.168.10.233`, nella VLAN di gestione (lo capirai in 43.7). Prima mossa: R1 smette di inoltrare, e il tecnico spegne il mini-PC e se lo riprende.

```
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.10
R1-OFFICINA(config-subif)# no ip helper-address 192.168.10.233
R1-OFFICINA(config-subif)# exit
```

(La stessa riga va tolta da `.20`, `.30` e `.50`, e da tutte e quattro le sottointerfacce di `R2-OFFICINA`, dove l'avevi copiata in L42.) Il mini-PC era sulla Fa0/10 di `SW1-UFFICIO`, nella VLAN 99: la porta torna nel parcheggio, come tutte quelle libere (L29).

```
SW1-UFFICIO(config)# interface FastEthernet0/10
SW1-UFFICIO(config-if)# description NON USATA
SW1-UFFICIO(config-if)# switchport access vlan 998
SW1-UFFICIO(config-if)# shutdown
```

Su R1, poi, gli indirizzi da non distribuire mai, in **configurazione globale**:

```
R1-OFFICINA(config)# ip dhcp excluded-address 192.168.10.161 192.168.10.174
R1-OFFICINA(config)# ip dhcp excluded-address 192.168.10.189 192.168.10.190
```

Infine il pool:

```
R1-OFFICINA(config)# ip dhcp pool UFFICIO
R1-OFFICINA(dhcp-config)# network 192.168.10.160 255.255.255.224
R1-OFFICINA(dhcp-config)# default-router 192.168.10.161
R1-OFFICINA(dhcp-config)# dns-server 192.168.10.246
R1-OFFICINA(dhcp-config)# domain-name officinarossi.example
R1-OFFICINA(dhcp-config)# lease 1
R1-OFFICINA(dhcp-config)# end
```

Riga per riga:

- `ip dhcp excluded-address primo [ultimo]`: un indirizzo singolo o un intervallo che il server **non darà mai**. Si scrive **fuori** dal pool, e vale per tutti i pool;
- `ip dhcp pool UFFICIO`: crea il pool e porta nel modo `(dhcp-config)#`. Il nome è libero; usarne uno parlante aiuta;
- `network`: la rete del pool, con la maschera (o con la lunghezza del prefisso: `network 192.168.10.160 /27`). Da qui il server ricava gli indirizzi possibili, `.161`–`.190`, tolti gli esclusi, e la maschera da dare ai client;
- `default-router`: il gateway, il **VIP** di HSRP, non l'indirizzo reale di R1;
- `dns-server`: per ora resta la scatoletta, `192.168.10.246`, che i client usavano già. Il DNS lo sistemerai in L44;
- `domain-name`: il **suffisso DNS** che i client aggiungono ai nomi brevi; in `ipconfig /all` lo trovi come «Suffisso DNS specifico per connessione» (L02, L23);
- `lease 1`: un giorno, che è già il valore predefinito; lo scrivi per chiarezza. La forma completa è `lease giorni [ore [minuti]]` (per esempio `lease 0 8` per otto ore), oppure `lease infinite`.

Come fa R1 a sapere che il pool `UFFICIO` serve la VLAN 10? Dall'**interfaccia** da cui arriva il Discover: la sottointerfaccia `.10` ha l'indirizzo `192.168.10.189/27`, che sta nella rete del pool `UFFICIO`. Per gli altri pool ripeti con i valori di T-L43-03.

**Il ragionamento in breve:** prima togli ciò che non va prestato, poi descrivi la rete, il gateway (virtuale), il DNS, il dominio e la durata. Il pool giusto lo sceglie l'indirizzo dell'interfaccia che riceve la richiesta.

> **Errore tipico.** Creare il pool **prima** delle esclusioni, a rete già in funzione. Nei secondi in mezzo, un client che chiede un indirizzo può ricevere proprio `.161`, il gateway. R1, prima di offrire un indirizzo, prova a mandargli un ping e di solito se ne accorge (lo vedrai in 43.6), ma non contarci: prima le esclusioni, poi il pool.

> **Errore tipico.** Scrivere `default-router 192.168.10.189`, l'indirizzo reale di R1. Funziona tutto, finché R1 è vivo; quando si guasta, i PC hanno un gateway morto e HSRP non serve a niente. Il gateway da distribuire è il **VIP**.

> **Errore tipico.** Copiare la riga `network` da un pool all'altro dimenticando di cambiare la **maschera**. Le reti dell'officina non sono tutte uguali (/27, /28, /25, /26): la maschera del pool è quella che i client ricevono, e se è sbagliata i client sbagliano la decisione «locale o remoto» (L13).

> **Nel mondo reale · e se si guasta R1?** Con HSRP, se R1 si ferma, R2 porta il traffico fra le VLAN, ma il server DHCP è solo su R1 e si ferma con lui. I client già in rete tengono l'indirizzo **finché dura il lease**: chi lo ha rinnovato a metà, come vuole la regola, ha davanti almeno mezza giornata. Un portatile **nuovo**, invece, non riceve niente, e se il guasto dura più di un giorno restano senza indirizzo anche gli altri. È un passo indietro rispetto a L42, dove il mini-PC rispondeva anche con R1 spento, e va detto a Marta: in cambio il servizio non dipende più da una macchina in prestito. Su Internet, DNS e carrozzeria non cambia niente: con R1 spento erano fermi e restano fermi. Nelle reti più grandi si mettono due server che si dividono gli indirizzi di ogni rete (per esempio metà ciascuno), o un server centrale ridondato. All'officina per ora basta così.

<a id="q-l43-03"></a>
**Ferma e prova · Q-L43-03** · *trova l'errore*

Un collega ha scritto il pool del magazzino così:

```
R1-OFFICINA(config)# ip dhcp pool MAGAZZINO
R1-OFFICINA(dhcp-config)# network 192.168.10.192 255.255.255.224
R1-OFFICINA(dhcp-config)# default-router 192.168.10.193
R1-OFFICINA(dhcp-config)# dns-server 192.168.10.246
```

I primi tablet funzionano e nessuno si accorge di niente. Trova l'errore, e di' quali indirizzi sbagliati potrebbe prestare R1 quando i tablet aumentano. (Gli indirizzi esclusi sono quelli di T-L43-03.)

<details>
<summary>Riscontro</summary>

La maschera del pool è **`255.255.255.224`** (/27), mentre la VLAN 20 è un **/28** (`255.255.255.240`). Per il pool la rete va da `.192` a `.223`: finiti i nove indirizzi buoni, R1 potrebbe prestare `.207`, che nella VLAN 20 è il **broadcast**, o gli indirizzi da `.208` in su, che sono della VLAN **30** e nel magazzino non funzionano. Intanto tutti i tablet ricevono la maschera sbagliata e credono **locali** gli indirizzi dell'officina: li cercano con ARP invece di passare dal gateway (L13, L20). Gestionale (`.170`) e Internet sono fuori anche dal /27, e per questo l'errore resta nascosto. Correzione: `network 192.168.10.192 255.255.255.240`, poi un rinnovo sui tablet.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, recita i quattro messaggi di DORA con il broadcast o l'unicast di ciascuno, e scrivi a memoria le righe del pool `UFFICIO`.

---

<a id="l43_6"></a>
## 43.6 Giovedì pomeriggio: verificare

Alle 15:05 il corriere consegna i portatili e Marta, impaziente, li accende subito, mentre tu sei in magazzino. Funzionano. Ma nel log di R1 trovi due righe:

```
%DHCPD-4-PING_CONFLICT: DHCP address conflict:  server pinged 192.168.10.175.
%DHCPD-4-PING_CONFLICT: DHCP address conflict:  server pinged 192.168.10.176.
```

Prima di offrire un indirizzo, il server Cisco manda un **ping** a quell'indirizzo (per impostazione predefinita due Echo Request, con un'attesa breve). Se qualcuno risponde, l'indirizzo è occupato: il server lo segna come **conflitto**, lo toglie dalla distribuzione e prova il successivo. Chi ha risposto? Il PC di Marta e l'altro PC dell'ufficio, che hanno ancora `.175` e `.176` ricevuti stamattina dal mini-PC, con un lease valido fino a stasera. R1 non poteva saperlo: l'elenco dei prestiti stava sul mini-PC, e per lui quegli indirizzi erano liberi. (Un PC con un firewall che blocca i ping non avrebbe risposto, e R1 avrebbe offerto `.175`. C'è un secondo controllo: il portatile, prima di usare un indirizzo, lo cerca con ARP; se qualcuno risponde manda un **Decline**, e il server registra il conflitto a quel punto.)

```
R1-OFFICINA# show ip dhcp conflict
IP address        Detection method   Detection time          VRF
192.168.10.175    Ping               Apr 15 2027 03:05 PM
192.168.10.176    Ping               Apr 15 2027 03:05 PM
```

Niente di grave: il ping ha fatto il suo lavoro. Per mettere ordine, sui due PC vecchi dai `ipconfig /release`: lasciano i loro indirizzi. Ora `.175` e `.176` sono liberi davvero, e puoi svuotare l'elenco dei conflitti:

```
R1-OFFICINA# clear ip dhcp conflict *
```

Poi, sul PC di Marta e subito dopo sull'altro, `ipconfig /renew`: R1 presta loro `.175` e `.176`, gli stessi di prima, ma stavolta li ha nel suo elenco. Per tablet e telefoni non serve correre: hanno anche loro un prestito del mini-PC, e quando scade, entro stasera, chiedono da capo a R1. Se intanto R1 trova occupato un loro indirizzo, lo salta come ha fatto con `.175`. Ecco l'elenco dell'ufficio:

```
R1-OFFICINA# show ip dhcp binding
Bindings from all pools not associated with VRF:
IP address      Client-ID/          Lease expiration        Type       State      Interface
                Hardware address/
                User name
192.168.10.175  0100.1a2b.3c4d.5e   Apr 16 2027 03:31 PM    Automatic  Active     GigabitEthernet0/0/1.10
192.168.10.176  01f4.8e38.2c66.d1   Apr 16 2027 03:33 PM    Automatic  Active     GigabitEthernet0/0/1.10
192.168.10.177  0158.6c2e.91a0.3b   Apr 16 2027 03:05 PM    Automatic  Active     GigabitEthernet0/0/1.10
192.168.10.178  0158.6c2e.91a0.7f   Apr 16 2027 03:06 PM    Automatic  Active     GigabitEthernet0/0/1.10
192.168.10.179  0158.6c2e.91b2.14   Apr 16 2027 03:06 PM    Automatic  Active     GigabitEthernet0/0/1.10
…
```

Come si legge:

- **IP address:** l'indirizzo prestato;
- **Client-ID:** per un client Ethernet è `01` (il tipo, «Ethernet») seguito dal **MAC**. `0100.1a2b.3c4d.5e` è `01` + `00:1a:2b:3c:4d:5e`: il PC di Marta, con `.175`;
- **Lease expiration:** quando scade, se il client non rinnova (un giorno dopo il prestito);
- **Type:** *Automatic* per i prestiti normali, *Manual* per le prenotazioni (fra poco);
- **Interface:** la sottointerfaccia da cui è arrivata la richiesta, cioè la VLAN.

E dal lato del portatile, `ipconfig /all` (abbreviato) conferma tutto:

```
   Suffisso DNS specifico per connessione: officinarossi.example
   DHCP abilitato. . . . . . . . . . . . : Sì
   Indirizzo IPv4. . . . . . . . . . . . : 192.168.10.177(Preferenziale)
   Subnet mask . . . . . . . . . . . . . : 255.255.255.224
   Lease ottenuto. . . . . . . . . . . . : giovedì 15 aprile 2027 15:05:14
   Scadenza lease. . . . . . . . . . . . : venerdì 16 aprile 2027 15:05:14
   Gateway predefinito . . . . . . . . . : 192.168.10.161
   Server DHCP . . . . . . . . . . . . . : 192.168.10.189
   Server DNS . . . . . . . . . . . . . . : 192.168.10.246
```

Nota che **Server DHCP** e **Gateway predefinito** sono diversi: il server è R1 con il suo indirizzo reale nella VLAN, il gateway è il VIP.

Altri due comandi utili: `show ip dhcp pool` (quanti indirizzi ha ogni pool, quanti sono prestati, quanti esclusi) e `show ip dhcp server statistics` (quanti messaggi di ogni tipo ha ricevuto e mandato il server).

> **Sotto il cofano · le prenotazioni.** In L23 hai visto che un dispositivo che deve avere sempre lo stesso indirizzo può riceverlo dal DHCP con una **prenotazione**. Su IOS si fa con un pool dedicato a un solo client: al posto di `network` si scrivono `host` con l'indirizzo e la maschera, e `client-identifier` con `01` seguito dal MAC (per il PC di Marta, `0100.1a2b.3c4d.5e`), più gateway e DNS. Nell'elenco dei prestiti comparirà con il tipo *Manual*. All'officina la stampante e gli altri apparati restano con l'indirizzo scritto a mano, fuori dagli intervalli dei pool: è una scelta altrettanto valida.

<a id="cg-l43-01"></a>
**Caso guidato · CG-L43-01** · un portatile in magazzino

Giorgio collega in magazzino uno dei portatili nuovi, quello con MAC `58:6c:2e:91:a0:3b`, dopo aver restituito l'indirizzo dell'ufficio. In `show ip dhcp binding` trovi:

```
192.168.10.198  0158.6c2e.91a0.3b   Apr 17 2027 10:12 AM    Automatic  Active     GigabitEthernet0/0/1.20
```

Completa.

1. Il portatile è nella VLAN **____**, lo capisci dalla colonna **____**.
2. L'indirizzo viene dal pool **____**, che comincia da `.195`: `.193` è **____** e `.194` è **____**. Da `.195` a `.197` sono già in prestito ad altri dispositivi, perciò il primo libero è `.198`.
3. Come gateway ha ricevuto **____**.
4. Il prestito scade il **____**, quindi è stato dato il **____** alle 10:12 circa.
5. Se Giorgio non lo spegne, il portatile prova a rinnovarlo in unicast intorno alle **____** dello stesso giorno.

<details>
<summary>Riscontro</summary>

1. VLAN **20**: colonna **Interface**, sottointerfaccia `.20`.
2. Pool **MAGAZZINO**; `.193` è il **gateway virtuale**, `.194` è **escluso** dal piano (T-L43-03).
3. **`192.168.10.193`**.
4. Scade il **17 aprile** alle 10:12, quindi dato il **16 aprile** alle 10:12 (lease di un giorno).
5. Alle **22:12** circa (T1, metà del lease).

</details>

---

<a id="l43_7"></a>
## 43.7 Il relay: quando il server sta in un'altra rete

Il Discover è un broadcast, e i broadcast **non attraversano i router** (L14, L20). Se il server DHCP sta nella stessa VLAN dei client, o è il router stesso come all'officina, nessun problema. Ma in molte reti c'è **un solo** server DHCP, magari in una VLAN dei server, che serve tutte le altre. Come gli arrivano i Discover?

Ci pensa il router con la funzione di **relay** (*DHCP relay agent*, agente di inoltro). Sull'interfaccia rivolta ai client si scrive:

```
Router(config-if)# ip helper-address 10.50.99.10
```

Da quel momento, quando l'interfaccia riceve un broadcast DHCP, il router:

1. lo trasforma in un messaggio **unicast** verso il server `10.50.99.10`, con un **proprio** indirizzo come origine (di solito quello di quell'interfaccia);
2. scrive quell'indirizzo anche in un campo del messaggio, il **giaddr** (*gateway IP address*, l'indirizzo del relay). È il giaddr che dice al server **da quale rete** arriva la richiesta, e quindi da quale pool (o *scope*, come lo chiamano i server Windows) scegliere l'indirizzo;
3. riceve la risposta del server, che torna in unicast al giaddr, e la consegna al client nella sua rete.

I messaggi sono sempre i quattro di DORA, nello stesso ordine; ciascuno fa solo una tappa in più:

<a id="t-l43-04"></a>
**Tabella 43.4 · T-L43-04** · DORA attraverso il relay

| Messaggio | Nella rete del client | Fra relay e server |
| --- | --- | --- |
| 1. Discover | client → tutti, broadcast | relay → server, unicast, con il giaddr |
| 2. Offer | relay → client | server → giaddr, unicast |
| 3. Request | client → tutti, broadcast | relay → server, unicast, con il giaddr |
| 4. Ack | relay → client | server → giaddr, unicast |

Fra relay e server la porta di destinazione è la **67** in tutte e due le direzioni, perché anche il relay ascolta sulla porta del server. Il client, invece, riceve sempre sulla 68. Dopo l'Ack il client ha un indirizzo e un gateway: il rinnovo a metà lease (T1) va in unicast **direttamente** al server, come un pacchetto qualunque, senza il lavoro del relay.

Ecco la risposta a **P-L43-02**: è la **C**. Senza configurazione, il router **scarta** il broadcast come qualunque altro (**A** è sbagliata: non basta che sia DHCP). Il router risponde al posto del server (**B**) solo se è **lui** il server, con un pool per quella rete, come R1 all'officina. E lo switch (**D**) non c'entra: inonda il broadcast solo nella VLAN, e il server sta in un'altra.

<a id="f-l43-02"></a>
**Figura 43.2**

![Il portatile manda un Discover in broadcast. Il router, configurato con ip helper-address, lo inoltra in unicast al server DHCP in un'altra rete, scrivendo nel campo giaddr l'indirizzo della propria interfaccia. Il server sceglie il pool in base al giaddr e risponde al router, che consegna la risposta al portatile.](../figure/L43/F-L43-02.svg)

Il relay: il router riceve il Discover in broadcast e lo inoltra in unicast al server, scrivendo nel giaddr l'indirizzo dell'interfaccia dei client.

> **Sotto il cofano · il ripiego del tecnico.** Dal sabato della migrazione (L37) all'officina è successo proprio questo: il server DHCP era il mini-PC `192.168.10.233`, nella VLAN 99, e il tecnico aveva scritto `ip helper-address 192.168.10.233` sulle sottointerfacce delle VLAN con dei client; da L42 la riga era anche su R2. Ogni router scrive nel giaddr il suo indirizzo **reale**, non il VIP: il server riceve due copie dello stesso Discover, una da R1 e una da R2, e il client accetta una sola Offer. Per questo, in ES-L43-02, la prima mossa era toglierlo. Il relay era configurato bene: il punto debole era il server, una macchina in prestito di cui nessuno si occupava. Un server centrale **curato** è invece una scelta normale. Nota che `ip helper-address` inoltra in unicast anche altri broadcast UDP oltre a DHCP (per esempio TFTP e DNS): di solito non dà fastidio, ma è bene saperlo.

<a id="es-l43-03"></a>
**Esempio svolto · ES-L43-03** · il relay dimenticato

L'**Agriturismo Le Querce** (un caso inventato) ha un router con una sottointerfaccia per VLAN e un server Windows con il DHCP per tutte le VLAN, `10.50.99.10`, nella VLAN 99 dei server. Venerdì il tecnico dell'agriturismo aggiunge la VLAN 30 per la nuova sala congressi: crea la VLAN sugli switch, la sottointerfaccia `.30` con `10.50.30.1/24` e, sul server, il pool per `10.50.30.0/24`. Lunedì i portatili dei congressisti mostrano `169.254.x.x`.

1. **Il sintomo.** `169.254` vuol dire «ho chiesto e nessuno ha risposto» (L14). Il problema è fra il portatile e il server.
2. **Il confronto.** Una VLAN che funziona contro quella che non funziona:

```
RT-QUERCE# show ip interface GigabitEthernet0/0/1.10 | include Helper
  Helper address is 10.50.99.10
RT-QUERCE# show ip interface GigabitEthernet0/0/1.30 | include Helper
  Helper address is not set
```

3. **La diagnosi.** Sulla sottointerfaccia nuova manca il relay: i Discover arrivano al router e finiscono lì.
4. **La correzione.**

```
RT-QUERCE(config)# interface GigabitEthernet0/0/1.30
RT-QUERCE(config-subif)# ip helper-address 10.50.99.10
```

5. **La prova.** Su un portatile, `ipconfig /renew`: riceve `10.50.30.x`. Sul server, il pool della VLAN 30 mostra il primo prestito.

**Il ragionamento in breve:** `169.254` in una sola VLAN, con il server in un'altra rete, fa pensare subito al relay. Si confronta la configurazione della VLAN nuova con una che funziona. Il pool sul server da solo non basta: qualcuno deve portargli le richieste.

<a id="q-l43-04"></a>
**Ferma e prova · Q-L43-04** · *scelta singola*

Come fa il server dell'agriturismo a sapere che deve dare un indirizzo della rete `10.50.30.0/24` e non della `10.50.10.0/24`?

- **A.** Dal campo giaddr, che il router ha riempito con `10.50.30.1`.
- **B.** Dal MAC del portatile.
- **C.** Dalla VLAN scritta nel tag 802.1Q del messaggio.
- **D.** Lo sceglie a caso fra tutti i pool che hanno ancora indirizzi liberi.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: il giaddr è l'indirizzo dell'interfaccia del relay rivolta ai client, e appartiene alla rete giusta.
- **B.** Il MAC identifica il client, non la sua rete: lo stesso portatile può spostarsi da una VLAN all'altra.
- **C.** Il tag 802.1Q esiste solo sul trunk fra switch e router; il messaggio inoltrato al server è un pacchetto IP unicast, senza tag della VLAN di partenza.
- **D.** Darebbe indirizzi di reti sbagliate: il portatile non potrebbe comunicare.

</details>

---

<a id="l43_8"></a>
## 43.8 Il router come client DHCP

Anche un'interfaccia di un router può **ricevere** il suo indirizzo da un server DHCP. Succede soprattutto sul lato verso il provider, quando il provider assegna l'indirizzo in modo dinamico, oppure in laboratorio. All'officina non serve: da L45 R1 avrà un indirizzo pubblico fisso. Ma provalo, per esempio con un router di prova collegato al modem di casa:

```
R-PROVA(config)# interface GigabitEthernet0/0/0
R-PROVA(config-if)# ip address dhcp
R-PROVA(config-if)# no shutdown
```

Dopo qualche secondo, il log:

```
%DHCP-6-ADDRESS_ASSIGN: Interface GigabitEthernet0/0/0 assigned DHCP address 192.168.1.57, mask 255.255.255.0, hostname R-PROVA
```

E la verifica:

```
R-PROVA# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.168.1.57    YES DHCP   up                    up
…
R-PROVA# show ip route static
…
S*    0.0.0.0/0 [254/0] via 192.168.1.1
```

Due cose da notare. La colonna **Method** dice `DHCP`, invece di `manual`. E il router ha usato il gateway ricevuto (opzione 3) per installare una **route di default** con distanza amministrativa **254**: altissima, così qualunque route configurata a mano (L37) ha la precedenza. `show dhcp lease` mostra i dettagli del prestito.

<a id="q-l43-05"></a>
**Ferma e prova · Q-L43-05** · *scelta singola*

Dopo `ip address dhcp`, nella tabella di routing di R-PROVA compare `S* 0.0.0.0/0 [254/0] via 192.168.1.1`. Da dove arriva questa route?

- **A.** L'ha scritta a mano il tecnico con `ip route`.
- **B.** Da OSPF.
- **C.** Dal gateway comunicato dal server DHCP.
- **D.** È la route della rete collegata.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Una route scritta a mano avrebbe distanza 1, salvo indicazione diversa.
- **B.** Una route di OSPF sarebbe marcata `O` (o `O*E2` per la default), con distanza 110.
- **C.** Corretta: IOS la installa con distanza amministrativa 254.
- **D.** La rete collegata è `192.168.1.0/24`, marcata `C`, non `0.0.0.0/0`.

</details>

---

<a id="l43_9"></a>
## 43.9 Laboratorio: server e relay in Packet Tracer

<a id="a-l43-01"></a>
**Attività · A-L43-01** · R1 distribuisce gli indirizzi

Una versione ridotta dell'officina, senza VLAN e senza HSRP: due reti su due porte di un router. File proposto: `L43_dhcp.pkt`.

1. **Gli apparati.** Un router **ISR4331** (`R1-OFFICINA`), due switch **2960** (`SW-UFFICIO`, `SW-MAGAZZINO`), tre PC: `PC1` e `PC2` sullo switch dell'ufficio, `PC3` su quello del magazzino.
2. **Le interfacce di R1.** G0/0/1 verso `SW-UFFICIO`: `192.168.10.161 255.255.255.224`. G0/0/2 verso `SW-MAGAZZINO`: `192.168.10.193 255.255.255.240`. `no shutdown` su entrambe. La G0/0/2 vuole il modulo **GLC-T**, da montare a router spento ([A-L35-02](L35_primo_router.md#a-l35-02)). (Qui, senza HSRP, il gateway è l'indirizzo dell'interfaccia.)
3. **Le esclusioni.** `ip dhcp excluded-address 192.168.10.161 192.168.10.174`, `ip dhcp excluded-address 192.168.10.189 192.168.10.190`, `ip dhcp excluded-address 192.168.10.193 192.168.10.194`, `ip dhcp excluded-address 192.168.10.201`, `ip dhcp excluded-address 192.168.10.205 192.168.10.206`.
4. **I pool.** `UFFICIO`: `network 192.168.10.160 255.255.255.224`, `default-router 192.168.10.161`, `dns-server 192.168.10.246`. `MAGAZZINO`: `network 192.168.10.192 255.255.255.240`, `default-router 192.168.10.193`, `dns-server 192.168.10.246`. In Packet Tracer `domain-name` e `lease` nel pool possono mancare nelle versioni prima della 9.2: qui bastano queste tre righe. (Facoltativo, dalla 9.2: aggiungi `domain-name officinarossi.example` e `lease 1`, poi cerca la durata in `show ip dhcp binding`.)
5. **I client.** Aspetta che i collegamenti siano verdi, altrimenti la richiesta va a vuoto. Su ogni PC, *Desktop → IP Configuration* → **DHCP**. Dopo un momento compare «DHCP request successful» e i campi si riempiono.
6. **La verifica.** Su R1: `show ip dhcp binding` e `show ip dhcp pool`. Su un PC: `ipconfig /all` nel *Command Prompt*.
7. **DORA al rallentatore.** Passa in **Simulation**, filtro su **DHCP**. Su `PC3` ripassa da *Static* a *DHCP* e avanza un passo alla volta: conta i messaggi e guarda, cliccando su ciascuno, gli indirizzi IP e le porte UDP.

<details>
<summary>Che cosa aspettarsi</summary>

- `PC1` e `PC2` ricevono `.175` e `.176` (il primo indirizzo non escluso), maschera `255.255.255.224`, gateway `.161`. `PC3` riceve `.195`, gateway `.193`.
- `show ip dhcp binding` elenca i tre prestiti; in Packet Tracer la colonna può mostrare direttamente il **MAC** del PC, senza il prefisso `01`, e alcune colonne di IOS XE (*State*, *Interface*) possono mancare.
- In simulazione vedi quattro messaggi: Discover e Request da `0.0.0.0` a `255.255.255.255`, Offer e Ack dal router. Packet Tracer potrebbe mostrare Offer e Ack in broadcast: è il caso del *broadcast flag* di 43.3. Porte: 68 per il client, 67 per il server.
- Il DNS `192.168.10.246` qui non esiste: ti serve solo per vedere che il parametro arriva. Il suffisso DNS invece resta vuoto, perché nel pool non hai scritto `domain-name`: con quella riga, su un router vero, lo vedresti in `ipconfig /all`.

</details>

<a id="a-l43-02"></a>
**Attività · A-L43-02** · variante senza istruzioni: il server centrale

Riprendi il file di A-L43-01. Ora gli indirizzi li deve dare un **Server-PT** collegato a una terza porta di R1 (G0/0/0), in una rete `172.16.99.0/24`, con indirizzo `172.16.99.10` e gateway `172.16.99.1`. R1 non deve più avere pool. Fai in modo che tutti e tre i PC ricevano di nuovo un indirizzo della **propria** rete. Indizio: il servizio DHCP del Server-PT sta nella scheda *Services* e accetta più pool.

<details>
<summary>Che cosa aspettarsi</summary>

Servono quattro cose: (1) G0/0/0 di R1 con `172.16.99.1/24`; (2) sul server, servizio DHCP su *On* e due pool con gli stessi primi indirizzi di prima: rete `192.168.10.160`, maschera `255.255.255.224`, gateway `.161`, primo indirizzo `.175`; rete `192.168.10.192`, maschera `255.255.255.240`, gateway `.193`, primo indirizzo `.195`; (3) i pool di R1 tolti (`no ip dhcp pool UFFICIO`, `no ip dhcp pool MAGAZZINO`); (4) **`ip helper-address 172.16.99.10`** su G0/0/1 **e** su G0/0/2. Se dimentichi il relay su una delle due porte, i PC di quella rete restano senza indirizzo (Packet Tracer segnala che la richiesta è fallita; il PC può mostrare un indirizzo `169.254`): è il relay dimenticato di ES-L43-03. Se il server dà a un PC dell'ufficio un indirizzo del magazzino, controlla i pool del server. Con un relay la scelta si basa sul giaddr, quindi la rete del pool dev'essere quella del PC e il gateway scritto in ogni pool dev'essere proprio l'indirizzo dell'interfaccia di R1 che fa da relay per quella rete. Il pool già presente, `serverPool`, riguarda la rete del server (`172.16.99.0/24`): lascialo com'è e creane due nuovi.

</details>

<a id="ct-l43-01"></a>
**Caso tuo · CT-L43-01** · il DHCP della carrozzeria

`R-CARROZZERIA` deve distribuire gli indirizzi nella sua LAN, `192.168.10.128/27`, gateway `192.168.10.129` (la sua G0/0/1). Luca, il capo della carrozzeria, vuole lasciare liberi per gli indirizzi fissi i primi dieci host dopo il gateway (il suo PC dell'accettazione, `.130`, la cabina di verniciatura e ciò che verrà). Per il DNS, per ora, la scatoletta `192.168.10.246`; dominio `officinarossi.example`; lease di 8 ore, perché in carrozzeria passano molti portatili di periti e clienti.

Scrivi la configurazione completa, nell'ordine giusto, e di' quanti indirizzi potrà prestare il pool.

<details>
<summary>Soluzione</summary>

```
R-CARROZZERIA(config)# ip dhcp excluded-address 192.168.10.129 192.168.10.139
R-CARROZZERIA(config)# ip dhcp pool CARROZZERIA
R-CARROZZERIA(dhcp-config)# network 192.168.10.128 255.255.255.224
R-CARROZZERIA(dhcp-config)# default-router 192.168.10.129
R-CARROZZERIA(dhcp-config)# dns-server 192.168.10.246
R-CARROZZERIA(dhcp-config)# domain-name officinarossi.example
R-CARROZZERIA(dhcp-config)# lease 0 8
```

Gli host della rete vanno da `.129` a `.158` (30 indirizzi). Esclusi `.129` (gateway) e i dieci successivi, `.130`–`.139`: 11 in tutto. Il pool presta **`.140`–`.158`, cioè 19 indirizzi**. Una buona risposta mette le esclusioni **prima** del pool, usa `lease 0 8` (zero giorni, otto ore) e scrive `ip dhcp excluded-address` in configurazione globale, non fra le righe del pool. Il DNS della scatoletta è raggiungibile dalla carrozzeria attraverso R1, come ogni altra destinazione dell'officina.

</details>

---

<a id="l43_10"></a>
## 43.10 Spiegalo con parole tue

<a id="e-l43-01"></a>
**Spiegalo con parole tue · E-L43-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, come ha fatto un portatile appena tolto dalla scatola a ricevere tutto ciò che gli serve, e perché giovedì pomeriggio R1 ha segnalato due conflitti. Usa le parole prestito, tutti e conferma.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che il portatile chiede a **tutti**, perché non conosce nessuno, e che risponde solo il router;
- spiega l'offerta e la **conferma**, e che l'indirizzo è un **prestito** a tempo che si rinnova;
- collega i conflitti agli indirizzi ancora in uso dai PC vecchi, scoperti dal router con una prova prima di offrirli.

**Esempio:** «Il portatile nuovo, appena acceso, non sa niente: grida a tutta la rete "c'è qualcuno che mi dà un indirizzo?". Il router risponde con una proposta: indirizzo, a chi rivolgersi per uscire, a chi chiedere i nomi. Il portatile dice "la prendo", il router conferma. È un prestito di un giorno, che il portatile rinnova da solo finché resta in rete. Giovedì, prima di prestare i primi due indirizzi, il router ha controllato se fossero liberi: ha risposto qualcuno, cioè il tuo PC e quello accanto, che avevano ancora gli indirizzi dati al mattino dal vecchio mini-PC. Li ha saltati, e poi abbiamo sistemato.»

</details>

---

<a id="l43_r2"></a>
## Riepilogo

- **DHCP** distribuisce indirizzo, maschera, gateway (opzione 3), DNS (6), dominio (15) e durata (51), in **prestito** (*lease*). UDP: server **67**, client **68**.
- **DORA:** **Discover** (broadcast, da `0.0.0.0` a `255.255.255.255`), **Offer** (di norma unicast al MAC del client), **Request** (broadcast, annuncia la scelta), **Ack** (di norma unicast). Il *broadcast flag* può far arrivare Offer e Ack in broadcast.
- **Lease:** rinnovo in unicast al **50%** (T1), in broadcast all'**87,5%** (T2); alla scadenza si riparte da capo. Altri messaggi: Release, Decline, NAK, Inform. Predefinito su IOS: **1 giorno**.
- **Server IOS:** `ip dhcp excluded-address` (globale, prima del pool); `ip dhcp pool NOME` → `network`, `default-router` (il **VIP** se c'è un FHRP), `dns-server`, `domain-name`, `lease giorni [ore [minuti]]`. Il pool si sceglie dall'indirizzo dell'interfaccia che riceve.
- **Verifica:** `show ip dhcp binding` (Client-ID = `01` + MAC), `show ip dhcp pool`, `show ip dhcp conflict`, `clear ip dhcp conflict *`. Il server fa un **ping** prima di offrire e segna i **conflitti**.
- **Relay:** `ip helper-address IP-del-server` sull'interfaccia dei client: il broadcast diventa unicast, con il **giaddr** che indica la rete. I messaggi restano quattro, nello stesso ordine. `169.254` in una sola VLAN con server remoto → controlla il relay.
- **Client:** `ip address dhcp`; in `show ip interface brief` Method `DHCP`; route di default ricevuta con distanza **254**.

---

<a id="l43_v"></a>
## 43.11 Verifica della lezione

Dodici domande; le ultime quattro ripassano L14, L42, L22 e L23. Annota la sicurezza, poi controlla nel paragrafo 43.12.

<a id="v-l43-01"></a>
### V-L43-01 · riordino

Metti in ordine i messaggi con cui un client ottiene il primo indirizzo.

- **A.** Request
- **B.** Offer
- **C.** Ack
- **D.** Discover

<a id="v-l43-02"></a>
### V-L43-02 · scelta singola

Qual è la porta UDP di destinazione di un Discover, e quale quella di destinazione dell'Offer?

- **A.** 68 e 67
- **B.** 67 e 68
- **C.** 53 e 67
- **D.** 67 e 67

<a id="v-l43-03"></a>
### V-L43-03 · lettura di un output

Vicino ai ponti il tecnico collega un portatile con il cavo. Su R1 leggi:

```
IP address      Client-ID/          Lease expiration        Type       State      Interface
192.168.10.212  01c8.d9d2.4e10.77   Apr 20 2027 07:58 AM    Automatic  Active     GigabitEthernet0/0/1.30
```

Qual è il MAC del dispositivo, in che VLAN si trova e da quale pool viene l'indirizzo? Che gateway ha ricevuto?

<a id="v-l43-04"></a>
### V-L43-04 · trova l'errore

Un collega configura il pool del magazzino così:

```
ip dhcp excluded-address 192.168.10.193 192.168.10.194
ip dhcp excluded-address 192.168.10.201
ip dhcp excluded-address 192.168.10.205 192.168.10.206
ip dhcp pool MAGAZZINO
 network 192.168.10.192 255.255.255.240
 default-router 192.168.10.205
 dns-server 192.168.10.246
```

Tutto funziona. Poi, durante una prova, R1 viene spento e i tablet non raggiungono più il gestionale, anche se R2 è diventato attivo. Trova l'errore.

<a id="v-l43-05"></a>
### V-L43-05 · scenario

In un'azienda il server DHCP è `10.1.99.20`. Il router ha `ip helper-address 10.1.99.20` sulle sottointerfacce delle VLAN 10 e 20. Si aggiunge la VLAN 40 con la sua sottointerfaccia e un pool sul server. I client della VLAN 40 ricevono `169.254.x.x`; quelli delle VLAN 10 e 20 funzionano. Qual è la causa più probabile e la correzione?

<a id="v-l43-06"></a>
### V-L43-06 · vero o falso, con motivazione

«Gli indirizzi esclusi con `ip dhcp excluded-address` valgono solo per il pool che hai creato subito dopo.»

<a id="v-l43-07"></a>
### V-L43-07 · calcolo

Il pool della carrozzeria ha `lease 0 8`. Un portatile riceve l'indirizzo alle 9:00. A che ora prova il rinnovo in unicast e a che ora, se il server non risponde, in broadcast?

<a id="v-l43-08"></a>
### V-L43-08 · scelta multipla (più risposte giuste)

Quali messaggi manda il client **in broadcast** quando entra in una rete per la prima volta? Seleziona tutte le risposte corrette.

- **A.** Discover
- **B.** Offer
- **C.** Request
- **D.** Ack
- **E.** Il rinnovo a metà del lease

<a id="v-l43-09"></a>
### V-L43-09 · ripasso L14 · scelta singola

Un PC mostra `169.254.80.12`. Che cosa ti dice?

- **A.** Ha ricevuto un indirizzo pubblico dal provider.
- **B.** È un indirizzo scritto a mano.
- **C.** Il server DHCP ha esaurito gli indirizzi e gliene ha dato uno di riserva.
- **D.** Ha chiesto un indirizzo con DHCP e nessun server ha risposto.

<a id="v-l43-10"></a>
### V-L43-10 · ripasso L42 · scelta singola

Un PC della VLAN 10 fa ARP per il suo gateway `192.168.10.161`. Chi risponde, e con quale MAC?

- **A.** R1, con il MAC reale della sua interfaccia G0/0/1.
- **B.** Il router attivo del gruppo HSRP 10, con il MAC virtuale `0000.0c9f.f00a`.
- **C.** R1 e R2 insieme, ciascuno con il suo MAC.
- **D.** Il server DHCP, con il MAC che ha scritto nel lease.

<a id="v-l43-11"></a>
### V-L43-11 · ripasso L22 · scelta singola

Perché DHCP usa UDP e non TCP?

- **A.** Perché un client senza indirizzo non può aprire una connessione TCP.
- **B.** Perché TCP non ha le porte.
- **C.** Perché UDP è affidabile e garantisce da solo la consegna dei messaggi.
- **D.** Perché TCP non funziona all'interno di una LAN.

<a id="v-l43-12"></a>
### V-L43-12 · ripasso L23 · scenario

In `ipconfig /all` di un portatile dell'ufficio leggi «Gateway predefinito: 192.168.10.161» e «Server DHCP: 192.168.10.189». Un collega dice che è un errore: «il server DHCP dovrebbe essere il gateway». Ha ragione?

---

<a id="l43_s"></a>
## 43.12 Soluzioni ragionate

<a id="s-v-l43-01"></a>
### Soluzione V-L43-01

**Ordine corretto: D, B, A, C.** Discover, Offer, Request, Ack. Rileggi [43.3](#l43_3).

<a id="s-v-l43-02"></a>
### Soluzione V-L43-02

**Risposta corretta: B.**

- **A.** Sono invertite: 67 è la porta del server, 68 quella del client.
- **B.** Corretta: il Discover va al server (67), l'Offer al client (68).
- **C.** 53 è il DNS.
- **D.** 67→67 è il caso del messaggio inoltrato da un relay al server, non dell'Offer al client.

Rileggi [43.3](#l43_3).

<a id="s-v-l43-03"></a>
### Soluzione V-L43-03

Client-ID `01c8.d9d2.4e10.77` = `01` + MAC **`c8:d9:d2:4e:10:77`**. Interfaccia `.30`: **VLAN 30**, pool **OFFICINA**. Gateway ricevuto: il VIP **`192.168.10.209`**. Rileggi [43.6](#l43_6).

<a id="s-v-l43-04"></a>
### Soluzione V-L43-04

`default-router 192.168.10.205` è l'indirizzo **reale** di R1 nella VLAN 20, non il VIP. Finché R1 funziona va tutto bene; quando si spegne, i tablet mandano il traffico a un indirizzo che non risponde più, e R2, pur attivo, serve `.193`. Correzione: `default-router 192.168.10.193`, poi i client lo riceveranno al rinnovo (o subito, con un rinnovo forzato). Rileggi [43.5](#l43_5).

<a id="s-v-l43-05"></a>
### Soluzione V-L43-05

Manca **`ip helper-address 10.1.99.20`** sulla sottointerfaccia della VLAN 40: i Discover arrivano al router e vengono scartati. Il pool sul server non basta. Si verifica con `show ip interface … | include Helper` e si corregge aggiungendo la riga. Rileggi [43.7](#l43_7).

<a id="s-v-l43-06"></a>
### Soluzione V-L43-06

**Falso.** È un comando di **configurazione globale**, non legato a un pool: esclude quegli indirizzi da **qualunque** pool che li contenga. Si scrive nel modo `(config)#`, di solito prima di creare i pool; l'ordine in cui lo scrivi non lo lega a un pool particolare. Rileggi [43.5](#l43_5).

<a id="s-v-l43-07"></a>
### Soluzione V-L43-07

Lease di 8 ore. T1 = 50% = 4 ore → **13:00**. T2 = 87,5% = 7 ore → **16:00**. Rileggi [43.4](#l43_4).

<a id="s-v-l43-08"></a>
### Soluzione V-L43-08

**Risposte corrette: A, C.**

- **A.** Corretta.
- **B.** L'Offer lo manda il **server**, non il client.
- **C.** Corretta: il Request iniziale è in broadcast.
- **D.** Anche l'Ack lo manda il server.
- **E.** Il rinnovo a T1 è **unicast**, diretto al server che ha prestato l'indirizzo. In broadcast si va solo a T2.

Rileggi [43.3](#l43_3) e [43.4](#l43_4).

<a id="s-v-l43-09"></a>
### Soluzione V-L43-09

**Risposta corretta: D.**

- **A.** `169.254.0.0/16` è un blocco riservato, non pubblico.
- **B.** Nessuno scrive a mano un `169.254`, salvo casi molto particolari.
- **C.** Un server senza indirizzi liberi non ne inventa: semplicemente non offre niente, e il client finisce comunque in `169.254`. La causa è «nessuna offerta», non un indirizzo «di riserva».
- **D.** Corretta: il client si è dato un indirizzo link-local da solo.

Rileggi [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

<a id="s-v-l43-10"></a>
### Soluzione V-L43-10

**Risposta corretta: B.**

- **A.** Il MAC reale di R1 non viene mai dato per il VIP: se R1 si guastasse, la riga ARP dei PC sarebbe sbagliata.
- **B.** Corretta: gruppo 10, versione 2.
- **C.** Risponde solo l'attivo.
- **D.** Il server DHCP non risponde all'ARP per il gateway, e il lease non contiene MAC del gateway.

Rileggi [42.3 in L42](L42_hsrp_vrrp.md#l42_3).

<a id="s-v-l43-11"></a>
### Soluzione V-L43-11

**Risposta corretta: A.**

- **A.** Corretta: TCP richiede una connessione fra due indirizzi, e il client non ha ancora il suo; in più TCP non funziona in broadcast.
- **B.** TCP ha le porte, come UDP.
- **C.** UDP **non** è affidabile: DHCP ripete da sé i messaggi che non ricevono risposta.
- **D.** TCP funziona benissimo in una LAN.

Rileggi [22.3 in L22](L22_tcp_udp.md#l22_3).

<a id="s-v-l43-12"></a>
### Soluzione V-L43-12

**No.** Sono due ruoli diversi: il **server DHCP** è R1, che firma i suoi messaggi con il suo indirizzo reale nella VLAN (`.189`); il **gateway** è l'indirizzo virtuale di HSRP (`.161`), servito da R1 o da R2. Spesso, nelle reti piccole, coincidono (come con la scatoletta, `192.168.10.1`, in L23), ma non è una regola. Rileggi [23.3 in L23](L23_client.md#l23_3) e [43.6](#l43_6).

---

<a id="l43_k"></a>
## 43.13 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L43-01 | I quattro messaggi di DHCP? | Discover, Offer, Request, Ack (DORA) |
| K-L43-02 | Broadcast o unicast in DORA? | Discover e Request broadcast; Offer e Ack di norma unicast |
| K-L43-03 | Porte di DHCP? | UDP 67 server, 68 client |
| K-L43-04 | Quando si rinnova il lease? | 50% (T1) in unicast; 87,5% (T2) in broadcast |
| K-L43-05 | Lease predefinito sul server IOS? | 1 giorno |
| K-L43-06 | Dove si scrive `ip dhcp excluded-address`? | In configurazione globale, prima del pool |
| K-L43-07 | Comandi di un pool IOS? | `network`, `default-router`, `dns-server`, `domain-name`, `lease` |
| K-L43-08 | A che cosa serve `ip helper-address`? | Inoltrare in unicast i broadcast DHCP a un server di un'altra rete (relay) |
| K-L43-09 | Che cos'è il giaddr? | L'indirizzo del relay verso i client: dice al server da quale rete arriva la richiesta |
| K-L43-10 | Comandi di verifica del server? | `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict` |

---

<a id="l43_f"></a>
## Fonti della lezione

- R. Droms, *Dynamic Host Configuration Protocol*, RFC 2131, 1997 (messaggi, T1 e T2, broadcast flag, giaddr).
- S. Alexander, R. Droms, *DHCP Options and BOOTP Vendor Extensions*, RFC 2132, 1997 (opzioni 1, 3, 6, 15, 51, 53, 54).
- Cisco, *IP Addressing Configuration Guide, Cisco IOS XE 17.x*; *IP Addressing: DHCP Configuration Guide, Cisco IOS XE Gibraltar 16.12.x* (relay); *Cisco IOS IP Addressing Services Command Reference* (server, relay, client; ping prima dell'offerta; conflitti; distanza 254 della default ricevuta).
- Cisco, *Configuring UDP Forwarding Support for IP Redundancy Virtual Router Groups*, IOS 15M&T: in un gruppo HSRP tutti i router inoltrano i broadcast UDP. <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp/configuration/15-mt/iap-15-mt-book/iap-udp-vrg.html>.
- Cisco Packet Tracer, guida in linea della versione 9.2: *Configuring Servers*, https://tutorials.ptnetacad.net/help/default/config_servers.htm, e l'elenco dei comandi del router, https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm; per l'ISR4331 (`domain-name`, `lease`, `show ip dhcp pool`), https://tutorials.ptnetacad.net/help/default/commandReference/4331_universal_security_16.6.4.html.
- Cisco Networking Academy, attività Packet Tracer 10.1.3.3 *Configuring DHCPv4 Using Cisco IOS*, copia dell'Università tecnica di Sofia: <https://cisco.tu-sofia.bg/wp-content/uploads/courses/CCNA2/course/files/10.1.3.3%20Packet%20Tracer%20-%20Configuring%20DHCPv4%20Using%20Cisco%20IOS%20Instructions.pdf> (pool, esclusioni, relay).
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.7.

Gli output sono ricostruiti per questa rete e abbreviati; colonne e messaggi di log possono variare fra versioni di IOS XE. I MAC dei portatili sono d'esempio. L'Agriturismo Le Querce è un caso inventato.

---

[← Lezione 42 · HSRP e VRRP](L42_hsrp_vrrp.md) · [Indice](../README.md#indice) · [Lezione 44 · DNS →](L44_dns.md)
