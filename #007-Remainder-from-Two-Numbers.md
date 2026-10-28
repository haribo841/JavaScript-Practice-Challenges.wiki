# 007 Remainder from Two Numbers

There is a single operator in C#, capable of providing the remainder of a division operation.
Two numbers are passed as parameters. The first parameter divided by the second parameter will
have a remainder, possibly zero. Return that value.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/007%20Remainder%20from%20Two%20Numbers.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/007 Remainder from Two Numbers.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
/*There is a single operator in C#, capable of providing the remainder of a division operation.
Two numbers are passed as parameters. The first parameter divided by the second parameter will
have a remainder, possibly zero. Return that value.*/
function remainder(x, y) {
    return x % y;
}
import * as Test from '../testHelper.js';
Test.assertEquals(remainder(7, 2), 1)
Test.assertEquals(remainder(3, 4), 3)
Test.assertEquals(remainder(-9, 45), -9)
Test.assertEquals(remainder(5, 5), 0)
~~~
