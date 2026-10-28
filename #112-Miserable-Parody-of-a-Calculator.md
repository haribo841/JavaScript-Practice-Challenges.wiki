# 112 Miserable Parody of a Calculator

Create a function that will handle simple math expressions.

The input is an expression in the form of a string.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/112%20Miserable%20Parody%20of%20a%20Calculator.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/112 Miserable Parody of a Calculator.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that will handle simple math expressions.
//The input is an expression in the form of a string.
import { evaluateArithmeticExpression } from '../lib/evaluateArithmeticExpression.js';
import { assertEquals, assertThrows } from '../testHelper.js';

function calculator(str) {
    return evaluateArithmeticExpression(str);
}
assertEquals(calculator("23+4"), 27)
assertEquals(calculator("45-15"), 30)
assertEquals(calculator("13+2-5*2"), 5)
assertEquals(calculator("49/7*2-3"), 11)
assertEquals(calculator("2+2*2"), 6)
assertEquals(calculator("5/2"), 2.5)
assertEquals(calculator("-34/4"), -8.5)
assertEquals(calculator("0+43-0+56*0"), 43)
assertEquals(calculator("-14*2-37-0"), -65)
assertEquals(calculator("0*0"), 0)
assertEquals(calculator("4+2+3-5*2-8/4-12-0+3-14"), -26)
assertEquals(calculator("9/2+9/4"), 6.75)
assertEquals(calculator("56*27*18*12/2*0"), 0)
assertEquals(calculator("34/4*0*45*7"), 0)
assertThrows(() => calculator("1; globalThis.compromised = true"), SyntaxError)
assertThrows(() => calculator("process.exit()"), SyntaxError)
~~~
