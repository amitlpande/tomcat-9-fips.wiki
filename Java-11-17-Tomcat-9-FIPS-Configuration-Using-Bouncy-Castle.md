# Configuration

## Tomcat version

Server version: Apache Tomcat/9.0.82
Server built:   Oct 11 2023 13:15:08 UTC
Server number:  9.0.82.0

## Amazon Corretto Java 11

openjdk version "11.0.21" 2023-10-17 LTS
OpenJDK Runtime Environment Corretto-11.0.21.9.1 (build 11.0.21+9-LTS)
OpenJDK 64-Bit Server VM Corretto-11.0.21.9.1 (build 11.0.21+9-LTS, mixed mode)

## Amazon Corretto Java 17

openjdk version "17.0.7" 2023-04-18 LTS
OpenJDK Runtime Environment Corretto-17.0.7.7.1 (build 17.0.7+7-LTS)
OpenJDK 64-Bit Server VM Corretto-17.0.7.7.1 (build 17.0.7+7-LTS, mixed mode, sharing)

## BouncyCastle FIPS JCE and JSSE providers

1. Download the FIPS compliant JCE provider from: https://www.bouncycastle.org/fips-java/ (`bc-fips-1.0.2.4.jar`)
2. Download the FIPS compliant JSSE provider from: https://www.bouncycastle.org/fips-java/ (`bctls-fips-1.0.17.jar`)

The BCFIPS (`bc-fips-1.0.2.4.jar`) itself is a Java Cryptography Extension (JCE) provider (not a TLS provider). 
As a JCE provider, it includes implementations of the cryptographic primitives, but not the network protocols. 
Bouncy Castle JSSE Provider (BCJSSE) is a Java Secure Socket Extension (JSSE) provider which provides higher level network protocols such as TLS. 
BCJSSE can use BouncyCastle FIPS (BCFIPS) as a provider of cryptographic primitives both in enabled and disabled FIPS mode.

The BCJSSE provider has a FIPS mode which helps restricts the provider to cipher suites and
parameters that can be offered in a FIPS compliant TLS client, or server, setup.


# Steps to configure the BCFIPS provider (No code changes needed)

1. Create a directory named `bc-fips` at a suitable location

2. Create a file `fips_java_security.properties` file and add below entries:
```
security.provider.1=org.bouncycastle.jcajce.provider.BouncyCastleFipsProvider
security.provider.2=org.bouncycastle.jsse.provider.BouncyCastleJsseProvider fips:BCFIPS
security.provider.3=sun.security.provider.Sun
#BCJSSE can only be used with its own PKIX KeyManagerFactory and TrustManagerFactory. (https://github.com/bcgit/bc-java/issues/926)
ssl.KeyManagerFactory.algorithm=PKIX
ssl.TrustManagerFactory.algorithm=PKIX
```
3. Add this file to the `bc-fips` directory created in step 1.

4. Copy `bc-fips-1.0.2.4.jar`, `bctls-fips-1.0.17.jar` under the `bc-fips` directory created in step 1.

5. Under your Tomcat bin directory (TOMCAT_ROOT_DIR/bin) create a file named `setenv.sh` and add below contents:

```
#Ensure to point to the security properties file created in step 2.
JAVA_OPTS="-Djava.security.properties=file:bc-fips/fips_java_security.properties -Dorg.bouncycastle.fips.approved_only=true"

# In case, you want to debug you can set the -Djava.security.debug JVM argument as below.
#JAVA_OPTS="-Djava.security.properties=file:bc-fips/fips_java_security.properties -Djava.security.debug=properties,provider #-Dorg.bouncycastle.fips.approved_only=true"

#Ensure the CLASSPATH points correctly to path where the BC FIPS providers jars are placed.
CLASSPATH="bc-fips/bc-fips-1.0.2.4.jar:bc-fips/bctls-fips-1.0.17.jar"
```
6. Make sure that TOMCAT_ROOT_DIR/bin/setenv.sh has executable permissions (e.g. `chmod +x TOMCAT_ROOT_DIR/bin/setenv.sh`)

7. Edit Tomcat's `server.xml` file (`TOMCAT_ROOT_DIR/conf/server.xml` is the default location):

The Tomcat Web Server configuration needs to be updated to ensure FIPS compliant APIs are used by Tomcat.

e.g. Below server.xml change is needed to ensure Tomcat uses a secure random number generator algorithm provided by BCFIPS. By default, Tomcat uses SHA1PRNG.

Service → Engine → Host → Context

```
<Context path="">
     <Manager className="org.apache.catalina.session.StandardManager" secureRandomProvider="BCFIPS" secureRandomAlgorithm="DEFAULT" />
</Context>
```
Also, all the connectors need to be updated to use a BCFIPS compatible key store and trust store (the compatible type, specifically is BCFKS).
Sample connector configuration in server.xml:
```
<Connector SSLEnabled="true" URIEncoding="UTF-8" acceptCount="100"
allowTrace="false" compression="on" compressionMinSize="10"
connectionTimeout="20000"
disableUploadTimeout="true" enableLookups="false"
maxHttpHeaderSize="8192" noCompressionUserAgents="gozilla, traviata"
port="8773" protocol="org.apache.coyote.http11.Http11NioProtocol"
scheme="https" secure="true" useBodyEncodingForURI="true"
xpoweredBy="false">
   <SSLHostConfig certificateVerification="optional" truststoreFile="path to bcfks ktrust store created using above keytool commands" truststorePassword="****" truststoreType= "BCFKS" truststoreProvider="BCFIPS">
       <Certificate certificateKeystoreFile="path to bcfks key store create using above keytool commands" certificateKeystorePassword="****" certificateKeystoreType="BCFKS"
        certificateKeystoreProvider="BCFIPS"/>
    </SSLHostConfig>
</Connector>
```

8. Now the Tomcat is all set to run in FIPS mode! (Re)Start the Tomcat
   `TOMCAT_ROOT_DIR/bin/catalina.sh run` (Or whichever way you use to start the Tomcat server)

# Notes

## Keytool commands

Importing existing keystores can be done using `keytool` as below.

```
keytool -importkeystore -srckeystore <path to source key|trust store file> -srcstoretype <PKCS12|JKS|Or source key store's type> -deststoretype BCFKS -destkeystore <path to the destination key|trust store file> -srcstorepass <source key|trust store password> -srckeypass <destination key|trust store key password for importing private keys> -destkeypass <destination key|trust store key password of the imported private keys> -deststorepass  <destination key|trust store password> -providerpath "path to the bc-fips-1.0.2.4.jar" -providerclass org.bouncycastle.jcajce.provider.BouncyCastleFipsProvider
```
To import existing trust store (which has CA, trusted certificates), we need not mention the `-srckeypass` and `-destkeypass` arguments as trusted certificate entries are not password-protected.

To see if the key|trust store have been successfully imported to a BCFKS format.

```
keytool -list -keystore <Path to BCFKS key|trust store> -storepass <store password>-storetype BCFKS -providername BCFIPS -providerpath "path to the bc-fips-1.0.2.4.jar" -providerclass org.bouncycastle.jcajce.provider.BouncyCastleFipsProvider
```

We could generate a new BCFIPS key store, trust store using the `keytool`, we need to use additional parameters `-providername (BCFIPS)`, `-providerpath (path to the bc-fips-1.0.2.4.jar)` and `-providerclass (org.bouncycastle.jcajce.provider.BouncyCastleFipsProvider)`


## Why BouncyCastle JSSE provider needed?

https://bugs.openjdk.org/browse/JDK-8217835

## Use FIPS compliant cipher suites

If FIPS compliant cipher suites are not used, you might run into issues like below.

```
08-Sep-2020 14:37:51.086 SEVERE [main] org.apache.catalina.util.LifecycleBase.handleSubClassException Failed to initialize component [Connector[HTTP/1.1-8773]]
               java.lang.ExceptionInInitializerError
                              at sun.security.ssl.SSLCipher.isTransformationAvailable(SSLCipher.java:483)
                              at sun.security.ssl.SSLCipher.<init>(SSLCipher.java:472)
                              at sun.security.ssl.SSLCipher.<clinit>(SSLCipher.java:81)
                              at sun.security.ssl.CipherSuite.<clinit>(CipherSuite.java:67)
                              at sun.security.ssl.SSLContextImpl.getApplicableSupportedCipherSuites(SSLContextImpl.java:345)
                              at sun.security.ssl.SSLContextImpl.access$100(SSLContextImpl.java:46)
                              at sun.security.ssl.SSLContextImpl$AbstractTLSContext.<clinit>(SSLContextImpl.java:577)
                              at java.lang.Class.forName0(Native Method)
                              at java.lang.Class.forName(Class.java:264)
                              at java.security.Provider$Service.getImplClass(Provider.java:1704)
                              at java.security.Provider$Service.newInstance(Provider.java:1662)
```

## References
https://en.wikipedia.org/wiki/FIPS_140-2

https://en.wikipedia.org/wiki/FIPS_140-3