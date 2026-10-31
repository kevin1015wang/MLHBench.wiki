# Prize Categories

Devpost stores prize opt-ins as free text, like *"Best Use of Gemini API"*. Bench needs to know that this text means a specific MLH track so it can filter projects by track and run the right AI check. The **Prize Categories** page is where that connection is made.

Find it under your **profile menu → Prize Categories**.

<table>
  <tr>
    <td>
      <a href="https://github.com/user-attachments/assets/a066edc7-d4a4-4dc6-83f4-83872e4b9ca1">
        <img width="420" alt="Profile dropdown with Prize Categories highlighted" src="https://github.com/user-attachments/assets/a066edc7-d4a4-4dc6-83f4-83872e4b9ca1" />
      </a>
    </td>
    <td>
      <a href="https://github.com/user-attachments/assets/3df4b5cc-d8e0-46e0-9449-7cc32758d358">
        <img width="420" alt="Prize Categories page with Add Existing highlighted" src="https://github.com/user-attachments/assets/3df4b5cc-d8e0-46e0-9449-7cc32758d358" />
      </a>
    </td>
  </tr>
</table>

## Key ideas

| Term | Meaning |
| --- | --- |
| **Prize category (track)** | One MLH prize, such as "Best Use of Gemini API". Most MLH tracks are **pre-loaded**. |
| **Slug** | The text a category is recognised by. A category can have several slugs, because every hackathon words the same prize slightly differently. |
| **Alias** | Another slug attached to an existing category. This is how you teach Bench that "Gemini API Prize" means "Best Use of Gemini API". |

## The usual routine (after creating an event)

1. Open **Prize Categories**.
2. Look for the **Missing Configuration** card. It lists prize names found on imported projects that don't match any category yet. If you don't see it, you're all set.
3. For each missing name, choose one:
   - **Add Existing**: attach it to an existing MLH track as an alias. *This is the one you want 90% of the time.*
   - **New Category**: it's a track Bench doesn't know yet, so create one (see below).
   - **Hide**: it isn't an MLH track (for example, a sponsor's own prize you don't judge). Hidden names are listed under **Hidden (N)** with an **Unhide** option.
4. Click **Sync Prize Tracks** (top right). Existing projects in the event were imported before you changed anything, so this re-reads each project's prize text and refreshes its tracks. A message tells you how many projects were updated.

<!-- 📸 SCREENSHOT [SHOT-11]: Missing Configuration card with the Add Existing dropdown open -->

> If a name stays unmatched, review runs will report **"configuration not found"** for that track instead of grading it.

## Creating a new category

Click **New Prize Category** (or **New Category** on a missing name, which pre-fills the form). Fields:

| Field | What to put |
| --- | --- |
| **Name** | Full name, for example *Best Use of Gemini API*. |
| **Slugs** | Comma-separated. The first one is the main (canonical) slug, and the others are aliases. Example: `best-use-of-gemini-api, Gemini API Prize`. |
| **Short Name** | Optional. Used for compact badges and the track filter, for example *Gemini API*. |
| **Keyword Pre-filter** | Optional, comma-separated words such as `gemini, generativeai, gemini-pro`. Bench searches the repo for these first. **If none are found, the track is marked invalid right away** without calling the AI. This saves time and money. Leave it blank to always run the AI check. |
| **System Prompt** | Plain-English instructions for the AI: what counts as real usage of this tech, and what to look for in the code. The more specific, the better the verdict. |

<!-- 📸 SCREENSHOT [SHOT-12]: New Prize Category dialog with the example values filled in -->

### Tips for good prompts and keywords

- Say what **real usage** looks like ("calls the Gemini API to generate output the user sees"), not just "uses Gemini".
- List package names, import paths, and SDK names as keywords. Keep them specific enough to avoid false matches.
- If a track keeps getting wrongly marked *invalid*, loosen the keywords. If it's too generous, tighten the prompt.

## Who can edit what

- **Admin** edits the shared (global) categories everyone sees.
- **Self-signup users** see all global categories plus their **own private** ones, which only they and their events use.
- **Guests** don't manage prize categories.
