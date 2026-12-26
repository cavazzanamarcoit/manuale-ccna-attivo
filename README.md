# Manuale CCNA attivo

**Accademia Attiva** · versione 0.9.2 in italiano · dicembre 2026

Un manuale gratuito per preparare da zero l'esame **CCNA 200-301 v2.0**. Segui la rete dell'Officina Rossi mentre cresce: da tre computer e una scatoletta del provider fino a più sedi, Wi-Fi, sicurezza e automazione.

Si impara provando: ogni lezione fa domande prima di spiegare, propone esempi da completare e finisce con una verifica con soluzioni ragionate.

*In English: a free, active-learning handbook for the CCNA 200-301 v2.0 exam. This edition is in Italian; the English edition is the [CCNA Active Handbook](https://github.com/cavazzanamarcoit/ccna-active-handbook).*

## Che cosa contiene

- 76 lezioni e 6 appendici, con glossario, tavole, comandi, obiettivi d'esame e guida ai guasti
- 190 figure
- domande, esercizi e verifiche con soluzioni in ogni lezione
- 8 laboratori integrati

## Come leggerlo

| Formato | Quando usarlo |
| --- | --- |
| **PDF** | computer, tablet e stampa |
| **EPUB** | telefono ed e-reader |
| **Markdown** | lettura qui nel browser |

PDF ed EPUB si scaricano dalla sezione [Releases](https://github.com/cavazzanamarcoit/manuale-ccna-attivo/releases). Per leggere subito, comincia dalla [Lezione 1](lezioni/L01_come_usare_il_libro.md).

## A che punto è

È una versione **0.9.2**: il testo è completo, ma cerchiamo lettori che lo mettano alla prova.

- **Intelligenza artificiale.** Testo, figure e domande sono stati preparati e controllati con l'aiuto dell'AI, confrontandoli con 600 fonti registrate. Una persona esperta non li ha ancora riletti per intero.
- **Laboratori.** Non sono stati eseguiti su apparati o in Packet Tracer: configurazioni e risultati sono simulati con programmi o verificati sulla documentazione. Se il tuo output è diverso, vale quello che vedi tu.
- **Esame.** Prima di iscriverti controlla sempre il programma aggiornato sul sito di Cisco.

Hai trovato un errore? [Ecco come segnalarlo](CONTRIBUTING.md): è l'aiuto più utile che puoi dare.

## Indice

### Parte 0 · Prima di cominciare

- [Lezione 1 · Come usare questo libro (e come si impara davvero)](lezioni/L01_come_usare_il_libro.md)
- [Lezione 2 · Il tuo laboratorio](lezioni/L02_il_tuo_laboratorio.md)

### Parte I · Il linguaggio delle macchine

- [Lezione 3 · Che cos'è una rete](lezioni/L03_che_cos_e_una_rete.md)
- [Lezione 4 · Bit, byte e numeri binari](lezioni/L04_bit_byte_binario.md)
- [Lezione 5 · Esadecimale](lezioni/L05_esadecimale.md)
- [Lezione 6 · Velocità e misure](lezioni/L06_velocita_e_misure.md)

### Parte II · Come viaggiano i messaggi

- [Lezione 7 · Regole condivise: protocolli e livelli](lezioni/L07_protocolli_e_livelli.md)
- [Lezione 8 · Dispositivi e topologie](lezioni/L08_dispositivi_e_topologie.md)
- [Lezione 9 · Il rame: segnali, cavi e connettori](lezioni/L09_rame.md)
- [Lezione 10 · La fibra e i moduli](lezioni/L10_fibra_e_moduli.md)
- [Lezione 11 · Ethernet: il frame e il MAC](lezioni/L11_ethernet_frame_mac.md)
- [Lezione 12 · Come uno switch impara e inoltra](lezioni/L12_switch.md)

### Parte III · Indirizzi e destinazioni

- [Lezione 13 · IPv4: indirizzo, maschera e gateway](lezioni/L13_ipv4.md)
- [Lezione 14 · Pubblici, privati e speciali](lezioni/L14_indirizzi_speciali.md)
- [Lezione 15 · Subnetting 1: trovare rete, broadcast e host](lezioni/L15_subnetting_1.md)
- [Lezione 16 · Subnetting 2: dividere una rete](lezioni/L16_subnetting_2.md)
- [Lezione 17 · Subnetting 3: VLSM e piano di indirizzi](lezioni/L17_subnetting_3.md)
- [Lezione 18 · IPv6: perché e come si scrive](lezioni/L18_ipv6.md)
- [Lezione 19 · IPv6: prefissi e assegnazione](lezioni/L19_ipv6_prefissi.md)
- [Lezione 20 · ARP: dall'IP al MAC](lezioni/L20_arp.md)
- [Lezione 21 · ICMP, ping, traceroute e Neighbor Discovery](lezioni/L21_icmp_ping_traceroute.md)
- [Lezione 22 · TCP e UDP](lezioni/L22_tcp_udp.md)
- [Lezione 23 · Il client: configurare e controllare](lezioni/L23_client.md)

### Parte IV · Le mani sugli apparati

- [Lezione 24 · Primo incontro con Cisco IOS](lezioni/L24_ios.md)
- [Lezione 25 · Configurazione di base e accesso SSH](lezioni/L25_configurazione_base_ssh.md)
- [Lezione 26 · Interfacce: stato, velocità, duplex ed errori](lezioni/L26_interfacce.md)
- [Lezione 27 · VLAN e porte di accesso](lezioni/L27_vlan.md)
- [Lezione 28 · Trunk 802.1Q](lezioni/L28_trunk.md)
- [Lezione 29 · Collegare il bordo della rete](lezioni/L29_bordo_rete.md)
- [Lezione 30 · Perché servono STP e la root](lezioni/L30_stp.md)
- [Lezione 31 · Rapid PVST+ in pratica](lezioni/L31_rapid_pvst.md)
- [Lezione 32 · EtherChannel e LACP](lezioni/L32_etherchannel.md)
- [Lezione 33 · CDP e LLDP](lezioni/L33_cdp_lldp.md)

### Parte V · Trovare la strada

- [Lezione 34 · Come decide un router](lezioni/L34_router_decide.md)
- [Lezione 35 · Primo router e collegamenti L3](lezioni/L35_primo_router.md)
- [Lezione 36 · Routing fra VLAN](lezioni/L36_inter_vlan.md)
- [Lezione 37 · Route statiche IPv4](lezioni/L37_statiche_ipv4.md)
- [Lezione 38 · Route statiche IPv6](lezioni/L38_statiche_ipv6.md)
- [Lezione 39 · OSPF: come i router si parlano](lezioni/L39_ospf.md)
- [Lezione 40 · OSPFv2: punto-punto e broadcast](lezioni/L40_ospf_reti.md)
- [Lezione 41 · OSPFv3 per IPv6](lezioni/L41_ospfv3.md)
- [Lezione 42 · HSRP e VRRP](lezioni/L42_hsrp_vrrp.md)

### Parte VI · Servizi che fanno funzionare tutto

- [Lezione 43 · DHCPv4](lezioni/L43_dhcpv4.md)
- [Lezione 44 · DNS](lezioni/L44_dns.md)
- [Lezione 45 · NAT e PAT](lezioni/L45_nat.md)
- [Lezione 46 · Syslog e orologi](lezioni/L46_syslog_ntp.md)
- [Lezione 47 · SNMP](lezioni/L47_snmp.md)
- [Lezione 48 · Gestire configurazioni e software](lezioni/L48_configurazioni_software.md)

### Parte VII · Senza fili

- [Lezione 49 · Onde radio e Wi-Fi](lezioni/L49_wifi_radio.md)
- [Lezione 50 · Architetture wireless](lezioni/L50_architetture_wireless.md)
- [Lezione 51 · Sicurezza Wi-Fi](lezioni/L51_sicurezza_wifi.md)
- [Lezione 52 · Client che non si connettono](lezioni/L52_client_non_connessi.md)

### Parte VIII · Difendere la rete

- [Lezione 53 · Pensare la sicurezza](lezioni/L53_sicurezza_concetti.md)
- [Lezione 54 · AAA con TACACS+ e RADIUS](lezioni/L54_aaa.md)
- [Lezione 55 · ACL standard](lezioni/L55_acl_standard.md)
- [Lezione 56 · ACL estese](lezioni/L56_acl_estese.md)
- [Lezione 57 · Port security e storm control](lezioni/L57_port_security.md)
- [Lezione 58 · DHCP snooping, DAI e RA guard](lezioni/L58_snooping_dai.md)
- [Lezione 59 · VPN e IPsec](lezioni/L59_vpn_ipsec.md)

### Parte IX · La rete moderna

- [Lezione 60 · Hypervisor, VM e container](lezioni/L60_virtualizzazione.md)
- [Lezione 61 · Modi di gestire una rete](lezioni/L61_gestione_rete.md)
- [Lezione 62 · Dati strutturati e Ansible](lezioni/L62_ansible.md)
- [Lezione 63 · Chiedere aiuto all'AI](lezioni/L63_prompt_ai.md)
- [Lezione 64 · AI agentica e assistenti di rete](lezioni/L64_ai_agentica.md)

### Parte X · Mettere tutto insieme

- [Lezione 65 · Metodo di troubleshooting e catture](lezioni/L65_troubleshooting.md)
- [Lezione 66 · Progetto finale: terza sede](lezioni/L66_progetto_finale.md)
- [Lezione 67 · Documentazione e vita della rete](lezioni/L67_documentazione.md)
- [Lezione 68 · Verso l'esame: simulazioni](lezioni/L68_verso_esame.md)

### Parte XI · Oltre l’esame

- [Lezione 69 · OSPF multi-area](lezioni/L69_ospf_multiarea.md)
- [Lezione 70 · BGP: parlare con Internet](lezioni/L70_bgp.md)
- [Lezione 71 · QoS: dare priorità](lezioni/L71_qos.md)
- [Lezione 72 · SD-WAN e sedi moderne](lezioni/L72_sdwan.md)
- [Lezione 73 · Sicurezza oltre le ACL](lezioni/L73_sicurezza_avanzata.md)
- [Lezione 74 · Automazione con Python e API](lezioni/L74_python_api.md)
- [Lezione 75 · Osservare la rete](lezioni/L75_osservare.md)
- [Lezione 76 · Il mestiere](lezioni/L76_mestiere.md)

### Appendici

- [Appendice A · Glossario](appendici/A_glossario.md)
- [Appendice B · Tavole](appendici/B_tavole.md)
- [Appendice C · Comandi IOS per compito](appendici/C_comandi.md)
- [Appendice D · Gli obiettivi d'esame CCNA v2.0](appendici/D_obiettivi.md)
- [Appendice E · Dal sintomo alla causa](appendici/E_sintomi.md)
- [Appendice F · Laboratori integrati](appendici/F_laboratori_integrati.md)

## Licenza

© 2026 Accademia Attiva. Testo e figure sono distribuiti con licenza [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.it): puoi condividerli e adattarli citando la fonte, senza fini commerciali e con la stessa licenza. Il testo integrale è in [LICENSE](LICENSE).

Citazione consigliata: *Manuale CCNA attivo*, Accademia Attiva, versione 0.9.2, 2026, CC BY-NC-SA 4.0.

## Marchi

È un testo indipendente: non è approvato né sponsorizzato da Cisco. Cisco, CCNA, IOS, Catalyst e Packet Tracer sono marchi dei rispettivi proprietari. L'Officina Rossi, le persone, le altre aziende e le loro reti sono inventate.
