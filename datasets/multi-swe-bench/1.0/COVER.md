## What this is

1594 issues filed on GitHub against real projects in C, C++, Go, Java, JavaScript, TypeScript and Rust. Each task gives the AI the issue and the project's code from before it was fixed. The AI changes the code, and the project's own tests decide if it worked.

## Where it comes from

Multi-SWE-bench is by Daoguang Zan and 18 other authors, at ByteDance Seed. They took merged pull requests that fix an issue in a popular project and add tests, ran each project's tests before and after the fix, and kept the tasks where the fix makes tests pass. Reviewers who know each language then checked them.

We kept only projects under a permissive licence. Logstash is left out, because part of its code is under the Elastic License. That leaves 1594 of the 1632 tasks.

## How an answer is checked

When the AI finishes, the project's own test script runs with the AI's changes and the task's tests, as in Multi-SWE-bench. A task passes only when the run completes and every test that should pass after the fix does.

Each task's computer is built where the task runs, from Multi-SWE-bench's image for it on Docker Hub, fixed to one exact build. The project's history after the starting point is removed, and so are the copies of the fix and its tests that the image keeps.

## What it does not cover

- It's 1594 of Multi-SWE-bench's 1632 tasks, so its score can't be compared directly with a score on all 1632.
- Three projects are over half of the tasks: cli/cli (397), sveltejs/svelte (272) and mui/material-ui (174).
- Most issue text is in English.
- The issues and their fixes are public on GitHub, so models may have seen them in training.
- An AI with internet access can look up the real fix.
- Each task has its own image, often near a gigabyte. A run downloads them from Docker Hub, so running many tasks takes a lot of disk space and time.
- If those images are removed from Docker Hub, this version can't run any more.
- The tests run on the same computer the AI worked on, so an AI that changes the tools there can change the result.

## Licence

The task files written for this test set are under the Apache License 2.0. Multi-SWE-bench's data is under CC0, as its dataset card states, subject to any rights ByteDance holds in it. The parts of Multi-SWE-bench's code that grade each task are under the Apache License 2.0. Each issue and fix keeps its project's licence. The notice that comes with the test set quotes the dataset card and lists each project with its licence.
