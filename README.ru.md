# NEAMURI — Движок родства: от пути в родословном древе к верному термину родства, на многих языках; работает поверх парсеров GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · **Русский** · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Версия: 0.1.0-alpha.1 · Последнее обновление: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Статус

Ранний каркас (pre-alpha): рабочее пространство собирается, а тесты проходят в CI. Каждая запланированная функция является открытой задачей в `docs/issues/`.

## Планируемый объём

- Грамматика пути с канонической формой (единокровные и единоутробные братья и сёстры, сводные родственники, усыновление, повторный брак) и термины родства для двоюродных родственников любой степени и колена.
- Таблицы терминов для румынского, английского, французского, итальянского, испанского, португальского, немецкого и венгерского языков, хранящиеся как файлы данных (`data/<lang>.toml`) с валидатором.
- Проектная заметка для языков, где важны возраст или сторона (венгерское báty/öcs, китайское по отцовской/материнской линии).
- Интеграция с `ged_io`: родство между двумя идентификаторами лиц из файла GEDCOM.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) и демонстрационная страница WebAssembly для приложения Arbore.

Ничего из этого ещё не реализовано: каждый пункт является открытой задачей в `docs/issues/`.

## Сборка и тестирование

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Вклад

Прочитайте `CONTRIBUTING.md`, выберите задачу с меткой `good first issue` из `docs/issues/` и откройте pull request. Ни один вклад не слишком мал: строка таблицы, тест или перевод — всё считается.

## Независимая реализация

Написано по открытым спецификациям и учебникам; сторонний исходный код не копировался (см. `CLEANROOM.md`).

## Лицензия

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Поддержка

Trade-free: без отслеживания, без рекламы. Если проект полезен, вы можете поддержать автора: https://buymeacoffee.com/echo.of.the.strings
