# Patch Notes

Alle Änderungen eines Tages bilden eine Revision. Die neueste steht oben.

## Revision 2026-12-30

### GuV
- Neu: Veränderung zum Vormonat in Prozent für Einnahmen, Ausgaben und jede Kategorie, bei der Sparquote in Prozentpunkten. Grün heißt besser, rot schlechter. Der laufende Monat wird mit dem Vormonat bis zum gleichen Tag verglichen.

### Depotverlauf
- Behoben: Der letzte Depotstand ging verloren, wenn die App neue Kurse geladen hat. Er wird jetzt vorher auf seinem eigenen Datum gesichert. Ohne neue Kurse entsteht kein Punkt mehr für heute.
- Ein eingelesener Auszug landet mit seinem Datum im Verlauf. Beim Zusammenführen mit einer älteren Exportdatei wird deren Depotstand nachgetragen.
- Die Abstände im Diagramm entsprechen jetzt den echten Tagen.

### Abschluss
- Neu: Budgetüberschreitungen auch in Prozent, dazu Budgeteinsparungen in Grün mit Betrag und Prozent.
- Neu: Kleines (i) bei Einnahmen, Ausgaben und Sparquote. Drüberfahren oder Antippen erklärt die Zahl.
- Behoben: „Kontoen“ heißt jetzt „Konten“.

### Verlauf
- Neu: Nach Abschluss und Export zeigt eine grüne Trennlinie, dass der Monat erledigt ist. Fehlt der Export oder hat sich danach etwas geändert, ist die Linie gelb. Neue oder geänderte Buchungen stehen darüber. Alles bleibt bearbeitbar.

### Bilanz
- Mehr Abstand zwischen „+ Forderung“ / „+ Schuld“ und dem Depotverlauf.

### Tab-Leiste
- Behoben: Die Tab-Leiste rutscht auf dem iPhone beim Scrollen nicht mehr nach oben, zum Beispiel in der Eingabe. Es scrollt nur noch der Inhalt darüber, die Leiste bleibt am unteren Rand.

## Revision 2026-12-25

### Geheim-Modus
- Neu: Mit dem Auge auf jeder Seite (oder unter „Mehr“) verdeckst du alle Beträge, Prozente, Stückzahlen und Diagramme, um die App anderen zu zeigen. Rot, Gelb und Grün bei Zahlen und Balken werden grau, Balken sind alle gleich lang. Warnungen, Budgetüberschreitungen und Fazit sind ausgeblendet.
- Ist der Modus an, bleibt das Auge auf jeder Seite leicht blau markiert. Ein Tipp darauf schaltet ihn wieder aus.
- Der Modus bleibt nach dem Schließen der App an und gilt nur für dieses Gerät. Buchen geht weiter: Der gerade getippte Betrag bleibt sichtbar.

## Revision 2026-12-24

### Widget
- Neu: Ausgaben aus dem Home-Bildschirm-Widget übernehmen. Das Widget öffnet die App mit der Liste, du prüfst Konto und Kategorie und buchst alles auf einmal. Doppelt gebucht wird nichts.
- Neu: „Aus Widget einfügen“ in der Eingabe für die App auf dem Home-Bildschirm. Der Browser und die Home-Bildschirm-App haben getrennte Daten, deshalb geht die Liste dort über „Kopieren“ und „Einfügen“.

## Revision 2026-12-22

### Eingabe
- Das Feld „Konto“ steht jetzt über dem Betrag, direkt unter dem Umschalter Ausgabe/Einnahme.

## Revision 2026-12-21

### Eingabe
- Neu: Einnahmen erfassen. Oben in der Eingabe schaltest du zwischen „Ausgabe“ und „Einnahme“ um. Bei „Einnahme“ erscheinen die Einnahme-Kategorien (Gehalt, Erstattungen, Sonstige Einnahmen und eigene), der Betrag wird grün mit „+“ angezeigt. Die Buchung erhöht den Kontostand und zählt in der GuV als Einnahme.
- Neu: Eigene Einnahme-Kategorien (z. B. „Übungsleiter“) direkt in der Eingabe über „Neue Kategorie“ oder unter „Mehr“ → „Einnahme-Kategorien“ anlegen, ohne Budget.
- Nach dem Speichern springt die Eingabe wieder auf „Ausgabe“.

## Revision 2026-12-18

### Eingabe
- Neu: Statt der Konten-Leiste zum Schieben gibt es ein Feld „Konto“ mit dem zuletzt genutzten Konto und seinem Rest. Ein Tipp öffnet von unten eine Liste aller Konten der Eingabe, gruppiert nach Girokonto, Budgetkonten, Sparen, Depot und Kredit, mit Rest im Budget bzw. Kontostand. „Konten bearbeiten“ sitzt unten in dieser Liste.
- Die Eingabe startet mit dem Konto, auf das du zuletzt gebucht hast (pro Gerät gemerkt).

## Revision 2026-12-17

### Ziele
- Neu: Beim Ziel „Schuldenfrei“ sind Startschulden und ein Zieldatum änderbar. Mit Zieldatum zeigt die App die nötige Tilgung pro Monat und ob du im Plan bist.

### Eingabe
- Fehler behoben: Beträge mit Tausenderpunkt ohne Komma („1.700“) wurden als 1,70 € gelesen, jetzt als 1.700 €.

## Revision 2026-12-15

### Layout
- Einheitliches Layout nach Apple-Vorbild: Jede Seite hat einen großen, linksbündigen Titel an derselben Stelle. Monatsseiten zeigen rechts daneben die Pfeile ‹ ›, auch der Tab „Monat“ lässt sich jetzt durch die Monate blättern. Der Abschluss wählt den Monat ebenfalls per Pfeil.
- Unter dem Titel folgen immer zuerst die Hinweise, dann eine Kennzahl-Karte (z. B. Rest-Budget im Monat, Ergebnis in der GuV).
- Feste Schriftgrößen und Abstände im 8-pt-Raster, einheitliche Ecken, Karten ohne Schatten.
- Neue Linien-Icons überall statt Emoji: Tab-Leiste, Kategorien, Listen, Hinweise, Buttons und Meldungen. Die Notiz hat ein eigenes Notizzettel-Icon. Beim Bearbeiten einer Kategorie wählst du das Symbol aus einer Icon-Auswahl.
- Dezente Animationen beim Seitenwechsel, für Sheets, Balken und gespeicherte Einträge. Aus, wenn in iOS „Bewegung reduzieren“ aktiv ist.

### Verlauf
- Neu: Kennzahl „Ausgaben“ des Monats mit Vergleich zum Vormonat bis zum gleichen Tag.
- Neu: Suche nach Notiz, Kategorie, Konto oder Betrag („12,50“, „>100“, „<20“) und Filter für Konto, Kategorie und Art mit Mehrfachauswahl, wahlweise über alle Monate. Die Kennzahl zeigt dann die Summe der Treffer.
- Neu: Wischgesten wie in iOS Mail. Nach links löschen (mit Rückgängig), nach rechts bearbeiten. Buchungen aus Daueraufträgen und Erstattungen fragen vor dem Löschen nach. Auf dem iPad per Rechtsklick.
- Fehler behoben: Wird eine Erstattung gelöscht, ist die Forderung wieder offen (vorher fehlte der Betrag im Vermögen).

### Abschluss
- Neu: Kennzahl „Abgleich offen: X Konten“, nach dem Speichern „Abgeschlossen“.

### Backup
- Erinnerungsabstand unter „Mehr“ einstellbar (Standard 7 Tage). Zusätzlich Erinnerung nach 30 neuen Buchungen seit dem letzten Export, abschaltbar. Neu: „Später“ blendet die Erinnerung bis morgen aus. Auf dem iPad steht sie auch in der Übersicht.
- Neu: Gerät als Haupt- oder Zweitgerät festlegen. Das Zweitgerät (iPad) fragt bei jedem Öffnen nach der neuesten Datei aus iCloud und erinnert nur an den Export, wenn dort etwas geändert wurde.

### Forderungen und Schulden
- Neu: Forderungen ohne vorherige Ausgabe selbst anlegen (z. B. Rückzahlung einer Versicherung oder Geld von Freunden). Sie zählen im Monat des Anlegens als Einnahme und sofort im Vermögen; der Geldeingang ist neutral.
- Beim Anlegen wählbar: „Nur vermerken (offen)“ oder „Schon erhalten“ bzw. „Schon bezahlt“.
- Neu: Schulden an Personen erfassen. Sie zählen als Ausgabe (ohne Budget) und als Verbindlichkeit; das Bezahlen ist neutral.
- Offene Einträge unter „Monat“, „Mehr“ und in der Bilanz, antippen zum Ändern oder Löschen. Die Übersicht zeigt offene Forderungen und Schulden.

### Buchungen
- Neu: Buchungen nachträglich bearbeiten. Buchung antippen → Betrag, Datum, Konto, Kategorie, Notiz und „Wird erstattet“ ändern. Mit „Rückgängig“ direkt danach. Gilt auch für Buchungen aus Daueraufträgen (nur die eine Buchung).
- Fehler behoben: Auf dem iPhone sprang die Tab-Leiste in Ansichten mit wenig Inhalt (z. B. Verlauf) nach oben.

### Konten
- Neu: Konten löschen. Konto antippen → „Konto löschen“, mit Sicherheitsabfrage. Konten mit Buchungen werden ausgeblendet, der Verlauf bleibt. Daueraufträge des Kontos werden mit gelöscht.
- Neu: Konten direkt in der Eingabe verwalten (Stift vor der Konten-Leiste): anlegen, ordnen, aus der Eingabe ausblenden oder ganz löschen. Neue Konten erscheinen sofort in der Eingabe, auch Spar- und Depotkonten.

## Revision 2026-12-14

### Depot
- Fehler behoben: Selbst eingetragene Kurs-Kürzel werden jetzt immer gespeichert, auch wenn die Prüfung bei Yahoo gerade scheitert. Die Währung holt die App beim nächsten Kursabruf nach.

## Revision 2026-12-13

### Depot
- Live-Kurse: Beim Öffnen holt die App einmal die aktuellen Kurse (Wertpapiere über Yahoo Finance, Krypto über Coinbase). Nach außen gehen nur die Kürzel, nie Stückzahlen oder Beträge.
- Fällt die Abfrage aus, bleibt der letzte Kurs mit seinem Datum stehen.
- Neu: „Kurs-Kürzel“ schlägt je ISIN ein Kürzel vor (Xetra bzw. Euro-Börse bevorzugt). Kurse in Fremdwährung werden mit dem Tageswechselkurs umgerechnet.
- Neu: „Sparplan“ je Depot. Am Ausführungstag rechnet die App die neuen Stück (Betrag ÷ Kurs, geschätzt). Der PDF-/CSV-Abgleich übernimmt die exakten Werte.
- Krypto-Positionen aus der Vermögensübersicht werden als Krypto erkannt.
- Gewinn/Verlust je Position und Depot aus den Einstandskursen.
- Neu: Diagramm „Depotverlauf“ in der Bilanz (Wert und Einstand je Tag, pro Depot oder alle zusammen). Aufgezeichnet wird einmal täglich nach den Live-Kursen.

### Ziele und Daueraufträge
- Tilgungs-Daueraufträge enden automatisch, sobald die Schuld bezahlt ist. Die letzte Rate ist genau die Restschuld.
- Nach der Tilgung schlägt die App eine Umverteilung vor: Budget-Konten zurück auf ihre Budgets, Rest in den Notgroschen.
- Ist der Notgroschen erreicht, verteilt die App dessen Rate auf Rücklagen und Wohnung, nach Zielbetrag und Zieljahr. Ohne Ziele gehen zuerst die Rücklagen vor.

### Monatsabschluss
- Neu: Kontostände abgleichen. Abweichungen zur Bank werden als Korrektur gebucht.

### Früher am selben Tag
- iPhone-Version auf GitHub Pages, Ersteinrichtung.
- iPad-Ansichten: Übersicht, GuV, Bilanz, Depot, Monatsabschluss.
- Depot-Import aus Transaktions-CSV und Vermögensübersicht (PDF), Abgleich per Tipp.
- Sync zwischen Geräten per Export/Import mit Zusammenführen.
- Erinnerung zum Monatsabschluss, Restbudget-Umbuchung.
- Dark Mode mit mehr Kontrast, letzte 10 Einträge unter der Eingabe, Konten anlegen, Positionen je Depot, App-Icon.
- Patch Notes in der App unter „Mehr“.

## Revision 2026-12-12

- Kernlogik (Konten, Buchungen, Daueraufträge, Budgets, Ziele) mit automatischen Tests.
- Flussdiagramm der Geldflüsse.
