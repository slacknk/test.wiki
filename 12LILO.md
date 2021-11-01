## lilo (Linux Loader) 
```
lilo: Generic Boot Loader for Linux ('LInux LOader') by Werner Almesberger.
lilo: LILO boots Linux from your hard drive. It can also boot other
lilo: operating systems such as MS-DOS and OS/2, and can even boot DOS from
lilo: the second hard drive. LILO comes with utilities and documentation
lilo: that make it easier to install, such as 'liloconfig' and 'QuickStart'.
lilo: NOTE: Installing boot loaders is inherently dangerous. Be sure to have
lilo: some means to boot your system from a different media if you install
lilo: LILO on your hard disk.
```

#### Спящий режим (Гибернация) и LILO
Для спящего режима, как и в других дистрибутивах, нам необходим swap-раздел (больший или равный Вашему ОЗУ).

Чтобы вернуть систему, у которой загрузчик LILO, из спящего режима, необходимо прописать в файле /etc/lilo.conf в строчке append= что-то вроде:
```
append=" resume=/dev/sdaX
```
* где sdaX - раздел подкачки, X - номер его в таблице разделов. 
  * Не забываем после всех действий дать команду `lilo`.

Ниже ссылки на различные источники, в которых представлены способы заставить работать спящий режим (скажем для тех случаев, если у Вас установлено неDE):
* http://docs.slackware.com/howtos:slackware_admin:hibernation
* http://www.slackwiki.com/Hibernate


#### Other OS
Добавляем в `/etc/lilo.conf` строчку для Slackware и загрузчика, установленных на другом разделе

```
other = /dev/sdb2
  label = current32
```

Добавляем в lilo строчку для Win7:
```
# Windows bootable partition config begins
other = /dev/sda1
 label = win64
 table = /dev/sda
# Windows bootable partition config ends
    
# Linux bootable partition config begins
image = /boot/vmlinuz
 root = /dev/sda9
 label = lin64
 read-only  # Partitions should be mounted read-only for checking
# Linux bootable partition config ends
```

Добавляем в lilo строчку для LinuxMint(-17)
```
image = /mnt/mint/vmlinuz
initrd = /mnt/mint/initrd.img
 root = /dev/sda1
 label = mint
 read-only
```
и выполняем от root:
`# lilo` или `# lilo -v`



#### GRUB в MBR, а LILO был установлен на раздел со Slackware
Предположим система была установлена на раздел sda3 и туда же установили загрузчик, но в MBR у Вас установлен GRUB от другой системы, которую вы не удалили по различным причинам. Подмонтируете раздел с этой системой или просто зайдите в нее и в /boot/grub/grub.cfg пропишите рядом, ниже со строчкой загрузки ее:

    menuentry 'Slackware' --class slackware --class gnu-linux --class gnu --class os {
    set root='(hd0,msdos3)'
    chainloader +1
    }

Опять таки, это одно из решение, еще есть os-prober и т.д.


#### Восстановление
Загружаемся с LiveCD/USB, какого-нибудь slack-based дистрибутива, н-р: [salixlive64-xfce-14.2.1.iso](https://salixos.org/download.html) или что-то в духе [slackware64-live-xfce-current.iso](https://slackware.nl/slackware-live/latest/). Условие такое, что у нас на корне лежит настроенный `lilo.conf` и нам надо просто восстановить загрузчик

```
# mount /dev/nvme0n1p5 /mnt
# mount -o bind /dev /mnt/dev
# mount -o bind /proc /mnt/proc
# chroot /mnt /sbin/lilo
```
Проверенно на sda и nvme0, при legacy и uefi-csm - работает!


#### Изменяем картинку в загрузчике

* [Replace Lilo Splash with Mayan Slackware 14.0](http://slackblogs.blogspot.ru/2012/10/replace-lilo-splash-with-mayan.html)


#### ELILO
* [Configuring ELILO with a generic kernel on Slackware 14.2](https://blog.paranoidpenguin.net/2016/07/configuring-elilo-with-a-generic-kernel-on-slackware-14-2/)
