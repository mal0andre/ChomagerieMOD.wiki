# Recettes

Le catalogue décrit **tous les fichiers de recettes du code documenté**, y compris ceux qui remplacent des recettes du namespace `minecraft`. Il est généré depuis les JSON du mod pour conserver les ingrédients et les quantités exacts.

| Catégorie | Contenu |
| --- | --- |
| [Utilitaires et haut fourneau](Recettes-utilitaires) | Debug Stick, blocs de lumière, conversions et fonte des blocs bruts |
| [Cuivre](Recettes-cuivre) | Transformations des familles de cuivre et variantes cirées |
| [Coraux](Recettes-coraux) | Conversions entre blocs, coraux et éventails |
| [Tailleur de pierre](Recettes-tailleur) | Dalles et escaliers, dont le peuplier |
| [Recettes vanilla remplacées](Recettes-vanilla) | Trappes, laines et autres ajustements |

## Lire les recettes illustrées

Chaque recette montre les **vrais objets de l’inventaire Minecraft**, y compris les blocs en 3D, dans une grille de fabrication. Les ingrédients occupent les cases à gauche, la flèche mène au résultat à droite et le chiffre blanc indique la quantité produite.

![Recette du Debug Stick avec les icônes Minecraft](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/recipes/chomagerie/utility/debug_stick.png)

- Les **cases vides** restent vides. Les recettes avec disposition conservent leur placement exact.
- **Sans disposition** : les ingrédients peuvent être placés dans n’importe quel ordre ; la grille montre un exemple valide.
- **Tailleur de pierre** : le visuel simplifié présente l’ingrédient et le résultat, sans la liste de sélection de l’interface.
- **Haut fourneau** : les emplacements d’entrée, de combustible et de sortie suivent l’interface du four. Le combustible n’est pas imposé par la recette ; la durée et l’expérience sont indiquées sous l’image.
- Une **bûche de chêne** peut représenter le tag `#minecraft:logs` : toute bûche acceptée par ce tag fonctionne.
- Pour les **blocs de lumière**, le nombre doré dans l’icône indique le niveau de lumière ; le nombre blanc en bas à droite indique la quantité d’objets.

Les noms sont affichés en français. Le volet **Ingrédients et fichier source** conserve les identifiants techniques et le lien vers chaque JSON. Les 180 recettes de cuivre sont regroupées par famille dans des sections dépliables.

Le Debug Stick conserve la [recette d'origine](Debug-Stick). Il ne se fabrique pas avec un simple bâton et un chorus fruit.

## Limites du catalogue

La présence d'un JSON décrit la recette livrée par le mod ; un datapack prioritaire ou une configuration serveur peut en modifier la disponibilité. La recette du Debug Stick est notamment retirée lorsque `craftingEnabled=false`.

Les changements de loot et de tags de blocs sont décrits dans [Autres changements vanilla](Autres-changements-vanilla).
