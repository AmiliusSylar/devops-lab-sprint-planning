# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `sprint-plan.md`: your sprint plan, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. What was your capacity in story points and how did you calculate it? Why not simply commit to the biggest number the stakeholder asked for?

**Your answer:**

My team's average velocity was 31 story points, calculated from the completed work in the previous three sprints (31, 28 and 34).

Team availability was 82.5%, calculated by dividing the total available working days by the total possible working days.

I multiplied the average velocity by availability (31 × 0.825 = 25.575) and rounded down, giving us a capacity of 25 story points.

I shouldn't simply commit to everything the stakeholder requests because that would mean promising more work than the team can realistically deliver. Planning around actual capacity helps us deliver reliably, and avoid carrying unfinished work into future sprints.

### Q2. Which stories did you leave out, and how would you explain that to the stakeholder in two sentences each? Which one hurt most?

**Your answer:**

S03 – Rate limiting: We prioritised other reliability improvements this sprint. We can revisit rate limiting once we have more capacity.

S04 – Click analytics storage: Implementing analytics storage requires a significant amount of work. We decided to prioritise smaller improvements with more immediate value.

S05 – Click analytics dashboard: This story depends on S04, which we haven't included. 

S06 – Click analytics CSV export: This also depends on S04, so implementing it makes no sense. We can consider it once that foundation is ready.

S07 – FastAPI upgrade: The upgrade is useful technical maintenance, but other improvements have higher priority right now. We can schedule it in a future sprint.

S09 – Redis migration: This is a 13-point, high-risk story that is too large for our current sprint. We've included the Redis investigation (S08) first so we can better understand the risks before committing to the migration.

S12 – Dark mode: Although itssmall at three points, its business value is lower than the other stories. Our capacity is already nearly full

S13 – QR codes: would be a useful addition, but they are not as urgent as the reliability and usability improvements selected. 

S15 – Docker development environment: Improving local development is worthwhile, but automated testing and code quality are higher priorities right now. 

S17 – Production deployment from CI: This depends on S16, which we've included in the sprint. However, adding deployment would push us beyond our available capacity, so we will plan it separately.

S18 – Link expiry date: This depends on S02, which we've selected, but adding another five points would exceed our capacity. We can build on the custom alias functionality in a later sprint.

S19 – Bulk CSV import: This feature has value, but it is less important than the improvements we've prioritised. We should focus on delivering the current commitments properly before expanding the scope.

S20 – API key authentication: Although authentication is important, it is an eight-point, high-risk story. We need to plan and assess it carefully before committing to it.

S21 – Paid plan billing: Billing depends on API key authentication (S20), so we cannot properly implement billing without completing that first. Both stories are high risk, and together they require 21 points, which would take up most of our capacity.

S22 – README and onboarding documentation: Documentation is important, but we prioritised functionality and technical improvements this sprint. We can update the documentation alongside the next round of development.

S24 – Accessibility review: Accessibility is important, but we had to prioritise other work within our limited capacity. We should schedule this review in a future sprint rather than forget about it.

The story that hurt most was probably (Paid plan billing). It has the highest business value and directly supports the revenue goal, so leaving it out is not an easy decision. However, without its authentication dependency and with both stories carrying high risk, promising billing this sprint would be foolish. Plus we want to make sure the app itself runs smoother first and foremost before we start charging for it. 

### Q3. Paste the output of `python3 verify.py`. It must end with **ALL CHECKS PASSED**. Also include the two short answers from Part 4.

**Your answer:**

(capacity for this sprint: 25 points = average velocity 31 x availability 0.825)
== The plan is well formed ==
PASS  sprint-plan.md has a '## Sprint backlog' with lines like '- S01 (2 pts): ...'
PASS  every story id exists in backlog.csv
PASS  no story appears twice
== The numbers ==
PASS  total points (24) do not exceed the capacity (25)
PASS  total points are at least 80% of capacity (>= 20)
PASS  no unsplit story is larger than 8 points (13-point stories must be sliced)
PASS  whole stories use the estimate from backlog.csv
PASS  a slice is never bigger than its parent story
PASS  at most one spike
== Priorities and dependencies ==
PASS  all 'must' stories are in the sprint: S01
PASS  every story's dependency is in the sprint AND listed before it
PASS  business value delivered (54) is at least 60% of the best possible (57)
== The conversation with the team ==
PASS  a Sprint goal of 10-40 words (one outcome, not a list of ticket ids)
PASS  '## Left out' explains at least 3 stories, each with a reason of 5+ words
PASS  nothing is both in the sprint and left out
PASS  '## Definition of Done' has at least 3 bullets
PASS  '## Risks' names at least 2 risks

ALL CHECKS PASSED (17/17)
