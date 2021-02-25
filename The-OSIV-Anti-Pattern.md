Spring-boot by default has active OSIV Anti-Pattern whose explication is contained in the next threads.

* https://stackoverflow.com/questions/30549489/what-is-this-spring-jpa-open-in-view-true-property-in-spring-boot
* https://www.baeldung.com/spring-open-session-in-view
* https://codesoapbox.dev/spring-boot-best-practice-disable-osiv-to-start-receiving-lazyinitializationexception-warnings-again/
* https://stackoverflow.com/questions/25709976/spring-boot-spring-data-how-are-hibernate-sessions-managed

In my opinion, if you are aware of the importance of performance it´s not necessary to disable OSIV because it could be useful in some cases. But I understand the reasons perfectly to disable it and I think that it´s an excellent idea because obligating to think in performance since the beginning.

So there exist two possible scenarios

### 1º Scenery -- OSIV Anti-Pattern is able

In this case in integration tests appear a problem which is provoked by  "org.hibernate.LazyInitializationException - could not initialize proxy - no Session". This exception is thrown when access to lazy collections without session opened and this happening because this kind of tests jumps the layer that opens the session. StackOverflow suggests using @Transactional to avoid this error because @transactional open a new session.

* https://stackoverflow.com/questions/19813492/getting-lazyinitializationexception-on-junit-test-case 
* https://stackoverflow.com/questions/18314281/org-hibernate-lazyinitializationexception-could-not-initialize-proxy-no-sessio

But this is dangerous because the code id executing in a transactional way when the production code is not transactional. The next example demonstrates that false positives could appear if the transactional label is added to the test suite.

* https://medium.com/@henrickkakutalua/dont-use-transactional-in-tests-65b857f63a4a

The real solution to avoid the recovering lazy collection in integration test is add in test configuration file the property --> spring.jpa.properties.hibernate.enable_lazy_load_no_trans=true 
This property let loaded lazy collections although the session will be not opened

* https://stackoverflow.com/questions/21574236/how-to-fix-org-hibernate-lazyinitializationexception-could-not-initialize-prox https://www.baeldung.com/hibernate-lazy-loading-workaround

### 2º Scenery -- OSIV Anti-Pattern is disable

To disable OSIV use the property,

spring.jpa.open-in-view=false

it has to add in the configuration file and in the configuration test file :
At the moment I didn't found problems for this scenary.