# Dépannage

## Je ne peux modifier que `east`, pas choisir `west`

Le **clic droit change une valeur** et reste sur la propriété sélectionnée. Faire plusieurs **clics gauches** pour parcourir les propriétés ; lire le nom affiché dans le message vanilla. Le parcours JustS accepte une nouvelle sélection après cinq ticks. Maj parcourt dans l'autre sens.

Si le problème persiste, vérifier que le JAR serveur contient bien le port JustS récent, qu'une ancienne copie du mod n'est pas restée dans `mods/`, et que le serveur a redémarré après son remplacement. Les anciennes versions préparées avant le retour au code JustS avaient une logique de délai différente.

## Le Debug Stick n'agit pas

Vérifier le mode de jeu, le droit de construire, la protection du spawn, la portée, la bordure et les éventuels claims. Vérifier `debugStick.enabled` et les règles de [Configuration serveur](Configuration-serveur). La pierre n'a pas de propriété à parcourir ; tester avec une vitre ou un escalier.

## Le miel ouvre un coffre ou ne crée pas de verrou

Le JAR récent intercepte les outils avant l'activation des blocs. Vérifier la version serveur, `blockStateLocking.enabled`, le droit de construire et les logs. Aucun message n'est attendu si `showFeedbackMessages=false` et les effets peuvent aussi être désactivés.

## La hache ne fait plus son action habituelle

Sur un bloc verrouillé, le premier clic droit est réservé au déverrouillage. Un clic supplémentaire, une fois le verrou retiré, retrouve l'action vanilla de la hache lorsque le bloc la prend en charge.

## Un bloc se met à tomber après la hache

Le déverrouillage réactive les règles normales : enclume sans support, torche sans support ou connexion devenue invalide peuvent se recalculer. Ce n'est pas une protection contre la physique ou la destruction une fois le verrou retiré.

## Le four continue à cuire alors qu'il est verrouillé

Le verrou concerne son BlockState, pas l'inventaire ni les données internes de son entité de bloc. Voir [Verrouillage des blocs](Verrouillage-des-blocs).

## ShulkerRefill ne remplit pas ma pile

Vérifier que le client et le serveur ont Chomagerie, avec la même version, et que l'option est active. La pile doit être entièrement consommée. Un objet identique hors shulker dans l'inventaire empêche le transfert. Vérifier les composants des objets et les noms exacts des shulkers si le filtre est activé.

## Le tag ne s'affiche pas

Activer le tag dans Team Tag, choisir un texte visible non vide de 16 caractères maximum, et vérifier la connexion au serveur. Un autre mod qui gère les équipes scoreboard peut entrer en conflit.

## Déconnexion pour versions différentes

Mettre à jour le client et le serveur avec la même version. Les clients vanilla restent distincts des clients Chomagerie incompatibles détectés par le protocole.

## Configuration des outils invalide

Consulter le message de `/chomagerie reload` et `logs/latest.log`, puis corriger la syntaxe JSON, le type de valeur ou le champ indiqué. Dans la version en développement, relancer `/chomagerie reload` suffit. Un rechargement refusé conserve les derniers réglages actifs et le fichier à corriger. Au démarrage, un fichier invalide désactive les outils par sécurité.

## Ouvrir une issue utile

Indiquer les versions Minecraft/Fabric/Java/Chomagerie, les mods de protection installés, le bloc et sa propriété, le mode de jeu, la configuration concernée et les étapes de reproduction. Joindre seulement l'extrait de log utile, sans secrets ni données personnelles inutiles.

[Issues du projet](https://github.com/mal0andre/ChomagerieMOD/issues).
