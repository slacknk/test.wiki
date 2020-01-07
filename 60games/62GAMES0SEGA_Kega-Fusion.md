# Sega MD-Genesis/CD/32X/GG/MS: Kega Fusion
**Kega Fusion**, известный так же как просто Fusion, эмулятор консолей Sega таких как
* Mega Drive / Genesis,
* Mega / CD,
* 32X,
* GameGear,
* Master System,
* SG-1000,
* SC-3000

**Лицензия**: К сожалению, эмулятор закрытый и последняя версия выходила в 2009, в deb-пакете заявлена лицензия Freeware (и [Proprietary](https://bugs.launchpad.net/getdeb.net/+bug/537771)), но в то же время эмулятор хороший, и я бы даже сказал один из лучших. В обще, по моему так взгляду с эмуляторами (особенно x86_64) для SEGA-Genesis прям какая-то беда, их реально мало, особенно для Linux, с NES/Dendy гораздо лучше ситуация.

**Ссылки**: [Сайт](http://www.carpeludum.com/kega-fusion/) ([web.archive](https://web.archive.org/web/20161022225937/http://www.carpeludum.com/kega-fusion/))| [FAQ](http://www.carpeludum.com/kegafusionfaq/) | [Форум](http://www.carpeludum.com/forums/forum/eidolons-tavern/) | [Steve Snake](https://twitter.com/RealSteveSnake) (Автор данного эмулятора)

[![](http://www.carpeludum.com/wp-content/uploads/2014/06/Bildschirmfoto-vom-2014-07-04-120744-300x249.png)](http://www.carpeludum.com/kega-fusion/)
[![](https://s20.postimg.cc/ia8rksnuh/screen-170502-223448.png)](https://postimg.cc/image/ia8rksnuh/)
[![](http://storage1.static.itmages.ru/i/16/0621/s_1466488986_8464413_e4bb2ff16d.png)](http://itmages.ru/image/view/4449961/e4bb2ff1)

**Др.сайты**:
* с описанием про данный эмулятор: [SegaRETRO](http://segaretro.org/Kega_Fusion)
* с описанием и про настройку: [FantasyAnime](http://www.fantasyanime.com/emuhelp/emuhelp_kfusion.htm) для Win-версии, но какие-то моменты применимы и здесь

![](http://www.carpeludum.com/wp-content/uploads/2014/06/Fusion.gif)

## Установка
в принципе для установки и запуска пакет необязательно нужен, можно просто прям с сайта загрузить последнюю версию, в то же время там имеется и уже собранный deb-пакет с эмулятором и плагинами. Так же неисключено, что и в вашем репозитории дистрибутива есть билд для сборки или уже готовый пакет.

* **Kega Fusion 3.63x**:
  * Тарболлы с бинарниками эмулятора (Kega Fusion 3.63x Linux) и плагинов (Kega Fusion Plugins Linux) см. [на сайте](http://www.carpeludum.com/kega-fusion/)
  * Debian / Ubuntu - Пакет с плагинами внутри: [kega-fusion_3.63-2_i386.deb](http://www.carpeludum.com/download/kega-fusion_3.63-2_i386.deb)
  * Slackware (пакет с плагинами и Slackbuild): [kega-fusion-3.63x-static-1lc.txz](http://slackware.org.uk/slacky/slackware-13.0/games/kega-fusion/3.63x/)
  * Arch (AUR/PKGBUILD): [PKGBUILD](https://aur.archlinux.org/packages/kega-fusion)

* **x86_64**: Эмулятор в готовом виде собран под 32 только, для запуска на 64 нужна будет поддержка со стороны вашей системы lib32, если что-то не получается посмотрите на сайте [Kega Fusion FAQ](http://www.carpeludum.com/kegafusionfaq/) там более-менее объяснено
  * http://www.carpeludum.com/kega-fusion/
> If you are an Ubuntu Linux user, there is a more convenient way for you to install Kega Fusion. Thanks to sergio-br2 and trya from [Arch Linux AUR](https://aur.archlinux.org/packages/kega-fusion/)! If you’re using a 64-bit version of Ubuntu, remember to install the 32-bit architecture packages before installing the following .deb package first:
> ```
> sudo dpkg --add-architecture i386
> sudo apt-get update
> ```


## Управление
* Если джойстик со стиками и крестовиной, то Fusion видит кнопки вверх-вниз-влево-вправо на стике, а не на крестовине. На некоторых джостиках (н-р: logitech-f710) есть правда кнопка mode, которая переключает выбранные направления со стика на крестовину.

[![](https://s20.postimg.cc/pvax11xh5/screen-150831-152843.jpg)](https://postimg.org/image/pvax11xh5/)
[![](https://s20.postimg.cc/o4whdb5bt/screen-170522-161837.png)](https://postimg.org/image/o4whdb5bt/)
[![](https://s20.postimg.cc/lounzgn95/screen-170522-161843.png)](https://postimg.org/image/lounzgn95/)

* Если данный эмулятор, к сожалению, Gamepad так и не смог увидеть, клавиши клавиатуры прекрасно задаются и уже даже какие-то заранее заданы, но если все таки хочется играть с джостиком, то к примеру вот такая программа:
  * Antimicro или подобная, в помощь (что бы назначить клавиши кнопками на джойстике, вот такой выход из ситуации).

* Клавиши при игре (одни из):
  * Alt+Enter или Esc - сделать во весь экран эмулятор
  * Tab - Reset / Сброс (Power On / Hard Reset)
  * BackSpace - ускорить игровой процесс
  * F5 - сохранить текущее местоположение
  * F8 - загрузить последнее сохранение при F5


## Видео
проблем таких как в Gens/GS не замечено, т.е. такого что бы когда эмулятор делаем "во весь экран (Alt+Enter) включается какой-то свой режим и настройка: меняется разрешение экрана, сбрасываются фильтры" - такого здесь нет и все стандартно и нормально, как в эмуляторах других консолей: nestopia, higan, snes9x.

[![](https://s20.postimg.cc/rpf2y7z5l/screen-170612-065440.png)](https://postimg.cc/image/rpf2y7z5l/)
[![](https://s20.postimg.cc/ra3t57d89/screen-170612-234857.png)](https://postimg.cc/image/ra3t57d89/)
[![](http://storage7.static.itmages.ru/i/16/0619/s_1466338887_9961288_d8c202df05.png)](http://itmages.ru/image/view/4443853/d8c202df)
[![](http://storage8.static.itmages.ru/i/16/0619/s_1466338889_2520614_cf56db0487.png)](http://itmages.ru/image/view/4443854/cf56db04)

* Про VSync знает данный эмулятор: Shift+Enter 
  * или через Меню:Video - галочку на VSync.


## Звук
Звук и его отсутствие, в ~/.Kega Fusion/Fusion.ini попробуйте задать:
* `ALSADeviceName=plughw` -> `ALSADeviceName=default`

[![](https://s20.postimg.cc/vyf2hhjw9/screen_170120_190413.png)](https://postimg.org/image/vyf2hhjw9/)
[![](https://s20.postimg.cc/d7d57bpbt/screen_170120_190434.png)](https://postimg.org/image/d7d57bpbt/)
[![](https://s20.postimg.cc/6i6lrb3zt/screen_170120_190528.png)](https://postimg.org/image/6i6lrb3zt/)

* [Kega Fusion Ubuntu no sound fix](http://digitalstudio7.blogspot.ru/2014/03/kega-fusion-ubuntu-no-sound-fix.html)
* [Kega Fusion - Sound Issues?](http://ubuntuforums.org/showthread.php?t=1329747&p=9945581#post9945581)


### SEGA-CD
Звук в SEGA-CD (ISO+MP3): Прежде чем говорить про звук для этой консоли, упомяну что для нее нужен свой BIOS, который нужно указать, прописать в 
* Меню: Options - Set Config - вкладка Sega CD.

Для воспроизведения же музыки нам понадобится `libmpg123 (libmpg123-0:i386)`, если по каким-то причинам все таки не играет, см. в `/usr/share/kega-fusion/Fusion.ini` и там задан путь:
```
libmpg123path=/usr/lib/i386-linux-gnu/libmpg123.so.0
```
при старте же сделано так что бы Fusion.ini копировался-создавался в вашем домашнем каталоге: 
* `~/.Kega Fusion/Fusion.ini`, 

заходим туда и указываем путь до библиотеки `libmpg123.so.0` в нашей системе, перезапускаем эмулятор - проверяем.
```
$ find / -xdev -name libmpg123*
```

* Информация по сборке в gentoo для поддержки ISO+MP3 - [kega-fusion-3.63-rX.ebuild](http://gpo.zugaina.org/games-emulation/kega-fusion):
```
	if use mp3 ; then
	    elog "For ISO+MP3 support to work, you will"
	    elog "need to set the right libmpg123path"
	    elog "in ~/.Kega Fusion/Fusion.ini."
	    elog ""
	fi
```

## CPU
* **CPU** греется из-за данного эмулятора:
  * если у Вас такое случилось, то спешу сообщить: Вы не один - [Does Kega Fusion cause laptops to overheat?](http://forums.sonicretro.org/index.php?showtopic=19792&st=30)
    * в принципе, в ссылке выше и написано решение, а именно: 
      * Меню:Options -«Sleep While Waiting» ставим галочку
  * еще вот из этой же оперы про 100%cpu, может кому-то пригодится: 
    * [Kega Fusion stuttery audio + poor CPU usage, help!](http://ubuntuforums.org/showthread.php?t=1328557) (ubuntuforums.org, 2009)


## Fusion.ini 
`~/.Kega Fusion/Fusion.ini`; может такое случится, что при переносе конфига из одной учетки в другую перестанет работать сохранение (и может что-то еще), конфиги по умолчанию здесь: `~/.Kega Fusion` - скорей всего это связанно, с тем что в конфиге `~/.Kega Fusion/Fusion.ini` указаны старые пути к каталогу. 
* Открываем `~/.Kega Fusion/Fusion.ini` и изменяем текущие пути `/home/ВашеИМЯ` на `/home/_НОВОЕ_ВашеИМЯ` - "ручками", через sed, через vim, gedit, в общем через что привыкли


## Save State от Gens/GS
как оказалось файлы с расширением `.gs[0-9]` сохраненные при игре на эмуляторе **Gens/GS** прекрасно подходят для Kega Fusion, а вот обратное, уже к сожалению нет. Проверилось на сохранении игры Beyond Oasis и вот отсюда save [Beyond Oasis (rar)](http://shedevr.org.ru/cgi-bin/faqz.cgi?let=B). Так что, одна из возможностей выбрать подходящий для себя эмулятор среди 2-х упомянутых теперь есть в запасе.


## Game Genie
**Game Genie / PAR (Pro Action Replay)**:

* Меню: File - Game Genie / PAR и вводим код и описание к нему, выделяем,выбираем код, нажимаем Ok. Что бы задействовать несколько кодов, зажимаем Ctrl+ЛКМ по конкретным кодам и кликаем Ok.

[![](http://fantasyanime.com/emuhelp/images/kegafusion-gamegenie.png)](http://fantasyanime.com/emuhelp/kegafusion#using-game-genie-and-pro-action-replay)
[![](https://s20.postimg.cc/x663ydagp/screen-170702-162005.png)](https://postimg.org/image/x663ydagp/)

* Помимо Game Genie встречаются и другие коды, как и другого формата для "нечестной игры". Возьмем, н-р, Addams Family, The для SMS на [GameHacking.org](http://gamehacking.org/game/41284), там есть
  * Infinite Energy - Game Genie - Encrypted: `3A7-C1F-2A2` так вот, данный код необходимо вводить во Fusion без "-" , т.е. `3A7C1F2A2`

* Еще пример: [Bram Stoker's Dracula на SMS - Pro Action Replay](http://bsfree.shadowflareindustries.com/index.php?s=12&d=5&g=4871)
  * Infinite Health: `00C5-3E04` - слитно прописываем этот код: `00C53E04` и выделяем его.

Доп.ссылки:
* [Using Game Genie & Pro Action Replay](http://fantasyanime.com/emuhelp/kegafusion#using-game-genie-and-pro-action-replay) by FantasyAnime.com [Kega Fusion Tutorial]
* [Game Genie Codes](https://www.gamefaqs.com/genesis/916377-genesis/faqs/50188) by visitante84 [GameFAQs Genesis (GEN)]


## Скриншоты
[![](https://s20.postimg.cc/9xeaf7p6h/screen-170710-084336.png)](https://postimg.org/image/9xeaf7p6h/)
[![](https://s20.postimg.cc/4p3zomdkp/screen-170928-065331.png)](https://postimg.org/image/4p3zomdkp/)

[![](https://s20.postimg.cc/r168fa0ft/screen-170612-073449.png)](https://postimg.org/image/r168fa0ft/)
[![](https://s20.postimg.cc/w2mv1mb7d/wb1--screen-170627-033257.png)](https://postimg.org/image/w2mv1mb7d/)


Addams Family, The [SMS и GG]:
* SMS: [![](https://s20.postimg.cc/yveiddird/screen-170822-042837.png)](http://postimg.org/image/yveiddird/) GG: [![](https://s20.postimg.cc/9o3md4fnd/screen-170822-050919.png)](http://postimg.org/image/9o3md4fnd/)

Taz-Mania [SMD]:
* [![](https://s20.postimg.cc/rml3h5iux/screen-170617-042550.png)](https://postimg.org/image/rml3h5iux/) [![](https://s20.postimg.cc/5yw56pigp/screen-170617-045220.png)](https://postimg.org/image/5yw56pigp/)


Ys [SMS]:

* [![](https://s20.postimg.cc/4tnr1nlx5/screen-170515-000128.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/jxww2gr7d/screen-170515-191957.png)](https://postimg.org/image/jxww2gr7d/)

* [![](https://i.postimg.cc/67QzT965/screen-170514-233934.png)](https://postimg.org/image/gb43t41x5/)
[![](https://s20.postimg.cc/7hd7c0eyh/screen-170514-234003.png)](https://postimg.org/image/7hd7c0eyh/)


Monster World 1 - Wonder Boy in Monster Land [SMS]:

* [![](https://s20.postimg.cc/nqq8l5sft/screen-170702-165927.png)](https://postimg.org/image/4tnr1nlx5/) 
[![](https://s20.postimg.cc/j9oouzzg9/screen-170701-081054.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/hyq4e0im1/screen-170702-164355.png)](https://postimg.org/image/jxww2gr7d/)

* [![](https://s20.postimg.cc/ege4hmhq1/screen-170702-164542.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/eufgh81tl/screen-170702-164814.png)](https://postimg.org/image/jxww2gr7d/)


Monster World 2 - Wonder Boy III - The Dragon's Trap [SGG]:

* [![](https://s20.postimg.cc/w5z81nl15/screen-170701-075855.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/xoz7kdgzd/screen-170701-080507.png)](https://postimg.org/image/jxww2gr7d/)

* [![](https://s20.postimg.cc/gn1s4jcqh/screen-170701-080629.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/ufg7063i1/screen-170701-080652.png)](https://postimg.org/image/jxww2gr7d/)


Monster World 2 - Wonder Boy III - The Dragon's Trap [SMS]:

* [![](https://s20.postimg.cc/6rqxgrcxl/screen-170702-213118.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s11.postimg.cc/ccy35orjz/screen-170705-060758.png)](https://postimg.org/image/jxww2gr7d/)
[![](https://s11.postimg.cc/kh67afdz3/screen-170705-060746.png)](https://postimg.org/image/jxww2gr7d/)

* [![](https://s20.postimg.cc/uhhqrkq49/screen-170706-020422.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/d958mixx5/screen-170705-061133.png)](https://postimg.org/image/jxww2gr7d/)
[![](https://s20.postimg.cc/9odyh1ird/screen-170702-212543.png)](https://postimg.org/image/jxww2gr7d/)

* [![](https://i.postimg.cc/p9TdsBQy/screen-170703-001935.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/4lwmm99h5/screen-170703-013215.png)](https://postimg.org/image/jxww2gr7d/)


Monster World 3 - Wonder Boy V [SMD]:

* [![](https://s20.postimg.cc/c3brdsqpl/screen-170701-042856.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/xvprpxwe1/screen-170628-012118.png)](https://postimg.org/image/jxww2gr7d/)

* [![](https://s20.postimg.cc/h5ee0lxyx/screen-170627-142127.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/z6xiyerzt/screen-170628-001115.png)](https://postimg.org/image/jxww2gr7d/)


Monster World 3 - Wonder Boy V [SMS]:

* [![](https://s20.postimg.cc/at4anw189/screen-170630-145709.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/4gp5e1y61/screen-170630-043839.png)](https://postimg.org/image/jxww2gr7d/)

* [![](https://s20.postimg.cc/5k99q0it5/screen-170630-145448.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/wolxryiwp/screen-170701-013045.png)](https://postimg.org/image/jxww2gr7d/)


Monster World 4 [SMD]:

* [![](https://s20.postimg.cc/s3flc3mex/screen-170701-192009.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/3y27pyxx5/screen-170706-044751.png)](https://postimg.org/image/jxww2gr7d/)
[![](https://s20.postimg.cc/4kwj1r5fd/screen-171002-060834.png)](https://postimg.org/image/jxww2gr7d/)

* [![](https://s20.postimg.cc/pvyojrcxl/screen-171002-060852.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/t38itchtl/screen-171004-044238.png)](https://postimg.org/image/jxww2gr7d/)
[![](https://i.postimg.cc/PLNt1NtL/screen-171004-061000.png)](https://postimg.org/image/jxww2gr7d/)

* [![](https://s20.postimg.cc/lpt4udxrt/screen-171007-081439.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/8kdmoa3w9/screen-171007-082038.png)](https://postimg.org/image/jxww2gr7d/)
[![](https://s20.postimg.cc/vvx4zmss9/screen-171007-082556.png)](https://postimg.org/image/jxww2gr7d/)


Mônica [B] (Wonder Boy) [SMS]:

* [![](https://s20.postimg.cc/9s93vvqk9/Wonder_Boy_in_Monster_Land_screen-170701-031617.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/n6m6rwx89/Wonder_Boy_in_Monster_Land_screen-170701-030127.png)](https://postimg.org/image/jxww2gr7d/)

* [![](https://s20.postimg.cc/khmso52d5/Wonder_Boy_III_-_The_Dragon_s_Trap_screen-170701.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/7juxejjg9/Wonder_Boy_III_-_The_Dragon_s_Trap_screen-170701.png)](https://postimg.org/image/jxww2gr7d/)


Mônica [B] (Wonder Boy) [SMD]:

* [![](https://s20.postimg.cc/lvefjg1mh/Wonder_Boy_In_Monster_World_screen-170701-031701.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://i.postimg.cc/Y40tQ7DK/Wonder-Boy-In-Monster-World-screen-170701-030259.png)](https://postimg.org/image/jxww2gr7d/)


Wonder Boy III - Monster Lair [SMD]:
* [![](https://s20.postimg.cc/ycl36lws9/wb3-mlair_--_screen-170701-041459.png)](https://postimg.org/image/4tnr1nlx5/)
[![](https://s20.postimg.cc/qy0crz0ah/wb3-mlair_--_screen-170701-040841.png)](https://postimg.org/image/jxww2gr7d/)
[![](https://s20.postimg.cc/i5je4af5l/screen-170701-050139.png)](https://postimg.org/image/jxww2gr7d/)
