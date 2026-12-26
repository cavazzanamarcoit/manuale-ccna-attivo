<a id="l56"></a>
# Lezione 56 · ACL estese

*Parte VIII · Difendere la rete*

| | |
| --- | --- |
| **Durata** | Circa due ore, laboratorio compreso. La pausa naturale è dopo il paragrafo 56.5. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio 56.9. |
| **Prima di questa lezione** | [L22 TCP e UDP](L22_tcp_udp.md) (porte, bandierine SYN e ACK) e [L55 ACL standard](L55_acl_standard.md#l55) (wildcard, ordine delle righe, `deny` implicito). |
| **Esame CCNA v2.0** | 4.6: configurare e verificare le liste di controllo degli accessi (ACL) IPv4, anche estese, numerate e nominate. |

**Alla fine di questa lezione saprai:**

1. leggere e scrivere una riga di **ACL estesa**: protocollo, origine, destinazione e porte;
2. usare gli operatori sulle porte `eq`, `neq`, `gt`, `lt`, `range` e la parola chiave `established`;
3. configurare ACL estese **numerate** (100–199, 2000–2699) e **nominate**, e modificarle con i **numeri di sequenza**;
4. scegliere **dove** applicare un'ACL estesa (vicino all'origine) e in che **verso**;
5. diagnosticare un'ACL che **blocca troppo**: DNS, DHCP o ICMP dimenticati, traffico di ritorno;
6. riconoscere le differenze principali di un'ACL **IPv6**.

---

<a id="l56_1"></a>
## 56.1 Il problema di oggi: il gestionale sì, il resto no

In L55 hai tenuto il magazzino fuori dalla rete dell'amministrazione con una ACL standard. Funziona, ma Marta si è dimenticata di avvisare Giorgio, e il lunedì mattina lui si presenta in ufficio con il tablet in mano.

> «Da venerdì il tablet non apre più il gestionale. Devo fare gli scarichi di magazzino a mano?»

Il gestionale sta sul server `192.168.10.170`, nella VLAN 10 dell'ufficio. I PC dell'ufficio usano il suo programma client; i tablet del magazzino usano invece la sua **interfaccia web**, in HTTPS (porta 443). Marta è chiara: il magazzino deve poter usare il gestionale **dal browser**, ma nient'altro dell'ufficio. Niente cartelle condivise, niente stampante dell'amministrazione, nessun PC.

Il tecnico ti guarda: «Con quello che hai scritto in L55 non ci arrivi. Ti serve un'ACL che guardi anche *dove* va il pacchetto e *a quale servizio*».

<a id="l56_p"></a>
### Prova a indovinare

<a id="p-l56-01"></a>
**Prova a indovinare · P-L56-01** · *previsione*

Con un'ACL **standard** puoi lasciar passare i tablet del magazzino verso il gestionale **solo** per la porta 443, bloccando tutto il resto verso l'ufficio?

- **A.** Sì: basta una riga `permit` con `host 192.168.10.170`.
- **B.** No: un'ACL standard guarda solo l'indirizzo di **origine**.
- **C.** Sì, se scegli bene la wildcard.
- **D.** No: le ACL non possono filtrare il traffico fra due VLAN interne.

<a id="p-l56-02"></a>
**Prova a indovinare · P-L56-02** · *previsione*

L'ACL nuova controllerà origine, destinazione e porta. Dove conviene applicarla sul router?

- **A.** Vicino alla destinazione: in uscita sulla sottointerfaccia dell'ufficio.
- **B.** Sull'interfaccia verso Internet.
- **C.** È indifferente: il risultato è lo stesso.
- **D.** Vicino all'origine: in ingresso sulla sottointerfaccia del magazzino.

Le risposte arriveranno nei paragrafi 56.2 e 56.5.

<a id="l56_r"></a>
### Cosa ti serve già sapere

<a id="r-l56-01"></a>
**Controllo lampo · R-L56-01**

Qual è la wildcard della rete del magazzino, `192.168.10.192/28`? E quella dell'ufficio, `192.168.10.160/27`?

<details>
<summary>Riscontro</summary>

`/28` ha maschera `255.255.255.240`, quindi wildcard **`0.0.0.15`**; `/27` ha maschera `255.255.255.224`, wildcard **`0.0.0.31`**. La wildcard è 255 meno ogni ottetto della maschera. Rileggi [55.3 in L55](L55_acl_standard.md#l55_3).

</details>

<a id="r-l56-02"></a>
**Controllo lampo · R-L56-02**

Su quale trasporto e porta viaggiano HTTPS, DNS e il DHCP verso il server?

<details>
<summary>Riscontro</summary>

HTTPS: **TCP 443**. DNS: **UDP 53** (e TCP 53 per le risposte grandi). DHCP verso il server: **UDP 67** (il client riceve sulla 68). Rileggi [22.5 in L22](L22_tcp_udp.md#l22_5).

</details>

<a id="r-l56-03"></a>
**Controllo lampo · R-L56-03**

Un router confronta un pacchetto con le righe di un'ACL. Che cosa succede alla prima riga che corrisponde? E se non corrisponde nessuna riga?

<details>
<summary>Riscontro</summary>

Alla prima corrispondenza il router applica `permit` o `deny` e **smette di leggere**. Se nessuna riga corrisponde, il pacchetto è scartato dal **`deny` implicito** in fondo a ogni ACL. Rileggi [55.2 in L55](L55_acl_standard.md#l55_2).

</details>

---

<a id="l56_2"></a>
## 56.2 Anatomia di una riga estesa

Un'ACL standard fa una sola domanda: «da dove vieni?». Un'**ACL estesa** (*extended ACL*) ne fa molte di più, tutte nella stessa riga:

1. **che protocollo** porta il pacchetto (IP in generale, TCP, UDP, ICMP, OSPF…);
2. **da dove viene** (indirizzo di origine e wildcard);
3. **dove va** (indirizzo di destinazione e wildcard);
4. per TCP e UDP, **quali porte** (di origine, di destinazione, o entrambe);
5. qualche opzione in più: tipi di messaggio ICMP, `established`, `log`.

Ecco la riga che risolve il problema di Giorgio:

```
permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443
```

Si legge da sinistra a destra: «**permetti** i segmenti **TCP** che vengono dalla rete **del magazzino** e vanno **al server del gestionale**, sulla **porta di destinazione 443**».

Ecco la risposta a **P-L56-01**: è la **B**. Un'ACL standard vede soltanto l'indirizzo di origine: può dire «il magazzino sì» o «il magazzino no», mai «il magazzino sì, ma solo verso il gestionale e solo in HTTPS». Scrivere `host 192.168.10.170` in una standard (**A**) descriverebbe il server come **origine**, non come destinazione. Nessuna wildcard (**C**) aggiunge alla riga un campo che non c'è. E le ACL filtrano benissimo il traffico fra VLAN (**D**): passa dal router, che lo controlla come ogni altro.

<a id="f-l56-01"></a>
**Figura 56.1**

![Una riga di ACL estesa divisa in cinque parti: l'azione permit, il protocollo tcp, l'origine 192.168.10.192 con wildcard 0.0.0.15, la destinazione host 192.168.10.170 e la condizione sulla porta eq 443. Sotto, i campi dell'intestazione IP e TCP che ogni parte controlla.](../figure/L56/F-L56-01.svg)

Una riga di ACL estesa letta da sinistra a destra: azione, protocollo, origine, destinazione, porta. Ogni campo restringe il traffico che la riga descrive.

<a id="t-l56-01"></a>
**Tabella 56.1 · T-L56-01** · i campi di una riga estesa

| Campo | Esempi | Note |
| --- | --- | --- |
| Azione | `permit`, `deny` | come nelle standard |
| Protocollo | `ip`, `tcp`, `udp`, `icmp`, `ospf`, `esp`, oppure un numero (0–255) | `ip` vuol dire «qualunque pacchetto IPv4», qualunque cosa porti dentro |
| Origine | `192.168.10.192 0.0.0.15`, `host 192.168.10.175`, `any` | **sempre obbligatoria**: niente wildcard predefinita, come invece nelle standard |
| Porta di origine | `eq 53`, `gt 1023` | facoltativa, solo per `tcp` e `udp`, **subito dopo l'origine** |
| Destinazione | `host 192.168.10.170`, `192.168.10.160 0.0.0.31`, `any` | **sempre obbligatoria** |
| Porta di destinazione | `eq 443`, `range 20 21` | facoltativa, solo per `tcp` e `udp`, **subito dopo la destinazione** |
| Opzioni | `established`, tipo ICMP (`echo`, `echo-reply`…), `log` | in fondo alla riga |

Due abbreviazioni che conosci già da L55: `host 192.168.10.170` vale `192.168.10.170 0.0.0.0` (un solo indirizzo), `any` vale `0.0.0.0 255.255.255.255` (tutti).

> **Errore tipico · `ip` dopo una riga `tcp`.** `permit ip …` permette **tutto**: TCP, UDP, ICMP e il resto. Se scrivi prima `deny tcp A B eq 23` e poi `permit ip A B`, stai dicendo «niente Telnet, tutto il resto sì». Se scrivi le stesse righe al contrario, la riga `permit ip` cattura anche il Telnet e la riga `deny` non viene mai letta.

<a id="q-l56-01"></a>
**Ferma e prova · Q-L56-01** · *scelta singola*

Quale riga descrive «i PC dell'ufficio che fanno ping a qualunque destinazione»?

- **A.** `permit icmp 192.168.10.160 0.0.0.31 any echo`
- **B.** `permit icmp any 192.168.10.160 0.0.0.31 echo`
- **C.** `permit ip 192.168.10.160 0.0.0.31 any echo`
- **D.** `permit icmp 192.168.10.160 0.0.0.31 any echo-reply`

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: protocollo ICMP, origine la rete dell'ufficio, destinazione qualunque, tipo `echo` (la richiesta di ping, L21).
- **B.** Origine e destinazione sono invertite: questa riga descrive i ping **verso** l'ufficio.
- **C.** Con `ip` non si può indicare un tipo ICMP: il router rifiuta la riga.
- **D.** `echo-reply` è la **risposta** al ping: descrive i PC dell'ufficio che rispondono, non quelli che chiedono.

</details>

---

<a id="l56_3"></a>
## 56.3 Le porte: `eq`, `gt`, `lt`, `range`

Con `tcp` e `udp` puoi aggiungere una condizione sulla porta. Gli operatori sono cinque.

<a id="t-l56-02"></a>
**Tabella 56.2 · T-L56-02** · gli operatori sulle porte

| Operatore | Significato | Esempio | Porte che corrispondono |
| --- | --- | --- | --- |
| `eq` | uguale (*equal*) | `eq 443` | 443 |
| `neq` | diversa (*not equal*) | `neq 23` | tutte tranne 23 |
| `gt` | maggiore (*greater than*) | `gt 1023` | 1024–65535 |
| `lt` | minore (*less than*) | `lt 1024` | 0–1023 |
| `range` | intervallo, estremi compresi | `range 20 21` | 20 e 21 |

Attenzione: `gt` e `lt` **escludono** il numero scritto. `gt 1023` comincia da 1024.

Molte porte note si possono scrivere anche con un **nome**, e IOS stesso le mostra così: `www` (80), `domain` (53), `telnet` (23), `smtp` (25), `ftp` (21), `bootps` (67), `bootpc` (68), `tftp` (69), `ntp` (123). Altre porte, come 22 e 443, compaiono di solito come numero. Puoi scrivere sempre il numero: è più chiaro e non dipende dalla versione.

**Dove va la porta?** Nel punto della riga a cui si riferisce. Questa è la cosa più importante del paragrafo.

```
permit tcp any eq 443 host 192.168.10.175
permit tcp host 192.168.10.175 any eq 443
```

La prima riga descrive segmenti con **porta di origine** 443 diretti al PC di Marta: sono le **risposte** di un server web. La seconda descrive segmenti dal PC di Marta con **porta di destinazione** 443: sono le **richieste** verso un server web. Stesso numero, significato opposto. Ricordi ES-L22-01? Il browser usa come origine una porta temporanea alta, il server risponde con origine 443.

> **Errore tipico · La porta attaccata all'indirizzo sbagliato.** `permit tcp 192.168.10.192 0.0.0.15 eq 443 host 192.168.10.170` sembra quasi uguale alla riga di Giorgio, ma chiede che la porta **di origine** del tablet sia 443. Il browser del tablet usa una porta temporanea (per esempio 51734): la riga non corrisponde mai e il tablet resta fuori. IOS accetta la riga senza protestare, perché è sintatticamente corretta.

<a id="q-l56-02"></a>
**Ferma e prova · Q-L56-02** · *scelta multipla (più risposte giuste)*

Il PC `192.168.10.176` (porta temporanea 50112) apre una connessione TCP verso `203.0.113.200`, porta 443. Quali righe corrispondono al **primo segmento** (il SYN)? Seleziona tutte le risposte corrette.

- **A.** `permit tcp 192.168.10.160 0.0.0.31 any eq 443`
- **B.** `permit tcp any eq 443 192.168.10.160 0.0.0.31`
- **C.** `permit tcp host 192.168.10.176 host 203.0.113.200 gt 1023`
- **D.** `permit tcp 192.168.10.160 0.0.0.31 gt 1023 any range 440 450`
- **E.** `permit udp 192.168.10.160 0.0.0.31 any eq 443`

<details>
<summary>Riscontro</summary>

**Risposte corrette: A, D.**

- **A.** Corretta: origine nella rete dell'ufficio, destinazione qualunque, porta di destinazione 443.
- **B.** Descrive il traffico **di ritorno**: porta di origine 443, destinazione l'ufficio.
- **C.** Chiede porta di **destinazione** maggiore di 1023: 443 non lo è.
- **D.** Corretta: porta di origine 50112 (> 1023) e porta di destinazione 443, dentro l'intervallo 440–450.
- **E.** Il segmento è TCP; una riga `udp` non lo descrive (descriverebbe HTTP/3 su QUIC, L22).

</details>

---

<a id="l56_4"></a>
## 56.4 Numerate e nominate

Come le standard, anche le estese esistono in due forme.

**Numerate.** Il numero dice il tipo: **100–199** e, per la serie aggiunta più tardi, **2000–2699**. Ogni riga è un comando di configurazione globale:

```
R1-OFFICINA(config)# access-list 110 remark Magazzino: solo il gestionale via web
R1-OFFICINA(config)# access-list 110 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443
R1-OFFICINA(config)# access-list 110 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31
R1-OFFICINA(config)# access-list 110 permit ip any any
```

**Nominate.** Si entra in una modalità dedicata, con un nome che spiega lo scopo, e le righe si scrivono senza ripetere il nome. È la forma che userai all'officina:

```
R1-OFFICINA(config)# ip access-list extended MAGAZZINO-IN
R1-OFFICINA(config-ext-nacl)# remark Magazzino: solo il gestionale via web
R1-OFFICINA(config-ext-nacl)# permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443
R1-OFFICINA(config-ext-nacl)# deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31
R1-OFFICINA(config-ext-nacl)# permit ip any any
R1-OFFICINA(config-ext-nacl)# exit
```

<a id="es-l56-01"></a>
**Esempio svolto · ES-L56-01** · l'ACL del magazzino, riga per riga

Il requisito di Marta, tradotto:

| Requisito | Riga | Perché qui |
| --- | --- | --- |
| I tablet aprono il gestionale via web | `10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443` | è l'eccezione: deve stare **prima** del divieto |
| Nient'altro verso l'ufficio | `20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31` | `ip`: qualunque protocollo verso la rete `/27` dell'ufficio |
| Tutto il resto come prima (Internet; il DNS di R1, `192.168.10.205`; il DHCP) | `30 permit ip any any` | senza questa riga il `deny` implicito bloccherebbe anche Internet |

Prova la tabella con tre pacchetti di un tablet, `192.168.10.196`:

1. verso `192.168.10.170`, TCP 443: corrisponde alla riga 10, **permesso**;
2. verso `192.168.10.170`, TCP 445 (cartelle condivise): non corrisponde alla 10 (porta diversa), corrisponde alla 20, **scartato**;
3. verso `203.0.113.200`, TCP 443 (il sito dell'officina): non è l'ufficio, quindi né la 10 né la 20; corrisponde alla 30, **permesso**.

**Il ragionamento in breve:** prima le eccezioni precise, poi il divieto generale, infine (se serve) il permesso per tutto il resto. Ogni requisito diventa una riga, e l'ordine conta.

**I numeri di sequenza.** Nelle ACL nominate ogni riga riceve un numero: 10, 20, 30… Servono a modificare l'ACL senza riscriverla.

```
R1-OFFICINA(config)# ip access-list extended MAGAZZINO-IN
R1-OFFICINA(config-ext-nacl)# 15 permit icmp 192.168.10.192 0.0.0.15 host 192.168.10.170 echo
R1-OFFICINA(config-ext-nacl)# no 30
R1-OFFICINA(config-ext-nacl)# 30 permit ip any any
```

La riga 15 finisce **fra** la 10 e la 20; `no 30` cancella solo la riga 30. (È solo un esempio: prima di applicare l'ACL togli la riga 15 con `no 15`, perché Marta non ha chiesto il ping.) Se gli spazi finiscono (per esempio, una riga 11 fra la 10 e la 12), `ip access-list resequence MAGAZZINO-IN 10 10` rinumera tutto da 10 a passi di 10. Anche le ACL numerate hanno i numeri di sequenza: puoi modificarle allo stesso modo con `ip access-list extended 110`. Con la sola forma `access-list 110 …`, invece, ogni riga nuova finisce **in fondo**, e `no access-list 110` cancella l'ACL **intera**.

> **Sotto il cofano · Perché le nominate.** Un nome come `MAGAZZINO-IN` dice a chi legge la configurazione, fra due anni, a che cosa serve l'ACL e in che verso è applicata. Un numero no. Le due forme sono equivalenti per il router; le nominate sono più comode per le persone, e la `remark` aggiunge una riga di commento che il router ignora.

<a id="q-l56-03"></a>
**Ferma e prova · Q-L56-03** · *scelta singola*

Nell'ACL `MAGAZZINO-IN` (righe 10, 20, 30) vuoi che i tablet possano anche stampare sulla stampante dell'ufficio `192.168.10.171`, porta TCP 9100. Che cosa scrivi?

- **A.** `40 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 9100`
- **B.** `access-list MAGAZZINO-IN permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 9100`
- **C.** `15 permit tcp host 192.168.10.171 eq 9100 192.168.10.192 0.0.0.15`
- **D.** `15 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 9100`

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** In fondo, dopo la riga 20, non verrebbe mai letta: la riga 20 ha già scartato quei pacchetti.
- **B.** `access-list` vuole un numero; per un'ACL nominata si entra con `ip access-list extended MAGAZZINO-IN`.
- **C.** La stampante è l'origine e la porta 9100 è di origine: descrive le risposte della stampante, non le stampe dei tablet.
- **D.** Corretta: un'eccezione che sta prima del divieto della riga 20.

</details>

---

<a id="l56_5"></a>
## 56.5 Dove e in che verso

**In che verso.** Un'ACL si applica a un'interfaccia con `ip access-group`, indicando il **verso** visto dal router: `in` per i pacchetti che **entrano** nel router da quell'interfaccia, `out` per quelli che **escono**.

```
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.20
R1-OFFICINA(config-subif)# ip access-group MAGAZZINO-IN in
```

Per ogni interfaccia c'è posto per **una** ACL IPv4 in ingresso e **una** in uscita (più una IPv6 per verso). Se applichi una seconda ACL nello stesso verso, sostituisce la prima.

**Dove.** La regola classica:

- ACL **estesa** → vicino all'**origine** del traffico da filtrare;
- ACL **standard** → vicino alla **destinazione** (L55).

Il motivo è lo stesso, visto da due lati. Un'ACL estesa descrive il traffico con precisione (origine, destinazione, porta): applicata vicino all'origine scarta i pacchetti indesiderati **subito**, prima che attraversino la rete, e non tocca nient'altro. Una standard, invece, vede solo l'origine: messa vicino all'origine bloccherebbe quel mittente verso **tutte** le destinazioni.

Ecco la risposta a **P-L56-02**: è la **D**. All'officina il magazzino entra nel router dalla sottointerfaccia `G0/0/1.20`: lì, **in ingresso**, l'ACL scarta i pacchetti vietati appena arrivano. Applicata in uscita sulla sottointerfaccia dell'ufficio (**A**) funzionerebbe lo stesso per questo traffico, ma il router farebbe tutto il lavoro di instradamento prima di buttare il pacchetto. Non è indifferente (**C**): cambia quanto traffico attraversa la rete e, come vedrai fra poco, quale traffico viene controllato. E il traffico fra magazzino e ufficio non passa mai dall'interfaccia verso Internet (**B**).

<a id="f-l56-02"></a>
**Figura 56.2**

![Il router R1-OFFICINA ha un'ACL in ingresso sulla sottointerfaccia del magazzino. Una richiesta HTTPS dal tablet al server del gestionale passa per la riga 10; una richiesta alle cartelle condivise dello stesso server viene scartata dalla riga 20; una richiesta verso Internet passa per la riga 30.](../figure/L56/F-L56-02.svg)

Un'ACL estesa in ingresso sulla sottointerfaccia del magazzino: le richieste web al gestionale passano, il resto verso l'ufficio si ferma appena entra nel router, Internet resta aperto.

Tre dettagli di funzionamento, che all'esame e nella realtà fanno la differenza:

- un'ACL **in ingresso** controlla anche i pacchetti diretti **al router stesso** (DHCP, DNS se il router fa da server DNS, SSH verso il router, i messaggi di HSRP e OSPF);
- un'ACL **in uscita** non controlla i pacchetti **generati dal router** (un ping lanciato dal router passa comunque);
- se applichi a un'interfaccia un'ACL che **non esiste** (un nome sbagliato), IOS non filtra niente: il traffico passa tutto, senza avvisi.

**Prima di applicarla all'officina, due conti in sospeso con L55.**

*Primo: la vecchia ACL.* `PROTEGGI-UFFICIO` è ancora applicata, in uscita sulla `.10`, e il suo `deny` sul magazzino vale anche per l'HTTPS dei tablet. Con le due ACL insieme un pacchetto deve superarle **tutte e due**: il tablet resterebbe fuori. Quella standard va tolta.

*Secondo: l'etichettatrice.* Il gestionale `.170` apre una connessione verso `.201`, e le **risposte** dell'etichettatrice entrano nel router dalla `.20`. Non vanno alla porta 443, quindi la riga 20 le scarterebbe. Serve un'eccezione, prima delle altre:

```
R1-OFFICINA(config)# ip access-list extended MAGAZZINO-IN
R1-OFFICINA(config-ext-nacl)# 5 permit tcp host 192.168.10.201 host 192.168.10.170
R1-OFFICINA(config-ext-nacl)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.20
R1-OFFICINA(config-subif)# ip access-group MAGAZZINO-IN in
R1-OFFICINA(config-subif)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.10
R1-OFFICINA(config-subif)# no ip access-group PROTEGGI-UFFICIO out
R1-OFFICINA(config-subif)# exit
R1-OFFICINA(config)# no ip access-list standard PROTEGGI-UFFICIO
```

Rispetto a L55 è anche più stretta: l'etichettatrice ora raggiunge il solo gestionale, non tutto l'ufficio. E l'ordine dei comandi è voluto: prima si accende la nuova protezione, poi si toglie la vecchia, così l'ufficio non resta scoperto nemmeno per un minuto.

**Adesso `R2-OFFICINA`.** In L55 la vecchia ACL era finita su tutti e due i router: se la togli solo da R1, il giorno in cui R2 prende il suo posto i tablet perdono di nuovo il gestionale. Su R2 ripeti tutto, nello stesso ordine:

```
R2-OFFICINA(config)# ip access-list extended MAGAZZINO-IN
R2-OFFICINA(config-ext-nacl)# 5 permit tcp host 192.168.10.201 host 192.168.10.170
R2-OFFICINA(config-ext-nacl)# 10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443
R2-OFFICINA(config-ext-nacl)# 20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31
R2-OFFICINA(config-ext-nacl)# 30 permit ip any any
R2-OFFICINA(config-ext-nacl)# exit
R2-OFFICINA(config)# interface GigabitEthernet0/0/1.20
R2-OFFICINA(config-subif)# ip access-group MAGAZZINO-IN in
R2-OFFICINA(config-subif)# exit
R2-OFFICINA(config)# interface GigabitEthernet0/0/1.10
R2-OFFICINA(config-subif)# no ip access-group PROTEGGI-UFFICIO out
R2-OFFICINA(config-subif)# exit
R2-OFFICINA(config)# no ip access-list standard PROTEGGI-UFFICIO
```

`GESTIONE-VTY` invece resta dov'è, su tutti gli apparati. Resta anche un effetto che conosci da L55: se il PC di Marta fa ping a un tablet, la richiesta arriva, ma la risposta entra dalla `.20`, va verso l'ufficio e la riga 20 la scarta. Per l'officina va bene così.

> **Nel mondo reale · Che cosa passa dalla riga 30.** Dalla `.20` entrano anche pacchetti che non c'entrano con i tablet e l'ufficio: gli Hello che l'altro router manda per HSRP ([42.4 in L42](L42_hsrp_vrrp.md#l42_4)), le richieste DHCP, le domande DNS a R1. Li lascia passare `permit ip any any`. Un'ACL che finisse con il solo `deny` implicito li scarterebbe, e ciascun router, non sentendo più l'altro, si crederebbe l'unico: due gateway attivi nello stesso momento. OSPF qui non corre rischi, perché parla solo sul collegamento con la carrozzeria (L39).

<a id="q-l56-04"></a>
**Ferma e prova · Q-L56-04** · *scelta singola*

Un collega applica `MAGAZZINO-IN` con `ip access-group MAGAZZINO-IN out` sulla sottointerfaccia `G0/0/1.20`. Che cosa succede?

- **A.** Funziona come prima: il verso non conta per le ACL estese.
- **B.** Il magazzino resta isolato da tutto, Internet compreso.
- **C.** Controlla i pacchetti che escono verso il magazzino: quasi nessuno ha origine nel magazzino, quindi le righe 10 e 20 non corrispondono quasi mai e passa tutto.
- **D.** IOS rifiuta il comando, perché le estese si applicano solo in ingresso.

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Il verso conta sempre: decide quali pacchetti l'ACL vede.
- **B.** La riga 30 permette tutto ciò che non corrisponde alle prime due.
- **C.** Corretta: in uscita verso il magazzino passano soprattutto pacchetti **diretti** al magazzino, con origine altrove. Le righe 10 e 20 chiedono origine nel magazzino: non corrispondono, e la riga 30 permette tutto. L'ACL non filtra più niente di utile.
- **D.** Standard ed estese si applicano in tutti e due i versi.

</details>

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, rispondi: in che ordine stanno i campi di una riga estesa? Dove si applica un'ACL estesa, e perché?

---

<a id="l56_6"></a>
## 56.6 Verificare: contatori e interfacce

Tre comandi bastano quasi sempre.

**Che cosa c'è nell'ACL, e quante volte ogni riga ha lavorato:**

```
R1-OFFICINA# show access-lists MAGAZZINO-IN
Extended IP access list MAGAZZINO-IN
    5 permit tcp host 192.168.10.201 host 192.168.10.170 (388 matches)
    10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443 (1873 matches)
    20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31 (41 matches)
    30 permit ip any any (25210 matches)
```

Il numero fra parentesi è il **contatore** delle corrispondenze. Le `remark` cercale in `show running-config`: qui vedi solo le righe che filtrano. Il `deny` implicito non compare affatto, né ha un contatore: se ti serve contare i pacchetti che arrivano in fondo, aggiungi come ultima riga un `deny ip any any` esplicito. Per azzerare i contatori prima di una prova: `clear access-list counters MAGAZZINO-IN`.

**Dove è applicata, e in che verso:**

```
R1-OFFICINA# show ip interface GigabitEthernet0/0/1.20
GigabitEthernet0/0/1.20 is up, line protocol is up
  Internet address is 192.168.10.205/28
  …
  Outgoing Common access list is not set
  Outgoing access list is not set
  Inbound Common access list is not set
  Inbound  access list is MAGAZZINO-IN
  …
```

L'indirizzo `.205` è quello reale di R1 nella VLAN 20 (il `.193` è l'indirizzo virtuale di HSRP, L42). Le righe «Common» riguardano una funzione che non usiamo: interessano le due righe «Outgoing access list» e «Inbound access list».

**Chi viene scartato:** aggiungi `log` in fondo a una riga e il router scrive un messaggio syslog ([46.2 in L46](L46_syslog_ntp.md#l46_2)) quando la riga corrisponde.

```
R1-OFFICINA(config-ext-nacl)# no 20
R1-OFFICINA(config-ext-nacl)# 20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31 log
```

```
%SEC-6-IPACCESSLOGP: list MAGAZZINO-IN denied tcp 192.168.10.196(51734) -> 192.168.10.170(445), 1 packet
```

(Sui router IOS XE il messaggio può cominciare con `%FMANFP-6-IPACCESSLOGP` e, dalla versione 17.9.1a, riporta anche il MAC di origine prima dell'indirizzo IP; lista, azione, indirizzi e porte si leggono allo stesso modo.) Fra `no 20` e la riga nuova il divieto per un attimo non c'è: fallo in un momento tranquillo.

Il router non scrive un messaggio per ogni pacchetto: raccoglie e riassume a intervalli, per non sommergersi. Usa `log` per una diagnosi, poi toglilo.

<a id="cg-l56-01"></a>
**Caso guidato · CG-L56-01** · leggere i contatori

Giorgio prova tre cose dal tablet; prima hai azzerato i contatori. Dopo le prove leggi:

```
R1-OFFICINA# show access-lists MAGAZZINO-IN
Extended IP access list MAGAZZINO-IN
    5 permit tcp host 192.168.10.201 host 192.168.10.170
    10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443 (36 matches)
    20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31 (4 matches)
    30 permit ip any any (212 matches)
```

1. Il gestionale nel browser funziona? Lo dice la riga **____**, che ha **____** corrispondenze.
2. Giorgio ha provato anche un ping al server `.170`: ha ricevuto risposta? Quale riga l'ha fermato? **____**
3. Un ping a `203.0.113.200` passa da quale riga? **____**

<details>
<summary>Riscontro</summary>

1. La riga **10**, con **36** corrispondenze: i segmenti HTTPS verso il gestionale passano.
2. **No**: un ping è ICMP, non TCP 443. Non corrisponde alla 10, corrisponde alla **20** (`ip` verso l'ufficio). Quattro richieste di ping, quattro corrispondenze: è il ping predefinito di Windows e di Packet Tracer, che manda quattro richieste.
3. Dalla **30**: la destinazione non è nella rete dell'ufficio.

</details>

---

<a id="l56_7"></a>
## 56.7 Il caso: l'ACL che blocca troppo

Lasciamo per un momento l'officina. Lo **Studio legale Valenti** (un caso inventato) ha una LAN `10.1.1.0/24` e un router `R-STUDIO`: `G0/0/1` verso la LAN (`10.1.1.1`, anche server DHCP dei PC), `G0/0/0` verso il provider, con il PAT. Il DNS è quello del provider, `198.51.100.53`.

Il titolare vuole che dallo studio si possa **solo navigare**. Un amico «esperto» scrive questa ACL e la applica in ingresso su `G0/0/1`, vicino all'origine come da manuale:

```
ip access-list extended NAVIGAZIONE
 permit tcp 10.1.1.0 0.0.0.255 any eq www
 permit tcp 10.1.1.0 0.0.0.255 any eq 443
```

Il giorno dopo arrivano tre lamentele.

1. «Se scrivo l'indirizzo del sito non si apre niente, ma se il tecnico scrive i numeri, sì.»
2. «Il ping non funziona più, nemmeno verso il router.»
3. Tre giorni dopo: «Il PC nuovo non prende la rete, e stamattina anche un vecchio PC ha un indirizzo `169.254`.»

<a id="es-l56-02"></a>
**Esempio svolto · ES-L56-02** · tre sintomi, una causa

La causa è una sola: il **`deny` implicito**. Tutto ciò che non è TCP 80 o TCP 443 dalla LAN viene scartato appena entra nel router.

| Sintomo | Che cosa manca | Perché |
| --- | --- | --- |
| I nomi non si risolvono, gli indirizzi sì | **DNS**, UDP 53 verso `198.51.100.53` | prima di aprire `www.esempio.example` il PC chiede al DNS: la domanda è UDP, nessuna riga la permette |
| Il ping non va, nemmeno verso il router | **ICMP** | il ping è ICMP `echo`; e l'ACL in ingresso controlla anche il traffico diretto al router |
| PC nuovi e rinnovi senza indirizzo | **DHCP**, UDP 67 verso il router | il Discover parte da `0.0.0.0` verso `255.255.255.255`; il rinnovo va in unicast a `10.1.1.1`. Tutti e due entrano da `G0/0/1` e finiscono nel `deny` implicito. I PC già accesi tengono l'indirizzo finché il contratto, qui di tre giorni, non scade (L43): per questo il problema arriva **giorni dopo** |

L'ACL corretta:

```
ip access-list extended NAVIGAZIONE
 5 permit udp any any eq bootps
 10 permit tcp 10.1.1.0 0.0.0.255 any eq www
 20 permit tcp 10.1.1.0 0.0.0.255 any eq 443
 30 permit udp 10.1.1.0 0.0.0.255 host 198.51.100.53 eq domain
 40 permit tcp 10.1.1.0 0.0.0.255 host 198.51.100.53 eq domain
 50 permit icmp 10.1.1.0 0.0.0.255 any echo
```

La riga 5 usa `any` come origine perché il Discover parte da `0.0.0.0`, che non sta in `10.1.1.0/24`. La riga 40 copre le risposte DNS grandi, che passano su TCP. Il traffico di **ritorno** (le pagine, le risposte DNS, le risposte ai ping) entra da `G0/0/0` ed esce da `G0/0/1` **verso** la LAN: questa ACL, in ingresso su `G0/0/1`, non lo vede nemmeno.

**Il ragionamento in breve:** prima di applicare un'ACL che finisce con il `deny` implicito, elenca **tutto** ciò che deve passare, compresi i servizi «invisibili»: DNS, DHCP, ICMP, NTP, e il traffico verso il router stesso.

**E il traffico di ritorno?** Il titolare, contento, chiede un'ultima cosa: «Da Internet non deve entrare niente». L'amico aggiunge in ingresso su `G0/0/0`:

```
ip access-list extended DA-INTERNET
 deny ip any any
```

E la navigazione muore. Le risposte dei server web, ovviamente, **arrivano da Internet**. Un'ACL come questa è *senza stato* (*stateless*): non ricorda le connessioni aperte dall'interno e giudica ogni pacchetto da solo. Per riconoscere le risposte TCP c'è la parola chiave **`established`**: corrisponde ai segmenti TCP con la bandierina **ACK** o **RST** attiva. Il primo segmento di una connessione, il SYN, non ha l'ACK (L22): chi apre una connessione da fuori viene scartato, le risposte alle connessioni aperte da dentro passano.

```
ip access-list extended DA-INTERNET
 10 permit tcp any any established
 20 permit udp host 198.51.100.53 eq domain any
 30 permit icmp any any echo-reply
 40 permit icmp any any unreachable
 50 permit icmp any any time-exceeded
```

Guarda la riga 20: la porta 53 è dopo l'**origine**, perché è la risposta del DNS. `established` vale solo per TCP: per UDP bisogna descrivere le risposte a mano. La destinazione è `any` perché sull'interfaccia esterna, in ingresso, il pacchetto ha ancora come destinazione l'indirizzo pubblico del router: il NAT lo traduce dopo ([45.2 in L45](L45_nat.md#l45_2)).

> **Nel mondo reale · `established` non è un firewall.** Chiunque può costruire un segmento con l'ACK acceso: `established` scarta i tentativi di connessione «normali», non un attaccante deciso. Un vero **firewall con stato** (*stateful*) ricorda ogni connessione aperta dall'interno e lascia entrare solo le risposte a quella connessione, UDP compreso. Lo vedrai in [L73](L73_sicurezza_avanzata.md#l73). Le ACL restano lo strumento giusto per separare reti interne e proteggere gli apparati.

> **Nel mondo reale · Una promessa di L47.** Il tecnico voleva un filtro esplicito sulle domande SNMP (UDP 161) che arrivano da Internet. Ora sai scriverlo. Su `R1-OFFICINA` bastano due righe, in ingresso su `G0/0/0`: `10 deny udp any any eq snmp` e `20 permit ip any any`, in un'ACL estesa `INTERNET-IN`. Blocca solo ciò che nomina: la porta 161 è di **destinazione**, quindi le risposte alle connessioni dell'officina non ne risentono. Un filtro completo verso Internet è un lavoro da firewall.

<a id="q-l56-05"></a>
**Ferma e prova · Q-L56-05** · *scelta singola*

Quale riga lascia entrare da Internet le **risposte** dei server web HTTPS alle connessioni aperte dallo studio, e **non** i tentativi di connessione da fuori?

- **A.** `permit tcp any eq 443 any`
- **B.** `permit tcp any any eq 443 established`
- **C.** `permit tcp any eq 443 any established`
- **D.** `permit udp any eq 443 any established`

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Lascia entrare qualunque segmento con origine 443, anche un SYN costruito ad arte da un attaccante che usi 443 come porta di origine.
- **B.** Chiede porta di **destinazione** 443: le risposte arrivano su porte temporanee alte.
- **C.** Corretta: origine 443 (il server web) e solo segmenti con ACK o RST, cioè risposte.
- **D.** `established` esiste solo per TCP; IOS non accetta questa riga.

</details>

<a id="ct-l56-01"></a>
**Caso tuo · CT-L56-01** · il server che non risponde più

Un'azienda (inventata) ha la VLAN dei server `10.20.30.0/24` e quella dei PC `10.20.10.0/24`. Il tecnico applica in **uscita** sull'interfaccia dei server questa ACL:

```
ip access-list extended VERSO-SERVER
 10 permit tcp 10.20.10.0 0.0.0.255 host 10.20.30.10 eq 443
 20 permit tcp 10.20.10.0 0.0.0.255 host 10.20.30.11 eq 3389
```

Da quel momento: i PC raggiungono il portale su `.10` e il desktop remoto su `.11`; ma il monitoraggio (un server `10.20.99.5`) segnala tutti i server «giù», e i server non sincronizzano più l'ora (NTP, verso `10.20.99.5`). Spiega che cosa succede e correggi l'ACL. Poi rispondi: è il posto giusto, secondo la regola di 56.5?

<details>
<summary>Soluzione</summary>

- **Il monitoraggio:** probabilmente fa ping ai server. I ping da `10.20.99.5` escono verso i server da questa interfaccia e finiscono nel `deny` implicito. Serve una riga come `30 permit icmp host 10.20.99.5 10.20.30.0 0.0.0.255 echo`.
- **NTP:** sono i **server** a chiedere l'ora; le loro richieste escono dall'altra parte e non toccano l'ACL. Ma le **risposte** del server NTP (UDP con **porta di origine 123**) escono verso i server da questa interfaccia e vengono scartate. Serve `40 permit udp host 10.20.99.5 eq ntp 10.20.30.0 0.0.0.255`.
- **La posizione:** un'ACL estesa vicino alla destinazione funziona, ma va contro la regola: il traffico vietato attraversa il router prima di essere scartato. Qui c'è però un buon argomento a favore: un'unica ACL protegge i server da **tutte** le VLAN, anche quelle future. Nella realtà la regola è un punto di partenza, non un dogma; all'esame segui la regola.

Una buona risposta individua almeno: il `deny` implicito, la porta NTP come **origine** nelle risposte, l'ICMP dimenticato.

</details>

---

<a id="l56_8"></a>
## 56.8 Un cenno alle ACL IPv6

Anche IPv6 ha le sue ACL, con poche differenze da ricordare:

- sono **solo nominate** ed estese per natura: `ipv6 access-list NOME`;
- si scrivono con i **prefissi**, non con le wildcard: `2001:db8:4f2a:1030::/64`;
- si applicano con **`ipv6 traffic-filter NOME in`** (non `ip access-group`);
- in fondo, prima del `deny ipv6 any any` implicito, ci sono **due permessi impliciti** per il Neighbor Discovery: `permit icmp any any nd-na` e `permit icmp any any nd-ns` ([21.6 in L21](L21_icmp_ping_traceroute.md#l21_6)). Se scrivi tu un `deny ipv6 any any` esplicito in fondo, scavalchi anche quei permessi e rompi il Neighbor Discovery. Non tutte le piattaforme li hanno: sugli ASR 1000, per esempio, mancano. Per questo molti tecnici scrivono sempre le due righe a mano, prima dei `deny`.

```
R1-OFFICINA(config)# ipv6 access-list MAGAZZINO-IN-V6
R1-OFFICINA(config-ipv6-acl)# permit tcp 2001:db8:4f2a:1030::/64 host 2001:db8:4f2a:1010::10 eq 443
R1-OFFICINA(config-ipv6-acl)# deny ipv6 2001:db8:4f2a:1030::/64 2001:db8:4f2a:1010::/64
R1-OFFICINA(config-ipv6-acl)# permit ipv6 any any
R1-OFFICINA(config-ipv6-acl)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.20
R1-OFFICINA(config-subif)# ipv6 traffic-filter MAGAZZINO-IN-V6 in
```

È la stessa politica del magazzino, in IPv6: magazzino `…:1030::/64`, ufficio `…:1010::/64`, gestionale all'indirizzo proposto in CT-L19-01. L'officina usa IPv6 da L36: l'ACL IPv4 da sola lascerebbe aperta un'altra strada. Su R2 non serve, perché R2 non ha IPv6 (L42).

Allo stesso modo si completa `GESTIONE-VTY` di L55, che controlla solo l'SSH su IPv4. Sulle linee VTY il comando è `ipv6 access-class`, su `R1-OFFICINA` e su `R-CARROZZERIA`, i router con indirizzi IPv6:

```
R1-OFFICINA(config)# ipv6 access-list GESTIONE-VTY-V6
R1-OFFICINA(config-ipv6-acl)# permit ipv6 2001:db8:4f2a:1050::/64 any
R1-OFFICINA(config-ipv6-acl)# exit
R1-OFFICINA(config)# line vty 0 15
R1-OFFICINA(config-line)# ipv6 access-class GESTIONE-VTY-V6 in
```

<a id="q-l56-06"></a>
**Ferma e prova · Q-L56-06** · *vero o falso, con motivazione*

«Un'ACL IPv6 che finisce con il `deny` implicito blocca anche i Neighbor Solicitation, quindi i PC non trovano più il gateway.»

<details>
<summary>Riscontro</summary>

**Falso.** Prima del `deny ipv6 any any` implicito ci sono, sulla maggior parte delle piattaforme, i permessi impliciti per `nd-ns` e `nd-na`: il Neighbor Discovery funziona. Diventa vero se aggiungi **tu** un `deny ipv6 any any` esplicito in fondo, che viene letto prima dei permessi impliciti.

</details>

---

<a id="l56_9"></a>
## 56.9 Laboratorio: l'ACL del magazzino

<a id="a-l56-01"></a>
**Attività · A-L56-01** · configurare e verificare `MAGAZZINO-IN` in Packet Tracer

Usa il file `L56_acl_estese.pkt`. Se non ce l'hai, costruisci la topologia: un router **ISR4331** (`R1-OFFICINA`) collegato da `G0/0/1` alla porta Fa0/24 di uno switch **2960-24TT** (`SW1-UFFICIO`, trunk); sulla Fa0/1 un **Server-PT** (gestionale, VLAN 10, `192.168.10.170/27`, gateway `.161`), sulla Fa0/2 un PC (ufficio, VLAN 10, `192.168.10.175/27`), sulla Fa0/3 un PC che fa da tablet (VLAN 20, `192.168.10.196/28`, gateway `.193`). Nel laboratorio non c'è R2 né HSRP: le sottointerfacce di R1 hanno direttamente l'indirizzo del gateway, `.161` e `.193`, come prima di L42.

1. Sul server, scheda *Services*: verifica che **HTTPS** e **HTTP** siano attivi.
2. **Prima dell'ACL**, dal tablet: `ping 192.168.10.175`, `ping 192.168.10.170`, e nel *Web Browser* `https://192.168.10.170`. Tutto deve funzionare: se no, sistema prima VLAN, trunk e sottointerfacce (L36).
3. Su R1 crea l'ACL nominata `MAGAZZINO-IN` con le tre righe di ES-L56-01 (nel laboratorio non c'è l'etichettatrice, quindi la riga 5 non serve) e applicala **in ingresso** su `G0/0/1.20`.
4. Ripeti le prove del passo 2 e in più `http://192.168.10.170`.
5. `show access-lists MAGAZZINO-IN` e `show ip interface g0/0/1.20`: leggi contatori e verso.
6. Aggiungi la riga **15** che permette il ping dal magazzino al solo server `.170` e ripeti il ping.

<details>
<summary>Che cosa aspettarsi</summary>

- Passo 4: il browser in **HTTPS** apre la pagina; **HTTP** (porta 80) no; i ping verso `.175` e `.170` falliscono. Invece di *Request timed out* potresti leggere una risposta del gateway che dice che la destinazione è irraggiungibile: quando scarta un pacchetto per un'ACL, il router può avvisare il mittente con un messaggio ICMP (L21).
- Passo 5: la riga 10 conta i segmenti HTTPS, la riga 20 i ping e il tentativo HTTP. Packet Tracer scrive i contatori come `(12 match(es))` invece di `(12 matches)`. In `show ip interface` trovi `Inbound  access list is MAGAZZINO-IN`.
- Passo 6: `15 permit icmp 192.168.10.192 0.0.0.15 host 192.168.10.170 echo`. Il ping al server ora risponde, quello al PC `.175` no. Le risposte del server non tornano attraverso l'ACL: escono verso il magazzino, e l'ACL è in ingresso.

Se il passo 6 non funziona, controlla con `show access-lists` che la riga 15 stia **prima** della 20.

</details>

<a id="a-l56-02"></a>
**Attività · A-L56-02** · variante senza istruzioni: gli ospiti

Aggiungi al laboratorio la VLAN 40 OSPITI (`192.168.10.0/25`, gateway `.1` su `G0/0/1.40`), un PC ospite su Fa0/4 e, al posto del provider, un **Server-PT** su `G0/0/0` con `198.51.100.38/30` e gateway `198.51.100.37`, l'indirizzo di R1 su `G0/0/0` (`/30`), che fa da «sito su Internet» con HTTP attivo. Scrivi e applica l'ACL `OSPITI-IN` con questi requisiti: gli ospiti raggiungono «Internet»; **nessuna** rete interna `192.168.10.0`–`192.168.11.255`; il DHCP del router (se lo configuri, L43) deve funzionare.

<details>
<summary>Che cosa aspettarsi</summary>

Una soluzione possibile, in ingresso su `G0/0/1.40`:

```
ip access-list extended OSPITI-IN
 10 permit udp any any eq bootps
 20 deny ip 192.168.10.0 0.0.0.127 192.168.10.0 0.0.1.255
 30 permit ip 192.168.10.0 0.0.0.127 any
```

`192.168.10.0 0.0.1.255` copre in una riga sola `192.168.10.0`–`192.168.11.255` (è un `/23`). L'ospite apre la pagina su `198.51.100.38`, ma non fa ping al server `.170`, né al PC dell'ufficio, né al **proprio gateway** `.1`, che sta anch'esso nel `/23`. Se vuoi lasciare il ping al gateway, aggiungi prima della 20 una riga `permit icmp 192.168.10.0 0.0.0.127 host 192.168.10.1 echo`. All'officina vera gli ospiti ricevono come DNS l'indirizzo di R1 nella loro VLAN, `192.168.10.125` (L44), che sta anch'esso nel `/23`: servono, prima della 20, anche `permit udp 192.168.10.0 0.0.0.127 host 192.168.10.125 eq domain` e la stessa riga con `tcp`, per le risposte grandi. Dimenticarle è proprio il «blocca troppo» di 56.7.

</details>

**All'officina: addio al filtro provvisorio.** Prima di aprire il Wi-Fi ai clienti il tecnico aveva messo sul router un filtro provvisorio per la VLAN 40 ([50.4 in L50](L50_architetture_wireless.md#l50_4)): un'ACL `OSPITI-PROVV`, in ingresso su `G0/0/1.40`. Ora la sostituisci con la tua, che ha in più il DNS di R1:

```
R1-OFFICINA(config)# ip access-list extended OSPITI-IN
R1-OFFICINA(config-ext-nacl)# 10 permit udp any any eq bootps
R1-OFFICINA(config-ext-nacl)# 15 permit udp 192.168.10.0 0.0.0.127 host 192.168.10.125 eq domain
R1-OFFICINA(config-ext-nacl)# 16 permit tcp 192.168.10.0 0.0.0.127 host 192.168.10.125 eq domain
R1-OFFICINA(config-ext-nacl)# 20 deny ip 192.168.10.0 0.0.0.127 192.168.10.0 0.0.1.255
R1-OFFICINA(config-ext-nacl)# 30 permit ip 192.168.10.0 0.0.0.127 any
R1-OFFICINA(config-ext-nacl)# exit
R1-OFFICINA(config)# interface GigabitEthernet0/0/1.40
R1-OFFICINA(config-subif)# ip access-group OSPITI-IN in
R1-OFFICINA(config-subif)# exit
R1-OFFICINA(config)# no ip access-list extended OSPITI-PROVV
```

Non serve togliere prima il vecchio `ip access-group`: c'è posto per una sola ACL per verso, e la nuova prende il posto della vecchia senza lasciare scoperta la rete. L'ultimo comando cancella la lista che non usa più nessuno. Lo stesso va fatto su `R2-OFFICINA`. Gli Hello di HSRP passano dalla riga 30: vengono da `.126`, l'indirizzo di R2 in questa VLAN, e vanno a un indirizzo multicast che non sta nel `/23`. E anche qui serve la gemella IPv6, applicata con `ipv6 traffic-filter` sulla `.40` di R1: la chiami `OSPITI-IN-V6`. Contiene quattro righe: `permit icmp any any nd-na` e `permit icmp any any nd-ns`, `deny ipv6 2001:db8:4f2a:1040::/64 2001:db8:4f2a:1000::/56`, infine `permit ipv6 any any`. Le prime due servono perché anche l'indirizzo globale di R1 in questa VLAN, `2001:db8:4f2a:1040::1`, sta nel prefisso vietato: senza di esse una parte dei messaggi di Neighbor Discovery diretti a quell'indirizzo finirebbe nel `deny`, che viene letto prima dei permessi impliciti. Il gateway che gli ospiti usano davvero è invece il link-local di R1, `fe80::1`, che sta fuori dal prefisso ([L19](L19_ipv6_prefissi.md)).

---

<a id="l56_10"></a>
## 56.10 Spiegalo con parole tue

<a id="e-l56-01"></a>
**Spiegalo con parole tue · E-L56-01** · *risposta aperta*

Spiega a Marta, in 5–7 righe, perché l'ACL di L55 non bastava per il tablet di Giorgio e che cosa fa quella nuova. Usa le parole origine, destinazione e porta.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che l'ACL standard guarda solo l'**origine** e quindi tratta il magazzino tutto allo stesso modo;
- spiega che l'estesa guarda anche la **destinazione** (il server) e la **porta** (il servizio web);
- dice che l'ordine conta: prima l'eccezione, poi il divieto.

**Esempio:** «La prima regola era un buttafuori che guardava solo da dove arrivavi: "magazzino? Non entri". Non poteva fare eccezioni. Quella nuova legge tutto il biglietto: da dove vieni, dove vai e a quale sportello. Così il tablet di Giorgio può andare al gestionale, ma solo allo sportello del sito web, la porta 443. Per tutto il resto dell'ufficio il magazzino resta fuori, e Internet funziona come prima. Le regole si leggono in ordine: prima l'eccezione per il gestionale, poi il divieto.»

</details>

---

<a id="l56_r2"></a>
## Riepilogo

- Un'ACL **estesa** controlla **protocollo, origine, destinazione** e, per TCP e UDP, **porte**. Ordine dei campi: azione, protocollo, origine [porta], destinazione [porta], opzioni.
- **Operatori:** `eq`, `neq`, `gt`, `lt` (estremo escluso), `range` (estremi compresi). La porta si scrive **dopo** l'indirizzo a cui si riferisce: dopo l'origine = porta di origine.
- **Numerate** 100–199 e 2000–2699; **nominate** con `ip access-list extended NOME`. I **numeri di sequenza** permettono di inserire (`15 …`) e cancellare (`no 20`) righe; `resequence` rinumera.
- Si applica con `ip access-group NOME in|out`; una ACL per interfaccia, per verso, per protocollo (IPv4 o IPv6). Estesa **vicino all'origine**, standard vicino alla destinazione.
- In ingresso controlla anche il traffico **verso il router**; in uscita non controlla il traffico **generato dal router**. Un'ACL inesistente applicata non filtra niente.
- Verifica: `show access-lists` (contatori), `show ip interface` (verso), `log` per i messaggi.
- **Blocca troppo:** `deny` implicito su DNS, DHCP, ICMP, NTP, protocolli dei router. **Traffico di ritorno:** `established` (ACK o RST, solo TCP); per UDP la porta di **origine** del servizio.
- **IPv6:** solo nominate, prefissi, `ipv6 traffic-filter` sulle interfacce e `ipv6 access-class` sulle VTY, permessi impliciti per `nd-ns` e `nd-na` (non su tutte le piattaforme).

---

<a id="l56_v"></a>
## 56.11 Verifica della lezione

Dodici domande; le ultime quattro ripassano L22, L55, L21 e L43. Annota la sicurezza, poi controlla nel paragrafo 56.12.

<a id="v-l56-01"></a>
### V-L56-01 · scelta singola

Quale di questi numeri identifica un'ACL IPv4 **estesa**?

- **A.** 99
- **B.** 1300
- **C.** 2050
- **D.** 2800

<a id="v-l56-02"></a>
### V-L56-02 · lettura di un output

```
Extended IP access list 120
    10 deny tcp any host 192.168.10.170 eq telnet (3 matches)
    20 permit tcp 192.168.10.160 0.0.0.31 host 192.168.10.170 (912 matches)
    30 deny ip any host 192.168.10.170 (57 matches)
    40 permit ip any any (8820 matches)
```

Il PC `192.168.10.176` apre una connessione SSH (TCP 22) verso `192.168.10.170`. Quale riga decide, e con quale esito? E un PC del magazzino, `192.168.10.196`, che fa la stessa cosa?

<a id="v-l56-03"></a>
### V-L56-03 · trova l'errore

Un collega vuole permettere al server `192.168.10.170` di ricevere connessioni HTTPS da qualunque PC e scrive, in ingresso sull'interfaccia dei PC:

```
permit tcp host 192.168.10.170 eq 443 any
```

Perché i PC non raggiungono il server? Scrivi la riga corretta.

<a id="v-l56-04"></a>
### V-L56-04 · scelta singola

Quale riga corrisponde a **tutte e sole** le porte di destinazione TCP da 1024 in su?

- **A.** `permit tcp any any gt 1023`
- **B.** `permit tcp any any gt 1024`
- **C.** `permit tcp any any lt 1024`
- **D.** `permit tcp any gt 1023 any`

<a id="v-l56-05"></a>
### V-L56-05 · riordino

Metti in ordine i passi per modificare un'ACL nominata già applicata, aggiungendo un'eccezione prima di una riga `deny` che ha il numero 20.

- **A.** Verifichi la posizione della nuova riga con `show access-lists`.
- **B.** Scrivi la riga con il numero 15.
- **C.** Entri nella modalità dell'ACL con `ip access-list extended NOME`.
- **D.** Provi il traffico e controlli che il contatore della riga 15 aumenti.

<a id="v-l56-06"></a>
### V-L56-06 · vero o falso, con motivazione

«Un'ACL applicata in uscita su un'interfaccia filtra anche il ping lanciato dal router stesso da quell'interfaccia.»

<a id="v-l56-07"></a>
### V-L56-07 · scelta multipla

Un'ACL in ingresso sull'interfaccia LAN di un router contiene solo `permit tcp 10.1.1.0 0.0.0.255 any eq 443`. Il router è anche server DHCP e i PC usano il DNS `198.51.100.53`. Quali problemi compaiono? Seleziona tutte le risposte corrette.

- **A.** I nomi dei siti non si risolvono.
- **B.** I siti in HTTPS raggiunti per indirizzo non si aprono.
- **C.** I PC nuovi non ricevono un indirizzo.
- **D.** Il ping verso Internet non funziona.
- **E.** Le risposte dei server HTTPS vengono scartate da questa ACL.

<a id="v-l56-08"></a>
### V-L56-08 · scenario

Nell'ACL `DA-INTERNET` dello Studio Valenti vuoi lasciar entrare le risposte NTP del server pubblico `203.0.113.123` al router (il router chiede l'ora con UDP, porta 123). Scrivi la riga.

<a id="v-l56-09"></a>
### V-L56-09 · ripasso L22 · scelta singola

Un segmento TCP ha attive le bandierine SYN e ACK. Corrisponde a una riga con `established`?

- **A.** No: ha il SYN, quindi è un'apertura.
- **B.** Solo se la porta di origine è minore di 1024.
- **C.** Sì: ha l'ACK attivo.
- **D.** No: `established` vale solo per le connessioni già chiuse.

<a id="v-l56-10"></a>
### V-L56-10 · ripasso L55 · scelta singola

Quale coppia indirizzo-wildcard descrive esattamente `192.168.10.208/28`, la rete dell'officina?

- **A.** `192.168.10.208 0.0.0.15`
- **B.** `192.168.10.208 255.255.255.240`
- **C.** `192.168.10.208 0.0.0.16`
- **D.** `192.168.10.200 0.0.0.15`

<a id="v-l56-11"></a>
### V-L56-11 · ripasso L21 · scelta singola

Un PC sta dietro un router che, sull'interfaccia verso Internet, ha due ACL: quella in uscita permette solo `icmp … echo`, quella in ingresso solo `icmp … echo-reply`. Un traceroute di Windows (`tracert`) dal PC mostra il primo salto (quel router), poi solo asterischi fino all'ultimo salto, che invece risponde. Perché?

- **A.** L'ACL scarta le richieste `echo` con TTL basso.
- **B.** `tracert` usa UDP, che l'ACL non permette.
- **C.** I router intermedi non rispondono mai ai traceroute.
- **D.** I router oltre il primo rispondono con ICMP Time Exceeded, che l'ACL in ingresso scarta.

<a id="v-l56-12"></a>
### V-L56-12 · ripasso L43 · scelta singola

Il server DHCP è il router e i PC hanno un contratto di 8 giorni. Alle 10 un collega applica un'ACL in ingresso sull'interfaccia LAN che scarta il DHCP. Quando se ne accorgono i PC già accesi?

- **A.** Subito: perdono l'indirizzo.
- **B.** Al primo tentativo di rinnovo, verso metà contratto: il rinnovo fallisce, ma l'indirizzo resta valido fino alla scadenza.
- **C.** Mai: il DHCP serve solo la prima volta.
- **D.** Al successivo ping verso il gateway.

---

<a id="l56_s"></a>
## 56.12 Soluzioni ragionate

<a id="s-v-l56-01"></a>
### Soluzione V-L56-01

**Risposta corretta: C.**

- **A.** 99 è standard (1–99).
- **B.** 1300 è standard, nella serie aggiunta 1300–1999.
- **C.** Corretta: 2050 sta in 2000–2699, la seconda serie delle estese.
- **D.** 2800 è fuori da tutti e due gli intervalli delle ACL IP.

Rileggi [56.4](#l56_4).

<a id="s-v-l56-02"></a>
### Soluzione V-L56-02

Per `192.168.10.176` decide la **riga 20**: è TCP, l'origine è nella rete dell'ufficio (`.160`–`.191`), la destinazione è il server; la riga non chiede porte, quindi vale per qualunque porta. Esito: **permesso**. La riga 10 non corrisponde, perché la porta è 22 e non 23.

Per `192.168.10.196` (magazzino) la riga 20 non corrisponde: l'origine non sta nel `/27` dell'ufficio. Decide la **riga 30**: **scartato**. Rileggi [56.2](#l56_2).

<a id="s-v-l56-03"></a>
### Soluzione V-L56-03

La riga descrive pacchetti con **origine** il server e **porta di origine** 443: sono le risposte del server, non le richieste dei PC. Le richieste hanno origine nei PC, destinazione il server e **porta di destinazione** 443:

```
permit tcp any host 192.168.10.170 eq 443
```

Rileggi [56.3](#l56_3).

<a id="s-v-l56-04"></a>
### Soluzione V-L56-04

**Risposta corretta: A.**

- **A.** Corretta: `gt 1023` vuol dire da 1024 in su.
- **B.** `gt 1024` esclude 1024 e parte da 1025.
- **C.** `lt 1024` sono le porte da 0 a 1023, l'opposto.
- **D.** La condizione è dopo l'origine: è la porta **di origine**.

Rileggi [56.3](#l56_3).

<a id="s-v-l56-05"></a>
### Soluzione V-L56-05

**Ordine corretto: C, B, A, D.** Prima entri nell'ACL, poi scrivi la riga con un numero fra 10 e 20, poi controlli dove è finita, infine provi il traffico. Rileggi [56.4](#l56_4) e [56.6](#l56_6).

<a id="s-v-l56-06"></a>
### Soluzione V-L56-06

**Falso.** Un'ACL in uscita non controlla il traffico **generato dal router**: il ping lanciato dal router esce comunque. Per questo, per provare un'ACL, si usa un PC dietro il router, non il router stesso. Rileggi [56.5](#l56_5).

<a id="s-v-l56-07"></a>
### Soluzione V-L56-07

**Risposte corrette: A, C, D.**

- **A.** Corretta: le domande DNS (UDP 53) finiscono nel `deny` implicito.
- **B.** Per indirizzo, HTTPS (TCP 443) è permesso: i siti si aprono.
- **C.** Corretta: il DHCP (UDP 67) verso il router è scartato.
- **D.** Corretta: il ping (ICMP) non è permesso.
- **E.** Le risposte escono dal router **verso** la LAN: un'ACL in ingresso sulla LAN non le vede.

Rileggi [56.7](#l56_7).

<a id="s-v-l56-08"></a>
### Soluzione V-L56-08

```
permit udp host 203.0.113.123 eq ntp any
```

La porta 123 è la porta **di origine** della risposta, quindi va dopo l'origine. Va bene anche `eq 123`. La destinazione può essere `any` o, più precisa, l'indirizzo pubblico del router. Ricorda che in ingresso questa ACL controlla anche il traffico **diretto al router**: senza questa riga il router non sincronizza l'ora. Rileggi [56.7](#l56_7).

<a id="s-v-l56-09"></a>
### Soluzione V-L56-09

**Risposta corretta: C.**

- **A.** È il **secondo** passo dell'apertura, la risposta del server: ha l'ACK, e `established` guarda proprio l'ACK (o l'RST).
- **B.** `established` non dice niente sulle porte.
- **C.** Corretta: per questo `established` lascia passare la risposta del server al SYN del client.
- **D.** Vale per i segmenti di connessioni aperte, non chiuse.

Rileggi [22.4 in L22](L22_tcp_udp.md#l22_4).

<a id="s-v-l56-10"></a>
### Soluzione V-L56-10

**Risposta corretta: A.**

- **A.** Corretta: `/28` = maschera `255.255.255.240`, wildcard `0.0.0.15`; la rete comincia a `.208`.
- **B.** È la maschera, non la wildcard: nelle ACL IOS la leggerebbe come wildcard, con un significato del tutto diverso.
- **C.** Hai usato la dimensione del blocco (16) invece di 16 − 1.
- **D.** `.200` non è l'inizio di un blocco da 16: i blocchi sono `.192`, `.208`…

Rileggi [55.3 in L55](L55_acl_standard.md#l55_3).

<a id="s-v-l56-11"></a>
### Soluzione V-L56-11

**Risposta corretta: D.**

- **A.** Le ACL di questa lezione non guardano il TTL.
- **B.** `tracert` di Windows usa ICMP `echo`; è il traceroute di Linux a usare UDP.
- **C.** Di solito rispondono, e qui il primo lo fa; le risposte degli altri vengono scartate.
- **D.** Corretta: ogni router intermedio risponde con un **Time Exceeded**, non con un `echo-reply`. Le risposte dei router oltre il primo entrano da Internet, e l'ACL le scarta. Il primo salto si vede perché è il router stesso a rispondere, dal lato della LAN: la sua risposta non passa dall'ACL in ingresso. La destinazione finale risponde con `echo-reply`, che passa. È il motivo della riga `time-exceeded` in `DA-INTERNET`.

Rileggi [21.4 in L21](L21_icmp_ping_traceroute.md#l21_4).

<a id="s-v-l56-12"></a>
### Soluzione V-L56-12

**Risposta corretta: B.**

- **A.** L'indirizzo resta valido fino alla fine del contratto.
- **B.** Corretta: il rinnovo comincia a metà contratto (dopo 4 giorni); fallisce, il PC ritenta e alla scadenza perde l'indirizzo. Per questo un'ACL sbagliata può «esplodere» giorni dopo.
- **C.** Il rinnovo è parte del DHCP.
- **D.** Il ping non c'entra con il contratto.

Rileggi [43.4 in L43](L43_dhcpv4.md#l43_4).

---

<a id="l56_k"></a>
## 56.13 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L56-01 | Intervalli delle ACL estese numerate? | 100–199 e 2000–2699 |
| K-L56-02 | Ordine dei campi di una riga estesa? | Azione, protocollo, origine [porta], destinazione [porta], opzioni |
| K-L56-03 | Dove va la porta di destinazione? | Subito dopo l'indirizzo di destinazione |
| K-L56-04 | `gt 1023` comprende 1023? | No: da 1024 in su |
| K-L56-05 | Dove si applica un'ACL estesa? E una standard? | Estesa vicino all'origine; standard vicino alla destinazione |
| K-L56-06 | Che cosa riconosce `established`? | Segmenti TCP con ACK o RST attivi (risposte) |
| K-L56-07 | Come si inserisce una riga fra la 10 e la 20 di un'ACL nominata? | Nella modalità dell'ACL, `15 permit …` |
| K-L56-08 | Comandi per verificare un'ACL? | `show access-lists`, `show ip interface` |
| K-L56-09 | Tre servizi «invisibili» che un'ACL dimentica spesso? | DNS (UDP 53, e TCP 53 per le risposte grandi), DHCP (UDP 67), ICMP |
| K-L56-10 | ACL IPv6: come si applica? Che cosa permette in modo implicito? | `ipv6 traffic-filter NOME in/out`; `nd-ns` e `nd-na`, ma non su tutte le piattaforme |

---

<a id="l56_f"></a>
## Fonti della lezione

- Cisco, *Security and VPN Configuration Guide*, Cisco IOS XE 17.x (sezioni su ACL estese IPv4, ACL nominate, numeri di sequenza, `established`, logging).
- Cisco, *IPv6 Access Control Lists*, Security and VPN Configuration Guide, Cisco IOS XE 17.x, e *Command Reference* del Catalyst 9600, IOS XE 17.16 (permessi impliciti per il Neighbor Discovery, `ipv6 traffic-filter`) (sugli ASR 1000 i permessi impliciti non ci sono).
- Cisco, *Cisco IOS IPv6 Command Reference*, comando `ipv6 access-list` (testo dei permessi impliciti `nd-na` e `nd-ns`): https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/command/ipv6-cr-book/ipv6-i1.html.
- Cisco, *ACL Syslog Correlation*, Security and VPN Configuration Guide, Cisco IOS XE 17.x (messaggio `%FMANFP-6-IPACCESSLOGP` con il MAC di origine): https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-acl-syslog-0.html.
- J. Postel, *Transmission Control Protocol*, RFC 793, 1981, reso obsoleto da RFC 9293, 2022 (bandierine ACK e RST).
- R. Droms, *Dynamic Host Configuration Protocol*, RFC 2131, 1997 (Discover da `0.0.0.0`, rinnovo a metà contratto).
- T. Narten e altri, *Neighbor Discovery for IP version 6 (IPv6)*, RFC 4861, 2007 (gli annunci del router partono dal suo link-local).
- Cisco, programma ufficiale dell'esame 200-301 v2.0, obiettivo 4.6.

Il nome delle porte mostrato da IOS (`www`, `domain`…) e la forma esatta dei contatori possono cambiare fra versioni; Packet Tracer scrive `match(es)`. Lo Studio legale Valenti e l'azienda di CT-L56-01 sono inventati.

---

[← Lezione 55 · ACL standard](L55_acl_standard.md) · [Indice](../README.md#indice) · [Lezione 57 · Port security e storm control →](L57_port_security.md)
