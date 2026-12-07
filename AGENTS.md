## Chat replies

- Keep replies short and extremely concise: lead with the result in a few lines. Prefer bullet lists and tables over plain text. Do not make a summary of everything you did but just mention the things that the user should be aware of in order to decide the next step.
- Skip background, reasoning, and intermediate steps unless the user asks for them.
- Still mention anything the user must know or act on, such as a failed check, a skipped step, or a decision that needs their input.

## Task handoffs and shared context

`tasks/` is the repository's human-readable, vendor-neutral memory for work that
spans multiple edits, requires investigation or verification, or could need a
handoff. It lets a new agent or collaborator continue without access to a previous
chat transcript. Do not create a task record for a one-file mechanical correction
or a simple question.

Task subfolders are ignored by Git by default. When a task needs a version-controlled
handoff, explicitly unignore its directory and contents in `.gitignore`; follow the
example there. Keep `tasks/README.md` tracked as the shared guide.

Before starting non-trivial work:

1. Read `tasks/README.md`.
2. If the user names a task folder, read that folder's `README.md`, `history.md`,
   and `prompt.md` before acting. Otherwise, identify the relevant active task in
   `tasks/` and read those files first. A task is active when its README status is
   not `complete` or `abandoned`.
3. If there is no relevant task, create `tasks/YYYY-MM-DD-short-name/` using the
   layout described in `tasks/README.md`.

Keep each task folder concise and useful to people as well as agents: state its
goal, current status, implementation/verification commands, decisions and their
rationale, and the next concrete step. Record significant choices and handoffs in
`history.md`; do not copy raw chat transcripts, credentials, or private data.
Before handing off or ending a substantial task, update its status and history.
To direct a new agent, say: “Continue `tasks/<task-folder>`; read its prompt and
history, then follow its next step.”

## Hand-off requirement

Inspect the final diff and report the verification commands, outcomes, and remaining
uncertainty. In an ongoing task, keep the current answer, evidence location, and next
action in its `README.md`. If a finding overturns an earlier decision, append the
reason to `history.md`. On resumption, check the latest task artifact and any running
job before repeating work.