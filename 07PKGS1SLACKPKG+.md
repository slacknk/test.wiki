# slackpkg / slackpkg+
```
Slackpkg is a package manager for Slackware
 Slackpkg DOESN'T replace pkgtool. Actually, 
 Slackpkg uses pkgtool for all install|upgrade|remove functions.
```
```
Slackpkg+ is a plugin for slackpkg.
 It adds support for third-party repositories.
 You can install, upgrade and search from multiple repositories.
```
***
* Обновление ключей безопасности для пакетов из прописанных репозиториев
  * `# slackpkg update gpg`

* Обновление информации о пакетах и их текущих версиях
  * `# slackpkg update`

* Обновление информации о пакетах и их текущих версиях без учета GPG
  * `# slackpkg update -checkgpg=off`

* Установка пакетов из репозиториев
  * `# slackpkg install "ПАКЕТ1 ПАКЕТ2"`

* Установка ВСЕХ пакетов из репозитория с указанным именем в /etc/slackpkg/slackpkgplus.conf
  * `# slackpkg install ИМЯ_Репозитория`
  * Пример: `# slackpkg install slackware64`

* Установка-обновление пакета из конкретного репозитория
  * `# slackpkg upgrade salix:transmission`

* Обновление пакета
  * `# slackpkg upgrade slackpkg+`

***

### Поиск
    # slackpkg search ИМЯ_Пакета

`slackpkg search` в поле состояния показывает 3 варианта:

 * uninstalled — в системе пакет не установлен;
 * installed — в системе пакет указанной версии установлен;
 * upgrade — в системе установлен пакет другой версии.

***

Расскажу, как поставить Chromium из репозитория AlienBOB, еще у него там [SlackBuild](http://taper.alienbase.nl/mirrors/people/alien/slackbuilds/chromium/) для сборки есть, но проще готовый поставить, долго он компилится и время от времени обновлять, если обновление придет ([ChangeLog.txt](http://taper.alienbase.nl/mirrors/people/alien/sbrepos/ChangeLog.txt)).

* Ставим slackpkg+ и в `/etc/slackpkg/slackpkgplus.conf` прописываем что-то вида:
```
REPOPLUS=( slackpkgplus alien )
MIRRORPLUS['slackpkgplus']=http://slakfinder.org/slackpkg+/
MIRRORPLUS['alien']=http://taper.alienbase.nl/mirrors/people/alien/sbrepos/14.1/x86_64/
```
Еще в его репе flash для лисы (flashplayer-plugin) и хрома (chromium-pepperflash-plugin) есть.

* Обновляем информацию о пакетах и устанавливаем конкретные:
```
# slackpkg update gpg
# slackpkg update
# slackpkg install chromium chromium-pepperflash-plugin
```

### Обновление пакетов

Пусть у нас уже прописаны репы для нашей текущей системы и настроены slackpkg и slackpkg+, тогда что бы обновить систему:

    # slackpkg update

это в первую очередь, а дальше уже по моему отработанному и проверенному опыту:


##### релизная версия (н-р: 14.1)

    # slackpkg upgrade-all


##### current (testing)
* сначала:
 * slackware32: `# slackpkg install slackware `
 * slackware64: `# slackpkg install slackware64 `

* а потом уже:
```
# slackpkg upgrade-all
# slackpkg clean-system
```
***

###### Пояснения по slackpkg+

* slackpkg для действий с пакетами зовет installpkg, upgradepkg, removepkg.
* removepkg не удаляет файл, если он принадлежит какому-либо из установленных пакетов.

можно вместо `slackpkg install slackware` или `slackpkg install slackware64` делать `slackpkg install-new`. Разница в том, что «install-new» предложит то, что помечено «Added» в ChangeLog.txt, а «install slackware» предложит доустановить то, что не установлено из /slackware*/*. Неудобство такого подхода — наличие в списке полного фарша из KDEI.

Если установлены отдельные наборы, можно ставить новое только из них, например:

    # slackpkg install a ap l n x xap xfce

и затем уже 

    # slackpkg upgrade-all; slackpkg clean-system

Обратите внимание, что `slackpkg clean-system` делается в самом конце, т.к. с преждевременным clean-system можете в случае объединения пакетов (удаление старых, добавление новых) потерять модифицированные файлы из удаляемых пакетов на время до установки новых пакетов, а теперь представьте, что это библиотеки, без которых не работает upgrade-all — можно превратить систему в тыкву.
