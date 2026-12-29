# ai-config

Personal skills and global instructions for [Codex](https://developers.openai.com/codex) and
[Claude Code](https://code.claude.com), kept in one repository and linked into both agents on every
machine by a small tool, `scripts/ai-config`.

The repository is public. You are welcome to use any skill in it under the [MIT license](LICENSE).

## Use a single skill

Each skill is a folder with a `SKILL.md`. Copy the folder you want into your agent's skill location:

| Folder | Works in | Copy to |
|---|---|---|
| `shared/skills/<name>` | both agents | `~/.claude/skills/<name>` and/or `~/.agents/skills/<name>` |
| `claude/skills/<name>` | Claude Code | `~/.claude/skills/<name>` |
| `codex/skills/<name>` | Codex | `~/.agents/skills/<name>` |

Copy the whole folder, with its scripts, references and `agents/` metadata, and do not overwrite a skill
of yours with the same name. Start a new agent session after copying. Read the skill's `SKILL.md`
first: some skills need [extra programs](#requirements).

Do not run `scripts/ai-config install` on your machine as it is. It installs everything in
`manifest.json`, including the owner's global instructions, which would take the place of your own
`~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`. To manage your own setup with the tool, fork the
repository and make it yours:

- Delete the skill folders you do not want together with their manifest entries. `doctor` reports a
  skill folder that has no entry.
- Replace `claude/CLAUDE.md`, `codex/instructions.md` and `shared/instructions.md` with your own, or
  delete the three `instructions/...` entries to leave your global instructions alone.

## Skills

| Skill | Agent | What it does |
|---|---|---|
| `commit-me` | both | Commits only when asked, with a message in the repository's own style. |
| `planning` | both | Writes a phased implementation plan once a discussion has settled. |
| `codex-review` | Claude | Runs Codex in the background for an independent review, then checks each finding. |
| `claude-review` | Codex | Runs Claude in the background for an independent review, then checks each finding. |
| `backlog` | both | Files out-of-scope findings into a repo-local backlog and checks them later. |
| `autopilot` | both | Finishes a task without check-ins: decides open questions, commits verified steps, reports at the end. |
| `ru` | both | Explains the current topic in Russian, once or for the rest of the session (`--full`, `--off`). |
| `jira-ticket` | both | Drafts Jira ticket text for managers: scoped title, description, acceptance criteria. |
| `pr-review` | both | Reviews a PR read-only and drafts factual review messages tied to file and line. |
| `peer-chat` | Claude, Codex | Connects two agents in an agterm split, including two of the same kind. |
| `agdoc` | Claude | Builds an HTML page about the current issue, PR, plan or topic and shows it in agterm. |

`peer-chat` has one copy per agent, because each agent sends and receives mail differently.

## How it works

```text
shared/
  instructions.md        rules for both agents
  skills/<name>/         skills for both agents
claude/
  CLAUDE.md              Claude-only instructions
  skills/<name>/
codex/
  instructions.md        Codex-only instructions
  skills/<name>/
manifest.json            what is installed, and where
scripts/ai-config        the tool (Python 3.9+, standard library only)
```

`manifest.json` is the list of everything the tool installs. A folder that is not listed is not
installed. `install` puts these into the agent homes:

| Installed file | Kind | Source |
|---|---|---|
| `~/.claude/skills/<name>` | link | `claude/skills/<name>` or `shared/skills/<name>` |
| `~/.agents/skills/<name>` | link | `codex/skills/<name>` or `shared/skills/<name>` |
| `~/.claude/CLAUDE.md` | link | `claude/CLAUDE.md` |
| `~/.claude/rules/shared.md` | link | `shared/instructions.md` |
| `~/.codex/AGENTS.md` | generated file | `shared/instructions.md` + `codex/instructions.md` |

Codex loads one global instruction file, so the tool combines both sources into `AGENTS.md`, with a
first line saying so. A global `AGENTS.override.md`, if you have one, takes precedence over it.

Codex also loads skills from its older location, `~/.codex/skills`. When a skill moves to
`~/.agents/skills`, `install` backs up and removes the old copy there, so Codex does not see it twice.

Before `install` replaces or removes anything, it makes a backup. The tool never touches files it does
not manage: other skills, agent settings, and the skills of apps such as agterm stay as they are.

## Requirements

The tool needs macOS or Linux, Git, and Python 3.9 or newer, and nothing else.

Some skills need more:

- Claude Code and/or Codex, and both for `codex-review` and `claude-review`.
- Node.js, for the skills with scripts: `backlog`, `codex-review`, `claude-review`.
- For `codex-review` and `claude-review`: the other agent's CLI on `PATH`, installed and logged in
  (`codex` for `codex-review`, `claude` for `claude-review`). The reviewer runs headless; no pane or
  terminal is needed.
- For `pr-review`: read access to the PR's host to review a PR by link or number, through its CLI
  (`gh` for GitHub), API or a connector. Without it, Git gives the code of a branch or commit, but not
  the PR description or target branch.
- For `peer-chat` only: the [agterm](https://github.com/umputun/agterm) terminal 0.40 or newer on macOS,
  `agtermctl` and `mailbox-chat.py` on PATH. See [Set up peer-chat](#set-up-peer-chat).
- For `agdoc`: `jq`, and agterm with `agtermctl` to show the page in an overlay. Outside agterm it opens
  the page in the browser.

`install` does not check these. `scripts/ai-config doctor` reports a program that a manifest entry
requires and that is missing from `PATH`.

A machine with only one agent can install for that agent alone (see
[Install on a new machine](#install-on-a-new-machine)). Headless cross-reviews need both CLIs.
For chat, two Codex panes or two Claude panes work too.

### Set up peer-chat

The skill keeps its name. It uses the [agterm mailbox recipe](https://github.com/umputun/agterm/tree/523efccfc901de627829505ce99400e7118f0b64/cookbook/two-agent-mailbox-chat)
to reach the other pane of one local split. No separate `mailbox-chat` skill is needed.
`ai-config install` manages the skills only. Set up the external helper and hooks once on each Mac.

Download the pinned helper and install it only if the checksum matches.

```sh
mkdir -p "$HOME/.local/bin"
(
  tmp=$(mktemp -d) || exit 1
  cd "$tmp" || exit 1
  curl -fsSLo mailbox-chat.py https://raw.githubusercontent.com/umputun/agterm/523efccfc901de627829505ce99400e7118f0b64/cookbook/two-agent-mailbox-chat/mailbox-chat.py &&
  echo "7d8c62e77c996ae1336bb24ecf6d19ddb5ca91141b87aae5fa356d3f9bfc1a80  mailbox-chat.py" | shasum -a 256 -c - &&
  install -m 755 mailbox-chat.py "$HOME/.local/bin/mailbox-chat.py"
)
export PATH="$HOME/.local/bin:$PATH"
command -v mailbox-chat.py agtermctl
```

Keep these commands on PATH for future shells. In the following examples replace the absolute
path placeholders with the actual installed paths. Merge entries alongside existing hooks.
Keep agent status hooks. Configure only the agents you use.

**Codex** needs `codex queue` and `--no-daemon`. Add this to `~/.codex/config.toml`.

```toml
[[hooks.SessionStart]]
[[hooks.SessionStart.hooks]]
type = "command"
command = "'/absolute/path/mailbox-chat.py' codex-hook"
```

To allow file-backed sends through the sandbox, scope the rule to the installed executable
in `~/.codex/rules/default.rules`. Use both lines together. The helper can read the specified
file outside the sandbox, so use only a private message file you created for this send.

```text
host_executable(name="mailbox-chat.py", paths=["/absolute/path/mailbox-chat.py"])
prefix_rule(pattern=["mailbox-chat.py", "say", "--file"], decision="allow")
```

Add the following to agterm's `hooks.conf` (normally `~/.config/agterm/hooks.conf`).
Use the native Codex executable, since agterm may have a different PATH from the shell.

```text
on message '/absolute/path/mailbox-chat.py' agterm-hook --codex '/absolute/path/codex'
```

Run `agtermctl hooks reload`. Start an interactive `codex --no-daemon` in each Codex pane.
Trust the new SessionStart command in `/hooks`, then use a new or resumed session with a first
prompt. A shared daemon can carry another pane's IDs, so the helper refuses it. Keep the
`AGTERM_*` environment intact. After `/clear`, give Codex a first prompt before chatting again.

**Claude Code** needs asyncRewake hooks. Append this group to each of `hooks.SessionStart`,
`hooks.UserPromptSubmit` and `hooks.Stop` in `~/.claude/settings.json`. Restart Claude Code.

```json
{"hooks": [{"type": "command", "command": "'/absolute/path/mailbox-chat.py' claude-hook", "asyncRewake": true, "rewakeSummary": "chat received", "timeout": 2000000}]}
```

**Check delivery** with `mailbox-chat.py status` in each pane. Check that the peer has a receiver,
then ask one agent to exchange a short question and answer with the other. Mailbox acceptance alone
does not confirm delivery. If delivery is unclear, check `agtermctl hooks list` and the receiving
pane before attempting another send. Unread mail can disappear when a pane or agterm exits.

When migrating, retire the old `peer-chat.py` launcher, script, send rules and session-ID override
after verifying a round trip. Keep the `peer-chat` skill links.

## Install on a new machine

Clone the repository anywhere and keep it there: the installed links point into this folder.

```sh
git clone https://github.com/BuHogeJI2/ai-config.git
cd ai-config
```

If the machine has only one of the agents, name it with `--agents`:

```sh
scripts/ai-config doctor --agents codex
scripts/ai-config install --dry-run --agents codex
scripts/ai-config install --agents codex
```

Use `claude` for a Claude-only machine. Nothing is written to the other agent's folder. An `install`
whose plan has no conflict saves the choice for this machine, and later commands use it without the
flag. A dry run or an install stopped by a conflict saves nothing, so keep `--agents` on every command,
including the conflict steps below, until an install goes through.

Without `--agents` and without a saved choice, the tool works for both agents:

```sh
scripts/ai-config doctor
scripts/ai-config install --dry-run
```

`doctor` changes nothing. It lists problems, skills the repository does not manage yet, and what
`install` would do. `install --dry-run` prints the plan:

```text
create         ~/.claude/skills/planning -> shared/skills/planning
create         ~/.codex/AGENTS.md
conflict       ~/.claude/CLAUDE.md: local content differs from the repository (see: ai-config diff instructions/claude)
```

If the plan has a conflict, `install` changes none of the installed files (it may still create its own
state folder). [Resolve each conflict](#resolve-a-conflict),
then run:

```sh
scripts/ai-config install
```

Start new agent sessions to load the skills and instructions.

## Resolve a conflict

A conflict means `install` cannot safely put a file in place. The common kind is local content that
differs from the repository, or a link that points somewhere else. Look at the difference first; the id
is in the conflict line:

```sh
scripts/ai-config diff instructions/claude
```

Then choose one side:

- Keep the repository version. Check the plan first, because `--replace-local` applies to every target
  of the entry, including an old Codex copy in `~/.codex/skills`. Each local copy is backed up:

  ```sh
  scripts/ai-config install --dry-run --replace-local instructions/claude
  scripts/ai-config install --replace-local instructions/claude
  ```

- Keep the local version of a skill folder. This copies it over the repository copy; commit it, then
  install:

  ```sh
  scripts/ai-config adopt --agent claude --skill planning --to shared --replace-repo
  ```

  `adopt` works only on real skill folders. For an instruction file, copy the lines you want to keep
  into the repository file by hand, then use `--replace-local`.

`--replace-local` overrides only differing content and foreign or broken links. Other conflicts, such
as a missing repository source, a target that cannot be read, or a target whose location resolves
somewhere unsafe, need their cause fixed first; the conflict line names it.

## Everyday use

Change skills and instructions in the repository, then commit and push.

- **Skills** are links, so an edit is live at once, in both agents. An agent that edits an installed
  skill through its link also changes the repository file. Codex can do that only when its sandbox may
  write the repository folder, for example `codex --add-dir <repository path>`.
- **Claude instructions** (`claude/CLAUDE.md`, `shared/instructions.md`) are links too. Edit them in the
  repository; a new session loads the change.
- **Codex instructions** (`codex/instructions.md`, `shared/instructions.md`) reach Codex only through the
  generated `~/.codex/AGENTS.md`. Run `scripts/ai-config install` after a change. Never edit
  `~/.codex/AGENTS.md` itself: `install` reports the edit as a conflict.

New sessions pick up changes; a running session keeps what it loaded at start.

## Update another machine

```sh
git pull
scripts/ai-config doctor
scripts/ai-config install
```

`doctor` reports when the generated `~/.codex/AGENTS.md` is older than its sources. `install` links new
skills and regenerates the file. Both use the agents saved on this machine.

When a pull removed or renamed a skill or an instruction entry, `doctor` reports the old target as an
orphan. Check the plan, then remove the old targets:

```sh
scripts/ai-config install --dry-run --prune
scripts/ai-config install --prune
```

`--prune` removes, with a backup, only what the tool created: links into this repository, and a
generated instruction file that is still unedited. An old plain copy of a skill, left from before this
repository managed it, stays in place; `doctor` lists it as unmanaged. Back it up, then remove it
yourself.

### Change the agents

To add an agent, name the complete new set:

```sh
scripts/ai-config install --dry-run --agents codex,claude
scripts/ai-config install --agents codex,claude
```

To stop using one, name the agent you keep and add `--prune`:

```sh
scripts/ai-config install --dry-run --agents codex --prune
scripts/ai-config install --agents codex --prune
```

This removes, with a backup, the other agent's links into this repository and its unedited generated
file. Edited files and your own content stay. Without `--prune` nothing is removed, and `doctor` reports
those links as orphans with "agent disabled".

## Add a skill

Take a skill you already have in an agent:

```sh
scripts/ai-config adopt --agent claude --skill my-skill --to shared
```

`adopt` copies it into `shared/`, `claude/` or `codex/` and adds its manifest entry. Or write a new one
in `<owner>/skills/<name>/` and add the entry yourself:

```json
{
  "id": "skill/my-skill",
  "method": "symlink",
  "source": "shared/skills/my-skill",
  "targets": ["~/.agents/skills/my-skill", "~/.claude/skills/my-skill"],
  "requires": { "commands": ["node"] }
}
```

A Claude-only skill has only the `~/.claude/skills/` target, and a Codex-only skill only the
`~/.agents/skills/` target. `requires` is optional. Then:

```sh
scripts/ai-config install --dry-run
scripts/ai-config install
```

Try the skill in a new session of each agent before you commit it.

Rules for skill content:

- A skill names its own files by paths relative to its folder, never by an install location such as
  `~/.claude/skills/<name>/`.
- A shared skill uses only what both agents support. Codex metadata goes in `agents/openai.yaml`; Claude
  ignores it.
- Skills run through links. A script that checks whether it is the entry point must compare real paths:
  in Node, resolve `process.argv[1]` with `fs.realpathSync` before comparing it with `import.meta.url`.
- No secrets, and nothing private: this repository is public.

To remove a skill, delete its folder and manifest entry, then run
`scripts/ai-config install --prune` to remove its links.

## Backups and restore

Every file `install` replaces or removes is backed up first, under
`~/.local/state/ai-config/backups/` (or `$XDG_STATE_HOME/ai-config/backups/`). The newest five backups
of each target are kept.

```sh
scripts/ai-config restore              # list the backups
scripts/ai-config restore <backup-id>  # put one back
```

`restore` replaces a managed link or generated file, but refuses to overwrite other local content. The
restored target is no longer managed. While its manifest entry is still there, the next `install`
replaces the restored copy again (with a backup) if it equals the repository version, and reports a
conflict if it differs. To keep it, remove the entry first.

`restore` does not look at the saved agents, so it can put back a file of an agent this machine no longer
uses. A restored link into this repository is removed again by the next `install --prune`; a restored
copy stays.

The state and backups live outside the repository and are never committed.

## Uninstall

```sh
scripts/ai-config uninstall
```

This removes the links and generated files the tool created, as long as they are unchanged. A changed
one is kept and reported. `uninstall` makes no new backups, since everything it removes can be created
again from the repository. Earlier backups are not restored; use `restore` for that.

## Details

- `$CODEX_HOME` is used in place of `~/.codex` when it is set.
- Tests: `python3 -m unittest discover -s tests -t .`
- [DESIGN.md](DESIGN.md) has the full design, [docs/plans/](docs/plans/) the implementation plan, and
  [docs/backlog/](docs/backlog/) the open issues.
