# Autres changements vanilla

En plus des recettes et des fonctionnalités Java, Chomagerie fournit des ressources de données qui ajustent certains comportements vanilla.

## Endermen

Le tag `minecraft:enderman_holdable` est remplacé par une liste vide (`replace: true`). En l'absence d'un datapack prioritaire qui le remplit à nouveau, les Endermen n'ont donc plus de blocs autorisés par ce tag à ramasser.

## Verre et pioche

Le mod ajoute au tag `minecraft:mineable/pickaxe` le verre, les vitres transparentes et colorées, ainsi que le verre teinté. Cette modification concerne le tag d'outil ; elle ne promet pas un changement de tous les drops ou le retrait des exigences de Toucher de soie.

## Loot de joueurs

La table livrée pour `minecraft:entities/player` prévoit une tête de joueur avec l'identité du joueur mort lorsque la condition `minecraft:killed_by_player` est satisfaite.

## Ender Dragon

La table `minecraft:entities/ender_dragon` combine une table de référence `vanilla:entities/ender_dragon` avec `chomagerie:entities/ender_dragon`, cette dernière contenant un œuf de dragon. Ce mécanisme de loot est distinct de l'œuf placé par les mécanismes de combat vanilla.

Ces descriptions reposent sur les ressources livrées ; les GameTests des outils de blocs ne valident pas spécifiquement ces drops. Des datapacks chargés avec une priorité supérieure peuvent remplacer ces tables ou tags.

Voir [Recettes](Recettes) et [Développement et tests](Developpement-et-tests).
