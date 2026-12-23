<a id="l16"></a>
# Lezione 16 · Subnetting 2: dividere una rete

*Parte III · Indirizzi e destinazioni*

| | |
| --- | --- |
| **Durata** | Circa due ore. Conviene dividerla in due sedute, con la pausa dopo il paragrafo 16.4. |
| **Ti serve** | Carta a quadretti, matita, la scheda riassuntiva di L15 (F-L15-07). Per l'attività 16.7, Packet Tracer. |
| **Prima di questa lezione** | [L15 Subnetting 1](L15_subnetting_1.md): blocchi, 2ʰ indirizzi, rete e broadcast, metodo dei blocchi. |
| **Esame CCNA v2.0** | 1.3: suddividere un blocco in sottoreti, scegliere la maschera in base al numero di reti o di host. |

**Alla fine di questa lezione saprai:**

1. spiegare che cosa vuol dire **prendere in prestito** bit dalla parte di host;
2. calcolare quante **sottoreti** e quanti **host** si ottengono con un certo prefisso;
3. scegliere il prefisso giusto partendo da quante reti o quanti host servono;
4. **elencare** le sottoreti, con rete, primo host, ultimo host e broadcast, senza sovrapposizioni;
5. fare lo stesso quando il confine cade nel terzo ottetto.

---

<a id="l16_1"></a>
## 16.1 Il problema di oggi: quattro reti per l'officina

L'officina cresce. Oggi nella rete `192.168.10.0/24` c'è tutto: i PC dell'ufficio, il server del gestionale, la stazione di diagnosi, il tablet e l'etichettatrice del magazzino, la stampante, il telefono di Marta. E Marta vuole aggiungere il Wi-Fi per i clienti in sala d'attesa.

Il tecnico non è tranquillo:

> «Un cliente che si collega al Wi-Fi della sala d'attesa sarebbe nella stessa rete del server con la contabilità. Ogni broadcast di ogni telefono arriva a tutti. E se un giorno c'è un problema, non si capisce da dove arriva. Prima di comprare lo switch nuovo, facciamo un piano: dividiamo la rete in quattro reti separate. Ufficio, officina, magazzino, ospiti.»

Lo switch gestito arriverà più avanti (Parte IV): da lì, passo dopo passo, le reti diventeranno vere. Oggi le progettiamo **sulla carta**: quattro reti, ricavate da `192.168.10.0/24`, che non si sovrappongano.

<a id="l16_p"></a>
### Prova a indovinare

<a id="p-l16-01"></a>
**Prova a indovinare · P-L16-01** · *previsione*

Se dividi `192.168.10.0/24` in **quattro** reti uguali, che prefisso avranno?

- **A.** `/4`
- **B.** `/25`
- **C.** `/26`
- **D.** `/28`

<a id="p-l16-02"></a>
**Prova a indovinare · P-L16-02** · *previsione*

Dividere una rete in più pezzi fa **perdere** qualche indirizzo utilizzabile per i dispositivi?

- **A.** No: la somma degli host resta 254.
- **B.** Sì: ogni sottorete ha la sua rete e il suo broadcast, quindi si perdono 2 indirizzi per ogni pezzo in più.
- **C.** Sì: si perde metà degli indirizzi.
- **D.** No, anzi se ne guadagnano.

Le risposte arriveranno nei paragrafi 16.2 e 16.3.

<a id="l16_r"></a>
### Cosa ti serve già sapere

<a id="r-l16-01"></a>
**Controllo lampo · R-L16-01**

Quanti indirizzi ha un blocco `/27`, e quanti sono assegnabili?

<details>
<summary>Riscontro</summary>

h = 32 − 27 = 5 bit host: 2⁵ = **32** indirizzi, **30** assegnabili (si tolgono rete e broadcast). Rileggi [15.3 in L15](L15_subnetting_1.md#l15_3).

</details>

<a id="r-l16-02"></a>
**Controllo lampo · R-L16-02**

Con maschera 255.255.255.224, qual è la dimensione del blocco?

<details>
<summary>Riscontro</summary>

256 − 224 = **32**. Rileggi [15.6 in L15](L15_subnetting_1.md#l15_6).

</details>

---

<a id="l16_2"></a>
## 16.2 Prendere in prestito bit

In `192.168.10.0/24` ci sono 24 bit di rete e 8 bit di host. Per dividere la rete in più sottoreti, il trucco è **allungare il prefisso**: alcuni bit che erano di host diventano di rete. Si dice che li **prendi in prestito** (*borrow*).

Ogni bit preso in prestito **raddoppia** il numero di sottoreti e **dimezza** la grandezza di ciascuna:

<a id="t-l16-01"></a>
**Tabella 16.1 · T-L16-01** · dividere un `/24`

| Bit presi in prestito | Nuovo prefisso | Sottoreti | Indirizzi per sottorete | Host per sottorete | Maschera |
| --- | --- | --- | --- | --- | --- |
| 0 | `/24` | 1 | 256 | 254 | 255.255.255.0 |
| 1 | `/25` | 2 | 128 | 126 | 255.255.255.128 |
| 2 | `/26` | 4 | 64 | 62 | 255.255.255.192 |
| 3 | `/27` | 8 | 32 | 30 | 255.255.255.224 |
| 4 | `/28` | 16 | 16 | 14 | 255.255.255.240 |
| 5 | `/29` | 32 | 8 | 6 | 255.255.255.248 |
| 6 | `/30` | 64 | 4 | 2 | 255.255.255.252 |

Le due formule da ricordare, con **n** bit presi in prestito e **h** bit di host rimasti:

- **sottoreti = 2ⁿ**
- **host per sottorete = 2ʰ − 2**

Ecco la risposta a **P-L16-01**: è la **C**, **`/26`**. Quattro sottoreti = 2², quindi 2 bit in prestito: 24 + 2 = 26. Il `/4` (**A**) è il numero di reti scambiato per un prefisso. Il `/25` (**B**) dà solo due reti. Il `/28` (**D**) ne dà sedici: va bene se ne servono di più, ma ogni rete avrebbe solo 14 host.

<a id="f-l16-01"></a>
**Figura 16.1**

![La retta da 0 a 255 divisa una volta in due blocchi da 128, poi in quattro da 64, poi in otto da 32: ogni bit preso in prestito dimezza i blocchi e ne raddoppia il numero.](../figure/L16/F-L16-01.svg)

Ogni bit preso in prestito spezza ogni blocco in due: un `/24` diventa due `/25`, poi quattro `/26`, poi otto `/27`.

<a id="q-l16-01"></a>
**Ferma e prova · Q-L16-01** · *calcolo*

Dividi `192.168.10.0/24` prendendo in prestito **3** bit. Quante sottoreti ottieni, con che prefisso, e quanti host ha ciascuna?

<details>
<summary>Riscontro</summary>

2³ = **8 sottoreti**, prefisso **`/27`**, ciascuna con 2⁵ − 2 = **30 host**. Se hai risposto 6 host, hai usato i 3 bit in prestito (2³ − 2) al posto dei 5 bit di host rimasti; se 32, hai dimenticato rete e broadcast.

</details>

---

<a id="l16_3"></a>
## 16.3 Elencare le sottoreti

Una volta deciso il prefisso, le sottoreti si elencano con il metodo dei blocchi di L15: la prima parte dall'indirizzo di rete di partenza, e ognuna successiva comincia **una dimensione di blocco** più avanti.

<a id="es-l16-01"></a>
**Esempio svolto · ES-L16-01** · le quattro reti dell'officina

`192.168.10.0/24` diviso in `/26`. Dimensione del blocco: 256 − 192 = **64**. Inizi: 0, 64, 128, 192.

<a id="t-l16-02"></a>
**Tabella 16.2 · T-L16-02** · le quattro reti dell'officina, sulla carta

| Rete | Sottorete | Primo host | Ultimo host | Broadcast |
| --- | --- | --- | --- | --- |
| Ufficio | `192.168.10.0/26` | 192.168.10.1 | 192.168.10.62 | 192.168.10.63 |
| Officina | `192.168.10.64/26` | 192.168.10.65 | 192.168.10.126 | 192.168.10.127 |
| Magazzino | `192.168.10.128/26` | 192.168.10.129 | 192.168.10.190 | 192.168.10.191 |
| Ospiti | `192.168.10.192/26` | 192.168.10.193 | 192.168.10.254 | 192.168.10.255 |

**Il ragionamento in breve:** ogni riga comincia dove finisce la precedente più uno; il broadcast di ogni riga è l'inizio della successiva meno uno. Se questo vale per tutte le righe e l'ultimo broadcast coincide con il broadcast della rete di partenza (`.255`), non hai saltato e non hai sovrapposto nulla.

Ecco la risposta a **P-L16-02**: è la **B**. Prima c'erano 254 host. Ora ogni `/26` ne ha 62, e 4 × 62 = **248**: se ne sono persi **6**, cioè una rete e un broadcast in più per ognuna delle tre sottoreti aggiunte. Non resta tutto uguale (**A**), non si perde metà (**C**: sarebbero 127), e non si guadagna niente (**D**). È il prezzo della separazione, ed è un prezzo piccolo.

> **Nel mondo reale · E gli indirizzi di oggi?** Con questo piano, il tablet (`.200`) e l'etichettatrice (`.210`) finirebbero nella rete degli ospiti, e la stazione di diagnosi (`.40`) in quella dell'ufficio. Quando le reti diventeranno vere, molti dispositivi cambieranno indirizzo. Si fa una volta, con calma, seguendo il piano: è proprio per questo che il piano si scrive prima.

<a id="cg-l16-01"></a>
**Caso guidato · CG-L16-01** · otto reti

Dividi `172.16.5.0/24` in **8** sottoreti uguali. Completa.

1. Bit in prestito: **____**; prefisso: **____**; maschera: **____**.
2. Dimensione del blocco: **____**.
3. Completa la tabella (prime tre e ultima sottorete).

| N. | Sottorete | Primo host | Ultimo host | Broadcast |
| --- | --- | --- | --- | --- |
| 1 | **________** | **________** | **________** | **________** |
| 2 | **________** | **________** | **________** | **________** |
| 3 | **________** | **________** | **________** | **________** |
| 8 | **________** | **________** | **________** | **________** |

<details>
<summary>Riscontro</summary>

1. **3** bit (2³ = 8); **`/27`**; **255.255.255.224**.
2. 256 − 224 = **32**.
3.

| N. | Sottorete | Primo host | Ultimo host | Broadcast |
| --- | --- | --- | --- | --- |
| 1 | `172.16.5.0/27` | 172.16.5.1 | 172.16.5.30 | 172.16.5.31 |
| 2 | `172.16.5.32/27` | 172.16.5.33 | 172.16.5.62 | 172.16.5.63 |
| 3 | `172.16.5.64/27` | 172.16.5.65 | 172.16.5.94 | 172.16.5.95 |
| 8 | `172.16.5.224/27` | 172.16.5.225 | 172.16.5.254 | 172.16.5.255 |

Controllo: l'ottava comincia a 7 × 32 = 224 e finisce a 255, il broadcast del `/24` di partenza.

</details>

---

<a id="l16_4"></a>
## 16.4 Scegliere il prefisso: quante reti, quanti host

Nella pratica nessuno ti dice «prendi 3 bit». Ti dicono: «servono **tante reti**» oppure «ogni rete deve avere **tanti host**». Il prefisso si sceglie dai requisiti.

**Se conosci il numero di reti (R):** cerca il più piccolo n tale che **2ⁿ ≥ R**.

**Se conosci il numero di host per rete (H):** cerca il più piccolo h tale che **2ʰ − 2 ≥ H**; il prefisso è 32 − h.

Spesso valgono **entrambi** i vincoli, e bisogna controllare che stiano insieme.

<a id="es-l16-02"></a>
**Esempio svolto · ES-L16-02** · sei reti da almeno 25 host

Da `192.168.50.0/24` servono **6 reti**, ognuna con **almeno 25 host**.

1. **Reti:** 2² = 4 non basta, 2³ = 8 ≥ 6. Servono **3 bit** → `/27`.
2. **Host:** con `/27` restano 5 bit: 2⁵ − 2 = **30** ≥ 25. Va bene.
3. **Verifica d'insieme:** 8 reti da 30 host. Ne usi 6, e **2 restano di riserva**: ottimo per crescere.
4. **Prima sottorete:** `192.168.50.0/27`; l'ultima delle sei, la sesta, comincia a 5 × 32 = 160: `192.168.50.160/27`.

E se servissero 6 reti da almeno **40** host? Con `/27` gli host sono 30: troppo pochi. Con `/26` gli host sono 62, ma le reti solo 4: troppo poche. **Non si può** con un solo `/24`: ogni rete chiede almeno un `/26`, e 6 × 64 = 384 indirizzi non stanno in 256. L'unica strada è un blocco di partenza più grande (per esempio un `/23`). Il **VLSM** di L17 aiuta invece quando le reti hanno grandezze diverse, per esempio una da 40 host e cinque da 20.

**Il ragionamento in breve:** dai requisiti ricavi n (reti) e h (host); n + h non può superare i bit di host del blocco di partenza. Se li supera, il blocco è troppo piccolo.

<a id="q-l16-02"></a>
**Ferma e prova · Q-L16-02** · *scelta singola*

Da `10.1.1.0/24` servono reti con almeno **100 host** ciascuna. Qual è il prefisso più lungo (le reti più piccole) che va bene, e quante reti ottieni?

- **A.** `/25`, 2 reti
- **B.** `/26`, 4 reti
- **C.** `/24`, 1 rete
- **D.** `/27`, 8 reti

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Giusto: con `/25` gli host sono 2⁷ − 2 = 126 ≥ 100, e le reti sono 2.
- **B.** Con `/26` gli host sono 62: troppo pochi.
- **C.** Va bene come numero di host, ma non è il prefisso **più lungo**: sprecheresti metà del blocco.
- **D.** 30 host: troppo pochi.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, prova a rispondere: quanti bit servono per 5 reti? Quanti host ha un `/28`?

---

<a id="l16_5"></a>
## 16.5 Quando il confine cade nel terzo ottetto

Con blocchi più grandi, come quelli delle aziende con il `10.`, le sottoreti possono essere più grandi di 256 indirizzi. Allora l'ottetto interessante è il **terzo**, e il quarto varia per intero.

<a id="es-l16-03"></a>
**Esempio svolto · ES-L16-03** · `10.20.0.0/16` in sedici reti

1. **Reti:** 16 = 2⁴ → **4 bit** in prestito → `/20`.
2. **Maschera:** 20 bit a 1 = 255.255.**240**.0. L'ottetto interessante è il **terzo**.
3. **Dimensione del blocco nel terzo ottetto:** 256 − 240 = **16**.
4. **Host:** h = 32 − 20 = 12 bit: 2¹² − 2 = **4.094** host per rete.
5. **Elenco:**

| N. | Sottorete | Primo host | Ultimo host | Broadcast |
| --- | --- | --- | --- | --- |
| 1 | `10.20.0.0/20` | 10.20.0.1 | 10.20.15.254 | 10.20.15.255 |
| 2 | `10.20.16.0/20` | 10.20.16.1 | 10.20.31.254 | 10.20.31.255 |
| 3 | `10.20.32.0/20` | 10.20.32.1 | 10.20.47.254 | 10.20.47.255 |
| 16 | `10.20.240.0/20` | 10.20.240.1 | 10.20.255.254 | 10.20.255.255 |

Nota la forma: il terzo ottetto va a salti di 16; nel broadcast il terzo ottetto è «inizio della successiva meno uno» e il quarto è **255**; il primo host ha il quarto ottetto a **1**, l'ultimo a **254**.

> **Errore tipico · «L'ultimo host di `10.20.0.0/20` è `10.20.0.254`».** No: quella sottorete non finisce nel terzo ottetto 0, ma nel 15. Ci sono dentro `10.20.1.x`, `10.20.2.x`… fino a `10.20.15.x`. Quando l'ottetto interessante è il terzo, dentro ogni sottorete il quarto ottetto fa il giro completo da 0 a 255 più volte, tante quanto è grande il blocco nel terzo ottetto: qui, con `/20`, sedici.

<a id="q-l16-03"></a>
**Ferma e prova · Q-L16-03** · *calcolo*

L'host `10.20.37.200` appartiene a una delle sottoreti `/20` di ES-L16-03. Quale? Qual è il suo broadcast?

<details>
<summary>Riscontro</summary>

Nel terzo ottetto, il più grande multiplo di 16 che non supera 37 è **32**. Sottorete **`10.20.32.0/20`**, broadcast **`10.20.47.255`**. È la terza riga della tabella.

</details>

---

<a id="l16_6"></a>
## 16.6 Due note per l'esame

**La sottorete zero e quella «tutta a uno».** In alcuni libri vecchi si legge che la **prima** sottorete (quella con i bit presi in prestito tutti a 0, come `192.168.10.0/26`) e l'**ultima** (bit tutti a 1, come `192.168.10.192/26`) «non si usano», e che le sottoreti sono quindi 2ⁿ − 2. Era una regola degli anni '80. Da decenni si usano entrambe, e gli apparati Cisco le accettano senza configurazioni speciali. All'esame e in questo libro: **sottoreti = 2ⁿ**.

**I collegamenti fra due router.** Un collegamento con solo due estremità (due router) non ha bisogno di 62 indirizzi: un **`/30`** dà esattamente 2 host. Esiste anche il **`/31`**, che con 2 indirizzi in tutto li assegna entrambi, senza rete né broadcast: è un'eccezione riservata ai collegamenti punto-punto (RFC 3021). Li userai in L17 e nella Parte V.

---

<a id="l16_7"></a>
## 16.7 Due sottoreti su uno switch

<a id="a-l16-01"></a>
**Attività · A-L16-01** · vicini di switch, non di rete

1. Apri `L02_primo_lab.pkt`. Modifica gli indirizzi così (maschera 255.255.255.128 per tutti):
   - PC0: `192.168.1.10`
   - PC1: `192.168.1.100`
   - PC2: `192.168.1.200`
2. Prima di provare, **prevedi** sul quaderno: da PC0, il ping verso PC1 funziona? E verso PC2?
3. Prova i due ping.
4. Rimetti PC1 a `192.168.1.11` e PC2 a `192.168.1.12`, con maschera 255.255.255.0 su tutti, e ripeti. Salva: le prossime lezioni partono da questi indirizzi.

<details>
<summary>Che cosa aspettarsi</summary>

Con `/25` il blocco è di 128: PC0 e PC1 stanno in `192.168.1.0/25` (da .0 a .127), PC2 in `192.168.1.128/25`. Il ping **PC0 → PC1 funziona**, **PC0 → PC2 no**: per PC0, PC2 è remoto e serve un gateway che non c'è. Lo switch è lo stesso, ma le reti sono due. Attenzione: i **broadcast** di PC0 arrivano ancora anche a PC2, perché uno switch senza VLAN non li divide (L12). A separarli saranno le VLAN (L27). Con 255.255.255.0 tornano tutti in un'unica rete e i ping funzionano.

Anche nell'officina, quando le quattro reti saranno vere, per farle parlare servirà un router (Parte V, L36).

</details>

<a id="ct-l16-01"></a>
**Caso tuo · CT-L16-01** · la scuola

Una scuola ha ricevuto `172.20.64.0/18` e vuole una rete per ogni aula, **40 aule**, con almeno **200 dispositivi** per aula (studenti, tablet, telefoni sul Wi-Fi). Proponi un prefisso, verifica i due vincoli e scrivi la prima, la seconda e l'ultima sottorete.

<details>
<summary>Soluzione</summary>

1. **Host:** 2⁸ − 2 = 254 ≥ 200, mentre 2⁷ − 2 = 126 non basta: h = **8** → `/24`.
2. **Reti:** dal `/18` al `/24` sono 6 bit in prestito: 2⁶ = **64** reti ≥ 40. Va bene, con 24 reti di riserva.
3. **Elenco:** con `/24` ogni rete occupa un valore del terzo ottetto. Il blocco `/18` va da `172.20.64.0` a `172.20.127.255`.
   - prima: **`172.20.64.0/24`** (host da .64.1 a .64.254, broadcast `172.20.64.255`);
   - seconda: **`172.20.65.0/24`**;
   - ultima (la 64ª): **`172.20.127.0/24`**, broadcast `172.20.127.255`.

Se hai scelto `/23` (510 host) hai rispettato il requisito degli host, ma non quello delle reti: ne ottieni solo 32, e ne servono 40. Una buona risposta controlla **entrambi** i vincoli.

</details>

---

<a id="l16_8"></a>
## 16.8 Spiegalo con parole tue

<a id="e-l16-01"></a>
**Spiegalo con parole tue · E-L16-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, perché il tecnico vuole dividere la rete in quattro e che cosa si «paga» dividendola. Usa le parole broadcast, sicurezza e indirizzi.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che reti separate, ognuna con la sua VLAN (L27), dividono i **broadcast** (L12) e permettono di controllare chi parla con chi, con regole sul router (**sicurezza**: gli ospiti lontani dal server; le regole sono le ACL di L55);
- dice che ogni rete ha un pezzo dei 256 **indirizzi**, e che si perdono pochi indirizzi per rete e broadcast di ciascuna;
- accenna che servirà un router per farle parlare e che alcuni dispositivi cambieranno indirizzo.

**Esempio:** «Adesso clienti, PC, server e macchine stanno tutti nella stessa stanza: ognuno sente tutti gli annunci che fanno gli altri, e chiunque si colleghi al Wi-Fi è vicino di casa del gestionale. Dividendo in quattro reti, gli ospiti avranno la loro: per arrivare al server dovranno passare dal router, e lì potremo mettere una regola che li ferma. Ogni rete avrà 62 indirizzi utilizzabili, più che sufficienti: in tutto ne perdiamo sei, il prezzo dei confini. Quando arriverà lo switch nuovo cambieremo gli indirizzi seguendo il piano.»

</details>

---

<a id="l16_r2"></a>
## Riepilogo

- Dividere una rete = **prendere in prestito** bit di host: il prefisso si allunga.
- Con **n** bit in prestito e **h** bit di host rimasti: **sottoreti = 2ⁿ**, **host = 2ʰ − 2**. Ogni bit in più raddoppia le reti e dimezza gli indirizzi di ciascuna.
- Le sottoreti si elencano a salti di **una dimensione di blocco** (256 − maschera nell'ottetto interessante). Ogni riga comincia dal broadcast precedente più uno, e l'ultimo broadcast coincide con quello del blocco di partenza.
- Dai requisiti: reti → 2ⁿ ≥ R; host → 2ʰ − 2 ≥ H; controlla che n + h stia nei bit disponibili.
- Se l'ottetto interessante è il **terzo**, il quarto fa il giro completo: primo host `x.y.z.1`, broadcast `x.y.(z+blocco−1).255`.
- La prima e l'ultima sottorete **si usano** (sottoreti = 2ⁿ). Collegamenti fra due router: `/30`, o `/31`.
- Piano dell'officina (sulla carta): `192.168.10.0/26` ufficio, `.64/26` officina, `.128/26` magazzino, `.192/26` ospiti.

---

<a id="l16_v"></a>
## 16.9 Verifica della lezione

Dieci domande; le ultime tre ripassano L12, L13 e L15. Annota la sicurezza, poi controlla nel paragrafo 16.10.

<a id="v-l16-01"></a>
### V-L16-01 · calcolo

Quante sottoreti e quanti host per sottorete ottieni dividendo un `/24` in `/29`?

<a id="v-l16-02"></a>
### V-L16-02 · scelta singola

Servono **12 reti** da un `/24`. Qual è il prefisso con più host per rete che le permette?

- **A.** `/26`
- **B.** `/27`
- **C.** `/28`
- **D.** `/29`

<a id="v-l16-03"></a>
### V-L16-03 · calcolo

Elenca tutte le sottoreti `/26` di `10.8.3.0/24`, con il loro broadcast.

<a id="v-l16-04"></a>
### V-L16-04 · trova l'errore

Un collega divide `192.168.7.0/24` in `/27` e scrive: «Seconda sottorete: `192.168.7.32/27`, primo host .33, ultimo host .63, broadcast .64». Correggi.

<a id="v-l16-05"></a>
### V-L16-05 · scenario

Da `192.168.100.0/24` servono 3 reti: una da **100 host**, due da **50 host**. Si può fare con sottoreti tutte uguali? Motiva.

<a id="v-l16-06"></a>
### V-L16-06 · calcolo

`172.16.0.0/16` è diviso in `/22`. Quante sottoreti ci sono? Qual è la quinta sottorete, e qual è il suo broadcast?

<a id="v-l16-07"></a>
### V-L16-07 · vero o falso, con motivazione

«Dividendo un `/24` in quattro `/26`, la prima sottorete (`.0/26`) non si può usare.»

<a id="v-l16-08"></a>
### V-L16-08 · ripasso L15 · calcolo

Rete, broadcast, primo e ultimo host di `192.168.10.140/27`.

<a id="v-l16-09"></a>
### V-L16-09 · ripasso L13 · scenario

Il PC `192.168.10.20/26` (ufficio, nel piano dell'officina) vuole raggiungere la stazione di diagnosi spostata a `192.168.10.70/26`. È locale o remota? Che cosa serve?

<a id="v-l16-10"></a>
### V-L16-10 · ripasso L12 · scelta singola

Perché dividere una rete grande in più reti riduce il «rumore» dei broadcast?

- **A.** Perché le reti più piccole hanno broadcast più corti.
- **B.** Perché ogni broadcast raggiunge solo i dispositivi della sua rete: il router non lo inoltra.
- **C.** Perché gli switch filtrano i broadcast delle reti piccole.
- **D.** Perché nelle reti piccole non si usano broadcast.

---

<a id="l16_s"></a>
## 16.10 Soluzioni ragionate

<a id="s-v-l16-01"></a>
### Soluzione V-L16-01

Da `/24` a `/29`: 5 bit in prestito → 2⁵ = **32 sottoreti**; restano 3 bit di host → 2³ − 2 = **6 host**.

<a id="s-v-l16-02"></a>
### Soluzione V-L16-02

**Risposta corretta: C.**

- **A.** `/26` dà 4 reti.
- **B.** `/27` dà 8 reti: non bastano.
- **C.** Corretta: 2⁴ = 16 ≥ 12, con 14 host ciascuna.
- **D.** `/29` dà 32 reti, ma solo 6 host: va bene come numero di reti, ma non è quella con più host.

<a id="s-v-l16-03"></a>
### Soluzione V-L16-03

Blocco 64.

| Sottorete | Broadcast |
| --- | --- |
| `10.8.3.0/26` | 10.8.3.63 |
| `10.8.3.64/26` | 10.8.3.127 |
| `10.8.3.128/26` | 10.8.3.191 |
| `10.8.3.192/26` | 10.8.3.255 |

<a id="s-v-l16-04"></a>
### Soluzione V-L16-04

Il blocco è 32: la seconda sottorete va da .32 a .63. **Broadcast .63**, **ultimo host .62**. Il .64 è l'indirizzo di rete della **terza** sottorete. L'errore tipico: contare 32 indirizzi a partire da .33 invece che da .32.

<a id="s-v-l16-05"></a>
### Soluzione V-L16-05

**No.** La rete più grande vuole 100 host → `/25` (126 host); ma con `/25` le reti uguali sono solo **2**. Con `/26` le reti sono 4, ma da 62 host: la rete da 100 non ci sta. Con reti di grandezza diversa (un `/25` e due `/26`) invece ci sta: è il VLSM di L17.

<a id="s-v-l16-06"></a>
### Soluzione V-L16-06

Da `/16` a `/22`: 6 bit → **64 sottoreti**. Maschera 255.255.**252**.0: blocco 4 nel terzo ottetto. La quinta comincia a 4 × 4 = 16: **`172.16.16.0/22`**, broadcast **`172.16.19.255`**.

<a id="s-v-l16-07"></a>
### Soluzione V-L16-07

**Falso.** La regola della «sottorete zero» è storica: oggi la prima e l'ultima sottorete si usano normalmente, e i quattro `/26` sono tutti utilizzabili.

<a id="s-v-l16-08"></a>
### Soluzione V-L16-08

Blocco 32; il più grande multiplo che non supera 140 è 128. Rete **`192.168.10.128`**, broadcast **`192.168.10.159`**, host da **.129** a **.158**. Rileggi [15.6 in L15](L15_subnetting_1.md#l15_6).

<a id="s-v-l16-09"></a>
### Soluzione V-L16-09

`192.168.10.20/26` è nella rete `.0/26` (0–63); `.70` è nella rete `.64/26` (64–127). **Remota**: serve un **gateway**, cioè un router che colleghi le due reti, e ciascuna rete avrà il proprio indirizzo di gateway (per esempio `.1` e `.65`). Lo realizzerai nella Parte V. Rileggi [13.5 in L13](L13_ipv4.md#l13_5).

<a id="s-v-l16-10"></a>
### Soluzione V-L16-10

**Risposta corretta: B.**

- **A.** La lunghezza di un broadcast non c'entra.
- **B.** Corretta: il router non inoltra i broadcast da una rete all'altra. Vale quando ogni rete ha il suo switch o la sua VLAN (L27): cambiare solo indirizzi e maschera non basta, perché due sottoreti sullo stesso switch senza VLAN ricevono ancora gli stessi broadcast.
- **C.** Gli switch inondano i broadcast, qualunque sia la grandezza della rete.
- **D.** Anche le reti piccole usano i broadcast, proprio come quelle grandi.

Rileggi [12.6 in L12](L12_switch.md#l12_6).

---

<a id="l16_k"></a>
## 16.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L16-01 | Formula delle sottoreti con n bit in prestito? | 2ⁿ |
| K-L16-02 | Formula degli host con h bit di host? | 2ʰ − 2 |
| K-L16-03 | Un `/24` diviso in `/26`: quante reti, quanti host? | 4 reti da 62 host |
| K-L16-04 | Come si sceglie il prefisso da R reti? | Il più piccolo n con 2ⁿ ≥ R |
| K-L16-05 | Come si sceglie il prefisso da H host? | Il più piccolo h con 2ʰ − 2 ≥ H; prefisso 32 − h |
| K-L16-06 | Come controlli di non aver sbagliato l'elenco? | Ogni riga comincia dal broadcast precedente più uno, e l'ultimo broadcast coincide con quello del blocco di partenza |
| K-L16-07 | Sottorete zero: si usa? | Sì: sottoreti = 2ⁿ |
| K-L16-08 | Prefisso tipico fra due router? | `/30` (2 host), o `/31` |

---

<a id="l16_f"></a>
## Fonti della lezione

- J. Mogul, J. Postel, *Internet Standard Subnetting Procedure*, RFC 950, 1985 (anche la regola storica della sottorete zero).
- Cisco, *Configure Subnet Zero and All-Ones Subnet*, documento 13711, 2023: uso della prima e dell'ultima sottorete. <https://www.cisco.com/c/en/us/support/docs/ip/dynamic-address-allocation-resolution/13711-40.html>.
- V. Fuller, T. Li, *CIDR*, RFC 4632, 2006.
- A. Retana e altri, *Using 31-Bit Prefixes on IPv4 Point-to-Point Links*, RFC 3021, 2000.
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 1.3.

La scuola del caso è inventata.

---

[← Lezione 15 · Subnetting 1: trovare rete, broadcast e host](L15_subnetting_1.md) · [Indice](../README.md#indice) · [Lezione 17 · Subnetting 3: VLSM e piano di indirizzi →](L17_subnetting_3.md)
