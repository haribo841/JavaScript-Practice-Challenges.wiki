# 229 Spelling it Out

Create a function which takes in a word and spells it out, by consecutively adding letters until the full word is completed.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/229%20Spelling%20it%20Out.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/229 Spelling it Out.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function which takes in a word and spells it out, by consecutively adding letters until the full word is completed.
function spelling(str) {
    return str.split('').map((x, i) => str.slice(0, i + 1))
}
import { assertEquals } from '../testHelper.js';
assertEquals(spelling("bee"), ['b', 'be', 'bee'])
assertEquals(spelling("cake"), ['c', 'ca', 'cak', 'cake'])
assertEquals(spelling("happy"), ['h', 'ha', 'hap', 'happ', 'happy'])
assertEquals(spelling("eagerly"), ['e', 'ea', 'eag', 'eage', 'eager', 'eagerl', 'eagerly'])
assertEquals(spelling("believe"), ['b', 'be', 'bel', 'beli', 'belie', 'believ', 'believe'])
~~~
