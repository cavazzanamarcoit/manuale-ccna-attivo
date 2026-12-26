<a id="l62"></a>
# Lezione 62 · Dati strutturati e Ansible

*Parte IX · La rete moderna*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratori compresi. La pausa naturale è dopo il paragrafo 62.4. |
| **Ti serve** | La VM Linux di A-L60-02, con accesso a Internet per installare Ansible. Per A-L62-02, uno o più apparati Cisco **veri o virtuali** raggiungibili con SSH (Packet Tracer non basta: vedi 62.10). |
| **Prima di questa lezione** | [L61 Modi di gestire una rete](L61_gestione_rete.md) (automazione, stile dichiarativo, idempotenza) e [L25](L25_configurazione_base_ssh.md#l25_6) (utenti locali e SSH). |
| **Esame CCNA v2.0** | 5.5: usare meccanismi di gestione delle configurazioni come Ansible per eseguire comandi. JSON e YAML sono la base per leggere inventari, playbook e risposte delle API. |

**Alla fine di questa lezione saprai:**

1. riconoscere i tipi di dato (stringa, numero, booleano, nullo, lista, oggetto) e leggere un documento **JSON**;
2. leggere e scrivere un semplice documento **YAML** ed evitarne gli errori tipici;
3. spiegare come funziona **Ansible**: nodo di controllo, assenza di agenti, SSH, inventario, playbook, task e moduli;
4. eseguire comandi su apparati Cisco con **`cisco.ios.ios_command`** e cambiare la configurazione con **`cisco.ios.ios_config`**;
5. spiegare l'**idempotenza** e leggere il riepilogo di `ansible-playbook`.

---

<a id="l62_1"></a>
## 62.1 Il problema di oggi: venti switch da aggiornare

Il lavoro del tecnico per i **Supermercati Valli** (il caso inventato di L61) parte con una prima zona: il **magazzino centrale** con 5 switch e **5 negozi** con 3 switch ciascuno. In tutto **20 switch**. (I 5 del magazzino si aggiungono ai 300 dei negozi contati in L61.) Il cliente chiede due cose:

1. sapere **quale versione di software** gira su ciascuno, prima di pianificare gli aggiornamenti;
2. far mandare a **tutti** i messaggi syslog al **nuovo server** del magazzino, `10.20.0.50`.

> «Prima di provarlo sui venti switch di un cliente», dice il tecnico, «voglio provarlo da noi, sui nostri tre. Abbiamo la VM `AUTOMAZIONE` nella VLAN 99 (CT-L60-01): da lì raggiunge tutti gli switch. La tastiera è tua.»

Il piano è quello di L61: scrivere il lavoro **una volta**, provarlo su pochi apparati, poi lanciarlo su tutti. Lo strumento è **Ansible**. Prima, però, devi imparare a leggere la lingua in cui Ansible si scrive.

<a id="l62_p"></a>
### Prova a indovinare

<a id="p-l62-01"></a>
**Prova a indovinare · P-L62-01** · *previsione*

Per gestire i 20 switch con Ansible, che cosa bisogna installare **sugli switch**?

- **A.** Un agente di Ansible su ogni switch.
- **B.** Niente: basta che lo switch accetti SSH con un utente adatto.
- **C.** Python su ogni switch.
- **D.** Un controller in ogni negozio.

<a id="p-l62-02"></a>
**Prova a indovinare · P-L62-02** · *previsione*

Lanci un playbook che aggiunge una riga di configurazione ai 3 switch dell'officina. Tutto va bene. Lo rilanci subito, identico. Che cosa succede la seconda volta?

- **A.** Ansible riscrive la riga su tutti e tre gli switch e li segna come cambiati.
- **B.** Ansible dà errore, perché la riga esiste già.
- **C.** Ansible verifica che la riga c'è già, non tocca niente e segna tutti come «già a posto».
- **D.** Ansible cancella la riga e la riscrive.

Le risposte arriveranno nei paragrafi 62.5 e 62.8.

<a id="l62_r"></a>
### Cosa ti serve già sapere

<a id="r-l62-01"></a>
**Controllo lampo · R-L62-01**

Che cosa deve avere uno switch perché tu possa collegarti con SSH usando un utente locale?

<details>
<summary>Riscontro</summary>

Un **hostname** e un **nome di dominio** (servono a generare le chiavi), le **chiavi RSA**, un **utente locale** con password (`username … secret …`), le linee **vty** con `login local` e `transport input ssh`, e un **indirizzo** raggiungibile (la SVI di gestione nella VLAN 99). Rileggi [25.6 in L25](L25_configurazione_base_ssh.md#l25_6).

</details>

<a id="r-l62-02"></a>
**Controllo lampo · R-L62-02**

Che differenza c'è fra uno stile di automazione **imperativo** e uno **dichiarativo**? Che cos'è l'idempotenza?

<details>
<summary>Riscontro</summary>

Imperativo: dici **i passi**. Dichiarativo: dici **lo stato finale**, e lo strumento fa solo ciò che manca. Idempotenza: applicare la stessa cosa più volte dà lo stesso risultato, senza danni. Rileggi [61.6 in L61](L61_gestione_rete.md#l61_6).

</details>

<a id="r-l62-03"></a>
**Controllo lampo · R-L62-03**

La VM `AUTOMAZIONE` ha l'indirizzo `192.168.10.236/28`. Per raggiungere la SVI di `SW2-MAGAZZINO` (`192.168.10.227`) le serve il router?

<details>
<summary>Riscontro</summary>

**No**: `192.168.10.224/28` va da `.225` a `.238`, quindi `.236` e `.227` sono nella stessa rete, la VLAN 99. Rileggi [CT-L60-01 in L60](L60_virtualizzazione.md#ct-l60-01) e [15.3 in L15](L15_subnetting_1.md#l15_3).

</details>

---

<a id="l62_2"></a>
## 62.2 Dati per le persone, dati per i programmi

Guarda questa riga, che conosci bene:

```
Fa0/5       on               802.1q         trunking      999
```

Tu la leggi senza fatica: porta, modo, incapsulamento, stato, VLAN nativa. Un programma, invece, deve **indovinare** dove finisce una colonna e comincia l'altra, contando gli spazi. E se in una nuova versione di IOS le colonne si spostano di un carattere, il programma sbaglia. L'output della CLI è fatto **per le persone**.

I programmi preferiscono **dati strutturati**: ogni informazione ha un **nome** (la **chiave**) e un **valore**, e i valori possono contenere altri valori. Ecco la stessa riga come la scriverebbe un programma:

```json
{
  "porta": "Fa0/5",
  "modo": "on",
  "incapsulamento": "802.1q",
  "stato": "trunking",
  "vlan_nativa": 999
}
```

Ora nessuno deve contare spazi: il valore di `vlan_nativa` è `999`, punto. Le **API** dei controller (L61) rispondono così; Ansible legge e scrive così. Due formati dominano: **JSON** e **YAML**. Descrivono gli **stessi** tipi di dato, con una scrittura diversa.

<a id="t-l62-01"></a>
**Tabella 62.1 · T-L62-01** · i tipi di dato

| Tipo | Che cos'è | In JSON | In YAML |
| --- | --- | --- | --- |
| **Stringa** (*string*) | testo | `"SW1-UFFICIO"` (sempre fra virgolette doppie) | `SW1-UFFICIO` (virgolette di solito facoltative) |
| **Numero** (*number*) | intero o decimale | `999`, `2.5` | `999`, `2.5` |
| **Booleano** (*boolean*) | vero o falso | `true`, `false` | `true`, `false` |
| **Nullo** (*null*) | «nessun valore» | `null` | `null`, `~` o niente |
| **Lista** (*array*, in YAML *sequence*) | elenco **ordinato** di valori | `[10, 20, 99]` | una riga `- valore` per elemento |
| **Oggetto** (*object*, in YAML *mapping*; in Python *dizionario*) | insieme di coppie **chiave: valore**, ogni chiave una volta sola | `{"id": 10, "nome": "UFFICIO"}` | `id: 10` e `nome: UFFICIO` su righe allineate |

I due tipi «contenitori», lista e oggetto, si possono annidare a piacere: una lista di oggetti, un oggetto che contiene liste, e così via.

---

<a id="l62_3"></a>
## 62.3 JSON

**JSON** (*JavaScript Object Notation*, si legge «gèison») è nato per il web ed è il formato tipico delle **API REST**. Le regole sono poche e **rigide**:

- un oggetto sta fra **graffe** `{ }`, una lista fra **quadre** `[ ]`;
- ogni chiave è una **stringa fra virgolette doppie**, seguita da `:` e dal valore;
- gli elementi sono separati da **virgole**, e **dopo l'ultimo non ci va** la virgola;
- le stringhe vogliono le virgolette **doppie** (`"testo"`, mai `'testo'`);
- `true`, `false` e `null` si scrivono **minuscoli** e **senza** virgolette (`"true"` sarebbe una stringa);
- **niente commenti**;
- spazi e a capo fra gli elementi non contano: servono solo a chi legge.

Ecco una risposta semplificata (inventata) che un controller potrebbe dare attraverso la sua API northbound sui primi switch dei Supermercati Valli:

```json
{
  "rete": "Supermercati Valli",
  "totale": 3,
  "apparati": [
    {
      "nome": "sw-mag-1",
      "ip": "10.20.0.11",
      "versione": "17.12.04",
      "raggiungibile": true,
      "vlan": [10, 20, 99]
    },
    {
      "nome": "sw-mag-2",
      "ip": "10.20.0.12",
      "versione": "17.09.05",
      "raggiungibile": true,
      "vlan": [10, 20, 30, 99]
    },
    {
      "nome": "sw-n01-1",
      "ip": "10.20.1.11",
      "versione": "17.09.05",
      "raggiungibile": false,
      "vlan": [10, 99]
    }
  ]
}
```

<a id="es-l62-01"></a>
**Esempio svolto · ES-L62-01** · leggere una risposta JSON

**Domanda:** di che tipo è il documento intero? Quanti elementi ha `apparati`? Quale switch non è raggiungibile? Quanto vale il terzo elemento della lista `vlan` del secondo apparato?

**Il ragionamento:**

1. Il documento comincia con `{`: è un **oggetto**, con tre chiavi: `rete` (stringa), `totale` (numero), `apparati` (lista).
2. `apparati` comincia con `[`: è una **lista**; dentro ci sono **3 oggetti**, separati da virgole. Coincide con `totale`.
3. Il booleano `raggiungibile` vale `false` solo per **`sw-n01-1`**.
4. Il secondo apparato è `sw-mag-2`; la sua lista `vlan` è `[10, 20, 30, 99]`; il terzo elemento è **30**. Attento: i programmi contano da zero, quindi per un programma è l'elemento di **indice 2**. In Python si scrive `dati["apparati"][1]["vlan"][2]`.

Nota un dettaglio: `"versione": "17.12.04"` è una **stringa**, non un numero. È voluto: una versione non è un numero (che cosa sarebbe «17.12.04» come decimale?), e lo zero di `04` deve restare.

> **Errore tipico.** Scrivere JSON «a mano» come si scrive un elenco: con le virgolette semplici, con la virgola dopo l'ultimo elemento, con `True` maiuscolo (come in Python), con un commento per ricordarsi che cosa vuol dire un valore. Ognuna di queste cose rende il documento **non valido**, e il programma che lo legge si ferma. Controllare è facile: `python3 -m json.tool file.json` stampa il documento ben formattato se è valido, oppure l'errore con riga e colonna.

<a id="q-l62-01"></a>
**Ferma e prova · Q-L62-01** · *scelta singola*

Quale di questi frammenti è JSON **valido**?

- **A.** `{'nome': 'SW1-UFFICIO', 'vlan': [10, 99]}`
- **B.** `{"nome": "SW1-UFFICIO", "vlan": [10, 99],}`
- **C.** `{"nome": "SW1-UFFICIO", "vlan": [10, 99], "attivo": true}`
- **D.** `{"nome": "SW1-UFFICIO", "vlan": [10, 99], "attivo": True}`

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Virgolette semplici: in JSON chiavi e stringhe vogliono le **doppie**.
- **B.** Virgola dopo l'ultimo elemento: non ammessa.
- **C.** Corretta: virgolette doppie, nessuna virgola in più, `true` minuscolo.
- **D.** `True` con la maiuscola è Python, non JSON.

</details>

---

<a id="l62_4"></a>
## 62.4 YAML

**YAML** (si legge «iàmel»; il nome è un gioco di parole, *YAML Ain't Markup Language*) descrive gli stessi dati di JSON, ma pensando a **chi lo scrive a mano**: poche parentesi, poche virgolette, e la struttura data dal **rientro** (*indentation*), come in un indice. Ansible usa YAML per i suoi file. Le regole:

- un oggetto è un elenco di righe `chiave: valore`, tutte con lo **stesso rientro**; dopo i due punti ci vuole **uno spazio**;
- un valore che contiene altre chiavi va sulle righe successive, **rientrato di più** (di solito 2 spazi);
- un elemento di lista è una riga che comincia con **`- `** (trattino e spazio);
- il rientro si fa **solo con spazi**: le tabulazioni sono vietate;
- `#` comincia un **commento**, fino a fine riga;
- un documento può cominciare con `---` (facoltativo, ma i playbook di solito lo hanno);
- le stringhe di solito non vogliono virgolette; si mettono quando il valore potrebbe essere letto come qualcos'altro (vedi la tabella degli errori).

Ecco il JSON di 62.3 scritto in YAML. È **lo stesso** dato: un programma che legge l'uno o l'altro ottiene esattamente gli stessi valori.

```yaml
---
rete: Supermercati Valli
totale: 3
apparati:
  - nome: sw-mag-1
    ip: 10.20.0.11
    versione: "17.12.04"
    raggiungibile: true
    vlan: [10, 20, 99]
  - nome: sw-mag-2
    ip: 10.20.0.12
    versione: "17.09.05"
    raggiungibile: true
    vlan: [10, 20, 30, 99]
  - nome: sw-n01-1
    ip: 10.20.1.11
    versione: "17.09.05"
    raggiungibile: false    # da controllare in negozio
    vlan:
      - 10
      - 99
```

Osserva tre cose. Ogni apparato comincia con `- ` ed è un oggetto, le cui chiavi sono allineate dopo il trattino. La lista `vlan` si può scrivere in due modi: in linea fra quadre (lo stile di JSON, che YAML accetta) o una voce per riga. E le **versioni** sono fra virgolette. `17.12.04` resterebbe una stringa anche senza, perché con due punti non è un numero; ma una versione scritta `17.10` diventerebbe il numero 17.1, come spiega la Tabella 62.2. Metterle sempre evita di doverci pensare.

<a id="f-l62-01"></a>
**Figura 62.1**

![Lo stesso dato scritto in JSON, con graffe, quadre, virgole e virgolette, e in YAML, con rientri e trattini. In mezzo, l'albero comune: un oggetto con le chiavi rete, totale e apparati; apparati è una lista di oggetti, ciascuno con nome, ip, versione, raggiungibile e vlan.](../figure/L62/F-L62-01.svg)

Gli stessi dati in JSON e in YAML, con i colori che collegano oggetti, liste e valori corrispondenti.

<a id="t-l62-02"></a>
**Tabella 62.2 · T-L62-02** · gli errori tipici in YAML (verificati con un lettore YAML 1.1, come quello di Ansible)

| Scritto così | YAML capisce | Correzione |
| --- | --- | --- |
| `nome:SW1` (senza spazio) | la stringa `"nome:SW1"`, non una chiave | `nome: SW1` |
| rientro con una tabulazione | errore: carattere non ammesso | solo spazi |
| una chiave rientrata di 3 spazi fra chiavi rientrate di 2 | errore, oppure struttura diversa da quella voluta | rientri coerenti |
| `descrizione: HV1: trunk` | errore: «mapping values are not allowed here» | `descrizione: "HV1: trunk"` |
| `versione: 17.10` | il **numero** 17.1 | `versione: "17.10"` |
| `vlan: 010` | il numero **8** (lo zero iniziale indica il sistema ottale) | `vlan: 10`, oppure `"010"` se serve il testo |
| `abilitata: yes`, `paese: NO` | i booleani **vero** e **falso** | `true`/`false`; `"NO"` se è testo |
| `msg: {{ nome }}` (in Ansible) | errore: le graffe iniziali aprono un oggetto | `msg: "{{ nome }}"` |

L'ultima riga ti servirà subito: in Ansible le **variabili** si scrivono `{{ nome }}`, e se il valore **comincia** con `{{` va messo fra virgolette.

<a id="q-l62-02"></a>
**Ferma e prova · Q-L62-02** · *trova l'errore*

Questo frammento YAML dovrebbe descrivere due VLAN, ciascuna con numero e nome. Un programma lo rifiuta. Dov'è l'errore?

```yaml
vlan:
  - id: 10
    nome: UFFICIO
  - id: 99
     nome: GESTIONE
```

- **A.** `nome: GESTIONE` è rientrato di uno spazio in più rispetto a `id: 99`.
- **B.** Manca il `---` iniziale.
- **C.** I numeri delle VLAN andrebbero fra virgolette.
- **D.** I trattini vanno allineati alla parola `vlan`.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: `nome` deve stare alla stessa colonna di `id`, perché sono chiavi dello stesso oggetto. Con uno spazio in più il lettore si ferma con un errore.
- **B.** Il `---` è facoltativo.
- **C.** `10` e `99` come numeri vanno benissimo: sono numeri.
- **D.** Allineare i trattini a `vlan` è ammesso da YAML, ma non è obbligatorio, e qui non è il problema.

</details>

<a id="cg-l62-01"></a>
**Caso guidato · CG-L62-01** · da JSON a YAML

Un controller descriverebbe così, in JSON, la porta verso `HV1` di L60. Completa la versione YAML.

```json
{"porta": "Fa0/5", "trunk": true, "nativa": 999, "ammesse": [10, 99],
 "descrizione": "HV1 trunk: VLAN 10 e 99"}
```

```yaml
porta: ____
trunk: ____
nativa: ____
ammesse:
  - ____
  - ____
descrizione: ____
```

<details>
<summary>Riscontro</summary>

```yaml
porta: Fa0/5
trunk: true
nativa: 999
ammesse:
  - 10
  - 99
descrizione: "HV1 trunk: VLAN 10 e 99"
```

La descrizione **deve** stare fra virgolette, perché contiene `: ` (due punti e spazio). `Fa0/5` può restare senza. `true` senza virgolette, perché è un booleano; `"true"` sarebbe una stringa.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: come si scrive una lista in JSON e in YAML? Perché conviene mettere fra virgolette le versioni del software?

---

<a id="l62_5"></a>
## 62.5 Ansible: come lavora

**Ansible** è uno strumento libero (*open source*, oggi curato da Red Hat) di **gestione delle configurazioni** e di automazione. Le parole da conoscere:

- **Nodo di controllo** (*control node*): il computer su cui è installato Ansible e da cui lanci il lavoro. Deve essere un sistema **Linux** o simile (macOS va bene; Windows no, se non attraverso una VM o WSL). Per l'officina è la VM `AUTOMAZIONE`.
- **Nodi gestiti** (*managed nodes*): gli apparati su cui Ansible lavora. Per noi switch e router.
- **Inventario** (*inventory*): il file con l'elenco dei nodi gestiti, divisi in **gruppi**, con le loro **variabili** (indirizzo, tipo di sistema, utente…).
- **Playbook**: un file YAML con il lavoro da fare. Contiene uno o più **play**; ogni play dice **su quali** nodi (`hosts`) e **che cosa** fare (`tasks`).
- **Task**: un passo del lavoro, con un nome scritto da te e **un modulo**.
- **Modulo** (*module*): il pezzo di Ansible che sa fare una cosa precisa. Per gli apparati Cisco IOS e IOS XE i moduli stanno nella **collezione** (*collection*) `cisco.ios`: `cisco.ios.ios_command` esegue comandi, `cisco.ios.ios_config` cambia la configurazione. Il nome lungo, con la collezione davanti, si chiama **FQCN** (*fully qualified collection name*).

E la parola più importante: Ansible è **senza agenti** (*agentless*). Sui nodi gestiti non si installa niente: Ansible si collega con **SSH**, come faresti tu, con un utente e una password o una chiave. Ecco la risposta a **P-L62-01**: è la **B**. Basta che gli switch accettino SSH (L25) con un utente adatto. Niente agente (**A**: altri strumenti, come Puppet e Chef, lo richiedono, ed è una differenza classica da esame); niente Python sugli switch (**C**: con i server Linux Ansible usa il loro Python, ma con gli apparati di rete i moduli girano **sul nodo di controllo**, che manda i comandi via SSH); niente controller (**D**: il nodo di controllo basta, e può stare ovunque raggiunga gli switch).

<a id="t-l62-03"></a>
**Tabella 62.3 · T-L62-03** · Ansible in una tabella

| Concetto | Nell'officina |
| --- | --- |
| Nodo di controllo | VM `AUTOMAZIONE`, `192.168.10.236`, VLAN 99 |
| Nodi gestiti | `SW1-UFFICIO` `.226`, `SW2-MAGAZZINO` `.227`, `SW3-OFFICINA` `.228` |
| Trasporto | SSH, porta TCP 22, utente `ansible` |
| Tipo di connessione | `ansible.netcommon.network_cli` (una sessione CLI via SSH) |
| Sistema degli apparati | `cisco.ios.ios` |
| Modello di lavoro | *push*: è il nodo di controllo a collegarsi e a spingere il lavoro |

<a id="f-l62-02"></a>
**Figura 62.2**

![Il nodo di controllo legge l'inventario con i tre switch e il playbook con i task. Per ogni task si collega in parallelo agli switch con SSH, esegue il modulo e riceve un esito: ok se non è cambiato niente, changed se ha cambiato la configurazione, failed se c'è stato un errore. Passa al task successivo quando tutti hanno finito, e alla fine stampa un riepilogo per switch.](../figure/L62/F-L62-02.svg)

`ansible-playbook` legge inventario e playbook, si collega agli switch con SSH, esegue i task in ordine e raccoglie i risultati nel riepilogo. Gli esiti sono d'esempio, scelti per mostrare i tre casi: nei lanci di 62.7 e 62.8 sugli switch dell'officina non fallisce niente.

<a id="q-l62-03"></a>
**Ferma e prova · Q-L62-03** · *scelta multipla (più risposte giuste)*

Quali affermazioni su Ansible sono vere? Seleziona tutte le risposte corrette.

- **A.** Si collega agli apparati Cisco con SSH.
- **B.** Richiede un agente installato sugli switch.
- **C.** L'inventario elenca i nodi gestiti, divisi in gruppi.
- **D.** Un task usa un modulo, per esempio `cisco.ios.ios_command`.
- **E.** Il nodo di controllo può essere un PC Windows senza VM né WSL.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, C, D.**

- **A.** Corretta.
- **B.** Ansible è senza agenti: è uno dei suoi tratti distintivi.
- **C.** Corretta.
- **D.** Corretta.
- **E.** Il nodo di controllo deve essere Linux o simile; su Windows serve una VM o WSL.

</details>

---

<a id="l62_6"></a>
## 62.6 L'inventario e le variabili

Sulla VM `AUTOMAZIONE` crei una cartella `ansible-officina` e dentro il file `inventario.yml`. Serve anche un utente dedicato all'automazione, `ansible`, con privilegio 15: così entra direttamente in EXEC privilegiata, e nei registri si distingue ciò che ha fatto il programma da ciò che ha fatto una persona. Il tecnico lo crea una volta sola sul server AAA di `SRV-GESTIONE` (L54), e vale per tutti gli apparati; senza AAA lo si crea su ogni switch, con `username ansible privilege 15 secret …`. Le linee vty accettano SSH solo dalla VLAN 99 (`GESTIONE-VTY`, [55.8 in L55](L55_acl_standard.md#l55_8)): `AUTOMAZIONE`, con il suo `.236`, è già ammessa.

```yaml
all:
  children:
    switch_officina:
      hosts:
        SW1-UFFICIO:
          ansible_host: 192.168.10.226
          posizione: Officina Rossi, ufficio
        SW2-MAGAZZINO:
          ansible_host: 192.168.10.227
          posizione: Officina Rossi, magazzino
        SW3-OFFICINA:
          ansible_host: 192.168.10.228
          posizione: Officina Rossi, area ponti
      vars:
        ansible_connection: ansible.netcommon.network_cli
        ansible_network_os: cisco.ios.ios
        ansible_user: ansible
```

Leggilo dall'alto:

- `all` è il gruppo che contiene tutto; `children` elenca i suoi sottogruppi. Qui ce n'è uno, `switch_officina`. I nomi dei gruppi usano il trattino basso: Ansible sconsiglia il trattino `-` nei nomi dei **gruppi** (va benissimo invece nei nomi degli apparati).
- Sotto `hosts`, i tre switch. Il nome è quello che userai nei messaggi; `ansible_host` dice **dove** collegarsi.
- `posizione` è una **variabile tua**, diversa per ogni switch: la userai in 62.8.
- Sotto `vars`, le **variabili di gruppo**, uguali per tutti e tre: il tipo di connessione (`network_cli`, cioè una sessione CLI via SSH), il sistema degli apparati (`cisco.ios.ios`, così Ansible sa come parlare con IOS) e l'utente.

E la **password**? Nel file **no**: chi legge il file non deve leggere anche la password. Per le prove la si chiede a ogni lancio con l'opzione `--ask-pass` (o `-k`); nel lavoro vero la si mette in un file cifrato con **Ansible Vault**, o si usa una chiave SSH. Se l'utente non avesse privilegio 15, servirebbero anche le variabili per la modalità `enable` (`ansible_become: true`, `ansible_become_method: enable` e la password in `ansible_become_password`, cifrata anche lei).

Controlli l'inventario così:

```
utente@automazione:~/ansible-officina$ ansible-inventory -i inventario.yml --graph
@all:
  |--@ungrouped:
  |--@switch_officina:
  |  |--SW1-UFFICIO
  |  |--SW2-MAGAZZINO
  |  |--SW3-OFFICINA
```

(L'aspetto esatto può variare un poco fra versioni di Ansible; `ungrouped` è il gruppo automatico degli apparati senza gruppo, qui vuoto.)

<a id="q-l62-04"></a>
**Ferma e prova · Q-L62-04** · *scelta singola*

Nell'inventario sopra, a quale indirizzo si collega Ansible per `SW2-MAGAZZINO`, e con quale utente?

- **A.** All'indirizzo che il DNS dà per il nome `SW2-MAGAZZINO`, con l'utente del nodo di controllo.
- **B.** A tutti e tre gli indirizzi, perché `vars` vale per il gruppo.
- **C.** A `192.168.10.227`, con l'utente `admin`.
- **D.** A `192.168.10.227`, con l'utente `ansible`.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il DNS si userebbe se mancasse `ansible_host`; qui c'è. E l'utente è indicato nelle variabili di gruppo.
- **B.** `vars` dà le stesse variabili a ogni switch del gruppo, ma ognuno ha il suo `ansible_host`.
- **C.** Nessuna riga dice `admin`.
- **D.** Corretta: `ansible_host` dello switch, `ansible_user` del gruppo.

</details>

---

<a id="l62_7"></a>
## 62.7 Il primo playbook: eseguire comandi

La prima richiesta dei Supermercati Valli è leggere le versioni. La provi sui tuoi tre switch con il file `versioni.yml`:

```yaml
---
- name: Raccogli le versioni del software
  hosts: switch_officina
  gather_facts: false

  tasks:
    - name: Esegui show version
      cisco.ios.ios_command:
        commands:
          - show version
      register: versione

    - name: Mostra la prima riga
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }}: {{ versione.stdout_lines[0][0] }}"
```

Riga per riga:

- il file contiene una **lista** di play (il trattino prima di `name`); qui uno solo;
- `hosts: switch_officina`: il play lavora sul gruppo dell'inventario;
- `gather_facts: false`: non raccogliere in automatico informazioni sul sistema (con gli apparati di rete di solito si spegne, è più rapido);
- `tasks`: la **lista** dei task, eseguiti **in ordine**;
- il primo task usa **`cisco.ios.ios_command`**: si collega, manda i comandi della lista `commands` (qui `show version`), e conserva l'output; `register: versione` salva il risultato in una variabile chiamata `versione`;
- il secondo task usa il modulo `debug`, che stampa un messaggio. `inventory_hostname` è il nome dello switch nell'inventario; `versione.stdout_lines` è una lista con **una lista di righe per ogni comando**: `[0][0]` è la prima riga dell'output del primo comando. Il valore comincia con `{{`, quindi è fra virgolette (T-L62-02).

Si lancia con **`ansible-playbook`**:

```
utente@automazione:~/ansible-officina$ ansible-playbook -i inventario.yml versioni.yml --ask-pass
SSH password:

PLAY [Raccogli le versioni del software] ***************************************

TASK [Esegui show version] *****************************************************
ok: [SW2-MAGAZZINO]
ok: [SW1-UFFICIO]
ok: [SW3-OFFICINA]

TASK [Mostra la prima riga] ****************************************************
ok: [SW1-UFFICIO] => {
    "msg": "SW1-UFFICIO: Cisco IOS XE Software, Version 17.12.04"
}
ok: [SW2-MAGAZZINO] => {
    "msg": "SW2-MAGAZZINO: Cisco IOS XE Software, Version 17.12.04"
}
ok: [SW3-OFFICINA] => {
    "msg": "SW3-OFFICINA: Cisco IOS XE Software, Version 17.12.04"
}

PLAY RECAP *********************************************************************
SW1-UFFICIO                : ok=2    changed=0    unreachable=0    failed=0    skipped=0
SW2-MAGAZZINO              : ok=2    changed=0    unreachable=0    failed=0    skipped=0
SW3-OFFICINA               : ok=2    changed=0    unreachable=0    failed=0    skipped=0
```

Il numero di versione è d'esempio. Nel riepilogo, qui e più avanti, mancano le ultime due colonne, `rescued` e `ignored`, sempre a 0: servono a playbook più complessi. Osserva tre cose:

- i tre switch del primo task rispondono in un **ordine qualunque**: Ansible lavora **in parallelo** (per impostazione predefinita su 5 apparati alla volta, il valore detto *forks*) e scrive ogni risultato quando arriva;
- il secondo task comincia solo quando **tutti** hanno finito il primo;
- `ios_command` dà sempre esito **`ok`**, mai `changed`: serve a leggere, e Ansible non prova nemmeno a capire se il comando ha modificato qualcosa. Attento quindi a non usarlo alla leggera con comandi che un effetto ce l'hanno, come `clear` o `reload`.

> **Errore tipico.** Usare `ios_command` per configurare, per esempio mettendo `logging host 10.20.0.50` nella lista `commands`. Il modulo esegue comandi in modalità privilegiata, **non** entra in configurazione: lo switch risponde con un errore di comando non valido e il task fallisce. Per configurare c'è `ios_config`.

---

<a id="l62_8"></a>
## 62.8 Cambiare la configurazione e l'idempotenza

Ora la modifica. Per non toccare subito il syslog dell'officina (che già funziona, L46), il tecnico ti fa provare `ios_config` con una riga innocua e utile: la **posizione SNMP**, che in L47 avevi scritto solo su `R1-OFFICINA` e che ora metti su ogni switch, presa dalla variabile `posizione` dell'inventario. File `posizione.yml`:

```yaml
---
- name: Posizione SNMP standard
  hosts: switch_officina
  gather_facts: false

  tasks:
    - name: Scrivi la posizione dello switch
      cisco.ios.ios_config:
        lines:
          - snmp-server location {{ posizione }}
        save_when: modified
```

- **`cisco.ios.ios_config`** confronta le righe di `lines` con la **configurazione in esecuzione** dello switch (la *running-config*) e manda **solo quelle che mancano**, entrando da sé in modalità di configurazione.
- `{{ posizione }}` viene sostituita, switch per switch, con il valore dell'inventario. Qui il valore non **comincia** con le graffe, quindi le virgolette non servono.
- `save_when: modified` salva nella *startup-config* solo se la configurazione in esecuzione è diversa da quella salvata. Senza questa opzione (il valore predefinito è `never`), le modifiche restano solo in memoria fino al primo `copy running-config startup-config`. Attento: se qualcuno aveva lasciato altre modifiche non salvate, `modified` salva anche quelle, e il task risulta `changed`.

Prima di farlo davvero, la prova a secco: con `--check` Ansible dice **che cosa farebbe**, senza farlo.

```
utente@automazione:~/ansible-officina$ ansible-playbook -i inventario.yml posizione.yml \
    --ask-pass --check
```

Il riepilogo segna `changed=1` per ogni switch: tutti e tre cambierebbero. Bene: lanci senza `--check`.

```
PLAY [Posizione SNMP standard] *************************************************

TASK [Scrivi la posizione dello switch] ****************************************
changed: [SW1-UFFICIO]
changed: [SW3-OFFICINA]
changed: [SW2-MAGAZZINO]

PLAY RECAP *********************************************************************
SW1-UFFICIO                : ok=1    changed=1    unreachable=0    failed=0    skipped=0
SW2-MAGAZZINO              : ok=1    changed=1    unreachable=0    failed=0    skipped=0
SW3-OFFICINA               : ok=1    changed=1    unreachable=0    failed=0    skipped=0
```

`ok=1` conta i task riusciti (anche quelli che hanno cambiato qualcosa), `changed=1` quelli che hanno **cambiato** qualcosa. Quando un task con `lines` cambia qualcosa, Ansible stampa anche un avviso (`[WARNING]: To ensure idempotency…`), qui omesso: ricorda di scrivere le righe come compaiono nella configurazione. Non è un errore. Su `SW1-UFFICIO` ora c'è la riga `snmp-server location Officina Rossi, ufficio`.

Poi lo rilanci, identico:

```
TASK [Scrivi la posizione dello switch] ****************************************
ok: [SW2-MAGAZZINO]
ok: [SW1-UFFICIO]
ok: [SW3-OFFICINA]

PLAY RECAP *********************************************************************
SW1-UFFICIO                : ok=1    changed=0    unreachable=0    failed=0    skipped=0
SW2-MAGAZZINO              : ok=1    changed=0    unreachable=0    failed=0    skipped=0
SW3-OFFICINA               : ok=1    changed=0    unreachable=0    failed=0    skipped=0
```

Ecco la risposta a **P-L62-02**: è la **C**. `ios_config` trova la riga già presente e **non manda niente**: `changed=0`. È l'**idempotenza** di L61, vista dal vivo. Non riscrive la riga (**A**: lo farebbe un elenco di comandi mandato alla cieca, cioè lo stile imperativo), non dà errore (**B**) e non cancella niente (**D**). Grazie all'idempotenza puoi lanciare un playbook tutte le volte che vuoi: se su uno switch una delle righe volute è sparita o è stata cambiata, rilanciarlo la rimette, e gli altri switch non vengono toccati.

C'è però un limite: `ios_config` **aggiunge** ciò che manca, **non toglie** ciò che avanza. Una riga in più scritta a mano da qualcuno, per esempio un vecchio server syslog, resta dov'è. Per toglierla la devi nominare, con `no` davanti (`no logging host …`). E una riga con `no` di solito non compare nella configurazione: il modulo non la «trova», quindi la manda e segna `changed` a ogni lancio.

> **Errore tipico.** Abbreviare i comandi in `lines`, come faresti alla CLI: `snmp-server loc …`, oppure `int gi1/0/5` in una riga di intestazione. Lo switch li accetta, ma nella *running-config* li scrive per esteso, e `ios_config` confronta **il testo**: la riga abbreviata non viene mai «trovata», quindi la manda **a ogni lancio** e segna sempre `changed`. Scrivi le righe esattamente come compaiono in `show running-config`.

Per le righe che stanno **dentro** una sezione (un'interfaccia, una linea), `ios_config` usa `parents`, la riga di intestazione della sezione. Ansible lavora sullo switch vero, quindi il nome della porta è quello vero, non quello di Packet Tracer; e il task va in un play con `hosts: SW1-UFFICIO`, perché riguarda quello switch soltanto:

```yaml
    - name: Descrizione della porta verso HV1
      cisco.ios.ios_config:
        parents: interface GigabitEthernet1/0/5
        lines:
          - description HV1 trunk VLAN 10 e 99
```

> **All'esame.** L'obiettivo 5.5 chiede di **usare** Ansible per eseguire comandi. Aspettati di dover riconoscere: l'inventario e i gruppi; un playbook (play, `hosts`, `tasks`, nome del modulo); la differenza fra `ios_command` (comandi `show` ed esecuzione) e `ios_config` (configurazione); il comando `ansible-playbook`; il significato di `ok`, `changed`, `unreachable` e `failed`; il fatto che Ansible è senza agenti e usa SSH. Nomi dei moduli e delle opzioni vanno letti con attenzione: le domande giocano spesso su un nome quasi giusto.

---

<a id="l62_9"></a>
## 62.9 Da 3 a 20 switch

Provato sull'officina, il lavoro passa ai Supermercati Valli. Cambiano tre cose: l'inventario, la riga da configurare e la prudenza.

**L'inventario.** Gli switch dei Valli hanno nomi regolari nel DNS interno del cliente (per esempio `sw-n03-2.valli.example` è il secondo switch del negozio 3), quindi non serve `ansible_host`. E Ansible accetta gli **intervalli**: `[1:5]` vuol dire «da 1 a 5», `[01:05]` lo stesso ma con due cifre.

```yaml
all:
  children:
    magazzino:
      hosts:
        sw-mag-[1:5].valli.example:
    negozi:
      hosts:
        sw-n[01:05]-[1:3].valli.example:
  vars:
    ansible_connection: ansible.netcommon.network_cli
    ansible_network_os: cisco.ios.ios
    ansible_user: ansible
```

Il gruppo `magazzino` contiene 5 switch; `negozi` ne contiene 5 × 3 = 15. Totale **20**. Le variabili stanno sotto `all`, quindi valgono per tutti.

**La riga.** Il playbook `syslog.yml` aggiunge il nuovo server:

```yaml
---
- name: Server syslog nuovo
  hosts: all
  gather_facts: false

  tasks:
    - name: Aggiungi il server syslog nuovo
      cisco.ios.ios_config:
        lines:
          - logging host 10.20.0.50
        save_when: modified
```

Il server vecchio, se c'era, resta configurato: i messaggi andranno a **tutti e due**. È comodo durante il passaggio; il vecchio si toglie dopo, con un secondo playbook (`no logging host …`).

**La prudenza.** Prima `--check` su tutti, per vedere quanti cambierebbero. Poi un lancio vero su **un solo negozio**, con `--limit`, e un controllo a mano che i messaggi arrivino al server. Solo dopo, tutti.

```
utente@automazione:~/valli$ ansible-playbook -i valli.yml syslog.yml --ask-pass --check
utente@automazione:~/valli$ ansible-playbook -i valli.yml syslog.yml --ask-pass --limit 'sw-n01-*'
utente@automazione:~/valli$ ansible-playbook -i valli.yml syslog.yml --ask-pass
```

Con i 5 *forks* predefiniti, Ansible lavora su **al massimo** 5 switch alla volta: appena uno finisce, comincia il successivo. Se tutti impiegano lo stesso tempo, i 20 switch equivalgono a 4 giri per ogni task. Il valore si può alzare con `--forks` (o `-f`) se il nodo di controllo e la rete reggono.

<a id="es-l62-02"></a>
**Esempio svolto · ES-L62-02** · leggere un riepilogo che non è tutto verde

L'ultimo lancio termina così (righe scelte):

```
PLAY RECAP *********************************************************************
sw-mag-1.valli.example     : ok=1    changed=1    unreachable=0    failed=0    skipped=0
sw-mag-2.valli.example     : ok=1    changed=0    unreachable=0    failed=0    skipped=0
sw-n01-1.valli.example     : ok=1    changed=0    unreachable=0    failed=0    skipped=0
sw-n04-3.valli.example     : ok=0    changed=0    unreachable=1    failed=0    skipped=0
sw-n05-2.valli.example     : ok=0    changed=0    unreachable=0    failed=1    skipped=0
```

**Il ragionamento:**

1. `sw-mag-1`: `changed=1`, la riga mancava ed è stata aggiunta.
2. `sw-mag-2`: `ok=1`, `changed=0`: la riga c'era già. Qualcuno l'aveva messa a mano: niente di male, ora è coerente.
3. `sw-n01-1`: `changed=0` perché era il negozio della prova con `--limit`: già fatto.
4. `sw-n04-3`: `unreachable=1`, Ansible **non è riuscito a collegarsi** (switch spento, rete del negozio giù, SSH non risponde). Lo switch non è stato toccato. Questo è il significato generale di `unreachable`, ed è quello da ricordare per l'esame. In pratica, con gli apparati di rete e `network_cli`, anche uno switch spento può comparire come `failed`, con un messaggio come `Operation timed out`.
5. `sw-n05-2`: `failed=1`, il **task è fallito**. Di regola Ansible si è collegato, ma qualcosa è andato storto dopo (per esempio l'utente non ha i privilegi per configurare, o lo switch ha rifiutato il comando). Per quanto detto al punto 4, leggi il messaggio prima di concludere: sta più in alto nell'output, alla riga che comincia con `fatal:`.

**Che cosa fare:** sistemare i due switch (andare a vedere il negozio 4; leggere l'errore del 5) e **rilanciare lo stesso playbook su tutti**. Grazie all'idempotenza, i 18 già a posto daranno `ok` e solo i due mancanti cambieranno.

---

<a id="l62_10"></a>
## 62.10 Laboratorio

Packet Tracer non può fare da nodo gestito per Ansible: i suoi apparati vivono dentro il simulatore e non sono raggiungibili con SSH dalla tua VM. Il laboratorio ha quindi due parti: la prima si fa **solo con la VM** e allena la lingua; la seconda richiede apparati IOS o IOS XE **veri o virtuali**.

<a id="a-l62-01"></a>
**Attività · A-L62-01** · Ansible sulla tua VM, senza apparati

1. Installa Ansible sulla VM Linux. Su Ubuntu o Debian il modo più semplice è `sudo apt install ansible`; in alternativa, con `pipx install --include-deps ansible` ottieni una versione più recente. Controlla con `ansible --version` e annota la versione.
2. Verifica che la collezione Cisco ci sia: `ansible-galaxy collection list cisco.ios`. Se manca: `ansible-galaxy collection install cisco.ios`.
3. Crea il file `prova.yml`:

```yaml
---
- name: Prova sul control node
  hosts: localhost
  connection: local
  gather_facts: false
  vars:
    server_syslog: 192.168.10.234
    switch:
      - SW1-UFFICIO
      - SW2-MAGAZZINO
      - SW3-OFFICINA

  tasks:
    - name: Mostra il server syslog
      ansible.builtin.debug:
        msg: "I {{ switch | length }} switch mandano i log a {{ server_syslog }}"
```

4. Controlla la sintassi con `ansible-playbook prova.yml --syntax-check`, poi lancialo con `ansible-playbook prova.yml`.
5. Rovina di proposito il file: togli lo spazio dopo `server_syslog:` e rilancia il controllo di sintassi. Poi rimettilo, e sostituisci due spazi di rientro con una tabulazione. Infine ripristina il file.
6. Scrivi l'inventario di 62.6 in `inventario.yml` e controllalo con `ansible-inventory -i inventario.yml --graph`.

<details>
<summary>Che cosa aspettarsi</summary>

4. Se la sintassi è giusta, il controllo mostra la riga `playbook: prova.yml` e nessun errore (le versioni più recenti possono aggiungere una riga di conferma). Sia il controllo sia il lancio possono stampare prima un avviso, `[WARNING]`: non c'è un inventario, quindi Ansible usa il `localhost` implicito. Non è un errore. Il lancio mostra poi il task con `ok: [localhost]` e il messaggio «I 3 switch mandano i log a 192.168.10.234». Il filtro `length` ha contato gli elementi della lista. Riepilogo: `ok=1    changed=0`.
5. Senza lo spazio, `server_syslog:192.168.10.234` non è più una coppia chiave-valore ma un pezzo di **testo**, e la riga dopo, `switch:`, non ha più senso in quel punto: il lettore si ferma con «mapping values are not allowed» e indica la riga **successiva** a quella sbagliata. È normale: l'errore si nota solo lì, quindi guarda sempre anche la riga prima. Con la tabulazione, il lettore YAML si ferma con un errore che cita il carattere `\t`. In entrambi i casi l'errore indica riga e colonna (il testo preciso varia fra versioni): abituati a leggerle.
6. Vedi l'albero dei gruppi di 62.6. Se `ansible-inventory` segnala un errore, quasi sempre è un rientro.

</details>

<a id="a-l62-02"></a>
**Attività · A-L62-02** · eseguire comandi su apparati veri o virtuali

Ti serve almeno un apparato IOS o IOS XE raggiungibile con SSH dalla VM. Le strade possibili (condizioni e limiti cambiano nel tempo, verificali): **Cisco Modeling Labs** nella versione gratuita, con poche immagini virtuali; un **sandbox** sempre acceso di Cisco DevNet, raggiungibile su Internet; **GNS3** o **containerlab** con immagini Cisco per cui hai una licenza; uno switch vero di prova.

1. Sull'apparato prepara SSH e un utente `ansible` con privilegio 15 (L25), con una password d'esempio. Su un sandbox condiviso non crei utenti: usa le credenziali che ti danno, e fermati al punto 3 se le regole non permettono di cambiare la configurazione.
2. Adatta `inventario.yml`: un gruppo con il tuo apparato e il suo `ansible_host`.
3. Lancia `versioni.yml` (62.7) con `--ask-pass`.
4. Lancia `posizione.yml` (62.8) prima con `--check`, poi davvero, poi una seconda volta.
5. Sull'apparato, `show running-config | include snmp-server location`.

<details>
<summary>Che cosa aspettarsi</summary>

3. Un `ok` per il primo task e il messaggio con la prima riga di `show version`. Se il collegamento fallisce: prova prima `ssh ansible@<indirizzo>` dalla VM. Due problemi comuni: la chiave dell'apparato non è fra quelle note alla VM, e la tua versione di Ansible non la aggiunge da sé (collegati una volta a mano con `ssh` e accetta la chiave), oppure Ansible segnala che manca una libreria SSH per `network_cli` (installa `ansible-pylibssh` o `paramiko`, secondo il messaggio).
4. `--check`: `changed=1`. Primo lancio vero: `changed=1`. Secondo lancio: `changed=0`. È l'idempotenza.
5. La riga `snmp-server location …` con il valore della variabile. Se hai aggiunto `save_when: modified`, la trovi anche in `show startup-config`.

</details>

<a id="ct-l62-01"></a>
**Caso tuo · CT-L62-01** · il contatto SNMP, senza istruzioni

Il tecnico vuole che ogni switch dell'officina riporti anche il **contatto** di chi lo gestisce, lo stesso già scritto su `R1-OFFICINA` in L47: la riga `snmp-server contact tecnico@officinarossi.example`. Scrivi il playbook `contatto.yml` per i tre switch, con salvataggio solo se serve, e prevedi che cosa mostrerà il riepilogo al primo e al secondo lancio. Bonus: dove metteresti il testo del contatto, se un giorno dovesse cambiare per tutti?

<details>
<summary>Soluzione</summary>

```yaml
---
- name: Contatto SNMP standard
  hosts: switch_officina
  gather_facts: false

  tasks:
    - name: Scrivi il contatto
      cisco.ios.ios_config:
        lines:
          - snmp-server contact tecnico@officinarossi.example
        save_when: modified
```

Primo lancio: `changed=1` su tutti e tre (se la riga non c'era). Secondo lancio: `changed=0`, `ok=1` su tutti.

**Bonus:** in una **variabile di gruppo**, nell'inventario sotto `vars` di `switch_officina` (per esempio `contatto: tecnico@officinarossi.example`), e nel playbook la riga diventa `snmp-server contact {{ contatto }}`. Così il testo si cambia in un posto solo: è l'inizio dell'infrastruttura come codice (L61). Se hai usato `ios_command` al posto di `ios_config`, rileggi l'errore tipico di 62.7.

</details>

---

<a id="l62_11"></a>
## 62.11 Spiegalo con parole tue

<a id="e-l62-01"></a>
**Spiegalo con parole tue · E-L62-01** · *risposta aperta*

Spiega al tecnico, in 6–8 righe, perché il playbook del syslog si può lanciare senza paura anche sui 18 switch che erano già stati aggiornati, e perché conviene comunque provarlo prima con `--check` e su un solo negozio. Usa le parole idempotenza, `changed` e `ios_config`.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che `ios_config` confronta le righe con la configurazione in esecuzione e manda solo quelle che mancano;
- collega questo all'**idempotenza**: gli switch già a posto danno `ok` e `changed=0`;
- spiega che `--check` e `--limit` servono a scoprire gli errori **del playbook** prima di moltiplicarli per venti.

**Esempio:** «Il modulo `ios_config` non manda le righe alla cieca: prima guarda la configurazione dello switch e manda solo quelle che mancano. Sui 18 switch già aggiornati trova la riga del nuovo syslog e non fa niente, e nel riepilogo li vediamo con `changed=0`. È l'idempotenza: possiamo rilanciare lo stesso playbook quante volte vogliamo e il risultato non cambia. Però l'idempotenza non ci protegge da un playbook sbagliato: se avessimo scritto un indirizzo errato, lo metterebbe su venti switch con la stessa precisione. Per questo prima facciamo `--check`, che dice che cosa cambierebbe senza toccare niente, e poi lo proviamo davvero su un solo negozio.»

</details>

---

<a id="l62_r2"></a>
## Riepilogo

- **Dati strutturati**: chiavi e valori. Tipi: stringa, numero, booleano, nullo, **lista**, **oggetto**.
- **JSON**: `{ }` oggetti, `[ ]` liste, chiavi e stringhe fra virgolette **doppie**, niente virgola finale, `true`/`false`/`null` minuscoli, niente commenti. Controllo: `python3 -m json.tool`.
- **YAML**: rientri **solo con spazi**, `chiave: valore` con lo spazio, `- ` per le liste, `#` per i commenti. Virgolette quando il valore potrebbe sembrare altro: versioni (`"17.10"`), zeri iniziali, `yes`/`no`, `: ` nel testo, valori che cominciano con `{{`.
- **Ansible**: nodo di controllo Linux, nodi gestiti **senza agenti**, collegamento **SSH**. Inventario (gruppi, `ansible_host`, variabili), **playbook** (play → `hosts` + `tasks`), **task** (nome + **modulo**).
- Per Cisco IOS: `ansible_connection: ansible.netcommon.network_cli`, `ansible_network_os: cisco.ios.ios`. **`cisco.ios.ios_command`**: esegue comandi, esito sempre `ok`. **`cisco.ios.ios_config`**: `lines` (e `parents`), manda solo ciò che manca (e non toglie ciò che avanza), `save_when: modified`.
- **`ansible-playbook -i inventario playbook`**, con `--ask-pass`, `--check` (prova a secco), `--limit` (pochi apparati), `--syntax-check`. Parallelo su 5 apparati alla volta (*forks*).
- Riepilogo: `ok` riusciti, `changed` cambiati, `unreachable` non raggiunti, `failed` falliti. **Idempotenza**: il secondo lancio dà `changed=0`.

---

<a id="l62_v"></a>
## 62.12 Verifica della lezione

Dodici domande; le ultime quattro ripassano L61, L60, L25 e L22. Annota la sicurezza, poi controlla nel paragrafo 62.13.

<a id="v-l62-01"></a>
### V-L62-01 · lettura di un output

Dato il JSON di 62.3, rispondi: quante VLAN ha `sw-n01-1`? Di che tipo è il valore di `totale`? Qual è il valore di `dati["apparati"][0]["ip"]`?

<a id="v-l62-02"></a>
### V-L62-02 · scelta singola

In YAML, che cosa diventa la riga `vlan_voce: 050`, letta da un lettore YAML 1.1 come quello di Ansible?

- **A.** La stringa `"050"`.
- **B.** Il numero 50.
- **C.** Il numero 40.
- **D.** Un errore di sintassi.

<a id="v-l62-03"></a>
### V-L62-03 · trova l'errore

Questo task deve aggiungere un secondo server NTP, ma fallisce su tutti gli switch con un errore di comando non valido. Perché? Correggilo.

```yaml
    - name: Aggiungi il server NTP
      cisco.ios.ios_command:
        commands:
          - ntp server 192.168.10.238
```

<a id="v-l62-04"></a>
### V-L62-04 · scelta singola

Che cosa fa `ansible-playbook -i inventario.yml posizione.yml --check`?

- **A.** Si collega agli switch e dice che cosa cambierebbe, senza cambiare niente.
- **B.** Controlla solo la sintassi YAML del playbook.
- **C.** Applica le modifiche e poi controlla che siano andate a buon fine.
- **D.** Controlla che gli switch siano raggiungibili con il ping.

<a id="v-l62-05"></a>
### V-L62-05 · abbinamento

Abbina il termine di Ansible alla sua definizione.

| Termine | Definizione |
| --- | --- |
| 1. Inventario | a. Il pezzo di Ansible che sa fare una cosa precisa |
| 2. Playbook | b. Un passo del lavoro, con un nome e un modulo |
| 3. Task | c. L'elenco dei nodi gestiti, con gruppi e variabili |
| 4. Modulo | d. Il file YAML con uno o più play |

<a id="v-l62-06"></a>
### V-L62-06 · vero o falso, con motivazione

«Se lancio due volte di seguito un playbook con `ios_config`, la seconda volta il riepilogo mostrerà `changed=1` su tutti gli switch, perché le righe vengono rimandate.»

<a id="v-l62-07"></a>
### V-L62-07 · scelta multipla (più risposte giuste)

Quali righe YAML vanno **messe fra virgolette** per ottenere la stringa voluta? Seleziona tutte le risposte corrette.

- **A.** `versione: 17.10`
- **B.** `nome: SW1-UFFICIO`
- **C.** `msg: {{ inventory_hostname }}`
- **D.** `descrizione: Uplink: verso R1`
- **E.** `vlan: 10`

<a id="v-l62-08"></a>
### V-L62-08 · scenario

Con l'inventario dei Valli di 62.9, quanti switch contiene il gruppo `negozi`, e quali nomi corrispondono a `--limit 'sw-n02-*'`? Con il numero di *forks* predefinito, su quanti switch al massimo lavora Ansible nello stesso momento? E a quanti giri equivale un task su tutto l'inventario, se ogni switch impiega lo stesso tempo?

<a id="v-l62-09"></a>
### V-L62-09 · ripasso L61 · scelta singola

Ansible, con un playbook di `ios_config` sotto Git, rivisto e lanciato periodicamente per riportare gli switch allo stato voluto, è un esempio di:

- **A.** gestione per dispositivo.
- **B.** gestione dal cloud.
- **C.** infrastruttura come codice.
- **D.** API southbound di un controller.

<a id="v-l62-10"></a>
### V-L62-10 · ripasso L60 · scelta singola

La VM `AUTOMAZIONE` gira su `HV1` nella VLAN 99. Che cosa deve essere vero sulla porta `Fa0/5` di `SW1-UFFICIO` perché la VM raggiunga gli switch?

- **A.** Deve essere una porta di accesso nella VLAN 99.
- **B.** Non serve niente: le VM non passano dalla porta fisica.
- **C.** La VLAN 99 deve essere la VLAN nativa del trunk.
- **D.** La VLAN 99 deve essere fra le VLAN ammesse sul trunk.

<a id="v-l62-11"></a>
### V-L62-11 · ripasso L25 · scenario

`ansible-playbook` fallisce su `SW3-OFFICINA` con un errore di autenticazione, mentre funziona sugli altri due. Gli switch usano **utenti locali**. `ssh ansible@192.168.10.228` dalla VM chiede la password e la rifiuta. Che cosa controlli sullo switch? Indica due possibili cause.

<a id="v-l62-12"></a>
### V-L62-12 · ripasso L22 · scelta singola

Ansible si collega agli switch con `network_cli`. Quale trasporto e porta usa, per impostazione predefinita?

- **A.** UDP 22
- **B.** TCP 22
- **C.** TCP 23
- **D.** TCP 443

---

<a id="l62_s"></a>
## 62.13 Soluzioni ragionate

<a id="s-v-l62-01"></a>
### Soluzione V-L62-01

`sw-n01-1` ha **2** VLAN (`[10, 99]`). `totale` è un **numero** (3, senza virgolette). `dati["apparati"][0]["ip"]` è l'`ip` del **primo** apparato (indice 0), `sw-mag-1`: **`"10.20.0.11"`**, una stringa. Rileggi [ES-L62-01](#es-l62-01).

<a id="s-v-l62-02"></a>
### Soluzione V-L62-02

**Risposta corretta: C.**

- **A.** Senza virgolette non resta una stringa.
- **B.** È l'intuizione naturale, ed è proprio la trappola.
- **C.** Corretta: in YAML 1.1 lo zero iniziale indica un numero **ottale**, e 050 in base 8 vale 5 × 8 = 40.
- **D.** Non è un errore: è un numero valido, solo diverso da quello che volevi.

Rileggi [T-L62-02](#t-l62-02).

<a id="s-v-l62-03"></a>
### Soluzione V-L62-03

`ios_command` **non entra in configurazione**: manda `ntp server …` alla modalità privilegiata, dove il comando non esiste. Serve `ios_config`:

```yaml
    - name: Aggiungi il server NTP
      cisco.ios.ios_config:
        lines:
          - ntp server 192.168.10.238
```

Rileggi l'errore tipico di [62.7](#l62_7).

<a id="s-v-l62-04"></a>
### Soluzione V-L62-04

**Risposta corretta: A.**

- **A.** Corretta: prova a secco, con il riepilogo di ciò che cambierebbe.
- **B.** Quello è `--syntax-check`, che non si collega a niente.
- **C.** È il lancio normale, senza opzioni.
- **D.** Ansible non usa il ping ICMP per questo.

Rileggi [62.8](#l62_8).

<a id="s-v-l62-05"></a>
### Soluzione V-L62-05

**1–c, 2–d, 3–b, 4–a.** Rileggi [62.5](#l62_5).

<a id="s-v-l62-06"></a>
### Soluzione V-L62-06

**Falso.** `ios_config` confronta le righe con la configurazione in esecuzione e manda solo quelle che mancano: la seconda volta non manca niente, quindi `changed=0`. Fanno eccezione le righe **abbreviate**, che non vengono mai «trovate», e quelle con **`no`** che non compaiono nella *running-config* (è il caso più comune): il modulo le manda e segna `changed` a ogni lancio. Rileggi [62.8](#l62_8).

<a id="s-v-l62-07"></a>
### Soluzione V-L62-07

**Risposte corrette: A, C, D.**

- **A.** Corretta: senza virgolette diventa il numero 17.1.
- **B.** È già una stringa: nessun simbolo che inganni il lettore.
- **C.** Corretta: un valore che comincia con `{{` va fra virgolette.
- **D.** Corretta: `: ` dentro il valore confonde il lettore.
- **E.** Il numero 10 va benissimo come numero.

Rileggi [T-L62-02](#t-l62-02).

<a id="s-v-l62-08"></a>
### Soluzione V-L62-08

`negozi` contiene **15** switch (5 negozi × 3). `--limit 'sw-n02-*'` seleziona i tre switch del negozio 2: `sw-n02-1.valli.example`, `sw-n02-2.valli.example`, `sw-n02-3.valli.example`. Con i 5 *forks* predefiniti Ansible lavora su **5** switch al massimo nello stesso momento; con tempi uguali, i 20 switch equivalgono a 20 ÷ 5 = **4** giri per task. In realtà non aspetta la fine di un giro: appena uno switch finisce, comincia il successivo. Rileggi [62.9](#l62_9).

<a id="s-v-l62-09"></a>
### Soluzione V-L62-09

**Risposta corretta: C.**

- **A.** Non c'è nessuno che configuri a mano un apparato alla volta.
- **B.** Non c'è un pannello del fornitore.
- **C.** Corretta: stato voluto in file versionati, rivisti, applicati da uno strumento.
- **D.** Ansible qui parla direttamente con gli switch, senza controller.

Rileggi [61.7 in L61](L61_gestione_rete.md#l61_7).

<a id="s-v-l62-10"></a>
### Soluzione V-L62-10

**Risposta corretta: D.**

- **A.** La porta è un trunk, perché porta anche la VLAN 10 del gestionale.
- **B.** Questo vale solo per il traffico fra VM dello stesso host: gli switch sono fuori dall'host.
- **C.** La nativa resta 999: la VLAN 99 viaggia con l'etichetta.
- **D.** Corretta: i frame della VM escono dall'host etichettati 99 e devono essere ammessi.

Rileggi [60.5 in L60](L60_virtualizzazione.md#l60_5).

<a id="s-v-l62-11"></a>
### Soluzione V-L62-11

Il problema non è Ansible: anche `ssh` a mano fallisce. Su `SW3-OFFICINA` controlla con `show running-config | include username` che l'utente **`ansible` esista** e che la password sia quella attesa (magari è stato creato con un'altra, o non è stato creato affatto su questo switch); e che le linee vty usino **`login local`** (con `login` e basta lo switch chiederebbe la password delle linee, non quella dell'utente; con AAA attivo, L54, guarda il server di autenticazione). Rileggi [25.4](L25_configurazione_base_ssh.md#l25_4) e [25.6 in L25](L25_configurazione_base_ssh.md#l25_6).

<a id="s-v-l62-12"></a>
### Soluzione V-L62-12

**Risposta corretta: B.**

- **A.** SSH usa TCP, non UDP.
- **B.** Corretta: SSH, TCP 22.
- **C.** TCP 23 è Telnet.
- **D.** TCP 443 è HTTPS, usato dalle API REST, non da `network_cli`.

Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

---

<a id="l62_k"></a>
## 62.14 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L62-01 | Sei tipi di dato di JSON e YAML? | Stringa, numero, booleano, nullo, lista, oggetto |
| K-L62-02 | Tre regole che rompono più spesso un JSON? | Virgolette semplici, virgola dopo l'ultimo elemento, `True` maiuscolo (o un commento) |
| K-L62-03 | Rientro in YAML? | Solo spazi, mai tabulazioni; stesso rientro per le chiavi dello stesso oggetto |
| K-L62-04 | Ansible ha bisogno di un agente sugli switch? | No: è senza agenti, usa SSH |
| K-L62-05 | Connessione e sistema per IOS nell'inventario? | `ansible.netcommon.network_cli` e `cisco.ios.ios` |
| K-L62-06 | `ios_command` e `ios_config`? | Esegue comandi (sempre `ok`); configura mandando solo le righe mancanti, senza togliere quelle in più |
| K-L62-07 | Comando per lanciare un playbook? | `ansible-playbook -i inventario.yml playbook.yml` |
| K-L62-08 | `--check`, `--limit`, `--syntax-check`? | Prova a secco; solo alcuni apparati; solo la sintassi |
| K-L62-09 | `unreachable` e `failed`? | Non si è collegato; il task è fallito (con `network_cli` anche un mancato collegamento può dare `failed`: leggi il messaggio) |
| K-L62-10 | Quanti apparati in parallelo, per impostazione predefinita? | 5 (*forks*) |

---

<a id="l62_f"></a>
## Fonti della lezione

- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 5.5.
- T. Bray (a cura di), *The JavaScript Object Notation (JSON) Data Interchange Format*, RFC 8259, 2017; ECMA-404, 3ª ed., dicembre 2026.
- *YAML Ain't Markup Language*, specifiche 1.1 (2005) e 1.2.2 (2021): booleani e ottali sono diversi fra le due versioni; Ansible usa un lettore YAML 1.1 (PyYAML).
- Documentazione di Ansible: *How to build your inventory* (gruppi, variabili, intervalli), *Ansible playbooks*, *Validating tasks: check mode and diff mode*, *Network Getting Started*, valore predefinito di `forks`.
- Documentazione della collezione `cisco.ios`: moduli `ios_command` e `ios_config` (`lines`, `parents`, `save_when`); collezione `ansible.netcommon`, plugin `network_cli` (cisco.ios 11.7.1, ansible.netcommon 8.8.0).
- Documentazione di Ansible, *Network Debug and Troubleshooting Guide* (problemi di collegamento segnalati come `FAILED!`): <https://docs.ansible.com/projects/ansible/latest/network/user_guide/network_debug_troubleshooting.html>.
- Documentazione di Python, modulo `json` e `json.tool` (3.15.3).

Gli esempi JSON e YAML di questa lezione sono stati controllati con i moduli `json` e `yaml` (PyYAML 6) di Python; gli output di Ansible sono ricostruiti secondo il formato standard e possono differire nei dettagli fra versioni. I Supermercati Valli, i loro indirizzi `10.20.0.0/16` e i nomi `*.valli.example` sono inventati; le versioni di IOS XE negli output sono d'esempio. L'utente `ansible` dell'officina è introdotto in questa lezione.

---

[← Lezione 61 · Modi di gestire una rete](L61_gestione_rete.md) · [Indice](../README.md#indice) · [Lezione 63 · Chiedere aiuto all'AI →](L63_prompt_ai.md)
