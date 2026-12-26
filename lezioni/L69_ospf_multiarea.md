<a id="l69"></a>
# Lezione 69 · OSPF multi-area

*Parte XI · Oltre l'esame*

| | |
| --- | --- |
| **Durata** | Circa due ore. La pausa naturale è dopo il paragrafo 69.5. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio del paragrafo 69.9 (file `L69_ospf_due_aree.pkt`, variante del triangolo di L39). |
| **Prima di questa lezione** | [L39 OSPF](L39_ospf.md#l39) (LSA, LSDB, SPF, costo) e [L40 Tipi di rete](L40_ospf_reti.md#l40) (DR, adiacenze). Dei riassunti di reti hai letto in [17.6 in L17](L17_subnetting_3.md#l17_6). |
| **Esame CCNA v2.0** | **Oltre l'esame**: il programma chiede OSPF in area singola. È il primo argomento che troverai andando avanti, per esempio verso il CCNP. |

**Alla fine di questa lezione saprai:**

1. spiegare **perché** una rete OSPF grande si divide in **aree** e perché tutte si appoggiano all'**area 0**;
2. riconoscere un **ABR** e un **ASBR** e dire che cosa fa ciascuno;
3. dire in parole semplici che cosa portano gli LSA di tipo **1, 2, 3 e 5** e fin dove arrivano;
4. leggere in tabella le route **`O`**, **`O IA`** e **`O*E2`** e prevedere quale vince;
5. calcolare un riassunto, configurarlo sull'ABR con **`area N range`** e spiegare la route verso **`Null0`** che compare da sola.

---

<a id="l69_1"></a>
## 69.1 Il problema di oggi: la porta che balla

Hai finito il programma d'esame. Da qui in poi nessuno ti interroga: si va avanti perché la rete dell'officina, e quelle che incontrerai dopo, crescono.

Rossi Gomme, il punto vendita che hai progettato in [L66](L66_progetto_finale.md#l66), ha aperto. Marta guarda il foglio con le tre sedi e fa la domanda che ormai ti aspetti:

> «Tre sedi vanno bene. Ma se un giorno fossero trenta? Questa cosa dei router che si raccontano tutto a vicenda regge ancora?»

Il tecnico non risponde subito. Riapre sul simulatore il triangolo di L39 e spegne un collegamento, così i tre router restano **in fila**: `R1-OFFICINA`, `R-CARROZZERIA`, `R3-LAB`. A `R3-LAB` aggiunge tre reti di prova, oltre a quella che aveva. Poi, su R3, spegne e riaccende una di quelle reti dieci volte di seguito, come farebbe una porta con un cavo difettoso.

«Guarda R1», ti dice, e scrive `show ip ospf`: la riga *SPF algorithm executed* conta quante volte il router ha rifatto il calcolo, e il numero continua a salire. «R1 sta dall'altra parte, quella rete non la userà mai. Eppure a ogni colpo riceve la novità e **rifà tutti i conti**. Con tre router è un battito di ciglia. Con trecento, ognuno lavora per i cavi difettosi di tutti gli altri. E guarda la tabella: quattro reti di là, quattro righe di qua.»

È un banco di prova, non la rete vera: nel laboratorio la porta G0/0/2 di R-CARROZZERIA va a R3-LAB, come in L39, mentre in carrozzeria, da L59, quella porta è occupata dalla seconda linea Internet.

Oggi vedi le due medicine: le **aree**, che tengono il rumore dentro un recinto, e i **riassunti**, che accorciano le tabelle.

<a id="l69_p"></a>
### Prova a indovinare

<a id="p-l69-01"></a>
**Prova a indovinare · P-L69-01** · *previsione*

Una rete OSPF è divisa in due aree. Dentro l'area 1 una porta va su e giù di continuo. Quali router rifanno il calcolo completo dei percorsi (SPF) a ogni colpo?

- **A.** Tutti i router della rete.
- **B.** Solo i router che hanno un'interfaccia nell'area 1.
- **C.** Solo il router con la porta difettosa.
- **D.** Nessuno: le aree bloccano tutte le novità.

<a id="p-l69-02"></a>
**Prova a indovinare · P-L69-02** · *previsione*

Un router annuncia agli altri «tutta `172.16.0.0/22` si raggiunge da me», al posto delle quattro reti `/24` che la compongono. Oggi la rete `172.16.2.0/24` è spenta. Arriva un pacchetto per `172.16.2.50`. Che cosa è giusto che ne faccia quel router?

- **A.** Lo rimandi verso la propria route di default.
- **B.** Lo scarti.
- **C.** Lo mandi a una delle altre tre reti, la più vicina.
- **D.** Lo tenga in attesa finché la rete torna.

Le risposte arriveranno nei paragrafi 69.2 e 69.7.

<a id="l69_r"></a>
### Cosa ti serve già sapere

<a id="r-l69-01"></a>
**Controllo lampo · R-L69-01**

Che cosa hanno in comune tutti i router della stessa area OSPF, e che cosa invece calcola ognuno per conto suo?

<details>
<summary>Riscontro</summary>

Hanno lo **stesso identico LSDB**, la mappa formata dagli LSA. Ognuno calcola per conto suo, con SPF, l'albero dei percorsi più corti partendo da sé stesso, e quindi la propria tabella. Rileggi [39.4 in L39](L39_ospf.md#l39_4) e [39.5](L39_ospf.md#l39_5).

</details>

<a id="r-l69-02"></a>
**Controllo lampo · R-L69-02**

Chi scrive l'LSA di tipo 2, e su quale tipo di rete?

<details>
<summary>Riscontro</summary>

Il **DR**, sui segmenti di tipo **broadcast**. Su un collegamento punto-punto non c'è DR e non c'è LSA di tipo 2. Rileggi [40.3 in L40](L40_ospf_reti.md#l40_3).

</details>

<a id="r-l69-03"></a>
**Controllo lampo · R-L69-03**

In tabella ci sono `172.16.0.0/22` verso un router e `172.16.1.0/24` verso un altro. Dove va un pacchetto per `172.16.1.9`?

<details>
<summary>Riscontro</summary>

Verso la `/24`: vince il **prefisso più lungo**, sempre, prima di distanza e metrica. Rileggi [34.4 in L34](L34_router_decide.md#l34_4).

</details>

---

<a id="l69_2"></a>
## 69.2 Perché dividere

Nell'area singola ogni router possiede la mappa completa. È la forza di OSPF e, quando la rete cresce, anche il suo peso. Tre cose aumentano con il numero di router e di collegamenti:

- la **mappa**: più LSA da conservare in memoria e da rinfrescare;
- il **calcolo**: a ogni cambiamento di un LSA di router o di rete, **tutti** i router dell'area rifanno SPF;
- la **tabella**: una riga per ogni rete, in ogni router, comprese quelle di cui non gli importa niente.

Il secondo punto è il più fastidioso, perché trasforma un difetto **locale** (un connettore lento, in un negozio) in lavoro **per tutti**.

La soluzione è smettere di raccontare tutto a tutti. Si divide la rete in **aree** (*area*): gruppi di router che condividono la mappa **dettagliata** fra loro e, verso gli altri, dicono soltanto «queste reti si raggiungono da me, a questo costo».

Pensa a un atlante stradale. Per girare in città ti serve la pianta con tutte le vie; per andare in un'altra città ti basta la carta delle autostrade, e la pianta di quella città la guarderà chi ci abita. Se là chiudono un vicolo per lavori, la tua carta non cambia.

Ecco la risposta a **P-L69-01**: è la **B**. La mappa dettagliata dell'area 1 ce l'hanno solo i router che hanno un'interfaccia **in quell'area**, e solo loro rifanno SPF completo quando cambia. Non tutti (**A**): è il vantaggio delle aree. Non solo il router con la porta difettosa (**C**): tutti quelli che hanno la stessa mappa devono aggiornarla. E non è vero che fuori non si sappia niente (**D**): se una rete sparisce, gli altri ricevono la notizia «quella rete non c'è più» e la tolgono dalla tabella. È un ritocco leggero, non un ricalcolo dell'intera mappa; con i riassunti di 69.6 spesso non arriva nemmeno quello.

> **Nel mondo reale · Quanti router per area?** Vecchie guide consigliavano di non superare i 50 router per area. Gli apparati di oggi ne reggono molti di più, e reti di centinaia di router vivono in area singola. Non c'è un numero magico: contano la stabilità dei collegamenti, la potenza del router più piccolo e quanto vuoi **contenere i guasti**. Dividere costa: più cose da capire, più errori possibili.

<a id="q-l69-01"></a>
**Ferma e prova · Q-L69-01** · *scelta multipla (più risposte giuste)*

Quali sono vantaggi reali di una rete OSPF divisa in aree? Seleziona tutte le risposte corrette.

- **A.** Un collegamento instabile provoca ricalcoli SPF solo nella sua area.
- **B.** Ogni router conserva una mappa dettagliata più piccola.
- **C.** I router di aree diverse non hanno più bisogno di OSPF.
- **D.** Al confine fra le aree si possono riassumere le reti.
- **E.** I pacchetti degli utenti viaggiano cifrati da un'area all'altra.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D.**

- **A.** Corretta: il rumore resta nel recinto.
- **B.** Corretta: solo gli LSA dettagliati della propria area.
- **C.** Parlano ancora OSPF: è OSPF stesso a trasportare le informazioni da un'area all'altra.
- **D.** Corretta: per le reti interne a OSPF, il confine fra le aree è l'unico posto dove si può fare (69.6).
- **E.** Le aree riguardano lo scambio di informazioni di routing, non la protezione del traffico: per quella c'è IPsec (L59).

</details>

---

<a id="l69_3"></a>
## 69.3 La dorsale e i router di confine

Le aree non si collegano fra loro come capita. La regola è una sola:

> Ogni area deve toccare l'**area 0**, la **dorsale** (*backbone*). Il traffico da un'area a un'altra passa dall'area 0.

Immagina una stella: l'area 0 al centro, le altre attorno. L'area 1 e l'area 2 non si scambiano le reti direttamente: le notizie passano dal centro. Un router con una porta in area 1 e una in area 2, ma nessuna in area 0, non le collega. Se invece il router in comune tocca **anche** l'area 0, è lui stesso un pezzo del centro, e il traffico fra le due aree lo attraversa.

Perché questa rigidità? **Dentro** un'area ogni router ha la mappa, e con la mappa non si gira in tondo. **Fra** le aree, invece, i router si scambiano solo «questa rete è a tanto da me»: è il ragionamento a cartelli dei protocolli a vettore di distanza ([39.2 in L39](L39_ospf.md#l39_2)), che senza precauzioni può creare anelli. Obbligando tutti a passare dal centro, l'anello non si può formare.

Le aree hanno un numero (`0`, `1`, `51`…), che si può anche scrivere come un indirizzo: `0.0.0.1` è l'area 1. È solo un'etichetta, ma tutti i router dell'area devono usare **la stessa**: l'area è scritta negli Hello e, se non coincide, due router non diventano vicini ([40.6 in L40](L40_ospf_reti.md#l40_6)).

Nota una cosa che confonde all'inizio: in OSPF all'area appartiene l'**interfaccia**, non il router. Uno stesso router può avere una porta nell'area 0 e una nell'area 1. Da qui nascono i ruoli.

<a id="t-l69-01"></a>
**Tabella 69.1 · T-L69-01** · i ruoli dei router in una rete multi-area

| Ruolo | Che cos'è | Nel laboratorio |
| --- | --- | --- |
| Router **interno** (*internal router*) | tutte le interfacce OSPF in una sola area | `R3-LAB` (area 1), `R1-OFFICINA` (area 0) |
| Router di **dorsale** (*backbone router*) | almeno un'interfaccia nell'area 0 | `R1-OFFICINA`, `R-CARROZZERIA` |
| **ABR** (*Area Border Router*, router di confine fra aree) | interfacce in due o più aree, una delle quali è la 0 | `R-CARROZZERIA` |
| **ASBR** (*Autonomous System Boundary Router*) | porta dentro OSPF route che vengono **da fuori** OSPF | `R1-OFFICINA`, che annuncia la default |

Un router può avere più ruoli insieme. L'ABR ha **una mappa per ogni area** che tocca, le tiene separate e ne pubblica il riassunto di qua e di là. L'ASBR l'hai già conosciuto: è R1 da quando, in [39.7](L39_ospf.md#l39_7), ha ricevuto il comando `default-information originate`.

<a id="f-l69-01"></a>
**Figura 69.1**

![Tre router in fila: R1 nell'area 0, R-CARROZZERIA sul confine fra area 0 e area 1, R3 nell'area 1. Quando una rete di R3 cade, ricalcolano i percorsi solo R3 e R-CARROZZERIA, che hanno la mappa dell'area 1. R1 riceve al massimo una breve notizia sulla rete scomparsa.](../figure/L69/F-L69-01.svg)

Due aree e il loro confine: una rete di R3 che va e viene fa lavorare solo l'area 1; l'ABR passa all'area 0 notizie brevi.

> **Sotto il cofano · E se un'area non tocca la dorsale?** Capita quando due aziende si fondono e attaccano un'area dove non si potrebbe. OSPF prevede un rimedio, il **virtual link**: un prolungamento dell'area 0 attraverso un'altra area. È una toppa, utile durante una migrazione; nei progetti nuovi non si usa.

<a id="q-l69-02"></a>
**Ferma e prova · Q-L69-02** · *scelta singola*

Un router ha G0/0/0 in area 0, G0/0/1 in area 0 e G0/0/2 in area 5. Non importa route da fuori OSPF. Che ruolo ha?

- **A.** ASBR
- **B.** DR
- **C.** Router interno
- **D.** ABR

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** L'ASBR porta dentro route esterne: qui si dice che non lo fa.
- **B.** Il DR è il ruolo su un **segmento** broadcast (L40): non ha a che fare con le aree.
- **C.** Il router interno ha tutte le interfacce nella stessa area.
- **D.** Giusto: ha interfacce in due aree, e una è la dorsale.

</details>

---

<a id="l69_4"></a>
## 69.4 Le schede degli LSA: 1, 2, 3 e 5

In L39 hai incontrato gli LSA di tipo 1 e 2, e la promessa che gli altri «servono soprattutto con più aree». Eccoli. Continua a pensarli come **schede** di carta: cambia chi le scrive e fin dove possono circolare.

<a id="t-l69-02"></a>
**Tabella 69.2 · T-L69-02** · i tipi di LSA in parole semplici

| Tipo | Nome | Lo scrive | Che cosa dice | Fin dove arriva |
| --- | --- | --- | --- | --- |
| **1** | *Router LSA* | ogni router | «sono io, questi sono i miei collegamenti in quest'area» | solo la sua area |
| **2** | *Network LSA* | il DR di un segmento | «su questo segmento ci siamo io, lui e lui» | solo la sua area |
| **3** | *Summary LSA* | l'ABR | «la rete X esiste, si raggiunge da me, a costo tot» | l'area in cui lo scrive; altri ABR lo riscrivono per le loro |
| **4** | *ASBR Summary LSA* | l'ABR | «l'ASBR che cerchi si raggiunge da me» | come il tipo 3 |
| **5** | *AS External LSA* | l'ASBR | «fuori da OSPF c'è la rete Y» | **tutte** le aree normali |

Tre osservazioni che risolvono quasi tutti i dubbi.

**Il tipo 3 non è un «riassunto».** Si chiama *summary*, e il nome inganna: per impostazione predefinita l'ABR scrive **un LSA di tipo 3 per ogni rete**, senza accorparne nessuna. «Riassume» nel senso che al posto della mappa intera passa solo nome della rete e costo. Per accorpare davvero le reti serve un comando (69.6).

**L'ABR non fa passare i tipi 1 e 2.** Si fermano al confine. L'ABR legge la mappa dell'area 1, calcola quanto gli costa ogni rete e scrive **nuove** schede di tipo 3 per l'area 0. Lo stesso fa nell'altro verso.

**Il tipo 4 è il compagno del 5.** Il tipo 5 circola dappertutto senza modifiche e dice «passa da 1.1.1.1». Ma chi sta nell'area 1 non ha mai visto 1.1.1.1 sulla propria mappa: il tipo 4 gli dice da quale ABR raggiungerlo. Nasce da solo, non devi fare niente.

Il tipo 6 non lo incontrerai, e il **tipo 7** vive solo in certe aree speciali (box qui sotto).

Ecco la mappa di `R3-LAB` nel laboratorio di oggi, dove R1 ha la LAN dell'ufficio, R-CARROZZERIA quella della carrozzeria, e R3 le sue quattro reti di prova:

```
R3-LAB# show ip ospf database

            OSPF Router with ID (3.3.3.3) (Process ID 1)

                Router Link States (Area 1)

Link ID         ADV Router      Age         Seq#       Checksum Link count
2.2.2.2         2.2.2.2         212         0x80000003 0x00A1C4 1
3.3.3.3         3.3.3.3         208         0x80000004 0x005E0B 5

                Net Link States (Area 1)

Link ID         ADV Router      Age         Seq#       Checksum
10.0.23.1       2.2.2.2         212         0x80000001 0x00D37A

                Summary Net Link States (Area 1)

Link ID         ADV Router      Age         Seq#       Checksum
192.168.10.128  2.2.2.2         251         0x80000001 0x00B618
192.168.10.160  2.2.2.2         251         0x80000001 0x007F2D
192.168.10.240  2.2.2.2         251         0x80000001 0x004C91

                Summary ASB Link States (Area 1)

Link ID         ADV Router      Age         Seq#       Checksum
1.1.1.1         2.2.2.2         251         0x80000001 0x003EA7

                Type-5 AS External Link States

Link ID         ADV Router      Age         Seq#       Checksum Tag
0.0.0.0         1.1.1.1         640         0x80000001 0x001D8F 1
```

Leggilo un blocco alla volta. *ADV Router* è chi ha scritto la scheda.

- **Tipo 1** (*Router Link States*): solo 2.2.2.2 e 3.3.3.3. Il router 1.1.1.1 **non c'è**: sta in un'altra area, R3 non ne conosce i collegamenti. R3 ha 5 collegamenti: quello verso R-CARROZZERIA e le quattro reti.
- **Tipo 2** (*Net Link States*): il segmento fra R-CARROZZERIA e R3, descritto dal suo DR, 2.2.2.2.
- **Tipo 3** (*Summary Net*): tre reti dell'area 0, tutte firmate dall'ABR 2.2.2.2.
- **Tipo 4** (*Summary ASB*): come arrivare all'ASBR 1.1.1.1.
- **Tipo 5**: la default, firmata direttamente da 1.1.1.1.

> **Sotto il cofano · Le aree *stub*.** Una sede di periferia con una sola uscita non ha bisogno di conoscere le route esterne: per uscire passa comunque dall'ABR. Se la si dichiara **stub** (`area 1 stub` su **tutti** i router dell'area), gli LSA di tipo 5 e 4 non entrano e l'ABR annuncia al loro posto una route di default. Nella variante **totally stubby** (`area 1 stub no-summary` sull'ABR) spariscono anche i tipi 3: resta solo la default. È il «tipo di area» della tabella dei requisiti di [L40](L40_ospf_reti.md#l40_6): un router stub e uno no, nella stessa area, non diventano vicini. Esiste infine la **NSSA**, una stub che può ospitare un ASBR: lì le route esterne viaggiano come tipo 7.

<a id="q-l69-03"></a>
**Ferma e prova · Q-L69-03** · *abbinamento*

Abbina ogni LSA a chi lo scrive.

| LSA | Autore |
| --- | --- |
| 1. Tipo 1 | a. il DR del segmento |
| 2. Tipo 2 | b. l'ASBR |
| 3. Tipo 3 | c. ogni router OSPF |
| 4. Tipo 5 | d. l'ABR |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–d, 4–b.** Ogni router descrive sé stesso; il DR descrive il segmento; l'ABR racconta le reti di un'area all'altra; l'ASBR racconta ciò che sta fuori da OSPF.

</details>

---

<a id="l69_5"></a>
## 69.5 Leggere la tabella: O, O IA, E2

Le schede diventano route, e il codice all'inizio della riga dice da quale tipo di scheda viene. Ecco `R3-LAB`:

```
R3-LAB# show ip route ospf
…
Gateway of last resort is 10.0.23.1 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 10.0.23.1, 00:03:27, GigabitEthernet0/0/1
      192.168.10.0/24 is variably subnetted, 3 subnets, 2 masks
O IA     192.168.10.128/27 [110/2] via 10.0.23.1, 00:03:27, GigabitEthernet0/0/1
O IA     192.168.10.160/27 [110/3] via 10.0.23.1, 00:03:27, GigabitEthernet0/0/1
O IA     192.168.10.240/30 [110/2] via 10.0.23.1, 00:03:27, GigabitEthernet0/0/1
```

<a id="t-l69-03"></a>
**Tabella 69.3 · T-L69-03** · i codici delle route OSPF

| Codice | Nome | Da quale LSA | Metrica |
| --- | --- | --- | --- |
| `O` | dentro l'area (*intra-area*) | tipi 1 e 2 | costo calcolato con SPF |
| `O IA` | fra aree (*inter-area*) | tipo 3 | costo fino all'ABR **più** il costo scritto dall'ABR |
| `O E1` | esterna di tipo 1 | tipo 5 | costo fino all'ASBR **più** la metrica esterna |
| `O E2` | esterna di tipo 2 (predefinita) | tipo 5 | **solo** la metrica esterna, uguale ovunque; a parità vince l'ASBR più vicino |

Controlla un conto: `192.168.10.160/27` è la LAN dell'ufficio, su R1. R-CARROZZERIA la raggiunge a costo 1 (la sua uscita verso R1) + 1 (la LAN di R1) = 2, e questo scrive nel tipo 3. R3 aggiunge la propria uscita: 1 + 2 = **3**.

La default, invece, ha metrica 1 dappertutto, su R3 come su R-CARROZZERIA: è una **E2**, la metrica esterna non cresce lungo la strada. Il costo fino all'ASBR il router lo conosce lo stesso, e lo usa come spareggio: con due uscite E2 di uguale metrica, ognuno sceglie la più vicina. Se invece vuoi che metrica esterna e strada interna **si sommino**, per esempio perché una delle due uscite è più lenta e le hai dato una metrica più alta, usi **E1** (`default-information originate metric-type 1`).

**Chi vince?** Se OSPF conosce la **stessa** rete, con lo stesso prefisso, in più modi, non guarda subito il costo. Guarda prima il tipo, in quest'ordine:

> **O** → **O IA** → **E1** → **E2**. Il costo decide solo **a parità di tipo**.

Una strada tutta interna all'area vince su una inter-area anche se costa di più. La distanza amministrativa è 110 per tutte, quindi non può aiutarti a spiegare la scelta.

> **Errore tipico · Confondere `IA` ed `E`.** `IA` vuol dire che la rete sta **dentro OSPF**, in un'altra area. `E1` ed `E2` vogliono dire che la rete viene **da fuori OSPF**: una route statica o un altro protocollo, portati dentro da un ASBR. Se la LAN di una sede ti compare come `E2` invece che `IA`, qualcuno l'ha **ridistribuita** invece di accendere OSPF su quell'interfaccia.

<a id="q-l69-04"></a>
**Ferma e prova · Q-L69-04** · *scelta singola*

Un ABR conosce la stessa rete `10.9.0.0/24` in due modi: come route interna all'area 1 a costo 40 e come route inter-area, attraverso l'area 0, a costo 12. Quale mette in tabella?

- **A.** Quella a costo 12, perché costa meno.
- **B.** Tutte e due, dividendo il traffico.
- **C.** Quella a costo 40, perché è interna all'area.
- **D.** Nessuna delle due, finché non si toglie la doppia.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Hai confrontato i costi, ma il tipo viene prima: il costo conta solo fra route dello stesso tipo.
- **B.** L'ECMP richiede stesso tipo e stesso costo.
- **C.** Giusto: `O` batte `O IA`, qualunque sia il costo.
- **D.** Conoscere una rete in più modi è normale: OSPF ha un ordine preciso per scegliere.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi senza guardare: quali LSA si fermano al confine dell'area? Chi scrive il tipo 3? Perché una `O IA` può costare 3 mentre la `O*E2` resta a 1?

---

<a id="l69_6"></a>
## 69.6 Riassumere sull'ABR: `area range`

Con le aree, R1 non rifà più i conti per ogni sussulto di R3. Ma la sua tabella è ancora lunga, perché l'ABR gli racconta le reti una per una:

```
R1-OFFICINA# show ip route ospf
…
      10.0.0.0/30 is subnetted, 1 subnets
O IA     10.0.23.0 [110/2] via 192.168.10.242, 00:06:11, GigabitEthernet0/0/2
      172.16.0.0/24 is subnetted, 4 subnets
O IA     172.16.0.0 [110/3] via 192.168.10.242, 00:05:48, GigabitEthernet0/0/2
O IA     172.16.1.0 [110/3] via 192.168.10.242, 00:05:48, GigabitEthernet0/0/2
O IA     172.16.2.0 [110/3] via 192.168.10.242, 00:05:48, GigabitEthernet0/0/2
O IA     172.16.3.0 [110/3] via 192.168.10.242, 00:05:48, GigabitEthernet0/0/2
      192.168.10.0/24 is variably subnetted, 5 subnets, 3 masks
O        192.168.10.128/27 [110/2] via 192.168.10.242, 00:06:15, GigabitEthernet0/0/2
```

Quattro righe che dicono la stessa cosa: «di là». In L17 hai imparato che reti contigue e allineate si possono **riassumere** in un blocco solo. Da `172.16.0.0/24` a `172.16.3.0/24` sono quattro `/24` che cominciano a un multiplo di 4: insieme fanno esattamente `172.16.0.0/22`.

Il riassunto si configura **sull'ABR**, nominando l'area **da cui vengono** le reti:

```
R-CARROZZERIA(config)# router ospf 1
R-CARROZZERIA(config-router)# area 1 range 172.16.0.0 255.255.252.0
```

Attenzione a tre particolari.

- `area 1` è l'area **che contiene** le reti, non quella che riceverà il riassunto.
- Si scrive la **maschera** normale, `255.255.252.0`, non la wildcard. È una delle incoerenze storiche di IOS: `network` vuole la wildcard, `area range` la maschera.
- Il comando non ha effetto su un router interno: solo l'ABR scrive gli LSA di tipo 3.

Ora R1 vede:

```
R1-OFFICINA# show ip route ospf
…
      10.0.0.0/30 is subnetted, 1 subnets
O IA     10.0.23.0 [110/2] via 192.168.10.242, 00:09:30, GigabitEthernet0/0/2
      172.16.0.0/22 is subnetted, 1 subnets
O IA     172.16.0.0 [110/3] via 192.168.10.242, 00:00:24, GigabitEthernet0/0/2
      192.168.10.0/24 is variably subnetted, 5 subnets, 3 masks
O        192.168.10.128/27 [110/2] via 192.168.10.242, 00:09:34, GigabitEthernet0/0/2
```

Una riga sola. E c'è un secondo effetto, più prezioso del primo: finché **almeno una** delle quattro reti esiste, il riassunto resta. Se la porta di una delle quattro balla, a R1 non arriva **nessuna** notizia (qui le quattro reti costano uguale; se costassero diversamente, il costo del riassunto potrebbe cambiare, e allora un aggiornamento partirebbe). Il rumore è finito.

La rete `10.0.23.0/30`, il collegamento fra R-CARROZZERIA e R3, resta a parte: non rientra nel blocco.

<a id="es-l69-01"></a>
**Esempio svolto · ES-L69-01** · trentadue negozi in una riga

I **Supermercati Valli** di [L61](L61_gestione_rete.md#l61_1) e [L62](L62_ansible.md#l62_1) tengono `10.20.0.0/24` per il magazzino centrale e danno a ogni negozio una `/24` con il suo numero: il negozio 1 è `10.20.1.0/24`, il 2 è `10.20.2.0/24` e così via. I 32 negozi della zona Nord sono quelli dal 32 al 63, da `10.20.32.0/24` a `10.20.63.0/24`, e stanno tutti nell'area 10. Qual è il riassunto?

1. **Quante reti?** 32 = 2⁵. Servono 5 bit «liberi» in più rispetto alla `/24`: 24 − 5 = **/19**.
2. **È allineato?** Un blocco di 32 nel terzo ottetto deve cominciare a un multiplo di 32. Comincia a 32: sì.
3. **Maschera:** `/19` = `255.255.224.0` (256 − 32 = 224).
4. **Copre di più del dovuto?** Va da `10.20.32.0` a `10.20.63.255`: esattamente i 32 negozi, niente di più.
5. **Il comando**, sull'ABR della zona Nord: `area 10 range 10.20.32.0 255.255.224.0`.

Da 32 LSA di tipo 3 a **uno**, in ogni altra area.

**Il ragionamento in breve:** quante reti (potenza di 2), allineamento, maschera, controllo che il blocco non sporga.

<a id="cg-l69-01"></a>
**Caso guidato · CG-L69-01** · otto uffici

Un Comune (inventato) ha otto uffici, da `10.40.8.0/24` a `10.40.15.0/24`, tutti in area 4. Completa.

1. Otto reti = 2 alla ____: il prefisso del riassunto è 24 − ____ = /____.
2. Il blocco comincia a 8 nel terzo ottetto. 8 è multiplo di ____, la dimensione del blocco: l'allineamento è ____.
3. Maschera: 256 − 8 = ____, quindi `255.255.____.0`.
4. Comando sull'ABR: `area ____ range ____ ____`.
5. Ultimo indirizzo coperto: `10.40.____.255`.

<details>
<summary>Riscontro</summary>

1. 2 alla **3**; 24 − **3** = **/21**.
2. Multiplo di **8**: allineamento **corretto**.
3. **248**, quindi `255.255.248.0`.
4. `area 4 range 10.40.8.0 255.255.248.0`.
5. `10.40.15.255`: 8 + 8 − 1 = 15.

</details>

> **Errore tipico · Il riassunto troppo largo.** Scrivere `area 10 range 10.20.0.0 255.255.0.0` «tanto comprende tutto» sembra comodo, ma in `10.20.x.x` ci sono anche il magazzino centrale e le altre zone: l'ABR Nord dichiara «`10.20.70.0`? da me!» anche se quel negozio sta al Sud. Di solito il prefisso più lungo salva la situazione; ma se la rete del Sud cade, il suo traffico finisce al Nord. Un riassunto è una **promessa**: prometti solo quello che hai.

> **Nel mondo reale · Il piano viene prima.** I riassunti riescono solo se gli indirizzi sono stati dati **a zone contigue**. All'officina non si può: la rete della carrozzeria, `192.168.10.128/27`, sta **in mezzo** a quelle dell'officina, perché in L17 lo spazio era poco e il piano serviva a farci stare tutto. Per tre sedi va benissimo. Per trenta, il blocco di ogni zona si riserva il primo giorno.

<a id="q-l69-05"></a>
**Ferma e prova · Q-L69-05** · *scelta singola*

Le reti da `10.60.16.0/24` a `10.60.19.0/24` stanno in area 2. Quale comando, sull'ABR, le annuncia all'area 0 con una riga sola ed esatta?

- **A.** `area 0 range 10.60.16.0 255.255.252.0`
- **B.** `area 2 range 10.60.16.0 0.0.3.255`
- **C.** `area 2 range 10.60.16.0 255.255.252.0`
- **D.** `area 2 range 10.60.0.0 255.255.0.0`

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Hai scritto l'area che riceve: va indicata quella in cui le reti **si trovano**.
- **B.** È la wildcard: `area range` vuole la maschera.
- **C.** Giusto: quattro `/24` a partire da 16 (multiplo di 4) = `/22` = `255.255.252.0`.
- **D.** È una riga sola, ma copre 256 reti invece di 4: promette ciò che non ha.

</details>

---

<a id="l69_7"></a>
## 69.7 La route verso `Null0`

Sull'ABR, dopo il comando `range`, compare una riga che non hai scritto tu:

```
R-CARROZZERIA# show ip route ospf
…
Gateway of last resort is 192.168.10.241 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 192.168.10.241, 00:12:02, GigabitEthernet0/0/0
      172.16.0.0/16 is variably subnetted, 5 subnets, 2 masks
O        172.16.0.0/22 is a summary, 00:00:41, Null0
O        172.16.0.0/24 [110/2] via 10.0.23.2, 00:11:20, GigabitEthernet0/0/2
O        172.16.1.0/24 [110/2] via 10.0.23.2, 00:11:20, GigabitEthernet0/0/2
O        172.16.2.0/24 [110/2] via 10.0.23.2, 00:11:20, GigabitEthernet0/0/2
O        172.16.3.0/24 [110/2] via 10.0.23.2, 00:11:20, GigabitEthernet0/0/2
      192.168.10.0/24 is variably subnetted, 5 subnets, 3 masks
O        192.168.10.160/27 [110/2] via 192.168.10.241, 00:12:06, GigabitEthernet0/0/0
```

`172.16.0.0/22 is a summary, … Null0`. **`Null0`** lo conosci da [66.7 in L66](L66_progetto_finale.md#l66_7): è un'interfaccia che non esiste fisicamente, il «cestino» del router. Un pacchetto mandato lì viene scartato; al massimo il mittente riceve un messaggio ICMP di destinazione irraggiungibile. È anche il cestino nominato in [37.4 in L37](L37_statiche_ipv4.md#l37_4), parlando del pacchetto che rimbalza.

Perché OSPF ne crea una da solo, e proprio quando riassumi? Segui un pacchetto, con la rete `172.16.2.0/24` di R3 **spenta**.

**Senza la route verso `Null0`:**

1. R1 riceve un pacchetto per `172.16.2.50`. In tabella ha `172.16.0.0/22` verso R-CARROZZERIA: glielo manda. R1 non sa, e non deve sapere, che una delle quattro reti è giù.
2. R-CARROZZERIA non ha più la `/24` di `172.16.2.0`. Cerca la route migliore rimasta… e trova la **default**, verso R1.
3. Rimanda il pacchetto a R1. R1 lo rimanda a R-CARROZZERIA. Avanti e indietro, finché il TTL arriva a zero.

**Con la route verso `Null0`:** al passo 2 R-CARROZZERIA trova `172.16.0.0/22 → Null0`, che è più lunga della default. Il pacchetto finisce nel cestino al primo colpo. Le tre reti accese non ne risentono: le loro `/24` sono ancora più lunghe e vincono sulla `/22`.

Ecco la risposta a **P-L69-02**: è la **B**. Il router ha promesso di conoscere tutta la `/22`; se un pezzo manca, non c'è nessun altro a cui chiedere, e **scartare** è l'unica scelta sensata. Rimandarlo alla default (**A**) crea l'anello che hai appena visto. Mandarlo a un'altra delle tre reti (**C**) non ha senso: il destinatario non è lì. E un router non tiene pacchetti in attesa (**D**): o ha una strada, o li scarta.

Si chiama **discard route**, route di scarto. La regola vale oltre OSPF, e la ritroverai in BGP (L70):

> Chi annuncia un riassunto deve avere, per quel riassunto, una route verso `Null0`.

Quando il riassunto lo fa OSPF con `area … range`, la route di scarto nasce da sola. Quando lo annunci con una statica, la scrivi tu: `ip route 172.16.0.0 255.255.252.0 Null0`. Era anche il modo di spegnere l'anello di L37 fra R1 e la scatoletta: una statica `ip route 192.168.10.0 255.255.255.0 Null0` su R1 avrebbe mandato nel cestino i pacchetti per gli indirizzi non usati, mentre le sottoreti vere, più lunghe, continuavano a funzionare. La route `192.168.0.0/16` verso `Null0` di R-GOMME, in 66.7, applica la stessa idea a tutte le reti private che cominciano con `192.168`.

<a id="f-l69-02"></a>
**Figura 69.2**

![Confronto fra due scene. Senza route di scarto, un pacchetto per la rete spenta 172.16.2.0 rimbalza fra R1 e R-CARROZZERIA finché il TTL si esaurisce. Con la route 172.16.0.0/22 verso Null0, R-CARROZZERIA lo scarta subito; i pacchetti per le reti accese proseguono normalmente.](../figure/L69/F-L69-02.svg)

Lo stesso pacchetto per una rete spenta: senza route di scarto rimbalza fra due router finché muore; con la route verso Null0 si ferma subito.

<a id="q-l69-06"></a>
**Ferma e prova · Q-L69-06** · *vero o falso, con motivazione*

«La riga `172.16.0.0/22 is a summary, Null0` sull'ABR significa che il traffico per tutte e quattro le reti viene scartato.»

<details>
<summary>Riscontro</summary>

**Falso.** Le quattro `/24` sono prefissi **più lunghi** della `/22`, e vincono finché esistono. Nel cestino finisce solo ciò che non corrisponde a nessuna `/24`: gli indirizzi di una rete spenta o mai creata.

</details>

---

<a id="l69_8"></a>
## 69.8 Configurare due aree

La bella notizia: passare a più aree non richiede comandi nuovi, a parte `range`. Cambia solo il **numero dell'area** scritto per ogni interfaccia. Nel laboratorio tutte le interfacce sono gigabit, con il riferimento predefinito: ogni costo vale 1.

**`R1-OFFICINA`**, tutto in area 0, e ASBR per la default:

```
R1-OFFICINA(config)# router ospf 1
R1-OFFICINA(config-router)# router-id 1.1.1.1
R1-OFFICINA(config-router)# network 192.168.10.160 0.0.0.31 area 0
R1-OFFICINA(config-router)# network 192.168.10.240 0.0.0.3 area 0
R1-OFFICINA(config-router)# passive-interface GigabitEthernet0/0/1
R1-OFFICINA(config-router)# default-information originate always
```

La parola `always` dice: «annuncia la default **anche se io non ce l'ho**». Serve qui perché nel laboratorio non c'è nessun provider. Nella rete vera **non** metterla: se la linea cade, è giusto che l'annuncio sparisca (L39).

**`R-CARROZZERIA`**, una porta per area. Il comando sull'interfaccia rende evidente il confine:

```
R-CARROZZERIA(config)# router ospf 1
R-CARROZZERIA(config-router)# router-id 2.2.2.2
R-CARROZZERIA(config-router)# passive-interface GigabitEthernet0/0/1
R-CARROZZERIA(config-router)# exit
R-CARROZZERIA(config)# interface GigabitEthernet0/0/0
R-CARROZZERIA(config-if)# ip ospf 1 area 0
R-CARROZZERIA(config-if)# interface GigabitEthernet0/0/1
R-CARROZZERIA(config-if)# ip ospf 1 area 0
R-CARROZZERIA(config-if)# interface GigabitEthernet0/0/2
R-CARROZZERIA(config-if)# ip ospf 1 area 1
```

**`R3-LAB`**, tutto in area 1. Le tre reti in più sono interfacce **loopback**, comode per simulare LAN senza comprare porte:

```
R3-LAB(config)# interface Loopback0
R3-LAB(config-if)# ip address 172.16.0.1 255.255.255.0
R3-LAB(config-if)# ip ospf network point-to-point
R3-LAB(config-if)# interface Loopback1
R3-LAB(config-if)# ip address 172.16.1.1 255.255.255.0
R3-LAB(config-if)# ip ospf network point-to-point
R3-LAB(config-if)# interface Loopback2
R3-LAB(config-if)# ip address 172.16.2.1 255.255.255.0
R3-LAB(config-if)# ip ospf network point-to-point
R3-LAB(config-if)# exit
R3-LAB(config)# router ospf 1
R3-LAB(config-router)# router-id 3.3.3.3
R3-LAB(config-router)# network 10.0.23.0 0.0.0.3 area 1
R3-LAB(config-router)# network 172.16.0.0 0.0.3.255 area 1
R3-LAB(config-router)# passive-interface GigabitEthernet0/0/2
```

> **Errore tipico · La loopback annunciata come `/32`.** Per OSPF una loopback è un singolo host: anche se le dai una `/24`, la annuncia come `/32`. Il comando `ip ospf network point-to-point` sulla loopback gli fa annunciare la maschera vera. Senza, vedresti `172.16.0.1/32` al posto di `172.16.0.0/24`.

**La verifica sull'ABR.** Il posto giusto dove guardare è `show ip ospf interface brief`: la colonna *Area* dice subito se ogni porta sta dove deve.

```
R-CARROZZERIA# show ip ospf interface brief
Interface    PID   Area            IP Address/Mask    Cost  State Nbrs F/C
Gi0/0/1      1     0               192.168.10.129/27  1     DR    0/0
Gi0/0/0      1     0               192.168.10.242/30  1     P2P   1/1
Gi0/0/2      1     1               10.0.23.1/30       1     DR    1/1
```

```
R-CARROZZERIA# show ip protocols
…
Routing Protocol is "ospf 1"
…
  Router ID 2.2.2.2
  It is an area border router
  Number of areas in this router is 2. 2 normal 0 stub 0 nssa
…
```

`It is an area border router`: il ruolo, detto da lui stesso. Il collegamento con R1 è `P2P` perché nel laboratorio lo imposti come in [40.8](L40_ospf_reti.md#l40_8); quello con R3 resta broadcast, così nel database vedi anche un LSA di tipo 2.

<a id="q-l69-07"></a>
**Ferma e prova · Q-L69-07** · *trova l'errore*

R3 non diventa vicino di R-CARROZZERIA. Su R-CARROZZERIA `show ip ospf interface brief` mostra Gi0/0/2 in area 1. Su R3 trovi:

```
router ospf 1
 router-id 3.3.3.3
 network 10.0.23.0 0.0.0.3 area 0
 network 172.16.0.0 0.0.3.255 area 1
```

Che cosa non va, e che cosa vedresti in `show ip ospf neighbor`?

<details>
<summary>Riscontro</summary>

Il collegamento è in area **0** su R3 e in area **1** su R-CARROZZERIA. L'area è scritta nell'Hello e deve coincidere: i due si ignorano, e la tabella dei vicini resta **vuota**. Correzione su R3: `no network 10.0.23.0 0.0.0.3 area 0`, poi `network 10.0.23.0 0.0.0.3 area 1`. IOS di solito lo segnala anche nel registro, con un messaggio `%OSPF-4-ERRRCV` che parla di *mismatch area ID*. Quando uno dei due lati è in area 0, però, il messaggio compare solo sull'altro: qui lo trovi su R-CARROZZERIA, non su R3. Rileggi [40.6 in L40](L40_ospf_reti.md#l40_6).

</details>

---

<a id="l69_9"></a>
## 69.9 Laboratorio: due aree, un riassunto

<a id="a-l69-01"></a>
**Attività · A-L69-01** · dall'area singola alle due aree

Parti da `L39_ospf_tre_router.pkt` (router, cavi e indirizzi della tabella 39.5, **senza** OSPF) e salvalo come `L69_ospf_due_aree.pkt`. È una topologia di **laboratorio**, separata dalla rete in produzione: OSPF, in officina, resta com'è. Se la ricostruisci da zero, ricorda che sull'ISR4331 la G0/0/2 è un alloggiamento SFP: a router spento ci va il modulo **GLC-T**, su tutti e tre i router, come in [39.9](L39_ospf.md#l39_9).

1. **La fila.** Togli il cavo fra `R1-OFFICINA` G0/0/0 e `R3-LAB` G0/0/0 (o spegni le due porte con `shutdown`).
2. **Il collegamento punto-punto.** Su R1 G0/0/2 e su R-CARROZZERIA G0/0/0 scrivi `ip ospf network point-to-point`. Lo fai **prima** di accendere OSPF; se in Packet Tracer più avanti il vicino non sale, salva e riavvia i due router con `reload`.
3. **OSPF.** Configura i tre router come in 69.8, nell'ordine R1, R-CARROZZERIA, R3. Fra R-CARROZZERIA e R3 lascia passare un minuto, così i ruoli di DR sono quelli del libro.
4. **Le aree.** Su R-CARROZZERIA, `show ip ospf interface brief` e `show ip ospf neighbor`: un vicino per area.
5. **Le schede.** Su R3 e su R1, `show ip ospf database`. Cerca il router 1.1.1.1 fra i tipi 1 di R3. C'è?
6. **Le route.** Su R1 e su R3, `show ip route ospf`. Quante righe `O IA` ha R1?
7. **Prova.** Da PC-UFFICIO, `ping 172.16.3.10` e `ping 172.16.1.1`.

Fin qui il laboratorio è completo. **I passi 8 e 9 sono facoltativi**: in Packet Tracer il comando `area … range` può mancare o funzionare a metà, senza la route verso `Null0`. Provali; se il simulatore li rifiuta, leggi il riscontro e, se vuoi vederli davvero, falli in CML o GNS3, dove gira IOS vero.

8. **Il riassunto.** Su R-CARROZZERIA, `area 1 range 172.16.0.0 255.255.252.0`. Ricontrolla R1 (passo 6) e R-CARROZZERIA: trovi la route verso `Null0`?
9. **La rete spenta.** Su R3, `interface Loopback2` e `shutdown`. Da PC-UFFICIO, `tracert 172.16.2.1`. Che cosa è cambiato in tabella su R1? E su R-CARROZZERIA?

<details>
<summary>Che cosa aspettarsi</summary>

4. Vicini 1.1.1.1 su G0/0/0 (`FULL/  -`) e 3.3.3.3 su G0/0/2 (`FULL/BDR`, se hai rispettato l'ordine). In Packet Tracer lo stato della G0/0/0 può essere scritto `POINT` invece di `P2P`.
5. No: 1.1.1.1 compare come **autore** del tipo 5 e come voce del tipo 4, mai fra i Router Link States dell'area 1. Nell'altro verso succede lo stesso, e ancora di più: su R1, 3.3.3.3 non compare da nessuna parte.
6. **Cinque** `O IA`: le quattro `172.16.x.0` e `10.0.23.0`. La LAN della carrozzeria è `O`, perché sta in area 0. Se il simulatore non accetta `point-to-point` sulle loopback, tre righe compaiono come `/32` (per esempio `172.16.0.1/32`): il conto non cambia, e il ping del passo 7 riesce lo stesso.
7. Rispondono tutti e due.
8. Su R1 le quattro righe diventano una, `172.16.0.0/22`, e le `O IA` sono due. Su R-CARROZZERIA compare `172.16.0.0/22 is a summary, … Null0`.
9. Su R1 **niente**: il riassunto è identico, con la stessa metrica. Su R-CARROZZERIA manca la `/24` di `172.16.2.0`. Il `tracert` mostra R1 (`192.168.10.161`) e poi si ferma a R-CARROZZERIA, che butta il pacchetto: vedi `192.168.10.242` con «host/rete di destinazione non raggiungibile», oppure solo asterischi, secondo la versione. Non c'è nessun rimbalzo infinito.

I passi 8 e 9 descrivono IOS vero. Con le loopback annunciate come `/32` il riassunto funziona allo stesso modo, perché anche quegli indirizzi stanno dentro `172.16.0.0/22`.

</details>

<a id="a-l69-02"></a>
**Attività · A-L69-02** · variante senza istruzioni: la periferia leggera

Riparti dal laboratorio finito e riaccendi Loopback2. Obiettivo: `R3-LAB` deve avere in tabella **una sola** route OSPF, una default, e continuare a raggiungere tutto. Non toccare R1. Ti basta il box sulle aree *stub* di 69.4. Prima di scrivere, prevedi: su quali router va il comando? Che cosa succede nei secondi in cui l'hai scritto su uno solo?

<details>
<summary>Che cosa aspettarsi</summary>

Su R3 `area 1 stub`; su R-CARROZZERIA `area 1 stub no-summary`. Appena configuri il primo dei due, l'adiacenza **cade**: il tipo di area non coincide. Risale quando configuri il secondo.

Alla fine, su R3, `show ip route ospf` mostra soltanto `O*IA 0.0.0.0/0 [110/2] via 10.0.23.1`: è una default **inter-area** (tipo 3, scritta dall'ABR con costo 1, più 1 per l'uscita di R3), non più la `E2` di R1, che nell'area stub non entra. In `show ip ospf database` i blocchi tipo 4 e tipo 5 sono spariti e nel tipo 3 resta solo `0.0.0.0`.

</details>

<a id="ct-l69-01"></a>
**Caso tuo · CT-L69-01** · la zona Sud

La zona Sud dei Supermercati Valli ha **20** negozi, dal 64 all'83: da `10.20.64.0/24` a `10.20.83.0/24`, area 20. Il loro tecnico propone `area 20 range 10.20.64.0 255.255.224.0`.

1. Che cosa copre davvero quel comando?
2. Scrivi una soluzione che copra **esattamente** i 20 negozi con il minor numero di righe.
3. In quale caso la proposta del tecnico è comunque ragionevole?

<details>
<summary>Soluzione</summary>

1. `255.255.224.0` è una `/19`, 32 reti: da `10.20.64.0` a `10.20.95.255`. Comprende anche 12 reti (da 84 a 95) che non sono della zona Sud.
2. 20 non è una potenza di 2, quindi una riga sola non basta: 20 = 16 + 4.
   - `area 20 range 10.20.64.0 255.255.240.0`: `/20`, da 64 a 79 (16 reti, 64 è multiplo di 16);
   - `area 20 range 10.20.80.0 255.255.252.0`: `/22`, da 80 a 83 (4 reti, 80 è multiplo di 4).
3. Solo se i numeri da 84 a 95 sono **liberi** e il piano li **riserva** alla zona Sud, per i negozi futuri. Allora la `/19` promette spazio che è suo di diritto: i pacchetti per i negozi non ancora aperti finiscono nella route verso `Null0` dell'ABR Sud, senza danni. Se invece quei numeri appartengono a un'altra zona, la proposta è il «riassunto troppo largo» di 69.6.

</details>

---

<a id="l69_10"></a>
## 69.10 E all'officina?

Torniamo alla domanda di Marta: «regge ancora?». La risposta onesta è che **all'officina le aree non servono**. Tre sedi, una manciata di router, collegamenti stabili: l'area singola è più semplice da capire e da riparare, e un'area in più non risolverebbe nessun problema che esiste. Il tecnico scrive sul quaderno della rete due righe:

- «OSPF resta in area 0. Si riparla di aree oltre qualche decina di router, o se le sedi si raggruppano in zone.»
- «Da oggi ogni nuova sede riceve un blocco contiguo suo, e accanto se ne lascia uno libero: così un domani si riassume.»

La seconda riga costa niente oggi e vale molto domani. Rossi Gomme l'ha già: la sua `192.168.30.0/24` è un blocco intero, separato dagli altri.

> **Nel mondo reale · E IPv6?** In OSPFv3 ([L41](L41_ospfv3.md#l41)) le aree, l'ABR e l'ASBR sono identici, e c'è anche il riassunto, `area 1 range` seguito da un prefisso IPv6. Cambiano i nomi di alcuni LSA: il tipo 3, per esempio, si chiama *Inter-Area Prefix*.

---

<a id="l69_11"></a>
## 69.11 Spiegalo con parole tue

<a id="e-l69-01"></a>
**Spiegalo con parole tue · E-L69-01** · *risposta aperta*

Spiega a Marta, in 6–8 righe, che cosa sono le aree e che cosa fa il router di confine, usando l'atlante stradale o un'altra immagine tua. Poi dille perché all'officina, per ora, non le usate.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- dice che dentro un'area i router conoscono **tutti i dettagli**, e fuori solo le reti e i costi;
- spiega che il router di confine **traduce** la mappa dettagliata in notizie brevi;
- collega le aree ai **guasti**: un difetto locale resta locale;
- spiega con sincerità che la complessità si paga, e con tre sedi non conviene.

**Esempio:** «Oggi ogni router ha la pianta completa di tutte le nostre sedi, e quando in una si stacca un cavo tutti ridisegnano la pianta. Con trenta sedi sarebbe un continuo. Allora si divide la rete in zone: ogni zona tiene la sua pianta dettagliata, e il router che sta sul confine dice alle altre soltanto "queste reti si raggiungono da me". Se in una zona un cavo fa i capricci, le altre non se ne accorgono nemmeno. Noi però abbiamo tre sedi: la pianta intera sta in un foglio, e aggiungere zone vorrebbe dire solo più cose da sbagliare. Teniamo gli indirizzi in ordine, così il giorno che servirà sarà facile.»

</details>

---

<a id="l69_r2"></a>
## Riepilogo

- Le **aree** limitano la mappa dettagliata e i ricalcoli SPF: un collegamento instabile fa lavorare solo la sua area. Ogni area deve toccare l'**area 0** (*backbone*). L'area appartiene all'**interfaccia**.
- **ABR:** interfacce in più aree, area 0 compresa; una mappa per area. **ASBR:** porta dentro OSPF route esterne, per esempio la default.
- **LSA:** tipo **1** (ogni router) e tipo **2** (il DR) restano **nell'area**; tipo **3** (ABR) annuncia le reti alle altre aree, una per una salvo `range`; tipo **5** (ASBR) porta le route esterne in tutte le aree normali; il tipo 4 dice come raggiungere l'ASBR.
- **Codici:** `O` dentro l'area, `O IA` fra aree, `O E1`/`O E2` esterne (E2 è la predefinita e la metrica non cresce). Ordine di preferenza: **O, O IA, E1, E2**; il costo decide solo a parità di tipo.
- **Riassunto sull'ABR:** `area N range <rete> <maschera>`, dove N è l'area **che contiene** le reti e la maschera è quella normale. Meno righe, e le altre aree non vedono più i sussulti delle singole reti.
- Il riassunto crea sull'ABR una route verso **`Null0`**: scarta i pacchetti per i pezzi mancanti e impedisce l'anello con la default. Chi annuncia un riassunto deve avere la sua route di scarto.
- I riassunti riescono solo con un piano a **blocchi contigui**. Con poche sedi, l'area singola resta la scelta migliore.

---

<a id="l69_v"></a>
## 69.12 Verifica della lezione

Undici domande; le ultime quattro ripassano L40, L39, L17 e L34. Annota la sicurezza, poi controlla nel paragrafo 69.13.

<a id="v-l69-01"></a>
### V-L69-01 · scelta singola

Quali LSA dell'area 3 si trovano anche nel database di un router interno dell'area 0?

- **A.** I tipi 1 e 2 dell'area 3
- **B.** Tutti, perché l'area 0 vede ogni cosa
- **C.** Solo i tipi 1, perché i tipi 2 restano sul segmento
- **D.** Nessuno dei tipi 1 e 2: solo tipi 3 scritti dall'ABR

<a id="v-l69-02"></a>
### V-L69-02 · lettura di un output

```
O*E2  0.0.0.0/0 [110/1] via 10.1.1.1, 00:20:11, GigabitEthernet0/0/0
O IA     10.50.0.0/22 [110/21] via 10.1.1.1, 00:20:15, GigabitEthernet0/0/0
O        10.60.4.0/24 [110/11] via 10.1.2.2, 00:31:40, GigabitEthernet0/0/1
```

Per ogni riga di' se la rete sta nella stessa area del router, in un'altra area o fuori da OSPF. Quale delle tre è probabilmente un riassunto?

<a id="v-l69-03"></a>
### V-L69-03 · calcolo

In area 7 ci sono 16 reti, da `10.70.64.0/24` a `10.70.79.0/24`. Scrivi il comando di riassunto sull'ABR.

<a id="v-l69-04"></a>
### V-L69-04 · scelta singola

Su un ABR hai configurato `area 1 range 10.8.0.0 255.255.248.0`. In area 1 esistono solo `10.8.0.0/24` e `10.8.1.0/24`. Che cosa fa l'ABR con un pacchetto per `10.8.5.5`, se ha anche una route di default?

- **A.** Lo manda verso la default.
- **B.** Lo manda a `10.8.0.0/24`, la prima rete del blocco.
- **C.** Lo scarta, per la route verso `Null0`.
- **D.** Lo restituisce al router che glielo ha mandato.

<a id="v-l69-05"></a>
### V-L69-05 · riordino

Metti in ordine ciò che succede quando si accende una LAN nuova in area 1, finché compare nella tabella di un router interno dell'area 2. (Nessun riassunto.)

- **A.** L'ABR fra area 0 e area 2 riscrive la notizia in un tipo 3 per l'area 2.
- **B.** Il router della LAN aggiorna il proprio LSA di tipo 1, che si diffonde nell'area 1.
- **C.** Il router interno dell'area 2 aggiunge una riga `O IA`.
- **D.** L'ABR fra area 1 e area 0 scrive un tipo 3 per l'area 0.

<a id="v-l69-06"></a>
### V-L69-06 · vero o falso, con motivazione

«Un router ha un'interfaccia in area 1 e una in area 2, e nessuna in area 0. Attraverso di lui le due aree imparano le reti l'una dell'altra e si scambiano il traffico.»

<a id="v-l69-07"></a>
### V-L69-07 · trova l'errore

Su `R3-LAB`, router interno dell'area 1, un collega scrive `area 1 range 172.16.0.0 255.255.252.0`. Su R1 continuano a comparire quattro reti separate. Perché? Che cosa faresti?

<a id="v-l69-08"></a>
### V-L69-08 · ripasso L40 · scelta singola

Nel laboratorio il collegamento R1–R-CARROZZERIA è configurato come punto-punto su entrambi i lati. Quale LSA **non** esiste per quel collegamento?

- **A.** Tipo 1
- **B.** Tipo 2
- **C.** Tipo 3
- **D.** Nessuno: ci sono tutti

<a id="v-l69-09"></a>
### V-L69-09 · ripasso L39 · calcolo

Riferimento `auto-cost reference-bandwidth 10000` su tutti i router, interfacce gigabit. Da R3 la LAN dell'ufficio si raggiunge passando per R-CARROZZERIA e R1. Qual è il costo totale che vedi su R3?

<a id="v-l69-10"></a>
### V-L69-10 · ripasso L17 · scelta singola

Perché `192.168.10.0/25` (ospiti) e `192.168.10.160/27` (ufficio) non si possono riassumere **esattamente** in un blocco solo?

- **A.** Perché non sono contigue: fra loro c'è la rete della carrozzeria.
- **B.** Perché hanno prefissi di lunghezza diversa, e si riassumono solo reti uguali.
- **C.** Perché sono indirizzi privati.
- **D.** Perché il riassunto richiede almeno quattro reti.

<a id="v-l69-11"></a>
### V-L69-11 · ripasso L34 · scenario

Un router ha in tabella `O IA 172.16.0.0/22 [110/3]` e `S 172.16.2.0/24 [200/0]`. Per quale strada va un pacchetto per `172.16.2.50`? E uno per `172.16.3.50`? La distanza amministrativa conta, qui?

---

<a id="l69_s"></a>
## 69.13 Soluzioni ragionate

<a id="s-v-l69-01"></a>
### Soluzione V-L69-01

**Risposta corretta: D.**

- **A.** Restano confinati nella loro area: è lo scopo delle aree.
- **B.** L'area 0 fa da transito per il **traffico**, ma non possiede le mappe delle altre aree.
- **C.** Anche i tipi 1 si fermano al confine.
- **D.** Corretta: l'ABR riscrive le reti in LSA di tipo 3.

Rileggi [69.4](#l69_4).

<a id="s-v-l69-02"></a>
### Soluzione V-L69-02

`0.0.0.0/0` con `E2`: **fuori da OSPF**, portata dentro da un ASBR. `10.50.0.0/22` con `IA`: in **un'altra area**. `10.60.4.0/24` con `O`: **nella stessa area**. Il probabile riassunto è la `10.50.0.0/22`: una `/22` è una misura insolita per una LAN e tipica di quattro `/24` accorpate da un ABR. Dall'output non puoi averne la certezza. Rileggi [69.5](#l69_5).

<a id="s-v-l69-03"></a>
### Soluzione V-L69-03

16 = 2⁴, quindi 24 − 4 = `/20`, maschera `255.255.240.0`. 64 è multiplo di 16: allineato. Comando: `area 7 range 10.70.64.0 255.255.240.0`, che copre da `10.70.64.0` a `10.70.79.255`. Rileggi [ES-L69-01](#es-l69-01).

<a id="s-v-l69-04"></a>
### Soluzione V-L69-04

**Risposta corretta: C.**

- **A.** Succederebbe senza la route di scarto: `10.8.0.0/21` verso `Null0` è più lunga della default e vince.
- **B.** `10.8.5.5` non appartiene a quella rete.
- **C.** Corretta: nessuna `/24` corrisponde, corrisponde la `/21` verso `Null0`.
- **D.** È l'anello che la route di scarto serve a impedire.

Rileggi [69.7](#l69_7).

<a id="s-v-l69-05"></a>
### Soluzione V-L69-05

**Ordine corretto: B, D, A, C.**

Dettaglio nell'area 1, poi notizia breve nell'area 0, poi notizia breve riscritta per l'area 2, infine la riga in tabella. Rileggi [69.4](#l69_4).

<a id="s-v-l69-06"></a>
### Soluzione V-L69-06

**Falso.** Lo scambio fra aree passa sempre dall'**area 0**: un router con interfacce solo in area 1 e area 2 non fa da ABR fra loro, e le due aree restano isolate l'una dall'altra. Se lo stesso router avesse anche una porta in area 0, sarebbe un ABR e le collegherebbe. Rileggi [69.3](#l69_3).

<a id="s-v-l69-07"></a>
### Soluzione V-L69-07

Il riassunto fra aree lo fa solo chi scrive gli LSA di tipo 3, cioè l'**ABR**. R3 è un router interno: il comando viene accettato ma non ha effetto. Va tolto da R3 (`no area 1 range 172.16.0.0 255.255.252.0`) e scritto su `R-CARROZZERIA`. Rileggi [69.6](#l69_6).

<a id="s-v-l69-08"></a>
### Soluzione V-L69-08

**Risposta corretta: B.**

- **A.** Ogni router scrive sempre il suo tipo 1, che descrive anche i collegamenti punto-punto.
- **B.** Corretta: il tipo 2 lo scrive il DR, e su un punto-punto non si elegge nessun DR.
- **C.** La rete `192.168.10.240/30` viene annunciata all'area 1 proprio con un tipo 3.
- **D.** Manca il tipo 2.

Rileggi [40.2 in L40](L40_ospf_reti.md#l40_2).

<a id="s-v-l69-09"></a>
### Soluzione V-L69-09

Ogni gigabit costa 10 000 ÷ 1000 = 10. Uscite lungo la strada: R3 verso R-CARROZZERIA (10), R-CARROZZERIA verso R1 (10), LAN di R1 (10): totale **30**. Rileggi [39.5 in L39](L39_ospf.md#l39_5).

<a id="s-v-l69-10"></a>
### Soluzione V-L69-10

**Risposta corretta: A.**

- **A.** Corretta: fra `.127` e `.160` c'è `.128/27`, la carrozzeria. Un blocco che le comprenda tutte e due, la `/24`, promette anche quella.
- **B.** Reti di misura diversa si possono riassumere, se insieme riempiono un blocco allineato (per esempio una `/25` e due `/26` adiacenti).
- **C.** Privato o pubblico non conta per il riassunto.
- **D.** Ne bastano due, se sono contigue e allineate.

Rileggi [17.6 in L17](L17_subnetting_3.md#l17_6).

<a id="s-v-l69-11"></a>
### Soluzione V-L69-11

`172.16.2.50` segue la **statica** `/24`; `172.16.3.50` segue la `O IA` `/22`. La distanza amministrativa **non** conta: serve a scegliere fra route con lo **stesso** prefisso, e qui i prefissi sono diversi. Decide il prefisso più lungo, anche se la statica ha distanza 200. Rileggi [34.4 in L34](L34_router_decide.md#l34_4) e [34.5](L34_router_decide.md#l34_5).

---

<a id="l69_k"></a>
## 69.14 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L69-01 | Perché si divide OSPF in aree? | Mappe più piccole, ricalcoli SPF solo nell'area, riassunti al confine |
| K-L69-02 | Che cos'è l'area 0? | La dorsale: ogni altra area deve toccarla, il traffico fra aree ci passa |
| K-L69-03 | ABR e ASBR? | ABR: interfacce in più aree, compresa la 0. ASBR: importa route esterne a OSPF |
| K-L69-04 | Quali LSA restano nell'area? | Tipo 1 (ogni router) e tipo 2 (DR) |
| K-L69-05 | Tipo 3 e tipo 5? | 3: l'ABR annuncia le reti di un'altra area. 5: l'ASBR annuncia le route esterne |
| K-L69-06 | `O`, `O IA`, `O E2`? | Stessa area; altra area; esterna con metrica che non cresce |
| K-L69-07 | Ordine di preferenza fra route OSPF? | O, O IA, E1, E2; il costo solo a parità di tipo |
| K-L69-08 | Comando per riassumere quattro /24 dell'area 1 da `172.16.0.0`? | Sull'ABR: `area 1 range 172.16.0.0 255.255.252.0` |
| K-L69-09 | Perché il riassunto crea una route verso `Null0`? | Per scartare i pacchetti dei pezzi mancanti ed evitare l'anello con la default |
| K-L69-10 | `default-information originate always`? | Annuncia la default anche se il router non ne ha una; comodo in laboratorio, rischioso in produzione |

---

<a id="l69_f"></a>
## Fonti della lezione

- J. Moy, *OSPF Version 2*, RFC 2328, 1998: aree e dorsale (§ 3), tipi di LSA (§ 12 e appendice A.4), ordine di preferenza dei percorsi (§ 11), intervalli di indirizzi dell'area (§ 12.4.3).
- P. Murphy, *The OSPF Not-So-Stubby Area (NSSA) Option*, RFC 3101, 2003 (tipo 7).
- R. Coltun e altri, *OSPF for IPv6*, RFC 5340, 2008 (nomi degli LSA in OSPFv3).
- Cisco, *IP Routing Configuration Guide*, IOS XE 17.x, capitoli «Configuring OSPF» e «OSPFv2 Local RIB», e *OSPF Command Reference*: `area range`, route di scarto, aree stub, `default-information originate always`. Tipo di rete delle loopback (non riscontrato).
- Cisco Networking Academy, attività *Packet Tracer* 9.2.2.6 *Configuring Multiarea OSPFv2*, copia dell'Università di Radford: <https://sites.radford.edu/~hlee3/classes/itec453_spring2023/Labs/Cisco_ScalingNetworks/ScaNv6/ScaN%20v6%20Student%20Packet%20Tracer%20Source%20Files/9.2.2.6%20Packet%20Tracer%20-%20Configuring%20Multiarea%20OSPFv2%20Instructions.docx>.
- Cisco, *IP Routing: OSPF Command Reference*: formato di `show ip ospf database` e `show ip protocols` (`show ip protocols` vi è solo nominato: formato (non riscontrato)).

Gli output sono ricostruiti sulla configurazione mostrata, abbreviati con `…`; età, numeri di sequenza e checksum degli LSA sono d'esempio. I riassunti sono stati ricontrollati con Python (modulo `ipaddress`). I Supermercati Valli e il Comune degli otto uffici sono inventati. Resta da verificare se Packet Tracer accetta `area range` e `ip ospf network point-to-point` sulle loopback; per questo i passi 8 e 9 del laboratorio sono facoltativi.

---

[← Lezione 68 · Verso l'esame: simulazioni](L68_verso_esame.md) · [Indice](../README.md#indice) · [Lezione 70 · BGP: parlare con Internet →](L70_bgp.md)
