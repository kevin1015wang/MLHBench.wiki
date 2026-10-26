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

Go to the event's Devpost page and go to "Manage" at the top of the page.

<img height="250" alt="SCR-20261025-pxgq" src="https://github.com/user-attachments/assets/25b5b5fc-3334-4757-bdd9-258ee40a254a" />

<img height="250" alt="SCR-20261025-pzfi" src="https://github.com/user-attachments/assets/326d44f5-e33d-4d64-a771-e15f96ed40e6" />

