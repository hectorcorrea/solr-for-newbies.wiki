# Some interesting readings
* https://opensourceconnections.com/blog/2015/10/16/bm25-the-next-generation-of-lucene-relevation/
* Bill Dueber's [Stupid Solr tricks: Introduction](http://robotlibrarian.billdueber.com/2012/02/stupid-solr-tricks-introduction/)
* [Data Import Handler](https://www.searchstax.com/blog/importing-data-into-apache-solr/) - Deprecated in Solr 9 https://solr.apache.org/guide/8_9/uploading-structured-data-store-data-with-the-data-import-handler.html
* [Solr Regex Query Tutorial](https://1opensourcelover.wordpress.com/2013/09/29/solr-regex-tutorial/)

# Remove docker containers
```
docker stop solr-container
docker rm solr-container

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


# JSON pretty
```
jq .[:2] books.json
```


# Misc

* Docker Supported on MacOS 11.x and newer (i.e. not on 10.x Catalina)
* Should I add regex examples? (e.g. `subjects_all_txts_en:/commu.*/`)
