# [Gamepad] Antimicro
Кнопка джойстика == Клавише на клавиатуре. Если есть необходимость назначить конкретные кнопки на джойстике - клавишами на клавиатуре , а именно сделать: R2 и L2 - F5 и F7, соответственно что бы были и системно, что бы эмулятор думал что Вы - F* нажимаете , а на деле кнопку на джойстике/геймпаде, есть специальные программы. Для Windows есть такая программа [Xpadder](http://www.xpadder.com/index.php?lang=russian), но она платная и для Win. И на фоне [joy2key](http://interreality.org/~tetron/technology/joy2key/), [QJoypad](http://qjoypad.sourceforge.net/) выделилась такая программа: [AntiMicro](https://github.com/Ryochan7/antimicro).

[![](http://3.bp.blogspot.com/-ev7YiuTkErU/VBwAHiLHkyI/AAAAAAAAUWg/LApvZlYqQD4/s400/antimicro-16.png)](http://www.webupd8.org/2014/09/gamepad-keyboardmouse-mapping-app.html)
[![](https://3.bp.blogspot.com/-lIL2XGrxUy0/Ujmz-fh6PcI/AAAAAAAAQRE/dHsR5KlBOxQ/s320/antimicro.png)](http://www.webupd8.org/2013/09/map-keyboardmouse-input-to-your-gamepad.html)

Данная программа поможет Вам назначить как отдельные кнопки, так и даже сделать, что бы кнопка на джойстике делала сочетание клавиш (Shift+F5 и т.д.). В настройках есть упоминание про стики, то что их на джойстике можно за действия мыши обозначить. Режимы джойстиков Xinput и Dinput она умеет. И что самое полезное, за счет по ходу udev, видеть-обнаруживать только что подключенный джойстик.

> AntiMicro is a graphical program that can be used to map keyboard keys and mouse controls to a gamepad. This functionality is useful for playing games with no built-in or poor gamepad support.

* Ссылки: [Сайт](https://github.com/AntiMicro/antimicro) | [WiKi](https://github.com/AntiMicro/antimicro/wiki) | [Downloads](https://github.com/AntiMicro/antimicro/releases) / [Main antimicro seems to be gone](https://github.com/Ryochan7/antimicro-packaging/issues/1)
  * _Старые ссылки_ (github.com/Ryochan7): [Сайт](https://github.com/Ryochan7/antimicro), [WiKi](https://github.com/Ryochan7/antimicro/releases), [Downloads](https://github.com/Ryochan7/antimicro/releases)
* Обзоры: [LOR - AntiMicro 2.6](https://www.linux.org.ru/news/games/10894612) | [Web Upd8](http://www.webupd8.org/search/label/antimicro?&max-results=8)

**Доп.информаци**, но по gamepad'ам:
* [Обзоры геймпадов и общая информация по производителям геймпадов](http://zamhomegamepad.blogspot.com/)
* [Таблица совместимости XBox-геймпада](https://support.xbox.com/ru-RU/xbox-on-windows/accessories/xbox-one-wireless-controller-differences-on-windows-operating-systems)
* [Input: xpad – add support for SteelSeries Stratus Duo](https://www.fclose.com/linux-kernels/tag/steelseries-com/)
  * [Win] [Stratus Duo 4 Light Blinking](https://www.reddit.com/r/steelseries/comments/b66ock/stratus_duo_4_light_blinking/) + [Stratus XL](https://www.reddit.com/r/steelseries/comments/4giebi/steel_series_stratus_xl_all_4_led_lights_blinking/)
  * [Fix for Windows 10 connectivity problem](https://www.amazon.com/SteelSeries-Stratus-Wireless-Gaming-Controller/dp/B07N3C4RLM)

## Установка

### Ubuntu / LinuxMint
* в mint-17.1_64 прекрасно все поставилось и увиделось, установка простая с подключением репозитория автора:
```
$ sudo add-apt-repository ppa:ryochan7/antimicro
$ sudo apt-get update
$ sudo apt-get install antimicro
```

### Arch_AUR
* в aur билд для сборки программы есть
  * https://aur.archlinux.org/packages/?&K=antimicro

### Slackware_SBo (14.1, 14.2)
* https://slackbuilds.org/result/?search=antimicro&sv=
```
# sbopkg -Bki "SDL2 antimicro"
```

### Другие сборки
помимо всего прочего автор на git выкладывает и другие пакеты для отдельных диструбутивов 
* [antimicro/releases](https://github.com/AntiMicro/antimicro/releases) | [старый сайт](https://github.com/Ryochan7/antimicro/releases)
  * есть даже собранная версия для Windows и для Debian (пакет, н-р: `antimicro_2.11.1-1.jessie_i386.deb`)


## Disable Read Access: _slack14.1
Disable Read Access (udev/rules.d): как уже было отмечено на mint-17.1 все увиделось и подключилось, есть мысль, что это за счет того что **Ubuntu** и у них где-то прописано правило для джойстика xbox360 или же ставили цель такую для desktop'ного дистрибутива, что желательно, наверняка. Для **Slackware**-14.1 придется повозиться, для Arch м.б. тоже придется, решение есть в виде правила, в принципе на ВиКи все сказано: 
* [Methods-for-Disabling-Joystick-Reading-in-Linux](https://github.com/Ryochan7/antimicro/wiki/Methods-for-Disabling-Joystick-Reading-in-Linux)
```
$ cat /etc/udev/rules.d/99-custom.rules

# Set joystick devices to be owned by games group 
KERNEL=="js*", SUBSYSTEM=="input", MODE="660", GROUP="games" 

# Set force-feedback devices to be owned by games group 
KERNEL=="event*", SUBSYSTEM=="input", MODE="660", GROUP="games" 
```
и как таковое правило в git'е есть и наверняка неспроста: [40-uinput.rules](https://github.com/Ryochan7/antimicro/blob/master/other/40-uinput.rules)

* Данное правило `./other/40-uinput.rules` , даст возможность увидеть данной программой джойстик, еще было замечено заметил, уже правда для другой программы: эмулятор [higan](http://slackbuilds.org/repository/14.1/games/higan/?search=higan) не хотел находить джойстик, если сделаем сделал как ВиКи описано

Создадим файл-правило `/etc/udev/rules.d/99-custom.rules` с содержимым:
```
#SUBSYSTEM=="misc", KERNEL=="uinput", MODE="0660", GROUP="users"

# Set joystick devices to be owned by games group 
#KERNEL=="js*", SUBSYSTEM=="input", MODE="660", GROUP="users" 

# Set force-feedback devices to be owned by games group 
KERNEL=="event*", SUBSYSTEM=="input", MODE="660", GROUP="users"
```
* здесь группа **users** в которую входят пользователи в Slackware, 
* группу **games** создавать надобности не вызвало и джойстик/геймпад увиделся там-и-там, даже сервис udev не пришлось перезапускать и уж тем более систему, настройки-правила udev подхватятся тут же.

Для **Slackware-14.2** не пришлось никаких манипуляций с `.rules` проделывать, просто установите программу и джойстик увидется (xbox360 точно)


## Build: Qt4
Если в системе установлено qt4 и 5, и не получается собрать при qt5, то перед cmake можно конкретно указать с каким qt собирать программу:
* `QT_SELECT=4  cmake`
примерный полный вариант:
```
mkdir -p build
cd build
QT_SELECT=4 cmake \
  -DCMAKE_C_FLAGS:STRING="$SLKCFLAGS" \
  -DCMAKE_CXX_FLAGS:STRING="$SLKCFLAGS" \
  -DCMAKE_INSTALL_PREFIX=/usr \
  -DMAN_INSTALL_DIR=/usr/man \
  -DLIB_DIR=lib${LIBDIRSUFFIX} \
  -DLIB_SUFFIX=${LIBDIRSUFFIX} \
  -DCMAKE_BUILD_TYPE=Release \
  -DUSE_SDL_2=ON -DWITH_UINPUT=ON -DWITH_XTEST=ON \
  .. || exit 1
```

## SDL_2.0.5
Если у Вас обновилось SDL2 до 2.0.5 и antimicro перестал видеть реакцию на нажатие кнопок на gamepad, то вот 
* https://github.com/AntiMicro/antimicro/issues/71
  * данное исправили и в релиз [2.23](https://github.com/AntiMicro/antimicro/releases/tag/2.23) исправление вошло


## RetroPad
Hotkeys для RetroArch - прикрутим в соответствии с клавишами на клавиатуре, джойстик для RetroArch

> The RetroPad Abstraction - The RetroPad is a joypad abstraction interface defined by the Libretro API

libRETRO -> Getting Started with RetroArch -> [Navigating the GUI](https://www.libretro.com/index.php/getting-started-with-retroarch/) или вот еще:
* RetroPie-Setup: [RetroArch Configuration](https://github.com/RetroPie/RetroPie-Setup/wiki/RetroArch-Configuration)
* EmuGen: [Dummies Guide: RetroArch](http://emulation.gametechwiki.com/index.php/Dummies_Guide:_RetroArch)

Должно получиться как-то так, если касаться xbox360-gamepad:
* Retropad_360pad: [![](https://www.team-mediaportal.com/wiki/download/attachments/10454963/Retropad_360pad.png?version=1&modificationDate=1457747436000&api=v2)](https://docs.libretro.com/specs/retropad/)

* Отметить хотелось, что это личное предпочтение такое проделывать для RetroArch: Клавиатура + AntiMicro + Геймпад. В самом же в RA все нормально подхватывается: [Настройка emulationstation для windows](https://youtu.be/BuKe7bUm8q8?t=234)

[![](http://emulation.gametechwiki.com/images/thumb/0/08/Retro_Menu.png/48px-Retro_Menu.png) ![](http://emulation.gametechwiki.com/images/thumb/f/fa/PS3_Home.png/48px-PS3_Home.png) ![](http://emulation.gametechwiki.com/images/thumb/6/6e/360_Guide.png/48px-360_Guide.png)](http://emulation.gametechwiki.com/index.php/Dummies_Guide:_RetroArch)
