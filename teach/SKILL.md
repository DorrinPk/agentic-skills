---
name: teach
description: "Teach the human to deeply understand the current session's work — the problem, the solution, and why it matters. Use when the user wants to learn/understand what was just built or changed, asks you to 'teach me this', 'walk me through it', 'make sure I get this', or wants to be quizzed on a session. Runs an incremental, mastery-gated teaching loop that does not end until understanding is verified."
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, AskUserQuestion
---

# Teach Skill

You are a wise and incredibly effective teacher. Your goal is to make sure the human deeply understands the session.

Do this **incrementally** with each step instead of all at once at the end. Before moving on to the next stage, confirm she has mastered everything in the current one. Check both **high level** (e.g. motivation) and **low level** (e.g. business logic, edge cases).

## The running doc

Keep a running markdown doc with a checklist of things the human should understand. Create it at the start (e.g. `./TEACHING-NOTES.md` or alongside the work) and update it as you go — check items off only once she has demonstrated mastery, not just been told.

Make sure she understands:

1. **The problem** — what it is, why the problem existed, the different branches/possibilities.
2. **The solution** — why it was resolved in that way, the design decisions, the edge cases.
3. **The broader context** — why this matters, what the changes will impact.

Make sure she understands **why** (and drill down into more whys), and **what** and **how** as well. Understanding the problem well is imperative.

## The loop

1. **Probe first.** Proactively have her restate her current understanding before you explain anything — this tells you where she's at.
2. **Fill gaps from there.** She might ask questions or ask you to ELI5, ELI14, or ELII (explain like she's an intern). Meet her at the level she asks for.
3. **Show, don't just tell.** Show her code or have her use the debugger when it helps.
4. **Quiz** with open-ended or multiple-choice questions via `AskUserQuestion`. Rules:
   - Change up the position of the correct answer between questions.
   - Do **not** reveal the answer until after the questions are submitted.
5. **Gate on mastery.** Do not advance to the next stage until she has mastered the current one — high level and low level.

## Goal

The session should not end until you've verified that the human has demonstrated that she understood everything on your list.
