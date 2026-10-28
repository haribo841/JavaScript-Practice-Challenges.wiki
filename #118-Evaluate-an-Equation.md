# 118 Evaluate an Equation

Create a function that evaluates an equation.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/118%20Evaluate%20an%20Equation.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/118 Evaluate an Equation.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that evaluates an equation.
import { evaluateArithmeticExpression } from '../lib/evaluateArithmeticExpression.js';
import { assertEquals, assertThrows } from '../testHelper.js';

function eq(evaluate) {
    return evaluateArithmeticExpression(evaluate);
}
assertEquals(eq("1+2"), 3)
assertEquals(eq("6/(9-7)"), 3)
assertEquals(eq("3+2-4"), 1)
assertEquals(eq("3*4+1"), 13)
assertEquals(eq("5*8-4*9"), 4)
assertEquals(eq("3**7"), 2187)
assertEquals(eq("(6**3)+3"), 219)
assertThrows(() => eq("globalThis.process"), SyntaxError)
assertThrows(() => eq("constructor.constructor('return process')()"), SyntaxError)
~~~
