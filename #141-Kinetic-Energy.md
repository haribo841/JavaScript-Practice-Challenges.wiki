# 141 Kinetic Energy

Return the Kinetic Energy in Joules, given the mass and velocity.

For the purposes of this challenge, round answers to the nearest integer.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/141%20Kinetic%20Energy.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/141 Kinetic Energy.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Return the Kinetic Energy in Joules, given the mass and velocity.
//For the purposes of this challenge, round answers to the nearest integer.
function kineticEnergy(m, v) {
    return Math.round(0.5 * m * v * v);
}
import { assertEquals } from '../testHelper.js';
assertEquals(kineticEnergy(60, 3), 270)
assertEquals(kineticEnergy(45, 10), 2250)
assertEquals(kineticEnergy(63.5, 7.35), 1715)
assertEquals(kineticEnergy(0, 7.35), 0)
assertEquals(kineticEnergy(88.4, 0), 0)
assertEquals(kineticEnergy(3.333, 5.4), 49)
~~~
