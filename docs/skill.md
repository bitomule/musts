# Musts Validation Skill

Drop this file into your agent's skill folder. Claude Code reads it from `.claude/skills/`; other agent runners have their own paths. Source: `docs/musts-design.md` §14 + `docs/PLAN.md` Phase 7.

---

## Purpose

Ensure repository-defined musts validation is **clean** before declaring a task done.

The single hard rule of musts:

> The task is not done until `musts validate` is empty.

## Protocol

1. **Run `musts validate`** at the start of every task that touches code and any time you are about to declare work complete.
2. Treat the returned task list as the validation todo list. `validate` emits **every** dirty task (no batching) and is idempotent — re-running it never invalidates the ids it just issued.
3. Close each task by kind:
   - **Deterministic** (`do:` is a plain command — `cargo/*`, `bazel/{build,test}`): run `musts run <task-id>`. musts executes the command, checks the real exit code, and records evidence for you — no re-running to satisfy the loop. A non-zero exit prints the last 6000 characters of the output (with the path of the full log) and records nothing. Re-running on files that have not changed returns that failure without executing anything; `--force` executes anyway. Fix and re-run.
     For a `bazel/test` task, Bazel's own test cache means a second `musts run` after a passing run does not execute the tests again; the output says how many came from the cache.
   - **Judgment** (`agent`, `mav`): perform the validation yourself and record evidence (step 7).
4. Do small judgment tasks yourself. If several are independent and each takes substantial work, use subagents in parallel — but **not** when the underlying tool is single-resource (simulators, local servers, build locks, shared databases). When in doubt, run sequentially.
5. If one task `satisfies` multiple checks, execute it **once**. Do not split.
6. **Do not invent evidence requirements.** Use the `evidence:` and `submit:` lines in the task report. Asset kinds and the `text` requirement are extension-defined.
7. **Record evidence** (judgment checks) with:

   ```bash
   musts evidence <task-id> --text "<one-line summary>" --asset <path>...
   ```

   The `<task-id>` comes from the report. `--asset` may repeat. Assets are validated **in place** and not copied anywhere; the committed `.musts/ledger/` is the record. Keep logs outside the workspace so edits don't perturb the scope hash.
8. If `musts run`/`musts evidence` exits non-zero, **read the error**:
   - Exit **1** = the command failed (`musts run`) or the extension rejected the evidence (missing kind, zero-byte file, failure markers in the log). Fix and re-run.
   - Exit **2 with "stale"** = files inside this task's scopes changed after the task was issued. Re-run `musts validate` and follow the fresh task list.
   - Exit **2 with "no longer applies"** = that task id isn't in the current report (its check is already green, or a fresh `validate` changed the set). Re-run `validate` and use the current ids.
9. **Re-run `musts validate`.** If new tasks appear, repeat the loop.
10. If `musts validate` reports clean, the work can be reported as complete.

## Hard rules

- **Do not silence the loop.** If a task feels redundant or already-satisfied, that's the extension's call, not yours: every task in the report is dirty per the ledger. Run it, submit evidence, or fix the underlying issue.
- **Snapshot assets outside the workspace** when you can, especially logs you produce while running the task. Writing them inside the workspace mutates the scope hash and can stale the task you're about to submit evidence for.
- **Run the validation loop after your last edit, before you commit.** Any change to any file in a scope — including a comment, whitespace, or a `.gitignore` rule that doesn't actually move files in or out — re-hashes that scope and invalidates the matching entry in `.musts/ledger/`. Order: **edit → validate → submit → commit**. "Submit → edit → commit" ships a ledger entry for a tree that no longer exists, so the check is pending in every clone and in CI.

## The committed ledger

`.musts/ledger/` is the portable record of what's been validated: one file per check, named after the check id, holding the `scope_hash` the check was last accepted for. Every accepted `musts evidence` replaces that check's file; `scope_hash` is a content-hash fingerprint of the files in the check's effective scope. The directory is **committed**, and it is the only thing `musts validate` reads when answering "is this check green?" — the same thing CI reads, so a clean local run on a committed tree is a clean CI run. Until you commit a new or changed entry, `validate` warns "recorded locally, not committed": CI cannot see it yet. A clone that pulls it inherits the team's validated state immediately — the agent only sees tasks for scopes its own changes invalidated. A repo still on the old `.musts/ledger.lock.yaml` is migrated automatically by the next `musts validate`; commit the result.

What this means for your workflow:

- **A scope's hash changes any time any file inside it changes.** Comments, doc tweaks, `.gitignore` edits, reordering imports — none of them change the underlying tool's behaviour, but all of them re-hash the scope and detach it from the check's recorded `scope_hash`. musts chooses conservative invalidation over guessing what's "semantic" vs "cosmetic"; it has no way to tell the difference. If you must edit late in the cycle, run the loop again before you commit.
- **A check is only invalidated by what it depends on.** Its own declaration (`uses`, `with`, `paths`, `exclude_paths`), the files in its effective scope, and the extension implementing its capability. Editing a *sibling* check in the same `MUSTS.yml`, adding a comment to the file, or registering an unrelated extension does **not** reopen it. Narrow `paths:` is therefore the main lever you control over how often a check comes back.
- **The ledger is a snapshot, not a history.** Each check has exactly one hash; a clone is green for a check only if its current scope hash matches it. Don't hand-edit the files.
- **Sub-workspaces (fixtures, demos, examples) often gitignore their own lock** so the canonical walkthrough starts with nothing validated. If you're working on one of those and `validate` keeps reporting pending tasks despite a clean run, check the project's `.gitignore` before assuming musts is broken.
- **Merges need no merge rule.** Branches that validate different checks touch different files and merge cleanly, on GitHub too. Branches that revalidate the *same* check conflict on that check's file, on purpose: take either side, run `musts validate`, and revalidate that check.
- **A merge whose result nobody validated reopens the checks covering it, and that is correct.** If `main` moved while your branch was open, the tree that lands carries both sets of edits and neither side ever checked that combination. The tree is genuinely new. To avoid paying for an expensive check twice, bring `main` into the branch and re-close the loop *before* merging, so the branch validates the tree that actually lands. Narrower `paths:` and nested manifests are the other lever: they keep unrelated churn from touching an expensive check's scope.

## Authoring a `MUSTS.yml`

Run `musts admin lint` after writing one. Everything below is a rule it enforces,
and every rule exists because a real manifest got it wrong and quietly cost
an agent's reasoning on every change for months.

When a finding is deliberate, silence that single rule for the file rather
than deleting the check or widening a glob to make lint quiet:

```yaml
# This check covers one directory level on purpose; the subtree
# belongs to the sibling check.
# musts-lint: allow glob-star-stops-at-slash
```

The suppression covers the whole manifest and only the named rule; take
several with `allow rule-a, rule-b`. It also clears the exit code for an
error-level rule, so an opted-out finding does not gate CI.

The single question to ask of each check: **does satisfying this need
judgment, or does it need a command run?** Only judgment belongs under
`uses: agent`.

- **"The command exited 0" is not judgment.** A fact like ``Run `bazelisk
  test //T:T` and confirm all tests pass (exit 0)`` forces an agent to run
  the command, read the output, and write prose about it — every time. Use a
  runnable capability (`bazel/test`, `cargo/*`) instead and `musts run
  <task-id>` executes it, checks the real exit code, and records the
  evidence for you. The agent never reads the log.
- **"If changes touch X…" is a `paths:` entry, not a fact.** Written as
  prose, every *unrelated* change pays an agent to read the condition,
  decide it does not apply, and submit evidence saying so. Written in
  `paths:`, the check does not fire at all. Same for "if changes are
  unrelated, this is trivially satisfied" — that sentence is the absence of
  a `paths:` filter, spelled out.
- **No `paths:` means every change in the manifest's folder.** For a runnable
  capability that is usually right. For `uses: agent` it means an agent
  re-reasons about the whole folder because someone fixed a typo in it.
- **Do not assert negatives about files that automation edits.** "`build_number`
  was not edited manually" is unsatisfiable in practice: release automation
  edits the watched file on every beta, which changes the scope hash, which
  reopens the check, which makes an agent write prose — forever. One repo's
  ledger carries 70 satisfactions of exactly this check, and it has never
  once gone red. If a rule is about *who* changed a file, enforce it in CI
  against the diff, not in the validation loop.
- **Prefer two disjoint sets of positive globs over exclusions.** "Views run
  the snapshot suite, non-views run the unit suite" is clearer, and stays
  correct, as two `paths:` lists that cannot both match than as one broad
  list with `exclude_paths:` carved out of it.

Use `musts admin stats` on an existing repo to find the checks worth rewriting: a
check with many reopens and zero reds is paying for validation work that has
never objected to anything.

### Glob semantics

`paths:` and `exclude_paths:` are matched against the path **relative to
the manifest's own folder**. A `MUSTS.yml` in `App/macOSUI/MainWindow/`
writes `MacOSMainView.swift` for the file beside it. Repeating the folder
(`App/macOSUI/MainWindow/MacOSMainView.swift`) matches nothing.

Beyond that they do **not** behave like `.gitignore` in every respect.
Surprises that have bitten real manifests:

| | Behaviour |
|---|---|
| Case | **Insensitive.** `*View.swift` also matches `RequestReview.swift` and `MeetingPreview.swift`. |
| `*` and `**` | **`*` stops at `/`, `**` descends.** `UI/*View.swift` matches `UI/HomeView.swift` and not `UI/Deep/FooView.swift`; write `UI/**/*View.swift` for the whole subtree. |
| Leading `!` | **Rejected at parse time.** `globset` treats `!` as a literal, so `!foo` would match nothing at all. Use `exclude_paths:` instead. |

A check whose `paths:` match nothing cannot fire, and `validate` lists it
under **Ignored checks** with the reason. It is never dropped in silence —
that is how one repo's check went 89 days without running once.

`musts admin lint` reports each of these against the files actually in your tree,
naming the ones that match only because of the surprise — so you never have
to reason about it from the pattern alone.

## Capabilities at a glance

- **`agent`** is built into the musts binary. Manifests using `uses: agent` need no installed extension; the task tells you which facts to verify and asks for a text summary plus whatever assets you captured.
- **Any third-party `uses: ...`** is installed as an extension under `<workspace>/.musts/extensions/<name>/`. They can be Rust binaries, bash scripts, Python — anything that speaks the JSON protocol.

## Quick reference

```bash
# What does musts want from me right now?
musts validate

# Submit evidence for one task.
musts evidence bazel-build-login \
  --text "bazel build //App/Login:Login succeeded" \
  --asset /tmp/login-build.log

# Submit evidence with multiple assets.
musts evidence mav-login-flow \
  --text "Validated valid + invalid email flows" \
  --asset /tmp/login-success.png \
  --asset /tmp/login-run.mp4 \
  --asset /tmp/mav-report.json

# Confirm everything closed.
musts validate
```

## What the report looks like

```text
Musts validation pending: 2 tasks.

1. bazel-build-login
   do: Run `bazel build //App/Login:Login`.
   run: musts run bazel-build-login

2. mav-expect-app-login
   do: Validate MAV expectations for App/Login …
   evidence: screenshot + video + mav-report
   submit: musts evidence mav-expect-app-login --text "..." --asset <screenshot> …

Run runnable checks with `musts run <task-id>`; record judgment checks with `musts evidence`. Then rerun `musts validate` until clean.
```

Deterministic checks (`cargo/*`, `bazel/{build,test}`) show a `run:` line — `musts run` executes them and records evidence for you. Judgment checks (`agent`, `mav`) show `evidence:` + `submit:`.

When clean:

```text
Musts validation clean.
```

## When you should NOT use this skill

- Tasks that don't touch a musts-validated repo (`.musts/` absent, no `MUSTS.yml`).
- Refactors that have already shipped — musts ratchets evidence forward, it doesn't re-validate the past.
- One-off scripts that bypass the agent loop entirely.

If `musts validate` exits 0 with "No MUSTS.yml files found.", the workspace isn't validated by musts and the loop doesn't apply.
