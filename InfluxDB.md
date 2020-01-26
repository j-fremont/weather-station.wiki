https://bentek.fr/influxdb-grafana-raspberry-pi/

Install.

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
> insert temperature sensor1=18.5
> insert temperature sensor2=35.8
> select * from temperature
name: temperature
time                           sensor1 sensor2
----                           ------- -------
2019-09-15T10:20:23.709379761Z 18.5    
2019-09-15T10:20:46.326459395Z         35.8
> drop series from temperature
> drop series from humidity
> drop series from luminosity
> select * from temperature group by * order by desc limit 2
> select mean(temperature),mean(humidity),mean(luminosity) from weather where sensor='room1' group by time(10s) fill(0) order by desc
> exit
```

Lancer le conteneur Influxdb.

```
[hypriot]$ mkdir -p /srv/docker/influxdb
[hypriot]$ docker run -p 8086:8086 -v /srv/docker/influxdb:/var/lib/influxdb influxdb
```

Lancer un client distant.

```
$ influx -host 192.168.1.10 -port 8086 -precision rfc3339
```
