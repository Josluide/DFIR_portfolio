# Bloc 4 — Artefacts Windows

Analyse des artefacts que Windows laisse sur un système : registre (ruches, persistance, activité),
exécution de programmes (Prefetch / AmCache), fichiers récents, journaux d'événements. Ces traces
permettent de reconstituer **qui a fait quoi, quand**, même après tentative d'effacement.

> **Bloc d'extension** (au‑delà des 22 SP du TP initial), construit pour approfondir les compétences
> d'investigation Windows attendues en DFIR.

| SP | Sujet | Statut |
|---|---|---|
| [SP 23](sp23-registre-windows/README.md) | Registre Windows — Run, USBSTOR, UserAssist (ROT13) | Terminée |
| [SP 24](sp24-prefetch/README.md) | Preuve d'exécution — Prefetch (et AmCache) | Terminée |
| [SP 25](sp25-journaux-evenements/README.md) | Journaux d'événements — 4720, 4625, 1102 (Get-WinEvent) | Terminée |

Artefacts possibles à ajouter : ShellBags, RecentDocs, fichiers LNK / JumpLists, SRUM.

Chaque SP a son dossier `spNN-sujet/` avec `README.md` et `images/`.
