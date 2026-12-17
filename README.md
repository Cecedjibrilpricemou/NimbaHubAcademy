# Parcours DevOps / Cloud — Nimba Hub Academy

Ce dépôt regroupe l'ensemble de mes travaux pratiques, notes de cours, missions validées et réflexions tout au long du cursus **DevOps / Cloud** à la **Nimba Hub Academy** (Conakry, Guinée).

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
    └── processus-et-logs.md
```

---

## Récapitulatif des étapes validées

### Phase 0 — Cadrage et positionnement
* **Cartographie des rôles cibles (Leçon 1.1) :** Analyse comparative de 4 métiers clés sur le marché (*Ingénieur DevOps*, *Cloud Engineer*, *Platform Engineer* et *DevSecOps*) en fonction des compétences, outils, niveaux d'expérience et liens avec le programme.
* **Note de cadrage personnelle :** Définition de mon cap de formation en tant que développeur Fullstack visant une spécialisation **Cloud Engineer (AWS / Azure)** avec une forte sensibilité **DevSecOps** pour déployer et sécuriser des applications fiables en Guinée.
* **Présentation de cohorte :** Prise de contact officielle avec la promotion et les mentors sur le forum.

### Chapitre 1 — Culture DevOps et environnement Linux
* **Mission pratique Killercoda :** Exécution des premières commandes d'inspection système (`uname -a`, `df -h`, `free -h`, `uptime`) et synthèse sur la culture DevOps, le « mur » entre Dev et Ops, et l'importance de la fiabilité informatique en Guinée.

### Chapitre 2 — Maîtrise des commandes Linux et usage sûr de l'IA
* **Mission « Commande IA vérifiée » :**
  * **Prompt :** Création d'une archive compressée d'un dossier sous Ubuntu 22.04.
  * **Commande analysée :** `tar -czvf sauvegarde.tar.gz projet/`
  * **Vérification :** Décorticage option par option (`-c`, `-z`, `-v`, `-f`), validation sur *explainshell.com* et identification des risques d'écrasement de données en cas d'erreur de paramètre.

### Bloc 1 — Système de fichiers, permissions et processus Linux
* **Mission « Arborescence de la boutique » :**
  * Création de la structure `~/boutique/{scripts,logs,config}`, déplacement du script `deploy.sh` dans `scripts/` et contrôle récursif via `ls -R ~/boutique`.
* **Atelier pratique « Permissions et utilisateurs » :**
  * Création de l'arborescence `~/projet/{src,logs,config}`, de l'utilisateur `testuser` et du groupe `devs`.
  * Application du principe du moindre privilège sur `config/` (`chmod 750` soit `drwxr-x---` et `sudo chgrp devs`).
  * Compréhension des risques liés à `chmod 777` en environnement de production.
* **Mission « Garde ton serveur en vie » (Processus et logs) :**
  * Lancement en arrière-plan (`sleep 600 &`), identification du PID (`ps aux | grep sleep`), arrêt propre (`kill <PID>`) et vérification.
  * Consultation de l'état d'un service (`systemctl status cron -n 2 --no-pager`) et lecture de ses journaux (`journalctl -u cron -n 5 --no-pager`).
