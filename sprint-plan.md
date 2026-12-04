# Sprint 15 plan

## Sprint goal
Improve reliability and useability of the app's link features. Get a better view on service, health, performance metrics and fix code quality

## Sprint backlog
- S01 (2 pts): Mand. bug fix. ix broken short links
- S16 (5 pts): Automates Ci, so we can test more freqent throught the sprint
- S23 (1 pt): Fixes a broken 404 page with very little effort and improves the user experience.
- S10 (2 pts): Provides better read info so service health is easier to monitor.
- S14 (3 pts): Fixes a performance problem affecting users with larger numbers of links.
- S11 (3 pts): Adds structured logging, making future problems easier to investigate.
- S08 (3 pts): Investigates Redis as a future storage solution without committing to a risky migration.
- S02 (5 pts): Adds custom aliases, giving users more control over their short links.

## Left out
- S12: a reason of at least five words
- S03: Rate limiting is valuable but other reliability improvements take priority this sprint.
- S04: Analytics storage requires significant effort and is not the highest priority.
- S05: Depends on S04, which is not included in this sprint.
- S06: Depends on S04, which is not included in this sprint.
- S07: Framework upgrade can wait until higher-value work is completed.
- S09: A 13-point high-risk migration is too large for this sprint.
- S12: Dark mode has lower business value than reliability improvements.
- S13: QR codes are useful but lower priority than selected features.
- S15: Local development improvements are less urgent than automated CI checks.

## Definition of Done
- All acceptance criteria for a story are met.
- Code is reviewed, tested, and passes automated checks where applicable.
- changes are documented where necessary and do not break existing functionality.

## Risks
- Performance improvements may require additional investigation if the underlying cause is more complex than expected.
- Team availability or unexpected bugs could reduce the number of completed story points.