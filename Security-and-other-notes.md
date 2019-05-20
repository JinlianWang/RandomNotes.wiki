### Cert Pinning 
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

