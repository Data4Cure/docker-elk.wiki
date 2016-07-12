## Setting up elasticsearch authentication/authorization.

Assuming that the current directory is the toplevel docker-elk repository directory.

1. Generating certificates for search-guard-ssl

Scripts from search-guard-ssl repo can be used. The following may be executed outside of docker.
```
git clone https://github.com/floragunncom/search-guard-ssl.git search-guard-ssl
cd search-guard-ssl
git checkout tags/v2.3.3.13
wajig install openjdk-7-jre
CA_PASS=''
KS_PASS=''
NODE_0_PASS=''
ADMIN_PASS=''
./gen_root_ca.sh "$CA_PASS" "$KS_PASS"
./gen_node_cert.sh 0 "$NODE_0_PASS" "$CA_PASS"
./gen_client_node_cert.sh admin "$ADMIN_PASS" "$CA_PASS"
cp search-guard-ssl/example-pki-scripts/truststore.jks elasticsearch/config/
cp search-guard-ssl/example-pki-scripts/node-0-keystore.jks elasticsearch/config/
cp search-guard-ssl/example-pki-scripts/admin-keystore.jks elasticsearch/config/
```
Copy elasticsearch/config/elasticsearch_template.yml to elasticsearch/config/elasticsearch.yml and customize it

2. Setting up users/roles/permissions in search-guard.

The following may be executed outside of docker.

```
git clone https://github.com/floragunncom/search-guard.git search-guard
cd search-guard
git checkout tags/v2.3.3.1
cp -r sgconfig  ../elasticsearch/sgconfig
```

Edit the files in sgconfig. See https://github.com/floragunncom/search-guard-docs/blob/master/configuration.md and https://github.com/floragunncom/search-guard-docs/blob/master/kibana.md For example to restrict access to some indexes the following role might be used:
```
d4c_auditor:
  cluster:
      - cluster:monitor/nodes/info
      - cluster:monitor/health
  indices:
    'logstash-audit-*':
      '*':   
        - READ
        - indices:admin/mappings/fields/get*
        - indices:admin/validate/query*
        - indices:admin/get*
    '?kibana':
      '*':
        - indices:admin/exists*
        - indices:admin/mapping/put*
        - indices:admin/mappings/fields/get*
        - indices:admin/refresh*
        - indices:admin/validate/query*
        - indices:data/read/get*
        - indices:data/read/mget*
        - indices:data/read/search*   
        - indices:data/write/delete*
        - indices:data/write/index*
        - indices:data/write/update*
    '?kibana-devnull':
      '*':
        - READ
```

The following must be run inside the running docker elastic instance for the sgconfig changes to get noticed:
```
bash plugins/search-guard-2/tools/sgadmin.sh \
   -cd plugins/search-guard-2/sgconfig/ \
   -ks config/admin-keystore.jks \
   -ts config/truststore.jks  \
   -kspass "$KS_PASS" \
   -tspass "$ADMIN_PASS" \
   -nhnv
```


**.kibana-devnull index** Kibana seems to use .kibana-devnull index in some (empty) queries. The index is never created by kibana, but this seems to lead to authorization problems in search-guard, so I created this index manually:
```
curl --user 'admin:PASSWORD' -XPUT 'http://localhost:9200/.kibana-devnull' # assuming that the admin user is set-up in search-guard
```


3. Elasticsearch backups
Copy elasticsearch/d4c_scripts/backup_template.sh to elasticsearch/d4c_scripts/backup.sh and customize it.