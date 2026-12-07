# SP 11 — Casser le mot de passe de fichiers protégés

**Bloc :** 2 — Méthodes anti-forensiques
**Environnement :** VM Kali Linux (VMware)
**Outils :** Hashcat, `zip2john` / `pdf2john` / `rar2john`, 7-Zip, Ghostscript (`ps2pdf`), qpdf, rar, wordlist rockyou
**Date :** 7 décembre 2026

[← Retour au bloc 2](../README.md)

---

## 1. Objectif

Comprendre comment un fichier protégé par mot de passe peut être attaqué : extraire l'empreinte du mot de passe du fichier, puis la casser avec Hashcat par dictionnaire. Observer que chaque format a son propre **mode Hashcat**.

## 2. Notions

- **Un fichier protégé ne contient pas le mot de passe.** Le logiciel en **dérive une clé** (par une fonction de dérivation comme PBKDF2) qui chiffre le contenu, et stocke une petite valeur de vérification : un **hash**, avec un **sel** et un **nombre d'itérations**.
- **Attaque en deux temps :**
  1. **Extraire** ce hash du fichier avec un outil `*2john` (`zip2john`, `pdf2john`, `rar2john`, `office2john`…).
  2. **Le tester** contre une liste de mots de passe (wordlist) avec Hashcat.
- **Mode Hashcat :** chaque format utilise un algorithme différent, désigné par un numéro (`-m`). Il se lit dans la **signature** du hash (`$zip2$`, `$pdf$`, `$rar5$`, `$office$`…).
- **Fonction de dérivation lente et salée :** contrairement à NTLM ([SP 10](../sp10-hash-ntlm/README.md)), ces formats ralentissent volontairement chaque essai. La seule vraie protection reste **la force du mot de passe**.

Le TP fournit `files_with_pass.zip`, non disponible ici. L'exercice « avancé » proposé par le TP a donc été réalisé : **créer soi-même les fichiers protégés puis les casser**. Mot de passe commun : `soleil` (présent dans rockyou).

## 3. ZIP (WinZip AES) — mode 13600

```bash
echo "Contenu confidentiel du ZIP." > secret.txt
7z a -tzip -psoleil -mem=AES256 zip_protege.zip secret.txt
zip2john zip_protege.zip > zip.hash
grep -oP '\$zip2\$.*\$/zip2\$' zip.hash > zip_hc.hash   # Hashcat ne veut que la partie $zip2$...$/zip2$
hashcat -m 13600 -a 0 zip_hc.hash rockyou.txt
hashcat -m 13600 zip_hc.hash --show
```

![Hashcat ZIP, démarrage](images/01-zip-hashcat-debut.png)
![ZIP cassé](images/02-zip-cracked.png)

Résultat : `soleil`, trouvé en **1 s** à ~6 200 essais/s.

## 4. PDF (Acrobat X, AES-256) — mode 10700

Création d'un PDF (Ghostscript) puis chiffrement (qpdf) :
```bash
ps2pdf doc.ps doc.pdf
qpdf --encrypt soleil soleil 256 -- doc.pdf pdf_protege.pdf
pdf2john pdf_protege.pdf > pdf.hash
grep -oP '\$pdf\$[^:]*' pdf.hash > pdf_hc.hash
hashcat -m 10700 -a 0 pdf_hc.hash rockyou.txt
hashcat -m 10700 pdf_hc.hash --show
```

![Hashcat PDF, démarrage](images/03-pdf-hashcat-debut.png)
![PDF cassé](images/04-pdf-cracked.png)

Résultat : `soleil`, trouvé en **3 s** à ~2 100 essais/s. Hashcat identifie « PDF 1.7 Level 8 (Acrobat 10-11) ».

## 5. RAR (RAR5) — mode 13000

```bash
rar a -psoleil rar_protege.rar secret_rar.txt
rar2john rar_protege.rar > rar.hash
grep -oP '\$rar5\$[^:]*' rar.hash > rar_hc.hash
hashcat -m 13000 -a 0 rar_hc.hash rockyou.txt
hashcat -m 13000 rar_hc.hash --show
```

![Hashcat RAR, démarrage](images/05-rar-hashcat-debut.png)
![RAR cassé](images/06-rar-cracked.png)

Résultat : `soleil`, trouvé en **6 s** à ~850 essais/s.

## 6. Tableau des modes Hashcat

Les formats Office n'ont pas été cassés faute de LibreOffice sur la VM (voir *Limites*), mais la méthode est identique : `office2john fichier > h.hash`, puis Hashcat avec le mode correspondant.

| Fichier | Extracteur | Signature du hash | Mode Hashcat | Cassé ici |
|---|---|---|---|---|
| ZIP (AES) | `zip2john` | `$zip2$` | **13600** | Oui (`soleil`) |
| PDF (Acrobat X+) | `pdf2john` | `$pdf$5*6*…` | **10700** | Oui (`soleil`) |
| RAR5 | `rar2john` | `$rar5$` | **13000** | Oui (`soleil`) |
| Word (2013+) | `office2john` | `$office$*2013*` | 9600 | Non (méthode décrite) |
| Excel (2013+) | `office2john` | `$office$*2013*` | 9600 | Non |
| PowerPoint (2013+) | `office2john` | `$office$*2013*` | 9600 | Non |

Repères : Office 2007 → 9400, Office 2010 → 9500, Office 2013+ → 9600 ; PDF 1.4-1.6 → 10400/10500/10600, PDF 1.7 niv. 8 → 10700 ; RAR3 → 12500, RAR5 → 13000 ; ZIP PKZIP (ancien) → 17200/17210.

## 7. Analyse

- **La vitesse révèle la qualité du chiffrement.** NTLM se testait à des milliards par seconde (SP 10) ; ici, de 6 200 (ZIP) à 850 (RAR5) essais par seconde. Ces formats emploient une dérivation de clé **lente et salée**, conçue pour freiner les attaques par force brute et empêcher les rainbow tables.
- **La protection n'a pourtant pas tenu.** `soleil` est dans rockyou : un mot de passe faible tombe en quelques secondes, quel que soit le soin du chiffrement. Un mot de passe long et aléatoire, absent des wordlists, aurait résisté.
- **Le format compte peu, le mot de passe fait tout.** La seule différence entre les fichiers est le mode Hashcat ; la réussite dépend de la présence du mot de passe dans la liste.
- **En investigation :** retrouver le hash d'un fichier protégé et le soumettre à Hashcat est une démarche courante pour accéder à une pièce chiffrée. Côté défense, cela justifie des mots de passe longs et uniques, car un fichier « protégé » par un mot de passe faible ne l'est pas réellement.

## 8. Limites

- `*2john` ajoute le nom du fichier autour du hash ; Hashcat exige uniquement la partie signée (d'où le `grep -oP`).
- Une attaque par dictionnaire ne trouve qu'un mot de passe **présent dans la wordlist**.
- Les fichiers Office n'ont pas pu être créés sur la VM Kali (LibreOffice absent) ; leur mode est documenté mais non exécuté.
- La ressource `files_with_pass.zip` du TP n'étant pas disponible, des fichiers équivalents ont été créés.

## 9. Problèmes rencontrés

| Problème | Solution |
|---|---|
| Hashcat : *Token length exception* sur la sortie de `zip2john` | Isoler la partie `$zip2$…$/zip2$` avec `grep -oP` |
| LibreOffice ne produit pas de PDF | PDF créé avec Ghostscript (`ps2pdf`) puis chiffré avec `qpdf` |
| `soffice` / `libreoffice` absents de la VM | Fichiers Office non créés ; modes documentés dans le tableau |

## 10. Conclusion

Trois fichiers protégés (ZIP, PDF, RAR) ont été créés puis cassés avec Hashcat, chacun avec son mode (13600, 10700, 13000), tous révélant le mot de passe `soleil` en quelques secondes. Ces formats chiffrent sérieusement leur contenu avec une dérivation de clé lente et salée, bien plus robuste qu'NTLM, mais cela ne protège en rien un mot de passe faible. La conclusion rejoint la SP 10 : la sécurité d'un fichier protégé repose entièrement sur un mot de passe long, unique et imprévisible.
