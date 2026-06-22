# CLAUDE.md — SupportPal Sprachpaket Deutsch (de)

Dieser Kontext gilt für die automatische **Übersetzung englischer Strings ins Deutsche**
und die **Grammatik-/Qualitätsprüfung** bestehender Übersetzungen in diesem Repository.

---

## 1. Projektüberblick

Dies ist ein **Language Add-on für [SupportPal](https://www.supportpal.com)**, eine
selbst-gehostete Helpdesk-/Ticket-Software. Das Add-on liefert die **deutschen
Übersetzungsdateien** für die SupportPal-Oberfläche (Kunden-Frontend, Mitarbeiter-/
Operator-Bereich, Installer, E-Mail-Benachrichtigungen usw.).

- Doku: https://docs.supportpal.com
- Sprachpaket-Doku: https://docs.supportpal.com/current/Language+Packs
- Upstream (Quelle der Strings): https://github.com/supportpal/addon-language-english

---

## 2. Repository-Struktur

```
Lang/de/*.php        ← die Übersetzungsdateien (HIER wird übersetzt)
Controllers/German.php
Views/assets/img/icon.png
config.php            ← Metadaten des Sprachpakets (name=German, code=de)
README.md
.github/workflows/    ← release.yml, test.yml (von Upstream synchronisiert)
```

Die 21 Übersetzungsdateien unter `Lang/de/` spiegeln **1:1** die englischen Dateien
unter `Lang/en/` des Upstream-Repos. Datei- und Schlüsselnamen sind identisch — nur die
**Werte** (rechts vom `=>`) werden übersetzt.

Zum Vergleich liegt das englische Repo daneben im übergeordneten Ordner:
`../addon-language-english/Lang/en/`. Diese Dateien sind die **maßgebliche Quelle**
für Bedeutung und Kontext jedes Strings. Es gibt dort weitere Sprachpakete als
Referenz (`../de-supportpal`, `../de-endoo`, `../en-supportpal`).

---

## 3. Woher die Strings kommen (Sync-Workflow)

Das englische Repo ist **Upstream**. Eine GitHub-Action (`language-tools sync Lang/en Lang/de`)
synchronisiert regelmäßig:

- **Neue** englische Schlüssel werden — zunächst auf **Englisch** — in die `Lang/de/`-Dateien eingefügt.
- **Entfernte** Schlüssel werden gelöscht.
- Reihenfolge, Kommentare und Struktur bleiben erhalten.

Das Ergebnis ist ein Pull Request auf dem Branch **`sync`** mit Commit-Titel
„🔄 Sync …". Nach einem solchen Sync enthalten die deutschen Dateien also **noch
englische, unübersetzte Strings** — genau die sind zu übersetzen.

---

## 4. Arbeitsauftrag

1. **Untersetzte (noch englische) Strings finden.** Vergleiche `Lang/de/<datei>.php`
   mit `../addon-language-english/Lang/en/<datei>.php`. Werte, die in beiden Dateien
   identisch englisch sind (und kein Eigenname/keine technische Konstante), sind in der
   Regel noch nicht übersetzt.
2. **Ins Deutsche übersetzen** nach den Regeln in Abschnitt 5–8.
3. **Bestehende Übersetzungen auf Grammatik/Rechtschreibung/Konsistenz prüfen** und
   korrigieren (siehe Abschnitt 9–10).
4. **Validieren** (Abschnitt 11): PHP-Syntax gültig, Schlüssel-Parität mit EN gewahrt,
   alle Platzhalter erhalten.
5. **Bei Unsicherheit nachfragen** statt zu raten (Abschnitt 12).

---

## 5. Übersetzungsregeln — was übersetzt wird und was NICHT

**NUR die Werte (rechts vom `=>`) übersetzen.** Niemals ändern:

- **Array-Schlüssel** (links vom `=>`), z. B. `"submit_ticket"`.
- **PHP-Struktur**: `<?php`, `return array(...)` / `return [...]`, Kommas, Klammern.
- **Kommentare** (`// …`, `/* … */`) — bleiben unverändert (es sei denn, eine
  Tippfehler-Korrektur ist explizit erwünscht).
- **Platzhalter** (siehe Abschnitt 6) — exakt unverändert übernehmen.
- **Eigennamen / Marken**: SupportPal-Modulnamen, Code-Konstanten, Routen-/Permission-
  Keys. Im Zweifel nicht übersetzen.

---

## 6. Platzhalter & Formatierung — UNBEDINGT erhalten

Strings enthalten dynamische Platzhalter und Markup, die **zeichengenau** erhalten
bleiben müssen (Name, Schreibweise, Doppelpunkt):

- **Laravel-Platzhalter**: `:attribute`, `:value`, `:total`, `:user_name`, `:new_value`,
  `:old_value`, `:rel`, `:number`, `:link`, `:date` usw. → niemals übersetzen oder
  umbenennen. Großgeschriebene Varianten wie `:Attribute` steuern Großschreibung und
  bleiben ebenfalls erhalten.
- **HTML**: `<br />`, `<strong>…</strong>`, `<a href="…">…</a>` — Tags unverändert
  lassen, nur den Textinhalt übersetzen.
- **Blade/Platzhalter** wie `{{ … }}`, `:count` (Pluralisierung), sowie sprintf-Marker
  `%s`, `%d`, `%1$s` — unverändert lassen.
- **Pluralisierung** (Laravel): Formen wie `"{0} … |[1,*] …"` bzw. `singular|plural`
  beibehalten — beide Seiten getrennt übersetzen.

Den Platzhalter im Satz so positionieren, dass der deutsche Satz grammatikalisch korrekt
ist (Wortstellung darf sich ändern, der Platzhalter selbst nicht).

- **Genus-neutral formulieren**, wenn ein Platzhalter einen zur Laufzeit eingesetzten
  Objekttyp enthält (z. B. `:extra_rel1` = „message"/„note"/…): keinen festen Artikel
  davorsetzen, dessen Genus vom eingesetzten Wort abhängt. Statt „Eine neue :extra_rel1
  hinzugefügt." → „:extra_rel1 zu Ticket #:rel hinzugefügt.".

---

## 7. Stil & Anrede

- **Anrede: formell „Sie"** (Siezen). Das ist die etablierte Konvention im gesamten Paket
  (~88× „Sie", ~46× „Ihr/Ihre/Ihren"). **Kein Duzen.** Vorhandene Du-Formen sind Fehler
  und zu korrigieren (siehe Abschnitt 10).
- **Ton**: sachlich, freundlich, professionell — wie in einer Business-Helpdesk-Software.
- **Deutsche Rechtschreibung** (neue Rechtschreibung), inkl. korrekter Umlaute (ä, ö, ü, ß)
  — niemals „ae/oe/ue/ss" als Ersatz.
- **Substantive großschreiben**; Komposita zusammenschreiben oder mit Bindestrich, wenn es
  die Lesbarkeit verbessert (z. B. „Lizenz-Status").
- **Knappheit beachten**: UI-Labels/Buttons kurz halten (z. B. „Ticket erstellen", nicht
  „Ein Ticket erstellen"). Längere Beschreibungstexte dürfen ausformuliert sein.
- **Englische Fachbegriffe** nur beibehalten, wenn im Deutschen üblich (siehe Glossar).

---

## 8. Terminologie / Glossar (EN → DE)

Verbindliche, im Paket etablierte Übersetzungen — **konsistent verwenden**:

| Englisch | Deutsch | Hinweis |
|---|---|---|
| SupportPal (Marke/Produktname) | **SupportPal** | Markenname **unverändert** lassen, wo die EN-Quelle „SupportPal" sagt (auch `product_name` und inline) |
| help desk / helpdesk (generisch) | **Support-Portal** | Wo die EN-Quelle generisch „help desk"/„helpdesk" sagt → „Support-Portal" (Neutrum: „das Support-Portal", „des Support-Portals", „Ihr Support-Portal"). **Niemals „HelpDesk".** |
| Operator Panel | **Mitarbeiter-Bereich** | |
| Ticket | **Ticket** | |
| Submit Ticket | **Ticket erstellen** | |
| Track a Ticket | **Ticket verfolgen** | |
| My Tickets | **Tickets** | |
| Search Results | **Suchergebnisse** | |
| Maintenance | **Wartung / Wartungsarbeiten** | |
| License | **Lizenz** | Komposita mit Bindestrich: „Lizenz-Status", „Lizenz-Code" |
| User | **Benutzer** | |
| Operator | **Mitarbeiter** | |
| Knowledge base | **Wissensdatenbank** | |
| Self Service | **Self-Service** | |
| Settings | **Einstellungen** | |
| Department | **Abteilung** | |
| Custom field | **Benutzerdefiniertes Feld** | |
| Status / Priority | **Status / Priorität** | |
| Merge field(s) | **Platzhalter** | nicht „Platzhalter-Feld(er)" |
| unmerged | **getrennt** | z. B. „Ticket :rel wurde getrennt." |
| brand | **Marke** | Komposita: „Marken-Einstellungen" |
| Utilities | **Werkzeuge** | nicht „Extras"; auch in Menüpfaden |

> Diese Tabelle ist **erweiterbar**: Wird ein neuer wiederkehrender Begriff übersetzt,
> hier ergänzen, damit alle Dateien konsistent bleiben. Vor einer Neuübersetzung prüfen,
> wie der Begriff bereits an anderer Stelle in `Lang/de/` übersetzt wurde
> (`grep -ri "begriff" Lang/de`).

---

## 9. Grammatik- & Qualitätsprüfung

Beim Prüfen bestehender Übersetzungen achten auf:

- Rechtschreib-/Tippfehler (z. B. „Click" statt „Klicken Sie", „protal" statt „Portal",
  „ausserhalb" statt „außerhalb", „Das löschen" statt „Das Löschen").
- Konsistente **Sie**-Anrede (kein Wechsel zwischen Sie/Du innerhalb des Pakets).
- Korrekte Kommasetzung und Groß-/Kleinschreibung.
- Einheitliche Terminologie laut Glossar.
- Vollständigkeit: kein versehentlich englisch gebliebener Text.
- Platzhalter unverändert und sinnvoll im Satz platziert.

---

## 10. Bewusst NICHT ändern (kein Fehler) & offene Punkte

**Nicht „korrigieren" (funktional korrekt, absichtlich so):**

- **Pluralformen ohne `|`**: `general.php` (`recipients`, `provider`), `ticket.php`
  (`filter`, `holiday`), `user.php` (`ldap_server`). Die deutsche Form ist für Singular
  und Plural identisch („Empfänger", „Filter"), daher funktioniert `trans_choice` korrekt.
- **`general.php` `in_minutes`/`in_hours`/`in_days`/`in_months`/`in_years`**: nutzen
  „in einem X|in :number Xe" — bewusst besseres Deutsch als die EN-Wiederholung von `:number`.

**Offene Punkte (mit bester Annahme übersetzt, fachlich bestätigen):**

- `general.php` → `viewing` = „**Ansicht**" — Kontext unklar (Substantiv „Ansicht" vs.
  Status „Wird angezeigt"). Je nach UI-Stelle ggf. anpassen.

---

## 11. Validierung nach Änderungen

- **PHP-Syntax** prüfen: `php -l Lang/de/<datei>.php` (jede geänderte Datei).
- **Schlüssel-Parität** mit Upstream: jede `Lang/de/<datei>.php` muss exakt dieselben
  Schlüssel wie `../addon-language-english/Lang/en/<datei>.php` enthalten — keine
  hinzufügen, keine entfernen.
- **Platzhalter-Parität**: alle `:platzhalter`, HTML-Tags und `%s/%d` aus dem englischen
  Original müssen im deutschen Wert vorhanden sein.
- Datei-Encoding **UTF-8 ohne BOM**, Zeilenenden wie im Original.

---

## 12. Bei Unsicherheit: nachfragen

Wenn Bedeutung, Kontext oder die fachlich korrekte Terminologie unklar ist (z. B.
domänenspezifische Begriffe, mehrdeutige Kurzlabels, Marken-/Produktentscheidungen),
**nicht raten** — kurz nachfragen und ggf. die englische Quelle sowie vorhandene
Übersetzungen als Beleg anführen. Lieber eine Rückfrage als eine inkonsistente
Übersetzung im gesamten Paket.

---

## Git-Hinweis

Synchronisationen kommen als PR auf dem Branch `sync` (Commit „🔄 Sync …") an.
Übersetzungs-Commits gehören auf einen eigenen Branch bzw. in den Sync-PR; nicht direkt
auf `master` committen, sofern nicht ausdrücklich gewünscht.
