# Documentation for checkTLS
## Introduction
I found when using the MQCONSOLE or MQWEB interface (using IBM Liberty web server) to MQ, the hardest part was getting the digitial certificates to work.  
There were many settings required, and often the only error messages were generic "problem with certificate".   I wrote a shell script to display and extract information from certificates, which was fine for checking the keystores at each end, but not for the TLS handshake.
##What does it do?
There are two main programs, server and client.

1. **server** acts as a basic webserver, it can display information about the trust store and the key store, and validates the server certificate.  When a client ( or web browser) connects to it, it checks and displays information sent to the web server
2. **client ** acts as a client, it can display information about the trust store and the keystore, and validates the client certificate.  It displays some of what the server sends down to the client. (Some of the data is not available to a java client)

## How to run the server 
/usr/lib/jvm/java-11-openjdk-amd64/bin/java   -DpropertyFile="server.properties" -classpath /home/colinpaice/git/checkTLS/checkTLS/bin/ checkTLS.Server

## How to run the client
/usr/lib/jvm/java-11-openjdk-amd64/bin/java   -DpropertyFile="server.properties" -classpath /home/colinpaice/git/checkTLS/checkTLS/bin/ checkTLS.Client

You can use additional keywords for example 

- -Djava.security.debug=none 
- -Djava.security.properties=/home/colinpaice/eclipse-workspace-C/sslJava/bin/serverdisabled.properties

## Contents of property file

- # this line is ignored
- // this line is ignored
- checkKS=1
- checkTS=1
- tracetrust=0
- port=8443
- # host is used by the client
- host=localhost
- # define where the certificate to be used is stored
- javax.net.ssl.keyStorePassword=password
- javax.net.ssl.keyStoreType=pkcs12
- javax.net.ssl.keyStore=/home/colinpaice/ssl/ssl2/rsapss.p12
- alias=usethisone
# define where the trust store used in validations is 
- javax.net.ssl.trustStore=/home/colinpaice/ssl/ssl2/trust.jks
- javax.net.ssl.trustStorePassword=zpassword
- javax.net.ssl.trustStoreType=jks
# 
- jdk.tls.client.protocols=TLSv1.2
- jdk.tls.server.protocols=TLSv1.2
- # jdk.tls.client.cipherSuites="TLS_AES_256_GCM_SHA384"
- # jdk.tls.server.cipherSuites="TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384"
- # jdk.tls.disabledAlgorithms="RSA_PSS, RSASSA-PSS"
- # jdk.certpath.disabledAlgorithms="RSA_PSS,RSASSA-PSS"




