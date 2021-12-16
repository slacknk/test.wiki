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




























