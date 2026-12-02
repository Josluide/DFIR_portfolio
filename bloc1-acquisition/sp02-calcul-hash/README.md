# SP 2 — Calcul de hash

**Bloc :** 1 — Acquisition et récupération de données
**Environnement :** VM Windows 10 Pro 22H2 x64 (VMware), PowerShell 5.1 ; vérification croisée sous Linux (`sha256sum`)
**Outils :** `Get-FileHash` (PowerShell), VirusTotal (recherche par hash)
**Date :** 2 décembre 2026

[← Retour au bloc 1](../README.md)

---

## 1. Objectif

Vérifier que les fichiers récupérés en [SP 1](../sp01-recuperation-fichiers/README.md) sont strictement identiques aux originaux, observer le comportement d'une empreinte cryptographique face à un renommage et à une modification, et vérifier la réputation d'un fichier sans le divulguer.

## 2. Comparaison des originaux et des fichiers récupérés

```powershell
Get-FileHash $HOME\Documents\sauvegarde\ressources\* -Algorithm SHA256
Get-FileHash $HOME\Documents\recuperes\* -Algorithm SHA256
```

![Comparaison des SHA-256 des originaux et des fichiers récupérés](images/01-comparaison-hash-originaux-recuperes.png)

| Fichier | SHA-256 (original et récupéré) | Identique |
|---|---|---|
| `compte-rendu-…pdf` | `7725EE65D78C870FDD4802977788043DA051F2832DEEA856770FF0365CF46231` | Oui |
| `fichier_rtf.rtf` | `F00701F2986E35694BACF1E0E6805F8A379F3D2ABAD77005C1AB88C876246E50` | Oui |
| `fichier_txt.txt` | `19579E4A05BE07110C6C14CDEFA5ACB7B3161AE2C3540483DA27BBBFFEC5BF77` | Oui |
| `image_gif.gif` | `C7BFFCE0B5AF6E20B1CD5955F2566F1B2777E053BEC4BB754930015B357CD6AB` | Oui |
| `image_png.png` | `C7BFFCE0B5AF6E20B1CD5955F2566F1B2777E053BEC4BB754930015B357CD6AB` | Oui |

Le fichier `$IQZHXIH` (métadonnées de corbeille, récupéré en plus) a pour SHA-256 `FD71E2562245C37A174BA322017AE14BC3C21639DDF3BE52150E0B127FDECCBB`. Il n'a pas d'original : Windows l'a créé au moment de la suppression.

**Analyse :**
- **La récupération est intègre.** Les cinq fichiers récupérés ont exactement la même empreinte que leurs originaux : leur contenu est identique, octet pour octet. La taille identique observée en SP 1 ne suffisait pas à le prouver ; le hash, si.
- **Deux « fichiers » sont en réalité le même.** `image_gif.gif` et `image_png.png` ont la **même empreinte** : c'est un seul contenu sous deux noms et deux extensions. Au moins l'un des deux porte une extension qui ne correspond pas à son format réel. L'hypothèse émise en SP 1 (même taille) est confirmée ; le format réel sera identifié par sa signature en SP 5.

Comparer les hash permet aussi, en enquête, de repérer des doublons et de reconnaître un fichier déjà connu, quel que soit son nom.

## 3. Influence du nom et du contenu sur le hash

Un fichier texte contenant les 4 caractères `CNIN` (4 octets) a été créé, renommé, puis modifié d'un seul caractère.

| Étape | Nom | Contenu | SHA-256 |
|---|---|---|---|
| 1. Création | `test.txt` | `CNIN` | `A107E45A370229A5FC89A87EF74D3EB5598D4E367584DBE71591087E510B3D9C` |
| 2. Renommage | `ok.txt` | `CNIN` | `A107E45A370229A5FC89A87EF74D3EB5598D4E367584DBE71591087E510B3D9C` |
| 3. Une lettre modifiée | `ok.txt` | `CNIn` | `9C5677BF1A28D04402DFE52A55963E9205C0167194B430D4CC56F8F71496BC1A` |

![Hash du fichier test.txt](images/02-hash-test-txt.png)
![Hash après renommage : inchangé](images/03-hash-apres-renommage.png)
![Hash après modification d'une lettre : entièrement différent](images/04-hash-apres-modification.png)

Les valeurs ont été vérifiées indépendamment sous Linux (`printf 'CNIN' | sha256sum`), avec le même résultat.

**Analyse :**
- **Renommer ne change pas le hash.** Le nom d'un fichier n'est pas stocké dans le fichier mais dans le système de fichiers (l'entrée de la MFT). Le hash ne porte que sur le contenu.
- **Changer un seul caractère change entièrement le hash.** Passer de `N` (0x4E) à `n` (0x6E) ne modifie qu'un bit, et pourtant les deux empreintes n'ont rien en commun : c'est l'*effet avalanche*.
- **En investigation**, un hash permet de reconnaître un fichier même renommé (image illicite connue, malware déguisé) et de détecter la moindre altération d'une preuve.

**Incident :** le premier fichier s'appelait en réalité `test.txt.txt` : le Bloc-notes avait ajouté l'extension et l'explorateur Windows masque les extensions par défaut. L'affichage des extensions a été activé sur la VM d'analyse. Ce comportement est exploité par les attaquants (`facture.pdf.exe` affiché `facture.pdf`).

## 4. Fichier EICAR et VirusTotal

Le fichier **EICAR** est un fichier de test standard et inoffensif : 68 caractères ASCII que tous les antivirus détectent volontairement, pour vérifier qu'ils fonctionnent. La protection en temps réel de Windows Defender a été désactivée temporairement, **uniquement dans la VM**, pour l'enregistrer, puis réactivée.

![Hash SHA-256 du fichier eicar.com](images/05-hash-eicar.png)

![Recherche du hash sur VirusTotal : 65 moteurs sur 67](images/06-virustotal-eicar.png)

| Élément | Valeur |
|---|---|
| Fichier | `eicar.com` (68 octets) |
| SHA-256 (VM) | `275A021BBFB6489E54D471899F7DB9D1663FC695EC2FE2A2C4538AABF651FD0F` |
| SHA-256 attendu (calculé sous Linux) | `275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f` |
| VirusTotal (recherche du hash) | **65 moteurs sur 67** le détectent |

**Analyse :**
- Les deux empreintes sont identiques : le fichier enregistré contient exactement la chaîne EICAR, sans octet ajouté par le navigateur.
- VirusTotal affiche un nom qui n'est pas le nôtre (`sss.png.py.exe.txt`) : c'est le nom choisi par un autre utilisateur lors d'une soumission. **VirusTotal identifie un fichier par son hash, pas par son nom.**
- Deux moteurs ne le détectent pas : aucun antivirus n'est infaillible. Inversement, un score de 0 ne prouve pas qu'un fichier est sain, seulement qu'aucun moteur ne le connaît.
- Les étiquettes affichées (« via-tor », « long-sleeps »…) viennent d'analyses automatiques et de soumissions de tiers : elles ne doivent pas être reprises sans vérification.

**Pourquoi rechercher le hash plutôt qu'envoyer le fichier ?** Rechercher un hash vérifie la réputation d'un fichier **sans le transmettre**. Un fichier envoyé sur VirusTotal devient consultable par d'autres utilisateurs de la plateforme : dans une vraie enquête, cela peut divulguer une pièce confidentielle et **alerter l'attaquant**, qui surveille parfois VirusTotal pour savoir si son malware a été repéré.

## 5. Problèmes rencontrés

| Problème | Solution |
|---|---|
| `Get-FileHash test.txt` : fichier introuvable | Le fichier s'appelait `test.txt.txt` (extensions masquées). Affichage des extensions activé |
| Windows Defender supprime le fichier EICAR au téléchargement | Protection en temps réel désactivée temporairement, uniquement dans la VM, puis réactivée |
| Le navigateur affiche le contenu d'EICAR au lieu de le télécharger | Enregistrement manuel (Ctrl + S) ; l'intégrité du fichier enregistré a été vérifiée par son hash |

## 6. Conclusion

Le hash est l'outil central de l'intégrité en investigation. Il a permis ici de prouver que la récupération de la SP 1 était fidèle octet pour octet, de démasquer deux fichiers identiques sous des noms différents, et de vérifier la réputation d'un fichier sans le divulguer. Il ne dépend que du contenu : un renommage ne le change pas, la moindre modification le change entièrement. Les valeurs ont été validées par deux systèmes différents (PowerShell sous Windows, `sha256sum` sous Linux).
