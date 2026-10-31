<a href="https://github.com/user-attachments/assets/abb0e3f3-e21e-43ec-b60b-52b9cfd09839">
  <img width="900" alt="Bench banner" src="https://github.com/user-attachments/assets/abb0e3f3-e21e-43ec-b60b-52b9cfd09839" />
</a>

# Welcome to the MLHBench wiki

**Bench** is an AI-assisted judging and verification tool for large hackathons. You give it a Devpost export, and it checks every submission for you (is the GitHub repo real, was it built during the event, how complex is it, does the description match the code, and does it actually use the sponsor tech it opted into). Then it gives judges one place to search, filter, take notes, score, and rank projects.

Open the app: **[mlhbench.kevindw.dev](https://mlhbench.kevindw.dev)**

It was originally built at the MLH Internal Hackathon 2025 by Wei He, Kevin Chen, and Ryan Lahlou ([Devpost](https://devpost.team/mlh/projects/13600)). This version is a fork that keeps improving based on coach feedback.

## The whole flow in one minute

```text
Sign in  →  Add OpenRouter key  →  Create event from Devpost CSV  →  Map prize tracks
                                                                          │
   Export results  ←  Rank favorites  ←  Judge (notes + score)  ←  Run AI reviews
```

1. **[Get started](Getting-Started)**: sign in with Google and add your OpenRouter key.
2. **[Set up an event](Setting-Up-an-Event)**: upload the Devpost CSV and connect prize tracks.
3. **[Run the AI reviews](Running-AI-Reviews)**: one click verifies every project.
4. **[Judge](Judging-Flow)**: favorite, take notes, score, rank, export.

## All pages

| Page | What's in it |
| --- | --- |
| [Getting Started](Getting-Started) | Sign-in, account types, OpenRouter key |
| [Setting Up an Event](Setting-Up-an-Event) | Devpost CSV, new event, edit event, invite judges, add or re-import projects |
| [Running AI Reviews](Running-AI-Reviews) | What the AI checks, statuses, warnings, re-running |
| [Judging Flow](Judging-Flow) | The step-by-step judging process, including Judging View and Review View |
| [Project Table and Filters](Project-Table-and-Filters) | Every column, filter, view mode, and the project detail pane |
| [Prize Categories](Prize-Categories) | Mapping Devpost prize names to MLH tracks, keywords, and AI prompts |
| [Accounts and Access](Accounts-and-Access) | Admin, self-signup, and guest accounts; inviting judges; AI run quotas |
| [FAQ and Troubleshooting](FAQ-and-Troubleshooting) | Common problems and quick answers |

## Tips for navigating the app

- The **top bar** has a breadcrumb (Events → your event → project), the theme toggle (light and dark), notifications, and your profile menu.
- Your **profile menu** (top right) is where Prize Categories, Settings, and Manage Guests live, depending on your account type.
- Avatars in the top bar show who else is looking at the same event right now.

<!-- 📸 SCREENSHOT [SHOT-01]: events list page ("Hackathon Events") showing current and past events and the New Event button -->
