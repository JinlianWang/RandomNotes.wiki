### oAuth
* [3-Legged OAuth flow step by step](https://developer.orange.com/tech_guide/3-legged-oauth/)
* [Authorization Code Flow (3-legged OAuth) with LinkedIn](https://docs.microsoft.com/en-us/linkedin/shared/authentication/authorization-code-flow)
* [Client Credential Flow (2-legged OAuth) with LinkedIn](https://docs.microsoft.com/en-us/linkedin/shared/authentication/client-credentials-flow?context=linkedin/context)
* [oAuth 2.0 Grant Types](https://docs.pivotal.io/p-identity/1-10/grant-types.html)
* [OAuth 2.0 Single Sign On Authentication in Chrome Extension](https://medium.com/tech-buddy/oauth-2-0-single-sign-on-authentication-in-chrome-extension-8f3f3ffd89c7)

### OIDC

* [JSON Web Token Structure](https://auth0.com/docs/secure/tokens/json-web-tokens/json-web-token-structure)
* [How to create a Json Web Token (JWT) using OpenSSL shell commands?](https://stackoverflow.com/questions/59002949/how-to-create-a-json-web-token-jwt-using-openssl-shell-commands)
* [Validate JSON Web Tokens](https://auth0.com/docs/secure/tokens/json-web-tokens/validate-json-web-tokens)
* [node-jsonwebtoken library - git repo](https://github.com/auth0/node-jsonwebtoken)
* [Navigating RS256 and JWKS](https://auth0.com/blog/navigating-rs256-and-jwks/)
* [Locate JSON Web Key Sets](https://auth0.com/docs/secure/tokens/json-web-tokens/locate-json-web-key-sets)
* [CapitalOne OIDC WellKnown Endpoints](https://authn.capitalone.com/.well-known/openid-configuration)
* [ITEF: JSON Web Token (JWT)](https://self-issued.info/docs/draft-ietf-oauth-json-web-token.html)
* [Using Auth0 as an Identity Provider for GraphQL APIs with AWS AppSync](https://aws.amazon.com/blogs/mobile/appsync-auth0/)
* [ID Token and Access Token: What's the Difference?](https://auth0.com/blog/id-token-access-token-what-is-the-difference/) It contains a valid ID Token/JWT Token which can be used to play on [JWT Debugger](https://jwt.io/)
* [How to Explain Public-Key Cryptography and Digital Signatures to Anyone](https://auth0.com/blog/how-to-explain-public-key-cryptography-digital-signatures-to-anyone/)
* [User Management Encounter: OIDC vs OAuth2](https://frontegg.com/blog/oidc-vs-oauth2)



## SAML

* [How SAML Authentication Works](https://auth0.com/blog/how-saml-authentication-works/)
* [SAML Authentication XML-Signature Verification](https://docs.oracle.com/cd/E21455_01/common/tutorials/authn_saml_xml_sig.html)
* [Part 1 : Single Sign-On (SSO) between AWS SSO and SAML Application](https://awskarthik82.medium.com/single-sign-on-sso-between-aws-sso-and-java-saml-app-36704d989ee0)

### References
* [MASTERCLASS: SECURE YOUR WEBSITE WITH SSL ENCRYPTION](https://www.linuxvoice.com/masterclass-secure-your-website-with-ssl-encryption/)
* [SSL in Dot NET – Volume 1 – Hypothesis](https://resources.infosecinstitute.com/ssl-dot-net-volume-1-hypothesis/)
* [SSL Checker: knows your cert](https://www.sslshopper.com/ssl-checker.html)
* [Certificate and Public Key Pinning](https://www.owasp.org/index.php/Certificate_and_Public_Key_Pinning)
* [Security with HTTPS and SSL](https://developer.android.com/training/articles/security-ssl.html#Pinning) 
* [TrustKit-Android Git Repo](https://github.com/datatheorem/TrustKit-Android)
* [SSL Utils - Git Repo](https://github.com/mklimek/ssl-utils-android) and related article - [Trust specific certificate on JVM-based platforms](https://mklimek.github.io/trust-specific-certificate-on-jvm/). 
* [CRL - Cert Revokation List- Wiki](https://en.wikipedia.org/wiki/Certificate_revocation_list)
* [How certificate revocation (doesn’t) work in practice](https://news.netcraft.com/archives/2013/05/13/how-certificate-revocation-doesnt-work-in-practice.html)
* [The Basics of Web Application Security](https://martinfowler.com/articles/web-security-basics.html)
* [Java Cryptography](http://tutorials.jenkov.com/java-cryptography/index.html) We can use AWS KMS to hold a master key which encrypt an AES key to encrypt other sensitive information, for example to generate an auth token on the server side before passing it to the client. 
* [Using the Android Keystore system to store and retrieve sensitive information](https://medium.com/@josiassena/using-the-android-keystore-system-to-store-sensitive-information-3a56175a454b) Android M and above provides native key store to store sensitive information like auth token; we shall encrypt the token and then save it to SharePref, see also [Android: Is it a good idea to store Authentication Token in Shared Preferences?](https://stackoverflow.com/questions/19669560/android-is-it-a-good-idea-to-store-authentication-token-in-shared-preferences)
* [Security Code Warrior](https://portal.securecodewarrior.com) Contains code practices for security matters. 
* [Defending Against CSRF Attacks, XSRF, or Sea-Surf](https://www.acunetix.com/websitesecurity/csrf-attacks/) It talks about cross site request forgery and how to defend against it, in particular, how does Anti-CSRF Tokens work. 
* [Build Secure Microservices in Your Spring REST API](https://dzone.com/articles/build-secure-microservices-in-your-spring-rest-api)
* [Simple Token Authentication for Java Apps](https://developer.okta.com/blog/2018/10/16/token-auth-for-java#add-a-custom-scope)
* [OAuth2.0: Complete Guide](https://www.oauth.com/)
* [What the Heck is OAuth?](https://developer.okta.com/blog/2017/06/21/what-the-heck-is-oauth)
* [Simple Guide to SAML vs OIDC](https://medium.com/@awskarthik82/simple-guide-to-saml-vs-oidc-33a3349189c6)
* [SAML Introduction: Okta](https://www.okta.com/integrate/documentation/saml/)
* [Base64 encoding and decoding in Java 8](https://www.javaworld.com/article/3240006/base64-encoding-and-decoding-in-java-8.html)
* [Public Keys, Private Keys, and Certificates, Certificates Chain](https://docs.oracle.com/cd/E19509-01/820-3503/ggbgc/index.html) A great article explains these concepts in plain english. 
* [The Most Common Java Keytool Keystore Commands](https://www.sslshopper.com/article-most-common-java-keytool-keystore-commands.html)
* [Difference between trustStore vs keyStore in Java SSL](https://www.java67.com/2012/12/difference-between-truststore-vs.html)
* [Creating Java TrustStores and KeyStores from Environment Variables](https://jkutner.github.io/2016/05/12/java-truststore-keystore-from-env-vars.html)
* [Brute Forcing HS256 is Possible: The Importance of Using Strong Keys in Signing JWTs](https://auth0.com/blog/brute-forcing-hs256-is-possible-the-importance-of-using-strong-keys-to-sign-jwts/) A good article talking about what JWT is and how different ways of signing/encrypting messages between parties. 


Notes: 

## Steps to configure Public key authentication:-

 
* Create an ssh keypair using the “ssh-keygen” command on a Unix box. This generates two files (private key & public key). Public key is the file ending with extension “.pub”
* Copy the public key to the target machine (the one you want to authenticate to) under $HOME/.ssh/authorized_keys file ($HOME – refers to the home directory of the target user, which is generally “/home/<user login name>”)
* Set appropriate permissions (if not already set) for $HOME, $HOME/.ssh and the authorized_keys file on the target server 

```
chown -R ec2-user:ec2-user /home/ec2-user/.ssh
chmod 700 /home/ec2-user/.ssh
chmod 600 /home/ec2-user/.ssh/authorized_keys
```

* Connect to the target server from the source machine using ssh and offering the private key with the “-i <Priv key file>” option
`ssh -i <Path to private key file> <system account name>@<Target Server>`