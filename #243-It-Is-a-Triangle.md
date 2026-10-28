# 243 It Is a Triangle

Create a function that takes three numbers as arguments and returns true if it's a triangle and false if not.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/243%20It%20Is%20a%20Triangle.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/243 It Is a Triangle.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes three numbers as arguments and returns true if it's a triangle and false if not.
function isTriangle(a, b, c) {
        return a + b > c && a + c > b && b + c > a;
}
import { assertEquals } from '../testHelper.js';
assertEquals(isTriangle(4, 5, 6), true)
assertEquals(isTriangle(3, 4, 6), true)
assertEquals(isTriangle(2, 5, 7), false)
assertEquals(isTriangle(2, 5, 9), false)
assertEquals(isTriangle(2, 9, 5), false)
assertEquals(isTriangle(9, 2, 5), false)
assertEquals(isTriangle(11, 12, 20), true)
assertEquals(isTriangle(14, 3, 12), true)
assertEquals(isTriangle(23, 4, 28), false)
assertEquals(isTriangle(21, 4, 25), false)
~~~
