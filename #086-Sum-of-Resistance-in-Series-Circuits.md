# 086 Sum of Resistance in Series Circuits

Create a function that takes an array of values resistance that are connected in series, and calculates the total resistance of the circuit in ohms.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/086%20Sum%20of%20Resistance%20in%20Series%20Circuits.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/086 Sum of Resistance in Series Circuits.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array of values resistance that are connected in series, and calculates the total resistance of the circuit in ohms.
function seriesResistance(arr) {
    const total = Number(arr.reduce((a, b) => a + b, 0).toFixed(10));
    return total + (total <= 1 ? " ohm" : " ohms");
}
import { assertEquals } from '../testHelper.js';
assertEquals(seriesResistance([1, 5, 6, 3]), "15 ohms")
assertEquals(seriesResistance([0.2, 0.3, 0.4]), "0.9 ohm")
assertEquals(seriesResistance([10, 12, 1, 10]), "33 ohms")
assertEquals(seriesResistance([10, 13, 3.8, 20, 10]), "56.8 ohms")
assertEquals(seriesResistance([0.5, 0.5]), "1 ohm")
assertEquals(seriesResistance([16, 30, 22.8, 4]), "72.8 ohms")
assertEquals(seriesResistance([20, 15, 32.5, 2]), "69.5 ohms")
assertEquals(seriesResistance([52, 22, 20, 30]), "124 ohms")
assertEquals(seriesResistance([10, 12, 32, 4.9, 5, 6, 71]), "140.9 ohms")
~~~
