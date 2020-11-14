
### Récupérer l'image.

```
[hypriot]$ docker pull grafana/grafana
```

![pictures/grafana.png](https://github.com/j-fremont/weather-station/blob/master/pictures/grafana.png)

### Charger une source de données.

Menu Configuration, Data Source, Add Data Source, InfluxDB.

URL: http://192.168.1.10:8086
Database: homedb

### Réinitialiser le mot de passe admin

$ docker exec -it <container id> grafana-cli admin reset-admin-password <mot de passe>

### API client

https://grafana.com/docs/grafana/latest/http_api/user/

Liste des utilisateurs.

$ curl -v --header "Accept: application/json" --header "Content-Type: application/json" --header "Authorization: Basic YWRtaW46YWRtaW4=" --request GET --location http://192.168.1.10:3005/api/users?perpage=10&page=1

