# 098 Lowercase, Uppercase or Mixed

Create a function which returns "upper" if all the letters in a word are uppercase,

"lower" if lowercase and "mixed" for any mix of the two.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/098%20Lowercase%2C%20Uppercase%20or%20Mixed.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/098 Lowercase, Uppercase or Mixed.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function which returns "upper" if all the letters in a word are uppercase,
//"lower" if lowercase and "mixed" for any mix of the two.
function getCase(str) {
    if (str === str.toUpperCase()) return "upper";
    if (str === str.toLowerCase()) return "lower";
    return "mixed";
}
import { assertEquals } from '../testHelper.js';
assertEquals(getCase("whisper..."), "lower")
assertEquals(getCase("SHOUT!"), "upper")
assertEquals(getCase("Indoor Voice"), "mixed")
assertEquals(getCase("324324Indoor66453546Voice434"), "mixed")
assertEquals(getCase("!!!!SHOUT!!!!"), "upper")
assertEquals(getCase("......313whisper2131232..."), "lower")
~~~
