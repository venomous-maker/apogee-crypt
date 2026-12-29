# Changelog

Every release of apogee-crypt, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.2 (2026-12-29)

- Uses the release of apogee-package made for grav 1.25.0 (it pinned the one before).

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later, for `Base64.encodeBytesUrl`.

### Changed

- URL-safe Base64 comes from the standard library: sealing and opening, and signing and
  checking, do about 4% less work. Payloads and signatures are the same.

### Added

- `bench/crypt.grav`.

## 0.2.4 (2026-12-15)

- Dependencies moved to their new releases: apogee-package 0.1.4.

## 0.2.3 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-package 0.1.3, apogee-config 0.2.1, apogee-container 0.2.1.

## 0.2.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-package.

## 0.2.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-package.

## 0.2.0 (2026-11-25)

Needs grav 1.12.0 or newer.

- `CryptPackage`: the module connects itself to an apogee-framework app (apogee-package):
  its settings, wiring moved here from the framework.

### Dependencies

- Uses apogee-package 0.1.0 (from their GitHub tags).

## 0.1.0 (2026-11-20)

The first release. Needs grav 1.10.0 or newer.

- `Encrypter` and the `Crypt` facade: text and JSON-plain values sealed with
  ChaCha20 and HMAC-SHA256 (encrypt-then-MAC), key rotation through previous
  keys, `Crypt.generateKey()`.
- `MessageSigner`: messages signed for a purpose, optionally until a deadline.
- `ChaCha20.xor`, the stream cipher itself.
