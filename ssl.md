```
vi up-local.cnf
```
```
[ req ]
default_bits = 2048
distinguished_name = req_distinguished_name
req_extensions = req_ext

[ req_distinguished_name ]
countryName = Country Name (2 letter code)
countryName_default = RU
stateOrProvinceName = State or Province Name (full name)
localityName = Locality Name (eg, city)
organizationName = Organization Name (eg, company)

commonName = Common Name (eg, YOUR name or FQDN)
commonName_default = www.up.local

[ req_ext ]
basicConstraints = CA:FALSE
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
subjectAltName = DNS:www.up.local
```
```
openssl genpkey -algorithm RSA -out up-local.key
```
```
openssl req -new -key up-local.key -config up-local.cnf -reqexts req_ext -out up-local.csr

```
![alt](https://raw.githubusercontent.com/roflsphtshp/up04/refs/heads/main/Screenshot%202026-04-24%20181311.png)
```
openssl x509 -req -days 365 -CA rootCA.crt -CAkey rootCA.key -extfile up-local.cnf -extensions req_ext -in up-local.csr -out up-local.crt
```
```
echo "user" > scp up-local.crt user@web-l:/home/user/ && echo "user" > scp up-local.key user@web-l:/home/user/ && echo "user" > scp rootCA.crt user@web-l:/home/user/
```