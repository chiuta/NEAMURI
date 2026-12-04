# NEAMURI — Aqrabalıq motorı: soy ağacı yolundan doğru aqrabalıq terminine, bir çoq tilde; GEDCOM çözümleyicileriniñ üstünde çalışa.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versiya: 0.1.0-alpha.1 · Soñki yañartma: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Alâ

Erte iskelet (pre-alpha): çalışma sahası qurula ve testler CI'da keçe. Planlanğan er bir imkân `docs/issues/` içinde açıq bir vazife.

## Planlanğan kenişlik

- Kanonik şekilli bir yol grammatikası (üvey qardaş, üvey aqrabalar, evlât ögüne alıv, ekinci evlenüv) ve er derece ve neslde kuzenler içün aqrabalıq terminleri.
- Romen, ingliz, fransuz, italyan, ispan, portugal, alman ve macar tilleri içün termin cedveller; tasdıqlayıcı ile beraber malümat dosyaları (`data/<lang>.toml`) olaraq saqlana.
- Yaş yaki taraf ehemiyetli olğan tiller içün bir dizayn notası (macarca báty/öcs, çince ata/ana tarafı).
- `ged_io` ile entegratsiya: GEDCOM dosyasındaki eki şahıs kimligi arasındaki munasebet.
- Bir CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) ve Arbore ilovası içün WebAssembly demo saifesi.

Bularnıñ ebeden biri daa tatbiq etilmedi: er bir madde `docs/issues/` içinde açıq bir vazife.

## Quruv ve tekşerüv

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Ekle qoşuñız

`CONTRIBUTING.md` dosyasını oqup, `docs/issues/` içinden `good first issue` etiketli bir vazife saylañız ve pull request açıñız. Er bir ekle qoşuv kiçik degil: cedvel satırı, bir test yaki bir tercime de sayıla.

## Bağımsız tatbiq

Açıq şartnamelerden ve ders kitaplarından yazılğan; üçünci taraf menba kodu kopiyalanmadı (baqıñız `CLEANROOM.md`).

## Lisenziya

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Destek

Trade-free: közetüv yoq, reklama yoq. Faydalı olsa, müellifke destek ola bilesiñiz: https://buymeacoffee.com/echo.of.the.strings
