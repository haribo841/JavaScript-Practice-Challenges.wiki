# 211 How Many D's Are There

Create a function that counts how many D's are in a sentence.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/211%20How%20Many%20D's%20Are%20There.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/211 How Many D's Are There.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that counts how many D's are in a sentence.
function countDs(sentence) {
    return sentence.split('').filter(char => char.toLowerCase() === 'd').length;
}
import { assertEquals } from '../testHelper.js';
assertEquals(countDs("My friend Dylan got distracted at school"), 4)
assertEquals(countDs("Debris was scattered all over the place."), 2)
assertEquals(countDs("The rodents hibernated in their den."), 3)
~~~
