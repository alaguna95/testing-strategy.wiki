In testing, when fail a test, is important to have a readable message of the fail.
Because when the more clear and exactly is the message, it more easy and fast to know why it is failing. As result, the problem can be fixing faster.

In assertions of primitives types the failed messages are clearly and easyway. 
These are some examples of assertion in primitives types:
1. Between two Strings assertEquals("String1","String2") expected: <String1> but was: <String2>
2. Between two integers assertEquals(1, 2); expected: <1> but was: <2>
3. Between two doubles assertEquals(1.11, 1.1); expected: <1.11> but was: <1.1>

However in the assertion between objects, in junit the message is not redeable, example:
expected: <org.alaguna.testingstrategy.dto.BookTopicOutputDTO@89dce296> but was: <org.alaguna.testingstrategy.dto.BookTopicOutputDTO@fc4de48c>
The message is build with the the toString method of the objects.
The way to get clear messages it´s overriding the method toString.
A continuation there a example of assertion between two object that it class has the method toString overriding
expected: <BookTopicOutputDTO(id=17268dbe-22a7-11ec-9621-0242ac130003, name=Comedy)> but was: <BookTopicOutputDTO(id=17268dbe-22a7-11ec-9621-0242ac130002, name=Historical)>

       // assertEquals(BookTopicDtoObjectMother.comedy(),BookTopicDtoObjectMother.historical());

        assertThat(BookTopicDtoObjectMother.comedy(), samePropertyValuesAs(BookTopicDtoObjectMother.historical()));

Expected: same property values as BookTopicOutputDTO [id: "17268dbe-22a7-11ec-9621-0242ac130002", name: "Historical"]
     but: id was "17268dbe-22a7-11ec-9621-0242ac130003"

Other option to get readable message is using other library like hamcrest or doing assertion with reflextion instead use equals methods. But the test are slower.

https://stackoverflow.com/questions/12147297/how-do-i-assert-equality-on-two-classes-without-an-equals-method

