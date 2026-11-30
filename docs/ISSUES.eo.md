# NEAMURI — la unuaj dek taskoj

[English](ISSUES.md) · [Română](ISSUES.ro.md) · [Français](ISSUES.fr.md) · [Italiano](ISSUES.it.md) · [Español](ISSUES.es.md) · [Português](ISSUES.pt.md) · [Deutsch](ISSUES.de.md) · [Magyar](ISSUES.hu.md) · [Українська](ISSUES.uk.md) · [Romani čhib](ISSUES.rmy.md) · [Türkçe](ISSUES.tr.md) · [Qırımtatarca](ISSUES.crh.md) · [Русский](ISSUES.ru.md) · [Српски](ISSUES.sr.md) · [Slovenčina](ISSUES.sk.md) · [Български](ISSUES.bg.md) · [Hrvatski](ISSUES.hr.md) · [Ελληνικά](ISSUES.el.md) · [ייִדיש](ISSUES.yi.md) · [Čeština](ISSUES.cs.md) · [Polski](ISSUES.pl.md) · [Հայերեն](ISSUES.hy.md) · [Русиньскый язык](ISSUES.rue.md) · [Shqip](ISSUES.sq.md) · [Македонски](ISSUES.mk.md) · **Esperanto** · [Latina](ISSUES.la.md)

Kreu ilin en GitHub per `scripts/create-issues.sh OWNER/REPO`. Komentu en problemo por postuli ĝin.

1. **Vojogramatiko kaj kanonika formo (duonfrato, bopatro/bofilo-parencoj, adopto, remaritiĝo)** — `good first issue`, `docs`, `area:model`
   Skribu `docs/PATHS.md`, kiu difinas ĉiun `Step` kaj kiel normaligi ekvivalentajn vojojn; aldonu testojn por 10 normaligoj.

2. **Plilongigu `Kin` al kuzoj de ajna grado kaj distanco (dua kuzo unufoje forigita…)** — `help wanted`, `area:model`
   Kalkulu gradon/distancon el la distancoj al la plej malalta komuna prapatro; testoj kontraŭ publikigita diagramo (citu ĝin).

3. **Rumana: kompletigu la tabelon (bonparencoj, praparencoj, baptopatroj kiel laŭvolaj)** — `good first issue`, `i18n`, `area:lang`
   Aldonu mankantajn terminojn kun seksaj variantoj; unu revizio de denaska parolanto en la PR-fadeno.

4. **Angla: kuzo unufoje forigita, prefiksoj step- kaj half-** — `good first issue`, `i18n`, `area:lang`
   Tabelo + testoj; dokumentu, ke genro-neŭtrala eligo estas aparta ŝaltilo.

5. **Franca, itala, hispana, portugala, germana, hungara — unu lingvo por PR** — `good first issue`, `i18n`, `area:lang`
   Denaskaj parolantoj bonvenaj. Elektu unu lingvon en la problemo; sekvu la tabelan formaton el la problemo 7.

6. **Lingvoj, kie aĝo gravas (hungara báty/öcs, ĉina patra/patrina, …): dezajna noto** — `help wanted`, `docs`, `area:model`
   Plilongigu `term` por preni relativan aĝon kaj familian flankon sen rompi ekzistantajn vokantojn.

7. **Terminaj tabeloj kiel datumdosieroj (`data/<lang>.toml`) kaj validigilo** — `help wanted`, `area:data`
   Skemo, ŝargilo dum konstruo, validigilo, kiu listigas mankantajn kombinaĵojn parenco/sekso por ĉiu lingvo.

8. **Integriĝo kun `ged_io`: rilato inter du individuaj id-oj** — `help wanted`, `area:gedcom`
   Malantaŭ cargo-trajto; BFS al la plej proksima ligo; traktu multoblajn vojojn redonante la plej mallongan.

9. **CLI: `neamuri relate FILE.ged ID1 ID2 --lang ro`** — `good first issue`, `area:cli`
   Dependas de la problemo 8; eligu la terminon kaj la uzitan vojon; klara eraro por nekonataj id-oj.

10. **WebAssembly-konstruo kaj demonstra paĝo, kiu kunligiĝas kun la apo Arbore** — `help wanted`, `area:wasm`
   Senmova paĝo sub `docs/demo/`; dokumentu kiel Arbore povas voki la modulon.
