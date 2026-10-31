# Accounts and Access

Bench has three kinds of accounts. What you see in the app depends on which one you have.

| | **Admin** | **Self-signup user** | **Guest** |
| --- | --- | --- | --- |
| How you sign in | Google (the site owner's email) | Google (any verified account) | Email and password from the admin |
| Create events | ✅ | ✅ | ❌ |
| Edit and delete events | ✅ (admin-owned events) | ✅ (events you own) | ❌ |
| Invite others to an event | Gives guests access | Invites judges by email | n/a |
| Run AI reviews | ✅ unlimited | ✅ with your own OpenRouter key | ✅ limited by a quota; selected projects only |
| Prize Categories page | ✅ global categories | ✅ your own private ones | ❌ |
| Settings (OpenRouter key) | n/a | ✅ | ❌ |
| Manage Guests page | ✅ | ❌ | ❌ |

## Inviting judges to your event (self-signup users)

1. Open your event and click **Edit Event**.
2. Scroll to **Judges**, type a teammate's email, and click **Invite**.
3. They sign in with **Google using that same email** and the event appears in their list.
4. To remove someone, use the remove button next to their name.

Keep in mind:

- Judges see and judge the event's projects. Only you (the owner) can edit or delete the event.
- **AI reviews they start are billed to your OpenRouter key.**
- Their scores and notes show up under **Judged By**, so you can split the list and see who's covered what.

## Guest accounts (admin only)

Guests are for helpers who don't need their own events, such as volunteers who just score projects.

1. Profile menu → **Manage Guests**.
2. **New Guest**: enter an email. Bench generates a password and shows it **once**, so copy it and send it to them.
3. From the guest list the admin can:
   - Grant or remove access to specific events
   - Set the guest's **AI run quota** (how many reviews they can start)
   - **Reset the password**
   - **Delete** the guest
4. The guest signs in using the **or** form on the sign-in page.

Guests can't use **Run All Projects**. They can select specific rows and run those, and each run uses up quota. When the quota is gone, Bench says *"AI run quota exceeded"* and they need the admin to top it up.

<!-- 📸 SCREENSHOT [SHOT-13]: Manage Guests page with a guest row (event access, quota, reset, delete) -->

## Switching accounts

If you previously used a guest login and now sign in with Google, you get a separate account. Events and judging history don't carry over between the two. Ask the event owner to invite your Google email if you need access.
