# PCManFM - PCMan File Manager
* Легковесный файловый менеджер, зависящий от LibFM. Включен в LXDE, как основной файловый менеджер, но при этом имеющий мало зависимостей. Сайт и исходники на [sf.net](http://sourceforge.net/projects/pcmanfm/).

[![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/98/PCManFM_file_manager_0.9.3.png/250px-PCManFM_file_manager_0.9.3.png)](https://ru.wikipedia.org/wiki/PCManFM) [![](https://screenshots.debian.net/screenshots/000/000/678/thumb.png)](https://screenshots.debian.net/package/pcmanfm)

PCManFM-mod: 
- существуют и различные модификации/версии этого ФМ, н-р: PCManFM-Mod, про них хорошо описано на [ArchWiKi](https://wiki.archlinux.org/index.php/PCManFM_%28%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9%29#.D0.94.D0.BE.D1.81.D1.82.D1.83.D0.BF.D0.BD.D1.8B.D0.B5_.D0.B2.D0.B5.D1.80.D1.81.D0.B8.D0.B8)
- [pcmanfm-qt](http://www.opennet.ru/opennews/art.shtml?num=39385) - версия pcmanfm на библиотеке Qt, включен в среду [LXQt](http://zenway.ru/page/lxqt)

В рамках данной статьи в основном разговор пойдет про основную версию этого ФМ

### Запуск
PCManFM реализует еще возможность рабочего стола, если необходимо запустить, без данной поддержки, запускайте на всякий случай так
```
pcmanfm --no-desktop
```
запуск с вкладкой установленных программ:
```
pcmanfm --no-desktop menu://applications/
```
про все возможные команды для запуска смотрите вывод в команде:
```
pcmanfm --help-all
```

### Настройка

#### Конфигурационные файлы
Если возникла необходимость переноса настроек pcmanfm, то они хранятся в
```
~/.config/pcmanfm/ 
~/.config/libfm/
```
и не забываем про различные файлы действий, если создавали свои:
```
~/.local/share/file-manager/actions/
```
Кэш превьюшек изображений (PCManFM 1.2.3) записывается там же где и у Thunar (1.6.3), а именно в `$HOME/.thumbnails`.

#### Размер иконок
Если иконки действий в ФМ: вперед,назад,вверх не нравятся размерами (PCManFM 1.2.3), то задать размерами больше возможно,- в файле настроек, отвечающем за выбранную тему gtk: `~/.gtkrc-2.0` (или подобном) пропишите:
* `gtk-icon-sizes = "gtk-small-toolbar=24,24"` и перезапустите pcmanfm;

Аналогично и для других иконок можно конкретные размеры задать, там действия кнопок иконок и т.д.:
```
gtk-icon-sizes = "mini-commander-icon=32,32:print-manager=32,32:panel-button=32,32:gtk-dnd=32,32:gtk-menu=16,16:panel-menu=22,22:gtk-large-toolbar=16,16:gtk-small-toolbar=16,16:gtk-button=16,16:gtk-dialog=32,32"
```
Н-р: за кнопку действие отвечает `gtk-menu=8,8`:
* `gtk-icon-sizes = "gtk-small-toolbar=24,24:gtk-menu=8,8"`
