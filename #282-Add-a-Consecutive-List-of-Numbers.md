# 282 Add a Consecutive List of Numbers

Write a function that takes the last number of a consecutive list of numbers and returns the total of all numbers up to and including it.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/282%20Add%20a%20Consecutive%20List%20of%20Numbers.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/282 Add a Consecutive List of Numbers.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that takes the last number of a consecutive list of numbers and returns the total of all numbers up to and including it.
function addUpTo(n) {
    return n * (n + 1) / 2;
}
import { assertEquals } from '../testHelper.js';
assertEquals(addUpTo(3), 6, "Example #1")
assertEquals(addUpTo(10), 55, "Example #2")
assertEquals(addUpTo(0), 0)
assertEquals(addUpTo(2), 3)
assertEquals(addUpTo(20), 210)
assertEquals(addUpTo(1), 1)
~~~
