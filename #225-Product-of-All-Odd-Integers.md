# 225 Product of All Odd Integers

Create a function that returns the product of all odd integers in an array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/225%20Product%20of%20All%20Odd%20Integers.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/225 Product of All Odd Integers.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns the product of all odd integers in an array.
function oddProduct(arr) {
    return arr.filter(x => x % 2 !== 0).reduce((product, x) => product * x, 1);
}
import { assertEquals } from '../testHelper.js';
assertEquals(oddProduct([3, 4, 1, 1, 5]), 15)
assertEquals(oddProduct([5, 5, 8, 2, 4, 32]), 25)
assertEquals(oddProduct([1, 2, 1, 2, 1, 2, 1, 2]), 1)
assertEquals(oddProduct([0, 0, 0, 1]), 1)
assertEquals(oddProduct([1, 2, 2, 5, 2, 0]), 5)
~~~
