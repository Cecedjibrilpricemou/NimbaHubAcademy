# NimbaHubAcademy — Parcours Cloud Engineer / DevSecOps

Bienvenue sur mon dépôt de suivi de formation **DevOps & Cloud** (basé à Conakry, Guinée).  
Ce portfolio rassemble mes travaux pratiques, scripts d'automatisation, livrets d'exploitation et notes techniques validés au fil des chapitres.

---

## Arborescence du dépôt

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
├── Bloc-1-Administration-Linux/
│   ├── Cours_Complet_Linux_DevOps_Phase1.md
│   ├── arborescence-boutique.md
│   ├── permissions-et-utilisateurs.md
│   ├── processus-et-logs.md
│   ├── livret-exploitation-nginx.md
│   ├── automatisation-bash-cron.md
│   ├── pipe-et-script-erreurs.md
│   ├── diagnostic-journalctl.md
│   ├── administration-distante-ssh-scp.md
│   ├── acces-ssh-cle-rsync.md
│   ├── secrets-archive-cron.md
│   ├── durcissement-serveur-restauration.md
│   └── livret-exploitation-nimbajobs.md
└── Bloc-2-Reseau/
    ├── atelier-suivre-un-paquet.md
    ├── exercice-dns-traceroute.md
    └── atelier-tester-api-curl.md
```

---

## Progression détaillée par module

### Phase 0 — Cadrage et Fondamentaux
* **Cartographie des rôles DevOps :** Analyse des responsabilités (DevOps, SRE, Cloud Engineer, DevSecOps).
* **Note de cadrage personnelle :** Objectifs de montée en compétences sur AWS, Azure et la sécurisation en production.

### Bloc 1 — Administration Système Linux & Sécurité (Validé)
* **Système de fichiers & permissions :** Navigation, arborescences, lecture des droits (`ls -l`), notation octale (`chmod 750`, `chmod 600`), gestion des utilisateurs et groupes (`adduser`, `groupadd`, `chgrp`, `sudo`).
* **Processus, services & journaux :** Supervision (`ps aux`, `top`, `htop`), gestion des signaux (`kill`, `kill -9`), contrôle des services (`systemctl`) et diagnostic (`journalctl -xe`, `journalctl -u`, `journalctl -p err`).
* **Automatisation Bash & Cron :** Redirections (`>`, `>>`, `2>/dev/null`), tubes (`|`), filtrage (`grep`, `wc -l`, `awk`), scripts `.sh` exécutables et planification `crontab`.
* **Administration distante & Hardening :** Connexion `ssh`, transfert `scp`, synchronisation `rsync -avz`, clés cryptographiques `ed25519` (`ssh-keygen`, `ssh-copy-id`), alias `~/.ssh/config`, pare-feu `ufw`, `fail2ban` et tests de restauration `tar`.
* **Projet Final — Serveur de production Nimba Jobs :** Déploiement Nginx sécurisé, scripts de sauvegarde horodatée et contrôle de santé (`healthcheck`), simulation de panne HTTP `403` et rédaction du livret d'exploitation complet.

### Bloc 2 — Réseau, DNS et Protocoles Web (En cours)
* **Routage et latence :** Analyse des sauts réseau avec `traceroute` et mesure de latence / perte de paquets avec `ping` depuis Conakry.
* **Résolution DNS :** Interrogation d'enregistrements `A` avec `dig` et traçage des routes IP.
* **HTTP / HTTPS & APIs REST :** Inspection des méthodes (`GET`, `POST`), des en-têtes (`Content-Type`), des corps JSON et des codes de statut (`200 OK`, `201 Created`, `404 Not Found`) avec `curl -i`.

---

## Environnement technique utilisé
* **Système d'exploitation :** Ubuntu Linux (VM locale `gourou@Gourou` & environnements Killercoda)
* **Outils maîtrisés :** Bash, Git/GitHub, OpenSSH, Nginx, UFW, Fail2ban, Systemd, Cron, Tar, Rsync, Dig, Traceroute, Curl
