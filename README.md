<p align="center"><img src="assets/banner.svg" alt="Scrum: Plan the Sprint With Real Constraints" width="100%"></p>

| | |
|-|-|
| **Time** | 60-75 min |
| **Cost** | free |
| **You need** | A text editor and Python 3 |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** the product owner wants 24 stories, but the team can only deliver about half. You work out how much the team can really do, pick and order the stories, and write down honestly what is left out and why.

| You start with | You finish with |
|----------------|-----------------|
| a backlog of 24 stories (over 100 points), the team's past velocity, and a list of constraints | a `sprint-plan.md` with a goal, an ordered backlog that fits, what is left out, a Definition of Done and risks, and a green `verify.sh` |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=d31addd3" width="300" alt="Stories moving onto a sprint board until the capacity line is reached"></p>

Monday, 09:30, sprint planning. You are Scrum Master and developer in one. The facts on the table:

- The product owner wants "everything by the launch", and a stakeholder asks for 60 points.
- The last three sprints delivered 31, 28 and 34 points.
- Maya is out for three days, and Sam has four days of other commitments.
- A P1 bug has been in production since Friday.
- Some stories depend on others, and two are 13 points: too big to trust.

> [!IMPORTANT]
> **Your mission**
> - Work out the sprint **capacity** from velocity and availability
> - Choose and order stories: the must-have first, dependencies respected, value maximised
> - Slice work that is too big, write a sprint **goal** and a **Definition of Done**
> - Say out loud what you are **not** doing and why

**Time:** 60-75 min | **Cost:** free | **You need:** a text editor and Python 3 (to run the checker)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **sprint** | a fixed period (here 10 working days) in which the team finishes a set of stories |
| **backlog** | the list of everything people want, in order of importance |
| **story** | one piece of work that gives users something, like "custom aliases for short links" |
| **story points** | a relative size of a story (a 5 is about 2.5 times a 2). Points are not hours: they compare stories with each other |
| **velocity** | how many points the team **completed** in a past sprint |
| **capacity** | how many points the team can honestly take in *this* sprint, given who is available |
| **product owner** | the person who decides what is most valuable and talks to the stakeholders |
| **sprint goal** | one sentence: the outcome the sprint is for |
| **Definition of Done** | the checklist a story must pass to count as finished (for example: reviewed, tested, deployed) |
| **dependency** | a story that cannot start before another one is finished |
| **spike** | a short time-boxed experiment to learn something, not to ship a feature |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Set the scene

Fork this repository and clone your fork. Three files hold the facts:

- `backlog.csv`: the 24 stories with type, business value (1-10), story points, dependencies, risk, and `must` (yes means it has to be in this sprint)
- `team.csv`: who is available how many days out of the ten days of the sprint
- `velocity.csv`: what the team committed to and **completed** in the last three sprints

Open them in a spreadsheet, or read them in the terminal (a CSV file is just text with commas between the columns; `column` lines them up, and `q` quits `less`):

```bash
column -s, -t team.csv
column -s, -t velocity.csv
cut -d, -f1,2,3 backlog.csv | column -s, -t      # id, title and type
cut -d, -f1,4,5,6,7,8 backlog.csv | column -s, -t   # id, value, points, depends_on, risk, must
```

**You should see** (the first lines of each):

```text
person  role       days_available  days_in_sprint
Maya    backend    7               10
Priya   backend    10              10

sprint     committed  completed
Sprint 12  34         31
Sprint 13  32         28

id   value  points  depends_on  risk  must
S01  10     2       low         yes
S02  9      5       low         no
```

In the last table an empty `depends_on` is simply skipped by `column`, so the row looks shorter: S01 and S02 depend on nothing.

You can also add `| less -S` at the end of a long one to scroll sideways.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Recon: read the room

<p align="center"><img src="assets/gifs/recon.gif?v=ec295936" width="300" alt="Animation: backlog.csv"></p>

1. Which stories are bugs? Which story is the `must`? Why is it the first thing you plan?
2. Draw the dependency chains. Which story blocks which? (Look at `depends_on`.) Which chain is the longest?
3. Which stories are `high` risk? What does risk change about when you want to do them?
4. Which stories have a 13-point estimate? What does a 13 tell you about how well the team understands it?
5. The backlog's total is more than 100 points. What does that mean for the stakeholder's "everything"?

> [!NOTE]
> **Predict** If the team commits to the number the stakeholder asked for (60 points), how many points do you think it will complete? Base your guess on `velocity.csv`: compare *committed* with *completed*.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Capacity: how much can we honestly take?

Calculate in your notes:

1. **Average velocity** = the mean of the *completed* column (not the committed one).
2. **Availability** = total days available divided by total days in the sprint.
3. **Capacity** = average velocity x availability, rounded **down**.

A worked example with **different** numbers: the last three sprints completed 20, 24 and 22 points, so the average is 22. Two people, one available 8 days out of 10 and the other 10 out of 10: that is 18 days out of 20, so availability is 0.9. Capacity is 22 x 0.9 = 19.8, rounded down to **19**. Now do the same with the files of this lab.

Write the three numbers and the result at the top of your plan. You should commit to between **80% and 100%** of capacity: less is wasteful, more is a promise you will break.

> [!NOTE]
> **Think** Why use the *completed* points of past sprints and not the committed ones? What does an estimate of 8 points mean: hours, days, or something else? Why do many teams avoid converting points into hours?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Build the sprint

Create `sprint-plan.md` with `nano sprint-plan.md` (`Ctrl+O`, `Enter` saves, `Ctrl+X` closes), with exactly these sections (the headings matter, the checker looks for them):

```text
# Sprint 15 plan

## Sprint goal
One or two sentences, 10 to 40 words, describing the outcome for users, not a list of ticket numbers.

## Sprint backlog
- S01 (2 pts): why it is first
- S16 (5 pts): why this one next
...

## Left out
- S12: a reason of at least five words
...

## Definition of Done
- at least three bullets

## Risks
- at least two bullets
```

**A method if you do not know where to start** (it is a recipe, not the answer):

<details>
<summary>Show the method</summary>

1. Write the `must` story first.
2. For the others, work out **value per point** (value divided by points): a 9-value story of 3 points beats a 9-value story of 13 points.
3. Go down your list from the best value per point. Before you add a story, check its `depends_on`: if the dependency is not in the plan, add that first (and count its points).
4. Skip stories that are too big (over 8 points) or that would need a risky chain you cannot finish. Stop when you are between 80% and 100% of capacity.
5. Run `python3 verify.py`, read what it says, adjust, and write the *reasons* in the notes. The checker accepts many different good plans.

</details>

Rules:

- Backlog lines look like `- S01 (2 pts): note`. List them **in the order you would work on them**. A story's dependency must appear **before** it and must be in the sprint.
- Include the `must` story.
- Total points: between 80% and 100% of your capacity.
- Stories over 8 points cannot go in whole. If you want one, **slice** it: use ids like `S09a (5 pts)` and `S09b (5 pts)` where each slice can be released on its own and is no bigger than the parent. Slicing is a skill, think about *vertical* slices (a thin piece of the whole feature) and not horizontal ones ("do the database part first"). For example, "export a report" can be sliced vertically into "export the last 7 days as a CSV file" (usable on its own) and "add date filters and PDF"; a horizontal cut would be "write the export query" and "write the export button", where neither is useful alone.
- At most one spike.
- Under **Left out**, list at least three stories with a reason you could say to the product owner.

Here is what the sections look like for a **different, made-up** team, so you can see the level of detail (do not copy it):

```text
## Sprint goal
Customers can book a table online and get a confirmation email, so the cafe stops taking bookings by phone.

## Sprint backlog
- B01 (2 pts): fixes the double-booking bug that is costing real customers today
- B03 (5 pts): the booking form; the other stories need it

## Left out
- B07: the loyalty points need the booking form first, and the form is not finished yet
```

> [!WARNING]
> **Break it** Run `python3 verify.py` early and often. Break your own plan on purpose: put a story before its dependency, go over capacity by one point, drop the must. Read how each failure is reported.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Defend it

Imagine the product owner reads your plan. Prepare for two questions:

1. *"Why is billing not in the sprint? It is our revenue goal."* Answer using dependencies and risk.
2. *"Can't you just add the dark mode, it is only three points?"* Answer using capacity and value.

Write the answers in your submission, 2 sentences each.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=c56ee742" width="300" alt="A terminal running the lab&#x27;s verify script and printing PASS lines, ending with ALL CHECKS PASSED"></p>

```bash
python3 verify.py
```

The checker re-computes capacity, validates dependencies and order, compares the value you deliver with the best possible selection, and checks that your goal, Left out, Definition of Done and Risks sections are real. It also runs automatically in your fork when you push.

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `sprint-plan.md`: your sprint plan, committed to the repo

**Questions to answer**

1. What was your capacity in story points and how did you calculate it? Why not simply commit to the biggest number the stakeholder asked for?
2. Which stories did you leave out, and how would you explain that to the stakeholder in two sentences each? Which one hurt most?
3. Paste the output of `python3 verify.py`. It must end with **ALL CHECKS PASSED**. Also include the two short answers from Part 4.
<!-- submission:end -->
