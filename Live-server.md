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

