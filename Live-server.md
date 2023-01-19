Instructions to configure the local Solr on the server the day of the workshop.

Update Apache to point to our local Solr 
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



