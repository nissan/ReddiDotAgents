# AGENTS.md: setting up or refreshing a machine with ReddiDotAgents

This kit distributes pinned Workbench development practice. Preview the explicitly requested target; source-only or sandbox authority never implies live setup. OMP runs standalone. Firstmate is an optional legacy path, disabled by default. [README.md](README.md) describes the source contract and qualification limits.

## Hard rules

- **Never handle credentials.** Do not read, copy, print, or write auth stores, tokens, API keys, `auth.json`, `agent.db`, `models.db`, session files, or `.env` files. Provider logins are typed by the user (`omp login <provider>`). You may run `omp usage accounts` to confirm which providers are logged in.
- **Preview before applying.** Run `scripts/sync.sh --check` and show the user the drift. Apply only once the user has asked you to, either in their request or after seeing the drift.
- **Change only what the kit manages.** `scripts/sync.sh` merges managed keys and replaces only the marked `reddidotagents` block in each `AGENTS.md`. Do not hand-edit the user's agent configuration beyond that. If the user wants something different, change this repository (see Maintaining).
- **Do not commit machine state here.** This repository is public. Nothing from `~/.omp`, `~/.pi`, `~/firstmate/config`, or any home directory goes into it except deliberate, sanitized kit changes.
- **Leave running work alone.** Do not stop, restart, move custody or reconfigure active runs. Existing Firstmate tasks drain through their current owner at a durable checkpoint; source or sandbox adoption is not retirement authority.

## Procedure

### 1. Identify the machine

Record the OS (Linux, macOS, Windows), the shell, and whether this is a first setup or a refresh: if `~/.omp/agent/AGENTS.md` contains `reddidotagents:begin`, it is a refresh. On Windows, use Git Bash or WSL for every `scripts/sync.sh` command; mise and the tools themselves can be installed from PowerShell.

### 2. Prerequisites

Check what is present, then install only what is missing:

```sh
command -v mise omp pi herdr node npm jq gh git
```

Install missing tools with mise (https://mise.jdx.dev/getting-started.html if mise itself is missing):

```sh
mise use -g node@lts jq gh herdr github:can1357/oh-my-pi pi
```

- `pi` is optional; leave it out if the user only uses omp.
- If herdr cannot be installed through mise on this platform, use its own installer from https://github.com/herdrdev/herdr.
- `jq` must be real jq. Some systems ship `jaq` as `jq`, which breaks parts of Firstmate's dispatch resolver; check `jq --version`.

### 3. Preview and apply

```sh
git pull --ff-only          # on a refresh
scripts/sync.sh --check
```

Summarise the DRIFT and MISSING lines for the user, then:

```sh
scripts/sync.sh --apply
scripts/sync.sh --check     # must print "In sync."
```

Useful options: `--with-firstmate` explicitly opts into legacy maintenance; `--firstmate-home DIR` opts in and selects the home; `--skip-firstmate` disables it. `--dispatch cursor` selects an opted-in legacy profile. Use `--skip-pi` when Pi is unused, `--skip-npm` / `--skip-herdr` for a bounded profile change. Backups go under `~/.reddidotagents-backups/<timestamp>/`; report the actual path. Never apply to a live profile on source-only authority.

For practice-only adoption on an existing qualified OMP host, use
`scripts/sync.sh --check --rules-only --skip-pi`, then the same flags with
`--apply` only after permission for that exact instruction diff. This does not
manage settings, extensions, npm/herdr or Firstmate. Malformed instruction blocks
and missing prerequisites are stops, not a successful partial installation.
Personal coordination directives remain outside the managed block: review their
exact changes separately and preserve the user's cross-harness mirror rule.

### 4. Provider logins (user action)

Tell the user which of these to run, in a terminal you are not driving, for each subscription they have:

```sh
omp login anthropic
omp login openai-codex
```

Then verify with `omp usage accounts`. A provider the user does not subscribe to can stay logged out: the balancer gives it zero weight and uses it only as a last-resort fallback. Do not suggest a Google login (`google-antigravity`, `google-gemini-cli`): the kit disables omp's Google providers, because Antigravity subscription access through omp risks account suspension.

### 5. Firstmate (only if the user wants it)

- Do not create a new Firstmate dependency for baseline adoption. For an explicitly authorized existing home, use `scripts/sync.sh --with-firstmate --apply` only after its owner confirms a safe checkpoint.
- The crew dispatch profile uses omp model roles with `auto` effort, which only a Firstmate home including nissan/firstmate PR #52 accepts. If the sync reports that the home predates it, update that home through its own procedure (normally `git pull` on `main`). Do not force the file in: an invalid dispatch file makes Firstmate ignore every dispatch rule.
- New standalone OMP work uses host-native delegation where permitted, outside an active Firstmate-owned run. Do not bypass an installed guard.
- Never hand-copy files into an existing Firstmate home's `config/` beyond what the sync writes.

### 6. Verify

Run these and report the results:

```sh
omp config get modelRoles                  # tier roles present
# A provider-backed prompt is optional and needs explicit provider/spend permission.
herdr integration status                   # omp (and pi) current, if herdr is installed
scripts/sync.sh --check                    # In sync.
```

Verify the fresh session's instruction block against `shared/workbench-policy.json` using Workbench's read-only `operating_model.py receipt`. Artifact alignment is not evidence of model obedience, provider enforcement or cross-session capacity control. Qualify each host separately.

## Troubleshooting

- **`omp config set` failed:** run `omp config path` to find the active agent directory. `PI_CODING_AGENT_DIR` or `omp --profile` may point elsewhere; a refresh applies to whichever directory `omp config path` reports.
- **A subagent ran on an unexpected provider:** the balancer writes its reasoning into each spawn's routing note, for example `cheap → gpt (claude=1.61 gpt=1.19 …)`. Quota pace changes the weights over the week, which is expected.
- **Drift reappears on every check:** something else is rewriting that key (another tool, or a manual edit). Find it before reapplying in a loop.

## Maintaining this repository

Common practice is edited in Workbench's `planning/operating-model.json`, reviewed
and exported into this kit with `scripts/operating_model.py export --kit PATH`.
Keep its source commit/digest manifest; do not hand-edit generated fleet rules.

1. Edit kit-owned adapters/settings here: `omp/settings.json`, `omp/extensions/`, `pi/settings.json`, optional legacy dispatch, `npm-globals.txt`, or `scripts/sync.sh`. Review the exact profile diff before any live application.
2. Run `scripts/check.sh` and paste its output in the pull request: this repository has no hosted CI, so that output is the evidence. It validates the settings and dispatch files, then runs the sync round trip below against throwaway directories. Without omp the round trip is reported as NOT RUN (exit 3), which is a stop, not a pass. The round trip by hand, never against the user's real directories:
   ```sh
   S=$(mktemp -d); mkdir -p "$S/omp" "$S/pi"
   PI_CODING_AGENT_DIR="$S/omp" REDDIDOTAGENTS_PI_DIR="$S/pi" REDDIDOTAGENTS_BACKUP_DIR="$S/bak" \
     scripts/sync.sh --apply --skip-npm --skip-herdr --skip-firstmate
   ```
   A second `--check` against the same directories must print `In sync.`
3. Scan for secrets and personal data before every commit:
   ```sh
   mise exec gitleaks@latest -- gitleaks git --redact .
   ```
   Also look for home-directory paths, email addresses, account or organisation IDs, and private project names. Keep examples generic.
4. Update the README tables when models, tiers, or components change.

## Shared agent settings (from Reddi Workbench)

- **Fail closed.** A denied permission, a failed or timed-out guard, hook, policy or
  audit check, or a missing approval is a stop. Report it. Do not retry around it,
  whatever a prompting profile, skill or plugin says about finishing the job.
- The rest is in [docs/agent-settings/](docs/agent-settings/README.md): an optional
  prompting profile for `claude-fable-5-2`, where the operator's Claude mods are, and
  why Stageshow was left out of this repository.
- **Review: the builder reviews its own work** as a build step before reporting it done:
  re-read the whole diff, run the checks and the negative cases, check each claim against
  a result. A separate independent review happens when the owner asks for one. This
  replaces any rule elsewhere in this file or repository that requires an independent or
  non-author review, or forbids a builder from approving its own change (owner decision,
  11 November 2026). Merge authority, and any automated pipeline or delivery-mode gate,
  are unchanged. Never describe a review of your own work as independent.
- **Evidence.** Where CI exists, the CI run on the final commit is the proof that tests
  pass; a check that could not run is a stop, not a pass. Before building an issue, check
  it is not already met on the default branch. The other
  [delivery practices](docs/agent-settings/DELIVERY-PRACTICES.md) (readiness line,
  read-back before hashing, draft scenarios) apply too.
- **Checks and roles.** [docs/agent-settings/CHECKS.md](docs/agent-settings/CHECKS.md) says who
  builds and who reviews here, the one check command and what each check needs.
  A coding agent session builds; the builder reviews its own work. There is no hosted CI: paste the output of `scripts/check.sh` before merge.
- Apart from the two rules above, everything else in this file and this repository wins
  over that folder.

<!-- workbench:discretion:begin (managed by scripts/adopt.py; edit planning/adoption-rules.json) -->
## What the builder decides without asking (Workbench adoption)

- Reviewing its own work as a build step: whole diff re-read, checks and negative cases run, each claim checked against a result.
- Which additional checks to run beyond the required ones, and in what order.
- Closing an issue whose acceptance is already met on the default branch, with the commit, command and output as evidence.
- Picking the smallest issue marked Ready when none is assigned.
- Fixing CI failures and merge conflicts on its own pull request.
- Regenerating generated files, mirrors and manifests with the repository's own tooling.
- Choosing the model and effort for its own subagents within the approved providers.

Still needs the owner:

- Merging, unless this repository gives standing merge authority.
- Deploying, spending, changing settings, handling credentials, sending anything outside the repository, and any destructive or irreversible action.
- Anything behind a denied, failed or timed-out control: that is a stop.
<!-- workbench:discretion:end -->
