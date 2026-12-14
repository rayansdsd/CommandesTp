# TP Commandes et livraisons

Ce dépôt contient le notebook de l'étude de cas, les données CSV et GeoJSON, et l'environnement Docker pour JupyterLab, Spark et MongoDB.

## Démarrage

Prérequis : Docker Desktop et Git LFS. Après le clonage, exécuter `git lfs pull` pour récupérer `data/commandes.csv`.

Depuis la racine du dépôt :

```powershell
docker compose up --build -d
```

Ouvrir ensuite <http://localhost:8888>, puis `notebooks/exercice_livraisons.ipynb`. Exécuter les cellules dans l'ordre avec le noyau Python 3 du serveur Jupyter.

Pour arrêter les services :

```powershell
docker compose down
```

Les données sont dans `data/`. Le dossier `resultats/` accueille les sorties du notebook ; `events/` contient les journaux Spark. Ces sorties ne sont pas suivies par Git.
