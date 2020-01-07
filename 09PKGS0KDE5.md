## KDE 5
* Frameworks, Plasma and Applications

В 14.1 и 14.2 - KDE 4 версии, KDE 5 можно найти в репозитории AlienBOB'а и там же Скрипты и SlackBuild'ы для самостоятельной компиляции 5-ых, если хотите. Пользуюсь уже собранным пакетами - все прекрасно работает (14.1_current).

* http://alien.slackbook.org/ktown/

Выбираем версию slackware там, допустим current, открываем и проходим в репозиторий, каталог 5 или testing
```
$ rsync rsync://bear.alienbase.nl/mirrors/alien-kde/current/ -l
...
drwxr-xr-x          4,096 2014/11/11 01:10:44 .
lrwxrwxrwx              6 2014/11/11 01:10:44 latest -> 4.14.3
lrwxrwxrwx              1 2014/09/12 15:47:45 testing -> 5
drwxr-xr-x          4,096 2015/04/27 23:42:18 4.14.3
drwxr-xr-x          4,096 2016/03/14 11:58:45 5
```
И в общем-то, ничего трудного, открыв каталог с 5-KDE, там есть README и его изучаем (англ.яз.), там все расписано, как поставить и какие компоненты удалить. Цитировать не буду т.к. со временем наверняка могло что-то измениться.

#### slackpkg+
Но расскажу, что прописал для slackpkg+ что бы компоненты, установленные с данного репа не удалились при обновлении самой slackware-14.1_current. 

Выхожу из KDE и (для удобства) захожу в кокой-нибудь WM, н-р: fluxbox. По попрядку:

1. `# xwmconfig` - выбираю fluxbox и Ok
1. Выхожу из KDE
1. Переключаюсь на tty1-6 (ctrl+alt+1..6)
1. Вырубаю полностью X'ы: `# init 3`
1. `#startx`

Итак, на данный момент (13-апр-2016) в README сказано:
```
If you have Slackware-current's default KDE 4.14.3 installed:
  # removepkg /var/log/packages/*-4.14.3-*
  # removepkg libkscreen
  # removepkg kscreen
  # removepkg kactivities
  # removepkg kde-workspace
  # removepkg libmm-qt
  # removepkg libnm-qt
  # removepkg plasma-nm
  # removepkg polkit-kde-agent-1
  # removepkg polkit-kde-kcmodules-1
  # removepkg kdeconnect-kde
  ..or instead of the above, simply '# slackpkg remove kde' and de-select
  the packages you want to keep (libktorrent, calligra, skanlite etc).
```
я все это проделал, но для slackpkg+ прописал, что бы при обновлениях не было досады:

###### /etc/slackpkg/slackpkgplus.conf
```
REPOPLUS=( \
	slackpkgplus \
	alien_ktown 
...
)
```
```
PKGS_PRIORITY=( alien_ktown )
MIRRORPLUS['alien_ktown']=http://bear.alienbase.nl/mirrors/alien-kde/current/testing/x86_64/
```

###### /etc/slackpkg/blacklist
```
# kde4
kde-l10n
4.14.3
libkscreen
kscreen
kactivities
kde-workspace
libmm-qt
libnm-qt
plasma-nm
polkit-kde-agent-1
polkit-kde-kcmodules-1
kdeconnect-kde

# calligra-l10n
calligra-l10n-bs
calligra-l10n-ca
calligra-l10n-ca@valencia
calligra-l10n-cs
calligra-l10n-da
calligra-l10n-de
calligra-l10n-el
calligra-l10n-en_GB
calligra-l10n-es
calligra-l10n-et
calligra-l10n-fi
calligra-l10n-fr
calligra-l10n-gl
calligra-l10n-hu
calligra-l10n-it
calligra-l10n-ja
calligra-l10n-kk
calligra-l10n-nb
calligra-l10n-nl
calligra-l10n-pl
calligra-l10n-pt
calligra-l10n-pt_BR
calligra-l10n-sk
calligra-l10n-sv
calligra-l10n-tr
calligra-l10n-uk
calligra-l10n-zh_CN
calligra-l10n-zh_TW
```

Обновляем информацию о пакетах и саму систему
```
# slackpkg update
# slackpkg install slackware
# slackpkg upgrade-all
# slackpkg clean-system
```
Дальше уже загружаю реп себе на машину и обновляю пакеты
```
If you want only the 64-bit packages:
  # rsync -av --exclude=x86 rsync://alien.slackbook.org/alien/ktown/current/5 .
If you want only the 32-bit packages:
  # rsync -av --exclude=x86_64 rsync://alien.slackbook.org/alien/ktown/current/5 .
```
```# cd 5```
```
  On Slackware 32-bit:
  # upgradepkg --reinstall --install-new x86/deps/*.t?z
  # upgradepkg --reinstall --install-new x86/deps/telepathy/*.t?z
  # upgradepkg --reinstall --install-new x86/kde/*/*.t?z
  # upgradepkg --reinstall --install-new x86/kdei/kde-l10n-ru-*.t?z

  On Slackware 64-bit:
  # upgradepkg --reinstall --install-new x86_64/deps/*.t?z
  # upgradepkg --reinstall --install-new x86_64/deps/telepathy/*.t?z
  # upgradepkg --reinstall --install-new x86_64/kde/*/*.t?z
  # upgradepkg --reinstall --install-new x86_64/kdei/kde-l10n-ru-*.t?z
```

```
  # find /etc/ -name "*.new"
  # slackpkg new-config
```
