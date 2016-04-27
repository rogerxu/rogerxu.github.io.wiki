[SunCertPathBuilderException: unable to find valid certification path to requested target](http://www.mkyong.com/webservices/jax-ws/suncertpathbuilderexception-unable-to-find-valid-certification-path-to-requested-target/)

[No more 'unable to find valid certification path to requested target' | Natural Order Development](http://nodsw.com/blog/leeland/2006/12/06-no-more-unable-find-valid-certification-path-requested-target)

[unable to find valid certification path to requested target (GC - Garbage Collection? GotCha?)](https://blogs.oracle.com/gc/entry/unable_to_find_valid_certification)

```sh
$ java InstallCert ecc.fedora.redhat.com
Enter certificate to add to trusted keystore or 'q' to quit: [1]
```

```sh
Added certificate to keystore 'jssecacerts' using alias
'ecc.fedora.redhat.com-1'
```

It displayed the complete certificate and then added it to a Java KeyStore 'jssecacerts' in the current directory. To use it in your program, either configure JSSE to use it as its trust store (as explained in the documentation) or copy it into your `$JAVA_HOME/jre/lib/security` directory. If you want all Java applications to recognize the certificate as trusted and not just JSSE, you could also overwrite the `cacerts` file in that directory.

### Add CA Certificate

[Add a certificate to the Java CA store | Microsoft Azure](https://azure.microsoft.com/en-us/documentation/articles/java-add-certificate-ca-store/)

List CA certificates

```sh
$ cd %JAVA_HOME%/jre/lib/security
$ keytool -list -keystore cacerts
```

You'll be prompted for the store password. The default password is `changeit`.

Import CA certificate

```sh
$ cd %JAVA_HOME%/jre/lib/security
$ keytool -keystore cacerts -importcert -trustcacerts -alias equifaxsecureca -file Equifax_Secure_Certificate_Authority.cer
```
