<a id="l74"></a>
# Lezione 74 · Automazione con Python e API

*Parte XI · Oltre l'esame*

| | |
| --- | --- |
| **Durata** | Circa due ore e un quarto. La pausa naturale è dopo il paragrafo 74.4. |
| **Ti serve** | Quaderno e la VM Linux di L60 (o il tuo PC) con Python 3. Non serve nessun apparato di rete, e nemmeno Packet Tracer. |
| **Prima di questa lezione** | [L62 Ansible](L62_ansible.md#l62), in particolare JSON. Aiuta anche [L61](L61_gestione_rete.md#l61) (controller e API northbound). Non serve aver mai programmato. |
| **Esame CCNA v2.0** | Oltre l'esame. La lezione continua due obiettivi d'esame: il 5.3, gli approcci alla gestione della rete, e il 5.5, l'automazione con Ansible. |

**Alla fine di questa lezione saprai:**

1. leggere una **richiesta** e una **risposta** HTTP: metodo, indirizzo, intestazioni, corpo, codice di stato;
2. spiegare che cos'è un'**API REST** e scegliere fra GET, POST, PUT, PATCH e DELETE;
3. trattare un **token** come una password;
4. capire riga per riga un breve programma **Python** che interroga un controller e produce un report;
5. prevedere che cosa succede quando qualcosa va storto, e fare in modo che il programma lo **dica**;
6. descrivere **NETCONF**, **RESTCONF** e **YANG**, e quando si usano.

---

<a id="l74_1"></a>
## 74.1 Il caso di oggi: il report automatico

Lunedì, ore 8. Il tecnico ti manda la fotografia di uno schermo: venti righe di una tabella, compilate a mano.

> «Ogni lunedì i Supermercati Valli vogliono sapere tre cose sui loro switch: quanti sono, quali non rispondono, quali hanno ancora il software vecchio. Apro il pannello del controller, guardo, copio. Quaranta minuti. La settimana scorsa ho scritto che un negozio era aggiornato, e non lo era.»

I **Supermercati Valli** sono il cliente (inventato) di L61 e L62: un magazzino centrale e cinque negozi, 20 switch in questa prima zona. Hanno un controller, e il controller **sa già tutto**. Il lavoro del lunedì è copiare dati da uno schermo a un altro: il genere di cosa che una persona fa male e un programma fa bene.

In L61 hai visto la porta giusta, l'**API northbound** ([61.4](L61_gestione_rete.md#l61_4)). Oggi la apri: prima guardi come si parla con un'API, poi scrivi il programma.

«Non so programmare», dici. «Meglio», risponde lui. «Così lo leggi piano.»

<a id="l74_p"></a>
### Prova a indovinare

<a id="p-l74-01"></a>
**Prova a indovinare · P-L74-01** · *previsione*

Un programma chiede al controller i dati dello switch `sw-n99-1`, che non esiste. Che cosa riceve?

- **A.** Niente: il controller non risponde e il programma resta in attesa.
- **B.** Una risposta regolare, con un numero che significa «non trovato».
- **C.** Una pagina vuota, identica a quella di uno switch senza dati.
- **D.** La connessione TCP viene rifiutata.

<a id="p-l74-02"></a>
**Prova a indovinare · P-L74-02** · *previsione*

Il programma del report gira ogni lunedì alle 7, da solo. Un lunedì il controller è spento. Qual è il comportamento migliore?

- **A.** Riusare in silenzio i dati della settimana prima.
- **B.** Scrivere un report con «0 apparati».
- **C.** Riprovare all'infinito finché il controller torna.
- **D.** Non produrre nessun report, e dire chiaramente perché.

Le risposte arriveranno nei paragrafi 74.3 e 74.6.

<a id="l74_r"></a>
### Cosa ti serve già sapere

<a id="r-l74-01"></a>
**Controllo lampo · R-L74-01**

Nel JSON di 62.3, quale valore indica `dati["apparati"][0]["nome"]`?

<details>
<summary>Riscontro</summary>

`sw-mag-1`. `dati["apparati"]` è la lista, `[0]` il **primo** elemento (i programmi contano da zero), `["nome"]` la chiave dentro quell'oggetto. Rileggi [62.3 in L62](L62_ansible.md#l62_3).

</details>

<a id="r-l74-02"></a>
**Controllo lampo · R-L74-02**

Che cosa vuol dire che un'operazione è **idempotente**?

<details>
<summary>Riscontro</summary>

Che ripeterla più volte lascia lo stesso risultato che farla una volta sola. Oggi ritrovi la stessa idea nei metodi HTTP. Rileggi [62.8 in L62](L62_ansible.md#l62_8).

</details>

<a id="r-l74-03"></a>
**Controllo lampo · R-L74-03**

Un'applicazione chiede dati al controller: sta usando l'API northbound o southbound? Su quale porta TCP, se usa HTTPS?

<details>
<summary>Riscontro</summary>

**Northbound**: il controller sta in mezzo, e le applicazioni gli parlano «dall'alto» ([61.4 in L61](L61_gestione_rete.md#l61_4)). HTTPS usa la porta **443** ([22.5 in L22](L22_tcp_udp.md#l22_5)).

</details>

---

<a id="l74_2"></a>
## 74.2 Una domanda, una risposta

**HTTP** (*Hypertext Transfer Protocol*) è il protocollo del web: un client manda una **richiesta**, un server manda una **risposta**. Finora l'hai visto al lavoro per le pagine. Ma chi chiede può essere anche un programma, e la risposta può contenere **dati** invece di una pagina.

Una richiesta ha quattro parti:

<a id="t-l74-01"></a>
**Tabella 74.1 · T-L74-01** · anatomia di una richiesta

| Parte | Esempio | A che cosa serve |
| --- | --- | --- |
| **Metodo** | `GET` | che cosa vuoi fare |
| **Indirizzo** (URL) | `https://controller.valli.example/api/apparati/sw-n01-1` | su quale risorsa |
| **Intestazioni** (*headers*) | `Accept: application/json` | informazioni di servizio: formato gradito, credenziali |
| **Corpo** (*body*) | `{"nome": "sw-n06-1", …}` | i dati che mandi; in una GET di solito non c'è |

La risposta ha un **codice di stato**, le sue intestazioni e un corpo. Eccone una vera, presa dal finto controller che userai in 74.7:

```
utente@labvm:~$ curl -i -H "Authorization: Bearer $CONTROLLER_TOKEN" \
  http://127.0.0.1:8000/api/apparati/sw-n01-1
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.12.10
Date: Sun, 20 Dec 2026 13:35:44 GMT
Content-Type: application/json
Content-Length: 98

{
  "nome": "sw-n01-1",
  "ip": "10.20.1.11",
  "versione": "17.09.05",
  "raggiungibile": false
}
```

`curl` è un programma che fa richieste HTTP da riga di comando. `-i` mostra anche le intestazioni della risposta, `-H` ne aggiunge una alla richiesta; la barra `\` in fondo a una riga dice che il comando continua sotto. `$CONTROLLER_TOKEN` sta per un codice segreto, il token: ne parliamo in 74.4. La riga vuota separa le intestazioni dal corpo. Il corpo è JSON, e lo sai leggere.

<a id="f-l74-01"></a>
**Figura 74.1**

![Un programma invia al controller una richiesta HTTP con metodo, indirizzo, intestazioni e corpo. Il controller risponde con un codice di stato, le intestazioni e i dati in JSON. Con un token sbagliato risponde 401, con una risorsa inesistente 404.](../figure/L74/F-L74-01.svg)

Una richiesta REST e la sua risposta. Ogni scambio è completo da solo: il server non ha bisogno di ricordare quello precedente.

Un'**API REST** (*Representational State Transfer*) è un'API costruita con le regole del web. Le idee che contano per te sono tre:

- ogni cosa è una **risorsa** con il suo indirizzo: l'elenco è `/api/apparati`, un singolo switch è `/api/apparati/sw-n01-1`;
- le azioni sono poche e uguali per tutti, i **metodi** HTTP;
- ogni richiesta è **completa da sola**: porta con sé le credenziali e tutto ciò che serve. Il server non deve ricordare la richiesta di prima.

<a id="q-l74-01"></a>
**Ferma e prova · Q-L74-01** · *scelta singola*

Nella risposta di `curl` qui sopra, che cosa dice che il contenuto va letto come JSON?

- **A.** Il codice `200 OK`.
- **B.** L'indirizzo, che contiene `/api/`.
- **C.** La riga `Server:`.
- **D.** L'intestazione `Content-Type: application/json`.

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il codice dice com'è andata, non in che formato sono i dati: anche una pagina web arriva con 200.
- **B.** È solo un nome scelto da chi ha scritto l'API.
- **C.** Dice quale programma ha risposto.
- **D.** Corretta: `Content-Type` dichiara il formato del corpo.

</details>

---

<a id="l74_3"></a>
## 74.3 Cinque verbi e un numero

<a id="t-l74-02"></a>
**Tabella 74.2 · T-L74-02** · i metodi

| Metodo | Che cosa fa | Idempotente? | Esempio |
| --- | --- | --- | --- |
| **GET** | legge, non cambia niente | sì | l'elenco degli switch |
| **POST** | crea una risorsa nuova, o avvia un'azione | **no** | registrare un nuovo switch |
| **PUT** | mette il contenuto che mandi **al posto** di quello che c'è | sì | riscrivere per intero la scheda di uno switch |
| **PATCH** | cambia **solo una parte** | non è garantito | correggere solo la descrizione |
| **DELETE** | cancella | sì | togliere uno switch dismesso |

«Idempotente» conta quando la rete fa i capricci. Mandi una richiesta e la risposta non arriva: l'ha eseguita o no? Con un PUT la rimandi senza pensieri. Con un POST rischi **due** switch registrati, o due cambiamenti avviati.

Occhio alla differenza fra PUT e PATCH. Se con un PUT mandi solo `{"descrizione": "cassa 3"}`, stai dicendo «la scheda **intera** è questa»: gli altri campi possono sparire.

La prima riga della risposta contiene sempre un numero di tre cifre, il codice di stato (`200` nell'esempio qui sopra). La sua prima cifra basta a orientarsi.

<a id="t-l74-03"></a>
**Tabella 74.3 · T-L74-03** · i codici di stato

| Famiglia | Significato | Codici da riconoscere |
| --- | --- | --- |
| **2xx** | fatto | `200` OK · `201` creato · `204` fatto, senza corpo |
| **3xx** | la risorsa è altrove | `301`, `302` |
| **4xx** | **tu** hai sbagliato la richiesta | `400` richiesta malformata · `401` non so chi sei · `403` so chi sei, ma non puoi · `404` non esiste · `429` troppe richieste |
| **5xx** | il problema è **nel server** | `500` errore interno · `503` servizio non disponibile |

Ecco la risposta a **P-L74-01**: è la **B**. Il controller risponde `404 Not Found`, spesso con una spiegazione nel corpo. Il silenzio (**A**) e il rifiuto della connessione (**D**) appartengono a un altro piano: lì la richiesta non ha raggiunto un'API. Qui TCP ha funzionato e l'API anche: è la **risorsa** che manca. E una risposta «vuota ma regolare» (**C**) sarebbe pericolosa, perché confonderebbe «non esiste» con «esiste e non ha dati»: il codice serve a distinguerli.

> **Errore tipico · 401 e 403.** I nomi ingannano: `401 Unauthorized` riguarda l'**autenticazione** (credenziali mancanti o sbagliate), `403 Forbidden` l'**autorizzazione** (ti ho riconosciuto, ma questo non puoi farlo). È la prima distinzione di [54.2](L54_aaa.md#l54_2). Con un 401 controlli il token; con un 403 controlli i permessi, e un token nuovo non serve.

<a id="q-l74-02"></a>
**Ferma e prova · Q-L74-02** · *abbinamento*

| Situazione | Codice |
| --- | --- |
| 1. Il token è scaduto | a. `403` |
| 2. L'account del report prova a cancellare uno switch, e può solo leggere | b. `503` |
| 3. Hai creato una risorsa | c. `401` |
| 4. Il controller si sta riavviando | d. `201` |

<details>
<summary>Riscontro</summary>

**1–c, 2–a, 3–d, 4–b.** La 2 è una buona notizia: l'account ha il minimo dei permessi, ed è quello che vuoi per un programma che deve solo leggere.

</details>

---

<a id="l74_4"></a>
## 74.4 Il token è una password

Il controller deve sapere chi chiede. I modi variano da prodotto a prodotto; uno molto comune è il **token**: una lunga stringa che il server ti consegna e che tu rimandi in ogni richiesta, nell'intestazione `Authorization: Bearer …`. *Bearer* vuol dire «portatore»: chi **porta** il token entra. Non c'è altro controllo. Come una banconota, vale per chi ce l'ha in mano.

Da qui quattro regole:

1. **Solo HTTPS**, e il certificato va **controllato**. Se il tuo programma non si fida del certificato del controller, la soluzione è dargli il certificato dell'autorità interna, non spegnere il controllo. Spegnerlo vuol dire consegnare il token a chiunque si metta in mezzo.
2. **Mai nel codice.** Il codice finisce in Git, in un'e-mail, in una chat con un'AI ([63.4](L63_prompt_ai.md#l63_4)). Il token sta **fuori**: in una **variabile d'ambiente** (un valore che il sistema passa al programma all'avvio) o in un archivio di segreti.
3. **Il minimo dei permessi.** Un account apposta per il report, di **sola lettura** ([53.6](L53_sicurezza_concetti.md#l53_6)).
4. **Una scadenza**, e un modo per revocarlo.

> **Nel mondo reale · «L'ho cancellato subito».** Un segreto finito in un commit Git ci resta anche se la riga viene tolta nel commit dopo: la storia lo conserva ([61.7](L61_gestione_rete.md#l61_7)). L'unico rimedio è **revocare** il segreto e crearne uno nuovo.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: quali sono le quattro parti di una richiesta? Che differenza c'è fra 401, 403 e 404?

---

<a id="l74_5"></a>
## 74.5 Quanto basta di Python

**Python** è un linguaggio di programmazione molto usato nell'automazione di rete: si legge quasi come un testo, e ha librerie pronte per tutto. Per capire il programma del report bastano sei idee.

<a id="t-l74-04"></a>
**Tabella 74.4 · T-L74-04** · sei idee di Python

| Idea | Come si scrive | Che cosa fa |
| --- | --- | --- |
| **Variabile** | `approvata = "17.12.04"` | dà un nome a un valore |
| **Lista e dizionario** | `["a", "b"]` · `{"nome": "sw-mag-1"}` | sono gli array e gli oggetti del JSON |
| **Ciclo** | `for a in apparati:` | ripete le righe rientrate, una volta per elemento |
| **Condizione** | `if not a["raggiungibile"]:` | esegue le righe rientrate solo se è vero |
| **Funzione** | `def leggi_apparati():` | un pezzo di programma con un nome, da richiamare |
| **Importazione** | `import requests` | usa una libreria scritta da altri |

Come in YAML, i **rientri contano**: dicono quali righe stanno «dentro» un ciclo o una funzione.

<a id="es-l74-01"></a>
**Esempio svolto · ES-L74-01** · trovare gli switch che non rispondono

**Domanda:** dalla lista `apparati`, vuoi i nomi di quelli non raggiungibili.

In parole: prendi gli apparati uno alla volta; se uno non è raggiungibile, aggiungi il suo nome a un elenco. In Python, la traduzione è quasi parola per parola:

```python
irraggiungibili = []
for a in apparati:
    if not a["raggiungibile"]:
        irraggiungibili.append(a["nome"])
```

1. `irraggiungibili = []`: una lista vuota, pronta.
2. `for a in apparati:`: a ogni giro `a` è **uno** switch, cioè un dizionario.
3. `if not a["raggiungibile"]:`: il `false` del JSON è diventato `False`; `not` lo rovescia.
4. `append` aggiunge il nome in fondo alla lista.

Python permette di scrivere le stesse quattro righe in una sola, e nel programma la trovi così:

```python
irraggiungibili = [a["nome"] for a in apparati if not a["raggiungibile"]]
```

Si legge da destra: «per ogni `a` non raggiungibile, prendi il nome». Sono equivalenti: usa quella che capisci meglio.

**Il ragionamento in breve:** prima la frase in italiano, poi il codice. Se non sai dirlo in italiano, il problema non è Python.

<a id="q-l74-03"></a>
**Ferma e prova · Q-L74-03** · *scelta singola*

Vuoi l'elenco dei nomi degli switch con software diverso da `17.12.04`. Quale riga è giusta?

- **A.** `[a["versione"] for a in apparati if a["nome"] != "17.12.04"]`
- **B.** `[a["nome"] for a in apparati if a["versione"] == "17.12.04"]`
- **C.** `[a["nome"] for a in apparati if a["versione"] != "17.12.04"]`
- **D.** `[a["nome"] for a in apparati]`

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Nome e versione sono scambiati: confronta il nome con un numero di versione, quindi li prende tutti.
- **B.** `==` vuol dire «uguale»: è l'elenco di quelli **già** aggiornati.
- **C.** Corretta: `!=` vuol dire «diverso».
- **D.** Nessun filtro: tutti i nomi.

</details>

---

<a id="l74_6"></a>
## 74.6 Il programma del report

Ecco il programma intero. Leggilo una volta senza fermarti, poi torna alle spiegazioni.

```python
"""Report settimanale degli switch: legge il controller, non modifica niente."""
import os
import sys
from collections import Counter
from datetime import date

import requests

BASE = os.environ.get("CONTROLLER_URL", "http://127.0.0.1:8000")
APPROVATA = "17.12.04"

def leggi_apparati():
    token = os.environ["CONTROLLER_TOKEN"]
    risposta = requests.get(
        f"{BASE}/api/apparati",
        headers={"Authorization": f"Bearer {token}", "Accept": "application/json"},
        timeout=10,
    )
    risposta.raise_for_status()
    dati = risposta.json()
    if len(dati["apparati"]) != dati["totale"]:
        raise ValueError("elenco incompleto")
    return dati["apparati"]

def scrivi_report(apparati):
    versioni = Counter(a["versione"] for a in apparati)
    irraggiungibili = [a["nome"] for a in apparati if not a["raggiungibile"]]
    da_aggiornare = [a["nome"] for a in apparati if a["versione"] != APPROVATA]

    righe = [f"REPORT SWITCH - {date.today():%d/%m/%Y}", f"Apparati: {len(apparati)}"]
    for versione, quanti in versioni.most_common():
        righe.append(f"  {versione}: {quanti}")
    righe.append(f"Non raggiungibili: {', '.join(irraggiungibili) or 'nessuno'}")
    righe.append(f"Da aggiornare a {APPROVATA}: {', '.join(da_aggiornare) or 'nessuno'}")
    return "\n".join(righe)

if __name__ == "__main__":
    try:
        print(scrivi_report(leggi_apparati()))
    except KeyError as errore:
        sys.exit(f"ERRORE: manca {errore} (variabile d'ambiente o chiave JSON)")
    except (requests.RequestException, ValueError) as errore:
        sys.exit(f"ERRORE: report non prodotto: {errore}")
```

**`leggi_apparati`** parla con il controller.

- `os.environ["CONTROLLER_TOKEN"]` prende il token dall'ambiente. Nel file non c'è nessun segreto.
- `requests.get(…)` fa la GET. `requests` è una libreria molto usata per HTTP; `f"…{BASE}…"` inserisce il valore di una variabile in un testo.
- `timeout=10`: se per dieci secondi non arriva niente, si smette. Senza questa riga `requests` può aspettare **per sempre**.
- `raise_for_status()`: se il codice è 4xx o 5xx, il programma si ferma qui con un errore. Senza, leggerebbe il messaggio d'errore come se fosse l'elenco.
- `risposta.json()` trasforma il testo JSON in liste e dizionari.
- `len(…)` conta gli elementi, e `raise ValueError(…)` ferma tutto con un errore nostro. `len(dati["apparati"]) != dati["totale"]`: il controller dichiara quanti apparati conosce; ne sono arrivati altrettanti? Molte API rispondono **a pagine**, per esempio 25 elementi alla volta. Un report sulla prima pagina sembra perfetto, ed è sbagliato.

**`scrivi_report`** non sa niente di HTTP: riceve una lista, restituisce un testo. Separare «chiedere» da «elaborare» permette di provare la seconda parte con dati inventati. `Counter` conta quante volte compare ogni versione, e `most_common()` le elenca dalla più frequente. `{date.today():%d/%m/%Y}` scrive la data di oggi come giorno/mese/anno. `', '.join(…)` unisce i nomi con una virgola; se l'elenco è vuoto, `or 'nessuno'` mette quella parola. `"\n".join(righe)` unisce le righe andando a capo.

**In fondo**, `if __name__ == "__main__":` vuol dire «solo se il file è stato lanciato come programma». Poi `try` ed `except`: «prova; se va storto così, fai questo». `sys.exit` con un messaggio termina il programma segnalando un **errore** al sistema: chi lo ha lanciato, persona o pianificatore, se ne accorge.

Ecco la risposta a **P-L74-02**: è la **D**. Un programma che gira da solo deve **fallire rumorosamente**. Riusare i dati vecchi in silenzio (**A**) produce un report falso con la data di oggi, ed è peggio di nessun report. «0 apparati» (**B**) è un'altra bugia: non ne ha contati zero, non ha potuto contare. Riprovare qualche volta, con una pausa, è sensato; all'infinito (**C**) vuol dire che nessuno saprà mai che è bloccato.

E lo scopriresti comunque tardi, se nessuno leggesse gli errori. Alle 7 di lunedì il programma lo lancia un pianificatore, per esempio **cron** su Linux: `0 7 * * 1` vuol dire «minuto 0, ora 7, ogni giorno del mese, ogni mese, di lunedì». Decidi **prima** chi riceve il messaggio se va male. E ricorda che cron **non** vede le variabili impostate nel tuo terminale: il token va passato apposta, per esempio da un file leggibile solo dall'account del report.

> **Sotto il cofano · Un dato vecchio è ancora un dato?** Nel report `sw-n01-1` è «non raggiungibile» **e** «da aggiornare». Se non risponde, come fa il controller a conoscere la sua versione? È l'ultima che ha visto. Forse intanto qualcuno l'ha aggiornato sul posto. Un buon report lo direbbe. Il programma copia fedelmente; capire che cosa vuol dire il dato resta compito tuo.

<a id="q-l74-04"></a>
**Ferma e prova · Q-L74-04** · *scelta multipla (più risposte giuste)*

Un collega toglie `raise_for_status()` «perché tanto funziona». Il token scade. Il corpo della risposta 401 è `{"errore": "token mancante o sbagliato"}`. Che cosa succede? Seleziona tutte le risposte corrette.

- **A.** `risposta.json()` funziona: anche il messaggio d'errore è JSON valido.
- **B.** Il programma si ferma alla riga che cerca la chiave `"apparati"`, che non c'è.
- **C.** Il controller rinnova il token da solo.
- **D.** Il messaggio parlerà di una chiave mancante, e chi legge cercherà il guasto nel posto sbagliato.
- **E.** Il report esce giusto: il codice di stato è solo informativo.

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, B, D.**

- **A.** Corretta: il corpo è JSON regolare, ma non è quello che ti aspettavi.
- **B.** Corretta: è un `KeyError`.
- **C.** Il server non rinnova niente di sua iniziativa.
- **D.** Corretta: «manca 'apparati'» manda a cercare un cambiamento dell'API, mentre il problema è il token. Controllare il codice **subito** dà l'errore vero.
- **E.** Il codice di stato è la prima cosa da guardare.

</details>

---

<a id="l74_7"></a>
## 74.7 Laboratorio: un controller finto, un programma vero

Non hai un controller in casa, e non serve. Un secondo programma Python, qui sotto, finge di esserlo: ascolta sul **tuo** computer, conosce 20 switch, controlla il token e risponde con i codici giusti. Tutto ciò che leggi nei riscontri è stato eseguito davvero.

Salvalo come `finto_controller.py`:

```python
"""Finto controller: un'API REST in miniatura, solo per il laboratorio."""
import json
from http.server import BaseHTTPRequestHandler, HTTPServer

TOKEN = "Esempio-Token-Lab-1"  # finto: in un programma vero il segreto non sta nel codice
CAMPI = {"nome", "ip", "versione", "raggiungibile"}
NUOVA, VECCHIA = "17.12.04", "17.09.05"
DA_AGGIORNARE = ("sw-mag-2", "sw-n01-1", "sw-n04-1", "sw-n04-2", "sw-n04-3")
GIU = ("sw-n01-1",)

apparati = {}
for zona, quanti in [("mag", 5), ("n01", 3), ("n02", 3), ("n03", 3), ("n04", 3), ("n05", 3)]:
    rete = 0 if zona == "mag" else int(zona[1:])
    for n in range(1, quanti + 1):
        nome = f"sw-{zona}-{n}"
        apparati[nome] = {
            "nome": nome,
            "ip": f"10.20.{rete}.{10 + n}",
            "versione": VECCHIA if nome in DA_AGGIORNARE else NUOVA,
            "raggiungibile": nome not in GIU,
        }

class Api(BaseHTTPRequestHandler):
    def rispondi(self, codice, dati=None, ammessi=None):
        corpo = b"" if dati is None else json.dumps(dati, indent=2).encode()
        self.send_response(codice)
        if corpo:
            self.send_header("Content-Type", "application/json")
        if ammessi:
            self.send_header("Allow", ammessi)
        if codice != 204:
            self.send_header("Content-Length", str(len(corpo)))
        self.end_headers()
        self.wfile.write(corpo)

    def risorsa(self):
        """Controlla il token; restituisce il nome chiesto, "" per l'elenco, None se ha già risposto."""
        if self.headers.get("Authorization") != f"Bearer {TOKEN}":
            return self.rispondi(401, {"errore": "token mancante o sbagliato"})
        parti = self.path.strip("/").split("/")
        if parti[:2] != ["api", "apparati"] or len(parti) > 3:
            return self.rispondi(404, {"errore": "risorsa inesistente"})
        nome = parti[2] if len(parti) == 3 else ""
        if nome and nome not in apparati:
            return self.rispondi(404, {"errore": f"{nome}: apparato sconosciuto"})
        return nome

    def do_GET(self):
        nome = self.risorsa()
        if nome:
            self.rispondi(200, apparati[nome])
        elif nome == "":
            self.rispondi(200, {"rete": "Supermercati Valli", "totale": len(apparati),
                                "apparati": list(apparati.values())})

    def do_POST(self):
        nome = self.risorsa()
        if nome is None:
            return
        if nome:
            return self.rispondi(405, {"errore": "POST si usa sull'elenco"}, "GET, DELETE")
        try:
            nuovo = json.loads(self.rfile.read(int(self.headers.get("Content-Length", 0))))
        except ValueError:
            nuovo = None
        if not isinstance(nuovo, dict) or set(nuovo) != CAMPI or not isinstance(nuovo["nome"], str):
            return self.rispondi(400, {"errore": "servono nome, ip, versione, raggiungibile"})
        nome = nuovo["nome"]
        if nome in apparati:
            return self.rispondi(409, {"errore": f"{nome}: esiste già"})
        apparati[nome] = nuovo
        self.rispondi(201, nuovo)

    def do_DELETE(self):
        nome = self.risorsa()
        if nome:
            del apparati[nome]
            self.rispondi(204)
        elif nome == "":
            self.rispondi(405, {"errore": "si cancella un apparato alla volta"}, "GET, POST")

if __name__ == "__main__":
    print("Finto controller su http://127.0.0.1:8000 (Ctrl+C per fermarlo)")
    HTTPServer(("127.0.0.1", 8000), Api).serve_forever()
```

Non devi capirlo tutto. Riconosci però `do_GET`, `do_POST` e `do_DELETE`, uno per metodo, e i codici 200, 201, 204, 400, 401, 404, 405 (*method not allowed*: quel metodo, su quella risorsa, non si usa) e 409 (*conflict*: esiste già). Ascolta solo su `127.0.0.1`, cioè solo da questo computer, e usa HTTP **senza** cifratura: va bene unicamente perché i dati non escono dalla macchina.

<a id="a-l74-01"></a>
**Attività · A-L74-01** · dalla richiesta a mano al report

**Preparazione** (Linux; su Ubuntu o Debian può servire prima `sudo apt install python3-venv curl`). Un **ambiente virtuale** tiene le librerie di questo progetto separate dal resto:

```
utente@labvm:~$ mkdir report && cd report
utente@labvm:~/report$ python3 -m venv ve
utente@labvm:~/report$ . ve/bin/activate
(ve) utente@labvm:~/report$ pip install requests
```

Salva nella cartella i due programmi. (Su Windows, in PowerShell, l'ambiente si attiva con `ve\Scripts\Activate.ps1`, e la variabile si imposta con `$env:CONTROLLER_TOKEN = "…"`. I comandi `curl` dei passi 5–7 sono scritti per Linux: in PowerShell virgolette e barre funzionano in un altro modo.)

1. In un **primo** terminale: `python finto_controller.py`. Lascialo aperto.
2. In un **secondo** terminale torna nella cartella e riattiva l'ambiente (`cd ~/report`, poi `. ve/bin/activate`: vale per un terminale alla volta). Lancia `python report.py` **senza** preparare il token. Che cosa dice?
3. Scrivi `export CONTROLLER_TOKEN=sbagliato` e riprova.
4. Scrivi `export CONTROLLER_TOKEN=Esempio-Token-Lab-1` (è il token del finto controller, buono solo qui) e riprova.
5. Fai a mano tre richieste con `curl -i -H "Authorization: Bearer $CONTROLLER_TOKEN"`: l'elenco, lo switch `sw-n04-2`, lo switch `sw-n99-1`. Annota i codici.
6. Crea uno switch, poi rilancia il report:

```
curl -i -X POST -H "Authorization: Bearer $CONTROLLER_TOKEN" -H "Content-Type: application/json" \
  -d '{"nome":"sw-prova-1","ip":"10.20.9.11","versione":"17.12.04","raggiungibile":true}' \
  http://127.0.0.1:8000/api/apparati
```

7. Ripeti **lo stesso** POST. Poi cancella lo switch con `-X DELETE` all'indirizzo `…/api/apparati/sw-prova-1`, due volte.
8. Ferma il controller con Ctrl+C e lancia il report.

<details>
<summary>Che cosa aspettarsi</summary>

- **Passo 2:** `ERRORE: manca 'CONTROLLER_TOKEN' (variabile d'ambiente o chiave JSON)`.
- **Passo 3:** `ERRORE: report non prodotto: 401 Client Error: Unauthorized for url: http://127.0.0.1:8000/api/apparati`.
- **Passo 4:** il report, con la data di oggi:

```
REPORT SWITCH - 20/12/2026
Apparati: 20
  17.12.04: 15
  17.09.05: 5
Non raggiungibili: sw-n01-1
Da aggiornare a 17.12.04: sw-mag-2, sw-n01-1, sw-n04-1, sw-n04-2, sw-n04-3
```

- **Passo 5:** 200, 200, 404. Nel primo terminale compare una riga per richiesta, con il codice: sono i log del server.
- **Passo 6:** `201 Created`; il report ora conta 21 apparati, 16 con la 17.12.04.
- **Passo 7:** il secondo POST riceve **409**: questo server si accorge del doppione; altri creerebbero due voci. Il primo DELETE riceve `204 No Content`, il secondo 404. DELETE è idempotente lo stesso: conta lo **stato finale**, e lo switch, dopo uno o due tentativi, non c'è. La risposta può cambiare.
- **Passo 8:** un messaggio lungo che comincia con `ERRORE: report non prodotto: HTTPConnectionPool(host='127.0.0.1', port=8000)` e contiene `Failed to establish a new connection`. È il caso di P-L74-02: nessun report, e il motivo scritto. Il testo esatto dopo i due punti dipende dal sistema.

</details>

<a id="a-l74-02"></a>
**Attività · A-L74-02** · variante senza istruzioni: il report per zona

Il cliente chiede una riga in più per ogni zona (`mag`, `n01`…): quanti switch sono **da aggiornare** su quanti. Modifica solo `scrivi_report`. Il nome è sempre `sw-ZONA-NUMERO`, e `nome.split("-")` lo divide in una lista di tre pezzi.

<details>
<summary>Che cosa aspettarsi</summary>

Una soluzione possibile, da inserire prima di `return`:

```python
    for zona in sorted({a["nome"].split("-")[1] for a in apparati}):
        gruppo = [a for a in apparati if a["nome"].split("-")[1] == zona]
        vecchi = [a for a in gruppo if a["versione"] != APPROVATA]
        righe.append(f"  {zona}: {len(vecchi)} su {len(gruppo)}")
```

Le parentesi graffe creano un **insieme**, dove ogni zona compare una volta. Il risultato:

```
  mag: 1 su 5
  n01: 1 su 3
  n02: 0 su 3
  n03: 0 su 3
  n04: 3 su 3
  n05: 0 su 3
```

Controllo: la somma dei primi numeri fa 5, quella dei secondi 20. Il negozio 4 salta all'occhio: è rimasto indietro tutto intero, probabilmente un aggiornamento mai fatto. Nell'elenco dei nomi si vedeva molto meno.

</details>

Se vuoi provare un'API vera, Cisco offre ambienti gratuiti chiamati **DevNet Sandbox**, previa registrazione. La disponibilità cambia nel tempo: controlla sul sito ufficiale che cosa è disponibile.

---

<a id="l74_8"></a>
## 74.8 Parlare direttamente con gli apparati: NETCONF e RESTCONF

Il controller ha un'API, ma non tutte le reti hanno un controller. E l'apparato? Finora un programma che parlava con uno switch faceva finta di essere una persona: SSH, `show version`, e poi cercare le parole nel testo. Basta che una nuova versione sposti una colonna, e il programma legge sciocchezze.

L'idea è la stessa di oggi: **dati strutturati**, invece di testo per gli occhi. Servono due cose.

**YANG** è il linguaggio con cui si scrivono i **modelli**: quali dati esistono, come si chiamano, di che tipo sono, quali valori ammettono. Esistono modelli comuni a più costruttori, per esempio `ietf-interfaces`, e modelli del singolo costruttore. YANG è lo **schema**, non un protocollo; i dati viaggiano in XML o in JSON.

Poi serve un protocollo per leggerli e scriverli.

<a id="t-l74-05"></a>
**Tabella 74.5 · T-L74-05** · due protocolli, gli stessi modelli

| | **NETCONF** (RFC 6241) | **RESTCONF** (RFC 8040) |
| --- | --- | --- |
| Trasporto | SSH, porta TCP **830** | HTTPS, porta TCP 443 |
| Formato | XML | XML o JSON |
| Operazioni | `get-config`, `edit-config`, `commit`… | GET, POST, PUT, PATCH, DELETE |
| Punto forte | può offrire una configurazione **candidata**, da validare e applicare tutta insieme | semplice, come qualsiasi API REST |
| Si attiva su IOS XE con | `netconf-yang` | `restconf` e `ip http secure-server` |

Con RESTCONF, una domanda a uno switch dei Valli avrebbe questa forma (esempio **ricostruito**, non eseguito):

```
utente@labvm:~$ BASE=https://sw-n01-2.valli.example/restconf/data
utente@labvm:~$ curl --cacert ca-valli.pem -u report \
  -H "Accept: application/yang-data+json" \
  "$BASE/ietf-interfaces:interfaces/interface=GigabitEthernet1%2F0%2F1"
Enter host password for user 'report':
{
  "ietf-interfaces:interface": {
    "name": "GigabitEthernet1/0/1",
    "description": "CASSA 1",
    "type": "iana-if-type:ethernetCsmacd",
    "enabled": true
  }
}
```

La prima riga mette in `BASE` la parte iniziale dell'indirizzo, solo per accorciare il comando. Il resto segue il modello: `ietf-interfaces` è il modulo YANG, `interfaces` il contenitore, `interface=…` la voce dell'elenco. `%2F` è la barra `/` scritta in modo che non sembri un separatore dell'indirizzo. `--cacert` indica il certificato dell'autorità interna del cliente: il controllo resta **acceso**.

E l'utente `report`? Su IOS XE, se non si configura altro, può entrare solo un utente con privilegio 15, cioè un amministratore. Per lasciare a un account come `report` la sola lettura si aggiungono regole di accesso apposite (**NACM**, *NETCONF Access Control Model*, valide anche per RESTCONF). In ogni caso conviene limitare anche **da dove** si può arrivare a quella porta ([ES-L73-01](L73_sicurezza_avanzata.md#es-l73-01)).

**E Ansible?** Non è un concorrente. Per portare molti apparati in uno stato noto, Ansible ha già tutto: inventario, idempotenza, riepilogo. Per raccogliere dati, incrociarli, produrre qualcosa su misura, un programma Python è più comodo. Se dopo cento righe di Python ti accorgi di aver riscritto Ansible, torna indietro.

<a id="cg-l74-01"></a>
**Caso guidato · CG-L74-01** · aggiungere una descrizione

Vuoi cambiare **solo** la descrizione della `GigabitEthernet1/0/1` di `sw-n01-2` con RESTCONF. Completa.

1. Il metodo giusto è **____**, perché cambia solo una parte; con **____** rischi di riscrivere l'intera interfaccia.
2. Nella richiesta, l'intestazione che dichiara il formato di ciò che **mandi** è **____**; quella che dice che cosa vuoi **ricevere** è `Accept`.
3. Se tutto va bene e non c'è niente da restituire, il codice è **____**.
4. La modifica ora è nella configurazione in esecuzione. Dopo un riavvio c'è ancora? **____**.

<details>
<summary>Riscontro</summary>

1. **PATCH**; con **PUT** quello che non mandi può sparire.
2. **`Content-Type`** (qui `application/yang-data+json`).
3. **`204 No Content`**.
4. **Non è detto**: dipende dall'apparato. Alcuni aggiornano da soli la configurazione di avvio, su altri il salvataggio è un'operazione a parte. Controlla quella di avvio e, se la modifica non c'è, **salvala** ([48.2 in L48](L48_configurazioni_software.md#l48_2)).

</details>

<a id="ct-l74-01"></a>
**Caso tuo · CT-L74-01** · il programma del magazzino Serra

*(Caso inventato.)* La ditta Serra ha un programma di 30 righe che ogni notte legge l'elenco degli access point da un controller e spegne, con un POST, quelli senza client. Una mattina **tutti** gli access point risultano spenti. Leggendo il codice trovi: il token scritto nel file, con i permessi di amministratore; nessun `timeout`; nessun controllo del codice di stato; se manca l'elenco dei client, il programma lo considera vuoto.

1. Ricostruisci che cosa può essere successo.
2. Proponi quattro correzioni, in ordine di importanza.
3. Quale prova avrebbe scoperto il problema prima?

<details>
<summary>Soluzione</summary>

1. Un'ipotesi coerente con gli indizi: quella notte la richiesta dei client ha ricevuto un errore (token senza un permesso, servizio in riavvio…). Il programma non ha guardato il codice, ha trovato un elenco assente, l'ha letto come «nessun client» e ha spento tutto. «Non lo so» è diventato «zero».
2. Prima di tutto: controllare il codice di stato e **fermarsi** se i dati mancano. Poi un limite di sicurezza: se sta per spegnere più di pochi access point, non farlo e avvisare. Poi un account dedicato con i soli permessi necessari, e il token **revocato** e spostato fuori dal file. Infine `timeout` e un registro di ciò che il programma ha fatto.
3. Una prova **con il guasto**: un controller finto che risponde 503, o un token sbagliato. Provare solo il caso in cui tutto funziona non dice niente su quello che succede alle tre di notte.

</details>

---

<a id="l74_9"></a>
## 74.9 Spiegalo con parole tue

<a id="e-l74-01"></a>
**Spiegalo con parole tue · E-L74-01** · *risposta aperta*

Marta ti chiede: «Perché il tecnico non si fa mandare il report dal controller, invece di scrivere un programma? E se il programma sbaglia?». Rispondi in 6–8 righe. Usa: richiesta, risposta, errore, sola lettura.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- ammette che, se il controller produce già quel report, conviene usarlo;
- spiega il programma come una **richiesta** e una **risposta**, più il lavoro di copiatura;
- dice che il programma si ferma e segnala l'**errore**, invece di inventare;
- dice che l'accesso è di **sola lettura**: nel caso peggiore il report manca, la rete non si tocca.

**Esempio:** «Se il controller avesse già quel report, useremmo il suo: un programma in meno da curare. Ma il cliente lo vuole fatto a modo suo. Il programma manda una richiesta al controller, riceve la risposta con i venti switch, e fa quello che il tecnico faceva a mano: conta e confronta. Può sbagliare, sì, se lo abbiamo scritto male; per questo la prima volta abbiamo confrontato il suo report con quello fatto a mano. E se il controller non risponde, non inventa: scrive l'errore e si ferma. Il suo accesso è di sola lettura, quindi il peggio che può capitare è un lunedì senza report.»

</details>

---

<a id="l74_r2"></a>
## Riepilogo

- **Richiesta:** metodo, indirizzo, intestazioni, corpo. **Risposta:** codice, intestazioni, corpo.
- **REST:** ogni risorsa ha un indirizzo, pochi metodi uguali per tutte, ogni richiesta completa da sola.
- **GET** legge, **POST** crea (non idempotente), **PUT** sostituisce, **PATCH** cambia una parte, **DELETE** cancella.
- **2xx** fatto, **4xx** richiesta sbagliata, **5xx** problema del server. `401` chi sei?, `403` non puoi, `404` non c'è.
- Il **token** è una password: HTTPS con certificato controllato, fuori dal codice, pochi permessi, una scadenza.
- In un programma che gira da solo: `timeout`, controllo del codice, elenco completo, errore **rumoroso**. «Non lo so» non è «zero».
- **YANG** descrive i dati; **NETCONF** (SSH, 830, XML) e **RESTCONF** (HTTPS, JSON o XML) li trasportano.

---

<a id="l74_v"></a>
## 74.10 Verifica della lezione

Dieci domande; le ultime quattro ripassano L62, L61, L22 e L54. Annota la sicurezza, poi controlla nel paragrafo 74.11.

<a id="v-l74-01"></a>
### V-L74-01 · scelta singola

Quale metodo usi per leggere l'elenco delle VLAN, sapendo che non deve cambiare niente?

- **A.** POST
- **B.** GET
- **C.** PUT
- **D.** PATCH

<a id="v-l74-02"></a>
### V-L74-02 · lettura di un output

```
HTTP/1.1 403 Forbidden
Content-Type: application/json

{"errore": "l'utente report non può modificare gli apparati"}
```

Il token è valido? La richiesta ha raggiunto il server? Rinnovare il token risolve?

<a id="v-l74-03"></a>
### V-L74-03 · scelta singola

Dopo un POST che crea uno switch, la connessione cade prima che arrivi la risposta. Che cosa conviene fare?

- **A.** Ripetere subito il POST: è idempotente.
- **B.** Considerarlo riuscito.
- **C.** Cancellare tutti gli switch recenti.
- **D.** Controllare con una GET se lo switch esiste, poi decidere.

<a id="v-l74-04"></a>
### V-L74-04 · trova l'errore

Trova almeno tre problemi.

```python
import requests
risposta = requests.get("https://controller.valli.example/api/apparati",
                        headers={"Authorization": "Bearer Esempio-Token-Lab-1"},
                        verify=False)
print(len(risposta.json()["apparati"]), "switch, tutto bene")
```

<a id="v-l74-05"></a>
### V-L74-05 · riordino

Metti in ordine ciò che fa `report.py`.

- **A.** Trasforma il JSON in liste e dizionari.
- **B.** Conta le versioni e scrive le righe.
- **C.** Prende il token dall'ambiente.
- **D.** Controlla il codice di stato.
- **E.** Manda la GET.

<a id="v-l74-06"></a>
### V-L74-06 · risposta aperta

Perché confrontare `totale` con il numero di elementi ricevuti? Fai un esempio di report sbagliato che questo controllo evita.

<a id="v-l74-07"></a>
### V-L74-07 · ripasso L62 · scelta singola

In Ansible, un task già eseguito risponde `ok` e non `changed` alla seconda esecuzione. A quale metodo HTTP somiglia di più questo comportamento, se ripeti la richiesta con gli stessi dati?

- **A.** PUT
- **B.** POST
- **C.** nessuno: HTTP non ha l'idempotenza
- **D.** tutti allo stesso modo

<a id="v-l74-08"></a>
### V-L74-08 · ripasso L61 · scelta singola

Il controller dei Valli si spegne. Che cosa succede alle casse dei negozi, che parlano con il server attraverso gli switch?

- **A.** Si fermano: senza controller gli switch non inoltrano.
- **B.** Funzionano solo quelle con il software nuovo.
- **C.** Continuano: il piano dei dati sta negli switch.
- **D.** Continuano, ma il report automatico le sostituisce.

<a id="v-l74-09"></a>
### V-L74-09 · ripasso L22 · scelta singola

`Failed to establish a new connection`, con un rifiuto immediato. Che cosa è successo, con ogni probabilità?

- **A.** Il token è sbagliato.
- **B.** L'host ha risposto, ma su quella porta TCP nessun programma è in ascolto.
- **C.** La risorsa non esiste.
- **D.** Il JSON non è valido.

<a id="v-l74-10"></a>
### V-L74-10 · ripasso L54 · risposta breve

Indica quali codici di stato corrispondono a un fallimento della prima A e della seconda A di AAA. Che cosa manca, in `report.py`, della terza?

---

<a id="l74_s"></a>
## 74.11 Soluzioni ragionate

<a id="s-v-l74-01"></a>
### Soluzione V-L74-01

**Risposta corretta: B.**

- **A.** POST crea o avvia qualcosa.
- **B.** Corretta: GET legge.
- **C.** PUT sostituisce il contenuto.
- **D.** PATCH lo modifica in parte.

Rileggi [74.3](#l74_3).

<a id="s-v-l74-02"></a>
### Soluzione V-L74-02

Il server ha risposto, quindi la richiesta è arrivata. Il token è valido: il server **sa** che sei `report`. Rinnovarlo non cambia niente, perché il nuovo avrebbe gli stessi permessi. O la richiesta è sbagliata (perché un report sta **modificando**?) o serve un account diverso. Rileggi [74.3](#l74_3).

<a id="s-v-l74-03"></a>
### Soluzione V-L74-03

**Risposta corretta: D.**

- **A.** POST **non** è idempotente: rischi un doppione.
- **B.** Potrebbe non essere mai arrivato.
- **C.** Cancelleresti anche cose buone.
- **D.** Corretta: GET non cambia niente e toglie il dubbio.

Rileggi [74.3](#l74_3).

<a id="s-v-l74-04"></a>
### Soluzione V-L74-04

1. Il **token nel codice**. 2. **`verify=False`**: il certificato non viene controllato, e il token può finire a chi si mette in mezzo. 3. Nessun **`timeout`**. 4. Nessun controllo del **codice di stato**. 5. Nessun confronto con `totale`. 6. «Tutto bene» non lo dice nessuno: il programma ha solo **contato**. Rileggi [74.4](#l74_4) e [74.6](#l74_6).

<a id="s-v-l74-05"></a>
### Soluzione V-L74-05

**Ordine corretto: C, E, D, A, B.**

Il codice di stato si controlla **prima** di leggere il corpo. Rileggi [74.6](#l74_6).

<a id="s-v-l74-06"></a>
### Soluzione V-L74-06

Perché molte API rispondono a pagine: senza accorgertene puoi leggere solo la prima. Esempio: 20 switch, pagine da 10. Il report dice «Apparati: 10» e segnala da aggiornare solo `sw-mag-2` e `sw-n01-1`; i tre switch vecchi del negozio 4 erano nella seconda pagina, e nessuno li aggiorna. Il controllo ferma il programma invece di far passare per completo un elenco a metà. Rileggi [74.6](#l74_6).

<a id="s-v-l74-07"></a>
### Soluzione V-L74-07

**Risposta corretta: A.**

- **A.** Corretta: rimandare lo stesso PUT lascia la risorsa nello stesso stato.
- **B.** Un POST ripetuto può creare due risorse.
- **C.** L'idempotenza è una proprietà definita anche per i metodi HTTP.
- **D.** POST non lo è, e PATCH non lo garantisce.

Rileggi [62.8 in L62](L62_ansible.md#l62_8).

<a id="s-v-l74-08"></a>
### Soluzione V-L74-08

**Risposta corretta: C.**

- **A.** Il traffico degli utenti non passa dal controller.
- **B.** La versione non c'entra.
- **C.** Corretta: si perde la gestione centrale, non l'inoltro.
- **D.** Un report non trasporta pacchetti.

Rileggi [61.4 in L61](L61_gestione_rete.md#l61_4).

<a id="s-v-l74-09"></a>
### Soluzione V-L74-09

**Risposta corretta: B.**

- **A.** Con un token sbagliato la connessione si apre, e arriva un 401.
- **B.** Corretta: al SYN arriva subito un RST. Se invece non tornasse niente, il programma aspetterebbe fino al `timeout`: un filtro, o un host spento.
- **C.** Sarebbe un 404: di nuovo, una risposta.
- **D.** Il JSON si legge molto dopo.

Rileggi [22.4 in L22](L22_tcp_udp.md#l22_4).

<a id="s-v-l74-10"></a>
### Soluzione V-L74-10

**Autenticazione** fallita: `401`. **Autorizzazione** fallita: `403`. La terza è l'**accounting**: il registro di chi ha chiesto che cosa e quando. `report.py` non lo scrive; lo tiene il server, nei suoi log. È un motivo per dare al report un account **suo**: nel registro si distingue da te. Rileggi [54.2 in L54](L54_aaa.md#l54_2).

---

<a id="l74_k"></a>
## 74.12 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L74-01 | Le quattro parti di una richiesta HTTP? | Metodo, indirizzo, intestazioni, corpo |
| K-L74-02 | PUT o PATCH? | PUT sostituisce tutto; PATCH cambia una parte |
| K-L74-03 | Quale metodo comune non è idempotente? | POST: ripeterlo può creare due risorse |
| K-L74-04 | 401, 403, 404? | Non so chi sei; non puoi; non esiste |
| K-L74-05 | 4xx e 5xx? | Sbagliata la richiesta; problema del server |
| K-L74-06 | Dove sta il token? | Fuori dal codice: variabile d'ambiente o archivio di segreti |
| K-L74-07 | Tre protezioni in un programma che interroga un'API? | `timeout`, controllo del codice di stato, controllo che l'elenco sia completo |
| K-L74-08 | Che cos'è YANG? | Il linguaggio che descrive i modelli dei dati, non un protocollo |
| K-L74-09 | NETCONF e RESTCONF: trasporto e formato? | SSH 830, XML; HTTPS, JSON o XML |

---

<a id="l74_f"></a>
## Fonti della lezione

- R. Fielding e altri, *HTTP Semantics*, RFC 9110, 2022 (metodi, idempotenza, codici di stato); L. Dusseault, J. Snell, *PATCH Method for HTTP*, RFC 5789, 2010.
- M. Jones, D. Hardt, *Bearer Token Usage*, RFC 6750, 2012.
- R. Enns e altri, *NETCONF*, RFC 6241, 2011; M. Bjorklund, *YANG 1.1*, RFC 7950, 2016; A. Bierman e altri, *RESTCONF Protocol*, RFC 8040, 2017.
- Cisco, *Programmability Configuration Guide, IOS XE 17.12*, «RESTCONF Protocol» (attivazione, utente con privilegio 15, codici 200, 201 e 204) (consultata in sintesi il 20/12/2026).
- Cisco, *Programmability Configuration Guide, IOS XE 17.17.x*, «Model Based AAA» (accesso iniziale al solo privilegio 15, regole NACM per gli altri utenti): <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/1717/b_1717_programmability_cg/m_1717_prog_model_based_aaa.html>.
- Documentazione di Python (`http.server`, `os.environ`, `collections.Counter`) e della libreria Requests (`timeout`, `raise_for_status`, `verify`) (Python 3.15.3, Requests 2.34.2).
- Cisco, *Configure NETCONF/YANG for Cisco IOS XE 16.X Platforms* (il salvataggio nella configurazione di avvio è un'operazione separata): <https://www.cisco.com/c/en/us/support/docs/storage-networking/management/200933-YANG-NETCONF-Configuration-Validation.html>.
- Cisco, *DevNet Sandbox FAQs* (ambienti gratuiti, serve un account Cisco.com): <https://developer.cisco.com/docs/sandbox/faqs/>. La disponibilità va controllata sul sito.

I programmi e gli output di 74.2 e 74.7 sono stati eseguiti il 20 e il 22/12/2026 con Python 3.12.10 e Requests 2.34.2, su Windows: le righe di comando sono mostrate come su Linux. L'esempio RESTCONF di 74.8 è ricostruito. I Supermercati Valli, la ditta Serra, il token e l'API `/api/apparati` sono inventati: un controller vero usa altri indirizzi, descritti nella sua documentazione.

---

[← Lezione 73 · Sicurezza oltre le ACL](L73_sicurezza_avanzata.md) · [Indice](../README.md#indice) · [Lezione 75 · Osservare la rete →](L75_osservare.md)
