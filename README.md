# Bug Hunters: Human vs AI

> WeCode Coding Club Project 5 · AI evaluation

## The idea

Many developers now ask AI to review their code. But how good is it? Does it find real bugs? Does it invent bugs that are not there?

In this project we **measure** it, as a team. We build a shared test set of short pieces of code with hidden bugs, a tool that asks AI models to review them, and a score table. At the end we hold a live race: **humans vs AI**, on the same code.

The models run on our own laptops with [Ollama](https://ollama.com/), a free tool for running AI models on your own computer. No account and no API key needed.

## What we will build

- A **test set**: at least 20 short pieces of code with one hidden bug each, and 5 pieces with no bug at all (traps)
- A **runner**: a script that sends every piece to two small models and saves their answers
- A **scorer**: a script that checks the answers against the answer key
- A **score table** that shows, for each model and each prompt:
  - How many real bugs did the model find?
  - How many bugs did it invent (false alarms)?
  - Did it say that the clean code is clean?
- **The race**: humans vs AI on new pieces that nobody has seen

## One test set, many owners

This is a team project. Every part has an **owner**: one person or a pair. And everyone writes pieces for the test set.

| Part | What the owner builds |
|---|---|
| Bug catalogue | The list of bug types we use (for example "off by one" or "wrong condition") and a short guide to writing a good piece |
| Pieces (everyone) | Pieces for one or two bug types, and one clean piece |
| Answer key | Keeps the answers private and checks that every piece has exactly one bug, or none |
| Runner | Sends each piece to each model and saves the answers |
| Scorer | Compares the answers with the key and fills the score table |
| Prompt lab | Tries better prompts and measures each one with the runner and the scorer |
| Race and report | Organises the race and writes the short report: when can we trust AI code review? |

A big team? Two people share a part. A small team? One person owns two parts.

### First we agree

Before anyone builds a part, the team agrees on three things and writes them in `docs/contract.md`:

1. **A piece:** one folder for each piece, with the code file and a small `meta.json` file (language, bug type, author). The answer is **not** in this folder.
2. **A model answer:** one line for each piece, model and prompt: does the model say there is a bug, on which line, and why?
3. **The scoring rules:** for example, a bug counts as found when the model names the right line (one line more or less is OK) and the right problem.

### Nobody waits

- The runner and scorer owners start with 3 sample pieces and a sample answer key.
- Everyone starts writing pieces as soon as the bug catalogue has its first bug types.

### We check each other

- **Every piece is checked** by a second person before it joins the test set: does it run, and is the bug real?
- **The answer key stays private.** It never goes into this public repository. The answer key owner keeps it, and the scorer reads it from a local file that git ignores.
- **A fair race.** The mentor prepares the race pieces and keeps them private until race day, so nobody has seen them before. Humans and models review the same pieces.

## Milestones

| Milestone | Done when |
|---|---|
| **M1 · Agree** | The bug catalogue, the three formats and the scoring rules are agreed, and every part has an owner. |
| **M2 · Build** | The test set has 20 pieces with a bug and 5 clean pieces, all checked. The runner and the scorer work on the sample pieces. |
| **M3 · Measure** | Both models reviewed the whole test set. The prompt lab tried at least two prompts, and the score table shows the difference. |
| **M4 · Race** | Humans vs AI on the race pieces, the final score table and the short report. |

## What you will learn

- **Code:** reading code, common bug types, measuring an AI system, improving a prompt and measuring again
- **Teamwork:** building one shared test set with fixed formats, checking each other's work
- **Beyond code:** deciding with data, not with feelings, when to trust AI

## Tools

Python (or JavaScript), Ollama and small open models that run on a normal laptop. Everything is free.

## How we will work

Like in [Project 1](https://github.com/medsez-wecode/wecode-cc-project1-vocab-memorizer): milestones, small issues and one pull request per issue. You can work on your part at home or in the club. We meet to plan, check each other's work, compare the scores and for the race. We will add the issues when the project starts.
