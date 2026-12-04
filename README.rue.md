# NEAMURI — Механізм сродства: од шляху в родословнім древі ку правому назвіску сродника, в многых языках; роботать на основі парсерів GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · **Русиньскый язык** · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Верзія: 0.1.0-alpha.1 · Остатня актуалізація: 22. новембра 2026

🌐 https://neamuri.chiuta.ro

## Стан

Ранній скелет (пре-алфа): робочій простір ся будує, а тесты проходять в CI. Кажда планована функція є отвореным дїлом в `docs/issues/`.

## Планованый обсяг

- Ґраматіка шляхів з каноничнов формов (полубратя и полусестры, прибрані сродници, адопція, повторне женячка/выдаваня) и назвіска сродства про кузинів любого ступня и одалїня.
- Таблічкы термінів про румуньску, анґліцьку, француску, талияньску, гішпаньску, портуґальску, нїмецьку и мадярьску мову, придержуваны як датовы файлы (`data/<lang>.toml`) з валідатором.
- Проєктна замітка про мовы, в якых важный є вік або сторона (мадярьске báty/öcs, чіньске по отцёви/по матери).
- Інтеґрація з `ged_io`: сродство медзи двома ідентіфікаторами особ з файлу GEDCOM.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) и демонстрачна сторінка WebAssembly про додаток Arbore.

Ніч з того іщі не є реалізована: кажда позіція є отвореным дїлом в `docs/issues/`.

## Будованя и тестованя

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Участь

Прочітайте `CONTRIBUTING.md`, выберьте дїло з познаков `good first issue` з `docs/issues/` и отворьте pull request. Жаден внесок не є заменшый: рядок таблічкы, тест або переклад ся рахують.

## Незалежна реалізація

Написане на основі публічных специфікацій и підручників; жаден чуджій жрідловый код не быв скопірованый (відь `CLEANROOM.md`).

## Ліценція

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Підтримка

Trade-free: без слїдованя, без реклам. Єслі є про вас хосенне, можете підперти автора: https://buymeacoffee.com/echo.of.the.strings
