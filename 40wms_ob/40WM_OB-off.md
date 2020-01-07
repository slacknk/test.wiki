## Выключение, перезагрузка, сон, гибернация из openbox
Для выкл./перезагрузки/спячки, можно поступить аналогичным способом, как если бы Вы выкл. ПК через командную строку: Прописав в menu.xml , в качестве примера, н-р, 

**спящий режим** / гибернация / hibernation / sleep:
```
<item label="Sleep">
 <action name="Execute">
  <command>dbus-send --system --print-reply --dest="org.freedesktop.UPower" /org/freedesktop/UPower org.freedesktop.UPower.Hibernate</command>
 </action>
</item>
```

**reboot**:
```
dbus-send --system --print-reply --dest=org.freedesktop.ConsoleKit /org/freedesktop/ConsoleKit/Manager org.freedesktop.ConsoleKit.Manager.Restart
```

**shutdown**:
```
dbus-send --system --print-reply --dest=org.freedesktop.ConsoleKit /org/freedesktop/ConsoleKit/Manager org.freedesktop.ConsoleKit.Manager.Stop
```
