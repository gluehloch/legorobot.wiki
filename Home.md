Welcome to the legorobot wiki!

Diese Seite befindet sich im Zustand 'Konstruktion', 'Brainstorming', 'Sammeln', ....

# TODO: Roberta

[Roberta Lab ev3dev](https://github.com/OpenRoberta/robertalab-ev3dev)

# TODO: ev3dev

[ev3dev.org starten](http://www.ev3dev.org/docs/getting-started/)

Zum Brennen des ev3dev 

[etcher](https://etcher.io/)

```
ssh robot@192.168.0.130
Password: maker
```

Aktualisieren der Distribution (Vorsicht: Sehr langsam. Kann Stunden dauern. Lieber die SD-Card neu flashen)
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
```

### Falls nur das Python Modul ein Update erhalten soll:
```
sudo apt-get update
sudo apt-get install --only-upgrade python3-ev3dev
```
### Abfrage der ev3dev Version
```
ev3dev-sysinfo -m
```

### Kopieren einer Datei per SCP auf den Roboter (Beispiel):
```
scp "./ejdk-8-fcs-b132-linux-arm-sflt-03_mar_2014.tar.gz" "robot@192.168.1.85:/home/robot"
```

### Hier gibt es ein paar Tipps und Anleitungen auf Anfänger-Niveau
* [learn ev3 python basics](https://sites.google.com/site/ev3python/learn_ev3_python/basics-1)
* [learn ev3 python workflows](https://sites.google.com/site/ev3python/learn_ev3_python/workflows)

### Installation von PyCharm und die ev3dev Sourcen
Hier wird vorgeschlagen, den Code per GIT zwischen dem Rechner und dem Roboter zu synchronisieren.
* [Pycharm und GIT](http://www.ev3dev.org/docs/tutorials/setting-up-python-pycharm/)

```
pip3 install python-ev3dev
```