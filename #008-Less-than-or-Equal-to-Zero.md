# 008 Less than or Equal to Zero

Create a function that takes a number as its only argument and returns true if it's less than or equal to zero, otherwise return false.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/008%20Less%20than%20or%20Equal%20to%20Zero.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/008 Less than or Equal to Zero.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a number as its only argument and returns true if it's less than or equal to zero, otherwise return false.
function lessThanOrEqualToZero(num) {
    return num <= 0;
}
import * as Test from '../testHelper.js';
Test.assertEquals(lessThanOrEqualToZero(5), false)
Test.assertEquals(lessThanOrEqualToZero(0), true)
Test.assertEquals(lessThanOrEqualToZero(-5), true)
~~~
