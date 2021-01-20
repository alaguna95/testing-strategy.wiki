# Unit test

 The main purpose of unit tests is testing a small portion of code without depend of the infrastructure.
Trully, a example of easy class for be tested is a validator. Probably you dont need to mocked a lot , maybe just some call to a repository .
In fact, I think that is not good idea do unit test for pieces of code which need to mock many services . Actually, If you think that you need testing some part of code with this approach, propably you need to refactor and extract the portion that you real need test.  Altought before to refactoring, Have been thinking if really want to do unit test or maybe this code could be cover with integration or acceptance tests.


## Implementation

   junit 

## Quality measures

Coverage

Time ejecution

Pit Mutacion testing https://pitest.org/
This tool generate a report with the information of unit tests quality.


