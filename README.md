## Slackware-Ru

Slackware - САМЫЙ старейший дистрибутив GNU/Linux. Он отличается от других популярных дистрибутивов (таких как Debian, Ubuntu, Mandriva, RedHat/Fedora и OpenSUSE) тем, что Slackware был и остаётся "самым UNIX'овым" - его чертами являются стабильность и безопасность, а также некоторая аскетичность.

##### Почему именно Slackware, чем она так выделяется на фоне других диструбутивов?
* На этот вопрос Вам ответят ряд статей по следующим ссылкам:
1. от drBatty: [Git.md](mirror/WHY1.md) -> [GitWiki](WHY1)
1. от slackware.ru/wiki: [Git.md](mirror/WHY2.md) -> [GitWiki](WHY2)

***
![](http://i.imgur.com/pvQS6D3.png)

##### "Slackware – это не только дистрибутив linux, это состояние души :)" © 

 Итак. Это руководство по дистрибутиву ОС GNU/Linux , такой как Slackware. И это вступление, до заключения далеко, но материал и пища для размышления есть, как и железо более-менее новое. 
 В дальнейшем будут расписаны различные способы и предоставлены различные ссылки, рассказано много историй, как настроить и продолжить пользоваться Slackware Linux.

 Лицензия.., ну свободная как угодно распространяемая, в общем пусть будет как у самой Slackware. Главное что бы оригинальность сохранялась предоставляемого файла и авторство, буду признателен, если обо всех ошибках и прочем сообщите мне лично (или текущему автору на данный момент, мало ли).

 Пописывать про slackware я еще начинал на lor-wiki, а точнее продолжать начатое уже умельцами и вроде бы все написал, что хотел на тот момент сообщить, где-то меня поправили, где-то я спросил, где-то что-то добавил и т.д., но со временем кануло в лето все что там было написано. Появилась конечно замена, так сказать альтернатива:

* [L.o.r wiki — end of life](https://www.linux.org.ru/forum/linux-org-ru/11704516) + [lorwiki.ru](https://www.linux.org.ru/forum/linux-org-ru/11720926)
* LOR Wiki: [.Ru, 2016](https://lorwiki.ru/wiki/Slackware) -> [LORWiki.Org.Ru, 2018](https://lorwiki.org.ru/wiki/Slackware)

где-то побилось форматирование и т.д., но я все же решаю все собрать воедино, все что я наредактировал, все что написал, где меня поправили и все что относится к делу отразить здесь и в последующих файлов.


## CHANGELOG

##### 2016-фев-3 
* Начинаем. Руководство будет писаться в виде обыкновенных файлов, называйте их txt (да и хоть переименовываете), 
кодировка выбрана: utf-8, язык: русский. 

##### 2016-март
* Выбор все таки пал на страницы.md и (wiki) GitHub.

##### 2016-апр-10
* Финал, все, вроде закончил, в дальнейшем буду только что-то дополнять, где-то дописывать.

##### 2019-авг-14
* Решено добавить статьи ниже по различным тематикам: /wms /xapps /games-emulators в раздел Углубляемся.


## THANKS
```
[*] Slackware-ru users/community: 
	bormant, drBatty, cdrw
	
[*] MOPSLinux/AgiliaLinux Team: 
	AiX, GURU, Unnamed_Hero, Uno, denn, chaos_dremel
	
[*] slackware-current at conference.jabber.ru: 
	VarLog, Eleksir, sftp, Йода, ave, oziris, pitt, mara, someAlex, Revorg, 3DPACTE
	
[*] LinuxHub.Ru < linuxhub.ru > : 
	Zen, lumberjack, Серый, Civil, A.T.W.A.
	
[*] LOR < linux.org.ru >: 
	JB, cetjs2
	
[*] and
	Patrick Volkerding (The Founder and Project Coordinator) < slackware.com >
	Eric Hameleers (AlienBOB) < alien.slackbook.org >
	Willy Sudiarto Raharjo (willysr) < slackblogs.blogspot.ru >
	SBo Team < slackbuilds.org >
	Salix Team < salixos.org >
	Niki Kovacs (MLED) < microlinux.eu >
```


## COPYRIGHT
```
Copyright © Since 2016 NK

All rights reserved. You are free to modify or redistribute this in any way you wish.
Use at your own risk, YMMV (Your mileage may vary), and all that.

Not affiliated with or endorsed by Slackware Linux, Patrick J. Volkerding, or the SlackBuilds.org project & etc.

Linux is a registered trademark of Linus Torvalds. 
Slackware is a registered trademark of Patrick J. Volkerding.
```


## VERSION
```
VERSLACKWARE='_version-stable-release-slackware_'
DATETHISGIT=`git log -n1 --date=short --pretty=format:'%ad' | sort -r | head -n1 | sed 's_-__g'`
VERSION=${VERSLACKWARE}_git${DATETHISGIT}
```


## CONTACTS
Jabber-conference:
* slackware-current@conference.jabber.ru
* **or** slackware@conference.jabber.ru


***
**Slackware® is a [registered trademark](http://www.slackware.com/trademark/trademark.php) of Slackware Linux, Inc. All logos and graphics are copyrighted.**
