# What's New

Release highlights for every version of `github-code-search`.
Each post covers the main features, fixes, and upgrade notes for that release.
Full release notes and changelogs are always available on
[GitHub Releases](https://github.com/fulll/github-code-search/releases).

---

## v2 series

| Release                    | Highlights                                                                                                                                          |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| [v2.1.0](./release-v2-1-0) | Binaries compiled ahead of time with Bun 1.5 (AOT + trim), Bun ≥ 1.5.0 required to build from source                                                |
| [v2.0.0](./release-v2-0-0) | Hierarchical `--group-by-team-prefix` grouping (nested headings, auto-pick, exclusions), `GCS_DEFAULT_ORG`, gh CLI token fallback — breaking change |

## v1 series

| Release                      | Highlights                                                                                                 |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [v1.12.0](./release-v1-12-0) | Mouse-driven TUI, team re-pick/undo, query-title heading and matched token in output, regex quoting fixes  |
| [v1.11.0](./release-v1-11-0) | Team pick mode, `--exclude-template-repositories`, security hardening and Windows installer fixes          |
| [v1.10.0](./release-v1-10-0) | Native regex syntax `/pattern/flags` — automatic term extraction, top-level alternation and `--regex-hint` |
| [v1.9.0](./release-v1-9-0)   | Windows support — native x64, x64-modern, x64-baseline and ARM64 binaries with one-line PowerShell install |
| [v1.8.3](./release-v1-8-3)   | Fix TUI layout: header/footer anchoring, viewport packing and narrow-terminal rendering                    |
| [v1.8.2](./release-v1-8-2)   | Fix rate-limit errors aborting multi-page searches — auto-wait and resume with live feedback               |
| [v1.8.1](./release-v1-8-1)   | Fix silent hang after pagination bar — concurrency cap + progress bar for line-number resolution           |
| [v1.8.0](./release-v1-8-0)   | Purple TUI theme, fetch progress bar, position indicator, line-anchored file links, Esc to close help      |
| [v1.7.0](./release-v1-7-0)   | Shell completions (bash/zsh/fish), extended syntax highlighting (PHP, C/C++, Swift, Terraform, Dockerfile) |
| [v1.6.1](./release-v1-6-1)   | Fix TUI rendering only the first fragment for multi-match files                                            |
| [v1.6.0](./release-v1-6-0)   | Power navigation: global fold/unfold (`Z`), Vim `gg`/`G` jumps, paged scroll, open-in-browser (`o`)        |
| [v1.5.0](./release-v1-5-0)   | Advanced filter targets (content/path/repo), regex mode, word-jump shortcuts, scroll accuracy fix          |
| [v1.4.0](./release-v1-4-0)   | TUI visual overhaul, violet branding, demo animation, SECURITY / Code of Conduct, README improvements      |
| [v1.3.0](./release-v1-3-0)   | Richer upgrade output, update-available notice, colorized `--help`, deep doc links, What's New blog        |
| [v1.0.0](./release-v1-0-0)   | Initial public release — interactive TUI, per-repo aggregation, markdown / JSON output                     |

---

::: tip Upgrading?
Run `github-code-search upgrade` to update to the latest version in one command.
:::
