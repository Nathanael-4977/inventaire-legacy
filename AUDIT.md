Dans le dossier de abse (inventaire_legay), le fichier .env n'est pas ignoré par gitignore. Donc il à été et sera commit à chaques fois et sera donc visible de tout le monde. Pour changer ca, il faudrait le retirer de tout l'historique et l'ajouter au .gitignore.

Les noms des commits sont très mauvais. Quand on fait un git lg, les commit sont "ca marche ???", "fix", "fix 2", "final", "final VRAI", etc. Avec ca, on ne comprends rien a ce qui à été fait pour chacun des commits. Pour changer ça, il n'y a pas vraiment grand chose de possibe. Je laisserai tel quel mais ferai de meillerus commits a partir de maintenant. Peut être fixer un format pour les prochains commits.

En faisant un git lg, on remarque un probable conflit de branches. Avec un git diff main, on voit que les branches nouvelle-tva et arrondi ont changé la même ligne. Pour regler ça, il faudrait choisir quel commit est le meilleur et le fusionner avec une PR.

Encore une fois avec un git lg, on voit que la branche test-marc n'a pas été merge dans le main. De plus, on voit qu'elle rajoute seulement un commentaire //essai sans rien faire d'autre. Pour regler ca, je la supprimerai simplement de github.


Si le dépot avait été public, on aurait du prévenir tous ceux qui l'utilisent pour qu'ils fassent un nouveau clone qui n'aurait plus le ficier .env. Il aurait fallu créer une nouvelle clé, purger le cache et vérifier que la clé n'a été utiliser par personne.