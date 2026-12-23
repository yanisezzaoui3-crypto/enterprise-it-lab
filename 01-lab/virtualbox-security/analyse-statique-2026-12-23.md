# Analyse statique de fichier — session du 23 décembre 2026

**Statut :** exercice guidé, en cours.

## 1. Objectif

Identifier le format et l'empreinte d'un fichier de provenance non vérifiée, puis examiner ses premiers octets sans l'exécuter. Distinguer intégrité, identification et sécurité.

## 2. Environnement et isolation

- Hôte : Windows 11 ; Kali Linux sous WSL pour les opérations de lecture.
- Laboratoire : VirtualBox, VM Windows 11 `LAB-SECURITY-VBOX`, 12 Gio de RAM, 6 vCPU.
- Un instantané existant est visible ; sa configuration n'est pas encore validée comme référence propre.
- Dossiers partagés absents, presse-papiers partagé et glisser-déposer désactivés.
- Réseau désactivé selon la manipulation demandée ; absence de connexion indiquée par Windows invité. Vérifier séparément l'état de tous les adaptateurs ainsi que l'USB et créer un nouvel instantané de référence.

![Configuration : aucun dossier partagé](captures/04-dossiers-partages.webp)

*Capture 1 — La liste des dossiers partagés ne contient aucun dossier configuré.*

![Bureau Windows dans VirtualBox avec icône d'absence de connexion](captures/05-bureau-hors-connexion.webp)

*Capture 2 — Démarrage de Windows invité confirmé ; l'icône réseau indique une absence de connexion. Ce seul indicateur ne démontre pas une isolation complète.*

WSL conserve un accès aux fichiers Windows : il ne constitue pas un bac à sable pour exécuter des programmes inconnus. VirtualBox ne garantit pas non plus une isolation absolue.

## 3. Identification de l'échantillon

Le fichier étudié est un document `.torrent` de 329 502 octets (environ 321 Kio). L'onglet des propriétés Windows ne présente aucune signature numérique ; cela ne permet pas de conclure à sa sécurité. Les métadonnées référencent d'autres fichiers, que l'on n'a pas téléchargés ni exécutés au cours de cet exercice.

Les commandes ci-dessous sont transcrites avec un chemin fictif pour ne pas exposer le nom de compte, la provenance ou le nom du fichier.

## 4. Manipulations et résultats

### 4.1 — Calculer le SHA-256

```bash
sha256sum "/chemin/vers/echantillon.torrent"
```

Empreinte obtenue :

```text
0e46b01617f14740bf47da34d7330f6c750601d9fd497201935430a7eb5a00cc
```

- Hachage : opération qui calcule une empreinte.
- SHA-256 : algorithme de hachage cryptographique (256 bits).
- Hash : résultat, représenté ici par 64 caractères hexadécimaux.

Renommer un fichier ne change pas son empreinte si son contenu reste identique. L'empreinte peut servir à vérifier l'intégrité par comparaison à une référence de confiance ; elle ne prouve pas que le fichier est sain.

### 4.2 — Identifier le format réel

```bash
file "/chemin/vers/echantillon.torrent"
```

Résultat : `BitTorrent file`. Le format détecté est cohérent avec l'extension, sans conclusion d'innocuité.

### 4.3 — Inspection hexadécimale

L'outil `xxd` était initialement absent (message `Command 'xxd' not found`). Installation puis relance réussies :

```bash
sudo apt install xxd
xxd -l 128 "/chemin/vers/echantillon.torrent"
```

Extrait des premiers octets (avant les valeurs de connexion) :

```text
00000000: 6438 3a61 6e6e 6f75 6e63 65  d8:announce
```

- À gauche : offset en octets.
- Au centre : représentation hexadécimale des octets.
- À droite : caractères ASCII affichables.
- Exemple : `64` en hexadécimal = `01100100` en binaire = `d` en ASCII.

Le champ `announce` est cohérent avec le format bencode utilisé par BitTorrent. Des adresses de trackers sont présentes, dont des adresses UDP ; elles ne sont pas reproduites ici. Aucun tracker n'a été contacté par ces commandes.

## 5. Résultat et limites

L'exercice montre trois techniques complémentaires de lecture statique. Les données référencées n'ont pas été inspectées ; il n'est pas possible de conclure à la présence ou à l'absence de malware. Aucune analyse comportementale n'a été réalisée.

## 6. Compétences pratiquées

- Revue des paramètres de virtualisation et de séparation hôte/invité.
- Commandes Linux : `pwd`, `sha256sum`, `file`, `xxd`.
- Notions de hachage, intégrité, données binaires, hexadécimal et ASCII.
- Documentation des résultats, d'une erreur d'outil absent et de ses limites.

Prochaines étapes : consolider ces manipulations sans assistance sur des fichiers de test autorisés, terminer la vérification du laboratoire et poursuivre l'analyse défensive.

[Retour au laboratoire VirtualBox](README.md).
