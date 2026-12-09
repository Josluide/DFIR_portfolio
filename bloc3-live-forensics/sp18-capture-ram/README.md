# SP 18 — Capture de la mémoire vive (RAM)

**Bloc 3 — Live Forensics** · Systèmes : Windows 10 (VM VMware) ; Kali Linux (VM, partie facultative)
**Outils :** **WinPmem** (CLI, open source) sur Windows — en remplacement de FTK Imager / Belkasoft
(graphiques) ; **LiME** sur Linux (documenté)

---

## 1. Objectif

Réaliser l'acquisition de la **mémoire vive** d'un système allumé, en comprendre le sens, comparer
l'acquisition sous Windows et sous Linux, et identifier la **problématique majeure** du forensique mémoire.

## 2. Notion : pourquoi capturer la RAM

La RAM contient, à un instant T, **tout le volatil réuni** : processus (y compris cachés par un rootkit),
connexions réseau, **malware injecté en mémoire** qui n'existe pas sur le disque, **clés de chiffrement**,
mots de passe en clair, presse-papiers, commandes tapées. C'est la source la plus riche d'une
investigation — et la plus fragile, car tout disparaît à l'extinction.

> **Choix d'outil :** le TP cite FTK Imager et Belkasoft RAM Capturer, qui ne capturent la mémoire que via
> une **fenêtre graphique**. Pour rester en ligne de commande et sur un outil **open source**, on utilise
> **WinPmem** (projet Velocidex), qui produit le même dump brut. C'est l'outil de référence de
> l'acquisition mémoire scriptable sous Windows.

## 3. Manipulation — capture Windows avec WinPmem

```powershell
cd $HOME\Desktop
Invoke-WebRequest "https://github.com/Velocidex/WinPmem/releases/download/v4.0.rc1/winpmem_mini_x64_rc2.exe" -OutFile winpmem.exe
.\winpmem.exe windows_ram.raw
```

WinPmem **charge un pilote noyau** (d'où l'exécution en administrateur) pour lire la mémoire physique, puis
le **décharge** à la fin (`Driver Unloaded`). La sortie montre le déroulé de l'acquisition :

- `The system time is: 23:28:27` au début, `23:29:04` à la fin → capture en **~37 secondes**.
- `5 memory ranges` : la mémoire physique n'est pas continue ; WinPmem copie chaque plage
  (`copy_memory`) et **remplit de zéros** (`pad`) les trous entre elles.
- `max_physical_memory_ 0x152800000` → la plus haute adresse physique.

![WinPmem — début de capture](images/01-winpmem-start.png)
![WinPmem — fin de capture](images/02-winpmem-end.png)

### Intégrité (réflexe forensique)

```powershell
dir windows_ram.raw
Get-FileHash windows_ram.raw -Algorithm SHA256
```

- **Taille** : `5 679 087 616` octets.
- **SHA-256** : `1E6F178021F08AE6A4878E06FE989EAF43AA8778DE4E0941FA73BDD1EAD0B84…`

On scelle l'empreinte **immédiatement après la capture** pour garantir que l'image analysée ensuite est
bien celle qui a été acquise (chaîne de traçabilité).

![Taille + SHA-256](images/03-taille-hash.png)

## 4. Analyse — taille du fichier de capture

Point clé : **5 679 087 616 octets = `0x152800000` exactement**, c'est-à-dire la valeur
`max_physical_memory_`. Le fichier ne fait **pas** la taille de la RAM installée (~4 Go) mais celle de la
**plus haute adresse physique**.

Explication : WinPmem produit une image **brute à plat** qui couvre tout l'espace d'adressage physique. Or
cet espace contient des **trous réservés au matériel** (zones MMIO — mémoire de périphériques). On le voit
dans la sortie : `Padding from 0xC0000000 to 0x100000000` (un trou d'1 Go sous la barre des 4 Go, typique
du *PCI hole*). Ces trous sont écrits en **zéros** dans le fichier. D'où une image **plus grosse que la RAM
réelle**, et c'est normal.

## 5. Comparaison Windows vs Linux et problématique majeure

### Acquisition Linux — LiME (documenté, non exécuté)

Sous Linux, l'acquisition se fait avec **LiME** (*Linux Memory Extractor*), un **module noyau** à compiler
pour la version exacte du noyau cible :

```bash
sudo apt install linux-headers-$(uname -r)
git clone https://github.com/jtsylve/LiME.git
cd LiME/src/ && sudo make
sudo insmod ./lime-$(uname -r).ko "path=../../kali.mem format=lime"
sudo rmmod lime
```

*(Partie marquée « facultative et longue » dans le TP — documentée ici sans exécution.)*

### Comparaison

| | Windows (WinPmem) | Linux (LiME) |
|---|---|---|
| Mécanisme | Pilote signé pré-compilé, prêt à l'emploi | Module noyau **à compiler pour chaque version de noyau** |
| Facilité | Une commande, immédiat | Dépend des `linux-headers`, compilation, chargement du module |
| Format | brut (raw) | `lime` (ou raw/padded) |
| Contrainte | Privilèges administrateur | Privilèges root + noyau exact |

### Problématique majeure du forensique mémoire

Pour **capturer la RAM, il faut un logiciel qui s'exécute sur la machine vivante** et charge un pilote /
module. Or :

1. **Incohérence (*smearing*)** : la mémoire **change pendant** la capture (plusieurs secondes), l'image
   n'est pas un instantané parfaitement cohérent.
2. **Empreinte de l'outil** : l'acquisition **modifie elle-même** la mémoire (le pilote, le processus de
   capture, le buffer occupent de la RAM). On ne peut pas observer sans perturber.
3. **Confiance dans le système** : si le noyau est déjà compromis (rootkit), il peut **mentir** à l'outil
   d'acquisition.

C'est le dilemme central : la preuve la plus riche est aussi celle qu'on **ne peut pas obtenir sans
toucher** à la scène. On documente donc précisément l'outil, l'heure et le hash.

## 6. Limites

- Image brute volumineuse (~5,3 Go) alors qu'une grande partie est du *padding* (zéros) : stockage à
  prévoir, et compression utile pour l'archivage.
- Pas de garantie de cohérence interne (*smearing*), surtout sur une machine très active.
- L'analyse réelle (processus, réseau, malware) se fait dans les SP suivantes (Volatility, bulk_extractor).

## 7. Problèmes rencontrés

- Windows Defender peut signaler un outil d'acquisition mémoire ; prévoir une exclusion si le
  téléchargement ou l'exécution est bloqué (comme pour mimikatz en SP 10). Ici la capture a abouti sans
  blocage.
- **Stockage** : le fichier `windows_ram.raw` (~5,3 Go) est à supprimer après usage pour libérer de la
  place (conformément à la consigne du TP), une fois les SP 19-21 d'analyse réalisées.

## 8. Conclusion

Acquisition de la mémoire vive Windows réalisée en ligne de commande avec WinPmem, scellée par SHA-256. La
taille du fichier (= plus haute adresse physique, trous matériels inclus) et la problématique du *smearing*
illustrent les spécificités du forensique mémoire. La comparaison avec LiME montre que Linux impose une
compilation liée au noyau. Les SP 19-21 exploiteront une image RAM avec Volatility, PhotoRec et
bulk_extractor.
