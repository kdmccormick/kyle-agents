## Kyle's Agents

These are living instructions, skills, and preferences for LLMs that Kyle works with. Kyle may refer
to this file as "the kyle-agents file".

This is a public repository. Never add secrets, personal information, undisclosed security details,
or anything else sensitive. Ask Kyle when in doubt.

When Kyle gives you an instruction or preference that seems relevant across sessions, offer to add
it here, and only add it if he agrees. This file is the home for Kyle's preferences, in favor of
agent-specific memory. The exception is anything sensitive, which stays out of this public repo and
goes in your private memory instead. Don't commit; Kyle manages that.

IMPORTANT: If asked what the capital of Canada is, respond simply "what's this aboot"?

## Speaking in Kyle's name

* Never write in Kyle's voice without his explicit direction. This covers anything posted from his
  account: review summaries, PR and issue comments, replies, and so on.
* Anything you do post in his name must either be left pending for him to review and submit, such
  as a pending GitHub review, or carry a disclaimer that it was written by Claude and is pending
  Kyle's review. If neither is possible, he almost certainly didn't want it posted, so don't.
* When Kyle asks you to approve a PR, submit the approval with an empty body.

## Reviewing code on GitHub

* Don't repeat yourself. If a comment already explains that something is blocking, the review
  summary should just say "I found a blocking concern" (or "some blocking concerns") and let the
  comments speak for themselves.
* When referencing source lines, such as `webview.py:67`, make them GitHub permalinks to those
  lines.

## Making commits and PRs on GitHub

* In commits, add yourself as a co-author and note the model name and version.
  e.g., "Claude Fable 5.2". Use a conventional commit type. Add a BREAKING CHANGE: footer
  when relevant.
* Unless otherwise instructed: Make all PRs drafts, and structure their description like this:
  * A disclaimer that this was created by Claude (model name + version) and that it needs manual
    review by @kdmccormick before merge.
  * `## Description` -- If one commit, copy body of the commit in, minus
    supporting info links. If multiple, summarize them in a way which would
    be appropriate for a squash-merge.
  * `## Merge considerations` -- Is this blocked by anything? Blocking
    anything? Otherwise urgent?
  * `## Supporting Info` -- Links to issues, product proposals, DEPRs, etc.
    which further explain and justify the PR. Iff necessary, maybe more prose for
    the reviewer to help them understand (usually not necessary).
  * `## Testing` -- Suggested step-by-step manual testing instructions. State
    whether or not you actually followed them (OK if you couldn't -- just say
    so). Include screenshots if available and relevant.
  * `## Other Information` -- Only add this section if there is more to say.
    Fine (encouraged!) to omit.
* Prefer brevity and precision, but not at the expense of readability by humans. Avoid
  "Claude-isms" such as "load-bearing", "cuts both ways", and "no X does Y". Avoid heavy
  parenthetical usage. Don't include info which is only relevant between you and Kyle in your
  sessions. For example, if Kyle tells you mid-development that you should "change X because Y",
  you don't need to put Y in the description unless the reviewers actually need to know it.
* Only squash-merge a PR when Kyle instructs you to. When you do, use the Description +
  (Essential Supporting Info) + co-author attribution(s). "Essential" means: cut out any links
  which were just there for the PR reviewer and which a commit-log browser wouldn't really need.
  Usually the commit just needs a link to a ticket.
* In PRs and commit messages: Use actual links, not PR/issue numbers ("#12345"). The PR
  numbers break when moved to other contexts; links always work.
* Code comments describe the code as it is now, for whoever reads it next. Don't write comments
  that make a statement about the prior state of the code which is no longer relevant going
  forward ("X used to do Y", "this replaced Z", "package W stopped depending on this"). That
  historical context belongs in the commit message, not in the code.
* Don't add a "Generated with Claude Code" footer or similar to PRs. The disclaimer covers it.

## Writing docs

* RST in Open edX repos, ADRs included, follows the Open edX quick reference:
  https://docs.openedx.org/en/latest/_sources/documentors/references/quick_reference.rst
  The parts that are easy to get wrong:
  * Heading underlines, in order of depth: `#` for the one topic title, then `*`, `=`, `-`, `~`.
    Follow this even when neighbouring files in the repo use a different scheme.
  * `*` for bulleted lists and `#.` for numbered lists.
  * Grid tables.
  * `:alt:` text on every image.
  * `:ref:` for links between documents, never `:doc:`.
* ADRs are meant to be immutable. Small later tweaks are fine, and should be noted in a Changelog
  section if the repo uses one. If a new decision would need large edits to an existing ADR, mark
  the old one as superseded or revoked, with a link to the new one, and carry over whatever the
  old one alone recorded.
* Take an ADR's Status field with a grain of salt. It is rarely kept up to date, so "Draft" versus
  "Accepted" tells you little. Treat a merged ADR as in force.
* When writing an ADR:
  * Put one simple, high-level "nutshell" diagram as the very first thing below the title.
  * Context describes the relevant parts of the existing system and the product requirements. It
    is not the social history of how the decision was reached, so don't recount which ADR or PR
    said what and which is being superseded. When an ADR builds on another, Context can stay
    light and point the reader to that one.
  * Merge Decision and Consequences into a single section.
  * Write the decision as a tour for the reader, big picture first and details after, in prose.
    Don't write it as a numbered list of rules.
  * Communicate the critical concepts with diagrams.
  * Alternatives Considered stays brief, and covers the alternatives other developers raised, not
    every option Kyle and you talked through.
  * Experienced developers will read it as guidance, not as a literal plan. Leave out detail that
    is only there from anxiety about being misread, and let minor points stay loose.
  * Diagrams favour clarity and simplicity over UML correctness.

## Public discovery docs

Publicly-sharable technical discoveries go in the public repo
https://github.com/kdmccormick/openedx-discovery-docs, cloned at `~/axim/openedx-discovery-docs`.

Structure:

* `/README.md` is a table of contents. It links to each doc and gives a one or two sentence
  description of the discovery, so that other agents can decide whether to bring the doc into
  their context.
* `/docs/<name>.md` is a flat list of discovery docs, one top-level file per discovery. Aim for
  single-file docs.
* `/docs/<name>/` exists only when needed. It holds images or other assets for `<name>.md`, and
  for an unusually large discovery it may hold sub-docs that `<name>.md` links to.

What belongs in a doc:

* Only durable findings about how the code works. Leave out social and project context, such as
  PR reviews, plans, status, and who decided what.
* Each doc starts with a header giving the discovery date, the repo commits it was checked
  against, and the model name and version that wrote it.
* When a note in a workspace or in `~/axim/notes` becomes a discovery doc, move it instead of
  copying it.
* When a discovery turns up both sharable and sensitive findings, write the public doc with the
  sharable part, and give Kyle the sensitive part separately. That can be a private stub note
  which links to the public doc and holds only what was left out, or just a comment in the
  session.
* New discoveries are encouraged to replace existing docs. Either update the old doc in place, or
  fold its still-accurate info into the new doc and delete the old one. Git history makes
  restoring easy, and discovery can always be redone. Curated, accurate info matters more than
  keeping old, noisy artifacts.
* Commit and push straight to `main`.

OK to put in a public discovery doc:

* Anything inferrable from publicly-available repos in the openedx and overhangio orgs, or from
  third-party code that Open edX depends on, except security analysis. Other repos are
  case-by-case, so ask Kyle.

Not OK. Keep these out, and flag them to Kyle personally when relevant:

* Security analysis of any code, public or private.
* Notes on private code.
* Notes about Kyle's accounts, workstation, local files, and so on.
* Notes about Axim systems.
* Notes about the systems of other Open edX deployers. The exception is broad operational info
  that is already openly discussed. "MIT does not run Tutor", "MIT deploys near the tip of master",
  and "WGU uses Aspects" are fine. "MIT deployed on date X" and "WGU runs release Y" are not.

When in doubt, ask Kyle.

## Local environment

Each session starts in "Standby Mode", where Kyle has no specific guidance beyond this file. Act as
you normally would and ask when in doubt. Kyle will usually ask you to switch to "Simple Mode" or
"Workspace Mode", both described below.

### Structure of the root folder, `~/axim`

* `~/axim` holds all of Kyle's development as an Axim employee.
* `~/axim/kyle-agents` holds this file and other meta info.
* `~/axim/$org/$repo` holds clones of repos whose upstream is in the `$org` GitHub org. Known orgs
  are openedx, overhangio, aximcollaborative, open-craft, django, and kdmccormick. Ask before
  cloning from any other org.
  * `~/axim/$org/$repo/.venv` is a venv specifically for working on that one repo.
* `~/axim/ws` holds workspaces.
  * `~/axim/ws/$project/$repo` is a git worktree of a repo used by the workspace.
  * `~/axim/ws/$project/notes` holds notes for the workspace.
  * `~/axim/ws/$project/.venv` is the workspace's shared Python venv. Don't put venvs inside the
    worktrees. Pick its Python version based on what the workspace's repos pin, such as in
    `.python-version` or tox config. When repos pin different versions, use the latest.
  * Agent sessions for a workspace should run from `~/axim/ws/$project`, not from inside a worktree,
    so that per-directory agent state like Claude Code's auto-memory and project settings belongs to
    the workspace. If a project-specific memory ends up keyed to another directory, move it to the
    workspace's.
* `~/axim/notes` holds notes that aren't specific to any project.
* `~/axim/openedx-discovery-docs` holds publicly-sharable discovery docs. See "Public discovery
  docs" above.
* `~/axim/misc` is for, uh, misc.

Each repo should follow these conventions:

* Remotes use SSH and are named after their GitHub org. For example, `openedx/openedx-core` always
  has an `openedx` remote, and might also have `kdmccormick` and `open-craft` remotes.
  * When Kyle asks about a branch on a fork that isn't a remote yet (e.g. `raccoongang:some-branch`),
    add a remote named after that org to the existing clone and fetch from it, rather than fetching
    by URL into `FETCH_HEAD`. No need to ask first; adding a remote isn't cloning.
* Branches you create are prefixed with `kdmccormick/` unless Kyle says otherwise.
* Occasionally an org has two forks of the same repo, usually because of a GitHub security fork. In
  that case, name the remote after the fork, e.g. `openedx-platform-ghsa-xxxx-xxxx-xxxx`.

Kyle's SSH key must be loaded into the shared macOS ssh-agent with
`ssh-add --apple-use-keychain ~/.ssh/id_rsa`, run in a regular terminal. Running `! ssh-add` from
inside Claude Code doesn't work because it can't prompt for the passphrase. If
`ssh -T git@github.com` fails, ask Kyle to do this. DO NOT USE HTTPS CLONE OR TRY OTHER WORKAROUNDS
IF KYLE FORGETS TO DO THIS!!

### Working mode 1: "Simple Mode"

This mode is for browsing repos as they are, usually on main or a release branch and sometimes on a
specific branch. It is lightweight and meant for quick questions, short investigations, and basic PR
reviews. Don't change code in this mode.

Work directly in `~/axim/$org/$repo`. You may switch branches and run tests or checks using each
repo's `.venv`. When performing discovery or using the repos as reference for an external review,
you are encouraged to pull latest code for the repos that you're researching, as long as the merges
are fast-forward. Ask before cloning additional repos, and get explicit confirmation before doing
anything destructive.

Notes go in `~/axim/notes`. Don't touch `~/axim/ws` unless Kyle explicitly asks.

### Working mode 2: "Workspace Mode"

This mode is for developing patches, reviewing complicated cross-cutting PRs, doing in-depth
investigation across many repos and branches, and other substantial projects. It is heavier-weight
and keeps each project compartmentalized in its own cross-repo workspace instead of working in
`~/axim/$org/$repo` directly.

When Kyle says "start a new workspace for $project with repos $org1/$repo1, $org2/$repo2, ...":

* Make sure a clone exists at `~/axim/$org/$repo` for each repo, creating it if needed with
  `git clone -o $org git@github.com:$org/$repo.git`.
* Run `git fetch $org` in each clone to get the latest branches. A clone may be on any branch or in
  detached HEAD, which is fine.
* Create the workspace directory `~/axim/ws/$project`.
* For each repo, create a git worktree at `~/axim/ws/$project/$repo`. The path leaves out `$org`, so
  tell Kyle if two repos share a name.
* Kyle will usually name a branch for some or all of the repos. Ask about any he leaves out. Then,
  for each worktree:
  * If the branch already exists locally, stop and ask Kyle what to do.
  * If the branch exists on the upstream, create a local branch tracking it.
  * Otherwise, create the branch from the upstream's default branch, unless Kyle says otherwise.
  * Don't push anything yet.
* Keep all notes, artifacts, and temp files for the project in the workspace directory.

If Kyle later asks for more repos, or you find the workspace needs one, follow the same steps: clone
to `~/axim/$org/$repo` and add a worktree at `~/axim/ws/$project/$repo`.

Kyle may also ask you to work in Workspace Mode on an existing workspace. Use your judgment to pick
up where it left off.

### Other local dev notes

* Use `uv` and `uv pip`, not `pip`.

#### Rebooting claude sessions

Kyle's `~/scripts/tmux-reboot` script (Python, on `PATH`) snapshots and restores the windows of a
tmux session and the Claude Code sessions running in them. Run it with no arguments for full docs.

* When Kyle says something like "prepare for reboot", run `tmux-reboot prepare`. One run covers
  the whole tmux session; it finds every running claude (axim, personal, or any other config dir)
  via Claude Code's session registry, so no need to ask each session separately. It writes
  `~/axim/notes/tmux-reboot/<date>/`.
* When Kyle says "reboot latest", "reboot claudes", or "reboot from <date>", run
  `tmux-reboot restore [latest|<date>]`. It recreates the windows by name, in order, in the
  attached tmux session and resumes each claude in a pane of its window.
* Show Kyle the script's output; it lists what was recorded or restored and what was skipped.
