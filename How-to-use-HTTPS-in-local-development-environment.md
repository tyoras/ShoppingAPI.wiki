## How to use HTTPS in local development environment
* Create keystore : 
```bash 
$JAVA_HOME/bin/keytool -genkey -alias tomcat -keyalg RSA 
```
* Change `api.scheme=https` in the API config file
* In server.xml (the one from the servers folder if using eclipse) add :   
```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
               maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
               keystoreFile="$HOME/.keystore" keystorePass="yourPasswordHere"
               clientAuth="false" sslProtocol="TLS" />
```