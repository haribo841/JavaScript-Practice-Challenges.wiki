# 173 Circle or Square

Given the radius of a circle and the area of a square,

return true if the circumference of the circle is greater than the square's perimeter and

false if the square's perimeter is greater than the circumference of the circle.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/173%20Circle%20or%20Square.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/173 Circle or Square.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given the radius of a circle and the area of a square,
//return true if the circumference of the circle is greater than the square's perimeter and
//false if the square's perimeter is greater than the circumference of the circle.
function circle_or_square(rad, area) {
    return (2 * Math.PI * rad) > (4 * Math.sqrt(area));
}
import { assertEquals } from '../testHelper.js';
assertEquals(circle_or_square(16, 625), true)
assertEquals(circle_or_square(8, 144), true)
assertEquals(circle_or_square(15, 400), true)
assertEquals(circle_or_square(5, 100), false)
assertEquals(circle_or_square(18, 900), false)
assertEquals(circle_or_square(1, 4), false)
~~~
