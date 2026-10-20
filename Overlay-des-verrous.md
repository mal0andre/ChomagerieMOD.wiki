# Overlay des verrous

L’overlay affiche les **blocs verrouillés dans la couleur choisie (rouge par défaut)**, avec un contour et un remplissage léger visibles même à travers les autres blocs. Les blocs non verrouillés ne sont pas colorés.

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

La couleur est une préférence propre à chaque client, enregistrée au format `#RRGGBB`. Une couleur absente ou invalide utilise le rouge par défaut.

Il n’est pas nécessaire de tenir un outil ni d’être opérateur. La surbrillance suit la forme du bloc (vitres, barrières, escaliers, etc.). Si le bloc n’a pas de forme de sélection, une boîte occupe sa case.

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
