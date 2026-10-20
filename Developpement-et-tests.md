# Développement et tests

## Structure et versions

Le mod ID est `chomagerie`, avec les packages `tech.maloandre.chomagerie`. Le projet sépare `src/main` (serveur et code commun), `src/client` (interface et réseau client) et `src/gametest` (mod de test distinct, non livré dans le JAR de production).

Minecraft 26.3 utilise ici les noms Mojang ; aucun mapping Yarn supplémentaire n'est ajouté. La cible est Java 25, avec Fabric Loader 0.19.5, Fabric API 0.163.0+26.3 et Loom 1.17.1.

## Compiler

Depuis la racine du dépôt avec un JDK approprié :

```bash
bash ./gradlew build
```

Le JAR de production est `build/libs/chomagerie-1.6.0.jar`, selon la version actuelle de `gradle.properties`. Le JAR `-sources.jar` contient les sources et ne sert pas à installer le mod.

Pour lancer seulement les GameTests :

```bash
bash ./gradlew runGameTest
```

Les tests utilisent un serveur dédié isolé dans `build/run/gameTest`. La tâche `build` inclut les GameTests via `check`. La tâche JUnit `test` indique `NO-SOURCE` car aucun test JUnit n'est défini.

## Dernière validation exécutée

Le 20 octobre 2026, la commande `bash ./gradlew build --offline` pour la version **1.6.0** a réussi avec **18 GameTests requis réussis** : 17 tests Chomagerie et le test du framework Fabric. Les nouveaux Mixins ont été chargés dans l'environnement SERVER. Les JSON du JAR ont été parsés, la recette d'origine vérifiée et les classes de test sont absentes du JAR livré.

Le JDK local utilisé pour cette validation est 26.0.2.1, tout en compilant vers Java 25 (bytecode 69). Cela ne remplace pas une exécution manuelle sur chaque environnement serveur.

## Architecture des outils

| Classe | Responsabilité |
| --- | --- |
| `BlockToolsConfig` | Fichier serveur, règles et valeurs permissives par défaut |
| `SurvivalDebugStick` | Callback d'attaque JustS et contrôles d'édition |
| `DebugStickMixin` | Parcours JustS des propriétés et valeurs, adapté à 26.3 |
| `BlockStateLocks` | SavedData par dimension, index par chunk et écritures manuelles cohérentes |
| `LockOverlaySync` | Abonnements client, portée limitée et synchronisation différentielle des positions |
| `LockOverlay` | Cache client, géométrie extraite et surbrillance de couleur personnalisable à travers les blocs |
| `LockInteractions` | Miel, hache, consommation, usure et effets |
| `BlockStateLockMixin` | Conservation des états et suspension des ticks/réactions de voisinage |
| `LockCleanupMixin` | Refus des écritures de propriétés et nettoyage des remplacements |
| `BlockToolInteractionMixin` | Priorité des outils sur coffres, portes et autres interactions |
| `BlockToolItemUseMixin` | Parcours d'utilisation d'objet pour les verrous |
| `DebugStickRecipeMixin` | Retrait de la recette de la table serveur lorsque désactivée |

Le stockage n'utilise ni scan de tous les verrous à chaque tick ni écriture disque immédiate après chaque interaction. Les paquets vanilla suffisent pour les outils de blocs. L’overlay utilise des paquets dédiés uniquement pour les joueurs qui l’activent et annoncent leur compatibilité. Les fonctions historiques de préférences, tags et refill possèdent leur protocole dédié.

## Couverture des GameTests

| Test | Vérifications |
| --- | --- |
| `paneLockDebugAndUnlock` | Miel, consommation unique, voisin non verrouillé, Debug Stick, référence mise à jour, hache, usure et retour au comportement normal |
| `allConnectionFamiliesAndAdjacentLocks` | Vitres et couleurs, fer, barrières et murets vanilla ; deux verrous adjacents |
| `replacementCleanupAndPropertylessBlock` | Verrouillage de la pierre sans propriétés, remplacement direct, destruction, nouvelle pose sans héritage |
| `spectatorAdventureCreativeAndAttackDebounce` | Survie, Spectateur, Aventure, Créatif non opérateur, gratuité en Créatif et attaques répétées |
| `restrictionsAndUntrustedSelection` | Configuration par défaut permissive (bûches et `waterlogged` inclus), interdictions explicites par tag et propriété, listes de valeurs en blacklist |
| `fabricProtectionVetoAndEditingSwitch` | Veto Fabric enregistré après Chomagerie et désactivation de l'édition des blocs verrouillés |
| `craftingRecipeAndDisableSwitch` | Recette d’origine avec disposition imposée, absence du craft bâton/chorus et retrait effectif de la recette lorsqu'elle est désactivée |
| `reverseCyclingAndNoAllowedValues` | Maj inverse les propriétés/valeurs, propriétés sans valeurs autorisées refusées sans boucle |
| `justSSelectionCyclesEveryPaneProperty` | START/ABORT de minage à cinq ticks d'intervalle, sélection de `east`, `west`, `north`, `south`, `waterlogged`, édition ciblée et Maj en sens inverse |
| `justSSelectionCyclesEveryLockedPaneProperty` | Même parcours sur une vitre verrouillée ; chaque édition devient la référence persistante et les clics refusés ne décalent pas le minuteur |
| `everyRegisteredBlockAndEveryPropertyCanLock` | Tous les types non-air du registre, toutes leurs propriétés et restauration d'un état complet |
| `interactiveBlocksAndFullStateGuard` | Miel/hache/Debug Stick sur coffres, portes, leviers, fours, escaliers et cultures ; écritures ordinaires refusées |
| `gravityAndScheduledTicksResumeAfterUnlock` | Sable verrouillé suspendu puis gravité réactivée au déverrouillage |
| `fullSnapshotSurvivesNeighborsAndFailedManualWrite` | `waterlogged` et connexions figés ensemble, édition manuelle et restauration de la référence après écriture impossible |
| `overlayRangeIndexAndCleanup` | Portée sphérique, coordonnées négatives, chunks indisponibles, suppression et recréation des entrées |
| `overlayPayloadBoundsAndRoundTrip` | Sérialisation de 4096 positions, dimensions, reset, limites de portée et rejet des tailles invalides |
| `savedDataDiskRoundTrip` | Écriture, fermeture et réouverture du stockage Minecraft sur disque, restauration de la valeur de référence |

Les tests sont exécutés sur un serveur GameTest Fabric dédié avec le JDK installé **26.0.2.1**, en conservant la **cible Java 25** du projet. Le bytecode livré est de version 69 (Java 25). Les versions Minecraft/Fabric du dépôt ne sont pas modifiées.

La validation ne comprend pas de session graphique multijoueur avec de vrais clients vanilla, de redémarrage complet d'un serveur de production, de piston/explosion exécuté en jeu ou de rechargement effectif de chunk. Le chemin commun de remplacement est testé ; les limites des éditeurs externes et commandes remplaçant un bloc par le même type sont détaillées dans [Verrouillage des blocs](Verrouillage-des-blocs).

## Test graphique de l’overlay

```bash
bash ./gradlew runClientGameTest
```

Ce test facultatif ouvre un monde plat temporaire dans `build/run/clientGameTest`, compare les pixels rouges de captures avec un bloc verrouillé derrière un mur, puis vérifie la portée, le changement immédiat vers le bleu, le déverrouillage et la désactivation. Il ouvre aussi le menu avec **K**, sélectionne l’onglet de l’overlay et vérifie la sauvegarde des contrôles, y compris la couleur et son rechargement. Les captures sont enregistrées par le framework dans le dossier de test. Cette tâche nécessite un environnement graphique compatible ; elle ne fait pas partie de `build`.

Le test client a également réussi le 20 octobre 2026 en rendu OpenGL hors écran (`SDL_VIDEODRIVER=offscreen SDL_AUDIODRIVER=dummy`). La capture `locks-through-wall` montre le bloc rouge derrière le mur de pierre ; les captures hors portée, déverrouillée et désactivée ne contiennent plus cette surbrillance.
