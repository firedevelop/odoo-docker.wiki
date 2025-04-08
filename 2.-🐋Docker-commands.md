## Start Docker
Tips: if doesn't work the command, start the container manually from windows Docker Desktop and will work.

```docker exec -it odoo-docker-web-1 bash```

## Docker Restart
```
docker-compose down
docker-compose up -d
```

## Docker check running
docker ps

## Docker version 

## Delete and Clean Docker volumes
docker volume prune

# Models
Nomrmal = models.Model
Abstract = se usan para ser heredados
Transitorios = no se guarda en base de datos, se utilizan para Wizard.

# PgAdmin from windows 11 connect to WSL2 Ubuntu Docker
from WSL get the ip:
```ip addr | grep inet```

output:
```
    inet 172.17.108.98/20 brd 172.17.111.255 scope global eth0
```
here the ip 172.17.108.98