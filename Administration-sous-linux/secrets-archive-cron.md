# Mission — Verrouille et sauvegarde (`chmod 600`, `tar` et `cron`)

**Environnement :** Ubuntu VM (`gourou@Gourou`)  
**Objectif :** Protéger un fichier contenant des secrets sensibles avec des permissions restrictives, créer une archive compressée de sauvegarde et planifier son exécution automatique nocturne via `cron`.

---

## 1. Commandes exécutées

```bash
# Création du dossier et du fichier de secrets
mkdir -p ~/pojet-securite
echo "DB_PASSWORD=passworddelabd1234" > ~/pojet-securite/secrets.env

# Verrouillage strict du fichier en 600 (-rw-------)
chmod 600 ~/pojet-securite/secrets.env

# Création de l'archive compressée tar
tar -czf ~/pojet-securite/sauvegarde_projet.tar.gz -C ~ pojet-securite

# Planification automatique quotidienne à 03h00 via cron
(crontab -l 2>/dev/null; echo "0 3 * * * tar -czf /home/gourou/sauvegarde_auto.tar.gz -C /home/gourou pojet-securite") | crontab -

# Vérification finale des permissions, de l'archive et de la crontab
ls -l ~/pojet-securite
crontab -l
```

---

## 2. Explication détaillée des commandes et arguments

### A. Verrouillage du fichier de secrets (`chmod 600`)
* **`mkdir -p ~/pojet-securite`** : Crée le dossier de travail dans le répertoire personnel (`/home/gourou`), l'option `-p` évitant toute erreur s'il existe déjà.
* **`echo "DB_PASSWORD=passworddelabd1234" > ~/pojet-securite/secrets.env`** : Écrit la variable sensible dans le fichier `secrets.env` via la redirection (`>`).
* **`chmod 600 ~/pojet-securite/secrets.env`** :
  * `6` (propriétaire `gourou`) : Lecture (`4`) + Écriture (`2`) = `rw-`.
  * `0` (groupe) : Aucun droit = `---`.
  * `0` (autres utilisateurs) : Aucun droit = `---`.
  * Résultat vérifié avec `ls -l` : **`-rw-------`**.

### B. Archivage et compression (`tar`)
* **`tar -czf ~/pojet-securite/sauvegarde_projet.tar.gz -C ~ pojet-securite`** :
  * `tar` : Utilitaire Linux d'archivage.
  * `-c` (*create*) : Crée une nouvelle archive.
  * `-z` (*gzip*) : Compresse l'archive au format `.gz`.
  * `-f ~/pojet-securite/sauvegarde_projet.tar.gz` (*file*) : Définit le chemin et le nom du fichier généré.
  * `-C ~ pojet-securite` : Se déplace dans le répertoire personnel (`~`) avant d'archiver uniquement le dossier `pojet-securite`.

### C. Planification nocturne (`cron`)
* **`0 3 * * * tar -czf /home/gourou/sauvegarde_auto.tar.gz -C /home/gourou pojet-securite`** :
  * `0` : À la minute `0`.
  * `3` : À `3h` du matin.
  * `* * *` : Tous les jours du mois, tous les mois de l'année et tous les jours de la semaine.
  * Utilisation des chemins absolus (`/home/gourou/...`) pour garantir l'exécution par le démon `cron`.
