# 226 Matchstick Houses

Create a function that takes a number (step) as an argument and returns the number of matchsticks in that step.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/226%20Matchstick%20Houses.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/226 Matchstick Houses.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a number (step) as an argument and returns the number of matchsticks in that step.
function matchHouses(step) {
    return step === 0 ? 0 : 6 + (step - 1) * 5;
}
import { assertEquals } from '../testHelper.js';
assertEquals(matchHouses(1), 6)
assertEquals(matchHouses(0), 0)
assertEquals(matchHouses(17), 86)
assertEquals(matchHouses(36), 181)
assertEquals(matchHouses(15), 76)
assertEquals(matchHouses(99), 496)
assertEquals(matchHouses(3), 16)
assertEquals(matchHouses(87), 436)
~~~
