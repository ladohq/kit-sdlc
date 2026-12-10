---
name: sdlc-settings
description: >-
  The project's settings for the sdlc kit in `.lado/sdlc.md` (languages, branches, the
  tracker's skipped issue types, what happens to the task after the merge, checks, the external reviewer, extra
  instructions, review traps), how each role reads them, how to talk to the human (plain
  words, no internal codes, cards decidable without documents), and how an agent writes to the tracker through the skill `tracker`. Use at the start of
  every step, and before any message to the human or any tracker write.
---

# Project settings: `.lado/sdlc.md`

Everything a project differs in lives in one file of its repository, `.lado/sdlc.md`,
written by the human. Read it whole at the start of your step: its **Extra
instructions** change how the kit works on this project and win over this kit's
defaults, except over a gate or the rules in "Writing to the tracker".

When the file is missing, or lacks a section your step needs, stop and send the
supervisor the section's name with `send_message`; never fill it in with a guess.
**After the merge** is optional: without it, or without its part for a merge, the
integrator leaves the task as it is, which is the project's choice, not a gap. The
supervisor drafts a missing file with the human from `${SKILL_DIR}/sdlc.example.md`.

## Sections

| Section | What it holds | Who needs it |
|---|---|---|
| **Languages** | the language of the chat with the human, of pull requests and their comments, of tracker comments, of commit messages and of the openspec documents | everyone |
| **Git** | the remote, the base branch, how epic branches are named, the pull request branch name for each scale, the code host and its command-line tool | analyst, developer, integrator |
| **Tracker** | the issue types the routine skips | analyst, developer, integrator |
| **After the merge** (optional) | what to do with the task in the tracker after a merge, one part for a merge into the base branch and one for a merge into an epic branch, in the project's words: a comment by a template, a status, labels to add or remove, fields to set, and where each value comes from | integrator |
| **Checks** | the commands that must pass, where each runs, what is excluded from a normal round and why, what CI proves, how long to wait for CI | developer, reviewer, integrator |
| **External reviewer** | how to request a round, how to tell it finished, a time ceiling, the round cap | reviewer |
| **Review traps** | the project's known false greens and pitfalls, one per entry: symptom, how to spot it, how to get round it | developer, reviewer |
| **Extra instructions** | free text that changes the kit's work here, by role or for all | everyone |

A check command that no longer exists, or a trap that is no longer true, is a finding:
name it in your report so the human fixes the file.

## Talking to the human

- Write everything the human reads in the chat language of **Languages**: messages,
  questions, notes, artifacts meant for them, and short progress lines too.
- Ask the human a question only with `ask_human`, one call per question (LADO shows one
  agent's open questions as one card), with choices when there are some, never as a
  text message: a question in a message does not show in LADO's UI as one, so it waits
  unseen. `send_message` to the human only informs. A worker that reaches
  the human through the supervisor still asks the supervisor, which asks the human by
  card.
- A question the human skips or dismisses stays open: Skip closes the card, it does not
  agree. Neither decide it yourself nor ask it again. Go on from your recommendation as a
  premise marked open, also for the questions that depend on it (say so in their
  `details`), and carry it with that recommendation to the next gate: the analyst under
  "Questions for the human" in `design`, seen at `design_ok`; the developer in
  `build-report`, the reviewer in `ledger`, the integrator in its note; the supervisor
  carries it (its role). Approving that gate takes your recommendation unless the
  human's comment answers it otherwise. Ask again only when the work cannot go on from
  your recommendation, and say so.
- A skipped question that asks for a yes before an action (a tracker write, a commit,
  closing or discarding work, reassigning a task, a merge around a refusal) is a no:
  the action stays undone and the question goes to the gate as above. A recommendation
  never stands in for that yes, since such an action is hard to undo.
- A question about a defect or a problem says on the card, in a few plain lines, what
  is wrong and why it is built so (the cause), then the options with their consequences
  and your recommendation; without the cause the human answers with questions first.
- What the human must read before answering goes into the same message as the question
  (the `details` of `ask_human`, or an artifact attached to it), never into an earlier
  message: a question that arrives without its material gets an answer without a
  decision.
- Write in plain words everything the human reads: cards, questions, messages, gate
  notes, tracker comments, and the plain lines that head the documents they decide on.
  The human runs many sessions and must get into your question fast. Use a special term
  only when nothing plainer says it. There, name no internal code: no requirement,
  criterion, finding, decision or acceptance-criterion numbers (AC-1, D2, F3, R32), no
  step, outcome, gate or artifact names; say the thing itself ("the review's open remarks", what the product's user will
  see), not "variant A2". A card holds what the decision needs and no more, and can be
  decided without opening a document; history, logs, evidence and your own findings go
  into the artifact you attach. There is no line limit: an important decision may need
  more lines. The human can always ask for details. Below a document's plain lines, its
  parts for the agents keep their numbers and terms (the acceptance criteria of `design`,
  the ids of `ledger`), and so do pull request descriptions and commit messages.

## Writing to the tracker

You reach the tracker only through the skill `tracker`, asking it for each action by its
meaning: read the task with its comments, move it to a status, post a comment, link a
URL, add or remove a label, set a field. Name no tracker's commands, settings files or markup yourself, and use them only as
the skill `tracker` says: the project may use any tracker.

Reading is always fine. You write only what your step's routine names, on the run's
task; the actions of **After the merge** are part of the integrator's routine. A reported success is not proof that the tracker took it, so check each write by
what `tracker` gives back for it:
- a comment by the id `tracker` reports, among the task's comments; when it reports no
  id, find the comment by `tracker`'s mark as the newest in your name, and say so in
  your note;
- a status as the task now shows it, by meaning, or that it already was there;
- an assignee, a label added or removed, or a field as `tracker` reports it after the
  write, or its "already so";
- a write the task does not show (a link) by `tracker`'s own result; say so in your note.

Never compare the text you sent with the text the tracker keeps: it formats it and adds
its mark. Creating a new task, or any write the routine does not name, needs the human's
explicit "yes, create" for that very action; having shown them a draft or asked
"confirm?" earlier is not that yes. Skip the routine for an issue type **Tracker** lists
as skipped, and say so in your note.

- **Statuses** go by meaning: "in progress", "review". Ask `tracker` to move the task to
  the status that means it. When you are unsure which one that is, ask `tracker` which
  statuses the task can move to and pick by meaning; when none fits, ask the human.
- **Comments** are written in plain words ("Talking to the human"), in Markdown as the
  skill `tracker` asks text to be written, and handed to it as they are; the tracker skill formats them for its tracker.
- **A link** to a pull request: when `tracker` cannot link a URL, post it as a comment.
- **Assigning the task or labelling it**: when `tracker` can, do it; otherwise ask the
  human in your note to do it by hand. Assign to the account `tracker` works as: ask
  `tracker` which account that is and compare it with the task's assignee. Only when the
  task is assigned to another account, ask the human first.

An action of **After the merge** that `tracker` lacks or refuses, or a status it names that
no status of the task fits, follows the integrator's rule instead of the ones above.

## The task key as a name

Runs are named by the task key as a name, and branches carry it as `<key>`. An openspec
change is named by its meaning instead (`openspec-changes`). Convert the key yourself, in this order: drop everything up to the last `/`,
lowercase it, turn every other character that is not a letter or digit into `-`, collapse
repeated `-` and trim it from both ends, and put `task-` before a key of digits only
(`ABC-123` → `abc-123`, `#123` → `task-123`, `owner/repo#123` → `repo-123`). Every role
converts the same way, so the run and the branch get the same name.
