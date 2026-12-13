# Bug Hunters: Human vs AI

> WeCode Coding Club Project 6 · AI evaluation

**Status: idea.** The team has not started yet. This page explains the idea. We will decide the details together.

## The idea

Many developers now ask AI to review their code. But how good is it? Does it find real bugs? Does it invent bugs that are not there?

In this project we **measure** it. First we write our own test set:

- 20 short pieces of code, each with one hidden bug
- 5 pieces with no bug at all (traps)

Then two small AI models review the same code. The models run on our own laptops with [Ollama](https://ollama.com/), a free tool for running AI models on your own computer. No account and no API key needed.

We count three things:

- How many real bugs did the model find?
- How many bugs did it invent (false alarms)?
- Did it say that the clean code is clean?

In the last session we hold a live race: **humans vs AI**, on the same code.

## Rules

- The answer key stays out of the repository until the race.
- In the race, nobody reviews their own pieces of code.

## The plan: 4 sessions

Each session is about 2 hours.

| Session | Goal |
|---|---|
| 1 | Make a list of bug types. Everyone writes 4 pieces with a bug and 1 clean piece, with the answers |
| 2 | Write a script that sends every piece to both models and saves the answers in a table |
| 3 | Score the answers, improve the prompt and measure again |
| 4 | The race: humans vs AI, a score table and a short report: when can we trust AI code review? |

## What you will learn

- **Code:** reading code, common bug types, measuring an AI system, improving a prompt and measuring again
- **Beyond code:** deciding with data, not with feelings, when to trust AI

## Tools

Python (or JavaScript), Ollama and small open models that run on a normal laptop. Everything is free.

## How we will work

Like in [Project 1](https://github.com/medsez-wecode/wecode-cc-project1-vocab-memorizer): one milestone per session, small issues and one pull request per issue. We will add these when the project starts.
