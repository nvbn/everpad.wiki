## In ubuntu

Ubuntu users can install everpad from [ppa](https://launchpad.net/~nvbn-rm/+archive/ppa):
```
sudo add-apt-repository ppa:nvbn-rm/ppa
sudo apt-get update
sudo apt-get install everpad
```

Ubuntu 11.10 users need to run:
```
sudo apt-get install python-dev python-pip gcc
sudo pip install regex
```

## Other linux

You need to install alternatives for ubuntu packages:
```
python-pyside.qtcore ,python-pyside.qtgui, python-dbus, python-beautifulsoup, python-pysqlite2, 
python-keyring, python-support, python-sqlalchemy, python-oauth2, python-magic,
python-pyside.qtwebkit, python-html2text, gtk2-engines-pixbuf, python-regex
```

And optionaly:
```
sni-qt, python-unity-singlet
```

Clone repository and install everpad:
```
git clone git@github.com:nvbn/everpad.git
cd everpad
python setup.py install
```


## Gnome shell
You can find everpad in notification area:

![notification area](http://ubuntuone.com/3CMesDnvAWrir1y7hGluuB)

For tray icon you need to install [Top icons extension](https://extensions.gnome.org/extension/495/topicons/).