# 084 Missing Third Angle

You are given 2 out of 3 angles in a triangle, in degrees.

Write a function that classifies the missing angle as either "acute", "right", or "obtuse" based on its degrees.

An acute angle is less than 90 degrees.

A right angle is exactly 90 degrees.

An obtuse angle is greater than 90 degrees(but less than 180 degrees).

For example: missingAngle(11, 20) should return "obtuse", since the missing angle would be 149 degrees, which makes it obtuse.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/084%20Missing%20Third%20Angle.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/084 Missing Third Angle.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//You are given 2 out of 3 angles in a triangle, in degrees.
//Write a function that classifies the missing angle as either "acute", "right", or "obtuse" based on its degrees.
//An acute angle is less than 90 degrees.
//A right angle is exactly 90 degrees.
//An obtuse angle is greater than 90 degrees(but less than 180 degrees).
//For example: missingAngle(11, 20) should return "obtuse", since the missing angle would be 149 degrees, which makes it obtuse.
function missingAngle(angle1, angle2) {
    const angleSum = angle1 + angle2;
    if (angleSum < 90) return "obtuse";
    if (angleSum === 90) return "right";
    if (angleSum < 180) return "acute";
    return "invalid";
}
import { assertEquals } from '../testHelper.js';
assertEquals(missingAngle(27, 59), "obtuse")
assertEquals(missingAngle(135, 11), "acute")
assertEquals(missingAngle(45, 45), "right")
assertEquals(missingAngle(45, 15), "obtuse")
assertEquals(missingAngle(31, 100), "acute")
assertEquals(missingAngle(35, 55), "right")
~~~
