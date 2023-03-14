# Remove docker containers
```
docker stop solr-container
docker rm solr-container

# DANGER!!!
docker system prune -a -f
```


# Docker shell
```
docker exec -it solr-container /bin/bash
```


# Recreate Solr core
```
docker exec -it solr-container solr delete -c bibdata
docker exec -it solr-container solr create_core -c bibdata
docker exec -it solr-container post -c bibdata books.json
```


# JSON pretty with jq
```
jq .[:2] books.json
```

