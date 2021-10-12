In testing, when fail a test, is important to have a readable message of the fail.
Because when the more clear and exactly is the message, it more easy and fast to know why it is failing. As result, the problem can be fixing faster.

In java the failed messages of assertions of primitives types are clearly and easyway. 
These are some examples of assertion in primitives types:
1. Between two Strings assertEquals("String1","String2") expected: <String1> but was: <String2>
2. Between two integers assertEquals(1, 2); expected: <1> but was: <2>
3. Between two doubles assertEquals(1.11, 1.1); expected: <1.11> but was: <1.1>

Between two objects
junit not is redeable
expected: <org.alaguna.testingstrategy.dto.BookTopicOutputDTO@89dce296> but was: <org.alaguna.testingstrategy.dto.BookTopicOutputDTO@fc4de48c>
So this is a problem. We need a assert which it could indicate the different atibutte between the objects


https://stackoverflow.com/questions/12147297/how-do-i-assert-equality-on-two-classes-without-an-equals-method

