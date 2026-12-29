# Création d'une pipeline avec Jenkins et Ansible

Ce projet vise à automatiser le déploiement d'applications à l'aide d'une pipeline intégrant Jenkins et Ansible. La pipeline permettra de gérer les étapes de construction, de test et de déploiement d'une application de manière continue.
Prérequis

Avant de commencer, assurez-vous d'avoir les éléments suivants :

    Jenkins installé sur un serveur accessible. Vous pouvez trouver des instructions d'installation sur le site officiel de Jenkins.
    Ansible installé sur le même serveur que Jenkins ou sur un serveur accessible. Vous pouvez trouver des instructions d'installation sur le site officiel d'Ansible.
    Un environnement de développement pour l'application que vous souhaitez déployer, ainsi que les configurations nécessaires pour son déploiement avec Ansible.

# Utilisation
Configuration de Jenkins

    Accédez à l'interface Web de Jenkins et connectez-vous en utilisant vos identifiants.

    Créez un nouveau projet de type Pipeline dans Jenkins.

    Configurez le projet en spécifiant l'URL de votre référentiel Git et en ajoutant le fichier Jenkinsfile à la racine de votre projet. Ce fichier contiendra les étapes de la pipeline.

# Configuration d'Ansible

    Assurez-vous que votre inventaire Ansible contient les informations nécessaires sur les serveurs cibles où vous souhaitez déployer votre application.

    Créez vos playbooks Ansible avec les tâches de déploiement spécifiques à votre application.

Création du fichier Jenkinsfile


# Exécution de la pipeline

    Lorsque vous avez terminé de configurer votre projet Jenkins et votre fichier Jenkinsfile, déclenchez la pipeline en appuyant sur le bouton de construction dans l'interface Jenkins.

    Jenkins exécutera alors les étapes de la pipeline, y compris le déploiement de votre application avec Ansible.

# Configuration des secrets (Ansible Vault)

Les mots de passe MariaDB ne sont plus stockés en clair dans le dépôt (le fichier `.my.cnf` versionné a été retiré). Ils sont lus depuis un fichier Ansible Vault local, jamais commité :

1. Copiez `vars/vault.yml.example` vers `vars/vault.yml` et remplacez les valeurs `CHANGE_ME` par de vrais mots de passe (nouveaux, les anciens ayant été exposés dans l'historique Git).
2. Chiffrez le fichier : `ansible-vault encrypt vars/vault.yml`
3. Lancez le playbook avec le mot de passe du vault, par exemple : `ansible-playbook -i hosts.yml playbook.yml --ask-vault-pass`

Le fichier `vars/vault.yml`, ainsi que `.my.cnf` et les fichiers `.env*`, sont ignorés par Git (voir `.gitignore`). Le `.my.cnf` déployé sur le serveur est généré par Ansible à partir de `vault_mariadb_root_password`, avec les droits `0600`.
