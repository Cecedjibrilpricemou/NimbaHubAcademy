# Bloc 1 — Mission : Garde ton serveur en vie (Processus et logs)

## 1. Lancement, identification et arrêt d'un processus (`ps` et `kill`)

### Commandes exécutées
```bash
sleep 600 &
ps aux | grep sleep
kill <PID>
ps aux | grep sleep
```

### Explication détaillée des commandes et arguments
* **`sleep 600 &`** :
  * `sleep` : Programme Linux qui met en pause un processus pendant une durée déterminée.
  * `600` : Argument précisant la durée en secondes (10 minutes).
  * `&` : Opérateur shell qui lance la tâche en arrière-plan (*background*) et rend la main au terminal tout en affichant son PID.
* **`ps aux | grep sleep`** (avant et après le `kill`) :
  * `ps` (*Process Status*) : Affiche la liste des processus actifs à un instant donné.
  * `a` (*all users*) : Inclut les processus de tous les utilisateurs.
  * `u` (*user-oriented*) : Affiche le propriétaire du processus ainsi que son utilisation CPU et mémoire RAM.
  * `x` : Inclut les processus qui ne sont pas rattachés à un terminal.
  * `|` (*pipe*) : Transmet la sortie de `ps aux` comme entrée à la commande suivante.
  * `grep sleep` : Filtre les lignes pour ne garder que celles contenant le mot-clé `sleep` (permettant de voir le processus actif avant le `kill`, puis de vérifier sa disparition après le `kill`).
* **`kill <PID>`** :
  * `kill` : Commande qui envoie par défaut le signal d'arrêt propre (`SIGTERM`, n°15) pour demander au programme de se fermer normalement.
  * `<PID>` (*Process ID*) : Argument numérique unique (2ᵉ colonne de `ps aux`) identifiant le processus ciblé.

---

## 2. Vérification de l'état d'un service et lecture des logs (`systemctl` et `journalctl`)

### Commandes exécutées
```bash
systemctl status cron -n 2 --no-pager
journalctl -u cron -n 5 --no-pager
```

### Explication détaillée des commandes et arguments
* **`systemctl status cron -n 2 --no-pager`** :
  * `systemctl` : Utilitaire principal de gestion des services `systemd` sous Linux.
  * `status` : Sous-commande demandant l'état actuel du service (actif/inactif, PID principal, consommation mémoire).
  * `cron` : Argument désignant le nom du service ciblé (le planificateur de tâches automatiques).
  * `-n 2` : Limite l'aperçu des journaux affichés en bas du statut aux 2 dernières lignes.
  * `--no-pager` : Affiche tout le résultat directement dans le terminal sans ouvrir d'outil de pagination bloquant.
* **`journalctl -u cron -n 5 --no-pager`** :
  * `journalctl` : Outil de consultation des journaux système collectés par `systemd`.
  * `-u cron` (*unit*) : Filtre uniquement les événements liés au service `cron`.
  * `-n 5` (*lines*) : Affiche uniquement les 5 dernières lignes les plus récentes.
  * `--no-pager` : Affiche la sortie directement dans le terminal sans bloquer l'invite de commande.
