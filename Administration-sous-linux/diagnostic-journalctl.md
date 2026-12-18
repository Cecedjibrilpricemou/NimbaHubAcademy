# Atelier — Diagnostic système et surveillance avec `journalctl`

**Environnement :** Ubuntu VM (`gourou@Gourou`)  
**Date :** 18 décembre 2026

---

## 1. Exploration des événements récents

```bash
journalctl -xe -n 20 --no-pager
```

### Explication des arguments
* **`-x`** (*catalog*) : Ajoute les explications détaillées de `systemd` sous les événements reconnus.
* **`-e`** (*end*) : Positionne l'affichage directement sur les événements les plus récents.
* **`-n 20`** et **`--no-pager`** : Affiche les 20 dernières lignes directement dans le terminal sans pagination bloquante.

### Événement observé
```text
déc. 18 10:13:59 Gourou systemd[1]: Started systemd-timedated.service - Time & Date Service.
```
* **Signification :** Le gestionnaire de services `systemd` a démarré avec succès le service chargé de la synchronisation de la date et de l'heure du système.

---

## 2. Vérification du serveur SSH et tentative de connexion

```bash
systemctl status ssh --no-pager
ssh utilisateur_inconnu@localhost
```

### Résultat obtenu
```text
Unit ssh.service could not be found.
ssh: connect to host localhost port 22: Connection refused
```
* **Signification :** Il n'y a **pas de serveur SSH** (`openssh-server`) installé et en écoute sur le port 22 de cette machine, ce qui explique pourquoi la tentative de connexion locale est immédiatement refusée et qu'aucun log de connexion SSH réussie ou échouée n'est enregistré côté serveur.

---

## 3. Liste des erreurs système du jour

```bash
journalctl -p err --since today --no-pager
```

### Explication des arguments
* **`-p err`** (*priority error*) : Filtre uniquement les messages de niveau erreur (affichés en rouge).
* **`--since today`** : Limite la recherche aux événements survenus aujourd'hui depuis minuit.

### Erreurs relevées et signification
* **`déc. 18 10:05:47 Gourou kernel: KHO: Failed to reserve lowmem scratch buffer`** : Le noyau Linux n'a pas pu réserver une zone mémoire tampon basse au démarrage (sans impact sur la machine virtuelle).
* **`déc. 18 10:06:33 Gourou kernel: piix4_smbus 0000:00:07.3: SMBus Host Controller not enabled!`** : Le contrôleur matériel SMBus virtuel n'est pas activé dans l'hyperviseur, un avertissement classique sur une VM.
* **`déc. 18 10:06:36 Gourou kernel: Bluetooth: hci0: unexpected cc 0x0c12 length: 2 < 3`** et **`Opcode 0x0c12 failed: -38`** : Le pilote Bluetooth a reçu une réponse matérielle incomplète lors de l'initialisation de l'adaptateur virtuel.
* **`déc. 18 10:06:45 Gourou gdm-password][2917]: gkr-pam: unable to locate daemon control file`** : Le module d'authentification du trousseau de clés GNOME n'a pas trouvé son fichier de contrôle au moment de l'ouverture de session.
* **`déc. 18 10:06:53 Gourou kernel: /dev/sr0: Can't open blockdev`** : Le système a tenté d'accéder au lecteur CD/DVD virtuel (`/dev/sr0`) alors qu'aucun disque ISO n'y est inséré.
