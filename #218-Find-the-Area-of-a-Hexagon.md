# 218 Find the Area of a Hexagon

Given the side length x find the area of a hexagon.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/218%20Find%20the%20Area%20of%20a%20Hexagon.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/218 Find the Area of a Hexagon.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given the side length x find the area of a hexagon.
function areaOfHexagon(x) {
    if (x <= 0) return null;

    const area = (3 * Math.sqrt(3) * x * x) / 2;
    return Math.round(area * 10) / 10;
}
import { assertEquals } from '../testHelper.js';
assertEquals(areaOfHexagon(1), 2.6)
assertEquals(areaOfHexagon(2), 10.4)
assertEquals(areaOfHexagon(3), 23.4)
assertEquals(areaOfHexagon(4), 41.6)
assertEquals(areaOfHexagon(5), 65)
assertEquals(areaOfHexagon(0), null)
assertEquals(areaOfHexagon(-1), null)
~~~
