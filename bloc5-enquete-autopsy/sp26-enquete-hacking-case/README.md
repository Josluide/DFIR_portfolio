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
| Q5 — Propriétaire enregistré | **Greg Schardt** | idem (champ *Owner*) |
| Q6 — Nom de l'ordinateur | **N-1A9ODN6ZXK4LQ** | idem (champ *Name*) |
| Q10 — Compte principal | **Mr. Evil** | profil `Documents and Settings\Mr. Evil` |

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

### Q16 — Les outils de hacking

| Programme | Fonction |
|---|---|
| **Ethereal 0.10.6** | Sniffer réseau (l'ancêtre de Wireshark) |
| **WinPcap 3.01** | Pilote de capture de paquets |
| **Network Stumbler 0.4.0** | Détection de réseaux Wi-Fi (wardriving) |
| **Cain & Abel v2.5** | Cassage de mots de passe / ARP poisoning |
| **Look@LAN 2.50** | Scanner / cartographie réseau |
| **Anonymizer Bar 2.0** | Anonymisation de la navigation |

![Programmes installés : Ethereal, WinPcap, NetStumbler, Cain, Look@LAN…](images/05-logiciels-hacking.png)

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

- **Q26 — Service d'email web : Yahoo! Mail**
- **Q27 — Yahoo enregistre les emails sous `ShowLetter[N].htm`** (dans *Temporary Internet Files*)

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

## Problèmes rencontrés

- **Conflit de dossier à la création du case** : l'image était dans `C:\Cases\HackingCase`, le même chemin que le case voulait utiliser → séparé en mettant le case dans `C:\Autopsy\` (bonne pratique de toute façon).
- **Métadonnées de case corrompues** (`.aut` illisible) après une première création interrompue → suppression du dossier et recréation propre.
- **Keyword Search sans index** : premier message « No files were indexed » car le module n'avait pas indexé → relancé seul via clic droit sur la source → *Run Ingest Modules* → *Keyword Search* (indexation Solr, l'étape la plus longue).
- **Plantage d'Autopsy** (consommation mémoire Solr sur VM) → le case étant sauvegardé sur disque, réouverture via *Open Recent Case* sans rien reperdre.
- **Fuseau horaire d'affichage** : laissé sur GMT+1 (fuseau de l'analyste) → les horodatages s'affichent en « WAT ». Le vrai fuseau de la machine (US) fait partie des questions encore à traiter (Q4) ; à corriger ensuite dans les réglages de la source pour un affichage exact.

## Limites et réflexion critique

- **Faux positifs** : l'*Email Parser* a remonté des adresses (`iversen@…`, `schemers@stanford.edu`) issues d'un fichier `README.VMS` de documentation logicielle, **pas** des contacts réels du suspect. Une adresse trouvée dans un fichier n'est pas une adresse utilisée — il faut interpréter la source (même réflexe qu'en SP21 bulk_extractor).
- **Catalogue ≠ abonnement** pour les newsgroups (voir plus haut).
- Autopsy **automatise** beaucoup, mais la valeur ajoutée de l'analyste reste **l'interprétation** : relier `drwtsn32.log`, les outils installés, le répertoire d'attaque et la capture `interception` en **un récit cohérent et étayé**.

## Questions restantes (à compléter)

Cette enquête sera complétée par : Q3 (date d'installation), Q4 (fuseau horaire), Q7 (domaine), Q8 (dernière date d'arrêt), Q9 (nombre de comptes) — toutes issues du **registre** ; Q13-Q15 (carte réseau, adresse MAC, NIC via Look@LAN) ; Q21-Q22 (paramètres et canaux **mIRC**) ; Q28-Q30 (corbeille et fichiers supprimés) ; Q31 (antivirus). Un **corrigé officiel NIST** existe et servira de vérification finale.

## Conclusion

À partir d'une simple image disque, l'enquête établit une chaîne de preuves complète : **Greg Schardt est bien « Mr. Evil »** (drwtsn32.log), la machine est **équipée et organisée pour le hacking** (6 outils + répertoire méthodologique), et elle a **réellement servi à intercepter le trafic d'une victime** (capture `interception` révélant une session Hotmail mobile et ses cookies d'authentification). Les éléments matériels corroborent l'accusation initiale. Autopsy a permis de passer de l'artefact isolé à une **investigation forensique aboutie**, directement transposable aux missions d'un centre d'investigation numérique.
