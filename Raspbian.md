Flash Raspbian in a SD card.

```
$ dd bs=4M if=2018-11-13-raspbian-stretch-lite.img of=/dev/sdb conv=fsync
```

Pour ouvrir un SSH dès la première connexion, placer un fichier vide nommé *ssh* sur la partition boot.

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

Pour configurer une IP fixe sur le Raspberry, dans /etc/dhcpcd.conf :
```
static ip_address=192.168.1.10/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1
```

Et relancer la configuration réseau.
```
[pi@raspberry]$ sudo /etc/init.d/networking restart
```

Pour installer Docker sur Raspbian : https://devdojo.com/bobbyiliev/how-to-install-docker-and-docker-compose-on-raspberry-pi.
```
[pi@raspberry]$ curl -sSL get.docker.com | sh
[pi@raspberry]$ sudo usermod -aG docker pi
```

et relancer.
