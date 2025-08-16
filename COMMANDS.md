## PostgreSQL

```bash
docker exec -it <container>  
```

```bash
psql -U <user> -d <database>
```

## SQLServer

```bash
docker exec -it <container> /opt/mssql-tools/bin/sqlcmd -S localhost -U <user> -P <password> 
```

## MySQL
```bash
docker exec -it <container> bash mysql -u <user> -p
```


## MongoDB

```bash
docker exec -it <container> mongosh -u <user> -p <password> --authenticationDatabase <authDB> 
```

## Redis

```bash
docker exec -it <container> redis-cli -a <password> 
```