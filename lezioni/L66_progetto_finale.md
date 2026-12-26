<a id="l66"></a>
# Lezione 66 · Progetto finale: terza sede

*Parte X · Mettere tutto insieme*

| | |
| --- | --- |
| **Durata** | Circa sei ore, laboratorio compreso, in **cinque sedute**. Non farla in un giorno solo: il calendario è in 66.1, e fra una seduta e l'altra trovi una pausa. |
| **Ti serve** | Quaderno (molto), calcolatrice e Packet Tracer per il laboratorio 66.12. |
| **Prima di questa lezione** | Le Parti I–IX. Non devi ricordare tutto: ogni tappa dice quali sezioni rileggere. Le più usate sono [L17 VLSM](L17_subnetting_3.md), [L36 Inter-VLAN](L36_inter_vlan.md), [L39 OSPF](L39_ospf.md), [L56 ACL estese](L56_acl_estese.md) e [L59 VPN](L59_vpn_ipsec.md). |
| **Esame CCNA v2.0** | Nessun obiettivo nuovo: qui si usano insieme quelli già studiati, da 1.3 (subnetting) a 4.5 (VPN). La progettazione in sé va **oltre** l'esame, ma è il ripasso più completo che puoi fare. |

**Alla fine di questa lezione saprai:**

1. trasformare una conversazione in un elenco di **requisiti** e **vincoli** misurabili;
2. costruire un piano di VLAN, indirizzi IPv4 e prefissi IPv6 per una sede nuova, senza sovrapporti a quelle esistenti;
3. scegliere il collegamento fra le sedi e **motivare** la scelta, comprese le alternative scartate;
4. scrivere le configurazioni di un router e di uno switch coerenti con il piano;
5. adattare la sede **vecchia** all'arrivo di quella nuova;
6. scrivere ed eseguire un **piano di collaudo** con prove che devono riuscire, prove che devono fallire e guasti provocati.

---

<a id="l66_1"></a>
## 66.1 Il problema di oggi: un foglio bianco

Lunedì 28 febbraio 2028, ufficio di Marta. Sulla scrivania c'è la piantina di un locale.

> «Ti ricordi il punto vendita di gomme di cui parlavo? Si fa. Il locale in fondo alla nostra città non andava bene; quello giusto l'ho trovato nella città vicina, a quaranta chilometri. Si chiamerà **Rossi Gomme**. Dal 15 aprile finisce l'obbligo delle gomme invernali e tutti corrono a cambiarle. Io voglio essere aperta **prima**: sabato 8 aprile.»

Accanto a lei c'è **Nadia**, che dirigerà il negozio. Il tecnico, invece, resta in piedi vicino alla porta. Ti aspetti che apra il portatile, come sempre. Non lo fa.

«Questa la progetti tu», ti dice. «Io leggo, faccio domande, e il giorno del collaudo vengo con te. Ma il foglio bianco è tuo.»

Finora ogni lezione ti ha dato la soluzione a un problema già circoscritto. Un progetto è diverso in tre cose: nessuno ti dice **quali** strumenti servono, le scelte si influenzano a vicenda, e di soluzioni accettabili ce n'è **più di una**.

### Le cinque sedute

| Seduta | Paragrafi | Che cosa produci sul quaderno | Tempo |
| --- | --- | --- | --- |
| 1 | 66.1–66.4 | requisiti, vincoli, piano IPv4 | 75 min |
| 2 | 66.5–66.8 | IPv6, cablaggio, collegamento, servizi | 80 min |
| 3 | 66.9–66.10 | matrice degli accessi e configurazioni | 90 min |
| 4 | 66.11–66.12 | foglio di collaudo e laboratorio | 90 min |
| 5 | 66.13–66.16 | ripasso e verifica | 35 min |

### Come si usa questa lezione

Il lavoro è diviso in **nove tappe**. Ogni tappa ha lo stesso formato:

1. il **requisito**: che cosa devi decidere, e dove rileggere;
2. la **tua proposta**: uno schema da copiare e riempire **sul quaderno**;
3. i **criteri di autocontrollo**: domande a cui rispondere prima di guardare la soluzione;
4. la **soluzione di riferimento**, con le alternative accettabili e quelle che non lo sono.

Se la tua proposta è diversa dalla nostra ma supera i criteri, è una buona proposta: tienila nel quaderno. Per le tappe successive, però, prosegui con la soluzione di riferimento, perché gli indirizzi dei paragrafi seguenti si appoggiano a quella.

<a id="l66_p"></a>
### Prova a indovinare

<a id="p-l66-01"></a>
**Prova a indovinare · P-L66-01** · *previsione*

Fra queste decisioni, quale sarà la più **scomoda da cambiare** fra un anno, a negozio aperto?

- **A.** La password del Wi-Fi dei clienti.
- **B.** Il nome dello switch.
- **C.** La posizione di una riga in un'ACL.
- **D.** Il piano degli indirizzi.

<a id="p-l66-02"></a>
**Prova a indovinare · P-L66-02** · *previsione*

Un sabato mattina il collegamento fra Rossi Gomme e l'officina si interrompe, mentre la linea Internet del negozio funziona. In un progetto **ben fatto**, che cosa succede in negozio?

- **A.** Si ferma tutto: gli indirizzi li distribuisce l'officina.
- **B.** Il gestionale non risponde, ma i PC hanno il loro indirizzo e Internet funziona.
- **C.** Funziona tutto, gestionale compreso.
- **D.** Funziona solo il Wi-Fi dei clienti.

Le risposte arriveranno nei paragrafi 66.4 e 66.8.

<a id="l66_r"></a>
### Cosa ti serve già sapere

<a id="r-l66-01"></a>
**Controllo lampo · R-L66-01**

In un piano VLSM, da quale rete si comincia, e perché?

<details>
<summary>Riscontro</summary>

Dalla **più grande**, poi in ordine decrescente: così ogni blocco cade su un confine valido per la sua misura e non restano buchi inutilizzabili. Rileggi [17.2 in L17](L17_subnetting_3.md#l17_2).

</details>

<a id="r-l66-02"></a>
**Controllo lampo · R-L66-02**

GRE e IPsec: chi dei due trasporta il multicast, e chi dei due cifra?

<details>
<summary>Riscontro</summary>

**GRE** avvolge quasi qualunque cosa, multicast compreso, ma non cifra. **IPsec** cifra e protegge. Insieme (*GRE over IPsec*) fanno entrambe le cose. Rileggi [59.6 in L59](L59_vpn_ipsec.md#l59_6).

</details>

<a id="r-l66-03"></a>
**Controllo lampo · R-L66-03**

Un router con una sola porta verso lo switch deve fare da gateway per sei VLAN. Come si chiama la soluzione, e che cosa si scrive su ogni sottointerfaccia **prima** dell'indirizzo IP?

<details>
<summary>Riscontro</summary>

**Router-on-a-stick**. Prima dell'indirizzo si scrive `encapsulation dot1Q` con il numero della VLAN. Rileggi [36.3 in L36](L36_inter_vlan.md#l36_3).

</details>

---

<a id="l66_2"></a>
## 66.2 Requisiti, vincoli, soluzioni

Tre parole da tenere separate, perché nella conversazione arrivano mescolate.

- Un **requisito** è ciò che la rete deve permettere. «I clienti in attesa navigano dal telefono.»
- Un **vincolo** è un limite che non hai scelto tu. «Si apre l'8 aprile.»
- Una **soluzione** è un modo di soddisfare il requisito. «Mettiamo una rete Wi-Fi con la password sul cartello.»

Chi ti parla spesso ti porta direttamente una soluzione. Il cugino di Marta, informato della novità, ha già mandato un messaggio: «Basta aprire una porta del router dell'officina e il gestionale si vede da Internet». Non è un requisito. Il requisito nascosto dietro la frase è «Nadia deve usare il gestionale dal negozio», e i modi di ottenerlo sono tanti. Quando ricevi una soluzione, chiedi: **a che cosa serve?**

### La conversazione

Ecco quello che vi siete detti, quasi parola per parola. Leggila con la penna in mano.

> **Tu:** «Chi lavora in negozio, e con che cosa?»
>
> **Nadia:** «Al banco e nell'ufficietto dietro siamo in cinque, ognuno con un PC, più una stampante. In magazzino due ragazzi con i palmari e una stampante di etichette, come quella di Giorgio. In montaggio ci sono l'equilibratrice e l'assetto ruote, che si collegano con il cavo, e tre tablet.»
>
> **Tu:** «Fra tre anni?»
>
> **Marta:** «Se va bene, il doppio delle persone. Non il triplo: il locale è quello.»
>
> **Tu:** «E i clienti?»
>
> **Nadia:** «In aprile e in novembre c'è la fila. Nelle giornate peggiori una cinquantina di persone in sala, tutte con il telefono in mano e qualcuna anche con il portatile. Il Wi-Fi ci vuole.»
>
> **Marta:** «Ma non devono vedere i miei dati. Come di là.»
>
> **Tu:** «Che cosa deve per forza funzionare?»
>
> **Nadia:** «Il gestionale. Senza gestionale non so che gomme ho in casa. E i pagamenti con la carta: il lettore è attaccato al PC della cassa e passa da Internet.»
>
> **Marta:** «Io poi vorrei vedere le telecamere del negozio dal mio ufficio. Quattro, per ora. Il venditore dice di prevederne otto.»
>
> **Tu:** «I telefoni?»
>
> **Nadia:** «Useremo i cellulari. Forse un giorno un centralino, adesso no.»
>
> **Marta:** «Due cose. Primo: la spesa. All'officina abbiamo due router e tre switch; qui **uno e uno**, e se si rompe qualcosa me ne assumo il rischio. Secondo: là dentro non c'è nessuno che capisca di reti. Se c'è un problema, lo dovete poter guardare da qui.»
>
> **Il tecnico**, dalla porta: «Il provider del posto ci mette tre settimane ad attivare una linea Internet con un indirizzo pubblico fisso. Per un collegamento diretto come quello della carrozzeria chiede tre mesi. E R1 ha tre porte, tutte occupate.»

<a id="q-l66-01"></a>
**Ferma e prova · Q-L66-01** · *scelta singola*

Quale di queste frasi è un **requisito**, e non un vincolo o una soluzione già confezionata?

- **A.** «Il provider attiva un collegamento diretto in tre mesi.»
- **B.** «Apriamo una porta del router verso il gestionale.»
- **C.** «Marta deve poter vedere le telecamere del negozio dal suo ufficio.»
- **D.** «In negozio ci saranno un solo router e un solo switch.»

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** È un vincolo: un limite di tempo che non dipende da te.
- **B.** È una soluzione, e pessima: espone il gestionale a tutta Internet. Il requisito dietro è «usare il gestionale dal negozio».
- **C.** Corretta: dice che cosa deve essere possibile, a chi e da dove, senza dire come.
- **D.** È un vincolo: lo ha deciso Marta per contenere la spesa, accettandone il rischio.

</details>

---

<a id="l66_3"></a>
## 66.3 Tappa 1: dalla conversazione ai requisiti

<a id="ct-l66-01"></a>
**Caso tuo · CT-L66-01** · Tappa 1, requisiti e vincoli

**Requisito della tappa.** Trasforma il dialogo di 66.2 in un elenco che un'altra persona possa usare senza aver partecipato alla riunione.

**La tua proposta.** Copia lo schema e riempilo. Punta a 8–10 requisiti e 5–6 vincoli.

| N. | Requisito | Quanto / chi | Come verifico che è soddisfatto |
| --- | --- | --- | --- |
| R1 | … | … | … |

| N. | Vincolo | Conseguenza possibile sul progetto |
| --- | --- | --- |
| V1 | … | … |

**Criteri di autocontrollo.**

1. Ogni requisito ha un **numero** o un **nome** (quante persone, quale servizio)? «Wi-Fi veloce» non è verificabile.
2. Per ogni requisito sai descrivere una **prova** che dica sì o no?
3. Hai scritto anche ciò che **non** si fa adesso?
4. Hai trovato il requisito nascosto nella frase di Marta «lo dovete poter guardare da qui»?

<details>
<summary>Soluzione</summary>

| N. | Requisito | Quanto / chi | Prova |
| --- | --- | --- | --- |
| R1 | Banco e ufficio usano gestionale, stampante e Internet | 5 PC e 1 stampante oggi; 10 PC in tre anni | da un PC del banco si apre il gestionale e si stampa |
| R2 | Il magazzino usa il gestionale da palmare; le etichette partono dal gestionale | 2 palmari e 1 etichettatrice; fino a circa 8 dispositivi | un palmare apre il gestionale, un'etichetta esce |
| R3 | Il montaggio usa macchine cablate e tablet | 2 macchine e 3 tablet; fino a circa 10 | un tablet apre il gestionale |
| R4 | Wi-Fi per i clienti | 50 persone nelle ore peggiori | un telefono naviga |
| R5 | I clienti non raggiungono nessuna rete interna, di nessuna sede | — | le prove verso l'interno **falliscono** |
| R6 | Telecamere registrate in negozio, visibili a Nadia e a Marta | 4 oggi, 8 previste, 1 registratore (NVR) | Marta apre le immagini dall'officina |
| R7 | Pagamenti e Internet funzionano anche se l'officina è irraggiungibile | tutti | si stacca il collegamento fra le sedi e si naviga |
| R8 | Gli apparati si gestiscono dall'officina | tecnico e tu | SSH, log e allarmi arrivano dall'altra sede |
| R9 | Nessuno da Internet entra negli apparati o nel gestionale | — | tentativi dall'esterno **falliti** |

| N. | Vincolo | Conseguenza |
| --- | --- | --- |
| V1 | Apertura sabato 8 aprile | niente collegamento diretto del provider (tre mesi): serve una linea Internet (tre settimane) |
| V2 | R1 non ha porte libere | il nuovo collegamento deve passare dalla sua porta Internet |
| V3 | Un router e uno switch | nessuna ridondanza in sede: rischio **accettato da Marta**, da scrivere |
| V4 | Nessun esperto sul posto | gestione a distanza, etichette chiare, cavo console lasciato in armadio |
| V5 | Le reti esistenti non si toccano | gli indirizzi nuovi non devono sovrapporsi a `192.168.10.0/24` e `192.168.11.0/24` |

**Fuori dal progetto, per ora:** telefoni IP, secondo router, seconda linea Internet. Scriverlo evita la frase «ma io credevo che…» il giorno dell'apertura.

Puoi avere più o meno righe. Importante è che R5, R7 e R8 ci siano: nessuno li ha detti con parole tecniche.

**Non accettabile:** un elenco di apparati («switch da 24 porte, access point…»). È la risposta a una domanda che non hai ancora scritto.

</details>

> **Nel mondo reale · Il rischio si firma.** «Se si rompe il router, il negozio resta senza rete finché non arriva il ricambio.» Marta può accettarlo, perché l'attività è sua. Tu no: il tuo compito è **dirglielo prima** e scriverlo. Una riga nel documento di progetto, con la data, vale più di una discussione il giorno del guasto.

---

<a id="l66_4"></a>
## 66.4 Tappa 2: VLAN e piano IPv4

Marta e il tecnico hanno già fissato il blocco: `192.168.30.0/24`, tutto per Rossi Gomme. Un blocco intero per sede è un'abitudine preziosa: guardando il terzo numero di un indirizzo sai subito in quale città si trova, e un giorno potrai annunciare la sede con una riga sola.

Prima di dividere, un conto che trae in inganno molti.

<a id="es-l66-01"></a>
**Esempio svolto · ES-L66-01** · quanti indirizzi per 50 clienti?

1. **Le persone non sono dispositivi.** Cinquanta persone, «qualcuna anche con il portatile»: stimiamo un dispositivo e mezzo a testa. 50 × 1,5 = **75** dispositivi.
2. **Gli indirizzi non si liberano subito.** Chi esce dal negozio non restituisce il prestito (L43): l'indirizzo resta occupato fino alla scadenza. Con un lease di 8 ore, chi è passato al mattino occupa ancora un posto a mezzogiorno.
3. **Le misure disponibili.** Una `/26` ha 62 indirizzi utilizzabili: non bastano già per i 75 dispositivi presenti. Una `/25` ne ha 126.
4. **Scelta:** `/25`, e un lease **breve**, di 2 ore, così gli indirizzi tornano in circolo.

**Il ragionamento in breve:** conta i dispositivi, aggiungi chi è appena uscito, poi scegli la misura. E agisci anche sulla durata del prestito, non solo sulla maschera.

<a id="ct-l66-02"></a>
**Caso tuo · CT-L66-02** · Tappa 2, VLAN e VLSM

**Requisito della tappa.** Dividi `192.168.30.0/24` fra le reti che servono. Rileggi [17.2](L17_subnetting_3.md#l17_2) per il metodo e [27.2](L27_vlan.md#l27_2) per le VLAN.

**La tua proposta.**

| VLAN | Nome | Host oggi | Host previsti | Rete e maschera | Gateway | Ultimo host |
| --- | --- | --- | --- | --- | --- | --- |
| … | … | … | … | … | … | … |

Decidi anche: quali numeri di VLAN usi? Dove metti gli indirizzi fissi? Che cosa lasci libero?

**Criteri di autocontrollo.**

1. Ogni rete comincia su un multiplo della propria dimensione?
2. Nessuna rete si sovrappone a un'altra, né a quelle dell'officina e della carrozzeria?
3. Nel conto degli host hai messo anche il **gateway**?
4. La rete di gestione ha spazio per crescere? All'officina la `/28` della VLAN 99 è **piena**: 14 indirizzi, 14 assegnati.
5. Gli stessi numeri di VLAN significano la stessa cosa in tutte le sedi?

<details>
<summary>Soluzione</summary>

| VLAN | Nome | Previsti (gateway compreso) | Rete | Maschera | Gateway | Ultimo host |
| --- | --- | --- | --- | --- | --- | --- |
| 40 | OSPITI | oltre 75 | `192.168.30.0/25` | 255.255.255.128 | .1 | .126 |
| 99 | GESTIONE | circa 10 | `192.168.30.128/27` | 255.255.255.224 | .129 | .158 |
| 10 | BANCO | 12 | `192.168.30.160/28` | 255.255.255.240 | .161 | .174 |
| 20 | MAGAZZINO | 9 | `192.168.30.176/28` | 255.255.255.240 | .177 | .190 |
| 30 | MONTAGGIO | 11 | `192.168.30.192/28` | 255.255.255.240 | .193 | .206 |
| 60 | TELECAMERE | 10 | `192.168.30.208/28` | 255.255.255.240 | .209 | .222 |
| (50) | VOCE, **riservata** | — | `192.168.30.224/28` | 255.255.255.240 | (.225) | (.238) |
| — | libera | — | `192.168.30.240/28` | 255.255.255.240 | — | — |

In più, senza rete IP: VLAN **999 NATIVA** e **998 PARCHEGGIO**, come nelle altre sedi.

**Perché così**

- **Stessi numeri, stesso significato.** La VLAN 20 è il magazzino in ogni sede. Sono domini di broadcast separati: fra le due città c'è un router, non un trunk, quindi i numeri uguali non si toccano. Chi legge una configurazione, però, capisce subito.
- **Gestione /27.** È l'unica rete più larga del necessario, ed è voluto: in officina quella `/28` è finita. Qui arriveranno altri access point, forse un secondo switch.
- **Banco /28.** Dieci PC, la stampante e il gateway fanno 12 su 14. Regge la crescita detta da Marta. Se un giorno si superasse, la `/28` libera in fondo non è contigua: andrebbe rifatto il piano. È un limite, e lo scriviamo.
- **Voce riservata, non configurata.** La VLAN 50 non si crea. Nel piano c'è scritto a chi spetta quel blocco.

**Gli indirizzi fissi**, sempre all'inizio della rete, subito dopo il gateway:

| Rete | Dispositivo | Indirizzo |
| --- | --- | --- |
| BANCO | stampante | .162 |
| MAGAZZINO | etichettatrice | .178 |
| MONTAGGIO | equilibratrice, assetto ruote | .194, .195 |
| TELECAMERE | NVR; telecamere | .210; .211–.214 (fino a .218) |
| GESTIONE | `R-GOMME`, `SW-GOMME` | .129, .130 |
| GESTIONE | (futuri switch) | .131–.133 |
| GESTIONE | `AP-GOMME1`, `AP-GOMME2` | .134, .135 |
| GESTIONE | portatile di servizio | .140 |

**Alternative accettabili:** ordine diverso dei quattro `/28`; gestione `/28` con una riserva contigua; ospiti in un blocco tutto loro, per esempio `192.168.31.0/24`, tenendo la `/24` per il lavoro (più spazio, ma la sede occupa due blocchi `/24`; essendo contigui, si possono ancora annunciare con una riga sola, `192.168.30.0/23`).

**Non accettabili:** ospiti in una `/26` (62 posti per 75 dispositivi); una sola rete `/24` per tutti (viola R5); riusare `192.168.11.0/24` perché «è quasi vuota» (contiene VOCE e TELECAMERE dell'officina); `192.168.30.0/25` a una rete piccola e gli ospiti spezzati in due blocchi.

</details>

Ecco la risposta a **P-L66-01**: è la **D**. Cambiare la password del Wi-Fi (A) è lavoro di un minuto, e all'officina si fa ogni mese. Il nome dello switch (B) si cambia con un comando. Una riga di ACL (C) si sposta con i numeri di sequenza. Gli indirizzi (D), invece, stanno dappertutto: nei gateway, nei pool, nelle ACL, nel routing delle altre sedi, nelle stampanti configurate a mano. Per questo il piano si fa per primo e con più calma.

<a id="q-l66-02"></a>
**Ferma e prova · Q-L66-02** · *scelta multipla (più risposte giuste)*

Un collega propone di assegnare a una nuova VLAN di Rossi Gomme uno di questi blocchi. Quali sono **validi come rete** e **liberi** nel piano di riferimento?

- **A.** `192.168.30.240/28`
- **B.** `192.168.30.232/28`
- **C.** `192.168.30.248/29`
- **D.** `192.168.30.192/27`
- **E.** `192.168.30.240/29`

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, E.**

- **A.** Corretta: è il blocco lasciato libero, da .240 a .255.
- **B.** 232 non è multiplo di 16: non è l'indirizzo di una `/28`.
- **C.** Corretta: è la seconda metà del blocco libero, e 248 è multiplo di 8.
- **D.** È una rete valida, ma copre da .192 a .223, cioè MONTAGGIO e TELECAMERE.
- **E.** Corretta: è la prima metà del blocco libero.

</details>

> **Fine della seduta 1.** Hai requisiti, vincoli e piano IPv4. Alla ripresa, senza guardare: quale requisito obbliga a separare gli ospiti? Perché la loro rete è una `/25`?

---

<a id="l66_5"></a>
## 66.5 Tappa 3: i prefissi IPv6

Il provider dell'officina ha delegato a Marta il blocco `2001:db8:4f2a:1000::/56` ([19.2 in L19](L19_ipv6_prefissi.md#l19_2)): 256 reti `/64`, da `1000` a `10ff`. Quelle già usate sono:

| Prefisso `/64` | Dove |
| --- | --- |
| `…:1010::`, `…:1020::`, `…:1030::`, `…:1040::` | officina: UFFICIO, OFFICINA, MAGAZZINO, OSPITI |
| `…:1050::`, `…:1070::` | officina: GESTIONE, VOCE |
| `…:1060::` | carrozzeria |
| `…:10f0::` | collegamento officina–carrozzeria |

<a id="ct-l66-03"></a>
**Caso tuo · CT-L66-03** · Tappa 3, piano IPv6

**Requisito della tappa.** Scegli i prefissi per Rossi Gomme. In questa tappa non serve contare gli host: serve **ordine**.

**La tua proposta.** Scrivi: il blocco riservato alla sede; il `/64` di ogni VLAN che avrà IPv6; quali VLAN restano senza, e perché; un `/64` per il collegamento fra le sedi.

**Criteri di autocontrollo.**

1. Tutti i prefissi stanno dentro `2001:db8:4f2a:1000::/56`?
2. Nessuno è già usato?
3. Il blocco della sede è **unico e contiguo**, così che una riga sola possa rappresentarlo?
4. Hai pensato a chi risponde agli indirizzi del `/56`? Il provider dell'**officina** li instrada verso R1, non verso la città vicina.

<details>
<summary>Soluzione</summary>

Alla sede va un **/60**: `2001:db8:4f2a:10a0::/60`, cioè 16 reti, da `10a0` a `10af`. L'ultima cifra richiama la VLAN.

| VLAN | Prefisso | Gateway | Note |
| --- | --- | --- | --- |
| 10 BANCO | `2001:db8:4f2a:10a1::/64` | `::1`, `fe80::1` | attivo |
| 20 MAGAZZINO | `2001:db8:4f2a:10a2::/64` | `::1`, `fe80::1` | attivo |
| 30 MONTAGGIO | `2001:db8:4f2a:10a3::/64` | `::1`, `fe80::1` | attivo |
| 40 OSPITI | `2001:db8:4f2a:10a4::/64` | — | **riservato**, non configurato |
| 99 GESTIONE | `2001:db8:4f2a:10a9::/64` | `::1`, `fe80::1` | attivo |
| 60 TELECAMERE | nessuno | — | dispositivi locali, meno superficie da difendere |
| collegamento con R1 | `2001:db8:4f2a:10f1::/64` | R1 `::1`, R-GOMME `::2` | accanto a `10f0` |

Controllo: `10a0` in cifre binarie finisce con quattro zeri, quindi una `/60` può cominciare lì. Il blocco va da `10a0` a `10af`; nessuno dei prefissi usati (`1010`–`1070`, `10f0`) ci cade dentro. `10f1` sta nel `/56`, ma fuori dal `/60`: è un collegamento, non una LAN del negozio.

**Il punto delicato: da dove esce il traffico IPv6.** Quel `/56` appartiene alla linea dell'officina. Se un PC del negozio esce su Internet con un indirizzo `10a1`, la risposta torna **all'officina**. Quindi l'IPv6 del negozio passa dal collegamento fra le sedi ed esce da R1; l'IPv4, che viene tradotto in loco, esce dalla linea del negozio. Se il collegamento cade, l'IPv6 verso Internet si ferma, e i programmi ripiegano su IPv4. Gli ospiti, il gruppo più numeroso, restano senza IPv6 proprio per non caricare quella strada.

**Alternative accettabili:** chiedere al provider della nuova città un prefisso **suo** e uscire in loco anche con IPv6 (più pulito; costa un secondo piano e filtri propri); partire solo con IPv4 e tenere il `/60` riservato, scrivendolo nel documento.

**Non accettabili:** prefissi presi a caso (`1011`, `1035`…), che non si riassumono; `fd00::/8` «perché è come il 192.168» senza un motivo; una `/64` divisa fra più VLAN (SLAAC non funzionerebbe, L19).

</details>

---

<a id="l66_6"></a>
## 66.6 Tappa 4: apparati e cablaggio

Da qui la sede comincia ad avere una forma.

<a id="ct-l66-04"></a>
**Caso tuo · CT-L66-04** · Tappa 4, topologia e porte

**Requisito della tappa.** Disegna la sede: apparati, porte, cavi, tipo di ogni porta. Poi controlla il **PoE** ([29.5 in L29](L29_bordo_rete.md#l29_5)): quattro telecamere di classe 3 e due access point di classe 4.

**La tua proposta.**

| Porta dello switch | Collegata a | Accesso o trunk | VLAN | PoE |
| --- | --- | --- | --- | --- |
| … | … | … | … | … |

Budget PoE riservato: ____ W oggi, ____ W con otto telecamere.

**Criteri di autocontrollo.**

1. Ogni dispositivo della tappa 1 ha una porta o un access point?
2. Le porte avanzate hanno un destino? Bastano anche fra tre anni?
3. La porta verso ogni access point è di accesso o trunk? Dipende da come escono i dati del Wi-Fi: ci torni nella tappa 6.
4. Da dove si collega il tecnico quando viene di persona?

<details>
<summary>Soluzione</summary>

Un router `R-GOMME`, della stessa serie di R1; uno switch PoE+ a 24 porte `SW-GOMME`, uguale a `SW1-UFFICIO`; due access point. **Stessi modelli**, perché software, comandi e ricambi sono già conosciuti.

| Porta di `SW-GOMME` | Collegata a | Tipo | VLAN |
| --- | --- | --- | --- |
| Fa0/1–5 | PC del banco e dell'ufficio | accesso | 10 |
| Fa0/6 | stampante | accesso | 10 |
| Fa0/7, Fa0/8 | `AP-GOMME1` (sala), `AP-GOMME2` (montaggio e magazzino) | trunk | nativa 99; 10, 20, 30, 40 |
| Fa0/9 | etichettatrice | accesso | 20 |
| Fa0/11, Fa0/12 | equilibratrice, assetto ruote | accesso | 30 |
| Fa0/16 | NVR | accesso | 60 |
| Fa0/17–20 | telecamere | accesso | 60 |
| Fa0/22 | **porta di servizio** per il portatile (.140) | accesso, spenta | 998, riaperta in 99 quando serve |
| Fa0/24 | `R-GOMME` G0/0/1 | trunk | nativa 999; 10, 20, 30, 40, 60, 99 |
| Fa0/10, 13–15, 21, 23, Gi0/1–2 | nessuno | accesso, spente | 998 |

`R-GOMME` G0/0/0 va alla linea Internet; G0/0/2 resta libera (una seconda linea, un giorno).

(I nomi Fa0/x sono quelli di Packet Tracer; sullo switch reale le porte si chiamano `GigabitEthernet1/0/x`.)

**Le porte fra tre anni.** Oggi ne restano libere sei, più le due `Gi0`. Se arrivassero tutti e cinque i PC **e** tutte e quattro le telecamere in più, ne servirebbero nove: a quel punto ci vuole un secondo switch, e i suoi indirizzi (.131–.133) sono già nel piano. È un limite da scrivere.

**PoE riservato:** 4 × 15,4 W = 61,6 W; 2 × 30 W = 60 W; totale **121,6 W**. Con otto telecamere 183,2 W. Un budget da 370 W come quello di `SW1-UFFICIO` basta largamente.

**Alternative accettabili:** uno switch **multilayer** che instrada fra le VLAN al posto del router ([L36](L36_inter_vlan.md#l36)): più veloce fra VLAN, ma qui il traffico va quasi tutto verso l'officina o Internet, e le regole resterebbero divise fra due apparati. Tre access point, se il sopralluogo radio lo chiede (L49).

**Non accettabili:** uno switch non gestito «per risparmiare» (niente VLAN, niente R5); porte libere accese nella VLAN 10; un solo access point senza un sopralluogo, con cinquanta persone in una sala.

</details>

<a id="f-l66-01"></a>
**Figura 66.1**

![Schema di tre sedi. L'officina è collegata alla carrozzeria con una linea diretta e con un tunnel di riserva attraverso Internet, e a Rossi Gomme con un tunnel attraverso Internet. Le /30 dei collegamenti e la /27 della carrozzeria sono pezzi della rete 192.168.10.0/24.](../figure/L66/F-L66-01.svg)

La rete completa dopo l'arrivo di Rossi Gomme: tre sedi, il collegamento diretto con la carrozzeria, la sua riserva e il tunnel nuovo. Il blocco `192.168.10.0/24` è scritto accanto all'officina, ma non sta tutto lì: la `/27` della carrozzeria e le tre `/30` dei collegamenti ne sono pezzi.

---

<a id="l66_7"></a>
## 66.7 Tappa 5: il collegamento con l'officina

È la scelta più importante dopo gli indirizzi. Il gestionale sta in officina, dietro R1; il negozio è a quaranta chilometri.

<a id="ct-l66-05"></a>
**Caso tuo · CT-L66-05** · Tappa 5, strada fra le sedi e routing

**Requisito della tappa.** Decidi **su che cosa** viaggia il traffico fra le sedi, **come** i router imparano le strade, e **da dove** esce il traffico verso Internet. Rileggi [59.6 in L59](L59_vpn_ipsec.md#l59_6), [39.7 in L39](L39_ospf.md#l39_7) e [41.4 in L41](L41_ospfv3.md#l41_4).

**La tua proposta.**

| Decisione | Scelta | Motivo | Alternativa scartata, e perché |
| --- | --- | --- | --- |
| Mezzo | | | |
| Tipo di tunnel (se c'è) | | | |
| Rete del collegamento | | | |
| Routing IPv4 e IPv6 | | | |
| Uscita verso Internet | | | |

**Criteri di autocontrollo.**

1. La soluzione è pronta per l'8 aprile e non chiede una porta libera su R1?
2. I dati sono **cifrati**?
3. Se usi un protocollo di routing: i suoi messaggi multicast attraversano il tunnel? E IPv6?
4. Come fa `R-GOMME` a raggiungere l'indirizzo pubblico di R1? La risposta non deve essere «attraverso il tunnel».
5. Se il tunnel cade, dove va un pacchetto del banco diretto a `192.168.10.170`?

<details>
<summary>Soluzione</summary>

| Decisione | Scelta | Motivo |
| --- | --- | --- |
| Mezzo | linea Internet con IP fisso: `192.0.2.66/30`, gateway `192.0.2.65` | tre settimane invece di tre mesi; nessuna porta in più su R1 |
| Tunnel | **GRE over IPsec**, interfaccia `Tunnel2` sui due router, IKEv2 con gli stessi algoritmi di L59, chiave **diversa** da quella della carrozzeria | trasporta OSPF, OSPFv3 e IPv6, ed è cifrato |
| Rete del collegamento | `192.168.10.248/30`: R1 `.249`, R-GOMME `.250`; IPv6 `2001:db8:4f2a:10f1::/64` | era libera, accanto agli altri due collegamenti |
| Routing | **OSPFv2 e OSPFv3**, processo 1, area 0; router ID di R-GOMME `3.3.3.3` | le reti nuove si annunciano da sole, nelle due direzioni |
| Internet | IPv4 **in loco**, con una default statica; IPv6 attraverso R1 | i pagamenti non dipendono dall'officina (R7) |

Il router ID `3.3.3.3` era di `R3-LAB`, che vive solo in laboratorio: in produzione è libero.

**Perché non il tunnel VTI di L59?** Quello della carrozzeria è in modalità `ipsec ipv4`: porta solo IPv4, e per una riserva bastava. Qui il tunnel è la strada **principale** e deve portare anche IPv6. Con GRE una sola interfaccia fa tutto.

**La questione di L41.** «Il giorno della terza sede, le statiche IPv6 le riscriviamo tutte?» No: accendi OSPFv3 sulle interfacce nuove, e basta.

**Se il tunnel cade.** Senza le route OSPF, per `192.168.10.170` resterebbe la default: il pacchetto andrebbe al provider **in chiaro**, con un indirizzo privato dentro. Il provider lo butterebbe, ma non deve nemmeno arrivarci. Una riga lo impedisce:

```
ip route 192.168.0.0 255.255.0.0 Null0 250
```

`Null0` è un'interfaccia che non esiste: il cestino del router. Finché OSPF funziona vincono le sue route, più **specifiche** della `/16`. Quando spariscono, il traffico interno finisce nel cestino e non su Internet.

**E dall'altra parte?** Per R1 vale lo stesso ragionamento: a tunnel caduto, il traffico per `192.168.30.0/24` seguirebbe la sua default. Anche R1 riceve quindi una route di scarto, `ip route 192.168.30.0 255.255.255.0 Null0 250`, e una gemella per il `/60` IPv6. Quest'ultima evita anche un rimbalzo: il provider manda a R1 tutto il `/56`, e R1, senza una strada, gli rimanderebbe indietro i pacchetti per il negozio.

**Alternative accettabili:** collegamento punto-punto del provider, se ci fossero tre mesi e una porta (serve un modulo o uno switch davanti a R1); VTI per IPv4 e rinuncia a IPv6, dichiarata; **statiche** al posto di OSPF: con una sola strada funzionano, ma vanno scritte in tre router, e la carrozzeria non saprebbe niente da sola.

**Non accettabili:** aprire su R1 una porta verso il gestionale (il consiglio del cugino: viola R9); GRE **senza** IPsec (incapsulato, non cifrato); far passare tutta l'Internet del negozio dall'officina (viola R7); un trunk «virtuale» che unisca le VLAN delle due città in un solo dominio di broadcast.

</details>

<a id="f-l66-02"></a>
**Figura 66.2**

![R-GOMME consulta la tabella: le reti dell'officina vanno nel tunnel cifrato senza cambiare indirizzo, tutto il resto esce su Internet con l'indirizzo tradotto. Quando il tunnel è giù, il traffico per le reti private viene scartato.](../figure/L66/F-L66-02.svg)

Due pacchetti dallo stesso PC del banco: quello per il gestionale entra nel tunnel, quello per Internet esce tradotto dalla linea del negozio.

> **Sotto il cofano · Quanto pesano due buste.** Un pacchetto di 1400 byte riceve 4 byte di GRE, poi l'imbottitura e le intestazioni di ESP (con AES-CBC e SHA-256) e una nuova intestazione IP di 20 byte: in modalità trasporto il totale è **1468** byte, 1476 se in mezzo c'è un NAT. Sta nei 1500. Per questo il tunnel ha `ip mtu 1400`. La riga `ip tcp adjust-mss 1360` fa lo stesso per TCP: 1400 meno 20 di IP e 20 di TCP. Per IPv6, che ha un'intestazione di 40 byte, il valore è 1340.

<a id="q-l66-03"></a>
**Ferma e prova · Q-L66-03** · *lettura di un output*

Un collega, «per completezza», aggiunge a OSPF su R1 la rete della WAN: `network 198.51.100.36 0.0.0.3 area 0`. Dopo pochi secondi su R-GOMME compare, e si ripete ogni minuto:

```
%TUN-5-RECURDOWN: Tunnel2 temporarily disabled due to recursive routing
%LINEPROTO-5-UPDOWN: Line protocol on Interface Tunnel2, changed state to down
```

Che cosa è successo?

- **A.** R-GOMME raggiunge l'altro capo del tunnel passando **dal tunnel**.
- **B.** La chiave condivisa è scaduta, e IKE prova a rinegoziarla ogni minuto.
- **C.** I due router hanno lo stesso router ID, e OSPF abbatte il vicinato.
- **D.** L'MTU del tunnel è troppo alta, e i pacchetti grandi vanno persi.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta. R-GOMME ha imparato da OSPF la rete `198.51.100.36/30`, più specifica della default: per raggiungere R1 il router dovrebbe usare il tunnel, che per esistere deve raggiungere R1. IOS se ne accorge e spegne il tunnel; la route sparisce, il tunnel risale, e il giro ricomincia. Regola: **la rete esterna non si annuncia mai dentro il tunnel**. È la stessa trappola della route host di L59.
- **B.** Un problema di chiave non produrrebbe un messaggio di *recursive routing*.
- **C.** Con router ID uguali OSPF segnala un duplicato e il vicinato non si forma; il tunnel resta attivo.
- **D.** Un'MTU sbagliata fa perdere i pacchetti grandi o blocca OSPF in ExStart, ma non genera questo messaggio.

</details>

---

<a id="l66_8"></a>
## 66.8 Tappa 6: i servizi

Quattro servizi da mettere al loro posto: indirizzi, nomi, uscita verso Internet, Wi-Fi. Per ognuno la domanda è la stessa: **sta in negozio o in officina?** E che cosa succede quando il tunnel cade?

<a id="ct-l66-06"></a>
**Caso tuo · CT-L66-06** · Tappa 6, DHCP, DNS, NAT, Wi-Fi, ora e log

**Requisito della tappa.** Compila la tabella. Rileggi [43.5](L43_dhcpv4.md#l43_5) per i pool, [45.5](L45_nat.md#l45_5) per il PAT, [50.4](L50_architetture_wireless.md#l50_4) per FlexConnect.

| Servizio | Dove sta | Con il tunnel giù | Dettagli (pool, ACL, SSID…) |
| --- | --- | --- | --- |
| DHCP | | | |
| DNS | | | |
| NAT/PAT | | | |
| Wi-Fi | | | |
| NTP, syslog, SNMP, AAA | | | |

**Criteri di autocontrollo.**

1. I pool escludono tutti gli indirizzi fissi della tappa 2?
2. Quali VLAN **non** devono uscire su Internet?
3. Il traffico verso `192.168.10.170` viene tradotto? Deve esserlo?
4. I dati degli ospiti fanno il giro dall'officina, o escono in loco?

<details>
<summary>Soluzione</summary>

**DHCP: in negozio, su R-GOMME.** Un relay verso R1 funzionerebbe, ma con il tunnel giù nessun PC avrebbe più un indirizzo (viola R7).

| Pool | Esclusi | Prestati | Lease |
| --- | --- | --- | --- |
| BANCO | .161–.162 | .163–.174 (12) | 1 giorno |
| MAGAZZINO | .177–.178 | .179–.190 (12) | 1 giorno |
| MONTAGGIO | .193–.195 | .196–.206 (11) | 1 giorno |
| OSPITI | .1–.9 | .10–.126 (117) | 2 ore |

Gestione e telecamere hanno solo indirizzi fissi, quindi nessun pool.

**DNS: R-GOMME risponde ai suoi client**, conosce il nome `gestionale.officinarossi.example` e inoltra il resto a `203.0.113.53`, come R1 ([44.7 in L44](L44_dns.md#l44_7)). Prima si controlla che quel server accetti anche le domande della linea nuova: i DNS dei provider spesso rispondono solo ai propri clienti.

**NAT: PAT su G0/0/0**, per tutti tranne le **telecamere**, come in officina (L45). L'ACL 1 fa da selettore con tre righe: `192.168.30.0/25` (ospiti), `192.168.30.128/26` (gestione, banco, magazzino) e `192.168.30.192/28` (montaggio). Verso l'officina **non si traduce niente**: `Tunnel2` non è `ip nat outside`, quindi il NAT non lo riguarda.

**Wi-Fi: access point in FlexConnect**, governati da `WLC-OFFICINA` (`192.168.10.232`) attraverso il tunnel. I dati escono **in loco**, nella VLAN giusta: per questo le porte sono trunk, con nativa 99. Gli SSID sono gli stessi, `Rossi-Staff` e `Rossi-Clienti`: chi arriva dall'officina si collega senza fare niente. Con il tunnel giù il Wi-Fi dei clienti continua; i dipendenti già collegati restano collegati finché non scade la loro sessione, ma per i **nuovi** accessi a `Rossi-Staff` il controllo delle credenziali sta in officina e non risponde. Limite accettato: al banco i PC sono cablati.

**Gestione: in officina.** Ora da R1 (`192.168.10.237`), log, SNMP, TACACS+ e copie su `SRV-GESTIONE` (`192.168.10.234`). Sul router resta l'utente locale `emergenza`, per quando il tunnel è giù.

**Alternative accettabili:** access point gestiti dal cloud; un DNS pubblico per i soli ospiti; un piccolo server di log anche in negozio.

**Non accettabili:** DHCP solo in officina; AP in modalità *local*, con i dati degli ospiti che attraversano il tunnel, escono da R1 e consumano la linea dell'officina; tradurre gli indirizzi dentro il tunnel (i log del gestionale vedrebbero un solo indirizzo per tutto il negozio).

</details>

Ecco la risposta a **P-L66-02**: è la **B**. Il gestionale sta nell'altra sede, quindi la C è impossibile senza una copia locale. Ma indirizzi, nomi e uscita verso Internet li fornisce R-GOMME: la A descrive un progetto con il DHCP lontano, e la D dimentica che i PC del banco usano la stessa uscita dei clienti.

<a id="q-l66-04"></a>
**Ferma e prova · Q-L66-04** · *scelta singola*

Un'app sui PC del banco apre il gestionale e un sito esterno. Con quali indirizzi di **origine** arrivano i pacchetti al server del gestionale e al sito?

- **A.** `192.0.2.66` a tutti e due.
- **B.** `192.0.2.66` al gestionale, `198.51.100.37` al sito.
- **C.** `192.168.10.250` al gestionale, `192.0.2.66` al sito.
- **D.** L'indirizzo privato del PC al gestionale, `192.0.2.66` al sito.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il PAT agisce solo su ciò che esce da G0/0/0, non su ciò che entra nel tunnel.
- **B.** `198.51.100.37` è l'indirizzo di R1: l'IPv4 del negozio non esce da lì.
- **C.** `.250` è l'indirizzo del tunnel: chi instrada non sostituisce l'origine con il proprio indirizzo.
- **D.** Corretta: instradato senza traduzione verso l'officina, tradotto verso Internet.

</details>

> **Fine della seduta 2.** Metà strada: fermati, anche fino a domani. Alla ripresa, senza guardare: quale blocco ha Rossi Gomme? Quale rete usa il tunnel? Perché il DHCP sta in negozio? Che cosa fa la route verso `Null0`?

---

<a id="l66_9"></a>
## 66.9 Tappa 7: la sicurezza

<a id="ct-l66-07"></a>
**Caso tuo · CT-L66-07** · Tappa 7, chi può parlare con chi

**Requisito della tappa.** Prima una **matrice**: chi può raggiungere che cosa. Solo dopo le ACL. Poi le difese dello switch e degli apparati. Rileggi [56.5](L56_acl_estese.md#l56_5) e [56.7](L56_acl_estese.md#l56_7) per le ACL, [57.3](L57_port_security.md#l57_3), [58.6](L58_snooping_dai.md#l58_6) e [28.4](L28_trunk.md#l28_4) per lo switch.

**La tua proposta.** Riempi ogni casella con «sì», «no» o «solo…».

| Da \ verso | Gestionale | Reti interne | NVR | Internet |
| --- | --- | --- | --- | --- |
| BANCO | | | | |
| MAGAZZINO e MONTAGGIO | | | | |
| OSPITI | | | | |
| TELECAMERE | | | | |
| Internet | | | | — |

Poi elenca: le difese per le porte dei PC; quelle per le porte degli access point; chi può aprire una sessione SSH sugli apparati; che cosa va cambiato **in officina**.

**Criteri di autocontrollo.**

1. Le ACL in ingresso lasciano passare il **DHCP** e il **DNS** verso il router?
2. L'NVR può **rispondere** a Marta? Un'ACL guarda anche le risposte.
3. Gli ospiti dell'**officina** possono raggiungere la rete del **negozio**? Le loro regole sono state scritte quando `192.168.30.0/24` non esisteva.
4. IPv6 ha le sue ACL, o hai chiuso la porta e lasciato aperta la finestra?
5. Chi ha un indirizzo fisso, quindi non sta nel registro dello snooping, passa la DAI?

<details>
<summary>Soluzione</summary>

| Da \ verso | Gestionale | Reti interne | NVR | Internet |
| --- | --- | --- | --- | --- |
| BANCO | sì | sì | sì | sì |
| MAGAZZINO e MONTAGGIO | solo HTTPS | no | no | sì |
| OSPITI | no | no | no | sì |
| TELECAMERE | no | solo risposte a BANCO e all'ufficio di Marta | — | no |
| Internet | no | no | no | — |

**ACL su R-GOMME**, tutte in ingresso, vicino all'origine:

- `OSPITI-IN` su `.40`: DHCP; DNS verso il gateway; divieto verso i **tre blocchi privati interi**, che protegge anche le sedi che ancora non esistono; poi Internet.
- `PRODUZIONE-IN` su `.20` e `.30`: DHCP, DNS, HTTPS verso il gestionale, risposte dell'etichettatrice, divieto verso `192.168.0.0/16`, poi Internet. Ha una gemella per IPv6.
- `TELECAMERE-IN` su `.60`: risposte dell'NVR (`established`), ora dal gateway, nient'altro.
- `INTERNET-IN` su G0/0/0: nessuna connessione TCP **nuova** dall'esterno, niente DNS né SNMP verso il router, ESP solo da R1. È più severa dell'omonima ACL di R1 (L56), che nega solo SNMP. Il divieto sul DNS è importante: il router fa da server DNS, e senza filtro risponderebbe a **chiunque** su Internet.
- `INTERNET-IN-V6` su `Tunnel2`. In IPv6 non c'è il NAT: i PC del negozio hanno indirizzi globali, raggiungibili da Internet **passando da R1**, che in IPv6 non filtra ancora l'ingresso: quel filtro lo aggiungerai in [73.8](L73_sicurezza_avanzata.md#l73_8). L'ACL accetta OSPFv3, ICMPv6 e le reti di Marta; dal resto del mondo solo le risposte TCP e l'UDP verso le porte alte, quelle delle risposte.

**Switch.** Sulle porte dei PC: PortFast, BPDU guard, port security con *sticky*, snooping con un limite, RA guard. DAI sulle VLAN 10, 20 e 30, con un'ACL ARP per i quattro indirizzi fissi. CDP e LLDP spenti verso le telecamere. Le porte degli **access point** fanno eccezione: niente port security, perché dietro ci sono decine di MAC, e fidate per la DAI. Il registro lega infatti ogni dispositivo alla porta da cui ha chiesto l'indirizzo ([58.6](L58_snooping_dai.md#l58_6)): chi si sposta da un access point all'altro cambia porta, e i suoi ARP veri potrebbero essere scartati. Per lo snooping, invece, restano **non** fidate: da lì non deve rispondere nessun server DHCP.

**Gestione.** Solo SSH, solo dalla VLAN 99 dell'officina (`192.168.10.224/28`) e da quella del negozio (`192.168.30.128/27`); TACACS+ con riserva locale; chiave TACACS+ e password locali diverse da quelle dell'officina.

**In officina** (`OSPITI-IN`, `MAGAZZINO-IN`)**.** Su `R1-OFFICINA` **e** su `R2-OFFICINA` (le ACL devono essere identiche, L56) il magazzino e gli ospiti ricevono una riga in più: divieto verso `192.168.30.0/24`. Senza, il `permit` finale li lascerebbe entrare in negozio attraverso il tunnel. L'ACL IPv6 degli ospiti invece non cambia: vieta già tutto il `/56`, dove sta anche il blocco del negozio. E rileggendo le regole salta fuori una dimenticanza: anche R1 fa da server DNS (L44), ma la sua `INTERNET-IN` non filtra la porta 53. Si corregge adesso. Fra i lavori aperti si scrive invece un filtro IPv6 in ingresso sulla linea di R1: è materia di [L73](L73_sicurezza_avanzata.md#l73). `CARROZZERIA-IN` ([65.8](L65_troubleshooting.md#l65_8)) non cambia: tutto ciò che la LAN della carrozzeria manda al negozio passa dalla sua riga 10.

**Alternative accettabili:** filtrare anche il BANCO, ammettendo solo ciò che usa (più sicuro, più manutenzione); un firewall con stato al posto di `INTERNET-IN` (L73).

**Non accettabili:** «gli ospiti sono in un'altra VLAN, quindi sono isolati»: il router instrada fra le VLAN finché un'ACL non glielo vieta. Nemmeno accettabile: `permit ip any any` provvisorio su G0/0/0 «poi lo sistemiamo».

</details>

<a id="q-l66-05"></a>
**Ferma e prova · Q-L66-05** · *scelta singola*

Hai finito Rossi Gomme e non hai toccato le ACL dell'officina. Un cliente seduto in sala d'attesa **all'officina** (VLAN 40) prova ad aprire la stampante del negozio, `192.168.30.162`. Che cosa succede ai suoi pacchetti su R1? La sua ACL vieta `192.168.10.0 0.0.1.255` e poi permette tutto il resto.

- **A.** Vengono scartati dal `deny` implicito.
- **B.** Passano, ed entrano nel tunnel grazie alla route OSPF.
- **C.** Vengono scartati perché il tunnel non trasporta traffico degli ospiti.
- **D.** Escono su Internet tradotti, perché la destinazione non è in officina.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Il `permit` finale arriva prima del `deny` implicito.
- **B.** Corretta. `192.168.10.0 0.0.1.255` copre `192.168.10.0`–`192.168.11.255`; `192.168.30.162` è fuori. Aprire una sede nuova obbliga a **rileggere le regole di quelle vecchie**.
- **C.** Il tunnel porta tutto ciò che il routing gli manda: non sa chi è un ospite.
- **D.** R1 ha una route OSPF per `192.168.30.160/28`, più specifica della default: il pacchetto entra nel tunnel.

</details>

---

<a id="l66_10"></a>
## 66.10 Tappa 8: le configurazioni

<a id="ct-l66-08"></a>
**Caso tuo · CT-L66-08** · Tappa 8, dal progetto ai comandi

**Requisito della tappa.** Scrivi le configurazioni di `R-GOMME` e `SW-GOMME` e le **aggiunte** per l'officina. Fallo a blocchi, nell'ordine in cui li useresti: identità e accesso; interfacce; tunnel; routing; servizi; filtri; gestione.

**Dove ritrovare i modelli.** Quasi ogni blocco l'hai già scritto: cambiano nomi e numeri.

| Blocco | Modello da rileggere |
| --- | --- |
| nome, utenti, SSH | [25.7](L25_configurazione_base_ssh.md#l25_7) |
| sottointerfacce | [36.3](L36_inter_vlan.md#l36_3) |
| IKEv2 e tunnel | [59.6](L59_vpn_ipsec.md#l59_6), con le differenze spiegate dopo la tabella |
| OSPFv2 e OSPFv3 | [39.10](L39_ospf.md#l39_10), [41.4](L41_ospfv3.md#l41_4) |
| DHCP, DNS, PAT | [43.5](L43_dhcpv4.md#l43_5), [44.7](L44_dns.md#l44_7), [45.5](L45_nat.md#l45_5) |
| ACL IPv4 e IPv6 | [56.7](L56_acl_estese.md#l56_7), [56.8](L56_acl_estese.md#l56_8) |
| ora, log, SNMP | [46.6](L46_syslog_ntp.md#l46_6), [46.4](L46_syslog_ntp.md#l46_4), [47.6](L47_snmp.md#l47_6) |
| AAA e linee VTY | [54.6](L54_aaa.md#l54_6), [55.8](L55_acl_standard.md#l55_8) |
| VLAN, trunk, porte | [27.4](L27_vlan.md#l27_4), [28.5](L28_trunk.md#l28_5), [29.8](L29_bordo_rete.md#l29_8) |
| port security, snooping, DAI, RA guard | [57.3](L57_port_security.md#l57_3), [58.5](L58_snooping_dai.md#l58_5), [58.6](L58_snooping_dai.md#l58_6), [58.7](L58_snooping_dai.md#l58_7) |

Di **nuovo**, rispetto al `Tunnel1` di L59, ci sono poche righe: `tunnel mode gre ip` al posto di `tunnel mode ipsec ipv4`; `mode transport` nel transform-set al posto di `mode tunnel`; le gemelle IPv6 `ipv6 mtu` e `ipv6 tcp adjust-mss`.

**La tua proposta.** Un file di testo per apparato. Non deve essere perfetto: deve essere **tuo**. Solo dopo confrontalo, blocco per blocco.

**Criteri di autocontrollo.**

1. Ogni numero viene da una tabella delle tappe precedenti? Nessun indirizzo «a memoria».
2. Su ogni sottointerfaccia `encapsulation` viene prima di `ip address`?
3. Ogni nome usato (ACL, profilo, transform-set) è scritto **identico** dove è definito e dove è applicato?
4. `ip nat inside` manca proprio sulla VLAN che non deve uscire?
5. Ogni ACL è anche **applicata**?
6. Il passo che potrebbe chiuderti fuori (`access-class`, AAA) è l'ultimo?

<details>
<summary>Soluzione</summary>

**L'ordine dei lavori.** I due apparati nuovi si preparano **sul banco**, dalla console, qualche giorno prima. In officina si aggiungono prima le righe delle ACL, poi il tunnel: al contrario, per qualche minuto ospiti e magazzino avrebbero la strada aperta verso il negozio.

**R-GOMME, parte 1: identità, interfacce, tunnel.** Le chiavi RSA per SSH si generano a mano, dopo `hostname` e `ip domain-name` (`crypto key generate rsa modulus 2048`), e non compaiono nella configurazione. Tutte le password sono **esempi**: vanno cambiate.

```
hostname R-GOMME
service timestamps log datetime msec localtime show-timezone
clock timezone CET 1 0
clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
enable secret Esempio-Solo-Lab-11
username emergenza privilege 15 secret Esempio-Solo-Lab-12
ip domain-name officinarossi.example
ip ssh version 2
no ip http server
no ip http secure-server
ipv6 unicast-routing
ipv6 router ospf 1
 router-id 3.3.3.3
 passive-interface default
!
interface GigabitEthernet0/0/0
 description WAN Internet - IP fisso del provider
 ip address 192.0.2.66 255.255.255.252
 ip nat outside
 ip access-group INTERNET-IN in
 no cdp enable
 no shutdown
!
interface GigabitEthernet0/0/1
 description Trunk verso SW-GOMME Fa0/24
 no ip address
 no shutdown
interface GigabitEthernet0/0/1.10
 description BANCO
 encapsulation dot1Q 10
 ip address 192.168.30.161 255.255.255.240
 ip nat inside
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:4f2a:10a1::1/64
 ipv6 ospf 1 area 0
interface GigabitEthernet0/0/1.20
 description MAGAZZINO
 encapsulation dot1Q 20
 ip address 192.168.30.177 255.255.255.240
 ip nat inside
 ip access-group PRODUZIONE-IN in
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:4f2a:10a2::1/64
 ipv6 traffic-filter PRODUZIONE-IN-V6 in
 ipv6 ospf 1 area 0
interface GigabitEthernet0/0/1.30
 description MONTAGGIO
 encapsulation dot1Q 30
 ip address 192.168.30.193 255.255.255.240
 ip nat inside
 ip access-group PRODUZIONE-IN in
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:4f2a:10a3::1/64
 ipv6 traffic-filter PRODUZIONE-IN-V6 in
 ipv6 ospf 1 area 0
interface GigabitEthernet0/0/1.40
 description OSPITI
 encapsulation dot1Q 40
 ip address 192.168.30.1 255.255.255.128
 ip nat inside
 ip access-group OSPITI-IN in
interface GigabitEthernet0/0/1.60
 description TELECAMERE - nessun accesso a Internet
 encapsulation dot1Q 60
 ip address 192.168.30.209 255.255.255.240
 ip access-group TELECAMERE-IN in
interface GigabitEthernet0/0/1.99
 description GESTIONE
 encapsulation dot1Q 99
 ip address 192.168.30.129 255.255.255.224
 ip nat inside
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:4f2a:10a9::1/64
 ipv6 ospf 1 area 0
interface GigabitEthernet0/0/1.999
 encapsulation dot1Q 999 native
interface GigabitEthernet0/0/2
 description LIBERA
 shutdown
!
crypto ikev2 proposal PROP-AES
 encryption aes-cbc-256
 integrity sha256
 group 14
crypto ikev2 policy POL-AES
 proposal PROP-AES
crypto ikev2 keyring CHIAVI-VPN
 peer OFFICINA
  address 198.51.100.37
  pre-shared-key Esempio-Solo-Lab-13
crypto ikev2 profile PROF-OFFICINA
 match identity remote address 198.51.100.37 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local CHIAVI-VPN
crypto ipsec transform-set TS-GRE esp-aes 256 esp-sha256-hmac
 mode transport
crypto ipsec profile IPSEC-OFFICINA
 set transform-set TS-GRE
 set ikev2-profile PROF-OFFICINA
!
interface Tunnel2
 description VPN principale verso R1-OFFICINA
 ip address 192.168.10.250 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 ipv6 address fe80::2 link-local
 ipv6 address 2001:db8:4f2a:10f1::2/64
 ipv6 mtu 1400
 ipv6 tcp adjust-mss 1340
 ipv6 traffic-filter INTERNET-IN-V6 in
 ipv6 ospf 1 area 0
 tunnel source GigabitEthernet0/0/0
 tunnel mode gre ip
 tunnel destination 198.51.100.37
 tunnel protection ipsec profile IPSEC-OFFICINA
```

Il processo OSPFv3 è scritto **prima** delle interfacce: così ha il router ID giusto fin dal primo istante, senza doverlo riavviare.

**R-GOMME, parte 2: routing, servizi, filtri, gestione.**

```
router ospf 1
 router-id 3.3.3.3
 passive-interface default
 no passive-interface Tunnel2
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.10.248 0.0.0.3 area 0
ipv6 router ospf 1
 no passive-interface Tunnel2
!
ip route 0.0.0.0 0.0.0.0 192.0.2.65
ip route 192.168.0.0 255.255.0.0 Null0 250
!
ip dhcp excluded-address 192.168.30.161 192.168.30.162
ip dhcp excluded-address 192.168.30.177 192.168.30.178
ip dhcp excluded-address 192.168.30.193 192.168.30.195
ip dhcp excluded-address 192.168.30.1 192.168.30.9
ip dhcp pool BANCO
 network 192.168.30.160 255.255.255.240
 default-router 192.168.30.161
 dns-server 192.168.30.161
 domain-name officinarossi.example
 lease 1
ip dhcp pool MAGAZZINO
 network 192.168.30.176 255.255.255.240
 default-router 192.168.30.177
 dns-server 192.168.30.177
 domain-name officinarossi.example
 lease 1
ip dhcp pool MONTAGGIO
 network 192.168.30.192 255.255.255.240
 default-router 192.168.30.193
 dns-server 192.168.30.193
 domain-name officinarossi.example
 lease 1
ip dhcp pool OSPITI
 network 192.168.30.0 255.255.255.128
 default-router 192.168.30.1
 dns-server 192.168.30.1
 lease 0 2
!
ip domain-lookup
ip name-server 203.0.113.53
ip host gestionale.officinarossi.example 192.168.10.170
ip dns server
!
access-list 1 remark Chi puo uscire su Internet
access-list 1 permit 192.168.30.0 0.0.0.127
access-list 1 permit 192.168.30.128 0.0.0.63
access-list 1 permit 192.168.30.192 0.0.0.15
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
!
ip access-list extended OSPITI-IN
 10 permit udp any eq bootpc any eq bootps
 20 permit udp 192.168.30.0 0.0.0.127 host 192.168.30.1 eq domain
 30 permit tcp 192.168.30.0 0.0.0.127 host 192.168.30.1 eq domain
 40 deny ip any 10.0.0.0 0.255.255.255
 50 deny ip any 172.16.0.0 0.15.255.255
 60 deny ip any 192.168.0.0 0.0.255.255
 70 permit ip 192.168.30.0 0.0.0.127 any
ip access-list extended PRODUZIONE-IN
 10 permit udp any eq bootpc any eq bootps
 20 permit udp any host 192.168.30.177 eq domain
 25 permit tcp any host 192.168.30.177 eq domain
 30 permit udp any host 192.168.30.193 eq domain
 35 permit tcp any host 192.168.30.193 eq domain
 40 permit tcp any host 192.168.10.170 eq 443
 50 permit tcp host 192.168.30.178 host 192.168.10.170 established
 60 deny ip any 192.168.0.0 0.0.255.255
 70 permit ip any any
ip access-list extended TELECAMERE-IN
 10 permit tcp host 192.168.30.210 192.168.30.160 0.0.0.15 established
 20 permit tcp host 192.168.30.210 192.168.10.160 0.0.0.31 established
 30 permit udp 192.168.30.208 0.0.0.15 host 192.168.30.209 eq ntp
 40 deny ip any any
ip access-list extended INTERNET-IN
 10 permit tcp any host 192.0.2.66 established
 20 deny tcp any any
 30 deny udp any any eq domain
 40 deny udp any any eq snmp
 50 permit udp any host 192.0.2.66
 60 permit esp host 198.51.100.37 host 192.0.2.66
 70 permit icmp any host 192.0.2.66
ipv6 access-list PRODUZIONE-IN-V6
 permit icmp any any nd-ns
 permit icmp any any nd-na
 permit tcp any host 2001:db8:4f2a:1010::10 eq 443
 deny ipv6 any 2001:db8:4f2a::/48
 permit ipv6 any any
ipv6 access-list INTERNET-IN-V6
 permit 89 any any
 permit icmp any any
 permit ipv6 2001:db8:4f2a:1000::/56 any
 permit tcp any any established
 permit udp any any gt 1023
!
ntp server 192.168.10.237 source GigabitEthernet0/0/1.99
logging buffered 64000 informational
logging trap informational
logging source-interface GigabitEthernet0/0/1.99
logging host 192.168.10.234
access-list 10 permit host 192.168.10.234
snmp-server view TUTTO iso included
snmp-server group GESTIONE v3 priv read TUTTO access 10
snmp-server host 192.168.10.234 version 3 priv pannello
snmp-server trap-source GigabitEthernet0/0/1.99
snmp-server enable traps
!
aaa new-model
tacacs server SRV-GESTIONE
 address ipv4 192.168.10.234
 key Esempio-Chiave-Lab-7
aaa group server tacacs+ GESTIONE-TACACS
 server name SRV-GESTIONE
ip tacacs source-interface GigabitEthernet0/0/1.99
aaa authentication login default group GESTIONE-TACACS local
aaa authentication login CONSOLE local
aaa authorization exec default group GESTIONE-TACACS local
aaa accounting exec default start-stop group GESTIONE-TACACS
aaa accounting commands 15 default start-stop group GESTIONE-TACACS
!
ip access-list standard GESTIONE-VTY
 permit 192.168.10.224 0.0.0.15
 permit 192.168.30.128 0.0.0.31
ipv6 access-list GESTIONE-VTY-V6
 permit ipv6 2001:db8:4f2a:1050::/64 any
 permit ipv6 2001:db8:4f2a:10a9::/64 any
line console 0
 login authentication CONSOLE
 exec-timeout 10 0
line vty 0 15
 access-class GESTIONE-VTY in
 ipv6 access-class GESTIONE-VTY-V6 in
 transport input ssh
 exec-timeout 10 0
```

Due cose che non vedrai nella configurazione: l'utente SNMPv3 `pannello`, che si crea con `snmp-server user` e che IOS non mostra ([47.6](L47_snmp.md#l47_6)), e le chiavi RSA. Segnatele: nella prossima lezione serviranno.

**SW-GOMME.**

```
hostname SW-GOMME
service timestamps log datetime msec localtime show-timezone
clock timezone CET 1 0
clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
enable secret Esempio-Solo-Lab-14
username emergenza privilege 15 secret Esempio-Solo-Lab-15
ip domain-name officinarossi.example
ip ssh version 2
spanning-tree mode rapid-pvst
!
vlan 10
 name BANCO
vlan 20
 name MAGAZZINO
vlan 30
 name MONTAGGIO
vlan 40
 name OSPITI
vlan 60
 name TELECAMERE
vlan 99
 name GESTIONE
vlan 998
 name PARCHEGGIO
vlan 999
 name NATIVA
!
interface Vlan1
 shutdown
interface Vlan99
 ip address 192.168.30.130 255.255.255.224
 no shutdown
ip default-gateway 192.168.30.129
!
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,40
no ip dhcp snooping information option
arp access-list FISSI-BANCO
 permit ip host 192.168.30.162 mac host 0200.0030.0162
arp access-list FISSI-MAGAZZINO
 permit ip host 192.168.30.178 mac host 0200.0030.0178
arp access-list FISSI-MONTAGGIO
 permit ip host 192.168.30.194 mac host 0200.0030.0194
 permit ip host 192.168.30.195 mac host 0200.0030.0195
ip arp inspection filter FISSI-BANCO vlan 10
ip arp inspection filter FISSI-MAGAZZINO vlan 20
ip arp inspection filter FISSI-MONTAGGIO vlan 30
ipv6 nd raguard policy PORTE-HOST
 device-role host
!
interface FastEthernet0/24
 description Trunk verso R-GOMME G0/0/1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,60,99,999
 switchport nonegotiate
 ip dhcp snooping trust
 ip arp inspection trust
!
interface range FastEthernet0/1 - 6 , FastEthernet0/9 , FastEthernet0/11 - 12
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 10
 ipv6 nd raguard attach-policy PORTE-HOST
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range FastEthernet0/1 - 5
 description BANCO
 switchport access vlan 10
interface FastEthernet0/6
 description BANCO stampante 192.168.30.162
 switchport access vlan 10
interface FastEthernet0/9
 description MAGAZZINO etichettatrice 192.168.30.178
 switchport access vlan 20
interface range FastEthernet0/11 - 12
 description MONTAGGIO equilibratrice (11) e assetto (12)
 switchport access vlan 30
!
interface range FastEthernet0/7 - 8
 description AP-GOMME in FlexConnect
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,40,99
 switchport nonegotiate
 ip dhcp snooping limit rate 50
 ip arp inspection trust
 ipv6 nd raguard attach-policy PORTE-HOST
 spanning-tree portfast trunk
 spanning-tree bpduguard enable
!
interface range FastEthernet0/16 - 20
 description TELECAMERE - NVR sulla 16
 switchport mode access
 switchport access vlan 60
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 no cdp enable
 no lldp transmit
 no lldp receive
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/10 , FastEthernet0/13 - 15 , FastEthernet0/21 - 23 , GigabitEthernet0/1 - 2
 description LIBERA
 switchport mode access
 switchport access vlan 998
 shutdown
interface FastEthernet0/22
 description PORTA DI SERVIZIO - riaprire in VLAN 99 solo quando serve
!
ip arp inspection vlan 10,20,30
ntp server 192.168.30.129
logging trap informational
logging host 192.168.10.234
```

Seguono gli stessi blocchi di SNMP, AAA e linee di R-GOMME, con `GESTIONE-VTY` identica (la gemella IPv6 non serve: lo switch non ha indirizzi IPv6); come interfaccia sorgente si usa `Vlan99`. La DAI si accende per ultima, quando le porte fidate e le ACL ARP ci sono già.

**In officina, passo 1: le ACL, su R1-OFFICINA e, identiche, su R2-OFFICINA.** Prima `show access-lists`: la riga nuova deve cadere **prima** del `permit` finale. In `MAGAZZINO-IN` oggi ci sono la 5, la 10, la 15 della stampante (L63), la 20 e la 30; in `OSPITI-IN` la 10, la 15, la 16, la 20 e la 30. In tutte e due è libera la 25:

```
ip access-list extended MAGAZZINO-IN
 25 deny ip 192.168.10.192 0.0.0.15 192.168.30.0 0.0.0.255
ip access-list extended OSPITI-IN
 25 deny ip 192.168.10.0 0.0.0.127 192.168.30.0 0.0.0.255
```

Solo su R1 (R2 non ha né IPv6 né una linea Internet), la gemella del magazzino e il filtro sul DNS. Le ACL IPv6 mostrano i numeri di sequenza con `show ipv6 access-list`; se il `permit` finale è il 30:

```
ipv6 access-list MAGAZZINO-IN-V6
 sequence 25 deny ipv6 2001:db8:4f2a:1030::/64 2001:db8:4f2a:10a0::/60
ip access-list extended INTERNET-IN
 15 deny udp any any eq domain
 16 deny tcp any any eq domain
```

**In officina, passo 2: il tunnel, solo su R1-OFFICINA.** Il resto della configurazione non cambia: `PROP-AES` e `POL-AES` esistono già da L59, e la riga `network 192.168.10.0 0.0.0.255 area 0` comprende già la rete di `Tunnel2`.

```
crypto ikev2 keyring CHIAVI-VPN
 peer GOMME
  address 192.0.2.66
  pre-shared-key Esempio-Solo-Lab-13
crypto ikev2 profile PROF-GOMME
 match identity remote address 192.0.2.66 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local CHIAVI-VPN
crypto ipsec transform-set TS-GRE esp-aes 256 esp-sha256-hmac
 mode transport
crypto ipsec profile IPSEC-GOMME
 set transform-set TS-GRE
 set ikev2-profile PROF-GOMME
!
interface Tunnel2
 description VPN principale verso R-GOMME
 ip address 192.168.10.249 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:4f2a:10f1::1/64
 ipv6 mtu 1400
 ipv6 tcp adjust-mss 1340
 ipv6 ospf 1 area 0
 tunnel source GigabitEthernet0/0/0
 tunnel mode gre ip
 tunnel destination 192.0.2.66
 tunnel protection ipsec profile IPSEC-GOMME
router ospf 1
 no passive-interface Tunnel2
ipv6 router ospf 1
 no passive-interface Tunnel2
!
ip route 192.168.30.0 255.255.255.0 Null0 250
ipv6 route 2001:db8:4f2a:10a0::/60 Null0 250
```

**Sugli altri sistemi:** `SRV-GESTIONE` deve conoscere i due apparati nuovi (TACACS+, SNMP, log); `WLC-OFFICINA` i due access point, con il gruppo FlexConnect del negozio; l'inventario di Ansible (L62) due righe in più.

</details>

**Quattro dettagli che vale la pena di capire**, non solo di copiare:

1. **`Tunnel2` non è `ip nat inside`.** Su `Tunnel1` quella riga c'è, perché durante un guasto la carrozzeria esce su Internet da R1 (L59). Il negozio ha la sua uscita, quindi qui non serve.
2. **`TELECAMERE-IN` usa `established`,** che vale solo per TCP. Se il programma dell'NVR usa anche UDP, quelle righe non bastano: si scopre al collaudo, e si aggiunge la porta esatta.
3. **Nell'ACL IPv6 `nd-ns` e `nd-na` sono scritti a mano.** I permessi impliciti stanno in fondo, **dopo** il nostro `deny`. Senza quelle due righe un PC non riuscirebbe a verificare l'indirizzo globale del suo gateway ([56.8](L56_acl_estese.md#l56_8)).
4. **In `INTERNET-IN-V6` la prima riga ammette il protocollo 89, cioè OSPFv3.** I suoi messaggi arrivano dal tunnel con origine link-local, fuori dal `/56`: senza quella riga il vicinato IPv6 cadrebbe, come quello di `CARROZZERIA-IN` in L65.

> **Errore tipico · Configurare a distanza il ramo su cui sei seduto.** Se modifichi il tunnel di R-GOMME **dall'officina**, stai lavorando dentro quel tunnel. Un errore, e non rientri più. Prima di toccare `Tunnel2`, le ACL o l'AAA: `reload in 15`; a lavoro riuscito, `reload cancel` (L48). E in negozio resta un cavo console, con un foglio che dice a Nadia dove infilarlo.

> **Fine della seduta 3.** È stata la più faticosa. Alla ripresa, senza guardare: perché le ACL dell'officina si cambiano **prima** di accendere il tunnel? Che cosa scarta la riga 60 di `PRODUZIONE-IN`?

---

<a id="l66_11"></a>
## 66.11 Tappa 9: il collaudo

Una rete è finita quando hai **provato** che fa ciò che deve, e che non fa ciò che non deve.

<a id="ct-l66-09"></a>
**Caso tuo · CT-L66-09** · Tappa 9, piano di collaudo

**Requisito della tappa.** Giovedì 6 aprile siete in negozio, due giorni prima dell'apertura. In officina restano Marta e Giorgio, al telefono. Scrivi il foglio delle prove **prima** di partire.

**La tua proposta.** Almeno sei prove che devono **riuscire**, quattro che devono **fallire** e tre **guasti provocati**.

| N. | Requisito | Da dove | Azione | Atteso | Esito |
| --- | --- | --- | --- | --- | --- |
| 1 | … | … | … | … | |

**Criteri di autocontrollo.**

1. Ogni requisito della tappa 1 ha almeno una prova?
2. Il risultato atteso è scritto **prima**, ed è preciso? «Funziona» non basta.
3. Le prove partono dal basso (collegamento, indirizzo, gateway) e salgono?
4. È scritto a che ora ci si ferma, e che cosa si fa se una prova grave non passa?

<details>
<summary>Soluzione</summary>

**Devono riuscire**

| N. | Req. | Da dove | Azione | Atteso |
| --- | --- | --- | --- | --- |
| 1 | — | `SW-GOMME` | `show interfaces trunk` | Fa0/24 nativa 999; Fa0/7–8 nativa 99 |
| 2 | R1 | PC del banco | indirizzo | `.163`–`.174`, gateway e DNS `.161` |
| 3 | — | `R-GOMME` | `show ip ospf neighbor` | `1.1.1.1` in **FULL** su `Tunnel2` |
| 4 | — | `R-GOMME` | `show crypto ipsec sa` | *encaps* e *decaps* salgono **entrambi** |
| 5 | R1, R3 | PC del banco; tablet del montaggio | gestionale per nome | si apre in HTTPS da tutti e due |
| 6 | R2 | gestionale, officina | stampa un'etichetta di prova | esce dall'etichettatrice `.178` |
| 7 | R4 | telefono, `Rossi-Clienti` | un sito qualsiasi, poi un giro fino all'altro access point | si apre, e continua a navigare; indirizzo fra `.10` e `.126` |
| 8 | R6 | PC di Marta, officina | NVR `192.168.30.210` | si vedono quattro telecamere |
| 9 | R8 | al rientro: portatile del tecnico, VLAN 99 dell'officina | SSH su `.129` e `.130`; log su `SRV-GESTIONE` | accesso con l'utente personale; eventi presenti |
| 10 | R1 | PC del banco | ping verso PC di Luca, `192.168.10.130` | risponde: OSPF ha annunciato il negozio anche alla carrozzeria, e la risposta passa da `CARROZZERIA-IN` |

**Devono fallire**

| N. | Req. | Da dove | Azione | Atteso |
| --- | --- | --- | --- | --- |
| 11 | R5 | telefono ospite | stampante `.162`, gestionale `192.168.10.170` | non riesce; cresce il contatore della riga 60 di `OSPITI-IN` |
| 12 | R5 | ospite dell'**officina** | `192.168.30.162` | non riesce: è la riga 25 aggiunta su R1 |
| 13 | R2 | palmare | ping a un PC del banco | non riesce (il gestionale invece si apre) |
| 14 | R9 | telefono su rete mobile | SSH, e una richiesta DNS, verso `192.0.2.66` | non riescono |
| 15 | R6 | NVR | un sito qualsiasi | irraggiungibile |
| 16 | R8 | PC del banco | SSH verso `.129` | rifiutato da `GESTIONE-VTY` |

«Non riesce» può voler dire silenzio oppure «rete di destinazione non raggiungibile»: è il router che avverte di aver scartato il pacchetto. Vanno bene tutti e due.

**Guasti provocati**

| N. | Guasto | Atteso |
| --- | --- | --- |
| 17 (R7) | dalla console, `shutdown` su `Tunnel2` di **R-GOMME** | le route `O` spariscono; un PC nuovo riceve l'indirizzo, si naviga e un pagamento di prova riesce; `show ip route 192.168.10.170` indica `Null0`. Con `no shutdown` tutto torna da solo |
| 18 | si stacca la corrente a `SW-GOMME` e a `R-GOMME` per un minuto | ripartono con la configurazione salvata; tutte le prove 1–5 passano di nuovo |
| 19 | un portatile sconosciuto nella presa della stampante | port security registra la violazione, il portatile non naviga |

La 17 si fa sul router che hai **davanti**. Spegnere il tunnel di R1 dal negozio taglierebbe la strada con cui sei entrato in R1, e in officina non c'è nessuno che sappia riaccenderlo.

**Quando ci si ferma.** Se alle 17 non passano le prove 1–7, 11, 12 e 14, sabato si apre con il piano B: gestionale per telefono con l'officina e pagamenti dalla linea Internet, che è indipendente. Le altre prove possono attendere il lunedì.

**Non accettabile:** solo prove positive. Una rete **senza nessuna ACL** le supererebbe tutte.

</details>

Ecco la tabella di `R-GOMME` con il tunnel attivo. È il modo più veloce di vedere il progetto in una pagina.

```
R-GOMME# show ip route
…
Gateway of last resort is 192.0.2.65 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 192.0.2.65
      192.0.2.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.0.2.64/30 is directly connected, GigabitEthernet0/0/0
L        192.0.2.66/32 is directly connected, GigabitEthernet0/0/0
S     192.168.0.0/16 is directly connected, Null0
      192.168.10.0/24 is variably subnetted, 10 subnets, 5 masks
…
O        192.168.10.128/27 [110/1002] via 192.168.10.249, 00:12:31, Tunnel2
O        192.168.10.160/27 [110/1001] via 192.168.10.249, 00:12:31, Tunnel2
…
```

- **1001** = 1000 di costo del tunnel più 1 della LAN di R1. Un tunnel GRE ha una banda predefinita molto bassa, e OSPF ne ricava un costo alto. Con una sola strada non cambia niente.
- La carrozzeria costa **1002**: c'è un collegamento in più.
- R1 annuncia anche la sua default, ma qui **non si vede**: la statica ha distanza 1 e vince sulla `O*E2`, che ha 110.

> **Nel mondo reale · I limiti che restano.** Due vanno scritti nel progetto, altrimenti fra un anno qualcuno ci perderà una mattina.
>
> 1. **La carrozzeria.** Se il suo collegamento diretto si guasta, R1 la raggiunge con la statica verso `Tunnel1`, che OSPF **non** annuncia. In quelle ore Rossi Gomme non raggiunge la carrozzeria. Nessun requisito lo chiede.
> 2. **La linea dell'officina.** `Tunnel2` arriva sull'unica linea Internet di R1. Se cade quella, il negozio naviga e incassa ancora, ma perde il gestionale. Una seconda linea in officina, da sola, non basta: il tunnel punta all'indirizzo della prima. Se ne riparla in [70.11](L70_bgp.md#l70_11).

**Sabato 8 aprile.** Alle 8:30 Nadia alza la serranda. Alle 10 ci sono già venti persone in sala, e il pool degli ospiti conta 31 prestiti. Alle 11 ti arriva un messaggio di Marta, dal suo ufficio: una fotografia dello schermo con le quattro telecamere. Sotto ha scritto solo: «Si vede la fila».

Il tecnico, che hai avuto accanto tutto il giovedì, ha corretto una cosa sola: un'etichetta su un cavo.

---

<a id="l66_12"></a>
## 66.12 Laboratorio: Rossi Gomme da zero

<a id="t-l66-01"></a>
**Tabella 66.1 · T-L66-01** · che cosa si può provare in Packet Tracer

| Parte del progetto | In Packet Tracer | Che cosa fai |
| --- | --- | --- |
| VLAN, trunk, router-on-a-stick, DHCP, PAT, ACL, SSH, port security, DHCP snooping | sì | come nel progetto |
| `Tunnel2` in GRE | sì | **senza** cifratura: solo per studiare il routing |
| OSPFv2 nel tunnel | dipende dalla versione | solo con `network`, non con `ip ospf 1 area 0` sull'interfaccia; se il vicino non sale, due statiche |
| Route verso `Null0` | dipende dalla versione | se è rifiutata, salta la riga: il resto funziona |
| `tunnel protection`, IKEv2 | no | si legge e si discute; la forma IKEv1 l'hai provata in [59.8](L59_vpn_ipsec.md#l59_8) |
| `ip mtu`, `adjust-mss`, OSPFv3 nel tunnel | dipende dalla versione | se il comando è rifiutato, saltalo e annotalo |
| DAI, RA guard | dipende / no | solo sul quaderno |
| `ip dns server` | no | usa un Server-PT come DNS |
| FlexConnect via tunnel | non affidabile | un PC cablato in VLAN 40 fa da ospite |
| PoE, telecamere | no | PC segnaposto; switch 2960-24TT |

In una rete vera GRE senza IPsec fra due sedi **non è accettabile**: qui lo usi perché il simulatore non offre altro.

<a id="a-l66-01"></a>
**Attività · A-L66-01** · Laboratorio: costruire la sede

**Apparati:** `R1-OFFICINA`, `PROVIDER` e `R-GOMME` (ISR4331; a `PROVIDER` serve un modulo GLC-T in G0/0/2), `SW-GOMME` (2960-24TT), un Server-PT `GESTIONALE`, un Server-PT `INTERNET`, cinque PC.

| Collegamento | Indirizzi |
| --- | --- |
| `GESTIONALE` ↔ R1 G0/0/1 | `192.168.10.170/27` ↔ `192.168.10.161/27` |
| R1 G0/0/0 ↔ PROVIDER G0/0/0 | `198.51.100.37/30` ↔ `198.51.100.38/30` |
| R-GOMME G0/0/0 ↔ PROVIDER G0/0/1 | `192.0.2.66/30` ↔ `192.0.2.65/30` |
| `INTERNET` ↔ PROVIDER G0/0/2 | `203.0.113.53/24` ↔ `203.0.113.1/24` |
| R-GOMME G0/0/1 ↔ SW-GOMME Fa0/24 | trunk |

Su `GESTIONALE` e `INTERNET` accendi HTTP e HTTPS; su `INTERNET` anche il DNS, con il record `gestionale.officinarossi.example` → `192.168.10.170`. I PC: `BANCO` (Fa0/1), `PALMARE` (Fa0/9, VLAN 20), `OSPITE` (Fa0/10, portata in VLAN 40 solo per il laboratorio), `NVR` (Fa0/16, fisso `192.168.30.210`), `SERVIZIO` (Fa0/22, riaperta in VLAN 99; fisso `192.168.30.140/27`, gateway `.129`).

1. **Base e linee.** Nomi, indirizzi, default di R1 e R-GOMME verso PROVIDER. Su PROVIDER **nessuna** route verso reti `192.168`. Prova: da R-GOMME ping a `198.51.100.37`.
2. **Switch.** VLAN, porte, trunk. `show vlan brief`, `show interfaces trunk`.
3. **Router-on-a-stick e DHCP.** Nei pool usa come DNS `203.0.113.53`. I PC ricevono l'indirizzo?
4. **PAT.** `BANCO` apre `http://203.0.113.53`. `show ip nat translations`.
5. **Prima del tunnel.** Da `BANCO` ping a `192.168.10.170`. Prevedi l'esito, poi prova.
6. **Tunnel e OSPF.** `Tunnel2` in GRE sui due router, OSPF con i comandi `network` del progetto, route verso `Null0` su tutti e due. Ripeti il ping; leggi `show ip route`. Se dopo un minuto il vicino OSPF non c'è, togli `Tunnel2` da OSPF con `passive-interface Tunnel2` e collega le due sedi con due statiche: su R-GOMME `ip route 192.168.10.160 255.255.255.224 192.168.10.249`, su R1 `ip route 192.168.30.0 255.255.255.0 192.168.10.250`.
7. **Filtri.** `OSPITI-IN`, `PRODUZIONE-IN`, `TELECAMERE-IN`. `PRODUZIONE-IN` resta com'è: qui il DNS è su Internet e passa dalla riga 70. Poi SSH e `GESTIONE-VTY` (da `SERVIZIO` si entra), port security e snooping.
8. **Collaudo.** Le prove 2, 3, 5 (dal banco), 11, 13, 15, 16, 17 e 19 del tuo foglio; per la 19 usa la presa di `BANCO`. Scrivi l'esito di ognuna.

<details>
<summary>Che cosa aspettarsi</summary>

- **Passo 3:** `BANCO` `.163`, `PALMARE` `.179`, `OSPITE` `.10`, se sono i primi a chiedere.
- **Passo 5:** **non** risponde. R-GOMME, che non ha ancora la route verso `Null0`, manda il pacchetto a PROVIDER, che non conosce `192.168.10.160/27` e lo scarta: i tentativi falliscono. È la dimostrazione che gli indirizzi privati non attraversano Internet da soli.
- **Passo 6:** dopo qualche secondo `1.1.1.1` è in FULL; su R-GOMME compare `O 192.168.10.160/27`; il ping risponde. La metrica è 1001 su IOS vero, ma in Packet Tracer il costo del tunnel può essere un altro: con una sola strada non cambia niente. Con le due statiche di riserva vedi una `S` al posto della `O` e il ping risponde lo stesso. In tutti e due i casi manca `192.168.10.128/27`, che c'è nella tabella del progetto: nel laboratorio la carrozzeria non c'è. Su R1 compaiono le sei reti di `192.168.30.0/24` (con la statica, una riga sola). `show interfaces Tunnel2` scrive `Tunnel protocol/transport GRE/IP`.
- **Passo 7:** `INTERNET-IN` non è fra i filtri richiesti. Se la aggiungi e il vicino OSPF **sparisce**, è normale: nel laboratorio il traffico arriva come GRE e non come ESP. Aggiungi `55 permit gre host 198.51.100.37 host 192.0.2.66`. In produzione quella riga non serve.
- **Passo 8, prove 3 e 17:** controllano OSPF; se sei passato alle statiche, segna la 3 «non applicabile». Nella 17 la `S` verso `192.168.10.160/27` può **restare** in tabella anche con il tunnel spento, e allora `show ip route 192.168.10.170` non indica `Null0`: il next hop `192.168.10.249` rientra nella route `192.168.0.0/16`, e la ricerca ricorsiva trova comunque una risposta ([37.6 in L37](L37_statiche_ipv4.md#l37_6)). Conta che il ping al gestionale fallisca e che Internet funzioni.
- **Passo 8, prova 11:** da `OSPITE` né `192.168.30.163` né `192.168.10.170` rispondono; `203.0.113.53` sì. **Prova 17:** qui puoi provare anche l'altra versione. Con `shutdown` su `Tunnel2` di **R1**, il tunnel di R-GOMME resta **up/up**: GRE, senza controlli aggiuntivi, non sa che l'altro capo è spento. Se ne accorge OSPF allo scadere dei 40 secondi. È un buon motivo per non usare statiche su un tunnel così.
- Se qualcosa non va, procedi dal basso: porta, VLAN, trunk, indirizzo, gateway, NAT, tunnel, OSPF, ACL. Le ACL per ultime: toglile da un'interfaccia per volta e guarda i contatori.

</details>

<a id="a-l66-02"></a>
**Attività · A-L66-02** · Variante senza istruzioni

Marta telefona: «A settembre apriamo anche un **deposito gomme** di fronte al negozio, con un cavo in fibra fra i due edifici. Tre persone, due palmari, quattro telecamere. Niente clienti». Aggiungi la sede al laboratorio usando solo il quaderno. Decidi tu: serve un router? Quali VLAN? Da dove prendi gli indirizzi? Che cosa cambia in OSPF, nelle ACL e nel foglio di collaudo?

<details>
<summary>Che cosa aspettarsi</summary>

La risposta più semplice è la migliore: il deposito è **a portata di cavo**, quindi basta uno **switch** in più, collegato in trunk a `SW-GOMME` (nella realtà in fibra, su una porta SFP; nel laboratorio su Gi0/1 con un cavo in rame, perché il 2960-24TT non ha porte per la fibra). Le VLAN sono le stesse 20, 60, 99 e, per i PC, 10. Nessun router, nessuna sottorete nuova, nessuna modifica a OSPF né alle ACL.

Da controllare: la MAGAZZINO ha ancora posti (oggi 12 nel pool); le telecamere diventano 8 e stanno nella `/28`; il nuovo switch prende `.131`, già previsto; sul trunk passano **solo** 10, 20, 60, 99 e la nativa 999, non la 40. La porta Gi0/1 va riaccesa e resa fidata per snooping e DAI. Nel collaudo: una prova per VLAN e una in più, il distacco della fibra.

Una rete `192.168.40.0/24` con un router nuovo non è sbagliata, ma paga complessità senza un requisito che la chieda.

</details>

> **Fine della seduta 4.** La rete è progettata, scritta e provata. Il ripasso rimandalo a un altro giorno: così la verifica misura che cosa è rimasto.

---

<a id="l66_13"></a>
## 66.13 Spiegalo con parole tue

<a id="e-l66-01"></a>
**Spiegalo con parole tue · E-L66-01** · *risposta aperta*

Nadia ti chiede: «Perché non possiamo semplicemente aprire il gestionale su Internet, come dice il cugino di Marta? Sarebbe più veloce». Rispondile in 8–10 righe, senza sigle non spiegate. Di' che cosa hai fatto al suo posto e che cosa succederà al negozio quando il collegamento si interromperà.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Criteri.** La risposta:

- spiega che una porta aperta su Internet è raggiungibile da **chiunque**, non solo dal negozio;
- descrive il collegamento come riservato fra **due** router che si riconoscono, e cifrato;
- dice che cosa continua a funzionare senza collegamento e che cosa no;
- usa la parola «VPN» o «tunnel» solo se la spiega.

**Esempio.** «Se apriamo il gestionale su Internet, la porta non si apre solo per te: si apre per tutto il mondo, e ogni giorno ci sono programmi che girano a provare le password di tutte le porte che trovano. Noi abbiamo fatto un'altra cosa. Il router del negozio e quello dell'officina si conoscono, hanno una chiave in comune, e si scambiano i dati dentro un pacchetto chiuso a chiave. Si chiama VPN. Passa per Internet, ma chi la guarda dal di fuori vede solo due router che si parlano. Se un giorno quella strada si interrompe, il gestionale non si apre e devi telefonare all'officina per le giacenze. I pagamenti con la carta, la stampante e il Wi-Fi dei clienti però continuano, perché non passano da lì.»

</details>

---

<a id="l66_r2"></a>
## Riepilogo

- **Requisito** (che cosa), **vincolo** (limite), **soluzione** (come). Di fronte a una soluzione chiedi a che cosa serve.
- L'ordine delle tappe: requisiti, VLAN e IPv4, IPv6, apparati, collegamento e routing, servizi, sicurezza, configurazioni, collaudo. Ogni tappa usa i numeri della precedente.
- **Rossi Gomme:** `192.168.30.0/24` e `2001:db8:4f2a:10a0::/60`; ospiti `/25`, gestione `/27`, quattro `/28` in uso, una riservata e una libera.
- **Collegamento:** GRE over IPsec, `Tunnel2`, `192.168.10.248/30`, con OSPFv2 e OSPFv3. La rete esterna **non** si annuncia nel tunnel.
- **Autonomia della sede:** DHCP, DNS e Internet in loco; gestionale e gestione in officina. La route verso `Null0`, ai due capi, evita che il traffico interno esca in chiaro.
- **Una sede nuova cambia anche le vecchie:** ACL di R1 e R2 (prima del tunnel), server AAA, controller, inventario.
- **Collaudo:** prove che devono riuscire, prove che devono fallire, guasti provocati, con l'atteso scritto prima.
- I **limiti** accettati si scrivono, con chi li ha accettati.

Il progetto è finito. Resta da fare in modo che qualcuno, fra due anni, capisca che cosa hai costruito: è la [lezione 67](L67_documentazione.md#l67).

---

<a id="l66_v"></a>
## 66.14 Verifica della lezione

Dodici domande; le ultime quattro ripassano lezioni precedenti. Le soluzioni sono nel paragrafo 66.15.

<a id="v-l66-01"></a>
### V-L66-01 · scelta singola

Il responsabile di una palestra ti dice: «Voglio un firewall da mille euro». Qual è la prima cosa da fare?

- **A.** Cercare tre preventivi.
- **B.** Aggiungere il firewall all'elenco dei vincoli.
- **C.** Chiedere che cosa vuole ottenere o evitare.
- **D.** Spiegargli che bastano le ACL.

<a id="v-l66-02"></a>
### V-L66-02 · scelta multipla (più risposte giuste)

Quali di queste sono **prove di collaudo** ben scritte?

- **A.** «Da un telefono su `Rossi-Clienti`, il ping a `192.168.30.162` non riceve risposta.»
- **B.** «Il Wi-Fi funziona bene.»
- **C.** «Con `Tunnel2` spento, un PC del banco ottiene un indirizzo fra `.163` e `.174`.»
- **D.** «Controllare il router.»
- **E.** «`show ip ospf neighbor` su R-GOMME mostra `1.1.1.1` in FULL.»

<a id="v-l66-03"></a>
### V-L66-03 · scelta singola

Perché in negozio il DHCP sta su `R-GOMME` e non, tramite relay, su `R1-OFFICINA`?

- **A.** Perché con il tunnel giù i PC devono comunque navigare.
- **B.** Perché un relay non può attraversare un tunnel.
- **C.** Perché R1 non può avere pool di reti che non ha direttamente collegate.
- **D.** Perché il DHCP è vietato nelle VPN.

<a id="v-l66-04"></a>
### V-L66-04 · riordino

Metti nell'ordine giusto queste tappe di un progetto.

- **A.** Scrivere le configurazioni.
- **B.** Dividere il blocco di indirizzi.
- **C.** Collaudare.
- **D.** Raccogliere requisiti e vincoli.
- **E.** Scegliere collegamento e routing fra le sedi.

<a id="v-l66-05"></a>
### V-L66-05 · lettura di un output

Su `R-GOMME`, mentre il banco segnala che il gestionale non si apre:

```
R-GOMME# show ip route 192.168.10.170
Routing entry for 192.168.0.0/16, supernet
  Known via "static", distance 250, metric 0 (connected)
  Routing Descriptor Blocks:
  * directly connected, via Null0
      Route metric is 0, traffic share count is 1
```

Che cosa ti dice questa riga sullo stato della rete? Quali sono i due comandi successivi?

<a id="v-l66-06"></a>
### V-L66-06 · scelta singola

Quale riga, messa subito prima del `permit` finale di `OSPITI-IN`, protegge anche le sedi che verranno aperte in futuro con indirizzi `192.168.x.0/24`?

- **A.** `deny ip any 192.168.30.0 0.0.0.255`
- **B.** `deny ip any 192.168.10.0 0.0.1.255`
- **C.** `deny tcp any host 192.168.10.170 eq 443`
- **D.** `deny ip any 192.168.0.0 0.0.255.255`

<a id="v-l66-07"></a>
### V-L66-07 · vero o falso, con motivazione

«Le VLAN 10 dell'officina e del negozio hanno lo stesso numero, quindi i loro PC stanno nello stesso dominio di broadcast.»

<a id="v-l66-08"></a>
### V-L66-08 · scenario

Dopo sei mesi, alla VLAN BANCO servono 20 indirizzi. La `/28` ne ha 14. Il blocco libero è `192.168.30.240/28` e la `.224/28` è riservata alla voce, che nessuno ha mai chiesto. Proponi una soluzione e di' che cosa va modificato.

<a id="v-l66-09"></a>
### V-L66-09 · ripasso L17 · scelta singola

Quale maschera assegni a una rete che deve contenere 30 host, gateway **compreso**?

- **A.** `255.255.255.240`
- **B.** `255.255.255.224`
- **C.** `255.255.255.192`
- **D.** `255.255.255.248`

<a id="v-l66-10"></a>
### V-L66-10 · ripasso L58 · scelta singola

Attivi la DAI sulla VLAN 10 e la stampante, con indirizzo fisso, smette di rispondere. Perché?

- **A.** La DAI blocca tutte le stampanti.
- **B.** La stampante ha superato il limite di MAC della port security sulla porta.
- **C.** Il suo lease è scaduto.
- **D.** Non è nel registro dello snooping e manca nell'ACL ARP.

<a id="v-l66-11"></a>
### V-L66-11 · ripasso L45 · scelta singola

Dal BANCO Internet funziona, dal MONTAGGIO no. Gli indirizzi sono giusti e il nome del sito viene tradotto in un indirizzo. `show ip nat translations` non mostra mai righe con origine `192.168.30.19x`. Qual è la causa più probabile?

- **A.** Manca `192.168.30.192 0.0.0.15` in `access-list 1`.
- **B.** Manca `ip nat outside` su G0/0/0.
- **C.** La parola `overload` è stata dimenticata nella riga `ip nat inside source`.
- **D.** La route di default punta al next hop sbagliato.

<a id="v-l66-12"></a>
### V-L66-12 · ripasso L37 · scelta singola

Sul router ci sono `ip route 0.0.0.0 0.0.0.0 192.0.2.65`, `ip route 192.168.0.0 255.255.0.0 Null0 250` e una route OSPF per `192.168.10.160/27`. Dove va un pacchetto per `192.168.10.165`?

- **A.** Verso `192.0.2.65`, perché la statica ha distanza 1.
- **B.** In `Null0`, perché è una statica.
- **C.** Lungo la route OSPF, perché ha il prefisso più lungo.
- **D.** Metà su OSPF e metà sulla default.

---

<a id="l66_s"></a>
## 66.15 Soluzioni ragionate

<a id="s-v-l66-01"></a>
### Soluzione V-L66-01

**Risposta corretta: C.**

- **A.** Rispondi a una soluzione senza conoscere il problema.
- **B.** Non è un limite imposto dall'esterno: è una soluzione che il cliente ha già in mente.
- **C.** Corretta: solo dopo aver capito il requisito sai se serve un firewall, un'ACL o altro.
- **D.** Forse è vero, ma anche questa è una soluzione senza requisito.

<a id="s-v-l66-02"></a>
### Soluzione V-L66-02

**Risposte corrette: A, C, E.**

- **A.** Corretta: dice da dove, che cosa, e l'esito atteso (un fallimento voluto).
- **B.** «Bene» non si misura: due persone darebbero esiti diversi.
- **C.** Corretta: verifica l'autonomia della sede con un intervallo preciso.
- **D.** Non ha un'azione né un atteso.
- **E.** Corretta: comando, apparato e risultato.

<a id="s-v-l66-03"></a>
### Soluzione V-L66-03

**Risposta corretta: A.**

- **A.** Corretta: è il requisito R7, e per navigare serve prima un indirizzo. Un servizio di base non deve dipendere dal collegamento con l'altra sede.
- **B.** Il relay manda pacchetti unicast: attraverserebbero il tunnel benissimo.
- **C.** Il server sceglie il pool in base a *giaddr*: la rete può essere remota (L43).
- **D.** Nessun divieto: è una scelta di progetto.

<a id="s-v-l66-04"></a>
### Soluzione V-L66-04

**Ordine corretto: D, B, E, A, C.**

Requisiti, indirizzi, collegamento, configurazioni, collaudo. Il foglio del collaudo però si può **scrivere** presto: nasce dai requisiti. Eseguirlo è l'ultimo passo.

<a id="s-v-l66-05"></a>
### Soluzione V-L66-05

La route OSPF per l'ufficio **non c'è più**: il traffico cade sulla `/16` verso `Null0`. La causa più probabile è che sia caduto il vicinato sul tunnel; la route verso il cestino non è il guasto, ne è la conseguenza voluta. Passi successivi: `show ip ospf neighbor`, per confermare che `1.1.1.1` manca, e `ping 198.51.100.37`, per capire se il problema è la linea Internet o il tunnel. Se il ping risponde, si guarda `show crypto ikev2 sa`. Rileggi [66.7](#l66_7).

<a id="s-v-l66-06"></a>
### Soluzione V-L66-06

**Risposta corretta: D.**

- **A.** Protegge solo il negozio.
- **B.** Protegge solo `192.168.10.0` e `192.168.11.0`: è la regola dell'officina che è stata colta di sorpresa dalla terza sede.
- **C.** Protegge un solo server, e solo in HTTPS.
- **D.** Corretta: copre tutto il blocco privato `192.168.0.0/16`, sedi future comprese. Dopo il `permit` finale non verrebbe mai letta.

<a id="s-v-l66-07"></a>
### Soluzione V-L66-07

**Falso.** Il numero di VLAN vale dentro gli switch collegati fra loro in trunk. Fra le due città ci sono due router e un tunnel di livello 3: i broadcast si fermano al primo router. Infatti le due VLAN 10 hanno reti IP diverse, `192.168.10.160/27` e `192.168.30.160/28`. Il numero uguale è una convenzione utile a chi legge.

<a id="s-v-l66-08"></a>
### Soluzione V-L66-08

Servono 20 indirizzi: una `/27` (30 host). La voce riservata e il blocco libero sono **contigui** e insieme formano `192.168.30.224/27`, con 224 multiplo di 32. Si assegna al BANCO quel blocco e la vecchia `.160/28` diventa la riserva. Vanno cambiati: la sottointerfaccia `.10`, il pool e le esclusioni, l'indirizzo della stampante, la riga `TELECAMERE-IN` che nomina `192.168.30.160 0.0.0.15`, la riga nell'ACL ARP, `access-list 1` (la nuova rete non rientra nelle tre righe), il piano degli indirizzi. Una risposta diversa, per esempio una seconda VLAN per i PC nuovi nella `.240/28`, è accettabile se elenca le modifiche alle ACL. Rileggi [66.4](#l66_4).

<a id="s-v-l66-09"></a>
### Soluzione V-L66-09

**Risposta corretta: B.**

- **A.** `/28`: 14 host.
- **B.** Corretta: `/27`, 32 indirizzi meno 2, cioè esattamente 30.
- **C.** `/26`: 62 host, il doppio del necessario.
- **D.** `/29`: 6 host.

Il margine è zero: in un progetto vero chiederesti se la rete crescerà. Rileggi [17.2 in L17](L17_subnetting_3.md#l17_2).

<a id="s-v-l66-10"></a>
### Soluzione V-L66-10

**Risposta corretta: D.**

- **A.** La DAI non sa che cos'è una stampante: guarda le coppie IP–MAC.
- **B.** Quella è la port security, e il messaggio nel log sarebbe diverso.
- **C.** Un indirizzo fisso non ha lease.
- **D.** Corretta: non ha chiesto l'indirizzo in DHCP, quindi il registro non la conosce. Per gli indirizzi fissi serve una riga in `arp access-list`, collegata con `ip arp inspection filter`.

Rileggi [58.6 in L58](L58_snooping_dai.md#l58_6).

<a id="s-v-l66-11"></a>
### Soluzione V-L66-11

**Risposta corretta: A.**

- **A.** Corretta: chi non è scelto dall'ACL esce senza traduzione, con un indirizzo privato, e la risposta non torna.
- **B.** Senza `ip nat outside` non navigherebbe nemmeno il banco.
- **C.** Quella riga è una sola e vale per tutte le VLAN: un errore lì si vedrebbe anche dal banco.
- **D.** La default è la stessa per tutte le VLAN.

Rileggi [45.5 in L45](L45_nat.md#l45_5).

<a id="s-v-l66-12"></a>
### Soluzione V-L66-12

**Risposta corretta: C.**

- **A.** La distanza confronta route per lo **stesso** prefisso. Qui i prefissi sono diversi.
- **B.** La `/16` contiene l'indirizzo, ma la `/27` è più specifica.
- **C.** Corretta: prima il prefisso più lungo, poi, a parità, la distanza.
- **D.** Il bilanciamento avviene fra percorsi equivalenti per la stessa rete.

Rileggi [34.4 in L34](L34_router_decide.md#l34_4) e [37.7 in L37](L37_statiche_ipv4.md#l37_7).

---

<a id="l66_k"></a>
## 66.16 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L66-01 | Requisito, vincolo, soluzione? | Che cosa deve essere possibile; limite non scelto da te; un modo di ottenerlo |
| K-L66-02 | Perché gli indirizzi si progettano per primi? | Sono dappertutto (gateway, pool, ACL, routing): cambiarli dopo costa molto |
| K-L66-03 | 50 clienti in sala: perché non una /26? | Circa 75 dispositivi, più i lease di chi è uscito; la /26 ha 62 host |
| K-L66-04 | Quando preferire GRE over IPsec a un VTI `ipsec ipv4`? | Quando lo stesso tunnel deve portare anche IPv6 (e OSPFv3) |
| K-L66-05 | `%TUN-5-RECURDOWN`: causa? | La strada verso l'altro capo del tunnel passa dal tunnel stesso |
| K-L66-06 | A che cosa serve una route statica verso `Null0` in una sede con VPN? | A tunnel caduto scarta il traffico per le reti interne invece di mandarlo su Internet |
| K-L66-07 | Che cosa va ricontrollato nelle sedi vecchie quando ne apri una nuova? | Le ACL (il `permit` finale), AAA, monitoraggio, controller, inventario |
| K-L66-08 | Le tre famiglie di prove di un collaudo? | Devono riuscire, devono fallire, guasti provocati |
| K-L66-09 | Perché gli AP di una sede remota in FlexConnect? | I dati escono in loco; con il collegamento giù i client già collegati continuano, almeno fino alla scadenza della sessione |
| K-L66-10 | Un router che fa da server DNS ha una porta su Internet: che cosa filtri? | Le richieste DNS dall'esterno, altrimenti risponde a chiunque |

---

<a id="l66_f"></a>
## Fonti della lezione

- D. Farinacci e altri, *Generic Routing Encapsulation (GRE)*, RFC 2784, 2000.
- S. Kent, *IP Encapsulating Security Payload (ESP)*, RFC 4303, 2005 (imbottitura e campi usati nel calcolo delle dimensioni).
- Y. Rekhter e altri, *Address Allocation for Private Internets*, RFC 1918, 1996.
- J. Moy, *OSPF Version 2*, RFC 2328, 1998.
- Cisco, *IP Routing Configuration Guide*, IOS XE 17.x, capitolo «Implementing Tunnels» (tunnel GRE); *Security and VPN Configuration Guide*, IOS XE 17.x, capitoli «IPsec Virtual Tunnel Interfaces» (`tunnel protection`) e «Configuring Internet Key Exchange Version 2».
- Cisco Networking Academy, attività *Packet Tracer* 7.2.2.3 *Configuring GRE* (tunnel e statiche verso il next hop del tunnel), copia dell'Università Sriwijaya: <https://ccna.ilkom.unsri.ac.id/4/course/files/7.2.2.3%20Packet%20Tracer%20-%20Configuring%20GRE%20Instructions.pdf>.
- Cisco, *Cisco Catalyst 9800 FlexConnect Branch Deployment Guide*.
- Cisco, *Cisco Wireless Controller Configuration Guide*, 8.10, capitolo *FlexConnect* (client già collegati e nuovi accessi senza controller).
- Cisco Packet Tracer, guida in linea, elenco dei comandi del 4331 (comandi disponibili sulle interfacce tunnel, `crypto`).

Reti, maschere, wildcard, prefissi IPv6 e dimensioni dei pacchetti sono stati controllati con Python. Gli output sono ricostruiti sulla configurazione mostrata, non presi da un apparato. I MAC che cominciano con `0200` sono inventati. Il comportamento di Packet Tracer va verificato sulla versione in uso. L'obbligo delle dotazioni invernali dipende dalle ordinanze locali; in Italia va di solito dal 15 novembre al 15 aprile.

---

[← Lezione 65 · Metodo di troubleshooting e catture](L65_troubleshooting.md) · [Indice](../README.md#indice) · [Lezione 67 · Documentazione e vita della rete →](L67_documentazione.md)
