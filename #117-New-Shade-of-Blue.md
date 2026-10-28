# 117 New Shade of Blue

I have a bucket containing an amount of navy blue paint and I'd like to paint as many walls as possible.
Create a function that returns the number of complete walls that I can paint, before I need to head to the shops to buy more.
n is the number of square meters I can paint.
w and h are the widths and heights of a single wall in meters.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/117%20New%20Shade%20of%20Blue.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/117 New Shade of Blue.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
/*I have a bucket containing an amount of navy blue paint and I'd like to paint as many walls as possible.
Create a function that returns the number of complete walls that I can paint, before I need to head to the shops to buy more.
n is the number of square meters I can paint.
w and h are the widths and heights of a single wall in meters.*/
function howManyWalls(n, w, h) {
    return Math.floor((n / (w * h)));
}
import { assertEquals } from '../testHelper.js';
assertEquals(howManyWalls(100, 4, 5), 5)
assertEquals(howManyWalls(10, 15, 12), 0)
assertEquals(howManyWalls(41, 3, 6), 2)
assertEquals(howManyWalls(50, 11, 5), 0)
assertEquals(howManyWalls(1, 1, 1), 1)
~~~
