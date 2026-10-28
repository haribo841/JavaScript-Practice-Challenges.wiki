# 122 Radians to Degrees

Create a function that takes an angle in radians and returns the corresponding angle in degrees.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/122%20Radians%20to%20Degrees.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/122 Radians to Degrees.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an angle in radians and returns the corresponding angle in degrees.
function radiansToDegrees(rad) {
    return rad * (180 / Math.PI);
}
import { assertEquals } from '../testHelper.js';
assertEquals(radiansToDegrees(1), 57.29577951308232)
assertEquals(radiansToDegrees(5), 286.4788975654116)
assertEquals(radiansToDegrees(7), 401.07045659157626)
assertEquals(radiansToDegrees(100), 5729.5779513082325)
assertEquals(radiansToDegrees(180), 10313.240312354817)
~~~
