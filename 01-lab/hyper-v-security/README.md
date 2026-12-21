# Laboratoire de sécurité défensive — Hyper-V

**Session : 21 décembre 2026 — En cours**

## Objectif

Créer une machine virtuelle Windows dédiée à l'étude de la virtualisation, de l'isolation et de l'analyse défensive de fichiers. Le but est de comprendre les mécanismes de sécurité, de reproduire les manipulations et de documenter les résultats, sans exposer le système principal ni publier de fichiers suspects.

## Manipulations réalisées

1. Vérification de l'espace de stockage avec PowerShell : environ 727 Go libres ont été affichés sur le volume système.
2. Vérification de la fonctionnalité Hyper-V. Une première commande a échoué faute d'élévation ; elle a été relancée dans un terminal administrateur et a indiqué `Disabled`.
3. Activation d'Hyper-V et ouverture du gestionnaire.
4. Création de l'ordinateur virtuel `LAB-SECURITY`, de génération 2. Sa présence dans le gestionnaire et son état arrêté ont été constatés.
5. Téléchargement de l'image ISO officielle de Windows 11 x64, en français, lancé depuis le site Microsoft. Le premier essai était un assistant de mise à jour et non une ISO ; le bon format a ensuite été sélectionné. Le téléchargement s'est terminé et l'empreinte SHA-256 calculée a correspondu à celle publiée par Microsoft pour le français 64 bits.

## Commandes utilisées pendant la session

```powershell
Get-PSDrive -PSProvider FileSystem
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
virtmgmt.msc
```

Les commandes de gestion des fonctionnalités Windows nécessitent un terminal administrateur.

## Configuration

| Paramètre | Valeur | État |
|---|---|---|
| Hyperviseur | Hyper-V | Activé, gestionnaire ouvert |
| Machine virtuelle | LAB-SECURITY | Créée |
| Génération | 2 | Confirmée |
| RAM | 12 Go | Affichée dans les paramètres |
| CPU virtuel | 8 vCPU | Affiché dans les paramètres ; ajustement si nécessaire |
| Stockage | VHDX dynamique, maximum 250 Go | Valeur cible, à vérifier |
| Réseau de test | Déconnecté | Sélection observée dans l'assistant ; à vérifier avant test |
| Système invité | Windows 11 x64, français | ISO téléchargée, SHA-256 vérifié ; installation à réaliser |

## Architecture cible

```text
PC hôte Windows
└── Hyper-V
    └── LAB-SECURITY (Windows invité)
        ├── Disque virtuel VHDX
        ├── Réseau déconnecté pendant l'analyse
        └── Point de contrôle propre avant les expériences
```

Un environnement virtuel n'est pas une garantie absolue de sécurité. Il faut désactiver les partages de fichiers, le presse-papiers, les redirections de périphériques et l'accès réseau pendant les essais, éviter les comptes personnels et maintenir l'hôte à jour. Aucun fichier suspect ne doit être exécuté sur l'hôte.

## Prochaines étapes

- [x] Vérifier le stockage disponible et l'état d'Hyper-V.
- [x] Créer la VM de génération 2.
- [x] Vérifier l'intégrité SHA-256 de l'ISO officielle.
- [ ] Vérifier les ressources attribuées restantes (notamment le VHDX).
- [ ] Installer Windows dans la VM, appliquer les mises à jour avant tout essai et vérifier le TPM virtuel et le démarrage sécurisé.
- [ ] Vérifier l'isolation réseau et l'absence de redirections de l'hôte.
- [ ] Créer un point de contrôle de référence.
- [ ] Réaliser des exercices défensifs avec des fichiers de test autorisés et documenter les observations.
- [ ] Rédiger un rapport d'analyse : méthodologie, preuves, résultats, limites et recommandations.

## Limites et état des résultats

Il s'agit d'un journal de configuration, pas encore d'un audit terminé. Aucun résultat d'analyse ni constat de compromission n'a été établi dans cette VM. Un test négatif ne démontre pas qu'un programme est sûr.

## Captures utiles

**Activation d'Hyper-V :** le gestionnaire est accessible sur l'hôte.

![Gestionnaire Hyper-V ouvert](captures/01-hyper-v-gestionnaire.webp)

**Configuration réseau proposée dans l'assistant :** la carte réseau est non connectée. L'absence de connexion devra être à nouveau contrôlée avant les tests.

![Sélection réseau non connecté](captures/02-reseau-deconnecte.webp)

## Documentation de référence

- [Installation d'Hyper-V — Microsoft Learn](https://learn.microsoft.com/fr-fr/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v)
- [Créer une machine virtuelle — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-machine-in-hyper-v)
- [ISO Windows 11 — Microsoft](https://www.microsoft.com/fr-fr/software-download/windows11)

