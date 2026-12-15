# Patch Notes

Alle Änderungen eines Tages bilden eine Revision. Die neueste steht oben.

## Revision 2026-12-15

### Layout
- Einheitliches Layout nach Apple-Vorbild: Jede Seite hat einen großen, linksbündigen Titel an derselben Stelle. Monatsseiten zeigen rechts daneben die Pfeile ‹ ›, auch der Tab „Monat“ lässt sich jetzt durch die Monate blättern. Der Abschluss wählt den Monat ebenfalls per Pfeil.
- Unter dem Titel folgen immer zuerst die Hinweise, dann eine Kennzahl-Karte (z. B. Rest-Budget im Monat, Ergebnis in der GuV).
- Feste Schriftgrößen und Abstände im 8-pt-Raster, einheitliche Ecken, Karten ohne Schatten.
- Neue Linien-Icons in Tab-Leiste, Kategorien und Listen. Beim Bearbeiten einer Kategorie wählst du das Symbol aus einer Icon-Auswahl.
- Dezente Animationen beim Seitenwechsel, für Sheets, Balken und gespeicherte Einträge. Aus, wenn in iOS „Bewegung reduzieren“ aktiv ist.

### Buchungen
- Neu: Buchungen nachträglich bearbeiten. Buchung antippen → Betrag, Datum, Konto, Kategorie, Notiz und „Wird erstattet“ ändern. Mit „Rückgängig“ direkt danach. Gilt auch für Buchungen aus Daueraufträgen (nur die eine Buchung).
- Fehler behoben: Auf dem iPhone sprang die Tab-Leiste in Ansichten mit wenig Inhalt (z. B. Verlauf) nach oben.

### Konten
- Neu: Konten löschen. Konto antippen → „Konto löschen“, mit Sicherheitsabfrage. Konten mit Buchungen werden ausgeblendet, der Verlauf bleibt. Daueraufträge des Kontos werden mit gelöscht.
- Neu: Konten direkt in der Eingabe verwalten (Stift ✏️ vor der Konten-Leiste): anlegen, ordnen, aus der Eingabe ausblenden oder ganz löschen. Neue Konten erscheinen sofort in der Eingabe, auch Spar- und Depotkonten.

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
