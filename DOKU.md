# Finanzmanager – Dokumentation

Persönliche Finanz-Web-App als **eine HTML-Datei**. Sie läuft im Browser (iPhone, iPad), speichert alles lokal auf dem Gerät und braucht keinen Server.

## Grundprinzipien

- **Exaktes Haushaltsbuch:** Jede Ausgabe wird erfasst. Beim Monatsabschluss gleichst du alle Kontostände mit der Bank ab.
- **Daten bleiben lokal:** Gespeichert wird im Browser (localStorage). Persönliche Daten liegen nie im Repository.
- **Beträge in Cent:** So entstehen keine Rundungsfehler. Kontostände werden aus Eröffnungssaldo und Buchungen berechnet.
- **Zero-Based:** Netto minus alle Daueraufträge ergibt 0. Jeder Euro hat eine Aufgabe.

## Geräte und Sync

- Das iPhone ist das Hauptgerät für Eingaben, das iPad dient der Auswertung.
- Abgleich über **eine** Datei in iCloud Drive: Unter „Mehr“ exportieren, „In Dateien sichern“ wählen und dabei dieselbe Datei überschreiben. Auf dem anderen Gerät importierst du diese Datei.
- Beim Import werden die Daten zusammengeführt: Neue Einträge kommen dazu, bei Konflikten gewinnt die neuere Änderung, und Gelöschtes bleibt gelöscht.
- **Backup-Erinnerung:** Nach 7 Tagen ohne Export erinnert die App (Abstand unter „Mehr“ → „Backup-Erinnerung“ einstellbar). Zusätzlich erinnert sie nach 30 neuen oder geänderten Buchungen seit dem letzten Export, das lässt sich dort abschalten. Die Erinnerung steht in der Eingabe, unter „Mehr“ und in der Übersicht (iPad). „Später“ blendet sie bis morgen aus.
- **Haupt- und Zweitgerät:** Unter „Mehr“ legst du je Gerät fest, ob es Hauptgerät (iPhone) oder Zweitgerät (iPad) ist. Das Zweitgerät fragt bei jedem Öffnen „Neueste Datei aus iCloud laden?“ und erinnert nur dann an den Export, wenn du dort seit dem letzten Import selbst etwas geändert hast. Die Einstellung gilt nur für das jeweilige Gerät und wandert nicht mit dem Export mit.

## Konten

| Art | Zweck |
|---|---|
| giro | Gehaltskonto. Alle Daueraufträge gehen von hier ab. Ein Minus zählt als Dispo. |
| budget | Konten für den Alltag. Ihr Zufluss entspricht der Summe ihrer Kategorie-Budgets. |
| sparen | Notgroschen und Rücklagen |
| depot | Wertpapiere. Der Kontostand ist das Guthaben (Cash). |
| schulden | Kreditkarte o. Ä., mit Zinssatz für die Tilgungsprognose |

**Konto anlegen:** Reiter „Konten“ → „+ Konto anlegen“ (Name, Art, aktueller Stand).

**Konto wählen:** In der Eingabe steht über dem Betrag (unter dem Umschalter Ausgabe/Einnahme) das Feld „Konto“ mit dem zuletzt genutzten Konto (pro Gerät gemerkt, sonst das Standardkonto). Ein Tipp öffnet eine Liste aller Konten der Eingabe, gruppiert nach Art, mit Rest im Budget (Budgetkonten) bzw. Kontostand.

**Konten in der Eingabe:** „Konten bearbeiten“ unten in der Konto-Liste öffnet „Konten in der Eingabe“. Dort legst du Konten an, änderst die Reihenfolge mit ▲▼, blendest Konten nur aus der Eingabe aus („Ausblenden“ / „+ Anzeigen“) oder löschst sie ganz (🗑, mit Sicherheitsabfrage). Neue Konten erscheinen sofort in der Eingabe. Ohne eigene Auswahl zeigt die Eingabe Giro-, Budget- und Schuldenkonten.

**Ausgaben aus dem Widget:** Das Widget sammelt Ausgaben (Betrag, Kategorie, Datum) und übergibt sie als Link `finanzmanager.html#w=1~id.cent.kategorie.JJJJMMTT~…`. Der Teil hinter `#` wird nicht an den Server geschickt. Die App zeigt die Liste, vorbelegt mit dem zuletzt genutzten Konto, und bucht sie nach „buchen“. Jede Buchung hat die feste ID `wgt_…`, deshalb wird dieselbe Liste nicht doppelt gebucht. Links öffnen auf dem iPhone den Browser; für die App auf dem Home-Bildschirm dort „Für die Home-Bildschirm-App kopieren“ und in der App „Aus Widget einfügen“ antippen. Danach im Widget „Leeren“.

**Einnahmen eingeben:** Oben in der Eingabe von „Ausgabe“ auf „Einnahme“ umschalten, Betrag tippen, Konto wählen, Kategorie antippen. Die Buchung (Typ „einnahme“) erhöht den Kontostand und zählt in der GuV als Einnahme. Eigene Einnahme-Kategorien ohne Budget legst du über die Kachel „Neue Kategorie“ oder unter „Mehr“ → „Einnahme-Kategorien“ an. Nach dem Speichern springt die Eingabe zurück auf „Ausgabe“.

**Konto löschen:** Konto antippen → „Konto löschen“ → Sicherheitsabfrage „Bist du sicher, dieses Konto zu löschen?“.
- Hat das Konto Buchungen, Wertpapiere oder Depotverlauf, wird es nur ausgeblendet: Die Buchungen bleiben in Verlauf und GuV, das Konto erscheint nicht mehr in Listen, Auswahl und Bilanz.
- Ohne Buchungen wird es ganz entfernt.
- Daueraufträge von oder zu dem Konto werden mit gelöscht (die Abfrage nennt sie).
- Bezahlt das Konto noch Kategorien, geht Löschen erst, wenn sie unter „Mehr“ → Kategorien umgehängt sind.
- Ist noch Geld darauf, warnt die Abfrage: Der Betrag zählt danach nicht mehr zum Vermögen.

## Geheim-Modus

Zum Vorzeigen der App ohne echte Zahlen. Ein- und ausschalten mit dem Auge in der Kennzahl-Karte (in der Eingabe oben rechts) oder unter „Mehr“ → „Geheim-Modus“. Solange er an ist, ist das Auge auf jeder Seite leicht blau markiert; ein Tipp darauf schaltet ihn aus.
- **Verdeckt:** alle Beträge, Prozente, Zinssätze, Stückzahlen und Kurse als Punkte („•••• €“, „•• %“), immer gleich lang und ohne Vorzeichen. Das gilt auch für Beträge in Hinweisen, Meldungen und Notizen (mit €, EUR oder Euro) und für vorbelegte Betragsfelder.
- **Grau:** Rot, Gelb und Grün bei Zahlen und Balken. Alle Balken sind gleich lang, Diagramme sind durch einen Platzhalter ersetzt.
- **Ausgeblendet:** Hinweise, die auch ohne Zahl verraten, wie es steht (Überplant, Sparhebel, Empfehlungen, Warnungen, Budgetüberschreitungen, Fazit, „Dispo“).
- **Sichtbar bleiben:** Namen von Konten, Kategorien, Zielen, Wertpapieren und Personen, Daten, Prognose-Monate, der gerade getippte Betrag in der Eingabe. Ein verdecktes Feld zeigt den Wert, sobald du darin tippst (die erste Eingabe ersetzt ihn).
- Die Einstellung gilt nur für das Gerät, bleibt nach einem Neustart an und ändert keine Daten. Der Export enthält immer die echten Zahlen.

## GuV: Vergleich mit dem Vormonat

Prozent je Kategorie und für die Summen, Sparquote in Prozentpunkten (`incomeComparison`). Laufender Monat bis heute gegen Vormonat bis zum gleichen Tag, vergangene Monate ganz. Ist der Vormonat 0, steht dort „neu“ oder „–“. Ist der Vormonat nur teilweise erfasst (App-Start mitten im Monat), weist ein Hinweis darauf hin.

## Verlauf: Trennung nach Abschluss und Export

`closingState` liefert je abgeschlossenem Monat: grün = Abschluss und danach Export, gelb = Export fehlt oder Buchungen wurden nach dem Abschluss geändert. Geänderte Buchungen stehen über der Linie. Daueraufträge und Sparplanbuchungen zählen nur, wenn sich dadurch die Summen ändern. Bearbeiten bleibt immer möglich.

## Verlauf: Suche, Filter, Wischen

- Oben steht die Kennzahl „Ausgaben <Monat>“ (wie in der GuV, ohne erstattbare Ausgaben). Darunter der Vergleich zum Vormonat bis zum gleichen Tag, bei vergangenen Monaten ganzer Monat gegen ganzen Vormonat.
- **Suche:** ein Feld für Notiz, Kategorie, Konto und Betrag. „12,50“ findet genau diesen Betrag, „>100“ und „<20“ vergleichen. Mehrere Wörter müssen alle passen. Groß-/Kleinschreibung egal, „ae“ findet auch „ä“.
- **Filter:** Chips für Konto, Kategorie und Art, jeweils mit Mehrfachauswahl (innerhalb eines Filters „oder“, zwischen den Filtern „und“). „Alle Monate“ sucht über den gewählten Monat hinaus. Ist etwas aktiv, zeigt die Kennzahl die Summe und Anzahl der Treffer. Filter bleiben beim Monatswechsel, nicht nach einem Neustart.
- **Wischen** (wie in iOS Mail): nach links „Löschen“, nach rechts „Bearbeiten“. Kurz wischen zeigt den Button, ganz durchwischen löst direkt aus. Löschen geht ohne Rückfrage und lässt sich 5 Sekunden rückgängig machen. Buchungen aus Daueraufträgen und Erstattungen fragen vorher nach. Auf dem iPad öffnet ein Rechtsklick dasselbe Menü.
- Wird eine Erstattung gelöscht, ist die zugehörige Forderung wieder offen.

## Buchungen bearbeiten

Buchung antippen (unter „Letzte Einträge“ in der Eingabe oder im Verlauf) → Formular „… bearbeiten“ → „Speichern“. Direkt danach lässt sich die Änderung im Hinweis unten rückgängig machen. „Löschen“ sitzt im selben Formular.
- Änderbar: Betrag, Datum, Konto (bei Umbuchungen Von- und Zielkonto), Kategorie, Notiz und bei Ausgaben „Wird erstattet“. Der Typ (Ausgabe, Einnahme, Umbuchung …) bleibt fest.
- „Wird erstattet“ an legt eine offene Forderung an, aus entfernt sie. Betrag, Datum und Notiz einer offenen Forderung ziehen mit.
- Ist die Forderung schon erstattet, sind Betrag und „Wird erstattet“ fest. Bei Erstattungs-Buchungen ist der Betrag fest.
- Buchungen aus Daueraufträgen: Die Änderung gilt nur für diese eine Buchung, der Dauerauftrag bleibt. Sie wird nicht neu gebucht.
- Jede Änderung bekommt einen neuen Zeitstempel, damit sie beim Zusammenführen zwischen Geräten gewinnt.

## Forderungen und Schulden an Personen

Unter „Monat“ und „Mehr“ (auf dem iPad auch in der Bilanz) stehen die offenen Forderungen und Schulden mit den Knöpfen „+ Forderung“ und „+ Schuld“.
- **Forderung:** Geld, das du noch bekommst, ohne vorherige Ausgabe (z. B. Rückzahlung einer Versicherung, Gutschrift, Geld von Freunden). Felder: Von wem / wofür, Betrag, Datum, Eingangskonto, Einnahme-Kategorie (Standard „Sonstige Einnahmen“), Notiz.
- **Schuld:** Geld, das du jemandem schuldest. Felder: An wen / wofür, Betrag, Datum, Zahlkonto, Ausgabe-Kategorie (Standard „Sonstiges“), Notiz.
- **Buchhaltung (periodengerecht):** Die Forderung zählt im Monat ihres Datums als Einnahme in der GuV und sofort im Vermögen. Der Geldeingang („Eingegangen“) ist neutral und erhöht nur den Kontostand. Eine Schuld zählt spiegelbildlich als Ausgabe und als Verbindlichkeit „Schulden an Personen“; das Bezahlen ist neutral.
- Schulden an Personen zählen nicht gegen ein Budget, nicht zum Tilgungsplan der Kreditkarte und nicht zum Notgroschen-Durchschnitt.
- Beim Anlegen wählst du den Status: „Nur vermerken (offen)“ oder „Schon erhalten“ bzw. „Schon bezahlt“. Dann wird sofort ausgeglichen (Kontostand ändert sich, nichts bleibt offen).
- Geld, das schon auf dem Konto ist, buchst du in der Eingabe als „Einnahme“. Geld, das du erst noch bekommst, gehört unter „+ Forderung“ (Kategorie z. B. „Erstattungen“).
- Kommt mehr oder weniger als erwartet, bucht die App die Differenz als Einnahme bzw. Ausgabe.
- Offene Einträge lassen sich antippen und ändern (alle Felder) oder löschen. Im Verlauf erscheinen sie als „Forderung“ bzw. „Schuld“, das Bezahlen als „Zahlung“. Nach dem Eingang bzw. Bezahlen muss erst diese Buchung gelöscht werden, bevor sich die Forderung ändern lässt.
- Forderungen aus „Wird erstattet“ bei einer Ausgabe bleiben wie bisher: Ausgabe und Erstattung sind beide neutral.

## Daueraufträge

- Werden beim Öffnen automatisch gebucht. Jede Buchung hat eine feste ID, deshalb wird zwischen den Geräten nichts doppelt gebucht.
- Vierteljährliche Zahlungen werden als Monatsäquivalent eingeplant.
- **Tilgung „bis getilgt“:** Die letzte Rate ist genau die Restschuld, danach endet der Dauerauftrag.

## Ziele

Reihenfolge: Schuldenfrei → Notgroschen (3 × Ø echte Monatsausgaben der letzten 3 Monate, ohne Sparen und Tilgung) → Rücklagen → Wohnung (Eigenkapital, alle Depots).

**Schuldenfrei:** Die Prognose rechnet Monat für Monat: Zins auf die Kreditkarte, Tilgungs-Dauerauftrag, danach geht das freie Geld des Monats (Netto minus alle Daueraufträge) in den Dispo. Ist ein Monat überplant, wächst der Dispo. Unter „Mehr“ › Ziele sind **Startschulden** (Basis für den Fortschritt, leer = heutige Schulden) und ein **Zieldatum** (Monat) änderbar. Mit Zieldatum zeigt die App die nötige Tilgung pro Monat (Restschuld durch verbleibende Monate, ohne Zinsen) und ob die Prognose rechtzeitig ist.

Umverteilung, die die App vorschlägt und die du bestätigst:
1. **Tilgung beendet:** Budget-Konten gehen zurück auf ihre Budgets, der Rest fließt in den Notgroschen.
2. **Notgroschen erreicht:** Seine Rate wird auf Rücklagen und Wohnung verteilt, nach der benötigten Rate aus Zielbetrag und Zieljahr. Ohne Ziele gehen zuerst die Rücklagen vor.

Die Daueraufträge in der Bank-App änderst du selbst.

## Depot

- **Einlesen:** Transaktions-CSV (Stückzahl, Einstandskurs) und/oder Vermögensübersicht als PDF (Stückzahl, Kurs, Cash). Übernommen wird nur, was du antippst.
- **Live-Kurse:** Werden einmal beim Öffnen abgefragt.
  - Wertpapiere: Yahoo Finance über den Zwischendienst `proxy.cors.dev`. Yahoo erlaubt keinen direkten Abruf aus dem Browser.
  - Krypto: `api.coinbase.com`, in Euro.
  - Fremdwährungen (z. B. USD, GBp) rechnet die App mit dem Tageswechselkurs in Euro um.
  - Bei einem Ausfall bleibt der letzte Kurs mit seinem Datum stehen.
  - Gesendet werden nur Kürzel bzw. ISINs, nie Stückzahlen, Beträge oder Namen.
- **Kurs-Kürzel:** Für jedes Wertpapier einmal zuordnen. Die App schlägt eins vor, Xetra bzw. eine Euro-Börse wird bevorzugt.
- **Sparplan:** Hinterlege je Wertpapier einen Betrag, dazu den Ausführungstag und den Startmonat. Am Ausführungstag gilt: Stück += Betrag ÷ aktueller Kurs (geschätzt). Der Einstandskurs wird als gleitender Durchschnitt fortgeführt, das Guthaben sinkt um die Summe. Der Monatsabschluss mit PDF/CSV korrigiert die Werte.
- **Gewinn/Verlust:** Kurswert minus Einstand, je Position und je Depot.
- **Depotverlauf:** Nach den Live-Kursen speichert die App einmal am Tag je Depot Kurswert und Einstand (`depotHistory`, ein Eintrag pro Depot und Tag). Das Datum ist das jüngste Kursdatum der Positionen: Vor neuen Kursen wird der letzte Stand auf seinem Datum gesichert, ohne neue Kurse entsteht kein Punkt für heute. Auszüge zählen mit ihrem eigenen Datum. Beim Zusammenführen wird der Depotstand der importierten Datei nachgetragen, falls er fehlt. Das Diagramm in der Bilanz zeigt beide Linien mit echten Tagesabständen, pro Depot oder alle zusammen.

## Monatsabschluss

Oben zeigt die Kennzahl „Abgleich offen: X Konten“, also wie viele Kontostände noch nicht eingetragen sind. Nach dem Speichern steht dort „Abgeschlossen“. Die App erinnert dich am Monatsletzten, fragt am 1. nach und erinnert danach täglich. Die Erinnerung lässt sich pro Monat pausieren. Der Abschluss enthält:
- GuV mit Erklärungen (i), Top-3-Ausgaben, Budgetüberschreitungen und Budgeteinsparungen (Betrag und Prozent des Budgets) und ein Fazit
- die Umbuchung des Restbudgets (übriges Budget verfällt)
- den Abgleich der Kontostände, Abweichungen werden als Korrektur gebucht
- einen Snapshot für den Vermögensverlauf. Wird er nach dem 1. des Folgemonats erstellt, gilt er als „verspätet“.

## Layout und Gestaltung

Die Oberfläche folgt den Apple Human Interface Guidelines, auf iPhone und iPad gleich:
- **Seitenkopf:** Jede Seite beginnt mit einem großen, linksbündigen Titel (34 pt) an derselben Stelle. Monatsseiten (Monat, Verlauf, GuV, Abschluss) zeigen den Monat als Titel, das Jahr etwas kleiner daneben und rechts die Pfeile ‹ ›. Die Eingabe hat bewusst keinen Titel, damit das Tastenfeld daumennah bleibt.
- **Erster Block:** Zuerst Hinweise (Abschluss, Backup, Verteilung), dann eine Kennzahl-Karte: Übersicht und Konten = Nettovermögen, Monat = Rest-Budget, GuV = Ergebnis, Bilanz = Vermögen, Verlauf = Ausgaben des Monats, Abschluss = offene Kontoabgleiche. „Mehr“ hat keine Kennzahl.
- **Tab-Leiste (iPhone):** Die Seite selbst scrollt nie, nur der Inhalt (`#app`). Die Leiste sitzt fest am unteren Rand, weil iOS mit `position:fixed` angeheftete Leisten beim Scrollen verschieben kann. Neuer Code scrollt mit `toTop()` nach oben, nicht mit `window.scrollTo`. Das iPad scrollt weiter die ganze Seite neben der Seitenleiste.
- **Schriftskala:** 34 (Titel, Kennzahl) · 22 (Zwischenwerte, Sheet-Titel) · 17 (Text, Buttons) · 15 (Nebentext, Tabellen, Chips) · 13 (Labels, Abschnittsüberschriften) · 11 (Tab-Leiste). Ausnahme: der Betrag in der Eingabe (46).
- **Abstände:** 8-pt-Raster (4, 8, 16, 24, 32 px).
- **Formen:** Karten und Sheets 16 px Radius, Buttons und Felder 12 px, Chips und Balken als Kapsel. Karten ohne Schatten, nur hellere Fläche und feine Linie.
- **Farben:** Blau (#4F8CFF) ist die einzige Akzentfarbe. Grün, Gelb und Rot stehen nur für Bedeutungen (im Plan, knapp, überzogen).
- **Icons:** Eigene einfarbige Linien-Icons (SVG) überall: Tab-Leiste, Kategorien, Listen, Hinweise, Buttons, Chips und Meldungen. Das Icon in einem Hinweis hat dessen Farbe (gelb, rot, blau). Pfeile „→“ im Text bleiben Text. Kategorien speichern weiterhin ein Emoji, die App zeigt das passende Linien-Icon. Für unbekannte Emoji erscheint das Emoji selbst.
- **Animationen:** Seiten- und Monatswechsel blenden kurz ein (0,2 s), Sheets gleiten von unten herein, Balken füllen sich, gespeicherte Einträge leuchten kurz grün auf. Ist in iOS „Bewegung reduzieren“ aktiv, ist alles aus.

## Entwicklung

| Datei | Inhalt |
|---|---|
| `finanz-core.js` | Kernlogik ohne Abhängigkeiten (Browser + Node) |
| `finanz-core.test.js` | Tests: `node finanz-core.test.js` |
| `build/app.template.html` | Oberfläche |
| `build/e2e*.js` | Oberflächentests im Headless-Chrome (`e2e_neu.js` = Testfälle der Revision 15.12., `e2e_forderungen.js` = Forderungen und Schulden, `e2e_tableiste.js` = Tab-Leiste bleibt beim Scrollen unten, `e2e_abschluss.js` = GuV-Vergleich, Depotverlauf, Abschluss, Trennung im Verlauf) |
| `anforderungen/` | Anforderungen und Testfälle neuer Vorhaben (V-Modell) |
| `build/build.js` | baut `finanzmanager.html` (Kern + PDF-Leser + Patch Notes) und prüft, dass keine persönlichen Wörter enthalten sind |
| `CHANGELOG.md` | Patch Notes, eine Revision pro Tag. Erscheint in der App unter „Mehr“. |

Regeln: Persönliche Startdaten (`finanzen-start.json`) und Kontoauszüge gehören nie ins Repository. Größere Änderungen bekommen einen Eintrag in den Patch Notes.
