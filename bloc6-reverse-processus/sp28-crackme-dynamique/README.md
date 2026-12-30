# SP 28 — Reverse engineering : analyse dynamique d'un binaire

> Deuxième face du reverse : au lieu de **lire** le code, on **exécute** le programme dans un environnement maîtrisé et on **observe/modifie** son comportement. Compétence clé pour forcer un malware à révéler ce qu'il fait.

## Objectif

Sur les mêmes binaires-exercices que la SP 27, démontrer deux techniques d'analyse dynamique en CLI sous Kali :
1. **Intercepter** les appels de bibliothèque avec `ltrace` pour récupérer un secret.
2. **Contourner** une vérification de mot de passe à l'exécution avec le débogueur `gdb`.

## Outils et environnement

| Élément | Détail |
|---|---|
| Machine | Kali Linux (VM), tout en CLI |
| Outils | **`ltrace`** (trace des appels de bibliothèque), **`gdb`** (débogueur) |

> ⚠️ **Règle d'or :** l'analyse dynamique **exécute** le code. Avec un vrai malware, elle se fait **toujours** en VM isolée, snapshot pris au préalable, réseau maîtrisé.

## Partie 1 — `ltrace` : intercepter `strcmp`

`ltrace` affiche chaque **appel de fonction de bibliothèque** avec ses arguments et sa valeur de retour.

```bash
ltrace ./crackme test
# strcmp("test", "S3cr3t_CNIN!")  = 33
```

**Le mot de passe apparaît en clair**, sans aucun désassemblage : `ltrace` a capturé les **deux arguments** de `strcmp`.

![ltrace révèle le mot de passe via strcmp](images/01-ltrace-strcmp-motdepasse.png)

En testant plusieurs saisies, on comprend la logique : **`strcmp` renvoie 0 si les chaînes sont identiques** :

| Saisie | Appel | Retour | Résultat |
|---|---|---|---|
| `test` | `strcmp("test","S3cr3t_CNIN!")` | 33 | refusé |
| `bien` | `strcmp("bien","S3cr3t_CNIN!")` | 15 | refusé |
| `S3cr3t_CNIN!` | `strcmp(…,…)` identiques | **0** | ✅ autorisé |

![ltrace : strcmp renvoie 0 quand c'est le bon mot de passe](images/02-ltrace-strcmp-retour-zero.png)

### La limite de `ltrace`

Sur `crackme2` (comparaison **caractère par caractère**, sans `strcmp`) :

```bash
ltrace ./crackme2 'test'
# strlen("test")  = 4
# (aucun strcmp, aucun mot de passe)
```

![ltrace ne voit que strlen sur crackme2](images/03-ltrace-crackme2-strlen-seul.png)

`ltrace` ne voit **que les appels de bibliothèque**. La comparaison « faite main » (`cmp` internes) lui est **invisible**. Il faut descendre d'un niveau : `gdb`.

## Partie 2 — `gdb` : contourner la vérification

**Notions :** un **breakpoint** fige l'exécution à une instruction ; les **registres** sont les mémoires du CPU (`rax`, `al`, `rip`/`pc`) ; `pc` (program counter) = l'instruction suivante. On peut **lire et modifier** registres et flux en direct.

```
gdb -q ./crackme2
break main
run wrongpass
disassemble main
```

Le désassemblage (adresses réelles en mémoire, gdb désactivant l'ASLR) confirme la série de `cmp` et situe la **branche « succès »** (le `lea` chargeant `[+] Acces autorise !`) à **`main+162`**.

![gdb disassemble main (début)](images/04-gdb-disassemble-main.png)

![gdb disassemble main (comparaisons)](images/05-gdb-disassemble-cmp.png)

`main` étant à `0x555555555159`, la branche succès est à `0x159 + 0xA2 = 0x5555555551fb`. On **force le program counter** pour y sauter, en passant **par-dessus toutes les comparaisons** :

```
set $pc = 0x5555555551fb
continue
```

Résultat : **`[+] Acces autorise !`** alors que le programme a été lancé avec `wrongpass`.

![gdb : contournement réussi, accès autorisé avec un mauvais mot de passe](images/06-gdb-bypass-acces-autorise.png)

## Problèmes rencontrés

- Les adresses sont en **PIE** (position-independent) : elles ne sont connues qu'une fois le binaire chargé. On lit donc l'adresse réelle **dans gdb** (`disassemble` après `run`), gdb désactivant l'ASLR pour la session → adresses stables.

## Limites et réflexion critique

- **Statique vs dynamique sont complémentaires :** `ltrace` est redoutable quand la logique passe par des fonctions standard (`strcmp`, `fopen`, `connect`…), mais **aveugle** quand elle est codée à la main → `gdb`/désassemblage prennent le relais.
- Le **contournement** montre qu'une vérification **purement locale** est défaite par qui contrôle le processus. D'où, dans les vraies protections, des **contrôles d'intégrité** et une logique côté serveur.
- Côté DFIR : ces techniques servent surtout à **forcer un malware à révéler son comportement** (déchiffrement de chaînes, C2 contacté…), en environnement **isolé**.

## Conclusion

On a extrait un secret sans désassembler (`ltrace`), constaté ses limites, puis **neutralisé une protection à l'exécution** (`gdb`). Combinées à l'analyse statique de la SP 27, ces compétences couvrent les deux approches fondamentales du reverse engineering appliqué à l'investigation numérique.
