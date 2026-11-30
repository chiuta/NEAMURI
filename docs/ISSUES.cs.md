# NEAMURI — prvních deset úkolů

[English](ISSUES.md) · [Română](ISSUES.ro.md) · [Français](ISSUES.fr.md) · [Italiano](ISSUES.it.md) · [Español](ISSUES.es.md) · [Português](ISSUES.pt.md) · [Deutsch](ISSUES.de.md) · [Magyar](ISSUES.hu.md) · [Українська](ISSUES.uk.md) · [Romani čhib](ISSUES.rmy.md) · [Türkçe](ISSUES.tr.md) · [Qırımtatarca](ISSUES.crh.md) · [Русский](ISSUES.ru.md) · [Српски](ISSUES.sr.md) · [Slovenčina](ISSUES.sk.md) · [Български](ISSUES.bg.md) · [Hrvatski](ISSUES.hr.md) · [Ελληνικά](ISSUES.el.md) · [ייִדיש](ISSUES.yi.md) · **Čeština** · [Polski](ISSUES.pl.md) · [Հայերեն](ISSUES.hy.md) · [Русиньскый язык](ISSUES.rue.md) · [Shqip](ISSUES.sq.md) · [Македонски](ISSUES.mk.md) · [Esperanto](ISSUES.eo.md) · [Latina](ISSUES.la.md)

Vytvořte je na GitHubu pomocí `scripts/create-issues.sh OWNER/REPO`. Úkol si přivlastníte komentářem u příslušného issue.

1. **Gramatika cest a kanonický tvar (nevlastní sourozenec, nevlastní příbuzní, adopce, nový sňatek)** — `good first issue`, `docs`, `area:model`
   Napište `docs/PATHS.md`, který definuje každý `Step` a způsob normalizace ekvivalentních cest; přidejte testy pro 10 normalizací.

2. **Rozšířit `Kin` na bratrance a sestřenice libovolného stupně a odstupu (druhý bratranec o generaci dál…)** — `help wanted`, `area:model`
   Vypočtěte stupeň/odstup z vzdáleností k nejnižšímu společnému předkovi; testy proti publikovanému schématu (uveďte ho).

3. **Rumunština: doplnit tabulku (příbuzní z manželství, praprarodiče a podobně, kmotři jako volitelné)** — `good first issue`, `i18n`, `area:lang`
   Přidejte chybějící termíny s variantami podle pohlaví; jedna kontrola rodilým mluvčím ve vlákně PR.

4. **Angličtina: bratranec o generaci dál, předpony step- a half-** — `good first issue`, `i18n`, `area:lang`
   Tabulka + testy; zdokumentujte, že rodově neutrální výstup je samostatný přepínač.

5. **Francouzština, italština, španělština, portugalština, němčina, maďarština — jeden jazyk na PR** — `good first issue`, `i18n`, `area:lang`
   Hledáme rodilé mluvčí. Vyberte jeden jazyk v issue; dodržte formát tabulky z issue 7.

6. **Jazyky, kde záleží na věku (maďarské báty/öcs, čínské otcovské/mateřské, …): návrhová poznámka** — `help wanted`, `docs`, `area:model`
   Rozšiřte `term` tak, aby přijímal relativní věk a stranu rodiny, aniž by se rozbili stávající volající.

7. **Tabulky termínů jako datové soubory (`data/<lang>.toml`) a validátor** — `help wanted`, `area:data`
   Schéma, načítání při sestavení, validátor, který pro každý jazyk vypíše chybějící kombinace příbuzenství/pohlaví.

8. **Integrace s `ged_io`: vztah mezi dvěma identifikátory osob** — `help wanted`, `area:gedcom`
   Za cargo feature; BFS k nejbližšímu spojení; více cest řešte vrácením nejkratší.

9. **CLI: `neamuri relate FILE.ged ID1 ID2 --lang ro`** — `good first issue`, `area:cli`
   Závisí na issue 8; vypište termín a použitou cestu; jasná chyba pro neznámá id.

10. **Sestavení pro WebAssembly a ukázková stránka, která se napojí na aplikaci Arbore** — `help wanted`, `area:wasm`
   Statická stránka v `docs/demo/`; zdokumentujte, jak může Arbore modul volat.
