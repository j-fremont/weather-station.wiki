# Welcome to the weather-station wiki

Station météo pour la maison.

## Partie serveur (Raspberry)

1. Installation du broker MQTT
2. Installation du serveur NodeJS
3. Développement de l'application React
4. Installation d'un reverse proxy Nginx
5. Installation d'InfluxDB




Configurer le transfert de port sur la box.

### Installation d'InfluxDB

https://www.terminalbytes.com/temperature-using-raspberry-pi-grafana/



## Partie capteurs (Arduino, ESP8266,...)

Arduino + Ethernet shield

### Capteur d'humidité et températeur DHT11

Aller sur https://github.com/adafruit/DHT-sensor-library et télécharger la librairie.

Télécharger également https://github.com/adafruit/Adafruit_Sensor.

Dézipper et copier ces deux librairies dans ~/arduino-1.8.5/libraries/.

### Ethernet

Simplement inclure Ethernet.h. Une alternative à MQTT et d'utiliser la librarie SPI pour une liaison serie (voir dans les exemples de l'Arduino Studio).

### Client MQTT

Lancer l'IDE Arduino et installer PubSubClient : menu Croquis/Inclure une bibliothèque/Gérer les bibliothèques (filtrer la recherche avec "MQTT").

Si besoin, un exemple de subscribe avec callback ici : http://www.rgot.org/mqtt-utilisation-avec-arduino/.

https://www.carnetdumaker.net/articles/utiliser-les-entrees-sorties-numeriques-dune-carte-arduino-genuino/

### ESP8266 sur Arduino IDE

Sur https://github.com/esp8266/Arduino/blob/master/README.md.

Lancer l'IDE Arduino.

Dans Préférences, ajouter l'URL https://arduino.esp8266.com/stable/package_esp8266com_index.json.

Dans Outils, Gestionnaire de cartes, Installer ESP8266.

https://www.fais-le-toi-meme.fr/fr/electronique/tutoriel/programmes-arduino-executes-sur-esp8266-arduino-ide

Pour Télécharger un sketch :

https://www.instructables.com/id/Minitaure-Weather-Station-ESP8266/

https://www.instructables.com/id/ESP-12F-ESP8266-Module-Minimal-Breadboard-for-Flas/

1. Avant la fin de la compilation, rester appuyer sur le bouton Flash.
2. Puis pendant "Connecting........_____....._____....._____....._____....._", appui bref sur le bouton Reset.
3. A la fin de "Wrote XXXXXX bytes...", relacher le bouton Flash.

### Problème "Carte generic (plateforme esp8266, package esp8266) est inconnue" quand on compile le sketch

Il y a deux versions de la librairie esp8266 dans /root/.arduino15.

Aller dans Préférences et cliquer sur le lien en bas /root/.arduino15/preferences.txt.

Dans /root/.arduino15/packages/esp8266/hardware/esp8266/2.5.1, supprimer la librairie en trop.


