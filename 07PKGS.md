# Пакеты
> А есть ли в Slackware менеджер пакетов?

Да. Не слишком навороченный, но со своими функциями вполне справляется. Можно самому все компилить и ставить, либо если находите пакеты, которые люди выкладывают, то обычно они делятся способом, как все ставить, пример KDE от alien'а: [ktown](http://alien.slackbook.org/ktown/14.1/latest/) там в README описано, как все ставить по порядку и что удалять и даже затронут способ как самому скомпилить и поставить, но для начала про основные инстурменты...


#### pkgtools

Основным пакетным менеджером Slackware является **pkgtools**.

Установить новые пакеты, удалить, просмотреть список установленных, а также провести базовую настройку системы (мышь, сеть, временная зона и т.д.) можно с помощью утилиты pkgtool. Не хуже с этими процедурами справляются и отдельные утилиты - installpkg, removepkg или upgradepkg.

Так, например, для того, чтобы обновить glibc можно сделать (предварительно прочитав UPGRADE.TXT):

    root@linux# upgradepkg /root/slackware*/a/glibc-solibs-*.t?z

А для обновления всей системы с установкой новых пакетов:

    root@linux# upgradepkg --install-new /root/slackware*/*/*.t?z

правда при этом поставятся все пакеты нового дистрибутива.


#### slackpkg / slackpkg+

На носителе/репозитории поставляется в каталоге /ap фронтенд для pkgtools - [slackpkg](http://www.slackpkg.org). К slackpkg есть плагин поддержки _нескольких_ репозиториев [slackpkg+](http://slakfinder.org/slackpkg+.html).

* [Introducing slackpkg+, an extension to slackpkg for 3rd party repositories](http://alien.slackbook.org/blog/introducing-slackpkg-an-extension-to-slackpkg-for-3rd-party-repositories/)



#### Существуют и другие менеджеры пакетов для Slackware:

* [spkg](http://spkg.megous.com/) - "The Unofficial Slackware Linux Package Manager", тоже довольно неплохой менеджер пакетов и который может быть необходим, если вы предпочтете gslapt/slapt-get от Salix, там именно через него выполняются некоторые операции, если не во всех версиях этого дистрибутива, то по крайне мере в 14.1 точно.

* Также весь функционал slackpkg предоставляет фронтенд к целому ряду популярных пакетных менеджеров под названием [smartpm](http://labix.org/smart). 

* Дополнительно можно установить фронтенды с поддержкой '''зависимостей''' пакетов [swaret](http://swaret.sourceforge.net/) и [slapt-get](http://software.jaos.org). У slapt-get есть возможность указания приоритета для каждого репозитория:  "[default < official < preferred < custom](http://forum.salixos.org/viewtopic.php?f=23&t=15#p159)".

* Для pkgtools также существовал графический интерфейс на Qt - [SlackIns](http://slackins.sourceforge.net), а для slapt-get - [gslapt](http://software.jaos.org/).


#### Поддержка multilib в slackware64
* [Добавление мультибиблиотечности в Slackware x86_64](http://docs.slackware.com/ru:slackware:multilib)


***


## Где найти готовые пакеты?

* В первую очередь это /packages на [slackware.com](http://www.slackware.com/packages/) . Здесь в принципе все пакеты, которые вошли в релиз или входят в current.

* Репозитории [AlienBOB](http://www.slackware.com/~alien/):
 * [Alien's Slackware packages](http://taper.alienbase.nl/mirrors/people/alien/sbrepos/) - репозиторий в который время от времени Alien собирает и закидывает пакеты;
 * [Alien's 'ktown' repository](http://taper.alienbase.nl/mirrors/alien-kde/) - его репозиторий для KDE. Через этот репозиторий Вы сможете обновить Ваше KDE. Как обновлять в нем же для вашей ветки дистрибутива читайте README там все пошагово описано, н-р, последняя сборка для current: [README](http://taper.alienbase.nl/mirrors/alien-kde/current/latest/README) (и даже рассказано, если захотите пересобрать KDE сами на своей машине). Репозиторий применим для релиза (т.е. н-р: 14.1) и -current.

* [MATE SlackBuilds](http://mateslackbuilds.github.io/) (MSB) - там же адрес на репозиторий пакетов MATE (форка GNOME2). Как устанавливать читаем [MSB_SLACKPKG+](http://slackware.org.uk/msb/MSB_SLACKPKG+), в принципе установка ничем не отличается от той как если бы Вы ставили, обычные пакеты или к примеру пакеты из KTown, но если затруднения делайте, как они советуют.

* [Salix](http://download.salixos.org/) или одно из их зеркал [Repository_mirrors](http://docs.salixos.org/wiki/Repository_mirrors). Т.к. дистрибутив берет основную пакетную базу у slackware, далее они уже сами собирают отдельные пакеты и закидывают в свой реп, то почему бы не воспользоваться. Только тут стоит понимать различия, вот, н-р, срез репозитория от slackware: [download.salixos.org/x86_64/slackware-14.1](http://download.salixos.org/x86_64/slackware-14.1/) , конечно возможно что-то там пересобрали они, но в основном пакетная база слаки, а вот собранное ими [download.salixos.org/x86_64/14.1](http://download.salixos.org/x86_64/14.1/).

* [Slackel](http://www.slackel.gr/repo/) репозиторий дистрибутива который базируется на -current и salix, но встречаются пакеты, которых нет в этих 2 репозиториях, н-р: [Tor Browser для Slackware](http://zenway.ru/page/slackware-torbrowser).

* [SlackE17 - e17 packages for Slackware](http://slacke17.sourceforge.net/) - пакеты для установки e17 в Вашей Slackware.

* [SlaXBMC](http://slaxbmc.blogspot.ru/) - проект хоть и предоставляет свою версию дистрибутива, но в тоже время и собранные пакеты xbmc доступны и совместимы со slackware

* [Wine Is Not an Emulator (WINE) - пакеты](http://sourceforge.net/projects/wine/files/Slackware%20Packages/) для Slackware 

Далее, на http://linuxpackages.net и http://slacky.eu . Для поиска пакетов можно воспользоваться сайтом [slakfinder.org](http://slakfinder.org/). Оба репозитория можно подключить к slapt-get и swaret, для этого читайте faq на соответствующих сайтах

Еще есть http://darkstar.ist.utl.pt/slackware/addon , на котором собрано довольно много из выше перечисленных бинарных пакетов и скриптов SlackBuild (имеются также альтернативные сборки Gnome).

Кроме того можно брать пакеты из Zenwalk и, вероятно, Vector Linux (новые пакеты сжимаются lzma и имеют расширение .tlz. Установка .tlz пакетов требует наличие Slackware версии старше 12.2. Slackware 13.0 использует второе поколение lzma - xz , пакеты для 13-й версии имеют расширение .txz)



## GNOME?
Несмотря на то, что Патрик начиная с версии 10.2 удалил Gnome из дистрибутива, на данный момент существуют сторонние сборки гнома для Slackware:
* [Dropline](http://www.droplinegnome.org) - Следует помнить что Dropline дополнительно устанавливает в систему PAM и заменяет некоторые системные пакеты из категорий l/, x/ и xap/.
* Экстремалы могут воспользоваться системой сборки [Garnome](http://www.gnome.org/projects/garnome/)

#### MATE
* MSB (MATE SlackBuilds) - пакеты и SlackBuild'ы для MATE;
* [Salix Mate](http://www.salixos.org/screenshots.html) - версия Salix с MATE, для установки на систему без данного DE можно воспользоваться их нем же репозиторием, установив пакеты из salix-репозитория;
* [MATE installation](http://wiki.mate-desktop.org/download#slackware) - документация и информация по репозиториям и установке MATE в Slackware и Salix на Mate Desktop Environment wiki.

#### Cinnamon
* [CSB](https://github.com/willysr/csb) - Cinnamon SlackBuilds от willysr

#### GNOME3
* [GFS Project](https://github.com/slackport/gfs/) - GNOME from Scratch / GNOME for Slackware


## KDE3?

#### Trinity
* [tde-slackbuilds](https://github.com/Thorn-Inurcide/tde-slackbuilds) - SlackBuilds for the Trinity Desktop Enviornment
* [TDE/Trinity & KDE3 for Slackware / сборка от русских физиков](http://www.slackware.ru/forum/viewtopic.php?f=8&t=1918)
  * [KDE-3.5.10 for Slackware-13.37 x32/x64 / TDE Trinity KDE3](http://www.slackware.ru/forum/viewtopic.php?f=19&t=1972)


## Срез репозитория
Если есть необходимость локально у себя держать реп, то для получения его у себя на машине можно воспользоваться rsync. О том как зеркалить написано здесь [Mirroring Guidelines](http://mirrors.slackware.com/guidelines/).

Да, и если только осваиваетесь и у Вас затруднения какие ключи для рсинк прописывать - не ленитесь, смотрите на самом сайте дистрибутива/проекта/зеркала, чаще всего про это рассказано. Вот, н-р, у Salix: [How to create a public Salix mirror](http://docs.salixos.org/wiki/How_to_create_a_public_Salix_mirror)

* Зеркала: [slackware.org.uk](http://slackware.org.uk/) , [mirror.yandex.ru](http://mirror.yandex.ru/slackware/) и т.д.
