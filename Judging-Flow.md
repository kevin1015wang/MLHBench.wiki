# Judging Flow

This is the day-of workflow, from "the AI has finished" to "here are my winners per track". Each step uses a different part of the app, and you can mix them, but this order works well.

```text
1. Triage  →  2. Favorite  →  3. Visit tables & score  →  4. Rank per track  →  5. Export
 (Default      (star the         (Judging View: notes,        (Review View:        (CSV)
  View)         contenders)       scores, timer)               drag to order)
```

Bench has three **view modes**, switched from the dropdown in the toolbar (**Default View**, **Judging View**, **Review View**). Bench remembers the view you were using for each event.

<!-- 📸 SCREENSHOT [SHOT-05]: the View Mode dropdown open showing Default / Judging / Review -->

---

## 1. Triage in Default View

Goal: cut a few hundred submissions down to the ones worth your time.

1. Open the event. Make sure the reviews are done (see [Running AI Reviews](Running-AI-Reviews)).
2. Use **Search**, **Filters**, and column sorting to narrow things down. Ideas:
   - **MLH Prize Track**: show only projects that opted into the track you're judging.
   - **Complexity**: *Advanced* first, or hide *Beginner*.
   - **Status**: look at **Invalid** and **Errored** to see what needs a manual look.
   - **Tech Stack**: find who used a specific tool (switch between *Union (OR)* and *Intersection (AND)*).
   - **Has GitHub**: drop projects with no repo.
3. Open a project (click its name) to read the AI summary, the prize-track verdicts, the Devpost description, and the team's links.
4. Use the **Ban** icon next to the star (**Unconsider**) on projects that are clearly out, for example an ineligible or duplicate submission. They turn gray and faded so they stop distracting you. Click again to **Reconsider**.

Full filter and column details are on [Project Table and Filters](Project-Table-and-Filters).

## 2. Favorite your contenders

Click the **star** next to a project (in the table or on a Review card) to favorite it.

- Favorites are **shared with everyone on the event** and update live, so co-judges see the same shortlist.
- Only favorited projects show up in **Review View** for ranking.

## 3. Judge at the tables in Judging View

Switch to **Judging View**. It's a stripped-down layout meant for walking the room, whether on a laptop or a phone:

- Shows only projects that opted into at least one MLH prize track.
- Columns: **Favorite/Unconsider**, **Table**, **Status**, **Project**, **Links**, **Judged By**, **MLH Prize Tracks**, and **Notes**.
- Rows with **no notes yet** are highlighted in yellow, which makes it easy to see who you haven't visited.

<!-- 📸 SCREENSHOT [SHOT-06]: Judging View with a few rows, some highlighted yellow, notes column visible -->

**Take notes in the table.** Type into the **Notes** cell. It saves automatically as you type, and a small save indicator confirms it.

**Open the project for the full picture.** Click a project to open the side pane, which contains:

| Part | What it's for |
| --- | --- |
| **Judging Timer** | A countdown for a pitch. Pick **1m / 2m / 3m / 5m** or a **Custom** length (up to 99 minutes), then **Start**, **Pause/Resume**, or **Reset**. When it hits zero it plays an alarm and the card turns red. Click **Stop Alarm** to silence it. |
| **Judging Notes** | A bigger notes box, synced with the table. Write what you saw and heard during the demo. The prize-category AI can use these notes as extra context if you re-run the review. |
| **Score** | The footer bar at the bottom. Enter a **whole number from 0 to 10**. It autosaves. |
| **Table** | Type or fix the project's table number. |
| **Copilot button** | The round button at the bottom right copies a ready-made prompt about the project. Paste it into GitHub Copilot Chat (a toast has an **Open Copilot** shortcut) to ask follow-up questions about the code. |

**Who judged what.** Whenever you save a score or notes, you're recorded as a judge on that project. The **Judged By** column shows the avatars, and the **Judged By** filter lets you find projects **Not judged yet**, which is great for splitting work between judges.

> Several judges can have the same project open at once. You'll see avatars and a note like *"Sam is also viewing this project"*.

## 4. Rank per prize track in Review View

Switch to **Review View** once you've favorited your contenders.

- You get **one column per MLH prize track** that has entries in this event.
- Each column lists **your favorited projects in that track**. Cards show the title, your score (like `8/10`), the track tags, and your notes (long notes collapse with **Show more**).
- **Drag the handle** (⋮⋮) on a card to reorder. Put projects **above the divider** to rank them (#1, #2, …). Anything **below the divider** is "Unranked favorites".
- Rankings **save automatically**.
- If a project is ranked **#1 in more than one track**, a ⚠️ icon appears on it. It's a nudge to decide which track it should actually win.
- Click a card's title to open the detail pane. Click its star to remove it from favorites.

<!-- 📸 SCREENSHOT [SHOT-07]: Review View with two or three prize track columns, ranked cards above the divider -->

## 5. Export the results

In **Judging View**, the toolbar's import button becomes **Export CSV**. It downloads what you currently see (so filters apply) as `projects-export-YYYY-MM-DD.csv`, including:

Project title, GitHub and Devpost links, **Score**, **Table Number**, **Notes**, complexity, description accuracy, **prize tracks plus the AI verdict for each track**, tech stack, team size, project description, "built with", demo and try-it-out links, and the submitter's name and email.

---

## Quick checklist for judging day

- [ ] OpenRouter key saved ([Getting Started](Getting-Started))
- [ ] Event created, prize tracks mapped ([Prize Categories](Prize-Categories))
- [ ] Hackathon Window set if you want commit-timing warnings
- [ ] Co-judges invited ([Accounts and Access](Accounts-and-Access))
- [ ] **Run All Projects** finished; errored ones re-run
- [ ] Unconsidered the ineligible, starred the contenders
- [ ] Notes and scores entered at the tables
- [ ] Ranked each track in Review View
- [ ] Exported the CSV
