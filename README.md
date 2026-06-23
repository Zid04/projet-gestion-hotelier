# Projet de Gestion Hôtelier

Ce projet est une application web de gestion d'hôtel développée en PHP avec MySQL, HTML, CSS et Bootstrap. Elle permet de gérer les clients, les chambres, les réceptionnistes, les réservations et la facturation.

## Fonctionnalités

- Connexion pour réceptionniste et administrateur
- Gestion des clients
- Gestion des chambres
- Gestion des réceptionnistes
- Gestion des réservations
- Génération de factures
- Affichage des listes de données

## Technologies utilisées

- PHP
- MySQL / MariaDB
- HTML5
- CSS3
- Bootstrap
- JavaScript (via Bootstrap)

## Structure du projet

- [index.php](index.php) : page de connexion réceptionniste
- [indexA.php](indexA.php) : page de connexion administrateur
- [AjoutClient.php](AjoutClient.php) : ajout d’un client
- [AjoutChambre.php](AjoutChambre.php) : ajout d’une chambre
- [AjoutReceptioniste.php](AjoutReceptioniste.php) : ajout d’un réceptionniste
- [ReservationChambre.php](ReservationChambre.php) : gestion des réservations
- [facturation.php](facturation.php) : génération de facture
- [ListeClient.php](ListeClient.php), [ListeChambre.php](ListeChambre.php), [ListeReservation.php](ListeReservation.php), [ListeReceptioniste.php](ListeReceptioniste.php), [Listefacture.php](Listefacture.php) : listes de données
- [include/](include/) : fichiers de mise en forme et composants partagés

## Prérequis

Avant de lancer le projet, assure-toi d’avoir :

- PHP installé
- MySQL ou MariaDB installé
- Un serveur web local (Apache, XAMPP, WAMP, Laragon, etc.)

## Installation

1. Place le dossier du projet dans le dossier de ton serveur web local :
   - XAMPP : `htdocs`
   - WAMP : `www`
   - Laragon : `www`

2. Démarre Apache et MySQL.

3. Crée une base de données MySQL nommée :
   - `hotel_floberna_db`

4. Vérifie les accès à la base de données dans les fichiers PHP. Par défaut, le projet utilise :
   - hôte : `localhost`
   - utilisateur : `root`
   - mot de passe : `""`
   - base : `hotel_floberna_db`

5. Si nécessaire, importe ta structure SQL et tes données dans la base.

## Lancement

Ouvre ton navigateur et accède à :

- `http://localhost/projet-gestion-hotelier/projet-gestion-hotelier/`

Ou directement à :

- `http://localhost/projet-gestion-hotelier/projet-gestion-hotelier/index.php`

## Utilisation

- Connecte-toi via la page d’accueil pour accéder au système.
- Ajoute des clients, des chambres et des réceptionnistes.
- Crée des réservations et génère les factures associées.

## Notes

Ce projet est un exemple de gestion hôtelière en PHP. Il peut être amélioré avec :

- une architecture MVC
- une sécurisation renforcée des formulaires
- la validation des données utilisateur
- la gestion des sessions plus robuste
- l’utilisation de PDO au lieu de `mysqli`

## Auteur

Projet scolaire (2022).
