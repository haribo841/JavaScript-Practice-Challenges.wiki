# 136 Triangle and Parallelogram Area Finder

Write a function that accepts base (decimal), height (decimal) and shape ("triangle", "parallelogram") as input and calculates the area of that shape.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/136%20Triangle%20and%20Parallelogram%20Area%20Finder.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/136 Triangle and Parallelogram Area Finder.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that accepts base (decimal), height (decimal) and shape ("triangle", "parallelogram") as input and calculates the area of that shape.
function areaShape(base, height, shape) {
    return shape === "triangle" ? +(base * height / 2).toFixed(3) : +(base * height).toFixed(3);
}
import { assertEquals } from '../testHelper.js';
assertEquals(areaShape(2, 3, "triangle"), 3)
assertEquals(areaShape(8, 6, "parallelogram"), 48)
assertEquals(areaShape(0, 1, "triangle"), 0)
assertEquals(areaShape(2.9, 1.3, "parallelogram"), 3.77)
assertEquals(areaShape(0.01, 5, "triangle"), 0.025)
~~~
