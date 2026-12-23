<a id="l67"></a>
# Lezione 67 · Documentazione e vita della rete

*Parte X · Mettere tutto insieme*

| | |
| --- | --- |
| **Durata** | Circa due ore e mezza, laboratorio compreso. La pausa naturale è dopo il paragrafo 67.6. |
| **Ti serve** | Quaderno, un editor di testo qualsiasi per i modelli del laboratorio 67.10, Packet Tracer per la seconda attività. |
| **Prima di questa lezione** | [L66 Progetto finale](L66_progetto_finale.md), [L33 CDP e LLDP](L33_cdp_lldp.md) (lo schema che mente), [L48 Configurazioni e software](L48_configurazioni_software.md) e [L62 Ansible](L62_ansible.md). |
| **Esame CCNA v2.0** | Rinforza 2.4 (cercare i guasti con i comandi `show`, `ping` e `traceroute`: qui diventano procedure scritte) e 5.5 (Ansible, usato per raccogliere le copie). La documentazione e la gestione delle modifiche, in sé, vanno **oltre** l'esame. |

**Alla fine di questa lezione saprai:**

1. decidere **che cosa** documentare e dove tenere ogni informazione, una volta sola;
2. distinguere uno schema **logico** da uno **fisico** e controllare che dicano la verità;
3. tenere in ordine piano degli indirizzi, inventario ed etichette;
4. scrivere una **procedura** che un'altra persona possa seguire sotto pressione;
5. preparare una **modifica**: richiesta, rischio, finestra, piano di ritorno, verifica;
6. organizzare copie e versioni delle configurazioni, e accorgerti quando la rete si allontana dai documenti.

---

<a id="l67_1"></a>
## 67.1 Il problema di oggi: due settimane senza il tecnico

Giovedì 15 giugno 2028. Rossi Gomme è aperto da quasi dieci settimane e la fila del cambio gomme è finita.

«Da lunedì sono in ferie», dice il tecnico. «Due settimane, torno il 3 luglio. A gennaio te la sei cavata per una settimana (L65). Adesso le sedi sono tre.»

Ti consegna un mazzo di chiavi e un quaderno a quadretti. Non è quello dei *Guasti*: è più vecchio, con la copertina piegata. Dentro c'è la storia dell'officina, scritta in fretta: indirizzi cancellati e riscritti, frecce, un «chiedere a Giorgio» del 2026. Lo sfogli e trovi la pagina di `SW1-UFFICIO`:

```
Fa0/20  controller wifi
Gi0/2   libera
SRV log e ntp: .233
```

Controlli sullo switch. Il controller Wi-Fi è sulla Fa0/**21**: sulla Fa0/20 c'è una telecamera. `Gi0/2` non è più libera da quando avete raddoppiato il cavo verso il magazzino (L32): fa parte del `Port-channel1`. E `.233` è l'host `HV1`; il server di gestione è `.234`.

Il tecnico guarda da sopra la tua spalla. «Ah, sì. Quella pagina è vecchia. Le cose giuste le ho in testa.»

E la testa, da lunedì, sta in montagna.

<a id="l67_p"></a>
### Prova a indovinare

<a id="p-l67-01"></a>
**Prova a indovinare · P-L67-01** · *previsione*

Di notte si ferma qualcosa, e tu hai in mano la documentazione. Quale situazione è la **peggiore**?

- **A.** Non c'è nessuno schema.
- **B.** Lo schema c'è, ma è scritto a matita.
- **C.** Lo schema c'è, è ordinato, e contiene un errore che nessuno ha segnalato.
- **D.** Lo schema c'è, con una nota: «porta Fa0/20 da verificare».

<a id="p-l67-02"></a>
**Prova a indovinare · P-L67-02** · *previsione*

Devi modificare la configurazione di un router in produzione. Quale cosa va preparata **prima** di dare il primo comando?

- **A.** Il modo di tornare indietro.
- **B.** Il messaggio che annuncia che tutto è andato bene.
- **C.** Il nuovo schema, già corretto con la modifica.
- **D.** Il riavvio del router.

Le risposte arriveranno nei paragrafi 67.3 e 67.6.

<a id="l67_r"></a>
### Cosa ti serve già sapere

<a id="r-l67-01"></a>
**Controllo lampo · R-L67-01**

Hai uno schema della rete e vuoi sapere se i collegamenti fra gli switch sono ancora quelli. Quali due comandi usi, e quale limite hanno?

<details>
<summary>Riscontro</summary>

`show cdp neighbors` e `show lldp neighbors`. Il limite: vedono solo chi si **annuncia**. Un PC o uno switch non gestito sono muti, e li scopri con lo stato delle porte e la tabella MAC. Rileggi [33.5 in L33](L33_cdp_lldp.md#l33_5).

</details>

<a id="r-l67-02"></a>
**Controllo lampo · R-L67-02**

Vuoi riportare un router in funzione alla configurazione di ieri. Perché non basta copiarla sulla running-config, e che cosa usi?

<details>
<summary>Riscontro</summary>

La copia sulla running-config **aggiunge** e sovrascrive, ma non toglie le righe di troppo. `configure replace` rende la running-config uguale al file. Rileggi [48.5 in L48](L48_configurazioni_software.md#l48_5).

</details>

<a id="r-l67-03"></a>
**Controllo lampo · R-L67-03**

In un playbook, che differenza c'è fra `cisco.ios.ios_command` e `cisco.ios.ios_config`?

<details>
<summary>Riscontro</summary>

Il primo **esegue comandi** in modalità privilegiata e ne legge l'output; il secondo **cambia la configurazione**, mandando solo le righe che mancano. Rileggi [62.7](L62_ansible.md#l62_7) e [62.8 in L62](L62_ansible.md#l62_8).

</details>

---

<a id="l67_2"></a>
## 67.2 Che cosa scrivere, e dove

Documentare tutto è impossibile, e nessuno lo leggerebbe. La domanda utile è: **chi** aprirà questo foglio, e **in quale momento**?

<a id="t-l67-01"></a>
**Tabella 67.1 · T-L67-01** · sei documenti, sei domande

| Documento | Risponde a | Lo apri quando |
| --- | --- | --- |
| Schema logico | da dove passa il traffico? quali reti, quali gateway? | un servizio non è raggiungibile |
| Schema fisico e tabella delle porte | dove va questo cavo? | sei davanti all'armadio |
| Piano degli indirizzi | questo indirizzo di chi è? quale è libero? | aggiungi un dispositivo, leggi un log |
| Inventario | che apparato è? versione, garanzia, posizione? | si rompe, o esce un aggiornamento |
| Procedure | che cosa faccio, in quale ordine? | c'è un guasto e hai fretta |
| Registro delle modifiche | che cosa è cambiato, quando, perché? | «ieri funzionava» |

Quattro regole valgono per tutti.

1. **Un fatto, un posto.** L'indirizzo del server di gestione sta nel piano degli indirizzi. Lo schema può mostrarlo, ma se i due non concordano ha ragione il piano. Le copie di uno stesso dato invecchiano ognuna per conto suo.
2. **Data e autore** su ogni pagina. «Verificato il 15/06/2028» dice quanto fidarsi.
3. **Scrivi il perché, non solo il che cosa.** Che le telecamere non escano su Internet si legge nella configurazione. Che sia una **scelta di Marta**, e non una dimenticanza, no. Senza quella nota, prima o poi qualcuno «ripara».
4. **Quello che la rete sa dire da sola, chiediglielo.** Elenchi di VLAN e versioni si possono raccogliere con un comando. Le motivazioni, i contratti e i numeri di telefono no: lì la tua penna è insostituibile.

La prima regola ha un nome che hai incontrato in [61.7 in L61](L61_gestione_rete.md#l61_7): la **fonte di verità** (*source of truth*).

<a id="q-l67-01"></a>
**Ferma e prova · Q-L67-01** · *scelta singola*

Quale di queste informazioni **non** si può ricavare dagli apparati, e va quindi scritta con più cura?

- **A.** La versione di IOS XE di `R1-OFFICINA`.
- **B.** Le VLAN ammesse sul trunk di `SW1-UFFICIO` Fa0/24.
- **C.** L'indirizzo della VLAN 99 di `SW-GOMME`.
- **D.** Il motivo per cui in negozio c'è un solo router, e chi ha accettato il rischio.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** La dice `show version`.
- **B.** Le dice `show interfaces trunk`.
- **C.** Lo dice `show ip interface brief`.
- **D.** Corretta: nessun comando mostra una decisione. Se non è scritta, fra un anno sembrerà un errore di progetto.

</details>

---

<a id="l67_3"></a>
## 67.3 Schema logico e schema fisico

Sono due disegni diversi della stessa rete, e confonderli produce un foglio illeggibile.

- Lo **schema logico** (*logical diagram*) mostra reti, VLAN, gateway, routing, tunnel. Non gli importa in quale presa entra il cavo.
- Lo **schema fisico** (*physical diagram*) mostra apparati, porte, cavi, armadi. Non gli importa quale subnet passa sul cavo.

Un esempio. `R1-OFFICINA` e `SW1-UFFICIO` sono uniti da **un** cavo: sullo schema fisico c'è una linea sola, da G0/0/1 a Fa0/24. Sullo schema logico le linee sono **sette**, una per ogni VLAN di cui R1 è gateway. Al contrario, `SW1-UFFICIO` e `SW2-MAGAZZINO` sono uniti da due collegamenti in **fibra** sul disegno fisico, che per la rete ne formano uno solo, `Port-channel1`. Il tipo di cavo è un'altra cosa che solo lo schema fisico dice: chi porta un cavo di rame di ricambio, lì non risolve niente.

<a id="f-l67-01"></a>
**Figura 67.1**

![Due schemi della stessa rete. Quello fisico mostra i tre switch, il router e i singoli cavi con le porte. Quello logico mostra il router con sette reti, una per VLAN, e non disegna gli switch.](../figure/L67/F-L67-01.svg)

La stessa rete, due disegni: a sinistra cavi e porte, a destra reti e gateway.

**Lo schema va messo alla prova.** Ecco la risposta a **P-L67-01**: è la **C**. Senza schema (A) perdi tempo, ma sai di non sapere, e vai a guardare. La matita (B) non toglie verità a un disegno. Una nota «da verificare» (D) è onesta: ti avverte. Uno schema ordinato e sbagliato invece ti manda con sicurezza nel posto sbagliato, come all'Albergo Belvedere in L33.

Il metodo è quello di [33.5](L33_cdp_lldp.md#l33_5): una riga alla volta, confrontata con l'output, con un esito. Sulla pagina del quaderno:

```
SW1-UFFICIO# show cdp neighbors
…
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW2-MAGAZZINO    Gig 0/1           151             S I    …         Gig 0/1
SW2-MAGAZZINO    Gig 0/2           151             S I    …         Gig 0/2
SW3-OFFICINA     Fas 0/23          138             S I    …         Gig 0/1
R1-OFFICINA      Fas 0/24          165             R S I  …         Gig 0/0/1
WLC-OFFICINA     Fas 0/21          127             H      …         Gig 0/0/1
…
```

<a id="cg-l67-01"></a>
**Caso guidato · CG-L67-01** · il quaderno contro lo switch

Completa la tabella con l'output qui sopra e con ciò che sai della rete.

| Riga del quaderno | Che cosa dice la rete | Esito | Correzione |
| --- | --- | --- | --- |
| `Fa0/20 controller wifi` | il vicino `WLC-OFFICINA` è sulla **____** | **____** | **____** |
| `Gi0/2 libera` | su `Gi0/2` c'è il vicino **____** | **____** | **____** |
| `SRV log e ntp: .233` | CDP **non** aiuta: i server non si annunciano. Si controlla con **____** | **____** | **____** |

<details>
<summary>Riscontro</summary>

| Riga del quaderno | Che cosa dice la rete | Esito | Correzione |
| --- | --- | --- | --- |
| `Fa0/20 controller wifi` | **Fa0/21** | sbagliata | controller su Fa0/21; su Fa0/20 una telecamera |
| `Gi0/2 libera` | **`SW2-MAGAZZINO`**, porta Gi0/2 | superata | membro di `Port-channel1` (L32) |
| `SRV log e ntp: .233` | `show ip arp` su R1 per avere il MAC, poi `show mac address-table` su SW1 per la porta; oppure le righe `logging host` e `ntp server` degli apparati | sbagliata | `SRV-GESTIONE` è `.234`, Fa0/9; `.233` è `HV1`, Fa0/5. L'**ora** inoltre non la dà lui: la dà `R1-OFFICINA`, `192.168.10.237` (L46) |

</details>

> **Errore tipico · Il disegno che dice tutto.** Uno schema con ogni porta, ogni indirizzo e ogni ACL non si legge più. Se per trovare un'informazione devi seguire una linea con il dito, spostala in una **tabella** e lascia sul disegno solo la forma.

---

<a id="l67_4"></a>
## 67.4 Il piano degli indirizzi

Il piano degli indirizzi si chiama spesso **IPAM** (*IP Address Management*, gestione degli indirizzi IP). È anche il nome dei programmi che lo tengono in un database; per tre sedi basta una tabella, purché sia **una**.

<a id="t-l67-02"></a>
**Tabella 67.2 · T-L67-02** · le reti delle tre sedi al 15/06/2028

| Sede | VLAN | Nome | Rete IPv4 | Gateway | Prefisso IPv6 (`2001:db8:4f2a:…::/64`) |
| --- | --- | --- | --- | --- | --- |
| Officina | 10 | UFFICIO | `192.168.10.160/27` | .161 | `1010` |
| Officina | 20 | MAGAZZINO | `192.168.10.192/28` | .193 | `1030` |
| Officina | 30 | OFFICINA | `192.168.10.208/28` | .209 | `1020` |
| Officina | 40 | OSPITI | `192.168.10.0/25` | .1 | `1040` |
| Officina | 50 | VOCE | `192.168.11.0/26` | 192.168.11.1 | `1070` |
| Officina | 60 | TELECAMERE | `192.168.11.64/27` | 192.168.11.65 | — |
| Officina | 99 | GESTIONE | `192.168.10.224/28` | .225 | `1050` |
| Carrozzeria | — | LAN | `192.168.10.128/27` | .129 | `1060` |
| Collegamento | — | officina–carrozzeria | `192.168.10.240/30` | — | `10f0` |
| Collegamento | — | `Tunnel1`, riserva carrozzeria | `192.168.10.244/30` | — | — |
| Collegamento | — | `Tunnel2`, Rossi Gomme | `192.168.10.248/30` | — | `10f1` |
| WAN | — | officina, provider | `198.51.100.36/30` | .38 (provider) | `2001:db8:4f2a::/64` |
| WAN | — | carrozzeria, seconda linea | `192.0.2.128/30` | .129 (provider) | — |
| WAN | — | Rossi Gomme, provider | `192.0.2.64/30` | .65 (provider) | — |
| — | — | **libera** | `192.168.10.252/30` | — | — |
| — | — | **libera** | `192.168.11.96/27`, `192.168.11.128/25` | — | — |
| Rossi Gomme | 10 | BANCO | `192.168.30.160/28` | .161 | `10a1` |
| Rossi Gomme | 20 | MAGAZZINO | `192.168.30.176/28` | .177 | `10a2` |
| Rossi Gomme | 30 | MONTAGGIO | `192.168.30.192/28` | .193 | `10a3` |
| Rossi Gomme | 40 | OSPITI | `192.168.30.0/25` | .1 | `10a4` (riservato) |
| Rossi Gomme | 60 | TELECAMERE | `192.168.30.208/28` | .209 | — |
| Rossi Gomme | 99 | GESTIONE | `192.168.30.128/27` | .129 | `10a9` |
| Rossi Gomme | 50 | VOCE, **riservata** | `192.168.30.224/28` | — | — |
| Rossi Gomme | — | **libera** | `192.168.30.240/28` | — | — |

In officina il gateway è l'indirizzo **virtuale** di HSRP; quelli reali di R1 e R2 sono gli ultimi due host di ogni rete (L42). Gli indirizzi delle linee WAN li assegna il provider: nel piano ci stanno, ma non li decidi tu.

Le righe **libere** sono importanti quanto le altre: senza, chi cerca spazio deve rifare il conto, e può sbagliarlo. Un secondo livello, per ogni rete, elenca i singoli indirizzi **fissi**. Per la VLAN 10 dell'officina:

| Indirizzo | Assegnato a | Dove |
| --- | --- | --- |
| `192.168.10.161` | gateway virtuale | R1 e R2 |
| `.170` | gestionale (VM) | `HV1`, SW1 Fa0/5 |
| `.171` | stampante | SW1 Fa0/6 |
| `.173` | disco di rete delle copie serali | **SW2** Fa0/4 |
| `.175`–`.188` | pool DHCP | R1 |
| `.189`, `.190` | R1, R2 | – |
| `.162`–`.169`, `.172`, `.174` | **liberi** | – |

Il disco è l'esempio di ciò che si dimentica: è nella rete dell'ufficio, ma sta in magazzino. I prestiti del DHCP non si trascrivono: cambiano da soli, e li sai con `show ip dhcp binding`.

<a id="es-l67-01"></a>
**Esempio svolto · ES-L67-01** · un indirizzo per il nuovo sensore

Durante le ferie arriva un sensore di temperatura per l'armadio dell'officina. Deve stare nella VLAN 99, con indirizzo fisso.

1. **La rete.** `192.168.10.224/28`: host da `.225` a `.238`, 14 in tutto.
2. **Chi c'è.** `.225` gateway virtuale; `.226`–`.228` switch; `.229`–`.231` access point; `.232` controller; `.233` `HV1`; `.234` `SRV-GESTIONE`; `.235` portatile di chi usa la porta di servizio (il consulente o il tecnico); `.236` `AUTOMAZIONE`; `.237` e `.238` i due router.
3. **Il conto.** 1 + 3 + 3 + 1 + 1 + 1 + 1 + 1 + 2 = **14**. Piena.
4. **La tentazione.** La porta di servizio è spenta da settimane: «uso `.235`, tanto non risponde al ping». Il giorno in cui qualcuno la riapre, due dispositivi avranno lo stesso indirizzo, in un momento di emergenza.
5. **La scelta.** Il sensore non è un apparato da amministrare: basta una rete da cui `SRV-GESTIONE` lo raggiunga, per esempio uno dei liberi della VLAN 10. Oppure si progetta una gestione più grande in `192.168.11.96/27`, che è libera. È una modifica vera, che tocca ACL e apparati: **non** si fa in ferie. La richiesta si scrive, e aspetta luglio.

**Il ragionamento in breve:** «non risponde al ping» non vuol dire «libero». Libero è ciò che il **piano** dice libero.

<a id="q-l67-02"></a>
**Ferma e prova · Q-L67-02** · *scelta singola*

Serve un nuovo collegamento punto-punto `/30` per l'officina. Quale rete proponi, leggendo T-L67-02?

- **A.** `192.168.10.244/30`
- **B.** `192.168.10.252/30`
- **C.** `192.168.10.250/30`
- **D.** `192.168.30.224/30`

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** È la rete di `Tunnel1`. Serve di rado, ed è proprio per questo che qualcuno potrebbe crederla libera.
- **B.** Corretta: è segnata libera, e 252 è multiplo di 4.
- **C.** Non è un indirizzo di rete: 250 non è multiplo di 4. È l'indirizzo di `R-GOMME` su `Tunnel2`.
- **D.** È una fetta del blocco riservato alla voce di Rossi Gomme: riservato non vuol dire libero.

</details>

---

<a id="l67_5"></a>
## 67.5 Inventario ed etichette

L'**inventario** (*asset inventory*) elenca gli oggetti. Serve in due momenti: quando uno si rompe, e quando il produttore pubblica un avviso di sicurezza e devi sapere in un minuto se ti riguarda.

<a id="t-l67-03"></a>
**Tabella 67.3 · T-L67-03** · un estratto dell'inventario (seriali, contratti e scadenze inventati)

| Nome | Modello | Seriale | Software | Posizione | Gestione | Assistenza fino al |
| --- | --- | --- | --- | --- | --- | --- |
| `R1-OFFICINA` | Cisco ISR serie 1000 | ESEMPIO-0001 | IOS XE 17.12.04 | armadio ufficio, U4 | 192.168.10.237 | 28/02/2030 |
| `R2-OFFICINA` | Cisco ISR serie 1000 | ESEMPIO-0002 | IOS XE 17.12.04 | armadio magazzino | 192.168.10.238 | 31/03/2030 |
| `R-CARROZZERIA` | Cisco ISR serie 1000 | ESEMPIO-0003 | da rilevare | carrozzeria, ufficio | 192.168.10.129 | 31/01/2030 |
| `SW1-UFFICIO` | Cisco Catalyst 24 porte PoE | ESEMPIO-0011 | IOS XE 17.12.04 | armadio ufficio, U5 | 192.168.10.226 | 31/10/2029 |
| `R-GOMME` | Cisco ISR serie 1000 | ESEMPIO-0021 | IOS XE 17.12.04 | Rossi Gomme, retro | 192.168.30.129 | 31/03/2031 |
| `SW-GOMME` | Cisco Catalyst 24 porte PoE | ESEMPIO-0022 | IOS XE 17.12.04 | Rossi Gomme, retro | 192.168.30.130 | 31/03/2031 |

Il seriale e il modello si leggono con `show version` e `show inventory`, senza svitare niente. La casella «**da rilevare**» è voluta: un vuoto dichiarato è meglio di un dato inventato.

**Le etichette.** Un'etichetta collega l'oggetto che hai in mano alla riga di una tabella. Tre abitudini:

- **Sul cavo, a tutti e due i capi**, scrivi **entrambe** le estremità: `SW1 Fa0/24 <> R1 G0/0/1`. Se resta in mano un capo solo, sai dove va l'altro.
- **Sull'apparato** il nome, uguale all'hostname. Mai la password, e nemmeno l'indirizzo, se l'armadio sta dove passano i clienti.
- **Nella configurazione**, la `description`: è l'etichetta che si legge a distanza. Scrivi che cosa c'è e dove, non «porta PC».

<a id="f-l67-02"></a>
**Figura 67.2**

![Un cavo con un'etichetta alle due estremità, la descrizione della porta nella configurazione e la riga della tabella delle porte riportano lo stesso collegamento, da SW1 Fa0/24 a R1 G0/0/1.](../figure/L67/F-L67-02.svg)

La stessa informazione in tre posti che devono concordare: etichetta sul cavo, `description` sulla porta, riga della tabella.

<a id="q-l67-03"></a>
**Ferma e prova · Q-L67-03** · *scelta singola*

Esce un avviso: un difetto di sicurezza colpisce IOS XE prima della versione 17.12.04. Quale documento ti dice quali apparati controllare?

- **A.** L'inventario.
- **B.** Lo schema logico.
- **C.** Il piano degli indirizzi.
- **D.** L'etichetta sul cavo.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: ha modello e versione di ogni apparato. E la casella «da rilevare» di `R-CARROZZERIA` ti dice da dove cominciare.
- **B.** Mostra reti e gateway, non le versioni.
- **C.** Dice dove collegarti, ma non che cosa gira.
- **D.** Dice dove va il cavo.

</details>

---

<a id="l67_6"></a>
## 67.6 Cambiare senza rompere

Gran parte dei guasti di una rete sana arriva dopo una **modifica**. La gestione delle modifiche (*change management*) non serve a impedirle: serve a farle in modo da accorgersi subito di un errore e poter tornare indietro.

Il foglio di [48.7 in L48](L48_configurazioni_software.md#l48_7) era già questo, per un aggiornamento. Ora lo generalizzi in cinque parti.

1. **Richiesta.** Chi chiede, che cosa vuole ottenere, entro quando. È il requisito di L66, in piccolo.
2. **Rischio.** Che cosa può rompersi, e per chi? Due domande: *quanto è probabile* e *quanto fa male*.
3. **Finestra.** Quando, per quanto, chi è avvisato, **a che ora ci si ferma**.
4. **Piano di ritorno** (*rollback plan*). I passi esatti per tornare allo stato di prima, già scritti e possibilmente provati.
5. **Verifica.** Le prove, con l'atteso scritto prima. Quella della cosa nuova, e quelle delle cose **vecchie** che devono funzionare ancora. Poi si salva, si fa la copia, si aggiornano i documenti.

<a id="t-l67-04"></a>
**Tabella 67.4 · T-L67-04** · quanto prepararsi

| | Tocca un solo posto di lavoro | Tocca una VLAN o un servizio | Tocca una sede intera o la gestione a distanza |
| --- | --- | --- | --- |
| **Già fatta molte volte** | procedura standard, una riga nel registro | foglio breve, fuori orario | foglio completo, finestra |
| **Nuova** | foglio breve | foglio completo, prova in laboratorio | foglio completo, prova in laboratorio, qualcuno **sul posto** |

<a id="es-l67-02"></a>
**Esempio svolto · ES-L67-02** · un PC in più al banco

Venerdì mattina Nadia scrive: «Da lunedì abbiamo una ragazza in più al banco. Il PC c'è, mi serve la presa». Il foglio:

| Voce | Contenuto |
| --- | --- |
| **Richiesta** | Nadia, 16/06/2028. Un sesto PC in VLAN BANCO, pronto lunedì 19 alle 8:30 |
| **Modifica** | `SW-GOMME` **Fa0/10**: da PARCHEGGIO (998, spenta) a BANCO (10), con le stesse difese delle porte 1–5 |
| **Indirizzi** | il pool BANCO ha 12 posti, 5 in uso: basta |
| **Rischio** | basso. Tocca una porta spenta; l'errore possibile è scrivere sulla porta sbagliata. Mitigazione: copiare il numero dalla tabella e leggere `show interfaces status` **prima** |
| **Finestra** | venerdì 16, 13:00–13:30, pausa pranzo. Avvisata Nadia. Se alle 13:20 non funziona, si torna indietro |
| **Ritorno** | Fa0/10: prima `shutdown`, poi `switchport access vlan 998` e `description LIBERA`; infine si tolgono, con `no`, le difese aggiunte (port security, limite dello snooping, RA guard, PortFast, BPDU Guard). Le altre porte non si toccano |
| **Verifica** | il PC prende un indirizzo `.163`–`.174`; apre il gestionale; stampa. Un PC già presente lavora ancora |
| **Chiusura** | `copy running-config startup-config`; copia sul server; tabella delle porte; etichetta sulla presa |

I comandi, preparati prima:

```
SW-GOMME# show interfaces FastEthernet0/10 status
SW-GOMME# configure terminal
SW-GOMME(config)# interface FastEthernet0/10
SW-GOMME(config-if)# description BANCO
SW-GOMME(config-if)# switchport access vlan 10
SW-GOMME(config-if)# switchport port-security
SW-GOMME(config-if)# switchport port-security maximum 1
SW-GOMME(config-if)# switchport port-security mac-address sticky
SW-GOMME(config-if)# switchport port-security violation restrict
SW-GOMME(config-if)# ip dhcp snooping limit rate 10
SW-GOMME(config-if)# ipv6 nd raguard attach-policy PORTE-HOST
SW-GOMME(config-if)# spanning-tree portfast
SW-GOMME(config-if)# spanning-tree bpduguard enable
SW-GOMME(config-if)# no shutdown
```

`switchport mode access` non compare perché la porta lo ha già dal progetto (L66).

**Il ragionamento in breve:** dieci minuti di foglio per cinque di lavoro. Sembra troppo, finché non sbagli numero di porta e spegni l'etichettatrice, che sta sulla Fa0/9.

Ecco la risposta a **P-L67-02**: è la **A**. Il messaggio finale (B) si scrive dopo le prove. Lo schema (C) si corregge a modifica riuscita: se torni indietro, quello corretto in anticipo mentirebbe. Il riavvio (D) non fa parte di quasi nessuna modifica. Il ritorno invece va preparato quando sei calmo, non mentre il telefono suona.

> **Errore tipico · «Già che ci sono».** Mentre apri la Fa0/10 noti una `description` sbagliata su un'altra porta, e un'ACL che si potrebbe riordinare. Non farlo. Ogni cosa in più cambia il rischio, e se dopo qualcosa non va non sai più quale sia stata. Prendi nota: è una **nuova richiesta**.

<a id="q-l67-04"></a>
**Ferma e prova · Q-L67-04** · *scelta singola*

Dall'officina devi modificare l'ACL `GESTIONE-VTY` di `R-GOMME`, quella che decide chi entra in SSH. In negozio non c'è nessuno che conosca le reti. Quale piano di ritorno è il migliore?

- **A.** Se qualcosa va male, rientro in SSH dalla stessa sessione o da una nuova e correggo la riga.
- **B.** Chiedo a Marta di mandare il tecnico lunedì.
- **C.** Salvo, do `reload in 15`, cambio l'ACL, provo da una **seconda** sessione; se entro, annullo il riavvio.
- **D.** Faccio la modifica di sera, a negozio chiuso, quando nessuno usa la rete.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** È proprio la strada che un errore chiuderebbe.
- **B.** Lascia il router ingestibile per giorni.
- **C.** Corretta: se ti chiudi fuori, dopo 15 minuti il router riparte con la configurazione salvata, cioè quella vecchia. Se entri, dai `reload cancel` e solo allora salvi. La prova si fa da una sessione nuova, tenendo aperta la prima. (Su IOS XE, se hai configurato `archive`, c'è anche `configure terminal revert timer 15`, che torna indietro senza riavviare: [48.5](L48_configurazioni_software.md#l48_5).)
- **D.** L'orario riduce il disturbo, non il rischio. E di sera non c'è nessuno che possa collegare un cavo console.

</details>

**Le ferie sono una finestra chiusa.** Con Marta concordi una regola semplice: dal 19 giugno al 3 luglio si fanno solo modifiche **standard**, come una porta, e riparazioni urgenti. Tutto il resto si scrive e aspetta. Le aziende lo chiamano **congelamento** delle modifiche (*change freeze*).

Anche le riparazioni urgenti hanno il loro foglio: si compila **dopo**, ma si compila. Altrimenti la soluzione provvisoria di una domenica notte diventa un mistero permanente.

> **Pausa.** Fermati qui, se vuoi. Alla ripresa, senza guardare: quali sono le cinque parti di una modifica? Che differenza c'è fra «riservato» e «libero» nel piano degli indirizzi? Che cosa si scrive su un'etichetta di cavo?

---

<a id="l67_7"></a>
## 67.7 Le procedure: istruzioni per chi ha fretta

Una **procedura operativa** (*runbook*) dice che cosa fare davanti a un sintomo. La scrivi a mente fredda per qualcuno che la leggerà a mente calda: magari tu, fra sei mesi.

Una buona procedura ha:

- un titolo che è un **sintomo**, non una causa: «Rossi Gomme non apre il gestionale», non «Guasto di IKE»;
- passi che contengono **un** comando, **un** risultato atteso e **che cosa fare** se è diverso;
- il punto in cui **smettere** e chiamare qualcuno, con il numero;
- data dell'ultima prova.

<a id="t-l67-05"></a>
**Tabella 67.5 · T-L67-05** · procedura «Rossi Gomme non apre il gestionale»

| Passo | Fai | Se va come atteso | Altrimenti |
| --- | --- | --- | --- |
| 1 | Chiedi a Nadia: un sito Internet si apre? E il gestionale su un **altro** PC? | Internet sì, gestionale no su tutti: passo 2 | Internet no: procedura «Linea di Rossi Gomme». Un PC solo: è quel PC |
| 2 | Dall'ufficio dell'officina apri il gestionale | si apre: il problema è la strada, passo 3 | non si apre: problema del server, su `HV1` |
| 3 | R1: `show ip ospf neighbor` | `3.3.3.3` **manca**: passo 4 | c'è, in FULL: il tunnel va. Guarda le ACL, passo 6 |
| 4 | R1: `ping 192.0.2.66` | risponde: la linea c'è, il tunnel no. Passo 5 | non risponde: linea o router del negozio. Chiedi a Nadia se `R-GOMME` è acceso, poi chiama il provider |
| 5 | R1: `show crypto ikev2 sa` e `show interfaces Tunnel2` | SA in `READY` e interfaccia `up`: guarda i log delle due parti | nessuna SA: confronta con l'ultima modifica registrata |
| 6 | `R-GOMME`: `show access-lists PRODUZIONE-IN` (vale per magazzino e montaggio: il banco non ha ACL) | cresce la riga 40 (HTTPS): il traffico passa | cresce la riga 60 (`deny`): chi ha cambiato indirizzo? |

**Limite da sapere:** con il tunnel giù, dall'officina **non** entri in `R-GOMME`. SSH da Internet è chiuso di proposito. Serve qualcuno con il portatile e il cavo console, che sta nell'armadio del negozio.

Riconosci il metodo: sono i comandi che già usi per cercare i guasti, messi in ordine, dal sintomo alla causa. La procedura non ti rende più bravo; ti evita di saltare il passo 1 alle sette del mattino.

<a id="q-l67-05"></a>
**Ferma e prova · Q-L67-05** · *trova l'errore*

Questo è un passo di una procedura scritta di fretta: «4. Controllare il router e, se c'è qualcosa che non va, sistemarlo». Trova almeno tre difetti e riscrivilo.

<details>
<summary>Riscontro</summary>

Difetti: non dice **quale** router; «controllare» non è un comando; non c'è un risultato **atteso**; «qualcosa che non va» lascia tutto alla fortuna; «sistemarlo» autorizza una modifica senza foglio; non dice quando fermarsi.

Una riscrittura: «4. Su `R1-OFFICINA` dai `show ip route 0.0.0.0`. Atteso: via `198.51.100.38`. Se la route manca, controlla G0/0/0 con `show interfaces GigabitEthernet0/0/0`; se è `down`, chiama il provider (numero e codice del contratto nell'inventario). Non cambiare la configurazione.»

</details>

---

<a id="l67_8"></a>
## 67.8 Copie, versioni e deriva

In L48 hai imparato a fare una copia. Ora il problema è diverso: otto apparati su tre sedi, e nessuno che si ricordi di farla ogni settimana.

**Che cosa va conservato:**

| Cosa | Dove sta oggi | Attenzione |
| --- | --- | --- |
| Configurazioni di router e switch | `SRV-GESTIONE`, più `archive` in flash su R1 e R2 | non contengono chiavi RSA né, di norma, utenti SNMPv3 con autenticazione (L47, L48) |
| Immagini di IOS XE in uso | `SRV-GESTIONE` | con la loro impronta, per verificarle |
| Configurazione di `WLC-OFFICINA` | esportata sul server | senza, gli access point restano senza capo |
| VM `gestionale` e `AUTOMAZIONE` | copie delle VM sul disco di rete in magazzino, `192.168.10.173` | un'istantanea sullo stesso host **non** è un backup |
| I documenti di questa lezione | la stessa cartella, **più** una copia stampata | se la rete è giù, il server con le istruzioni è irraggiungibile |

Una copia di tutto, cifrata, esce dall'edificio ogni settimana. Se l'armadio si allaga, `SRV-GESTIONE` si allaga con lui.

### Raccogliere le copie con Ansible

La VM `AUTOMAZIONE` si collega già agli switch (L62). Aggiungi all'inventario i gruppi `router_sedi` (i quattro router) e `switch_gomme` (`SW-GOMME`), con le stesse variabili di connessione, e scrivi `copie.yml`:

```yaml
- name: Copia delle configurazioni
  hosts: switch_officina:switch_gomme:router_sedi
  gather_facts: false

  tasks:
    - name: Salva la running-config in un file per apparato
      cisco.ios.ios_config:
        backup: true
        backup_options:
          dir_path: ./copie
          filename: "{{ inventory_hostname }}.cfg"
```

- `hosts` indica tre gruppi, separati dai due punti.
- `backup: true` fa scaricare la running-config sul **nodo di controllo**. Senza `lines`, il modulo non cambia niente sull'apparato.
- Il nome del file è **sempre lo stesso**. Sembra un errore: la copia nuova copre la vecchia. La storia la tiene un altro strumento.

Quello strumento è **Git**, che hai incontrato in L61: conserva ogni versione di un gruppo di file con data, autore e motivo.

**La prima volta**, nella cartella `copie`, crei l'archivio e gli affidi tutti i file: `git init`, poi nome ed email come nell'[attività di L61](L61_gestione_rete.md#a-l61-02), `git add .` e `git commit -m "Prima copia"`. **Quando aggiungi un apparato**, dopo la prima raccolta affidi a Git anche il suo file: `git add SW-GOMME.cfg` e `git commit -m "Aggiunto SW-GOMME"`. Se salti questo passo, `git diff` e `git commit -am` ignorano il file nuovo: guardano solo quelli che Git conosce già.

Poi, **dopo ogni raccolta**:

```
utente@automazione:~/ansible-officina/copie$ git diff
…
--- a/SW2-MAGAZZINO.cfg
+++ b/SW2-MAGAZZINO.cfg
@@ -71,10 +71,9 @@ interface FastEthernet0/9
  shutdown
 !
 interface FastEthernet0/10
- description LIBERA
- switchport access vlan 998
+ description provvisoria
+ switchport access vlan 20
  switchport mode access
- shutdown
 !
…
utente@automazione:~/ansible-officina/copie$ git commit -am "Copia settimanale del 16/06/2028"
```

La riga con `@@` dice in che punto del file siamo (dopo la porta 9); le righe senza segno non sono cambiate. Le righe con `-` c'erano prima, quelle con `+` ci sono adesso: lo stesso linguaggio di `show archive config differences`.

### La deriva

Leggi di nuovo l'output. Su `SW2-MAGAZZINO` la porta Fa0/10 era spenta e parcheggiata; ora è accesa nella VLAN del magazzino, «provvisoria». Nel registro delle modifiche non c'è niente.

È la **deriva** di cui parlava L61: la rete si allontana da ciò che è scritto, un «provvisorio» alla volta. Di fronte a una differenza, tre domande:

1. **È registrata?** Se sì, tutto bene: la copia conferma la modifica.
2. **Se no, chi e perché?** L'accounting di TACACS+ ([54.6 in L54](L54_aaa.md#l54_6)) dice quale utente ha dato il comando e quando. Qui è il consulente, martedì 13 giugno, per provare un palmare.
3. **Si regolarizza o si toglie?** O diventa una modifica vera, con il suo foglio, o si torna a ciò che è scritto. La terza strada, «lasciamo così e vediamo», è la deriva.

Giorgio conferma: il palmare è già tornato al suo posto. La porta si richiude, e si scrive una riga nel registro.

<a id="f-l67-03"></a>
**Figura 67.3**

![Ciclo in cinque passi: richiesta, modifica, verifica, copia, confronto. Se il confronto mostra una differenza non registrata, si cerca chi l'ha fatta e la si regolarizza o la si annulla.](../figure/L67/F-L67-03.svg)

Il ciclo che tiene insieme rete e documenti: richiesta e foglio, modifica, verifica, copia, confronto; all'uscita, il registro.

> **Sotto il cofano · Il rumore nelle differenze.** Le prime righe di una running-config contengono la data dell'ultima modifica e cambiano anche quando il resto è uguale. Gli strumenti di raccolta permettono di ignorare righe come quelle. Vale la pena: se ogni settimana tutti i file risultano «diversi», dopo un mese nessuno guarda più.

> **Errore tipico · Il backup mai provato.** Una copia che nessuno ha mai ripristinato è una speranza. Una volta ogni sei mesi prendine una, caricala su un apparato di scorta o in laboratorio e guarda che cosa manca. Scoprirai, per esempio, che l'utente SNMPv3 non c'è.

---

<a id="l67_9"></a>
## 67.9 I segreti e la consegna

Una buona documentazione è anche una mappa perfetta per un ladro. Due regole.

**I segreti stanno altrove.** Nei documenti scrivi **dove** si trova una password, mai la password. «Utente `emergenza` di R1: busta 3, cassaforte di Marta; ultima verifica 15/06/2028.» Le password di tutti i giorni stanno in un **gestore di password** condiviso, con un accesso personale per ciascuno. E ricorda che anche le **configurazioni** sono materiale riservato: contengono hash, chiavi TACACS+ e la chiave condivisa della VPN. La cartella delle copie non va su un archivio Git pubblico, e nemmeno in un'email.

**L'accesso è personale e ha una fine.** Tu hai il tuo utente, il consulente il suo. Chi va via viene disattivato lo stesso giorno, come lo stagionale di L51. Se esisteva una password condivisa, quel giorno si cambia.

### La consegna

Passare la rete a qualcuno si chiama **consegna** (*handover*). Non è «ti ho mandato la cartella». È una prova: chi riceve **fa**, chi consegna **guarda**.

<a id="t-l67-06"></a>
**Tabella 67.6 · T-L67-06** · la consegna di venerdì 16 giugno

| N. | Chi riceve dimostra di saper… | Fatto |
| --- | --- | --- |
| 1 | entrare in ogni apparato con il **proprio** utente | sì, 8 su 8 |
| 2 | trovare sullo schema e poi nell'armadio un cavo scelto a caso | sì |
| 3 | aprire la busta dell'utente `emergenza`, usarla dalla console, richiuderne una con una password nuova | sì, su `SW3-OFFICINA` |
| 4 | ripristinare una configurazione su uno switch di scorta | sì; mancava l'utente SNMPv3, aggiunto alla procedura |
| 5 | dire chi chiamare per ogni linea, con il numero di contratto | sì |
| 6 | leggere i lavori aperti e i rischi accettati | sì |
| 7 | dire che cosa **non** deve toccare fino al 3 luglio | sì |

La riga 6 è quella che manca quasi sempre. In officina, al 16 giugno, l'elenco è questo:

- la VLAN 99 dell'officina è **piena**: serve un progetto, a luglio;
- `R2-OFFICINA` non ha un'uscita verso Internet: se R1 si ferma, Internet e le altre sedi si fermano (scelta, L42);
- Rossi Gomme ha un solo router e un solo switch (rischio accettato da Marta, 28/02/2028);
- se cade la linea Internet dell'officina, Rossi Gomme perde il gestionale (limite noto, L66);
- la linea di R1 non ha un filtro in ingresso per IPv6 (lavoro aperto, L66);
- quando la carrozzeria è sulla linea di riserva, Rossi Gomme non la raggiunge (limite noto, L66);
- versione software di `R-CARROZZERIA` da rilevare.

Gli otto apparati della riga 1 sono quattro router (R1, R2, R-CARROZZERIA, R-GOMME) e quattro switch (SW1, SW2, SW3, SW-GOMME).

> **Nel mondo reale · «Ce l'ho in testa».** Chi tiene tutto a mente di solito non è geloso: è in ritardo. Ma l'effetto è lo stesso, e ha un nome scherzoso, *bus factor*: quante persone devono mancare perché il lavoro si fermi. All'officina fino a ieri era una. Da oggi sono due, e c'è un documento.

Venerdì sera il tecnico ti restituisce il quaderno a quadretti. Sulla copertina ha scritto: «SUPERATO — vedi cartella documentazione, 16/06/2028». Non lo butta: lo chiude.

---

<a id="l67_10"></a>
## 67.10 Laboratorio: la documentazione dell'officina

### I modelli

Copia questi modelli in un file di testo. Sono in **Markdown**, lo stesso formato semplice con cui è scritto questo libro: si leggono bene anche senza programmi, e Git ne conserva le versioni. Il titolo di ogni pagina è in grassetto.

```markdown
**SCHEDA APPARATO · <nome>**
Verificata il: <data>   da: <nome>

| Voce | Valore |
| --- | --- |
| Modello / seriale | |
| Software | |
| Posizione | |
| Indirizzo di gestione | |
| Ruolo (una frase) | |
| Segreti: dove | |
| Non evidente (scelte, eccezioni) | |
```

```markdown
**TABELLA PORTE · <nome>**
Verificata il: <data>   da: <nome>   con: <comandi>

| Porta | Collegata a | Tipo | VLAN | Note |
| --- | --- | --- | --- | --- |
| | | | | |
```

```markdown
**MODIFICA n. <anno-numero> · <titolo>**

| Voce | Contenuto |
| --- | --- |
| Richiesta (chi, perché, entro quando) | |
| Modifica (apparati, righe) | |
| Rischio (probabile? quanto fa male? come lo riduco?) | |
| Finestra e ora di stop | |
| Piano di ritorno | |
| Verifica: cosa nuova / cose vecchie | |
| Chiusura: salvato, copia, documenti, etichette | |
| Esito e data | |
```

<a id="a-l67-01"></a>
**Attività · A-L67-01** · Laboratorio: la pagina di `SW1-UFFICIO`

Scrivi la **scheda apparato** e la **tabella porte** di `SW1-UFFICIO`, usando i modelli. Le fonti sono tre: questi appunti, l'output di 67.3 e le lezioni del libro (soprattutto [29.8 in L29](L29_bordo_rete.md#l29_8)). Lavori su carta, o sul tuo laboratorio se ce l'hai. La colonna *Name* è la `description`, e IOS la taglia quando non sta nella colonna: per questo quelle di Fa0/5 e Fa0/24 sembrano incomplete.

```
SW1-UFFICIO# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     SCRIVANIA TEL+PC   connected    10         a-full  a-100 …
Fa0/2     SCRIVANIA TEL+PC   connected    10         a-full  a-100 …
Fa0/3     SCRIVANIA TEL+PC   connected    10         a-full  a-100 …
Fa0/4     SCRIVANIA TEL+PC   connected    10         a-full  a-100 …
Fa0/5     HV1 trunk VLAN 10  connected    trunk      a-full  a-100 …
Fa0/6     STAMPANTE          connected    10         a-full  a-100 …
Fa0/7     AP1 UFFICIO        connected    99         a-full  a-100 …
Fa0/8     AP3 SALA CLIENTI   connected    99         a-full  a-100 …
Fa0/9     SRV-GESTIONE       connected    99         a-full  a-100 …
Fa0/10    LIBERA             disabled     998        auto    auto  …
…
Fa0/16    NVR TELECAMERE     connected    60         a-full  a-100 …
Fa0/17    TELECAMERA 1       connected    60         a-full  a-100 …
Fa0/18    TELECAMERA 2       connected    60         a-full  a-100 …
Fa0/19    TELECAMERA 3       connected    60         a-full  a-100 …
Fa0/20    TELECAMERA 4       connected    60         a-full  a-100 …
Fa0/21    WLC-OFFICINA       connected    trunk      a-full  a-100 …
Fa0/22    Porta di servizio  disabled     998        auto    auto  …
Fa0/23    SW3-OFFICINA       connected    trunk      a-full  a-100 …
Fa0/24    Trunk verso R1-OFF connected    trunk      a-full  a-100 …
Gi0/1     Po1 verso SW2      connected    trunk      a-full  a-1000 1000BaseSX SFP
Gi0/2     Po1 verso SW2      connected    trunk      a-full  a-1000 1000BaseSX SFP
```

1. Compila la scheda apparato. Nella riga «non evidente» metti **almeno quattro** cose che un estraneo non capirebbe dalla sola configurazione.
2. Compila la tabella porte, raggruppando le porte uguali.
3. Scrivi la riga «verificata con»: quali comandi ti danno ogni colonna?
4. Segna quali informazioni **non** puoi verificare da questi output.
5. Solo alla fine, confronta con la soluzione.

<details>
<summary>Che cosa aspettarsi</summary>

**SCHEDA APPARATO · SW1-UFFICIO**
Verificata il: 16/06/2028, da: tu

| Voce | Valore |
| --- | --- |
| Modello / seriale | Cisco Catalyst 24 porte PoE / ESEMPIO-0011 |
| Software | IOS XE 17.12.04 |
| Posizione | armadio ufficio, U5 |
| Indirizzo di gestione | 192.168.10.226/28, VLAN 99, gateway .225 |
| Ruolo | switch principale dell'officina: root primaria dello spanning tree, collega R1, il gestionale e il controller Wi-Fi |
| Segreti: dove | utente `emergenza`: busta nella cassaforte di Marta; utenti personali: TACACS+ su `SRV-GESTIONE` |
| Non evidente | vedi sotto |

**Non evidente:**

1. La VLAN nativa dei trunk è la **999**, ma sulla **Fa0/21** è la **99**: il controller manda senza etichetta il traffico della propria gestione (L50). Non «correggerla».
2. Sulla **Fa0/23** c'è **root guard**: se SW3 pretende di essere root, la porta si blocca di proposito (L31, L32).
3. La **Fa0/22** è spenta, ma non è una porta qualunque: è quella di servizio. Si riapre in VLAN 99 per il tempo che serve, poi si richiude.
4. Sulle porte delle telecamere CDP e LLDP sono **spenti**: se non compaiono fra i vicini è normale.
5. La VLAN 99 non ha indirizzi liberi.
6. `Gi0/1` e `Gi0/2` si configurano **sul** `Port-channel1`, mai una alla volta (L32). Sono in **fibra** multimodale (L37): il ricambio è un modulo SFP 1000BASE-SX, e ai due capi va lo stesso tipo.
7. Da quel canale passano ogni sera le copie verso il disco di rete `192.168.10.173`, che sta su **SW2** Fa0/4: non è una porta di questo switch, ma se il canale si ferma si fermano anche le copie.

**TABELLA PORTE · SW1-UFFICIO**

| Porta | Collegata a | Tipo | VLAN | Note |
| --- | --- | --- | --- | --- |
| Fa0/1–4 | scrivanie: telefono, e PC dietro al telefono | accesso | 10, voce 50 | PoE; la Fa0/4 è di Paola, da gennaio 2028 (L65) |
| Fa0/5 | `HV1` | trunk | nativa 999; 10, 99 | VM gestionale `.170` e `AUTOMAZIONE` `.236` |
| Fa0/6 | stampante `.171` | accesso | 10 | riga nell'ACL ARP |
| Fa0/7, Fa0/8 | AP1 `.229`, AP3 `.231` | accesso | 99 | PoE, modalità local |
| Fa0/9 | `SRV-GESTIONE` `.234` | accesso | 99 | |
| Fa0/10–15 | nessuno | accesso | 998 | spente |
| Fa0/16 | NVR `192.168.11.70` | accesso | 60 | |
| Fa0/17–20 | telecamere `.71`–`.74` | accesso | 60 | PoE |
| Fa0/21 | `WLC-OFFICINA` `.232` | trunk | nativa **99**; 10, 20, 30, 40, 99 | eccezione; fidata per snooping e DAI |
| Fa0/22 | porta di servizio | accesso | 998 | spenta |
| Fa0/23 | `SW3-OFFICINA` Gi0/1 | trunk | nativa 999 | root guard; fidata per snooping e DAI |
| Fa0/24 | `R1-OFFICINA` G0/0/1 | trunk | nativa 999 | fidata per snooping e DAI |
| Gi0/1–2 | `SW2-MAGAZZINO` Gi0/1–2 | trunk | nativa 999 | `Port-channel1`, LACP; fibra multimodale; `Po1` fidato per snooping e DAI |

**Verificata con:** `show interfaces status` (porte, stato, VLAN), `show interfaces trunk` (native e ammesse), `show cdp neighbors` (vicini), `show etherchannel summary`, `show mac address-table` (server e stampante).

**Non verificabili da questi output:** le VLAN native e quelle ammesse (nell'output c'è solo «trunk»); la VLAN voce (serve `show interfaces switchport`); le porte Fa0/11–15, omesse con «…»; il modello, il seriale e la posizione. Se le hai prese dal libro, scrivi «dal progetto, da verificare».

**Controlla il tuo lavoro:** il contenuto può essere ordinato in modo diverso. È buono se un estraneo può rispondere, senza chiederti niente, a: «da quale porta passa il gestionale?», «posso usare la Fa0/10?», «perché la Fa0/21 ha una nativa diversa?».

</details>

<a id="a-l67-02"></a>
**Attività · A-L67-02** · La deriva, in Packet Tracer

Packet Tracer non ha `archive`, `configure replace` né Ansible. Le copie si fanno con un server TFTP e il confronto a occhio: basta per capire il meccanismo. In produzione TFTP non si usa, perché trasmette in chiaro (L48).

1. Riapri il laboratorio di L66 e aggiungi un Server-PT (`192.168.30.140/27`, gateway `.129`) su `SW-GOMME` Fa0/22, al posto del PC `SERVIZIO`. Servizio TFTP attivo.
2. `SW-GOMME# copy running-config tftp:`, nome `sw-gomme-prima.cfg`.
3. Chiedi a qualcuno (o fallo tu, e lascia passare un giorno) di cambiare **tre** righe su `SW-GOMME` senza dirti quali.
4. Trova le tre differenze **solo** con i comandi `show` e con la tua tabella delle porte.
5. Per ognuna scrivi la riga del registro: che cosa, regolarizzo o annullo, perché.
6. Riporta lo switch alla copia: `copy tftp: startup-config`, poi `reload` **senza** salvare. Controlla SSH.

<details>
<summary>Che cosa aspettarsi</summary>

- Al passo 4 i comandi utili sono `show interfaces status`, `show interfaces trunk`, `show vlan brief` e `show running-config`. Senza una tabella delle porte non sapresti dire quale stato è quello giusto: è il punto dell'esercizio.
- Al passo 6, se alla domanda sul salvataggio rispondi `yes`, la running-config sbagliata copre la startup-config appena ripristinata.
- Dopo il riavvio la VLAN e le porte sono quelle della copia. Le VLAN create sugli switch 2960 stanno in `vlan.dat`, non nel file di testo: se una era stata cancellata, va ricreata a mano. Le chiavi RSA dovrebbero essere rimaste, perché l'apparato è lo stesso; su uno switch **nuovo** SSH non partirebbe finché non le generi.

</details>

<a id="ct-l67-01"></a>
**Caso tuo · CT-L67-01** · i telefoni di Nadia

Il 27 giugno Nadia scrive: «Ho cambiato idea sui telefoni. Ne arrivano due il 10 luglio, uno per il banco e uno per il retro. Puoi già preparare tutto oggi?». Compila il foglio della modifica e decidi **quando** farla. Nel piano di Rossi Gomme la voce ha già un posto.

<details>
<summary>Soluzione</summary>

| Voce | Contenuto |
| --- | --- |
| **Richiesta** | Nadia, 27/06/2028. Due telefoni IP, in servizio dal 10/07/2028 |
| **Modifica** | `SW-GOMME`: VLAN 50 VOCE; `switchport voice vlan 50` su due porte, una al banco e una nel retro; 50 nelle VLAN ammesse su Fa0/24; snooping e DAI estesi alla VLAN 50; massimo MAC della port security portato a **2** (3, se il telefono compare in due VLAN). `R-GOMME`: sottointerfaccia `.50` con `192.168.30.225/28`, pool VOCE, ACL in ingresso; se il centralino è su Internet, anche `ip nat inside` sulla `.50` e una riga in `access-list 1` |
| **Indirizzi** | `192.168.30.224/28`, già riservata: gateway .225, pool da .226 a .238. Nel piano passa da «riservata» ad «attiva» |
| **Rischio** | medio: si tocca il **trunk** dell'intera sede. L'errore classico è scrivere `switchport trunk allowed vlan 50` senza **`add`**: resterebbe ammessa solo la 50, e il negozio si ferma |
| **Finestra** | **non oggi**: c'è il congelamento fino al 3 luglio e la modifica non è urgente. Proposta: mercoledì 5 luglio, dalle 13:00 alle 14:00, stop alle 13:45 |
| **Ritorno** | copia della configurazione prima di cominciare; `reload in 30` sullo switch; comandi inversi già scritti |
| **Verifica** | nuova: un telefono di prova prende un indirizzo `.226`–`.238` e chiama. Vecchie: un PC del banco, un palmare, il Wi-Fi ospiti, le telecamere, il tunnel |
| **Chiusura** | salvataggio, copia, piano degli indirizzi, tabella porte, etichette, schema logico |

Il PoE basta: ai 121,6 W di L66 si aggiungono due telefoni, per esempio di classe 2, 7 W riservati ciascuno: 135,6 W.

**Anche corretto:** preparare i comandi il 27 e provarli in Packet Tracer. Preparare non è modificare.

</details>

---

<a id="l67_11"></a>
## 67.11 Spiegalo con parole tue

<a id="e-l67-01"></a>
**Spiegalo con parole tue · E-L67-01** · *risposta aperta*

Il cugino di Marta vede il foglio per la Fa0/10 e ride: «Un modulo con otto righe per accendere una presa? Io ci metto trenta secondi». Rispondigli in 6–8 righe. Concedigli la parte di ragione che ha.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Criteri.** La risposta:

- ammette che per una porta il foglio deve essere breve, e che la burocrazia inutile esiste;
- distingue il tempo della modifica dal tempo necessario a trovare e riparare un errore;
- cita il piano di ritorno o la verifica delle cose vecchie;
- dice a chi serve il foglio **dopo**.

**Esempio.** «Hai ragione, la presa si accende in trenta secondi, e infatti il foglio è di poche righe. Ma se sbaglio numero spengo l'etichettatrice, e chi è al negozio non sa perché. Il foglio mi costringe a guardare che cosa c'è su quella porta prima di toccarla, e a scrivere come si torna indietro. Poi resta: fra sei mesi, quando qualcuno chiederà perché la porta 10 è accesa, la risposta ci sarà, anche se io sono in ferie. Se invece cambiassi il trunk di tutta la sede, il foglio sarebbe più lungo, perché l'errore farebbe più male.»

</details>

---

<a id="l67_r2"></a>
## Riepilogo

- Documenta per **chi leggerà** e per il momento in cui leggerà. Un fatto in un posto solo, con data e autore; scrivi i **perché**.
- **Schema logico**: reti, gateway, tunnel. **Schema fisico**: apparati, porte, cavi. Si verificano con CDP, LLDP, stato delle porte e tabella MAC.
- **Piano degli indirizzi**: reti usate, **riservate** e **libere**. «Non risponde al ping» non vuol dire libero.
- **Inventario**: modello, seriale, versione, posizione, assistenza. **Etichette** alle due estremità di ogni cavo.
- **Modifica**: richiesta, rischio, finestra con ora di stop, piano di ritorno, verifica. Una cosa alla volta.
- **Procedure**: partono da un sintomo; ogni passo ha un comando, un atteso e un «altrimenti».
- **Copie**: raccolte da Ansible, versionate con Git, anche fuori sede, **provate**. Il confronto scopre la **deriva**.
- **Segreti** fuori dai documenti. La **consegna** è una prova pratica, compresi lavori aperti e rischi accettati.

Il 3 luglio il tecnico tornerà. Intanto hai due settimane tranquille, o quasi: è il momento giusto per misurarti con una prova d'esame completa.

---

<a id="l67_v"></a>
## 67.12 Verifica della lezione

Dodici domande; le ultime quattro ripassano lezioni precedenti. Le soluzioni sono nel paragrafo 67.13.

<a id="v-l67-01"></a>
### V-L67-01 · scelta singola

Quale informazione appartiene a uno schema **logico**?

- **A.** Il cavo blu entra nella porta Fa0/23.
- **B.** La VLAN 30 ha gateway `192.168.10.209`.
- **C.** Lo switch è nel ripiano U5 dell'armadio.
- **D.** Il router ha il seriale ESEMPIO-0001.

<a id="v-l67-02"></a>
### V-L67-02 · scelta multipla (più risposte giuste)

Che cosa **non** si ritrova ripristinando su un router nuovo il file con la sua running-config?

- **A.** Le route statiche.
- **B.** Le chiavi RSA di SSH.
- **C.** Le ACL nominate.
- **D.** Gli utenti SNMPv3 con autenticazione, come `pannello`.
- **E.** L'immagine di IOS XE.

<a id="v-l67-03"></a>
### V-L67-03 · scelta singola

`show archive config differences` e il registro non concordano: sullo switch c'è una porta aperta che nessuno ha registrato. Qual è il primo passo?

- **A.** Richiuderla subito.
- **B.** Aggiornare lo schema, così torna tutto.
- **C.** Ignorarla se gli utenti non si lamentano.
- **D.** Scoprire chi l'ha aperta e perché, per esempio con l'accounting di TACACS+.

<a id="v-l67-04"></a>
### V-L67-04 · riordino

Metti nell'ordine giusto i passi di una modifica.

- **A.** Aggiornare tabella delle porte e registro.
- **B.** Eseguire le prove, vecchie e nuove.
- **C.** Scrivere richiesta, rischio e piano di ritorno.
- **D.** Salvare la configurazione e farne una copia.
- **E.** Fare una copia della configurazione attuale e applicare la modifica nella finestra.

<a id="v-l67-05"></a>
### V-L67-05 · lettura di un output

La copia settimanale di `R-GOMME`, confrontata con la precedente, mostra:

```
 ip access-list extended OSPITI-IN
- 60 deny ip any 192.168.0.0 0.0.255.255
  70 permit ip 192.168.30.0 0.0.0.127 any
```

Che cosa è cambiato, che effetto ha, e quanto è urgente?

<a id="v-l67-06"></a>
### V-L67-06 · scelta singola

Dove si scrive la password dell'utente `emergenza`?

- **A.** In una busta in cassaforte; nei documenti si dice dove.
- **B.** Nella scheda dell'apparato, in fondo.
- **C.** Nella `description` di una porta libera.
- **D.** Su un'etichetta all'interno dell'armadio, che è sempre chiuso a chiave.

<a id="v-l67-07"></a>
### V-L67-07 · vero o falso, con motivazione

«Se il piano di ritorno c'è ed è buono, si possono fare tre modifiche indipendenti nella stessa finestra per risparmiare tempo.»

<a id="v-l67-08"></a>
### V-L67-08 · scenario

Domenica sera l'alimentatore di `SW1-UFFICIO` si guasta. Hai uno switch di scorta dello stesso modello, vuoto. Elenca, in ordine, i documenti che apri e a che cosa ti serve ciascuno.

<a id="v-l67-09"></a>
### V-L67-09 · ripasso L33 · scelta singola

`show cdp neighbors` non mostra nessun vicino sulla porta di una telecamera di Rossi Gomme, che però funziona. Perché?

- **A.** La telecamera è guasta.
- **B.** La porta è un trunk.
- **C.** Su quella porta CDP è stato spento di proposito.
- **D.** CDP funziona solo fra router.

<a id="v-l67-10"></a>
### V-L67-10 · ripasso L48 · scelta singola

`R-GOMME` funziona, ma la sua configurazione contiene righe di troppo aggiunte ieri. Hai in flash il file buono. Quale comando lo riporta **esattamente** com'era, senza riavvio?

- **A.** `configure replace flash:buona.cfg`
- **B.** `copy flash:buona.cfg running-config`
- **C.** `copy running-config flash:buona.cfg`
- **D.** `copy startup-config running-config`

<a id="v-l67-11"></a>
### V-L67-11 · ripasso L62 · scelta singola

Vuoi sapere che cosa cambierebbe un playbook sugli switch, senza cambiare niente. Come lo lanci?

- **A.** Con `--ask-pass`.
- **B.** Con `--limit SW1-UFFICIO`.
- **C.** Con `save_when: modified`.
- **D.** Con `--check`.

<a id="v-l67-12"></a>
### V-L67-12 · ripasso L66 · scelta singola

Con `Tunnel2` giù, dall'officina l'SSH verso `192.0.2.66` non riesce, anche se la linea Internet del negozio funziona. È un guasto?

- **A.** Sì: manca la route di default su R1.
- **B.** No: `INTERNET-IN` scarta le connessioni TCP nuove dall'esterno.
- **C.** Sì: le chiavi RSA del router sono scadute e vanno generate di nuovo.
- **D.** No: SSH funziona solo con IPv6.

---

<a id="l67_s"></a>
## 67.13 Soluzioni ragionate

<a id="s-v-l67-01"></a>
### Soluzione V-L67-01

**Risposta corretta: B.**

- **A.** Porta e cavo: schema fisico.
- **B.** Corretta: rete e gateway, qualunque sia il cavo.
- **C.** Posizione: schema fisico o inventario.
- **D.** Inventario.

Rileggi [67.3](#l67_3).

<a id="s-v-l67-02"></a>
### Soluzione V-L67-02

**Risposte corrette: B, D, E.**

- **A.** Sono righe della configurazione: tornano.
- **B.** Corretta: si rigenerano con `crypto key generate rsa`.
- **C.** Anche queste sono nella configurazione.
- **D.** Corretta: IOS non mostra nella running-config gli utenti con autenticazione, come il nostro `pannello`; vanno ricreati.
- **E.** Corretta: è un altro file, da conservare a parte con la sua impronta.

Rileggi [67.8](#l67_8) e [48.4 in L48](L48_configurazioni_software.md#l48_4).

<a id="s-v-l67-03"></a>
### Soluzione V-L67-03

**Risposta corretta: D.**

- **A.** Potresti fermare un lavoro legittimo. Se c'è un sospetto di intrusione la si chiude subito, ma anche allora sapendo che cosa si chiude.
- **B.** Trasformi una modifica sconosciuta in una modifica approvata.
- **C.** Una porta aperta senza motivo non dà fastidio a nessuno: è proprio il problema.
- **D.** Corretta: poi si decide se regolarizzare o annullare.

Rileggi [67.8](#l67_8).

<a id="s-v-l67-04"></a>
### Soluzione V-L67-04

**Ordine corretto: C, E, B, D, A.**

Prima il foglio, poi copia e modifica, poi le prove. Si salva **dopo** le prove: finché non salvi, la startup-config è ancora quella buona. I documenti si aggiornano a esito certo.

<a id="s-v-l67-05"></a>
### Soluzione V-L67-05

È sparita la riga 60 di `OSPITI-IN`: il divieto verso tutte le reti `192.168`. La riga 70 ora lascia passare gli ospiti verso il banco, il gestionale e l'officina. È un requisito di sicurezza violato (R5 di L66): **urgente**, anche durante il congelamento. Si rimette la riga (`60 deny ip any 192.168.0.0 0.0.255.255` nella modalità dell'ACL), si prova da un telefono ospite, si compila il foglio, e con l'accounting si cerca chi l'ha tolta e perché.

<a id="s-v-l67-06"></a>
### Soluzione V-L67-06

**Risposta corretta: A.**

- **A.** Corretta: la documentazione indica il luogo, non il segreto. Dopo l'uso la password si cambia.
- **B.** La scheda viene stampata, copiata e letta da più persone.
- **C.** La `description` compare in ogni copia della configurazione e nelle interrogazioni SNMP.
- **D.** L'armadio lo aprono anche l'elettricista e chi fa le pulizie.

<a id="s-v-l67-07"></a>
### Soluzione V-L67-07

**Falso.** Se dopo le tre modifiche qualcosa non va, non sai quale l'ha causato, e tornare indietro vuol dire annullarle tutte, comprese le due buone. Meglio farne una, verificare, poi decidere se c'è tempo per la seconda. Rileggi [48.7 in L48](L48_configurazioni_software.md#l48_7).

<a id="s-v-l67-08"></a>
### Soluzione V-L67-08

Una buona sequenza: la **procedura** «sostituire uno switch», se esiste; l'**inventario**, per modello, versione e assistenza; la **copia della configurazione**, da caricare sullo switch di scorta (dalla console: `SRV-GESTIONE` è collegato proprio allo switch guasto, quindi serve la copia fuori dal server); la **tabella delle porte** e le **etichette**, per rimettere ogni cavo al suo posto; la nota sui **segreti**, per l'utente `emergenza`; l'elenco di ciò che la copia non contiene (VLAN, chiavi RSA, utenti SNMPv3); alla fine il foglio di **collaudo** e il **registro**. Il dettaglio che conta: se l'unica copia sta su un server raggiungibile solo attraverso l'apparato rotto, non hai una copia.

<a id="s-v-l67-09"></a>
### Soluzione V-L67-09

**Risposta corretta: C.**

- **A.** Funziona, lo dice il testo.
- **B.** È di accesso, in VLAN 60; e CDP lavora anche sui trunk.
- **C.** Corretta: `no cdp enable` e LLDP spento verso un dispositivo che non ha bisogno di sapere niente della rete. Va scritto nella scheda.
- **D.** CDP funziona su switch, router, telefoni e altri apparati Cisco.

Rileggi [33.6 in L33](L33_cdp_lldp.md#l33_6).

<a id="s-v-l67-10"></a>
### Soluzione V-L67-10

**Risposta corretta: A.**

- **A.** Corretta: aggiunge ciò che manca **e toglie** ciò che è di troppo.
- **B.** Unisce: le righe in più restano.
- **C.** Va nel verso opposto e distrugge il file buono.
- **D.** Anche questa unisce; e la startup-config potrebbe contenere già le righe sbagliate.

Rileggi [48.5 in L48](L48_configurazioni_software.md#l48_5).

<a id="s-v-l67-11"></a>
### Soluzione V-L67-11

**Risposta corretta: D.**

- **A.** Chiede solo la password.
- **B.** Limita gli apparati, ma su quello la modifica avviene davvero.
- **C.** Riguarda il salvataggio, ed è un'opzione del modulo, non del comando.
- **D.** Corretta: prova a secco.

Rileggi [62.8 in L62](L62_ansible.md#l62_8).

<a id="s-v-l67-12"></a>
### Soluzione V-L67-12

**Risposta corretta: B.**

- **A.** Senza default R1 non raggiungerebbe niente su Internet, e il testo non lo dice.
- **B.** Corretta: è una scelta di sicurezza, con un prezzo conosciuto: con il tunnel giù si entra solo dalla console, sul posto. Per questo nell'armadio del negozio c'è il cavo console.
- **C.** Le chiavi RSA di SSH non scadono da sole.
- **D.** SSH funziona con entrambe le versioni di IP.

Rileggi [66.9 in L66](L66_progetto_finale.md#l66_9).

---

<a id="l67_k"></a>
## 67.14 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L67-01 | Schema logico e schema fisico? | Logico: reti, gateway, routing. Fisico: apparati, porte, cavi |
| K-L67-02 | Che cosa scrivere, che gli apparati non sanno dire? | Il perché: decisioni, rischi accettati, contratti, contatti |
| K-L67-03 | IPAM: tre stati di una rete? | In uso, riservata, libera |
| K-L67-04 | Che cosa si scrive sull'etichetta di un cavo? | Entrambe le estremità, su tutti e due i capi |
| K-L67-05 | Le cinque parti di una modifica? | Richiesta, rischio, finestra, piano di ritorno, verifica |
| K-L67-06 | Com'è fatto un passo di una buona procedura? | Un comando, un risultato atteso, che cosa fare altrimenti |
| K-L67-07 | Che cos'è la deriva, e come si scopre? | La rete diversa da ciò che è scritto; confrontando le copie successive |
| K-L67-08 | Come si scarica la running-config con Ansible? | `cisco.ios.ios_config` con `backup: true` |
| K-L67-09 | Che cosa manca in una copia della configurazione? | Chiavi RSA, immagine del software e, di norma, utenti SNMPv3 con autenticazione |
| K-L67-10 | Perché salvare solo dopo le prove? | Finché non salvi, un riavvio riporta la configurazione buona |

---

<a id="l67_f"></a>
## Fonti della lezione

- NIST, *SP 800-128, Guide for Security-Focused Configuration Management of Information Systems*, 2011, aggiornata il 10/10/2019 (configurazione di riferimento, controllo delle modifiche, deriva).
- ISO/IEC 20000-1:2018, con l'Amendment 1 del 2024, gestione dei servizi: controllo delle modifiche e degli elementi di configurazione (non consultata nel testo integrale).
- ANSI/TIA-606-D, 2021, norma sull'etichettatura e l'amministrazione dei cablaggi.
- Ansible, documentazione del modulo `cisco.ios.ios_config`, opzioni `backup` e `backup_options` (cisco.ios 11.7.1).
- Cisco, *System Management Configuration Guide*, IOS XE 17.x (`archive`, `configure replace`), e *Configuration Fundamentals Command Reference* (`reload in`).

Le reti della tabella 67.2 sono state controllate con Python: nessuna sovrapposizione e nessun blocco dimenticato in `192.168.10.0/24`, `192.168.11.0/24` e `192.168.30.0/24`. La differenza mostrata da `git diff` è il risultato di un comando vero su due file di prova. Output, seriali, scadenze e contratti sono ricostruiti o inventati.

---

[← Lezione 66 · Progetto finale: terza sede](L66_progetto_finale.md) · [Indice](../README.md#indice) · [Lezione 68 · Verso l'esame: simulazioni →](L68_verso_esame.md)
