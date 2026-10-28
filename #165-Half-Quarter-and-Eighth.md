# 165 Half, Quarter and Eighth

Create a function that takes a number and return an array of three numbers:

half of the number, quarter of the number and an eighth of the number.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/165%20Half%2C%20Quarter%20and%20Eighth.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/165 Half, Quarter and Eighth.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a number and return an array of three numbers:
//half of the number, quarter of the number and an eighth of the number.
function halfQuarterEighth(n) {
    return [n / 2, n / 4, n / 8];
}
import { assertEquals } from '../testHelper.js';
assertEquals(halfQuarterEighth(6), [3, 1.5, 0.75])
assertEquals(halfQuarterEighth(22), [11, 5.5, 2.75])
assertEquals(halfQuarterEighth(25), [12.5, 6.25, 3.125])
assertEquals(halfQuarterEighth(18), [9, 4.5, 2.25])
assertEquals(halfQuarterEighth(98), [49, 24.5, 12.25])
assertEquals(halfQuarterEighth(14), [7, 3.5, 1.75])
~~~
