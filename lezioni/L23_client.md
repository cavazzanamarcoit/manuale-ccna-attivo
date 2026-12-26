<a id="l23"></a>
# Lezione 23 · Il client: configurare e controllare

*Parte III · Indirizzi e destinazioni*

| | |
| --- | --- |
| **Durata** | Circa due ore. La pausa naturale è dopo il paragrafo 23.4. È una lezione di sintesi: molti pezzi li conosci già. |
| **Ti serve** | Quaderno, il terminale del tuo computer e, se puoi, un secondo computer con un altro sistema operativo. |
| **Prima di questa lezione** | Tutta la Parte III: in particolare [L13](L13_ipv4.md) (indirizzo, maschera, gateway), [L19](L19_ipv6_prefissi.md) (SLAAC), [L20](L20_arp.md) (ARP) e [L21](L21_icmp_ping_traceroute.md) (ping). |
| **Esame CCNA v2.0** | 1.6: configurare e verificare i parametri IP dei client Windows, macOS e Linux. Ripassa 1.3 e 1.4. |

**Alla fine di questa lezione saprai:**

1. elencare i **parametri di rete** di un client e dire da dove arrivano (a mano, DHCP, SLAAC);
2. leggere i parametri su **Windows**, **macOS** e **Linux**, nell'interfaccia grafica e dal terminale;
3. configurare un indirizzo **statico** sui tre sistemi, e decidere quando conviene;
4. seguire una **scaletta di controllo** che parte dai parametri e arriva al ping, per trovare l'errore di un client;
5. riconoscere a colpo d'occhio gli errori tipici: gateway fuori rete, maschera sbagliata, DNS sbagliato, indirizzo duplicato, indirizzo `169.254`.

---

<a id="l23_1"></a>
## 23.1 Il caso di oggi: tre client, tre errori

Lo **Studio Ferri**, lo studio di commercialisti che hai conosciuto in L14, ha la rete `192.168.1.0/24`. Il modem-router è `192.168.1.1`: fa da gateway, da server DNS e da server DHCP, e assegna gli indirizzi da `.100` a `.199`. La multifunzione grande del corridoio sta a `192.168.1.230`, scritto a mano.

Un lunedì, tre persone si lamentano.

- **La segretaria** (PC Windows): «Da stamattina ogni tanto mi compare un avviso di conflitto di indirizzi, e la stampante dell'ingresso a volte non stampa». Dopo il guasto di L14, qualcuno le ha scritto l'indirizzo a mano, «così non ha più problemi».
- **La titolare** (Mac): «Internet va, la posta va, ma la multifunzione del corridoio non stampa più dal mio Mac. Dagli altri computer sì».
- **Il tirocinante** (portatile Linux): «Internet non va. Però se scrivo `ping 1.1.1.1` risponde».

Tre client, tre sistemi diversi, tre sintomi diversi. Alla fine della lezione avrai una scaletta che li risolve tutti e tre, e che userai per il resto della tua vita professionale.

<a id="l23_p"></a>
### Prova a indovinare

<a id="p-l23-01"></a>
**Prova a indovinare · P-L23-01** · *previsione*

Il portatile del tirocinante risponde a `ping 1.1.1.1` ma non apre nessun sito. Qual è il parametro più probabilmente sbagliato?

- **A.** L'indirizzo IP.
- **B.** La maschera.
- **C.** Il gateway.
- **D.** Il server DNS.

<a id="p-l23-02"></a>
**Prova a indovinare · P-L23-02** · *previsione*

Su un Mac, il terminale mostra `netmask 0xffffff80`. Che maschera è?

- **A.** 255.255.255.0
- **B.** 255.255.255.128
- **C.** 255.255.128.0
- **D.** Non è una maschera: è un indirizzo MAC.

Le risposte arriveranno nei paragrafi 23.4 e 23.5.

<a id="l23_r"></a>
### Cosa ti serve già sapere

<a id="r-l23-01"></a>
**Controllo lampo · R-L23-01**

Un client ha `192.168.1.60/25` e gateway `192.168.1.1`. Il gateway è nella sua rete? E `192.168.1.230`?

<details>
<summary>Riscontro</summary>

`/25` → rete `192.168.1.0/25`, host da `.1` a `.126`. Il gateway `.1` **sì**; `.230` **no**, è nell'altra metà (`192.168.1.128/25`). Rileggi [15.6 in L15](L15_subnetting_1.md#l15_6).

</details>

<a id="r-l23-02"></a>
**Controllo lampo · R-L23-02**

Che cosa vuol dire un indirizzo `169.254.x.x` su un client?

<details>
<summary>Riscontro</summary>

Che il client **non ha ricevuto risposta dal DHCP** e si è dato da solo un indirizzo link-local IPv4: parla solo con i vicini nella stessa situazione. Rileggi [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

</details>

---

<a id="l23_2"></a>
## 23.2 I parametri di un client, in una tabella

Tutto ciò che hai imparato nella Parte III, visto dal lato del computer, si riduce a una manciata di parametri.

<a id="t-l23-01"></a>
**Tabella 23.1 · T-L23-01** · i parametri di rete di un client

| Parametro | A che cosa serve | Da dove arriva, di solito | Lezione |
| --- | --- | --- | --- |
| **Indirizzo IPv4** | chi sono nella rete | DHCP (L43), oppure a mano | L13 |
| **Maschera** (prefisso) | quali destinazioni sono vicine | insieme all'indirizzo | L13, L15 |
| **Gateway predefinito** | a chi consegnare per uscire dalla rete | DHCP, oppure a mano | L13 |
| **Server DNS** | chi traduce i nomi in indirizzi | DHCP, oppure a mano | L44 |
| **Indirizzi IPv6** (globale, temporaneo, link-local) | chi sono in IPv6 | SLAAC o DHCPv6; il link-local da solo | L18, L19 |
| **Gateway IPv6** | a chi consegnare in IPv6 | l'annuncio del router (RA): un link-local; più di rado, a mano | L19 |
| **MAC** | chi sono sul cavo o sul Wi-Fi | la scheda (o casuale, per la privacy) | L11 |

**Dinamico o statico?** Quasi tutti i client usano **DHCP** (e SLAAC per IPv6): niente da scrivere, niente da sbagliare, e quando la rete cambia basta cambiare il server. L'indirizzo **statico** si riserva a ciò che deve essere sempre allo stesso posto: server, stampanti, apparati di rete. E anche lì, molti preferiscono una **prenotazione** sul server DHCP (L43): l'indirizzo è sempre lo stesso, ma è scritto in un solo posto.

Ogni parametro scritto a mano è un'occasione di errore. I tre casi di oggi sono tutti **configurazioni manuali** sbagliate.

---

<a id="l23_3"></a>
## 23.3 Windows: leggere e configurare

**Dal terminale.** Il comando principale è `ipconfig /all`. Ecco l'output, abbreviato, del PC di Marta nell'officina.

```
Scheda Ethernet Ethernet:

   Suffisso DNS specifico per connessione:
   Descrizione . . . . . . . . . . . . . : Intel(R) Ethernet Connection
   Indirizzo fisico. . . . . . . . . . . : 00-1A-2B-3C-4D-5E               ①
   DHCP abilitato. . . . . . . . . . . . : Sì                              ②
   Configurazione automatica abilitata   : Sì
   Indirizzo IPv6 . . . . . . . . . . . . : 2001:db8:4f2a:1010:91c4:7e2:3b5a:c08d(Preferenziale)   ③
   Indirizzo IPv6 temporaneo. . . . . . . : 2001:db8:4f2a:1010:5d1e:a02f:9c33:417b(Preferenziale)
   Indirizzo IPv6 locale rispetto al collegamento : fe80::91c4:7e2:3b5a:c08d%12(Preferenziale)
   Indirizzo IPv4. . . . . . . . . . . . : 192.168.10.23(Preferenziale)    ④
   Subnet mask . . . . . . . . . . . . . : 255.255.255.0
   Lease ottenuto. . . . . . . . . . . . : lunedì 14 dicembre 2026 08:02:11
   Scadenza lease. . . . . . . . . . . . : martedì 15 dicembre 2026 08:02:11
   Gateway predefinito . . . . . . . . . : fe80::1%12                      ⑤
                                           192.168.10.1
   Server DHCP . . . . . . . . . . . . . : 192.168.10.1                    ⑥
   Server DNS . . . . . . . . . . . . . . : 192.168.10.1                   ⑦
```

Come si legge:

- ① il **MAC**, scritto con i trattini alla maniera di Windows (L11);
- ② **DHCP abilitato: Sì**: indirizzo, maschera e gateway arrivano dal server, e di solito anche il DNS. Il DNS però si può scrivere a mano lasciando il resto in DHCP, e questa riga non lo dice. Se fosse **No**, sarebbero tutti scritti a mano;
- ③ i tre indirizzi IPv6 di L18: globale stabile, **temporaneo**, **link-local** con l'indice di zona `%12`;
- ④ indirizzo e maschera IPv4. «Preferenziale» vuol dire valido e in uso; «Duplicato» segnala un conflitto, e l'indirizzo non viene usato; «Tentativo» vuol dire che Windows sta ancora controllando che l'indirizzo sia unico: è normale per qualche istante, sospetto solo se resta;
- ⑤ **due gateway**: quello IPv6 è il **link-local** della scatoletta (L19), quello IPv4 è `192.168.10.1`;
- ⑥ chi ha dato l'indirizzo, e ⑦ chi traduce i nomi. Qui è sempre la scatoletta.

Altri comandi utili: `ipconfig` (senza `/all`, solo l'essenziale), `ipconfig /release` e `ipconfig /renew` (restituire e richiedere l'indirizzo al DHCP), `route print` (la tabella di routing del PC), `Get-NetIPConfiguration` in PowerShell.

**Dall'interfaccia grafica** (Windows 11): *Impostazioni → Rete e Internet → Ethernet* (o *Wi-Fi* e poi la rete) → in basso trovi i parametri. Per configurarli a mano: **Assegnazione IP → Modifica → Manuale**, attiva **IPv4**, compila indirizzo, lunghezza del prefisso (o maschera), gateway, DNS preferito. Lo stesso per il DNS: **Assegnazione server DNS → Modifica**.

> **Attenzione.** Le etichette esatte cambiano fra le versioni di Windows e fra le lingue. Il significato resta: cerca indirizzo, maschera o prefisso, gateway, DNS.

<a id="q-l23-01"></a>
**Ferma e prova · Q-L23-01** · *scelta singola*

In `ipconfig /all` leggi «DHCP abilitato: No» e «Server DNS: 8.8.8.8». Che cosa ne deduci?

- **A.** Il PC ha ricevuto il DNS dal DHCP.
- **B.** Indirizzo e parametri sono scritti a mano, DNS compreso.
- **C.** Il PC non ha indirizzo.
- **D.** Il DNS è sbagliato, perché non è nella rete locale.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Con il DHCP disabilitato, niente arriva dal DHCP.
- **B.** Corretta: configurazione statica.
- **C.** «DHCP abilitato: No» non dice che manca l'indirizzo: dice che è scritto a mano.
- **D.** Un server DNS può stare ovunque, anche su Internet: non deve essere nella rete locale.

</details>

---

<a id="l23_4"></a>
## 23.4 Linux: leggere e configurare

**Dal terminale.** I comandi moderni sono quelli della famiglia `ip`. Ecco la stazione di diagnosi dell'officina, che usa Linux.

```
$ ip addr show enp3s0
2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    link/ether 3c:52:82:6a:19:e4 brd ff:ff:ff:ff:ff:ff                    ①
    inet 192.168.10.40/24 brd 192.168.10.255 scope global noprefixroute enp3s0   ②
    inet6 2001:db8:4f2a:1010:7a1d:44c0:2b9e:51f3/64 scope global dynamic mngtmpaddr   ③
    inet6 fe80::e1b7:9a02:3c4d:6f10/64 scope link

$ ip route
default via 192.168.10.1 dev enp3s0 proto static metric 100              ④
192.168.10.0/24 dev enp3s0 proto kernel scope link src 192.168.10.40 metric 100   ⑤

$ resolvectl status enp3s0
Link 2 (enp3s0)
    Current Scopes: DNS
Current DNS Server: 192.168.1.1                                           ⑥
       DNS Servers: 192.168.1.1
```

Come si legge:

- ① il **MAC** (`link/ether`);
- ② indirizzo e **prefisso** insieme, `/24`; `brd` è il broadcast. Manca la parola `dynamic`: l'indirizzo è **statico**;
- ③ un globale IPv6 ottenuto con SLAAC (`dynamic`) e il link-local (`scope link`);
- ④ la riga **`default via`** è il **gateway**: `192.168.10.1`, scritto a mano (`proto static`; con il DHCP sarebbe `proto dhcp`);
- ⑤ la rete **locale**: tutto ciò che sta in `192.168.10.0/24` si consegna direttamente. È la decisione di L13, scritta come una riga di tabella;
- ⑥ il **server DNS**: `192.168.1.1`. Ma la rete dell'officina è `192.168.10.0/24`!

È un residuo della stessa configurazione sbagliata di L13: il fornitore aveva scritto a mano gateway **e** DNS di un'altra installazione. Il tecnico aveva corretto il gateway; il DNS è rimasto. Nessuno se n'era accorto perché il programma di diagnosi contatta il server degli aggiornamenti direttamente per **indirizzo IP**, senza usare i nomi. Il guaio salta fuori il giorno in cui qualcuno prova ad aprire un sito dal browser della stazione: nessun nome viene tradotto. Lo segnali al tecnico, che lo corregge in `192.168.10.1`.

**Altri comandi:** `ip -4 addr` e `ip -6 addr` (solo IPv4 o solo IPv6), `ip neigh` (tabella ARP e dei vicini, L20), `nmcli device show` (riassunto di NetworkManager, con i DNS), `cat /etc/resolv.conf` (su molti sistemi mostra `127.0.0.53`: è un intermediario locale, il server vero si legge con `resolvectl`). Il vecchio `ifconfig` esiste ancora su alcuni sistemi, ma è deprecato.

**Configurare.** Nelle distribuzioni con desktop: *Impostazioni → Rete → (ingranaggio della connessione) → IPv4 → Manuale*. Dal terminale, con NetworkManager:

```
nmcli connection modify "Connessione cablata 1" ipv4.method manual \
    ipv4.addresses 192.168.10.40/24 ipv4.gateway 192.168.10.1 ipv4.dns 192.168.10.1
nmcli connection up "Connessione cablata 1"
```

Il nome della connessione si legge con `nmcli connection show`. Altri sistemi usano file di configurazione diversi (Netplan su Ubuntu Server, per esempio): il principio è lo stesso.

Ecco la risposta a **P-L23-01**: è la **D**. Se `ping 1.1.1.1` risponde, l'indirizzo (**A**), la maschera (**B**) e il gateway (**C**) funzionano abbastanza da arrivare su Internet. Ciò che manca è la traduzione dei **nomi**: il **DNS**. È la scala di CG-L21-01: ogni gradino che funziona esclude un pezzo del problema.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi a voce: in `ip route`, quale riga è il gateway? In `ipconfig /all`, da che cosa capisci se l'indirizzo è statico?

---

<a id="l23_5"></a>
## 23.5 macOS: leggere e configurare

**Dall'interfaccia grafica:** *Impostazioni di Sistema → Rete → (Wi-Fi o Ethernet) → Dettagli → TCP/IP* mostra indirizzo, maschera e router (il gateway); la scheda **DNS** mostra i server. Per configurare a mano: in **Configura IPv4** scegli **Manualmente** (o **Manuale**: la guida di Apple usa tutte e due le parole).

**Dal terminale.** macOS ha comandi di famiglie diverse.

```
$ networksetup -getinfo "Wi-Fi"
Manual Configuration                                                      ①
IP address: 192.168.1.60
Subnet mask: 255.255.255.128                                              ②
Router: 192.168.1.1
IPv6: Automatic
IPv6 IP address: none
IPv6 Router: none
Wi-Fi ID: 8c:85:90:1a:7f:22

$ ifconfig en0
en0: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
	ether 8c:85:90:1a:7f:22
	inet6 fe80::1c3a:5b9e:d204:7a61%en0 prefixlen 64 secured scopeid 0xb
	inet 192.168.1.60 netmask 0xffffff80 broadcast 192.168.1.127            ③
	status: active
```

Come si legge:

- ① **Manual Configuration**: indirizzo scritto a mano (con il DHCP sarebbe *DHCP Configuration*);
- ② la maschera in forma decimale;
- ③ la **stessa** maschera, scritta da `ifconfig` in **esadecimale**: `0xffffff80`.

Ecco la risposta a **P-L23-02**: è la **B**. `ff` = 255, e `80` in esadecimale vale 8 × 16 = **128** (L05): `0xffffff80` = **255.255.255.128**, cioè `/25`. Non è 255.255.255.0 (**A**, sarebbe `0xffffff00`) né 255.255.128.0 (**C**, `0xffff8000`). Non è un MAC (**D**): il MAC sta sulla riga `ether` e ha sei byte, non quattro.

Altri comandi: `ipconfig getifaddr en0` (solo l'indirizzo, L13), `netstat -rn -f inet` (la riga `default` è il gateway), `scutil --dns` (i server DNS), `arp -a` (L20). Per configurare dal terminale: `networksetup -setmanual "Wi-Fi" 192.168.1.60 255.255.255.0 192.168.1.1` e `networksetup -setdhcp "Wi-Fi"` per tornare al DHCP.

<a id="t-l23-02"></a>
**Tabella 23.2 · T-L23-02** · i comandi per sistema

| Che cosa | Windows | macOS | Linux |
| --- | --- | --- | --- |
| Il quadro generale | `ipconfig /all` (anche i DNS) | `networksetup -getinfo "Wi-Fi"` (senza i DNS) | `ip addr` + `ip route` (senza i DNS) |
| Indirizzo e maschera | `ipconfig` | `ifconfig en0` (maschera in esadecimale) | `ip -4 addr` (prefisso con la barra) |
| Gateway | `ipconfig` | `netstat -rn -f inet` (`default`) | `ip route` (`default via`) |
| DNS | `ipconfig /all` | `scutil --dns` | `resolvectl status` |
| Tabella ARP / vicini | `arp -a` | `arp -a`, `ndp -a` | `ip neigh` |
| Rinnovare il DHCP | `ipconfig /release`, `/renew` | *Rinnova lease DHCP* nei dettagli della rete | `nmcli connection up …` |

---

<a id="l23_6"></a>
## 23.6 La scaletta di controllo

Quando un client «non va», non si tira a indovinare. Si segue una scaletta, sempre la stessa, **dai parametri al ping**.

<a id="es-l23-01"></a>
**Esempio svolto · ES-L23-01** · la scaletta

1. **Leggi i parametri** (T-L23-02) e scrivili.
2. **Controlla l'indirizzo.** È `169.254.x.x`? → il DHCP non ha risposto: cavo, Wi-Fi, server DHCP (L14). È nella rete giusta? È unico (nessun avviso di conflitto)?
3. **Controlla la maschera.** È quella della rete? Una maschera sbagliata rende «remote» destinazioni vicine, o «vicine» destinazioni remote.
4. **Controlla il gateway.** È nella rete del client (AND, L13)? È l'indirizzo giusto?
5. **Controlla il DNS.** È un server che esiste e risponde?
6. **Prova, dal vicino al lontano** (L21): `ping` al gateway, `ping` a un IP su Internet, `ping` a un nome.
7. **Confronta** con un client che funziona: cosa c'è di diverso?

**Il ragionamento in breve:** prima si legge, poi si ragiona sui numeri, poi si prova. Spesso l'errore si vede al passo 2, 3 o 4, prima ancora di lanciare un ping.

<a id="cg-l23-01"></a>
**Caso guidato · CG-L23-01** · il Mac della titolare

Il Mac della titolare ha i parametri di 23.5: `192.168.1.60`, maschera 255.255.255.128, router `192.168.1.1`. La multifunzione è `192.168.1.230`. Segui la scaletta e completa.

1. Indirizzo: nella rete giusta? **____** (lo studio usa `192.168.1.0/24`).
2. Maschera: `/25` invece di **____**. Con `/25`, la rete del Mac è **____**, da `.1` a **____**.
3. Gateway `.1`: nella rete del Mac? **____**. Per questo Internet e la posta **____**.
4. La multifunzione `.230`, per il Mac, è **____**: il Mac manda i pacchetti al **____**, invece di consegnarli direttamente.
5. Correzione: **____**.

<details>
<summary>Riscontro</summary>

1. **Sì**: `.60` sta in `192.168.1.0/24`. (È fuori dall'intervallo del DHCP, `.100`–`.199`, quindi non rischia conflitti: bene.)
2. `/25` invece di **`/24`**. Rete del Mac: **`192.168.1.0/25`**, da `.1` a **`.126`**.
3. Gateway: **sì**, `.1` è nella metà del Mac. Per questo Internet e la posta **funzionano**.
4. La multifunzione `.230`, per il Mac, è **remota**: il Mac manda i pacchetti al **gateway**. Il modem-router riceve un pacchetto per la sua stessa rete e, a seconda del modello, lo scarta oppure lo rimanda indietro sulla stessa rete, a volte avvisando il Mac con un Redirect (L21): la stampa non arriva, o arriva a fatica.
5. Correzione: maschera **255.255.255.0**. Meglio ancora, se il Mac non deve avere un indirizzo fisso: **DHCP**.

Perché proprio oggi? La multifunzione è stata spostata venerdì da `.90` a `.230` per far posto a un nuovo apparecchio. Con la maschera sbagliata, `.90` era nella metà del Mac; `.230` no. L'errore c'era da anni, invisibile.

</details>

<a id="ct-l23-01"></a>
**Caso tuo · CT-L23-01** · la segretaria e il tirocinante

Usa la scaletta per gli altri due client dello Studio Ferri. Per ciascuno: quale passo trova l'errore, qual è l'errore, quale correzione proponi.

**La segretaria** (Windows). `ipconfig /all`:

```
   DHCP abilitato. . . . . . . . . . . . : No
   Indirizzo IPv4. . . . . . . . . . . . : 192.168.1.120(Preferenziale)
   Subnet mask . . . . . . . . . . . . . : 255.255.255.0
   Gateway predefinito . . . . . . . . . : 192.168.1.1
   Server DNS . . . . . . . . . . . . . . : 192.168.1.1
```

**Il tirocinante** (Linux). `ip route` e `resolvectl status`:

```
default via 192.168.1.1 dev wlp2s0 proto dhcp metric 600
192.168.1.0/24 dev wlp2s0 proto kernel scope link src 192.168.1.143 metric 600
...
Current DNS Server: 10.20.0.53
       DNS Servers: 10.20.0.53
```

<details>
<summary>Soluzione</summary>

**La segretaria.** Passo **2**: l'indirizzo è unico? Qui `ipconfig` dice «Preferenziale», ma non basta a escludere un conflitto: vuol dire che il controllo fatto **prima** di usare l'indirizzo non ha trovato nessuno, perché in quel momento l'altro dispositivo era ancora spento. L'indizio buono è l'avviso, comparso dopo. L'indirizzo è scritto a mano (`DHCP abilitato: No`) e sta **dentro** l'intervallo del DHCP (`.100`–`.199`): da stamattina il modem-router ha assegnato `.120` anche a un altro dispositivo, che risponde alle richieste ARP per lo stesso indirizzo (L20). **Correzione:** rimettere il PC in **DHCP**; oppure, se deve avere un indirizzo fisso, sceglierne uno **fuori** dall'intervallo del DHCP (per esempio `.20`, se libero) o fare una **prenotazione** sul modem-router.

**Il tirocinante.** Indirizzo, maschera e gateway arrivano dal DHCP e sono giusti (`proto dhcp`, `.143`, `/24`, `default via 192.168.1.1`). Il passo **5** trova l'errore: il **DNS** è `10.20.0.53`, il server dell'università, scritto a mano nelle impostazioni della connessione Wi-Fi, con il DNS automatico disattivato: per questo quello del DHCP non compare nell'elenco. Fuori dall'università non è raggiungibile: `ping 1.1.1.1` va, i nomi no. **Correzione:** togliere il DNS manuale e riattivare quello automatico, che arriva dal DHCP (`192.168.1.1`); oppure, se gli serve all'università, configurarlo solo per la connessione dell'università.

Una buona risposta indica il **passo** della scaletta, non solo la soluzione: il metodo vale più del singolo caso.

</details>

---

<a id="l23_7"></a>
## 23.7 IPv6 sul client: che cosa controllare

Per IPv6 la scaletta è la stessa, con tre attenzioni.

1. **Ci sono indirizzi globali?** Se il client ha solo il **link-local** (`fe80::`), non ha ricevuto annunci del router con un prefisso: il router non annuncia, o IPv6 non è attivo sulla rete. È l'equivalente IPv6 del `169.254`.
2. **C'è un gateway IPv6?** Di solito arriva dall'annuncio del router ed è il suo **link-local** (`fe80::…`, L19). Se invece è scritto a mano, può essere anche l'indirizzo globale del router nella stessa rete. Se manca, il client parla IPv6 solo con i vicini.
3. **Prova:** `ping -6` (Windows e Linux) o `ping6` (macOS) verso il gateway e verso un indirizzo IPv6 su Internet. Per il gateway link-local serve l'indice di zona: un numero su Windows (`ping -6 fe80::1%12`), il nome dell'interfaccia su Linux e macOS (`ping -6 fe80::1%enp3s0`, `ping6 fe80::1%en0`).

Configurare IPv6 a mano su un client è raro: quasi sempre basta SLAAC. Su Windows è nelle stesse finestre di IPv4 (attiva **IPv6** in *Assegnazione IP → Manuale*); su macOS, *Configura IPv6 → Manualmente* (o *Manuale*); su Linux, `ipv6.method manual` con `nmcli`.

---

<a id="l23_8"></a>
## 23.8 Il tuo computer, dall'inizio alla fine

<a id="a-l23-01"></a>
**Attività · A-L23-01** · la scheda del tuo client

Compila sul quaderno questa scheda per il tuo computer, usando i comandi di T-L23-02. Se puoi, ripetila su un secondo sistema (un altro computer, un telefono nelle impostazioni del Wi-Fi).

| Parametro | Valore | Statico o dinamico? | Corretto? Perché? |
| --- | --- | --- | --- |
| MAC | | | |
| Indirizzo IPv4 e prefisso | | | |
| Rete (AND) e broadcast | | | |
| Gateway IPv4 (nella rete?) | | | |
| Server DNS | | | |
| Indirizzi IPv6 (quanti, di che tipo) | | | |
| Gateway IPv6 | | | |

Poi esegui il passo 6 della scaletta (ping al gateway, a `1.1.1.1`, a un nome) e annota gli esiti.

<details>
<summary>Che cosa aspettarsi</summary>

In una rete domestica tipica: indirizzo privato (L14) dinamico, `/24`, gateway `.1` o `.254` nella stessa rete, DNS uguale al gateway (il modem-router fa da intermediario) oppure quello del provider. Se il provider offre IPv6: uno o due globali (stabile e temporaneo), un link-local, gateway `fe80::…`. Se trovi qualcosa che non torna, non cambiarlo subito: scrivilo, ragiona con la scaletta e, se è la rete di casa, confrontati con chi la gestisce.

</details>

<a id="a-l23-02"></a>
**Attività · A-L23-02** · i tre errori in Packet Tracer

1. Apri `L02_primo_lab.pkt`. Aggiungi un **router** (per esempio un 2911) collegato allo switch; sulla sua interfaccia collegata, dalla scheda *Config*, imposta `192.168.1.1/24` e attivala (*Port Status: On*). Per ora ti basta che risponda al ping: la configurazione dei router arriva nella Parte V.
2. Su PC0 e su PC1, *Desktop → IP Configuration*, imposta gateway `192.168.1.1` e DNS `192.168.1.1`. Da tutti e due prova `ping 192.168.1.1`.
3. Introduci, **uno alla volta**, tre errori tipici su PC1 e prova ogni volta il ping verso il router e verso PC0:
   - maschera `255.255.255.128` con indirizzo `192.168.1.200`;
   - gateway `192.168.2.1`;
   - stesso indirizzo di PC0.
4. Per ciascuno, prevedi prima l'esito, poi verifica. Se Packet Tracer rifiuta uno dei valori, fermati alla previsione. Rimetti tutto a posto alla fine.

<details>
<summary>Che cosa aspettarsi</summary>

- Maschera `/25` con `.200`: PC1 è in `192.168.1.128/25`. Il router `.1` e PC0 `.10` sono per lui **remoti**, e il gateway `.1` non è nella sua rete: con questi parametri **non c'è una strada valida** verso nessuno dei due, e i ping di regola falliscono. Se uno riesce, è perché il sistema ha cercato lo stesso il gateway con ARP: la configurazione resta sbagliata. (Con un indirizzo nella metà bassa, per esempio `.100`, i ping riuscirebbero: è la situazione del Mac dello studio.)
- Gateway `192.168.2.1`: i ping verso router e PC0 **riescono**, perché sono **locali** e il gateway non serve. Il guasto si vedrebbe solo verso un'altra rete: è la stazione di diagnosi di L13.
- Indirizzo duplicato: Packet Tracer può segnalare il conflitto. Il ping verso PC0 **non prova niente**: quell'indirizzo ora è anche di PC1, che risponde a sé stesso. Il ping verso il router può dare risultati **instabili**, perché due dispositivi con MAC diversi si presentano al router con lo stesso IP.

</details>

---

<a id="l23_9"></a>
## 23.9 Spiegalo con parole tue

<a id="e-l23-01"></a>
**Spiegalo con parole tue · E-L23-01** · *risposta aperta*

Spiega alla titolare dello Studio Ferri, in 5–7 righe, perché il suo Mac andava su Internet ma non stampava sulla multifunzione, e perché l'errore si è visto solo dopo lo spostamento della multifunzione. Usa le parole maschera, vicino e gateway.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che la **maschera** decide quali indirizzi sono **vicini**;
- spiega che con la maschera sbagliata il Mac considerava «lontana» la multifunzione e mandava le stampe al **gateway**, che non le consegnava;
- spiega che prima la multifunzione cadeva nella parte che il Mac considerava vicina, e quindi l'errore non si vedeva.

**Esempio:** «La maschera dice al Mac quali indirizzi sono vicini, da raggiungere direttamente. Qualcuno, anni fa, gliel'ha impostata per una rete grande la metà di quella vera. Internet funzionava, perché per Internet il Mac passa comunque dal gateway, il modem. La multifunzione invece è vicina, ma da venerdì ha un indirizzo che cade nella metà che il Mac crede lontana: così il Mac mandava le stampe al modem, che non le consegnava. Prima la multifunzione stava nella metà giusta e l'errore restava nascosto. Ho rimesso il Mac in automatico, e ora stampa.»

</details>

---

<a id="l23_r2"></a>
## Riepilogo

- Parametri di un client: **indirizzo e maschera**, **gateway**, **DNS**, **indirizzi IPv6** e **gateway IPv6** (di solito un link-local), **MAC**. Di solito arrivano da **DHCP** e **SLAAC**; lo **statico** è per server, stampanti, apparati, meglio se fuori dall'intervallo del DHCP o con una prenotazione.
- **Windows:** `ipconfig /all` (DHCP abilitato, indirizzi, «Preferenziale» o «Duplicato», gateway, DNS); `ipconfig /release` e `/renew`; *Impostazioni → Rete e Internet*.
- **Linux:** `ip addr` (prefisso con la barra, `dynamic`), `ip route` (`default via` = gateway), `resolvectl status` (DNS), `nmcli`.
- **macOS:** `networksetup -getinfo`, `ifconfig` (maschera in **esadecimale**: `0xffffff80` = /25), `netstat -rn`, `scutil --dns`; *Impostazioni di Sistema → Rete*.
- **Scaletta:** leggi i parametri → indirizzo (169.254? duplicato?) → maschera → gateway nella rete? → DNS → ping dal vicino al lontano → confronta.
- Sintomi tipici: **solo locale** = gateway; **ping a IP sì, nomi no** = DNS; **alcuni vicini no** = maschera; **avviso di conflitto** = duplicato; **169.254** = DHCP non raggiunto; **solo `fe80::`** = nessun annuncio del router.

---

<a id="l23_v"></a>
## 23.10 Verifica della lezione

Dieci domande; le ultime tre ripassano L19, L20 e L22. Annota la sicurezza, poi controlla nel paragrafo 23.11.

<a id="v-l23-01"></a>
### V-L23-01 · scelta singola

In `ip route` su Linux leggi `default via 10.0.0.254 dev eth0 proto dhcp`. Che cosa ti dice?

- **A.** Che l'indirizzo del PC è 10.0.0.254.
- **B.** Che il gateway è 10.0.0.254 ed è arrivato dal DHCP.
- **C.** Che il server DNS è 10.0.0.254.
- **D.** Che la rete locale è 10.0.0.254/32.

<a id="v-l23-02"></a>
### V-L23-02 · calcolo

`ifconfig` su un Mac mostra `inet 172.16.40.9 netmask 0xfffff000`. Scrivi la maschera in decimale, il prefisso e la rete.

<a id="v-l23-03"></a>
### V-L23-03 · scenario

Un PC Windows ha `169.254.88.14`, maschera 255.255.0.0, nessun gateway. Che cosa è successo, e quali sono i primi due controlli da fare?

<a id="v-l23-04"></a>
### V-L23-04 · riordino

Metti in ordine i passi della scaletta di controllo.

- **A.** Controllare che il gateway sia nella rete del client.
- **B.** Fare ping dal vicino al lontano.
- **C.** Leggere e annotare i parametri.
- **D.** Controllare il server DNS.
- **E.** Controllare indirizzo e maschera.

<a id="v-l23-05"></a>
### V-L23-05 · vero o falso, con motivazione

«Un server DNS configurato su un client deve sempre trovarsi nella stessa rete del client.»

<a id="v-l23-06"></a>
### V-L23-06 · abbinamento

Abbina il sintomo al parametro più probabilmente sbagliato.

| Sintomo | Parametro |
| --- | --- |
| 1. Tutti i dispositivi locali rispondono, Internet no | a. DNS |
| 2. `ping 1.1.1.1` sì, `ping www.esempio.it` no | b. Indirizzo duplicato |
| 3. Avviso di conflitto, connessione instabile | c. Gateway |
| 4. Alcuni dispositivi della stessa rete rispondono, altri no | d. Maschera |

<a id="v-l23-07"></a>
### V-L23-07 · risposta aperta

Perché, per una stampante con indirizzo fisso, conviene scegliere un indirizzo fuori dall'intervallo del DHCP o usare una prenotazione?

<a id="v-l23-08"></a>
### V-L23-08 · ripasso L22 · scelta singola

`netstat -an` mostra una riga TCP `192.168.1.143:52011  203.0.113.80:443  ESTABLISHED`. Che cosa rappresenta?

- **A.** Un server web sul PC, in ascolto sulla porta 52011.
- **B.** Una connessione aperta dal PC verso un server HTTPS, con porta di origine temporanea 52011.
- **C.** Un datagramma UDP verso la porta 443.
- **D.** Una connessione chiusa.

<a id="v-l23-09"></a>
### V-L23-09 · ripasso L20 · scenario

Dopo aver corretto la maschera del Mac della titolare, la prima stampa sulla multifunzione è preceduta da un messaggio ARP. Per quale IP chiede, e perché prima non lo chiedeva?

<a id="v-l23-10"></a>
### V-L23-10 · ripasso L19 · scelta singola

Un client ha solo l'indirizzo IPv6 `fe80::5a1:22ff:fe33:4455` e nessun gateway IPv6. Che cosa è più probabile?

- **A.** Che nessun router stia mandando annunci (RA) con un prefisso.
- **B.** Che il server DHCPv4 sia spento.
- **C.** Che il MAC sia duplicato.
- **D.** Che tutto sia normale: IPv6 usa solo link-local.

---

<a id="l23_s"></a>
## 23.11 Soluzioni ragionate

<a id="s-v-l23-01"></a>
### Soluzione V-L23-01

**Risposta corretta: B.**

- **A.** L'indirizzo del PC si legge in `ip addr` (o nella riga della rete locale, dopo `src`).
- **B.** Corretta: `default via` è il gateway; `proto dhcp` dice che è arrivato dal DHCP.
- **C.** Il DNS si legge con `resolvectl`.
- **D.** `default` vuol dire «tutto ciò che non è in un'altra riga».

<a id="s-v-l23-02"></a>
### Soluzione V-L23-02

`ff.ff.f0.00` → 255.255.**240**.0 (`f0` = 15 × 16 = 240), prefisso **/20**. Rete: 40 AND 240 = **32** → **`172.16.32.0/20`** (il blocco è di 16 nel terzo ottetto: 32, 48…). Rileggi [16.5 in L16](L16_subnetting_2.md#l16_5).

<a id="s-v-l23-03"></a>
### Soluzione V-L23-03

Il PC **non ha ricevuto risposta dal DHCP** e si è dato un indirizzo link-local IPv4. Primi controlli: **il collegamento** (cavo inserito, spie della porta accese, o Wi-Fi connesso alla rete giusta) e **il server DHCP** (gli altri client hanno un indirizzo? Il modem-router è acceso?). Poi `ipconfig /renew`.

<a id="s-v-l23-04"></a>
### Soluzione V-L23-04

**Ordine corretto: C, E, A, D, B.**

<a id="s-v-l23-05"></a>
### Soluzione V-L23-05

**Falso.** Il DNS può stare ovunque: nella rete locale (il modem-router), presso il provider o su Internet (`1.1.1.1`, `8.8.8.8`). Deve solo essere **raggiungibile**. A stare nella rete del client dev'essere il **gateway**.

<a id="s-v-l23-06"></a>
### Soluzione V-L23-06

**1–c, 2–a, 3–b, 4–d.**

<a id="s-v-l23-07"></a>
### Soluzione V-L23-07

Perché il server DHCP non sa degli indirizzi scritti a mano: se l'indirizzo della stampante sta nel suo intervallo, prima o poi lo assegnerà anche a un altro dispositivo, e nascerà un **conflitto** (il caso della segretaria). Fuori dall'intervallo il problema non si pone; con una **prenotazione** il server stesso tiene quell'indirizzo per quel MAC, e la configurazione resta in un solo posto.

<a id="s-v-l23-08"></a>
### Soluzione V-L23-08

**Risposta corretta: B.**

- **A.** In ascolto ci sarebbe `LISTENING`, e la porta locale di un server è di solito nota, non 52011.
- **B.** Corretta: porta locale temporanea, porta remota 443, stato `ESTABLISHED`.
- **C.** È una riga TCP: `ESTABLISHED` è lo stato di una connessione, e UDP non apre connessioni. (Su Linux una riga UDP può mostrare `ESTAB`, ma non indica una vera connessione.)
- **D.** `ESTABLISHED` vuol dire aperta.

Rileggi [22.2 in L22](L22_tcp_udp.md#l22_2) e [22.7 in L22](L22_tcp_udp.md#l22_7).

<a id="s-v-l23-09"></a>
### Soluzione V-L23-09

Chiede il MAC della **multifunzione, `192.168.1.230`**. Prima, con la maschera `/25`, il Mac considerava la multifunzione **remota** e faceva ARP solo per il **gateway** (che aveva già in tabella). Ora la multifunzione è **locale**, e il Mac deve scoprirne il MAC. Rileggi [20.4 in L20](L20_arp.md#l20_4).

<a id="s-v-l23-10"></a>
### Soluzione V-L23-10

**Risposta corretta: A.**

- **A.** Corretta: senza annunci con un prefisso, il client non può costruirsi un globale con SLAAC e non conosce un gateway IPv6.
- **B.** Il DHCPv4 riguarda IPv4.
- **C.** Un MAC duplicato non toglie gli annunci del router.
- **D.** Il link-local da solo basta solo per parlare con i vicini.

Rileggi [19.4 in L19](L19_ipv6_prefissi.md#l19_4).

---

<a id="l23_k"></a>
## 23.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L23-01 | Parametri di rete di un client? | Indirizzo e maschera, gateway, DNS, indirizzi e gateway IPv6, MAC |
| K-L23-02 | Comando Windows per tutti i parametri? | `ipconfig /all` |
| K-L23-03 | Gateway su Linux? | `ip route`, riga `default via` |
| K-L23-04 | DNS su Linux e macOS? | `resolvectl status`; `scutil --dns` |
| K-L23-05 | Maschera in `ifconfig` di macOS? | In esadecimale: `0xffffff00` = /24, `0xffffff80` = /25 |
| K-L23-06 | Ping a IP sì, a nomi no? | DNS |
| K-L23-07 | Solo locale, Internet no? | Gateway |
| K-L23-08 | Alcuni vicini sì, altri no? | Maschera |
| K-L23-09 | Solo `fe80::` e nessun gateway IPv6? | Nessun annuncio del router con prefisso |
| K-L23-10 | Dove mettere un indirizzo statico? | Fuori dall'intervallo del DHCP, o con una prenotazione |

---

<a id="l23_f"></a>
## Fonti della lezione

- Microsoft, documentazione di `ipconfig`, `route` e `Get-NetIPConfiguration`; *Essential Network Settings and Tasks in Windows* (Windows 10 e 11, in inglese).
- Apple, *Modificare le impostazioni TCP/IP sul Mac* (Manuale utente di macOS); *Utilizzare un indirizzo IP DHCP o manuale sul Mac*. https://support.apple.com/it-it/guide/mac-help/mchlp2718/mac; pagine di manuale di `networksetup`, `ifconfig`, `scutil` (non riscontrato).
- Pagine di manuale di `ip` (iproute2), `resolvectl` (systemd-resolved) e `nmcli` (NetworkManager).
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.6.

Gli output sono ricostruiti e abbreviati a scopo didattico; le etichette di Windows e macOS sono quelle della versione italiana e possono cambiare fra versioni. Lo Studio Ferri è inventato. La stazione di diagnosi usa Linux da questa lezione in poi.

---

[← Lezione 22 · TCP e UDP](L22_tcp_udp.md) · [Indice](../README.md#indice) · [Lezione 24 · Primo incontro con Cisco IOS →](L24_ios.md)
