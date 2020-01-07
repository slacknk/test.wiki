# Multi-System Emulator: Mednafen

[![](https://a.fsdn.com/con/app/proj/mednafen/screenshots/astal.png/182/137/1) ![](https://a.fsdn.com/con/app/proj/mednafen/screenshots/skullmonkeys.png/182/137/1) ![](https://a.fsdn.com/con/app/proj/mednafen/screenshots/ys.png/182/137/1)](https://sourceforge.net/projects/mednafen/)

Mednafen - мультисистемный _консольный_ игровой эмулятор с поддержкой OpenGL и SDL. Способен эмулировать большое количество игровых платформ, среди которых можно отметить Atari Lynx, Famicom, NES - NTSC -PAL, GameBoy -Color -Advance, Neo Geo Pocket -Color, PC-FX, PC Engine / TurboGrafx 16 -CD, SuperGrafx, WonderSwan -Color и даже PS1. Лицензия: GPLv2.

* Ссылки: [Mednafen Web Site](https://mednafen.github.io/) | [sf.net](https://sourceforge.net/projects/mednafen/) ![](https://a.fsdn.com/allura/p/mednafen/icon?1484290738)
* Документация про что как запускать: [General Documentation](https://mednafen.github.io/documentation/)


## Установка
* имеется в большинстве репозиториев различных дистрибутивов
* исходники могут быть найдены на [sf.net](https://sourceforge.net/projects/mednafen/files/) и [mednafen.github.io](https://mednafen.github.io/releases/)


## Запуск
* `mednafen [КЛЮЧ]... [ФАЙЛ]`

1. Простой запуск, что бы посмотреть
```
$ mednafen /Полный/путь/до/ROM.файлы
```
2. Дальше уже F1 и настраиваете под себя [управление](https://mednafen.github.io/documentation/#Section_key_assignments) (F3) и прочее

### Звук: pulse
сделаем вывод через pulse - в конфиге:
```
;Выбрать устройство вывода звука.
sound.device pulse
```
