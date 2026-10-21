# Debug Stick de survie

> Disponible depuis **Chomagerie 1.6.0**. Le mod côté serveur suffit pour les interactions du Debug Stick.

Le mod utilise exclusivement l'objet vanilla **`minecraft:debug_stick`**. Les interactions reprennent le code de [JustS-js/debugStickSurvival](https://github.com/JustS-js/debugStickSurvival), adapté à Minecraft 26.3 et au verrouillage persistant.

## Fabrication d'origine

![Craft du Debug Stick : or, netherite, redstone et bâtons](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/recipes/chomagerie/utility/debug_stick.png)

Résultat : **1 Debug Stick**. Coût total : deux lingots d'or, un lingot de netherite, deux poudres de redstone et deux bâtons.

Les lignes JSON exactes sont `" GN"`, `"RSG"`, `"SR "`, avec `G` = or, `N` = netherite, `R` = redstone et `S` = bâton. La recette bâton + chorus fruit n'est pas utilisée.

## Choisir une propriété, puis sa valeur

| Geste | Résultat |
| --- | --- |
| Clic gauche | Propriété suivante |
| Maj + clic gauche | Propriété précédente |
| Clic droit | Valeur suivante de la propriété sélectionnée |
| Maj + clic droit | Valeur précédente |

Exemple sur une vitre : cliquer à gauche jusqu'à ce que le message affiche **`east`**, puis cliquer à droite pour passer de `false` à `true`. Refaire des clics gauches pour choisir **`west`**. Le clic droit reste sur la même propriété : il ne sert pas à changer de propriété.

Le message vanilla affiche le nom et la valeur. Le choix est mémorisé dans le composant `minecraft:debug_stick_state` de l'objet, par type de bloc. Un bloc sans propriété, comme la pierre, ne possède aucune valeur à parcourir.

## Comportement JustS

Les clics gauches utilisent `canDestroyBlock` et un délai de **cinq ticks** dans `minecraft:custom_data.LastModified`, comme le code source repris. Une tentative trop rapprochée ne repousse pas ce délai. Le choix des propriétés utilise la collection du `StateDefinition` et les fonctions de parcours vanilla.

Le bloc ne doit pas être détruit par le Debug Stick. Le Créatif opérateur utilise le chemin vanilla ; le Créatif non opérateur utilise l'extension JustS. Spectateur et Aventure ne peuvent pas modifier les états avec ces outils.

## Avec un verrou au miel

Le Debug Stick reste utilisable sur un bloc verrouillé si `allowDebugStickEditing` est activé. Chaque changement devient la **nouvelle référence persistante**, sans retirer le verrou.

![Miel pour verrouiller, Debug Stick pour modifier, hache pour déverrouiller](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/examples/locking-tools.png)

Le miel verrouille l’état ; le Debug Stick le modifie ; la hache retire le verrou. Voir [Verrouillage des blocs](Verrouillage-des-blocs).

## Permissions et configuration

Les restrictions de spawn, la portée, la bordure du monde et le droit de construire sont contrôlés côté serveur. Les règles du mod sont permissives par défaut. Pour une politique personnalisée, voir [Configuration serveur](Configuration-serveur).

## Indicateur de verrou (Unreleased)

Un petit cadenas à droite du viseur signale un bloc verrouillé, sans ajouter de texte. Les propriétés et valeurs du Debug Stick restent affichées par Minecraft au-dessus de la barre d’inventaire. Le cadenas fonctionne aussi quand l’overlay de la zone est désactivé ; son réglage est dans **K → Verrous → Indicateur de verrou**. Voir [Overlay des verrous](Overlay-des-verrous).

![Connexion de barrière modifiée avec le Debug Stick tout en gardant le verrou](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/examples/fence-debug-stick.png)

Sur cette capture, la barrière reste rouge et le cadenas reste visible après la modification de sa connexion.
