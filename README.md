# RCUL Studio — Firmwares et mises à jour

**Français** · [English](README.en.md)

> **Crédit :** le protocole **RC Universal Link (RCUL)** — *Radio Controlled Universal Link* (Lien Radio Commandé Universel) — a été créé par **[Philippe Loussouarn (RC-NAVY)](http://p.loussouarn.free.fr/)**. Voir aussi la [présentation du système BURC/RCUL sur Modelisme.com](https://www.modelisme.com/forum/threads/boitier-universel-rc.214196/) et le [projet historique ESP32-BURC-Screen](https://github.com/pierrotm777/ESP32-BURC-Screen).

Ce dépôt permet de distribuer les firmwares de la suite RCUL. La programmation et les mises à jour se font directement en USB depuis **RCUL Studio Cartes**, sans Arduino IDE ni compilation sur le PC de l'utilisateur.

Consulter le [dépôt principal RCUL Studio](https://github.com/croky-b/RCUL_STUDIO) pour l'installation de la suite, la documentation et les fichiers de fabrication.

## Première installation

### 1. Télécharger le pack correspondant à la carte

Cliquer sur la version dans le tableau. Si le navigateur affiche le contenu JSON, enregistrer le fichier en conservant son extension `.rcul-firmware.json`.

| Carte physique | Matériel du pack | Pack complet | Connexion (étape 4) |
| --- | --- | --- | --- |
| Sound & Smoke S3 | ESP32-S3 NANO N16R8 | [3.4.9](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/Sound_Smoke_S3_V3_3.4.9_complet.rcul-firmware.json) | USB natif |
| BURC | UEDX80480043E-WB-A · ESP32-S3 | [2.13.8](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/BURC_V2_2.13.8_complet.rcul-firmware.json) | BOOT manuel |
| Mini L&S | ESP32-S3 MINI N4R2 | [3.2.0](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/Mini_L_S_V3_3.2.0_complet.rcul-firmware.json) | BOOT manuel |
| Light & Servo | ESP32-WROOM-32 D1 MINI | [3.4.4](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/Light_Servo_V3_3.4.4_complet.rcul-firmware.json) | Reset automatique |
| Waveshare Servo ESP32 | ESP32 Servo Driver Expansion Board | [0.5.4](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/Waveshare_RCUL_0.5.4_complet.rcul-firmware.json) | Port USB avant BOOT |

Le pack complet contient le bootloader, la table de partitions, le fichier d’initialisation OTA (`boot_app0`) et le programme. Vérifier la référence exacte du matériel avant toute installation.

### 2. Charger le pack dans RCUL Studio Cartes

1. Débrancher moteurs, ESC, servos et autres actionneurs. Fermer Arduino IDE, les moniteurs série et toute session RCUL qui utilise le port.
2. Ouvrir [RCUL Studio](https://github.com/croky-b/RCUL_STUDIO/releases/latest) avec Chrome ou Edge. Utiliser **Cartes 0.134 ou supérieur** et un câble USB de données.
3. Dans **Mises à jour → Installer sur une nouvelle carte**, charger le fichier `*_complet.rcul-firmware.json`.
4. Sélectionner la **carte physique**. Vérifier le modèle, le processeur, la version, la capacité Flash et la mention **4 segments vérifiés**.

### 3. Choisir le mode d’installation

**Une carte achetée neuve peut déjà contenir un programme d’usine.**

> **Attention** — Les modes **Réinstallation complète** et **Nouvelle carte** effacent toute la Flash interne, y compris le programme, les réglages NVS et les fichiers internes. La carte SD externe reste intacte.

| Mode | Quand l’utiliser |
| --- | --- |
| **Réinstallation complète (effacement)** | **Mode recommandé pour une première installation si aucun contenu de la Flash n’est à conserver**, même sur une carte neuve livrée avec un programme d’usine. |
| **Nouvelle carte (zone de démarrage vierge)** | Uniquement si la zone de démarrage est vierge. Si elle contient déjà des données, l’installation est refusée avant toute écriture. |
| **Mettre à jour une carte** | Pour mettre à jour une carte RCUL déjà opérationnelle en conservant ses réglages. Sauvegarder la configuration puis choisir cette autre entrée du menu **Mises à jour**. |

### 4. Connecter la carte au port de programmation

Brancher la carte par USB. Suivre uniquement la procédure correspondant à son interface.

#### Waveshare Servo ESP32 — choisir le port avant BOOT

1. Choisir **BOOT manuel** dans Cartes.
2. Cliquer sur **Choisir le port USB** et sélectionner le port **CP2102** de la Waveshare.
3. Vérifier le modèle et cocher la confirmation d’effacement. Maintenir **BOOT / FLASH** (S1).
4. Appuyer sur **RESET / RST** (S2) puis relâcher RESET en gardant BOOT enfoncé.
5. Relâcher **BOOT** et cliquer immédiatement sur **Installer complètement**.
6. Poursuivre à la confirmation finale de l’étape 5.

> Sur cette Waveshare, garder le port CP2102 déjà sélectionné. Si le journal reste sur `Connecting...` puis affiche `Failed to connect with the device`, sélectionner de nouveau le port et refaire la séquence ci-dessus.

#### Light & Servo — ESP32-WROOM-32 D1 MINI

1. Sélectionner **Reset automatique (adaptateur USB-série)**.
2. Cliquer sur **Choisir le port USB** et sélectionner le port de la carte.
3. Passer à l’étape 5 sans appuyer sur RST. Le programmateur gère automatiquement l’entrée en mode programmation.

#### ESP32-S3 en USB natif — Sound & Smoke S3

1. Choisir **BOOT manuel (recommandé, USB natif)**.
2. Maintenir **BOOT**, appuyer sur **RESET** (EN ou RST), puis relâcher RESET.
3. Relâcher **BOOT** et attendre la détection du port de programmation.
4. Cliquer sur **Choisir le port USB** et sélectionner le port ROM, généralement **USB Serial/JTAG** (VID `303A`, PID `1001`). Éviter le port CDC/TinyUSB audio du programme existant.

#### BURC et Mini L&S

Utiliser le mode **BOOT manuel**.

### 5. Installer

Pour la Waveshare, reprendre directement au point 4 après la manipulation précédente.

1. Vérifier que le modèle physique correspond au pack.
2. Cocher la confirmation d'effacement de la Flash.
3. Cliquer sur **Installer complètement**.
4. Vérifier la dernière demande de confirmation (processeur, carte et adresse MAC ROM).
5. Attendre la fin de la programmation et la vérification des quatre segments.

Ne pas débrancher la carte pendant l'effacement, la programmation ou la vérification. RCUL Studio contrôle le processeur et la capacité physique de la Flash, puis vérifie l'intégrité de chaque segment écrit.

### 6. Débrancher et rebrancher la carte après l’installation

> **Pour les cinq cartes, effectuer une coupure complète de l’alimentation après chaque installation ou réinstallation complète.** Un simple appui sur RESET peut laisser la carte sans démarrage, même si les quatre segments ont été vérifiés.

1. Attendre la confirmation de réussite de l’installation et de la vérification des quatre segments. Fermer la fenêtre d’installation.
2. Relâcher **BOOT** s’il est encore maintenu. **Débrancher le câble USB** et couper toute autre alimentation de la carte. Garder les actionneurs débranchés.
3. Une fois la carte hors tension, **rebrancher le câble USB sans appuyer sur BOOT ni RESET**.
4. Attendre la détection du port de fonctionnement normal. Dans RCUL Studio Cartes, cliquer sur **Connecter** et sélectionner ce port.
5. Cliquer sur **Lire les réglages** et vérifier la version du firmware indiquée dans le tableau pour la carte installée.
6. Pour Sound & Smoke, installer séparément les ressources audio nécessaires sur la carte SD si elles ne sont pas déjà présentes.

## Mises à jour suivantes

Chaque pack complet fournit une version de départ. Il n'est pas nécessaire de réinstaller intégralement la carte pour passer à une version plus récente.

> **Important — mise à jour normale : ne pas appuyer sur BOOT ou RESET et laisser la case « Carte déjà en mode BOOT » DÉCOCHÉE.** Le BOOT manuel est réservé aux premières installations qui le nécessitent ou au dépannage, si le reset automatique échoue.

Une fois la carte initialisée :

1. Dans RCUL Studio Cartes, ouvrir **Mises à jour → Vérifier sur GitHub**.
2. Sélectionner la carte, le modèle et la version souhaitée dans le catalogue. Pour une version publiée dans le canal d'essai, activer l'affichage des versions d'essai.
3. Télécharger le pack de mise à jour correspondant.
4. Utiliser **Mettre à jour une carte**, et non la réinstallation complète.
5. Brancher la carte en USB, la laisser démarrer normalement, puis sauvegarder la configuration.
6. **Vérifier que la case « Carte déjà en mode BOOT » est décochée**, sélectionner et confirmer le port USB, puis lancer la mise à jour. Cartes tente automatiquement le passage en mode programmation.

### Mode de programmation — règle pour toutes les cartes

Dans **Mettre à jour une carte**, la case **« Carte déjà en mode BOOT (sans identification ni reset préalable) »** concerne toutes les cartes RCUL :

| État de la case | Utilisation |
| --- | --- |
| **Décochée (par défaut)** | Carte en fonctionnement normal : Cartes tente automatiquement le passage en mode programmation. |
| **Cochée** | Carte déjà placée manuellement en mode BOOT : Cartes se connecte au bootloader sans reset préalable. |

Ne jamais cocher cette case simplement parce que l'on installe un firmware : elle confirme que la carte est **déjà** en mode BOOT manuel, et désactive la tentative de reset automatique.

Pour le **BURC**, le passage automatique fonctionne avec l'interface CH340 : aucun bouton BOOT ou RESET à manipuler et aucun démontage du support TX16S. La disponibilité du passage automatique dépend du matériel ; si ce dernier échoue, appliquer la procédure BOOT manuel adaptée à la carte, puis cocher la case.

Les procédures de première installation décrites plus haut restent distinctes.

| Type de pack | Première installation | Mise à jour classique |
| --- | :---: | :---: |
| Pack complet | Oui | Oui, si le découpage est compatible |
| Pack de mise à jour | Non | Oui |

Le catalogue [catalogue.rcul.json](catalogue.rcul.json) répertorie les versions proposées par le gestionnaire de mises à jour. Les packs complets sont disponibles séparément dans le tableau de première installation. Leur ajout au catalogue est facultatif.

## Dépannage

| Message ou situation | Solution |
| --- | --- |
| `Failed to connect with the device` | Pour une mise à jour en fonctionnement normal, vérifier que la case « Carte déjà en mode BOOT » est décochée. Si le reset automatique échoue, utiliser la procédure BOOT manuel de la carte puis cocher la case. Pour une première installation, reprendre l’étape 4 selon la carte. Pour la Waveshare, sélectionner le port CP2102 avant BOOT et RESET. Vérifier que le câble USB transporte les données et qu'aucune autre application n'utilise le port. |
| Zone de démarrage non vierge | Une carte neuve peut être préprogrammée. Choisir la réinstallation complète uniquement si son contenu peut être effacé. |
| Processeur, capacité Flash ou pack incompatible | Vérifier le modèle matériel et télécharger le pack approprié. Ne pas forcer l'installation. |
| Programmation interrompue | Garder les actionneurs débranchés, remettre la carte en mode BOOT et relancer une réinstallation complète si l'effacement a déjà commencé. |
| La carte ne démarre pas ou reste introuvable après une installation réussie | Reprendre l’étape 6. Débrancher l’USB et couper toute alimentation externe. Rebrancher l’USB sans toucher aux boutons, puis sélectionner le port de fonctionnement normal. |

**Note :** les empreintes des fichiers permettent de détecter les corruptions ; elles ne constituent pas une signature numérique d'authenticité. Utiliser uniquement des firmwares provenant d'une source de confiance.
