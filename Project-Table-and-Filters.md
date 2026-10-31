# Project Table and Filters

The project table is the heart of Bench. This page is the reference for what's in it and how to slice it.

## The event header

At the top of an event you'll see:

- The event **logo and name**
- A **date badge** (hackathon start → end, or the judging-end date if no window is set)
- A **project count**
- **Edit Event** (opens the [event settings](Setting-Up-an-Event#4-optional-but-useful-edit-the-event))
- While the hackathon is running, a **time-remaining badge** with a progress percentage

<!-- 📸 SCREENSHOT [SHOT-08]: event header and toolbar (search, Filters, Run All Projects, view mode, Import CSV, Add Project) -->

## Toolbar

| Control | What it does |
| --- | --- |
| **Search projects…** | Filters by project name as you type. |
| **Filters** | Opens the filter menu (below). The number in parentheses is how many filters are active. |
| **Reset** | Clears all filters. Appears when something is filtered. |
| **Run All Projects / Run N Selected** | Starts AI reviews. See [Running AI Reviews](Running-AI-Reviews). |
| **Rerun Failed (N)** | Re-runs every failed, invalid, or errored project. |
| **View mode** | Switches between Default, Judging, and Review views. |
| **Import CSV / Export CSV** | Import in Default View; Export in Judging View. |
| **Add Project** | Adds a single project by hand. |

Your search and filter choices are remembered per event and are stored in the page URL, so you can bookmark or share a filtered view.

## Filters

Open **Filters** to combine any of these. Each option shows a count of how many projects match.

| Filter | Options |
| --- | --- |
| **MLH Prize Track** | Pick one or more tracks. Matches projects that opted into any of them. Has a search box when there are many tracks. |
| **Status** | Unprocessed, Processing (code review or prize review), Processed, Invalid (GitHub inaccessible or rule violation), Errored. |
| **Complexity** | Beginner, Intermediate, Advanced. |
| **Judged By** | A specific judge, or **Not judged yet**. |
| **Has GitHub** | Only projects with a GitHub link. |
| **MLH Prize Tracks Only** | On by default. Hides projects that didn't opt into any MLH track. Turn it off to see everything. |
| **Tech Stack** | Pick technologies found by the AI. Choose **Union (OR)** to match any, or **Intersection (AND)** to match all. Has a search box. |

## Columns

| Column | Notes |
| --- | --- |
| ☐ **Select** | Tick rows to run only those. |
| ⭐ **Favorite / 🚫 Unconsider** | Star to shortlist, ban icon to gray out a project. Both are shared with the whole event. |
| **Table** | Table number, editable in place. Sorts numerically. |
| **Status** | Icon with a tooltip. Warning icons appear next to the project name for similar or duplicate names, truncated repos, and commits outside the event window. |
| **Project** | Click the name to open the detail pane. |
| **Judged By** | Avatars of judges who've scored or noted the project. |
| **Links** | GitHub and Devpost icons for the project. |
| **Complexity** | AI rating: Beginner, Intermediate, or Advanced. |
| **Description Accuracy** | AI rating: how well the write-up matches the code. |
| **MLH Prize Tracks** | The tracks the team opted into, as tags. |
| **Notes** | Type notes in place. Autosaves. |
| **Actions** | **Run** or **Re-run** for that project. |

Click a column header to sort. Sorting by **Status** groups projects as processed → processing → invalid → errored → unprocessed.

> **Rows don't jump around while you edit.** The table holds its order while you're typing a note or changing a value, so a row won't disappear from under you mid-sentence.

In **Judging View** the column set switches to a smaller preset (see [Judging Flow](Judging-Flow#3-judge-at-the-tables-in-judging-view)).

## The project detail pane

Click any project to slide open its detail pane. On a laptop it takes most of the screen. On a phone it's full-screen.

<!-- 📸 SCREENSHOT [SHOT-09]: project detail pane top section (title, links, table box, timer, notes, complexity/accuracy cards) -->

From top to bottom:

1. **Header**: project name, status icon, ✏️ **edit project**, GitHub and Devpost icons, **Table** box, and **Run / Re-run**. Below it, who has judged the project and who else is viewing it right now.
2. **Judging Timer**: countdown with presets and a custom length.
3. **Judging Notes**: your notes (synced with the table).
4. **Warnings**: orange banner if the repo was truncated.
5. **Technical Complexity** and **Description Accuracy**: click each card to read the reasoning.
6. **Code Review**: the AI's written summary and **tech stack** tags.
7. **Prize tracks**: one card per opted-in track with the AI's verdict and explanation, sorted valid → invalid → processing → errored.
8. **Project Details**: the Devpost submission info (about the project, links, and all the extra fields from the CSV).
9. **Score bar** (pinned to the bottom): enter a whole-number score from 0 to 10.
10. **Copilot button** (floating, bottom right): copies a code-question prompt for GitHub Copilot Chat.

<!-- 📸 SCREENSHOT [SHOT-10]: project detail pane scrolled to prize tracks and Project Details, score bar visible -->

## Live collaboration

- Avatars in the top bar show who else is in the event.
- Avatars on a row or in a pane show who's looking at that project.
- Status changes, favorites, notes, and scores sync in real time. You don't need to refresh.
- The **bell icon** opens a notification drawer that collects info, success, warning, and error messages from the app.
