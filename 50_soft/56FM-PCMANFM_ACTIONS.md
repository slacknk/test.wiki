# PCManFM: Actions
В последних версиях , есть возможность настройки дополнительных команд в выпадающем меню по ЛКМ (в версии 1.2.3 точно есть), все примерно как в особых действиях Thunar, но тут уже без xml-файла и параметров в настройках, все через desktop-файлы. Реализуем, создаем каталог для десктоп-файлов-действий:
```
mkdir -p ~/.local/share/file-manager/actions/
```
и в него закидываем все наши файлы действий. В качестве примера:
```
$ cat ~/.local/share/file-manager/actions/ln-s.desktop
[Desktop Entry]
Type=Action
Name=Symblink
Icon=emblem-symbolic-link
Profiles=symlink;

[X-Action-Profile symlink]
Exec=ln -s %f %f-link
MimeTypes=*;
SelectionCount==1
```
- это действие дает возможность создания симлинки в текущем каталоге на 1 выбранный файл или каталог кликом ЛКМ по нему.

Тут могут загвоздки быть с содержимым, в принципе готовые найти в Интернете можно, н-р:
* [Custom Actions for PCmanFM-Qt](https://wiki.manjaro.org/index.php?title=Custom_Actions_for_PCmanFM-Qt)
* [Lubuntublog](http://lubuntublog.blogspot.ru/p/actions_24.html)
* [Run as root](http://wiki.lxde.org/en/PCManFM#Run_as_root)
* [PCManFM- how do I root?](http://ubuntuforums.org/showthread.php?t=2236493&p=13084091#post13084091)

По содержимому, если вопросы имеются, есть шпаргалка:
* [nautilus-actions](http://www.nautilus-actions.org/?q=node/377)
* [Desktop Entry Specification](http://standards.freedesktop.org/desktop-entry-spec/desktop-entry-spec-latest.html)

Замечания:
- Когда создадите desktop-файл перезапустить pcmanfm надо что бы активировались эти описанные действия;
- Если в строчке `Exec=` будет описано несуществующая команда, то просто действия никакого не будет отображено в выпадающем меню.
