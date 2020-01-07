## Сборка 3.10.108_32 в пакет по конфигами из [14.1/source/k](http://slackware.osuosl.org/slackware-14.1/source/k/config-x86/) на 14.2 

Произведем сборку в пакет, ядра используя готовый .config, так сказать slackware linux kernel. Разберем подробно даноное, в самом конце чисто листинг. Итак, нам понадобятся:

1.0) исходники ядра, взятые в виде tar-архива на https://www.kernel.org/

2.1) т.к. собираем с готовым config, то и config-generic, config-huge понадобятся

2.2) взять их можно в каталоге slackwareX32X64-ВЕРСИЯ/source/k/ или
slackwareX32X64-ВЕРСИЯ/testing/source/ в дереве репозитория. Примеры:
* slackware-14.1/source/k/: [config-x86_64](http://slackware.osuosl.org/slackware-14.1/source/k/config-x86/) - основной config для 14.1_32
* slackware64-14.2/testing/source/: [linux-4.6-configs](http://slackware.osuosl.org/slackware64-14.2/testing/source/linux-4.6-configs/) - config из testing, который дает возможность собрать отличное от того, которое в 14.2 (обращайте внимание на версию)

3.1) И конечно же готовые, подготовленные или уже написанные SlackBuild'ы и slack-desc'ы

3.2) Если своими руками писать не хотите, можно взять у Патрика в основном это каталог packaging-* и в нем kernel-generic/, kernel-huge/, kernel-modules/

3.3) И будем исходить из того что имеем, а на сегодня (2018.10) у нас последняя версия slackware - 14.2.
Для kernel-source и kernel-headers нет SlackBuild'ов, но есть описание/я (slack-desc), для 14.2_64
* описание kernel-source в виде .txt - [slackware64/k/kernel-source-4.4.14-noarch-1.txt](http://slackware.osuosl.org/slackware64-14.2/slackware64/k/)
* описание kernel-headers в виде slack-desc: [source/d/kernel-headers](http://slackware.osuosl.org/slackware64-14.2/source/d/kernel-headers/)

***
В качестве примера соберем на 14.2_32 Slackware ядро последнее из серии 3.10 с smp,
да еще и с патчем что бы показать как все это дело полностью имеет вид. Соберем:

* kernel-huge
* kernel-generic
* kernel-modules
* kernel-source

далее, чисто листинг. По поводу вопроса того что за патч такой и почему именно он нужен на 14.2... вот здесь более-менее разобрано и пояснено:
   * [[linux310] only 32bit](https://github.com/manjaro/packages-core/issues/13)
   * [linux-3.10.x на 32 - lguest-asmlinkage.patch](https://www.linux.org.ru/forum/general/14502426)
***

```
$ mkdir -p /tmp/14.2_kernel-3.10.108-smp
$ cd /tmp/14.2_kernel-3.10.108-smp

$ wget -c https://cdn.kernel.org/pub/linux/kernel/v3.x/linux-3.10.108.tar.xz
$ wget -c http://slackware.osuosl.org/slackware-14.1/source/k/config-x86/config-generic-smp-3.10.17-smp 
$ wget -c http://slackware.osuosl.org/slackware-14.1/source/k/config-x86/config-huge-smp-3.10.17-smp
$ rsync -avrh --delete --progress rsync.osuosl.org::slackware/slackware-14.1/source/k/packaging-x86/kernel-generic-smp .
$ rsync -avrh --delete --progress rsync.osuosl.org::slackware/slackware-14.1/source/k/packaging-x86/kernel-huge-smp .
$ rsync -avrh --delete --progress rsync.osuosl.org::slackware/slackware-14.1/source/k/packaging-x86/kernel-modules-smp .

$ wget -c https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/patch/drivers/lguest/x86/core.c?id=cdd77e87eae52b7251acc5990207a1c4500a84ce -O lguest-asmlinkage.patch

$ su -
# cd /usr/src
# tar xvf /tmp/14.2_kernel-3.10.108-smp
# cd linux-3.10.108/

# patch -p1 -i /tmp/14.2_kernel-3.10.108-smp/lguest-asmlinkage.patch

# cat /tmp/14.2_kernel-3.10.108-smp/config-huge-smp-3.10.17-smp > .config
# make oldconfig
# make bzImage
# cd /tmp/14.2_kernel-3.10.108-smp/packaging-x86/kernel-huge-smp/
# VERSION=3.10.108 ./kernel-huge-smp.SlackBuild

# cd /usr/src/linux-3.10.108/
# make mrproper
# cat /tmp/14.2_kernel-3.10.108-smp/config-generic-smp-3.10.17-smp > .config
# make oldconfig
# make bzImage modules modules_install

# cd /tmp/14.2_kernel-3.10.108-smp/packaging-x86/kernel-generic-smp/
# VERSION=3.10.108 ./kernel-generic-smp.SlackBuild

# cd /tmp/14.2_kernel-3.10.108-smp/kernel-modules-smp/
# VERSION=3.10.108 KERNELRELEASE=3.10.108-smp ./kernel-modules-smp.SlackBuild

# cd /tmp/
# installpkg "kernel-*-3.10.108_smp-*t?z"
# lilo

# cd /usr/src/linux-3.10.108/
# make clean
# make prepare
# rm .version

# cd ..
# rm -v linux
# ln -sf linux-3.10.108 linux

# mkdir -p /tmp/package-linux-3.10.108/{install,usr/src}
# cd /tmp/package-linux-3.10.108
# wget -c http://slackware.osuosl.org/slackware-14.1/slackware/k/kernel-source-3.10.17_smp-noarch-3.txt -O install/slack-desc
# cp -av /usr/src/linux-3.10.108 /usr/src/linux usr/src

# mkdir -p /tmp/package-linux-3.10.108/usr/doc/kernel-source-3.10.108_smp/
# cd  /tmp/package-linux-3.10.108/usr/doc/kernel-source-3.10.108_smp/
# cp -av /tmp/14.2_kernel-3.10.108-smp/*.patch .
# cp -av /tmp/14.2_kernel-3.10.108-smp/packaging-x86/kernel-*-smp .
# cp -av /tmp/14.2_kernel-3.10.108-smp/config-*-smp  .

# cd /tmp/package-linux-3.10.108
# /sbin/makepkg -l y -c n /tmp/kernel-source-3.10.108_smp-noarch-1.txz
# upgradepkg --reinstall --install-new /tmp/kernel-source-3.10.108_smp-noarch-1.txz
```

Если полностью уверены в себе и делаете на тестовой системе, в виртуалке или просто умеете восстановить систему,
то можно вместо installpkg использовать 
* `# upgradepkg --reinstall --install-new`, пример:
```
# upgradepkg --reinstall --install-new /tmp/kernel-huge-smp-3.10.108-smp-*t?z
```

и конечно же если препочитаете generic-ядро, не забудьте про 
* `initrd = /boot/initrd.gz` в lilo.conf и
```
# /usr/share/mkinitrd/mkinitrd_command_generator.sh -k 3.10.108-smp | sh && lilo
```
