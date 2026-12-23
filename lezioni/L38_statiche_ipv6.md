<a id="l38"></a>
# Lezione 38 · Route statiche IPv6

*Parte V · Trovare la strada*

| | |
| --- | --- |
| **Durata** | Circa un'ora e tre quarti. La pausa naturale è dopo il paragrafo 38.4. |
| **Ti serve** | Quaderno e Packet Tracer per il laboratorio 38.7. |
| **Prima di questa lezione** | [L37 Route statiche IPv4](L37_statiche_ipv4.md#l37) (sintassi, default, floating, ritorno) e [L19 IPv6: prefissi e assegnazione](L19_ipv6_prefissi.md#l19) (il piano IPv6 dell'officina). Ti servono anche gli indirizzi link-local di [18.5](L18_ipv6.md#l18_5) e Neighbor Discovery di [21.6](L21_icmp_ping_traceroute.md#l21_6). |
| **Esame CCNA v2.0** | 3.2: configurare e verificare le route statiche IPv4 e IPv6. Qui la parte IPv6: default, di rete, host e floating, con next hop globale o link-local. |

**Alla fine di questa lezione saprai:**

1. scrivere una route statica IPv6 con `ipv6 route` e ricordare che cosa serve perché il router inoltri IPv6;
2. usare come next hop un indirizzo **globale** o un indirizzo **link-local**, e spiegare perché il link-local **richiede l'interfaccia**;
3. configurare in IPv6 la route di **default** `::/0`, una route di **rete**, una route **host** `/128` e una **floating**;
4. leggere `show ipv6 route` e `show ipv6 route static`, e notare che cosa cambia rispetto a IPv4;
5. diagnosticare i guasti tipici: route di ritorno, next hop scritto male, interfaccia mancante.

---

<a id="l38_1"></a>
## 38.1 Il problema di oggi: IPv6 fra le sedi

La carrozzeria funziona in IPv4 da una settimana. Il tecnico, però, ha un conto in sospeso. «Prima della migrazione», ti ricorda, «il PC di Marta usava IPv6 con la scatoletta (L18). Gli indirizzi IPv6 sulle interfacce di R1 li hai scritti tu, sul banco (L35, L36). Il sabato della migrazione sono entrati in funzione, e lì ci siamo fermati: un passo alla volta.»

Il risultato è curioso. I PC dell'ufficio hanno di nuovo un indirizzo `2001:db8:4f2a:1010:…`, perché R1 manda gli annunci del router (RA, L19) e i PC si configurano con SLAAC. Ma i siti IPv6 non si aprono: il browser se ne accorge in un attimo e ripiega su IPv4, così nessuno ha notato niente. Se n'è accorto soltanto il tecnico, con un sito di prova che risponde **solo** in IPv6:

```
C:\> ping -6 2001:db8:80::80

Esecuzione di Ping 2001:db8:80::80 con 32 byte di dati:
Risposta da 2001:db8:4f2a:1010::1: Rete di destinazione non raggiungibile.
…
```

(`2001:db8:80::80` è l'indirizzo di prova del tecnico, un indirizzo di documentazione.) Risponde R1, `…1010::1`, per dire che non ha una strada: è la stessa scena di L37, in IPv6. E in carrozzeria, Luca non ha IPv6 per niente.

Oggi completi il lavoro: la strada di default IPv6 verso la scatoletta, le strade fra le due sedi. Con una novità: per parlare con la scatoletta, R1 **non ha un indirizzo globale** sul collegamento. Solo link-local.

<a id="l38_p"></a>
### Prova a indovinare

<a id="p-l38-01"></a>
**Prova a indovinare · P-L38-01** · *previsione*

Sul collegamento di transito, la scatoletta ha solo l'indirizzo link-local `fe80::1`. Su R1 scrivi `ipv6 route ::/0 fe80::1`. Che cosa succede?

- **A.** La route entra nella tabella e funziona.
- **B.** IOS rifiuta il comando: con un next hop link-local bisogna indicare anche l'interfaccia.
- **C.** La route entra, ma vale solo per le destinazioni link-local.
- **D.** IOS sostituisce da solo `fe80::1` con l'indirizzo globale della scatoletta.

<a id="p-l38-02"></a>
**Prova a indovinare · P-L38-02** · *previsione*

Un collegamento fra due router può funzionare **senza** indirizzi IPv6 globali, solo con i link-local?

- **A.** No: il next hop di una route deve essere un indirizzo globale.
- **B.** Solo con un protocollo di routing come OSPFv3.
- **C.** Solo se i router fanno il NAT.
- **D.** Sì: per consegnare un pacchetto al router vicino basta il suo link-local.

Le risposte arriveranno nel paragrafo 38.4.

<a id="l38_r"></a>
### Cosa ti serve già sapere

<a id="r-l38-01"></a>
**Controllo lampo · R-L38-01**

Con che cosa comincia un indirizzo link-local IPv6? Fin dove arriva un pacchetto che ha un link-local come destinazione?

<details>
<summary>Riscontro</summary>

Comincia con **`fe80`** (fa parte di `fe80::/10`). Vale **solo sul collegamento** (*link*): nessun router lo inoltra. Ogni interfaccia IPv6 ne ha uno. Rileggi [18.5 in L18](L18_ipv6.md#l18_5).

</details>

<a id="r-l38-02"></a>
**Controllo lampo · R-L38-02**

Scrivi in IPv4 la route di default di `R-CARROZZERIA` e spiega perché per la carrozzeria basta quella.

<details>
<summary>Riscontro</summary>

`ip route 0.0.0.0 0.0.0.0 192.168.10.241`. La carrozzeria è una **rete terminale**: tutto ciò che non è la sua LAN sta oltre il collegamento con l'officina. Rileggi [37.5 in L37](L37_statiche_ipv4.md#l37_5).

</details>

<a id="r-l38-03"></a>
**Controllo lampo · R-L38-03**

In IPv6 non c'è ARP. Come scopre un router il MAC del router vicino?

<details>
<summary>Riscontro</summary>

Con **Neighbor Discovery**: manda una **Neighbor Solicitation** (in multicast) e riceve una **Neighbor Advertisement** con il MAC. Il risultato resta nella tabella dei vicini (*neighbor cache*). Rileggi [21.6 in L21](L21_icmp_ping_traceroute.md#l21_6).

</details>

---

<a id="l38_2"></a>
## 38.2 Il comando `ipv6 route`

La logica è quella di L37: un cartello stradale scritto a mano. Cambia la grammatica.

```
ipv6 route <prefisso>/<lunghezza> <next hop>
ipv6 route <prefisso>/<lunghezza> <interfaccia di uscita>
ipv6 route <prefisso>/<lunghezza> <interfaccia di uscita> <next hop>
ipv6 route <prefisso>/<lunghezza> <…> <distanza>
```

- La destinazione si scrive con la **barra**, `2001:db8:4f2a:1060::/64`: in IPv6 non esistono maschere in decimale puntato.
- I tre modi di indicare la strada hanno anche un nome nella documentazione Cisco: solo next hop, route **ricorsiva** (*recursive*); sola interfaccia, route **direttamente collegata** (*directly attached*); tutti e due, route **completamente specificata** (*fully specified*).
- La distanza predefinita è **1**, come in IPv4.

Una condizione in più: il router inoltra IPv6 **solo** se è acceso l'instradamento IPv6, con il comando globale `ipv6 unicast-routing`. Senza, il router ha i suoi indirizzi IPv6 e risponde ai ping, ma non fa da router per IPv6: non inoltra i pacchetti degli altri e non manda gli annunci RA. Su R1 è già acceso: se non lo fosse, i PC dell'ufficio non avrebbero ricevuto il loro indirizzo con SLAAC.

<a id="t-l38-01"></a>
**Tabella 38.1 · T-L38-01** · route statiche IPv4 e IPv6 a confronto

| | IPv4 | IPv6 |
| --- | --- | --- |
| Instradamento | acceso per impostazione predefinita (`ip routing`) | da accendere: `ipv6 unicast-routing` |
| Comando | `ip route 192.168.10.128 255.255.255.224 …` | `ipv6 route 2001:db8:4f2a:1060::/64 …` |
| Destinazione | rete e **maschera** | prefisso e **lunghezza** con la barra |
| Default | `0.0.0.0 0.0.0.0` | `::/0` |
| Host | maschera `255.255.255.255` (`/32`) | `/128` |
| Floating | distanza in fondo al comando | uguale |
| Next hop link-local | non esiste | possibile, **con l'interfaccia** obbligatoria |
| Il MAC del next hop | ARP | Neighbor Discovery |
| Nella tabella | riga unica; `Gateway of last resort` in alto | due righe per route (destinazione, poi `via`); nessuna riga «gateway of last resort» |
| Verifica | `show ip route static` | `show ipv6 route static` |

<a id="q-l38-01"></a>
**Ferma e prova · Q-L38-01** · *scelta singola*

Quale comando crea una route verso la LAN della carrozzeria, `2001:db8:4f2a:1060::/64`, attraverso `2001:db8:4f2a:10f0::2`?

- **A.** `ip route 2001:db8:4f2a:1060:: /64 2001:db8:4f2a:10f0::2`
- **B.** `ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:1060::1`
- **C.** `ipv6 route 2001:db8:4f2a:1060:: ffff:ffff:ffff:ffff:: 2001:db8:4f2a:10f0::2`
- **D.** `ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2`

<details>
<summary>Riscontro</summary>

**Risposta corretta: D.**

- **A.** Il comando IPv4 `ip route` non accetta indirizzi IPv6.
- **B.** `…1060::1` è il gateway **dentro** la LAN della carrozzeria, l'interfaccia di R-CARROZZERIA dall'altra parte: R1 non ci arriva direttamente. Il next hop deve stare sul collegamento, `…10f0::2`.
- **C.** In IPv6 la lunghezza del prefisso non si scrive come maschera.
- **D.** Corretta: prefisso con la barra, poi il next hop globale.

</details>

---

<a id="l38_3"></a>
## 38.3 Next hop globale: la strada per la carrozzeria

Il collegamento fra le sedi usa il prefisso del piano, `2001:db8:4f2a:10f0::/64`. Gli indirizzi delle interfacce li sai mettere da L35: su R1 il tecnico li ha già messi quando ha montato il collegamento, e ti lascia quelli di R-CARROZZERIA.

```
R-CARROZZERIA(config)#ipv6 unicast-routing
R-CARROZZERIA(config)#interface GigabitEthernet0/0/0
R-CARROZZERIA(config-if)#ipv6 address 2001:db8:4f2a:10f0::2/64
R-CARROZZERIA(config-if)#ipv6 address fe80::2 link-local
R-CARROZZERIA(config-if)#interface GigabitEthernet0/0/1
R-CARROZZERIA(config-if)#ipv6 address 2001:db8:4f2a:1060::1/64
R-CARROZZERIA(config-if)#ipv6 address fe80::1 link-local
R-CARROZZERIA(config-if)#end
```

Sul collegamento, R1 ha `2001:db8:4f2a:10f0::1` e link-local `fe80::1`; R-CARROZZERIA `…10f0::2` e `fe80::2`. I due link-local devono essere **diversi**, perché stanno sullo stesso collegamento. Sulla LAN della carrozzeria, invece, R-CARROZZERIA usa `fe80::1`, come tutti i gateway dell'officina: è un altro collegamento, e lì nessuno ha già quell'indirizzo.

Ora le route, con il **next hop globale**. Su R1, una route di rete:

```
R1-OFFICINA(config)#ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2
```

Su R-CARROZZERIA, che è una rete terminale anche in IPv6, una route di default:

```
R-CARROZZERIA(config)#ipv6 route ::/0 2001:db8:4f2a:10f0::1
```

`::/0` è il prefisso di lunghezza zero: contiene ogni indirizzo IPv6, ed è il più corto possibile. Come `0.0.0.0/0` in IPv4, vince solo quando nessun'altra riga corrisponde.

Con il next hop globale, il router fa la stessa **ricerca ricorsiva** di L37: cerca la destinazione, trova «via `…10f0::2`», cerca `…10f0::2` e trova la rete connessa `…10f0::/64` su G0/0/2. Poi scopre il MAC di `…10f0::2` con Neighbor Discovery.

```
R-CARROZZERIA#show ipv6 route
IPv6 Routing Table - default - 6 entries
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
       B - BGP, R - RIP, H - NHRP, I1 - ISIS L1
       …
S   ::/0 [1/0]
     via 2001:DB8:4F2A:10F0::1
C   2001:DB8:4F2A:1060::/64 [0/0]
     via GigabitEthernet0/0/1, directly connected
L   2001:DB8:4F2A:1060::1/128 [0/0]
     via GigabitEthernet0/0/1, receive
C   2001:DB8:4F2A:10F0::/64 [0/0]
     via GigabitEthernet0/0/0, directly connected
L   2001:DB8:4F2A:10F0::2/128 [0/0]
     via GigabitEthernet0/0/0, receive
L   FF00::/8 [0/0]
     via Null0, receive
```

Che cosa notare rispetto a IPv4:

- ogni route occupa **due righe**: la destinazione con `[distanza/metrica]`, poi sotto `via …`;
- IOS scrive gli indirizzi in **maiuscolo**: `2001:DB8:…` è lo stesso indirizzo di `2001:db8:…`;
- non c'è la riga `Gateway of last resort`: la default è la riga `::/0`, senza asterisco;
- i link-local delle interfacce **non** compaiono come righe `L`; compare invece `FF00::/8`, i multicast, che il router tratta per conto suo.

Il PC di Luca, a cui il tecnico ha dato per le prove l'indirizzo fisso `2001:db8:4f2a:1060::20`, ora risponde dall'ufficio:

```
C:\> tracert -6 2001:db8:4f2a:1060::20

Traccia instradamento verso 2001:db8:4f2a:1060::20 su un massimo di 30 punti di passaggio

  1    <1 ms    <1 ms    <1 ms  2001:db8:4f2a:1010::1
  2     1 ms     1 ms     1 ms  2001:db8:4f2a:10f0::2
  3     2 ms     1 ms     1 ms  2001:db8:4f2a:1060::20

Traccia completata.
```

Questa volta anche il **ritorno** era a posto fin dall'inizio: la default IPv6 di R-CARROZZERIA l'hai scritta subito. La lezione di L37 è servita.

<a id="q-l38-02"></a>
**Ferma e prova · Q-L38-02** · *lettura di un output*

Su un router leggi:

```
S   2001:DB8:4F2A:1060::/64 [1/0]
     via 2001:DB8:4F2A:10F0::2
```

Quale affermazione è corretta?

- **A.** È una route statica ricorsiva: il router dovrà cercare `…10F0::2` nella tabella per sapere da dove uscire.
- **B.** È una route connessa, perché non c'è un'interfaccia.
- **C.** È una route floating, perché la metrica è 0.
- **D.** È una route host, perché ha un solo next hop.

<details>
<summary>Riscontro</summary>

**Risposta corretta: A.**

- **A.** Corretta: solo next hop, senza interfaccia, quindi ricerca ricorsiva.
- **B.** La lettera è `S`: statica. Le connesse hanno `C` e la dicitura `directly connected`.
- **C.** Una floating si riconosce dalla **distanza** alta, non dalla metrica; qui la distanza è 1.
- **D.** Una route host ha lunghezza `/128`; qui è una `/64`, una rete intera.

</details>

---

<a id="l38_4"></a>
## 38.4 Next hop link-local: la strada verso la scatoletta

Il collegamento di transito con la scatoletta, in IPv4, è `192.168.10.244/30`. In IPv6 il tecnico e il provider hanno deciso di **non** dargli un prefisso globale: la scatoletta tiene il suo link-local `fe80::1` (L19), R1 prende `fe80::2`. È una scelta comune sui collegamenti fra router: nessun indirizzo da sprecare né da documentare, e niente di raggiungibile da lontano su quel tratto.

```
R1-OFFICINA(config)#interface GigabitEthernet0/0/0
R1-OFFICINA(config-if)#ipv6 address fe80::2 link-local
R1-OFFICINA(config-if)#exit
R1-OFFICINA(config)#ipv6 route ::/0 fe80::1
% Interface has to be specified for a link-local nexthop
R1-OFFICINA(config)#ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1
```

Configurare un link-local basta ad accendere IPv6 sull'interfaccia. Poi il primo tentativo di route viene **rifiutato**, il secondo accettato.

Ecco la risposta a **P-L38-01**: è la **B**. Ogni collegamento ha i suoi link-local, e lo **stesso** indirizzo può esistere su collegamenti diversi. Guarda R1: è `fe80::1` sul trunk verso l'ufficio (il gateway dei PC) e sul collegamento con la carrozzeria, e la scatoletta è `fe80::1` sul transito. Se scrivi solo `fe80::1`, R1 non può sapere **su quale** collegamento cercarlo: per questo IOS vuole l'interfaccia. Non entra nella tabella una route ambigua (**A**); la destinazione `::/0` vale per tutti gli indirizzi, non solo per i link-local (**C**); e IOS non traduce mai un link-local in un globale (**D**).

<a id="f-l38-01"></a>
**Figura 38.1**

![Il router dell'officina ha tre collegamenti. L'indirizzo fe80::1 compare su tutti e tre: sul transito è la scatoletta, sull'ufficio e verso la carrozzeria è il router stesso. Senza l'interfaccia, il next hop fe80::1 non dice di quale collegamento si parla.](../figure/L38/F-L38-01.svg)

`fe80::1` è un nome di casa che si ripete in vie diverse: per trovarlo, al router serve anche la via, cioè l'interfaccia.

Ecco anche la risposta a **P-L38-02**: è la **D**. Per consegnare un pacchetto al router vicino, a R1 serve soltanto il **MAC** del vicino, e lo scopre con Neighbor Discovery a partire dal link-local. L'indirizzo del next hop non finisce mai nel pacchetto: il pacchetto conserva gli indirizzi di origine e destinazione dei due capi della comunicazione, come in IPv4 (L20). Un indirizzo globale sul collegamento non serve (**A**), il NAT non c'entra (**C**) e neanche un protocollo dinamico (**B**): OSPFv3, anzi, usa proprio i link-local come next hop (L41).

E il ritorno? La scatoletta deve sapere che tutto il prefisso dell'officina sta dietro R1. Anche questa volta la route la aggiunge il provider, sulla scatoletta, con un next hop link-local:

| Prefisso | Next hop |
| --- | --- |
| `2001:db8:4f2a:1000::/56` (tutto il prefisso delegato, L18) | `fe80::2` (R1), sull'interfaccia LAN della scatoletta |

Un'unica riga copre le 256 reti `/64` del prefisso delegato (L19): ufficio, officina, magazzino, ospiti, gestione, voce, il collegamento `…10f0` e la carrozzeria `…1060`.

```
R1-OFFICINA#show ipv6 route static
IPv6 Routing Table - default - 17 entries
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
       …
S   ::/0 [1/0]
     via FE80::1, GigabitEthernet0/0/0
S   2001:DB8:4F2A:1060::/64 [1/0]
     via 2001:DB8:4F2A:10F0::2
```

Le 17 voci sono tutte quelle della tabella di R1: per sei VLAN (10, 20, 30, 40, 99, 50) e per il collegamento con la carrozzeria, una riga `C` e una `L` ciascuna (14), più `FF00::/8` e le due statiche. Il transito non porta righe: ha solo un link-local.

La route con next hop link-local è **completamente specificata**: interfaccia e next hop. Il router non fa ricerche ricorsive; deve solo trovare il MAC di `fe80::1` su G0/0/0.

**Globale o link-local, sul collegamento con la carrozzeria?** Funzionano tutti e due. Puoi scrivere su R-CARROZZERIA, al posto della route di 38.3:

```
R-CARROZZERIA(config)#ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1
```

| | Next hop globale | Next hop link-local |
| --- | --- | --- |
| Comando | più corto | serve l'interfaccia |
| Se un domani il prefisso del collegamento cambia | va riscritto | resta valido |
| Leggibilità | si capisce subito a chi va | serve sapere quale router ha quel link-local |
| Ricerca ricorsiva | sì | no |

Il tecnico lascia la versione globale verso la carrozzeria e la link-local verso la scatoletta, dove non c'è scelta. All'esame vanno sapute tutte e due. Alla fine salvi la configurazione sui due router, come sempre.

<a id="q-l38-03"></a>
**Ferma e prova · Q-L38-03** · *scelta singola*

Su R-CARROZZERIA vuoi la default IPv6 verso R1 con il next hop link-local. Quale comando?

- **A.** `ipv6 route ::/0 fe80::1`
- **B.** `ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1`
- **C.** `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1`
- **D.** `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::2`

<details>
<summary>Riscontro</summary>

**Risposta corretta: C.**

- **A.** Manca l'interfaccia: IOS rifiuta il comando.
- **B.** G0/0/1 è la LAN della carrozzeria: lì `fe80::1` è R-CARROZZERIA stesso, non R1.
- **C.** Corretta: G0/0/0 è il collegamento con l'officina, dove R1 ha `fe80::1`.
- **D.** `fe80::2` è il link-local di R-CARROZZERIA su quel collegamento: punterebbe a sé stesso.

</details>

> **Errore tipico · Il link-local di chi?** Nel comando va il link-local del **vicino**, non il tuo, e l'interfaccia è la **tua**, quella da cui esci. Prima di scrivere la route, guarda il vicino con `show ipv6 neighbors` o, se è un apparato Cisco, con `show cdp neighbors detail` (L33), che mostra anche i suoi indirizzi IPv6.

> **Pausa.** Se ti serve, fermati qui. Quando riprendi, spiega perché `fe80::1` da solo non basta come next hop, usando l'esempio delle tre interfacce di R1.

---

<a id="l38_5"></a>
## 38.5 Default, host e floating in IPv6: il caso della cantina

La **Cantina Moretti** (un caso inventato) ha gli uffici in paese e la cantina di vinificazione in collina, a due chilometri. Le due sedi sono collegate da una **fibra** e, come riserva, da un **ponte radio**, più lento. Il prefisso della cantina è `2001:db8:c5::/48`.

| Router | Interfaccia | Indirizzo | Verso |
| --- | --- | --- | --- |
| `R-SEDE` | G0/0/0 | `2001:db8:c5:f1::1/64`, `fe80::1` | fibra |
| `R-SEDE` | G0/0/1 | `2001:db8:c5:f2::1/64`, `fe80::1` | ponte radio |
| `R-SEDE` | G0/0/2 | `2001:db8:c5:10::1/64` | LAN degli uffici |
| `R-CANTINA` | G0/0/0 | `2001:db8:c5:f1::2/64`, `fe80::2` | fibra |
| `R-CANTINA` | G0/0/1 | `2001:db8:c5:f2::2/64`, `fe80::2` | ponte radio |
| `R-CANTINA` | G0/0/2 | `2001:db8:c5:20::1/64` | LAN della cantina |

**Route di rete con floating, sulla sede.** La LAN della cantina si raggiunge dalla fibra; se la fibra cade, dal ponte radio:

```
R-SEDE(config)#ipv6 route 2001:db8:c5:20::/64 GigabitEthernet0/0/0 2001:db8:c5:f1::2
R-SEDE(config)#ipv6 route 2001:db8:c5:20::/64 GigabitEthernet0/0/1 2001:db8:c5:f2::2 5
```

L'interfaccia, con un next hop globale, non è obbligatoria: perché scriverla? Per la trappola di [37.6](L37_statiche_ipv4.md#l37_6). A fibra caduta, se un'altra route più larga contiene `…f1::2`, per esempio una per tutta la `2001:db8:c5::/48` verso un altro router, la principale può restare nella tabella. La default `::/0`, invece, di norma non crea questo problema: per impostazione predefinita IOS non la usa per cercare il next hop di una statica IPv6. Con l'interfaccia non devi pensarci: se G0/0/0 si spegne, la route esce di sicuro.

**Default con floating, sulla cantina.** La cantina è una rete terminale: tutto passa dalla sede. Qui il tecnico della cantina usa i link-local, e guarda bene il risultato:

```
R-CANTINA(config)#ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1
R-CANTINA(config)#ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1 5
```

Lo **stesso** next hop, `fe80::1`, in due route diverse: è R-SEDE sulla fibra e R-SEDE sul ponte radio. A distinguerle sono le interfacce. È il caso che rende evidente perché IOS le pretende.

Come in IPv4, la floating resta fuori dalla tabella finché la principale c'è:

```
R-CANTINA#show ipv6 route static
…
S   ::/0 [1/0]
     via FE80::1, GigabitEthernet0/0/0
```

Quando la fibra cade e G0/0/0 si spegne:

```
R-CANTINA#show ipv6 route static
…
S   ::/0 [5/0]
     via FE80::1, GigabitEthernet0/0/1
```

Valgono gli stessi limiti di L37: la floating scatta solo se la principale **esce dalla tabella**, quindi se l'interfaccia si spegne o nessuna riga porta più al next hop. E servono le floating **da tutte e due le parti**: se R-SEDE non avesse la sua, a fibra caduta non saprebbe più rispondere alla cantina.

**Route host `/128`.** Le telecamere della cantina mandano il video, senza sosta, al videoregistratore della sede, `2001:db8:c5:10::80`. Per lasciare la fibra libera al gestionale, il video deve passare dal ponte radio. Su R-CANTINA basta una route per quel solo indirizzo:

```
R-CANTINA(config)#ipv6 route 2001:db8:c5:10::80/128 GigabitEthernet0/0/1 2001:db8:c5:f2::1
```

La `/128` è il prefisso più lungo possibile e batte la default verso la fibra. E le risposte del videoregistratore alle telecamere? Se si vuole che anche loro passino dal ponte radio, serve su R-SEDE una `/128` per ciascuna telecamera, verso `2001:db8:c5:f2::2`. Altrimenti seguono la route di rete verso la fibra: andata e ritorno su strade diverse. Funziona, e il grosso del video resta comunque fuori dalla fibra, ma chi cerca un guasto deve saperlo.

> **All'esame · Come si riconosce una floating IPv6.** Nella configurazione: due `ipv6 route` con la **stessa destinazione** e un numero in fondo a una delle due. Nella tabella ne vedi una sola, con la sua distanza fra parentesi quadre. Se le due route hanno la **stessa** distanza, invece, entrano tutte e due e il router divide il traffico: non c'è più una riserva.

<a id="q-l38-04"></a>
**Ferma e prova · Q-L38-04** · *scelta singola*

Su R-CANTINA, dopo la caduta della fibra, a quale distanza amministrativa compare la default, e da quale interfaccia esce?

- **A.** `[1/0]`, da G0/0/0.
- **B.** `[5/0]`, da G0/0/1.
- **C.** `[1/0]`, da G0/0/1.
- **D.** `[5/0]`, da G0/0/0.

<details>
<summary>Riscontro</summary>

**Risposta corretta: B.**

- **A.** È la principale, che con G0/0/0 spenta esce dalla tabella.
- **B.** Corretta: entra la floating con la sua distanza, 5, verso il ponte radio.
- **C.** La distanza non si abbassa quando una route subentra: resta quella configurata.
- **D.** G0/0/0 è proprio l'interfaccia spenta.

</details>

<a id="cg-l38-01"></a>
**Caso guidato · CG-L38-01** · le route della sede

Completa la configurazione di **R-SEDE** della Cantina Moretti. La sede ha anche un router verso Internet, sulla LAN degli uffici, con indirizzo `2001:db8:c5:10::fe`.

1. Route verso la LAN della cantina dalla fibra, con next hop link-local: `ipv6 route 2001:db8:c5:20::/64 ________________ fe80::2`
2. La stessa, di riserva dal ponte radio: `ipv6 route 2001:db8:c5:20::/64 GigabitEthernet0/0/1 ________ ___`
3. Default verso Internet: `ipv6 route ____ ____________________`
4. Perché al punto 3 non serve l'interfaccia?

<details>
<summary>Riscontro</summary>

1. `GigabitEthernet0/0/0`
2. `fe80::2 5`
3. `ipv6 route ::/0 2001:db8:c5:10::fe`
4. Perché il next hop è un indirizzo **globale**: il router lo cerca nella tabella e trova da solo la rete connessa `2001:db8:c5:10::/64` su G0/0/2. L'interfaccia è obbligatoria solo con i link-local.

E il ritorno? Il router verso Internet dovrà sapere che la cantina sta dietro R-SEDE: una route verso `2001:db8:c5:20::/64` (o verso tutta la `2001:db8:c5::/48`) via `2001:db8:c5:10::1`.

</details>

---

<a id="l38_6"></a>
## 38.6 Verificare e diagnosticare

Gli strumenti sono quelli di L37, con il loro nome IPv6:

| Che cosa | Su IOS | Su Windows |
| --- | --- | --- |
| Tabella | `show ipv6 route`, `show ipv6 route static` | `route print -6` |
| Una destinazione | `show ipv6 route 2001:db8:4f2a:1060::20` | — |
| Vicini (l'«ARP» di IPv6) | `show ipv6 neighbors` | `netsh interface ipv6 show neighbors` |
| Prova | `ping 2001:db8:…` (anche con `source`) | `ping -6 …` |
| Percorso | `traceroute 2001:db8:…` | `tracert -6 …` |

<a id="t-l38-02"></a>
**Tabella 38.2 · T-L38-02** · i guasti tipici delle route statiche IPv6

| Sintomo | Causa probabile | Che cosa guardi |
| --- | --- | --- |
| Il router rifiuta la route | next hop link-local senza interfaccia | il messaggio d'errore |
| La route è nella configurazione ma non nella tabella | next hop globale scritto male, o interfaccia spenta | `show running-config`, `show ipv6 route static`, `show ipv6 interface brief` |
| I PC non hanno un indirizzo globale e il router non inoltra | manca `ipv6 unicast-routing` | `show running-config` |
| Il ping dal router funziona, dai PC no | manca la route di ritorno su un altro router | `ping … source …`, la tabella dell'altro router |
| Funziona IPv4 ma non IPv6 (o il contrario) | le route sono **separate**: una route IPv4 non vale per IPv6 | `show ip route` e `show ipv6 route` |

<a id="es-l38-01"></a>
**Esempio svolto · ES-L38-01** · lo zero che scappa

Il giorno dopo, Luca chiama: dopo una modifica fatta da un collega del tecnico, dalla carrozzeria IPv6 non va più, IPv4 sì.

**Passo 1. Dove si ferma?** Da R-CARROZZERIA, `ping 2001:db8:4f2a:1010::1` (il gateway dell'ufficio): `% No valid route for destination`. Il router stesso non ha una strada: il problema è **sul** router della carrozzeria, non oltre.

**Passo 2. La tabella.**

```
R-CARROZZERIA#show ipv6 route static
IPv6 Routing Table - default - 5 entries
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
       …
R-CARROZZERIA#
```

Nessuna riga `S`, e 5 voci invece di 6: la default non c'è.

**Passo 3. La configurazione.**

```
R-CARROZZERIA#show running-config | include ipv6 route
ipv6 route ::/0 2001:DB8:4F2A:10F::1
```

La route c'è, ma il next hop è `…10F::1`, non `…10F0::1`.

**Passo 4. Leggi l'indirizzo per intero.** Gli zeri che si possono omettere in un gruppo sono quelli **a sinistra** (L18). Quindi `10f` è `010f`, non `10f0`:

| Scritto | Per intero |
| --- | --- |
| `2001:db8:4f2a:10f::1` | `2001:0db8:4f2a:010f:0000:0000:0000:0001` |
| `2001:db8:4f2a:10f0::1` | `2001:0db8:4f2a:10f0:0000:0000:0000:0001` |

`…010f::1` non sta in nessuna rete connessa di R-CARROZZERIA: la ricerca ricorsiva fallisce e IOS lascia la route **fuori dalla tabella**. Non contare su un avviso: te ne accorgi confrontando la configurazione con la tabella. Il motivo lo puoi chiedere con `show ipv6 static detail`.

**Passo 5. Correggi.**

```
R-CARROZZERIA(config)#no ipv6 route ::/0 2001:db8:4f2a:10f::1
R-CARROZZERIA(config)#ipv6 route ::/0 2001:db8:4f2a:10f0::1
```

`show ipv6 route static` torna a mostrare `S ::/0 [1/0] via 2001:DB8:4F2A:10F0::1`, e Luca torna in IPv6.

**Il ragionamento in breve:** se la route è nella configurazione ma non nella tabella, il router non trova il next hop. Leggi il next hop per intero, gruppo per gruppo, e cerca la rete connessa che dovrebbe contenerlo.

---

<a id="l38_7"></a>
## 38.7 Laboratorio: IPv6 fra le sedi

<a id="a-l38-01"></a>
**Attività · A-L38-01** · le route IPv6 dell'officina in Packet Tracer

Apri il laboratorio di L37 completato (tutte le route IPv4 funzionano) e salvalo come `L38_statiche_ipv6.pkt`. Aggiungi `ipv6 unicast-routing` sui tre router e gli indirizzi IPv6 qui elencati, ma **nessuna route IPv6**:

- `R1-OFFICINA`: G0/0/0 solo link-local `fe80::2`; G0/0/1.10 `2001:db8:4f2a:1010::1/64`, `fe80::1`; G0/0/2 `2001:db8:4f2a:10f0::1/64`, `fe80::1`;
- `SCATOLETTA`: G0/0/0 solo link-local `fe80::1`; G0/0/1 `2001:db8:80::1/64` verso `SRV-FORNITORE` `2001:db8:80::80` (il «sito di prova» del tecnico);
- `R-CARROZZERIA`: come in 38.3;
- `PC-MARTA` `2001:db8:4f2a:1010::175/64` e `PC-LUCA` `2001:db8:4f2a:1060::20/64`, con gateway `fe80::1` (nel laboratorio gli indirizzi sono fissi).

1. Su ogni router `show ipv6 interface brief`: G0/0/0 di R1 e della scatoletta mostrano solo un indirizzo `FE80::`.
2. Da `PC-MARTA`, `ping 2001:db8:80::80`. Annota il messaggio.
3. Su R1 scrivi `ipv6 route ::/0 fe80::1` e leggi la risposta. Poi scrivi la forma giusta. Verifica con `show ipv6 route`.
4. Da `PC-MARTA` riprova. Poi, come il provider, sulla `SCATOLETTA`: `ipv6 route 2001:db8:4f2a:1000::/56 GigabitEthernet0/0/0 fe80::2`. Riprova ancora. Se il tuo Packet Tracer rifiuta la forma con interfaccia e link-local, usa il **piano B** scritto dopo i passi.
5. Su R1 la route di rete verso la carrozzeria con next hop globale; su R-CARROZZERIA la default con next hop globale. Da `PC-MARTA`: `ping` e `tracert` verso `2001:db8:4f2a:1060::20`.
6. Da `PC-LUCA`, `ping 2001:db8:80::80`.
7. Esperimento: su R-CARROZZERIA sostituisci la default con la versione link-local (`no ipv6 route …`, poi `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1`). Verifica che tutto funzioni ancora. Poi riproduci l'errore di ES-L38-01 e osserva la tabella. Questo passo è facoltativo: se la forma link-local non è accettata, lascia la default globale.

**Piano B: il transito con indirizzi globali.** Serve solo se ai passi 3 e 4 la route con il link-local viene rifiutata, o se è in tabella ma il ping non passa. Dai al transito il prefisso `2001:db8:4f2a::/64`, lo stesso che la rete vera userà più avanti (L45):

```
R1-OFFICINA(config)#interface GigabitEthernet0/0/0
R1-OFFICINA(config-if)#ipv6 address 2001:db8:4f2a::2/64
R1-OFFICINA(config-if)#exit
R1-OFFICINA(config)#ipv6 route ::/0 2001:db8:4f2a::1
```

```
SCATOLETTA(config)#interface GigabitEthernet0/0/0
SCATOLETTA(config-if)#ipv6 address 2001:db8:4f2a::1/64
SCATOLETTA(config-if)#exit
SCATOLETTA(config)#ipv6 route 2001:db8:4f2a:1000::/56 2001:db8:4f2a::2
```

Se avevi già scritto le route con il link-local, toglile con `no ipv6 route …`. Il resto dell'attività non cambia.

<details>
<summary>Che cosa aspettarsi</summary>

2. Un messaggio di destinazione non raggiungibile da `2001:db8:4f2a:1010::1`, oppure il timeout, a seconda della versione di Packet Tracer: R1 non ha una default IPv6.
3. Il primo comando è rifiutato con un messaggio che chiede l'interfaccia (il testo può differire da quello di IOS). Con l'interfaccia, la tabella mostra `S ::/0 [1/0]` e sotto `via FE80::1, GigabitEthernet0/0/0`. Con il piano B, sotto c'è `via 2001:DB8:4F2A::1`.
4. Prima della route sulla scatoletta: `Request timed out.`. È la route di ritorno, di nuovo. Dopo: risposte.
5. `ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2` su R1, `ipv6 route ::/0 2001:db8:4f2a:10f0::1` su R-CARROZZERIA. Il `tracert` mostra tre salti: `…1010::1`, `…10f0::2`, `…1060::20`.
6. Risponde: la route `/56` della scatoletta copre anche `…1060::/64`.
7. Con il link-local funziona tutto come prima. Con il next hop `…10f::1` la default sparisce da `show ipv6 route`, pur restando nella configurazione.

Se la tua versione di Packet Tracer non accetta `show ipv6 route static`, usa `show ipv6 route` e cerca le righe `S`.

</details>

<a id="a-l38-02"></a>
**Attività · A-L38-02** · variante senza istruzioni: la cantina

Costruisci in Packet Tracer la Cantina Moretti di 38.5: due ISR4331 collegati da due cavi (la «fibra» e il «ponte radio»), un PC in ogni LAN. Le due LAN stanno sulle G0/0/2, che sono alloggiamenti SFP: monta in ciascun router un modulo GLC-T a router spento, come in [A-L35-02](L35_primo_router.md#a-l35-02). Configura indirizzi e route con next hop **globali**, senza interfaccia, e le floating da tutte e due le parti. Su `R-SEDE` non mettere nessuna default: qui Internet non c'è.

**Obiettivo:** i due PC si parlano in IPv6; se stacchi il cavo della fibra si parlano ancora, attraverso il ponte radio; quando lo riattacchi, il traffico torna sulla fibra. Ogni stato si verifica con `show ipv6 route static` e `tracert` verso l'indirizzo IPv6 dell'altro PC. Come gateway dei PC usa l'indirizzo globale del loro router, `…:10::1` o `…:20::1`.

**Variante facoltativa.** Quando tutto funziona, salva una copia e riscrivi le quattro route con next hop **link-local**, come fa il tecnico della cantina in 38.5. Prima di provare rispondi: che cosa serve in più in ogni comando, e perché?

<details>
<summary>Che cosa aspettarsi</summary>

- `ipv6 unicast-routing` sui due router, e su ogni interfaccia l'indirizzo globale e il link-local della tabella di 38.5.
- `R-SEDE`: `ipv6 route 2001:db8:c5:20::/64 2001:db8:c5:f1::2` e `ipv6 route 2001:db8:c5:20::/64 2001:db8:c5:f2::2 5`.
- `R-CANTINA`: `ipv6 route ::/0 2001:db8:c5:f1::1` e `ipv6 route ::/0 2001:db8:c5:f2::1 5`.
- Perché qui basta il next hop, mentre in 38.5 su `R-SEDE` c'era anche l'interfaccia? Perché nel laboratorio, caduta la fibra, nessuna riga della tabella contiene più `…f1::2`, e la route principale esce. Su IOS, per impostazione predefinita, uscirebbe anche con una default `::/0`, che non viene usata per cercare il next hop di una statica IPv6. La forma con interfaccia e next hop resta la più sicura: funziona anche se un'altra route più larga contiene il next hop.
- Il `tracert` dal PC della cantina al PC degli uffici mostra `2001:db8:c5:20::1`, poi il router della sede con l'indirizzo dell'interfaccia da cui ha ricevuto il pacchetto (`2001:db8:c5:f1::1` con la fibra, `2001:db8:c5:f2::1` con il ponte radio), poi il PC.
- **Variante link-local.** Serve l'interfaccia, perché `fe80::2` da solo non dice su quale cavo cercare. Su `R-SEDE`: `ipv6 route 2001:db8:c5:20::/64 GigabitEthernet0/0/0 fe80::2` e `ipv6 route 2001:db8:c5:20::/64 GigabitEthernet0/0/1 fe80::2 5`; su `R-CANTINA`: `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1` e `ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1 5`. Il risultato è lo stesso. Se Packet Tracer rifiuta questi comandi, non hai sbagliato: su IOS sono giusti; torna al file con i next hop globali.
- Se dimentichi la floating su R-SEDE, a fibra staccata i pacchetti della cantina arrivano alla sede, ma le risposte non hanno più strada: R-SEDE non ha nessuna route verso `2001:db8:c5:20::/64`.

</details>

<a id="ct-l38-01"></a>
**Caso tuo · CT-L38-01** · l'agenzia in IPv6

L'agenzia immobiliare Neri di CT-L37-01 attiva IPv6. Il prefisso dell'agenzia è `2001:db8:a9::/48`.

| Router | Interfaccia | Indirizzi IPv6 | Verso |
| --- | --- | --- | --- |
| `R-SEDE` | G0/0/0 | solo link-local `fe80::2` | router del provider, link-local `fe80::1` |
| `R-SEDE` | G0/0/1 | `2001:db8:a9:1::1/64` | LAN della sede |
| `R-SEDE` | G0/0/2 | `2001:db8:a9:ff::1/64`, `fe80::1` | collegamento con la filiale |
| `R-FILIALE` | G0/0/0 | `2001:db8:a9:ff::2/64`, `fe80::2` | collegamento con la sede |
| `R-FILIALE` | G0/0/1 | `2001:db8:a9:2::1/64` | LAN della filiale |

Scrivi:

1. le route statiche IPv6 di `R-SEDE` (Internet e filiale);
2. la route statica IPv6 di `R-FILIALE`, in due versioni: con next hop globale e con next hop link-local;
3. quale route deve aggiungere il provider, e verso quale next hop.

<details>
<summary>Soluzione</summary>

1. `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1` (sul collegamento col provider c'è solo il link-local: l'interfaccia è obbligatoria) e `ipv6 route 2001:db8:a9:2::/64 2001:db8:a9:ff::2` (oppure `ipv6 route 2001:db8:a9:2::/64 GigabitEthernet0/0/2 fe80::2`).
2. Globale: `ipv6 route ::/0 2001:db8:a9:ff::1`. Link-local: `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1`.
3. Sul router del provider: `2001:db8:a9::/48` verso `fe80::2` (R-SEDE), sulla sua interfaccia verso l'agenzia. Una sola riga copre sede, filiale e collegamento.

**Criterio di riuscita:** ogni next hop link-local ha la sua interfaccia; ogni strada di andata ha la sua strada di ritorno; i prefissi sono scritti con la barra.

</details>

---

<a id="l38_8"></a>
## 38.8 Spiegalo con parole tue

<a id="e-l38-01"></a>
**Spiegalo con parole tue · E-L38-01** · *risposta aperta*

Il cugino di Marta, che ha letto qualcosa su IPv6, sostiene: «Quegli indirizzi `fe80` sono indirizzi finti, servono solo dentro una stanza. Un router serio deve usare indirizzi veri». Rispondigli in 5–7 righe: a che cosa serve un link-local come next hop, e perché nel comando serve anche l'interfaccia.

<details>
<summary>Criteri e risposta d'esempio</summary>

**Una buona risposta:**

- spiega che per consegnare un pacchetto al router vicino basta raggiungerlo sul collegamento, e il link-local serve esattamente a questo;
- dice che l'indirizzo del next hop non viaggia nel pacchetto: serve solo a trovare il MAC del vicino;
- spiega che lo stesso link-local può ripetersi su collegamenti diversi, quindi serve dire su quale (l'interfaccia).

**Esempio:** «Non sono finti: valgono solo sul cavo, ed è proprio quello che serve fra due router vicini. Per passare un pacchetto al router accanto non devo poterlo chiamare da tutto il mondo: devo solo trovarlo su quel cavo e sapere il suo MAC. L'indirizzo del vicino, poi, non viene scritto nel pacchetto, che conserva mittente e destinatario veri. Siccome però lo stesso `fe80::1` può esistere su più cavi, il router vuole sapere anche da quale porta uscire. È come dire "il civico 1": devi dire anche la via.»

</details>

---

<a id="l38_r2"></a>
## Riepilogo

- `ipv6 route <prefisso>/<lunghezza> {next hop | interfaccia | interfaccia next hop} [distanza]`. Distanza predefinita **1**. Senza `ipv6 unicast-routing` il router non inoltra IPv6 e non manda gli RA.
- **Default** `::/0`; **host** `/128`; **di rete** un prefisso, di solito `/64`; **floating** con una distanza più alta, fuori dalla tabella finché la principale c'è.
- Next hop **globale**: route ricorsiva, il router cerca il next hop nella tabella. Next hop **link-local**: l'**interfaccia è obbligatoria**, perché lo stesso link-local può esistere su più collegamenti.
- Un collegamento fra router può funzionare con i **soli link-local**: il next hop serve a trovare il MAC del vicino con Neighbor Discovery.
- `show ipv6 route`: due righe per route, indirizzi in maiuscolo, niente `Gateway of last resort`, nessuna riga per i link-local.
- Una route con un next hop globale che non si trova resta nella configurazione e **non** entra nella tabella: confronta le due. Leggi gli indirizzi per intero: gli zeri omessi sono quelli a sinistra.
- Le route IPv4 e IPv6 sono **indipendenti**: ognuna ha bisogno delle sue, andata e ritorno.
- Officina: R1 `::/0` via `fe80::1` su G0/0/0 e `…1060::/64` via `…10f0::2`; R-CARROZZERIA `::/0` via `…10f0::1`; la scatoletta (provider) `2001:db8:4f2a:1000::/56` via `fe80::2`.

---

<a id="l38_v"></a>
## 38.9 Verifica della lezione

Dodici domande; quattro, segnate «ripasso», tornano su L37, L19, L18 e L21. Annota la sicurezza, poi controlla nel paragrafo 38.10.

<a id="v-l38-01"></a>
### V-L38-01 · scelta singola

Quale comando crea su R1 la default IPv6 verso la scatoletta, che sul transito ha solo il link-local `fe80::1`?

- **A.** `ipv6 route ::/0 fe80::1`
- **B.** `ip route ::/0 GigabitEthernet0/0/0 fe80::1`
- **C.** `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1`
- **D.** `ipv6 route ::/128 GigabitEthernet0/0/0 fe80::1`

<a id="v-l38-02"></a>
### V-L38-02 · lettura di un output

```
S   ::/0 [1/0]
     via FE80::1, GigabitEthernet0/0/0
```

Quale affermazione è corretta?

- **A.** È una route completamente specificata: il router non fa ricerche ricorsive.
- **B.** È una route floating con distanza 0.
- **C.** È una route connessa verso un vicino link-local.
- **D.** È una route host verso `FE80::1`.

<a id="v-l38-03"></a>
### V-L38-03 · vero o falso, con motivazione

«Per usare come next hop il link-local di un router vicino, quel router deve avere anche un indirizzo globale sul collegamento.»

<a id="v-l38-04"></a>
### V-L38-04 · scenario

Su un router nuovo, il tecnico configura gli indirizzi IPv6 su tutte le interfacce e le route statiche, ma dimentica `ipv6 unicast-routing`. Che cosa noti sui PC delle LAN, e che cosa succede ai loro pacchetti IPv6 verso le altre reti?

<a id="v-l38-05"></a>
### V-L38-05 · calcolo

Scrivi su R1 una route host verso il PC di Luca, `2001:db8:4f2a:1060::20`, con next hop il link-local di R-CARROZZERIA sul collegamento. Serve davvero?

<a id="v-l38-06"></a>
### V-L38-06 · trova l'errore

Su R-CANTINA c'è:

```
ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1
ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1
```

Il ponte radio doveva essere solo la riserva, ma dal monitoraggio si vede che una parte del traffico ci passa sempre, anche con la fibra attiva. Trova l'errore e correggilo.

<a id="v-l38-07"></a>
### V-L38-07 · riordino

R1 riceve un pacchetto per `2001:db8:4f2a:1060::20` e usa la route `ipv6 route 2001:db8:4f2a:1060::/64 GigabitEthernet0/0/2 fe80::2`. Nella sua tabella dei vicini non c'è ancora `fe80::2`. Metti in ordine.

- **A.** R1 manda il frame da G0/0/2 con il MAC di R-CARROZZERIA come destinazione.
- **B.** R-CARROZZERIA risponde con una Neighbor Advertisement che contiene il suo MAC.
- **C.** R1 cerca la destinazione nella tabella e trova la route verso `fe80::2` su G0/0/2.
- **D.** R1 manda su G0/0/2 una Neighbor Solicitation per `fe80::2`.

<a id="v-l38-08"></a>
### V-L38-08 · ripasso L37 · scenario

Dal PC di Marta il PC di Luca risponde in IPv6 ma non in IPv4. Su R1 ci sono sia `ip route 192.168.10.128 255.255.255.224 192.168.10.242` sia la route IPv6 verso `…1060::/64`. Che cosa controlli per prima, e dove?

<a id="v-l38-09"></a>
### V-L38-09 · ripasso L19 · calcolo

Il provider ha delegato all'officina `2001:db8:4f2a:1000::/56`. Quante reti `/64` contiene? Fra `2001:db8:4f2a:10f0::/64` e `2001:db8:4f2a:1100::/64`, quale è coperta dalla route `/56` della scatoletta?

<a id="v-l38-10"></a>
### V-L38-10 · ripasso L18 · scelta singola

Qual è la forma estesa di `2001:db8:4f2a:10f::1`?

- **A.** `2001:0db8:4f2a:10f0:0000:0000:0000:0001`
- **B.** `2001:0db8:4f2a:010f:0000:0000:0000:0001`
- **C.** `2001:db80:4f2a:010f:0000:0000:0000:0001`
- **D.** `2001:0db8:4f2a:010f:0001:0000:0000:0000`

<a id="v-l38-11"></a>
### V-L38-11 · ripasso L21 · scelta singola

Quale messaggio di Neighbor Discovery usa un router per chiedere il MAC di un vicino IPv6?

- **A.** Router Solicitation.
- **B.** Router Advertisement.
- **C.** ARP Request.
- **D.** Neighbor Solicitation.

<a id="v-l38-12"></a>
### V-L38-12 · risposta aperta

Per la default di R-CARROZZERIA, il tecnico ha scelto il next hop globale. Dai un vantaggio di questa scelta e un vantaggio della scelta link-local. Perché, invece, verso la scatoletta la scelta non c'era?

---

<a id="l38_s"></a>
## 38.10 Soluzioni ragionate

<a id="s-v-l38-01"></a>
### Soluzione V-L38-01

**Risposta corretta: C.**

- **A.** Next hop link-local senza interfaccia: IOS rifiuta il comando.
- **B.** `ip route` è il comando IPv4.
- **C.** Corretta: interfaccia di uscita e link-local del vicino.
- **D.** `::/128` è una route host verso l'indirizzo non specificato, non la default `::/0`.

Rileggi [38.4](#l38_4).

<a id="s-v-l38-02"></a>
### Soluzione V-L38-02

**Risposta corretta: A.**

- **A.** Corretta: interfaccia e next hop insieme; il router deve solo trovare il MAC di `FE80::1` su G0/0/0.
- **B.** `[1/0]` è distanza 1, metrica 0: è la route principale, non una floating.
- **C.** La lettera è `S`: statica.
- **D.** La destinazione è `::/0`, tutte; `FE80::1` è il next hop.

Rileggi [38.4](#l38_4).

<a id="s-v-l38-03"></a>
### Soluzione V-L38-03

**Falso.** Al router serve solo trovare il MAC del vicino sul collegamento, e Neighbor Discovery funziona con il link-local. Il transito fra R1 e la scatoletta ha **solo** link-local. Rileggi [38.4](#l38_4).

<a id="s-v-l38-04"></a>
### Soluzione V-L38-04

Senza `ipv6 unicast-routing` il router **non manda gli annunci RA**: i PC che usano SLAAC non ricevono il prefisso né il gateway, e restano con il solo link-local (o con il solo IPv4). Anche un PC con indirizzo e gateway IPv6 scritti a mano non va lontano: il router **non inoltra** i pacchetti IPv6 degli altri, anche se le route sono configurate. Il router stesso, però, risponde ai ping verso i suoi indirizzi: ecco perché il guasto può sfuggire. Rileggi [38.2](#l38_2).

<a id="s-v-l38-05"></a>
### Soluzione V-L38-05

`ipv6 route 2001:db8:4f2a:1060::20/128 GigabitEthernet0/0/2 fe80::2`. **Non serve:** la route di rete verso `…1060::/64` porta già lì il PC di Luca, per la stessa strada. Una `/128` ha senso quando un singolo indirizzo deve seguire una strada **diversa**, come il videoregistratore della cantina. Rileggi [38.5](#l38_5).

<a id="s-v-l38-06"></a>
### Soluzione V-L38-06

Manca la **distanza** sulla seconda route. Con la stessa distanza (1) le due route entrano tutte e due nella tabella e il router divide il traffico fra fibra e ponte radio. Correzione:

```
no ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1
ipv6 route ::/0 GigabitEthernet0/0/1 fe80::1 5
```

Rileggi [38.5](#l38_5).

<a id="s-v-l38-07"></a>
### Soluzione V-L38-07

**Ordine corretto: C, D, B, A.** Prima la route, poi Neighbor Discovery per il MAC del next hop (domanda e risposta), infine il frame. Il pacchetto dentro il frame conserva la destinazione `…1060::20`. Rileggi [38.4](#l38_4).

<a id="s-v-l38-08"></a>
### Soluzione V-L38-08

Le route IPv4 e IPv6 sono indipendenti: che IPv6 funzioni non dice niente di IPv4. Su R1 l'andata IPv4 c'è; il primo sospetto è il **ritorno IPv4**: su **R-CARROZZERIA** controlla `show ip route` e cerca la default `0.0.0.0/0` via `192.168.10.241`. Una prova rapida da R1: `ping 192.168.10.130 source GigabitEthernet0/0/1.10`. Rileggi [37.4 in L37](L37_statiche_ipv4.md#l37_4) e ES-L37-01.

<a id="s-v-l38-09"></a>
### Soluzione V-L38-09

Da `/56` a `/64` ci sono 8 bit: **2⁸ = 256** reti `/64`, da `…1000::/64` a `…10ff::/64`. `…10f0::/64` è coperta; `…1100::/64` **no**, perché il gruppo `1100` è fuori dall'intervallo `1000`–`10ff`. Rileggi [19.2 in L19](L19_ipv6_prefissi.md#l19_2).

<a id="s-v-l38-10"></a>
### Soluzione V-L38-10

**Risposta corretta: B.**

- **A.** Gli zeri omessi in un gruppo sono quelli **a sinistra**: `10f` diventa `010f`, non `10f0`.
- **B.** Corretta.
- **C.** Il secondo gruppo `db8` diventa `0db8`, non `db80`: stesso errore di A.
- **D.** I `::` sostituiscono i gruppi di zeri **dove si trovano**, cioè prima dell'ultimo gruppo `1`.

Rileggi [18.3 in L18](L18_ipv6.md#l18_3) ed ES-L38-01.

<a id="s-v-l38-11"></a>
### Soluzione V-L38-11

**Risposta corretta: D.**

- **A.** La Router Solicitation la manda un host per chiedere gli annunci dei router.
- **B.** Il Router Advertisement è l'annuncio del router con prefisso e gateway.
- **C.** In IPv6 ARP non esiste.
- **D.** Corretta: la Neighbor Solicitation chiede il MAC; risponde una Neighbor Advertisement.

Rileggi [21.6 in L21](L21_icmp_ping_traceroute.md#l21_6).

<a id="s-v-l38-12"></a>
### Soluzione V-L38-12

**Globale:** comando più corto e leggibile, e il next hop si può raggiungere con un ping anche da lontano. **Link-local:** resta valido anche se il prefisso del collegamento cambia, e non richiede indirizzi globali sul collegamento. Verso la scatoletta la scelta non c'era perché sul transito c'è **solo** il link-local: l'unica forma possibile è interfaccia più `fe80::1`. Rileggi [38.4](#l38_4).

---

<a id="l38_k"></a>
## 38.11 Carte da ripasso

| ID | Domanda | Risposta |
| --- | --- | --- |
| K-L38-01 | Sintassi della route statica IPv6? | `ipv6 route <prefisso>/<lunghezza> {next hop \| interfaccia \| interfaccia next hop} [distanza]` |
| K-L38-02 | Default IPv6? Host IPv6? | `::/0`; `/128` |
| K-L38-03 | Che cosa serve perché un router inoltri IPv6? | `ipv6 unicast-routing` |
| K-L38-04 | Next hop link-local: che cosa è obbligatorio? | L'interfaccia di uscita |
| K-L38-05 | Perché? | Lo stesso link-local può esistere su più collegamenti |
| K-L38-06 | Ricorsiva, direttamente collegata, completamente specificata? | Solo next hop; solo interfaccia; interfaccia e next hop |
| K-L38-07 | `show ipv6 route` rispetto a IPv4? | Due righe per route, maiuscolo, niente `Gateway of last resort` |
| K-L38-08 | Route in configurazione ma non in tabella? | Nessuna riga porta al next hop (scritto male?) o interfaccia spenta |
| K-L38-09 | Floating IPv6? | Stessa destinazione, distanza più alta in fondo al comando |

---

<a id="l38_f"></a>
## Fonti della lezione

- Cisco, *IP Routing Configuration Guide, Cisco IOS XE 17.x*, capitolo *IPv6 Routing: Static Routing* (route ricorsive, direttamente collegate, completamente specificate, floating) e *Cisco IOS IPv6 Command Reference* (`ipv6 route`, `show ipv6 route`, `ipv6 unicast-routing`).
- Cisco, *Implementing Static Routes for IPv6* (IOS 12.2SR; `show ipv6 static detail` e il motivo per cui una route non è valida): <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/12-2sr/ipv6-12-2sr-book/ip6-stat-routes.html>.
- Cisco, *Local Host Routes Installed in the Routing Table on Cisco IOS and Cisco IOS-XR*, documento 116264 (formato di `show ipv6 route`: righe `C`, `L` e `FF00::/8`): <https://www.cisco.com/c/en/us/support/docs/ip/ip-routing/116264-technote-ios-00.html>.
- R. Hinden, S. Deering, *IP Version 6 Addressing Architecture*, RFC 4291, 2006 (link-local, notazione).
- S. Kawamura, M. Kawashima, *A Recommendation for IPv6 Address Text Representation*, RFC 5952, 2010 (zeri a sinistra, `::`).
- T. Narten e altri, *Neighbor Discovery for IP version 6*, RFC 4861, 2007.
- M. Behringer, E. Vyncke, *Using Only Link-Local Addressing inside an IPv6 Network*, RFC 7404, 2014 (collegamenti fra router con soli link-local: vantaggi e limiti).
- Cisco Networking Academy, attività *Packet Tracer* 15.6.1 *Configure IPv4 and IPv6 Static and Default Routes* (default e floating IPv6 con next hop globale): <https://www.netacad.com/authoring-resources/courses/ff9e491c-49be-4734-803e-a79e6e83dab1/b5144120-5c0a-5da7-85ce-7ead5cb5284e/en-US/assets/15.6.1-packet-tracer---configure-ipv4-and-ipv6-static-and-default-routes.pdf_en-US_e72529fa-40de-4e2d-ab98-28f857b63a76.pdf>; 6.2.4.4 *Configuring IPv6 Static and Default Routes*, copia dell'Università tecnica di Sofia: <https://cisco.tu-sofia.bg/wp-content/uploads/courses/CCNA2/course/files/6.2.4.4%20Packet%20Tracer%20-%20Configuring%20IPv6%20Static%20and%20Default%20Routes%20Instructions.pdf>.
- Cisco Packet Tracer: route con next hop link-local; supporto di `show ipv6 route static`, testo del messaggio per il next hop link-local senza interfaccia (versione da verificare).
- Cisco, programma ufficiale dell'esame 200-301 v2.0: obiettivo 3.2.

La Cantina Moretti e l'agenzia immobiliare Neri sono casi **inventati**. `2001:db8:80::80` è un indirizzo di documentazione usato come «sito di prova». Il testo esatto dei messaggi di IOS e di Windows può variare fra versioni.

---

[← Lezione 37 · Route statiche IPv4](L37_statiche_ipv4.md) · [Indice](../README.md#indice) · [Lezione 39 · OSPF: come i router si parlano →](L39_ospf.md)
