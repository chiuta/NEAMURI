# NEAMURI — ilk on vazife

[English](ISSUES.md) · [Română](ISSUES.ro.md) · [Français](ISSUES.fr.md) · [Italiano](ISSUES.it.md) · [Español](ISSUES.es.md) · [Português](ISSUES.pt.md) · [Deutsch](ISSUES.de.md) · [Magyar](ISSUES.hu.md) · [Українська](ISSUES.uk.md) · [Romani čhib](ISSUES.rmy.md) · [Türkçe](ISSUES.tr.md) · **Qırımtatarca** · [Русский](ISSUES.ru.md) · [Српски](ISSUES.sr.md) · [Slovenčina](ISSUES.sk.md) · [Български](ISSUES.bg.md) · [Hrvatski](ISSUES.hr.md) · [Ελληνικά](ISSUES.el.md) · [ייִדיש](ISSUES.yi.md) · [Čeština](ISSUES.cs.md) · [Polski](ISSUES.pl.md) · [Հայերեն](ISSUES.hy.md) · [Русиньскый язык](ISSUES.rue.md) · [Shqip](ISSUES.sq.md) · [Македонски](ISSUES.mk.md) · [Esperanto](ISSUES.eo.md) · [Latina](ISSUES.la.md)

Olarnı GitHub'da `scripts/create-issues.sh OWNER/REPO` ile yarat. Üstüne aluv içün issue'ğa yorum yaz.

1. **Yol grammatikası ve kanonik şekil (yarım qardaş, ögey aqrabalar, evlatlıq, tekrar evlenüv)** — `good first issue`, `docs`, `area:model`
   Er `Step`'ni ve ekvivalent yollarnıñ nasıl normallaştırılğanını tasvirlegen `docs/PATHS.md` yaz; 10 normallaştıruv içün sınavlar qoş.

2. **`Kin`'ni er derece ve uzaqlıqtaki kuzenlerge genişlet (ikinci derece kuzen bir uzaqlıq…)** — `help wanted`, `area:model`
   Derece/uzaqlıqnı eñ yaqın ortaq ata mesafelerinden esapla; neşir etilgen şemağa qarşı sınavlar (çeşmeni köster).

3. **Romence: cedvelni tamamla (quda-qudağay, büyük aqrabalar, vaftiz ata-ana ihtiyariy)** — `good first issue`, `i18n`, `area:lang`
   Eksik terminlerni cins variantları ile qoş; PR muzakeresinde bir ana til sahibiniñ tekşerüvi.

4. **İngilizce: kuzen bir uzaqlıq, step- ve half- ögeleri** — `good first issue`, `i18n`, `area:lang`
   Cedvel + sınavlar; cinssiz çıqışnıñ ayrı bir tüyme olğanını hüjjetle.

5. **Fransızca, İtalyanca, İspanca, Portugalca, Almanca, Macarca — er PR'de bir til** — `good first issue`, `i18n`, `area:lang`
   Ana til sahipleri kerek. Issue'da bir til sayla; 7-nci issue'dan cedvel formatını ket.

6. **Yaş ehemiyetli tiller (Macarca báty/öcs, Çince atalıq/analıq, …): dizayn notı** — `help wanted`, `docs`, `area:model`
   `term`'ni nisbiy yaş ve añ tarafını qabul etecek şekilde, bar çağıruvcılarnı bozmadan genişlet.

7. **Termin cedvelleri malümat dosyeleri olaraq (`data/<lang>.toml`) ve tasdıqlayıcı** — `help wanted`, `area:data`
   Şema, yığım vaqtı yükleyici, er til içün eksik qarındaşlıq/cins birleşmelerini sanalağan tasdıqlayıcı.

8. **`ged_io` ile entegratsiya: eki şahıs id'si arasındaki munasebet** — `help wanted`, `area:gedcom`
   Cargo feature artında; eñ yaqın bağlantığa BFS; birneçe yol olsa eñ qısqasını qaytar.

9. **CLI: `neamuri relate FILE.ged ID1 ID2 --lang ro`** — `good first issue`, `area:cli`
   8-nci issue'ğa bağlı; terminni ve qullanılğan yolnı çıqar; bilinmegen id'ler içün açıq hata.

10. **WebAssembly yığımı ve Arbore ilâvesine bağlanğan demo saifesi** — `help wanted`, `area:wasm`
   `docs/demo/` astında statik saife; Arbore'niñ modulni nasıl çağıra bilgenini hüjjetle.
