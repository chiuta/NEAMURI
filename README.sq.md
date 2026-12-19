# NEAMURI — Motor i farefisit: nga një rrugë në pemën e familjes te termi i duhur i farefisit, në shumë gjuhë; punon mbi analizuesit GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versioni: 0.1.0-alpha.1 · Përditësuar së fundi: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Gjendja

Skelet i hershëm (pre-alpha): hapësira e punës (workspace) ndërtohet dhe testet kalojnë në CI. Çdo veçori e planifikuar është një detyrë e hapur në `docs/issues/`.

## Qëllimi i planifikuar

- Një gramatikë shtegjesh me formë kanonike (gjysmëvëllezër, farefis nga martesa e prindit, birësim, rimartesë) dhe terma farefisi për kushërinjtë e çdo shkalle dhe brezi.
- Tabela termash për rumanishten, anglishten, frëngjishten, italishten, spanjishten, portugalishten, gjermanishten dhe hungarishten, të ruajtura si skedarë të dhënash (`data/<lang>.toml`) me një validues.
- Një shënim projektimi për gjuhët ku ka rëndësi mosha ose ana (hungarishtja báty/öcs, kinezishtja ana e babait/e nënës).
- Integrim me `ged_io`: marrëdhënia mes dy identifikuesve të individëve nga një skedar GEDCOM.
- Një CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) dhe një faqe demonstruese WebAssembly për aplikacionin Arbore.

Asnjë prej këtyre nuk është zbatuar ende: çdo pikë është një detyrë e hapur në `docs/issues/`.

## Ndërtimi dhe testimi

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Kontribuoni

Lexoni `CONTRIBUTING.md`, zgjidhni një detyrë me etiketën `good first issue` nga `docs/issues/` dhe hapni një pull request. Asnjë kontribut nuk është shumë i vogël: një rresht tabele, një test ose një përkthim llogaritet.

## Zbatim i pavarur

Shkruar nga specifikime publike dhe tekste shkollore; nuk është kopjuar asnjë kod burimor i palëve të treta (shihni `CLEANROOM.md`).

<!-- fff:quality:start -->
## Cilësia dhe siguria

**Lighthouse** (2026-12-18; v12.8.2; emulim për pajisje mobile, server lokal pa kompresim): performanca 97 · aksesueshmëria 100 · praktikat më të mira 100 · SEO 92.

Pikët u matën në një server lokal pa kompresim; në serverë të tjerë rezultatet mund të ndryshojnë.

**Faqja e cilësisë në kohë reale:** shtoni `?calitate` te adresa e faqes (ose `#calitate` pas saj) për të parë unazat e pikëve, kontrollet e performancës të matura në shfletuesin tuaj dhe kontrollet e sigurisë (HTTPS, Content-Security-Policy, cookie, serverët e palëve të treta dhe të tjera).

- **Content-Security-Policy:** faqja deklaron një politikë të rreptë për skriptet, e cila nuk lejon as `unsafe-inline`, as `unsafe-eval`.
- **Nuk deklarohet asnjë lidhje e jashtme:** faqja nuk deklaron asnjë server dalës (egress: none).
- **Raportimi i cenueshmërive:** shihni `SECURITY.md`.
- **Përditësimet e varësive:** Dependabot është i aktivizuar (`.github/dependabot.yml`).

Hollësitë e kontrolleve më të fundit (formatimi, linting, testet, auditimi i varësive) gjenden në README-n kryesor.
<!-- fff:quality:end -->

## Licenca

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Mbështetja

Trade-free: pa gjurmim, pa reklama. Nëse ju vlen, mund ta mbështesni autorin: https://buymeacoffee.com/echo.of.the.strings
