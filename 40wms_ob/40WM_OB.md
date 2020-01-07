## Openbox - свободный менеджер окон для X Window System
легкий и гибкий в настройке оконный менеджер, поддерживающий большинство стандартных функций. 

![](https://www.salixos.org/img/Openbox.png) Сайт: [Openbox Website](http://openbox.org/wiki/Main_Page) | Лицензия: [GPLv2](http://git.openbox.org/?p=mikachu/openbox.git;a=blob;f=COPYING;h=d60c31a97a544b53039088d14fe9114583c0efc3;hb=HEAD).

[![](https://crunchbang.org/images/screenshot-openbox-menu_thumb.png)](http://crunchbang.org/about/)

**Описание**: данный оконный менеджер действительно прост, надо только разобраться что к чему. Настройки, а точнее конфиги его хранятся в `~/.config/openbox/` и там всего-навсего 4 файла (ob_3.6.1): _autostart_, _menu.xml_, _rc.xml_, _environment_, из названий примерно видно какой за что отвечает, последний же, rc.xml служит для настройки окон, отдельных приложений, в нем прописывается выбранная тема и т.д.

* Когда что-то исправили в rc.xml и хотите посмотреть на результат - обновите конфигурацию и тем самым примените текущие настройки: 
```
$ openbox --reconfigure
```

* Для настройки же этого WM необязательно самостоятельно править xml-конфиги, есть специальные программы которые могут облегчить правку и подстраховать от случайных ошибок с вашей стороны при правке конфигов. Одни из этих спец.программ:
  * obconf - программа, которая служит для выбора темы окон в Ob, может задать количество раб.столов и т.д.;
  * obkey - программа для настройки сочетаний клавиш;
  * obmenu - редактор меню для Openbox, графическое приложение.

**Live**-дистрибутивы, через которые можно посмотреть, попробовать Ob:
* [CrunchBang Linux 11 "Waldorf"](http://crunchbang.org/download/)
* [BunsenLabs Linux](https://www.bunsenlabs.org/) - [Обои, скриншоты и темы](http://bunsenlabs.deviantart.com/) из этого дистрибутива
* [Slackel 6.0.3 "Live Openbox"](http://www.slackel.gr/) - Обзор на [zenway.ru](http://zenway.ru/page/slackel-603-live-openbox)
* [Manjaro Openbox](http://sourceforge.net/projects/manjarolinux/files/community/Openbox/) - Обзор на [zenway.ru](http://zenway.ru/page/manjarolite)
* [manjaro-lxqt-0.8.13](http://sourceforge.net/projects/manjarodev/files/users/esclapion/lxqt/2015-07/)- openbox в lxqt
* AgiliaLinux 8.1.1.1

Еще **ссылки**:
* Викиучебник: [Action](https://ru.wikibooks.org/wiki/OpenBox_Action), [Bindings](https://ru.wikibooks.org/wiki/OpenBox_Bindings), [rc.xml](https://ru.wikibooks.org/wiki/OpenBox_rc.xml)
* Полезная информация по настройке: [ArchWiKi](https://wiki.archlinux.org/index.php/Openbox_%28%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9%29), [DebianWiKi](https://wiki.debian.org/ru/Openbox)
* Темы Ob на [box-look.org](http://box-look.org/index.php?xcontentmode=7402)
* Темы и скриншоты на [dArt](http://openbox-users.deviantart.com/)
* Пояснения к содержимому файлов тем: [Help:Themes](http://openbox.org/wiki/Help:Themes)


### Conky в Ob
Если в Ob используете conky с параметром:
```
own_window_type 	override
```
и после `openbox --restart` замечаете, что conky у Вас по слою находится выше окон, то есть следующее решение:

* как сделаете `--restart` попробуте послать перезапуск conky: `killall -SIGUSR1 conky`
```
openbox --reconfigure && openbox --restart && [ ! -z `pgrep -f 'conky -c'` ] && killall -SIGUSR1 conky
```

* Или используйте с параметром: `own_window_type 	desktop`
  * но это не совсем то и окна Ob будут чувствовать conky как окно, а не как с `override`
