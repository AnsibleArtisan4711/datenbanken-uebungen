# Werkzeuge einrichten (P32)

*Erstellt am 18.12.2026. Die Skripte wurden im Container als Python-Modelle ausgeführt, nicht gegen SQL Server.*

## Was du brauchst

| Was | Wofür |
|---|---|
| Ubuntu 24.04 (VM oder WSL) mit `bash` und `python3` | alle Skripte |
| optional: **Testinstanz** von SQL Server (Evaluierungs- oder Developer-Edition des Herstellers; Bedingungen vorher selbst lesen) und SQL Server Management Studio | die T-SQL-Beispiele (`beispiel_*.sql`), im Kurs nicht ausgeführt |

## Regeln

T-SQL nur gegen eine Testinstanz mit Testdatenbanken ausführen, nie gegen Produktivdaten. Wiederherstellungsübungen überschreiben Datenbanken.

## Aufräumen

Die Skripte legen keine Dateien außerhalb des Modulordners an.
