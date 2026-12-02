# SP 1 — Récupération de fichiers supprimés

**Bloc :** 1 — Acquisition et récupération de données
**Environnement :** VM Windows 10 Pro 22H2 x64 (VMware), compte local `analyste`, fuseau UTC+01:00
**Outils :** Gestion des disques (Windows), EaseUS Data Recovery Wizard (version d'essai), Recuva 1.55.133 (gratuit)
**Date :** 1er décembre 2026

[← Retour au bloc 1](../README.md)

---

## 1. Objectif

Observer ce que devient un fichier supprimé sous Windows (NTFS) et vérifier s'il peut être récupéré, avant puis après le vidage de la corbeille.

## 2. Préparation des données de test

Création, dans `Documents\ressources`, de cinq fichiers de types différents :

| Fichier | Type | Taille | Créé le (heure locale) |
|---|---|---|---|
| `compte-rendu-conseil-ministres-nov-2026.pdf` | PDF | 8,73 Mo | 01/12/2026 21:00 |
| `fichier_txt.txt` | Texte brut | 20 octets | 01/12/2026 21:01 |
| `image_png.png` | Image | 32,15 Ko | 01/12/2026 21:02 |
| `image_gif.gif` | Image | 32,15 Ko | 01/12/2026 21:03 |
| `fichier_rtf.rtf` | Texte enrichi (WordPad) | 203 octets | 01/12/2026 21:04 |

Une copie de référence a été placée dans `Documents\sauvegarde` pour comparer ensuite les fichiers récupérés aux originaux ([SP 2](../sp02-calcul-hash/README.md)).

**Fuseau horaire :** à l'installation, la VM était réglée par défaut sur UTC−08:00, soit neuf heures d'écart avec l'heure locale. Le fuseau a été corrigé (UTC+01:00) avant toute manipulation : un fuseau non vérifié fausse toute la chronologie d'une investigation.

## 3. Création d'une partition de test

Une partition **E: « Ma partition »** de 100 Mo (99 Mo utiles), formatée en **NTFS**, a été créée en réduisant le volume C: depuis la Gestion des disques.

![Gestion des disques : la partition E: apparaît comme lecteur logique dans une partition étendue](images/01-gestion-disques-partition-E.png)

| Partition | Taille | Type |
|---|---|---|
| System Reserved | 50 Mo | Principale |
| C: | 59,32 Go | Principale |
| Ma partition (E:) | 99 Mo | **Lecteur logique** dans une partition étendue |
| Récupération | 546 Mo | Principale |

**Observation :** E: a été créée comme **lecteur logique dans une partition étendue**, et non comme partition principale. Le disque utilise le schéma **MBR**, limité à quatre partitions principales ; trois existaient déjà. Windows a donc créé une partition étendue (un conteneur) pour y placer E:.

**Pourquoi une petite partition séparée ?** Elle joue le rôle d'un support isolé, comme une clé USB : aucune autre activité du système n'y écrit, donc les données supprimées ne risquent pas d'être écrasées, et l'analyse est rapide.

## 4. Déroulement et observations

| Étape | Action | Résultat observé |
|---|---|---|
| 1 | Copie de `ressources` dans E:, puis suppression simple (touche Suppr) | Le dossier disparaît de E: et passe dans la corbeille |
| 2 | Analyse de E: avec **EaseUS** (version d'essai) | 5 fichiers sur 5 détectés, statut « Lost », chances de récupération « High ». **Récupération bloquée** sans licence payante |
| 3 | Analyse de E: avec **Recuva** | **0 fichier trouvé** |
| 4 | Vidage de la corbeille, puis nouvelle analyse Recuva | **6 éléments** : les 5 fichiers + `$IQZHXIH` (1 Ko), dans `E:\$RECYCLE.BIN\S-1-5-21-2935242786-238466824-…\` |
| 5 | Récupération vers `Documents\recuperes` (sur C:) | Les 5 fichiers sont récupérés et **s'ouvrent correctement** |
| 6 | Nouvelle copie dans E:, suppression avec **Maj + Suppr**, analyse Recuva (rapide puis Deep Scan) | **0 fichier trouvé** dans les deux modes. Cause non déterminée : vérification prévue avec FTK Imager (SP 3) |

Les fichiers ont toujours été récupérés **vers C:**, jamais vers E: : écrire sur la partition analysée pourrait écraser les données que l'on cherche à récupérer.

![EaseUS détecte les 5 fichiers supprimés, encore présents dans la corbeille](images/02-easeus-5-fichiers-detectes.png)

![La version d'essai d'EaseUS exige une licence pour récupérer](images/03-easeus-licence-requise.png)

![Recuva : 0 fichier tant que les fichiers sont dans la corbeille](images/04-recuva-0-fichier-dans-corbeille.png)

![Recuva après vidage de la corbeille : 5 fichiers + le fichier de métadonnées $IQZHXIH, dans $RECYCLE.BIN](images/05-recuva-apres-vidage-corbeille.png)

![Fichiers récupérés dans Documents\recuperes](images/06-fichiers-recuperes.png)

![Recuva après une suppression par Maj + Suppr : aucun résultat](images/07-recuva-apres-maj-suppr.png)

## 5. Analyse des résultats

**1. Supprimer n'efface pas.** Une suppression simple ne fait que **déplacer** le fichier dans le dossier caché `$RECYCLE.BIN` de la partition. Pour le système de fichiers, le fichier existe toujours. C'est pourquoi Recuva, qui recherche les entrées marquées comme supprimées dans la MFT, ne trouve **rien** tant que les fichiers sont dans la corbeille (étape 3). EaseUS, lui, interprète le contenu de la corbeille et présente ces fichiers comme « perdus ».

**2. Vider la corbeille n'efface pas non plus les données.** Après le vidage, NTFS marque les entrées de la MFT et les clusters comme libres, mais **le contenu reste sur le disque** tant qu'il n'est pas écrasé. Recuva retrouve alors les fichiers avec leur nom et leurs dates, car leurs fiches dans la MFT sont encore présentes (étape 4). Ce n'est pas du *file carving*, qui reconstruit des fichiers sans nom à partir de leurs signatures.

**3. La corbeille révèle qui a supprimé, et quand.**
- Le dossier `S-1-5-21-…` est le **SID** du compte Windows qui a supprimé les fichiers (ici `analyste`). En enquête, il permet d'attribuer la suppression à un compte.
- **`$IQZHXIH`** est le fichier de métadonnées `$I` créé par Windows lors de la mise à la corbeille. Il contient le chemin d'origine et la **date de suppression**. Sa date (21 h 12) diffère de celle des fichiers (21 h 00 à 21 h 04) : c'est le moment de la suppression. Le suffixe `QZHXIH` est partagé avec le dossier `$RQZHXIH` qui contenait les données : c'est ce qui relie la fiche `$I` à son contenu `$R`.

**4. Cohérence des tailles.** Le PDF récupéré mesure 8 936 Ko, soit les 8,73 Mo de l'original. Une taille identique ne prouve pas un contenu identique : la vérification par hash est faite en [SP 2](../sp02-calcul-hash/README.md).

**5. Taille de cluster.** Recuva indique des clusters de 4 096 octets sur E:. `fichier_txt.txt` (20 octets) occupe donc un cluster entier, laissant 4 076 octets de *slack space*, une zone qui peut contenir des résidus d'anciennes données.

## 6. Problèmes rencontrés

| Problème | Solution |
|---|---|
| Les VM fournies par l'école sont sur un partage réseau interne inaccessible | Création d'une VM Windows 10 à partir de l'ISO officielle Microsoft (Media Creation Tool) |
| La VM ne démarrait pas sur l'ISO (« EFI Network… Time out ») | Passage du firmware de la VM de UEFI à BIOS |
| EaseUS (version d'essai) bloque la récupération | Utilisation de Recuva, gratuit. Aucune licence non officielle n'a été utilisée : un outil d'investigation doit être obtenu légalement |
| Recuva ne trouve aucun fichier alors qu'EaseUS en trouve 5 | Les fichiers étaient encore dans la corbeille, donc non supprimés au sens du système de fichiers |
| Après Maj + Suppr, Recuva ne trouve rien, même en Deep Scan | Non résolu avec Recuva. Un seul outil qui ne trouve rien ne prouve pas que les données ont disparu : l'analyse sera refaite sur une image de la partition avec FTK Imager |

## 7. Réflexion critique et comparaison des outils

| Critère | EaseUS (essai) | Recuva (gratuit) |
|---|---|---|
| Détection dans la corbeille | Oui | Non (fichiers pas encore « supprimés ») |
| Détection après vidage | Non testé | Oui, avec noms, dates et chemin `$RECYCLE.BIN` |
| Récupération | Bloquée sans licence | Oui |
| Affichage du fichier de métadonnées `$I` | Non observé | Oui |

**Limites :**
- Ces outils sont grand public, pas forensiques. Ils travaillent **directement sur la partition** et non sur une copie, contrairement à la règle d'or de l'investigation. Dans une vraie enquête, on créerait d'abord une image de la partition (SP 3) et on l'analyserait.
- Le scénario est favorable : partition de 100 Mo, aucune écriture après suppression, disque virtuel. Sur un disque réellement utilisé, ou sur un SSD avec TRIM, les chances de récupération seraient plus faibles.

## 8. Conclusion

Sous Windows, supprimer un fichier revient d'abord à le **déplacer** vers la corbeille, puis, après vidage, à **marquer** son espace comme libre. Les données restent physiquement présentes tant qu'elles ne sont pas écrasées, ce qui rend leur récupération possible. La corbeille fournit en outre des métadonnées utiles à l'enquêteur : le compte auteur de la suppression (SID) et la date de suppression (fichier `$I`).
