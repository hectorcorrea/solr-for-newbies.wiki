First install Apache and configure it to handle port 80: https://github.com/hectorcorrea/ubuntuserver/blob/main/apache.md


Then configure Apache to point to our Solr instance running on the server:

```
$ vi /etc/apache2/sites-enabled/000-default.conf

# Add this at the bottom of the <VirtualHost>
# 
# == Redirect to Solr ==
# ProxyPreserveHost On
# ProxyPass "/"  "http://localhost:8983/"
# ProxyPassReverse "/" "http://localhost:8983/"
```

Restart apache
```
$ systemctl restart apache2
```


Recreating and re-populating our Solr core
```
$ su - solruser

$ curl -OL https://raw.githubusercontent.com/hectorcorrea/solr-for-newbies/main/books.json
$ /opt/solr/bin/solr delete -c bibdata
$ /opt/solr/bin/solr create_core -c bibdata
$ /opt/solr/bin/post -c bibdata books.json
$ /opt/solr/bin/solr create_core -c empty_core
```



