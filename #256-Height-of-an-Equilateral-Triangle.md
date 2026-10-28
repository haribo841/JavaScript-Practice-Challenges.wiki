# 256 Height of an Equilateral Triangle

Create a function that takes the length of the side of an equilateral triangle in centimeters and returns the height of the triangle in millimeters.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/256%20Height%20of%20an%20Equilateral%20Triangle.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/256 Height of an Equilateral Triangle.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes the length of the side of an equilateral triangle in centimeters and returns the height of the triangle in millimeters.
function height(side) {
    return (side * Math.sqrt(3) / 2 * 10).toFixed(1) + " mm"
}
import { assertEquals } from '../testHelper.js';
assertEquals(height(2), "17.3 mm")
assertEquals(height(5), "43.3 mm")
assertEquals(height(6.2), "53.7 mm")
assertEquals(height(8.7), "75.3 mm")
assertEquals(height(10), "86.6 mm")
assertEquals(height(13), "112.6 mm")
assertEquals(height(18.5), "160.2 mm")
~~~
