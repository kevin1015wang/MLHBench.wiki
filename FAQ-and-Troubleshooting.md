# FAQ and Troubleshooting

## Setup and sign-in

**I can sign in, but AI reviews won't run.**
Self-signup users need an OpenRouter key. Add one under **profile menu → Settings** ([Getting Started](Getting-Started#3-add-your-openrouter-api-key)). If you're a judge on someone else's event, the *owner's* key must be set.

**I don't see my event.**
Events only appear for people who own them or were invited. Ask the owner to add your Google email under **Edit Event → Judges**. If you used to have a guest login, that's a different account from your Google one.

**I don't see New Event, Settings, or Prize Categories.**
Those depend on your account type. See [Accounts and Access](Accounts-and-Access).

**"Your Google email address must be verified."**
Use a Google account whose email is verified, or a different one.

## Importing

**The import says required columns are missing, or fields are empty.**
Re-export from Devpost with **Personally identifiable information** set to **Include** and **Sort by opt-in prize** **unchecked** ([steps](Setting-Up-an-Event#1-export-the-project-csv-from-devpost)).

**The prize track tags look wrong or are empty.**
Check you picked the right **Prize Categories Column** (Edit Event lets you change it). Then fix any unmatched names on [Prize Categories](Prize-Categories) and click **Sync Prize Tracks**.

**I re-imported and lost my scores and notes.**
Importing replaces all projects for that event, and the dialog warns about it. There's no undo, so export a CSV first if you're unsure.

## AI reviews

**A project says "Invalid: GitHub Inaccessible".**
The team didn't submit a repo, the link is wrong, or the repo is private. Ask the team to make it public, fix the link with **Edit project**, then **Re-run**.

**A project says "Errored".**
Usually a temporary AI or network issue. Click **Re-run**, or use **Rerun Failed** for all of them.

**Run All didn't run some projects.**
It skips projects with no MLH prize track, and ones already marked GitHub-inaccessible. It also respects your current filters.

**A project shows a warning about commits outside the event window.**
The first commit is before the event started or the last is after it ended. The project is still fully reviewed, so use your judgment. If you don't want these checks, clear the **Hackathon Window** in Edit Event.

**The review says the repo was truncated.**
The repo was too large for the AI to read all of it. Results come from part of the code, so verify anything important by hand.

**A track is marked invalid but the team clearly used the tech.**
Open the prize card and read the explanation. Then check the category's **Keyword Pre-filter** (it may be too narrow) and **System Prompt** on [Prize Categories](Prize-Categories), and re-run.

## Judging

**Where do I enter the score?**
Open the project. The **Score** bar is pinned at the bottom of the pane (whole numbers, 0–10).

**Why can't I see a project in Judging View?**
Judging View only lists projects with at least one MLH prize track, and your active filters still apply. Click **Reset** or turn off conflicting filters.

**Review View is empty.**
It shows **favorited** projects grouped by MLH track. Star some projects first.

**Someone else changed my favorite or unconsidered flag.**
Favorites and unconsidered flags are shared with everyone on the event, so a co-judge can change them too.

**My notes aren't saving.**
Notes autosave a moment after you stop typing, and a save indicator confirms it. If you're offline, reconnect and edit again.

## Mobile and display

**How do I zoom into screenshots in this wiki?**
Click or tap an image to open it full size.

**The table is cramped on my phone.**
Use **Judging View**, which has fewer columns, and open projects in the full-screen detail pane.

**Dark mode?**
Use the sun/moon toggle in the top bar.

## Still stuck?

Reach out to the Bench maintainer and include what you clicked, what you expected to happen, and what happened instead. A screenshot of the project's status tooltip helps a lot.
