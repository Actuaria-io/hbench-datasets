## What this is

378 Python functions to write from a short description. Each task gives a description of the function and an example of its use, and the AI writes it.

## Where it comes from

The problems come from MBPP, by Jacob Austin and others at Google Research. Crowd workers wrote the problems, their solutions and their tests. The authors then checked part of them by hand.

MBPP+ is by Jiawei Liu, Chunqiu Steven Xia, Yuyao Wang and Lingming Zhang, of the EvalPlus project. They chose and revised 378 of the checked problems, and added many more test inputs to each one.

This version is made from the MBPP+ v0.2.0 release. Five of the extra inputs of one problem, Mbpp/255, are left out.

## How an answer is checked

The AI's function runs on the original inputs and on the extra ones, and its results are compared with the reference solution's, the way EvalPlus checks them.

## What it does not cover

- The problems are short and in English, and use only Python and its standard library.
- They're entry-level string, list and arithmetic exercises, much smaller than the code people write at work.
- MBPP has been public since 2021, so models may have seen its problems and solutions in training.
- Time limits are measured against the reference solution on the machine that runs the check, so a slow or busy machine can change a close result.

## Licence

This test set is free under the Apache License 2.0. MBPP+ is also under the Apache License 2.0. MBPP is under the Creative Commons Attribution 4.0 International licence. The notice that comes with the test set carries both, with the changes made.
