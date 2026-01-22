# Gestionnaire de Tâches (To-Do List)
**Cadre :** Projet de validation - JavaScript

**Date de rendu :** Vendredi 16 janvier 2026

## Description du projet

Ce projet est une application web dynamique permettant de gérer une liste de tâches quotidiennes. Conçue comme une "Single Page Application" (SPA), elle permet à l'utilisateur de créer, suivre et supprimer des tâches sans rechargement de page.
L'objectif principal était de mobiliser les compétences acquises en cours : manipulation du DOM, gestion des événements et persistance des données via le navigateur.

## Fonctionnalités

L'application répond au cahier des charges suivant :
1. Ajout de tâche : Création d'une tâche avec un titre et une description via un formulaire.
2. Affichage dynamique : Injection des tâches dans le DOM (<*ul*>) dès leur création.
3. Suivi (État) : Possibilité de marquer une tâche comme "terminée" (changement visuel avec effet barré).
4. Suppression : Retrait d'une tâche de la liste.
5. Persistance des données : Sauvegarde automatique dans le localStorage. Les tâches restent visibles même après la fermeture du navigateur.

## Choix Techniques

**Structure (HTML)**
- Utilisation sémantique des balises (<*form*>, <*ul*>, <*li*>).
- Formulaire avec champs requis (required) pour garantir la saisie d'un titre.
**Mise en forme (CSS)**
- Design épuré.
- Utilisation de classes utilitaires (ex: .completed) pour modifier l'aspect visuel des tâches terminées (texte barré, couleur de fond).
**Logique (JavaScript)**
- Modélisation : Les tâches sont stockées dans un tableau d'objets (Array of Objects), chaque objet contenant l'état de la tâche.
- DOM : Utilisation de document.createElement() et appendChild() pour générer l'interface sans écrire de HTML statique pour les tâches.
- Événements :
    - submit sur le formulaire pour l'ajout (avec event.preventDefault() pour bloquer le rechargement).
    - click sur les boutons pour supprimer ou valider une tâche.
- Stockage : Utilisation de JSON.stringify() et JSON.parse() pour stocker le tableau de tâches dans le localStorage (qui n'accepte que des chaînes de caractères).

## Installation et Utilisation
Aucun serveur n'est nécessaire. L'application fonctionne entièrement côté client.
1. Téléchargez le dossier du projet.
2. Ouvrez le fichier index.html dans un navigateur moderne (Chrome, Firefox, Edge).
3. L'application est prête à l'emploi.

## Structure des fichiers
- index.html : La structure de la page.
- style.css : La feuille de style.
- script.js : La logique applicative.
