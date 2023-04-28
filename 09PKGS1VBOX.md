# VirtualBox
Если необходимо, чтобы VirtualBox был в системе, то самый правильный способ - это собрать пакет и установить его. Еще есть готовый вариант .run-файл от Sun/Orcale, но обо всем этом ниже.



## Установка
### SBo / SlackBuilds Repository
Чтобы у вас в системе был Vbox, собираем вот эти пакеты: virtualbox и virtualbox-kernel из [SBo](http://slackbuilds.org/result/?search=virtualbox&sv=14.1) перед сборкой может потребоваться acpica или его сборка с установкой, если нет его в системе. 
```
# sbopkg -i "acpica virtualbox-kernel virtualbox virtualbox-extension-pack"
```

* Создаем группу и добавляем в него пользователя:
```
# groupadd -g 215 vboxusers
# usermod -a -G vboxusers ИмяПользователя
```

* (Пере)запустим сервис: `# /etc/rc.d/rc.vboxdrv restart`

> С запуском сервиса при старте системы возможны проблемы: [ссылка на форум slackware.su](http://slackware.su/forum/index.php/topic,146.msg703.html?PHPSESSID=mbclcp436horg7f8uo7u12f936#msg703). Более подробнее: [README.SLACKWARE](http://slackbuilds.org/slackbuilds/14.1/system/virtualbox/README.SLACKWARE) для virtualbox на SBo. Так что, чтобы происходил автозапуск, если не запускается, прописываем в rc.local и rc.local_shutdown - `/etc/rc.d/rc.vboxdrv start` и `/etc/rc.d/rc.vboxdrv stop` , соответственно. Перезапускаемся. Oтмечу что у меня проблем не было (14.1 и 14.1_current) так что будьте внимательны.


### VirtualBox binaries
Другой вариант установки, в принципе все прекрасно ставится и работает , но возможны проблемы с совместимостью qt-текущей версией в Вашей системе: [Qt themes are not applied](https://www.virtualbox.org/ticket/6830), да и в обще как-то неправильно запускать что-то вида "съешь-выпей-меня.run", если не боитесь (и знайте я не рекомендую) приступим:
* Скачиваем: [VirtualBox for Linux hosts](https://www.virtualbox.org/wiki/Downloads) - All distributions  i386|AMD64 
* Устанавливаем: `# sh VirtualBox-ВЕРСИЯ.run`

###### VirtualBox binaries: удаление
```
 # sh VirtualBox-ВЕРСИЯ.run --noexec --keep
 # cd install
 # sh uninstall.sh
```
Здесь же, в этом вариант добавление в группу так же необходимо и для обнаружения usb-устройств установка через VirtualBox - Extension Pack на странице загрузки файл для загрузки доступен.



## VirtualBox Guest Additions
Если в VirtualBox у вас Slackware и необходимы различные дополнения для, н-р, изменения экрана виртуалки и монтирования устройств -  в самой виртуалке делаем:

### Установка
#####  Установка через сборку пакета (SBo / 14.1_current):

    # useradd -u 215 -d /var/run/vboxadd -g 1 -s /bin/sh vboxadd
    # sbopkg -Bi "virtualbox-kernel-addons virtualbox-addons"

> Предупреждаю, могут еще какие-то потребоваться действия с Вашей стороны, описанные в README.SLACKWARE на SBo. В первую очередь я про команду: `/etc/rc.d/rc.vboxadd start`, но мне лично ничего подобного не пришлось делать, просто перезапустил виртуалку со slackware.

#####  Установка через `/etc/init.d/vboxadd setup` :
* [/mnt/cdrom/VBoxLinux*](https://www.linux.org.ru/forum/general/11562454#comment-12647874)

##### Установка через run.sh-файл: 
* [Virtualbox need kernel-sources](http://www.slackel.gr/slackelmulti/xoops20171/htdocs/modules/newbb/viewtopic.php?post_id=1011&topic_id=304&forum=4&lang=english)


### Ubuntu / LinuxMint
**Ubuntu-16.04** (проверялось на xubuntu):
* В меню "Дополнительные драйвера" высвечивается пункт с выбором драйверов "VirtualBox", по которому, если мы кликнем, поставятся пакеты "virtualbox-guest-x11" и т.д. Но, как оказалось, данного действия недостаточно. По этому ставим так,
```
$ sudo apt install virtualbox-guest-dkms virtualbox-guest-x11 virtualbox-guest-utils 
```

### Arch / Manjaro
**Manjaro-15.12-KDE** (Live): 
* `virtualbox-guest-modules` установлен и копирование-вставка текста, изменение размера экрана срабатывает,
* установлены следующие пакеты:
```
$ pacman -Qs virtualbox
warning: database file for 'community' does not exist
local/linux41-virtualbox-guest-modules 5.0.12-1 (linux41-extramodules)
    Guest kernel modules for VirtualBox
local/virtualbox-guest-utils 5.0.12-0.1
    VirtualBox Guest userspace utilities
```

### Windows
**Win7** [64] (virtualbox-5.0.40):
* Меню VBox - Устройства - Подключить образ диска Дополнений гостевой ОС...
* Пуск - (Мой) Компьютер - дв.клик по Virtual Guest Additions - Ok-Install


## Advanced storage configuration
Установка дистрибутива на раздел через VBox - Само-собой устанавливаем VirtualBox в систему, а далее уже от root'а!
```
# VBoxManage internalcommands createrawvmdk -filename /Полный/путь/куда/сохраним/файл/диска/sdX.vmdk -rawdisk /dev/sdX
```
и опять, от root'а запускаем VBox, создаем виртуалку и добавляем получившийся файл в качестве жесткого диска

### Доп.информация:
* [Advanced storage configuration - Access to entire physical hard disk](https://www.virtualbox.org/manual/ch09.html#idm8269) - virtualbox.org/manual
* [Установка Ubuntu на реальный жёсткий диск через VirtualBox](https://habrahabr.ru/post/126658/) - Хабрахабр


## Проброс портов
Данное правило может понадобиться (к примеру), если вы подняли в Гостевой-ОС, скажем, веб-сервер на Apache и хотите через основную систему "достучаться" до этого сервера через Основную-ОС. Здесь ниже описан способ, который точно работает, такие тонкости, как поднятие веб-сервера само-собой затронуто не будет для этого целесообразно в соответствующем разделе подобное описать бы, так что все что касается VBox в Slackware, поехали:
> slackware64-14.2 + virtualbox-5.0.40-x86_64

1. В настройках Гостевой-ОС: Сеть - Адаптер 1 - Вкл.сетевой адаптер: NAT
1. Slackware установлена в VBox, сеть через DHCP, Apache поднят в ней
1. Смотрим IP через `# ip a`, он-то нам и понадобится
1. Выключаем Гостевую систему и переходим в настройки VBox для этой Гостевой-ОС
1. Сеть - Адаптер 1: Дополнительно - Проброс портов - Добавить новое правило
1. В принципе все, пусть ниже будет приведен рабочий пример:
```
Имя: Rule 1
Протокол: TCP
Адрес и Порт хоста: 127.0.0.1:8080
Адрес и Порт гостя: 10.0.2.15:80
```
и на этом все, если исходить из примера выше: 
1. запускаем гостевую систему, запускаем веб-сервер в ней
1. в основной систему можем запустить браузер и в адресной строке вбиваем
* http://localhost:8080 и должна открыться страница из веб-сервера, который у нас запущен в гостевой

##### Ссылки / Дополнительная информация:
* The Future Group: [Setting up a NAT network in VirtualBox 5](https://www.the-future-group.com/2016/09/setting-up-a-nat-network-virtualbox-5/)
* Библиотека сайта rus-linux.net: [Настройка сети в VirtualBox](http://rus-linux.net/MyLDP/vm/VirtualBox-networking.html)
* Инструкции на Losst: [Настройка сети VirtualBox](https://losst.ru/nastrojka-seti-virtualbox) - про NAT
* ещё информация для понимания что такое NAT и как оно работает:
  * [wikipedia.org/Network_address_translation](https://en.wikipedia.org/wiki/Network_address_translation)
  * [freebsd.org/network-communication](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/network-communication.html)
  * [openbsd.org/nat](www.openbsd.org/faq/pf/nat.html)
