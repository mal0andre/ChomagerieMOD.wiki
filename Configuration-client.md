# Configuration client

Les préférences du joueur sont enregistrées dans **`config/chomagerie.json`**. Elles se règlent principalement avec **K** ou ModMenu.

## Onglets

- **All** : toutes les options affichées dans le menu.
- **ShulkerRefill** : activation, messages, son et filtre de noms.
- **Team Tag** : activation, texte, mode de couleur et couleurs du dégradé.
- **Verrous** : activation de l’[overlay](Overlay-des-verrous), choix de la couleur de surbrillance et portée de 8 à 128 blocs (32 par défaut). Nécessite le mod sur le client et le serveur.

Les options du menu sauvegardent les préférences et transmettent les paramètres concernés au serveur. Modifier un fichier à la main pendant que le jeu fonctionne peut être écrasé par une sauvegarde du menu ; préférer le menu ou fermer le jeu.

## Exemple de préférences

Cet exemple contient les sections utiles aux fonctionnalités principales ; les autres valeurs conservent leurs défauts.

```json
{
  "shulkerRefill": {
    "enabled": true,
    "showRefillMessages": true,
    "playSounds": true,
    "filterByName": false,
    "shulkerNameFilter": "restock same",
    "shulkerNameFilters": ["restock same"]
  },
  "lockOverlay": {
    "enabled": false,
    "distance": 32,
    "color": "#FF3030",
    "showTargetLock": true
  },
  "teamTag": {
    "enabled": false,
    "tag": "",
    "colorMode": "MANUAL",
    "selectedColor": "AQUA",
    "gradientColors": ["#977272", "#E32B2B"]
  }
}
```

`shulkerNameFilter` est conservé pour la compatibilité avec l'ancien filtre à un seul nom. Utiliser désormais `shulkerNameFilters` pour la liste complète. Le format historique du dégradé à deux extrémités est aussi normalisé vers une liste de couleurs.

La section `notifications` existe dans le fichier ; les messages et sons de ShulkerRefill sont directement pilotés par les options `showRefillMessages` et `playSounds` de sa propre section.

## Ce que le client ne contrôle pas

Les autorisations du Debug Stick, les verrous au miel, leur consommation et les règles de piétinement sont des paramètres serveur. Voir [Configuration serveur](Configuration-serveur).

L’option `showTargetLock` est ajoutée dans **Unreleased**, après 1.6.0. Elle affiche un petit cadenas à droite du viseur pour le bloc verrouillé visé, même si l’overlay est coupé. L’ancien réglage de propriété du Debug Stick n’est plus utilisé ; les messages vanilla restent au-dessus de la barre d’inventaire. Le raccourci **H**, configurable dans les contrôles Minecraft, active l’overlay et conserve son état dans `lockOverlay.enabled`.
