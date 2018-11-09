## Montáž Raspberry Pi
Doporučujeme zakoupit Raspberry v sadě. Dostanete tak nejen příznivou cenu, ale kompletní seznam kompoment, které budete potřebovat:
* deska Raspberry Pi
* napájecí zdroj s micro USB konektorem, 2,5 A
* microSD paměťovou kartu: doporučujeme 8 nebo spíše 16 GB, class 10
* krabičku: můžete vynechat pokud kiosek bude uzavřená a vnitřní uspořádání umožní stabilní uchycení desky
* pasivní chladič na procesor: opět není povinný, ale vřele jej doporučujeme

Sada, kterou používáme na níže uvedeném videu, prodává například RPiShop.cz
![sada](http://rpishop.cz/1904-thickbox_default/raspberry-pi-3-vyhodna-sada-rpi3-8gb-msd-karta-25a-zdroj-krabicka.jpg)

Sestavení Raspberry je snadné. Zvládnete to za 3 minuty. Postup vám bude jasný, pokud shlédnete toto video:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=S4TF_ypnqWE
" target="_blank"><img src="http://img.youtube.com/vi/S4TF_ypnqWE/0.jpg" 
alt="Rozbalení a uvedení Rapsberry do provozu" width="600" height="400" border="10" /></a>

## Instalace operačního systému Raspian

Více pochopíte z následujícího videa (ENG)

<a href="http://www.youtube.com/watch?feature=player_embedded&v=HhGd4fDuiIo
" target="_blank"><img src="http://img.youtube.com/vi/HhGd4fDuiIo/0.jpg" 
alt="Příprava paměťové karty a instalace operačního systému Raspian" width="600" height="400" border="10" /></a>

## Instalace podpůrných aplikací a nastavení
### Automatický start prohlížeče Chromium
Upravte soubor

  `sudo nano /home/pi/.config/lxsession/LXDE-pi/autostart`

```
  @xset s noblank
  @xset s off
  @xset –dpms
  @chromium-browser --incognito --kiosk http://www.URL_vaseho_kiosku.cz nebo IP
```
### Automatické vypnutí Raspberry v určený čas
Na konec souboru
  `/etc/crontab`

přidejte řádek
  `30 18 * * * root shutdown -h now`

V případě, že máte v různých dnech jinou otevírací dobu, může pak vypadat zápis takto:

```
30 18 * * 1-5 root shutdown -h now
20 11 * * 6 root shutdown -h now
```
V pondělí až pátek se vypne kiosek v 18:30, v sobotu v 11:00.

Schéma zápisu události v cronu: MM HH DD OO WW. Nepoužité pozice nahraďte *

| pozice 	|  	hodnota|
|---	|---	|
|  	HH|  	hodina: 24h formát|
|  	DD|  	den v měsíci|
|  OO	|  	měsíc|
|  WW|  	den v týdnu: 0=neděle, 1=pondělí|

Raspberry Pi nemá vnitřní hodiny. Čas po zapnutí se načte z internetu. Pokud by zařízení k síti nebylo připojeno, je nutné zajistit zdroj času. Toto úmí množství rozšíření v ceně kolem 400 až 500 Kč.
Rozšíření [Witty Pi2 ](http://www.uugear.com/product/wittypi2/) má nejen vlastní hodiny, ale umí spravovat zapinání a vypínání celého Raspberry. Pokud zvolíte tuto cestu nemusíte řešit automatické zapínání externě.

### Automatické zapínání kiosku
Nejjednodušším řešením je časové spínaná zásuvka. Tu naprogramujete tak, aby v určený čas zapnula hlavní napájení kiosku. Spustíte se tedy nejen Raspberry, ale i monitor a případně i další potřebná zařízení. Pokud chcete šetřit elektrickou energii nastavte také čas, kdy se celý systém od napájení odpojí. Vždy by to mělo být až poté, co se Raspberry korektně vypne cronem.

![programovatelná zásuvka](https://www.koha.cz/images/tohu_wiki/timed_power.JPG)

## Instalace Tohu
Instalace Tohu je popsána zde: https://github.com/open-source-knihovna/tohu/wiki/Instalace