# sbopkg
the slackbuilds.org package browser
```
# sbopkg --help
# man sbopkg
```
> `# sbopkg [OPTIONS] <packagename(s)>`
***


Сборка и установка пакета:
```
# sbopkg -i "ПАКЕТЫ"`
# sbopkg -Bki "ПАКЕТЫ"`
```

Сборка пакета с конкретными переменными (все это можно задать и в _sbopkg.conf_):
```
# ARCH="i686" PKGTYPE="txz" sbopkg -Bki "$1"
```

Сборка пакета с указанием конкретной ветки repository/branch откуда брать билд, может быть полезным, когда нужна старая версия программы:
```
# sbopkg -V 14.1 -i ПАКЕТ
```

Поиск билда в SBo для сборки:
```
# sbopkg -g ПАКЕТ
```


***
###### Пояснение по sbopkg:
 
> Пробуем собрать пакет "х", он не собирается, просит еще пару пакетов предварительно. И тогда я тупо просто качаю этот же пакет, но уже кем то собранный и ставлю. То само-собой возникнет вопрос: он должен работать?

Если через sbopkg пакет не собирается идем на страницу пакета на SBo и смотришь там что надо, давайте в качестве примера возьмем: libwww-perl , просто он не собирется  будет ошибка, идем на [страницу SBo](http://slackbuilds.org/repository/14.1/perl/libwww-perl/) и видим:
```
This requires: 
 perl-www-robotrules, perl-file-listing, perl-http-negotiate, 
 perl-http-cookies, perl-http-daemon, perl-net-http
```
значит сначала собираем все что requires , если с каким-то та же проблема со сборкой, то идем опять ,но уже на страницу того кто сейчас не собирается и смотрим, далее процесс повторяется, если так в кратце.

***

## Конфигурационные файлы
`# man sbopkg`

    /etc/sbopkg/sbopkg.conf
            Default system-wide file to specify configuration options.

    ~/.sbopkg.conf
            File to override system configuration options.

    /etc/sbopkg/renames.d/*.renames
            Files that list software in the SBo repositories  that  has  been  renamed.
            See  the  README-renames document in the sbopkg documentation directory for
            more information.

    /etc/sbopkg/repos.d/*.repo
            Files for various types of sbopkg repositories.  See the README-repos docu‐
            ment in the sbopkg documentation directory for more information.

#### Пример /root/.sbopkg
```
export ARCH="`uname -m`"
export PKGTYPE="txz" 

#TMP="/tmp/SBo"
#OUTPUT="/tmp/SBo-pkg"
#SRCDIR="/tmp/SBo-cache"

TMP="/tmp/SBo/_build"
TMPDIR="/tmp/SBo/_build"
SRCDIR="/tmp/SBo/_build"
OUTPUT="/tmp/SBo/_pkg"
QUEUEDIR="/tmp/SBo/_queues"
LOGFILE="/tmp/SBo/_queues/sbopkg-build.log"
REPO_ROOT="/home/ftp/slackmirror32/14.1_sbo/"


# https://slackbuilds.org/repository/14.1/desktop/tint2/
export TINT2CONF_BUILD=on

# https://slackbuilds.org/repository/14.1/system/conky/
export LUA=yes

# https://slackbuilds.org/repository/14.1/libraries/vte3/
# nproc / numjobs / numjobs="`nproc`" +1
x=$(cat /proc/cpuinfo | grep processor | wc -l)
[ -n "$x" ] && let "NUMJOBS=x+1" || NUMJOBS=2
```
* вначале не забудьте создать соответствующие каталоги: `mkdir -p /tmp/SBo/{_build,_queues,_pkg}/`

## Обновление уже собранных пакетов
Если появился в репозитории обновленный SlackBuild по версии ($VERSION) или билду ($BUILD):

* Sync the remote repository with the local mirror
```
# sbopkg -r
``` 

* Check for updates to installed packages
```
# sbopkg -c | tee /tmp/update.txt
```

* Установка-обновление пакетов из сформированного списка
```
# ( \
 . /etc/sbopkg/sbopkg.conf 	; \
 . /root/.sbopkg.conf 		; \
 grep -B1 'POTENTIAL UPDATE' /tmp/update.txt \
 | egrep -o '^[^: ]+' | grep -v '^--' \
 | egrep -vxf <(grep -v '^$\|^#' /etc/sbopkg/blacklist) \
 > $QUEUEDIR/update.sqf \
 ) && sbopkg -i update.sqf
```

* И проверим нет ли обновления самого sbopkg на http://www.sbopkg.org
 * если имеется, то пакет sbopkg скачается, Ваше дело потом только поставить его
```
# sbopkg -u
```

## Дополнительная информация
* slackware-ru: [Sbopkg - менеджер пакетов Slackware](http://www.slackware.ru/forum/viewtopic.php?t=348)
