Мануал для Unix подібних систем. Якщо Windows використовуйте WSL

Попередньо потрібно мати встановлений [Docker](https://docs.docker.com/engine/install/)

```shell
$ git clone git@github.com:uzurpastor/domino.git 
$ cd ./domino
$ docker-compose up api    # бекенд
$ docker-compose up client # фронтенд
$ docker-compose up yaichi # реверсивне проксіонування Docker в develop оточенні 
```


Якщо мається встановлений локально Postgres то порт 5432 буде конфліктувати з конейнером тому потрібно зупинити демон
```shell
$ sudo systemctl stop postgresql
```

Якщо ви використовуєте Docker у Linux, нові створені напрямні файлів належать root. Це відбувається тому, що контейнер працює від імені користувача root. Якщо це так, змініть право власності на нові файли.
```shell
$ sudo chown -R $USER:$USER <root project dir>
```

Корисні докер комманди:
```shell
$ docker ps -a -q # show all quiet docker process
$ docker stop <container id> # stop the container
$ docker rm  <container id> # remove the container

$ docker stop $(docker ps -a -q) # stop all containers
$ docker rm $(docker ps -a -q) # remove all containers

$ docker-compose run <container> <command> # run command in the container
```