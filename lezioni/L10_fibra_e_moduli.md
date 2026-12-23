<a id="L10"></a>
# Lezione 10 · La fibra e i moduli

*Parte II · Come viaggiano i messaggi*

| | |
| --- | --- |
| **Durata** | Circa un'ora e un quarto. La pausa naturale è dopo il paragrafo 10.4. |
| **Ti serve** | Quaderno. Per l'attività 10.7, se a casa hai la fibra, uno sguardo alla presa ottica (solo guardare). |
| **Prima di questa lezione** | [L09 Il rame](L09_rame.md): il limite dei 100 metri e le interferenze. |
| **Esame CCNA v2.0** | Obiettivo 1.1 (interfacce e cavi): fibra monomodale e multimodale, connettori, moduli SFP, collegare la scelta alla distanza. |

**Alla fine di questa lezione saprai:**

1. spiegare come viaggia la luce in una fibra e perché la fibra non teme i disturbi elettrici;
2. distinguere fibra **multimodale** e **monomodale**: nucleo, sorgente di luce, distanze, colori;
3. riconoscere i connettori **LC**, **SC**, **ST** e **MPO**;
4. spiegare che cosa sono i moduli **SFP**, **SFP+** e **QSFP** e perché devono «combaciare»;
5. scegliere fibra e moduli per un collegamento, data la distanza e la velocità.

---

<a id="L10_1"></a>
## 10.1 Il caso di oggi: due capannoni

La **Falegnameria Conti** ha due capannoni nella stessa area industriale: in uno si taglia il legno, nell'altro ci sono gli uffici e il magazzino. Fra i due ci sono **400 metri** di cavidotto. Il titolare vuole collegare le due reti a **10 Gbit/s**, perché le macchine a controllo numerico scaricano file di progetto molto grandi dal server negli uffici.

Il rame è fuori gioco: 400 metri sono quattro volte il limite di L09. E c'è un secondo problema, meno ovvio: i due capannoni hanno impianti elettrici diversi e sono esposti ai fulmini. Un cavo di rame fra due edifici può portare da uno all'altro sovratensioni pericolose per gli apparati.

Serve un mezzo che vada lontano e che **non conduca elettricità**. Serve la fibra ottica.

<a id="L10_P"></a>
### Prova a indovinare

<a id="P-L10-01"></a>
**Prova a indovinare · P-L10-01** · *previsione*

Come viaggiano i bit in una fibra ottica?

- **A.** Come corrente elettrica in un filo di vetro molto sottile.
- **B.** Come onde radio in un tubo di plastica.
- **C.** Come impulsi di luce, guidati dentro un filo di vetro.
- **D.** Come onde sonore ad altissima frequenza.

<a id="P-L10-02"></a>
**Prova a indovinare · P-L10-02** · *previsione*

Esistono due tipi principali di fibra: uno con il nucleo di vetro «largo» (circa 50 millesimi di millimetro) e uno con il nucleo «stretto» (circa 9). Quale arriva più lontano?

- **A.** Quello con il nucleo stretto.
- **B.** Quello con il nucleo largo: passa più luce.
- **C.** Arrivano alla stessa distanza; cambia solo il prezzo.
- **D.** Dipende dal colore della guaina.

Le risposte arriveranno nei paragrafi 10.2 e 10.3.

<a id="L10_R"></a>
### Cosa ti serve già sapere

<a id="R-L10-01"></a>
**Controllo lampo · R-L10-01**

Qual è la lunghezza massima di un collegamento Ethernet su rame a coppie intrecciate?

<details>
<summary>Riscontro</summary>

**100 metri**. Un cavo di categoria superiore non allunga questo limite; alle velocità più alte, anzi, la distanza può essere minore (la Cat6 a 10 Gbit/s si ferma a circa 55 m). Rileggi [9.3 in L09](L09_rame.md#L09_3).

</details>

<a id="R-L10-02"></a>
**Controllo lampo · R-L10-02**

Quali sono i due nemici del segnale sul rame?

<details>
<summary>Riscontro</summary>

Le **interferenze esterne** (EMI) e la **diafonia** fra i fili. Oggi vedrai un mezzo che non teme né le une né l'altra. Rileggi [9.2 in L09](L09_rame.md#L09_2).

</details>

---

<a id="L10_2"></a>
## 10.2 La luce nel vetro

Ecco la risposta a **P-L10-01**: è la **C**. In una fibra ottica i bit sono **impulsi di luce**: luce accesa e spenta, o di intensità diversa, milioni o miliardi di volte al secondo. Non c'è corrente elettrica (**A**): il vetro è un isolante. Non ci sono onde radio (**B**) né suono (**D**).

Una fibra è fatta di due strati di vetro purissimo, sottili come un capello:

- al centro il **nucleo** (*core*), dove viaggia la luce;
- intorno il **mantello** (*cladding*), di un vetro leggermente diverso.

Il trucco è che la luce, quando colpisce con un angolo radente il confine fra nucleo e mantello, **rimbalza** e resta nel nucleo, come in un tubo di specchi. Il fenomeno si chiama **riflessione totale interna**. Intorno al mantello ci sono strati di plastica che proteggono la fibra e la rendono maneggevole.

Da questo derivano i grandi vantaggi della fibra:

- **distanze lunghe**: la luce nel vetro si attenua pochissimo, e si arriva a chilometri o decine di chilometri;
- **immunità ai disturbi**: i motori e i cavi della corrente non disturbano la luce;
- **isolamento elettrico**: fra due edifici non passa corrente, né sovratensioni da fulmini;
- **velocità altissime**: la fibra porta oggi da 1 a 400 Gbit/s e oltre.

Di solito una connessione usa **due fibre**: una per trasmettere e una per ricevere. Per questo i cavi di collegamento in fibra sono spesso «doppi» (*duplex*).

<a id="F-L10-01"></a>
**Figura 10.1**

![Una fibra ottica tagliata per il lungo: la luce viaggia nel nucleo rimbalzando sul confine con il mantello, e segue la fibra anche quando curva. Se la curva è troppo stretta, parte della luce si perde.](../figure/L10/F-L10-01.svg)

Nel nucleo la luce rimbalza sul confine con il mantello e resta intrappolata, anche quando la fibra curva.

<a id="Q-L10-01"></a>
**Ferma e prova · Q-L10-01** · *scelta multipla (più risposte giuste)*

Quali di questi sono vantaggi della fibra rispetto al rame? Seleziona tutte le risposte corrette.

- **A.** Non risente delle interferenze elettromagnetiche.
- **B.** Non conduce elettricità fra due edifici.
- **C.** Si può piegare a piacere, anche ad angolo retto.
- **D.** Copre distanze molto più lunghe.
- **E.** Si collega con lo stesso connettore RJ-45 del rame.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D.**

- **A.** Corretta: la luce non è disturbata dai campi elettromagnetici.
- **B.** Corretta: il vetro è isolante.
- **C.** Al contrario: con una curva troppo stretta la luce esce dal nucleo, e il vetro può rompersi. Le fibre hanno un **raggio minimo di curvatura**.
- **D.** Corretta.
- **E.** La fibra ha connettori propri (paragrafo 10.5).

</details>

---

<a id="L10_3"></a>
## 10.3 Multimodale e monomodale

In un nucleo **largo**, la luce può percorrere molte strade diverse: alcuni raggi vanno quasi dritti, altri rimbalzano di più e fanno più strada. Ognuna di queste strade si chiama **modo**. Poiché fanno percorsi di lunghezza diversa, i raggi di uno stesso impulso arrivano in momenti leggermente diversi: l'impulso si «allarga». Dopo una certa distanza (di solito qualche centinaio di metri, meno alle velocità più alte), gli impulsi allargati si sovrappongono e il ricevitore non distingue più un bit dal successivo. Questo fenomeno si chiama **dispersione modale**.

In un nucleo **stretto** (circa 9 µm), la luce ha praticamente **una sola strada**: niente dispersione modale, e gli impulsi restano netti per chilometri.

Ecco la risposta a **P-L10-02**: è la **A**. Sembra controintuitivo, ma è il nucleo **stretto** ad arrivare più lontano. Passa meno luce (l'intuizione di **B**), ma è luce ordinata. Le distanze non sono uguali (**C**), e il colore della guaina (**D**) serve solo a riconoscere il tipo di fibra, non decide nulla.

<a id="T-L10-01"></a>
**Tabella 10.1 · T-L10-01** · i due tipi di fibra

| | **Multimodale** (MMF) | **Monomodale** (SMF) |
| --- | --- | --- |
| Nucleo | 50 µm (o 62,5 µm nelle fibre più vecchie) | circa 9 µm |
| Mantello | 125 µm | 125 µm |
| Sorgente di luce | LED o laser economici (VCSEL), luce a 850 nm | laser, luce a 1.310 o 1.550 nm |
| Distanze tipiche | di solito qualche centinaio di metri; fino a circa 1 km a 1 Gbit/s, meno di 100 m con fibre vecchie o velocità molto alte | da qualche km a decine di km |
| Costo dei moduli | più basso | più alto |
| Colore tipico della guaina | **acqua** (OM3, OM4; OM4 talvolta viola), **arancione** (OM1, OM2, più vecchie) | **giallo** |
| Dove | dentro un edificio, data center, campus piccoli | fra edifici lontani, reti dei provider, la fibra che arriva a casa |

Le fibre multimodali hanno anche una **classe**: OM1, OM2, OM3, OM4, OM5. Da OM1 a OM4, più alto è il numero, più velocità e distanza sopportano. La OM5 di solito arriva lontano quanto la OM4: la supera solo con moduli particolari, che usano più «colori» di luce insieme. I «nm» (nanometri) indicano il **colore** della luce, che nelle fibre è quasi sempre infrarosso, quindi invisibile.

<a id="F-L10-02"></a>
**Figura 10.2**

![Confronto fra fibra multimodale, dove raggi con percorsi diversi arrivano in tempi diversi e allargano l'impulso, e fibra monomodale, dove la luce ha una sola strada e l'impulso resta netto anche dopo lunghe distanze.](../figure/L10/F-L10-02.svg)

Nel nucleo largo della fibra multimodale i raggi fanno percorsi di lunghezza diversa e l'impulso si allarga; nel nucleo stretto della monomodale la strada è una sola e l'impulso resta netto.

<a id="Q-L10-02"></a>
**Ferma e prova · Q-L10-02** · *scelta singola*

In un armadio trovi una bobina di fibra con la guaina **gialla**. Che fibra è, molto probabilmente?

- **A.** Monomodale
- **B.** Multimodale OM1
- **C.** Multimodale OM3
- **D.** Non è fibra: il giallo si usa per il rame Cat6

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: il giallo è il colore convenzionale della monomodale.
- **B.** Le vecchie multimodali OM1 e OM2 sono di solito arancioni.
- **C.** Le OM3 e OM4 sono di solito color acqua.
- **D.** I cavi in rame possono avere guaine di molti colori, ma una bobina di fibra gialla è la monomodale. Il colore è una convenzione molto diffusa, non una garanzia: in caso di dubbio si legge la scritta stampata sulla guaina.

</details>

---

<a id="L10_4"></a>
## 10.4 Distanze tipiche

Gli standard Ethernet in fibra si chiamano come quelli in rame, ma dopo il trattino hanno due lettere. La **prima** indica il tipo di ottica: **S** per *short* (corta, multimodale, 850 nm), **L** per *long* (lunga, di norma monomodale, 1.310 nm), **E** per *extended* (estesa, monomodale, 1.550 nm).

<a id="T-L10-02"></a>
**Tabella 10.2 · T-L10-02** · alcuni standard in fibra e le loro distanze indicative

| Standard | Velocità | Fibra | Distanza indicativa |
| --- | --- | --- | --- |
| **1000BASE-SX** | 1 Gbit/s | multimodale | circa 550 m (su OM2; di più su OM3 e OM4) |
| **1000BASE-LX** | 1 Gbit/s | monomodale (uso normale); anche multimodale | 5 km su monomodale (10 km nella variante LX10 e nei moduli Cisco LX/LH); circa 550 m su multimodale |
| **10GBASE-SR** | 10 Gbit/s | multimodale | 300 m su OM3, 400 m su OM4 |
| **10GBASE-LR** | 10 Gbit/s | monomodale | 10 km |
| **10GBASE-ER** | 10 Gbit/s | monomodale | 40 km |

Non serve impararla a memoria cifra per cifra. Serve il **ragionamento**: multimodale per le centinaia di metri, monomodale per i chilometri; più alta è la velocità, più corta è la distanza raggiungibile sulla multimodale.

Un'eccezione da conoscere: a 1 Gbit/s un modulo **LX** può lavorare anche su multimodale (con le fibre più vecchie serve un cavetto di adattamento speciale). Un **10GBASE-LR**, invece, vuole la monomodale.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a rispondere a voce: perché il nucleo stretto va più lontano? Di che colore è di solito la monomodale?

---

<a id="L10_5"></a>
## 10.5 I connettori

<a id="F-L10-03"></a>
**Figura 10.3**

![Quattro connettori per fibra: LC piccolo con linguetta, spesso in coppia; SC quadrato più grande; ST rotondo con ghiera a baionetta; MPO largo e rettangolare con molte fibre affiancate.](../figure/L10/F-L10-03.svg)

I connettori più comuni: LC (piccolo, il più diffuso sui moduli), SC (quadrato), ST (a baionetta, storico), MPO (molte fibre insieme).

| Connettore | Come è fatto | Dove lo trovi |
| --- | --- | --- |
| **LC** | Piccolo, con linguetta a scatto, spesso in coppia | Il più comune: sui moduli SFP degli switch |
| **SC** | Quadrato, più grande, a pressione | Pannelli di permutazione, la presa della fibra di casa |
| **ST** | Rotondo, con ghiera a baionetta | Impianti vecchi |
| **MPO** | Largo, con 12 o più fibre in un solo connettore | Data center, collegamenti a 40 e 100 Gbit/s |

> **Nel mondo reale · Il connettore verde.** La presa della fibra di casa (FTTH) usa di solito un connettore SC **verde**: il verde indica una variante con la punta lucidata obliqua (*APC*), che riflette meno luce indietro. I connettori con la punta dritta (*UPC*) sono di solito blu. Non vanno collegati fra loro: entrano nello stesso adattatore, ma le punte non combaciano, la luce si perde e le superfici possono rovinarsi.

---

<a id="L10_6"></a>
## 10.6 I moduli: SFP e compagni

Uno switch non sa in anticipo se lo collegherai con fibra multimodale a 300 metri o con monomodale a 10 km. Per questo le porte in fibra sono quasi sempre **vuote**: sono alloggiamenti in cui si inserisce un **modulo** (*transceiver*, trasmettitore-ricevitore), che contiene il laser, il ricevitore e il connettore. Si può inserire e togliere a caldo, senza spegnere lo switch.

<a id="T-L10-03"></a>
**Tabella 10.3 · T-L10-03** · i formati dei moduli

| Formato | Velocità tipica |
| --- | --- |
| **SFP** (*Small Form-factor Pluggable*) | 1 Gbit/s |
| **SFP+** | 10 Gbit/s |
| **SFP28** | 25 Gbit/s |
| **QSFP+** (*Quad SFP*) | 40 Gbit/s |
| **QSFP28** | 100 Gbit/s |

È il **modulo** a decidere tipo di fibra e distanza. Un modulo SFP+ **10GBASE-SR** vuole fibra multimodale e arriva a qualche centinaio di metri; un SFP+ **10GBASE-LR** vuole monomodale e arriva a 10 km. Nella stessa porta puoi mettere l'uno o l'altro.

La regola d'oro: **i due capi devono combaciare**. Stesso standard (per esempio LR con LR), stesso tipo di fibra fra i due, stessa velocità. Un modulo SR da un capo e un LR dall'altro non si parlano: usano luce di colore diverso su fibre di tipo diverso.

E le due fibre di una coppia vanno **incrociate**: la trasmissione di un capo deve arrivare alla ricezione dell'altro. I cavi duplex già pronti lo fanno da soli; nei pannelli si fa attenzione a non scambiare due volte.

> **Nel mondo reale · Moduli in rame e cavi DAC.** Esistono anche moduli SFP con la presa RJ-45, per usare il rame in una porta pensata per la fibra. E nei data center, fra apparati dello stesso armadio, si usano spesso cavi **DAC** (*Direct Attach Copper*): un cavo di rame corto con i due moduli già saldati alle estremità, economico per pochi metri.

<a id="ES-L10-01"></a>
**Esempio svolto · ES-L10-01** · la soluzione per la Falegnameria Conti

Ragioniamo con quattro domande.

1. **Distanza:** 400 m.
2. **Velocità:** 10 Gbit/s.
3. **Tipo di fibra:** con la multimodale, 10GBASE-SR arriva a 300 m su OM3 e a 400 m su OM4. 400 m sono **esattamente il limite** della OM4: nessun margine per i connettori, le giunte, l'invecchiamento, un ampliamento futuro a velocità più alte. Con la **monomodale** e 10GBASE-LR si arriva a 10 km: margine enorme.
4. **Moduli:** due SFP+ **10GBASE-LR**, uno per capannone, e una coppia di fibre monomodali con connettori LC.

**Scelta:** fibra **monomodale** e moduli **LR**. I moduli costano un po' di più, ma la fibra posata nel cavidotto durerà decenni, e la monomodale potrà portare velocità più alte in futuro semplicemente cambiando i moduli.

**Il ragionamento in breve:** distanza e velocità scelgono il tipo di fibra; lascia sempre **margine**; la fibra resta, i moduli si cambiano.

<a id="CG-L10-01"></a>
**Caso guidato · CG-L10-01** · il modulo dall'altra parte

Nello switch del capannone A il tecnico ha inserito un modulo SFP+ 10GBASE-LR. Completa.

1. Nello switch del capannone B serve un modulo **____** (formato) **____** (standard).
2. La fibra fra i due deve essere **____** (multimodale / monomodale).
3. Il connettore più probabile sui moduli è **____**.
4. La fibra che esce dalla trasmissione del modulo A deve arrivare alla **____** del modulo B.

<details>
<summary>Riscontro</summary>

1. **SFP+**, **10GBASE-LR**: i due capi devono combaciare.
2. **Monomodale**.
3. **LC** (duplex).
4. Alla **ricezione**: le due fibre sono incrociate fra i due capi.

</details>

<a id="CT-L10-01"></a>
**Caso tuo · CT-L10-01** · il magazzino di Marta

In L09 (CT-L09-01) il magazzino dell'Officina Rossi era a 120 m dalla scatoletta dell'ufficio, troppo per il rame. Il collegamento deve andare a **1 Gbit/s**. Nell'ufficio, però, c'è solo la scatoletta del provider, che ha porte RJ-45 e nessun alloggiamento per moduli.

Proponi una soluzione completa in fibra: tipo di fibra, standard, moduli o apparati alle due estremità.

<details>
<summary>Soluzione</summary>

Una soluzione ragionevole:

- **Fibra multimodale OM3** (o OM4) fra ufficio e magazzino: 120 m sono ben dentro i circa 550 m di 1000BASE-SX. Anche la monomodale con 1000BASE-LX andrebbe benissimo, con più margine per il futuro.
- **Alle due estremità** servono apparati con un alloggiamento SFP. La scatoletta del provider non ce l'ha, quindi:
  - in ufficio, uno **switch** con almeno una porta SFP, collegato con un cavo in rame alla scatoletta; oppure un piccolo **convertitore di mezzo** (*media converter*) che ha da un lato una presa RJ-45 e dall'altro un modulo SFP;
  - in magazzino, uno switch con porta SFP, a cui collegare il PC (e magari in futuro le telecamere e un access point).
- **Moduli:** due SFP **1000BASE-SX** (o due 1000BASE-LX se si sceglie la monomodale), uguali ai due capi.

Se la tua soluzione rispetta le tre regole (tipo di fibra adatto alla distanza, moduli uguali ai due capi, un apparato con alloggiamento SFP a ogni estremità), è corretta.

</details>

---

<a id="L10_7"></a>
## 10.7 Sicurezza e cura

> **Errore tipico · Guardare dentro una fibra per «vedere se c'è luce».** La luce delle fibre è quasi sempre **infrarossa**, quindi invisibile, e i laser della monomodale possono danneggiare l'occhio. Non guardare mai dentro un connettore o un modulo acceso. Per controllare se c'è luce si usano appositi misuratori.

Altre due regole pratiche:

- **pulizia**: un granello di polvere sulla punta di un connettore, grande quanto il nucleo, può bloccare la luce. I connettori si tengono con i tappini e si puliscono con strumenti appositi prima di collegarli;
- **curve**: mai piegare la fibra ad angolo stretto né schiacciarla con le fascette strette.

<a id="A-L10-01"></a>
**Attività · A-L10-01** · la fibra di casa

Se a casa hai una connessione in fibra fino all'abitazione (FTTH), cerca la **presa ottica** a muro, da cui un cavetto va al modem-router o a una scatoletta separata (l'ONT, il terminale ottico del provider).

1. Guarda, **senza scollegare nulla**: di che colore è il cavetto? E il connettore?
2. Annota sul quaderno che tipo di fibra e di connettore ti aspetti, in base a questa lezione.

<details>
<summary>Che cosa aspettarsi</summary>

Una fibra **monomodale**, perché la rete del provider copre chilometri, e di solito un connettore **SC verde** (punta lucidata obliqua, APC). Il cavetto può essere **giallo**, il colore tipico della monomodale, ma anche bianco o di un altro colore: dipende da chi lo fornisce. Se non hai la fibra fino a casa, nessun problema: rivedrai questi oggetti in qualunque armadio di rete.

</details>

---

<a id="L10_8"></a>
## 10.8 Spiegalo con parole tue

<a id="E-L10-01"></a>
**Spiegalo con parole tue · E-L10-01** · *risposta aperta*

Il titolare della falegnameria chiede: «Perché non usiamo la fibra arancione che ho in magazzino, avanzata da un vecchio lavoro? Costa niente». Rispondi in 4–6 righe.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- riconosce che l'arancione indica di solito una **multimodale vecchia** (OM1 o OM2);
- spiega che a **10 Gbit/s** la multimodale vecchia non arriva nemmeno a 100 metri (circa 33 m la OM1, circa 80 m la OM2), molto meno dei **400 m** necessari (la dispersione modale);
- conclude che serve la **monomodale**, magari con un costo iniziale più alto ma con margine per decenni.

**Esempio:** «La fibra arancione è una multimodale di vecchia generazione. Nel suo nucleo largo la luce prende tante strade diverse, e a 10 gigabit gli impulsi si confondono prima dei 100 metri: non arriverebbe ai 400 metri fra i capannoni. La monomodale gialla ha un nucleo strettissimo, la luce fa una strada sola e arriva a chilometri. Costa un po' di più adesso, ma resterà nel cavidotto per vent'anni.»

</details>

---

<a id="L10_R2"></a>
## Riepilogo

- In fibra i bit sono **impulsi di luce**; la luce resta nel **nucleo** per **riflessione totale interna** sul confine con il **mantello**.
- Vantaggi: **distanze lunghe**, **immunità ai disturbi**, **isolamento elettrico** fra edifici, velocità altissime. Di solito si usano **due fibre**, una per direzione.
- **Multimodale** (nucleo 50 o 62,5 µm, 850 nm, centinaia di metri, guaina acqua o arancione). **Monomodale** (nucleo circa 9 µm, laser 1.310 o 1.550 nm, chilometri, guaina gialla).
- La **dispersione modale** limita la distanza della multimodale.
- Standard: **SX/SR** = multimodale corta; **LX/LR** = monomodale lunga; **ER** = monomodale estesa.
- Connettori: **LC** (il più comune sui moduli), **SC**, **ST**, **MPO**.
- Moduli: **SFP** 1G, **SFP+** 10G, **SFP28** 25G, **QSFP+** 40G, **QSFP28** 100G. Il modulo decide fibra e distanza; **i due capi devono combaciare**.
- Mai guardare dentro una fibra; connettori puliti; niente curve strette.

---

<a id="L10_V"></a>
## 10.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L06, L08 e L09. Annota la sicurezza, poi controlla nel paragrafo 10.10.

<a id="V-L10-01"></a>
### V-L10-01 · scelta singola

Che cosa limita la distanza di una fibra multimodale?

- **A.** Le interferenze elettromagnetiche.
- **B.** La diafonia fra le due fibre della coppia.
- **C.** Il colore della guaina.
- **D.** La dispersione modale: i raggi fanno percorsi diversi e l'impulso si allarga.

<a id="V-L10-02"></a>
### V-L10-02 · abbinamento

Abbina il modulo all'uso più adatto.

| Modulo | Uso |
| --- | --- |
| 1. SFP 1000BASE-SX | a. 10 Gbit/s fra due sedi a 25 km |
| 2. SFP+ 10GBASE-LR | b. 1 Gbit/s fra due armadi dello stesso edificio, su multimodale |
| 3. SFP+ 10GBASE-ER | c. 10 Gbit/s fra due edifici a 3 km |

<a id="V-L10-03"></a>
### V-L10-03 · trova l'errore

Un tecnico collega due switch con una fibra monomodale: da un lato mette un modulo 10GBASE-LR, dall'altro un 10GBASE-SR che aveva in magazzino. Il collegamento non si attiva. Dov'è l'errore?

<a id="V-L10-04"></a>
### V-L10-04 · vero o falso, con motivazione

«Fra due edifici è meglio la fibra anche quando la distanza è inferiore a 100 m.»

<a id="V-L10-05"></a>
### V-L10-05 · scelta singola

Quale connettore trovi più spesso sui moduli SFP degli switch?

- **A.** RJ-45
- **B.** LC
- **C.** ST
- **D.** MPO

<a id="V-L10-06"></a>
### V-L10-06 · scenario

Un data center deve collegare due armadi affiancati, a 3 metri, a 10 Gbit/s, spendendo il meno possibile. Che cosa proponi?

<a id="V-L10-07"></a>
### V-L10-07 · risposta aperta

Spiega perché il nucleo **stretto** della monomodale permette distanze maggiori del nucleo largo della multimodale.

<a id="V-L10-08"></a>
### V-L10-08 · ripasso L09 · scelta singola

Senza Auto-MDIX, che cavo in rame serve fra due switch?

- **A.** Dritto
- **B.** Incrociato
- **C.** Schermato
- **D.** Qualsiasi Cat6a

<a id="V-L10-09"></a>
### V-L10-09 · ripasso L08 · scelta singola

In una rete spine-leaf, ogni leaf ha un solo collegamento verso ciascuno spine, 4 collegamenti QSFP28 in tutto. Quanti spine ci sono?

- **A.** 1
- **B.** 2
- **C.** 4
- **D.** 8

<a id="V-L10-10"></a>
### V-L10-10 · ripasso L06 · calcolo

Fra i due capannoni, a 10 Gbit/s, quanto tempo serve idealmente per trasferire un file di progetto da 5 GB?

---

<a id="L10_S"></a>
## 10.10 Soluzioni ragionate

<a id="S-V-L10-01"></a>
### Soluzione V-L10-01

**Risposta corretta: D.**

- **A.** La fibra non risente delle interferenze elettromagnetiche.
- **B.** La diafonia è un problema dei fili di rame vicini.
- **C.** Il colore serve solo a riconoscere il tipo.
- **D.** Corretta.

<a id="S-V-L10-02"></a>
### Soluzione V-L10-02

**1–b, 2–c, 3–a.** SX: multimodale, centinaia di metri. LR: monomodale, fino a 10 km (3 km vanno bene). ER: monomodale, fino a 40 km (25 km vanno bene).

<a id="S-V-L10-03"></a>
### Soluzione V-L10-03

I due capi **non combaciano**: LR (monomodale, 1.310 nm) da un lato, SR (multimodale, 850 nm) dall'altro. Usano luce di colore diverso e sono progettati per fibre diverse. Servono due moduli uguali: con la monomodale, due **10GBASE-LR**.

<a id="S-V-L10-04"></a>
### Soluzione V-L10-04

**Vero**, nella maggior parte dei casi. La distanza non è l'unico criterio: fra due edifici la fibra offre **isolamento elettrico** (niente sovratensioni né problemi di messa a terra fra impianti diversi) e **immunità ai disturbi** di un percorso esterno. Una buona risposta cita almeno l'isolamento elettrico.

<a id="S-V-L10-05"></a>
### Soluzione V-L10-05

**Risposta corretta: B.**

- **A.** L'RJ-45 è del rame (esistono moduli SFP in rame, ma non sono la norma).
- **B.** Corretta: LC, spesso in coppia.
- **C.** L'ST è un connettore vecchio, non usato sugli SFP.
- **D.** L'MPO si usa sui moduli QSFP ad alta velocità, non sugli SFP.

<a id="S-V-L10-06"></a>
### Soluzione V-L10-06

Un cavo **DAC** (*Direct Attach Copper*) SFP+: rame con i moduli già alle estremità, il più economico per pochi metri. In alternativa, due moduli SR con una bretella multimodale corta, che costa di più. A 3 metri anche il rame Cat6a con 10GBASE-T sarebbe possibile, se gli switch hanno porte RJ-45 a 10 Gbit/s.

<a id="S-V-L10-07"></a>
### Soluzione V-L10-07

Nel nucleo largo la luce segue **molte strade** di lunghezza diversa: i raggi di uno stesso impulso arrivano in tempi diversi e l'impulso si allarga, fino a confondersi con il successivo (dispersione modale). Nel nucleo stretto la strada è praticamente **una sola**: gli impulsi restano netti per chilometri.

<a id="S-V-L10-08"></a>
### Soluzione V-L10-08

**Risposta corretta: B.**

- **A.** Il dritto va fra famiglie diverse.
- **B.** Corretta: due switch sono entrambi MDI-X.
- **C.** La schermatura riguarda i disturbi, non la disposizione dei fili.
- **D.** La categoria non risolve il problema di trasmissione e ricezione.

Rileggi [9.5 in L09](L09_rame.md#L09_5).

<a id="S-V-L10-09"></a>
### Soluzione V-L10-09

**Risposta corretta: C.**

- **A.** Con un solo spine servirebbe un solo collegamento per leaf.
- **B.** Con 2 spine bastano 2 collegamenti per leaf.
- **C.** Corretta: ogni leaf è collegato a **ogni** spine, quindi 4 collegamenti verso gli spine indicano 4 spine.
- **D.** Con 8 spine servirebbero 8 collegamenti per leaf.

Rileggi [8.5 in L08](L08_dispositivi_e_topologie.md#L08_5).

<a id="S-V-L10-10"></a>
### Soluzione V-L10-10

**4 secondi.** 5 GB × 8 = 40 Gbit; 40 : 10 = 4 s. Rileggi [6.6 in L06](L06_velocita_e_misure.md#L06_6).

---

<a id="L10_K"></a>
## 10.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L10-01 | Come resta la luce nella fibra? | Riflessione totale interna sul confine fra nucleo e mantello |
| K-L10-02 | Nucleo della multimodale e della monomodale? | 50 (o 62,5) µm; circa 9 µm |
| K-L10-03 | Quale va più lontano, e perché? | La monomodale: una sola strada, niente dispersione modale |
| K-L10-04 | Colori tipici delle guaine? | Monomodale gialla; multimodale acqua (OM3/OM4) o arancione (OM1/OM2) |
| K-L10-05 | Che cosa indicano SR/SX, LR/LX, ER? | Multimodale corta; monomodale lunga; monomodale estesa |
| K-L10-06 | SFP, SFP+, SFP28, QSFP+, QSFP28? | 1, 10, 25, 40, 100 Gbit/s |
| K-L10-07 | La regola d'oro dei moduli? | I due capi devono combaciare: stesso standard, stessa fibra, stessa velocità |
| K-L10-08 | Connettore più comune sui moduli SFP? | LC |
| K-L10-09 | Perché la fibra fra due edifici anche sotto i 100 m? | Isolamento elettrico e immunità ai disturbi |

---

<a id="L10_F"></a>
## Fonti della lezione

- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*: clausole 38 (1000BASE-SX/LX) e 52 (10GBASE-SR/LR/ER), distanze nominali.
- IEEE Std 802.3ah-2004, clausola 59: 1000BASE-LX10, fino a 10 km su monomodale. <https://www.ieee802.org/21/doctree/2006_Meeting_Docs/2006-11_meeting_docs/802.3ah-2004.pdf>.
- ISO/IEC 11801-1:2017, *Information technology — Generic cabling for customer premises — Part 1: General requirements*, con l'Amendment 1 del 2025: classi di fibra OM e OS.
- SFF Committee / SNIA, SFF-8472, *Management Interface for SFP+*, rev. 12.5a, 2026; Cisco, *Cisco SFP Modules for Gigabit Ethernet Applications Data Sheet* e *Cisco 10GBASE SFP+ Modules Data Sheet*, aggiornati a ottobre 2026.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.1.

Le distanze sono quelle nominali degli standard: in un impianto reale dipendono dalla qualità delle fibre, dei connettori e delle giunte. La Falegnameria Conti è inventata.

---

[← Lezione 9 · Il rame: segnali, cavi e connettori](L09_rame.md) · [Indice](../README.md#indice) · [Lezione 11 · Ethernet: il frame e il MAC →](L11_ethernet_frame_mac.md)
