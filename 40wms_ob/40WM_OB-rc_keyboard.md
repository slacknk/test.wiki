# Openbox - rc.xml - keyboard
Задаем hotkey'и, на Alt (A-) + клавиша , в секции `<keyboard>`:
```
    <keybind key="A-F1">
      <action name="Execute">
        <command>xterm</command>
      </action>
    </keybind>
    <keybind key="A-F2">
      <action name="Execute">
        <command>dmenu_run</command>
      </action>
    </keybind>
    <keybind key="A-Escape">
      <action name="Execute">
        <command>xterm -geometry 145x55 -e htop</command>
      </action>
    </keybind>
```

* И для активных окон парочка, для сочетания Win + Z, X и C , 
что бы вкл/выкл рамку окна, отображать на всех столах и делать по-центру, соответственно:
```
    <keybind key="W-z">
      <action name="ToggleDecorations"/>
    </keybind>
    <keybind key="W-x">
      <action name="ToggleOmnipresent"/>
    </keybind>
    <keybind key="W-c">
      <action name="MoveToCenter"/>
    </keybind>
```


## Мозаичное расположение окон

### 1/2 лево-право-верх-низ (без декораций)
```
<keybind key="W-F1">
  <action name="Unmaximize"/>
  <action name="Undecorate"/>
  <action name="MoveResizeTo">
    <x>0</x>
    <y>0</y>
    <height>100%</height>
    <width>50%</width>
  </action>
</keybind>
<keybind key="W-F2">
  <action name="Unmaximize"/>
  <action name="Undecorate"/>
  <action name="MoveResizeTo">
    <x>-0</x>
    <y>0</y>
    <height>100%</height>
    <width>50%</width>
  </action>
</keybind>
<keybind key="W-F3">
  <action name="Unmaximize"/>
  <action name="Undecorate"/>
  <action name="MoveResizeTo">
    <x>0</x>
    <y>0</y>
    <width>100%</width>
    <height>50%</height>
  </action>
</keybind>
<keybind key="W-F4">
  <action name="Unmaximize"/>
  <action name="Undecorate"/>
  <action name="MoveResizeTo">
    <x>0</x>
    <y>-0</y>
    <width>100%</width>
    <height>50%</height>
  </action>
</keybind>
```

### 1/4 углы экрана (без декораций)
```
<keybind key="W-F5">
  <action name="Unmaximize"/>
  <action name="Undecorate"/>
  <action name="MoveResizeTo">
    <x>0</x>
    <y>0</y>
    <width>50%</width>
    <height>50%</height>
  </action>
</keybind>
<keybind key="W-F6">
  <action name="Unmaximize"/>
  <action name="Undecorate"/>
  <action name="MoveResizeTo">
    <x>0</x>
    <y>-0</y>
    <width>50%</width>
    <height>50%</height>
  </action>
</keybind>
<keybind key="W-F7">
  <action name="Unmaximize"/>
  <action name="Undecorate"/>
  <action name="MoveResizeTo">
    <x>-0</x>
    <y>0</y>
    <width>50%</width>
    <height>50%</height>
  </action>
</keybind>
<keybind key="W-F8">
  <action name="Unmaximize"/>
  <action name="Undecorate"/>
  <action name="MoveResizeTo">
    <x>-0</x>
    <y>-0</y>
    <width>50%</width>
    <height>50%</height>
  </action>
</keybind>
```


## Управление окном

### По-центру (w-60%,h-70%), ToggleMaximize, ToggleDecorations
```
<keybind key="W-F9">
  <action name="If">
    <query target="default">
      <undecorated>yes</undecorated>
    </query>
    <then>
      <action name="Decorate"/>
    </then>
  </action>
  <action name="If">
    <query target="default">
      <maximized>yes</maximized>
    </query>
    <then>
      <action name="Unmaximize"/>
    </then>
  </action>
  <action name="MoveResizeTo">
    <x>center</x>
    <y>center</y>
    <width>60%</width>
    <height>70%</height>
  </action>
</keybind>
<keybind key="W-F10">
  <action name="ToggleMaximize"/>
</keybind>
<keybind key="W-F11">
  <action name="ToggleDecorations"/>
</keybind>
```

### Размер окна
```
<keybind key="W-A-Left">
  <action name="ResizeRelative">
    <right>-10</right>
  </action>
</keybind>
<keybind key="W-A-Right">
  <action name="ResizeRelative">
    <right>+10</right>
  </action>
</keybind>
<keybind key="W-A-Up">
  <action name="ResizeRelative">
    <bottom>-10</bottom>
  </action>
</keybind>
<keybind key="W-A-Down">
  <action name="ResizeRelative">
    <bottom>+10</bottom>
  </action>
</keybind>
<keybind key="C-W-Left">
  <action name="ResizeRelative">
    <left>+10</left>
  </action>
</keybind>
<keybind key="C-W-Right">
  <action name="ResizeRelative">
    <left>-10</left>
  </action>
</keybind>
<keybind key="C-W-Up">
  <action name="ResizeRelative">
    <top>+10</top>
  </action>
</keybind>
<keybind key="C-W-Down">
  <action name="ResizeRelative">
    <top>-10</top>
  </action>
</keybind>
```

### Позиция окна
```
<keybind key="W-Left">
  <action name="MoveRelative">
    <x>-10</x>
  </action>
</keybind>
<keybind key="W-Right">
  <action name="MoveRelative">
    <x>+10</x>
  </action>
</keybind>
<keybind key="W-Up">
  <action name="MoveRelative">
    <y>-10</y>
  </action>
</keybind>
<keybind key="W-Down">
  <action name="MoveRelative">
    <y>+10</y>
  </action>
</keybind>
```


## Переключение по рабочим столам:
* Ctrl + Alt + Right - перейти на рабочий стол следующий по списку идущий
* Ctrl + Alt + Left - перейти на рабочий стол предыдущий по списку
```
   <!-- Ctrl + Alt + R -->
    <keybind key="C-A-Right">
     <action name="GoToDesktop">
      <to>next</to>
      <wrap>no</wrap>
     </action>
    </keybind>
    <!-- -->
    <!-- Ctrl + Alt + L -->
    <keybind key="C-A-Left">
     <action name="GoToDesktop">
      <to>previous</to>
      <wrap>no</wrap>
     </action>
    </keybind>
    <!-- -->
```
Обращаю ваше внимание здесь на параметр `<wrap>`, так при помощи которого если зададите 
* `<wrap>yes</wrap>` - сможете проскакивать в конце на самый первый рабочий стол, т.е. 
  * `<wrap>no</wrap>` - 1->2 только, 
  * при `<wrap>yes</wrap>` - 1->2->1->2->и т.д.


## Переключение по окнам
```
    <keybind key="A-Tab">
      <action name="NextWindow"/>
    </keybind>
```
Здесь можно добавить следующие параметры:
* `<bar>no</bar>` - не будет показывать рамку/область окна
* `<dialog>none</dialog>` - не будет показываться диалоговое окно при переключении
* `<raise>yes</raise>` - будет (yes) показываться полностью окно с содержимым

```
    <keybind key="A-Tab">
      <action name="NextWindow">
       <bar>yes</bar>
       <dialog>yes</dialog>
       <raise>no</raise>
       </action>
    </keybind>
```
Дополнительная информация: [Actions#NextWindow](http://openbox.org/wiki/Help:Actions#NextWindow)
* [Цвет рамки, при переключении](https://bbs.archlinux.org/viewtopic.php?pid=1503144#p1503144)
