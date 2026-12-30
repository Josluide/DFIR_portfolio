# DFIR Portfolio — Investigation numérique

Portfolio de travaux pratiques en investigation numérique (Digital Forensics & Incident Response), réalisés dans un laboratoire virtuel personnel.

**Auteur :** Josluide — Étudiant en Licence 3 Sécurité informatique (IFRI / UAC, Bénin)
**Objectif :** acquérir une méthode rigoureuse d'acquisition, d'analyse et de restitution de preuves numériques.

## Principes suivis

- On ne travaille jamais sur l'original : toujours sur une copie.
- L'intégrité est vérifiée par empreinte cryptographique (SHA-256).
- Chaque manipulation est datée et consignée (journal de bord, chaîne de traçabilité).
- Les conclusions s'appuient sur des faits observés et précisent leurs limites.
- Toutes les données manipulées sont des fichiers de test créés pour l'exercice. Aucune donnée personnelle réelle.

## Laboratoire

| Élément | Détail |
|---|---|
| Hyperviseur | VMware Workstation |
| VM d'analyse Windows | Windows 10 Pro 22H2 x64 — 4,3 Go RAM, 4 vCPU, disque 60 Go, réseau NAT, fuseau UTC+01:00 |
| VM Linux | Kali Linux (image VMware officielle) |

## Sommaire

| Bloc | Thème | Statut |
|---|---|---|
| [Bloc 1](bloc1-acquisition/README.md) | Acquisition et récupération de données (SP 1 à 9) | Terminé |
| [Bloc 2](bloc2-antiforensique/README.md) | Méthodes anti-forensiques (SP 10 à 14) | Terminé |
| [Bloc 3](bloc3-live-forensics/README.md) | Live forensics (volatiles, RAM, navigateur) (SP 15 à 22) | Terminé |
| [Bloc 4](bloc4-artefacts-windows/README.md) | Artefacts Windows (registre, exécution, logs) (SP 23 à 25) | Terminé |
| [Bloc 5](bloc5-enquete-autopsy/README.md) | Enquête complète avec Autopsy (SP 26) | Terminé |
| [Bloc 6](bloc6-reverse-processus/README.md) | Reverse engineering & analyse de processus (SP 27 à 28) | Terminé |

Les blocs 1 à 3 correspondent au TP de formation (22 séquences). Les blocs suivants sont une **extension**
pour approfondir les compétences d'investigation (artefacts Windows, logs, Autopsy, reverse engineering).

Avancement détaillé et méthode d'ajout : [SUIVI.md](SUIVI.md).

## Organisation du dépôt

```
bloc1-acquisition/
  README.md                     index du bloc
  sp01-recuperation-fichiers/
    README.md                   rapport de la SP
    images/                     captures d'écran
  sp02-calcul-hash/
  ...
```

Chaque séquence pratique (SP) a son propre dossier, avec son rapport et ses captures.

## Compétences mises en œuvre

Récupération de fichiers supprimés · Analyse de la corbeille Windows ($I / $R, SID) · Systèmes de fichiers NTFS · Partitionnement MBR · Calcul et comparaison de hash · Imagerie de partition · Analyse de partitions formatées · Recherche binaire en PowerShell · Analyse de signatures de fichiers
