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

### Challenget

### 00. What is the contents of the file /root/flag.txt on the VM?

<img width="1038" height="512" alt="kuva" src="https://github.com/user-attachments/assets/d8f20430-4514-4048-8755-56c15fc3df4c" />

Ensiksi menin **/root** hakemistoon komennolla `cd root`, sitten komennolla `ls` koitin avata mitä siellä on sisällä, mutta antoi **permission denied**, kokeilin siis `sudo ls` ja pääsin näkemään tiedostoja ja siellä oli **flag.txt** tiedosto ja `cat /root/flag.txt` sain flagin sieltä.

### 01. What is the channel that the wifi-global Access Point is currently using?

Skannasin näkyvät WiFi-verkot komennolla: `sudo airodump-ng --band abg wlan0`

Käytin --band abg -valitsinta, jotta myös 5 GHz -verkot näkyvät. Annoin skannauksen kerätä verkot ja pysäytin sen Ctrl+C:llä.

<img width="1902" height="1100" alt="kuva" src="https://github.com/user-attachments/assets/2601e466-e248-4038-b728-fde60ea987f3" />

Skannauksesta näkyy, että wifi-global (BSSID F0:9F:C2:71:22:17) käyttää kanavaa 44. Se oli oikein.

### 02. What is the MAC of the wifi-IT client?

wifi-IT-verkon kanavan 11 olin jo nähnyt ensimmäisestä skannauksesta. Kohdistin skannauksen tälle kanavalle nähdäkseni verkkoon liittyneet komennolla: `sudo airodump-ng --band abg -c 11 wlan0`:

<img width="1916" height="938" alt="kuva" src="https://github.com/user-attachments/assets/0a81e53c-2cdf-4115-a012-c7f890982d80" />

Skannauksen alaosan STATION-listalta löytyi wifi-IT:n BSSID:hen (F0:9F:C2:1A:CA:25) liittynyt käyttäjä, jonka MAC-osoite oli **10:F9:6F:AC:53:52**.

### 03. What is the probe of 78:C1:A7:BF:72:46?

Edellisen kohdan skannauksessa näkyi myös tämän vastaus eli kun katsoi tarkkaan niin löysi **78:C1:A7:BF:72:46** station sarakkeesta. Sen probe oli **wifi-offices,Jason**, kokeilin sitä, mutta ei toiminut. Kokeilin poistaa Jasonin vastauksesta ja sitten toimi.

## 04. What is the ESSID of the hidden AP (mac F0:9F:C2:6A:88)?

Tämä AP piilottaa nimensä, joten skannauksessa se näkyi muodossa: **<length: 9>** eli nimi on 9 merkkiä. Walkthroughin mukaan tällä AP:lla ei ole asiakkaita, joten nimeä ei voi paljastaa odottamalla, vaan se pitää selvittää brute force menetelmällä eli lähetetään probe-kehyksiä eri nimillä, kunnes AP vastaa oikeaan.

Koska VM:ssä ei ollut valmista rockyou-sanalistaa eikä nettiyhteyttä, tein oman listan yleisistä 4-merkkisistä sanoista wifi- -etuliitteellä tekoälyn avulla, jossa nimi on 9 merkkiä = "wifi-" + 4 merkkiä: `for w in home work test cafe free ...; do echo "wifi-$w"; done > ~/wifi-list.txt`

Ajoin mdk4-työkalulla hyökkäyksen: `sudo iwconfig wlan0 channel 11` ja
`sudo mdk4 wlan0 p -t F0:9F:C2:6A:88:26 -f ~/wifi-list.txt`.

<img width="1932" height="856" alt="kuva" src="https://github.com/user-attachments/assets/f41610ad-ff3a-408f-8984-e74aab8847fb" />

Vastaukseksi tuli tekstä ja piilotettu ESSID, joka oli tässä tapauksessa wifi-free.

## b) Mitä opin ja mikä yllätti

Opin harjoitusta tutustuessa ja sivun materiaalia luettaessa syvemmin, että miten eri salaustasot näkyvät skannauksessa (OPN/WEP/WPA2/WPA3) ja miten helposti verkon suojaustason näkee ulkopuolelta. Suuresti myös yllätti se, että miten WiFi-hyökkäyksiä voi harjoitella täysin virtuaalisesti ilman fyysistä WiFi-korttia esim tässä mac80211_hwsim simuloi adapterit. Myös työkalujen määrä yllätti ja sekä, että miten paljon tietoa verkoista saa pelkällä passiivisella skannauksella (BSSID, kanava, salaus, liikennemäärä) ilman että on edes verkossa.

## c) Miten suhtautumiseni WLAN-turvallisuuteen muuttui

Ennen harjoitusta harvemmin olen miettinyt WLAN:in turvallisuutta. Sen verran tiedostan, että avoimeen verkkoon voi olla vaarallista mennä, koska kuka tahansa voi kuunnella liikennettä. Harjoituksen jälkeen ymmärsin, että WPA2 on myös heikko, jos salasana on yksinkertainen ja oletan, että monelle näin tilanne on. Ymmärrän nyt paremmin miksi oma kotiverkko kannattaa suojata vahvalla WPA2/WPA3-salasanalla. Myös hyökkääjän näkökulma avasi silmät: kuinka paljon verkosta paljastuu jo ennen kuin siihen edes yhdistää. Jatkossa aion tarkistaa oman kotiverkkoni salauksen ja varmistaa, että käytössä on riittävän pitkä ja vahva salasana, sekä suhtautua varauksella avoimiin verkkoihin. Aion myös tutkia kotiverkon laitteita ja mitä siellä tapahtuu tarkemmin jatkossa.

## Lähteet

Anthropic. 2026. Claude. Käytetty apuna sanalistan laatimisessa (Recon 04). Keskustelu: 30.11.2026.

Calvo Laorden, R. (r4ulcl). WiFiChallenge Lab. Saatavilla: https://lab.wifichallenge.com. Luettu: 30.11.2026.

Iso-Anttila, L. 2026. WiFi - luentomateriaali. Haaga-Helia ammattikorkeakoulu. Saatavilla: https://hhmoodle.haaga-helia.fi/pluginfile.php/5055846/mod_resource/content/1/01-WIFI.pdf. Luettu: 29.11.2026.

Karvinen, T. 2026. Verkkoon tunkeutuminen ja tiedustelu (tehtävänanto). Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/. Luettu: 30.11.2026.

WiFiChallenge Lab Walkthrough. Luettavissa: https://lab.wifichallenge.com. Luettu: 30.11.2026.

