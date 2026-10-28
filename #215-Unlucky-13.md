# 215 Unlucky 13

Given a sorted array of numbers, remove any numbers that are divisible by 13.

Return the amended array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/215%20Unlucky%2013.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/215 Unlucky 13.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given a sorted array of numbers, remove any numbers that are divisible by 13.
//Return the amended array.
function unlucky13(nums) {
    return nums.filter(num => num % 13 !== 0);
}
import { assertEquals } from '../testHelper.js';
assertEquals(unlucky13([91, 286, 416, 884, 1229]), [1229])
assertEquals(unlucky13([245, 518, 741, 824, 1092]), [245, 518, 824])
assertEquals(unlucky13([394, 447, 572, 832, 1105]), [394, 447])
assertEquals(unlucky13([289, 406, 650, 791, 1079]), [289, 406, 791])
assertEquals(unlucky13([390, 438, 1014, 1067, 1091]), [438, 1067, 1091])
assertEquals(unlucky13([494, 1041, 1158, 1188, 1298]), [1041, 1158, 1188, 1298])
assertEquals(unlucky13([43, 117, 169, 702, 1048]), [43, 1048])
assertEquals(unlucky13([195, 430, 845, 857, 874]), [430, 857, 874])
assertEquals(unlucky13([247, 510, 1144, 1164, 1206]), [510, 1164, 1206])
assertEquals(unlucky13([182, 520, 533, 923, 1196]), [])
assertEquals(unlucky13([52, 144, 148, 1105, 1114]), [144, 148, 1114])
assertEquals(unlucky13([130, 204, 364, 585, 679]), [204, 679])
assertEquals(unlucky13([23, 309, 949, 975, 1235]), [23, 309])
assertEquals(unlucky13([804, 910, 1069, 1190, 1249]), [804, 1069, 1190, 1249])
assertEquals(unlucky13([21, 78, 611, 652, 1036]), [21, 652, 1036])
assertEquals(unlucky13([32, 107, 481, 891, 1131]), [32, 107, 891])
assertEquals(unlucky13([260, 389, 420, 1035, 1086]), [389, 420, 1035, 1086])
assertEquals(unlucky13([251, 416, 508, 630, 1235]), [251, 508, 630])
assertEquals(unlucky13([213, 592, 1130, 1172, 1281]), [213, 592, 1130, 1172, 1281])
assertEquals(unlucky13([25, 136, 312, 632, 1193]), [25, 136, 632, 1193])
~~~
