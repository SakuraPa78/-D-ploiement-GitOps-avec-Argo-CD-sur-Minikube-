# TP GitOps — Déploiement continu avec Argo CD sur Minikube

Ce dépôt documente un TP de déploiement **GitOps** mené sur deux applications distinctes : une API Flask (`app-demo`) et une application Django (`plateforme-django`) avec base de données PostgreSQL. L'objectif : remplacer un déploiement manuel (SSH + `docker run`) par un modèle où **Git devient la seule source de vérité** de ce qui doit tourner sur le cluster, avec synchronisation automatique via Argo CD.

---

## Principe général

```
Modèle "push"  → GitLab CI teste le code, construit l'image Docker, la pousse sur Docker Hub
Modèle "pull"  → Argo CD surveille un dépôt Git de manifestes et applique lui-même les changements
```

Chaque application suit la même architecture à deux dépôts :

| Dépôt | Contenu |
|---|---|
| Dépôt applicatif | Code source, `Dockerfile`, `.gitlab-ci.yml` |
| Dépôt manifestes | Fichiers YAML Kubernetes (Deployment, Service, Secret...), surveillé par Argo CD |

---

## Environnement (commun aux deux projets)

- Cluster Kubernetes local via **Minikube** (driver Docker)
- **Argo CD** installé dans le cluster, dans son propre namespace (`argocd`)
- Interface Argo CD accessible via `kubectl port-forward svc/argocd-server -n argocd 8080:443`

```bash
minikube start --driver=docker --cpus=4 --memory=6g
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

---

## Projet 1 — Flask (`app-demo`)

Application Flask existante, construite et poussée sur Docker Hub par une CI déjà en place. Seule la partie **déploiement** a été revue.

**Dépôt manifestes** : `app-tp-ci-cd-manifests/manifests/` — `deployment.yaml` (2 replicas), `service.yaml` (NodePort), `kustomization.yaml`.

**Pipeline** : 3 stages — `test` → `build` (tag = SHA du commit, push Docker Hub) → `update_manifest` (commit automatique du nouveau tag dans le dépôt manifestes).

**Point clé résolu :** un tag d'image fixe (`python-app-1.0`) empêchait toute vraie mise à jour du manifeste — le `sed` réécrivait toujours la même ligne, donc `git commit` ne trouvait jamais de différence. Remplacé par `$CI_COMMIT_SHORT_SHA`, généré différemment à chaque commit.

---

## Projet 2 — Django (`plateforme-django`)

Application Django avec PostgreSQL déployé dans le cluster (pas de base externe), et gestion des variables sensibles via un `Secret` Kubernetes.

**Dépôt manifestes** : `plateforme-django-manifests/manifests/` — `secret.yaml`, `postgres-deployment.yaml` (+ PVC 1Gi), `postgres-service.yaml`, `django-deployment.yaml` (2 replicas), `django-service.yaml`, `kustomization.yaml`.

**Pipeline** : mêmes 3 stages, avec un service `postgres:14` éphémère pour les tests.

**Bugs réels rencontrés et corrigés pendant ce projet :**

| Problème | Cause | Correction |
|---|---|---|
| `ImportError: no pq wrapper available` | `psycopg` v3 nécessite la librairie système `libpq`, absente de `python:3.12-slim` | `apt-get install libpq5` ajouté au Dockerfile |
| `git: 'sh' is not a git command` | `ENTRYPOINT` de l'image `alpine/git` interceptait l'exécution du script CI | `entrypoint: [""]` explicite dans le job `update_manifest` |
| `Authentication by CI/CD job token not allowed` | GitLab bloque par défaut l'accès cross-project du `CI_JOB_TOKEN` | Ajout du dépôt de code dans la *Job Token Allowlist* du dépôt manifestes |
| `No matching distribution found for Django==6.0.7` | Image de test en Python 3.10, incompatible avec Django 6.0 (requiert ≥ 3.12) | Image CI alignée sur `python:3.12-slim` |

---

## Flux GitOps complet (les deux projets)

```
Développeur
   │  git push (code applicatif)
   ▼
GitLab CI
   ├── run_tests
   ├── build_image      → push sur Docker Hub
   └── update_manifest  → commit + push automatique sur le dépôt manifestes
   ▼
Dépôt manifestes (Git)
   │  surveillé en continu
   ▼
Argo CD (dans le cluster Minikube)
   │  applique automatiquement les changements
   ▼
Cluster Kubernetes
   ▼
Application déployée (Pods, Service)
```

---

## Ce que ce TP démontre

- Séparation stricte **code applicatif / configuration de déploiement**, chacun dans son propre dépôt
- Images Docker **immuables**, taguées par SHA de commit (jamais de tag flottant type `latest` en prod)
- Déploiement **piloté par Git (pull)**, pas déclenché par un script externe (push)
- `selfHeal: true` : toute dérive manuelle du cluster est automatiquement annulée par Argo CD
- Secrets Kubernetes plutôt que fichiers `.env` locaux

## Commandes utiles

```bash
kubectl get applications -n argocd                 # état des applications Argo CD
argocd app sync app-demo                           # forcer une synchro manuelle
argocd app sync plateforme-django
kubectl logs -l app=plateforme-django --tail=100   # logs d'un pod applicatif
kubectl describe deployment app-demo                # détail d'un déploiement
minikube service app-demo --url                     # accéder à l'app Flask
minikube service plateforme-django --url            # accéder à l'app Django
```

## Roadmap — évolutions en cours

- [ ] Multi-environnements (dev/staging/prod) via overlays Kustomize
- [ ] Gestion de secrets chiffrés avec Sealed Secrets
- [ ] Packaging Helm
- [ ] Observabilité avec Prometheus/Grafana
- [ ] Scan de vulnérabilités des images (Trivy) dans le pipeline
- [ ] Déploiement Canary avec Argo Rollouts

---

*Article détaillé du processus complet : [sakura.overblog.fr](https://sakura.overblog.fr)*
