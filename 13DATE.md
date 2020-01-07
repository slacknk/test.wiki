## Настройка часов BIOS

выбираем свой часовой пояс и как у нас настроены системные часы (или будут настроены): 
```
# timeconfig
```

Допустим у нас часы системные настроены на локальное время (не по UTC), получим точное время с одного из серверов ntp и пропишем его в "BIOS-часах":
```
# ntpdate pool.ntp.org
# hwclock -w
```
проверяем:
```
# date
# hwclock
```

***
* [How To Sync Your System Time to Hardware Clock Consistently](http://docs.slackware.com/howtos:hardware:syncing_hardware_clock_and_system_local_time)
