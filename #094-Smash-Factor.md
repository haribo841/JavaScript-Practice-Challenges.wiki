# 094 Smash Factor

Create a function that takes ball speed bs and club speed cs as arguments and returns the smash factor to the nearest hundredth.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/094%20Smash%20Factor.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/094 Smash Factor.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes ball speed bs and club speed cs as arguments and returns the smash factor to the nearest hundredth.
function smashFactor(bs, cs) {
    return Math.round((bs / cs) * 100) / 100;
}
import { assertEquals } from '../testHelper.js';
assertEquals(smashFactor(139.4, 93.8), 1.49)
assertEquals(smashFactor(181.2, 124.5), 1.46)
assertEquals(smashFactor(154.7, 104.3), 1.48)
~~~
