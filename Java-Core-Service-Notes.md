* [Java Tutorials](https://howtodoinjava.com/)
* [A new concurrency model in Java](https://medium.com/@theboreddev/a-new-concurrency-model-in-java-975d597dd5e4) CompletableFuture in Java and its related function interfaces. 
* [js-cookie/java-cookie](https://github.com/js-cookie/java-cookie)
* [Differences between dependencyManagement and dependencies in Maven
](https://stackoverflow.com/questions/2619598/differences-between-dependencymanagement-and-dependencies-in-maven)
* [Maven – Parent and Child POM Example](https://howtodoinjava.com/maven/maven-parent-child-pom-example/)
* [Read Environment Variables in Java](https://www.technicalkeeda.com/java-tutorials/read-environment-variables-in-java)
* [Java System Properties](https://howtodoinjava.com/java/basics/java-system-properties/)
* [Sprintboot Externalized Configuration](https://docs.spring.io/spring-boot/docs/1.0.1.RELEASE/reference/html/boot-features-external-config.html)
* [Gson – How to parse JSON](https://mkyong.com/java/how-to-parse-json-with-gson/)
* [How to Do In Java - tutorials](https://howtodoinjava.com/)



* Local Development Setup

```
Run: 

DEBUG_JAVA_OPTS=-agentlib:jdwp=transport=dt_socket,address=50505,suspend=n,server=y -agentpath:/libjrebel64.so -Drebel.remoting_plugin=true
exec java -Dspring.profiles.active=$springprofile -DLOG_LEVEL=$loglevel $JAVA_DEBUG_OPTS $JAVA_OPTS -jar /opt/orx/app.jar


docker-run.sh:

while inotifywait -r -e modify -e move -e create -e delete --excludei _tmp_ "./src"
do
    stop || true
    build || true
    run &
done


```

* Run jar from command line

```
java -cp myapp-1.0-SNAPSHOT.jar org.example.basicapp.App
```

