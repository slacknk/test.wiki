## slack -required, -conflicts, -suggests
pkgtools, а именно {install,remove,upgrade,explode,make}pkg, pkgtool, slackpkg ни о каких зависимостях знать не желают. Но и не мешают другим. Другие в данном случае — это slapt-get сотоварищи, со своими расширениями метаинформации хранилищ в виде полей:
```
Package Required:
Package Conflicts:
Package Suggests:
```
в PACKAGES.TXT и SLACKBUILDS.TXT. Файлы slack-required, slack-conflicts, slack-suggests являются источником для формирования метаинформации в соответствующих полях метафайлов хранилищ.

***

* http://www.slackwiki.com/Slapt-get
 * recursive dependency resolution using slack-required meta-data (see FAQ) supporting hard, soft, and conditional dependencies
 * package conflict resolution using slack-conflicts meta-data (see FAQ)
 * package suggestion support for complimentary packages (see FAQ)

***

У Alien'а подобные файлы можно встретить, но темне менее, его хранилище совместимо со slapt-get, в PACKAGES.TXT поля PACKAGE {REQURED,CONFLICTS,SUGGESTS} присутствуют, только заполнены исходя из предположения, что у пользователя имеется полная установка Slackware, то есть стоковые пакеты в этих полях не значатся. А упомянутые ранее файлы slack-required, slack-conflicts, slack-suggests являются источником для заполнения PACKAGES.TXT. У Эрика опубликован и сценарий, поддерживающий метаинформацию хранилища в актуальном состоянии, в нем этот момент виден. 
