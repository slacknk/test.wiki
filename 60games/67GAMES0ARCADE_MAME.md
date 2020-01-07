# Arcade: MAME - The Multiple Arcade Machine Emulator

[![](http://zenway.ru/uploads/11_15/mame_001.png)](http://zenway.ru/page/mame) [![](http://www.danielandrade.net/wp-content/uploads/2008/01/simpsons.png) ![](http://www.danielandrade.net/wp-content/uploads/2008/01/teenage-mutant-ninja-turtles-iv-turtles-in-time.png)](http://www.danielandrade.net/2008/01/08/running-mame-games-on-ubuntu/)

MAME - эмулятор аркадных автоматов. M.A.M.E. расшифровывается как Multiple Arcade Machine Emulator - эмулятор множества аркадных машин. Предназначение MAME - восстановление и сохранение железа игровых автоматов в программном виде на компьютерах. До недавнего времени существовал еще проект MESS - мультисистемный эмулятор, сейчас же MAME - это MAME + MESS, т.е. эмулятор игровых автоматов + эмулятор различных систем.

* **Лицензия**: MAME (ссылка: [MAME Legal Information](http://mamedev.org/legal.html))
* **Сайт**: [Home of The MAME Project](http://mamedev.org/) | YouTube: [MameVideoSnaps](https://www.youtube.com/user/MameVideoSnaps)


**Скриншоты и видео**:

[![](http://landoflinux.com/images/mame_rom_select.png)](http://landoflinux.com/linux_mame_arcade_emulator.html)
[![](http://www.danielandrade.net/wp-content/uploads/2008/01/avspa.png)](http://www.danielandrade.net/2008/01/08/running-mame-games-on-ubuntu/)

* Видео и обзор одной из игр, которую можно запустить на MAME: 
  * Spider-Man: The Videogame [spidman] - [MameVideoSnaps](https://www.youtube.com/watch?v=HQmJ3K0-JkI)
  * Ninja Baseball Bat Man [nbbatman] - [MameVideoSnaps](https://www.youtube.com/watch?v=X_sR-Y8fp34) | [AVGN](https://www.youtube.com/watch?v=FCK_xGS51fU)


## Настройка
При первом запуске командой `mame` может появиться окно с предупреждением, No games found:

[![](http://zenway.ru/uploads/11_15/mini/mame_008.png)](http://zenway.ru/page/mame)

не пугаемся его оно просто сообщает, что _ROM_'ы игр не найдены - нам необходимо указать путь до каталога в котором будут лежать данные игры. Открываем файл `mame.ini` для правки настроек, но один момент, если не создался или нет каталога или данного файла в `~/.mame/` , прежде создаем данное для пользователя:
```
$ mkdir -p ~/.mame
$ cd ~/.mame
$ mame -createconfig
```
и открываем для редактирования файл `~/.mame/mame.ini`  и там `rompath`:
[![](http://2.bp.blogspot.com/-XzrIlZHN2-k/UG2MAMuHHII/AAAAAAAAHBc/d-NrAZ95iVE/s640/mame.ini-edit.png)](http://www.upubuntu.com/2012/10/how-to-install-mame-multiple-arcade.html)

нас интересует строчка с `rompath`, там будет что-то вида:
```
rompath                   $HOME/.mame/roms;/usr/share/games/mame/roms
```

изменяем на свой полный путь до rom'ов игр или добавляем через `;` еще свой путь. И в принципе после этого запускаем эмулятор и выбираем игру, на этом первоначальные настройки для первого запуска игры заканчиваются, дальше уже выбираете сами игру по списку и играете.


### Экран:
сделаем что бы игра запускалась не в полноэкранном режиме, для этого в `mame.ini` правим строчку window с 0 на 1:
```
# OSD VIDEO OPTIONS
window                    1
```

### Захват курсора мыши окном:
Если сделали запуск MAME в оконном режиме и немного напрягает то что окно захватывает на себе мышь и неудобно делать постоянно ALT+TAB, есть решение, в конфиге:
```
# CORE INPUT OPTIONS
mouse                     0
```
Тут только одно замечание, даже два:
1. сделав данное вы не сможете играть при помощи мыши (перемещаться по меню можете) и
1. если будете делать во время игры окно во весь экран - у вас мышь по прежнему будет захватываться, но и управлять вы по прежнему не сможете, повторный Alt+Enter возвращает курсор на экран.


## BIOS:
Большинство игр запускается просто, достаточно иметь rom (в 7zip или zip), но некоторым еще и необходим bios. В качестве примера приведем Battletoads [btoads.zip], там вот, данной игре необходим bios: BSMT2000 [bsmt2000.zip] , который нужно положить в папку/каталог/директорию roms эмулятора MAME, аналогично:
* Alien vs Predator [avsp] - qsound
* Battletoads [btoads] - bsmt2000
* Golden Axe II (Mega Play) [mp_gaxe2] - megaplay
* Golden Axe - The Duel (JUETL 950117 V1.000) [gaxeduel] - stvbios
* Metal Slug $N [mslug$N] - neogeo
* Streets of Rage (Mega-Tech) [mt_srage] - megatech
* Streets of Rage II (Mega Play) [mp_sor2] - megaplay
* ...&etc.


## Управление:
В принципе оно простое и его всегда можно подсмотреть при игре нажав клавишу _Tab_, там же и другие настройки.

Ссылки на информацию про hotkeys:
* http://strategywiki.org/wiki/MAME/Special_Keys
* http://emumame.ru/mame_soft.html

#### Основные кнопки такие:
```
Esc - Выход/Отмена
F3 - reset
~ - звук, тише/громче
F10 - ускорение игрового процесса
F7 - загрузка Вашего местоположения в игре
Shift+F7 - сохранение  Вашего местоположения в игре
P - пауза эмулятора
F2 - запуск меню настроек игрового автомата, управление там вверх-вниз и alt для выбора, но встречаются и с "=" и "-"
TAB - запуск меню настроек MAME
```

#### Игрок 1:
```
5 - Закинуть монетку (виртуальную), это для продолжений игры при проигрыше
1 - Start
Вверх | Вниз | Влево | Вправо - перемещение в игре или в меню
Ctrl  | Alt  | Space - для кнопок действий в игре
ЛКМ   | СКМ  | ПКМ - могут тоже служить кнопками действия при игре, назначения у них такие же, как у Ctrl | Alt | Space
```

#### Игрок 2:
```
6 - Закинуть монетку
2 - Start
R | F | D | G - перемещение в игре, для меню все таки стрелки остаются
Q | A | S - для кнопок действий в игре
````
и т.д. вроде как до 4 игроков, см. в настройках машины по управлению и его кстати можно поменять если оно по-умолчанию не устраивает


### Gamepad:
Джойстик/Геймпад то же прекрасно подключается и работает, если есть необходимость его выключить, то это Вам надо в `~/.mame/mame.ini` исправить строчку с `joystick`: 1 на 0
```
#
# CORE INPUT OPTIONS
#
joystick                  0
```

или же вот здесь (0/1/auto) для конкретного джойстика joy_idx1-8:
```
#
# SDL JOYSTICK MAPPING
#
joy_idx1                  auto
joy_idx2                  auto
joy_idx3                  auto
joy_idx4                  auto
joy_idx5                  auto
joy_idx6                  auto
joy_idx7                  auto
joy_idx8                  auto
sixaxis                   0
```

## Скриншоты:
[![](https://s20.postimg.cc/nhfpbq8c9/screen-160623-034540.png)](https://postimg.org/image/nhfpbq8c9/)
[![](https://s20.postimg.cc/p2g9vkgjd/screen-170622-122120.png)](https://postimg.org/image/p2g9vkgjd/)
[![](https://s20.postimg.cc/id9qfjv7d/screen-170622-122717.png)](https://postimg.org/image/id9qfjv7d/)

[![](https://s20.postimg.cc/fx7x1pd4p/screen-170622-141429.png)](https://postimg.org/image/fx7x1pd4p/)
[![](https://s20.postimg.cc/7hmxxxznd/screen-170622-141928.png)](https://postimg.org/image/nhfpbq8c9/)
[![](https://s20.postimg.cc/mp2xiari1/screen-170622-141716.png)](https://postimg.org/image/p2g9vkgjd/)

[![](https://s20.postimg.cc/3x168y7qx/screen-170611-075254.png)](https://postimg.org/image/id9qfjv7d/)
[![](https://s20.postimg.cc/q5hk56qpl/screen-170622-010056.png)](https://postimg.org/image/fx7x1pd4p/)
[![](https://s20.postimg.cc/d63cj2gmx/screen-170611-075218.png)](https://postimg.org/image/nhfpbq8c9/)

[![](https://s20.postimg.cc/tbzp5pltl/screen-170611-081058.png)](https://postimg.org/image/p2g9vkgjd/)
[![](https://s20.postimg.cc/ca6v3m6yh/screen-170611-081107.png)](https://postimg.org/image/id9qfjv7d/)
[![](https://s20.postimg.cc/6bt1tdnzt/screen-170611-081227.png)](https://postimg.org/image/fx7x1pd4p/)

[![](https://s20.postimg.cc/ccpvh71a1/screen-170625-213703.png)](https://postimg.org/image/nhfpbq8c9/)
[![](https://s20.postimg.cc/qe2qc0e61/screen-170611-071303.png)](https://postimg.org/image/p2g9vkgjd/)
[![](https://s20.postimg.cc/5jssbzlmh/screen-170924-224937.png)](https://postimg.org/image/id9qfjv7d/)

[![](https://s20.postimg.cc/ds7m2zqd5/screen-180324-163051.png)](https://postimg.org/image/fx7x1pd4p/) Fullscreen: [![](https://s20.postimg.cc/gzwss7xyx/screen-170611-084714.png)](https://postimg.org/image/gzwss7xyx/)

[![](https://s20.postimg.cc/5c7cbey7t/screen-170611-085609.png)](https://postimg.org/image/5c7cbey7t/)
[![](https://s20.postimg.cc/tfzlerkmx/screen-170924-030044.png)](https://postimg.org/image/5c7cbey7t/)
