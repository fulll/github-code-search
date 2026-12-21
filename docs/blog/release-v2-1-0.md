---
title: "What's new in v2.1.0"
description: "Binaries compiled ahead of time with Bun 1.5 (AOT + trim), Bun ≥ 1.5.0 required to build from source, and build diagnostics fixes."
date: 2026-12-21
---

# What's new in github-code-search v2.1.0

> Full release notes: <https://github.com/fulll/github-code-search/releases/tag/v2.1.0>

## Highlights

### Ahead-of-time compiled binaries

Release binaries are now built with Bun 1.5's ahead-of-time (AOT) compiler and `trim`: the JavaScript is compiled to machine code at build time and unused Bun/Node.js APIs are stripped out. Expect faster cold starts and a smaller memory footprint. The AOT compiler cannot cross-compile, so each native target (Linux x64/arm64, Windows x64/arm64, macOS x64/arm64) is now built on a matching runner. The `baseline` and `modern` variants remain cross-compiled (bundled JavaScript + `trim`, without AOT).

### Bun ≥ 1.5.0 to build from source

Building or running from source now requires [Bun](https://bun.sh) ≥ 1.5.0 (the version pinned in `.bun-version`). Pre-compiled binaries do not require Bun.

### Build diagnostics

`build.ts` now prints compiler warnings and errors (level, message and location) and no longer exits on failure before showing them.

## Upgrade

```sh
github-code-search upgrade
```

Or download the latest binary from
[GitHub Releases](https://github.com/fulll/github-code-search/releases/tag/v2.1.0).
