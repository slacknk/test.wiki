# Opera (a fast, secure, and user-friendly web browser)
**Opera** - веб-браузер, как заявлено разработчиками: удобный, безопасный, быстрый. В последних версиях имеются свои особенности, так например в версии **45.0.2552.881** она идет со 
* [встроенным блокировщиком рекламы](https://blogs.opera.com/russia/2016/05/vstroenny-blokirovchik-reklamy-v-opera/), 
* возможностью «выносить» [видео из вкладки на экран компьютера](http://blogs.opera.com/russia/2016/05/v-opera-dlya-kompyuterov-teper-mozhno-vynosit-video-iz-vkladki/), 
* функцией экономии батареи 
* и бесплатным VPN.

**Лицензия**: исходный код закрыт, но бинарники или уже собранные пакеты свободны для загрузки и установки на компьютер пользователя бесплатно
* Section: non-free/web | End user license agreement (“EULA”).

[![](http://www-static.operacdn.com/static-heap/11/11bb20439edcccff33dbfa6df6f4c9ad564f91e4/logo-header-opera.png)](http://www.opera.com/ru/computer/features) **Homepage**: http://www.opera.com/ru

* [Расширения - Дополнения Opera](https://addons.opera.com/ru/extensions/) - Сайт для установки различных расширений в Opera

[![](http://www-static.operacdn.com/static-heap/08/0877bdc951514c765938ba5cb7b1b76389a4db40/opera-for-linux-computers.png)](http://www.opera.com/ru/computer)


## Версии
Версии и ссылки на них:
* [opera](http://www.opera.com/ru/computer/linux) (opera-stable) - основная ветка opera, релизные версии
* [opera-dev](http://www.opera.com/ru/computer/beta) (-developer и -beta) - версии opera c экспериментальными функциями, которые возможно будут включены в следующий релиз
* [opera-next](http://ftp.opera.com/pub/opera/linux/1216/) (-legacy) - старая версия opera и последняя версия его 12.16-1860, увы не поддерживаемая разработчиками, здесь имеется в виду угроза безопасности и некорректное отображение веб-страниц, но в этой версии большинство находит все то за что полюбили opera: внешний вид, шрифты и т.д.


## Установка
в репозиториях некоторых дистрибутивов можно найти билды для сборки в пакет и установку
* в ссылках выше указаны страницы для загрузки DEB и RPM пакетов
* Arch Linux - Community: [opera](https://www.archlinux.org/packages/?q=opera) + [opera-ffmpeg-codecs](https://www.archlinux.org/packages/?q=opera-ffmpeg-codecs)
* [How to Install Latest Opera 51 Browser](https://www.tecmint.com/install-opera-browser-in-linux/) in For RHEL/CentOS and Fedora | Debian/Ubuntu and Linux Mint


#### RHEL/CentOS/Fedora:
```
$ wget http://download4.operacdn.com/ftp/pub/opera/desktop/51.0.2830.34/linux/opera-stable_51.0.2830.34_amd64.rpm
$ sudo yum install opera-stable_51.0.2830.34_amd64.rpm
```

#### Linux Mint/Ubuntu/Debian:
```
$ $ wget http://download4.operacdn.com/ftp/pub/opera/desktop/51.0.2830.34/linux/opera-stable_51.0.2830.34_amd64.deb
$ sudo dpkg -i opera-stable_51.0.2830.34_amd64.deb 
$ sudo apt install -f
```

### Slackware:

* [ruario/latest-opera](https://gist.github.com/ruario/9673860) - script will find the latest Opera stable binary package, downloads and repackage it into Slackware format
* SBo: https://slackbuilds.org/result/?search=opera&sv=

#### slack14.1_SBo:
```
# sbopkg -Bki "opera"
# sbopkg -Bki "opera-next"
```

#### slack14.2_SBo:
```
# sbopkg -Bki "opera opera-ffmpeg-codecs"
# sbopkg -Bki "opera-developer opera-developer-ffmpeg-codecs"
# sbopkg -Bki "opera-legacy"
```

## opera-ffmpeg-codecs
opera-ffmpeg-codecs (libffmpeg.so) - Extra ffmpeg codec for Opera browser
* This will add H.264 support
> Additional support for proprietary codecs for Opera

Opera в себе не несет, данный модуль: **libffmpeg.so**, который дает поддержку (полную) над HTML5, надо собирать или можно уже взять готовый libffmpeg.so из какого-нибудь пакета и "подсунуть" Opera. Полный путь до libffmpeg.so:
* `/Каталог_Opera/lib_extra/libffmpeg.so`
  * н-р: `/opt/opera/lib_extra/libffmpeg.so`

Установка: [Slackware-14.2](https://slackbuilds.org/repository/14.2/multimedia/opera-ffmpeg-codecs/) | [Arch](https://www.archlinux.org/packages/?q=opera-ffmpeg-codecs)

* Для проверки работы:
  * [YouTube HTML5 Video Player](https://www.youtube.com/html5)
  * [HTML5 tests - video](https://www.quirksmode.org/html5/tests/video.html)


## Синхронизация
Синхронизация данных, учетная запись в Opera:
* [FAQ](http://www.opera.com/ru/help/account) - Ответы на вопросы об учетных записях Opera
* [Вход и управление](https://auth.opera.com/) данными, там же и сброс

### Замечания по синхронизации (45.0.2552.881):
* Если Вы пользуйтесь учеткой для синхронизации закладок, паролей на нескольких машинах на которых установлена Opera (допустим на одной установлен Lin, на др. Win), то старайтесь что бы версия Opera была одинаковая там-и-там. Иначе, как было замечено, вы просто не запустите Opera или не войдете в учетку корректно, если получится войти на машине, где Opera-старая, то уже на той машине, где она будет более новая может не получиться - opera будет пытаться запуститься через раз, но так и не запустится, либо запустится через ряд перезагрузок, но опять таки где-то что-то возможно пойдет не так. Это так, просто замечание, заметка.

* Если чувствуете что на какой-то машине не можете постоянно обновлять Opera или как на Win она у Вас в фоне обновляется: попробуйте поставить стартовой страницей `opera://about/` и что бы при старте стартовала именно эта страница, что бы браузер нашел обновления для себя, прежде чем приступал к синхронизации тем самым, обновитесь и перезапустите Opera


## Запуск
т.к. последняя opera базируется на движке Chrome, то возможны различные ключи запуска, как и у chrome

### Версия
Узнаем версию
```
$ opera --version
45.0.2552.881
```

### Связка ключей по умолчанию
Избавимся/откажемся от окна об сохранении паролей, что бы не создавать и не сохранять пароли под gnome-учеткой:
```
$ opera--disable-save-password-bubble --password-store=basic
```

### disk-cache
Зададим размер кэша (256 Мбайт в байтах) и что бы он хранился в `/tmp/ИМЯ-Пользователя.opera`, предварительно, не забудьте создать каталог:
```
$ mkdir -p /tmp/${USER}.opera
$ opera --disk-cache-size=268435456 --disk-cache-dir=/tmp/${USER}.opera
```

* Доп.информация:
  * [Перенос профиля Google Chrome в другую папку, нюансы](https://habrahabr.ru/post/148880/)
  * [Как перенести РАЗ И НАВСЕГДА профиль и кэш Хрома в другое место?](https://productforums.google.com/forum/#!topic/chrome-ru/VWbU5cLPZz4)

* Полезные ссылки/настройки/выводы информации:
  * `opera://about/`
  * `opera://gpu/`
  * `opera://settings/`
  * `opera://settings/passwords`
  * https://www.youtube.com/html5
  * https://html5test.com/
