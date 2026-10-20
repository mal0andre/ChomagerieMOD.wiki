# Tags de joueur

Le tag est un préfixe placé devant le nom du joueur, sans crochets ajoutés automatiquement. Il utilise les équipes du scoreboard vanilla, ce qui permet aux autres joueurs de le voir sans mod client.

## Configurer son tag

1. Ouvrir le menu avec **K**.
2. Aller dans **Team Tag**.
3. Activer le tag et saisir le texte.
4. Choisir le mode de couleur et ses paramètres.

Le texte visible est limité à **16 caractères** côté serveur. Un tag vide est refusé. Les changements sont synchronisés avec le serveur lors de la sauvegarde des options.

## Modes de couleur

| Mode | Usage |
| --- | --- |
| `MANUAL` | Codes Minecraft saisis dans le texte, par exemple `&bBuilder` |
| `SOLID` | Une couleur Minecraft choisie dans la liste |
| `GRADIENT` | Dégradé avec plusieurs étapes, configurées dans la liste de couleurs |
| `RAINBOW` | Alternance des couleurs sur les caractères non blancs |

Le nom du joueur garde sa couleur normale ; le préfixe du tag porte les couleurs. Les couleurs de dégradé sont au format hexadécimal, par exemple `#977272` et `#E32B2B`.

## Équipes et administration

Chomagerie crée des équipes internes dont le nom commence par `chom_`. Appliquer un tag peut donc changer l'équipe scoreboard du joueur : vérifier la compatibilité avec les plugins qui utilisent aussi les équipes.

Le serveur possède également des actions de gestion des équipes (liste, ajout, suppression, nom d'affichage, préfixe, suffixe) via son protocole. Ces actions exigent le statut opérateur. Le menu actuel expose les onglets **All**, **ShulkerRefill** et **Team Tag** ; il ne faut pas en déduire l'existence d'une commande `/chomteam` ou d'un écran de gestion complet.

Voir [Commandes et raccourcis](Commandes-et-raccourcis).
