## Оборудование и Slackware
##### списки совместимого оборудования под Linux в частности
* Список от [SuSE](http://en.opensuse.org/Hardware)
* Список от [RHEL/CentOS](https://hardware.redhat.com/)
  * Каталог совместимых [ноутбуков](http://www.linux-on-laptops.com/) 
  * Каталог совместимых [принтеров](http://www.openprinting.org/printers) 
  * Каталог совместимых [звуковых карт](http://www.alsa-project.org/main/index.php/Matrix:Main)


### Видео: NVidia-Optimus (Intel+NVidia)
* [SlackBuilds](https://github.com/WhiteWolf1776/Bumblebee-SlackBuilds) for Bumblebee and related dependencies
* http://docs.slackware.com/howtos:hardware:nvidia_optimus


### WiFi: 

#### Atheros AR9485 Wireless Network Adapter
```
# lspci -k
...
02:00.0 Network controller: Qualcomm Atheros AR9485 Wireless Network Adapter (rev 01)
	Subsystem: Dell Device 0209
	Kernel driver in use: ath9k
```
Завелось "из коробки". Проверено на slackware-14.1, debian-7, ubuntu-12.04/13.10/14.04. В общем, данный адаптер считается одним из самых беспроблемных

#### Broadcom (BCM)
С этим WiFi известная проблемма и практически на всех дистрибутивах, но в то же время в slackware, как и на всех прочих есть решения, а именно:
1. Драйвер на уровне ядра , в 14.2 точно работает и проверялось с BCM4313, огонек на ноутбуке не работает и замечены были временами пропадания сети.
1. [broadcom-sta](https://slackbuilds.org/repository/14.1/network/broadcom-sta/), драйвер этот ставите, blacklist сам заполняется (/etc/modprobe.d/b43_blacklist.conf), огонек горит корректно, но были замечены пропадания сети, хоть и NM информирует что все есть.
1. [broadcom-wl](https://slackbuilds.org/repository/14.1/network/b43-firmware/) (или b43-firmware), огонек не горит правильно, но это последний модуль на котором остановился, особо сильных глюков с сетью замечено не было, рекомендую.


### Звук: ALSA
По-умолчанию в Slackware (14.1) для ввода/вывода звука используется ALSA. Далее про основные команды для настройки:
* `alsamixer` - настройка уровня громкости и прочее 
* `alsactl init` - автоопрделение карточки
* `alsactl store` - cохранение настроек, что бы они после перезагрузки системы были сохранены
* `amixer set Capture nocap` - выключение микрофона


#### PulseAudio
[PulseAudio](https://wiki.archlinux.org/index.php/PulseAudio_(%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)) [ArchWiki]

* Просто запуск: `start-pulseaudio-x11`
* Установим звук на 100%: `/usr/bin/pactl set-sink-volume 0 100%`
* Выключим микрофон:  `/usr/bin/pactl set-source-mute 1 1`
* Аналогично, что бы качелек не было в pavucontrol уровня вибраций, изменения громкости:
  * `/usr/bin/pactl set-source-mute 1 1`

##### WM
Запуск в WM: `pulseaudio --start && pulseaudio --kill && pulseaudio --start`
* совет по запуску в WM именно такой, потому если не так, как было замечено, alsa-какой-нибудь плеер если не умеет программно звук крутить и не умеет PA, он крутит системный звук и это нигде не отображается (проверенно в Ob без PyXDG).

Если в отдельных X-приложениях нет звука, обратимся к `/usr/bin/start-pulseaudio-x11` и там строчка:
* `/usr/bin/pactl load-module module-x11-publish "display=$DISPLAY" > /dev/null`
* замечено, если `tor-browser_9.0.10` запускать в WM - нет звука, добавьте строчку 
* `/usr/bin/pactl load-module module-x11-publish "display=$DISPLAY" &` и звук в tor-browser будет


##### Client-Server
Допустим у нас имеется ПК-1 с pulseaudio и колонками (server), и ПК-2 без колонок (client), но с pulse - сделаем что бы звук выводился из ПК-2 через ПК-2.

* Server: cделаем на ПК на котором колонки
  * `$ pacmd list-modules |grep -A6 module-native-protocol-tcp`
  * если ничего не покажет, то тогда только
    * `$ pactl load-module module-native-protocol-tcp auth-anonymous=true`
* Client: и ПК на котором нет колонок в 
  * `~/.config/pulse/client.conf` или `/etc/pulse/client.conf` - прописываем:
    * `default-server = _Local_IP_`

и звук тут же перебросится, забавно что если процесс запущен, скажем DE каким-нибудь ничего перезапускать не надо, никакой демон запускать также не надо


##### Skype
В последних версиях Skype работает через pulse (pulseaudio). По поводу pulse в skype AlienBOB отписался в своем блоге: 
* [Skype drops support for ALSA](http://alien.slackbook.org/blog/skype-drops-support-for-alsa/) - [перевод](http://slackware.su/forum/index.php?topic=1471.0).

Найти же pulseaudio [14.1], как и skype можно в готовом виде в различных репозиториях или собрать через SBo. Но есть и другое решение, если неохота возиться с установкой и настройкой этого сервиса: 
* поставить apulse (из репозиториев или через sbopkg)
* и запустить skype: `apulse skype`


### Принтеры
Настройка и определение принтеров происходит через CUPS. Запустим сервис:

    # chmod +x /etc/rc.d/rc.cups
    # /etc/rc.d/rc.cups restart

и в браузере перейдите к настройкам CUPS: 
* [http://localhost:631/](http://localhost:631/)

Если не нравится способ через веб-браузер, то есть утилитла для подключения и настройки принтеров:

    system-config-printer

##### Samsung

Если есть проблемы с подключение принтеров от этой фирмы не торопитесь обновлять самостоятельно CUPS, попробуйте воспользоваться следующим решением:

* CUPS printer drivers for SPL: [SpliX](http://splix.sourceforge.net)

Данный пакет найти можно в репозиториях salix (в 14.1 есть точно) или самостоятельно собрать из [SBo](http://slackbuilds.org/result/?search=splix&sv=)
