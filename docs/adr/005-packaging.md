# ADR 005 : packaging de LogiAI

## Décision 1 : `>=` dans pyproject.toml et `==` dans requirements.txt

- **Choix :** `pyproject.toml` donne des versions minimales (par exemple `pandas>=2.0`), et `requirements.txt` fige les versions exactes de l'environnement Docker.
- **Pourquoi :** le package est fait pour être installé chez n'importe qui, à côté d'autres bibliothèques : `pyproject.toml` doit donc rester souple et accepter les versions égales ou supérieures. À l'inverse, l'image Docker doit être reproductible, et le modèle `model.joblib` est lié à la version de scikit-learn qui l'a entraîné : `requirements.txt` fixe donc les versions exactes.
- **Si on avait fait l'inverse, on perdrait :** avec `==` dans `pyproject.toml`, le package deviendrait impossible à installer dès qu'un autre projet utilise une version différente d'une même bibliothèque ; avec `>=` dans `requirements.txt`, deux constructions de l'image à des dates différentes pourraient installer des versions différentes, et le modèle risquerait de ne plus correspondre à la version de scikit-learn qui l'a entraîné (`InconsistentVersionWarning`).

## Décision 2 : le modèle reste à côté du package (`models/`)

- **Choix :** le modèle entraîné reste dans le dossier `models/`, séparé du package. Le wheel ne contient que le code, et la variable `LOGIAI_HOME` indique où trouver `models/` et `data/`.
- **Pourquoi :** le package contient le code de LogiAI, tandis que le modèle est un fichier indépendant qui change quand on le réentraîne. On peut ainsi remplacer le modèle sans reconstruire le package. À l'étape 5, sans `LOGIAI_HOME`, LogiAI cherchait `models/` dans le dossier courant et a échoué avec un `FileNotFoundError`.
- **Si on avait fait l'inverse, on perdrait :** en mettant le modèle dans le package, chaque réentraînement obligerait à reconstruire et à redistribuer le wheel. En le laissant à côté, on perd en simplicité : le collègue doit recevoir le dossier `models/` en plus du wheel et définir `LOGIAI_HOME`.