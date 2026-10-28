# 157 Default Mood

Create a function that takes in a current mood and return a sentence in the following format:

"Today, I am feeling {mood}".

However, if no argument is passed, return "Today, I am feeling neutral".

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/157%20Default%20Mood.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/157 Default Mood.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes in a current mood and return a sentence in the following format:
//"Today, I am feeling {mood}".
//However, if no argument is passed, return "Today, I am feeling neutral".
function moodToday(mood) {
    return `Today, I am feeling ${mood || "neutral"}`;
}
import { assertEquals } from '../testHelper.js';
assertEquals(moodToday("happy"), "Today, I am feeling happy")
assertEquals(moodToday("sad"), "Today, I am feeling sad")
assertEquals(moodToday("very happy"), "Today, I am feeling very happy")
assertEquals(moodToday("rather empty inside"), "Today, I am feeling rather empty inside")
assertEquals(moodToday("confused"), "Today, I am feeling confused")
assertEquals(moodToday(), "Today, I am feeling neutral")
~~~
