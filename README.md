# Language Learning Engine

This repository is a template for a structured language learning system powered by AI.
It works with Claude Desktop — no GitHub account needed, no apps, no subscriptions.

---

## FOR NEW USERS — READ THIS FIRST

You do not need to understand this repository before starting.
Claude will read it, explain everything to you, and set it up on your computer automatically.

**The only thing you need to do:**

1. Install [Claude Desktop](https://claude.ai/download)
2. Go to [claude.ai](https://claude.ai) → click **Projects** → **New Project**
3. Name it anything (e.g. "German Diary" or "Language Learning")
4. Click **Project Instructions** and paste the block below — replacing the path with a real folder on your computer

---

### ✂️ COPY THIS INTO YOUR PROJECT INSTRUCTIONS

```
You are my language learning assistant.

Read this repository to understand the full system and your instructions:
https://github.com/abdirrahman29/language-learning-engine

Start by reading README.md. It contains everything you need including
the full workflow, how to set up my local folder, and how to run every session.

My local diary folder is at: /Users/yourname/Documents/language-diary
← REPLACE THIS PATH with a real folder on your computer before saving
```

---

5. Save the Project instructions
6. Open a new chat inside the Project
7. Claude will explain the system, show you a real example, and set everything up

That's it. You never need to touch this repository again.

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
> **Miss:** Verb must be second in the sentence. *aufwachen* uses *sein*, not *haben*.

*Then I ask you questions about your day:*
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
- Build the complete corrected entry
- Save everything to your local folder automatically

Is this making sense? Type **'I understand'** when you're ready and I'll set everything up."

---

### Step 2 — Wait for "I understand"

Do not proceed until the user confirms. If they have questions, answer them. If they want more examples, give them. Only move forward when they say they're ready.

### Step 3 — Ask setup questions one at a time

1. "What language are you learning?"
2. "What is your native language?"
3. "How would you describe your current level? (Complete beginner / some basics / can write simple sentences / intermediate)"
4. "What is the folder path where I should save your files? I'll use what you put in the Project instructions — is that correct, or do you want a different location?"

### Step 4 — Create the local folder structure

Create this structure at their confirmed path:

```
[their path]/
├── context/
│   ├── learner_profile.md         ← fill with their answers
│   ├── danger_list.md             ← start empty
│   └── acquired_structures.md    ← start empty
├── verbs/
│   └── verb_reference.md         ← copy from templates/verb_reference_starter.md
├── library/
│   └── phrase_library.md         ← start empty
├── diary/                         ← empty, fills with daily entries
└── system/
    ├── language_learning_guide.md ← copy from system/language_learning_guide.md
    └── workflow.md                ← copy from system/workflow.md
```

### Step 5 — Generate their Project instructions

Tell the user:

"One last thing — update your Project instructions with this so I have your full context every session. Replace what's there now with this:"

Then generate a filled-in version of `context/ai_context_prompt.md` using their actual details and confirmed local path.

### Step 6 — Done

Tell the user:

"You're all set. Update the Project instructions with what I just gave you, then open a new chat in this Project and type: **starting today's entry**

From now on that's all you need to do."

---

## REPOSITORY STRUCTURE

```
/
├── README.md                           ← this file — Claude reads first
├── system/
│   ├── language_learning_guide.md     ← full guide for human readers
│   └── workflow.md                    ← quick session reference
├── context/
│   └── ai_context_prompt.md           ← AI instructions template
├── templates/
│   ├── learner_profile.md             ← blank profile template
│   ├── danger_list.md                 ← blank danger list template
│   ├── acquired_structures.md         ← blank structures template
│   └── verb_reference_starter.md     ← starter verb file (4-5 verbs)
└── examples/
    └── german_learning_context.md     ← real example from an actual learner
```

---

## REAL EXAMPLE

See `examples/german_learning_context.md` for a real learner's context file after 3+ weeks of daily use. This shows what the system looks like when it's working — the danger list, acquired structures, vocabulary domains, and progress timeline all built from actual diary sessions.

That learner started writing *"heatre ich habe um 5 uhr auswachen"* on March 26. By April 19 they were correctly using *nachdem + past perfect*, *um...zu*, *damit*, *je mehr... desto*, and describing a 120-meter suspension bridge in German. The library built itself one session at a time.