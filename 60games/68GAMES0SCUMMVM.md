# VM: ScummVM
ScummVM: Script Creation Utility for Maniac Mansion — это виртуальная машина для запуска классических квестов, движок для нескольких графических приключенческих игр.

> ScummVM — это виртуальная машина для запуска классических квестов. Она предназначена
> для запуска Simon the Sorcerer 1 и 2 от Adventure Soft, Revolution's Beneath A Steel
> Sky, игр на движке SCUMM (Script Creation Utility for Maniac Mansion) от LucasArts,
> Monkey Island, Day of the Tentacle, Sam and Max и многих других. Список совместимых игр
> доступен по адресу <http://www.scummvm.org/compatibility.php>. 

> The game data of four games compatible with ScummVM is included in Debian. These are: 
> * Beneath a Steel Sky (package: beneath-a-steel-sky) 
> * Drascula: The Vampire Strikes Back (package: drascula) 
> * Flight of the Amazon Queen (package: flight-of-the-amazon-queen) 
> * Lure of the Temptress (package: lure-of-the-temptress) 

> Чтобы использовать ScummVM, нужно установить указанные пакеты или приобрести другие
> поддерживаемые игры за деньги.

* **Сайт**: http://scummvm.org
* **Список совместимых игр**: http://www.scummvm.org/compatibility.php
* **Скриншоты игр**, которые можно запустить: http://scummvm.org/screenshots
* **Список игровых data-файлов**, необходимых для игры на этом эмуляторе: http://wiki.scummvm.org/index.php/Datafiles


## Запуск
Как запускать:
1. Смотрим свою игру в списке совместимых, есть ли;
2. Находим свои старые архивы, диски, дискеты с играми, открываем их, распаковываем конкретное содержимое, по списку игровых файлов в созданный каталог дли игры;
3. Добавляем игру через меню ScummVM - Играем!

* Путь по-умолчанию к играм задается в Настройках - Пути - Доп.путь, 
  * если не задан будет, то когда кликать будем по Добавить игру... будет открыта домашняя директория, конечно можно прощелкать вверх и до каталога, если у вас на отдельном разделе игры, но через настройки быстрее.


## 1.6.0 и Broken Sword 2.5
Есть такой проект http://www.brokensword25.com/, в общем, разработчики данной игры решили создать свою игру, в классическом рисованном стиле, как это было для первых 2-х частей BS, 3 уже была трехмерной. И у данной машины есть возможность запускать данную игру:
* http://wiki.scummvm.org/index.php/Broken_Sword_2.5

Для v1.6.0, необходимо было пересобрать сам ScummVM с таким ключем:
```
--enable-engine=sword25
```

## 1.8.0
* [scummvm-1.8.0](http://scummvm.org/news/20160304/)

Примечательным этого релиза является поддержка новых для scummvm (само-собой старых) игр, в том числе и отдельно хотелось отметить следующие (полный список см. в ссылке выше):
* **Beavis and Butthead in Virtual Stupidity**
* **Broken Sword 2.5**: The Return of the Templars
```
Game engines:
  --enable-engine=<engine name>[,<engine name>...] enable engine(s) listed
...
    The values of <engine name> for these options are as follows:
    bbvs                   Beavis and Butthead in Virtual Stupidity engine
    sword25                Broken Sword 2.5 engine
```
