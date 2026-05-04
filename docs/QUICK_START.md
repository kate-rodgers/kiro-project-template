# Quick Start

Get a new project set up with this methodology in about 5 minutes.

**Audience**: Someone who has just cloned this template and wants to start using it on a real project. This guide covers the mechanical setup. For the "why" behind the pieces, see `docs/METHODOLOGY.md`.

---

## Prerequisites

- **Kiro IDE** installed. The template uses Kiro's steering and hook mechanisms.
- **Python 3.10+**. Several of the template's generator scripts assume modern Python.
- **Git**. The template assumes a git-backed workflow.

You do not need every piece on Day 1. The steering file, hooks, and handoff guide are the minimum viable setup. Everything else can be added as your project grows.

## Step 1: Clone the template

```
git clone <this-template-url> my-new-project
cd my-new-project
rm -rf .git
git init
```

Removing the template's `.git` directory and reinitializing keeps your project history separate from the template's.

Rename the top-level directory to something project-specific. Leave the internal directory structure alone — the templates cross-reference paths like `.kiro/steering/project-workflow.md`, and renaming those breaks the references.

## Step 2: Initialize your project files

Three files need to be created from templates. Copy each template to its "real" location and fill in the placeholders.

```
cp templates/CONVERSATION_HANDOFF_GUIDE.template.md CONVERSATION_HANDOFF_GUIDE.md
cp templates/PROJECT_DELIVERABLES_INDEX.template.md PROJECT_DELIVERABLES_INDEX.md
cp templates/DESIGN_DECISION_LOG.template.md DESIGN_DECISIONS.md
```

In each file, replace `{PLACEHOLDER}` tokens with project-specific values. The placeholders are documented inline in HTML comments. The most important ones:

- `{DATE}` — today's date in YYYY-MM-DD format.
- `{PREFIX}` (in the deliverables index) — 2-4 letter abbreviations for your work-item types. Good types are stable for the life of the project, so pick carefully. Common patterns: `FRM` (foundational reference material), `ED` (external deliverable), `PM` (project maintenance), plus one or two domain-specific prefixes if your project has distinct areas.
- `{HANDOFF_GUIDE}`, `{DESIGN_LOG}`, and friends (in the steering file) — the file names you just created.

You also need a first entry in each file:

- **Handoff guide**: one current-session block documenting the setup session itself ("set up template, initialized tracking files, ready for first real work"). This gives the next session something to read.
- **Deliverables index**: at least one deliverable type with an initial work item for "project setup".
- **Design decisions log**: SDL-001 can be blank, or you can log the first real decision you make (e.g., "chose this template over alternative X because Y").

## Step 3: Configure the steering file

Open `.kiro/steering/project-workflow.md` and replace every `{PLACEHOLDER}` with a real path.

The placeholders have inline HTML comments explaining what each represents. The critical ones:

- `{START_HERE}` — the top-level orientation file for your project. If you're using a README for this, point the placeholder at `README.md`.
- `{HANDOFF_GUIDE}` — `CONVERSATION_HANDOFF_GUIDE.md` (or whatever you named it).
- `{DELIVERABLES_INDEX}` — `PROJECT_DELIVERABLES_INDEX.md`.
- `{DESIGN_LOG}` — `DESIGN_DECISIONS.md`.
- `{PROJECT_LOGS_DIR}` — the directory where per-work-item activity logs live. Common choice: `Project_Logs/`.

If your project doesn't have a particular file (for example, no `{DEPENDENCY_MAP}` because dependency information lives in the deliverables index), delete the rows that reference it from Gate 2's table in the steering file. Do not leave placeholder rows pointing at files that don't exist.

Keep `inclusion: manual` at the top of the steering file. That way the project workflow loads only when you type `#project-workflow` in chat, rather than on every message.

## Step 4: Verify the hooks are active

The template includes two hooks under `.kiro/hooks/`:

- **`session-logger.json`** — runs at session end to capture de-identified metadata.
- **`file-read-tracker.json`** — runs after file-read operations to keep a lightweight trail.

Neither hook transmits data outside your workspace. Both are optional — if you don't want them, delete the files.

To confirm they're picked up by Kiro, open the Kiro feature panel and check the hooks view. Both should appear in the active list. If they don't appear, check the JSON for syntax errors (a common cause is an accidental trailing comma).

## Step 5: Start your first session

Open a new Kiro conversation and paste something like this:

```
This is a new project using the kiro-project-template methodology.

Load the project workflow: #project-workflow

Then read these files before starting any work:
- README.md
- CONVERSATION_HANDOFF_GUIDE.md
- PROJECT_DELIVERABLES_INDEX.md
- DESIGN_DECISIONS.md

Summarize what you've loaded and what the current state of the project is.

Once you've confirmed understanding, [describe your first real task].
```

The first three bullets are the mandatory boot sequence from the steering file. Kiro should read them before doing anything else. The summary step is a sanity check — if the summary matches what you expect, the coordinator has a correct model of the project and is ready to work.

If the summary doesn't match (a file was misread, a placeholder wasn't filled in, a tracking file is empty when you expected content), fix that before starting the real task. Starting real work with an incorrect mental model produces output you'll have to throw away.

## What's next

Once you have the basic scaffolding working:

- **Read `docs/METHODOLOGY.md`** for the "why" behind each piece. Short-term, you can use the template without this; long-term, the methodology makes the pieces worth keeping up to date.
- **Read `docs/SESSION_MANAGEMENT.md`** when you want to understand the coordinator/worker split and when to use each.
- **Read `docs/WORKER_SESSIONS_GUIDE.md`** before writing your first worker prompt. The 4-step pre-flight checklist prevents the most common worker-session failures.
- **Read `docs/DESIGN_DECISIONS_GUIDE.md`** when you're about to log your first real SDL entry.
- **Read `examples/`** to see what filled-in versions of the templates look like in practice.

## Common setup issues

**"Kiro isn't loading my project workflow."** Check that the steering file has `inclusion: manual` at the top and that you're actually typing `#project-workflow` in chat. Manual steering doesn't load automatically.

**"My placeholder substitutions broke something."** `grep -rn "{" .` (scoped to your project) will surface remaining placeholders. If you see `{PLACEHOLDER}` patterns outside of explicit template files, you have work to finish.

**"The coordinator ignored the boot sequence."** This usually means the first message didn't make the sequence mandatory. Start new conversations with `Before doing any work, read these files and state your understanding: ...` rather than just listing the files.

**"I don't want the session logger hook."** Delete `.kiro/hooks/session-logger.json`. The rest of the methodology works without it.

**"I don't want the deliverables index / design log / handoff guide."** You can drop any of them, but the handoff guide and design log in particular are loadbearing for session continuity. Dropping them means taking on the cost of rediscovering state every session.
