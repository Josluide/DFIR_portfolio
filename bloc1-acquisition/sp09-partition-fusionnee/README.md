# SP 9 — Récupérer une partition supprimée puis fusionnée

**Bloc :** 1 — Acquisition et récupération de données
**Environnement :** VM Windows 10 Pro 22H2 x64 (VMware), disque MBR de 60 Go
**Outils :** R-Studio Demo 9.5, EaseUS Data Recovery Wizard (version d'essai), Gestion des disques, PowerShell 5.1
**Date :** 7 décembre 2026

[← Retour au bloc 1](../README.md)

---

## 1. Objectif

Reproduire une technique anti-forensique : cacher des fichiers dans une partition, la supprimer, puis **fusionner** son espace avec une partition voisine. Retrouver ensuite la partition cachée et son contenu, et comparer R-Studio et EaseUS.

## 2. Notions

- **Fusion de partitions :** après la suppression de F:, l'extension de E: lui attribue l'espace libéré. La table de partitions ne décrit plus qu'une seule partition, et la zone de F: devient de l'espace libre **à l'intérieur** de E:.
- **Pourquoi c'est trompeur :** un enquêteur qui se fie à la table de partitions ou à l'explorateur ne voit plus aucune trace de F:. La suppression seule ne suffisait pas ([SP 8](../sp08-partition-supprimee/README.md)) : la fusion ajoute une couche de camouflage.
- **Pourquoi c'est récupérable :** étendre un volume NTFS ne formate pas l'espace ajouté. Le secteur de démarrage, la MFT et les fichiers de l'ancienne partition restent en place tant que E: n'écrit pas par-dessus.
- **ADS (*Alternate Data Stream*) :** flux de données secondaire attaché à un fichier NTFS, invisible dans l'explorateur. On l'a utilisé pour cacher un message dans `note.txt`.

## 3. Préparation

Dans l'espace libre de la partition étendue, création de deux lecteurs logiques NTFS : **E:** `ma_partition` (50 Mo) et **F:** `je_me_cache` (48 Mo).

![E: et F: créées](images/01-partitions-E-F.png)

Le fichier `ressources_complexes.zip` du TP n'étant pas disponible, F: a été remplie avec des fichiers équivalents, dont un ADS :

```powershell
$src = "C:\Users\analyste\Documents\SP3\TP_fichiers_varies"
Copy-Item $src\configuration_reseau.txt, $src\image_test_1.jpg E:\
mkdir F:\Text, F:\Image, F:\Audio, F:\ADS
Copy-Item $src\*.txt F:\Text
Copy-Item $src\*.png, $src\image_test_2.jpg F:\Image
Copy-Item $src\*.mp3 F:\Audio
Set-Content F:\ADS\note.txt "Rien a signaler."
Set-Content F:\ADS\note.txt -Stream secret "Rendez-vous lundi 22h, entrepot 4."
Get-Item F:\ADS\note.txt -Stream *
```

![Fichiers de F: et flux ADS](images/02-fichiers-ads.png)

`note.txt` contient deux flux : `:$DATA` (18 octets, le texte visible) et `secret` (36 octets, invisible dans l'explorateur). Les hash MD5 des 7 fichiers ont été enregistrés avant toute manipulation :

![Hash des fichiers originaux](images/03-hash-originaux.png)

## 4. Suppression et fusion

Gestion des disques : *Supprimer le volume* sur F:, puis *Étendre le volume* sur E: avec tout l'espace disponible.

![Une seule partition E: de 98 Mo](images/04-apres-fusion-diskmgmt.png)
![Contenu visible de E: après la fusion](images/05-apres-fusion-contenu-E.png)

Pour Windows, il n'existe plus qu'une E: de 98 Mo (86 Mo libres), qui ne contient que ses deux fichiers : `configuration_reseau.txt` et `image_test_1.jpg`. Aucune trace de `je_me_cache`.

## 5. Recherche avec R-Studio

Onglet *Périphériques* → E: → **Analyser** (paramètres par défaut). Analyse terminée en 612 ms.

![Résultat de l'analyse de E:](images/06-rstudio-scan.png)

| Partition reconnue | Étiquette | Début dans E: | Taille | État |
|---|---|---|---|---|
| Reconnu0 | `ma_partition` | 0 | 98 Mo | E: actuelle |
| **Reconnu1** | **`je_me_cache`** | **51 Mo** | **48 Mo** | Vert : structures NTFS intactes |

![Propriétés de la partition retrouvée](images/07-rstudio-proprietes.png)

R-Studio indique un décalage de **104 448 secteurs (51 Mo)** à l'intérieur de E:, soit exactement l'emplacement de F: avant la fusion. Il a retrouvé le secteur de démarrage, la MFT (et son miroir) et estime à 7 le nombre de fichiers, ce qui correspond aux 7 fichiers déposés.

![Arborescence de je_me_cache](images/08-rstudio-arborescence.png)

L'arborescence d'origine (`ADS`, `Audio`, `Image`, `Text`) est intacte. Les dossiers *Root* ont été cochés, puis *Récupérer les fichiers cochés* vers `SP9\recup_rstudio`.

## 6. Vérification par le hash et contrôle de l'ADS

```powershell
$orig = Import-Csv .\hash_originaux.csv
$orig | ForEach-Object {
  $nom = Split-Path $_.Path -Leaf
  $rec = Get-ChildItem .\recup_rstudio -Recurse -File -Filter $nom | Select-Object -First 1
  $h = if ($rec) { (Get-FileHash $rec.FullName -Algorithm MD5).Hash } else { "ABSENT" }
  [pscustomobject]@{ Fichier = $nom; Taille = $rec.Length; Identique = ($_.Hash -eq $h) }
} | Format-Table -AutoSize
Get-Content (Get-ChildItem .\recup_rstudio -Recurse -Filter note.txt | Select-Object -First 1).FullName -Stream secret
```

![Hash identiques et ADS récupéré](images/09-comparaison-hash-ads.png)

- **7 fichiers sur 7 ont un hash identique** à l'original.
- **Le flux ADS a été récupéré** : `Get-Content -Stream secret` affiche *« Rendez-vous lundi 22h, entrepot 4. »*
- R-Studio a aussi rempli un dossier **« Autres fichiers trouvés »** : des fichiers retrouvés par **signature** (file carving, voir [SP 5](../sp05-signatures/README.md)), classés par type et renommés (`008.txt`, `img_1920x1080…`), car le carving ne retrouve que le contenu, pas le nom.
- Le TP annonce que la démo ne récupère pas les gros fichiers. Ici, `journal_systeme.txt` (924 Ko) a été récupéré sans restriction avec la version 9.5.

## 7. Comparaison avec EaseUS Data Recovery Wizard

**Analyse des fichiers de E:** (*Hardware Disk → ma_partition (E:)*) :

![Scan de E: par EaseUS](images/10-easeus-scan-E.png)

- EaseUS affiche bien un dossier **`je_me_cache (NTFS)`** avec ses 7 fichiers : le contenu caché est **détecté**.
- Il retrouve aussi `Documents`, `Images`, `Multimedia` datés du 5 décembre : ce sont les fichiers de la **SP 8**. Le formatage rapide de la nouvelle E: ne les a pas effacés.
- Le dossier `ADS` est affiché avec une taille de **18 octets**, celle du flux visible seulement. Rien n'indique le flux `secret` de 36 octets.

**Recherche de partitions** (*Partition Recovery → Partition Missing*, disque 0) :

![Partition Recovery d'EaseUS](images/11-easeus-partition-recovery.png)

La recherche de partitions ne liste **pas** `je_me_cache`. Elle ne voit que l'emplacement de 99 Mo de `ma_partition` (LBA 124 504 001 à 124 706 815). Une partition imbriquée dans une autre lui échappe.

**Récupération :** impossible à tester, la version d'essai ne permet que l'aperçu (voir SP 8).

| Critère | R-Studio Demo | EaseUS (essai) |
|---|---|---|
| Partition cachée identifiée comme partition | Oui (Reconnu1, décalage, taille, MFT) | Non (*Partition Recovery*) |
| Fichiers de la partition cachée listés | Oui, avec l'arborescence | Oui, dans le scan de E: |
| Fichiers récupérés et vérifiés par hash | 7 / 7 | Non testable (aperçu seulement) |
| Flux ADS | Récupéré | Non signalé |
| Traces d'une utilisation précédente (SP 8) | Non recherché | Affichées |

**Réponse à la question du TP :** EaseUS retrouve les fichiers, mais pas la **partition** en tant que telle ni le flux ADS. R-Studio est plus complet : il montre qu'une partition a existé à cet endroit, donne sa position exacte et restitue tout, flux cachés compris. Pour un enquêteur, ces détails comptent : ils permettent d'expliquer *comment* les fichiers ont été cachés, pas seulement de les retrouver.

## 8. Analyse

- **La fusion trompe Windows, pas les outils d'analyse.** Elle ne fait que modifier la table de partitions et la taille de E:. Les structures NTFS de F: restent intactes dans l'espace libre de E:.
- **Chaque couche de dissimulation laisse une trace.** Partition supprimée, fusionnée, fichier dans un ADS : tout a été retrouvé, et la position de Reconnu1 (51 Mo dans une partition de 98 Mo) est en soi un indice de manipulation.
- **Le disque garde la mémoire de ses usages.** EaseUS a retrouvé les fichiers de la SP 8 : chaque formatage rapide superpose une nouvelle structure sans effacer l'ancienne.
- **Il faut croiser les outils.** Ils ne voient pas tous la même chose : l'un détecte la partition, l'autre l'historique. Le hash permet de valider le résultat quel que soit l'outil.

## 9. Limites

- La récupération est complète parce que E: n'a presque rien écrit après la fusion (2 petits fichiers). Si l'utilisateur remplit E:, les nouvelles données écrasent progressivement celles de `je_me_cache`.
- Les versions de démonstration limitent l'expérience : récupération impossible avec EaseUS, et limites de taille possibles avec R-Studio.
- Le contenu de `ressources_complexes.zip` n'étant pas accessible, des fichiers équivalents ont été utilisés.

## 10. Problèmes rencontrés

| Problème | Solution |
|---|---|
| Une ligne `je_me_cache` en RAW reste affichée dans la liste de la Gestion des disques | Reste d'une première tentative ; le schéma du disque n'en montre qu'une, l'affichage se corrige avec *Action → Actualiser* |
| R-Studio ouvert directement sur E: : seuls les 2 fichiers visibles apparaissent | Lancer d'abord **Analyser** depuis l'onglet *Périphériques* |
| Première récupération : 13 méta-fichiers NTFS au lieu des fichiers | *Méta-fichiers* était coché au lieu de *Root* ; récupération refaite |
| `ressources_complexes.zip` indisponible | Fichiers équivalents et ADS créés manuellement |

## 11. Conclusion

Supprimer une partition puis l'absorber dans une autre efface toute trace visible pour Windows, mais ne détruit pas les données. R-Studio a identifié la partition cachée `je_me_cache` à 51 Mo à l'intérieur de E:, a restauré ses 7 fichiers avec un hash identique, et a même restitué le message dissimulé dans un ADS. EaseUS a retrouvé les fichiers, mais pas la partition ni le flux caché. Cette technique anti-forensique ne résiste pas à un outil qui analyse les structures du système de fichiers plutôt que la table de partitions.
