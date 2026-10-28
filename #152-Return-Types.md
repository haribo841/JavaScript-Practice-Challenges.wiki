# 152 Return Types

Create a function that takes an array and returns the types of values (data types) in a new array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/152%20Return%20Types.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/152 Return Types.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array and returns the types of values (data types) in a new array.
function arrayValuesTypes(arr) {
    return arr.map(item => typeof item);
}
import { assertEquals } from '../testHelper.js';
assertEquals(arrayValuesTypes([1, 10]), ['number', 'number']);
assertEquals(arrayValuesTypes([["hello", 1], 10]), ['object', 'number']);
assertEquals(arrayValuesTypes(["shashwat", 10, 90]), ['string', 'number', 'number']);
assertEquals(arrayValuesTypes([[], true]), ['object', 'boolean']);
assertEquals(arrayValuesTypes([false, false, "true"]), ['boolean', 'boolean', "string"]);
assertEquals(arrayValuesTypes([1, 10]), ['number', 'number']);
assertEquals(arrayValuesTypes([undefined, null]), ['undefined', 'object']);
assertEquals(arrayValuesTypes([function () {}, 10]), ['function', 'number']);
~~~
