##### Как создать пользователя?
* Если возникают затруднения воспользуйтесь `adduser` , введя в терминале данную команду. Вам будет задан ряд вопросов и будет создан пользователь, добавленный в соответствующие группы.

##### Хочу другое приглашение для пользователя, а не что-то типа bash-4.3$
* [ bash#customization](http://docs.slackware.com/slackbook:bash#customization)

##### Ставил KDE, а графического входа в систему не вижу
* Что бы он был необходимо назначить runlevel 4 в /etc/inittab
``` bash
# These are the default runlevels in Slackware:
#   0 = halt
#   1 = single user mode
#   2 = unused (but configured the same as runlevel 3)
#   3 = multiuser mode (default Slackware runlevel)
#   4 = X11 with KDM/GDM/XDM (session managers)
#   5 = unused (but configured the same as runlevel 3)
#   6 = reboot

# Default runlevel. (Do not set to 0 or 6)
id:4:initdefault:
```

##### Не все команды выполняются от пользователя, пишет: команда не найдена
Скорей всего вы здесь имеете в виду:
```
$ lspci
bash: lspci: команда не найдена
```
в то время как от root все выполняется. А не выполняется оно по одной простой причине, т.к. исполняемый файл находится в /sbin/lspci
```
# which lspci 
/sbin/lspci
```
в принципе, это правильно, но если Вам все таки хочется что бы было автозаполнение и какой-то вывод, то переменная [PATH](http://docs.slackware.com/howtos:cli_manual:shells#path_variable), в помощь.

Если же вкратце, то можно поступить так, создать файл .bashrc в домашнем каталоге пользователь (~/.bashrc) с содержимым:
```
. /etc/profile
PATH=$PATH:/sbin/
```
пропишите строчки выше и перезапустить терминал (перезайдите).


##### Автологин в ttyX
Внимание! Предложенное в той или иной мере актуально для домашней машины и наверно не более, т.к. теперь тот кто запустит систему - получит доступ к ресурсам прописанного пользователя. Кто ставил в виртуалку то же наверняка захочет автологина в терминале, если пользуется консолью для всяких инструментов.

В `/etc/inittab` заменяем: `c1:12345:respawn:/sbin/agetty --noclear 38400 tty1 linux`
* на `c1:12345:respawn:/sbin/agetty -a USER_name --noclear 38400 tty1 linux`

Можно еще не правя системные файлы, касательно `inittab`, поступить прописав в `/etc/rc.d/rc.local`:
```
/sbin/agetty --noclear --autologin _USER_ tty12 &
```

а для startx (если потом еще и графику хотите) для пользователя в `/home/_USER/.bash_profile`:
```
[ -z "$DISPLAY" ] && [ $(tty) == /dev/tty12 ] && startx
```
Что бы просто попробовать не перезагружая систему, вот так советовал бы в tty1 под root попробовать:
```
# setsid agetty --noclear --autologin _USER_ tty12 
```
* [Error trying to run agetty in a runit based linux installation](https://unix.stackexchange.com/questions/338214/error-trying-to-run-agetty-in-a-runit-based-linux-installation)
