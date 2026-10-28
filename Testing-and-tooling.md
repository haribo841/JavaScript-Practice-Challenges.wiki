# Testing and tooling

[Catalog](Home)

## Runtime and dependencies

The package declares `^20.19.0 || ^22.13.0 || >=24` for Node.js, matching the installed ESLint package. The committed lockfile is the dependency reference. Install it with `npm ci`; do not replace that command with an unreviewed dependency upgrade.

ESLint 10.9.1 uses the flat ESM configuration in `eslint.config.js`. Its configured rules check undefined names, unused variables, `var` and opportunities to use `const`. Build output and dependency directories are ignored. This is a lint check, not proof of all possible functional behavior.

## Before publication

~~~sh
npm ci
npm run check
npm audit --audit-level=low
~~~

The full check runs lint first and then all 307 exercise files. Every file executes in its own process with a five-second timeout. `testHelper.js` uses strict Node.js assertions and throws on failures. Any timeout, non-zero exit or process error causes the runner to fail.

## Individual solutions

Every exercise page includes a command using its exact filename. Filenames are retained, including the invisible left-to-right marks in entries 001 and 003. Copy the command from the page or select the file in your terminal instead of renaming it.

~~~sh
node "Edabit/132 Minimal4.js"
node "Edabit/169 Multiply Every Array Item by Two.js"
~~~

Assertions and expectations are inline in each source file. The runner reports passed files, not a fabricated total number of assertions. Passing this collection establishes the behavior covered by its tests; it does not prove behavior for every possible input.

## Shared code

[Test helper](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/testHelper.js), [test runner](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/scripts/run-challenges.js) and [arithmetic-expression helper](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/lib/evaluateArithmeticExpression.js) support the exercise files; they are not additional numbered solutions.

The wiki is documentation and is not executed by the test runner. Its code excerpts must be refreshed when solutions change. Historical study diagrams and cross-language timings are not evidence of current JavaScript behavior.

SonarQube Cloud runs after a push to the main branch. Its actual result for the pushed revision is a separate check from local tests. Existing teaching-contract findings must not be hidden by disabling rules or changing the required exercise behavior.
