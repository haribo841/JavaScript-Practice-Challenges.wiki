# 265 Return Sole Element in a Set

Given a set containing an element, return the sole element.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/265%20Return%20Sole%20Element%20in%20a%20Set.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/265 Return Sole Element in a Set.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given a set containing an element, return the sole element.
function elementSet(s) {
        return s.values().next().value;
}
import { assertEquals } from '../testHelper.js';
const first = new Set();
first.add(1);
assertEquals(elementSet(first), 1)

const second = new Set();
second.add("apple");
assertEquals(elementSet(second), "apple")

const third = new Set();
third.add(false);
assertEquals(elementSet(third), false)
~~~
