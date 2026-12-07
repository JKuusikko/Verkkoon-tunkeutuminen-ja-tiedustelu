## x) Luntti

### h1 Korva netissä -> Radiosignaalit

Signaalin löytäminen ja kuuntelu etänä.

- Kuuntele radiota selaimessa -> WebSDR
- Lentokoneiden ADS-B (1090 MHz) ->	ADS-B Exchange
- Mobiiliverkon solut -> Atalaya
- WiFi-kanavat ja signaalivoimakkuus ->	WiFiAnalyzer
- GPS-satelliitit ja paikannus ->	GPSTest
- 
Aallonpituus: λ = 300 / f(MHz) (metriä).

### h2 Nuuh -> liikenteen kaappaus

Verkkoliikenteen nappaaminen ja TCP/IP-kerrosten tunnistus.

Komennot: **sudo wireshark** avaa graafisen sovelluksen ja voi ruveta analysoimaan. **sudo ip link set eth0 down**, netti alas. **sudo ip link set eth0 up**, netti ylös.

- **Wireshark-filtterit:** dns, tls, tcp.port == 443 tai 80, ip.addr == x.x.x.x.
- **TCP/IP-kerrokset paketissa:** Ethernet (link) → IP (internet) → TCP/UDP (transport) → HTTP/TLS/DNS (application)
- Selaimen tunnistus: JA3-sormenjälki. Virtuaali-NIC: MAC:n toiseksi alin bitti = 1.

### h3 — Aaltoja harjaamassa ->SDR, signaalin purku

Tallennetun radiosignaalin purkaminen biteiksi.

- rtl_433 -r signaali.cs8, lukee tallennetun näytteen ja purkaa laitteen
- urh = Universal Radio Hacker
- sdrpp = spektrianalyysi (GUI)
- gnuradio-companion = oma signaalinkäsittelyketju

**URH-työnkulku:** avaa näyte -> Autodetect (ASK/OOK, FSK) -> säädä Samples/Symbol -> lue bitit Analysis-näkymässä -> tunnista kentät

**Bitin kesto = Samples/Symbol ÷ näytteenottotaajuus.**

### h4 - NFC ja RFID

Lähikenttäkommunikaatio ja älykortit.

**APDU (ISO/IEC 7816-4):** Command = CLA, INS, P1, P2, Lc, Data, Le -> Response = Data + SW1 SW2.

Suojaukset: tokenisointi (Apple Pay), BAC/PACE (passi), MIFARE Classic = murrettu.

### h5 - Mininet - Verkkohyökkäykset

Hyökkäysten ajo virtuaaliverkossa.

**Alustus:**

Komennot:
- ryu-manager ryu.app.simple_switch_13 &
sudo mn --topo single,3 --mac --switch ovsk --controller remote = sdn ohjain
- mininet> pingall = testaa yhteydet
- mininet> xterm h1 h3 = hostiterminaalit
- tcpdump -i h3-eth0 -w x.pcap = kaappaa liikenne

**Hyökkäykset:**

- ARP-myrkytys (MITM), komento:	python3 arp_poison.py + sysctl -w net.ipv4.ip_forward=1
- ICMP spoofin,g komento:	Scapy: väärennä echo-reply (spoof_icmp.py)
- TCP session hijack, komento: sniff_tcp_session.py -> injektoi tcp_hijack.py
- SYN-flood DoS, komento:	hping3 --flood -a <spoof_ip> <uhri>

### h6 - WiFi ->  langaton tunkeutuminen

WiFi-verkkojen tiedustelu ja murto.

**komennot:**

- sudo airodump-ng --band abg wlan0 = skannaa 2.4 + 5 GHz
- sudo airodump-ng -c <kanava> --bssid <BSSID> wlan0 = kohdista verkkoon
- sudo aireplay-ng --deauth 5 -a <BSSID> wlan0 = katkaise asiakas
- sudo mdk4 wlan0 p -t <BSSID> -f lista.txt = paljasta piilo-SSID
- aircrack-ng capture.cap -w rockyou.txt = murra WPA2 / WEP

Salaustasot: OPN (ei salausta) < WEP (murrettu) < WPA2-PSK < WPA3-SAE.

### h7 - Analyysi -> ketju

- **Kaappaa:**	tcpdump, airodump-ng, SDR (rtl_433 / URH-nauhoitus)
- **Analysoi:**	Wireshark (filtterit, Follow Stream), URH (bittikentät)
- **Manipuloi:**	Scapy (paketti-injektio), iptables -t nat ..., aireplay-ng
- **Pura:**	aircrack-ng (WPA2/WEP), hashcat / john (hashit), rtl_433 (433 MHz)


## Lähteet

Karvinen, T. 2026. Verkkoon tunkeutuminen ja tiedustelu (tehtävänanto). Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/. Luettu: 7.12.2026.

Kuusikko, J. 2026. Verkkoon tunkeutuminen ja tiedustelu. (tehtävät). Luettavisa: https://github.com/JKuusikko/Verkkoon-tunkeutuminen-ja-tiedustelu/tree/main. Luettu 7.12.2026.
