# 260 Filter a String

Create a function which takes a string txt and returns a list of numbers with count of uppercase letters, lowercase letters, numbers and special characters.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/260%20Filter%20a%20String.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/260 Filter a String.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function which takes a string txt and returns a list of numbers with count of uppercase letters, lowercase letters, numbers and special characters.
function filterString(txt) {
    return txt.split("").reduce((a, c) => {
        if (c >= "A" && c <= "Z") {
            a[0]++
        } else if (c >= "a" && c <= "z") {
            a[1]++
        } else if (c >= "0" && c <= "9") {
            a[2]++
        } else {
            a[3]++
        }
        return a
        }, [0, 0, 0, 0])
}
import { assertEquals } from '../testHelper.js';
assertEquals(filterString("*$(#Mu12bas43hiR%@*!"), [2, 6, 4, 8])
assertEquals(filterString("^^Edabit^^%$#12379"), [1, 5, 5, 7])
assertEquals(filterString("123PakisTan#$%"), [2, 6, 3, 3])
assertEquals(filterString("**Airforce1**"), [1, 7, 1, 4])
assertEquals(filterString("bgA5<1d-tOwUZTS8yQ"), [7, 6, 3, 2])
assertEquals(filterString("P*K4%>mQUDaG$h=cx2?.Czt7!Zn16p@5H"), [9, 9, 6, 9])
assertEquals(filterString("RYT'>s&gO-.CM9AKeH?,5317tWGpS<*x2ukXZD"), [15, 8, 6, 9])
assertEquals(filterString("$Cnl)Sr<7bBW-&qLHI!mY41ODe"), [10, 7, 3, 6])
assertEquals(filterString("@mw>0=QD-iAx!rp9TaG?o&M%l$34L.nbft"), [7, 13, 4, 10])
~~~
