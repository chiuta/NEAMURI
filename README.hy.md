# NEAMURI — Ազգակցության շարժիչ. ընտանեկան ծառի ուղուց մինչև ճիշտ ազգակցական եզրույթը՝ բազմաթիվ լեզուներով. աշխատում է GEDCOM վերլուծիչների վրա։

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · **Հայերեն** · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Տարբերակ՝ 0.1.0-alpha.1 · Վերջին թարմացում՝ 2026 թ. նոյեմբերի 22

🌐 https://neamuri.chiuta.ro

## Կարգավիճակ

Վաղ կմախք (նախաալֆա)՝ աշխատանքային տարածքը կառուցվում է, և թեստերը անցնում են CI-ում։ Յուրաքանչյուր նախատեսված գործառույթ բաց խնդիր է `docs/issues/`-ում։

## Նախատեսվող շրջանակ

- Ուղու քերականություն կանոնական ձևով (կիսաեղբայրներ և կիսաքույրներ, խորթ ազգականներ, որդեգրում, կրկնակի ամուսնություն) և ազգակցական եզրույթներ ցանկացած աստիճանի և հեռավորության զարմիկների համար։
- Եզրույթների աղյուսակներ ռումիներենի, անգլերենի, ֆրանսերենի, իտալերենի, իսպաներենի, պորտուգալերենի, գերմաներենի և հունգարերենի համար՝ պահվում են որպես տվյալների ֆայլեր (`data/<lang>.toml`)՝ վավերացուցիչով։
- Նախագծային նշում այն լեզուների համար, որտեղ կարևոր են տարիքը կամ կողմը (հունգարական báty/öcs, չինարենի հայրական/մայրական եզրույթներ)։
- Ինտեգրում `ged_io`-ի հետ՝ GEDCOM ֆայլի երկու անհատների նույնացուցիչների միջև ազգակցական կապը։
- Հրամանային տողի ծրագիր (`neamuri relate FILE.ged ID1 ID2 --lang ro`) և WebAssembly ցուցադրական էջ Arbore հավելվածի համար։

Սրանցից ոչինչ դեռ իրականացված չէ. յուրաքանչյուր կետ բաց խնդիր է `docs/issues/`-ում։

## Կառուցում և փորձարկում

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Մասնակցություն

Կարդացեք `CONTRIBUTING.md`-ն, `docs/issues/`-ից ընտրեք `good first issue` պիտակով խնդիր և բացեք pull request։ Ոչ մի ներդրում փոքր չէ. աղյուսակի մեկ տող, թեստ կամ թարգմանություն՝ բոլորն էլ հաշվվում են։

## Անկախ իրականացում

Գրված է հանրային բնութագրերի և դասագրքերի հիման վրա. երրորդ կողմի ոչ մի սկզբնական կոդ չի պատճենվել (տե՛ս `CLEANROOM.md`)։

## Արտոնագիր

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio)։

## Աջակցություն

Trade-free՝ առանց հետևման, առանց գովազդի։ Եթե օգտակար է, կարող եք աջակցել հեղինակին՝ https://buymeacoffee.com/echo.of.the.strings
