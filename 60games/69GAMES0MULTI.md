# Multi-System Emulator and Front-End
Список мультиплатформенных эмулятор (и дистрибутивов для игр):
* [Libretro](https://docs.libretro.com/) / libretro "cores"
* [Mednafen](https://mednafen.github.io/)
* [higan (bsnes)](https://byuu.org/emulation/higan/)

### Alternative Frontends
* [EmulationStation](https://emulationstation.org/)
* [RetroArch](https://www.retroarch.com/)
* [Kodi-Game](https://kodi.wiki/view/Compiling_Kodi-Game)
* [Attract-Mode](http://attractmode.org/)
* [mehstation](https://remy.io/mehstation)
* [Pegasus](https://pegasus-frontend.org/)

### Дистрибутивы
* [Lakka](http://www.lakka.tv/)
* [RetroPie](https://retropie.org.uk/)
* [Recalbox](https://www.recalbox.com/) | [batocera.linux](https://batocera-linux.xorhub.com/)

> [![](https://emulationstation.org/assets/featurettes/theming_list.jpg)](https://emulationstation.org/)



## Эмуляторы ретро-консолей
Итак, все сразу и по порядку потому что на фоне всех RA и ES редакций уже запутаться можно. По порядку:

0. есть [Mednafen](https://mednafen.github.io/) и [libRETRO](https://www.libretro.com/) - они за счет подключаемых модулей/библиотек могут сЪэмулировать консоль для запуска рома или образа для нее

1. есть оболочки [EmulationStation](https://emulationstation.org/) и [RetroArch](http://www.libretro.com/index.php/retroarch-2/) (и многие другие, тот же GnomeGames и Kodi или вот ссылка: [Powered by Libretro](https://www.libretro.com/index.php/powered-by-libretro/)) - по сути это frontend / graphical front-end для взаимодействия с "консольными эмуляторами"

2. а еще есть дистрибутивы, которые только и несут с собой эти консольные эмуляторы и оболочки: [Lakka](http://www.lakka.tv/), [Recalbox](https://4pda.ru/pages/go/?u=https%3A%2F%2Fwww.recalbox.com%2F&e=58189060), [Recalbox-batocera](https://batocera-linux.xorhub.com/), [RetroPie](https://retropie.org.uk/download/). И на этом тоже не все...
* Все описанные выше дистрибутивы еще, за исключением разве что тех которые _Libretro-powered distributions_ предлагают свою редакцию [EmulationStation](https://github.com/Aloshi/EmulationStation)(!)forked from Aloshi/EmulationStation, вам только выбрать, но вот настраивать ее придется в любом случае
  * [batocera-linux/batocera-emulationstation](https://github.com/batocera-linux/batocera-emulationstation)
  * [recalbox/recalbox-emulationstation](https://github.com/recalbox/recalbox-emulationstation)
  * [RetroPie/EmulationStation](https://github.com/RetroPie/EmulationStation)


### EmulationStation
ES может привлечь разными симпатичными темами, н-р:
* [Snes Mini EmulationStation theme for Retropie](https://retropie.org.uk/forum/topic/12583/snes-mini-theme)

но учитывайте что надо все настраивать и разбираться. Про настраивать тут это неспроста сказано, попробуйте у себя (собрать,) поставить и запустить - ES, сразу все поймете, про что речь:
* [Configuring EmulationStation](https://emulationstation.org/gettingstarted.html#config)
* [When first run, an example systems configuration file will be created at ~/.emulationstation/es_systems.cfg](https://github.com/RetroPie/EmulationStation#configuring)

**Подсказка**: в только что созданном `~/.emulationstation/es_systems.cfg` после первого запуска ES - первым делом надо подкорректировать путь до ROM'ов: `<path>~/roms/~</path>`. А дальше уже все от Вас зависит, но настраивать mednafen и libretro придется, и прописывать в конфиге как запускать данные ROM'ы.


**Видео**бзоры _Recalbox_:
* [РЕТРО-КОНСОЛЬ на Raspberry Pi3](https://www.youtube.com/watch?v=qqwkHHkgSCc) - ЭЧ2D #66 (RECALBOX)
* [Антикризисный РЕТРОкомбаин RECALBOX](https://www.youtube.com/watch?v=Otoviv-Qid0) 💥ЭЧ2D #87💥
