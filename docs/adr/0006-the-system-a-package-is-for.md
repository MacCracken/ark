# 0006 — A package for another system

- **Status**: accepted (ark 1.6.0)
- **Date**: 2026-12-30
- **See also**: takumi ADR 0018 (takumi 1.2.0; a package's manifest says which system it is for)

## Context

ark runs on Linux and on AGNOS, and a program for one does not run on the other. ark could not tell them
apart, so it installed either, recorded a success, and replaced a working version by one that cannot start.

takumi now writes `system` into a package's manifest: `"linux"`, `"agnos"`, or `"any"`.

ark also installs into another root than its own (`--root`), and that root can be for the other
system: this is how an image of AGNOS is made on Linux.

## Decision

**ark refuses a package for another system than the one it installs for**, before it changes anything. A version that
is installed stays as it is. `"any"` fits every system. This holds for every way in: a file, `--dir`, the
marketplace, a name.

**It installs for the system that it runs on.** `--system linux` or `--system agnos` says otherwise, for a root that the
other one will run from:

```
ark install --system agnos --root /mnt/image --dir packages/
```

Naming another system than its own needs `--root`: without one, the programs would land where they
cannot run. There is no config key, because a permanent setting would be the silent mistake this is meant to prevent.

**A package that does not say its system is installed**, as before. Every package made by takumi 1.1.7 or
earlier is one of them, and refusing them would refuse everything there is.

**A name that ark does not know is another system**, so the package is refused. So is an empty name.

## Consequences

- Making an image of AGNOS on Linux from packages that say `agnos` needs `--system agnos`. agnova does not pass it
  yet. It has to when its packages are made with the new takumi.
- ark does not record which system a root is for. Two installs into one root can disagree, and only the
  user knows which is right.
- ark 1.5.5 and earlier pass over the key and install either, as they always did.
