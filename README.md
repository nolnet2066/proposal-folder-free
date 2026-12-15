# The Proposal Folder, free sample

Three files from a Claude folder that turns one job posting into one written proposal, plus a check between each step. You add your own `profile.md` and it runs.

## What is in here

```
free-sample/
├─ AGENTS.md          the entry file: where am I, where do I go
├─ CONTEXT.md         the three steps, in one screen
└─ stages/
   └─ 01_opportunity/
      ├─ CONTEXT.md   the first step's contract: inputs, job, output, check
      ├─ input/
      │  └─ job-post.md            a sample posting, ready to replace
      └─ output/
         ├─ opportunity.md         one worked answer, filled in
         └─ check.md               the verdict that let it through
```

This is the real first step, not a description of one. Open `01_opportunity/CONTEXT.md`, put a real posting in `input/job-post.md`, and ask your agent to run the step. It writes `output/opportunity.md` and a `check.md` verdict. If the check says fail, the run stops there, and that is the point: you find out a job is not worth bidding on before you spend an evening writing.

## What the paid pack adds

The free sample is step one of three. The full pack at $19 adds:

- **Steps 2 and 3, complete.** `02_draft` writes the proposal to the client's posting, line by line. `03_polish` cuts it down and writes the seven-day follow-up. Each with its own contract and check.
- **The factory shelf**, `_shared/`: `profile.md` (your services, prices and proof), `voice.md` (how you write), and `rules.md` (the bid/no-bid rules that make a red fit end the run early).
- **Three templates** a new proposal is copied from, instead of a blank page.
- **Two scripts**: `links.py` checks that every path in the folder still resolves, and `wordcount.py` checks the final body is the right length.
- **A filled example run** across all three steps, so you can see a good one before you write your own.
- **`setup/questionnaire.md`**, seven questions that fill the factory in one sitting.

The free step answers "should I bid". The paid pack answers "what do I send".

## This is built on someone else's engine, on purpose

The folder structure is from the MIT-licensed **icm-architect** skill by Jake Van Clief (`github.com/RinDig/icm-architect`) and the paper it implements, *Interpretable Context Methodology: Folder Structure as Agent Architecture* (Van Clief & McDermott, arXiv:2603.16021). MIT means you may use it, change it and resell it, as long as the licence and copyright notice travel with it. The method is free. What you are paying for here is the wiring for one job, already done.

## Honest limits

- This folder helps you write a proposal. It does not find you clients, and it does not make anyone buy.
- The checks are yours to run. An agent will write `pass` because it was told to; read the output yourself.
- It works in any agent that reads files: Claude Code, Codex, Cursor, Gemini CLI. Nothing in it depends on one vendor.
- Tested with the sample posting in this folder. Not tested against live job boards.

MIT licensed. See `LICENSE`.
