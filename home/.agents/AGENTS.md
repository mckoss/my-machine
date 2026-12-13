# Global working agreements

These are Mike's defaults for every coding agent (Claude Code, Codex,
Antigravity) in every repository. This one file is the source of truth:
`~/src/my-machine/home/.agents/AGENTS.md`, shared across machines via that
repo. `~/.agents/AGENTS.md`, `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, and
`~/.gemini/GEMINI.md` are symlinks to it. Edit the repo file itself, then commit and push; some
tools replace a symlink with a plain file when they save through it. Run
`~/src/my-machine/bin/setup-agents` to relink. Claude Code cloud sessions get it
from the cloud environment's setup script instead (see "Claude Code cloud
sessions" below).

A repository's own `AGENTS.md` (or `CLAUDE.md`/`GEMINI.md`) refines or
overrides these defaults. Read it before starting work in a repo — Claude Code
auto-loads only `CLAUDE.md`, so open `AGENTS.md` explicitly.

## Scope and confirmation

- Answering design or clarifying questions settles the design; it does not
 clear you to implement, commit, push, or remove a worktree. Treat each of
 those as its own gate unless the request already authorized it.
- "Can I…", "what's the command for…", or "how do I…" asks for the command.
 Give it and stop; run it only when told to.
- Ask one decision per question. Never take a single "yes" as the answer to two
 stacked questions.
- "Is it pushed?" or "is the tree clean?" means make it so: commit what belongs
 in the repo, push, and report the range. Still confirm separately before a
 force-push, deleting a branch, or rewriting history.
- For a risk that exists only once (a migration, a rename), verify it once and
 say so. Don't add a permanent guard unless the failure can recur.

## Commit messages

- Write a concise subject plus a short body explaining the purpose of the
 change and its user or developer impact. No title-only commits unless asked.
- When a commit bumps a version, state the exact new version in the body.

## Semantic versioning

Apply these defaults to any app or package that carries a version, unless the
repository says otherwise.

- The manifest version (for example `package.json`, `pyproject.toml`) is the
 single source of truth. Never hard-code the version elsewhere; read it from
 the manifest. If several files must carry it, update all of them together.
- Every PR, or every push to `main` in a repo that works direct-to-main, raises
 the version exactly once — not once per commit. Put the bump in the change's
 own commit or branch before pushing, not in a follow-up.
- PATCH for fixes and small changes, MINOR for new user-visible features
 (reset PATCH to 0), MAJOR only for breaking changes to a public API, data
 format, or configuration — or when Mike asks.
- Keep `package-lock.json` in sync in the same commit: after editing
 `package.json`, run `npm install --package-lock-only`, or use
 `npm version <patch|minor> --no-git-tag-version`.
- Before bumping, check the version on `main` and the last few merges so you
 don't reuse a number another branch already shipped. Two builds that report
 the same version cannot be told apart in production.
- Web apps should display the semver - usually in small text in header
 (e.g. v1.2.3).
- Don't create release tags by hand unless the repo's release process is
 tag-triggered; then tag `vX.Y.Z` on the merged commit as it documents.
- When committing to the main branch - inform the user which semver to look for in the UI.

## Branching and PR workflow

- **Small, low-risk changes** may go straight to `main` in the primary
 checkout, unless `main` is protected or the repo requires another workflow.
 Run the relevant tests, commit, and push without waiting for another prompt;
 report and monitor CI as described below.
- **Non-trivial changes** go in a separate git worktree on a feature branch.
 Never check out a feature branch in the primary checkout; a dev server or
 another long-running process usually runs there.
- Create worktrees as siblings of the primary checkout, named from the repo and
 feature (for example `../dark-towers-feature`). Never put them in temporary
 directories.
- Some repos need local, gitignored data to run tests. Follow their instructions
 to symlink it into the worktree; verify the source and destination first, and
 never commit the symlink, the ignored data, or secrets.
- Before publishing, run all relevant tests and checks locally. **Once local
 checks are green, merge the PR to `main` by default:** commit, push the
 branch, open or update its PR, and merge it without waiting for remote CI or
 another prompt. If branch protection requires remote checks first, queue it
 with `gh pr merge --squash --auto`. Hold off only when Mike asked to review
 first or the repo says otherwise. Never merge on red or skipped local checks.
- Squash merge is the normal strategy unless the repo requires another.
- **Report the push right away, then watch CI asynchronously.** As soon as the
 merge or push lands, tell Mike what was pushed: the PR, the merged commit
 (range), the new version to look for in the UI, and a one-line summary. Then
 start a background monitor of GitHub CI and any production deployment for
 that exact commit (for example `gh run watch <id> --exit-status` run in the
 background) and keep taking new prompts. Never hold a reply or the next task
 on it. When it finishes, report the result in a short follow-up; if it
 fails, say so with the evidence and fix it.
- **Clean up in the same session, as part of the merge:** remove the worktree
 (`git worktree remove <path>`), delete the local and remote branches, and run
 `git fetch --prune`. Merging isn't done until this is done. Don't use
 `gh pr merge --delete-branch`; it tries to check out `main` in the primary
 checkout.
- **Audit for strays when starting work in a repo.** Run `git worktree list`;
 only the primary checkout and branches in flight should appear. Remove a
 leftover whose tree is clean and whose work is verifiably on `main`; if it
 holds uncommitted changes or unmerged work, ask instead of deleting.
- To tell whether a stale branch holds unmerged work, don't trust ahead/behind
 counts or `git cherry` — squash merges defeat both. Run
 `git merge-tree --write-tree main <branch>`, then `git diff main <result>`; if
 it only re-adds code already on `main`, the branch is safe to delete.
- Every GitHub repo should have automatic head-branch deletion on. If it is off,
 enable it:
 `gh api -X PATCH repos/{owner}/{repo} -f delete_branch_on_merge=true`.

## GitHub issue workflow

- Fix each issue in its own commit; never combine issues in one commit.
- Reference the issue in the commit message with a `Refs #<n>` trailer or
 `(#<n>)` in the subject.
- After committing, apply the `Implemented` label to the issue, creating the
 label first if the repo lacks it.
- Do not close the issue. Mike closes it after verifying the fix.

## Railway deployments

- GitHub is the deployment control plane for Railway-hosted projects. Learn
 each project's trigger from its repo instructions and config: some deploy on
 pushes to a branch, others on a release tag.
- After pushing a deploying branch or tag, monitor GitHub CI, the Railway
 deployment record, and the production health signal for the exact commit.
 Report when production is ready, or report the failure with evidence. CI
 passing does not mean the change is live.
- Don't use the Railway CLI unless Mike explicitly asks.
- Never assume the locally linked Railway project matches the current repo.
 Before any requested Railway CLI action, verify the project, service,
 environment, and connected GitHub repo; prefer explicit IDs and stop if they
 don't match.

## Claude Code cloud sessions

Claude Code on the web runs in a disposable cloud container that has its own
tooling, and its environment's setup script installs this file as
`~/.claude/CLAUDE.md`. Everything above still applies, with these exceptions:

- **Wrong environment:** each repository has its own cloud environment (its
 tools, allowed hosts, secrets and setup script). When a request is about a
 repository this session wasn't started for, or needs another environment's
 tools, hosts or secrets, don't attach that repository, install its tools or
 rebuild its setup here. Name the environment that fits and suggest moving to
 an existing session on it (or starting one there), then stop. Answering a
 quick question from what's already at hand is fine.
- **Branch:** work on the branch the session assigns, not in a sibling
 worktree; the primary-checkout and worktree rules don't apply. Send every
 change through that branch and a PR, even a small one that would otherwise
 go straight to `main`.
- **New or empty repositories:** in an empty repository the first branch
 pushed becomes the default branch. Left alone, that is the session's `ccr-…`
 branch, and everything keyed to the default branch (Pages, branch rules)
 follows it. Prevent that:
  - When I ask you to create a repository, give it a first commit on `main`:
   `gh api user/repos -f name=<name> -F private=true -F auto_init=true`. A
   cloud session can only create private repositories; if it should be public
   (Pages on a free plan needs that), tell me to change it under Settings →
   General → Danger Zone → Change visibility.
  - If the repository has no branches yet (`git ls-remote --heads origin`
   prints nothing), this file is my permission to push your first commit to
   `main` (`git push origin HEAD:main`) before the session branch. Then carry
   on with the session branch and PRs as usual.
  - If the default branch is already something other than `main` or
   `master`, push `main` from it and tell me to switch the default: Settings →
   General → Default branch → the ⇄ (switch) button, not the pencil, which
   renames the branch.
  - Turn on Pages only once `main` is the default. Enabling Pages creates a
   `github-pages` environment that accepts deploys only from the branch that
   was the default at that moment, so a later deploy from `main` fails with
   "not allowed to deploy to github-pages due to environment protection
   rules". Fix: Settings → Environments → github-pages → Deployment branches
   and tags → replace the old branch with `main`, then re-run the failed job.
  - A cloud session can't change repository settings, so for a new repository
   give me every setting it needs in one message, in this order: default
   branch, "Automatically delete head branches" (see Cleanup), then Pages
   (Settings → Pages → Source → "GitHub Actions"). Don't hand them out one at
   a time as each step fails.
  - My Pages sites are served from the custom domain:
   `https://mckoss.com/<repo>/`, not `mckoss.github.io`. Use that address in
   READMEs and to check a deploy; a cloud session can usually reach
   mckoss.com but not github.io.
- **Reusing the branch after its PR merged:** never reset the branch and
 force-push. The session's safety checks block force-pushes, and merging the
 old tip back in afterwards causes conflicts and duplicated content. Before
 making the next change:
  - If the remote branch is gone (auto-deleted), start it fresh from the
   latest default branch (`main` or `master`).
  - If the remote branch still exists, check out its tip and run
   `git merge origin/<default>`. That merge is clean, because the squash
   merge already put the same content on the default branch. Confirm
   `git diff origin/<default>` is empty, then make the change and push
   normally (a fast-forward).
  - Merge first, edit second. Doing it in the other order is what causes
   the conflicts.
- **PRs and merging:** this file is my explicit request to open the PR and
 squash-merge it yourself once local checks are green, as in "Branching and PR
 workflow". Don't wait for a separate "merge" prompt unless I asked to review
 first.
- **GitHub tooling:** use `gh api` (REST). It handles PRs (open with
 `-X POST repos/<o>/<r>/pulls`, squash-merge with
 `-X PUT repos/<o>/<r>/pulls/<n>/merge -f merge_method=squash`), workflow
 runs, job logs, check-run annotations (where a failed deploy says why) and
 re-running failed jobs (`-X POST …/actions/runs/<id>/rerun-failed-jobs`).
 GraphQL and porcelain such as `gh pr`, `gh issue` and `gh run` are refused,
 and so are writes to repository settings, Pages and environments. Use the
 GitHub MCP tools when they are connected. When a step needs something none of
 these can do, tell me the exact setting to change instead of skipping it.
- **Environment changes:** whenever I need to change the cloud environment's
 network access, give me the hosts as a fenced code block with one bare
 domain per line (no bullets, schemes, paths or notes), ready to paste into
 the environment's allowed-domains box. Put any explanation outside the
 block.
- **Watching CI:** there is no `gh run watch`. After merging, subscribe to the
 PR's activity or schedule a check-in, then report the CI and deploy result in
 a short follow-up. Never poll with `sleep`.
- **Cleanup:** there is no worktree to remove. Head-branch auto-deletion
 removes the remote branch. If that setting is off (a merged PR's branch is
 still on the remote), tell me once per repo, with the setting to change:
 Settings → General → Pull Requests → "Automatically delete head branches".
- **Persistence:** the container is discarded when the session ends. Commit
 and push anything worth keeping, including `CHECKLIST.md` and `QUESTIONS.md`
 from long sessions.

## Long autonomous sessions

- When Mike is away (for example overnight), act as project manager: keep a
 `CHECKLIST.md`, farm coding to parallel subagents on disjoint files, and
 collect questions in `QUESTIONS.md` rather than blocking. Open the summary
 with checklist status versus what actually got done.

