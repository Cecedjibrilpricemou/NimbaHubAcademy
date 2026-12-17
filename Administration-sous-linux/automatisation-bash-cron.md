# Mission Chapitre 3 — Automatisation (Bash, Cron et Grep)

**Environnement :** Ubuntu (`gourou@Gourou`)  
**Objectif :** Automatiser une sauvegarde horodatée (`sauvegarde.sh`), analyser les erreurs d'un fichier journal (`analyse_logs.sh`) et planifier l'exécution nocturne via `cron`.

---

## 1. Préparation de l'environnement de test

```bash
mkdir -p ~/mon_app ~/backups
touch ~/mon_app/index.html ~/mon_app/config.env
echo -e "INFO: Serveur demarre\nERROR: Connexion base de donnees echouee\nINFO: Requete OK\nERROR: Timeout API" > ~/app.log
```

### Explication des commandes et arguments
* **`mkdir -p ~/mon_app ~/backups`** : La commande `mkdir` crée les répertoires, et l'option `-p` crée toute l'arborescence nécessaire sans afficher d'erreur si les dossiers existent déjà.
* **`touch ~/mon_app/index.html ~/mon_app/config.env`** : Crée deux fichiers vides dans le dossier source à sauvegarder.
* **`echo -e "..." > ~/app.log`** : L'option `-e` permet d'interpréter les retours à la ligne (`\n`) et la redirection `>` écrit ces lignes de logs simulées dans le fichier `app.log`.

---

## 2. Script n°1 — Sauvegarde horodatée (`sauvegarde.sh`)

```bash
#!/bin/bash
DATE=$(date +%Y-%m-%d_%H-%M-%S)
DEST="$HOME/backups/sauvegarde_$DATE.tar.gz"

tar -czf "$DEST" -C "$HOME" mon_app
echo "Sauvegarde reussie : $DEST"
```

### Explication ligne par ligne et des arguments
* **`#!/bin/bash`** (*Shebang*) : Indique au système Linux d'utiliser l'interpréteur Bash pour exécuter le script.
* **`DATE=$(date +%Y-%m-%d_%H-%M-%S)`** : Exécute la commande `date` avec le format `Année-Mois-Jour_Heure-Minute-Seconde` et stocke le résultat dans la variable `DATE`.
* **`DEST="$HOME/backups/sauvegarde_$DATE.tar.gz"`** : Définit le chemin complet de l'archive finale. L'utilisation de la variable d'environnement `$HOME` (au lieu de `~`) garantit que le chemin fonctionnera même lors d'une exécution automatique par `cron`, et les guillemets protègent contre d'éventuels espaces.
* **`tar -czf "$DEST" -C "$HOME" mon_app`** : L'utilitaire `tar` crée une nouvelle archive (`-c`), la compresse avec gzip (`-z`), et nomme le fichier de sortie (`-f "$DEST"`). L'option `-C "$HOME"` demande à `tar` de se placer dans le répertoire personnel avant d'archiver uniquement le dossier `mon_app`.

---

## 3. Script n°2 — Analyse des erreurs dans les logs (`analyse_logs.sh`)

```bash
#!/bin/bash
LOG_FILE="$HOME/app.log"
NB_ERREURS=$(grep -c "ERROR" "$LOG_FILE")

echo "Fichier analyse : $LOG_FILE"
echo "Nombre total d'erreurs trouvees : $NB_ERREURS"
echo "--- Detail des erreurs ---"
grep "ERROR" "$LOG_FILE"
```

### Explication ligne par ligne et des arguments
* **`LOG_FILE="$HOME/app.log"`** : Stocke le chemin absolu du fichier de journal à inspecter.
* **`NB_ERREURS=$(grep -c "ERROR" "$LOG_FILE")`** : La commande `grep` recherche le motif `"ERROR"` dans le fichier cible, et l'option `-c` (*count*) retourne uniquement le nombre total de lignes correspondantes (ici `2` erreurs).
* **`grep "ERROR" "$LOG_FILE"`** : Affiche ensuite en intégralité chacune des lignes contenant le mot-clé `ERROR`.

---

## 4. Droits d'exécution et planification nocturne avec Cron

```bash
chmod +x ~/sauvegarde.sh ~/analyse_logs.sh
(crontab -l 2>/dev/null; echo "0 2 * * * /home/gourou/sauvegarde.sh >> /home/gourou/backup.log 2>&1") | crontab -
```

### Explication des commandes et de la ligne Cron
* **`chmod +x ~/sauvegarde.sh ~/analyse_logs.sh`** : L'option `+x` ajoute la permission d'exécution aux deux fichiers scripts.
* **`(crontab -l 2>/dev/null; echo "...") | crontab -`** : Lit la liste actuelle des tâches planifiées (`crontab -l`) en masquant les messages d'erreur si la liste est vide (`2>/dev/null`), ajoute la nouvelle ligne de planification, et injecte le tout dans `crontab` via le pipe `|`.
* **Syntaxe de la ligne cron (`0 2 * * * /home/gourou/sauvegarde.sh >> /home/gourou/backup.log 2>&1`) :**
  * `0` : À la minute `0`.
  * `2` : À `2` heures du matin.
  * `* * *` : Tous les jours du mois, tous les mois de l'année et tous les jours de la semaine (exécution quotidienne chaque nuit à 02h00).
  * `/home/gourou/sauvegarde.sh` : Chemin absolu du script exécuté.
  * `>> /home/gourou/backup.log` : Ajoute la sortie standard à la fin du fichier journal `backup.log` sans écraser l'historique.
  * `2>&1` : Redirige également les éventuels messages d'erreur (flux `2`) vers la sortie standard (flux `1`) afin de tout conserver dans le fichier de log.
