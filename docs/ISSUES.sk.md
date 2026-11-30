# NEAMURI — prvých desať úloh

[English](ISSUES.md) · [Română](ISSUES.ro.md) · [Français](ISSUES.fr.md) · [Italiano](ISSUES.it.md) · [Español](ISSUES.es.md) · [Português](ISSUES.pt.md) · [Deutsch](ISSUES.de.md) · [Magyar](ISSUES.hu.md) · [Українська](ISSUES.uk.md) · [Romani čhib](ISSUES.rmy.md) · [Türkçe](ISSUES.tr.md) · [Qırımtatarca](ISSUES.crh.md) · [Русский](ISSUES.ru.md) · [Српски](ISSUES.sr.md) · **Slovenčina** · [Български](ISSUES.bg.md) · [Hrvatski](ISSUES.hr.md) · [Ελληνικά](ISSUES.el.md) · [ייִדיש](ISSUES.yi.md) · [Čeština](ISSUES.cs.md) · [Polski](ISSUES.pl.md) · [Հայերեն](ISSUES.hy.md) · [Русиньскый язык](ISSUES.rue.md) · [Shqip](ISSUES.sq.md) · [Македонски](ISSUES.mk.md) · [Esperanto](ISSUES.eo.md) · [Latina](ISSUES.la.md)

Vytvorte ich na GitHube pomocou `scripts/create-issues.sh OWNER/REPO`. Úlohu si zaberiete komentárom v issue.

1. **Gramatika ciest a kanonický tvar (nevlastný súrodenec, nevlastní príbuzní, adopcia, opätovný sobáš)** — `good first issue`, `docs`, `area:model`
   Napísať `docs/PATHS.md`, ktorý definuje každý `Step` a spôsob normalizácie ekvivalentných ciest; pridať testy pre 10 normalizácií.

2. **Rozšíriť `Kin` o bratrancov ľubovoľného stupňa a posunu (bratranec druhého stupňa raz posunutý…)** — `help wanted`, `area:model`
   Vypočítať stupeň/posun zo vzdialeností k najnižšiemu spoločnému predkovi; testy voči publikovanej tabuľke (uveďte ju).

3. **Rumunčina: doplniť tabuľku (príbuzní z manželstva, prastarí príbuzní, krstní rodičia ako voliteľné)** — `good first issue`, `i18n`, `area:lang`
   Pridať chýbajúce pojmy s variantmi podľa pohlavia; jedna recenzia rodeného hovoriaceho vo vlákne PR.

4. **Angličtina: cousin once removed, predpony step- a half-** — `good first issue`, `i18n`, `area:lang`
   Tabuľka + testy; zdokumentovať, že rodovo neutrálny výstup je samostatný prepínač.

5. **Francúzština, taliančina, španielčina, portugalčina, nemčina, maďarčina — jeden jazyk na PR** — `good first issue`, `i18n`, `area:lang`
   Hľadajú sa rodení hovoriaci. Vyberte si jeden jazyk v issue; dodržte formát tabuľky z issue 7.

6. **Jazyky, kde záleží na veku (maďarské báty/öcs, čínske otcovské/materské, …): návrhová poznámka** — `help wanted`, `docs`, `area:model`
   Rozšíriť `term` tak, aby prijímal relatívny vek a stranu rodiny bez narušenia existujúcich volajúcich.

7. **Tabuľky pojmov ako dátové súbory (`data/<lang>.toml`) a validátor** — `help wanted`, `area:data`
   Schéma, načítavač pri zostavení, validátor, ktorý vypíše chýbajúce kombinácie príbuzenstva/pohlavia pre každý jazyk.

8. **Integrácia s `ged_io`: vzťah medzi dvoma identifikátormi osôb** — `help wanted`, `area:gedcom`
   Za feature v cargo; BFS k najbližšiemu spojeniu; pri viacerých cestách vrátiť najkratšiu.

9. **CLI: `neamuri relate FILE.ged ID1 ID2 --lang ro`** — `good first issue`, `area:cli`
   Závisí od issue 8; vypísať pojem a použitú cestu; jasná chyba pre neznáme identifikátory.

10. **Zostavenie pre WebAssembly a ukážková stránka, ktorá sa napojí na aplikáciu Arbore** — `help wanted`, `area:wasm`
   Statická stránka v `docs/demo/`; zdokumentovať, ako môže Arbore volať modul.
