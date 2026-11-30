# NEAMURI — prvih deset zadataka

[English](ISSUES.md) · [Română](ISSUES.ro.md) · [Français](ISSUES.fr.md) · [Italiano](ISSUES.it.md) · [Español](ISSUES.es.md) · [Português](ISSUES.pt.md) · [Deutsch](ISSUES.de.md) · [Magyar](ISSUES.hu.md) · [Українська](ISSUES.uk.md) · [Romani čhib](ISSUES.rmy.md) · [Türkçe](ISSUES.tr.md) · [Qırımtatarca](ISSUES.crh.md) · [Русский](ISSUES.ru.md) · [Српски](ISSUES.sr.md) · [Slovenčina](ISSUES.sk.md) · [Български](ISSUES.bg.md) · **Hrvatski** · [Ελληνικά](ISSUES.el.md) · [ייִדיש](ISSUES.yi.md) · [Čeština](ISSUES.cs.md) · [Polski](ISSUES.pl.md) · [Հայերեն](ISSUES.hy.md) · [Русиньскый язык](ISSUES.rue.md) · [Shqip](ISSUES.sq.md) · [Македонски](ISSUES.mk.md) · [Esperanto](ISSUES.eo.md) · [Latina](ISSUES.la.md)

Izradite ih na GitHubu pomoću `scripts/create-issues.sh OWNER/REPO`. Komentirajte issue da biste ga preuzeli.

1. **Gramatika puta i kanonski oblik (polubraća/polusestre, pomajke/poočimi, posvojenje, ponovni brak)** — `good first issue`, `docs`, `area:model`
   Napisati `docs/PATHS.md` koji definira svaki `Step` i način normalizacije ekvivalentnih putova; dodati testove za 10 normalizacija.

2. **Proširiti `Kin` na rođake bilo kojeg stupnja i koljena (drugi rođak u koljenu odmaka…)** — `help wanted`, `area:model`
   Izračunati stupanj/odmak iz udaljenosti do najnižeg zajedničkog pretka; testovi prema objavljenoj shemi (navesti je).

3. **Rumunjski: dovršiti tablicu (tazbina, pradjedovi i prabake, kumovi kao neobvezno)** — `good first issue`, `i18n`, `area:lang`
   Dodati nedostajuće izraze s inačicama po spolu; jedan pregled izvornog govornika u niti PR‑a.

4. **Engleski: cousin once removed, prefiksi step- i half-** — `good first issue`, `i18n`, `area:lang`
   Tablica + testovi; dokumentirati da je rodno neutralan izlaz zaseban prekidač.

5. **Francuski, talijanski, španjolski, portugalski, njemački, mađarski — jedan jezik po PR‑u** — `good first issue`, `i18n`, `area:lang`
   Traže se izvorni govornici. Odaberite jedan jezik u issueu; slijedite format tablice iz issuea 7.

6. **Jezici u kojima je dob važna (mađarski báty/öcs, kineski očinski/majčinski, …): bilješka o dizajnu** — `help wanted`, `docs`, `area:model`
   Proširiti `term` da prima relativnu dob i stranu obitelji bez lomljenja postojećih pozivatelja.

7. **Tablice izraza kao datoteke s podacima (`data/<lang>.toml`) i validator** — `help wanted`, `area:data`
   Shema, učitavač pri izgradnji, validator koji navodi nedostajuće kombinacije srodstva/spola po jeziku.

8. **Integracija s `ged_io`: odnos između dva id‑a osoba** — `help wanted`, `area:gedcom`
   Iza cargo featurea; BFS do najbliže veze; više putova rješavati vraćanjem najkraćeg.

9. **CLI: `neamuri relate FILE.ged ID1 ID2 --lang ro`** — `good first issue`, `area:cli`
   Ovisi o issueu 8; ispisati izraz i korišteni put; jasna pogreška za nepoznate id‑ove.

10. **WebAssembly izgradnja i demo stranica koja se uklapa u aplikaciju Arbore** — `help wanted`, `area:wasm`
   Statična stranica u `docs/demo/`; dokumentirati kako Arbore može pozvati modul.
