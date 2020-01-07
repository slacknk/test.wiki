## Оборудование и Slackware


### Видео: NVidia-Optimus (Intel+NVidia)
* [SlackBuilds](https://github.com/WhiteWolf1776/Bumblebee-SlackBuilds) for Bumblebee and related dependencies
* http://docs.slackware.com/howtos:hardware:nvidia_optimus


### WiFi: Broadcom (BCM)
С этим WiFi известная проблемма и практически на всех дистрибутивах, но в то же время в slackware, как и на всех прочих есть решения, а именно:

1. Дравер на уровне ядра , в 14.2 точно работает и проверялось с BCM4313, огонек на ноутбуке не работает и замечены были временами пропадания сети.
1. [broadcom-sta](https://slackbuilds.org/repository/14.1/network/broadcom-sta/), драйвер этот ставите, blacklist сам заполняется (/etc/modprobe.d/b43_blacklist.conf), огонек горит корректно, но были замечены пропадания сети, хоть и NM информирует что все есть.
1. [broadcom-wl](https://slackbuilds.org/repository/14.1/network/b43-firmware/) / b43-firmware, огонек не горит правильно, но это последний модуль на котором остановился, особо сильных глюков с сетью замечено не было, рекомендую.


### Звук: ALSA
По-умолчанию в Slackware (14.1) для ввода/вывода звука используется ALSA. Далее про основные команды для настройки:
* `alsamixer` - настройка уровня громкости и прочее 
* `alsactl init` - автоопрделение карточки
* `alsactl store` - cохранение настроек, что бы они после перезагрузки системы были сохранены

##### Skype
В последних версиях Skype работает через pulse (pulseaudio). По поводу pulse в skype AlienBOB отписался в своем блоге: 
* [Skype drops support for ALSA](http://alien.slackbook.org/blog/skype-drops-support-for-alsa/) - [перевод](http://slackware.su/forum/index.php?topic=1471.0).

Найти же pulse, как и skype можно в готовом виде в различных репозиториях или собрать через SBo. Но есть и другое решение, если неохота возиться с установкой и настройкой этого сервиса: 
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
