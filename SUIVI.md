# Suivi de l'avancement

*Mis à jour le 9 décembre 2026.*

| Bloc | SP | Statut | Date |
|---|---|---|---|
| 1 | SP 1 — Récupération de fichiers supprimés | Terminée | 1er déc. 2026 |
| 1 | SP 2 — Calcul de hash | Terminée | 2 déc. 2026 |
| 1 | SP 3 — Image de partition (FTK Imager) | Terminée | 2 déc. 2026 |
| 1 | SP 4 — Formatage rapide vs complet | Terminée | 3 déc. 2026 |
| 1 | SP 5 — Signatures de fichiers | Terminée | 3 déc. 2026 |
| 1 | SP 6 — Convertir une image E01 en dd | Terminée | 5 déc. 2026 |
| 1 | SP 7 — Monter une image sur Linux | Terminée | 5 déc. 2026 |
| 1 | SP 8 — Récupérer une partition perdue | Terminée | 5 déc. 2026 |
| 1 | SP 9 — Partition supprimée puis fusionnée | Terminée | 7 déc. 2026 |
| 2 | SP 10 — Récupérer les hash LM et NTLM d'un système | Terminée | 7 déc. 2026 |
| 2 | SP 11 — Casser le mot de passe de fichiers protégés | Terminée | 7 déc. 2026 |
| 2 | SP 12 — Introduction à la stéganographie | Terminée | 8 déc. 2026 |
| 2 | SP 13 — Alternate Data Streams | Terminée | 8 déc. 2026 |
| 2 | SP 14 — Corbeille Windows | Terminée | 8 déc. 2026 |
| 3 | SP 15 — Acquisition de données volatiles (Windows) | Terminée | 9 déc. 2026 |
| 3 | SP 16 — Acquisition de données volatiles (Linux) | Terminée | 9 déc. 2026 |
| 3 | SP 17 — Acquisition de données non-volatiles (Linux) | Terminée | 9 déc. 2026 |
| 3 | SP 18 — Capture de la RAM | Terminée | 9 déc. 2026 |
| 3 | SP 19 — Analyse d'une capture RAM Windows (Volatility) | Terminée | 9 déc. 2026 |
| 3 | SP 20 — Extraction de fichiers depuis la RAM (PhotoRec) | Terminée | 10 déc. 2026 |
| 3 | SP 21 — Analyse de RAM avec bulk_extractor | Terminée | 10 déc. 2026 |
| 3 | SP 22 — Analyse de données de navigateur (Firefox) | Terminée | 10 déc. 2026 |
| 4 | SP 23 — Registre Windows (Run, USBSTOR, UserAssist) | Terminée | 21 déc. 2026 |
| 4 | SP 24 — Preuve d'exécution (Prefetch / AmCache) | Terminée | 21 déc. 2026 |
| 4 | SP 25 — Journaux d'événements Windows | Terminée | 21 déc. 2026 |
| 5 | SP 26 — Enquête complète Autopsy (NIST Hacking Case) | Terminé | 25 déc. 2026 |
| 6 | SP 27 — Reverse : analyse statique (strings, objdump, radare2) | Terminée | 30 déc. 2026 |
| 6 | SP 28 — Reverse : analyse dynamique (ltrace, gdb) | Terminée | 30 déc. 2026 |

## Ajouter une SP

1. Créer un dossier `blocN-theme/spNN-sujet/` (numéro sur deux chiffres : `sp03`, `sp10`).
2. Y placer `README.md` (le rapport) et un dossier `images/` avec les captures nommées `01-description.png`, `02-…`.
3. Dans le rapport, insérer chaque capture avec `![légende](images/01-description.png)`.
4. Mettre à jour le tableau du `README.md` du bloc et le tableau ci-dessus.
5. Ne jamais supprimer ni renommer le dossier d'une autre SP.

## Structure d'un rapport

Objectif · Outils et environnement · Étapes · Analyse des résultats (pas seulement des captures) · Problèmes rencontrés · Réflexion critique et comparaison des outils · Conclusion.

## Envoyer une SP sur GitHub (ligne de commande)

```powershell
cd $HOME\Documents\DFIR_portfolio
git pull                                   # récupérer la dernière version d'abord
git add bloc1-acquisition SUIVI.md         # le nouveau dossier + les index modifiés
git commit -m "SP 3 : image de partition avec FTK Imager"
git push
```
