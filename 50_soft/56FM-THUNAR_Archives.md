# Thunar - Plugins: thunar-archive-plugin
Для thunar-archive-plugin необходим `engrampa.tap`. Те у кого Slackware или сам SalixOS, могут поставить пакет от последнего:
* `thunar-archive-plugin-0.3.1-$ARCH-1gv`:  [14.1_32](http://slackware.uk/salix/i486/14.1/source/xfce/thunar-archive-plugin/) / [14.1_64](http://slackware.uk/salix/x86_64/14.1/source/xfce/thunar-archive-plugin/)

там уже есть .tap-файл для engrampa и если сравним с Manjaro, то он отличается:
* [engrampa-thunar-plugin](https://github.com/manjaro/packages-community/tree/master/engrampa-thunar-plugin) (по крайне мере на данный момент, 03 авг 2016)

А разница вся в следующем:

### manjaro
```
exec engrampa "--extract-to=$folder" --force "$@"
```

### salix
```
exec engrampa "--extract-to=$(pwd)" --extract-here --force "$@"
```
и еще в нем же приписка, чего в manjaro нет
```
# Copyright (c) 2011 Jannis Pohlmann <jannis@xfce.org>
```

Когда распаковывайте архив, ПКМ по архиву в Thunar (Извлечь сюда) создается каталог с именем архива в текущем, так вот, от manjaro такого и нет и в [AUR Arch](https://aur.archlinux.org/packages/engrampa-thunar/) по ходу [тоже](https://aur.archlinux.org/cgit/aur.git/tree/engrampa.tap?h=engrampa-thunar) - просто извлекается содержимое каталога в текущий, вот и вся разница. Решение, которое создает каталог с именем архива (salix), наверняка может показаться кому-то удобнее. На всякий в конце статьи приведен/процитирован данный код, которым можно пользоваться в Thunar 1.6.3 - 1.6.11 (проверено).


## Select an archive manager
Бывает такое что при сжатии файлов в архив через thunar-archive-plugin, возникает запрос на выбор менеджера архивов:

[![](http://goodies.xfce.org/_media/projects/thunar-plugins/tap-backend-selection.png?cache=)](http://goodies.xfce.org/projects/thunar-plugins/thunar-archive-plugin)

все хорошо бы, но как было замечено есть случаи, когда выбрали, а потом не знаем, как задать другой или, когда настроили и поставили другой архивный менеджер, скажем: `file-roller` - это окно постоянно выскакивать. Решение здесь следующее:
* `~/.config/mimeapps.list` и в нем задаем/меняем/убираем
```
[Added Associations]
application/x-compressed-tar=xarchiver.desktop;
application/x-tar=xarchiver.desktop;

[Default Applications]
application/x-compressed-tar=xarchiver.desktop
application/x-tar=xarchiver.desktop
application/zip=xarchiver.desktop
```
и изменяем на что-то свое, тотже engrampa (от mate-1.18_gtk3):
```
[Added Associations]
application/x-compressed-tar=engrampa.desktop;
application/x-tar=engrampa.desktop;
```
для file-roller (от gnome-3) что бы запроса не возникало, надо что бы `[Default Applications]` еще был заполнен:
```
[Added Associations]
application/x-compressed-tar=file-roller.desktop;
application/x-tar=file-roller.desktop;

[Default Applications]
application/x-compressed-tar=file-roller.desktop
application/x-tar=file-roller.desktop
application/zip=file-roller.desktop
```

## engrampa.tap 2011 Jannis Pohlmann
* `/usr/libexec/thunar-archive-plugin/engrampa.tap`
```
#!/bin/sh
#
# vi:set et ai sw=2 sts=2 ts=2:
# -
# engrampa.tap - Wrapper script to create and extract archive files
#                   in Thunar, via the thunar-archive-plugin, using the
#                   engrampa archive manager.
#
# Copyright (c) 2006 Benedikt Meurer <benny@xfce.org>
# Copyright (c) 2011 Jannis Pohlmann <jannis@xfce.org>
#
# This program is free software; you can redistribute it and/or 
# modify it under the terms of the GNU General Public License as
# published by the Free Software Foundation; either version 2 of 
# the License, or (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the 
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public 
# License along with this program; if not, write to the Free 
# Software Foundation, Inc., 51 Franklin Street, Fifth Floor,
# Boston, MA 02110-1301, USA.

# determine the action and the folder, $@ then contains only the files
action=$1; shift;
folder=$1; shift;

# check the action
case $action in
create)
	exec engrampa "--default-dir=$folder" --add "$@"
	;;

extract-here)
	exec engrampa "--extract-to=$(pwd)" --extract-here --force "$@"
	;;

extract-to)
	exec engrampa --extract "$@"
	;;

*)
	echo "Unsupported action '$action'" >&2
	exit 1
esac
```
