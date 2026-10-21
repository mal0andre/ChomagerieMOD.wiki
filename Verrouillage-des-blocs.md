# Verrouillage intégral des blocs

> Disponible depuis **Chomagerie 1.6.0**. Aucun mod supplémentaire n'est nécessaire sur le client joueur pour verrouiller et déverrouiller lorsque le serveur l'active. L’overlay nécessite Chomagerie des deux côtés.

Le miel fige **tout le BlockState du bloc**, la même notion d'état que modifie le Debug Stick : connexions, orientation, `open`, `powered`, `age`, `waterlogged`, etc. Dans la version en développement (**Unreleased**), seuls les blocs possédant au moins une propriété avec plusieurs valeurs peuvent recevoir un nouveau verrou. Le sable, la pierre, la terre et les blocs de verre sans propriété ne sont donc plus verrouillables et ne consomment aucun rayon pour cette action. Le cirage vanilla du cuivre reste disponible.

## Les trois outils

![Les trois outils du verrouillage : rayon de miel, Debug Stick et hache](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/examples/locking-tools.png)

Le **clic droit au miel** enregistre l’état. Les **clics du Debug Stick** choisissent puis modifient les propriétés en gardant le verrou. Le **clic droit à la hache** retire le verrou.

Un nouveau verrou coûte un rayon en Survie si la consommation est activée. Le Créatif ne consomme pas le rayon. Un bloc déjà verrouillé ne consomme rien de plus.

## À quoi sert exactement la hache ?

La hache sert à **annuler le verrouillage**, comme un retrait de cire. Le clic de déverrouillage ne fait pas aussi l'action normale de la hache : il n'écorce pas le bloc et ne retire pas une autre cire en même temps. Une hache perd un point de durabilité en Survie, aucun en Créatif.

Après déverrouillage, les voisins sont recalculés et les ticks du bloc reprennent. Une vitre retrouve ses connexions normales. Une enclume sans support recommence à tomber. Une torche rendue artificiellement sans support peut tomber en objet : le déverrouillage rétablit les règles physiques vanilla.

Les anciens verrous sur des blocs sans propriété restent enregistrés et peuvent toujours être retirés à la hache. Aucun changement manuel de la sauvegarde n’est nécessaire.

## Exemple en jeu : une barrière verrouillée

![Quatre captures : avant le miel, verrouillage, modification au Debug Stick et déverrouillage à la hache](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/examples/locking-steps.png)

1. La première barrière est isolée ; le joueur tient un rayon de miel.
2. Le clic droit la verrouille. Une voisine ajoutée à l’est ne change pas sa connexion ; l’overlay rouge et le cadenas signalent le verrou.
3. Le Debug Stick change la propriété `east` : la forme change, tandis que le verrou reste présent.
4. La hache retire le verrou. La surbrillance et le cadenas disparaissent, et les connexions sont recalculées selon les règles vanilla.

Ces captures viennent d’un monde de test Minecraft, avec de véritables interactions des outils. L’overlay est activé pour rendre le verrou visible ; il n’est pas nécessaire pour verrouiller. Les captures montrent le code en développement, dont le petit cadenas **Unreleased**.

## Exemple : conserver une connexion de vitre

1. Poser une vitre isolée.
2. La verrouiller avec un rayon de miel.
3. Ajouter une vitre à l'est : la première conserve `east=false` ; la seconde peut se connecter normalement.
4. Sur la première, sélectionner `east` avec des clics gauches du Debug Stick.
5. Cliquer à droite pour obtenir `east=true`.
6. Retirer la vitre voisine : `east=true` reste la référence du verrou.
7. Faire un clic droit avec une hache : la première vitre retrouve son comportement normal.

## Ce qui est figé

Les réactions de voisinage et les ticks de bloc planifiés/aléatoires sont suspendus à la position verrouillée. Les autres écritures changeant les propriétés du même type de bloc sont refusées. Le Debug Stick possède un chemin d'écriture explicite qui actualise la référence avant la modification, et restaure l'ancienne référence en cas d'échec.

Le verrou ne gèle **pas** les inventaires ou les données des entités de bloc : un coffre garde son contenu et un four peut continuer son traitement interne. Il ne rend pas le bloc indestructible. Casse, explosion, remplacement et piston peuvent retirer le bloc et suppriment alors son enregistrement ; le verrou ne suit pas le bloc déplacé par un piston.

Le miel, la hache et le Debug Stick sont traités avant l'ouverture d'un coffre ou l'activation d'une porte. Les permissions de construction et les callbacks de protection restent contrôlés.

## Persistance et limites

Les verrous sont sauvegardés par dimension avec le monde et ne dépendent pas de la présence d'un joueur. Les commandes qui tentent de modifier une propriété du même type de bloc sont également bloquées : déverrouiller avant de faire cette opération.

Un éditeur qui remplace directement les sections de chunk, en contournant `LevelChunk.setBlockState`, ou une modification hors ligne du monde, n'est pas surveillé. La compatibilité universelle avec tous les mods de zones n'est pas garantie ; les protections tierces doivent contrôler les interactions et pas seulement la casse.

Voir [Configuration serveur](Configuration-serveur), [Sauvegardes](Sauvegardes-et-migrations) et [Dépannage](Depannage).

## Repérer les blocs verrouillés

Avec Chomagerie installé sur le client et le serveur, l’[overlay des verrous](Overlay-des-verrous) permet de voir les blocs verrouillés dans la couleur choisie (rouge par défaut), même à travers les murs. Activation et distance se règlent dans le menu **K → Verrous**.
