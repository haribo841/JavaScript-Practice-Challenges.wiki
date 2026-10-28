# 199 Array of Consecutive Numbers

Implement a function that returns an array containing all the consecutive numbers in

ascendant order from the given value low up to the given value high(bounds included).

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/199%20Array%20of%20Consecutive%20Numbers.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/199 Array of Consecutive Numbers.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Implement a function that returns an array containing all the consecutive numbers in
//ascendant order from the given value low up to the given value high(bounds included).
function getSequence(low, high) {
    return Array.from({ length: high - low + 1 }, (_, i) => low + i);
}
import { assertEquals } from '../testHelper.js';
assertEquals(getSequence(1, 5), [1, 2, 3, 4, 5], "Example #1")
assertEquals(getSequence(98, 100), [98, 99, 100], "Example #2")
assertEquals(getSequence(1000, 1000), [1000], "Example #3")
assertEquals(getSequence(1450, 1460), [1450, 1451, 1452, 1453, 1454, 1455, 1456, 1457, 1458, 1459, 1460])
assertEquals(getSequence(0, 3), [0, 1, 2, 3])
assertEquals(getSequence(-10, 1), [-10, -9, -8, -7, -6, -5, -4, -3, -2, -1, 0, 1])
assertEquals(getSequence(-100, -100), [-100])
~~~
