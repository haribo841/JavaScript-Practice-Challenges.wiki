# 283 Convert Number to String of Dashes

Create a function that takes a number (from 1 - 60) and returns a corresponding string of hyphens.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/283%20Convert%20Number%20to%20String%20of%20Dashes.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/283 Convert Number to String of Dashes.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a number (from 1 - 60) and returns a corresponding string of hyphens.
function Go(num) {
    return "-".repeat(num);
}
import { assertEquals } from '../testHelper.js';
assertEquals(Go(1), "-")
assertEquals(Go(2), "--")
assertEquals(Go(3), "---")
assertEquals(Go(4), "----")
assertEquals(Go(5), "-----")
assertEquals(Go(6), "------")
assertEquals(Go(7), "-------")
assertEquals(Go(8), "--------")
assertEquals(Go(9), "---------")
assertEquals(Go(10), "----------")
assertEquals(Go(11), "-----------")
assertEquals(Go(12), "------------")
assertEquals(Go(13), "-------------")
assertEquals(Go(14), "--------------")
assertEquals(Go(15), "---------------")
assertEquals(Go(16), "----------------")
assertEquals(Go(17), "-----------------")
assertEquals(Go(18), "------------------")
assertEquals(Go(19), "-------------------")
assertEquals(Go(20), "--------------------")
assertEquals(Go(21), "---------------------")
assertEquals(Go(22), "----------------------")
assertEquals(Go(23), "-----------------------")
assertEquals(Go(24), "------------------------")
assertEquals(Go(25), "-------------------------")
assertEquals(Go(26), "--------------------------")
assertEquals(Go(27), "---------------------------")
assertEquals(Go(28), "----------------------------")
assertEquals(Go(29), "-----------------------------")
assertEquals(Go(30), "------------------------------")
assertEquals(Go(31), "-------------------------------")
assertEquals(Go(32), "--------------------------------")
assertEquals(Go(33), "---------------------------------")
assertEquals(Go(34), "----------------------------------")
assertEquals(Go(35), "-----------------------------------")
assertEquals(Go(36), "------------------------------------")
assertEquals(Go(37), "-------------------------------------")
assertEquals(Go(38), "--------------------------------------")
assertEquals(Go(39), "---------------------------------------")
assertEquals(Go(40), "----------------------------------------")
assertEquals(Go(41), "-----------------------------------------")
assertEquals(Go(42), "------------------------------------------")
assertEquals(Go(43), "-------------------------------------------")
assertEquals(Go(44), "--------------------------------------------")
assertEquals(Go(45), "---------------------------------------------")
assertEquals(Go(46), "----------------------------------------------")
assertEquals(Go(47), "-----------------------------------------------")
assertEquals(Go(48), "------------------------------------------------")
assertEquals(Go(49), "-------------------------------------------------")
assertEquals(Go(50), "--------------------------------------------------")
assertEquals(Go(51), "---------------------------------------------------")
assertEquals(Go(52), "----------------------------------------------------")
assertEquals(Go(53), "-----------------------------------------------------")
assertEquals(Go(54), "------------------------------------------------------")
assertEquals(Go(55), "-------------------------------------------------------")
assertEquals(Go(56), "--------------------------------------------------------")
assertEquals(Go(57), "---------------------------------------------------------")
assertEquals(Go(58), "----------------------------------------------------------")
assertEquals(Go(59), "-----------------------------------------------------------")
assertEquals(Go(60), "------------------------------------------------------------")
~~~
