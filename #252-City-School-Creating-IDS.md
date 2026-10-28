# 252 City School Creating IDS

Create a function that will return a four-character ID using the person's first name and last name.

The first character will be the first letter of the first name but in lowercase.

The next three characters will be the first three characters of the last name,

but the first letter will be capitalized and the other two will be in lower case.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/252%20City%20School%20Creating%20IDS.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/252 City School Creating IDS.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that will return a four-character ID using the person's first name and last name.
//The first character will be the first letter of the first name but in lowercase.
//The next three characters will be the first three characters of the last name,
//but the first letter will be capitalized and the other two will be in lower case.
function createID(firstname, lastname) {
    return firstname[0].toLowerCase() + lastname[0].toUpperCase() + lastname.slice(1, 3).toLowerCase();
}
import { assertEquals } from '../testHelper.js';
assertEquals(createID("mary", "smith"), "mSmi", "all lower case")
assertEquals(createID("S", "WORKING"), "sWor", "all upper case")
assertEquals(createID("joHN", "wAShington"), "jWas", "mixed case")
~~~
