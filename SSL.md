# SSL

The server supports SSL. You just have to enable it in `.iserver/config/server.yml`

```yml
ssl:
  port: 443 # The SSL port
  keyStorePassword: password # The keystore password
  enable: true # Set to true to enable the SSL socket
  keyStore: './path/to/your/keystore.jks' # Full path to the keystore
```
You need a java keystore in order to enable the HTTPS server. [This](https://support.globalsign.com/customer/en/portal/articles/2121490-java-keytool---create-keystore) guide covers the setup process. 