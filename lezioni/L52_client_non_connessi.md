<a id="l52"></a>
# Lezione 52 · Client che non si connettono

*Parte VII · Senza fili*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratorio compreso. La pausa naturale è dopo il paragrafo 52.4. |
| **Ti serve** | Quaderno, il tuo computer e Packet Tracer. |
| **Prima di questa lezione** | [L23 La configurazione dei client](L23_client.md) (parametri e scaletta) e [L51 Sicurezza Wi-Fi](L51_sicurezza_wifi.md). |
| **Esame CCNA v2.0** | 1.6: verificare e diagnosticare la connettività dei client cablati e wireless su Windows, macOS e Linux. |

**Alla fine di questa lezione saprai:**

1. seguire un **albero decisionale** che parte dal collegamento e arriva al DNS, per client cablati e wireless;
2. leggere lo stato del Wi-Fi su **Windows** (`netsh wlan`), **macOS** (menu con Opzione, `wdutil`) e **Linux** (`nmcli`, `iw`);
3. distinguere un problema di **segnale**, di **credenziali**, di **rete sbagliata** e di **indirizzo**;
4. impostare SSID e tipo di **sicurezza** su un client;
5. capire dal sintomo se il guasto è del **client**, della **porta** o della **rete**.

---

<a id="l52_1"></a>
## 52.1 Cinque persone, un solo messaggio: «Internet non va»

L'officina oggi può aspettare. Un consulente di rete, amico del tecnico, gestisce la rete del **Coworking Ponte Vecchio** (caso inventato), e ti chiede di affiancarlo un lunedì mattina. Alle nove e mezza ci sono già cinque segnalazioni.

<a id="t-l52-01"></a>
**Tabella 52.1 · T-L52-01** · le cinque segnalazioni

| Chi | Computer | Che cosa dice |
| --- | --- | --- |
| **Elena** | Windows, cavo | «Ho cambiato scrivania e non va più niente.» |
| **Davide** | Mac, Wi-Fi | «Nella saletta in fondo è lentissimo. Al bancone va benissimo.» |
| **Chiara** | Linux, Wi-Fi | «Venerdì andava. Oggi non si collega proprio.» |
| **Marco** | Windows, Wi-Fi | «Internet funziona, ma la stampante è sparita.» |
| **Sofia** | Mac, Wi-Fi | «Navigo, ma l'archivio dei disegni mi rifiuta.» |

La rete del coworking è semplice.

<a id="t-l52-02"></a>
**Tabella 52.2 · T-L52-02** · la rete del coworking

| Rete | VLAN | Indirizzi | Gateway | Come si entra |
| --- | --- | --- | --- | --- |
| Membri, cavo e `Ponte-Membri` | 10 | `10.20.10.0/24` | `10.20.10.1` | Wi-Fi: WPA2-Enterprise, un account a testa |
| Ospiti, `Ponte-Ospiti` | 20 | `10.20.20.0/24` | `10.20.20.1` | WPA2-Personal, password nuova ogni lunedì |

La stampante (`10.20.10.21`) e l'archivio dei file (`10.20.10.20`) stanno nella rete dei membri. Dalla rete ospiti si va **solo** su Internet.

<a id="l52_p"></a>
### Prova a indovinare

<a id="p-l52-01"></a>
**Prova a indovinare · P-L52-01** · *previsione*

Marco naviga, ma non trova la stampante. Da che cosa cominci?

- **A.** Reinstallo il driver della stampante.
- **B.** Riavvio l'access point.
- **C.** Guardo a quale rete Wi-Fi è collegato.
- **D.** Cambio il server DNS.

<a id="p-l52-02"></a>
**Prova a indovinare · P-L52-02** · *previsione*

Chiara non riesce a collegarsi alla rete ospiti; chi le siede accanto ci riesce. Qual è la spiegazione più probabile?

- **A.** L'access point è guasto.
- **B.** Il suo computer sta usando una password vecchia.
- **C.** Il DHCP ha finito gli indirizzi.
- **D.** Il DNS non risponde.

Le risposte arriveranno nei paragrafi 52.5 e 52.6.

<a id="l52_r"></a>
### Cosa ti serve già sapere

<a id="r-l52-01"></a>
**Controllo lampo · R-L52-01**

Quali sono i quattro parametri da leggere su un client, e che cosa segnala un indirizzo `169.254.x.x`?

<details>
<summary>Riscontro</summary>

Indirizzo, maschera, gateway, DNS. `169.254` vuol dire che il **DHCP non ha risposto**. Rileggi [23.2 in L23](L23_client.md#l23_2) e [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

</details>

<a id="r-l52-02"></a>
**Controllo lampo · R-L52-02**

Segnale −67 dBm, rumore −92 dBm. Quanto vale l'SNR, e com'è?

<details>
<summary>Riscontro</summary>

−67 − (−92) = **25 dB**: è la soglia consigliata per voce e video. Rileggi [49.4 in L49](L49_wifi_radio.md#l49_4).

</details>

<a id="r-l52-03"></a>
**Controllo lampo · R-L52-03**

In una rete Wi-Fi protetta, viene prima l'autenticazione o il DHCP?

<details>
<summary>Riscontro</summary>

L'**autenticazione**. Se un client ha ricevuto un indirizzo, la password era giusta. Rileggi [51.5 in L51](L51_sicurezza_wifi.md#l51_5).

</details>

---

<a id="l52_2"></a>
## 52.2 L'albero: dove si ferma la catena

In L23 hai imparato la scaletta **dai parametri al ping**. Partiva da un client già collegato. Oggi aggiungiamo ciò che viene prima: **il collegamento**. Per un cavo è una domanda sola, «la porta è accesa?». Per il Wi-Fi sono quattro passaggi, sempre nello stesso ordine:

**vedo la rete → entro nella rete → il segnale è buono → è la rete giusta**

Solo dopo vengono l'indirizzo, il gateway e il DNS, uguali per cavo e Wi-Fi. Se rispondono tutti, la rete ha fatto la sua parte: si guarda il **servizio** che non va. Ogni passo riuscito dimostra che la strada fin lì **funziona**: se il gateway risponde al ping, il cavo è collegato, o la password del Wi-Fi era giusta.

Nel Wi-Fi, però, due domande restano aperte anche quando tutto risponde: il segnale è **buono**? È la rete **giusta**? Si può navigare con un segnale pessimo, o dalla rete sbagliata.

<a id="f-l52-01"></a>
**Figura 52.1**

![Albero decisionale. Per il cavo si controlla la spia della porta. Per il Wi-Fi si controllano, in ordine, rete visibile, autenticazione, qualità del segnale, rete giusta. Poi, per entrambi, indirizzo IP, gateway, indirizzo esterno e DNS. Se tutto risponde, il problema è del servizio.](../figure/L52/F-L52-01.svg)

L'albero decisionale del client: due rami, cavo e Wi-Fi, che si riuniscono sull'indirizzo IP. I nomi segnano il punto in cui si ferma ciascuno dei cinque casi.

<a id="t-l52-03"></a>
**Tabella 52.3 · T-L52-03** · sintomo, passo, sospetti

| Che cosa vedi | Passo | Primi sospetti |
| --- | --- | --- |
| Cavo inserito, nessuna spia | collegamento | cavo, presa a muro non collegata, porta spenta (`shutdown`) |
| L'SSID non compare | vedo la rete | troppo lontano; banda o canale non supportati; AP spento; nome nascosto |
| Compare, ma chiede di nuovo la password o dà errore | entro | password vecchia, tipo di sicurezza non supportato, account disattivato |
| Collegato, ma lento e a scatti | segnale | RSSI basso, SNR basso, canale affollato |
| Collegato, Internet sì, risorse interne no | rete giusta | SSID sbagliato, quindi VLAN sbagliata |
| `169.254.x.x` (su Linux, di solito, **nessun** indirizzo IPv4) | indirizzo | VLAN della porta, DHCP fermo o senza indirizzi liberi |
| Ping a un IP sì, nomi no | DNS | server DNS sbagliato o irraggiungibile |
| Tutto risponde, ma un servizio rifiuta solo questo client | servizio | permessi dell'account; elenco di indirizzi ammessi in cui il client non c'è più |

> **Attenzione · Linux senza DHCP.** Windows e macOS, se il DHCP non risponde, si danno un indirizzo `169.254`. Molte distribuzioni Linux, che usano NetworkManager, di solito no: dopo circa 45 secondi il collegamento risulta **fallito** (resta attivo solo se la rete dà un indirizzo IPv6), e `ip addr` non mostra nessuna riga `inet` (`inet6` è IPv6, e non conta). Il significato è lo stesso: il DHCP non ha risposto.

> **All'esame.** Prima di leggere le alternative, trova l'**ultimo passo riuscito**. Se la catena si interrompe, il guasto sta subito dopo. Se invece arriva in fondo ma è lenta, o mancano solo le risorse interne, ricontrolla segnale e SSID. Un client con un indirizzo valido non ha problemi di password; un client con `169.254` non ha (ancora) problemi di DNS.

<a id="q-l52-01"></a>
**Ferma e prova · Q-L52-01** · *riordino*

Metti i controlli nell'ordine dell'albero, per un client Wi-Fi.

- **A.** Il gateway risponde al ping?
- **B.** L'autenticazione riesce?
- **C.** Un nome si risolve?
- **D.** L'SSID compare nell'elenco?
- **E.** L'indirizzo è della rete giusta?

<details>
<summary>Riscontro</summary>

**Ordine corretto: D, B, E, A, C.** Prima il collegamento (vedere, entrare), poi l'indirizzo, poi il gateway, e per ultimo il DNS.

</details>

---

<a id="l52_3"></a>
## 52.3 Gli attrezzi: leggere il Wi-Fi sui tre sistemi

I comandi IP li conosci da L23. Questi leggono la parte **senza fili**. Osservano soltanto, tranne dove è scritto.

<a id="t-l52-04"></a>
**Tabella 52.4 · T-L52-04** · la parte Wi-Fi sui tre sistemi

| Che cosa cerchi | Windows | macOS | Linux |
| --- | --- | --- | --- |
| Rete, segnale e canale attuali | `netsh wlan show interfaces` | **Opzione** + clic sull'icona Wi-Fi; `sudo wdutil info` | `iw dev wlp2s0 link`; `nmcli dev status` |
| Reti visibili | `netsh wlan show networks mode=bssid` | icona Wi-Fi nella barra dei menu → *Altre reti* | `nmcli dev wifi` |
| Reti salvate | `netsh wlan show profiles` | *Impostazioni di Sistema → Wi-Fi → Avanzate* | `nmcli connection show` |
| Storia dei collegamenti | `netsh wlan show wlanreport` (da amministratore) | *Diagnosi wireless* (crea un rapporto) | `journalctl -u NetworkManager` |
| **Dimenticare** una rete (modifica) | `netsh wlan delete profile name="NOME"` | *Impostazioni di Sistema → Wi-Fi → Dettagli → Dissocia questa rete* | `nmcli connection delete "NOME"` |

Tre avvertenze, perché questi strumenti cambiano spesso:

- **Windows 11**, nelle versioni recenti (dalla 24H2), può rifiutare `netsh wlan` finché i **servizi di posizione** sono spenti: i nomi delle reti vicine rivelano dove ti trovi. Il messaggio dice che i comandi della shell di rete «richiedono l'autorizzazione di posizione», e si chiude con un errore 5 che parla di privilegi di amministratore: non farti ingannare, la prima cosa da fare è attivare la posizione, in *Impostazioni → Privacy e sicurezza → Posizione* (anche per le app desktop).
- **macOS** aveva il comando `airport`, che trovi ancora in molte guide: nelle versioni recenti (da Sonoma 14.4) è abbandonato: può non dare più i dati del collegamento, o mancare del tutto. `wdutil` lo sostituisce in parte, e può nascondere nome della rete e BSSID con la scritta `<redacted>`. Per leggerli usa il menu con il tasto **Opzione**.
- **Linux**: il nome dell'interfaccia (`wlp2s0`, `wlan0`) cambia da un computer all'altro. Lo trovi con `nmcli dev status`.

**Impostare SSID e sicurezza a mano.** Di solito basta scegliere la rete dall'elenco: il client riconosce il tipo di sicurezza dal beacon, l'annuncio periodico dell'access point (L50). A mano si fa per una rete nascosta, o per prepararla in anticipo. Servono **nome esatto** (maiuscole comprese), **tipo di sicurezza** e **credenziali**:

- **Windows:** *Impostazioni → Rete e Internet → Wi-Fi → Gestisci reti note → Aggiungi rete*;
- **macOS:** menu Wi-Fi → *Altre reti → Altro…*, poi il menu *Sicurezza*;
- **Linux**, per una rete Personal e per una Enterprise (al posto di `wlp2s0` metti il nome della tua interfaccia):

```text
nmcli --ask dev wifi connect "Ponte-Ospiti"

nmcli connection add type wifi ifname wlp2s0 con-name Membri ssid "Ponte-Membri" \
  wifi-sec.key-mgmt wpa-eap 802-1x.eap peap 802-1x.phase2-auth mschapv2 \
  802-1x.identity chiara 802-1x.system-ca-certs yes \
  802-1x.domain-suffix-match radius.pontevecchio.example
nmcli --ask connection up Membri
```

`--ask` fa chiedere la password a schermo, così non resta nella cronologia dei comandi. Le ultime due voci 802.1X servono a controllare il **certificato** e il nome del server RADIUS (L51). Se il certificato è firmato da un'autorità interna dell'azienda, indica il suo file con `802-1x.ca-cert` e metti `802-1x.system-ca-certs no`: su alcune distribuzioni, con `yes`, il tuo file verrebbe ignorato.

**Controllare la sicurezza già impostata.** Se un client rifiuta una rete che gli altri usano, confronta il tipo di sicurezza del profilo salvato con quello della rete. Su **Windows** lo mostra `netsh wlan show profile name="NOME"`, e `netsh wlan show drivers` elenca i tipi che la scheda **sa** usare (WPA3 compreso, se c'è). Su **Linux** usa `nmcli connection show "NOME"` e cerca la riga `802-11-wireless-security.key-mgmt`: `wpa-psk` è Personal (WPA2, e anche WPA3 se la scheda lo supporta), `sae` è **solo** WPA3-Personal, `wpa-eap` è Enterprise. Su **macOS** la sicurezza del collegamento attuale si legge nel menu con Opzione.

<a id="q-l52-02"></a>
**Ferma e prova · Q-L52-02** · *scelta singola*

Su un Mac recente vuoi leggere nome della rete, BSSID, canale, RSSI e rumore. Quale strada è la più affidabile?

- **A.** Il comando `airport -I`.
- **B.** Tenere premuto Opzione e cliccare sull'icona del Wi-Fi.
- **C.** Il comando `netsh wlan show interfaces`.
- **D.** Il comando `arp -a`.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Si trova nelle guide vecchie; nelle versioni recenti di macOS è abbandonato, e può non dare più questi dati.
- **B.** Corretta: il menu esteso mostra tutti questi valori.
- **C.** È di Windows.
- **D.** `arp` mostra l'associazione fra IP e MAC dei vicini, non la radio.

</details>

---

<a id="l52_4"></a>
## 52.4 Elena e Davide: il collegamento

<a id="es-l52-01"></a>
**Esempio svolto · ES-L52-01** · Elena ha cambiato scrivania

Elena usa il **cavo**. Segui l'albero.

1. **La spia è accesa?** Sì, sul portatile e sulla presa. Cavo e porta danno collegamento.
2. **Ha un indirizzo della rete giusta?** `ipconfig` mostra `169.254.211.40`, maschera `255.255.0.0`, nessun gateway. Il DHCP non ha risposto.
3. **È colpa del suo computer?** Prova rapida: con lo stesso cavo, il portatile del consulente ha lo stesso sintomo. Alla vecchia scrivania quello di Elena funziona. Il guasto **resta con la presa**, non segue il computer.
4. **Che cosa c'è dietro la presa?** Dall'etichetta si risale alla porta dello switch.

```text
SW-PONTE# show interfaces gigabitEthernet1/0/14 switchport
Name: Gi1/0/14
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
…
Access Mode VLAN: 998 (PARCHEGGIO)
```

La porta era inutilizzata e stava nella VLAN di parcheggio (L29): accesa, ma in una rete dove non c'è nessun DHCP. La correzione è del consulente:

```text
SW-PONTE(config)# interface gigabitEthernet1/0/14
SW-PONTE(config-if)# switchport access vlan 10
```

Elena stacca e riattacca il cavo, e riceve `10.20.10.57`.

**Il ragionamento in breve:** spia accesa e `169.254` insieme puntano alla **VLAN** o al **DHCP**. Se il problema resta con la presa, è la porta; se segue il computer, è il computer; se colpisce tutti, è il server.

> **Errore tipico · Dare un indirizzo a mano per «sbloccare» un 169.254.** Scrivere `10.20.10.57` sul PC di Elena non avrebbe risolto niente: la sua porta sarebbe rimasta in un'altra VLAN, e il gateway irraggiungibile. In più, l'indirizzo scritto a mano sarebbe rimasto lì a creare guai il giorno dopo.

Adesso Davide. Nella saletta in fondo il suo Mac è collegato, ma lentissimo. Da terminale (valori abbreviati):

```text
$ sudo wdutil info
WIFI
    Interface Name       : en0
    Power                : On [On]
    SSID                 : <redacted>
    BSSID                : <redacted>
    RSSI                 : -81 dBm
    Noise                : -90 dBm
    Tx Rate              : 17.2 Mbps
    Security             : WPA2 Enterprise
    PHY Mode             : 11ax
    Channel              : 2g11/20
```

`2g11/20` vuol dire banda a 2,4 GHz, canale 11, larghezza 20 MHz.

<a id="cg-l52-01"></a>
**Caso guidato · CG-L52-01** · la saletta di Davide

1. Davide è autenticato? **____**. Lo dimostra la riga **____** insieme al fatto che è associato e naviga.
2. SNR = −81 − (**____**) = **____** dB. Giudizio: **____**.
3. Banda: **____** GHz. Al bancone lo stesso Mac misura −52 dBm: al bancone il segnale è più forte di **____** dB.
4. La password c'entra? **____**. Il DNS? **____**.
5. Rimedio immediato: **____**. Rimedio definitivo: **____**.

<details>
<summary>Riscontro</summary>

1. **Sì**. La riga **Security: WPA2 Enterprise** dice con che sicurezza è collegato, e un client che naviga ha superato l'autenticazione.
2. −81 − (**−90**) = **9** dB: **inutilizzabile**, o quasi. Il rumore è un po' alto, ma il problema principale è il **segnale debole**.
3. Banda **2,4** GHz. −52 − (−81) = **29 dB** in più al bancone: quasi 800 volte la potenza.
4. **No** e **no**: la catena arriva fino in fondo, ma il primo tratto è pessimo. Il *Tx Rate* di 17,2 Mbps conferma che client e AP si parlano con una modulazione lenta.
5. Subito: **spostarsi**, oppure usare il **cavo** della saletta se c'è. Definitivo: un **access point più vicino** alla saletta, posato dopo un sopralluogo (L49). Alzare al massimo la potenza dell'AP aiuta poco: il Mac deve riuscire a **rispondere**, e la sua potenza non cambia.

</details>

<a id="q-l52-03"></a>
**Ferma e prova · Q-L52-03** · *scelta singola*

Un PC cablato ha la spia accesa e un indirizzo `169.254.x.x`. I PC vicini, sulle altre prese, funzionano. Qual è la causa più probabile?

- **A.** Il server DHCP è spento.
- **B.** Il cavo è tagliato.
- **C.** La porta dello switch è nella VLAN sbagliata.
- **D.** Il DNS è configurato male.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Prima o poi se ne accorgerebbero anche i vicini.
- **B.** Con un cavo tagliato la spia resterebbe spenta.
- **C.** Corretta: collegamento sì, DHCP no, e solo su quella presa.
- **D.** Il DNS entra in gioco dopo l'indirizzo, e non produce un `169.254`.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, ripeti i quattro passaggi del Wi-Fi che vengono prima dell'indirizzo IP.

---

<a id="l52_5"></a>
## 52.5 Chiara: la password di venerdì

Chiara vede `Ponte-Ospiti`, il segnale è ottimo, ma il collegamento cade dopo pochi secondi.

```text
$ nmcli dev wifi
IN-USE  BSSID              SSID          MODE   CHAN  RATE        SIGNAL  BARS  SECURITY
        00:00:5E:00:53:A1  Ponte-Membri  Infra  36    540 Mbit/s  82      ▂▄▆█  WPA2 802.1X
        00:00:5E:00:53:A2  Ponte-Ospiti  Infra  36    540 Mbit/s  82      ▂▄▆█  WPA2

$ nmcli connection up "Ponte-Ospiti"
Error: Connection activation failed: Secrets were required, but not provided.

$ journalctl -u wpa_supplicant --since "5 minutes ago"
… wlp2s0: WPA: 4-Way Handshake failed - pre-shared key may be incorrect
… wlp2s0: CTRL-EVENT-SSID-TEMP-DISABLED id=0 ssid="Ponte-Ospiti" auth_failures=1 … reason=WRONG_KEY
```

Leggi con calma.

- `nmcli dev wifi`: la rete **si vede**, e il segnale è 82. Attenzione: qui `SIGNAL` è una **percentuale**, non dBm. La colonna `SECURITY` distingue Personal (`WPA2`) da Enterprise (`WPA2 802.1X`).
- Il messaggio di `nmcli` è un po' oscuro: «servivano dei segreti e non sono stati forniti». Il sistema ha provato la password salvata, non ha funzionato, e non ne ha un'altra.
- Il registro è più chiaro: il **4-way handshake** è fallito, la chiave è probabilmente sbagliata (`WRONG_KEY`).

Ecco la risposta a **P-L52-02**: è la **B**. È lunedì, la password è cambiata, e il computer usa ancora quella di venerdì. Se l'access point fosse guasto (**A**), la vicina di posto avrebbe lo stesso problema. Se mancassero gli indirizzi (**C**), la password sarebbe accettata e il guasto verrebbe dopo: su Linux, di solito, non vedresti nessun indirizzo IPv4 (su Windows o macOS, un `169.254`). Il DNS (**D**) viene ancora dopo.

**Il rimedio:** far dimenticare la rete e collegarsi di nuovo.

```text
$ nmcli connection delete "Ponte-Ospiti"
$ nmcli --ask dev wifi connect "Ponte-Ospiti"
Password: ********
Device 'wlp2s0' successfully activated with '…'.
```

> **Nel mondo reale · Il messaggio cambia, il fatto è lo stesso.** Con la password sbagliata Windows di solito dice che non è possibile connettersi alla rete, il Mac chiede di nuovo la password, il telefono resta su «Autenticazione…» e poi torna «Salvata». Non imparare le frasi: riconosci il **punto** in cui la catena si ferma.

<a id="ct-l52-01"></a>
**Caso tuo · CT-L52-01** · tre sfumature dello stesso errore

Per ciascun caso scrivi a quale passo si ferma la catena, la causa più probabile e il primo rimedio.

1. Un vecchio portatile vede `Ponte-Ospiti`. La password è appena stata copiata dal cartello, carattere per carattere, e viene rifiutata. Ieri il consulente aveva provato a passare la rete a **solo WPA3**.
2. Un membro non entra in `Ponte-Membri` né dal portatile né dal telefono. Gli altri membri entrano. Il suo contratto è scaduto il giorno 30.
3. **Nessun** membro entra in `Ponte-Membri`; `Ponte-Ospiti` va bene.

<details>
<summary>Soluzione</summary>

1. **Autenticazione**, ma non per la password: il **tipo di sicurezza**. La scheda non conosce WPA3 (SAE). Rimedi: aggiornare il driver, usare la modalità di transizione WPA2/WPA3 o il cavo. Non tornare a WPA o WEP.
2. **Autenticazione**, e il problema **segue la persona**, non il dispositivo: l'**account** è stato disattivato alla scadenza del contratto. La rete sta facendo il suo dovere: si chiarisce con l'amministrazione.
3. Colpisce **tutti** gli utenti Enterprise e solo loro: **server RADIUS** spento o irraggiungibile, segreto condiviso diverso, certificato scaduto (L51). Cambiare le password degli utenti non serve.

La domanda che separa i tre casi è sempre la stessa: il guasto segue **il dispositivo**, **la persona** o **la rete**?

</details>

<a id="q-l52-04"></a>
**Ferma e prova · Q-L52-04** · *abbinamento*

Abbina ciò che leggi al passo in cui la catena si è fermata.

| Osservazione | Passo |
| --- | --- |
| 1. `reason=WRONG_KEY` nel registro | a. Segnale |
| 2. `169.254.8.19`, Wi-Fi collegato | b. Autenticazione |
| 3. SNR di 8 dB | c. DNS |
| 4. `ping 203.0.113.53` sì, `ping www.officinarossi.example` «host non trovato» | d. Indirizzo |

<details>
<summary>Riscontro</summary>

**1–b, 2–d, 3–a, 4–c.**

</details>

---

<a id="l52_6"></a>
## 52.6 Marco e Sofia: collegati, ma non a tutto

<a id="es-l52-02"></a>
**Esempio svolto · ES-L52-02** · la stampante sparita di Marco

Marco è collegato e naviga: collegamento, indirizzo, gateway e DNS funzionano. Resta una domanda dell'albero: **è la rete giusta?**

```text
C:\> netsh wlan show interfaces

    Name                   : Wi-Fi
    State                  : connected
    SSID                   : Ponte-Ospiti
    AP BSSID               : 00:00:5e:00:53:a2
    Network type           : Infrastructure
    Radio type             : 802.11ax
    Authentication         : WPA2-Personal
    Cipher                 : CCMP
    Band                   : 5 GHz
    Channel                : 36
    Receive rate (Mbps)    : 573.5
    Transmit rate (Mbps)   : 573.5
    Signal                 : 90%
    Profile                : Ponte-Ospiti
```

(Su un Windows in italiano le etichette sono tradotte, e alcune righe cambiano con la versione.)

1. Segnale ottimo: 90% (anche qui una percentuale).
2. `SSID: Ponte-Ospiti`: è la rete **degli ospiti**. `ipconfig` lo conferma: `10.20.20.83`.
3. La stampante è `10.20.10.21`, nella VLAN 10. Dalla rete ospiti il filtro lascia passare solo Internet: la stampante non si vede, **ed è giusto così**.

Stamattina, appena arrivato, Marco si era collegato alla rete ospiti con la password nuova del cartello. Windows l'ha salvata e, quando Marco ha riaperto il portatile alla scrivania, si è ricollegato a quella, da solo. **Il rimedio:**

```text
C:\> netsh wlan connect name="Ponte-Membri"
C:\> netsh wlan delete profile name="Ponte-Ospiti"
```

La seconda riga gli fa **dimenticare** la rete ospiti, così domani non ci ricasca. Ora `ipconfig` mostra `10.20.10.91` e la stampa parte.

**Il ragionamento in breve:** «Internet sì, risorse interne no» punta alla **rete sbagliata** o a un filtro. L'indirizzo IP lo rivela in un secondo.

Ecco la risposta a **P-L52-01**: è la **C**. Il driver (**A**) andava bene venerdì. Riavviare l'AP (**B**) avrebbe scollegato tutti, per un problema di uno solo. Il DNS (**D**) funziona, visto che Marco naviga.

Infine Sofia, la più insidiosa. Il suo Mac è su `Ponte-Membri`, con un buon segnale, e naviga. Rete, indirizzo, gateway e DNS: l'albero risponde sempre «sì», fino in fondo. Resta il **servizio**: è l'archivio dei disegni che la rifiuta. Il consulente controlla i suoi appunti: l'archivio accetta solo alcuni indirizzi, e per Sofia c'è una **prenotazione** DHCP: al MAC `00:00:5e:00:53:4c` va sempre `10.20.10.50`. Nel fine settimana Sofia ha aggiornato macOS e ricollegato il Wi-Fi.

```text
$ networksetup -getinfo "Wi-Fi"
DHCP Configuration
IP address: 10.20.10.143
Subnet mask: 255.255.255.0
Router: 10.20.10.1
…
```

Poi il consulente guarda l'elenco degli indirizzi assegnati dal DHCP: accanto a `10.20.10.143` c'è il MAC `d2:7f:31:08:a4:6e`, non quello della prenotazione.

<a id="ct-l52-02"></a>
**Caso tuo · CT-L52-02** · perché Sofia ha un altro indirizzo?

1. Guarda il primo byte del MAC `d2:…`. Che tipo di indirizzo è?
2. Perché il DHCP le ha dato `10.20.10.143` e non `10.20.10.50`?
3. Proponi un rimedio sul Mac e uno, migliore, sulla rete.

<details>
<summary>Soluzione</summary>

1. `d2` = `11010010`. Ultimo bit 0: unicast. Penultimo bit 1: **amministrato localmente**. È un **indirizzo privato** (casuale), non quello della scheda. Rileggi [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).
2. La prenotazione riconosce il client dal **MAC**. Il Mac si presenta con un MAC diverso, quindi per il DHCP è un dispositivo nuovo, e riceve un indirizzo libero qualunque: giusto per la rete, ma non quello dell'elenco. L'archivio non riconosce `.143` e lo rifiuta: per questo la catena si ferma solo all'ultimo passo, sul servizio.
3. **Sul Mac:** nei dettagli di **quella rete**, la voce *Indirizzo Wi-Fi privato* si può impostare su *Fisso* (sempre lo stesso per quella rete, e la prenotazione va aggiornata con quello) oppure su *Non attivo* (il MAC della scheda). La terza scelta, *A rotazione*, lo cambia ogni tanto. Queste voci ci sono da macOS Sequoia 15. Lasciala attiva altrove: protegge la privacy. **Sulla rete:** smettere di riconoscere le persone da un indirizzo. L'archivio dovrebbe chiedere **nome utente e password**; un IP o un MAC si possono copiare.

I telefoni Android e iOS fanno lo stesso, e Windows ha un'opzione simile (*Indirizzi hardware casuali*). I nomi delle voci cambiano con la versione.

</details>

<a id="q-l52-05"></a>
**Ferma e prova · Q-L52-05** · *scelta singola*

Un portatile naviga, ha `10.20.20.60/24`, e non raggiunge l'archivio `10.20.10.20`. Gli altri membri ci arrivano. Qual è il primo rimedio?

- **A.** Scrivere a mano l'indirizzo `10.20.10.60`.
- **B.** Cambiare il gateway in `10.20.10.1`.
- **C.** Collegarlo a `Ponte-Membri`.
- **D.** Riavviare il server DHCP.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** L'indirizzo non sposta il portatile in un'altra VLAN: perderebbe anche Internet.
- **B.** Il gateway dev'essere nella rete del client: `10.20.10.1` non lo è.
- **C.** Corretta: l'indirizzo `10.20.20.x` dice che è nella rete ospiti.
- **D.** Il DHCP ha fatto bene il suo lavoro: ha dato un indirizzo della rete in cui il portatile si trova.

</details>

---

<a id="l52_7"></a>
## 52.7 Laboratorio e prova dal vivo

<a id="a-l52-01"></a>
**Attività · A-L52-01** · quattro client guasti in Packet Tracer

Costruisci questa rete e salvala come `L52_guasti_client.pkt`. È una versione ridotta del coworking: un router con le VLAN 10 e 20 e il DHCP per entrambe, uno switch, un server `10.20.10.20` (web e DNS per `archivio.pontevecchio.example`) e un access point sulla VLAN 20 con SSID `Ponte-Ospiti`, WPA2-Personal, password `Ospiti-Esempio-2026`. Il filtro degli ospiti qui **non** c'è: anche loro raggiungono il server. Quattro client devono aprire `http://archivio.pontevecchio.example`:

| Client | Collegamento | Deve stare in |
| --- | --- | --- |
| `PC-A` | cavo, Fa0/5 | VLAN 10, DHCP |
| `PC-B` | cavo, Fa0/6 | VLAN 10, indirizzo fisso `10.20.10.30` |
| `LAPTOP-C` | Wi-Fi | `Ponte-Ospiti`, DHCP |
| `LAPTOP-D` | Wi-Fi | `Ponte-Ospiti`, DHCP |

Controlla che tutti e quattro ci riescano. Poi servono i guasti, **uno solo** per client: sono descritti nel riscontro. Falli inserire a un'altra persona. Se sei da solo inseriscili tu, salva, e riprendi il file dopo qualche giorno: qui conta il metodo, non la sorpresa. Per ciascun client:

1. segui l'albero e scrivi l'**ultimo passo riuscito**, prima di toccare qualcosa;
2. scrivi la causa che prevedi;
3. ripara, e verifica con `ipconfig`, con il ping al gateway e con il browser.

Per i portatili guarda *Desktop → PC Wireless* (scheda *Link Information* e profili), o *Config → Wireless0*.

<details>
<summary>Che cosa aspettarsi</summary>

- **PC-A:** spia verde, `169.254.x.x`. Ultimo passo riuscito: il collegamento. `show vlan brief` mostra Fa0/5 nella VLAN 998. Rimedio: `switchport access vlan 10` e poi DHCP di nuovo. È il caso di Elena.
- **PC-B:** apre `http://10.20.10.20`, non il nome. Ultimo passo riuscito: gateway e IP. Il DNS è scritto male (`10.20.10.200`). Rimedio: `10.20.10.20`.
- **LAPTOP-C:** non associato. Il profilo ha SSID `Ponte-ospiti`, con la minuscola: gli SSID distinguono maiuscole e minuscole. Rimedio: il nome esatto.
- **LAPTOP-D:** SSID giusto, non associato. La password del profilo è quella vecchia. Rimedio: `Ospiti-Esempio-2026`.

C e D si somigliano: in Packet Tracer il messaggio non spiega il motivo. Lo trovi confrontando il profilo con i dati della rete, voce per voce: nome, tipo di sicurezza, password.

</details>

<a id="a-l52-02"></a>
**Attività · A-L52-02** · variante senza istruzioni

Nel file riparato, inventa **due guasti** che diano lo stesso sintomo (`169.254.x.x`) su un client Wi-Fi e su tutti i client della VLAN 20. Poi scrivi la prova che li distingue senza toccare i client.

<details>
<summary>Che cosa aspettarsi</summary>

Guasti adatti: la porta dell'access point nella VLAN sbagliata; il pool DHCP della VLAN 20 cancellato o con tutti gli indirizzi esclusi; la VLAN 20 tolta dal trunk verso il router; la sottointerfaccia `.20` spenta. Tutti colpiscono **tutti** gli ospiti, quindi il client non c'entra. La prova che li distingue si fa sugli apparati: `show vlan brief` per la porta dell'AP, `show interfaces trunk` per il trunk, `show ip interface brief` per la sottointerfaccia, `show ip dhcp pool` e `show ip dhcp binding` per il server. Un portatile collegato via **cavo** a una porta della VLAN 20 aiuta: se riceve l'indirizzo, il DHCP va e il sospetto è la porta dell'AP.

</details>

<a id="a-l52-03"></a>
**Attività · A-L52-03** · la scheda sanitaria del tuo Wi-Fi

Sul **tuo** computer, quando il Wi-Fi funziona bene, annota con i comandi di T-L52-04: SSID, banda e canale, segnale (specifica se dBm o percentuale), sicurezza, indirizzo, gateway, DNS. Poi ripeti nel punto di casa dove va peggio. Che cosa cambia?

<details>
<summary>Riscontro</summary>

Cambiano segnale, velocità e a volte banda o BSSID (il client è passato a un altro canale o a un altro AP). Sicurezza, indirizzo, gateway e DNS restano uguali: sono della rete, non del posto. Conserva la scheda: il giorno del guasto avrai il «client che funziona» con cui confrontarti, come chiede l'ultimo passo della scaletta di L23.

</details>

---

<a id="l52_8"></a>
## 52.8 Spiegalo con parole tue

<a id="e-l52-01"></a>
**Spiegalo con parole tue · E-L52-01** · *risposta aperta*

Una collega ti telefona: «Il Wi-Fi non va». Scrivi le tre o quattro domande che le fai, in ordine, e che cosa esclude ogni risposta.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- chiede **chi** è colpito: solo lei o anche gli altri;
- segue l'ordine collegamento → indirizzo → nomi;
- fa domande a cui può rispondere una persona non esperta;
- dice che cosa si esclude a ogni risposta.

**Esempio:** «Succede solo a te? Se gli altri lavorano, access point, DHCP e linea stanno bene. A che rete sei collegata, leggimi il nome? Se è quella degli ospiti abbiamo già finito. Se non sei collegata, ti chiede la password o la rete non compare? Nel primo caso è la password, nel secondo sei lontana o il Wi-Fi è spento. Se invece sei collegata, leggimi l'indirizzo: se comincia per 169.254 la rete non te ne ha dato uno, e tocca a me guardare la porta o il server.»

</details>

---

<a id="l52_r2"></a>
## Riepilogo

- **Albero:** (cavo) spia; (Wi-Fi) vedo l'SSID → mi autentico → segnale buono → rete giusta; poi per tutti indirizzo → gateway → IP esterno → DNS → servizio. Trova l'**ultimo passo riuscito**: se la catena si interrompe, il guasto è subito dopo; se è solo lenta, o mancano solo le risorse interne, ricontrolla segnale e SSID.
- **A chi succede?** Segue la **presa**: porta o VLAN. Segue il **computer**: client. Segue la **persona**: account. Succede a **tutti**: AP, server o linea.
- **Windows:** `netsh wlan show interfaces`, `show networks mode=bssid`, `show profiles`. Può chiedere i servizi di posizione.
- **macOS:** Opzione + clic sul Wi-Fi; `sudo wdutil info` (i nomi possono comparire come `<redacted>`); *Diagnosi wireless*. `airport` è abbandonato: non contarci.
- **Linux:** `nmcli dev wifi`, `nmcli dev status`, `iw dev … link`, `journalctl`.
- Segnale in **percentuale** su Windows e in `nmcli`; in **dBm** su macOS e `iw`.
- Spia accesa + `169.254` (su Linux, nessun indirizzo) = VLAN o DHCP. Internet sì + risorse interne no = rete sbagliata o filtro. Password cambiata = **dimentica la rete** e ricollegati.
- L'**indirizzo MAC privato** fa saltare prenotazioni e filtri basati sul MAC.

---

<a id="l52_v"></a>
## 52.9 Verifica della lezione

Dodici domande; le ultime quattro ripassano L23, L49, L51 e L14. Annota la sicurezza, poi controlla nel paragrafo 52.10.

<a id="v-l52-01"></a>
### V-L52-01 · scelta singola

Su Windows vuoi vedere SSID, canale, segnale e tipo di autenticazione del collegamento attuale. Quale comando usi?

- **A.** `ipconfig /all`
- **B.** `netsh wlan show profiles`
- **C.** `netstat -an`
- **D.** `netsh wlan show interfaces`

<a id="v-l52-02"></a>
### V-L52-02 · scenario

Un portatile Linux mostra questo:

```text
$ iw dev wlp2s0 link
Connected to 00:00:5e:00:53:a1 (on wlp2s0)
	SSID: Ponte-Membri
	freq: 5180
	signal: -58 dBm
	tx bitrate: 573.5 MBit/s
$ ip -4 addr show wlp2s0
(nessuna riga «inet»)
```

Qual è l'ultimo passo riuscito? Quali cause escludi e quali restano?

<a id="v-l52-03"></a>
### V-L52-03 · scelta singola

Un portatile recente è accanto all'access point ma non vede `Lab-6G`; il telefono sì. Le altre reti compaiono su entrambi. Qual è la causa più probabile?

- **A.** La password salvata è sbagliata.
- **B.** La scheda del portatile non supporta la banda della rete.
- **C.** Il DHCP non risponde.
- **D.** Il segnale è troppo debole.

<a id="v-l52-04"></a>
### V-L52-04 · abbinamento

Abbina il sistema allo strumento.

| Sistema | Strumento |
| --- | --- |
| 1. Windows | a. `nmcli dev wifi` |
| 2. macOS | b. `netsh wlan show networks mode=bssid` |
| 3. Linux | c. `sudo wdutil info` |

<a id="v-l52-05"></a>
### V-L52-05 · vero o falso, con motivazione

«Se il client ha ricevuto un indirizzo dal DHCP della rete, la password del Wi-Fi era giusta.»

<a id="v-l52-06"></a>
### V-L52-06 · scelta multipla (più risposte giuste)

Un solo utente non riesce ad autenticarsi su una rete Enterprise, da **nessuno** dei suoi dispositivi. Gli altri entrano. Quali cause sono plausibili? Seleziona tutte le risposte corrette.

- **A.** Il suo account è disattivato.
- **B.** Il server RADIUS è spento.
- **C.** La sua password è scaduta.
- **D.** Lo shared secret fra controller e server è sbagliato.
- **E.** La scheda Wi-Fi del portatile è guasta.

<a id="v-l52-07"></a>
### V-L52-07 · trova l'errore

Un tecnico scrive: «Utente collegato a `Ponte-Ospiti`, la stampante non si vede. Ho aperto il filtro della VLAN 20 verso la VLAN 10, ora funziona. Caso chiuso.» Che cosa c'è di sbagliato?

<a id="v-l52-08"></a>
### V-L52-08 · risposta aperta

Perché la domanda «succede solo a te?» vale più di dieci comandi?

<a id="v-l52-09"></a>
### V-L52-09 · ripasso L23 · scenario

Un PC in Wi-Fi ha `10.20.10.77`, maschera `255.255.255.0`, gateway `10.20.20.1`, DNS `10.20.10.20`, tutto scritto a mano. Raggiunge la stampante `10.20.10.21`, ma non Internet. Trova l'errore e il rimedio.

<a id="v-l52-10"></a>
### V-L52-10 · ripasso L49 · calcolo

Un client misura RSSI −74 dBm e rumore −93 dBm. Calcola l'SNR. Basta per una videochiamata?

<a id="v-l52-11"></a>
### V-L52-11 · ripasso L51 · scelta singola

Un vecchio terminale supporta solo WPA2-Personal. Quale impostazione gli permette di entrare, senza togliere WPA3 ai dispositivi recenti?

- **A.** Solo WPA3-Personal.
- **B.** WPA2-Enterprise.
- **C.** Modalità di transizione WPA2/WPA3-Personal.
- **D.** WPA con TKIP.

<a id="v-l52-12"></a>
### V-L52-12 · ripasso L14 · scelta singola

Due portatili senza DHCP, sullo stesso switch e nella stessa VLAN, hanno `169.254.8.19` e `169.254.200.3`. Possono parlarsi?

- **A.** Sì, sono nella stessa rete `/16`.
- **B.** No, sono in due reti `/24` diverse.
- **C.** No, gli indirizzi `169.254` non funzionano mai.
- **D.** Sì, ma solo attraverso un gateway.

---

<a id="l52_s"></a>
## 52.10 Soluzioni ragionate

<a id="s-v-l52-01"></a>
### Soluzione V-L52-01

**Risposta corretta: D.**

- **A.** Mostra i parametri IP, non la radio.
- **B.** Elenca le reti **salvate**, non il collegamento attuale.
- **C.** Mostra le connessioni e le porte in ascolto (L22).
- **D.** Corretta.

Rileggi [52.3](#l52_3).

<a id="s-v-l52-02"></a>
### Soluzione V-L52-02

Ultimo passo riuscito: il **collegamento Wi-Fi**, con la rete giusta e un buon segnale (−58 dBm, a 5180 MHz, cioè canale 36). Escludi quindi distanza, SSID sbagliato e, se il collegamento resta su, credenziali. Il client non ha nessun indirizzo IPv4: su Linux è il modo tipico di vedere che il **DHCP non ha risposto**, mentre Windows e macOS mostrerebbero un `169.254`. Hai letto i comandi nei primi secondi: fra poco NetworkManager si arrenderà e, se la rete non dà nemmeno un indirizzo IPv6, chiuderà anche il collegamento. Restano: la VLAN assegnata alla rete o all'utente, il trunk che non la ammette, il server DHCP fermo o senza indirizzi. Prima domanda: succede anche agli altri su `Ponte-Membri`? Rileggi [52.2](#l52_2).

<a id="s-v-l52-03"></a>
### Soluzione V-L52-03

**Risposta corretta: B.**

- **A.** Una password sbagliata impedisce di entrare, non di **vedere** la rete.
- **B.** Corretta: se la rete trasmette solo a 6 GHz, serve una scheda Wi-Fi 6E o 7.
- **C.** Il DHCP viene dopo il collegamento.
- **D.** Il portatile è accanto all'AP.

Rileggi [52.2](#l52_2) e [49.5 in L49](L49_wifi_radio.md#l49_5).

<a id="s-v-l52-04"></a>
### Soluzione V-L52-04

**1–b, 2–c, 3–a.** Rileggi [52.3](#l52_3).

<a id="s-v-l52-05"></a>
### Soluzione V-L52-05

**Vero.** Prima di completare l'autenticazione, l'access point non lascia passare i messaggi DHCP. Un indirizzo ricevuto dalla rete dimostra che l'autenticazione è riuscita. Attenzione a due inganni: un `169.254` **non** è un indirizzo ricevuto, e un indirizzo scritto a mano non dimostra niente. Rileggi [52.2](#l52_2).

<a id="s-v-l52-06"></a>
### Soluzione V-L52-06

**Risposte corrette: A, C.**

- **A.** Corretta: il guasto segue la persona.
- **B.** Resterebbero fuori tutti.
- **C.** Corretta: anche questa riguarda solo lui.
- **D.** Anche questo fermerebbe tutti gli utenti Enterprise.
- **E.** Non spiega perché fallisce anche dagli altri dispositivi.

Rileggi [52.5](#l52_5).

<a id="s-v-l52-07"></a>
### Soluzione V-L52-07

Ha «riparato» la cosa sbagliata. Il filtro faceva il suo lavoro: gli ospiti non devono vedere la rete dei membri. Ora **tutti** gli ospiti raggiungono stampante e archivio, per un utente che era solo sulla **rete sbagliata**. Il rimedio giusto è collegarlo a `Ponte-Membri` e fargli dimenticare `Ponte-Ospiti`; e il filtro va ripristinato subito. Rileggi [52.6](#l52_6).

<a id="s-v-l52-08"></a>
### Soluzione V-L52-08

Perché divide il problema in due metà. Se succede a **uno**, access point, DHCP, DNS e linea funzionano: si guarda il suo client, la sua porta o il suo account. Se succede a **tutti**, è inutile toccare i client: il guasto sta in qualcosa che hanno in comune. Una risposta di due secondi esclude metà delle cause. Rileggi [52.4](#l52_4) e [52.5](#l52_5).

<a id="s-v-l52-09"></a>
### Soluzione V-L52-09

Il **gateway** `10.20.20.1` non è nella rete del PC (`10.20.10.0/24`): è quello degli ospiti. La stampante è locale, quindi funziona senza gateway; Internet no. Rimedio: tornare al **DHCP**, oppure scrivere `10.20.10.1`. Rileggi [23.6 in L23](L23_client.md#l23_6).

<a id="s-v-l52-10"></a>
### Soluzione V-L52-10

SNR = −74 − (−93) = **19 dB**. Per navigare può bastare, ma per una **videochiamata** i riferimenti sono 25 dB di SNR e −67 dBm di segnale: qui sono sotto entrambi, quindi aspettati scatti. Rileggi [49.4 in L49](L49_wifi_radio.md#l49_4).

<a id="s-v-l52-11"></a>
### Soluzione V-L52-11

**Risposta corretta: C.**

- **A.** Il vecchio terminale resterebbe fuori.
- **B.** Enterprise chiede 802.1X, che il terminale non conosce.
- **C.** Corretta: lo stesso SSID accetta entrambi. In alternativa, una rete separata per i dispositivi vecchi.
- **D.** È superato: abbasserebbe la sicurezza senza motivo, visto che il terminale conosce WPA2.

Rileggi [51.6 in L51](L51_sicurezza_wifi.md#l51_6).

<a id="s-v-l52-12"></a>
### Soluzione V-L52-12

**Risposta corretta: A.**

- **A.** Corretta: il blocco link-local è `169.254.0.0/16`, quindi i due sono vicini.
- **B.** La maschera è `/16`, non `/24`.
- **C.** Funzionano, ma solo fra vicini della stessa rete locale.
- **D.** Un gateway non serve fra vicini, e comunque i router non inoltrano questi indirizzi.

Rileggi [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

---

<a id="l52_k"></a>
## 52.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L52-01 | I quattro passaggi del Wi-Fi prima dell'indirizzo? | Vedo l'SSID, mi autentico, il segnale è buono, è la rete giusta |
| K-L52-02 | Stato del Wi-Fi su Windows? | `netsh wlan show interfaces` |
| K-L52-03 | Stato del Wi-Fi su macOS? | Opzione + clic sull'icona; `sudo wdutil info` |
| K-L52-04 | Reti visibili su Linux? | `nmcli dev wifi` (segnale in percentuale) |
| K-L52-05 | Spia accesa e `169.254` su una presa sola? | Porta nella VLAN sbagliata |
| K-L52-06 | Internet sì, stampante interna no? | Rete sbagliata (ospiti) o filtro: guarda SSID e indirizzo IP |
| K-L52-07 | La password della rete è cambiata: che cosa fai sul client? | Dimentica la rete salvata e ricollegati |
| K-L52-08 | Tutti gli utenti Enterprise fuori, Personal funziona? | Server RADIUS, shared secret o certificato |
| K-L52-09 | Perché una prenotazione DHCP smette di funzionare dopo un aggiornamento? | Il client usa un MAC privato diverso da quello registrato |
| K-L52-10 | Qual è la prima domanda da fare? | «Succede solo a te?» |

---

<a id="l52_f"></a>
## Fonti della lezione

- Microsoft, documentazione di `netsh wlan` e note sui permessi di posizione per le informazioni Wi-Fi in Windows 11. Il messaggio sull'autorizzazione di posizione è stato letto su un Windows 11 in italiano il 20/12/2026.
- Apple, *Utilizzare Diagnostica Wireless sul Mac* e *Usare indirizzi Wi-Fi privati sui dispositivi Apple*; pagina di manuale di `wdutil` (copia non ufficiale) (la guida Apple descrive macOS 27). Le voci di *Indirizzo Wi-Fi privato* vengono dalla pagina di supporto Apple 102509 (consultata il 20/12/2026). L'abbandono di `airport` e la scritta `<redacted>` risultano per ora da discussioni di utenti e sviluppatori: da confermare su un Mac (non riscontrato).
- Pagine di manuale di `nmcli` e `nm-settings-nmcli` (NetworkManager), `iw` e `wpa_supplicant`.
- NetworkManager, *NMSettingIP4Config* (proprietà `link-local`: se non è impostata diversamente, l'indirizzo `169.254` si attiva solo con il metodo `link-local`, non con il DHCP), https://networkmanager.dev/docs/libnm/latest/NMSettingIP4Config.html.
- Apple, *Inizializzare o rimuovere le impostazioni della rete Wi-Fi sul Mac* e *Impostazioni Wi-Fi sul Mac* (Manuale Utente del Mac): *Avanzate*, *Altre reti*, *Dissocia questa rete*, https://support.apple.com/it-it/guide/mac-help/mchl6129bcb2/mac e https://support.apple.com/it-it/guide/mac-help/mh11935/mac.
- Microsoft Learn, *Configurare profili e impostazioni EAP*: il percorso *Gestisci reti note → Aggiungi rete*, https://learn.microsoft.com/it-it/windows-server/networking/technologies/extensible-authentication-protocol/configure-eap-profiles.
- Cisco, *Consolidated Command Reference, Catalyst 2960-X, IOS 15.2(7)E*, «Interface and Hardware Commands»: `show interfaces switchport`.
- D. Eastlake, J. Abley, Y. Li, *IANA Considerations and IETF Protocol and Documentation Usage for IEEE 802 Parameters*, RFC 9542, 2024 (MAC di documentazione `00-00-5E-00-53-xx`); sostituisce la RFC 7042 del 2013.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.6.

Il Coworking Ponte Vecchio e le cinque persone sono inventati. Gli output sono ricostruiti e abbreviati, da confrontare con sistemi reali: etichette e colonne cambiano con versione e lingua. I MAC `00:00:5e:00:53:xx` sono riservati alla documentazione; `d2:7f:31:08:a4:6e` è un esempio di indirizzo locale. Le password sono esempi da laboratorio.

---

[← Lezione 51 · Sicurezza Wi-Fi](L51_sicurezza_wifi.md) · [Indice](../README.md#indice) · [Lezione 53 · Pensare la sicurezza →](L53_sicurezza_concetti.md)
