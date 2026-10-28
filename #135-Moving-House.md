# 135 Moving House

Given a person's age and the number of times they've moved house as moves,

return the average number of years that they've spent living in the same house.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/135%20Moving%20House.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/135 Moving House.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given a person's age and the number of times they've moved house as moves,
//return the average number of years that they've spent living in the same house.
function yearsInOneHouse(age, moves) {
    return Math.round(age / (moves + 1));
}
import { assertEquals } from '../testHelper.js';
assertEquals(yearsInOneHouse(30, 1), 15)
assertEquals(yearsInOneHouse(15, 2), 5)
assertEquals(yearsInOneHouse(80, 0), 80)
assertEquals(yearsInOneHouse(23, 2), 8)
assertEquals(yearsInOneHouse(31, 2), 10)
assertEquals(yearsInOneHouse(1, 0), 1)
~~~
