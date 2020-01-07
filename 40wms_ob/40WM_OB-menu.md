# Openbox - menu.xml


## <openbox_menu>
Если подчистили `~/.config/openbox/menu.xml` от стандартных пунктов, то как все было можно подсмотреть в 
* `/etc/xdg/openbox/menu.xml`. Но если хотите, что бы и это меню в качестве подменю имелось у Вас, то можно поступить следующим способом:
```
<menu execute="sed s/openbox_menu/openbox_pipe_menu/g /etc/xdg/openbox/menu.xml" id="root-menu0" label="Default-Root"/>
```
Недостаток этого решения только, что всякие `«separator label=»` - не выводятся, здесь речь про
```
  <separator />
  <item label="Log Out">
    <action name="Exit">
      <prompt>yes</prompt>
    </action>
  </item>
```


## Добавляем иконки к приложениям в меню
В разделах с item прописываем что-то вида:
```
<item icon="/usr/share/icons/gnome/24x24/apps/utilities-terminal.png" label="Terminal">
```
Да, еще упомянуть стоит, что бы иконки были необходимо собирать Ob, при установленном `imlib2`. Так, н-р, в Slackware(-14.2), при сборке из [SBo](https://slackbuilds.org/repository/14.2/desktop/openbox/): 
> imlib2 is an optional dependency.
```
# sbopkg -i "imlib2 openbox"
```


## Прописываем сложные вещи в Ob-меню
Некоторые команды не так просто прописать в xml-ob-меню, но есть ряд выходов, в том числе создать shell-скрипт какой-нибудь, который будет запускаться с ключами, но для некоторых команд можно обойтись и без дополнительного ключа...

* Н-р, команда следующая:
```
obxprop|grep ^_OB |xmessage -file - -center
```
* Можно поступить так:
```
<item label="Ob-xprop" icon="/usr/share/icons/Moka/16x16/apps/obconf.png">
 <action name="Execute"> <command>bash -c 'obxprop|grep ^_OB |xmessage -file - -center'</command></action>
</item>
```

### openbox-session
```
$ echo $DESKTOP_SESSION
openbox-session
```
т.е. если мы запускаем Ob в режиме openbox-session он задает свою переменную эту (если что-то анлогичное не задано в `~/.config/openbox/environment`), если не предпочитаете заниматься правкой файла `environment` можно поступить по способу описанному выше и в menu.xml для старта clementine к примеру прописать:
```
<item label="Clementine">
 <action name="Execute">
  <command>bash -c 'DESKTOP_SESSION=gnome clementine'</command>
 </action>
</item>
```
