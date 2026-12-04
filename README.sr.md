# NEAMURI — Мотор сродства: од путање у породичном стаблу до исправног термина за сродника, на многим језицима; ради изнад GEDCOM парсера.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · **Српски** · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Верзија: 0.1.0-alpha.1 · Последње ажурирање: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Стање

Рани костур (pre-alpha): радни простор се гради, а тестови пролазе у CI-ју. Свака планирана функција је отворени задатак у `docs/issues/`.

## Планирани обим

- Граматика путање са канонским обликом (полубраћа и полусестре, посродници, усвојење, поновни брак) и термини сродства за рођаке било ког степена и колена.
- Табеле термина за румунски, енглески, француски, италијански, шпански, португалски, немачки и мађарски језик, похрањене као датотеке података (`data/<lang>.toml`) са валидатором.
- Пројектна белешка за језике у којима су битни старост или страна (мађарско báty/öcs, кинеско по оцу/по мајци).
- Интеграција са `ged_io`: сродство између два идентификатора особа из GEDCOM датотеке.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) и демонстрациона страница WebAssembly за апликацију Arbore.

Ништа од овога још није имплементирано: свака ставка је отворени задатак у `docs/issues/`.

## Изградња и тестирање

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Допринос

Прочитајте `CONTRIBUTING.md`, изаберите задатак означен са `good first issue` из `docs/issues/` и отворите pull request. Ниједан допринос није премали: ред у табели, тест или превод — све се рачуна.

## Независна имплементација

Написано на основу јавних спецификација и уџбеника; ниједан туђи изворни код није копиран (видите `CLEANROOM.md`).

## Лиценца

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Подршка

Trade-free: без праћења, без реклама. Ако је корисно, можете подржати аутора: https://buymeacoffee.com/echo.of.the.strings
