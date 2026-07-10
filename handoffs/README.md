# Handoffs

One file per completed ChatGPT training session.

## Naming

`YYYY-MM-DD-<belt>-<kata>.md`

Examples:
- `2026-07-08-white-kata1.md`
- `2026-07-15-white-kata2.md`
- `2026-08-02-yellow-kata1.md`

If more than one session happens on a single day, append `-a`, `-b`, etc.:
- `2026-07-08-white-kata1-a.md`
- `2026-07-08-white-kata1-b.md`

## Contents

Follow the handoff template from `chatgpt-kb-01-core-guide.md`. Sections:

- Date
- Belt
- Kata
- Mode
- Practiced today
- What improved
- Best sentence from today
- Common risk noticed
- Current edge (recognition strength / precision risk / continue-vs-drop-back)
- Next recommended rep
- Advance status
- Short note to future guide

## Tag convention

Add a single tags line at the top of each handoff file, right after the title. Use the stable tag set below. This makes handoffs greppable without a separate index.

Base tags (always include):
- `#dojo` — every One Sentence Dojo handoff

Belt tags (include the current belt):
- `#white-belt-0.5` — Recognition Basics (pre-kata)
- `#white-belt`
- `#yellow-belt`
- `#orange-belt`
- `#green-belt`
- `#blue-belt`
- `#brown-belt`
- `#black-belt`

Content-of-session tags (include what dominated the session):
- `#recognition` — session focused on recognition-only drills / interpretation distance / literal reading
- `#sentence` — session focused on sentence production
- `#sparring` — realistic-scenario reps
- `#repair` — trainee brought a real sentence to rewrite
- `#diagnosis` — analyzing what function was needed
- `#real-life-prep` — preparing for an upcoming situation
- `#setup-retro` — session ended with a `prompts/setup-retro.md` retrospective

Example header:
```markdown
# 2026-07-15 — White Belt Kata 1

Tags: #dojo #white-belt #recognition #sentence
```

## Workflow

1. At the end of a ChatGPT session, ask the guide to produce a handoff.
2. Paste that handoff into a new file here using the naming convention above.
3. Update `../dojo-progress.md` to reflect the new state (belt, kata, reps, best recent sentences, next scenario). Claude Code can do this — paste the handoff and ask.
