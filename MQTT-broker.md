# MQTT broker install

Se logger sur le Raspberry.
```
[fremont@presario]$ ssh pi@192.168.1.xx
```

Installer Mosquitto.
```
[pi@raspberry]$ sudo apt-get install mosquitto mosquitto-clients
```

Pour démarrer Mosquitto automatiquement.
```
[pi@raspberry]$ sudo systemctl enable mosquitto.service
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

Pour tester le serveur MQTT, sur un terminal du PC, installer le client Mosquitto.
```
[fremont@presario]$ sudo apt-get install mosquitto-clients
```

Sur un autre PC (le Raspberry pas exemple), souscrire au topic.
```
[pi@raspberry]$ mosquitto_sub -d -t test
```

Et publier un message sur un topic du broker MQTT.
```
[fremont@presario]$ mosquitto_pub -d -h 192.168.1.10 -t test -m "Hello world"
Client mosqpub|3940-fremont-Pr sending CONNECT
Client mosqpub|3940-fremont-Pr received CONNACK
Client mosqpub|3940-fremont-Pr sending PUBLISH (d0, q0, r0, m1, 'test', ... (11 bytes))
Client mosqpub|3940-fremont-Pr sending DISCONNECT
```
