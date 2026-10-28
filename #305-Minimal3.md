# 305 Minimal3

Write a function that returns the boolean true if the given number is zero,

the string "positive" if the number is greater than zero or the string "negative" if it's smaller than zero.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/305%20Minimal3.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/305 Minimal3.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that returns the boolean true if the given number is zero,
//the string "positive" if the number is greater than zero or the string "negative" if it's smaller than zero.
function equilibrium(x) {
    if (x > 0) return "positive";
    if (x < 0) return "negative";
    return true;
}
import { assertEquals } from '../testHelper.js';
const equilibriumCases = [
    [0.000, true],
    [0, true],
    [3, "positive"],
    [66, "positive"],
    [5425, "positive"],
    [1111.1, "positive"],
    [0.0001, "positive"],
    [-3, "negative"],
    [-66, "negative"],
    [-5425, "negative"],
    [-1111.1, "negative"],
    [-0.0001, "negative"]
];

for (const [input, expected] of equilibriumCases) {
    assertEquals(equilibrium(input), expected)
}
~~~
