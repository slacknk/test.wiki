## Настройка часов BIOS
выбираем свой часовой пояс и как у нас настроены системные часы (или будут настроены): 
* `# timeconfig`

Допустим у нас часы системные настроены на локальное время (не по UTC), получим точное время с одного из серверов 
* `# ntpdate pool.ntp.org`

Дальше уже выставляем в системное время из ntp (ntp-демон не запущен)
```
     --localtime      the hardware clock is kept in local time
 -s, --hctosys        set the system time from the hardware clock
 -w, --systohc        set the hardware clock from the current system time
```

Дальше уже выставляем в системное время из ntp (ntp-демон не запущен):
* `# hwclock -w`, проверяем:
```
# date && hwclock && hwclock --localtime
Чт янв 14 07:11:42 MSK 2021
Чт 14 янв 2021 07:11:43  .356687 seconds
Чт 14 янв 2021 04:11:43  .997234 seconds
```

### DualBoot
BIOS - UTC ; Windows и Linux - вашего региона

Выставить в BIOS время по UTC удобное решение и подходит для большинства дистрибутивов. Но вот если у Вас на компьютере есть еще Windows, могут быть проблемы. Так например в Windows 7 Вы можете задать время по UTC и оно будет отображаться, но вот если Вам это надоест и Вы постоянно путаетесь какое же сейчас время поглядывая на область рядом с треем наверное и скорее всего Вы предпочтете поставить локальное, но тут незадача, если в Windows (7) задать это самое локальное время оно и в BIOS его выставит. Решение нашлось: 
* [UTC in Windows](https://wiki.archlinux.org/index.php/time#UTC_in_Windows)

В Windows запускаем cmd от администратора и пишем команду:
```
reg add "HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /d 1 /t REG_DWORD /f
```
Перезагружаемся (навсякий) и только потом выставляем локальное время, дальше уже перезагружаемся и заходим в настройки BIOS и проверяем то что время так и осталось по UTC. Там же в ссылке на статью есть информация и про [UTC в Ubuntu](https://wiki.archlinux.org/index.php/time#UTC_in_Ubuntu), к примеру на LinuxMint-17 смотрите данную строчку в `/etc/default/rcS`:
```
# assume that the BIOS clock is set to UTC time (recommended)
UTC=yes
```
