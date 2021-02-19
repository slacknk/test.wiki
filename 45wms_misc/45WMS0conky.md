# conky (light-weight system monitor for X)
Conky - информативная утилита для мониторинга системы, лёгкая и удобная

[![](https://raw.githubusercontent.com/wiki/brndnmtthws/conky/configs/brenden/screenshot-thumb.png) ![](https://raw.githubusercontent.com/wiki/brndnmtthws/conky/configs/ke49/screenshot-thumb.png) ![](https://raw.githubusercontent.com/wiki/brndnmtthws/conky/configs/jc/screenshot-thumb.png)]((https://github.com/brndnmtthws/conky))

**Homepage**:
* https://sourceforge.net/projects/conky/
* http://conky.sourceforge.net/index.html

**Запуск**:
* Запуск с конфигом по умолчанию или же конфигом .conkyrc, который лежит в домашнем каталоге текущего пользователя:
  * `$ conky`, Если же хотите запустить по конкретному конфигу, то
    * `$ conky -c /путь/до/файла.conkyrc`

**conkyrc**:
* [Переменные](http://conky.sourceforge.net/variables.html) и [параметры](http://conky.sourceforge.net/config_settings.html) конфига | En
* [Основные параметры](http://help.ubuntu.ru/wiki/conky#%D0%BE%D1%81%D0%BD%D0%BE%D0%B2%D0%BD%D1%8B%D0%B5_%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B) | Ru

**conky configs and screenshots!**:
* http://conky.sourceforge.net/screenshots.html
* http://bbs.archlinux.org/viewtopic.php?id=39906&p=1
* http://crunchbanglinux.org/forums/topic/59/my-conky-config/
* http://forum.ubuntu.ru/index.php?topic=63273.0
* http://www.ifxgroup.net/conky.htm

## hddtemp
В Интернете можно найти не одно решение связанное с hddtemp для вывода температуры жеских дисков в conky
```
sudo apt-get install python-statgrab hddtemp curl lm-sensors conky-all
sudo chmod u+s /usr/sbin/hddtemp
```
замечание здесь и совет: не поступайте так никогда! В Интернете это распространенное решение, но можно же и по другому поступить, другими способами, наверно, способ, который всем подойдет, это через sudo реализовать:
```
$ hddtemp /dev/sdb
/dev/sdb: open: Отказано в доступе

$ which hddtemp
/usr/sbin/hddtemp
```

и в `/etc/sudoers` пропишем:
```
имяПОЛЬЗОВАТЕЛЯ имяМАШИНЫ = NOPASSWD: /usr/sbin/hddtemp /dev/sd*
```
получаем команду:
```
$ sudo /usr/sbin/hddtemp /dev/sdb
```

### smartctl
Еще одно решение через smartctl и опять с предупреждением.
```
t="`echo 'are you sudo?' | sudo -S /usr/sbin/smartctl -A /dev/sdb | awk '{if ($1 == 194) print $10}'`"; \
[ ! -z $t ] && echo HDD:${t}°C
```

Загоним данное в conkyrc:
```
HDD${execi 155 \
t="`echo 'are you sudo?' | sudo -S /usr/sbin/smartctl -A /dev/sdb | awk '{if ($1 == 194) print $10}'`"; \
[ ! -z $t ] && echo :${t}°C || echo -no°C} \
```

* И тут сразу же, внимание всем, учитывайте, что `smartctl -A` - тяжелая команда, она блокирует работу диска, пока тот не вернет результат, это в какой степени и ее особенность, поэтому её часто запускать нельзя. Про SMART - это информация из опыта и оно блокирует все, у SSD такой является TRIM, если диск не умеет `Queued TRIM`, поэтому дешевые _OCZ Vertex_ если смотированы с `-o discard`, на удаление ужасно медленны.
