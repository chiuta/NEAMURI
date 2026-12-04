# NEAMURI — Akrabalık motoru: bir soy ağacı yolundan doğru akrabalık terimine, birçok dilde; GEDCOM ayrıştırıcılarının üzerinde çalışır.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 0.1.0-alpha.1 · Son güncelleme: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Durum

Erken iskelet (pre-alpha): çalışma alanı derleniyor ve testler CI'da geçiyor. Planlanan her özellik `docs/issues/` içinde açık bir görevdir.

## Planlanan kapsam

- Kanonik biçimli bir yol dilbilgisi (üvey kardeş, üvey akraba, evlat edinme, yeniden evlilik) ve her derece ve kuşaktaki kuzenler için akrabalık terimleri.
- Romence, İngilizce, Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca için terim tabloları; bir doğrulayıcıyla birlikte veri dosyaları (`data/<lang>.toml`) olarak saklanır.
- Yaşın veya tarafın önemli olduğu diller için bir tasarım notu (Macarca báty/öcs, Çincede baba/anne tarafı).
- `ged_io` ile entegrasyon: bir GEDCOM dosyasındaki iki kişi kimliği arasındaki ilişki.
- Bir CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) ve Arbore uygulaması için bir WebAssembly demo sayfası.

Bunların hiçbiri henüz uygulanmadı: her madde `docs/issues/` içinde açık bir görevdir.

## Derleme ve test

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Katkıda bulunun

`CONTRIBUTING.md` dosyasını okuyun, `docs/issues/` içinden `good first issue` etiketli bir görev seçin ve bir pull request açın. Hiçbir katkı küçük değildir: bir tablo satırı, bir test veya bir çeviri sayılır.

## Bağımsız uygulama

Herkese açık şartnamelerden ve ders kitaplarından yazılmıştır; üçüncü taraf kaynak kodu kopyalanmamıştır (bkz. `CLEANROOM.md`).

## Lisans

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Destek

Trade-free: izleme yok, reklam yok. Faydalı bulursanız yazara destek olabilirsiniz: https://buymeacoffee.com/echo.of.the.strings
