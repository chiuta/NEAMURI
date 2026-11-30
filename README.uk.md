# NEAMURI — Рушій спорідненості: від шляху в родовому дереві до правильного терміна родича, багатьма мовами; працює поверх парсерів GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · **Українська** · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Версія: 0.1.0-alpha.1 · Останнє оновлення: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Стан

Ранній каркас (pre-alpha): робочий простір збирається, а тести проходять у CI. Кожна запланована функція є відкритим завданням у `docs/issues/`.

## Запланований обсяг

- Граматика шляху з канонічною формою (зведені брати й сестри, родичі через вітчима/мачуху, усиновлення, повторний шлюб) і терміни спорідненості для двоюрідних родичів будь-якого ступеня й коліна.
- Таблиці термінів для румунської, англійської, французької, італійської, іспанської, португальської, німецької та угорської мов, що зберігаються як файли даних (`data/<lang>.toml`) із валідатором.
- Проєктна нотатка для мов, де має значення вік або сторона (угорське báty/öcs, китайське по батьківській/материнській лінії).
- Інтеграція з `ged_io`: зв’язок між двома ідентифікаторами осіб із файлу GEDCOM.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) і демонстраційна сторінка WebAssembly для застосунку Arbore.

Нічого з цього ще не реалізовано: кожен пункт є відкритим завданням у `docs/issues/`.

## Збирання й тестування

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Внесок

Прочитайте `CONTRIBUTING.md`, виберіть завдання з позначкою `good first issue` у `docs/issues/` і відкрийте pull request. Жоден внесок не є надто малим: рядок таблиці, тест або переклад — усе враховується.

## Незалежна реалізація

Написано за відкритими специфікаціями та підручниками; жодного стороннього вихідного коду не скопійовано (див. `CLEANROOM.md`).

## Ліцензія

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Підтримка

Trade-free: без стеження, без реклами. Якщо проєкт корисний, ви можете підтримати автора: https://buymeacoffee.com/echo.of.the.strings
