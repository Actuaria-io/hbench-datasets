## What this is

456 issues filed on GitHub against real Python projects. Each task gives the AI the issue and the project's code from before it was fixed. The AI changes the code, and the project's own tests decide if it worked.

## Where it comes from

SWE-bench is by Carlos E. Jimenez, John Yang, Alexander Wettig, Shunyu Yao, Kexin Pei, Ofir Press and Karthik Narasimhan. They took merged pull requests from popular Python projects on GitHub, each one fixing an issue and adding tests, and kept those whose tests fail before the pull request and pass after it.

SWE-bench Verified is 500 of those tasks, released by OpenAI with the SWE-bench authors. Professional software developers checked each one: that the issue describes the problem well and that the tests are valid.

We kept only projects under a permissive licence, which leaves out Matplotlib and pylint. That leaves 456 of the 500.

## How an answer is checked

When the AI finishes, the project's own tests run on its copy of the code, as in SWE-bench. A task passes only when the tests for the fix pass and every test that passed before still does.

Each task's computer is built where the task runs, from Epoch AI's public image for it. The project's history after the starting point is removed, so the fix isn't there to read.

## What it does not cover

- It's 456 of SWE-bench Verified's 500 tasks, so its score can't be compared directly with a score on all 500.
- Django alone is 231 of the 456 tasks.
- The issues and their fixes have been public on GitHub for years, so models may have seen them in training.
- An AI with internet access can look up the real fix.
- The images are Epoch AI's, built in 2024. A few of the original fixes may not pass in them.
- The tests run on the same computer the AI worked on, so an AI that changes the tools there can change the result.

## Licence

This test set is free under the Apache License 2.0. The SWE-bench repository is under the MIT License, and each issue and fix keeps its project's licence. The notice that comes with the test set lists each project with its licence.
