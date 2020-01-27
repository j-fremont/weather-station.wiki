Vérifier la version du Raspberry.
```
[pi@raspberry]$ uname -m
armv6l
[pi@raspberry]$ wget http://nodejs.org/dist/v10.16.2/node-v10.16.2-linux-armv6l.tar.xz
...
[pi@raspberry]$ tar xvf node-v10.16.2-linux-armv6l.tar.xz
```

Dans ~/.profile.
```
export NODEJS_HOME=/home/pi/node-v10.16.2-linux-armv6l
export PATH=$PATH:$NODEJS_HOME/bin
```

Puis prendre en compte les modifications.
```
[pi@raspberry]$ source ~/.profile
```

## Avec Docker

Récupérer l'image.

```
[hypriot]$ docker pull node
```

