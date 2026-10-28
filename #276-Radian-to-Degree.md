# 276 Radian to Degree

Create a function that takes an angle in radians and converts it into degrees.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/276%20Radian%20to%20Degree.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/276 Radian to Degree.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an angle in radians and converts it into degrees.
function toDegree(radian) {
    return Math.round(radian * (180 / Math.PI) * 100) / 100;
}
import { assertEquals } from '../testHelper.js';
assertEquals(toDegree(2 * Math.PI), 360)
assertEquals(toDegree(Math.PI), 180)
assertEquals(toDegree(Math.PI / 2), 90)
assertEquals(toDegree(Math.PI / 4), 45)
assertEquals(toDegree(Math.PI / 3), 60)
~~~
