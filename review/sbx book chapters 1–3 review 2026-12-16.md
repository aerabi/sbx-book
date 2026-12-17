# Chapters 1–3 mostly hold up, but 5 claims need fixing

First-pass technical review of [aerabi/sbx-book#4](https://github.com/aerabi/sbx-book/pull/4) (head `322326b`), covering chapters 1–3, the book's kits and helper scripts. Checked against `docker/sandboxes` main (2026-12-16, after v0.57.0-rc1), the generated CLI reference in `docs/yml`, the published Codex and shell kits and the `docker/sbx-releases` notes. Latest stable release: **v0.56.0** (2026-12-09). The book was tested on v0.51.0 to v0.54.1.

Most drift comes from v0.55–v0.57: cloud policy moved to Docker governance, the TTL cap changed, Codex now ships two agent-context versions, and the shell agent became a published kit.

**30**findings, 5 of them must-fix

Ch. 1 · 8

1 2 5

Ch. 2 · 9

1 4 4

Ch. 3 · 13

3 4 6

Must fix: wrong or breaks a step Should fix: outdated or misleading Nuance

[Must fix](#must) [Chapter 1](#ch1) [Chapter 2](#ch2) [Chapter 3](#ch3) [Not verifiable](#unverified)

## Must fix before the next early-access release

Each of these tells readers something false on current sbx, or breaks a step.

| Where | Problem | Fix |
| --- | --- | --- |
| Ch. 1, L222, 241; Dockerfile L1 | **Base image `docker.io/sbx/shell-image:latest` is not "the shell sandbox image".** Since v0.51.0 the `shell` agent is the published kit `docker.io/sbx/shell:latest`, a DHI Debian 13 image with a Docker engine and apt sources for `deb.debian.org` and `dhi.io`. `sbx/shell-image` is a different artifact: Ubuntu 26.04 with no Docker engine. So `christmas-tools:2` is not the Debian environment from L106. The L254 note about package mirrors names the wrong hosts (Ubuntu needs `ports`/`archive.ubuntu.com`), and Chapter 2 inherits the same base-image argument.  sandboxlib/agentcatalog/catalog.go:64 `Template: publishedKitRef("shell")`; tests/cli-plugin/common/helpers.go:348 ("sbx/shell-image, a distinct artifact from the sbx/shell kit"); image labels `com.docker.sandboxes.base=ubuntu:26.04` vs `dhi.io/debian-base:trixie` | Use `ARG BASE_IMAGE=docker.io/sbx/shell:latest` and re-test `create --template … shell`. A derived image of the kit has not been tested end to end. |
| Ch. 2, L143–157 | **The derived Codex workload is likely rejected by today's Codex kit.** The published Codex kit (0.177.4) now offers both `agent-context@1` and `agent-context@2`. `prepare-book-codex.py` copies both into `build/book-codex/kit.yaml`, and the kit spec rejects authored source that selects both: "agent-context: selected @1 and @2 requests cannot compose". Published descriptors are exempt, so plain `codex` + mixin still works.  vendor/github.com/docker/sandbox-kit-spec/v3/spec/validate.go:816 (skipped only when `declarationsOnly`); script output contains both capabilities. Not built end to end. | Re-run L151–157 against the current kit. Have the script drop one agent-context version, or move the mixin to `agent-context@2`. |
| Ch. 3, L38, 143 | **"TTL … at most 24 hours from creation" / "No extension goes beyond 24 hours from creation."** This is wrong and was corrected in sbx itself. The server counts the limit from the sandbox's *last start* and sets the maximum per environment or account. The old CLI computed "24h from creation" on its own. Since v0.55 some accounts can also use `--ttl none` (with `--on-timeout stop`).  commit 77e34149a5 "fix(cloud)!: print only the deadline in sbx --cloud ttl"; docs/yml/sbx_ttl.yaml, sbx_create.yaml (--ttl) | "TTL, default typically 1 hour; the server caps extensions per account; some accounts allow `--ttl none`." |
| Ch. 3, L40, 45 | **"Network policy: Hosts only" / "the cloud policy cannot see methods or paths".** Outdated since v0.55. Per-sandbox HTTP rules exist (`sbx --cloud policy allow network --sandbox X --method …`) where the deployment enables them. They are refused on Docker-governance accounts, and kit L7 rules and schedules still can't use them.  docs/yml/sbx_policy_allow_network.yaml:51; cli-plugin/commands/policy_http_cloud.go:32; sandboxlib/sbxdispatch/governance_netpolicy_cloud.go:191; sandboxlib/cloudlaunch/inputs.go:684-688 | Change to "Hosts only, except per-sandbox HTTP rules where enabled". Part B still holds: kits and schedules get hosts only. |
| Ch. 3, L45–47 | **Account cloud policy framing ("my account policy said deny-all", "policy rules you added").** Since v0.55 the account-level `sbx --cloud policy` commands edit the Docker governance policy, **which also applies to local sandboxes**. v0.56 migrates legacy cloud policy into governance, and governance allowlists have no deny-all mode. A reader who runs account-level `--cloud policy allow` may widen their local sandboxes too.  v0.55.0 release notes "Cloud network policy in Docker governance"; v0.56.0 notes; governance_netpolicy_cloud.go:41-42 | Rewrite the paragraph: per-sandbox rules come from `--allow-network`/`--deny-network` at creation, and account rules are governance rules shared with local sandboxes. Re-test the L47 observation on v0.56. |

## Chapter 1, Docker Sandboxes 101

`chapters/ch01-sbx-101.md`, `sbx-template/Dockerfile`

| Sev. | Line | Claim and finding | Suggested change |
| --- | --- | --- | --- |
| Must fix | 222, 241; Dockerfile L1 | **Base image `docker.io/sbx/shell-image:latest` is not "the shell sandbox image".** Since v0.51.0 the `shell` agent is the published kit `docker.io/sbx/shell:latest`, a DHI Debian 13 image with a Docker engine and apt sources for `deb.debian.org` and `dhi.io`. `sbx/shell-image` is a different artifact: Ubuntu 26.04 with no Docker engine. So `christmas-tools:2` is not the Debian environment from L106. The L254 note about package mirrors names the wrong hosts (Ubuntu needs `ports`/`archive.ubuntu.com`), and Chapter 2 inherits the same base-image argument.  sandboxlib/agentcatalog/catalog.go:64 `Template: publishedKitRef("shell")`; tests/cli-plugin/common/helpers.go:348 ("sbx/shell-image, a distinct artifact from the sbx/shell kit"); image labels `com.docker.sandboxes.base=ubuntu:26.04` vs `dhi.io/debian-base:trixie` | Use `ARG BASE_IMAGE=docker.io/sbx/shell:latest` and re-test `create --template … shell`. A derived image of the kit has not been tested end to end. |
| Should fix | 35, 122 | **"sbx version v0.51.0" / "In the v0.51.0 CLI".** Current stable is v0.56.0. Clone mode is still described correctly, but two things changed. Since v0.54 the host fetches through the daemon socket (`sandbox-<name>` remote), so the sandbox must be running. Since v0.55 the `clone.originFromSource` setting lets the sandbox `git fetch origin` to get host commits. | Drop the version pin, or name the tested version once in Technical Requirements. |
| Should fix | 243–254 | **Build, then `docker image save`, then `sbx template load`.** This still works, and sbx does not use the host image store. But it is no longer the only route: a v3 source kit (a directory with a `*.dockerfile` that carries a `# kit:` descriptor) is built automatically by `sbx create ./dir`. It uses host Docker if available and falls back to the `sbx-kit-builder` sandbox, then imports the result, with no manual save/load.  sandboxlib/kit/source_v3.go:294-345; cli-plugin/commands/kit_source_builder.go:82-125 | Keep the exercise and add a forward pointer to kits. |
| Nuance | 192 | `--pull never` on a saved snapshot is redundant. The default is already "never" for local snapshots (label `com.docker.sandbox.local-snapshot`). It is required for the loaded tar at L250, because the default there is `always`.  docs/yml/sbx_create.yaml (pull); sandboxd/pkg/server/local_snapshot.go:16-34 | Optionally keep it only at L250 and explain why. |
| Nuance | 96 | "The final dot explicitly shares the current directory." For `create` the path is required: without it there is no workspace mount. Only `run` defaults to the current directory. | "The final dot shares the current directory; `create` mounts nothing without it." |
| Nuance | 146 | "the `sources.list` file": the shell kit uses deb822 files, `/etc/apt/sources.list.d/debian.sources` and `dhi.sources`. There is no `sources.list`. The URL at L137 is correct. | "its apt source files are configured …" |
| Nuance | 139 | "`apt update` will fail with a network error." The proxy answers blocked plain-HTTP requests with 403, so apt likely shows `403 Forbidden`.  sandboxd/pkg/proxy/proxy_goproxy.go:1007-1011 | "… will fail to fetch the package lists (403 Forbidden)." |
| Nuance | 37 | `sbx daemon start` is correct, but most commands (including `policy init` and `create`) start the daemon themselves. Only `diagnose` and `login` don't, which is why diagnose shows it as down on a fresh install.  cli-plugin/commands/root.go:66-80, 623-665 | One sentence saying it is usually unnecessary. Optionally mention `sbx policy log` at L106 to see why a request was blocked. |

Confirmed correct (14)

- `sbx --version`, `login`, `diagnose`
- `policy init allow-all|balanced|deny-all`; re-init error points to `policy reset`
- `policy ls [SANDBOX]`, `policy check network [--sandbox] host:port`
- `sbx create --name X shell .` and `sbx run --name X` to re-attach
- Workspace mounted read-write by default
- Blocked HTTPS answered with HTTP 403 by the proxy
- Shell OS is Debian 13 (DHI)
- `--clone`: host repo read-only at `/run/sandbox/source`, private clone, `sandbox-<name>` remote
- apt sources `deb.debian.org` and `http://dhi.io/deb/debian/main`
- `policy allow network --sandbox X 'a,b'`
- `template save` (prompts to stop if running), `template ls`, `template load`
- sbx does not use the host image store
- Local sandbox is a microVM with its own kernel
- Host `docker build` is not subject to sandbox policy

## Chapter 2, Sandboxes, AI Agents, and Kits

`chapters/ch02-ai-agent.md`, `kits/hello-mixin`, `kits/book-github`, `scripts/prepare-book-codex.py`

| Sev. | Line | Claim and finding | Suggested change |
| --- | --- | --- | --- |
| Must fix | 143–157 | **The derived Codex workload is likely rejected by today's Codex kit.** The published Codex kit (0.177.4) now offers both `agent-context@1` and `agent-context@2`. `prepare-book-codex.py` copies both into `build/book-codex/kit.yaml`, and the kit spec rejects authored source that selects both: "agent-context: selected @1 and @2 requests cannot compose". Published descriptors are exempt, so plain `codex` + mixin still works.  vendor/github.com/docker/sandbox-kit-spec/v3/spec/validate.go:816 (skipped only when `declarationsOnly`); script output contains both capabilities. Not built end to end. | Re-run L151–157 against the current kit. Have the script drop one agent-context version, or move the mixin to `agent-context@2`. |
| Should fix | script | **`prepare-book-codex.py` is out of step with the current kit.** `FROM dhi.io/codex:{version}` could not be confirmed (anonymous pull fails); the kit is published as `docker.io/sbx/codex:<version>`. Package lists now appear twice (`deb/…` and `com.docker.kit.deb/…`), and the filter removes only the first copy. `codeload.github.com` and `release-assets.githubusercontent.com` survive because they are not in `GITHUB_HOSTS`. | Base on `docker.io/sbx/codex` pinned by digest, filter both package prefixes, and decide whether the two GitHub download hosts should stay. |
| Should fix | 143 | **"Allow rules can accumulate … this mixin alone would not narrow it."** Allows do union. A host one kit grants outright stays unbounded, and Codex grants `api.github.com` and `github.com` outright. But the mixin's **denies still apply**: `github.com`, `uploads.github.com`, DELETE/PATCH, and `/graphql`. What stays open with plain `codex` is PUT to other paths, POST issues, POST git/refs and PUT pulls/N/merge.  sandboxlib/kit/compose.go:704-708; sandbox-kit-spec merge.go:1026-1031, 1097-1140 | "The mixin's deny rules still apply, but its allow rules can't take away the workload's blanket `api.github.com` grant." |
| Should fix | 182, Ex. 4 | **Credential binding.** The behavior is right, but the quoted text is partial. The real note is "Note: no binding authorizes github, openai — the credential was not injected. Create a binding (re-run interactively, or edit \~/.config/sbx/credentials.yaml) to use it." Bindings apply only to kits Docker didn't publish; plain `codex` is trusted with no prompt. The prompts fire here because both the workload and the mixin are local. The path is platform-specific: `$XDG_CONFIG_HOME/sbx/credentials.yaml`, otherwise `~/.config/…`, and `%APPDATA%\sbx\credentials.yaml` on Windows.  sandboxlib/sbxcreate/request.go:474-485; sandboxd/pkg/credauth/resolve.go (IsFirstParty); vendor/…/sbx-kits-contrib/spec/bindings/load.go:20-45 | Say "for kits Docker didn't publish" and give the per-platform path. |
| Should fix | 44 | "In v0.51.0, this OAuth credential is global." This is still true on main (`--oauth` is "openai/global only"), so the version qualifier makes it sound temporary. The API key, unlike OAuth, can be scoped with `--sandbox`.  cli-plugin/commands/credential_store.go:421 | Drop "In v0.51.0" and note that API keys can be per-sandbox. |
| Nuance | 103, 156 | `--kit` is marked experimental and accepts only mixins (directory, ZIP, git or OCI). A local workload directory as the agent argument (`./build/book-codex`) is supported.  docs/yml/sbx_create.yaml | Mention that `--kit` is experimental. |
| Nuance | 104–109 | The hello-mixin check is correct and doesn't send requests, but `example.org` is probably denied by a deny-all policy anyway. The second check then doesn't show the mixin's deny doing anything. | Check a method the mixin excludes instead, for example `--method POST https://example.com/`. |
| Nuance | 169 | `-t "$(gh auth token)"` is valid. The documented alternative `--command 'gh auth token'` resolves the token on the host when it is used, so no copy is stored. | Optional: mention `--command`. |
| Nuance | 216, 228 | Versions in "my run" notes (sbx v0.54.1, Codex 0.172.0) are fine as dated notes. Note that the kit changes since then caused the first two findings above. | Keep these as dated notes. |

Confirmed correct (10)

- Kit headers: `# syntax=docker/sandbox-kit:3`, `schemaVersion: "3"`, `kind: mixin` (kinds: workload, mixin, set)
- Both book kit.yaml files decode and pass `ValidateRaw` with no warnings
- network-policy@2: hosts/methods/paths, string shorthand in deny, `/**` globs, paths require methods
- Deny wins over allow, also across kits
- credential@1 fields incl. `optional`, `proxyManaged`, `inject`; agent-context@1 `contentFile`
- `/usr/share/sandbox/kit/codex/kit.yaml` exists; Codex ships `gh`, git and a Docker engine
- `policy check http` evaluates without sending
- `sbx exec`, `policy log`, `policy ls --wide`, `rm`, `secret set github --sandbox -t`
- Authenticate before create: the Codex hook writes its config once, at create time
- Proxy-managed credentials are not exposed to the guest

## Chapter 3, Agents That Work While You're Away (new in PR #4)

`chapters/ch03-cloud.md`, `tasks/release-watch.md`

| Sev. | Line | Claim and finding | Suggested change |
| --- | --- | --- | --- |
| Must fix | 38, 143 | **"TTL … at most 24 hours from creation" / "No extension goes beyond 24 hours from creation."** This is wrong and was corrected in sbx itself. The server counts the limit from the sandbox's *last start* and sets the maximum per environment or account. The old CLI computed "24h from creation" on its own. Since v0.55 some accounts can also use `--ttl none` (with `--on-timeout stop`).  commit 77e34149a5 "fix(cloud)!: print only the deadline in sbx --cloud ttl"; docs/yml/sbx_ttl.yaml, sbx_create.yaml (--ttl) | "TTL, default typically 1 hour; the server caps extensions per account; some accounts allow `--ttl none`." |
| Must fix | 40, 45 | **"Network policy: Hosts only" / "the cloud policy cannot see methods or paths".** Outdated since v0.55. Per-sandbox HTTP rules exist (`sbx --cloud policy allow network --sandbox X --method …`) where the deployment enables them. They are refused on Docker-governance accounts, and kit L7 rules and schedules still can't use them.  docs/yml/sbx_policy_allow_network.yaml:51; cli-plugin/commands/policy_http_cloud.go:32; sandboxlib/sbxdispatch/governance_netpolicy_cloud.go:191; sandboxlib/cloudlaunch/inputs.go:684-688 | Change to "Hosts only, except per-sandbox HTTP rules where enabled". Part B still holds: kits and schedules get hosts only. |
| Must fix | 45–47 | **Account cloud policy framing ("my account policy said deny-all", "policy rules you added").** Since v0.55 the account-level `sbx --cloud policy` commands edit the Docker governance policy, **which also applies to local sandboxes**. v0.56 migrates legacy cloud policy into governance, and governance allowlists have no deny-all mode. A reader who runs account-level `--cloud policy allow` may widen their local sandboxes too.  v0.55.0 release notes "Cloud network policy in Docker governance"; v0.56.0 notes; governance_netpolicy_cloud.go:41-42 | Rewrite the paragraph: per-sandbox rules come from `--allow-network`/`--deny-network` at creation, and account rules are governance rules shared with local sandboxes. Re-test the L47 observation on v0.56. |
| Should fix | 143 | Output `Expires in 5h58m (MAX remaining: 23h58m).` is correct up to v0.57.0-rc5 but removed on main. The next release prints `Expires in 5h58m.` plus an `Expires at: <RFC3339>` line.  sandboxlib/cloudapi/render_ttl.go:28-36 | Show the new format, or drop the MAX part. |
| Should fix | 96–101 | Quoted `sbx move` output is incomplete even for v0.54.1. It omits the `Remove with: sbx --cloud template rm tmpl_…` row, and with `--on-timeout stop` the text is "…the sandbox will then be stopped (it can be started again later)."  cli-plugin/commands/move_cloud.go:1093-1106, 1144 | Add the row and the wording, or mark the block as abridged. The `Remove with` row also simplifies the L103 advice. |
| Should fix | 254 | "With `--allow-network`, all other egress is denied except the kit's own rules." For schedules this is true *regardless* of the flag: a run denies all egress except the kit's rules and `--allow-network`. That is also why `--deny-network` requires `--allow-network`.  docs/yml/sbx_schedule_create.yaml; schedule_write_cloud.go:441-442 | "A scheduled run denies all egress except the kit's own rules and the `--allow-network` hosts." |
| Should fix | 93 | "The kit's own network rules are applied to the cloud sandbox." This is true for host rules. If the kit set has L7 rules (like the Chapter 2 PUT mixin), the move warns that they could not be applied and falls back to the account policy. Active local L7 rules also prompt "Move to cloud without L7 filtering?".  move_cloud.go:445, 1064-1071 | Add one sentence. It ties in nicely with the Part B argument. |
| Nuance | 270–271 | The `schedule runs` table is abridged. The real columns are RUN ID, TRIGGER, STATE, REASON, EXIT CODE, CREATED, STARTED, DURATION.  schedule_runs_cloud.go:278 | Note that columns were trimmed. |
| Nuance | 164 | `sbx --cloud run --detach` needs the sandbox ID or name argument. | `sbx --cloud run --detach christmas-cloud` |
| Nuance | 171 | "The move stops the cloud source": the move *asks* the source to stop. A refused stop only warns, and a source with no agent is left running.  docs/yml/sbx_move.yaml | "The move asks the cloud source to stop …" |
| Nuance | 203 | "Any cloud sandbox you create gets it." For schedules, account secrets are bound when the schedule is created or rebuilt, so `secret set` must come before `schedule create`. The chapter already has that order.  schedule_request.go:170; schedule_write_cloud.go:417 | Optionally say so explicitly. |
| Nuance | 253 | Local kits: true for v3. Schedules also take exactly one kit (no `--kit` mixins) and refuse kits that read `kit.env`. That matters for Exercise 4.  schedule_write_cloud.go:466-471; schedule_request.go:197 | Add to Exercise 4: the packaged kit must be one workload kit, not workload + mixin. |
| Nuance | 26, 60 | Since v0.57 there is `--type included\|micro\|…\|xl`, and schedules accept only paid types. Cloud OAuth also supports Anthropic.  docs/yml/sbx_create.yaml (--type); schedule_request.go:209; sbx_secret_set.yaml | Optional mention under cost. |

Confirmed correct (17)

- Global `--cloud`; `sbx --cloud diagnose` incl. entitlement check
- attach/exec/ls/rm/run/ttl/`template rm`/secret/policy/volume/schedule all accept `--cloud`
- Detach `Ctrl-\`, `--detach-keys`
- `--on-timeout stop|restart|delete`; default TTL typically 1h
- `ttl NAME` and `ttl +2h NAME` syntax
- Cloud secrets are a separate store; OAuth is account-wide; schedules use account secrets only
- Without network flags the client sends no rules; with `--allow-network` it sends deny-all + flags + kit rules
- Move warning text for clone workspace matches exactly
- Move leaves secrets/local rules behind and warns about copied credential files
- Move creates a template that must be removed; move to local does not delete the source and lands files in the image workdir
- Clone alternates point at `/run/sandbox/source`
- All `schedule create` flags exist; min `--max-run-duration` 1h; KIT is an agent name or `oci://`
- Schedule commands take IDs; `runs inspect SCHEDULE RUN`
- Update semantics (name/description/cron/timezone/enabled vs rebuild) match the help exactly
- Schedules use the Docker sign-in; `sbx login` re-enrols
- `sbx kit push … --sign` exists (experimental, keyless); note it takes `registry/repo:tag`, not `oci://`
- Release dates: v0.51.0 2026-11-03, v0.53.0 2026-11-11 (introduced schedules)

### Heads-up

Main has a new `sbx --cloud trigger` command family for webhook-triggered runs. It is not in `docs/yml` yet, so it is probably behind a feature flag. If it ships, it is a natural alternative to the cron schedule in Part B.

## Not verifiable from the client code

- Whether the `docker/sandbox-kit:3` builder accepts the derived Codex workload with both agent-context versions (Chapter 2, first finding). The spec validator rejects it; the real build was not run.
- Why a cloud sandbox with no network flags reached `example.com` (Chapter 3, L47): decided server-side.
- The capture error "only a running sandbox can be captured" and deletion of a scheduled run's sandbox at the end of the run: server-side.
- The Codex kit's exact cloud host list, and Codex `resume --last` behavior.
- Whether `dhi.io/codex:<version>` exists for logged-in users.

Method: three independent passes, one per chapter, each checking claims against the source with file:line evidence. I re-checked the must-fix items in the code myself. Line numbers refer to the PR head. Nothing was run against a real cloud account.