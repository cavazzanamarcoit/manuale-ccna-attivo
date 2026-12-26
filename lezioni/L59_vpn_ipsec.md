<a id="l59"></a>
# Lezione 59 · VPN e IPsec

*Parte VIII · Difendere la rete*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratorio compreso. La pausa naturale è dopo il paragrafo 59.5. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio 59.8. |
| **Prima di questa lezione** | [L53 Pensare la sicurezza](L53_sicurezza_concetti.md) (riservatezza, integrità, uomo nel mezzo). Per la configurazione d'esempio aiutano [L37 Route statiche](L37_statiche_ipv4.md) (floating) e [L45 NAT e PAT](L45_nat.md). |
| **Esame CCNA v2.0** | 4.5: descrivere le VPN IPsec site-to-site e ad accesso remoto, con protocolli e modalità. Ti si chiede di **descrivere**, non di configurare. Le configurazioni di questa lezione servono a vedere i concetti al lavoro. |

**Alla fine di questa lezione saprai:**

1. spiegare che cos'è una **VPN** e quali proprietà aggiunge a una rete di cui non ti fidi;
2. distinguere VPN **site-to-site** e **ad accesso remoto** e scegliere quella giusta;
3. collegare ogni garanzia di **IPsec** (cifratura, integrità, autenticazione, scambio delle chiavi) al meccanismo che la realizza;
4. distinguere **ESP** da **AH** e la modalità **tunnel** dalla modalità **trasporto**;
5. raccontare le due fasi di **IKE** e che cosa producono;
6. dire a che cosa servono **GRE over IPsec** e le VPN **SSL/TLS**.

---

<a id="l59_1"></a>
## 59.1 Il problema di oggi: due richieste di Marta

La VPN chiude il piano di sicurezza di Marta. Le richieste sul tavolo sono due.

**La prima** viene da Luca. Ricordi il lunedì in cui la linea con la carrozzeria è diventata rossa sul pannello ([47.1](L47_snmp.md#l47_1))? Finché il provider non ha riparato il collegamento punto-punto, in carrozzeria niente gestionale e niente Internet. Luca: «Basta un guasto a quel cavo e io chiudo».

**La seconda** è di Marta. «Il venerdì pomeriggio vorrei lavorare da casa. Mi serve il gestionale, come se fossi alla mia scrivania.»

Per Luca il tecnico ha un'idea: una seconda linea per la carrozzeria, una normale ed economica connessione Internet. Se il punto-punto si rompe, si passa da lì. Marta si ferma subito: «Cioè le nostre fatture passerebbero **per Internet**? Da tutti quei router di sconosciuti?».

È la domanda giusta.

<a id="l59_p"></a>
### Prova a indovinare

<a id="p-l59-01"></a>
**Prova a indovinare · P-L59-01** · *previsione*

Un pacchetto va dal PC di Luca (`192.168.10.130`) al server del gestionale (`192.168.10.170`) attraverso una VPN fra i due router delle sedi. Un curioso lo intercetta su Internet, a metà strada. Quali indirizzi IP legge?

- **A.** `192.168.10.130` e `192.168.10.170`.
- **B.** Gli indirizzi **pubblici** dei due router.
- **C.** Nessuno: anche gli indirizzi esterni sono cifrati.
- **D.** Quello di Luca e quello pubblico dell'officina.

<a id="p-l59-02"></a>
**Prova a indovinare · P-L59-02** · *previsione*

I due router devono cifrare con la stessa chiave segreta. Non si sono mai parlati prima, e l'unica strada fra loro è Internet, dove qualcuno ascolta. Come fanno ad avere la stessa chiave?

- **A.** Uno la inventa e la manda all'altro in chiaro.
- **B.** La chiedono tutti e due al provider.
- **C.** La **calcolano** entrambi, scambiandosi numeri che, da soli, non bastano a chi ascolta.
- **D.** È impossibile: serve per forza un corriere.

Le risposte arriveranno nei paragrafi 59.4 e 59.5.

<a id="l59_r"></a>
### Cosa ti serve già sapere

<a id="r-l59-01"></a>
**Controllo lampo · R-L59-01**

Che differenza c'è fra riservatezza e integrità?

<details>
<summary>Riscontro</summary>

**Riservatezza:** chi non ha diritto non può **leggere**. **Integrità:** nessuno può **modificare** senza che ce ne si accorga. Rileggi [53.3 in L53](L53_sicurezza_concetti.md#l53_3).

</details>

<a id="r-l59-02"></a>
**Controllo lampo · R-L59-02**

Perché un pacchetto con destinazione `192.168.10.170` non può viaggiare così com'è su Internet?

<details>
<summary>Riscontro</summary>

È un indirizzo **privato** (RFC 1918): i router di Internet non hanno una strada per raggiungerlo. Rileggi [14.3 in L14](L14_indirizzi_speciali.md#l14_3).

</details>

<a id="r-l59-03"></a>
**Controllo lampo · R-L59-03**

Quando entra nella tabella di routing una route **floating**?

<details>
<summary>Riscontro</summary>

Quando la route principale, che ha una distanza amministrativa più bassa, **esce** dalla tabella. Rileggi [37.7 in L37](L37_statiche_ipv4.md#l37_7).

</details>

---

<a id="l59_2"></a>
## 59.2 Che cos'è una VPN

Immagina di dover mandare una lettera riservata con un corriere che non conosci. La chiudi in una cassetta di metallo, la chiudi a chiave, e sulla cassetta scrivi solo l'indirizzo della sede di arrivo. Il corriere trasporta la cassetta: non vede la lettera, non sa a chi dentro la sede è destinata, e se la forza si vede. La chiave l'hanno solo le due sedi.

Una **VPN** (*Virtual Private Network*, rete privata virtuale) fa questo con i pacchetti. È **privata**, perché il contenuto è protetto; è **virtuale**, perché non c'è nessun cavo dedicato: il «cavo» è un accordo fra due estremi, sopra una rete di altri. Il percorso protetto si chiama **tunnel**: il pacchetto originale viaggia **dentro** un altro pacchetto.

L'analogia ha un limite: la cassetta è una sola, mentre in una VPN **ogni** pacchetto viene chiuso e riaperto, migliaia di volte al secondo.

> **Errore tipico · «Tunnel» non vuol dire «cifrato».** Mettere un pacchetto dentro un altro è solo **incapsulamento**. Esistono tunnel senza nessuna protezione, come GRE (59.6). È la cifratura che rende privata la VPN.

Ci sono due forme, e sono le due richieste di Marta.

<a id="t-l59-01"></a>
**Tabella 59.1 · T-L59-01** · site-to-site e accesso remoto

| | **Site-to-site** (fra sedi) | **Accesso remoto** (*remote access*) |
| --- | --- | --- |
| Collega | due **reti** intere | un **dispositivo** a una rete |
| Chi costruisce il tunnel | i due router (o firewall) delle sedi | un programma sul portatile (*client* VPN) e il router o firewall aziendale |
| Gli utenti se ne accorgono? | no: i PC non sanno che esiste | sì: si avvia il client e ci si autentica |
| Durata | di solito sempre attiva (con le vecchie *crypto map* sale al primo traffico da proteggere) | quando serve |
| Autenticazione tipica | chiave condivisa o certificati, fra apparati | nome utente, password e MFA, spesso con RADIUS (L54) |
| Protocolli tipici | IPsec | IPsec con IKEv2, oppure SSL/TLS |
| All'officina | officina ↔ carrozzeria | Marta da casa |

<a id="f-l59-01"></a>
**Figura 59.1**

![Schema con Internet al centro. Un tunnel VPN unisce il router dell'officina e quello della carrozzeria; un secondo tunnel unisce il portatile di Marta, a casa, al router dell'officina. Fra le due sedi c'è anche il collegamento punto-punto, che resta la strada principale.](../figure/L59/F-L59-01.svg)

Le due VPN dell'officina: un tunnel fra i router delle due sedi, sempre attivo, e un tunnel dal portatile di Marta al router dell'officina, quando serve.

<a id="q-l59-01"></a>
**Ferma e prova · Q-L59-01** · *scelta singola*

Un rappresentante lavora ogni giorno da un albergo diverso e deve aprire i listini sul server aziendale. Quale soluzione è adatta?

- **A.** Una VPN ad accesso remoto con un client sul suo portatile.
- **B.** Una VPN site-to-site con il router di ogni albergo.
- **C.** Un collegamento punto-punto del provider.
- **D.** Un tunnel GRE dal portatile.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: un capo del tunnel è il suo dispositivo, ovunque si trovi.
- **B.** I router degli alberghi non sono suoi, e cambiano ogni giorno.
- **C.** Un collegamento dedicato unisce due luoghi fissi.
- **D.** GRE non cifra niente e non autentica l'utente.

</details>

---

<a id="l59_3"></a>
## 59.3 IPsec: quattro garanzie

**IPsec** (*IP Security*) è l'insieme di protocolli standard che protegge i pacchetti IP a **livello 3**. Poiché lavora sotto TCP e UDP, protegge qualunque applicazione senza che questa lo sappia: il gestionale, la stampa, un ping.

IPsec non è un algoritmo, è una **cornice** (*framework*): dice quali garanzie servono e lascia scegliere con che cosa realizzarle. Quando un algoritmo invecchia, si cambia quello e la cornice resta.

<a id="t-l59-02"></a>
**Tabella 59.2 · T-L59-02** · le garanzie di IPsec e i loro mattoni

| Garanzia | Domanda a cui risponde | Realizzata con |
| --- | --- | --- |
| **Riservatezza** | qualcuno può leggere? | **cifratura**: **AES** (128 o 256 bit). DES e 3DES sono superati |
| **Integrità** | qualcuno ha modificato il pacchetto? | **HMAC** con una funzione di *hash*: **SHA-256** o superiore. MD5 e SHA-1 sono superati |
| **Autenticazione** dell'altro capo | sto parlando con chi credo? | **chiave condivisa** (*pre-shared key*, PSK) o **certificati** digitali |
| **Scambio delle chiavi** | come otteniamo una chiave comune? | **Diffie-Hellman** (DH), a «gruppi»: 14, 19, 20… I gruppi 1, 2 e 5 sono superati |

C'è anche un quinto beneficio, la protezione **anti-replay**: ogni pacchetto è numerato, e una copia registrata e rimandata più tardi viene scartata.

Due parole da chiarire.

**Hash e HMAC.** Una funzione di *hash* riduce un messaggio di qualsiasi lunghezza a un'impronta di lunghezza fissa: cambia una virgola, e l'impronta è tutta diversa. Da sola non basta, perché chi modifica il messaggio può ricalcolare l'impronta. L'**HMAC** mescola nel calcolo anche una **chiave segreta**: chi non ce l'ha non può produrre l'impronta giusta.

**Cifratura simmetrica e asimmetrica.** AES è **simmetrica**: la stessa chiave chiude e apre. È velocissima, quindi si usa per i dati. Gli algoritmi **asimmetrici**, come RSA, usano una coppia di chiavi, una pubblica e una privata: sono lenti, e qui servono per l'**autenticazione** con i certificati.

<a id="q-l59-02"></a>
**Ferma e prova · Q-L59-02** · *abbinamento*

Abbina il mattone alla garanzia.

| Mattone | Garanzia |
| --- | --- |
| 1. AES-256 | a. Autenticazione dell'altro capo |
| 2. HMAC con SHA-256 | b. Riservatezza |
| 3. Chiave condivisa (PSK) | c. Scambio delle chiavi |
| 4. Diffie-Hellman gruppo 14 | d. Integrità |

<details>
<summary>Riscontro</summary>

**1–b, 2–d, 3–a, 4–c.** L'errore più comune è confondere 3 e 4. La PSK è una parola segreta scritta **a mano** sui due router e serve a riconoscersi; Diffie-Hellman serve a **calcolare** le chiavi con cui si cifra.

</details>

---

<a id="l59_4"></a>
## 59.4 ESP e AH, tunnel e trasporto

**Che cosa si protegge.** IPsec ha due protocolli per proteggere i dati.

<a id="t-l59-03"></a>
**Tabella 59.3 · T-L59-03** · ESP e AH

| | **ESP** (*Encapsulating Security Payload*) | **AH** (*Authentication Header*) |
| --- | --- | --- |
| Numero di protocollo IP | **50** | **51** |
| Cifra? | **sì** | **no** |
| Integrità e autenticazione dell'origine | sì (ma non dell'intestazione IP esterna) | sì, anche dell'intestazione IP esterna (i campi che non cambiano in viaggio) |
| Attraversa un NAT? | sì, con un accorgimento (59.5) | **no**: il NAT cambia l'indirizzo e l'impronta non torna più |
| Uso oggi | quasi sempre | raro |

Nota: 50 e 51 sono numeri di **protocollo IP**, come 6 per TCP e 17 per UDP. Non sono porte.

**Quanto si protegge.** ESP e AH possono lavorare in due **modalità**:

- **tunnel**: si protegge l'**intero** pacchetto originale, intestazione IP compresa, e davanti si mette un'intestazione IP **nuova**. È la modalità tipica delle VPN site-to-site: la nuova intestazione ha gli indirizzi pubblici dei due router;
- **trasporto** (*transport*): si protegge solo il **contenuto** del pacchetto (da TCP o UDP in poi); l'intestazione IP originale resta davanti, leggibile. Serve quando i due capi della protezione sono anche i due capi della comunicazione, per esempio fra due server, o sopra un tunnel che esiste già (59.6).

<a id="f-l59-02"></a>
**Figura 59.2**

![In modalità tunnel il pacchetto originale da 192.168.10.130 a 192.168.10.170 è interamente cifrato dentro un nuovo pacchetto fra gli indirizzi pubblici dei due router. In modalità trasporto è cifrato solo il contenuto e gli indirizzi IP originali restano leggibili.](../figure/L59/F-L59-02.svg)

Il pacchetto dentro il tunnel: in modalità tunnel ESP cifra tutto il pacchetto originale e aggiunge una nuova intestazione IP; in modalità trasporto l'intestazione originale resta visibile.

Ecco la risposta a **P-L59-01**: è la **B**. In modalità tunnel il curioso vede un pacchetto da `192.0.2.130` a `198.51.100.37`, protocollo 50, e un contenuto illeggibile. Gli indirizzi privati (**A**, **D**) sono **dentro**, cifrati: non sa nemmeno quale PC parla con quale server. L'intestazione esterna, però, deve restare in chiaro (**C**), altrimenti i router di Internet non saprebbero dove portarlo. Il curioso sa quindi **che** le due sedi si parlano, quando e quanto, ma non che cosa si dicono.

Risolve anche il problema di R-L59-02: gli indirizzi privati attraversano Internet, perché nessuno li deve leggere per strada.

<a id="es-l59-01"></a>
**Esempio svolto · ES-L59-01** · il viaggio di un pacchetto di Luca

| Passo | Dove | Che cosa succede |
| --- | --- | --- |
| 1 | PC di Luca | crea un normale pacchetto `192.168.10.130` → `192.168.10.170` e lo dà al gateway `.129`. Della VPN non sa niente |
| 2 | R-CARROZZERIA | la tabella di routing manda il pacchetto nel tunnel: lo cifra, aggiunge ESP e una nuova intestazione `192.0.2.130` → `198.51.100.37` |
| 3 | Internet | i router instradano in base all'intestazione **esterna** |
| 4 | R1-OFFICINA | riconosce il tunnel, verifica l'integrità, decifra, toglie l'involucro |
| 5 | R1-OFFICINA | instrada il pacchetto originale verso la VLAN 10 |
| 6 | server | riceve `192.168.10.130` → `192.168.10.170`, come se le sedi fossero unite da un cavo |

**Il ragionamento in breve:** tutto il lavoro è dei due router. Fra il passo 2 e il 4 esistono **due** intestazioni IP: quella interna con gli indirizzi privati, cifrata, e quella esterna con gli indirizzi pubblici, in chiaro.

> **Nel mondo reale · Il pacchetto che ingrassa.** Le intestazioni in più occupano decine di byte, e il pacchetto deve stare nei soliti 1500 (L11). Se è già pieno, va spezzato, oppure non passa. Il sintomo è curioso: il ping funziona, le pagine piccole anche, i file grandi si bloccano. Per questo sui tunnel si abbassa la dimensione massima, come vedrai in 59.6.

<a id="q-l59-03"></a>
**Ferma e prova · Q-L59-03** · *scelta singola*

Serve una protezione che **cifri** i dati fra due sedi e **nasconda** gli indirizzi interni. Quale combinazione scegli?

- **A.** AH in modalità tunnel
- **B.** AH in modalità trasporto
- **C.** ESP in modalità trasporto
- **D.** ESP in modalità tunnel

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** AH non cifra: il pacchetto originale, pur dentro un altro, sarebbe leggibile.
- **B.** Né cifratura né indirizzi nascosti.
- **C.** Cifra il contenuto, ma l'intestazione IP originale resta in chiaro.
- **D.** Corretta: ESP cifra, la modalità tunnel comprende anche l'intestazione originale.

</details>

---

<a id="l59_5"></a>
## 59.5 IKE: mettersi d'accordo prima di parlare

Prima di cifrare il primo pacchetto, i due router devono riconoscersi, scegliere gli algoritmi e ottenere le chiavi. Se ne occupa **IKE** (*Internet Key Exchange*), che usa **UDP 500**.

L'accordo raggiunto si chiama **associazione di sicurezza** (*Security Association*, **SA**): «con te uso questi algoritmi, queste chiavi, per questo tempo». IKE lavora in due tempi.

**Fase 1: un canale sicuro per i due router.** I router negoziano come proteggere la **propria** conversazione, si scambiano i numeri di Diffie-Hellman e si **autenticano** (con la PSK o i certificati). Il risultato è la **SA IKE**, una sola, valida nei due sensi. Da qui non passa ancora nessun dato degli utenti.

I parametri si ricordano, in inglese, con la sigla **HAGLE**: *Hash*, *Authentication*, *Group* (DH), *Lifetime* (durata), *Encryption*. Devono coincidere ai due capi, con un'eccezione: la **durata**. Se è diversa la negoziazione può riuscire lo stesso (in IKEv1 vale la più corta, in IKEv2 ognuno tiene la sua), ma è buona regola scriverla uguale. IKEv2 ammette anche un metodo di autenticazione diverso per ciascun capo (uno con la PSK, l'altro con il certificato), ma di solito si usa lo stesso.

**Fase 2: i tunnel per i dati.** Dentro il canale della fase 1, già protetto, i router negoziano come proteggere i **dati**: ESP o AH, quali algoritmi, quale traffico. Il risultato sono le **SA IPsec**. Ognuna vale in **un solo senso**: per parlarsi ne servono **almeno due**, una per direzione.

<a id="t-l59-04"></a>
**Tabella 59.4 · T-L59-04** · le due fasi

| | Fase 1 | Fase 2 |
| --- | --- | --- |
| Protegge | la conversazione fra i due router | i pacchetti degli utenti |
| Produce | la SA IKE (una, nei due sensi) | le SA IPsec (una per senso) |
| Ci si autentica? | **sì**: PSK o certificati | no, ci si fida della fase 1 |
| Si sceglie | hash, autenticazione, gruppo DH, durata, cifratura | ESP o AH, cifratura, integrità, modalità tunnel o trasporto |

**Due versioni.** In **IKEv1** la fase 1 usa il modo *main* (6 messaggi) o *aggressive* (3, meno protetto), e la fase 2 il modo *quick* (3). **IKEv2** fa lo stesso lavoro con meno messaggi: quattro in tutto per avere la SA IKE **e** la prima coppia di SA IPsec, che chiama *child SA*. È più robusta, ed è la scelta per le configurazioni nuove. All'esame e nei manuali si continua a dire «fase 1» e «fase 2».

<a id="f-l59-03"></a>
**Figura 59.3**

![Nella fase 1 i due router negoziano gli algoritmi, scambiano valori Diffie-Hellman e si autenticano, creando una SA IKE bidirezionale. Dentro questo canale la fase 2 crea due SA IPsec, una per direzione, nelle quali viaggiano i dati protetti con ESP.](../figure/L59/F-L59-03.svg)

IKE in due tempi: la fase 1 costruisce un canale protetto fra i router, la fase 2 negozia al suo interno i tunnel per i dati.

Ecco la risposta a **P-L59-02**: è la **C**, ed è la piccola magia di **Diffie-Hellman**. Ogni router sceglie un numero segreto, lo usa in un calcolo e manda all'altro solo il **risultato**. Combinando il proprio segreto con il risultato ricevuto, tutti e due arrivano **allo stesso numero**. Chi ascolta vede i due risultati, ma tornare indietro ai segreti richiederebbe un tempo enorme. Mandare la chiave in chiaro (**A**) la regalerebbe a chi ascolta; il provider (**B**) non c'entra, ed è anzi uno degli sconosciuti; e il corriere (**D**) non serve più dal 1976.

> **Sotto il cofano · Diffie-Hellman con numeri piccoli.** Accordo pubblico: 23 e 5. Luca sceglie in segreto 6 e calcola 5⁶ mod 23 = **8** (*mod* è il resto della divisione). Marta sceglie 15 e calcola 5¹⁵ mod 23 = **19**. Si scambiano 8 e 19. Luca calcola 19⁶ mod 23 = **2**; Marta 8¹⁵ mod 23 = **2**. Stesso numero, mai trasmesso. Nella realtà i numeri hanno più di seicento cifre (gruppo 14: 2048 bit).

Diffie-Hellman da solo non dice **con chi** hai calcolato la chiave: un uomo nel mezzo potrebbe farne una con ciascuno. Per questo la fase 1 finisce con l'**autenticazione**.

**E il NAT?** ESP non ha porte, e il PAT ha bisogno di porte per distinguere le conversazioni (L45). IKE si accorge se per strada c'è un NAT e passa a **NAT-T** (*NAT Traversal*): ESP viaggia dentro **UDP 4500**. È il caso tipico di chi si collega da casa o da un albergo.

<a id="cg-l59-01"></a>
**Caso guidato · CG-L59-01** · la VPN che non sale

Due router di un'azienda (inventata) non formano il tunnel. Le impostazioni:

| | Sede | Filiale |
| --- | --- | --- |
| Fase 1 | AES-256, SHA-256, PSK, gruppo **14** | AES-256, SHA-256, PSK, gruppo **19** |
| Fase 2 | ESP, AES-256, SHA-256, tunnel | ESP, AES-256, SHA-256, tunnel |

1. Si ferma la fase **____**, perché non coincide il **____**.
2. Si è formata qualche SA IPsec? **____**, perché **____**.
3. Corretto il gruppo, la fase 1 si completa, ma il tunnel dei dati non sale: ora la filiale usa AES-**128** nella fase 2. Dove guardi? **____**
4. Fra le due sedi c'è un firewall. Quali porte e protocolli deve lasciar passare? **____**

<details>
<summary>Riscontro</summary>

1. La fase **1**: non coincide il **gruppo Diffie-Hellman**.
2. **No**: la fase 2 si negozia **dentro** il canale della fase 1, che non esiste.
3. Nei parametri della **fase 2**: la cifratura dei dati deve essere uguale ai due capi.
4. **UDP 500** (IKE), **UDP 4500** (NAT-T) e il **protocollo IP 50** (ESP).

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: qual è la differenza fra ESP e AH? Che cosa producono la fase 1 e la fase 2? Su Internet, quali indirizzi si leggono in modalità tunnel?

---

<a id="l59_6"></a>
## 59.6 La riserva della carrozzeria

Marta approva la seconda linea. In carrozzeria il provider attiva una connessione Internet con un indirizzo pubblico fisso, collegata alla porta libera `G0/0/2` di `R-CARROZZERIA`: `192.0.2.130/30`, gateway `192.0.2.129`. Il tecnico ti mostra la configurazione che ha scritto. All'esame non ti verrà chiesto di scriverla, ma ogni riga è un concetto che hai appena studiato.

**Su R1-OFFICINA**, in IOS XE con IKEv2:

```
crypto ikev2 proposal PROP-AES
 encryption aes-cbc-256
 integrity sha256
 group 14
crypto ikev2 policy POL-AES
 proposal PROP-AES
crypto ikev2 keyring CHIAVI-VPN
 peer CARROZZERIA
  address 192.0.2.130
  pre-shared-key Esempio-Solo-Lab-1
crypto ikev2 profile PROF-CARROZZERIA
 match identity remote address 192.0.2.130 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local CHIAVI-VPN
!
crypto ipsec transform-set TS-AES esp-aes 256 esp-sha256-hmac
 mode tunnel
crypto ipsec profile IPSEC-CARROZZERIA
 set transform-set TS-AES
 set ikev2-profile PROF-CARROZZERIA
!
interface Tunnel1
 description VPN di riserva verso R-CARROZZERIA
 ip address 192.168.10.245 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 ip nat inside
 tunnel source GigabitEthernet0/0/0
 tunnel mode ipsec ipv4
 tunnel destination 192.0.2.130
 tunnel protection ipsec profile IPSEC-CARROZZERIA
!
ip route 192.168.10.128 255.255.255.224 Tunnel1 250
```

(La chiave è un esempio: in una rete vera se ne usa una lunga e casuale, diversa per ogni sede.)

<a id="t-l59-05"></a>
**Tabella 59.5 · T-L59-05** · dal concetto alla riga

| Blocco | Concetto | Che cosa dice |
| --- | --- | --- |
| `ikev2 proposal`, `policy` | fase 1 | AES-256, SHA-256, gruppo DH 14 |
| `ikev2 keyring`, `profile` | autenticazione | chi è l'altro capo e con quale PSK lo riconosco |
| `ipsec transform-set` | fase 2 | ESP con AES-256 e HMAC SHA-256, modalità tunnel |
| `ipsec profile` | unione | questo transform-set con quel profilo IKEv2 |
| `interface Tunnel1` | il tunnel | una «porta» virtuale: ciò che il routing manda qui esce cifrato |
| `ip mtu`, `ip tcp adjust-mss` | spazio per le intestazioni | pacchetti più piccoli, per farli stare nei 1500 byte |
| `ip route … Tunnel1 250` | riserva | route **floating** |

Il tunnel usa la piccola rete `192.168.10.244/30`, rimasta libera quando la scatoletta è passata in modalità bridge ([45.5](L45_nat.md#l45_5)).

**La strada.** Fra le due sedi gira OSPF (L39), e le sue route hanno distanza **110**. La statica verso `Tunnel1` ha distanza **250**: resta in panchina finché OSPF funziona. Su `Tunnel1` OSPF non forma vicini: R1 tiene passive tutte le interfacce tranne quella del punto-punto ([39.10](L39_ospf.md#l39_10)). Quando il punto-punto cade, il vicino OSPF sparisce, la sua route esce dalla tabella e la statica entra. Funziona anche se il guasto è **nel mezzo** della rete del provider e le porte restano accese: i messaggi Hello non arrivano più, e allo scadere dei 40 secondi OSPF dichiara morto il vicino. Una statica al posto di OSPF non se ne accorgerebbe (L37).

**Su R-CARROZZERIA** proposta, policy e transform-set sono **identici**. Cambia chi c'è dall'altra parte, e si aggiunge la nuova interfaccia:

```
interface GigabitEthernet0/0/2
 description Seconda linea, Internet
 ip address 192.0.2.130 255.255.255.252
 no shutdown
!
crypto ikev2 keyring CHIAVI-VPN
 peer OFFICINA
  address 198.51.100.37
  pre-shared-key Esempio-Solo-Lab-1
crypto ikev2 profile PROF-OFFICINA
 match identity remote address 198.51.100.37 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local CHIAVI-VPN
crypto ipsec profile IPSEC-OFFICINA
 set transform-set TS-AES
 set ikev2-profile PROF-OFFICINA
!
interface Tunnel1
 description VPN di riserva verso R1-OFFICINA
 ip address 192.168.10.246 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/0/2
 tunnel mode ipsec ipv4
 tunnel destination 198.51.100.37
 tunnel protection ipsec profile IPSEC-OFFICINA
!
ip route 198.51.100.37 255.255.255.255 192.0.2.129
ip route 0.0.0.0 0.0.0.0 Tunnel1 250
```

Le route sono due. La prima è una route **host**: dice che il **router dell'officina** si raggiunge sempre dalla nuova linea Internet. La seconda è la default di riserva. Senza la prima, quando la default punta a `Tunnel1`, anche i pacchetti ESP diretti a `198.51.100.37` verrebbero mandati **nel tunnel stesso**: un cane che si morde la coda.

Anche Internet della carrozzeria, durante il guasto, passa quindi da R1, con le stesse regole dell'officina. Per questo su `Tunnel1` di R1 c'è `ip nat inside`.

**Chi usa ancora la linea guasta?** È la domanda di L45, e qui scopre un problema: il DNS della carrozzeria è `192.168.10.241` ([44.7](L44_dns.md#l44_7)), l'indirizzo di R1 **sul punto-punto**. Quando il punto-punto cade, cade anche quello: Luca raggiungerebbe il gestionale per indirizzo, ma nessun nome. Il rimedio è un indirizzo di R1 che non dipende da quella linea, il `.189` della VLAN 10, raggiungibile da tutte e due le strade:

```
R-CARROZZERIA(config)# ip dhcp pool CARROZZERIA
R-CARROZZERIA(dhcp-config)# dns-server 192.168.10.189
```

Sul PC di Luca, che ha l'indirizzo fisso, il DNS si cambia a mano.

Restano due limiti da conoscere. Questa riserva trasporta solo **IPv4** (`tunnel mode ipsec ipv4`): durante il guasto la carrozzeria resta senza IPv6. E la nuova interfaccia è affacciata su Internet: va protetta con un'ACL in ingresso che lasci entrare solo IKE ed ESP dall'officina. Righe come quelle le scriverai, per il lato dell'officina, in V-L59-11.

**E il filtro che c'è già su R1?** Da [56.7](L56_acl_estese.md#l56_7) l'interfaccia `G0/0/0` ha in ingresso l'ACL `INTERNET-IN`: nega le domande SNMP (UDP 161) e permette tutto il resto. IKE (UDP 500 e 4500) ed ESP ricadono nel «resto», quindi la VPN passa e non c'è niente da aggiungere. Il giorno in cui qualcuno la renderà più severa, dovrà permettere esplicitamente questi tre, altrimenti la VPN cadrà.

**Il tunnel è su?**

```
R1-OFFICINA# show crypto ikev2 sa
 IPv4 Crypto IKEv2  SA

Tunnel-id Local                 Remote                fvrf/ivrf            Status
1         198.51.100.37/500     192.0.2.130/500       none/none            READY
      Encr: AES-CBC, keysize: 256, PRF: SHA256, Hash: SHA256, DH Grp:14, Auth sign: PSK, Auth verify: PSK
      Life/Active Time: 86400/5127 sec
…
R1-OFFICINA# show crypto ipsec sa
interface: Tunnel1
    Crypto map tag: Tunnel1-head-0, local addr 198.51.100.37
…
   current_peer 192.0.2.130 port 500
…
    #pkts encaps: 1520, #pkts encrypt: 1520, #pkts digest: 1520
    #pkts decaps: 1498, #pkts decrypt: 1498, #pkts verify: 1498
…
     inbound esp sas:
      spi: 0x5C1A77E2(1545238498)
        transform: esp-256-aes esp-sha256-hmac ,
        in use settings ={Tunnel, }
…
     outbound esp sas:
      spi: 0x9B40D3F6(2604717046)
…
```

`READY` è la fase 1 completata. Nel secondo comando trovi la fase 2: **due** SA, una in entrata e una in uscita, ciascuna con un numero che la identifica (*SPI*), e i contatori. *encaps* sono i pacchetti chiusi e spediti, *decaps* quelli ricevuti e aperti. Se sale solo *encaps*, parti ma non torna niente: si cerca il guasto dall'altra parte o sulla strada del ritorno.

**La prova.** Alle 18:30, a carrozzeria chiusa, il tecnico prova il guasto più insidioso, quello **in mezzo** alla strada: mette un piccolo switch fra R1 e l'apparato del provider, poi stacca il cavo dal lato del provider. Le porte dei due router restano accese. Dopo una quarantina di secondi, il tempo che serve a OSPF per dichiarare morto il vicino, il ping dal PC di Luca al server riprende, anche per nome, e su R1 `show ip route 192.168.10.128` indica `Tunnel1`. (Se invece la porta di un router si spegne, per esempio perché si stacca il suo cavo, quel router cambia strada subito. L'altro, se la sua porta resta accesa, aspetta lo stesso i 40 secondi. Il passaggio è quasi immediato solo se si spengono le porte di tutti e due.) Luca ha la sua riserva.

> **Sotto il cofano · GRE over IPsec.** **GRE** (*Generic Routing Encapsulation*, protocollo IP 47) è un tunnel semplice: avvolge quasi qualunque cosa, anche il **multicast** e quindi i messaggi dei protocolli di routing, ma **non cifra**. L'IPsec classico, configurato con le *crypto map*, al contrario cifra ma trasporta solo traffico IP **unicast**. Insieme si completano: prima GRE avvolge, poi IPsec protegge. È **GRE over IPsec**; poiché GRE ha già creato l'intestazione esterna, IPsec si può usare in modalità **trasporto**, risparmiando byte. L'interfaccia `Tunnel1` qui sopra, di tipo *VTI* (*Virtual Tunnel Interface*), è un'alternativa più moderna: trasporta anche il multicast senza bisogno di GRE.

<a id="q-l59-04"></a>
**Ferma e prova · Q-L59-04** · *scelta singola*

Un'azienda vuole far girare OSPF fra due sedi attraverso un tunnel protetto, con apparati che usano IPsec con *crypto map*. Perché aggiunge GRE?

- **A.** Perché GRE cifra meglio di ESP.
- **B.** Perché IPsec non funziona con gli indirizzi privati.
- **C.** Perché OSPF manda messaggi multicast, che l'IPsec con *crypto map* non trasporta.
- **D.** Perché GRE sostituisce IKE.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** GRE non cifra affatto.
- **B.** In modalità tunnel gli indirizzi privati viaggiano senza problemi.
- **C.** Corretta: GRE trasforma il multicast in un pacchetto unicast fra i due router, che IPsec può proteggere.
- **D.** Le chiavi le negozia sempre IKE.

</details>

---

<a id="l59_7"></a>
## 59.7 Marta da casa

Per Marta serve una VPN ad **accesso remoto**. Sul suo portatile di casa (`192.168.1.23`, L04) il tecnico installa un **client VPN**, un programma come *Cisco Secure Client* (che fino a qualche anno fa si chiamava AnyConnect). Dall'altra parte, l'apparato che accoglie i client: il router nelle sedi piccole, più spesso un firewall.

Che cosa succede quando preme «Connetti»:

1. il client raggiunge l'indirizzo pubblico dell'officina e verifica il **certificato** dell'apparato: è davvero l'officina?
2. Marta si autentica con nome, password e **secondo fattore** (MFA, L53); l'apparato chiede conferma al server RADIUS (L54);
3. il portatile riceve un **indirizzo interno** aggiuntivo, riservato alla VPN;
4. da quel momento il traffico per l'officina entra nel tunnel, e Marta apre il gestionale come dalla sua scrivania.

**Due tecnologie.**

<a id="t-l59-06"></a>
**Tabella 59.6 · T-L59-06** · IPsec e SSL/TLS per l'accesso remoto

| | IPsec (IKEv2) | SSL/TLS |
| --- | --- | --- |
| Porte | UDP 500 e 4500, ESP | **TCP 443** (e UDP 443 con DTLS, la versione per UDP) |
| Passa dalle reti di alberghi e clienti? | a volte è bloccato | quasi sempre: sembra normale traffico HTTPS |
| Uso tipico | site-to-site, accesso remoto | **accesso remoto** |
| Serve un client? | sì | sì per l'accesso completo; in alcuni prodotti basta il **browser** per singole applicazioni (*clientless*) |

«SSL» è il nome storico: oggi il protocollo è **TLS**, lo stesso che protegge i siti HTTPS. Il nome «VPN SSL» è rimasto.

**Tutto nel tunnel, o solo una parte?** Con il tunnel **completo** (*full tunnel*) tutto il traffico del portatile passa dall'officina, anche un video su Internet: più controllo, più carico sulla linea. Con lo *split tunneling* entra nel tunnel solo il traffico per le reti dell'officina, il resto esce direttamente da casa: più leggero, ma il portatile ha un piede in due reti insieme. Non c'è una risposta giusta per tutti; va **scelta** e scritta nelle regole dell'azienda.

> **Nel mondo reale · La VPN non è una bacchetta magica.** Protegge il **tragitto**, non gli estremi. Un portatile infetto, collegato in VPN, porta il malware dentro l'officina attraverso un tunnel perfettamente cifrato. Servono lo stesso aggiornamenti, MFA e regole su che cosa può raggiungere chi si collega: Marta ha bisogno del gestionale, non degli switch. E un apparato VPN esposto su Internet va aggiornato per primo, perché è fra i bersagli preferiti.

<a id="q-l59-05"></a>
**Ferma e prova · Q-L59-05** · *vero o falso, con motivazione*

«Con lo split tunneling, quando Marta guarda un video su Internet da casa, il traffico del video è protetto dalla VPN dell'officina.»

<details>
<summary>Riscontro</summary>

**Falso.** Con lo split tunneling entra nel tunnel solo il traffico diretto alle reti dell'officina. Il video esce direttamente dalla linea di casa (protetto, di solito, dal suo HTTPS, ma non dalla VPN). Con il tunnel completo passerebbe dall'officina.

</details>

<a id="ct-l59-01"></a>
**Caso tuo · CT-L59-01** · quattro bisogni, quattro scelte

Uno studio di ingegneria (inventato) ha due uffici e dieci dipendenti. Per ogni bisogno scegli la soluzione e motiva in una riga.

1. I due uffici devono condividere lo stesso server, tutto il giorno, senza che nessuno avvii programmi.
2. Gli ingegneri visitano cantieri e clienti, spesso dietro reti che lasciano passare solo il traffico web.
3. Fra i due uffici si vuole far girare OSPF, e i router usano IPsec con *crypto map*.
4. Un collega propone AH «perché è più sicuro: controlla anche l'intestazione IP». I due uffici stanno dietro un NAT.

<details>
<summary>Soluzione</summary>

1. **Site-to-site IPsec** (ESP, modalità tunnel): collega le reti, di solito è sempre attiva ed è trasparente per gli utenti.
2. **Accesso remoto SSL/TLS** con un client: usa TCP 443, quasi mai bloccato. IPsec con UDP 500 e 4500 rischierebbe di non passare.
3. **GRE over IPsec**: GRE trasporta il multicast di OSPF, IPsec lo protegge.
4. **No**: AH **non cifra**, e con il NAT non funziona, perché il cambio di indirizzo rompe il controllo di integrità. Si usa **ESP** con NAT-T.

</details>

---

<a id="l59_8"></a>
## 59.8 Laboratorio: un tunnel fra due sedi

Packet Tracer non ha le interfacce VTI né IKEv2: la configurazione di 59.6 va provata su apparati veri o in CML. Ha però la forma **classica**, IKEv1 con una ***crypto map***: un'ACL sceglie il traffico da proteggere e la mappa si applica all'interfaccia verso Internet. I concetti sono gli stessi.

<a id="a-l59-01"></a>
**Attività · A-L59-01** · IPsec site-to-site in Packet Tracer

Usa il file `L59_vpn.pkt`. Se non ce l'hai, costruisci con tre router **1941** (hanno la licenza di sicurezza attivabile in Packet Tracer):

| Apparato | Interfaccia | Indirizzo |
| --- | --- | --- |
| `R-UFFICIO` | G0/1 (LAN) | `192.168.10.161/27` |
| | G0/0 (Internet) | `198.51.100.37/30` |
| `INTERNET` | G0/0 | `198.51.100.38/30` |
| | G0/1 | `192.0.2.129/30` |
| `R-CARROZZERIA` | G0/0 (Internet) | `192.0.2.130/30` |
| | G0/1 (LAN) | `192.168.10.129/27` |
| Server | — | `192.168.10.170/27`, gateway `.161` |
| PC di Luca | — | `192.168.10.130/27`, gateway `.129` |

Le due sedi hanno una route di default verso `INTERNET`: `ip route 0.0.0.0 0.0.0.0 198.51.100.38` su `R-UFFICIO`, `ip route 0.0.0.0 0.0.0.0 192.0.2.129` su `R-CARROZZERIA`. Accendi tutte le interfacce con `no shutdown`. Su `INTERNET` **nessuna** route verso le LAN, come nella realtà.

1. Dal PC di Luca, `ping 192.168.10.170`. Funziona? Perché?
2. Su `R-UFFICIO` e `R-CARROZZERIA` attiva la licenza: `license boot module c1900 technology-package securityk9`, accetta, salva con `copy running-config startup-config` e riavvia con `reload`. Controlla con `show version`.
3. Su `R-UFFICIO`:

```
R-UFFICIO(config)# access-list 110 permit ip 192.168.10.160 0.0.0.31 192.168.10.128 0.0.0.31
R-UFFICIO(config)# crypto isakmp policy 10
R-UFFICIO(config-isakmp)# encryption aes 256
R-UFFICIO(config-isakmp)# hash sha
R-UFFICIO(config-isakmp)# authentication pre-share
R-UFFICIO(config-isakmp)# group 5
R-UFFICIO(config-isakmp)# exit
R-UFFICIO(config)# crypto isakmp key Esempio-Solo-Lab-1 address 192.0.2.130
R-UFFICIO(config)# crypto ipsec transform-set TS-LAB esp-aes 256 esp-sha-hmac
R-UFFICIO(config)# crypto map MAPPA-VPN 10 ipsec-isakmp
R-UFFICIO(config-crypto-map)# set peer 192.0.2.130
R-UFFICIO(config-crypto-map)# set transform-set TS-LAB
R-UFFICIO(config-crypto-map)# match address 110
R-UFFICIO(config-crypto-map)# exit
R-UFFICIO(config)# interface GigabitEthernet0/0
R-UFFICIO(config-if)# crypto map MAPPA-VPN
```

4. Su `R-CARROZZERIA` scrivi la configurazione **speculare**. Che cosa cambia nell'ACL, nella chiave e nel *peer*?
5. Prima di mandare traffico, `show crypto isakmp sa`. Poi ripeti il ping (due volte) e ripeti il comando. Infine `show crypto ipsec sa`.
6. In *Simulation*, segui un ping fino al router `INTERNET` e apri la busta: quali indirizzi IP vedi?

<details>
<summary>Che cosa aspettarsi</summary>

- Passo 1: **no**. `INTERNET` non conosce le reti private.
- Passo 4: nell'ACL si scambiano origine e destinazione, `access-list 110 permit ip 192.168.10.128 0.0.0.31 192.168.10.160 0.0.0.31`; chiave uguale, ma `address 198.51.100.37`; `set peer 198.51.100.37`. Tutto il resto è **identico**.
- Passo 5: all'inizio l'elenco è vuoto. Con le *crypto map* il tunnel nasce quando passa il primo traffico «interessante», quello scelto dall'ACL; per questo i primi ping si perdono. Dopo, la fase 1 è nello stato `QM_IDLE` (completata, in attesa), e in `show crypto ipsec sa` salgono *encaps* e *decaps*. Nel simulatore i due numeri possono non essere uguali: conta che crescano entrambi.
- Passo 6: fra i router si vedono solo `192.0.2.130` e `198.51.100.37`: è P-L59-01 dal vivo.

`hash sha` (SHA-1) e il gruppo 5 sono **superati**: li usi qui solo perché Packet Tracer offre poche scelte, e il gruppo 5 è fra le più alte. In una rete vera: SHA-256 o superiore, gruppo 14 o superiore, meglio IKEv2. Se i contatori restano a zero, controlla nell'ordine: ACL speculari, chiave, *peer*, parametri della fase 1, mappa applicata all'interfaccia giusta.

</details>

<a id="a-l59-02"></a>
**Attività · A-L59-02** · variante senza istruzioni: rompi e ripara

Con il tunnel funzionante, introduci **un** errore per volta su `R-CARROZZERIA`, prevedi quale fase si ferma, poi verifica: (a) una chiave condivisa diversa; (b) `esp-aes 128` al posto di `esp-aes 256`; (c) l'ACL 110 con la rete dell'ufficio sbagliata. Dopo ogni modifica riavvia la negoziazione salvando e ricaricando il router. Su un router vero bastano `clear crypto isakmp` e `clear crypto sa`, che però non compaiono nell'elenco dei comandi di Packet Tracer.

<details>
<summary>Che cosa aspettarsi</summary>

- (a) Si ferma la **fase 1**: l'autenticazione fallisce, e `QM_IDLE` non compare.
- (b) La fase 1 arriva a `QM_IDLE`, ma si ferma la **fase 2**: i transform-set non coincidono e i contatori restano a zero.
- (c) Le ACL non sono più speculari: il traffico non corrisponde, il ping non passa, e le SA dei dati non si formano come dovrebbero. Con un'ACL che non descrive affatto il traffico, il pacchetto esce **in chiaro** e muore sul router `INTERNET`.

Il metodo vale anche nella realtà: prima chiediti **quale fase** si è fermata, poi confronta i parametri di quella fase.

</details>

---

<a id="l59_9"></a>
## 59.9 Spiegalo con parole tue

<a id="e-l59-01"></a>
**Spiegalo con parole tue · E-L59-01** · *risposta aperta*

Rispondi alla domanda di Marta in 5–7 righe: se le fatture passano da Internet, chi le può leggere? Usa le parole tunnel, cifratura e chiave.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che i pacchetti passano davvero da router di altri, dentro un **tunnel**;
- spiega che la **cifratura** li rende illeggibili e che le modifiche vengono scoperte;
- dice che la **chiave** ce l'hanno solo i due router, e onestamente che cosa resta visibile.

**Esempio:** «Sì, le fatture attraversano router che non sono nostri, ma chiuse in una cassaforte. Il router della carrozzeria prende ogni pacchetto, lo chiude con la cifratura e lo spedisce a quello dell'officina: è il tunnel. La chiave la calcolano i due router fra loro e nessun altro ce l'ha. Se qualcuno intercetta la cassaforte, vede solo che va da una sede all'altra; se prova a manometterla, il nostro router se ne accorge e la butta. Sanno che ci parliamo, non che cosa ci diciamo.»

</details>

---

<a id="l59_r2"></a>
## Riepilogo

- Una **VPN** porta traffico privato attraverso una rete non fidata, in un **tunnel** protetto. Incapsulare non basta: serve la **cifratura**.
- **Site-to-site:** unisce due reti, la costruiscono i router, gli utenti non se ne accorgono. **Accesso remoto:** un client sul dispositivo, con autenticazione dell'utente.
- **IPsec** è una cornice: **AES** per la riservatezza, **HMAC-SHA** per l'integrità, **PSK o certificati** per l'autenticazione, **Diffie-Hellman** per le chiavi.
- **ESP** (protocollo 50): cifra, e controlla integrità e origine. **AH** (51): non cifra e non attraversa il NAT.
- **Tunnel:** protegge tutto il pacchetto e aggiunge una nuova intestazione IP. **Trasporto:** protegge solo il contenuto.
- **IKE** (UDP 500; NAT-T su UDP 4500): **fase 1** = SA IKE, con autenticazione; **fase 2** = SA IPsec, una per direzione. IKEv2 è la versione attuale.
- **GRE over IPsec:** GRE trasporta multicast e protocolli di routing ma non cifra; IPsec lo protegge.
- **SSL/TLS VPN:** accesso remoto su TCP 443. *Split tunneling*: solo il traffico aziendale nel tunnel.

---

<a id="l59_v"></a>
## 59.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L53, L45, L56 e L37. Annota la sicurezza, poi controlla nel paragrafo 59.11.

<a id="v-l59-01"></a>
### V-L59-01 · scelta singola

Quale affermazione descrive una VPN site-to-site?

- **A.** Ogni utente avvia un client e si autentica.
- **B.** Richiede un cavo dedicato fra le sedi.
- **C.** Funziona solo dal browser.
- **D.** I router delle sedi costruiscono il tunnel; i PC non ne sanno niente.

<a id="v-l59-02"></a>
### V-L59-02 · scelta multipla

Quali affermazioni su **ESP** sono vere? Seleziona tutte le risposte corrette.

- **A.** Cifra i dati.
- **B.** Usa il protocollo IP 51.
- **C.** Può garantire l'integrità dei dati.
- **D.** Funziona sia in modalità tunnel sia in modalità trasporto.
- **E.** Usa la porta TCP 50.

<a id="v-l59-03"></a>
### V-L59-03 · scelta singola

In quale modalità IPsec l'intestazione IP originale viene cifrata?

- **A.** Tunnel
- **B.** Trasporto
- **C.** Aggressive
- **D.** Main

<a id="v-l59-04"></a>
### V-L59-04 · riordino

Metti in ordine ciò che accade dal primo traffico fino ai dati protetti.

- **A.** Si creano le SA IPsec, una per direzione.
- **B.** I router si autenticano e la SA IKE è pronta.
- **C.** I pacchetti degli utenti viaggiano in ESP.
- **D.** I router negoziano gli algoritmi della fase 1 e scambiano i valori Diffie-Hellman.

<a id="v-l59-05"></a>
### V-L59-05 · lettura di un output

Su un router, dopo aver lanciato alcuni ping verso l'altra sede:

```
    #pkts encaps: 240, #pkts encrypt: 240, #pkts digest: 240
    #pkts decaps: 0, #pkts decrypt: 0, #pkts verify: 0
```

Che cosa funziona e che cosa no? Dove cercheresti?

<a id="v-l59-06"></a>
### V-L59-06 · scelta singola

A che cosa serve Diffie-Hellman in IKE?

- **A.** A cifrare i dati degli utenti.
- **B.** A verificare il nome utente e la password.
- **C.** A calcolare un segreto comune senza trasmetterlo.
- **D.** A comprimere i pacchetti.

<a id="v-l59-07"></a>
### V-L59-07 · vero o falso, con motivazione

«Un tunnel GRE fra due sedi basta a impedire che qualcuno su Internet legga le fatture.»

<a id="v-l59-08"></a>
### V-L59-08 · scenario

Un dipendente in trasferta riesce a navigare con il portatile, ma il suo client VPN, che usa IPsec con IKEv2, non si connette dalla rete di un albergo. Se collega lo stesso portatile all'hotspot del telefono, e quindi alla rete mobile, la VPN si connette. Qual è la spiegazione più probabile, e quale tipo di VPN eviterebbe il problema?

<a id="v-l59-09"></a>
### V-L59-09 · ripasso L53 · scelta singola

Un attaccante cambia l'IBAN in una fattura mentre viaggia. Quale proprietà ha violato?

- **A.** Disponibilità
- **B.** Riservatezza
- **C.** Autenticazione a più fattori
- **D.** Integrità

<a id="v-l59-10"></a>
### V-L59-10 · ripasso L45 · scelta singola

Perché il PAT ha difficoltà con ESP «nudo», senza NAT-T?

- **A.** Perché ESP è cifrato e il PAT traduce solo il traffico web.
- **B.** Perché il PAT distingue le conversazioni con le porte, e ESP non ne ha.
- **C.** Perché ESP usa indirizzi IPv6.
- **D.** Perché il PAT funziona solo in uscita dalla LAN.

<a id="v-l59-11"></a>
### V-L59-11 · ripasso L56 · trova l'errore

Un collega vuole rendere più severo il filtro di R1 verso Internet: su `G0/0/0`, in ingresso, al posto di `INTERNET-IN` (59.6) applica questa ACL. La VPN cade. Perché? Scrivi le righe che mancano (l'altro capo è `192.0.2.130`).

```
ip access-list extended DA-INTERNET
 10 permit tcp any any established
 20 permit icmp any any echo-reply
```

<a id="v-l59-12"></a>
### V-L59-12 · ripasso L37 · scelta singola

Su R1 la route OSPF verso la carrozzeria ha distanza 110. Con quale riga la VPN resta di **riserva**?

- **A.** `ip route 192.168.10.128 255.255.255.224 Tunnel1`
- **B.** `ip route 192.168.10.128 255.255.255.224 Tunnel1 100`
- **C.** `ip route 192.168.10.128 255.255.255.224 Tunnel1 250`
- **D.** `ip route 0.0.0.0 0.0.0.0 Tunnel1`

---

<a id="l59_s"></a>
## 59.11 Soluzioni ragionate

<a id="s-v-l59-01"></a>
### Soluzione V-L59-01

**Risposta corretta: D.**

- **A.** È l'accesso remoto.
- **B.** La VPN serve proprio a non averne bisogno.
- **C.** È la variante *clientless* delle VPN SSL/TLS.
- **D.** Corretta: il tunnel è fra i router, trasparente per i PC.

Rileggi [59.2](#l59_2).

<a id="s-v-l59-02"></a>
### Soluzione V-L59-02

**Risposte corrette: A, C, D.**

- **A.** Corretta.
- **B.** Il 51 è AH; ESP è il **50**.
- **C.** Corretta, con un HMAC come SHA-256.
- **D.** Corretta.
- **E.** 50 è un numero di **protocollo IP**, non una porta TCP.

Rileggi [59.4](#l59_4).

<a id="s-v-l59-03"></a>
### Soluzione V-L59-03

**Risposta corretta: A.**

- **A.** Corretta: il pacchetto intero finisce dentro, dietro una nuova intestazione.
- **B.** In trasporto l'intestazione originale resta in chiaro, davanti a ESP.
- **C.** È un modo della fase 1 di IKEv1.
- **D.** Anche questo è un modo della fase 1 di IKEv1.

<a id="s-v-l59-04"></a>
### Soluzione V-L59-04

**Ordine corretto: D, B, A, C.** Fase 1 (algoritmi e Diffie-Hellman, poi autenticazione), fase 2 (SA IPsec), infine i dati. Rileggi [59.5](#l59_5).

<a id="s-v-l59-05"></a>
### Soluzione V-L59-05

Le SA esistono e questo router **cifra e spedisce** (*encaps* 240), ma non riceve niente di protetto (*decaps* 0). Le cause stanno dall'altra parte o sul ritorno: il router remoto non manda le risposte nel tunnel (route di ritorno mancante o ACL non speculare), l'host di destinazione non risponde o ha il gateway sbagliato, oppure qualcosa per strada blocca ESP in quella direzione. Il passo successivo è lo stesso comando **sull'altro router**: se lì *decaps* sale, i pacchetti arrivano e il problema è nel ritorno. Rileggi [59.6](#l59_6).

<a id="s-v-l59-06"></a>
### Soluzione V-L59-06

**Risposta corretta: C.**

- **A.** I dati li cifra AES, con chiavi derivate dal segreto comune.
- **B.** Gli apparati si autenticano con PSK o certificati; gli utenti con password e MFA.
- **C.** Corretta.
- **D.** Non comprime niente.

Rileggi [59.5](#l59_5).

<a id="s-v-l59-07"></a>
### Soluzione V-L59-07

**Falso.** GRE **incapsula** ma non cifra: chi intercetta il pacchetto legge il contenuto. Serve IPsec, da solo o sopra GRE. Rileggi [59.6](#l59_6).

<a id="s-v-l59-08"></a>
### Soluzione V-L59-08

La rete dell'albergo, probabilmente, lascia passare solo il traffico web (TCP 80 e 443) e blocca **UDP 500 e 4500**, che IKE e NAT-T usano. La prova con la rete mobile esclude il portatile, le credenziali e l'apparato aziendale. Una VPN **SSL/TLS** su TCP 443 passerebbe quasi sempre. Rileggi [59.7](#l59_7).

<a id="s-v-l59-09"></a>
### Soluzione V-L59-09

**Risposta corretta: D.**

- **A.** La fattura è arrivata: il servizio c'è.
- **B.** Forse l'ha anche letta, ma il danno descritto è la **modifica**.
- **C.** È un metodo di difesa, non una proprietà dei dati.
- **D.** Corretta: il contenuto è stato modificato. L'HMAC di IPsec lo scoprirebbe.

Rileggi [53.3 in L53](L53_sicurezza_concetti.md#l53_3).

<a id="s-v-l59-10"></a>
### Soluzione V-L59-10

**Risposta corretta: B.**

- **A.** Il PAT traduce qualunque traffico con porte (e i ping, con il loro identificativo), non solo il web.
- **B.** Corretta: NAT-T rimedia mettendo ESP dentro UDP 4500, che le porte le ha.
- **C.** ESP funziona con IPv4 e con IPv6.
- **D.** Le risposte rientrano grazie alla tabella delle traduzioni.

Rileggi [45.4 in L45](L45_nat.md#l45_4).

<a id="s-v-l59-11"></a>
### Soluzione V-L59-11

Il `deny` implicito scarta IKE ed ESP, che non sono né TCP né ICMP; e in ingresso l'ACL controlla anche il traffico **diretto al router**. Mancano:

```
 30 permit udp host 192.0.2.130 any eq 500
 40 permit udp host 192.0.2.130 any eq 4500
 50 permit esp host 192.0.2.130 any
```

IOS può mostrare le porte con i nomi `isakmp` e `non500-isakmp`. La riga 40 serve solo se per strada c'è un NAT. Come destinazione, invece di `any`, è ancora meglio l'indirizzo pubblico del router. Rileggi [56.7 in L56](L56_acl_estese.md#l56_7).

<a id="s-v-l59-12"></a>
### Soluzione V-L59-12

**Risposta corretta: C.**

- **A.** Senza numero la distanza è 1: la VPN diventerebbe la strada principale.
- **B.** 100 è meno di 110: vincerebbe ancora la VPN.
- **C.** Corretta: 250 è più di 110. Entra in tabella solo se la route OSPF sparisce.
- **D.** È una route di default, con distanza 1: non è una riserva per la sola carrozzeria. Entrerebbe subito in tabella accanto alla default verso il provider, e una parte del traffico per Internet finirebbe nel tunnel, compresi forse i pacchetti ESP diretti a `192.0.2.130`.

Rileggi [37.7 in L37](L37_statiche_ipv4.md#l37_7).

---

<a id="l59_k"></a>
## 59.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L59-01 | Site-to-site o accesso remoto: chi sta ai capi del tunnel? | Due router (o firewall); un dispositivo e un router o firewall |
| K-L59-02 | ESP e AH: numeri di protocollo e differenza? | ESP 50, cifra; AH 51, non cifra |
| K-L59-03 | Modalità tunnel e trasporto? | Tunnel: tutto il pacchetto, nuova intestazione IP; trasporto: solo il contenuto |
| K-L59-04 | Con che cosa si ottengono riservatezza, integrità, autenticazione? | AES; HMAC-SHA; PSK o certificati |
| K-L59-05 | A che cosa serve Diffie-Hellman? | A calcolare un segreto comune senza trasmetterlo |
| K-L59-06 | Che cosa produce la fase 1 di IKE? E la fase 2? | Una SA IKE nei due sensi; le SA IPsec, una per direzione |
| K-L59-07 | Porte e protocolli da permettere per IPsec? | UDP 500, UDP 4500 (NAT-T), protocollo IP 50 |
| K-L59-08 | Perché GRE over IPsec? | GRE porta multicast e routing, ma non cifra; IPsec protegge |
| K-L59-09 | Perché le VPN SSL/TLS passano quasi ovunque? | Usano TCP 443, come HTTPS |
| K-L59-10 | Che cos'è lo split tunneling? | Solo il traffico per l'azienda va nel tunnel; il resto esce direttamente |

---

<a id="l59_f"></a>
## Fonti della lezione

- S. Kent, K. Seo, *Security Architecture for the Internet Protocol*, RFC 4301, 2005; RFC 4302 (AH); RFC 4303 (ESP).
- C. Kaufman e altri, *Internet Key Exchange Protocol Version 2 (IKEv2)*, RFC 7296, 2014; D. Harkins, D. Carrel, *IKE*, RFC 2409, 1998 (IKEv1, sostituito da IKEv2 già nel 2005; la RFC 9395 del 2023 lo dichiara deprecato e storico).
- A. Huttunen e altri, RFC 3948, 2005 (ESP in UDP, NAT-T); D. Farinacci e altri, *GRE*, RFC 2784, 2000.
- W. Diffie, M. Hellman, *New Directions in Cryptography*, 1976.
- Cisco, *Security and VPN Configuration Guide*, IOS XE 17.x, capitoli «IPsec Virtual Tunnel Interfaces» e «Configuring Internet Key Exchange Version 2» (VTI, proposal, policy, keyring, profile); documento di supporto 214938 (esempio IKEv2 con VTI statica e VRF, in modo trasporto, consultato il 20/12/2026).
- Cisco Networking Academy, attività *Packet Tracer* 7.1.2.4 *Configuring VPNs* (licenza, criteri IKEv1, *crypto map*, contatori), copia dell'Università Sriwijaya: <https://ccna.ilkom.unsri.ac.id/4/course/files/7.1.2.4%20Packet%20Tracer%20-%20Configuring%20VPNs%20(Optional)%20Instructions.pdf>.
- Cisco Packet Tracer, guida in linea, comandi dei router: *Cisco IOS 15 Supported Commands: Routers*, <https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm>; elenco dei comandi del 1941 con licenza di sicurezza, <https://tutorials.ptnetacad.net/help/default/commandReference/1900_universal_security_15.1.html> (c'è la *crypto map*; mancano IKEv2, le VTI e `clear crypto`).
- Cisco, programma ufficiale dell'esame 200-301 v2.0, obiettivo 4.5.

Gli algoritmi «superati» e «consigliati» riflettono le raccomandazioni di Cisco e del NIST al momento della stesura e cambiano nel tempo. Gli output sono ricostruiti sul formato di IOS XE e accorciati. Gli indirizzi della seconda linea della carrozzeria sono di documentazione.

---

[← Lezione 58 · DHCP snooping, DAI e RA guard](L58_snooping_dai.md) · [Indice](../README.md#indice) · [Lezione 60 · Hypervisor, VM e container →](L60_virtualizzazione.md)
