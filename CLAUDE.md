# Portfolio Thomas-RichardLeclerc

Site personnel publié sur GitHub Pages à l'adresse thomas-richardleclerc.github.io.

## Contraintes techniques

- HTML, CSS et JavaScript écrits à la main. Aucun framework, aucune dépendance npm.
- Pas d'outil de build : les fichiers du dépôt sont servis tels quels.
- Tout tient dans `index.html` : structure, styles et script dans un seul fichier.
- Les polices sont hébergées dans `polices/`, aucun appel à un service tiers.

## Workflow Git

- Jamais de commit direct sur `main`.
- Une issue, puis une branche, puis une pull request qui ferme l'issue avec `Closes #n`.
- Après le merge : supprimer la branche sur le serveur, en local, puis `git fetch --prune`.

## Publication

- GitHub Pages publie le site automatiquement à chaque modification de `main`.
- Il n'y a pas de workflow à maintenir dans le dépôt : la publication est assurée par GitHub.

## Données

- Les chiffres de la veille vivent dans `veille.json`, lu au chargement de la page.
- Les mêmes valeurs sont recopiées en attributs dans `index.html` : elles ne servent que si la page est ouverte hors serveur.

## Langue

- Répondre en français.
