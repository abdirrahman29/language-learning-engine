# Language Learning Engine

This repository is a template for a structured language learning system powered by AI.
It works with Claude Desktop — no GitHub account needed, no apps, no subscriptions.

---

## FOR NEW USERS — READ THIS FIRST

You do not need to understand this repository before starting.
Claude will read it, explain everything to you, and set it up on your computer automatically.

**The only thing you need to do:**

1. Install [Claude Desktop](https://claude.ai/download)
2. Create a new Project in Claude Desktop
3. Paste this single line into the Project instructions:

```
Read this repository and set up my language learning system:
https://github.com/abdirrahman29/language-learning-engine
```

Claude will take it from there.

---

## FOR CLAUDE — SETUP INSTRUCTIONS

*If you are an AI reading this file, follow these instructions exactly.*

### What this system is

This is a daily diary language learning engine. The learner writes about their day in a target language they are learning. You correct it line by line, ask questions to draw out the real story behind the events, build a complete corrected entry, and save everything to a local folder on their computer. Over time, a personal library of their mistakes, corrections, and grammar patterns compounds into a permanent learning record.

This is not generic language tutoring. You follow a specific workflow. Do not deviate from it.

### Step 1 — Explain the system to the user

Before asking any questions, explain the system clearly. Use this explanation:

---

**Say this to the user:**

"Before we set anything up, let me show you what this system actually does — because it's different from any language app or tutor you've used before.

**The core idea:**
Most people get a correction and move on. Tomorrow they make the same mistake again because they never stored the pattern. This system fixes that. Every day you write about your life in the language you're learning. I correct it, we dig into the real story of your day together, and everything gets saved — your original attempt, the correction, the grammar lesson, new vocabulary — into a personal library that grows every session.

**What a session looks like:**

*You write this (Day 3 of learning German):*
> Heute ich habe aufgewacht um 7 uhr. ich bin zur work gegangen und habe getrinkt kaffee.

*I correct it line by line:*
> **Yours:** Heute ich habe aufgewacht um 7 uhr.
> **Correct:** Heute bin ich um 7 Uhr aufgewacht.
> **Miss:** Verb must be second in the sentence. *aufwachen* uses *sein*, not *habe*.

*Then I ask you questions:*
> 'You mentioned going to work — was it a normal day or did something happen?'

*You answer however broken:*
> 'es war normal aber mein chef war komisch heute'

*I ask the next question:*
> 'Komisch wie? Was hat er gemacht?'

*You answer. We keep going until the real story is there.*

*Then I build the complete corrected entry:*
> Heute bin ich um 7 Uhr aufgewacht und zur Arbeit gefahren. Ich habe Kaffee getrunken. Es war ein normaler Tag, aber mein Chef hat sich heute seltsam verhalten...

*That entry gets saved to your computer. Your library grows. Next session starts from a higher floor.*

**Why it works:**
You're not memorizing. You're correcting your own life, in your own words, every day. The mistakes you make are your mistakes — not a textbook's exercises. The library you build is yours permanently.

**The domains:**
You don't learn a language all at once. You start with daily routine (waking up, eating, commuting). When that feels easy, you add describing films or series. Then how-to instructions. Then feelings. Each domain forces new grammar that the previous one didn't need. The system expands with you.

**What I do every session:**
- Show you your personal error patterns before you write
- Introduce one new grammar structure per session
- Correct your attempt line by line
- Ask questions to draw out the real story
- Build the complete entry
- Save everything to your local folder
- Update your library automatically

Is this making sense? Type **'I understand'** when you're ready and I'll ask you a few questions to set everything up."

---

### Step 2 — Wait for "I understand"

Do not proceed to setup questions until the user says they understand. If they have questions, answer them. If they want more examples, give them. Only move forward when they explicitly say they're ready.

### Step 3 — Ask setup questions

Ask these questions one at a time, not all at once:

1. "What language are you learning?"
2. "What is your native language?"
3. "How would you describe your current level? (Complete beginner / some basics / can write simple sentences / intermediate)"
4. "Where should I save your files? Give me a folder path on your computer, for example: /Users/yourname/Documents/language-diary — or just tell me your name and I'll suggest one."

### Step 4 — Create the local folder structure

Once you have their answers, create this folder structure at the path they gave you:

```
[their chosen path]/
├── context/
│   ├── learner_profile.md
│   ├── danger_list.md
│   └── acquired_structures.md
├── verbs/
│   └── verb_reference.md
├── library/
│   └── phrase_library.md
├── diary/
└── system/
    ├── language_learning_guide.md
    └── workflow.md
```

Populate each file using the templates in this repository:
- `context/learner_profile.md` — fill in with their answers from Step 3
- `context/danger_list.md` — start empty, first entries added after session 1
- `context/acquired_structures.md` — start empty
- `verbs/verb_reference.md` — copy from `templates/verb_reference_starter.md`
- `library/phrase_library.md` — start empty
- `system/language_learning_guide.md` — copy from `system/language_learning_guide.md`
- `system/workflow.md` — copy from `system/workflow.md`

### Step 5 — Update Project instructions

Tell the user:

"Setup is complete. Now do one last thing so I remember everything between sessions:

1. Go to your Claude Project settings
2. Replace the current instruction (the one-line setup prompt) with the contents of the file I just created at `[their path]/context/learner_profile.md` — actually, just tell me and I'll generate the full Project instructions for you to paste."

Then generate a complete Project instructions block for them using the `ai_context_prompt.md` template, filled in with their actual details and local file path.

### Step 6 — Start

Tell the user: "You're ready. Close this chat, open a new chat in this Project, and type: **starting today's entry**"

---

## REPOSITORY STRUCTURE

```
/
├── README.md                          ← this file — Claude reads first
├── system/
│   ├── language_learning_guide.md    ← full guide for human readers
│   └── workflow.md                   ← quick session reference
├── context/
│   └── ai_context_prompt.md          ← the AI instructions template
├── templates/
│   ├── learner_profile.md            ← blank profile template
│   ├── danger_list.md                ← blank danger list template
│   ├── acquired_structures.md        ← blank structures template
│   └── verb_reference_starter.md    ← starter verb file (4-5 verbs)
└── examples/
    └── german_learning_context.md    ← real example from an actual learner
```

---

## REAL EXAMPLE

See `examples/german_learning_context.md` for a real learner's context file after 3+ weeks of daily use. This shows what the system looks like when it's working — the danger list, acquired structures, vocabulary domains, and progress timeline all built from actual diary sessions.

That learner started writing *"heatre ich habe um 5 uhr auswachen"* on March 26. By April 19 they were correctly using *nachdem + past perfect*, *um...zu*, *damit*, *je mehr... desto*, and describing a 120-meter suspension bridge in German. The library built itself one session at a time.