#### Удаление

    # removepkg kde-l10n-ru
    # slackpkg remove kde-l10n-ru

* Восстановление удаленного:

```
# slackpkg install kde-l10n
# slackpkg install calligra-l10n
```

##### Удаляем пакеты, которые не могут понадобиться, при использовании en- и ru-языка
Для это есть различные способы:


###### 1) Простое удаление пакетов
```
# for c in `ls /var/log/packages/ | grep calligra-l10n` ; do removepkg $c ; done
# removepkg calligra-l10n-ca@valencia 
# slackpkg install calligra-l10n-ru
```
```
# for k in `ls /var/log/packages/ | grep kde-l10n` ; do removepkg $k ; done
# removepkg kde-l10n-ca@valencia 
# slackpkg install kde-l10n-ru
```


###### 2) Удаление пакетов из системы и запись списка пакетов в blacklist

* В blacklist это для того что бы при `# slackpkg install slackware(64)` не ставились пакеты, которые только что удалили

```
# echo -e "\n\n#kdei" >> /etc/slackpkg/blacklist
# ls /var/log/packages/ | grep -e kde-l10n -e calligra-l10n | sed -r 's/-4.+//' | sed -r 's/-2.+//' | sed '/-l10n-ru/d' >> /etc/slackpkg/blacklist 
# for l10n in `ls /var/log/packages/ | grep -e kde-l10n -e calligra-l10n | sed -r 's/-4.+//' | sed -r 's/-2.+//' | sed '/-l10n-ru/d'` ; do removepkg $l10n ; done
```

проверяем: 
```
# ls /var/log/packages/ | grep -e kde-l10n -e calligra-l10n
calligra-l10n-ru-2.7.4-noarch-1
kde-l10n-ru-4.10.5-noarch-1
```

    # cat /etc/slackpkg/blacklist | grep l10n


####   Примеры /etc/slackpkg/blacklist

##### Пример по удалению video-модулей, кроме intel и запись их в blacklist:
```
if [ -z "`cat /etc/slackpkg/blacklist | grep xf86-video`" ]; then
 cat /etc/slackpkg/blacklist > /etc/slackpkg/blacklist_
 echo -e "\n\n##### xf86-video-" >> /etc/slackpkg/blacklist 
 ls /var/log/packages/ | grep xf86-video  | sed '/intel/d' |  cut -d "-" -f1-3 >> /etc/slackpkg/blacklist
 for v in `ls /var/log/packages/ | grep xf86-video  | sed '/intel/d' |  cut -d "-" -f1-3`; do 
  removepkg $v
 done
fi
```

#####  Пример /etc/slackpkg/blacklist , который должен получиться после описанных выше действий K-l10n:

* с blacklist на основе сказанного выше можно поступить так
```
##### kde-l10n-*_slack14.2
##### calligra-l10n
l10n-[^r][^u].*

# slack
l10n-eu
l10n-hu
l10n-ro
l10n-zu

# salix
l10n-gu
l10n-gug
l10n-rw
l10n-rm
```

строк мало, но тем самым мы избавляемся от длинющего списка:
* kde-l10n
```
# kde-l10n
kde-l10n-ar
kde-l10n-ast
kde-l10n-bg
kde-l10n-bs
kde-l10n-ca
kde-l10n-ca@valencia
kde-l10n-cs
kde-l10n-da
kde-l10n-de
kde-l10n-el
kde-l10n-en_GB
kde-l10n-eo
kde-l10n-es
kde-l10n-et
kde-l10n-eu
kde-l10n-fa
kde-l10n-fi
kde-l10n-fr
kde-l10n-ga
kde-l10n-gl
kde-l10n-he
kde-l10n-hi
kde-l10n-hr
kde-l10n-hu
kde-l10n-ia
kde-l10n-id
kde-l10n-is
kde-l10n-it
kde-l10n-ja
kde-l10n-kk
kde-l10n-km
kde-l10n-ko
kde-l10n-lt
kde-l10n-lv
kde-l10n-mr
kde-l10n-nb
kde-l10n-nl
kde-l10n-nds
kde-l10n-nn
kde-l10n-pa
kde-l10n-pl
kde-l10n-pt
kde-l10n-pt_BR
kde-l10n-ro
kde-l10n-sk
kde-l10n-sl
kde-l10n-sr
kde-l10n-sv
kde-l10n-tr
kde-l10n-uk
kde-l10n-ug
kde-l10n-wa
kde-l10n-zh_CN
kde-l10n-zh_TW
```

* calligra-l10n
```
# calligra-l10n
calligra-l10n-bs
calligra-l10n-ca
calligra-l10n-ca@valencia
calligra-l10n-cs
calligra-l10n-da
calligra-l10n-de
calligra-l10n-el
calligra-l10n-en_GB
calligra-l10n-es
calligra-l10n-et
calligra-l10n-fi
calligra-l10n-fr
calligra-l10n-gl
calligra-l10n-hu
calligra-l10n-it
calligra-l10n-ja
calligra-l10n-kk
calligra-l10n-nb
calligra-l10n-nl
calligra-l10n-pl
calligra-l10n-pt
calligra-l10n-pt_BR
calligra-l10n-sk
calligra-l10n-sv
calligra-l10n-tr
calligra-l10n-uk
calligra-l10n-zh_CN
calligra-l10n-zh_TW
```
