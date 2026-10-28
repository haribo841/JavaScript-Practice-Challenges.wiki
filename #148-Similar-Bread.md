# 148 Similar Bread

Given two arrays, which represent two sandwiches, return whether both sandwiches use the same type of bread.

The bread will always be found at the start and end of the array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/148%20Similar%20Bread.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/148 Similar Bread.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given two arrays, which represent two sandwiches, return whether both sandwiches use the same type of bread.
//The bread will always be found at the start and end of the array.
function hasSameBread(arr1, arr2) {
    return arr1[0] === arr2[0] && arr1[arr1.length - 1] === arr2[arr2.length - 1];
}
import { assertEquals } from '../testHelper.js';
assertEquals(hasSameBread(
    ["white bread", "lettuce", "white bread"],
    ["white bread", "tomato", "white bread"]
), true)

assertEquals(hasSameBread(
    ["brown bread", "chicken", "brown bread"],
    ["white bread", "chicken", "white bread"]
), false)

assertEquals(hasSameBread(
    ["toast", "cheese", "toast"],
    ["brown bread", "cheese", "toast"]
), false)

assertEquals(hasSameBread(
    ["white bread", "lettuce", "toast"],
    ["white bread", "tomato", "toast"]
), true)

assertEquals(hasSameBread(
    ["white bread", "lettuce", "toast"],
    ["brown bread", "tomato", "toast"]
), false)

assertEquals(hasSameBread(
    ["white bread", "lettuce", "brown bread"],
    ["brown bread", "tomato", "white bread"]
), false)

assertEquals(hasSameBread(
    ["white bread", "lettuce", "brown bread"],
    ["white bread", "tomato", "white bread"]
), false)
~~~
