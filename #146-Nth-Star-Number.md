# 146 Nth Star Number

Create a function that takes a positive integer n and returns the nth "star number".
A star number is a centered figurate number that represents a centered hexagram (six-pointed star),
such as the one that Chinese checkers is played on.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/146%20Nth%20Star%20Number.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/146 Nth Star Number.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
/*Create a function that takes a positive integer n and returns the nth "star number".
A star number is a centered figurate number that represents a centered hexagram (six-pointed star),
such as the one that Chinese checkers is played on.*/
function starNumber(n) {
    return 6 * n * (n - 1) + 1;
}
import { assertEquals } from '../testHelper.js';
assertEquals(starNumber(2), 13)
assertEquals(starNumber(3), 37)
assertEquals(starNumber(6), 181)
assertEquals(starNumber(6), 181)
assertEquals(starNumber(8), 337)
assertEquals(starNumber(6), 181)
assertEquals(starNumber(11), 661)
~~~
