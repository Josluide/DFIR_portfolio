# SP 21 — Analyse de RAM avec bulk_extractor

**Bloc 3 — Live Forensics** · Système : Windows 10 (VM VMware)
**Outil :** **bulk_extractor 2.2.0** (CLI, open source) · **Image :** `windows_ram.raw` (capture SP 18)

---

## 1. Objectif

Analyser une image RAM avec bulk_extractor pour en extraire des **artefacts** (e‑mails, URLs, domaines,
adresses IP, clés…) et comprendre son intérêt en **complément de Volatility**.

> **Ressource :** le TP fournit une image `TOR_Opened.mem` (scénario « Jason ») sur le *share*,
> indisponible ici. L'analyse est menée sur **notre propre capture** (SP 18) ; la logique d'enquête
> (retrouver un mail, des correspondants, des recherches) est transposée et expliquée.

## 2. Notion : extraction de *features*

Là où Volatility reconstruit des **objets système** (processus, sockets), bulk_extractor parcourt les
**octets bruts** avec une batterie de **scanners** et en extrait des « features » : motifs reconnaissables
(adresses e‑mail, URLs, domaines, IP, numéros de téléphone, cartes bancaires, clés AES…). Il travaille
**sans système de fichiers**, sait fouiller des zones **compressées** et produit un **fichier par type**,
accompagné d'**histogrammes** (chaque valeur triée par fréquence).

## 3. Manipulation

```powershell
cd $HOME\Desktop
Invoke-WebRequest "https://github.com/simsong/bulk_extractor/releases/download/v2.2.0/bulk_extractor64.exe" -OutFile bulk_extractor64.exe
.\bulk_extractor64.exe -o be_output windows_ram.raw
```

Le dossier de sortie (`-o be_output`) ne doit pas exister à l'avance. Scan des 5,3 Go en **~39 min** :

```
Total MB processed: 5679
Overall performance: 2.398 MBytes/sec (2.398 MBytes/sec/thread)
Total email features found: 2306
*** More time spent waiting for workers. You need a faster CPU or more cores…
```

![Scan terminé](images/01-scan-termine.png)

> **Performance :** la VM n'ayant **qu'un seul CPU** (`thread_count: 1`), le scan est lent (~2,4 Mo/s).
> bulk_extractor est massivement parallèle ; sur une station multi‑cœurs, le même scan prend quelques
> minutes. À prévoir pour les grosses images.

## 4. Résultats

bulk_extractor a généré un **fichier par type de feature** plus les histogrammes et des fichiers carvés :

![Fichiers de features](images/02-feature-files.png)

Artefacts notables :

- **`aes_keys.txt` (59 Ko)** : des **clés de chiffrement AES** retrouvées en mémoire — illustration directe
  du fait que la RAM contient les secrets cryptographiques (cf. SP 18).
- **`packets.pcap`**, **`ntfsmft_carved.txt`**, **`ntfsusn_carved.txt`**, **`evtx_carved.txt`**,
  **`json.txt`**, **`windirs.txt`**, **`pii.txt`**, **`winpe.txt`** : bulk_extractor va bien au‑delà des
  fichiers (paquets réseau, fragments MFT/journal NTFS, journaux d'événements, PII…).

### 4.1 Domaines (`domain_histogram.txt`)

```
n=3374  www.microsoft.com
n=2418  www.w3.org
n=1776  cr.m365copilotapp.svc.cloud.microsoft
n=1168  www.4399.com
n=1102  www.bing.com
n=585   www.r-studio.com
n=503   github.com
```

Trace marquante : **`www.r-studio.com` (585×)** = empreinte réelle de mon activité, j'ai utilisé R‑Studio en
SP 9. L'essentiel du reste est Microsoft/navigateur, cohérent avec une image saine.

### 4.2 URLs (`url_histogram.txt`)

URLs Microsoft/Copilot/Bing, schémas `w3.org`, OCSP/CRL (vérification de certificats). Rien de suspect.

### 4.3 E‑mails (`email_histogram.txt`)

```
n=230  jake@alogicalparadox.com
n=86   appro@openssl.org
n=20   pkiadmin@trustcentre.co.za
n=12   acraiz@suscerte.gob.ve / igca@sgdn.pm.gouv.fr / info@e-szigno.hu …
```

![Histogrammes domaines / URLs / e‑mails](images/03-histogrammes.png)

> **Interprétation indispensable :** ces adresses ne sont **pas des contacts de l'utilisateur**. Elles
> proviennent de **certificats racine** (autorités de certification) et de **logiciels embarqués**
> (`openssl.org`, `jake@alogicalparadox.com` = auteur d'une bibliothèque JS). Un analyste doit distinguer
> les artefacts **techniques** (bruit) des artefacts **d'activité** (vrais mails, vraies recherches).

## 5. Transposition au scénario d'enquête (image Tor du TP)

Sur une image piégée comme `TOR_Opened.mem`, la même méthode répondrait directement aux questions du TP :

- **Mail de Jason / ses correspondants** → `email.txt` et `email_histogram.txt` (adresses les plus
  fréquentes = interlocuteurs).
- **Objets des conversations / recherches suspectes** → `url_searches.txt` (requêtes de recherche
  extraites) et le contexte autour de chaque feature dans `url.txt`.
- **Preuves d'usage de Tor** → domaines en `.onion` et URLs/artefacts liés au navigateur Tor dans
  `domain.txt` / `url.txt`.

## 6. Analyse — bulk_extractor vs Volatility

| | Volatility | bulk_extractor |
|---|---|---|
| Approche | Reconstruit des **objets système** (process, réseau) | Ratisse des **features textuelles** (mails, URLs, clés) |
| Dépend du profil/symboles | Oui | Non |
| Fragmentation | Gérée via structures noyau | Insensible (scan brut), même sur zones compressées |
| Attribution à un process | Oui (PID) | Non |
| Usage | Qui tourne, quoi est connecté | Quels contenus/indices textuels sont présents |

→ **Complémentarité** : Volatility dit *qui fait quoi*, bulk_extractor dit *quels indices textuels* sont en
mémoire. Volatility seul aurait pu **manquer** des e‑mails/URLs résiduels que bulk_extractor exhume.

## 7. Limites

- **Volume et bruit** : des milliers de features, en grande partie techniques (certificats, logiciels). Le
  tri et l'interprétation sont la vraie charge de travail.
- **Pas d'attribution** : aucune feature n'est reliée à un processus ; pour cela, recouper avec Volatility.
- **Performance** : très lent sur 1 CPU (~39 min pour 5,3 Go).
- Image saine → pas de scénario criminel réel à dérouler ; la partie enquête est transposée.

## 8. Problèmes rencontrés

- Aucun blocage technique. Scan long à cause du CPU unique de la VM (documenté).

## 9. Conclusion

bulk_extractor a extrait de l'image RAM un large éventail d'artefacts (domaines, URLs, e‑mails, **clés
AES**, paquets réseau, fragments NTFS), dont une **trace réelle d'activité** (`r-studio.com`). Associé à
Volatility, il complète l'analyse mémoire en révélant les **indices textuels** qu'une analyse par objets
système ne montre pas. La SP 22 clôturera le bloc 3 sur l'analyse des **données de navigateur**.
