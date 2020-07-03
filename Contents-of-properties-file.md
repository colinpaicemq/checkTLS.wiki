This section gives an example of
1. [A client configuration file ](#example-client-file)
2. [A server configuration file ](#example-server-file)


# Example client file
    checkKS=1
    checkTS=1
    tracetrust=0
    printCipherSuites=0

    # host=localhost
    port=8443
    java.security.debug=none

    java.security.properties=/home/colinpaice/eclipse-workspace-C/sslJava/bin/serverdisabled.properties 

    javax.net.ssl.keyStorePassword=password
    javax.net.ssl.keyStoreType=pkcs12
    javax.net.ssl.keyStore=/home/colinpaice/ssl/ssl2/rsapss.p12
    #alias=colinpaice
    
    javax.net.ssl.trustStore=/home/colinpaice/ssl/ssl2/trust.jks
    javax.net.ssl.trustStorePassword=zpassword
    javax.net.ssl.trustStoreType=jks
    jdk.tls.client.protocols=TLSv1.2
    jdk.tls.server.protocols=TLSv1.2

Statements in <...> are optional 
 
- // this line is ignored, so are lines beginning with 
- \# this line is ignore
- <_checkKS=0_ validate and display the keystore>
  - 0 Do not display entries
  - 1 Display a one line summary
  - 2 Display all the information about the certificate
- <_checkTS=0_ validate and display the trust store>
  - 0 Do not display entries
  - 1 Display entries
- _port=8443_ the port to be used for client and server 
- \# host is used by the client
- _host=localhost_ the host name to be used by the client
- \# define where the certificate to be used is stored
- _javax.net.ssl.keyStorePassword=password_
- _javax.net.ssl.keyStoreType=pkcs12_
- _javax.net.ssl.keyStore=/home/colinpaice/ssl/ssl2/rsapss.p12_
- <_alias=usethisone_ if the keystore has more than one entry, specify the entry to use>
- \# define where the trust store used in validations is 
- _javax.net.ssl.trustStore=/home/colinpaice/ssl/ssl2/trust.jks_
- _javax.net.ssl.trustStorePassword=zpassword_
- _javax.net.ssl.trustStoreType=jks_
- \# advanced topics  
- <_jdk.tls.client.protocols=TLSv1.2_ specify the protocol for the client if in doubt leave it out>
- <_jdk.tls.server.protocols=TLSv1.2_ specify the protocol for the client if in doubt leave it out>
- < // _jdk.tls.client.cipherSuites="TLS_AES_256_GCM_SHA384"_ force the client to use the specified entry>
- < // _jdk.tls.server.cipherSuites="TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384"_ force the server to use the specified entry>
- < // _jdk.tls.disabledAlgorithms="RSA_PSS, RSASSA-PSS"_ add this to the java security file entry>
- < // _jdk.certpath.disabledAlgorithms="RSA_PSS,RSASSA-PSS"_ add this to the java security file entry>

# Example server file

- checkKS=1  
- checkTS=0
- printCipherSuites=0
- \# ignore this line 
- \# specify which port to use
- port=8443
- \# standard Java security options
- java.security.debug=none
- java.security.properties=/home/colinpaice/eclipse-workspace-C/sslJava/bin/serverdisabled.properties 
- \# the keystore and trust store should be copied from the mqwebuser.xml
- \# include the passwords which may have been obscured
- javax.net.ssl.keyStore=/home/colinpaice/ssl/ssl2/mqweb.p12
- javax.net.ssl.keyStorePassword=password
- javax.net.ssl.keyStoreType=pkcs12
- javax.net.ssl.trustStore=/home/colinpaice/ssl/ssl2/trust.jks
- javax.net.ssl.trustStorePassword=zpassword
- javax.net.ssl.trustStoreType=jks

- jdk.tls.server.protocols=TLSv1.2
