# Submission

https://github.com/myhuyenbubevo/devops-lab-sprint-planning

## Files to commit

- [x ] `sprint-plan.md`: your sprint plan, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. What was your capacity in story points and how did you calculate it? Why not simply commit to the biggest number the stakeholder asked for?

**Your answer:**
The capacity of the story points was calculated where after the average velocity, availability and individual capacities are calculated. The average capacity of the group was 25 and we stuck to  that number instead of the cutomers 60 was due to what the group is capable of churning out at sprint 15

### Q2. Which stories did you leave out, and how would you explain that to the stakeholder in two sentences each? Which one hurt most?

**Your answer:**

- S05: Left out because it is highly dependent on S04, which already takes up a big place of our 25-point capacity. Once S04 is done in this sprint, we can build S05 right away next sprint.
- S06: Just like S05, this one depends on S04 being finished first, and we didn't have enough points left to fit both in safely. We will pick it up right after S04 is ready.
- S17: Left out because it depends on S16, which isn't in this sprint either. We need to finish S16 first before we can start working on S17.

### Q3. Paste the output of `python3 verify.py`. It must end with **ALL CHECKS PASSED**. Also include the two short answers from Part 4.

**Your answer:**

(capacity for this sprint: 25 points = average velocity 31 x availability 0.825)
== The plan is well formed ==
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