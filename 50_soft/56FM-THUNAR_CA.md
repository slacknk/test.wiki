# Custom Actions
* Thunar - Особые действия: `~/.config/Thunar/uca.xml`
* [Custom Actions](http://docs.xfce.org/xfce/thunar/custom-actions) – custom commands associated with common mime-types or extensions

Одной из возможностей Thunar'а является: Создание особых действий для файлов и директорий
* Меню: Правка - Особые действия... + Добавить особое действие:

[![](http://docs.xfce.org/_media/xfce/thunar/1.6/thunar_create-action-dialog.png)](http://docs.xfce.org/xfce/thunar/custom-actions)
[![](http://goodies.xfce.org/_media/projects/thunar-plugins/tap-create-archive.png)](http://goodies.xfce.org/projects/thunar-plugins/thunar-archive-plugin)

Дополнительные материалы:
* [Особые действия в Thunar](http://xubuntu-ru.net/how-to/699-osobyie-deystviya-v-thunar.html) на Xubuntu-ru.net
* [Контекстное меню Thunar. Делимся своими конфигами](http://forum.ubuntu.ru/index.php?topic=222952.0;all) на ubuntu_ru-форуме

Ниже приведены примеры особых действий, появляющихся при правом клике на соответствующих файлах или директориях


## mate-search-tool
Поиск, в данном примере используется утилита mate-search-tool из рабочего окружения MATE.
```
<action>
	<icon>search_icon</icon>
	<name>Поиск</name>
	<unique-id>1425856965059095-6</unique-id>
	<command>mate-search-tool</command>
	<description></description>
	<patterns>*</patterns>
	<startup-notify/>
	<directories/>
	<audio-files/>
	<image-files/>
	<other-files/>
	<text-files/>
	<video-files/>
</action>
```
## Catfish Search
Поиск файлов в каталоге при помощи catfish (вызов данной программы)
```
<action>
	<icon>system-search</icon>
	<name>Catfish Search</name>
	<unique-id>1420599370289009-3</unique-id>
	<command>catfish --fileman=thunar --hidden --path=%f</command>
	<description>Search this folder for files using Catfish</description>
	<patterns>*</patterns>
	<directories/>
</action>
```
## itmages-upload
Разместить изображение на [ITmages.ru](http://itmages.ru/) (необходим скрипт [itmages-upload](http://itmages.ru/info/tools): [0.3](http://itmages.ru/misc/itmages-upload-0.3.tar.gz))
```
<action>
	<icon>applications-filesharing</icon>
	<name>Разместить на ITmages.ru</name>
	<unique-id>1425079475359810-2</unique-id>
	<command>exo-open --launch WebBrowser $( ~/.config/scripts/itmages-upload %f |sed 's|view|preview|g')</command>
	<description></description>
	<patterns>*</patterns>
	<image-files/>
</action>
```

## launch TerminalEmulator
Запустить исполняемый файл в терминале
```
<action>
	<icon>utilities-terminal-symbolic</icon>
	<name>Exec w/ Terminal</name>
	<unique-id>1405735117949338-4</unique-id>
	<command>exo-open %f --launch TerminalEmulator</command>
	<description></description>
	<patterns>*</patterns>
	<other-files/>
	<text-files/>
</action>
```
## launch TerminalEmulator working-directory
Открыть терминал в текущем каталоге
```
<action>
	<icon>Terminal</icon>
	<name>Открыть терминал</name>
	<unique-id>1403807192722484-1</unique-id>
	<command>exo-open --working-directory %f --launch TerminalEmulator</command>
	<description>Открыть терминал в выделенной папке</description>
	<patterns>*</patterns>
	<directories/>
</action>
```
## Rename
```
<action>
	<icon>edit-copy</icon>
	<name>Rename</name>
	<unique-id>1405714938314292-6</unique-id>
	<command>thunar -B %F</command>
	<description></description>
	<patterns>*</patterns>
	<directories/>
	<audio-files/>
	<image-files/>
	<other-files/>
	<text-files/>
	<video-files/>
</action>
```
## Ln s
Создать символьную ссылку
```
<action>
	<icon>emblem-symbolic-link</icon>
	<name>Create Symlink</name>
	<unique-id>1403807192722565-3</unique-id>
	<command>ln -s %f  &apos;Link to %n&apos;</command>
	<description>Creates a link to a folder or file</description>
	<patterns>*</patterns>
	<directories/>
	<other-files/>
</action>
```
## gksu Thunar
Открыть текущий каталог в Thunar с правами root
```
<action>
	<icon>stock_bookmark</icon>
	<name>Open Folder as Root</name>
	<unique-id>1420059265763388-18</unique-id>
	<command>gksu Thunar %F</command>
	<description>Opens folder in root thunar</description>
	<patterns>*</patterns>
	<directories/>
</action>
```
## Open Folder
Открыть текущий каталог в Caja-Mate
```
<action>
	<icon>nautilus-actions</icon>
	<name>Open Folder Caja</name>
	<unique-id>1420058967644450-10</unique-id>
	<command>caja --sm-client-disable --no-desktop %F</command>
	<description></description>
	<patterns>*</patterns>
	<directories/>
</action>
```
## Check MD5
Проверка md5sum для .iso (и возможно других) c .md5 в одном каталоге:
```
<action>
	<icon>media-dvd</icon>
	<name>Check MD5</name>
	<unique-id>1452950044678298-14</unique-id>
	<command>xterm -T "md5sum -c %f" -e "md5sum -c %n ; read enter"</command>
	<description>Computes MD5 checksum for the selected file.</description>
	<patterns>*.md5;*.MD5</patterns>
	<startup-notify/>
	<text-files/>
</action>
```
и как это реализовано в linuxmint-17, но это у кого mint , или установлены компоненты из него, нужен mint-md5sum:
```
<action>
	<icon>gnome-run</icon>
	<name>Check MD5 - Mint</name>
	<unique-id>1452949508511955-3</unique-id>
	<command>mint-md5sum %f</command>
	<description>Computes MD5 checksum for the selected file.</description>
	<patterns>*.iso;*.ISO</patterns>
	<startup-notify/>
	<audio-files/>
	<image-files/>
	<other-files/>
	<text-files/>
	<video-files/>
</action>
```
## List
Открытие терминала `xterm` и просмотр прав на файлы (`ls -l`):
```
xterm -T `pwd` -e "ls -la --color && bash"
```
```
<action>
	<icon>view-list-compact-symbolic</icon>
	<name>List</name>
	<unique-id>1436042346572036-13</unique-id>
	<command>xterm -T `pwd` -e "ls -la --color &&  read enter"</command>
	<description></description>
	<patterns>*</patterns>
	<directories/>
</action>
```
если после команды `ls -l`, хотим что бы можно сделать что-то с уже имеющимися файлами, там удалить, задать права и т.д.
```
<action>
	<icon>view-list-compact-symbolic</icon>
	<name>List</name>
	<unique-id>1436042346572036-13</unique-id>
	<command>xterm -T `pwd` -e "ls -la --color && bash"</command>
	<description></description>
	<patterns>*</patterns>
	<directories/>
</action>
```
## git push
```
xterm -T "git push" -e "git add --all -v && git commit -a -m 'update' -v && git push origin master && echo -e '\n\nDONE' && read enter"
```
```
<action>
	<icon>git</icon>
	<name>Git push</name>
	<unique-id>1436042351760772-14</unique-id>
	<command>xterm -T "git push" -e "git add --all -v && git commit -a -m &apos;update&apos; -v && git push origin master && echo -e &apos;\n\nDONE&apos; && read enter"</command>
	<description></description>
	<patterns>*</patterns>
	<directories/>
</action>
```
и как только выполнится добавление в git - xterm для закрытия окна нужно нажать клавишу Enter (&& read enter) или просто можно закрыть окно.

## engrampa-thunar
engrampa-thunar через Thunar's Custom Actions - распаковка и создание архивов в Thunar при помощи engrampa (archive manager for the MATE desktop). Если по каким-то причинам `thunar-archive-plugin` (a plugin for the Thunar file manager which adds archive operations to the file context menus) не дал нужного эффекта для engrampa, то можно поступить так:
```
<action>
	<icon>add-files-to-archive</icon>
	<name>Archive Create</name>
	<unique-id>1427165241934613-1</unique-id>
	<command>engrampa --add %N</command>
	<description></description>
	<patterns>*</patterns>
	<directories/>
	<audio-files/>
	<image-files/>
	<other-files/>
	<text-files/>
	<video-files/>
</action>
```
```
<action>
	<icon>extract-archive</icon>
	<name>Archive Extract here</name>
	<unique-id>1427165113714304-10</unique-id>
	<command>engrampa --extract-here %N</command>
	<description></description>
	<patterns>*</patterns>
	<other-files/>
</action>
```
В качестве доп.информации здесь стоит отметить, что у manjaro есть свой [PKGBUILD](https://github.com/manjaro/packages-community/blob/master/engrampa-thunar/engrampa.tap) для этой возможности, если дистр не[Arch](https://aur.archlinux.org/packages/engrampa-thunar/) или не хочется иметь в системе еще один пакет, ну или собирать его, то данное решение подойдет для вас
* Да, конечно, может возникнуть вопрос: "Зачем прописывать доп. действия?"
* Для архивов плагин нужен [thunar-archive-plugin](https://www.archlinux.org/packages/extra/i686/thunar-archive-plugin/) и какие-то архивные-менеджеры он может, а как вот для engrampa патч или костыль свой нужен
  * https://aur.archlinux.org/packages/engrampa-thunar/
  * `${pkgdir}/usr/lib/xfce4/thunar-archive-plugin/engrampa.tap`
  * Создать действие хороший здесь выход из ситуации может быть, особенно если арх.менеджер - thunar-archive-plugin не поддерживает.
