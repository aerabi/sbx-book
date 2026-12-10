\newpage

# Appendix: SBX Release Watch

The exercises in this book were written against sbx v0.51.0. A scheduled cloud sandbox, set up in Chapter 3, checks for new stable sbx releases every day and proposes an update to this appendix. The entries summarize release notes only. Nobody re-ran the exercises against these versions; treat each entry as a hint about where commands may have changed.

Latest release checked: **v0.56.0** (2026-12-09).

## Likely CLI Changes

### v0.56.0 (2026-12-09)

- Chapter 1: `sbx create` and `sbx run` prompt before using a workspace directory across the Windows/WSL boundary and refuse when no terminal can answer.
- Chapter 2: `sbx kit add` is deprecated. A future release will only allow adding kits when creating a sandbox.
- Chapter 2: Kit block volumes belong to the sandbox name and survive `sbx rm`. List them with `sbx volume ls` and remove them with `sbx volume rm`.
- Chapter 2: The proxy returns HTTP 403 when a custom secret placeholder appears only in unbound headers. `sbx secret ls` warns about pre-v0.55.0 custom secrets with no header binding. Both messages point to `sbx secret set-custom --header`.
- Chapter 2: `secret.allowPlaintextHTTP` can allow host credential injection over HTTP for `localhost` and `host.docker.internal` with `localhost`, or for any host with `all`. The default still requires HTTPS.
- Chapters 1 and 3: `--cloud` sandbox commands automatically target your Docker organization when signed in as an organization member. With Docker governance managing network policy, `--allow-network` and `--deny-network` apply at cloud sandbox creation, and `sbx --cloud policy allow|deny|rm network --sandbox` can edit rules for cloud sandboxes created with this release.

[Release notes](https://github.com/docker/sbx-releases/releases/tag/v0.56.0)

### v0.55.2 (2026-12-08)

- Chapter 1: The default Balanced network policy allows `cdn.alpinelinux.org`, so `apk add` works on Alpine 3.25 images.

[Release notes](https://github.com/docker/sbx-releases/releases/tag/v0.55.2)

### v0.55.0 (2026-11-30)

- Chapter 1: `sbx template prune --dry-run` previews unused local images. The default selection covers untagged and digest-only images. Add `--all` to include unused tagged images and saved templates.
- Chapter 1: `sbx create` and `sbx run` accept `--page-size` with `4k`, `16k`, or `64k`, subject to platform support. `sbx run --no-progress` suppresses startup messages, including when resuming a named cloud sandbox.
- Chapter 2: Local custom secrets require at least eight characters and are substituted only into bound headers or those in `secret.custom.defaultHeaders`. External endpoints must use HTTPS to receive host-managed credentials.
- Chapter 2: Kit environment variable overrides move to `sbx settings set`. Without a saved setting or administrator policy, signatures are optional and local kits are allowed.
- Chapters 1 and 3: Account-level `sbx --cloud policy` commands edit Docker governance policy, which also applies to local sandboxes. Set sandbox-specific rules at creation with `--allow-network` and `--deny-network`.
- Chapter 3: Cloud launches support v3 kits directly. Kits whose capability configuration reads `kit.env` can launch with `sbx --cloud run` and are ineligible for scheduling. Schedule updates reject changes that would discard a saved process user.

[Release notes](https://github.com/docker/sbx-releases/releases/tag/v0.55.0)

### v0.54.1 (2026-11-24)

- Chapter 2: On macOS, secrets saved before an upgrade can now be removed through SBX without manually deleting their Keychain entries.

[Release notes](https://github.com/docker/sbx-releases/releases/tag/v0.54.1)

### v0.54.0 (2026-11-16)

- Chapter 2: `sbx policy check network` identifies the rule that allowed a target and explains when further evaluation is needed.
- Chapter 2: Kit validation checks inherited configuration and reports inherited warnings. Existing kit permissions may require confirmation again after upgrading.
- Chapter 2: OAuth secret sign-in respects `--no-input`. Declining secret replacement now returns a nonzero exit status.
- Chapter 3: Cloud creation accepts TTL values from 15 seconds to 24 hours and rejects explicitly empty timeout actions and sandbox names before provisioning. A kit’s network allow list preserves the account policy when neither `--allow-network` nor `--deny-network` is supplied.
- Chapter 3: Declining a sandbox move returns a nonzero exit status, and an explicitly empty destination name is rejected before the move starts.
- Chapter 3: Scheduled runs accept `--workdir` and `-w`, and schedule durations accept case-insensitive units.

[Release notes](https://github.com/docker/sbx-releases/releases/tag/v0.54.0)

### v0.53.0 (2026-11-11)

- Chapters 1 and 3: The built-in `gemini` agent was retired. Existing Gemini sandboxes keep running, but `sbx move` cannot move them.
- Chapter 1: `sbx run <agent> -- <args>` preserves the image’s entrypoint arguments. Omit a subcommand already included in the entrypoint to avoid running it twice.
- Chapters 1 and 2: HTTP policy matching treats ASCII letters in URL paths and query parameter names and values case-insensitively. Policy checks accept `-v` for `--verbose`.
- Chapter 2: Kits granted `ports.publish` with `approval: none` can request an automatically assigned loopback port without prompting. Fixed host ports still require approval.
- Chapter 3: `sbx --cloud schedule` manages recurring tasks, including manual runs, run history, and pausing or resuming schedules.
- Chapter 3: `sbx move` rejects occupied explicit destination names before capturing or transferring the source. `--name` specifies the exact destination name.

[Release notes](https://github.com/docker/sbx-releases/releases/tag/v0.53.0)
