## KDE 4
[How to Optimize KDE Desktop Effects](https://www.maketecheasier.com/optimize-kde-desktop-effects/)

#####  Скрытие рамок окон при полном их разворачивании
* В $HOME/.kde/share/config/kwinrc дописываем в секции [Windows]:
```
[Windows]
BorderlessMaximizedWindows=true
```
##### Включаем иконки в oxygen-gtk теме, если в kde-gtk-config выбрали, а они не применяются
* https://forum.manjaro.org/index.php?topic=18519.msg170257#msg170257
```
# mv -v /usr/share/themes/oxygen-gtk/gtk-2.0/icons4 /usr/share/themes/oxygen-gtk/gtk-2.0/icons4.backup
# mv -v /usr/share/themes/oxygen-gtk/gtk-3.0/icons4 /usr/share/themes/oxygen-gtk/gtk-3.0/icons4.backup
```

##### Отключаем всплывающие подсказки при наведении курсора мышки на виджет (KDE4.14.3)
* Параметры системы - Поведение рабочей среды - Рабочее пространство Plasma - снимаем галочку с Показывать всплывающие подсказки

* для Параметров системы
  * Параметры системы - Меню:настроить - снимаем галочку с Показывать всплывающие подсказки о содержимом

* для KWin кнопок (Закрыть-Распахнуть-Свернуть)
  * Параметры системы - Оформление раб.среды - Оформление окон:настроить кнопки - снимаем галочку с Показывать подсказки кнопок окон

##### Автоматическая группировка схожих окон в заголовок, работает при теме oxygen
* Параметры системы - Поведение окон - Поведение окон - Дополнительно и ставим галочку на Автоматически группировать схожие окна

##### Каталоги в которых хранятся настройки и к которым могут обращаться KDE(4):
```
/var/tmp/
/etc/kde/ - здесь настройки KDM для автовхода и прочего лежат
$HOME/.config/Trolltech.conf - настройки Qt4-оформления
$HOME/.config/oxygen-gtk/ - настройки дефолтной темы KDE4 для Gtk+
$HOME/.config/akonadi/
$HOME/.kde/
```

##### Файлы настроек
```
ksmserverrc - конфиг сеансов
dolphinrc - Dolphin
kdedrc - службы
plasma-desktoprc - размер экрана и прочее, в общем, настройки plasma-стола
plasma-desktop-appletsrc - настройки апплетов, в том числе настройки панели
kcmcddbrc - Audio CD - CDDB
kwalletrc - бумажник
baloofilerc - службы поиска
activitymanagerrc и activitymanager-pluginsrc - комнаты - модули
kwinrc и oxygenrc - KWin - тени, подсветка и т.д.
и т.д. список можно продолжать...
```

