# Pidgin (GTK+ instant messaging program)
> Pidgin allows you to talk to anyone using a variety of messaging
> protocols, including AIM (Oscar and TOC), ICQ, IRC, Yahoo!, MSN
> Messenger, Jabber, Gadu-Gadu, Napster, and Zephyr.  These protocols
> are implemented using a modular, easy to use design.  To use a
> protocol, just load the plugin for it.
> 
> For more info, see:  http://www.pidgin.im

[![](https://developer.pidgin.im/attachment/wiki/SpreadPidginAvatars/pidginblogbutton.png?format=raw)](https://developer.pidgin.im/wiki/SpreadPidginAvatars) - всякие банеры и аватары на данную программу


## Настройка
Как скрыть банер темы конференции?
* Гл.окно - Меню:Средства - Настройки - Вкладка:Беседы - снять галочку с Показывать подр.информацию

### pidgin-window_merge
[pidgin-window_merge](https://github.com/dm0-/window_merge) - плагин для pidgin, который объединяет окно ростера и переписки

> The Window Merge plugin for Pidgin:
> A Pidgin conversation window is merged into the Buddy List window.

> This project was not written and is not maintained by Pidgin developers. 
> The nature of this project can potentially destabilize Pidgin or its other plugins, so use it at your own risk.

### Настройка Pidgin для jabber-конференции
* Инструкция на примере подключения аккаунта от Yandex (by ZEN/LinuxHub) в картинках и тем самым скриншоты

> И так, после установки pidgin первым делом появляется окно:
![](http://pix.academ.org/img/2012/09/06/15d63715ccd03ff7063fdb12f3cfddce.png) 

> Выбор у нас здесь невелик, так что нажимаем на кнопку "Добавить...", что бы вписать информацию о уже зарегистрированном аккаунте.
![](http://pix.academ.org/img/2012/09/06/d81a989b06403da6859a67a2d206e199.png)

> Указываем протокол XMPP, вписываем логин в строке имя пользователя и сервер в строке домен. В нашем случае должно быть написано ya.ru. Строку ресурс можно и не заполнять, но я написал Home, что бы собеседникам было ясно что я дома. Так же строка локальный псевдоним, можно написать что угодно. Просто при общении один на один будет отображаться данный псевдоним. Жмем кнопку "Добавить" и приступаем дальше:
![](http://pix.academ.org/img/2012/09/06/136d384b5930b3d2c8796ded61f90a61.png)

> Здесь мы должны убедиться, что подключились к серверу (в окне списка контактов виден статус Доступен). Больше окно "Учётные записи" нам не нужно и мы его закрываем. Приступаем к подключению к конференции. Нажимаем в окне списка контактов меню пункт "Собеседники"->"Присоединиться к чату"
![](http://pix.academ.org/img/2012/09/06/4fbd080cec680dea77079e67a30a597c.png)

> После этого появится вот такое окно:
![](http://pix.academ.org/img/2013/05/31/ccc1f0f9775fdcced52e5542f0c9371b.png)

> Тут всё просто. В строке комната пишем - linuxhub . В строке сервер - conference.xmpp.ru . В строке имя пишем желаемое имя в конференции. Правда, если на сервере такое имя уже занято, то получим вот такое сообщение:
![](http://pix.academ.org/img/2013/05/31/bcedfd8c615120a14f3fbd49d919761f.png)

> Расстраиваться не стоит, просто возвращаемся на шаг назад и указываем другое имя. Если всё у вас получилось, то появится окно чата конференции:
![](http://pix.academ.org/img/2013/05/31/3094d637a312d7ef23d7e5a7fb072154.png)

> В принципе, я бы мог на этом закончить, но есть еще одно полезное дело. Дело в том, что можно сохранить подключение к конференции, что бы каждый раз не вбивать настройки. Для этого в окне чата нажимаем пункт меню "Беседа"->"Добавить..."
![](http://pix.academ.org/img/2013/05/31/53d5e7264da8ddb71cbea0bf1cccd622.png)

> и в появившемся окне вписываем настройки подключения (Здесь же в поле псевдоним можно вписать имя в конференции):
![](http://pix.academ.org/img/2013/05/31/42b75e5d09fe589d8dd5e48a47bd554d.png)

> После нажатия на "Добавить" в окне списка контактов появится соответствующий "контакт", при двойном клике на который автоматически будет происходить подключение к конференции.
