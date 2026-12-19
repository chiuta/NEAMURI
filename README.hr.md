# NEAMURI — Mehanizam srodstva: od puta u obiteljskom stablu do ispravnog izraza za rođaka, na mnogim jezicima; radi povrh GEDCOM parsera.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Verzija: 0.1.0-alpha.1 · Zadnje ažuriranje: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Stanje

Rani kostur (pre-alpha): radni prostor (workspace) se izgrađuje, a testovi prolaze u CI-ju. Svaka planirana značajka otvoren je zadatak u `docs/issues/`.

## Planirani opseg

- Gramatika putova s kanonskim oblikom (polubraća i polusestre, srodnici po očuhu ili maćehi, posvojenje, ponovni brak) i izrazi srodstva za bratiće i sestrične bilo kojeg stupnja i koljena.
- Tablice izraza za rumunjski, engleski, francuski, talijanski, španjolski, portugalski, njemački i mađarski, pohranjene kao podatkovne datoteke (`data/<lang>.toml`) s validatorom.
- Bilješka o dizajnu za jezike u kojima su važni dob ili strana (mađarski báty/öcs, kineska očeva/majčina linija).
- Integracija s `ged_io`: odnos između dvaju identifikatora osoba iz GEDCOM datoteke.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) i demonstracijska WebAssembly stranica za aplikaciju Arbore.

Ništa od toga još nije implementirano: svaka je stavka otvoren zadatak u `docs/issues/`.

## Izgradnja i testiranje

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Doprinos

Pročitajte `CONTRIBUTING.md`, odaberite zadatak s oznakom `good first issue` u `docs/issues/` i otvorite pull request. Nijedan doprinos nije premalen: redak tablice, test ili prijevod također se računaju.

## Neovisna implementacija

Napisano na temelju javnih specifikacija i udžbenika; nije kopiran nikakav izvorni kod trećih strana (vidi `CLEANROOM.md`).

<!-- fff:quality:start -->
## Kvaliteta i sigurnost

**Lighthouse** (2026-12-18; v12.8.2; emulacija mobilnog uređaja, lokalni poslužitelj bez kompresije): izvedba 97 · pristupačnost 100 · najbolje prakse 100 · SEO 92.

Ocjene su izmjerene na lokalnom poslužitelju bez kompresije; na drugim poslužiteljima rezultati se mogu razlikovati.

**Stranica kvalitete uživo:** dodajte `?calitate` adresi stranice (ili `#calitate` iza nje) da biste vidjeli krugove s ocjenama, provjere izvedbe izmjerene u vašem pregledniku i sigurnosne provjere (HTTPS, Content-Security-Policy, kolačići, poslužitelji trećih strana i više).

- **Content-Security-Policy:** stranica deklarira strogu politiku za skripte koja ne dopušta ni `unsafe-inline` ni `unsafe-eval`.
- **Nisu deklarirane vanjske veze:** stranica ne deklarira nijedan odlazni poslužitelj (egress: none).
- **Prijava ranjivosti:** pogledajte `SECURITY.md`.
- **Ažuriranja ovisnosti:** Dependabot je uključen (`.github/dependabot.yml`).

Pojedinosti o posljednjim provjerama (formatiranje, linting, testovi, revizija ovisnosti) nalaze se u glavnom README-u.
<!-- fff:quality:end -->

## Licenca

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Podrška

Trade-free: bez praćenja i bez oglasa. Ako vam je korisno, možete podržati autora: https://buymeacoffee.com/echo.of.the.strings
