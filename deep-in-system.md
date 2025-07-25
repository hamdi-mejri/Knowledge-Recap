## 📚 Résumé des connaissances acquises

### 🔧 Administration système Linux
- **Partitionnement** : Création et gestion de partitions système
- **Gestion d'utilisateurs** : Création, permissions, groupes
- **Services système** : systemctl, démarrage automatique
- **Sécurité** : Pare-feu, SSH, principe de moindre privilège

### 🌐 Configuration réseau
- **IP statique** : Configuration Netplan
- **DNS** : Configuration des serveurs de noms
- **Firewall** : UFW, règles de sécurité
- **Ports** : Gestion et sécurisation des services

### 🗄️ Bases de données
- **MySQL** : Installation, sécurisation, gestion d'utilisateurs
- **Sauvegardes** : mysqldump, automatisation
- **Sécurité** : Restriction d'accès, utilisateurs dédiés

### 🌍 Serveur Web
- **Apache2** : Installation, configuration, modules
- **PHP** : Installation, modules WordPress
- **WordPress** : Déploiement, sécurisation

### 📁 Serveurs de fichiers
- **FTP** : vsftpd, chroot, accès restreint
- **Permissions** : chmod, chown, sécurité des fichiers

### ⚙️ Automatisation
- **Cron** : Planification de tâches
- **Scripts Bash** : Automatisation, logging, gestion d'erreurs
- **Surveillance** : Logs, monitoring

### 🛡️ Sécurité
- **Principe de moindre privilège** : Accès minimum nécessaire
- **Séparation des responsabilités** : Utilisateurs dédiés
- **Défense en profondeur** : Multiples couches de sécurité
- **Audit et surveillance** : Logs, monitoring

---

## 📊 Informations du serveur

| Paramètre | Valeur |
|-----------|--------|
| **IP du serveur** | 192.168.1.100 |
| **Port SSH** | 2222 |
| **Hostname** | {hmejri}-host |
| **URL WordPress** | http://192.168.1.100/ |
| **Partition backup** | /backup (6GB) |
| **Logs de sauvegarde** | /var/log/backup.log |

### 👥 Comptes utilisateurs

| Utilisateur | Accès | Méthode d'auth | Privilèges |
|-------------|-------|----------------|------------|
| **luffy** | SSH | Clé publique | sudo |
| **zoro** | SSH | Mot de passe | utilisateur |
| **nami** | FTP | Mot de passe | lecture /backup |

### 🔌 Services et ports

| Service | Port | Statut | Accès |
|---------|------|--------|-------|
| **SSH** | 2222 | ✅ Actif | luffy, zoro |
| **HTTP** | 80 | ✅ Actif | Public |
| **FTP** | 21 | ✅ Actif | nami |
| **MySQL** | 3306 | ✅ Actif | localhost uniquement |