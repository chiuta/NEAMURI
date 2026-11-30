# NEAMURI — Μηχανή συγγένειας: από μια διαδρομή στο γενεαλογικό δέντρο στον σωστό όρο συγγενείας, σε πολλές γλώσσες· λειτουργεί πάνω από αναλυτές GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · **Ελληνικά** · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Έκδοση: 0.1.0-alpha.1 · Τελευταία ενημέρωση: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Κατάσταση

Πρώιμος σκελετός (pre-alpha): ο χώρος εργασίας μεταγλωττίζεται και οι δοκιμές περνούν στο CI. Κάθε προγραμματισμένη λειτουργία είναι ανοιχτή εργασία στο `docs/issues/`.

## Προγραμματισμένο πεδίο εφαρμογής

- Μια γραμματική διαδρομής με κανονική μορφή (ετεροθαλή αδέλφια, συγγενείς εξ αγχιστείας, υιοθεσία, νέος γάμος) και όροι συγγένειας για ξαδέλφια οποιουδήποτε βαθμού και γενιάς.
- Πίνακες όρων για τα ρουμανικά, αγγλικά, γαλλικά, ιταλικά, ισπανικά, πορτογαλικά, γερμανικά και ουγγρικά, αποθηκευμένοι ως αρχεία δεδομένων (`data/<lang>.toml`) με επικυρωτή.
- Μια σημείωση σχεδιασμού για γλώσσες όπου μετράει η ηλικία ή η πλευρά (ουγγρικά báty/öcs, κινεζικά πατρική/μητρική πλευρά).
- Ενσωμάτωση με το `ged_io`: η σχέση μεταξύ δύο αναγνωριστικών ατόμων από ένα αρχείο GEDCOM.
- Ένα CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) και μια σελίδα επίδειξης WebAssembly για την εφαρμογή Arbore.

Τίποτα από αυτά δεν έχει υλοποιηθεί ακόμη: κάθε στοιχείο είναι ανοιχτή εργασία στο `docs/issues/`.

## Μεταγλώττιση και δοκιμές

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Συνεισφορά

Διαβάστε το `CONTRIBUTING.md`, διαλέξτε μια εργασία με την ετικέτα `good first issue` από το `docs/issues/` και ανοίξτε ένα pull request. Καμία συνεισφορά δεν είναι πολύ μικρή: μια γραμμή πίνακα, μια δοκιμή ή μια μετάφραση μετράει.

## Ανεξάρτητη υλοποίηση

Γραμμένο από δημόσιες προδιαγραφές και εγχειρίδια· δεν έχει αντιγραφεί κώδικας τρίτων (βλ. `CLEANROOM.md`).

## Άδεια χρήσης

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Υποστήριξη

Trade-free: χωρίς παρακολούθηση, χωρίς διαφημίσεις. Αν σας φανεί χρήσιμο, μπορείτε να υποστηρίξετε τον δημιουργό: https://buymeacoffee.com/echo.of.the.strings
