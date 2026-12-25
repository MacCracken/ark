# 0005 — What may enter the package cache, and who must have signed it

- **Status**: accepted (ark 1.5.3)
- **Date**: 2026-12-10
- **See also**: [ADR 0002](0002-package-source-model.md) (package sources),
  [ADR 0004](0004-file-modes-and-setuid.md) (setuid files)

## Context

A marketplace is an untrusted source, so `ark install <name> --marketplace <url>` installs only a package
signed by a key in the trust set. The check was in that command alone:

1. The download went straight to `<cache_dir>/<name>-<version>.ark`, the name under which the cache is
   read.
2. If the signer was not trusted, ark refused to install the package and left the file there.
3. A resolved plan (`ark install <name> --apply`, `ark upgrade --apply`) installs from the same
   path. It checked the signer only if `require_signed` was on, and that is off by default.

So ark refused a package and then installed the same file when asked for it by name. Reproduced with ark
1.5.2 and a loopback server.

The file left behind did a second kind of harm. It counted as a cache hit, so a refused or damaged
download was never fetched again.

A trusted signature had a gap of its own. It says who made a package, and ark never compared the package
with the request. Asked for `other@9.9.0`, a test marketplace answered with a trusted-signed
`myapp 2.1.0`. ark installed that and reported success. A hostile mirror could swap packages that way, or
serve an old version with a known hole.

## Decision

### The source decides, not the command

| Source of the step | Who must have signed the package |
|---|---|
| marketplace, community | a trusted key, whatever `require_signed` says |
| system, under the native backend | a trusted key if `require_signed` is on; otherwise anybody or nobody |
| a local file (`ark install ./pkg.ark`, `--dir`) | the same as system |

`--allow-setuid` changes none of these. It only adds the permission that ADR 0004 describes.

### A download is checked before it has a cache name

ark downloads to `<name>-<version>.ark.<pid>.part`, verifies it and its signer, and only then renames it.
Nothing reads a `.part` file. Deleting a refused download from its cache name would do the same, except
when ark is killed before the check. ark 1.5.2 killed half way through a download left the truncated
package under its cache name; now it leaves only the `.part`, which can be deleted by hand.

What is installed is the copy that was checked, in memory. The file is not read a second time.

### A cached file that `--marketplace` refuses is deleted

It may be there from ark 1.5.2 or earlier. Deleting it lets the next attempt download again. A resolved
plan refuses such a file and leaves it, because a plan has no server to fetch another from.

### The package has to be the one that was asked for

Its manifest's name and version must both equal the request, or ark refuses it. That applies to
`--marketplace` and to every package read from the cache, system steps included. A local file is not
compared: the user named the file, and it may be anything.

The comparison is exact. takumi names each `.ark` after the same two fields, so a package cached under its
own name always matches. It also separates two requests that share a cache file, because cache names
replace every character but letters, digits, `-` and `_`: `2.1.0` and `2_1_0` are both `2_1_0` there.

A package without a name or a version is refused from every source. It used to crash ark.

### "Latest" may not be older than what is installed

With no `@version`, ark asks the marketplace which version is the latest, and nothing signs the answer. A
test marketplace took an installed 3.0.0 back to 2.1.0 that way, and ark reported success. Now ark refuses
if the answer is older than the installed version, and gives the command that does it on purpose:
`<name>@<version>`.

- "Older" follows the order nous offers updates by: Debian's for community and system packages, SemVer for
  the rest. When SemVer finds two different versions equal (`1.0.0+1` and `1.0.0+2`), Debian's order
  decides.
- If ark cannot read its package database, it refuses as well, because it cannot compare.
- `ark upgrade` needed no change. It only ever takes a newer version.

### Why a native system step needs no signature yet

On agnos this is how base packages are meant to install, and nothing signs them yet: takumi signs only
when it is given a key, and no AGNOS signing key exists. Requiring a signature would stop that path
working.

It is also not the hole this closes. With the rules above, an untrusted file can only be in the cache
because somebody who may write to `/var/cache/agnos/ark` put it there. That is root, who could as well run
`ark install` on it. Once base packages are signed, the answer is to turn `require_signed` on there.

## Alternatives considered

- **Turn `require_signed` on by default.** It covers this and every other path, and refuses every local and
  base package until they are signed. ADR 0004 left that as a larger decision, and it still is.
- **Separate cache directories for the marketplace and the system.** It would also keep the two apart. With
  downloads checked before they are named, it adds a path to configure and little safety.
- **Record a "verified" mark beside each cached file.** The mark would need protecting as well, and the
  trust set can change after it is made. Checking the signature again costs little.

## Consequences

- A marketplace package whose signer is no longer trusted stops installing from the cache too. A
  rollback will be held to that too, once `ark rollback` can reverse anything (roadmap).
- **A cache that ark 1.5.2 or earlier wrote to may hold a refused package.** A marketplace step will not
  install it, but a native system step of the same name and version would. Emptying the cache once removes
  the doubt.
- **A marketplace can still hold a user back.** It can name an old version to somebody who does not have the
  package yet, or go on calling the installed version the latest. ark cannot tell without signed metadata
  (roadmap).
- A publisher who withdraws a release and makes an older one the latest is refused too. The message gives
  the command to accept it.
- A request has no release number or architecture, so neither is compared. Two releases of one version look
  the same to ark.
