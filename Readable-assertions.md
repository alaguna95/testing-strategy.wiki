https://stackoverflow.com/questions/12147297/how-do-i-assert-equality-on-two-classes-without-an-equals-method

Between two Strings 
assertEquals("String1","String2") 
expected: <String1> but was: <String2>


Between two integers
assertEquals(1, 2);
expected: <1> but was: <2>

Between two doubles
assertEquals(1.11, 1.1);
expected: <1.11> but was: <1.1>

Between two objects
junit not is redeable
expected: <org.alaguna.testingstrategy.dto.BookTopicOutputDTO@89dce296> but was: <org.alaguna.testingstrategy.dto.BookTopicOutputDTO@fc4de48c>
So this is a problem. We need a assert which it could indicate the different atibutte between the objects