# 176 Invert Colors

Create a function that inverts the rgb values of a given tuple.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/176%20Invert%20Colors.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/176 Invert Colors.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that inverts the rgb values of a given tuple.
function colorInvert(rgb) {
    return rgb.map(value => 255 - value);
}
import { assertEquals } from '../testHelper.js';
assertEquals(colorInvert([165, 170, 119]), [90, 85, 136])
assertEquals(colorInvert([165, 170, 136]), [90, 85, 119])
assertEquals(colorInvert([165, 170, 153]), [90, 85, 102])
assertEquals(colorInvert([165, 170, 170]), [90, 85, 85])
assertEquals(colorInvert([165, 170, 187]), [90, 85, 68])
assertEquals(colorInvert([165, 170, 204]), [90, 85, 51])
assertEquals(colorInvert([165, 170, 221]), [90, 85, 34])
assertEquals(colorInvert([165, 170, 238]), [90, 85, 17])
assertEquals(colorInvert([165, 180, 0]), [90, 75, 255])
assertEquals(colorInvert([165, 180, 17]), [90, 75, 238])
assertEquals(colorInvert([165, 180, 34]), [90, 75, 221])
assertEquals(colorInvert([165, 180, 51]), [90, 75, 204])
assertEquals(colorInvert([165, 180, 68]), [90, 75, 187])
assertEquals(colorInvert([165, 180, 85]), [90, 75, 170])
assertEquals(colorInvert([165, 180, 102]), [90, 75, 153])
assertEquals(colorInvert([0, 0, 0]), [255, 255, 255])
assertEquals(colorInvert([0, 0, 17]), [255, 255, 238])
assertEquals(colorInvert([0, 0, 34]), [255, 255, 221])
assertEquals(colorInvert([0, 0, 51]), [255, 255, 204])
assertEquals(colorInvert([0, 0, 68]), [255, 255, 187])
assertEquals(colorInvert([240, 250, 153]), [15, 5, 102])
assertEquals(colorInvert([240, 250, 170]), [15, 5, 85])
assertEquals(colorInvert([240, 250, 187]), [15, 5, 68])
assertEquals(colorInvert([240, 250, 204]), [15, 5, 51])
assertEquals(colorInvert([240, 250, 221]), [15, 5, 34])
assertEquals(colorInvert([240, 250, 238]), [15, 5, 17])
assertEquals(colorInvert([255, 255, 255]), [0, 0, 0])
assertEquals(colorInvert([240, 180, 136]), [15, 75, 119])
assertEquals(colorInvert([240, 180, 153]), [15, 75, 102])
assertEquals(colorInvert([240, 180, 170]), [15, 75, 85])
assertEquals(colorInvert([240, 180, 187]), [15, 75, 68])
assertEquals(colorInvert([240, 180, 204]), [15, 75, 51])
assertEquals(colorInvert([240, 180, 221]), [15, 75, 34])
assertEquals(colorInvert([240, 180, 238]), [15, 75, 17])
assertEquals(colorInvert([240, 190, 0]), [15, 65, 255])
assertEquals(colorInvert([240, 190, 17]), [15, 65, 238])
assertEquals(colorInvert([240, 190, 34]), [15, 65, 221])
assertEquals(colorInvert([240, 190, 51]), [15, 65, 204])
assertEquals(colorInvert([240, 190, 68]), [15, 65, 187])
assertEquals(colorInvert([240, 190, 85]), [15, 65, 170])
assertEquals(colorInvert([240, 190, 102]), [15, 65, 153])
assertEquals(colorInvert([240, 190, 119]), [15, 65, 136])
assertEquals(colorInvert([240, 190, 136]), [15, 65, 119])
assertEquals(colorInvert([240, 190, 153]), [15, 65, 102])
assertEquals(colorInvert([240, 190, 170]), [15, 65, 85])
assertEquals(colorInvert([240, 190, 187]), [15, 65, 68])
assertEquals(colorInvert([240, 190, 204]), [15, 65, 51])
assertEquals(colorInvert([240, 190, 221]), [15, 65, 34])
assertEquals(colorInvert([240, 190, 238]), [15, 65, 17])
assertEquals(colorInvert([240, 200, 0]), [15, 55, 255])
assertEquals(colorInvert([240, 200, 17]), [15, 55, 238])
assertEquals(colorInvert([240, 200, 34]), [15, 55, 221])
assertEquals(colorInvert([240, 200, 51]), [15, 55, 204])
assertEquals(colorInvert([240, 200, 68]), [15, 55, 187])
assertEquals(colorInvert([240, 200, 85]), [15, 55, 170])
assertEquals(colorInvert([240, 200, 102]), [15, 55, 153])
assertEquals(colorInvert([240, 200, 119]), [15, 55, 136])
assertEquals(colorInvert([240, 200, 136]), [15, 55, 119])
assertEquals(colorInvert([240, 200, 153]), [15, 55, 102])
assertEquals(colorInvert([240, 200, 170]), [15, 55, 85])
~~~
