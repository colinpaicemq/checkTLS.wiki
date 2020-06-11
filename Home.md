# Documentation for checkTLS
[[Link Text|Contents of properties file]]
 [Link Text](wiki/Contents of properties file)
## Introduction
I found when using the MQCONSOLE or MQWEB interface (using IBM Liberty web server) to MQ, the hardest part was getting the digitial certificates to work.  
There were many settings required, and often the only error messages were generic "problem with certificate".   I wrote a shell script to display and extract information from certificates, which was fine for checking the keystores at each end, but not for the TLS handshake.
## What does it do?
There are two main programs, server and client.

1. **server** acts as a basic webserver, it can display information about the trust store and the key store, and validates the server certificate.  When a client ( or web browser) connects to it, it checks and displays information sent to the web server
2. **client** acts as a client, it can display information about the trust store and the keystore, and validates the client certificate.  It displays some of what the server sends down to the client. (Some of the data is not available to a java client)

## How to run the server 
/usr/lib/jvm/java-11-openjdk-amd64/bin/java   -DpropertyFile="server.properties" -classpath /home/colinpaice/git/checkTLS/checkTLS/bin/ checkTLS.Server

## How to run the client
/usr/lib/jvm/java-11-openjdk-amd64/bin/java   -DpropertyFile="server.properties" -classpath /home/colinpaice/git/checkTLS/checkTLS/bin/ checkTLS.Client

You can use additional keywords for example 

- -Djava.security.debug=none 
- -Djava.security.properties=/home/colinpaice/eclipse-workspace-C/sslJava/bin/serverdisabled.properties

## Contents of property file

statements in <...> are optional 
 
- // this line is ignored, so are lines beginning with #
- <_checkKS=1_ validate and display the keystore>
- <_checkTS=1_ validate and display the trust store>
- _port=8443_ the port to be used for client and server 
- // host is used by the client
- _host=localhost_ the host name to be used by the client
- // define where the certificate to be used is stored
- _javax.net.ssl.keyStorePassword=password_
- _javax.net.ssl.keyStoreType=pkcs12_
- _javax.net.ssl.keyStore=/home/colinpaice/ssl/ssl2/rsapss.p12_
- <_alias=usethisone_ if the keystore has more than one entry, specify the entry to use>
- // define where the trust store used in validations is 
- _javax.net.ssl.trustStore=/home/colinpaice/ssl/ssl2/trust.jks_
- _javax.net.ssl.trustStorePassword=zpassword_
- _javax.net.ssl.trustStoreType=jks_
- // 
- <_jdk.tls.client.protocols=TLSv1.2_ specify the protocol for the client if in doubt leave it out>
- <_jdk.tls.server.protocols=TLSv1.2_ specify the protocol for the client if in doubt leave it out>
- < // _jdk.tls.client.cipherSuites="TLS_AES_256_GCM_SHA384"_ force the client to use the specified entry>
- < // _jdk.tls.server.cipherSuites="TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384"_ force the server to use the specified entry>
- < // _jdk.tls.disabledAlgorithms="RSA_PSS, RSASSA-PSS"_ add this to the java security file entry>
- < // _jdk.certpath.disabledAlgorithms="RSA_PSS,RSASSA-PSS"_ add this to the java security file entry>




