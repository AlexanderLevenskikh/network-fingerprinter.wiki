#### Установка (Ubuntu server)

* Необходимо установить `docker` и `docker-compose`:
```
# apt install docker.io
# apt install docker-compose
```

* Клонирование репозитория docker-elk 
```
git clone git@github.com:deviantony/docker-elk.git
docker-compose up
chmod 666 /var/run/docker.sock
```
