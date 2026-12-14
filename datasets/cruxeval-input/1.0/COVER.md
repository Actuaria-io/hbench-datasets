## What this is

800 short Python functions, each shown with a result it returned. The AI has to find an input that makes the function return that result.

## Where it comes from

It is the input prediction half of CRUXEval. CRUXEval is by Alex Gu, Baptiste Rozière, Hugh Leather, Armando Solar-Lezama, Gabriel Synnaeve and Sida I. Wang, at Meta.

Meta's Code Llama 34B model wrote the functions and their inputs, and the authors ran each function to get its output. They kept problems a good programmer should solve in about a minute, then picked 800 of them at random.

We left out CRUXEval's other half, output prediction: an AI that can run Python could answer it by running the function.

## How an answer is checked

The AI's call runs against the function. A task passes when the result equals the given output within 3 seconds, the way CRUXEval checks it.

## What it does not cover

- All the functions are short and use only Python and its standard library.
- One model wrote all the functions, so they're more like puzzles than the code people write at work.
- The AI can run Python, so it can try inputs until one works. Its score can't be compared with CRUXEval scores of models that answer without running code.
- CRUXEval has been public since 2024, so models may have seen its problems in training.

## Licence

This test set is free under the Apache License 2.0. CRUXEval itself is under the MIT License, copyright 2023 Meta. The notice that comes with the test set carries both.
