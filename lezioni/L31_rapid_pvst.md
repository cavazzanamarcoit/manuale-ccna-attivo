<a id="l31"></a>
# Lezione 31 · Rapid PVST+ in pratica

*Parte IV · Le mani sugli apparati*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratorio compreso. La pausa naturale è dopo il paragrafo 31.4. |
| **Ti serve** | Quaderno. Per il paragrafo 31.8, Packet Tracer e il file `L30_triangolo.pkt`. |
| **Prima di questa lezione** | [L30 Perché servono STP e la root](L30_stp.md) (bridge ID, elezione, costi, ruoli, stati). |
| **Esame CCNA v2.0** | 2.5: configurare il funzionamento di Rapid PVST+. a. root port, root primaria e secondaria, nomi delle porte; b. stati e ruoli; c. PortFast; d. root guard, loop guard e BPDU guard. |

**Alla fine di questa lezione saprai:**

1. distinguere **ruoli** (root, designated, alternate, backup) e **stati** (discarding, learning, forwarding) di Rapid STP;
2. spiegare perché Rapid STP converge in meno di un secondo: porte alternate, **proposta e accordo**, porte edge;
3. scegliere la root con `root primary` e `root secondary` o con `priority`, e verificarlo con `show spanning-tree`;
4. configurare **PortFast** e **BPDU Guard** sulle porte verso i dispositivi, e ripristinare una porta in **err-disabled**;
5. decidere dove mettere **root guard** e **loop guard**, e riconoscerne gli effetti negli output.

---

<a id="l31_1"></a>
## 31.1 Il caso di oggi: la porta in err-disabled

*Caso inventato.* Lo studio veterinario Mancini ha una piccola rete gestita da una ditta esterna: uno switch Cisco nell'armadio, una presa a muro per ogni postazione. Lunedì mattina il PC dell'accettazione non va in rete. Venerdì funzionava.

L'assistente spiega che nel fine settimana, per collegare anche la nuova stampante di etichette, ha portato da casa un piccolo switch, «uno di quelli buoni, gestibili, comprato usato», e l'ha messo fra la presa a muro e il PC. Il piccolo switch è acceso, ma la spia della porta verso la presa è spenta. Il PC, collegato lì, non riceve nessun indirizzo. Il tecnico della ditta si collega da remoto allo switch dello studio e trova questo nel log:

```
%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Fa0/5 with BPDU Guard enabled. Disabling port.
%PM-4-ERR_DISABLE: bpduguard error detected on Fa0/5, putting Fa0/5 in err-disable state
%LINK-3-UPDOWN: Interface FastEthernet0/5, changed state to down
```

La `Fa0/5` è la porta della presa dell'accettazione. Lo switch l'ha **spenta da solo**, e non la riaccenderà finché qualcuno non interviene.

Sul banco di prova dell'Officina Rossi, intanto, ti aspetta il lavoro lasciato in sospeso in L30: SW3 è root per caso, e il collegamento da 1 Gbit/s fra ufficio e magazzino è in panchina. Oggi metti ordine in tutte e due le reti, con lo strumento che Cisco usa al posto del vecchio STP: **Rapid PVST+**.

<a id="l31_p"></a>
### Prova a indovinare

<a id="p-l31-01"></a>
**Prova a indovinare · P-L31-01** · *previsione*

Perché lo switch dello studio ha spento la `Fa0/5`?

- **A.** Il cavo fra la presa e il piccolo switch è guasto.
- **B.** Sulla porta, pensata per un solo PC, sono arrivati messaggi STP, che un PC non manda mai.
- **C.** Il piccolo switch è diventato root e lo switch dello studio si è arreso.
- **D.** Il PC dell'accettazione ha chiesto troppi indirizzi.

<a id="p-l31-02"></a>
**Prova a indovinare · P-L31-02** · *previsione*

Sul banco di prova SW3 è root con la priorità predefinita (32768). Su SW1 scrivi `spanning-tree vlan 10 root primary`. Quale priorità imposta il comando su SW1?

- **A.** 0, il minimo possibile.
- **B.** 4096.
- **C.** 24576.
- **D.** 32767, appena sotto quella di SW3.

Le risposte arriveranno nei paragrafi 31.6 e 31.4.

<a id="l31_r"></a>
### Cosa ti serve già sapere

<a id="r-l31-01"></a>
**Controllo lampo · R-L31-01**

Chi vince l'elezione della root? Che cosa si confronta per primo?

<details>
<summary>Riscontro</summary>

Il **bridge ID più basso**: prima la **priorità** (con la VLAN sommata), poi il MAC. Rileggi [30.4 in L30](L30_stp.md#l30_4).

</details>

<a id="r-l31-02"></a>
**Controllo lampo · R-L31-02**

Quante root port ha uno switch che non è root? E quante designated port ci sono su un collegamento?

<details>
<summary>Riscontro</summary>

**Una** root port per ogni switch non root; **una** designated port per collegamento. Le porte che non sono né l'una né l'altra vengono bloccate. Rileggi [30.6 in L30](L30_stp.md#l30_6).

</details>

<a id="r-l31-03"></a>
**Controllo lampo · R-L31-03**

Nel vecchio STP, quanto aspetta una porta appena accesa prima di inoltrare, e perché?

<details>
<summary>Riscontro</summary>

**30 secondi**: 15 in ascolto (*listening*) e 15 in apprendimento (*learning*), per non chiudere un anello e per riempire la tabella MAC. Rileggi [30.7 in L30](L30_stp.md#l30_7).

</details>

---

<a id="l31_2"></a>
## 31.2 Da STP a Rapid STP: stessa idea, nomi nuovi

Il vecchio STP ha un difetto: è **lento**. Trenta secondi per una porta nuova, fino a cinquanta dopo un guasto. Nel 2001 l'IEEE ha pubblicato il **Rapid Spanning Tree Protocol** (RSTP, 802.1w, oggi dentro lo standard 802.1Q). Cisco lo applica **per VLAN**, come faceva con PVST+: il risultato si chiama **Rapid PVST+**, ed è quello che chiede l'esame.

Una buona notizia: **tutto il calcolo di L30 resta valido**. Stesso bridge ID, stessa elezione della root, stessi costi, stesse regole per root port e designated port, stessi spareggi. Cambiano tre cose: i nomi delle porte che non inoltrano, gli stati, e soprattutto il modo di passare all'inoltro.

<a id="t-l31-01"></a>
**Tabella 31.1 · T-L31-01** · i ruoli delle porte in Rapid STP

| Ruolo | Negli output | Che cosa fa |
| --- | --- | --- |
| **root port** | `Root` | la porta migliore verso la root; una per switch non root |
| **designated port** | `Desg` | la porta che inoltra verso un collegamento; una per collegamento |
| **alternate port** | `Altn` | una strada **diversa** verso la root, di riserva per la root port; non inoltra |
| **backup port** | `Back` | una seconda porta dello **stesso** switch sullo **stesso** collegamento della sua designated; succede solo se un cavo unisce due porte dello stesso switch o se tutte e due vanno allo stesso hub: oggi è rara |
| **disabled** | — | porta spenta |

La porta bloccata del banco di prova, `Altn BLK`, è dunque una **alternate**: riceve le BPDU di un altro switch e sa già che, se la root port cade, toccherà a lei.

<a id="t-l31-02"></a>
**Tabella 31.2 · T-L31-02** · gli stati: da cinque a tre

| Vecchio STP (802.1D) | Rapid STP | Inoltra? | Impara i MAC? |
| --- | --- | --- | --- |
| *disabled* | *discarding* (scarto) | no | no |
| *blocking* | *discarding* | no | no |
| *listening* | *discarding* | no | no |
| *learning* | *learning* | no | sì |
| *forwarding* | *forwarding* | sì | sì |

Lo stato *discarding* riunisce i tre stati in cui la porta non fa niente per gli utenti. Negli output Cisco, però, lo trovi ancora abbreviato **`BLK`**: `Altn BLK` vuol dire «alternate, discarding».

**Il tipo di collegamento** (colonna *Type*) conta molto in RSTP:

- **`P2p`**, punto-punto: un collegamento full duplex fra due switch. Qui RSTP può usare il meccanismo rapido di 31.3.
- **`Shr`**, condiviso (*shared*): half duplex, quindi forse un hub in mezzo. RSTP torna prudente, con i tempi del vecchio STP.
- **`Edge`**, porta di bordo: verso un dispositivo finale, configurata con PortFast (31.5). Inoltra subito.

<a id="q-l31-01"></a>
**Ferma e prova · Q-L31-01** · *scelta singola*

In un output di Rapid PVST+ leggi `Gi0/2  Altn BLK 4  128.26  P2p`. Che cosa significa?

- **A.** È una strada di riserva verso la root: per ora scarta i frame, ma è pronta a subentrare alla root port.
- **B.** La porta è guasta e va sostituita.
- **C.** È la porta che inoltra verso quel collegamento.
- **D.** È una porta di bordo verso un PC.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: *alternate*, in stato *discarding*.
- **B.** `BLK` è uno stato voluto da STP, non un guasto: la porta è accesa e riceve BPDU.
- **C.** Quella sarebbe `Desg FWD`.
- **D.** Una porta di bordo mostrerebbe `Edge` nella colonna del tipo, e inoltrerebbe.

</details>

---

<a id="l31_3"></a>
## 31.3 Perché è rapido

RSTP non aspetta i timer: **si mette d'accordo**. Quattro meccanismi.

**1. L'alternate subentra subito.** Se la root port di uno switch cade, l'alternate port diventa root port e passa all'inoltro **immediatamente**, senza ascolto né apprendimento: lo switch ha già calcolato che quella strada non crea anelli. Sul banco di prova, con i collegamenti com'erano in L30 ma con Rapid STP acceso, se si stacca il cavo `Fa0/23` di SW2 (la sua root port), la `Gi0/1` prende il suo posto in una frazione di secondo.

**2. Proposta e accordo** (*proposal/agreement*). Quando si accende un collegamento punto-punto fra due switch, la porta che deve diventare designated non aspetta 30 secondi: manda una BPDU con una **proposta**, «voglio inoltrare verso di te». Lo switch a valle, prima di dire sì, mette in *discarding* le **proprie** porte designated che non sono di bordo: quelle verso altri switch, e anche quelle verso i PC se nessuno le ha dichiarate *edge* con PortFast, 31.5 (si chiama **sincronizzazione**, *sync*): così nessun anello può formarsi a valle. Poi risponde con un **accordo**. La porta a monte passa subito all'inoltro. Lo switch a valle ripete lo stesso scambio con i suoi vicini, e l'onda scende lungo l'albero in pochi millisecondi per collegamento.

**3. Tutti parlano.** In RSTP **ogni** switch manda le proprie BPDU ogni 2 secondi dalle sue porte designated, non solo la root. Se una porta che le aspetta non ne riceve per **tre** volte di fila (6 secondi), il vicino è considerato perso: niente più attesa dei 20 secondi di *max age*.

**4. Le porte edge non aspettano.** Una porta verso un PC non può chiudere un anello: con PortFast inoltra appena si accende, e la sua accensione non scatena ricalcoli né svuotamenti delle tabelle MAC.

<a id="f-l31-01"></a>
**Figura 31.1**

![Quando si accende un collegamento fra due switch, la porta designated a monte invia una proposta. Lo switch a valle mette temporaneamente in stato di scarto le sue porte verso altri switch, lasciando attive le porte edge verso i PC, e risponde con un accordo. La porta a monte inizia subito a inoltrare, e lo scambio si ripete verso valle. Tutto avviene in pochi millisecondi invece dei 30 secondi del vecchio STP.](../figure/L31/F-L31-01.svg)

Proposta e accordo: la porta a monte propone, lo switch a valle sincronizza le sue porte e accetta, e la porta a monte inoltra subito.

> **Sotto il cofano · Quando l'altro parla la lingua vecchia.** Se su una porta arrivano BPDU del vecchio 802.1D, RSTP le riconosce e su quella porta torna al comportamento e ai tempi del vecchio STP. Funziona, ma è lento: per questo conviene che **tutti** gli switch della rete usino Rapid PVST+.

<a id="q-l31-02"></a>
**Ferma e prova · Q-L31-02** · *scelta multipla (più risposte giuste)*

Quali fra questi sono motivi per cui Rapid STP converge più in fretta? Seleziona tutte le risposte corrette.

- **A.** L'alternate port diventa root port senza passare per ascolto e apprendimento.
- **B.** Sui collegamenti punto-punto la porta designated aspetta l'accordo del vicino invece dei timer.
- **C.** Il forward delay è ridotto a 1 secondo.
- **D.** Un vicino è dato per perso dopo tre hello mancati.
- **E.** Le porte edge inoltrano appena si accendono.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D, E.**

- **A.** Corretta.
- **B.** Corretta: è il meccanismo di proposta e accordo.
- **C.** I tempi predefiniti sono gli stessi (hello 2, max age 20, forward delay 15). RSTP aspetta il forward delay solo in casi particolari, per esempio con un vicino 802.1D o su un collegamento condiviso.
- **D.** Corretta: 6 secondi invece di 20.
- **E.** Corretta.

</details>

---

<a id="l31_4"></a>
## 31.4 Scegliere la root

Torniamo al banco di prova. Prima di tutto, porta i tre switch in Rapid PVST+. Su **ciascuno**:

```
SW1-UFFICIO(config)# spanning-tree mode rapid-pvst
```

Il modo di partenza dipende dal modello e dalla versione: molti switch Catalyst recenti con IOS XE partono già in `rapid-pvst`, altri possono partire con il vecchio PVST+ (`pvst`). Scrivi quindi il comando in ogni caso, anche in Packet Tracer, e controlla con `show spanning-tree summary`, che nella prima riga dice `Switch is in rapid-pvst mode` (o `pvst mode`).

**Root primaria e secondaria.** Il piano (L30, CG-L30-01) è: **SW1-UFFICIO root primaria**, **SW2-MAGAZZINO secondaria**, cioè la root di riserva se SW1 si guasta. IOS ha due comandi comodi:

```
SW1-UFFICIO(config)# spanning-tree vlan 1-4094 root primary
SW2-MAGAZZINO(config)# spanning-tree vlan 1-4094 root secondary
```

L'intervallo `1-4094` applica il comando a **tutte** le VLAN, anche a quelle che creerai dopo. Si può indicare anche una VLAN sola (`vlan 10`) o un elenco (`vlan 10,20,30`).

Che cosa fanno davvero? Non sono impostazioni «magiche»: sono **macro** che calcolano una priorità e la scrivono nella configurazione.

- **`root primary`** guarda la priorità della root attuale. Se è più alta di 24576, imposta **24576**; altrimenti imposta **4096 in meno** della root attuale, così da batterla.
- **`root secondary`** imposta **28672**: più bassa del valore predefinito 32768 degli altri switch, più alta della primaria.

Ecco la risposta a **P-L31-02**: è la **C**, **24576**. SW3 ha la priorità predefinita 32768, e 24576 basta a batterla. Il comando non scende al minimo (**A**, **B**): lascia spazio sotto, per eventuali scelte future. E 32767 (**D**) non è nemmeno un valore ammesso: la priorità va a multipli di 4096 (L30).

Nella configurazione salvata non resta la parola `primary`, ma il numero:

```
SW1-UFFICIO# show running-config | include spanning-tree
spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 1-4094 priority 24576
```

Questo ha una conseguenza: la priorità della root si controlla **quando dai il comando**. Se domani qualcuno collega uno switch con priorità 4096, non contare su SW1 perché si adegui da solo: verifica chi è la root e, se serve, ripeti il comando.

**Con la priorità scritta a mano.** In alternativa ai due comandi, scrivi tu il valore (è un esempio: sul banco di prova restano i valori delle macro):

```
SW1-UFFICIO(config)# spanning-tree vlan 10 priority 8192
```

Se sbagli il valore, IOS lo rifiuta con un messaggio di questo tipo:

```
SW1-UFFICIO(config)# spanning-tree vlan 10 priority 10000
% Bridge Priority must be in increments of 4096.
% Allowed values are:
  0     4096  8192  12288 16384 20480 24576 28672
  32768 36864 40960 45056 49152 53248 57344 61440
```

<a id="es-l31-01"></a>
**Esempio svolto · ES-L31-01** · il nuovo albero del banco di prova

Dopo i comandi, nella VLAN 10: SW1 ha 24576 + 10 = **24586**, SW2 ha 28672 + 10 = **28682**, SW3 resta a **32778**. Root: **SW1**. I calcoli sono quelli di CG-L30-01: SW2 sceglie `Gi0/1` (costo 4), SW3 sceglie `Gi0/1` (costo 19); sul collegamento SW2–SW3 vince SW2 (annuncia 4 contro 19), e si blocca la **`Gi0/2` di SW3**. Ecco SW3:

```
SW3-OFFICINA# show spanning-tree vlan 10

VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    24586
             Address     5c5a.c7d1.8a00
             Cost        19
             Port        25 (GigabitEthernet0/1)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0026.0b5e.4300
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  300 sec

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi0/1               Root FWD 19        128.25   P2p
Gi0/2               Altn BLK 19        128.26   P2p
```

E SW2:

```
SW2-MAGAZZINO# show spanning-tree vlan 10 | begin Interface
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Fa0/23              Desg FWD 19        128.23   P2p
Gi0/1               Root FWD 4         128.25   P2p
```

La riga `protocol rstp` conferma Rapid PVST+. Il collegamento da 1 Gbit/s inoltra; il cavo di sicurezza è in riserva, come voleva il tecnico.

**Il ragionamento in breve:** scegli la root con la priorità, poi rifai i calcoli di L30 per prevedere ciò che vedrai negli output.

> **Errore tipico · La root di una sola VLAN.** `spanning-tree vlan 10 root primary` fa di SW1 la root **solo della VLAN 10**. Nella VLAN 20 la root è ancora SW3, e il traffico del magazzino fa ancora il giro dall'officina. Con PVST+ ogni VLAN ha il suo albero: o indichi tutte le VLAN, o usi un intervallo.

> **Nel mondo reale · Due root per dividere il carico.** In reti più grandi si sfrutta proprio l'albero per VLAN: uno switch è root primaria delle VLAN pari e secondaria delle dispari, l'altro il contrario. Così ogni collegamento ridondante lavora per metà delle VLAN invece di stare fermo. Nell'officina, con un solo collegamento veloce, non serve.

<a id="cg-l31-01"></a>
**Caso guidato · CG-L31-01** · se si guasta SW1

Una notte SW1 si spegne. Completa, per la VLAN 10.

1. Restano SW2 (priorità **____**) e SW3 (priorità **____**). La nuova root è **____**.
2. SW3 non riceve più BPDU sulla `Gi0/1`. La sua alternate `Gi0/2` diventa **____** port e passa a **____** subito, senza timer.
3. Il costo di SW3 verso la nuova root è **____**.
4. Quando SW1 si riaccende con priorità 24586, che cosa succede? **____**

<details>
<summary>Riscontro</summary>

1. SW2 **28682**, SW3 **32778**. Nuova root: **SW2**. È il senso della secondaria: se manca la primaria, la root diventa uno switch scelto da te, non SW3 per caso.
2. **Root** port; passa a **forwarding** subito.
3. **19**: un solo salto, la `Gi0/2` di SW3 a 100 Mbit/s.
4. SW1 ha di nuovo il bridge ID più basso e **torna root**: l'albero torna quello di ES-L31-01, in pochi istanti grazie a proposta e accordo.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: che priorità imposta `root secondary`? Che cosa c'è scritto nella configurazione dopo `root primary`?

---

<a id="l31_5"></a>
## 31.5 PortFast: le porte di bordo

Una porta verso un PC, una stampante o un telefono non può creare un anello: dall'altra parte c'è un solo dispositivo, che non inoltra frame di altri. Farla aspettare è solo una seccatura, e a volte un guasto: un PC che si accende e chiede l'indirizzo con DHCP (L43) prima che la porta inoltri può non ottenere risposta.

**PortFast** dichiara una porta come porta di **bordo** (*edge port*): passa a *forwarding* appena si accende. Si configura sulla singola porta di accesso:

```
SW1-UFFICIO(config)# interface fastEthernet0/1
SW1-UFFICIO(config-if)# switchport mode access
SW1-UFFICIO(config-if)# switchport access vlan 10
SW1-UFFICIO(config-if)# spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single
 host. Connecting hubs, concentrators, switches, bridges, etc... to this
 interface  when portfast is enabled, can cause temporary bridging loops.
 Use with CAUTION
…
```

L'avviso dice proprio questo: PortFast su una porta verso un altro switch è un rischio. Negli output la porta appare con il tipo **`P2p Edge`**:

```
SW1-UFFICIO# show spanning-tree vlan 10 | include Fa0/1
Fa0/1               Desg FWD 19        128.1    P2p Edge
```

Altri modi di scriverlo:

- `spanning-tree portfast default`, in configurazione globale: PortFast su **tutte le porte di accesso** dello switch. Comodo, ma ricordati che vale anche per le porte che configurerai in futuro.
- `spanning-tree portfast trunk`, su una porta trunk: per i rari casi in cui dall'altra parte c'è un **host** con più VLAN, per esempio un server di virtualizzazione (L29, L60). Mai verso uno switch.
- Su molte versioni recenti di IOS e IOS XE il comando si scrive anche `spanning-tree portfast edge` (e `spanning-tree portfast edge default`); il significato è lo stesso. Il 2960 di Packet Tracer usa la forma senza `edge`.

**E se qualcuno collega uno switch a una porta edge?** In RSTP, una porta edge che riceve una BPDU **perde** lo stato edge e torna una porta normale: STP la tratta come un collegamento fra switch. È una protezione, ma lascia comunque entrare nella rete uno switch che nessuno ha previsto. Per questo PortFast va sempre insieme a BPDU Guard.

<a id="q-l31-03"></a>
**Ferma e prova · Q-L31-03** · *scelta multipla (più risposte giuste)*

Su quali porte di SW2-MAGAZZINO ha senso PortFast? Seleziona tutte le risposte corrette.

- **A.** La porta di accesso dell'etichettatrice, VLAN 20.
- **B.** La `Gi0/1`, trunk verso SW1.
- **C.** La porta di accesso di un PC del magazzino.
- **D.** La `Fa0/23`, trunk verso SW3.
- **E.** La porta di un telefono IP con il PC collegato dietro (VLAN dati e voce, L29).

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta: un solo dispositivo finale.
- **B.** Verso uno switch: PortFast rischierebbe un anello temporaneo.
- **C.** Corretta.
- **D.** Come la B.
- **E.** Corretta: il telefono con il PC dietro non inoltra BPDU né crea anelli; è una porta di accesso con la VLAN voce, e PortFast è consigliato.

</details>

---

<a id="l31_6"></a>
## 31.6 BPDU Guard e la porta in err-disabled

**BPDU Guard** è una regola semplicissima: «su questa porta non deve **mai** arrivare una BPDU; se ne arriva una, **spegni la porta**». Lo switch la mette in uno stato speciale, **err-disabled** (disabilitata per errore): la porta è spenta come se avessi scritto `shutdown`, ma l'ha spenta lo switch, e lo registra nel log.

Si attiva sulla singola porta, o in modo globale per tutte le porte con PortFast:

```
SW1-UFFICIO(config-if)# spanning-tree bpduguard enable
```

```
SW1-UFFICIO(config)# spanning-tree portfast bpduguard default
```

Ecco la risposta a **P-L31-01**: è la **B**. Lo switch usato dell'assistente, come ogni switch gestito con STP attivo, ha mandato BPDU sulla porta; la `Fa0/5` dello studio aveva BPDU Guard, e si è spenta al primo messaggio. Il cavo (**A**) era sano: se una BPDU è arrivata, e il log lo dice, il cavo funzionava. La spia si è spenta dopo, perché lo switch ha chiuso la porta. Il piccolo switch non è diventato root (**C**): BPDU Guard spegne la porta **prima** che qualunque BPDU venga considerata, qualunque cosa contenga. E il DHCP (**D**) non c'entra: la porta si è spenta prima ancora che il PC chiedesse un indirizzo.

<a id="es-l31-02"></a>
**Esempio svolto · ES-L31-02** · rimettere in funzione l'accettazione

**1. Trovare le porte in err-disabled.**

```
Studio# show interfaces status err-disabled

Port      Name               Status       Reason               Err-disabled Vlans
Fa0/5     ACCETTAZIONE       err-disabled bpduguard
```

Il motivo è scritto: `bpduguard`. La prima riga di `show interfaces fastEthernet0/5` mostra invece solo lo stato: `FastEthernet0/5 is down, line protocol is down (err-disabled)`.

**2. Togliere la causa.** Il piccolo switch va scollegato. Se l'accettazione ha davvero bisogno di due prese, la soluzione è una presa in più o uno switch installato e configurato dalla ditta, non un apparato portato da casa.

**3. Riaccendere la porta.** Una porta err-disabled **non** si riaccende da sola (salvo la funzione automatica qui sotto). Si spegne e si riaccende a mano:

```
Studio(config)# interface fastEthernet0/5
Studio(config-if)# shutdown
Studio(config-if)# no shutdown
```

Se la causa c'è ancora, la porta torna in err-disabled al primo BPDU: è il segnale che non hai finito il passo 2.

**Il ragionamento in breve:** leggi il motivo, togli la causa, poi `shutdown` e `no shutdown`.

**Il ripristino automatico.** Si può chiedere allo switch di riaccendere da solo le porte spente per un certo motivo, dopo un intervallo:

```
Studio(config)# errdisable recovery cause bpduguard
Studio(config)# errdisable recovery interval 300
```

Con questi comandi, 300 secondi dopo lo spegnimento (il valore predefinito dell'intervallo) lo switch riprova. Se la causa è ancora lì, la porta si rispegne. Comodo nelle reti con molte porte, ma nasconde il problema: qualcuno deve comunque leggere il log. `show errdisable recovery` mostra quali cause sono attive e quanto manca. In Packet Tracer questi comandi non ci sono: lì il ripristino è solo manuale.

> **Nel mondo reale · BPDU Filter.** Esiste anche un *BPDU Filter*. Configurato sulla singola porta, non la spegne: **ignora** le BPDU in arrivo e non ne manda. Attivato in modo globale, vale per le porte con PortFast ed è più prudente: se arriva una BPDU, su quella porta il filtro si disattiva e STP torna a lavorare. Usato male, soprattutto sulla singola porta, toglie a STP gli occhi proprio dove servirebbero, e un cavo sbagliato crea un anello. Non è fra gli obiettivi dell'esame v2.0; se lo incontri, chiediti sempre perché è lì.

<a id="q-l31-04"></a>
**Ferma e prova · Q-L31-04** · *scelta singola*

Hai scollegato lo switch abusivo. Che cosa fai perché la porta err-disabled torni a funzionare subito?

- **A.** Niente: ora che non arrivano BPDU si riaccende da sola.
- **B.** `no spanning-tree bpduguard enable` sulla porta.
- **C.** `shutdown` e poi `no shutdown` sulla porta.
- **D.** Riavvii lo switch con `reload`.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Senza `errdisable recovery` la porta resta spenta; e anche con il recupero automatico aspetteresti l'intervallo.
- **B.** Toglieresti la protezione senza riaccendere la porta: l'errore resta.
- **C.** Corretta: il modo normale per uscire da err-disabled, una volta tolta la causa.
- **D.** Funzionerebbe, ma fermeresti tutta la rete dello studio per una porta.

</details>

---

<a id="l31_7"></a>
## 31.7 Root guard e loop guard

BPDU Guard protegge le porte verso i dispositivi. Le altre due guardie proteggono le porte **fra switch**, dove le BPDU devono arrivare, ma solo di un certo tipo.

**Root guard: «da qui la root non può arrivare».** Si mette su una porta **designated** verso uno switch che non deve mai diventare root, né trovarsi sulla strada verso la root. Se su quella porta arriva una BPDU **migliore** (che annuncia una root con bridge ID più basso di quella attuale), lo switch non la accetta: mette la porta in uno stato di blocco detto **root-inconsistent** (incoerente per la root). Quando le BPDU migliori smettono di arrivare, la porta **torna da sola** a funzionare. Non c'è err-disabled.

Sul banco di prova, SW3 è uno switch di accesso: non deve mai diventare root. Cisco, nei suoi progetti di rete, mette la root guard proprio lì: sugli switch centrali, sulle porte che **scendono** verso gli switch di accesso. Qui gli switch centrali sono SW1 e SW2, e le porte sono **due**: la `Fa0/23` di SW1 e la `Fa0/23` di SW2. Se proteggi solo SW1, la BPDU abusiva entra in SW2, SW2 la ripete verso SW1 sul collegamento `Gi0/1`, e SW1 la accetta da lì.

```
SW1-UFFICIO(config)# interface fastEthernet0/23
SW1-UFFICIO(config-if)# spanning-tree guard root
```

Su `SW2-MAGAZZINO` il comando è lo stesso, sulla sua `Fa0/23`; ma su quella porta la guardia ha un **prezzo**, e fra poco decidi **quando** metterla.

Vediamo prima che cosa fa, con la guardia su tutte e due. Se un giorno qualcuno abbassasse per errore la priorità di SW3 a 0, SW1 lo vedrebbe così:

```
%SPANTREE-2-ROOTGUARD_BLOCK: Root guard blocking port FastEthernet0/23 on VLAN0010.

SW1-UFFICIO# show spanning-tree vlan 10 | include Fa0/23
Fa0/23              Desg BKN*19        128.23   P2p *ROOT_Inc

SW1-UFFICIO# show spanning-tree inconsistentports
Name                 Interface                Inconsistency
-------------------- ------------------------ ------------------
VLAN0010             FastEthernet0/23         Root Inconsistent

Number of inconsistent ports (segments) in the system : 1
```

`BKN*` sta per *broken*: la porta è bloccata per un'incoerenza, non per una scelta normale di STP. SW1 resta root, anche SW2 blocca la sua `Fa0/23`, e l'albero di ufficio e magazzino non cambia. Il prezzo lo paga SW3, che si crede root ed è tagliato fuori finché l'errore resta: meglio un'officina isolata per qualche minuto che tutta la rete riorganizzata attorno allo switch sbagliato.

**Il prezzo su SW2.** Una porta con la root guard può fare solo da designated: **non potrà mai diventare root port**. Per SW1 non è un problema: è la root, e di root port non ne ha. Per SW2 sì. Segui che cosa succede se si rompe il collegamento SW1–SW2:

1. SW2 perde la sua root port, `Gi0/1`. L'unica strada rimasta verso SW1 passa da SW3.
2. Le BPDU di SW1, del tutto **legittime**, arrivano a SW2 da SW3, sulla `Fa0/23`.
3. SW2, rimasto senza root, si crede root lui: le BPDU di SW1 sono quindi «migliori», e arrivano da una porta con la guardia. La guardia non sa distinguere un guasto da un abuso, e blocca la `Fa0/23`.
4. SW2 e tutto il magazzino restano isolati finché il collegamento SW1–SW2 non torna.

Senza la guardia, al passo 3 la `Fa0/23` diventerebbe root port e il magazzino continuerebbe a lavorare, più lentamente, passando dall'officina. Su quel guasto, quindi, la guardia **annulla** la ridondanza del triangolo. (SW3 non perde niente: se si rompe uno dei **suoi** due cavi, l'altro subentra come prima.)

Come si decide? Si confrontano i due rischi. Con un cavo **solo** fra SW1 e SW2, un cavo rotto è più probabile di una priorità sbagliata su uno switch che configuri tu: la guardia su SW2 farebbe più danni di quanti ne evita. Con due cavi uniti in un collegamento solo, dovrebbero rompersi **tutti e due**: lì la guardia conviene. Perciò oggi la provi su una copia del laboratorio (A-L31-02), e all'officina la metti in **L32**, dopo aver raddoppiato il collegamento SW1–SW2.

**Loop guard: «se le BPDU spariscono, non inoltrare».** Pensa alla `Gi0/2` di SW3, alternate. Sta ferma perché **riceve** le BPDU di SW2. Immagina ora un guasto strano: il cavo, o un modulo in fibra, funziona in un senso solo (*collegamento unidirezionale*). I frame di SW3 arrivano a SW2, ma le BPDU di SW2 non arrivano più a SW3. Dopo 6 secondi SW3 conclude che dall'altra parte non c'è più nessuno switch e fa diventare la `Gi0/2` designated. Nessuno risponde alla sua proposta, quindi passa ai timer: dopo circa mezzo minuto comincia a **inoltrare**, e l'anello può chiudersi. (Alcuni switch si accorgono da soli di questo guasto e bloccano la porta, ma non conviene contarci.)

Con **loop guard**, una porta root o alternate che smette di ricevere BPDU non passa all'inoltro: va in **loop-inconsistent** e resta bloccata finché le BPDU non tornano.

```
SW3-OFFICINA(config)# interface range gigabitEthernet0/1 - 2
SW3-OFFICINA(config-if-range)# spanning-tree guard loop
```

Oppure, per tutte le porte punto-punto dello switch: `spanning-tree loopguard default`. In caso di intervento compare `%SPANTREE-2-LOOPGUARD_BLOCK: Loop guard blocking port GigabitEthernet0/2 on VLAN0010.`, e nella tabella delle porte `*LOOP_Inc`.

Root guard e loop guard **non** si mettono insieme sulla stessa porta: la prima va dove lo switch è designated, la seconda dove non lo è.

<a id="t-l31-03"></a>
**Tabella 31.3 · T-L31-03** · PortFast e le tre guardie

| Funzione | Dove | Che cosa fa | Stato in caso di intervento | Come si torna normali |
| --- | --- | --- | --- | --- |
| **PortFast** | porte di accesso verso dispositivi | inoltro immediato (edge) | — (perde lo stato edge se riceve BPDU) | — |
| **BPDU Guard** | porte con PortFast | spegne la porta se arriva una BPDU | **err-disabled** | a mano (`shutdown`/`no shutdown`) o `errdisable recovery` |
| **Root guard** | porte designated dietro cui la root non deve trovarsi, **nemmeno** se si rompe un cavo | rifiuta BPDU migliori | **root-inconsistent** | da sola, quando le BPDU migliori cessano |
| **Loop guard** | porte root e alternate fra switch | impedisce l'inoltro se le BPDU spariscono | **loop-inconsistent** | da sola, quando le BPDU tornano |

<a id="f-l31-02"></a>
**Figura 31.2**

![Mappa delle protezioni STP sul banco di prova. Le porte verso i PC e l'etichettatrice hanno PortFast e BPDU Guard. Le porte di SW1 e SW2 verso lo switch di accesso SW3 hanno root guard; quella di SW2 è anche la sua strada di riserva verso la root, quindi la guardia si mette solo dopo aver raddoppiato il collegamento con SW1. Le due porte di SW3 verso SW1 e SW2 hanno loop guard.](../figure/L31/F-L31-02.svg)

Dove va ogni protezione sul banco di prova: PortFast e BPDU Guard verso i dispositivi, root guard sulle porte verso lo switch di accesso (su SW2 solo dopo L32), loop guard sulle porte che ricevono BPDU.

> **Errore tipico · Guardare solo la rete sana.** Oggi la `Fa0/23` di SW2 è designated, e la root guard sembra innocua. Ma i ruoli cambiano dopo un guasto. Prima di scrivere `spanning-tree guard root` chiediti: «se si rompe un cavo, la root può finire **legittimamente** dietro questa porta?». Se no, mettila. Se sì, quel giorno la guardia isolerà qualcuno: o rendi quel guasto molto improbabile, o non la metti.

> **All'esame · Quattro parole da non confondere.** *err-disabled* è solo di BPDU Guard (fra queste funzioni) e richiede un intervento; *root-inconsistent* e *loop-inconsistent* si risolvono da sole. PortFast non protegge niente: accelera.

<a id="q-l31-05"></a>
**Ferma e prova · Q-L31-05** · *abbinamento*

Abbina il problema alla funzione che lo previene.

| Problema | Funzione |
| --- | --- |
| 1. Un PC aspetta 30 s prima di avere la rete | a. root guard |
| 2. Qualcuno collega uno switch alla presa di un PC | b. loop guard |
| 3. Uno switch di accesso con priorità 0 ruba il ruolo di root | c. PortFast |
| 4. Un collegamento unidirezionale fa inoltrare una porta alternate | d. BPDU Guard |

<details>
<summary>Riscontro</summary>

**1–c, 2–d, 3–a, 4–b.**

</details>

---

<a id="l31_8"></a>
## 31.8 Rapid PVST+ nel laboratorio

<a id="a-l31-01"></a>
**Attività · A-L31-01** · root, PortFast e BPDU Guard sul banco di prova

Apri `L30_triangolo.pkt`.

1. **Modo.** Su tutti e tre gli switch: `spanning-tree mode rapid-pvst`. Controlla con `show spanning-tree summary`.
2. **Root.** Su SW1 `spanning-tree vlan 1-1005 root primary`; su SW2 `spanning-tree vlan 1-1005 root secondary`. In laboratorio basta questo intervallo, più corto di quello di 31.4: tutte le tue VLAN hanno un numero sotto 1005. Se la tua versione di Packet Tracer lo rifiuta, elenca le VLAN: `spanning-tree vlan 1,10,20,30,40,50,60,99,999 root primary` (e lo stesso elenco con `root secondary` su SW2).
3. **Verifica.** `show spanning-tree vlan 10` sui tre switch. Prevedi prima su carta, con le regole di L30, quale porta sarà `Altn BLK`; poi controlla. Leggi anche `show running-config | include spanning-tree` su SW1.
4. **Un PC.** `PC-UFF2` è sulla `Fa0/2` di SW1, porta di accesso nella VLAN 10. Aggiungi alla porta `spanning-tree portfast` e `spanning-tree bpduguard enable`. Stacca e riattacca il cavo del PC: la spia diventa verde quasi subito?
5. **L'intruso.** Stacca il PC e collega alla `Fa0/2` un quarto switch 2960 (`SW-PROVA`, senza configurazione). Guarda la console di SW1.
6. **Ripristino.** `show interfaces status` e `show interfaces fastEthernet0/2`: in che stato è la porta? Togli `SW-PROVA`, ricollega il PC, poi `shutdown` e `no shutdown` sulla `Fa0/2`.
7. **Salva** come `L31_rapid.pkt`.

<details>
<summary>Che cosa aspettarsi</summary>

1. `Switch is in rapid-pvst mode`.
2. Nessun messaggio, ma dalla configurazione: `spanning-tree vlan 1-1005 priority 24576` su SW1 e `28672` su SW2.
3. Su tutti e tre `protocol rstp`. SW1 ha `This bridge is the root`; la porta bloccata è la `Gi0/2` di SW3, qualunque siano i MAC del tuo file, perché ora decidono le priorità. Se SW1 non risulta root in qualche VLAN, quella VLAN non era nell'elenco.
4. La spia diventa verde in un attimo, non dopo 30 s: è questa la prova che PortFast lavora. In `show spanning-tree vlan 10` un apparato vero mostra `P2p Edge`; Packet Tracer potrebbe mostrare solo `P2p`.
5. Pochi secondi dopo, i messaggi `%SPANTREE-2-BLOCK_BPDUGUARD` e `%PM-4-ERR_DISABLE`; la spia della `Fa0/2` si spegne (rossa in Packet Tracer).
6. La porta risulta `err-disabled`. Packet Tracer non ha `show interfaces status err-disabled`, quindi il motivo, `bpduguard`, lo leggi nei messaggi del passo 5; su un apparato vero lo trovi anche nella colonna *Reason* di 31.6. Dopo `no shutdown`, con il PC, la porta torna su.

</details>

<a id="a-l31-02"></a>
**Attività · A-L31-02** · variante senza istruzioni: la root abusiva e la root guard

Su una copia del file (`L31_guardie.pkt`): metti root guard sulle porte di SW1 e di SW2 verso SW3. Poi simula l'errore di un collega abbassando a 0 la priorità di SW3 per la VLAN 10. Che cosa succede alla root della VLAN 10? Che cosa mostra SW1 sulla porta? Che cosa succede quando rimetti a posto la priorità di SW3 (`no spanning-tree vlan 10 priority 0`)? Poi, con le guardie ancora attive, stacca il cavo SW1–SW2: un PC di SW2 nella VLAN 10 (aggiungilo, se manca) raggiunge `PC-UFF2`? Togli la guardia solo su SW2 (`no spanning-tree guard root`) e riprova. Infine ricollega il cavo, ripeti l'errore di priorità **senza** nessuna root guard e confronta.

<details>
<summary>Che cosa aspettarsi</summary>

Con root guard: SW1 resta root della VLAN 10 per sé e per SW2; le `Fa0/23` di SW1 e di SW2 passano a `BKN*` con `*ROOT_Inc` (e il messaggio `ROOTGUARD_BLOCK`). SW3 si crede root ed è isolato nella VLAN 10. Tolto l'errore, le porte tornano normali da sole dopo pochi secondi, senza `shutdown`. In Packet Tracer la sigla e il messaggio possono essere un po' diversi: conta che la porta non inoltri più e che SW1 resti root. Finché dura l'errore, `show spanning-tree inconsistentports` elenca le porte fermate dalla guardia: sul 2960 di Packet Tracer c'è; sul 3560 e sul 3650 no, e lì basta la tabella delle porte. Se una porta non si sblocca da sola, spegnila e riaccendila. Se avessi messo la guardia solo su SW1, la root sarebbe diventata comunque SW3: la BPDU abusiva sarebbe arrivata a SW1 passando da SW2.

Con il cavo SW1–SW2 staccato e le guardie attive, la `Fa0/23` di SW2 va in `*ROOT_Inc` anche se nessuno ha sbagliato niente, e il ping fallisce: è il prezzo di 31.7. Tolta la guardia su SW2, la `Fa0/23` diventa root port con costo 38 e il ping riesce, passando da SW3.

Senza nessuna root guard, con la priorità 0: SW3 diventa root della VLAN 10 e l'albero torna quello sbagliato di L30.

</details>

<a id="ct-l31-01"></a>
**Caso tuo · CT-L31-01** · le protezioni di SW2-MAGAZZINO

Per ciascuna porta di SW2 decidi che cosa configurare fra PortFast, BPDU Guard, root guard e loop guard, e motiva in una riga.

1. `Fa0/1`–`Fa0/3`: etichettatrice, PC del magazzino, telefono con il PC dietro (accesso, VLAN 20).
2. `Gi0/1`: trunk verso SW1, root port.
3. `Fa0/23`: trunk verso SW3, designated.

<details>
<summary>Soluzione</summary>

1. **PortFast e BPDU Guard**: dispositivi finali; nessuna BPDU deve mai arrivare. Root guard e loop guard non servono su porte edge.
2. **Loop guard** (facoltativo ma sensato): è una root port; se le BPDU di SW1 sparissero per un guasto unidirezionale, non deve trasformarsi in designated. **Niente root guard**: da lì la root arriva per forza.
3. **Root guard, ma non oggi.** Senza, una BPDU abusiva di SW3 entra da qui e raggiunge SW1 passando da SW2: la guardia su SW1 da sola non basta. Ma questa porta è anche la strada di riserva di SW2 verso SW1: con un cavo solo fra i due switch, la sua rottura isolerebbe il magazzino (31.7). Quindi prima si raddoppia il collegamento SW1–SW2 (L32), poi si mette la guardia. Conta nominare **entrambi** i rischi e motivare la scelta: anche «non la metto, SW3 lo configuriamo solo noi» è una risposta difendibile. Niente PortFast; loop guard non serve, perché SW2 lì è designated e manda BPDU, non le aspetta.

Una buona risposta si chiede sempre: «da questa porta possono arrivare BPDU? Possono arrivare dalla root, anche dopo un guasto?»

</details>

---

<a id="l31_9"></a>
## 31.9 Spiegalo con parole tue

<a id="e-l31-01"></a>
**Spiegalo con parole tue · E-L31-01** · *risposta aperta*

Scrivi il messaggio, 5–7 righe, che il tecnico della ditta manda all'assistente dello studio Mancini: che cosa è successo lunedì, perché lo switch ha «fatto apposta» a spegnere la presa, e che cosa fare la prossima volta. Niente sigle senza spiegazione.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che la presa è riservata a **un solo dispositivo** e che lo switch se ne accorge quando dall'altra parte c'è un altro switch;
- spiega che lo spegnimento è una **protezione** contro gli anelli e gli apparati sconosciuti, non un guasto;
- indica che cosa fare: non collegare apparati propri, chiedere una presa o uno switch alla ditta; la porta è stata riattivata a mano.

**Esempio:** «Buongiorno, la presa dell'accettazione si è spenta da sola perché lo switch dello studio ha riconosciuto, dall'altra parte, un altro switch: quello che ha portato da casa. Le prese sono pensate per un solo computer o stampante, e quando trovano un apparato che "parla da switch" si spengono per sicurezza: un collegamento sbagliato potrebbe bloccare la rete di tutto lo studio. Non è un guasto. Ho riattivato la presa; se servono più prese, ce lo dica e installiamo noi un apparato configurato. Grazie!»

</details>

---

<a id="l31_r2"></a>
## Riepilogo

- **Rapid PVST+** = RSTP (802.1w) per VLAN. Calcoli identici a STP: bridge ID, root, costi, root port, designated port. Si attiva con `spanning-tree mode rapid-pvst`.
- **Ruoli:** root, designated, **alternate** (riserva verso la root), **backup** (seconda porta sullo stesso collegamento, rara), disabled. **Stati:** *discarding*, *learning*, *forwarding* (negli output `BLK`, `LRN`, `FWD`). **Tipi:** `P2p`, `Shr`, `Edge`.
- **Rapido perché:** alternate subito root; **proposta/accordo** con sincronizzazione sui collegamenti punto-punto; BPDU da tutti, vicino perso dopo 3 hello (6 s); porte edge subito in inoltro.
- **Root:** `spanning-tree vlan X root primary` (24576, o 4096 sotto la root attuale), `root secondary` (28672), oppure `priority` a multipli di 4096. In configurazione resta `priority`. Una root per VLAN.
- **PortFast** (`spanning-tree portfast`): porte di accesso, inoltro immediato, tipo `P2p Edge`. **BPDU Guard** (`spanning-tree bpduguard enable`): BPDU in arrivo → **err-disabled**; si torna con `shutdown`/`no shutdown` o con `errdisable recovery`.
- **Root guard** (`spanning-tree guard root`): porte designated da cui la root non deve arrivare, **nemmeno se si rompe un cavo** → *root-inconsistent*, recupero automatico. Una porta con root guard non può diventare root port. **Loop guard** (`spanning-tree guard loop`): porte root/alternate → *loop-inconsistent* se le BPDU spariscono.

---

<a id="l31_v"></a>
## 31.10 Verifica della lezione

Dodici domande; le ultime quattro ripassano L30, L27 e L28. Annota la sicurezza, poi controlla nel paragrafo 31.11.

<a id="v-l31-01"></a>
### V-L31-01 · scelta singola

Quale ruolo RSTP indica una porta che ha già una strada diversa verso la root, pronta a sostituire la root port?

- **A.** Designated
- **B.** Backup
- **C.** Alternate
- **D.** Edge

<a id="v-l31-02"></a>
### V-L31-02 · abbinamento

Abbina lo stato del vecchio STP allo stato di RSTP.

| Vecchio STP | RSTP |
| --- | --- |
| 1. *blocking* | a. *forwarding* |
| 2. *listening* | b. *learning* |
| 3. *learning* | c. *discarding* |
| 4. *forwarding* | |

<a id="v-l31-03"></a>
### V-L31-03 · calcolo

Nella VLAN 20 la root attuale ha priorità impostata 8192. Su un altro switch scrivi `spanning-tree vlan 20 root primary`. Quale priorità imposta? Quale numero vedrai come priorità del bridge ID in `show spanning-tree vlan 20`?

<a id="v-l31-04"></a>
### V-L31-04 · trova l'errore

Un collega vuole fare di SW2 la root della VLAN 30 e scrive:

```
SW2-MAGAZZINO(config)# spanning-tree vlan 30 priority 20000
```

Che cosa risponde IOS? Correggi il comando con un valore che renda SW2 root, sapendo che SW1 ha 24576.

<a id="v-l31-05"></a>
### V-L31-05 · lettura di un output

*Caso inventato.* Dallo switch di una ditta:

```
SW-UFFICI# show interfaces status err-disabled

Port      Name               Status       Reason               Err-disabled Vlans
Fa0/12    SALA-RIUNIONI      err-disabled bpduguard
```

Che cosa è successo alla `Fa0/12`, con ogni probabilità? Quali due passi fai per rimetterla in funzione?

<a id="v-l31-06"></a>
### V-L31-06 · vero o falso, con motivazione

«Una porta in root-inconsistent va riattivata a mano con `shutdown` e `no shutdown`.»

<a id="v-l31-07"></a>
### V-L31-07 · scelta singola

Dove ha senso loop guard?

- **A.** Sulle porte di accesso con PortFast.
- **B.** Solo sulle porte in half duplex.
- **C.** Su tutte le porte della root.
- **D.** Sulle porte root e alternate fra switch.

<a id="v-l31-08"></a>
### V-L31-08 · scenario

Sul banco di prova, con SW1 root e SW2 secondaria e **senza** le guardie di 31.7, si stacca il cavo SW1–SW2. Chi è root adesso? Quale porta usa SW2 per raggiungerla, e con quale costo? Che cosa succede alla `Gi0/2` di SW3?

<a id="v-l31-09"></a>
### V-L31-09 · ripasso L30 · scelta singola

Due switch hanno priorità uguali. Chi diventa root?

- **A.** Quello con più porte.
- **B.** Quello con il MAC più basso.
- **C.** Quello acceso per primo.
- **D.** Quello con il MAC più alto.

<a id="v-l31-10"></a>
### V-L31-10 · ripasso L30 · calcolo

Con i costi corti, uno switch ha due strade verso la root: la prima esce da una porta a 1 Gbit/s e poi da altre due porte a 1 Gbit/s, sugli switch successivi; la seconda esce da una porta a 100 Mbit/s collegata direttamente alla root. Quale vince, e con quali costi?

<a id="v-l31-11"></a>
### V-L31-11 · ripasso L27 · scelta singola

Quale coppia di comandi mette la `Fa0/1` in accesso nella VLAN 10?

- **A.** `switchport mode access` e `switchport access vlan 10`
- **B.** `switchport mode trunk` e `switchport trunk native vlan 10`
- **C.** `vlan 10` e `name UFFICIO`
- **D.** `switchport mode access` e `spanning-tree vlan 10`

<a id="v-l31-12"></a>
### V-L31-12 · ripasso L28 · scenario

Perché PortFast non va configurato sui trunk fra SW1, SW2 e SW3? E in quale caso particolare un trunk può avere `spanning-tree portfast trunk`?

---

<a id="l31_s"></a>
## 31.11 Soluzioni ragionate

<a id="s-v-l31-01"></a>
### Soluzione V-L31-01

**Risposta corretta: C.**

- **A.** La designated inoltra verso un collegamento; non è di riserva.
- **B.** La backup è di riserva per la **propria** designated sullo stesso collegamento, non per la root port.
- **C.** Corretta.
- **D.** Edge è il tipo di una porta verso un dispositivo finale, non un ruolo di riserva.

Rileggi [31.2](#l31_2).

<a id="s-v-l31-02"></a>
### Soluzione V-L31-02

**1–c, 2–c, 3–b, 4–a.** *Blocking* e *listening* confluiscono in *discarding* (con *disabled*). Rileggi [31.2](#l31_2).

<a id="s-v-l31-03"></a>
### Soluzione V-L31-03

La root ha 8192, meno di 24576: la macro imposta **4096 in meno**, cioè **4096**. In `show spanning-tree vlan 20` vedrai **4116** (4096 + 20). Rileggi [31.4](#l31_4).

<a id="s-v-l31-04"></a>
### Soluzione V-L31-04

IOS rifiuta il comando: la priorità va a passi di 4096, e 20000 non è un multiplo di 4096. Per battere SW1 (24576) serve un valore più basso e ammesso: **`spanning-tree vlan 30 priority 20480`** (o meno: 16384, 12288…). In alternativa, `spanning-tree vlan 30 root primary` farebbe il calcolo da solo e imposterebbe proprio 20480. Rileggi [31.4](#l31_4).

<a id="s-v-l31-05"></a>
### Soluzione V-L31-05

Sulla `Fa0/12`, porta con BPDU Guard, è arrivata una **BPDU**: qualcuno ha collegato uno switch alla presa della sala riunioni (o un cavo ha creato un anello con un'altra presa). Passi: **1.** trovare e togliere la causa; **2.** `shutdown` e `no shutdown` sulla porta (oppure aspettare `errdisable recovery`, se configurato). Rileggi [31.6](#l31_6).

<a id="s-v-l31-06"></a>
### Soluzione V-L31-06

**Falso.** Root-inconsistent è lo stato della **root guard**: la porta torna a funzionare **da sola** quando smettono di arrivare le BPDU migliori. Lo spegnimento manuale serve per l'**err-disabled** di BPDU Guard. Rileggi [31.7](#l31_7).

<a id="s-v-l31-07"></a>
### Soluzione V-L31-07

**Risposta corretta: D.**

- **A.** Sulle porte edge non devono arrivare BPDU: lì serve BPDU Guard.
- **B.** È il contrario: loop guard è pensata per i collegamenti punto-punto, cioè full duplex.
- **C.** Le porte della root sono tutte designated: mandano BPDU, non le aspettano.
- **D.** Corretta: sono le porte che **ricevono** BPDU e che non devono mettersi a inoltrare se spariscono.

Rileggi [31.7](#l31_7).

<a id="s-v-l31-08"></a>
### Soluzione V-L31-08

La root **resta SW1**: si è rotto un cavo, non lo switch. SW2 perde la root port `Gi0/1` e deve raggiungere SW1 passando da SW3: la sua `Fa0/23` diventa **root port**, costo 19 + 19 = **38**. La `Gi0/2` di SW3, che era alternate, diventa **designated** verso SW2 e passa all'inoltro: il cavo di sicurezza fa il suo lavoro. Con la root guard sulla `Fa0/23` di SW2, invece, quella porta andrebbe in root-inconsistent e il magazzino resterebbe isolato: è il prezzo spiegato in 31.7. Rileggi [31.3](#l31_3) e [31.7](#l31_7).

<a id="s-v-l31-09"></a>
### Soluzione V-L31-09

**Risposta corretta: B.**

- **A.** Il numero di porte non entra nel bridge ID.
- **B.** Corretta: a parità di priorità decide il MAC più basso.
- **C.** L'ordine di accensione non conta: chi arriva dopo con un BID migliore prende il posto.
- **D.** Vince il più basso, non il più alto.

Rileggi [30.4 in L30](L30_stp.md#l30_4).

<a id="s-v-l31-10"></a>
### Soluzione V-L31-10

Prima strada: 4 + 4 + 4 = **12**. Seconda: **19**. Vince la **prima**, anche se passa da più switch: conta la somma dei costi, non il numero dei salti. Rileggi [30.5 in L30](L30_stp.md#l30_5).

<a id="s-v-l31-11"></a>
### Soluzione V-L31-11

**Risposta corretta: A.**

- **A.** Corretta.
- **B.** Sono comandi da trunk; la VLAN nativa non assegna una porta di accesso.
- **C.** Creano e nominano la VLAN, ma non le assegnano nessuna porta.
- **D.** Il primo è giusto; `spanning-tree vlan 10` riguarda STP, non l'assegnazione della porta.

Rileggi [27.4 in L27](L27_vlan.md#l27_4).

<a id="s-v-l31-12"></a>
### Soluzione V-L31-12

Perché dall'altra parte c'è uno **switch**: una porta che inoltra subito potrebbe chiudere un anello prima che STP se ne accorga. `spanning-tree portfast trunk` si usa solo quando il trunk porta a un **host** con più VLAN, per esempio un server di virtualizzazione (L29), che non inoltra frame fra le sue porte come uno switch. Rileggi [28.2 in L28](L28_trunk.md#l28_2) e [31.5](#l31_5).

---

<a id="l31_k"></a>
## 31.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L31-01 | Comando per attivare Rapid PVST+? | `spanning-tree mode rapid-pvst` |
| K-L31-02 | Ruoli delle porte in RSTP? | Root, designated, alternate, backup (più disabled) |
| K-L31-03 | Stati di RSTP? | Discarding, learning, forwarding |
| K-L31-04 | Che priorità impostano root primary e root secondary? | Primary 24576 (o 4096 sotto la root attuale); secondary 28672 |
| K-L31-05 | Che cos'è proposta/accordo? | Lo scambio con cui una porta designated passa subito all'inoltro su un collegamento punto-punto, dopo la sincronizzazione del vicino |
| K-L31-06 | Che cosa fa PortFast e come appare? | Inoltro immediato sulle porte verso dispositivi; tipo `P2p Edge` |
| K-L31-07 | Che cosa fa BPDU Guard? | Mette in err-disabled la porta che riceve una BPDU |
| K-L31-08 | Come si riattiva una porta err-disabled? | Tolta la causa, `shutdown` e `no shutdown` (o `errdisable recovery`) |
| K-L31-09 | Root guard: dove e con quale effetto? | Porte designated dietro cui la root non deve trovarsi, nemmeno se si rompe un cavo; root-inconsistent, recupero automatico |
| K-L31-10 | Loop guard: dove e con quale effetto? | Porte root e alternate; loop-inconsistent se le BPDU spariscono |

---

<a id="l31_f"></a>
## Fonti della lezione

- IEEE Std 802.1w-2001 (RSTP), oggi in IEEE Std 802.1Q-2022, clausola 13: ruoli, stati, proposta/accordo.
- Cisco, *Layer 2 Configuration Guide, Cisco IOS XE Dublin 17.12.x (Catalyst 9300 Switches)* e *Consolidated Platform Configuration Guide, Cisco IOS Release 15.2(6)E (Catalyst 2960-X Switch)*: Rapid PVST+, `root primary`/`secondary`, PortFast, BPDU Guard, root guard, loop guard; *Recover Errdisable Port State on Cisco IOS Platforms* (documento 69980): `errdisable recovery`.
- Cisco, messaggi di sistema `SPANTREE-2-BLOCK_BPDUGUARD`, `PM-4-ERR_DISABLE`, `SPANTREE-2-ROOTGUARD_BLOCK`, `SPANTREE-2-LOOPGUARD_BLOCK`.
- Cisco, *Enhance STP with Root Guard* (documento 10588): root guard su tutte le porte dove la root non deve comparire. Cisco, *Understand STP Loop Guard and UDLD Features* (documento 218321): porte root e alternate, incompatibilità con root guard.
- Cisco, [*Unified Communications SRND Based on Cisco Unified Communications Manager 5.x*](https://www.cisco.com/en/US/docs/voice_ip_comm/cucm/srnd/5x/50nstrct.html), capitolo sull'infrastruttura di rete: PortFast su tutte le porte di accesso; telefoni, PC e server collegati lì non inoltrano BPDU.
- Cisco Press, *CCNP and CCIE Enterprise Core ENCOR 350-401 Official Cert Guide*, [*Advanced STP Tuning*](https://www.ciscopress.com/articles/article.asp?p=2995351&seqNum=3): `P2p Edge` e `*LOOP_Inc` negli output.
- Cisco Live EMEA 2023, BRKENS-2031, *Enterprise Campus Design: Multilayer Architectures and Design Principles*: root guard sulle porte verso gli switch di accesso, loop guard sulle porte verso l'alto.
- Cisco Networking Academy, guida in linea di Packet Tracer, [elenco dei comandi del 2960](https://tutorials.ptnetacad.net/help/default/commandReference/2960_15.0_SE4.html) (`spanning-tree guard`, `show spanning-tree inconsistentports`; nessuna voce `errdisable`) e [modello del livello 2](https://tutorials.ptnetacad.net/help/default/model_layer2.htm) (effetto della root guard) (versione 9.2, consultata il 22/12/2026).
- Cisco Networking Academy, attività Packet Tracer [12.5.13, *Troubleshoot Enterprise Networks*](https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/12.5.13%20Packet%20Tracer%20-%20Troubleshoot%20Enterprise%20Networks.docx): `spanning-tree vlan 1-1005 root primary`. Copia per studenti ospitata dalla Radford University, consultata il 22/12/2026.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 2.5.a–d.

Lo studio veterinario Mancini è un caso inventato. Gli output sono ricostruiti sul formato del 2960 con IOS 15 e accorciati. Da verificare: il modo STP predefinito sugli switch IOS XE dell'officina, la sintassi `portfast edge` sulle diverse versioni, e in Packet Tracer il testo esatto dell'output della root guard e il ritorno automatico della porta. I calcoli sono ricontrollati con un programma.

---

[← Lezione 30 · Perché servono STP e la root](L30_stp.md) · [Indice](../README.md#indice) · [Lezione 32 · EtherChannel e LACP →](L32_etherchannel.md)
