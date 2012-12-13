## In ubuntu

Ubuntu users can install everpad from [ppa](https://launchpad.net/~nvbn-rm/+archive/ppa):
```
sudo add-apt-repository ppa:nvbn-rm/ppa
sudo apt-get update
sudo apt-get install everpad
```

## Other linux

You need to install alternatives for ubuntu packages:
```
python-pyside.qtcore ,python-pyside.qtgui, python-dbus, python-beautifulsoup, python-pysqlite2, 
python-keyring, python-support, python-sqlalchemy, python-oauth2, python-unity-singlet, python-magic,
python-pyside.qtwebkit, python-html2text, gtk2-engines-pixbuf
```

And optionaly:
```
sni-qt
```

Clone repository and install everpad:
```
git clone git@github.com:nvbn/everpad.git
cd everpad
python setup.py install
```


## Gnome shell
For properly work of everpad in gnome shell you need to install [Top icons extension](https://extensions.gnome.org/extension/495/topicons/).