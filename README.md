# Parcours DevOps & Cloud — Nimba Hub Academy

Bienvenue sur mon dépôt d'apprentissage et de pratique **DevOps & Cloud** réalisé dans le cadre de ma formation à la **Nimba Hub Academy** (Conakry, Guinée).

Ce dépôt centralise l'ensemble de mes travaux pratiques, scripts d'automatisation, livrets d'exploitation et notes techniques.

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
    └── acces-ssh-cle-rsync.md
```

---

## Progression détaillée

### Phase 0 — Cadrage et Fondamentaux
* **Cartographie des rôles DevOps :** Analyse comparative des offres du marché (*Ingénieur DevOps*, *Cloud Engineer*, *Platform Engineer*, *DevSecOps*) et mise en parallèle avec le cursus.
* **Note de cadrage personnelle :** Définition de mon objectif cible (**Cloud Engineer** avec spécialisation **DevSecOps** autour d'AWS et Azure) dans la continuité de mon profil de développeur Fullstack.

### Chapitre 1 — Découverte de la culture DevOps
* **Mission Killercoda :** Prise en main d'un environnement Ubuntu en ligne, exécution de commandes de diagnostic système (`uname -a`, `df -h`, `free -h`, `uptime`) et synthèse des enjeux de fiabilité en Guinée.

### Chapitre 2 — Ligne de commande Linux et usage sûr de l'IA
* **Mission Commande IA vérifiée :** Formulation d'un prompt contextualisé, décomposition argument par argument de la commande `tar -czvf`, confrontation avec `explainshell.com` et analyse des risques.

### Bloc 1 — Administration Linux, Automatisation et Réseau
* **Arborescence et fichiers (`mkdir -p`, `touch`, `mv`, `ls -R`) :** Structuration d'un environnement applicatif (`~/boutique`).
* **Permissions et principe du moindre privilège (`chmod`, `chgrp`, `adduser`, `groupadd`) :** Sécurisation d'un répertoire de configuration (`750` attribué au groupe `devs`).
* **Gestion des processus et services (`ps aux`, `kill`, `systemctl`, `journalctl`) :** Identification de PID, arrêt propre de processus (`SIGTERM`) et inspection de journaux système.
* **Livret d'exploitation Nginx :** Installation, simulation d'incident (`stop`), diagnostic via `systemctl`/`journalctl`, rétablissement et contrôle HTTP (`curl -I localhost`).
* **Automatisation Bash, Cron et Grep (`sauvegarde.sh`, `analyse_logs.sh`, `crontab`) :** Sauvegardes horodatées automatisées chaque nuit à 02h00 et extraction d'erreurs dans les logs.
* **Pipelines Unix et redirections (`|`, `>`, `>>`, `wc -l`) :** Chaînage de commandes pour le comptage et la génération automatique de rapports d'incidents (`rapport_erreurs.sh`).
* **Diagnostic système avec `journalctl` :** Analyse des événements récents (`-xe`), vérification du service SSH et filtrage des erreurs système du jour (`-p err --since today`).
* **Administration à distance (`ping`, `curl`, `ss -tulpn`, `scp`, `ssh`) :** Contrôle de connectivité réseau, audit des ports TCP/UDP en écoute, transfert sécurisé de fichiers et prise de main à distance.
* **Accès SSH par clé & synchronisation (`ssh-keygen`, `ssh-copy-id`, `~/.ssh/config`, `rsync`) :** Authentification sans mot de passe via clés Ed25519, configuration d'alias client SSH et déploiement différentiel avec `rsync`.

---

## Compétences techniques mises en pratique
* **Systèmes & Shell :** Ubuntu Linux, Bash Scripting, Cron, gestion des utilisateurs et permissions.
* **Réseau & Sécurité :** SSH (clés Ed25519, `~/.ssh/config`), SCP, Rsync, diagnostic réseau (`ss`, `ping`, `curl`), principe du moindre privilège.
* **Outils & Versionnement :** Git, GitHub, Killercoda, Docker, Kubernetes, bases AWS & Azure.
