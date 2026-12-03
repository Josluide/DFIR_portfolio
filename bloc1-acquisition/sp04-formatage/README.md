# SP 4 — Analyser l'image d'une partition formatée

**Bloc :** 1 — Acquisition et récupération de données
**Environnement :** VM Windows 10 Pro 22H2 x64 (VMware), fuseau UTC+01:00
**Outils :** PowerShell 5.1 (`Format-Volume`, lecture binaire de l'image), FTK Imager 8.3.1.6
**Date :** 3 décembre 2026

[← Retour au bloc 1](../README.md)

---

## 1. Objectif

Comprendre ce qui reste réellement sur une partition après un **formatage rapide** et après un **formatage complet**, en comparant les images des deux partitions, et en déduire les cas d'usage de chaque formatage.

## 2. Notions

- **Partitionnement :** découper un disque en zones indépendantes (ici E:, 99 Mo, lecteur logique d'une partition étendue MBR, voir [SP 1](../sp01-recuperation-fichiers/README.md)).
- **Formatage :** écrire un système de fichiers neuf (NTFS) sur une partition.
  - **Rapide :** Windows écrit seulement les nouvelles structures NTFS (secteur de démarrage, MFT vide, `$Bitmap` qui déclare tout l'espace libre). Les données des fichiers ne sont **pas effacées**, elles sont seulement « oubliées ».
  - **Complet :** en plus, depuis Windows Vista, Windows **écrit des zéros sur tous les secteurs** et recherche les secteurs défectueux.
- **Image :** copie secteur par secteur de la partition, vérifiée par hash ([SP 3](../sp03-image-partition/README.md)).
- **Signature (magic bytes) et file carving :** les premiers octets d'un fichier identifient son format (`FF D8 FF` pour JPEG, `%PDF-` pour PDF…). Le carving retrouve des fichiers dans l'espace libre grâce à ces signatures, sans passer par le système de fichiers.

## 3. Méthode : un fichier témoin

Pour **mesurer** ce qui subsiste, un fichier témoin a été ajouté sur E:, en plus des 10 fichiers de la SP 3. Il contient 300 000 fois une phrase unique, facile à rechercher dans les images :

```powershell
$ligne = "CNIN-SP4-MARQUEUR : donnee utilisateur confidentielle`r`n"
[IO.File]::WriteAllText("E:\secret_sp4.txt", ($ligne * 300000))
Get-Volume -DriveLetter E
```

![E: remplie à 95 % avant le formatage](images/01-remplissage-95-pourcent.png)

Taille de E: : 103 804 928 octets ; espace libre : 4 947 968 octets. **La partition est remplie à 95 %** (le TP demande au moins 80 %).

## 4. Formatage rapide

```powershell
Format-Volume -DriveLetter E -FileSystem NTFS -NewFileSystemLabel "Ma partition"
Get-ChildItem E:\ -Force
```

Sans option, `Format-Volume` effectue un formatage rapide (13:37). E: apparaît vide : seul `System Volume Information` subsiste, avec 87,19 Mo libres.

![Formatage rapide : E: paraît vide](images/02-formatage-rapide.png)

L'image `partition_formatage_rapide.001` a ensuite été créée avec FTK Imager (Logical Drive E:, Raw (dd), fiche : Case `SP4`, Evidence `E-rapide`).

![Vérification de l'image du formatage rapide](images/03-verify-formatage-rapide.png)

| Élément | Valeur |
|---|---|
| Secteurs | 202 752 |
| MD5 | `578c75321cd9bf4a6a816c5b0ef08ddd` (Match) |
| SHA1 | `5665648f92cef23cde10d4cbcc43ba98f23bc902` (Match) |

### Ce que montre FTK Imager

![Image du formatage rapide dans FTK : tout est en espace non alloué](images/04-ftk-rapide-unallocated-indx.png)

- `[root]` ne contient plus que des fichiers système ; `[orphan]` est vide : **aucun fichier n'apparaît par son nom**.
- Tout l'ancien contenu est passé en **`[unallocated space]`** : deux blocs de 26,7 Mo et 68,9 Mo.
- Le premier bloc commence par la signature **`INDX`** : c'est un ancien enregistrement d'index de dossier (`$I30`) de l'ancien système de fichiers. Ce type d'enregistrement contient les noms des fichiers d'un dossier et peut révéler ce qui existait avant le formatage.

## 5. Formatage complet

```powershell
Format-Volume -DriveLetter E -FileSystem NTFS -NewFileSystemLabel "Ma partition" -Full
```

Formatage terminé vers 13:49, en quelques secondes seulement, car la partition ne fait que 99 Mo. Windows affiche **exactement le même résultat** qu'après le formatage rapide (87,19 Mo libres) : vu de l'extérieur, les deux formatages sont indiscernables.

![Formatage complet](images/05-formatage-complet.png)

Image `partition_formatage_complet.001` (Case `SP4`, Evidence `E-complet`) :

![Vérification de l'image du formatage complet](images/06-verify-formatage-complet.png)

| Élément | Valeur |
|---|---|
| Secteurs | 202 752 |
| MD5 | `78e688698878f684eecde9a09e8fbc6e` (Match) |
| SHA1 | `88ac625e0fee9a2642025e190f85ac0f2fa0b55f` (Match) |

## 6. Comparaison des deux images

FTK Imager n'a pas de fonction de recherche. Les deux images ont donc été analysées avec un script PowerShell qui les lit octet par octet (encodage Latin-1 : un octet = un caractère, ce qui permet de chercher des octets binaires) :

```powershell
function Analyse-Image($img) {
  $t = [Text.Encoding]::GetEncoding(28591).GetString([IO.File]::ReadAllBytes($img))
  [pscustomobject]@{
    Image         = Split-Path $img -Leaf
    OctetsNonNuls = ($t -replace "\x00", "").Length
    Marqueur      = [regex]::Matches($t, 'CNIN-SP4-MARQUEUR').Count
    NomFichier    = [regex]::Matches($t, "s\x00e\x00c\x00r\x00e\x00t\x00_\x00s\x00p\x004\x00").Count
    JPEG = [regex]::Matches($t, "\xFF\xD8\xFF").Count
    PNG  = [regex]::Matches($t, "\x89PNG").Count
    PDF  = [regex]::Matches($t, '%PDF-').Count
    MP4  = [regex]::Matches($t, 'ftyp').Count
  }
}
```

![Résultats de l'analyse des deux images](images/07-comparaison-deux-images.png)

| Mesure | Formatage rapide | Formatage complet |
|---|---|---|
| Octets non nuls (sur 103 809 024) | 87 867 680 (**84,6 %**) | 2 117 301 (**2,0 %**) |
| Phrase témoin (sur 300 000) | **299 999** | **0** |
| Nom `secret_sp4` (UTF-16) | 0 | 0 |
| Signatures JPEG `FF D8 FF` | 26 | 1 |
| PNG / PDF / MP4 | 1 / 1 / 1 | 0 / 0 / 0 |
| Hash de l'image | différents | |

### Analyse

**Formatage rapide : les données sont intactes.**
- 299 999 lignes sur 300 000 du fichier témoin sont retrouvées. La seule ligne perdue se trouvait probablement dans un cluster réutilisé par les nouvelles structures NTFS : c'est la seule zone qu'un formatage rapide écrase.
- 84,6 % de la partition contient encore des données, ce qui correspond au remplissage de 95 % moins les zones réécrites.
- Les signatures PNG, PDF et MP4 correspondent exactement aux fichiers de la SP 3 : ils sont récupérables par *file carving*.
- **Les noms, eux, sont perdus.** Le nom `secret_sp4` n'apparaît nulle part : sa fiche dans l'ancienne MFT a été remplacée par la nouvelle MFT, écrite au même endroit. On récupère donc le **contenu**, mais pas les noms ni les dates : c'est ce qui distingue le carving de la récupération par la MFT (SP 1).

**Formatage complet : les données ont disparu.**
- Plus aucune trace du fichier témoin ni des signatures de fichiers utilisateurs.
- Il ne reste que 2,0 % d'octets non nuls : ce sont les nouvelles structures NTFS (`$MFT`, `$LogFile`, `$UpCase`…), écrites après la mise à zéro.
- La signature JPEG restante est un **faux positif** : la suite `FF D8 FF` apparaît probablement dans la table `$UpCase` de NTFS, qui contient tous les caractères Unicode à la suite (…`D7 FF D8 FF`…). Ce n'est pas une image.

**Une signature n'est pas un fichier.** 26 signatures JPEG pour 3 images : les photos contiennent souvent une miniature (elle-même un JPEG), et dans 65 Mo de vidéo, la suite `FF D8 FF` peut apparaître par hasard. Tout résultat de carving doit être vérifié.

## 7. Réponses aux questions du TP

| Question | Formatage rapide | Formatage complet |
|---|---|---|
| La partition est-elle vide de tout contenu ? | **Non.** Elle paraît vide dans Windows, mais 84,6 % de ses octets contiennent encore des données | **Presque.** Seules subsistent les structures NTFS neuves (2 %) |
| Des fichiers utilisateurs sont-ils récupérables ? | **Oui**, par file carving (contenu des fichiers texte, PNG, PDF, MP4, JPEG), mais sans leurs noms ni leurs dates | **Non** |
| Des informations sont-elles récupérables ? | Oui : le texte du fichier témoin est lisible directement dans l'image, et des fragments d'anciens index (`INDX`) subsistent | Non |

**Différences entre les deux images :** même taille (202 752 secteurs), même arborescence dans FTK, hash différents. La différence est entièrement dans l'**espace non alloué** : rempli des anciennes données après le formatage rapide, rempli de zéros après le formatage complet.

## 8. Cas d'usage

| | Formatage rapide | Formatage complet |
|---|---|---|
| Durée | Une seconde, quelle que soit la taille | Proportionnelle à la taille (des heures pour 1 To) |
| Effet | Réinitialise le système de fichiers | Réinitialise et efface toutes les données |
| Contrôle des secteurs défectueux | Non | Oui |
| Utilisation adaptée | Réutiliser un disque **chez soi**, sur un support neuf ou de confiance | Avant de **donner, vendre ou recycler** un disque ; disque suspecté défectueux |

**En investigation :**
- Un suspect qui affirme avoir « tout formaté » n'a souvent fait qu'un formatage rapide : les données restent récupérables.
- Un formatage complet rend le carving inutile sur ce support. Il faut alors chercher les données **ailleurs** : sauvegardes, cloud, autres supports, artefacts sur l'ordinateur (fichiers récents, `.lnk`, historique).
- **Limite :** cette observation vaut pour un disque dur ou un disque virtuel. Sur un **SSD**, la commande TRIM fait effacer les blocs libérés par le contrôleur, même après un formatage rapide : les chances de récupération sont bien plus faibles.

## 9. Problèmes rencontrés

| Problème | Solution |
|---|---|
| FTK Imager n'a pas de fonction de recherche dans une image | Script PowerShell de recherche binaire (encodage Latin-1) |
| Bouton *Finish* grisé lors de la création de l'image | Le nom de l'image (*Image Filename*) n'était pas rempli |
| Nombre de signatures JPEG supérieur au nombre d'images | Expliqué : miniatures intégrées et coïncidences (faux positifs) |

## 10. Réflexion critique

- **Mesurer plutôt que constater.** Le fichier témoin permet de quantifier ce qui subsiste (299 999 / 300 000), au lieu de constater seulement que « des données restent ».
- **Limites du script :** il compte des signatures, mais ne reconstruit pas les fichiers. Pour les extraire réellement, un outil de carving (PhotoRec, Autopsy, Foremost) est nécessaire.
- **Disque virtuel :** la partition est un fichier sur le disque de l'hôte. Le comportement observé est celui d'un disque dur classique.

## 11. Conclusion

Après un formatage rapide, la partition paraît vide, mais **ses données restent presque entièrement présentes** : seuls les noms et l'organisation des fichiers sont perdus, et le contenu peut être retrouvé par file carving. Le formatage complet écrit des zéros sur toute la partition : il ne reste rien d'exploitable. Vu depuis Windows, les deux résultats sont identiques ; seule l'analyse de l'image permet de faire la différence.

**Notions utilisées :** partitionnement (MBR, partition étendue), formatage rapide et complet, système de fichiers NTFS (MFT, `$Bitmap`, index `$I30`, `$UpCase`), création d'image Raw et vérification par hash, espace non alloué, signatures de fichiers, file carving et faux positifs, encodages (Latin-1, UTF-16).
