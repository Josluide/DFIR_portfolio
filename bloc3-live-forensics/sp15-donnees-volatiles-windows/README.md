# SP 15 — Acquisition de données volatiles sur Windows

**Bloc 3 — Live Forensics** · Système : Windows 10 (VM VMware, compte local `analyste`, admin)
**Outils :** invite de commandes / PowerShell (admin), Sysinternals **LogonSessions**, `netstat`, `tasklist`

---

## 1. Objectif

Réaliser une **acquisition à chaud** (*live forensics*) des données volatiles d'un poste Windows allumé :
heure système, sessions de connexion ouvertes, connexions réseau et processus actifs.
Ces données disparaissent à l'extinction de la machine (RAM, sessions, sockets), elles doivent donc être
capturées **avant** tout arrêt ou clonage de disque.

## 2. Notion : ordre de volatilité (RFC 3227)

Lors d'une acquisition on collecte du **plus volatile au moins volatile** :

1. Registres / cache CPU
2. **RAM, processus, sessions de connexion, connexions réseau** ← objet de cette SP
3. Fichiers temporaires
4. Disque
5. Journaux distants / supports d'archivage

Éteindre ou même simplement patienter détruit les données du niveau 2. Sur un système vivant, on les
fige donc en premier, en documentant chaque commande et son horodatage.

## 3. Manipulations

### 3.1 Heure système (point de référence de la timeline)

```cmd
date /t & time /t
net statistics workstation
```

On note l'heure **tout au début** pour comparer l'horloge de la machine à l'heure réelle (UTC+1 ici).
Si l'horloge est décalée, tous les horodatages collectés ensuite (sessions, logs, fichiers) sont biaisés ;
on documente l'écart dès le départ pour corriger la chronologie en analyse.
`net statistics workstation` donne en plus la date de démarrage du service (indice sur l'*uptime*).

![Heure et statistiques](images/01-heure-net-stats.png)

### 3.2 Création d'une 2ᵉ session de connexion (pour l'observation)

Pour avoir plusieurs sessions à comparer, on crée un utilisateur `Jean` et on ouvre une session sous
son identité avec `runas` :

```powershell
$p = ConvertTo-SecureString "esigelec" -AsPlainText -Force
New-LocalUser -Name "Jean" -Password $p -FullName "Jean" -Description "Compte TP SP15"
Add-LocalGroupMember -Group "Users" -Member "Jean"
runas /user:Jean "notepad"
```

`runas` crée une **nouvelle session de logon** : le `notepad` lancé tournera sous le jeton de Jean.

![Création de Jean + runas](images/02-creation-jean-runas.png)

### 3.3 Sessions de connexion — Sysinternals LogonSessions

```powershell
cd $HOME\Downloads
Invoke-WebRequest "https://live.sysinternals.com/logonsessions64.exe" -OutFile logonsessions64.exe
.\logonsessions64.exe -p -accepteula
```

`-p` affiche les **processus rattachés** à chaque session. 11 sessions (`[0]`…`[10]`) sont listées ; pour
chacune : nom d'utilisateur, package d'authentification, **type de logon**, numéro de session, **SID**,
**heure de logon** et serveur. Sessions marquantes :

| # | Utilisateur | SID | Type de logon | Processus notables |
|---|---|---|---|---|
| `[0]` | SYSTEM | `S-1-5-18` | (none) / session 0 | `lsass.exe` (852), `winlogon.exe` (772) |
| `[4]` | `NT AUTHORITY\LOCAL SERVICE` | `S-1-5-19` | Service | nombreux `svchost.exe` |
| `[5]` | `NETWORK SERVICE` | `S-1-5-20` | Service | `WmiPrvSE.exe`, `msdtc.exe` |
| `[9]` | `…\analyste` | `S-1-5-21-…-1001` | Interactive (session 1) | `explorer.exe`, `msedge.exe`… = bureau réel |
| `[10]` | `…\Jean` | `S-1-5-21-…-1003` | Interactive | `notepad.exe` (9432) — session créée par `runas` |

- La session **SYSTEM** `[0]` héberge `lsass.exe`, le processus qui conserve les secrets
  d'authentification en mémoire (cible classique d'extraction mimikatz, cf. SP 10).
- La session de **Jean** `[10]` se repère immédiatement par son **horodatage frais** (09/12 23:40),
  distinct des autres sessions ouvertes au démarrage (07/12 14:02).

![LogonSessions — session SYSTEM](images/03-logonsessions-system.png)
![LogonSessions — session Jean](images/04-logonsessions-jean.png)

### 3.4 Connexions réseau et correspondance PID → processus

```cmd
netstat -ano | findstr LISTENING
netstat -ano | findstr ESTABLISHED
tasklist /FI "PID eq 852"
tasklist | findstr "lsass.exe"
```

`netstat -ano` affiche les colonnes **Proto · Adresse locale · Adresse distante · État · PID**.
Le `-o` ajoute le **PID**, qui fait le lien avec `tasklist`.

Observations (voir capture) :

- **Ports en écoute (LISTENING)** : `135` (RPC), `445` (SMB), `139` (NetBIOS sur `192.168.172.134`),
  `5040`, `7680` (Delivery Optimization), plus des ports dynamiques `49664+`.
- **Connexions établies (ESTABLISHED)** : trois flux **HTTPS sortants** depuis `192.168.172.134` vers
  `98.66.133.186:443`, `72.154.7.98:443`, `48.209.109.37:443` (navigateur `msedge`), plus des connexions
  loopback `127.0.0.1:5354` (mDNS / CodeMeter).
- La correspondance PID → processus permet d'attribuer chaque socket à un exécutable : par exemple
  `tasklist /FI "PID eq 852"` confirme **`lsass.exe`**, en **session 0 / Services**, ~20 Mo de RAM.

![netstat -ano](images/05-netstat-ano.png)
![tasklist lsass](images/06-tasklist-lsass.png)

## 4. Analyse

- L'acquisition à chaud a figé quatre familles de données volatiles : **horloge système**,
  **sessions de connexion** (qui / depuis quand / type), **connexions réseau** (sockets, ports, PID) et
  **processus actifs**. Toutes auraient été perdues à l'extinction.
- Le **recoupement SID → session → processus → PID → socket** est le cœur de l'analyse *live* : on peut
  dire *qui* est connecté, *avec quels droits*, *ce qui s'exécute* sous son identité, et *vers où* la
  machine communique. C'est ainsi qu'on repère une session suspecte (horodatage anormal, type
  `RemoteInteractive`/RDP, compte inattendu) ou une connexion vers un C2.
- L'horodatage noté en premier sert de **référence de corrélation** pour toute la timeline ultérieure.

## 5. Limites

- Les commandes natives (`netstat`, `tasklist`) et LogonSessions s'exécutent **depuis le système cible** :
  elles reposent sur ses API, qu'un rootkit peut détourner (processus/sockets masqués). Une capture RAM
  complète + analyse hors-ligne (Volatility) reste plus fiable — objet des SP suivantes.
- L'observation modifie légèrement l'état du système (processus `logonsessions64.exe` lui-même visible en
  session `[8]`) : principe de l'incertitude du *live forensics*, à documenter.
- Pas d'horodatage cryptographique ni de hachage des sorties ici ; en contexte réel on redirige chaque
  commande vers un fichier horodaté et haché pour la chaîne de custody.

## 6. Problèmes rencontrés

- **Téléchargement LogonSessions** : `https://download.sysinternals.com/files/LogonSessions.zip` a renvoyé
  `BlobNotFound`. Contournement : récupérer l'exécutable directement depuis le miroir *live* toujours à
  jour, `https://live.sysinternals.com/logonsessions64.exe` (pas de zip à décompresser).
- `runas` doit s'exécuter depuis une invite **administrateur** et demande interactivement le mot de passe
  de Jean (`esigelec`).

## 7. Conclusion

Première acquisition *live* du bloc 3 réalisée entièrement en ligne de commande : heure de référence,
sessions de connexion (LogonSessions), connexions réseau (`netstat -ano`) et processus (`tasklist`), avec
le recoupement PID → processus → session. Les SP suivantes élargiront à Linux puis à la capture et
l'analyse de la mémoire vive.
