

Installing Docker

```
$ docker run --name some-mysql -e MYSQL_ROOT_PASSWORD=password -p 3306:3306 -d mysql
```

Put appropriate rights

```
mysql> create database etudiants;
mysql> create user 'etudiants'@'127.17.0.1' identified by 'etudiants_1';
mysql> grant all on etudiants.* to 'etudiants'@'172.17.0.1';
```

Running docker CLI
```
docker run -it --link some-mysql:mysql --rm mysql sh -c 'exec mysql -h 192.168.99.100  -P 3306 -u etudiants -p '
```