# 233 Even Odd Partition

Write a function that partitions the array into two subarrays:

one with all even integers, and the other with all odd integers.

Return your result in the following format: [[evens], [odds]]

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/233%20Even%20Odd%20Partition.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/233 Even Odd Partition.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that partitions the array into two subarrays:
//one with all even integers, and the other with all odd integers.
//Return your result in the following format: [[evens], [odds]]
function evenOddPartition(arr) {
    return arr.reduce((acc, val) => {
        if (val % 2 === 0) {
            acc[0].push(val);
        } else {
            acc[1].push(val);
        }
        return acc;
    }, [[], []]);
}
import { assertEquals } from '../testHelper.js';
assertEquals(evenOddPartition([5, 8, 9, 2, 0]), [[8, 2, 0], [5, 9]])
assertEquals(evenOddPartition([1, 0, 1, 0, 1, 0]), [[0, 0, 0], [1, 1, 1]])
assertEquals(evenOddPartition([8, 8, 4, 2]), [[8, 8, 4, 2], []])
assertEquals(evenOddPartition([1, 3, 5, 7, 9]), [[], [1, 3, 5, 7, 9]])
assertEquals(evenOddPartition([]), [[], []])
~~~
