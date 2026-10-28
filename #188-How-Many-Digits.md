# 188 How Many Digits

Given an integer n. Your task is to find how many digits this integer contains without using String or Array methods!

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/188%20How%20Many%20Digits.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/188 How Many Digits.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given an integer n. Your task is to find how many digits this integer contains without using String or Array methods!
function sumDigits(n) {
    let value = typeof n === "bigint" ? n : BigInt(n);
    if (value < 0n) value = -value;
    if (value === 0n) return 1;

    let digits = 0;
    while (value > 0n) {
        value /= 10n;
        digits += 1;
    }
    return digits;
}
import { assertEquals } from '../testHelper.js';
assertEquals(sumDigits(100), 3)
assertEquals(sumDigits(1000), 4)
assertEquals(sumDigits(12345), 5)
assertEquals(sumDigits(1000000000), 10)
assertEquals(sumDigits(145874589632), 12)
assertEquals(sumDigits(0), 1)
assertEquals(sumDigits(12345698745254856320n), 20)
assertEquals(sumDigits(123456789), 9)
assertEquals(sumDigits(1234569874525485632012345698745254856320n), 40)
assertEquals(sumDigits(1232458), 7)
~~~
