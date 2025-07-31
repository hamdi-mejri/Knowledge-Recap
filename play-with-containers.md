# 🐳 Projet Docker - Architecture Microservices

# 📘 Concepts Docker et Microservices

## 🔹 Qu'est-ce qu'un conteneur et quels sont ses avantages ?

Un conteneur est un environnement léger et isolé qui contient une application avec toutes ses dépendances (bibliothèques, configuration, etc.).

**Avantages :**
- Démarrage très rapide
- Léger (pas de système d'exploitation complet à embarquer)
- Facilement portable d'une machine à l'autre
- Environnement reproductible (évite le "ça marche chez moi")
- Idéal pour le déploiement, le testing et la scalabilité

## 🔹 Différence entre conteneurs et machines virtuelles

| Caractéristique | Conteneur | Machine virtuelle |
|----------------|-----------|-------------------|
| OS | Partage le noyau de l'hôte | A son propre OS |
| Lancement | Très rapide (secondes) | Plus lent (minutes) |
| Isolation | Processus isolés | Matériel et OS isolés |
| Consommation | Faible en ressources | Plus lourde |
| Portabilité | Très élevée | Moyenne à faible |

## 🔹 Qu'est-ce que Docker et à quoi sert-il ?

Docker est une plateforme qui permet de créer, exécuter et gérer des conteneurs. Elle simplifie le packaging d'une application avec tout ce dont elle a besoin pour fonctionner, ce qui facilite le déploiement sur n'importe quel environnement compatible.

## 🔹 Architecture microservices

Une architecture microservices consiste à diviser une application en plusieurs petits services indépendants, qui communiquent entre eux via des API ou des messages.

**Pourquoi utiliser une architecture microservices ?**
- **Modularité** : chaque service est autonome et facilement remplaçable
- **Scalabilité** : on peut adapter les ressources pour chaque service indépendamment
- **Maintenance simplifiée** : plus facile à tester, déployer et mettre à jour
- **Développement distribué** : plusieurs équipes peuvent travailler sur différents services

## 🔹 Files de messages (Queues)

Une file de messages permet de transmettre des informations de manière asynchrone entre plusieurs services. Elle sert à découpler les composants, à gérer les pics de charge et à garantir que les messages ne sont pas perdus si un service est temporairement indisponible.

### RabbitMQ

RabbitMQ est un système de gestion de files de messages (message broker) basé sur le protocole AMQP. Il permet aux services d'envoyer et recevoir des messages de façon asynchrone et fiable.

## 🔹 Dockerfile

Un Dockerfile est un fichier texte qui contient les instructions pour construire une image Docker. Il décrit comment configurer l'environnement de l'application (OS, dépendances, configuration...).

**Instructions courantes :**
- `FROM` : image de base (ex. node, alpine, python)
- `COPY` : copier des fichiers dans le conteneur
- `RUN` : exécute une commande (ex : installer un paquet)
- `WORKDIR` : définit le répertoire de travail
- `EXPOSE` : indique le port que le conteneur écoute
- `CMD` ou `ENTRYPOINT` : définit la commande à lancer au démarrage

## 🔹 Volumes Docker

Un volume est un espace de stockage persistant utilisé par les conteneurs. Il permet de conserver les données même si le conteneur est supprimé ou redéployé.

**Utilisation des volumes :**
- Pour stocker les données (ex. base de données)
- Pour partager des fichiers entre l'hôte et le conteneur
- Pour éviter de perdre les données lors du redémarrage d'un conteneur

## 🔹 Réseaux Docker

Un réseau Docker permet à plusieurs conteneurs de communiquer entre eux de manière sécurisée. Docker crée par défaut un réseau interne isolé pour chaque composition (bridge).

**Utilisation des réseaux :**
- Pour permettre aux services de se "voir" (ex. API ↔ BDD)
- Pour isoler les communications internes d'une application
- Pour simuler un environnement réseau réel (utile en dev/test)

## 🔹 Images Docker

Une image Docker est un modèle (snapshot) immuable qui sert à créer des conteneurs. Elle contient tout le nécessaire pour exécuter une application (code, dépendances, configuration…).

**Utilisation des images :**
- Pour standardiser l'environnement de déploiement
- Pour partager facilement une application via un registre (Docker Hub)
- Pour accélérer les déploiements et garantir la cohérence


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