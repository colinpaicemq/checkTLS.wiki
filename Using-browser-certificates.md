Using tools like openssl and keytook, it is easy to create and process certificates in a variety of keystore formats - .pem .p12 pkcs12 and .jks.
Web browsers use a Mozilla created database called nssd.   This is not so easy to use.
## How to find where the database is located
### Firefox.
- Help ( via 3 bars ) -> Troubleshooting information -> Profile Directory .
### Chrome
- This is usually in .pki/nssdb within the home directory, so /home/colinpaice/.pki/nssdb for me.
  
### Check the directory
Within this directory should be a file cert9.db file.

I found it easiest to check by changing the certificate - for example removing and then adding a trust attribute to a CA certificate, or re-adding a personal certificate.  Then using the command 
`find ~ -name cert9.db  -exec ls -ltr {} \;`
to find the matching files and display the changed date and time.

## Listing the contents of this keystore 
Use the command 
`certutil -L -d sql:/home/colinpaice/.pki/nssdb`
 `` 
Certificate Nickname                                         Trust Attributes
                                                             SSL,S/MIME,JAR/XPI

myCACert                                                     C,,  
mqwebss                                                      u,u,u
SSCA6 - SSS                                                  ,,   
ibmsys1                                                      u,u,u
eccertdh                                                     u,u,u
SSCA9 - SSS                                                  CT,c,C
eccertrsa                                                    u,u,u
SSCARSA - SSS                                                ,,   
brainpoolP384r1                                              u,u,u
secp521r                                                     u,u,u
rsapss                                                       u,u,u
colinpaice                                                   u,u,u
colinpaicesECp256r1                                          u,u,u
 `` 
There are two columns of data
1. The nickname or alias of the record
2. The trust information.

The first column of the trust attributes is the SSL/TLS
- u it has a private certificate.   This is likely to be one you you will be using to authenticate
- C Trusted CA
- T Trusted CA for client authentication 

However sometimes these values are not displayed.
SSCA8 - SSS                                                  CT,c,c


