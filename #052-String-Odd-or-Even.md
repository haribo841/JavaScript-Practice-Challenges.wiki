# 052 String Odd or Even

Given a string, return true if its length is even or false if the length is odd.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/052%20String%20Odd%20or%20Even.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/052 String Odd or Even.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given a string, return true if its length is even or false if the length is odd.
function oddOrEven(s) {
    return s.length % 2 === 0;
}
import * as Test from '../testHelper.js';
Test.assertEquals(oddOrEven("apples"), true)
Test.assertEquals(oddOrEven("banana"), true)
Test.assertEquals(oddOrEven("cherry"), true)
Test.assertEquals(oddOrEven("mango"), false)
Test.assertEquals(oddOrEven("peach"), false)
Test.assertEquals(oddOrEven("pears"), false)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#046 String Odd or Even.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Is the String Odd or Even?](https://edabit.com/challenge/MtBza9fC7LJ3SzQee)
Published by [superturtle2010](https://edabit.com/user/xW7dMKo9tMju27Gir)

conditions strings validation

Given a string, return `true` if its length is even or `false` if the length is odd.

```
oddOrEven("apples") ➞ true
// The word "apples" has 6 characters.
// 6 is an even number, so the program outputs true.
```

```
oddOrEven("pears") ➞ false
// "pears" has 5 letters, and 5 is odd.
// Therefore the program outputs false.
```

`oddOrEven("cherry") ➞ true`

### Time Complexity:
The time complexity of this function is _O(1)_. Accessing the Length property of a string in C# is an _O(1)_ operation because the length is precomputed and stored. The modulus operation and comparison are also _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not allocate any additional space that scales with input size; it only needs a constant amount of space for the parameters and return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:wasYZSxd)

//Given a string, return true if its length is even or false if the length is odd.
using BenchmarkDotNet.Attributes;

namespace Challenges
{
    public class Program46
    {
        public static bool OddOrEven(string word) => word.Length % 2 == 0;
    }
    public class BenchmarkProgram46
    {
        [Benchmark]
        [Arguments("apples")]
        [Arguments("banana")]
        [Arguments("cherry")]
        [Arguments("mango")]
        [Arguments("peach")]
        [Arguments("pears")]
        public bool OddOrEven(string word) => Program46.OddOrEven(word);
    }
}

using Challenges.Edabit;
using NUnit.Framework;

namespace Tests
{
    [TestFixture]
    public class Tests46
    {
        [Test]
        [TestCase("apples", true)]
        [TestCase("banana", true)]
        [TestCase("cherry", true)]
        [TestCase("mango", false)]
        [TestCase("peach", false)]
        [TestCase("pears", false)]

        public void FixedTest(string word, bool expectedResult)
        {
            bool result = Program46.OddOrEven(word);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
