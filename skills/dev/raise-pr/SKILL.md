---
name: raise-pr
description: >
  Push the current feature branch and raise a GitHub pull request with a
  conventional-commit style title and a structured body, after verifying the
  branch actually has committed work to raise. Use this skill whenever the
  user asks to "raise a PR", "open a pull request", "create a PR", "push and
  PR", "get this reviewed", or wants the current branch turned into a pull
  request. This is the last step of the delivery flow — after create-branch
  and one or more create-commit commits — and hands off to address-pr-comments
  once reviews arrive.
---

# Raise PR

Turn a finished feature branch into a pull request reviewers can act on. The
PR is the branch's public face: the title feeds changelogs and merge commits,
the body is what a reviewer (human or bot) reads before the diff, and a PR
raised from the wrong branch state wastes everyone's pass.

**User-initiated only.** Run this skill when the user explicitly asked for a
PR or confirmed a suggestion to raise one. Other skills point here as the
natural next step — that's a suggestion for the *user* to answer, never a
license to chain into raising autonomously. Publishing a branch is the
user's decision, not a workflow side effect.

## 1. Verify there is something to raise

Run the checks; each failure has a specific remedy, not a workaround:

- **On a feature branch, not the base.** `git rev-parse --abbrev-ref HEAD`
  must not equal the base resolved in the next two checks — nor `main`,
  `master`, `develop`, or a `release/*` branch. If it does, the branch step
  was skipped; use **create-branch** first and move the work over.
- **An existing PR for this branch?** `gh pr view --json state,baseRefName,headRefOid,headRefName,headRepositoryOwner,number`,
  before any commit count. It picks the branch's open PR over a merged or
  closed one, except on a branch that tracks `refs/pull/<n>/head` (a fork's
  PR checked out with `gh pr checkout`), which binds it to PR `n` whatever
  its state: a merged or closed result is final only when
  `gh pr list --state open --head <headRefName> --limit 100 --json
  number,headRepositoryOwner` lists no PR under the same
  `headRepositoryOwner` — a result as long as its limit is incomplete and
  is re-run with a higher one before that is concluded; one it lists there
  is this branch's and is the one to read, by number; one from another fork
  is not. An open one
  makes this a push-and-update, not a
  new PR, and its `baseRefName` **is** the `<base>` for every later step,
  overriding whatever the caller named or the next check would derive (a
  stacked PR targets its stack parent, and a PR into a release branch can
  have every commit already on the default branch; counting or reviewing
  against the wrong base gates a different diff than the PR shows). A merged
  or closed one means the branch is dead: stop and move the commits to a
  fresh branch with the moving steps of **create-commit**'s freshness check
  (stash, cut from the PR's `baseRefName`, guard and settle the range,
  cherry-pick, check against merge-tree, pop) — there is nothing to commit first, an empty range means
  nothing to move and nothing to raise, and the checks then continue on the
  fresh branch. `gh pr view`
  erroring with "no pull requests found" means a new PR — proceed.
- **Commits ahead of the base.** With no existing PR, `<base>` is the name
  the caller or user gives explicitly (stacked/chained PRs target the
  previous branch in the stack, not the repo base), otherwise the one
  determined here (`gh repo view --json defaultBranchRef -q
  .defaultBranchRef.name`, or `develop` where that's the repo's convention —
  check where recent PRs merge with `gh pr list --limit 20 --json
  baseRefName`). **However `<base>` was resolved** — an open PR's
  `baseRefName` included — refresh it with `git fetch origin <base>` (the
  local tracking ref is only as fresh as the last fetch — a named base can
  be just as stale) and check `git log --oneline origin/<base>..HEAD`. No
  commits → nothing to raise; uncommitted work goes through
  **create-commit** first.
- **Clean working tree.** Uncommitted or untracked changes at PR time are
  either forgotten work (commit them) or unrelated clutter (leave behind,
  but tell the user they exist). Never let them decide silently.

## 2. Bring the documentation along

Run the **update-documentation** skill in branch-scoped mode against the
`<base>` resolved in step 1 (its freshly fetched `origin/<base>` ref) —
documentation claims invalidated by this branch must be fixed before the
review gate, whether this run raises a new PR or updates an existing one.
If it changes anything, commit the updates with **create-commit** so the
review in step 3 covers them. Anything it flags
but doesn't fix (declined restructure or deletion proposals, unreachable
external docs, missing files it defers to create-documentation) goes into
the PR body's Notes
section in step 4. When the project has no documentation, the skill reports
that and this step is a no-op — scaffolding docs is never part of raising a
PR.

## 3. Review before raising

Run the **local-pr-review** skill over the branch's full diff and address its
findings before pushing — the PR gate. Tell it explicitly to review against
the `<base>` resolved in step 1 rather than letting it derive its own: the
review must cover the same diff the PR will present, or the gate is checking
a different door. If a review fix changes paths or behaviour the docs
reference, repeat step 2 once before re-running the review. If addressing
findings adds commits, re-run the review — up to two more times. If findings
persist after that, present the remaining ones to the user and stop: on
their explicit go-ahead, continue to step 4; on a no, an unclear answer, or
no answer (non-interactive), do not push or raise — report the open findings
and leave the branch as it is. Skip the review only if the user explicitly
wants a draft PR for early feedback; mark it as a draft (`--draft`) in that
case.

## 4. Push and raise

1. Push. A new PR: `git push -u origin <branch>`. An existing PR: push the
   local HEAD to the PR's own head branch, `git push <remote>
   HEAD:refs/heads/<headRefName>` — the local name can differ from
   `headRefName` (`gh pr checkout -b`), which a plain push of `<branch>`
   would miss, and `-u` is not wanted. `<remote>` is where that head lives:
   a branch whose `git config branch.<branch>.merge` is `refs/pull/<n>/head`
   got that ref from `gh pr checkout` because the PR allowed no maintainer
   pushes at checkout, so where it can be pushed is unknown — stop and tell
   the user, naming the fork (`gh pr view --json
   headRepositoryOwner,headRepository -q '.headRepositoryOwner.login + "/"
   + .headRepository.name'`) and the push that would update it, pushing
   nowhere; otherwise the branch's
   `git config branch.<branch>.remote` (a name or URL, which `gh pr
   checkout` set to the fork for a fork PR), and `origin` when none is set
   for a PR from this repository — a fork PR with none set is a stop as
   well. A refusal from the remote is reported, not worked around with
   another one.
2. **Title** — conventional-commit style, matching the branch's dominant
   change: `feat(dev): add execute-plan skill`. A single-commit branch reuses
   that commit's subject; a multi-commit branch gets a subject describing the
   aggregate, not a list.
3. **Body** — structured and skimmable. For a new PR only (step 1 found no
   existing one), write it into `gh pr create` via a heredoc (inline `--body`
   strings mangle quoting):

   ```bash
   gh pr create --base <base> --title "<type>(<scope>): <subject>" --body "$(cat <<'EOF'
   ## Summary
   - What changed and why, a bullet per meaningful change — written from the
     diff, not from memory.

   ## Notes
   - Anything a reviewer needs that the diff doesn't say: decisions taken,
     alternatives rejected, follow-ups deliberately deferred.

   Closes <TICKET-ID>   # only when the branch carries one — omit otherwise

   🤖 Generated with [Claude Code](https://claude.com/claude-code)
   EOF
   )"
   ```

   Reference the ticket (`Closes <TICKET-ID>`, per house style) only when the
   branch name carries one — for JIRA IDs the keyword is a reading
   convention, not GitHub auto-close. Keep the agent attribution footer —
   agent-raised PRs stay identifiable.

   For an **existing PR**, the push updates it and the body is edited, not
   rewritten: read the current body (`gh pr view --json body -q .body` into
   a file), append this run's deferred items — step 2's documentation
   leftovers, anything new a reviewer needs — under its `## Notes` heading
   (add the heading above the attribution footer when it is missing), each
   only when the body does not already carry it: the leftovers come back on
   every later raise for as long as they stand, and a repeated
   push-and-update must not list them twice. Keep everything else as it was,
   and write it back with `gh pr edit --body-file <file>`. Nothing new to
   add → leave the body alone.
4. Report the PR URL back to the user.

## 5. Hand off

Review bots (CodeRabbit, Bugbot) post their findings on the new PR within
minutes. When they do — or when human reviews land — the
**address-pr-comments** skill owns the load → triage → resolve loop.
