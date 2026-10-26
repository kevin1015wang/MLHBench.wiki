# Welcome to the MLHBench wiki!

This was originally built during the MLH Internal Hackathon 2025 by Wei He, Kevin Chen, and Ryan Lahlou (https://devpost.team/mlh/projects/13600). I went ahead and forked the original repo and continued adding more quality of life improvements through listening to the feedback from coaches and etc.

# Introduction

Bench is an AI-assisted judging and verification tool for large hackathons. It pulls events from MLH Core, ingests Devpost CSV exports into Supabase, and runs a multi-agent review over each submission to check GitHub access, hacking timeline, technical complexity, description accuracy, and prize eligibility. Judges get a real-time dashboard to search, filter, score, favorite, and deep-dive into projects.

Open the site at [mlhbench.kevindw.dev](mlhbench.kevindw.dev).

## Get Started

Create an account on [mlhbench.kevindw.dev](mlhbench.kevindw.dev) with Google. If you had a guest account that was non-Google account linked, you'll create a new account with the "Continue with Google" flow.

<img height="250" alt="SCR-20261025-pbka" src="https://github.com/user-attachments/assets/95cef22f-5390-4243-8736-1a9f27d0fe8d" />

## Attach Openrouter API Key

Bench will use your Openrouter API Key to call the gemini-flash-latest model to run AI checks on the projects. Create an Openrouter API key [https://openrouter.ai/settings/keys](https://openrouter.ai/settings/keys). 

Attach that key to your account at https://mlhbench.kevindw.dev/settings

<img height="250" alt="SCR-20261025-pjpf" src="https://github.com/user-attachments/assets/4dcb128e-33ee-4e85-8f41-b76f05c9fe4d" />

# Hackathon Workflow

## Get Devpost Project CSV

Go to the event's Devpost page and go to "Manage" at the top of the page. Then under the Metrics tab then select "Projects data" and "Include" for "Personally identifiable information".

<p>
  <img height="250" alt="SCR-20261025-pxgq" src="https://github.com/user-attachments/assets/25b5b5fc-3334-4757-bdd9-258ee40a254a" align="middle" />
  &nbsp;&nbsp;➡️&nbsp;&nbsp;
  <img height="250" alt="SCR-20261025-pzfi" src="https://github.com/user-attachments/assets/326d44f5-e33d-4d64-a771-e15f96ed40e6" align="middle" />
</p>

## Create a New Event in Bench

Create a new event on Bench by clicking on the "New Event" button at the top right of the Bench home page. 

<img height="250" alt="SCR-20261025-qcem" src="https://github.com/user-attachments/assets/4b40f852-ac81-42a6-b82d-e5f1fc79e2b3" />

**Follow the prompts on the pop-up.**

1. Drag the CSV file from Devpost into the first field
2. Chooses the Prize Categories column that contain the projects' MLH prize categories. Usually it's under the "Opt-in Prize Categories" column but if it's different choose the correct column.

   <img height="250" alt="SCR-20261025-qest" src="https://github.com/user-attachments/assets/b3633e5b-885d-40fc-9cfb-05ac6ee7d4b4" />

3. Click "Create Event"

## Set up Prize Categories

You'll need to register how the MLH prize categories are represented in the CSV file. However, Bench helps with that through the Prize Category Management page. Find it under your profile dropdown.

<table>
  <tr>
    <td><img height="250" alt="SCR-20261025-qqbn" src="https://github.com/user-attachments/assets/a066edc7-d4a4-4dc6-83f4-83872e4b9ca1" /></td>
    <td valign="middle" align="center">➡️</td>
    <td><img height="250" alt="SCR-20261025-qram" src="https://github.com/user-attachments/assets/3df4b5cc-d8e0-46e0-9449-7cc32758d358" /></td>
  </tr>
</table>

Most MLH tracks are pre-loaded, but you'll need to attach the prize categories from the DevPost to the MLH track. After importing the event's Devpost CSV into Bench and creating the event, 


If a track doesn't exist, click on "New Prize Category" at the upper right and follow the prompts.

