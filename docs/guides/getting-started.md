# Getting started with ark

ark is the AGNOS package manager CLI. It resolves what to install (via
[nous](https://github.com/MacCracken/nous)), builds a typed **plan**, and — only
when you ask — executes it, escalating privileged steps through
[shakti](https://github.com/MacCracken/shakti). Packages are takumi-built
`.ark` artifacts, verified (SHA-256 root hash + Ed25519 signature + per-file
hashes) before anything touches disk.

> **Plan-first, by default.** `ark install`/`ark remove` produce a plan and do
> **not** change your system. Add `--dry-run` to see the exact commands, or
> `--apply` to actually run them.

## The execution model

```
ark install nginx              # → resolves + prints the plan (nothing runs)
ark install nginx --dry-run    # → prints the concrete commands it WOULD run,
                               #   e.g.  shakti -- apt-get install -y nginx
ark install nginx --apply      # → runs the plan (prompts to confirm first)
```

- **Plan** (default): resolve + show what would happen. Safe, read-only.
- **`--dry-run`**: lower each step to its concrete command (`shakti -- …` for
  privileged steps) and print it — still runs nothing.
- **`--apply`**: execute. System/marketplace installs and removals prompt for
  confirmation (unless disabled in config). The run becomes one record in the
  transaction log: its result, the user, and how many steps it ran. (A local
  `.ark` file that fails to install leaves no record.) If a step fails, ark stops
  there. The steps before it stay done, and ark cannot
  [roll them back](#holds-pins-rollback-backup).

Privileged steps are wrapped as `shakti -- <cmd>`; shakti authenticates,
checks policy, and runs them. ark itself never holds elevated privilege.

> **Backend-aware lowering.** The `apt-get …` command above is the concrete
> lowering only for the default `apt` system backend. Under `apt-agnos` the same
> `apt-get` is fronted by the configured AGNOS syscall wrapper, and under
> `native` (the default on AGNOS) system installs route to ark's own `.ark`
> installer with no external apt command at all. shakti still escalates
> regardless. Select with `--system-backend` or the `system_backend` config key
> (see [ADR 0002](../adr/0002-package-source-model.md)).

## Installing packages

```bash
# By name (resolved via nous: system / marketplace / Flutter)
ark install nginx
ark install nginx --apply

# A package group (short name expands to a meta-package: desktop → agnos-desktop)
ark install --group desktop

# A local .ark file directly (verifies, then installs)
ark install ./nginx-1.25.0.ark
ark install ./nginx-1.25.0.ark --root /tmp/stage   # stage under a dir (no root needed)

# From a mela marketplace (downloads the .ark, verifies, installs)
ark install nginx@1.25.0 --marketplace https://market.agnos.org/
ark install nginx --marketplace https://market.agnos.org/   # omit @version → resolve "latest"
```

`--root <dir>` materializes the install under a directory instead of `/` —
useful for inspection or unprivileged testing. The default (real root) needs
appropriate privilege.

### Packages for Linux and for AGNOS

A package says which system its programs are for, and ark refuses one for another
system than the one it runs on:

```
ERROR: ark: refusing install — puka is for agnos, and this install is for linux. For a root that agnos will run from, pass --root and --system agnos
```

So to put packages into an image of AGNOS from Linux:

```bash
ark install --system agnos --root /mnt/image --dir ./packages
```

A package made by takumi 1.1.7 or earlier does not say its system, and installs. See
[ADR 0006](../adr/0006-the-system-a-package-is-for.md).

### Marketplace packages

ark installs a marketplace package only if it is signed by a key listed in
`/etc/agnos/ark/trusted_keys` (one hex Ed25519 public key a line). That holds for
`--marketplace` and for a package already in the cache, so it covers
`ark install <name> --apply` and `ark upgrade --apply` too. It must also be the
package and version you asked for. A download that does not pass is deleted.

Without `@version` the marketplace says which version is the latest. ark refuses it if
you have a newer one installed. To go back on purpose, name the version:
`ark install <name>@<version> --marketplace <url>`. See [ADR 0005](../adr/0005-package-cache-trust.md).

### Setuid programs

Some packages install a program that runs as root for every user: shakti is one.
ark installs a setuid or setgid file only if the package is signed by a key in that
same `trusted_keys` file. Otherwise it refuses the package and names the file:

```
ERROR: ark: refusing install — shakti has setuid/setgid files and no trusted signature: /usr/bin/shakti (4755). …
```

To accept one package anyway, such as one you built yourself, add
`--allow-setuid`. ark names the files it installed either way. See
[ADR 0004](../adr/0004-file-modes-and-setuid.md).

### `WARN:` lines after an install

| ark says | meaning |
|---|---|
| `setuid/setgid files installed: …` | these run with their owner's privilege |
| `an old package (.ark format 1) with no file modes …` | its files are 0644 and its programs cannot run: rebuild it with a current takumi |
| `kept the mode of existing directories: …` | a directory was there already with another mode, and ark did not change it |
| `could not set the mode of …` | the filesystem or the kernel does not support it (FAT; directories on agnos) |

## Removing packages

```bash
ark remove nginx                # plan
ark remove nginx --purge        # also remove configuration
ark remove nginx --apply        # execute (prompts to confirm)
```

## Updating & upgrading

```bash
ark update                      # check for updates (no changes made)
ark upgrade                     # plan an upgrade of everything eligible
ark upgrade nginx curl          # plan an upgrade of just these packages
ark upgrade --dry-run           # show the concrete upgrade commands
ark upgrade --apply             # execute (prompts to confirm)
```

`ark upgrade` is plan-first like install/remove. It builds a **backend-aware**
plan, **skips held packages and version/source-pinned ones**, accepts an
optional package filter, and records the run as one transaction. ark cannot
[roll an upgrade back](#holds-pins-rollback-backup). `ark update` just reports
what's available.

Update detection is multi-source: apt via nous's sysdb, plus marketplace/
community via mela's `/latest`. **Marketplace/community detection only fires when
`marketplace_url` is configured** — otherwise both commands stay apt-only and
make no network calls.

## Inspecting & querying

```bash
ark search <query>              # search across sources
ark list                        # how many packages are installed
ark list --marketplace          # filter by source: --marketplace/--market, --system/--apt, --flutter
ark info <package>              # package details
ark status                      # version, strategy, backend, dirs, sources, package counts
ark history [count]             # recent transactions
ark verify [package]            # re-check installed files against stored SHA-256
```

`ark status` names the configured system backend, lists only the sources this
system can use, and takes its counts from the same list as `ark list`:

```
OK: === ark status ===
  Version: 1.6.0
  Strategy: SystemFirst
  System backend: native
  Marketplace dir: /var/lib/agnos/marketplace
  Cache dir: /var/cache/agnos/ark
---
  Sources: system (native), marketplace
  Marketplace packages: 2
  Total: 2 package(s)
```

- A source that is not available, and has nothing installed, gets no count line.
- **A command that cannot read its data prints an `ERROR:` line and exits non-zero.**
  This covers `status`, `list`, `search`, `info`, `update`, `verify` and `history`.
- The counts cover dpkg, the marketplace directory, and everything ark installed itself.
  A `.ark` installed from a file is recorded as a marketplace package.
- Any user can run `ark status` and `ark list`. If one reports that
  `/var/lib/agnos/ark/packages.json` could not be read, ark 1.5.1 or earlier wrote it;
  the next install or other change made as root fixes its permissions.

## Holds, pins, rollback, backup

```bash
ark hold <pkg>     /  ark unhold <pkg>     # prevent / allow upgrades
ark pin <pkg>      /  ark unpin <pkg>      # lock version (--source to also pin the source)
ark rollback [txn-id]                      # reverses nothing yet, see below
ark backup         /  ark restore <path>   # snapshot / restore the package DB
ark bazaar <subcmd> <query>                # browse the local community catalog
```

`ark rollback` is meant to reverse a committed transaction, the latest one if you name
none. It cannot do that yet: the log keeps how many steps a transaction had, not which
ones. ark says that the transaction "has no recorded operations to reverse", exits 1 and
changes nothing. A failed transaction it refuses as "not committed".

## Global flags

- `--no-color` — disable ANSI color output.
- `--apply` / `--dry-run` — see the execution model above (install/remove/upgrade).
- `--root <dir>` — install root for local/marketplace `.ark` installs.
- `--system <linux|agnos>` — the system that will run what is installed (default: the
  one ark runs on). Another one needs `--root`. Not a config key.
- `--allow-setuid` — install setuid/setgid files from a package without a trusted
  signature ([ADR 0004](../adr/0004-file-modes-and-setuid.md)). A `--marketplace`
  install still needs a trusted signer. Not a config key.
- `--system-backend <apt|apt-agnos|native>` — how `SOURCE_SYSTEM` steps lower
  (default `native` on AGNOS, `apt` elsewhere). Mirrors the `system_backend`
  config key. See [ADR 0002](../adr/0002-package-source-model.md).

## Configuration

ark reads an optional TOML config (first match wins, then defaults):
`$ARK_CONFIG` → `./ark.toml` → `~/.config/ark/ark.toml` → `/etc/agnos/ark.toml`.
As root, ark reads only `/etc/agnos/ark.toml`: a user can set the other three.

| Key | Meaning |
|-----|---------|
| `color_output` | ANSI color |
| `confirm_system_installs` / `confirm_removals` | prompt before applying |
| `auto_update_check` | check for updates on relevant commands |
| `marketplace_dir` / `cache_dir` | local marketplace + download cache |
| `system_backend` / `apt_wrapper` | mirror `--system-backend` + the apt-agnos wrapper command |
| `marketplace_url` | base URL for marketplace update detection; empty (default) ⇒ `ark update`/`ark upgrade` stay apt-only with no network calls |

## How a package gets installed (the chain)

```
zugot recipe (.cyml)
   → takumi build            → produces a signed .ark
   → mela (marketplace)      → serves/publishes the .ark
   → ark install             → download (via mela) → verify (root hash + sig +
                               per-file hashes) → materialize files →
                               register in PackageDb → record transaction
```

See [ADR 0001](../adr/0001-shakti-execution-backend.md) (execution backend) and
[ADR 0002](../adr/0002-package-source-model.md) (source model) for the design,
and [the install example](../examples/install-a-package.md) for a worked
end-to-end run.
