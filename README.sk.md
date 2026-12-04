# NEAMURI — Engine príbuzenstva: od cesty v rodokmeni k správnemu príbuzenskému termínu, vo viacerých jazykoch; funguje nad parsermi GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzia: 0.1.0-alpha.1 · Posledná aktualizácia: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Stav

Raná kostra (pre-alpha): pracovný priestor sa zostavuje a testy prechádzajú v CI. Každá plánovaná funkcia je otvorená úloha v `docs/issues/`.

## Plánovaný rozsah

- Gramatika cesty s kanonickou formou (nevlastní súrodenci, nevlastní príbuzní, osvojenie, opätovný sobáš) a príbuzenské termíny pre bratrancov a sesternice ľubovoľného stupňa a kolena.
- Tabuľky termínov pre rumunčinu, angličtinu, francúzštinu, taliančinu, španielčinu, portugalčinu, nemčinu a maďarčinu, uložené ako dátové súbory (`data/<lang>.toml`) s validátorom.
- Návrhová poznámka pre jazyky, v ktorých záleží na veku alebo strane (maďarské báty/öcs, čínske po otcovi/po matke).
- Integrácia s `ged_io`: vzťah medzi dvoma identifikátormi osôb zo súboru GEDCOM.
- CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) a demonštračná stránka WebAssembly pre aplikáciu Arbore.

Nič z toho zatiaľ nie je implementované: každá položka je otvorená úloha v `docs/issues/`.

## Zostavenie a testovanie

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Prispievanie

Prečítajte si `CONTRIBUTING.md`, vyberte si úlohu označenú `good first issue` z `docs/issues/` a otvorte pull request. Žiadny príspevok nie je príliš malý: riadok tabuľky, test alebo preklad sa počíta.

## Nezávislá implementácia

Napísané z verejných špecifikácií a učebníc; žiadny cudzí zdrojový kód nebol skopírovaný (pozri `CLEANROOM.md`).

## Licencia

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Podpora

Trade-free: bez sledovania, bez reklám. Ak je užitočný, môžete autora podporiť: https://buymeacoffee.com/echo.of.the.strings
