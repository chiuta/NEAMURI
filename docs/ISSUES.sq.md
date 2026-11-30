# NEAMURI — dhjetë detyrat e para

[English](ISSUES.md) · [Română](ISSUES.ro.md) · [Français](ISSUES.fr.md) · [Italiano](ISSUES.it.md) · [Español](ISSUES.es.md) · [Português](ISSUES.pt.md) · [Deutsch](ISSUES.de.md) · [Magyar](ISSUES.hu.md) · [Українська](ISSUES.uk.md) · [Romani čhib](ISSUES.rmy.md) · [Türkçe](ISSUES.tr.md) · [Qırımtatarca](ISSUES.crh.md) · [Русский](ISSUES.ru.md) · [Српски](ISSUES.sr.md) · [Slovenčina](ISSUES.sk.md) · [Български](ISSUES.bg.md) · [Hrvatski](ISSUES.hr.md) · [Ελληνικά](ISSUES.el.md) · [ייִדיש](ISSUES.yi.md) · [Čeština](ISSUES.cs.md) · [Polski](ISSUES.pl.md) · [Հայերեն](ISSUES.hy.md) · [Русиньскый язык](ISSUES.rue.md) · **Shqip** · [Македонски](ISSUES.mk.md) · [Esperanto](ISSUES.eo.md) · [Latina](ISSUES.la.md)

Krijoni ato në GitHub me `scripts/create-issues.sh OWNER/REPO`. Komentoni në një issue për ta marrë.

1. **Gramatika e shtegut dhe forma kanonike (gjysmëvëllezër, farefisni me rimartesë, birësim, rimartesë)** — `good first issue`, `docs`, `area:model`
   Shkruani `docs/PATHS.md` që përcakton çdo `Step` dhe si normalizohen shtigjet ekuivalente; shtoni teste për 10 normalizime.

2. **Zgjerimi i `Kin` te kushërinjtë e çdo shkalle dhe largimi (kushëri i dytë një herë i larguar…)** — `help wanted`, `area:model`
   Llogaritni shkallën/largimin nga distancat te paraardhësi i përbashkët më i ulët; teste kundrejt një skeme të publikuar (citojeni).

3. **Rumanisht: plotësoni tabelën (krushqi, farefisni të mëdhenj, kumbarë si opsionale)** — `good first issue`, `i18n`, `area:lang`
   Shtoni termat që mungojnë me variante gjinore; një rishikim nga folës amtar në fillin e PR.

4. **Anglisht: kushëri një herë i larguar, parashtesat step- dhe half-** — `good first issue`, `i18n`, `area:lang`
   Tabelë + teste; dokumentoni që dalja neutrale ndaj gjinisë është një çelës i veçantë.

5. **Frëngjisht, italisht, spanjisht, portugalisht, gjermanisht, hungarisht — një gjuhë për PR** — `good first issue`, `i18n`, `area:lang`
   Kërkohen folës amtarë. Zgjidhni një gjuhë në issue; ndiqni formatin e tabelës nga issue 7.

6. **Gjuhë ku mosha ka rëndësi (hungarisht báty/öcs, kinezisht paternal/maternal, …): shënim projektimi** — `help wanted`, `docs`, `area:model`
   Zgjeroni `term` që të marrë moshën relative dhe anën e familjes pa prishur thirrësit ekzistues.

7. **Tabelat e termave si skedarë të dhënash (`data/<lang>.toml`) dhe një validues** — `help wanted`, `area:data`
   Skemë, ngarkues në kohën e ndërtimit, validues që liston kombinimet kin/gjini që mungojnë për çdo gjuhë.

8. **Integrimi me `ged_io`: lidhja mes dy id-ve individuale** — `help wanted`, `area:gedcom`
   Pas një cargo feature; BFS drejt lidhjes më të afërt; trajtoni shtigjet e shumta duke kthyer më të shkurtrin.

9. **CLI: `neamuri relate FILE.ged ID1 ID2 --lang ro`** — `good first issue`, `area:cli`
   Varet nga issue 8; nxirrni termin dhe shtegun e përdorur; gabim i qartë për id të panjohura.

10. **Ndërtim WebAssembly dhe një faqe demo që lidhet me aplikacionin Arbore** — `help wanted`, `area:wasm`
   Faqe statike nën `docs/demo/`; dokumentoni si mund ta thërrasë Arbore modulin.
