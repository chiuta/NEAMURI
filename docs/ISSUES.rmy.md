# NEAMURI — e angluna deš buti

[English](ISSUES.md) · [Română](ISSUES.ro.md) · [Français](ISSUES.fr.md) · [Italiano](ISSUES.it.md) · [Español](ISSUES.es.md) · [Português](ISSUES.pt.md) · [Deutsch](ISSUES.de.md) · [Magyar](ISSUES.hu.md) · [Українська](ISSUES.uk.md) · **Romani čhib** · [Türkçe](ISSUES.tr.md) · [Qırımtatarca](ISSUES.crh.md) · [Русский](ISSUES.ru.md) · [Српски](ISSUES.sr.md) · [Slovenčina](ISSUES.sk.md) · [Български](ISSUES.bg.md) · [Hrvatski](ISSUES.hr.md) · [Ελληνικά](ISSUES.el.md) · [ייִדיש](ISSUES.yi.md) · [Čeština](ISSUES.cs.md) · [Polski](ISSUES.pl.md) · [Հայերեն](ISSUES.hy.md) · [Русиньскый язык](ISSUES.rue.md) · [Shqip](ISSUES.sq.md) · [Македонски](ISSUES.mk.md) · [Esperanto](ISSUES.eo.md) · [Latina](ISSUES.la.md)

Kera len ko GitHub le `scripts/create-issues.sh OWNER/REPO`. Pišin jekh komentar ko issue te phenes kaj lea les.

1. **Path grammar thaj kanonikano forma (half-sibling, step-relatives, adoptija, nevi bijav)** — `good first issue`, `docs`, `area:model`
   Pišin `docs/PATHS.md` so sikavel sako `Step` thaj sar te normalizin e ekvivalentne pathurja; thov testurja vaś 10 normalizacije.

2. **Baripe le `Kin` ko cousinurja sar sako degree thaj removal (second cousin once removed…)** — `help wanted`, `area:model`
   Kalkulin o degree/removal katar e distancije le majphurane maškarutne paterenqe; testurja pe jekh publikuime chart (phen les).

3. **Rumunikano: kompletin o tabelo (in-laws, great-relatives, naš/nanaš sar opcionalo)** — `good first issue`, `i18n`, `area:lang`
   Thov e termenurja so našti, le sex variantenca; jekh review katar jekh manuš so vakerel e čhib ando PR thread.

4. **Anglikano: cousin once removed, step- thaj half- prefixurja** — `good first issue`, `i18n`, `area:lang`
   Tabelo + testurja; dokumentin kaj gender-neutral output si jekh alăg switch.

5. **Fransuzikano, italikano, spanjolikano, portugalikano, nemcikano, ungrikano — jekh čhib pe PR** — `good first issue`, `i18n`, `area:lang`
   Mangas manuša so vakeren e čhiba. Alav jekh čhib ando issue; dživ pala o format le tabeloskoro katar issue 7.

6. **Čhiba kaj o berš si importanto (ungrikano báty/öcs, chinezikano paternal/maternal, …): design note** — `help wanted`, `docs`, `area:model`
   Baripe le `term` te lel relativno berš thaj o rig le familijako bi te phagel e egzistente vičinipa.

7. **Term tabele sar data files (`data/<lang>.toml`) thaj jekh validator** — `help wanted`, `area:data`
   Schema, loader ko build time, validator so sikavel e našti kin/sex kombinaciji pe čhib.

8. **Integracija le `ged_io`: relacija maškar duj individual id-urja** — `help wanted`, `area:gedcom`
   Pala jekh cargo feature; BFS dži ko majpaše konekcija; kana si but pathurja, irin o majcikno.

9. **CLI: `neamuri relate FILE.ged ID1 ID2 --lang ro`** — `good first issue`, `area:cli`
   Dependil katar issue 8; ankal o termen thaj o path so isteminlas; sikavdo greša vaś e na-džandine id-urja.

10. **WebAssembly build thaj jekh demo pagina so phandel pes ando Arbore app** — `help wanted`, `area:wasm`
   Static pagina tela `docs/demo/`; dokumentin sar o Arbore šaj te vičinel o modulo.
