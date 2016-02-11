

```
docker run -it --link some-mysql:mysql --rm mysql sh -c 'exec mysql -h 192.168.99.100  -P 3306 -u artists -partists_1'
```