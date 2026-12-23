<a id="e"></a>

# Appendice E · Dal sintomo alla causa

Qui entri da **quello che vedi**: «il PC ha 169.254…», «il trunk è su ma una VLAN non passa». I sintomi sono ordinati come la scaletta di [23.6](../lezioni/L23_client.md#l23_6) e il metodo di [65.2](../lezioni/L65_troubleshooting.md#l65_2): **dal client verso la rete**, dal computer al cavo, dallo switch al router, fino ai servizi. Per ogni sintomo trovi il primo controllo da fare, un comando che lo esegue, le cause possibili in ordine di probabilità e la sezione dove il caso è spiegato (**43.7** è la lezione 43, sezione 7).

I sintomi sono 94. Un consiglio che vale per tutti: cambia **una** cosa alla volta e verifica, e non riavviare per primo, perché un riavvio cancella log e contatori, cioè le prove ([65.2](../lezioni/L65_troubleshooting.md#l65_2)). I comandi da PC sono di Windows, salvo dove è indicato; gli equivalenti per macOS e Linux sono in [23.5](../lezioni/L23_client.md#l23_5) e [52.3](../lezioni/L52_client_non_connessi.md#l52_3). Per la sintassi dei comandi IOS usa l'[Appendice C](C_comandi.md#c).

**Le parti:** [Sul computer](#e_client) · [Wi-Fi](#e_wifi) · [Cavo, porta e switch](#e_porta) · [VLAN, trunk, Spanning Tree, EtherChannel](#e_vlan) · [Sicurezza di livello 2](#e_l2sic) · [Indirizzi e routing](#e_ip) · [OSPF e gateway ridondante](#e_ospf) · [DHCP, DNS, NAT e ACL](#e_servizi) · [Accesso, log, ora, backup](#e_gestione) · [VPN, tunnel e argomenti oltre l'esame](#e_oltre)

<a id="e_client"></a>

## Sul computer

**1. «Non va niente»: non sai nemmeno da dove cominciare**

- Primo controllo: Definisci il problema: a chi, da quando, sempre o a tratti, e che cosa **funziona**. Poi scegli una strada (dal basso, dall'alto o dal mezzo, con un ping).
- Comando: `ipconfig /all`
- Cause possibili: troppi sospetti insieme: serve un metodo, una prova alla volta.
- Dove studiarlo: [65.2](../lezioni/L65_troubleshooting.md#l65_2), [65.3](../lezioni/L65_troubleshooting.md#l65_3), [23.6](../lezioni/L23_client.md#l23_6)

**2. Il PC ha un indirizzo `169.254.x.x`**

- Primo controllo: Il client non ha ricevuto risposta dal DHCP: guarda prima la porta e la sua VLAN, poi il server.
- Comando: `ipconfig /all`
- Cause possibili: porta nella VLAN sbagliata; contatto difettoso nel cavo; DHCP fermo o senza indirizzi liberi; relay (`ip helper-address`) mancante; snooping che scarta le risposte.
- Dove studiarlo: [14.4](../lezioni/L14_indirizzi_speciali.md#l14_4), [52.2](../lezioni/L52_client_non_connessi.md#l52_2), [52.4](../lezioni/L52_client_non_connessi.md#l52_4), [43.6](../lezioni/L43_dhcpv4.md#l43_6)

**3. Su Linux il PC non ha nessun indirizzo IPv4**

- Primo controllo: È lo stesso caso del `169.254`: Linux spesso non si assegna l'indirizzo di ripiego.
- Comando: `ip addr`
- Cause possibili: come sopra: VLAN della porta, DHCP fermo o pieno.
- Dove studiarlo: [52.2](../lezioni/L52_client_non_connessi.md#l52_2), [23.4](../lezioni/L23_client.md#l23_4)

**4. Windows avvisa di un conflitto di indirizzi, o l'indirizzo è «Duplicato»**

- Primo controllo: Un altro dispositivo usa lo stesso indirizzo: cerca chi ha quel MAC.
- Comando: `arp -a`
- Cause possibili: indirizzo statico dentro l'intervallo del DHCP; due indirizzi fissi uguali.
- Dove studiarlo: [23.6](../lezioni/L23_client.md#l23_6), [20.6](../lezioni/L20_arp.md#l20_6), [23.2](../lezioni/L23_client.md#l23_2)

**5. Il PC parla con i vicini ma non esce dalla sua rete**

- Primo controllo: Controlla il gateway: deve essere un indirizzo della **sua** rete, e rispondere al ping.
- Comando: `ipconfig`, poi `ping` all'indirizzo del gateway
- Cause possibili: gateway sbagliato o mancante; maschera sbagliata; gateway spento.
- Dove studiarlo: [23.6](../lezioni/L23_client.md#l23_6), [13.5](../lezioni/L13_ipv4.md#l13_5)

**6. Il PC raggiunge solo una parte delle macchine della sua rete**

- Primo controllo: Confronta la maschera del PC con quella giusta della rete.
- Comando: `ipconfig`
- Cause possibili: maschera sbagliata: il PC crede lontane le macchine vicine, o vicine quelle lontane.
- Dove studiarlo: [23.6](../lezioni/L23_client.md#l23_6), [15.3](../lezioni/L15_subnetting_1.md#l15_3)

**7. I ping agli indirizzi vanno, i nomi no**

- Primo controllo: È il DNS: guarda quale server usa il client e se risponde.
- Comando: `nslookup www.officinarossi.example`
- Cause possibili: server DNS sbagliato o irraggiungibile; DNS scritto a mano che scavalca quello del DHCP.
- Dove studiarlo: [21.3](../lezioni/L21_icmp_ping_traceroute.md#l21_3), [44.6](../lezioni/L44_dns.md#l44_6), [52.2](../lezioni/L52_client_non_connessi.md#l52_2)

**8. `Impossibile trovare l'host …` al ping**

- Primo controllo: Il nome non è stato tradotto in un indirizzo, quindi il ping verso la destinazione non è ancora partito.
- Comando: `nslookup www.officinarossi.example`
- Cause possibili: DNS sbagliato, spento o irraggiungibile; nome scritto male.
- Dove studiarlo: [21.3](../lezioni/L21_icmp_ping_traceroute.md#l21_3), [44.6](../lezioni/L44_dns.md#l44_6)

**9. Il Mac non apre i siti, il telefono sulla stessa rete sì**

- Primo controllo: Confronta i DNS dei due: il telefono prende tutto dal DHCP.
- Comando: `networksetup -getdnsservers Wi-Fi`
- Cause possibili: DNS impostato a mano sul Mac, valido in un'altra rete.
- Dove studiarlo: [65.8](../lezioni/L65_troubleshooting.md#l65_8), [23.5](../lezioni/L23_client.md#l23_5)

**10. Il gateway o il DNS ricevuti non sono quelli della tua rete**

- Primo controllo: Leggi la riga «Server DHCP»: è quello giusto?
- Comando: `ipconfig /all`
- Cause possibili: server DHCP abusivo, per esempio un router di casa collegato per una porta LAN; pool configurato male; porta nella VLAN di un'altra rete.
- Dove studiarlo: [58.2](../lezioni/L58_snooping_dai.md#l58_2), [58.3](../lezioni/L58_snooping_dai.md#l58_3), [52.2](../lezioni/L52_client_non_connessi.md#l52_2)

**11. I ping vanno, il sito no**

- Primo controllo: Guarda l'apertura TCP in una cattura: se c'è risposta, il problema sta sopra la rete.
- Comando: in Wireshark, il filtro `tcp.flags.syn == 1 || tcp.flags.reset == 1` (mostra i SYN, le risposte SYN-ACK e i rifiuti RST)
- Cause possibili: porta chiusa o firewall che rifiuta (`RST`); pacchetti scartati da un'ACL o lungo la strada (SYN ripetuti, spesso con un ICMP «destinazione irraggiungibile» se a scartare è l'ACL di un router Cisco); applicazione, certificato o credenziali (apertura riuscita).
- Dove studiarlo: [65.6](../lezioni/L65_troubleshooting.md#l65_6)

**12. `Richiesta scaduta.` al ping**

- Primo controllo: Nessuna risposta: prova prima il gateway, poi sempre più lontano, e trova il primo punto che non risponde.
- Comando: `ping 192.168.10.161` (il tuo gateway), poi `ping 1.1.1.1`
- Cause possibili: destinazione spenta; strada interrotta; ritorno mancante; ICMP bloccato da un firewall.
- Dove studiarlo: [21.3](../lezioni/L21_icmp_ping_traceroute.md#l21_3), [2.5](../lezioni/L02_il_tuo_laboratorio.md#l02_5)

**13. `Host di destinazione non raggiungibile` al ping**

- Primo controllo: Guarda **chi** risponde: il tuo PC o un router.
- Comando: `ping 203.0.113.120` (leggi «Risposta da …»)
- Cause possibili: risponde il PC: di solito nessuno ha risposto al suo ARP (quello della destinazione, se la destinazione è nella tua rete; quello del gateway, se la destinazione è fuori); risponde un router: non riesce a raggiungere la destinazione, di solito perché non ha una strada.
- Dove studiarlo: [21.3](../lezioni/L21_icmp_ping_traceroute.md#l21_3)

**14. Il `tracert` si ferma con una fila di asterischi**

- Primo controllo: L'ultimo router che risponde è l'ultimo tratto sano: guarda il successivo e il ritorno.
- Comando: `tracert 203.0.113.120`
- Cause possibili: il router dopo l'ultimo che risponde è spento o non ha la route di ritorno verso di te; un filtro lungo la strada; router o destinazione che non rispondono per scelta. Se a un router manca la route di andata, di solito lo dice lui: leggi un messaggio di destinazione non raggiungibile, non asterischi.
- Dove studiarlo: [21.4](../lezioni/L21_icmp_ping_traceroute.md#l21_4), [65.5](../lezioni/L65_troubleshooting.md#l65_5)

**15. Va IPv4 ma non IPv6 (o il contrario)**

- Primo controllo: Le due strade sono separate: controlla indirizzi, gateway (anche quello IPv6) e route di tutti e due.
- Comando: `ipconfig /all`
- Cause possibili: manca `ipv6 unicast-routing`; manca la route IPv6; gateway IPv6 assente; filtro solo su uno dei due.
- Dove studiarlo: [23.7](../lezioni/L23_client.md#l23_7), [38.6](../lezioni/L38_statiche_ipv6.md#l38_6), [35.6](../lezioni/L35_primo_router.md#l35_6)

<a id="e_wifi"></a>

## Wi-Fi

**16. Il nome della rete (SSID) non compare**

- Primo controllo: Avvicinati all'AP e controlla quale banda supporta il dispositivo.
- Comando: `netsh wlan show networks mode=bssid`
- Cause possibili: troppo lontano; banda o canale non supportati; AP spento; SSID nascosto.
- Dove studiarlo: [52.2](../lezioni/L52_client_non_connessi.md#l52_2), [52.3](../lezioni/L52_client_non_connessi.md#l52_3)

**17. La rete compare ma richiede di nuovo la password, o dà errore**

- Primo controllo: Controlla il tipo di sicurezza e l'account, non il segnale.
- Comando: `netsh wlan show interfaces`
- Cause possibili: password cambiata; WPA3 non supportato dal dispositivo; account disattivato; server RADIUS irraggiungibile.
- Dove studiarlo: [52.2](../lezioni/L52_client_non_connessi.md#l52_2), [52.5](../lezioni/L52_client_non_connessi.md#l52_5)

**18. Collegato, ma lento e a scatti**

- Primo controllo: Leggi RSSI e SNR: per voce e video servono almeno −67 dBm e 25 dB.
- Comando: `netsh wlan show interfaces` (su Windows il segnale è di solito in percentuale; solo alcune versioni recenti mostrano anche l'RSSI in dBm, e il rumore non c'è). Per RSSI e rumore: sul Mac, **Opzione** + clic sull'icona Wi-Fi; altrimenti guarda sull'AP o sul controller.
- Cause possibili: segnale debole; rumore; canale affollato o sovrapposto (a 2,4 GHz usa 1, 6, 11).
- Dove studiarlo: [49.4](../lezioni/L49_wifi_radio.md#l49_4), [49.5](../lezioni/L49_wifi_radio.md#l49_5), [52.2](../lezioni/L52_client_non_connessi.md#l52_2)

**19. Collegato al Wi-Fi, Internet sì, le risorse interne no**

- Primo controllo: Controlla a quale SSID è collegato: SSID diverso, VLAN diversa.
- Comando: `netsh wlan show interfaces`
- Cause possibili: collegato alla rete ospiti invece che a quella aziendale.
- Dove studiarlo: [52.6](../lezioni/L52_client_non_connessi.md#l52_6)

**20. Il tablet nuovo non prende l'indirizzo, gli altri sì**

- Primo controllo: Guarda quanti indirizzi restano nel pool di quella rete.
- Comando: `show ip dhcp pool`
- Cause possibili: pool esaurito, per esempio da telefoni personali entrati nella rete sbagliata.
- Dove studiarlo: [65.8](../lezioni/L65_troubleshooting.md#l65_8), [43.6](../lezioni/L43_dhcpv4.md#l43_6)

**21. Un AP non si unisce al controller, o i suoi client non escono**

- Primo controllo: Controlla che l'AP sia alimentato, abbia un indirizzo nella VLAN di gestione e raggiunga il controller. Poi guarda la sua modalità e la porta dello switch.
- Comando: `show interfaces status`, poi `show interfaces trunk`
- Cause possibili: AP senza indirizzo o nella VLAN sbagliata; indirizzo del controller non trovato (DHCP, DNS); UDP 5246 e 5247 bloccati; AP FlexConnect su una porta di accesso mentre i dati escono localmente su più VLAN; VLAN dei client assente dal trunk del controller.
- Dove studiarlo: [50.3](../lezioni/L50_architetture_wireless.md#l50_3), [50.4](../lezioni/L50_architetture_wireless.md#l50_4), [50.6](../lezioni/L50_architetture_wireless.md#l50_6)

<a id="e_porta"></a>

## Cavo, porta e switch

**22. La spia della porta è spenta (`notconnect`)**

- Primo controllo: Controlla cavo, apparato dall'altra parte e impostazioni fisse.
- Comando: `show interfaces status`
- Cause possibili: cavo staccato o interrotto; apparato spento; velocità fissate diverse; cavo sbagliato senza Auto-MDIX; in fibra moduli diversi o fibre non incrociate.
- Dove studiarlo: [26.7](../lezioni/L26_interfacce.md#l26_7), [26.3](../lezioni/L26_interfacce.md#l26_3)

**23. La porta è `disabled`**

- Primo controllo: Qualcuno l'ha spenta: guarda la configurazione.
- Comando: `show interfaces status`
- Cause possibili: `shutdown` nella configurazione; porta parcheggiata.
- Dove studiarlo: [26.3](../lezioni/L26_interfacce.md#l26_3), [29.8](../lezioni/L29_bordo_rete.md#l29_8)

**24. La porta è `err-disabled`**

- Primo controllo: Leggi nel log quale protezione l'ha spenta, togli la causa e solo dopo riaccendila.
- Comando: `show interfaces status err-disabled` (in Packet Tracer `show interfaces status`)
- Cause possibili: BPDU guard (qualcuno ha attaccato uno switch); violazione della port security; storm control.
- Dove studiarlo: [31.6](../lezioni/L31_rapid_pvst.md#l31_6), [57.5](../lezioni/L57_port_security.md#l57_5), [46.2](../lezioni/L46_syslog_ntp.md#l46_2)

**25. Una porta Gigabit lavora a 100 (`a-100`)**

- Primo controllo: Una coppia non funziona: controlla cavo e connettori.
- Comando: `show interfaces status`
- Cause possibili: coppia danneggiata; cavo con due sole coppie; connettore montato male.
- Dove studiarlo: [26.7](../lezioni/L26_interfacce.md#l26_7), [9.4](../lezioni/L09_rame.md#l09_4)

**26. CRC e errori in ingresso che crescono, con il duplex giusto**

- Primo controllo: Azzera i contatori e guarda se crescono ancora; prova a scambiare il cavo.
- Comando: `show interfaces FastEthernet0/3`
- Cause possibili: cavo schiacciato o di categoria inadatta; connettore difettoso; disturbi; oltre 100 m; in fibra connettore sporco.
- Dove studiarlo: [26.5](../lezioni/L26_interfacce.md#l26_5), [26.7](../lezioni/L26_interfacce.md#l26_7), [65.7](../lezioni/L65_troubleshooting.md#l65_7)

**27. Runts e CRC da un lato, *late collision* dall'altro**

- Primo controllo: Confronta velocità e duplex dei due capi: devono essere uguali.
- Comando: `show interfaces status`
- Cause possibili: duplex mismatch: un lato fisso a full, l'altro in automatico che ripiega su half.
- Dove studiarlo: [26.6](../lezioni/L26_interfacce.md#l26_6)

**28. La fibra è collegata ma non sale, o fa errori**

- Primo controllo: Leggi la potenza ricevuta dal modulo.
- Comando: `show interfaces transceiver`
- Cause possibili: moduli di tipo diverso ai due capi; fibre invertite; connettore sporco; potenza sotto la soglia.
- Dove studiarlo: [26.7](../lezioni/L26_interfacce.md#l26_7), [10.4](../lezioni/L10_fibra_e_moduli.md#l10_4)

**29. Il telefono IP o l'AP non si accende**

- Primo controllo: Guarda il PoE della porta e il budget dello switch.
- Comando: `show power inline`
- Cause possibili: budget dello switch esaurito; porta con `power inline never`; classe del dispositivo più alta di quanto la porta conceda.
- Dove studiarlo: [29.5](../lezioni/L29_bordo_rete.md#l29_5)

**30. Un dispositivo non compare nella tabella MAC**

- Primo controllo: Se lo switch non ne vede il MAC, il problema è sotto: cavo, porta, scheda.
- Comando: `show mac address-table`
- Cause possibili: porta giù; cavo; dispositivo spento; MAC sulla porta sbagliata; dispositivo silenzioso: la riga scade dopo alcuni minuti.
- Dove studiarlo: [65.4](../lezioni/L65_troubleshooting.md#l65_4), [12.7](../lezioni/L12_switch.md#l12_7)

<a id="e_vlan"></a>

## VLAN, trunk, Spanning Tree, EtherChannel

**31. Il PC è collegato e la porta è su, ma non parla con nessuno**

- Primo controllo: Controlla in quale VLAN è la porta e che la VLAN esista.
- Comando: `show vlan brief`
- Cause possibili: porta nella VLAN sbagliata; VLAN cancellata (la porta resta assegnata e si ferma); VLAN mai creata su questo switch.
- Dove studiarlo: [27.6](../lezioni/L27_vlan.md#l27_6), [52.4](../lezioni/L52_client_non_connessi.md#l52_4), [65.7](../lezioni/L65_troubleshooting.md#l65_7)

**32. Il trunk è su, ma una VLAN non passa**

- Primo controllo: Leggi l'elenco delle VLAN permesse e attive sul trunk, ai due lati.
- Comando: `show interfaces trunk`
- Cause possibili: VLAN tolta dall'elenco; `allowed vlan` scritto **senza** `add`, che ha sostituito l'elenco; VLAN non creata su uno dei due switch.
- Dove studiarlo: [28.5](../lezioni/L28_trunk.md#l28_5), [36.7](../lezioni/L36_inter_vlan.md#l36_7)

**33. Dopo aver «aggiunto» una VLAN al trunk, si sono fermate tutte le altre**

- Primo controllo: Rileggi la riga `switchport trunk allowed vlan`.
- Comando: `show interfaces trunk`
- Cause possibili: `switchport trunk allowed vlan 50` invece di `switchport trunk allowed vlan add 50`.
- Dove studiarlo: [28.5](../lezioni/L28_trunk.md#l28_5)

**34. Messaggio `%CDP-4-NATIVE_VLAN_MISMATCH`**

- Primo controllo: Confronta la VLAN nativa dei due lati del trunk.
- Comando: `show interfaces trunk`
- Cause possibili: VLAN native diverse ai due capi.
- Dove studiarlo: [28.4](../lezioni/L28_trunk.md#l28_4), [46.2](../lezioni/L46_syslog_ntp.md#l46_2)

**35. Il collegamento fra due switch resta in accesso invece che in trunk**

- Primo controllo: Guarda il modo amministrativo e quello operativo, ai due lati.
- Comando: `show interfaces gigabitEthernet 0/1 switchport`
- Cause possibili: tutti e due i lati `dynamic auto`: nessuno chiede il trunk; un lato `trunk` con `nonegotiate` e l'altro `dynamic auto`; un lato fissato in `access`.
- Dove studiarlo: [28.6](../lezioni/L28_trunk.md#l28_6)

**36. Il telefono funziona ma il PC collegato dietro no (o il contrario)**

- Primo controllo: Controlla VLAN dati e VLAN voce della porta, e che la VLAN voce passi sui trunk.
- Comando: `show interfaces fastEthernet 0/1 switchport`
- Cause possibili: se non funziona il PC: VLAN dati sbagliata sulla porta o assente dal trunk; se non funziona il telefono: manca `switchport voice vlan`, VLAN voce assente dal trunk, oppure CDP o LLDP spenti, e il telefono non scopre la VLAN voce.
- Dove studiarlo: [29.4](../lezioni/L29_bordo_rete.md#l29_4), [33.6](../lezioni/L33_cdp_lldp.md#l33_6)

**37. Il traffico di una VLAN fa un giro lungo, o passa da uno switch debole**

- Primo controllo: Controlla chi è la root di **quella** VLAN.
- Comando: `show spanning-tree vlan 10`
- Cause possibili: root eletta per MAC con le priorità predefinite; `root primary` dato solo per alcune VLAN; tabella dei costi diversa fra gli switch, corta su uno e lunga su un altro (`show spanning-tree summary`).
- Dove studiarlo: [30.4](../lezioni/L30_stp.md#l30_4), [30.5](../lezioni/L30_stp.md#l30_5), [31.4](../lezioni/L31_rapid_pvst.md#l31_4)

**38. La rete rallenta fino a fermarsi, le spie lampeggiano tutte insieme**

- Primo controllo: Cerca un anello: un cavo nuovo fra due prese, uno switch portato da casa. Se lo trovi, stacca quel cavo.
- Comando: `show spanning-tree vlan 10`
- Cause possibili: anello di livello 2 senza STP efficace; porta di accesso senza BPDU guard.
- Dove studiarlo: [30.2](../lezioni/L30_stp.md#l30_2), [31.6](../lezioni/L31_rapid_pvst.md#l31_6)

**39. Messaggio `%SW_MATM-4-MACFLAP_NOTIF`**

- Primo controllo: Lo stesso MAC compare su due porte: guarda quali sono e cerca un anello fra di loro.
- Comando: `show spanning-tree vlan 10`
- Cause possibili: anello di livello 2; due collegamenti che dovevano essere un EtherChannel e non lo sono; un client Wi-Fi che passa da un AP all'altro.
- Dove studiarlo: [30.2](../lezioni/L30_stp.md#l30_2), [32.2](../lezioni/L32_etherchannel.md#l32_2)

**40. Una porta è bloccata con `*ROOT_Inc` o `*LOOP_Inc`**

- Primo controllo: Una protezione ha visto qualcosa di sospetto: leggi il log.
- Comando: `show spanning-tree inconsistentports`
- Cause possibili: root guard: dall'altra parte uno switch annuncia una priorità migliore; loop guard: le BPDU sono sparite.
- Dove studiarlo: [31.7](../lezioni/L31_rapid_pvst.md#l31_7)

**41. L'EtherChannel non si forma: porte `(I)` o `(s)`**

- Primo controllo: Confronta modo e impostazioni delle porte ai due lati.
- Comando: `show etherchannel summary`
- Cause possibili: `on` da un lato e LACP dall'altro; `passive` ai due lati; porte con velocità, duplex o VLAN diverse.
- Dove studiarlo: [32.5](../lezioni/L32_etherchannel.md#l32_5), [32.8](../lezioni/L32_etherchannel.md#l32_8)

**42. I vicini CDP o LLDP non compaiono**

- Primo controllo: Controlla che il protocollo sia acceso da tutti e due i lati.
- Comando: `show cdp neighbors`
- Cause possibili: `no cdp run` o `no cdp enable`; LLDP spento (su molti Cisco è spento di fabbrica).
- Dove studiarlo: [33.4](../lezioni/L33_cdp_lldp.md#l33_4), [33.6](../lezioni/L33_cdp_lldp.md#l33_6)

<a id="e_l2sic"></a>

## Sicurezza di livello 2

**43. La porta si spegne appena colleghi un secondo dispositivo**

- Primo controllo: Leggi lo stato della port security sulla porta.
- Comando: `show port-security interface GigabitEthernet1/0/7`
- Cause possibili: `maximum 1` e violazione `shutdown`; MAC sticky imparati da un altro dispositivo.
- Dove studiarlo: [57.3](../lezioni/L57_port_security.md#l57_3), [57.5](../lezioni/L57_port_security.md#l57_5)

**44. Hai configurato la port security, ma non fa niente**

- Primo controllo: Controlla che ci sia la riga `switchport port-security` da sola.
- Comando: `show port-security interface GigabitEthernet1/0/7`
- Cause possibili: manca il comando che la accende.
- Dove studiarlo: [57.3](../lezioni/L57_port_security.md#l57_3)

**45. Dopo lo snooping DHCP, nessuno riceve l'indirizzo**

- Primo controllo: Controlla la porta fidata verso il server e l'opzione 82.
- Comando: `show ip dhcp snooping`
- Cause possibili: porta verso il server o il router non `trust`; opzione 82 aggiunta dallo switch e rifiutata dal server.
- Dove studiarlo: [58.3](../lezioni/L58_snooping_dai.md#l58_3), [58.5](../lezioni/L58_snooping_dai.md#l58_5)

**46. Lo snooping è «enabled» ma non blocca niente**

- Primo controllo: Guarda l'elenco delle VLAN controllate.
- Comando: `show ip dhcp snooping`
- Cause possibili: manca `ip dhcp snooping vlan …` (elenco delle VLAN vuoto o senza quella giusta); porta dell'intruso dichiarata `trust`. Se invece lo stato non è «enabled», manca il comando globale `ip dhcp snooping`, che accende la funzione.
- Dove studiarlo: [58.3](../lezioni/L58_snooping_dai.md#l58_3)

**47. Dopo aver acceso la DAI, i PC smettono di comunicare**

- Primo controllo: Controlla il registro dello snooping e i dispositivi con indirizzo fisso.
- Comando: `show ip arp inspection statistics vlan 10`
- Cause possibili: DAI accesa prima che il registro si riempisse; indirizzi fissi senza `arp access-list`; trunk non fidato.
- Dove studiarlo: [58.6](../lezioni/L58_snooping_dai.md#l58_6)

<a id="e_ip"></a>

## Indirizzi e routing

**48. IOS rifiuta l'indirizzo dell'interfaccia**

- Primo controllo: Leggi il messaggio: rete, broadcast o sovrapposizione.
- Comando: `show ip interface brief`
- Cause possibili: indirizzo di rete o di broadcast; stessa rete di un'altra interfaccia (`overlaps with`).
- Dove studiarlo: [35.3](../lezioni/L35_primo_router.md#l35_3), [36.3](../lezioni/L36_inter_vlan.md#l36_3)

**49. L'interfaccia del router è `administratively down`**

- Primo controllo: Le interfacce dei router nascono spente.
- Comando: `show ip interface brief`
- Cause possibili: manca `no shutdown`; configurazione ripristinata da un altro router, che non contiene `no shutdown`.
- Dove studiarlo: [35.3](../lezioni/L35_primo_router.md#l35_3), [48.2](../lezioni/L48_configurazioni_software.md#l48_2)

**50. La sottointerfaccia non accetta l'indirizzo**

- Primo controllo: Scrivi prima la VLAN, poi l'indirizzo.
- Comando: `show running-config interface GigabitEthernet0/0/1`
- Cause possibili: `ip address` prima di `encapsulation dot1Q`.
- Dove studiarlo: [36.3](../lezioni/L36_inter_vlan.md#l36_3)

**51. Fra due VLAN non passa niente, dentro ogni VLAN sì**

- Primo controllo: Controlla il router o lo switch L3: gateway, sottointerfacce, trunk.
- Comando: `show ip interface brief`
- Cause possibili: sottointerfaccia con la VLAN sbagliata; trunk verso il router senza quella VLAN; switch L3 senza `ip routing`.
- Dove studiarlo: [36.4](../lezioni/L36_inter_vlan.md#l36_4), [36.5](../lezioni/L36_inter_vlan.md#l36_5), [36.7](../lezioni/L36_inter_vlan.md#l36_7)

**52. L'interfaccia VLAN (SVI) resta giù**

- Primo controllo: Controlla che la VLAN esista e che almeno una porta attiva la trasporti.
- Comando: `show ip interface brief`, poi `show vlan brief`
- Cause possibili: VLAN non creata; nessuna porta attiva in quella VLAN, né di accesso né trunk; manca `no shutdown` sulla SVI.
- Dove studiarlo: [25.5](../lezioni/L25_configurazione_base_ssh.md#l25_5), [36.5](../lezioni/L36_inter_vlan.md#l36_5)

**53. Il ping dal router va, dai PC no**

- Primo controllo: Prova dal router **con l'origine** di una LAN: verifica anche il ritorno.
- Comando: `ping 192.168.10.130 source 192.168.10.189`
- Cause possibili: manca la route di ritorno su un altro router.
- Dove studiarlo: [37.4](../lezioni/L37_statiche_ipv4.md#l37_4), [38.6](../lezioni/L38_statiche_ipv6.md#l38_6), [65.5](../lezioni/L65_troubleshooting.md#l65_5)

**54. `% Network not in table` per un indirizzo che pure si raggiunge**

- Primo controllo: Normale: è coperto solo dalla route di default.
- Comando: `show ip route`
- Cause possibili: nessun guasto: la riga specifica non c'è, il router usa la default.
- Dove studiarlo: [34.8](../lezioni/L34_router_decide.md#l34_8)

**55. La route statica è nella configurazione ma non nella tabella**

- Primo controllo: Controlla che il next hop sia raggiungibile e l'interfaccia su.
- Comando: `show ip route static`
- Cause possibili: next hop scritto male; interfaccia di uscita giù; un'altra fonte con distanza amministrativa più bassa per la stessa rete.
- Dove studiarlo: [37.6](../lezioni/L37_statiche_ipv4.md#l37_6), [38.6](../lezioni/L38_statiche_ipv6.md#l38_6)

**56. Una route statica IPv6 viene rifiutata**

- Primo controllo: Con un next hop link-local serve anche l'interfaccia di uscita.
- Comando: `show ipv6 route static`
- Cause possibili: next hop link-local senza interfaccia; link-local tuo invece di quello del vicino.
- Dove studiarlo: [38.4](../lezioni/L38_statiche_ipv6.md#l38_4), [38.6](../lezioni/L38_statiche_ipv6.md#l38_6)

**57. La route di riserva prende il posto della principale anche con tutto a posto**

- Primo controllo: Confronta le distanze amministrative.
- Comando: `show ip route`
- Cause possibili: floating con distanza più bassa di quella del protocollo.
- Il caso opposto, la riserva che **non** entra a cavo rotto: la principale resta in tabella perché il suo next hop si risolve con la default. Scrivila con interfaccia e next hop ([37.6](../lezioni/L37_statiche_ipv4.md#l37_6)).
- Dove studiarlo: [37.7](../lezioni/L37_statiche_ipv4.md#l37_7), [34.5](../lezioni/L34_router_decide.md#l34_5)

**58. Il router manda una richiesta ARP per ogni indirizzo di Internet**

- Primo controllo: Guarda come è scritta la default.
- Comando: `show ip arp`
- Cause possibili: default che indica solo l'interfaccia Ethernet, senza next hop.
- Dove studiarlo: [37.6](../lezioni/L37_statiche_ipv4.md#l37_6)

**59. Una riga ARP resta `Incomplete`**

- Primo controllo: Il vicino non risponde all'ARP: controlla che esista e sia nella stessa rete.
- Comando: `show ip arp`
- Cause possibili: vicino spento; indirizzo sbagliato; VLAN diversa.
- Dove studiarlo: [65.4](../lezioni/L65_troubleshooting.md#l65_4), [37.8](../lezioni/L37_statiche_ipv4.md#l37_8)

<a id="e_ospf"></a>

## OSPF e gateway ridondante

**60. OSPF non trova nessun vicino**

- Primo controllo: Confronta i due lati: area, rete e maschera, timer, interfacce passive.
- Comando: `show ip ospf interface GigabitEthernet0/0/2`
- Cause possibili: area diversa; subnet o maschera diverse; hello e dead diversi; interfaccia passiva; ACL che blocca OSPF.
- Dove studiarlo: [40.6](../lezioni/L40_ospf_reti.md#l40_6), [65.8](../lezioni/L65_troubleshooting.md#l65_8)

**61. Messaggio che comincia con `%OSPF-4-DUP_RTRID`**

- Primo controllo: Due router hanno lo stesso router ID.
- Comando: `show ip protocols`
- Cause possibili: router ID copiato da un altro router.
- Dove studiarlo: [40.6](../lezioni/L40_ospf_reti.md#l40_6)

**62. Vicini fermi in `EXSTART` o `EXCHANGE`**

- Primo controllo: Confronta l'MTU delle due interfacce.
- Comando: `show ip ospf neighbor`
- Cause possibili: MTU diverso ai due lati.
- Dove studiarlo: [40.6](../lezioni/L40_ospf_reti.md#l40_6), [41.7](../lezioni/L41_ospfv3.md#l41_7)

**63. Vicini `2WAY/DROTHER` su una LAN**

- Primo controllo: Normale fra due router che non sono né DR né BDR.
- Comando: `show ip ospf neighbor`
- Cause possibili: nessun guasto, se sul segmento c'è un DR; se il DR manca, priorità 0 su tutti i router.
- Dove studiarlo: [40.5](../lezioni/L40_ospf_reti.md#l40_5)

**64. Il percorso scelto da OSPF non è quello atteso**

- Primo controllo: Controlla i costi e la banda di riferimento su **tutti** i router.
- Comando: `show ip ospf interface brief`
- Cause possibili: `auto-cost reference-bandwidth` diverso fra i router; costo scritto a mano.
- Dove studiarlo: [39.5](../lezioni/L39_ospf.md#l39_5)

**65. Funziona tutto, ma è lento: il traffico passa dalla linea di riserva**

- Primo controllo: Cerca perché la strada principale non c'è: vicini OSPF e ACL.
- Comando: `show ip ospf neighbor`
- Cause possibili: ACL che non permette OSPF: la riserva funziona così bene da nascondere il guasto.
- Dove studiarlo: [65.8](../lezioni/L65_troubleshooting.md#l65_8)

**66. OSPFv3 non parte: messaggio `NORTRID`**

- Primo controllo: Il router non ha un ID.
- Comando: `show running-config`
- Cause possibili: router senza IPv4 e senza `router-id`.
- Dove studiarlo: [41.7](../lezioni/L41_ospfv3.md#l41_7)

**67. Una rete annunciata manca agli altri router OSPF**

- Primo controllo: Controlla OSPF sulla LAN del router che **ha** la rete.
- Comando: `show ip ospf interface brief`
- Cause possibili: OSPF non attivo su quell'interfaccia; statica con AD più bassa per lo stesso prefisso.
- Dove studiarlo: [41.7](../lezioni/L41_ospfv3.md#l41_7), [39.7](../lezioni/L39_ospf.md#l39_7)

**68. Due router HSRP sono tutti e due `Active`**

- Primo controllo: Non si sentono: confronta gruppo, versione e collegamento.
- Comando: `show standby brief`
- Cause possibili: numero di gruppo o versione diversi; VLAN o trunk interrotti fra i due.
- Dove studiarlo: [42.4](../lezioni/L42_hsrp_vrrp.md#l42_4)

**69. Dopo un guasto il gateway non torna al router principale**

- Primo controllo: Controlla il preempt.
- Comando: `show standby brief`
- Cause possibili: manca `standby 10 preempt` (in HSRP è spento di fabbrica).
- Dove studiarlo: [42.4](../lezioni/L42_hsrp_vrrp.md#l42_4), [42.6](../lezioni/L42_hsrp_vrrp.md#l42_6)

<a id="e_servizi"></a>

## DHCP, DNS, NAT e ACL

**70. Il DHCP dà indirizzi già usati da apparati fissi**

- Primo controllo: Controlla le esclusioni.
- Comando: `show ip dhcp conflict`
- Cause possibili: pool creato prima delle esclusioni; esclusioni dimenticate.
- Dove studiarlo: [43.5](../lezioni/L43_dhcpv4.md#l43_5)

**71. I client di una rete lontana dal server non ricevono indirizzi**

- Primo controllo: Controlla il relay sull'interfaccia del gateway di **quella** rete.
- Comando: `show ip interface GigabitEthernet0/0/1.10 | include Helper`
- Cause possibili: manca `ip helper-address`; manca la route dal router verso il server, oppure quella di ritorno dal server verso la rete dei client; pool della rete lontana assente sul server.
- Dove studiarlo: [43.7](../lezioni/L43_dhcpv4.md#l43_7)

**72. I client ricevono l'indirizzo ma un gateway che, in caso di guasto, sparisce**

- Primo controllo: Guarda il `default-router` del pool.
- Comando: `show running-config`
- Cause possibili: indirizzo reale del router invece del VIP di HSRP.
- Dove studiarlo: [43.5](../lezioni/L43_dhcpv4.md#l43_5)

**73. Una sola rete interna non esce su Internet**

- Primo controllo: Controlla le interfacce `inside` del NAT.
- Comando: `show ip nat statistics`
- Cause possibili: manca `ip nat inside` su quell'interfaccia; rete non scelta dall'ACL del NAT.
- Dove studiarlo: [45.8](../lezioni/L45_nat.md#l45_8)

**74. Nessuno esce su Internet**

- Primo controllo: Guarda la default e se il router stesso raggiunge Internet, poi inside e outside e la tabella delle traduzioni.
- Comando: `show ip route`, poi `show ip nat statistics`
- Cause possibili: linea o route di default mancante; `inside` e `outside` invertiti o assenti; ACL del NAT che non sceglie le reti interne.
- Dove studiarlo: [45.8](../lezioni/L45_nat.md#l45_8)

**75. Esce un solo dispositivo alla volta**

- Primo controllo: Cerca `overload` nella regola: senza, ogni dispositivo occupa un indirizzo pubblico intero.
- Comando: `show running-config | include ip nat`
- Cause possibili: manca `overload`: il primo prende l'unico indirizzo e gli altri aspettano. Con un gruppo di indirizzi succede lo stesso quando il gruppo è esaurito.
- Dove studiarlo: [45.8](../lezioni/L45_nat.md#l45_8)

**76. Un'ACL blocca chi non doveva, o lascia passare tutto**

- Primo controllo: Leggi le righe **in ordine** e i contatori.
- Comando: `show access-lists`
- Cause possibili: riga più generale prima di quella specifica; `deny` implicito alla fine; wildcard scritta come maschera; porta di origine al posto della destinazione.
- Dove studiarlo: [55.2](../lezioni/L55_acl_standard.md#l55_2), [55.3](../lezioni/L55_acl_standard.md#l55_3), [56.2](../lezioni/L56_acl_estese.md#l56_2), [56.3](../lezioni/L56_acl_estese.md#l56_3)

**77. L'ACL è scritta giusta ma non fa niente**

- Primo controllo: Controlla dove è applicata e in quale direzione.
- Comando: `show ip interface`
- Cause possibili: ACL non applicata; direzione sbagliata; interfaccia sbagliata.
- Dove studiarlo: [55.5](../lezioni/L55_acl_standard.md#l55_5), [56.5](../lezioni/L56_acl_estese.md#l56_5)

<a id="e_gestione"></a>

## Accesso, log, ora, backup

**78. `% Invalid input detected at '^' marker.`**

- Primo controllo: Controlla il modo (il prompt) e l'ortografia.
- Comando: `?`
- Cause possibili: comando dato nel modo sbagliato; parola scritta male.
- Dove studiarlo: [24.4](../lezioni/L24_ios.md#l24_4), [24.5](../lezioni/L24_ios.md#l24_5)

**79. La console mostra caratteri strani, o niente**

- Primo controllo: Controlla le impostazioni del programma di terminale: 9600 8N1, nessun controllo di flusso.
- Comando: nessuno: si corregge nel programma di terminale
- Cause possibili: velocità sbagliata; porta COM sbagliata; cavo collegato alla presa di rete invece che a CONSOLE; driver dell'adattatore USB mancante.
- Dove studiarlo: [24.3](../lezioni/L24_ios.md#l24_3)

**80. Una parola sbagliata blocca la console per secondi (`Translating…`)**

- Primo controllo: IOS cerca un computer con quel nome.
- Comando: `show running-config`
- Cause possibili: manca `no ip domain-lookup`.
- Dove studiarlo: [24.5](../lezioni/L24_ios.md#l24_5)

**81. Non riesci a entrare in SSH**

- Primo controllo: Controlla prima che l'apparato risponda al ping, poi chiavi, versione, linee vty e utente.
- Comando: `ping` dal PC; poi, dalla console, `show ip ssh`
- Cause possibili: mancano dominio e chiavi RSA, o la chiave è troppo corta (meno di 768 bit; nelle versioni recenti di IOS XE, dalla 17.10 o dalla 17.11, meno di 2048); vty senza `login local` o senza `transport input ssh`; ACL `access-class` che non ammette il tuo PC; switch con la SVI spenta oppure, se arrivi da un'altra rete, senza `ip default-gateway`.
- Dove studiarlo: [25.6](../lezioni/L25_configurazione_base_ssh.md#l25_6), [55.8](../lezioni/L55_acl_standard.md#l55_8)

**82. Dopo `aaa new-model` nessuno entra quando il server è spento**

- Primo controllo: Entra dalla console con l'utente locale e leggi la lista di autenticazione.
- Comando: `show running-config | section aaa`
- Cause possibili: manca la riserva `local` nella lista; console legata al server.
- Dove studiarlo: [54.6](../lezioni/L54_aaa.md#l54_6), [54.7](../lezioni/L54_aaa.md#l54_7)

**83. Hai staccato un cavo di prova e in SSH non compare nessun messaggio**

- Primo controllo: I log vanno in console, non nella tua sessione.
- Comando: `terminal monitor`
- Cause possibili: manca `terminal monitor`.
- Dove studiarlo: [46.4](../lezioni/L46_syslog_ntp.md#l46_4)

**84. I log non arrivano al server syslog**

- Primo controllo: Controlla server, livello e interfaccia di origine.
- Comando: `show logging`
- Cause possibili: `logging trap` troppo basso; server irraggiungibile o filtrato.
- Dove studiarlo: [46.3](../lezioni/L46_syslog_ntp.md#l46_3), [46.4](../lezioni/L46_syslog_ntp.md#l46_4)

**85. L'ora nei log è sbagliata, o preceduta da un asterisco**

- Primo controllo: Controlla l'orologio e la sincronizzazione NTP.
- Comando: `show ntp status`
- Cause possibili: NTP non sincronizzato; fuso o ora legale non impostati.
- Dove studiarlo: [46.5](../lezioni/L46_syslog_ntp.md#l46_5), [46.6](../lezioni/L46_syslog_ntp.md#l46_6)

**86. Dopo il ripristino del backup le interfacce sono tutte spente**

- Primo controllo: IOS non scrive `no shutdown` nella configurazione salvata.
- Comando: `show ip interface brief`
- Cause possibili: configurazione copiata su un router nuovo, con le interfacce spente di fabbrica.
- Dove studiarlo: [48.2](../lezioni/L48_configurazioni_software.md#l48_2)

**87. L'SNMP non risponde**

- Primo controllo: Controlla che il server raggiunga l'apparato, poi versione, community o utente, e l'ACL che limita chi interroga.
- Comando: `show running-config | include snmp-server`; per SNMPv3 `show snmp user`
- Cause possibili: community sbagliata; ACL della community che non ammette il server; in SNMPv3, utente, chiavi o livello di sicurezza diversi; UDP 161 bloccato.
- Dove studiarlo: [47.5](../lezioni/L47_snmp.md#l47_5), [47.6](../lezioni/L47_snmp.md#l47_6)

<a id="e_oltre"></a>

## VPN, tunnel e argomenti oltre l'esame

**88. Il tunnel IPsec non sale**

- Primo controllo: Controlla le due fasi e il traffico IKE ed ESP lungo la strada.
- Comando: `show crypto ikev2 sa`
- Cause possibili: chiave o proposta diverse ai due lati; UDP 500 e 4500 o ESP bloccati; indirizzo del peer sbagliato.
- Dove studiarlo: [59.5](../lezioni/L59_vpn_ipsec.md#l59_5), [59.6](../lezioni/L59_vpn_ipsec.md#l59_6)

**89. Il tunnel sale e poi cade con `%TUN-5-RECURDOWN`**

- Primo controllo: La destinazione del tunnel viene imparata **attraverso il tunnel stesso**.
- Comando: `show ip route`
- Cause possibili: routing ricorsivo: una route annunciata nel tunnel copre l'indirizzo della destinazione.
- Dove studiarlo: [66.7](../lezioni/L66_progetto_finale.md#l66_7)

**90. Il vicino BGP resta in stato `Active`**

- Primo controllo: Il router bussa e nessuno apre: controlla indirizzo, AS e raggiungibilità.
- Comando: `show ip bgp summary`
- Cause possibili: indirizzo del vicino sbagliato; AS remoto sbagliato; TCP 179 bloccato; vicino non configurato dall'altra parte.
- Dove studiarlo: [70.3](../lezioni/L70_bgp.md#l70_3)

**91. BGP non annuncia il tuo prefisso**

- Primo controllo: `network` vuole in tabella la stessa rete con la stessa maschera.
- Comando: `show ip bgp`
- Cause possibili: in tabella ci sono solo le sottoreti: manca la route esatta (per esempio verso `Null0`).
- Dove studiarlo: [70.6](../lezioni/L70_bgp.md#l70_6)

**92. La QoS non fa niente**

- Primo controllo: Controlla dove nasce la coda e se le marche arrivano.
- Comando: `show policy-map interface GigabitEthernet0/0/0 output`
- Cause possibili: code su una porta veloce davanti a una linea lenta, senza `shape`; `mls qos` acceso e porte non fidate che azzerano le marche.
- Dove studiarlo: [71.5](../lezioni/L71_qos.md#l71_5), [71.7](../lezioni/L71_qos.md#l71_7)

**93. Il playbook Ansible fallisce con `UNREACHABLE` o `FAILED`**

- Primo controllo: Leggi il messaggio del lancio già fatto: connessione o comando. Non rilanciare il playbook alla cieca: può cambiare gli apparati.
- Comando: `ansible-playbook -i inventario.yml playbook.yml --syntax-check`, poi con `--check`
- Cause possibili: host irraggiungibile o credenziali sbagliate; comando di configurazione dentro `ios_command`; errore di sintassi YAML.
- Dove studiarlo: [62.4](../lezioni/L62_ansible.md#l62_4), [62.7](../lezioni/L62_ansible.md#l62_7), [62.9](../lezioni/L62_ansible.md#l62_9)

**94. Un'API risponde `401` o `403`**

- Primo controllo: Il problema è l'identità, non la rete.
- Comando: `curl -i` con l'intestazione `Authorization` ([74.2](../lezioni/L74_python_api.md#l74_2)); non incollare il token in chat o nei ticket
- Cause possibili: token mancante o scaduto (401); utente senza permessi (403).
- Dove studiarlo: [74.3](../lezioni/L74_python_api.md#l74_3), [74.4](../lezioni/L74_python_api.md#l74_4)

---

[← Appendice D · Gli obiettivi d'esame CCNA v2.0](D_obiettivi.md) · [Indice](../README.md#indice) · [Appendice F · Laboratori integrati →](F_laboratori_integrati.md)
