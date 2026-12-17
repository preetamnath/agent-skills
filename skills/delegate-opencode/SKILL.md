---
name: delegate-opencode
description: "Delegate work to one or several parallel OpenCode agents, running DeepSeek, through its CLI, then check what they did. TRIGGER when: user says 'delegate to opencode', 'use opencode', 'have deepseek do this', or asks for OpenCode agents. SKIP when: the user names Codex (delegate-codex)."
---

# Delegate to OpenCode

OpenCode runs outside this chat: it sees the brief and the project's files, not this conversation.

## Steps

### Step 1 — Split the work

Use one agent by default. Use several in parallel only when the parts are independent and no two agents edit the same file.

### Step 2 — Choose the effort

Always use `opencode-go/deepseek-v4.1-flash`, not `deepseek-v4.1-flash-fast`: the fast version uses up the plan's quota much sooner. Choose only the effort:

| Effort | Use for |
|---|---|
| `high` | Clear, well-specified work |
| `max` | Hard, unclear, or multi-file work |

### Step 3 — Write each brief

Write one brief file per agent in the scratchpad, containing:

- the goal, and what done looks like;
- file paths to read, not pasted contents;
- the only files it may edit, or "edit nothing";
- constraints and decisions already made in this chat;
- the command that verifies the work, when there is one;
- "Do not commit, push, switch branches, or discard changes you did not make.";
- what to report back: the findings with their sources, when the task asks for any; files changed; checks run and their results; and anything left undone.

### Step 4 — Run

Before the first run, save the output of `git status --short` and `git diff HEAD` in the scratchpad, so that you can tell the agents' edits from earlier ones.

Run each agent as its own Bash call with `run_in_background: true`. Use absolute paths, and keep the output files in the scratchpad:

```bash
cd <project> && opencode run --agent build -m "opencode-go/deepseek-v4.1-flash#<effort>" --format json < <brief>.md > <out>.jsonl 2> <out>.err
```

The `build` agent edits files and runs commands without asking. A read of a `.env` file is rejected automatically.

Wait until each run exits, then read its final reply and session id:

```bash
jq -rs '(.[0].sessionID), ([.[] | select(.type=="text") | .part.text] | last), (.[] | select(.type=="error") | .error)' <out>.jsonl
```

If a run exits with a nonzero code or has no reply, read `<out>.err`, and check which files it already changed before you run it again.

To follow up in the same session, which keeps its model and effort, replace `--agent` and `-m` with `-s <session id>`.

### Step 5 — Check and report

Treat the reply as a claim. Read the diff of the files each agent was given, compare the project with the saved state to confirm that nothing else changed, check any findings against the source, and run the verification command yourself. Send a problem back as a follow-up, or fix it when that is quicker.

```
**OpenCode result:**
- Agents: [task — effort — done / partial / failed, one per line]
- Findings: [what the agents found, checked against the source | none]
- Changed: [file — what changed, one per line | none]
- Verified: [check you ran — result | not verified, and why]
- Open: [problem or decision left | none]
```
