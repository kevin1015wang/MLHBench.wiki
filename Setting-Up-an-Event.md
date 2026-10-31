# Setting Up an Event

An **event** in Bench is one hackathon: its projects, dates, judges, and results. Setting one up takes about five minutes.

## 1. Export the project CSV from Devpost

1. Go to the hackathon's Devpost page and click **Manage** at the top.
2. Open the **Metrics** tab and choose **Projects data**.
3. Set **Personally identifiable information** to **Include**.
4. Make sure **Sort by opt-in prize** is **unchecked**.
5. Download the CSV.

<p>
  <a href="https://github.com/user-attachments/assets/25b5b5fc-3334-4757-bdd9-258ee40a254a">
    <img width="600" alt="Devpost Manage page, Metrics tab" src="https://github.com/user-attachments/assets/25b5b5fc-3334-4757-bdd9-258ee40a254a" />
  </a>
</p>

⬇️

<p>
  <a href="https://github.com/user-attachments/assets/326d44f5-e33d-4d64-a771-e15f96ed40e6">
    <img width="600" alt="Devpost Projects data export options" src="https://github.com/user-attachments/assets/326d44f5-e33d-4d64-a771-e15f96ed40e6" />
  </a>
</p>

> **Why include PII?** Bench uses submitter names and emails to show the contact for each project. Without it, those fields come through empty.

## 2. Create the event

On the **Hackathon Events** page, click **New Event** (top right).

<a href="https://github.com/user-attachments/assets/4b40f852-ac81-42a6-b82d-e5f1fc79e2b3">
  <img width="700" alt="New Event button on the Bench home page" src="https://github.com/user-attachments/assets/4b40f852-ac81-42a6-b82d-e5f1fc79e2b3" />
</a>

In the pop-up:

| Field | What to do |
| --- | --- |
| **DevPost Projects CSV** | Drag in the file (CSV only, up to 10 MB). |
| **Prize Categories Column** | Pick the CSV column that lists each project's opted-in prizes. It's usually **Opt-in Prize Categories**. If your Devpost export names it differently, choose the right one. |
| **Event Name** | Name it however you like (for example, *Hack the Valley Hack Day*). |
| **Event Image** | Optional logo, up to 5 MB. |
| **Date** | Optional. The date judging ends. Used to sort events into *current* and *past*. |

<a href="https://github.com/user-attachments/assets/b3633e5b-885d-40fc-9cfb-05ac6ee7d4b4">
  <img width="700" alt="Choosing the prize categories column" src="https://github.com/user-attachments/assets/b3633e5b-885d-40fc-9cfb-05ac6ee7d4b4" />
</a>

Click **Create Event**. Bench imports every project and sends you to the event's project table. All projects start as **Unprocessed**.

<!-- 📸 SCREENSHOT [SHOT-02]: the New Event dialog fully filled in (CSV attached, column selected, name entered) -->

## 3. Connect the prize tracks

Right after creating an event, check that the prize names from Devpost are mapped to MLH tracks. Otherwise Bench can't tell which projects are in the running for which track. It's quick, and the full walkthrough is on **[Prize Categories](Prize-Categories)**.

## 4. Optional but useful: edit the event

Open an event and click the **Edit Event** badge next to the title (or use the edit icon on the events list).

| Setting | Why it matters |
| --- | --- |
| **Event Image** | Shows next to the event title. Leave empty to keep the current one. |
| **Hackathon Window** (Start and End) | Optional. If set, Bench checks every repo's commit history against this window and **flags** projects with commits outside it. If you leave it blank, the commit-timing check is skipped. |
| **Judging Ends** | Shows a judging-end date on the event and decides when the event moves to *Past events*. |
| **Prize Categories Column** | Change which CSV column holds prize opt-ins. |
| **Judges** | Invite co-judges by email (on events you own). See [Accounts and Access](Accounts-and-Access). |

<!-- 📸 SCREENSHOT [SHOT-03]: the Edit Event Details dialog showing the Hackathon Window and Judges sections -->

## 5. Add, edit, or re-import projects

All of this happens from the event's project table.

- **Add Project**: add a single project by hand. Fields: Project Name, Table Number, links (GitHub, Devpost, etc.), Contact Name, Contact Email, and Tracks. This is handy for late or walk-up submissions.
- **Edit a project**: open the project and click the pencil icon next to its title.
- **Import CSV**: re-upload a fresh Devpost export for the same event.
  > ⚠️ **Importing replaces everything.** Bench warns you: it deletes all existing projects for the event first, including their scores, notes, and AI results. Only re-import when you really mean to start over.
- **Table numbers**: type them straight into the **Table** column (or the Table box in a project's header). They're free text, and sorting handles `A2` and `A10` sensibly.

## 6. Finding and deleting events

- The **Hackathon Events** page splits events into **current** and **Past events**, and has a search box.
- Use the trash icon on an event to delete it. The dialog tells you how many projects will be deleted with it. Only the event's owner (or the admin, for admin events) sees edit and delete controls.

## Next step

[Run the AI reviews →](Running-AI-Reviews)
