```sh
openssl req -key server.key -new -out server.csr
# Input yourself
openssl x509 -req -CA server.pem -CAkey server.key -in server.csr -out cacert.pem -days 36500 -CAcreateserial
rm server.srl server.csr
```