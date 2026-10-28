# 003 Next Number from the Integer Passed

Create a function that takes a number as an argument, increments the number by +1 and returns the result.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/00%E2%80%8E3%20Next%20Number%20from%20the%20Integer%20Passed.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/00‎3 Next Number from the Integer Passed.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a number as an argument, increments the number by +1 and returns the result.
function addition(num) {
   return num + 1;
}
import * as Test from '../testHelper.js';
Test.assertEquals(addition(2), 3, "2 plus 1 equals 3.")
Test.assertEquals(addition(-9), -8, "-8 plus 1 equals -9.")
Test.assertEquals(addition(0), 1, "0 plus 1 equals 1.")
Test.assertEquals(addition(999), 1000, "999 plus 1 equals 1000.")
Test.assertEquals(addition(73), 74, "73 plus 1 equals 74.")
~~~
