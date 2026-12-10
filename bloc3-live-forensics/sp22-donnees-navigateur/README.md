# SP 22 — Analyse de données de navigateur (Firefox)

**Bloc 3 — Live Forensics** · Système : Kali Linux (VM VMware) · Navigateur : **Firefox‑ESR**
**Outil :** `sqlite3` (CLI) — en remplacement de MZHistoryView / MZCookiesView / SQLiteViewer (graphiques)

---

## 1. Objectif

Analyser **manuellement** les fichiers de données d'un navigateur (historique, favoris, cookies) sans
passer par l'interface du navigateur ni par un visualiseur graphique. C'est la compétence nécessaire
lorsqu'on dispose d'une **image disque** et pas d'un système vivant.

## 2. Notion : où Firefox stocke ses traces

Firefox range tout dans un **profil** : `~/.mozilla/firefox/<alea>.default-esr/`. Les données sont des
**bases SQLite** :

| Fichier | Contenu |
|---|---|
| `places.sqlite` | **historique, favoris, téléchargements** |
| `cookies.sqlite` | cookies |
| `formhistory.sqlite` | saisies de formulaires |
| `favicons.sqlite` | icônes / cache d'icônes |

Dans `places.sqlite`, les tables clés sont **`moz_places`** (toutes les URLs connues),
**`moz_historyvisits`** (chaque visite horodatée) et **`moz_bookmarks`** (favoris, liés à `moz_places`
par `fk`).

## 3. Manipulations

### 3.1 Localiser le profil

```bash
ls -d ~/.mozilla/firefox/*.default*
ls -lh ~/.mozilla/firefox/*/places.sqlite
```

Deux profils présents ; l'actif est `2xr2bhgs.default-esr` (Kali utilise **Firefox‑ESR**, donc
`default-esr` et non `default-release`). `places.sqlite` y fait 5 Mo, modifié à l'instant de la navigation.

![places.sqlite localisé](images/01-places-sqlite.png)

### 3.2 Travailler sur une copie (réflexe forensique)

```bash
cp ~/.mozilla/firefox/2xr2bhgs.default-esr/places.sqlite ~/places_copie.sqlite
sqlite3 ~/places_copie.sqlite ".tables"
```

On ne requête **jamais l'original** : on en fait une copie. `.tables` révèle le schéma
(`moz_places`, `moz_historyvisits`, `moz_bookmarks`, `moz_origins`…).

### 3.3 Historique

```bash
sqlite3 -header -column ~/places_copie.sqlite \
"SELECT datetime(last_visit_date/1000000,'unixepoch') AS derniere_visite, visit_count AS nb, url \
FROM moz_places WHERE last_visit_date IS NOT NULL ORDER BY last_visit_date DESC LIMIT 20;"
```

Point technique : `last_visit_date` est en **microsecondes depuis le 1ᵉʳ janvier 1970** (format PRTime de
Firefox) ; `datetime(.../1000000,'unixepoch')` le convertit en date lisible. Résultat : l'historique
complet avec, pour chaque URL, la **dernière visite** et le **nombre de visites** — par ex. les dashboards
de la stack de sécurité (`falco`, `GVM:9392`, `zabbix:8081`, `prometheus:9091`) et `web.whatsapp.com`.

![Tables + historique converti](images/02-tables-historique.png)

### 3.4 Favoris + volume

```bash
sqlite3 -header -column ~/places_copie.sqlite \
"SELECT b.title, p.url FROM moz_bookmarks b JOIN moz_places p ON b.fk = p.id \
WHERE b.type = 1 ORDER BY b.dateAdded DESC LIMIT 15;"

sqlite3 ~/places_copie.sqlite "SELECT count(*) FROM moz_places;"
```

Favoris = ceux par défaut de Kali (Exploit‑DB, Google Hacking DB, Kali Docs, OffSec…). Total :
**417 URLs** dans `moz_places`.

![Favoris + total d'URLs](images/03-favoris-total.png)

## 4. Analyse

- `places.sqlite` reconstitue une **chronologie de navigation** : quelles URLs, quand, combien de fois.
  C'est une source centrale pour établir l'activité d'un utilisateur et la corréler à d'autres artefacts
  (téléchargements, cookies, cache).
- Le `visit_count` et le `last_visit_date` permettent de distinguer une visite **unique/accidentelle**
  d'une consultation **répétée**.
- La requête SQL directe donne un **contrôle total** (filtres par date, par domaine, recherche de termes),
  là où un visualiseur graphique impose sa présentation.

## 5. Intérêt de savoir lire ces fichiers

Sur une **image disque** (pas de navigateur lancé), ou sur un profil copié depuis un scellé, l'analyse
manuelle SQLite est **la seule option** : aucun outil graphique n'est nécessaire, et la méthode est
**reproductible et documentable** (chaque requête est tracée). C'est aussi ce qui permet de retrouver des
entrées qu'une interface masque (historique « effacé » mais encore présent dans les pages SQLite non
compactées, via `pragma` ou carving).

## 6. Limites

- Firefox **verrouille** `places.sqlite` tant qu'il est ouvert (mode WAL) → fermer le navigateur ou copier
  d'abord (ce qu'on a fait).
- Un historique « supprimé » via l'interface retire les lignes, mais des traces peuvent subsister dans les
  pages libérées de la base (analyse plus poussée nécessaire).
- Les horodatages dépendent de l'horloge système au moment des visites (cf. importance de l'heure de
  référence, SP 15).

## 7. Problèmes rencontrés

- Profil `default-release` inexistant sur Kali (c'est **Firefox‑ESR** → `*.default-esr`). Résolu en listant
  tous les profils avec `~/.mozilla/firefox/*/places.sqlite`.

## 8. Conclusion

L'analyse manuelle de `places.sqlite` avec `sqlite3` a reconstitué l'historique (daté), les favoris et le
volume de navigation, sans aucun outil graphique. Cette compétence est essentielle pour l'analyse d'images
disque. **La SP 22 clôt le bloc 3 (Live Forensics)**, qui a couvert l'acquisition des données volatiles et
non‑volatiles, la capture et l'analyse de la mémoire vive (Volatility, PhotoRec, bulk_extractor) et les
artefacts de navigateur.
