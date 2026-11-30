# NEAMURI — Engine příbuzenství: od cesty v rodokmenu ke správnému příbuzenskému termínu, v mnoha jazycích; funguje nad parsery GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verze: 0.1.0-alpha.1 · Naposledy aktualizováno: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Stav

Raná kostra (pre-alpha): pracovní prostor se sestavuje a testy v CI procházejí. Každá plánovaná funkce je otevřený úkol v `docs/issues/`.

## Plánovaný rozsah

- Gramatika cesty s kanonickým tvarem (nevlastní sourozenci, nevlastní příbuzní, osvojení, opětovný sňatek) a příbuzenské termíny pro bratrance a sestřenice libovolného stupně a kolene.
- Tabulky termínů pro rumunštinu, angličtinu, francouzštinu, italštinu, španělštinu, portugalštinu, němčinu a maďarštinu, uložené jako datové soubory (`data/<lang>.toml`) s validátorem.
- Návrhová poznámka pro jazyky, kde záleží na věku nebo straně (maďarské báty/öcs, čínské po otci/po matce).
- Integrace s `ged_io`: vztah mezi dvěma identifikátory osob ze souboru GEDCOM.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) a demonstrační stránka WebAssembly pro aplikaci Arbore.

Nic z toho zatím není implementováno: každá položka je otevřený úkol v `docs/issues/`.

## Sestavení a testování

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Přispívání

Přečtěte si `CONTRIBUTING.md`, vyberte si úkol označený `good first issue` z `docs/issues/` a otevřete pull request. Žádný příspěvek není příliš malý: řádek tabulky, test nebo překlad se počítá.

## Nezávislá implementace

Napsáno z veřejných specifikací a učebnic; žádný cizí zdrojový kód nebyl zkopírován (viz `CLEANROOM.md`).

## Licence

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Podpora

Trade-free: bez sledování, bez reklam. Pokud je užitečný, můžete autora podpořit: https://buymeacoffee.com/echo.of.the.strings
