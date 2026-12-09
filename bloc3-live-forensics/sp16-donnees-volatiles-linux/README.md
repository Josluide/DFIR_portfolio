# SP 16 — Acquisition de données volatiles sous Linux

**Bloc 3 — Live Forensics** · Système : Kali Linux (VM VMware, utilisateur `kali`)
**Outils :** `date`, `uptime`, `who`, `w`, `last`, `ps`, `ss`, `lsof`, pseudo-FS **`/proc`**

---

## 1. Objectif

Réaliser une acquisition à chaud des données volatiles d'un poste **Linux** allumé : heure système,
utilisateurs connectés, processus actifs, connexions réseau, et correspondance socket → processus →
binaire. C'est le pendant Linux de la SP 15 (Windows) ; on applique le même **ordre de volatilité**
(RFC 3227) en capturant d'abord ce qui disparaît à l'extinction.

## 2. Notion : tout passe par `/proc`

Sous Linux, l'état vivant du noyau est exposé dans **`/proc`**, un pseudo-système de fichiers (rien sur le
disque). Un dossier par PID contient notamment :

- `/proc/<pid>/exe` → lien vers le **binaire réel** du processus ;
- `/proc/<pid>/cmdline` → la **ligne de commande** complète ;
- `/proc/<pid>/cwd` → le **répertoire de travail** ;
- `/proc/<pid>/fd/` → les **descripteurs de fichiers** ouverts.

Les commandes `ps`, `ss`, `lsof` ne font que **lire `/proc`** et le mettre en forme. Savoir lire `/proc`
directement permet de contourner un binaire `ps` piégé.

## 3. Manipulations

### 3.1 Heure, uptime et sessions ouvertes

```bash
date
uptime
who -a
w
last -n 15
```

- `date` → horloge système (**référence de la timeline** ; ici `mer. 09 déc. 2026 23:54:48 WAT`).
- `uptime` → durée de fonctionnement (7h41, 1 utilisateur).
- `who -a` → utilisateurs connectés, terminal (tty/pts), heure de connexion.
- `w` → en plus : le temps **IDLE** et la **commande en cours** de chaque session (colonne `WHAT`).
- `last` → historique des connexions, lu dans `/var/log/wtmp`.

> **`w` vs `who`** : `who` dit seulement *qui* est connecté ; `w` montre *ce que fait* chaque session
> maintenant et depuis combien de temps elle est inactive — on repère immédiatement une session dont la
> commande en cours est un shell ou un outil réseau suspect.

![date / who / w / last](images/01-date-who-w-last.png)

### 3.2 Processus actifs

```bash
ps aux
ps -ef --forest | head -40
```

- `ps aux` → tous les processus : utilisateur, %CPU/%MEM, heure de démarrage, **commande complète**.
- `--forest` → l'**arborescence** parent → enfant (filiation PPID → PID).

Observations :

- **PID 1** = `/sbin/init splash` (systemd), ancêtre de tous les processus.
- Les entrées entre crochets (`[kthreadd]`, `[kworker/…]`, `[migration/…]`) sont des **threads noyau**
  (PPID 2), pas des programmes sur disque.
- Cette VM héberge une **stack de sécurité/supervision** : Docker (`containerd-shim`, `docker-proxy`),
  `redis-openvas`, `ospd-openvas`, `postgres`, `suricata`, `falco`, `grafana`, `prometheus`, `cadvisor`,
  `mosquitto`. Toutes légitimes ici (laboratoire).

> **Lecture forensique :** on cherche l'anomalie — un binaire lancé depuis `/tmp` ou `/dev/shm`, un shell
> dont le parent est un service web (ex. `nginx → bash`), un nom de processus mal orthographié, ou un
> exécutable marqué `(deleted)`.

![ps aux — init et threads noyau](images/02-ps-aux-init.png)
![ps aux — stack de services](images/03-ps-services-stack.png)

### 3.3 Connexions réseau et PID associés

```bash
sudo ss -tulpn
sudo ss -tanp | grep ESTAB
```

`ss` remplace `netstat`. Options : **-t** TCP, **-u** UDP, **-l** en écoute, **-p** processus/PID,
**-n** sans résolution DNS, **-a** tout. La colonne `Process` fait le lien **socket → programme → PID**,
l'équivalent de `netstat -ano` + `tasklist` de Windows, en une seule commande.

Observations :

- **Ports en écoute** : plusieurs `docker-proxy` sur `127.0.0.1` (3001, 2802, 9091, 8081…),
  `mosquitto` (1883, MQTT), `gsad` (9392, interface OpenVAS/GVM), `postgres` (5432), `containerd`.
- **UDP** : de nombreux ports ouverts par `kdeconnectd` (pid 4419, appairage de téléphone).
- **Connexions établies** : uniquement du **loopback** entre composants OpenVAS
  (`ospd-openvas`, `notus-scanner`, `mosquitto`). **Aucune connexion sortante vers Internet.**

![ss -tulpn + ESTAB](images/04-ss-tulpn.png)

### 3.4 Du PID au binaire via `/proc` et `lsof`

```bash
sudo ls -l /proc/1626/exe
sudo cat /proc/1626/cmdline | tr '\0' ' '; echo
sudo ls -l /proc/1626/cwd
sudo lsof -p 1626 | head -20
```

Sur le processus `postgres` (PID 1626) :

- `/proc/1626/exe` → **`/usr/lib/postgresql/18/bin/postgres`** (binaire réel, intact ici).
- `cmdline` → `… -D /var/lib/postgresql/18/main -c config_file=…/postgresql.conf`.
- `cwd` → `/var/lib/postgresql/18/main` (répertoire de travail).
- `lsof -p` → fichiers et bibliothèques ouverts. Une ligne **`DEL … /dev/zero`** montre un mapping mémoire
  dont le fichier est supprimé mais toujours ouvert : c'est précisément le cas qu'on peut **récupérer en
  mémoire** quand un attaquant efface son binaire après exécution.

![/proc + lsof](images/05-proc-lsof.png)

## 4. Analyse

- L'acquisition *live* Linux a figé les mêmes familles de données qu'en SP 15 : **heure**,
  **sessions**, **processus**, **connexions réseau**, mais la particularité est que tout dérive d'une
  source unique, **`/proc`**. Maîtriser `/proc` rend l'analyse indépendante d'outils potentiellement
  compromis.
- Le recoupement **socket (`ss`) → PID → binaire (`/proc/<pid>/exe`) → fichiers ouverts (`lsof`)**
  reconstitue entièrement ce qu'un processus fait et vers quoi il communique.
- Ici le système est sain : écoute réseau cohérente avec la stack installée, aucune session ni connexion
  anormale. En contexte réel, le même enchaînement révélerait un process sortant vers un C2 ou un binaire
  supprimé encore actif.

## 5. Limites

- Les commandes s'exécutent **sur le système cible** : un rootkit noyau peut masquer des processus, des
  sockets ou altérer `/proc`. Pour une preuve fiable, on complète par une **capture mémoire complète** et
  une analyse hors-ligne (Volatility), objet des SP suivantes.
- L'observation modifie légèrement l'état (les commandes `ps`, `ss`, `lsof` elles-mêmes apparaissent).
- `lsof` a signalé deux avertissements `can't stat() fuse.*` (montages `gvfs`/`portal` de l'utilisateur) :
  sorties partielles sur ces points de montage FUSE, sans impact sur l'analyse.

## 6. Problèmes rencontrés

- Sans `sudo`, `ss -p` et `lsof` n'affichent pas les PID/fichiers des processus appartenant à d'autres
  utilisateurs (root, postgres…) : les commandes réseau et `/proc` d'autres comptes sont lancées avec
  `sudo`.

## 7. Conclusion

Acquisition *live* Linux réalisée entièrement en ligne de commande, symétrique de la SP 15 : heure de
référence, sessions (`who`/`w`/`last`), processus (`ps --forest`), réseau (`ss -tulpn`) et remontée
socket → PID → binaire via `/proc` et `lsof`. Les deux SP posent les bases avant la **capture et l'analyse
de la mémoire vive** dans les séquences suivantes du bloc 3.
