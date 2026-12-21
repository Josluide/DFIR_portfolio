# SP 24 — Preuve d'exécution : Prefetch (et AmCache)

**Bloc 4 — Artefacts Windows** · Système : Windows 10 (VM VMware, compte `analyste`)
**Outils :** PowerShell (CLI) ; parsers dédiés documentés (PECmd, `windowsprefetch`)

> Séquence d'extension (hors TP d'origine).

---

## 1. Objectif

Exploiter le **Prefetch** comme preuve d'**exécution de programmes** : savoir lister les programmes qui ont
tourné, dater leurs exécutions, et comprendre pourquoi cet artefact résiste à l'effacement. Situer aussi
l'**AmCache** comme source complémentaire.

## 2. Notion : qu'est-ce que le Prefetch

Pour accélérer les lancements, Windows crée dans `C:\Windows\Prefetch\` un fichier **`NOM-HASH.pf`** par
programme exécuté. Chaque `.pf` enregistre :

- le **nombre total d'exécutions** ;
- les **8 dernières dates d'exécution** ;
- la **liste des fichiers et dossiers** chargés dans les ~10 premières secondes du programme.

C'est donc une **preuve d'exécution** : le `.pf` atteste qu'un programme a *tourné*, pas seulement qu'il
était présent sur le disque.

## 3. Manipulations

### 3.1 Lister les programmes exécutés

```powershell
Get-ChildItem C:\Windows\Prefetch\*.pf | Sort-Object LastWriteTime -Descending |
  Select-Object Name, LastWriteTime -First 25
(Get-ChildItem C:\Windows\Prefetch\*.pf).Count
```

Résultat : **209** fichiers `.pf`. Le `LastWriteTime` de chaque fichier ≈ sa **dernière exécution**. En tête
(récent), des process système : `SVCHOST.EXE`, `MPCMDRUN.EXE` (Defender), `RUNTIMEBROKER.EXE`,
`SMARTSCREEN.EXE`…

![Liste du Prefetch (209 programmes)](images/01-prefetch-liste.png)

### 3.2 Retrouver l'exécution d'outils précis

```powershell
Get-ChildItem C:\Windows\Prefetch\*.pf |
  Where-Object { $_.Name -match "WINPMEM|BULK|PHOTOREC|PYTHON|VOL|TESTDISK|LOGONSESSIONS" } |
  Select-Object Name, LastWriteTime, @{N='Taille(Ko)';E={[int]($_.Length/1KB)}} |
  Sort-Object LastWriteTime
```

Résultat — la trace d'exécution de **tous les outils forensic utilisés dans le bloc 3** :

| Programme | Dernière exécution |
|---|---|
| `PYTHON-3.12.10-AMD64.EXE` | 10/12 00:45 (installation, SP 19) |
| `PYTHON.EXE` / `VOL.EXE` | 10/12 00:54 (Volatility, SP 19) |
| `PHOTOREC_WIN.EXE` | 10/12 14:06 (SP 20) |
| `BULK_EXTRACTOR64.EXE` | 10/12 14:18 (SP 21) |

Les horodatages **coïncident exactement** avec le déroulé des SP 18‑21 (le 10 décembre).

![Exécution des outils forensic](images/02-prefetch-outils.png)

## 4. Analyse

- Le Prefetch répond à la question d'enquête **« ce programme a‑t‑il été exécuté, quand, combien de
  fois ? »**. Ici il reconstitue la chronologie réelle de l'usage des outils (Volatility, PhotoRec,
  bulk_extractor), datée à la minute.
- **Résistance à l'effacement :** le `.pf` est créé **par le système**, dans un dossier protégé,
  **indépendamment de l'exécutable**. Même si un attaquant supprime son binaire après usage, le `.pf`
  subsiste et prouve l'exécution. C'est sa supériorité sur une simple recherche du fichier sur le disque.
- **Complémentarité avec `UserAssist` (SP 23) :** `UserAssist` ne voit que les lancements **GUI** (via
  l'explorateur) ; le Prefetch capture **aussi les lancements en ligne de commande** et les process
  système. On croise les deux pour une image complète.

### Pour aller plus loin — le contenu interne d'un `.pf`

Les `.pf` de Windows 10 sont **compressés** (format MAM). Le nombre d'exécutions, les 8 dates et la liste
des fichiers chargés se lisent avec un parser dédié, en CLI :

- **PECmd** (Eric Zimmerman) : `PECmd.exe -f "C:\Windows\Prefetch\BULK_EXTRACTOR64.EXE-5F17F383.pf"` →
  run count, 8 timestamps, volumes et fichiers référencés.
- **`windowsprefetch`** (Python) : `pip install windowsprefetch` puis parsing du `.pf`.

### L'AmCache — source complémentaire

`C:\Windows\AppCompat\Programs\Amcache.hve` est une **ruche de registre** qui enregistre, pour chaque
exécutable vu par le système, son **chemin, sa taille, son éditeur et surtout son hash SHA‑1** — y compris
des programmes exécutés **une seule fois**. Son analyse (via `AmcacheParser` ou après `reg load` d'une
copie) complète le Prefetch, notamment pour **identifier un binaire malveillant par son hash** même après
suppression.

## 5. Limites

- La lecture `.pf` complète (run count, timestamps internes) nécessite un **parser** ; le listing
  PowerShell ne donne que le nom et la date du fichier.
- Le Prefetch peut être **désactivé** (certaines configs SSD/serveur) ou **purgé** par un attaquant
  (`del C:\Windows\Prefetch\*`) — à vérifier via la clé
  `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management\PrefetchParameters`.
- Le `LastWriteTime` du fichier ≈ dernière exécution, mais seul le parsing interne donne les **8** dates et
  le **nombre** d'exécutions.
- Comme tout artefact, les horodatages dépendent de l'horloge système (cf. SP 15).

## 6. Problèmes rencontrés

- Aucun : le Prefetch était actif (209 entrées) et lisible en PowerShell administrateur.

## 7. Conclusion

Le Prefetch a fourni une **preuve d'exécution** datée pour chaque outil utilisé, résistante à la suppression
des binaires, et complémentaire de `UserAssist` (il couvre aussi la ligne de commande). Associé à l'AmCache
(hash SHA‑1 des exécutables), il forme le socle de l'analyse « quels programmes ont tourné » dans une
enquête Windows. La SP suivante passe aux **journaux d'événements** (connexions, créations de comptes,
effacement de logs).
