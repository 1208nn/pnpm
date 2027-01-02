---
"pnpm": patch
---

`pnpm` no longer links every file as a command when a package declares `directories.bin: ""`, and a falsy `bin` field now falls back to `directories.bin`, matching npm.

When reusing `node_modules` across pnpm versions with `--frozen-lockfile`, run `pnpm install --force` once after upgrading so dependency shims are relinked with the corrected rules.
