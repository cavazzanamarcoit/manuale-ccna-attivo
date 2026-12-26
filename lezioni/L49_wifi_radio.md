<a id="l49"></a>
# Lezione 49 · Onde radio e Wi-Fi

*Parte VII · Senza fili*

| | |
| --- | --- |
| **Durata** | Circa due ore e un quarto. La pausa naturale è dopo il paragrafo 49.4. |
| **Ti serve** | Quaderno, calcolatrice, il tuo telefono o portatile con il Wi-Fi. Per l'attività 49.10, Packet Tracer. |
| **Prima di questa lezione** | [L06 Velocità e misure](L06_velocita_e_misure.md) (velocità nominale e reale), [L11 Ethernet: il frame e il MAC](L11_ethernet_frame_mac.md) (indirizzi MAC) e [L12 Come uno switch impara e inoltra](L12_switch.md) (l'hub e le collisioni). |
| **Esame CCNA v2.0** | 1.5.a scelta di bande e canali; 1.5.b caratteristiche della radiofrequenza (RF); 1.5.d cause di interferenza. |

**Alla fine di questa lezione saprai:**

1. spiegare che cosa sono **frequenza** e **lunghezza d'onda**, e che cosa succede a un'onda radio fra l'access point e il client (**attenuazione**, **assorbimento**, **riflessione**);
2. convertire fra **milliwatt** e **dBm** con la regola del 3 e del 10, e leggere **RSSI** e **SNR**;
3. descrivere le bande a **2,4**, **5** e **6 GHz** e scegliere i **canali** che non si sovrappongono;
4. distinguere **SSID**, **BSSID**, **BSS** ed **ESS**, e spiegare come il Wi-Fi decide chi parla (**CSMA/CA**);
5. collegare gli standard **802.11** ai nomi commerciali (**Wi-Fi 4, 5, 6, 6E, 7**);
6. riconoscere le **cause di interferenza** e proporre un piano di canali per un piccolo edificio.

---

<a id="l49_1"></a>
## 49.1 Il problema di oggi: il Wi-Fi che non arriva in magazzino

La rete nuova dell'officina funziona: VLAN, router, DHCP, DNS, tutto al suo posto. Manca un pezzo che tutti vedono, anzi, che tutti **non** vedono: il Wi-Fi.

Il vecchio Wi-Fi della scatoletta è spento dal sabato della migrazione (L37): i telefoni usano la rete mobile, e per i tablet il tecnico ha lasciato un piccolo access point provvisorio in ufficio, a 2,4 GHz. Sta su una porta di **accesso** nella VLAN 20, quindi per ora **tutti** i tablet, anche quelli dei meccanici, finiscono nella rete MAGAZZINO: una soluzione di ripiego, che durerà fino all'arrivo della rete Wi-Fi vera (L50 e L51). È un solo punto, e Giorgio se ne lamenta da mesi: il tablet del magazzino va bene vicino alla porta, si perde in fondo, dietro gli scaffali dei ricambi. E c'è una stranezza che nessuno riesce a spiegare: verso mezzogiorno il tablet perde la connessione **anche vicino alla porta**, per qualche minuto, poi tutto torna normale.

Marta ha deciso: Wi-Fi in tutta l'officina, per i dipendenti e per i clienti in sala d'attesa. Il tecnico ha già sul banco tre access point (AP1, AP2, AP3). Prima di fissarli al soffitto, però, ti propone di fare quello che fa ogni professionista: un **sopralluogo radio** (*site survey*). Si accende un AP di prova in ufficio e si gira con il portatile misurando il segnale, stanza per stanza.

> «Ma non basta comprare un access point più potente e metterlo al centro?», chiede Marta.

Alla fine della lezione saprai risponderle con i numeri.

<a id="l49_p"></a>
### Prova a indovinare

<a id="p-l49-01"></a>
**Prova a indovinare · P-L49-01** · *previsione*

Il tablet di Giorgio, a 2,4 GHz, perde la connessione verso mezzogiorno, anche vicino alla porta del magazzino. Accanto alla porta c'è l'angolo cucina dei dipendenti. Qual è la causa più probabile?

- **A.** A mezzogiorno troppi tablet si collegano insieme.
- **B.** Il forno a microonde dell'angolo cucina.
- **C.** Il server DHCP esaurisce gli indirizzi all'ora di pranzo.
- **D.** L'access point si riavvia ogni giorno a mezzogiorno.

<a id="p-l49-02"></a>
**Prova a indovinare · P-L49-02** · *previsione*

In Europa la banda a 2,4 GHz offre **13 canali**. Quante reti Wi-Fi, nello stesso posto, possono trasmettere su canali che **non si sovrappongono**, secondo la regola che si usa all'esame e nella pratica?

- **A.** 13, una per canale.
- **B.** 1 sola.
- **C.** 3.
- **D.** 6.

Le risposte arriveranno nei paragrafi 49.5 e 49.9.

<a id="l49_r"></a>
### Cosa ti serve già sapere

<a id="r-l49-01"></a>
**Controllo lampo · R-L49-01**

Sulla scatola di un access point c'è scritto «fino a 1200 Mbit/s». Perché sul tuo portatile, in un'altra stanza, misuri molto meno?

<details>
<summary>Riscontro</summary>

Perché quella è la **velocità nominale**, il massimo teorico. Il **throughput** reale è sempre più basso: intestazioni, linea condivisa e, per il Wi-Fi, distanza, muri e interferenze. Rileggi [6.7 in L06](L06_velocita_e_misure.md#l06_7).

</details>

<a id="r-l49-02"></a>
**Controllo lampo · R-L49-02**

In un hub, quanti dispositivi possono trasmettere nello stesso momento senza fare danni? Come si chiama il modo di lavorare in cui si parla a turno?

<details>
<summary>Riscontro</summary>

**Uno solo**: se due trasmettono insieme, i segnali si mescolano ed è una **collisione**. Parlare a turno, mai insieme, è l'**half duplex**. Rileggi [12.5 in L12](L12_switch.md#l12_5). Il Wi-Fi, vedrai, funziona in modo molto simile.

</details>

<a id="r-l49-03"></a>
**Controllo lampo · R-L49-03**

Il MAC `3e:91:c2:57:08:1d` del telefono di Marta è universale o amministrato localmente? Perché un telefono usa un MAC così sul Wi-Fi?

<details>
<summary>Riscontro</summary>

**Locale**: la seconda cifra è `e`, quindi il bit U/L vale 1. È un **MAC casuale**, che il telefono usa sul Wi-Fi per proteggere la privacy. Rileggi [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

</details>

---

<a id="l49_2"></a>
## 49.2 Le onde: frequenza e lunghezza d'onda

Butta un sasso in uno stagno: dal punto in cui cade partono cerchi che si allargano. Il Wi-Fi fa qualcosa di simile con un'onda **elettromagnetica**, la stessa famiglia della luce, ma invisibile. L'antenna dell'access point la produce facendo oscillare una corrente elettrica avanti e indietro, moltissime volte al secondo, e l'onda si allarga nello spazio.

Due numeri descrivono ogni onda.

- La **frequenza** (*frequency*): quante oscillazioni complete l'onda fa in un secondo. Si misura in **hertz** (Hz): 1 Hz è un'oscillazione al secondo. Il Wi-Fi usa frequenze di **miliardi** di hertz, cioè **gigahertz** (GHz): 2,4 GHz sono 2.400.000.000 oscillazioni al secondo.
- La **lunghezza d'onda** (*wavelength*): la distanza fra due creste successive, come fra due cerchi dello stagno.

Le due cose sono legate. L'onda viaggia alla velocità della luce, circa 300.000 km al secondo. Se in un secondo fa più oscillazioni, ogni oscillazione deve occupare **meno spazio**. La regola è una divisione:

**lunghezza d'onda = velocità della luce ÷ frequenza**

<a id="t-l49-01"></a>
**Tabella 49.1 · T-L49-01** · le bande del Wi-Fi e le loro lunghezze d'onda

| Banda | Frequenza | Lunghezza d'onda (circa) |
| --- | --- | --- |
| 2,4 GHz | 2.400–2.483,5 MHz | **12,5 cm** |
| 5 GHz | 5.150–5.725 MHz in Europa | **6 cm** |
| 6 GHz | da 5.945 MHz in su | **5 cm** |

Il calcolo per 2,4 GHz: 300.000.000 m/s ÷ 2.400.000.000 Hz = 0,125 m, cioè 12,5 cm. Prova da solo con 5 GHz: dovresti trovare 6 cm.

Perché ti interessa? Per una conseguenza pratica: **a parità di potenza, le frequenze più alte arrivano meno lontano** e passano peggio attraverso gli ostacoli. Le antenne dei client sono piccole e raccolgono meno energia da un'onda più corta, e muri e corpi la frenano di più. In un edificio, a parità di condizioni, la copertura a 5 GHz è più piccola di quella a 2,4 GHz, e quella a 6 GHz ancora un po' più piccola.

<a id="f-l49-01"></a>
**Figura 49.1**

![Due onde a confronto: quella a 2,4 GHz ha le creste distanti 12,5 centimetri, quella a 5 GHz distanti 6 centimetri. A frequenza più alta corrisponde una lunghezza d'onda più corta.](../figure/L49/F-L49-01.svg)

Frequenza e lunghezza d'onda: più oscillazioni al secondo, creste più vicine.

<a id="q-l49-01"></a>
**Ferma e prova · Q-L49-01** · *scelta singola*

Un access point trasmette con la stessa potenza a 2,4 GHz e a 5 GHz. In fondo al magazzino, dietro due muri, quale rete ti aspetti di ricevere meglio?

- **A.** Quella a 2,4 GHz, perché a frequenza più bassa l'onda arriva più lontano e passa meglio gli ostacoli.
- **B.** Quella a 5 GHz, perché è più veloce.
- **C.** Uguali: la potenza è la stessa.
- **D.** Quella a 5 GHz, perché ha la lunghezza d'onda più corta.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta.
- **B.** La velocità massima non c'entra con la portata: anzi, a 5 GHz il segnale arriva più debole.
- **C.** La potenza in partenza è uguale, ma l'onda a 5 GHz perde di più per strada.
- **D.** La lunghezza d'onda più corta è proprio il motivo per cui il 5 GHz arriva **meno** lontano.

</details>

---

<a id="l49_3"></a>
## 49.3 Che cosa succede all'onda per strada

Fra l'antenna dell'access point e quella del tablet di Giorgio l'onda incontra aria, muri, scaffali, persone. Ogni incontro le toglie qualcosa o le cambia strada. Questi comportamenti sono le **caratteristiche della radiofrequenza** (*RF characteristics*) che l'esame ti chiede di conoscere.

- **Attenuazione con la distanza** (*free space path loss*). Anche nel vuoto, l'onda si allarga come i cerchi dello stagno: la stessa energia si distribuisce su una superficie sempre più grande. **Raddoppiando la distanza, il segnale ricevuto scende a un quarto.**
- **Assorbimento** (*absorption*). Alcuni materiali trasformano parte dell'onda in un po' di calore: l'acqua soprattutto, e quindi anche i corpi umani, le piante, il cemento umido. È lo stesso principio del forno a microonde, che lavora proprio intorno ai 2,45 GHz.
- **Riflessione** (*reflection*). Le superfici di metallo fanno rimbalzare l'onda, come uno specchio con la luce: scaffali metallici, porte tagliafuoco, armadi, il ponte sollevatore. Dietro un ostacolo di metallo resta una zona d'**ombra**.
- **Percorsi multipli** (*multipath*). Per effetto delle riflessioni, al client arrivano più copie dello stesso segnale, con piccoli ritardi diversi. Le schede moderne sanno sfruttarle, ma le copie possono anche sommarsi male e indebolire il segnale.
- **Rifrazione** (*refraction*), **diffrazione** (*diffraction*) e **diffusione** (*scattering*). L'onda devia passando da un materiale all'altro (vetro, aria calda e fredda), aggira gli spigoli e si sparpaglia su superfici irregolari, per esempio su una pila di cerchioni.

<a id="t-l49-02"></a>
**Tabella 49.2 · T-L49-02** · quanto frenano gli ostacoli (valori indicativi a 2,4 GHz)

| Ostacolo | Perdita tipica | Effetto principale |
| --- | --- | --- |
| Parete in cartongesso | circa 3 dB | assorbimento lieve |
| Vetro normale | circa 2–3 dB | lieve |
| Muro in mattoni | circa 6–10 dB | assorbimento |
| Muro in cemento armato | 10–20 dB e oltre | assorbimento e riflessione |
| Scaffale metallico pieno | molto alta, ombra dietro | riflessione |
| Persone, piante, acqua | qualche dB, variabile | assorbimento |

Che cosa vuol dire «dB»? Lo vedi fra un attimo, in 49.4: per ora leggilo come «quanto si perde». I valori sono indicativi: cambiano con lo spessore, l'umidità e la frequenza (a 5 GHz di solito si perde di più).

<a id="f-l49-02"></a>
**Figura 49.2**

![Pianta dell'officina con un access point di prova in ufficio. Il segnale è forte in ufficio, si indebolisce nel corridoio dopo il muro e diventa debolissimo in fondo al magazzino, dietro gli scaffali metallici che lo riflettono.](../figure/L49/F-L49-02.svg)

Il sopralluogo nell'officina: il segnale dell'AP di prova cala con la distanza, i muri e gli scaffali metallici.

<a id="q-l49-02"></a>
**Ferma e prova · Q-L49-02** · *abbinamento*

Abbina la situazione al fenomeno.

| Situazione | Fenomeno |
| --- | --- |
| 1. Dietro lo scaffale metallico il segnale sparisce | a. Assorbimento |
| 2. Quando la sala d'attesa è piena di clienti il segnale cala | b. Attenuazione con la distanza |
| 3. Allontanandoti dall'AP in un capannone vuoto il segnale scende | c. Riflessione |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–b.** Il metallo riflette e lascia un'ombra; i corpi, fatti in gran parte d'acqua, assorbono; nel capannone vuoto resta solo la distanza.

</details>

---

<a id="l49_4"></a>
## 49.4 Misurare il segnale: milliwatt, dBm, RSSI e SNR

Un access point trasmette con una potenza di qualche decina di **milliwatt** (mW): 100 mW è il massimo consentito in Europa a 2,4 GHz, contando anche il **guadagno** dell'antenna, cioè quanto l'antenna concentra l'onda in certe direzioni (la somma si chiama **EIRP**). Le antenne degli AP da soffitto sono di solito **omnidirezionali**: distribuiscono il segnale tutto intorno. Quelle **direzionali** lo concentrano da una parte, per esempio lungo un corridoio. Al tablet di Giorgio, però, arriva una potenza piccolissima: per esempio 0,0000001 mW. Scrivere numeri così è scomodo e si sbaglia facilmente uno zero.

Per questo si usano i **decibel** (dB), che trasformano le **moltiplicazioni** in **somme**. Non ti serve altra matematica: bastano due regole.

- **+3 dB = potenza raddoppiata**; −3 dB = potenza dimezzata.
- **+10 dB = potenza per 10**; −10 dB = potenza divisa per 10.

I **dBm** sono decibel riferiti a **1 milliwatt**: **0 dBm = 1 mW**. Da lì si sale e si scende con le due regole.

<a id="t-l49-03"></a>
**Tabella 49.3 · T-L49-03** · milliwatt e dBm

| Potenza | dBm | Come ci arrivi |
| --- | --- | --- |
| 1 W = 1000 mW | 30 dBm | 1 mW × 10 × 10 × 10 |
| 200 mW | 23 dBm | 100 mW × 2 |
| 100 mW | 20 dBm | 1 mW × 10 × 10 |
| 50 mW | 17 dBm | 100 mW ÷ 2 |
| 25 mW | 14 dBm | 50 mW ÷ 2 |
| 10 mW | 10 dBm | 1 mW × 10 |
| 2 mW | 3 dBm | 1 mW × 2 |
| 1 mW | **0 dBm** | il riferimento |
| 0,001 mW (un milionesimo di watt) | −30 dBm | 1 mW ÷ 10 ÷ 10 ÷ 10 |
| 0,000001 mW | −60 dBm | sei volte ÷ 10 |
| 0,0000001 mW | −70 dBm | sette volte ÷ 10 |

I valori con il 3 sono arrotondati: 2 mW sono 3,01 dBm, 50 mW sono 16,99 dBm. Per il lavoro di tutti i giorni la differenza non conta.

> **Errore tipico · Pensare che −70 sia «poco meno» di −60.** Sono numeri negativi su una scala che moltiplica: −70 dBm è un segnale **dieci volte più debole** di −60 dBm, e −80 dBm cento volte più debole. Più il numero è vicino a zero, più il segnale è forte.

<a id="es-l49-01"></a>
**Esempio svolto · ES-L49-01** · dal soffitto al tablet

L'AP di prova trasmette a **20 dBm** (100 mW). In fondo al magazzino il portatile riceve **−84 dBm**. Quanto si è perso per strada?

1. Con i dBm basta una sottrazione: 20 − (−84) = 20 + 84 = **104 dB** di perdita.
2. Che cosa vuol dire? Ogni 10 dB è un «÷ 10»: 100 dB sono dieci divisioni per 10, cioè una potenza divisa per **10.000.000.000** (dieci miliardi). I 4 dB che restano valgono un po' più di un altro dimezzamento.
3. Confronta con la metà del magazzino, dove ricevi **−74 dBm**: 10 dB in più, cioè un segnale **10 volte più forte** di quello in fondo.

**Il ragionamento in breve:** con i dBm le perdite si **sottraggono** e i guadagni si **sommano**; ogni 3 dB la potenza raddoppia o si dimezza, ogni 10 dB si moltiplica o si divide per 10.

**RSSI.** La potenza che il client riceve si chiama **RSSI** (*Received Signal Strength Indicator*). In senso stretto è un indice che ogni produttore calcola a modo suo; in pratica i programmi la mostrano in **dBm**, sempre negativa. Alcuni sistemi la mostrano in **percentuale** o con le tacche: comodo, ma non confrontabile fra dispositivi diversi.

**Rumore e SNR.** Anche quando nessuno trasmette, l'antenna raccoglie un fruscio di fondo: il **rumore** (*noise floor*), di solito fra −90 e −100 dBm. Ciò che conta non è il segnale da solo, ma **quanto sta sopra il rumore**. È il **rapporto segnale/rumore** (**SNR**, *Signal-to-Noise Ratio*), e con i dB è una semplice sottrazione:

**SNR (dB) = segnale (dBm) − rumore (dBm)**

Esempio: segnale −67 dBm, rumore −92 dBm → SNR = −67 − (−92) = **25 dB**. Pensa a una conversazione in un bar: conta quanto la voce del tuo amico supera il chiasso, non solo quanto è forte.

<a id="t-l49-04"></a>
**Tabella 49.4 · T-L49-04** · come leggere RSSI e SNR (valori di riferimento)

| RSSI | Giudizio | SNR | Giudizio |
| --- | --- | --- | --- |
| da −30 a −50 dBm | ottimo | oltre 40 dB | ottimo |
| fino a **−67 dBm** | buono anche per voce e video | **25 dB** o più | buono anche per voce e video |
| fino a −70 dBm | sufficiente per navigare e la posta | 15–25 dB | sufficiente per i dati |
| −80 dBm | scarso: lento, cadute | sotto 15 dB | scarso |
| −90 dBm | quasi inutilizzabile | sotto 10 dB | inutilizzabile |

Le soglie **−67 dBm** e **25 dB** sono quelle che Cisco raccomanda nelle guide di progetto per voce e video: ricordale.

<a id="t-l49-05"></a>
**Tabella 49.5 · T-L49-05** · il sopralluogo nell'officina (AP di prova in ufficio, 2,4 GHz e 5 GHz)

| Punto di misura | 2,4 GHz | 5 GHz | Rumore a 2,4 GHz |
| --- | --- | --- | --- |
| Ufficio, 3 m dall'AP | −42 dBm | −48 dBm | −95 dBm |
| Corridoio, dopo il muro in mattoni | −63 dBm | −71 dBm | −95 dBm |
| Metà magazzino | −74 dBm | −83 dBm | −95 dBm |
| Fondo magazzino, dietro gli scaffali | −84 dBm | −90 dBm | −95 dBm |
| Porta del magazzino, a mezzogiorno | −61 dBm | −69 dBm | **−70 dBm** |

<a id="cg-l49-01"></a>
**Caso guidato · CG-L49-01** · leggere il sopralluogo

Usa T-L49-04 e T-L49-05. Completa.

1. In fondo al magazzino, a 2,4 GHz: SNR = −84 − (**____**) = **____** dB. Giudizio: **____**.
2. A metà magazzino, a 5 GHz, il segnale è **____** dB più debole che a 2,4 GHz: circa **____** volte più debole.
3. Alla porta del magazzino a mezzogiorno il segnale a 2,4 GHz è buono (−61 dBm), ma l'SNR è −61 − (−70) = **____** dB. Il problema non è il segnale, è il **____**.

<details>
<summary>Riscontro</summary>

1. SNR = −84 − (**−95**) = **11** dB. Giudizio: **scarso** (sotto 15 dB): si capisce perché il tablet si perde.
2. −74 contro −83: **9** dB in meno. 9 dB sono 3 + 3 + 3, cioè tre dimezzamenti: circa **8** volte più debole.
3. SNR = **9** dB: inutilizzabile. Il problema è il **rumore**, salito da −95 a −70 dBm. Qualcosa, a mezzogiorno, «grida» sulla stessa banda: ci torniamo in 49.9.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi a voce: quanti mW sono 20 dBm? Segnale −72 dBm e rumore −94 dBm: quanto vale l'SNR?

---

<a id="l49_5"></a>
## 49.5 Bande e canali

Una **banda** è un intervallo di frequenze che la legge riserva a un certo uso. Il Wi-Fi usa bande **senza licenza**: chiunque può trasmettere, rispettando i limiti di potenza, senza chiedere permessi. Il prezzo è che le condividi con i vicini, con il Bluetooth, con il forno a microonde. Dentro ogni banda lo spazio è diviso in **canali**: fette di frequenze su cui lavora una rete.

### La banda a 2,4 GHz

Va da 2.400 a 2.483,5 MHz: appena 83,5 MHz. In Europa è divisa in **13 canali** (negli Stati Uniti 11; il canale 14 riguarda solo il Giappone, con regole a parte). Il punto delicato è questo: i **centri** dei canali distano **5 MHz** l'uno dall'altro (canale 1 = 2.412 MHz, canale 2 = 2.417, … canale 13 = 2.472), ma ogni rete occupa una fetta larga **20 MHz** (22 MHz con il vecchio 802.11b). Quindi un canale si sovrappone ai **quattro vicini** da ogni lato (con le fette da 20 MHz il quarto lo tocca appena).

Facciamo i conti con i 22 MHz di 802.11b:

- canale **1**: da 2.401 a 2.423 MHz;
- canale **6**: da 2.426 a 2.448 MHz;
- canale **11**: da 2.451 a 2.473 MHz.

Fra l'uno e l'altro restano pochi MHz liberi: **1, 6 e 11 non si sovrappongono**. Il canale 3, invece (2.411–2.433), pesta i piedi sia all'1 sia al 6.

Ecco la risposta a **P-L49-02**: è la **C**, tre. Non 13 (**A**): tredici reti su tredici canali si sovrapporrebbero quasi tutte. Non una sola (**B**): lo spazio basta per tre fette separate. Non 6 (**D**): non c'è posto per sei fette da 20 MHz in 83,5 MHz.

> **Sotto il cofano · E in Europa, con 13 canali?** Con 13 canali ci sarebbe spazio per altre combinazioni. Per esempio **1, 7, 13** non si sovrappongono neppure a 22 MHz, e **1, 5, 9, 13** ci stanno se tutti usano canali da 20 MHz (802.11g e successivi): sono quattro fette che si toccano senza margine. Perché allora si consiglia **1, 6, 11** anche in Europa? Per tre motivi pratici. **Primo:** le reti dei vicini usano quasi tutte 1, 6 e 11; se tu scegli il 9, ti sovrapponi in parte a **due** di loro (il 6 e l'11); se scegli il 5, ti sovrapponi per tre quarti al 6 e resti attaccato all'1, senza margine. In entrambi i casi è peggio che condividere pulito un canale con una sola. **Secondo:** alcuni dispositivi, impostati per il mercato americano, non vedono i canali 12 e 13: una rete sul 13 per loro non esiste. **Terzo:** le fette da 20 MHz non hanno bordi perfettamente netti; senza margine, un po' di energia sconfina nel vicino. La regola da ricordare per l'esame e per il lavoro è quindi **1, 6, 11**, sapendo che in un ambiente isolato e controllato un piano a quattro canali è tecnicamente possibile.

<a id="f-l49-03"></a>
**Figura 49.3**

![La banda a 2,4 GHz con 13 canali i cui centri distano 5 MHz. Ogni canale è largo circa 20–22 MHz, quindi si sovrappone ai vicini. I canali 1, 6 e 11 sono evidenziati: sono i tre del piano consigliato e non si sovrappongono fra loro.](../figure/L49/F-L49-03.svg)

I 13 canali della banda a 2,4 GHz: centri a 5 MHz l'uno dall'altro, fette larghe 20–22 MHz. Con il piano consigliato, 1, 6 e 11, le tre reti restano separate.

### Le bande a 5 e 6 GHz

A **5 GHz** i canali sono numerati in modo che ogni canale da 20 MHz **non** si sovrapponga ai vicini: 36, 40, 44, 48, poi 52–64, poi 100–140 (il centro del canale n è a 5.000 + 5 × n MHz: il 36 è a 5.180 MHz). In Europa sono circa **19** canali da 20 MHz; il numero esatto dipende dal paese (negli Stati Uniti si usano anche i canali dal 149 in su). Cambiano anche i limiti: in Europa i canali dal 36 al 64 sono pensati per l'uso **all'interno**, fino a 200 mW; quelli dal 100 al 140 si possono usare anche **all'aperto**, con più potenza. Su molti canali (in Europa dal 52 al 140) l'access point deve ascoltare se ci sono **radar** (meteo, aeroporti, navi) e, se ne sente uno, cambiare canale: è il **DFS** (*Dynamic Frequency Selection*). Per un client vuol dire, ogni tanto, una breve interruzione.

A **6 GHz** c'è spazio nuovo, usato solo dai dispositivi più recenti (Wi-Fi 6E e 7). In Europa oggi è aperta la parte bassa, da 5.945 a 6.425 MHz: **24 canali** da 20 MHz. Negli Stati Uniti la banda arriva fino a 7.125 MHz (59 canali da 20 MHz). Il destino della parte alta in Europa è **ancora in discussione** fra Wi-Fi e reti mobili: è un fatto che può cambiare, verificalo quando leggi. A 6 GHz gli AP comuni in Europa si usano solo **all'interno** degli edifici, a potenza ridotta (200 mW); all'aperto sono ammessi solo apparecchi a potenza bassissima (25 mW). A 6 GHz sono ammesse solo le protezioni più moderne: WPA3 oppure, per le reti senza password, Enhanced Open (L51).

### La larghezza dei canali

Si possono **unire** più canali da 20 MHz in uno solo da **40, 80, 160** e, con il Wi-Fi 7 a 6 GHz, **320 MHz**. Un canale più largo è come un'autostrada con più corsie: porta più dati. Ma le corsie sono quelle: se le usi tutte tu, ne restano meno per gli altri AP.

<a id="t-l49-06"></a>
**Tabella 49.6 · T-L49-06** · le tre bande a confronto

| | 2,4 GHz | 5 GHz | 6 GHz |
| --- | --- | --- | --- |
| Canali da 20 MHz (Europa) | 13, ma solo **3** separati nel piano consigliato (1, 6, 11) | circa 19, tutti separati | 24 (parte bassa) |
| Portata e ostacoli | **migliore** | media | la più corta |
| Affollamento | molto alto (vicini, Bluetooth, microonde) | medio | basso |
| Larghezza consigliata in un ufficio | **20 MHz** | 20 o 40 MHz | fino a 80–160 MHz |
| Chi la usa | tutti, anche i dispositivi vecchi e gli oggetti «intelligenti» | quasi tutti i dispositivi recenti | solo Wi-Fi 6E e Wi-Fi 7 |

> **All'esame.** Tre fatti da sapere a memoria: a 2,4 GHz i canali che non si sovrappongono sono **1, 6, 11**; a 5 GHz i canali da 20 MHz **non** si sovrappongono e sono molti di più; a 2,4 GHz si usano canali da **20 MHz**, perché un canale da 40 MHz occuperebbe quasi metà della banda.

<a id="q-l49-03"></a>
**Ferma e prova · Q-L49-03** · *scelta singola*

Hai tre access point vicini, tutti a 2,4 GHz con canali da 20 MHz. Quale piano di canali scegli?

- **A.** 1, 2, 3
- **B.** 3, 8, 13
- **C.** 6, 6, 6
- **D.** 1, 6, 11

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Canali consecutivi: si sovrappongono quasi del tutto. È il piano peggiore.
- **B.** Fra loro sarebbero separati, ma il 3 e l'8 si sovrappongono in parte alle reti dei vicini su 1, 6 e 11, e il 13 è invisibile ai dispositivi impostati per gli Stati Uniti.
- **C.** Tre AP sullo stesso canale si dividono il tempo di trasmissione: si sentono e aspettano il turno, come in una sola stanza affollata.
- **D.** Corretta: tre canali separati, quelli usati anche dai vicini e visti da tutti i dispositivi.

</details>

---

<a id="l49_6"></a>
## 49.6 Chi parla con chi: SSID, BSSID, BSS ed ESS

Quando apri l'elenco delle reti sul telefono, vedi dei **nomi**. Dietro ogni nome ci sono alcune idee precise.

- **SSID** (*Service Set Identifier*): il **nome** della rete, scelto da chi la configura, lungo al massimo 32 byte. Per l'officina saranno `Rossi-Staff` e `Rossi-Clienti`. Un access point può trasmettere **più SSID** contemporaneamente.
- **BSS** (*Basic Service Set*): un access point con i client **associati** a lui. *Associarsi* vuol dire «agganciarsi» a un AP: dopo l'associazione, il client manda e riceve tutto attraverso quell'AP. L'area in cui il segnale dell'AP è utilizzabile si chiama **BSA** (*Basic Service Area*), o semplicemente **cella**.
- **BSSID**: l'identificativo di un BSS. È un **indirizzo MAC** dell'AP, quello della sua radio (L11). Ogni radio, per ogni SSID che trasmette, usa un BSSID diverso, di solito con le ultime cifre che cambiano. Così il client sa **a quale AP**, e su quale banda, è associato.
- **ESS** (*Extended Service Set*): più AP che trasmettono **lo stesso SSID**, collegati fra loro dalla rete cablata (il *sistema di distribuzione*, cioè switch e cavi). Per l'utente è una rete sola; quando si sposta, il client passa da un AP all'altro: è il **roaming**.

Esiste anche un modo senza access point, in cui i dispositivi parlano direttamente fra loro (**IBSS**, *ad hoc*): oggi si usa poco, ma lo trovi nei libri e all'esame.

<a id="f-l49-04"></a>
**Figura 49.4**

![Tre access point, ciascuno con la sua cella e il suo BSSID, trasmettono lo stesso SSID su canali diversi, 1, 6 e 11. Sono collegati allo stesso switch e insieme formano un ESS.](../figure/L49/F-L49-04.svg)

Tre BSS formano un ESS: lo stesso SSID su tre AP, ciascuno con il suo BSSID e il suo canale, collegati dalla rete cablata.

<a id="q-l49-04"></a>
**Ferma e prova · Q-L49-04** · *scelta singola*

Sul portatile vedi due reti: `Rossi-Staff` con BSSID `…:4e:21:a1` e `Rossi-Clienti` con BSSID `…:4e:21:a2`. Qual è la spiegazione più probabile?

- **A.** Sono due access point diversi.
- **B.** Le due reti formano un ESS.
- **C.** È un solo AP che trasmette due SSID, ciascuno con il suo BSSID.
- **D.** C'è un conflitto di indirizzi MAC.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** I BSSID quasi uguali, che differiscono nell'ultima cifra, sono il segno tipico di **una** radio con più SSID.
- **B.** Un ESS è fatto di più AP con lo **stesso** SSID; qui gli SSID sono diversi.
- **C.** Corretta.
- **D.** I MAC sono diversi: nessun conflitto.

</details>

---

<a id="l49_7"></a>
## 49.7 Uno alla volta: CSMA/CA

Ricordi l'hub di L12? Un solo filo condiviso, un solo dispositivo alla volta, collisioni quando due parlano insieme. Il Wi-Fi è in una situazione molto simile: **tutti i dispositivi su un canale condividono lo stesso «filo», l'aria**. Per giunta, una radio non può ascoltare mentre trasmette: la sua stessa voce copre quella degli altri, quindi **non si accorge** di una collisione mentre avviene. Il Wi-Fi è sempre **half duplex**.

Invece di rilevare le collisioni come faceva il vecchio Ethernet (CSMA/CD), il Wi-Fi cerca di **evitarle**: è il **CSMA/CA** (*Carrier Sense Multiple Access with Collision Avoidance*). Funziona così:

1. **Ascolta.** Prima di trasmettere, il dispositivo controlla se il canale è libero (*carrier sense*). Se qualcuno sta parlando, aspetta.
2. **Aspetta un tempo fisso, poi un tempo a caso.** Quando il canale si libera, aspetta un breve intervallo fisso e poi un numero **casuale** di piccoli intervalli (*backoff*). Il caso serve a non partire tutti insieme appena il canale si libera.
3. **Trasmette** il frame.
4. **Aspetta la conferma.** Chi riceve un frame destinato a lui risponde subito con un **ACK**. Se l'ACK non arriva, il mittente immagina una collisione o un disturbo e **ritrasmette**, con un'attesa casuale più lunga.

Un problema classico è il **nodo nascosto** (*hidden node*): due client lontani fra loro, ai lati opposti dell'AP, non si sentono; ognuno crede il canale libero e trasmettono insieme, e all'AP arriva un miscuglio. Una difesa è lo scambio **RTS/CTS** (*Request to Send / Clear to Send*): il client chiede la parola, l'AP la concede a voce alta, così tutti sanno che il canale è occupato.

<a id="f-l49-05"></a>
**Figura 49.5**

![Linea del tempo di due client e un access point. Quando il canale si libera, i due client aspettano un tempo casuale; quello con l'attesa più breve trasmette e riceve un ACK dall'AP, l'altro aspetta e trasmette subito dopo.](../figure/L49/F-L49-05.svg)

CSMA/CA: ascoltare, attendere un tempo casuale, trasmettere, ricevere l'ACK. Chi perde la gara aspetta il turno successivo.

Due conseguenze pratiche:

- **Il tempo d'aria è condiviso.** Su un canale, se un client parla lentamente (perché è lontano e usa una velocità bassa), occupa l'aria più a lungo e **rallenta tutti**. Per questo un solo dispositivo con segnale debole può peggiorare la rete di un'intera stanza.
- **Un Wi-Fi debole o disturbato fa ballare i tempi.** Frame persi, attese, ritrasmissioni: è il ping «da 1 a 310 ms» del caso di L21, che puntava proprio al Wi-Fi. Ora sai il perché.

<a id="q-l49-05"></a>
**Ferma e prova · Q-L49-05** · *riordino*

Metti in ordine i passi di una trasmissione con CSMA/CA.

- **A.** Il mittente trasmette il frame.
- **B.** Il mittente controlla che il canale sia libero.
- **C.** Il destinatario risponde con un ACK.
- **D.** Il mittente aspetta un tempo casuale.

<details>
<summary>Riscontro</summary>

**Ordine corretto: B, D, A, C.** Prima si ascolta, poi si aspetta un tempo casuale, poi si trasmette; la conferma chiude lo scambio. Senza ACK il mittente ritrasmette.

</details>

---

<a id="l49_8"></a>
## 49.8 Gli standard 802.11 e i nomi Wi-Fi

Il Wi-Fi è descritto dalla famiglia di standard **IEEE 802.11** (L07). Ogni nuova versione ha una o due lettere dopo il numero. Dal 2018 la **Wi-Fi Alliance**, il consorzio di produttori che certifica i dispositivi, usa anche nomi più semplici: **Wi-Fi 4, 5, 6, 6E, 7**.

<a id="t-l49-07"></a>
**Tabella 49.7 · T-L49-07** · gli standard principali

| Standard IEEE | Nome commerciale | Anno | Bande | Velocità massima teorica |
| --- | --- | --- | --- | --- |
| 802.11 | — | 1997 | 2,4 GHz | 2 Mbit/s |
| 802.11b | — | 1999 | 2,4 GHz | 11 Mbit/s |
| 802.11a | — | 1999 | 5 GHz | 54 Mbit/s |
| 802.11g | — | 2003 | 2,4 GHz | 54 Mbit/s |
| 802.11n | **Wi-Fi 4** | 2009 | 2,4 e 5 GHz | 600 Mbit/s |
| 802.11ac | **Wi-Fi 5** | 2013 | 5 GHz | circa 6,9 Gbit/s |
| 802.11ax | **Wi-Fi 6** | certificazione dal 2019, standard 2021 | 2,4 e 5 GHz | circa 9,6 Gbit/s |
| 802.11ax a 6 GHz | **Wi-Fi 6E** | certificazione dal 2021 | 6 GHz (oltre a 2,4 e 5) | circa 9,6 Gbit/s |
| 802.11be | **Wi-Fi 7** | certificazione dal 2024, standard approvato nel 2024 e pubblicato nel 2025 | 2,4, 5 e 6 GHz | circa 46 Gbit/s (calcolo con 16 flussi radio: i prodotti si fermano molto prima) |

Le velocità massime sono valori **teorici**, ottenuti con tutte le antenne, i canali più larghi e un segnale perfetto. Il portatile di Marta, con due antenne e un canale da 80 MHz, non ci si avvicina neppure: come in L06, la velocità reale è un'altra cosa.

Che cosa porta ogni generazione, in breve: **Wi-Fi 4** più antenne che trasmettono insieme (MIMO) e canali da 40 MHz; **Wi-Fi 5** canali più larghi, solo a 5 GHz; **Wi-Fi 6** più efficienza quando i client sono tanti (l'AP divide un canale fra più client nello stesso istante, con l'OFDMA) e risparmio di batteria; **Wi-Fi 6E** la banda a 6 GHz; **Wi-Fi 7** canali da 320 MHz e la possibilità di usare più bande insieme (*Multi-Link Operation*). Il successore, 802.11bn, è in lavorazione: verifica a che punto è quando leggi.

> **All'esame.** Sai abbinare standard, nome e banda: **802.11n = Wi-Fi 4** (2,4 e 5), **802.11ac = Wi-Fi 5** (solo 5), **802.11ax = Wi-Fi 6** (2,4 e 5) e **Wi-Fi 6E** (anche 6 GHz), **802.11be = Wi-Fi 7**. I nomi 1, 2 e 3 non sono mai stati usati ufficialmente.

<a id="q-l49-06"></a>
**Ferma e prova · Q-L49-06** · *abbinamento*

Abbina lo standard al nome commerciale.

| Standard | Nome |
| --- | --- |
| 1. 802.11ax | a. Wi-Fi 4 |
| 2. 802.11n | b. Wi-Fi 5 |
| 3. 802.11be | c. Wi-Fi 6 |
| 4. 802.11ac | d. Wi-Fi 7 |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–d, 4–b.**

</details>

---

<a id="l49_9"></a>
## 49.9 Interferenza e scelta dei canali

Ora hai tutti gli attrezzi per capire che cosa disturba il Wi-Fi. Le **cause di interferenza** si dividono in tre famiglie.

1. **Interferenza co-canale** (*co-channel interference*): altre reti Wi-Fi **sullo stesso canale**, tue o dei vicini. Non rovinano i frame: con CSMA/CA tutti si sentono e **aspettano il turno**. Ma il tempo d'aria si divide: due reti sullo stesso canale vanno, ciascuna, più piano.
2. **Interferenza da canale adiacente** (*adjacent channel interference*): reti su canali che si **sovrappongono in parte** (il 3 accanto all'1 e al 6). È peggio della precedente: i dispositivi non si capiscono fra loro, quindi non aspettano il turno, e i segnali dell'altro arrivano come **rumore** che rovina i frame. Più ritrasmissioni, velocità più basse.
3. **Interferenza non Wi-Fi**: apparecchi che usano le stesse frequenze senza parlare Wi-Fi. A 2,4 GHz: **forni a microonde**, dispositivi **Bluetooth**, vecchi telefoni senza fili e baby monitor di alcuni tipi, telecamere senza fili economiche. A 5 GHz: i **radar**, che costringono gli AP a cambiare canale (DFS).

Si aggiungono le cause «fisiche» di 49.3 (ostacoli, distanza) e una causa che sorprende molti: **troppa potenza**. Un AP che grida copre un'area grande, ma i client, che hanno trasmettitori più deboli, non riescono a rispondergli da lontano; e le celle troppo grandi si sovrappongono sullo stesso canale, aumentando l'interferenza co-canale.

Ecco la risposta a **P-L49-01**: è la **B**. Il **forno a microonde** lavora intorno ai 2,45 GHz, in mezzo alla banda del Wi-Fi, e la sua schermatura non è perfetta: quando lo accendono per scaldare il pranzo, il rumore vicino alla porta sale da −95 a −70 dBm (T-L49-05) e l'SNR crolla. Troppi tablet insieme (**A**) rallenterebbero la rete, ma non la farebbero cadere solo a mezzogiorno e solo lì. Il DHCP (**C**) non c'entra: il tablet perde l'associazione, non l'indirizzo. E un riavvio dell'access point (**D**) toglierebbe il Wi-Fi dappertutto, non vicino alla cucina. La conferma: con l'AP di prova, a 5 GHz e alla stessa ora, il tablet non ha problemi.

> **Nel mondo reale · Il preventivo che non si stampava.** Durante il sopralluogo, a 2,4 GHz, l'analizzatore del portatile mostra in ufficio sette reti dei vicini, due delle quali su canali «storti» (3 e 9): il 3 disturba l'1 e il 6, il 9 disturba il 6 e l'11. È una spiegazione molto probabile anche di un problema di cui Marta parlava già in L01: la stampante, allora sul Wi-Fi della scatoletta, a volte non riceveva il preventivo. Un canale affollato e disturbato fa perdere frame e cadere l'associazione. Dalla migrazione (L37) la stampante è sul cavo, e il problema non si è più visto: ciò che non si sposta, se può, sta sul cavo.

### Come si sceglie

1. **Misura prima.** Con un'app di analisi (o i comandi di L52) guarda quali canali usano i vicini e con che segnale.
2. **A 2,4 GHz: solo 1, 6, 11, a 20 MHz.** Se un vicino forte occupa il 6, metti il tuo AP più vicino a lui su 1 o 11. Condividere pulito un canale (co-canale) è meglio che sovrapporsi in parte (adiacente).
3. **AP vicini su canali diversi.** Due AP dello stesso ESS che si sentono forte non devono stare sullo stesso canale. Le loro celle però devono **sovrapporsi un po'** (nelle guide si legge spesso il 10–20%): così chi cammina aggancia il nuovo AP prima di perdere il vecchio.
4. **Spingi i client a 5 GHz** (e a 6 GHz, se li supportano): più canali, meno affollamento, niente forno a microonde. Molti AP lo fanno da soli (*band steering*).
5. **Potenza: il giusto, non il massimo.** Più AP a potenza media coprono meglio di un AP al massimo.
6. **Con molti AP, lascia decidere al controller.** I controller scelgono canali e potenze in automatico (L50).

Ecco anche la risposta per Marta: un AP più potente al centro **non** basta. Il segnale arriverebbe in fondo al magazzino, forse, ma il tablet non riuscirebbe a rispondere con la stessa forza; gli scaffali farebbero comunque ombra; e il forno a microonde resterebbe lì.

<a id="es-l49-02"></a>
**Esempio svolto · ES-L49-02** · il piano dei canali dell'officina

Dati del sopralluogo: in **sala clienti** arriva forte la rete del bar accanto, sul canale **6** (−62 dBm); in **magazzino** si sente debole un vicino sul canale **1** (−80 dBm); in **ufficio** ci sono due reti domestiche su canali «storti», una debole sul **3** (−75 dBm) e una più forte sul **9** (−66 dBm).

1. **Dove gli AP.** AP1 in ufficio, AP2 a metà magazzino, sopra il corridoio fra gli scaffali (così gli scaffali non gli fanno ombra), AP3 in sala clienti.
2. **2,4 GHz.** AP3 in sala clienti **evita il 6** del bar: canale **11**. AP2 in magazzino: il vicino sull'1 è debole, ma il 6 è libero lì, quindi canale **6**. AP1 in ufficio: canale **1**. Lì nessun canale è del tutto pulito: la rete sul 3 disturba l'1 e il 6, quella sul 9 disturba il 6 e l'11. L'1 subisce solo la più debole delle due.
3. **5 GHz, canali da 40 MHz.** AP1 **36–40**, AP2 **44–48**, AP3 **52–56** (canale DFS: se sente un radar si sposterà, con una breve interruzione in sala clienti, dove conta meno).
4. **Potenza** media, non massima, da regolare dopo una seconda misura con gli AP al loro posto.
5. **Tablet del magazzino** preferibilmente a 5 GHz: lì il forno a microonde non disturba.

**Il ragionamento in breve:** misura, poi tre canali separati a 2,4 GHz, scelti in base ai vicini; a 5 GHz canali diversi per AP vicini; potenza moderata e verifica finale.

<a id="cg-l49-02"></a>
**Caso guidato · CG-L49-02** · e se il bar cambia canale?

Un mese dopo, il bar accanto sposta la sua rete dal 6 all'11 (−62 dBm in sala clienti). Completa il ragionamento.

1. Ora AP3 (sala clienti, canale 11) subisce interferenza **____** dal bar, cioè si divide il tempo d'aria con lui.
2. I canali liberi dal bar sono ora due: l'1, usato da AP1 nell'ufficio vicino, e il **____**, usato da **____** in magazzino.
3. AP3 e AP2 sono lontani e separati da due muri: in sala clienti AP2 si sente a −82 dBm. Una soluzione ragionevole è mettere AP3 sul **____** e lasciare AP2 dov'è.
4. Con un controller, questo spostamento avverrebbe **____**.

<details>
<summary>Riscontro</summary>

1. **Co-canale.**
2. Il **6**, usato da **AP2**.
3. Sul **6**: a −82 dBm AP2 in sala clienti è debole, e condividere un canale con un segnale così debole costa poco. In alternativa si può lasciare AP3 sull'11 e spingere i clienti a 5 GHz.
4. **In automatico**: il controller misura le interferenze e cambia i canali da solo (L50).

</details>

<a id="ct-l49-01"></a>
**Caso tuo · CT-L49-01** · lo studio su due piani

Uno studio di architetti (caso inventato) ha due piani; su ogni piano due AP. I due piani sono separati da un solaio in cemento armato che toglie circa 15 dB. Al piano terra l'analizzatore vede un vicino forte sul canale 1. Proponi i canali a 2,4 GHz per i quattro AP e motiva in due righe. Poi rispondi: a 2,4 GHz useresti canali da 40 MHz?

<details>
<summary>Soluzione</summary>

Una buona soluzione: al **piano terra** gli AP sul **6** e sull'**11** (si evita il vicino forte sull'1); al **primo piano** sull'**1** e sul **6**, scegliendo di mettere il 6 del primo piano **non sopra** il 6 del piano terra (per esempio in diagonale). Il solaio in cemento aiuta: 15 dB sono più di trenta volte di potenza in meno, quindi il riuso di un canale fra i piani è accettabile. Si riusano i canali perché a 2,4 GHz ce ne sono solo tre: l'importante è che **AP vicini** stiano su canali diversi.

Canali da 40 MHz a 2,4 GHz: **no**. Un canale da 40 MHz occupa quasi metà della banda: con il margine necessario, resterebbe spazio per un solo altro canale da 20 MHz, e la sovrapposizione con i vicini sarebbe certa. Una buona risposta cita il conto: 83,5 MHz in tutto.

</details>

---

<a id="l49_10"></a>
## 49.10 Il Wi-Fi intorno a te

<a id="a-l49-01"></a>
**Attività · A-L49-01** · il tuo sopralluogo

Sono comandi che **osservano** soltanto. Le etichette possono cambiare con la versione del sistema; li vedrai da vicino in L52.

| Sistema | Comando o strumento |
| --- | --- |
| Windows | `netsh wlan show networks mode=bssid` (nelle versioni recenti di Windows 11 può servire attivare la posizione nelle impostazioni della privacy) |
| macOS | tieni premuto il tasto **Opzione** e clicca sull'icona del Wi-Fi nella barra dei menu; oppure l'app *Diagnosi wireless* |
| Linux | `nmcli dev wifi` |

1. Elenca le reti che vedi: SSID, BSSID, canale, segnale.
2. Quante reti a 2,4 GHz usano 1, 6 o 11? E quante usano altri canali?
3. Trovi lo stesso AP con due SSID (BSSID quasi uguali)?
4. Allontanati dal tuo access point di due stanze e rileggi il segnale della tua rete: di quanto è sceso?

<details>
<summary>Che cosa aspettarsi</summary>

1. In un condominio è normale vedere dieci o venti reti. Su Windows il segnale è in **percentuale**; su macOS (menu con Opzione) e in molte app in **dBm**; `nmcli` mostra una percentuale e delle tacche.
2. Di solito la maggioranza è su 1, 6, 11, perché molti AP scelgono il canale da soli fra quelli; qualche rete su canali intermedi c'è quasi sempre.
3. Spesso sì: la rete «ospiti» del modem-router di un vicino ha un BSSID che differisce di una cifra da quello della rete principale. Vedrai anche BSSID diversi per la stessa rete a 2,4 e a 5 GHz.
4. Nell'ordine di 10–25 dB, a seconda dei muri. Se misuri in percentuale, il calo non si può tradurre esattamente in dB.

</details>

<a id="a-l49-02"></a>
**Attività · A-L49-02** · tre AP sui canali giusti in Packet Tracer

Packet Tracer semplifica molto la radio: non aspettarti le misure di una stanza vera. Ti serve però per abituarti a configurare SSID e canali.

1. Nuovo file. Aggiungi uno switch **2960** e tre access point **AccessPoint-PT** (categoria *Wireless Devices*), collegati allo switch con cavi diritti. Rinominali AP1, AP2, AP3.
2. Su ciascun AP: scheda **Config**, porta wireless (di solito si chiama **Port 1**). Imposta lo **SSID** `Prova-Rossi`, l'autenticazione **WPA2-PSK** con la chiave d'esempio `Esempio-Solo-Lab-1` (è solo per il laboratorio) e il **canale**: 1 su AP1, 6 su AP2, 11 su AP3.
3. Aggiungi un **Laptop-PT**. Nella scheda *Physical* spegnilo, togli la scheda di rete cablata, inserisci la scheda wireless **WPC300N** e riaccendilo. In *Config → Wireless0* scrivi lo stesso SSID, scegli WPA2-PSK e la stessa chiave.
4. Guarda la vista logica: compare un collegamento senza fili fra il portatile e uno degli AP. Quale? Con *Desktop → PC Wireless* (se presente nella tua versione) leggi lo stato del collegamento e il segnale.

**Variante senza istruzioni.** Aggiungi un quarto AP per una quarta stanza, lontana da AP1 ma vicina ad AP2 e AP3. Scegli il canale e scrivi in una riga il motivo. Poi rispondi: in una rete vera, che cosa succederebbe se due AP vicini usassero lo stesso canale?

<details>
<summary>Che cosa aspettarsi</summary>

Il portatile si associa a uno dei tre AP, di solito il più vicino nell'area di lavoro; nella vista logica compare il collegamento senza fili verso quell'AP. Le schede e i nomi delle finestre cambiano un po' fra le versioni di Packet Tracer: se non trovi *PC Wireless*, la configurazione in *Config → Wireless0* basta.

Variante: il quarto AP va sul canale **1**, l'unico che non usa nessuno dei suoi vicini (AP2 sul 6, AP3 sull'11); AP1 usa anche lui l'1, ma è lontano. Se due AP vicini usassero lo stesso canale, i loro client si dividerebbero il tempo d'aria: è l'interferenza co-canale. Non cercarne la prova nel simulatore: per la radio servono misure vere, come in A-L49-01.

</details>

---

<a id="l49_11"></a>
## 49.11 Spiegalo con parole tue

<a id="e-l49-01"></a>
**Spiegalo con parole tue · E-L49-01** · *risposta aperta*

Marta ripete: «Non basta un access point più potente, al centro?». Rispondile in 5–7 righe. Usa le parole ostacoli, rumore e canali.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che gli **ostacoli** (muri, scaffali metallici) assorbono e riflettono il segnale, e che più potenza non elimina le ombre;
- ricorda che il dialogo va in **due** sensi: il tablet trasmette più piano dell'AP;
- collega il problema di mezzogiorno al **rumore** del forno, che più potenza non toglie;
- propone più AP su **canali** diversi (1, 6, 11 e 5 GHz).

**Esempio:** «Il Wi-Fi è una conversazione, non un altoparlante. Anche se l'AP gridasse più forte, il tablet di Giorgio deve rispondere, e lui ha una voce piccola. In più gli scaffali metallici fanno ombra e il muro ne assorbe una parte: dietro gli scaffali il segnale non arriva comunque. A mezzogiorno, poi, il forno a microonde fa un rumore che copre tutto a 2,4 GHz. Con tre AP vicini alle persone, su canali diversi che non si disturbano, e con i tablet a 5 GHz, ogni dispositivo ha un AP a portata di voce.»

</details>

---

<a id="l49_r2"></a>
## Riepilogo

- **Frequenza** (Hz) e **lunghezza d'onda** sono legate: λ = velocità della luce ÷ frequenza; 2,4 GHz ≈ 12,5 cm, 5 GHz ≈ 6 cm. A frequenza più alta, a parità di potenza, meno portata.
- **Caratteristiche RF:** attenuazione con la distanza (distanza doppia, un quarto di segnale), **assorbimento** (acqua, corpi, cemento), **riflessione** (metallo, ombre, percorsi multipli), rifrazione, diffrazione, diffusione.
- **dBm:** 0 dBm = 1 mW; +3 dB = ×2, +10 dB = ×10. 20 dBm = 100 mW. **RSSI** in dBm (negativo, più vicino a zero = più forte); **SNR = segnale − rumore**. Riferimenti per voce e video: **−67 dBm** e **25 dB**.
- **2,4 GHz:** 13 canali in Europa, centri a 5 MHz, fette da 20–22 MHz; **non sovrapposti: 1, 6, 11**; canali da 20 MHz. **5 GHz:** circa 19 canali da 20 MHz non sovrapposti, DFS per i radar. **6 GHz:** solo Wi-Fi 6E/7; in Europa la parte bassa, 24 canali.
- **SSID** = nome; **BSS** = AP e i suoi client; **BSSID** = MAC della radio dell'AP per quell'SSID; **ESS** = più AP con lo stesso SSID, collegati dalla rete cablata; roaming.
- **CSMA/CA:** ascolta, attesa casuale, trasmetti, ACK; half duplex; nodo nascosto e RTS/CTS; il tempo d'aria è condiviso.
- **Standard:** n = Wi-Fi 4, ac = Wi-Fi 5, ax = Wi-Fi 6 (6E a 6 GHz), be = Wi-Fi 7.
- **Interferenza:** co-canale (si divide il tempo), canale adiacente (rumore, peggio), non Wi-Fi (microonde, Bluetooth, radar), troppa potenza. **Scelta:** misura, 1/6/11 a 20 MHz, AP vicini su canali diversi, client a 5–6 GHz, potenza moderata.

---

<a id="l49_v"></a>
## 49.12 Verifica della lezione

Dodici domande; le ultime quattro ripassano L06, L11, L12 e L21. Annota la sicurezza, poi controlla nel paragrafo 49.13.

<a id="v-l49-01"></a>
### V-L49-01 · calcolo

Un access point trasmette a 50 mW. Quanti dBm sono? E se la potenza scende a 25 mW? Usa la regola del 3 e del 10.

<a id="v-l49-02"></a>
### V-L49-02 · scelta singola

Un client misura segnale −70 dBm e rumore −88 dBm. Quanto vale l'SNR?

- **A.** 158 dB
- **B.** −18 dB
- **C.** 18 dB
- **D.** 0,8 dB

<a id="v-l49-03"></a>
### V-L49-03 · scelta multipla (più risposte giuste)

Quali sono cause di interferenza per una rete a 2,4 GHz? Seleziona tutte le risposte corrette.

- **A.** Un forno a microonde.
- **B.** Una rete del vicino sul canale 3, mentre la tua è sul canale 1.
- **C.** Un cavo di rete Cat6 vicino all'AP.
- **D.** Cuffie Bluetooth.
- **E.** Un radar meteorologico.

<a id="v-l49-04"></a>
### V-L49-04 · vero o falso, con motivazione

«In Europa, poiché a 2,4 GHz ci sono 13 canali, possono convivere nello stesso punto 13 reti senza disturbarsi.»

<a id="v-l49-05"></a>
### V-L49-05 · scelta singola

Che cos'è il BSSID?

- **A.** L'indirizzo MAC della radio dell'AP che identifica un BSS.
- **B.** Il nome della rete che compare sul telefono.
- **C.** L'insieme di più AP con lo stesso nome.
- **D.** La password della rete.

<a id="v-l49-06"></a>
### V-L49-06 · abbinamento

Abbina il nome commerciale alla banda o alle bande in cui lavora.

| Nome | Bande |
| --- | --- |
| 1. Wi-Fi 5 (802.11ac) | a. 2,4 e 5 GHz |
| 2. Wi-Fi 4 (802.11n) | b. solo 5 GHz |
| 3. Wi-Fi 6E | c. anche 6 GHz |

<a id="v-l49-07"></a>
### V-L49-07 · scenario

In una sala riunioni piena di persone, il segnale del portatile scende da −58 a −66 dBm rispetto alla sala vuota. Quale caratteristica RF lo spiega? Di quante volte è diminuita circa la potenza ricevuta?

<a id="v-l49-08"></a>
### V-L49-08 · risposta aperta

Perché nel Wi-Fi si usa CSMA/CA, che **evita** le collisioni, e non CSMA/CD, che le **rileva**?

<a id="v-l49-09"></a>
### V-L49-09 · ripasso L12 · scelta singola

Un hub riceve un frame su una porta. Che cosa fa?

- **A.** Lo manda solo alla porta del destinatario, che ha imparato dal MAC.
- **B.** Lo manda al router.
- **C.** Lo scarta se il destinatario è sconosciuto.
- **D.** Lo ripete su tutte le altre porte, senza guardare gli indirizzi.

<a id="v-l49-10"></a>
### V-L49-10 · ripasso L11 · scelta singola

Il BSSID di un AP è `02:4e:7a:10:22:31`. Che cosa ti dice la seconda cifra?

- **A.** Che è un indirizzo multicast.
- **B.** Che è un indirizzo universale assegnato dal produttore.
- **C.** Che è un indirizzo amministrato localmente.
- **D.** Che è un broadcast.

<a id="v-l49-11"></a>
### V-L49-11 · ripasso L06 · calcolo

Il portatile di Marta, sul Wi-Fi, indica una velocità di collegamento di 400 Mbit/s. Il throughput reale è circa la metà. Quanto tempo serve, circa, per copiare un file di 500 MB dal server del gestionale?

<a id="v-l49-12"></a>
### V-L49-12 · ripasso L21 · scenario

Dal portatile in sala riunioni, il ping al gateway mostra tempi fra 3 e 240 ms e qualche «Richiesta scaduta». Lo stesso ping da un PC cablato è stabile sotto 1 ms. Dove cerchi il problema, e quale grandezza del Wi-Fi misuri per prima?

---

<a id="l49_s"></a>
## 49.13 Soluzioni ragionate

<a id="s-v-l49-01"></a>
### Soluzione V-L49-01

50 mW = 100 mW ÷ 2 → 20 − 3 = **17 dBm**. 25 mW = 50 mW ÷ 2 → 17 − 3 = **14 dBm**. (Valori esatti: 16,99 e 13,98 dBm.) Rileggi [49.4](#l49_4).

<a id="s-v-l49-02"></a>
### Soluzione V-L49-02

**Risposta corretta: C.**

- **A.** Hai sommato i due numeri senza segno: l'SNR è una **sottrazione**.
- **B.** Hai fatto rumore − segnale: il risultato ha il segno sbagliato.
- **C.** Corretta: −70 − (−88) = 18 dB. Sufficiente per i dati, non per voce e video.
- **D.** Hai diviso i due numeri: con i dB non si divide, si sottrae.

Rileggi [49.4](#l49_4).

<a id="s-v-l49-03"></a>
### Soluzione V-L49-03

**Risposte corrette: A, B, D.**

- **A.** Corretta: il forno lavora intorno ai 2,45 GHz.
- **B.** Corretta: interferenza da canale adiacente, la più dannosa fra reti Wi-Fi.
- **C.** Un cavo di rete non trasmette onde radio nella banda del Wi-Fi.
- **D.** Corretta: il Bluetooth usa la banda a 2,4 GHz.
- **E.** I radar interessano la banda a **5 GHz** (DFS), non quella a 2,4.

Rileggi [49.9](#l49_9).

<a id="s-v-l49-04"></a>
### Soluzione V-L49-04

**Falso.** I centri dei canali distano solo 5 MHz, ma ogni rete occupa 20–22 MHz: ogni canale si sovrappone ai vicini. Nel piano consigliato le reti separate sono **tre**, sui canali **1, 6, 11**. Con molta cura e solo canali da 20 MHz se ne possono far stare quattro (1, 5, 9, 13), mai tredici. Rileggi [49.5](#l49_5).

<a id="s-v-l49-05"></a>
### Soluzione V-L49-05

**Risposta corretta: A.**

- **A.** Corretta.
- **B.** Il nome è l'**SSID**.
- **C.** Più AP con lo stesso SSID formano un **ESS**.
- **D.** La password non ha niente a che fare con gli identificativi.

Rileggi [49.6](#l49_6).

<a id="s-v-l49-06"></a>
### Soluzione V-L49-06

**1–b, 2–a, 3–c.** Wi-Fi 5 lavora solo a 5 GHz; Wi-Fi 4 a 2,4 e 5; Wi-Fi 6E aggiunge i 6 GHz. Rileggi [49.8](#l49_8).

<a id="s-v-l49-07"></a>
### Soluzione V-L49-07

È l'**assorbimento**: i corpi delle persone, fatti in gran parte d'acqua, assorbono l'onda. Da −58 a −66 dBm sono **8 dB** in meno: circa 3 + 3 + 2, cioè fra 4 e 8 volte meno potenza, più vicino a **6 volte**. (Valore esatto: 10^0,8 ≈ 6,3.) Rileggi [49.3](#l49_3).

<a id="s-v-l49-08"></a>
### Soluzione V-L49-08

Perché una radio **non può ascoltare mentre trasmette**: la sua stessa trasmissione copre tutto il resto, quindi non si accorgerebbe di una collisione mentre avviene. Il Wi-Fi allora cerca di **evitarle**: ascolta, aspetta un tempo casuale, trasmette, e usa l'**ACK** per sapere se il frame è arrivato; senza ACK ritrasmette. Rileggi [49.7](#l49_7).

<a id="s-v-l49-09"></a>
### Soluzione V-L49-09

**Risposta corretta: D.**

- **A.** È quello che fa uno **switch**, che impara i MAC.
- **B.** L'hub non sa che cosa sia un router.
- **C.** Scartare un destinatario sconosciuto non lo fa né l'hub né lo switch (che inonda).
- **D.** Corretta: l'hub ripete i bit su tutte le porte, come il Wi-Fi su un canale, dove tutti sentono tutto.

Rileggi [12.5 in L12](L12_switch.md#l12_5).

<a id="s-v-l49-10"></a>
### Soluzione V-L49-10

**Risposta corretta: C.**

- **A.** Multicast lo dice l'**ultimo** bit del primo byte: `02` = `00000010`, ultimo bit 0, quindi unicast.
- **B.** Universale avrebbe il penultimo bit a 0.
- **C.** Corretta: seconda cifra **2** → bit U/L a 1, indirizzo locale. Molti AP usano indirizzi locali per i BSSID dei loro SSID aggiuntivi.
- **D.** Il broadcast è `ff:ff:ff:ff:ff:ff`.

Rileggi [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

<a id="s-v-l49-11"></a>
### Soluzione V-L49-11

Throughput circa **200 Mbit/s**. 500 MB = 500 × 8 = **4000 Mbit**. 4000 ÷ 200 = **20 secondi** circa. L'errore tipico è dimenticare il × 8 fra byte e bit. Rileggi [6.6 in L06](L06_velocita_e_misure.md#l06_6).

<a id="s-v-l49-12"></a>
### Soluzione V-L49-12

Il problema è **locale** e riguarda il **collegamento senza fili** del portatile: il cablato è pulito. Si misurano per primi **segnale (RSSI) e rumore**, quindi l'**SNR**, nel punto in cui sta il portatile, e si guarda su quale canale e banda lavora. Tempi che ballano e perdite sono il segno di ritrasmissioni e attese di CSMA/CA (49.7). Rileggi [21.7 in L21](L21_icmp_ping_traceroute.md#l21_7).

---

<a id="l49_k"></a>
## 49.14 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L49-01 | Lunghezza d'onda a 2,4 e a 5 GHz? | Circa 12,5 cm e 6 cm |
| K-L49-02 | Regola del 3 e del 10? | +3 dB = ×2, +10 dB = ×10 (e il contrario con il meno) |
| K-L49-03 | 0 dBm, 20 dBm, 30 dBm? | 1 mW, 100 mW, 1 W |
| K-L49-04 | Come si calcola l'SNR? | Segnale (dBm) − rumore (dBm) |
| K-L49-05 | Soglie per voce e video? | RSSI almeno −67 dBm, SNR almeno 25 dB |
| K-L49-06 | Canali non sovrapposti a 2,4 GHz? | 1, 6, 11 (a 20 MHz) |
| K-L49-07 | SSID, BSSID, BSS, ESS? | Nome; MAC della radio per quell'SSID; AP e suoi client; più AP con lo stesso SSID |
| K-L49-08 | Passi di CSMA/CA? | Ascolta, attesa casuale, trasmetti, ACK (senza ACK ritrasmetti) |
| K-L49-09 | 802.11n, ac, ax, be? | Wi-Fi 4, 5, 6 (6E a 6 GHz), 7 |
| K-L49-10 | Tre famiglie di interferenza? | Co-canale, canale adiacente, non Wi-Fi (microonde, Bluetooth, radar) |

---

<a id="l49_f"></a>
## Fonti della lezione

- IEEE, *IEEE Std 802.11-2024* (sostituisce la 802.11-2020 e le sue modifiche, compresa la 802.11ax): livello fisico, canali a 2,4 e 5 GHz, accesso al mezzo con CSMA/CA (DCF), BSS, ESS e BSSID.
- IEEE, *IEEE Std 802.11ax-2021* (confluito nella 802.11-2024) e *IEEE Std 802.11be-2024* (approvato il 26/9/2024, pubblicato il 22/7/2025).
- Wi-Fi Alliance, annunci della nuova nomenclatura (3 ottobre 2018) e dei programmi di certificazione Wi-Fi 6 (16 settembre 2019), Wi-Fi 6E (7 gennaio 2021) e Wi-Fi 7 (8 gennaio 2024).
- ETSI EN 300 328 V2.2.2, 2019 (2,4 GHz, 100 mW EIRP) ed ETSI EN 301 893 V2.2.1, 2024 (5 GHz, DFS); Decisione di esecuzione (UE) 2022/179, modificata dalla 2022/2307 (5 GHz); Decisione di esecuzione (UE) 2021/1067, modificata dalle 2024/3157 e 2025/913 (banda 5.945–6.425 MHz; uso interno a 200 mW e bassissima potenza a 25 mW). Parere RSPG25-031 (novembre 2025) sulla parte alta della banda a 6 GHz: proposta di dare priorità alle reti mobili da 6.585 a 7.125 MHz e di decidere su 6.425–6.585 MHz dopo la conferenza mondiale WRC-27; situazione **in evoluzione**.
- Cisco, *Voice Over Wireless LAN Troubleshooting Guide*, capitolo sulla copertura radio, e *Understand Site Survey Guidelines for WLAN Deployment*, documento 116057 (soglie −67 dBm e SNR 25 dB).
- Cisco, *Enterprise Mobility 3.0 Design Guide*, WLAN Radio Frequency Design Considerations (canali a 2,4 GHz per paese), https://www.cisco.com/en/US/docs/solutions/Enterprise/Mobility/emob30dg/RFDesign.html.
- Cisco, *The WiFi buffet: a high level guide to WiFi*, 2026 (Wi-Fi 7: 46 Gbit/s, 320 MHz, 16 flussi), https://www.cisco.com/c/dam/en_us/training-events/events/engage-tech-days/2026/nyc/the-wifi-buffet-a-high-level-guide-to-wifi.pdf.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivi 1.5.a, 1.5.b, 1.5.d.

Le perdite dei materiali (T-L49-02) e le soglie di T-L49-04 sono valori indicativi, diffusi nelle guide di progetto: cambiano con l'ambiente e la frequenza. I numeri del sopralluogo sono ricostruiti a scopo didattico. Lo studio di architetti di CT-L49-01 è inventato. Le velocità massime di T-L49-07 sono teoriche; i 46 Gbit/s di Wi-Fi 7 sono calcolati con canali da 320 MHz e 16 flussi.

---

[← Lezione 48 · Gestire configurazioni e software](L48_configurazioni_software.md) · [Indice](../README.md#indice) · [Lezione 50 · Architetture wireless →](L50_architetture_wireless.md)
