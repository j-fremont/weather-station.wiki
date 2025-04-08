![pictures/home.drawio.png](https://github.com/j-fremont/weather-station/blob/master/pictures/home.drawio.png)

Capteurs.
+ DHT11 : humidité et température.
+ BMP280 : pression barométrique, température et altitude.
+ TLS2591 : luminosité.

Contrôleurs.
+ [Arduino](Arduino) Uno & Ethernet shield.
+ [ESP8266](ESP8266), series 01 et 12F.

Serveur sur Raspberry PI 4, avec :
+ [Mosquitto](Mosquitto) : broker MQTT.
+ [NodeJS](NodeJS) : serveur Express et app React.
+ [Nginx](Nginx) : reverse proxy.
+ [InfluxDB](InfluxDB) : time series database.
+ [Grafana](Grafana) : data vizualisation.
+ [NoIP](NoIP) : pour les accès depuis le WAN.

Commencé avec [Raspbian](Raspbian) puis avec [Hypriot](Hypriot).
