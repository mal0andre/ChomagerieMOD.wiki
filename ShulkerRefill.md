# ShulkerRefill

ShulkerRefill remplace une pile entièrement consommée par des objets correspondants trouvés dans les shulkers du joueur. Le serveur et le client Chomagerie sont nécessaires à cette fonctionnalité.

## Fonctionnement

La recherche suit cet ordre :

1. Vérifier si un objet identique existe déjà hors des shulkers dans l'inventaire du joueur ; dans ce cas, aucun transfert depuis une shulker n'est effectué.
2. Rechercher une shulker admissible dans l'inventaire.
3. À défaut, rechercher dans les shulkers de l'Ender Chest.
4. Transférer une pile compatible dans le slot qui vient de se vider.

Les composants des objets doivent correspondre : deux fusées de durées de vol différentes, par exemple, ne sont pas interchangeables. Le système suit les slots de l'inventaire principal et la seconde main ; il ne s'agit pas d'un remplissage permanent de toutes les piles partielles.

## Réglages

| Option | Défaut | Effet |
| --- | --- | --- |
| `enabled` | `true` | Activer le réapprovisionnement |
| `showRefillMessages` | `true` | Afficher les messages de transfert |
| `playSounds` | `true` | Jouer le son de notification côté client |
| `filterByName` | `false` | Limiter les shulkers utilisées selon leur nom |
| `shulkerNameFilters` | `["restock same"]` | Noms acceptés lorsque le filtre est actif |

Le filtre compare les noms complets, y compris les espaces et la casse. Il accepte plusieurs noms exacts, pas des expressions régulières ni une recherche partielle.

Exemple : renommer deux shulkers `Blocs` et `Fusées`, activer le filtre, puis ajouter ces deux noms dans la liste.

## Seaux et objets remplacés

Le suivi reconnaît aussi les seaux remplis devenant vides. Si un transfert remplace un objet résiduel, celui-ci est replacé dans l'inventaire ; si l'inventaire est plein, le reste peut être lâché devant le joueur.

## Commandes

```text
/chomagerie shulkerrefill toggle
/chomagerie shulkerrefill enable
/chomagerie shulkerrefill disable
/chomagerie shulkerrefill status
```

Ces commandes sont enregistrées sur le client Chomagerie. Voir [Configuration client](Configuration-client) et [Dépannage](Depannage).
