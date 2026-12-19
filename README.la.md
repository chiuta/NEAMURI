# NEAMURI — Machina cognationis: ex itinere in arbore genealogica ad rectum vocabulum cognationis, multis linguis; supra parsores GEDCOM operatur.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina** · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versio: 0.1.0-alpha.1 · Novissime renovatum: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Status

Sceleton incohatum (pre-alpha): spatium operis (workspace) aedificatur et probationes in CI transeunt. Quaeque functio proposita est negotium apertum in `docs/issues/`.

## Ambitus propositus

- Grammatica itinerum cum forma canonica (fratres sororesque ex uno parente, affines, adoptio, nuptiae iteratae) et vocabula cognationis pro consobrinis cuiusvis gradus et generationis.
- Tabulae vocabulorum pro lingua Dacoromana, Anglica, Francogallica, Italica, Hispanica, Lusitana, Germanica et Hungarica, ut fasciculi datorum (`data/<lang>.toml`) cum validatore servatae.
- Nota de consilio pro linguis in quibus aetas vel latus refert (Hungarica báty/öcs, Sinica paterna/materna).
- Integratio cum `ged_io`: relatio inter duos identificatores personarum ex fasciculo GEDCOM.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) et pagina demonstrativa WebAssembly pro applicatione Arbore.

Horum nihil adhuc effectum est: quaeque res est negotium apertum in `docs/issues/`.

## Compilatio et probationes

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Contributio

Lege `CONTRIBUTING.md`, elige negotium titulo `good first issue` notatum in `docs/issues/` et pull request aperi. Nulla contributio nimis parva est: linea tabulae, probatio vel translatio quoque numeratur.

## Effectio independens

Scriptum ex specificationibus publicis et libris scholasticis; codex fontis aliorum nullus exscriptus est (vide `CLEANROOM.md`).

<!-- fff:quality:start -->
## Qualitas et securitas

**Lighthouse** (2026-12-18; v12.8.2; simulatio telephoni mobilis, servitrum locale sine compressione): celeritas 97 · accessibilitas 100 · optimae praxes 100 · SEO 92.

Puncta in servitro locali sine compressione mensurata sunt; in aliis servitris eventus differre possunt.

**Pagina qualitatis viva:** adde `?calitate` ad inscriptionem paginae (vel `#calitate` post eam), ut circulos punctorum, verificationes celeritatis in navigatro tuo mensuratas et verificationes securitatis (HTTPS, Content-Security-Policy, crustula, hospites tertiarum partium et alia) videas.

- **Content-Security-Policy:** pagina normam strictam pro scriptis declarat, quae neque `unsafe-inline` neque `unsafe-eval` permittit.
- **Nullae connexiones externae declaratae:** pagina nullos hospites exeuntes declarat (egress: none).
- **Nuntiatio vulnerabilitatum:** vide `SECURITY.md`.
- **Renovationes dependentiarum:** Dependabot activum est (`.github/dependabot.yml`).

Singula novissimarum verificationum (formatio, linting, probationes, recognitio dependentiarum) in README principali inveniuntur.
<!-- fff:quality:end -->

## Licentia

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Auxilium

Trade-free: sine vestigatione, sine publicitate. Si tibi utile est, auctorem iuvare potes: https://buymeacoffee.com/echo.of.the.strings
