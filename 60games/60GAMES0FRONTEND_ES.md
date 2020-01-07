# EmulationStation (a graphical front-end for emulators)
> Remember, you need to configure ES to use your emulators!

![](https://emulationstation.org/assets/featurettes/theming_system.jpg)

**EmulationStation** - графическая оболочка _для запуска_ различных ROM'ов и эмуляторов для них. Данную облочку, а точнее ее форк - пропатченную версию под конкретный проект можно найти у [Recalbox](https://www.recalbox.com/), [batocera.linux](https://batocera-linux.xorhub.com/), [RetroPie](https://retropie.org.uk/).

* [Recalbox](https://gitlab.com/recalbox/recalbox) - [Emulationstation recalbox](https://gitlab.com/recalbox/recalbox-emulationstation) flavor | [batocera.linux-emulationstation](https://github.com/batocera-linux/batocera-emulationstation)
* [RetroPie/EmulationStation](https://github.com/RetroPie/EmulationStation) - A Fork of Emulation Station for RetroPie ([Supported Systems](https://github.com/retropie/retropie-setup/wiki/Supported-Systems))


ES-ссылки: [Сайт](https://emulationstation.org/) | [Configuring EmulationStation](https://emulationstation.org/gettingstarted.html#config) (All Platforms) | [Исходный код](https://github.com/Aloshi/EmulationStation) (GitHub)

Про fork'и здесь неспроста упомянута, как можно заметить они развиваются и у них есть поддержка большего количества кнопок на gamepad'е, профикшены scrapper'ы для загрузки обложек и наверно еще из плюсов, тот же RetroPie может еще сделать что бы в gamelist - [играло видео](https://retropie.org.uk/forum/topic/8019/oldroom-theme-w-i-p-new-1-9-beta-media-packs), так же у проекта RetroPie имеется много различных тем для ES: [Emulationstation Themes](https://github.com/retropie/retropie-setup/wiki/themes)

![](https://emulationstation.org/assets/featurettes/old/scraper.png)

## Запуск
![](https://retropie.org.uk/wp-content/uploads/2017/03/ES-150x105.png)
![](https://retropie.org.uk/wp-content/uploads/2016/08/retropie-2016-150x84.png)

После установки, если запустите EmulationStation скорей всего ругнется на отсутствие настроек или их несостыковку, переходите в каталог `~/.emulationstation` и откройте в редакторе файл: `es_systems.cfg`. Для первого знакомства редактирование строчки с полным путем до nes-ромов должно хватить (`<path>`).
* F4 - Выход из ES / Закрыть окно


## Сборка: EmulationStation
Собрать самостоятельно бинарник EmulationStation и запустить его (`./emulstation`) особого труда не составит:
* `cmake . && make` ([Building](https://github.com/Aloshi/EmulationStation#building))

не забудьте только дефолтную тему поставить (simple):
* [Installing Themes](https://emulationstation.org/gettingstarted.html)
* [Check out the "official" themes for some more examples!](https://aloshi.com/emulationstation#themes)

файлы темы как правило кладутся в
* `/etc/emulationstation/themes/` и `~/.emulationstation/themes/Название_ТЕМы`


## Сборка: EmulationStation-RetroPie_2.7.1
![](https://raw.githubusercontent.com/RetroPie/RetroPie-Docs/master/images/logo.png) Сборку RetroPie/EmulationStation можно подглядеть в [Arch/AUR](https://aur.archlinux.org/packages/?K=emulationstation), за что им спасибо, аналогичный способ работает и для [v2.7.1](https://github.com/RetroPie/EmulationStation/releases)
```
$ git clone https://github.com/RetroPie/EmulationStation /tmp/es-retropie
$ cd  /tmp/es-retropie

$ rm -rf external/pugixml
$ git clone https://github.com/zeux/pugixml.git external/pugixml

$ cmake .
$ make

$ mv -v emulationstation emulationstation-retropie
$ ./emulationstation-retropie
```
в системе хоть и может быть установленно pugixml-1.8.1, да и у Arch в репозиториях данный пакет тоже имеется, но именно с таким способом (проверенно) - все собралось и запустилось.


## Scraper
Так называется утилитла, которая даст нам возможность взаимодействия с удаленной базой по играм для прописывания в `gamelist.xml` описания (англ.яз), загрузки картинок для предпросмотра игры в виде коробки, скриншота, лого и даже (в RetroPie) видео.

![](https://emulationstation.org/assets/featurettes/theming_list.jpg)

Сам EmulationStation несет в себе scraper (Main Menu - Scraper), но как-то иначе взаимодействует с базой, EmulationStation-RetroPie и RecalBox-Batocera аналогично, так или иначе у каждого свои плюсы, как и минусы. Важным здесь является, то что если вы хотите, что бы было видео вам необходима тема, которая поддерживает `<video>` и EmulationStation-RetroPie, потому что именно в нем данная возможность с видео есть, если же просто описания хотите: EmulationStation предоставляет это. Основная информация про Scraper ES-RP [здесь](https://github.com/RetroPie/RetroPie-setup/wiki/scraper).

Есть еще самостоятельные scraper-проекты и XML Generator'ы для ES-RP (учтите только, что в ссылках скорей win-soft и в WINE есть информация что запускаем, за исключение *sselph's scraper*, который консольно можно запустить в Lin):
* Steven Selph's Scraper: [sselph's scraper](https://github.com/sselph/scraper)
* Gamelist XML Generator: [Gengal](https://retropie.org.uk/forum/topic/9486/gengal-gamelist-xml-generator) + [Видео_How-To](https://www.youtube.com/watch?v=OTA2eNV_AIU)
* Universal-Rom-Tools: [Universal XML Scraper](https://retropie.org.uk/forum/topic/5291/soft-universal-xml-scraper-v2-easy-scrape-with-high-quality-picture) ([GitHub](https://github.com/Universal-Rom-Tools/Universal-XML-Scraper)) + [Видео_How-To](https://www.youtube.com/watch?v=RGY6HQxXSME)
* Gamelist XML Creator - Windows-based xml maker: [ES_XML_Maker](https://retropie.org.uk/forum/topic/4471/updated-gamelist-xml-creator)
* GameList Editor: [GameList_Editor](https://forum.recalbox.com/topic/9265/soft-gamelist-editor) ([GitHub](https://github.com/NeeeeB/GameList_Editor))
* recalbox-os: [Scrapers](https://github.com/recalbox/recalbox-os/wiki/Scrapers-%28EN%29)


### Scraper.Video
Но вернемся к видео... [Video Support](https://github.com/RetroPie/RetroPie-setup/wiki/themes#theme-gallery)

Если не выкачивать самому ручками видео, то наверняка должны быть уже готовые video-паки и как таковые по каким-то системам нашлись:
* [Oldroom theme W.I.P. new 1.9 Beta + media packs](https://retropie.org.uk/forum/topic/8019/oldroom-theme-w-i-p-new-1-9-beta-media-packs) (в описании ссылка на [media packs](https://mega.nz/#F!ZsdFSLRY!DtcDq3iLLacYUe--Gb3M1g))
* [How To Add Video Previews RetroPie 4.2 Or higher](https://www.youtube.com/watch?v=AqIu1whpw_M) (в описании [Torrent Link](https://mega.nz/#!UwFQ0YDB!7vEzMiGjEX2z9cTjZRlex_9-0o9_o44isgYEeVx0Qkk))

Если же самому, то приступим. Нам понадобится **Steven Selph's Scraper**: *[sselph's scraper](https://github.com/sselph/scraper)*, а дальше, если видео так и не появилось, благо в репозитории одной из тем, может попасться не раз готовая команду, которая намекнет, что вы просто не указали в рамках этой тулзы откуда брать видео: ё-console_src=ss`. Действия такие:
1. Переходите в каталог с РОМ'ами
1. Запускайте scraper с определенными ключами, н-р таким:
```
$ scraper -download_videos=true -video_dir=media -video_path=./media -console_src=ss
```
* и получаете свой `gamelist.xml`, который подкидываете ES

Video View: [![](https://i.imgur.com/9hqpKPz.png)](https://github.com/anthonycaccese/es-theme-crt)

Строчки с примерами из этой темы: [[Theme] Art Book](https://retropie.org.uk/forum/topic/11728/theme-art-book) на [GitHub](https://github.com/anthonycaccese/es-theme-art-book#scraping) могут помочь.


#### Scraper.Video.es-theme-art-book#console:
```
## Scraping 
using selph's scraper: https://github.com/sselph/scraper

### Arcade
- Run the following commands in an arcade system's folder (i.e. /roms/mame-libretro, /roms/fba): 
- First Scrape Flyers (from theGamesDB): /opt/retropie/supplementary/scraper/scraper -mame=true -mame_src=gdb,adb,ss -mame_img=fly,b,t,s -max_height=540 -max_width=394 -image_dir=media -image_path=media
- Then if you want Videos and Marquees (from ScreenScraper) run this: /opt/retropie/supplementary/scraper/scraper -mame=true -mame_src=ss,gdb,adb -download_videos=true -download_marquees=true -image_dir=media -image_path=media -video_dir=media -video_path=media -marquee_dir=media -marquee_path=media

### Console

- Run this command in a system's folder (i.e. /roms/nes): /opt/retropie/supplementary/scraper/scraper -console_src=ss -max_height=540 -max_width=505 -download_videos=true -download_marquees=true -image_dir=media -image_path=media -video_dir=media -video_path=media -marquee_dir=media -marquee_path=media -use_nointro_name=false 
- Other Notes: 
- If you only want images (no video/marquee) then you can modfiy the command to this: /opt/retropie/supplementary/scraper/scraper -console_src=ss -max_height=540 -max_width=505 image_dir=media -image_path=media -use_nointro_name=false 
- If you want higher quality art, add -img_format=png to the end of the command (that will download pngs instead of jpgs but will also result in larger filesizes - which may add lag if you are on a pi0)

### Game & Watch

- Run this command in the /roms/gameandwatch folder: /opt/retropie/supplementary/scraper/scraper -console_src=ss -console_img=clabel,b,s -img_format=png -max_height=540 -max_width=505 -image_dir=media -image_path=media
```

* Маленькое замечание здесь, как видно из листинга выше задается размер картинки и прочее: `image.png` и `marquee.png`, и это не спроста, потому что для большинства тем не факт что подойдет по размерам то изображение, которое подходит для данной, учитывайте это.


## Custom ES-system
Create a custom ES system able to launch games:

[![](https://retropie.org.uk/forum/assets/uploads/files/1496824658384-captura-de-tela-de-2017-06-07-04-47-44-resized.png)](https://retropie.org.uk/forum/topic/10849/create-a-custom-es-system-able-to-launch-games-for-many-systems)

* [Custom collections](https://github.com/RetroPie/RetroPie-Setup/wiki/EmulationStation#custom-collections) (Since ES version 2.6.0 you can create a custom list of games)
* [Create a custom ES system able to launch games for many systems](https://retropie.org.uk/forum/topic/10849/create-a-custom-es-system-able-to-launch-games-for-many-systems)
  * [add-game-to-custom-system.sh](https://retropie.org.uk/forum/topic/10849/create-a-custom-es-system-able-to-launch-games-for-many-systems/73)
  * [ES Custom SVG Logo pack](https://retropie.org.uk/forum/topic/3226/es-custom-svg-logo-pack-includes-specific-mame-logos)


## Gamepad
Controller Configuration (Gamepad), Джойстик-геймпад, а точнее его кнопки, которые предлагает ES забиндить, по сути представляют собой S|NES-контроллер, в ES-RP еще добавились стики и триггеры. Но тут странность все это мы понажимаем и по сути это все для перемещения по меню надо, тут уже информация для размышления, что в RetroPie возможно так и прописывается дефолтное управление для разных эмуляторов.

![](https://emulationstation.org/assets/featurettes/controller_config.png)
[![](https://raw.githubusercontent.com/recalbox/recalbox-os/master/wiki/images/snes-controller.jpg)](https://github.com/recalbox/recalbox-os/wiki/Manual-%28EN%29)

У ES-RetroPie, как уже было отмечено, немного другая конфигурация, но похожая:
* [Controller Configuration](https://github.com/RetroPie/RetroPie-Setup/wiki/Controller-Configuration)
* [Keyboard Controllers](https://github.com/RetroPie/RetroPie-Setup/wiki/Keyboard-Controllers)
* [RetroPad](https://github.com/RetroPie/RetroPie-Setup/wiki/RetroArch-Configuration) (RetroArch Configuration)


## Run DOS games in RetroPie
* [Gaming on the Raspberry Pi](http://dosonthepi.blogspot.ru/2015/01/run-dos-games-in-retropie_15.html)
* [dosbox_libretro](https://github.com/HerbFargus/Portable-Game-Station/wiki/PC)
