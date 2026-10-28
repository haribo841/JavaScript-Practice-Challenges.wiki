# 304 Reject Callback

Reject the promise with the simple string "It's not a dog!".

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/304%20Reject%20Callback.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/304 Reject Callback.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Reject the promise with the simple string "It's not a dog!".
import { setTimeout } from "node:timers";
const promise = new Promise((resolve, reject) => {
    const animal = "cat";

    setTimeout(() => {
        if (animal === "dog") {
            resolve("It's a dog!");
        } else {
            reject("It's not a dog!");
        }
    }, 1000);
});
import { assertEquals } from "../testHelper.js";

assertEquals(promise instanceof Promise, true);

const rejection = await promise.then(
    () => {
        throw new Error("Expected the promise to reject.");
    },
    reason => reason
);

assertEquals(rejection, "It's not a dog!");
~~~
