# NeoBrain – ERP Intégré

NeoBrain est une application ERP académique développée dans le cadre d’un projet de fin de module à l’INSEA. Elle simule un environnement d’entreprise avec plusieurs modules intégrés : CRM, HRM, SRM et gestion de stock.

---

## Objectifs

- Concevoir un système de gestion d’entreprise modulaire à architecture cohérente  
- Permettre aux utilisateurs externes de commander des produits ou postuler à des offres d’emploi  
- Centraliser les processus internes : gestion du personnel, des fournisseurs, des clients et des stocks  
- Fournir des indicateurs de performance pour les décideurs  

---

## Fonctionnalités principales

- **CRM** : gestion des clients, historique des commandes, suivi de satisfaction  
- **HRM** : gestion des employés, recrutement, affectations  
- **SRM** : gestion des fournisseurs, notation, intégration des flux d’approvisionnement  
- **Stock** : gestion dynamique du stock, seuils de réapprovisionnement, rapports  
- **Interface Web** : commande de produits et dépôt de candidatures  
- **Tableaux de bord** : indicateurs stratégiques de performance (KPI)

---

## Architecture et technologies

- **Back-end** : Spring Boot, Hibernate, Spring Security  
- **Front-end** : Java Swing (admin) + interface web dynamique (clients/candidats)  
- **Base de données** : PostgreSQL  
- **Modélisation** : UML, Merise (initiale)  

---

## Déploiement

1. Configurer PostgreSQL et créer les bases nécessaires  
2. Lancer le backend avec Spring Boot  
3. Lancer l’interface Swing pour la gestion interne  
4. Accéder à l’interface web pour les interactions externes  
