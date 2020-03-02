Sur https://hub.docker.com/r/hypriot/rpi-noip.

Récupérer l'image.

```
[hypriot]$ docker pull hypriot/rpi-noip
```

Configurer.

```
[hypriot]$ docker run -ti -v "noip:/usr/local/etc/" hypriot/rpi-noip noip2 -C
```

Lancer.

```
[hypriot]$ docker run -d -v "noip:/usr/local/etc/" --restart=always --name=rpi-noip hypriot/rpi-noip
```