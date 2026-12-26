<a id="l57"></a>
# Lezione 57 · Port security e storm control

*Parte VIII · Difendere la rete*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti, laboratorio compreso. La pausa naturale è dopo il paragrafo 57.5. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio 57.8. |
| **Prima di questa lezione** | [L27 VLAN e porte di accesso](L27_vlan.md#l27_4) (porte di accesso) e [L12 Come uno switch impara e inoltra](L12_switch.md#l12_2) (tabella MAC). Aiuta aver visto lo stato err-disabled in [31.6](L31_rapid_pvst.md#l31_6). |
| **Esame CCNA v2.0** | 4.7.c: configurare lo storm control. 4.7.e: configurare la port security. (Qui impari anche a verificarli.) |

**Alla fine di questa lezione saprai:**

1. spiegare che cosa protegge la **port security**: un numero massimo di indirizzi MAC per porta;
2. configurarla con `maximum`, indirizzi statici e **sticky**;
3. distinguere con esattezza le tre **violazioni**, `protect`, `restrict` e `shutdown`: traffico, contatore, log, stato della porta;
4. riconoscere una porta **err-disabled** e riattivarla, a mano o con `errdisable recovery`;
5. leggere `show port-security interface` e `show port-security address`;
6. configurare e verificare lo **storm control** per il broadcast, con soglie e azioni.

---

<a id="l57_1"></a>
## 57.1 Il problema di oggi: lo switch portato da casa

Lasciamo l'officina per un caso inventato. Lo **Studio di architettura Sarti** ha dodici postazioni, ciascuna con una presa a muro che arriva a una porta dello switch `SW-STUDIO`, un Catalyst con IOS XE. Il sistemista dello studio ha attivato la port security su tutte le porte delle scrivanie: **un solo** indirizzo MAC per porta, imparato e ricordato (*sticky*).

Lunedì mattina Davide, l'ultimo arrivato, vuole usare il portatile **e** la piccola stampante che si è portato da casa. La presa è una sola. Così porta da casa anche uno switch da cinque porte, non gestito: presa a muro → switch di casa → portatile e stampante. Il PC fisso dello studio lo stacca, «tanto oggi non mi serve».

Dopo un secondo, il portatile dice «Rete non identificata, nessun accesso a Internet»: il cavo verso lo switch di casa funziona, ma oltre non risponde nessuno. Il LED della porta, nell'armadio, **non è più verde** (su molti Catalyst diventa ambra). Davide prova a ricollegare il PC fisso dello studio: niente nemmeno lì.

<a id="l57_p"></a>
### Prova a indovinare

<a id="p-l57-01"></a>
**Prova a indovinare · P-L57-01** · *previsione*

La porta di Davide ammette un solo MAC, già imparato (quello del PC fisso), con le impostazioni predefinite della violazione. Che cosa succede quando arriva il primo frame del portatile?

- **A.** Il portatile non passa; il PC fisso, ricollegato, funziona di nuovo.
- **B.** La porta si spegne in uno stato d'errore e non passa più niente.
- **C.** Lo switch scrive un avviso, ma lascia passare tutto.
- **D.** Lo switch dimentica il MAC del PC fisso e impara quello del portatile.

<a id="p-l57-02"></a>
**Prova a indovinare · P-L57-02** · *previsione*

Il sistemista vorrebbe una modalità più gentile: il traffico estraneo scartato, la porta sempre accesa per il dispositivo giusto, ma un **messaggio nel log** e un **contatore** che sale, così se ne accorge. Quale modalità sceglie?

- **A.** `protect`
- **B.** `shutdown`
- **C.** `restrict`
- **D.** Nessuna: per avere il log bisogna spegnere la porta.

Le risposte arriveranno nei paragrafi 57.4 e 57.5.

<a id="l57_r"></a>
### Cosa ti serve già sapere

<a id="r-l57-01"></a>
**Controllo lampo · R-L57-01**

Da quale campo del frame uno switch impara un indirizzo MAC, e che cosa scrive nella tabella?

<details>
<summary>Riscontro</summary>

Dal **MAC di origine**: scrive la coppia MAC → porta (e la VLAN). Rileggi [12.2 in L12](L12_switch.md#l12_2).

</details>

<a id="r-l57-02"></a>
**Controllo lampo · R-L57-02**

Quali due comandi rendono la porta Gi1/0/7 una porta di accesso nella VLAN 10?

<details>
<summary>Riscontro</summary>

Nella configurazione dell'interfaccia: `switchport mode access` e `switchport access vlan 10`. Rileggi [27.4 in L27](L27_vlan.md#l27_4).

</details>

<a id="r-l57-03"></a>
**Controllo lampo · R-L57-03**

Che cosa vuol dire che una porta è in stato **err-disabled**, e qual è il modo più semplice per riaccenderla?

<details>
<summary>Riscontro</summary>

Lo switch l'ha **spenta da sé** perché ha rilevato un problema (con BPDU guard, per esempio, una BPDU su una porta PortFast). Resta spenta finché qualcuno non la riaccende con `shutdown` e poi `no shutdown`, dopo aver tolto la causa. Rileggi [31.6 in L31](L31_rapid_pvst.md#l31_6).

</details>

---

<a id="l57_2"></a>
## 57.2 L'idea: contare i MAC su una porta

Una presa a muro è una porta aperta sulla rete. Chiunque attacchi un cavo ottiene accesso alla VLAN di quella porta: un ospite con il portatile, un dispositivo non autorizzato, uno switch che moltiplica la presa.

La **port security** fa una cosa semplice: tiene, per ogni porta, un elenco di **indirizzi MAC sicuri** (*secure MAC addresses*) e un **numero massimo**. Se arriva un frame con un MAC di origine che non è nell'elenco, e l'elenco è già pieno, è una **violazione** (*violation*), e lo switch reagisce. C'è violazione anche in un secondo caso: un MAC già sicuro su una porta compare su un'altra porta con port security della stessa VLAN, anche se lì c'è ancora posto.

Gli indirizzi sicuri si ottengono in tre modi.

<a id="t-l57-01"></a>
**Tabella 57.1 · T-L57-01** · i tre tipi di indirizzi sicuri

| Tipo | Come nasce | Dove sta | Dopo un riavvio |
| --- | --- | --- | --- |
| **Statico** | lo scrivi tu: `switchport port-security mac-address 5c26.0a7b.11f0` | nella running-config | resta, se hai salvato |
| **Dinamico** | lo switch impara i primi MAC che vede, fino al massimo | solo in memoria | **perso**: lo switch reimpara. Su molti modelli si perde anche quando il collegamento cade |
| **Sticky** | lo switch impara i primi MAC che vede e **li scrive** nella running-config | nella running-config | resta, **se hai salvato** la configurazione |

Lo sticky unisce i vantaggi dei primi due: non devi trascrivere i MAC a mano, ma una volta imparati restano «incollati» (*sticky*) alla porta.

> **Nel mondo reale · Un limite, non una serratura.** Un MAC si cambia via software in pochi secondi: chi conosce il MAC del PC fisso può copiarlo. La port security ferma gli errori e gli abusi più comuni (lo switch di casa, il portatile dell'ospite, il dispositivo spostato), non un attaccante preparato. Per autenticare davvero chi si collega serve **802.1X**, che hai incontrato per il Wi-Fi in [51.5](L51_sicurezza_wifi.md#l51_5) e che esiste anche per le porte cablate ([L73](L73_sicurezza_avanzata.md#l73)).

<a id="q-l57-01"></a>
**Ferma e prova · Q-L57-01** · *scelta singola*

Il sistemista configura la port security con indirizzi **dinamici**, massimo 1, e salva la configurazione. Il PC fisso si collega e lavora tutto il giorno. Di notte manca la corrente. Il giorno dopo, Davide collega per primo il suo portatile alla presa. Che cosa succede?

- **A.** Violazione: lo switch ricorda il MAC del PC fisso.
- **B.** Violazione, perché i MAC dinamici restano nella startup-config.
- **C.** Nessuna violazione, perché la port security si disattiva al riavvio.
- **D.** Nessuna violazione: il portatile diventa l'indirizzo sicuro.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Gli indirizzi dinamici stanno solo in memoria: dopo il riavvio sono spariti.
- **B.** I dinamici non vengono mai scritti nella configurazione; gli sticky sì.
- **C.** La port security è nella configurazione salvata e resta attiva; sono gli indirizzi imparati a sparire. (Senza salvare, sparirebbe anche lei.)
- **D.** Corretta: dopo il riavvio l'elenco è vuoto, e il primo MAC visto occupa il posto libero. È il motivo per cui si usa lo sticky, e si salva.

</details>

---

<a id="l57_3"></a>
## 57.3 Configurare la port security

Ecco la porta di Davide, `Gi1/0/7`, come l'ha configurata il sistemista:

```
SW-STUDIO(config)# interface GigabitEthernet1/0/7
SW-STUDIO(config-if)# description Postazione-Davide
SW-STUDIO(config-if)# switchport mode access
SW-STUDIO(config-if)# switchport access vlan 10
SW-STUDIO(config-if)# switchport port-security
SW-STUDIO(config-if)# switchport port-security maximum 1
SW-STUDIO(config-if)# switchport port-security mac-address sticky
SW-STUDIO(config-if)# switchport port-security violation shutdown
```

Riga per riga:

- `switchport mode access`: la port security vuole una porta di **accesso** (o un trunk configurato a mano). Su una porta lasciata in modalità **dinamica**, la negoziazione automatica del trunk (DTP), IOS rifiuta il comando con un messaggio come `Command rejected: GigabitEthernet1/0/7 is a dynamic port.`. Non si può attivare nemmeno su un EtherChannel (L32);
- `switchport port-security`: **accende** la funzione. Senza questa riga la funzione resta spenta, anche se hai scritto tutte le altre;
- `maximum 1`: al massimo un indirizzo sicuro. È anche il valore **predefinito**;
- `mac-address sticky`: impara i MAC e li scrive nella running-config;
- `violation shutdown`: la reazione alla violazione. È anche il valore **predefinito**: la riga serve solo a renderlo evidente.

Dopo che il PC fisso ha mandato il primo frame, nella running-config compare una riga che non hai scritto tu:

```
interface GigabitEthernet1/0/7
 …
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky 5c26.0a7b.11f0
```

E lo stato della porta:

```
SW-STUDIO# show port-security interface GigabitEthernet1/0/7
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 5c26.0a7b.11f0:10
Security Violation Count   : 0
```

Le righe da guardare: **Port Security** (accesa o no), **Port Status** (`Secure-up` = tutto bene), **Violation Mode**, **Maximum** e **Total**, **Sticky**, l'**ultimo MAC visto** con la sua VLAN, e il **contatore delle violazioni**. *Aging Time 0* vuol dire che gli indirizzi sicuri non scadono mai (lo vedrai in 57.6).

> **Errore tipico · Tutto configurato, niente acceso.** Scrivi `maximum`, `sticky` e `violation`, ma dimentichi la riga `switchport port-security` da sola. La funzione resta spenta, e `show port-security interface` risponde `Port Security : Disabled`. Controlla sempre quella prima riga.

<a id="q-l57-02"></a>
**Ferma e prova · Q-L57-02** · *trova l'errore*

Su una porta nuova un collega scrive soltanto:

```
interface GigabitEthernet1/0/9
 switchport port-security
```

IOS risponde `Command rejected: GigabitEthernet1/0/9 is a dynamic port.`. Che cosa manca, e quali valori avrà la port security quando la correggerà, se non aggiunge altro?

<details>
<summary>Riscontro</summary>

Manca `switchport mode access` (con la VLAN giusta, `switchport access vlan …`): la porta è ancora nella modalità dinamica predefinita. Corretta la modalità, `switchport port-security` con i valori predefiniti vuol dire: **massimo 1** indirizzo, **dinamico** (non sticky), violazione **shutdown**, nessuna scadenza.

</details>

---

<a id="l57_4"></a>
## 57.4 Le tre violazioni: `protect`, `restrict`, `shutdown`

Quando arriva un frame con un MAC nuovo e l'elenco è pieno, lo switch fa una di tre cose, a scelta con `switchport port-security violation`. Le differenze sono poche ma precise, e all'esame contano tutte.

<a id="t-l57-02"></a>
**Tabella 57.2 · T-L57-02** · le tre modalità a confronto

| | `protect` | `restrict` | `shutdown` (predefinita) |
| --- | --- | --- | --- |
| Frame dal MAC estraneo | scartati | scartati | scartati, e con loro **tutto** |
| Traffico dei MAC sicuri | continua | continua | **si ferma**: porta spenta |
| Messaggio syslog | **no** | **sì** | **sì** |
| Notifica SNMP (trap), se abilitata | no | sì | dipende dal modello |
| *Security Violation Count* | **non aumenta** | **aumenta** a ogni violazione | passa a **1** (poi la porta è spenta) |
| Stato della porta | `Secure-up` | `Secure-up` | **err-disabled**, `Secure-shutdown` |

In parole:

- **`protect`** scarta in silenzio. Nessuno lo saprà mai, a parte l'utente che non naviga. Utile dove il silenzio è accettabile; scomodo quando devi capire che cosa succede.
- **`restrict`** scarta, **conta** e **scrive nel log**. La porta resta accesa per il dispositivo autorizzato.
- **`shutdown`** spegne la porta alla prima violazione e la mette in **err-disabled**. È la più sicura e la più rumorosa: smette di funzionare anche il dispositivo autorizzato.

> **All'esame · La riga del log in `shutdown`.** I documenti Cisco non sono d'accordo fra loro: per la modalità `shutdown`, la tabella delle guide di configurazione di vari Catalyst scrive «no» alle colonne syslog e trap, mentre altri documenti Cisco dicono «sì». In pratica lo spegnimento lascia sempre una traccia nel log, il messaggio `%PM-4-ERR_DISABLE` di 57.5. I due punti su cui non c'è discussione: il contatore aumenta e la porta va in err-disabled.

Esiste anche una quarta variante, `shutdown vlan`, che su alcuni switch spegne solo la VLAN in cui è avvenuta la violazione (utile sulle porte con il telefono IP e il PC in due VLAN). Per l'esame bastano le tre principali.

Ecco la risposta a **P-L57-02**: è la **C**, `restrict`. `protect` (**A**) scarta ma non lascia traccia: niente log, contatore fermo. `shutdown` (**B**) lascia traccia ma spegne la porta, quindi non è «gentile». Non serve spegnere la porta per avere il log (**D**): `restrict` lo scrive tenendola accesa.

Ecco come appare nel log una porta in `restrict` (il messaggio può ripetersi, finché arrivano frame estranei):

```
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address a0ce.c8d4.2e01 on port GigabitEthernet1/0/7.
```

<a id="es-l57-01"></a>
**Esempio svolto · ES-L57-01** · dieci frame estranei, tre porte

Tre porte uguali (massimo 1, MAC sicuro già imparato, contatore a 0) ricevono ciascuna, dallo stesso intruso, **dieci** frame. Poi il dispositivo autorizzato manda un frame.

| | `protect` | `restrict` | `shutdown` |
| --- | --- | --- | --- |
| Frame estranei inoltrati | 0 | 0 | 0 |
| *Security Violation Count* dopo i dieci frame | resta 0 | è salito | 1 |
| Messaggi `PSECURE_VIOLATION` nel log | nessuno | sì, anche più di uno | sì, più l'err-disabled |
| *Port Status* | `Secure-up` | `Secure-up` | `Secure-shutdown` |
| Il frame del dispositivo autorizzato passa? | sì | sì | **no** |

Con `shutdown` il contatore si ferma a 1: dopo il primo frame la porta è spenta, e gli altri nove non arrivano nemmeno a essere esaminati.

**Il ragionamento in breve:** chiediti tre cose: la porta resta accesa? Il contatore sale? C'è traccia nel log? `protect` risponde sì, no, no; `restrict` sì, sì, sì; `shutdown` no, una volta, sì.

<a id="f-l57-01"></a>
**Figura 57.1**

![Tre porte di switch ricevono lo stesso frame da un MAC non autorizzato. Con protect il frame viene scartato senza registrazioni; con restrict viene scartato, il contatore delle violazioni aumenta e compare un messaggio nel log; con shutdown la porta passa in err-disabled e non lascia passare più nulla.](../figure/L57/F-L57-01.svg)

Lo stesso frame estraneo e tre reazioni diverse: `protect` lo scarta in silenzio, `restrict` lo scarta e lo registra, `shutdown` spegne la porta.

<a id="q-l57-03"></a>
**Ferma e prova · Q-L57-03** · *abbinamento*

Abbina l'osservazione alla modalità di violazione configurata sulla porta.

| Osservazione | Modalità |
| --- | --- |
| 1. Il contatore delle violazioni è a 37, la porta è `Secure-up` | a. `protect` |
| 2. Il contatore è a 0, ma un dispositivo nuovo non naviga | b. `restrict` |
| 3. Il contatore è a 1, la porta è `Secure-shutdown` | c. `shutdown` |

<details>
<summary>Riscontro</summary>

**1–b, 2–a, 3–c.** Solo `restrict` fa salire il contatore tenendo la porta accesa; `protect` scarta senza contare; `shutdown` conta la prima violazione e spegne la porta.

</details>

---

<a id="l57_5"></a>
## 57.5 Err-disabled e il ritorno in servizio

Torniamo da Davide. La porta è in `shutdown`, e il primo frame del portatile è una violazione. Nel log dello switch:

```
%PM-4-ERR_DISABLE: psecure-violation error detected on Gi1/0/7, putting Gi1/0/7 in err-disable state
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address a0ce.c8d4.2e01 on port GigabitEthernet1/0/7.
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/7, changed state to down
%LINK-3-UPDOWN: Interface GigabitEthernet1/0/7, changed state to down
```

Ecco la risposta a **P-L57-01**: è la **B**. Con la violazione predefinita, `shutdown`, la porta passa in **err-disabled**: non passa più niente, nemmeno il PC fisso ricollegato, che pure ha il MAC sicuro. Non è la **A**: tenere fuori solo il dispositivo estraneo è il comportamento di `protect` e `restrict`. Lo switch non ignora la violazione (**C**) e non sostituisce il MAC sticky con quello nuovo (**D**): l'elenco è pieno, e il MAC sticky resta finché non lo togli tu.

Come la riconosci:

```
SW-STUDIO# show interfaces status err-disabled
Port      Name               Status       Reason               Err-disabled Vlans
Gi1/0/7   Postazione-Davide  err-disabled psecure-violation

SW-STUDIO# show port-security interface GigabitEthernet1/0/7
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
…
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : a0ce.c8d4.2e01:10
Security Violation Count   : 1
```

Il MAC sicuro (sticky) è ancora il PC fisso; l'**ultimo MAC visto** è il portatile, che ha causato la violazione.

**Riaccenderla a mano.** Prima togli la causa (lo switch di casa), poi:

```
SW-STUDIO(config)# interface GigabitEthernet1/0/7
SW-STUDIO(config-if)# shutdown
SW-STUDIO(config-if)# no shutdown
```

Se lo switch di casa è ancora lì, la porta torna in err-disabled al primo frame del portatile.

**Riaccenderla da sola.** Con il recupero automatico, lo switch riprova dopo un intervallo:

```
SW-STUDIO(config)# errdisable recovery cause psecure-violation
SW-STUDIO(config)# errdisable recovery interval 300
```

L'intervallo predefinito è proprio **300 secondi**. Il comando vale per tutte le porte messe in err-disabled per quella causa. Per controllare:

```
SW-STUDIO# show errdisable recovery
ErrDisable Reason            Timer Status
-----------------            --------------
…
psecure-violation            Enabled
…
Timer interval: 300 seconds

Interfaces that will be enabled at the next timeout:

Interface       Errdisable reason       Time left(sec)
---------       -----------------       --------------
Gi1/0/7         psecure-violation          273
```

Quando il tempo scade, nel log compare `%PM-4-ERR_RECOVER: Attempting to recover from psecure-violation err-disable state on Gi1/0/7`. Se la causa è ancora presente, la porta ricade in err-disabled: il recupero automatico non risolve niente, evita solo una telefonata se il problema era passeggero.

> **Nel mondo reale · Come finisce la storia di Davide.** Il sistemista toglie lo switch di casa e riaccende la porta: il PC fisso torna a funzionare. Per il portatile e la stampante ci sono due strade, entrambe decise da chi gestisce la rete, non da Davide: una seconda presa, oppure, al posto di quello di casa, uno switch fornito dallo studio, con `maximum` portato a 3 su quella porta: PC fisso, portatile e stampante. Uno switch non gestito portato da casa non manda BPDU, quindi BPDU guard non l'avrebbe fermato; la port security sì.

<a id="cg-l57-01"></a>
**Caso guidato · CG-L57-01** · leggere il riepilogo

Il giorno dopo, il sistemista lancia:

```
SW-STUDIO# show port-security
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
                (Count)       (Count)          (Count)
---------------------------------------------------------------------------
    Gi1/0/5              1            1                  0         Shutdown
    Gi1/0/7              3            3                  0         Shutdown
    Gi1/0/8              1            1                 52         Restrict
    Gi1/0/9              1            1                  0          Protect
---------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 2
Max Addresses limit in System (excluding one mac per port) : 4096
```

1. Quale strada ha scelto il sistemista per Davide? **____**
2. Su quale porta qualcuno sta provando, adesso o di recente, un dispositivo non autorizzato? Come lo sai? **____**
3. Sulla Gi1/0/9 il contatore è 0. Puoi concludere che nessuno ci ha mai collegato un dispositivo estraneo? **____**

<details>
<summary>Riscontro</summary>

1. Sulla **Gi1/0/7** il massimo è 3 e i MAC sicuri sono 3: ha messo uno switch dello studio e alzato il massimo per PC fisso, portatile e stampante.
2. Sulla **Gi1/0/8**: in `restrict` il contatore sale a ogni violazione, ed è a **52**. Nel log troverai i messaggi `PSECURE_VIOLATION` con il MAC del dispositivo.
3. **No**: la Gi1/0/9 è in `protect`, che non fa salire il contatore. Un dispositivo estraneo sarebbe stato scartato in silenzio.

Il totale «escludendo un MAC per porta» è 2: i due MAC in più della Gi1/0/7. Il limite di sistema (qui 4096) dipende dal modello.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: quale modalità scarta senza contare? Quale spegne la porta? Come si riaccende una porta err-disabled?

---

<a id="l57_6"></a>
## 57.6 Sticky, scadenza e telefoni

Alcuni dettagli che fanno la differenza nella vita di tutti i giorni.

**Lo sticky va salvato.** I MAC sticky sono nella **running-config**. Se lo switch si riavvia prima di un `copy running-config startup-config`, al riavvio non ci sono più e lo switch reimpara i primi MAC che vede, come in Q-L57-01.

**Togliere un MAC sticky.** Se il PC fisso viene sostituito, il MAC nuovo è una violazione. Due modi per liberare il posto:

```
SW-STUDIO(config-if)# no switchport port-security mac-address sticky 5c26.0a7b.11f0
```

oppure, dalla modalità privilegiata, `clear port-security sticky interface GigabitEthernet1/0/7`. Il nuovo PC verrà imparato al primo frame.

**Elenco degli indirizzi sicuri di tutto lo switch** (qui, delle quattro porte di CG-L57-01, solo le righe della Gi1/0/7):

```
SW-STUDIO# show port-security address
               Secure Mac Address Table
-----------------------------------------------------------------------------
Vlan    Mac Address       Type                          Ports   Remaining Age
                                                                   (mins)
----    -----------       ----                          -----   -------------
  10    3c2a.f4e1.9b07    SecureSticky                  Gi1/0/7        -
  10    5c26.0a7b.11f0    SecureSticky                  Gi1/0/7        -
  10    a0ce.c8d4.2e01    SecureSticky                  Gi1/0/7        -
…
-----------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 2
Max Addresses limit in System (excluding one mac per port) : 4096
```

**Scadenza** (*aging*). Con `switchport port-security aging time 60` gli indirizzi sicuri **dinamici** scadono dopo 60 minuti: in modo `absolute` (predefinito) dopo 60 minuti comunque, in modo `inactivity` (`aging type inactivity`) dopo 60 minuti senza traffico. Serve, per esempio, per una presa in sala riunioni usata da persone diverse. Gli sticky non scadono.

**Telefono e PC sulla stessa presa.** Sulle scrivanie dell'officina il PC sta dietro al telefono IP ([29.4](L29_bordo_rete.md#l29_4)): la porta vede **due** dispositivi legittimi, il PC nella VLAN 10 e il telefono nella VLAN voce 50. Con il massimo predefinito, 1, il secondo che parla è una violazione, e con `shutdown` si spengono tutti e due. Per questo, su una porta con la voice VLAN, il massimo va portato **almeno a 2**:

```
SW1-UFFICIO(config)# interface FastEthernet0/1
SW1-UFFICIO(config-if)# switchport port-security maximum 2
SW1-UFFICIO(config-if)# switchport port-security violation restrict
SW1-UFFICIO(config-if)# switchport port-security
```

Su alcuni switch il MAC del telefono può essere imparato anche nella VLAN dei dati, oltre che nella VLAN voce. Viene allora contato due volte, una per VLAN, e il massimo giusto diventa **3**. Come lo scopri? Con `show port-security address`, che mostra la VLAN accanto a ogni MAC. Si può anche fissare un limite per ciascuna VLAN, con `maximum 1 vlan access` e `maximum 1 vlan voice`. Attenzione infine allo sticky: alcuni modelli non lo accettano nella VLAN voce.

<a id="q-l57-04"></a>
**Ferma e prova · Q-L57-04** · *vero o falso, con motivazione*

«Con `mac-address sticky`, gli indirizzi imparati sopravvivono a un riavvio dello switch anche senza salvare la configurazione.»

<details>
<summary>Riscontro</summary>

**Falso.** Gli sticky vengono scritti nella **running-config**, che si perde al riavvio. Sopravvivono solo se salvi con `copy running-config startup-config`.

</details>

---

<a id="l57_7"></a>
## 57.7 Storm control: un tetto al broadcast

In [30.2](L30_stp.md#l30_2) hai visto che cos'è una **tempesta di broadcast** (*broadcast storm*): un anello di cavi, frame che girano senza fine, switch e PC sommersi. STP previene gli anelli fra switch, ma non tutto: una scheda di rete guasta che urla broadcast, un anello creato con uno switch non gestito sotto una scrivania, un software impazzito.

Lo **storm control** mette un tetto. Per ogni porta, e per ciascun tipo di traffico (broadcast, multicast, unicast), misura **ogni secondo** il traffico **in ingresso**. Se raggiunge la soglia, reagisce. Attenzione: sui Catalyst 9300 `storm-control unicast` conta tutto l'unicast, anche quello normale; per limitare solo l'unicast sconosciuto (L12) c'è la parola chiave `unknown-unicast`.

```
SW-STUDIO(config)# interface GigabitEthernet1/0/7
SW-STUDIO(config-if)# storm-control broadcast level 5.00 3.00
SW-STUDIO(config-if)# storm-control action trap
```

- `storm-control broadcast level 5.00 3.00`: soglia **alta** (*rising*) al **5%** della velocità della porta, soglia **bassa** (*falling*) al 3%. Se il broadcast raggiunge il 5%, lo switch **blocca il broadcast** che entra da quella porta, tutto, non solo la parte in eccesso; ricomincia a inoltrarlo quando scende sotto il 3%. Il resto del traffico passa. Se scrivi una sola soglia, la bassa è uguale all'alta.
- In alternativa alla percentuale: `level pps 500 300` (pacchetti al secondo) o `level bps …` (bit al secondo), dove la piattaforma lo permette.
- `storm-control action`: che cosa fare **in più**. Senza azioni configurate, lo switch si limita a **filtrare**, cioè a bloccare quel tipo di traffico come appena descritto. Con `trap` manda anche una notifica SNMP ([47.3](L47_snmp.md#l47_3)). Con `shutdown` mette la porta in **err-disabled**, come la port security (causa `storm-control`, recuperabile con `errdisable recovery cause storm-control`).

Per verificare:

```
SW-STUDIO# show storm-control GigabitEthernet1/0/7 broadcast
Interface  Filter State   Upper        Lower        Current
---------  -------------  -----------  -----------  ----------
Gi1/0/7    Forwarding         5.00%        3.00%        0.12%
```

*Filter State* `Forwarding` vuol dire «sotto la soglia, tutto inoltrato»; durante una tempesta diventa `Blocking`. *Current* è il livello attuale di quel traffico in ingresso. Quando la soglia scatta, nel log trovi un messaggio come:

```
%STORM_CONTROL-3-FILTERED: A Broadcast storm detected on Gi1/0/7. A packet filter action has been applied on the interface.
```

**Che soglia scegliere?** Su una porta d'ufficio il broadcast normale (ARP, DHCP, qualche annuncio) è una frazione minima della velocità: lo vedi nella colonna *Current*. Una soglia troppo bassa scarta anche ARP e DHCP legittimi nei momenti di punta (tutti accendono il PC alle 8:30); una troppo alta non protegge niente. Si parte osservando *Current* per qualche giorno e si sceglie una soglia con un buon margine.

<a id="t-l57-03"></a>
**Tabella 57.3 · T-L57-03** · port security e storm control a confronto

| | Port security | Storm control |
| --- | --- | --- |
| Che cosa conta | **quanti MAC** diversi usano la porta | **quanto traffico** di un tipo entra dalla porta |
| Protegge da | dispositivi non autorizzati, switch aggiunti | tempeste di broadcast, multicast o unicast |
| Reazione predefinita | `shutdown` (err-disabled) | bloccare quel tipo di traffico finché non cala |
| Verifica | `show port-security interface` | `show storm-control` |

<a id="q-l57-05"></a>
**Ferma e prova · Q-L57-05** · *scelta singola*

Una porta ha `storm-control broadcast level 10.00` e nessuna `storm-control action`. Il broadcast in ingresso sale al 40% per un minuto. Che cosa succede?

- **A.** Lo switch blocca solo il broadcast, finché non cala.
- **B.** La porta va in err-disabled.
- **C.** Lo switch manda solo una trap SNMP, senza scartare niente.
- **D.** Niente: senza `action` lo storm control non fa nulla.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: l'azione predefinita è filtrare il tipo di traffico che ha raggiunto la soglia, finché non torna sotto la soglia bassa (qui uguale all'alta, 10%). La porta resta accesa e il resto del traffico passa.
- **B.** L'err-disabled arriva solo con `storm-control action shutdown`.
- **C.** La trap si aggiunge solo con `action trap`, e comunque non sostituisce il filtro.
- **D.** Il filtro funziona anche senza azioni configurate.

</details>

<a id="ct-l57-01"></a>
**Caso tuo · CT-L57-01** · la sala riunioni

Nello Studio Sarti la presa della sala riunioni (`Gi1/0/12`, VLAN 10) è usata ogni giorno da clienti diversi con il loro portatile, uno per volta, per proiettare. Il sistemista vuole: un solo dispositivo per volta; nessun lavoro manuale quando cambia il cliente; nessuna porta spenta per errore; una traccia nel log se qualcuno ci attacca uno switch; un tetto al broadcast al 10%. Scrivi la configurazione dell'interfaccia e motiva le scelte.

<details>
<summary>Soluzione</summary>

```
interface GigabitEthernet1/0/12
 description Sala-riunioni
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security aging time 10
 switchport port-security aging type inactivity
 storm-control broadcast level 10.00
```

- **Niente sticky**: i portatili cambiano ogni giorno; con indirizzi **dinamici** che scadono dopo 10 minuti di silenzio, il cliente successivo viene imparato da solo. Su molti switch gli indirizzi dinamici si cancellano anche quando il collegamento va giù (cavo staccato); la scadenza copre i casi in cui il collegamento resta su, per esempio con una base di aggancio sempre collegata.
- **`restrict`**: scarta il secondo dispositivo, lascia accesa la porta per il primo e scrive nel log.
- **`maximum 1`**: un solo dispositivo per volta (è anche il predefinito; scriverlo lo rende evidente).
- **Storm control** al 10%, con l'azione predefinita (filtrare).

Varianti accettabili: `aging type absolute` con un tempo adatto alla durata delle riunioni. Nella realtà, per una sala aperta ai clienti, si userebbe spesso una VLAN separata, come quella degli ospiti.

</details>

---

<a id="l57_8"></a>
## 57.8 Laboratorio: le porte dell'area dei ponti

Torniamo all'officina, al terzo passo del piano di Marta ([53.7](L53_sicurezza_concetti.md#l53_7)): le porte degli switch. `SW3-OFFICINA` sta nell'area dei ponti, dove passano clienti, fornitori e rappresentanti. Sulla sua porta Fa0/2 c'è la **stazione di diagnosi** (VLAN 30, `192.168.10.210`); i due trunk verso SW1 e SW2 sono sulle Gi0/1 e Gi0/2, tutte le altre porte sono libere. Il tecnico ti chiede di chiudere la stazione di diagnosi al suo solo MAC e di parcheggiare le porte libere, come previsto dal piano: VLAN 998 e porta spenta.

<a id="a-l57-01"></a>
**Attività · A-L57-01** · port security sulla stazione di diagnosi in Packet Tracer

Usa il file `L57_port_security.pkt`. Se non ce l'hai: uno switch **2960-24TT** chiamato `SW3-OFFICINA`; sulla Fa0/2 un PC «Stazione-diagnosi» (`192.168.10.210/28`); sulla Fa0/3 un PC «PC-prova» (`192.168.10.212/28`); tutte e due le porte in VLAN 30. In Packet Tracer non serve il router: le prove sono fra i due PC.

1. Crea le VLAN 30 e 998 e metti Fa0/2 e Fa0/3 in VLAN 30 come porte di accesso. Verifica con un ping dalla stazione al PC-prova.
2. Su Fa0/2 attiva la port security: massimo 1, sticky, violazione `shutdown`. Fai un ping dalla stazione, poi `show port-security interface fa0/2` e `show running-config`: scorri fino alla sezione della Fa0/2.
3. Simula l'intruso: stacca il cavo della stazione e collega alla Fa0/2 un **terzo PC** (`192.168.10.213/28`). Fai un ping dal nuovo PC al PC-prova.
4. Leggi `show port-security interface fa0/2`, `show interfaces status` e i messaggi sulla console.
5. Ricollega la stazione e riaccendi la porta a mano.
6. Parcheggia le porte libere in VLAN 998 e spegnile: `interface range fa0/1 , fa0/4 - 24`, poi `switchport mode access`, `switchport access vlan 998`, `shutdown`.
7. Salva la configurazione.

<details>
<summary>Che cosa aspettarsi</summary>

- Passo 2: `Port Status : Secure-up`, `Sticky MAC Addresses : 1`, e nella running-config la riga `switchport port-security mac-address sticky` seguita dal MAC della stazione.
- Passo 3: il ping fallisce. Sulla console compaiono i messaggi di err-disabled e di violazione, e la porta si spegne (in Packet Tracer il pallino del cavo diventa rosso).
- Passo 4: `Port Status : Secure-shutdown`, `Security Violation Count : 1`, `Last Source Address` con il MAC del terzo PC; in `show interfaces status` la Fa0/2 è `err-disabled`.
- Passo 5: `shutdown` e `no shutdown` sulla Fa0/2; la stazione torna a fare ping, perché il suo MAC è quello sticky.
- Passo 7: con `copy running-config startup-config` il MAC sticky sopravvive al riavvio. Prova a ricaricare lo switch per verificarlo.

Packet Tracer simula bene la port security; i messaggi possono essere un po' diversi da quelli di un Catalyst vero. Dello storm control il 2960 del simulatore accetta solo la forma di base: puoi scrivere `storm-control broadcast level 50` su una porta e leggere `show storm-control broadcast`. La seconda soglia, le azioni e le soglie per multicast e unicast lì non ci sono; per vedere la soglia scattare serve un apparato reale.

</details>

<a id="a-l57-02"></a>
**Attività · A-L57-02** · variante senza istruzioni: `restrict` e `shutdown` a confronto

Sulla Fa0/3 del PC-prova configura la port security con al massimo **2** indirizzi, sticky, violazione **`restrict`**. Mettici davanti un hub (*Hub-PT*) con tre PC: il PC-prova e altri due, `192.168.10.214/28` e `192.168.10.215/28`. Fai pingare tutti e tre verso la stazione di diagnosi e osserva chi passa, il contatore e lo stato della porta. Poi porta a `shutdown` la violazione della Fa0/3 e fai pingare di nuovo il terzo PC. Riaccendi la porta a mano due volte: la prima **senza** togliere il terzo PC, che poi farai pingare ancora, la seconda dopo averlo staccato. Infine, su carta: quali due comandi scriveresti su un apparato vero perché la porta si riaccenda da sola dopo 30 secondi?

<details>
<summary>Che cosa aspettarsi</summary>

Con `restrict` i primi due PC che trasmettono diventano sticky e funzionano; il terzo non passa, la porta resta `Secure-up` e il contatore delle violazioni sale. In `shutdown` il terzo PC manda la porta in err-disabled, e si fermano anche i primi due: è il prezzo di questa modalità. Con `shutdown` e `no shutdown` la porta torna su, ma al primo frame del terzo PC ricade; staccato lui, resta accesa.

Su carta: `errdisable recovery cause psecure-violation` e `errdisable recovery interval 30`, in configurazione globale. La porta si riaccenderebbe da sola ogni 30 secondi, e ricadrebbe finché il terzo PC è lì, come in 57.5. Packet Tracer non ha questi comandi: per questo qui la riaccendi a mano.

A fine attività riporta la Fa0/3 alla configurazione del passo 1 di A-L57-01, così il file resta pulito per chi lo riapre.

</details>

---

<a id="l57_9"></a>
## 57.9 Spiegalo con parole tue

<a id="e-l57-01"></a>
**Spiegalo con parole tue · E-L57-01** · *risposta aperta*

Spiega a Davide, in 5–7 righe, perché la sua presa si è spenta e perché non è tornata a funzionare nemmeno con il PC fisso. Usa le parole indirizzo MAC, massimo e violazione.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che la porta accetta un **massimo** di indirizzi MAC e che aveva già memorizzato quello del PC fisso;
- spiega che il portatile ha un MAC diverso, quindi è una **violazione**;
- spiega che la reazione scelta spegne la porta intera finché qualcuno non la riaccende.

**Esempio:** «Ogni presa dello studio è come un posto auto riservato: lo switch si ricorda la targa, cioè l'indirizzo MAC, del PC che ci sta di solito, e ne ammette uno solo. Quando hai collegato il portatile attraverso lo switch di casa, lo switch ha visto una targa sconosciuta: una violazione. Per sicurezza è configurato per chiudere del tutto il posto, non solo per mandare via l'intruso. Per questo nemmeno il PC fisso funzionava: la presa resta chiusa finché il sistemista non toglie lo switch di casa e la riapre.»

</details>

---

<a id="l57_r2"></a>
## Riepilogo

- La **port security** limita il numero di **indirizzi MAC** sicuri per porta. Vuole una porta di **accesso** (o un trunk statico); su una porta dinamica il comando è rifiutato. Si accende con `switchport port-security`.
- Predefiniti: **massimo 1**, indirizzi **dinamici**, violazione **`shutdown`**, nessuna scadenza.
- Indirizzi sicuri: **statici** (scritti a mano), **dinamici** (persi al riavvio), **sticky** (imparati e scritti nella running-config: vanno **salvati**).
- **`protect`**: scarta, nessun log, contatore fermo. **`restrict`**: scarta, log e trap, il contatore aumenta a ogni violazione. **`shutdown`**: err-disabled, traccia nel log, contatore a 1, porta `Secure-shutdown`.
- **Telefono IP e PC** sulla stessa porta: massimo **almeno 2**, o 3 se il telefono si presenta anche nella VLAN dei dati.
- **Err-disabled:** `shutdown` + `no shutdown` dopo aver tolto la causa, oppure `errdisable recovery cause psecure-violation` (intervallo predefinito 300 s).
- Verifica: `show port-security interface`, `show port-security`, `show port-security address`, `show interfaces status err-disabled`, `show errdisable recovery`.
- **Storm control:** soglia per tipo di traffico in ingresso (`broadcast`, `multicast`, `unicast`), in percentuale, pps o bps, con soglia alta e bassa. Predefinito: **filtrare**; `action trap` aggiunge la trap, `action shutdown` mette la porta in err-disabled. Verifica con `show storm-control`.

---

<a id="l57_v"></a>
## 57.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L12, L27, L30 e L56. Annota la sicurezza, poi controlla nel paragrafo 57.11.

<a id="v-l57-01"></a>
### V-L57-01 · scelta singola

Quali sono i valori predefiniti di massimo e violazione quando attivi la port security senza altre righe?

- **A.** Massimo 1, `restrict`
- **B.** Massimo 2, `shutdown`
- **C.** Massimo 1, `shutdown`
- **D.** Massimo 132, `protect`

<a id="v-l57-02"></a>
### V-L57-02 · lettura di un output

```
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Restrict
Maximum MAC Addresses      : 2
Total MAC Addresses        : 2
Sticky MAC Addresses       : 2
Last Source Address:Vlan   : 0c1d.4e7f.2290:20
Security Violation Count   : 15
```

Che cosa puoi dire della porta? Basta questo output per dire se `0c1d.4e7f.2290` è uno dei due dispositivi autorizzati? Come lo verifichi?

<a id="v-l57-03"></a>
### V-L57-03 · scelta multipla

Quali affermazioni sulla modalità `protect` sono vere? Seleziona tutte le risposte corrette.

- **A.** Scarta i frame dei MAC non autorizzati.
- **B.** Fa aumentare il contatore delle violazioni.
- **C.** Lascia la porta accesa per i MAC sicuri.
- **D.** Scrive un messaggio syslog a ogni violazione.
- **E.** È la modalità predefinita.

<a id="v-l57-04"></a>
### V-L57-04 · riordino

Metti in ordine i passi per riportare in servizio una porta in err-disabled per port security, in modo che non ricada subito.

- **A.** `no shutdown` sull'interfaccia.
- **B.** Individui la causa con `show port-security interface` (ultimo MAC visto) e il log.
- **C.** `shutdown` sull'interfaccia.
- **D.** Togli il dispositivo non autorizzato, oppure aggiorni la configurazione se il dispositivo va ammesso.

<a id="v-l57-05"></a>
### V-L57-05 · trova l'errore

```
interface GigabitEthernet1/0/4
 switchport mode access
 switchport access vlan 10
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```

Un utente collega tre dispositivi alla porta e tutti funzionano. `show port-security interface Gi1/0/4` dice `Port Security : Disabled`. Che cosa manca?

<a id="v-l57-06"></a>
### V-L57-06 · scenario

Il PC di una postazione con MAC sticky viene sostituito. Il nuovo PC non naviga e la porta è in err-disabled. Descrivi i comandi per rimettere in servizio la postazione con il nuovo PC, senza togliere la port security.

<a id="v-l57-07"></a>
### V-L57-07 · scelta singola

`storm-control broadcast level 20.00 10.00` su una porta da 1 Gbit/s. Il broadcast sale a 300 Mbit/s, poi scende a 150 Mbit/s e resta lì. Che cosa fa lo switch quando il broadcast è sceso a 150 Mbit/s, se nessuna azione è configurata?

- **A.** Inoltra di nuovo il broadcast: è sceso sotto la soglia alta, il 20%.
- **B.** Continua a bloccare il broadcast: è ancora sopra il 10%.
- **C.** Mette la porta in err-disabled.
- **D.** Blocca tutto il traffico della porta, unicast compreso.

<a id="v-l57-08"></a>
### V-L57-08 · abbinamento

Abbina il comando a ciò che fa.

| Comando | Effetto |
| --- | --- |
| 1. `errdisable recovery cause psecure-violation` | a. elenca le porte in err-disabled e la causa |
| 2. `show interfaces status err-disabled` | b. riaccende da sole le porte spente dalla port security |
| 3. `clear port-security sticky interface Gi1/0/7` | c. toglie gli indirizzi sticky della porta |
| 4. `storm-control action shutdown` | d. mette la porta in err-disabled quando la soglia è raggiunta |

<a id="v-l57-09"></a>
### V-L57-09 · ripasso L12 · scelta singola

Uno switch non gestito portato da casa collega un portatile e una stampante a una porta dello switch dello studio. Quanti MAC di origine vede, in condizioni normali, la porta dello switch dello studio?

- **A.** Uno: quello dello switch di casa.
- **B.** Tre: switch di casa, portatile e stampante.
- **C.** Due: quelli del portatile e della stampante.
- **D.** Nessuno: lo switch di casa nasconde i MAC.

<a id="v-l57-10"></a>
### V-L57-10 · ripasso L27 · scelta singola

Una porta in VLAN 998 «parcheggio», spenta, viene accesa per errore con `no shutdown` e qualcuno ci collega un PC. Che cosa raggiunge il PC?

- **A.** La VLAN 1, quella predefinita.
- **B.** La VLAN di gestione.
- **C.** Tutte le VLAN, perché la porta è di accesso e non filtra niente.
- **D.** Solo gli altri dispositivi della VLAN 998, cioè nessuno.

<a id="v-l57-11"></a>
### V-L57-11 · ripasso L30 · scelta singola

Perché una tempesta di broadcast, in un anello senza STP, non si esaurisce da sola?

- **A.** Perché i frame Ethernet non hanno un campo come il TTL di IP.
- **B.** Perché gli switch rimandano ogni broadcast anche sulla porta d'ingresso.
- **C.** Perché i router della rete lo moltiplicano.
- **D.** Perché il broadcast ha la priorità più alta.

<a id="v-l57-12"></a>
### V-L57-12 · ripasso L56 · scelta singola

Vuoi che i PC della VLAN 10 (`192.168.10.160/27`) non possano aprire sessioni Telnet verso l'indirizzo di gestione dello switch dell'ufficio, `192.168.10.226`, mantenendo tutto il resto. Quale riga, seguita da `permit ip any any`, fa al caso tuo in un'ACL estesa?

- **A.** `deny tcp host 192.168.10.226 eq 23 192.168.10.160 0.0.0.31`
- **B.** `deny tcp 192.168.10.160 0.0.0.31 host 192.168.10.226 eq 23`
- **C.** `deny udp 192.168.10.160 0.0.0.31 host 192.168.10.226 eq 23`
- **D.** `deny tcp 192.168.10.160 0.0.0.31 eq 23 host 192.168.10.226`

---

<a id="l57_s"></a>
## 57.11 Soluzioni ragionate

<a id="s-v-l57-01"></a>
### Soluzione V-L57-01

**Risposta corretta: C.**

- **A.** `restrict` va scelto esplicitamente.
- **B.** Il massimo predefinito è 1.
- **C.** Corretta: un indirizzo, violazione `shutdown`.
- **D.** Nessuno dei due valori è predefinito.

Rileggi [57.3](#l57_3).

<a id="s-v-l57-02"></a>
### Soluzione V-L57-02

La porta è attiva (`Secure-up`) in `restrict`, con due MAC sticky: l'elenco è pieno. Il contatore a **15** dice che ci sono state 15 violazioni: frame da MAC non autorizzati sono arrivati sulla porta e sono stati scartati, con traccia nel log. **No**, l'output non basta: «Last Source Address» è solo l'ultimo MAC di origine visto sulla porta, che può essere un dispositivo autorizzato come l'intruso. Per saperlo confronti con `show port-security address` (i due MAC sticky sono elencati lì) e con i messaggi `PSECURE_VIOLATION` del log, che riportano il MAC che ha causato ogni violazione. Rileggi [57.4](#l57_4).

<a id="s-v-l57-03"></a>
### Soluzione V-L57-03

**Risposte corrette: A, C.**

- **A.** Corretta.
- **B.** Con `protect` il contatore non aumenta.
- **C.** Corretta: i MAC sicuri continuano a funzionare.
- **D.** `protect` non scrive nel log.
- **E.** La predefinita è `shutdown`.

<a id="s-v-l57-04"></a>
### Soluzione V-L57-04

**Ordine corretto: B, D, C, A.** Prima capisci chi ha causato la violazione, poi togli la causa (o la rendi lecita), poi spegni e riaccendi la porta.

<a id="s-v-l57-05"></a>
### Soluzione V-L57-05

Manca la riga **`switchport port-security`**, che accende la funzione. Le altre righe regolano la funzione, ma non la accendono: per questo la porta lascia passare tre dispositivi. Rileggi l'errore tipico di [57.3](#l57_3).

<a id="s-v-l57-06"></a>
### Soluzione V-L57-06

```
SW-STUDIO(config)# interface GigabitEthernet1/0/7
SW-STUDIO(config-if)# no switchport port-security mac-address sticky 5c26.0a7b.11f0
SW-STUDIO(config-if)# shutdown
SW-STUDIO(config-if)# no shutdown
SW-STUDIO(config-if)# end
SW-STUDIO# copy running-config startup-config
```

Togli il MAC sticky del vecchio PC (o usa `clear port-security sticky interface …`), riaccendi la porta; il nuovo PC viene imparato come sticky al primo frame. Infine **salvi**, perché il nuovo MAC sticky sopravviva a un riavvio. Il MAC del vecchio PC dell'esempio è quello di 57.3.

<a id="s-v-l57-07"></a>
### Soluzione V-L57-07

**Risposta corretta: B.**

- **A.** Il filtro scatta alla soglia alta (20%) e si toglie solo sotto la **bassa** (10%): 150 Mbit/s sono il 15%.
- **B.** Corretta: fra le due soglie lo stato non cambia; resta `Blocking` finché il broadcast non scende sotto il 10%.
- **C.** Senza `action shutdown` la porta resta accesa.
- **D.** Lo storm control filtra solo il tipo di traffico configurato, qui il broadcast.

<a id="s-v-l57-08"></a>
### Soluzione V-L57-08

**1–b, 2–a, 3–c, 4–d.**

<a id="s-v-l57-09"></a>
### Soluzione V-L57-09

**Risposta corretta: C.**

- **A.** Uno switch non gestito inoltra i frame senza cambiarli e di solito non ne manda di propri: non ha un MAC che compaia sulla rete.
- **B.** Lo switch di casa non trasmette frame propri in condizioni normali.
- **C.** Corretta: la porta vede i MAC di origine del portatile e della stampante. Con `maximum 1` è una violazione.
- **D.** Lo switch non tocca i MAC di origine.

Rileggi [12.2 in L12](L12_switch.md#l12_2).

<a id="s-v-l57-10"></a>
### Soluzione V-L57-10

**Risposta corretta: D.**

- **A.** La porta è in VLAN 998, non nella VLAN 1: è proprio lo scopo del parcheggio.
- **B.** La gestione è la VLAN 99.
- **C.** Una porta di accesso appartiene a **una** VLAN.
- **D.** Corretta: la VLAN 998 non ha host né gateway; il PC resta isolato.

Rileggi [27.4 in L27](L27_vlan.md#l27_4).

<a id="s-v-l57-11"></a>
### Soluzione V-L57-11

**Risposta corretta: A.**

- **A.** Corretta: un pacchetto IP muore quando il TTL arriva a zero; un frame Ethernet non ha niente del genere, e in un anello gira all'infinito.
- **B.** Lo switch inonda il broadcast su tutte le porte **tranne** quella d'ingresso.
- **C.** I router non inoltrano i broadcast.
- **D.** Il broadcast non ha una priorità speciale.

Rileggi [30.2 in L30](L30_stp.md#l30_2).

<a id="s-v-l57-12"></a>
### Soluzione V-L57-12

**Risposta corretta: B.**

- **A.** Origine e destinazione invertite: descrive le risposte dello switch.
- **B.** Corretta: TCP dalla rete dell'ufficio allo switch, porta di destinazione 23.
- **C.** Telnet usa TCP, non UDP.
- **D.** `eq 23` dopo l'origine indica la porta **di origine** dei PC.

Rileggi [56.3 in L56](L56_acl_estese.md#l56_3).

---

<a id="l57_k"></a>
## 57.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L57-01 | Che cosa limita la port security? | Il numero di indirizzi MAC sicuri su una porta |
| K-L57-02 | Valori predefiniti della port security? | Massimo 1, violazione shutdown, indirizzi dinamici, nessuna scadenza |
| K-L57-03 | Su quali porte si può attivare? | Accesso o trunk statico; non su porte dinamiche |
| K-L57-04 | Che cosa fa `mac-address sticky`? | Impara i MAC e li scrive nella running-config (da salvare) |
| K-L57-05 | `protect`: log e contatore? | Nessun log, contatore fermo; scarta e basta |
| K-L57-06 | `restrict`: che cosa fa? | Scarta, scrive nel log, manda la trap, fa aumentare il contatore; porta accesa |
| K-L57-07 | `shutdown`: che cosa fa? | Err-disabled, traccia nel log, contatore a 1, stato Secure-shutdown |
| K-L57-08 | Due modi per riattivare una porta err-disabled? | `shutdown` + `no shutdown`; `errdisable recovery cause …` (300 s predefiniti) |
| K-L57-09 | Azione predefinita dello storm control? | Filtrare: blocca quel tipo di traffico dalla soglia alta finché non scende sotto quella bassa |
| K-L57-10 | Comandi di verifica dello storm control e della port security? | `show storm-control`; `show port-security interface`, `show port-security address` |

---

<a id="l57_f"></a>
## Fonti della lezione

- Cisco, *Security Configuration Guide*, Catalyst 9300, IOS XE Dublin 17.12.x, capitoli *Port Security* e *Port-Based Traffic Control* (modalità di violazione, voice VLAN, valori predefiniti, aging, sticky, soglie e azioni; consultati il 20/12/2026).
- Sul log e sulla trap in modalità `shutdown`, a confronto con la guida del Catalyst 9300: Cisco, guida di configurazione del Catalyst 2960, 12.2(55)SE, [capitolo sul controllo del traffico delle porte](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swtrafc.html) (scrive «no»); Cisco, riferimento dei comandi del Catalyst 1000, 15.2(7)E, [comandi di sicurezza](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst1000/software/releases/15_2_7_e/command_reference/b_1527e_1000_cr/security_commands.html) (scrive «sì»).
- Cisco, *Recover Errdisable Port State on Cisco IOS Platforms*, documento 69980, e *Consolidated Command Reference* del Catalyst 2960-X (err-disabled ed `errdisable recovery`, intervallo predefinito di 300 secondi).
- Cisco, *System Message Guide* per i messaggi `PORT_SECURITY-2-PSECURE_VIOLATION`, `PM-4-ERR_DISABLE`, `STORM_CONTROL-3-FILTERED` per `PM-4-ERR_DISABLE`; gli altri due sono nella guida ai messaggi dello switch IE 3000, IOS 15.0(2)SE: https://www.cisco.com/c/en/us/td/docs/switches/lan/cisco_ie3000/software/release/15-0_2_se/system/message/smg_ie3000/msg_desc.html.
- Cisco, *Layer 2 Security Features on Cisco Catalyst Layer 3 Fixed Configuration Switches Configuration Example*, documento 72846 (rifiuto su porta dinamica, contatore a 1 dopo la violazione in `shutdown`): https://www.cisco.com/c/en/us/support/docs/switches/catalyst-3750-series-switches/72846-layer2-secftrs-catl3fixed.html.
- Cisco, *Catalyst 2960 Switch Command Reference*, IOS 15.0(2)EZ (`switchport port-security`, `show storm-control` con colonne e stati): https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-0_2_ez/command/reference/cr2960.pdf.
- Cisco, *VLAN Configuration Guide*, Catalyst 9300, IOS XE 17.13, capitolo *Configuring Voice VLANs* (MAC del telefono nella VLAN voce e, a volte, anche in quella dei dati): https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-13/configuration_guide/vlan/b_1713_vlan_9300_cg/configuring_voice_vlans.html.
- IEEE Std 802.1X-2020 (autenticazione delle porte), citato come confronto.
- Cisco Networking Academy, guida in linea di Packet Tracer, [elenco dei comandi del 2960](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html): port security, `storm-control broadcast level` con una sola soglia; nessuna voce `errdisable` (versione 9.2, consultata il 22/12/2026).
- Cisco Networking Academy, attività Packet Tracer [11.1.10, *Implement Port Security*](https://sites.radford.edu/~hlee3/classes/cs451_spring2026/lab/Cisco/CCNA2_v7_SRWE_spring2024/SRWE%20v7%20Student%20Packet%20Tracer%20Source%20Files/11.1.10%20Packet%20Tracer%20-%20Implement%20Port%20Security.docx): sticky con `violation restrict`. Copia per studenti ospitata dalla Radford University, consultata il 22/12/2026.
- Cisco, programma ufficiale dell'esame 200-301 v2.0, obiettivi 4.7.c e 4.7.e.

I MAC degli esempi sono inventati. Il limite di indirizzi del sistema, la disponibilità delle soglie in pps e bps e la variante `shutdown vlan` dipendono dal modello di switch. Lo Studio di architettura Sarti e Davide sono inventati.

---

[← Lezione 56 · ACL estese](L56_acl_estese.md) · [Indice](../README.md#indice) · [Lezione 58 · DHCP snooping, DAI e RA guard →](L58_snooping_dai.md)
