# Protection des cultures

Chomagerie ajoute des règles de jeu serveur pour contrôler le piétinement de la terre labourée. Elles sont enregistrées dans le monde et n'exigent pas le mod côté joueur.

## Règles

| Identifiant | Défaut | Effet |
| --- | --- | --- |
| `minecraft:players_trample_farmland` | `false` | Autoriser les joueurs à piétiner la terre labourée |
| `minecraft:mobs_trample_farmland` | `false` | Autoriser les autres entités vivantes à la piétiner |
| `minecraft:leather_boots_trample_farmland` | `false` | Si le piétinement joueur est autorisé, le limiter aux joueurs portant des bottes en cuir |

Les noms sont enregistrés sans namespace explicite dans le code, donc dans le namespace Minecraft. Utiliser l'autocomplétion de `/gamerule` pour retrouver leur identifiant sur le serveur.

## Exemples

Désactiver le piétinement des joueurs et des mobs :

```text
/gamerule minecraft:players_trample_farmland false
/gamerule minecraft:mobs_trample_farmland false
```

Autoriser seulement les joueurs portant des bottes en cuir :

```text
/gamerule minecraft:players_trample_farmland true
/gamerule minecraft:leather_boots_trample_farmland true
```

Pour autoriser tous les joueurs, régler `players_trample_farmland` sur `true` et `leather_boots_trample_farmland` sur `false`.

## Portée

Le Mixin agit sur le passage de terre labourée à son bloc de base lors d'une chute. Il ne constitue pas une protection générale des récoltes contre la casse, les explosions, les changements de support ou tous les mécanismes de dessèchement. Les entités non vivantes ne sont pas filtrées par la branche de protection des joueurs/mobs.

Ces commandes exigent les permissions de commande du serveur. Voir [Commandes et raccourcis](Commandes-et-raccourcis).
