# SP 20 — Extraction de fichiers depuis la RAM (PhotoRec)

**Bloc 3 — Live Forensics** · Système : Windows 10 (VM VMware)
**Outil :** **PhotoRec** (TestDisk 7.2, open source) · **Image :** `windows_ram.raw` (capture SP 18)

---

## 1. Objectif

Détourner PhotoRec, un outil de récupération de fichiers, pour **extraire des fichiers directement d'une
image mémoire** par *file carving*, et comprendre les **limites** de cette approche.

## 2. Notion : le *file carving*

PhotoRec ignore totalement le système de fichiers. Il **parcourt les octets bruts** et reconnaît les
fichiers à leur **signature** (magic bytes : `FF D8 FF`=JPEG, `%PDF`=PDF, `MZ`=exécutable, `SQLite format 3`
=base SQLite…), puis lit jusqu'à une taille ou un marqueur de fin. C'est pour cela qu'il fonctionne aussi
bien sur un disque formaté que sur un **dump mémoire** : il ne cherche pas une table d'allocation, juste des
motifs.

## 3. Manipulation

```powershell
cd $HOME\Desktop
Invoke-WebRequest "https://www.cgsecurity.org/testdisk-7.2.win.zip" -OutFile photorec.zip
Expand-Archive photorec.zip -DestinationPath photorec -Force
.\photorec\testdisk-7.2\photorec_win.exe windows_ram.raw
```

Dans l'interface texte de PhotoRec : média `windows_ram.raw` → **Proceed** → type de partition **None** →
**Whole disk** → système de fichiers **Other** → destination `carving_ram` (valider avec **C**).

### Résultats

En ~1m46s (arrêt manuel, ETA complet ~27 min sur les 5,3 Go), PhotoRec avait déjà trouvé **412 fichiers**,
soit **501** au total à l'arrêt :

| Type | Récupérés |
|---|---|
| exe / dll | 228+ |
| txt | 146 |
| sqlite | 15 |
| reg (ruches de registre) | 12 |
| ttf (polices) | 8 |
| png | 1 |

![PhotoRec en extraction](images/01-photorec-extraction.png)

Les fichiers extraits portent des **noms génériques** (`f0003624.exe`, `f0013304.reg`, `f0016032.ttf`…),
regroupés dans `carving_ram\recup_dir.1`.

![Fichiers récupérés — noms génériques](images/02-fichiers-recuperes.png)

## 4. Analyse

- Le carving a bien sorti du contenu réel présent en RAM : **fragments d'exécutables et de DLL** chargés,
  **bases SQLite** (données de navigateur), **ruches de registre**, **polices**. Autant de pistes qu'un
  enquêteur peut exploiter (chaînes, URLs, identifiants dans les SQLite…).
- **Sur l'objectif « retrouver le PID et l'emplacement du processus malveillant » :** PhotoRec **ne peut
  pas** y répondre. Il récupère un **contenu**, jamais le **contexte** : ni nom d'origine, ni chemin, ni
  PID, ni process propriétaire. Pour l'attribution process → fichier, c'est **Volatility** (SP 19,
  `dlllist`, `handles`, `malfind`) qui est l'outil adapté. *(L'image analysée étant saine, aucun processus
  malveillant n'est présent ; la démonstration porte donc sur la méthode et ses limites.)*

## 5. Limites de l'extraction de fichiers depuis la RAM

1. **Perte du contexte** : aucun nom d'origine, aucun chemin, aucun horodatage, aucun lien vers le
   processus. Impossible de localiser un process à partir d'un fichier carvé seul.
2. **Fragmentation** : en RAM, un fichier est rarement en pages contiguës. Le carving, qui lit
   séquentiellement, produit beaucoup de fichiers **tronqués ou corrompus** (début valide, suite = autre
   chose).
3. **Faux positifs / doublons** : une signature peut apparaître au milieu de données quelconques → des
   « fichiers » qui n'en sont pas, et le même objet récupéré plusieurs fois.
4. **Volume** : des centaines à milliers de fichiers à trier manuellement, sans métadonnées pour filtrer.

## 6. Problèmes rencontrés

- **DNS en panne** sur la VM (résolution en timeout, y compris vers 8.8.8.8), bloquant le téléchargement.
  Corrigé en forçant un DNS public sur l'interface :
  `Set-DnsClientServerAddress -InterfaceIndex 5 -ServerAddresses 8.8.8.8,1.1.1.1` puis `Clear-DnsClientCache`.
  Cause probable : le NAT VMware après une mise en veille.

## 7. Conclusion

PhotoRec confirme qu'on peut **extraire du contenu** d'une image RAM par signature, mais que cette approche
**perd tout le contexte** (nom, emplacement, process). C'est un **complément** à Volatility, utile pour
récupérer des blobs de données (SQLite, images, documents), pas un substitut pour l'attribution ni la
localisation d'un processus. La SP 21 (bulk_extractor) poussera plus loin l'extraction d'**artefacts**
(e‑mails, URLs, numéros) depuis la même matière.
