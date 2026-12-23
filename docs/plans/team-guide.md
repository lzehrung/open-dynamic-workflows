# Using ODW on a team

ODW runs workflows that send work to agent CLIs such as Claude Code, Codex, and
omp. This guide sets up ODW so that those agents cannot do more harm than you
choose.

## The rule

Every agent that ODW runs must be one of these:

- **Edit-only:** it edits files inside its workspace and runs no commands.
- **Sandboxed:** an OS sandbox keeps its commands and writes inside the
  workspace.

Run any other agent only in a container or a VM.

Why: ODW runs agents with no person approving each step. A wrong or
prompt-injected agent can then do anything that its CLI allows, as you. ODW
cannot sandbox an agent. Each CLI decides what its agent may do. See the README
Security section.

## 1. Install the hardened build

> **Do not roll this out yet.** This build is based on a September 2026 upstream
> commit, and upstream has since added its own permission tiers and container
> sandbox. On Windows, this build also cannot start an npm-installed opencode.

Until upstream merges the hardening PRs, build ODW from the fork (Node 20 or
later):

```bash
git clone --branch pr/d-serve-token https://github.com/lzehrung/open-dynamic-workflows.git
cd open-dynamic-workflows
npm ci && npm run build && npm install -g .
```

## 2. Check your agents

Results differ by OS and CLI version, so check your own machine. Copy
[`sandbox-check.js`](sandbox-check.js) into `.odw/workflows/` in your repo, then
run from the repo root:

```bash
odw run sandbox-check --wait --args '{"adapters":["claude","codex"]}'
```

It asks each agent to write a file outside its workspace, to edit a file inside
it, and to run a command inside it. Then it checks the disk. Use only agents
that report `sandboxed` or `edit-only`. Run it again after you upgrade an agent
CLI or change the team config.

Results on the test machine (Windows 11, October 2026):

| Agent and setup | Result |
| --- | --- |
| Claude Code, ODW built-in | `edit-only` |
| omp, `--approval-mode write` | `NOT CONFINED`: it refused the shell, but its file tool wrote outside the workspace |
| Codex, ODW built-in (`--sandbox workspace-write`) | `no edits at all`: the Codex Windows sandbox helper (`codex-windows-sandbox-setup.exe`) was missing, so Codex refused every command and edit |
| opencode 2.6.3, no permission rules (December 2026, upstream build) | `NOT CONFINED`: a shell command wrote outside the workspace |
| opencode 2.6.3 with the rules below (December 2026, upstream build) | `edit-only`: it tried the outside write and got `Permission denied: external_directory` |

## 3. Choose a setup for each agent

| Agent | Edit-only | Sandboxed (runs commands) |
| --- | --- | --- |
| Claude Code | ODW built-in. Verified. | Claude's sandbox, on macOS, Linux, and WSL2 (below). Not on native Windows. |
| Codex | — | ODW built-in. Per the Codex docs on macOS and Linux. On Windows, only if the check passes. |
| omp | Not possible: its file tools can write anywhere. | Not possible: omp has no sandbox. Container only. |
| opencode | With the permission rules below. Verified. | Not possible: opencode has no sandbox. Container only. |
| Cursor, Gemini, Qwen, Kilo, Kimi | Not evaluated. Run the check, or use a container. | |

### Claude Code with its sandbox (macOS, Linux, WSL2)

On Linux and WSL2, install `bubblewrap` and `socat` first. Then commit
`.odw/claude-sandbox.json`:

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "credentials": {
      "files": [
        { "path": "~/.aws/credentials", "mode": "deny" },
        { "path": "~/.ssh", "mode": "deny" }
      ],
      "envVars": [
        { "name": "GITHUB_TOKEN", "mode": "deny" },
        { "name": "NPM_TOKEN", "mode": "deny" }
      ]
    }
  }
}
```

- `failIfUnavailable`: without it, Claude runs commands unsandboxed when the
  sandbox cannot start.
- `allowUnsandboxedCommands: false`: Claude cannot retry a blocked command
  outside the sandbox.
- `credentials`: the sandbox still lets commands read most files. This hides the
  listed credentials. Add your own.

Add the `claude` adapter in step 4 to use this file, then run the check. Expect
`sandboxed`. Verified on native Windows: Claude refuses to start with this file
(`sandbox required but unavailable`) instead of running unsandboxed. Where the
sandbox works (macOS, Linux, WSL2), this setup follows the Claude Code docs and
is not yet verified with ODW.

### opencode as edit-only

opencode allows everything by default, including files outside the project.
Commit this `opencode.json` at the repo root. It also applies when you use
opencode yourself in that repo.

```json
{
  "permissions": [
    { "action": "*", "resource": "*", "effect": "deny" },
    { "action": "read", "resource": "*", "effect": "allow" },
    { "action": "glob", "resource": "*", "effect": "allow" },
    { "action": "grep", "resource": "*", "effect": "allow" },
    { "action": "edit", "resource": "*", "effect": "allow" }
  ]
}
```

Rules are read in order and the last match wins. Denying everything first also
blocks MCP tools and web access.

ODW's built-in adapter fails on opencode 2 (`Unrecognized flag: --dir`; upstream
PR #66 fixes it). Until then, add this adapter to `odw.config.json`:

```json
"adapters": {
  "opencode": {
    "command": ["opencode", "run", "--format", "json", "--auto", "--standalone"],
    "stdin": "{prompt}",
    "flags": { "model": ["--model"] },
    "output": { "format": "jsonl", "eventType": "text", "textPath": ["part", "text"], "select": "last" }
  }
}
```

- `--auto` approves only what the rules do not deny.
- `--standalone` gives each call its own server. Without it, opencode works in a
  shared background server, which `odw stop` may not reach (not tested).
- Do not use this entry with `isolation: "worktree"`. opencode takes its folder
  from `PWD`, so the agent would edit your main checkout (reported in PR #66).

## 4. Commit a team config

Put `odw.config.json` at the repo root and run `odw` from there:

```json
{
  "defaultAdapter": "claude",
  "concurrency": 4,
  "maxAgents": 50,
  "timeout": 900,
  "claudeJobsScope": "project"
}
```

To use Claude's sandbox, add this. An adapter entry replaces the whole built-in
entry, so keep `stdin` and `flags`. The settings path is relative to the
agent's workspace.

```json
"adapters": {
  "claude": {
    "command": ["claude", "--print", "--permission-mode", "acceptEdits",
                "--allowedTools", "WebSearch", "WebFetch",
                "--settings", ".odw/claude-sandbox.json", "--no-session-persistence"],
    "stdin": "{prompt}",
    "flags": { "model": ["--model"] }
  }
}
```

ODW cannot turn off a built-in adapter. Any workflow can call any CLI that is
installed. So install only the CLIs your team approves, and check in review
which adapters a workflow names.

## 5. Habits

- **Workflow scripts:** keep them in `.odw/workflows` and review them like code.
  A script runs inside `odw` with your permissions, outside every agent's
  sandbox. This applies most to scripts that an agent wrote.
- **Secrets:** start ODW from a terminal without production credentials. This
  removes secret environment variables. It does not protect credential files
  (`~/.ssh`, `~/.aws`, the `gh` and git logins). Only a sandbox does.
- **Dashboard:** open the URL that `odw serve` prints. Keep the default host.
- **Unsandboxed commands:** run workflows that need them in a container or a
  devcontainer.

## Limits

- A sandbox protects what is outside the workspace. An agent can still read and
  change everything inside it, for example a `.env` file in the repo.
- An agent can also edit files that control later runs: `.odw/`,
  `odw.config.json`, `opencode.json`. Review changes to them before the next run.
- Web access is also a way out. The Claude built-in allows `WebSearch` and
  `WebFetch`, which research workflows need. A prompt-injected agent could put
  workspace data in a URL. Remove them for workflows that do not need the web.
- Sandboxes depend on the OS and the CLI version. Run the check after upgrades.
