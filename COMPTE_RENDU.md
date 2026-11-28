# Compte rendu : faire de LogiAI un package

**Noms :** Flija, Eddhibi **Groupe :** 4

## Étape 1 : le problème
- Dans `Atelier4` : `import logiai` affiche `C:\Users\User\Documents\Atelier4\logiai\__init__.py`.
- Depuis `Documents` : `ModuleNotFoundError: No module named 'logiai'`.
- Pour utiliser LogiAI, mon collègue doit se placer dans le dossier du projet (ou copier le dossier `logiai/` chez lui), parce que Python ne cherche `logiai` que dans le dossier courant tant qu'il n'est pas installé.

## Étape 3 : installation en mode éditable
Après `pip install -e ".[api,dev]"`, `pytest` n'avait plus qu'un échec (la commande n'existait pas encore), puis 55 tests verts après l'étape 4.

## Étape 4 : la commande et le cas pluie_mm = 500
- `logiai-predict livraison.json` : `Probabilité de retard : 73 % (ALERTE)`. `pytest` : 55 passed.
- Avec `pluie_mm` = 500, la commande répond `Probabilité de retard : 100 % (ALERTE)`, sans aucune erreur.
- API, 500 mm **sans clé** : 401 `{"detail": "Clé API manquante"}`.
- API, 500 mm **avec clé** : 422, `{"detail": [{"type": "less_than_equal", "loc": ["body", "pluie_mm"], "msg": "Input should be less than or equal to 100", "input": 500, "ctx": {"le": 100}}]}`. Avec 8 mm et la même clé : 200.
- Pourquoi : l'API valide les données avec le schéma Pydantic de `schemas.py`, où `pluie_mm` est limité par `Field(ge=0, le=100)`. Une valeur hors limites est refusée avant d'arriver au modèle. La commande `logiai-predict` ne passe pas par ce schéma : `cli.py` appelle directement `Predictor().predict(...)`, qui envoie les valeurs telles quelles au modèle. Le modèle accepte n'importe quel nombre et extrapole, d'où `100 % (ALERTE)` pour une pluie impossible. La validation est dans l'API, pas dans le package : la commande contourne cette protection. Pour que la commande refuse aussi les valeurs aberrantes, il faudrait valider dans `Predictor` (ou réutiliser le schéma) plutôt que seulement dans l'API.

## Étape 5 : le wheel dans un environnement vide
- Le wheel contient `logiai/` (avec `api/` et `cli.py`), sans `models/`, `data/`, `tests/` ni `.env`.
- Sans `LOGIAI_HOME` : `FileNotFoundError: [Errno 2] No such file or directory: 'C:\\Users\\User\\AppData\\Local\\Temp\\essai\\models\\model.joblib'`
- Avec `LOGIAI_HOME` : `Probabilité de retard : 73 % (ALERTE)`
- Explication : le wheel contient le code de `logiai/`, pas `models/` ni `data/`. Sans `LOGIAI_HOME`, LogiAI cherche `models/` dans le dossier courant, où il n'y a rien. Il faut livrer le modèle à côté du wheel.

## Étape 6 : LogiAI dans le conteneur
- `docker compose ps` : `logiai-api` Up (healthy), `logiai-web` Up.
- `logiai.__file__` = `/usr/local/lib/python3.11/site-packages/logiai/__init__.py`
- `ls /app` : `data  models  requirements.txt`, mais pas `logiai`.
- Vérifications : sans clé 401 (« Clé API manquante »), avec clé 200 (probabilité 0.732, alerte true). Rien n'a changé pour l'utilisateur.

## Étape 7 : livrables
- `docs/adr/005-packaging.md` : `>=` dans `pyproject.toml` et `==` dans `requirements.txt`, modèle laissé à côté du package.

## Lien de la pull request
https://github.com/khadijafl/Atelier4/pull/3