# SP 8 — Récupérer une partition supprimée

**Bloc :** 1 — Acquisition et récupération de données
**Environnement :** VM Windows 10 Pro 22H2 x64 (VMware), disque MBR de 60 Go
**Outils :** EaseUS Data Recovery Wizard (version d'essai), TestDisk 7.3, PowerShell 5.1 (`Get-FileHash`), Gestion des disques
**Date :** 5 décembre 2026

[← Retour au bloc 1](../README.md)

---

## 1. Objectif

Supprimer une partition contenant des fichiers, la retrouver, récupérer son contenu et vérifier par le hash que tous les fichiers sont intacts.

## 2. Notions

- **Table de partitions :** petite zone au début du disque (MBR ou GPT) qui indique où commence et où finit chaque partition. Sur un disque MBR, les partitions au-delà de quatre sont des **lecteurs logiques**, placés dans une **partition étendue** et décrits par une chaîne de petites tables (EBR).
- **Supprimer une partition** efface seulement sa description dans cette table. Les secteurs, le système de fichiers et les fichiers restent sur le disque jusqu'à ce qu'ils soient réécrits.
- **Secteur de démarrage NTFS :** premier secteur d'une partition NTFS, qui décrit le volume (taille, emplacement de la MFT). NTFS en garde une **copie au dernier secteur** de la partition. Les outils de récupération parcourent le disque à la recherche de ces secteurs pour reconstruire les partitions perdues.
- **LBA (*Logical Block Address*) :** numéro d'un secteur de 512 octets sur le disque.

## 3. Préparation

Formatage complet de E: (nommée `ma_partition`), puis copie des fichiers de test, dans une PowerShell lancée en administrateur :

```powershell
Format-Volume -DriveLetter E -FileSystem NTFS -NewFileSystemLabel ma_partition -Full -Force
mkdir E:\Documents, E:\Images, E:\Multimedia
$src = "C:\Users\analyste\Documents\SP3\TP_fichiers_varies"
Copy-Item $src\*.pdf, $src\*.txt E:\Documents
Copy-Item $src\*.jpg, $src\*.png E:\Images
Copy-Item $src\*.mp3, $src\*.mp4 E:\Multimedia
```

![Préparation de la partition](images/01-preparation-E.png)

Les hash MD5 des 10 fichiers ont été relevés **avant la suppression**, pour servir de référence (`Get-FileHash` remplace ici MD5 Calculator, il calcule la même empreinte) :

```powershell
Get-ChildItem E:\ -Recurse -File | Get-FileHash -Algorithm MD5 | Select-Object Hash, Path |
  Export-Csv C:\Users\analyste\Documents\SP8\hash_originaux.csv -NoTypeInformation
```

![Hash des fichiers originaux](images/02-hash-originaux.png)

## 4. Suppression de la partition

Gestion des disques (`diskmgmt.msc`) → clic droit sur E: → *Supprimer le volume*.

![Avertissement de Windows](images/03-avertissement-suppression.png)

Windows affiche : *« Deleting this volume will **erase all data** on it »*. La suite montre que c'est inexact : rien n'est effacé, seule l'entrée de la table disparaît.

![Emplacement de E: après suppression](images/04-espace-libre-diskmgmt.png)

L'emplacement apparaît en **vert, « Free space »**, et non en noir « Unallocated » : E: était un **lecteur logique** dans une partition étendue. Les 100 Mo sont libres pour Windows, mais leur contenu est intact.

## 5. Recherche avec EaseUS Data Recovery Wizard

La partition n'ayant plus de lettre, elle n'apparaît pas dans la liste des lecteurs de l'accueil. Elle se cherche avec *Partition Recovery → Partition Missing* sur le disque 0.

![Accueil d'EaseUS](images/05-easeus-accueil.png)
![Partition retrouvée par EaseUS](images/06-partition-retrouvee.png)

| Champ | Valeur |
|---|---|
| Système de fichiers / nom | NTFS, `ma_partition` |
| Taille / utilisé | 99 Mo / 74,54 Mo |
| LBA de début / de fin | 124 504 001 / 124 706 815 |
| Statut / récupérabilité | **Lost** / **Good** |

L'explorateur d'EaseUS affiche l'arborescence complète, avec les noms, tailles et dates d'origine des fichiers :

![Contenu de la partition perdue](images/07-contenu-partition.png)

**Limite rencontrée :** la version d'essai ne fait que le scan et l'aperçu. La restauration de la partition demande une licence payante.

![Version d'essai : aperçu seulement](images/08-easeus-trial-bloque.png)

## 6. Récupération avec TestDisk

TestDisk (gratuit, open source) a été utilisé pour extraire les fichiers. Choix de méthode : **copier les fichiers sans réécrire la table de partitions**, pour ne rien modifier sur le disque analysé.

Lancement depuis le dossier de destination, puis *Create → disque 60 GB → Intel → Analyse → Quick Search* :

![Partitions retrouvées par TestDisk](images/09-testdisk-partitions.png)

- La ligne `[ma_partition]` compte **202 752 secteurs**, exactement la taille de E: en [SP 6](../sp06-e01-vers-dd/README.md). Le **D** signifie *Deleted* : présente sur le disque, absente de la table.
- TestDisk a aussi signalé une partition de 64 Go « impossible à récupérer » : c'est la **copie du secteur de démarrage** à la fin de C:, interprétée comme le début d'une partition qui dépasserait le disque. Un faux positif écarté par l'outil.

Sélection de la partition → **P** (lister les fichiers) → **a** (tout sélectionner) → **C** (copier) :

![Copie des fichiers par TestDisk](images/10-testdisk-copie.png)

Résultat : **13 fichiers copiés, 0 échec** (les 10 fichiers de test et les 3 fichiers de `System Volume Information`). TestDisk a été quitté sans *Write* : la table de partitions n'a pas été modifiée.

## 7. Vérification par le hash

```powershell
$orig = Import-Csv .\hash_originaux.csv
$orig | ForEach-Object {
  $rel = $_.Path.Substring(3)
  $rec = Get-FileHash ".\recup\$rel" -Algorithm MD5 -ErrorAction SilentlyContinue
  [pscustomobject]@{ Fichier = $rel; Original = $_.Hash; Recupere = $rec.Hash; Identique = ($_.Hash -eq $rec.Hash) }
} | Format-Table -AutoSize
```

![Comparaison des hash](images/11-comparaison-hash.png)

**10 fichiers sur 10 ont un hash identique** à l'original, y compris la vidéo de 65 Mo. La récupération est complète et sans altération.

## 8. Analyse

- **Supprimer une partition ne supprime pas les données.** Malgré l'avertissement de Windows, seule la description de la partition a disparu. C'est le même principe qu'en SP 1 pour les fichiers et qu'en SP 4 pour le formatage rapide : Windows retire la référence, pas le contenu.
- **Un outil retrouve une partition grâce à sa structure.** EaseUS et TestDisk ont localisé le secteur de démarrage NTFS au même endroit et en ont déduit la taille exacte de la partition.
- **Deux outils, le même résultat.** EaseUS (commercial) et TestDisk (libre) concordent sur l'emplacement, la taille et le contenu. En investigation, confirmer un résultat avec un second outil le rend plus solide.
- **Récupérer sans écrire.** Restaurer la partition dans la table modifie le disque analysé ; copier les fichiers vers un autre emplacement ne le modifie pas. Sur une vraie preuve, on travaille de plus sur une **image** du disque, jamais sur l'original.

## 9. Limites

- La récupération est complète parce que rien n'a été écrit sur l'emplacement après la suppression. Une nouvelle partition **formatée en complet** au même endroit rendrait les données irrécupérables (voir SP 4).
- Les versions gratuites des outils commerciaux sont souvent limitées (aperçu seulement, quota de données).
- Sur un SSD, la commande TRIM peut effacer réellement les blocs libérés, ce qui empêche la récupération.

## 10. Problèmes rencontrés

| Problème | Solution |
|---|---|
| `Format-Volume` : *Access Denied* | PowerShell relancée en administrateur |
| La partition supprimée n'apparaît pas dans la liste des lecteurs d'EaseUS | Fonction *Partition Recovery → Partition Missing* sur le disque 0 |
| Premier essai : scan complet de C: lancé par erreur (212 000 fichiers sélectionnés) | Scan arrêté avant toute restauration, retour à *Partition Recovery* |
| Version d'essai d'EaseUS : aperçu seulement | Récupération des fichiers avec TestDisk |
| TestDisk : « 0 ok » à la première copie | Mauvaise ligne sélectionnée (partition de récupération Windows) ; sélection de `[ma_partition]` |

## 11. Conclusion

La partition `ma_partition` a été supprimée par la Gestion des disques, retrouvée par EaseUS et TestDisk grâce à son secteur de démarrage NTFS, puis son contenu a été extrait sans modifier le disque. Les 10 fichiers récupérés ont le même hash MD5 que les originaux. Supprimer une partition ne fait qu'effacer sa référence dans la table de partitions : tant que l'espace n'est pas réécrit, toutes les données restent récupérables, ce que l'avertissement de Windows laisse croire à tort.
