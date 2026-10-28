# 217 Convert Year to Century

Write a function that takes a year and returns its corresponding century.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/217%20Convert%20Year%20to%20Century.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/217 Convert Year to Century.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that takes a year and returns its corresponding century.
function centuryFromYear(year) {
    return Math.ceil(year / 100);
}
import { assertEquals } from '../testHelper.js';
assertEquals(centuryFromYear(2020), 21)
assertEquals(centuryFromYear(200), 2)
assertEquals(centuryFromYear(2005), 21)
assertEquals(centuryFromYear(1700), 17)
assertEquals(centuryFromYear(1705), 18)
~~~
