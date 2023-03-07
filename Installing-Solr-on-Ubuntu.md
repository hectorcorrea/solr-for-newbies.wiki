## Install dependencies

As the `root` user install these dependencies:
```
$ java -version
  # java command not found
$ apt-get update
$ apt-get install default-jre
$ java -version
  # displays version of Java installed
$ apt install unzip
```

## Create a new account
It is not recommended to run Solr as `root`, so let's create a [new user with sudo access](https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart) that we will use instead of `root`. 

SSH to the machine as `root` and then:
```
$ adduser solruser
$ usermod -aG sudo solruser 
$ su - solruser
$ ls /root    
  # access denied
$ sudo ls /root 
  # works 
```


## Installing Solr as a program (quick and dirty)
This is a rather quick and dirty way of getting Solr running on the box for testing purposes.

```
$ su - solruser
$ curl -OL http://archive.apache.org/dist/solr/solr/9.1.0/solr-9.1.0.tgz
$ tar zxvf solr-9.1.0.tgz
$ cd ~/solr-9.1.0/bin
$ ./solr status
  # No Solr nodes are running.
$ ./solr start
$ ./solr create -c bibdata
```

...and then to test it:

```
$ curl 'http://localhost:8983/solr/bibdata/select?q=*'
  # ...
  #  "response":{"numFound":0,"start":0,"docs":[]
  # ...
```

Under this setup the Solr binaries and you core data are under the home directory of the `solruser` account, for example: `/home/solruser/solr-9.1.0/`

To stop Solr you'll run these commands:
```
$ ./solr status
$ ./solr stop
```


## Installing Solr as a service (preferred)
This is the preferred method to install Solr but it is a bit more convoluted since it requires a few extra steps and switching back and forth between accounts. The advantage is that Solr will be installed as a service and will automatically restart when the machine is rebooted.

Download and install Solr as a service using the `root` account:
```
$ curl -OL http://archive.apache.org/dist/solr/solr/9.1.0/solr-9.1.0.tgz
$ tar zxvf solr-9.1.0.tgz
$ cd ~/solr-9.1.0/bin
$ ./install_solr_service.sh /root/solr-9.1.0.tgz -u solruser

  # 
  # Extracting /root/solr-9.1.0.tgz to /opt
  # Installing symlink /opt/solr -> /opt/solr-9.1.0 ...
  # Installing /etc/init.d/solr script ...
  # Installing /etc/default/solr.in.sh ...
  # Service solr installed.
  # Customize Solr startup configuration in /etc/default/solr.in.sh
  # ...
  # Jan 17 16:10:22 solr-server systemd[1]: Started LSB: Controls Apache Solr as a Service.
  # 
```

Now, switch to the `solruser` user and create a new core:
```
$ su - solruser
$ cd /opt/solr/bin
$ ./solr create -c bibdata
```

...and then to test it:

```
$ curl 'http://localhost:8983/solr/bibdata/select?q=*'
  # ...
  #  "response":{"numFound":0,"start":0,"docs":[]
  # ...
```

Under this setup the Solr binaries are under `/opt/solr` and your core data is under `/var/solr/data`.

As the `solruser` you can check the status of the Solr service, start it, and stop it via these commands:
```
$ sudo service solr status
$ sudo service solr stop
$ sudo service solr start
```

## Exposing Solr through port 80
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


## Recreating and re-populating our Solr core
```
$ su - solruser

$ curl -OL https://raw.githubusercontent.com/hectorcorrea/solr-for-newbies/main/books.json
$ /opt/solr/bin/solr delete -c bibdata
$ /opt/solr/bin/solr create_core -c bibdata
$ /opt/solr/bin/post -c bibdata books.json
$ /opt/solr/bin/solr create_core -c empty_core
```
