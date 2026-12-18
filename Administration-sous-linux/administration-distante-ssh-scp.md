# Mission Chapitre 4 — Administration à distance (`SSH`, `SCP` et diagnostic réseau)

**Environnement :** Ubuntu VM (`gourou@Gourou`)  
**Objectif :** Tester la connectivité réseau (`ping`, `curl`), inspecter les ports ouverts (`ss -tulpn`), transférer un fichier de manière sécurisée (`scp`) et ouvrir une session d'administration à distance (`ssh`).

---

## 1. Test de la connectivité réseau (`ping` et `curl`)

### Commandes exécutées
```bash
ping -c 3 8.8.8.8
curl -I https://example.com
```

### Explication des commandes et arguments
* **`ping -c 3 8.8.8.8`** :
  * `ping` : Utilitaire réseau envoyant des requêtes ICMP Echo pour tester l'accessibilité d'un hôte.
  * `-c 3` (*count*) : Limite l'envoi à 3 paquets (évite une boucle infinie sous Linux).
  * `8.8.8.8` : Adresse IP du serveur DNS public de Google utilisée pour vérifier l'accès Internet.
* **`curl -I https://example.com`** :
  * `curl` : Client de transfert de données en ligne de commande.
  * `-I` (*head*) : Récupère uniquement les en-têtes HTTP de réponse sans télécharger le corps de la page.
  * `https://example.com` : URL cible permettant de valider la résolution DNS et le trafic HTTPS.

---

## 2. Inspection des ports ouverts (`ss -tulpn`)

### Commande exécutée
```bash
ss -tulpn
```

### Explication des options
* **`ss`** (*Socket Statistics*) : Remplaçant moderne de `netstat` permettant d'analyser les connexions réseau.
* **`-t`** (*TCP*) et **`-u`** (*UDP*) : Affichent respectivement les sockets TCP et UDP.
* **`-l`** (*listening*) : Filtre uniquement les ports actuellement en écoute (en attente de connexions entrantes).
* **`-p`** (*processes*) : Affiche le nom et le PID du programme qui utilise chaque socket.
* **`-n`** (*numeric*) : Affiche les numéros de ports en chiffres (`22`, `80`, `5432`) plutôt que leurs noms de services.

**Résultat observé :** Le port TCP `22` (`0.0.0.0:22` et `[::]:22`) est bien en état `LISTEN`, confirmant que le serveur SSH est actif et prêt à recevoir des connexions.

---

## 3. Copie sécurisée d'un fichier à distance (`scp`)

### Commandes exécutées
```bash
echo "Fichier de config boutique Conakry" > ~/config_boutique.txt
scp ~/config_boutique.txt gourou@localhost:/tmp/config_recu.txt
ls -l /tmp/config_recu.txt
```

### Explication des arguments
* **`scp`** (*Secure Copy Protocol*) : Copie un fichier de manière chiffrée à travers le protocole SSH.
* **`~/config_boutique.txt`** : Chemin du fichier source sur la machine locale.
* **`gourou@localhost:/tmp/config_recu.txt`** : Destination composée du compte utilisateur distant (`gourou`), de l'hôte cible (`localhost` ou l'adresse IP du serveur distant en production), séparés par `:` du chemin de destination (`/tmp/config_recu.txt`).
* **`ls -l /tmp/config_recu.txt`** : Confirme la réception du fichier (35 octets) sur la machine cible.

---

## 4. Ouverture d'une session à distance (`ssh`)

### Commande exécutée
```bash
ssh gourou@localhost
```

### Explication et fonctionnement
* **`ssh`** (*Secure Shell*) : Ouvre un terminal chiffré sur une machine distante via le port TCP 22.
* **`gourou@localhost`** : Se connecte avec le compte utilisateur système `gourou` existant sur la machine cible (`localhost` en environnement de laboratoire, ou l'IP publique/privée `admin2@192.168.1.50` entre deux machines distinctes).
* **Résultat :** Après validation de l'empreinte ED25519 et authentification, le serveur ouvre une session interactive distante (`Welcome to Ubuntu`).
