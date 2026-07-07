# One Sentence Dojo

Training project for the skill of saying one grounded, warm, precise sentence that helps another person feel slightly less alone, ashamed, flooded, or trapped.

## Where the pieces live

- **Frontstage: ChatGPT.** Training happens in a ChatGPT Project. The guide there runs the sessions.
- **Backoffice: this repo.** Authoring and maintenance of the guide, plus a home for progress state and session handoffs.

## Files

| File | Role |
|---|---|
| `chatgpt-instructions.md` | Pasted into the ChatGPT Project's instructions field. Lean (≤ 8000 chars), always in context. |
| `chatgpt-kb-01-core-guide.md` | Uploaded as a Project reference file. Full unabridged guide + session/handoff templates. |
| `chatgpt-kb-02-sentence-functions.md` | Uploaded. The ten sentence functions, beginner moves, decision tree, golden test. |
| `chatgpt-kb-03-phrase-bank.md` | Uploaded. Phrases by emotion. |
| `chatgpt-kb-04-belts-and-katas.md` | Uploaded. All seven belts, katas, practice scenarios, advancement checklists. |
| `chatgpt-kb-05-sparring-library.md` | Uploaded. Sparring scenarios and context adaptation notes. |
| `dojo-progress.md` | Local mutable state. Pasted into ChatGPT at session start; updated locally at session end. |
| `handoffs/` | One `.md` per completed session (see `handoffs/README.md`). |
| `one_sentence_dojo_chat.md` | The origin ChatGPT thread that produced this blueprint. Frozen reference. |
| `CLAUDE.md` | Instructions for Claude Code when helping maintain this repo. |

## Setup (one-time, ~5 minutes)

You need a ChatGPT plan that supports Projects (Plus, Pro, Team, or Enterprise as of July 2026).

### Step 1 — Create the Project

1. Open <https://chatgpt.com> and sign in.
2. In the left sidebar, click **Projects** → **New project** (or **+** next to Projects).
3. Name it **One Sentence Dojo**. Description (optional): *"Training the art of saying the one sentence a person needs to hear."*
4. Click **Create**.

### Step 2 — Paste the instructions

1. Inside the new Project, open **Instructions** (usually a pencil / "Instructions" button near the top of the Project view).
2. Open `chatgpt-instructions.md` from this repo and copy the whole file.
3. Paste it into the Instructions field.
4. Click **Save**.

### Step 3 — Upload the knowledge base

1. In the Project, find **Files** (or **Add files** / paperclip icon on the Project sidebar).
2. Upload these five files, one at a time or all at once:
   - `chatgpt-kb-01-core-guide.md`
   - `chatgpt-kb-02-sentence-functions.md`
   - `chatgpt-kb-03-phrase-bank.md`
   - `chatgpt-kb-04-belts-and-katas.md`
   - `chatgpt-kb-05-sparring-library.md`
3. Wait a few seconds for ChatGPT to finish indexing them.

That's it. The frontstage is ready.

### Step 4 — Smoke test (optional but recommended)

1. Open a new chat inside the Project.
2. Paste the contents of `dojo-progress.md` as the first message.
3. Send *"Let's train."*

Expected greeting: something close to *"Loaded. We're at White Belt, Kata 1: 'That sounds…'. Let's do one small rep."* followed by the "Nobody even notices how much I do" scenario. If you get a generic ChatGPT response instead, the instructions didn't save — go back to Step 2.

---

## Using it — one session at a time

### Start a session

1. Open the **One Sentence Dojo** Project on chatgpt.com.
2. Click **New chat** inside the Project.
3. First message: paste the contents of `dojo-progress.md`, then add a line like *"Let's do one rep"* or *"Ready when you are."*
4. The guide will greet you with your current belt/kata and present a scenario.

### Do reps

For each rep:
1. Read the scenario.
2. **Reply with one sentence only.** Don't explain, don't hedge — one plain sentence.
3. The guide replies in the correction format:
   - *What worked / Main risk / Cue that mattered / A slightly stronger version / Next rep*
4. Read the upgraded version. Consider why it lands differently.
5. Say *"next"* (or similar) to continue with another scenario at the same kata.

Guidance:
- If the guide's feedback feels too intense or too advanced, say *"stay at white belt basics."*
- If you want to try a different mode, say *"switch to Repair Mode"* (or Sparring, Diagnosis, Real-Life Prep) — see the mode list in `chatgpt-instructions.md`.
- If a scenario doesn't fit your life, say *"skip"* — the guide will give you another.

### End a session

1. When you want to stop, say *"handoff please"* or *"wrap up."*
2. The guide will produce a handoff block — belt, kata, mode, practiced today, best sentence, common risk noticed, next recommended rep, advance status.
3. Copy the entire handoff.

### Save the handoff and update progress

Do this in Claude Code, in this repo:

1. Open a new Claude Code session in `C:\Users\Admin\Dev\One Sentence Dojo\`.
2. Paste the handoff into the chat.
3. Say *"file this handoff and update progress."*
4. Claude Code will:
   - Save the handoff to `handoffs/YYYY-MM-DD-<belt>-<kata>.md`.
   - Update `dojo-progress.md` — belt, kata, reps counter, best recent sentences, next scenario.
5. Done. Next session, you start from the updated `dojo-progress.md`.

(You can also do the update manually if you prefer — just edit `dojo-progress.md` yourself.)

---

## Editing the knowledge base

When you want to tweak the guide's behavior, a phrase, a kata, or a scenario:

1. Edit the relevant file in this repo. Claude Code here can help — say *"edit the phrase bank to add a new anger phrase"* etc. See the file map above to know which file to change.
2. After the edit, **re-sync** the changed file to ChatGPT:
   - Edited `chatgpt-instructions.md`? Open the Project's Instructions field, paste the new contents, save.
   - Edited a `chatgpt-kb-*.md` file? Open the Project's Files, **remove the old version**, upload the new file. (ChatGPT does not "update" a file in place — it needs the new upload.)
3. Start a fresh chat for the change to take effect cleanly (existing chats may still use cached retrieval from before).

`dojo-progress.md` is never uploaded — it's local mutable state, pasted into chat each session.

## Design notes

- Splitting the KB into five focused files (rather than one blob) is deliberate: ChatGPT Projects use RAG to retrieve chunks from reference files, and semantically cohesive files (functions, phrases, belts, sparring) give the retriever a fair chance to surface the right content.
- The lean pasted instructions stay under 8000 chars so they always fit in the Project instructions field. The full unabridged guide lives in `chatgpt-kb-01-core-guide.md` as the safety net.
- The training vocabulary — sentence functions, belt names, kata names, the correction format — is preserved verbatim from the origin thread. The wording is the product.
