# 267 Summing the Squares

Create a function that takes a number n and returns the sum of all square numbers up to and including n.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/267%20Summing%20the%20Squares.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/267 Summing the Squares.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a number n and returns the sum of all square numbers up to and including n.
function squaresSum(n) {
    return n * (n + 1) * (2 * n + 1) / 6;
}
import { assertEquals } from '../testHelper.js';
assertEquals(squaresSum(1), 1)
assertEquals(squaresSum(2), 5)
assertEquals(squaresSum(3), 14)
assertEquals(squaresSum(4), 30)
assertEquals(squaresSum(5), 55)
assertEquals(squaresSum(6), 91)
assertEquals(squaresSum(7), 140)
assertEquals(squaresSum(8), 204)
assertEquals(squaresSum(9), 285)
assertEquals(squaresSum(10), 385)
assertEquals(squaresSum(11), 506)
assertEquals(squaresSum(12), 650)
assertEquals(squaresSum(13), 819)
assertEquals(squaresSum(14), 1015)
assertEquals(squaresSum(15), 1240)
assertEquals(squaresSum(16), 1496)
assertEquals(squaresSum(17), 1785)
assertEquals(squaresSum(18), 2109)
assertEquals(squaresSum(19), 2470)
assertEquals(squaresSum(20), 2870)
assertEquals(squaresSum(21), 3311)
assertEquals(squaresSum(22), 3795)
assertEquals(squaresSum(23), 4324)
assertEquals(squaresSum(24), 4900)
assertEquals(squaresSum(25), 5525)
assertEquals(squaresSum(26), 6201)
assertEquals(squaresSum(27), 6930)
assertEquals(squaresSum(28), 7714)
assertEquals(squaresSum(29), 8555)
assertEquals(squaresSum(30), 9455)
assertEquals(squaresSum(31), 10416)
assertEquals(squaresSum(32), 11440)
assertEquals(squaresSum(33), 12529)
assertEquals(squaresSum(34), 13685)
assertEquals(squaresSum(35), 14910)
assertEquals(squaresSum(36), 16206)
assertEquals(squaresSum(37), 17575)
assertEquals(squaresSum(38), 19019)
assertEquals(squaresSum(39), 20540)
assertEquals(squaresSum(40), 22140)
assertEquals(squaresSum(41), 23821)
assertEquals(squaresSum(42), 25585)
assertEquals(squaresSum(43), 27434)
assertEquals(squaresSum(44), 29370)
assertEquals(squaresSum(45), 31395)
assertEquals(squaresSum(46), 33511)
assertEquals(squaresSum(47), 35720)
assertEquals(squaresSum(48), 38024)
assertEquals(squaresSum(49), 40425)
assertEquals(squaresSum(50), 42925)
assertEquals(squaresSum(51), 45526)
assertEquals(squaresSum(52), 48230)
assertEquals(squaresSum(53), 51039)
assertEquals(squaresSum(54), 53955)
assertEquals(squaresSum(55), 56980)
assertEquals(squaresSum(56), 60116)
assertEquals(squaresSum(57), 63365)
assertEquals(squaresSum(58), 66729)
assertEquals(squaresSum(59), 70210)
assertEquals(squaresSum(60), 73810)
assertEquals(squaresSum(61), 77531)
assertEquals(squaresSum(62), 81375)
assertEquals(squaresSum(63), 85344)
assertEquals(squaresSum(64), 89440)
assertEquals(squaresSum(65), 93665)
assertEquals(squaresSum(66), 98021)
assertEquals(squaresSum(67), 102510)
assertEquals(squaresSum(68), 107134)
assertEquals(squaresSum(69), 111895)
assertEquals(squaresSum(70), 116795)
assertEquals(squaresSum(71), 121836)
assertEquals(squaresSum(72), 127020)
assertEquals(squaresSum(73), 132349)
assertEquals(squaresSum(74), 137825)
assertEquals(squaresSum(75), 143450)
assertEquals(squaresSum(76), 149226)
assertEquals(squaresSum(77), 155155)
assertEquals(squaresSum(78), 161239)
assertEquals(squaresSum(79), 167480)
assertEquals(squaresSum(80), 173880)
assertEquals(squaresSum(81), 180441)
assertEquals(squaresSum(82), 187165)
assertEquals(squaresSum(83), 194054)
assertEquals(squaresSum(84), 201110)
assertEquals(squaresSum(85), 208335)
assertEquals(squaresSum(86), 215731)
assertEquals(squaresSum(87), 223300)
assertEquals(squaresSum(88), 231044)
assertEquals(squaresSum(89), 238965)
assertEquals(squaresSum(90), 247065)
assertEquals(squaresSum(91), 255346)
assertEquals(squaresSum(92), 263810)
assertEquals(squaresSum(93), 272459)
assertEquals(squaresSum(94), 281295)
assertEquals(squaresSum(95), 290320)
assertEquals(squaresSum(96), 299536)
assertEquals(squaresSum(97), 308945)
assertEquals(squaresSum(98), 318549)
assertEquals(squaresSum(99), 328350)
assertEquals(squaresSum(100), 338350)
~~~
