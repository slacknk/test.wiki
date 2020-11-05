# PCManFM: Установка
В большинстве дистрибутивов данный FM найти в репозиториях можно. Если затруднения есть, что и как ставить то вот примерный список основных пакетов как примерно поставить и тык что бы applications-приложения (`menu://applications/`) были, устанавливаем пакеты по примерно следующим именам: `pcmanfm libfm libfm-extra menu-cache lxmenu-data`

## Slackware
* Slackware-14.1 / SBo: `# sbopkg -Bki "lxmenu-data libfm-extra menu-cache libfm pcmanfm"`
* Salix-14.1: `# spi -i "pcmanfm libfm libfm-extra menu-cache lxmenu-data"`
* DeepStyle / SlackBoost: так же PCManFM найти можно и в репозиториях [deepstyle](http://deepstyle.org.ua/)

### slackpkg+
если препочитаете последний репозиторий (slackboost-14.1), пользуетесь slackpkg+ и не хотите что бы из другого репозитория ставились пакеты относящиеся к pcmanfm, то в `/etc/slackpkg/slackpkgplus.conf` пропишите:
```
MIRRORPLUS['deepstyle']=ftp://download.deepstyle.org.ua/pub/slackware/slackboost-14.1/slackboost/
PKGS_PRIORITY=( deepstyle:pcmanfm deepstyle:libfm deepstyle:libfm-extra deepstyle:menu-cache deepstyle:lxmenu-data )
```
обновите список репозиториев и установите:
```
# slackpkg update gpg && slackpkg update` 
# slackpkg install "pcmanfm libfm libfm-extra menu-cache lxmenu-data"
```
Чтобы действия были по ПКМ, нужно собрать [libfm с поддержкой vala](http://slackbuilds.org/repository/14.1/libraries/libfm/):
```
# Enable custom actions if we have vala available
if [ -h /usr/bin/vapigen ]; then actions=""; else actions="--disable-actions"; fi
```
Если уже собрали pcmanfm со всеми зависимостями, ничего страшного, достаточно собрать vala и установив его пересобрать libfm
```
# sbopkg -i "vala libfm"
```
На всякий случай рекомендую все же пересобрать программу полностью, мало ли. Итак, в итоге сборка pcmanfm с зависимостями в slackware будет иметь вид:
* `# sbopkg -i "vala lxmenu-data libfm-extra menu-cache libfm pcmanfm"`
Кстати, в DeepStyle собрано с данной поддержкой, от вас требуется только поставить из соответствующего репозитория
* `# slackpkg install lxmenu-data libfm-extra-1 menu-cache libfm-1 pcmanfm-1`

## Ubuntu-14.04 / LinuxMint-17
что бы в ubuntu/mint установить pcmanfm и работали actions и applications , делаем:
```
# aptitude install pcmanfm libfm-modules
```
Если `menu://applications/` появилось, но нет иконок приложений, можно перезапустить попробовать систему, но если неохота перезапускать, то попробуйте вот так запустить:
```
XDG_MENU_PREFIX="lxde-" pcmanfm menu://applications/
```
Если же после презапуска системы, все равно приходится pcmanfm пускать командой выше, что бы были иконки, то если обратиться к ArchWiKi - [PCManFM - No "Applications"](https://wiki.archlinux.org/index.php/PCManFM#No_.22Applications.22), там советуют в ~/.xinitrc прописать:
```
export XDG_MENU_PREFIX="lxde-"
```
##### lubuntu-dev (Daily builds for Lubuntu)
Последняя версия pcmanfm для ubuntu может быть найдена в следующем репозитории: 
 * [https://launchpad.net/~lubuntu-dev](https://launchpad.net/~lubuntu-dev/+archive/ubuntu/lubuntu-daily/+index?batch=75&direction=backwards&start=225), как его добавить:
```
add-apt-repository -y ppa:lubuntu-dev/lubuntu-daily
apt-get update
```
