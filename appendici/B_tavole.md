<a id="b"></a>

# Appendice B · Tavole

Qui trovi, in una pagina sola, i numeri che servono di continuo: per il calcolo degli indirizzi, per riconoscere un servizio dalla porta, per scegliere fra due route. Usale per **controllare** un calcolo, non per saltarlo: ogni tavola rimanda alla lezione che spiega da dove vengono i numeri (per esempio **15.3** è la lezione 15, sezione 3). Tutti i valori calcolabili sono stati ricalcolati con un programma e confrontati con le tabelle delle lezioni.

**Le tavole:** [Potenze di due e pesi binari](#b_1) · [Maschere e prefissi da /8 a /32](#b_2) · [Dividere un /24](#b_3) · [Esadecimale](#b_4) · [Porte e protocolli](#b_5) · [Distanze amministrative](#b_6) · [Costi di OSPF e di STP](#b_7) · [Livelli di syslog](#b_8) · [Indirizzi speciali IPv4](#b_9) · [Indirizzi speciali IPv6](#b_10) · [Messaggi ICMP e numeri utili](#b_11) · [Cavi, fibre e moduli](#b_12) · [Wi-Fi: bande, canali, segnale](#b_13) · [PoE](#b_14) · [DSCP](#b_15)

<a id="b_1"></a>

## Potenze di due e pesi binari

Con *n* bit si scrivono 2ⁿ combinazioni, da 0 a 2ⁿ − 1. I pesi di un ottetto sono le potenze da 2⁷ a 2⁰. Spiegato in [4.5](../lezioni/L04_bit_byte_binario.md#l04_5), [4.7](../lezioni/L04_bit_byte_binario.md#l04_7); tabelle [T-L04-02](../lezioni/L04_bit_byte_binario.md#t-l04-02) e [T-L04-03](../lezioni/L04_bit_byte_binario.md#t-l04-03).

| n | 2ⁿ | valori possibili con n bit |
| --- | --- | --- |
| 0 | 1 | da 0 a 0 |
| 1 | 2 | da 0 a 1 |
| 2 | 4 | da 0 a 3 |
| 3 | 8 | da 0 a 7 |
| 4 | 16 | da 0 a 15 |
| 5 | 32 | da 0 a 31 |
| 6 | 64 | da 0 a 63 |
| 7 | 128 | da 0 a 127 |
| 8 | 256 | da 0 a 255 |
| 9 | 512 | da 0 a 511 |
| 10 | 1.024 | da 0 a 1.023 |
| 11 | 2.048 | da 0 a 2.047 |
| 12 | 4.096 | da 0 a 4.095 |
| 13 | 8.192 | da 0 a 8.191 |
| 14 | 16.384 | da 0 a 16.383 |
| 15 | 32.768 | da 0 a 32.767 |
| 16 | 65.536 | da 0 a 65.535 |
| 24 | 16.777.216 | da 0 a 16.777.215 |
| 32 | 4.294.967.296 | da 0 a 4.294.967.295 |

**I pesi di un ottetto** e gli «uni da sinistra», cioè i valori che può avere un ottetto della maschera, oltre allo 0:

| bit (da sinistra) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| peso | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| somma da sinistra | 128 | 192 | 224 | 240 | 248 | 252 | 254 | 255 |

<a id="b_2"></a>

## Maschere e prefissi da /8 a /32

Host utilizzabili = 2ʰ − 2, dove *h* sono i bit di host: si tolgono l'indirizzo di rete e il broadcast. Il **blocco** è il passo fra una rete e la successiva, nell'ottetto dove finisce la maschera; la **wildcard** (L55) è la maschera rovesciata. Eccezioni: un `/31` sui collegamenti punto-punto usa tutti e due gli indirizzi ([16.6](../lezioni/L16_subnetting_2.md#l16_6)), un `/32` indica un solo indirizzo. Spiegato in [15.3](../lezioni/L15_subnetting_1.md#l15_3), [15.6](../lezioni/L15_subnetting_1.md#l15_6), [16.2](../lezioni/L16_subnetting_2.md#l16_2), [55.3](../lezioni/L55_acl_standard.md#l55_3); tabelle [T-L15-01](../lezioni/L15_subnetting_1.md#t-l15-01), [T-L55-01](../lezioni/L55_acl_standard.md#t-l55-01).

| prefisso | maschera | wildcard | bit di host | indirizzi | host utilizzabili | blocco |
| --- | --- | --- | --- | --- | --- | --- |
| /8 | `255.0.0.0` | `0.255.255.255` | 24 | 16.777.216 | 16.777.214 | 1 nel primo ottetto |
| /9 | `255.128.0.0` | `0.127.255.255` | 23 | 8.388.608 | 8.388.606 | 128 nel secondo ottetto |
| /10 | `255.192.0.0` | `0.63.255.255` | 22 | 4.194.304 | 4.194.302 | 64 nel secondo ottetto |
| /11 | `255.224.0.0` | `0.31.255.255` | 21 | 2.097.152 | 2.097.150 | 32 nel secondo ottetto |
| /12 | `255.240.0.0` | `0.15.255.255` | 20 | 1.048.576 | 1.048.574 | 16 nel secondo ottetto |
| /13 | `255.248.0.0` | `0.7.255.255` | 19 | 524.288 | 524.286 | 8 nel secondo ottetto |
| /14 | `255.252.0.0` | `0.3.255.255` | 18 | 262.144 | 262.142 | 4 nel secondo ottetto |
| /15 | `255.254.0.0` | `0.1.255.255` | 17 | 131.072 | 131.070 | 2 nel secondo ottetto |
| /16 | `255.255.0.0` | `0.0.255.255` | 16 | 65.536 | 65.534 | 1 nel secondo ottetto |
| /17 | `255.255.128.0` | `0.0.127.255` | 15 | 32.768 | 32.766 | 128 nel terzo ottetto |
| /18 | `255.255.192.0` | `0.0.63.255` | 14 | 16.384 | 16.382 | 64 nel terzo ottetto |
| /19 | `255.255.224.0` | `0.0.31.255` | 13 | 8.192 | 8.190 | 32 nel terzo ottetto |
| /20 | `255.255.240.0` | `0.0.15.255` | 12 | 4.096 | 4.094 | 16 nel terzo ottetto |
| /21 | `255.255.248.0` | `0.0.7.255` | 11 | 2.048 | 2.046 | 8 nel terzo ottetto |
| /22 | `255.255.252.0` | `0.0.3.255` | 10 | 1.024 | 1.022 | 4 nel terzo ottetto |
| /23 | `255.255.254.0` | `0.0.1.255` | 9 | 512 | 510 | 2 nel terzo ottetto |
| /24 | `255.255.255.0` | `0.0.0.255` | 8 | 256 | 254 | 1 nel terzo ottetto |
| /25 | `255.255.255.128` | `0.0.0.127` | 7 | 128 | 126 | 128 nel quarto ottetto |
| /26 | `255.255.255.192` | `0.0.0.63` | 6 | 64 | 62 | 64 nel quarto ottetto |
| /27 | `255.255.255.224` | `0.0.0.31` | 5 | 32 | 30 | 32 nel quarto ottetto |
| /28 | `255.255.255.240` | `0.0.0.15` | 4 | 16 | 14 | 16 nel quarto ottetto |
| /29 | `255.255.255.248` | `0.0.0.7` | 3 | 8 | 6 | 8 nel quarto ottetto |
| /30 | `255.255.255.252` | `0.0.0.3` | 2 | 4 | 2 | 4 nel quarto ottetto |
| /31 | `255.255.255.254` | `0.0.0.1` | 1 | 2 | 2 (solo punto-punto) | 2 nel quarto ottetto |
| /32 | `255.255.255.255` | `0.0.0.0` | 0 | 1 | 1 (un indirizzo) | 1 nel quarto ottetto |

<a id="b_3"></a>

## Dividere un /24

Prendere *b* bit in prestito da un `/24` dà 2ᵇ sottoreti. L'ultima colonna elenca dove comincia ogni sottorete (il quarto ottetto): è la tabellina del blocco. Spiegato in [16.2](../lezioni/L16_subnetting_2.md#l16_2), [16.3](../lezioni/L16_subnetting_2.md#l16_3); tabella [T-L16-01](../lezioni/L16_subnetting_2.md#t-l16-01).

| bit in prestito | prefisso | maschera | sottoreti | indirizzi | host | le reti cominciano a |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | /24 | `255.255.255.0` | 1 | 256 | 254 | 0 |
| 1 | /25 | `255.255.255.128` | 2 | 128 | 126 | 0, 128 |
| 2 | /26 | `255.255.255.192` | 4 | 64 | 62 | 0, 64, 128, 192 |
| 3 | /27 | `255.255.255.224` | 8 | 32 | 30 | 0, 32, 64, 96, 128, 160, 192, 224 |
| 4 | /28 | `255.255.255.240` | 16 | 16 | 14 | 0, 16, 32, 48, 64, 80, 96, 112, 128, 144, 160, 176, 192, 208, 224, 240 |
| 5 | /29 | `255.255.255.248` | 32 | 8 | 6 | 0, 8, 16, 24, … 248 |
| 6 | /30 | `255.255.255.252` | 64 | 4 | 2 | 0, 4, 8, 12, … 252 |

<a id="b_4"></a>

## Esadecimale

Una cifra esadecimale vale 4 bit (un *nibble*, pesi 8 4 2 1); due cifre fanno un byte. Spiegato in [5.3](../lezioni/L05_esadecimale.md#l05_3), [5.6](../lezioni/L05_esadecimale.md#l05_6); tabella [T-L05-01](../lezioni/L05_esadecimale.md#t-l05-01).

| decimale | binario | esadecimale |  | decimale | binario | esadecimale |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | `0000` | 0 |  | 8 | `1000` | 8 |
| 1 | `0001` | 1 |  | 9 | `1001` | 9 |
| 2 | `0010` | 2 |  | 10 | `1010` | A |
| 3 | `0011` | 3 |  | 11 | `1011` | B |
| 4 | `0100` | 4 |  | 12 | `1100` | C |
| 5 | `0101` | 5 |  | 13 | `1101` | D |
| 6 | `0110` | 6 |  | 14 | `1110` | E |
| 7 | `0111` | 7 |  | 15 | `1111` | F |

Valori che ricorrono: `0xFF` = 255 = `11111111`; `0x80` = 128; `0x0A` = 10; `0xFFFF` = 65.535 (un gruppo IPv6 pieno); `0x0800`, `0x0806`, `0x86DD` e `0x8100` sono gli EtherType di IPv4, ARP, IPv6 e del tag 802.1Q ([11.3](../lezioni/L11_ethernet_frame_mac.md#l11_3), [28.3](../lezioni/L28_trunk.md#l28_3)).

<a id="b_5"></a>

## Porte e protocolli

Le porte vanno da 0 a 65.535: **0–1023** note, **1024–49151** registrate, **49152–65535** dinamiche, le porte temporanee dei client ([22.2](../lezioni/L22_tcp_udp.md#l22_2)). La tabella base è [T-L22-03](../lezioni/L22_tcp_udp.md#t-l22-03); le altre righe vengono dalle lezioni indicate.

| servizio | porta | trasporto | dove |
| --- | --- | --- | --- |
| FTP (dati / controllo) | 20 / 21 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| SSH | 22 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [25.6](../lezioni/L25_configurazione_base_ssh.md#l25_6) |
| Telnet | 23 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [25.6](../lezioni/L25_configurazione_base_ssh.md#l25_6) |
| SMTP (invio posta) | 25 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| TACACS+ | 49 | TCP | [54.4](../lezioni/L54_aaa.md#l54_4) |
| DNS | 53 | UDP (TCP per risposte grandi) | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [44.3](../lezioni/L44_dns.md#l44_3) |
| DHCP (server / client) | 67 / 68 | UDP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [43.3](../lezioni/L43_dhcpv4.md#l43_3) |
| TFTP | 69 | UDP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [48.3](../lezioni/L48_configurazioni_software.md#l48_3) |
| HTTP | 80 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| POP3 | 110 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| NTP | 123 | UDP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [46.6](../lezioni/L46_syslog_ntp.md#l46_6) |
| IMAP | 143 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| SNMP (interrogazioni / avvisi: Trap e Inform) | 161 / 162 | UDP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [47.3](../lezioni/L47_snmp.md#l47_3) |
| BGP | 179 | TCP | [70.2](../lezioni/L70_bgp.md#l70_2) |
| HTTPS | 443 | TCP (UDP con HTTP/3) | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| IKE (IPsec), con NAT-T | 500 e 4500 | UDP | [59.5](../lezioni/L59_vpn_ipsec.md#l59_5) |
| Syslog | 514 | UDP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [46.4](../lezioni/L46_syslog_ntp.md#l46_4) |
| NETCONF | 830 | TCP (su SSH) | [74.8](../lezioni/L74_python_api.md#l74_8) |
| RADIUS (autenticazione / accounting) | 1812 / 1813 (vecchie 1645 / 1646) | UDP | [54.4](../lezioni/L54_aaa.md#l54_4) |
| HSRP | 1985 (per IPv6 **2029**) | UDP | [42.3](../lezioni/L42_hsrp_vrrp.md#l42_3) |
| NetFlow (esportazione, valori usuali) | 2055 o 9996 | UDP | [75.2](../lezioni/L75_osservare.md#l75_2), [75.8](../lezioni/L75_osservare.md#l75_8) |
| RDP (desktop remoto) | 3389 | TCP (e UDP) | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| CAPWAP (controllo / dati) | 5246 / 5247 | UDP | [50.3](../lezioni/L50_architetture_wireless.md#l50_3) |

**Protocolli che viaggiano direttamente dentro IP** (numero di protocollo, non porta): OSPF **89** ([39.3](../lezioni/L39_ospf.md#l39_3)), ESP **50** e AH **51** ([59.4](../lezioni/L59_vpn_ipsec.md#l59_4)), TCP **6** e UDP **17** ([59.4](../lezioni/L59_vpn_ipsec.md#l59_4)), VRRP **112** ([42.7](../lezioni/L42_hsrp_vrrp.md#l42_7)).

Per verificare le porte nel dettaglio vedi le sezioni citate: alcune righe valgono solo per l'uso descritto nella lezione (per esempio la porta di NetFlow non è fissa, va solo concordata fra router e collettore).

<a id="b_6"></a>

## Distanze amministrative

A parità di prefisso, il router preferisce la fonte con la distanza più **bassa**. Una route statica con una distanza più alta di quella del protocollo diventa una route di riserva (*floating*, [37.7](../lezioni/L37_statiche_ipv4.md#l37_7)). Spiegato in [34.5](../lezioni/L34_router_decide.md#l34_5); tabella [T-L34-02](../lezioni/L34_router_decide.md#t-l34-02).

| fonte | distanza amministrativa |
| --- | --- |
| Rete collegata (`C`, `L`) | 0 |
| Route statica (`S`) | 1 |
| Riassunto di EIGRP | 5 |
| BGP esterno (eBGP) | 20 |
| EIGRP interno (`D`) | 90 |
| OSPF (`O`) | 110 |
| IS-IS (`i`) | 115 |
| RIP (`R`) | 120 |
| EIGRP esterno (`D EX`) | 170 |
| BGP interno (iBGP) | 200 |
| Fonte inaffidabile: la route non si usa | 255 |

<a id="b_7"></a>

## Costi di OSPF e di STP

**OSPF:** costo = banda di riferimento ÷ banda dell'interfaccia, con la parte decimale tolta e minimo 1 ([39.5](../lezioni/L39_ospf.md#l39_5), [T-L39-02](../lezioni/L39_ospf.md#t-l39-02)). **STP:** costi fissi dello standard; il costo «lungo» è 20.000.000.000 ÷ velocità in kbit/s ([30.5](../lezioni/L30_stp.md#l30_5), [T-L30-02](../lezioni/L30_stp.md#t-l30-02)). Il costo di un percorso si somma sulle porte di **uscita** verso la destinazione (in STP, verso la root): le porte all'altro capo dei cavi non si contano. Quale delle due tabelle STP usa uno switch dipende da modello e versione (il 2960 usa la corta; sui Catalyst 9000 cambia da una versione di IOS XE all'altra): lo dice `show spanning-tree summary`, alla riga *Pathcost method used*, e la tabella deve essere la stessa su tutti gli switch.

| velocità | OSPF, riferimento 100 Mbit/s (predefinito) | OSPF, riferimento 10.000 Mbit/s | STP corto (802.1D-1998) | STP lungo (802.1D-2004, 802.1t) |
| --- | --- | --- | --- | --- |
| 10 Mbit/s | 10 | 1000 | 100 | 2.000.000 |
| 100 Mbit/s | 1 | 100 | 19 | 200.000 |
| 1 Gbit/s | 1 | 10 | 4 | 20.000 |
| 10 Gbit/s | 1 | 1 | 2 | 2.000 |
| 25 Gbit/s | 1 | 1 | — | 800 |
| 40 Gbit/s | 1 | 1 | — | 500 |
| 100 Gbit/s | 1 | 1 | — | 200 |

Altri numeri di STP: priorità predefinita **32768** (più il numero della VLAN, *extended system ID*), modificabile a passi di **4096**; timer di 802.1D: hello **2 s**, max age **20 s**, forward delay **15 s** ([30.4](../lezioni/L30_stp.md#l30_4), [30.7](../lezioni/L30_stp.md#l30_7)).

<a id="b_8"></a>

## Livelli di syslog

Più il numero è **basso**, più il messaggio è grave. `logging trap 4` (o `warnings`) manda i livelli da 0 a 4. Per ricordarli in ordine: «**E**very **A**wesome **C**isco **E**ngineer **W**ill **N**eed **I**ce cream **D**aily». Spiegato in [46.3](../lezioni/L46_syslog_ntp.md#l46_3), [46.4](../lezioni/L46_syslog_ntp.md#l46_4); tabella [T-L46-03](../lezioni/L46_syslog_ntp.md#t-l46-03).

| livello | parola chiave IOS | significato |
| --- | --- | --- |
| 0 | `emergencies` | il sistema è inutilizzabile |
| 1 | `alerts` | serve un intervento immediato |
| 2 | `critical` | condizione critica |
| 3 | `errors` | errore |
| 4 | `warnings` | avvertimento |
| 5 | `notifications` | evento normale ma significativo |
| 6 | `informational` | informazione |
| 7 | `debugging` | dettagli per la diagnosi |

<a id="b_9"></a>

## Indirizzi speciali IPv4

Spiegato in [14.3](../lezioni/L14_indirizzi_speciali.md#l14_3), [14.4](../lezioni/L14_indirizzi_speciali.md#l14_4), [14.6](../lezioni/L14_indirizzi_speciali.md#l14_6); tabelle [T-L14-01](../lezioni/L14_indirizzi_speciali.md#t-l14-01), [T-L14-02](../lezioni/L14_indirizzi_speciali.md#t-l14-02). Il primo e l'ultimo indirizzo sono calcolati.

| blocco | da | a | indirizzi | significato |
| --- | --- | --- | --- | --- |
| `10.0.0.0/8` | 10.0.0.0 | 10.255.255.255 | 16.777.216 | privato (RFC 1918) |
| `172.16.0.0/12` | 172.16.0.0 | 172.31.255.255 | 1.048.576 | privato (RFC 1918) |
| `192.168.0.0/16` | 192.168.0.0 | 192.168.255.255 | 65.536 | privato (RFC 1918) |
| `100.64.0.0/10` | 100.64.0.0 | 100.127.255.255 | 4.194.304 | spazio condiviso dei provider (CGNAT) |
| `127.0.0.0/8` | 127.0.0.0 | 127.255.255.255 | 16.777.216 | loopback, «me stesso» |
| `169.254.0.0/16` | 169.254.0.0 | 169.254.255.255 | 65.536 | link-local (APIPA): il client non ha ricevuto un indirizzo |
| `192.0.2.0/24` | 192.0.2.0 | 192.0.2.255 | 256 | documentazione |
| `198.51.100.0/24` | 198.51.100.0 | 198.51.100.255 | 256 | documentazione |
| `203.0.113.0/24` | 203.0.113.0 | 203.0.113.255 | 256 | documentazione |
| `224.0.0.0/4` | 224.0.0.0 | 239.255.255.255 | 268.435.456 | multicast |

Indirizzi singoli: `0.0.0.0` «nessun indirizzo» (o, come `0.0.0.0/0`, «qualsiasi destinazione»); `255.255.255.255` broadcast limitato, non attraversa i router. Classi storiche, oggi solo da riconoscere: A 1–126, B 128–191, C 192–223, D (multicast) 224–239, E 240–255 nel primo ottetto ([14.6](../lezioni/L14_indirizzi_speciali.md#l14_6)).

**Multicast IPv4 che incontri nel libro:** `224.0.0.5` tutti i router OSPF, `224.0.0.6` DR e BDR ([39.3](../lezioni/L39_ospf.md#l39_3), [40.3](../lezioni/L40_ospf_reti.md#l40_3)); `224.0.0.2` HSRP v1, `224.0.0.102` HSRP v2 e GLBP, `224.0.0.18` VRRP ([T-L42-04](../lezioni/L42_hsrp_vrrp.md#t-l42-04)).

<a id="b_10"></a>

## Indirizzi speciali IPv6

Spiegato in [18.5](../lezioni/L18_ipv6.md#l18_5), [19.2](../lezioni/L19_ipv6_prefissi.md#l19_2) e [21.6](../lezioni/L21_icmp_ping_traceroute.md#l21_6); tabella [T-L18-02](../lezioni/L18_ipv6.md#t-l18-02).

| tipo | prefisso | note |
| --- | --- | --- |
| Globale unicast (GUA) | `2000::/3` | comincia con 2 o 3; raggiungibile da Internet |
| Unico locale (ULA) | `fc00::/7` | in pratica fd; solo dentro l'organizzazione |
| Link-local | `fe80::/10` | sempre presente su ogni interfaccia IPv6; non passa i router |
| Multicast | `ff00::/8` | gruppo di destinatari; sostituisce il broadcast |
| Loopback | `::1/128` | «me stesso» |
| Non specificato | `::/128` | «nessun indirizzo» |
| Documentazione | `2001:db8::/32` | esempi e libri |

**Multicast IPv6 che incontri nel libro:** `ff02::1` tutti i nodi, `ff02::2` tutti i router ([18.5](../lezioni/L18_ipv6.md#l18_5)); `ff02::5` tutti i router OSPFv3, `ff02::6` DR e BDR ([41.3](../lezioni/L41_ospfv3.md#l41_3)); `ff02::66` HSRP per IPv6 ([42.3](../lezioni/L42_hsrp_vrrp.md#l42_3)); `ff02::1:ffXX:XXXX` multicast del nodo sollecitato, con le ultime 24 cifre binarie dell'indirizzo ([21.6](../lezioni/L21_icmp_ping_traceroute.md#l21_6)).

**Quante `/64` ci stanno** in un prefisso più corto: 2^(64 − prefisso).

| prefisso | reti /64 |
| --- | --- |
| /48 | 65.536 |
| /52 | 4.096 |
| /56 | 256 |
| /60 | 16 |
| /64 | 1 |

<a id="b_11"></a>

## Messaggi ICMP e numeri utili

Spiegato in [21.2](../lezioni/L21_icmp_ping_traceroute.md#l21_2), [21.6](../lezioni/L21_icmp_ping_traceroute.md#l21_6); tabelle [T-L21-01](../lezioni/L21_icmp_ping_traceroute.md#t-l21-01) e [T-L21-03](../lezioni/L21_icmp_ping_traceroute.md#t-l21-03).

| ICMP (IPv4) | tipo |  | ICMPv6 (Neighbor Discovery) | tipo |
| --- | --- | --- | --- | --- |
| Echo Reply | 0 |  | Router Solicitation (RS) | 133 |
| Destination Unreachable | 3 |  | Router Advertisement (RA) | 134 |
| Redirect | 5 |  | Neighbor Solicitation (NS) | 135 |
| Echo Request | 8 |  | Neighbor Advertisement (NA) | 136 |
| Time Exceeded | 11 |  | Redirect | 137 |

ICMPv6 usa per il ping Echo Request **128** ed Echo Reply **129** ([21.2](../lezioni/L21_icmp_ping_traceroute.md#l21_2)).

**Altri intervalli da riconoscere:**

| che cosa | valori | dove |
| --- | --- | --- |
| VLAN | 0 e 4095 riservate; 1 predefinita; 2–1001 normali; 1002–1005 riservate; 1006–4094 estese | [27.3](../lezioni/L27_vlan.md#l27_3), [T-L27-01](../lezioni/L27_vlan.md#t-l27-01) |
| ACL numerate | standard 1–99 e 1300–1999; estese 100–199 e 2000–2699 | [55.4](../lezioni/L55_acl_standard.md#l55_4), [56.4](../lezioni/L56_acl_estese.md#l56_4) |
| ASN di BGP | 1–64495 pubblici (con qualche riservato); 64496–64511 documentazione; 64512–65534 privati; 65535 riservato; oltre 65535 ASN a 32 bit | [70.2](../lezioni/L70_bgp.md#l70_2), [T-L70-01](../lezioni/L70_bgp.md#t-l70-01) |
| MAC virtuali dei FHRP | HSRP v1 `0000.0c07.acXX`, v2 `0000.0c9f.fXXX`; VRRP `0000.5e00.01XX`; GLBP `0007.b400.XXYY` | [T-L42-04](../lezioni/L42_hsrp_vrrp.md#t-l42-04) |
| Timer dei FHRP | HSRP hello 3 s, hold 10 s; VRRP annuncio ogni 1 s; priorità predefinita 100 (in HSRP si sceglie da 1 a 255) | [T-L42-04](../lezioni/L42_hsrp_vrrp.md#t-l42-04) |
| EtherType | IPv4 `0x0800`, ARP `0x0806`, IPv6 `0x86DD`, tag 802.1Q `0x8100` | [11.3](../lezioni/L11_ethernet_frame_mac.md#l11_3) |

<a id="b_12"></a>

## Cavi, fibre e moduli

Spiegato in [6.4](../lezioni/L06_velocita_e_misure.md#l06_4), [9.3](../lezioni/L09_rame.md#l09_3), [9.4](../lezioni/L09_rame.md#l09_4), [9.5](../lezioni/L09_rame.md#l09_5), [10.3](../lezioni/L10_fibra_e_moduli.md#l10_3), [10.4](../lezioni/L10_fibra_e_moduli.md#l10_4), [10.6](../lezioni/L10_fibra_e_moduli.md#l10_6); tabelle [T-L06-01](../lezioni/L06_velocita_e_misure.md#t-l06-01), [T-L09-01](../lezioni/L09_rame.md#t-l09-01), [T-L09-02](../lezioni/L09_rame.md#t-l09-02), [T-L10-02](../lezioni/L10_fibra_e_moduli.md#t-l10-02), [T-L10-03](../lezioni/L10_fibra_e_moduli.md#t-l10-03). Le distanze della fibra sono indicative.

| categoria del rame | velocità tipica | distanza massima |
| --- | --- | --- |
| Cat5e | 1 Gbit/s | 100 m |
| Cat6 | 1 Gbit/s; 10 Gbit/s su distanze brevi | 100 m a 1 Gbit/s; circa 55 m a 10 Gbit/s |
| Cat6a | 10 Gbit/s | 100 m |
| Cat8 | 25 e 40 Gbit/s | 30 m |

| piedino | T568A | T568B |
| --- | --- | --- |
| 1 | bianco-verde | bianco-arancione |
| 2 | verde | arancione |
| 3 | bianco-arancione | bianco-verde |
| 4 | blu | blu |
| 5 | bianco-blu | bianco-blu |
| 6 | arancione | verde |
| 7 | bianco-marrone | bianco-marrone |
| 8 | marrone | marrone |

Un cavo con la stessa sequenza ai due capi è **dritto**; con T568A da un lato e T568B dall'altro è **incrociato**. Oggi quasi tutte le porte si adattano da sole (Auto-MDIX, [9.5](../lezioni/L09_rame.md#l09_5)).

| standard in fibra | velocità | fibra | distanza indicativa |
| --- | --- | --- | --- |
| 1000BASE-SX | 1 Gbit/s | multimodale | circa 550 m (su OM2; di più su OM3 e OM4) |
| 1000BASE-LX | 1 Gbit/s | monomodale (uso normale); anche multimodale | 5 km su monomodale (10 km nella variante LX10 e nei moduli Cisco LX/LH); circa 550 m su multimodale |
| 10GBASE-SR | 10 Gbit/s | multimodale | 300 m su OM3, 400 m su OM4 |
| 10GBASE-LR | 10 Gbit/s | monomodale | 10 km |
| 10GBASE-ER | 10 Gbit/s | monomodale | 40 km |

| modulo | velocità tipica |
| --- | --- |
| SFP (*Small Form-factor Pluggable*) | 1 Gbit/s |
| SFP+ | 10 Gbit/s |
| SFP28 | 25 Gbit/s |
| QSFP+ (*Quad SFP*) | 40 Gbit/s |
| QSFP28 | 100 Gbit/s |

Fibra **multimodale**: nucleo 50 µm (62,5 nelle vecchie), luce a 850 nm, guaina acqua o arancione, distanze fino a circa 1 km. **Monomodale**: nucleo circa 9 µm, laser a 1.310 o 1.550 nm, guaina gialla, da qualche km a decine di km ([T-L10-01](../lezioni/L10_fibra_e_moduli.md#t-l10-01)).

<a id="b_13"></a>

## Wi-Fi: bande, canali, segnale

Spiegato in [49.4](../lezioni/L49_wifi_radio.md#l49_4), [49.5](../lezioni/L49_wifi_radio.md#l49_5), [49.8](../lezioni/L49_wifi_radio.md#l49_8), [51.3](../lezioni/L51_sicurezza_wifi.md#l51_3); tabelle [T-L49-03](../lezioni/L49_wifi_radio.md#t-l49-03), [T-L49-04](../lezioni/L49_wifi_radio.md#t-l49-04), [T-L49-06](../lezioni/L49_wifi_radio.md#t-l49-06), [T-L49-07](../lezioni/L49_wifi_radio.md#t-l49-07), [T-L51-01](../lezioni/L51_sicurezza_wifi.md#t-l51-01).

**Canali a 2,4 GHz (Europa).** I centri distano 5 MHz: centro = 2.407 + 5 × canale (MHz). Un canale è largo circa 20–22 MHz, quindi si sovrappone ai vicini: il piano consigliato, e la risposta d'esame, è **1, 6 e 11**, tre canali che non si sovrappongono fra loro.

| canale | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| centro (MHz) | 2.412 | 2.417 | 2.422 | 2.427 | 2.432 | 2.437 | 2.442 | 2.447 | 2.452 | 2.457 | 2.462 | 2.467 | 2.472 |

|  | 2,4 GHz | 5 GHz | 6 GHz |
| --- | --- | --- | --- |
| Canali da 20 MHz (Europa) | 13, ma solo 3 separati nel piano consigliato (1, 6, 11) | circa 19, tutti separati | 24 (parte bassa) |
| Portata e ostacoli | migliore | media | la più corta |
| Affollamento | molto alto (vicini, Bluetooth, microonde) | medio | basso |

**dBm:** dBm = 10 × log₁₀(potenza in mW). Ogni +3 dB raddoppia la potenza, ogni +10 dB la moltiplica per 10.

| potenza | dBm (arrotondato) |
| --- | --- |
| 1.000 mW | 30 |
| 200 mW | 23 |
| 100 mW | 20 |
| 50 mW | 17 |
| 25 mW | 14 |
| 10 mW | 10 |
| 2 mW | 3 |
| 1 mW | 0 |
| 0,001 mW | −30 |
| 0,000001 mW | −60 |
| 0,0000001 mW | −70 |

| RSSI | giudizio | SNR | giudizio |
| --- | --- | --- | --- |
| da −30 a −50 dBm | ottimo | oltre 40 dB | ottimo |
| fino a −67 dBm | buono anche per voce e video | 25 dB o più | buono anche per voce e video |
| fino a −70 dBm | sufficiente per navigare e la posta | 15–25 dB | sufficiente per i dati |
| −80 dBm | scarso: lento, cadute | sotto 15 dB | scarso |
| −90 dBm | quasi inutilizzabile | sotto 10 dB | inutilizzabile |

| standard | nome | bande | velocità massima teorica |
| --- | --- | --- | --- |
| 802.11 | — | 2,4 GHz | 2 Mbit/s |
| 802.11b | — | 2,4 GHz | 11 Mbit/s |
| 802.11a | — | 5 GHz | 54 Mbit/s |
| 802.11g | — | 2,4 GHz | 54 Mbit/s |
| 802.11n | Wi-Fi 4 | 2,4 e 5 GHz | 600 Mbit/s |
| 802.11ac | Wi-Fi 5 | 5 GHz | circa 6,9 Gbit/s |
| 802.11ax | Wi-Fi 6 | 2,4 e 5 GHz | circa 9,6 Gbit/s |
| 802.11ax a 6 GHz | Wi-Fi 6E | 6 GHz (oltre a 2,4 e 5) | circa 9,6 Gbit/s |
| 802.11be | Wi-Fi 7 | 2,4, 5 e 6 GHz | circa 46 Gbit/s (calcolo con 16 flussi radio: i prodotti si fermano molto prima) |

| sicurezza | cifratura | autenticazione Personal | si usa oggi? |
| --- | --- | --- | --- |
| WEP | RC4, IV di 24 bit | chiave fissa condivisa | No, mai: si rompe in minuti |
| WPA | TKIP (basato su RC4) | PSK | No: superato |
| WPA2 | AES-CCMP | PSK | Sì, con una password robusta |
| WPA3 | AES-CCMP, oppure AES-GCMP | SAE | Sì, è la scelta da preferire |

<a id="b_14"></a>

## PoE

Lo switch (PSE) riserva più potenza di quella garantita al dispositivo (PD): la differenza si perde nel cavo. Spiegato in [29.5](../lezioni/L29_bordo_rete.md#l29_5); tabelle [T-L29-02](../lezioni/L29_bordo_rete.md#t-l29-02), [T-L29-03](../lezioni/L29_bordo_rete.md#t-l29-03). **Packet Tracer:** il 2960 non ha PoE.

| norma | nome comune | tipo | alla porta (PSE) | al dispositivo (PD) | coppie |
| --- | --- | --- | --- | --- | --- |
| IEEE 802.3af (2003) | PoE | 1 | 15,4 W | 12,95 W | 2 |
| IEEE 802.3at (2009) | PoE+ | 2 | 30 W | 25,5 W | 2 |
| IEEE 802.3bt (2018) | PoE++, 4PPoE | 3 | 60 W | 51 W | 2 o 4 (4 sopra i 30 W) |
| IEEE 802.3bt (2018) | PoE++, 4PPoE | 4 | 90 W | 71,3 W | 4 |

| classe | riservato dallo switch | massimo al dispositivo | norma |
| --- | --- | --- | --- |
| 0 | 15,4 W | 12,95 W | 802.3af |
| 1 | 4,0 W | 3,84 W | 802.3af |
| 2 | 7,0 W | 6,49 W | 802.3af |
| 3 | 15,4 W | 12,95 W | 802.3af |
| 4 | 30 W | 25,5 W | 802.3at |
| 5 | 45 W | 40 W | 802.3bt |
| 6 | 60 W | 51 W | 802.3bt |
| 7 | 75 W | 62 W | 802.3bt |
| 8 | 90 W | 71,3 W | 802.3bt |

<a id="b_15"></a>

## DSCP

Il DSCP sta nei primi 6 bit del byte ToS dell'intestazione IP. Regole per ricostruirli: **CSn = 8 × n**; **AFxy = 8x + 2y** (x = classe, y = probabilità di scarto). Spiegato in [71.4](../lezioni/L71_qos.md#l71_4); tabella [T-L71-02](../lezioni/L71_qos.md#t-l71-02).

| nome | DSCP | bit | uso tipico |
| --- | --- | --- | --- |
| EF | 46 | `101110` | la voce |
| AF41 | 34 | `100010` | videochiamate |
| AF31 | 26 | `011010` | applicazioni importanti |
| AF21 | 18 | `010010` | dati transazionali |
| AF11 | 10 | `001010` | trasferimenti grandi |
| CS6 | 48 | `110000` | protocolli di routing, come OSPF |
| CS3 | 24 | `011000` | segnalazione delle chiamate |
| CS1 | 8 | `001000` | traffico di scarto, meno di tutti |
| BE | 0 | `000000` | tutto il resto: il valore predefinito |

Sugli switch si incontra anche il **CoS** di 802.1Q, da 0 a 7, con la voce a **5** ([71.4](../lezioni/L71_qos.md#l71_4)).

---

[← Appendice A · Glossario](A_glossario.md) · [Indice](../README.md#indice) · [Appendice C · Comandi IOS per compito →](C_comandi.md)
