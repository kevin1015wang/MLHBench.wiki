# Getting Started

You only do this once.

## 1. Sign in

Go to [mlhbench.kevindw.dev](https://mlhbench.kevindw.dev) and choose **Continue with Google**. Your Google email must be verified.

<a href="https://github.com/user-attachments/assets/95cef22f-5390-4243-8736-1a9f27d0fe8d">
  <img width="700" alt="Sign-in screen with the Continue with Google button" src="https://github.com/user-attachments/assets/95cef22f-5390-4243-8736-1a9f27d0fe8d" />
</a>

*(Click any screenshot in this wiki to open it full size.)*

> **Got an email and password instead?** The sign-in page also has an **or** form for *guest* accounts. Guest accounts are created by the Bench admin for people who are helping judge an event. If you signed in with a guest account before, signing in with Google creates a **new** account. See [Accounts and Access](Accounts-and-Access).

## 2. Know which kind of account you have

| Account | How you get it | What you can do |
| --- | --- | --- |
| **Self-signup user** | Sign in with any Google account | Create your own events, invite judges by email, keep private prize categories, run AI reviews with your own OpenRouter key |
| **Guest** | Created by the Bench admin (email and password) | Judge the events you were given access to. AI runs come out of a fixed quota |
| **Admin** | The site owner | Manages the shared events, global prize categories, and guests |

Most coaches are **self-signup users** or are **invited judges** on someone else's event. Details are in [Accounts and Access](Accounts-and-Access).

## 3. Add your OpenRouter API key

Bench runs its AI reviews through [OpenRouter](https://openrouter.ai). You bring your own key so the cost of reviews goes to your account.

1. Create a key at [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys).
2. In Bench, open your **profile menu → Settings**.
3. Paste the key (it starts with `sk-or-v1-`) and click **Save**.

<a href="https://github.com/user-attachments/assets/4dcb128e-33ee-4e85-8f41-b76f05c9fe4d">
  <img width="700" alt="Settings page with the OpenRouter API key field" src="https://github.com/user-attachments/assets/4dcb128e-33ee-4e85-8f41-b76f05c9fe4d" />
</a>

Good to know:

- The key is **encrypted** and never shown again. Afterwards you only see the last 4 characters and a green **Connected** badge.
- To change it, paste a new key into **Replace key**.
- AI reviews on an event are **always billed to the event owner's key**, even when a judge you invited clicks Run.
- Until a self-signup user adds a key, AI reviews won't run. Browsing and judging still work.

## Next step

[Set up your first event →](Setting-Up-an-Event)
