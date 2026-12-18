# Bijouterie (Maison Aurore) — Kubernetes, Jenkins & Argo CD

Application microservices de gestion de bijoux en or (CRUD + photos stockées en base),
industrialisée sur Kubernetes avec **Jenkins** (CI, double tag `build-22` / `v22`),
**Docker Hub** (`abdelaziz99142831`) et **Argo CD** (CD / GitOps, synchronisation
automatique, `prune`, `selfHeal`, `CreateNamespace=true`), sans modification du code
applicatif (`frontend/`, `backend/`, `database/`).

```text
Navigateur (NodePort :30080) ──► frontend (Nginx 1.27 :80) ──/api/*──► backend (Node.js 20 :3000) ──► mysql (MySQL 8.4 :3306)
Architecture du dépôt
Élément	Rôle	Détails / Références
frontend/	Interface web + reverse proxy	Nginx 1.27 (:80), relaie /api/* vers BACKEND_URL
backend/	API REST CRUD	Node.js 20 / Express (:3000), photos en LONGBLOB
database/	Base relationnelle	MySQL 8.4 (:3306), base bijouterie
k8s/	Manifests Kubernetes (00 à 10)	Namespace bijouterie, ConfigMap, Secret, Deployment, Service
Jenkinsfile	Pipeline déclaratif CI	Job bijouterie-pipeline, build #22, tags build-22 et v22
argocd/application.yaml	Déclaration GitOps	Application bijouterie surveillant k8s/ (branche main)
rapport/rapport-Abdel-aziz-ABAKAR-TAHIR.pdf	Rapport de TP	Preuves locales, K8s, Jenkins, Docker Hub et Argo CD
Lancement local (docker compose)
bash
cp .env.example .env
docker compose up --build
Accès local : http://localhost:8080 (vérification de l'état healthy via docker compose ps).
Arrêt : docker compose down (ou docker compose down -v pour purger le volume).

Variables d'environnement
Backend
Variable	Valeur / Exemple	Sensible	Description
PORT	3000	Non	Port d'écoute de l'API
DB_HOST	mysql	Non	Hôte MySQL (résolu via CoreDNS sur K8s)
DB_PORT	3306	Non	Port MySQL
DB_NAME	bijouterie	Non	Nom de la base
DB_USER	(Secret backend-secret)	Oui	Utilisateur MySQL
DB_PASSWORD	(Secret backend-secret)	Oui	Mot de passe MySQL
SHOP_NAME	Maison Aurore	Non	Nom affiché sur le site
CURRENCY	XOF (défaut app : EUR)	Non	Devise affichée (alignée sur les relevés interface)
MAX_FILE_SIZE_MB	5	Non	Taille max d'une photo
Frontend
Variable	Exemple K8s	Description
BACKEND_URL	http://backend:3000	Cible du reverse proxy Nginx
MAX_UPLOAD_SIZE	6m	Taille max d'une requête d'upload
MySQL
Clés externalisées dans mysql-secret : MYSQL_ROOT_PASSWORD, MYSQL_DATABASE,
MYSQL_USER, MYSQL_PASSWORD.

Endpoints REST principaux
Méthode	Route	Rôle
GET	/api/health	Liveness probe
GET	/api/ready	Readiness probe (vérifie la base)
GET	/api/config	Configuration publique + pod (servedBy)
GET	/api/bijoux	Liste (?categorie=...&q=...)
GET	/api/bijoux/:id	Détail d'un bijou
GET	/api/bijoux/:id/photo	Photo (LONGBLOB)
POST	/api/bijoux	Création (multipart/form-data)
PUT	/api/bijoux/:id	Modification
DELETE	/api/bijoux/:id	Suppression
CI/CD & GitOps
Docker Hub : abdelaziz99142831/bijouterie-{frontend,backend,mysql}
(tags build-22 et v22, sans latest dans les manifests).

Argo CD : historique incluant 1a4d2e7 (déploiement initial) et 8f68625
(passage du frontend de 2 à 3 réplicas), sans kubectl apply manuel après amorçage.