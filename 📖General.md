## File __init__.py
import libraries, classes

## Application
allow your app appears on filter application on file **__manifest__.py**

```'application': True,```

## Module auto update
![2025_04_07_09-56-56.png](images/2025_04_07_09-56-56.png)
(Section 4.14)

## models folder
logic algorithm of your module

## Create Scaffold or Module Structure Demo
```
docker exec -it odoo-docker-web-1 python3 odoo-bin scaffold mi_modulo /mnt/extra-addons
```
## Module create database table
![2025_04_07_20-17-09.png](images/2025_04_07_20-17-09.png)

## Permission on WSL2 ubuntu:
```
ls -ld /home/admin1/odoo-docker/addons/mi_modulo_personal/models
sudo chown -R admin1:admin1 /home/admin1/odoo-docker/addons/mi_modulo_personal/models
sudo chmod -R 755 /home/admin1/odoo-docker/addons/mi_modulo_personal/models
```
if you miss this permission you cannot save or create files from windows 11 PyCharm to Docker or WSL2 Ubuntu.

## find folder 
find / -name "odoo-bin" 2>/dev/null