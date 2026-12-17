# Bloc 1 — Permissions et utilisateurs Linux

## 1. Commandes exécutées
```bash
mkdir -p ~/projet/{src,logs,config}
sudo adduser testuser
sudo groupadd devs
chmod 750 ~/projet/config
sudo chgrp devs ~/projet/config
ls -la ~/projet
```

## 2. Résultat et principe du moindre privilège
* Le dossier `config/` affiche les droits `drwxr-x---` (`750`) et appartient au groupe `devs`.
* **Pourquoi éviter `chmod 777` :** Accorder tous les droits (`rwxrwxrwx`) permet à n'importe quel utilisateur ou processus compromis sur le serveur de lire des secrets, injecter du code malveillant ou supprimer les fichiers de l'application.
