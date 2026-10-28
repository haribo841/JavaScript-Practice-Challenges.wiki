# 005 Age to Days

Create a function that takes the age in years and returns the age in days.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/005%20Age%20to%20Days.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/005 Age to Days.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes the age in years and returns the age in days.
function calcAge(age) {
    return age * 365;
}
import * as Test from '../testHelper.js';
Test.assertEquals(calcAge(10), 3650)
Test.assertEquals(calcAge(0), 0)
Test.assertEquals(calcAge(73), 26645)
~~~
