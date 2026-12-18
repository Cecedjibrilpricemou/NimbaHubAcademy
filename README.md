# Parcours DevOps / Cloud — Nimba Hub Academy

Ce dépôt documente ma progression pratique, mes livrables et mes exercices d'administration système, réseau, sécurité et automatisation réalisés dans le cadre de ma formation **DevOps / Cloud** à **Nimba Hub Academy** (Conakry, Guinée).

---

## Structure du dépôt

```text
NimbaHubAcademy/
├── README.md
├── Phase-0-Cadrage-et-Fondamentaux/
│   ├── Cartographie_Roles_DevOps-v2.pdf
│   └── Note_de_cadrage_DevOps_Cloud-v2.pdf
├── Chapitre-1-Introduction-DevOps/
│   └── mission-killercoda.md
├── Chapitre-2-Linux-et-IA/
│   └── commande-ia-verifiee.md
└── Bloc-1-Administration-Linux/
    ├── arborescence-boutique.md
    ├── permissions-et-utilisateurs.md
    ├── processus-et-logs.md
    ├── livret-exploitation-nginx.md
    ├── automatisation-bash-cron.md
    ├── pipe-et-script-erreurs.md
    ├── diagnostic-journalctl.md
    ├── administration-distante-ssh-scp.md
    ├── acces-ssh-cle-rsync.md
    └── secrets-archive-cron.md
```

---

## Progression & Travaux réalisés

### Phase 0 — Cadrage et Fondamentaux
* **Cartographie des rôles cibles :** Analyse comparative des offres réelles pour les métiers *Ingénieur DevOps*, *Cloud Engineer*, *Platform Engineer* et *DevSecOps*.
* **Note de cadrage personnelle :** Définition de ma trajectoire vers le rôle de **Cloud Engineer (avec spécialisation DevSecOps)** dans la continuité de mon profil de développeur Fullstack.

### Chapitre 1 & 2 — Introduction DevOps, Terminal et Usage sûr de l'IA
* **Exploration système (`Killercoda`) :** Commandes d'inspection système (`uname -a`, `df -h`, `free -h`, `uptime`).
* **Vérification de commandes assistée par IA :** Décorticage complet de `tar -czvf` et validation sur `explainshell.com`.

### Bloc 1 — Administration Linux, Réseau, Sécurité et Automatisation
* **Gestion des fichiers et permissions :** Création d'arborescences (`mkdir -p`, `mv`), gestion d'utilisateurs et de groupes (`adduser`, `groupadd`, `chgrp`), et application du principe du moindre privilège (`chmod 750`, `chmod 600`).
* **Processus, Services et Logs :** Gestion des processus (`ps aux`, `kill`, `SIGTERM` vs `SIGKILL`), supervision de services `systemd` (`systemctl status/start/stop`), diagnostic d'incident sur **Nginx** (`curl -I localhost`) et analyse des journaux système (`journalctl -xe`, `-u`, `-p err`, `--since`).
* **Automatisation Bash & Cron :** Écriture de scripts exécutables (`#!/bin/bash`, `chmod +x`), filtrage et enchaînement via pipes (`grep`, `wc -l`, `|`), redirections (`>`, `>>`, `2>&1`) et planification de sauvegardes horodatées avec `cron`.
* **Administration distante & Sécurité :** Inspection réseau (`ping`, `hostname -I`, `sudo ss -tulpn`), transferts sécurisés (`scp`, `rsync -avz`), authentification sans mot de passe par clés **SSH Ed25519** (`ssh-keygen`, `ssh-copy-id`, `~/.ssh/config`) et protection de fichiers sensibles (`secrets.env` en `chmod 600`).

---

## Compétences techniques mises en pratique
* **Systèmes & Shell :** Linux (Ubuntu), Bash scripting, gestion des processus, permissions et variables d'environnement.
* **Réseaux & Sécurité :** SSH (clés Ed25519, `~/.ssh/config`), SCP, Rsync, diagnostic des sockets TCP/UDP (`ss`), principe du moindre privilège.
* **Serveurs & Automatisation :** Nginx, `systemd` / `journalctl`, archivage `tar`, planification `cron`, Git & GitHub.
