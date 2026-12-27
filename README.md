# RCUL Studio — Firmwares et mises à jour

> **Crédit :** le protocole **RC Universal Link (RCUL)** — *Radio Controlled Universal Link* (Lien Radio Commandé Universel) — a été créé par **[Philippe Loussouarn (RC-NAVY)](http://p.loussouarn.free.fr/)**. Voir aussi la [présentation du système BURC/RCUL sur Modelisme.com](https://www.modelisme.com/forum/threads/boitier-universel-rc.214196/) et le [projet historique ESP32-BURC-Screen](https://github.com/pierrotm777/ESP32-BURC-Screen).

Ce dépôt permet de distribuer les firmwares de la suite RCUL. La programmation et les mises à jour se font directement en USB depuis **RCUL Studio Cartes**, sans Arduino IDE ni compilation sur le PC de l'utilisateur.

## Première installation — Sound & Smoke S3

| Carte | Matériel | Firmware d'installation |
| --- | --- | --- |
| Sound & Smoke S3 | ESP32-S3 NANO N16R8 (16 Mo Flash, 8 Mo PSRAM) | [Télécharger le pack complet 3.4.9](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/Sound_Smoke_S3_V3_3.4.9_complet.rcul-firmware.json) |

> Le pack complet contient le bootloader, la table de partitions, le fichier d'initialisation OTA (boot_app0) et le programme. Il est destiné à la variante matérielle indiquée ci-dessus. Ne pas l'utiliser sur une autre carte ou un autre modèle d'ESP32 sans vérifier sa compatibilité.

### 1. Prérequis

- RCUL Studio Cartes **0.134 ou supérieur**.
- Un ordinateur avec Google Chrome ou Microsoft Edge (compatibles Web Serial).
- Un câble USB de données.
- Une carte Sound & Smoke S3 équipée d'un ESP32-S3 N16R8.

Débrancher les moteurs, ESC, servos et autres actionneurs avant la programmation. Fermer Arduino IDE, le moniteur série et toute autre application utilisant le port de la carte.

### 2. Télécharger le firmware

1. Télécharger le [pack d'installation complet 3.4.9](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/Sound_Smoke_S3_V3_3.4.9_complet.rcul-firmware.json). Si le navigateur affiche le contenu JSON, enregistrer la page en tant que fichier `.json`.
2. Ouvrir RCUL Studio Cartes.
3. Dans le menu **Mises à jour**, choisir **Installer sur une nouvelle carte**.
4. Charger le fichier `Sound_Smoke_S3_V3_3.4.9_complet.rcul-firmware.json`.
5. Sélectionner la carte physique **Sound & Smoke**.

Le configurateur valide le pack et affiche le type de carte, le processeur, la version, la capacité Flash attendue et les quatre segments vérifiés.

### 3. Choisir le mode d'installation

| Situation | Mode |
| --- | --- |
| Carte dont la zone de démarrage Flash est vierge | Nouvelle carte (zone de démarrage vierge) |
| Module neuf livré avec un programme d'usine ou carte à réinitialiser | Réinstallation complète (effacement) |
| Carte RCUL déjà configurée, à mettre à jour sans perdre ses réglages | Mettre à jour une carte (autre entrée du menu) |

> **Attention :** l'installation initiale et la réinstallation complète effacent la Flash interne. Les réglages NVS et les éventuels fichiers internes sont perdus. La carte SD externe n'est pas programmée par cette opération. Pour conserver une configuration RCUL existante, utiliser la mise à jour classique et effectuer une sauvegarde au préalable.

Si une carte vendue comme neuve possède déjà un programme d'usine, le mode « Nouvelle carte » peut refuser l'installation. Dans ce cas, si aucun contenu ne doit être conservé, utiliser « Réinstallation complète ».

### 4. Mettre la carte en mode BOOT

Pour l'ESP32-S3 connecté en USB natif :

1. Brancher la carte en USB.
2. Choisir le mode de connexion **BOOT manuel (recommandé, USB natif)**.
3. Maintenir le bouton **BOOT** enfoncé.
4. Appuyer puis relâcher le bouton **RESET** (également nommé EN ou RST selon la carte).
5. Relâcher le bouton **BOOT**.
6. Attendre la détection du nouveau port USB par le système.
7. Cliquer sur **Choisir le port USB** et sélectionner le port de programmation de l'ESP32-S3, généralement identifié comme **USB Serial/JTAG**.

Le port de programmation peut être différent de celui utilisé en fonctionnement normal. Sur un ESP32-S3, le port USB Serial/JTAG est généralement identifié par VID `303A` et PID `1001`. Ne pas sélectionner le port USB CDC/TinyUSB du programme déjà installé.

### 5. Installer

1. Vérifier que le modèle physique correspond au pack.
2. Cocher la confirmation d'effacement de la Flash.
3. Cliquer sur **Installer complètement**.
4. Vérifier la dernière demande de confirmation (processeur, carte et adresse MAC ROM).
5. Attendre la fin de la programmation et la vérification des quatre segments.

Ne pas débrancher la carte pendant l'effacement, la programmation ou la vérification. RCUL Studio contrôle le processeur et la capacité physique de la Flash, puis vérifie l'intégrité de chaque segment écrit.

### 6. Redémarrer et configurer

1. Après confirmation de la réussite de l'installation, fermer le dialogue.
2. Appuyer sur **RESET** seul, sans maintenir BOOT.
3. Reconnecter la carte à RCUL Studio Cartes par son port USB de fonctionnement normal.
4. Vérifier la version du firmware (**3.4.9**) puis lire, configurer et enregistrer les réglages de la carte.
5. Pour Sound & Smoke, installer séparément les ressources audio nécessaires sur la carte SD si elles ne sont pas déjà présentes.

## Mises à jour suivantes

Le pack d'installation complet 3.4.9 constitue un firmware de base. Il n'est pas nécessaire de réinstaller intégralement la carte pour passer à une version plus récente.

Une fois la carte initialisée :

1. Dans RCUL Studio Cartes, ouvrir **Mises à jour → Vérifier sur GitHub**.
2. Sélectionner la carte, le modèle et la version souhaitée dans le catalogue. Pour une version publiée dans le canal d'essai, activer l'affichage des versions d'essai.
3. Télécharger le pack de mise à jour correspondant.
4. Utiliser **Mettre à jour une carte**, et non la réinstallation complète.
5. Sauvegarder la configuration et suivre les indications de programmation.

| Type de pack | Première installation | Mise à jour classique |
| --- | :---: | :---: |
| Pack complet | Oui | Oui, si le découpage est compatible |
| Pack de mise à jour | Non | Oui |

Le catalogue [catalogue.rcul.json](catalogue.rcul.json) répertorie les versions proposées par le gestionnaire de mises à jour. Le pack d'installation complet est disponible séparément via le lien ci-dessus : il n'a pas besoin d'être ajouté au catalogue.

## Dépannage

| Message ou situation | Solution |
| --- | --- |
| `Failed to connect with the device` | Refaire la séquence BOOT + RESET, puis sélectionner le nouveau port USB de programmation. Vérifier que le câble USB transporte les données et qu'aucune autre application n'utilise le port. |
| Zone de démarrage non vierge | Une carte neuve peut être préprogrammée. Choisir la réinstallation complète uniquement si son contenu peut être effacé. |
| Processeur, capacité Flash ou pack incompatible | Vérifier le modèle matériel et télécharger le pack approprié. Ne pas forcer l'installation. |
| Programmation interrompue | Garder les actionneurs débranchés, remettre la carte en mode BOOT et relancer une réinstallation complète si l'effacement a déjà commencé. |
| Carte non détectée après installation | Relâcher BOOT, appuyer sur RESET seul et sélectionner le port de fonctionnement normal de la carte. |

**Note :** les empreintes des fichiers permettent de détecter les corruptions ; elles ne constituent pas une signature numérique d'authenticité. Utiliser uniquement des firmwares provenant d'une source de confiance.
