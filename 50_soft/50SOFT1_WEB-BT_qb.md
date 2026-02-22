# qBittorrent (a BitTorrent client in Qt)
![](https://a.fsdn.com/allura/p/qbittorrent/icon?1443565298) qBittorrent:
Free and reliable P2P Bittorrent client

qBittorrent - BitTorrent-клиент, написанный на С++ , использующий фреймворк Qt и библиотеку libtorrent-rasterbar. В данном клиенте так же присутствует и веб-интерфейс для демона qb (_-nox_, или _-nogui_ зовется), еще из функционала есть ограничитель по скорости, который включается кликом по кнопке, либо по расписанию, есть rss-читалка/клиент и многое другое. 
* Лицензия: GNU General Public License version 2.0 (_GPLv2_)
* Ссылки: [Web Site](http://www.qbittorrent.org/) | [GitHub](https://github.com/qbittorrent/qBittorrent) | [SourceForge](https://sourceforge.net/projects/qbittorrent/) | [FAQ](https://github.com/qbittorrent/qBittorrent/wiki)

[![](https://s20.postimg.cc/kx20cvf21/screen_170121_204049.png)](https://postimg.cc/image/kx20cvf21/)
[![](https://s20.postimg.cc/eups8n189/screen_170107_063417.png)](https://postimg.cc/image/eups8n189/)
[![](https://s20.postimg.cc/wty8b36d5/screen_170121_235338.png)](https://postimg.cc/image/wty8b36d5/)

**Настройки**, конфигурационные файлы настроек:
* `~/.config/qBittorrent/` - .conf-файлы, настройки
* `~/.local/share/data/qBittorrent/` - различный кэш, в том числе торрент файлы, кот.добавлены в клиент
* `~/.cache/qBittorrent/` - кэш для rss-клиента и прочего (надо смотреть)


## Установка

### Slackware
* Cобранный пакет из репозитория [AlienBOB](http://bear.alienbase.nl/mirrors/people/alien/sbrepos/14.2/x86_64/qbittorrent/) (32 и 64 имеются), н-р: 
  * `# slackpkg install libtorrent-rasterbar qbittorrent`

* Сборка из исходников ([_SBo](https://slackbuilds.org/result/?search=qbittorrent&sv=)) 
  * 14.2_SBo-**qt5**: https://slackbuilds.org/repository/14.2/network/qbittorrent-qt5/
  * 14.2_SBo-**qt4**: `# sbopkg -Bki "libtorrent-rasterbar qbittorrent"`
  * 15.0_SBo-**qt5**: `# sbopkg -Bki "libtorrent2 qbittorrent"`

### Ubuntu
* В репозиториях данного дистрибутива пакет имеется
  * `$ sudo apt install qbittorrent`
* но если хочется последнюю версию или разрабатываемую 
  * https://launchpad.net/~qbittorrent-team
```
$ sudo add-apt-repository ppa:qbittorrent-team/qbittorrent-stable
$ sudo apt-get update
$ sudo apt-get install qbittorrent
```

### Другие дистрибутивы и ОС
* [Downloads / Other Binary Packages](https://www.qbittorrent.org/download.php)


## Зависимость: libtorrent-rasterbar
как известно https://github.com/qbittorrent/qBittorrent :
> a bittorrent client programmed in C++ / Qt that uses libtorrent (sometimes called libtorrent-rasterbar) by Arvid Norberg

так вот, для тех кто ставит qb пакет непонятно откуда взятый и собранный с **libtorrent-rasterbar** отличным от того, который у Вас в системе - последствия могу совершенно быть непредсказуемыми.

Все это к чему, если же вот просто обновим `libtorrent-rasterbar` (1.0.10), а `qbittorrent` (3.3.10) решим что потом обновим, когда выйдет новая версия, все перезапустим само-собой и продолжим пользоваться клиентом и на данном примере как выяснилось: 
* torrent'ы, которые добавились и даже какие-то закачались, потом после перезапуска обнаружилось, что их нет в клиенте и даже в папке настроек qb данные торренты были, но они были какими-то чуть ли не "битыми", и именно те, которые добавляли после обновления библиотеки. 
* Пересобрав qb с новым libtorrent-rasterbar, торренты конечно пришлось передобавить, но только после этого все теперь на месте и сохраняется после перезапуска.


## Прокси-сервер
Если перестал работать анонс скачанного или отданного на трекере на котором Вы зарегистрированы, и в выбранном Торренте по клику на кнопку трекеры значится: _Не работает_, то на помощь может прийти **Tor**. Просто поставьте tor-сервис/сервер и запустите его, в настройках qb укажите:
* Настройки - Соединение - Прокси-сервер - Тип: 
  * Сервер SOCKS5 / Хост: 127.0.0.1 / Порт: 9050
  * и галочку только на _Использовать прокси только для торрентов_ (-Применить -Ок)

[![](https://s20.postimg.cc/r197x7kjd/screen-170326-010609.png)](https://postimg.cc/image/r197x7kjd/) (qbittorrent-3.3.11 / tor-0.2.9.10)

На всякий случай конфиг, хоть он и дефолтный, но с ним работает точно:
```
$ grep -v '^$\|^#'   /etc/tor/torrc
SOCKSPort 127.0.0.1:9050 # what port to open for local application connections
Log notice file /var/log/tor/tor.log
RunAsDaemon 1
DataDirectory /var/lib/tor
User tor
PidFile /var/run/tor/tor.pid
```

## Возможности
Поговорим о плюсах данного клиента (qbittorrent-3.3.11):
* Нормально работает с популярным трекерами;
* Возможность (пере)создания дерева, где хранились файлы торрентов до удаления не через клиент;
* Есть возможность перезакачать файлы заново (пройдя перепроверку имеющихся уже файлов на диске);
* Может корректно удалять, как торрент, так и все содержимое что он в себя включал (на выбор);
* Имеется строка поиска в окне клиента для поиска по имени файла или торрента в раздачах;
* Присутствует возможность включения в настройках добавления приписки к незавершенным файлам из торрентов, н-р: `NAME - NAME.!qB`;
* В настройках можно прописать работу через прокси-сервер - указав его адрес-порт;
* Можно включить журнал - прописывание и сохранение логов работы клиента;
* Возможность управления данным клиентом, его загрузками через веб-интерфейс;
* Ограничитель по скорости, который можно как во всем клиенте, так и для кнопки задать + скорость по расписанию;
* В самом клиенте есть RSS-читалка;
* Торрент-раздачу, которая была удалена с трекера или была обновлена, с намеком на то что раздача ей не требуется и желательно обновить контент у себя локально, в клиенте слева в трекерах см. на ошибку - qb подсветит подозрительные торренты, как "С ошибкой";
* Сохранение торрентов и оригинальных имен или хотя бы читаемых для пользователя/человека
  * в настройках - загрузки - Копировать торрент-файлы в: указываем куда сохранять копии торрент-файлов и имена будут читаемы
  * здесь обращаю Ваше внимание, если торрент-файлы сохраняются, как мы указали выше, то при удалении торрентов из клиента они не удаляются, там где указали сохранять (qb_3.3.11)


## Default port 8999 issue
* [Default port 8999 issue](https://github.com/qbittorrent/qBittorrent/issues/10341) - CLOSED
> Stop using default port 8999. Instead set a random port on installation. If there are more than 1 user on same IP using same port it will cause port conflicts. If someone using lets say two desktop and they haven't changed the port on qbittorrent then there'll also be port conflicts. So please change this default port and set something random like other clients out there.
>> Yes, and the randomized port should be in the 49160-65534 range to avoid conflicts, which every guide to optimizing Bittorrent recommends.

## Status
* [Status of all torrents stuck at [F] Downloading](https://github.com/qbittorrent/qBittorrent/issues/7628) - CLOSED
