# Recettes

Le catalogue décrit **tous les fichiers de recettes du code documenté**, y compris ceux qui remplacent des recettes du namespace `minecraft`. Il est généré depuis les JSON du mod pour conserver les ingrédients et les quantités exacts.

| Catégorie | Contenu |
| --- | --- |
| [Utilitaires et haut fourneau](Recettes-utilitaires) | Debug Stick, blocs de lumière, conversions et fonte des blocs bruts |
| [Cuivre](Recettes-cuivre) | Transformations des familles de cuivre et variantes cirées |
| [Coraux](Recettes-coraux) | Conversions entre blocs, coraux et éventails |
| [Tailleur de pierre](Recettes-tailleur) | Dalles et escaliers, dont le peuplier |
| [Recettes vanilla remplacées](Recettes-vanilla) | Trappes, laines et autres ajustements |

## Lire les tableaux

- Un ingrédient préfixé par `#` désigne un tag.
- `× N` indique une quantité d'objets ; plusieurs objets identiques sans disposition imposée sont regroupés.
- Pour une recette **avec disposition**, les lignes de grille et la légende des lettres sont conservées. Les points `·` représentent les cases vides.
- Une recette **sans disposition** accepte ses ingrédients dans n'importe quel ordre.
- Les composants du résultat sont indiqués lorsqu'ils changent sa propriété, notamment le niveau des blocs de lumière.
- Les identifiants `minecraft:...` sont les noms techniques exacts des objets.

Le Debug Stick conserve la [recette d'origine](Debug-Stick). Il ne se fabrique pas avec un simple bâton et un chorus fruit.

## Limites du catalogue

La présence d'un JSON décrit la recette livrée par le mod ; un datapack prioritaire ou une configuration serveur peut en modifier la disponibilité. La recette du Debug Stick est notamment retirée lorsque `craftingEnabled=false`.

Les changements de loot et de tags de blocs sont décrits dans [Autres changements vanilla](Autres-changements-vanilla).
