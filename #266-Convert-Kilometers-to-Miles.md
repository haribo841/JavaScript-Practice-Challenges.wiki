# 266 Convert Kilometers to Miles

In this challenge, you have to implement a function that returns the given distance kilometers converted into miles.

You have to round the result up to the fifth decimal digit.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/266%20Convert%20Kilometers%20to%20Miles.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/266 Convert Kilometers to Miles.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//In this challenge, you have to implement a function that returns the given distance kilometers converted into miles.
//You have to round the result up to the fifth decimal digit.
function kmtomiles(kilometers) {
    return Math.round(kilometers * 0.621371 * 100000) / 100000
}
import { assertEquals } from '../testHelper.js';
assertEquals(kmtomiles(2), 1.24274)
assertEquals(kmtomiles(6), 3.72823)
assertEquals(kmtomiles(8), 4.97097)
~~~
