# NEAMURI — Parenceca motoro: de vojo en la genealogia arbo al la ĝusta parenceca termino, en multaj lingvoj; funkcias super GEDCOM-analiziloj.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versio: 0.1.0-alpha.1 · Laste ĝisdatigita: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Stato

Frua skeleto (pre-alpha): la laborspaco (workspace) konstruiĝas kaj la testoj pasas en CI. Ĉiu planita funkcio estas malferma tasko en `docs/issues/`.

## Planita amplekso

- Gramatiko de vojoj kun kanona formo (duonfratoj, bofamilianoj, adopto, rekunedziĝo) kaj parencecaj terminoj por kuzoj de iu ajn grado kaj generacia distanco.
- Tabeloj de terminoj por la rumana, angla, franca, itala, hispana, portugala, germana kaj hungara, konservitaj kiel datumdosieroj (`data/<lang>.toml`) kun validigilo.
- Projekta noto por lingvoj, kie gravas aĝo aŭ flanko (hungara báty/öcs, ĉina patra/patrina).
- Integriĝo kun `ged_io`: la rilato inter du personaj identigiloj el GEDCOM-dosiero.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) kaj WebAssembly-demonstra paĝo por la aplikaĵo Arbore.

Nenio el tio ankoraŭ estas realigita: ĉiu punkto estas malferma tasko en `docs/issues/`.

## Konstruado kaj testado

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Kontribui

Legu `CONTRIBUTING.md`, elektu taskon kun la etikedo `good first issue` el `docs/issues/` kaj malfermu pull request. Neniu kontribuo estas tro malgranda: tabellinio, testo aŭ traduko ankaŭ validas.

## Sendependa realigo

Verkita laŭ publikaj specifoj kaj lernolibroj; neniu fremda fontkodo estis kopiita (vidu `CLEANROOM.md`).

<!-- fff:quality:start -->
## Kvalito kaj sekureco

**Lighthouse** (2026-12-18; v12.8.2; poŝtelefona emulado, loka servilo sen kunpremo): rendimento 97 · alirebleco 100 · bonaj praktikoj 100 · SEO 92.

La poentoj estis mezuritaj sur loka servilo sen kunpremo; la rezultoj sur aliaj serviloj povas diferenci.

**Viva kvalita paĝo:** aldonu `?calitate` al la adreso de la paĝo (aŭ `#calitate` post ĝi) por vidi ringojn de poentoj, rendimentajn kontrolojn mezuritajn en via propra retumilo kaj sekurecajn kontrolojn (HTTPS, Content-Security-Policy, kuketoj, gastigantoj de triaj partioj kaj pli).

- **Content-Security-Policy:** la paĝo deklaras striktan politikon por skriptoj, kiu permesas nek `unsafe-inline` nek `unsafe-eval`.
- **Neniuj eksteraj konektoj deklaritaj:** la paĝo deklaras neniun eliran gastiganton (egress: none).
- **Raportado de vundeblecoj:** vidu `SECURITY.md`.
- **Ĝisdatigoj de dependecoj:** Dependabot estas ŝaltita (`.github/dependabot.yml`).

Detaloj pri la plej lastaj kontroloj (formatado, linting, testoj, revizio de dependecoj) troviĝas en la ĉefa README.
<!-- fff:quality:end -->

## Licenco

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Subteno

Trade-free: sen spurado kaj sen reklamoj. Se ĝi utilas al vi, vi povas subteni la aŭtoron: https://buymeacoffee.com/echo.of.the.strings
