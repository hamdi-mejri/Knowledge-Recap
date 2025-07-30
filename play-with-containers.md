# 🐳 Projet Docker - Architecture Microservices

## 🔍 Qu’ai-je appris ?

Ce projet m’a permis de découvrir et d’approfondir la mise en place d’une architecture **microservices** avec **Docker** et **Docker Compose**. J’ai appris à isoler plusieurs services (applications et bases de données) dans des conteneurs indépendants et à les faire communiquer entre eux via un réseau Docker.

## 🧠 Comment ai-je appris cela ?

J’ai appris en pratiquant, en suivant un plan de projet structuré étape par étape, en consultant la documentation officielle de Docker, et en testant différentes configurations. J’ai également utilisé des ressources en ligne et corrigé les erreurs rencontrées en analysant les logs.

## 🧱 Problèmes ou blocages rencontrés

- Problème de communication entre les services à cause d’un mauvais nom de service dans le `docker-compose.yml`.
- Dépendances de conteneurs qui démarraient dans le mauvais ordre.
- Mauvaise configuration des variables d’environnement dans certains services.

## 🛠️ Comment j’ai résolu ou contourné ces problèmes

- En vérifiant les **noms des services** dans Docker Compose (les services communiquent par leur nom, pas par `localhost`).
- En utilisant `depends_on` pour ordonner le démarrage.
- En ajoutant des `healthchecks` et des temps d’attente (`wait-for-it.sh` ou `sleep`) pour m'assurer que la base de données est prête avant que les services s’y connectent.

## 📈 Compétences améliorées

- Conteneurisation avec Docker (Dockerfile, volumes, réseaux).
- Orchestration avec Docker Compose.
- Communication entre microservices via HTTP et file de messages (RabbitMQ).
- Gestion de configurations multi-services.
- Débogage avec `docker logs`, `exec`, et `compose`.

## 🔁 Si je devais refaire le projet

- J’utiliserais des **fichiers `.env`** pour gérer plus proprement les variables d’environnement.
- Je mettrais en place une **solution de supervision/logging** (comme Prometheus ou Grafana).
- J’intègrerais une CI/CD simple pour automatiser les builds et tests.

## 🎯 Lien avec mes objectifs à long terme

Ce projet s’inscrit directement dans mon objectif de devenir **DevOps Cloud/Back-end Developer**. La maîtrise de Docker, des architectures distribuées et de la conteneurisation est essentielle dans les environnements modernes, notamment pour le déploiement scalable en production.

---

📸 Exemple de capture d’écran de l’architecture :

![Architecture microservices](./screenshots/img.png)