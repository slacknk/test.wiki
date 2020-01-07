# Fluxbox ~/.fluxbox/apps
`~/.fluxbox/apps` - файл отвечающий за настройку, отображение информации в окнах приложений.

[![](https://winaero.com/blog/wp-content/uploads/2014/12/fluxbox-center-new-windows-600x337.png)](http://winaero.com/blog/how-to-center-new-windows-in-fluxbox-for-linux/)

Примеры параметров, которые могут быть задействованы:
```
[Fullscreen] 	{yes}
[Dimensions] 	{480 749}
[IconHidden] 	{yes}
[Hidden] 	{yes}
```
```
[Deco]{BORDER}
[Deco]{NONE}
[Deco]{NORMAL}
[Deco]{TAB}
[Deco]{TINY}
[Deco]{TOOL}

*Border* - Like NONE except keep the X window border
*NONE* - No decorations
*NORMAL* - Standard decorations
*TAB* - Like TAB except keep the tabs
*TINY* - Titlebar with only an iconify button
*TOOL* - Titlebar only
```

## Position
Появление всех новых окон, отличных от gimp по центру ([Располагаем новые окна по центру экрана в Fluxbox](http://winreview.ru/raspolagaem-novye-okna-po-centru-ekrana-v-fluxbox/))
```
[app] (name!=gimp)
  [Position]	(WINCENTER)	{0 0}
[end]
```

### Position: (UPPERRIGHT)
Сделаем что бы transmission запускался без рамки, со сдвигом вправо и отступом 0 и 90, и без отображения в панели задач
```
[app] (name=transmission-gtk)
 [Position] 	(UPPERRIGHT) 	{0 90}
 [IconHidden]   {yes}
 [Deco]         {NONE}
[end]
```
и сделаем что бы любое дополнительное окно этой программы, там "О программе" и "Добавить торрент...", запускалось по центру и с окантовкой по окну, тонкой линией
```
[transient] (name=transmission-gtk)
 [Position]	(WINCENTER)	{0 0}
 [Deco]		{BORDER}
[end]
```

### Position: (class|role)
Сделаем что бы у окна Firefox - About - "О Mozilla Firefox" было отличное правило от главного, если оно задано (кнопка Alt - Меню:Справка - O Firefox). Просматриваем X-свойства этих окон через `xprop`. Для данного примера нам хватит `class` и `role`. Ну и потом полученное прописываем и указываем свои пожелания для этих окон в `~/.fluxbox/apps` . Так вот в примере ниже главное окно во весь экран и без рамки окон, а окно About по-центру и со стандартными правилами окна и возможно какими-то своими еще:
```
[app] (class=Firefox) (role=browser)
 [Workspace] 	{1}
 [Jump]		{no}
 [Deco] 	{NONE}
 [Maximized]	{yes}
[end]
[app] (class=Firefox) (role=About)
 [Position] 	(WINCENTER) {0 0}
[end]
```

## Sticky
Сделаем что бы конкретное окно всегда было на всех рабочих столах (приклеено)
```
[app] (name=smplayer)
 [Sticky] {yes}
[end]
```

## Workspace
Располагаем gkrellm на 3 рабочем столе (отсчет от 0)
```
[app] (name=gkrellm)
  [Workspace]{2}
[end]
```

## Workspace - Jump
Запуск VirtualBox на 2 рабочем столе и при запуске переключаться на этот стол
```
[app] (name=Qt-subapplication) (class=VirtualBox)
 [Workspace]	{1}
 [Jump]		{yes}
[end]
```

## Deco
Располагаем окно ePSXe.exe или ePSXe-1.9.0.exe на всех столах, с "мини-"декорацией и на 1 столе:
```
[app] (name=ePSXe.exe|ePSXe-1.9.0.exe)
 [Workspace]	{0}
 [Deco]			{Tool}
 [Sticky] 		{yes}
[end]
```

Сделаем окно chromium - сохранить как по-центру и без рамки, оставляем только границу окна и окно браузера что бы было при запуске на 2 рабочем столе:
```
[app] (class=Chromium)
 [Workspace]	{1}
[end]
[transient] (class=Chromium)
 [Position]		(WINCENTER){0 0}
 [Deco]			{BORDER}
[end]
```

Когда хотим назначить общие свойства для конкретных окон,
н-р, что бы окна gajim и firefox располагались на конкретном столе (chrome добавил еще в качестве проверки),
в общем, что бы не перегружать конфиг количеством строк, можно поступить так:
```
[app] (class=Firefox|Chromium|Gajim)
 [Workspace] 	{1}
 [Deco]			{TINY}
[end]
```
еще пример:
```
# ePSXe.exe
[app] (name=ePSXe.exe|ePSXe-1.9.0.exe)
 [Workspace] {0}
 [Deco]		{Tool}
 [Sticky] 	{yes}
[end]
```
