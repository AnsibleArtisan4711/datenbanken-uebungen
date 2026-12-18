# Ausstattung für das Sicherungs-Labor

*Erstellt am 18.12.2026. Die Skripte wurden im Container geprüft, nicht in Hyper-V.*

## Was du brauchst

| Was | Wofür |
|---|---|
| ein Wegwerf-Linux (Ubuntu 24.04 oder Debian), `root` | alle Module mit Datenbanken (2, 3, 4, 5, 6, 8) |
| Pakete `postgresql-16`, `mariadb-server`, `sqlite3`, `age`, `gzip`, `util-linux` (für `flock`), `python3` | je nach Modul |

## Vorbereiten

1. Installiere: `sudo apt install postgresql-16 mariadb-server sqlite3 age python3`. Die Skripte starten eigene Instanzen unter `/tmp/p68` (PostgreSQL 5481/5482, MariaDB 3381/3382) und legen PostgreSQL-Cluster an; die Dienste der Pakete müssen nicht laufen.
2. Starte die Skripte als `root`; **nicht auf einem Rechner mit echten Datenbanken**. Prüfe vorher, dass die Ports frei sind (`ss -tln`).
3. Modul 1 und 7 brauchen keine Datenbank. Modul 3 braucht nur `sqlite3`.
4. Alle Skripte nacheinander: `sudo bash run_all.sh` im Kursordner (dauert einige Minuten).

## Testdaten

Schlüssel, Namen und Daten sind erfunden. Die age-Schlüssel entstehen im Lauf unter `/tmp/p68` und werden am Ende gelöscht.

## Aufräumen

Prüfe: `pg_lsclusters` (nur `main` darf übrig sein), `ls /tmp/p68` (muss fehlen), `pgrep mariadbd` (leer).
