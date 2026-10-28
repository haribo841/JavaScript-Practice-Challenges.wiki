# 258 Human, Cat and Dog Years

Create a function which takes an argument of humanYears and returns [humanYears, catYears, dogYears] array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/258%20Human%2C%20Cat%20and%20Dog%20Years.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/258 Human, Cat and Dog Years.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function which takes an argument of humanYears and returns [humanYears, catYears, dogYears] array.
function calculateYears(humanYears) {
    if (humanYears === 1) return [1, 15, 15];
    if (humanYears === 2) return [2, 24, 24];

    const catYears = 24 + (humanYears - 2) * 4;
    const dogYears = 24 + (humanYears - 2) * 5;
    return [humanYears, catYears, dogYears];
}
import { assertEquals } from '../testHelper.js';
assertEquals(calculateYears(1), [1, 15, 15])
assertEquals(calculateYears(2), [2, 24, 24])
assertEquals(calculateYears(10), [10, 56, 64])
assertEquals(calculateYears(20), [20, 96, 114])
assertEquals(calculateYears(65), [65, 276, 339])
assertEquals(calculateYears(43), [43, 188, 229])
assertEquals(calculateYears(100), [100, 416, 514])
~~~
