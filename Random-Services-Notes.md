### Rule Engine 

* [Drools Rule Engine Tutorial](https://examples.javacodegeeks.com/enterprise-java/jboss-drools/drools-rule-engine-tutorial/)

### Run Services

```mvn clean install``` to build and ```mvn package -P devint-test cargo:run``` to run from within the “web” module; to debug ```mvnDebug package -P devint-test cargo:run```, and then set up Remote Java Application to connect to the listening port - 8000. See [this stackoverflow](https://stackoverflow.com/questions/29310760/debugging-in-maven-with-mvndebug-command) for arguments - ```MAVEN_DEBUG_OPT=-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=8000```

Use ```-DskipTests``` to skip tests. 

### Attach source code and docs

To download sources for your dependencies: ```mvn eclipse:eclipse -DdownloadSources=true```

To attach sources to an installation: ```mvn source:jar install```

Simple, get your sources and JavaDocs:

mvn dependency:resolve -Dclassifier=javadoc
mvn dependency:resolve -Dclassifier=sources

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