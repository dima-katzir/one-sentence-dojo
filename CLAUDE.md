# CLAUDE.md

Guidance for Claude Code sessions in this repo.

## What this repo is

Backoffice for a **ChatGPT-hosted training project** called One Sentence Dojo. The training itself happens in ChatGPT. This repo is where the guide files are authored and maintained, and where progress state and session handoffs are stored.

**Do not try to run training sessions inside Claude Code.** Training lives in the ChatGPT Project. Your job here is maintenance and data management.

## Files that sync to ChatGPT

Six things move from this repo to the ChatGPT Project. Any edit to these means the user has to re-sync:

| File | How it syncs |
|---|---|
| `chatgpt-instructions.md` | Pasted into the Project Instructions field. |
| `chatgpt-kb-01-core-guide.md` | Uploaded as a Project reference file. |
| `chatgpt-kb-02-sentence-functions.md` | Uploaded as a Project reference file. |
| `chatgpt-kb-03-phrase-bank.md` | Uploaded as a Project reference file. |
| `chatgpt-kb-04-belts-and-katas.md` | Uploaded as a Project reference file. |
| `chatgpt-kb-05-sparring-library.md` | Uploaded as a Project reference file. |

After editing any of these, tell the user which specific file to re-sync — don't make them guess.

## Content preservation rule

When editing `chatgpt-kb-*.md`, **do not paraphrase or "improve" the assistant's original sentence examples.** The exact wording of example sentences and phrase-bank entries is the product — that is what the user is training to recognize and produce. Restructure freely; rewrite examples only when the user explicitly asks for it.

**New categories / examples without an origin-doc source:** if a change requires adding a whole new category (e.g. a new phrase-bank emotion) or example set that the origin transcript does not cover, draft placeholder wording, explicitly flag it to the user in your summary as freshly authored (not canonical), and defer final wording to them. Do not silently promote invented phrasing to reference-file status.

## The 8000-char rule for `chatgpt-instructions.md`

ChatGPT Projects cap the Instructions field at approximately 8000 characters. After any edit:

```powershell
(Get-Content "chatgpt-instructions.md" -Raw).Length
```

Must be ≤ 8000. If it's over, compress — move detail into `chatgpt-kb-01-core-guide.md` and leave a pointer.

## Hebrew content conventions

Trainee-facing content in `chatgpt-kb-02..05` is Hebrew. Structural scaffolding (function names, belt/kata/mode labels, prompt-format prose, evaluation labels, all of `chatgpt-instructions.md` and `chatgpt-kb-01-core-guide.md`) stays English.

**Address:** trainee is addressed in **masculine singular** Hebrew throughout (`אתה`, `שלך`, `מותר לך`). Do not slip into feminine forms when addressing the trainee.

**Sparring voices** in `chatgpt-kb-05-sparring-library.md`:
- Spouse voice → feminine forms (`אני עייפה`, `הייתי צריכה`). Assumes masculine trainee with female partner. If the user says otherwise, swap.
- Child / friend / coworker / group-member voices → masculine (default).

**Register split by function:** hedged Hebrew (`נשמע לי ש...`, `זה מרגיש כמו...`) for witnessing / shame separation / containment / narrowing / curious invitation. Direct Hebrew (`אתה יכול...`, `מותר לך...`, `אני כאן, ו...`) for permission / warm boundary / reality without cruelty / agency restoration / repair / companionship / shared delight. Per-function labels live in `chatgpt-kb-02-sentence-functions.md`.

**Emotion vocabulary** (Hebrew — the trainee names feelings from this list during Yellow Kata 1 recognition): פגיעה, בושה, בדידות, פחד, אכזבה, תשישות, בלבול, כעס, שמחה, סקרנות, אמביוולנטיות / שני קולות בפנים.

**Beginner-move labels** (Hebrew — the three White Belt patterns): `נשמע לי ש...` (witnessing), `לא הוכחה ש...` (shame separation), `ועדיין...` (two-truths).

## Handoff-ingest workflow

When the user pastes a session handoff from ChatGPT:

1. Save it verbatim to `handoffs/YYYY-MM-DD-<belt>-<kata>.md` (e.g., `2026-07-08-white-kata1.md`; append `-a`/`-b` if multiple sessions the same day). Add a `Tags:` line under the title using the convention in `handoffs/README.md` (always `#dojo` + the current belt tag + the session-content tags).
2. Update `dojo-progress.md`:
   - `Belt`, `Kata`, `Mode` — from the handoff.
   - `Last session date` — the handoff's date.
   - `Current strengths` — merge new observations; drop anything the handoff supersedes.
   - `Current risks` — same.
   - `Best recent sentences` — add the best sentence from this session; trim the list to keep it useful (5–10 entries max).
   - `Reps completed` — increment.
   - `Ready to advance?` — copy the guide's advance status.
   - `Current edge` — populate all three lines from the handoff's `Current edge` block: current recognition strength, current precision risk, and whether the next session should continue sentence practice or drop back to recognition-only drills (Recognition Mode / White Belt 0.5). If the handoff's `Current edge` is thin, ask the user before inventing detail.
   - `Next session should start with` — copy from the handoff's next-rep field.
3. Confirm the update by summarizing what changed in `dojo-progress.md` in one or two sentences.

## KB-edit workflow

When the user asks to change a sentence function, add a phrase, tune a kata, etc.:

1. Edit the relevant `chatgpt-kb-*.md` file (see the file map above to find the right one).
2. Preserve verbatim wording unless explicitly told to change it.
3. Tell the user: *"Re-upload `chatgpt-kb-XX-...md` to the ChatGPT Project to apply the change."*

## Coverage rule

Every top-level heading from the origin transcript's KB and training-plan sections must appear in exactly one `chatgpt-kb-*.md` file. Do not duplicate content across KB files — the same content in two chunks confuses retrieval. Do not orphan content — anything worth keeping goes into one of the five files.

If a change would create duplication or orphan content, flag it before making the edit.

## Origin document

`one_sentence_dojo_chat.md` is the frozen ChatGPT thread that produced this blueprint. Treat it as the source spec. If an edit request contradicts the original design, check the transcript first and surface the tension to the user before proceeding.

## What NOT to do here

- Do not run training reps or produce sentence-critique feedback yourself. Refer the user to the ChatGPT Project.
- Do not add scripts, hooks, or slash commands unless the user asks.
- Do not modify `.claude/settings.local.json` without an explicit request.
- Do not save memory entries about training progress — that lives in `dojo-progress.md` and `handoffs/`.
