# Chapitre 2 — Commande IA vérifiée

## 1. Demande précise (Prompt) et commande obtenue
* **Prompt :** « Sur Ubuntu 22.04, quelle commande simple permet de compresser et sauvegarder tout mon dossier `projet` dans un fichier nommé `sauvegarde.tar.gz` ? »
* **Commande proposée :** `tar -czvf sauvegarde.tar.gz projet/`

## 2. Décorticage morceau par morceau (validé sur explainshell.com)
* `tar` : Utilitaire Linux permettant de regrouper plusieurs fichiers en une seule archive.
* `-c` (*create*) : Crée une nouvelle archive.
* `-z` (*gzip*) : Compresse l'archive au format gzip pour réduire sa taille.
* `-v` (*verbose*) : Affiche la liste des fichiers traités pendant l'opération.
* `-f` (*file*) : Spécifie le nom du fichier d'archive à créer.
* `sauvegarde.tar.gz` : Nom du fichier final généré.
* `projet/` : Dossier source à sauvegarder.

## 3. Analyse du risque en cas d'erreur
Si l'option `-c` (*create*) était remplacée par `-x` (*extract*), ou si un nom de fichier existant était passé après `-f`, des données critiques pourraient être écrasées sans confirmation.
