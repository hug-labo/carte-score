# Carte-Score — site prêt à publier

Ce dossier contient l'application Carte-Score déjà compilée, plus la liste des golfs (`data/golfs.json`).

## Mise en ligne (GitHub + Render)
1. Créez un dépôt GitHub `carte-score` et envoyez-y **le contenu** de ce dossier.
2. Sur Render : **New › Blueprint**, choisissez le dépôt. Le fichier `render.yaml` règle tout
   (site statique, pages de l'app, autorisation de lecture de `data/golfs.json` par l'application Android).
3. Gardez le nom de service `carte-score` → adresse `https://carte-score.onrender.com`.

## Mettre à jour les golfs
Modifiez `data/golfs.json`, **changez la valeur `version`**, puis envoyez sur GitHub.
Render republie seul ; les téléphones récupèrent la nouvelle liste à l'ouverture
ou avec le bouton « Mettre à jour les golfs ».
