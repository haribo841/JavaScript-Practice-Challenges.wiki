# 253 Edaaaaabit

Write a function that takes an integer and returns a string with the given number of "a"s in Edabit.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/253%20Edaaaaabit.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/253 Edaaaaabit.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that takes an integer and returns a string with the given number of "a"s in Edabit.
function howManyTimes(num) {
    return "Ed" + "a".repeat(num) + "bit"
}
import { assertEquals } from '../testHelper.js';
assertEquals(howManyTimes(5), "Edaaaaabit")
assertEquals(howManyTimes(15), "Edaaaaaaaaaaaaaaabit")
assertEquals(howManyTimes(10), "Edaaaaaaaaaabit")
assertEquals(howManyTimes(23), "Edaaaaaaaaaaaaaaaaaaaaaaabit")
assertEquals(howManyTimes(1), "Edabit")
~~~
