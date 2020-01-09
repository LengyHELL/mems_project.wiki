# Bevezető
Ez egy projekt a Miktroelektromechanikai rendszerek órára.
A projektet Hingyi Martin (CGH096) és Lengyel Márk (LNXQYO) készítette.
A projekt magába foglal egy raspberry pi alapú játékkonzolt, amelyen egy saját készítésű tetris játék játszható.

A játék az SDL2 fejlesztői könyvtárat használja, amely az alábbi forrás alapján került telepítésre és beállításra:
* https://gist.github.com/Lokathor/e6fec720b722b8a6f78e399698cae6e4

A képernyő működéséhez szükséges fájlok telepítéséhez:
* https://learn.adafruit.com/adafruit-pitft-28-inch-resistive-touchscreen-display-raspberry-pi/easy-install-2

További információ:
* [Elkészítés](#Elkészítés)

# Elkészítés
Dokumentáció az elkészítés egyes lépéseiről.

## Az operációs rendszer előkészítése
Az [operációs rendszer képfájljait](https://www.raspberrypi.org/downloads/raspbian/) a gyártó weboldaláról lehet beszerezni, amit egy ún. [balenaEtcher](https://www.balena.io/etcher/) alkalmazás segítségével tudunk a memóriakártyára írni. A telepítéshez segítséget nyújt az [útmutató](https://www.raspberrypi.org/documentation/installation/installing-images/README.md).

## Az egyes hardverek csatlakoztatása
![pi kapcsolási rajz](https://github.com/LengyHELL/mems_project/blob/master/pictures/pi_kapcs_rajz1.jpg)
![töltő kapcsolási rajz](https://github.com/LengyHELL/mems_project/blob/master/pictures/chrg_kapcs_rajz1.jpg)


## Szükséges fájlok és csomagok beszerzése
* fe
* fe
* fe

## Rendszerfájlok módosítása
A "boot" mappában lévő fájlok közül módosítanunk kell az alábbiakat:
* cmdline.txt tartalmát a következőre:

        console=serial0,115200 console=tty1 root=PARTUUID=6c586e13-02 rootfstype=ext4 elevator=deadline / 
        fsck.repair=yes quiet rootwait logo.nologo

    Ez a módosítás arra szolgál, hogy a raspberry indításakor ne jelenjen meg a sok szöveg és a raspberry logo.

* config.txt -hez hozzáadni a következő sorokat

        disable_splash=1
        dtoverlay=pi3-disable-bt
        dtoverlay=pi3-disable-wifi
        boot_delay=0
        hdmi_cvt=320 240 60 1 0 0 0
        display_hdmi_rotate=1

        dtoverlay=gpio-key,gpio=21,active_low=1,label=GPIO_Enter,keycode=28
        dtoverlay=gpio-key,gpio=12,active_low=1,label=GPIO_Up,keycode=103
        dtoverlay=gpio-key,gpio=5,active_low=1,label=GPIO_Down,keycode=108
        dtoverlay=gpio-key,gpio=27,active_low=1,label=GPIO_Left,keycode=105
        dtoverlay=gpio-key,gpio=16,active_low=1,label=GPIO_Right,keycode=106

    A kódrészlet első fele a képernyő beállításait(méret, orientáció), továbbá a wifi és bluetooth hálózatok bekapcsoláskori autómatikus letiltását módosítja. A második részlet pedig a vezérlőgombok billentyűgombokra való leképezését teszi lehetővé.