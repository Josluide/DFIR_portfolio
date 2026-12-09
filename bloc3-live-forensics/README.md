# Bloc 3 — Live Forensics

Acquisition et analyse des **données volatiles** d'un système allumé : heure, sessions de connexion,
connexions réseau, processus, puis capture et analyse de la mémoire vive. On applique l'**ordre de
volatilité** (RFC 3227) : collecter le plus volatile en premier, car tout est perdu à l'extinction.

| SP | Sujet | Statut |
|---|---|---|
| [SP 15](sp15-donnees-volatiles-windows/README.md) | Acquisition de données volatiles (Windows) — LogonSessions, netstat, tasklist | Terminée |
| [SP 16](sp16-donnees-volatiles-linux/README.md) | Acquisition de données volatiles (Linux) — who/w, ps, ss, /proc, lsof | Terminée |

Chaque SP a son dossier `spNN-sujet/` avec `README.md` et `images/`.
