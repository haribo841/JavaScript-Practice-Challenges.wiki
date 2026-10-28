# 149 Luke, I Am Your

Luke Skywalker has family and friends.
Help him remind them who is who.Given a string with a name, return the relation of that person to Luke.
Test.assertEquals(relationToLuke("Darth Vader"), "Luke, I am your father.")
Test.assertEquals(relationToLuke("Leia"), "Luke, I am your sister.")
Test.assertEquals(relationToLuke("Han"), "Luke, I am your brother in law.")
Test.assertEquals(relationToLuke("R2D2"), "Luke, I am your droid.")

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/149%20Luke%2C%20I%20Am%20Your.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/149 Luke, I Am Your.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
/*Luke Skywalker has family and friends.
Help him remind them who is who.Given a string with a name, return the relation of that person to Luke.
Test.assertEquals(relationToLuke("Darth Vader"), "Luke, I am your father.")
Test.assertEquals(relationToLuke("Leia"), "Luke, I am your sister.")
Test.assertEquals(relationToLuke("Han"), "Luke, I am your brother in law.")
Test.assertEquals(relationToLuke("R2D2"), "Luke, I am your droid.")*/
function relationToLuke(name) {
     switch (name) {
         case "Darth Vader":
             return "Luke, I am your father.";
         case "Leia":
             return "Luke, I am your sister.";
         case "Han":
             return "Luke, I am your brother in law.";
         default:
             return "Luke, I am your droid.";
    };
}
import { assertEquals } from '../testHelper.js';
assertEquals(relationToLuke("Darth Vader"), "Luke, I am your father.")
assertEquals(relationToLuke("Leia"), "Luke, I am your sister.")
assertEquals(relationToLuke("Han"), "Luke, I am your brother in law.")
assertEquals(relationToLuke("R2D2"), "Luke, I am your droid.")
~~~
