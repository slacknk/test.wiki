#### mp3-теги содержащие кириллицу в нестандартной кодировке
Есть проект, который осуществляет поддержку патчей для taglib: [RusXMMS](http://rusxmms.sourceforge.net). Наша задача наложить их патчи на иходники пакета, т.е. мы пропатчим taglib для русских тегов mp3 отличных от utf-8 для плееров Amarok, Clementine, Qmmp &etc, т.е. те которые обращаются к taglib для прочитывания информации из mp3-тегов.

* Стоит отметить еще есть немного другое решение в качестве использования другого плеера или просто поставьте/соберите плеер deadbeef / DeaDBeeF / 0xDEADBEEF (an audio player) - он не обращается к тегам через taglib, и не надо taglib патчить и пересобирать этот пакет (taglib), собранный Патриком.
  * `SBo-14.1 # sbopkg -Bki "deadbeef"`
  * `SBo-14.2 # sbopkg -Bki "jansson deadbeef"`

* За дополнительной информацией про сборку из исходников и установку пакетов обращайтеся в последующие разделы, здесь же учтем, то что вы знаете про данное и приступим к пересборке taglib.

***
Необходимо собрать librcc и пересобрать taglib с патчем и этой библиотекой.
> LibRCC - Russian Charset Conversion Library

* Исходники librcc берем отсюда: [rusxmms project](http://darksoft.org/files/rusxmms/)
* Патчи для taglib: [rusxmms project/patches](http://darksoft.org/files/rusxmms/patches/)

Итак, для начала, нам необходима librcc из этого самого проекта, который предоставляет патчи для taglib, но прежде чем собирать librcc, хотелось бы оговориться об возможностях данной библиотеки. Если запустите сборку (LibRCC) заметите следующую информацию:
```
./configure
...
Enca Charset Detection Support:        dynamic
LibRCD Charset Detection Support:      dynamic
```
Это нас информируют о том то что в `/usr/lib${LIBDIRSUFFIX}` не найден один из файлов указанной библитеки, а именно:
* Enca: /usr/lib${LIBDIRSUFFIX}/libenca.so
* LibRCD: /usr/lib${LIBDIRSUFFIX}/librcd.so

В принципе, можете продолжить сборку, установить и потом собрать пропатченный taglib, а затем доустановить enca или librcd, тем самым taglib будет обращаться к librcc, а та в свою очередь запрашивать информацию у enca или librcd.

* Но если же будете собирать с установленным enca или librcd учитывайте что taglib_librcc не будет работать, если вы удалите enca или librcd.

> LibRCD is used by RusXMMS project for encoding auto-detection.

На мой взгляд, здесь правильнее всего собрать:
```
librcd -> librcc -> taglib
```
Просто исходя из того что LibRCD, как LibRCC является частью проекта RusXMMS, того самого у которого мы берем данные патчи для taglib. А еще могу добавить, что и правильным будем собирать так и с Enca без установленного LibRCD, если по каким-то причинам вы так или иначе пользуйтесь Enca, скажем enconv из этого итогового пакета для каких-то своих целей в том числе я для перегонки man-страниц в нестандартной кодировке, если таковые установлены у вас в системе (н-р: LANG=ru_RU.UTF-8 /usr/bin/man xfce4-terminal), в общем вам решать, это я просто относительно enca пометку сделал в большей степени для тех людей которые систему в минимальном размере стараются держать, хоть она много и не занимает эта библиотека.

***
Ниже ссылки где можно взять готовые SlackBuild'ы:
* librcd: [SBo](https://slackbuilds.org/result/?search=librcd&sv=) и [PhantomX](https://github.com/PhantomX/slackbuilds/tree/master/librcd) | enca: [SBo](https://slackbuilds.org/result/?search=enca&sv=), [PhantomX](https://github.com/PhantomX/slackbuilds/tree/master/enca)
* [librcc](https://github.com/PhantomX/slackbuilds/tree/master/librcc) - PhantomX

собираем librc* по этим СлакБилдам (или пишем свои) - они нам необходимы для пересборки с патчем taglib.

Далее, берем патчи из [rusxmms/patches](http://darksoft.org/files/rusxmms/patches), распаковываем и пересобираем taglib:
* SlackBuild, slack-desc и исходники берем у самого Патрика: [source/l/taglib](https://mirror.yandex.ru/slackware/slackware-14.2/source/l/taglib/)
* taglib-csaВЕРСИЯ.tar.bz2 распаковываем в каталог вместе с исходниками, единственное что нам необходимо добавить в SlackBuild строчки с применением патчей перед cmake:
```
cd $TMP/taglib-$VERSION || exit 1
for p in `ls ../taglib | grep -e .patch -e .diff | grep $VERSION` ; do
 patch -p1 --verbose < ../taglib/$p || exit 1
 install -Dm644 ../taglib/$p $PKG/usr/doc/taglib-${VERSION}
done
```
Добавляем данные строчки (строчку) в taglib.SlackBuild, собирайте и устанавливайте. 

И в принципе все, перезапускайте плеер, если запущен и наслаждайтесь реультатом.
* После каждой сборки `./*.SlackBuild`, как собрали устанавливайте так:
  * `# upgradepkg --reinstall --install-new ПАКЕТ.txz`
* После пересборки taglib, н-р: qmmp, clementine, 
  * плеер перезапускаем и по-новой закидываем файлы в плейлист.
***

##### slackware-14.2 - taglib-1.10.1
* LibRCD: [librcd-0.1.14](http://darksoft.org/files/rusxmms/librcd-0.1.14.tar.bz2) +/- Enca: [enca-1.19](https://slackbuilds.org/repository/14.2/libraries/enca/)
* LibRCC: [librcc-0.2.12](http://darksoft.org/files/rusxmms/librcc-0.2.12.tar.bz2)
* taglib-1.10: [taglib-csa11](http://darksoft.org/files/rusxmms/patches/taglib-csa11.tar.bz2)
```
cd $TMP/taglib-$VERSION || exit 1
patch -p1 --verbose < $CWD/taglib-1.10-ds-rusxmms.patch || exit 1
```

##### slackware-14.1-current - taglib-1.9.1
* я задействовал librcc-0.2.12, librcd-0.1.11
* патчи для taglib-1.9.1 из [taglib-csa10](http://darksoft.org/files/rusxmms/patches/taglib-csa10.tar.bz2)
```
patch -p1 --verbose < $CWD/taglib-1.9.1-ds-rusxmms.patch || exit 1
patch -p1 --verbose < $CWD/taglib-1.9.1-ds-rusxmms-enforce.patch || exit 1
```
