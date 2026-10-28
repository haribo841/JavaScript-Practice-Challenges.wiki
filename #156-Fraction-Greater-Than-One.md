# 156 Fraction Greater Than One

Given a fraction as a string, return whether or not it is greater than 1 when evaluated.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/156%20Fraction%20Greater%20Than%20One.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/156 Fraction Greater Than One.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given a fraction as a string, return whether or not it is greater than 1 when evaluated.
function greaterThanOne(frac) {
    const [numerator, denominator] = frac.split('/').map(Number);
    return numerator / denominator > 1;
}
import { assertEquals } from '../testHelper.js';
assertEquals(greaterThanOne("1/2"), false)
assertEquals(greaterThanOne("7/4"), true)
assertEquals(greaterThanOne("10/10"), false)
assertEquals(greaterThanOne("12/30"), false)
assertEquals(greaterThanOne("28/3"), true)
assertEquals(greaterThanOne("35/31"), true)
assertEquals(greaterThanOne("11/27"), false)
assertEquals(greaterThanOne("42/32"), true)
assertEquals(greaterThanOne("34/15"), true)
assertEquals(greaterThanOne("16/16"), false)
assertEquals(greaterThanOne("38/41"), false)
assertEquals(greaterThanOne("45/43"), true)
assertEquals(greaterThanOne("13/38"), false)
assertEquals(greaterThanOne("43/2"), true)
assertEquals(greaterThanOne("16/31"), false)
assertEquals(greaterThanOne("41/15"), true)
assertEquals(greaterThanOne("2/38"), false)
assertEquals(greaterThanOne("37/21"), true)
~~~
