## Fluxbox - fluxbox --restart
У Openbox есть команды:
```
Отправка сообщений запущенному экземпляру Openbox:
  --reconfigure       Перезагрузить конфигурацию Openbox
  --restart           Перезапустить Openbox
```
если Вас терзает вопрос как Reload и Restart для Fluxbox провернуть командой, то это делается примерно так 
* [HOWTO: The power of Fluxbox keys](http://ubuntuforums.org/showthread.php?t=617812).
```
kill -s USR2 `xprop -root _BLACKBOX_PID | awk '{print $3}'`
kill -s USR1 `xprop -root _BLACKBOX_PID | awk '{print $3}'`
```
```
       fluxbox responds to the following signals:
       ·   SIGUSR1 restarts fluxbox.
       ·   SIGUSR2 Forces reloading of configuration.
```
Но есть и другой способ и наверно более правильный: `fluxbox-remote`
* `$ man fluxbox-remote`, задаем в init:
* `session.screen0.allowRemoteActions: true`
* перечитаем конфиги fluxbox и теперь мы можем командами выполнять различные вещи, н-р: показать рабочий стол
```
$ fluxbox-remote ShowDesktop
```

так же эта возможность даст нам решение к команде для перезапуска fluxbox
```
$ fluxbox-remote Restart
$ fluxbox-remote Reconfigure
```
* т.е. именно те команды, которые раньше вы могли выполнить только за счет меню.

И теперь вы можете в связке с чем-то в хоткеи прописать данное или в меню для скажем после обновления конфигураций, применить обой выбранный в nitrogen
```
	[exec]		(Restart+Nitrogen) {fluxbox-remote Restart && sleep 1s && nitrogen --restore}
```
