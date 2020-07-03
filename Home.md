# Documentation for checkTLS - check your TLS set up
## Introduction
I found when using the MQCONSOLE or MQWEB interface (using IBM Liberty web server) to MQ, the hardest part was getting the digitial certificates to work.  
There were many settings required, and often the only error messages were generic "problem with certificate".   I wrote a shell script to display and extract information from certificates, which was fine for checking the keystores at each end, but not for the TLS handshake.
## What does checkTLS do?
There are two main programs, server and client.

1. **server** acts as a basic webserver, it can display information about its trust store and its key store, and validates the server certificate.  When a client (or web browser) connects to it, it checks and displays information sent to the web server
2. **client** acts as a client, it can display information about its trust store and its keystore, and validates the client certificate.  It displays some of what the server sends down to the client. (Some of the data is not available to a java client)

## How to use it.
The scenario is typically you cannot get your web server or curl client to work with the mqweb server.
Run the checkTLS server using the mqweb's keystore and trust store, and see if this identifies the problem.
If this does not identify the problem move to phase 2
- If you are using curl or other program with a "standard" keystore .p12, .jks etc then you can use the checkTLS client, and those stores and see if it identifies the problem.
- If you are using a web server, you have to extract the certificates from your (nssdb) keystore.   You can use the browser and export 
1. the user certificate as a .p12 binary file - with password as it contains the private key
2. the CA certificates as .pem format files in ascii.  Then import the .pem files into a trust store for example in .jks format.

## How to run the server 
/usr/lib/jvm/java-11-openjdk-amd64/bin/java   -DpropertyFile="server.properties" -classpath /home/colinpaice/git/checkTLS/checkTLS/bin/ checkTLS.Server

## How to run the client
/usr/lib/jvm/java-11-openjdk-amd64/bin/java   -DpropertyFile="client.properties" -classpath /home/colinpaice/git/checkTLS/checkTLS/bin/ checkTLS.Client

You can use additional keywords on the java command for example 

- -Djava.security.debug=none 
- -Djava.security.properties=/home/colinpaice/eclipse-workspace-C/sslJava/bin/java.security.properties


[[Contents of property file|Contents of properties file]]

# Extracting the certificates from a browser's keystore.
I could not find an easy way for my java program to access the certificates in a browser's keystore.  
See here 
[[here|Using browser certificates]] to see how to extract them via the browser, and create a keystore from them.

