# Ausstattung für das Datenbanklabor

*Erstellt am 18.12.2026. Die Ausgaben stammen aus einem Test in zwei Netzwerk-Namespaces (`testlabor30.sh`), nicht aus Hyper-V.*

## Was du brauchst

| Was | Wofür |
|---|---|
| `db-server`: Debian 12, PostgreSQL (Paket `postgresql`) | der Datenbankserver (Lehrplan: Version 15; getestet: 16.15 auf Ubuntu 24.04) |
| `db-client`: Windows 11 oder Debian mit Desktop, DBeaver Community | der grafische Client; alternativ `psql` (Paket `postgresql-client`) |
| privater Switch `DB-Lab` (Hyper-V) | Labornetz `192.168.100.0/24`, **kein** Internet |
| Internetphase nur in Modul 2, Aufgabe 1 | Installation von PostgreSQL, DBeaver und Treiber |

## Vorbereiten

1. Baue das Labor nach Modul 2 auf (zwei VMs, `192.168.100.10` und `192.168.100.20`).
2. Lege die Rolle `labuser` und die Datenbank `firma` (Besitzer `labuser`) an (Modul 2, Aufgabe 4).
3. Arbeite die Module der Reihe nach durch; jedes setzt die Daten des vorigen voraus.

## Testdaten

Datenbank `firma` mit den Tabellen `abteilung`, `mitarbeiter` und `projekt` (Module 3 und 4), Namen und Adressen im Bereich `example.com`. Für Modul 10 entstehen 100 000 Testzeilen, die du am Ende wieder löschst.

## Aufräumen

Am Ende von Modul 12 bleiben nur `firma` und die Sicherungsdateien in deinem Heimatverzeichnis; Testdatenbanken (`firma_restore`, `firma_restore2`, `normtest`) löschst du mit `dropdb`.
