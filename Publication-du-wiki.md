# Publication et maintenance du wiki

Le wiki GitHub possède son **propre dépôt Git**, distinct du dépôt de code :

```text
https://github.com/mal0andre/ChomagerieMOD.wiki.git
```

Les fichiers Markdown à la racine deviennent les pages du wiki. `Home.md` est l'accueil ; `_Sidebar.md` fournit la navigation et `_Footer.md` le pied de page.

## Publier la copie préparée

Depuis le dossier du projet, si le clone `wiki/` a déjà été préparé et commité :

```bash
git -C wiki status
git -C wiki push origin master
```

L'authentification utilisée est celle de Git sur ton ordinateur. Ne pas placer de mot de passe ou de token dans les pages du wiki, ni les commiter dans le dépôt. Aucun changement du dépôt de code n'est envoyé par cette commande.

## Modifier une page ensuite

```bash
git -C wiki pull --ff-only
# Modifier les fichiers Markdown concernés dans wiki/.
git -C wiki add --all
git -C wiki commit -m "docs: update Chomagerie wiki"
git -C wiki push origin master
```

Sur une autre machine, cloner le dépôt `.wiki.git`. Il doit avoir été initialisé par une première page sur GitHub avant le premier clone. Ne pas forcer le push : récupérer d'abord les pages modifiées sur GitHub et résoudre les éventuels conflits.

## Mettre à jour le catalogue des recettes

Le dépôt de code fournit un script de génération :

```bash
python3 scripts/update-wiki-recipes.py
python3 scripts/verify-wiki.py
```

Il relit les recettes de `src/main/resources/data/*/recipe/` et réécrit uniquement les pages de catalogue. Vérifier le diff, puis commiter et envoyer les changements dans le dépôt du wiki.

## Règles de rédaction

- Faire correspondre la documentation au code effectivement distribué et signaler les nouveautés Unreleased.
- Mettre à jour les liens de navigation lorsqu'une page est ajoutée ou renommée.
- Vérifier les exemples JSON, les noms d'options et les permissions dans les classes concernées.
- Séparer les résultats de tests exécutés des scénarios encore à vérifier en jeu.
- Conserver les attributions et les limites du verrouillage intégral.

Référence : [GitHub — ajouter ou modifier des pages de wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).
