# SP 13 — Alternate Data Streams (ADS)

**Bloc :** 2 — Méthodes anti-forensiques
**Environnement :** VM Windows 10 Pro 22H2 x64 (VMware), système de fichiers NTFS
**Outils :** PowerShell 5.1
**Date :** 8 décembre 2026

[← Retour au bloc 2](../README.md)

---

## 1. Objectif

Comprendre les flux de données alternés (ADS) de NTFS : les créer, les détecter, mesurer le risque (cacher un exécutable) et savoir les supprimer.

## 2. Notions

- **Un fichier NTFS n'est pas une seule suite d'octets.** C'est un ensemble de **flux de données** (*data streams*). Le contenu « normal » est le flux par défaut, nommé `:$DATA`.
- **Flux alterné (ADS) :** on peut attacher à un fichier d'autres flux nommés (`fichier.txt:secret`). Ils sont **invisibles** dans l'Explorateur et leur taille **n'est pas comptée** dans la taille affichée du fichier.
- **Zone.Identifier :** ADS que Windows ajoute lui-même aux fichiers téléchargés (le « marquage web » qui déclenche l'avertissement « fichier provenant d'Internet »).
- **Intérêt anti-forensique :** un attaquant cache données ou exécutables dans un ADS d'un fichier anodin ; rien ne change en apparence.

Les ADS avaient déjà servi en [SP 9](../../bloc1-acquisition/sp09-partition-fusionnee/README.md) (message caché dans `note.txt:secret`).

## 3. Création et lecture d'un ADS

```powershell
mkdir $HOME\Desktop\ADS -Force; cd $HOME\Desktop\ADS
"Je suis un fichier facilement accessible." | Set-Content fichier.txt
Get-Item * -Stream *                          # un seul flux : :$DATA (43 octets)
"Secret ADS" | Set-Content fichier.txt -Stream ADS
Get-ChildItem                                 # fichier.txt affiche TOUJOURS 43 octets
Get-Item fichier.txt -Stream *                # 2 flux : :$DATA (43) et ADS (12)
Get-Content fichier.txt -Stream ADS           # "Secret ADS"
```

![Création de l'ADS](images/01-ads-creation.png)
![Lecture des flux](images/02-ads-lecture.png)

**Point clé :** après l'ajout du flux `ADS` de 12 octets, `Get-ChildItem` affiche toujours **43 octets** pour `fichier.txt`. Le fichier paraît inchangé ; seul `-Stream *` révèle le flux caché.

## 4. Détection et risque réel

**Détection récursive des ADS suspects** (on ignore `:$DATA` et `Zone.Identifier`) :
```powershell
Get-ChildItem -Recurse | ForEach-Object {
  Get-Item -Path $_.FullName -Stream * 2>$null |
    Where-Object { $_.Stream -ne ':$DATA' -and $_.Stream -ne 'Zone.Identifier' }
}
```

**Cacher un exécutable entier dans un fichier texte :**
```powershell
cmd /c "type C:\Windows\System32\notepad.exe > fichier.txt:note.exe"
Get-Item fichier.txt -Stream *     # flux note.exe : 200 704 octets
Get-ChildItem                       # fichier.txt : toujours 43 octets
```

![Détection et exécutable caché](images/03-detection-exe-cache.png)
![L'exécutable dans l'ADS](images/04-exe-dans-ads.png)

`notepad.exe` (200 704 octets) est entièrement logé dans un fichier texte de 43 octets. Un attaquant peut ensuite lancer cet exécutable (via `wmic process call create` ou `start`) sans qu'il apparaisse jamais dans l'Explorateur. D'où l'importance de la détection des ADS en investigation.

## 5. Suppression d'un ADS

```powershell
Remove-Item fichier.txt -Stream note.exe
Remove-Item fichier.txt -Stream ADS
Get-Item fichier.txt -Stream *     # il ne reste que :$DATA
Get-Content fichier.txt            # contenu normal intact
```

![Suppression des flux alternés](images/05-suppression-ads.png)

`Remove-Item -Stream` supprime un flux précis sans toucher au fichier. Autre méthode : **copier le fichier vers un système non-NTFS** (FAT, exFAT, clé USB classique) détruit tous les ADS, car eux seuls savent les stocker.

## 6. Analyse

- **Les ADS sont une cachette discrète, propre à NTFS.** Taille inchangée, invisibles dans l'Explorateur et `Get-ChildItem` par défaut : un fichier porteur ne se trahit pas.
- **Le risque va au-delà du texte caché :** un exécutable ou un script complet peut y résider et être lancé, une technique utilisée par des logiciels malveillants pour la persistance et l'évasion.
- **La détection est simple une fois qu'on sait regarder :** `Get-Item -Stream *` et un balayage récursif révèlent les flux anormaux. Les outils forensiques (Autopsy, FTK) listent aussi les ADS.
- **Lien avec les SP précédentes :** comme la stéganographie (SP 12), l'ADS cache l'existence de la donnée, mais ici sans rien ajouter à la taille visible du fichier.

## 7. Limites

- Les ADS n'existent que sur **NTFS** : ils disparaissent dès qu'on sort le fichier de ce système de fichiers (copie vers FAT/exFAT, envoi par mail, upload).
- La détection suppose qu'on pense à les chercher ; un fichier avec ADS passe inaperçu dans une liste classique.
- Exécuter un binaire depuis un ADS est de plus en plus restreint par les versions récentes de Windows et détecté par les antivirus, mais la technique reste documentée.

## 8. Conclusion

NTFS autorise plusieurs flux de données par fichier : le flux normal `:$DATA` et des flux alternés invisibles. On a caché un message, puis un exécutable entier de 200 Ko, dans un fichier texte qui affiche toujours 43 octets, avant de les détecter et de les supprimer. Les ADS sont une technique anti-forensique efficace par leur discrétion, mais faciles à révéler avec `Get-Item -Stream *` dès qu'on les connaît. Un enquêteur doit donc systématiquement vérifier les flux alternés sur un système NTFS.
