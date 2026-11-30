# NEAMURI — ilk on görev

[English](ISSUES.md) · [Română](ISSUES.ro.md) · [Français](ISSUES.fr.md) · [Italiano](ISSUES.it.md) · [Español](ISSUES.es.md) · [Português](ISSUES.pt.md) · [Deutsch](ISSUES.de.md) · [Magyar](ISSUES.hu.md) · [Українська](ISSUES.uk.md) · [Romani čhib](ISSUES.rmy.md) · **Türkçe** · [Qırımtatarca](ISSUES.crh.md) · [Русский](ISSUES.ru.md) · [Српски](ISSUES.sr.md) · [Slovenčina](ISSUES.sk.md) · [Български](ISSUES.bg.md) · [Hrvatski](ISSUES.hr.md) · [Ελληνικά](ISSUES.el.md) · [ייִדיש](ISSUES.yi.md) · [Čeština](ISSUES.cs.md) · [Polski](ISSUES.pl.md) · [Հայերեն](ISSUES.hy.md) · [Русиньскый язык](ISSUES.rue.md) · [Shqip](ISSUES.sq.md) · [Македонски](ISSUES.mk.md) · [Esperanto](ISSUES.eo.md) · [Latina](ISSUES.la.md)

Bunları GitHub'da `scripts/create-issues.sh OWNER/REPO` ile oluşturun. Üstlenmek için bir konuya yorum yazın.

1. **Yol grameri ve kanonik biçim (üvey/yarım kardeş, üvey akrabalar, evlat edinme, yeniden evlilik)** — `good first issue`, `docs`, `area:model`
   Her `Step` değerini ve eşdeğer yolların nasıl normalleştirileceğini tanımlayan `docs/PATHS.md` dosyasını yazın; 10 normalleştirme için test ekleyin.

2. **`Kin` türünü her derece ve çıkarma düzeyindeki kuzenlere genişletin (ikinci dereceden kuzen, bir kuşak farklı…)** — `help wanted`, `area:model`
   Derece/çıkarmayı en düşük ortak ata uzaklıklarından hesaplayın; yayımlanmış bir şemaya karşı test edin (kaynağı belirtin).

3. **Rumence: tabloyu tamamlayın (evlilik akrabaları, büyük akrabalar, isteğe bağlı olarak vaftiz akrabaları)** — `good first issue`, `i18n`, `area:lang`
   Eksik terimleri cinsiyet değişkeleriyle ekleyin; PR tartışmasında ana dili konuşan birinin gözden geçirmesi.

4. **İngilizce: bir kuşak farklı kuzen, step- ve half- önekleri** — `good first issue`, `i18n`, `area:lang`
   Tablo + testler; cinsiyetten bağımsız çıktının ayrı bir anahtar olduğunu belgeleyin.

5. **Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca, Macarca — PR başına bir dil** — `good first issue`, `i18n`, `area:lang`
   Ana dili konuşanlar aranıyor. Konuda bir dil seçin; 7. konudaki tablo biçimini izleyin.

6. **Yaşın önemli olduğu diller (Macarca báty/öcs, Çince baba/anne tarafı, …): tasarım notu** — `help wanted`, `docs`, `area:model`
   `term` işlevini, mevcut çağıranları bozmadan göreli yaşı ve aile tarafını alacak şekilde genişletin.

7. **Veri dosyaları olarak terim tabloları (`data/<lang>.toml`) ve bir doğrulayıcı** — `help wanted`, `area:data`
   Şema, derleme zamanında yükleyici, dil başına eksik akrabalık/cinsiyet birleşimlerini listeleyen doğrulayıcı.

8. **`ged_io` ile entegrasyon: iki kişi kimliği arasındaki ilişki** — `help wanted`, `area:gedcom`
   Bir cargo özelliği arkasında; en yakın bağlantıya BFS; birden çok yolu en kısasını döndürerek işleyin.

9. **CLI: `neamuri relate FILE.ged ID1 ID2 --lang ro`** — `good first issue`, `area:cli`
   8. konuya bağlıdır; terimi ve kullanılan yolu çıktı olarak verin; bilinmeyen kimlikler için açık hata.

10. **WebAssembly derlemesi ve Arbore uygulamasına takılan bir demo sayfası** — `help wanted`, `area:wasm`
   `docs/demo/` altında statik sayfa; Arbore'nin modülü nasıl çağırabileceğini belgeleyin.
