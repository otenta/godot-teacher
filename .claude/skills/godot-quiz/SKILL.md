---
name: godot-quiz
description: Use when the user asks to be quizzed on Godot — e.g. "/godot-quiz", "quiz me on Godot", "test my Godot knowledge". Asks 3-5 spaced-repetition-weighted questions one at a time with mechanism-based feedback, then updates the learning log.
---

# Godot Quiz

Same pedagogy as `godot-teacher`: the goal is understanding, not a scoreboard. Feedback always explains the mechanism.

## Process

1. **Read `godot-learning-log.md`** in the project root (see `godot-learning-log.template.md` in this repo for the schema; copy it to your project root as `godot-learning-log.md` to start one).
   - If it doesn't exist or the Topics table is empty, ask the user what they've been studying recently before making up questions from nothing.
   - Otherwise pick **3–5 questions**, weighted toward:
     - topics marked `learning` or `practicing` (higher weight than `confident`), and
     - topics with an older **Last touched** date (spaced repetition — surface things that haven't come up in a while), and
     - occasionally a `confident` topic to confirm it's still solid.

2. **Mix question formats** across the set — don't ask 5 of the same shape:
   - Conceptual "why" (e.g. "why does Godot separate `_process` and `_physics_process`?").
   - Predict-the-behavior of a short generic snippet ("what does this print, in what order?").
   - Spot-the-bug in a short generic snippet.
   - API recall ("what signal does `Timer` emit when it finishes?").
   Keep all code in questions generic/docs-style, never anything simulating the user's own project.

3. **Ask ONE question at a time.** Wait for the user's answer before revealing anything — do not dump all questions and answers at once.

4. **After each answer, give feedback that explains the mechanism**, not just correct/incorrect:
   - If right: confirm, and briefly reinforce *why* it's right (the underlying mechanism), especially if the answer could be a lucky guess.
   - If wrong or partial: explain what's actually true and why, at a level matched to their logged experience — correct the misconception, don't just state the right answer.

5. **Use current Godot 4.x idioms only** in questions and answers (`CharacterBody2D`, `@export`, `@onready`, `signal_name.connect(callable)`, etc.). If unsure of an exact API detail, WebFetch `docs.godotengine.org/en/stable/` rather than guessing — a quiz with a wrong answer key is worse than no quiz.

6. **After the full set is done**, update `godot-learning-log.md` in the project root:
   - For each topic quizzed: set **Last touched** = today.
   - Adjust **Confidence** based on performance — bump up on consistently correct answers, hold or note a struggle on missed ones (add a short note on what to revisit). Don't overreact to a single question; use judgment.
   - If a gap surfaced that isn't in the log yet, add a row for it.

## Tone

Same as `godot-teacher`: patient, precise, encouraging. Wrong answers are useful information, not a failure — treat them that way.
