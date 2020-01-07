# [SNES] Snes9x (snes9x-gtk)
[![](http://www.snes9x.com/utilcave_com/middleton/img.webp?dirname=snes9x_com&img=/logo/snes9x_com&ecb=161-1)](http://www.snes9x.com/)

[![](http://s20.postimg.cc/lrylznb09/screen_161027_032804.png)](http://postimg.org/image/lrylznb09/)
[![](http://www.snes9x.com/images/zelda_thumb.jpg)](http://www.snes9x.com/screenshots.asp)
[![](https://s20.postimg.org/envttpbft/screen-180325-152711.png)](https://postimg.org/image/envttpbft/)

**Snes9x** - эмулятор Super Nintendo (SNES: Super NES / Super Nintendo Entertainment System (TM)). Для данного эмулятора существует удобный gtk-порт: snes9x-gtk и который имеется в большинстве [репозиториев](https://packages.debian.org/search?keywords=snes9x) дистрибутивов.

**Лицензия**: с лицензией, если разбираться, прям какая-то неразбериха может показаться, хорошо про на что как расписано [здесь](https://code.google.com/p/snes9x-gtk/), а именно имеем: код открыт, 
* сам snes9x - freeware и as-is для некоммерческого и личного использования, а вот 
* snes9x-gtk - GNU LGPL 2.1 и под Snes9x лицензией.

![](https://raw.githubusercontent.com/snes9xgit/snes9x/master/gtk/data/snes9x_32x32.png) **Сайты**: [snes9x](http://www.snes9x.com/)| [snes9x-gtk](https://code.google.com/p/snes9x-gtk/) | [snes9x-gtk_git](https://github.com/snes9xgit/snes9x)

[![](https://s20.postimg.cc/7hirg1epl/screen-170522-012641.png)](https://postimg.org/image/7hirg1epl/)
[![](https://s20.postimg.cc/ghs01icop/screen-170608-002259.png)](https://postimg.org/image/ghs01icop/)
[![](https://s20.postimg.cc/4whbmvxrt/screen-170606-015853.png)](https://postimg.org/image/4whbmvxrt/)

[![](https://s20.postimg.cc/5q8hcd0mx/games_snes9x_chrono_gato.png)](https://postimg.org/image/5q8hcd0mx/)
[![](https://s20.postimg.cc/y4dww8o6x/screen_160701_204158.png)](https://postimg.org/image/y4dww8o6x/)
[![](http://s20.postimg.cc/lrylznb09/screen_161027_032804.png)](http://postimg.org/image/lrylznb09/)

Полезные ссылки: Man-page - [snes9x-gtk.6](http://slackbuilds.org/repository/14.1/games/snes9x/)
* Документация и текста лицензий [snes9x](https://github.com/snes9xgit/snes9x/tree/master/docs) и [snes9x-gtk](https://github.com/snes9xgit/snes9x/tree/master/gtk/doc)
* Про настройку и описание данного эмулятора (англ.яз) [fantasyanime.com](http://www.fantasyanime.com/emuhelp/emuhelp_snes9x.htm)

## Установка

### Ubuntu / LinuxMint
* [Why was ppa:bearoso/ppa removed from launchpad?](https://github.com/snes9xgit/snes9x/issues/110) (["Random Stuff" team](https://launchpad.net/~random-stuff/+archive/ubuntu/ppa))
```
$ sudo add-apt-repository ppa:bearoso/ppa
$ sudo apt-get update
$ sudo apt-get install snes9x-gtk
```

### [Slackware / SBo](https://slackbuilds.org/result/?search=snes9x&sv=)
```
# sbopkg -i snes9x
```


## Сборка
* Для сборки с gtk2: 
  * `--with-gtk2`
* Полезные ключи для сборки:
  * `--with-opengl --with-joystick --with-netplay --with-gtk3`
* 1.53-gtk2 - именно такая версия в SBo для Slackware-14.1 собирается, но что самое печальное были замечены тормоза при gtk2, если во время игры лезть в настройки, но выход есть, указать во время сборки что бы собиралось под gtk3:
  * `--with-gtk3`;
* Здесь же, помимо тормозов с версией `1.53` и `gtk2` могут попасться игры, которые будут вылетать с подобной ошибкой: 
  * [[snes9x-gtk] Emulator crash with Chrono Trigger](https://bugs.archlinux.org/task/40866) (и еще н-р: _Simpsons, The - Bart's Nightmare_), берем исходники из git и собираем с ними и все будет нормально, самый хороший плюс еще здесь, что и gtk2-версию собрать спокойно можете и тех тормозов, которые могут быть замечены в релизной версии не будет, в общем совет: собирайте git-версию и не пожалеете.


## Советы и замечания
* Если предпочитаете и пользуетесь фильтрами, но железо слабое и испытываете тормоза во время игры - попробуйте HQ2x и аппаратное ускорение OpenGL

[![](https://s20.postimg.cc/42edutt2x/screen_161026_052126.png)](https://postimg.org/image/42edutt2x/)
[![](https://s20.postimg.cc/kbzi0lxfd/screen_161024_015557.png)](https://postimg.org/image/kbzi0lxfd/)
[![](http://storage1.static.itmages.ru/i/15/0706/s_1436216112_2801988_46f4177e74.jpeg)](http://storage1.static.itmages.ru/i/15/0706/h_1436216112_2801988_46f4177e74.jpeg)


### Управление
Gamepad, snes9x прекрасно подхватывает кнопки геймпада/джойстика, очень хороший из плюсов его, что он даже кнопки на джойстике для сохранения-загрузки положения в игре может даже задействовать;

**Управление** и хоткеи из Win-версии, которые могут быть полезны при прикручивании клавиш к джойстику через [AntiMicro](https://github.com/AntiMicro/antimicro):
* в Lin-версии же практически все кнопки-клавиши в настройках Unset и надо самому назначать

#### Input configuration
[![](https://s20.postimg.cc/q26268vih/screen-180128-005739.png)](https://postimg.org/image/q26268vih/)
[![](https://s20.postimg.cc/l3ijrowuh/screen-180127-232451.png)](https://postimg.org/image/l3ijrowuh/)
[![](https://s20.postimg.cc/ozvvnopjt/screen-180127-232514.png)](https://postimg.org/image/ozvvnopjt/)

#### Customize Hotkeys
[![](https://s20.postimg.cc/sw97joi95/screen-180127-232947.png)](https://postimg.org/image/sw97joi95/)
[![](https://s20.postimg.cc/si7vknqm1/screen-180127-232952.png)](https://postimg.org/image/si7vknqm1/)
[![](https://s20.postimg.cc/tlrzw1qih/screen-180127-232956.png)](https://postimg.org/image/tlrzw1qih/)


## Cheats
Данный эмулятор имеет режим взломщика кодов (Game Genie, Pro Action Replay).
1. Запускаете эмулятор, потом rom/игру
1. Затем в окне эмулятора Опции - Читы... (англ. Опции - Читы...)

[![](https://s20.postimg.cc/t00qp6x89/screen-170528-182623.png)](https://postimg.cc/image/t00qp6x89/)
[![](https://s20.postimg.cc/os5ygfvsp/screen-170528-183007.png)](https://postimg.cc/image/os5ygfvsp/)
[![](https://s20.postimg.cc/otkhnln09/screen-170528-184517.png)](https://postimg.cc/image/otkhnln09/)

Чит коды можно найти на различных ресурсах в сети, в том числе:
* http://www.cheatzilla.com/
* http://gamehacking.org/system/snes
* http://bsfree.shadowflareindustries.com/index.php?s=4
* http://gamegenie.com/cheats/gamegenie/snes/index.html

Хотелось отдельно отметить именно **CheatZILLA.com** и **GameHacking.org**, у них на страницах когда вы найдете искомую игру вы можете спокойно скачать cht-файл и подсунуть эмулятору в каталог где должны храниться читы (Опции - Настройки - Файлы - Читы:), не забудьте только переименовать файл, что бы он был с таким же названием, как и ROM. Н-р:
* ROM: Virtual Bart (U) [!].smc
* CHT: Virtual Bart (U) [!].cht

и судя по всему .cht-файлы получаемые после ввода кодов - совместимы еще и с таким эмулятором как ZSNES. Virtual Bart здесь плохой пример правда, но для ознакомления с подсовыванием cht-файла пойдет, а так лучше читы его отсюда брать [Pro Action Replay](http://bsfree.shadowflareindustries.com/?s=4&d=5&g=2518), [Game Genie](http://bsfree.shadowflareindustries.com/?s=4&d=2&g=2518)


## Версии
* `== 1.53a` -- [old_title and icon](https://github.com/snes9xgit/snes9x/commits/master?after=8387fce0e5fc1bf4d22130f38fbf2e0422e5f581+699)
* `>= 1.54.1.7_git20161108` --with-system-zip (`sbopkg -Bki minizip`)
* `>= 1.55.108_git20180428` -- More cheats stuff ([f2dcb27](https://github.com/snes9xgit/snes9x/tree/f2dcb27)) - w/o cheats.bml: [5b2a754](https://github.com/snes9xgit/snes9x/tree/5b2a754)
* `>= 1.56` -- Gtk+3 default ([default GTK+ version selected by configure is now 3 instead of 2](https://github.com/snes9xgit/snes9x/releases/tag/1.56))
* `>= 1.56_git20181102` -- GTK+: Remove XML config format ([0c3bc1d](https://github.com/snes9xgit/snes9x/tree/0c3bc1d)) - old_config: [6a4af79](https://github.com/snes9xgit/snes9x/tree/6a4af79)
* `>= 1.57_git20181218` -- GTK+: Switch to Meson build system ([913e797](https://github.com/snes9xgit/snes9x/tree/913e797)) - w/o [4aec72e](https://github.com/snes9xgit/snes9x/tree/4aec72e)

### 1.54 (окт 2016)
Спустя несколько лет разработки вышла новая версия этого замечательного эмулятора: **1.54.1**
* Подробности и список внесенных изменений у них на форуме: [Snes9x 1.54](http://www.snes9x.com/phpbb3/viewtopic.php?f=8&t=23752)

Напомню что данный эмулятор есть в большинстве репозиториях дистрибутивов. До недавнего времени так же и snes9x(-gtk) был доступен и на ppa/lp от одного из разработчиков для пользователей ubuntu , по ряду причин репозиторий был удален, но найти альтернативный репозиторий можно:
* [Why was ppa:bearoso/ppa removed from launchpad?](https://github.com/snes9xgit/snes9x/issues/110)


## Скриншоты
Addams Family Values
* [![](https://s20.postimg.cc/b296i7wl5/screen-170918-235801.png)](http://postimg.org/image/b296i7wl5/)
[![](https://s20.postimg.cc/juq55whq1/screen-170917-144938.png)](http://postimg.org/image/juq55whq1/)
[![](https://s20.postimg.cc/e7ts8ff7d/screen-170918-225020.png)](http://postimg.org/image/e7ts8ff7d/)

Bishoujo Senshi Sailor Moon R
* [![](https://s20.postimg.cc/x3dv5rovt/screen-170612-044820.png)](https://postimg.org/image/x3dv5rovt/)
[![](https://s20.postimg.cc/dqmyzhz95/screen-170612-053216.png)](https://postimg.org/image/dqmyzhz95/)
[![](https://s20.postimg.cc/k3249c2bd/screen-170612-054538.png)](https://postimg.org/image/k3249c2bd/)
[![](https://s20.postimg.cc/xip4ysat5/screen-170612-060154.png)](https://postimg.org/image/xip4ysat5/)

Melfand Stories
* [![](https://s20.postimg.cc/i02tfoe2h/screen-170709-055358.png)](https://postimg.org/image/i02tfoe2h/)
[![](https://s20.postimg.cc/d92xxnl89/screen-170709-071817.png)](https://postimg.org/image/d92xxnl89/)
[![](https://s20.postimg.cc/dbmtkhovt/screen-170709-055336.png)](https://postimg.org/image/dbmtkhovt/)

* [![](https://s20.postimg.cc/p20r1vho9/screen-170709-074657.png)](https://postimg.org/image/p20r1vho9/)
[![](https://s20.postimg.cc/k5x4a6hix/screen-170709-214654.png)](https://postimg.org/image/k5x4a6hix/)
[![](https://s20.postimg.cc/vndh1mxix/screen-170709-071715.png)](https://postimg.org/image/vndh1mxix/)

* [![](https://s20.postimg.cc/lsmbvetkp/screen-170709-072824.png)](https://postimg.org/image/lsmbvetkp/)
[![](https://s20.postimg.cc/85bo9ga49/screen-170709-214213.png)](https://postimg.org/image/85bo9ga49/)
