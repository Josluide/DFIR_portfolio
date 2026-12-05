# SP 6 — Convertir une image E01 en dd

**Bloc :** 1 — Acquisition et récupération de données
**Environnement :** VM Windows 10 Pro 22H2 x64 (VMware), fuseau UTC+01:00
**Outils :** FTK Imager 8.3.1.6, PowerShell 5.1 (`Get-FileHash`)
**Date :** 5 décembre 2026

[← Retour au bloc 1](../README.md)

---

## 1. Objectif

Créer une image d'une partition au format E01, la convertir au format brut (dd), comparer les deux images et comprendre les différences entre ces formats.

## 2. Notions

| | Raw / dd | E01 (Expert Witness Format, EnCase) |
|---|---|---|
| Contenu | Copie brute des secteurs, octet par octet | Les mêmes secteurs, dans un conteneur |
| Compression | Aucune : taille = taille du support | Oui (niveau 0 à 9) |
| Métadonnées du dossier | Non (rapport `.txt` séparé) | Intégrées : numéro d'affaire, examinateur, notes |
| Hash | Calculé à part | **Stocké dans l'image** |
| Contrôle d'intégrité interne | Non | Somme de contrôle (CRC) par bloc |
| Compatibilité | Universelle (montage direct sous Linux, tous les outils) | Outils forensiques (FTK, EnCase, Autopsy, `ewf-tools`) |

Convertir sert à passer d'un format à l'autre selon l'outil utilisé : par exemple, recevoir une preuve en E01 et devoir la monter sous Linux, qui lit directement le dd (SP 7).

## 3. Préparation de la partition

E: (99 Mo, vide depuis le formatage complet de la [SP 4](../sp04-formatage/README.md)) a reçu une arborescence de fichiers :

```powershell
mkdir E:\Documents, E:\Images, E:\Multimedia
$src = "C:\Users\analyste\Documents\SP3\TP_fichiers_varies"
Copy-Item $src\*.pdf, $src\*.txt E:\Documents
Copy-Item $src\*.jpg, $src\*.png E:\Images
Copy-Item $src\*.mp3, $src\*.mp4 E:\Multimedia
```

![Arborescence créée sur E:](images/01-preparation-E.png)

Espace libre : 21,5 Mo sur 99 Mo. La partition est remplie à environ 80 % (le TP demandait la moitié ; la vidéo de 65 Mo ne permettait pas mieux sans la retirer, ce qui ne change pas les observations).

## 4. Création de l'image E01

FTK Imager → *Create Disk Image* → *Logical Drive* `E:` → format **E01**, compression 6, sans fragmentation, vérification après création. Fiche : Case `SP6`, Evidence `E-E01`, Examiner Josluide.

![Vérification de l'image E01](images/02-verify-e01.png)

| Élément | Valeur |
|---|---|
| Secteurs | 202 752 |
| MD5 | `c7afc31e62d990e7124a73ec91f96c04` (Match) |
| SHA1 | `398e58432b23a43032dbbe25b4b22d2a8db432ff` (Match) |

Une ligne apparaît par rapport aux images dd des SP 3 et 4 : **Stored verification hash**. Le hash est enregistré dans le fichier E01 lui-même ; l'image porte sa propre preuve d'intégrité.

## 5. Conversion en dd

FTK Imager → *Create Disk Image* → **Image File** → `partition_e01_initialement.E01` → format **Raw (dd)** → `partition_e01_converti`, vérification après création.

![Vérification de l'image convertie](images/03-verify-dd-converti.png)

## 6. Comparaison des deux images

```powershell
Get-ChildItem | Select-Object Name, Length
Get-FileHash .\partition_e01_converti.001, .\partition_e01_initialement.E01 -Algorithm MD5
```

![Taille des deux images](images/04-tailles.png)
![Hash des fichiers d'image](images/05-hash-fichiers.png)

| | E01 | dd converti |
|---|---|---|
| Taille du fichier | 65 478 390 octets (62,4 Mo, **63 %**) | 103 809 024 octets (99 Mo, 100 %) |
| Hash du contenu (calculé par FTK sur les secteurs) | MD5 `c7afc31e…` · SHA1 `398e5843…` | MD5 `c7afc31e…` · SHA1 `398e5843…` |
| Hash du fichier image (`Get-FileHash`) | MD5 `FA9957408695ACD9004AAA6E5D57B520` | MD5 `C7AFC31E62D990E7124A73EC91F96C04` |

### Analyse

- **La conversion n'a rien altéré.** Le hash calculé sur les 202 752 secteurs est identique dans les deux formats. Le E01 n'est qu'un emballage autour des données : une fois déballées en dd, ce sont exactement les mêmes octets. C'est ce qui rend une conversion acceptable en investigation : elle se prouve par le hash.
- **Pour un dd, hash du fichier = hash de la preuve.** Le fichier `.001` ne contient que les secteurs, donc son hash est celui du contenu.
- **Pour un E01, ce n'est pas le cas.** Le fichier contient en plus la compression, les métadonnées et les sommes de contrôle : son hash (`FA99…`) ne correspond pas à celui de la preuve. Il faut toujours vérifier un E01 avec un outil qui lit son contenu (FTK, `ewfverify`), pas avec un simple calcul de hash sur le fichier.
- **La compression est modeste ici (63 %)**, car la partition contient surtout des fichiers déjà compressés (vidéo MP4, JPEG, MP3), qui ne se réduisent presque plus. Seuls l'espace libre (mis à zéro par le formatage complet) et les fichiers texte rapetissent. Sur un disque réel en grande partie vide, le gain serait bien plus important.

## 7. Différences entre E01 et dd

| Critère | Choisir dd | Choisir E01 |
|---|---|---|
| Stockage | Assez d'espace disponible | Gros disque, espace limité |
| Outils | Linux, montage direct, outils variés | Suites forensiques |
| Traçabilité | Rapport et hash à conserver à part | Tout est dans le fichier |
| Détection d'altération | Par recalcul du hash global | Hash global + contrôle bloc par bloc |

## 8. Problèmes rencontrés

| Problème | Solution |
|---|---|
| Première image créée en Raw (`.001`) au lieu d'E01 : la « conversion » produisait deux fichiers identiques de 99 Mo | Image refaite en cochant bien **E01** dans *Select Image Type* ; vérification de l'extension avant la conversion |
| Impossible de supprimer les images ratées (« fichier utilisé par un autre processus ») | FTK gardait les images ouvertes : *File → Remove All Evidence Items*, puis suppression |

## 9. Conclusion

Le format E01 et le format dd contiennent exactement les mêmes données : la conversion de l'un vers l'autre conserve le hash du contenu, ce qui prouve qu'elle n'altère pas la preuve. Le E01 est plus compact et plus sûr, car il intègre la compression, les informations du dossier et ses propres empreintes ; le dd est plus simple et universel. En pratique, on acquiert souvent en E01 et on convertit en dd lorsqu'un outil l'exige, en vérifiant systématiquement que le hash du contenu est inchangé.
