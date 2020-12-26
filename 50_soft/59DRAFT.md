## Gamepad: Основные команды и ПО для определения
```
SteelSeries Stratus Duo# usb-devices 
T:  Bus=01 Lev=02 Prnt=02 Port=06 Cnt=03 Dev#= 27 Spd=12  MxCh= 0
D:  Ver= 2.00 Cls=00(>ifc ) Sub=00 Prot=ff MxPS= 8 #Cfgs=  1
P:  Vendor=1038 ProdID=1430 Rev=01.75
S:  Product=SteelSeries Stratus Duo
C:  #Ifs= 3 Cfg#= 1 Atr=80 MxPwr=100mA
I:  If#= 0 Alt= 0 #EPs= 2 Cls=ff(vend.) Sub=5d Prot=01 Driver=xpad
I:  If#= 1 Alt= 0 #EPs= 1 Cls=03(HID  ) Sub=00 Prot=00 Driver=usbhid
I:  If#= 2 Alt= 0 #EPs= 1 Cls=03(HID  ) Sub=00 Prot=00 Driver=usbhid
```
```
SteelSeries Stratus Duo$ lsusb
Bus 001 Device 032: ID 1038:1430 SteelSeries ApS 
```
```
SteelSeries Stratus Duo# dmesg | tail -n 20
[66197.456944] usb 1-4.7: new full-speed USB device number 59 using xhci_hcd
[66197.533692] usb 1-4.7: New USB device found, idVendor=1038, idProduct=1430
[66197.533699] usb 1-4.7: New USB device strings: Mfr=0, Product=2, SerialNumber=0
[66197.533702] usb 1-4.7: Product: SteelSeries Stratus Duo
[66197.535748] input: SteelSeries Stratus Duo as /devices/pci0000:00/0000:00:14.0/usb1/1-4/1-4.7/1-4.7:1.1/0003:1038:1430.0071/input/input102
[66197.586117] hid-generic 0003:1038:1430.0071: input,hidraw0: USB HID v1.11 Mouse [SteelSeries Stratus Duo] on usb-0000:00:14.0-4.7/input1
[66197.587437] hid-generic 0003:1038:1430.0072: hiddev0,hidraw1: USB HID v1.11 Device [SteelSeries Stratus Duo] on usb-0000:00:14.0-4.7/input2
```

```
udev$ udevadm info -q all -n /dev/input/js0
udev$ udevadm info --attribute-walk --name /dev/input/js0
```

### Частота опроса
* https://gitlab.com/iankelling/evhz
```
# evhz
SteelSeries Stratus Duo: Latest   125Hz, Average   116Hz
SteelSeries Stratus Duo: Latest    41Hz, Average   115Hz
SteelSeries Stratus Duo: Latest   125Hz, Average   115Hz
SteelSeries Stratus Duo: Latest   125Hz, Average   115Hz
SteelSeries Stratus Duo: Latest   125Hz, Average   115Hz
SteelSeries Stratus Duo: Latest    62Hz, Average   114Hz
SteelSeries Stratus Duo: Latest   125Hz, Average   114Hz
```




## Проверить версию Bluetooth-чипа
если исходить из статей: [Как узнать версию Bluetooth?](https://sovety.pp.ua/index.php/ru/programmy-windows/sistema/3619-kak-uznat-versiyu-bluetooth)
* [Как узнать версию Bluetooth на компьютере или ноутбуке Windows 10](https://mywebpc.ru/windows/uznat-versiyu-bluetooth/)

то нас интересует `LMP Version`. Проверим не заблокирован ли аппаратно и программно bt, посмотрим на вывод `hciconfig`:
```
# rfkill list
0: phy0: Wireless LAN
	Soft blocked: no
	Hard blocked: no
1: hci0: Bluetooth
	Soft blocked: no
	Hard blocked: no
```
```
# hciconfig -a
hci0:	Type: Primary  Bus: USB
...
	UP RUNNING 
...
	Name: 'BlueZ 5.47'
...
	HCI Version: 4.0 (0x6)  Revision: 0x102
	LMP Version: 4.0 (0x6)  Subversion: 0x1
...
```
и исходя из приведенных таблиц в ссылках выше, по последнему выводу можно сделать вывод, что у нас
> LMP 4.x - Bluetooth 2.1 + EDR

Таблица версий LMP:

LMP | Bluetooth
--- | --- 
LMP 9.x | Bluetooth 5.0
LMP 8.x | Bluetooth 4.2
LMP 7.x | Bluetooth 4.1
LMP 6.x | Bluetooth 4.0
LMP 5.x | Bluetooth 3.0 + HS
LMP 4.x | Bluetooth 2.1 + EDR
LMP 3.x | Bluetooth 2.0 + EDR
LMP 2.x | Bluetooth 1.2
LMP 1.x | Bluetooth 1.1
LMP 0.x | Bluetooth 1.0b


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

# dd if=/dev/zero of=/tempfile bs=1M count=1024 oflag=direct
1073741824 байт (1,1 GB, 1,0 GiB) скопирован, 4,77251 s, 225 MB/s

# dd if=/tempfile of=/dev/null bs=1M count=1024 iflag=direct
1073741824 байт (1,1 GB, 1,0 GiB) скопирован, 2,25707 s, 476 MB/s
```
> Запись (в первом случае) и чтение (во втором) без кеширования
>> Чтение/запись через dd с direct это максимально приближеный к железу тест. Так что возможно присутствует лишнее кеширование на уровне гипервизора или ещё где-то (которое затрагивает обычное чтение запись). Умная система пытается кешировать запись/чтение, а так как direct запись крайне важна, так как приложение ждёт её окончания, то её все пропускают сразу к диску — и ОС, и возможно даже гипервизор.
