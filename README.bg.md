# NEAMURI — Двигател за родство: от път в родословното дърво до правилния термин за роднина, на много езици; работи върху GEDCOM парсери.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · **Български** · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Версия: 0.1.0-alpha.1 · Последна актуализация: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Състояние

Ранен скелет (pre-alpha): работното пространство се компилира, а тестовете минават в CI. Всяка планирана функция е отворена задача в `docs/issues/`.

## Планиран обхват

- Граматика на пътя с канонична форма (полубратя и полусестри, доведени роднини, осиновяване, повторен брак) и роднински термини за братовчеди от всякаква степен и коляно.
- Таблици с термини за румънски, английски, френски, италиански, испански, португалски, немски и унгарски, съхранявани като файлове с данни (`data/<lang>.toml`) с валидатор.
- Проектна бележка за езици, в които възрастта или страната имат значение (унгарското báty/öcs, китайското по бащина/майчина линия).
- Интеграция с `ged_io`: връзката между два идентификатора на лица от GEDCOM файл.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) и демонстрационна страница WebAssembly за приложението Arbore.

Нищо от това още не е реализирано: всяка точка е отворена задача в `docs/issues/`.

## Компилиране и тестване

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Принос

Прочетете `CONTRIBUTING.md`, изберете задача с етикет `good first issue` от `docs/issues/` и отворете pull request. Никой принос не е твърде малък: ред в таблица, тест или превод — всичко се брои.

## Независима реализация

Написано по публични спецификации и учебници; не е копиран чужд изходен код (вижте `CLEANROOM.md`).

## Лиценз

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Подкрепа

Trade-free: без проследяване, без реклами. Ако е полезен, можете да подкрепите автора: https://buymeacoffee.com/echo.of.the.strings
