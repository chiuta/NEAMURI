# NEAMURI — קרובֿישאַפֿט־מאָטאָר: פֿון אַ וועג אין אַ משפּחה־בוים צום ריכטיקן קרובֿישאַפֿט־טערמין, אין סך שפּראַכן; ארבעט אויבן אויף GEDCOM־פּאַרסערס.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · **ייִדיש** · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

ווערסיע: 0.1.0-alpha.1 · לעצטע דערנייערונג: 2026-11-22

🌐 https://neamuri.chiuta.ro

## סטאַטוס

פֿרויִקער סקעלעט (pre-alpha): דער ארבעטס־פּלאַץ בויט זיך און די טעסטן גייען דורך אין CI. יעדע פּלאַנירטע פֿונקציע איז אַן אָפֿענע אויפֿגאַבע אין `docs/issues/`.

## פּלאַנירטער אומפֿאַנג

- אַ וועג־גראַמאַטיק מיט אַ קאַנאָנישער פֿאָרעם (האַלב־געשוויסטער, שטיף־קרובֿים, אַדאָפּטירן, ווידער חתונה האָבן) און קרובֿישאַפֿט־טערמינען פֿאַר קאָזינען פֿון יעדן גראַד און דור.
- טערמין־טאַבעלעס פֿאַר רומעניש, ענגליש, פֿראַנצויזיש, איטאַליעניש, שפּאַניש, פּאָרטוגעזיש, דײַטש און אונגעריש, געשפּייכלערט ווי דאַטן־טעקעס (`data/<lang>.toml`) מיט אַ וואַלידאַטאָר.
- אַ פּלאַן־נאָטיץ פֿאַר שפּראַכן וווּ עלטער אָדער זײַט איז וויכטיק (אונגעריש báty/öcs, כינעזיש פֿון דער טאַטנס/מאַמעס זײַט).
- אינטעגראַציע מיט `ged_io`: די באַציִונג צווישן צוויי פּערזענלעכע ID־ס פֿון אַ GEDCOM־טעקע.
- אַ CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) און אַ WebAssembly־דעמאָ־בלאַט פֿאַר דער אַפּליקאַציע Arbore.

גאָרנישט פֿון דעם איז נאָך נישט אימפּלעמענטירט: יעדער פּונקט איז אַן אָפֿענע אויפֿגאַבע אין `docs/issues/`.

## בויען און טעסטן

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## מיטארבעטן

לייען `CONTRIBUTING.md`, קלײַב אויס אַן אויפֿגאַבע מיט דער עטיקעט `good first issue` פֿון `docs/issues/` און עפֿן אַ pull request. קיין ביישטײַער איז נישט צו קליין: אַ טאַבעל־שורה, אַ טעסט אָדער אַן איבערזעצונג צעלט.

## אומאָפּהענגיקע אימפּלעמענטאַציע

געשריבן לויט עפֿנטלעכע ספּעציפֿיקאַציעס און לערנבײַכער; קיין דריטער־צד־קוואַל־קאָד איז נישט קאָפּירט געוואָרן (זע `CLEANROOM.md`).

## ליצענץ

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## שטיצע

Trade-free: אָן נאָכפֿאָלגן, אָן רעקלאַמעס. אויב עס איז נוציק, קענסטו שטיצן דעם מחבר: https://buymeacoffee.com/echo.of.the.strings
