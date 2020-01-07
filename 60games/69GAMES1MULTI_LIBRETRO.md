# libretro: RetroArch (frontend for the libretro API)
```
Libretro is a simple API that allows for the creation of games and emulators.
RetroArch is a frontend for emulators, game engines and media players.
```
[![](https://www.libretro.com/wp-content/uploads/2013/10/copy-libretro_final_thumb.png) ![](https://cs5-1.4pda.to/3782725.png)](https://www.libretro.com/index.php/api/)

**Libretro** представляет собой API (Application Programming Interface), а **RetroArch** является оболочкой (GLUI) на базе Libretro API для взаимодействия с ней (Libretro-powered frontend), позволяющей использовать различные эмуляторы классических игровых консолей через общий API. Более подробная информация что такое libretro-api в слайдах, таблицах и схемах: [RetroArch/Libretro Technical Brochure](http://www.libretro.com/wp-content/uploads/2014/03/RetroArch-Libretro-Technical-Brochure.pdf) (PDF).

**Ссылки**: [GitHub](https://github.com/libretro) | [Powered by Libretro](https://www.libretro.com/index.php/powered-by-libretro/) (Libretro-powered frontends и distributions)
* [Libretro](https://www.libretro.com/) - a crossplatform application API, powering the crossplatform gaming platform RetroArch.
* [RetroArch](https://www.retroarch.com/) - a cross-platform, sophisticated frontend for the libretro API.
* [Getting Started with RetroArch](https://www.libretro.com/index.php/getting-started-with-retroarch/)
* [Libretro/RetroArch Documentation Center](https://docs.libretro.com/)
* [Libretro wiki](https://wiki.libretro.com/index.php?title=Main_Page)

Дополнительные ссылки на **обзоры и инструкции**:
* [Libretro API / RetroArch](http://zenway.ru/page/retroarch) (Zen Way)
* [RetroArch - Мультиплатформенный эмулятор](https://4pda.ru/forum/index.php?showtopic=423822) (4PDA)
* [Retroarch - это интерфейс для эмуляторов, основанный на API libretro](http://www.emu-land.net/forum/index.php?topic=60676.0) (Emu-Land.net)


## Настройка
Если у вас 2 монитора + видеокарта intel и при полном экране или переносе окна на 2 монитор - RetroArch (1.7.0) выдает темный экран или фризится:
* [RetroArch freezes on startup](https://forums.libretro.com/t/retroarch-freezes-on-startup-resolved/14349). В `20-intel.conf` или `/etc/X11/xorg.conf` - `Section "Device"` пропишите: `Option "DRI" "3"`
```
Section "Device"
 Driver     "intel"
 Identifier "Intel Graphics"
 Option     "DRI"  "3"
EndSection
```

* `cat /var/log/Xorg.0.log | grep DRI`
```
slackware64-14.2 $ cat /var/log/Xorg.0.log | grep DRI
[    17.512] (**) intel(0): Option "DRI" "3"
[    17.526] (II) intel(0): [DRI2] Setup complete
[    17.526] (II) intel(0): [DRI2]   DRI driver: i965
[    17.526] (II) intel(0): [DRI2]   VDPAU driver: va_gl
[    17.526] (II) intel(0): direct rendering: DRI2 DRI3 enabled
[    17.566] (II) GLX: Initialized DRI2 GL provider for screen 0
```
```
mint64-17.3 $ cat /var/log/Xorg.0.log | grep DRI
[     6.559] Initializing built-in extension DRI3
[     6.559] Initializing built-in extension XFree86-DRI
[     6.559] Initializing built-in extension DRI2
[     6.601] (II) intel(0): [DRI2] Setup complete
[     6.601] (II) intel(0): [DRI2]   DRI driver: i965
[     6.601] (II) intel(0): [DRI2]   VDPAU driver: i965
[     6.601] (II) intel(0): direct rendering: DRI2 Enabled
[     6.631] (II) GLX: Initialized DRI2 GL provider for screen 0
```
