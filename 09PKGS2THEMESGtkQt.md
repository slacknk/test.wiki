## Одинаковый вид для GTK и Qt, и не в DE

Если пользуетесь каким-нибудь WM, то прописываем для Gtk тему в `~/.gtkrc-2.0` (или выбираем ее в LXApperance, к примеру), применяем ее и направляемся в `qtconfig` и выбираем там вид Gtk+. Но на этом не все, если запустите qt-программу какую-нибудь, скажем clementine, можете видеть что кнопки-иконки или еще что-то не до конца применилось, для этого есть вот такой выход, запустить
```
DESKTOP_SESSION=gnome clementine
```
Ну и наверно понятно, что если всегда хотите такого вида, пропишите в автостарт вашего WM:
```
export DESKTOP_SESSION=gnome
```
* для fluxbox в ~/.fluxbox/startup пропишите перед `exec fluxbox`

Во всем этом конечно же учитываете, что некоторые Qt приложения могут выглядеть не так как их задумывал разработчик, что будет затруднять их использование.

#### Способ через qtconfig

* За внешний вид qt(4)-приложение отвечает: ~/.config/Trolltech.conf
* Некоторые приложения можно запускать так:
```
DESKTOP_SESSION=gnome clementine
```
Но вот если запустим, н-р, вот эти приложения:
```
$ DESKTOP_SESSION=gnome virtualbox
$ DESKTOP_SESSION=gnome qbittorrent
```
и пройдемся по менюшкам, можно увидеть что иконки отсутствуют. В принципе, дело в коде, как я понял: [Separate the option to use built-in icons](https://github.com/CDrummond/cantata/issues/792) - cantata. Если удалить файл Trolltech.conf - иконки появляются, но тема стандартная (похожая на Raleight), в KDE4 все нормально, а вот в каком-нибудь WM, и даже Xfce4 могут то же быть нелады, с подобными иконками, увы... Решение есть, запускаемся в WM,  настраиваем/выбираем тему Gtk и в qtconfig выбираем Стиль интерфейса: GTK+ и те qt-приложения, которые не страдают с этими иконками запускаем так:
```
$ DESKTOP_SESSION=gnome clementine
```
а те в которых не все так просто
```
$ virtualbox 
$ qbittorrent
```

#### Способ через gconf и без qtconfig

И все таки, обойтись от запуска qtconfig можно! Проблема в большинстве случаем сводится к тому что отсутствуют иконки в меню и решение найдено в сети и на всякий случай процитирую что там написано:
* [My menu icons in qBittorrent are gone, why?](https://github.com/qbittorrent/qBittorrent/wiki/Frequently-Asked-Questions#my-menu-icons-in-qbittorrent-are-gone-why) (c) qb/wiki.
```
You are probably using GNOME ≥ 2.28. 
By default, this window manager is no longer displaying menu icons. 
You can change this behavior by issuing the following two commands in a terminal:
> gconftool-2 --type boolean --set /desktop/gnome/interface/buttons_have_icons true
> gconftool-2 --type boolean --set /desktop/gnome/interface/menus_have_icons true
```
* создастся %gconf.xml и последующими файлами с каталогами в ~/.config/gconf/desktop/gnome/interface/

Достаточно оказалось сделать `menus_have_icons true` и запустить приложение, и иконки будут наместе:
```
$ gconftool-2 --type boolean --set /desktop/gnome/interface/menus_have_icons true
```
```
DESKTOP_SESSION=gnome antimicro
DESKTOP_SESSION=gnome virtualbox 
DESKTOP_SESSION=gnome qbittorrent
```

Но это иконки в меню для Qt(4) из Gtk+2. Для отображения иконок же на кнопках в настройках qt-программы: Ok-Cancel-Отмена, `buttons_have_icons` и будет кстати:
```
$ gconftool-2 --type boolean --set /desktop/gnome/interface/buttons_have_icons true
```
* Проверено на Qt4 в SMPlayer(_18.10.0): `bash -c 'DESKTOP_SESSION=gnome smplayer'`


## Одинаковый вид для GTK+2 и 3
И относительно Gtk+2 и 3, я бы на сегодня mint-theme посоветовал бы посмотреть тему из linuxmint
* http://packages.linuxmint.com/pool/main/m/mint-themes/
* http://packages.linuxmint.com/pool/main/m/mint-themes-gtk3/

Так же не исключено, что и дистрибутива Manjaro есть какое-то решение и схожая тема по данному вопросу. Или самый простой вариант - это использовать стандартную тему GTK+3: **Adwaita**


## Одинаковый вид для GTK и Qt в KDE4
С KDE все гораздо проще - это найти похожую тему в для Gtk и Qt и сипользовать ее. Так н-р для Qt4 и Gtk+2 есть oxygen и qt-curve для которых есть решения, как по Gtk, так и по Qt.

* Но так же можно и для Gtk задействовать другую тему.

Для выбора темы в КДЕы отличной от oxygen, вот эту штуку ставить желательно [kde-gtk-config](https://projects.kde.org/projects/extragear/base/kde-gtk-config), если нет желания ручками править, там все кликами выбрать можно (на _SBo - SlackBuild имеется)

![](https://www.netrunner.com/wp-content/uploads/2012/01/kde-gtk-config.png)
