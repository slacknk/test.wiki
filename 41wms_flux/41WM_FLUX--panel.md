# Fluxbox-панель и ее настройка
Настройка: [Как убрать стрелки на панели и прочее](http://old.fluxbox-wiki.org/index.php?title=Toolbar_arrows_ru)
* скрываем панель: 
  * _FluxBox system-> Configure-> Toolbar-> Visible_ - убираем галочку


## init: session.screen0
* `~/.fluxbox/init`

### iconbar.iconTextPadding
Cделаем, что бы текст на flux-панели вмещался по максимум в задачу
```
#session.screen0.iconbar.iconTextPadding:	10
session.screen0.iconbar.iconTextPadding:	0
```

### iconbar.usePixmap
убираем иконки приложений на панели в задачах
```
session.screen0.iconbar.usePixmap:	false
```

### toolbar.height
параметр ниже считывает высоту flux-панели из темы
* можно задать свой параметр, который будет применим для всех тем, если хотите)
```
session.screen0.toolbar.height:	0 
```

### toolbar.tools
убираем стрелочки с панели для переключения по рабочим столам
```
#session.screen0.toolbar.tools:	prevworkspace, workspacename, nextworkspace, iconbar, systemtray, clock
session.screen0.toolbar.tools:	workspacename, iconbar, systemtray, clock 
```

### tooltipDelay
избавляемся от всплывающей информации на панели
* [fluxbox disable mouse hover popup tooltip (Firefox only ?)](http://www.linuxquestions.org/questions/linux-software-2/fluxbox-disable-mouse-hover-popup-tooltip-firefox-only-898985/)
* [Close tooltip in Fluxbox](https://obgaoml.wordpress.com/2009/08/20/close-tooltip-in-fluxbox/)

```
#session.screen0.tooltipDelay: 500
session.screen0.tooltipDelay: -1 
```


## keys
* `~/.fluxbox/keys`

### OnDesktop|Toolbar Mouse4|5
Переключение столов колесиком не только по столу, но и панели
```
# scroll on the desktop to change workspaces
OnDesktop Mouse4 :PrevWorkspace
OnDesktop Mouse5 :NextWorkspace
# scroll on the toolbar to change current window
#OnToolbar Mouse4 :PrevWindow {static groups} (iconhidden=no)
#OnToolbar Mouse5 :NextWindow {static groups} (iconhidden=no)
OnToolbar Mouse4 :PrevWorkspace
OnToolbar Mouse5 :NextWorkspace
```

### toolbar.visible
Скрыть-показать flux-панель, кнопкой Win или Правым Win
* [Fluxbox hotkeys -- Problem with NextGroup](http://ubuntuforums.org/archive/index.php/t-1270777.html)
```
Menu 	:ToggleCmd {MacroCmd {SetResourceValue session.screen0.toolbar.visible false} {Reconfigure}} {MacroCmd {SetResourceValue session.screen0.toolbar.visible true} {Reconfigure}}
```
```
Super_R :ToggleCmd {MacroCmd {SetResourceValue session.screen0.toolbar.visible false} {Reconfigure}} {MacroCmd {SetResourceValue session.screen0.toolbar.visible true} {Reconfigure}}
```


## apps
* `~/.fluxbox/apps`

сделаем что бы дополнительные окна не отображались на панели задач (`[transient] engrampa`, к примеру, здесь речь про окна, появляющиеся при открытии архива (_Reading... Please wait..._), создать архив, окно "_О программе_")
```
[transient] (name=engrampa)
 [Hidden]   {yes}
[end]
```

## systray
* **убираем** трей для того что бы он отображался в других панелях.

дело в том, что панель во fluxbox чуть ли не "впаяна" в этот WM и когда даже если скроете панель или уберете трей из видимости - он будет все равно задействован и в подгружаемых панелях его не будет. Выход есть: пересобрать, без панели или с панелью и без поддержки systemtray. Для пересборки, к примеру, без systemtray:
* `--disable-systray` в `./configure`.

Так же имеется проверенная информация, как это дело выглядит в Debian, точнее пересборка пакета:

1. Устанавливаем зависимости необходимые для сборки fluxbox, переходим в /tmp, загружаем исходники и переходим в каталог с ними:
```
sudo apt-get build-dep fluxbox
cd /tmp/
apt-get source fluxbox
cd fluxbox-1.3.5/
```

2. Дописываем параметры сборки в файле:
 * `/tmp/fluxbox-1.3.5/debian/rules.d/010-configure-flags.mk`:
```
--- /tmp/010-configure-flags.mk	2015-08-03 22:27:42.597882983 +0300
+++ debian/rules.d/010-configure-flags.mk	2015-08-03 22:19:17.657905495 +0300
@@ -3,12 +3,14 @@
 DEB_CONFIGURE_EXTRA_FLAGS := \
 	--enable-nls \
 	--enable-xft \
 	--prefix=/usr \
 	--enable-shape \
 	--enable-fribidi \
+	--disable-systray \
+	--disable-toolbar \
 	--enable-xinerama \
 	--with-locale=/usr/share/fluxbox/nls \
 	--with-apps=$(DEB_CONFIGURE_SYSCONFDIR)/apps \
 	--with-keys=$(DEB_CONFIGURE_SYSCONFDIR)/keys \
 	--with-init=$(DEB_CONFIGURE_SYSCONFDIR)/init \
 	--with-overlay=$(DEB_CONFIGURE_SYSCONFDIR)/overlay \
```

3. Поднимаем версию пакета (потребуется ввести любое описание), собираем deb-пакет и устанавливаем его в систему:
```
dch -i
dpkg-buildpackage -rfakeroot -b
sudo dpkg -i /tmp/fluxbox_*.deb
```
