# Bevezető
Ez egy projekt a Miktroelektromechanikai rendszerek (GKNB_INTM020) órára.
A projektet Hingyi Martin (CGH096) és Lengyel Márk (LNXQYO) készítette.
A projekt magába foglal egy raspberry pi alapú játékkonzolt, amelyen egy saját készítésű tetris játék játszható.

További információ:
* [Elkészítés](#Elkészítés)
    * [Az operációs rendszer előkészítése](#Az-operációs-rendszer-előkészítése)
    * [Az egyes hardverek csatlakoztatása](#Az-egyes-hardverek-csatlakoztatása)
    * [Szükséges fájlok és csomagok beszerzése](#Szükséges-fájlok-és-csomagok-beszerzése)
    * [Rendszerfájlok módosítása](#Rendszerfájlok-módosítása)
* [Használat](#Használat)
    * [A főmenü elemei](#A-főmenü-elemei)
    * [Statisztikák](#Statisztikák)
    * [Játék kezdése](#Játék-kezdése)

# Elkészítés
Dokumentáció az elkészítés egyes lépéseiről.

## Az operációs rendszer előkészítése
Az [operációs rendszer képfájljait](https://www.raspberrypi.org/downloads/raspbian/) a gyártó weboldaláról lehet beszerezni, amit egy ún. [balenaEtcher](https://www.balena.io/etcher/) alkalmazás segítségével tudunk a memóriakártyára írni. A telepítéshez segítséget nyújt az [útmutató](https://www.raspberrypi.org/documentation/installation/installing-images/README.md).

## Az egyes hardverek csatlakoztatása
Az egyes gombok két csatlakoztatási ponttal rendelkeznek, amelyekhez a kábeleket lehet forrasztani.

A raspberryhez a kábeleket a következő módon kell csatlakoztatni:
> ![pi kapcsolási rajz](https://github.com/LengyHELL/mems_project/blob/master/pictures/pi_kapcs_rajz1.jpg)

Az akkumulátor és a raspberry közt a kapcsolatot a töltő és tápellátáó modul létesíti. A csatlakozások és forrasztások a következők:
> ![töltő kapcsolási rajz](https://github.com/LengyHELL/mems_project/blob/master/pictures/chrg_kapcs_rajz1.jpg)


## Szükséges fájlok és csomagok beszerzése
A képernyő működéséhez szükséges csomagokat a következő [útmutató](https://learn.adafruit.com/adafruit-pitft-28-inch-resistive-touchscreen-display-raspberry-pi/easy-install-2) alapján lehet beszerezni és konfigurálni.

A fájlok letöltése:

        cd ~
        wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/adafruit-pitft.sh

A futtatáshoz szükséges engedélyek megadása és futtatás:

        chmod +x adafruit-pitft.sh
        sudo ./adafruit-pitft.sh

A futtatás után megjelenik egy menü, itt először esetünkben az 1. opciót (2.8" resistive), a második esetben a 2.opciót, majd ezután a második kérdésre "Would you like the HDMI display to mirror to the PiTFT display?" válasszuk a "yes" opciót, mert szeretnénk a hdmi kimenetünket a képernyőre tükrözni.

A játék programjának a lefuttatásához szükség lesz az [SDL2](https://www.libsdl.org/) fejlesztő eszközökre. Ezeket a következő [útmutató](https://gist.github.com/Lokathor/e6fec720b722b8a6f78e399698cae6e4) segítségével tudjuk telepíteni.

Az előző verziókat el kell távolítani, mert azok az [SDL2](https://www.libsdl.org/) asztali verziójához szükséges könyvtárak:

        sudo apt-get remove -y --force-yes libsdl2-dev
        sudo apt-get autoremove -y
        # biztonsági másolat készítése
        sudo mv /usr/lib/arm-linux-gnueabihf/libSDL2-2.0.so.0 /usr/lib/arm-linux-gnueabihf/libSDL2-2.0.so.0.backup

Csomagok beszerzése a telepítéshez:

        sudo apt-get install libfontconfig-dev qt5-default automake mercurial libtool libfreeimage-dev \
          libopenal-dev libpango1.0-dev libsndfile-dev libudev-dev libtiff5-dev libwebp-dev libasound2-dev \
          libaudio-dev libxrandr-dev libxcursor-dev libxi-dev libxinerama-dev libxss-dev libesd0-dev \
          freeglut3-dev libmodplug-dev libsmpeg-dev libjpeg-dev

Az [SDL2](https://www.libsdl.org/) telepítése (a letöltött fájlok a futtatás helyén lévő könyvtárba kerülnek):

        hg clone https://hg.libsdl.org/SDL
        cd SDL
        ./autogen.sh
        ./configure --disable-pulseaudio --disable-esd --disable-video-mir \
          --disable-video-wayland --disable-video-opengl --host=arm-raspberry-linux-gnueabihf --prefix=/usr
        make
        sudo make install

A kiegészítő könyvtárakat is letöltjük:

        cd ..
        wget http://www.libsdl.org/projects/SDL_image/release/SDL2_image-2.0.2.tar.gz
        wget http://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-2.0.2.tar.gz
        wget http://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-2.0.14.tar.gz

        tar zxvf SDL2_image-2.0.2.tar.gz
        tar zxvf SDL2_mixer-2.0.2.tar.gz
        tar zxvf SDL2_ttf-2.0.14.tar.gz

Majd felépítjük és telepjük:

        cd SDL2_image-2.0.2 
        ./autogen.sh 
        ./configure --prefix=/usr
        make 
        sudo make install
        cd ..

        cd SDL2_mixer-2.0.2 
        ./autogen.sh 
        ./configure --prefix=/usr
        make 
        sudo make install
        cd ..

        cd SDL2_ttf-2.0.14
        ./autogen.sh
        ./configure --prefix=/usr
        make
        sudo make install
        cd ..

Ezek után a játék forráskódját átmásoljuk a memóriakártyára és a "tetris_pi/cmp_pi.sh" szkript futtatásával lefordítjuk a játékprogramot egy raspberry pi által futtatható alkalmazásra.

## Rendszerfájlok módosítása
A gombok megfelelő működéséhez és a megfelelő működéshez szükség van néhány módosításra.

A "boot" mappában lévő fájlok közül módosítanunk kell az alábbiakat:
* cmdline.txt tartalmát a következőre:

        console=serial0,115200 console=tty1 root=PARTUUID=6c586e13-02 rootfstype=ext4 elevator=deadline / 
        fsck.repair=yes quiet rootwait logo.nologo

    Ez a módosítás arra szolgál, hogy a raspberry indításakor ne jelenjen meg a sok szöveg és a raspberry logo.

* config.txt -hez hozzáadni a következő sorokat

        disable_splash=1
        dtoverlay=pi3-disable-bt
        dtoverlay=pi3-disable-wifi

        dtoverlay=gpio-key,gpio=21,active_low=1,label=GPIO_Enter,keycode=28
        dtoverlay=gpio-key,gpio=12,active_low=1,label=GPIO_Up,keycode=103
        dtoverlay=gpio-key,gpio=5,active_low=1,label=GPIO_Down,keycode=108
        dtoverlay=gpio-key,gpio=27,active_low=1,label=GPIO_Left,keycode=105
        dtoverlay=gpio-key,gpio=16,active_low=1,label=GPIO_Right,keycode=106

    A kódrészlet első fele a wifi és bluetooth hálózatok bekapcsoláskori autómatikus letiltását módosítja. A második részlet pedig a vezérlőgombok billentyűgombokra való leképezését teszi lehetővé.

* .bashrc fájlhoz hozzáadni a következőt

        ./mainscript

    Ez a fájl már az operációs rendszer alapkönyvtárában található, a szkript (.bashrc) a konzol indításakor lefut, ezért a hozzáadott sor is futtatásra kerül a konzol indításakor. A fájlban (mainscript) szereplő parancsok a játék indítását, majd az abból való kilépés után a rendszer leállítását végzik.

# Használat
A konzolt az alján lévő kapcsoló segítségével tudjuk bekapcsolni, majd a bootolási folyamatok után egyből a játék főmenüje köszönt minket. A menük léptetéséhez a jobb oldalon található "fel", "le", "jobbra", "balra" gombokat lehet használni, a kiválasztást pedig a bal oldalon levő "kiválaszt" gombbal lehet elvégezni. Kikapcsolás után a kapcsolót alaphelyzetbe kell állítani.

## A főmenü elemei
A főmenüből (Main menu) érhető el a játék minden funkciója.
* "Continue" - a legutóbb megkezdett játék folytatása
* "New game" - új játék indítása
* "Statistics" - a játékos statisztikái
* "Exit" - kilépés a játékból és a konzol leállítása
> ![főmenü](https://github.com/LengyHELL/mems_project/blob/master/pictures/scs1.png)
>
> A főmenü.

## Statisztikák
A statisztikák (Statistics) menüpont játékos által elért legnagyobb pontszámot, a játékkal töltött időt, a lejátszott játékok számát, és egyéb statisztikákat jelez.
> ![statisztikák](https://github.com/LengyHELL/mems_project/blob/master/pictures/scs2.png)
>
> Statisztikák menü.

## Játék kezdése
A menüpont (New game) kiválasztásával kezdetét veszi egy új játék. Az egyes elemeket a "jobbra", "balra" gombokkal lehetséges vízszintesen mozgatni. A "fel" gomb megnyomásával az alakzatokat lehet forgatni, a "le" gomb megnyomásával a függőleges sebességet lehet gyorsítani. Játék közben a kiválaszt gomb lenyomásával szüneteltetni lehet a játékot. Ilyenkor megjelenik egy szüneteltetési menü (Game paused).
* "Resume" - visszatérés a játékhoz
* "Restart" - a játék újrakezdése
* "Exit to Main menu" - kilépés a főmenübe
> ![szünet menü](https://github.com/LengyHELL/mems_project/blob/master/pictures/scs3.png)
>
> Szüneteltetés menü.