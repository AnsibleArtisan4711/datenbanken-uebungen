# Ausstattung für das Datenbank-Labor

*Erstellt am 18.12.2026. Die Skripte wurden im Container geprüft, nicht in Hyper-V.*

## Was du brauchst

| Was | Wofür |
|---|---|
| `db01` (Debian oder Ubuntu Server) mit zusätzlicher Platte, im Subnetz `10.31.0.0/24` | alle Module; Pakete `mariadb-server`, `mariadb-backup`, `postgresql-16`, `openssl`, `python3` |
| `db02` (gleich) | Modul 8 (Replikation) |
| `client01` (Linux) | Verbindungen von außen, Pings |
| privater Switch `Lab-DB` | alle VM-Teile |

## Vorbereiten

1. Die Skripte der Reihe laufen **ohne VMs** auf einem Wegwerf-Linux (Ubuntu 24.04): `sudo apt install mariadb-server mariadb-backup postgresql-16 openssl python3`. Sie starten eigene Instanzen unter `/tmp/p31` (MariaDB-Ports 3311/3312, PostgreSQL-Ports 5441/5442) und legen PostgreSQL-Cluster an (`pg_createcluster`).
2. Starte die Skripte als `root`; **nicht auf einem System mit echten Datenbanken ausführen**. `lab_down` entfernt die Testinstanzen am Ende.
3. Alle Skripte nacheinander: `sudo bash run_all.sh` im Kursordner. Das dauert gut 10 Minuten (Modul 8 am längsten); rufe die Module einzeln auf, wenn dir das zu lang ist.
4. Wird ein MariaDB-Dienst der Pakete mit installiert, starte ihn nicht; die Skripte brauchen ihn nicht.

## Testdaten

Alle Kennwörter (`Test-…-12345`), Namen und Daten sind erfunden und gelten nur im Labor.

## Aufräumen

Prüfe nach den Läufen: `pg_lsclusters` (nur `main` darf übrig sein), `ls /tmp/p31` (muss fehlen) und `pgrep mariadbd` (leer). Lösche Prüfpunkte der VMs erst nach der Abnahme.
