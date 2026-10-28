# 242 Taxi Journey

A taxi journey costs $3 for the first kilometer travelled. However, all kilometers travelled after that will cost $2 each.

Create a function which returns the distance that the taxi must've travelled, given the cost as a parameter.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/242%20Taxi%20Journey.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/242 Taxi Journey.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//A taxi journey costs $3 for the first kilometer travelled. However, all kilometers travelled after that will cost $2 each.
//Create a function which returns the distance that the taxi must've travelled, given the cost as a parameter.
function journeyDistance(num) {
    return (num < 3 ? 0 : (Math.ceil((num - 3) / 2)) + 1);
}
import { assertEquals } from '../testHelper.js';
assertEquals(journeyDistance(0), 0)
assertEquals(journeyDistance(3), 1)
assertEquals(journeyDistance(5), 2)
assertEquals(journeyDistance(9), 4)
assertEquals(journeyDistance(15), 7)
assertEquals(journeyDistance(99), 49)
assertEquals(journeyDistance(11037), 5518)
~~~
