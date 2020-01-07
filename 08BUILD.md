## Сборка из исходников
> Как собрать пакет?

#### SlackBuilds
* Другой способ и один первых - это написать самому SlackBuild, скрипт для сборки slack-пакета - [SlackBuild scripts](http://docs.slackware.com/slackware:slackbuild_scripts). Таким способом собираются пакеты в основной системе, можно залезть в /source и посмотреть примеры, н-р: [bash](http://mirror.yandex.ru/slackware/slackware-current/source/a/bash/).
* С помощью утилиты '''makepkg''', где-то так:
```
user@linux:~$ cd /usr/src/program-name
user@linux:/usr/src/program_name$ ./configure
user@linux:/usr/src/program_name$ make
user@linux:/usr/src/program_name$ su
root@linux:/usr/src/program_name# make install DESTDIR=/tmp/program-name
root@linux:/usr/src/program_name# cd /tmp/program-name
root@linux:/tmp/program_name# makepkg ../program-name-ver-arch-build.txz
root@linux:/tmp/program_name# cd ..
root@linux:/tmp/program_name# installpkg program-name-ver-arch-build.txz
root@linux:/tmp/program_name# cd && rm -R /tmp/program-name
```

#### sbopkg
Для '''сборки''' пакетов из исходников есть [sbopkg](http://sbopkg.org/), при помощи этой утилитлы собираются пакеты из репозитория для SlackBuild'ов: [SBo](https://slackbuilds.org), но учтите, если есть SlackBuild в этом репе только тогда само-собой можно собрать.

***

*  Для '''сборки''' еще есть [slapt-src](http://software.jaos.org/). К slapt-src есть программа с графическим интерфейсом - [slapt-src](http://www.salixos.org/wiki/index.php/Sourcery).
* Если ничего из вышеперечисленного не нравится, используйте [src2pkg](http://src2pkg.net/).

***

### Где найти готовые SlackBuild'ы для сборки пакетов?

* Множество готовых SlackBuild'ов лежат на [SBo](http://www.slackbuilds.org) , с их помощью можно легко и просто собрать программу с нужными опциями, достаточно лишь положить в ту же директорию архив с исходниками и запустить скрипт или поставить sbopkg и через него не только ставить пакеты, но даже обновляться.

* В большинстве случаев в самих собранных пакетах сборщики кладут SlackBuild'ы в пакет, открыв его в своем любимом архиваторе, найти можно в usr/doc/$PRGNAM-$VERSION. Те, кто не боятся проблем, могут использовать Slackbuild'ы из [Slackware-Current](http://www.slackware.com/changelog/current.php?cpu=i386) - текущее состояние разработки дистрибутива.

* Так же, в практически во всех репозиториях (которые были приведены выше) можно найти эти билды. Лежать они могут в том месте, где и сам пакет или в каталоге с названием src или source. Вот, как это реализовано у самого дистрибутива slackware в качестве примера [MPlayer](http://mirrors.slackware.com/slackware/slackware-current/source/xap/MPlayer/)
 * Стоит отметить, если Вы будете искать SlackBuild'ы у Salix , то скорей всего Вы их не найдете, т.к. там используется [SLKBUILD](http://docs.salixos.org/wiki/Building_packages_with_slkbuild) , ничего страшного нет пакеты все равно совместимы, просто скрипт/системы сборки у них такой/ва и это все равно не должно Вам мешать подсмотреть ключи, операции над исходниками во время сборки, если есть необходимость при написании SlackBuild'а.

* Плюс еще несколько дополнительных репозиториев:
 * [Alien's SlackBuilds](http://www.slackware.com/~alien/slackbuilds/) содержит пакеты и билды, собранные при помощи них
 * [PhantomX](https://github.com/PhantomX/slackbuilds) , a collection of personal SlackBuilds
 * [Willysr](https://github.com/willysr/SlackHacks/tree/master/SlackBuilds) repositories SlackBuilds
