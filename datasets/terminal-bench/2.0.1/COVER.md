## What this is

89 tasks: jobs people do in a computer terminal, such as assembling proteins for synthesis, debugging async code or closing a security hole. Each task gives the AI an instruction and a computer of its own to work on. When it finishes, tests check what it left behind.

## Where it comes from

People who contribute to the Terminal-Bench project wrote the tasks, and each task names its author. People and models then spent several hours on each task, checking it can be solved, it's realistic and it says clearly what to do.

Version 2.0.1 has the same tasks as Terminal-Bench 2.0. Only the way each task's computer is fetched changed: it's pinned to an exact, unchanged copy of the original image.

## How an answer is checked

When the AI finishes, the task's own tests run on the computer it worked on and look at what it left there. Each task also comes with a reference solution.

## What it does not cover

- Every task is in English.
- 26 tasks are software engineering. The rest are systems administration, security, scientific computing, data science and a few smaller areas.
- 89 tasks is a small set: each task moves the pass rate by more than one point.
- A run downloads each task's image, so it needs internet access.

## Licence

This test set is free under the Apache License 2.0, as is Terminal-Bench 2.0. The notice that comes with it carries the credit.
