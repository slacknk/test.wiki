# wmctrl (interact with a EWMH/NetWM compatible X WM)
wmctrl - консольная утилита для управления окнами в оконных менеджерах из командной строки / командами. Лицензия: GNU General Public License (GPL). Сайт: http://tripie.sweb.cz/utils/wmctrl/

Совместим/а:
```
openbox >= 3
fluxbox >= 0.9.6
xfce >= 4
kwin (the default WM for KDE)
metacity (the default WM for GNOME)
enlightenment >= 0.16.6
pekwm
icewm
fvwm >= 2.5
window maker >= 0.91
blackbox >= 0.70
sawfish
waimea
matchbox
```

**Установка**:
* данная программа имеется в большинстве дистрибутивов
  * Debian / Ubuntu / Mint `# apt-get install wmctrl`
  * Slackware / _SBo `# sbopkg -Bki wmctrl`

**Доп.ссылки**:
* [Управление оконным менеджером из командной строки](http://zenway.ru/page/wmctrl)
* [Запуск любого приложения на нужном рабочем столе](https://the-bosha.ru/2010/01/10/firefox-on-need-wspace/)
* [Убираем заголовки у максимизированных окон и добавляем кнопки для управления активными окнами в xfce4](https://the-bosha.ru/2014/03/16/ubiraem-zagolovki-u-maksimizirovannyih-okon-i-dobavlyaem-knopki-dlya-upravleniya-aktivnyimi-oknami-v-xfce4/)
* [quake-style терминал с помощью wmctrl на замену yeahconsole](http://muhas.ru/?p=143)
* [Переключение окон c помощью dmenu и wmctrl](http://muhas.ru/?p=182)
* [Расположение окон в fluxbox с помошью wmctrl](http://welinux.ru/post/7197/)


## Настройка и использование
Как получить название окна (Window name):
* Fluxbox: `$ xprop WM_CLASS|cut -d \" -f 2|xmessage -file - -center`
* Openbox: `$ obxprop | grep ^_OB | xmessage -file - -center`

Cделать окно Opera активным, переключиться из него в терминале и с другого рабочего стола:
* `$ wmctrl -a opera`

Cделаем окно во весь экран / распахнутым:
* `$ wmctrl -r opera -b toggle,maximized_vert,maximized_horz`

Еще парочка примеров:
* https://askubuntu.com/questions/703628/how-to-close-minimize-and-maximize-a-specified-window-from-terminal
