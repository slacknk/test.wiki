## Сборка 4.6_32 в пакет по конфигами из [testing/source/](http://slackware.osuosl.org/slackware-14.2/testing/source/linux-4.6-configs/) на 14.2 

Собираем самостоятельно ядро-4.6.3, отдельное спасибо bormant за подсказки и чье руководство будет ниже приведено
* https://www.linux.org.ru/news/slackware/12710958/page2#comment-12720707

перед сборкой:
* содержимое [slackware-14.2/source/k/packaging-x86/](http://slackware.osuosl.org/slackware-14.2/source/k/packaging-x86/) положите в каталог /tmp/k/packaging-x86/, будем исходить из того имеется данный каталог в /tmp 
* и загрузите исходник ядра Linux: [linux-4.6.3.tar.xz](https://cdn.kernel.org/pub/linux/kernel/v4.x/linux-4.6.3.tar.xz) в /tmp/k/.
```
# cd /usr/src/
# tar xf /tmp/k/linux-4.6.3.tar.xz

# cd /usr/src/linux-4.6.3/
# wget -O- http://slackware.osuosl.org/slackware-14.2/testing/source/linux-4.6-configs/config-huge-smp-4.6-smp > .config
# make oldconfig
# make bzImage
# cd /tmp/k/packaging-x86/kernel-huge-smp/
# VERSION=4.6.3 bash *Build

# cd /usr/src/linux-4.6.3/
# make mrproper
# wget -O- http://slackware.osuosl.org/slackware-14.2/testing/source/linux-4.6-configs/config-generic-smp-4.6-smp > .config
# make oldconfig
# make bzImage modules modules_install
# cd /tmp/k/packaging-x86/kernel-generic-smp/
# VERSION=4.6.3 bash *Build
# cd /tmp/k/packaging-x86/kernel-modules-smp/
# VERSION=4.6.3 KERNELRELEASE=4.6.3-smp bash *Build

# cd /usr/src/linux-4.6.3/
# make clean
# make prepare
# rm .version

# cd /tmp
# installpkg kernel-generic-smp-4.6.3-smp-*t?z kernel-huge-smp-4.6.3-smp-*t?z kernel-modules-smp-4.6.3-smp-*t?z
```
правим /etc/lilo.conf , если понадобится и выполняем:
```
# /usr/share/mkinitrd/mkinitrd_command_generator.sh -r -k 4.6.3-smp | bash
# lilo -v
```
```
# uname -r
4.6.3-smp
# ls /var/log/packages/ | grep kernel
kernel-firmware-20160628git-noarch-1
kernel-generic-smp-4.4.14_smp-i686-1
kernel-generic-smp-4.6.3_smp-i686-1
kernel-headers-4.4.14_smp-x86-1
kernel-huge-smp-4.4.14_smp-i686-1
kernel-huge-smp-4.6.3_smp-i686-1
kernel-modules-smp-4.4.14_smp-i686-1
kernel-modules-smp-4.6.3_smp-i686-1
kernel-source-4.4.14_smp-noarch-1
```

При необходимости сборки дополнительных модулей для ядра (н-р: virtualbox-kernel), 

* если последние действия были у вас config > .config, получение bzImage, сборка kernel-huge, kernel-generic, kernel-modules выполняем:
```
# cd /usr/src/linux-x.y.z/
# make clean
# make prepare
# rm .version

# cd /usr/src/
# ln -sf linux-x.y.z linux

# mkdir -p /tmp/package-linux-x.y.z/install /tmp/package-linux-x.y.z/usr/src
# cd /tmp/package-linux-x.y.z
# wget -c http://slackware.osuosl.org/slackware-14.2/slackware/k/kernel-source-4.4.14_smp-noarch-1.txt -O install/slack-desc
# cp -av /usr/src/linux-x.y.z /usr/src/linux usr/src
# /sbin/makepkg -l y -c n /tmp/kernel-source-x.y.z-noarch.txz
```

* или если упустили данный момент, то распакуйте в /usr/src тарбол исходников 4.6.3 ядра, взятый на [kernel.org](https://cdn.kernel.org/pub/linux/kernel/v4.x/) и выполните:
```
# cat config-generic-4.6.3 > /usr/src/linux-4.6.3/.config
# cd /usr/src/linux-4.6.3/
# make oldconfig
# make bzImage
# make clean
# make prepare
# rm .version
```
   * Теперь у вас чистое дерево исходников Linux, настроенное для Slackware. Продолжим, собираем в пакет (аналогично):
```
# mkdir -p /tmp/package-linux-x.y.z/install /tmp/package-linux-x.y.z/usr/src
# cd /tmp/package-linux-x.y.z
# wget -c http://slackware.osuosl.org/slackware-14.2/slackware/k/kernel-source-4.4.14_smp-noarch-1.txt -O install/slack-desc
# cp -av /usr/src/linux-x.y.z /usr/src/linux usr/src
# /sbin/makepkg -l y -c n /tmp/kernel-source-x.y.z-noarch.txz
```

### Загружаем старое ядро, при установленном новом
* Для huge все просто:
```
# ( cd /; /var/adm/scripts/kernel-huge-smp-4.4.14-smp* )`
# lilo
# reboot
```

* Но если предпочитаете generic, то учитывайте что /boot/vmlinuz-generic-smp-4.4.14-smp не загрузится без initrd:
```
# /usr/share/mkinitrd/mkinitrd_command_generator.sh -k 4.4.14-smp | sh
```
  * и /etc/lilo.conf будет иметь примерно следующий вид:
```
image = /boot/vmlinuz-generic-smp-4.4.14-smp
  initrd = /boot/initrd.gz
  root = /dev/sda5
  label = 4.4.14
  read-only
```
```
# lilo
# reboot
```
