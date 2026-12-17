# Contribuer

## Branches

On ne travaille jamais directement sur `main`. Une branche par issue, nommée `type/numero-sujet` :
- `fix/3-retirer-target`
- `feat/5-arrondi-tva`
- `docs/7-changelog`

Types : `feat` (nouvelle fonction), `fix` (correction), `docs` (documentation), `chore` (rangement, config).

## Messages de commit

Format : `type: ce que fait le commit`, au présent, court. Exemples :
- `fix: retire target/ du suivi`
- `docs: ajoute le changelog`

Un commit = une seule chose.

## Pull Requests

- Une Pull Request par issue, avec `Closes #numero` dans la description pour fermer l'issue.
- La description dit ce qui change et pourquoi.
- Il faut une approbation de l'autre membre du binôme avant de fusionner.
- Le relecteur cite au moins un endroit précis du diff dans sa revue.
- `javac src/*.java` doit compiler avant la fusion.