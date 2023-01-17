**This page has not been completed**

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