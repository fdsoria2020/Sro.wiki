Welcome to the Sro wiki!
# Practica 2
* **--signclear** firma en base 64
* Gpg esta basado en el sistema de confianza 

###  Descargue el fichero secret.gpg, cifrado con una clave simétrica y descífrelo. El secreto para descifrar el fichero es TOPSECRET. Descargue a firma separada del mensaje en claro (secret.sig).

Con el comando **gpg -o fichero --decrypt fichero.gpg** 

### El certificado X509: /etc/ssl/certs/SwissSign_Gold_CA_-_G2.pem
* Para hallar la fingerprint del certificado hacer uso de: `openssl x509 -in SwissSign_Gold_CA_-_G2.pem -noout -sha1 -fingerprint`
* Para encontrar el resto de informacion del certificado aplicar: `openssl x509 --help`
Tiene fingerprint SHA1 D8:C5:38:8A:B7:30:1B:1B:6E:D4:7A:E6:45:25:3A:6F:9F:1A:27:61, su número de serie es bb:40:1c:43:f5:5e:4f:b0 y caduca en 2036. Su clave esta creada con Rsa y es de 4096 bits