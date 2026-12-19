# 📘 Guide d'utilisation des ressources — Cohorte #1 EnProd

Bienvenue dans la résidence **EnProd** (`https://enprod-lab.fr`). Ce guide explique comment s'articulent tous nos outils du Jour 1 jusqu'à la fin de la Semaine 4.

---

## 1. Cartographie des outils (Qui fait quoi ?)

| Outil / Dépôt | Rôle principal | Accès | Ce que tu y fais |
| :--- | :--- | :--- | :--- |
| **Discord** | QG quotidien, entraide, alertes & lives | Apprenants + Formateur | Suivre les annonces, poser tes questions, recevoir les alertes **Game Day** (`#alertes-prod`) et publier tes **Post-Mortems** (`#post-mortems`). |
| **`enprod-handbook`** (GitHub) | Documentation & fiches de référence | Public / Apprenants | Consulter les guides (template Post-Mortem, fiche **Pont Cloud** Scaleway/OVH → AWS/Azure, bonnes pratiques). |
| **`enprod-cohorte-1`** (GitHub) | Ton atelier de production (Labs) | Apprenants + Formateur | Récupérer tes tickets (`Issues` labellisées `semaine-1` à `semaine-4`), récupérer l'app fil rouge (`labs/app/`), ouvrir tes Pull Requests (PR). |
| **`enprod-ops-instructor`** (GitHub) | Coulisses formateur | **Privé (Formateur uniquement)** | Stocker les corrigés commentés et les scripts de pannes (`inject-panne-1.sh` à `4.sh`). |

---

## 2. Le rythme hebdomadaire (Comment travailler ?)

Chaque semaine suit le même cycle opérationnel que dans une vraie équipe DevOps / SRE :

* **Lundi (Kick-off & Sprint Planning)**
  * **Sur Discord (`#annonces`) :** lancement du sprint de la semaine et rappel des objectifs.
  * **Sur GitHub (`enprod-cohorte-1` → Issues) :** filtrer par label (`semaine-1`, `semaine-2`, `semaine-3` ou `semaine-4`), s'assigner les tickets et créer une branche Git par ticket.
* **Mardi au Jeudi (Build & Revues de PR)**
  * **Sur GitHub (`enprod-cohorte-1`) :** pousser son code (Ansible, Docker, Terraform, manifests K8s/ArgoCD), ouvrir une **Pull Request** et joindre les preuves demandées (sorties `PLAY RECAP`, captures de pipeline GitLab CI/Trivy, sorties `terraform plan`, etc.).
  * **Sur Discord :** poser ses questions techniques (en partageant le contexte, les logs et ce qui a déjà été testé) et faire relire ses PR.
* **Vendredi après-midi (Game Day — Simulation d'incident en direct)**
  * **Formateur (`enprod-ops-instructor`) :** lance le script `inject-panne-X.sh inject` juste avant l'heure prévue.
  * **Sur Discord (`#alertes-prod`) :** publication de l'alerte d'incident (`[INCIDENT P1/P2]`).
  * **Sur Discord (`#post-mortems`) :** une fois le service rétabli, l'équipe rédige et publie le **Post-Mortem** (en suivant le modèle dans `enprod-handbook`).
* **Vendredi soir / Lundi suivant (Debrief & Corrigé)**
  * **Formateur (`enprod-ops-instructor`) :** partage et explique les **fichiers corrigés commentés** de la semaine pendant le debrief en live, puis exécute `inject-panne-X.sh restore` si nécessaire.

---

## 3. Chronologie des ressources : quoi utiliser et à quel moment ?

### Avant le démarrage (J-3 à J-1)
1. **Discord :** rejoindre le serveur, se présenter, vérifier ses accès aux salons.
2. **GitHub :** accéder à `enprod-cohorte-1` et lire le `README.md` de `labs/app/` (`enprod-status-api`) ainsi que `enprod-handbook`.

### Semaine 1 — Linux, Nginx & Ansible
* **À ouvrir dans `enprod-cohorte-1` :** tickets `[S1-01]` à `[S1-05]` + dossier `labs/app/`.
* **Côté formateur (fin de semaine) :**
  * Vendredi : exécuter `inject-panne-1.sh inject` (inodes saturés + Nginx `502`) puis poster `alerte-discord.md` dans `#alertes-prod`.
  * Debrief : s'appuyer sur les corrigés commentés (`nginx-enprod.conf`, `healthcheck.sh`, `ansible/playbook.yml`).

### Semaine 2 — Docker, GitLab CI & DevSecOps
* **À ouvrir dans `enprod-cohorte-1` :** tickets `[S2-01]` à `[S2-03]` (build multi-stage, Compose + PostgreSQL, pipeline `.gitlab-ci.yml` avec **Gitleaks** et **Trivy**).
* **Côté formateur (fin de semaine) :**
  * Vendredi : exécuter `inject-panne-2.sh inject` (`OOMKilled` / `Exit 137` + mauvais `DB_HOST`) puis poster l'alerte dans `#alertes-prod`.
  * Debrief : montrer les corrigés commentés (`Dockerfile`, `docker-compose.yml`, `.gitlab-ci.yml`).

### Semaine 3 — Terraform & Cloud
* **À ouvrir dans `enprod-cohorte-1` :** tickets `[S3-01]` à `[S3-04]` (backend distant S3, VM + Security Group, module `web-server`, drift & `terraform destroy`).
* **À ouvrir dans `enprod-handbook` :** fiche **`cloud-mapping.md`** (*Pont Cloud Scaleway/OVHcloud → AWS & Azure*) pour relier la pratique au vocabulaire des entretiens.
* **Côté formateur (fin de semaine) :**
  * Vendredi : exécuter `inject-panne-3.sh inject` (lock du state + drift sur `instance_type`) puis poster l'alerte dans `#alertes-prod`.
  * Debrief : parcourir les corrigés commentés dans `corriges/terraform/`.

### Semaine 4 — Kubernetes, GitOps (ArgoCD) & Observabilité
* **À ouvrir dans `enprod-cohorte-1` :** tickets `[S4-01]` à `[S4-06]` (manifests K8s, probes sur `/health`, métriques `/metrics`, ArgoCD `prune & selfHeal`, rollback GitOps).
* **Côté formateur (fin de semaine) :**
  * Vendredi : exécuter `inject-panne-4.sh inject` (`readinessProbe` cassée sur `/health-broken`) puis poster l'alerte dans `#alertes-prod`.
  * Debrief : présenter les corrigés commentés (`k8s/`, `argocd-app.yaml`, `observability/prometheus-alerts.yaml`).
* **Sortie de cohorte :** chaque apprenant finalise son **dépôt portfolio public** (Terraform, Dockerfile, `.gitlab-ci.yml`, manifests ArgoCD/K8s et ses 4 Post-Mortems anonymisés) et passe sa **simulation d'entretien technique**.
