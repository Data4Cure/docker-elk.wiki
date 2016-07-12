# Generate certificates
Scripts from search-guard-ssl repo can be used.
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
```

```
bash plugins/search-guard-2/tools/sgadmin.sh \
   -cd plugins/search-guard-2/sgconfig/ \
   -ks config/admin-keystore.jks \
   -ts config/truststore.jks  \
   -kspass "$KS_PASS" \
   -tspass "$ADMIN_PASS" \
   -nhnv
```