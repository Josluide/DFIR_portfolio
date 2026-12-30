# SP 27 — Reverse engineering : analyse statique d'un binaire

> Premier contact avec le **reverse engineering** : comprendre ce que fait un programme **sans son code source**, uniquement à partir du binaire exécutable, **sans l'exécuter**. Compétence clé pour l'analyse de malware.

## Objectif

Sur un binaire-exercice (« crackme ») compilé localement — donc **sans aucun danger** —, retrouver le **mot de passe** attendu par le programme en utilisant uniquement les outils d'**analyse statique** de Kali, en ligne de commande.

## Outils et environnement

| Élément | Détail |
|---|---|
| Machine | Kali Linux (VM), tout en CLI |
| Compilateur | `gcc` (Debian 14.3.0) |
| Outils | `file`, `strings`, `objdump`, **radare2** |

> **Note pédagogique :** le binaire est un crackme écrit et compilé par nos soins. L'intérêt n'est pas le secret du mot de passe (connu puisqu'on écrit le code) mais la **méthode d'extraction depuis le binaire** — exactement le travail d'un analyste face à un programme inconnu.

## Rappel de notion — analyse statique

Un programme, pour vérifier un mot de passe, doit **comparer** la saisie à la bonne valeur ; celle-ci est donc **forcément présente dans le binaire**. L'analyse statique consiste à la retrouver :
- **`file`** : type réel du binaire (ELF/PE, 32/64 bits, *stripped* ou non).
- **`strings`** : toutes les chaînes lisibles (URLs, IP, messages, clés…). Premier réflexe.
- **`objdump` / `radare2`** : **désassemblage** — traduire le code machine en **assembleur** lisible.

## Déroulé et résultats

### Cas 1 — secret en clair (`crackme`)

```bash
file crackme
# ELF 64-bit LSB pie executable, x86-64 ... dynamically linked ... not stripped
strings crackme
```

`strings` révèle **directement** le mot de passe, et les fonctions importées (`printf`, `puts`, **`strcmp`**) :

![strings révèle le mot de passe S3cr3t_CNIN!](images/01-crackme-strings-motdepasse.png)

```bash
./crackme 'S3cr3t_CNIN!'
# [+] Acces autorise !
```

![Accès autorisé avec le mot de passe trouvé](images/02-crackme-acces-autorise.png)

**Leçons :**
- `not stripped` = le binaire a gardé ses **symboles** (noms de fonctions) → plus lisible.
- La présence de **`strcmp`** dans les imports = indice fort : le programme **compare deux chaînes** → c'est là que se joue la vérification.
- **Morale sécurité :** un secret codé en dur se trouve en 2 secondes avec `strings`. C'est le premier geste face à un malware (chercher URLs/IP/clés).

### Cas 2 — secret masqué (`crackme2`)

Ici le mot de passe est vérifié **caractère par caractère** (pas de chaîne contiguë). `strings` ne le trouve plus en bloc :

```bash
strings crackme2 | grep -F 'H4cK!'   # ne remonte rien
```

Curiosité instructive : les caractères **fuient quand même** de façon éparse (`<HuMH`, `<4u>`, `<cu/`, `<Ku`) car les octets ASCII des `cmp` sont collés à des opcodes lisibles.

![Les caractères fuient dans strings de façon dispersée](images/03-crackme2-strings-fuite.png)

Pour lire **proprement**, on **désassemble** `main` :

```bash
objdump -d -M intel crackme2 | sed -n '/<main>:/,/^$/p'
```

On repère la série de comparaisons, chaque valeur immédiate étant un **code ASCII** :

| Adresse | Instruction | Caractère |
|---|---|---|
| `cmp rax,0x5` | longueur attendue | **5** |
| `cmp al,0x48` | `0x48` | `H` |
| `cmp al,0x34` | `0x34` | `4` |
| `cmp al,0x63` | `0x63` | `c` |
| `cmp al,0x4b` | `0x4b` | `K` |
| `cmp al,0x21` | `0x21` | `!` |

Après chaque `cmp`, un `jne` saute vers la branche d'échec. Motif récurrent : `movzx eax,BYTE PTR [rax]` (charge un caractère) → `cmp al,0x..` → `add rax,1` (caractère suivant).

![objdump : la suite de cmp avec les codes ASCII](images/04-crackme2-objdump-cmp.png)

![objdump : suite des comparaisons et branches](images/05-crackme2-objdump-suite.png)

**Mot de passe reconstitué depuis le seul binaire : `H4cK!`**, confirmé :

```bash
python3 -c "print(bytes([0x48,0x34,0x63,0x4b,0x21]).decode())"   # H4cK!
./crackme2 'H4cK!'   # [+] Acces autorise !
```

![Accès autorisé crackme2](images/07-crackme2-acces-autorise.png)

### Le même travail avec radare2

```
r2 crackme2
aaa      # analyse automatique
s main   # se positionner sur main
pdf      # désassembler la fonction
```

radare2 **annote directement les caractères ASCII** à côté des `cmp` (`; 'H'`, `; '4'`…), **résout les chaînes** (`[+] Acces autorise !`) et dessine les **flèches de saut** → beaucoup plus lisible qu'`objdump`. C'est l'outil standard des analystes.

![radare2 pdf : cmp annotés en ASCII + flux](images/06-crackme2-radare2-pdf.png)

## Problèmes rencontrés

- Le caractère `!` déclenche l'expansion d'historique de bash → toujours utiliser des **guillemets simples** : `./crackme 'H4cK!'`.

## Limites et réflexion critique

- `strings` est puissant mais **bruyant** : il remonte aussi les chaînes du runtime (`Usage: …`, messages d'erreur). Un filtre mal choisi (ex. `grep pass`) matche `mot_de_passe` → **faux positif**. Il faut cibler (`grep -F` sur la valeur exacte).
- L'analyse statique **ne nécessite jamais d'exécuter** le binaire = la plus **sûre** face à un vrai malware.
- Un vrai malware **chiffre/obfusque** ses chaînes : `strings` ne suffit plus, d'où le désassemblage (SP 27) puis l'analyse dynamique (SP 28).

## Conclusion

À partir d'un simple exécutable, on a retrouvé la logique de vérification et le secret attendu **sans le code source**, avec une montée en puissance progressive : `file` → `strings` → `objdump` → `radare2`. C'est le socle du triage de binaires inconnus en investigation numérique.
