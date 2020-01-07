# Skippy-XD (a full-screen task-switcher for X11)
skippy-xd - полноэкранный task-менеджер для переключения окон в X'ах

[![](https://media-cdn.ubuntu-de.org/wiki/thumbnails/7/7c/7cbb7554580baf9e6b3e662bd9c5ca68138bfb00i350x.png)](https://wiki.ubuntuusers.de/Skippy-XD/)

Под fullscreen-task-менеджером понимается переключение окон, которое можно встретить при горячих углах в DE: GNOME3, KDE>=4/KWin, Compiz и даже MacOS. Данная программа является форком [Skippy](http://freecode.com/projects/skippy) последний релиз которой был 2004 - v0.5.0 и выполняет аналогичные функции. Skippy-xd работает как в WM, так и в простых DE, но учтите, что для активных-горячих углов при наведении мышью может понадобиться дополнительная программа, если в DE нет такой возможности, из доп.программ для упомянутого дела например такая как [brightside](https://packages.debian.org/unstable/gnome/brightside). И еще раз, данная программа же просто выступает в роли переключения задач при запущенном X-сервере, для ее запуска достаточно ввести команду 
```
$ skippy-xd
```

* Лицензия: [GNU GPL v2](https://github.com/richardgv/skippy-xd/blob/master/COPYING)
* Ссылки: [Сайт](https://code.google.com/archive/p/skippy-xd/) | [GitHub](https://github.com/richardgv/skippy-xd) | [PPA (daily)](https://launchpad.net/~landronimirc/+archive/ubuntu/skippy-xd-daily)
* Доп.ссылки:
  * Demo-video: [Skippy-XD on XFCE](https://www.youtube.com/watch?v=gVRPCd7OS38)
  * [ubuntu-wiki](https://wiki.ubuntu.com/Skippy)
  * [Skippy-xd - режим экспо в lxde](http://help.ubuntu.ru/wiki/skippy-xd_-_%D1%80%D0%B5%D0%B6%D0%B8%D0%BC_%D1%8D%D0%BA%D1%81%D0%BF%D0%BE_%D0%B2_lxde)
  * [Skippy-XD. Показать все окна в Лубунту](http://lubuntu.ru/viewtopic.php?t=2542)


## Настройка
конфигурационный файл данной программы располагается в `/etc/xdg/skippy-xd.rc`, там и [пояснения](https://github.com/richardgv/skippy-xd/blob/master/skippy-xd.sample.rc)
* Для пользователя же `~/.config/skippy-xd/skippy-xd.rc`
* или можно поступить так `$ skippy-xd --config /ПОЛНЫЙ/путь/ДО/skippy-xd.rc`

**Пример** config-файла, что бы показывались при запуске skippy-xd окна со всех рабочих столов:
* https://github.com/richardgv/skippy-xd/issues/40#issuecomment-43404705
```
[general]
distance = 50
useNetWMFullscreen = true
ignoreSkipTaskbar = true
updateFreq = 60.0
lazyTrans = false
pipePath = /tmp/skippy-xd-fifo
movePointerOnStart = false
movePointerOnSelect = false
movePointerOnRaise = false
switchDesktopOnActivate = true
useNameWindowPixmap = false
forceNameWindowPixmap = false
includeFrame = true
allowUpscale = false
showAllDesktops = true
showUnmapped = true
preferredIconSize = 64
clientDisplayModes = thumbnail icon fill none
iconFillSpec = orig mid mid #555555
fillSpec = orig mid mid #000000
background =
```
