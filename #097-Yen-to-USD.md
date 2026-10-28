# 097 Yen to USD

Create a function that can turn JPY (Japanese yen) to USD (American dollar).

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/097%20Yen%20to%20USD.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/097 Yen to USD.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that can turn JPY (Japanese yen) to USD (American dollar).
function yenToUsd(yen) {
    return Number((yen / 107.5).toFixed(2))
}
import { assertEquals } from '../testHelper.js';
assertEquals(yenToUsd(1), 0.01)
assertEquals(yenToUsd(500), 4.65)
assertEquals(yenToUsd(649), 6.04)
assertEquals(yenToUsd(1000), 9.3)
~~~
