# Bloc 6 — Reverse engineering & analyse de processus

Comprendre un programme **sans son code source**, à partir du seul binaire : lire sa logique (**analyse statique**) et observer/modifier son exécution (**analyse dynamique**). Ce sont les compétences de base du **triage de malware** en investigation numérique.

> Extension hors TP. Exercices sur des binaires « crackme » compilés localement (sans danger), tout en CLI sous Kali.

| SP | Sujet | Statut | Date |
|---|---|---|---|
| [SP 27](sp27-crackme-statique/README.md) | Analyse statique (`file`, `strings`, `objdump`, radare2) | Terminé | 30 déc. 2026 |
| [SP 28](sp28-crackme-dynamique/README.md) | Analyse dynamique (`ltrace`, `gdb` — contournement) | Terminé | 30 déc. 2026 |

**État : terminé.** On a retrouvé le mot de passe d'un binaire par lecture de l'assembleur (statique), intercepté un secret via `ltrace`, et **contourné une vérification à l'exécution** avec `gdb` (patching du program counter). Les deux approches — statique et dynamique — sont couvertes et mises en perspective DFIR (forcer un échantillon à révéler son comportement, en environnement isolé).
