# Themes32

может случить такое, то что Вы поставили multilib, но для применения тем не хвататет пакетов каких-то движков.

Хорошая программа32 для проверки данного - это [Kega-Fusion](http://www.carpeludum.com/kega-fusion/), 
просто бинарник оттуда возьмите и запустите, и выберете Adwaita-тему у себя.
Если так получится, что часть темы, часть иконок у Вас не отобразилось - в первую очередь, смотрим лог. 
В логах будет что-то вида:
```
(Fusion:17673): Gtk-WARNING **: Error loading theme icon 'gtk-ok' for stock: Unrecognized image file format
```
```
** (Fusion:17673): WARNING **: Invalid borders specified for theme pixmap:
        /usr/share/themes/Adwaita/gtk-2.0/Tabs/tab-top-active.png,
borders don't fit within the image
```
```
** (Fusion:17673): WARNING **: Invalid borders specified for theme pixmap:
        /usr/share/themes/Adwaita/gtk-2.0/Buttons/button-prelight.png,
borders don't fit within the image
```
```
** (Fusion:17673): WARNING **: Invalid borders specified for theme pixmap:
        /usr/share/themes/Adwaita/gtk-2.0/Buttons/button-default.png,
borders don't fit within the image
```
```
(Fusion:17673): GdkPixbuf-CRITICAL **: gdk_pixbuf_get_rowstride: assertion 'GDK_IS_PIXBUF (pixbuf)' failed

(Fusion:17673): GdkPixbuf-CRITICAL **: gdk_pixbuf_get_n_channels: assertion 'GDK_IS_PIXBUF (pixbuf)' failed

(Fusion:17673): GdkPixbuf-CRITICAL **: gdk_pixbuf_get_pixels_with_length: assertion 'GDK_IS_PIXBUF (pixbuf)' failed

(Fusion:17673): GdkPixbuf-CRITICAL **: gdk_pixbuf_get_rowstride: assertion 'GDK_IS_PIXBUF (pixbuf)' failed

(Fusion:17673): GdkPixbuf-CRITICAL **: gdk_pixbuf_get_width: assertion 'GDK_IS_PIXBUF (pixbuf)' failed

(Fusion:17673): GdkPixbuf-CRITICAL **: gdk_pixbuf_get_height: assertion 'GDK_IS_PIXBUF (pixbuf)' failed

(Fusion:17673): Gtk-WARNING **: Error loading theme icon 'gtk-cancel' for stock: Unrecognized image file format
```
А выводы такие:

##  Icons32

с иконками справиться можно по аналогии , как вот [здесь](https://forum.kde.org/viewtopic.php?f=66&t=118893)
```
# ls -l /usr/bin/gdk-pixbuf-query-loaders*
lrwxrwxrwx 1 root root    27 авг 17 19:01 /usr/bin/gdk-pixbuf-query-loaders -> gdk-pixbuf-query-loaders-64*
-rwxr-xr-x 1 root root  8044 дек 15  2015 /usr/bin/gdk-pixbuf-query-loaders-32*
-rwxr-xr-x 1 root root 11128 дек 15  2015 /usr/bin/gdk-pixbuf-query-loaders-64*
```
```
# gdk-pixbuf-query-loaders-32 --update-cache
```


##  Engines32

по gtk2-themes32 выводы такие: для Adwaita и [Mint-X](http://packages.linuxmint.com/pool/main/m/mint-themes/) тем нам необходимо:
```
libcroco-compat32
librsvg-compat32
murrine-compat32
```
И еще вот `gnome-themes-standard-compat32` собрать или переконвертировать надо что бы не было ошибки

    Gtk-WARNING **: Загружаемый модуль тем не найден в module_path: «adwaita»,

> при этом для slackware64-14.2 весь мультилиб был установлен и проверялось на нем