

Installing Docker

```
docker run --name some-mysql -e MYSQL_ROOT_PASSWORD=password -p 3306:3306 -d mysql
```

Running docker CLI
```
docker run -it --link some-mysql:mysql --rm mysql sh -c 'exec mysql -h 192.168.99.100  -P 3306 -u artists -partists_1'
```