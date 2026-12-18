# Exercice noté — Accès SSH par clé (`ed25519`), raccourci `~/.ssh/config` et synchronisation `rsync`

**Environnement :** Ubuntu VM (`gourou@Gourou`)  
**Objectif :** Configurer une authentification SSH sans mot de passe par paire de clés cryptographiques, simplifier l'accès via `~/.ssh/config` et synchroniser un répertoire applicatif avec `rsync`.

---

## 1. Génération de la paire de clés cryptographiques (`ssh-keygen`)

### Commande exécutée
```bash
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
```

### Explication des arguments
* **`ssh-keygen`** : Utilitaire de création de paires de clés d'authentification SSH.
* **`-t ed25519`** (*type*) : Sélectionne l'algorithme cryptographique moderne Ed25519 (plus rapide et plus sûr que RSA).
* **`-N ""`** (*new passphrase*) : Définit une phrase secrète vide afin d'autoriser les connexions et synchronisations automatisées sans saisie manuelle.
* **`-f ~/.ssh/id_ed25519`** (*file*) : Spécifie le chemin de sauvegarde de la clé privée (`~/.ssh/id_ed25519`, à conserver strictement secrète) et de la clé publique associée (`~/.ssh/id_ed25519.pub`).

---

## 2. Déploiement de la clé publique sur le serveur (`ssh-copy-id`)

### Commande exécutée
```bash
ssh-copy-id gourou@localhost
```

### Explication
* **`ssh-copy-id`** : Copie automatiquement le contenu de la clé publique (`~/.ssh/id_ed25519.pub`) dans le fichier `~/.ssh/authorized_keys` du compte utilisateur cible (`gourou`), permettant au serveur d'authentifier la clé privée lors des connexions suivantes.

---

## 3. Création d'un alias SSH (`~/.ssh/config`) et test sans mot de passe

### Commandes exécutées
```bash
cat << 'EOF' > ~/.ssh/config
Host mon-serveur
    HostName localhost
    User gourou
    IdentityFile ~/.ssh/id_ed25519
EOF
chmod 600 ~/.ssh/config
ssh mon-serveur
```

### Explication des directives et permissions
* **`Host mon-serveur`** : Définit le raccourci (alias) utilisable directement en ligne de commande.
* **`HostName localhost`** : Indique l'adresse IP ou le nom d'hôte réel du serveur distant.
* **`User gourou`** : Définit le compte utilisateur distant par défaut.
* **`IdentityFile ~/.ssh/id_ed25519`** : Indique le chemin de la clé privée à présenter automatiquement.
* **`chmod 600 ~/.ssh/config`** : Restreint les permissions du fichier en lecture/écriture uniquement pour son propriétaire (exigence de sécurité d'OpenSSH).
* **`ssh mon-serveur`** : Ouvre instantanément une session distante sans demander de mot de passe.

---

## 4. Synchronisation différentielle d'un répertoire (`rsync`)

### Commandes exécutées
```bash
mkdir -p ~/projet_web && touch ~/projet_web/index.html ~/projet_web/style.css
rsync -avz ~/projet_web/ mon-serveur:/tmp/projet_web/
```

### Explication des options et arguments
* **`rsync`** (*Remote Sync*) : Outil de synchronisation intelligente qui compare la source et la destination pour ne transférer que les fichiers nouveaux ou modifiés.
* **`-a`** (*archive*) : Copie récursivement les dossiers en préservant les permissions, dates et propriétaires.
* **`-v`** (*verbose*) : Affiche le détail des fichiers transférés (`index.html`, `style.css`).
* **`-z`** (*compress*) : Compresse les données à la volée pendant le transfert réseau.
* **`~/projet_web/`** : Dossier source local (le `/` final indique de copier le contenu du répertoire).
* **`mon-serveur:/tmp/projet_web/`** : Destination distante exploitant directement l'alias configuré dans `~/.ssh/config`.
