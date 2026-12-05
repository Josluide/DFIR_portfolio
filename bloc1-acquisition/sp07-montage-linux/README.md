# SP 7 — Monter une image sur Linux

**Bloc :** 1 — Acquisition et récupération de données
**Environnement :** VM Windows 10 Pro 22H2 x64 et VM Kali Linux (VMware)
**Outils :** `md5sum`, `mount` / `umount`, dossier partagé VMware (`vmhgfs-fuse`)
**Date :** 5 décembre 2026

[← Retour au bloc 1](../README.md)

---

## 1. Objectif

Transférer l'image dd produite en [SP 6](../sp06-e01-vers-dd/README.md) vers une machine Linux, la monter en lecture seule, explorer son contenu et vérifier qu'elle n'a pas été modifiée.

## 2. Notions

- **Montage :** sous Linux, un système de fichiers n'est accessible qu'une fois rattaché (« monté ») à un dossier vide, appelé point de montage.
- **`loop` :** fait passer un fichier image pour un périphérique de stockage, ce qui permet de le monter comme un vrai disque.
- **`ro` (*read-only*) :** interdit toute écriture sur le système de fichiers monté. C'est la protection de base d'une preuve pendant l'analyse, en complément d'un bloqueur d'écriture matériel sur un support physique.
- **Avantage du format dd :** Linux le monte directement, sans outil spécialisé, contrairement au E01.

## 3. Transfert de l'image

Le TP propose un serveur HTTP (`updog`) ou un dossier partagé. Updog a été installé sur Windows, mais il acceptait les connexions sans jamais répondre. Le transfert s'est fait par un **dossier partagé VMware** (`C:\Users\HP\partage_vm` sur l'hôte, nommé `partage` dans les deux VM) :

```powershell
# Windows 10
Copy-Item C:\Users\analyste\Documents\SP6\partition_e01_converti.001 "\\vmware-host\Shared Folders\partage\"
```
```bash
# Kali
sudo mkdir -p /mnt/hgfs
sudo vmhgfs-fuse .host:/ /mnt/hgfs -o allow_other
cp /mnt/hgfs/partage/partition_e01_converti.001 ~/sp7/
ls -l ~/sp7
md5sum partition_e01_converti.001
```

![Transfert et hash initial](images/01-transfert-md5.png)

Taille : 103 809 024 octets. MD5 : `c7afc31e62d990e7124a73ec91f96c04`, identique à la SP 6 : **le transfert n'a rien altéré**.

## 4. Montage en lecture seule et exploration

```bash
sudo mkdir -p /mnt/images
sudo mount -o ro,loop partition_e01_converti.001 /mnt/images
mount | grep /mnt/images
ls -la /mnt/images
find /mnt/images -type f
```

![Montage et contenu de la partition](images/02-montage-exploration.png)

- `mount` confirme l'option **`ro`**. Le type `fuseblk` indique que Linux lit le NTFS grâce au pilote `ntfs-3g`.
- L'arborescence créée en SP 6 est intacte : `Documents` (3 `.txt`, 1 `.pdf`), `Images` (3 `.jpg`, 1 `.png`), `Multimedia` (1 `.mp3`, 1 `.mp4`).
- Linux affiche aussi **`System Volume Information`**, dossier système caché que Windows ne montre pas. Il contient `IndexerVolumeGuid` (identifiant du volume pour la recherche Windows), `WPSettings.dat` et `tracking.log`. Sa date, **3 décembre 2026 à 13 h 49**, correspond au formatage complet de la [SP 4](../sp04-formatage/README.md) : le système de fichiers garde la trace de son histoire.

## 5. Test d'écriture, démontage et vérification

```bash
sudo touch /mnt/images/test.txt
sudo umount /mnt/images
mount | grep /mnt/images
md5sum partition_e01_converti.001
```

![Écriture refusée, démontage et hash final](images/03-ecriture-umount-md5.png)

| Étape | Résultat |
|---|---|
| `touch` en administrateur (`sudo`) | Refusé : « Système de fichiers accessible en lecture seulement » |
| Après `umount` | `mount` n'affiche plus rien : l'image est détachée |
| MD5 final | `c7afc31e62d990e7124a73ec91f96c04`, identique au MD5 initial |

## 6. Analyse

- **La lecture seule ne dépend pas des droits.** Même l'administrateur ne peut pas écrire : la protection vient de l'option de montage, pas de l'utilisateur.
- **Le hash prouve que l'analyse n'a rien modifié.** On le calcule avant et après chaque manipulation : s'il est identique, la preuve est intacte.
- **Monter sans `ro` serait une faute.** Sous Linux comme sous Windows, un simple montage en écriture peut modifier des métadonnées (dates d'accès, journal NTFS) et donc le hash de l'image.
- **Linux donne une vue complète.** Il affiche les dossiers système cachés par Windows, qui contiennent souvent des traces utiles à l'enquête.

## 7. Limites

- `ro` protège le système de fichiers, mais le fichier image lui-même reste modifiable sur le disque de Kali. En pratique, on travaille sur une **copie** et on met l'original en lecture seule (`chmod 444`).
- `ntfs-3g` ne montre que les fichiers présents dans le système de fichiers. Les fichiers supprimés et l'espace non alloué demandent d'autres outils (FTK Imager, PhotoRec, Autopsy).
- Avec certains systèmes de fichiers journalisés (ext4), `ro` peut quand même rejouer le journal. On ajoute alors l'option `noload`.

## 8. Problèmes rencontrés

| Problème | Solution |
|---|---|
| `updog` introuvable via `apt` sur Kali | Installation avec `pipx` |
| Updog répondait à la connexion TCP (`Test-NetConnection` réussi) mais aucune page ne se chargeait, ni dans Edge ni avec `curl` | Transfert par dossier partagé VMware |

## 9. Conclusion

L'image dd de la SP 6 a été transférée vers Kali, montée en lecture seule avec `mount -o ro,loop`, puis explorée sans rien modifier. L'écriture est refusée même en administrateur, et le hash MD5 reste identique avant le montage et après le démontage. Monter une image en lecture seule et vérifier son hash avant et après l'analyse permet de prouver que la preuve n'a pas été altérée.
