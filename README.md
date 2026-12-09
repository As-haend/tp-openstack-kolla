# TP OpenStack : un cloud privé avec Kolla-Ansible

TP du module **Orchestration Cloud / OpenStack** (ESEO Angers, 5ᵉ année Cloud, Systèmes & Sécurité, novembre 2026).

[![Démo interactive](https://img.shields.io/badge/D%C3%A9mo_interactive-ouvrir-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://as-haend.github.io/tp-openstack-kolla/)

Clique sur les composants et lance les scénarios animés.

## Architecture

![Architecture](docs/architecture.png)

## Objectif

Déployer un cloud OpenStack complet en conteneurs, puis y créer tout ce qu'il faut pour lancer une machine virtuelle joignable depuis l'extérieur.

## Ce que j'ai mis en place

- **Lab** : Vagrant + VirtualBox + Kolla-Ansible, OpenStack 2025.2 (un contrôleur, un nœud de calcul).
- **Projet complet** :
  1. projet `TP` et utilisateur `etudiant` (Keystone) ;
  2. image CirrOS (Glance) et gabarit ;
  3. réseau privé `TP-network` ;
  4. réseau public `reseau-public` (`203.0.113.0/24`, type flat) avec un pool d'IP flottantes ;
  5. routeur `TP-router` entre les deux ;
  6. groupe de sécurité `TP-secgroup` (SSH + ping) et paire de clés ;
  7. instance joignable en SSH par son **IP flottante**.

Commandes : [`commandes.md`](commandes.md).

## Résultats

Les **7 objectifs du TP1** sont validés : connexion SSH réussie depuis le poste du lab vers l'instance, par son IP flottante.

## Problèmes rencontrés et résolus

- VirtualBox refusait les plages réseau du lab : fichier `/etc/vbox/networks.conf` créé.
- Conflit de noms et de pool d'IP avec le script fourni : réseau `Provider` / `reseau-public` créé à la main, pool d'IP flottantes à partir de .10.
- Utilisateur créé en `Etudiant` au lieu de `etudiant` : Keystone est sensible à la casse ; utilisateur recréé et paire de clés réimportée.

## Ce que j'ai appris

- Le rôle de chaque service OpenStack (Keystone, Glance, Nova, Neutron, Horizon).
- La différence entre réseau privé, réseau public et IP flottante (NAT 1:1).
- Pourquoi un groupe de sécurité bloque tout par défaut.
- Industrialiser un déploiement complexe avec Ansible.
