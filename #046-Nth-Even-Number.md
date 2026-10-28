# 046 Nth Even Number

Create a function that takes a number n and returns the nth even number beginning with 0 as the first.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/046%20Nth%20Even%20Number.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/046 Nth Even Number.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a number n and returns the nth even number beginning with 0 as the first.
function nthEven(n) {
    return (n - 1) * 2;
}
import * as Test from '../testHelper.js';
Test.assertEquals(nthEven(1), 0)
Test.assertEquals(nthEven(2), 2)
Test.assertEquals(nthEven(3), 4)
Test.assertEquals(nthEven(100), 198)
Test.assertEquals(nthEven(1298734), 2597466)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#040 Nth Even Number.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Nth Even Number](https://edabit.com/challenge/WkH8NtZBLPiwGQJRx)
Published by [Einy](https://edabit.com/user/5f6oSeq4r5WTXLdCQ)

language_fundamentals math numbers

Create a function that takes a number n and returns the nth even number beginning with 0 as the first.

```
 nth_even(1) ➞ 0
# 0 is first even number
```

```
 nth_even(2) ➞ 2
# 2 is second even number
```

`nth_even(100) ➞ 198`

### Time Complexity:
The time complexity of this function is _O(1)_ because calculating the 𝑛th even number involves a single arithmetic operation.

### Space Complexity:
The time complexity of this function is _O(1)_ because it only requires storing a single integer for the output, with no additional data structures needed.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:fGW0eb86)

//Create a function that takes a number n and returns the nth even number beginning with 0 as the first.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program40
    {
        public static int NthEven(int n) => (n<<1) - 2;
    }
    public class BenchmarkProgram40
    {
        [Benchmark]
        [Arguments(1)]
        [Arguments(2)]
        [Arguments(3)]
        [Arguments(100)]
        [Arguments(1298734)]
        public int NthEven(int n) => Program40.NthEven(n);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests40
    {
        [TestCase(1, 0)]
        [TestCase(2, 2)]
        [TestCase(3, 4)]
        [TestCase(100, 198)]
        [TestCase(1298734, 2597466)]

        public void Points(int n, int expectedResult)
        {
            int result = Program40.NthEven(n);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
