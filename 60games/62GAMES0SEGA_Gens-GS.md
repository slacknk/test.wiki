# Sega MD-Genesis/CD/32X: Gens/GS
Эмулятор игровой консоли Sega Genesis, так же умеет эмулировать Sega CD и 32x, но не поддерживает Master System и Game Gear, является форком другого эмулятора - Gens.

[![](http://1.bp.blogspot.com/-xqD357Xs3Zk/UGzkzsuZ9gI/AAAAAAAAAZQ/5MrcMa1V5GM/s400/gens-gs-r7-linux-sonic-2.png)](http://mdk137.blogspot.ru/2012/10/testando-emulador-gensgs-no-ubuntu-linux.html)

* Сайты / ссылки: [Gens/GS - Sega Retro](http://segaretro.org/Gens/GS) | [Gens for Linux ubuntu package](http://ubuntuforums.org/showthread.php?t=290008)
  * [Руководство](http://www.fantasyanime.com/emuhelp/emuhelp_gens.htm) про различные режимы фильтров и не только в Gens, но применимо и для данного эмулятора

[![](http://segaretro.org/images/a/a4/GensGS.png)](https://segaretro.org/Gens/GS)
[![](https://ariyasawanda.files.wordpress.com/2011/12/x-men.png?w=300)](http://ariyasawanda.blogspot.ru/2011/12/some-games-in-my-slackware.html)


## Установка:

### Arch Linux и x86_64:
Собрать для 64 его непросто, но у Arch реализация для 64 есть: [AUR](https://www.archlinux.org/packages/?sort=&q=gens-gs), там правда все таки через lib32 все это дело реализовали

### Deb-system:
На сайте segaretro.org есть готовый еще deb-пакет: _Gens/GS Release 7 (Ubuntu 8.04+, i386) (2.24 MB)_, проверено на 64 - Mint-17.1 / Ubuntu-14.04 - работает прекрасно.

### Slackware:
* Так же для Slackware есть готовый пакет:
  * Gens/GS Release 7 (Slackware 13.0, i486) (2.16 MB) - он по ходу собран при помощи SlackBuild'а из SBo. 

* На SBo - билд для сборки пакета есть так же 
  * [gens-gs](http://slackbuilds.org/result/?search=gens-gs&sv=)


[![](https://duskfire.files.wordpress.com/2011/12/gens_gs.png?w=300&h=187)](https://duskfire.wordpress.com/2011/12/17/emulators-on-linux-part-3/)


## Документация
Документация (html) и информация:
* Если пакет установлен в системе , чаще всего документация по данному эмулятору кладется, лежит в 
  * `/usr/share/doc/gens/manual/index.html` или
  * `/usr/doc/gens-gs-r7/manual//index.html`
* Если пройдете в Меню: Help - Manual , в общем, по идеи она должна будет открыться


## Настройки
Настройки и замечания: 

* Замечено что во время работы, когда эмулируем во весь экран (Alt+Enter) включается какой-то свой режим и настройка: меняется разрешение экрана, сбрасываются фильтры, настроенные при оконном режиме их задать конечно можно (кнопки F11 и F12), но все равно неприятно.

* Далее, в настройка _Graphics_, если включить _SLD+OpenGL_ (Shift+R) и врубить какой-нибудь фильтр , скажем hq*x, тормоза жуткие, может дело в слабой видеокарте, но просто есть с чем сравнивать (nestopia, snes9x, kega-fusion), на других-то эмуляторах все нормально. По этому для данного эмулятора посоветовал бы остановиться на оконном режиме и SDL, на котором если включим даже _hq3x_ тормозов нет, да, еще, при таком режиме и от фильтров по ходу задается размер окна (по этому 3x и выбрал).

* VSync понятие у него есть, но при SDL оно не работает, настройка в xorg.conf:
  * `Option "TearFree" "true"`

* Рекомендуемые настройки видео в качестве вывода:
  * - Graphics - Backend - SDL
  * - Graphics - Render - hq3x
  * - Graphics - Frame Skip - 0

* Gamepad - все настраивается, кнопки подхватываются для управления
