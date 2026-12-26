# NEAMURI — Kinship engine: from a family-tree path to the right relative term, in many languages; works on top of GEDCOM parsers.

**English** · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Version: 0.1.0-alpha.2 · Last updated: 2026-12-26

🌐 https://neamuri.chiuta.ro

## Status

Early skeleton (pre-alpha): the workspace builds and the tests pass in CI. Every planned feature is an open task in `docs/issues/`.

## Planned scope

- A path grammar with a canonical form (half-sibling, step-relatives, adoption, remarriage) and kin terms for cousins of any degree and removal.
- Term tables for Romanian, English, French, Italian, Spanish, Portuguese, German and Hungarian, stored as data files (`data/<lang>.toml`) with a validator.
- A design note for languages where age or side matters (Hungarian báty/öcs, Chinese paternal/maternal).
- Integration with `ged_io`: the relationship between two individual ids from a GEDCOM file.
- A CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) and a WebAssembly demo page for the Arbore app.

None of this is implemented yet: each item is an open task in `docs/issues/`.

## Build and test

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

`neamuri check-update` asks `api.github.com` whether a newer version exists. It runs only when you type it, downloads and installs nothing, and uses the system `curl`; GitHub sees your IP address.

## Contribute

Read `CONTRIBUTING.md`, pick a task labelled `good first issue` from `docs/issues/` and open a pull request. No contribution is too small: a table row, a test or a translation counts.

## Independent implementation

Written from public specifications and textbooks; no third-party source code is copied (see `CLEANROOM.md`).

## Calitate și securitate / Quality and security

Checked locally on 2026-12-18 with Rust 1.97.0 (stable):

- `cargo fmt --all --check` — passes
- `cargo clippy --workspace --all-targets -- -D warnings` — passes
- `cargo test --workspace` — passes
- `cargo audit` — passes (0 vulnerabilities), see "Audit dependențe / Dependency audit" below; Dependabot also watches Cargo and GitHub Actions dependencies weekly.

Page quality, measured with Lighthouse 12.8.2 on `index.html` on 2026-12-18 (mobile emulation, throttled 4G, local server without compression): **Performance 97 · Accessibility 100 · Best practices 100 · SEO 92**. The only failed audit is `robots-txt`: the strict CSP (`default-src 'none'`, no `connect-src`) keeps Lighthouse from downloading `robots.txt`; the CSP was not relaxed to improve the score. The same numbers are shown in the app's "Quality and security" dialog (`index.html?calitate` or `#calitate`).

Report vulnerabilities privately, see [SECURITY.md](SECURITY.md).

## Audit dependențe / Dependency audit

Checked on 2026-12-18 with `cargo audit` 0.23.0 against the RustSec advisory database (1662 advisories, `advisory-db` commit `d1dd20e`):

- `cargo audit -f Cargo.lock` — **0 vulnerabilities, 0 warnings** (exit code 0).
- 2 crates scanned: the workspace's own `neamuri-core` and `neamuri-cli`. `Cargo.lock` holds no crates.io or git dependencies, so there was nothing to update (`cargo update` was not needed) and no major upgrade is pending.
- The result covers the current `Cargo.lock` only: re-run `cargo audit -f Cargo.lock` whenever a dependency is added or updated.

## License

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Support

Trade-free: no tracking, no ads. If it is useful, you can support the author: https://buymeacoffee.com/echo.of.the.strings
