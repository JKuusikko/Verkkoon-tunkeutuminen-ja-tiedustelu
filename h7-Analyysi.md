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
- ICMP spoofing, komento:	Scapy: väärennä echo-reply (spoof_icmp.py)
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

## a) Analysoi signaali

Valitsin analysoitavaksi verkosta löytämäni esimerkkinäytteen **dhcp-auth.pcap**, joka on Wiresharkin virallinen SampleCaptures-kokoelmasta ja analysoin sen Wiresharkilla. Tämä on eri työkalu+signaali-yhdistelmä kuin aiemmissa tehtävissä, esimerkiksi h2:ssa kaappasin itse omaa selainliikennettä, tässä analysoin valmista DHCP-näytettä.

Näyte pitää sisällään yhden DHCP-paketin, jossa DHCP-palvelin tarjoaa verkkoasetuksia asiakkaalle.

<img width="1970" height="1228" alt="kuva" src="https://github.com/user-attachments/assets/3c9526b1-859f-41d5-872a-29bc4a20b091" />

Paketista erottuvat selkeästi TCP/IP-mallin kerrokset:

- **Ethernet (link):** lähde-MAC (Dell) -> kohde-MAC (AlcatelLucent)
- **IPv4 (internet):** 172.22.178.234 -> 10.10.8.240
- **UDP (transport):** portti 67 → 67 (DHCP-palvelinportti)
- **DHCP (application):** itse DHCP-sanoma

<img width="1980" height="828" alt="kuva" src="https://github.com/user-attachments/assets/6da52349-ff80-4d66-b864-25474563a4d6" />

<img width="1986" height="818" alt="kuva" src="https://github.com/user-attachments/assets/224abed0-584c-4c93-886b-c6619ba21246" />

DHCP Offerin tärkeimmät kentät:

- Your IP address: 10.10.8.235 —> palvelimen asiakkaalle tarjoama IP-osoite
- Transaction ID: 0x7771cf85 —> sitoo kyselyn ja vastauksen yhteen
- Client MAC: 00:0e:86:11:c0:75 —> asiakas jolle tarjous on osoitettu
- Relay agent: 10.10.8.240 —> välittäjä, koska asiakas on eri aliverkossa

Palvelin tarjoaa asiakkaalle kaikki verkkoasetukset DHCP-optioina: aliverkon maski, oletusyhdyskäytävä (Option 3 Router), DNS-palvelin (Option 6) ja IP-osoitteen vuokra-aika (Option 51).

Mitä opin analyysistä: DHCP näyttää, miten laite saa verkkoasetuksensa automaattisesti ilman käyttäjän toimia. Koska DHCP on salaamaton, kuka tahansa verkossa voi nähdä nämä tiedot, mukaan lukien laitteiden MAC-osoitteet, jaettavat IP-osoitteet ja verkon rakenteen (gateway, DNS sekä aliverkko). Tämä on tiedustelun kannalta arvokasta: pelkkä DHCP-liikenteen kuuntelu paljastaa verkon topologian.

## Lähteet

Karvinen, T. 2026. Verkkoon tunkeutuminen ja tiedustelu (tehtävänanto). Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/. Luettu: 7.12.2026.

Kuusikko, J. 2026. Verkkoon tunkeutuminen ja tiedustelu. (tehtävät). Luettavissa: https://github.com/JKuusikko/Verkkoon-tunkeutuminen-ja-tiedustelu/tree/main. Luettu 7.12.2026.

Wireshark. SampleCaptures (dhcp-auth.pcap). Luettavissa: https://wiki.wireshark.org/SampleCaptures. Luettu: 7.12.2026.
