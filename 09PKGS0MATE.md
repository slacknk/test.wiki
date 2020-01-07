## MSB
* Основной сайт по MATE для slackware от Willy: [MATE SlackBuilds](http://mateslackbuilds.github.io/)
  * вот его блог: : [SlackBlogs](http://slackblogs.blogspot.ru/) , здесь он (не только по MATE) описывает состояние дел
* Репозиторий msb (MATE SlackBuilds) этого самого: http://slackware.org.uk/msb/
  * а вот и так сказать ReadMe для установки контента из него http://slackware.org.uk/msb/MSB_SLACKPKG+

Т.е. задача сводится к тому:

1. Поставить Slackware (релизную, сейчас 14.1, если что когда 14.2 или другая выйдет я честно не знаю)
1. Обновиться через slackpkg (не +)
1. Поставить [slackpkg+](http://slakfinder.org/slackpkg+/)
1. Подключить его репозиторий c msb-пакетами (/etc/slackpkg/slackpkgplus.conf
) и обновиться, н-р для 32 и mate-1.10:
```
REPOPLUS=( msb32 )
MIRRORPLUS['msb32']=http://slackware.org.uk/msb/14.1/1.10/x86/
```
... в принципе и так далее, как описано в http://slackware.org.uk/msb/MSB_SLACKPKG+
```
Here are the instructions to use MSB repository through slackpkg+

1. Download and install slackpkg+ package from http://slakfinder.org/slackpkg+/
2. Add msb on REPOPLUS line so that it will become like this
   REPOPLUS=( slackpkgplus alienbob restricted slacky msb )
   You may remove other repositories (except slackpkgplus) if you don't use it 
3. Add msb repository information and match it with your Slackware and 
   MSB version, and your architecture
   Example:

   For Slackware 14.1 (32 bit) and MATE 1.12:
   MIRRORPLUS['msb']=http://slackware.uk/msb/14.1/1.12/x86/

   For Slackware 14.1 (64 bit) and MATE 1.12:
   MIRRORPLUS['msb']=http://slackware.uk/msb/14.1/1.12/x86_64/
4. Run slackpkg update gpg && slackpkg update
5. You can start managing your MSB packages through slackpkg+
```
Так же, 1.12 пока он не выложил, но вот для 1.10 различные файлы имеются для чтения 
* http://slackware.org.uk/msb/14.1/1.10/x86/ то же на них стоит обратить внимание, в частности:
* KNOWN_ISSUES.TXT
* MATE-1.10-CHANGES.TXT
* UPGRADE.TXT

***

А вот еще по MSB различные доп.компоненты, которые авторы по той-иной причине не выключил в состав пакетов:
* https://github.com/mateslackbuilds/msb/tree/14.1-mate-1.12/testing

в принципе можно самому собрать и поставить, если сильно уж нужны, там он вроде поясняет про каждый
