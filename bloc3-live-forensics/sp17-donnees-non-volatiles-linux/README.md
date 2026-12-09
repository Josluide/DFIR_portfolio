# SP 17 — Acquisition de données non-volatiles sous Linux

**Bloc 3 — Live Forensics** · Système : Kali Linux (VM VMware, utilisateur `kali`)
**Outils :** commandes natives — `hostname`, `lsb_release`, `uname`, `/etc/passwd`, `/etc/group`, `id`,
cron, `ls`, `stat`, `file`, `exiftool`

---

## 1. Objectif

Collecter les données **non-volatiles** d'un poste Linux : identité de la machine, version du système et du
noyau, comptes et groupes, tâches planifiées, et métadonnées de fichiers. Contrairement aux SP 15-16
(volatiles), ces informations **persistent sur disque** et survivent au redémarrage.

## 2. Notion : volatile vs non-volatile

- **Volatile** (SP 15-16) : RAM, processus, sessions, connexions réseau → perdu à l'extinction, à capturer
  en premier.
- **Non-volatile** (cette SP) : fichiers de configuration, comptes, tâches planifiées, métadonnées sur
  disque → moins urgent, mais indispensable pour **comprendre le système** et surtout repérer la
  **persistance** d'un attaquant (compte ajouté, shell d'un compte de service modifié, tâche cron piégée).
- Cas particulier — l'**historique de commandes** : `history` (en mémoire, volatile) est écrit dans
  `~/.bash_history` à la fermeture du shell (sur disque, non-volatile). Une extinction brutale perd le
  `history` non encore sauvegardé.

## 3. Manipulations

### 3.1 Identité du système, comptes et groupes

```bash
hostname                       # nom de la machine
lsb_release -a                 # distribution et version
uname -a                       # noyau
cat /etc/passwd | cut -d: -f1  # liste des comptes (champ 1 = login)
cat /etc/group | cut -d: -f1   # liste des groupes
id kali                        # groupes de l'utilisateur
```

Résultats :

- **Machine** : `kali` · **OS** : Kali GNU/Linux Rolling 2025.3 · **Noyau** :
  `6.12.38+kali-amd64 … x86_64`.
- **Comptes** (`/etc/passwd`) : comptes système (`root`, `daemon`, `www-data`, `mysql`, `redis`…) et
  comptes d'outils installés (`_gophish`, `inetsim`, `debian-tor`, `redsocks`, `iodine`, `miredo`).
- **Groupes privilégiés de `kali`** : `id kali` →
  `… 27(sudo), 100(users), 124(wireshark), 133(kaboxer), 979(docker)`. Appartenir au groupe **`docker`**
  équivaut presque à un accès root (on peut monter `/` dans un conteneur).

![Identité + /etc/passwd](images/01-identite-passwd.png)
![Groupes + id kali](images/02-groups-id.png)

> **Lecture forensique — le shell dans `/etc/passwd`** décide si un compte peut ouvrir une session :
> `/bin/bash` = compte humain connectable ; `/usr/sbin/nologin` ou `/bin/false` = compte de service
> (démon) sans shell. Un **compte de service dont le shell a été changé en `/bin/bash`** est un signe
> classique de persistance.

### 3.2 Tâches planifiées (cron)

```bash
sudo ls -l /var/spool/cron/crontabs/
sudo ls -R /etc/cron*
```

- `/var/spool/cron/crontabs/` → crontabs **par utilisateur** (ici vide).
- `/etc/cron*` → tâches système : `cron.d` (`e2scrub_all`, `john`, `php`, `sysstat`),
  `cron.daily` (`apache2`, `apt-compat`, `dpkg`, `logrotate`, `man-db`, `plocate`, `sysstat`),
  `cron.weekly` (`man-db`, `tor`), plus `cron.hourly/monthly/yearly` (vides).

> **Persistance :** le cron est une planque favorite. En investigation on inspecte chaque crontab
> (utilisateur **et** système) à la recherche d'un script lancé périodiquement depuis `/tmp`, `/dev/shm`
> ou un chemin inhabituel.

![Tâches cron](images/03-cron.png)

### 3.3 Métadonnées d'un fichier

```bash
echo "test SP17" > ~/preuve.txt
ls -l ~/preuve.txt     # métadonnées de base : droits, propriétaire, taille, date
stat ~/preuve.txt      # horodatages détaillés + inode
file ~/preuve.txt      # type réel par magic bytes
exiftool ~/preuve.txt  # métadonnées étendues
```

- `stat` donne les trois horodatages NTFS-équivalents d'ext4 :
  - **Access (atime)** — dernier accès en lecture ;
  - **Modify (mtime)** — dernier changement du **contenu** ;
  - **Change (ctime)** — dernier changement des **métadonnées** (droits, propriétaire, nom).
  Ici les trois sont identiques (`2026-12-10 00:17:…`) car le fichier vient d'être créé. En analyse, la
  comparaison atime/mtime/ctime révèle les manipulations (ex. un `ctime` postérieur au `mtime` trahit un
  `chmod` ou un `touch`).
- `stat` affiche aussi l'**inode** (2268792) et le nombre de liens.
- `file` et `exiftool` identifient le type par le **contenu** (`ASCII text`, MIME `text/plain`,
  `us-ascii`, `Unix LF`), indépendamment de l'extension `.txt`.

![stat + file + exiftool](images/04-stat-exiftool.png)

## 4. Analyse

- Les données non-volatiles dressent le **portrait du système** : qui peut s'y connecter, avec quels
  privilèges, ce qui s'y exécute automatiquement, et l'historique temporel des fichiers.
- Trois axes de recherche de compromission ressortent : **comptes** (`/etc/passwd`, shells, UID 0 en
  double), **appartenances à groupes sensibles** (`sudo`, `docker`), et **persistance** (`cron`).
- Les **horodatages** (`stat`) sont la matière première d'une **timeline** ; les métadonnées (`file`,
  `exiftool`) permettent de ne pas se fier à l'extension.

## 5. Limites

- Les commandes lisent les fichiers système **sur la machine vivante** : un attaquant root peut avoir
  modifié `/etc/passwd`, falsifié des horodatages (`touch -d`) ou piégé `ls`/`stat` (binaires remplacés).
  Pour une preuve robuste, on analyse une **copie disque** hors-ligne.
- `atime` est souvent désactivé en pratique (`relatime`/`noatime`) pour les performances : il ne reflète
  alors pas chaque lecture.
- Les horodatages sont facilement falsifiables ; on les corrèle avec d'autres sources (journaux, `ctime`
  qui, lui, n'est pas modifiable directement par l'utilisateur).

## 6. Problèmes rencontrés

- `lsb_release -a` affiche `No LSB modules are available` (avertissement bénin, l'information
  distribution/version est bien présente).
- Accès aux crontabs (`/var/spool/cron/crontabs/`) nécessite `sudo`.

## 7. Conclusion

Acquisition des données non-volatiles réalisée en ligne de commande : identité système, comptes et
groupes, tâches planifiées, métadonnées et horodatages. Ces éléments complètent l'image *live* des
SP 15-16 et préparent l'analyse disque. La suite du bloc 3 passe à la **capture de la mémoire vive**
(SP 18) puis à son **analyse** (Volatility, PhotoRec, bulk_extractor).
