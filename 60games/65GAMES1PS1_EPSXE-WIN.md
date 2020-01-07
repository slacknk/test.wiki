# PS1: ePSXe Windows [WINE]

Неплохо работающий эмулятор, ePSXe по графике благодаря плагиная с которыми он работает один из лучших, так же если у вас в Lin-версии ePSXe - gamepad не находится, попробуйте данный через WINE, да через него ePSXe лучше работает, чем для Lin.

[![](http://storage5.static.itmages.ru/i/14/0503/s_1399088203_8009890_695dc31261.jpg)](https://postimg.cc/image/4tsz73hjt/)
[![](http://storage9.static.itmages.ru/i/14/0503/s_1399086461_4697552_07ff1f43dd.png)](https://postimg.cc/image/4tsz73hjt/)
[![](http://storage3.static.itmages.ru/i/15/0313/s_1426282072_5103697_891d31b6d8.png)](https://postimg.cc/image/4tsz73hjt/)

Сравнение:
ePSXe-gpuPeteD3D.dll: Изображение
PCSX-Pete: Изображение
(WRC)

Настройки, которые подойдут для большинства игр:

[![](https://s20.postimg.cc/41w5gfd2x/games_emul_epsxe160_140129_SHill_D3_D_DX7.jpg)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/41w5gfd2x/games_emul_epsxe160_140129_SHill_D3_D_DX7.jpg)](https://postimg.cc/image/4tsz73hjt/)


### Рекомендации:

* По сохранениям с карты памяти: следите , что бы у Вас было свободное место на разделе, где лежит Ваш каталог с эмулятором, а иначе просто потеряете свои сохранения, он что-то там запишет, а в итоге ничего и тем самым еще убьете свои сохранения и причем ВСЕ;
  * Так же и по сохранениям самого эмулятора (F1-F3 | Save-LoadState) - следите за свободным местом, тут правда Вы получите, неработающем сохранение для одной игры, но все равно печально;
* Не рекомендую закрывать окно с работающей игрой, лучше перед этим нажмите Esc и только после это закройте окно программы. Чревато просто зависанием, а далее тормозами, если запустите ePSXe новый, если же такое случилось, `pkill -9 wine` (так же ` pkill -9 ePSXe `) может спасти или перезагрузка;
* Гипернация, было замечено, если ее делать с открытым окном программы, то после возвращения из спячки эмулятор под wine будет тормозить, тут только можно посоветовать сохраниться и перезапустить программу и по-новой съэмулировать образ игры;

* **.desktop-файл**. Если знаете, что такое desktop-файл и хотите его создать на панели или в меню для быстрого запуска программы, то вот примерное содержимое рабочего листинга:
```
[Desktop Entry]
Version=1.0
Type=Application
Name=ePSXe
Exec=env WINEPREFIX="/home/USER/.wine" wine C:\Путь\в\WINE\где\лежит\ePSXe.exe
Icon=/Полный/путь/до/изображения.png
Path=/home/USER/.wine/dosdevices/c:/Путь/до/папки/ePSXe
Terminal=false
StartupNotify=false
```

* **Cheats**. Для тех кто любит коды, еще к мощи данного эмулятора можно отнести использование чит-кодов, ссылки ниже ответят на ваши вопросы, как дело это провернуть:
  * [ePSXe 1.8.0 Cheats | Next Generation Emulation Forum](https://www.ngemu.com/threads/epsxe-1-8-0-cheats.153050/#post-2072428)
  * [Epsxe 1.8 / 1.9 Cheats Tutorial | YouTube](https://www.youtube.com/watch?v=OAdF1xMjBxA)


## Установка и запуск

1. для начала устанавливаем WINE ( # aptitude install wine )
2. загружаем последнюю версию ePSXe для Windows: [ePSXe Downloads](http://www.epsxe.com/download.php)
3. Как загрузим - Распаковываем. Запуск: просто переходим в каталог , где у нас лежит распакованное и запускаем


# Настройка


## BIOS: Установка и запуск
* Закидываем в каталог ./bios - BIOS-PS1, вид он имеет что-то типа SCPH1001.BIN. Еще хотелось бы отметить, что в последних версиях ePSXE 2.X.x, данный эмулятор поставляется с эмуляцие/симуляцией BIOS, но вот если будете данный использовать - save'ы могут быть не совместимы и еще на некоторых форумах отмечена неточность эмуляции с ним, но сами смотрите, в принципе для первого знакомства его вполне хватить может.
* Если не запускается BIOS (File - Run BIOS), пишет ошибку: `* cdrom not found,` то попробуйте выбрать другой Cdrom Plugin, например: ePSXe CDR ASPI core 1.7.0


## Управление

### Gamepad через WINE
* С Джойстиком, возможны глюки, просто стрелка влево зажата и все, справиться можно с этими разными способами, к примеру: сначала подключим джойстик, запустим эмулятор, зайдем в настройки его и увидем, что там где бы вы не назначали управление постоянно влево жмется, выходим из настроек, откл. и подкл. usb-провод джойстика и опять в настройки - все прекрасно должно настроиться;
* Если не получается, то что выше написано делайте через AntiMicro профиль и там забивайте хоткеи

[![](https://s20.postimg.cc/47hyicmex/screen_160816_224114.png)](https://postimg.cc/image/4tsz73hjt/) - ePSXe-2.0.5 - Конфигурация геймпада

### Основные hotkeys
* F1 - Сохранение
* F3 - Загрузка
* F4 - On/Off framelimit
* Del - показать/скрыть FPS
* Esc - Пауза эмулятора, выход в главное окно, настройки когда диск подгружен изменить нельзя, но диск сменить можно или cheat-код

### Player 1
* ← ↑ → ↓ - Влево, Вверх, Вправо, Вниз - соотв.стрелки на клавиатуре
* start - V
* select - C
* ✖ - Z
* ● - X
* ■ - S
* ▲ - D
* R1 - R
* L1 - W
* R2 - T
* L2 - E

### LightGun
LightGun == Мышь - задействуем подключенную мышь в качестве (эмуляция) СветовогоПистолета для PS1.

[![](http://i056.radikal.ru/1507/af/68d9ef80092et.jpg)](radikal.ru/fp/bd69d5dd50784f099dfb38f72f7e0b6c) 
[![](http://s019.radikal.ru/i606/1507/94/fbe94577f062t.jpg)](https://radikal.ru/fp/181a52ce951441b5b8a8874557e5e2ef) 
[![](http://s58.radikal.ru/i162/1507/f9/3ad63b42914ct.jpg)](http://radikal.ru/fp/85fcdd3599494b1bb1dbf2026a3f96e9) 

Меню:ePSXe - Config -> Game Pad -> Port 1 -> Pad 1
* и выбираем в выпадающем меню: "[SLEH-0007] Namco G-con45/digital(F5)"

Затем уже все зависит от вашей игры и там надо настраивать, и в первую очередь - это калибровка. Так например для игры **Time Crisis** что бы стрелять точно - запускаем игру, нажимаем "start" на геймпаде и сразу после нажимаем "F5", переходим полностью на управление мышью, которая эмулирует LaserGun, стреляем в опции, затем в калибровку, и на желтом экране стреляем точно в центр мишени.

Управление мышью:
* ЛКМ - Выстрел (для Меню: Да)
* ПКМ - Выглянуть из укрытия (для Меню: Нет)


## Звук
По звуку можно порекомендовать плагин: Eternal SPU Plugin 1.50 (spuEternal.dll)
* если будет хрип попробуйте настройки выставить как вот здесь:

[![](http://www.emu-land.net/forum/index.php?action=dlattach;topic=41796.0;attach=29004;image)](http://www.emu-land.net/forum/index.php?topic=41796.0)

* Еще было замечено, то что из-за плагина может картинка фризиться на каких-то версиях epsxe, так н-р такое дело происходит в CTR и плагин, такой как P.E.Op.S. DSound Plugin будет здесь решением:
  * [How to make Crash Team Racing work on ePSXe | YouTube](http://www.youtube.com/watch?v=TTwPaHUIjtQ)


## Видео
> Какой video-plugin выбрать?

Для начала стоит отметить все плагины закидываются в каталог `plugins/`, в том числе и звука, и видео. На какой же выбрать:
* [gpuPeteD3D](http://www.pbernert.com/html/gpu.htm#OGL), его найти можно в виде dll-файла, он-то нам и нужен, что-то типа: gpuPeteD3D.dll - закидываем в каталог plugins;
* [P.E.Op.S. OpenGL](https://sourceforge.net/projects/peops/files/peopsopenglgpu/P.E.Op.S.%20OpenGL%20GPU%201.78/), если с плагином выше у Вас звук притормаживать в некоторых местах, попробуйте данный;
* [P.E.Op.S. Soft Driver Refresh](http://ngemu.com/threads/p-e-op-s-soft-driver-refresh.202433/)
* и Pete's OpenGL Driver 1.77 (gpuPeteOpenGL.dll), собственно это тот который подойдет для большинства, если у вас не epsxe_2.0 с epsxe-gpu-core, но за счет gpuPeteOpenGL, картинку можно сделать покрасивее.

[![](https://s20.postimg.cc/8tkbnsf3t/games_emul_epsxe190_screen_140918_223959.jpg)](http://www.emu-land.net/forum/index.php?topic=41796.0)
[![](https://s20.postimg.cc/nqssossc9/screen_160628_012825.png)](http://www.emu-land.net/forum/index.php?topic=41796.0)
[![](http://storage8.static.itmages.ru/i/14/0503/s_1399087504_1351932_031cfbc575.jpg)](http://www.emu-land.net/forum/index.php?topic=41796.0)


### Pete's OpenGL Driver 1.77 
Прежде чем переходить к настройкам данного плагина стоит отметить
* С ним, как замечено нет тиринга в играх, от тиринга избавиться можно через xorg.conf, но почему-то когда через другой плагин-видео запускалось, то местами есть. Настройки простые:
* Меню: Config - Video - выбираю Pete's OpenGL Driver 1.77 (дает нам это файл gpuPeteOpenGL.dll),
  * далее, клик по Configure, затем в новом окне кликаем по (Default settings:) Nice и
  * еще в Hi-Res textures можно выбирать 2xScal

#### Textures - Texture filtering
если во время игры появляются разрывные линии на движущемся персонаже, как вот здесь или что-то подобное (ниже на первом скрине), то это Вам нужно идти в настройки Video:
* Textures - Texture filtering и выбрать что-то отличное от none
  * Warriors of Fate - Tenchi o Kurau 2: Sekiheki no Tatakai

[![](https://s20.postimg.org/ak3cp9wmx/screen_161111_230516.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.org/8ajts9d2x/Warriors_of_Fate0.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.org/h4aq9d01l/Warriors_of_Fate.png)](https://postimg.cc/image/4tsz73hjt/)

и скорей всего в Hi-Res Textures надо что-то выбрать, н-р: Stretched

[![](https://s20.postimg.org/pkcpfx4ah/screen_170127_193417.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.org/fbk8a3g8p/screen_170127_193533.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.org/ko92o8455/screen_170127_193746.png)](https://postimg.cc/image/4tsz73hjt/)
CT Special Forces

[![](https://s20.postimg.org/bsnbiqc3t/screen-171127-005838.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.org/jy5dgvkx5/screen-171127-005859.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.org/htl0fsr09/screen-171127-005928.png)](https://postimg.cc/image/4tsz73hjt/)
MK Trilogy


#### Compatibility
* если в картинку геймплея прорываются различные пиксели, идем в настройки видео и там выбираем
  * Compatibility - Off screen drawing - 2: Standard

[![](https://s20.postimg.cc/n2xothxbt/screen_170124_212157.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/iv2wkqvw9/screen_170124_212338.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/x2sl9e8l5/screen_170124_212533.png)](https://postimg.cc/image/4tsz73hjt/)
CT Special Forces

Учитывайте что, если цвета кажутся какими-то тусклыми и где-то что-то не дорисовано, то в первую очередь, смотрите в настройках видео именно эту опцию, про которую речь шла выше (- 2: Standard)

[![](https://s20.postimg.cc/jn8vmmznd/screen_170201_154818.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/tyl8farcp/screen_170201_155003.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/8q7jxvcvt/screen_170201_155307.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/wv89fkx6h/screen_170201_155326.png)](https://postimg.cc/image/4tsz73hjt/)

* если задний фон кажется затемненным, чаще такое в менюшка бывает, то
  * Compatibility - ставим галочку на Alpha MultiPass

[![](https://s20.postimg.cc/hrenef2t5/screen_170126_070337.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/5fbr0xeyh/screen_170126_070635.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/iuyrqdng9/screen_170126_070435.png)](https://postimg.cc/image/4tsz73hjt/)
CT Special Forces 2: Back To Hell


#### Framebuffer textures/effects
Отсутствие текстур-спрайтов в заставках и во время игры, Dino Crisis 2:

[![](https://s20.postimg.cc/tnd3lhrm1/screen-171203-144128.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/x6z1bb21l/screen-171203-144210.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/dcczp4pe1/screen-171203-144251.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/4cczieg0p/screen-180104-065402.png)](https://postimg.cc/image/4tsz73hjt/)

и все таки с оптимальными настройками непросто, точнее подобрать их непросто и порой все упирается в саму игру, в ходе разбирательств с одной из игр, так на примере упомянутой игры выше один из уровней  вы сможете рпройти только с video-плагином: Pete's OpenGL2 Driver 2.9 (gpuPeteOpenGL2: Pete's OpenGL2 PSX GPU), а вот с Pete's OpenGL Driver 1.77 (gpuPeteOpenGL) и P.E.Op.S. OpenGL Driver 1.78 (gpuPeopsOpenGL) ничего хоршего не получиится

[![](https://s20.postimg.cc/8dphaltax/screen-180104-063250.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/ca2t6ltq1/screen-180104-063123.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/yys066y95/screen-180104-063145.png)](https://postimg.cc/image/4tsz73hjt/)
gpuPeteOpenGL_1.77

[![](https://s20.postimg.cc/56uxqzgkp/screen-180104-052331.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/sl2x2xdxl/screen-180104-063616.png)](https://postimg.cc/image/4tsz73hjt/)
[![](https://s20.postimg.cc/ym0m00np5/screen-180104-063621.png)](https://postimg.cc/image/4tsz73hjt/)
gpuPeteOpenGL2_2.9


