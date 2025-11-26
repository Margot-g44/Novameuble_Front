# Novameuble_Front

[![Angular](https://img.shields.io/badge/Angular-20-red?logo=angular&logoColor=white)](https://angular.io/)  
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)  
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://github.com/ton-utilisateur/novameuble_front/actions)

---

## Description

Frontend de l'application **Novameuble**, développé en **Angular 20** avec **Tailwind CSS**.  

L'application permet à un utilisateur de :
- Créer un compte et se connecter
- Consulter la liste des meubles
- Visualiser les détails d’un meuble
- (Pour les rôles ADMIN/SELLER) accéder à des fonctionnalités spécifiques

L'authentification est basée sur **JWT** et gérée côté frontend via **localStorage**.

---

## Table des matières

- [Installation](#installation)  
- [Lancer l'application](#lancer-lapplication)  
- [Routes principales](#routes-principales)  
- [Authentification et stockage](#authentification-et-stockage)  
- [Formulaires et validation](#formulaires-et-validation)  
- [Fonctionnalités](#fonctionnalités)  
- [Stack technique](#stack-technique)  
- [Conventions](#conventions)  
- [CI / CD et déploiement](#ci--cd-et-déploiement)

---

## Installation

Clonez le projet et installez les dépendances :

```bash
git clone <URL_DU_REPO>
cd novameuble_front
npm install


## Lancer l'application
ng serve
L'application sera disponible à l'adresse : http://localhost:4200

Routes principales
Route	Composant	Description
/login	LoginComponent	Connexion de l'utilisateur
/register	RegisterComponent	Inscription
/	HomeComponent	Liste des meubles
/furnitures/:id	FurnitureDetailComponent	Détail d’un meuble
/admin-dashboard	AdminDashboard	Dashboard administrateur

Les routes Admin et Seller sont protégées par des guards selon le rôle.


## Authentification et stockage
Authentification JWT
Jeton et informations stockés dans localStorage :
token : jeton JWT
role : rôle de l'utilisateur (ADMIN, SELLER, CLIENT)
userId : identifiant unique
Redirection automatique après connexion selon le rôle
Routes protégées côté frontend avec AuthGuard et RoleGuard

## Formulaires et validation
Login et Register : formulaires réactifs
Validation côté frontend :
Email valide
Mot de passe minimum 6 caractères
Gestion des messages d'erreur et feedback utilisateur

## Fonctionnalités
Visualisation de la liste des meubles
Détail d’un meuble
Authentification / Inscription
Préparation pour parcours utilisateur complet :
Ajout au panier
Paiement futur (ex : Stripe)
Gestion de redirections selon rôle

## Stack technique
Framework : Angular 20
UI / CSS : Tailwind CSS
Auth : JWT
Routing : Angular Router
State & Storage : localStorage pour token et rôle
Forms : Reactive Forms

## Conventions
Branche principale : main
Composants standalone pour modularité et lazy loading
Guards pour sécuriser les routes (AuthGuard, RoleGuard)
Structure de dossiers claire : components/, services/, guards/, pages/
