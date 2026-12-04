# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `sprint-plan.md`: your sprint plan, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. What was your capacity in story points and how did you calculate it? Why not simply commit to the biggest number the stakeholder asked for?

**Your answer:**
Our sprint capacity was 25 story points. I calculated the average velocity from the last three sprints: (31 + 28 + 34) / 3 = 31 points. therefore, team had 33 available person-days out of 40 possible person-days, by giving an availability of 0.825. when we do the further calculation i.e. 31 x 0.825 = 25.575, which we rounded down to 25 points.
We should not simply commit to the stakeholder's requested 60 points because our actual capacity is only 25 points. Committing to 60 would create an unrealistic expectation and increase the risk of unfinished work and reduced quality.


### Q2. Which stories did you leave out, and how would you explain that to the stakeholder in two sentences each? Which one hurt most?

**Your answer:**
- S05: Postponed because the analytics dashboard depends on completing S04 first.
- S06: Postponed because CSV export also depends on the analytics foundation in S04.
- S17: Postponed because production deployment depends on the CI pipeline in S16, which is not included.

The main part or most effective part will be S05 as Marketing wants the analytics dashboard for the launch. 

### Q3. Paste the output of `python3 verify.py`. It must end with **ALL CHECKS PASSED**. Also include the two short answers from Part 4.

**Your answer:**
PASS  sprint-plan.md has a '## Sprint backlog' with lines like '- S01 (2 pts): ...'
PASS  every story id exists in backlog.csv
PASS  no story appears twice
== The numbers ==
PASS  total points (25) do not exceed the capacity (25)
PASS  total points are at least 80% of capacity (>= 20)
PASS  no unsplit story is larger than 8 points (13-point stories must be sliced)
PASS  whole stories use the estimate from backlog.csv
PASS  a slice is never bigger than its parent story
PASS  at most one spike
== Priorities and dependencies ==
PASS  all 'must' stories are in the sprint: S01
PASS  every story's dependency is in the sprint AND listed before it
PASS  business value delivered (35) is at least 60% of the best possible (57)
== The conversation with the team ==
PASS  a Sprint goal of 10-40 words (one outcome, not a list of ticket ids)
PASS  '## Left out' explains at least 3 stories, each with a reason of 5+ words
PASS  nothing is both in the sprint and left out
PASS  '## Definition of Done' has at least 3 bullets
PASS  '## Risks' names at least 2 risks

ALL CHECKS PASSED (17/17)

Part 4:-

- "Why is billing not in the sprint? It is our revenue goal."
Billing depends on API key authentication, which needs to be done first. Both tasks are quite big, so we should plan them properly in a future sprint instead of rushing them.

- Can't you just add the dark mode, it is only three points?" 

We already have 25 points of work planned, which is our full capacity. Dark mode is not as important as fixing bugs and preparing the analytics features, so we can do it in another sprint.