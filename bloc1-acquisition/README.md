# Bloc 1 — Acquisition et récupération de données

[← Retour au sommaire](../README.md)

Ce bloc couvre les bases de l'acquisition : ce que devient un fichier supprimé, comment prouver l'intégrité d'une donnée, comment créer une image de partition et comment identifier un fichier par sa signature.

| SP | Sujet | Outils | Statut |
|---|---|---|---|
| [SP 1](sp01-recuperation-fichiers/README.md) | Récupération de fichiers supprimés | EaseUS, Recuva | Terminée |
| [SP 2](sp02-calcul-hash/README.md) | Calcul de hash | PowerShell `Get-FileHash`, `sha256sum`, VirusTotal | Terminée |
| [SP 3](sp03-image-partition/README.md) | Image d'une partition | FTK Imager, PowerShell | Terminée |
| [SP 4](sp04-formatage/README.md) | Formatage rapide et formatage complet | PowerShell, FTK Imager | Terminée |
| [SP 5](sp05-signatures/README.md) | Signatures de fichiers | PowerShell, hexed.it | Terminée |
| [SP 6](sp06-e01-vers-dd/README.md) | Convertir une image E01 en dd | FTK Imager, PowerShell | Terminée |
| [SP 7](sp07-montage-linux/README.md) | Monter une image sur Linux | Kali Linux, `mount` | Terminée |
| [SP 8](sp08-partition-supprimee/README.md) | Récupérer une partition perdue ou supprimée | EaseUS, TestDisk, PowerShell | Terminée |
| [SP 9](sp09-partition-fusionnee/README.md) | Récupérer une partition supprimée puis fusionnée | R-Studio, EaseUS, PowerShell | Terminée |

## Fil conducteur

- En SP 1, deux fichiers (`image_gif.gif` et `image_png.png`) ont la même taille ; en SP 2, ils ont le même hash : c'est le même contenu. La SP 5 le confirme par la signature : `image_gif.gif` est un PNG (`89 50 4E 47`) sous une fausse extension.
- En SP 1, aucun outil ne retrouve les fichiers supprimés par Maj + Suppr. E: ayant été reformatée avant la SP 3, la question reste ouverte ; la SP 4 montre qu'après un formatage rapide, 299 999 lignes sur 300 000 d'un fichier témoin restent lisibles, et aucune après un formatage complet.
- En SP 8 puis SP 9, ni la suppression d'une partition ni sa fusion avec une autre n'effacent les données : EaseUS, TestDisk et R-Studio retrouvent les partitions par leur secteur de démarrage NTFS, et tous les fichiers sont récupérés avec un hash identique. En SP 9, EaseUS retrouve même les fichiers de la SP 8 sous la nouvelle E: formatée en rapide.
