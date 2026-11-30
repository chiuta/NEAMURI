# NEAMURI — pierwsze dziesięć zadań

[English](ISSUES.md) · [Română](ISSUES.ro.md) · [Français](ISSUES.fr.md) · [Italiano](ISSUES.it.md) · [Español](ISSUES.es.md) · [Português](ISSUES.pt.md) · [Deutsch](ISSUES.de.md) · [Magyar](ISSUES.hu.md) · [Українська](ISSUES.uk.md) · [Romani čhib](ISSUES.rmy.md) · [Türkçe](ISSUES.tr.md) · [Qırımtatarca](ISSUES.crh.md) · [Русский](ISSUES.ru.md) · [Српски](ISSUES.sr.md) · [Slovenčina](ISSUES.sk.md) · [Български](ISSUES.bg.md) · [Hrvatski](ISSUES.hr.md) · [Ελληνικά](ISSUES.el.md) · [ייִדיש](ISSUES.yi.md) · [Čeština](ISSUES.cs.md) · **Polski** · [Հայերեն](ISSUES.hy.md) · [Русиньскый язык](ISSUES.rue.md) · [Shqip](ISSUES.sq.md) · [Македонски](ISSUES.mk.md) · [Esperanto](ISSUES.eo.md) · [Latina](ISSUES.la.md)

Utwórz je na GitHubie poleceniem `scripts/create-issues.sh OWNER/REPO`. Aby zająć zadanie, skomentuj zgłoszenie.

1. **Gramatyka ścieżek i forma kanoniczna (rodzeństwo przyrodnie, krewni przyszywani, adopcja, ponowne małżeństwo)** — `good first issue`, `docs`, `area:model`
   Napisz `docs/PATHS.md` definiujące każdy `Step` i sposób normalizacji równoważnych ścieżek; dodaj testy dla 10 normalizacji.

2. **Rozszerz `Kin` o kuzynów dowolnego stopnia i oddalenia (kuzyn drugiego stopnia o jedno pokolenie oddalony…)** — `help wanted`, `area:model`
   Oblicz stopień/oddalenie z odległości do najniższego wspólnego przodka; testy względem opublikowanej tabeli (zacytuj ją).

3. **Rumuński: uzupełnij tabelę (powinowaci, dalsi krewni, rodzice chrzestni jako opcja)** — `good first issue`, `i18n`, `area:lang`
   Dodaj brakujące terminy z wariantami płci; jedna recenzja rodzimego użytkownika języka w wątku PR.

4. **Angielski: kuzyn oddalony o jedno pokolenie, przedrostki step- i half-** — `good first issue`, `i18n`, `area:lang`
   Tabela + testy; udokumentuj, że wyjście neutralne płciowo to osobny przełącznik.

5. **Francuski, włoski, hiszpański, portugalski, niemiecki, węgierski — jeden język na PR** — `good first issue`, `i18n`, `area:lang`
   Potrzebni rodzimi użytkownicy języków. Wybierz jeden język w zgłoszeniu; stosuj format tabeli z zadania 7.

6. **Języki, w których liczy się wiek (węgierski báty/öcs, chiński ze strony ojca/matki, …): notatka projektowa** — `help wanted`, `docs`, `area:model`
   Rozszerz `term` tak, aby przyjmował względny wiek i stronę rodziny bez łamania istniejących wywołań.

7. **Tabele terminów jako pliki danych (`data/<lang>.toml`) i walidator** — `help wanted`, `area:data`
   Schemat, ładowanie w czasie budowania, walidator wypisujący brakujące kombinacje pokrewieństwa/płci dla każdego języka.

8. **Integracja z `ged_io`: relacja między dwoma identyfikatorami osób** — `help wanted`, `area:gedcom`
   Za flagą funkcji cargo; BFS do najbliższego połączenia; przy wielu ścieżkach zwracaj najkrótszą.

9. **CLI: `neamuri relate FILE.ged ID1 ID2 --lang ro`** — `good first issue`, `area:cli`
   Zależy od zadania 8; wypisz termin i użytą ścieżkę; czytelny błąd dla nieznanych identyfikatorów.

10. **Kompilacja do WebAssembly i strona demonstracyjna łącząca się z aplikacją Arbore** — `help wanted`, `area:wasm`
   Statyczna strona w `docs/demo/`; udokumentuj, jak Arbore może wywołać moduł.
