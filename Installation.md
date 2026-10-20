# Installation

## Versions de référence

| Élément | Version du projet |
| --- | --- |
| Chomagerie | 1.6.0 |
| Minecraft | 26.3 |
| Java ciblé | 25 |
| Fabric Loader | 0.19.5 |
| Fabric API | 0.163.0+26.3 |
| MaLiLib | 0.30.2 |
| ModMenu, optionnel | 21.0.0 |

Ces valeurs proviennent de `gradle.properties` et de `build.gradle`. Elles décrivent le code documenté, pas une promesse de compatibilité avec d'autres versions de Minecraft.

## Serveur Fabric

1. Arrêter le serveur et sauvegarder le monde ainsi que le dossier `config/`.
2. Installer Fabric pour Minecraft 26.3 avec Java 25.
3. Placer le JAR **Chomagerie** et **Fabric API** compatibles dans `mods/`. Le projet déclare également MaLiLib comme dépendance ; son interface concerne le client.
4. Redémarrer et vérifier l'absence d'erreur de dépendance ou de Mixin dans `logs/latest.log`.
5. Pour les outils de blocs, vérifier la création de `config/chomagerie/block-tools.json`.

Ne pas placer le JAR `-sources.jar` dans `mods/` et ne pas conserver deux versions de Chomagerie en même temps.

## Client Fabric

Pour le réapprovisionnement automatique, les réglages de tags, l’[overlay des verrous](Overlay-des-verrous) et le menu : installer **la même version de Chomagerie que le serveur**, Fabric API et MaLiLib. ModMenu est optionnel et donne un autre accès à la configuration.

Ouvrir le menu avec **K** par défaut. Le raccourci peut être changé dans les contrôles Minecraft.

## Jouer avec un client vanilla

Un serveur équipé du mod fournit les recettes, les protections serveur et les outils de blocs sans installation supplémentaire côté joueur. ShulkerRefill est volontairement désactivé pour les joueurs qui n'ont pas le client Chomagerie.

## Mettre à jour

Remplacer le JAR serveur et les JAR clients concernés ensemble. Si un client Chomagerie et le serveur annoncent des versions différentes, le protocole de vérification peut déconnecter le joueur avec un message explicite. Un client vanilla n'utilise pas ce protocole.

Voir [Sauvegardes et migrations](Sauvegardes-et-migrations) et [Dépannage](Depannage).
