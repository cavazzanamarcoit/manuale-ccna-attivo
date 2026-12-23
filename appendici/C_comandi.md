<a id="C"></a>

# Appendice C · Comandi IOS per compito

Qui i comandi sono ordinati per **quello che vuoi fare**. Cerca la riga che comincia con «Voglio…», controlla di essere nel **modo** giusto (il prompt), scrivi la **sintassi** sostituendo le parole in MAIUSCOLO, e poi usa il comando di **verifica**: un comando senza verifica è solo una speranza. Il numero in fondo, per esempio **27.4**, è la sezione della lezione che lo spiega (lezione 27, sezione 4), con un link.

Ci sono 150 compiti. Il punto a metà riga (·) separa comandi diversi, ognuno sulla sua riga: di solito si danno uno dopo l'altro, qualche volta sono alternative, come `shutdown` e `no shutdown`. Dove il modo cambia, i prompt sono indicati in ordine. Le righe **Attenzione** segnalano i comandi che possono interrompere il servizio, cancellare qualcosa o lasciarti fuori. Gli esempi sono presi dalle lezioni: indirizzi di documentazione, domini `.example` e password d'esempio come `Esempio-Solo-Lab-1`, da non usare mai su apparati veri. Quando una lezione avverte che un comando manca in Packet Tracer, la riga lo riporta. Per i simboli dei prompt vedi [24.4](../lezioni/L24_ios.md#L24_4); per il significato di un termine usa l'[Appendice A](A_glossario.md#A); per i guasti l'[Appendice E](E_sintomi.md#E).

**Le parti:** [Muoversi, farsi aiutare, salvare](#C_base) · [Nome, password, utenti e SSH](#C_accesso) · [Interfacce, velocità ed errori](#C_interfacce) · [VLAN e trunk](#C_vlan) · [Spanning Tree](#C_stp) · [EtherChannel e vicini](#C_canale) · [Indirizzi e routing fra VLAN](#C_l3) · [Route statiche](#C_route) · [OSPF e gateway ridondante](#C_ospf) · [DHCP, DNS e NAT](#C_servizi) · [Log, ora, SNMP, copie e aggiornamenti](#C_gestione) · [AAA, ACL e porte](#C_sicurezza) · [Catturare il traffico](#C_diagnosi) · [Oltre l'esame: OSPF multi-area, BGP e QoS](#C_oltre)

<a id="C_base"></a>

## Muoversi, farsi aiutare, salvare

- **Voglio entrare nella modalità privilegiata.** Modo: EXEC utente `>`. → [24.4](../lezioni/L24_ios.md#L24_4)
  - Sintassi: `enable`
  - Esempio: `enable`
  - Verifica: il prompt diventa `#`
- **Voglio entrare in configurazione.** Modo: EXEC privilegiata `#`. → [24.4](../lezioni/L24_ios.md#L24_4)
  - Sintassi: `configure terminal`
  - Esempio: `configure terminal`
  - Verifica: il prompt diventa `(config)#`
- **Voglio tornare subito alla modalità privilegiata.** Modo: qualunque configurazione. → [24.4](../lezioni/L24_ios.md#L24_4)
  - Sintassi: `end`
  - Esempio: `end`
  - Verifica: prompt `#`
- **Voglio sapere che cosa posso scrivere qui.** Modo: ovunque. → [24.5](../lezioni/L24_ios.md#L24_5)
  - Sintassi: `?` · `INIZIO?` · `COMANDO ?`
  - Esempio: `show ?`
  - Verifica: leggi l'elenco
- **Voglio dare uno `show` senza uscire dalla configurazione.** Modo: `(config)#` e sottomodi. → [24.4](../lezioni/L24_ios.md#L24_4)
  - Sintassi: `do COMANDO`
  - Esempio: `do show running-config`
  - Verifica: compare l'output
- **Voglio annullare un comando di configurazione.** Modo: lo stesso modo del comando. → [24.4](../lezioni/L24_ios.md#L24_4)
  - Sintassi: `no COMANDO`
  - Esempio: `no shutdown`
  - Verifica: `show running-config`
- **Voglio evitare l'attesa dopo una parola sbagliata.** Modo: `(config)#`. → [24.5](../lezioni/L24_ios.md#L24_5), [44.7](../lezioni/L44_dns.md#L44_7)
  - Sintassi: `no ip domain-lookup`
  - Esempio: `no ip domain-lookup`
  - Verifica: una parola sbagliata dà subito errore
  - **Attenzione:** non usarlo su un router che deve tradurre i nomi o fare da DNS per i client. Lì scrivi `transport preferred none` sulle linee console e vty.
- **Voglio sapere versione, modello e nome del file di sistema.** Modo: `#`. → [24.5](../lezioni/L24_ios.md#L24_5)
  - Sintassi: `show version`
  - Esempio: `show version`
  - Verifica: leggi l'output
- **Voglio vedere la configurazione in uso.** Modo: `#`. → [24.6](../lezioni/L24_ios.md#L24_6), [35.4](../lezioni/L35_primo_router.md#L35_4)
  - Sintassi: `show running-config`
  - Esempio: `show running-config interface GigabitEthernet0/0/1`
  - Verifica: leggi l'output
- **Voglio cercare una riga in un output lungo.** Modo: `#`. → [31.4](../lezioni/L31_rapid_pvst.md#L31_4), [54.6](../lezioni/L54_aaa.md#L54_6)
  - Sintassi: `show … | include TESTO` · `show … | begin TESTO` · `show … | section TESTO`
  - Esempio: `show running-config | section aaa`
  - Verifica: leggi l'output
- **Voglio salvare la configurazione.** Modo: `#`. → [24.6](../lezioni/L24_ios.md#L24_6)
  - Sintassi: `copy running-config startup-config`
  - Esempio: `copy running-config startup-config`
  - Verifica: `show startup-config`
- **Voglio tornare allo stato di fabbrica.** Modo: `#`. → [24.6](../lezioni/L24_ios.md#L24_6)
  - Sintassi: `erase startup-config` · `reload`
  - Esempio: `erase startup-config` · `reload`
  - Verifica: al riavvio IOS propone la configurazione guidata
  - **Attenzione:** si perde tutta la configurazione: prima fanne una copia. Alla domanda `Save?` rispondi **no**. Sugli switch le VLAN restano nel file `vlan.dat` ([27.3](../lezioni/L27_vlan.md#L27_3)).

<a id="C_accesso"></a>

## Nome, password, utenti e SSH

- **Voglio dare un nome all'apparato.** Modo: `(config)#`. → [24.7](../lezioni/L24_ios.md#L24_7), [25.7](../lezioni/L25_configurazione_base_ssh.md#L25_7)
  - Sintassi: `hostname NOME`
  - Esempio: `hostname SW1-UFFICIO`
  - Verifica: il prompt cambia
- **Voglio proteggere la modalità privilegiata.** Modo: `(config)#`. → [25.3](../lezioni/L25_configurazione_base_ssh.md#L25_3)
  - Sintassi: `enable secret PASSWORD`
  - Esempio: `enable secret Esempio-Solo-Lab-1`
  - Verifica: `show running-config`
- **Voglio creare un utente locale.** Modo: `(config)#`. → [25.4](../lezioni/L25_configurazione_base_ssh.md#L25_4), [54.6](../lezioni/L54_aaa.md#L54_6)
  - Sintassi: `username NOME privilege LIVELLO secret PASSWORD`
  - Esempio: `username emergenza privilege 15 secret Esempio-Solo-Lab-8`
  - Verifica: un accesso di prova
- **Voglio chiedere utente e password in console.** Modo: `(config)#`, poi `(config-line)#`. → [25.4](../lezioni/L25_configurazione_base_ssh.md#L25_4)
  - Sintassi: `line console 0` · `login local`
  - Esempio: `line console 0` · `login local`
  - Verifica: esci e rientra
  - **Attenzione:** crea prima un utente locale, altrimenti resti fuori.
- **Voglio chiudere le sessioni dimenticate aperte.** Modo: `(config)#`, poi `(config-line)#`. → [25.3](../lezioni/L25_configurazione_base_ssh.md#L25_3)
  - Sintassi: `line console 0` oppure `line vty 0 15` · `exec-timeout MINUTI SECONDI`
  - Esempio: `line vty 0 15` · `exec-timeout 5 0`
  - Verifica: `show running-config`
- **Voglio offuscare le password scritte in chiaro.** Modo: `(config)#`. → [25.3](../lezioni/L25_configurazione_base_ssh.md#L25_3)
  - Sintassi: `service password-encryption`
  - Esempio: `service password-encryption`
  - Verifica: `show running-config`
- **Voglio mostrare un avviso a chi si collega.** Modo: `(config)#`. → [25.7](../lezioni/L25_configurazione_base_ssh.md#L25_7)
  - Sintassi: `banner motd # TESTO #`
  - Esempio: `banner motd # Accesso riservato al personale autorizzato. #`
  - Verifica: un accesso di prova
- **Voglio dare un indirizzo di gestione a uno switch L2.** Modo: `(config)#`, poi `(config-if)#`. → [25.5](../lezioni/L25_configurazione_base_ssh.md#L25_5)
  - Sintassi: `interface vlan ID` · `ip address INDIRIZZO MASCHERA` · `no shutdown`
  - Esempio: `interface vlan 99` · `ip address 192.168.10.226 255.255.255.240` · `no shutdown`
  - Verifica: `show ip interface brief`
- **Voglio far rispondere lo switch L2 alle altre reti.** Modo: `(config)#`. → [25.5](../lezioni/L25_configurazione_base_ssh.md#L25_5)
  - Sintassi: `ip default-gateway INDIRIZZO`
  - Esempio: `ip default-gateway 192.168.10.225`
  - Verifica: un ping allo switch da un PC di un'altra rete
- **Voglio accendere SSH.** Modo: `(config)#`. → [25.6](../lezioni/L25_configurazione_base_ssh.md#L25_6)
  - Sintassi: `hostname NOME` · `ip domain-name DOMINIO` · `crypto key generate rsa` · `ip ssh version 2`
  - Esempio: `hostname SW1-UFFICIO` · `ip domain-name officinarossi.example` · `crypto key generate rsa` (alla domanda sulla lunghezza rispondi `2048`) · `ip ssh version 2`
  - Verifica: `show ip ssh`
  - **Attenzione:** SSH versione 2 vuole una chiave di almeno 768 bit nelle versioni vecchie, di 2048 in quelle recenti di IOS XE (dalla 17.10 o dalla 17.11): se il router ti propone 512, non accettarlo.
- **Voglio accettare solo SSH da remoto.** Modo: `(config)#`, poi `(config-line)#`. → [25.6](../lezioni/L25_configurazione_base_ssh.md#L25_6)
  - Sintassi: `line vty 0 15` · `login local` · `transport input ssh`
  - Esempio: `line vty 0 15` · `login local` · `transport input ssh`
  - Verifica: un accesso in SSH riesce, uno in Telnet viene rifiutato; `show running-config | section line vty`
  - **Attenzione:** crea prima l'utente locale e le chiavi, e tieni aperta la sessione in corso finché una seconda non riesce.
- **Voglio limitare chi può aprire una sessione.** Modo: `(config)#`, poi `(config-line)#`. → [55.8](../lezioni/L55_acl_standard.md#L55_8)
  - Sintassi: `line vty 0 15` · `access-class ACL in`
  - Esempio: `line vty 0 15` · `access-class GESTIONE-VTY in`
  - Verifica: prova una **seconda** sessione, poi salva
  - Se lo switch rifiuta il nome dell'ACL, scrivi la stessa riga in un'ACL numerata da 1 a 99: alcune guide, come quella del Catalyst 9300, sulle linee ammettono solo quelle.
  - **Attenzione:** se l'ACL non ammette il tuo indirizzo resti fuori: non chiudere la sessione in corso prima della prova. `access-class` controlla solo IPv4: per IPv6 serve anche `ipv6 access-class` ([56.8](../lezioni/L56_acl_estese.md#L56_8)).

<a id="C_interfacce"></a>

## Interfacce, velocità ed errori

- **Voglio descrivere una porta.** Modo: `(config-if)#`. → [26.2](../lezioni/L26_interfacce.md#L26_2)
  - Sintassi: `description TESTO`
  - Esempio: `description PC ufficio 3`
  - Verifica: `show interfaces status`
- **Voglio accendere o spegnere una porta.** Modo: `(config-if)#`. → [26.2](../lezioni/L26_interfacce.md#L26_2)
  - Sintassi: `no shutdown` · `shutdown`
  - Esempio: `no shutdown`
  - Verifica: `show interfaces status`
  - **Attenzione:** se spegni la porta da cui sei collegato a distanza, perdi il collegamento e devi andare in console.
- **Voglio configurare più porte insieme.** Modo: `(config)#`, poi `(config-if-range)#`. → [26.2](../lezioni/L26_interfacce.md#L26_2), [27.4](../lezioni/L27_vlan.md#L27_4)
  - Sintassi: `interface range ELENCO`
  - Esempio: `interface range fastEthernet 0/1 - 6`
  - Verifica: `show running-config`
- **Voglio fissare velocità e duplex sui due capi.** Modo: `(config-if)#`. → [26.4](../lezioni/L26_interfacce.md#L26_4)
  - Sintassi: `speed VELOCITÀ` · `duplex MODO`
  - Esempio: `speed 100` · `duplex full`
  - Verifica: `show interfaces status`
- **Voglio tornare alla negoziazione automatica.** Modo: `(config-if)#`. → [26.4](../lezioni/L26_interfacce.md#L26_4), [26.6](../lezioni/L26_interfacce.md#L26_6)
  - Sintassi: `speed auto` · `duplex auto`
  - Esempio: `speed auto` · `duplex auto`
  - Verifica: `show interfaces status` (`a-full`, `a-100` o `a-1000`)
- **Voglio vedere lo stato di tutte le porte di uno switch.** Modo: `#`. → [26.3](../lezioni/L26_interfacce.md#L26_3)
  - Sintassi: `show interfaces status`
  - Esempio: `show interfaces status`
  - Verifica: leggi l'output
- **Voglio cercare errori su una porta.** Modo: `#`. → [26.5](../lezioni/L26_interfacce.md#L26_5)
  - Sintassi: `show interfaces PORTA`
  - Esempio: `show interfaces FastEthernet0/3`
  - Verifica: `CRC`, `runts` e `late collision` fermi a zero o senza crescita
- **Voglio azzerare i contatori e vedere se gli errori crescono.** Modo: `#`. → [26.5](../lezioni/L26_interfacce.md#L26_5)
  - Sintassi: `clear counters PORTA`
  - Esempio: `clear counters FastEthernet0/3`
  - Verifica: `show interfaces FastEthernet0/3`
  - Packet Tracer: `clear counters` può mancare; allora confronta due letture di `show interfaces PORTA` (26.8).
- **Voglio misurare la luce di un modulo in fibra.** Modo: `#`. → [26.7](../lezioni/L26_interfacce.md#L26_7)
  - Sintassi: `show interfaces transceiver`
  - Esempio: `show interfaces transceiver`
  - Verifica: potenza ricevuta entro le soglie
  - Packet Tracer: il comando non esiste (26.7).
- **Voglio vedere quali MAC ha imparato lo switch.** Modo: `#`. → [12.7](../lezioni/L12_switch.md#L12_7), [60.5](../lezioni/L60_virtualizzazione.md#L60_5)
  - Sintassi: `show mac address-table`
  - Esempio: `show mac address-table interface FastEthernet0/5`
  - Verifica: leggi l'output
- **Voglio vedere quanta energia PoE è in uso.** Modo: `#`. → [29.5](../lezioni/L29_bordo_rete.md#L29_5)
  - Sintassi: `show power inline`
  - Esempio: `show power inline`
  - Verifica: leggi l'output
  - Packet Tracer: il 2960 non ha PoE e non accetta `power inline` (29.5).
- **Voglio decidere il PoE di una porta.** Modo: `(config-if)#`. → [29.5](../lezioni/L29_bordo_rete.md#L29_5)
  - Sintassi: `power inline auto` · `power inline auto max MILLIWATT` · `power inline never`
  - Esempio: `power inline auto max 15400`
  - Verifica: `show power inline`
  - Packet Tracer: il 2960 non ha PoE e non accetta `power inline` (29.5).

<a id="C_vlan"></a>

## VLAN e trunk

- **Voglio creare una VLAN.** Modo: `(config)#`, poi `(config-vlan)#`. → [27.4](../lezioni/L27_vlan.md#L27_4)
  - Sintassi: `vlan ID` · `name NOME`
  - Esempio: `vlan 10` · `name UFFICIO`
  - Verifica: `show vlan brief`
- **Voglio mettere una porta in una VLAN.** Modo: `(config-if)#`. → [27.4](../lezioni/L27_vlan.md#L27_4)
  - Sintassi: `switchport mode access` · `switchport access vlan ID`
  - Esempio: `switchport mode access` · `switchport access vlan 10`
  - Verifica: `show vlan brief`
- **Voglio controllare una porta in dettaglio.** Modo: `#`. → [27.5](../lezioni/L27_vlan.md#L27_5)
  - Sintassi: `show interfaces PORTA switchport`
  - Esempio: `show interfaces fastEthernet 0/1 switchport`
  - Verifica: *Administrative* e *Operational Mode*
- **Voglio collegare telefono e PC alla stessa porta.** Modo: `(config-if)#`. → [29.4](../lezioni/L29_bordo_rete.md#L29_4)
  - Sintassi: `switchport voice vlan ID`
  - Esempio: `switchport mode access` · `switchport access vlan 10` · `switchport voice vlan 50`
  - Verifica: `show interfaces fastEthernet 0/1 switchport`
- **Voglio configurare un trunk.** Modo: `(config-if)#`. → [28.5](../lezioni/L28_trunk.md#L28_5)
  - Sintassi: `switchport mode trunk` · `switchport trunk native vlan ID` · `switchport trunk allowed vlan ELENCO`
  - Esempio: `switchport mode trunk` · `switchport trunk native vlan 999` · `switchport trunk allowed vlan 10,20,30,40,99,999`
  - Verifica: `show interfaces trunk`
  - **Attenzione:** `allowed vlan` **sostituisce** tutto l'elenco: per aggiungere una VLAN usa `add`. La VLAN nativa deve essere uguale ai due capi.
- **Voglio aggiungere una VLAN a un trunk senza togliere le altre.** Modo: `(config-if)#`. → [28.5](../lezioni/L28_trunk.md#L28_5), [29.4](../lezioni/L29_bordo_rete.md#L29_4)
  - Sintassi: `switchport trunk allowed vlan add ID`
  - Esempio: `switchport trunk allowed vlan add 50,60`
  - Verifica: `show interfaces trunk`
- **Voglio spegnere la negoziazione del trunk (DTP).** Modo: `(config-if)#`. → [28.6](../lezioni/L28_trunk.md#L28_6)
  - Sintassi: `switchport nonegotiate`
  - Esempio: `switchport mode trunk` · `switchport nonegotiate`
  - Verifica: `show interfaces gigabitEthernet 0/1 switchport`
- **Voglio parcheggiare una porta inutilizzata.** Modo: `(config-if)#`. → [29.8](../lezioni/L29_bordo_rete.md#L29_8)
  - Sintassi: `switchport mode access` · `switchport access vlan ID` · `shutdown`
  - Esempio: `switchport mode access` · `switchport access vlan 998` · `shutdown`
  - Verifica: `show interfaces status`

<a id="C_stp"></a>

## Spanning Tree

- **Voglio usare Rapid PVST+.** Modo: `(config)#`. → [31.4](../lezioni/L31_rapid_pvst.md#L31_4)
  - Sintassi: `spanning-tree mode rapid-pvst`
  - Esempio: `spanning-tree mode rapid-pvst`
  - Verifica: `show spanning-tree summary`
- **Voglio scegliere la root e la sua riserva.** Modo: `(config)#`. → [31.4](../lezioni/L31_rapid_pvst.md#L31_4)
  - Sintassi: `spanning-tree vlan ELENCO root primary` · `spanning-tree vlan ELENCO root secondary`
  - Esempio: `spanning-tree vlan 1-4094 root primary`
  - Verifica: `show spanning-tree vlan 10` (sulla root compare `This bridge is the root`)
  - Packet Tracer: in laboratorio usa l'intervallo `1-1005` (31.8).
- **Voglio scrivere la priorità a mano (multipli di 4096).** Modo: `(config)#`. → [31.4](../lezioni/L31_rapid_pvst.md#L31_4)
  - Sintassi: `spanning-tree vlan ID priority VALORE`
  - Esempio: `spanning-tree vlan 10 priority 8192`
  - Verifica: `show spanning-tree vlan 10`
- **Voglio togliere le attese alle porte dei PC.** Modo: `(config-if)#`. → [31.5](../lezioni/L31_rapid_pvst.md#L31_5)
  - Sintassi: `spanning-tree portfast`
  - Esempio: `spanning-tree portfast`
  - Verifica: `show spanning-tree vlan 10` (tipo `P2p Edge`)
  - **Attenzione:** solo verso PC, stampanti e simili, mai verso un altro switch: si può creare un anello.
- **Voglio spegnere la porta se qualcuno ci attacca uno switch.** Modo: `(config-if)#` o `(config)#`. → [31.6](../lezioni/L31_rapid_pvst.md#L31_6)
  - Sintassi: `spanning-tree bpduguard enable` · `spanning-tree portfast bpduguard default`
  - Esempio: `spanning-tree bpduguard enable`
  - Verifica: `show running-config interface PORTA`; dopo un intervento, `show interfaces status err-disabled`
  - Packet Tracer: usa `show interfaces status`, senza `err-disabled` (31.8).
- **Voglio impedire che la root finisca dietro una porta.** Modo: `(config-if)#`. → [31.7](../lezioni/L31_rapid_pvst.md#L31_7)
  - Sintassi: `spanning-tree guard root`
  - Esempio: `spanning-tree guard root`
  - Verifica: `show spanning-tree inconsistentports`
- **Voglio proteggermi da BPDU che spariscono.** Modo: `(config-if)#`. → [31.7](../lezioni/L31_rapid_pvst.md#L31_7)
  - Sintassi: `spanning-tree guard loop`
  - Esempio: `spanning-tree guard loop`
  - Verifica: `show spanning-tree inconsistentports`
- **Voglio riattivare una porta err-disabled, tolta la causa.** Modo: `(config-if)#`. → [31.6](../lezioni/L31_rapid_pvst.md#L31_6)
  - Sintassi: `shutdown` · `no shutdown`
  - Esempio: `shutdown` · `no shutdown`
  - Verifica: `show interfaces status`
  - **Attenzione:** prima togli la causa: se resta, la porta si spegne di nuovo.
- **Voglio farla riattivare da sola dopo un po'.** Modo: `(config)#`. → [31.6](../lezioni/L31_rapid_pvst.md#L31_6), [57.5](../lezioni/L57_port_security.md#L57_5)
  - Sintassi: `errdisable recovery cause CAUSA` · `errdisable recovery interval SECONDI`
  - Esempio: `errdisable recovery cause bpduguard` · `errdisable recovery interval 300`
  - Verifica: `show errdisable recovery`
  - Packet Tracer non ha `errdisable recovery`: la porta si riaccende a mano (31.6).

<a id="C_canale"></a>

## EtherChannel e vicini

- **Voglio unire più porte in un canale LACP.** Modo: `(config-if-range)#`. → [32.5](../lezioni/L32_etherchannel.md#L32_5)
  - Sintassi: `channel-group NUMERO mode active`
  - Esempio: `channel-group 1 mode active`
  - Verifica: `show etherchannel summary` (canale `SU`, porte `P`)
- **Voglio fare un canale di livello 3.** Modo: `(config)#`, poi `(config-if-range)#` e `(config-if)#`. → [32.7](../lezioni/L32_etherchannel.md#L32_7)
  - Sintassi: `no switchport` · `channel-group NUMERO mode active` · `interface port-channel NUMERO` · `ip address INDIRIZZO MASCHERA`
  - Esempio: `no switchport` · `channel-group 2 mode active` · `interface port-channel 2` · `ip address 10.20.0.1 255.255.255.252`
  - Verifica: `show etherchannel summary` (lettere `RU`)
- **Voglio cambiare il criterio di bilanciamento.** Modo: `(config)#`. → [32.6](../lezioni/L32_etherchannel.md#L32_6)
  - Sintassi: `port-channel load-balance CRITERIO`
  - Esempio: `port-channel load-balance src-dst-ip`
  - Verifica: `show etherchannel load-balance`
- **Voglio vedere i vicini Cisco.** Modo: `#`. → [33.3](../lezioni/L33_cdp_lldp.md#L33_3)
  - Sintassi: `show cdp neighbors` · `show cdp neighbors PORTA detail`
  - Esempio: `show cdp neighbors gigabitEthernet 0/1 detail`
  - Verifica: leggi l'output
- **Voglio accendere LLDP e vedere i vicini di ogni marca.** Modo: `(config)#`, poi `#`. → [33.4](../lezioni/L33_cdp_lldp.md#L33_4)
  - Sintassi: `lldp run` · `show lldp neighbors`
  - Esempio: `lldp run`
  - Verifica: `show lldp neighbors`
- **Voglio non farmi annunciare da una porta.** Modo: `(config-if)#`. → [33.6](../lezioni/L33_cdp_lldp.md#L33_6)
  - Sintassi: `no cdp enable` · `no lldp transmit` · `no lldp receive`
  - Esempio: `no cdp enable`
  - Verifica: `show cdp neighbors`, dall'altro lato

<a id="C_l3"></a>

## Indirizzi e routing fra VLAN

- **Voglio dare un indirizzo IPv4 a un'interfaccia.** Modo: `(config-if)#`. → [35.3](../lezioni/L35_primo_router.md#L35_3)
  - Sintassi: `ip address INDIRIZZO MASCHERA` · `no shutdown`
  - Esempio: `ip address 192.168.10.161 255.255.255.224` · `no shutdown`
  - Verifica: `show ip interface brief`
- **Voglio accendere l'instradamento IPv6.** Modo: `(config)#`. → [35.6](../lezioni/L35_primo_router.md#L35_6)
  - Sintassi: `ipv6 unicast-routing`
  - Esempio: `ipv6 unicast-routing`
  - Verifica: `show ipv6 route`
- **Voglio dare gli indirizzi IPv6.** Modo: `(config-if)#`. → [35.6](../lezioni/L35_primo_router.md#L35_6)
  - Sintassi: `ipv6 address INDIRIZZO/PREFISSO` · `ipv6 address fe80::N link-local`
  - Esempio: `ipv6 address 2001:db8:4f2a:1010::1/64` · `ipv6 address fe80::1 link-local`
  - Verifica: `show ipv6 interface brief`
- **Voglio fare un router-on-a-stick.** Modo: `(config)#`, poi `(config-subif)#`. → [36.3](../lezioni/L36_inter_vlan.md#L36_3)
  - Sintassi: `interface PORTA.VLAN` · `encapsulation dot1Q VLAN` · `ip address INDIRIZZO MASCHERA`
  - Esempio: `interface GigabitEthernet0/0/1.10` · `encapsulation dot1Q 10` · `ip address 192.168.10.161 255.255.255.224`
  - Verifica: `show ip interface brief`
- **Voglio indicare la VLAN nativa sul router.** Modo: `(config-subif)#`. → [36.3](../lezioni/L36_inter_vlan.md#L36_3)
  - Sintassi: `encapsulation dot1Q VLAN native`
  - Esempio: `encapsulation dot1Q 999 native`
  - Verifica: `show running-config`
- **Voglio far instradare uno switch L3.** Modo: `(config)#`, poi `(config-if)#`. → [36.5](../lezioni/L36_inter_vlan.md#L36_5)
  - Sintassi: `ip routing` · `interface vlan ID` · `ip address INDIRIZZO MASCHERA` · `no shutdown`
  - Esempio: `ip routing` · `interface vlan 10` · `ip address 10.20.10.1 255.255.255.0` · `no shutdown`
  - Verifica: `show ip route`
  - `ip routing` è spento di fabbrica su molti switch L3, anche recenti come il Catalyst 9300: controllalo sempre.
- **Voglio trasformare una porta di switch L3 in porta di router.** Modo: `(config-if)#`. → [36.5](../lezioni/L36_inter_vlan.md#L36_5)
  - Sintassi: `no switchport`
  - Esempio: `no switchport`
  - Verifica: `show ip interface brief`
  - **Attenzione:** la porta si spegne e si riaccende, esce dalla sua VLAN e può perdere la configurazione precedente: non farlo su quella da cui sei collegato.
- **Voglio vedere le coppie IP–MAC conosciute.** Modo: `#`. → [37.8](../lezioni/L37_statiche_ipv4.md#L37_8), [38.4](../lezioni/L38_statiche_ipv6.md#L38_4)
  - Sintassi: `show ip arp` · `show ipv6 neighbors`
  - Esempio: `show ip arp`
  - Verifica: leggi l'output

<a id="C_route"></a>

## Route statiche

- **Voglio leggere la tabella, o la riga per un indirizzo.** Modo: `#`. → [34.3](../lezioni/L34_router_decide.md#L34_3), [34.5](../lezioni/L34_router_decide.md#L34_5)
  - Sintassi: `show ip route` · `show ip route INDIRIZZO`
  - Esempio: `show ip route 10.1.5.200`
  - Verifica: leggi l'output
- **Voglio scrivere la route di default.** Modo: `(config)#`. → [37.3](../lezioni/L37_statiche_ipv4.md#L37_3)
  - Sintassi: `ip route 0.0.0.0 0.0.0.0 NEXT-HOP`
  - Esempio: `ip route 0.0.0.0 0.0.0.0 192.168.10.246`
  - Verifica: `show ip route static` (riga `S*`)
- **Voglio scrivere una route di rete.** Modo: `(config)#`. → [37.5](../lezioni/L37_statiche_ipv4.md#L37_5)
  - Sintassi: `ip route RETE MASCHERA NEXT-HOP`
  - Esempio: `ip route 192.168.10.128 255.255.255.224 192.168.10.242`
  - Verifica: `show ip route static`
- **Voglio scrivere una route per un solo host.** Modo: `(config)#`. → [37.7](../lezioni/L37_statiche_ipv4.md#L37_7)
  - Sintassi: `ip route INDIRIZZO 255.255.255.255 NEXT-HOP`
  - Esempio: `ip route 203.0.113.45 255.255.255.255 10.0.2.1`
  - Verifica: `show ip route static`
- **Voglio preparare una strada di riserva (floating).** Modo: `(config)#`. → [37.7](../lezioni/L37_statiche_ipv4.md#L37_7)
  - Sintassi: `ip route RETE MASCHERA NEXT-HOP DISTANZA`
  - Esempio: `ip route 0.0.0.0 0.0.0.0 10.0.2.1 10`
  - Verifica: spegni la principale e ripeti `show ip route`
  - **Attenzione:** se il router ha anche una default che non è la riserva stessa, scrivi interfaccia **e** next hop, per esempio `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2 192.168.10.242`: con il solo next hop la principale può restare in tabella (37.6).
  - Packet Tracer non accetta interfaccia e next hop insieme in IPv4 (37.6).
- **Voglio scrivere una route IPv6.** Modo: `(config)#`. → [38.3](../lezioni/L38_statiche_ipv6.md#L38_3)
  - Sintassi: `ipv6 route PREFISSO/N NEXT-HOP`
  - Esempio: `ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2`
  - Verifica: `show ipv6 route static`
- **Voglio usare un next hop link-local.** Modo: `(config)#`. → [38.4](../lezioni/L38_statiche_ipv6.md#L38_4)
  - Sintassi: `ipv6 route PREFISSO/N INTERFACCIA LINK-LOCAL`
  - Esempio: `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1`
  - Verifica: `show ipv6 route static`
- **Voglio provare una strada partendo da un'altra rete.** Modo: `#`. → [37.4](../lezioni/L37_statiche_ipv4.md#L37_4), [65.5](../lezioni/L65_troubleshooting.md#L65_5)
  - Sintassi: `ping INDIRIZZO source INTERFACCIA`
  - Esempio: `ping 203.0.113.80 source GigabitEthernet0/0/1.10`
  - Verifica: `!!!!!`
- **Voglio cercare le perdite a tratti, o un problema di MTU.** Modo: `#`. → [65.5](../lezioni/L65_troubleshooting.md#L65_5)
  - Sintassi: `ping INDIRIZZO repeat N` · `ping INDIRIZZO size BYTE df-bit`
  - Esempio: `ping 192.168.10.130 size 1500 df-bit`
  - Verifica: percentuale di successo; `M` = pacchetto troppo grande
- **Voglio vedere i router lungo la strada.** Modo: `#`. → [65.5](../lezioni/L65_troubleshooting.md#L65_5), [21.4](../lezioni/L21_icmp_ping_traceroute.md#L21_4)
  - Sintassi: `traceroute INDIRIZZO` · `traceroute INDIRIZZO source INTERFACCIA`
  - Esempio: `traceroute 192.168.10.130`
  - Verifica: leggi l'output

<a id="C_ospf"></a>

## OSPF e gateway ridondante

- **Voglio accendere OSPFv2 con le reti.** Modo: `(config)#`, poi `(config-router)#`. → [39.7](../lezioni/L39_ospf.md#L39_7)
  - Sintassi: `router ospf PROCESSO` · `router-id ID` · `network RETE WILDCARD area AREA`
  - Esempio: `router ospf 1` · `router-id 1.1.1.1` · `network 10.0.13.0 0.0.0.3 area 0`
  - Verifica: `show ip protocols` · `show ip ospf neighbor`
- **Voglio accenderlo da dentro l'interfaccia.** Modo: `(config-if)#`. → [39.7](../lezioni/L39_ospf.md#L39_7)
  - Sintassi: `ip ospf PROCESSO area AREA`
  - Esempio: `ip ospf 1 area 0`
  - Verifica: `show ip ospf interface brief`
- **Voglio non mandare Hello verso una LAN.** Modo: `router ospf PROCESSO`, cioè `(config-router)#`. → [39.7](../lezioni/L39_ospf.md#L39_7)
  - Sintassi: `passive-interface INTERFACCIA`
  - Esempio: `passive-interface GigabitEthernet0/0/1`
  - Verifica: `show ip protocols`
- **Voglio annunciare la mia route di default.** Modo: `router ospf PROCESSO`, cioè `(config-router)#`. → [39.7](../lezioni/L39_ospf.md#L39_7)
  - Sintassi: `default-information originate`
  - Esempio: `default-information originate`
  - Verifica: `show ip route ospf` sugli altri router (riga `O*E2`)
- **Voglio distinguere le velocità sopra i 100 Mbit/s.** Modo: `router ospf PROCESSO`, cioè `(config-router)#`, su **tutti** i router. → [39.5](../lezioni/L39_ospf.md#L39_5)
  - Sintassi: `auto-cost reference-bandwidth MBIT`
  - Esempio: `auto-cost reference-bandwidth 10000`
  - Verifica: `show ip ospf interface brief`
- **Voglio cambiare il costo di una sola interfaccia.** Modo: `(config-if)#`. → [39.5](../lezioni/L39_ospf.md#L39_5)
  - Sintassi: `ip ospf cost COSTO`
  - Esempio: `ip ospf cost 50`
  - Verifica: `show ip ospf interface brief`
- **Voglio vedere i vicini e il loro stato.** Modo: `#`. → [39.8](../lezioni/L39_ospf.md#L39_8), [40.5](../lezioni/L40_ospf_reti.md#L40_5)
  - Sintassi: `show ip ospf neighbor`
  - Esempio: `show ip ospf neighbor`
  - Verifica: `FULL`, o `2WAY/DROTHER`
- **Voglio evitare l'elezione fra due soli router.** Modo: `(config-if)#`, sui **due** lati. → [40.8](../lezioni/L40_ospf_reti.md#L40_8)
  - Sintassi: `ip ospf network point-to-point`
  - Esempio: `ip ospf network point-to-point`
  - Verifica: `show ip ospf interface brief` (stato `P2P`)
  - Packet Tracer: lo stato può essere `POINT`; se i vicini non risalgono, salva e riavvia i due router (40.9).
- **Voglio decidere chi diventa DR.** Modo: `(config-if)#`. → [40.4](../lezioni/L40_ospf_reti.md#L40_4)
  - Sintassi: `ip ospf priority VALORE` sul router scelto; poi, da `#`, `clear ip ospf process` sul **DR in carica**
  - Esempio: `ip ospf priority 100` sul router scelto; poi `clear ip ospf process` sul DR in carica
  - Verifica: `show ip ospf neighbor` (ruolo `DR` o `BDR`)
  - **Attenzione:** l'elezione non si rifà da sola, e il `clear` sul router scelto non basta: trova un DR in carica e lo accetta. Se dopo il primo `clear` il router scelto è solo BDR, ripeti il comando sul nuovo DR. `clear ip ospf process` fa cadere tutte le adiacenze del router per qualche secondo: usalo solo quando un'interruzione è accettabile.
- **Voglio controllare Hello, dead e tipo di rete.** Modo: `#`. → [40.6](../lezioni/L40_ospf_reti.md#L40_6)
  - Sintassi: `show ip ospf interface INTERFACCIA`
  - Esempio: `show ip ospf interface GigabitEthernet0/0/2`
  - Verifica: uguali sui due lati
- **Voglio accendere OSPFv3.** Modo: `(config)#`, `(config-rtr)#`, poi `(config-if)#`. → [41.4](../lezioni/L41_ospfv3.md#L41_4)
  - Sintassi: `ipv6 unicast-routing` · `ipv6 router ospf PROCESSO` · `router-id ID` · `ipv6 ospf PROCESSO area AREA`
  - Esempio: `ipv6 unicast-routing` · `ipv6 router ospf 1` · `router-id 1.1.1.1` · `ipv6 ospf 1 area 0`
  - Verifica: `show ipv6 ospf neighbor`
- **Voglio vedere le route IPv6 imparate.** Modo: `#`. → [41.4](../lezioni/L41_ospfv3.md#L41_4)
  - Sintassi: `show ipv6 route ospf`
  - Esempio: `show ipv6 route ospf`
  - Verifica: leggi l'output
- **Voglio condividere il gateway con HSRP.** Modo: `(config-subif)#`. → [42.4](../lezioni/L42_hsrp_vrrp.md#L42_4)
  - Sintassi: `standby version 2` · `standby GRUPPO ip VIP` · `standby GRUPPO priority VALORE` · `standby GRUPPO preempt`
  - Esempio: `standby version 2` · `standby 10 ip 192.168.10.161` · `standby 10 priority 110` · `standby 10 preempt`
  - Verifica: `show standby brief`
- **Voglio fare lo stesso con VRRP.** Modo: `(config-subif)#`. → [42.7](../lezioni/L42_hsrp_vrrp.md#L42_7)
  - Sintassi: `vrrp GRUPPO ip VIP` · `vrrp GRUPPO priority VALORE`
  - Esempio: `vrrp 10 ip 192.168.10.161` · `vrrp 10 priority 110`
  - Verifica: `show vrrp brief`
  - Packet Tracer: solo dalla versione 9.2, per IPv4 e non su tutti gli apparati (42.8).

<a id="C_servizi"></a>

## DHCP, DNS e NAT

- **Voglio escludere gli indirizzi fissi dal DHCP.** Modo: `(config)#`, **prima** del pool. → [43.5](../lezioni/L43_dhcpv4.md#L43_5)
  - Sintassi: `ip dhcp excluded-address PRIMO ULTIMO`
  - Esempio: `ip dhcp excluded-address 192.168.10.161 192.168.10.174`
  - Verifica: `show running-config`
- **Voglio distribuire gli indirizzi.** Modo: `(config)#`, poi `(dhcp-config)#`. → [43.5](../lezioni/L43_dhcpv4.md#L43_5)
  - Sintassi: `ip dhcp pool NOME` · `network RETE MASCHERA` · `default-router GATEWAY` · `dns-server DNS` · `lease GIORNI`
  - Esempio: `ip dhcp pool UFFICIO` · `network 192.168.10.160 255.255.255.224` · `default-router 192.168.10.161` · `dns-server 192.168.10.246` · `lease 1`
  - Verifica: `show ip dhcp binding`
  - Packet Tracer: conta su `lease` e `domain-name` solo dalla 9.2 (43.9).
- **Voglio vedere quanti indirizzi restano.** Modo: `#`. → [43.6](../lezioni/L43_dhcpv4.md#L43_6)
  - Sintassi: `show ip dhcp pool` · `show ip dhcp conflict`
  - Esempio: `show ip dhcp pool`
  - Verifica: leggi l'output
- **Voglio inoltrare le richieste a un server lontano.** Modo: `(config-if)#`, lato client. → [43.7](../lezioni/L43_dhcpv4.md#L43_7)
  - Sintassi: `ip helper-address SERVER`
  - Esempio: `ip helper-address 10.50.99.10`
  - Verifica: `show ip interface GigabitEthernet0/0/1.10 | include Helper`
- **Voglio far prendere l'indirizzo al router.** Modo: `(config-if)#`. → [43.8](../lezioni/L43_dhcpv4.md#L43_8)
  - Sintassi: `ip address dhcp`
  - Esempio: `ip address dhcp`
  - Verifica: `show ip interface brief`
- **Voglio far usare un DNS al router.** Modo: `(config)#`. → [44.7](../lezioni/L44_dns.md#L44_7)
  - Sintassi: `ip domain-lookup` · `ip name-server INDIRIZZO`
  - Esempio: `ip domain-lookup` · `ip name-server 203.0.113.53`
  - Verifica: un ping verso un nome, per esempio `ping www.officinarossi.example`
- **Voglio dare un nome interno e rispondere ai client.** Modo: `(config)#`. → [44.7](../lezioni/L44_dns.md#L44_7)
  - Sintassi: `ip host NOME INDIRIZZO` · `ip dns server`
  - Esempio: `ip host gestionale.officinarossi.example 192.168.10.170` · `ip dns server`
  - Verifica: `show hosts`
  - Packet Tracer: `ip dns server` manca; usa un Server-PT (44.8).
- **Voglio dire qual è il dentro e qual è il fuori del NAT.** Modo: `(config-if)#`. → [45.5](../lezioni/L45_nat.md#L45_5)
  - Sintassi: `ip nat inside` · `ip nat outside`
  - Esempio: `ip nat outside`
  - Verifica: `show ip nat statistics`
- **Voglio mandare tutti su Internet con un solo indirizzo (PAT).** Modo: `(config)#`. → [45.5](../lezioni/L45_nat.md#L45_5)
  - Sintassi: `access-list N permit RETE WILDCARD` · `ip nat inside source list N interface INTERFACCIA overload`
  - Esempio: `access-list 1 permit 192.168.10.0 0.0.0.255` · `ip nat inside source list 1 interface GigabitEthernet0/0/0 overload`
  - Verifica: `show ip nat translations`
- **Voglio pubblicare un server (NAT statico).** Modo: `(config)#`. → [45.7](../lezioni/L45_nat.md#L45_7)
  - Sintassi: `ip nat inside source static INTERNO PUBBLICO`
  - Esempio: `ip nat inside source static 10.1.1.20 203.0.113.67`
  - Verifica: `show ip nat translations`
  - **Attenzione:** il server diventa raggiungibile da Internet: limita le porte con un'ACL o un firewall.
- **Voglio usare un gruppo di indirizzi (NAT dinamico).** Modo: `(config)#`. → [45.7](../lezioni/L45_nat.md#L45_7)
  - Sintassi: `ip nat pool NOME PRIMO ULTIMO netmask MASCHERA` · `ip nat inside source list N pool NOME`
  - Esempio: `ip nat pool BRUNI 203.0.113.68 203.0.113.70 netmask 255.255.255.248` · `ip nat inside source list 10 pool BRUNI`
  - Verifica: `show ip nat statistics`
- **Voglio togliere le traduzioni vecchie.** Modo: `#`. → [45.8](../lezioni/L45_nat.md#L45_8)
  - Sintassi: `clear ip nat translation *`
  - Esempio: `clear ip nat translation *`
  - Verifica: `show ip nat translations`
  - **Attenzione:** le connessioni in corso si interrompono.

<a id="C_gestione"></a>

## Log, ora, SNMP, copie e aggiornamenti

- **Voglio leggere i messaggi in memoria.** Modo: `#`. → [46.4](../lezioni/L46_syslog_ntp.md#L46_4)
  - Sintassi: `show logging`
  - Esempio: `show logging`
  - Verifica: leggi l'output
- **Voglio mandare i log a un server.** Modo: `(config)#`. → [46.4](../lezioni/L46_syslog_ntp.md#L46_4)
  - Sintassi: `logging host SERVER` · `logging trap LIVELLO`
  - Esempio: `logging host 192.168.10.234` · `logging trap informational`
  - Verifica: `show logging`
  - Packet Tracer: nelle versioni precedenti alla 9.2 `logging trap` potrebbe accettare solo `debugging` (46.8).
- **Voglio vedere i log nella mia sessione SSH.** Modo: `#`. → [46.4](../lezioni/L46_syslog_ntp.md#L46_4)
  - Sintassi: `terminal monitor`
  - Esempio: `terminal monitor`
  - Verifica: stacca un cavo di prova
- **Voglio impostare fuso e ora legale.** Modo: `(config)#`. → [46.5](../lezioni/L46_syslog_ntp.md#L46_5)
  - Sintassi: `clock timezone NOME ORE MINUTI` · `clock summer-time NOME recurring …`
  - Esempio: `clock timezone CET 1 0` · `clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00`
  - Verifica: `show clock detail`
  - Packet Tracer: `clock timezone` c'è; non contare su `clock summer-time` (46.8).
- **Voglio scrivere data, ora e fuso nei log.** Modo: `(config)#`. → [46.5](../lezioni/L46_syslog_ntp.md#L46_5)
  - Sintassi: `service timestamps log datetime msec localtime show-timezone`
  - Esempio: `service timestamps log datetime msec localtime show-timezone`
  - Verifica: `show logging`
- **Voglio sincronizzare l'orologio.** Modo: `(config)#`. → [46.6](../lezioni/L46_syslog_ntp.md#L46_6)
  - Sintassi: `ntp server INDIRIZZO`
  - Esempio: `ntp server 203.0.113.123 prefer`
  - Verifica: `show ntp associations` · `show ntp status`
  - Packet Tracer: funziona sui router; sul 2960 può mancare prima della 9.2, e allora usa `clock set` (46.8).
- **Voglio far leggere l'apparato con SNMPv2c.** Modo: `(config)#`. → [47.5](../lezioni/L47_snmp.md#L47_5)
  - Sintassi: `snmp-server community PAROLA RO ACL`
  - Esempio: `snmp-server community Esempio-Solo-Lab-7 RO 10`
  - Verifica: una lettura di prova dal programma di gestione; `show running-config | include snmp-server`
  - Packet Tracer: non accetta il numero dell'ACL dopo `RO` (47.8).
  - **Attenzione:** la parola viaggia in chiaro: usa sempre un'ACL e mai `RW`. Se puoi, scegli SNMPv3.
- **Voglio usare SNMPv3 cifrato.** Modo: `(config)#`. → [47.6](../lezioni/L47_snmp.md#L47_6)
  - Sintassi: `snmp-server view NOME iso included` · `snmp-server group GRUPPO v3 priv read VISTA access ACL` · `snmp-server user UTENTE GRUPPO v3 auth sha CHIAVE priv aes 128 CHIAVE`
  - Esempio: `snmp-server view TUTTO iso included` · `snmp-server group GESTIONE v3 priv read TUTTO access 10` · `snmp-server user pannello GESTIONE v3 auth sha Esempio-Solo-Lab-8 priv aes 128 Esempio-Solo-Lab-9`
  - Verifica: `show snmp user` (di norma gli utenti non compaiono in `show running-config`: su un altro apparato vanno ricreati a mano)
  - Packet Tracer: solo dalla 9.2 (47.8).
- **Voglio copiare la configurazione su un server.** Modo: `#`. → [48.4](../lezioni/L48_configurazioni_software.md#L48_4)
  - Sintassi: `copy running-config scp://UTENTE@SERVER/FILE` · `copy running-config sftp:` (per `sftp:` prima, in `(config)#`: `ip ssh source-interface INTERFACCIA`)
  - Esempio: `copy running-config scp://backup@192.168.10.234/r1-officina-2027-07-16.cfg`
  - Verifica: il file sul server, aperto e letto fino a `end`
  - **Attenzione:** non scrivere la password nell'indirizzo: lascia che il router la chieda.
- **Voglio ripristinarla su un router nuovo e vuoto.** Modo: `#`. → [48.4](../lezioni/L48_configurazioni_software.md#L48_4)
  - Sintassi: `copy scp://UTENTE@SERVER/FILE startup-config` · `reload`
  - Esempio: `copy scp://backup@192.168.10.234/r1-officina-2027-07-16.cfg startup-config` · `reload`
  - Verifica: `show startup-config` prima di riavviare, `show ip interface brief` dopo
  - **Attenzione:** alla domanda `Save?` rispondi **no**, altrimenti sovrascrivi il file appena copiato. Poi rigenera le chiavi SSH, ricrea gli utenti SNMPv3 con autenticazione (di norma il file non li contiene) e accendi le interfacce.
- **Voglio tenere le versioni sull'apparato.** Modo: `(config)#`, poi `(config-archive)#`. → [48.5](../lezioni/L48_configurazioni_software.md#L48_5)
  - Sintassi: `mkdir flash:CARTELLA` (da `#`) · `archive` · `path flash:CARTELLA/$h` · `maximum N` · `write-memory`
  - Esempio: `mkdir flash:archivio` · `archive` · `path flash:archivio/$h` · `maximum 10` · `write-memory`
  - Verifica: `show archive`
  - Packet Tracer non ha `archive` né `configure replace` (lezione 67).
- **Voglio sostituire tutta la configurazione in uso.** Modo: `#`. → [48.5](../lezioni/L48_configurazioni_software.md#L48_5)
  - Sintassi: `show archive config differences flash:FILE` · `configure replace flash:FILE`
  - Esempio: `configure replace flash:archivio/R2-OFFICINA-Jul-16-15-44-31.207-CEST-0`
  - Verifica: di nuovo `show archive config differences flash:FILE`: nessuna differenza
  - Packet Tracer non ha `archive` né `configure replace` (lezione 67).
  - **Attenzione:** toglie anche le righe che nel file non ci sono. Leggi prima le differenze e lavora dalla console, se puoi.
- **Voglio avere un paracadute mentre lavoro a distanza.** Modo: `#`. → [48.5](../lezioni/L48_configurazioni_software.md#L48_5)
  - Sintassi: `reload in MINUTI` · `reload cancel`
  - Esempio: `reload in 15`
  - Verifica: a lavoro riuscito: `reload cancel`
  - **Attenzione:** se IOS chiede di salvare, rispondi **no**: così il riavvio riporta alla configurazione di prima. Se tutto va bene, ricordati `reload cancel` e poi salva.
- **Voglio copiare un'immagine nuova sull'apparato.** Modo: `#`. → [48.6](../lezioni/L48_configurazioni_software.md#L48_6)
  - Sintassi: `dir flash:` · `copy scp: flash:`
  - Esempio: `dir flash:` · `copy scp: flash:`
  - Verifica: `dir flash:` mostra il file con la dimensione giusta
  - **Attenzione:** controlla prima lo spazio libero e non cancellare l'immagine in uso.
- **Voglio controllare che l'immagine sia integra.** Modo: `#`. → [48.6](../lezioni/L48_configurazioni_software.md#L48_6)
  - Sintassi: `verify /md5 flash:FILE IMPRONTA`
  - Esempio: `verify /md5 flash:c1100-universalk9.17.12.04.SPA.bin 94a93e0a15dcb95e0929b9d489ec7dbe`
  - Verifica: `Verified`
  - L'impronta qui sopra è solo d'esempio: per un'immagine vera usa quella che Cisco pubblica per il tuo file.
- **Voglio scegliere l'immagine di avvio.** Modo: `(config)#`. → [48.6](../lezioni/L48_configurazioni_software.md#L48_6)
  - Sintassi: `no boot system` · `boot system flash:NUOVA` · `boot system flash:VECCHIA`
  - Esempio: `no boot system` · `boot system flash:c1100-universalk9.17.12.04.SPA.bin` · `boot system flash:c1100-universalk9.17.09.04a.SPA.bin`
  - Verifica: salva, poi `show bootvar`
  - Packet Tracer: sul 2960 prova `boot system flash NOME`, con lo spazio; se lo rifiuta, `boot system NOME` (48.8).
  - **Attenzione:** verifica prima l'impronta del file e lascia la vecchia immagine come seconda scelta: un nome sbagliato può impedire l'avvio.

<a id="C_sicurezza"></a>

## AAA, ACL e porte

- **Voglio accendere AAA con un server e una riserva locale.** Modo: `(config)#`. → [54.6](../lezioni/L54_aaa.md#L54_6)
  - Sintassi: `aaa new-model` · `aaa authentication login default group GRUPPO local`
  - Esempio: `aaa new-model` · `aaa authentication login default group GESTIONE-TACACS local`
  - Verifica: un accesso vero da una seconda sessione; prima, se la tua versione lo accetta, `test aaa group GESTIONE-TACACS consulente Esempio-Solo-Lab-7 legacy` (sull'uso con TACACS+ la documentazione di Cisco non è uniforme)
  - **Attenzione:** crea prima un utente locale, indica il server e tieni aperta la sessione in corso: `aaa new-model` cambia subito il modo di entrare.
- **Voglio indicare il server TACACS+.** Modo: `(config)#`, poi i sottomodi. → [54.6](../lezioni/L54_aaa.md#L54_6)
  - Sintassi: `tacacs server NOME` · `address ipv4 INDIRIZZO` · `key CHIAVE` · `aaa group server tacacs+ GRUPPO` · `server name NOME`
  - Esempio: `tacacs server SRV-GESTIONE` · `address ipv4 192.168.10.234` · `key Esempio-Chiave-Lab-2` · `aaa group server tacacs+ GESTIONE-TACACS` · `server name SRV-GESTIONE`
  - Verifica: `show tacacs`
  - Packet Tracer: prima della 9.2 si scrive `tacacs-server host INDIRIZZO key CHIAVE`, sui router (54.8).
- **Voglio indicare un server RADIUS.** Modo: `(config)#`, poi i sottomodi. → [54.6](../lezioni/L54_aaa.md#L54_6)
  - Sintassi: `radius server NOME` · `address ipv4 INDIRIZZO auth-port 1812 acct-port 1813` · `key CHIAVE` · `aaa group server radius GRUPPO` · `server name NOME`
  - Esempio: `radius server SRV-GESTIONE-R` · `address ipv4 192.168.10.234 auth-port 1812 acct-port 1813` · `key Esempio-Chiave-Lab-3` · `aaa group server radius GESTIONE-RADIUS` · `server name SRV-GESTIONE-R`
  - Verifica: `test aaa group GESTIONE-RADIUS UTENTE PASSWORD legacy`
  - Packet Tracer: prima della 9.2 si scrive `radius-server host INDIRIZZO auth-port PORTA key CHIAVE`, sui router, con la stessa porta usata dal server AAA, per esempio la vecchia 1645 (54.8).
- **Voglio tenere la console indipendente dal server.** Modo: `(config)#`, poi `(config-line)#`. → [54.7](../lezioni/L54_aaa.md#L54_7)
  - Sintassi: `aaa authentication login LISTA local` · `login authentication LISTA`
  - Esempio: `aaa authentication login CONSOLE local` · `line console 0` · `login authentication CONSOLE`
  - Verifica: accesso in console a server spento
- **Voglio bloccare un'origine (ACL standard).** Modo: `(config)#`, poi `(config-std-nacl)#`. → [55.4](../lezioni/L55_acl_standard.md#L55_4)
  - Sintassi: `ip access-list standard NOME` · `deny RETE WILDCARD` · `permit any`
  - Esempio: `ip access-list standard PROVA` · `deny 192.168.10.192 0.0.0.15` · `permit any`
  - Verifica: `show access-lists PROVA`
- **Voglio filtrare per protocollo e porta (ACL estesa).** Modo: `(config)#`, poi `(config-ext-nacl)#`. → [56.4](../lezioni/L56_acl_estese.md#L56_4)
  - Sintassi: `ip access-list extended NOME` · `permit PROTOCOLLO ORIGINE DESTINAZIONE eq PORTA`
  - Esempio: `ip access-list extended MAGAZZINO-IN` · `permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443`
  - Verifica: `show access-lists MAGAZZINO-IN`
  - **Attenzione:** in fondo c'è un `deny` implicito: tutto ciò che non permetti viene scartato.
- **Voglio scrivere un'ACL estesa numerata.** Modo: `(config)#`. → [56.4](../lezioni/L56_acl_estese.md#L56_4)
  - Sintassi: `access-list NUMERO permit PROTOCOLLO ORIGINE DESTINAZIONE eq PORTA`
  - Esempio: `access-list 110 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443`
  - Verifica: `show access-lists 110`
  - **Attenzione:** `no access-list 110` cancella l'ACL intera, non una riga.
- **Voglio applicare un'ACL a un'interfaccia.** Modo: `(config-if)#`. → [55.5](../lezioni/L55_acl_standard.md#L55_5), [56.5](../lezioni/L56_acl_estese.md#L56_5)
  - Sintassi: `ip access-group NOME in` · `ip access-group NOME out`
  - Esempio: `ip access-group MAGAZZINO-IN in`
  - Verifica: `show ip interface INTERFACCIA` (dice dove e in che direzione è applicata)
  - **Attenzione:** a distanza, controlla che l'ACL permetta la tua sessione prima di applicarla.
- **Voglio inserire o togliere una riga.** Modo: `ip access-list extended NOME`, cioè `(config-ext-nacl)#`. → [56.4](../lezioni/L56_acl_estese.md#L56_4), [55.7](../lezioni/L55_acl_standard.md#L55_7)
  - Sintassi: `NUMERO permit …` · `no NUMERO`
  - Esempio: `15 permit icmp 192.168.10.192 0.0.0.15 host 192.168.10.170 echo`
  - Verifica: `show access-lists MAGAZZINO-IN`
- **Voglio filtrare IPv6.** Modo: `(config)#`, `(config-ipv6-acl)#`, poi `(config-if)#`. → [56.8](../lezioni/L56_acl_estese.md#L56_8)
  - Sintassi: `ipv6 access-list NOME` · `permit PROTOCOLLO ORIGINE DESTINAZIONE eq PORTA` · `ipv6 traffic-filter NOME in`
  - Esempio: `ipv6 access-list MAGAZZINO-IN-V6` · `permit tcp 2001:db8:4f2a:1030::/64 host 2001:db8:4f2a:1010::10 eq 443` · `deny ipv6 2001:db8:4f2a:1030::/64 2001:db8:4f2a:1010::/64` · `permit ipv6 any any` · `ipv6 traffic-filter MAGAZZINO-IN-V6 in`
  - Verifica: `show ipv6 access-list`
  - **Attenzione:** se scrivi `deny ipv6 any any` in fondo, metti prima `permit icmp any any nd-na` e `permit icmp any any nd-ns`: senza, si rompe il Neighbor Discovery. I due permessi impliciti che di solito lo salvano non ci sono su tutte le piattaforme.
- **Voglio limitare i MAC di una porta.** Modo: `(config-if)#`. → [57.3](../lezioni/L57_port_security.md#L57_3)
  - Sintassi: `switchport mode access` · `switchport port-security maximum N` · `switchport port-security mac-address sticky` · `switchport port-security violation MODO` · `switchport port-security`
  - Esempio: `switchport mode access` · `switchport port-security maximum 1` · `switchport port-security mac-address sticky` · `switchport port-security violation shutdown` · `switchport port-security`
  - Verifica: `show port-security interface GigabitEthernet1/0/7`
  - **Attenzione:** con `violation shutdown` un secondo dispositivo spegne la porta. Dietro un telefono con PC serve un massimo più alto.
- **Voglio mettere un tetto al broadcast.** Modo: `(config-if)#`. → [57.7](../lezioni/L57_port_security.md#L57_7)
  - Sintassi: `storm-control broadcast level ALTA BASSA` · `storm-control action trap`
  - Esempio: `storm-control broadcast level 5.00 3.00` · `storm-control action trap`
  - Verifica: `show storm-control GigabitEthernet1/0/7 broadcast`
  - Packet Tracer: sul 2960 solo `storm-control broadcast level N`, con una soglia e senza azioni; verifica con `show storm-control broadcast` (57.8).
- **Voglio fermare i server DHCP abusivi.** Modo: `(config-if)#` e `(config)#`. → [58.3](../lezioni/L58_snooping_dai.md#L58_3)
  - Sintassi: `interface PORTA` · `ip dhcp snooping trust` · `ip dhcp snooping vlan ELENCO` · `ip dhcp snooping`
  - Esempio: `interface GigabitEthernet1/0/23` · `ip dhcp snooping trust` · `ip dhcp snooping vlan 10` · `ip dhcp snooping`
  - Verifica: `show ip dhcp snooping` · `show ip dhcp snooping binding`
  - **Attenzione:** rendi fidate prima le porte verso il server DHCP e i trunk da cui arrivano le risposte, altrimenti nessuno riceve più indirizzi.
- **Voglio togliere l'opzione 82.** Modo: `(config)#`. → [58.5](../lezioni/L58_snooping_dai.md#L58_5)
  - Sintassi: `no ip dhcp snooping information option`
  - Esempio: `no ip dhcp snooping information option`
  - Verifica: `show ip dhcp snooping`, e i client ricevono l'indirizzo
- **Voglio controllare gli ARP (DAI).** Modo: `(config-if)#`, poi `(config)#`. → [58.6](../lezioni/L58_snooping_dai.md#L58_6)
  - Sintassi: `interface PORTA` · `ip arp inspection trust` · `ip arp inspection vlan ELENCO`
  - Esempio: `interface Port-channel1` · `ip arp inspection trust` · `ip arp inspection vlan 10,20,30,50`
  - Verifica: `show ip arp inspection statistics vlan 10`
  - Packet Tracer accetta i comandi, ma può non scartare gli ARP falsi (58.8).
  - **Attenzione:** prima accendi lo snooping e aspetta che il registro si riempia, prepara le ACL ARP per gli indirizzi fissi e rendi fidati i trunk. Al contrario, fermi i PC.
- **Voglio ammettere un indirizzo fisso con la DAI.** Modo: `(config-arp-nacl)#`, poi `(config)#`. → [58.6](../lezioni/L58_snooping_dai.md#L58_6)
  - Sintassi: `arp access-list NOME` · `permit ip host IP mac host MAC` · `ip arp inspection filter NOME vlan ID`
  - Esempio: `arp access-list STATICI-UFFICIO` · `permit ip host 192.168.10.171 mac host a45e.600b.3c9f` · `ip arp inspection filter STATICI-UFFICIO vlan 10`
  - Verifica: `show ip arp inspection vlan 10`
  - Packet Tracer non ha le ACL ARP (58.6).
- **Voglio scartare i falsi annunci IPv6.** Modo: `(config)#`, `(config-nd-raguard)#`, poi `(config-if)#`. → [58.7](../lezioni/L58_snooping_dai.md#L58_7)
  - Sintassi: `ipv6 nd raguard policy NOME` · `device-role host` · `ipv6 nd raguard attach-policy NOME`
  - Esempio: `ipv6 nd raguard policy PORTE-HOST` · `device-role host` · `ipv6 nd raguard attach-policy PORTE-HOST`
  - Verifica: `show ipv6 nd raguard policy PORTE-HOST`
  - Packet Tracer non ha la RA guard sul 2960; dalla versione 9.2 c'è sul C9200L (58.7).
  - **Attenzione:** non applicare questa politica alla porta verso il router: i suoi annunci verrebbero scartati.
- **Voglio vedere se il tunnel IPsec è su.** Modo: `#`. → [59.6](../lezioni/L59_vpn_ipsec.md#L59_6)
  - Sintassi: `show crypto ikev2 sa` · `show crypto ipsec sa`
  - Esempio: `show crypto ikev2 sa`
  - Verifica: `READY`; contatori che crescono
  - Packet Tracer non ha IKEv2 né le interfacce VTI (59.8).

<a id="C_diagnosi"></a>

## Catturare il traffico

- **Voglio copiare il traffico di una porta su un'altra (SPAN).** Modo: `(config)#`. → [65.6](../lezioni/L65_troubleshooting.md#L65_6)
  - Sintassi: `monitor session N source interface PORTA both` · `monitor session N destination interface PORTA`
  - Esempio: `monitor session 1 source interface FastEthernet0/6 both` · `monitor session 1 destination interface FastEthernet0/12`
  - Verifica: `show monitor session 1`
  - Packet Tracer: sul 2960 c'è nella 9.2; guarda le copie con uno *Sniffer*. Se `both` è rifiutato, toglilo (65.9).
  - **Attenzione:** la porta di destinazione smette di funzionare come porta normale. Alla fine togli la sessione con `no monitor session 1`. Cattura solo con il permesso di chi gestisce la rete.
- **Voglio scoprire chi ha cambiato la configurazione, e quando.** Modo: `#`. → [65.4](../lezioni/L65_troubleshooting.md#L65_4), [46.2](../lezioni/L46_syslog_ntp.md#L46_2)
  - Sintassi: `show logging | include CONFIG_I`
  - Esempio: `show logging | include CONFIG_I|UPDOWN|ADJCHG`
  - Verifica: leggi l'output

<a id="C_oltre"></a>

## Oltre l'esame: OSPF multi-area, BGP e QoS

- **Voglio riassumere le reti di un'area (sull'ABR).** Modo: `(config-router)#`. → [69.6](../lezioni/L69_ospf_multiarea.md#L69_6)
  - Sintassi: `area AREA range RETE MASCHERA`
  - Esempio: `area 1 range 172.16.0.0 255.255.252.0`
  - Verifica: `show ip route ospf` su un router di un'altra area (riga `O IA`)
  - In Packet Tracer `area … range` può mancare o funzionare a metà (69.9).
- **Voglio vedere gli LSA.** Modo: `#`. → [69.4](../lezioni/L69_ospf_multiarea.md#L69_4)
  - Sintassi: `show ip ospf database`
  - Esempio: `show ip ospf database`
  - Verifica: leggi l'output
- **Voglio aprire una sessione BGP.** Modo: `(config)#`, poi `(config-router)#`. → [70.6](../lezioni/L70_bgp.md#L70_6)
  - Sintassi: `router bgp ASN` · `neighbor IP remote-as ASN`
  - Esempio: `router bgp 64496` · `neighbor 198.51.100.38 remote-as 64500`
  - Verifica: `show ip bgp summary`
- **Voglio annunciare il mio prefisso.** Modo: `(config-router)#`. → [70.6](../lezioni/L70_bgp.md#L70_6)
  - Sintassi: `network RETE mask MASCHERA`
  - Esempio: `network 192.0.2.0 mask 255.255.255.0`
  - Verifica: `show ip bgp`
  - **Attenzione:** `network` funziona solo se la tabella di routing contiene quella rete con la stessa maschera.
- **Voglio non far passare il traffico di altri.** Modo: `(config)#`, poi `(config-router)#`. → [70.8](../lezioni/L70_bgp.md#L70_8)
  - Sintassi: `ip prefix-list NOME seq N permit PREFISSO` · `neighbor IP prefix-list NOME out` (verso **ogni** provider); poi, da `#`, `clear ip bgp * soft out`
  - Esempio: `ip prefix-list SOLO-NOSTRI seq 5 permit 192.0.2.0/24` · `neighbor 198.51.100.38 prefix-list SOLO-NOSTRI out` · `neighbor 198.51.100.202 prefix-list SOLO-NOSTRI out`; poi, da `#`, `clear ip bgp * soft out`
  - Verifica: `show ip bgp neighbors 198.51.100.202 advertised-routes`
  - Nella maggior parte delle versioni di Packet Tracer manca `neighbor … prefix-list` (lezione 70).
  - **Attenzione:** scrivi sempre `soft out`: `clear ip bgp *` da solo chiude tutte le sessioni.
- **Voglio riconoscere un tipo di traffico.** Modo: `(config)#`, poi `(config-cmap)#`. → [71.8](../lezioni/L71_qos.md#L71_8)
  - Sintassi: `class-map match-any NOME` · `match dscp VALORE`
  - Esempio: `class-map match-any VOCE` · `match dscp ef`
  - Verifica: `show class-map`
  - Packet Tracer: `match ip dscp ef`, un valore per riga (71.10).
- **Voglio dare la precedenza alla voce.** Modo: `(config)#`, `(config-pmap)#`, poi `(config-pmap-c)#`. → [71.8](../lezioni/L71_qos.md#L71_8)
  - Sintassi: `policy-map NOME` · `class CLASSE` · `priority percent N`
  - Esempio: `policy-map CODE-WAN` · `class VOCE` · `priority percent 10`
  - Verifica: `show policy-map CODE-WAN`
- **Voglio applicare la politica all'uscita.** Modo: `(config)#`, `(config-pmap-c)#`, poi `(config-if)#`. → [71.8](../lezioni/L71_qos.md#L71_8)
  - Sintassi: `policy-map ESTERNA` · `class class-default` · `shape average BIT-AL-SECONDO` · `service-policy INTERNA` · `service-policy output ESTERNA`
  - Esempio: `policy-map WAN-USCITA` · `class class-default` · `shape average 19000000` · `service-policy CODE-WAN` · `interface GigabitEthernet0/0/0` · `service-policy output WAN-USCITA`
  - Verifica: `show policy-map interface GigabitEthernet0/0/0 output`
- **Voglio far autenticare chi si collega a una porta (802.1X).** Modo: `(config)#`, poi `(config-if)#`. → [73.4](../lezioni/L73_sicurezza_avanzata.md#L73_4), [73.5](../lezioni/L73_sicurezza_avanzata.md#L73_5)
  - Sintassi: globale: `aaa new-model` · server e gruppo RADIUS · `aaa authentication dot1x default group GRUPPO` · `aaa authorization network default group GRUPPO` · `dot1x system-auth-control`; sulla porta: `switchport mode access` · `authentication open` · `mab` · `dot1x pae authenticator` · `authentication port-control auto`
  - Esempio: `aaa authentication dot1x default group ACCESSO-PORTE` · `aaa authorization network default group ACCESSO-PORTE` · `dot1x system-auth-control` · `interface GigabitEthernet1/0/1` · `switchport mode access` · `authentication open` · `mab` · `dot1x pae authenticator` · `authentication port-control auto`
  - Verifica: `show authentication sessions interface GigabitEthernet1/0/1 details`
  - Packet Tracer: 802.1X c'è solo in parte, senza MAB: provalo su uno switch vero (73.5).
  - **Attenzione:** comincia da una sola porta e con `authentication open`, che osserva senza bloccare chi non si autentica; toglilo quando i risultati sono giusti. Sulla stessa porta non usare anche la port security.
- **Voglio contare chi consuma la banda (Flexible NetFlow).** Modo: `(config)#`, poi i sottomodi. → [75.3](../lezioni/L75_osservare.md#L75_3), [75.4](../lezioni/L75_osservare.md#L75_4)
  - Sintassi: `flow record NOME` · `match …` · `collect …` · `flow exporter NOME` · `destination COLLETTORE` · `flow monitor NOME` · `record NOME` · `exporter NOME` · `ip flow monitor NOME input`
  - Esempio: `flow record CONVERSAZIONI` · `match ipv4 source address` · `match ipv4 destination address` · `match ipv4 protocol` · `match transport source-port` · `match transport destination-port` · `match interface input` · `collect counter bytes long` · `collect counter packets long` · `collect timestamp absolute first` · `collect timestamp absolute last` · `flow exporter VERSO-SRV` · `destination 192.168.10.234` · `source GigabitEthernet0/0/1.99` · `transport udp 2055` · `flow monitor CHI-CONSUMA` · `record CONVERSAZIONI` · `exporter VERSO-SRV` · `interface GigabitEthernet0/0/1.10` · `ip flow monitor CHI-CONSUMA input`
  - Verifica: `show flow monitor CHI-CONSUMA cache sort highest counter bytes long top 5`; se la tua versione non accetta `sort`, `show flow monitor CHI-CONSUMA cache`
  - Packet Tracer non conosce Flexible NetFlow in tutti i modelli: usa la forma classica (75.8).
- **Voglio usare la forma classica di NetFlow.** Modo: `(config-if)#`, poi `(config)#`. → [75.8](../lezioni/L75_osservare.md#L75_8)
  - Sintassi: `ip flow ingress` · `ip flow-export destination COLLETTORE PORTA` · `ip flow-export version 9`
  - Esempio: `ip flow ingress` · `ip flow-export destination 192.168.10.180 9996` · `ip flow-export version 9`
  - Verifica: il collettore riceve le righe

---

[← Appendice B · Tavole](B_tavole.md) · [Indice](../README.md#indice) · [Appendice D · Gli obiettivi d'esame CCNA v2.0 →](D_obiettivi.md)
