# debmirror
> Debian partial mirror script, with package pool support

**debmirror** - консольная утилитла для создания создания локального репозитория, позволяет создать локальный репозиторий deb-пакетов и "отзеркалировать" уже имеющейся в сети deb-репозиторий к себе на компьютер. В свою очередь это по сути сценарий с поддержкой ftp, http, hftp, rsync и хранилищ пакетов для создания (частичного) зеркала Debian.

> debmirror (1:2.27): Debian partial mirror script, with ftp and package pool support
> 
> This program downloads and maintains a partial local Debian mirror. It can mirror any combination of architectures, distributions and sections. Files are transferred by ftp, http, hftp or rsync, and package pools are fully supported. It also does locking and updates trace files.


[![](https://screenshots.debian.net/thumbnail-with-version//debmirror/1:2.27)](https://packages.debian.org/ru/sid/debmirror)

**Установка**
* в репозиториях deb-подобных дистрибутивов данное ПО имеется
```
# apt-get install debmirror
```

**Ссылки** на доп.информацию:
* [debmirror](https://packages.debian.org/ru/sid/debmirror) информация об пакете на packages.debian.org
* [man debmirror](http://manpages.ylsoftware.com/ru/debmirror.1.html) на русском
* [Создание зеркала репозитория через Debmirror](https://wiki.ubuntu.com/RussianDocumentation/Debmirror) - Ubuntu Wiki
* [Создание локального репозитория c помощью утилиты debmirror](https://wiki.debian.org/ru/CreateLocalRepo#C_.2BBD8EPgQ8BD4ESQRMBE4_.2BBEMEQgQ4BDsEOARCBEs_debmirror) - Debian Wiki





[![](http://smplayer.sourceforge.net/images/carousel/mainwindow2.jpg) ![](http://smplayer.sourceforge.net/images/carousel/smplayer_skin_modern3.jpg)](http://smplayer.sourceforge.net/)

SMPlayer - свободный медиаплеер, поддерживающий большинство форматов видео и аудио. По сути этот плеер предоставляет графический интерфейс (GUI) для [MPlayer](http://www.mplayerhq.hu/design7/info.html), но в последних версиях так же появилась возможность воспроизведения и через [MPV](https://mpv.io/). К еще одним возможностям добавилось воспроизведение видео из ресурса YouTube, поиск и загрузка субтитров, плюс генератор миниатюр, аудио и видео фильтры, и многое другое. Лицензия: GNU GPL v2

![](https://app.assembla.com/spaces/smplayer/subversion/source/blob/smplayer/trunk/icons/smplayer_icon64.png?rev=HEAD) Ссылки: [Homepage](http://smplayer.sourceforge.net/) | [Bug-трекер](https://sourceforge.net/p/smplayer/bugs/) | [Репозиторий исходного кода](https://www.assembla.com/code/smplayer/subversion/nodes)


## Установка
Разные дистрибутивы и ОС: http://smplayer.sourceforge.net/downloads

### Ubuntu -12.04 -14.04 / Mint -16 -17

В репозиториях данного дистрибутива собранный пакет имеется
```
$ sudo apt install smplayer smplayer-themes smplayer-skins
```

...или от самого разработчика, но свежая версия:
```
$ sudo add-apt-repository ppa:rvm/smplayer 
$ sudo apt-get update 
$ sudo apt-get install smplayer smplayer-themes smplayer-skins
```

### Slackware -14.1 -14.2 _SBo
```
# sbopkg -Bki "smplayer"
```


## Настройка

### Хранитель экрана
Что бы хранитель экрана не запускаелся при запущенным SMPlayer и при play:
* в данном плеере данное удалось реализовать и то только с определенным ПО, 

что здесь я имеется в виду: во всех случаях SMplayer запущен и
- в плеере ничего не запущенно, в плеере запущен видео-файл, но он на паузе -- хранитель экрана срабатывает
- в плеере играет какой-то файл и при этом -- хранитель экрана НЕ срабатывает, не гаснет наш экран, до тех пор пока, скажем, фильм не закончится

Решения:

1. Через **mpv** сделать вывод: в настройках smplayer указываем `/usr/bin/mpv`.

2. Использовать какой-то специальный хранитель/менеджер-питания, который задуманное умеет, так вот, как было замечено 
* при **xfce4-power-manager** (1.4.4) данное для "play-режима" не прокатывает - хранитель все равно запускается,
*  в то время как при **mate-power-manager** (1.14.0 и 1.18.0) все в порядке.

3. Вывод через **mplayer-2**. В LinuxMint-17, там если ставишь smplayer, то ставится mplayer-2, так что тоже в какой-то степени решение - использовать mplayer-2 скажем.
