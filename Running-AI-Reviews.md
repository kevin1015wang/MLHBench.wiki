# Running AI Reviews

Bench's reviewer looks at every project the way a very patient teaching assistant would, and writes down what it finds so you don't have to open 200 GitHub repos.

## What gets checked

Each project goes through these steps in order:

| # | Check | What it does |
| --- | --- | --- |
| 1 | **GitHub access** | Confirms the project has a GitHub link and that the repo exists and is public. |
| 2 | **Hacking timeline** | Looks at the repo's first and last commit dates and compares them to the event's **Hackathon Window** (if you set one). |
| 3 | **Code review** | Reads the repo's code and produces: a **tech stack** list, a **technical complexity** rating (*Beginner*, *Intermediate*, *Advanced*) with an explanation, and a **description accuracy** rating (*Low*, *Medium*, *High*) that says how well the Devpost write-up matches the real code. |
| 4 | **Prize category review** | For every MLH track the team opted into, decides **valid** or **invalid** and explains why. A quick keyword search runs first, so if the sponsor's tech isn't in the repo at all, the track is marked invalid without spending AI tokens. |

Anything the judge wrote in the **Judging Notes** (for example, things said during the demo) is also given to the reviewer as extra context for the prize checks.

## Starting a review

| Where | Button | What it runs |
| --- | --- | --- |
| Project table, toolbar | **Run All Projects** | Every project in the current view that has at least one MLH prize track and doesn't have an inaccessible GitHub repo |
| Project table, toolbar | **Run N Selected** | Only the rows you ticked (the button changes when you select rows) |
| Project table, toolbar | **Rerun Failed (N)** | Everything currently failed, invalid, or errored. Only appears when there are some |
| A table row | **Run** or **Re-run** | One project |
| Project detail pane (top right) | **Run** or **Re-run** | The project you're viewing |

While projects run, a progress panel appears over the table and each row's status updates live. You can keep working, and everyone on the event sees the updates in real time.

<!-- 📸 SCREENSHOT [SHOT-04]: project table mid-run showing the processing panel and a mix of status icons -->

> **Heads up:** Run All uses the **current filters**. Filter first if you only want to process part of the list.

> **Cost:** Reviews are billed to the event owner's OpenRouter key. Re-running a project runs the whole review again from scratch and replaces its previous results.

## Understanding statuses

| Status | Meaning |
| --- | --- |
| **Unprocessed** | Imported, not yet reviewed. |
| **Processing: Code Review** | Steps 1–3 are running. |
| **Processing: Prize Category Review** | Step 4 is running. |
| **Processed** | Everything finished. Results are ready. |
| **Invalid: GitHub Inaccessible** | No repo link, or the repo wasn't found or isn't public. The AI review stops here. |
| **Errored** | Something unexpected broke (a network hiccup, an AI error). Try **Re-run**. |

Hover over a status icon to see the message behind it.

### Warnings you may see (these don't block the review)

- **Commits outside the event window:** the repo's first commit is before the event started, or the last commit is after it ended. The project still gets a full AI review so you have the facts, and the warning explains which side was missed. Use your judgment: a repo that existed before the event might still have been built entirely during it.
- **Repository content truncated:** the repo was too big for the AI to read in full, so the code review and prize analysis are based on part of the code. Treat those results as less certain.
- **Similar or duplicate project name:** another project in the event has a very similar name, which can mean a duplicate submission.

## Reading the results

Click any project to open its detail pane (see [Project Table and Filters](Project-Table-and-Filters#the-project-detail-pane)). Results are laid out as:

- **Technical Complexity** and **Description Accuracy** cards. Click to expand the explanation.
- **Code Review**, a written summary plus **tech stack** tags.
- **Prize tracks**: one card per track, with a status icon (green check for *valid*, orange question mark for *invalid*, spinner while processing, red X for *errored*) and the AI's explanation of how the sponsor tech is, or isn't, used.

> **The AI is an assistant, not the judge.** "Invalid" means the reviewer didn't find convincing evidence in the code. Read its explanation and verify with the team when it matters.

## Next step

[Start judging →](Judging-Flow)
