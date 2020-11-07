# debmirror
> Debian partial mirror script, with package pool support

**debmirror** - консольная утилитла для создания создания локального репозитория, позволяет создать локальный репозиторий deb-пакетов и "отзеркалировать" уже имеющейся в сети deb-репозиторий к себе на компьютер. В свою очередь это по сути сценарий с поддержкой ftp, http, hftp, rsync и хранилищ пакетов для создания (частичного) зеркала Debian.

> debmirror (1:2.27): Debian partial mirror script, with ftp and package pool support
> 
> This program downloads and maintains a partial local Debian mirror. It can mirror any combination of architectures, distributions and sections. Files are transferred by ftp, http, hftp or rsync, and package pools are fully supported. It also does locking and updates trace files.


[![](https://screenshots.debian.net/thumbnail-with-version//debmirror/1:2.27)](https://packages.debian.org/ru/sid/debmirror)

**Установка**
* в репозиториях deb-подобных дистрибутивов данное ПО имеется
```
# apt-get install debmirror
```

**Ссылки** на доп.информацию:
* [debmirror](https://packages.debian.org/ru/sid/debmirror) информация об пакете на packages.debian.org
* [man debmirror](http://manpages.ylsoftware.com/ru/debmirror.1.html) на русском
* [Создание зеркала репозитория через Debmirror](https://wiki.ubuntu.com/RussianDocumentation/Debmirror) - Ubuntu Wiki
* [Создание локального репозитория c помощью утилиты debmirror](https://wiki.debian.org/ru/CreateLocalRepo#C_.2BBD8EPgQ8BD4ESQRMBE4_.2BBEMEQgQ4BDsEOARCBEs_debmirror) - Debian Wiki
