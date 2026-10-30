# Upstream issue drafts

Drafts for `xz1220/open-dynamic-workflows`. Not filed yet.

## 1. Let users keep secrets out of agent CLI environments

**Problem**

- Every agent CLI that odw starts gets the whole environment of `odw`: cloud
  credentials, `GITHUB_TOKEN`, and other vendors' API keys.
- The built-in adapters auto-approve tool use, and research workflows read web
  content. A prompt-injected agent can read those variables and send them out,
  with no human in the loop.
- One workflow starts CLIs from several vendors, and each one gets every
  vendor's keys.

**Why odw is the right place**

- odw starts every agent, on every platform, and builds its environment. A
  harness can filter what it passes to its own tools, but its own process
  already holds every variable.
- Harness filters are partial. Codex's `shell_environment_policy` covers the
  shell commands that Codex runs, not the Codex process. The other built-ins
  document no such filter.
- The workarounds are weak: `env -u NAME` in `command` works on POSIX only, and
  starting odw from a clean shell removes everything or nothing.

**Proposal**

Let an adapter's existing `env` map take a boolean as well as a string:

| Value | Meaning |
| --- | --- |
| `"text"` | Set the variable (today's behavior). |
| `false` | Do not pass the variable. |
| `true` | Pass the host value. Useful only with `"*": false`. |

The key `"*"` sets the default for every variable that is not listed. It is
`true` unless set:

```jsonc
// Remove two secrets, pass the rest:
"env": { "AWS_SECRET_ACCESS_KEY": false, "GITHUB_TOKEN": false }
// Remove anything that looks like a secret, but keep this CLI's own key:
"env": { "*_KEY": false, "*_TOKEN": false, "*SECRET*": false, "OPENAI_API_KEY": true }
// Pass only what the CLI needs:
"env": { "*": false, "PATH": true, "HOME": true, "ANTHROPIC_API_KEY": true }
```

- It extends an existing field. No new config key, and existing configs keep
  working: every value in them is a string.
- A key with `*` is a pattern; `*` matches any run of characters. Patterns
  match without case on every platform, so `*_KEY` also removes `api_key`.
  Exact names match without case on Windows only (`Path` = `PATH`).
- Precedence: an exact name wins. Otherwise, if any matching pattern is
  `false`, the variable is not passed (deny wins). Otherwise `"*"` decides. So
  the second example passes `OPENAI_API_KEY` and removes every other `*_KEY`.
- odw ships no default patterns: a pattern such as `*_KEY` would also remove
  the key that each CLI needs to authenticate.
- With `"*": false`, odw still finds the executable with its own `PATH`, so a
  short list does not stop the launch. The CLI itself may need more variables
  (for example `USERPROFILE`, `APPDATA`, `SystemRoot` on Windows), and the docs
  must say so.
- A top-level `env` with the same shape could set a default for all adapters
  later. It is not needed for the first step.
- Estimate: about 80 lines plus tests, patterns included. A tested policy implementation exists
  on the fork (`hardening/integration`, commit `48e555e`), with the same
  semantics in a different shape.

## 2. Stricter permission defaults for the built-in adapters

The built-ins favor "works out of the box". This table shows what a
least-privilege default could look like. Each change needs a real run, because
an agent that cannot run commands can fail a workflow that needs tests or
builds.

| Built-in | Today | Stricter option | Status |
| --- | --- | --- | --- |
| `codex` | `--sandbox workspace-write` | Already sandboxed. `--sandbox read-only` for review-only roles. | On Windows the sandbox needs `codex-windows-sandbox-setup.exe`. It was missing on the test machine, so Codex refused every command and edit (fails closed). |
| `claude` | `--permission-mode acceptEdits`, web tools allowed | No change for edit-only use. To run commands: Claude's sandbox with `failIfUnavailable` and `allowUnsandboxedCommands: false` (macOS, Linux, WSL2). | Edit-only verified on Windows: no shell, no writes outside the workspace. Sandbox per the Claude Code docs, not tested with ODW. |
| `omp` | `--approval-mode yolo` | `--approval-mode write` blocks the shell, but is not confinement. | Verified: in `--print` mode it refuses the shell, but its file tool wrote outside the workspace. omp has no sandbox. |
| `cursor` | `--force --trust` | Add `--sandbox enabled`, or use `--auto-review` instead of `--force` | Flags from `agent --help`. Not tested. |
| `gemini`, `qwen` | `--approval-mode auto_edit` | Add `--sandbox` | CLI not installed here. To verify. |
| `opencode` | `--auto` | `"permission": { "bash": "deny", "external_directory": "deny" }` in `opencode.json` | From opencode's docs. CLI not installed here. |
| `kilo` | `--auto` | To research | CLI not installed here. |
| `kimi` | none | To research | CLI not installed here. |

`docs/plans/sandbox-check.js` measures this per machine: it asks each adapter
to write outside and inside its workspace and to run a command, then checks the
disk.

Question for the maintainer: should the built-in defaults favor "works out of
the box" or "least privilege that still edits files"?

## 3. A capability report for workflow scripts

A workflow script runs inside odw with your permissions. A person who runs a
script that an agent wrote should see, before it runs, what the script uses
besides the odw primitives.

**Proposal**

- `odw workflows inspect <name|file>` prints the capabilities that the script
  uses directly, with line numbers. For example:

  ```text
  review.js uses, besides odw primitives:
    process.env       line 12
    fetch             line 30
  A report is not a sandbox: a script can hide what it uses.
  ```

- Implementation: the loader already masks strings, comments, and regex
  literals, and `scanDualCompat` already scans the masked source with a table
  of patterns. The report is one more table: `process`, `require`,
  `globalThis`, `global`, top-level `this`, `eval`, `Function`, `fetch`,
  `import`, `WebAssembly`, `constructor`, `__proto__`. Adding a capability is
  one row. No parser and no new dependency.
- Accuracy:
  - Direct uses outside strings and comments are found reliably.
  - A local variable with a listed name, for example `const fetch = ...`, is
    reported too. That errs on the safe side.
  - Deliberate hiding, such as building `"constructor"` from parts, is not
    found. No static check can find it in JavaScript. So the report never says
    "safe". It says what it found, and the fixed last line says what it is not.

**Risk tiers**

| Tier | Names | Meaning |
| --- | --- | --- |
| Dynamic code | `eval`, `Function`, `constructor`, `__proto__` | The script builds code at run time. The report cannot say what that code does. |
| Host access | `process`, `require`, `globalThis`, `global`, top-level `this`, `fetch`, `WebAssembly` | The script reaches the machine or the network directly, not through agents. |

**Enforcement: opt-in, never an interactive prompt**

- Default: report only. `odw run` prints one stderr line when a script has a
  dynamic-code finding, and the run continues.
- Opt-in (`"scriptUses": "declared"` in `odw.config.json`): a script must list
  what it uses in `meta.uses`, for example `uses: ["process"]`. odw refuses to
  start a script whose report finds an unlisted use, and the error names it.
  The declaration sits at the top of the script, so a reviewer sees it in a
  diff.
- No prompt: odw often runs with no person at the terminal (`--detach`, the
  worker, agents that call `odw run`, CI). A prompt would hang there or be
  skipped. A declaration works the same everywhere.
- Limits: an agent that writes a script can also write `meta.uses`. A script
  can reach `Function` without any listed name, for example through
  `Object.getOwnPropertyDescriptor` and a key built from parts. So this mode
  stops accidents and makes intent visible. It is not a boundary, and the docs
  must say so.
