# Task records

Use a task record for work that is likely to span multiple edits, needs
investigation or verification, or could be handed to another collaborator.
Do not create one for a simple question or a one-file mechanical correction.

## Create a task

Create `tasks/YYYY-MM-DD-short-name/` with these files:

```text
tasks/YYYY-MM-DD-short-name/
├── README.md
├── prompt.md
└── history.md
```

- `README.md` — goal, status (`active`, `complete`, or `abandoned`), current
  answer, evidence/verification commands, and the next concrete step.
- `prompt.md` — a concise, durable version of the request and its scope.
- `history.md` — dated decisions, meaningful changes, and handoff notes. Do not
  copy chat transcripts, credentials, or private data.

Start `README.md` with the goal and status. Add implementation and verification
commands as they become known. Keep the files short enough for a person to scan.

## Working rules

Before non-trivial work, read this guide and then the relevant active task's
`README.md`, `prompt.md`, and `history.md`. If no relevant active task exists,
create one using the layout above.

Before handing off or ending substantial work, update the task status and append
any significant decision or reversal to `history.md`. On resumption, read the
latest record and inspect any running job before repeating work.

## Version control

Task directories are ignored by default so temporary working notes stay local.
When a task needs a version-controlled handoff, add these two lines to
`.gitignore`, replacing the placeholder with its exact directory name:

```gitignore
!/tasks/YYYY-MM-DD-short-name/
!/tasks/YYYY-MM-DD-short-name/**
```
