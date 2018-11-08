## Jaký monitor zvolit
Volba monitoru je čistě na vás. Zvolte velikost, která bude odpovídat určení celého systému. V praxi jsme vyzkoušeli LCD panel s velikostí od 15.6 palců. Doporučujeme vybírat mezi LCD panely, které mají dotykovou vrstvu, ovládanou přes USB. Rozhodněte se, je-li pro systém důležitý zvuk. Pokud ano, můžete volit monitor, který přímo disponuje reproduktory. Je to často nejjednodušší řešení, protože zvuk zprovozníte pouze připojením kabelu mezi Raspberry a monitorem. Každopádně je možné osadit self-check i externím zvukovým systémem.
Co se týká uchycení, záleží na tom, jak je koncipovaná celá konstrukce self-check kiosku. Většinou bude monitor součástí nějaké konstrukce. To znamená, že pravděpodobně bude nutné odstranit původní stojan a pro uchycení ke konstrukci nebo zeď se použije VESA držák.

## Příklad přípravy monitoru Asus VT 168
### Vybalení
Po vybalení odstraníme z monitoru všechyn plastové ochranné fólie, samolepky a další přepravní ochranné prvky.
![](https://www.koha.cz/images/tohu_wiki/monitor_package.JPG)

### Panel s konektory
Monitor má několik konektorů pro projení s Raspberry. Využijeme konektor pro napájení, HDMI a USB konektor pro připojení dotykového ovládání. Pokud má monitor i vestavěnné reproduktory, můžeme 3.5 jackem připojit také zvukový výstup Raspberry.
![](https://www.koha.cz/images/tohu_wiki/monitor_connectors2.JPG)
![](https://www.koha.cz/images/tohu_wiki/monitor_connectors.JPG)

### Odstranění původního držáku
Monitory jsou většinou konstruovány pro klasické využití na stole. Mají tedy stojnu, na kterou navazuje talíř. Pokud chceme monitor připevnit pomocí VESA držáku, stojnu nebudeme potřebovat. Odtstraníme ji odšroubováním šroubů. Vzniklý otvor zaslepíme plastovou krytkou, která bývá součástí balení nebo necháme tak, ak je.
![](https://www.koha.cz/images/tohu_wiki/holder_2.JPG)

### Montáž VESA držáku
Zvolte vhodný VESA držák. Začněte tím, že zjistěte jakou rozteč má vybraný monitor. U většiny z vhodných úhlopříček to bude VESA 100. U větších monitorů múže být i větší. Dále volte typ držáku s ohledem na konstrukci kiosku. Může jít o jednoduchý držák, nebo složitější konstrukci s jedním nebo více klouby. V případě, že montujete monitor do nábytku něbo konstrukce, můžete využít i běžných konstrukčních materiálů jako jsou ocelové nebo hliníkové L a U profily.
![](https://www.koha.cz/images/tohu_wiki/vesa_wall.JPG)

Odstraňte plastové záslepky na zadní straně monitoru
![](https://www.koha.cz/images/tohu_wiki/vesa_holes.JPG)

Přišroubujte VESA držák.
![](https://www.koha.cz/images/tohu_wiki/vesa_mount.JPG)

Příklad složitějšího VESA držáku s klouby. Tento je vhodný při montáž na zeď nebo nábytku.
![](https://www.koha.cz/images/tohu_wiki/vesa_wall2.JPG)

Před zabudováním do nábytku nebo upevněním na zeď vyzkoušejte funkčnost. Monitor by měl zobrazovat a v desktopovém rozhraní by měla fungovat dotyková vrstva. Pokud máte monitor s reproduktory, vyzkoušejte také funkčnost zvuku a nastavte vhodnou hlasitost.

### Řešení problému s dotykovou vrstvou u některých LCD Egalax a Raspberry

Nainstalujte evdev
sudo apt-get install xserver-xorg-input-evdev

Změňte ovladač
sudo nano /usr/share/X11/xorg.conf.d/40-libinput.conf

na řádce touchscreen drive změňte libinput na evdev

Vypadat to pak nějak takto:
`Section "InputClass"`
        `Identifier "libinput tablet catchall"`
        `MatchIsTablet "on"`
        `MatchDevicePath "/dev/input/event*"`
        `Driver "libinput" <---- TADY na "evdev"`
`EndSection`

Více o tomto tématu na [Stackoverflow](https://stackoverflow.com/questions/48067023/egalax-touchscreen-raspberry-pi)
