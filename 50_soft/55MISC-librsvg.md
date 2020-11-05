# librsvg (SVG library)
> Library for handling SVG (Scalable Vector Graphics)

### Конвертация изображений: svg -> png

Находил различные флажки в svg , но (на данный момент) для [gxkb](https://zen-tools.github.io/gxkb/) нужны изображения в формате png. Так вот, н-р, вот эти флажки: [Language Flags for Ubuntu Mono Light](http://gnome-look.org/content/show.php/Language+Flags+for+Ubuntu+Mono+Light?content=134483) представлены в svg-формате, а надо было png.

Решение: [batch convert svg to png](https://ubuntuforums.org/showthread.php?t=820965&p=5131769#post5131769) (ubuntuforums.org)
* Устанавливаем librsvg. От пользователя, которому нужны данные значки скидываем в каталог набор svg-файлов и через терминал заходим в него
Конвертируем .svg и тут же переименовываем в .png:
```
$ for i in ./*.svg ; do rsvg-convert $i -o `echo $i | sed -e 's/svg$/png/'`; done
```
