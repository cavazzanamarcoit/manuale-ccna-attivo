<a id="l76"></a>
# Lezione 76 · Il mestiere

*Parte XI · Oltre l'esame*

| | |
| --- | --- |
| **Durata** | Circa due ore. La pausa naturale è dopo il paragrafo 76.4. |
| **Ti serve** | Il quaderno di bordo, **dalla prima pagina**. Packet Tracer solo per l'attività 76.7. |
| **Prima di questa lezione** | Tutto il libro. In particolare [L67](L67_documentazione.md#l67) (documentazione e gestione delle modifiche) e [L73](L73_sicurezza_avanzata.md#l73) (802.1X in modalità di osservazione). |
| **Esame CCNA v2.0** | Oltre l'esame. Qui si parla di come si lavora su una rete che serve a qualcuno, e di che cosa viene dopo il CCNA. |

**Alla fine di questa lezione saprai:**

1. portare una modifica rischiosa dall'idea alla chiusura: fasi, **criteri di arresto**, ritorno, verifica;
2. condurre una **revisione dopo** un problema, cercando le cause e non i colpevoli;
3. tenere un **registro delle decisioni**, oltre ai documenti dello stato della rete;
4. leggere la mappa delle certificazioni dopo il CCNA e le regole per mantenerle, sapendo quali dati vanno ricontrollati;
5. scegliere il tuo prossimo passo con criteri tuoi;
6. misurare la strada che hai fatto dalla prima pagina del quaderno.

---

<a id="l76_1"></a>
## 76.1 Il problema di oggi: Marta assume una sistemista

Lunedì 4 settembre 2028, ore 8:30. Nell'ufficio di Marta c'è una scrivania in più.

> «Tre sedi, quattro router, quattro switch, telefoni, telecamere, un controller, un server di gestione. Il tecnico viene due giorni al mese. Così non si regge più.»

Ha assunto **Sara Galli**, sistemista. Ha qualche anno di lavoro in un'azienda di trasporti, ha preso il CCNA l'anno scorso, conosce bene i server Linux e meno le reti di una piccola impresa. Marta la presenta, poi si volta verso di te: «Le prime settimane le passa con te».

Sara ha già letto la cartella della documentazione (L67). Ha una domanda pronta: «Ho visto che sulla scrivania di Marta c'è 802.1X in modalità di osservazione da quasi tre mesi. Lo chiudiamo?».

È il lavoro lasciato aperto in [73.8](L73_sicurezza_avanzata.md#l73_8): la prova su una porta, poi le altre, poi la chiusura. È anche il modo migliore per mostrare a Sara **come** si lavora qui.

<a id="l76_p"></a>
### Prova a indovinare

<a id="p-l76-01"></a>
**Prova a indovinare · P-L76-01** · *previsione*

Una persona esperta arriva in una rete che non conosce. Che cosa conviene che faccia nella prima settimana?

- **A.** Rifare subito le configurazioni con il suo stile, finché è fresca.
- **B.** Aspettare un mese senza toccare niente.
- **C.** Sostituire gli apparati con quelli che conosce meglio.
- **D.** Verificare i documenti sugli apparati, poi una modifica piccola.

<a id="p-l76-02"></a>
**Prova a indovinare · P-L76-02** · *previsione*

Una modifica è andata quasi bene: un telefono è rimasto muto per venti minuti, poi l'hai sistemato. Che cosa scrivi nella revisione?

- **A.** Niente: il problema è risolto.
- **B.** Il nome di chi ha sbagliato, perché non ricapiti.
- **C.** I fatti, le cause, che cosa cambia.
- **D.** Che la prossima volta la modifica si farà di notte.

Le risposte arriveranno nei paragrafi 76.2 e 76.3.

<a id="l76_r"></a>
### Cosa ti serve già sapere

<a id="r-l76-01"></a>
**Controllo lampo · R-L76-01**

Quali sono le cinque parti del foglio di una modifica?

<details>
<summary>Riscontro</summary>

Richiesta, rischio, finestra, piano di ritorno, verifica. Rileggi [67.6 in L67](L67_documentazione.md#l67_6).

</details>

<a id="r-l76-02"></a>
**Controllo lampo · R-L76-02**

Che cosa fa `authentication open` su una porta con 802.1X? E che cosa succede togliendola?

<details>
<summary>Riscontro</summary>

Con la riga, la porta chiede le credenziali e registra l'esito, ma lascia passare anche chi non si autentica: è la **modalità di osservazione**. Togliendola, chi non si autentica (né con 802.1X né con il MAB) resta fuori. Rileggi [73.5 in L73](L73_sicurezza_avanzata.md#l73_5).

</details>

<a id="r-l76-03"></a>
**Controllo lampo · R-L76-03**

Perché un piano di ritorno si scrive **prima** della modifica?

<details>
<summary>Riscontro</summary>

Perché quando serve sei sotto pressione: il telefono suona e la gente aspetta. Il ritorno va pensato quando sei calmo, e se possibile provato. Rileggi [67.6 in L67](L67_documentazione.md#l67_6) e [48.7 in L48](L48_configurazioni_software.md#l48_7).

</details>

---

<a id="l76_2"></a>
## 76.2 Una modifica dall'inizio alla fine

Ecco la risposta a **P-L76-01**: è la **D**. Leggere e **verificare** la documentazione è il modo più rapido per conoscere la rete, e intanto si scoprono gli errori dei documenti. Una modifica piccola, fatta con le regole della casa, insegna come si lavora. Rifare tutto con il proprio stile (**A**) mescola cambiamenti diversi e rende impossibile capire che cosa ha rotto che cosa. Aspettare un mese (**B**) spreca chi è appena arrivato. Cambiare gli apparati (**C**) è una decisione da prendere con dati e preventivi, non per abitudine.

Con Sara prendete la chiusura di 802.1X sulle prime tre scrivanie dell'ufficio, quelle osservate da più tempo. Quella di Paola (Gi1/0/4, da [L65](L65_troubleshooting.md#l65)) e quella di Sara (Gi1/0/10, una delle porte che erano al parcheggio) hanno la modalità di osservazione da pochi giorni: le chiuderete più avanti, con un foglio loro. Nella tabella di [67.6](L67_documentazione.md#l67_6) la modifica è **nuova** e tocca più di un posto di lavoro: vale almeno la casella di mezzo, foglio completo e prova in laboratorio. Voi aggiungete anche qualcuno sul posto, come nella casella più seria: se qualcosa va storto, tre scrivanie restano senza rete.

Prima di scriverlo, si guardano i dati raccolti in osservazione.

<a id="es-l76-01"></a>
**Esempio svolto · ES-L76-01** · che cosa dicono tre mesi di osservazione

Sul server RADIUS Sara filtra gli esiti delle porte `Gi1/0/1`–`Gi1/0/3` e `Gi1/0/6` dell'ultima settimana. Riassunto (inventato, ma tipico):

| Porta | Dispositivo | Metodo | Esito | Con la porta chiusa |
| --- | --- | --- | --- | --- |
| Gi1/0/1 | PC di Marta | 802.1X | riuscito | entra |
| Gi1/0/1 | telefono | MAB | riuscito, dominio VOCE | entra |
| Gi1/0/2 | PC 2 | 802.1X | **nessuna risposta**, poi MAB **fallito** | **fuori** |
| Gi1/0/2 | telefono | MAB | riuscito | entra |
| Gi1/0/3 | PC 3 | 802.1X | riuscito | entra |
| Gi1/0/3 | telefono | MAB | **fallito**: MAC sconosciuto | **fuori** |
| Gi1/0/6 | stampante | MAB | riuscito | entra |

**Domanda:** si può chiudere sabato?

1. **PC 2.** Non risponde a 802.1X: il servizio di autenticazione cablata del PC non è acceso. Si attiva e si prova un accesso prima di sabato.
2. **Telefono della Gi1/0/3.** MAC sconosciuto: non è nell'elenco del server. Guardi l'inventario: il telefono è stato **sostituito** a luglio dal fornitore del centralino, e nessuno l'ha registrato. Si aggiunge il MAC nuovo.
3. **Stampante.** Entra con il MAB. Resta nella VLAN dell'ufficio finché non avrà una zona sua ([CG-L73-01](L73_sicurezza_avanzata.md#cg-l73-01)): un motivo in più per chiuderla dopo le scrivanie.

Due dispositivi su sette sarebbero rimasti fuori. Senza le settimane di osservazione li avresti scoperti lunedì mattina, uno per telefonata.

**Il ragionamento in breve:** la chiusura si decide sui dati di quello che **succederebbe**, non sulla speranza che vada bene.

Sistemati i due casi, Sara scrive il foglio. Nuove, rispetto a L67, sono tre righe: le **fasi**, i **criteri di arresto**, la **comunicazione**.

<a id="t-l76-01"></a>
**Tabella 76.1 · T-L76-01** · il foglio della chiusura di 802.1X

| Voce | Contenuto |
| --- | --- |
| **Richiesta** | Marta, 4/9/2028: le prese dell'ufficio accettano solo dispositivi riconosciuti (piano di 73.8) |
| **Modifica** | `SW1-UFFICIO`, porte Gi1/0/1–3: `no authentication open`. La riserva per il server fuori servizio (sotto) è già in funzione dal sabato prima, con un foglio suo. Nessun'altra riga |
| **Rischio** | medio. Chi non è riconosciuto resta senza rete; se il server RADIUS non risponde, **nessuno** entra. Mitigazioni: i casi di ES-L76-01 risolti; regola per il server fuori servizio (sotto); console a portata di mano |
| **Fasi** | 1) Gi1/0/1, la scrivania di Marta; 2) solo quando tutte le prove della prima porta sono riuscite, Gi1/0/2 e Gi1/0/3. La stampante, Gi1/0/6, in un secondo momento |
| **Finestra** | sabato 23/9, 9:00–11:00, ufficio chiuso. Presenti Sara e tu |
| **Criteri di arresto** | si torna indietro su **tutte** le porte se: un PC o un telefono riconosciuto in osservazione non entra e la causa non è chiara entro 15 minuti; oppure alle 10:45 le prove non sono finite |
| **Ritorno** | `authentication open` sulle porte toccate: una riga, preparata in un file. Copia della configurazione presa alle 9:00 |
| **Verifica** | per ogni porta: `show authentication sessions` con `Authorized` (abbreviato in `Auth` nella tabella riassuntiva); il PC apre il gestionale e stampa; telefonata di prova. Poi: un portatile **non** registrato resta fuori (la prova che deve **fallire**) |
| **Comunicazione** | venerdì, a chi usa le scrivanie: «da lunedì, se il PC non entra in rete, chiamate Sara; non spostate i cavi». Lunedì alle 8 Sara è in ufficio |
| **Chiusura** | salvataggio, copia nel repository, documento delle porte aggiornato, voce nel registro delle modifiche |

**Il server che non risponde.** È la domanda di [73.5](L73_sicurezza_avanzata.md#l73_5): con `SRV-GESTIONE` spento, una porta chiusa non apre più. Le strade sono due: un secondo server RADIUS, o una regola che, quando il server è irraggiungibile, mette la porta in una VLAN prestabilita (*critical VLAN*). Nello stile di comandi di L73, sulla porta si scrivono tre righe:

```
SW1-UFFICIO(config-if)# authentication event server dead action authorize vlan 10
SW1-UFFICIO(config-if)# authentication event server dead action authorize voice
SW1-UFFICIO(config-if)# authentication event server alive action reinitialize
```

La prima ammette il PC nella VLAN 10. La seconda fa lo stesso per il **telefono**, nella sua VLAN voce: dimenticarla vuol dire telefoni muti proprio durante un guasto. La terza rifà le autenticazioni quando il server torna. Prima di contarci, vanno verificate sul modello e sulla versione dello switch, e provate in laboratorio spegnendo il servizio RADIUS. Marta sceglie la VLAN di riserva: un secondo server, per poche scrivanie, oggi non vale la spesa. Il rischio accettato va nel registro (76.4).

> **Errore tipico · Il criterio di arresto deciso sul momento.** Alle 10:40 manca una prova, la soluzione «è quasi trovata», e tornare indietro sembra una sconfitta. È esattamente il momento in cui si prendono le decisioni peggiori. Per questo il criterio si scrive **prima**, con un orario, e si rispetta. Tornare indietro secondo il piano non è un fallimento: è il piano che funziona.

<a id="q-l76-01"></a>
**Ferma e prova · Q-L76-01** · *scelta singola*

Alle 9:40, dopo la prima fase, il PC di Marta entra, il telefono no: il server lo vede con il MAB, risponde di sì, ma il telefono resta senza linea. Il criterio dice 15 minuti. Alle 9:55 la causa non è chiara. Che cosa fate?

- **A.** Si torna indietro su Gi1/0/1, come previsto.
- **B.** Si va avanti con le altre porte: il PC funziona.
- **C.** Si spegne 802.1X su tutto lo switch con `no dot1x system-auth-control`.
- **D.** Si prova ancora un'ora: la finestra dura fino alle 11.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: si applica il ritorno scritto, una riga, e si cerca la causa a mente fredda, in laboratorio. Un indizio da controllare: il server deve dire allo switch che quel dispositivo è un **telefono**, con l'attributo di [73.5](L73_sicurezza_avanzata.md#l73_5); sul server, il profilo di quel telefono potrebbe non averlo.
- **B.** Estenderesti il guasto ad altri due telefoni.
- **C.** È un ritorno che **non** era nel piano e tocca molto di più del necessario.
- **D.** È il criterio deciso sul momento, quello che l'errore tipico descrive.

</details>

Nella storia, il telefono entra al primo colpo. La prima fase si chiude alle 9:35, la seconda alle 10:20. Il portatile di prova resta fuori, come deve. Sara salva, copia, aggiorna i documenti.

---

<a id="l76_3"></a>
## 76.3 Lunedì mattina: la revisione dopo

Lunedì 25 settembre, 8:10. Squilla il cellulare di Sara: il telefono della terza scrivania è muto. Sullo switch:

```
SW1-UFFICIO# show authentication sessions interface GigabitEthernet1/0/3
Interface    MAC Address    Method  Domain  Status  Fg  Session ID
--------------------------------------------------------------------------------
Gi1/0/3      001a.2b3c.77e1 dot1x   DATA    Auth        C0A80AE2000000…
Gi1/0/3      6c41.0e88.12a4 mab     UNKNOWN Unauth      C0A80AE2000000…
```

(Output ricostruito.) Il PC c'è; il secondo dispositivo, con un MAC mai visto, non è riconosciuto. È un telefono. Sabato pomeriggio, a modifica chiusa, il fornitore del centralino è passato a cambiare un apparecchio «difettoso»: un intervento fissato da settimane, di cui nessuno vi aveva avvisato.

Sara non torna indietro su tutto: il criterio di arresto valeva per la finestra di sabato. Ora il guasto è **uno**, la causa è chiara, e la correzione è piccola. Aggiunge il MAC nuovo al server, fa ripartire l'autenticazione con `clear authentication sessions interface GigabitEthernet1/0/3`, e alle 8:30 il telefono suona.

Fine? Quasi. Il guasto è riparato; la **causa** è ancora lì. Il prossimo telefono sostituito farà la stessa cosa.

<a id="t-l76-02"></a>
**Tabella 76.2 · T-L76-02** · la revisione del 25 settembre, su una pagina

| Domanda | Risposta |
| --- | --- |
| **Che cosa è successo** | telefono della scrivania 3 muto dalla sostituzione di sabato pomeriggio; in orario di lavoro, dalle 8:00 alle 8:30 di lunedì |
| **Impatto** | una linea per mezz'ora; nessuna chiamata persa (inoltro sul cellulare di Marta) |
| **Come ce ne siamo accorti** | una telefonata dell'utente. Nessun allarme |
| **Causa diretta** | MAC del telefono nuovo non registrato nel server RADIUS |
| **Perché le difese non l'hanno fermato** | la sostituzione è avvenuta senza avvisare, e l'elenco del MAB si aggiorna a mano |
| **Che cosa cambia** | 1) al fornitore del centralino: ogni sostituzione si comunica **prima** a Sara (responsabile: Marta, entro venerdì); 2) l'elenco del MAB si ricava dall'inventario e non si scrive a parte (Sara, ottobre); 3) un allarme quando una porta di una scrivania resta con un dispositivo non autorizzato per più di 10 minuti (Sara, ottobre) |

Ecco la risposta a **P-L76-02**: è la **C**. «Risolto» (**A**) vuol dire che il sintomo è sparito: tra un mese torna. Il colpevole (**B**) non c'è, e cercarlo insegna una cosa sola: nascondere gli errori, così la prossima revisione avrà meno informazioni. Le aziende la chiamano revisione **senza colpe** (*blameless*). La notte (**D**) non c'entra: la sostituzione sarebbe arrivata lo stesso.

Nota la terza azione: lega la revisione a quello che hai imparato in [75.7](L75_osservare.md#l75_7). La prima segnalazione è arrivata da una persona, e un buon allarme può arrivare prima di lei.

> **Nel mondo reale · Quanto deve essere grande una revisione?** Proporzionata. Per mezz'ora di telefono muto basta una pagina, scritta in venti minuti. Per una sede ferma un giorno servono una riunione e una cronologia precisa (L46, gli orologi). Il formato non cambia: che cosa, impatto, causa, perché le difese non hanno funzionato, che cosa cambia, chi e quando.

<a id="q-l76-02"></a>
**Ferma e prova · Q-L76-02** · *scelta multipla (più risposte giuste)*

Quali sono buone **azioni** di una revisione? Seleziona tutte le risposte corrette.

- **A.** «Stare più attenti.»
- **B.** «L'elenco del MAB si ricava dall'inventario, ogni notte.»
- **C.** «Il fornitore comunica le sostituzioni a Sara prima di farle. Responsabile: Marta, entro venerdì.»
- **D.** «Sospendere il fornitore del centralino.»
- **E.** «Allarme se una porta delle scrivanie ha un dispositivo non autorizzato per più di 10 minuti.»

<details>
<summary>Riscontro</summary>

**Risposte corrette: B, C, E.**

- **A.** Non si può verificare né assegnare: è un augurio.
- **B.** Corretta: toglie il passaggio a mano che si è dimenticato.
- **C.** Corretta: concreta, con un responsabile e una data.
- **D.** Punisce e non cambia il modo di lavorare: il prossimo fornitore farebbe lo stesso, se nessuno gli ha chiesto altro.
- **E.** Corretta: la prossima volta lo sapete prima dell'utente.

</details>

---

<a id="l76_4"></a>
## 76.4 Documentare il perché

Mercoledì 27 Sara ha già verificato metà della documentazione sugli apparati, come avevi fatto tu con il quaderno a quadretti ([67.1](L67_documentazione.md#l67_1)). Ha trovato due descrizioni vecchie, e le ha corrette con una richiesta ciascuna. Poi arriva una domanda che nessun documento risolve:

> «Perché `R2-OFFICINA` non ha IPv6? Perché la gestione è un /28, se è già piena? Non dico che sia sbagliato. Vorrei sapere se posso cambiarlo.»

La documentazione di L67 descrive **com'è** la rete. Non dice **perché** è così, né quali alternative avete scartato. La risposta sta nella testa di chi c'era, e un giorno quella testa sarà altrove.

<a id="t-l76-03"></a>
**Tabella 76.3 · T-L76-03** · tre tipi di documenti

| Tipo | Risponde a | Esempi in officina | Quando si aggiorna |
| --- | --- | --- | --- |
| **Stato** | com'è adesso? | schemi, piano degli indirizzi, inventario, configurazioni (L67) | a ogni modifica |
| **Procedure** | come si fa? | aggiungere un PC, ripristinare uno switch, aprire la porta di servizio | quando cambia il modo di fare, o quando una procedura non ha funzionato |
| **Decisioni** | perché è così? | ogni scelta che qualcuno, un giorno, vorrà rimettere in discussione | quando si decide, e mai più: si aggiunge una decisione nuova che sostituisce la vecchia |

Il **registro delle decisioni** è il più economico dei tre. Ogni voce sta in poche righe.

<a id="t-l76-04"></a>
**Tabella 76.4 · T-L76-04** · due voci del registro (ricostruite da Sara con te)

| Campo | Voce 7 | Voce 19 |
| --- | --- | --- |
| **Data e chi** | 2027 (L42), Marta e il tecnico | 23/9/2028, Marta, Sara, tu |
| **Decisione** | `R2-OFFICINA` protegge il traffico interno; Internet, carrozzeria e IPv6 restano su R1 | con il server RADIUS irraggiungibile, sulle porte delle scrivanie i PC entrano nella VLAN 10 e i telefoni nella VLAN voce |
| **Alternative scartate** | due router alla pari con due uscite | secondo server RADIUS; porte chiuse senza eccezioni |
| **Motivo** | costo e semplicità; una sola linea Internet a quel tempo | poche scrivanie: il secondo server costa più del rischio |
| **Conseguenze accettate** | se R1 si ferma, si fermano Internet e le altre sedi (in parte superata da L70) | col server spento, chi è alla presa entra senza controllo |
| **Da rivedere se** | arriva una seconda linea (arrivata: vedi voce 15) | le scrivanie diventano più di dieci, o arriva un secondo server |

La riga «da rivedere se» risponde alla domanda di Sara: sì, si può cambiare, e il registro dice **quando** ha senso farlo. Alla voce 7 la condizione si è già avverata con la seconda linea di L70, e la voce 15 lo racconta: è la prova che il registro va riletto, non solo scritto.

E la VLAN di gestione piena? In [67.9](L67_documentazione.md#l67_9) era già fra i lavori aperti. Sara lo prende come suo primo progetto, e la prima riga della richiesta che scrive è: «Prima di cambiare il /28, elencare tutte le regole che lo nominano». Ce ne sono parecchie: `GESTIONE-VTY` su ogni apparato, l'ACL `PROTEGGI-GESTIONE` di [73.6](L73_sicurezza_avanzata.md#l73_6), la ACL 10 di SNMP. Ha capito come si lavora qui.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: che cosa aggiunge un criterio di arresto al piano di ritorno? Quali sono i campi di una voce del registro delle decisioni?

<a id="ct-l76-01"></a>
**Caso tuo · CT-L76-01** · il primo giorno di Sara, se fosse andato male

*(Variante inventata della storia.)* Immagina che Sara, il primo giorno, avesse fatto così: tolto `authentication open` da tutte le porte alle 11 di quel lunedì, senza foglio, «perché tanto l'osservazione dice che va». Alle 11:05 due PC e un telefono sono fuori. Lei rimette la riga, ma solo su due porte, e va a pranzo.

1. Elenca **quattro** errori di metodo, usando le parti del foglio.
2. Che cosa è rimasto in uno stato pericoloso alle 11:10?
3. Scrivi la revisione in sei righe, senza colpe. Quali azioni proponi?

<details>
<summary>Soluzione</summary>

1. Nessun **rischio** valutato (l'osservazione mostrava due dispositivi fuori); **finestra** in orario di lavoro, senza avvisare nessuno; nessun **criterio di arresto** né **ritorno** scritto, tanto che il ritorno è stato parziale; nessuna **verifica** finale e nessuna **chiusura** (documenti, registro). Anche le **fasi** mancano: tutte le porte insieme.
2. Una porta chiusa con un dispositivo fuori, e nessuno che lo sa. In più la configurazione attiva non corrisponde a nessun documento: è la deriva di [67.8](L67_documentazione.md#l67_8).
3. Una traccia: «Lunedì, 11:00–11:40, due PC e un telefono senza rete. Causa diretta: chiusura di 802.1X senza risolvere i casi noti dell'osservazione. Perché è successo: per le modifiche nuove la procedura di 67.6 esisteva, ma non c'era l'abitudine di usarla, e nessuno ha chiesto il foglio. Azioni: le modifiche alle porte si fanno su un foglio rivisto da una seconda persona; la prima settimana, ogni modifica si fa in due». L'azione riguarda il modo di lavorare, non Sara.

</details>

---

<a id="l76_5"></a>
## 76.5 Dopo il CCNA: la mappa

Giovedì, a pranzo, Sara chiede: «Tu che cosa fai dopo? Io pensavo a un CCNP, ma non so quale».

Prima una premessa che vale per tutto il paragrafo. Certificazioni, esami, prezzi e regole **cambiano**, a volte da un anno all'altro. I dati qui sotto sono stati controllati sui siti ufficiali il **22 dicembre 2026**. Se li leggi dopo, considerali un punto di partenza da verificare: «da controllare sul sito ufficiale» vale per ogni riga.

<a id="f-l76-01"></a>
**Figura 76.1**

![Mappa a quattro livelli delle certificazioni Cisco: ingresso, associate, professional, expert. Dal CCNA salgono le strade professional per area, ciascuna con un esame di base e uno di specializzazione. Da tutte le aree tranne Cybersecurity si può proseguire verso il CCIE; il CCDE è una strada a parte. Tutte le certificazioni associate e professional durano tre anni e si rinnovano con crediti di formazione o con un esame.](../figure/L76/F-L76-01.svg)

I livelli delle certificazioni Cisco e le principali strade dopo il CCNA, al 22 dicembre 2026. Le frecce indicano percorsi consigliati, non obblighi.

<a id="t-l76-05"></a>
**Tabella 76.5 · T-L76-05** · le strade principali (verifica del 22/12/2026)

| Certificazione | Esami | Note |
| --- | --- | --- |
| **CCNA** | 200-301 | 120 minuti, 300 USD più le tasse; nessun prerequisito; versione 1.1 fino al 2 febbraio 2027, versione 2.0 dal 3 febbraio 2027 |
| **CCNA Automation** | 200-901 CCNAAUTO | si chiamava DevNet Associate fino al 3 febbraio 2026; 120 minuti, 300 USD |
| **CCNA Cybersecurity** | 200-201 CCNACBR | si chiamava CyberOps Associate; 120 minuti, 300 USD |
| **CCNP Enterprise** | 350-401 ENCOR più **uno** fra 300-410 ENARSI, 300-415 ENSDWI, 300-420 ENSLD, 300-435 ENAUTO, 300-440 ENCC, 300-445 ENNA | l'esame di base dura 120 minuti, 400 USD; quelli di specializzazione 90 minuti, 300 USD. ENAUTO compare anche nel percorso Automation |
| **CCNP Security** | 350-701 SCOR più uno di specializzazione | SCOR in versione 2.0 dal 27 agosto 2026 |
| **CCNP Automation** | 350-901 AUTOCOR più uno | ex DevNet Professional |
| **CCNP Cybersecurity** | 350-201 CBRCOR più uno | ex CyberOps Professional |
| **Altre CCNP** | Data Center 350-601, Service Provider 350-501, Collaboration 350-801, Wireless 350-101 WLCOR | ciascuna con il suo esame di specializzazione |
| **CCIE** | l'esame di base della propria area, più un **laboratorio** pratico di un giorno | laboratorio 1600 USD, 1900 in alcune sedi mobili; sedi e prenotazioni sul sito. Esiste per tutte le aree delle CCNP, tranne Cybersecurity |
| **CCDE** (progettazione di reti) | 400-007, scritto, più una prova **pratica** di otto ore | livello expert come il CCIE, ma non passa dall'esame di base di un'area. Scritto 120 minuti, 450 USD; pratica 1600 USD |
| **CCST** (ingresso) | per esempio 100-150 Networking | 125 USD; pensate per chi comincia. Quelle ottenute dal 15 luglio 2025 durano **cinque** anni e si rinnovano solo con un esame |

I prezzi sono in dollari, al netto delle tasse; quello che paghi nel tuo paese può essere diverso.

**Restare certificati.** Le regole valgono per CCNA e CCNP:

- la certificazione dura **tre anni**;
- si rinnova **prima** della scadenza in uno di due modi: superando di nuovo l'esame o uno di livello più alto (per il CCNP: un esame di base, oppure due di specializzazione), oppure raccogliendo **crediti di formazione continua** (*Continuing Education*, CE): 30 per il CCNA, 80 per il CCNP. Anche gli esami valgono crediti: 30 uno di livello associate, 40 uno di specializzazione, 80 uno di base;
- se la scadenza passa, non c'è proroga: si ricomincia dall'esame;
- i tre anni ripartono dal giorno in cui soddisfi il requisito.

Due regole sugli esami: se non superi un esame, puoi ripeterlo dopo **5 giorni** (30 per il laboratorio del CCIE); un esame già superato non si può ripetere prima di **180 giorni**.

**Fuori da Cisco.** CompTIA **Network+** (esame N10-009, valida tre anni, rinnovabile con crediti) copre le basi senza legarsi a un costruttore. Le certificazioni dei grandi fornitori di cloud e quelle su Linux sono utili a chi lavora vicino ai server: per esami e regole, da controllare sui siti dei singoli enti.

<a id="cg-l76-01"></a>
**Caso guidato · CG-L76-01** · la scadenza di Sara

Sara ha superato il CCNA il 15 giugno 2027. Completa.

1. Senza fare niente, la certificazione scade il **____**.
2. Per rinnovarla con i crediti ne servono **____**. Se a giugno 2030 ne ha 22, le mancano **____**, da ottenere entro la scadenza.
3. Se a maggio 2030 supera l'esame di base del CCNP Enterprise, il CCNA si rinnova? **____**. Fino a quando? **____**.
4. Se si accorge della scadenza il 20 giugno 2030, che cosa deve fare? **____**.

<details>
<summary>Riscontro</summary>

1. **15 giugno 2030**: tre anni dal superamento.
2. **30**; le mancano **8**.
3. **Sì**: un esame di livello più alto rinnova anche il CCNA. Per **tre anni dalla data dell'esame**, cioè fino a maggio 2033.
4. **Rifare l'esame** CCNA: dopo la scadenza non ci sono proroghe.

</details>

**Lavoro e stipendi.** Qui il libro non promette niente, e diffida di chi lo fa. Una certificazione dice che hai superato un esame; non garantisce un posto né una cifra. Ciò che offrono le aziende dipende dal paese, dalla città, dal settore, dal periodo e da te. Quello che puoi fare è guardare **annunci veri** della tua zona: quali ruoli cercano (tecnico di assistenza, tecnico di rete, sistemista, operatore di un centro di monitoraggio), che cosa chiedono, e quante volte nominano una certificazione o l'esperienza pratica.

<a id="q-l76-03"></a>
**Ferma e prova · Q-L76-03** · *scelta singola*

Sara deve scegliere fra CCNP Enterprise e CCNP Security. Quale criterio ha più senso?

- **A.** Quella con più esami, perché vale di più.
- **B.** Quella che serve al lavoro che vuole fare.
- **C.** Quella con l'esame più economico.
- **D.** Quella che ha scelto un collega, così studiano insieme.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** Hanno la stessa struttura: un esame di base e uno di specializzazione.
- **B.** Corretta: guarda gli annunci della tua zona e il lavoro di oggi, e prova prima qualche laboratorio delle due: ti dice anche se quell'argomento ti piace abbastanza da studiarlo per mesi.
- **C.** Il costo conta, ma i prezzi sono uguali e non è l'esame la spesa maggiore: è il tempo.
- **D.** Il collega ha un altro lavoro e altri interessi.

</details>

<a id="q-l76-04"></a>
**Ferma e prova · Q-L76-04** · *vero o falso, con motivazione*

«Se la certificazione scade di una settimana, basta raccogliere i crediti mancanti e chiedere la proroga.»

<details>
<summary>Riscontro</summary>

**Falso.** Secondo le regole verificate il 22/12/2026, il rinnovo va completato **prima** della scadenza e non esistono proroghe: dopo, si ricomincia dall'esame. I crediti hanno anche loro una validità e vanno registrati con le procedure del programma.

</details>

---

<a id="l76_6"></a>
## 76.6 Chiedi a chi l'ha costruita

Venerdì, alle sei. Sara chiude il portatile e fa a Marta l'ultima domanda della settimana:

> «Quando trovo qualcosa che non capisco, e nei documenti non c'è, a chi chiedo?»

Marta non ci pensa nemmeno. Indica te.

> «A chi l'ha costruita.»

Quella sera, a casa, apri il quaderno di bordo alla **prima pagina**. C'è una data, e una o due frasi scritte il giorno di [L01](L01_come_usare_il_libro.md#l01_1): perché avevi cominciato. Rileggile. Non serve commentarle: sai tu che cosa c'era scritto, e che cosa è cambiato.

Poi rileggi il primo problema di Marta. Tre sintomi e tre opinioni.

<a id="t-l76-06"></a>
**Tabella 76.6 · T-L76-06** · i tre problemi del primo giorno

| Sintomo | Che cosa era | Dove l'hai capito |
| --- | --- | --- |
| Il preventivo a volte non si stampa | una stampante sul Wi-Fi della scatoletta, molto probabilmente su un canale affollato dai vicini; finita sul cavo nella migrazione | [37.1](L37_statiche_ipv4.md#l37_1), [49.9](L49_wifi_radio.md#l49_9) |
| Il gestionale è lento | anche un cavo schiacciato dalle ruote di una sedia, collegato a 100 Mbit/s invece che a 1 Gbit/s | [L09](L09_rame.md#l09_1) |
| La videochiamata si blocca | un backup da 30 GB partito alle 8 che riempiva l'upload; più avanti, la coda nel download e la precedenza alla voce | [6.6](L06_velocita_e_misure.md#l06_6), [22.6](L22_tcp_udp.md#l22_6), [71.8](L71_qos.md#l71_8) |

E le opinioni? Il cugino voleva un router nuovo: un router è arrivato davvero, ma per dividere e collegare le reti, non per far andare la stampante. Il fornitore diceva «è il Wi-Fi»: per la stampante, in parte, aveva ragione. Il ragazzo del negozio voleva cavi migliori: per il gestionale, in parte, aveva ragione anche lui. Ciascuno aveva un pezzo. Nessuno aveva un metodo per sapere **quale** pezzo, e dove.

Il metodo, ora, ce l'hai. Il backup delle otto è tornato anche in [L75](L75_osservare.md#l75_4), molte lezioni dopo: la prima volta l'hai trovato con una calcolatrice, la seconda con i flussi del router.

<a id="f-l76-02"></a>
**Figura 76.2**

![A sinistra la rete del primo giorno: tre computer, una stampante senza fili e il modem del provider. A destra la rete di oggi: tre sedi collegate, con router, switch, Wi-Fi, telefoni, telecamere, server e le due linee Internet dell'officina.](../figure/L76/F-L76-02.svg)

La rete dell'officina il primo giorno e oggi, alla stessa scala. Le due linee verso Internet sono quelle dell'officina; carrozzeria e negozio hanno anche una linea propria, che qui non è disegnata: vi passano i tunnel, in verde.

Una cosa ancora, prima di chiudere il quaderno. Il libro finisce; la rete no. La prossima settimana Sara cambierà il /28 della gestione, e qualcosa non andrà come previsto. Il fornitore del centralino dimenticherà di avvisare. Il cugino di Marta avrà una nuova idea. Va bene così: ora sai da dove cominciare.

---

<a id="l76_7"></a>
## 76.7 Laboratorio: chiudere il cerchio

<a id="a-l76-01"></a>
**Attività · A-L76-01** · la seconda pagina del quaderno

1. Rifai, senza guardare le soluzioni, la verifica di [L01](L01_come_usare_il_libro.md#l01) e una verifica a scelta della Parte III. Annota la sicurezza, come il primo giorno.
2. Rileggi le pagine del quaderno di quella prima settimana: le risposte di allora, i «non lo so», le carte che sbagliavi.
3. Scrivi la **seconda pagina** del quaderno, in cinque righe: la data di oggi; che cosa sai fare adesso che allora non sapevi; un argomento che ancora non ti è chiaro; il prossimo passo, con una data.
4. Scegli una delle tue reti di laboratorio (per esempio quella di L66) e prepara per uno sconosciuto la consegna di [67.9](L67_documentazione.md#l67_9): stato, una procedura, due voci del registro delle decisioni.

<details>
<summary>Che cosa aspettarsi</summary>

Le domande di L01 parlano di studio, non di reti, e probabilmente le risolvi in pochi minuti: guarda piuttosto la colonna della **sicurezza**. Quella della Parte III, che allora costava fatica, ora dovrebbe sembrarti quasi ovvia. Se qualcosa non torna, non è un fallimento: è il primo punto del tuo prossimo piano, lo stesso consiglio di 1.9.

Per la seconda pagina non c'è una risposta giusta. Una buona pagina è precisa: «so leggere una tabella di routing e trovare perché un pacchetto non arriva» è meglio di «so le reti». E il prossimo passo ha una data, come il piano del primo giorno.

</details>

<a id="a-l76-02"></a>
**Attività · A-L76-02** · variante senza istruzioni: una modifica vera, in piccolo

Scegli una modifica nella **tua** rete di casa o di laboratorio, per esempio cambiare la password del Wi-Fi o la rete di un dispositivo. Scrivi il foglio completo (con criteri di arresto e comunicazione a chi la usa), eseguila, e scrivi la revisione anche se è andato tutto bene.

<details>
<summary>Che cosa aspettarsi</summary>

Sembra eccessivo, ed è il punto: scoprirai che la parte difficile non è il comando, ma la **comunicazione** (chi va avvisato che domani il Wi-Fi ha un'altra password? la televisione? la stampante?) e la **verifica** (come sai che tutti i dispositivi si sono ricollegati?). Una revisione di una modifica riuscita di solito contiene comunque una riga del tipo «la prossima volta avviserei prima». È per quella riga che si scrive.

</details>

---

<a id="l76_8"></a>
## 76.8 Spiegalo con parole tue

<a id="e-l76-01"></a>
**Spiegalo con parole tue · E-L76-01** · *risposta aperta*

Sara ti chiede: «Come hai imparato tutto questo, senza averlo mai fatto prima?». Rispondi in 6–8 righe, onestamente. Usa: domande prima delle risposte, ripasso distanziato, errori, laboratorio.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- descrive un metodo, non un talento;
- cita le domande fatte **prima** di sapere la risposta e il **ripasso** a distanza di giorni;
- tratta gli **errori** come informazioni da annotare;
- dice il ruolo del **laboratorio**: provare e rompere dove non fa danni;
- non esagera: dice anche che cosa non sa ancora.

**Esempio:** «Un pezzo alla volta, con un metodo noioso. Ogni argomento cominciava con domande a cui non sapevo rispondere, e sbagliavo spesso; quegli sbagli li scrivevo su un quaderno e ci tornavo dopo qualche giorno, poi dopo una settimana. Molte cose le ho capite rompendole in laboratorio, dove non costava niente. E le ho imparate su una rete vera, che cresceva insieme a me: ogni problema di Marta era una lezione. Non so tutto: il BGP l'ho visto, non l'ho mai usato davvero. Ma quando non so, so da dove cominciare.»

</details>

---

<a id="l76_r2"></a>
## Riepilogo

- Una modifica rischiosa: il foglio di [67.6](L67_documentazione.md#l67_6), più **fasi**, **criteri di arresto** scritti prima, e **comunicazione** a chi la subisce.
- Si decide sui **dati** (l'osservazione), non sulla speranza. Tornare indietro secondo il piano è il piano che funziona.
- Dopo un problema, una **revisione senza colpe**: che cosa, impatto, causa, perché le difese non hanno funzionato, azioni con chi e quando.
- Tre tipi di documenti: **stato**, **procedure**, **decisioni**. Il registro delle decisioni dice perché, quali alternative, e quando rivedere.
- Il CCNA e le CCNP durano tre anni e si rinnovano **prima** della scadenza con esame o crediti; le CCST ottenute dal 15 luglio 2025 durano cinque anni e si rinnovano solo con un esame. I dati cambiano: si controllano sul sito ufficiale.
- Nessuna certificazione garantisce un lavoro. Guarda annunci veri, prova laboratori, scegli il lavoro che vuoi fare.
- La rete non finisce con il libro: ora sai da dove cominciare.

---

<a id="l76_v"></a>
## 76.9 Verifica della lezione

Undici domande; le ultime quattro ripassano L67, L73, L48 e L01. Annota la sicurezza, poi controlla nel paragrafo 76.10.

<a id="v-l76-01"></a>
### V-L76-01 · scelta singola

Che cosa distingue un **criterio di arresto** da un piano di ritorno?

- **A.** Sono la stessa cosa con due nomi.
- **B.** Il criterio dice **quando** tornare indietro; il piano di ritorno dice **come**.
- **C.** Il criterio si scrive dopo la modifica, il piano di ritorno prima di cominciare.
- **D.** Il piano di ritorno serve solo se il router si riavvia.

<a id="v-l76-02"></a>
### V-L76-02 · riordino

Metti in ordine le fasi della chiusura di 802.1X.

- **A.** Togliere `authentication open` sulla prima porta e verificare.
- **B.** Leggere gli esiti dell'osservazione e risolvere i casi che resterebbero fuori.
- **C.** Aggiornare documenti e registro.
- **D.** Estendere alle altre porte e provare anche un dispositivo non registrato.
- **E.** Scrivere il foglio e avvisare chi usa le scrivanie.

<a id="v-l76-03"></a>
### V-L76-03 · scelta singola

Durante la finestra, un criterio di arresto scatta. Che cosa si fa?

- **A.** Si applica il ritorno previsto.
- **B.** Si prova ancora per mezz'ora.
- **C.** Si chiede a chi usa le scrivanie se può aspettare.
- **D.** Si lascia la configurazione com'è e si torna lunedì.

<a id="v-l76-04"></a>
### V-L76-04 · trova l'errore

In una revisione trovi scritto: «Causa: errore umano di Sara. Azione: Sara starà più attenta». Che cosa c'è di sbagliato? Riscrivi causa e azione.

<a id="v-l76-05"></a>
### V-L76-05 · abbinamento

| Documento | Tipo |
| --- | --- |
| 1. «Perché la gestione è un /28: decisione del 2027, da rivedere se servono più di 14 indirizzi» | a. stato |
| 2. Il piano degli indirizzi aggiornato | b. procedura |
| 3. «Come aggiungere un telefono: registrare il MAC, poi collegarlo» | c. decisione |

<a id="v-l76-06"></a>
### V-L76-06 · calcolo

Una certificazione CCNA è stata ottenuta il 10 marzo 2028. Quando scade? Se il 1° febbraio 2031 il titolare ha 18 crediti CE, quanti gliene mancano, e entro quando?

<a id="v-l76-07"></a>
### V-L76-07 · risposta aperta

Un amico ti dice: «Prendo il CCNA così fra sei mesi guadagno il doppio». Che cosa gli rispondi, in tre o quattro righe, senza scoraggiarlo e senza promettere niente?

<a id="v-l76-08"></a>
### V-L76-08 · ripasso L67 · scelta singola

Mentre apri una porta su `SW-GOMME` noti una descrizione sbagliata su un'altra porta. Che cosa fai?

- **A.** La correggi subito, già che ci sei.
- **B.** Correggi tutte le descrizioni dello switch.
- **C.** Annoti e apri una richiesta separata.
- **D.** La ignori: non fa parte del tuo lavoro.

<a id="v-l76-09"></a>
### V-L76-09 · ripasso L73 · scelta singola

Perché il MAB va accompagnato da permessi limitati?

- **A.** Perché è lento.
- **B.** Perché si basa sul MAC, che si può copiare.
- **C.** Perché non usa RADIUS.
- **D.** Perché funziona solo con i telefoni e non con i PC.

<a id="v-l76-10"></a>
### V-L76-10 · ripasso L48 · scelta singola

Prima di una modifica su un router remoto vuoi una rete di sicurezza nel caso ti chiudessi fuori. Che cosa usi?

- **A.** `copy running-config startup-config` subito dopo la modifica.
- **B.** Una sessione Telnet di riserva.
- **C.** Il riavvio del router prima di cominciare.
- **D.** Un ritorno a tempo, come `reload in`.

<a id="v-l76-11"></a>
### V-L76-11 · ripasso L01 · scelta singola

Vuoi ricordare per anni gli argomenti di questo libro. Quale abitudine funziona meglio?

- **A.** Rileggere ogni tanto le lezioni dall'inizio.
- **B.** Sottolineare le parti importanti.
- **C.** Domande e carte, a intervalli che si allungano.
- **D.** Studiare tutto di nuovo la settimana prima di ogni rinnovo.

---

<a id="l76_s"></a>
## 76.10 Soluzioni ragionate

<a id="s-v-l76-01"></a>
### Soluzione V-L76-01

**Risposta corretta: B.**

- **A.** Sono due decisioni diverse, tutte e due da prendere prima.
- **B.** Corretta: senza criterio il ritorno arriva tardi; senza piano, arriva male.
- **C.** Scritto dopo, è il criterio deciso sul momento.
- **D.** Serve per ogni modifica.

Rileggi [76.2](#l76_2).

<a id="s-v-l76-02"></a>
### Soluzione V-L76-02

**Ordine corretto: B, E, A, D, C.**

Prima i dati, poi il foglio e l'avviso, poi le fasi, infine la chiusura. Rileggi [76.2](#l76_2).

<a id="s-v-l76-03"></a>
### Soluzione V-L76-03

**Risposta corretta: A.**

- **A.** Corretta, anche se la soluzione sembra vicina: il criterio esiste per non decidere sotto pressione.
- **B.** È il criterio deciso sul momento.
- **C.** Il criterio è già il risultato di questa domanda, fatta prima e a mente fredda.
- **D.** Lascia una configurazione a metà, che non corrisponde a nessun documento.

Rileggi [76.2](#l76_2).

<a id="s-v-l76-04"></a>
### Soluzione V-L76-04

«Errore umano» non è una causa: è il punto in cui ci si ferma a cercare. E «stare più attenti» non si può verificare. Domande da farsi: perché l'errore era possibile? Perché nessuna difesa l'ha fermato? Una riscrittura: «Causa: il numero di porta era copiato a mano; nessuna seconda persona rivedeva il foglio. Azioni: i comandi si generano dalla tabella delle porte; per le modifiche nuove, foglio rivisto da un'altra persona. Responsabile: …, entro …». Rileggi [76.3](#l76_3).

<a id="s-v-l76-05"></a>
### Soluzione V-L76-05

**1–c, 2–a, 3–b.** Rileggi [76.4](#l76_4).

<a id="s-v-l76-06"></a>
### Soluzione V-L76-06

Scade il **10 marzo 2031**. Servono 30 crediti: ne mancano **12**, da ottenere e registrare **prima** del 10 marzo 2031. In alternativa, un esame valido per il rinnovo, sempre entro quella data. Rileggi [76.5](#l76_5).

<a id="s-v-l76-07"></a>
### Soluzione V-L76-07

Una buona risposta: il CCNA è un buon punto di partenza e dimostra conoscenze vere, ma nessuna certificazione garantisce un lavoro o una cifra; dipende dalla zona, dal settore e dall'esperienza. Consigli concreti: guardare annunci reali della propria zona, fare molti laboratori, cercare un'occasione per lavorare su una rete vera, anche piccola. Rileggi [76.5](#l76_5).

<a id="s-v-l76-08"></a>
### Soluzione V-L76-08

**Risposta corretta: C.**

- **A.** «Già che ci sono» cambia il rischio della modifica e confonde le cause.
- **B.** Ancora peggio: una modifica non pianificata, grande.
- **C.** Corretta: è una nuova richiesta.
- **D.** La documentazione sbagliata è un problema di tutti; annotarla costa un minuto.

Rileggi [67.6 in L67](L67_documentazione.md#l67_6).

<a id="s-v-l76-09"></a>
### Soluzione V-L76-09

**Risposta corretta: B.**

- **A.** La velocità non c'entra.
- **B.** Corretta: chi copia il MAC deve ottenere solo ciò che serve al dispositivo imitato.
- **C.** Il MAB usa RADIUS: lo switch manda il MAC al server.
- **D.** Si usa per stampanti, telecamere e qualunque dispositivo senza 802.1X.

Rileggi [73.5 in L73](L73_sicurezza_avanzata.md#l73_5).

<a id="s-v-l76-10"></a>
### Soluzione V-L76-10

**Risposta corretta: D.**

- **A.** Salvare subito rende permanente anche l'errore.
- **B.** Telnet è in chiaro, e passa dalla stessa ACL che potresti sbagliare.
- **C.** Un riavvio non protegge da niente e interrompe il servizio.
- **D.** Corretta: se ti chiudi fuori, il router torna da solo alla configurazione buona; se tutto va bene, lo annulli. L'altra forma è `configure terminal revert timer`, che richiede `archive`.

Rileggi [48.5 in L48](L48_configurazioni_software.md#l48_5).

<a id="s-v-l76-11"></a>
### Soluzione V-L76-11

**Risposta corretta: C.**

- **A.** Rileggere dà una sensazione di familiarità, non la capacità di ricordare.
- **B.** Sottolineare è rileggere con una penna in mano.
- **C.** Corretta: rispondere senza guardare, a distanza di tempo. Richiamare e distanziare sono le abitudini del primo giorno.
- **D.** È lo studio dell'ultima settimana: funziona per pochi giorni.

Rileggi [1.6 in L01](L01_come_usare_il_libro.md#l01_6).

---

<a id="l76_k"></a>
## 76.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L76-01 | Che cosa aggiunge un criterio di arresto al piano di ritorno? | Il **quando** tornare indietro, deciso prima e con un orario |
| K-L76-02 | Perché le modifiche rischiose si fanno a fasi? | Un errore tocca meno persone, e si scopre prima |
| K-L76-03 | Le domande di una revisione? | Che cosa, impatto, causa, perché le difese non hanno funzionato, azioni con chi e quando |
| K-L76-04 | Perché una revisione senza colpe? | Chi viene punito nasconde gli errori, e la revisione perde informazioni |
| K-L76-05 | I tre tipi di documenti? | Stato, procedure, decisioni |
| K-L76-06 | Che cosa dice una voce del registro delle decisioni? | Decisione, alternative scartate, motivo, conseguenze accettate, quando rivederla |
| K-L76-07 | Quanto dura un CCNA, e come si rinnova? | Tre anni; prima della scadenza, con un esame o con 30 crediti CE |
| K-L76-08 | Com'è fatto un CCNP? | Un esame di base dell'area più uno di specializzazione |
| K-L76-09 | Dove si controllano esami, prezzi e regole? | Sul sito ufficiale, sempre: cambiano nel tempo |

---

<a id="l76_f"></a>
## Fonti della lezione

- Cisco, pagina ufficiale della certificazione CCNA (esame 200-301, durata, prezzo, versioni, validità) (verificata il 22/12/2026).
- Cisco, *Recertifying your Cisco certification*, *Continuing Education Policies* e *CCST FAQ* (tre anni, crediti richiesti per livello, nessuna proroga, crediti per ogni esame, regole del CCST) (verificate il 22/12/2026).
- Cisco, *Continuing Education Portal Guide* (crediti assegnati per ogni tipo di esame): <https://www.cisco.com/c/dam/en_us/training-events/certifications/continuing-education-portal-guide.pdf>.
- Cisco, *Exams List* (elenco degli esami e numeri) ed *Exam, Testing, and Certification Policies* (attese fra un tentativo e l'altro) (verificate il 22/12/2026). Prezzo del CCST (125 USD) (non riscontrato).
- Cisco, pagine delle certificazioni CCNP Enterprise e CCNA Automation; Cisco Learning Network blog, annuncio del cambio di nome DevNet e CyberOps (febbraio 2026) e annuncio della versione 2.0 del CCNA (2026) (verificate il 20 e il 22/12/2026).
- Cisco, pagina della certificazione CCDE e pagina degli esami di livello expert (CCDE 400-007 e pratica, prezzi, aree del CCIE) (verificate il 22/12/2026).
- CompTIA, pagina ufficiale di Network+ (N10-009, validità e rinnovo) (verificata il 20 e il 22/12/2026).
- Cisco, guida 802.1X per Catalyst 9200 (IOS XE 17.9.x), e *Security Command Reference*: comportamento con il server RADIUS irraggiungibile.

Le revisioni, il registro e gli esiti del server RADIUS sono ricostruiti; l'output di 76.3 è ricostruito. Il caso di CT-L76-01 è inventato. Tutti i dati su certificazioni, prezzi e regole possono essere cambiati dopo il 22/12/2026: da controllare sul sito ufficiale.

---

[← Lezione 75 · Osservare la rete](L75_osservare.md) · [Indice](../README.md#indice) · [Appendice A · Glossario →](../appendici/A_glossario.md)
