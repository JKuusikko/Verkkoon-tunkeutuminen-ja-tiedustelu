# h6 WiFi

## Laitteisto

Tehtävät tein MacBook Pro 2019, jossa macOS Tahoe 26.6. VM toimi VMware Fusion 26.0.0. Harjoitusympäristönä WiFiChallenge Lab v2.5.1 , joka on Debianpohjainen VM.

## a) Tutustu wifi challenge lab 2.1 harjoitusympäristöön

Latasin WiFiChallenge Lab v2.5.1 -virtuaalikoneen Larin linkin kautta ja toin sen VMware Fusioniin. Ensimmäinen lataus (ZIP) suoraan WifiChallenge sivulta korruptoitui, koska levytiedoston SHA-summa ei täsmännyt. Latasin tiedostot uudelleen Larin linkin kanssa kuten aikaisemmin mainitsin yksittäin ja varmistin eheyden komennolla `shasum -a 256 -c`. Tämän jälkeen import onnistui ja VM käynnistyi.

<img width="2122" height="1658" alt="kuva" src="https://github.com/user-attachments/assets/d77fc716-939b-4267-884a-8638fac5f5f6" />

WiFiChallenge sivuston mukaan WiFiChallenge Lab on virtuaalinen WiFi-pentesting-ympäristö, joka toimii kokonaan ilman fyysisiä WiFi-adaptereita käyttäen tekniikkaa nimeltä mac80211_hwsim. Se tarjoaa harjoitusverkkoja eri salaustasoilla, muun muassa avoin OPN, WEP, WPA2-PSK, WPA3-SAE sekä Enterprise.

Kirjauduin sisään: käyttäjä/salasana on user/user ja tutustuin ympäristöön. Kotihakemistossa oli valmiit skriptit (restartWiFi.sh, startNzyme.sh ym.) ja tools-kansio, jossa oli WiFi-hyökkäystyökalut (aircrack-ng, wifite2, airgeddon, eaphammer, hashcat, wifiphisher ym.).

<img width="1394" height="166" alt="kuva" src="https://github.com/user-attachments/assets/662fc9b7-465d-4098-af46-c1c3ef6b9643" />


<img width="1450" height="346" alt="kuva" src="https://github.com/user-attachments/assets/4838bd95-fad4-44b1-bb02-6595b0bf1b4d" />

<img width="1440" height="1004" alt="kuva" src="https://github.com/user-attachments/assets/619d7247-a8bb-4538-8d91-840c54058ddc" />

Komennolla `iwconfig` näkyi, että ympäristössä on useita virtuaalisia WiFi-liitäntöjä (wlan0–wlan5) sekä yksi monitor-tilassa. Komennolla `sudo docker ps` näkyy, että labra pyörii neljällä Docker-kontilla: tukiasemat, asiakkaat, Nzyme-valvonta ja tietokanta.

<img width="1468" height="640" alt="kuva" src="https://github.com/user-attachments/assets/c8274550-0980-48fc-a31d-35a9c3f9849f" />

Lopuksi skannasin näkyvät WiFi-verkot komennolla `sudo airodump-ng wlan0`:

<img width="1444" height="982" alt="kuva" src="https://github.com/user-attachments/assets/8ecf67c5-4c24-4529-8acf-e23c35a0f9ee" />

Skannaus paljasti kymmeniä harjoitusverkkoja eri salaustyypeillä: avoimia (OPN. jossa siis ei salausta), yksi WEP-verkko (vanhentunut), useita WPA2-PSK-verkkoja sekä moderneja WPA3-SAE-verkkoja. WEP-verkossa näkyi jo paljon dataliikennettä.

## b) Mitä opin ja mikä yllätti

Opin harjoitusta tutustuessa ja sivun materiaalia luettaessa syvemmin, että miten eri salaustasot näkyvät skannauksessa (OPN/WEP/WPA2/WPA3) ja miten helposti verkon suojaustason näkee ulkopuolelta. Suuresti myös yllätti se, että miten WiFi-hyökkäyksiä voi harjoitella täysin virtuaalisesti ilman fyysistä WiFi-korttia esim tässä mac80211_hwsim simuloi adapterit. Myös työkalujen määrä yllätti ja sekä, että miten paljon tietoa verkoista saa pelkällä passiivisella skannauksella (BSSID, kanava, salaus, liikennemäärä) ilman että on edes verkossa.

## c) Miten suhtautumiseni WLAN-turvallisuuteen muuttui

Ennen harjoitusta harvemmin olen miettinyt WLAN:in turvallisuutta. Sen verran tiedostan, että avoimeen verkkoon voi olla vaarallista mennä, koska kuka tahansa voi kuunnella liikennettä. Harjoituksen jälkeen ymmärsin, että WPA2 on myös heikko, jos salasana on yksinkertainen ja oletan, että monelle näin tilanne on. Ymmärrän nyt paremmin miksi oma kotiverkko kannattaa suojata vahvalla WPA2/WPA3-salasanalla. Myös hyökkääjän näkökulma avasi silmät: kuinka paljon verkosta paljastuu jo ennen kuin siihen edes yhdistää. Jatkossa aion tarkistaa oman kotiverkkoni salauksen ja varmistaa, että käytössä on riittävän pitkä ja vahva salasana, sekä suhtautua varauksella avoimiin verkkoihin. Aion myös tutkia kotiverkon laitteita ja mitä siellä tapahtuu tarkemmin jatkossa.

## Lähteet

Calvo Laorden, R. (r4ulcl). WiFiChallenge Lab. Saatavilla: https://lab.wifichallenge.com. Luettu: 30.11.2026.

Iso-Anttila, L. 2026. WiFi - luentomateriaali. Haaga-Helia ammattikorkeakoulu. Saatavilla: https://hhmoodle.haaga-helia.fi/pluginfile.php/5055846/mod_resource/content/1/01-WIFI.pdf. Luettu: 29.11.2026.

Karvinen, T. 2026. Verkkoon tunkeutuminen ja tiedustelu (tehtävänanto). Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/. Luettu: 30.11.2026.
