# SP 25 — Journaux d'événements Windows

**Bloc 4 — Artefacts Windows** · Système : Windows 10 (VM VMware, compte `analyste`)
**Outil :** `Get-WinEvent` (PowerShell, CLI)

> Séquence d'extension (hors TP d'origine). Thème directement relié à l'expérience SIEM (Wazuh/ELK).

---

## 1. Objectif

Exploiter les journaux d'événements Windows pour reconstituer des actions clés d'une enquête : création de
comptes, connexions réussies et échouées (brute‑force), et vérification de l'**intégrité des journaux**
(effacement). Le tout en ligne de commande avec `Get-WinEvent`.

## 2. Notion : les journaux `.evtx` et les Event IDs

Windows journalise ses événements dans des fichiers `.evtx` (`C:\Windows\System32\winevt\Logs\`), répartis
en **canaux** : **Security** (connexions, comptes, privilèges), **System** (services, pilotes),
**Application**. Chaque événement porte un **Event ID**. Les plus utiles en DFIR :

| ID | Canal | Signification |
|---|---|---|
| 4624 / 4625 | Security | connexion **réussie** / **échouée** |
| 4634 / 4647 | Security | déconnexion |
| 4720 | Security | **compte utilisateur créé** |
| 4726 / 4732 | Security | compte supprimé / ajouté à un groupe |
| 4688 | Security | création de processus (si audité) |
| 4672 | Security | connexion avec privilèges élevés |
| 7045 | System | **nouveau service installé** (persistance) |
| 1102 | Security | **journal Security effacé** (anti‑forensique) |

## 3. Manipulations

### 3.1 Canaux et création de comptes (4720)

```powershell
Get-WinEvent -ListLog Security, System, Application | Format-Table LogName, RecordCount, IsEnabled
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720} | Select-Object TimeCreated, Id, Message
```

Résultat : le journal **Security** contient **13 256** événements. L'ID **4720** retrouve **toutes les
créations de comptes** de la VM, datées :

- `12/09 23:40:18` → **Jean** (créé en SP 15, l'horodatage coïncide avec le `runas`),
- `12/07 13:35` → **Francine** (créée en SP 10),
- `12/01` → comptes initiaux.

On relie ainsi **chaque compte à sa date de création exacte** — essentiel pour repérer un **compte ajouté
par un attaquant** (porte dérobée).

![Canaux + créations de comptes (4720)](images/01-canaux-4720.png)

### 3.2 Connexions échouées (4625) et détection de brute‑force

On simule d'abord 3 tentatives de connexion avec un mauvais mot de passe, puis on les lit :

```powershell
1..3 | ForEach-Object { net use \\127.0.0.1\IPC$ /user:Jean mauvaisMDP 2>$null }

Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 5 |
  Select-Object TimeCreated, Id, @{N='Compte';E={$_.Properties[5].Value}}
```

Résultat : les 3 échecs sur **Jean** apparaissent à `11:10:14`, `11:10:16`, `11:10:18` (nos tentatives),
plus deux échecs plus anciens sur `analyste`.

> **Lecture SIEM :** une **rafale de 4625** rapprochés sur un même compte = signature d'une **attaque par
> force brute**. C'est exactement le type de corrélation qu'on met en règle dans un SIEM (Wazuh/ELK).

### 3.3 Intégrité des journaux (1102)

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=1102} -ErrorAction SilentlyContinue |
  Select-Object TimeCreated, Id
```

Résultat : **aucun événement** → le journal Security n'a **jamais été effacé** (intégrité confirmée).

![Connexions échouées (4625) + contrôle 1102](images/02-4625-1102.png)

## 4. Analyse

- Les journaux ont reconstitué des faits datés : **qui a été créé** (4720 → Jean, Francine), **quelles
  connexions ont échoué** (4625 → brute‑force simulé). C'est la matière première d'une **timeline** d'intrusion.
- **Le paradoxe du 1102 :** effacer le journal Security est **lui‑même journalisé**. Un attaquant qui vide
  les logs laisse donc l'événement **1102**, qui survit au nettoyage et **trahit** la tentative de
  dissimulation (avec sa date). Un **trou** dans la numérotation des événements est un autre indice. Ici,
  l'absence de 1102 confirme l'intégrité.
- Corrélation typique d'enquête : **4625** répétés (brute‑force) → **4624** (la connexion qui finit par
  réussir) → **4720/4732** (compte créé / élevé en privilèges) → **7045** (service de persistance). On
  reconstruit la chaîne d'attaque.

## 5. Limites

- Certains événements ne sont journalisés que si l'**audit est activé** (ex. 4688 création de processus,
  désactivé par défaut) → en entreprise on durcit la politique d'audit au préalable.
- Les journaux ont une **taille maximale** (rotation) : les événements anciens sont écrasés. Un attaquant
  peut aussi **remplir** le journal pour pousser les traces hors fenêtre, ou l'**effacer** (1102).
- `Get-WinEvent` lit le journal **vivant** ; sur une image disque on analyse les `.evtx` extraits (avec
  `wevtutil`, Event Log Explorer, ou en les important).
- Horodatages dépendants de l'horloge système (cf. SP 15).

## 6. Problèmes rencontrés

- Aucun. Lecture directe en PowerShell administrateur ; les 4625 ont été générés volontairement pour la
  démonstration (`net use` avec mot de passe erroné).

## 7. Conclusion

`Get-WinEvent` a permis de reconstituer, en CLI, la création des comptes (4720), la détection d'un
brute‑force (4625) et le contrôle d'intégrité des journaux (1102). Ces artefacts, au cœur de la réponse à
incident, prolongent naturellement une approche SIEM. La suite du portfolio passera à une **enquête
complète** (Autopsy) qui agrège registre, exécution, logs et fichiers sur une même affaire.
