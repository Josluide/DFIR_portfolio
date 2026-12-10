# Bloc 3 — Live Forensics

Acquisition et analyse des données d'un système allumé : données volatiles (heure, sessions, réseau,
processus) et non-volatiles (comptes, cron, métadonnées), puis capture et analyse de la mémoire vive.
On applique l'**ordre de volatilité** (RFC 3227) : collecter le plus volatile en premier, car tout est
perdu à l'extinction.

| SP | Sujet | Statut |
|---|---|---|
| [SP 15](sp15-donnees-volatiles-windows/README.md) | Données volatiles (Windows) — LogonSessions, netstat, tasklist | Terminée |
| [SP 16](sp16-donnees-volatiles-linux/README.md) | Données volatiles (Linux) — who/w, ps, ss, /proc, lsof | Terminée |
| [SP 17](sp17-donnees-non-volatiles-linux/README.md) | Données non-volatiles (Linux) — passwd/group, cron, stat/file/exiftool | Terminée |
| [SP 18](sp18-capture-ram/README.md) | Capture de la RAM — WinPmem (Windows), LiME (Linux, documenté) | Terminée |
| [SP 19](sp19-analyse-ram-volatility/README.md) | Analyse d'une capture RAM (Volatility3) — info, pslist, pstree, netscan | Terminée |
| [SP 20](sp20-extraction-fichiers-ram/README.md) | Extraction de fichiers depuis la RAM (PhotoRec) — file carving | Terminée |
| [SP 21](sp21-bulk-extractor/README.md) | Analyse de RAM avec bulk_extractor — features (mails, URLs, clés) | Terminée |
| [SP 22](sp22-donnees-navigateur/README.md) | Données de navigateur (Firefox) — places.sqlite via sqlite3 | Terminée |

**Bloc 3 terminé** (SP 15 à 22).

Chaque SP a son dossier `spNN-sujet/` avec `README.md` et `images/`.
