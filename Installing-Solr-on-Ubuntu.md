Instructions that I used in 2018 to create a public Solr instance on a Digital Ocean VM.
TODO: update for 2019.

## Before installing
First create user with sudo access: 
https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart

```
#shh as root then 
adduser solruser
usermod -aG sudo solruser 
su - solruser
ls /root    
# access denied
sudo ls /root 
# works 
```

## Installing on an Ubuntu headless machine 

```
# as root 
java -version
apt-get update
apt-get install default-jre
java -version

apt install unzip


# as solruser 
curl http://mirror.cc.columbia.edu/pub/software/apache/lucene/solr/7.1.0/solr-7.1.0.zip > solr-7.1.0.zip
unzip solr-7.1.0.zip

cd ~/solr-7.1.0/bin
./solr status
./solr start 
./solr create -c bibdata
```

### To install as a service
Unzip the solr-7.1.
./install_solr_service.sh /root/solr-7.1.0.zip -u solruser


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