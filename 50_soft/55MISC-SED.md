# sed - потоковый редактор (Stream EDitor)
sed / SED / Stream EDitor - stream editor for filtering and transforming text

Sed - потоковый редактор, в основном используемый для выполнения преобразований с текстом на входном потоке. sed работает совершая лишь одно действие над вводом за проход. Встречается в большинстве дистрибутивов уже установленным.

**См.также** (SEE ALSO): awk(1), ed(1), grep(1), tr(1), perlre(1),
* sed.info, [the sed FAQ](http://sed.sf.net/grabbag/tutorials/sedfaq.txt), [seder's grab-bag](http://sed.sf.net/grabbag/).


# Примеры

* Исправим строчку с `id:3:initdefault`: на `id:4:initdefault`: в файле `/etc/inittab`
```
sed -i s/id:3:initdefault:/id:4:initdefault:/ /etc/inittab
```

* Удалим первую строчку из файла slack-desc
```
sed -e '1d' -i slack-desc
```

* Заменим/Исправим несколько строк в файле `index.theme`, лежащем в текущем каталоге и удалим строчку с "` #Inherits= `":
```
sed \
  -e "s|Name=Faenza-Cupertino|Name=Faenza-Cupertino-Dark|" \
  -e "s|Inherits=Faenza,|Inherits=Faenza-Dark,|" \
  -e "/#Inherits=/d" \
  -i ./index.theme
```

* Изменим вывод в конкретном месте на значение из `$переменной`:
```
$ VERREV=`hg identify -ni | awk '{print $2}'`
$ echo $VERREV
16205

$ cat autogen.sh | grep 'node:0:12'
    hgversion="-${node:0:12}"

$ cat autogen.sh | grep 'node:0:12' | sed "s_\${node:0:12}_${VERREV}_"
    hgversion="-16205"
```

* в выводе строку начинающуюся с `Repo` в ней `nk` заменим на `_SBo`,
```
$ cat /tmp/SBo/_queues/sbopkg-update.log 
conky:
  POTENTIAL UPDATE
  Installed version:  conky-1.9.0-x86_64-1nk
  Repo version:  conky-1.10.5-x86_64-1nk
deadbeef:
  INSTALLED PACKAGE IS NEWER THAN REPO
  Installed version:  deadbeef-0.7.2-x86_64-1nk
  Repo version:  deadbeef-0.6.2-x86_64-1nk
```

* заменим так что бы изменился вывод только в конце и добавим пустую строчку:
```
$ cat /tmp/SBo/_queues/sbopkg-update.log | sed  '/Repo/ s/nk$/_SBo\n/'
conky:
  POTENTIAL UPDATE
  Installed version:  conky-1.9.0-x86_64-1nk
  Repo version:  conky-1.10.5-x86_64-1_SBo

deadbeef:
  INSTALLED PACKAGE IS NEWER THAN REPO
  Installed version:  deadbeef-0.7.2-x86_64-1nk
  Repo version:  deadbeef-0.6.2-x86_64-1_SBo
```
  * удалим строчки с `INSTALLED` и `POTENTIAL UPDATE`
```
$ cat /tmp/SBo/_queues/sbopkg-update.log | sed -e '/^  Repo/ s/nk$/_SBo/' -e "/INSTALLED/d;/POTENTIAL/d"
conky:
  Installed version:  conky-1.9.0-x86_64-1nk
  Repo version:  conky-1.10.5-x86_64-1_SBo
deadbeef:
  Installed version:  deadbeef-0.7.2-x86_64-1nk
  Repo version:  deadbeef-0.6.2-x86_64-1_SBo
```

* заменим строчку начинающуюся на "` INSTALL( FILES ${CR3_CHANGELOG} `" с "` share/doc/cr3 `" на "` doc/${pkgname}-${pkgver} `" в файле `./cr3qt/CMakeLists.txt`
```
$ sed -i "/^INSTALL( FILES \${CR3_CHANGELOG}/s|share/doc/cr3|doc/${pkgname}-${pkgver}|" ./cr3qt/CMakeLists.txt
```
  * здесь стоит обратить внимание на `"двойные_кавычки"` и `"\$переменную"` . Еще пример, аналогично:
```
sed \
 -e "/^Exec=/s|=/opt/XnView/xnview|=/opt/XnView/xnview-$VERSION|" \
 -e "/^TryExec=/s|=/opt/XnView/xnview|=/opt/XnView/xnview-$VERSION|" \
 -e "/^Name=/s|=XnView Multi Platform|=XnView Multi Platform $VERSION|" \
 -e "/^GenericName=/s|=XnViewMP|=XnViewMP-$VERSION|" \
 -i $PKG/opt/XnView/XnView-$VERSION.desktop
```

* Выведем из содержимого файла только первую строчку (аналог `| head -1`) :
```
$ cat /opt/XnView/WhatsNew.txt | sed q
```

* удалим первую строчку и символы за и вместе со скобками `*(...)*` :
```
$ wget -qO- https://raw.githubusercontent.com/linuxmint/mint-x-icons/master/debian/changelog | head -1
mint-x-icons (1.4.2) sonya; urgency=medium

$ wget -qO- https://raw.githubusercontent.com/linuxmint/mint-x-icons/master/debian/changelog | head -1 | sed -e 's|.*(||' -e 's|).*||' 
1.4.2
```

* Удалим символы до и после кавычек " :
```
$ cat genesisplus-gx.git/libretro/libretro.c |grep library_version
   info->library_version = "v1.7.4" GIT_VERSION;
$ cat genesisplus-gx.git/libretro/libretro.c |grep library_version |sed -e 's|.*"\([^"]*\)".*|\1|'
v1.7.4
```
