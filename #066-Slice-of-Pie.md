# 066 Slice of Pie

Create a function that determines whether or not it's possible to split a pie fairly given these three parameters:

Total number of slices.

Number of recipients.

How many slices each person gets.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/066%20Slice%20of%20Pie.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/066 Slice of Pie.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that determines whether or not it's possible to split a pie fairly given these three parameters:
//Total number of slices.
//Number of recipients.
//How many slices each person gets.
function equalSlices(total, people, each) {
    return total >= people * each;
}
import { assertEquals } from '../testHelper.js';
assertEquals(equalSlices(8, 3, 2), true)
assertEquals(equalSlices(8, 3, 3), false)
assertEquals(equalSlices(24, 12, 2), true)
assertEquals(equalSlices(5, 6, 1), false)
assertEquals(equalSlices(5, 0, 100), true)
assertEquals(equalSlices(15, 2, 7), true)
assertEquals(equalSlices(15, 2, 8), false)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#060 Slice of Pie.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Slice of Pie](https://edabit.com/challenge/9tTqTYFzSEPC6me4u)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

algebra math validation

Create a function that determines whether or not it's possible to split a pie fairly given these three parameters:

1. Total number of slices.
2. Number of recipients.
3. How many slices each person gets.

The function will be in this form:

`EqualSlices(total slices, no. recipients, slices each)`

```
EqualSlices(11, 5, 2) ➞ true
// 5 people x 2 slices each = 10 slices < 11 slices
```

```
EqualSlices(11, 5, 3) ➞ false
// 5 people x 3 slices each = 15 slices > 11 slices
```

`EqualSlices(8, 3, 2) ➞ true`

`EqualSlices(8, 3, 3) ➞ false`

`EqualSlices(24, 12, 2) ➞ true`

Return (trivially) `true` if there are zero people.

It's fine not to use the entire pie.

All test parameters are integers.

Don't forget to `return` the result.

### Time Complexity:
The time complexity is _O(1)_. The function performs only a **single arithmetic multiplication and comparison**, regardless of input size.

### Space Complexity:
The space complexity is _O(1)_. The function does not allocate additional space; it only uses a few integer variables to store intermediate results.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:fYCZlv1A)

//Create a function that determines whether or not it's possible to split a pie fairly given these three parameters:
//Total number of slices.
//Number of recipients.
//How many slices each person gets.
using BenchmarkDotNet.Attributes;
using System;
namespace Challenges
{
    public class Program60
    {
        public static bool EqualSlices(int total, int people, int each) => total >= people * each;
    }
    public class BenchmarkProgram60
    {
        [Benchmark]
        [Arguments(8, 3, 2)]
        [Arguments(8, 3, 3)]
        [Arguments(24, 12, 2)]
        [Arguments(5, 6, 1)]
        [Arguments(5, 0, 100)]
        [Arguments(15, 2, 7)]
        [Arguments(15, 2, 8)]
        public bool EqualSlices(int total, int people, int each) => Program60.EqualSlices(total, people, each);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Test60
    {
        [Test]
        [TestCase(8, 3, 2, true)]
        [TestCase(8, 3, 3, false)]
        [TestCase(24, 12, 2, true)]
        [TestCase(5, 6, 1, false)]
        [TestCase(5, 0, 100, true)]
        [TestCase(15, 2, 7, true)]
        [TestCase(15, 2, 8, false)]
        public void EqualSlices(int total, int people, int each, bool expectedResult)
        {
            bool result = Program60.EqualSlices(total, people, each);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
