Flash Raspbian in a SD card.

```
$ dd bs=4M if=2018-11-13-raspbian-stretch-lite.img of=/dev/sdb conv=fsync
```

Pour changer le clavier en AZERTY.

```
$ sudo raspi-config
```

Dans Localisation Options, Change Keyboard Layout, Conserver le choix par défaut "Generic 105-Key (Intl) PC", puis sélectionner le choix "French". Sélectionner le clavier "The default for the keyboard layout", et sélectionner le choix "No compose key".

Dans Interfacing Options, activer le serveur SSH.

Dans Network Options, Wi-fi, entrer le SSID et le PSK.

Install tools.

```
$ sudo apt-get install git
```