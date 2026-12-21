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

6. Après un avertissement d'ouverture de l'ISO répété, redémarrage de l'hôte et association directe de l'ISO au lecteur DVD virtuel via PowerShell. Le lecteur SCSI affiche un média ISO.
7. Configuration de l'ordre de démarrage sur le DVD et activation du TPM virtuel avec PowerShell ; les commandes n'ont pas affiché d'erreur.
8. Premier démarrage : l'UEFI Hyper-V a indiqué que le chargeur du DVD n'avait pas démarré. Après redémarrage de la VM et tentative d'appuyer sur Entrée pendant la séquence de démarrage, l'écran de sélection de la langue de l'installateur Windows 11 est apparu. Le chargement du programme d'installation est confirmé, pas encore l'installation complète.

## Commandes utilisées pendant la session

```powershell
Get-PSDrive -PSProvider FileSystem
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
virtmgmt.msc
```

Les commandes de gestion des fonctionnalités Windows nécessitent un terminal administrateur.

Pour le lecteur DVD, l'ordre de démarrage et le TPM virtuel :

```powershell
Get-VMDvdDrive -VMName "LAB-SECURITY"
$dvd = Get-VMDvdDrive -VMName "LAB-SECURITY"
Set-VMFirmware -VMName "LAB-SECURITY" -FirstBootDevice $dvd
Set-VMKeyProtector -VMName "LAB-SECURITY" -NewLocalKeyProtector
Enable-VMTPM -VMName "LAB-SECURITY"
vmconnect.exe localhost LAB-SECURITY
```

## Configuration

| Paramètre | Valeur | État |
|---|---|---|
| Hyperviseur | Hyper-V | Activé, gestionnaire ouvert |
| Machine virtuelle | LAB-SECURITY | Créée |
| Génération | 2 | Confirmée |
| RAM | 12 Go | Affichée dans les paramètres |
| CPU virtuel | 8 vCPU | Affiché dans les paramètres ; ajustement si nécessaire |
| Stockage | VHDX dynamique, maximum 250 Go | Capacité de 250 Go confirmée dans l'installateur |
| Réseau de test | Déconnecté | Sélection observée dans l'assistant ; à vérifier avant test |
| Système invité | Windows 11 x64, français | ISO téléchargée, SHA-256 vérifié ; installation en cours, 10 % observés |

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
- [x] Confirmer la capacité du disque virtuel : 250 Go.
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

**Démarrage réussi de l'ISO :** l'assistant Windows 11 affiche la sélection de la langue dans la fenêtre de connexion à LAB-SECURITY. C'est la preuve du chargement du programme d'installation.

![Installateur Windows 11 dans la VM](captures/03-demarrage-iso-windows11.webp)

**Choix de l'installation :** l'option « Installer Windows 11 » est sélectionnée dans l'assistant de la VM. L'avertissement de suppression doit être accepté uniquement dans cette VM dédiée, après vérification de la destination virtuelle ; la capture ne démontre pas encore que l'installation a été effectuée.

![Choix de l'installation de Windows 11](captures/04-option-installation.webp)

**Vérification du support d'installation :** l'assistant affiche un seul disque virtuel de 250 Go entièrement non alloué, conforme à la configuration prévue.

![Disque virtuel de 250 Go](captures/05-disque-virtuel-250-go.webp)

**Installation lancée :** l'écran de progression indique 10 %. La VM doit redémarrer automatiquement ; le premier accès au bureau reste à confirmer.

![Installation de Windows 11 en cours](captures/06-installation-en-cours.webp)

## Documentation de référence

- [Installation d'Hyper-V — Microsoft Learn](https://learn.microsoft.com/fr-fr/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v)
- [Créer une machine virtuelle — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-machine-in-hyper-v)
- [ISO Windows 11 — Microsoft](https://www.microsoft.com/fr-fr/software-download/windows11)

