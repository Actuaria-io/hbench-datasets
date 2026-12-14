## What this is

164 Python functions to write from a short description. Each task gives the function's signature and what it should do, and the AI writes it.

## Where it comes from

The problems come from HumanEval, by OpenAI. People at OpenAI wrote each problem by hand, with a solution and tests.

HumanEval+ adds many more test inputs to each problem. It is by Jiawei Liu, Chunqiu Steven Xia, Yuyao Wang and Lingming Zhang, of the EvalPlus project. They also fixed several of the original solutions.

This version is made from the HumanEval+ v0.1.10 release.

## How an answer is checked

The AI's function runs on the original inputs and on the extra ones, and its results are compared with the reference solution's, the way EvalPlus checks them.

## What it does not cover

- The problems are short and in English, and use only Python and its standard library.
- They're mostly string, list and arithmetic puzzles, much smaller than the code people write at work.
- HumanEval has been public since 2021, so models may have seen its problems and solutions in training.
- Time limits are measured against the reference solution on the machine that runs the check, so a slow or busy machine can change a close result.

## Licence

This test set is free under the Apache License 2.0. HumanEval+ is also under the Apache License 2.0. HumanEval is under the MIT License. The notice that comes with the test set carries both.
