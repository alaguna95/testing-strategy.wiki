# Unit test

The main purpose of unit tests is testing a small portion of code without depend of the infrastructure. Really, a example of easy class to be tested is a validator,  because each validation could be tested separate and it not be necesseray to do many mock calls, maybe just some call to a repository . In fact, it is not good idea do unit tests for pieces of code which need to mock many services, in case that , propably you need to refactor and extract the portion that you real need test. Altought before to refactoring, Have been thinking if really want to do unit test or maybe this code could be cover with integration or acceptance tests.


## Implementation

   junit 

## Quality measures

Coverage

Time ejecution

Pit Mutacion testing https://pitest.org/
This tool generate a report with the information of unit tests quality.


