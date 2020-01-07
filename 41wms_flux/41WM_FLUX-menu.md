## Fluxbox - ~/.fluxbox/menu
`~/.fluxbox/menu` - это файл отвечающий за flux-меню, которое появляется по клику ЛКМ на рабочем столе. Про редактирование и прочие параметры применимые в этом файле, хорошо пояснено на fluxbox-wiki.org в разделе [Editing_the_menu](http://old.fluxbox-wiki.org/index.php?title=Editing_the_menu). Парочка параметров для данного конфигурационного файла:
```
[submenu] (defaults) {Fluxbox menu} # (Название подменю) {Заголовок этого выпадающего подменю при наведени}
[separator] # разделительная линия
[nop] (Monitors) # разделитель с названием Monitors и т.д.
```

### Иконки в меню 
вещь необязательная, но для какого-то может быть приятной и удобной, прописываются они по примерно следующей схеме:
```
	[exec] (Qtconfig)	{qtconfig} </usr/share/icons/Moka/16x16/apps/qtconfig-qt4.png>
	[submenu] (Fluxbox styles) {Choose a System style...} </usr/share/icons/Moka/16x16/apps/obconf.png>
	 [stylesdir] (/usr/share/fluxbox/styles) 
	[end]
```
т.е. в `< >` указывается полный путь до иконки. Если в вашем fluxbox не отображаются прописанные иконки, то скорей всего fluxbox собран без поддержки IMLIB2. Для уточнения, гляньте вывод:
* `$ fluxbox -info` или в
* `$ (fluxbox -v; LC_ALL=en_US.UTF8 fluxbox -info | sed 1d) | xmessage -file - -center`
  * Выход здесь пересобрать fluxbox с ключем: `--enable-imlib2`

### generate_menu
Меню fluxbox неособо генерируемо, как и в прочих WM, но есть выходы из ситуации: вы можете использовать даже стороннюю панель с меню, но есть и другие способы в ArchWiKi про них хорошо расписано: [Fluxbox#Menu_management](https://wiki.archlinux.org/index.php/Fluxbox#Menu_management)

Можно через **menumaker** обновлять меню, а так же есть способ через xdgmenumaker. В Slackware-14.1 установка **xdgmenumaker** (из SBo) с зависимостями будет иметь вид:
```
# sbopkg -Bki "txt2tags pyxdg xdgmenumaker"
```
Относительно данного способа: xdgmenumaker считывает и вывод направляем в файл:
```
$ xdgmenumaker -i -f fluxbox  > /tmp/fluxbox-xdgmenumaker
```
можно и и в файле menu я считывания этого вывода из файла прописать отдельный подпункт меню [include]:
```
[submenu] (xapps)
    [exec] (xdgmenumaker){xdgmenumaker -i -f fluxbox  > /tmp/fluxbox-xdgmenumaker}
    [include] (/tmp/fluxbox-xdgmenumaker)
[end]
```
* единственное что здесь стоит отметить, что всякие DE-проги в нем не отображены, речь про н-р скажем программу из KDE, мало ли она у вас установлена, к примеру: Gwenview.
