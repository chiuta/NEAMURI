# NEAMURI — Machina cognationis: ab itinere in arbore genealogica ad rectum vocabulum cognati, multis linguis; supra analytras GEDCOM operatur.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

Versio: 0.1.0-alpha.1 · Postremo renovatum: a. d. X Kal. Dec. MMXXVI

🌐 https://neamuri.chiuta.ro

## Status

Rudimentum primum (ante-alpha): spatium operis aedificatur et probationes in CI transeunt. Quaeque functio destinata est negotium apertum in `docs/issues/`.

## Ambitus destinatus

- Grammatica itinerum cum forma canonica (semifratres, adfines per novercam vel vitricum, adoptio, iteratae nuptiae) et vocabula cognationis pro consobrinis cuiuslibet gradus et remotionis.
- Tabulae vocabulorum pro Romanica, Anglica, Gallica, Italica, Hispanica, Lusitana, Germanica et Hungarica, ut tabulae datorum (`data/<lang>.toml`) cum validatore servatae.
- Nota consilii de linguis in quibus aetas vel latus refert (Hungarica báty/öcs, Sinica ex patre/ex matre).
- Coniunctio cum `ged_io`: necessitudo inter duo identificatores personarum ex tabula GEDCOM.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) et pagina demonstrativa WebAssembly pro applicatione Arbore.

Nihil horum nondum perfectum est: quaeque res est negotium apertum in `docs/issues/`.

## Aedificare et probare

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Conferre

Lege `CONTRIBUTING.md`, elige negotium titulo `good first issue` notatum ex `docs/issues/` et pull request aperi. Nulla collatio nimis parva est: versus tabulae, probatio vel translatio numeratur.

## Exsecutio independens

Ex publicis specificationibus et libris scholasticis scripta; nullus codex fontis tertiorum exscriptus est (vide `CLEANROOM.md`).

## Licentia

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Subsidium

Trade-free: sine vestigatione, sine publicitate. Si utile est, auctorem iuvare potes: https://buymeacoffee.com/echo.of.the.strings
