# SP 5 — Analyse de signatures de fichiers

**Bloc :** 1 — Acquisition et récupération de données
**Environnement :** VM Windows 10 Pro 22H2 x64 (VMware)
**Outils :** PowerShell 5.1 (lecture des premiers octets, `Get-FileHash`), hexed.it (éditeur hexadécimal en ligne)
**Date :** 3 décembre 2026

[← Retour au bloc 1](../README.md)

---

## 1. Objectif

Comprendre la différence entre l'**extension** d'un fichier et son **type réel**, relever les signatures de différents formats, et observer ce qui se passe quand on modifie une extension.

## 2. Notions

- **Extension :** la fin du **nom** du fichier (`.pdf`, `.png`). Elle est stockée dans le système de fichiers (MFT), pas dans le fichier, et peut être changée librement. Windows s'en sert pour choisir le logiciel d'ouverture.
- **Signature (magic bytes) :** une suite d'octets fixe placée au **début du contenu** du fichier, définie par la spécification de chaque format. Elle indique le type réel du fichier.
- **Éditeur hexadécimal :** affiche chaque octet d'un fichier en hexadécimal (à gauche) et sous forme de caractère (à droite), avec sa position (offset).

## 3. Lecture des signatures

Les 16 premiers octets des fichiers de la [SP 1](../sp01-recuperation-fichiers/README.md) et de la [SP 3](../sp03-image-partition/README.md) ont été lus avec PowerShell. Le script lit seulement le début de chaque fichier, sans le charger entièrement :

```powershell
Get-ChildItem $HOME\Documents\sauvegarde\ressources, $HOME\Documents\SP3\TP_fichiers_varies -File |
  Where-Object Name -ne '$I30' | ForEach-Object {
    $fs = [IO.File]::OpenRead($_.FullName); $b = New-Object byte[] 16; $n = $fs.Read($b, 0, 16); $fs.Close()
    [pscustomobject]@{
      Fichier = $_.Name
      Hex     = ($b[0..($n-1)] | ForEach-Object { $_.ToString('X2') }) -join ' '
      ASCII   = -join ($b[0..($n-1)] | ForEach-Object { if ($_ -ge 32 -and $_ -lt 127) { [char]$_ } else { '.' } })
    }
  } | Format-Table -AutoSize
```

![Premiers octets de 16 fichiers](images/01-signatures-tous-fichiers.png)

Vérification avec l'éditeur hexadécimal en ligne hexed.it :

![faux_document.pdf ouvert dans hexed.it](images/03-hexed-it.png)

hexed.it confirme que `faux_document.pdf` (203 octets) commence par `7B 5C 72 74 66 31` (`{\rtf1`) à l'offset 0. Le contenu RTF étant du texte balisé, l'éditeur révèle aussi des **métadonnées** : `{\*\generator Riched20 10.0.19041}` indique que le document a été créé avec le moteur d'édition de WordPad sous Windows 10 (build 19041), et le texte du document (`bien ooh`) est lisible en clair. Un fichier renommé garde toutes ces traces.

## 4. Tableau extension / signature

| Extension | Fichiers testés | Signature (hex) | En caractères | Remarque |
|---|---|---|---|---|
| `.pdf` | `compte-rendu-…pdf`, `rapport_technique.pdf` | `25 50 44 46 2D` | `%PDF-` | Suivi du numéro de version (`1.4`, `1.3`) |
| `.rtf` | `fichier_rtf.rtf` | `7B 5C 72 74 66 31` | `{\rtf1` | Format texte balisé |
| `.png` | `image_png.png`, `schema_test.png` | `89 50 4E 47 0D 0A 1A 0A` | `.PNG....` | Puis le bloc `IHDR` (dimensions de l'image) |
| `.jpg` | `image_test_1/2/3.jpg` | `FF D8 FF E0` | `ÿØÿà` | Puis `JFIF` à l'offset 6 |
| `.mp3` | `audio_test.mp3` | `49 44 33` | `ID3` | En-tête des métadonnées (titre, artiste…) |
| `.mp4` | `video_test.mp4` | `66 74 79 70` **à l'offset 4** | `ftyp` (`ftypisom`) | Les 4 premiers octets (`00 00 00 1C`) donnent la taille du premier bloc |
| `.txt` | 4 fichiers | Aucune | Le texte lui-même | Voir section 5 |
| `.gif` | `image_gif.gif` | `89 50 4E 47` | `.PNG` | **Fausse extension** : c'est un PNG. Un vrai GIF commence par `47 49 46 38` (`GIF8`) |

**Le fichier `image_gif.gif` est un PNG renommé.** Cela confirme deux observations précédentes : même taille en SP 1, même hash que `image_png.png` en [SP 2](../sp02-calcul-hash/README.md). Les deux noms désignent le même contenu PNG.

## 5. Quelle est la signature des fichiers texte ?

**Un fichier texte n'a pas de signature.** Les quatre `.txt` commencent directement par leur contenu : `je vais bien et`, `# Configuration`, `Fichiers de test`, `2026-12-02 14:00`.

Un fichier texte brut n'a ni en-tête ni structure : chaque octet est un caractère. On le reconnaît seulement parce que tous ses octets correspondent à des caractères imprimables. Seule exception : un fichier en UTF-8 ou UTF-16 peut commencer par un **BOM** (*Byte Order Mark* : `EF BB BF` ou `FF FE`), qui indique l'encodage. Il est facultatif et absent ici.

Conséquence : un fichier texte est difficile à retrouver par file carving, car rien ne marque son début ni sa fin.

## 6. Modification des extensions

Les tests ont été faits sur des **copies**, jamais sur les originaux :

```powershell
Copy-Item $HOME\Documents\sauvegarde\ressources\fichier_rtf.rtf .\faux_document.pdf
Copy-Item $HOME\Documents\SP3\TP_fichiers_varies\image_test_1.jpg .\fausse_video.mp4
```

![Signatures et hash après changement d'extension](images/02-extensions-modifiees.png)

| Fichier | Signature | Type réel | SHA-256 | Identique à l'original |
|---|---|---|---|---|
| `faux_document.pdf` | `7B 5C 72 74 66 31` (`{\rtf1`) | RTF | `F00701F2…6E50` | Oui (`fichier_rtf.rtf`) |
| `fausse_video.mp4` | `FF D8 FF E0 … 4A 46` (JFIF) | JPEG | `D0B901E4…BFF7` | Oui (`image_test_1.jpg`) |

**Ouverture par double-clic (`Invoke-Item`) :** Windows a choisi le logiciel d'après l'extension (lecteur vidéo pour le `.mp4`, Edge pour le `.pdf`). Les deux ont **échoué**, car chacun cherche la signature de son format (`ftyp`, `%PDF`) et ne la trouve pas. Les fichiers ne sont pas abîmés : avec leur extension d'origine, ils s'ouvrent normalement.

## 7. Analyse

- **Changer l'extension ne change ni la signature ni le hash.** L'extension fait partie du nom, stocké dans la MFT ; le contenu ne change pas d'un octet. C'est le même principe qu'en SP 2 (`test.txt` renommé en `ok.txt`, même hash).
- **L'extension peut mentir, pas la signature.** C'est une technique de dissimulation simple : une image renommée en `.mp4` ou en `.dll` ne s'ouvre plus par double-clic et passe inaperçue dans une liste de fichiers.
- **En investigation**, les outils forensiques (Autopsy, FTK) comparent l'extension et la signature de chaque fichier et signalent les incohérences (*extension mismatch*). Les fichiers renommés sont ainsi détectés, et leur hash permet de les comparer à des bases de fichiers connus.
- **Le file carving repose sur les signatures :** c'est grâce à elles qu'on a compté les fichiers PNG, PDF et MP4 restés dans l'espace libre après le formatage rapide ([SP 4](../sp04-formatage/README.md)).

## 8. Limites

- Une signature se trouve en général à l'offset 0, mais pas toujours (MP4 : offset 4).
- Une signature peut être falsifiée elle aussi : en modifiant les premiers octets, on rend le fichier illisible pour son logiciel, mais on peut tromper un outil qui ne regarde que la signature.
- Une signature courte peut apparaître par hasard au milieu d'autres données (faux positifs observés en SP 4).
- Certains formats partagent la même signature : `.docx`, `.xlsx`, `.apk` et `.jar` sont tous des archives ZIP (`50 4B 03 04`, `PK`).

## 9. Problèmes rencontrés

| Problème | Solution |
|---|---|
| Les fichiers vidéo sont trop gros pour être chargés entièrement | Le script n'ouvre qu'un flux de lecture et lit les 16 premiers octets |
| Prédiction erronée avant le test (« la signature deviendra `%PDF` et le hash changera ») | Corrigée par l'observation : l'extension n'appartient pas au contenu |

## 10. Conclusion

L'extension est une simple convention de nommage, que Windows utilise pour choisir le logiciel d'ouverture et que n'importe qui peut modifier. Le type réel d'un fichier est donné par sa **signature**, inscrite dans son contenu. Renommer un fichier ne modifie ni sa signature ni son hash. Un enquêteur doit donc toujours identifier les fichiers par leur signature, et ne jamais se fier à leur extension. C'est ce qui a permis de démasquer `image_gif.gif`, un PNG sous une fausse extension.
