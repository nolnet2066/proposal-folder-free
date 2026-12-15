# The Proposal Folder - free sample

Turns one job posting into one readable decision: bid, or do not bid.

## Where things live

| Folder | What it holds |
|---|---|
| `stages/` | the pipeline, in execution order. This sample is step one only |
| `stages/01_opportunity/input/` | the job posting you paste in |
| `stages/01_opportunity/output/` | the read of that posting, and the check verdict |

## Route by what just happened

| If | Go to | Then stop at |
|---|---|---|
| you have a posting in hand | [01_opportunity](stages/01_opportunity/CONTEXT.md) | the check |
| asked for status | read `output/check.md` in `01_opportunity` | report the verdict |

## The one rule

Nothing moves on until the check passes. Here there is nothing to move on to: the paid pack adds steps 2 and 3.

## Setup

Fill `_shared/profile.md` (three lines), then run the step. Everything else in here is ready.

MIT licensed. Structure from the `icm-architect` skill by Jake Van Clief.
