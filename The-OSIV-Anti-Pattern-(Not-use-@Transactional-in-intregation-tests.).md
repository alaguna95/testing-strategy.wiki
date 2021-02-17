Spring-boot by default has active OSIV Anti-Pattern in next threads explain what is it. 

* https://stackoverflow.com/questions/30549489/what-is-this-spring-jpa-open-in-view-true-property-in-spring-boot
* https://www.baeldung.com/spring-open-session-in-view
* https://codesoapbox.dev/spring-boot-best-practice-disable-osiv-to-start-receiving-lazyinitializationexception-warnings-again/
* https://stackoverflow.com/questions/25709976/spring-boot-spring-data-how-are-hibernate-sessions-managed

In my opinion,  you aware of the performance im
it not necessary to disable OSIV because it could be useful in some cases. And if 


In integration tests, there are a problem which provoque "org.hibernate.LazyInitializationException - could not initialize proxy - no Session". This case happens when acces to lazy collection. In stackoverflow suggests to use @Transactional to avoid this error because @transactional open new session.

https://stackoverflow.com/questions/19813492/getting-lazyinitializationexception-on-junit-test-case
https://stackoverflow.com/questions/18314281/org-hibernate-lazyinitializationexception-could-not-initialize-proxy-no-sessio

But this is dangerous because the code id executing in a transactional way when the produccion code is not transactional. In the next example demostre that false positives could apperead if transactional label is added to the test suite.

https://medium.com/@henrickkakutalua/dont-use-transactional-in-tests-65b857f63a4a

In conclusion, the real solution to recover the lazy collecion in intregation test is add in test configuration file the property --> spring.jpa.properties.hibernate.enable_lazy_load_no_trans=true

https://stackoverflow.com/questions/21574236/how-to-fix-org-hibernate-lazyinitializationexception-could-not-initialize-prox
https://www.baeldung.com/hibernate-lazy-loading-workaround

TODO: Question --> Should spring.jpa.properties.hibernate.enable_lazy_load_no_trans be added to configuration production file ? 

