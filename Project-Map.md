# Project map and checks

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Source layout

The following entries were present in the inspected source snapshot. Build caches, generated output and personal/private archive names are not advertised as product components.

| Location | Entry type |
| --- | --- |
| [.gitignore](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/.gitignore) | Versioned file |
| [CHANGELOG.md](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/CHANGELOG.md) | Versioned file |
| [Edabit](https://github.com/haribo841/JavaScript-Practice-Challenges/tree/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/Edabit) | Directory |
| [NodeConsoleApp1.esproj](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/NodeConsoleApp1.esproj) | Versioned file |
| [NodeConsoleApp1.sln](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/NodeConsoleApp1.sln) | Versioned file |
| [README.md](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/README.md) | Versioned file |
| [app.js](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/app.js) | Versioned file |
| [eslint.config.js](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/eslint.config.js) | Versioned file |
| [lib](https://github.com/haribo841/JavaScript-Practice-Challenges/tree/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/lib) | Directory |
| [package-lock.json](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/package-lock.json) | Versioned file |
| [package.json](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/package.json) | Versioned file |
| [scripts](https://github.com/haribo841/JavaScript-Practice-Challenges/tree/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/scripts) | Directory |
| [test](https://github.com/haribo841/JavaScript-Practice-Challenges/tree/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/test) | Directory |
| [testHelper.js](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/50be81d05a7c7f5c1fe983ead4a39c52fabb18db/testHelper.js) | Versioned file |

## Checks and evidence

npm run check runs lint and tests. npm test runs eight worker-pool tests followed by all 307 exercise files. Each exercise gets a five-second timeout, with at most four active processes; results retain filename order.

The repository documents these check commands:

~~~powershell
npm run check
npm audit --audit-level=low
~~~

This wiki publication verifies documentation structure and references. It does not rerun the entire application or claim that old source, installer packages, external datasets, model weights or credentials were validated.

## Boundaries

Mixed output types explicitly required by an exercise are declared in JSDoc. Exercise 304 deliberately uses an Error with the original rejection message. Passing supplied examples is not proof of every possible input or a published library API.
