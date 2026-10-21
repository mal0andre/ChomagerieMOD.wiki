# Commandes et raccourcis

## Interface client

| Action | Accès |
| --- | --- |
| Ouvrir les réglages | **K** par défaut |
| Modifier la touche | Contrôles Minecraft, catégorie Chomagerie |
| Ouvrir depuis les mods | Écran de configuration ModMenu, si installé |
| Changer de catégorie | All, ShulkerRefill, Team Tag |

## Commandes client enregistrées

```text
/chomagerie shulkerrefill toggle
/chomagerie shulkerrefill enable
/chomagerie shulkerrefill disable
/chomagerie shulkerrefill status
```

Elles modifient les préférences du client Chomagerie et les synchronisent au serveur. Elles ne sont pas des commandes de console serveur.

## Commandes administrateur

Les règles de piétinement utilisent `/gamerule` ; voir [Protection des cultures](Protection-des-cultures). Les équipes vanilla restent administrables avec les commandes Minecraft habituelles, en tenant compte des équipes internes `chom_` créées pour les tags.

Dans la version en développement, **`/chomagerie reload`** recharge `config/chomagerie/block-tools.json`, pour les opérateurs de niveau 2 minimum et la console serveur. Les erreurs conservent les réglages actifs. Si l’activation de la recette du Debug Stick change, le rechargement des données Minecraft est automatique. Voir [Configuration serveur](Configuration-serveur).

Aucune commande `/chomteam`, `/teamtag`, `/lock` ou `/unlock` n’est enregistrée. Le verrouillage se fait avec les objets.

## Gestes de construction

| Objet | Clic gauche | Clic droit |
| --- | --- | --- |
| Debug Stick | Choisir une propriété | Changer la valeur choisie |
| Rayon de miel | Action normale Minecraft | Verrouiller tout l'état du bloc |
| Hache | Action normale Minecraft | Sur un bloc verrouillé : retirer le verrou |

Maj inverse le parcours du Debug Stick. Voir [Debug Stick](Debug-Stick) et [Verrouillage](Verrouillage-des-blocs).

## Raccourci de l’overlay (Unreleased)

**H** active ou désactive l’overlay des verrous sans ouvrir le menu, avec sauvegarde du choix. La touche est réassignable dans les contrôles Minecraft, catégorie **Chomagerie**. L’action nécessite un serveur équipé de cette fonctionnalité et ne se déclenche pas lorsque tu écris dans un menu.
