## First start
Мануал для Unix подібних систем. Якщо Windows використовуйте WSL

Попередньо потрібно мати встановлений [Docker](https://docs.docker.com/engine/install/)

```shell
$ git clone git@github.com:uzurpastor/domino.git 
$ cd ./domino

# Setup
$ docker-compose run frontend yarn # frontend
$ docker-compose run backend bin/rails db:create db:migrate # backend

# Start
$ docker-compose up -d   
```

## Ports 
- http://localhost/        -- yaichi - список доступних конейнерів
- http://client.localhost/ -- client - frontend
- http://api.localhost/    -- api    - backend
 
## Problems
Якщо мається встановлений локально Postgres то порт 5432 буде конфліктувати з конейнером тому потрібно зупинити демон
```shell
$ sudo systemctl stop postgresql
```

Якщо ви використовуєте Docker у Linux, нові створені напрямні файлів належать root. Це відбувається тому, що контейнер працює від імені користувача root. Якщо це так, змініть право власності на нові файли.
```shell
$ sudo chown -R $USER:$USER <root project dir>
```

## Useful
Корисні докер комманди:
```shell

$ docker-compose up client # зедеплоїти frontend
$ docker-compose up api    # зедеплоїти backend
$ docker-compose up yaichi # задеплоїти реверсивне проксіонування develop оточенні 

$ docker ps -a -q # show all quiet docker process
$ docker stop <container id> # stop the container
$ docker rm  <container id> # remove the container

$ docker stop $(docker ps -a -q) # stop all containers
$ docker rm $(docker ps -a -q) # remove all containers

$ docker-compose run <container> <command> # run command in the container
```