```
Сборка через sbopkg различного полезного софта
с зависимостями и ключами (шпаргалка)
```
> `sbopkg -Bki "ПАКЕТ1 ПАКЕТ2 и Т.Д."`

## 14.2
* liferea `# sbopkg -i "libwebp geoclue webkitgtk3 libpeas json-glib liferea "`
* brackets `# sbopkg -i "libgcrypt15 brackets "`
* vbam `# sbopkg -i "gtkglext gtkglextmm vbam "`
###### lutris
```
# slackpkg install csb:python3
# sbopkg -i "python3-PyYAML pyxdg lutris "
```
###### gajim 
```
# slackpkg install alien:pycrypto
# sbopkg -i "enum34 ipaddress pyasn1 idna asn1crypto pycparser cffi six pyparsing packaging "
# sbopkg -i "cryptography pyOpenSSL python-nbxmpp gajim "`
```

## 14.1
* qt5 `# sbopkg -i "qt-creator qt5 libxkbcommon "`
* lua `# sbopkg -i "lua tolua++ "`
* tint2 `# TINT2CONF_BUILD=ON ADD_EXAMPLES=ON sbopkg -i "imlib2 tint2"`
* filezilla `# sbopkg -i "wxGTK3 libfilezilla filezilla "`
* nomacs `# sbopkg -i "opencv LibRaw nomacs "`
* exaile `# sbopkg -i "mutagen gst-python exaile"`
* deadbeef `# sbopkg -i "jansson json-glib deadbeef"`
* clementine `# sbopkg -i "librcd protobuf clementine gst-plugins-ugly "`
* audacity `# sbopkg -i "twolame soundtouch wxPython audacity lame"`
* tilda `# sbopkg -i "vte3 confuse tilda"`
* recordmydesktop `# sbopkg -i "recordmydesktop gtk-recordmydesktop qt-recordmydesktop "`
* gparted `# sbopkg -i "libsigc++ glibmm cairomm pangomm atkmm mm-common gtkmm gparted "`
* gdm `# sbopkg -i "libgnomecanvas gdm "`
* mousepad `# sbopkg -i "gtksourceview mousepad "`
* catfish `# sbopkg -i "pexpect pyxdg pygobject3 catfish"`
* chromium-bsu `# sbopkg -i "ftgl chromium-bsu "`
* warzone2100 `# sbopkg -i "physfs warzone2100 "`
* mednafen `# sbopkg -i "configobj mednafen mfe "`
* vbam `# sbopkg -i "pangox-compat gtkglext gtkmm gtkglextmm vbam "`
* fceux `# sbopkg -i "scons lua fceux "`
###### gajim 
```
# sbopkg -i "pysetuptools pycparser cffi six enum34 pyasn1 cryptography "
# sbopkg -i "pycrypto python-gnupg pygpgme docutils pyOpenSSL python-nbxmpp gajim "`
```
