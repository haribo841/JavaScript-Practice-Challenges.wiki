# 250 Leap Years

Given a year you must implement a function that returns true if it's a leap year, or false if it's not.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/250%20Leap%20Years.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/250 Leap Years.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given a year you must implement a function that returns true if it's a leap year, or false if it's not.
function isLeap(year) {
    return year % 4 === 0 && (year % 100 !== 0 || year % 400 === 0);
}
import { assertEquals } from '../testHelper.js';
assertEquals(isLeap(2020), true, "Example #1")
assertEquals(isLeap(1800), false, "Example #2")
assertEquals(isLeap(2000), true, "Example #3")
assertEquals(isLeap(2019), false, "Example #4")
assertEquals(isLeap(1452), true)
assertEquals(isLeap(1998), false)
assertEquals(isLeap(1904), true)
assertEquals(isLeap(1985), false)
assertEquals(isLeap(2048), true)
assertEquals(isLeap(1600), true)
~~~
