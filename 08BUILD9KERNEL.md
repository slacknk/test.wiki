# Building the Slackware kernel package
Исходники ядра и файлы для сборки в репозитории находятся в source/k/ и в testing/source может быть найден config-файл для сборки ядра невключенного в дистрибутив.
* 14.2: [source/k/](http://slackware.osuosl.org/slackware-14.2/source/k/): 4.4.14 + [testing/source/](http://slackware.osuosl.org/slackware-14.2/testing/source/): 4.6-configs
* 14.1: [source/k/](http://slackware.osuosl.org/slackware-14.1/source/k/): 3.10.17 + [testing/source/](http://slackware.osuosl.org/slackware-14.1/testing/source/): 3.4.66 и 3.12-config-testing

Если так уж случилось и при Вашем конфигурации железа Вы ловите kernel panic, в первую очередь стоит попробовать собрать другое ядро, например, в 14.2, собрать 4.6 по конфигами из testing/source/. 

### Пакеты относящиеся к ядру [в 14.2(_32-smp)]
```
kernel-huge-smp-4.4.14_smp-i686-1
kernel-generic-smp-4.4.14_smp-i686-1
kernel-modules-smp-4.4.14_smp-i686-1
kernel-headers-4.4.14_smp-x86-1
kernel-source-4.4.14_smp-noarch-1
kernel-firmware-20160628git-noarch-1
```

#### Описание
* SMP - "Symmetric multiprocessing", or multiple CPU/core support, т.е. поддержка многоядерных процессоров в 32. Ядро в Slackware поддерживает SMP. Неисключено что эти ядра могут подойти и для машин с одним процессором, если смогут на них работать. Если используете SMP (kernel-huge-smp) и делали полную установку Slackware неSMP-пакеты (kernel-huge) ядра можете и удалить:
  * `# removepkg kernel-huge kernel-generic kernel-modules`

* пакет kernel-firmware - это прошивки, заливаемые драйверами в устройства. Они от производителей устройств, хоть и имеет в названии приписку kernel-, при сборке своего ядра, его пересобирать не надо и желательно держать свежим, в принципе, те которые Патрик собирает и выкладывает должно хватить. Когда-то давно не было отдельных пакетов с firmware, они шли с ядром.

* kernel-generic -- обычное -- ядро, которое предназначено для эксплуатации системы. Здесь вкомпилировано в само ядро (=y) как можно меньше, всё, что возможно, собрано модулями (=m), по сути аналог "make allmodconfig". С этим конфигом собираются ядро (kernel-generic) и модули (kernel-modules). В это ядро не вкомпилировано ни одного драйвера ФС, поэтому без initrd с драйверами оно смонтировать корень не сможет, будет kernel panic.

* kernel-huge -- огромное -- ядро, которое предназначено для установки системы и поэтому должно знать как можно больше контроллеров, к которым могут быть подключены носители будущей целевой системы, поэтому вкомпилировано (=y) как можно больше драйверов такого оборудования. Одного kernel-huge без kernel-modules недосточно, не настолько оно огромное. В него вшиты по максимуму драйвера устройств хранения данных на носителях и, собственно все. Как установочно-ремонтное ядро это отличный вариант, как основное — условно хороший.

* kernel-headers - это заголовочные файлы ядра, с которыми была собрана glibc. Их замнять не надо, если не пересобираете glibc. kernel-headers должны быть теми, с которыми собрана glibc. Если не пересобираете glibc -- не трогайте kernel-headers! См. Пакет [Slackware kernel-headers](http://docs.slackware.com/ru:howtos:slackware_admin:kernelbuilding#%D0%BF%D0%B0%D0%BA%D0%B5%D1%82_slackware_kernel-headers), [Slackware kernel-headers package](http://docs.slackware.com/start?id=howtos:slackware_admin:kernelbuilding#slackware_kernel-headers_package). По сути kernel-headers такой пакет, который только Патрик поднимает (как и все остальное), а уж как он его поддерживает это его дело и лучше не трогать, если не хочется с glibc возиться.

* kernel-source - это подготовленные исходники ядра для /usr/src/linux-версия/


##### Основные пакеты
* kernel-huge
* kernel-generic
* kernel-modules
* kernel-source
* kernel-headers

##### По файлам, получаемых после установки
* `boot/vmlinuz` — это симлинк на файл последнего установленного ядра (install/doinst.sh ставит его на установленный из пакета файл ядра). Переставить с -generic- на huge-smp-4.4.14-smp и в обще установить huge - просто (только не забыть после установки позвать lilo).

* `/usr/share/mkinitrd/mkinitrd_command_generator.sh` - скрипт для обновления initrd. Тот, кто использует -generic- ядро запускает его всегда при/после обновления ядра, иначе не будет модуля для корневой ФС и будет kernel-panic при загрузке при новом ядре. 
```
# /usr/share/mkinitrd/mkinitrd_command_generator.sh -r -k ВЕРСИЯ_ядра | bash
```


### Доп.информация
* slackware.ru/forum: [Вопрос по сборке ядра](http://www.slackware.ru/forum/viewtopic.php?f=44&t=2025#p13625) + [Как собрать ядро в пакет txz?](http://www.slackware.ru/forum/viewtopic.php?f=28&t=782)
* slackware.ru/wiki: [Компиляция ядра Linux](http://www.slackware.ru/wiki/Kernel)
* [Сборка ядра Linux из исходного кода](https://docs.slackware.com/start?id=ru:howtos:slackware_admin:kernelbuilding) на docs.slackware.com, отдельно:
  * Про [Пакет Slackware kernel-headers, и Как связаны пакеты kernel-headers и glibc?](http://docs.slackware.com/start?id=ru:howtos:slackware_admin:kernelbuilding#%D0%BF%D0%B0%D0%BA%D0%B5%D1%82_slackware_kernel-headers)
* [Памятка по сборке ядра Linux из исходного кода (10 августа 2016)](https://eax.me/linux-kernel-build/) - eax.me: Записки программиста

