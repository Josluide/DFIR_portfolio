# SP 3 — Créer et analyser l'image d'une partition

**Bloc :** 1 — Acquisition et récupération de données
**Environnement :** VM Windows 10 Pro 22H2 x64 (VMware), fuseau UTC+01:00
**Outils :** FTK Imager 8.3.1.6 (Exterro), PowerShell 5.1 (`Get-FileHash`, `Compare-Object`)
**Date :** 2 décembre 2026

[← Retour au bloc 1](../README.md)

---

## 1. Objectif

Comprendre ce que signifie « créer une image d'une partition », réaliser cette image au format brut (.dd) avec FTK Imager, en vérifier l'intégrité, puis l'explorer pour déterminer quels fichiers sont récupérables et comment les extraire.

## 2. Notion : copie de fichiers ou image ?

| | Copier-coller | Image de partition |
|---|---|---|
| Ce qui est copié | Les fichiers visibles | **Tous les secteurs** de la partition |
| Espace libre, slack space | Non | Oui |
| Fichiers système NTFS (`$MFT`, `$LogFile`…) | Non | Oui |
| Traces de fichiers supprimés | Non | Oui, tant qu'elles ne sont pas écrasées |
| Intégrité vérifiable | Fichier par fichier | Un hash pour toute la partition |

Le format **Raw (dd)** est une copie brute, secteur par secteur, sans compression ni métadonnées : il est lisible par tous les outils d'analyse. FTK Imager lui donne l'extension `.001`. L'alternative E01 compresse l'image et y intègre les hash et les informations du dossier.

## 3. Préparation de la partition

La partition E: « Ma partition » (99 Mo, NTFS) a été **reformatée à 15:20**, puis remplie avec le contenu de `TP_fichiers_varies.zip` :

```powershell
Expand-Archive C:\Users\analyste\Documents\TP_fichiers_varies.zip -DestinationPath E:\TP_fichiers_varies
Get-Volume -DriveLetter E
```

| Fichier | Taille |
|---|---|
| `audio_test.mp3` | 208,5 Ko |
| `configuration_reseau.txt` | 0,2 Ko |
| `image_test_1.jpg` | 92,2 Ko |
| `image_test_2.jpg` | 56,8 Ko |
| `image_test_3.jpg` | 50,3 Ko |
| `inventaire_tailles.txt` | 0,3 Ko |
| `journal_systeme.txt` | 902,3 Ko |
| `rapport_technique.pdf` | 31,4 Ko |
| `schema_test.png` | 9,7 Ko |
| `video_test.mp4` | 66 952,7 Ko |

Espace libre : 87,19 Mo après formatage (environ 12 Mo occupés par les structures NTFS), **20,46 Mo** après extraction. Les fichiers occupent donc environ 66,7 Mo.

## 4. Hash de référence

Avant l'acquisition, le SHA-256 de chaque fichier a été enregistré, pour pouvoir vérifier plus tard les fichiers extraits de l'image :

```powershell
Get-ChildItem E:\TP_fichiers_varies -Recurse -File | Get-FileHash -Algorithm SHA256 |
  Export-Csv C:\Users\analyste\Documents\SP3\hash_avant.csv -NoTypeInformation
```

![Hash SHA-256 de référence des 10 fichiers](images/02-hash-reference-avant-image.png)

## 5. Création de l'image avec FTK Imager

![FTK Imager 8.3.1.6](images/01-ftk-imager-8.3.1.6.png)

| Paramètre | Valeur |
|---|---|
| Source | Logical Drive `E:\ - [NTFS]` |
| Format | Raw (dd) |
| Case Number / Evidence Number / Examiner | `SP3` / `E01-partition` / Josluide |
| Destination | `C:\Users\analyste\Documents\SP3\partition_avec_contenu.001` (sur C:, jamais sur la partition analysée) |
| Fragmentation | 0 (un seul fichier) |
| Options | Vérification après création, listing des fichiers |

### Vérification de l'intégrité

![FTK : résultat de la vérification de l'image](images/03-ftk-verify-results.png)

| Élément | Valeur |
|---|---|
| Nombre de secteurs | 202 752 (× 512 octets = 103 809 024 octets = 99 Mo) |
| MD5 | `d031f2c9d6832197b037cb98078dae3e` (Match) |
| SHA1 (FTK) | `90a9be35a2bbed3fd735f3ff303778d508c18ebc` (Match) |
| SHA1 (PowerShell) | `90A9BE35A2BBED3FD735F3FF303778D508C18EBC` |
| Secteurs défectueux | Aucun |

![Contre-vérification du SHA1 avec PowerShell](images/04-sha1-powershell-image.png)

**Analyse :**
- FTK a relu l'image après sa création et retrouvé les mêmes empreintes que pendant la copie (*Match*). PowerShell, un outil indépendant, donne le même SHA1 : l'image est fidèle à la partition.
- L'image fait **99 Mo, la taille de toute la partition**, alors que les fichiers n'en occupent qu'environ 67 Mo. Elle contient aussi l'espace libre et les structures NTFS : c'est ce qui la distingue d'une simple copie.

## 6. Exploration de l'image

L'image a été ouverte avec *File → Add Evidence Item → Image File*.

![Racine de la partition dans FTK Imager](images/05-ftk-racine-image.png)

**Structure :** `partition_avec_contenu.001` → `Ma partition [NTFS]` → `[orphan]`, `[root]`, `[unallocated space]`.

**Fichiers système NTFS**, invisibles dans l'explorateur Windows :

| Fichier | Taille | Rôle |
|---|---|---|
| `$MFT` | 256 Ko | Table de toutes les fiches de fichiers (nom, dates, emplacement des données) |
| `$MFTMirr` | 4 Ko | Copie de secours des premières fiches de la MFT |
| `$LogFile` | 2 Mo | Journal des modifications du système de fichiers |
| `$Bitmap` | 4 Ko | Carte des clusters libres et occupés |
| `$Boot` | 8 Ko | Secteur de démarrage de la partition |
| `$BadClus` | — | Liste des clusters défectueux |
| `$UpCase`, `$AttrDef`, `$Secure`, `$Volume`, `$Extend` | | Tables de conversion, définitions d'attributs, droits, informations du volume |

![Fichiers de TP_fichiers_varies, aperçu et propriétés d'une image](images/06-ftk-fichiers-apercu-proprietes.png)

**Observations :**
- **Heures en UTC.** FTK affiche les dates en UTC : la création à 2:20:26 pm correspond au formatage et à l'extraction faits à 15:20 (UTC+01:00). Le fuseau doit toujours être précisé dans un rapport.
- **Date de modification antérieure à la date de création.** Pour les 10 fichiers, *Modified* (12:53 UTC) est plus ancien que *Created* (14:20 UTC). Ce n'est possible que si le fichier a été **copié ou extrait** : l'archive zip a conservé la date de modification d'origine, et Windows a fixé la date de création au moment de l'extraction.
- **Date d'accès modifiée par la simple lecture de l'original.** *Accessed* vaut 14:50:57 UTC, soit 15:50:57 en heure locale : c'est le moment du calcul des hash de référence, fait **directement sur E:**. Lire l'original a suffi à modifier ses métadonnées. C'est la raison pour laquelle on travaille sur une image, et sur un vrai support avec un bloqueur d'écriture.
- **Aperçu des fichiers.** FTK affiche le contenu (ici `image_test_1.jpg`, 2 400 × 1 600 pixels, « IMAGE DE TEST 1 - TP ») et ses propriétés. Pour cela, il en dépose une copie dans `AppData\Local\Temp` du poste d'analyse ; l'image elle-même n'est pas modifiée.
- **Aucun fichier supprimé visible.** `[orphan]` est vide et aucun fichier n'est marqué comme supprimé : le formatage de 15:20 a créé une MFT neuve, qui ne contient plus les fiches des fichiers de la SP 1. Leurs données peuvent subsister dans l'espace non alloué, mais sans nom ni fiche : les retrouver demanderait du *file carving* (SP 4).

## 7. Fichiers récupérables et extraction

**Réponse aux questions du TP :**
- **Des fichiers sont-ils récupérables ?** Oui : les 10 fichiers de `TP_fichiers_varies`, soit environ 66,7 Mo, plus les fichiers système NTFS. Aucun fichier supprimé n'est récupérable par FTK Imager, qui n'analyse que les fiches de la MFT et ne fait pas de carving.
- **Comment les extraire ?** Clic droit sur le dossier ou le fichier → *Export Files*, vers un dossier du poste d'analyse.

Le dossier a été exporté vers `C:\Users\analyste\Documents\SP3\`, puis comparé aux hash de référence :

```powershell
$avant = Import-Csv C:\Users\analyste\Documents\SP3\hash_avant.csv
$apres = Get-ChildItem C:\Users\analyste\Documents\SP3\TP_fichiers_varies -Recurse -File | Get-FileHash -Algorithm SHA256
$apres.Count
Compare-Object $avant.Hash $apres.Hash
```

![Comparaison des hash des fichiers extraits avec les hash de référence](images/07-compare-hash-export.png)

**Résultat :** 11 fichiers exportés, **aucune ligne `<=`** : aucun hash d'origine ne manque, donc les 10 fichiers extraits sont identiques aux originaux. La seule ligne `=>` (`FA38A75A…`) est le fichier **`$I30`**, l'index NTFS du dossier, que FTK a exporté avec le reste :

```powershell
$apres | Where-Object Hash -like 'FA38A75A*' | Select-Object Path
# C:\Users\analyste\Documents\SP3\TP_fichiers_varies\$I30
```

## 8. Problèmes rencontrés

| Problème | Solution |
|---|---|
| FTK Imager s'ouvre vide | Normal : il faut d'abord créer une image (*Create Disk Image*) ou en ouvrir une (*Add Evidence Item*) |
| Première comparaison : 15 fichiers au lieu de 10 | La commande portait sur tout le dossier `SP3` (image, rapport FTK, CSV…). Relancée sur le seul dossier exporté |
| Un fichier en trop après l'export | Identifié par son hash : `$I30`, index NTFS du dossier, exporté par FTK |
| Les fichiers supprimés de la SP 1 ne peuvent plus être vérifiés | E: a été reformatée avant la SP 3 : la question des fichiers supprimés par Maj + Suppr reste ouverte |

## 9. Réflexion critique

- **Ordre des opérations.** Les hash de référence ont été calculés sur E: **avant** l'acquisition, ce qui a modifié les dates d'accès des fichiers originaux. Dans une vraie enquête, on fait l'image en premier, et l'on calcule ensuite tous les hash à partir de l'image.
- **Image logique ou physique.** L'image porte sur le lecteur logique E: : elle ne contient pas la table des partitions du disque ni l'espace hors partition. Une image du disque physique complet aurait été nécessaire pour analyser aussi le partitionnement (MBR, partition étendue).
- **Raw ou E01.** Le format brut est universel mais occupe toute la taille de la partition et ne stocke pas les hash. Sur un vrai disque de plusieurs centaines de Go, le format E01 (compressé, avec hash et informations du dossier intégrés) serait préférable.
- **Limites de FTK Imager.** C'est un outil d'acquisition et de prévisualisation : il affiche les fichiers référencés dans la MFT, mais ne reconstruit pas les fichiers dont la fiche a disparu. Pour cela, il faut un outil de carving (PhotoRec, Autopsy).

## 10. Conclusion

Créer une image, c'est copier **tous les secteurs** d'une partition, y compris l'espace libre et les structures du système de fichiers. L'image de 99 Mo a été vérifiée par deux outils indépendants (FTK et PowerShell) et a permis d'extraire les 10 fichiers à l'identique. Son exploration montre aussi que les métadonnées racontent une histoire : des fichiers extraits d'une archive (modification antérieure à la création), et même la trace de la lecture de l'original par l'enquêteur (date d'accès). C'est pourquoi on ne travaille jamais sur l'original.
