# 4. Entities et value objects

## Accompagnement

![Modèle accompagnement](modele-accompagnement.png)

`Dossier` et `Version` sont des entities : on doit pouvoir les retrouver, et ils évoluent (un dossier change de statut, une version reçoit une revue). Le reste, ce sont des value objects : si une valeur change, on en crée un nouveau.

Règles à respecter (invariants) :

- un dossier est imprimable seulement si sa dernière version a une revue sans défaut bloquant
- on ne peut plus déposer de version une fois le dossier imprimable

## Contrôle qualité

![Modèle contrôle qualité](modele-controle-qualite.png)

`Inspection` est la seule entity. Une `Mesure` de 50,2 mm est égale à une autre mesure de 50,2 mm, donc c'est un value object. La tolérance et la mesure sont optionnelles, parce que certains critères ne se mesurent pas (la couleur par exemple).

Règles à respecter (invariants) :

- pas de verdict tant que tous les critères n'ont pas un résultat
- le verdict est conforme seulement si tous les critères sont respectés
- une fois le verdict rendu, l'inspection ne change plus

Dans les deux cas, on passe toujours par l'aggregate root (`Dossier` ou `Inspection`) pour modifier quelque chose.
