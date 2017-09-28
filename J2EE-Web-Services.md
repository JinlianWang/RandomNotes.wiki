* [REST with Java (JAX-RS) using Jersey - Tutorial](http://www.vogella.com/tutorials/REST/article.html)
* [JPA 2.0 with EclipseLink - Tutorial](http://www.vogella.com/tutorials/JavaPersistenceAPI/article.html)
* [Create rich data-centric web applications using JAX-RS, JPA, and Dojo](http://www.ibm.com/developerworks/library/wa-datawebapp/)
* [Spring Tutorial - Installation and setup](https://www.youtube.com/watch?v=lw3fPT8whOc)

*To debug in Jetty from eclipse, 
.bash_proifle: 

``
export M2_HOME=/Applications/apache-maven-3.0.5
export PATH=$PATH:$M2_HOME/bin
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_45.jdk/Contents/Home
export MAVEN_OPTS="-Xmx2048m -Xdebug -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,address=4000,server=y,suspend=n"
``

and in terminal, 

``
mvn -P devint-test jetty:run
``

Once server started, set a break point in eclipse, create a remote debug configuration by connecting to localhost and port 4000. Hit enter on the command line to restart Jetty, then hit the web service, the breakpoint shall take effect. 

* How to create OAuth2RestTemplate

```
public OAuth2RestOperations oAuth2RestOperations() {
            ClientCredentialsAccessTokenProvider provider = new ClientCredentialsAccessTokenProvider();
            ClientCredentialsResourceDetails clientResourceDetails = new ClientCredentialsResourceDetails();
            clientResourceDetails.setClientId("d3516b747a634c91b7fbdd88fd65d01b");
            clientResourceDetails.setClientSecret("e6108e48ee7cc67dc3cf462a28f25637");
            clientResourceDetails.setAccessTokenUri("https://api-it.cloud.capitalone.com/oauth/oauth20/token");
            OAuth2AccessToken accessToken = provider.obtainAccessToken(clientResourceDetails,
                    new DefaultAccessTokenRequest());
            OAuth2RestTemplate restTemplate = new OAuth2RestTemplate(clientResourceDetails,
                    new DefaultOAuth2ClientContext(accessToken));
            CloseableHttpClient client = HttpClients.custom().disableCookieManagement().setMaxConnPerRoute(1000)
                    .setMaxConnTotal(1000).build();
            HttpComponentsClientHttpRequestFactory requestFactory = new HttpComponentsClientHttpRequestFactory(client);
            requestFactory.setReadTimeout(1000000);
            requestFactory.setConnectTimeout(1000000);
            restTemplate.setRequestFactory(requestFactory);
            return restTemplate;
        }
```

To make a call using it, 

```
ResponseEntity<MerchantResponse[]> apiResponse = oAuth2RestOperations.exchange(serviceUrl, HttpMethod.POST, requestEntity,MerchantResponse[].class);
```
