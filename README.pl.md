# NEAMURI — Silnik pokrewieństwa: od ścieżki w drzewie genealogicznym do właściwego określenia krewnego, w wielu językach; działa na bazie parserów GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Wersja: 0.1.0-alpha.1 · Ostatnia aktualizacja: 22 listopada 2026

🌐 https://neamuri.chiuta.ro

## Stan

Wczesny szkielet (pre-alfa): obszar roboczy się buduje, a testy przechodzą w CI. Każda planowana funkcja jest otwartym zadaniem w `docs/issues/`.

## Planowany zakres

- Gramatyka ścieżek z formą kanoniczną (rodzeństwo przyrodnie, krewni przyszywani, adopcja, ponowne małżeństwo) oraz określenia pokrewieństwa dla kuzynów dowolnego stopnia i oddalenia.
- Tabele terminów dla języka rumuńskiego, angielskiego, francuskiego, włoskiego, hiszpańskiego, portugalskiego, niemieckiego i węgierskiego, przechowywane jako pliki danych (`data/<lang>.toml`) wraz z walidatorem.
- Notatka projektowa dla języków, w których liczy się wiek lub strona rodziny (węgierskie báty/öcs, chińskie określenia po ojcu/po matce).
- Integracja z `ged_io`: relacja między dwoma identyfikatorami osób z pliku GEDCOM.
- Interfejs wiersza poleceń (`neamuri relate FILE.ged ID1 ID2 --lang ro`) oraz strona demonstracyjna WebAssembly dla aplikacji Arbore.

Nic z tego nie jest jeszcze zaimplementowane: każdy punkt jest otwartym zadaniem w `docs/issues/`.

## Budowanie i testowanie

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Współtworzenie

Przeczytaj `CONTRIBUTING.md`, wybierz zadanie oznaczone `good first issue` z `docs/issues/` i otwórz pull request. Żaden wkład nie jest zbyt mały: wiersz tabeli, test czy tłumaczenie się liczą.

## Niezależna implementacja

Napisane na podstawie publicznych specyfikacji i podręczników; nie skopiowano żadnego kodu źródłowego osób trzecich (zob. `CLEANROOM.md`).

## Licencja

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Wsparcie

Trade-free: bez śledzenia, bez reklam. Jeśli program jest przydatny, możesz wesprzeć autora: https://buymeacoffee.com/echo.of.the.strings
