## Setting up elasticsearch.

Assuming that the current directory is the toplevel docker-elk repository directory.

- Generating certificates for search-guard-ssl

Scripts from search-guard-ssl repo can be used.

Change -validity in the scripts e.g. to 10000 days (10 years is max actually?).

The following may be executed outside of docker.
```
git clone https://github.com/floragunncom/search-guard-ssl.git search-guard-ssl
cd search-guard-ssl
git checkout tags/v2.3.3.13
wajig install openjdk-7-jre
CA_PASS=''
KS_PASS=''
NODE_0_PASS=''
ADMIN_PASS=''
cd example-pki-scripts
./gen_root_ca.sh "$CA_PASS" "$KS_PASS"
./gen_node_cert.sh 0 "$NODE_0_PASS" "$CA_PASS"
./gen_client_node_cert.sh admin "$ADMIN_PASS" "$CA_PASS"
cd ../..
cp search-guard-ssl/example-pki-scripts/truststore.jks elasticsearch/config/
cp search-guard-ssl/example-pki-scripts/node-0-keystore.jks elasticsearch/config/
cp search-guard-ssl/example-pki-scripts/admin-keystore.jks elasticsearch/config/
```
Copy elasticsearch/config/elasticsearch_template.yml to elasticsearch/config/elasticsearch.yml and customize it

- Setting up users/roles/permissions in search-guard.

The following may be executed outside of docker.

```
git clone https://github.com/floragunncom/search-guard.git search-guard
cd search-guard
git checkout tags/v2.3.3.1
cp -r sgconfig  ../elasticsearch/sgconfig
```

Edit the files in sgconfig. See https://github.com/floragunncom/search-guard-docs/blob/master/configuration.md and https://github.com/floragunncom/search-guard-docs/blob/master/kibana.md

Add the following to sg_config.yml under searchguard.dynamic.authc:
```
      kibana_auth_domain:
        enabled: true
        order: 1
        http_authenticator:
          type: basic
          challenge: true
        authentication_backend:
          type: internal
```

Generating hashed passwords (inside docker) for sg_internal_users.yml:
```
plugins/search-guard-2/tools/hasher.sh -p mycleartextpassword
```
Leave/create only the following users:
```
logstash
kibanaserver
kibanaro
auditor
admin
```

For example to restrict access to some indexes the following role might be used (sg_roles.yml):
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

In sg_roles_mapping.yml leave only:
```
sg_logstash:
  users:
    - logstash

sg_kibana4_server:
  users:
    - kibanaserver

sg_kibana4:
  users:
    - kibanaro

sg_all_access:
  users:
    - admin
#     - adm

d4c_auditor:
  users:
    - auditor
```

The following must be run inside the running docker elastic instance for the sgconfig changes to get noticed:
```
bash plugins/search-guard-2/tools/sgadmin.sh \
   -cd plugins/search-guard-2/sgconfig/ \
   -ks config/admin-keystore.jks \
   -ts config/truststore.jks  \
   -kspass "$ADMIN_PASS" \
   -tspass "$KS_PASS" \
   -nhnv
```


**.kibana-devnull index** Kibana seems to use .kibana-devnull index in some (empty) queries. The index is never created by kibana, but this seems to lead to authorization problems in search-guard, so I created this index manually:
```
curl --user 'admin:PASSWORD' -XPUT 'http://localhost:9200/.kibana-devnull' # assuming that the admin user is set-up in search-guard
```


- Elasticsearch backups

Copy elasticsearch/d4c_scripts/backup_template.sh to elasticsearch/d4c_scripts/backup.sh and customize it (in particular remove aws access key to use IAM role based auth and add server_side_encryption: true).

Customize crontab file and add backups to cron:
```
crontab crontab
```

Run once manually:
```
./backup.sh new-repo
```

## Setting up kibana

Copy kibana/config/kibana_template.yml to kibana/config/kibana.yml and customize it. Probably only elasticsearch.password needs to be changed.


## Setting up logstash and django/filebeat logging

Copy logstash/config/logstash_template.yml to logstash/config/logstash.yml and customize it. Probably only pasword and truststore_password needs to be changed. Copy truststore.jks to logstash/config.

### Logging tunnel

* A tunnel needs to be setup on the machine that needs to log something. **TODO: do this properly with certificates**
* See (and run) one of:
  * https://github.com/Data4Cure/docker-elk/blob/master/client_setup.sh
  * https://github.com/Data4Cure/docker-elk/blob/master/client_setup_systemd.sh (on systems that use systemd, e.g. Ubuntu 16.04; check version with e.g. `lsb_release -a`).

The two arguments:
* tunnelsshkey: the ssh key file that needs to be used should be lying somewhere on the ELK machine (maybe somewhere in /encrypted_1 or in /root or /home/ubuntu). Alternatively, if any of the servers is already setup with logging, see `/home/ubuntu/tunnelsshkey` on that server. Just to be sure `chmod 0400 tunnelsshkey`.
* logstash_host: either DNS name or local IP of logs (e.g. PLATFORMNAME-logs.data4cure.com)

## Django

In django use something like:
```
LOGSTASH_HANDLER = {
    'level': 'INFO',
    'class': 'logstash.TCPLogstashHandler',
    'host': 'localhost',
    'port': 5045, # Default value: 5959                                                                                                                                                                                                                                                                                        
    'version': 1, # Version of logstash event schema. Default value: 0 (for backward compatibility of the library)                                                                                                                                                                                                             
    'message_type': 'logstash',  # 'type' field in logstash message. Default value: 'logstash'.                                                                                                                                                                                                                                
    'fqdn': False, # Fully qualified domain name. Default value: false.                                                                                                                                                                                                                                                        
    'tags': [], # list of tags. Default: None.                                                                                                                                                                                                                                                                          
}
```

### Filebeat

Set `filebeat` to use the logging tunnel on localhost by editting `/etc/filebeat/filebeat.yml`:

First the `outputs` section (comment out other outputs e.g. `elasticsearch`):
```
output:
  logstash:
    hosts: ["localhost:15044"]
```
or, if newer `filebeat` version:
```
output.logstash:
  hosts: ["localhost:15044"]
```

and then the `prospectors` section:
```
  prospectors:
    - paths:
        - /var/log/auth.log
      input_type: log
      document_type: auth-log

    - paths:
        - /var/log/mail.log
      input_type: log
      document_type: mail-log

    - paths:
        - /var/log/nginx/access.log
      input_type: log
      document_type: nginx-access

    - paths:
        - /var/log/nginx/error.log
      input_type: log
      document_type: nginx-error

    - paths:
        - /encrypted_1/ubuntu/snort/docker-snort/data/var/log/snort/alert
      input_type: log
      document_type: snort-alert
      multiline:
        pattern: ^\[\*\*\]
        negate: true
        match: after

    - paths:
        - /var/log/clamav/clamav-*
      input_type: log
      document_type: clamscan
      multiline:
        pattern: '^----------- Finished daily scan on'
        negate: true
        match: before

    - paths:
        - /var/log/unattended-upgrades/unattended-upgrades.log
      input_type: log
      document_type: unattended-upgrades
```

or, with newer versions of `filebeat`, e.g. the clamAV section:
```
    - paths:
        - /var/log/clamav/clamav-*
      input_type: log
      document_type: clamscan
      multiline:
        pattern: '^----------- Finished daily scan on'
        negate: true
        match: before
```

## Proxying through d4c_webif

On d4c_webif create a tunnel to kibana, e.g. (actually it's better to add the 5601 to the /etc/init/loggingtunnel.conf created by client_setup.sh script):
```
sudo autossh -M 0 -N -L 5601:localhost:5601 -o "ServerAliveInterval 30" -o "ServerAliveCountMax 2" -o "StrictHostKeyChecking=no" -o "BchMode=yes" -i /home/ubuntu/tunnelsshkey tunnel@elk.data4cure.com
```
and set up nignx:
```
    location /logs {
        rewrite ^/logs/(.*)$ /$1 break;
        proxy_pass http://localhost:5601;
    }
```

Kibana can then be reached e.g. at https://dev4.data4cure.com/logs/app/kibana