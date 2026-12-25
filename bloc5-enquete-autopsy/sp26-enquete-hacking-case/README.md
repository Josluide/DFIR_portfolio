# SP 26 — Enquête complète avec Autopsy : l'affaire « Hacking Case » (NIST)

> Première enquête **de bout en bout** du portfolio : d'une image disque brute jusqu'à la preuve d'un délit, dans une seule plateforme d'investigation (Autopsy). C'est la pièce maîtresse qui met en œuvre, sur un cas réaliste, les notions vues dans les blocs 1 à 4 (acquisition, hash, registre, artefacts, logs).

## Objectif

Analyser l'image disque d'un ordinateur portable abandonné (scénario officiel **NIST CFReDS – Hacking Case**) et répondre aux questions de l'enquête :
- Identifier le système, son propriétaire et son utilisateur principal.
- Prouver le lien entre le suspect **Greg Schardt** et l'alias **« Mr. Evil »**.
- Caractériser les outils et la méthodologie de hacking présents.
- Retrouver la **preuve d'interception** de trafic réseau (le délit reproché).

**Scénario :** le 20/09/2004, un portable Dell CPi est retrouvé abandonné avec une carte Wi-Fi et une antenne 802.11b artisanale. On soupçonne qu'il servait à se garer près de points d'accès Wi-Fi (hotspots) pour **intercepter le trafic** et voler identifiants et numéros de carte bancaire.

## Outils et environnement

| Élément | Détail |
|---|---|
| Plateforme | **Autopsy 4** (The Sleuth Kit) sur VM Windows 10 (VMware) |
| Image analysée | `4Dell Latitude CPi.E01` (+ `.E02`), format EnCase, source officielle NIST |
| Téléchargement | `cfreds-archive.nist.gov/images/` (gratuit) |
| Partition cible | **vol2 — NTFS** (le disque contient aussi vol1/vol3 non alloués) |
| Système analysé | **Windows XP** (build 2600) |

> **Note CLI :** Autopsy est un outil graphique (c'est la plateforme d'investigation de référence). Le moteur sous-jacent, **The Sleuth Kit**, est en ligne de commande (`mmls`, `fls`, `icat`, `tsk_recover`) — Autopsy en est l'interface. L'exception au « tout-CLI » du portfolio est donc assumée : c'est l'outil qu'un service d'investigation comme le CNIN attend de voir maîtrisé.

## Méthodologie

1. **Création du *case*** (`HackingCase`), dossier de travail séparé de l'image (bonne pratique : preuves d'un côté, travail de l'autre).
2. **Ajout de la source** `Disk Image` → sélection du `.E01` (Autopsy recolle l'`.E02` automatiquement).
3. **Ingestion** avec les modules : *Recent Activity* (registre, navigateurs, programmes), *File Type Identification*, *Extension Mismatch*, *Email Parser*, *PhotoRec Carver*, et **Keyword Search** (indexation Solr du texte).
4. **Exploitation** : lecture des artefacts (Data Artifacts, OS Accounts), navigation dans l'arborescence (Data Sources) et **recherches par mot-clé** sur le texte indexé.

## Résultats

### Identité, système et compte

| Q | Réponse | Source |
|---|---|---|
| Q2 — Système d'exploitation | **Microsoft Windows XP** (build 2600) | Data Artifacts → Operating System Information |
| Q3 — Date d'installation | **2004-08-19 22:48:27 UTC** | registre `SOFTWARE` (voir §Registre) |
| Q4 — Fuseau horaire | **Central Time** — nom de zone *Central Standard Time* (UTC−6), mais **heure d'été active** au moment des faits → **UTC−5 (CDT)** | registre `SYSTEM` |
| Q5 — Propriétaire enregistré | **Greg Schardt** | idem (champ *Owner*) |
| Q6 — Nom de l'ordinateur | **N-1A9ODN6ZXK4LQ** | idem (champ *Name*) |
| Q7 — Domaine principal | **`Evil`** | registre `SYSTEM` (nom de groupe de travail / domaine) |
| Q8 — Dernier arrêt | **2004-08-27 15:46:33 UTC** = **10:46:33 heure locale** (CDT −5) | registre `SYSTEM` |
| Q9 — Nombre de comptes | **5** (Administrator, Guest, HelpAssistant, SUPPORT_388945a0, Mr. Evil) | registre `SAM` |
| Q10 — Compte principal | **Mr. Evil** | profil `Documents and Settings\Mr. Evil` |
| Q11 — Dernier utilisateur connecté | **Mr. Evil** | registre / sessions |

![Operating System Information : Windows XP, nom de machine](images/01-os-info-windows-xp.png)

![Propriétaire enregistré : Greg Schardt + Product ID](images/02-proprietaire-greg-schardt.png)

Le seul vrai compte utilisateur (SID se terminant par **RID 1003**, les autres étant les comptes système `S-1-5-18/19/20`) correspond au dossier de profil **`Mr. Evil`**, bien actif (Cookies, Recent, My Documents…).

![Dossier de profil Mr. Evil dans Documents and Settings](images/03-compte-mr-evil.png)

### Q12 — La preuve « Greg Schardt = Mr. Evil »

Une recherche par mot-clé sur **« Greg Schardt »** remonte le fichier **`drwtsn32.log`** (journal du débogueur **Dr. Watson** de Windows, généré lors du plantage d'`iexplore.exe` le 20/08/2004). Ce fichier contient, **dans le même document** :

```
System Information
   Computer Name:    N-1A9ODN6ZXK4LQ
   User Name:        Mr. Evil
   ...
   Registered Owner: Greg Schardt
```

→ **Un seul fichier relie l'utilisateur connecté `Mr. Evil` et le propriétaire enregistré `Greg Schardt` sur la même machine.** C'est la pièce qui établit l'équivalence des deux identités, sans manipulation.

- **Q12 — fichier : `drwtsn32.log` / logiciel : Dr. Watson (`drwtsn32.exe`)**

![drwtsn32.log : User Name Mr. Evil et Registered Owner Greg Schardt](images/04-drwtsn32-greg-egale-mrevil.png)

Ce lien est **corroboré massivement** : une recherche « Mr. Evil » donne **222 résultats**, dont des enregistrements où l'alias « Mr. Evil » est utilisé comme identifiant sur `yahoo.com`, `ethereal.com`, `wardriving.com`…

> **Vérification avec le corrigé NIST :** le corrigé officiel cite pour Q12 le fichier **`C:\Program Files\Look@LAN\irunin.ini`** (logiciel **Look@LAN**), qui enregistre côte à côte le propriétaire *Greg Schardt* et l'utilisateur *Mr. Evil*. Notre `drwtsn32.log` constitue une **seconde preuve indépendante et tout aussi valable** du même fait (deux sources distinctes valent mieux qu'une). On retient donc **les deux** : `irunin.ini` (Look@LAN) et `drwtsn32.log` (Dr. Watson).

### Q16 — Les outils de hacking

Liste alignée sur le corrigé officiel (6 outils de hacking), confirmés dans **Data Artifacts → Installed Programs** :

| Programme | Fonction |
|---|---|
| **Cain & Abel v2.5 beta45** | Sniffer + cassage de mots de passe / ARP poisoning |
| **Ethereal 0.10.6** | Sniffer réseau (l'ancêtre de Wireshark) |
| **123 Write All Stored Passwords** | Extraction des mots de passe stockés dans le registre |
| **Anonymizer Bar 2.0** | Anonymisation / effacement des traces de navigation |
| **CuteFTP** | Client FTP (transfert de données) |
| **Look@LAN 2.50** | Découverte / cartographie réseau |

(**NetStumbler 0.4.0** — détection de points d'accès Wi-Fi pour le *wardriving* — est également présent ; **WinPcap 3.01** est le pilote de capture requis par Ethereal.)

![Programmes installés : Cain & Abel, Ethereal, 123 Write All Stored Passwords, CuteFTP, NetStumbler, Look@LAN…](images/05-logiciels-hacking.png)

**Analyse :** ce n'est pas un logiciel isolé mais un **kit cohérent** — détecter un Wi-Fi (NetStumbler), intercepter le trafic (Ethereal + WinPcap), casser les mots de passe (Cain & Abel). Il correspond exactement au mode opératoire reproché.

À cela s'ajoute un **répertoire d'attaque structuré** dans `C:\My Documents`, organisé selon les phases d'une intrusion :

```
FOOTPRINTING / ENUMERATION / EXPLOITATION / DICTIONARIES / COMMANDS / ARCHIVE / NOVELL
```

→ L'organisation même des documents (reconnaissance → énumération → exploitation, + wordlists) démontre une **démarche intentionnelle et méthodique**, pas une curiosité ponctuelle.

![Répertoire d'attaque : FOOTPRINTING, ENUMERATION, EXPLOITATION…](images/06-repertoire-attaque.png)

### Q17-Q20 — Messagerie et newsgroups (Forté Agent)

Le fichier de configuration **`Program Files\Agent\Data\AGENT.INI`** (lecteur de news **Forté Agent**) centralise toute sa configuration de communication :

| Q | Réponse |
|---|---|
| Q17 — Email SMTP | **whoknowsme@sbcglobal.net** (compte au nom « Mr Evil ») |
| Q18 — Serveur de news (NNTP) | **news.dallas.sbcglobal.net** (port 119) |
| Q19 — Deux logiciels portant ces infos | **Forté Agent** et **Outlook Express** |
| Q20 — Newsgroups (orientés hacking) | `alt.2600`, `alt.2600.cardz`, `alt.2600.crackz`, `alt.2600.codez`, `alt.2600.AOL` |

![AGENT.INI : FullName « Mr Evil », EMailAddress whoknowsme@sbcglobal.net](images/07-agent-email.png)

![AGENT.INI section Servers : NewsServer, SMTP, ports](images/08-agent-serveur-nntp.png)

![GROUPS.DAT : newsgroups alt.2600 (cardz, crackz, codez…)](images/09-newsgroups-alt2600.png)

> **Nuance méthodologique importante :** `GROUPS.DAT` (52 pages) est la **liste complète des newsgroups disponibles sur le serveur**, pas la liste exacte des abonnements (qui correspondraient aux groupes dont Agent a téléchargé les messages). On distingue bien « catalogue du serveur » et « mes abonnements ». Les groupes `alt.2600.*` (carding, cracking, warez) traduisent néanmoins clairement le centre d'intérêt du suspect.

### Q26-Q27 — Messagerie web

Dans l'historique de navigation, Mr. Evil consultait sa boîte **Yahoo! Mail** :
`http://us.f613.mail.yahoo.com/ym/ShowLetter?MsgId=…&box=Inbox`.

- **Q26 — Adresse email web du principal utilisateur : `mrevilrulez@yahoo.com`** (service Yahoo! Mail)
- **Q27 — Yahoo enregistre les emails sous `ShowLetter[1].htm`** (dans *Temporary Internet Files*)

### Q23-Q25 — La preuve de l'interception (le délit)

Le fichier **`interception`** (173 Ko), situé à la racine du profil **`C:\Documents and Settings\Mr. Evil\`** (emplacement confirmé par la config d'Ethereal : `recent.capture_file: C:\Documents and Settings\Mr. Evil\interception`), est une **capture Ethereal du trafic d'une victime** :

```
GET /hm/folder.aspx HTTP/1.1
UA-OS:      Windows CE (Pocket PC) - Version 4.20
UA-pixels:  240x320
UA-CPU:     Intel(R) PXA255
User-Agent: Mozilla/4.0 (compatible; MSIE 4.01; Windows CE; PPC; 240x320)
Host:       mobile.msn.com
Cookie:     ... MSPAuth=… MSPProf=…
```

| Q | Réponse |
|---|---|
| Q23 — Fichier des données interceptées | **`interception`** |
| Q24 — Appareil de la victime | **Pocket PC sous Windows CE** (écran 240×320, CPU ARM PXA255) |
| Q25 — Sites consultés par la victime | **mobile.msn.com** (Hotmail/MSN mobile), domaines `passport.com` (login MSN) |

![Fichier interception : trafic Windows CE vers mobile.msn.com](images/10-interception-windows-ce.png)

**Analyse — le cœur de l'affaire :** la capture contient non seulement l'adresse visitée (la messagerie mobile de la victime) mais surtout ses **cookies d'authentification MSN Passport (`MSPAuth`, `MSPProf`) en clair**. Intercepter ces cookies permet de **détourner la session** et d'accéder au compte de la victime **sans son mot de passe**. C'est la matérialisation directe de l'accusation : se placer en écoute sur un réseau Wi-Fi et voler des sessions/identifiants.

### Q21-Q22 — Messagerie instantanée (mIRC)

Le fichier **`Program Files\mIRC\mirc.ini`** (section `[mirc]`) donne les paramètres d'identité IRC :

| Q | Réponse |
|---|---|
| Q21 — Paramètres mIRC affichés en ligne | nick **Mr**, alt-nick **mrevilrulez**, user **Mini Me**, email **none@of.ya**, serveur **Undernet** (`losangeles.ca.us.undernet.org:6660`) |

![mirc.ini section [mirc]](images/11-mirc-parametres.png)

Les **canaux fréquentés** se lisent dans les noms des fichiers de log (`Program Files\mIRC\logs\`) :

| Q | Réponse |
|---|---|
| Q22 — 3 canaux IRC rejoints | **#Elite.Hackers** · **#ISO-WAREZ** · **#ushells** (+ #Chataholics, #CyberCafe, #houston, #LuxShell, #mp3xserv…) |

![Dossier logs mIRC : canaux IRC](images/12-irc-canaux.png)

**Analyse :** l'alt-nick **`mrevilrulez`** recoupe l'alias Mr. Evil déjà vu partout, et les salons (**hackers**, **warez**, **shells**) confirment son milieu.

### Q13-Q15 — Cartes réseau, IP et MAC

Le fichier de config de **Look@LAN** (`Program Files\Look@LAN\irunin.ini`, section `[Variables]`) :

```
%LANHOST%   = N-1A9ODN6ZXK4LQ
%LANUSER%   = Mr. Evil
%LANIP%     = 192.168.1.111
%LANNIC%    = 0010a4933e09
```

| Q | Réponse |
|---|---|
| Q13 — Cartes réseau | **Compaq WL110 Wireless LAN PC Card** (Wi-Fi) et **Xircom CardBus Ethernet 100 + Modem 56** (registre `SOFTWARE\…\NetworkCards`) |
| Q14 — IP / MAC | **192.168.1.111** / **00:10:A4:93:3E:09** |
| Q15 — NIC utilisée pour Look@LAN | **Xircom** (OUI `00:10:A4` = Xircom, les 3 premiers octets de la MAC) |

![irunin.ini : IP, MAC, host, user](images/13-looklan-ip-mac.png)

![Cartes réseau dans le registre](images/16-cartes-reseau.png)

**Méthode à retenir :** les **3 premiers octets d'une adresse MAC** (l'OUI) identifient le fabricant via la base IEEE. La carte **Compaq WL110** est l'adaptateur **Wi-Fi** — celui qui a servi à intercepter le trafic sans fil.

### Q28-Q30 — Corbeille et fichiers supprimés

La corbeille XP (`RECYCLER\S-1-5-21-…-1003`, le SID de Mr. Evil) contient `Dc1.exe`→`Dc4.exe`, `desktop.ini` et l'index `INFO2`.

| Q | Réponse |
|---|---|
| Q28 — Exécutables dans la corbeille | **4** (`Dc1.exe` à `Dc4.exe`) |
| Q29 — Vraiment supprimés ? | **Non** — mis à la corbeille = déplacés + renommés, donc récupérables |
| Q30 — Fichiers déclarés supprimés par le système | **3** (réponse officielle NIST) |

> **Écart méthodologique à signaler :** le nœud *File Views → Deleted Files* d'Autopsy affiche **365** (File System) / **1371** (All). Ce nombre est bien plus grand que le **3** du corrigé officiel, parce qu'Autopsy compte **tous** les enregistrements MFT marqués supprimés (y compris fichiers système, temporaires, orphelins et entrées carvées), alors que la réponse NIST vise les fichiers « réellement » supprimés par l'utilisateur. La différence illustre un point clé : **un chiffre brut d'outil n'est pas une réponse** — il faut savoir ce que l'outil compte et le confronter au périmètre de la question.

Le fichier **`INFO2`** révèle les **noms d'origine** des 4 exécutables : `lalsetup250.exe` (Look@LAN), `netstumblerinstaller_0_4_0.exe`, `WinPcap_3_01_a.exe`, `ethereal-setup-0.10.6.exe` → ce sont **les installeurs de ses outils de sniffing/wardriving**, installés depuis le Bureau puis jetés. Corroboration directe de la Q16.

![INFO2 : noms d'origine des installeurs supprimés](images/14-corbeille-info2.png)

> **Rappel de cours (vs SP14) :** XP utilise `RECYCLER\<SID>` + `Dc<n>.<ext>` + index `INFO2` ; Vista et + utilisent `$Recycle.Bin\<SID>` + paires `$I`/`$R`. Même principe, deux formats.

### Q31 — Scan antivirus de l'image

**Démarche forensique :** l'image `.E01` est **montée en lecture seule** avec FTK Imager (*File → Image Mounting → Block Device / Read Only*), ce qui expose la partition NTFS en lecteur **`F:`** sans risque de modifier la preuve. Un scan Windows Defender à la demande est lancé en CLI :

```powershell
& "$env:ProgramFiles\Windows Defender\MpCmdRun.exe" -Scan -ScanType 3 -File F:\
```
```
Scanning F:\ found 20 threats.
Cleaning started...
Cleaning failed.
CmdTool: Failed with hr = 0x80070013.
```

**Q31 → Oui, l'ordinateur contient des logiciels malveillants.** Le `Cleaning failed (0x80070013 = support protégé en écriture)` est **attendu et souhaitable** : l'image étant en lecture seule, l'antivirus ne peut ni nettoyer ni mettre en quarantaine → **l'intégrité de la preuve est préservée** (on ne « soigne » jamais une pièce à conviction).

![Montage de l'image en lecture seule (FTK Imager), partition NTFS → F:](images/19-q31-montage-ftk.png)

Les menaces proviennent du répertoire d'attaque de Mr. Evil (`F:\My Documents\`), organisé par phase (`FOOTPRINTING / ENUMERATION / EXPLOITATION / COMMANDS`) :

| Catégorie | Exemples détectés |
|---|---|
| Dump de mots de passe | `pwdump.exe`, `pwdump2/3`, `lsadump2`, `123 Write All Stored Passwords` |
| Accès distant / backdoors | `NetBus 1.70`, `nc.exe` (Netcat), `Hk`, `sechole`, `GetAdmin` |
| Scan / énumération | `SuperScan`, `enum`, `Legion`, `Brutus`, `whois` |
| Cassage | `John the Ripper` (`john.exe`), keygens |
| **Déni de service (archive)** | **`unix_hack.tgz`** → `trinux_dist/DoS/{jolt, winnuke, spring}` |

![Résultat du scan : fichiers malveillants sous F:\My Documents\…](images/20-q31-scan-fichiers.png)

**Lecture critique (indispensable) — deux pièges relevés :**

1. **Toutes les détections ne viennent pas de l'image.** `Get-MpThreatDetection` affiche **tout l'historique** de la machine d'analyse. Les chemins `C:\Users\analyste\Desktop\be_output\winpe_carved\…` sont **nos propres fichiers carvés des SP20/21** (bulk_extractor / PhotoRec), **pas** ceux du suspect. Seules les détections sous **`F:`** sont pertinentes pour l'affaire. (La détection `HackTool:Win32/Mimikatz` en est un indice flagrant : mimikatz n'existait pas en 2004 → c'est notre propre outil de SP10, carvé puis re-scanné.)

2. **Les noms de familles sont anachroniques.** `Cerber`, `Nemty`, `AgentTesla`, `Emotet`, `BitRAT`, `Rustock`… sont des malwares **postérieurs à 2004**. Un moteur **moderne** (signatures 2026) qui scanne une image de 2004 **réétiquette** de vieux motifs d'octets avec des noms de familles actuelles — les suffixes `!MTB` / `!MSR` / `!pz` trahissent des détections **ML / heuristiques / cloud**, non déterministes. **Conclusion :** les fichiers sous `F:` *sont* bien des outils offensifs (cohérents avec le reste de l'enquête), mais **le nom de menace donné par l'AV n'est pas une vérité historique** — il faut raisonner sur la nature du fichier, pas sur l'étiquette.

![Noms de menaces (Get-MpThreat) — à interpréter avec recul](images/21-q31-scan-menaces.png)

### Analyse du registre en ligne de commande (hors-ligne)

Autopsy n'affiche pas directement certaines valeurs du registre (date d'install, fuseau, arrêt, comptes). Méthode employée (CLI, hors-ligne) :

1. **Extraire** la ruche voulue depuis Autopsy (clic droit → *Extract File* sur `WINDOWS\system32\config\{SOFTWARE,SYSTEM,SAM}`).
2. **Monter** la ruche sans toucher au système analysé : `reg load HKLM\Offline<X> C:\Cases\hives\<RUCHE>`.
3. **Lire** avec `reg query`, puis `reg unload` pour nettoyer.

**Q3 — Date d'installation** (`SOFTWARE\Microsoft\Windows NT\CurrentVersion\InstallDate`, un timestamp Unix) :
```
InstallDate = 0x41252e3b  →  2004-08-19 22:48:27 UTC
```
![Registre CurrentVersion : InstallDate, RegisteredOwner](images/15-registre-install-owner.png)

**Q4 — Fuseau horaire** (`SYSTEM\ControlSet001\Control\TimeZoneInformation`) : `StandardName = Central Standard Time`, `Bias = 0x168` (360 min = UTC−6).
![TimeZoneInformation](images/17-fuseau-horaire.png)

**Q8 — Dernier arrêt** (`SYSTEM\ControlSet001\Control\Windows\ShutdownTime`, un FILETIME 8 octets little-endian) : `C4FC00074D8CC401` → `0x01C48C4D0700FCC4` → **2004-08-27 15:46:33 UTC**.
![ShutdownTime converti](images/18-dernier-arret.png)

> **Leçon forensique majeure (contrôle de cohérence) :** une première lecture de l'octet donnait une date d'arrêt au **27 octobre 2004** — or le portable a été **saisi le 20 septembre 2004**. Une date d'extinction *postérieure* à la saisie est **impossible** → cela a révélé une **erreur de lecture d'un octet** (`8C` lu `BC`). Toujours **recouper une date avec le contexte de l'affaire**.

**Q9 — Nombre de comptes** (`SAM\Domains\Account\Users\Names`) : lecture refusée (**Access is denied**) car la ruche **SAM** n'est lisible que par le compte SYSTEM — la même protection que **mimikatz** devait contourner en SP10. D'après l'analyse standard : **5 comptes** (Administrator, Guest, HelpAssistant, SUPPORT_388945a0, Mr. Evil), à confirmer avec un parseur SAM (RegRipper `samparse`) ou le corrigé NIST.

## Problèmes rencontrés

- **Conflit de dossier à la création du case** : l'image était dans `C:\Cases\HackingCase`, le même chemin que le case voulait utiliser → séparé en mettant le case dans `C:\Autopsy\` (bonne pratique de toute façon).
- **Métadonnées de case corrompues** (`.aut` illisible) après une première création interrompue → suppression du dossier et recréation propre.
- **Keyword Search sans index** : premier message « No files were indexed » car le module n'avait pas indexé → relancé seul via clic droit sur la source → *Run Ingest Modules* → *Keyword Search* (indexation Solr, l'étape la plus longue).
- **Plantage d'Autopsy** (consommation mémoire Solr sur VM) → le case étant sauvegardé sur disque, réouverture via *Open Recent Case* sans rien reperdre.
- **Fuseau horaire d'affichage** : laissé sur GMT+1 (fuseau de l'analyste) → les horodatages s'affichent en « WAT », alors que la machine est en **Central (UTC−6)**, soit **7 h d'écart**. Pour un affichage exact des dates, régler la source Autopsy sur « Central ».
- **Ruche SAM illisible** (`Access is denied`) même en administrateur : c'est la protection normale du SAM (lisible par SYSTEM seulement). Contournable par prise de possession de la clé hors-ligne ou par un parseur dédié (RegRipper).
- **Erreur de lecture d'un octet** du `ShutdownTime` détectée par contrôle de cohérence (date postérieure à la saisie, cf. Q8).

## Limites et réflexion critique

- **Faux positifs** : l'*Email Parser* a remonté des adresses (`iversen@…`, `schemers@stanford.edu`) issues d'un fichier `README.VMS` de documentation logicielle, **pas** des contacts réels du suspect. Une adresse trouvée dans un fichier n'est pas une adresse utilisée — il faut interpréter la source (même réflexe qu'en SP21 bulk_extractor).
- **Catalogue ≠ abonnement** pour les newsgroups (voir plus haut).
- Autopsy **automatise** beaucoup, mais la valeur ajoutée de l'analyste reste **l'interprétation** : relier `drwtsn32.log`, les outils installés, le répertoire d'attaque et la capture `interception` en **un récit cohérent et étayé**.

## Vérification avec le corrigé officiel NIST

Les **31 questions** ont été traitées, puis **confrontées au corrigé officiel** (`cfreds-archive.nist.gov/images/TestAnswers.pdf`). Les réponses concordent. Quelques points méritaient une correction ou une nuance, conservés ici car ils sont instructifs :

| Question | Ce que montre le recoupement |
|---|---|
| **Q4 (fuseau)** | La zone est *Central Standard Time*, mais l'**heure d'été était active** → le corrigé répond **UTC−5 (CDT)**, pas −6. La zone « standard » ≠ le décalage réellement appliqué. |
| **Q7 (domaine)** | Le domaine/groupe de travail s'appelle **`Evil`** (et non « aucun »). |
| **Q8 (arrêt)** | Erreur d'un octet détectée par **contrôle de cohérence** (une extinction *après* la saisie est impossible), puis corrigée. |
| **Q12 (preuve)** | Le corrigé cite `irunin.ini` (Look@LAN) ; notre `drwtsn32.log` est une **2ᵉ preuve indépendante** du même fait. |
| **Q30 (supprimés)** | Autopsy affiche 365/1371 (tout le MFT marqué supprimé) ; le corrigé vise **3** fichiers. Un chiffre d'outil doit être interprété. |
| **Q31 (antivirus)** | La question demande de **lancer un antivirus** sur l'image, pas de lister un AV installé. Réponse : **oui, des virus sont présents** (voir ci-dessous). |

Le reste (OS, propriétaire, comptes, outils, email, NNTP, mIRC, interception…) est **conforme au premier coup**.

## Conclusion

À partir d'une simple image disque, l'enquête établit une chaîne de preuves complète : **Greg Schardt est bien « Mr. Evil »** (`irunin.ini` + `drwtsn32.log`), la machine est **équipée et organisée pour le hacking** (outils installés + répertoire d'attaque structuré + arsenal offensif confirmé par le scan antivirus), et elle a **réellement servi à intercepter le trafic d'une victime** (capture `interception` révélant une session Hotmail mobile et ses cookies d'authentification). Les **31 questions** sont traitées et **recoupées avec le corrigé officiel NIST**.

Au-delà des réponses, cette SP a surtout mis en pratique la **posture critique** de l'analyste : ne pas confondre un **catalogue** et un **abonnement** (newsgroups), un **chiffre d'outil** et la **réponse à la question** (fichiers supprimés), l'**étiquette d'un antivirus** et la **réalité historique** (familles anachroniques), ni les **artefacts de son propre poste d'analyse** et ceux de la **preuve** (fichiers carvés sur `C:`). C'est exactement ce qu'un centre d'investigation numérique comme le CNIN attend : des conclusions **étayées, datées et questionnées**, pas une sortie d'outil prise pour argent comptant.
