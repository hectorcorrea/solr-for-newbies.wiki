## Before installing
Create user with [sudo access](https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart). 

SSH to the machine as **root** and then:
```
$ adduser solruser
$ usermod -aG sudo solruser 
$ su - solruser
$ ls /root    
  # access denied
sudo ls /root 
  # works 
```

## Install dependencies

As the *root* user install these dependencies:
```
$ java -version
  # java command not found
$ apt-get update
$ apt-get install default-jre
$ java -version
  # displays version of Java installed
$ apt install unzip
```

## Download Solr and install it
Download and install Solr using the **solruser* account:

```
$ su - solruser
$ curl http://archive.apache.org/dist/lucene/solr/7.1.0/solr-7.1.0.zip > solr-7.1.0.zip
$ unzip solr-7.1.0.zip
$ cd ~/solr-7.1.0/bin
$ ./solr status
  # No Solr nodes are running.
```

Now you have two options:

* One is to start Solr directly here and create a core. Your core will be created under `~/solr-7.1.0/solr/server/your-core`. See "Creating your core (the quick and dirty way)" section below.
* The other option is to install Solr as a service so that it starts automatically even if the machine is rebooted. This is the preferred setup, but it requires a few extra steps and it will use a different path to store the core data, e.g. `/var/solr/data/your-core`. See "Installing Solr as a service" section below.

## Creating your core (the quick and dirty way)

Switch to the **solruser** account and then:
```
$ cd ~/solr-7.1.0/bin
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

### To install as a service
Unzip the solr-7.1.
./install_solr_service.sh /root/solr-7.1.0.zip -u solruser

If you want Solr to automatically start when the machine is booted you need to install it as a service.

$ ./solr start 
$ ./solr create -c bibdata
```


## Misc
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