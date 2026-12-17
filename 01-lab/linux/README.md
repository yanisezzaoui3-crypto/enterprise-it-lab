# Linux sur PC — démarrage et permissions

**Session rapportée le 17 décembre 2026 — Fab Lab**  
**État :** notions comprises avec accompagnement, pratique à consolider.

## Situation et objectif

Comprendre le démarrage d'un PC et les droits d'accès sous Linux avant d'aborder les outils de Kali Linux. La séance a permis de réussir un démarrage sur PC et d'aborder le principe du boot, d'après le retour de l'apprenant. La distribution démarrée, le mode BIOS/UEFI et le support utilisé ne sont pas précisés.

## 1. Démarrage d'un ordinateur (boot)

Séquence simplifiée d'un démarrage Linux classique :

```text
Mise sous tension → firmware BIOS/UEFI → chargeur de démarrage
                 → noyau Linux → système d'initialisation → session utilisateur
```

- BIOS/UEFI : initialise le matériel et sélectionne une cible de démarrage.
- Chargeur de démarrage (par exemple GRUB) : charge le noyau dans une configuration classique.
- Noyau (kernel) : gère les ressources matérielles et permet au système de fonctionner.
- Système d'initialisation (souvent systemd) : lance les services du système.

Cette séquence est un rappel théorique, pas une identification de la configuration du PC utilisé. À vérifier sur une machine Linux autorisée, sans modifier le firmware ni les disques.

## 2. Permissions Linux

Les trois catégories sont le propriétaire du fichier (user/owner), le groupe associé (group), et les autres utilisateurs (other).

| Droit | Signification sur un fichier | Binaire | Valeur |
|---|---|---|---:|
| r | Read : lecture | 100 | 4 |
| w | Write : écriture | 010 | 2 |
| x | Execute : exécution | 001 | 1 |
| - | Droit absent | bit à 0 | 0 pour ce droit |

Chaque triplet est représenté par trois bits et un chiffre octal : `rwx = 111₂ = 7`, `r-x = 101₂ = 5`, `r-- = 100₂ = 4`.

Exemple : `-rwxr-xr--` → fichier ordinaire (`-`), propriétaire `7`, groupe `5`, autres `4` → `754`.

Sur un répertoire, les droits ont un sens différent : `r` permet d'en lister les entrées, `w` permet d'en modifier les entrées sous réserve des autres droits nécessaires, et `x` permet de le traverser.

## 3. Travaux pratiques à réaliser (non validés)

Dans le dossier personnel d'une machine de test, sans sudo et sans toucher aux fichiers système :

1. Créer un dossier d'exercice neuf avec `mktemp -d "$HOME/linux-permissions.XXXXXX"` ; entrer dans le dossier affiché.
2. Créer un fichier avec `touch test.txt`, puis examiner ses droits et son propriétaire avec `ls -l test.txt`.
3. Avant chaque modification, prédire le résultat, appliquer la commande puis vérifier avec `stat -c '%A %a %U %G' test.txt`.

| Commande à tester | Résultat attendu |
|---|---|
| `chmod 640 test.txt` | `-rw-r-----` |
| `chmod 754 test.txt` | `-rwxr-xr--` |
| `chmod u-x test.txt` (après 754) | `-rw-r-xr--` (654) |

Pour le démarrage, consulter `uname -r` (version du noyau), puis comparer le rôle du firmware, du chargeur et du noyau. L'observation du mode de démarrage et des journaux sera un exercice séparé.

## 4. Progression et répétition

| Compétence | État |
|---|---|
| Démarrer un PC et comprendre le principe du boot | Démarrage rapporté ; explication à consolider |
| Identifier user/group/other | Notion abordée ; test autonome à faire |
| Lire r/w/x et associer les bits à 4/2/1 | Compréhension déclarée ; conversions à répéter |
| Appliquer chmod et vérifier le résultat | À démontrer par un TP |
| Administration Linux et commandes réseau sur Kali | À développer |

Plan : révision courte, prédiction du résultat, manipulation, vérification, correction, puis nouvelle répétition à J+1, J+3 et J+7. Une compétence sera considérée comme acquise lorsque l'exercice pourra être reproduit et expliqué sans aide.

Sources de travail à consulter sur Linux : `man chmod`, `man ls`, `man stat`, `man bootup` (si disponible), et la [documentation Kali Linux](https://www.kali.org/docs/).

**Preuves et limites :** compte rendu de l'apprenant ; aucune capture ni sortie de terminal fournie pour cette séance. Les commandes et résultats ci-dessus constituent des exercices proposés et non des résultats observés.

**Prochaine action :** reproduire le TP permissions, une commande à la fois, puis consigner les résultats réels.

## 5. Kali Linux sous WSL 2 — 17 décembre 2026

Bureau XFCE lancé avec succès après installation de Kali, Win-KeX et XFCE, puis diagnostic accompagné d’une incompatibilité de Win-KeX 3.1.5 avec TigerVNC 1.16.2. Un correctif local et réversible a conservé TLSVnc et limité l’écoute à localhost. La capture confirme l’affichage du bureau ; une erreur du service de notifications XFCE reste à résoudre. Les exercices de cybersécurité ne sont pas encore validés.

![Bureau Kali Linux sous WSL 2 après dépannage](kali-wsl-2026-12-17.webp)

Références : [documentation Win-KeX](https://www.kali.org/docs/wsl/win-kex/) et [diagnostic de compatibilité publié par Micheal Garner](https://michealgarner.co.uk/blog/win-kex-stopped-working-after-an-upgrade-tigervnc-116-rejects-vencrypt/).
