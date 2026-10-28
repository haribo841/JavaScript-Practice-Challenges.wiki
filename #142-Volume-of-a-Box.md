# 142 Volume of a Box

Create a function that takes an object argument sizes (contains width, length, height keys) and returns the volume of the box.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/142%20Volume%20of%20a%20Box.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/142 Volume of a Box.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an object argument sizes (contains width, length, height keys) and returns the volume of the box.
function volumeOfBox(sizes) {
    return sizes.width * sizes.length * sizes.height;
}
import { assertEquals } from '../testHelper.js';
assertEquals(volumeOfBox({ width: 11, length: 1, height: 2 }), 22)
assertEquals(volumeOfBox({ width: 1, length: 5, height: 3 }), 15)
assertEquals(volumeOfBox({ width: 2, length: 1, height: 1 }), 2)
assertEquals(volumeOfBox({ width: 2, length: 6, height: 5 }), 60)
assertEquals(volumeOfBox({ width: 2, length: 5, height: 3 }), 30)
assertEquals(volumeOfBox({ width: 2, length: 5, height: 1 }), 10)
~~~
