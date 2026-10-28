# 081 OnOff Switches

Create a function that returns how many possible arrangements can come from a certain number of switches (on / off).

In other words, for a given number of switches, how many different patterns of on and off can we have ?

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/081%20OnOff%20Switches.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/081 OnOff Switches.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns how many possible arrangements can come from a certain number of switches (on / off).
//In other words, for a given number of switches, how many different patterns of on and off can we have ?
function posCom(num) {
    return Math.pow(2, num);
}
import { assertEquals } from '../testHelper.js';
assertEquals(posCom(5), 32)
assertEquals(posCom(4), 16)
assertEquals(posCom(3), 8)
assertEquals(posCom(2), 4)
assertEquals(posCom(1), 2)
assertEquals(posCom(6), 64)
assertEquals(posCom(7), 128)
assertEquals(posCom(8), 256)
assertEquals(posCom(9), 512)
assertEquals(posCom(10), 1024)
assertEquals(posCom(25), 33554432)
~~~
