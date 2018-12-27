### References 

* [Spring Boot Profiles - Application Configuration made easy](http://www.springboottutorial.com/spring-boot-profiles)
* [Quick Intro to Spring Cloud Configuration](https://www.baeldung.com/spring-cloud-configuration)
* [Testing in Production — Building Observable Distributed System](https://sookocheff.com/post/architecture/testing-in-production/)
* [HTTP Status Codes](https://www.restapitutorial.com/httpstatuscodes.html): full list of http status code and what it means for each of them. 

### Rule Engine 

* [Drools Rule Engine Tutorial](https://examples.javacodegeeks.com/enterprise-java/jboss-drools/drools-rule-engine-tutorial/)

### Run Services

```mvn clean install``` to build and ```mvn package -P devint-test cargo:run``` to run from within the “web” module; to debug ```mvnDebug package -P devint-test cargo:run```, and then set up Remote Java Application to connect to the listening port - 8000. See [this stackoverflow](https://stackoverflow.com/questions/29310760/debugging-in-maven-with-mvndebug-command) for arguments - ```MAVEN_DEBUG_OPT=-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=8000```

Use ```-DskipTests``` to skip tests. 

### Attach source code and docs

Simple, get your sources and JavaDocs:

```mvn dependency:resolve -Dclassifier=javadoc -Dclassifier=sources```


To download sources for your dependencies: ```mvn eclipse:eclipse -DdownloadSources=true```

To attach sources to an installation: ```mvn source:jar install```

From [this stackoverflow](https://stackoverflow.com/questions/5102571/how-to-install-maven-artifact-with-sources-from-command-line)

### Session Validation

```
@Component
public class SessionValidationInterceptorAdapter extends HandlerInterceptorAdapter {

  private static final Logger logger = LoggerFactory.getLogger(SessionValidationInterceptorAdapter.class);


  public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
      throws Exception {
    
    HandlerMethod method = (HandlerMethod) handler;
    SessionValidationToken methodAnnotation =
        method.getMethodAnnotation(SessionValidationToken.class);

    GroupSessionValidationToken classAnnotation =
        method.getMethod().getDeclaringClass().getAnnotation(GroupSessionValidationToken.class);

		if (methodAnnotation != null || classAnnotation != null) {

			// Decipher and validate the session token.
			try {
				UserToken userToken = new UserToken();
				token = request.getHeader("Authorization").trim();

				//decrypt the token and check its validity
				if (this.isValid(userToken)) {
					return true;
				}
			} finally {
				response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
				return false;
			}
  }

  @Override
  public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler,
      ModelAndView modelAndView) throws Exception {

  }

}
```
### Spring AOP and @AspectJ

* [Spring AOP + @AspectJ Annotation Example with @Aspect, @Pointcut, @Before, @After, @Around, @AfterReturning, @AfterThrowing Advice](https://www.concretepage.com/spring/spring-aop-aspectj-annotation-example-with-aspect-pointcut-before-after-around-afterreturning-afterthrowing-advice)
* [Aspect Oriented Programming with Spring](https://docs.spring.io/spring/docs/4.3.15.RELEASE/spring-framework-reference/html/aop.html)

1. Define Aspect Config

```
@Configuration
@EnableAspectJAutoProxy
@ComponentScan(basePackages="com.concretepage")
public class AspectConfig {
}  
```

2. Define annotation

```
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Auditable {
    AuditCode value();
}
```

3. Define advice with point cut expression

```
@Before("com.xyz.lib.Pointcuts.anyPublicMethod() && @annotation(auditable)")
public void audit(Auditable auditable) {
    AuditCode code = auditable.value();
    // ...
}
```

4. Note that point cut can be defined separately from Advice - 

```
@Pointcut("com.xyz.lib.Pointcuts.anyPublicMethod() && @annotation(auditable)")
public void pointcutDemo() {}

@Before("pointcutDemo())")
public void audit(Auditable auditable) {
    AuditCode code = auditable.value();
    // ...
}
```
