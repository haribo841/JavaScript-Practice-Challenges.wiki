# 020 Name Greeting!

Create a function that takes a name and returns a greeting in the form of a string.

Don't use a normal function, use an arrow function.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/020%20Name%20Greeting!.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/020 Name Greeting!.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a name and returns a greeting in the form of a string.
//Don't use a normal function, use an arrow function.
const helloName = name => `Hello ${name}!`;
import * as Test from '../testHelper.js';
Test.assertEquals(helloName("Gerald"), "Hello Gerald!")
Test.assertEquals(helloName("Fatima"), "Hello Fatima!")
Test.assertEquals(helloName("Ed"), "Hello Ed!")
Test.assertEquals(helloName("Tiffany"), "Hello Tiffany!")
~~~
