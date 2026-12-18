### Ajouté
- README.md : présentation du projet et comment le lancer.
- CONTRIBUTING.md : règles pour les branches, les messages de commit et les Pull Requests.
- LICENSE : licence MIT.
- .env.example : liste des variables de configuration, sans valeur.
- AUDIT.md : liste des défauts trouvés et ce qui a été fait.

### Modifié
- Le total TTC du panier est arrondi au centime (#8).
- Le taux de TVA passe à 20 % après la résolution du conflit entre arrondi et nouvelle-tva (#6, #PR)

### Sécurité
- Le fichier .env, qui contenait une clé d'API, a été retiré de tout l'historique avant la publication (#3).
- .gitignore ajouté : .env, les fichiers compilés et les sauvegardes ne peuvent plus être commités (#7).

### Supprimé
- Branche morte test-marc, après vérification qu'elle ne contenait qu'un commentaire (#5).
