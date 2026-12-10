# Blueprint: sdlc

A process kit for one developer's day-to-day work on a project whose tasks live in a task
tracker (any tracker a kit of the session brings the skill `tracker` for; Jira Server through
`tracker-jira-server` is the one in use now): one tracker task becomes one run that takes the task, designs the change with the human
as an openspec change, builds it, drives the pull request through local and external review,
archives the change into the project's spec archive and merges. It carries over the human's
long-standing process on the project Clens (built on the Comet framework, Classic mode:
OpenSpec + Superpowers), without Comet's runtime, so that the kit can be improved on its own
and reused on other projects. It leads the session; a tracker kit gives its roles the skill
`tracker`, for example: `lado start <repo> --kit sdlc --kit tracker-jira-server`.

Sources: the interview in LADO session `kit-comet` (rounds 1–7, 2026-10-08), the brief
`BRIEF.md` of this repository, and the human's process dump `clens-process-dump.md`
(session artifact, 2026-10-08: memory routines, the `pr-converge` skill, 326 session
transcripts, 147 archived changes), cited below as "dump §N"; for 0.2.0, the human's answers
in LADO session `kit-sdlc` (2026-10-09), cited as "session kit-sdlc".

## 1. Requirements

- **R1** One tracker task is one run: from taking the task to a merged pull request and the
  task updated in the tracker. Several tasks run in parallel, each run in its own worktree.
  *Source:* round 2 answer 3 (the process from task to merge); dump §3.4 (a worktree per task).
- **R2** The kit is universal, not for Clens only. Everything a project differs in lives in
  the project's file `.lado/sdlc.md`: languages, what happens to the task after the merge, branch naming
  and base branch, check commands, the external reviewer, and free-form extra instructions
  that change the kit's work. *Source:* round 1 answer 5; round 3 answer 7; dump §8.
- **R3** Specifications go on in the openspec format, compatible with the project's archive:
  `openspec/changes/<name>/`, `openspec/changes/archive/<date>-<name>/`, the living
  `openspec/specs/`, design and plan documents in `docs/superpowers/{specs,plans,reports}/`,
  `openspec validate --specs --strict` passing. The openspec CLI is a prerequisite; the
  Comet state file `.comet.yaml` is not written. `openspec` and `git` run in every run on
  any project, so `kit.yaml` declares them in `expects.commands` and a session without them
  does not start; the code host's CLI (e.g. `gh`) comes from the project's settings
  (section **Git**), so it is not declared and the analyst checks it when it takes the
  task. *Source:* round 2 answer 1 ("very important:
  compatibility with the existing specifications"); round 3 answer 1.
- **R4** Work goes in phases; after any interruption the run goes on from the phase it
  stopped in, and each phase is done by an agent focused on it, with a fresh context.
  *Source:* round 2 ("Comet splits work into phases and always knows what to take next …
  survives unexpected stops"); dump §5 pattern 8 (long tasks exhaust the context).
- **R5** The task's scale — full, hotfix or tweak — is proposed by the agent and approved by
  the human; it sets how deep design and build go, not which flow runs.
  *Source:* round 2 (Comet's three scales); round 4 answer 3 (one flow, branching allowed).
- **R6** Nothing starts the code without the human's approval of the design (scope and
  design together), and nothing merges without the human's approval. On a critical
  disagreement or a change of scope an agent asks the human during its step; there is no
  other stop. *Source:* round 3 answer 2; round 4 answer 4; dump §7.1 C.
- **R7** Design is a dialogue with the human: brainstorming, then grilling for edge cases;
  UI options are shown rendered (an HTML mock-up), never as ASCII; the agent asks only about
  what the human can see and decides invisible engineering forks itself, listing them.
  *Source:* round 1 (grill-me at design); dump §6 rules 33–34, §7.3 items 8 and 11.
- **R8** Review is a loop of a local review pass and an external reviewer's round with a
  delta comment, recorded in a findings ledger. Confirmed blockers and important findings,
  and cheap minor ones, are fixed in the same branch; no follow-up tasks are filed. The
  developer runs the cleanup (simplify) lens on its own diff once, before the first review,
  without changing tests; there is no cleanup pass or final round after convergence. At
  most 2 external rounds for full and 1 for hotfix and tweak; another only on the human's
  decision. The reviewer reads the diff and the spec before the developer's `build-report`,
  and a dispute in the ledger is closed by evidence (code, test, spec), not argument;
  `build-report` lists every existing test changed or removed, with its reason, and the
  reviewer reads that test diff first. The closing report carries one line of metrics:
  rounds (local, external, substitute), findings confirmed and refuted by source (local,
  external), and what the review found after the developer's cleanup. The reviewer is
  read-only (`read_only: true`), so the kit does not run on Codex CLI and needs LADO 0.34.
  The review know-how is the kit's own, provider-neutral (no one CLI's review
  commands). *Source:* round 1 (the review routine); round 4 answer 4; round 6 ("our own
  skills for code review"); dump §2 (`pr-converge`), §6 rules 10–16; session kit-sdlc,
  2026-10-11 (the human's process review, proposals 3, 4, 6, 7; triage of `improve/sdlc-4`
  answers 3–5; kit-reports/sdlc-0.3.0-2026-10-09.md F12.1).
- **R9** The openspec change is archived after the human's approval at `merge_ok`, in
  `merge`, by a commit inside the pull request before the merge. The human decides the
  merge from the ledger and its closing report, which the reviewer writes whenever it
  reports `converged`; approving means "archive and merge" with the findings the ledger
  leaves open. When the change cannot be archived (a task not checked without a reason, a
  delta that contradicts a living spec, a failed validation), the files are restored,
  nothing is merged and the work goes back to `build` (`conflicts`). *Source:* round 4
  answer 2; dump §5 pattern 1 (35 of 53 tweak changes were review-fix rounds caused by
  archiving before review); session kit-sdlc, 2026-10-11 (the human's process review,
  proposal 2; triage of `improve/sdlc-4` answers 1–2).
- **R10** Merge follows the human's routine: bring the base branch in, merge with a merge
  commit (never squash), check the merge by the pull request's state, delete the branch and
  the worktree. *Source:* round 1 (merge procedure); dump §1.2 «Мерж PR», «Мерж PR в эпик».
  What then happens to the task in the tracker is the project's rule, not the kit's: the
  section **After the merge** of `.lado/sdlc.md`, one part for a merge into the base branch
  and one for a merge into an epic branch, in the project's words (a comment by its
  template, a status, labels to add or remove, a field such as the release, and where each
  value comes from). The integrator does exactly what the part for its merge says, through
  `tracker`, and nothing else; without the section or the part the task is not touched and
  the note says so, naming an old **Tracker** line «Waiting for release label» when the
  file still has one. The kit knows no label, status or release of its own. When the
  section asks for a comment by a template, the kit's rule for filling it holds: from the
  pull request's description and the change's proposal and design, by layer, for QA what
  to check in plain words, in the settings' tracker comment language, read back by its id.
  An action the session's `tracker` lacks (`field` in tracker-yougile before 0.5.0 or
  tracker-jira-server before 1.6.0) or one the tracker refuses gets no workaround: the
  integrator does the rest and names in its note what was not done and why; the merge
  stays `merged` and the human decides. The old line is no longer read; the README says
  how to move it into the section. *Source:* task LAD-118 and its discussion in LADO
  session `kit-tracker-yougile` (2026-10-21: "the integrator must not know it has to set
  some label … it follows the project's rules in `.lado/sdlc.md` … if nothing is
  described there, nothing has to be done"); task LAD-113 (the release number on the
  task); triage of `improve/sdlc-6` answers 1–2.
  Bringing the base in after `merge_ok` opens no second `merge_ok` when the pull request's
  code is unchanged: a conflict wholly in the changelog file (`CHANGELOG.md` and the like:
  `CHANGES`, `HISTORY`) the integrator resolves itself, keeping both sides' entries, runs
  the **Checks**, merges, and says in its note what it brought in and how it resolved it.
  A conflict in any other file is `conflicts` as before, and the run comes back to
  `merge_ok`. No list of such files in the project's settings until a real run shows
  another one (R15). *Source:* task LAD-146, S1 (LAD-143: gates #126 → #127 over a
  CHANGELOG-only conflict; 20 `merge_ok` on 14 steps of epic LAD-116); triage of
  `improve/sdlc-7` answer 1.
- **R11** Agents write to the tracker only as the routine says: take the task (assign, "in
  progress"), link each pull request, move to "review" only on the task's last pull request,
  what the project's **After the merge** says (R10). A new tracker task only after the human's explicit yes. All of
  it through the skill `tracker`. One rule for what `tracker` may lack: when it has the
  action (assign a task, label an existing one, link a URL), the routine does it; otherwise
  the human does it by hand, asked in the agent's note (a link goes in as a comment); an
  action of **After the merge** follows R10 instead. The kit does not bring `tracker` itself: another kit of the
  session does (now `tracker-jira-server`; another tracker kit with a skill of the same
  name fits as well), so `kit.yaml` declares it in `expects.skills` and the roles that use
  it name it in their `skills:`. `expects.skills` needs LADO 0.29 and `expects.commands`
  (R3) LADO 0.30; `kit.yaml` sets the version LADO needs for the whole kit (now `">=0.42"`, section 5, 0.7.0)
  (round 7: a LADO change made for this kit, released in LADO 0.29.0). *Source:* brief
  ("Known so far: the tracker"); dump §1.1, §6 rules 3–5; round 7 (B1).
- **R12** Specialised roles, each good at one kind of work with its own rights: analyst,
  developer, reviewer, integrator. *Source:* round 4 ("specialised roles … that fit the
  budget and do only their task well"; answer "4 roles").
- **R13** The lessons of the human's history that hold on any project are rules for the
  agents: a behaviour fix starts from a test seen red; a load-bearing check must be shown
  able to fail; check results are reported as numbers with what was not run; no `git add
  -A`, no bare stash, no force push. *Source:* round 1 ("extract useful routines and turn
  them into rules for our agents"); dump §6.
- **R14** Everything the human reads is in the language the project's settings name, and
  whatever they must read comes with the question, on its card (its `details` or an
  attached artifact), not in an earlier message.
  *Source:* dump §6 rules 32, 35.
  What the human reads is written so that someone coming from another session gets it
  quickly: plain words, a special term only when it is needed; no internal codes on a
  card, in a question, a message or a gate note (requirement, criterion, finding or
  decision numbers, step, outcome or artifact names), the thing said in words instead; a
  card holds what the decision needs and no more, so it can be decided without opening
  documents, and the rest (history, logs, evidence, the worker's own findings) goes into
  the attached artifact; the human can always ask for details. No fixed line limit: an
  important decision may need more lines, a simple one needs few. The supervisor retells
  a worker's question, finding or a command's output for the human, never passes it on
  as it came. The documents the human decides on begin with a few plain lines: the design
  with what changes for the product's user, what is out and what the human must decide;
  the review's ledger with what was checked, what stays open with its risk and whether the human must decide it,
  and the pull request's link. The same plain words hold for comments in the tracker,
  which people outside the session read; the pull request's description and commit
  messages stay written for developers. *Source:* the human, triage of `improve/sdlc-9`
  (their experience of the kit's runs: cards full of codes such as D1, R32 and dense
  technical text, read only after opening the artifacts and asking the agent to say it
  simpler; answers: plain words in LADO and tracker comments, a plain summary on top of
  the design and the ledger, no line limit, "the text must be clear so the human gets
  into the question fast").
  A question to the human is a card (`ask_human`, with choices when there are some), from
  any role, one call per question: LADO shows one agent's open questions as one card, each
  with its own buttons, so a round is several calls, never numbered questions in one
  `details`. A question the human skips or dismisses stays open: the agent neither decides
  it nor asks again, but carries it with its recommendation to the next gate's questions
  (the analyst: the design's "Questions for the human", seen at `design_ok`; a worker
  through the supervisor: in its step's artifact, named by the supervisor at the run's
  next gate), going on from its recommendation meanwhile; it asks again only when the
  work cannot go on without it, saying so. A skipped question that asks for a yes before
  an action hard to undo (a write, a commit, closing or discarding work, a reassignment, a
  merge around a refusal) is a no: the action stays undone. Approving the next gate
  (`design_ok`, `merge_ok`) takes the agent's recommendation on each open question; the
  human answers one otherwise in the comment or the reason for rejecting. A skipped leave
  to go without the external review round is no leave: the human decides it at
  `merge_ok`. A skipped proposal to drop the task means it stays; a skipped
  question on a dropped task's status leaves the status as it is. A text message to the
  human only informs. The analyst asks the human
  directly; the developer, the reviewer and the integrator still ask the supervisor,
  which answers what it can and asks the human the rest by card. A question about a
  defect goes: what is wrong, why it is built so (the cause), the options with their
  consequences, the recommendation. At a gate or a loop limit the supervisor gives its
  advice on LADO's card with `recommend`, not in a message of its own. *Source:* task
  LAD-146, S2 (remark #521: four questions of the analyst in S1 of epic LAD-116 came as
  text, unseen in the UI), S3 (LAD-143: three counter-questions #1428 → #1434 before the
  cause), S4 (the gate message duplicated LADO's gate card); triage of `improve/sdlc-7`
  answers 2–4.
- **R16** The kit works with any task tracker. Its roles never reach a tracker themselves and
  name no tracker's commands, settings files, markup or key format; they use them only as
  the skill `tracker` says. They know only that the skill `tracker` is there and ask it for actions by meaning (read the task with its
  comments, change its status, comment, link the pull request). Text for the tracker is
  Markdown; the tracker skill formats it for its tracker. A tracker kit used with `sdlc`
  must therefore accept Markdown: `tracker-jira-server` does from 1.0.1; 1.1.0 is the
  first that can also assign a task, label an existing one and show each comment's id,
  and the README names 1.6.0 or newer, the first that can also set a field (R10). A write is checked by what `tracker` gives back for it (a comment by
  its id, a status, assignee or label as the task shows it, by meaning), never by
  comparing the text sent with the text kept, which the tracker formats and marks. The
  task is assigned to the account `tracker` works as, never to a guessed login. Text for
  the tracker is written as the skill `tracker` asks (for Jira, a paragraph per line). Statuses are named by their
  common meaning ("in progress", "review"); the agent may ask `tracker` which statuses the
  task has and picks by meaning (a shared contract of status words between `sdlc` and
  tracker kits is left for later). Run and branch names are made from the task key
  converted to lowercase letters, digits and `-` (`ABC-123` → `abc-123`, `#123` →
  `task-123`; the rule is in `sdlc-settings`); an epic only when the tracker has them.
  An openspec change is named by its meaning (`git-check`), never by the key: the key
  would outlive the tracker in the openspec archive. Its `proposal.md` names the task in
  a first line `Task: <KEY>`, the key as the tracker shows it, and the artifact `design`
  names the change for the later steps; a name taken by an open or an archived change
  gives way to another of the same meaning, and the human is asked only when the open
  change that holds it is the same task's (session kit-sdlc, 2026-10-12, task LAD-11;
  the clash rule as Comet's `comet-open` has it). *Source:* session kit-sdlc, 2026-10-09
  ("sdlc must not go to any tracker itself … only know it has the skill tracker and ask it";
  "markup in universal Markdown … the tracker formats it"; "use common statuses … adapt by
  meaning"; "convert the key to the format we need"; on F5.7 of the 0.2.0 check: "we are
  implementing it in the tracker right now"; 2026-10-09: "v1.1.0 is released: assign, label,
  comment ids, status words"). No upgrade path from 0.1.x: no project uses
  the kit yet (session kit-sdlc, 2026-10-09).
- **R15** The kit grows in versions; the plan of versions is kept in this blueprint
  (section 5). From 0.4.0 the rules are frozen until the kit has real runs: a new rule
  enters only with a fact from a real run of the kit (a run, its ledger or metrics), not
  from a critic's report; a row of section 5 names that fact. *Source:* round 1 ("break
  the build into phases … save the plan and follow it"); session kit-sdlc, 2026-10-11 (the
  human's process review, proposal 1).

## 2. Starting point

The transferred process (round 1 answer 3, dump §3 and §5), as the human runs it on Clens:

| # | Step | Who | Hands on | Read later by |
|---|---|---|---|---|
| 0 | Rank the Jira backlog (rarely) | agent, human picks | ranked list | human |
| 1 | Take the task: assign, In Progress, read description, comments, attachments, links; skim the code; confirm it is still relevant | agent | understanding of the task | step 2 |
| 2 | Comet open: scale (full/hotfix/tweak), openspec proposal and delta spec; grilling | agent, **human confirms** | openspec change | steps 3–6 |
| 3 | Comet design (full only): brainstorming, grilling, design doc, plan | agent, **human confirms** | design doc, plan | step 4 |
| 4 | Comet build: TDD, subagents or inline | agent | code, tasks.md | step 5 |
| 5 | Comet verify: checks, verify report | agent | report | merge gate |
| 6 | Comet archive, push, open the PR; Jira link + Code Review | agent, human confirms | PR | step 7 |
| 7 | Review loop (`pr-converge`): local review, triage with the human, fixes, `@claude` bot round; cleanup, final round | agent, **human triages** | ledger, closing report | human |
| 8 | Merge: pull master, conflicts, merge commit, cleanup | agent, **on the human's command** | merged PR | — |
| 9 | Jira: label `waiting_for_stage`, two-part report comment | agent | Jira comment | QA, developers |

It is closest to the archetype **Feature with design gate** (designer, implementer,
reviewer; gates before the work and before the merge). What changed and why:
- Step 0 and the QA hand-off (release) stay with the human for v1 (section 5, plan).
- Steps 1–3 are one step of one role (analyst): they are one dialogue with the human, and
  Comet's open and design confirmations become one gate, `design_ok` (R6).
- Comet's verify (an artifact check) moves into the review: the reviewer checks the change
  against its spec as well as the code (R8).
- Archive moves after the review and the merge gate, into `merge`, so review fixes belong
  to the original change and a rejected merge has no archive to undo (R9).
- Per-round triage with the human becomes a rule (R8) plus the merge gate.
- An integrator takes archive, merge and the tracker: other rights (merge, tracker writes) and a fresh
  context after the review loop (R4, R12).
- Comet's state file, guards and resume are LADO's run state, step outcomes and `max_visits`.

```yaml
name: task
start: design
states:
  design:
    agent: analyst
    outcomes: {ready: design_ok, dropped: dropped}
  design_ok:
    gate: approval
    outcomes: {approved: build, rejected: design}
  build:
    agent: developer
    outcomes: {ready: review, redesign: design}
  review:
    agent: reviewer
    max_visits: 6
    outcomes: {changes: build, converged: merge_ok}
  merge_ok:
    gate: approval
    outcomes: {approved: merge, rejected: build}
  merge:
    agent: integrator
    outcomes: {merged: done, conflicts: build}
  done:
    end: true
  dropped:
    end: true
```

![task](blueprint-flows/task.svg)

`review` visits (`max_visits: 6`): the first local round, a local round after its fixes,
the external rounds up to the round cap (2 for full, 1 for hotfix and tweak), and a
re-entry after a rejection at `merge_ok` or `conflicts`; the limit is a rare stop. On a
later visit the reviewer marks its previous findings RESOLVED or STILL OPEN. `build` on a
later visit fixes what the ledger, the human's rejection, the merge conflict, a refused
archive or a red CI from `merge` names; after `redesign` it builds the newly approved
design. On its first visit it runs the cleanup lens on its own diff before `ready`.

## 3. Traceability

| Element | Kind | Covers | Why it exists / why nothing simpler |
|---|---|---|---|
| `supervisor` | role (lead) | R1, R6, R14, R16 | Starts one run of `task` per tracker task the human names (the run named after its key, converted), in the human's language; answers blocked workers and asks the human the rest by card; gives its advice on the gate's card with `recommend`. |
| `analyst` | role | R5, R7, R11, R12, R14, R16 | Takes the task in the tracker and runs the design dialogue with the human directly, by card (the other workers reach the human through the supervisor); writes documents only, never code. |
| `developer` | role | R4, R8, R12, R13 | Builds from the approved artifacts with a fresh context; runs the cleanup lens on its diff before the first review; fixes what the review, a rejection or a conflict names. |
| `reviewer` | role (read-only) | R8, R12, R13, R14 | A fresh look the developer cannot give itself: fixes and cleanups introduce defects (dump §5 pattern 3). `read_only: true`: it shares the worktree with the developer, and the rule is the CLI's, not only the prompt's (R8). |
| `integrator` | role | R9, R10, R11, R12, R16 | Other rights (archive, merge, tracker writes) and a fresh context after the long review loop; follows the merge routine with its known traps. |
| `task` | flow | R1, R4 | One run per task; LADO keeps its state, so it resumes after any stop. |
| `task.design` | work step | R3, R5, R7, R11, R14, R16 | Takes the task ("in progress"; assigns it through `tracker`, or asks the human to), checks it is still relevant (`dropped` otherwise), proposes the scale, writes the openspec change, and for full the design doc and plan; names the target branch (base or epic) and checks `.lado/sdlc.md` is on it, and that the code host's CLI of **Git** runs and is logged in. Reads `build-report` on a return. Produces `design`. |
| `task.design_ok` | gate | R5, R6, R14 | Code starts only on the human's approval of scope, scale and design. Reads `design`. |
| `task.build` | work step | R8, R11, R13, R14 | TDD and the change; the cleanup lens on the first visit; the project's checks; push; the pull request, its link in the tracker, "review" on the last PR; changed or removed existing tests listed in `build-report`. `redesign` when the work needs a scope change. Reads `design`, `ledger`. Produces `build-report`. |
| `task.review` | work step | R8, R13, R14 | Local review pass, external round with a delta, findings ledger (beginning with a few plain lines and the pull request's link), check against the spec, the closing report with its metrics line on `converged`; `max_visits: 6` (the first local round, a local round after its fixes, up to 2 external rounds and a re-entry after `merge_ok` or `conflicts`; the limit is a rare stop, not a step of an ordinary run). Reads `design`, `build-report`. Produces `ledger`. |
| `task.merge_ok` | gate | R6, R9, R10, R14 | The archive and the merge to the base branch are hard to undo (stage deploys from it on Clens). Approving means "archive and merge" with the ledger's open findings, taking the worker's recommendation on an open question. Reads `ledger`. |
| `task.merge` | work step | R3, R9, R10, R11 | Archives the openspec change inside the PR (`openspec-changes`), brings the base in, merges with a merge commit, checks by state, cleans up, does the project's **After the merge** for its target through `tracker` (nothing when the section or its part is missing), and says in its note what it did and did not; `conflicts` back to build when the change cannot be archived (files restored, nothing merged), bringing the target in conflicts in a file other than the changelog (a conflict only in the changelog it resolves itself, keeping both sides, and merges with no second `merge_ok`: R10) or a local check is red for a cause in the work; a red CI after the push leaves the pushed merge: `conflicts` for a cause in the work, the supervisor otherwise. Pushes to the pull request's branch as the developer does. Reads `design`, `ledger`. |
| `sdlc-settings` | skill | R2, R10, R11, R14, R16 | The format of `.lado/sdlc.md` (with the optional section **After the merge** and its neutral example: comment, status, label, field) and how every role reads it, how every role talks to the human (plain words without internal codes, a card that can be decided without opening documents, details in the attached artifact; a question by card, one call per question; a skipped one stays open for the next gate; a defect's cause before its options), and the routine of writes to the tracker ("Writing to the tracker"): what the roles ask `tracker` for, by meaning, and what the human does by hand when `tracker` lacks an action; one place instead of five roles. |
| `openspec-changes` | skill | R3, R9, R16 | How to create, validate and archive a change compatibly with the project's archive (analyst, developer, reviewer, integrator); undoing a pushed archive when a fix after it changes the spec; the change named by its meaning, with its `Task:` line. |
| `review-loop` | skill | R8, R13, R14 | The human's `pr-converge` routine, provider-neutral: passes, verdicts, ledger, delta comment, stop rule, round caps by scale, closing report with its metrics line, false-green traps; its references hold the review lenses (breadth, precision, cleanup), written in the kit's own words from the review tools the human uses now (session artifact with their texts, round 6), never naming one CLI's commands. Project-specific traps (Clens's `.claude/pr-converge.md`) belong in the project's `.lado/sdlc.md`, not here. |
| `engineering-rules` | skill | R13 | The history's general lessons (red test first, checks that can fail, evidence as numbers, git safety), shared by developer, reviewer and integrator. |
| superpowers skills (brainstorming, writing-plans, test-driven-development, systematic-debugging, verification-before-completion) | dependency skills | R5, R7, R8 | The methods Comet Classic used; published, so declared in `dependencies.skills`, not copied. |
| `grilling` | dependency skill | R7 | The human's grilling step at design. |
| `tracker` (a tracker kit, now `tracker-jira-server`) | skill of another kit | R2, R11, R16 | The task tracker, whatever it is; the roles ask it for actions by meaning and never use its syntax or settings files; declared in `kit.yaml` `expects.skills` (LADO >= 0.29), named in the `skills:` of analyst, developer, integrator and supervisor; the session adds a kit that provides it. |
| `openspec` | command (expects) | R3 | The openspec CLI every run uses to create, validate and archive the change; declared in `expects.commands` (LADO >= 0.30), so the session does not start without it. |
| `git` | command (expects) | R1, R9, R10, R13 | Branches, commits, the archive commit and the merge in every run; declared in `expects.commands`. The code host's CLI is not: it comes from the project's settings (R3). |

Reverse check:
- R1: `supervisor`, `task`. R2: `sdlc-settings`. R3: `task.design`, `openspec-changes`,
  `task.merge`, `openspec`. R4: `task`, `developer`, the four roles' fresh contexts. R5: `analyst`,
  `task.design`, `task.design_ok`. R6: `task.design_ok`, `task.merge_ok`, `supervisor`.
  R7: `analyst`, `task.design`, brainstorming, `grilling`. R8: `reviewer`, `task.review`,
  `task.build`, `review-loop`. R9: `task.merge_ok`, `task.merge`, `openspec-changes`, `git`. R10: `integrator`,
  `task.merge_ok`, `task.merge`, `sdlc-settings`. R11: `analyst`, `task.design`, `task.build`,
  `task.merge`, `tracker`, `sdlc-settings`. R12: the four roles. R13: `engineering-rules`, `review-loop`,
  `developer`, `reviewer`. R14: `sdlc-settings`, `supervisor`, `analyst`, `reviewer`, `review-loop`,
  `task.design`, `task.design_ok`, `task.build`, `task.review`, `task.merge_ok`. R15: section 5. R16:
  `sdlc-settings`, `tracker`, `supervisor`, `analyst`, `integrator`, `openspec-changes`.

## 4. Complexity budget

Counted by the `kit-budget` script on the built kit (sdlc 0.9.0, 2026-12-10).

| Measure | Where | Value | Green / yellow up to | Zone | Reason, when not green |
|---|---|---|---|---|---|
| Worker roles (not supervisor) | kit | 4 | 3 / 5 | yellow | R12, R4: the human asked for specialised roles; a run keeps one worker per role, so with three roles the developer would carry the whole review loop's context into archive and merge, and merging and tracker writes are rights the developer does not otherwise need. |
| Work steps in a flow | flows/task.yaml | 4 | 5 / 8 | green | |
| Gates in a flow | flows/task.yaml | 2 | 2 / 3 | green | |
| Words in a role prompt | agents/analyst.md | 830 | 800 / 1500 | yellow | R14: the plain lines for the human on top of `design` and the one-line question form are the analyst's own (it alone writes `design` and asks the design questions); the general rule stays in `sdlc-settings`. |
| Words in a role prompt | agents/developer.md | 705 | 800 / 1500 | green | |
| Words in a role prompt | agents/integrator.md | 711 | 800 / 1500 | green | |
| Words in a role prompt | agents/reviewer.md | 511 | 800 / 1500 | green | |
| Words in the lead's prompt | agents/supervisor.md | 898 | 1000 / 1500 | green | |
| Own skills | kit | 4 | 5 / 10 | green | |
| MCP servers | kit | 0 | 2 / 4 | green | |
| Similar paragraphs | kit | none | | green | |

## 5. Change log

| Date | Version | Change | ← Fact (session, run, metric or report) |
|---|---|---|---|
| 2026-10-08 | 0.1.1 | `merge`: undo the merge only before the push; a red CI after it leaves the pushed merge commit: `conflicts` for a cause in the work, the supervisor otherwise; push only with every check green | kit-reports/sdlc-0.1.0-2026-10-08.md F5.5, F3.7 |
| 2026-10-08 | 0.1.1 | `review-loop`: a minor `fix` rides with the next round's fixes and does not count as something to fix for the external round or the stop criterion | same report, F3.6 |
| 2026-10-08 | 0.1.1 | The settings files are checked on the run's target branch (base or epic), not only the base | same report, F2.4 |
| 2026-10-08 | 0.1.1 | `task.review` `max_visits` 5 → 8 | same report, F8.1 |
| 2026-10-08 | 0.1.1 | Supervisor at `cancel` tells the human what is left and asks before closing anything; analyst at `dropped` after In Progress asks whether to move the task back | same report, F12.2, F12.3 |
| 2026-10-08 | 0.1.1 | Analyst leaves the execution header of `writing-plans` out of the plan file | same report, F5.6 |
| 2026-10-08 | 0.1.2 | Integrator pushes to the pull request's branch as the developer does; developer's "Fixing" covers a red CI from `merge` | kit-reports/sdlc-0.1.1-2026-10-08.md F2.6, F3.9 |
| 2026-10-08 | 0.1.2 | Analyst talks to the human directly again (rule lost in 0.1.1); after the settings answer it fetches and checks again | same report, F7.2, F2.5 |
| 2026-10-08 | 0.1.2 | `review-loop`: one reading of when a minor `fix` is fixed or declined; when the reviewer cannot start a fresh agent, it asks the human whether to go on without the external round | same report, F3.8, F11.1 |
| 2026-10-08 | 0.1.2 | `dropped`: the analyst asks about moving the task back before dropping; the supervisor names what is left when a pull request exists | same report, F12.3, F12.4 |
| 2026-10-08 | 0.1.2 | `archive` and `merge-report` match `openspec-changes` and the manual label | same report, F3.10, F5.8 |
| 2026-10-08 | 0.1.2 | Blueprint prose on `merge` and `review` visits matches the flow | same report, F5.7, F8.2 |
| 2026-10-08 | 0.1.2 | No fallback reviewer from the supervisor: the reviewer without a fresh agent asks the human; their "go on without the external round" holds for the rest of the loop and counts for the stop criterion | kit-reports/sdlc-0.1.2-2026-10-08.md F12.7, F3.13, F7.4 |
| 2026-10-08 | 0.1.2 | `build` after `redesign` builds the newly approved design; `design` quotes either reason for a return; the pull request is opened when none is open | same report, F2.10, F4.3, F2.9 |
| 2026-10-08 | 0.1.2 | `dropped` after a rejection at `design_ok` or after `redesign`: the supervisor names the committed work before asking to discard | same report, F12.8, F2.8 |
| 2026-10-08 | 0.1.2 | Integrator reads convergence from the ledger and archives nothing when it is not shown; the developer fixes a red CI from `merge` on top of the branch | same report, F10.2, F3.12, F3.11 |
| 2026-10-08 | 0.1.2 | `review-loop`: breadth first only on a full change; no external round over an unpushed head. Settings file put on the run's target branch. Analyst names `grilling` with the method-only rule | same report, F5.14, F3.14, F12.9, F5.11 |
| 2026-10-08 | 0.1.2 | Blueprint prose: `build` revisits, `task.design` assign, users of `openspec-changes` and `engineering-rules` | same report, F8.3, F5.15, F5.16, F5.13 |
| 2026-10-08 | 0.1.2 | Developer's "Fixing" covers a red local check after the target was brought in; a task may stay unchecked with a reason in `build` and the review | kit-reports/sdlc-0.1.2-2026-10-08.md (visit 3) F2.11, F5.17 |
| 2026-10-08 | 0.1.2 | `merge_ok` over an unconverged ledger: the human sends it back (the developer quotes it and reports `ready`) or accepts the findings (the integrator archives first, then merges) | same report, F3.15 |
| 2026-10-08 | 0.1.2 | `review-loop`: a remote head ahead or diverged goes to the developer with both heads; a return from `merge_ok` or `conflicts` gets a precision pass and an external round; the human's answer on a skipped round is followed either way | same report, F3.16, F8.4, F7.5 |
| 2026-10-08 | 0.1.2 | Reviewer makes no probe edits: a check it cannot see fail goes into the ledger as unverifiable | same report, F5.18 |
| 2026-10-08 | 0.1.2 | `dropped` asks about moving the task back from "review" too; `build` wording on the first visit; blueprint `task.merge` prose | same report, F12.10, F9.4, F5.19 |
| 2026-10-09 | 0.1.3 | README installs the kit from the official marketplace (`lado kits add sdlc -m official`) | human, session kit-sdlc (publishing) |
| 2026-10-09 | 0.2.0 | Any task tracker (R16): no `.lado/tracker.yaml` check; roles name tracker actions by meaning, never `jira.py` syntax; one rule for an action `tracker` lacks (assign, label, link); "Writing to the tracker" and settings section **Tracker** | kit-reports/sdlc-0.1.3-2026-10-09.md F5.1, F10.1, F5.4, F9.2 |
| 2026-10-09 | 0.2.0 | Merge comment in Markdown, the tracker skill formats it; statuses by common meaning, no status words in `.lado/sdlc.md`; names from the task key converted to lowercase letters, digits and `-`, epics only when the tracker has them | same report, F5.2, F5.3, F5.5; session kit-sdlc answers 1–3 |
| 2026-10-09 | 0.2.0 | kit.yaml description, README and the flow's description: a task tracker, `tracker-jira-server` as the example | same report, F10.2 |
| 2026-10-09 | 0.2.1 | README: tracker-jira-server 1.1.0 or newer, assign and label no longer shown as missing; R16 names the released tracker | kit-reports/sdlc-0.2.0-2026-10-09.md (commit 29a4c8f) F10.1 |
| 2026-10-09 | 0.2.1 | A tracker write is checked by what `tracker` gives back (comment by id, status, assignee, label by meaning), never by comparing text; the developer's copy of the rule removed | same report, F3.1, F6.2 |
| 2026-10-09 | 0.2.1 | The merge comment is written as the skill `tracker` asks; the analyst assigns the task to the account `tracker` works as | same report, F5.1, F5.2 |
| 2026-10-09 | 0.3.0 | `expects.commands: [git, openspec]`, `dependencies.lado: ">=0.30"`; README and R3, R11 to match; the code host's CLI stays in the settings, and the analyst checks it runs and is logged in when it takes the task | kit-reports/sdlc-0.2.1-2026-10-09.md (commit d345e4d) F10.1, F10.2 |
| 2026-10-09 | 0.3.0 | Archive path, one rule: grep for contradictions before `openspec archive`; a failed check after it restores the files and commits nothing; only an unconverged review can be accepted at `merge_ok`, the gate's question says so; `merge` that cannot archive merges nothing and reports `conflicts` | same report, F3.1, F3.2 (were F3.2, F3.3 of kit-reports/sdlc-0.2.0-2026-10-09.md, commit 29a4c8f); session kit-sdlc, triage of `improve/sdlc-3` answer 1 |
| 2026-10-09 | 0.3.0 | `merge` reads `ledger`; without a closing report in the ledger the integrator writes it from the ledger's rows, the residual risk and the human's acceptance at `merge_ok` | same report, F2.1, F2.2 |
| 2026-10-09 | 0.3.0 | One place for the `merge` routine, the review's stop criterion and the contents of `merge-report` (the role or `review-loop`; the flow points to them) | same report, F6.1, F6.2, F6.3 |
| 2026-10-09 | 0.3.0 | `sdlc-settings`: the assignee rule says how to tell the task is held by `tracker`'s account; the read-back lead sentence matches the items that accept `tracker`'s report | kit-reports/sdlc-0.2.1-2026-10-09.md (commit b0573e6) F3.7, F5.3 |
| 2026-10-09 | 0.3.0 | Undoing a failed archive deletes every untracked path under `openspec/` (a new capability's spec too); a status write accepts "already there"; `archive` `do` points to the role for why nothing was archived | kit-reports/sdlc-0.3.0-2026-10-09.md F3.1, F3.2, F6.1; human's comment at `release_ok` |
| 2026-10-11 | 0.4.0 | Step `archive` and artifact `merge-report` dropped: `merge` archives after `merge_ok`; approving `merge_ok` means "archive and merge"; the reviewer always writes the closing report; a refused archive is `conflicts` | session kit-sdlc, the human's process review (2026-10-11) proposal 2; triage of `improve/sdlc-4` answers 1–2 |
| 2026-10-11 | 0.4.0 | Lighter review: the developer's cleanup before the first review, no cleanup pass or final round; round cap 2 for full, 1 for hotfix and tweak; `review.max_visits` 8 → 6 | same review, proposal 3; triage answer 3 |
| 2026-10-11 | 0.4.0 | Reviewer reads the diff and spec before `build-report`, disputes closed by evidence; changed or removed existing tests listed in `build-report` and read first; metrics line in the closing report | same review, proposals 4, 6, 7; triage answer 4 |
| 2026-10-11 | 0.4.0 | Reviewer `read_only: true`; `dependencies.lado: ">=0.34"`; README: no Codex CLI | kit-reports/sdlc-0.3.0-2026-10-09.md F12.1; triage answer 5 |
| 2026-10-11 | 0.4.0 | Rule freeze until real runs (R15) | same review, proposal 1 |
| 2026-10-11 | 0.4.0 | Archive undone by `git revert` whenever a fix after it changes the spec, whatever the return; a return with the change already archived rewrites the closing report file | kit-reports/sdlc-0.4.0-2026-10-11.md F8.1, F8.2; human's comment at `release_ok` |
| 2026-10-12 | 0.5.0 | An openspec change is named by its meaning, not by the task key; `proposal.md` starts with `Task: <KEY>`; a taken name gives way to another of the same meaning, the human asked only when the open change holding it is the same task's; run and branch names keep the key | real run `task/lad-5` of the project lado: its change `openspec/changes/lad-5-git-check/` carries the key into the archive; task LAD-11; triage of `improve/sdlc-5` answers 2–4 |
| 2026-10-12 | 0.5.0 | Section 3: the `openspec-changes` row matches the archive undo of 0.4.0 | kit-reports/sdlc-0.4.0-2026-10-11.md F6.1; triage answer 1 |
| 2026-10-21 | 0.6.0 | What happens to the task after the merge is the project's section **After the merge** of `.lado/sdlc.md` (base branch, epic branch); the integrator does exactly it through `tracker`, nothing without it; the built-in waiting-for-release label, the epic "comment only" rule and the **Tracker** comment template leave the kit; the kit's rule for filling a comment template stays | task LAD-118 (from LAD-113; the project lado keeps its post-merge status and release rules as text in **Tracker**, which the kit cannot follow); triage of `improve/sdlc-6` answer 2 |
| 2026-10-21 | 0.6.0 | An action of **After the merge** the tracker lacks or refuses: the rest is done, the note names what was not; README names tracker-yougile 0.5.0 and tracker-jira-server 1.6.0 for `field`, and how to move the old «Waiting for release label» line (no longer read; the note names it when found) | task LAD-118; triage answer 1 |
| 2026-10-25 | 0.7.0 | A conflict wholly in the changelog file when bringing the base in: the integrator resolves it (both sides' entries), runs the **Checks** and merges with no second `merge_ok`, naming the resolution in its note; any other conflict is `conflicts` as before | task LAD-146 S1 (LAD-143, gates #126 → #127); triage of `improve/sdlc-7` answer 1 |
| 2026-10-25 | 0.7.0 | `sdlc-settings` "Talking to the human": a question to the human only by card (`ask_human`, choices when there are some), a text message only informs; a question about a defect gives the cause before the options; the analyst's line matches | task LAD-146 S2 (remark #521), S3 (LAD-143, #1428 → #1434); triage answers 2–3 |
| 2026-10-25 | 0.7.0 | Supervisor: at a gate or a loop limit its advice goes on LADO's card with `recommend`, no message of its own; `dependencies.lado: ">=0.42"` | task LAD-146 S4; triage answers 4–5 |
| 2026-10-25 | 0.7.0 | R14: what the human must read comes with the question on its card, not as the last message before it (the blueprint only; `sdlc-settings` already says so) | kit-reports/sdlc-0.7.0-2026-10-25.md F5.3; the human at `release_ok` of `improve/sdlc-7` ("fix F5.2 and F5.3") |
| 2026-12-07 | 0.8.0 | R14: one `ask_human` per question, a round is several calls (analyst for every task size, the dropped task's status as its own card, the supervisor relaying a worker's questions) | task LAD-375 (found designing LAD-368); kit-reports/sdlc-0.7.0-2026-12-07.md F5.1, F7.1; triage of `improve/sdlc-8` answer 1 |
| 2026-12-07 | 0.8.0 | R14: a skipped or dismissed question stays open and goes with the agent's recommendation to the next gate (`sdlc-settings`; `design` is done when every question is answered or skipped) | kit-reports/sdlc-0.7.0-2026-12-07.md F3.1; triage answers 2–3 (the human uses Skip to close a card, not to agree) |
| 2026-12-07 | 0.8.0 | R14: the skip rule on every path: going on from the recommendation (also for dependent questions), a worker's skipped question named by the supervisor at the next gate, approving `design_ok` takes the recommendations, a skipped drop proposal keeps the task, a skipped status question leaves the status; `review-loop` says "leave out" for a round the human waives | kit-reports/sdlc-0.8.0-2026-12-07.md N7.1, N7.2, N3.1, N2.1, N5.1, N5.2; the human at `release_ok` of `improve/sdlc-8` ("довести Skip …; N6.1 оставить") |
| 2026-12-07 | 0.8.0 | R14: a skipped yes before an action hard to undo is a no; approving `merge_ok` takes a worker's recommendation; open questions in `build-report` and `ledger` (the integrator in its note); a skipped leave for the external round goes to `merge_ok`; a skipped drop is listed as "kept" | kit-reports/sdlc-0.8.0-2026-12-07.md visit 2: V12.1, V5.1, V2.1, V7.1, V3.1, V6.1 |
| 2026-12-10 | 0.9.0 | R14: plain words for the human — no internal codes on cards, questions, messages and gate notes; a card decidable without opening documents, details in the attached artifact, no line limit; the supervisor retells workers' questions, findings and command output; plain notes before `design_ok` and `merge_ok`; the same in tracker comments (`sdlc-settings`, `supervisor`, `analyst`, `reviewer`, `review-loop`, `task.yaml`) | the human in triage of `improve/sdlc-9` (experience of the kit's runs); kit-reports/sdlc-0.8.0-2026-12-10.md F7.1–F7.5, F7.8, F2.1, F2.2, F5.1, F9.1–F9.3 |
| 2026-12-10 | 0.9.0 | R14: the design and the ledger begin with a few plain lines (the ledger with the pull request's link) | same; F7.6, F7.7, F4.1 |
| 2026-12-10 | 0.9.0 | R11: the LADO version taken from `kit.yaml`, not a stale number; one place for the rule on approving a gate with open questions | same; F0.1, F6.1 |

Plan of versions (R15), revisited after v1 works on Clens:
- **v1** (this blueprint): R1–R16, flow `task`.
- **v2**: ranking the tracker's backlog; a shared contract of status words between `sdlc` and tracker kits (R16); the QA hand-off (release) as its own flow; checking the
  change on a preview environment with e2e as part of the review; what v1's use shows.
- **Later, if needed**: from the reference's SDLC process — checking that the plan covers
  every acceptance criterion of the task; HTML reports at the gates.
