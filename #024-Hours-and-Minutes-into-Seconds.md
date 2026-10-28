# 024 Hours and Minutes into Seconds

Write a function that takes two integers (hours, minutes), converts them to seconds, and adds them.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/024%20Hours%20and%20Minutes%20into%20Seconds.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/024 Hours and Minutes into Seconds.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that takes two integers (hours, minutes), converts them to seconds, and adds them.
function convert(hours, minutes) {
    return hours * 3600 + minutes * 60;
}
import * as Test from '../testHelper.js';
Test.assertEquals(convert(1, 0), 3600)
Test.assertEquals(convert(1, 3), 3780)
Test.assertEquals(convert(0, 30), 1800)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#024 Hours and Minutes into Seconds.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Convert Hours and Minutes into Seconds](https://edabit.com/challenge/w4zoyCnvRGspesAxZ)
Published by [Robert Halliday](https://edabit.com/user/jAF3wf755tumsRz3P)

language_fundamentals math

Write a function that takes two integers (`hours`, `minutes`), converts them to seconds, and adds them.

`Convert(1, 3) ➞ 3780`

`Convert(2, 0) ➞ 7200`

`Convert(0, 0) ➞ 0`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `convert` is _O(1)_, or constant time. The function performs a fixed number of operations (two multiplications and one addition), which are independent of the values of `hours` and `minutes`. Therefore, it always completes in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameters (`hours` and `minutes`) and the return value (an integer). No additional space is required that scales with input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:ztT88TF7)
~~~

</details>
