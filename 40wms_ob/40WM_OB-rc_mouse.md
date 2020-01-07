# Openbox - rc.xml - mouse

## Right: Resize
Изменение размера окна ПКМ по Titlebar, находим:
```
      <mousebind action="Press" button="Right">
        <action name="Focus"/>
        <action name="Raise"/>
        <action name="ShowMenu">
          <menu>client-menu</menu>
        </action>
      </mousebind>
```
и заменяем на
```
      <mousebind action="Press" button="Right">
        <action name="Focus"/>
        <action name="Raise"/>
        <!--<action name="ShowMenu">
          <menu>client-menu</menu>
        </action>-->\
        <action name="Resize" />
      </mousebind>
```

## Wrap: previous-next
Смена рабочих столов, прокруткой колесиком мышки по столу, т.е. сделаем, что бы когда находимся на последнем столе и крутим на следующий - не осуществлялся переход на 1-ый, но при этом если назад прокрутим был переход на предыдущий, примерно так в Xfce4 реализовано.
* `<wrap>no</wrap>` - [Actions#GoToDesktop](http://openbox.org/wiki/Help:Actions#GoToDesktop)
```
    <context name="Desktop">
      <mousebind action="Click" button="Up">
        <action name="GoToDesktop">
          <to>previous</to>
          <wrap>no</wrap>
        </action>
      </mousebind>
      <mousebind action="Click" button="Down">
        <action name="GoToDesktop">
          <to>next</to>
          <wrap>no</wrap>
        </action>
      </mousebind>
```

## Left: Maximized: Move: Unmaximize
Когда окно максимизированное, если его потянуть за заголовок, переставало быть развернутым на весь экран и принимало свой прежний размер, надо заменить:
```
      <mousebind button="Left" action="Drag">
        <action name="Move"/>
      </mousebind>
```
на
```
      <mousebind button="Left" action="Drag">
        <action name="If">
          <maximized>yes</maximized>
          <then>
            <action name="Unmaximize"/>
            <action name="MoveToEdge">
              <direction>north</direction>
            </action>
            <action name="Move"/>
          </then>
        </action>
        <action name="Move"/>
      </mousebind>
```


## Left: Menu: Focus
ЛКМ по раб.столу и окно не перестает быть активным, ищем в rc.xml:
```
  <context name="Root">
    <!-- Menus -->
    <mousebind action="Press" button="Middle">
      <action name="ShowMenu">
        <menu>client-list-combined-menu</menu>
      </action>
    </mousebind>
    <mousebind action="Press" button="Right">
      <action name="ShowMenu">
        <menu>root-menu</menu>
      </action>
    </mousebind>
  </context>
```
вставляем в этот context :
```
    <mousebind action="Press" button="Left">
      <action name="Focus"/>
      <action name="Raise"/>
      <action name="Unshade"/>
    </mousebind>
```

## Titlebar: Shade
Отключение сворачивания окна в заголовок при помощи колесика мыши. Просто закоментируйте в файле `~/.config/openbox/rc.xml` следующие строчки из 
* `<context name=«Titlebar»>`
```
 <!--     <mousebind button="Up" action="Click">
        <action name="Shade"/>
        <action name="FocusToBottom"/>
        <action name="Unfocus"/>
        <action name="Lower"/>
      </mousebind>
      <mousebind button="Down" action="Click">
        <action name="Unshade"/>
        <action name="Raise"/>
      </mousebind> -->
```

### Titlebar: Icon: Shade
* Cворачивание-разворачивание на иконку в заголовке окна

Здесь же, не отходя от этой темы можно приделать это самое сворачивание-разворачивание на иконку в заголовке окна. Все в том же файле rc.xml ищем <context name=«Icon»> и закомментируем его:
```
    <!--  <context name="Icon">
      <mousebind action="Press" button="Left">
        <action name="Focus"/>
        <action name="Raise"/>
        <action name="Unshade"/>
        <action name="ShowMenu">
          <menu>client-menu</menu>
        </action>
      </mousebind>
      <mousebind action="Press" button="Right">
        <action name="Focus"/>
        <action name="Raise"/>
        <action name="ShowMenu">
          <menu>client-menu</menu>
        </action>
      </mousebind>
    </context>-->
```
и пропишем следующее:
```
  <context name="Icon">
    <mousebind action="Press" button="Left">
      <action name="Shade"/>
    </mousebind>
    <mousebind action="Press" button="Right">
      <action name="Unshade"/>
    </mousebind>
  </context>
```

или же еще можно:
```
  <context name="Icon">
    <mousebind action="Click" button="Up">
      <action name="Shade"/>
    </mousebind>
    <mousebind action="Click" button="Down">
      <action name="Unshade"/>
    </mousebind>
  </context>
```
* это даст при наведении курсора на иконку в заголовке и на действие колесиком мышки сворачивать-разворачивать окно
