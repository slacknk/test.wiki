# Thunar is a modern file manager for the Xfce Desktop Environment
Thunar - файловый менеджер, разрабатываемый на базе стандартов freedesktop.org и библиотеке GTK+ как часть окружения рабочего стола Xfce4, и в тоже время благодаря небольшому количеству зависимостей, данный файловый менеджер можно использовать и с другими менеджерами окон, и рабочими средами.

[![](https://docs.xfce.org/_media/xfce/thunar/file-manager-window.png)](https://docs.xfce.org/xfce/thunar/the-file-manager-window)

Его плюсы и возможности:
* Поддержка закладок, Drag-n-Drop;
* Доступ к сетевым хранилищам при наличии установленных дополнительных приложений, таких как Gigolo, samba, davfs;
* Смена доступа и владельцев файлов и директорий;
* Прикрепление эмблем на файлы и директории;
* Массовое переименование файлов;
* Поддержка работы по горячим клавишам;

Сcылки:
* [Документация Xfce](http://docs.xfce.org/)
* [Thunar File Manager](http://docs.xfce.org/xfce/thunar/start)
* ArchWiKi/[Thunar](https://wiki.archlinux.org/index.php/Thunar#Assign_keyboard_shortcuts_in_Thunar)
* [freedesktop](http://standards.freedesktop.org/desktop-entry-spec/desktop-entry-spec-latest.html#extra-actions-identifier)


## Плагины
Подключаемые плагины и их описание:
* [tumbler](http://archive.xfce.org/src/xfce/tumbler/0.1/), [thunar-thumbnailers](http://archive.xfce.org/src/apps/thunar-thumbnailers/), [raw-thumbnailer](https://code.google.com/p/raw-thumbnailer/) - Отображение эскизов директорий, графических, текстовых и видео-файлов.
* [thunar-vcs-plugin](http://goodies.xfce.org/projects/thunar-plugins/thunar-vcs-plugin) - Интеграция с [SVN](https://subversion.apache.org/docs/) и [GIT](http://git-scm.com/about)
* [thunar-shares-plugin](http://goodies.xfce.org/projects/thunar-plugins/thunar-shares-plugin) - Управление общим доступом к директориям при запущенном демоне samba
* [thunar-archive-plugin](http://goodies.xfce.org/projects/thunar-plugins/thunar-archive-plugin) - Управление архивами
* [thunar-media-tags-plugin](http://goodies.xfce.org/projects/thunar-plugins/thunar-media-tags-plugin) - Работа с метками мультимедийных файлов, плагин работающий совместно со встроенной утилитой массового переименования файлов
* [thunar-volman](http://goodies.xfce.org/projects/thunar-plugins/thunar-volman) - Управление томами и действиями при их подключении


## Отправить
У Thunar имеется контекстное меню [Отправить](http://docs.xfce.org/xfce/thunar/send-to), которое можно дополнять. Добавить в него необходимые пункты можно, создав `*.desktop-файл` в директории `~/.local/share/Thunar/sendto`. К примеру, создав файл ssh.desktop с таким содержимым:
```
[Desktop Entry]
Type=Application
Version=1.0
Encoding=UTF-8
Exec=rsync -av ~/clone/ ssh_user@server.com:/path/on/server/
Icon=/usr/share/icons/ssh.png
Name=ssh_copy
```
и при настроенном доступе по `ssh`, а так же, при наличии программы `rsync` - по правому клику на файле, который необходимо скопировать на др. компьютер и выбрав в меню "Отправить" пункт "ssh", файл будет скопирован на удаленный компьютер в указанную в `Exec` директорию. Более подробнее о ключах для desktop-файлов [здесь](http://standards.freedesktop.org/desktop-entry-spec/desktop-entry-spec-latest.html).


## Двухпанельный режим ФМ
* Для Двухпанельного режима файлового менеджера - необходим неофициальный [патч](http://www.webupd8.org/2014/11/split-view-patch-available-for-thunar.html)
* [Split-panes in Thunar](https://zenway.ru/page/xfce_4) by Román ([Sun Nov 9 19:09:44 CET 2014](https://mail.xfce.org/pipermail/xfce4-dev/2014-November/030925.html))

![](https://zenway.ru/uploads/12_14/mini/thunar_003.png)


## Эскизы
Предпросмотр - Показывать эскизы. Кэш превьюшек изображений (Thunar 1.6.3) записывается в `$HOME/.thumbnails`, если (сильно) беспокоитесь за свободное место можете удалить:
```
$ [ -d $HOME/.thumbnails ] && rm -rf $HOME/.thumbnails
```
так же, можете и отключать этот предпросмотр:
* Меню: Правка - Предпросмотр - Показывать эскизы - никогда


## Корзина
Избавляемся от корзины для Thunar. Предупреждение: в дальнейшем возможны проблемы с ее восстановлением и если еще пользуетесь корзиной в Caja, то у них через gvfs обоих это реализовано.
```
# mv -v /usr/share/gvfs/mounts/trash.mount /usr/share/gvfs
```
или, если slackware в `/etc/rc.d/rc.local` прописываем:
```
# gvfs/mounts/trash
if [ -f /usr/share/gvfs/mounts/trash.mount ]; then
 mv -v /usr/share/gvfs/mounts/trash.mount /usr/share/gvfs/mounts/trash.mount_
fi
```
перезаходим, корзины нет, теперь только уведомление всплывать будет об удалении навсегда. Для Ubuntu-14.04 (и LinuxMint-17) в `/etc/rc.local` прописываем:
```
# trash-Thunar
[ -x "/usr/bin/xfce4-session" ] && \
[ -f "/usr/share/gvfs/mounts/trash.mount" ] \
 && rm -v /usr/share/gvfs/mounts/trash.mount
```
перезагружаемся.

Если хотите избавиться окончательно от файлов, которые были удалены на локальной машине через Thunar, то скорей всего они помещены в 
* `~/.local/share/Trash` или 
* `~/.local/share/gvfs-metadata`, удаляем:
```
rm -rf $HOME/.local/share/Trash
rm -rf $HOME/.local/share/gvfs-metadata
```

## Создать файл
При клике на пустом месте в каталоге в котором у Вас есть права на запись Вы можете создавать каталоги, а так же еще и файлы. Файлы могут быть не пустыми, забитые заранее оговоренными шаблонами.

[![](https://s20.postimg.cc/jsbw9rb09/screen_160903_230839.png)](https://postimg.cc/image/jsbw9rb09/)
[![](https://s20.postimg.cc/4xnavl1fh/screen_160903_230724.png)](https://postimg.cc/image/o2qk5cg3d/)

Допустим нам нужно создать файл README и README.txt с определенной кодировкой, определенным содержимым и заранее оговоренным концом строки(!). Для этого помести в каталог `~/Templates/` или `~/Шаблоны/` эти файлы и в принципе все, теперь при клике правой кнопки мыши (ПКМ) в Создать нам будут предложены данные файлы на выбор, так же останется возможность и создание пустого файла.

* Про .txt-файлы, созданные в Thunar для Win:
  * если вы часто создаете подобные файлы для Win (README.txt), то наверняка могли заметить, то что если Блокнот из последних версий Windows хоть и справляется с UTF, но вот все получается как-то в одну строчку, от подобного можно избавиться при помощи Pluma/MATE (Gedit так же здесь применим).
  * Для этого просто редактируем файл и в Pluma нажимаем Сохранить как... внизу если обратите внимание будет строчка с выбором Конца строки, выбираем: Windows
