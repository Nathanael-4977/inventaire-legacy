Hash du premier commit : 74ca90ce6ecc89fdc20566f6641fbd42d28ec0cb

J3 : Issue branche arrondi et nouvelle-tva : 18/12/2026, 22:53.
L'issue ici est une différence de code dans la méthode TotalTtc, l'un retourne total * 1.055 et l'autre retourne une TVA à 20%. C'est donc une règle métier. Il n'y a pas un code mieux que l'autre, juste une règle métier différente pour chacune. Nous choisissons de garder arrondi car elle nous parait plus logique.
