# 068 Singular or Plural

Create a function that takes in a word and determines whether or not it is plural.

A plural word is one that ends in "s".

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/068%20Singular%20or%20Plural.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/068 Singular or Plural.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes in a word and determines whether or not it is plural.
//A plural word is one that ends in "s".
function isPlural(word) {
    return word.endsWith('s');
}
import { assertEquals } from '../testHelper.js';
assertEquals(isPlural("dudes"), true)
assertEquals(isPlural("flowers"), true)
assertEquals(isPlural("checks"), true)
assertEquals(isPlural("varies"), true)
assertEquals(isPlural("efforts"), true)
assertEquals(isPlural("mood"), false)
assertEquals(isPlural("whiteboard"), false)
assertEquals(isPlural("cow"), false)
assertEquals(isPlural("word"), false)
assertEquals(isPlural("love"), false)
assertEquals(isPlural("silly"), false)
~~~
