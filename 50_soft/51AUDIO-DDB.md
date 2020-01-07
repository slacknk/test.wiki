# deadbeef / DeaDBeeF / 0xDEADBEEF (an audio player)
> DeaDBeeF - The Ultimate Music Player. 
> DeaDBeeF (as in 0xDEADBEEF) is an audio player for GNU/Linux systems with X11

http://storage2.static.itmages.ru/i/16/0324/h_1458816846_3196958_f9bfb5a8d6.png
* Скриншот из KDE4/KWin , qt4-тема: qtcurve

**Ссылки**:
* Homepage: http://deadbeef.sf.net | [Android-версия](https://play.google.com/store/apps/details?id=org.deadbeef.andro)
* GitHub (Code repository): https://github.com/Alexey-Yakovenko/deadbeef
* Bug Tracker: https://github.com/Alexey-Yakovenko/deadbeef/issues


## Установка

### Slackware (SBo)
https://slackbuilds.org/result/?search=deadbeef&sv=
```
# sbopkg -Bki deadbeef
```

### Ubuntu / LinuxMint (launchpad)
https://launchpad.net/~starws-box/+archive/ubuntu/deadbeef-player
```
$ sudo add-apt-repository ppa:starws-box/deadbeef-player
$ sudo apt-get update
$ sudo apt-get install deadbeef
```

### Arch Linux
собранные пакеты имеются в [репозитории](https://www.archlinux.org/packages/?q=deadbeef)


## Настройка (ddb_0.7.2) 

### Title-formatting
♫ https://github.com/Alexey-Yakovenko/deadbeef/wiki/Title-formatting-2.0

#### artist - album
Добавим колонку с `%artist% - %album%`, но что бы 
* если есть заполненные поля с `%artist% и %album%`,
  * то отображалось `%artist% - %album%`, 
* если нет `%album%`, то `%artist%` и без символа `"-"`
```
$if(%artist%,%artist%) $if(%album%,- %album%)
```
Или же, как выяснилось, можно просто вот так написать:
```
[%artist%] [- %album%]
```

#### date - album - artist
аналогично, Год - Альбом - Исполнитель:
```
$if(%date%,%date% -) $if(%album%,%album%) $if(%artist%,- %artist%)
```

#### filename.ext
* filename.ext: `%filename_ext%`


### Обложка альбома
[![](https://s20.postimg.cc/yife6ydh5/ddb050-110519_0919.jpg)](https://postimg.cc/image/yife6ydh5/)
[![](https://s20.postimg.cc/bv050sxx5/ddb-110503_1957.png)](https://postimg.cc/image/bv050sxx5/)
[![](http://diff.org.ua/wp-content/uploads/2013/11/deadbeef_plus_covers-245x300.png)](http://diff.org.ua/archives/1719)

что бы сделать такое отображение обложек в плейлисте ddb (0.7.2):
* в плейлисте добавляем колонку Обложка альбома
* и ПКМ по этой колонке Группировать по и выбираем подходящее
  * можно пользовательский и только по альбомам `%album%`
