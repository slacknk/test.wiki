## broadcom -brcm -Broadcom -BCM!!!
Статья посвящена установке, настройке и поднятию broadcom на GNU/Linux. Прежде, советы, наблюдения и замечания от ubuntu/debian-пользователей:
- В deb-подобных системах ставим этот пакет (`dpkg -i`): [bcmwl-kernel-source](https://packages.ubuntu.com/trusty/admin/bcmwl-kernel-source). В Debian можно попрбовать поставить по этому способу: [b43](http://linuxwireless.org/en/users/Drivers/b43/), есть информация, что не у всех он работает
- Ubuntu же может автоматом найти карточку и сама ставит нужный драйвер и настраивает. Кстати, в Manjaro тоже самое, находит все дрова на WiFi, Video и устанавливает.

Выводим информацию (BCM4313 802.11bgn) о том, какой у Вас Broadcom:
КОД: ВЫДЕЛИТЬ ВСЁ
```
hp ~ # lspci -knn | grep -e Broadcom -e BCM -A2
```

### Установка модуля
#### Slackware 14.1, 14.2
в моем случае BCM4313 802.11bgn работал сразу же после установки этого дистра, но были замечены нелады с сетью, сигнал вроде есть, но вот данные не загружаются. Что пытался делать:
- поставил [broadcom-sta](https://slackbuilds.org/repository/14.1/network/broadcom-sta/) не помогло, спустя время опять началось;
- удалил broadcom-sta и поставил [b43-firmware](https://slackbuilds.org/repository/14.1/network/b43-firmware/), но ситуация повторилась.

И в результате я пришел к тому что просто поставил broadcom-sta и b43-firmware вместе, и пока что (вроде как) все нормально
```
# sbopkg -i "b43-fwcutter b43-firmware broadcom-sta"
# lspci -knn | grep -e Broadcom -e BCM -A2
...
	Kernel driver in use: wl
	Kernel modules: bcma, wl
```
для удаления broadcom-sta (если кому-то вдруг надо) и не забываем удалить информацию этого модуля:
```
# removepkg broadcom-sta
# rm /etc/modprobe.d/b43_blacklist.conf
```

### Настройка
Если у вас после различного ряда действия не поднимается WiFi: после спячки, после dualboot и, там, попыток включения и выключения сети через этот чип. 
* В первую очередь смотрим: `hp ~ # rfkill list all`
  * дальше уже:` hp ~ # rfkill unblock all`
    * должно вывестись во всех пунктах: `no`
```
hp ~ # rfkill list all
0: phy0: Wireless LAN
	Soft blocked: no
	Hard blocked: no
1: hp-wifi: Wireless LAN
	Soft blocked: no
	Hard blocked: no
2: hp-bluetooth: Bluetooth
	Soft blocked: no
	Hard blocked: no
3: hp-bluetooth: Bluetooth
	Soft blocked: no
	Hard blocked: no
4: hci0: Bluetooth
	Soft blocked: no
	Hard blocked: no
```
Если не помогло, то тут уже посидеть придется, мне в свое время в Ubuntu-12.04-lts помогла вот эта схема:
```
> sudo modprobe -r hp-wmi
> sudo modprobe hp-wmi
> sudo rfkill unblock all
```
полный лог действий:
```
nk@hp:~$ rfkill list all
0: brcmwl-0: Wireless LAN
   Soft blocked: no
   Hard blocked: no
1: hp-wifi: Wireless LAN
   Soft blocked: no
   Hard blocked: yes
2: hp-bluetooth: Bluetooth
   Soft blocked: no
   Hard blocked: yes
3: hp-bluetooth: Bluetooth
   Soft blocked: no
   Hard blocked: yes
6: hci0: Bluetooth
   Soft blocked: no
   Hard blocked: no
```
```
nk@hp:~$ sudo rfkill unblock all
nk@hp:~$ sudo modprobe -r hp-wmi
nk@hp:~$ rfkill list all
0: brcmwl-0: Wireless LAN
   Soft blocked: no
   Hard blocked: no
8: hci0: Bluetooth
   Soft blocked: no
   Hard blocked: no
```
```
nk@hp:~$ sudo modprobe hp-wmi
nk@hp:~$ rfkill list all
0: brcmwl-0: Wireless LAN
   Soft blocked: no
   Hard blocked: no
11: hp-wifi: Wireless LAN
   Soft blocked: no
   Hard blocked: yes
12: hp-bluetooth: Bluetooth
   Soft blocked: no
   Hard blocked: yes
13: hp-bluetooth: Bluetooth
   Soft blocked: no
   Hard blocked: yes
14: hci0: Bluetooth
   Soft blocked: no
   Hard blocked: no
```
```
nk@hp:~$ sudo rfkill unblock all
nk@hp:~$ sudo modprobe -r hp-wmi
nk@hp:~$ rfkill list all
0: brcmwl-0: Wireless LAN
   Soft blocked: no
   Hard blocked: yes
```
```
nk@hp:~$ sudo modprobe hp-wmi
nk@hp:~$ rfkill list all
0: brcmwl-0: Wireless LAN
   Soft blocked: yes
   Hard blocked: yes
16: hp-wifi: Wireless LAN
   Soft blocked: yes
   Hard blocked: no
17: hp-bluetooth: Bluetooth
   Soft blocked: yes
   Hard blocked: no
18: hp-bluetooth: Bluetooth
   Soft blocked: yes
   Hard blocked: no
```
```
nk@hp:~$ sudo rfkill unblock all
nk@hp:~$ rfkill list all
0: brcmwl-0: Wireless LAN
   Soft blocked: no
   Hard blocked: no
16: hp-wifi: Wireless LAN
   Soft blocked: no
   Hard blocked: no
17: hp-bluetooth: Bluetooth
   Soft blocked: no
   Hard blocked: no
18: hp-bluetooth: Bluetooth
   Soft blocked: no
   Hard blocked: no
19: hci0: Bluetooth
   Soft blocked: no
   Hard blocked: no
```
