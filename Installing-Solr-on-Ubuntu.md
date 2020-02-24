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
$ curl http://archive.apache.org/dist/lucene/solr/8.4.1/solr-8.4.1.zip > solr-8.4.1.zip
$ unzip solr-8.4.1.zip
$ cd ~/solr-8.4.1/bin
$ ./solr status
  # No Solr nodes are running.
$ ./solr start
$ ./solr create -c bibdata
```

...and then to test it:

```
$ curl "http://localhost:8983/solr/bibdata/select?q=*"
  # ...
  #  "response":{"numFound":0,"start":0,"docs":[]
  # ...
```

Under this setup the Solr binaries and you core data are under the home directory of the `solruser` account, for example: `/home/solruser/solr-8.4.1/`

To stop Solr you'll run these commands:
```
$ cd ~/solr-8.4.1/bin
$ ./solr status
$ ./solr stop
```


## Installing Solr as a service (preferred)
This is the preferred method to install Solr but it is a bit more convoluted since it requires a few extra steps and switching back and forth between accounts. The advantage is that Solr will be installed as a service and will automatically restart when the machine is rebooted.

Download and install Solr as a service using the `root` account:
```
$ curl http://archive.apache.org/dist/lucene/solr/8.4.1/solr-8.4.1.zip > solr-8.4.1.zip
$ unzip solr-8.4.1.zip
$ cd ~/solr-8.4.1/bin
$ ./install_solr_service.sh /root/solr-8.4.1.zip -u solruser
```

Now, switch to the `solruser` user and create a new core:
```
$ su - solruser
$ cd /opt/solr/bin
$ ./solr create -c bibdata
```

...and then to test it:

```
$ curl "http://localhost:8983/solr/bibdata/select?q=*"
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


## Making it available on port 80
Proxying port 80 to Solr via Apache reverse proxy: https://github.com/hectorcorrea/ubuntuserver#installing-and-configuring-apache


## Authentication (unfinished)
Solr Authentication
https://lucene.apache.org/solr/guide/7_0/basic-authentication-plugin.html

Create a security.json file under server/solr/ with a default user of solr password SolrRocks

```
{
  "authentication":{
    "blockUnknown":true,
    "class":"solr.BasicAuthPlugin",
    "credentials":{
    "solr":"IV0EHq1OnNrj6gvRCwvFwTrZ1+z1oBbnQdiVC3otuq0= Ndd7LKvVBAaZIF0QAVi1ekCfAJXr1GGfLtRUXhgrF8c="},
    "":{"v":0}},
  "authorization":{
    "class":"solr.RuleBasedAuthorizationPlugin",
    "permissions":[{"name":"security-edit", "role":"admin"}],
    "user-role":{"solr":"admin"}
  }
}
```

Add a new user

```
curl --user solr:SolrRocks http://localhost:8983/solr/admin/authentication -H 'Content-type:application/json' -d '{ "set-user": {"code4lib" : "2018" }}'
```

Pass credentials in cURL
```
curl -u solr:SolrRocks http://localhost:8983/solr/bibdata/select?q=*
```