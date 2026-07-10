# Recurring Improvement Prompt — ChatGPT / Project Setup Retro

Paste this prompt at the end of a ChatGPT session in the One Sentence Dojo Project when you want a structured retrospective focused on **tooling/setup** improvements (not content, not training feedback).

---

## The prompt

```
Review this session and suggest concrete additions, updates, removals, or cleanup actions for my ChatGPT setup.

Primary goal:
Improve how ChatGPT itself is configured and used across future sessions.

Strict scope:
- Focus only on tooling/setup improvements.
- Include only changes related to ChatGPT features, project structure, reusable prompts, files, instructions, memory, tasks, connectors, canvases, searchability, uploads, model/tool choice, knowledge base files, or project instructions.
- Do not suggest Life OS behavior improvements as content.
- Do not suggest changes to task prioritization, daily planning, emotional support style, work management, or the session's actual subject matter unless the change is specifically about ChatGPT/project setup, project instructions, or knowledge base clarity.
- Do not produce a normal session summary.
- Do not analyze the emotional/content topic of the session.
- Avoid generic ChatGPT feature explanations.
- Suggest only changes that are clearly supported by this session.
- Prefer small, actionable improvements.
- Include exact text to add/update when relevant.

For each suggestion, include:
- Action: Add / Update / Remove / Keep as-is
- Area
- Suggestion
- Why this is useful
- Improvement value, 1–5
- Importance, 1–5
- Ease, 1–5
- Brief explanation of each rating

Sort suggestions by:
1. Importance, descending
2. Improvement value, descending
3. Ease, descending
```

---

## When to use

- After a session that surfaced friction in the training flow (missed vocabulary, wrong tier, unclear correction feedback).
- After a session where the assistant repeatedly missed a scaffolding step.
- Periodically, after every ~5–10 sessions, as maintenance.
- When trying a new mode (Recognition Mode, Sparring Mode) for the first time.

## What to do with the output

Paste the retro back into Claude Code in this repo with something like:
"Apply this retro to the KB and instructions."

Claude Code will fold suggested changes into the appropriate KB files, respect the 8000-char cap on `chatgpt-instructions.md`, and preserve verbatim wording per the content-preservation rule.
