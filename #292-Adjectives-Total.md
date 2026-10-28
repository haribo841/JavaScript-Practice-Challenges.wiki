# 292 Adjectives Total

You call your spouse in anger and a "little" argument takes place.

Count the total amount of insults used.

Given an object of insults, return the total amount of insults used.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/292%20Adjectives%20Total.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/292 Adjectives Total.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//You call your spouse in anger and a "little" argument takes place.
//Count the total amount of insults used.
//Given an object of insults, return the total amount of insults used.
function totalAmountAdjectives(obj) {
    return Object.keys(obj).length
}
import { assertEquals } from '../testHelper.js';
const obj = { a: "moron" }
const obj2 = { a: "moron", b: "scumbag", c: "moron", d: "dirtbag" }
const obj3 = { b: "scumbag", c: "moron", d: "dirtbag" }
const dynamic = {}
const expectedCount = 10;
for (let index = 0; index < expectedCount; index++) dynamic[index] = ".";

assertEquals(totalAmountAdjectives(obj), 1)
assertEquals(totalAmountAdjectives(obj2), 4)
assertEquals(totalAmountAdjectives(obj3), 3)
assertEquals(totalAmountAdjectives(dynamic), expectedCount)
~~~
