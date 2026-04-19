# GitHub Setup Guide — Language Learning Engine
*How to fork the template, make it private, and connect it to Claude*

---

## Overview

The template repository contains the full folder structure, context files, and system guides. You fork it (your fork is public for one moment), then immediately make it private. Everything you write stays on your own private repo. Claude reads and writes to it through the GitHub API or manually — your choice.

---

## Step 1 — Fork the Template Repo

1. Go to the template repository:
   `https://github.com/[ORIGINAL_USERNAME]/language-learning-engine`

2. Click **Fork** (top right)

3. On the fork screen:
   - Change the repo name to something personal, e.g. `german-diary` or `language-diary`
   - Uncheck "Copy the main branch only" if you want all branches
   - Click **Create fork**

Your fork is now public — but only for the next 30 seconds.

---

## Step 2 — Make Your Fork Private

1. Go to your forked repo on GitHub
2. Click **Settings** (top menu)
3. Scroll down to the **Danger Zone** section
4. Click **Change repository visibility**
5. Select **Make private**
6. Type the repo name to confirm
7. Click **I understand, make this repository private**

Your diary is now private. No one can see it.

---

## Step 3 — Understand the Folder Structure

```
/
├── context/
│   ├── ai_context_prompt.md        ← paste this into Claude each session
│   ├── learner_profile.md          ← your level, language, location
│   ├── danger_list.md              ← your personal recurring errors
│   └── acquired_structures.md     ← what grammar you've locked in
│
├── verbs/
│   └── verb_reference.md          ← starts with 4-5 verbs, grows gradually
│
├── library/
│   └── phrase_library.md          ← every corrected sentence, growing over time
│
├── diary/
│   ├── 2025-03-26.md              ← one file per day
│   ├── 2025-03-27.md
│   └── ...
│
├── system/
│   ├── language_learning_guide.md ← the full system guide (for sharing)
│   └── workflow.md                ← quick reference for the daily workflow
│
└── README.md                      ← overview of your setup
```

---

## Step 4 — Fill In Your Profile

Open `context/learner_profile.md` and fill in:

```markdown
# Learner Profile

**Target language:** German
**Native language:** Arabic
**Current level:** A1 (update this as you progress)
**Location:** [your city, country]
**Learning started:** [today's date]
**Active domains:** daily routine
**Next domain to open:** film/series description

## Notes
[anything else the AI should know about you]
```

---

## Step 5 — Connect Claude to Your Repo

You have two options. Choose based on how much setup you want.

---

### Option A — Manual (no setup, works immediately)

**How it works:**
At the end of each session, Claude generates a markdown block with all the file updates. You copy it and paste/commit to your repo manually.

**Setup:**
Nothing. Just paste `context/ai_context_prompt.md` into Claude at the start of each session and tell it: *"We are using manual GitHub sync."*

**At the end of each session Claude will give you:**
```
## Files to update — 2025-04-19

### diary/2025-04-19.md
[full corrected entry — paste as a new file]

### library/phrase_library.md
[new entries — paste at the bottom of the existing file]

### context/danger_list.md
[updated list — replace the existing file if changed]
```

**Pros:** Zero setup, works right now.
**Cons:** You have to commit manually after each session.

---

### Option B — Direct API (automatic, needs one-time token setup)

**How it works:**
Claude uses the GitHub API to read and write files directly. You don't touch the repo manually.

**One-time setup:**

1. Go to GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)**

2. Click **Generate new token (classic)**

3. Give it a name: `language-diary-claude`

4. Set expiration: 90 days or no expiration (your choice)

5. Select these scopes:
   - ✅ `repo` (full repo access — needed for private repos)

6. Click **Generate token**

7. **Copy the token immediately** — GitHub only shows it once.
   It looks like: `ghp_xxxxxxxxxxxxxxxxxxxx`

8. Open `context/ai_context_prompt.md` in your repo and add this line at the top:
   ```
   GITHUB_TOKEN: ghp_xxxxxxxxxxxxxxxxxxxx
   GITHUB_USERNAME: your-username
   GITHUB_REPO: your-repo-name
   ```

9. ⚠️ **Security note:** Your repo is private, so storing the token there is reasonably safe. But if you ever make the repo public accidentally, rotate the token immediately at github.com/settings/tokens.

**How to use it:**
Paste `context/ai_context_prompt.md` into Claude at the start of each session. Claude will fetch your context files automatically using the raw GitHub URL and commit updates at the end using the API.

**Pros:** Fully automatic. Claude reads your latest context every session. No manual commits.
**Cons:** Requires one-time token setup. Token expires and needs renewal.

---

## Step 6 — Starting Your First Session

1. Open a new Claude chat
2. Paste the entire contents of `context/ai_context_prompt.md`
3. Type: **"starting today's entry"**
4. Claude will show your danger list and today's new structure
5. Write your diary attempt
6. Follow the workflow

At the end, either:
- **Option A:** Copy the file update block Claude gives you and commit to GitHub
- **Option B:** Claude commits automatically

---

## Step 7 — Keeping Things Updated

After each session, these files may change:

| File | When it changes |
|------|----------------|
| `diary/YYYY-MM-DD.md` | Every session — new file each day |
| `library/phrase_library.md` | Every session — new entries added |
| `context/danger_list.md` | When a pattern disappears or a new one appears |
| `context/acquired_structures.md` | When something locks in or levels up |
| `verbs/verb_reference.md` | When AI detects you need a new verb's full conjugation |
| `context/learner_profile.md` | When your level changes — update manually |

---

## Sharing the System Without Sharing Your Diary

If you want to share the system with someone else:

1. Point them to the **original template repo** (not your fork)
2. They fork the template — not your repo
3. Their diary is completely separate from yours from the first commit

Your diary stays private. The system is public. That's the design.

---

## Troubleshooting

**Claude says it can't read my GitHub files:**
Make sure you're using the raw URL format:
`https://raw.githubusercontent.com/username/repo/main/filepath`
Not the regular GitHub URL — that returns HTML, not the file content.

**My token stopped working:**
Tokens expire. Go to github.com/settings/tokens and generate a new one. Update the token in `context/ai_context_prompt.md`.

**I accidentally made my repo public:**
Go to Settings → Change visibility → Make private immediately. Then go to github.com/settings/tokens and revoke your old token and generate a new one (the old one may have been seen).

**The folder structure got messy:**
That's fine — the system works as long as Claude can find the context files. The folder structure is a suggestion, not a requirement.
