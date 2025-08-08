# SonarQube AWS Deployment

This project automates the deployment of **SonarQube** on an **AWS EC2 instance** using **Terraform**, **Ansible**, and **Docker**.

## 🧰 Stack utilisée

- **Terraform** : provisionnement de l'instance EC2 sur AWS
- **Ansible** : configuration de l'instance, installation de Docker, et déploiement de SonarQube
- **Docker** : exécution de SonarQube en conteneur
- **AWS EC2** : infrastructure cloud

## 📁 Structure du projet

```
.
├── ansible.cfg
├── inventory_aws_ec2.yaml
├── group_vars/
├── roles/
├── playbook_create_user.yml
├── playbook_install_docker.yml
├── playbook_run_sonarqube.yml
├── terraform.tfstate
└── README.md
```

## ⚙️ Étapes de déploiement

### 1. Provisionner l'instance EC2 avec Terraform

```bash
terraform init
terraform apply
```

Cela va créer une instance EC2 avec les clés SSH nécessaires.

### 2. Configurer l'accès SSH via Ansible

Assurez-vous que `inventory_aws_ec2.yaml` contient l'adresse IP publique de l'instance EC2.

### 3. Exécuter les playbooks Ansible

```bash
# Création de l'utilisateur
ansible-playbook -i inventory_aws_ec2.yaml playbook_create_user.yml

# Installation de Docker
ansible-playbook -i inventory_aws_ec2.yaml playbook_install_docker.yml

# Déploiement de SonarQube
ansible-playbook -i inventory_aws_ec2.yaml playbook_run_sonarqube.yml
```

### 4. Accéder à l’interface SonarQube

Rendez-vous dans votre navigateur à l'adresse suivante :  
`http://<IP_PUBLIC_EC2>:9000`

Identifiants par défaut :
- **Username**: `admin`
- **Password**: `admin`

## 📌 Notes

- Pensez à sécuriser votre instance EC2 et à modifier les mots de passe par défaut.
- Le port **9000** doit être ouvert dans le groupe de sécurité AWS pour permettre l'accès à l'interface web de SonarQube.

## 🧑‍💻 Auteur

Fabien Andrianambinintsoa  
🔗 [LinkedIn](https://www.linkedin.com/in/fabien-andrianambinintsoa)

---

## 📜 Licence

Ce projet est fourni à des fins d'apprentissage et de démonstration.
