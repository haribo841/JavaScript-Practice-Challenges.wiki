# 065 Length of Number

Create a function that takes a number num and returns its length.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/065%20Length%20of%20Number.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/065 Length of Number.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a number num and returns its length.
function numberLength(num) {
    return num.toString().length;
}
import { assertEquals } from '../testHelper.js';
assertEquals(numberLength(10), 2)
assertEquals(numberLength(5000), 4)
assertEquals(numberLength(0), 1)
assertEquals(numberLength(4039182), 7)
assertEquals(numberLength(9999999999999999n), 16)
assertEquals(numberLength(1), 1)
assertEquals(numberLength(777777777777777777777777777777n), 30)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#059 Length of Number.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Length of Number](https://edabit.com/challenge/52GYrbMJsMk3BrCeu)
Published by [Someone1](https://edabit.com/user/bi7cvQ3sziZHxhXJa)

numbers

Create a function that takes a number n and returns its length.

`Length(10) ➞ 2`

`Length(5000) ➞ 4`

`Length(0) ➞ 1`

To calculate the length of a number 𝑛, the function might involve either:

1. **Conversion to a string** and measuring the length of the string.

2. **Mathematical calculation**, e.g., repeatedly dividing by 10 to count the number of digits.

### Time Complexity:
**Approach 1: Using String Conversion**
1. **String conversion** (`n.ToString()`): The time complexity of converting an integer to a string is _O(log n)_, where 𝑛 is the input number. This is because the number of digits in 𝑛 determines the number of iterations required to process each digit.
2. **Length retrieval**: Retrieving the length of a string is _O(1)_.

**Approach 2: Mathematical Calculation**
1. **Division by 10**: The while loop runs ⌊log<sub>10</sub>(𝑛)⌋+1 times, as each division reduces 𝑛 by a factor of 10. Overall Time Complexity is _O(log n)_.

**Approach 3: Using Logarithms**
1. **Logarithm Calculation**: Calculating the base-10 logarithm of 𝑛 (`Math.Log10`) is a constant-time operation, as the logarithm is computed directly via hardware or optimized libraries.
2. **Flooring and Adding**: These are basic arithmetic operations, which are also _O(1)_.

### Space Complexity:
**Approach 1: Using String Conversion**
1. **String allocation**: Converting 𝑛 to a string requires _O(log n)_ space to store the string representation of the number.
2. **Additional variables**: Constant space, _O(1)_.

**Approach 2: Mathematical Calculation**
1. **Additional variables**: Only constant space is used for the loop counter and intermediate calculations, so _O(1)_.

**Approach 3: Using Logarithms**
1. **Space for Variables**: Constant space is used for storing the absolute value of 𝑛, intermediate results, and the final result.
2. **No Additional Storage**: Unlike string-based approaches, this does not allocate any extra memory for storing strings or iterating through digits.

Approach 1![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:WY9SWc5l)

Approach 2![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:rWQweVd3)

Approach 3![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:usPAeUcA)

//Create a function that takes a number n and returns its length.
using BenchmarkDotNet.Attributes;
using System;
namespace Challenges
{
    public class Program59
    {
        public static int Length(int n)
        {
            int count = 0;
            do
            {
                count++;
                n /= 10; // Divide n by 10 to remove the last digit
            } while (n != 0);

            return count;
        }
    }
    public class BenchmarkProgram59
    {
        [Benchmark]
        [Arguments(12)]
        [Arguments(6000)]
        [Arguments(314)]
        public int Length(int n) => Program59.Length(n);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests59
    {
        [Test]
        [TestCase(12, 2)]
        [TestCase(6000, 4)]
        [TestCase(314, 3)]
        public void FixedTest(int n, int expectedResult)
        {
            int result = Program59.Length(n);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
