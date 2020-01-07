# Fluxbox: init
Комментируем, исправляем, дописываем в файл: `~/.fluxbox/init`

## showwindowposition
Показывать позицию окна XxY: 
```
session.screen0.showwindowposition:	true
```

## workspacewarping
отключаем переключение рабочих при наведении окна на край стола:
```
session.screen0.workspacewarping:	false
```

## tabPadding
иконка приложения в окне перед текстом - расстояние между иконкой и текстом в табе-окна:
```
session.tabPadding:	10
```

### Отображение иконок на рамках окон
убираем иконки приложений на окнах:
* Fluxbox-menu - Configure - Вкладки - Снять выбор с Отображать иконки

## edgeSnapThreshold
сопротивление к краям экрана и окон задается здесь
```
session.screen0.edgeSnapThreshold:	5
```

## titlebar
кнопки окна Закрыть,Развернуть,Свернуть слева [Window_Buttons](http://old.fluxbox-wiki.org/index.php?title=Window_Buttons):
```
session.screen0.titlebar.left:	Close Maximize Minimize 
session.screen0.titlebar.right:	Stick 
```
* (Все) Возможные кнопки для окна: [Editing_the_init_file](http://fluxbox-wiki.org/category/howtos/en/Editing_the_init_file.html)
  * [fluxbox menu icons on the right and on the title](http://ubuntuforums.org/archive/index.php/t-1241499.html)

[![](http://www.tenr.de/styles/preview/zimek_darkblue.png)](http://www.tenr.de/styles/preview/zimek_darkblue.png)
```
session.screen0.titlebar.left:	Close Maximize Minimize Stick Shade MenuIcon
```


## defaultDeco
Декорация окон. Отключаем рамку окон ([Make_windows_only_show_a_border](http://fluxbox-wiki.org/category/howtos/en/Make_windows_only_show_a_border.html))
```
#session.screen0.defaultDeco:	NORMAL
```

* оставляем только границу
  * `session.screen0.defaultDeco: BORDER`
* или же заменяем на табы
  * `session.screen0.defaultDeco: TAB`

* Подобное можно задать и через apps. Еще информация про различные способы отключение декорации окон (рамки):
  * [Borderless_windows](http://fluxbox-wiki.org/category/howtos/en/Borderless_windows.html) ([old.fluxbox-wiki.org](http://old.fluxbox-wiki.org/index.php?title=Borderless_windows))
