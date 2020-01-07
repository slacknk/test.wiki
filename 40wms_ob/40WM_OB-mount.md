## Монтирование флэшек и подключаемых дисков в Openbox
тут способы могут быть разные предупреждаю и возможно не все применимы из одного дистрибутива в другой. Так например для slackware-14.2, в autostart.sh прописываем
```
# Start DBUS session bus:
[ -z "$DBUS_SESSION_BUS_ADDRESS" ] && eval $(dbus-launch --sh-syntax --exit-with-session)
```

и для конкретного ФМ:
* Thunar: `thunar --daemon &`
* PCManFM: `pcmanfm --daemon-mode &`
* Caja (mate1.12_slack14.1): `/usr/lib/mate-polkit/polkit-mate-authentication-agent-1 &`
