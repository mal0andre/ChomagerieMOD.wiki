# Overlay des verrous

L’overlay affiche les **blocs verrouillés dans la couleur choisie (rouge par défaut)**, avec un contour et un remplissage léger visibles même à travers les autres blocs. Les blocs non verrouillés ne sont pas colorés.

## Voir la différence

![Même mur avec l’overlay désactivé puis activé : l’escalier verrouillé devient visible en rouge à travers la pierre](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/examples/overlay-comparison.png)

Le mur cache un escalier verrouillé. À gauche, l’overlay est désactivé. À droite, le contour rouge révèle l’escalier à travers la pierre. Le mur reste inchangé.

## Activer et régler

1. Installer une version de Chomagerie qui inclut cette fonctionnalité **sur le client et le serveur**.
2. Ouvrir la configuration avec **K** ou ModMenu.
3. Dans l’onglet **Verrous**, activer **Afficher les verrous**.
4. Régler **Distance (blocs)** entre **8 et 128 blocs** autour du joueur.
5. Choisir **Couleur de surbrillance** avec le sélecteur de couleur. Le contour et le remplissage changent immédiatement.

L’overlay est **désactivé par défaut**, avec une distance par défaut de **32 blocs**. Les réglages sont sauvegardés dans `config/chomagerie.json` :

```json
{
  "lockOverlay": {
    "enabled": false,
    "distance": 32,
    "color": "#FF3030"
  }
}
```

![Menu de réglage des verrous : activation, distance, couleur et indicateur](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/examples/overlay-settings.png)

La couleur est une préférence propre à chaque client, enregistrée au format `#RRGGBB`. Une couleur absente ou invalide utilise le rouge par défaut.

Il n’est pas nécessaire de tenir un outil ni d’être opérateur. La surbrillance suit la forme du bloc (vitres, barrières, escaliers, etc.). Si le bloc n’a pas de forme de sélection, une boîte occupe sa case.

![Exemple de surbrillance bleue visible à travers le mur](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/examples/overlay-blue.png)

La même scène avec une couleur bleue choisie dans les réglages.

## Fonctionnement

Le serveur fournit les positions verrouillées à proximité ; le client ne devine pas les verrous. Les ajouts, retraits et déplacements sont synchronisés toutes les **5 ticks serveur** (environ 0,25 seconde à 20 TPS). Seuls les chunks déjà chargés sont pris en compte : l’overlay ne charge pas le monde à distance.

Le cache est nettoyé lors d’un changement de dimension ou d’une déconnexion. Désactiver l’option supprime l’affichage et arrête la synchronisation. Un client vanilla continue de profiter du verrouillage au miel sans recevoir les paquets de l’overlay. Avec Chomagerie uniquement côté client, l’overlay reste inactif sur un serveur sans cette fonctionnalité.

L’overlay ne modifie aucun état de bloc ni aucune autorisation. Pour verrouiller ou déverrouiller : [Verrouillage au miel](Verrouillage-des-blocs). Pour les paramètres de jeu serveur : [Configuration serveur](Configuration-serveur).

## Vérifier en jeu

- Verrouiller une vitre au miel : elle devient rouge lorsque l’overlay est actif ; une vitre non verrouillée reste sans couleur.
- Placer un mur devant : la surbrillance reste visible.
- Changer la couleur dans le menu : le contour et le remplissage prennent la nouvelle couleur ; elle est conservée après reconnexion.
- Modifier `east` ou `west` avec le Debug Stick : la forme affichée suit l’état courant.
- Déverrouiller à la hache ou casser le bloc : la surbrillance disparaît.
- Réduire la portée, changer de dimension, se reconnecter et désactiver l’option : aucun ancien verrou ne doit rester affiché.

## Améliorations en préparation (Unreleased)

Ces options sont dans le code après la version 1.6.0 ; elles nécessitent un JAR qui inclut ces changements.

- **H** active ou désactive l’overlay et sauvegarde ce choix. La touche se change dans **Options → Contrôles → Chomagerie**. Le raccourci n’agit pas pendant la saisie dans un menu et indique si le serveur ne fournit pas l’overlay.
- **Indicateur de verrou** affiche un **petit cadenas à droite du viseur** pour le bloc verrouillé visé, même lorsque l’overlay de la zone est désactivé. Il interroge seulement ce bloc à portée d’interaction ; il ne récupère pas tous les verrous proches.

Le cadenas est activé par défaut et désactivable dans **K → Verrous → Indicateur de verrou**. Il mesure 7 × 9 pixels d’interface, avec une ombre d’un pixel, et ne recouvre pas la recharge d’attaque située sous le viseur. Il disparaît avec **F1**, dans les menus, en vue à la troisième personne et lorsque le viseur ne pointe plus un bloc verrouillé. Aucun texte supplémentaire n’est affiché : la propriété du Debug Stick reste dans les messages vanilla au-dessus de la barre d’inventaire.

![Agrandissement du petit cadenas à droite du viseur, overlay de zone désactivé](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/examples/target-padlock-zoom.png)

Détail agrandi **×4** d’une capture en jeu. Le cadenas conserve sa petite taille en jeu ; cet agrandissement sert uniquement à le repérer dans le wiki.

### Grosses constructions

La géométrie des blocs statiques est réutilisée ; les formes dynamiques sont actualisées à chaque tick client et les changements d’état sont pris en compte. Le rendu écarte les formes hors du champ de la caméra, sans utiliser l’occlusion des murs : les blocs derrière un mur restent visibles.

Le serveur réutilise les positions déjà calculées lorsque le joueur et les chunks proches n’ont pas changé. Les modifications loin du joueur ne recalculent pas son affichage. Les transferts sont limités à **4 096 changements de position par joueur toutes les 5 ticks**, avec les suppressions en priorité. Une zone très dense s’affiche donc progressivement ; aucun verrou n’est supprimé de la liste pour respecter cette limite. Réduire la portée reste utile pour les constructions très denses.
