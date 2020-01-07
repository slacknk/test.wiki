### Fluxbox - (Exit) {logout}
Выключение, перезагрузка, спящий режим компьютера, данное реализовать возможно через d-bus команды, вот здесь хорошо пояснено:
* [ConsoleKit#Use_D-Bus_for_power_operations](https://wiki.archlinux.org/index.php/ConsoleKit#Use_D-Bus_for_power_operations), прописываем в меню:
```
[submenu] (Exit) {logout}
    [exit] (Exit)
    [exec] (Sleep) {dbus-send --system --print-reply --dest="org.freedesktop.UPower" /org/freedesktop/UPower org.freedesktop.UPower.Hibernate}
    [exec] (Reboot) {dbus-send --system --print-reply --dest="org.freedesktop.ConsoleKit" /org/freedesktop/ConsoleKit/Manager org.freedesktop.ConsoleKit.Manager.Restart} 
    [exec] (Poweroff) {dbus-send --system --print-reply --dest="org.freedesktop.ConsoleKit" /org/freedesktop/ConsoleKit/Manager org.freedesktop.ConsoleKit.Manager.Stop} 
[end]
```
