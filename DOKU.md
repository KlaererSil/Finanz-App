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
- Nach 7 Tagen ohne Export erinnert die App an ein Backup.

## Konten

| Art | Zweck |
|---|---|
| giro | Gehaltskonto. Alle Daueraufträge gehen von hier ab. Ein Minus zählt als Dispo. |
| budget | Konten für den Alltag. Ihr Zufluss entspricht der Summe ihrer Kategorie-Budgets. |
| sparen | Notgroschen und Rücklagen |
| depot | Wertpapiere. Der Kontostand ist das Guthaben (Cash). |
| schulden | Kreditkarte o. Ä., mit Zinssatz für die Tilgungsprognose |

**Konto anlegen:** Reiter „Konten“ → „+ Konto anlegen“ (Name, Art, aktueller Stand).

**Konten in der Eingabe:** Der Stift ✏️ vor der Konten-Leiste in der Eingabe öffnet „Konten in der Eingabe“. Dort legst du Konten an, änderst die Reihenfolge mit ▲▼, blendest Konten nur aus der Eingabe aus („Ausblenden“ / „+ Anzeigen“) oder löschst sie ganz (🗑, mit Sicherheitsabfrage). Neue Konten erscheinen sofort in der Eingabe. Ohne eigene Auswahl zeigt die Eingabe Giro-, Budget- und Schuldenkonten.

**Konto löschen:** Konto antippen → „Konto löschen“ → Sicherheitsabfrage „Bist du sicher, dieses Konto zu löschen?“.
- Hat das Konto Buchungen, Wertpapiere oder Depotverlauf, wird es nur ausgeblendet: Die Buchungen bleiben in Verlauf und GuV, das Konto erscheint nicht mehr in Listen, Auswahl und Bilanz.
- Ohne Buchungen wird es ganz entfernt.
- Daueraufträge von oder zu dem Konto werden mit gelöscht (die Abfrage nennt sie).
- Bezahlt das Konto noch Kategorien, geht Löschen erst, wenn sie unter „Mehr“ → Kategorien umgehängt sind.
- Ist noch Geld darauf, warnt die Abfrage: Der Betrag zählt danach nicht mehr zum Vermögen.

## Buchungen bearbeiten

Buchung antippen (unter „Letzte Einträge“ in der Eingabe oder im Verlauf) → Formular „… bearbeiten“ → „Speichern“. Direkt danach lässt sich die Änderung im Hinweis unten rückgängig machen. „Löschen“ sitzt im selben Formular.
- Änderbar: Betrag, Datum, Konto (bei Umbuchungen Von- und Zielkonto), Kategorie, Notiz und bei Ausgaben „Wird erstattet“. Der Typ (Ausgabe, Einnahme, Umbuchung …) bleibt fest.
- „Wird erstattet“ an legt eine offene Forderung an, aus entfernt sie. Betrag, Datum und Notiz einer offenen Forderung ziehen mit.
- Ist die Forderung schon erstattet, sind Betrag und „Wird erstattet“ fest. Bei Erstattungs-Buchungen ist der Betrag fest.
- Buchungen aus Daueraufträgen: Die Änderung gilt nur für diese eine Buchung, der Dauerauftrag bleibt. Sie wird nicht neu gebucht.
- Jede Änderung bekommt einen neuen Zeitstempel, damit sie beim Zusammenführen zwischen Geräten gewinnt.

## Daueraufträge

- Werden beim Öffnen automatisch gebucht. Jede Buchung hat eine feste ID, deshalb wird zwischen den Geräten nichts doppelt gebucht.
- Vierteljährliche Zahlungen werden als Monatsäquivalent eingeplant.
- **Tilgung „bis getilgt“:** Die letzte Rate ist genau die Restschuld, danach endet der Dauerauftrag.

## Ziele

Reihenfolge: Schuldenfrei → Notgroschen (3 × Ø echte Monatsausgaben der letzten 3 Monate, ohne Sparen und Tilgung) → Rücklagen → Wohnung (Eigenkapital, alle Depots).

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
- **Depotverlauf:** Nach den Live-Kursen speichert die App einmal am Tag je Depot Kurswert und Einstand (`depotHistory`, ein Eintrag pro Depot und Tag). Das Diagramm in der Bilanz zeigt beide Linien, pro Depot oder alle zusammen. Rückwirkende Werte gibt es nicht.

## Monatsabschluss

Die App erinnert dich am Monatsletzten, fragt am 1. nach und erinnert danach täglich. Die Erinnerung lässt sich pro Monat pausieren. Der Abschluss enthält:
- GuV, Top-3-Ausgaben, Budgetüberschreitungen und ein Fazit
- die Umbuchung des Restbudgets (übriges Budget verfällt)
- den Abgleich der Kontostände, Abweichungen werden als Korrektur gebucht
- einen Snapshot für den Vermögensverlauf. Wird er nach dem 1. des Folgemonats erstellt, gilt er als „verspätet“.

## Entwicklung

| Datei | Inhalt |
|---|---|
| `finanz-core.js` | Kernlogik ohne Abhängigkeiten (Browser + Node) |
| `finanz-core.test.js` | Tests: `node finanz-core.test.js` |
| `build/app.template.html` | Oberfläche |
| `build/build.js` | baut `finanzmanager.html` (Kern + PDF-Leser + Patch Notes) und prüft, dass keine persönlichen Wörter enthalten sind |
| `CHANGELOG.md` | Patch Notes, eine Revision pro Tag. Erscheint in der App unter „Mehr“. |

Regeln: Persönliche Startdaten (`finanzen-start.json`) und Kontoauszüge gehören nie ins Repository. Größere Änderungen bekommen einen Eintrag in den Patch Notes.
