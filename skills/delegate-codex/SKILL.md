---
name: delegate-codex
description: "Hand work to Codex, or ask it for a second opinion on a plan, decision, or change, through its CLI on GPT Sol or GPT Astra. TRIGGER when: user says 'delegate to codex', 'ask codex', 'second opinion from codex', 'have sol/astra check this', or asks for a GPT model to do or check the work. SKIP when: the user names OpenCode (delegate-opencode), or wants a second opinion without naming Codex or a GPT model (second-opinion)."
---

# Delegate to Codex

Codex runs outside this chat: it sees the brief and the project's files, not this conversation.

## Steps

### Step 1 — Choose the mode, model, and effort

| Mode | Use when | Default model | Permission flags |
|---|---|---|---|
| **Work** | Codex should make the change | Sol | None: use the user's Codex defaults |
| **Advise** | Codex should judge our plan, decision, or change | Astra | `-s read-only -c approval_policy=never` |

Advise needs both flags: with `-s read-only` alone, the user's automatic approval reviewer can still let Codex write files.

| Model | ID | Default effort | Change it when |
|---|---|---|---|
| Sol | `gpt-6.2-sol` | `high` | Use `medium` for small, clear, well-specified work |
| Astra | `gpt-6.3-astra` | `medium` | Use `high` for hard, unclear, or multi-file work, or a costly decision |

Use only these two IDs, and run the mode's default model unless the user names the other family, Sol or Astra. Ignore a version number in the request: "GPT 6.2" fits both `gpt-6.2-sol` and an older `gpt-6.2-astra`, and the user often dictates. When you ignore one, say in your reply which model ran.

Before the first run, list the models:

```bash
codex debug models | jq -r '.models[] | select(.visibility=="list") | .slug' | grep -E -- '-(sol|astra)$'
```

If it shows a Sol or Astra newer than the table, tell the user and offer to update the table; until they agree, use the table's IDs.

### Step 2 — Write the brief

Write one brief file in the scratchpad, containing:

- the goal and its context;
- file paths to read, not pasted contents;
- constraints and decisions already made in this chat.

**Work** adds:

- what done looks like, and the command that verifies it, when there is one;
- the only files it may edit;
- "Do not commit, push, switch branches, or discard changes you did not make.";
- what to report back: files changed, checks run and their results, and anything left undone.

**Advise** adds:

- the proposal, word for word, and the exact question to answer;
- options already ruled out, and why;
- "Report only real problems, each with evidence and a confidence score. Say so if there are none."

Leave your own verdict out of an advise brief, so that the opinion is independent.

### Step 3 — Run

In work mode, first save the output of `git status --short` and `git diff HEAD` in the scratchpad, so that you can tell Codex's edits from earlier ones.

Use Bash with `run_in_background: true` and absolute paths, and keep the output files in the scratchpad:

```bash
cd <project> && codex exec -m <model> -c model_reasoning_effort=<effort> <permission flags, if any> -o <reply>.md - < <brief>.md > <run>.log 2>&1
```

- Outside a git repository, add `--skip-git-repo-check` to this command and to every follow-up.
- Wait until the run exits before you read the reply. A nonzero exit code means it failed; the error is at the end of `<run>.log`.
- The reply is in `<reply>.md`. The session id is on the `session id:` line of `<run>.log`.
- If a run fails in work mode, check which files it already changed before you run it again.

To follow up in the same session, pass the model and effort again, because a resumed session goes back to the defaults for both. It keeps its permissions, so start a new run to move from advice to work:

```bash
cd <project> && codex exec resume <session id> -m <model> -c model_reasoning_effort=<effort> -o <reply>.md - < <follow-up>.md > <run>.log 2>&1
```

### Step 4 — Check and report

**Work:** treat the reply as a claim. Read the diff, compare it with the saved state to confirm that Codex edited only the files it was given, and run the verification command yourself. Send a problem back as a follow-up, or fix it when that is quicker.

```
**Codex result:** [model, effort]
- Changed: [file — what changed, one per line | none]
- Verified: [check you ran — result | not verified, and why]
- Open: [problem or decision left | none]
```

**Advise:** check each point against the source, then agree, correct, or overrule it with a reason. Change nothing until the user decides.

```
**Codex opinion:** [model, effort]
- Verdict: [its answer in one line]
- Points: [point — your verdict and reason — confidence 0.00–1.00, one per line | none]
- Recommendation: [what you would do now]
```
