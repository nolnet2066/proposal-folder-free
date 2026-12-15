# 01_opportunity - read the job, decide fit

One job: turn a raw job posting into a one-page read of what the client actually wants and whether you should bid at all.

## Inputs
- Working (this run): `input/job-post.md` (paste the posting here, verbatim, including the budget line if there is one)
- Reference (every run): `../../_shared/profile.md` (what you do, what you refuse, your floor price)
- Reference (every run): `../../_shared/rules.md` (the bid/no-bid rules)
- Example (optional): `examples/` (one real posting and one good output from a run worth matching)

Do NOT load: `../02_draft/` or `../03_polish/`. This stage decides whether they run at all.

## Process
1. If `input/job-post.md` is missing or under 40 words, stop and say so.
2. Copy `../../_templates/opportunity.md` to `output/opportunity.md` and fill every field.
3. Quote the client's own words for the pain. If the posting does not state a pain, write `pain not stated` rather than inventing one.
4. Give a fit of green, amber or red against `rules.md`. Do not soften a red.
5. State one number: your price for this job, and how you got there from `profile.md`.

## Outputs
- `output/opportunity.md`
- `output/check.md`

## Check
You read `output/opportunity.md` aloud and answer three questions: is the pain the client's own words, is the price a number you will honour, and does the fit match the rules file. Write `pass` or `fail: <why>` as the first line of `output/check.md`.

A red fit ends the run here. That is a pass, not a failure.
