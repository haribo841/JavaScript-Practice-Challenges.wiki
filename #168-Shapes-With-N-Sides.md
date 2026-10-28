# 168 Shapes With N Sides

Create a function that takes a whole number as input and returns the shape with that number's amount of sides.
Here are the expected outputs to get from these inputs.
Inputs	Outputs
1	"circle"
2	"semi-circle"
3	"triangle"
4	"square"
5	"pentagon"
6	"hexagon"
7	"heptagon"
8	"octagon"
9	"nonagon"
10	"decagon"

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/168%20Shapes%20With%20N%20Sides.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/168 Shapes With N Sides.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
/*Create a function that takes a whole number as input and returns the shape with that number's amount of sides.
Here are the expected outputs to get from these inputs.
Inputs	Outputs
1	"circle"
2	"semi-circle"
3	"triangle"
4	"square"
5	"pentagon"
6	"hexagon"
7	"heptagon"
8	"octagon"
9	"nonagon"
10	"decagon"*/
function nSidedShape(n) {
    const shapes = {
        1: "circle",
        2: "semi-circle",
        3: "triangle",
        4: "square",
        5: "pentagon",
        6: "hexagon",
        7: "heptagon",
        8: "octagon",
        9: "nonagon",
        10: "decagon"
    };
    return shapes[n];
}
import { assertEquals } from '../testHelper.js';
assertEquals(nSidedShape(1), "circle")
assertEquals(nSidedShape(2), "semi-circle")
assertEquals(nSidedShape(3), "triangle")
assertEquals(nSidedShape(4), "square")
assertEquals(nSidedShape(5), "pentagon")
assertEquals(nSidedShape(6), "hexagon")
assertEquals(nSidedShape(7), "heptagon")
assertEquals(nSidedShape(8), "octagon")
assertEquals(nSidedShape(9), "nonagon")
assertEquals(nSidedShape(10), "decagon")
~~~
