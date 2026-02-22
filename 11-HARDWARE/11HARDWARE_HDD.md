## HDD
* [Как узнать информацию о жестких дисках (серийный номер, модель, интерфейс)](https://linux-notes.org/kak-uznat-informatsiyu-o-zhestkih-diskah-serijny-j-nomer-model-interfejs/)
```
# hdparm -i /dev/sda
Model=PLEXTOR PX-128M5Pro,..
```
```
# smartctl --all /dev/sda | grep Model
Model Family:     Plextor M3/M5/M6 Series SSDs
Device Model:     PLEXTOR PX-128M5Pro
```

```
# smartctl -x /dev/sda
# smartctl -d ata -a -i /dev/sda
smartctl 6.5 2016-05-07 r4318 [x86_64-linux-4.4.202] (local build)
Copyright (C) 2002-16, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF INFORMATION SECTION ===
Model Family:     Plextor M3/M5/M6 Series SSDs
Device Model:     PLEXTOR PX-128M5Pro
...
```
* [Cкорость HD/SSD](https://www.linux.org.ru/forum/general/14608446?cid=14609591)
```
# hdparm -Tt /dev/sda
 Timing cached reads:   9458 MB in  1.99 seconds = 4745.22 MB/sec
 Timing buffered disk reads: 1146 MB in  3.00 seconds = 381.54 MB/sec
```
```
# dd if=/dev/zero of=/tempfile bs=1M count=1024 oflag=direct
1073741824 байт (1,1 GB, 1,0 GiB) скопирован, 4,77251 s, 225 MB/s

# dd if=/tempfile of=/dev/null bs=1M count=1024 iflag=direct
1073741824 байт (1,1 GB, 1,0 GiB) скопирован, 2,25707 s, 476 MB/s
```
> Запись (в первом случае) и чтение (во втором) без кеширования
>> Чтение/запись через dd с direct это максимально приближеный к железу тест. Так что возможно присутствует лишнее кеширование на уровне гипервизора или ещё где-то (которое затрагивает обычное чтение запись). Умная система пытается кешировать запись/чтение, а так как direct запись крайне важна, так как приложение ждёт её окончания, то её все пропускают сразу к диску — и ОС, и возможно даже гипервизор.


* Какие режимы поддерживает диск
```
ssd # hdparm -I /dev/sda | grep Transport:
	Transport:          Serial, ATA8-AST, SATA II Extensions, SATA Rev 2.6, SATA Rev 3.0
	
hdd # hdparm -I /dev/sdb | grep Transport:
	Transport:          Serial, ATA8-AST, SATA 1.0a, SATA II Extensions, SATA Rev 2.5, SATA Rev 2.6, SATA Rev 3.0
```

* Вывод температуры жесткого диска

Есть программа для вывода температуры HDD: `hddtemp`, но как оказалось можно и без нее, через `smartctl (smartmontools)`
 ```
# smartctl -A /dev/sdb | grep 'Temperature'
194 Temperature_Celsius     0x0002   063   045   000    Old_age   Always       -       37 (Min/Max 20/55)
```
http://www.linuxquestions.org/questions/slackware-14/hddtemp-alternative-suggestions-884385/#post4375911%5B
```
smartctl -A /dev/sda | grep '194' | awk '{print $10}'
smartctl -A /dev/sda | grep 'Temperature_Celsius' | awk '{print $10}'
smartctl -A /dev/sda | awk '{if ($1 == 194) print $10}'
```

* Восстановление данных

Если так случилось, что Вы случайно сделали форматирование раздела, здесь Вам на помощь придет программа: `testdisk`. Если же удалили файлы, то **extundelete** должен помочь восстановить их Вам. Руководство/а можно найти [здесь](http://help.ubuntu.ru/wiki/%D0%B2%D0%BE%D1%81%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5_%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85), в принципе, все действия похожи.


* Закрепление порядка разделов

Допустим, случилось, то что sda12 образовался у Вас раньше sda10, имеется в виду перед разделом sda10 он теперь отображается. Как сделать, что бы все было по-порядку? Как выше написали, разделы находятся на sda , т.е. `/dev/sda`, через `fdisk` все и вернем, от root'а:
```
# fdisk /dev/sda
m
x
m
f
w
```

* Reserved block count
  * Зарезервированные блоки на ФС: ext 2/3/4

По-умолчанию для файловой системы ext3/4 для root резервируется 5% места. Для корня (/) это еще как-то более-менее приемлемо, а вот уже для какого-нибудь раздела отведенного для хранения файлов, тут уже надо призадуматься. Посмотрим сколько зарезервировано сейчас:
```
# tune2fs -l /dev/sdaX | grep "Reserved block count"
```
X - здесь должен быть указан номер запрашиваемого раздела, если какие-то затруднения в указании номера, команда `df` Вам в помощь

Освободим 5%-ое резервирование места для root:
```
# tune2fs -m 0 /dev/sda5                           
tune2fs 1.41.12 (17-May-2010)
Setting reserved blocks percentage to 0% (0 blocks)
```

Посмотрим результат: `# tune2fs -l /dev/sdaX`; После этого на разделе будет доступен выделенный объем.


* Какая таблица разделов на носителе
```
# udisks --show-info /dev/sda
# fdisk -l
# sfdisk -l /dev/sda
```
```
# blkid /dev/sda
# blkid -o export /dev/sda
```
```
# parted -l
# parted /dev/sdc print
```
```
# parted /dev/sdc p
Ошибка: /dev/sdc: метка диска не определена
Модель: Multi Flash Reader (scsi)                                         
Диск /dev/sdc: 63,7MB
Размер сектора (логич./физич.): 512B/512B
Таблица разделов: unknown
Флаги диска: 
```

* [SATA-to-MOLEX Adapter: Safety, Fire Risk & 4.5A Limit Guide](https://www.faceofit.com/sata-to-molex-adapter/)
