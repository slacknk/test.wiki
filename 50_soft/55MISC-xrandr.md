# xrandr (X11 RandR utility)
> Primitive command line interface to X11 Resize, Rotate, and Reflect (RandR) extension

Имеется ноутбук и монитор подключенный к нему через hdmi. Ноут слева с разрешением 1600x900 и справа монитор 1280x1024.
```
$ xrandr | grep connected | grep LVDS | awk {'print $3'} | grep -e x -e +
$ xrandr | grep connected | grep HDMI | awk {'print $3'} | grep -e x -e +
$ xrandr | grep connected | grep VGA  | awk {'print $3'} | grep -e x -e +
```
```
$ xrandr --output DP1 --off --output VGA1 --off \
 --output HDMI1 --mode 1280x1024 --pos 1600x0 	--rotate normal \
 --output LVDS1 --mode 1600x900  --pos 0x0 	--rotate normal
```
* [Настройка дисплеев xrandr'ом](https://www.altlinux.org/Настройка_дисплеев_xrandr%27ом) (altlinux.org)

У кого затруднения рекомендую программу: arandr - с ней легче разобраться, ну и плюсом ее является создание sh-скриптов для текущего состояние картинки, т.е. за Вас команда уже пропишется и сохранится в файл. Так же есть команда `unxrandr`, которая сразу даст команду в строку с которой можно задействовать текущую настройку через xrandr. Так же хорошая программа ДЕ-(особо-)независмая: [lxqt-config-randr (lxqt-config-monitor)](http://forum.runtu.org/index.php?topic=5173.msg36314#msg36314) тоже легко настроить можно, но я бы все таки arandr (ARandR: Another XRandR GUI) рекомендовал бы

[![](http://christian.amsuess.com/tools/arandr/screenshot.png)](http://christian.amsuess.com/tools/arandr/)
