# Шрифты
Ниже приведены ссылки на темы из различных источников, в которых вы найдете рабочие версии билдов и пакеты которые можно установить.
* [How to Optimize Fonts in Slackware](http://www.linuxquestions.org/questions/slackware-14/how-to-optimize-fonts-in-slackware-640468/) - тема на LQ (linuxquestions.org)
* [Beautiful Fonts in Slackware 15.0](https://www.linuxquestions.org/questions/slackware-14/beautiful-fonts-in-slackware-15-0-a-4175709702/#post6340074)


* Infinality: 
  * Infinality в [Slackware-14.1](http://linuxforum.ru/viewtopic.php?pid=410345) и там же [14.1_current](http://linuxforum.ru/post/429520#post429520)
  * The packages and SlackBuilds are for [Slackware 13.37/14.0](https://someslack.wordpress.com/infinality-on-slackware/)


## google-droid-fonts
Что бы не пересобирать системные пакеты, которые были собраны Патриком, как было замечено более приличный вариант для Web-Browser'ов еще можно получить и за счет google-droid-fonts, собираем и устанавливаем:
```
sbopkg -Bki google-droid-fonts
```

## symbola-font-ttf
Не отображаются некоторые символы, вместо них квадратики
> 💻 👺 🙎 👨‍👨‍👧 😜 😈 😱 😼 🙀

Для корректного отображения символов на различных форумах и прочем необходимо установить: symbola-fonts
* Arch: `ttf-symbola`
* Debian: `ttf-ancient-fonts` ( sid: `fonts-symbola` )
* и Slackware (_SBo): `symbola-font-ttf` 
