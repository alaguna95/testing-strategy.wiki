In integration tests, there are a problem what provoque hibernate-lazyinitializationexception-could-not-initialize-prox. This case happens when acces to lazy collection. In stackoverflow suggest to use @Transacional to avoid this error 

https://stackoverflow.com/questions/19813492/getting-lazyinitializationexception-on-junit-test-case
https://stackoverflow.com/questions/18314281/org-hibernate-lazyinitializationexception-could-not-initialize-proxy-no-sessio

But this is dangerous because the code id executing in a transactional way when the produccion code is not transactional. In the next example demostre that false positives could apperead in you add transactional label to the test suite.

https://medium.com/@henrickkakutalua/dont-use-transactional-in-tests-65b857f63a4a

The way to recover the lazy collecion in intregation test is add in test configurition file the propertie

https://www.baeldung.com/hibernate-lazy-loading-workaround

https://stackoverflow.com/questions/21574236/how-to-fix-org-hibernate-lazyinitializationexception-could-not-initialize-prox