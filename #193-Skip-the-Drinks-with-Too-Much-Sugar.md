# 193 Skip the Drinks with Too Much Sugar

Write a function that takes an array of drinks and returns an array of only drinks with no sugar in them.

Drinks that contain sugar(in this challenge) are:

cola

fanta

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/193%20Skip%20the%20Drinks%20with%20Too%20Much%20Sugar.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/193 Skip the Drinks with Too Much Sugar.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that takes an array of drinks and returns an array of only drinks with no sugar in them.
//Drinks that contain sugar(in this challenge) are:
//cola
//fanta
function skipTooMuchSugarDrinks(drinks) {
    return drinks.filter(drink => drink !== "cola" && drink !== "fanta");
}
import { assertEquals } from '../testHelper.js';
assertEquals(skipTooMuchSugarDrinks(["cola", "fanta"]), [])
assertEquals(skipTooMuchSugarDrinks(["cola", "fanta", "water"]), ["water"], "")
assertEquals(skipTooMuchSugarDrinks(["cola"]), [], "")
assertEquals(skipTooMuchSugarDrinks([]), [], "")
assertEquals(skipTooMuchSugarDrinks(["lemonade", "beer", "fanta"]), ["lemonade", "beer"], "")
assertEquals(skipTooMuchSugarDrinks(["water", "cola"]), ["water"], "")
assertEquals(skipTooMuchSugarDrinks(["water", "tea"]), ["water", "tea"], "")
~~~
