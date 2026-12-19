# Getting started with Legate

This is a getting-started guide for a beta tester who has the Legate desktop
app and a GitHub.com account, and has not seen this repository's source.

## What Legate is

Legate turns a GitHub issue into a reviewed pull request. You give it an
issue; a coder agent builds the change in its own isolated git worktree,
pushes a branch, and opens a pull request; a reviewer agent reads the diff
and records findings; and a merge rail re-reads GitHub at the moment of
landing and refuses to merge anything it does not like.

Agents run **as you**, on your own Mac, with your own files — nothing
sandboxes them. Model use is billed to your own Claude and/or ChatGPT plans.
Legate has no server: there is nothing running anywhere but this app, and
your Mac's shell, on your Mac.

Merge authorization is re-verified from GitHub itself at the moment you land
a pull request. Nothing you type into a chat, an issue, or a PR comment can
authorize a merge on its own — the rail reads GitHub fresh every time.

## Requirements

- **macOS on Apple Silicon.** The released build is `aarch64-apple-darwin`
  only.
- **Claude Code**, installed and signed in. It is required: the coder role
  and chat run on it, and there is no substitute for either today.
- **Codex is optional.** The reviewer role ships defaulting to Codex, so
  installing it covers review with no setup beyond signing in. If you would
  rather not install Codex at all, open Settings and change the reviewer's
  provider to Claude Code — reviews then run on your Claude Code login
  instead, with no Codex install needed.
- The app looks for the harness CLIs the way a terminal would, plus a bit
  more. A pin you set wins: `LEGATE_CLAUDE_BIN` / `LEGATE_CODEX_BIN`, then
  `LEGATE_CLAUDE_BINARY` / `LEGATE_CODEX_BINARY` (chat reads only the
  `_BINARY` pins). Otherwise it checks your `PATH`, then common install
  locations: `~/.claude/local`, `~/.local/bin`, `/opt/homebrew/bin`,
  `/usr/local/bin` and nvm. This matters because an app launched from
  Finder does not inherit your shell's `PATH`. If the CLI is not found
  there, installing it in one of those places (for example via Homebrew) is
  enough; you do not need to launch Legate from a terminal. The app bundle
  carries Legate's `legate` command-line tool too (see Install and set up
  below for the supported way to put it on your `PATH`); once it is there,
  `legate doctor` shows which binary each role uses.
- **git.** Legate invokes it by its full path, `/usr/bin/git`, for repository
  and setup operations, and by the bare name `git` resolved from your `PATH`
  for worktree operations during a mission — neither of these is the
  wider search described above for the harness CLIs. If your only `git` is
  not on `PATH` and not at `/usr/bin/git`, install it where one of those two
  expects it (Apple's Command Line Tools put it at `/usr/bin/git`).
- **The GitHub CLI, `gh`.** Every GitHub call Legate makes goes through it.
  It is `LEGATE_GH_BINARY` if you set it, otherwise resolved from your
  `PATH`, then `/opt/homebrew/bin`, then `/usr/local/bin` — it does not
  search the home-directory locations the
  harness CLIs do, so a `gh` installed only under `~/.local/bin` will not be
  found when Legate is launched from Finder.
- **A GitHub.com account** — in fact **two** GitHub accounts, one that
  builds (authors commits and pull requests) and one that reviews and lands
  (approves and merges). The rail refuses to let an account merge its own
  pull request, so one account cannot play both parts.
- **A private GitHub repository.** Legate refuses to work against a public
  one, with its own stated reason.
- **A GitHub plan that offers branch protection on private repositories** —
  GitHub Pro, Team, or Enterprise. See GitHub's own plan and branch
  protection documentation:
  <https://docs.github.com/en/get-started/learning-about-github/githubs-plans>
  and
  <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches>.
  Branch protection on GitHub and Legate's own merge rail do different jobs:
  the rail governs the merges *Legate* makes; branch protection is what
  stops a merge made around it.

## Install and set up

1. Download the DMG from the releases page of the public `legate-releases`
   repository:
   <https://github.com/suprawsmninja/legate-releases/releases>.
   It is signed, notarised and stapled by Apple, so it should open on the
   first double-click without a warning. A `SHA256SUMS` file ships alongside
   it if you want to verify the download yourself. Drag `Legate.app` into
   `/Applications`.
2. **Put the `legate` command on your `PATH`** (optional, and the supported
   way to do it). The app bundle carries the matching command-line tool at
   `/Applications/Legate.app/Contents/MacOS/legate`. Link to it rather than
   copying it:

   ```sh
   mkdir -p ~/.local/bin
   ln -sfn /Applications/Legate.app/Contents/MacOS/legate ~/.local/bin/legate
   ```

   If you already have a `legate` file there, this replaces it — and you
   should let it. A link always resolves to the app you have installed, so
   the two can never disagree about the ledger's schema; a copy goes stale
   the next time you update Legate, and a stale copy and a current app
   cannot both open the same ledger. `legate --version` prints the version,
   commit and ledger schema of whichever `legate` your shell finds.
3. On first open, the app reads its own setup state before it draws
   anything, so you will either see a brief blank window or go straight to
   setup.
4. Setup has four steps:
   - **Welcome** — what Legate is, and where it keeps its state (its ledger
     lives under `~/.legate` by default on this Mac, unless you have set an
     override).
   - **Disclosure** — the same points as "What Legate is" above (agents run
     as you, with your files, unsandboxed; model use is billed to your own
     plans; there is no server). You acknowledge it once with **I
     understand**; that acknowledgement is recorded in your state directory
     and is tied to the version of the disclosure you saw, so a materially
     changed disclosure in a later release will ask again.
   - **Check the agent CLIs** — setup probes for Claude Code and Codex the
     same way the app always looks for them (see Requirements above) and
     reports what it found. If Codex is missing and the shipped reviewer is
     still set to it, setup can offer to switch the reviewer to Claude Code
     for you, showing the exact edit it would make before you accept it; you
     can also skip this step without accepting anything. You cannot move on
     to adding a repository until this step is answered — either by
     accepting an offer, or by choosing **Skip** or **Continue**.
   - **Add a repository** — pick a local clone's folder. Legate shows you
     the repository slug, its path, and the base branch it read before it
     writes anything, and only registers it once you confirm. If you point
     it at a linked worktree, it resolves to that worktree's primary
     checkout and registers that.
   Setup is complete once you have acknowledged the current disclosure,
   answered the CLI check, and registered at least one repository.
5. **Outside the app, connect your two GitHub identities.** Nothing in the
   app writes these for you. Each role — builder and reviewer — resolves to
   a GitHub login plus a `gh` configuration directory, either from
   environment variables or from a file at `~/.legate/identity.toml` (or
   under `$LEGATE_STATE_DIR` if you have set that). The file looks like:

   ```toml
   [builder]
   login = "your-builder-account"
   gh_config_dir = "/absolute/path/to/a/gh/config/dir"

   [reviewer]
   login = "your-reviewer-account"
   gh_config_dir = "/absolute/path/to/a/different/gh/config/dir"
   ```

   You create and edit the `login` and `gh_config_dir` fields by hand;
   Legate does not write them. (The `legate app import` and `legate app
   register` CLI commands do write an `app_id` field into this same file,
   for a GitHub App integration beyond what this guide covers.) A role that is not
   configured is simply **not connected** — no `gh` call and no
   `git push` is ever made for it. In practice: run `gh auth login` twice,
   once per account, each pointed at its own `gh` configuration directory
   (for example via `gh`'s `GH_CONFIG_DIR` while you log in), then put both
   directories' paths into `identity.toml`. This is the route that works
   because an app launched from Finder sees none of your shell's
   environment variables — the file is what survives that.
6. Back in the app, on the Repositories page, record the repository's
   **Required check** — the GitHub status check that must pass before
   Legate will land a pull request — and press **Save**. A **Suggest**
   button can read candidate check names from GitHub for you to choose
   from, though it does not save on its own. Beside **Required check** sits
   **Approvals to land**, a `0 | 1` control, also shown in the Protection
   panel below: it is saved the moment you choose it, with no separate Save.
   1 is the default and means a person approves the pull request before
   Legate lands it; 0 means Legate may land on the pinned `legate/review`
   check from the Reviewer App alone. Choosing 0 is refused — with the
   reason shown on the control — unless GitHub's branch protection for the
   base branch is read back as requiring `legate/review` from the Reviewer
   App. `legate repo set-approvals <slug> 0|1` is the CLI equivalent. Press
   **Check** to run preflight, which lists every finding it makes, including
   the ones that pass: that each role's credential authenticates as the
   login it is configured to be, that each role can see the repository, that
   the builder can push, that the approver is not the builder, that the base
   branch exists, that branch protection matches the approval setting Legate
   expects, and that the repository publishes the required check you
   configured. An **unknown** result on any of these is not a pass. A base
   branch with no classic branch protection at all is reported as an
   **advisory**, not a failure: Legate's own rail still governs every merge
   it makes, but somebody else can still merge or push around it on GitHub.
   A **Protection** button beside **Suggest** (or `legate repo protection
   <slug>` on the CLI) shows the branch protection rules Legate expects for
   this repository — the required check, `legate/review` pinned to the
   Reviewer App, the expected approvals and last-push approval — read back
   from GitHub with the credential and login that read each row; see
   ADR-0013 for which credential reads which row and why. The step itself
   saves nothing and applies nothing to branch protection on GitHub: Legate
   cannot write branch protection with any token it holds, so you still set
   these by hand on GitHub's branch settings page. A repository with no
   required check or no base branch recorded cannot be dispatched against at
   all.

## Your first mission

Choose an issue on your registered repository. There is one important limit
today: Legate only trusts issues authored by the two accounts you configured
as builder and reviewer — an issue written by some other GitHub account,
including your own personal one if it is neither of those two, will be
refused before a session even starts, with the reason stated. Issues that
Legate itself files on your behalf are filed as the reviewer account, so
those are always fine to dispatch.

Dispatch the issue from its action bar. The button reads **Dispatch · <your
chosen autonomy>**, and the same autonomy choice sits on the mission's
Details view too:

- **Stop at PR** — stops once the pull request is open.
- **Review once** — one review, with no revising, and it does not land.
- **Full** — revises until approved, then lands. This is the default.

Once dispatched, watch the rounds on the mission's thread and Run page: the
coder's session, the review, and any revise cycles. The ladder that escalates
between rounds stops honestly at its configured bound rather than looping
forever, and a policy setting caps how many reviews Legate will spend on one
pull request.

Read the review on the mission's Findings view — each finding carries a
severity. The mission shows **Ready to land** once GitHub reports the pull
request as approved. That is GitHub's summary, not proof that the approval
is on the current head commit: the merge rail checks that when you press
Land, and Land is drawn muted with the rail's reason if it has not allowed
this head.

## Landing

Before Legate lands a pull request, the merge rail re-reads GitHub itself,
fresh, and checks that every one of the following holds at that moment:

- the account about to merge is the configured reviewer login, and is **not**
  the pull request's own author;
- the pull request is not already merged, is not a draft, and targets the
  configured base branch;
- GitHub reports it mergeable and its merge state clean — a branch that is
  behind its base is refused;
- GitHub's review decision is approved, with an approving review from a
  **person** (not a bot or a GitHub App) on the approved list, made on the
  pull request's exact current head commit;
- the repository's configured required check is present and has succeeded;
- the information the rail just read is at most 30 seconds old — an older
  or clock-skewed read is refused rather than trusted.

The Land button reads **Land as @<your login>**, and is disabled or shows why
it is muted whenever there is no identity to merge as, or the rail has not
cleared the current head. No chat message, prompt, or ledger entry can
substitute for the rail's own fresh read of GitHub.

## Getting help

**Get help** in the user menu opens **Export diagnostics**, which previews a
redacted bundle and saves it as one local zip file to a path you choose —
nothing is uploaded automatically. Attach that zip to your report, along
with: the app version and build commit shown on the Repositories page's
"This app" panel (the commit is diagnostic metadata, not proof of what is
actually running) and, if you have the `legate` command on your `PATH`, the
output of `legate --version` — the app and its bundled CLI report the same
commit by construction, so the two together are a quick check that nothing
has drifted. Also include your macOS version, and what you clicked and what
you saw. Send reports to the issues of the public `legate-releases`
repository: <https://github.com/suprawsmninja/legate-releases/issues>.
