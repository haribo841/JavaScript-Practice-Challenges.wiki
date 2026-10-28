# 280 Random Integer Generator

The challenge is simple. Return a random integer N such that a <= N <= b.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/280%20Random%20Integer%20Generator.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/280 Random Integer Generator.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//The challenge is simple. Return a random integer N such that a <= N <= b.
import { randomInt as cryptoRandomInt } from 'node:crypto';

function randomInt(a, b) {
    return cryptoRandomInt(a, b + 1);
}
import { assertEquals } from '../testHelper.js';
const range = (start, stop, step = 1) =>
    new Array(Math.ceil((stop - start) / step))
        .fill(start)
        .map((x, y) => x + y * step);

assertEquals(Number.isInteger(randomInt(1, 5)), true, 'Return value must be an integer')
assertEquals(range(1, 4).includes(randomInt(1, 3)), true, 'Your function should return a value N such that a <= N <= b')
assertEquals(range(3, 6).includes(randomInt(3, 5)), true, 'Your function should return a value N such that a <= N <= b')
assertEquals(range(1, 11).includes(randomInt(1, 10)), true, 'Your function should return a value N such that a <= N <= b')
assertEquals(range(20, 31).includes(randomInt(20, 30)), true, 'Your function should return a value N such that a <= N <= b')
assertEquals(range(50, 101).includes(randomInt(50, 100)), true, 'Your function should return a value N such that a <= N <= b')
assertEquals(randomInt(5, 5), 5, 'Your function should return a value N such that a <= N <= b')
assertEquals(
    new Array(100).fill(null).every(() => {
        const value = randomInt(1, 100000);
        return Number.isInteger(value) && value >= 1 && value <= 100000;
    }),
    true,
    'Every generated value must be an integer within the requested range.'
)
~~~
