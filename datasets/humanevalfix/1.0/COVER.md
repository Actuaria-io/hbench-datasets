## What this is

164 short Python functions, each with one bug put in by hand. Each task shows the AI the function and the tests it must pass, and the AI sends back fixed code.

## Where it comes from

The problems come from HumanEval, by OpenAI. People at OpenAI wrote each problem by hand, with a solution and tests.

HumanEvalFix is part of HumanEvalPack, by BigCode. Its authors wrote one bug by hand into each solution, so that the tests fail. They are Niklas Muennighoff, Qian Liu, Armel Zebaze, Qinkai Zheng, Binyuan Hui, Terry Yue Zhuo, Swayam Singh, Xiangru Tang, Leandro von Werra and Shayne Longpre.

This version uses HumanEvalPack's Python problems.

## How an answer is checked

The problem's tests run on the AI's code, the way HumanEvalFix's own checker runs them. A task passes when they all pass within 10 seconds.

## What it does not cover

- The problems are short and in English, and use only Python and its standard library.
- The AI sees the tests that check it, so code that only returns the tested values also passes.
- Each bug is one an author chose to write, not one found in software people use.
- HumanEval and HumanEvalPack are public, so models may have seen their problems, bugs and solutions in training.

## Licence

This test set is free under the Apache License 2.0. HumanEvalPack is under the MIT License, copyright 2023 Muennighoff. HumanEval is under the MIT License. The notice that comes with the test set carries both.
