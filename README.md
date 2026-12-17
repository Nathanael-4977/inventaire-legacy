# inventaire-legacy

Petit projet Java de gestion de panier et de stock.
- `Panier` calcule le total TTC des articles ajoutés.
- `Stock` gère les entrées et les sorties de marchandise.

## Lancer le projet

Il faut un JDK 17 ou plus récent.

    javac src/*.java
    java -cp src Panier

Pour la configuration du paiement, copier `.env.example` en `.env` et remplir les valeurs.
Le fichier `.env` n'est jamais commité.

## Contribuer

Les règles (noms des branches, messages de commit, Pull Requests) sont dans [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

MIT, voir [LICENSE](LICENSE).