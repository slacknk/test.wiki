## Fluxbox (a lightweight window manager)
Fluxbox - простой и минималистичный менеджер окон для X Window System, написанный на C++ и основанный на исходных кодах Blackbox.

[![](http://fluxbox.org/screenshots/screenshots_thumb/screenshot_tenner_thumb.png)](http://fluxbox.org/screenshots/)
[![](http://t15.deviantart.net/XOksWeazUTZ7ne3vKQhD3Sml9uo=/300x200/filters:fixed_height(100,100):origin()/pre14/8af8/th/pre/f/2014/327/9/3/greenish_fluxbox_by_xexpanderx-d87fhgm.png)](http://alexsson.hopto.me/?p=144)

**Описание**: https://packages.debian.org/sid/fluxbox
> Довольно сильно похож на blackbox, от которого и произошёл, но дополнен возможностями: оконные вкладки в стиле pwm, настраиваемая привязка клавиш, панель инструментов и панель иконок.

**Cайт**: http://fluxbox.org/

**Документация**: `man fluxbox`

**Fluxbox logo** and [graphics, icons, banners, etc](http://old.fluxbox.org/download/propaganda/)

**Установка** в различных дистрибутивах: [Packages - old.fluxbox-wiki](http://old.fluxbox-wiki.org/index.php?title=Packages)


**Ссылки** на различную документацию:
* On-line man на русском [OpenNET](http://www.opennet.ru/man.shtml?topic=fluxbox)
* [Docbook](http://fluxbox.sourceforge.net/docbook.php) | [En](http://fluxbox.sourceforge.net/docbook/en/html/book1.html) | [Ru](http://fluxbox.sourceforge.net/docbook/ru/html/book1.html)
* [Fluxbox Wiki](http://fluxbox-wiki.org/)
* [Arch Wiki - Fluxbox](https://wiki.archlinux.org/index.php/Fluxbox)
* [Debian Wiki](https://wiki.debian.org/FluxBox)
* [Gentoo Doc](https://www.gentoo.org/doc/ru/fluxbox-config.xml)
* [AgiliaWiki](http://wiki.agilialinux.ru/doku.php?do=search&id=flux)
* [SlackWiKi](http://www.slackwiki.com/Fluxbox_Newbie)
* [Статья на welinux.ru](http://welinux.ru/post/1044/)
* [ubuntuforums.org](http://ubuntuforums.org/showthread.php?t=617812) - HOWTO: The power of Fluxbox keys


**LiveCD/DVD** дистрибутивов через которые можно оценить fluxbox:
* [Page shows projects using fluxbox](http://old.fluxbox-wiki.org/index.php?title=InTheWild)
* [GParted Live](http://distrowatch.com/table.php?distribution=gparted)
* LinuxMint [Fluxbox CD (32-bit) 8 "Helena"](http://www.linuxmint.com/rel_helena_fluxbox.php), [9 "Isadora"](http://www.linuxmint.com/rel_isadora_fluxbox.php)
* Salix [13.1.2 "Fluxbox Live"](http://distrowatch.com/?newsid=06497)
* Slackel [1.0 "Fluxbox Live"](http://distrowatch.com/?newsid=08560)
* AgiliaLinux [x86 LiveCD Fluxbox](http://wiki.agilialinux.ru/distro/project/admin-flex-mini)
* Manjaro [Fluxbox 0.8.10](https://forum.manjaro.org/index.php?topic=14467.0) и т.д.


### Настройка
все конфигурационные файлы данного WM хранятся в `/usr/share/fluxbox/` и при первом запуске копируются для пользователя в `~/.fluxbox`. Файлы настроек:
* меню: `/usr/share/fluxbox/menu`
* меню окна: `/usr/share/fluxbox/windowmenu`
* сочетания клавиш: `/usr/share/fluxbox/keys`
* ресурсы: `/usr/share/fluxbox/init`
* локализации: `/usr/share/fluxbox/nls`

Про то какие за что отвечают хорошо описано и объяснено в [ArchWiKi](https://wiki.archlinux.org/index.php/Fluxbox_%28%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9%29#.D0.9D.D0.B0.D1.81.D1.82.D1.80.D0.BE.D0.B9.D0.BA.D0.B0). Информация в ссылках по отдельным файлам настроек из `/usr/share/fluxbox/`:
* menu: http://fluxbox.org/help/man-fluxbox-menu.php
  * http://fluxbox.sourceforge.net/docs/en/newdoc.menuedit.php
  * http://old.fluxbox-wiki.org/index.php?title=Editing_the_windowmenu
  * http://fluxbox-wiki.org/category/howtos/en/Editing_the_menu.html
* init: http://fluxbox-wiki.org/category/howtos/en/Editing_the_init_file.html
  * http://old.fluxbox-wiki.org/index.php?title=Editing_the_init_file
  * [Пояснения по init на unixforum](http://unixforum.org/index.php?s=0e614f7ce76baa1bc24e81e121266b65&showtopic=11471&view=findpost&p=1147146)
* apps: http://fluxbox-wiki.org/category/howtos/en/Editing_the_apps_file.html
  * http://old.fluxbox-wiki.org/index.php?title=Editing_the_apps_file
* keys: http://old.fluxbox-wiki.org/index.php?title=Keyboard_shortcuts

***

Все что ниже расписано, в последующих пунктах оно испробовано и проверено на Fluxbox-**1.3.7** (и выше), так, на всякий случай, потому что вот к примеру, раньше группировка окон в табы, через файл `groups` проворачивалось, сейчас все через `apps` можно сделать и т.д.
