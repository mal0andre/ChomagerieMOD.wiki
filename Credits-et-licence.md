# Crédits et licence

## Chomagerie

Projet de [mal0andre](https://github.com/mal0andre), avec les contributions du serveur Chomagerie.

La licence du dépôt est **All Rights Reserved**, selon `LICENSE.txt`. Le README indique que l'utilisation en modpack est autorisée avec attribution ; redistribution, modification ou réutilisation demandent une autorisation explicite. Consulter les fichiers du projet pour les conditions applicables.

## Survival Debug Stick

Les interactions du Debug Stick reprennent le code de [JustS-js/debugStickSurvival](https://github.com/JustS-js/debugStickSurvival), distribué sous **CC0-1.0**.

Référence étudiée : branche `1.21`, commit `664555d601dc6a20929d85e4f176b1481fe15821`.

Les fichiers `SDSMod.java`, `DebugStickMixin.java`, `Config.java`, `SDSConfig.java`, `SDSRecipeGenerator.java` et `sds.mixins.json` ont été examinés. Le callback d'attaque, son timer de cinq ticks et le parcours des propriétés/valeurs ont été repris et portés aux noms Mojang de Minecraft 26.3. Chomagerie garde son namespace, sa recette d'origine et l'intégration de ses verrous persistants.

Le mod JustS n'est pas une dépendance à installer pour utiliser Chomagerie.

## Écosystème

Chomagerie utilise Fabric Loader, Fabric API et MaLiLib ; ModMenu est une intégration optionnelle pour l'accès aux réglages. Ces projets conservent leurs propres licences. Minecraft appartient à ses ayants droit ; cette documentation décrit un mod de la communauté.

## Illustrations du wiki

Les icônes d’objets et de blocs sont rendues par Minecraft 26.3 dans un monde de test local. Les textures d’interface et la police des quantités proviennent des ressources du jeu. Ces éléments appartiennent à leurs ayants droit ; les visuels illustrent les recettes et fonctionnalités de Chomagerie. Les captures de verrouillage et d’overlay proviennent des GameTests du mod ; les comparatifs ajoutent des légendes autour des captures.
