## What this is

283 issues filed on GitHub against real projects in C, C++, Go, Java, JavaScript, TypeScript, PHP, Ruby and Rust. Each task gives the AI the issue and the project's code from before it was fixed. The AI changes the code, and the project's own tests decide if it worked.

## Where it comes from

SWE-bench Multilingual is by the authors of SWE-bench, and came out with SWE-smith. They took merged pull requests from popular projects in nine languages, each one fixing an issue and adding tests, and kept those whose tests fail before the pull request and pass after it.

We kept only projects under a permissive licence, which leaves out Terraform and redis. That leaves 283 of the 300 tasks.

## How an answer is checked

When the AI finishes, the project's own tests run on its copy of the code, as in SWE-bench. A task passes only when the tests for the fix pass and every test that passed before still does.

Each task's computer is built where the task runs, from SWE-bench's image for it on Docker Hub. The project's history after the starting point is removed, so the fix isn't there to read.

## What it does not cover

- It's 283 of SWE-bench Multilingual's 300 tasks, so its score can't be compared directly with a score on all 300.
- It covers 39 projects, with a few tasks each.
- Most issue text is in English.
- The issues and their fixes are public on GitHub, so models may have seen them in training.
- An AI with internet access can look up the real fix.
- A run pulls SWE-bench's images from Docker Hub. If they're removed, this version can't run any more.
- The tests run on the same computer the AI worked on, so an AI that changes the tools there can change the result.

## Licence

This test set is free under the Apache License 2.0. SWE-bench Multilingual is under the MIT License, and each issue and fix keeps its project's licence. The notice that comes with the test set lists each project with its licence.
