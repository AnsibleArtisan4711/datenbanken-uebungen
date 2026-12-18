# Ausstattung für das Redis-Labor

*Erstellt am 18.12.2026. Die Skripte wurden im Container mit Redis 7.0.15 geprüft, nicht in Hyper-V.*

## Was du brauchst

| Was | Wofür |
|---|---|
| ein Linux-Rechner (Ubuntu 24.04 im Test) | alle Module |
| Pakete `redis-server` (liefert `redis-cli`), `python3`, `coreutils` | Module 1 bis 8 |
| freie Ports 6399 und 6400 auf `127.0.0.1` | Skripte |
| optional: zwei Hyper-V-VMs `redis01`, `redis02`, MongoDB | echtes Labor, im Kurs nicht aufgebaut |

## Vorbereiten

1. Installiere: `sudo apt install redis-server`. Ein vom Paket gestarteter Dienst auf Port 6379 stört die Skripte nicht.
2. Alle Skripte nacheinander: `bash run_all.sh` im Kursordner. Dateien liegen unter `/tmp/p67`; `lab_down` in `lab.sh` beendet die Instanzen und räumt auf.
3. Prüfe vor dem Start, dass die Ports 6399 und 6400 frei sind: `ss -ltn | grep -E ':(6399|6400) '` (keine Ausgabe).

## Testdaten

Schlüssel, Namen und die Kennwörter `Beispiel-Pw-1` und `Beispiel-Pw-2` sind erfunden und gelten nur im Labor.

## Aufräumen

Nach den Läufen: `pgrep -a redis-server` (keine Instanz mit `/tmp/p67`), `ls /tmp/p67` (muss fehlen).
