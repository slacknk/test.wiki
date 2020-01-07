## puNES - NES emulator

[![](https://s20.postimg.cc/3mzpo1im1/00screen_160615_144612.png)](https://postimg.cc/image/3mzpo1im1/)
[![](https://s20.postimg.cc/lebc2hy0p/screen_160610_155821.png)](https://postimg.cc/image/lebc2hy0p/)
[![](https://s20.postimg.cc/3wc9vo43d/screen-170514-233430.png)](https://postimg.cc/image/3wc9vo43d/)
[![](https://s20.postimg.cc/utcz9kapl/screen-170706-234528.png)](https://postimg.cc/image/utcz9kapl/)


* Эмулятор Nintendo Entertaiment System (NES)
* Лицензия: GPLv2

* Сайт: http://forums.nesdev.com/viewtopic.php?f=3&t=6928
  * Репозиторий исходного кода: https://github.com/punesemu/puNES
  * Скачать tar-архив, bin-, win-версию: https://github.com/punesemu/puNES/releases

**Особенности**:
* Есть возможность подключению мыши в качестве светового пистолета
* Если есть джостики и назначались кое-какие кнопки и хотите вырубить,- переназначить да можно, но в настройках, если посмотрите, можно подставить что бы для данного игрока не использовался gamepad
* Так же в настройках можно указать какому игроку какой джойстик использовать
* В режиме чит-кодов можно задействовать: CPU Ram , Game Genie , Pro Action Rocky
* Неособенность, но приятно, присутствует информационный блок снизу и область слева (v0.101) - отображает название игры / запущенного ROM'а (как в snes9x-gtk)

**Управление-хоткеи:**
* P - Пауза эмулятора с игрой
* Alt+A - В(ы)кл звук
* F1 - Сохранение состояния
* F4 - Загрузка последнего сохранения

**Скриншоты**:
* Duck Hunt ● Adventure Island II ● Darkwing Duck ● Captain America and the Avengers

[![](https://i.postimg.cc/sBxCn9yr/screen-160610-160022.png)](https://postimg.cc/sBxCn9yr)
[![](https://i.postimg.cc/QBCkHVgm/screen-160630-130232.png)](https://postimg.cc/QBCkHVgm)
[![](https://i.postimg.cc/NyLhWYcH/Darkwing-Duck-Advance-Rus-t2-000008.png)](https://postimg.cc/NyLhWYcH)
[![](https://i.postimg.cc/8Fcw1zsT/Captain-America-and-the-Avengers-U-T-Rus-Yaku.png)](https://postimg.cc/8Fcw1zsT)

* Addams Family, The ● Saiyuuki World 2 (Whomp'Em) ● Ys ● Mitsume ga Tooru [Fullscreen]

[![](https://i.postimg.cc/t1Jjrt7S/screen-170822-172513.png)](https://postimg.cc/t1Jjrt7S)
[![](https://i.postimg.cc/06QR3WFT/screen-170706-213119.png)](https://postimg.cc/06QR3WFT)
[![](https://i.postimg.cc/sBXXLLmN/screen-170514-234249.png)](https://postimg.cc/sBXXLLmN)
[![](https://i.postimg.cc/JGdvyxzd/Mitsume-ga-Tooru-180204-072659.png)](https://postimg.cc/JGdvyxzd)

**Сборка**:

* Для сборки из исходного кода необходим "[autoconf-archive](https://github.com/punesemu/puNES/issues/13)", но начиная с версии 0.102 сборка протекает без autoconf-archive, установленного в системе
```
AX_CXX_COMPILE_STDCXX_11(noext)
You need that package "autoconf-archive" is istalled.
```

* Qt: в последних версиях (0.104.39_git20190714.07bd6e59) программа по-умолчанию собирается на Qt5
  * версия 0.102_git20181013.5f9b2228 последняя на Qt4, если надо Qt5: `--enable-qt5`
  * версия 0.102_git20180914.72fb9261 послядняя на Qt4 и 5 со старым интерфейсом в опциях
  * что бы собрать Qt4, если надо и если позволяет исходный код можно попоробовать так (slack14.2):
```
--disable-qt5 \
--with-qt-include=/usr/lib${LIBDIRSUFFIX}/qt/include \
--with-qt-bin=/usr/lib${LIBDIRSUFFIX}/qt/bin \
--with-qt-lib=/usr/lib${LIBDIRSUFFIX}/qt/lib 
```

