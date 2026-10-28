# 251 WordCharWord

Create a function that will put the first argument, a character, between every word in the second argument, a string.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/251%20WordCharWord.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/251 WordCharWord.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that will put the first argument, a character, between every word in the second argument, a string.
function add(char, str) {
        return str.split(" ").join(char);
}
import { assertEquals } from '../testHelper.js';
assertEquals(add("#", "hello world"), "hello#world")
assertEquals(add("R", "javascript is fun"), "javascriptRisRfun")
assertEquals(add("*", "use .join() for this challenge"), "use*.join()*for*this*challenge")
assertEquals(add("#", " "), "#")
~~~
