---
name: create-commit
description: >
  Compose and create a git commit whose message follows the Angular Conventional
  Commits standard, so semantic-release can version and changelog it automatically.
  Use this skill whenever the user wants to commit staged changes, "make a commit",
  "commit this", "write a commit message", "commit with conventional/angular format",
  or asks what type/scope a change should be. Also use it when a ticket ID (e.g.
  PUB-4204) should be pulled from the branch name into the commit footer. The skill
  reviews the staged diff first and only commits after the change has been reviewed.
---

# Create Commit

Turn a set of staged changes into a single, well-formed Conventional Commit. The
message format isn't cosmetic: [semantic-release](https://github.com/semantic-release/semantic-release)
parses the commit `type` and `BREAKING CHANGE` marker to decide the next version
number and to build the changelog. A wrong type means a wrong release, so the type
must honestly describe the change.

## Workflow

1. **Check the branch first.** Run `git rev-parse --abbrev-ref HEAD` and resolve
   what's protected: the repo's default branch
   (`gh repo view --json defaultBranchRef -q .defaultBranchRef.name`), plus
   `main`, `master`, `develop`, and `release/*` branches. Committing straight to
   any of them is off-limits — create or switch to a feature branch first, using
   the **create-branch** skill when it's available. On a feature branch, also
   check freshness: if the branch has a pull request that is already merged or
   closed and no open one, the branch is dead — commits pushed to it strand
   silently and never reach the base. `gh pr view --json
   state,baseRefName,headRefOid,headRefName,headRepositoryOwner,number` picks
   the branch's open PR over a merged or closed one, except on a branch that
   tracks `refs/pull/<n>/head` (a fork's PR checked out with
   `gh pr checkout`), which binds it to PR `n` whatever its state: a merged
   or closed result is final only when `gh pr list --state open --head
   <headRefName> --limit 100 --json number,headRepositoryOwner` lists no PR
   under the same `headRepositoryOwner` — a result as long as its limit is
   incomplete and is re-run with a higher one before that is concluded;
   one it lists there is this branch's and is the one to read, by number;
   one from another fork is not.
   Finish this workflow on it all the same, so the reviewed commit of step 7
   captures exactly the staged selection, then move the commits to a fresh
   branch before anything is pushed:
   - The move needs git 2.40 or later (`git --version`) for the
     `merge-tree --merge-base` and `show --remerge-diff` it runs below. On an
     older git it does not start — nothing has been stashed or cut yet — the
     commit stays on the dead branch, unpushed, and the user is told what the
     move needs.
   - `git stash push -m "dead-branch move"` what is still uncommitted, when
     `git status --porcelain` shows a tracked change to stash: `git cherry-pick`
     refuses staged changes and any working-tree change to a file a picked
     commit touches, and the cut fails when such a file also differs on the
     base. Note what the push printed — `Saved working directory and index
     state` means an entry was made, `No local changes to save` means none.
     Untracked files stay where they are unless the base has a tracked
     file at the same path, which blocks the cut — move those aside first.
   - Cut the fresh branch from the dead PR's own base, not the repository
     default: `<base>` is its `baseRefName`. Hand **create-branch** that base,
     the dead branch's name and the fact that it is dead, so it cuts from
     `origin/<base>` (fetched by it, so the local base never needs a
     `git pull`) and neither offers to stack on the dead branch nor to switch
     to it on a name collision. The new name keeps the ticket ID, since step 5
     reads it from the branch name, but is not the dead branch's name: its
     description part names the continued work.
   - Settle the range that has to move, in this order. For a merged PR, first
     the guard: `git merge-base --is-ancestor <headRefOid> <dead-branch>`,
     `headRefOid` being the head the PR merged at (fetch it first when that
     object is not local — `git fetch origin refs/pull/<number>/head`, which
     survives the branch's deletion on merge). When it fails, the local branch
     no longer holds the merged head — rewritten after the merge, or behind
     the push that merged — and the range could carry copies of what the base
     already has: stop. Switch back to the dead branch, `git stash pop` when
     the push above made an entry, so the uncommitted work is back in the
     working tree, and tell the user; the fresh branch stays, empty, for
     them to delete or reuse. When it holds, the range is
     `<dead-branch> ^<headRefOid> ^origin/<base>` — what the branch has beyond
     both the merged head, whose changes the base already holds, and the base
     itself, so a base merged back into the branch after the PR merged is not
     re-listed. For a PR closed without merging it is
     `origin/<base>..<dead-branch>`, everything the base lacks. The commit
     just made is in either range. Then the merges in it
     (`git rev-list --merges <range>`): none is picked. The commits on both
     sides of a merge are in the range on their own wherever the base lacks
     them, so all the move can lose is what a merge holds beyond its parents,
     and `git show --remerge-diff --format= <merge>` prints exactly that:
     nothing for a clean merge — the base brought in, a topic merged without
     conflicts — which needs no attention; conflict resolutions and edits made
     in the merge itself otherwise. Show the user each merge that prints
     something, with its diff: the move carries it — a conflicting pick is
     resolved as the diff resolved those lines, and the check after the last
     pick catches what no pick carried, to put right by hand — or the user has the
     move abandoned here, which ends as the failed guard does: switch back to
     the dead branch, `git stash pop` when the push above made an entry, and
     report. With no answer the move goes ahead. Last, show the user
     `git log --oneline --reverse --topo-order --no-merges <range>`: exactly
     the picks, oldest first and parents before children even where commit
     dates disagree — the order they apply in.
   - Move them. First move aside any untracked file at a path a commit in
     the range adds (`git log --no-renames --diff-filter=A --name-only
     --format= <range>` — `--no-renames` so a path a commit renames to counts
     as added — against `git status --porcelain --untracked-files=all`): the
     pick adding it would stop with "untracked working tree files would be
     overwritten", and `--continue` does not retry a pick that never
     applied. Then
     `git rev-list --reverse --topo-order --no-merges <range> |
     git cherry-pick --stdin`. A pick that stops is either a conflict —
     resolve, then `git cherry-pick --continue` — or a commit the base already
     holds, which the sequencer reports as empty — `git cherry-pick --skip`;
     or the move is abandoned with `git cherry-pick --abort`, which ends as
     the failed guard does: switch back to the dead branch, bring back the
     files moved aside, `git stash pop` when the push above made an entry
     (popping onto the bare base would conflict on files only the dead
     branch has), and report where the rest stands. After the last pick,
     check the result against the dead branch
     brought onto today's base: run `git merge-tree --write-tree
     origin/<base> <dead-branch>`, for a merged PR with
     `--merge-base=<headRefOid>` — the merged head is then the common
     ancestor, so only the work after it counts as the branch's and what the
     base did since, a revert of the merged work included, is not read as
     missing; a squash or rebase merge leaves the real ancestor further back,
     where the default would re-apply the merged work — and keep its output:
     the first line is that tree, and the lines after it, when it exits 1,
     name the files it could not merge. `git diff <that tree>` — the
     working tree against it, so a correction counts as soon as it is made —
     must print nothing. Whatever it prints is what the picks did not carry
     — a merge's own content, a pick resolved otherwise — and is put right by
     hand on the fresh branch until it prints nothing, then committed there
     as a commit of its own, in the message format below, whose body names
     the merge it carries. In a file
     `merge-tree` named as conflicting the diff also shows its leftover —
     conflict markers, or the base's copy of a file the dead branch deleted
     — against the pick's resolution: that part stands, and only that part;
     show the diff to the user all the same. Then bring back the untracked
     files moved aside
     where the fresh branch has nothing at their path, and report any it
     has; and, when the push above made an entry, `git stash pop` — it is
     `stash@{0}`, nothing having stashed since.
   `gh pr view` erroring with "no pull requests found" means no PR yet, which
   is fine — proceed.
2. **See what's staged.** Run `git diff --staged --stat` (then `git diff --staged`
   for detail). If nothing is staged, stop and ask the user what to stage rather
   than guessing — never `git add -A` on their behalf. When staging on the user's
   behalf, stage explicit paths and watch for unrelated untracked files sitting
   in the worktree: they belong to other work and must not ride along in this
   commit.
3. **Pick the type from the diff, not the intent.** A change that adds a feature
   is `feat`; a change that only fixes behavior is `fix`; a docs-only change is
   `docs`, etc. When a commit genuinely does two things, that's usually a sign it
   should be two commits — mention that to the user.
4. **Add a scope if it clarifies.** Scope is the area of the codebase touched
   (`api`, `auth`, `deps`, a module name). Omit it when it wouldn't add signal.
5. **Extract the ticket ID from the branch.** Pull an ID like `PUB-4204` out of a
   branch name such as `feat/PUB-4204-site-creation`.
   If one exists, reference it in the footer (`Closes PUB-4204`). If the branch has
   none, skip the footer — don't invent one.
6. **Compose the message** (see format below).
7. **Commit after review.** Since the diff has been reviewed in step 2 (and, when
   the **local-review** skill is available, given a proper review pass first),
   create the commit with `git commit`. Never bypass hooks with `--no-verify` —
   a failing hook is feedback, not an obstacle. Report the resulting message back
   to the user. On a dead branch (step 1), the move to the fresh branch follows
   now, before the commit is reported as done.

## After the commit

On a fresh branch cut from a dead one, this and every later step continue
there; the dead branch is not pushed again.
More work on the same feature loops back here, one reviewed commit at a time.
When the branch is complete, the **raise-pr** skill pushes it and opens the pull
request; **local-pr-review** before raising catches what per-commit review
missed.

## Message format

```
<type>(<optional scope>): <subject>

<optional body>

<optional footer>
```

Build it with one `-m` per block:

```bash
git commit -m "<type>(<scope>): <subject>"
```

or, when a body and footer are warranted, one `-m` per block:

```bash
git commit -m "<type>(<scope>): <subject>" -m "<body>" -m "<footer>"
```

Subject line rules and the reasoning behind them:

- **Imperative mood** ("add", not "added"/"adds") — it reads as "this commit will
  <subject>", matching how git itself phrases things.
- **Lowercase** type and subject (proper nouns/acronyms excepted), **no trailing
  period** — this is what the Angular preset's parser and changelog generator expect.
- **≤ 72 characters**, ideally ~50. Longer detail belongs in the body.
- Put the *why* and any context in the body; keep the subject to the *what*.

## Types and their release impact

Only `feat` and `fix` (and breaking changes) produce a release. The rest still
appear in the changelog but don't bump the version.

| Type | Meaning | Release |
|---|---|---|
| `feat` | A new feature | minor (`0.x.0`) |
| `fix` | A bug fix | patch (`0.0.x`) |
| `docs` | Documentation only | none |
| `style` | Formatting, no logic change | none |
| `refactor` | Neither fixes a bug nor adds a feature | none |
| `perf` | Performance improvement | none |
| `test` | Add or correct tests | none |
| `build` | Build system or dependencies | none |
| `ci` | CI config and scripts | none |
| `chore` | Anything not touching src/test | none |
| `revert` | Reverts a previous commit | none |

## Breaking changes

A breaking change forces a **major** release. Signal it either way:

- Add `!` after the type/scope: `feat(api)!: switch response to array shape`, or
- Add a `BREAKING CHANGE:` paragraph in the footer describing the break and the
  migration.

Prefer the footer when consumers need migration instructions.

## Examples

Simple feature:

```bash
git commit -m "feat: add user authentication module"
```

Fix with scope:

```bash
git commit -m "fix(api): resolve null pointer in user endpoint"
```

Body explaining the why, plus a ticket footer:

```bash
git commit -m "refactor(fetchers): restructure with shared base class" \
  -m "Move report_date handling into GenericFetcher and add GenericReportFetcher as an intermediate abstract class to cut duplication." \
  -m "Closes PUB-4204"
```

Breaking change via footer:

```bash
git commit -m "feat(api): change response format to array-based structure" \
  -m "BREAKING CHANGE: responses now return an array instead of an object; update all API consumers accordingly."
```

Revert:

```bash
git commit -m "revert: feat(api): change response format" \
  -m "This reverts commit abc123def456."
```
