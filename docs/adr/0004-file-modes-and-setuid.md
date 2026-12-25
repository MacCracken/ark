# 0004 — Applying file modes, and who may install a setuid program

- **Status**: accepted (ark 1.5.3)
- **Date**: 2026-12-10
- **See also**: takumi [ADR 0016](https://github.com/MacCracken/takumi/blob/main/docs/adr/0016-file-modes.md)
  (the `.ark` v2 format, which records the modes)

## Context

ark created every file from an `.ark` as 0644, because format v1 recorded no mode. Programs could not
run. Format v2 records a mode for every file and directory, including setuid.

That makes one thing newly possible: installing a program that runs as root for every local user.
The trust gate that exists does not cover it:

- `require_signed` is off by default. Only a `--marketplace` install turns it on, and no config key
  or flag can.
- So `ark install ./pkg.ark` accepts an unsigned package, or one signed by anybody.

## Decision

### Who may grant setuid or setgid

A package with a setuid or setgid **file** installs only if one of these holds:

1. it is signed by a key in the trust set (`/etc/agnos/ark/trusted_keys`), or
2. the administrator passes **`--allow-setuid`** to that command.

Otherwise ark refuses the whole package before it changes anything, and names the files. It does not
install them with the bit removed: shakti without setuid is a broken shakti that looks installed.

When ark does install one, it always says so, whoever granted it:

```
OK: Installed shakti 0.7.4 (1 files)
WARN: shakti: setuid/setgid files installed: /usr/bin/shakti (4755)
```

`--allow-setuid` does not loosen `require_signed`, and a marketplace package still needs a trusted signer
([ADR 0005](0005-package-cache-trust.md)). There is no config key for it: a permanent setting would be the silent default this is meant
to prevent.

Setgid on a **directory** is not gated. It grants nobody a privilege.

### A setuid bit cannot arrive any other way

- **Every file is a new file.** ark removes what is at the path, then creates with
  `O_EXCL | O_NOFOLLOW`. It used to open the existing file and truncate it. Linux clears setuid when
  a file is written, but not for a process with `CAP_FSETID`, such as root (capabilities(7)). So an
  unsigned package that overwrote `/usr/bin/shakti` could have had its own contents run as root.
- **Replaced and removed setuid files are made 0600 before they are unlinked.** Otherwise a hard
  link that a user made earlier keeps the old, possibly vulnerable program alive. dpkg does the same.

### Applying modes

- **Files:** create 0600, write, then set the mode on the open descriptor. Setting it last matters
  because changing a file's owner clears setuid on Linux. ark changes no owner today: a file belongs
  to whoever runs ark. If that changes, the owner goes before the mode.
- **Directories:** the mode applies only to a directory this install creates. An existing one keeps
  its mode, and ark warns if it differs from the package's. A package that stages `/tmp` at 0755 must
  not take the sticky bit off the real one. dpkg keeps existing directories too, and pacman warns.
  New directories get their final mode after everything in them is in place, deepest first, so a
  read-only directory can still be filled.
- **ark reads every mode back.** Some filesystems (FAT) keep no modes, and Linux can drop setgid from
  a `chmod` that reports success. If a setuid or setgid file does not end up with exactly its mode,
  the install fails and is rolled back. For anything else ark warns and names the path.

### Old packages

A v1 package installs as before: files 0644, directories 0755, less the umask. ark does not guess
that something in `/usr/bin` should be executable. It warns that the package has no modes and needs
to be rebuilt. A v1 package cannot produce a setuid file.

A package in a format newer than v2 is refused with a message that names the version.

### agnos

- **Files:** agnos has no `chmod`, but `open` takes a create mode since kernel 1.57.18 (`sys_open_mode`).
  ark passes the mode there. On an older kernel the read-back finds 0644 and ark warns.
- **Directories:** agnos's `mkdir` takes no mode, so every directory is 0755, and ark warns about one
  that should differ.

## Alternatives considered

- **Require a trusted signature with no override.** Simpler, but takumi signs only when it is given a
  key and no AGNOS signing key exists yet, so nothing could install shakti. Dropping the flag later
  is easy.
- **Turn `require_signed` on by default.** It would cover setuid, and refuse every unsigned package
  as well. That is a larger decision than this one.
- **Set the mode on existing directories**, as rpm does for directories a package owns. ark does not
  record who owns a directory, so it cannot tell a package's own from a shared one.

## Consequences

- agnova installs its base packages with `ark install --dir`. If shakti is among them and unsigned,
  that batch now reports a failure until shakti is signed by a trusted key or agnova passes
  `--allow-setuid`. Before, it installed a shakti that could not run.
- A package that changes the mode of a directory it already installed does not change it on upgrade.
  ark warns.
- `packages.json` does not record modes, so `ark verify` does not notice a changed one.
- Someone who is not root, staging into their own `--root`, cannot upgrade a package that ships files in
  a read-only directory: the old file cannot be removed. The install fails and says which file.
