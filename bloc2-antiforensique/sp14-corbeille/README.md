# SP 14 — La corbeille Windows

**Bloc :** 2 — Méthodes anti-forensiques
**Environnement :** VM Windows 10 Pro 22H2 x64 (VMware), NTFS
**Outils :** PowerShell 5.1 (`Format-Hex`, `.NET VisualBasic.FileIO`)
**Date :** 8 décembre 2026

[← Retour au bloc 2](../README.md)

---

## 1. Objectif

Comprendre comment Windows gère les fichiers mis à la corbeille, analyser les fichiers `$I` et `$R`, et voir comment cette mécanique sert aussi bien à la récupération forensique qu'à la dissimulation.

## 2. Notions

- **Supprimer vers la corbeille ≠ effacer.** Windows **déplace** le fichier dans un dossier caché et système, `C:\$Recycle.Bin\`, organisé en sous-dossiers par **SID** (identifiant unique de chaque utilisateur).
- **Deux fichiers par élément supprimé :**
  - **`$R…`** : les **données** du fichier (son contenu réel, intact), avec son extension d'origine.
  - **`$I…`** : les **métadonnées** — chemin d'origine, taille, date de suppression — de taille fixe.
- **Rôle du couple :** le `$I` permet à Windows d'afficher l'élément dans la corbeille et de le restaurer au bon endroit ; le `$R` conserve le contenu.
- **Intérêt forensique :** la corbeille révèle des fichiers « supprimés » avec leur **emplacement d'origine** et leur **date de suppression**.

## 3. Suppression vers la corbeille

```powershell
cd $HOME\Documents
"Ceci est un message secret." | Set-Content secret.txt
# suppression "classique" (vers la corbeille) en ligne de commande
Add-Type -AssemblyName Microsoft.VisualBasic
[Microsoft.VisualBasic.FileIO.FileSystem]::DeleteFile("$PWD\secret.txt",'OnlyErrorDialogs','SendToRecycleBin')
Test-Path secret.txt          # False : plus à son emplacement d'origine
```

![Suppression vers la corbeille](images/01-suppression-corbeille.png)

## 4. Localisation des fichiers $I et $R

```powershell
whoami /user                                   # SID : S-1-5-21-...-1001
Get-ChildItem 'C:\$Recycle.Bin' -Force         # un dossier par SID
cd 'C:\$Recycle.Bin\S-1-5-21-2935242786-238466824-133856705-1001'
Get-ChildItem -Force
```

![Les fichiers $I et $R](images/02-fichiers-IR.png)

| Fichier | Taille | Rôle |
|---|---|---|
| `$RVMUCVO.txt` | 29 octets | Données (le message + fin de ligne) |
| `$IVMUCVO.txt` | 106 octets | Métadonnées (taille fixe) |

Les deux partagent le même suffixe (`VMUCVO`), ce qui les associe. La taille du `$R` (29 o) correspond au message ; celle du `$I` est fixe quel que soit le fichier.

## 5. Analyse des fichiers $R et $I

```powershell
Get-Content '$RVMUCVO.txt'          # "Ceci est un message secret."
Format-Hex '$IVMUCVO.txt'           # métadonnées en hexadécimal
```

![Contenu du $R et hexa du $I](images/03-analyse-I-R.png)

**Décodage de l'en-tête `$I` (format Windows 10) :**

| Offset | Octets | Signification |
|---|---|---|
| 0x00 | `02 00 00 00 00 00 00 00` | Version du format (2 = Windows 10) |
| 0x08 | `1D 00 00 00 …` | Taille d'origine du fichier (0x1D = **29 octets**) |
| 0x10 | `F0 60 50 04 21 87 DD 01` | **Date de suppression** (FILETIME) |
| 0x18 | `27 00 00 00` | Longueur du chemin (39 caractères) |
| 0x1C | `43 00 3A 00 5C 00 …` | **Chemin d'origine** en UTF-16 : `C:\Users\analyste\Documents\secret.txt` |

**Différence `$R` / `$I` :** le `$R` contient le fichier lui-même ; le `$I` ne contient aucune donnée du fichier, seulement les informations pour le gérer et le restaurer (où, quelle taille, quand supprimé).

## 6. Cacher un fichier dans la corbeille

En supprimant le `$I`, Windows perd le moyen d'afficher l'élément, mais les données du `$R` restent sur le disque.

```powershell
Remove-Item '$IVMUCVO.txt'
# -> la Corbeille (interface graphique) apparaît VIDE
# mais le contenu est toujours là :
Copy-Item '$RVMUCVO.txt' "$HOME\Desktop\fichier_recupere.txt"
Get-Content "$HOME\Desktop\fichier_recupere.txt"   # "Ceci est un message secret."
```

![Corbeille vide dans l'Explorateur](images/04-corbeille-vide.png)
![Données récupérées depuis le $R](images/05-recuperation-R.png)

La corbeille affiche « This folder is empty », et pourtant le message a été récupéré intact depuis le `$R`. Supprimer le `$I` masque le fichier sans détruire ses données.

## 7. Analyse

- **La corbeille conserve tout.** Contenu (`$R`), emplacement d'origine, taille et date de suppression (`$I`) : un enquêteur y reconstitue ce qui a été supprimé et quand.
- **Le SID relie le fichier à un utilisateur.** Chaque sous-dossier de `$Recycle.Bin` correspond à un compte, ce qui permet d'attribuer une suppression.
- **Dissimulation par suppression du `$I` :** le fichier disparaît de l'interface mais pas du disque. L'analyse directe des fichiers `$R` (sans passer par la corbeille graphique) la déjoue.
- **Lien avec les autres SP :** comme en SP 1, SP 8 et SP 9, « supprimé » ne veut pas dire « effacé » ; ici la trace est même doublée d'un historique (le `$I`).

## 8. Limites

- L'accès à `$Recycle.Bin` et aux dossiers d'autres SID nécessite des **droits administrateur**.
- Vider la corbeille supprime `$I` et `$R` ; les données ne sont alors récupérables que par carving dans l'espace non alloué (SP 1, SP 4).
- Le format exact du `$I` dépend de la version de Windows (champ version en tête).

## 9. Problèmes rencontrés

| Problème | Solution |
|---|---|
| `cd 'C:\$Recycle.Bin\<SID>'` : « Illegal characters in path » | Remplacer `<SID>` par le vrai SID donné par `whoami /user` |
| `$Recycle.Bin` interprété comme une variable PowerShell | Entourer le chemin de **guillemets simples** |

## 10. Conclusion

Mettre un fichier à la corbeille ne l'efface pas : Windows le déplace dans `C:\$Recycle.Bin\<SID>` sous la forme d'un fichier `$R` (les données) et d'un fichier `$I` (le chemin d'origine, la taille et la date de suppression). L'analyse de ces deux fichiers permet de récupérer un fichier supprimé et de retracer son historique. Supprimer le seul `$I` le fait disparaître de l'interface tout en laissant ses données intactes dans le `$R` : une dissimulation simple, que l'examen direct des fichiers `$R` révèle. La corbeille est donc à la fois une source de preuves et une cachette potentielle.
