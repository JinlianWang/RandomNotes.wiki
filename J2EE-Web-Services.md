### References

* [REST with Java (JAX-RS) using Jersey - Tutorial](http://www.vogella.com/tutorials/REST/article.html)
* [JPA 2.0 with EclipseLink - Tutorial](http://www.vogella.com/tutorials/JavaPersistenceAPI/article.html)
* [Create rich data-centric web applications using JAX-RS, JPA, and Dojo](http://www.ibm.com/developerworks/library/wa-datawebapp/)
* [Spring Tutorial - Installation and setup](https://www.youtube.com/watch?v=lw3fPT8whOc)
* [Creating a Batch Service](https://spring.io/guides/gs/batch-processing/)
* [Java Keystore Tutorial](https://www.javacodegeeks.com/2014/07/java-keystore-tutorial.html)
* [Two-way SSL Java Example](https://www.snaplogic.com/glossary/two-way-ssl-java-example)
* [Java HTTPS client certificate authentication](https://stackoverflow.com/questions/1666052/java-https-client-certificate-authentication)
* [Client-authenticated TLS handshake](https://en.wikipedia.org/wiki/Transport_Layer_Security#Client-authenticated_TLS_handshake)
* [Introducing TLS with Client Authentication](https://blog.cloudflare.com/introducing-tls-client-auth/)
* [Securing IoT devices and gateways](https://www.ibm.com/developerworks/library/iot-trs-secure-iot-solutions1/index.html)
* [Mutual TLS](https://tyk.io/docs/security/tls-and-ssl/mutual-tls/)
* [Intro to Jedis – the Java Redis Client Library](https://www.baeldung.com/jedis-java-redis-client-library)
* [Using Amazon ElastiCache for Redis To Optimize Your Spring Boot Application](https://keyholesoftware.com/2018/08/28/using-amazon-elasticache-for-redis-to-optimize-your-spring-boot-application/)
* [How to design a REST API](https://restfulapi.net/rest-api-design-tutorial-with-example/)
* [HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
* [Resource Modeling in REST APIs](https://thenewtechnicalwriter.wordpress.com/2015/07/03/resource-modeling-in-rest-apis/)



### To debug in Jetty from eclipse, 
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

### How to create OAuth2RestTemplate

```
public OAuth2RestOperations oAuth2RestOperations() {
            ClientCredentialsAccessTokenProvider provider = new ClientCredentialsAccessTokenProvider();
            ClientCredentialsResourceDetails clientResourceDetails = new ClientCredentialsResourceDetails();
            clientResourceDetails.setClientId(clientId);
            clientResourceDetails.setClientSecret(clientSecret);
            clientResourceDetails.setAccessTokenUri(tokenUri);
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
### Generate Heap Dump

```
jmap -dump:format=b,file=user_heap.hprof <pid>
```

or Add the below JVM property for the container.
```
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp/heap/out_of_memory_<any_number_that_uniquely_identifies_the_container>.hprof
```

Reference: [HOW TO CAPTURE HEAP DUMP?](https://blog.gceasy.io/2015/08/14/how-to-capture-heap-dump-jmap/)

### JMS Message Receiving

* [Receiving Messages Synchronously or Asynchronously](https://docs.solace.com/Solace-JMS-API/Receiving-Messages-Synch.htm)
* [JMS 2.0 delivery delay](https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_8.0.0/com.ibm.mq.dev.doc/q119200_.htm)

Create connection to IBM WebSphere MQ: 
```
this.factory = new MQConnectionFactory();
this.factory.setHostName(this.hostName);
this.factory.setTransportType(WMQConstants.WMQ_CM_CLIENT);
this.factory.setPort(this.port);
this.factory.setChannel(this.channelName);
this.factory.setQueueManager(this.queueManagerName);
this.con = this.factory.createConnection(this.userName, this.password);
```

Receiving messages: 
```
public void receiveMessages() {
	try {
		Session session = this.con.createSession(false, Session.CLIENT_ACKNOWLEDGE);
		Queue queue = session.createQueue(this.queueName);
		MessageConsumer consumer = session.createConsumer(queue);
		consumer.setMessageListener(new MQMessageListener(this));
		this.con.start();
	} catch (Exception ex) {
		LOG.error("Error receiving messages: {}", ex);
		restart(); //Trying to connect to MQ Again Once
	}
}
```
Message Receiver: 

```
public class MQMessageListener implements MessageListener, Serializable {
    public MQMessageListener(Receiver receiver) {
        this.receiver = receiver;
    }

    @Override
    public void onMessage(Message message) {
        TextMessage mqMessage = (TextMessage) message;
        try {
            String textMessage = mqMessage.getText();
	    this.receiver.handleNewMessage(textMessage);
            mqMessage.acknowledge();
        } catch (Exception ex) {
            LOGGER.error(" Error in receiving message from MQ:{}", ex);
            receiver.restart();
        }
    }
}
```

### API Gateway

* [Building Microservices: Using an API Gateway Part 2](https://dzone.com/articles/building-microservices-using-an-api-gateway-part-2)
* [Comparing API Gateway Performances: NGINX vs. ZUUL vs. Spring Cloud Gateway vs. Linkerd](https://engineering.opsgenie.com/comparing-api-gateway-performances-nginx-vs-zuul-vs-spring-cloud-gateway-vs-linkerd-b2cc59c65369)

### Postman 

* [Authorizing requests](https://learning.postman.com/docs/sending-requests/authorization/) 

### Other Useful Articles
* [Disable Spring Boot Production Ready Services](https://dzone.com/articles/disable-spring-boot-production)
* [Eureka at a glance](https://github.com/Netflix/eureka/wiki/Eureka-at-a-glance)
* [Spring REST API + OAuth2 + AngularJS](https://www.baeldung.com/rest-api-spring-oauth2-angularjs)