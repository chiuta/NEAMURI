# NEAMURI — Parenceca motoro: de vojo en la genealogia arbo al la ĝusta parenca termino, en multaj lingvoj; funkcias super GEDCOM-analiziloj.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

Versio: 0.1.0-alpha.1 · Laste ĝisdatigita: 22 novembro 2026

🌐 https://neamuri.chiuta.ro

## Stato

Frua skeleto (antaŭ-alfa): la laborspaco konstruiĝas kaj la testoj trapasas en CI. Ĉiu planita funkcio estas malferma tasko en `docs/issues/`.

## Planita amplekso

- Vojgramatiko kun kanona formo (duonfratoj, bofamanoj, adopto, reedziĝo) kaj parencaj terminoj por kuzoj de iu ajn grado kaj disigo.
- Terminaj tabeloj por la rumana, angla, franca, itala, hispana, portugala, germana kaj hungara, konservitaj kiel datumdosieroj (`data/<lang>.toml`) kun validigilo.
- Projekta noto pri lingvoj, en kiuj aĝo aŭ flanko gravas (hungaraj báty/öcs, ĉinaj patra/patrina flanko).
- Integriĝo kun `ged_io`: la rilato inter du individuaj identigiloj el GEDCOM-dosiero.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) kaj WebAssembly-demonstra paĝo por la aplikaĵo Arbore.

Nenio el tio estas ankoraŭ realigita: ĉiu punkto estas malferma tasko en `docs/issues/`.

## Konstrui kaj testi

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Kontribui

Legu `CONTRIBUTING.md`, elektu taskon markitan `good first issue` el `docs/issues/` kaj malfermu pull request. Neniu kontribuo estas tro malgranda: tabellinio, testo aŭ traduko validas.

## Sendependa realigo

Verkita laŭ publikaj specifoj kaj lernolibroj; neniu fontkodo de triaj partioj estas kopiita (vidu `CLEANROOM.md`).

## Licenco

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Subteno

Trade-free: sen spurado, sen reklamoj. Se ĝi utilas, vi povas subteni la aŭtoron: https://buymeacoffee.com/echo.of.the.strings
