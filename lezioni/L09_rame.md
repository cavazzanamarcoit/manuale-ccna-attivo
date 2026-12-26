<a id="l09"></a>
# Lezione 9 · Il rame: segnali, cavi e connettori

*Parte II · Come viaggiano i messaggi*

| | |
| --- | --- |
| **Durata** | Circa un'ora e mezza. La pausa naturale è dopo il paragrafo 9.4. |
| **Ti serve** | Quaderno e matite colorate (arancione, verde, blu, marrone), se le hai. Se in casa c'è un cavo di rete, tienilo a portata di mano. Per l'attività 9.7, il terminale. |
| **Prima di questa lezione** | [L06 Velocità e misure](L06_velocita_e_misure.md) (le velocità di Ethernet) e [L08 Dispositivi e topologie](L08_dispositivi_e_topologie.md) (switch, router e il loro ruolo). |
| **Esame CCNA v2.0** | Obiettivo 1.1 (interfacce e cavi): tipi di cavo in rame, categorie, distanze, connettori, cavi dritti e incrociati. |

**Alla fine di questa lezione saprai:**

1. spiegare perché i cavi di rete hanno i fili **intrecciati a coppie**;
2. distinguere le **categorie** dei cavi (Cat5e, Cat6, Cat6a) e il limite dei **100 metri**;
3. leggere la sequenza dei colori **T568A** e **T568B** in un connettore **RJ-45**;
4. scegliere fra cavo **dritto** e **incrociato**, e sapere che cosa fa l'**Auto-MDIX**;
5. leggere la velocità reale del collegamento del tuo PC e collegarla allo stato del cavo.

---

<a id="l09_1"></a>
## 9.1 Il problema di oggi: il cavo che funziona a metà

Ricordi il gestionale lento, il secondo problema di Marta? Oggi troviamo almeno una parte della risposta.

Guardando lo stato della scheda di rete dei tre PC (vedremo fra poco come si fa), salta fuori una stranezza: il PC di Marta e il PC 2 sono collegati a **1 Gbit/s**, il PC del gestionale a **100 Mbit/s**. Stesso modello di PC, stesso tipo di scheda. Seguendo il cavo del PC del gestionale, si scopre che passa sotto la scrivania, proprio dove si appoggiano le ruote della sedia. In un punto la guaina è schiacciata.

Il cavo funziona: il gestionale si apre, la rete c'è. Ma funziona «a metà». Perché?

<a id="l09_p"></a>
### Prova a indovinare

<a id="p-l09-01"></a>
**Prova a indovinare · P-L09-01** · *previsione*

Perché un cavo schiacciato fa lavorare il collegamento proprio a 100 Mbit/s, e non a una velocità qualsiasi o a zero?

- **A.** Perché il cavo schiacciato si «consuma» e trasporta meno bit.
- **B.** Perché i 100 Mbit/s usano solo due delle quattro coppie di fili.
- **C.** Perché il provider limita la velocità dei PC con il cavo vecchio.
- **D.** Perché Windows sbaglia a misurare.

<a id="p-l09-02"></a>
**Prova a indovinare · P-L09-02** · *previsione*

Qual è la lunghezza massima di un collegamento Ethernet su cavo di rame a coppie intrecciate?

- **A.** 10 metri
- **B.** 100 metri
- **C.** 1 chilometro
- **D.** Non c'è limite, se il cavo è di buona qualità.

Le risposte arriveranno nei paragrafi 9.3 e 9.6.

<a id="l09_r"></a>
### Cosa ti serve già sapere

<a id="r-l09-01"></a>
**Controllo lampo · R-L09-01**

A quale livello OSI appartengono cavi, connettori e segnali?

<details>
<summary>Riscontro</summary>

Al **livello 1**, il fisico. Tutta questa lezione e la prossima vivono lì. Rileggi [7.5 in L07](L07_protocolli_e_livelli.md#l07_5).

</details>

<a id="r-l09-02"></a>
**Controllo lampo · R-L09-02**

Come si chiamano le generazioni di Ethernet da 100 Mbit/s e da 1 Gbit/s?

<details>
<summary>Riscontro</summary>

**Fast Ethernet** (100 Mbit/s) e **Gigabit Ethernet** (1 Gbit/s = 1.000 Mbit/s). Rileggi [6.4 in L06](L06_velocita_e_misure.md#l06_4).

</details>

---

<a id="l09_2"></a>
## 9.2 Bit sul rame, e i nemici del segnale

Su un cavo di rame i bit viaggiano come **variazioni di tensione**: livelli e cambi di livello che la scheda all'altro capo interpreta come 0 e 1. (Le codifiche reali sono più raffinate di «alto = 1, basso = 0», ma l'idea è questa.)

Il segnale ha due nemici.

- **Le interferenze esterne** (in sigla EMI, *interferenze elettromagnetiche*): motori elettrici, lampade fluorescenti, cavi della corrente che corrono accanto. In un'officina con i ponti sollevatori e i compressori, ce ne sono parecchie.
- **La diafonia** (in inglese *crosstalk*): i fili di uno stesso cavo «si disturbano» a vicenda, perché il segnale su un filo induce un piccolo segnale nei fili vicini.

La soluzione, inventata più di cent'anni fa per i telefoni, è semplice e geniale: **intrecciare i fili a coppie**. Ogni coppia trasporta il segnale in modo **differenziale**: un filo porta il segnale, l'altro la sua immagine rovesciata. Un disturbo esterno colpisce i due fili quasi allo stesso modo; il ricevitore guarda solo la **differenza** fra i due, e il disturbo si annulla. L'intreccio fa sì che i due fili siano davvero esposti allo stesso modo, alternando continuamente le loro posizioni. E coppie diverse hanno passi di intreccio diversi, per ridurre la diafonia fra loro.

<a id="f-l09-01"></a>
**Figura 9.1**

![Una coppia di fili intrecciati porta un segnale e il suo opposto. Un disturbo esterno si somma allo stesso modo su entrambi i fili; il ricevitore calcola la differenza e il disturbo scompare. Con fili non intrecciati il disturbo è diverso sui due fili e non si annulla.](../figure/L09/F-L09-01.svg)

In una coppia intrecciata i due fili portano il segnale e la sua immagine rovesciata: un disturbo che li colpisce entrambi si annulla quando il ricevitore ne fa la differenza.

<a id="q-l09-01"></a>
**Ferma e prova · Q-L09-01** · *scelta singola*

Perché i fili di un cavo di rete sono intrecciati a coppie?

- **A.** Per rendere il cavo più robusto alla trazione.
- **B.** Per ridurre interferenze e diafonia.
- **C.** Per distinguere i fili a colpo d'occhio.
- **D.** Per far viaggiare i bit più veloci.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** La robustezza dipende dalla guaina, non dall'intreccio.
- **B.** Giusto: segnale differenziale più intreccio fanno annullare gran parte dei disturbi.
- **C.** A distinguerli servono i colori.
- **D.** La velocità di propagazione non cambia; cambia la qualità del segnale, che permette velocità di trasmissione più alte.

</details>

---

<a id="l09_3"></a>
## 9.3 Il cavo UTP e le sue categorie

Il cavo di rete più comune si chiama **UTP** (*Unshielded Twisted Pair*, coppie intrecciate non schermate). Dentro la guaina ci sono **8 fili** in **4 coppie**, ciascuna con un colore: **arancione**, **verde**, **blu** e **marrone**. In ogni coppia un filo è del colore pieno, l'altro bianco con una striscia di quel colore.

Esistono anche cavi **schermati**, con un foglio o una calza metallica intorno alle coppie o a tutto il cavo (le sigle sono F/UTP, S/FTP e simili). Costano di più e vanno collegati a terra correttamente, ma resistono meglio ai disturbi: in un'officina piena di motori possono valere la spesa.

I cavi sono classificati in **categorie** (*Cat*), secondo le frequenze che sopportano e quindi le velocità a cui possono lavorare.

<a id="t-l09-01"></a>
**Tabella 9.1 · T-L09-01** · le categorie più comuni

| Categoria | Velocità tipica | Distanza massima a quella velocità | Dove la trovi |
| --- | --- | --- | --- |
| **Cat5e** | 1 Gbit/s | 100 m | impianti degli anni 2000, ancora diffusissimi |
| **Cat6** | 1 Gbit/s; 10 Gbit/s su distanze brevi | 100 m a 1 Gbit/s; circa 55 m a 10 Gbit/s | impianti recenti |
| **Cat6a** | 10 Gbit/s | 100 m | impianti nuovi, collegamenti verso gli access point moderni |
| **Cat8** | 25 e 40 Gbit/s | 30 m | data center, fra server e switch dello stesso armadio |

Ecco la risposta a **P-L09-02**: è la **B**, **100 metri**. È il limite per tutte le velocità Ethernet comuni su rame a coppie intrecciate. Di questi 100 metri, di solito 90 sono di cavo fisso nei muri e 10 di cavetti di collegamento (*patch*) alle due estremità. Oltre, il segnale arriva troppo debole e distorto. Un cavo di qualità migliore non sposta il limite (**D**): lo standard è scritto così. 10 metri (**A**) sarebbero troppo pochi per qualunque ufficio; 1 chilometro (**C**) si fa con la fibra, che vedrai in L10.

> **Errore tipico · «Il cavo è nuovo, quindi va bene».** Un cavo Cat6 nuovissimo, ma con i connettori montati male, piegato a 90 gradi o schiacciato, può lavorare peggio di un vecchio Cat5e posato bene. La categoria dice che cosa il cavo **può** fare se tutto l'impianto è fatto a regola d'arte.

---

<a id="l09_4"></a>
## 9.4 Il connettore RJ-45 e i colori

Il connettore dei cavi di rete si chiama comunemente **RJ-45** (il nome tecnico è 8P8C: 8 posizioni, 8 contatti). Appoggia il connettore sul tavolo con la linguetta di plastica verso il basso, i contatti dorati verso l'alto e il cavo che viene verso di te: i piedini si numerano da **1** a **8**, da sinistra a destra.

In quale ordine vanno i colori? Esistono due sequenze standard, entrambe valide: **T568A** e **T568B**.

<a id="t-l09-02"></a>
**Tabella 9.2 · T-L09-02** · le due sequenze dei colori

| Piedino | T568A | T568B |
| --- | --- | --- |
| 1 | bianco-verde | **bianco-arancione** |
| 2 | verde | **arancione** |
| 3 | bianco-arancione | **bianco-verde** |
| 4 | blu | blu |
| 5 | bianco-blu | bianco-blu |
| 6 | arancione | **verde** |
| 7 | bianco-marrone | bianco-marrone |
| 8 | marrone | marrone |

Il trucco per ricordarle: **le due sequenze sono identiche, tranne che arancione e verde si scambiano di posto**. Blu e marrone stanno sempre in 4-5 e 7-8. E in ogni coppia il filo bianco-striato viene **prima** del colore pieno, tranne per il blu, dove il blu pieno sta al 4 e il bianco-blu al 5.

Quale usare? In un impianto, **la stessa** a tutte e due le estremità di ogni cavo, e possibilmente la stessa in tutto l'edificio. Entrambe sono diffuse: quello che conta è la coerenza.

<a id="f-l09-02"></a>
**Figura 9.2**

![Due connettori RJ-45 con i piedini numerati da 1 a 8. Nella sequenza T568A: bianco-verde, verde, bianco-arancione, blu, bianco-blu, arancione, bianco-marrone, marrone. Nella T568B arancione e verde sono scambiati: bianco-arancione, arancione, bianco-verde, blu, bianco-blu, verde, bianco-marrone, marrone.](../figure/L09/F-L09-02.svg)

Il connettore RJ-45 visto dai contatti, con i piedini da 1 a 8: a sinistra T568A, a destra T568B. Cambiano solo le coppie arancione e verde.

<a id="cg-l09-01"></a>
**Caso guidato · CG-L09-01** · ricostruire la T568B

Senza guardare la tabella, completa la sequenza T568B. Ti aiutano tre regole: blu e marrone non cambiano mai posto; nella T568B la coppia arancione sta in 1-2; il bianco-striato viene prima del colore pieno, tranne per il blu.

| Piedino | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Colore | **____** | **____** | **____** | blu | **____** | **____** | **____** | marrone |

<details>
<summary>Riscontro</summary>

| Piedino | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Colore | **bianco-arancione** | **arancione** | **bianco-verde** | blu | **bianco-blu** | **verde** | **bianco-marrone** | marrone |

La coppia verde è «spezzata»: il bianco-verde al 3, il verde al 6, con la coppia blu in mezzo. È la cosa che sorprende tutti la prima volta, ed è il motivo per cui conviene impararla bene.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a scrivere a memoria la T568A, ricordando che differisce dalla B solo per lo scambio arancione–verde.

---

<a id="l09_5"></a>
## 9.5 Dritto o incrociato?

Con Fast Ethernet (100 Mbit/s) servono solo **due coppie**: una per trasmettere e una per ricevere. Sono quelle sui piedini **1-2** e **3-6**. E qui nasce un problema: se un apparato **trasmette** su 1-2, quello dall'altra parte deve **ricevere** su 1-2.

Lo standard ha risolto la questione dividendo gli apparati in due famiglie:

| Famiglia | Trasmette su | Riceve su | Apparati |
| --- | --- | --- | --- |
| **MDI** | 1-2 | 3-6 | PC, server, router, access point, stampanti |
| **MDI-X** (con la X di *crossover*, incrociato) | 3-6 | 1-2 | switch (e i vecchi hub) |

Da qui la regola:

- fra apparati di **famiglie diverse** (PC ↔ switch, router ↔ switch) basta un cavo **dritto** (*straight-through*): stessa sequenza, per esempio T568B, ai due capi;
- fra apparati della **stessa famiglia** (switch ↔ switch, PC ↔ PC, router ↔ router, PC ↔ router) serve un cavo **incrociato** (*crossover*): T568A da un capo e T568B dall'altro, così le coppie 1-2 e 3-6 si scambiano.

<a id="f-l09-03"></a>
**Figura 9.3**

![Un PC e uno switch con un cavo dritto: ciò che il PC trasmette sui piedini 1 e 2 arriva ai piedini dove lo switch riceve. Due switch con un cavo incrociato: le coppie 1-2 e 3-6 si scambiano, così la trasmissione di uno arriva alla ricezione dell'altro.](../figure/L09/F-L09-03.svg)

Nel cavo dritto ogni piedino va allo stesso piedino; nel cavo incrociato le coppie 1-2 e 3-6 si scambiano, così ciò che uno trasmette arriva dove l'altro riceve.

**La buona notizia: Auto-MDIX.** Quasi tutti gli apparati moderni hanno una funzione chiamata **Auto-MDIX**: la porta si accorge di come è fatto il cavo e scambia da sola trasmissione e ricezione se serve. Con Auto-MDIX va bene qualsiasi cavo, dritto o incrociato. E Gigabit Ethernet, che usa tutte e quattro le coppie in entrambe le direzioni, gestisce le coppie in modo automatico.

Allora perché studiare la regola? Perché la incontri ancora su apparati vecchi, in Packet Tracer (dove sei tu a scegliere fra cavo dritto e incrociato) e all'**esame**, che la dà per conosciuta.

> **All'esame.** Una domanda tipica mostra due apparati e chiede quale cavo serve «senza Auto-MDIX». Ragiona sulle famiglie: **stessa famiglia → incrociato; famiglie diverse → dritto**. Ricorda il caso che inganna: PC ↔ router è **stessa famiglia** (entrambi MDI), quindi incrociato.

<a id="q-l09-02"></a>
**Ferma e prova · Q-L09-02** · *scelta multipla (più risposte giuste)*

Senza Auto-MDIX, quali collegamenti richiedono un cavo **incrociato**? Seleziona tutte le risposte corrette.

- **A.** Switch ↔ switch
- **B.** PC ↔ switch
- **C.** PC ↔ router
- **D.** Router ↔ switch
- **E.** PC ↔ PC

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta: due MDI-X.
- **B.** MDI ↔ MDI-X: cavo dritto.
- **C.** Corretta: PC e router sono entrambi MDI. È il caso che inganna di più.
- **D.** MDI ↔ MDI-X: cavo dritto.
- **E.** Corretta: due MDI.

</details>

---

<a id="l09_6"></a>
## 9.6 I nomi dello standard, e la risposta al cavo schiacciato

Gli standard Ethernet su rame hanno nomi che sembrano sigle d'aereo ma si leggono facilmente: **velocità + BASE + tipo di mezzo**. «BASE» vuol dire che il cavo trasporta un solo segnale (*baseband*); la «T» finale indica le coppie intrecciate (*twisted pair*).

| Nome | Velocità | Coppie usate | Categoria minima |
| --- | --- | --- | --- |
| **10BASE-T** | 10 Mbit/s | 2 | Cat3 (storica) |
| **100BASE-TX** | 100 Mbit/s | 2 | Cat5 |
| **1000BASE-T** | 1 Gbit/s | **4** | Cat5e (consigliata; è ammessa anche la vecchia Cat5, se in buono stato) |
| **10GBASE-T** | 10 Gbit/s | 4 | Cat6 (fino a circa 55 m), Cat6a (100 m) |

Ecco la risposta a **P-L09-01**: è la **B**. Gigabit Ethernet ha bisogno di **tutte e quattro** le coppie; Fast Ethernet se la cava con **due**. Diverse schede di rete, se una coppia è danneggiata e il collegamento a 1 Gbit/s non riesce, invece di arrendersi **ripiegano** su 100 Mbit/s, che può fare a meno di due coppie. Il cavo schiacciato sotto la sedia ha probabilmente rovinato una delle coppie che servono solo al Gigabit. Non è usura che «consuma» bit (**A**), il provider non c'entra (**C**): il cavo è dentro l'ufficio. E Windows non sbaglia (**D**): sta mostrando esattamente la velocità concordata dalle due schede.

Ha senso per il gestionale lento? In parte: con 100 Mbit/s invece di 1.000, chi apre schede pesanti dal PC del gestionale aspetta di più. Non è detto che sia l'unica causa, ma è un difetto vero e si ripara cambiando un cavo da pochi euro.

> **Nel mondo reale · Corrente sul cavo di rete.** Gli stessi cavi possono portare anche l'**alimentazione** elettrica a telefoni, telecamere e access point: si chiama **PoE** (*Power over Ethernet*). Le telecamere che Marta vuole nel parcheggio potrebbero funzionare con un solo cavo per ciascuna, senza prese di corrente. Lo vedrai in L29.

---

<a id="l09_7"></a>
## 9.7 Controlla la velocità del tuo collegamento

<a id="a-l09-01"></a>
**Attività · A-L09-01** · a che velocità lavora la tua scheda?

Se il tuo PC è collegato con il cavo, controlla a che velocità lavora il collegamento. Sono comandi che **osservano** soltanto.

| Sistema | Come | Dove guardare |
| --- | --- | --- |
| Windows | In PowerShell: `Get-NetAdapter` | colonna **LinkSpeed** della scheda Ethernet (per esempio «1 Gbps») |
| macOS | `ifconfig en0` (o la porta Ethernet, spesso `en0` sui desktop, altro numero sui portatili con adattatore) | riga **media**, per esempio `1000baseT <full-duplex>` |
| Linux | `cat /sys/class/net/NOME/speed`, dove NOME è la tua scheda letta con `ip link` (per esempio `enp3s0`) | il numero in Mbit/s, per esempio `1000` |

Annota la velocità sul quaderno. Se sei sul Wi-Fi, prova se puoi con un cavo; altrimenti annota quella del Wi-Fi che trovi nelle impostazioni di rete, sapendo che segue regole diverse (Parte VII).

<details>
<summary>Che cosa aspettarsi</summary>

Su un PC recente con un cavo in buono stato collegato a un modem-router o a uno switch Gigabit, ti aspetti **1 Gbit/s** (1000). Se leggi 100 e sia il PC sia l'apparato dall'altra parte sono Gigabit, sospetta il cavo: una coppia danneggiata, un connettore montato male, o un vecchio cavo con solo due coppie collegate. Prova a sostituirlo e ricontrolla.

Su Linux, se la scheda è scollegata, il file può dare `-1` o un errore: è normale.

</details>

<a id="es-l09-01"></a>
**Esempio svolto · ES-L09-01** · scegliere il cavo giusto

Ragioniamo su quattro situazioni dell'officina, chiedendoci ogni volta: **velocità**, **distanza**, **ambiente**, **apparati alle due estremità**.

| Situazione | Ragionamento | Scelta |
| --- | --- | --- |
| Nuovo PC in ufficio, a 15 m dalla scatoletta, 1 Gbit/s | Distanza breve, velocità Gigabit, ambiente tranquillo | UTP **Cat6** (va bene anche Cat5e), cavo **dritto** |
| Access point moderno in magazzino, a 70 m, 10 Gbit/s in futuro | 10 Gbit/s fino a 100 m richiedono Cat6a | **Cat6a**, dritto |
| Cavo che corre accanto ai compressori | Molti disturbi elettrici | cavo **schermato** (es. F/UTP), collegato a terra correttamente |
| Due vecchi switch senza Auto-MDIX | Stessa famiglia (MDI-X ↔ MDI-X) | cavo **incrociato** |

**Il ragionamento in breve:** velocità e distanza scelgono la categoria; l'ambiente sceglie la schermatura; gli apparati alle estremità scelgono dritto o incrociato (se manca l'Auto-MDIX).

<a id="ct-l09-01"></a>
**Caso tuo · CT-L09-01** · il magazzino lontano

Marta vuole un PC nel fondo del magazzino. La scatoletta del provider, con le sue porte di switch, è a **120 m** di percorso di cavo, attraverso il cortile. Il collegamento deve andare a 1 Gbit/s. Che cosa proponi? Indica almeno due soluzioni e il loro limite.

<details>
<summary>Soluzione</summary>

Un cavo in rame unico **non va bene**: 120 m superano il limite di 100 m, e nessuna categoria va oltre.

Soluzioni possibili:

1. **Uno switch intermedio** a metà strada (per esempio all'ingresso del magazzino), con due tratte di cavo sotto i 100 m. Limite: serve un punto con corrente e protetto, lo switch è un apparato in più che può guastarsi, e il rame che attraversa il cortile può portare sovratensioni da un edificio all'altro (lo vedrai in L10).
2. **La fibra ottica** fra ufficio e magazzino, con uno switch nel magazzino. La fibra copre centinaia di metri o chilometri e non teme i disturbi elettrici. Limite: servono apparati con le porte giuste e un po' più di competenza. È il tema della prossima lezione.
3. **Un collegamento senza fili** dedicato fra i due edifici. Limite: dipende dalla visibilità, dal meteo e dalle interferenze.

Una buona risposta riconosce il limite dei 100 m e propone almeno una soluzione che lo rispetta.

</details>

---

<a id="l09_8"></a>
## 9.8 Spiegalo con parole tue

<a id="e-l09-01"></a>
**Spiegalo con parole tue · E-L09-01** · *risposta aperta*

Spiega a Marta, in 4–6 righe, perché il cavo schiacciato del PC del gestionale «funziona a metà» e che cosa farai. Usa le parole coppie, Gigabit e 100 Mbit/s.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che il cavo ha **4 coppie**, tutte necessarie al **Gigabit**, mentre ai **100 Mbit/s** ne bastano **2**;
- dice che, con una coppia danneggiata, le schede possono ripiegare sulla velocità più bassa;
- propone di **sostituire il cavo** e di farlo passare dove non viene schiacciato, poi di ricontrollare la velocità.

**Esempio:** «Dentro il cavo ci sono quattro coppie di fili. Per andare a un gigabit servono tutte e quattro; per andare a 100 ne bastano due. La sedia ha schiacciato il cavo e rovinato una delle coppie, così il PC e la scatoletta si sono accordati per andare a 100, dieci volte più piano. Cambio il cavo, lo faccio passare lungo il muro e poi controlliamo che torni a un gigabit.»

</details>

---

<a id="l09_r2"></a>
## Riepilogo

- Sul rame i bit sono **variazioni di tensione**. Nemici: **interferenze esterne** (EMI) e **diafonia**.
- Le **coppie intrecciate** con segnale **differenziale** annullano gran parte dei disturbi.
- Cavo **UTP**: 8 fili in **4 coppie** (arancione, verde, blu, marrone). I cavi **schermati** servono negli ambienti disturbati.
- Categorie: **Cat5e** 1 Gbit/s; **Cat6** 1 Gbit/s (10 Gbit/s fino a circa 55 m); **Cat6a** 10 Gbit/s a 100 m.
- Limite del rame a coppie intrecciate: **100 metri**.
- **T568B:** bianco-arancione, arancione, bianco-verde, blu, bianco-blu, verde, bianco-marrone, marrone. **T568A:** uguale con arancione e verde scambiati.
- **MDI** (PC, router, server, AP) trasmette su 1-2; **MDI-X** (switch) su 3-6. Stessa famiglia → **incrociato**; famiglie diverse → **dritto**. **Auto-MDIX** rende il problema quasi sempre irrilevante.
- **100BASE-TX** usa 2 coppie; **1000BASE-T** tutte e 4: con una coppia rotta il collegamento può ripiegare a 100 Mbit/s.

---

<a id="l09_v"></a>
## 9.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L06, L07 e L08. Annota la sicurezza, poi controlla nel paragrafo 9.10.

<a id="v-l09-01"></a>
### V-L09-01 · scelta singola

Quale categoria scegli per un collegamento a 10 Gbit/s lungo 90 m?

- **A.** Cat5e
- **B.** Cat6
- **C.** Cat6a
- **D.** Qualunque, se il cavo è schermato

<a id="v-l09-02"></a>
### V-L09-02 · riordino

Metti in ordine, dal piedino 1 all'8, i colori della sequenza **T568A**.

- **A.** arancione
- **B.** blu
- **C.** bianco-verde
- **D.** bianco-arancione
- **E.** verde
- **F.** bianco-blu

*(bianco-marrone e marrone sono già ai piedini 7 e 8.)*

<a id="v-l09-03"></a>
### V-L09-03 · scenario

Colleghi un vecchio router, con la porta già accesa, direttamente alla porta Ethernet di un vecchio PC con un cavo dritto. Nessuno dei due ha Auto-MDIX e il collegamento non si attiva. Il cavo è in buono stato. Che cosa cambi, e perché?

<a id="v-l09-04"></a>
### V-L09-04 · vero o falso, con motivazione

«Un cavo Cat6a di ottima qualità può portare un collegamento a 1 Gbit/s fino a 150 metri.»

<a id="v-l09-05"></a>
### V-L09-05 · trova l'errore

Un collega monta un cavo per collegare un PC a uno switch: da un capo usa T568A, dall'altro T568B, «perché sono tutte e due standard». Senza Auto-MDIX, che cosa succede, e qual era l'errore?

<a id="v-l09-06"></a>
### V-L09-06 · scelta singola

Quante coppie di fili usa 1000BASE-T?

- **A.** 1
- **B.** 2
- **C.** 4
- **D.** 8

<a id="v-l09-07"></a>
### V-L09-07 · risposta aperta

Spiega con parole tue perché un disturbo esterno che colpisce una coppia intrecciata non arriva al ricevitore.

<a id="v-l09-08"></a>
### V-L09-08 · ripasso L08 · scelta singola

In un campus a tre livelli, a quale livello è più probabile trovare un collegamento a 10 Gbit/s su fibra o su Cat6a, invece che a 1 Gbit/s?

- **A.** Fra gli switch di accesso e le stampanti dell'ufficio.
- **B.** Fra gli switch di accesso e la distribuzione.
- **C.** Fra un PC e la sua presa a muro.
- **D.** Fra il telefono IP e il PC.

<a id="v-l09-09"></a>
### V-L09-09 · ripasso L07 · scelta singola

Un connettore montato male è un problema di quale livello OSI?

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 7

<a id="v-l09-10"></a>
### V-L09-10 · ripasso L06 · calcolo

Il PC del gestionale lavorava a 100 Mbit/s invece che a 1 Gbit/s. Quanto tempo serviva per copiare da lì un archivio da 500 MB, idealmente, nei due casi?

---

<a id="l09_s"></a>
## 9.10 Soluzioni ragionate

<a id="s-v-l09-01"></a>
### Soluzione V-L09-01

**Risposta corretta: C.**

- **A.** Cat5e si usa di solito a 1 Gbit/s (con apparati particolari può salire a 2,5 o 5 Gbit/s), ma non è prevista per i 10 Gbit/s.
- **B.** Cat6 porta i 10 Gbit/s solo fino a circa 55 m.
- **C.** Corretta: Cat6a porta 10 Gbit/s fino a 100 m.
- **D.** La schermatura protegge dai disturbi, ma non cambia la categoria.

<a id="s-v-l09-02"></a>
### Soluzione V-L09-02

**Ordine corretto: C, E, D, B, F, A**: bianco-verde, verde, bianco-arancione, blu, bianco-blu, arancione (poi bianco-marrone, marrone). È la T568B con arancione e verde scambiati.

<a id="s-v-l09-03"></a>
### Soluzione V-L09-03

Serve un cavo **incrociato** (in Packet Tracer, *Copper Cross-Over*). Router e PC sono entrambi **MDI**: trasmettono sugli stessi piedini, e con un cavo dritto la trasmissione di uno arriva sulla trasmissione dell'altro. Anche in Packet Tracer segui questa regola quando scegli il cavo a mano: con un cavo sbagliato gli indicatori possono restare rossi, anche se la reazione può dipendere dalla versione. Con il cavo automatico di L02 non devi scegliere tu: Packet Tracer mette quello giusto.

Attenzione, però: le porte di un router Cisco nascono **spente**. In Packet Tracer, su un router appena aggiunto, gli indicatori restano rossi anche con il cavo giusto, finché non accendi la porta con il comando `no shutdown` (lo imparerai in L35).

<a id="s-v-l09-04"></a>
### Soluzione V-L09-04

**Falso.** Nessuna categoria porta Ethernet su rame a coppie intrecciate oltre i **100 m**, nemmeno a velocità più basse. Una categoria migliore permette velocità più alte, non distanze maggiori. Anzi, alle velocità più alte la distanza può scendere: il Cat8 a 25 e 40 Gbit/s si ferma a 30 m.

<a id="s-v-l09-05"></a>
### Soluzione V-L09-05

Ha montato un cavo **incrociato** (A da un capo, B dall'altro) per collegare apparati di **famiglie diverse** (PC MDI, switch MDI-X), che richiedono un cavo **dritto**. Senza Auto-MDIX il collegamento non funziona: lo switch (MDI-X) ha già «scambiato» trasmissione e ricezione al suo interno; il cavo incrociato le scambia una seconda volta, e così la trasmissione del PC arriva sui piedini dove anche lo switch trasmette. L'errore: le due sequenze sono entrambe standard, ma in un cavo dritto va usata **la stessa** ai due capi.

<a id="s-v-l09-06"></a>
### Soluzione V-L09-06

**Risposta corretta: C.**

- **A.** Nessuno standard Ethernet su UTP usa una sola coppia per i collegamenti comuni.
- **B.** 2 coppie le usano 10BASE-T e 100BASE-TX.
- **C.** Corretta: tutte e 4.
- **D.** 8 sono i **fili**, non le coppie.

<a id="s-v-l09-07"></a>
### Soluzione V-L09-07

I due fili della coppia portano il segnale e la sua **immagine rovesciata**. Il disturbo, grazie all'intreccio, colpisce **entrambi allo stesso modo**. Il ricevitore guarda solo la **differenza** fra i due fili: il segnale (che è opposto sui due) si rafforza, il disturbo (che è uguale) si annulla. Una buona risposta cita la differenza e l'esposizione uguale dei due fili.

<a id="s-v-l09-08"></a>
### Soluzione V-L09-08

**Risposta corretta: B.**

- **A.** Una stampante non ha bisogno di 10 Gbit/s.
- **B.** Corretta: da lì passa il traffico di tutti gli utenti dello switch di accesso.
- **C.** Un singolo PC lavora di solito a 1 Gbit/s.
- **D.** Su questo collegamento passa il traffico di un solo PC: il Gigabit basta e avanza. Il telefono, da parte sua, ha bisogno di pochissima banda.

Rileggi [8.5 in L08](L08_dispositivi_e_topologie.md#l08_5).

<a id="s-v-l09-09"></a>
### Soluzione V-L09-09

**Risposta corretta: A.**

- **A.** Corretta: è un problema fisico, livello 1.
- **B.** Il livello 2 riguarda frame e MAC.
- **C.** Il livello 3 riguarda IP e strade.
- **D.** Il livello 7 riguarda le applicazioni.

Rileggi [7.5 in L07](L07_protocolli_e_livelli.md#l07_5).

<a id="s-v-l09-10"></a>
### Soluzione V-L09-10

500 MB × 8 = 4.000 Mbit.

- A **100 Mbit/s**: 4.000 : 100 = **40 secondi**.
- A **1 Gbit/s**: 4.000 : 1.000 = **4 secondi**.

Dieci volte tanto: ecco perché, per chi lavora sul gestionale, il cavo schiacciato si sentiva. Rileggi [6.6 in L06](L06_velocita_e_misure.md#l06_6).

---

<a id="l09_k"></a>
## 9.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L09-01 | Perché i fili sono intrecciati a coppie? | Segnale differenziale + intreccio annullano interferenze esterne e diafonia |
| K-L09-02 | Lunghezza massima del rame a coppie intrecciate? | 100 m |
| K-L09-03 | Cat5e, Cat6, Cat6a: velocità? | 1 Gbit/s; 1 Gbit/s (10 fino a circa 55 m); 10 Gbit/s a 100 m |
| K-L09-04 | La sequenza T568B? | bianco-arancione, arancione, bianco-verde, blu, bianco-blu, verde, bianco-marrone, marrone |
| K-L09-05 | Differenza fra T568A e T568B? | Coppie arancione e verde scambiate |
| K-L09-06 | Quando serve il cavo incrociato (senza Auto-MDIX)? | Fra apparati della stessa famiglia: switch–switch, PC–PC, router–router, PC–router |
| K-L09-07 | Che cosa fa l'Auto-MDIX? | La porta adatta da sola trasmissione e ricezione al cavo |
| K-L09-08 | Coppie usate da 100BASE-TX e 1000BASE-T? | 2; 4 |

---

<a id="l09_f"></a>
## Fonti della lezione

- IEEE Std 802.3-2022, *IEEE Standard for Ethernet*: clausole 25 (100BASE-TX), 40 (1000BASE-T), 55 (10GBASE-T), Auto-MDIX, lunghezza massima di 100 m.
- ANSI/TIA-568.2-D, *Balanced Twisted-Pair Telecommunications Cabling and Components Standard*, 2018 (sostituita nel 2024 dalla ANSI/TIA-568.2-E): categorie, sequenze T568A e T568B.
- Cisco, *Cisco URWB FM3200 Base*, manuale utente: sequenze T568A e T568B, piedino per piedino. <https://www.cisco.com/c/dam/en/us/td/docs/wireless/ultra-reliable-wireless-backhaul/outdoor-devices/cisco-urwb-fm3200-base-usermanual.pdf>.
- Texas Instruments, *DP83867IR/CR*, scheda tecnica SNLS484, *Speed optimization* (*link downshift*): ripiego da 1 Gbit/s a 100 Mbit/s. <https://www.ti.com/document-viewer/lit/html/SNLS484J/GUID-D620BDEB-08CB-40F0-ACCE-CEEE3FAFA4EB>.
- Cisco Networking Academy, guida in linea di Packet Tracer, *Connections / Links*: i tipi di cavo in rame ed esempi d'uso. La pagina ragiona per livelli OSI e non cita il caso PC–router: per quello vale la regola MDI/MDI-X di 9.5. <https://tutorials.ptnetacad.net/help/default/connectionsLinks.htm>.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.1.

Il comportamento di «ripiego» a 100 Mbit/s con una coppia danneggiata è una funzione di diverse schede di rete, non un obbligo dello standard: un altro apparato potrebbe semplicemente non collegarsi.

---

[← Lezione 8 · Dispositivi e topologie](L08_dispositivi_e_topologie.md) · [Indice](../README.md#indice) · [Lezione 10 · La fibra e i moduli →](L10_fibra_e_moduli.md)
