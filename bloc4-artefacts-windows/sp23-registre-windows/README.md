# SP 23 — Le registre Windows : ruches, persistance et activité

**Bloc 4 — Artefacts Windows** · Système : Windows 10 (VM VMware, compte `analyste`)
**Outils :** `reg query`, PowerShell (CLI)

> Séquence d'extension (hors TP d'origine), construite pour approfondir les artefacts Windows,
> compétence centrale d'une enquête DFIR.

---

## 1. Objectif

Comprendre la structure du registre Windows et savoir en extraire, en ligne de commande, les **clés les
plus utiles à l'enquêteur** : persistance au démarrage, périphériques USB connectés, et programmes lancés
par l'utilisateur.

## 2. Notion : le registre et ses ruches

Le registre est une base hiérarchique qui stocke la configuration de Windows **et** une mine de traces
d'activité. Sur disque, il est réparti en **ruches** (*hives*) :

| Ruche | Fichier sur disque | Contenu |
|---|---|---|
| `HKLM\SYSTEM` | `C:\Windows\System32\config\SYSTEM` | matériel, services, USBSTOR |
| `HKLM\SOFTWARE` | `…\config\SOFTWARE` | logiciels installés, `Run` machine |
| `HKLM\SAM` | `…\config\SAM` | comptes locaux (hashs, cf. SP 10) |
| `HKU` / `HKCU` | `NTUSER.DAT` (dans chaque profil) | activité **par utilisateur** |

En analyse d'une **image disque**, ce sont ces fichiers qu'on extrait puis qu'on parse hors‑ligne. Ici, on
lit le **registre vivant** avec `reg query`.

## 3. Manipulations

### 3.1 Persistance — clés `Run`

```powershell
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
```

Résultat : `HKLM\…\Run` → `SecurityHealth`, `VMware User Process` ; `HKCU\…\Run` → `OneDrive`. Toutes
**légitimes**.

> **Lecture forensique :** les clés `Run` / `RunOnce` lancent un programme **à chaque ouverture de
> session**. C'est la **planque n°1** d'un malware pour survivre au redémarrage. On y traque une entrée
> pointant vers `\Temp\`, `\AppData\`, un script, ou un nom d'exécutable douteux.

### 3.2 Périphériques USB — `USBSTOR`

```powershell
reg query "HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR"
```

Résultat : **`ERROR: The system was unable to find the specified registry key`** → la clé n'existe pas,
donc **aucun périphérique USB de stockage n'a jamais été connecté** à cette VM. C'est un **résultat négatif
documentable**.

> **Pourquoi `USBSTOR` est précieux :** dès qu'une clé USB de stockage est branchée, Windows y enregistre
> sa **marque, son modèle et son numéro de série unique**. Dans une enquête de **fuite / exfiltration de
> données**, cela permet de relier un vol de fichiers à un **périphérique physique précis** (et parfois à
> son propriétaire) et de dater les connexions. C'est une pièce maîtresse des affaires d'exfiltration par
> support amovible.

![Run + USBSTOR](images/01-run-usbstor.png)

### 3.3 Programmes lancés — `UserAssist` (encodé ROT13)

`UserAssist` enregistre, pour chaque programme lancé **depuis l'explorateur (GUI)**, le **nombre
d'exécutions** et la **date de dernière exécution**. Particularité : les noms sont **encodés en ROT13**
(décalage de 13 lettres).

```powershell
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\UserAssist"
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{CEBFF5CD-ACE2-4F4F-9178-9926F41749EA}\Count"
```

Le GUID `{CEBFF5CD-…}` contient les **exécutables**. Les valeurs apparaissent encodées, p. ex.
`P:\Hfref\nanylfr\Qbjaybnqf\…` et `SGX_Vzntre`.

![UserAssist encodé (ROT13)](images/02-userassist-rot13.png)

**Décodage en clair, en PowerShell :**

```powershell
function Rot13($s){ -join ($s.ToCharArray() | ForEach-Object {
  $c=[int][char]$_
  if($c -ge 65 -and $c -le 90){[char](65+($c-65+13)%26)}
  elseif($c -ge 97 -and $c -le 122){[char](97+($c-97+13)%26)}
  else{[char]$c} }) }

$k="HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{CEBFF5CD-ACE2-4F4F-9178-9926F41749EA}\Count"
(Get-Item $k).GetValueNames() | ForEach-Object { Rot13 $_ } | Select-String "\.exe" | Select-Object -First 25
```

Résultat décodé — l'historique complet des outils lancés sur la VM :
`EaseUS Data Recovery Wizard\DRW.exe`, `Recuva\recuva64.exe`, `Exterro_FTK_Imager_(x64).exe`,
`FTK Imager.exe`, `RStudio\RStudio64.exe`, `python-3.12.10-amd64.exe`, `SnippingTool.exe`, `cmd.exe`,
`WindowsPowerShell\v1.0\powershell.exe`, `notepad.exe`, `mspaint.exe`…

![UserAssist décodé en clair](images/03-userassist-decode.png)

## 4. Analyse

- `UserAssist` a reconstitué **tout l'arsenal forensic** utilisé sur cette VM (EaseUS, Recuva, FTK Imager,
  R‑Studio, Python…), exactement cohérent avec les SP 1 à 19 réalisées. Pour chaque programme : **chemin
  complet, nombre d'exécutions, date de dernière exécution**.
- C'est l'intérêt majeur du registre en enquête : il **répond à “qui a lancé quoi, quand, combien de
  fois”**, même quand l'utilisateur pense avoir effacé ses traces (fichiers supprimés, historique vidé).
- Croisement typique : `UserAssist` (programme lancé) + `RecentDocs`/`ShellBags` (fichiers/dossiers
  ouverts) + `USBSTOR` (support branché) reconstruit un **scénario complet** d'activité.

## 5. Limites

- La lecture se fait ici sur le **registre vivant** ; en contexte réel on travaille sur les **ruches
  extraites d'une image** (`SYSTEM`, `SOFTWARE`, `NTUSER.DAT`) pour ne pas altérer la preuve, avec des
  outils dédiés (RegRipper, `reglookup`, Registry Explorer).
- `UserAssist` ne couvre que les lancements **GUI** (via l'explorateur) ; un programme lancé en ligne de
  commande n'y figure pas → à compléter par **Prefetch / AmCache** (SP suivante).
- Les horodatages dépendent de l'horloge système (cf. SP 15) et un attaquant privilégié peut modifier le
  registre.

## 6. Problèmes rencontrés

- `USBSTOR` absent (clé inexistante) : non pas une erreur, mais la preuve qu'aucun stockage USB n'a été
  connecté. Pour générer l'artefact, il faudrait brancher une clé USB via VMware (*Removable Devices*).

## 7. Conclusion

Le registre s'est révélé une source d'enquête de premier plan : les clés `Run` (persistance), `USBSTOR`
(supports USB) et surtout `UserAssist` (programmes GUI lancés, décodés du ROT13) reconstituent l'activité
d'un utilisateur. La SP suivante poursuit sur les artefacts d'**exécution de programmes** (Prefetch /
AmCache), qui couvrent aussi les lancements en ligne de commande.
