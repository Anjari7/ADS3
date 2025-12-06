# Thema der Arbeit: Mediale Darstellung von Künstlicher Intelligenz im Arbeitsmarkt-Kontext. Eine datenbasierte Analyse der Jahre 2022–2024

## 1. Zweck des Skripts

Dieses Skript stellt einen automatisierten und reproduzierbaren Prozessablauf zur Analyse von Online-Nachrichtenartikeln der Medien Handelsblatt, Spiegel und Tagesschau bereit. Im Mittelpunkt steht die Berichterstattung über Künstliche Intelligenz im Arbeitsmarkt-Kontext im Zeitraum Januar 2022 bis Dezember 2024. Der Workflow umfasst die komplette Verarbeitungskette von der Extraktion der HTML-Artikel bis zur Analyse und Qualitätsprüfung und kann modular oder als Gesamtprozess ausgeführt werden.

## 2. Zentrale Pfade und Dateien

INPUT_ROOT: Ordner mit monatlichen HTML-Dateien

OUTPUT_ROOT: Ordner für alle erzeugten Dateien

- process_log.txt (Logdatei der ETL-Prozessausführung)
- articles.db (SQLite-Datenbank)
- cleaned_articles.xlsx
- prepared_articles.xlsx
- relevant_articles.xlsx
- plot_phasenvergleich.png
- plot_zeitverlauf.png
- plot_themenvergleich.png

Weitere Pfade:

- STOPWORD_FILE (lokale Stopwortliste)
- STOPWORD_URL (externe Stopwortquelle auf GitHub)

## 3. Wichtige Parameter

DATE_FROM = "2022-01-01" (Beginn des Analysezeitraums)
DATE_TO = "2024-12-31" (Ende des Analysezeitraums)
SELECTED_MEDIA = handelsblatt, spiegel, tagesschau
MAX_FILES_PER_MONTH = optionales Dateilimit pro Monat
MIN_CHARS = Mindestlänge eines Artikeltexts
PER_PAGE_CAP = optionales Artikellimit pro HTML-Datei

Zeitvorgaben zur Phaseneinteilung:

CHATGPT_LAUNCH = 30.11.2022
GPT4_RELEASE = 14.03.2023
POST_START = 01.01.2024

## 4. Workflow (Beschreibung der einzelnen Schritte)

0. Requirements und Konfigurationen

- Importiert alle benötigten Bibliotheken (u. a. pandas, numpy, sqlite3, BeautifulSoup, regex, matplotlib)
- Definiert alle zentralen Pfade und Parameter
- Initialisiert einen Logger, der den ETL-Prozess dokumentiert und Statusmeldungen speichert

1. Datenextraktion und Speicherung

- Erstellt eine SQLite-Datenbank (articles.db) mit der Tabelle articles, inklusive Indizes für date, month und medium
- Liest alle HTML-Dateien aus INPUT_ROOT
- Extrahiert Titel und Text
- Ermittelt Medium und Veröffentlichungsdatum auf Basis des Dateinamens
- Erzeugt einen SHA-256-Fingerprint zur Duplikaterkennung
- Speichert alle Artikel in articles und legt zusätzlich einen FTS5-Volltextindex an
- Gibt monatliche Extraktionsstatistiken aus und dokumentiert übersprungene Dateien

2. Datenbereinigung und Transformation

- Entfernt u.a. HTML-Tags, Sonderzeichen sowie mehrfache Leerzeichen
- Normalisiert Bindestriche und wandelt Texte in Kleinschreibung um
- Entfernt Duplikate und Artikel unterhalb der definierten Mindesttextlänge (MIN_CHARS)
- Speichert das Ergebnis in cleaned_articles.xlsx
- Überträgt die bereinigten Daten zusätzlich in die SQLite-DB unter articles_cleaned

3. Datenvorbereitung und Phaseneinteilung

- Tokenisiert die Texte und entfernt Stopwörter sowie sehr kurze Tokens. Ausnahmen: KI relevante Begriffe („ki“, „ai“) bleiben erhalten
- Ordnet jeden Artikel anhand des Datums einer Phase zu
  - Pre-ChatGPT: bis 29.11.2022
  - Launch: 30.11.2022 – 13.03.2023
  - Improvement: 14.03.2023 – 31.12.2023
  - Post-Improvement: ab 01.01.2024
- Speichert den vorbereiteten Datensatz in prepared_articles.xlsx

4. Relevanzfilterung

- Durchsucht Titel und Text nach spezifischen KI-Begriffen (z. B. „ChatGPT“, „GPT-4“, „LLM“) und arbeitsmarktbezogenen Begriffen (z. B. „Jobverlust“, „Beschäftigte“, „Weiterbildung“)
- Zählt Treffer in Titel und Text
- Markiert einen Artikel als relevant, wenn
  - mindestens ein KI- und ein Arbeitsmarkt-Begriff vorkommen oder
  - ausreichend viele Treffer vorhanden sind und der Titel Hinweise enthält
- Speichert alle relevanten Artikel in relevant_articles.xlsx

5. Analytische Auswertung

- Basierend auf den Datensatz: relevant_articles.xlsx werden drei Diagramme erzeugt
  - Berichterstattung nach Phasen (plot_phasenvergleich.png)
  - Berichterstattung nach Monaten (plot_zeitverlauf.png)
  - Thematische Schwerpunkte pro Phase (plot_themenvergleich.png)
- Alle Grafiken werden im Output-Ordner gespeichert

6. Datenqualität und Validierung

- Es werden Quality Checks durchgeführt für: articles.db, cleaned_articles.xlsx und relevant_articles.xlsx
- Analysiert werden u.a.
  - Fehlende Titel und Texte
  - Textlängen
  - Duplikate
  - Verteilung der Medien
  - Phaseneinteilung
  - Beispielartikel (frühester Artikel im Zeitraum)
- Alle Ergebnisse werden in der Konsole ausgegeben
