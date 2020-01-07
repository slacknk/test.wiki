# Fluxbox-tabs
The Tabs (оконные вкладки), парочка скриншотов иллюстрирующих данное [[1]](http://fluxbox.sourceforge.net/images/shots/fluxbox/titlebar.jpg) , [[2]](http://fluxbox.sourceforge.net/features/tabs.php).

![](http://fluxbox.sourceforge.net/images/shots/fluxbox/tabbar.jpg)

Таббинг про который упоминалось в описании, делается он просто: зажимаем Ctrl+ЛКМ на окне и тащим заголовок на другое окно, все, окна сгруппированы. Ранее окна которые требовалось группировать flux'у прописывались в `~/.fluxbox/groups`, сейчас же, в последних версиях в `~/.fluxbox/apps`. Хорошо про это вот [здесь](https://www.void.gr/kargig/blog/2009/05/30/migrating-from-fluxbox-100-to-11x/) расписано. 


## Автогруппировка окон

### app
В качестве примера, что бы группировались при запуске все окна *xterm* прописываем в `~/.fluxbox/apps` следующую строчку
```
[group]
     [app] (xterm)
[end]
```

### class
Про получение имени приложения и последующей его записи: cделаем что бы окна *VirtualBox* всегда были сгруппированы в одно. Получаем информацию, что за окно перед нами
```
$ xprop WM_CLASS
WM_CLASS(STRING) = "Qt-subapplication", "VirtualBox"
```
прописываем:
```
[group]
 [app] (class=VirtualBox)
[end]
```

### name - class - role
Cгруппируем 2 окна *pidgin*: ростер и окно чата
* http://www.cpunk.de/2010/2010-07-10-22-36.html
```
[group]
 [app] (name=Pidgin) (class=Pidgin) (role=buddy_list)
 [app] (name=Pidgin) (class=Pidgin) (role=conversation)
[end]
```

### workspace - WINCENTER
Сделаем что бы окна *xterm* и *thunar* автогруппировались, а окна thunar при новом появлении располагались по центру экрана и группировались на последнем столе на котором его открыли:
```
[group]
 [app] (name=xterm)
 [app] (name=thunar) (workspace)
  [Position]	(WINCENTER)	{0 0}
[end]
```

### workspace_current - class
Что бы таббинг происходил *только на текущем столе* и не перекидывал на тот стол, где уже открыто приложение
```
[group] (workspace=[current])
 [app] (class=Leafpad)
[end]
```

## Мышь (Л/С/ПКМ)

### Mouse2 :StartTabbing
Что бы осуществлять табинг зажав **среднюю кнопку мыши** (так раньше было по-умолчанию в предыдущих версиях flux), комментируем и прописываем в keys:
```
# middle click on the titlebar to lower
#OnTitlebar Mouse2 :Lower
OnTitlebar Mouse2 :StartTabbing
```

### Mouse4|5: Next|PrevTab
Переключение по табам колесиком мыши
```
OnTitlebar Mouse4 :MacroCmd {Raise} {Focus} {NextTab}
OnTitlebar Mouse5 :MacroCmd {Raise} {Focus} {PrevTab}
```
или
```
OnTab Mouse4 :MacroCmd {Raise} {Focus} {NextTab}
OnTab Mouse5 :MacroCmd {Raise} {Focus} {PrevTab}
```

### Mouse1: ActivateTab
Клик ЛКМ по таббам:
```
# left click on the titlebar to move the window
OnTitlebar Mouse1 :MacroCmd {Raise} {Focus} {ActivateTab}
# +
OnTab Mouse1 :MacroCmd {Raise} {Focus} {ActivateTab}
```

## Различное положение таббов
Таббы так же можно сделать что бы они не только в заголовок были интегрированы:
* *Fluxbox Menu -> configure -> tab options*

Вертикальные табы что бы сделать их длинными как на [скриншоте](http://fluxbox.sourceforge.net/features/titlebar.php) в файле init [прописываем что-то типа](https://bbs.archlinux.org/viewtopic.php?pid=1452959#p1452959):
```
session.screen0.tab.width:	22000
```
