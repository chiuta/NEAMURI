# NEAMURI — Механизам за сродство: од патека во семејното стебло до точниот сродствен термин, на повеќе јазици; работи врз GEDCOM-парсери.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · **Македонски** · [Esperanto](README.eo.md) · [Latina](README.la.md)

Верзија: 0.1.0-alpha.1 · Последно ажурирање: 22 ноември 2026

🌐 https://neamuri.chiuta.ro

## Состојба

Рана скелетна верзија (пред-алфа): работниот простор се гради и тестовите поминуваат во CI. Секоја планирана функција е отворена задача во `docs/issues/`.

## Планиран опсег

- Граматика на патеки со канонска форма (полубраќа и полусестри, посинци и полусродници, посвојување, повторен брак) и сродствени термини за братучеди од кој било степен и колено.
- Табели со термини за романски, англиски, француски, италијански, шпански, португалски, германски и унгарски јазик, чувани како датотеки со податоци (`data/<lang>.toml`) со валидатор.
- Дизајнерска белешка за јазици во кои е важна возраста или страната (унгарското báty/öcs, кинеските термини по татко/по мајка).
- Интеграција со `ged_io`: врската меѓу два идентификатори на лица од GEDCOM-датотека.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) и демонстративна WebAssembly-страница за апликацијата Arbore.

Ништо од ова сѐ уште не е имплементирано: секоја ставка е отворена задача во `docs/issues/`.

## Градење и тестирање

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Придонесете

Прочитајте го `CONTRIBUTING.md`, изберете задача означена со `good first issue` од `docs/issues/` и отворете pull request. Ниеден придонес не е премал: ред во табела, тест или превод се бројат.

## Независна имплементација

Напишано според јавни спецификации и учебници; не е копиран никаков изворен код од трети лица (видете `CLEANROOM.md`).

## Лиценца

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Поддршка

Trade-free: без следење, без реклами. Ако ви е корисно, можете да го поддржите авторот: https://buymeacoffee.com/echo.of.the.strings
