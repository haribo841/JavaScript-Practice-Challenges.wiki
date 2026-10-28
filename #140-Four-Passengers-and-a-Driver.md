# 140 Four Passengers and a Driver

A typical car can hold four passengers and one driver, allowing five people to travel around.

Given n number of people, return how many cars are needed to seat everyone comfortably.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/140%20Four%20Passengers%20and%20a%20Driver.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/140 Four Passengers and a Driver.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//A typical car can hold four passengers and one driver, allowing five people to travel around.
//Given n number of people, return how many cars are needed to seat everyone comfortably.
function carsNeeded(n) {
    return Math.ceil(n / 5);
}
import { assertEquals } from '../testHelper.js';
assertEquals(carsNeeded(0), 0)
assertEquals(carsNeeded(1), 1)
assertEquals(carsNeeded(4), 1)
assertEquals(carsNeeded(5), 1)
assertEquals(carsNeeded(6), 2)
assertEquals(carsNeeded(18), 4)
~~~
