# SP 19 — Analyse d'une capture de RAM avec Volatility3

**Bloc 3 — Live Forensics** · Système d'analyse : Windows 10 (VM VMware)
**Outil :** **Volatility 3** (framework open source d'analyse mémoire)
**Image analysée :** `windows_ram.raw` — la capture réalisée en SP 18 (WinPmem)

---

## 1. Objectif

Analyser une image mémoire avec Volatility3 et en extraire les informations clés : système et date du
dump, processus, arborescence des processus, connexions réseau. Comprendre l'utilité de Volatility et
définir une **méthodologie d'analyse** d'une image RAM.

> **Note sur les ressources :** le TP fournit une image piégée `Windows_RAM.mem` sur le *share* de l'école,
> non accessible ici. L'analyse est donc menée sur **notre propre capture** (SP 18), ce qui permet de
> dérouler toute la méthodologie. L'image étant saine, la partie « identifier le processus malveillant »
> est traitée au niveau **méthode** (ce qu'on rechercherait), à reproduire ultérieurement sur un
> échantillon infecté public.

## 2. Notion : comment fonctionne Volatility

Une image RAM est une suite d'octets bruts. Volatility la « reconstruit » en objets du système
d'exploitation en s'appuyant sur les **structures du noyau** (listes de processus `EPROCESS`, tables
réseau…) et sur des **symboles** (ISF) correspondant au build exact de l'OS, téléchargés automatiquement au
premier lancement. Chaque **plugin** répond à une question précise (`windows.info`, `windows.pslist`,
`windows.netscan`…).

## 3. Installation

```powershell
winget install -e --id Python.Python.3.12   # Python absent de la VM
pip install volatility3
```

Volatility3 2.28.2 installé via pip (Python 3.12.10).

## 4. Méthodologie et résultats

### 4.1 Identification du système — `windows.info`

```powershell
vol -f windows_ram.raw windows.info
```

- **OS** : Windows 10 64 bits, build **19041** (`Major/Minor 15.19041`), 1 processeur.
- **Date/heure du dump** : `SystemTime 2026-12-09 23:28:28 UTC` → cohérent avec l'heure de capture WinPmem
  (23:28:27), ce qui **valide que l'image correspond au bon instant**.
- `Kernel Base` (`0xf80649e00000`) et `DTB` (`0x1aa000`) : les points d'ancrage que Volatility utilise
  pour dérouler le reste de l'analyse.

![windows.info](images/01-windows-info.png)

> **Toujours commencer par `windows.info`** : sans le bon profil/symboles, aucun autre plugin ne donne de
> résultat fiable.

### 4.2 Processus — `windows.pslist`

```powershell
vol -f windows_ram.raw windows.pslist
```

`pslist` parcourt la **liste chaînée officielle** des `EPROCESS` du noyau. On y retrouve les processus
attendus d'un Windows 10 : `svchost.exe`, `msedge.exe`, `copilotapp.exe`, `OneDrive.exe`, `powershell.exe`,
`RuntimeBroker.exe`, etc.

Détail notable : **`winpmem.exe` (PID 4432)** apparaît dans la liste. L'outil de capture s'est
**photographié lui-même** dans l'image qu'il produisait → illustration directe de l'**effet observateur**
évoqué en SP 18 (l'acquisition modifie la mémoire). Son parent est `powershell.exe` (PID 9836), la console
depuis laquelle la capture a été lancée.

![windows.pslist](images/02-pslist.png)

### 4.3 Arborescence — `windows.pstree`

```powershell
vol -f windows_ram.raw windows.pstree
```

`pstree` affiche la **filiation parent → enfant** (indentation par `*`), avec le **chemin complet** de
chaque exécutable. Toutes les filiations observées sont cohérentes :

- les `copilotapp.exe` partent de `C:\Program Files (x86)\Microsoft\Copilot\…` ;
- `OneDrive.exe` de `C:\Users\analyste\AppData\Local\Microsoft\OneDrive\…` ;
- `CodeMeterCC.exe`, `SecurityHealthSystray.exe`, `fontdrvhost.exe`, `dwm.exe` depuis `System32` ou leurs
  dossiers d'installation légitimes.

![windows.pstree](images/03-pstree.png)

> **Recherche d'anomalie :** un vrai `svchost.exe` doit être enfant de `services.exe` et résider dans
> `C:\Windows\System32`. Un `svchost.exe` lancé depuis `C:\Users\…\Temp`, ou enfant d'un process
> bureautique (Word → cmd.exe), ou un nom détourné (`scvhost.exe`) trahirait un malware.

### 4.4 Connexions réseau — `windows.netscan`

```powershell
vol -f windows_ram.raw windows.netscan
```

`netscan` **scanne toute la mémoire** à la recherche d'objets de connexion (même fermés), là où un
`netstat` sur système vivant n'aurait vu que l'instantané courant. Résultats :

- Toutes les connexions **ESTABLISHED** sont en **`:443` (HTTPS)** vers des IP Microsoft/CDN
  (`23.37.198.49`, `150.171.27.x`, `204.79.197.222`…), rattachées à `msedge.exe`, `svchost.exe`,
  `copilotapp.exe`, `OneDrive.exe`, `SearchApp.exe` → navigation et télémétrie **normales**.
- `svchost.exe` en **LISTENING :7680** = Delivery Optimization (mises à jour Windows).
- `CodeMeter` en loopback (`::1`), légitime.
- **Aucun port exotique, aucune IP hors plages connues, aucun process inconnu.**

![windows.netscan](images/04-netscan.png)

> **Connexion suspecte :** on chercherait une session **ESTABLISHED** vers une IP externe inconnue sur un
> **port non standard** (4444, 8080, 1337…) rattachée à un process douteux (C2). La question « la connexion
> a-t-elle abouti ? » se lit dans l'**état** : `ESTABLISHED` = aboutie ; `SYN_SENT`/`FIN_WAIT` = tentative
> ou fermeture.

## 5. Analyse

- L'image est **saine** : système identifié, processus légitimes aux bons emplacements, filiations
  cohérentes, trafic réseau exclusivement HTTPS vers Microsoft. Résultat attendu pour une capture d'un
  poste personnel non compromis.
- La **méthodologie** est le vrai livrable de cette SP : `windows.info` (socle) → `windows.pslist` /
  `windows.pstree` (processus et filiation) → `windows.netscan` (réseau). Pour aller plus loin sur un cas
  infecté : `windows.cmdline` (lignes de commande), `windows.dlllist` / `windows.handles` (fichiers et DLL
  d'un process suspect), `windows.malfind` (code injecté), `windows.pstree` pour localiser le binaire.

## 6. Limites

- Image saine → impossible d'exercer concrètement la détection d'un processus malveillant ; la partie
  « malware » est documentée au niveau méthode, à rejouer sur un échantillon public infecté.
- Volatility dépend de la disponibilité des **symboles** du build exact (téléchargés en ligne) ; sur un
  build très récent ou exotique, le profil peut manquer.
- L'analyse hérite des limites de l'acquisition (SP 18) : *smearing*, cohérence non garantie.

## 7. Problèmes rencontrés

- Python absent de la VM Windows → installé via `winget` (`Python.Python.3.12`), puis `pip install
  volatility3`. Penser à rouvrir le terminal pour recharger le PATH.
- Ressource `Windows_RAM.mem` du *share* indisponible → analyse menée sur la capture personnelle (SP 18).

## 8. Conclusion

Volatility3 a permis de reconstruire, à partir d'une image RAM brute, le système, les processus, leur
arborescence et les connexions réseau. La méthodologie `info → pslist/pstree → netscan` constitue la base
de toute analyse mémoire. Les SP 20 (PhotoRec) et 21 (bulk_extractor) complèteront l'exploitation d'une
image RAM par d'autres approches.
