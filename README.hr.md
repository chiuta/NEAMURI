# NEAMURI — Mehanizam srodstva: od puta u obiteljskom stablu do ispravnog izraza za rođaka, na mnogim jezicima; radi povrh GEDCOM parsera.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzija: 0.1.0-alpha.1 · Posljednje ažuriranje: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Stanje

Rani kostur (pre-alpha): radni prostor se gradi, a testovi prolaze u CI-ju. Svaka planirana značajka otvoren je zadatak u `docs/issues/`.

## Planirani opseg

- Gramatika puta s kanonskim oblikom (polubraća i polusestre, pastorci i srodnici po braku, posvojenje, ponovni brak) i izrazi srodstva za bratiće i sestrične bilo kojeg stupnja i koljena.
- Tablice izraza za rumunjski, engleski, francuski, talijanski, španjolski, portugalski, njemački i mađarski, pohranjene kao podatkovne datoteke (`data/<lang>.toml`) s validatorom.
- Dizajnerska bilješka za jezike u kojima su važni dob ili strana (mađarsko báty/öcs, kinesko po ocu/po majci).
- Integracija s `ged_io`: odnos između dva identifikatora osoba iz GEDCOM datoteke.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) i demonstracijska stranica WebAssembly za aplikaciju Arbore.

Ništa od ovoga još nije implementirano: svaka stavka otvoren je zadatak u `docs/issues/`.

## Izgradnja i testiranje

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Doprinos

Pročitajte `CONTRIBUTING.md`, odaberite zadatak označen s `good first issue` iz `docs/issues/` i otvorite pull request. Nijedan doprinos nije premalen: redak tablice, test ili prijevod — sve se računa.

## Neovisna implementacija

Napisano prema javnim specifikacijama i udžbenicima; nijedan tuđi izvorni kod nije kopiran (vidi `CLEANROOM.md`).

## Licencija

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Podrška

Trade-free: bez praćenja, bez reklama. Ako je koristan, možete podržati autora: https://buymeacoffee.com/echo.of.the.strings
