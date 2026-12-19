# NEAMURI — Akrabalık motoru: aile ağacındaki bir yoldan doğru akrabalık terimine, birçok dilde; GEDCOM ayrıştırıcılarının üzerinde çalışır.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Sürüm: 0.1.0-alpha.1 · Son güncelleme: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Durum

Erken iskelet (pre-alpha): çalışma alanı (workspace) derlenir ve testler CI'da geçer. Planlanan her özellik `docs/issues/` içinde açık bir görevdir.

## Planlanan kapsam

- Kanonik biçimli bir yol dilbilgisi (ana ya da baba bir kardeşler, üvey akrabalar, evlat edinme, yeniden evlenme) ve her derece ve kuşak farkındaki kuzenler için akrabalık terimleri.
- Romence, İngilizce, Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca için terim tabloları; bir doğrulayıcıyla birlikte veri dosyaları (`data/<lang>.toml`) olarak saklanır.
- Yaşın veya tarafın önemli olduğu diller için bir tasarım notu (Macarca báty/öcs, Çincede baba tarafı/anne tarafı).
- `ged_io` ile entegrasyon: bir GEDCOM dosyasındaki iki kişi kimliği arasındaki ilişki.
- Bir CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) ve Arbore uygulaması için bir WebAssembly demo sayfası.

Bunların hiçbiri henüz uygulanmadı: her madde `docs/issues/` içinde açık bir görevdir.

## Derleme ve test

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Katkıda bulunun

`CONTRIBUTING.md` dosyasını okuyun, `docs/issues/` içinden `good first issue` etiketli bir görev seçin ve bir pull request açın. Hiçbir katkı fazla küçük değildir: bir tablo satırı, bir test veya bir çeviri de sayılır.

## Bağımsız uygulama

Herkese açık belirtimlerden ve ders kitaplarından yazılmıştır; üçüncü tarafların hiçbir kaynak kodu kopyalanmamıştır (bkz. `CLEANROOM.md`).

<!-- fff:quality:start -->
## Kalite ve güvenlik

**Lighthouse** (2026-12-18; v12.8.2; mobil emülasyon, sıkıştırmasız yerel sunucu): performans 97 · erişilebilirlik 100 · en iyi uygulamalar 100 · SEO 92.

Puanlar sıkıştırmasız bir yerel sunucuda ölçülmüştür; diğer sunucularda sonuçlar farklı olabilir.

**Canlı kalite sayfası:** puan halkalarını, kendi tarayıcınızda ölçülen performans denetimlerini ve güvenlik denetimlerini (HTTPS, Content-Security-Policy, çerezler, üçüncü taraf sunucuları ve daha fazlası) görmek için sayfa adresine `?calitate` (veya ardından `#calitate`) ekleyin.

- **Content-Security-Policy:** sayfa, betikler için `unsafe-inline` ve `unsafe-eval` ifadelerinin ikisine de izin vermeyen katı bir politika bildirir.
- **Harici bağlantı bildirilmedi:** sayfa dışarıya giden hiçbir sunucu bildirmez (egress: none).
- **Güvenlik açıklarını bildirme:** bkz. `SECURITY.md`.
- **Bağımlılık güncellemeleri:** Dependabot etkindir (`.github/dependabot.yml`).

Son denetimlerin ayrıntıları (biçimlendirme, linting, testler, bağımlılık denetimi) ana README'de yer alır.
<!-- fff:quality:end -->

## Lisans

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Destek

Trade-free: izleme yok, reklam yok. Faydalı bulursanız yazara destek olabilirsiniz: https://buymeacoffee.com/echo.of.the.strings
