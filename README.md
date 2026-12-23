# Enterprise IT Lab

Portfolio d'apprentissage orienté **support informatique, systèmes, réseau, automatisation et cybersécurité défensive**.

## Objectif

Construire progressivement des compétences techniques vérifiables et documenter chaque étape sur GitHub.

Le dépôt suit une progression simple :

1. consolider les bases déjà pratiquées ;
2. construire un laboratoire informatique ;
3. apprendre l'administration Windows/Linux et le réseau ;
4. automatiser avec PowerShell et Python ;
5. progresser vers la cybersécurité défensive.

## État actuel

### 00 — Foundations
Consolidation des expériences déjà réalisées avant le démarrage du laboratoire :

- Python débutant ;
- Git et GitHub ;
- Windows et PowerShell ;
- diagnostic système ;
- outils IA utilisés dans un environnement de développement.
- [portes logiques AND, OR, XOR et NOT : MAÎTRISÉ](00-foundations/portes-logiques-binaires.md) — tables de vérité A, B, S apprises le 30 octobre 2026.
- [CodinGame Fall 2026 et IA locale Ollama / OpenCode](00-foundations/codingame-ia-locale-2026.md) — journal du 3 novembre 2026, progression guidée et vérifications restantes.

### 01 — IT Lab
La construction du laboratoire est maintenant planifiée et documentée :

- [Feuille de route du laboratoire](01-lab/README.md)
- [Architecture cible](01-lab/architecture.md)
- [Raspberry Pi 5 : premier démarrage réussi de Raspberry Pi OS (6 novembre 2026)](01-lab/raspberry-pi/README.md) — dépannage des supports USB/microSD, diagnostic PowerShell/DiskPart, bureau graphique vérifié sur écran externe ; publication des deux nouvelles photos encore à finaliser. [Serveur Paper : démarrage et connectivité IP documentés le 12 novembre](01-lab/raspberry-pi/minecraft-paper-lan-2026-11-12.md) ; connexion multijoueur encore à confirmer. SSH et installation de MariaDB déclarés réussis le 13 novembre ; fonctionnement de la pile web à vérifier.
- [LAB-SECURITY — laboratoire Hyper-V de sécurité défensive](01-lab/hyper-v-security/README.md) — Hyper-V activé, VM de génération 2 créée le 21 décembre 2026 ; système invité et audit à finaliser.
- [LAB-SECURITY-VBOX — laboratoire Windows et sécurité défensive](01-lab/virtualbox-security/README.md) — installation et dépannage UEFI documentés le 21 décembre ; revue d'isolation et [première analyse statique sous Kali WSL](01-lab/virtualbox-security/analyse-statique-2026-12-23.md) réalisées le 23 décembre 2026. Isolation finale et analyses comportementales à poursuivre.
- [Première VM Ubuntu avec VirtualBox](01-lab/ubuntu-tp1/README.md) — Ubuntu 24.04.5 LTS installé le 2 novembre 2026 ; premier démarrage sur le bureau confirmé, dépannage et captures documentés.

- [Linux sur PC : démarrage et permissions — session Fab Lab de décembre](01-lab/linux/README.md) — boot pratiqué selon le compte rendu ; permissions `rwx`, user/group/other et représentation binaire abordées, pratique autonome à consolider.

### 02 — Réseau

- [Premier réseau Cisco Packet Tracer : deux PC et un switch](02-reseau/01-deux-pc/README.md)
- Test PC0 vers PC1 réussi : 4 réponses sur 4, aucune perte. Configurations et captures documentées.
- [Deuxième réseau : trois PC et un switch](02-reseau/02-trois-pc/README.md) — configurations IPv4 vérifiées et pings de PC2 vers PC0 et PC1 réussis le 27 octobre 2026 (4 réponses sur 4 à chaque test).
- [Troisième réseau : deux sous-réseaux reliés par un routeur](02-reseau/03-routeur-deux-reseaux/README.md) — table de routage interprétée avec accompagnement ; pings PC0↔PC3, PC1→PC3 et PC2→PC3 réussis (4 réponses sur 4), puis trajet PC3→PC1 observé en mode Simulation le 27 octobre 2026.

### Prochaine étape
Priorité : [TP Linux sur PC](01-lab/linux/README.md), convertir les permissions et les appliquer avec `chmod`, vérifier avec `ls -l` et `stat`, puis répéter sans aide. Ensuite, consolider les commandes Linux et réseau. Le diagnostic volontaire d'adressage dans Packet Tracer et l'ajout des fichiers .pkt des exercices suivants restent à faire.

## Principe du dépôt

Chaque sujet doit montrer :

- la situation ou le problème ;
- ce qui a été testé ;
- les commandes ou outils utilisés ;
- le résultat ;
- ce qui a été compris ;
- les erreurs rencontrées et leur correction.

> Ce dépôt représente une progression d'apprentissage. Une technologie présente ici n'est pas automatiquement une technologie maîtrisée.
