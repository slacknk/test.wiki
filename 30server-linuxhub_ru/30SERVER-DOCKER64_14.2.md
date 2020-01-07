#  Docker
### установка, настройка и развертка готового контейнера на 14.2_64
> Docker is an open-source project to easily create lightweight, portable, self-sufficient containers from any application.
>
> NOTE: Docker doesn't support x86, only x86_64.

Предположим что у нас уже есть готовый docker-контейнер, который мы будем разворачивать. Если по тем или иным причинам нет, воспользуйся готовым вот этим:
* [LinuxHubRu/dockerized-linuxhub_ru](https://github.com/LinuxHubRu/dockerized-linuxhub_ru/)

и на его примере реализуем первые шаги, а для кого-то и знакомство с docker.

## dockerized-linuxhub_ru: Сборка

в README.md сказано: `Сборка и запуск:`
```
$ sudo apt install docker-ce python-dev python-pip python-virtualenv virtualenv
$ git clone https://github.com/LinuxHubRu/dockerized-linuxhub_ru
$ cd dockerized-linuxhub_ru
~/dockerized-linuxhub_ru/$ virtualenv venv
~/dockerized-linuxhub_ru/$ source venv/bin/activate
~/dockerized-linuxhub_ru/(venv)$ pip install docker-compose
~/dockerized-linuxhub_ru/(venv)$ docker-compose up
```
Список после _install_ может отпугнуть, но учитывайте, что это _там_ писалось в первую очередь для Debian. К примеру, python-dev может и не понадобится и скорей всего прописан на всякий случай, т.к. менеджер пакетов python (`pip`) при сборке библиотек может вызывать gcc, но это зависит от пакета. По идеи, для docker-compose не нужен python-dev, но вот [virtualenv](https://slackbuilds.org/repository/14.2/python/virtualenv/) и [pip](https://slackbuilds.org/repository/14.2/python/pip/) - точно нужно будет установить.

Если заглянем на _SBo: [search=docker&sv=14.2](https://slackbuilds.org/result/?search=docker&sv=14.2), то увидите что docker как таковой пакет не один, начнем со сборки основного: [docker](https://slackbuilds.org/repository/14.2/system/docker/), а необходимое, нужные зависимости в ходе сборки и установки подтянем. 
> NOTE: google-go-lang is only needed at compile time - not needed for runtime.
- Go ставить надо, т.к. он Docker на Go написан (но потом можно будет и удалить)

> This requires: [containerd](https://slackbuilds.org/repository/14.2/system/containerd/), [tini](https://slackbuilds.org/repository/14.2/system/tini/), [docker-proxy](https://slackbuilds.org/repository/14.2/system/docker-proxy/)
```
$ su -
# sbopkg -Bki "tini"
# sbopkg -Bki "google-go-lang docker-proxy"
# sbopkg -Bki "google-go-lang libseccomp runc containerd"
```
* Учитывая все выше сказанное и еще отметим, что там по инструкции добавление пользователя в группу докер нужно сделать, если не хотим постоянно логиниться под root, что бы запустить контейнер. Итак, если собрали зависимости попробуем docker собрать:
```
# groupadd -r -g 281 docker
# usermod -a -G docker ИМЯ_пользователя
# sbopkg -Bki "docker"
```
* если пользователя в группу docker добавляли, то перезапустить терминал недостаточно - нужно выйти и залогиниться заново, можно залогиниться в терминале root'ом и сделать `$ su ПОЛЬЗОВАТЕЛЬ`, в этом терминале команда докер работать будет.

Дособираем оставшееся: `# sbopkg -Bki "pip virtualenv"`

* В ходе всей установки может возникнуть вопрос:
  * Вопрос: "А через LAMP-сервер разве нельзя было бы данное пустить?"
  * Ответ: "Можно, но тогда настройка заняла бы больше времени: установить базу, настроить учетку, спкоровать файлы, установить права на них, импортировать дамп базы данных, настроить phpbb... А так все это будет сделано внутри докер-контейнера и не нужно ничего подобного делать руками"

Проверим, что получилось и запустим docker-сервер и т.к. пока что у нас ничего не импортировано
`docker images` должен выдать пустой список и если все нормально - не ругаться:
```
# docker images
Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
# sh /etc/rc.d/rc.docker status
Status of dockerd: stopped
# sh /etc/rc.d/rc.docker start
Starting dockerd ...
# docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
#
```

### dockerized-linuxhub_ru: Запуск
после всех выше приведенных сборок, установок.., еще раз, вратце, все что было выше:
```
# sbopkg -Bki "tini"
# sbopkg -Bki "google-go-lang docker-proxy"
# sbopkg -Bki "google-go-lang libseccomp runc containerd"

# groupadd -r -g 281 docker
# usermod -a -G docker ИМЯ_пользователя
# sbopkg -Bki "docker"

# sbopkg -Bki "pip virtualenv"
```
попробуем развернуть уже имеющийся docker-контейнер. Перед всем делом рекомендую (тупо) перезапустить систему, что бы все пути, $PATH'ы обновились, а демоны перезапустились. Как только перезапуститесь, проверьте запущен ли у вас dockerd (`sh /etc/rc.d/rc.docker status`), если нет, то запустите:
```
# sh /etc/rc.d/rc.docker start
Starting dockerd ...
```
Дальше уже начнем работу с готовым контейнером:
```
$ git clone https://github.com/LinuxHubRu/dockerized-linuxhub_ru
$ cd dockerized-linuxhub_ru
```
```
/dockerized-linuxhub_ru/$ virtualenv venv
New python executable in /tmp/dockerized-linuxhub_ru/venv/bin/python
Installing setuptools, pip, wheel...done.
```
* здесь вы создали командой `virtualenv` директорию: venv, в которую скопировался бинарник python, pip и все его библиотеки

```
/dockerized-linuxhub_ru/$ source venv/bin/activate
(venv)/dockerized-linuxhub_ru/$ pip install docker-compose
Collecting docker-compose
...
(venv)/dockerized-linuxhub_ru/$ docker-compose up
Creating network "dockerized-linuxhub_ru_default" with the default driver
Building database
Step 1/2 : FROM mysql:5.6
5.6: Pulling from library/mysql
...
Successfully tagged dockerized-linuxhub_ru_database:latest
WARNING: Image for service database was built because it did not already exist. To rebuild this image you must use `docker-compose build` or `docker-compose up --build`.
Building frontend
Step 1/14 : FROM debian:9
9: Pulling from library/debian
cc1a78bfd46b: Downloading [================>                                  ]  15.19MB/45.32MB
...
```
* здесь происходит загрузка двух базовых контейнеров: debian и mysql, и на основе них создает два образа - форум и базу. До этого не существовала директория /var/lib/docker/, в которую он качает и создает образы, и все что внутри контейнера при сборке будет происходить не должно нас интересовать, пока не будет ошибка, само-собой.
  * если желаете переопределить место для хранения образов, то это можно, по идеи, через файл /etc/default/docker 
    * `DOCKER_OPTS="-g /var/lib/testdir"` и перезапуск сервиса нужен будет
  * переправить же на другой порт, в `docker-compose.yml` есть строчка ports:-"80:80" и по идее, если заменим на:
```
    ports:
      - "8080:80"
```
- то в браузере нужно будет открывать как http://127.0.0.1:8080. Пересобирать докер контейнеры не нужно будет, так как это сам докер пробрасывает локальный порт на порт 80 внутри контейнера.

В ходе импорта может показаться что процесс заглох:
```
...
linuxhub_database | 2018-06-02 14:46:34 1 [Note] IPv6 is available.
linuxhub_database | 2018-06-02 14:46:34 1 [Note]   - '::' resolves to '::';
linuxhub_database | 2018-06-02 14:46:34 1 [Note] Server socket created on IP: '::'.
linuxhub_database | 2018-06-02 14:46:34 1 [Warning] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
linuxhub_database | 2018-06-02 14:46:34 1 [Warning] 'proxies_priv' entry '@ root@d151d6850065' ignored in --skip-name-resolve mode.
linuxhub_database | 2018-06-02 14:46:34 1 [Note] Event Scheduler: Loaded 0 events
linuxhub_database | 2018-06-02 14:46:34 1 [Note] mysqld: ready for connections.
linuxhub_database | Version: '5.6.40'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server (GPL)

```
не пугаемся, печально конечно что не видно закончил ли он импорт базы, но попробуем открыть в браузере:
- http://127.0.0.1/ и если все открывается, то все нормально.

### dockerized-linuxhub_ru: Использование

* теперь можно логиниться любым пользователем используя в качестве пароля admin, а дальше уже редактировать, копировать, постить сообщения - все будет работать и при следующем запуске docker-compose up, так как создалась директория volumes - все новые сообщения будут сохраняться там.


## Дополнительная информация: про удаление
* что бы удалить контейнеры: `docker-compose rm`
* что бы удалить образы:
  * получить список образов: `docker images`
  * что бы удалить: `docker rmi хеш_образа` (можно перечислять через пробел хеши)
* можно и без docker-compose контейнеры поднимать. Но это уже нужно разбираться в особенности работы команды docker.
* Ручками: удаляем все отсюда `/var/lib/docker/` (и пакеты переставливаем), но учитывайте что если контейнеры оставили перед удалением через rm,- пока хоть один процес держит файл открытым - место остается используемым!

***
* Вариант установки docker из готовых бинарников: https://github.com/docker/docker.github.io/issues/700
* Неплохая статья для введения в docker: https://habr.com/post/346634/
