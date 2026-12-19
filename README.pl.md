# NEAMURI — Silnik pokrewieństwa: od ścieżki w drzewie genealogicznym do właściwego określenia pokrewieństwa, w wielu językach; działa na bazie parserów GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Wersja: 0.1.0-alpha.1 · Ostatnia aktualizacja: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Stan

Wczesny szkielet (pre-alpha): przestrzeń robocza (workspace) się buduje, a testy przechodzą w CI. Każda planowana funkcja to otwarte zadanie w `docs/issues/`.

## Planowany zakres

- Gramatyka ścieżek z formą kanoniczną (przyrodnie rodzeństwo, krewni przybrani, adopcja, ponowne małżeństwo) oraz określenia pokrewieństwa dla kuzynów dowolnego stopnia i pokolenia.
- Tabele określeń dla języka rumuńskiego, angielskiego, francuskiego, włoskiego, hiszpańskiego, portugalskiego, niemieckiego i węgierskiego, przechowywane jako pliki danych (`data/<lang>.toml`) z walidatorem.
- Notatka projektowa dla języków, w których liczy się wiek lub strona (węgierskie báty/öcs, chińskie określenia po ojcu/po matce).
- Integracja z `ged_io`: relacja między dwoma identyfikatorami osób z pliku GEDCOM.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) i strona demonstracyjna WebAssembly dla aplikacji Arbore.

Nic z tego nie jest jeszcze zaimplementowane: każdy punkt to otwarte zadanie w `docs/issues/`.

## Budowanie i testowanie

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Współtworzenie

Przeczytaj `CONTRIBUTING.md`, wybierz zadanie oznaczone `good first issue` z `docs/issues/` i otwórz pull request. Żaden wkład nie jest zbyt mały: wiersz tabeli, test czy tłumaczenie — wszystko się liczy.

## Niezależna implementacja

Napisane na podstawie publicznych specyfikacji i podręczników; nie skopiowano żadnego kodu źródłowego stron trzecich (zob. `CLEANROOM.md`).

<!-- fff:quality:start -->
## Jakość i bezpieczeństwo

**Lighthouse** (2026-12-18; v12.8.2; emulacja urządzenia mobilnego, lokalny serwer bez kompresji): wydajność 97 · dostępność 100 · dobre praktyki 100 · SEO 92.

Wyniki punktowe zmierzono na lokalnym serwerze bez kompresji; na innych serwerach rezultaty mogą się różnić.

**Strona jakości na żywo:** aby zobaczyć kółka z wynikami, kontrole wydajności mierzone we własnej przeglądarce oraz kontrole bezpieczeństwa (HTTPS, Content-Security-Policy, pliki cookie, serwery podmiotów trzecich i więcej), należy dodać do adresu strony `?calitate` (lub za nim `#calitate`).

- **Content-Security-Policy:** strona deklaruje rygorystyczną politykę dla skryptów, która nie zezwala ani na `unsafe-inline`, ani na `unsafe-eval`.
- **Brak zadeklarowanych połączeń zewnętrznych:** strona nie deklaruje żadnych serwerów wychodzących (egress: none).
- **Zgłaszanie podatności:** zob. `SECURITY.md`.
- **Aktualizacje zależności:** Dependabot jest włączony (`.github/dependabot.yml`).

Szczegóły najnowszych kontroli (formatowanie, linting, testy, audyt zależności) znajdują się w głównym README.
<!-- fff:quality:end -->

## Licencja

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Wsparcie

Trade-free: bez śledzenia i bez reklam. Jeśli jest dla Ciebie przydatne, możesz wesprzeć autora: https://buymeacoffee.com/echo.of.the.strings
