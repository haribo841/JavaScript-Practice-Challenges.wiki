# 121 Movie Theatre Admittance

Write a function that checks whether a person can watch an MA15 + rated movie.

One of the following two conditions is required for admittance:

The person is at least 15 years old.

They have parental supervision.

The function accepts two parameters, age and isSupervised.

Return a boolean.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/121%20Movie%20Theatre%20Admittance.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/121 Movie Theatre Admittance.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that checks whether a person can watch an MA15 + rated movie.
//One of the following two conditions is required for admittance:
//The person is at least 15 years old.
//They have parental supervision.
//The function accepts two parameters, age and isSupervised.
//Return a boolean.
function acceptIntoMovie(age, isSupervised) {
    return age >= 15 || isSupervised;
}
import { assertEquals } from '../testHelper.js';
assertEquals(acceptIntoMovie(14, true), true)
assertEquals(acceptIntoMovie(15, true), true)
assertEquals(acceptIntoMovie(16, true), true)
assertEquals(acceptIntoMovie(14, false), false)
assertEquals(acceptIntoMovie(15, false), true)
assertEquals(acceptIntoMovie(16, false), true)
assertEquals(acceptIntoMovie(14.99999, true), true)
assertEquals(acceptIntoMovie(14.99999, false), false)
~~~
