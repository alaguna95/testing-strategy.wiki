Spring-boot by default has active OSIV Anti-Pattern whose explication is contained in the next threads.

* https://stackoverflow.com/questions/30549489/what-is-this-spring-jpa-open-in-view-true-property-in-spring-boot
* https://www.baeldung.com/spring-open-session-in-view
* https://codesoapbox.dev/spring-boot-best-practice-disable-osiv-to-start-receiving-lazyinitializationexception-warnings-again/
* https://stackoverflow.com/questions/25709976/spring-boot-spring-data-how-are-hibernate-sessions-managed

In my opinion, if you are aware of the importance of performance it´s not necessary to disable OSIV because it could be useful in some cases. But I understand the reasons perfectly to disable it and I think it´s an excellent idea because obey to think in performance since the beginning. 

So there 2 scenarios

1º Scenery -- OSIV Anti-Pattern is disable


In integration tests, there are a problem which provoque "org.hibernate.LazyInitializationException - could not initialize proxy - no Session". This case happens when access to the lazy collections. This happens because this kind of tests jumps the layer who open the session. In stackoverflow suggests to use @Transactional to avoid this error because @transactional open new session.

https://stackoverflow.com/questions/19813492/getting-lazyinitializationexception-on-junit-test-case
https://stackoverflow.com/questions/18314281/org-hibernate-lazyinitializationexception-could-not-initialize-proxy-no-sessio

But this is dangerous because the code id executing in a transactional way when the produccion code is not transactional. In the next example demostre that false positives could apperead if transactional label is added to the test suite.

https://medium.com/@henrickkakutalua/dont-use-transactional-in-tests-65b857f63a4a

The real solution to avoid the recovering lazy collecion in intregation test is add in test configuration file the property --> spring.jpa.properties.hibernate.enable_lazy_load_no_trans=true
This property let charged lazy collections althougth the session will be not opened 

https://stackoverflow.com/questions/21574236/how-to-fix-org-hibernate-lazyinitializationexception-could-not-initialize-prox
https://www.baeldung.com/hibernate-lazy-loading-workaround


2º Scenery -- OSIV Anti-Pattern is able

In this case it´s likely to disable


