# Hypriot

Flash Hypriot in a SD card.

```
$ dd bs=4M if=hypriotos-rpi-v1.11.3.img of=/dev/sdb conv=fsync
```

Pour lancer un conteneur qui ne s'arrête pas : CMD tail -f /dev/null
