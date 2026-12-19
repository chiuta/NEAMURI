# NEAMURI — Nástroj příbuzenství: od cesty v rodokmenu ke správnému příbuzenskému termínu v mnoha jazycích; funguje nad parsery GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Verze: 0.1.0-alpha.1 · Poslední aktualizace: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Stav

Raná kostra (pre-alpha): pracovní prostor (workspace) se sestaví a testy v CI procházejí. Každá plánovaná funkce je otevřený úkol v `docs/issues/`.

## Plánovaný rozsah

- Gramatika cest s kanonickým tvarem (nevlastní sourozenci, nevlastní příbuzní, adopce, opětovný sňatek) a příbuzenské termíny pro bratrance a sestřenice libovolného stupně a posunu generací.
- Tabulky termínů pro rumunštinu, angličtinu, francouzštinu, italštinu, španělštinu, portugalštinu, němčinu a maďarštinu, uložené jako datové soubory (`data/<lang>.toml`) s validátorem.
- Návrhová poznámka pro jazyky, kde záleží na věku nebo straně (maďarské báty/öcs, čínská otcovská/mateřská linie).
- Integrace s `ged_io`: vztah mezi dvěma identifikátory osob ze souboru GEDCOM.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) a ukázková stránka WebAssembly pro aplikaci Arbore.

Nic z toho zatím není implementováno: každá položka je otevřený úkol v `docs/issues/`.

## Sestavení a testování

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Přispívání

Přečtěte si `CONTRIBUTING.md`, vyberte úkol se štítkem `good first issue` v `docs/issues/` a otevřete pull request. Žádný příspěvek není příliš malý: řádek tabulky, test nebo překlad se počítají.

## Nezávislá implementace

Napsáno na základě veřejných specifikací a učebnic; žádný zdrojový kód třetích stran nebyl zkopírován (viz `CLEANROOM.md`).

<!-- fff:quality:start -->
## Kvalita a bezpečnost

**Lighthouse** (2026-12-18; v12.8.2; emulace mobilního zařízení, místní server bez komprese): výkon 97 · přístupnost 100 · doporučené postupy 100 · SEO 92.

Skóre bylo měřeno na místním serveru bez komprese; na jiných serverech se výsledky mohou lišit.

**Živá stránka o kvalitě:** připojte k adrese stránky `?calitate` (nebo za ni `#calitate`), abyste viděli kruhy se skóre, kontroly výkonu měřené ve vašem vlastním prohlížeči a bezpečnostní kontroly (HTTPS, Content-Security-Policy, cookies, servery třetích stran a další).

- **Content-Security-Policy:** stránka deklaruje přísnou politiku pro skripty, která nepovoluje ani `unsafe-inline`, ani `unsafe-eval`.
- **Nejsou deklarována žádná externí spojení:** stránka nedeklaruje žádné odchozí servery (egress: none).
- **Hlášení zranitelností:** viz `SECURITY.md`.
- **Aktualizace závislostí:** Dependabot je zapnutý (`.github/dependabot.yml`).

Podrobnosti o posledních kontrolách (formátování, linting, testy, audit závislostí) jsou v hlavním README.
<!-- fff:quality:end -->

## Licence

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Podpora

Trade-free: bez sledování a bez reklam. Pokud je to pro vás užitečné, můžete autora podpořit: https://buymeacoffee.com/echo.of.the.strings
