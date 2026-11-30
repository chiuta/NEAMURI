# NEAMURI — Motor farefisnie: nga rruga në pemën familjare te termi i duhur i të afërmit, në shumë gjuhë; punon mbi analizuesit GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versioni: 0.1.0-alpha.1 · Përditësuar së fundi: 22 nëntor 2026

🌐 https://neamuri.chiuta.ro

## Gjendja

Skelet i hershëm (para-alfa): hapësira e punës ndërtohet dhe testet kalojnë në CI. Çdo veçori e planifikuar është një detyrë e hapur te `docs/issues/`.

## Fusha e planifikuar

- Një gramatikë rrugësh me formë kanonike (gjysmëvëllezër, të afërm kamarë, birësim, rimartesë) dhe terma farefisnie për kushërinj të çdo shkalle dhe largësie.
- Tabela termash për rumanishten, anglishten, frëngjishten, italishten, spanjishten, portugalishten, gjermanishten dhe hungarishten, të ruajtura si skedarë të dhënash (`data/<lang>.toml`) me një vërtetues.
- Një shënim projektimi për gjuhët ku mosha ose ana ka rëndësi (báty/öcs në hungarisht, nga babai/nga nëna në kinezisht).
- Integrim me `ged_io`: marrëdhënia midis dy identifikuesve të individëve nga një skedar GEDCOM.
- Një CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) dhe një faqe demonstruese WebAssembly për aplikacionin Arbore.

Asnjëra nga këto nuk është zbatuar ende: çdo pikë është një detyrë e hapur te `docs/issues/`.

## Ndërtimi dhe testimi

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Kontribuo

Lexo `CONTRIBUTING.md`, zgjidh një detyrë me etiketën `good first issue` nga `docs/issues/` dhe hap një pull request. Asnjë kontribut nuk është shumë i vogël: një rresht tabele, një test ose një përkthim llogaritet.

## Zbatim i pavarur

Shkruar nga specifikime publike dhe tekste mësimore; nuk është kopjuar asnjë kod burimor i palëve të treta (shih `CLEANROOM.md`).

## Licenca

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Mbështetje

Trade-free: pa gjurmim, pa reklama. Nëse të vlen, mund ta mbështesësh autorin: https://buymeacoffee.com/echo.of.the.strings
