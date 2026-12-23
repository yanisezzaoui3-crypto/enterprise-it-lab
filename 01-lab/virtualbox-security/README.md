# Laboratoire de sécurité défensive — VirtualBox

**Sessions : 21 et 23 décembre 2026 — En cours**

## Objectif

Reproduire le laboratoire Windows de sécurité défensive avec Oracle VirtualBox, automatiser le provisionnement et diagnostiquer les problèmes de virtualisation. L'ancienne VM Hyper-V est conservée ; ses fonctionnalités et WSL2 ne sont pas désactivées.

## Provisionnement PowerShell

- Installation de VirtualBox 7.2.24 depuis WinGet ; l'intégrité de l'installateur a été vérifiée par WinGet et l'installation a réussi.
- Création et enregistrement de `LAB-SECURITY-VBOX` avec `VBoxManage` ; création du disque VDI dynamique et montage du support d'installation automatique.
- Réutilisation de l'ISO officielle Windows 11 vérifiée pendant le [laboratoire Hyper-V](../hyper-v-security/README.md). Le programme a identifié Windows 11 Professionnel en français, build 26300.9457, index 6.
- Lancement de l'installation automatisée avec un compte local dédié ; aucun compte personnel n'est requis dans cette VM de test. L'accès au bureau de Windows 11 a ensuite été observé.

```powershell
winget install --id Oracle.VirtualBox -e
$vb = "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe"
& $vb list vms
& $vb showvminfo "LAB-SECURITY-VBOX" --machinereadable
```

| Paramètre | Configuration |
|---|---|
| RAM | 12 Go |
| Processeur | 6 vCPU |
| Disque virtuel | VDI dynamique, maximum 250 Gio |
| Firmware | EFI, clés Secure Boot configurées |
| TPM | 2.0 demandé |
| Graphismes | VBoxSVGA, 128 Mio, accélération 3D désactivée |
| Réseau | NAT temporaire pendant la préparation de l'invité propre |
| Partages | Presse-papiers et glisser-déposer désactivés ; vérifier l'absence de dossiers partagés et de redirections avant tout essai |

Les états TPM, Secure Boot et isolation devront être contrôlés après l'installation.

## Incident : écran noir au démarrage de la VM

**Symptôme.** VirtualBox indique que la VM est en fonction mais l'écran reste noir.

![Écran noir malgré l'état En fonction](captures/01-ecran-noir-uefi.webp)

**Diagnostic.** Les informations de la VM indiquent un firmware EFI, un disque connecté et le support auxiliaire d'installation monté. L'examen du journal indique que l'initialisation UEFI s'interrompt après le chargement de `PciHostBridgeDxe.efi`. Un signalement public avec une configuration proche et les mêmes dernières traces UEFI décrit un problème lorsque VirtualBox utilise l'hyperviseur Microsoft et plusieurs vCPU. Il s'agit d'une hypothèse de cause, pas d'une confirmation exhaustive du mécanisme interne sur ce PC.

```powershell
Select-String -Path "$HOME\VirtualBox VMs\LAB-SECURITY-VBOX\Logs\VBox.log" -Pattern "VERR_|NEM:|HM:|EFI:|Guru Meditation|SecureBoot" |
Select-Object -Last 30
```

**Résolution.** Après avoir constaté que la VM était bloquée avant l'installation, arrêter la VM seulement, appliquer le contournement ciblé documenté dans le ticket VirtualBox #643, puis relancer lorsque l'ancienne session a libéré son verrou.

```powershell
& $vb controlvm "LAB-SECURITY-VBOX" poweroff
& $vb setextradata "LAB-SECURITY-VBOX" "VBoxInternal/EM/ExitOptimizationEnabled" 0
& $vb getextradata "LAB-SECURITY-VBOX" "VBoxInternal/EM/ExitOptimizationEnabled"
& $vb startvm "LAB-SECURITY-VBOX" --type gui
```

La première tentative de relance a retourné `VBOX_E_INVALID_OBJECT_STATE` (session encore verrouillée). La VM a ensuite pu démarrer sans désactiver Hyper-V ni les protections de l'hôte. L'arrêt forcé est réservé à la VM bloquée ; il ne faut pas l'utiliser si une installation ou une écriture est en cours.

**Vérification.** L'interface de VirtualBox affiche désormais la progression de l'installation Windows 11 à 10 %. Le blocage d'écran noir est franchi ; le premier accès au bureau a ensuite été confirmé visuellement.

![Installation Windows 11 à 10 % après correction](captures/02-installation-reprise.webp)

La mention « Instantané 1 » est visible dans cette capture. Cet instantané intermédiaire ne constitue pas un état de référence propre.

**Premier accès au bureau (21 décembre) :** Windows 11 a démarré dans VirtualBox après l'installation automatique. L'avertissement VirtualBox concerne la capture du clavier et de la souris, pas un incident de sécurité. La touche Ctrl droite libère les périphériques pour revenir à l'hôte.

![Premier bureau Windows 11 dans VirtualBox](captures/03-premier-bureau-windows11.webp)

## Session du 23 décembre — préparation et première analyse statique

La VM a été redémarrée après revue de la configuration. Aucun exécutable inconnu n'a été lancé.

- Aucun dossier partagé configuré ; presse-papiers et glisser-déposer désactivés.
- Désactivation de l'interface réseau demandée ; l'icône d'absence de connexion est visible dans Windows invité. L'état final des quatre adaptateurs et du contrôleur USB reste à confirmer.
- Un instantané existant a été identifié ; il ne remplace pas un nouvel instantané de référence après vérification de l'isolation.
- Trois commandes d'analyse statique ont été pratiquées dans Kali WSL : `sha256sum`, `file` et `xxd`.

[Rapport de la session : analyse statique, commandes, résultats et captures](analyse-statique-2026-12-23.md).

## Précautions et suites

- [x] Installer VirtualBox et créer la VM en PowerShell.
- [x] Diagnostiquer l'écran noir et franchir le blocage UEFI.
- [x] Terminer l'installation et confirmer visuellement l'accès au bureau Windows.
- [ ] Remplacer le mot de passe temporaire du compte local : l'outil d'installation automatique a affiché ce secret dans son journal console malgré la saisie masquée. Aucun secret, fichier de réponses ou journal brut n'est publié dans ce dépôt.
- [ ] Installer les mises à jour et les outils d'analyse dans un invité propre.
- [ ] Vérifier puis désactiver la connexion réseau et toute intégration non nécessaire avec l'hôte avant les exercices ; créer un nouvel instantané de référence.
- [x] Réaliser une première lecture statique des métadonnées et documenter les résultats.
- [ ] Consolider l'analyse sur des échantillons de test inoffensifs et autorisés.

La VM est un environnement d'apprentissage, pas une garantie absolue de sécurité. Aucun exécutable suspect n'a été lancé ni déclaré sain. La première analyse statique porte uniquement sur un fichier de métadonnées.

## Références

- [Documentation officielle VBoxManage 7.2 — Oracle](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/vboxmanage.html)
- [Ticket VirtualBox #643 — blocage du démarrage UEFI avec plusieurs vCPU](https://github.com/VirtualBox/virtualbox/issues/643)
- [Cas de dépannage documenté, configuration et traces UEFI similaires](https://superuser.com/questions/1941506/why-does-my-virtualbox-vm-stay-on-a-black-screen-when-booting-the-official-windo/1941507)
