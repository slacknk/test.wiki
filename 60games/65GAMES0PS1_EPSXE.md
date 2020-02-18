# PS1: ePSXe Linux

[![](http://www.epsxe.com/images/right_banner.jpg)](http://www.epsxe.com/) ePSXe (enhanced psx emulator) - эмулятор PlayStaytion / PS1 / PSOne / PSX. Помимо Windows-версии существует и Native-версия для Linux (готовые бинарники). [ePSXe Downloads](http://www.epsxe.com/download.php) (ePSXe vX.x.y Linux - ePSXe executable (Linux 32-64bits))

[![](https://s20.postimg.cc/4tsz73hjt/screen-180102-212654.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/xjfv3qt9l/screen-180102-212541.png)](https://postimg.cc/image/xjfv3qt9l/)
[![](https://s20.postimg.cc/44a6uq9ah/screen-180102-212732.png)](https://postimg.cc/image/44a6uq9ah/)


## Установка
Скачиваете, распаковываете, проходите в каталог в который распаковали и запускаете 
```
./epsxe*
```
### libtinfo - ePSXe v2.0.5 Linux x64
Для запуска скорей всего потребуется данная библиотека (ePSXe v2.0.5 Linux x64).

#### Slackware
`libtinfo` найти можно в alien-репозитории: [libtinfo-5-x86_64-1alien](http://slackware.uk/people/alien/sbrepos/current/x86_64/libtinfo/).
* И тут информация для размышления, из `doinst.sh`:
```
( cd usr/lib64 ; rm -rf libtinfo.so )
( cd usr/lib64 ; ln -sf libtinfo.so.5 libtinfo.so )
( cd usr/lib64 ; rm -rf libtinfo.so.5 )
( cd usr/lib64 ; ln -sf libncursesw.so.5 libtinfo.so.5 )
```
#### Др.дистрибутивы
если по каким-то причинам у Вас в репозитории нет данного пакета, то есть вот такой еще способ, точнее, просто собрать и поставить `libtinfo`

1. Загружаем исходники: [ncurses](https://ftp.gnu.org/pub/gnu/ncurses/) (5.7).
1. Собираем: `./configure --prefix=/usr --with-shared --with-termlib --without-normal --without-debug && make`
1. и с правами root: `# cp lib/libtinf* /usr/lib`

## Настройка

### Overscan
* Config - Video - Misc: Overscan
что бы отключить данное в Overscan Top и Bottom прописываем: `0`, перезапускаем эмулятор - проверяем.

### Быстрая работа эмулятора
В первую очередь проходим в Options - CPU Overclocking и выставляем `1`.

Если часто пользуетесь паузой игрового процесса через работу эмулятора - клавишей Esc, то наверняка могли заметить, что при дефолтных настройках игра начинает как-то быстро работать, здесь помочь могут настройки звукового плагина, выставим следующие:
* Config - Sound - ePSXe SPU Core:
  * Sound Latency: 0: 500ms
  * Sound Effects: 1: Sound but no reverb/filters
