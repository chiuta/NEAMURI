# NEAMURI — Motori e rudenengo: katar e dromo ando kheresko kashtuno ko lav sigo le rudako, ande but chhiba; kerel buti opre pe parserya GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzia: 0.1.0-alpha.1 · Palutni nevikerdini: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Statuso

Skeleto sikavdo (pre-alpha): o workspace kerdjol thaj e testurya fugin ando CI. Sa e funktsia planuime si jekh putardi buti ande `docs/issues/`.

## Planuime sfera

- Jekh gramatika e dromeski kanonikone formasa (ciri phrala/phenja, rude ko lungo, lipe-adoptsia, nevi bijav) thaj lava le rudenge vaš e prunia/prunie vi sa e shtufenge thaj vi sa e kolenurya.
- Tabele le lavengere vaš romani, engleziko, franchuzo, italiano, spaniolo, portugaleziko, nemtsko thaj ungrutno, rakhle sar fajluri le datengere (`data/<lang>.toml`) e validatoriha.
- Jekh design-nota vaš e chhiba kaj si importantno e brshind vaj o rig (ungrutno báty/öcs, chinezo katar o dad/dej).
- Integratsia e `ged_io`: o rudipe maškar duj ID-ura le manushenge andar jekh fajlo GEDCOM.
- Jekh CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) thaj jekh demo-pagina WebAssembly vaš e aplikatsia Arbore.

Ni jekh katar kado nai kerdo sago: sa e punkto si jekh putardi buti ande `docs/issues/`.

## Kerdipe thaj testuripe

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Te del pes ašaripe

Genin o `CONTRIBUTING.md`, ciden jekh buti e etiketasa `good first issue` andar `docs/issues/` thaj putaren jekh pull request. Ni jekh ašaripe nai but cino: jekh rinda ando tabelo, jekh test vaj jekh prevodo si ašaripe.

## Nezavisno implementatsia

Ginado pala publike specifikatsie thaj lila; ni jekh koda katar aver nai kopirimo (dikh `CLEANROOM.md`).

## Licenca

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Podrška

Trade-free: bi nashipe pala tute, bi reklame. Te si les but, efun te podrines e autores: https://buymeacoffee.com/echo.of.the.strings
