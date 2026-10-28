# 114 Lets Fuel Up

A vehicle needs 10 times the amount of fuel than the distance it travels.

However, it must always carry a minimum of 100 fuel before setting off.

Create a function which calculates the amount of fuel it needs, given the distance.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/114%20Lets%20Fuel%20Up.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/114 Lets Fuel Up.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//A vehicle needs 10 times the amount of fuel than the distance it travels.
//However, it must always carry a minimum of 100 fuel before setting off.
//Create a function which calculates the amount of fuel it needs, given the distance.
function calculateFuel(n) {
    return Math.max(100, n * 10);
}
import { assertEquals } from '../testHelper.js';
assertEquals(calculateFuel(15), 150)
assertEquals(calculateFuel(23), 230)
assertEquals(calculateFuel(10), 100)
assertEquals(calculateFuel(3), 100)
assertEquals(calculateFuel(23.5), 235)
assertEquals(calculateFuel(3.14), 100)
assertEquals(calculateFuel(9.99999), 100)
assertEquals(calculateFuel(822315322), 8223153220)
assertEquals(calculateFuel(12345.6789), 123456.789)
assertEquals(calculateFuel(31.41), 314.1)
~~~
