Documentation de la librairie InfluxDB Javascript : https://node-influx.github.io/

https://bentek.fr/influxdb-grafana-raspberry-pi/

Install.

Voir https://docs.influxdata.com/influxdb/v1/introduction/install/.

```
[pi@raspberry]$ sudo -i
[pi@raspberry]$ curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -
[pi@raspberry]$ echo "deb https://repos.influxdata.com/debian stretch stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
[pi@raspberry]$ sudo apt-get update
[pi@raspberry]$ sudo apt-get install influxdb
[pi@raspberry]$ sudo vi /etc/influxdb/influxdb.conf
```

Configure.

```
[http]
  # Determines whether HTTP endpoint is enabled.
  enabled = true

  # The bind address used by the HTTP service.
  bind-address = ":8086"

  # Determines whether user authentication is enabled over HTTP/HTTPS.
  auth-enabled = false
```

Run & test.

```
[pi@raspberry]$ sudo service influxdb restart
[pi@raspberry]$ influx -precision rfc3339
Connected to http://localhost:8086 version 1.7.8
InfluxDB shell version: 1.7.8
> create database homedb
> show databases
...
homedb
> use homedb
Using database homedb
> insert weather,sensor=inside temperature=10
> insert weather,sensor=inside humidity=20
> select * from weather
name: weather
time                           humidity sensor   temperature
----                           -------- ------   -----------
2020-01-27T12:36:36.246296947Z          inside   0
2020-01-27T12:36:45.944641169Z 0        inside   
> drop series from weather
> select mean(temperature) as mean_temp, mean(humidity) as mean_hum from weather where sensor='inside' group by time(10s) fill(0) order by desc limit 30
name: weather
time                 mean_temp mean_hum
----                 --------- --------
2020-01-27T12:42:20Z 0         0
...
2020-01-27T12:40:50Z 0         0
2020-01-27T12:40:40Z 0         20
2020-01-27T12:40:30Z 0         0
2020-01-27T12:40:20Z 10        0
> exit
```

# Avec Docker

Récupérer l'image.

```
[hypriot]$ docker pull influxdb
```

Lancer le conteneur Influxdb.

```
[hypriot]$ mkdir -p /srv/docker/influxdb
[hypriot]$ docker run -p 8086:8086 -e INFLUXDB_DB=homedb -v /srv/docker/influxdb:/var/lib/influxdb influxdb
```

Lancer un client distant.

```
influx -host 192.168.1.10 -port 8086 -precision rfc3339
```
