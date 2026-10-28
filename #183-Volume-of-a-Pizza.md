# 183 Volume of a Pizza

Tom is a very methodic guy that loves geometry and pizza:

he loves them so much that, before eating a pizza, he calculates its radius and its height.

Now, he wants to know from you the total volume of pizza that he swallowed!

You are given the two parameters that Tom measured:

radius

height

He tells you that if you multiply the height by the square of the radius and multiply the result for the mathematical constant π(Pi),

you will obtain the total volume of the pizza.

Implement a function that returns the volume of the pizza as a whole number, rounding it to the nearest integer

(and rounding up for numbers with .5 as decimal part).

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/183%20Volume%20of%20a%20Pizza.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/183 Volume of a Pizza.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Tom is a very methodic guy that loves geometry and pizza:
//he loves them so much that, before eating a pizza, he calculates its radius and its height.
//Now, he wants to know from you the total volume of pizza that he swallowed!
//You are given the two parameters that Tom measured:
//radius
//height
//He tells you that if you multiply the height by the square of the radius and multiply the result for the mathematical constant π(Pi),
//you will obtain the total volume of the pizza.
//Implement a function that returns the volume of the pizza as a whole number, rounding it to the nearest integer
//(and rounding up for numbers with .5 as decimal part).
function volPizza(radius, height) {
    return Math.round(Math.PI * Math.pow(radius, 2) * height)
}
import { assertEquals } from '../testHelper.js';
assertEquals(volPizza(1, 1), 3, "Example #1")
assertEquals(volPizza(7, 2), 308, "Example #2")
assertEquals(volPizza(10, 2.5), 785, "Example #3")
assertEquals(volPizza(15, 1.3), 919)
assertEquals(volPizza(20, 1), 1257)
assertEquals(volPizza(13, 2), 1062)
~~~
