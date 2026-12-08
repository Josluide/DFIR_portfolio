# SP 12 — Introduction à la stéganographie

**Bloc :** 2 — Méthodes anti-forensiques
**Environnement :** VM Kali Linux (VMware)
**Outils :** steghide, ImageMagick, Ghostscript, `file`, `exiftool`, `strings`, `binwalk`, `dd`
**Date :** 8 décembre 2026

[← Retour au bloc 2](../README.md)

---

## 1. Objectif

Comprendre la stéganographie (cacher l'existence d'un message), la mettre en œuvre pour dissimuler puis retrouver un message, et apprendre à **détecter et extraire** des données cachées dans un fichier inconnu.

## 2. Notions

- **Stéganographie ≠ cryptographie.** Chiffrer rend un message illisible mais **visible** (on sait qu'il y a un secret). La stéganographie rend le message **invisible** : il est dissimulé dans un fichier anodin (image, audio, PDF), et rien ne trahit sa présence.
- **LSB (*Least Significant Bit*) :** technique la plus courante. On modifie le dernier bit de chaque octet de couleur d'une image. L'œil ne voit aucune différence, mais ces bits mis bout à bout forment le message. C'est la méthode d'OpenStego (outil du TP).
- **Formats :** le LSB pur exige un format **sans perte** (BMP, PNG). Réenregistrer en JPEG détruirait le message, car la compression modifie les bits. `steghide` contourne cela en cachant dans les coefficients de compression du JPEG.
- **Intérêt anti-forensique :** un attaquant peut exfiltrer des données cachées dans une photo anodine. L'enquêteur doit savoir repérer et extraire ce contenu avec `file`, `exiftool`, `strings`, `binwalk`.

Les ressources du TP (`steganography.zip`, `file_pdf.pdf`) n'étant pas disponibles, les fichiers ont été créés pour l'exercice.

## 3. Partie 1 — Cacher et retrouver un message (steghide)

```bash
convert -size 640x480 xc:skyblue -gravity center -annotate 0 "Photo de vacances" cover.jpg
echo "Rendez-vous lundi 22h, entrepot 4." > message.txt
steghide embed -cf cover.jpg -ef message.txt -p esigelec -sf secret.jpg
```

![Dissimulation du message](images/01-steghide-embed.png)

`cover.jpg` (sans secret) et `secret.jpg` (avec) ont une taille très proche (10 Ko vs 15 Ko) et une apparence identique : rien ne saute aux yeux.

```bash
file secret.jpg                       # "JPEG image data" — rien de suspect
strings secret.jpg | grep -i rendez   # aucun résultat : le message n'est pas en clair
steghide info secret.jpg -p esigelec  # confirme qu'un fichier est caché
steghide extract -sf secret.jpg -p esigelec -xf message_recupere.txt
```

![Extraction du message](images/02-steghide-extract.png)

Message retrouvé : `Rendez-vous lundi 22h, entrepot 4.`

**Observation importante :** `steghide info` indique `cryptage: rijndael-128, cbc`. steghide **chiffre** le message (AES-128) avant de le dissimuler. Il combine stéganographie et cryptographie : même en soupçonnant un fichier caché, sans le mot de passe on n'obtient qu'un bloc illisible.

## 4. Partie 2 — Analyser un fichier inconnu

Fabrication d'un fichier piégé : un PDF porteur (métadonnées : 3 auteurs, une date) avec une image PNG cachée à la fin, extension retirée.

```bash
ps2pdf p.ps porteur.pdf                                       # PDF valide (Ghostscript)
exiftool -overwrite_original -Author="Elon, Max, Felix" \
  -Creator="Labo DFIR" -CreateDate="2026:01:15 10:30:00" porteur.pdf
convert -size 500x200 xc:white -gravity center -annotate 0 "IMAGE CACHEE - CNIN" image_cachee.png
cat porteur.pdf image_cachee.png > unknown_file               # image collée après le PDF
```

Analyse, comme si l'on ignorait tout du fichier :

| Outil | Ce qu'il révèle |
|---|---|
| `file unknown_file` | **PDF document, version 1.4** — identifié par sa **signature** (`%PDF-1.4`), pas par l'extension absente |
| `exiftool` | Type réel, taille, dates ; sur le PDF propre : **Author = Elon, Max, Felix**, Creator, CreateDate |
| `strings` | Chaînes lisibles (structure du PDF) |
| `binwalk` | Repère une **image PNG 500×200 cachée** à l'intérieur du fichier |

![file, exiftool, binwalk](images/03-analyse-file-binwalk.png)
![Extraction de l'image par dd](images/04-binwalk-dd-extraction.png)
![Métadonnées : 3 auteurs et date](images/05-exiftool-metadata.png)

**Extraction de l'image cachée** (sans ouvrir le fichier d'origine) :
```bash
off=$(wc -c < porteur.pdf)                 # offset où finit le PDF
dd if=unknown_file of=image_extraite.png bs=1 skip=$off
file image_extraite.png                    # PNG image data, 500 x 200
```

Résultat : vraie extension (**PDF**), **3 auteurs** (Elon, Max, Felix), **date de création** (15 janvier 2026), et **image PNG extraite**.

## 5. Comparaison des outils

| Outil | Rôle | Force |
|---|---|---|
| `file` | Type réel par signature | Immédiat, dit la nature du fichier |
| `exiftool` | Métadonnées (auteurs, dates, logiciel) | Très riche sur images et documents |
| `strings` | Chaînes de caractères lisibles | Repère textes, URL, indices en clair |
| `binwalk` | Fichiers et signatures **embarqués** | Détecte le contenu caché (image, archive) |
| `xxd` / `dd` | Lecture / découpe d'octets bruts | Extraction précise à un offset donné |

Aucun outil ne suffit seul : `file` donne la nature, `binwalk` révèle l'embarqué, `exiftool` les métadonnées, `dd` extrait. On les combine.

## 6. Cas d'usage de la stéganographie

- **Légitimes :** filigrane invisible pour prouver la propriété d'une image, marquage de documents pour tracer une fuite.
- **Malveillants (anti-forensique) :** exfiltration de données dans une image anodine, communication discrète (ordres cachés), dissimulation de code malveillant dans un média.

## 7. Bref état de l'art

- **LSB** sur images sans perte (BMP, PNG) : simple, mais détectable par analyse statistique (stéganalyse).
- **Domaine fréquentiel** (coefficients DCT du JPEG, comme steghide) : plus discret, résiste à la compression.
- **Autres porteurs :** audio (WAV), vidéo, PDF, trafic réseau.
- **Détection (stéganalyse) :** tests statistiques (chi², analyses de distribution des LSB), outils dédiés (`stegdetect`, `zsteg`), et désormais réseaux de neurones.
- **Tendance :** usage croissant dans les campagnes de logiciels malveillants (charges cachées dans des images) et course permanente entre dissimulation et détection.

## 8. Analyse

- **La stéganographie cache l'existence, pas seulement le contenu.** C'est sa différence avec le chiffrement, et ce qui la rend redoutable : sans soupçon, on ne cherche même pas.
- **steghide ajoute une couche de chiffrement**, ce qui rend l'extraction impossible sans le mot de passe, même une fois le fichier détecté.
- **La détection repose sur les outils, pas sur l'œil.** Un fichier dont l'extension est retirée se trahit par sa signature (`file`) ; un contenu caché par `binwalk` et `exiftool`.
- **L'extension ne prouve rien** (rappel SP 5) : ici, un fichier sans extension est identifié comme PDF, et il contient en réalité une image.

## 9. Limites

- `strings` ne révèle que les données **non chiffrées** et lisibles ; il n'a rien montré pour le message steghide (chiffré) ni pour l'image binaire.
- Coller des données après la fin d'un PDF casse sa table `xref` : exiftool affiche « Invalid xref table » et ne lit plus les métadonnées sur le fichier concaténé (lecture faite sur le PDF porteur).
- La stéganalyse statistique, non couverte ici, est nécessaire pour détecter une dissimulation LSB bien faite.

## 10. Problèmes rencontrés

| Problème | Solution |
|---|---|
| PDF créé par ImageMagick : table `xref` invalide, exiftool refuse d'écrire les métadonnées | PDF recréé avec Ghostscript (`ps2pdf`), qui produit un `xref` valide |
| `binwalk -e` n'extrait que le flux compressé, pas l'image entière | Extraction à l'offset exact avec `dd` (fin du PDF = taille du porteur) |

## 11. Conclusion

La stéganographie dissimule l'existence même d'un message : un texte caché dans une image par steghide (et chiffré en AES-128) reste invisible à `file` et `strings`. À l'inverse, un fichier piégé se laisse analyser : `file` donne sa vraie nature par sa signature, `exiftool` ses métadonnées (3 auteurs, date), `binwalk` l'image cachée, et `dd` permet de l'extraire sans ouvrir l'original. La leçon forensique est double : savoir cacher aide à comprendre comment un attaquant opère, et la combinaison des bons outils permet de révéler ce qui était fait pour passer inaperçu.
