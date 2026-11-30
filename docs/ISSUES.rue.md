# NEAMURI — першых десец задачох

[English](ISSUES.md) · [Română](ISSUES.ro.md) · [Français](ISSUES.fr.md) · [Italiano](ISSUES.it.md) · [Español](ISSUES.es.md) · [Português](ISSUES.pt.md) · [Deutsch](ISSUES.de.md) · [Magyar](ISSUES.hu.md) · [Українська](ISSUES.uk.md) · [Romani čhib](ISSUES.rmy.md) · [Türkçe](ISSUES.tr.md) · [Qırımtatarca](ISSUES.crh.md) · [Русский](ISSUES.ru.md) · [Српски](ISSUES.sr.md) · [Slovenčina](ISSUES.sk.md) · [Български](ISSUES.bg.md) · [Hrvatski](ISSUES.hr.md) · [Ελληνικά](ISSUES.el.md) · [ייִדיש](ISSUES.yi.md) · [Čeština](ISSUES.cs.md) · [Polski](ISSUES.pl.md) · [Հայերեն](ISSUES.hy.md) · **Русиньскый язык** · [Shqip](ISSUES.sq.md) · [Македонски](ISSUES.mk.md) · [Esperanto](ISSUES.eo.md) · [Latina](ISSUES.la.md)

Створце їх на GitHub зоз `scripts/create-issues.sh OWNER/REPO`. Жебы сте задачу взали на себе, напишце коментар при нєй.

1. **Ґраматика путей и канонична форма (полубрат/полусестра, прибрани роднини, адопция, друге женїдьба)** — `good first issue`, `docs`, `area:model`
   Напиши `docs/PATHS.md` зоз дефиницию каждого `Step` и як ше нормалізує екививалентни пути; додай тести за 10 нормалізациї.

2. **Розшир `Kin` на брацох/сестри любого степеня и одстоянєм (братанец другого колїна єдного одстоянєм…)** — `help wanted`, `area:model`
   Вирахуй степень/одстоянє зоз одлєглосцох до найнїжшого заєднїцкого предка; тести напроцив обявеней табелї (наведзце ю).

3. **Румунски: доповнїц таблїцу (приженєни роднини, прадзеди, хрестни як опцийно)** — `good first issue`, `i18n`, `area:lang`
   Додай хибяци терміни зоз варианти по полу; єдна рецензия натівного ґоворнїка у нити PR-а.

4. **Анґлиски: cousin once removed, префикси step- и half-** — `good first issue`, `i18n`, `area:lang`
   Таблїца + тести; документуй же родово нейтрални выход є окремни прекидач.

5. **Французски, талиянски, шпаньолски, португалски, нємецки, мадярски — єден язик на PR** — `good first issue`, `i18n`, `area:lang`
   Глєдаю ше натівни ґоворнїки. Вибери єден язик у задачи; слїдз формат таблїци зоз задачи 7.

6. **Язики дзе роби рока (мадярски báty/öcs, китайски по отцу/по маці, …): дизайн-нотата** — `help wanted`, `docs`, `area:model`
   Розшир `term` так, жебы приймал сродни рок и бок фамилиї без ломеня постояцих викликох.

7. **Таблїци терміних як датотеки даты (`data/<lang>.toml`) и валидатор** — `help wanted`, `area:data`
   Схема, лоадер при збудови, валидатор, хтори наводзи хибяци комбинациї роднина/пол по язику.

8. **Інтеґрация зоз `ged_io`: вязок медзи двома id-ами особох** — `help wanted`, `area:gedcom`
   За cargo feature; BFS по найблїзши вязок; кед є вецей путей, врац найкратши.

9. **CLI: `neamuri relate FILE.ged ID1 ID2 --lang ro`** — `good first issue`, `area:cli`
   Залежи од задачи 8; выпиши термін и хасновану пут; ясна хиба за незнати id-и.

10. **WebAssembly збудова и демо-старонка, хтора ше вежє до апликациї Arbore** — `help wanted`, `area:wasm`
   Статична старонка под `docs/demo/`; документуй, як Arbore може волац модул.
