# 277 Count the Capital Letters

Given a string of letters, how many capital letters are there?

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/277%20Count%20the%20Capital%20Letters.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/277 Count the Capital Letters.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given a string of letters, how many capital letters are there?
function capitalLetters(str) {
    return str.split("").filter(x => x.toUpperCase() === x).length
}
import { assertEquals } from '../testHelper.js';
assertEquals(capitalLetters("hvbHKuFxMORMuBYRsgNF"), 12)
assertEquals(capitalLetters("nrrvrXlmfwjwlbcjwrzt"), 1)
assertEquals(capitalLetters("VdefGMkIeTUipnLhnIfe"), 8)
assertEquals(capitalLetters("ShwvYyeQdGsJYRBhoihI"), 9)
assertEquals(capitalLetters("ykEblUluPthiCMhxQFlz"), 7)
assertEquals(capitalLetters("NCdLUzNdihwUumkqfJqN"), 8)
assertEquals(capitalLetters("sdbMinvzxxulkzyzhfWe"), 2)
assertEquals(capitalLetters("NEcLjmRMJEXwnBkiPpCO"), 12)
assertEquals(capitalLetters("KVFifdDbnuWdkDdmDAkO"), 9)
assertEquals(capitalLetters("pkgUmnquvzIueBlLbtYu"), 5)
assertEquals(capitalLetters("xbbpykGhycjVEvCdaMew"), 5)
assertEquals(capitalLetters("YVgbDlgZDDaGkOymseSP"), 10)
assertEquals(capitalLetters("miuyhtTofqSuoCrgyhtc"), 3)
assertEquals(capitalLetters("YYoNuXdYJhHIPFZZndya"), 12)
assertEquals(capitalLetters("LRuGZepMZYIwQWXJpoTB"), 14)
assertEquals(capitalLetters("gmEosHVTLNEsYOFLCrRR"), 14)
assertEquals(capitalLetters("dPiadMjurjCjrgYbceuK"), 5)
assertEquals(capitalLetters("PQgSxLADOswVPWoDBgCD"), 14)
assertEquals(capitalLetters("odoaxlnmuyixnpthidus"), 0)
assertEquals(capitalLetters("XcqykqdmvtuMynFhnayf"), 3)
~~~
