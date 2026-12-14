## What this is

210 programming exercises, 35 each in C++, Go, Java, JavaScript, Python and Rust. Each task gives the AI an exercise as Exercism's course in that language ships it: the instructions, the starting files and the tests. The AI writes the solution.

## Where it comes from

The exercises are Exercism's. Exercism is a not-for-profit site where people learn programming for free. Its volunteers wrote each exercise's description, tests, starting files and example solution. Each task names the exercise's authors and contributors as Exercism lists them.

We picked the 35 exercises in each language. The list starts with the ones Aider's polyglot test found hardest, then adds others by difficulty and number of tests. Each has at least 5 tests. Food Chain is left out, because its song's lyrics are under copyright, and so are four exercises whose starting files already pass every test.

## How an answer is checked

Every test of the exercise runs on the AI's solution, without internet access, in that language's environment. A task passes when they all pass. The tests are the ones Exercism ships, and Java's run without Gradle.

Exercism's own test runners and the solutions people published on exercism.org are not used.

## What it does not cover

- The exercises are short and in English. Each language has only 35, so a score for one language rests on few tasks.
- The AI can read the tests that check it, so code written only to pass them also passes.
- The exercises and many solutions to them have been public for years, so models may have seen them in training.
- Scores can't be compared with other tests built from Exercism's exercises, such as Aider's, which picks different ones.
- Some tests use threads, timing or randomness, so a slow or busy machine can change a close result.
- The exercises are practice puzzles and small data structures, much smaller than the code people write at work.

## Licence

This test set is free under the Apache License 2.0. The exercises are Exercism's, under the MIT License. The C++ exercises include Catch2, under the Boost Software License 1.0. The notice that comes with the test set carries these notices.
